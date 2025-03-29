# 🌐 Using `uv` in This Project

We use [`uv`](https://docs.astral.sh/uv/) as our package and environment manager for this project. It is a fast, modern replacement for `pip` and `virtualenv`, with built-in support for creating virtual environments and managing dependencies.

---

## 🧰 How We Use `uv`

- To **create** and **activate** a virtual environment:
  ```bash
  uv venv .venv
  source .venv/bin/activate  # or .venv\Scripts\activate on Windows
  ```

- To **install project dependencies**:
  ```bash
  uv pip install -r requirements.txt
  ```

- To **freeze** current packages for reproducibility:
  ```bash
  uv pip freeze > requirements.txt
  ```

For more details, refer to the official documentation:  
📖 [https://docs.astral.sh/uv/](https://docs.astral.sh/uv/)
