# Demo Shop — tests

API tests for the Skyramp Demo Shop, generated with [Skyramp](https://skyramp.dev): smoke, contract, fuzz and integration tests in Python (pytest).
Each test file starts with a header naming the `skyramp generate` command that produced it.

Related repositories:
- [demoshop-backend](https://github.com/skyramp/demoshop-backend): the API under test
- [demoshop-frontend](https://github.com/skyramp/demoshop-frontend): the web UI

## Run the tests

Start the backend first (see its README; it serves on `http://localhost:8000`), then:

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install .
SKYRAMP_TEST_TOKEN=my-session pytest
```

`SKYRAMP_TEST_TOKEN` is the session ID the tests send as a bearer token. Use a fresh value for each run so that it starts from the seed data.

| File | Type | Covers |
|---|---|---|
| `tests/python/products_smoke_test.py` | smoke | `/api/v1/products` |
| `tests/python/products_contract_test.py` | contract | `/api/v1/products` |
| `tests/python/products_fuzz_test.py` | fuzz | `/api/v1/products` |
| `tests/python/products_integration_test.py` | integration | product create, read, update, delete |
| `tests/python/orders_smoke_test.py` | smoke | `/api/v1/orders` |
| `tests/python/reset_contract_test.py` | contract | `/api/v1/reset` |
