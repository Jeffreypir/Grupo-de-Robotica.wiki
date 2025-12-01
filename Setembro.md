## 📅 Semana 1 (01–07/09) — Autodiagnóstico e Testes de Campo

- Finalização do módulo de autodiagnóstico no `setup()`.
- Testes iniciais dos sensores:
  - resposta e estabilidade do **DHT11**  
  - **calibração preliminar** do sensor de umidade do solo  
  - validação da leitura e escrita no **cartão SD**
- Correção de falhas de comunicação no barramento **SPI**.
- Registro das primeiras leituras consistentes para comparação.

### 🔧 Diagrama — Autodiagnóstico no Setup()

```mermaid
flowchart TD
    A[Inicio do Setup] --> B[Testar DHT11]
    B -->|OK| C[Testar Sensor de Solo]
    B -->|Falha| Z[Erro no DHT11]

    C -->|OK| D[Testar Escrita no SD]
    C -->|Falha| Y[Erro no Sensor de Solo]

    D -->|OK| E[SPI OK]
    D -->|Falha| X[Erro no Cartao SD]

    E --> F[Iniciar Loop]
```

## 📅 Semana 2 (08–14/09) — Calibração e Testes Longos

- Coletas contínuas a cada 10 segundos.
- Ajustes de calibração do sensor HD-38:
  - solo seco: 1023  
  - solo saturado: 300
- Verificação da consistência das métricas ao longo de 24 horas.
- Avaliação de ruído nas leituras e estabilidade das amostras.

### 📊 Diagrama — Calibracao do Sensor de Solo

```mermaid
flowchart TD
    A[Inicio da Calibracao] --> B[Ler Valor Seco]
    B --> C[Definir Seco = 1023]
    C --> D[Ler Valor Umido]
    D --> E[Definir Umido = 300]
    E --> F[Ajustar Escala de Leitura]
    F --> G[Testar Coletas por 24h]

```

## 📅 Semana 3 (15–21/09) — Integração e Estabilidade

- Comparação entre leituras reais e registros no CSV.
- Monitoramento contínuo via Serial:
  - avisos de "Outlier detectado"
  - logs de gravação no cartão SD
- Avaliação da latência do loop principal.
- Otimização do tempo de execução das rotinas estatísticas.

### 🖨️ Diagrama — Registro de Dados e Logs Seriais

```mermaid
flowchart LR
    A[Ler Sensores] --> B[Calcular Estatisticas]
    B --> C{Outlier?}

    C -->|Sim| D[Enviar Alerta Serial]
    C -->|Nao| E[Valor Normal]

    D --> F[Salvar em CSV]
    E --> F[Salvar em CSV]

    F --> G[Gerar Log Serial]
```

## 📅 Semana 4 (22–30/09) — Correlação entre Variáveis

- Implementação da correlação de Pearson no firmware.
- Testes entre variáveis:
  - Temperatura ↔ Umidade do solo  
  - Temperatura ↔ Umidade do ar  
  - Umidade do ar ↔ Solo
- Identificação de tendências ambientais.
- Geração do primeiro conjunto de dados completo para análise em Python.


### 🔗 Diagrama — Correlacao de Pearson

```mermaid
flowchart TD
    A[Coletar Variáveis] --> B[Calcular Médias]
    B --> C[Calcular Covariância]
    C --> D[Calcular Desvios Padrão]
    D --> E[Calcular Coeficiente r]
    E --> F{Força da Correlação}

    F -->|Forte| G[Correlação Forte]
    F -->|Moderada| H[Correlação Moderada]
    F -->|Fraca| I[Correlação Fraca]
```

[⬅️ Voltar para página do diário](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Di%C3%A1rio-de-Bordo#-introdu%C3%A7%C3%A3o-do-projeto)
[➡️ Ir para Outubro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Outubro#-outubro--an%C3%A1lise-gr%C3%A1ficos-e-valida%C3%A7%C3%A3o-cient%C3%ADfica)
