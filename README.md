# 🛒 Desafio de QA: Planejamento de Testes de E-commerce (SwagLabs)

![Status] https://img.shields.io/badge/Status-Conclu%C3%ADdo-green
![Skill] https://img.shields.io/badge/Skill-Manual%20Testing-blue
![Methodology] https://img.shields.io/badge/Methodology-Agile%20%2F%20Scrum-orange

## 📝 Sobre o Projeto
Este repositório contém a entrega do desafio de projeto focado em **Testes Manuais Funcionais** e **Processos Ágeis**. 
O objetivo foi simular o dia a dia de um QA (Quality Assurance) dentro de um time Scrum, definindo fluxos de trabalho e planejando testes para a loja virtual **SwagLabs Shopping**.

O projeto aborda desde a concepção de histórias de usuário até a escrita de casos de teste utilizando BDD.

## 📂 Entregas e Artefatos
O documento principal (`projeto_qa_swaglabs.pdf`) contém:

* **Fluxos de Trabalho:** Definição de workflow de tarefas e Ciclo de Vida do Bug (Bug Lifecycle).
* **User Stories:** Criação de histórias com critérios de aceite focados no usuário.
* **Plano de Testes:**
    * 2 Casos de Teste "Step-by-Step" (Passo a passo).
    * 2 Casos de Teste utilizando BDD (Gherkin).
* **Mind Map:** Estrutura mental para planejamento de testes da funcionalidade de Login.

## 🛠️ Ferramentas e Tecnologias
* **Jira Software:** Simulação de gestão de backlog e bugs.
* **Confluence:** Documentação colaborativa.
* **Mind Maps:** Organização de ideias e cenários.
* **Gherkin (BDD):** Escrita de cenários comportamentais (Given/When/Then).
* **Git/GitHub:** Versionamento e entrega da documentação.

## 🧪 Exemplo de Cenário BDD
Um dos cenários desenvolvidos para a funcionalidade de compra:

```gherkin
Feature: Checkout
  Scenario: Tentar finalizar compra sem produtos
    Given que estou logado na loja SwagLabs
    And meu carrinho de compras está vazio
    When clico no ícone do carrinho
    Then o botão de "Checkout" deve estar desabilitado

---

### Passo 2: Criando o arquivo no Linux Mint (Via Terminal)

Vamos fazer isso do jeito "Dev", usando o terminal que você já conhece.

1.  **Abra o terminal** (`Ctrl` + `Alt` + `T`).
2.  **Navegue até a pasta do seu projeto** (se já não estiver nela):
    ```bash
    cd projeto-qa-swaglabs
    ```
3.  **Crie e abra o arquivo** usando o editor `nano`:
    ```bash
    nano README.md
    ```
4.  **Cole o conteúdo:**
    * Copie o código Markdown que eu coloquei no "Passo 1" acima.
    * No terminal, clique com o botão direito do mouse e escolha **Colar** (ou use `Ctrl` + `Shift` + `V`).
    * *Dica:* Edite onde diz "[Seu Nome]" para o seu nome real.
5.  **Salve e Saia:**
    * Pressione `Ctrl` + `O` (letra O) para salvar.
    * Pressione `Enter` para confirmar o nome do arquivo.
    * Pressione `Ctrl` + `X` para sair do editor.

---

### Passo 3: Enviando para o GitHub

Agora que o arquivo foi criado, precisamos enviar essa atualização para a nuvem.

Rode estes comandos na sequência:

```bash
# 1. Adiciona o novo arquivo à área de preparação
git add README.md

# 2. Salva a alteração com uma mensagem
git commit -m "Adiciona documentação README do projeto"

# 3. Envia para o GitHub
git push
