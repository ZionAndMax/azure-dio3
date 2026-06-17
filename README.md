# Arquitetando e Desenvolvendo uma Aplicação Serverless no Azure ⚡

Este repositório contém a documentação e arquitetura de um projeto baseado inteiramente no modelo de computação **Serverless (Sem Servidor)** utilizando o ecossistema da **Microsoft Azure**.

O principal objetivo deste projeto é construir uma solução altamente escalável, orientada a eventos e de baixo custo, onde a preocupação com o provisionamento, gerenciamento, atualização e escala de servidores é delegada 100% para o provedor de nuvem.

---

## 🎯 O que estamos fazendo?

Estamos desenhando e implementando uma aplicação moderna baseada em microserviços e funções independentes. No modelo tradicional ou mesmo no modelo PaaS padrão, mantemos um servidor (ou um plano de computação) ligado 24 horas por dia, pagando pelo tempo ocioso mesmo se ninguém estiver acessando o sistema.

Com a arquitetura **Serverless**, nós mudamos completamente o paradigma:
* **Escala de Zero a Infinito:** Se a aplicação não receber requisições, nenhuma linha de código computacional é executada e o custo é **zero**. Se houver um pico repentino de milhares de acessos, a infraestrutura escala instantaneamente para absorver a demanda.
* **Orientação a Eventos:** O código não fica rodando em loop. Ele "acorda", processa uma tarefa específica baseada em um gatilho (como uma requisição HTTP, a chegada de uma mensagem em uma fila ou o upload de um arquivo) e "morre" logo em seguida.
* **Cobrança por Consumo Real:** O pagamento é calculado com base no número de execuções e no tempo de processamento em milissegundos.

---

## 🏗️ Arquitetura da Solução

Para construir esse ecossistema Serverless completo, a aplicação foi estruturada utilizando os seguintes serviços nativos da Azure:

### 1. Azure Functions (Computação Baseada em Eventos)
O núcleo lógico da nossa aplicação. Em vez de uma API única monolítica, dividimos nossas regras de negócio em funções isoladas de propósito único (Ex: `CriarPedido`, `EnviarEmailNotificacao`, `ProcessarPagamento`). Elas utilizam *Triggers* (Gatilhos HTTP, Timers ou Filas) para saber exatamente quando devem executar.

### 2. Azure Cosmos DB (Banco de Dados NoSQL Serverless)
Para manter o ecossistema 100% sem servidor, utilizamos o Azure Cosmos DB no modo *Serverless*. Ele é um banco de dados NoSQL multi-modelo de baixíssima latência e distribuição global. Neste modo, pagamos estritamente pelas Unidades de Requisição (RUs) consumidas pelas operações de leitura e escrita, sem taxas fixas de provisionamento.

### 3. Azure Blob Storage & Azure Static Web Apps (Hospedagem Estática)
A interface frontend (desenvolvida em React, Vue, Angular ou HTML/JS puro) não precisa de um servidor web robusto para ser servida. Ela é compilada e hospedada diretamente como arquivos estáticos de altíssima performance no Azure Static Web Apps ou Blob Storage, reduzindo drasticamente os custos de entrega de interface.

### 4. Azure Storage Queues / Event Grid (Mensageria e Desacoplamento)
Para garantir a resiliência do sistema, as funções comunicam-se de forma assíncrona. Quando um evento acontece, uma mensagem é postada em uma fila. Isso evita que uma falha em um serviço derrube o sistema inteiro, criando uma arquitetura tolerante a falhas.

---

## 🔄 Fluxo de Funcionamento (Como tudo se conecta)

1. **Gatilho de Entrada:** O usuário interage com o Frontend estático e faz uma ação (Ex: realiza uma compra). Isso dispara uma requisição HTTP para o **Azure Functions**.
2. **Processamento Inicial:** A função recebe os dados, valida a requisição e grava as informações de forma ultra rápida no **Azure Cosmos DB**.
3. **Comunicação Assíncrona:** Para não deixar o usuário esperando, a primeira função coloca uma mensagem na fila do **Azure Storage Queue** dizendo "pedido_criado" e encerra sua execução.
4. **Processamento em Segundo Plano:** Uma segunda função, que estava "dormindo", é acordada pelo gatilho da fila. Ela pega a mensagem, processa o pagamento ou dispara um e-mail de confirmação e finaliza.
5. **Resultado:** Todo o ciclo aconteceu em segundos, escalou de forma independente para cada etapa e consumiu recursos computacionais apenas no exato momento de cada clique.

---

## 🛠️ Conceitos e Aprendizados Adquiridos

* **Arquitetura Orientada a Eventos (EDA):** Criação de sistemas desacoplados e resilientes usando filas e tópicos.
* **FaaS (Function as a Service):** Desenvolvimento focado estritamente no código da regra de negócio, ignorando configurações de infraestrutura e sistema operacional.
* **Otimização Extrema de Custos (FinOps):** Modelagem de arquiteturas focadas em pay-per-use, eliminando o desperdício de servidores ociosos.
* **Microserviços Granulares:** Entendimento de como quebrar uma aplicação complexa em pequenas funções independentes de fácil manutenção.
