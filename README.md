# SENTINELA

**Monitoramento preditivo para torno mecânico, com ESP32-S3**
TCC da ETEC Lauro Gomes em continuidade na ETEC Julio de Mesquita · Protótipo · 100% offline

<img height="520" alt="iii_feira_unifesp" src="https://github.com/user-attachments/assets/0a535d71-1ef8-4cb7-ae9d-82542f13963d" />
<img height="520" alt="apresentacao_sentinela" src="https://github.com/user-attachments/assets/2b1ee065-ca67-4866-b9c6-ec0bef13c209" />

## Por que este repositório está aqui?

O SENTINELA tem uma história que merece ser guardada, e este espaço existe em homenagem a ela. Fiz parte da equipe que a escreveu fornecendo apoio e ideias e, em 2027, com a confiança e a permissão de **Danilo Andrade Santos**, recebo a responsabilidade de levar o que aprendemos muito mais longe.

Aqui fica o ponto de partida, como ele é. O próximo capítulo, o **BEYONDER 4.0**, terá um repositório próprio.

— **Victor Silva Souza**

## O projeto

A pergunta era: como acompanhar a saúde de um torno mecânico sem mexer na máquina e sem depender de uma solução comercial cara e fechada?

O SENTINELA respondeu com um painel que lê sensores, grava os dados em cartão SD e os mostra na tela e em um site próprio, pelo Wi-Fi do painel, sem internet. Foi instalado em um torno Romi IMOR PRN-320 como retrofit não invasivo: **só observa**, sem alterar a parte elétrica ou mecânica.

| Sensor / módulo | Função no projeto |
|---|---|
| ESP32-S3 | Microcontrolador dual-core com Wi-Fi |
| PZEM-004T | Grandezas elétricas do motor |
| 2x ZMPT101B | Tensão alternada |
| ADXL345 | Vibração em 3 eixos |
| Sensor Hall | Rotação do eixo-árvore |
| Termopar tipo K | Temperatura do torno |
| INA219 | Medições em corrente contínua |
| DHT11 e MQ-2 | Temperatura, umidade, fumaça e gases no painel |
| VL53L0X | Distância por laser (ToF) |
| RTC DS3231 | Data e hora dos registros |
| Fita de 10 LEDs | Estado dos sensores |
| LCD 128x64 e OLED 0,96" | IHM e últimas falhas |

### Arquitetura

- **FreeRTOS:** Core 1 lê os sensores; Core 0 cuida da IHM, do datalogger e do site.
- **IHM:** mais de 250 telas, com encoder e três botoeiras (verde entra, vermelha volta, amarela vai ao início).
- **Datalogger:** um `.csv` por sessão, gravado a cada 3 s.
- **Servidor web:** até 2 acessos, com dados atualizados a cada 0,5 s.
- **Calculadora de oficina:** conicidade, usinagem e RPM.
- **Caixa IP65**, com fonte de 5 V / 3 A e interruptor.

## O que o SENTINELA ensinou

Todo protótipo deixa lições. Estas são as que levo comigo:

| Onde o SENTINELA chegou | Até onde dá para ir |
|---|---|
| Rotação por sensor Hall, que se mostrou uma grande falha prática | Uma medição de RPM confiável |
| 4 relés, 2 ZMPT101B, acelerômetro/giroscópio da placa e buzzer sem alimentação, alguns sem fios | Cada componente com uma função real |
| Display 128x64 ao lado do DHT11 disfuncional | Informação visível no próprio equipamento |
| Cerca de 3 das 7 opções do menu completas | Um menu inteiro funcionando |
| Observa o torno, sem atuar no comando elétrico | Atuação segura, seguindo a NR10 |
| Supervisório não acessível a mais de 10 m | Acompanhamento à distância |
| ESP32-S3 apenas coletando dados | Análise na própria placa, com TinyML |

### Uma ideia deixada em aberto: o comando elétrico

No diagrama, KEx representa o "Contator Eletrônico" do Sentinela. Qualquer implementação exige supervisão de profissional habilitado.

<img width="400" alt="Sentinela_Comando_Eletrico" src="https://github.com/user-attachments/assets/8e1d827d-c259-4c9a-bcc0-fd7b9b833013" />

## Estrutura do repositório

```
sentinela/
├─ RetroffittingTCC_7_1/   Firmware em C/C++ (IDE Arduino)
├─ Copia_SD_TCC_7_1/       Conteúdo do cartão SD
│  ├─ index.html, documentacao.html, calculadora.html, supervisorio.html
│  ├─ style.css e script.js
│  ├─ docs/                PDFs do TCC e dos resumos estendidos
│  ├─ images/              Fotos da equipe e do projeto
│  └─ Registro/            Registros (CSV) dos testes práticos
├─ LICENSE
└─ README.md
```

## Como usar

1. Formate o cartão SD em **FAT32** e copie **o conteúdo** de `Copia_SD_TCC_7_1` para a raiz, sem renomear os arquivos.
2. Para o botão de download do site, compacte a pasta `RetroffittingTCC_7_1` como `codigo_esp32.zip` e coloque em `docs`.
3. Abra `RetroffittingTCC_7_1` na IDE Arduino, selecione a ESP32-S3, confira em `info.h` o nome e a senha do Wi-Fi (mínimo de 8 caracteres), compile e grave.
4. Ligue o painel com o SD, conecte-se à rede dele e abra o endereço mostrado no monitor serial (geralmente `192.168.4.1`).

**Atenção:** com alguém conectado ao Wi-Fi do painel, a gravação no SD **pausa** e volta quando todos saem. Troque a senha padrão em uso real.

## Documentação

- [TCC completo (PDF)](Copia_SD_TCC_7_1/docs/tcc_completo.pdf)
- [Resumos estendidos (PDF)](Copia_SD_TCC_7_1/docs/resumos_estendidos.pdf)
- [Banner](https://github.com/user-attachments/files/36359579/Banner_Sentinela_80x120_v10_oficial.pdf)
- [Tabela de pinos ESP32-S3, final x ideal](https://github.com/user-attachments/files/36359624/ESP32S3_Pinagem_Sentinela.xlsx): a "final" é a do código atual; a "ideal" reorganiza os pinos para usar todos os componentes.

<img height="310" alt="foto_interna_sentinela" src="https://github.com/user-attachments/assets/233eacdd-d063-4903-a0ee-486b62e4fd04" /><img height="310" alt="foto_sentinela_fechado" src="https://github.com/user-attachments/assets/cbf47c9e-9e8a-4d96-a311-c3652db216e6" />

## Equipe

- **Integrantes:** Danilo Andrade Santos, Gabriel Nunes da Silva, Livia Santana, Victor Silva Souza
- **Orientadores:** João Meire, Luiz Carlos (Coordenador)

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
