 Pipeline Simples de CI/CD

Este repositório mostra um exemplo básico de (Integração Contínua (CI) e (Entrega Contínua (CD) usando (GitHub Actions).

 O que o pipeline faz

O arquivo `.github/workflows/main.yml` automatiza as seguintes etapas:

1. Baixar o código** – Clona o repositório para o ambiente virtual.
2. Configurar ambiente** – Simula a preparação do ambiente.
3. Testar código** – Executa testes automatizados (simulados).
4. Criar build** – Simula a criação do build do projeto.
5. Implantar (deploy)** – Simula o envio da aplicação.

 Quando ele roda
O pipeline é executado automaticamente quando:
- Há um **push** no branch `main`
- Ou quando é aberto um **pull request** para o branch `main`

---

 Este projeto demonstra como o **GitHub Actions** automatiza tarefas de desenvolvimento com **CI/CD**.

