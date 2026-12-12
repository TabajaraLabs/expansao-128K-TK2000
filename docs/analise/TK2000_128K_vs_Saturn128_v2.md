# TK2000 II – Expansão interna de 128K × Saturn 128K (v2)

Análise feita a partir de: esquema da expansão (folha TO112, 04/85), esquema KiCad Rev3 e PAL do repositório clemarfolly/Microdigital-TK2000, manual da Saturn 128K (árvore do conhecimento) e ROM `TK2000-I-II.rom`.

## 1. Identificação dos CIs da expansão (pela pinagem desenhada)

| Ref. | CI provável | Função |
|---|---|---|
| U12–U19, U20–U27 | 16 × 4164 (64K×1) | 2 fileiras de 64 KB = 128 KB. Endereço, WE e RAS comuns; um CAS por fileira |
| U1 | 74LS139 | Decodifica $C080–$C08F a partir de C0XX (U41-14) + A4..A7 |
| U2 | 74LS175 | Latch do "estado" (bits de A0, A1, A3), clock em acesso a $C08x com A2=0, zerado pelo RESET |
| U3 | 74LS74 | Lógica de habilitação de escrita (usa R/W, estilo "duas leituras" da Language Card) |
| U4 | 74LS74 | Latch de banco (clock em $C08x com A2=1) e geração do A7 da DRAM/CAS, usando AX e Ø0 |
| U5 | 74LS51 | AND-OR (-INVERT) – decodificação de "RAM lida"/"RAM escrita" |
| U6 | 74LS08 | AND |
| U7 | 74LS08 | Detecção de $D000–$FFFF (A15·A14·(A13+A12)) |
| U8, U9 | 74LS32 | OR (seleção de CAS / RAMSEL') |
| U10 | 74LS04 | Inversores |
| U11 | 74LS86 | XOR (A0⊕A1 – lógica de leitura RAM/ROM; inversão de A12) |

## 2. Como ela funciona

- **Registradores em $C080–$C08F** (U1 com C0XX, A7=1, A6..A4=000).
- **A2 = 0** → seleção de estado (U2): A0/A1 decidem RAM×ROM na leitura e escrita habilitada/protegida; A3 escolhe o banco de 4K de $D000.
- **A2 = 1** → seleção de banco de 16K (U6 pino 8 = C08x·A2 → U4).
- **Janela**: só $D000–$FFFF (U7). $C100–$CFFF continua sendo a RAM da placa-mãe controlada pelo MAP ($C05A/$C05B).
- **Truque para "substituir a ROM"**: em vez de um INH, a placa intercepta o sinal **MAP** (U36-10 → U41-12) e entrega à PAL um **RAMSEL'** = MAP OR (RAM habilitada · $D000–$FFFF). A PAL então gera CAS como se fosse RAM.
- **Desvio do CAS**: a placa recebe o CAS da placa-mãe (CASDIS), bloqueia o CAS da 1ª fileira de RAM da placa-mãe (**CASDISP**, pino 15 das DRAMs) e direciona o CAS para uma das duas fileiras da expansão (U8).
- **A12'**: A12 invertido no banco $D000 alternativo (o mesmo truque da Language Card da Apple, que guarda o 2º banco de $D000 em $C000 físico). Vai para U34-3 (mux de endereços da DRAM).
- **A7 da DRAM**: as 7 linhas multiplexadas vêm da placa-mãe; o 8º bit (pino 9 das 4164) é gerado na placa a partir do latch de banco, multiplexado por AX (linha/coluna) → 2 bits por fileira × 2 fileiras = **8 bancos de 16K**.

**Conclusão**: arquiteturalmente é uma **Saturn 128K "embutida"**: 8 bancos de 16K na janela $D000–$FFFF, controle em $C080–$C08F, A2=0 estado / A2=1 banco. A diferença está na forma de tirar a ROM/RAM da placa-mãe (MAP + CAS em vez de INH) e, provavelmente, na qualificação por R/W (U3/U5).

Pontos **não confirmados** (precisam de rastreio fino ou teste): a codificação exata dos bits de banco (Saturn: $C084..$C087 = bancos 1–4, $C08C..$C08F = 5–8, bits A0, A1, A3) e se a escrita exige duas leituras (Apple LC) ou uma só (Saturn).

## 2b. Como a placa é instalada (v2)

A expansão **não usa o conector P2**. Os "pinos" numerados (1–43) do esquema são ilhas na borda da placa de expansão, de onde saem **fios soldados direto nos pinos dos CIs da placa-mãe** (por isso a notação "18U28" = pino 18 do U28). Foto de referência: `tk2000_com_expansao_de_64K.jpg` (versão de 64K). São cerca de 40 fios, porque a placa compartilha a temporização e o barramento da DRAM da placa-mãe: endereços multiplexados, RAS, WE, dados, AX, 7M, CAS, além dos cortes de trilha (MAP, A12, CAS).

## 3. Chicote da expansão (pinos do conector → ponto na placa-mãe)

| Pino | Sinal | Origem/destino | Pino | Sinal | Origem/destino |
|---|---|---|---|---|---|
| 1, 39 | +5V | | 3, 40 | GND | |
| 5 | CASDISP (saída) | pino 15 da 1ª fileira de RAM | 12 | RAM SEL (MAP) | U36-10 |
| 13 | C0XX | U41-14 | 18 | R/W (e WE das DRAM) | U6-9 |
| 19 | RAS | DRAMs | 23 | RES | U29-40 (6502) |
| 24 | A2 | U28-12* | 25 | A3 | U28-9 |
| 26 | A0 | U28-5 | 27 | A1 | U28-7 |
| 28 | A7 | U28-14 | 29 | AX | U2-14 (74LS194) |
| 30 | A12' (saída) | U34-3 | 31 | Ø0 | U4-7 |
| 32 | A15 | U35-9 | 33 | A13 | U35-7 |
| 34 | A14 | U35-12 | 35 | CASDIS | "1U50"** |
| 36 | A6 | U28-16 | 37 | A5 | U28-3 |
| 38 | A4 | U28-18 | 41 | A12 | U35-14 |
| 42 | RAMSEL' (saída) | U41-12 | 43 | 7M | U4-15 |
| 20,22,21,8,9,10,7 | MA0..MA6 | DRAM pinos 5,7,6,12,11,10,13 | 14,15,16,17,11,2,4,6 | D/Q das 8 DRAMs | barramento de dados da RAM |

\* O desenho mostra "(2U28)"; pelo KiCad o pino de saída coerente é U28-12.
\*\* No KiCad (TK2000 Color) U50-1 é a entrada A do 74LS138 (A13), o que não faz sentido para um CAS: a numeração da placa do TK2000 II pode ser diferente. Confirmar na placa.

Trilhas que precisam ser **cortadas** para inserir a expansão: U36-10 → U41-12 (MAP), A12 → U34-3, e o CAS da 1ª fileira (pino 15).

## 4. Saturn 128K no lugar: o que muda

A Saturn é uma placa de slot Apple (borda de 50 vias). Ela usa **DEVICE SELECT** ($C080–$C08F para o slot 0), **INH** para desligar a ROM da placa-mãe e tem DRAM, refresh e temporização próprios. O chicote interno do TK2000 (CASDIS/CASDISP/A12'/RAMSEL') **não serve** para ela. O caminho é um adaptador **P2 (2×25) → slot Apple**:

| Slot Apple | Sinal | No TK2000 |
|---|---|---|
| 2–17 | A0–A15 | P2-2..17 |
| 18 | R/W | P2-18 |
| 41 | DEVICE SELECT | gerar: IOSEL (P2-1) · A7 · /A6 · /A5 · /A4 (74LS139 como o U1), **de preferência qualificado com R/W=1** (ver abaixo) |
| 32 | INH | → **EXTM (P2-32)** através de coletor aberto (74LS07/74LS38) |
| 31 | RESET | P2-31 |
| 40 | Φ0 | Ø2 (P2-40) |
| 39 | Φ1 | Ø1 (P2-38) |
| 37 | Q3 | 2M (P2-37) – conferir no osciloscópio se tem a forma do Q3 da Apple |
| 36 | 7M | U4-15 (tap; não está no P2) |
| 42–49 | D7–D0 | P2-42..49 |
| 25 / 26 | +5V / GND | P2-25 / P2-26 |
| 50, 33, 34 | +12V, −12V, −5V | P2-50, 33, 34 (se a Saturn usar) |

### Cuidados

1. **EXTM × INH**: pela equação da PAL, EXTM baixo desliga o CAS da RAM interna e o ROM1_CS. É preciso confirmar que **as duas EPROMs** ficam desabilitadas em $D000–$FFFF (o ROM2_CS, na equação do Trucco, não depende de EXTM) – senão haverá disputa de barramento.
2. **A ROM do TK2000 mexe em $C088/$C080**: em $EC86 (`LDX #$FF / STX $C088`) e em $EF44–$EF68 (`LDA #$05 / STA $C088`, espera, `LDA $C080 / CMP #$05`, depois `STA $C088`). Na Saturn **qualquer acesso, até escrita**, muda o estado: `STA $C088` = "RAM read, write protect" → a CPU, executando a ROM em $EFxx, passaria a buscar código na RAM da Saturn e trava. Solução: só gerar DEVICE SELECT com R/W=1 (os programas de Language Card usam leituras: LDA/BIT). Também verificar qual periférico do TK2000 a ROM procura em $C08x – ele entraria em conflito com a Saturn.
3. **MAP ligado**: com $C05B (RAM em $C100–$FFFF) e Saturn em "ROM read, write enabled", as escritas vão para as duas RAMs. Não trava, mas é diferente do Apple (onde não existe RAM sob a ROM).
4. **Temporização**: a Saturn faz o próprio refresh usando sinais do slot. Conferir no esquema da Saturn quais ela usa (Q3, 7M, Φ0) e comparar com o TK2000 no osciloscópio.
5. **Software**: os utilitários da Saturn (MOVEDOS, RAMEXPAND, pseudo-disco) foram feitos para Apple DOS 3.3 + Applesoft + slots; não rodam no TK2000 sem adaptação. O que pode aproveitar a Saturn é o software do TK2000 II escrito para a expansão de 128K, **se** o mapeamento de bancos for o mesmo.

## 4b. Alternativa recomendada (v2): placa "Saturn" no P2 com SRAM

Uma placa nova no P2, com 1 SRAM de 128K (628128) e a lógica Saturn em GAL/CPLD (decodificação de $C080–$C08F, latch de estado e de banco, janela $D000–$FFFF), usando **EXTM** no lugar do INH:
- nenhum fio na placa-mãe e nenhum corte de trilha (a SRAM não precisa de RAS/CAS, refresh, 7M nem Q3);
- dá para escolher o protocolo (compatível com a expansão original do TK2000 II ou com a Saturn) e qualificar com R/W para contornar o `STA $C088` da ROM;
- os pontos a confirmar continuam os mesmos: EXTM desligar as duas EPROMs em $D000–$FFFF e quem usa $C080/$C088 na ROM.

## 5. Próximos passos sugeridos

- Rastrear na placa real (ou com foto em alta resolução) as entradas de U3 e U4 para fechar a tabela de bancos.
- Desmontar as rotinas da ROM em $EC80 e $EF40 para saber quem responde em $C080/$C088.
- Obter o esquema da Saturn 128K e listar os sinais de slot que ela usa.
