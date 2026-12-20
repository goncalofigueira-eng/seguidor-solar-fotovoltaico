# Seguidor Solar Fotovoltaico com Conversor DC-DC e MPPT

Repositório dedicado ao projeto académico desenvolvido no âmbito da unidade curricular de **Projeto Temático em Eletrotecnia Industrial** da **Licenciatura em Eletrónica e Mecânica Industrial** na **ESTGA / Universidade de Aveiro**, concluído com a classificação final de **14 valores**.

## Autoria e Enquadramento
- **Curso:** Licenciatura em Eletrónica e Mecânica Industrial
- **Autores:** Gonçalo Figueira, André Garcia, Jesús Molina, Juliana Jesus e Rodrigo Cabral
- **Orientador:** Daniel Albuquerque
- **Ano Letivo:** 2025/2026
- **Unidade Curricular:** Projeto Temático em Eletrotecnia Industrial
- **Classificação:** 14 valores

## O que Aprendi e Competências Desenvolvidas
Este projeto permitiu consolidar e aplicar conhecimentos teóricos e práticos em eletrónica de potência, sistemas embebidos, energias renováveis e dimensionamento elétrico:
- **Algoritmos de Controlo e MPPT:** Implementei o método *Perturb and Observe* (P&O) para seguimento do Ponto de Máxima Potência num conversor DC-DC *boost*, aliado a controlo por histerese para regulação do barramento CC.
- **Sistemas de Gestão de Baterias (BMS):** Desenvolvi um BMS passivo modular 3S1P (com TL431 e BD140) integrado com controlo lógico em Arduino Uno R3 para monitorização de células, balanceamento passivo, proteção contra descarga profunda e controlo de *boost* de saída.
- **Programação em C/C++ e Timers de Hardware:** Aprofundei a programação no Arduino Uno R3 (ATmega328P), incluindo configuração de registos do `Timer2` para sinais PWM de alta frequência (20 kHz), aquisição analógica com mapeamento linear e monitorização via porta série.
- **Eletrónica de Potência e Condicionamento de Sinais:** Projetei circuitos *boost*, reguladores lineares (LM317, LM78M05, L7809), *drivers* de *gate* (MAX4420, MCP1406-E/P), sensor de corrente/tensão I2C (INA219) e divisores resistivos de proteção para entradas analógicas.
- **Seguimento Solar e Prototipagem:** Implementei um algoritmo astronómico local (Dia Juliano, declinação, ângulo horário, altitude e azimute) para seguimento azimutal e construí suportes mecânicos com inclinação fixa de 60° (incluindo peças impressas em 3D).
- **Simulação, Dimensionamento Elétrico e Ensaios:** Realizei simulações no PVGIS (TMY) para um caso de estudo residencial em Ílhavo, dimensionei proteções DC, cabos e elétrodo de terra segundo as RTIEBT, e validei o protótipo em laboratório com osciloscópio e multímetro.

## Especificações Técnicas do Sistema

### 1. Protótipo Laboratorial (Prova de Conceito)
- **Microcontrolador:** Arduino Uno R3 (ATmega328P)
- **Estágio de Entrada e MPPT:**
  - Painel de referência de 5 V ($V_{oc} = 5\text{ V}$, $I_{sc} = 3\text{ A}$) e fonte de corrente de teste com LM317 ($R_{\text{set}} = 1\,\Omega$)
  - Conversor DC-DC *boost* comutado a 50 kHz ($L = 150\,\mu\text{H}$, MOSFET IRFZ44N, *driver* MAX4420, díodo 1N5817, barramento alvo de 23–25 V)
  - Medição de tensão e corrente com sensor INA219 e divisor resistivo de saída
- **BMS Passivo Inteligente (3S1P):**
  - 3 células de iões de lítio INR18650-25R (3,6 V nominais; 4,2 V máx./célula; 12,6 V no pack) com carga limitada por LM317 (12,6 V / ~600 mA)
  - Módulos individuais de corte/balanceamento passivo com TL431 e transistor PNP BD140
  - Conversor *boost* bidirecional de saída controlado por PWM a 20 kHz (`Timer2` no pino D3) via *driver* MCP1406-E/P ($L = 750\,\mu\text{H}$, díodo UF5408, MOSFET IRFZ44N) para estabilizar o barramento nos 24 V
- **Seguidor Solar:**
  - Controlo em malha aberta por cálculo astronómico local para variação de azimute com declive fixo de 60° e estrutura com peças impressas em 3D

### 2. Estudo de Caso e Dimensionamento (Ílhavo)
- **Localização e Simulação:** Moradia unifamiliar em Ílhavo (40.582779° N, 8.660167° W) simulada no PVGIS (TMY) com painéis SunPower Maxeon 3 (400 W)
- **Configuração Ótima Selecionada:** 9 painéis em 3 barramentos de 3 em paralelo, seguimento de eixo inclinado com declive de 60° e janela de barramento CC entre 380 V e 420 V
- **Infraestrutura Elétrica:** Proteções DC (fusíveis PV LF310PV, interruptor-seccionador-fusível L96200, disjuntor bipolar A9N61528, DST A9L40271), cabos solares H1Z2Z2-K de 4 $\text{mm}^2$ e elétrodo de terra em serpentina (10 m, cabo de cobre nu de 25 $\text{mm}^2$)

## Estrutura do Repositório
- `Relatorio_Final.pdf`: Relatório técnico completo do projeto, cálculos, esquemas e resultados experimentais.
- `Codigo/`: Códigos-fonte em C/C++ para Arduino (algoritmo MPPT, controlo do BMS e seguidor solar).
- `Esquemas/`: Esquemas elétricos e ficheiros de projeto (ex.: KiCad) dos subcircuitos e instalações.
- `Videos & Imagens/`: Fotografias do protótipo, capturas de osciloscópio, leituras série e renders da montagem.
