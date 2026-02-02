This project implements an AI-powered Text-to-SQL agent that enables users to query relational databases using natural language.

The system uses LLM-driven agentic reasoning to understand user intent, automatically inspect database schemas, generate optimized SQL queries, and validate them before execution. It supports multiple databases (PostgreSQL, MySQL, SQLite) and is designed with security, accuracy, and explainability in mind.

The application includes:

- A FastAPI backend for query generation and execution

- A Streamlit UI for interactive querying

- LangGraph-based agent workflows for schema reasoning, SQL generation, and validation

- Built-in protections against unsafe or unauthorized queries

This project demonstrates real-world usage of Generative AI + agentic workflows for developer productivity and analytics use cases.