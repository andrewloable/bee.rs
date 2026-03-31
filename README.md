# 🐝 Bee.rs

**Bee.rs** is a batteries-included web framework for Rust, inspired by **Beego**. It provides routing, ORM integration, middleware, and tooling to build scalable web applications with minimal setup.

---

### ✨ Features

* 🚀 **Fast & efficient** — Built with Rust’s performance and safety.
* 🧭 **Routing system** — Simple, expressive route definitions.
* 🧩 **Middleware support** — Extensible request/response pipeline.
* 🗄️ **ORM integration** — Plug in your preferred ORM (Diesel, SeaORM, etc.).
* 🔐 **Built-in utilities** — Sessions, config, logging (planned).
* ⚙️ **CLI tooling** — Scaffolding and project management (planned).
* 📦 **Modular architecture** — Use only what you need.

---

### 📦 Installation

Add it via your terminal:
```bash
cargo add bee-rs
```

Or add it manually to your `Cargo.toml`:
```toml
[dependencies]
bee-rs = "0.1"
```

---

### 🚀 Quick Start

```rust
use bee_rs::{App, Router, get};

#[get("/")]
async fn index() -> &'static str {
    "Hello from Bee.rs 🐝"
}

#[tokio::main]
async fn main() {
    let mut app = App::new();

    app.router(|r: &mut Router| {
        r.register(index);
    });

    app.run("127.0.0.1:8080").await.unwrap();
}
```

---

### 🧱 Project Structure (Suggested)

```text
src/
├── main.rs
├── controllers/
├── models/
├── services/
├── middleware/
└── routes/
```

---

### 🔧 Configuration

Bee.rs will support flexible configuration via:
* `config.toml`
* Environment variables
* Programmatic setup

*(Coming soon)*

---

### 🧩 Ecosystem

Bee.rs is designed to work seamlessly with:
* **ORMs:** Diesel, SeaORM
* **Async runtime:** Tokio
* **Serialization:** Serde
* **Database drivers:** SQLx, Postgres, MySQL

---

### 🛣️ Roadmap

- [x] Core router + handler system
- [x] Middleware pipeline
- [ ] CLI (`bee new`, `bee generate`)
- [ ] ORM abstraction layer
- [ ] Config system
- [ ] Authentication & sessions
- [ ] Background job support
- [ ] Plugin system

---

### 🤝 Contributing

Contributions are welcome!

1.  **Fork** the repo
2.  Create a **feature branch**
3.  **Commit** your changes
4.  Open a **PR**

---

### 📄 License

**MIT License**

---

### 💡 Inspiration

Bee.rs is inspired by the simplicity and developer experience of **Beego**, bringing a similar “batteries-included” philosophy into the Rust ecosystem.
