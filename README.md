# Irrigação Automatizada com ESP32

Sistema de irrigação automatizado com ESP32 para otimizar o uso de água na cultura do milho, irrigando apenas quando o solo está seco e em horários de menor evaporação. O projeto foi montado e simulado no Wokwi.

## Hardware

- **Microcontrolador:** ESP32 DevKit V4
- **Sensores:** DHT22 (temperatura e umidade do ar), potenciômetro simulando o higrômetro de umidade do solo e RTC DS3231 (relógio de tempo real)
- **Atuadores e interface:** módulo relé para acionamento da bomba d'água e display LCD 16x2 I2C

## Regras de automação

| Critério | Regra | Motivo |
| --- | --- | --- |
| Frequência | Dias pares (`now.day() % 2 == 0`) | Evitar saturação do solo e fungos |
| Janela de horário | Das 21h às 11h | Menor evaporação solar |
| Umidade do solo | Abaixo de 2000 (leitura analógica) | Irrigar apenas com o solo seco |
| Vazão estimada | 10 litros por minuto | Cálculo do consumo acumulado |

## Telemetria e comandos via MQTT

O ESP32 publica e recebe mensagens MQTT (broker público HiveMQ, porta 1883):

| Tópico | Conteúdo |
| --- | --- |
| `vitor/milho/status` | Estado da bomba (`LIGADO`/`PARADO`) |
| `vitor/milho/solo` | Leitura de umidade do solo |
| `vitor/milho/temp` | Temperatura do ar |
| `vitor/milho/hum_ar` | Umidade do ar |
| `vitor/milho/consumo` | Volume total consumido (litros) |
| `vitor/milho/uptime` | Tempo ligado (minutos) |
| `vitor/milho/comando` | Comandos remotos: `1` liga, `0` desliga, `auto` volta ao modo automático, `reset` zera o contador |

## Arquivos

- `sketch.ino` — código principal do ESP32.
- `config.h` — credenciais de Wi-Fi (na simulação, rede do Wokwi; não publique credenciais reais).
- `diagram.json` — diagrama de ligações do Wokwi.
- `libraries.txt` — bibliotecas utilizadas: RTClib, DHT sensor library, LiquidCrystal I2C, Adafruit Unified Sensor e PubSubClient.
- `wokwi-project.txt` — referência do projeto original no Wokwi.

## Como simular

1. Abra o projeto no [Wokwi](https://wokwi.com) ou importe `sketch.ino`, `config.h`, `diagram.json` e `libraries.txt`.
2. Inicie a simulação e ajuste o potenciômetro para simular a umidade do solo.
3. Acompanhe os dados no LCD e nos tópicos MQTT.

## Benefícios esperados

- Economia de água com irrigação baseada em leitura do solo.
- Redução de custos ao irrigar fora dos horários de maior evaporação.
- Monitoramento remoto via MQTT, com possibilidade de escalar para vários pivôs em um único painel.
