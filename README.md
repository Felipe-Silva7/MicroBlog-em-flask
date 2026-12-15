# MicroBlog em Flask

Microblog construído para estudar o Flask: rotas, templates, formulários e banco de dados com SQLAlchemy.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

## O que pratiquei

- Estrutura de app Flask com `config.py` e pacote `app/`.
- Templates Jinja2 com herança de layout.
- Formulário de login com Flask-WTF e validação.
- Models com SQLAlchemy 2.0 (tipagem `Mapped`) e migrações com Flask-Migrate.

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows (Linux/macOS: source .venv/bin/activate)
pip install flask flask-wtf flask-sqlalchemy flask-migrate
flask --app microblog db upgrade
flask --app microblog run
```

---

Projeto de estudo · [Felipe Silva](https://felipedev-portfolio.vercel.app)
