# Marketplace order questions with a clear handoff

This repository is an architecture decision record expressed as working Python. A marketplace support question starts with an order id, searches seller assets and buyer updates, then reranks the small set of matching passages before returning the handoff detail.

Infrai keeps that workflow behind one OpenAI-compatible `base_url` and one `INFRAI_API_KEY`: the same credential reaches embeddings, vector storage, and reranking. The service uses plain HTTP for the vector calls, while the official OpenAI client handles embeddings.

## The decision in code

The input is `order_id="ord-17"` plus a delivery question. `demo()` indexes three domain documents, filters retrieval to that order, and prints an answer grounded in the buyer update. The ranking step matters because a seller asset can describe the planned shipment while the buyer update records what has already arrived.

The considered alternatives were a Pinecone plus LangChain stack, a local full-text index, and this small Infrai-backed service. Pinecone and LangChain offer familiar building blocks but introduce two vendor surfaces and more glue around typed request models. A local index is easy to run but leaves embedding and ranking decisions in the application. The chosen path keeps the observable workflow in one file, with the API envelope checked before transport status and with bounded retry handling for 429 responses.

## Run the concrete path

Set `INFRAI_API_KEY` in the environment, install `requirements.txt`, then run:

```bash
python -m src.marketplace_qa
```

The expected output contains `"order_id": "ord-17"` and an answer mentioning that parcel two is due Friday. The local decision test is:

```bash
pytest -q tests/test_marketplace_qa.py
```

It verifies that a buyer update wins a delivery question and that the vector request is constrained to the order. `src/marketplace_qa.py` is intentionally the application-shaped entry point; replace the sample documents with your seller asset, buyer update, and handoff records.

## Request shape and ADR notes

`Document` is the typed request model for the domain input. `index_documents` computes an embedding before sending vectors, and `answer_order_question` sends the resulting embedding to vector query. Every Infrai response is decoded as `{ok, data, error, metadata}` before a business error is raised, so a caller can map a rejected request to its own client response.

The collection metadata stores `kind`, `order_id`, and the passage text. That makes the returned sources useful to a support UI without inventing a second document service. The service stops at retrieval and reranking: a production application can place its own response schema or chat layer after the returned snippets.

## Going to production: Marketplace Order Qa Python

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Order Qa Python.

**Account & key**

**Marketplace Order Qa Python:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Order Qa Python: AI calls & cost**
- **Marketplace Order Qa Python:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Marketplace Order Qa Python:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
