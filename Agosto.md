## 🌿 AGOSTO – Pesquisa, Arquitetura e Primeiros Testes

<div align"justify">

## 🟦 **Visão Geral do Mês**

📡 *Sensores definidos*  
🧠 *Arquitetura criada*  
⚙️ *Firmware estruturado*  
📊 *Estatísticas implementadas*  
🚨 *Outliers detectados e armazenados*

## 📅 **Semana 1 — Definição do Projeto e Arquitetura (01–07/08)**

### 🎯 Objetivo  
Planejar o sistema, definir sensores e estruturar a arquitetura.

### 🔧 Decisões  
- Arduino Uno/Nano  
- Sistema modular, autônomo e de baixo custo  

### 🌡️ Sensores  
- DHT11  
- HD-38  
- Módulo SD  

### 📝 Atividades  
- Pesquisa inicial  
- Proposta escrita  
- Primeiros diagramas

## 📊 **Diagrama — Arquitetura Inicial**

```mermaid
flowchart LR
    A[Sensores] --> B[(Arduino Uno/Nano)]
    B --> C[Processamento de Dados]
    C --> D[Estatísticas: Média / Desvio / Quartis / IQR]
    D --> E[Detecção de Outliers]
    E --> F[Registro no SD]
    F --> G[Saída Serial]

    A --> A1[DHT11]
    A --> A2[HD-38]
```
## 📅 **Semana 2 — Organização da Plataforma e Início da Programação (08–14/08)**

### 💻 Implementações  
- Código modular em C/C++  
- `setup()` com inicialização completa  
- Funções de leitura testadas via Serial  
- Comunicação SPI com SD validada  

### ⏱️ Lógica de tempo  
- Implementação com `millis()`  

## 🧩 **Diagrama — Fluxo do Firmware (v1)**

```mermaid
flowchart TD
    A[Start] --> B[Setup: Inicialização de Sensores]
    B --> C[Ler Dados dos Sensores]
    C --> D[Teste Serial]
    D --> E[Validar Comunicação com SD]
    E --> F[Salvar Dados em CSV]
    F --> C
```


## 📅 **Semana 3 — Estatística Local e Buffer Circular (15–21/08)**

### 📈 Implementações  
- Buffer circular: 8 amostras  
- Estatísticas calculadas:
  - Média  
  - Variância  
  - Desvio padrão  
  - Quartis  
  - IQR  

### ⚙️ Otimizações  
- Execução suave em microcontrolador de 8 bits  

## 📐 **Diagrama — Buffer Circular**

```mermaid
flowchart LR
    A[Nova Leitura] --> B{Buffer Cheio?}
    B -->|Não| C[Adicionar no Fim]
    B -->|Sim| D[Remover Primeira Amostra]
    D --> C
    C --> E[Recalcular Estatísticas]
    E --> F[Gerar Métricas Locais]
```

## 📅 **Semana 4 — Detecção de Outliers e Armazenamento (22–31/08)**

### 🚨 Implementações  
- Método IQR para detectar outliers  
- Registros marcados como **"Anômalo"**  
- Alertas via Serial  

### 🗂️ Formato do CSV  
- Timestamp  
- Leituras  
- Estatísticas  
- Status (Normal / Anômalo)
## 💠 **Diagrama — Detecção de Outliers (IQR)**

```mermaid
flowchart TD
    A[Entrada de Dados] --> B[Calcular Q1, Q3 e IQR]

    B --> C[Limiar Inferior = Q1 - 1.5 * IQR]
    B --> D[Limiar Superior = Q3 + 1.5 * IQR]

    C --> E{Valor < Limiar Inferior?}
    D --> F{Valor > Limiar Superior?}

    %% Nós invisíveis para separar fluxos
    E -->|Sim| G1(( ))
    E -->|Não| H1(( ))
    F -->|Sim| G2(( ))
    F -->|Não| H2(( ))

    %% Destinos reais
    G1 --> G[Marcar como Anômalo]
    G2 --> G

    H1 --> H[Normal]
    H2 --> H

    G --> I[Salvar no SD]
    H --> I


```
## 🔷 **Fluxograma do Sistema**

<div align="center">
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/fluxograma1.jpg" alt="Fluxograma do sistema" width="700"/>
</div>

[⬅️ Voltar para a Página Inicial](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Di%C3%A1rios-de-Bordo-%E2%80%90-Projetos#-p%C3%A1gina-de-apresenta%C3%A7%C3%A3o-dos-di%C3%A1rios-de-bordo)
[➡️ Ir para Setembro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Setembro#-setembro--coleta-diagn%C3%B3stico-e-valida%C3%A7%C3%A3o)

</div>
