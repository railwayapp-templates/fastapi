# `graphql-complexity` Playground 🚀

A live, interactive environment to explore the [**graphql-complexity**](https://github.com/Checho3388/graphql-complexity) library in action.

This playground is a single static page. Python runs in your browser through [Pyodide](https://pyodide.org) (WebAssembly) and installs `graphql-complexity` from PyPI, so there is no server to host or keep alive. Edit the schema and query, pick an estimator and a limit, and see the cost breakdown.

---

## ⚡ Live Demo
No installation required. You can access the hosted GraphiQL interface directly:

👉 **[Launch Playground](https://checho3388.github.io/graphql-complexity-playground/)**

To run locally: `python -m http.server` and open <http://localhost:8000>.

---

## 🧐 What is this for?
In GraphQL, a single query can be deeply nested or request a massive amount of data, potentially leading to "Denial of Service" (DoS) scenarios. 

`graphql-complexity` protects your server by:
1.  **Parsing** the incoming query.
2.  **Calculating** a "cost" based on field depth and multipliers.
3.  **Rejecting** the query before execution if it exceeds your defined limit.
