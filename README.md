# Agent Search, Recommendation, and Purchasing System


## Summary

I rank retailer results by TF-IDF relevance × historical agent success rate (which reflects both product-match quality and percent of times a site has blocked the agent before), and send back the top 3 to 5 results to the agent; the agent can then have the user choose from the selections, and requires an explicit yes/no confirmation — enforced in code, not inferred by the LLM — before any purchase tool runs.


### 1. **Retailer Index**

The index can be arranged like this:

| id | name     | categories               | agent_allowed |
|----|----------|---------------------------|----------------|
| 1  | Amazon   | shoes, electronics, ...   | true           |
| 2  | Walmart  | shoes, groceries, ...     | true           |
| 3  | Best Buy | electronics, appliances   | true           |
| 4  | Nike     | shoes, clothing           | true           |
| 5  | SomeSite | shoes                     | false          |

A second option looks like this, with information regarding the agent's attempts, successes, and rejections at the website:

| id | name     | categories  | attempts | successes | consecutive_rejections |
|----|----------|-------------|----------|-----------|--------------------------|
| 1  | Amazon   | shoes, ...  | 100      | 95        | 0                        |
| 2  | Walmart  | shoes, ...  | 50       | 40        | 0                        |
| 3  | Best Buy | electronics | 20       | 5         | 6                        |
| 4  | Nike     | shoes, ...  | 40       | 38        | 0                        |

So I can keep the information I learned from previous agent visits.


### 2. **User Query Example**

User, to agent: "I want blue Nike running shoes." The LLM can ask further questions like size, maximum price, etc.


### 3. **Structured Intent Extraction**

The LLM then turns the user's message into structured information:

```json
{
  "product": "running shoes",
  "brand": "Nike",
  "color": "blue",
  "size": 10,
  "max_price": 150
}
```


### 4. **Remove Repeatedly Rejected Retailers**

Before doing any ranking, I periodically remove retailers from the index that have repeatedly rejected the agent.


### 5. **Calculate TF-IDF Relevance**

I create a TF-IDF match to see how relevant each remaining retailer is to what the user wants.

I have the user's query: "blue Nike running shoes," and text describing each retailer:

Nike: "shoes, clothing, running shoes, athletic footwear..."
REI: "outdoor equipment, shoes, running shoes, hiking..."
Walmart: "shoes, groceries, electronics, household goods..."

I turn the query and documents into vectors of word importance scores, then calculate the cosine similarity between the query vector and each document vector to find the TF-IDF relevancy scores.


### 6. **Relevance Scores**

I get the TFIDF relevance scores:

Nike → relevance = 0.90
REI → relevance = 0.75
Amazon → relevance = 0.70
Walmart → relevance = 0.60
Target → relevance = 0.50


### 7. **Calculate Historical Agent Success**

Then I calculate historical agent success.

I use:
- attempts
- successes

success_probability = successes / attempts

For example, Nike: attempts = 40, successes = 38, success_probability = 38 / 40 = 0.95


### 8. **Calculate Routing Score**

I calculate a routing_score:

routing_score = TF-IDF relevance × historical agent success

Then I sort the remaining retailers by routing_score:

Nike — .855
REI — .675
Amazon — .630
Walmart — .480
Target — .400


### 9. **Exploration for Unknown Retailers**

I keep a small opportunity for unknown retailers. If a retailer has never been tried: success_probability = 0.5


### 10. **Send the Agent to Top-Ranked Retailers**

Now, and only now, I send the agent to the highest-ranked retailers — this is when I use the expensive agent.

Suppose the ranking gives me: Nike, REI, Amazon

I give the agent the task:

Go to Nike. Find blue Nike running shoes, size 10, under $150.

Return:
- product name
- price
- URL
- availability
- whether I was blocked


### 11. **Agent Returns a Structured Result**

I have the agent return a structured result. For example:

```json
{
  "status": "FOUND",
  "product": "Nike Pegasus 41",
  "price": 129,
  "size_available": true,
  "url": "...",
  "relevant": true
}
```


### 12. **Update the Retailer Database**

`successes` measures site *accessibility* — did the agent get in and operate normally — not whether this specific product happened to be in stock. That distinction matters because product availability varies query to query, but accessibility is a property of the site itself and is what the routing score should actually be trusting.

**a) If FOUND**

```
attempts += 1
successes += 1
consecutive_rejections = 0
```

The site let the agent in and returned a relevant result — a full success signal.

**b) If BLOCKED**

```
attempts += 1
consecutive_rejections += 1
```

The agent was rejected, so `successes` is *not* incremented — this is the only outcome that lowers the accessibility success rate. I also increase the consecutive rejection counter. If it reaches my threshold — for example, `consecutive_rejections >= 6` — I don't route agents there anymore.

**c) If NOT_FOUND**

```
attempts += 1
successes += 1
consecutive_rejections = 0
```

The site let the agent in and functioned normally; it just didn't carry this particular product. Since `successes` is meant to track accessibility, not product-match luck, NOT_FOUND counts the same as FOUND here — the site behaved accessibly, so I don't punish its accessibility/success score simply because it didn't have this particular item in stock.


### 13. **Search in Batches**

Suppose my first batch is: Nike, REI, Amazon

The agent searches those retailers. Then I ask: enough good results?

How: I define a simple rule, such as stop when I have 2–3 good comparable products.

For example:
Nike → FOUND
REI → FOUND
Amazon → NOT_FOUND

I have two good results, so: YES → compare results.

If instead:
Nike → BLOCKED
REI → NOT_FOUND
Amazon → NOT_FOUND

then: NO → select the next-ranked batch, search the second batch.

I keep doing this until I have enough good results, or I've reached my reasonable search limit. If not enough are found (for example, after 5 batches), I tell the user: "I couldn't find enough suitable options."


### 14. **Compare the Results**

Once I have enough results:

Nike Pegasus — $129
Amazon Nike — $119
REI Nike — $125

How: My backend normalizes the results into the same fields: product, price, shipping, availability, size, color, URL, retailer. Then the LLM explains the choices naturally to the user.


### 15. **User Selects a Product**

User: "I'll take the Nike ones from Amazon."

The LLM now checks what information it has:
- product ✓
- size ✓
- color ✓
- quantity ✓
- shipping address ?
- payment method ?

How: I keep the order information in the conversation/state. The LLM checks whether required fields are present. If something is missing, the LLM asks the user — for example, "What quantity would you like?"


### 16. **Purchase Confirmation**

Once everything needed is available:

LLM shows the final order → asks for confirmation → user says yes.

For example: "Nike Pegasus 41, blue, size 10, quantity 1, $129 plus shipping. Would you like me to place the order?"

I make confirmation a deliberate step before the actual purchase action, using a code-level `confirmed = True` boolean set only by an explicit yes or no — never by the LLM's guess that the user "seemed to agree."


### 17. **Call the Purchase Tool**

Once the user confirms:

```python
place_order(
    retailer="Nike",
    product_id="12345",
    size=10,
    quantity=1,
    shipping_address=...
)
```

How: The LLM does not directly place the order. It calls a controlled function/tool that my application has implemented. The tool handles the actual interaction with the retailer.


### 18. **Verify the Order**

The purchase tool returns something like:

```json
{
  "status": "success",
  "order_id": "ABC123",
  "total": 129.00
}
```

Then: purchase tool → order confirmation → LLM → "I've placed your order. Your order number is ABC123."


### 19. **Guardrails and Evaluation**

task completion rate = conversations ending in a placed order ÷ conversations started
