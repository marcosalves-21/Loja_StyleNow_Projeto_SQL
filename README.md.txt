# 💻 Experiência Prática 4: Implementação e Manipulação de Dados SQL - Loja StyleNow

## 📌 Descrição do Projeto

Este repositório contém os scripts SQL necessários para implementar o **Modelo Lógico Normalizado** (3FN) da Loja Virtual de Roupas e Acessórios **"StyleNow"**.

O objetivo desta atividade é demonstrar a aplicação da **Linguagem de Manipulação de Dados (DML)**, incluindo comandos de inserção, consulta, atualização e exclusão, garantindo a integridade referencial do banco de dados.

## 💾 Estrutura e Arquivos

O projeto é dividido em quatro scripts SQL principais, que devem ser executados na ordem numérica:

| Arquivo | Conteúdo | Objetivo |
| :--- | :--- | :--- |
| **`01_ddl_criacao_tabelas.sql`** | DDL (Data Definition Language) | Criação do esquema (`CREATE DATABASE`) e de todas as 6 tabelas (`CREATE TABLE`) com a definição de chaves primárias (PK), chaves estrangeiras (FK) e restrições de integridade. |
| **`02_dml_insercao_dados.sql`** | DML (Data Manipulation Language) | Comandos `INSERT` para popular as tabelas principais (`CLIENTE`, `PRODUTO`, `PEDIDO`, etc.) com dados iniciais coerentes. |
| **`03_dml_consultas_select.sql`** | DML (Consultas) | Comandos `SELECT` utilizando filtros (`WHERE`), ordenação (`ORDER BY`), e junções (`JOIN`) para extração de informações estratégicas. |
| **`04_dml_update_delete.sql`** | DML (Atualização e Exclusão) | Comandos `UPDATE` e `DELETE` com condições (`WHERE`), demonstrando a manipulação segura dos dados e respeitando as regras de integridade. |

## ⚙️ Instruções de Execução

Para replicar o banco de dados em seu ambiente (MySQL, PostgreSQL, SQL Server ou outro), siga a ordem abaixo:

1.  **Criação da Estrutura:** Execute o script **`01_ddl_criacao_tabelas.sql`** para criar o banco de dados e todas as tabelas.
2.  **Inserção de Dados:** Execute o script **`02_dml_insercao_dados.sql`** para popular as tabelas.
3.  **Testes de Consulta:** Execute o script **`03_dml_consultas_select.sql`** para visualizar o resultado das consultas.
4.  **Testes de Manipulação:** Execute o script **`04_dml_update_delete.sql`** para verificar a correta aplicação das regras de UPDATE e DELETE.

---