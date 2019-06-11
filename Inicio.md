# Bem vindo a wiki do kaller ESP-32!
### Plataforma utilizada para o desenvolvimento (ESP-32).
![](https://www.curtocircuito.com.br/pub/media/catalog/product/cache/ecd051e9670bd57df35c8f0b122d8aea/p/l/placa_doit_esp32_-_esp-wroom-32_-_wifi_bluetooth.jpg)
### * Sensor de temperatura LM35.
![](https://5.imimg.com/data5/VU/WA/MY-45609829/lm35-temperature-sensor-500x500.png)
## Trabalho sistemas operacionais II
   Começando a desenvolver uma plataforma que se comunica com a nuvem (ThingSpeak) por WIFI, proporcionando uma melhor visualização do conteúdo lido pelos sensores por meio de gráficos e tabelas e tem uma capacidade de reação e poder de processamento, podendo ir muito além.
* Link para ThingSpeak: https://thingspeak.com/
* Link para tutorial de comunicação com a plataforma: https://mjrobot.org/2018/06/13/iot-feito-facil-esp-micropython-mqtt-thingspeak/
* Link sobre como instalar o MicroPython: https://www.dobitaobyte.com.br/como-instalar-o-firmware-micropython-no-esp32/
* Site do MicroPython: https://micropython.org/ 

## Protocolo MQTT
   É um protocolo de mensagens leve para sensores e pequenos dispositivos móveis otimizado para redes TCP/IP não confiáveis ou de alta latência, O esquema de troca de mensagens é fundamentado no modelo Publicador-Subscritor.
   * O protocolo leve permite a implementação em hardware de dispositivo altamente restringido e em redes de largura da banda limitada e de alta latência.
   * Sua flexibilidade possibilita o suporte a diversos cenários de aplicativo para dispositivos e serviços de IoT.
   ![](https://www.electronicwings.com/public/images/user_images/images/NodeMCU/NodeMCU%20Basics%20using%20ESPlorer%20IDE/NodeMCU%20MQTT%20Client/MQTT%20Broker%20nw.png)
 ### Exemplo de código para publicar:
```from umqtt.simple import MQTTClient

def main(server="servidor"):#servidor para publicar
    c = MQTTClient("umqtt_cliente", server) #iniciando cliente
    c.connect() #conectando
    c.publish(b"ola_topico", b"ola mundo") #publicando
    c.disconnect() #desconectando

if __name__ == "__main__":
    main()```

### ThingSpeak
  



