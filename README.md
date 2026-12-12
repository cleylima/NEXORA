# NEXORA

Sistema de gestão desenvolvido em **Django** para organizar cadastros, usuários, auditoria e controle de horas extras em um único ambiente web.

## Funcionalidades

- **Cadastros** — registro e manutenção das informações operacionais da empresa.
- **Usuários** — autenticação e gestão de acesso ao sistema.
- **Horas extras** — controle de horas extras com regras de permissão próprias (`permissoes.py`).
- **Auditoria** — registro de ações para rastreabilidade do que acontece no sistema.
- **Core** — telas e regras centrais da aplicação.

## Tecnologias

- Python
- Django 6.1
- HTML, CSS e JavaScript (templates e arquivos estáticos do Django)

## Estrutura do projeto

```
NEXORA/
├── auditoria/      # registro e rastreabilidade de ações
├── cadastros/      # cadastros operacionais
├── config/         # configurações do projeto Django
├── core/           # telas e regras centrais
├── horas_extras/   # controle de horas extras e permissões
├── static/         # arquivos estáticos
├── templates/      # templates HTML
└── usuarios/       # autenticação e usuários
```

## Como executar

```bash
git clone https://github.com/cleylima/NEXORA.git
cd NEXORA
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Acesse `http://127.0.0.1:8000/` no navegador.

## Autor

**Cleyson Lima** — Desenvolvedor FullStack | Gestão de TI
[GitHub](https://github.com/cleylima) · [LinkedIn](https://www.linkedin.com/in/cleyson-l-6a0383105) · [Instagram](https://www.instagram.com/cley_lma)
