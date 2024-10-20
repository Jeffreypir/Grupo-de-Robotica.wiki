## Material 

<div align="justify">

Material de construção: 

- Palitos para Picolé;
- Arame cozido (fixação);
- Pistola de cola quente;
- Bastões de cola quente; 

Material de construção do circuito:

- 01 x Mini protoboard;
- 01 x Placa de Arduino Uno;
- 02 x Servos Motores;
- 02 x Motores DC (3v- 6V);
- 01 x Led verde;
- 01 x Sensor Ultrassônico.


## Circuito 
### Servo Motor

Primeiramente, a movimentação dos braços foi utilizado servos motores. O servo motor possui três entradas: aterramento, voltagem e porta de controle. É pela porta de controle que a programação irá controlar o servo motor. Veja o exemplo do funcionamento do servo motor com porta de controle número 8. 

![Tinkercad Simulation Screenshot](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/ServoMotor.gif)


[![Tinkercad Simulation](https://img.shields.io/badge/Tinkercad-Simulation-blue)](https://www.tinkercad.com/things/aCytXrIxA7l-exemple-of-serve)

Clique [aqui](https://www.tinkercad.com/things/aCytXrIxA7l-exemple-of-serve) para ver a simulação do servo moto no Tinkercad.


### Ultrassônico e Servo Motor

Para que o robô reajar ou tenha determinada ação foi utilizado um ultrassônico para detectar quando algo se aproxima. Abaixo tem-se o exemplo do seu funcionamento em conjunto com o servo motor. O motor é adicionado quando $distancia \leq 30$. 

![Tinkercad Simulation Screenshot](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/UltrassonicoServo.gif)


[![Tinkercad Simulation](https://img.shields.io/badge/Tinkercad-Simulation-blue)](https://www.tinkercad.com/things/fpTx5FYaJKn-servo-motor-com-controle-de-distancia)

Clique [aqui](https://www.tinkercad.com/things/fpTx5FYaJKn-servo-motor-com-controle-de-distancia) para ver a simulação do ultrassônico e do servo moto no Tinkercad.

### Motor DC 
O próximo passo foi adicionar a locomoção do robô. Para o controle da movimentação da frente do robô foi utilizado motores DC (3V - 6V).
 
![Tinkercad Simulation Screenshot](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/exemploDc.gif)


[![Tinkercad Simulation](https://img.shields.io/badge/Tinkercad-Simulation-blue)](https://www.tinkercad.com/things/lXoucspH4Vk-exemple-of-motor-dc-arduino)

Clique [aqui](https://www.tinkercad.com/things/lXoucspH4Vk-exemple-of-motor-dc-arduino) para ver a simulação do ultrassônico e do servo moto no Tinkercad.

### Motor DC com controle de movimentação por meio de transistor

O robô precisa ter um controle de parada, não sendo viável que esse fique em sua movimentação por tempo indeterminado. Desta forma, foi necessário adicionar um transistor para que a porta do Arduíno controlasse a corrente do motor. O transistor é basicamente: porta de controle, aterramento com a placa e aterramento como o motor DC. Na porta do transistor foi adicionado um tempo com o delay() configurado conforme os testes feitos para a melhor movimentação. Além disso foi colocado um resistor na conexão da porta para evitar que a porta seja sobrecarregada.

![Tinkercad Simulation Screenshot](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/exemploDcMov.gif)


[![Tinkercad Simulation](https://img.shields.io/badge/Tinkercad-Simulation-blue)](https://www.tinkercad.com/things/0rilwqEw5sn-exemple-of-motor-dc-arduino-com-transistor)

Clique [aqui](https://www.tinkercad.com/things/0rilwqEw5sn-exemple-of-motor-dc-arduino-com-transistor) para ver a simulação do motor DC com o controle de movimentação.

### Circuito completo
Por fim, tem-se o circuito completo com todos os componentes.

![Tinkercad Simulation Screenshot](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/ExempleDCServoCompleto.gif)


[![Tinkercad Simulation](https://img.shields.io/badge/Tinkercad-Simulation-blue)](https://www.tinkercad.com/things/45lV4ljDdVk-servo-motor-e-dc-com-controle-de-distancia-)

Clique [aqui](https://www.tinkercad.com/things/45lV4ljDdVk-servo-motor-e-dc-com-controle-de-distancia-) para ver a simulação do circuito completo.

</div>
