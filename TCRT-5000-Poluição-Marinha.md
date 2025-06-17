# **Documentação do Sensor TCRT5000 para Detecção de Poluição Marinha**  
*(Versão 1.0 - GitHub README.md)*  

---

## **📌 Índice**  
1. [Introdução](#-introdução)  
2. [Princípio de Funcionamento](#-princípio-de-funcionamento)  
3. [Configuração do Hardware](#-configuração-do-hardware)  
4. [Programação com Arduino](#-programação-com-arduino)  
5. [Interpretação dos Dados](#-interpretação-dos-dados)  
6. [Aplicações em Monitoramento Marinho](#-aplicações-em-monitoramento-marinho)  
7. [Limitações e Soluções](#-limitações-e-soluções)  
8. [Referências](#-referências)  

---

## **🌊 Introdução**  
O **TCRT5000** é um sensor óptico de refletância infravermelha que pode ser adaptado para detectar poluição marinha, como:  
✔ **Manchas de óleo** na superfície da água  
✔ **Detritos flutuantes** (plásticos, algas, resíduos)  
✔ **Variações na turbidez** causadas por sedimentos  

**Por que usar o TCRT5000?**  
✅ Baixo custo  
✅ Fácil integração com microcontroladores (Arduino, ESP8266, Raspberry Pi)  
✅ Sensibilidade ajustável para diferentes condições de água  

---

## **🔍 Princípio de Funcionamento**  
O sensor opera com um **LED infravermelho (950nm)** e um **fototransistor**.  

1. **Emissão de luz IR** → A luz reflete na superfície da água.  
2. **Detecção do fototransistor** → Quantidade de luz refletida varia conforme:  
   - **Água limpa** → Reflexão alta (leitura analógica **~800-1023**)  
   - **Óleo/Poluentes** → Absorção maior (leitura **~200-500**)  
   - **Detritos flutuantes** → Bloqueio total (leitura **<100**)  

```mermaid
graph LR
A[LED IR] -->|Luz emitida| B[Superfície da água]
B -->|Reflexão alterada| C[Fototransistor]
C --> D[Saída analógica/digital]
```

---

## **🔧 Configuração do Hardware**  
### **Materiais Necessários**  
- TCRT5000 (com módulo comparador LM393)  
- Arduino (Uno, Nano, Mega)  
- Carcaça à prova d'água (ex: tubo PVC com vedação em silicone)  
- Fonte de alimentação 5V (bateria ou solar)  

### **Diagrama de Conexão**  
| TCRT5000 | Arduino |  
|----------|---------|  
| VCC      | 5V      |  
| GND      | GND     |  
| OUT      | A0      |  

**Proteção contra água salgada**:  
- Use **resina epóxi** para vedar componentes eletrônicos.  
- Posicione o sensor **1-3 cm acima da superfície** da água.  

---

## **💻 Programação com Arduino**  
### **Código Básico para Leitura**  
```arduino
const int sensorPin = A0;  // Pino analógico

void setup() {
  Serial.begin(9600);
}

void loop() {
  int valor = analogRead(sensorPin);
  
  Serial.print("Leitura: ");
  Serial.println(valor);

  if (valor > 800) {
    Serial.println("Água limpa");
  } 
  else if (valor > 300) {
    Serial.println("Possível contaminação (óleo)");
  } 
  else {
    Serial.println("Detectado detrito flutuante!");
  }
  
  delay(1000);
}
```

### **Código Avançado (com Média Móvel)**  
```arduino
#define AMOSTRAS 10
int leituras[AMOSTRAS];

void setup() {
  Serial.begin(9600);
}

void loop() {
  int total = 0;
  
  for (int i = 0; i < AMOSTRAS; i++) {
    leituras[i] = analogRead(A0);
    total += leituras[i];
    delay(100);
  }
  
  int media = total / AMOSTRAS;
  Serial.print("Média: ");
  Serial.println(media);
}
```

---

## **📊 Interpretação dos Dados**  
| Leitura (Analog) | Situação                | Ação Recomendada          |  
|------------------|-------------------------|---------------------------|  
| **900-1023**     | Água limpa              | Nenhuma                   |  
| **500-800**      | Leve turbidez           | Monitorar continuamente   |  
| **300-500**      | Óleo/contaminação       | Alertar equipe ambiental  |  
| **<300**         | Detritos flutuantes     | Coleta para análise       |  

---

## **🌍 Aplicações em Monitoramento Marinho**  
1. **Boias de Monitoramento**  
   - Integração com LoRa/Wi-Fi para envio remoto de dados.  
2. **Drones Aquáticos**  
   - Mapeamento de áreas contaminadas.  
3. **Sistemas de Alerta Precoce**  
   - Detecção de vazamentos de óleo em portos.  

---

## **⚠️ Limitações e Soluções**  
| Problema               | Solução                          |  
|------------------------|----------------------------------|  
| Corrosão por água salgada | Vedação com silicone/resina      |  
| Interferência solar    | Usar filtro IR ou operar à noite |  
| Ondas agitadas         | Média móvel para estabilizar dados |  

---

**🎯 Melhoras do projeto** 
 
Este projeto para uso marinho pode ser melhorado , considere: 
 
- Refinar calibração para água salgada  
- Melhorar a vedação contra corrosão  
- Desenvolver um case impresso em 3D  
