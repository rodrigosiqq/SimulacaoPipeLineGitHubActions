# Pipeline de Integração Contínua (CI) com GitHub Actions e Nginx

Este repositório contém a configuração de um pipeline de **Integração Contínua (CI)** utilizando GitHub Actions. O objetivo principal é automatizar o ambiente de testes e simular o deploy de uma aplicação web estática em um servidor web Nginx rodando em um ambiente Ubuntu.

## 🚀 Tecnologias Utilizadas

* **GitHub Actions:** Plataforma de automação e CI/CD.
* **Linux (Ubuntu Latest):** Sistema operacional do *runner* (máquina virtual do GitHub).
* **Nginx:** Servidor web de alta performance utilizado para servir o arquivo HTML.
* **Node.js (v18):** Ambiente de execução configurado para futuras integrações de build/testes.

---

## 📁 Estrutura do Projeto

Para que o pipeline funcione corretamente, certifique-se de que a estrutura de pastas do repositório siga o padrão esperado pelo workflow:

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml               # Arquivo de configuração da pipeline
└── pipelineExpl/
    └── htmlProjectCSS-DIO.html  # Arquivo HTML do projeto a ser publicado
