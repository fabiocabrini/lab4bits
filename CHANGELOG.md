# Histórico de versões

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versões seguem [SemVer](https://semver.org/lang/pt-BR/).
O portal tem a sua própria versão e cada simulador também (mostrada na barra do topo e no rodapé dele).

## [1.2.2] — 2026-12-17

### Redes de Computadores
- **TCP · Flags e máquina de estados** — 1.0.1: na escada, o ACK do 3º passo do handshake e o primeiro segmento de dados [PSH, ACK] aparecem separados, e as etiquetas não se cobrem durante a animação. A sequência de segmentos não mudou.

## [1.2.1] — 2026-12-17

### Sistemas Embarcados
- **Protoboard e componentes** — 1.1.1: o link para enviar o circuito aponta para o site também quando o simulador é aberto dentro de um artifact.

## [1.2.0] — 2026-12-16

### Sistemas Embarcados
- **Pinout, Componentes e Funções** — 1.2.0
  - Corrigido: na aba Energia, os trajetos ligam os terminais certos dos reguladores de 5 V e de 3,3 V, do MOSFET da USB e do ATmega328P (VCC e AVCC), sem passar sobre o comparador.
  - Os 3,3 V têm cor própria, há uma legenda, e o ATmega16U2 e o LED ON aparecem alimentados.
  - Na aba Upload, apertar RESET à mão só fica disponível com a trilha RESET-EN cortada.

## [1.1.0] — 2026-12-16

### Sistemas Embarcados
- **Protoboard e componentes** — 1.1.0
  - Novas peças: diodos, transistores NPN e PNP, relé e motor CC.
  - Sete montagens e quatro defeitos novos, sobre acionamento com transistor.
  - Controle de luz visível ao lado das peças quando há um LDR na placa.
  - Bancada livre: valores digitados, giro de peças, refazer, montagem guardada no navegador e link para enviar o circuito.
  - Multímetro com teste de diodo. Abas Diodo, Transistor e Relé.

## [1.0.2] — 2026-12-16

### Sistemas Embarcados
- **Pinout, Componentes e Funções** — 1.1.6: novo nome do simulador "Placa compatível com Arduino por dentro". O endereço não muda.

## [1.0.1] — 2026-12-16

### Sistemas Embarcados
- **Placa compatível com Arduino por dentro** — 1.1.5: os pinos do ATmega328P passam a ser chamados de "terminais".

## [1.0.0] — 2026-12-16

Primeira versão do Lab4Bits, com 17 simuladores em 4 categorias.

### Redes de Computadores
- **Modelo OSI × pilha TCP/IP · Encapsulamento** — 1.3.1
- **Switch Ethernet · Tabela CAM** — 1.1.0
- **IP · Fragmentação e PMTUD** — 1.7.0
- **OSPF · Estado de enlace e Dijkstra** — 1.1.1
- **Dijkstra · Aula interativa** — 1.1.1
- **TCP · Flags e máquina de estados** — 1.0.0
- **TCP · Janela deslizante e controle de fluxo** — 1.1.1
- **TCP · Controle de congestionamento** — 1.1.0
- **Daemon × Container na nuvem** — 1.0.0

### Sistemas Embarcados
- **Placa compatível com Arduino por dentro** — 1.1.4
- **Protoboard e componentes** — 1.0.2
- **Simulador do microprocessador 4004** — 1.1.0
- **Lab4Bits Calc 4004 · calculadora com 4004, 4001, 4002 e 4003** — 1.3.4
- **C · Operadores bit a bit** — 1.1.2

### Internet das Coisas
- **Smart Lamp · FIWARE Made Simple** — 1.0.0
- **Lab4Bits Flux · Gêmeo digital** — 1.2.3

### Sinais e Sistemas
- **Série de Fourier · Onda quadrada** — 1.1.0
