# Expansão de 64K/128K do TK2000 (TK2000 II): a placa original e uma versão simplificada com SRAM

> ## ⚠️ EXPERIMENTAL: ainda não testada em hardware real
> A descrição da placa original foi tirada do esquema da Microdigital (folha TO112, 04/85), da foto de uma placa de 64K instalada e do manual técnico do TK2000 II (pp. 122–123). A **versão simplificada** (SRAM + GAL) é um projeto novo e **ainda não foi montada nem testada**. Use por sua conta e risco e, se testar, conte o resultado numa *issue*.

Mantido por **TabajaraLabs** ([tabalabs.com.br](https://tabalabs.com.br)).

---

## Índice

1. [O que é a expansão](#1-o-que-é-a-expansão)
2. [Como ela foi pensada](#2-como-ela-foi-pensada)
3. [Mapa de memória e registradores ($C080–$C08F)](#3-mapa-de-memória-e-registradores-c080c08f)
4. [Como a placa original funciona](#4-como-a-placa-original-funciona)
5. [Como a placa original é ligada ao TK2000](#5-como-a-placa-original-é-ligada-ao-tk2000)
6. [Versão simplificada: SRAM de 128K + GAL no conector P2](#6-versão-simplificada-sram-de-128k--gal-no-conector-p2)
7. [Como testar: TK2000-MemTest](#7-como-testar-tk2000-memtest)
8. [Programação: exemplos](#8-programação-exemplos)
9. [Pontos em aberto](#9-pontos-em-aberto)
10. [Arquivos deste repositório](#10-arquivos-deste-repositório)
11. [Referências e créditos](#11-referências-e-créditos)

---

## 1. O que é a expansão

O TK2000 da Microdigital (1984) é um clone do **Multitech MPF-II**: um 6502 com 64 KB de RAM dinâmica (8 × 4164). A ROM de 16 KB fica sobreposta à RAM em $C000–$FFFF.
- **$C05A** liga a ROM (a "memória principal").
- **$C05B** liga a RAM que fica por baixo da ROM em $C100–$FFFF (o "bloco I").
- $C000–$C0FF é sempre E/S.

O **TK2000 II** (1985) ganhou uma placa interna de expansão de memória, a folha **TO112** do esquema. Ela acrescenta um **"bloco II"**: RAM extra que aparece **no lugar da ROM, na janela $D000–$FFFF**, em **blocos de 16 KB**. Os blocos são escolhidos por chaves de software em **$C080–$C08F**.

* **Versão de 64K:** 8 chips 4164, uma fileira, **4 blocos** de 16K (A, B, C, D). É a versão descrita no manual. O manual chama o micro de "TK-2000 II 128K" porque soma 48K de RAM + 16K do bloco I + 64K do bloco II = 128K.
* **Versão de 128K:** 16 chips 4164 (U12–U27), duas fileiras, **8 blocos**. É a placa do esquema TO112.

Foto de um TK2000 com a expansão de 64K instalada (repare nos fios):

![TK2000 com expansão de 64K](hardware/original/tk2000_com_expansao_de_64K.jpg)

Esquema original da expansão de 128K:

![Esquema TO112](hardware/original/esquema_expansao_128K_TK2000II.jpg)

## 2. Como ela foi pensada

A ideia vem direto do **Language Card** da Apple, a placa de 16 KB que dava ao Apple II RAM "atrás" da ROM. Ela foi estendida com **troca de blocos de 16 KB**, como as placas **Saturn 64K/128K** da Saturn Systems. O protocolo é quase o mesmo:

| Recurso | Language Card (Apple) | Saturn 128K | Expansão do TK2000 II |
|---|---|---|---|
| Endereços de controle | $C080–$C08F (slot 0) | $C080–$C08F (slot 0) | $C080–$C08F |
| Janela | $D000–$FFFF | $D000–$FFFF | $D000–$FFFF |
| Dois bancos de 4K em $D000 | sim (A3) | sim (A3) | sim (A3) |
| Escrita liberada com dois acessos | sim | não (um acesso basta) | **sim** |
| Seleção de bloco de 16K | não existe | A2=1: $C084–$C087, $C08C–$C08F | A2=1: $C084–$C087 (blocos A–D); $C08C–$C08F "reservados" |
| Como tira a ROM do caminho | sinal **INH** do slot | sinal **INH** do slot | **intercepta o sinal MAP** e desvia o **CAS** da DRAM |

A grande diferença está na **última linha**, e ela explica por que a placa original é uma "macarronada" de fios.

O TK2000 **não tem slots Apple** nem o sinal INH. Os engenheiros também escolheram **não criar uma memória independente**: a expansão é feita de **mais chips 4164 pendurados no mesmo barramento de DRAM da placa-mãe**. Com isso, a placa:

* aproveita os **endereços já multiplexados** (linha/coluna) que a placa-mãe gera para a sua própria RAM, junto com o **RAS**, o **WE** e o barramento de dados da RAM;
* **não precisa de temporização própria nem de refresh**: o refresh já é feito pela varredura de vídeo da placa-mãe, que lê a DRAM o tempo todo;
* fica barata: só TTL comum (74LS139, 74LS175, 74LS74, 74LS51, portas) e DRAM.

O preço disso é que a placa precisa de **quase todos os sinais internos da DRAM**, e eles não existem no conector de expansão P2. Por isso a instalação é feita com **cerca de 40 fios soldados direto nos pinos dos CIs da placa-mãe**, mais **três cortes de trilha** (seção 5).

O truque para "tirar a ROM" é este:
1. Na placa-mãe, a PAL U41 decide entre ROM e RAM em $C100–$FFFF olhando o sinal **MAP** ($C05A/$C05B, saída Q5 do 74LS259 U36).
2. A expansão **corta essa ligação** e entrega à PAL um **MAP' = MAP OU (expansão ligada E endereço em $D000–$FFFF)**. A PAL então "acha" que está em modo RAM e gera o **CAS**.
3. A expansão pega esse CAS, **impede que ele chegue à fileira de RAM da placa-mãe** (sinal `CASDISP`) e o manda para a fileira da expansão que estiver selecionada.

Para ter **dois bancos de 4K em $D000**, a placa usa o truque do Language Card. O **A12** que vai para o multiplexador de endereços da DRAM é trocado por **A12'**, e assim um dos bancos de $D000 fica guardado fisicamente em "$C000".

Para ter **vários blocos de 16K**, a placa gera sozinha o **8º bit de endereço das 4164 (pino 9, A7)**. Esse bit sai do latch de bloco e é multiplexado entre linha e coluna pelo sinal **AX**. As 7 linhas da placa-mãe cobrem 16K, os 2 bits extras dão 4 blocos por fileira, e o CAS separado de cada fileira dá mais 1 bit. Total: 8 blocos de 16K.

## 3. Mapa de memória e registradores ($C080–$C08F)

Tabela do manual técnico do TK2000 II, p. 122 (imagem original em [`docs/manual/`](docs/manual/)). Qualquer **acesso** troca o modo, seja leitura ou escrita (por exemplo `LDA $C081`):

| Endereço | Leitura em $D000–$FFFF | Escrita em $D000–$FFFF | Banco de 4K em $D000 | Bloco de 16K |
|---|---|---|---|---|
| $C080 | memória principal (ROM) | memória principal | a | — |
| $C081 | **RAM da expansão** | RAM, **depois de 2 acessos** (1 acesso = só leitura) | a | — |
| $C082 | **RAM da expansão** | protegida | a | — |
| $C083 | memória principal (ROM) | RAM, **depois de 2 acessos** | a | — |
| $C084 / $C085 / $C086 / $C087 | (não muda) | (não muda) | (não muda) | **A / B / C / D** (0–3) |
| $C088–$C08B | igual a $C080–$C083 | | **b** | — |
| $C08C–$C08F | "reservados para futuras expansões" no manual; na placa de 128K e neste projeto: **blocos 4–7** | | | (4–7) |

Notas do manual, p. 123:
1. A RAM só fica gravável com **dois acessos** a $C081, $C083, $C089 ou $C08B. Com um só acesso, fica apenas leitura.
2. $C080 e $C088 devolvem a memória principal para leitura e escrita.
3. $C083 e $C08B mantêm a memória principal só para leitura.
4. $C084–$C087 escolhem o bloco e **não** alteram o modo nem o banco de 4K.

Depois de um **RESET**, a placa volta à memória principal, banco a, bloco 0. Na placa original o 74LS175 é zerado pelo RES.

A ROM do TK2000 só toca nesses endereços para **detectar** a expansão:
- em $EC7B–$EC86: `STX $C088` com $FF, o que seleciona a memória principal;
- em $EF3A–$EF77: grava $05 em $C088, lê $C080 até 16 vezes e guarda o resultado no flag `$47`.

O BASIC não usa a RAM extra. Quem usa são os programas e o RAM-disk do TKDOS do TK2000 II, mexendo em $C08x diretamente.

## 4. Como a placa original funciona

Os CIs foram identificados pela pinagem desenhada no esquema:

| Ref. | CI | Função |
|---|---|---|
| U12–U19, U20–U27 | 4164 (64K×1) | duas fileiras de 64 KB; endereço, WE e RAS comuns; um CAS por fileira |
| U1 | 74LS139 | decodifica $C080–$C08F a partir de `C0XX` (U41-14) com A4..A7 |
| U2 | 74LS175 | latch de modo: guarda A0, A1 e A3 a cada acesso a $C08x com A2=0; zerado pelo RES |
| U3 | 74LS74 | lógica dos "dois acessos" para liberar a escrita (usa R/W) |
| U4 | 74LS74 | latch de bloco (acesso com A2=1) e geração do A7 da DRAM / CAS de cada fileira, com AX e Ø0 |
| U5 | 74LS51 | AND-OR: decodifica "RAM leitura" e "RAM escrita" |
| U6, U7 | 74LS08 | AND; U7 detecta $D000–$FFFF = A15·A14·(A13+A12) |
| U8, U9 | 74LS32 | OR: gera MAP' (`RAMSEL'`) e o CAS de cada fileira |
| U10 | 74LS04 | inversores |
| U11 | 74LS86 | XOR: A0⊕A1 (leitura RAM/ROM) e a inversão do A12 (A12') |

O fluxo de um ciclo de leitura em $E000 com a RAM da expansão ligada é este:
1. U7 vê A15·A14·A13 e U5 diz "RAM leitura". O MAP' sobe e a PAL U41 gera o CAS em vez de habilitar a ROM.
2. A expansão bloqueia o CAS da fileira da placa-mãe (`CASDISP`) e manda o CAS para a fileira escolhida pelo latch de bloco.
3. A DRAM da expansão responde no **mesmo barramento de dados da RAM** da placa-mãe, que segue para a CPU pelo caminho normal.

Análise mais detalhada, com a comparação com a Saturn: [`docs/analise/TK2000_128K_vs_Saturn128_v2.pdf`](docs/analise/TK2000_128K_vs_Saturn128_v2.pdf).

## 5. Como a placa original é ligada ao TK2000

A placa **não usa o conector P2** da lateral. Os "pinos" numerados de 1 a 43 do esquema são **ilhas na borda da placa de expansão**. De cada uma sai um **fio soldado direto num pino de CI da placa-mãe**. A notação do esquema é *pino + CI*: "(18U28)" quer dizer **pino 18 do U28**.

> As referências de CI abaixo batem com a placa do TK2000 reproduzida em KiCad pelo clemarfolly (Rev. 3), exceto onde há nota. **Confirme na sua placa antes de soldar**: o TK2000 II pode ter numeração diferente da do TK2000 Color.

### 5.1 Tabela de fios

| Ilha | Sinal | Vai para | | Ilha | Sinal | Vai para |
|---|---|---|---|---|---|---|
| 1, 39 | +5 V | alimentação | | 3, 40 | GND | terra |
| 5 | **CASDISP** (saída) | pino 15 (CAS) da fileira de RAM da placa-mãe, **depois do corte** | | 12 | RAM SEL (MAP) | U36-10 (74LS259 Q5), **lado do U36 depois do corte** |
| 13 | C0XX | U41-14 (PAL, seleção $C0xx) | | 18 | R/W e WE das DRAMs | U6-9 |
| 19 | RAS | linha RAS das DRAMs | | 23 | RES | U29-40 (6502) |
| 24 | A2 | U28-12 (*) | | 25 | A3 | U28-9 |
| 26 | A0 | U28-5 | | 27 | A1 | U28-7 |
| 28 | A7 | U28-14 | | 29 | AX | U2-14 (74LS194) |
| 30 | **A12'** (saída) | U34-3 (74LS153, mux de endereço da DRAM), **depois do corte** | | 31 | Ø0 | U4-7 |
| 32 | A15 | U35-9 | | 33 | A13 | U35-7 |
| 34 | A14 | U35-12 | | 35 | CASDIS | "1U50" (**) |
| 36 | A6 | U28-16 | | 37 | A5 | U28-3 |
| 38 | A4 | U28-18 | | 41 | A12 | U35-14 |
| 42 | **RAMSEL'** (saída, MAP') | U41-12 (entrada MAP da PAL), **depois do corte** | | 43 | 7M | U4-15 |
| 20, 22, 21, 8, 9, 10, 7 | MA0..MA6 (endereço multiplexado) | pinos 5, 7, 6, 12, 11, 10, 13 das DRAMs | | 14, 15, 16, 17, 11, 2, 4, 6 | dados D/Q das 8 DRAMs | barramento de dados da RAM (pinos 2/14 de cada 4164 da placa-mãe) |

(*) O desenho mostra "(2U28)", mas no 74LS244 o pino 2 é entrada. A saída coerente é o pino 12.
(**) Na placa do TK2000 Color, o U50-1 é a entrada A de um 74LS138, o que não faz sentido para um CAS. No TK2000 II o ponto deve ser a fonte do CAS da RAM. **Confirme na sua placa.**

### 5.2 Cortes de trilha

1. **U36-10 → U41-12** (sinal MAP): a ilha 12 fica do lado do U36 e a ilha 42 do lado do U41.
2. **A12 → U34-3**: a ilha 30 (A12') passa a alimentar o U34-3.
3. **CAS da fileira de RAM da placa-mãe** (pino 15 das 4164): a ilha 35 recebe o CAS original e a ilha 5 (CASDISP) alimenta o pino 15 dessa fileira.

### 5.3 Instalação, passo a passo

1. Confira a numeração dos CIs da sua placa contra o esquema da placa-mãe.
2. Faça os três cortes de trilha. Teste a continuidade com o multímetro para garantir que cortou só a trilha certa.
3. Solde primeiro a alimentação (1/39 e 3/40), depois os sinais de lógica (RES, R/W, A0–A15, C0XX, AX, Ø0, 7M), depois o barramento da DRAM (MA0–MA6, RAS, dados) e por fim as saídas (CASDISP, A12', RAMSEL'). Use fio fino e o mais curto possível, principalmente para RAS, CAS, AX e MA0–MA6.
4. **Sem a expansão ligada**, os três cortes deixam o micro sem funcionar. Para voltar ao original, refaça as ligações cortadas com jumpers.
5. Ligue e rode o **TK2000-MemTest** (seção 7).

## 6. Versão simplificada: SRAM de 128K + GAL no conector P2

> **EXPERIMENTAL / não testada.** É uma proposta para eliminar a macarronada: uma placa pequena que encaixa no **conector P2** (lateral esquerda), com **zero fios e zero cortes** na placa-mãe.

### 6.1 Ideia

A dependência da DRAM da placa-mãe desaparece porque a placa usa uma **SRAM estática** de 128K×8, que não precisa de RAS/CAS, refresh, AX nem 7M. Para tirar a ROM do caminho, em vez de interceptar o MAP e o CAS, ela usa o sinal **EXTM** do P2, o equivalente do INH da Apple.

Pelas equações da PAL U41, com EXTM em 0 a placa-mãe para de gerar o CAS da RAM interna e o chip-select da ROM (`ROM1_CS`). Com isso, só a SRAM da expansão responde naquele ciclo.

Componentes:

| Ref. | Peça | Observação |
|---|---|---|
| U1 | **ATF22V10C** (ou GAL22V10), 15 ns ou mais rápida | lógica; fonte em [`gal/expansao128k_v1.01.pld`](gal/expansao128k_v1.01.pld) (GALasm) |
| U2 | **74HCT138** (ou 74LS138) | decodifica $C080–$C08F a partir de IOSEL |
| U3 | **SRAM 128K×8 de 5 V**, DIP-32 (AS6C1008-55, HM628128, KM681000…) | |
| J1 | conector 2×25 (2,54 mm) compatível com o **P2** | confira gênero e orientação na sua placa |
| JP1 | jumper 64K/128K | aberto = 8 blocos; fechado = 4 blocos (comporta-se como a placa de 64K) |
| R1 | 10 kΩ | pull-up do JP1 |
| C1–C3, C4 | 100 nF por CI, 10 µF na entrada de 5 V | |

### 6.2 Ligações

**Conector P2 do TK2000** (do esquema Rev. 3): 1 IOSEL · 2–17 A0–A15 · 18 R/W · 25 +5 V · 26 GND · 31 RESET · 32 EXTM · 38 Ø1 · 40 Ø2 · 42–49 D7–D0.

| De | Para |
|---|---|
| P2-6 (A4), P2-7 (A5), P2-8 (A6) | U2 pinos 1 (A), 2 (B), 3 (C) |
| P2-9 (A7) | U2-6 (G1) |
| P2-1 (IOSEL, ativo em 0, só em Ø2) | U2-4 (/G2A) |
| GND | U2-5 (/G2B), U2-8 |
| U2-15 (Y0 = /C08X) | **U1-1** (relógio da GAL) |
| JP1 + R1 (pull-up) | U1-2 (NC64) |
| P2-17, 16, 15, 14 (A15, A14, A13, A12) | U1-3, 4, 5, 6 |
| P2-5, 4, 3, 2 (A3, A2, A1, A0) | U1-7, 8, 9, 10 |
| P2-18 (R/W) | U1-11 **e** U3-29 (/WE) |
| P2-31 (RESET, ativo em 0) | U1-13 |
| U1-14 (EXTM, só puxa para 0) | P2-32 (EXTM, já tem pull-up de 1 kΩ na placa-mãe) |
| U1-15 (/CE) | U3-22 (/CE1) |
| U1-16 (SA12) | U3-4 (A12) |
| U1-19, 18, 17 (BLK0, BLK1, BLK2) | U3-3 (A14), U3-31 (A15), U3-2 (A16) |
| P2-40 (Ø2) | U3-30 (CE2) |
| GND | U3-24 (/OE), U3-16, U1-12 |
| P2-2..13 (A0–A11) | U3: A0-12, A1-11, A2-10, A3-9, A4-8, A5-7, A6-6, A7-5, A8-27, A9-26, A10-23, A11-25 |
| P2-15 (A13) | U3-28 (A13) |
| P2-49..42 (D0–D7) | U3-13, 14, 15, 17, 18, 19, 20, 21 (DQ0–DQ7) |
| P2-25 (+5 V) | U1-24, U2-16, U3-32 |

Mapa da SRAM: o endereço físico é **bloco × 16K + deslocamento**. O deslocamento é $0000–$0FFF para o banco a de $D000, $1000–$1FFF para o banco b e $2000–$3FFF para $E000–$FFFF.

### 6.3 Como a lógica funciona

* **Relógio = fim do acesso a $C08x.** O 74HCT138 fica em 0 durante um acesso a $C080–$C08F (IOSEL do TK2000 só existe em Ø2). Na **borda de subida**, no fim do acesso, a GAL grava os registradores com A0–A3 ainda válidos. É o mesmo princípio do U2 da placa original e do Language Card.
* **A2 = 0** atualiza o modo:
  - `RD = A0 ⊕ A1` (leitura da expansão);
  - `PRE = A0`;
  - `WE = A0 · PRE anterior` (escrita só no segundo acesso "ímpar");
  - `BK = A3` (banco de 4K).
* **A2 = 1** atualiza só o bloco: `BLK = A3 A1 A0`. Com o jumper de 64K, o A3 é ignorado.
* **/CE da SRAM** = janela $D000–$FFFF **e** (leitura **e** RD **ou** escrita **e** WE). O CE2 = Ø2 limita o acesso à fase útil do ciclo e /WE = R/W.
* **EXTM** vai a 0 só nas **leituras** da janela com RD=1, e só então a ROM e a RAM interna saem do barramento. A saída da GAL é usada como coletor aberto (tri-state com saída em 0).
* **RESET** zera tudo: memória principal, banco a, bloco 0.

A tabela de verdade foi conferida numa simulação dos registradores com as sequências da tabela do manual ($C081 ×1/×2, $C083, $C082, $C080, $C085, $C08D, $C088, $C089 ×2, $C08B e o jumper de 64K). **O arquivo .jed não foi incluído**: compile o `.pld` com o GALasm, ou converta para o WinCUPL. Confira as equações no seu compilador antes de gravar.

### 6.4 Diferenças em relação à placa original

| Item | Original | Simplificada |
|---|---|---|
| Ligação | ~40 fios + 3 cortes de trilha | conector P2, nada na placa-mãe |
| Memória | 8 ou 16 × 4164, compartilhando a temporização da placa-mãe | 1 SRAM 128K×8 |
| Como tira a ROM | intercepta MAP e desvia o CAS | EXTM |
| Blocos 4–7 | bit extra no esquema; manual diz "reservado" | $C08C–$C08F (igual ao esquema de 128K, à Saturn e ao MemTest) |
| Detecção pela ROM ($EF3A, flag `$47`) | funciona na placa original (mecanismo ainda não entendido) | **provavelmente não responde** (ver seção 9) |
| Escrita na janela com MAP=1 ($C05B) | a placa desvia o CAS da fileira interna | a RAM interna também recebe a escrita (o EXTM só atua nas leituras) |

### 6.5 Cuidados de temporização (verificar no osciloscópio)

* O registrador grava na subida de /C08X. O A0–A3 precisa continuar válido nesse instante. No 6502 NMOS a 1 MHz isso é folgado, e é o mesmo esquema do Language Card. Confira se o TK2000 tiver um 65C02.
* **EXTM** precisa estabilizar cedo no ciclo. Ele é combinacional a partir do endereço, então fica pronto cerca de 15 ns depois do endereço.
* Escrita na SRAM: termina na descida de Ø2 (CE2). O 6502 mantém dados e endereço alguns ns depois disso. Se aparecerem erros de escrita, atrase o fim do CE2 ou troque /WE por um sinal qualificado.

## 7. Como testar: TK2000-MemTest

O programa de teste desta expansão é o **TK2000-MemTest**: **https://github.com/TabajaraLabs/TK2000-MemTest**

* Imagem TKDOS 3.3 bootável (`memtest_v1.01.dsk`), executável, fonte comentado e manual em PDF.
* Testa os **64K da placa-mãe** e a **expansão de 64K ou 128K**. Detecta quantos blocos respondem (4 = 64K, 8 = 128K) e mostra endereço, bloco/banco e bits com defeito, com um mapa animado de 1K em 1K.
* Tem um **teste dos modos de $C080–$C08B**: para cada modo mostra de onde veio a leitura e para onde foi a gravação, e `OK` ou `DIFERE`. É o que vai confirmar, em hardware real, se a placa original e esta versão simplificada se comportam como na tabela da seção 3.
* O MemTest detecta a expansão gravando assinaturas nos blocos, **sem depender do flag `$47` da ROM**. Por isso serve também para a versão simplificada.
* O MemTest foi validado no emulador (fork [TabajaraLabs/tk2000](https://github.com/TabajaraLabs/tk2000)) e também **ainda não foi testado em hardware real**.

Roteiro sugerido para a primeira montagem da versão simplificada:
1. **Antes da SRAM**, com a GAL e o 138 no soquete e o micro ligado, confira com o osciloscópio:
   - pulsos em /C08X ao fazer `PEEK(49280)`;
   - o EXTM continua em 1 com a expansão desligada.
2. Instale a SRAM, ligue e confira que o micro dá boot normalmente. Depois do RESET a expansão fica desligada.
3. Rode o MemTest: primeiro o teste completo, depois o teste dos modos. Se algo der `DIFERE`, anote a tela e abra uma *issue* aqui ou no repositório do MemTest.

## 8. Programação: exemplos

Exemplos ilustrativos, **não testados em hardware**. Use leituras (`LDA`/`BIT`) para trocar o modo.

```asm
; Ligar a RAM do bloco 0 para leitura e escrita
        LDA $C084        ; bloco 0 (A)
        LDA $C081
        LDA $C081        ; 2 acessos: RAM leitura + escrita, banco a de $D000
        ...              ; agora $D000-$FFFF eh RAM da expansao
        LDA $C080        ; volta para a ROM

; Copiar a ROM para a RAM do bloco 1 (le ROM, grava RAM)
        LDA $C085        ; bloco 1 (B)
        LDA $C083
        LDA $C083        ; le a ROM, grava na RAM
        ...              ; laco: LDA (ptr),Y / STA (ptr),Y de $D000 a $FFFF
        LDA $C082        ; agora so leitura da RAM: a "ROM" copiada esta ativa
```

Regras práticas:
* **Não troque o modo com o código rodando dentro da janela** $D000–$FFFF. A rotina de troca deve estar na RAM baixa.
* Interrupções: se a janela estiver com a RAM ligada, os vetores $FFFA–$FFFF vêm da RAM. Copie os vetores antes ou desligue as interrupções.
* Instruções de leitura-modificação-escrita (`INC $C081`) fazem **dois acessos** e já liberam a escrita, como no Language Card.

## 9. Pontos em aberto

1. **Detecção pela ROM:** a ROM grava $05 em $C088 e espera ler $05 em $C080. Ainda não se sabe como a placa original devolve esse valor; talvez seja um efeito do barramento de dados da RAM. A versão simplificada provavelmente vai deixar o flag `$47` em 0. Falta descobrir o que muda no TK2000 II quando a ROM "não vê" a expansão.
2. **Blocos 4–7** na placa de 128K original: o esquema tem o bit extra, mas o manual só descreve A–D. Falta confirmar se ficam em $C08C–$C08F.
3. **"Dois acessos"**: a lógica exata do U3/U5 da placa original. Ela pode exigir duas **leituras**, como o Language Card da Apple.
4. **EXTM** desligar a ROM inteira em $D000–$FFFF: segundo a PAL reconstruída (`ROM1_CS` depende de EXTM), sim. Falta confirmar em bancada.
5. Numeração dos CIs da placa do **TK2000 II** (o ponto "1U50" do CASDIS).

## 10. Arquivos deste repositório

```
README.md / README.pdf                         este documento
gal/expansao128k_v1.01.pld                     equações da GAL22V10 (GALasm) - versão simplificada
hardware/original/esquema_expansao_128K_TK2000II.jpg   esquema TO112 (Microdigital, 04/85)
hardware/original/tk2000_com_expansao_de_64K.jpg       foto da placa de 64K instalada
docs/manual/TK2000_II_manual_tecnico_pag122_tabela_expansao.png   tabela dos registradores
docs/manual/TK2000_II_manual_tecnico_pag123_notas_expansao.png    notas do manual
docs/analise/TK2000_128K_vs_Saturn128_v2.md/.pdf       análise do esquema e comparação com a Saturn 128K
```

## 11. Referências e créditos

* Esquema e reprodução da placa do TK2000 (KiCad Rev. 3) e equações da PAL U41 (Victor Trucco): https://github.com/clemarfolly/Microdigital-TK2000
* Manual técnico do TK2000 II, capítulo V.6, pp. 120–123 (Microdigital).
* Manual da **Saturn 128K RAM Board** (Saturn Systems), capítulo de informação técnica.
* Programa de teste: https://github.com/TabajaraLabs/TK2000-MemTest
* Referência comparativa MPF-II × TK2000 (ROMs, mapa de memória, expansão): https://github.com/TabajaraLabs/comparacao-tk2000-mpfII
* Emulador usado nos testes do MemTest: https://github.com/TabajaraLabs/tk2000 (fork do emulador de Fábio Belavenuto)

## Licença

Conteúdo original sob **CC BY‑NC 4.0**: uso livre, inclusive em outros projetos, **desde que citada a origem (Tabajara Labs)** e **sem fins comerciais**. Detalhes em [`LICENCA.md`](LICENCA.md); texto legal em `LICENSE`. Material de terceiros mantém as licenças originais.
