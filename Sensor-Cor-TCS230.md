# 🎨 Sensor de Cor TCS230/TCS3200 para Arduino

## 📌 Introdução

O **TCS230** (ou sua versão TCS3200) é um sensor de cor digital programável que converte luz em frequência. É amplamente utilizado em projetos de automação, robótica, sistemas de reconhecimento de cor, classificadores e projetos educacionais.

---

## 🔍 Características Técnicas

| Especificação            | Valor                         |
|--------------------------|-------------------------------|
| Tensão de operação       | 3V a 5.5V                     |
| Corrente de consumo      | ~2 mA                         |
| Interface de saída       | Digital (frequência)         |
| Faixa espectral          | RGB + branco                 |
| Elementos fotodetectores | 64 (16 por cor)              |
| Sensores RGB             | Filtros integrados (R, G, B)  |
| Frequência de saída      | ~100Hz a 500kHz              |
| Escalamento              | 100%, 20%, 2%, desligado     |

---

## 🧠 Princípio de Funcionamento

O TCS230 contém uma matriz de fotodiodos com filtros RGB (vermelho, verde, azul) e sensores sem filtro (branco). Por meio dos pinos **S2** e **S3**, você escolhe quais filtros estarão ativos.

O sensor emite um sinal digital cuja **frequência varia conforme a intensidade da cor detectada**.

---

## 🛠 Pinagem

| Pino | Função                  |
|------|--------------------------|
| VCC  | Alimentação (3.3V/5V)    |
| GND  | Terra                    |
| OUT  | Saída de frequência      |
| S0/S1 | Controle da frequência de saída |
| S2/S3 | Seleção de cor do filtro |
| OE   | Ativação da saída (LOW = ativo) |

---

## 💻 Conexão com Arduino

### Circuito Básico

- S0 → Arduino pino 4  
- S1 → Arduino pino 5  
- S2 → Arduino pino 6  
- S3 → Arduino pino 7  
- OUT → Arduino pino 8  
- VCC → 5V  
- GND → GND  
- OE → GND (sempre ativo)

### Código Exemplo

```cpp
#define S0 4
#define S1 5
#define S2 6
#define S3 7
#define sensorOut 8

int redFrequency = 0;
int greenFrequency = 0;
int blueFrequency = 0;

void setup() {
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(sensorOut, INPUT);

  Serial.begin(9600);

  digitalWrite(S0, HIGH); // Escala 100%
  digitalWrite(S1, LOW);
}

void loop() {
  // Vermelho
  digitalWrite(S2, LOW);
  digitalWrite(S3, LOW);
  redFrequency = pulseIn(sensorOut, LOW);

  // Verde
  digitalWrite(S2, HIGH);
  digitalWrite(S3, HIGH);
  greenFrequency = pulseIn(sensorOut, LOW);

  // Azul
  digitalWrite(S2, LOW);
  digitalWrite(S3, HIGH);
  blueFrequency = pulseIn(sensorOut, LOW);

  Serial.print("R: "); Serial.print(redFrequency);
  Serial.print(" | G: "); Serial.print(greenFrequency);
  Serial.print(" | B: "); Serial.println(blueFrequency);

  delay(500);
}
```

---

## 🎯 Interpretação de Dados

- **Frequência baixa** → alta intensidade da cor
- **Frequência alta** → baixa intensidade da cor

Cada cor possui uma faixa esperada de frequência. Com calibração, você pode identificar cores com boa precisão.

---

## 📊 Calibração

1. Posicione o sensor sobre uma amostra conhecida (ex: vermelho)
2. Registre os valores de R, G e B
3. Repita para outras cores (verde, azul, branco, preto, etc.)
4. Use limites (thresholds) para classificar as cores com `if/else`

---

## 🚀 Aplicações Comuns

- Robôs identificadores de cor
- Classificadores de objetos
- Leitura de etiquetas por cor
- Sistemas de iluminação inteligentes
- Sensores de presença por cor

---

## 💡 Dicas Importantes

1. **Evite iluminação ambiente intensa** (interfere na leitura)
2. **Mantenha distância constante** entre o sensor e o objeto
3. **Use uma caixa preta** para leituras precisas
4. Combine com displays LCD para mostrar a cor detectada

---

## 📚 Recursos Adicionais

- [Datasheet TCS230/TCS3200](https://www.mouser.com/datasheet/2/100/TCS3200-Datasheet-1628997.pdf)
- [Vídeo Tutorial no YouTube (Exemplo Prático)](https://www.youtube.com/watch?v=9zy1NHY8_6w)

---

## ✅ Conclusão

O TCS230 é uma excelente opção para projetos que exigem detecção precisa de cores. Seu uso é simples com Arduino, e permite a construção de sistemas inteligentes com baixo custo e alta eficiência.