**DOCUMENTAÇÃO COMPLETA E DIDÁTICA DO SENSOR DE TURBIDEZ TWS V1.0**

---

### **1. INTRODUÇÃO AO SENSOR TWS V1.0**

#### **O Que é o TWS V1.0?**
O **Turbidity Water Sensor (TWS) V1.0** é um dispositivo eletrônico projetado para medir a turbidez da água, ou seja, a quantidade de partículas em suspensão que afetam sua transparência. Ele é amplamente utilizado em:

- **Monitoramento ambiental** (rios, lagos, oceanos)
- **Tratamento de água** (estações de tratamento, filtragem)
- **Aquicultura** (controle da qualidade da água em tanques de peixes)
- **Indústrias** (bebidas, farmacêutica, química)

#### **Por Que Usar o TWS V1.0?**
✔ **Precisão**: Mede turbidez em NTU (*Nephelometric Turbidity Units*) com alta confiabilidade.  
✔ **Versatilidade**: Funciona em água doce e salgada (com proteção adequada).  
✔ **Saídas múltiplas**: Oferece saída analógica (0-4.5V) e comunicação serial (UART).  
✔ **Robusto**: Carcaça em ABS resistente à corrosão.  

---

### **2. COMO FUNCIONA O SENSOR?**  
*(Princípio Nefelométrico)*  

O TWS V1.0 utiliza um **método óptico** para detectar partículas na água:  

1. **Emissão de Luz**: Um LED infravermelho (860nm) emite um feixe de luz.  
2. **Dispersão da Luz**: Partículas em suspensão dispersam a luz em múltiplos ângulos.  
3. **Detecção**:  
   - **Fotodetector a 90°**: Mede a luz dispersada (principal indicador de turbidez).  
   - **Fotodetector a 180°**: Mede a luz transmitida (para compensar variações).  
4. **Processamento**: Um microcontrolador calcula a turbidez usando a fórmula:  

   \[
   \text{NTU} = K \times \frac{I_{90} - I_{180}}{I_{180}}
   \]
   - \( K \): Fator de calibração  
   - \( I_{90} \): Intensidade da luz a 90°  
   - \( I_{180} \): Intensidade da luz a 180°  

---

### **3. DIAGRAMAS E ESQUEMAS**  

#### **3.1 Diagrama de Blocos**  
```
[LED IR] → [Lente] → [Água] → [Detector 90°] → [Amplificador] → [ADC] → [Microcontrolador] → [Saída]
                              ↘ [Detector 180°] → [Compensação]
```

#### **3.2 Diagrama de Conexões**  
```
        ┌───────────────┐
        │               │
VCC  ───┤ 1          6 ├─── GND   (Alimentação 5V)
        │               │
TXD  ───┤ 2          5 ├─── RXD   (Comunicação UART)
        │     TWS      │
AOUT ───┤ 3          4 ├─── DOUT  (Saída digital TTL)
        │     V1.0     │
        └───────────────┘
```

---

### **4. APLICAÇÕES PRÁTICAS**  

#### **4.1 Monitoramento de Qualidade da Água**  
- **Uso**: Detecta poluição por sedimentos, algas ou contaminantes.  
- **Exemplo**:  
  - Se NTU > 50 → Alerta para possível contaminação.  
  - Se NTU > 100 → Água imprópria para consumo.  

#### **4.2 Controle em Estações de Tratamento**  
- **Uso**: Automatiza filtragem com base na turbidez.  
- **Exemplo**:  
  ```plaintext
  SE turbidez > 20 NTU → Liga bomba de filtro
  SE turbidez > 100 NTU → Aciona alarme
  ```

#### **4.3 Aquicultura**  
- **Uso**: Mantém a água limpa para peixes e camarões.  
- **Exemplo**:  
  ```plaintext
  SE turbidez > 30 NTU → Aumenta oxigenação
  SE turbidez > 80 NTU → Para alimentação automática
  ```

---

### **5. PASSO A PASSO DE USO**  

#### **5.1 Instalação Física**  
1. **Posicionamento**:  
   - Submergir o sensor até 1.5m de profundidade.  
   - Evitar contato direto com superfícies (paredes, fundo).  
2. **Proteção**:  
   - Usar vedação com **resina epóxi** em água salgada.  
   - Instalar **filtro anti-incrustação** (50µm).  

#### **5.2 Conexão Elétrica**  
| Sensor | Arduino/ESP32 |  
|--------|---------------|  
| VCC    | 5V            |  
| GND    | GND           |  
| AOUT   | Pino A0       |  
| TXD    | RX (para UART)|  

#### **5.3 Calibração**  
1. **Água Destilada (0 NTU)**:  
   - Ajustar o potenciômetro para saída **0.1V**.  
2. **Solução Padrão (100 NTU)**:  
   - Ajustar para saída **0.5V**.  

---

### **6. PROGRAMAÇÃO BÁSICA (ARDUINO)**  

#### **6.1 Leitura Analógica**  
```arduino
void setup() {
  Serial.begin(9600);
}

void loop() {
  int valor = analogRead(A0);
  float ntu = valor * (1000.0 / 1024.0);  // Conversão para NTU

  Serial.print("Turbidez: ");
  Serial.print(ntu);
  Serial.println(" NTU");

  if (ntu > 50) Serial.println("Alerta: Água poluída!");
  delay(1000);
}
```

#### **6.2 Comunicação UART**  
```arduino
#include <SoftwareSerial.h>
SoftwareSerial TWS(10, 11);  // RX, TX

void setup() {
  Serial.begin(9600);
  TWS.begin(9600);
}

void loop() {
  byte cmd[] = {0x01, 0x03, 0x00, 0x00, 0x00, 0x01, 0x84, 0x0A};
  TWS.write(cmd, 8);

  if (TWS.available() >= 7) {
    byte resposta[7];
    TWS.readBytes(resposta, 7);
    int ntu = (resposta[3] << 8) | resposta[4];
    Serial.print("Turbidez: ");
    Serial.print(ntu);
    Serial.println(" NTU");
  }
  delay(2000);
}
```

---

### **7. TABELAS DE REFERÊNCIA**  

#### **Interpretação de Valores**  
| NTU   | Qualidade da Água       | Ação Recomendada         |  
|-------|-------------------------|--------------------------|  
| 0-5   | Cristalina              | Ideal para consumo       |  
| 5-25  | Limpa                   | Uso seguro               |  
| 25-50 | Moderadamente turva     | Monitorar                |  
| 50-100| Poluída                 | Tratamento necessário    |  
| >100  | Altamente poluída       | Evitar contato           |  

---

### **8. MANUTENÇÃO E SOLUÇÃO DE PROBLEMAS**  

#### **8.1 Limpeza**  
- **Frequência**: Semanal em águas sujas.  
- **Método**:  
  1. Desligar o sensor.  
  2. Limpar a lente com **álcool isopropílico**.  
  3. Enxaguar com água destilada.  

#### **8.2 Troubleshooting**  
| Sintoma               | Causa                 | Solução                |  
|-----------------------|-----------------------|------------------------|  
| Leitura zero          | Cabo desconectado     | Verificar conexões     |  
| Valores instáveis     | Bolhas de ar          | Aguardar estabilização |  
| Corrosão              | Água salgada          | Vedação com resina     |  

---

### **9. CONCLUSÃO**  
O **TWS V1.0** é uma ferramenta essencial para quem precisa de medições precisas de turbidez em tempo real. Com sua fácil integração a microcontroladores e robustez para ambientes desafiadores, ele é ideal para projetos de **monitoramento ambiental, tratamento de água e aquicultura**.  

