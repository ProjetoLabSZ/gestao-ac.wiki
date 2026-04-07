# Roadmap de Desenvolvimento

O progresso é dividido em marcos focados na eficiência da Secretaria e na precisão da Coordenação.

---

## Milestone 1: Fundação & Acesso
**Objetivo:** Autenticação e diferenciação de perfis (Admin/Secretaria/Coord).

* [ ] **[BACK]** Models SQLModel (User, Role, Student, Activity).
* [ ] **[BACK]** Login com Diferenciação de Nível de Acesso (RBAC).
* [ ] **[FRONT]** Layout Base com Painel Administrativo (Shadcn/UI).
* [ ] **[FRONT]** Tela de Login e Gestão de Usuários (Secretaria/Coordenador).
* [ ] **[GESTÃO]** Mapeamento do fluxo de trabalho atual da Secretaria FATESG.

---

## Milestone 2: Entrada de Dados & Upload
**Objetivo:** Permitir que a Secretaria cadastre alunos e anexe certificados.

* [ ] **[BACK]** Service de Upload e armazenamento de arquivos.
* [ ] **[BACK]** CRUD de Alunos (Cadastro de nome, matrícula e curso).
* [ ] **[FRONT]** Tela de Listagem de Alunos com busca.
* [ ] **[FRONT]** Formulário de Cadastro de Atividade (Input de horas + Categoria).

---

## Milestone 3: Inteligência de Cálculo & Revisão
**Objetivo:** O sistema calcula as horas e o coordenador valida.

* [ ] **[BACK]** Engine de Cálculo (Lógica de equivalência por categoria).
* [ ] **[BACK]** Endpoint de Deferimento/Indeferimento com log de quem aprovou.
* [ ] **[FRONT]** Tela de Revisão (Visualização do PDF lado a lado com o cálculo sugerido).
* [ ] **[FRONT]** Dashboard de Status (Pendentes de Aprovação vs. Concluídos).

---

## Milestone 4: Relatórios & Auditoria
**Objetivo:** Saída de dados e fechamento do processo.

* [ ] **[GERAL]** Geração do Relatório de Integralização por Aluno (PDF).
* [ ] **[GESTÃO]** Simulação de fluxo real com a Secretaria.
* [ ] **[DOCS]** Manual de Operação para Secretaria e Coordenação.