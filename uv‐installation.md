# 🌐 Using `uv` in This Project

We use [`uv`](https://docs.astral.sh/uv/) as our package and environment manager for this project. It is a fast, modern replacement for `pip` and `virtualenv`, with built-in support for creating virtual environments and managing dependencies.

---

## For installation instructions and more details:
📖 [https://docs.astral.sh/uv/](https://docs.astral.sh/uv/)

## 🧰 How We Use `uv`

- To **create** and **activate** a virtual environment (the command used to create the project environment):
  ```bash
  uv venv -p 3.9
  source .venv/bin/activate  # or .venv\Scripts\activate on Windows
  ```

- To **install project dependencies**:
  ```bash
  uv pip install -r requirements.txt
  ```

- To **install a package by itself
  ```bash
  uv pip install package
  ```

- To **install multiple packages at once
  ```bash
  uv pip install package1 package2 package3
  ```

- To **freeze** current packages for reproducibility:
  ```bash
  uv pip freeze > requirements.txt
  ```
