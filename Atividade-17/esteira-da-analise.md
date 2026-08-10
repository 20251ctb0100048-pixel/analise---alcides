# Esteira da Análise - BiblioTech

**Aluno:** Alcides Diniz Veiga

## Funcionalidade 1: Emprestar livro

- **1. Fala do cliente:** "Quando um aluno quiser levar um livro, eu preciso registrar o empréstimo para saber quem está com ele e quando deve devolver."

- **2. História de usuário:** Como bibliotecário, quero registrar o empréstimo de um livro para um leitor, para saber quem está com o livro e quando ele deve ser devolvido.

- **3. Requisito:** RF01 - O sistema deve permitir que o bibliotecário registre o empréstimo de um livro para um leitor.

- **4. Caso de uso (RF01):** Ator Bibliotecário → "Emprestar livro"

## Funcionalidade 2: Renovar empréstimo

- **1. Fala do cliente:** "Às vezes o aluno ainda precisa do livro e não terminou de ler. Eu queria conseguir renovar o empréstimo pelo sistema."

- **2. História de usuário:** Como bibliotecário, quero renovar o empréstimo de um livro para um leitor, para que ele possa continuar usando o livro por mais tempo.

- **3. Requisito:** RF02 - O sistema deve permitir que o bibliotecário renove o empréstimo de um livro para um leitor.

- **4. Caso de uso (RF02):** Ator Bibliotecário → "Renovar empréstimo"

## Rastreabilidade

| Caso de uso | Requisito | Fala do cliente |
|---|---|---|
| Emprestar livro | RF01 | "Quando um aluno quiser levar um livro, eu preciso registrar o empréstimo para saber quem está com ele e quando deve devolver." |
| Renovar empréstimo | RF02 | "Às vezes o aluno ainda precisa do livro e não terminou de ler. Eu queria conseguir renovar o empréstimo pelo sistema." |
## Relacionamento entre casos de uso

- **Tipo:** `«include»`
- **Entre:** Emprestar livro → Identificar leitor
- **Também:** Renovar empréstimo → Identificar leitor

Escolhi o `«include»` porque identificar o leitor é necessário para fazer o empréstimo ou renovar o empréstimo. Não é algo que acontece só de vez em quando.
## Autoavaliação

**Conceito pretendido:** A

- **Esteira da análise:** fiz as duas etapas seguindo a ordem que foi passada na aula.
- **Diagrama e notação:** vou colocar os atores fora do sistema e os casos de uso dentro da fronteira.
- **Rastreabilidade:** mostrei de onde vieram os requisitos e os casos de uso.
- **Organização:** deixei os arquivos separados dentro da pasta Atividade-17.