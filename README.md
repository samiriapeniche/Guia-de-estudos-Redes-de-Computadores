# 🌐 Guia de Estudos: Redes de Computadores

> Caderno temático desenvolvido com o auxílio do **NotebookLM** e Engenharia de Prompts, focado nos fundamentos, arquiteturas e protocolos de redes de computadores.

---

## 📌 1. Contexto e Objetivos

### **Assunto Escolhido**
Redes de Computadores (Arquitetura de Redes, Modelos OSI e TCP/IP, Endereçamento IP / Sub-redes, Roteamento e Protocolos para IoT).

### **Objetivos de Estudo**
* **Compreender a Arquitetura Fundamental:** Mapear e entender o funcionamento das camadas do modelo OSI e da pilha TCP/IP com base em literatura clássica.
* **Analisar Protocolos de Roteamento:** Comparar protocolos de vetor de distâncias (RIP) e estado de enlace (OSPF) para tomada de decisão em redes locais e corporativas.
* **Explorar Protocolos de Comunicação para IoT:** Compreender as particularidades, restrições e casos de uso dos protocolos mais comuns em ecossistemas de Internet das Coisas.
* **Aplicar Inteligência Artificial no Aprendizado:** Utilizar o **NotebookLM** para sintetizar conteúdos de livros texto, artigos técnicos e guias de mercado, criando resumos e glossários práticos.

---

## 📚 2. Curadoria de Fontes

Fontes selecionadas e carregadas no NotebookLM para embasamento técnico do caderno:

1. **Redes de Computadores (Andrew S. Tanenbaum)**
   * **Tipo:** Livro Didático / PDF
   * **Descrição:** Referência bibliográfica fundamental cobrindo a arquitetura em camadas (Modelos OSI e TCP/IP), camada física, enlace, rede, transporte e aplicação.

2. **Compreendendo os protocolos de comunicação de IoT mais comuns**
   * **Tipo:** Artigo Técnico / Publicação (Wonderful PCB)
   * **Descrição:** Guia comparativo focado nos protocolos de comunicação utilizados em projetos e dispositivos de Internet das Coisas (como MQTT, CoAP, Zigbee e LoRaWAN).

3. **Protocolo RIP x OSPF: Quando Usar Cada Um?**
   * **Tipo:** Artigo Técnico / Publicação (Eletronet)
   * **Descrição:** Análise prática sobre o funcionamento, métricas, convergência e cenários de aplicação dos protocolos de roteamento dinâmico interior (RIP e OSPF).

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Esta seção registra as interações de engenharia de prompt realizadas com a IA, documentando desafios e o refinamento do raciocínio até alcançar respostas precisas.

### **Prompt 1: Comparativo de Protocolos de Roteamento (RIP vs. OSPF)**
* **Pergunta Estratégica:**
  > *"Com base nas fontes carregadas (em especial o artigo da Eletronet e o livro do Tanenbaum), crie uma tabela comparativa entre o protocolo RIP e o OSPF detalhando métrica, tipo de algoritmo, tamanho de rede recomendado e velocidade de convergência."*
* **Resultado Obtido:** A IA listou os conceitos gerais, mas tratou a métrica do RIP apenas como "número de saltos", sem especificar a limitação máxima de 15 saltos.
* **Dificuldade/Ajuste (Troubleshooting):** Faltou detalhar a limitação prática do RIP para redes de grande porte.
* **Prompt Refinado (Iteração):**
  > *"Refine a tabela adicionando a limitação máxima de saltos do RIP (15 saltos) e explique por que o OSPF é mais indicado para redes corporativas escaláveis com base no conceito de áreas."*

### **Prompt 2: Protocolos de Comunicação em IoT**
* **Pergunta Estratégica:**
  > *"Quais são os principais protocolos de comunicação em IoT apresentados na fonte da Wonderful PCB e como eles se diferenciam quanto ao consumo de energia e alcance?"*
* **Resultado Obtido:** A IA misturou protocolos de camada de aplicação (como MQTT) com protocolos de camada física/enlace (como LoRaWAN e Zigbee) sem categorizá-los.
* **Dificuldade/Ajuste (Troubleshooting):** Resposta confusa sobre em qual nível da pilha de protocolos cada tecnologia de IoT atua.
* **Prompt Refinado (Iteração):**
  > *"Reorganize a resposta separando os protocolos de IoT em duas categorias: 1) Protocolos de Rede/Transporte sem fio (curto e longo alcance); 2) Protocolos de Mensageria/Aplicação (ex: MQTT vs CoAP)."*

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 📄 Resumo Estruturado

#### A. Arquitetura de Redes (Tanenbaum)
* **Modelo OSI (7 Camadas):** Separação conceitual das funções de rede (Física, Enlace, Rede, Transporte, Sessão, Apresentação e Aplicação).
* **Modelo TCP/IP (4 Camadas):** Modelo prático adotado na Internet (Acesso à Rede, Inter-rede, Transporte e Aplicação).

#### B. Roteamento Dinâmico (RIP x OSPF)
* **RIP (Routing Information Protocol):** Utiliza vetor de distâncias (algoritmo Bellman-Ford) e métrica baseada em contagem de saltos (máximo 15). Indicado para redes pequenas e simples.
* **OSPF (Open Shortest Path First):** Utiliza estado de enlace (algoritmo Dijkstra / Shortest Path First) e métrica baseada em custo/largura de banda. Suporta divisão por áreas e rápida convergência para redes complexas.

#### C. Protocolos para IoT
* **Mensageria em IoT:**
  * **MQTT:** Modelo publica/subscreve (Pub/Sub), leve, rodando sobre TCP.
  * **CoAP:** Modelo cliente/servidor focado em dispositivos muito restritos, rodando sobre UDP.
* **Conectividade:**
  * **Curto Alcance / Baixa Potência:** Zigbee, Bluetooth LE (BLE).
  * **Longo Alcance / Baixa Potência (LPWAN):** LoRaWAN, NB-IoT.

---

### 📚 Glossário de Conceitos

| Termo | Definição |
| :--- | :--- |
| **Hops (Saltos)** | Número de roteadores que um pacote precisa atravessar para atingir a rede de destino. |
| **Convergência** | Tempo necessário para que todos os roteadores de uma rede atualizem suas tabelas após uma mudança de topologia. |
| **State-Link (Estado de Enlace)** | Técnica de roteamento onde cada roteador possui um mapa completo da topologia da rede. |
| **Pub/Sub (Publish/Subscribe)** | Padrão de arquitetura de mensagens onde seletores e receptores não se comunicam diretamente, utilizando um intermediário (Broker). |
| **LPWAN** | Redes de longa distância e baixo consumo de energia projetadas para conectar dispositivos de IoT. |

---

### ⚡ Prompts Reutilizáveis para Revisão Futura

Utilize estes prompts prontos para realizar revisões e testes práticos com IA:

1. **Prompt de Estudo de Caso (Escolha de Protocolo de Roteamento):**
   ```text
   Atue como um Engenheiro de Redes. Dado um cenário onde uma empresa expandiu de 2 filiais para 15 filiais com links de fibra e rádio, explique passo a passo o processo de migração do protocolo RIP para o OSPF, justificando os benefícios técnicos.
