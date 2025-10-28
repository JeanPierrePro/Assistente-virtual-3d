# MANIFESTO DA PROVA DE AVALIAÇÃO FINAL

## 1. Título do Projeto
**Assistente Virtual 3D Pedagógico com Inteligência Artificial (AI)**

<hr>

## 2. Conceito Central

O projeto propõe o desenvolvimento de um **assistente virtual na forma de um modelo 3D interativo**, potenciado por Inteligência Artificial (AI), que servirá como uma ferramenta de **avaliação e apoio pedagógico**. O objetivo final é proporcionar uma experiência de aprendizagem imersiva, personalizada e eficaz.

### **Fins Pedagógicos:**

* Fornecer explicações detalhadas e *feedback* formativo em tempo real.
* Conduzir sessões de avaliação interativas e adaptativas.
* Ajustar a complexidade do conteúdo ou o estilo de comunicação com base no desempenho do utilizador (via lógica de AI).

<hr>

## 3. Metodologia de Desenvolvimento e Arquitetura

O sistema será construído modularmente, com foco na integração da renderização 3D, lógica de AI, e um invólucro de aplicação desktop.

### **3.1. Arquitetura Proposta**

1.  **Modelo 3D/Motor de Visualização (Frontend 3D):** Renderização e animação do assistente.
2.  **Lógica da Aplicação (Backend/Integração):** Gestão da comunicação entre todos os módulos.
3.  **Interface de Utilizador (Shell Desktop):** A camada visual de controlo e o invólucro instalável.
4.  **Motor de AI e Dados:** Lógica de processamento de linguagem natural (PLN), resposta e gestão de dados pedagógicos.

### **3.2. Fluxo de Trabalho e Ferramentas**

| Etapa | Ferramenta(s) | Descrição e Justificativa |
| :--- | :--- | :--- |
| **Modelagem e Animação 3D** | **Blender** | Criação do modelo 3D, texturização e animações. Exportação em formato compatível com o motor de jogo. |
| **Motor de Visualização 3D** | **Unity (com C#)** | Integração do modelo 3D, *scripting* para interação (ex: sincronização labial, acionamento de gestos) e gestão da cena 3D. |
| **Interface Desktop (Wrapper Instalável)** | **Electron, VS Code** | **Electron** será utilizado para criar o *wrapper* multiplataforma (Windows/macOS/Linux), garantindo que a aplicação seja **instalável na máquina**. Utilizará HTML/CSS/JavaScript para a interface de controlo e para hospedar o conteúdo do Unity. |
| **Base de Dados** | **MongoDB / Firebase** | Escolha de bases de dados **NoSQL** pela flexibilidade. <br> • **MongoDB:** Armazenamento estruturado de conteúdo pedagógico (perguntas, currículo, etc.) e histórico de sessões. <br> • **Firebase:** Possível uso para autenticação, dados em tempo real ou armazenamento de *logs* não estruturados. |
| **Integração e Código** | **C#, JavaScript (Node.js)** | **C\#** para a lógica 3D no Unity e **JavaScript/Node.js** (dentro do Electron) para a comunicação com as APIs externas (AI) e as bases de dados. |

<hr>

## 4. Desafios Previstos

O desafio crucial será a **integração interprocessual** e a sincronização em tempo real:
1.  Comunicação fluída e de baixa latência entre o ambiente 3D do Unity e o *shell* do Electron.
2.  Garantir a estabilidade da aplicação desktop com a renderização gráfica intensa do 3D.
3.  Otimização das consultas de AI e da base de dados para *feedback* instantâneo.

<hr>

## 5. Critérios de Avaliação (KPIs do Projeto)

<ol>
    <li>**Funcionalidade da AI:** O assistente deve demonstrar capacidade de resposta coerente e com relevância pedagógica, utilizando o motor de AI integrado.</li>
    <li>**Integração Técnica:** Sucesso na comunicação bidirecional entre o **Unity** e o **Electron**, e o acesso estável às bases de dados.</li>
    <li>**Usabilidade e Instalação:** A interface (desenvolvida com Electron) deve ser intuitiva, e a aplicação final deve ser empacotada e instalável como um executável.</li>
    <li>**Qualidade 3D:** O modelo do Blender deve estar bem animado e visualmente coerente no motor Unity.</li>
</ol>