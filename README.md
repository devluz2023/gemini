# 🤖 Gemini AI - Contextual Chat & Embedding System

Este repositório contém a implementação prática de um assistente de conversação inteligente integrado à API do Google Gemini utilizando o ecossistema Node.js. O projeto vai além do consumo simples de uma API de LLM, demonstrando a aplicação de técnicas de **RAG (Retrieval-Augmented Generation)** e **Embeddings** para injetar contextos e regras de negócio específicas diretamente na memória do chat.

---

## 🏗️ Arquitetura e Estrutura do Projeto

O sistema está estruturado de forma modular para gerenciar o fluxo da conversa, o tratamento de dados e a interface do usuário:

### 🧩 1. Núcleo de Inteligência Artificial (Backend)
* **`app.js`:** Ponto de entrada do servidor Node.js que orquestra as rotas, chamadas e regras principais da aplicação.
* **`inicializaChat.js`:** Script responsável por configurar os parâmetros de engenharia de prompt (*System Instructions*), temperatura e tokens para a inicialização segura do modelo Gemini.
* **`chat.js`:** Gerenciador do fluxo de conversação contínua, mantendo o histórico do chat ativo e processando as interações em tempo real.
* **`embedding.js`:** Módulo focado na vetorização de textos (geração de *embeddings*). Essencial para realizar buscas semânticas eficientes e recuperar trechos relevantes de documentos de suporte antes de enviar a resposta ao modelo.

### 📚 2. Base de Conhecimento & Contexto Local (Mecanismo RAG)
O assistente utiliza arquivos de texto estruturados para simular o atendimento focado em um domínio de negócio específico (regras de pacotes de viagens e diretrizes internas):
* **`Pacotes_EUA.txt` / `Pacotes_Argentina.txt`:** Catálogos de dados estruturados consumidos pelo sistema para responder sobre itinerários, preços e disponibilidades.
* **`Politicas.txt`:** Regras, restrições e termos de conformidade que o modelo deve respeitar obrigatoriamente durante a interação com o usuário final.

### 💻 3. Interface e Camada Web
* **`templates/`:** Contém as estruturas de visualização (HTML) das telas do chat.
* **`static/`:** Arquivos de estilização (CSS) e scripts de comportamento do lado do cliente (front-end).

---

## 🛠️ Stack Tecnológica

* [cite_start]**Ambiente de Execução:** Node.js 
* [cite_start]**Linguagem Principal:** JavaScript / ES6+ 
* **Integração de IA:** Google Gemini API (SDK Oficial)
* **Gerenciamento de Dependências:** npm / `package.json`

---

## 🚀 Conceitos de IA Demonstrados Neste Projeto

1. **Retrieval-Augmented Generation (RAG):** Capacidade de munir um modelo de linguagem pública com informações de uma base de dados privada e local sem a necessidade de realizar um *fine-tuning* caro.
2. **Embeddings Matemáticos:** Uso de vetores para mapear a proximidade semântica entre as dúvidas do usuário e as respostas contidas nos documentos locais.
3. **Gerenciamento de Estado de Chat:** Manutenção de contexto histórico de sessões em aplicações assíncronas de IA.

---
📫 **Contato & Conexões:** [LinkedIn](https://linkedin.com/in/fabiojdluz/) | [Medium](https://medium.com/@fabio.jdluz)
