---
title:  "Rabisco CNC"
subtitle: "Estúdio web de G-code para CNC caseira com GRBL"
image: "img/RabiscoCNC.svg"
date: 2026-12-13
---

## Descrição
O **Rabisco CNC** é um estúdio web para controlar uma CNC caseira com **GRBL**: você desenha formas, texto e circuitos (ou importa um SVG) e o app gera o G-code para **caneta** (desenho) e **furação**. Ele nasceu para uma Dremel CNC impressa em 3D, com Arduino + GRBL 0.9j, motores de passo e uma caneta no lugar da fresa — uma máquina **sem fim de curso**. Por isso o centro do projeto é a **calibração assistida por software**: o usuário leva cada eixo até os extremos com o jog, marca mínimo e máximo, e o app define o zero da mesa e grava os cursos no GRBL. A placa também é posicionada usando os próprios eixos (cantos ① e ②), e um trabalho interrompido pode ser retomado da linha N depois de uma queda.

## Tecnologias Utilizadas
- **Backend**: Python com FastAPI, WebSocket e pyserial (comunicação serial com o GRBL)
- **Interface**: HTML/JS puro com canvas, sem build e sem dependências no navegador
- **G-code**: gerador próprio em JavaScript (`gen.js`), que roda no navegador e no Node, com fontes de traço único, parser de SVG e ordenação de traços
- **Simuladores**: GRBL 1.1 e 0.9 embutidos para testar sem a máquina
- **Infra**: Docker / Docker Compose para rodar num Raspberry Pi, com acesso remoto por senha (HTTP Basic) via rede local ou Tailscale

## Desafios de Desenvolvimento
- Operar sem fim de curso: a posição se perde quando o Arduino reinicia (abrir a porta serial já reinicia placas com CH340). A solução foi combinar botões de **estacionar** no canto mín/máx antes de desligar e **restaurar** a calibração ao ligar, além da dica do capacitor de 10 µF entre RESET e GND para eliminar o reset automático.
- Suportar duas gerações de GRBL: o 1.1 usa `$J=` e cancelamento de jog, o 0.9 não. O app detecta a versão e adapta os comandos, e os simuladores permitem testar as duas.
- Erros de escrita ("Write timeout") em trabalhos longos, causados por cabo USB, ruído dos motores ou economia de energia: o app reenvia a linha que falhou e só desiste após várias falhas seguidas.
- Transformar SVG em traços de caneta: caminhos, curvas, arcos e `transform` viram polilinhas, com compensação da largura da ponta para a tinta final ter o tamanho nominal.
- Como a máquina se move de verdade e o `$20` do GRBL fica desligado, os limites de curso são checados no app antes de rodar, junto com a estimativa de tempo.

## Acesso
- Execução local no Windows com `iniciar.bat` (abre em `http://127.0.0.1:8000`) ou via Docker no Raspberry Pi
- Dá para testar sem a máquina escolhendo **SIM09** ou **SIM** na lista de portas

## Repositório
[github.com/PatrickCalorioCarvalho/Rabisco-CNC](https://github.com/PatrickCalorioCarvalho/Rabisco-CNC)
