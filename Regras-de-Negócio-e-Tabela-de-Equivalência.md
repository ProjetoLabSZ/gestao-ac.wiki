# Regras de Negócio e Tabela de Equivalência

Esta página documenta a lógica de processamento das Atividades Complementares realizada pela **Secretaria** e pela **Coordenação**.

> **⚠️ Fonte:** Regulamento de AC da **FATESG (2017) | Pode mudar, dependendo de documentações e feedbacks futuros**. 
> Foco: Automação do cálculo para redução de erro humano na inserção manual.

---

## Papéis e Permissões
1.  **Secretaria:** Responsável por cadastrar o aluno e fazer o upload do certificado.
2.  **Coordenador:** Responsável por revisar a análise do sistema e Deferir/Indeferir as horas.

---

## Lógica de Cálculo (Algoritmo do Sistema)
O sistema sugere o aproveitamento baseado na categoria:
`Horas_Sugeridas = Mínimo entre (Horas_Digitadas * Coeficiente) e o Limite_da_Categoria`

---

## Tabela de Referência (Rascunho)

| Categoria | Coeficiente | Limite Máximo | Papel da Secretaria |
| :--- | :---: | :---: | :--- |
| **Cursos de Extensão** | 1.0 | 40h | Conferir se o curso tem relação com o eixo. |
| **Monitoria** | 0.5 | 20h | Validar semestre da monitoria. |
| **Palestras/Eventos** | 2h/evento | 20h | Contar número de certificados anexados. |
| **Estágio (Extra)** | 0.1 | 60h | Calcular 10% da carga horária total do estágio. |

---

## Fluxo de Trabalho Interno
1.  **Cadastro (Secretaria):** Insere a lista de alunos e anexa os PDFs de .
2.  **Análise Automática:** O sistema aplica a regra do Documento e exibe o "Cálculo Sugerido".
3.  **Validação (Coordenador):** Valida ou altera o cálculo sugerido.
4.  **Integralização:** O sistema gera o histórico consolidado do aluno para arquivo.