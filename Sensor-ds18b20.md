# 🌡️ Sensor de Temperatura DS18B20 para Arduino

## 📌 Introdução

O **DS18B20** é um sensor digital de temperatura amplamente utilizado em projetos com Arduino. Ele utiliza o protocolo **1-Wire**, o que permite conectar diversos sensores no mesmo pino de dados. É ideal para aplicações como automação residencial, monitoramento ambiental, aquários, estufas e sistemas de controle térmico.

---

## 🔍 Características Técnicas

| Especificação              | Valor                        |
|---------------------------|------------------------------|
| Faixa de medição          | -55°C a +125°C               |
| Precisão típica           | ±0.5°C (entre -10°C e 85°C)  |
| Resolução configurável    | 9 a 12 bits                  |
| Interface de comunicação  | 1-Wire                       |
| Tensão de operação        | 3.0V a 5.5V                  |
| Formato                   | TO-92 / Sonda à prova d’água |
| Identificador único       | Código de 64 bits por sensor |

---

## 🧠 Princípio de Funcionamento

O DS18B20 converte a temperatura ambiente em um valor digital. Com o protocolo 1-Wire, o Arduino se comunica com o sensor usando apenas um pino de dados (além de GND e VCC). O sensor pode ser alimentado de forma parasita ou com alimentação direta.

---

## 🛠 Pinagem (TO-92)

```
         _______
        |       |
 VCC ---|1     3|--- DQ (Data)
GND ----|2_____|
```

1. **VCC**: Alimentação (3.3V ou 5V)  
2. **GND**: Terra  
3. **DQ**: Linha de dados (com resistor de pull-up de 4.7kΩ)

---

## 💻 Conexão com Arduino

### Diagrama de Ligação

- VCC → 5V  
- GND → GND  
- DQ  → Pino digital (ex: 2) + resistor de 4.7kΩ para VCC

### Código Exemplo

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

#define ONE_WIRE_BUS 2

OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

void setup() {
  Serial.begin(9600);
  sensors.begin();
}

void loop() {
  sensors.requestTemperatures();
  float tempC = sensors.getTempCByIndex(0);
  Serial.print("Temperatura: ");
  Serial.print(tempC);
  Serial.println(" °C");
  delay(1000);
}
```

---

## 📊 Resolução e Conversão

| Resolução (bits) | Tempo de Conversão |
|------------------|--------------------|
| 9 bits           | 93.75 ms           |
| 10 bits          | 187.5 ms           |
| 11 bits          | 375 ms             |
| 12 bits (padrão) | 750 ms             |

Para alterar:  
```cpp
sensors.setResolution(12); // define resolução de 12 bits
```

---

## 🛠️ Calibração e Offset

Embora o sensor venha calibrado de fábrica, você pode ajustar manualmente pequenas variações:

```cpp
float offset = -0.3; // exemplo de ajuste fino
float temperaturaCorrigida = sensors.getTempCByIndex(0) + offset;
```

---

## 🚀 Aplicações Comuns

1. 🏠 Monitoramento de ambientes residenciais  
2. 🌿 Estufas e agricultura de precisão  
3. 🐟 Aquários e tanques de peixes  
4. 🧊 Controle de freezers e refrigeradores  
5. 🔧 Sistemas embarcados industriais  

---

## 💡 Dicas Importantes

- Sempre use resistor de **pull-up de 4.7kΩ** no pino de dados.  
- Evite cabos muito longos sem blindagem — o protocolo 1-Wire é sensível a ruídos.  
- Prefira sensores encapsulados em aço inox ou à prova d’água para ambientes úmidos.  
- Use `getAddress()` para distinguir sensores múltiplos na mesma linha.  

---

## 📚 Recursos Adicionais

- [Datasheet Oficial DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)  
- [Biblioteca DallasTemperature no GitHub](https://github.com/milesburton/Arduino-Temperature-Control-Library)  
- Exemplos disponíveis no Arduino IDE:  
  `Arquivo > Exemplos > DallasTemperature`
