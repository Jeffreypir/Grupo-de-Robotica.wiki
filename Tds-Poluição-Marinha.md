# Aplicação do Sensor TDS Meter V1.0 na Detecção de Poluição Marinha

## 1. Introdução à Monitorização Marinha
O sensor TDS Meter V1.0 pode ser uma ferramenta valiosa na detecção e monitorização de poluição marinha, especialmente para identificar alterações na composição iônica da água do mar causadas por contaminantes. Embora tenha limitações, quando usado corretamente pode fornecer dados úteis para sistemas de alerta precoce.

## 2. Parâmetros de Poluição Detectáveis
O sensor pode ajudar a identificar:

- **Despejos industriais** (aumento brusco de TDS)
- **Escoamento agrícola** (fertilizantes que elevam condutividade)
- **Contaminação por efluentes domésticos**
- **Alterações na salinidade** (em áreas costeiras)
- **Presença de metais dissolvidos** (em combinação com outros sensores)

## 3. Configuração para Monitoramento Marinho

### Adaptações Necessárias:
- **Cálibração especial** com água do mar padrão (salinity ~35ppt)
- **Fator de conversão ajustado** para faixa marinha (normalmente 0.5-0.7)
- **Proteção contra corrosão** (revestimento adicional recomendado)
- **Intervalo de medição reduzido** (devido à maior condutividade)

### Código Adaptado para Ambientes Marinhos:
```cpp
// Parâmetros específicos para água do mar
#define MARINE_CONVERSION_FACTOR 0.65
#define SALINITY_REF 35.0 // Salinidade de referência (ppt)

float readMarineTDS(float temperature) {
  int sensorValue = analogRead(TdsSensorPin);
  float voltage = sensorValue * (5.0 / 1024.0);
  
  // Compensação de temperatura mais agressiva para ambiente marinho
  float compensationCoeff = 1.0 + 0.023 * (temperature - 25.0);
  float compensatedVoltage = voltage / compensationCoeff;
  
  // Conversão específica para água do mar
  float marineTDS = (compensatedVoltage * 1000) * MARINE_CONVERSION_FACTOR;
  
  // Relação aproximada TDS/salinidade
  float estimatedSalinity = marineTDS * (SALINITY_REF / 1000);
  
  return estimatedSalinity; // Retorna em ppt (partes por mil)
}
```

## 4. Estratégias de Implementação

### 4.1 Sistema Fixo Costeiro
- Instalação em piers, marinas ou quebra-mares
- Monitoramento contínuo com transmissão de dados
- Alerta para variações súbitas (>10% em 24h)

### 4.2 Boias de Monitoramento
- Integração com sistemas autônomos
- Combinação com sensores de pH, oxigênio e temperatura
- Transmissão via GSM/LoRaWAN

### 4.3 Veículos Subaquáticos
- Acoplamento a ROVs para mapeamento espacial
- Perfis verticais de condutividade

## 5. Interpretação de Dados em Ambiente Marinho

Tabela de Referência:

| TDS (ppm) | Salinidade (ppt) | Interpretação |
|-----------|------------------|---------------|
| 0-500     | 0-0.5            | Água doce/estuário |
| 500-30,000 | 0.5-30          | Água salobra |
| 30,000-40,000 | 30-40        | Água do mar normal |
| >40,000   | >40             | Possível contaminação |

Padrões de Poluição:
- **Aumento súbito**: Descarga industrial
- **Redução brusca**: Diluição por esgoto não tratado
- **Variações cíclicas anômalas**: Marés contaminadas

## 6. Limitações e Soluções no Ambiente Marinho

| Limitação | Solução Proposta |
|-----------|------------------|
| Faixa limitada (até 1000ppm) | Usar divisor de tensão para expandir faixa |
| Corrosão marinha | Revestimento em epoxy ou titânio |
| Bioincrustação | Limpeza automática ou revestimento anti-aderente |
| Interferência iônica | Calibração frequente com água do mar local |

## 7. Casos de Uso Práticos

### 7.1 Detecção de Descarga Industrial
- Monitorar áreas próximas a efluentes industriais
- Configurar limiares de alerta (ex: >5% acima da linha de base)

### 7.2 Monitoramento de Aquicultura
- Detectar mudanças na qualidade da água em viveiros
- Integrar com sistemas de aeração automática

### 7.3 Estudos de Estuários
- Mapear intrusão salina em rios
- Identificar fontes de contaminação terrestre

## 8. Melhorias Recomendadas para Uso Marinho

1. **Housing à prova d'água**: Caixa estanque com grau de proteção IP68
2. **Sistema anti-incrustação**: Anel de cobre ou UV para evitar biofilme
3. **Multi-sensores**: Combinar com sensores de pH e ORP
4. **Auto-calibração**: Sistema com soluções de referência internas

## 9. Protocolo de Manutenção em Ambiente Marinho

1. **Limpeza semanal**: Remoção de incrustações com escova macia
2. **Calibração quinzenal**: Usando solução de NaCl 35ppt
3. **Inspeção mensal**: Verificação de corrosão e vedação
4. **Substituição trimestral**: Eletrodos em ambientes altamente corrosivos

## 10. Integração com Sistemas de Alerta

Exemplo de lógica de alerta:
```cpp
void checkPollutionAlert(float currentTDS, float baseline) {
  float variation = abs(currentTDS - baseline) / baseline * 100;
  
  if (variation > 20) {
    triggerMajorAlert();
  } 
  else if (variation > 10) {
    triggerWarningAlert();
  }
  
  // Atualizar linha de base com média móvel
  baseline = baseline * 0.9 + currentTDS * 0.1;
}
```

## 11. Conclusão

O TDS Meter V1.0, quando adequadamente adaptado e calibrado, pode ser uma ferramenta eficaz no monitoramento básico de poluição marinha, particularmente para:

- Detecção de variações anômalas na composição da água
- Sistemas de alerta precoce para contaminação
- Monitoramento costeiro de baixo custo

Para aplicações científicas ou regulatórias, recomenda-se sua utilização em conjunto com outros parâmetros de qualidade da água e métodos analíticos mais precisos para confirmação dos resultados.