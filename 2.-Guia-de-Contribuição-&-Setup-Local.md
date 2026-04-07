
# Guia de Contribuição & Setup Local

Este guia orienta como configurar o ambiente de desenvolvimento e manter a padronização do código. Seguir estas regras evita conflitos no Git e facilita o Code Review.

---

## Como Rodar o Projeto Localmente

A forma oficial de rodar o projeto é via **Docker**, garantindo que todos usem as mesmas versões de Python, Node e PostgreSQL.

### 1. Clonar o Repositório 
```bash
git clone git@github.com:LabSenai/gestao-ac.git # (via SSH)
cd gestao-ac
```

### 2. Configurar Variáveis de Ambiente
Copie o arquivo de exemplo para o oficial:
* Na raiz do projeto: `cp .env.example .env`
*(Peça os valores das chaves para a Gabriella no Discord/WhatsApp).*

### 3. Subir o Ambiente (Docker)
```bash
# Sobe o Banco, Backend e Frontend de uma vez
docker compose up -d --build
```
* **Frontend:** `http://localhost:5173`
* **Backend:** `http://localhost:8000`
* **Documentação API (Swagger):** `http://localhost:8000/docs`

---

## Padrões de Commit (Conventional Commits)

Para manter o histórico do Git legível, utilizamos o padrão **Conventional Commits**. Todo commit deve seguir este formato:
`tipo: descrição curta em letras minúsculas`

### Tipos mais comuns:
* `feat`: Uma nova funcionalidade (ex: `feat: rota de login`).
* `fix`: Correção de um erro/bug (ex: `fix: erro no calculo de horas`).
* `docs`: Mudanças na documentação (ex: `docs: atualiza wiki`).
* `style`: Formatação, pontos e vírgulas, etc (não afeta o código).
* `refactor`: Mudança no código que não corrige erro nem adiciona feature.

---

## Fluxo de Branches e Pull Requests

1.  **Nunca** faça commits diretos na `main` ou `dev`.
2.  Crie uma branch para sua tarefa: `git checkout -b feat/nome-da-tarefa`.
3.  Ao terminar, faça o push: `git push origin feat/nome-da-tarefa`.
4.  Abra um **Pull Request (PR)** para a branch `dev`.
5.  Aguarde a revisão de pelo menos um colega. **O merge só será feito após a aprovação.**

---

## Ferramentas Recomendadas
* **VS Code** + Extensões: *ESLint, Prettier, Python (Microsoft), Docker.*
* **Postman ou Insomnia:** Para testar os endpoints do Backend.
* **DBeaver:** Para visualizar o banco de Dados PostgreSQL.

---

## Em caso de erro...
1. Verifique os logs do Docker: `docker compose logs -f`
2. Tente resetar o ambiente: `docker compose down && docker compose up -d`
3. Se o erro persistir, pergunte, estamos aqui para colaborar.