
# Controle de velocidade de motor CC com PWM e 555 ⚙️

Projeto de **Eletrônica Geral Industrial** para controlar a velocidade de um motor de corrente contínua com um potenciômetro. O temporizador 555 gera os pulsos e um MOSFET de canal N chaveia a corrente do motor. No esquema, o 555 recebe **12 V** e o motor recebe pulsos da fonte de **5 V**. As duas fontes compartilham o GND.

[Abrir o circuito no Falstad](https://www.falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIOuSA7AJwBMBSAHHUQGxFFWdWogBGiInVQAHQQgAsAZlQA3CENQBbTEICmAWiQoAfACgoUYABUwy9dAAeiTZKZRtSOo6RtXz1PGSSEAegMjYFE0KBsETWlsSSgmbFd6KCRJX1hEFChlAEN0wmwxAHsKNmwmGjyKxlQMABtEACV1DDAMNCyAOxB1f0Dja1tqdzjXKnd8tIRxxWRCHsM+sNsomM1hyOiRti8cVGmkWYD54H7kRLo6GKREuyZtyd3cg97QRYiadyuXTXekkrvx8jIfCVEHYJBaXhQMByChVKAYabjOQAE1sRFwNGkSGEbCYklKwmkRF8hyCIFekTxjnOK2kVJp-z46WBoIq4M0kOhsLB1URlHkqOQIlJxnJ4W0H2ubl+428APSWluUJhk2BGQROygKNsVAxNH1BsNBtuIuAyIpgyg8W0o0ccUZmSKCGR6hgWQArjU0HMgubxcs7daA7LNconS63Z7vaa-YhpAxHD949a3CH7o7EBGPV6fcYYK9Po57FBWO4bg6w5nXdno88AOavYs0qBNqgiCb5U1yV50mJsGK9q13NyoADucpUWSsKpIXYpKQczbsxc0DImI6g49DU5VnlNJzWxcL5Y7DwQ507zwAIgBhACyBTQBROpcT7lfErT4zA7W5GQgWBSKgADWFDtsBEh4O2ABW3KEBkkFqqkdZ7KgbQ7Kao4Uj8Epvr8jKYY2DjFk2pQEc8WHhB+qZQMmrh-KehFUeweF0d8WyMRRrwfj8H79uRRyUYgTYXC2i5kZxgnYe+om4WuE5MekMkxCJqQKVx4ortK7H0QJQRCRER5lj8G7qVJ4omcZ7j8ZJ+nSSWskmfQenGAZ0o0bhqYucABlyaJ0ryRhGkDJKXwBRc3kGR+8YlixgX3IpUiLv5ZwRbZrkFqlMSvvFl7mbYK5rJaqxfrmPkWraJWOAGJWRQW7hGTKdXhNplpFaMzWIO1QzWva6XlS1ZbFTVgydcgQ0pL8mxjTp-Z4ckalBflETBtVGx9WZdkWR8k06V5-W+Rc8QLfNKQzQuDm0vSaWbRlg3Uv5Q0dQdPZUvEg6fmNH00Wx+23QNiA5aJg65WVBmDnNIM3UtW1LMIl14aDiXLg4q6yR9SPBStVJo5cZaY8tlLZej8ME0EBRQOov5AfCojpHcViyFAdP3L0QSiFqmoYICDC5uznMIEz3N-uwrBlX4BQGMAfjgBABhAA) · [Ver a demonstração na protoboard (MP4, 34 s)](midia/demonstracao.mp4)

![Esquema no Falstad com o 555 à esquerda do MOSFET, o motor no ramo de 5 V e a forma de onda PWM na parte inferior](midia/circuito-pwm.jpeg)

## Como funciona ⚡

1. **O 555 gera os pulsos.** O capacitor de 100 nF ligado aos pinos 2 e 6 carrega até cerca de 8 V e descarrega até cerca de 4 V. Esses limites correspondem a dois terços e um terço da alimentação de 12 V.
2. **O potenciômetro ajusta a largura dos pulsos.** Dois diodos 1N4007 separam os caminhos de carga e descarga. Ao girar o potenciômetro de 10 kΩ, a resistência de um caminho aumenta enquanto a do outro diminui. Isso muda a fração de cada período em que a saída do pino 3 fica em nível alto, chamada *ciclo de trabalho*.
3. **O MOSFET aciona o motor.** Quando o pino 3 sobe, o MOSFET conduz e liga o terminal negativo do motor ao GND. Quando desliga, a corrente do enrolamento continua por um instante pelo terceiro 1N4007, ligado em paralelo com o motor. Um ciclo de trabalho maior mantém o motor alimentado por mais tempo a cada período.

## Teste na simulação 🔬

Abra o link do Falstad e mova o controle **Resistance**. Observe o traço de tensão na parte inferior da tela. Compare a largura do pulso em nível alto com a duração de um ciclo completo. Se o pulso ocupa metade do período, o ciclo de trabalho é de 50%. A velocidade do eixo também depende da carga mecânica.

Para recuperar a simulação pelo arquivo, baixe a [cópia do circuito](simulacao/controle-pwm.txt) e importe-a pelo menu **File** do CircuitJS. O arquivo preserva o ajuste do potenciômetro e o osciloscópio do link original.

## Lista de materiais 🛒

| Componente | Qtd. | Função no circuito |
|---|---:|---|
| Temporizador 555 | 1 | Gera o sinal PWM em modo astável |
| Potenciômetro de 10 kΩ | 1 | Ajusta os tempos de carga e descarga |
| Diodo 1N4007 | 3 | Dois na temporização e um em paralelo com o motor |
| Resistor de 1 kΩ | 2 | Limita a corrente nos caminhos de temporização |
| Resistor de 220 Ω | 1 | Liga o pino 3 à porta do MOSFET |
| Resistor de 10 kΩ | 1 | Mantém a porta do MOSFET referenciada ao GND |
| Capacitor de 100 nF | 2 | Um na temporização e outro entre 12 V e GND |
| Capacitor de 10 nF | 1 | Filtra o pino 5 do 555 |
| MOSFET de canal N | 1 | Chaveia o retorno do motor |
| Motor CC | 1 | Carga acionada por PWM, alimentada a 5 V no esquema |
| Alimentações CC de 12 V e 5 V | 1 de cada | Alimentam o controle e o motor, respectivamente |
| Protoboard e fios | 1 conjunto | Montagem demonstrada no vídeo |

Os três diodos da montagem são **1N4007**. No arquivo original, o Falstad usa o modelo genérico de diodo e um MOSFET genérico de canal N.

## Conexões do esquema 🔌

| Ponto | Ligação |
|---|---|
| Pinos 8 e 4 do 555 | +12 V |
| Pino 1 | GND comum às duas fontes |
| Pinos 2 e 6 | Unidos ao cursor do potenciômetro e ao capacitor de temporização de 100 nF para GND |
| Pino 5 | Capacitor de 10 nF para GND |
| Pino 7 | Resistor de 1 kΩ para +12 V. O diodo de carga vai do pino 7 a uma extremidade do potenciômetro. A outra extremidade retorna ao pino 7 pelo segundo resistor de 1 kΩ e pelo diodo de descarga |
| Pino 3 | Resistor de 220 Ω em série com a porta do MOSFET. Resistor de 10 kΩ entre porta e GND |
| MOSFET e motor | Fonte do MOSFET no GND, dreno em um terminal do motor e outro terminal do motor em +5 V |
| Diodo em paralelo com o motor | Cátodo (lado da faixa) no +5 V e ânodo no dreno |

## Demonstração na bancada 🎥

https://github.com/user-attachments/assets/9fc6386b-3d66-4d6b-b877-1b598a67fdc6

O vídeo mostra o ajuste do potenciômetro na protoboard. A peça presa ao eixo do motor amarelo facilita acompanhar a rotação enquanto o ajuste muda.


**Folhas de dados** · [Temporizador NE555 — Texas Instruments](https://www.ti.com/product/NE555) · [Diodo 1N4007 — Vishay](https://www.vishay.com/docs/88503/1n4001.pdf)
