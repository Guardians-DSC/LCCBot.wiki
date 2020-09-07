#### Divisão da Arquitetura

O projeto é dividido conforme o seguinte diagrama:

![Diagrama da Arquitetura Base](https://i.imgur.com/vB8MBFY.png)

A API deve ser desacoplada do BOT, permitindo o consumo das funcionalidades propostas (ex: horários, ligar / desligar máquinas, status). O BOT terá como responsabilidades o handling de mensagens de usuários (identificando comandos válidos) e criação de respostas textuais e com embeds a partir das informações fornecidas pela API.