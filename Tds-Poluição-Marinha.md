# 🌊 Aplicação do Sensor TDS Meter V1.0 na Detecção de Poluição Marinha

## 1. Introdução à Monitorização Marinha

O sensor **TDS Meter V1.0** é uma ferramenta acessível para projetos de monitoramento ambiental. Embora não seja projetado especificamente para ambientes marinhos, com calibração e adaptações adequadas, pode fornecer dados úteis sobre a **qualidade da água** e a **detecção precoce de poluentes**.

---

## 2. Parâmetros de Poluição Detectáveis

O sensor pode identificar indícios de:

- 🏭 **Despejos industriais** (aumento súbito de TDS)
- 🌾 **Escoamento agrícola** (fertilizantes dissolvidos)
- 🚽 **Efluentes domésticos**
- 🌊 **Alterações na salinidade** em estuários
- ⚠️ **Metais dissolvidos** (quando combinado com outros sensores)

---

## 3. Configuração para Monitoramento Marinho

### 🔧 Adaptações Necessárias

- 📏 Calibração com água do mar padrão (salinidade ≈ 35 ppt)
- 🔁 Fator de conversão ajustado (0.5–0.7)
- 🛡️ Revestimento anticorrosivo (epóxi, titânio, etc.)
- ⏱️ Intervalo de medição otimizado para alta condutividade

### 💻 Código de Leitura para Ambiente Marinho

```cpp
#define MARINE_CONVERSION_FACTOR 0.65
#define SALINITY_REF 35.0

float readMarineTDS(float temperature) {
  int sensorValue = analogRead(TdsSensorPin);
  float voltage = sensorValue * (5.0 / 1024.0);

  float compensationCoeff = 1.0 + 0.023 * (temperature - 25.0);
  float compensatedVoltage = voltage / compensationCoeff;

  float marineTDS = (compensatedVoltage * 1000) * MARINE_CONVERSION_FACTOR;
  float estimatedSalinity = marineTDS * (SALINITY_REF / 1000);

  return estimatedSalinity; // ppt (partes por mil)
}
```

---

## 4. Estratégias de Implementação

### 🏖️ Sistema Fixo Costeiro

- Instalação em marinas ou píeres
- Transmissão contínua de dados
- Alertas para variações >10% em 24h

### 🛰️ Boias Inteligentes

- Com sensores de pH, ORP, temperatura
- Comunicação via GSM ou LoRaWAN

### 🤿 Veículos Subaquáticos (ROVs)

- Perfis verticais e horizontais de condutividade
- Coleta de dados em tempo real

---

## 5. Interpretação de Dados

| TDS (ppm)     | Salinidade (ppt) | Tipo de Água               |
|---------------|------------------|----------------------------|
| 0–500         | 0–0.5            | Doce / Estuário            |
| 500–30.000    | 0.5–30           | Salobra                    |
| 30.000–40.000 | 30–40            | Marinha                    |
| >40.000       | >40              | Possível contaminação      |

### Padrões Indicativos

- 📈 Aumento súbito: despejo industrial
- 📉 Queda brusca: esgoto diluído
- 🔄 Oscilações cíclicas anormais: influência de maré contaminada

---

## 6. Limitações e Soluções

| Limitação                    | Solução                          |
|-----------------------------|----------------------------------|
| Faixa até 1000 ppm          | Uso de divisor de tensão         |
| Corrosão por salinidade     | Revestimento especial            |
| Bioincrustação              | Limpeza automática/antiaderente |
| Interferência eletroquímica | Calibração frequente             |

---

## 7. Casos de Uso

### 📍 Descarga Industrial

- Sensores em pontos críticos
- Alerta ao ultrapassar 5% acima do valor de base

### 🐟 Aquicultura Marinha

- Qualidade da água em tanques flutuantes
- Acionamento de aeração ou troca automática

### 🗺️ Estuários

- Mapear zonas de intrusão salina
- Analisar a influência da atividade humana

---

## 8. Melhorias Recomendadas

1. 🔒 **Caixa IP68** à prova d’água
2. 🧼 **Revestimento UV ou cobre** contra biofilme
3. 🧪 **Multi-sensores** (pH, ORP, condutividade)
4. 🧠 **Auto-calibração** com solução padrão interna

---

## 9. Manutenção em Ambiente Marinho

- 🧽 **Limpeza semanal** com escova macia
- 🧪 **Calibração a cada 15 dias** com solução padrão (35 ppt)
- 🔍 **Inspeção mensal** dos conectores e vedação
- ♻️ **Substituição trimestral** dos eletrodos em ambientes críticos

---

## 10. Sistema de Alerta Programável

```cpp
void checkPollutionAlert(float currentTDS, float baseline) {
  float variation = abs(currentTDS - baseline) / baseline * 100;

  if (variation > 20) triggerMajorAlert();
  else if (variation > 10) triggerWarningAlert();

  baseline = baseline * 0.9 + currentTDS * 0.1;
}
```

---

## 11. Conclusão

Apesar das limitações, o **TDS Meter V1.0** pode ser uma solução eficaz para **monitoramento marinho de baixo custo**, especialmente para:

- 🚨 Sistemas de alerta rápido
- 🌍 Monitoramento ambiental comunitário
- 🎓 Projetos educacionais de ciências oceânicas

Para maior precisão e confiabilidade, é recomendado o uso em conjunto com sensores de **pH, salinidade e ORP**, além de validações periódicas com métodos laboratoriais.