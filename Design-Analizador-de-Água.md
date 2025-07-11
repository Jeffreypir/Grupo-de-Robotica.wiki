
# 💧 Analisador de Qualidade da Água com Arduino

## 📌 Introdução

Este projeto tem como objetivo desenvolver um **Analisador de Qualidade da Água** utilizando a plataforma **Arduino**, com sensores que identificam características físico-químicas de amostras em um reservatório controlado. A análise é feita dentro de uma **câmara plástica com iluminação** por duas mini photoboards, melhorando a precisão da leitura dos sensores ópticos.

Com esse sistema, é possível obter informações como:

- **Cor da água** (RGB)
- **Temperatura**
- **Turbidez**
- **Nível de TDS (sólidos totais dissolvidos)**
- **Detecção de possível poluição**

---

## ⚙️ Componentes Utilizados

| Componente             | Quantidade | Função                                                    |
|------------------------|------------|-----------------------------------------------------------|
| Arduino (UNO/Nano)     | 1          | Microcontrolador principal                                |
| Sensor TCS3200         | 1          | Detecção de cor RGB                                       |
| Sensor DS18B20         | 1          | Medição de temperatura                                    |
| Sensor TDS             | 1          | Medição de sólidos dissolvidos (condutividade elétrica)   |
| Sensor de Turbidez     | 1          | Detecção de partículas suspensas                          |
| Mini photoboards       | 2          | Iluminação da câmara de análise                           |
| Jumpers (macho/macho)  | ~20        | Conexões entre sensores e Arduino                         |
| Resistores (4.7kΩ)     | 1          | Pull-up para o sensor DS18B20                             |
| Protoboard             | 1 (opcional) | Para montagem provisória                                 |
| Câmara plástica        | 1          | Reservatório fixo para inserção da amostra                |
| Fios de alimentação    | 1 conjunto | Para conexão ao 5V/GND do Arduino                         |

---

## 🔁 Funcionamento Geral

1. A amostra de água é inserida na câmara plástica.
2. Os dados são analizados pelo circuito montando na câmara.
3. O sensor de cor (TCS3200) mede os componentes RGB da amostra.
4. O sensor de temperatura (DS18B20) obtém a temperatura da água.
5. O sensor TDS calcula a concentração de sólidos com compensação térmica.
6. O sensor de turbidez mede a opacidade da água.
7. Uma função compara os valores com padrões calibrados de água limpa.
8. Os dados são enviados via porta serial com mensagens explicativas.

---

## 🧩 Pinos Utilizados (Baseado no Código)

| Sensor/Componente        | Pinos Arduino             |
|--------------------------|---------------------------|
| **TCS3200 (Sensor de Cor)** | S0 → D4, S1 → D5, S2 → D6, S3 → D7, OUT → D8 |
| **DS18B20 (Temperatura)**  | D2 (digital com resistor pull-up) |
| **Sensor de TDS**         | A1                        |
| **Sensor de Turbidez**    | A0                        |
| **Mini Photoboards**      | 5V e GND                  |

---

## 📈 Futuras Melhorias

- Integração com **ESP32** e envio dos dados via Wi-Fi
- Criação de **dashboard web ou aplicativo móvel**
- Registro dos dados em banco de dados (local ou remoto)
- Adição de um display OLED para visualização offline


---
```

