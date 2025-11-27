# 🌾 SETEMBRO – Coleta, Diagnóstico e Validação

<div align="justify">

## 📅 Semana 1 (01–07/09) — Autodiagnóstico e Testes de Campo
- Conclusão do módulo de autodiagnóstico no `setup()`.
- Testes de:
  - resposta do DHT11  
  - calibração do sensor de solo  
  - leitura e escrita no cartão SD
- Correção de falhas de comunicação no SPI.

## 📅 Semana 2 (08–14/09) — Calibração e Testes Longos
- Coletas a cada 10 segundos para validar consistência.
- Ajustes na calibração do HD-38:
  - seco: **1023**
  - saturado: **300**
- Validação dos cálculos estatísticos ao longo de 24 horas.

## 📅 Semana 3 (15–21/09) — Integração e Estabilidade
- Comparação entre leituras reais e valores registrados no CSV.
- Monitoramento contínuo via Serial:
  - avisos de **“Outlier detectado”**  
  - logs de gravação bem-sucedida
- Avaliação da latência do loop e controle do tempo interno.

## 📅 Semana 4 (22–30/09) — Correlação entre Variáveis
- Implementação do coeficiente de correlação de Pearson no firmware.
- Testes de correlação:
  - T vs Umidade do solo  
  - T vs Umidade do ar  
  - Umidade do ar vs solo
- Identificação das primeiras tendências ambientais.
- Geração do primeiro conjunto de dados para análise em Python.

</div>