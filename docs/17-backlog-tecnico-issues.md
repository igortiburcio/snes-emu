# 17 - Backlog tecnico (issues por milestone)

Este backlog transforma o plano macro em itens rastreaveis. Cada issue tem objetivo, criterio de aceite e dependencia.

## Convencoes

- Prefixo: `SNES-XXX`
- Labels sugeridas: `cpu`, `ppu`, `dma`, `apu`, `input`, `infra`, `timing`, `compat`
- Status: `todo`, `doing`, `blocked`, `done`

## M1 - Base executavel

### SNES-001 - Loader de ROM

- Objetivo: carregar arquivo `.sfc/.smc`, remover header de 512 bytes quando detectado.
- Aceite: ROM carregada em memoria com tamanho valido e checksum basico calculado.
- Dependencias: nenhuma.

### SNES-002 - Detectar mapeamento LoROM/HiROM

- Objetivo: detectar e validar heuristica de header em `0x7FC0`/`0xFFC0`.
- Aceite: parser retorna mapeamento e tamanhos ROM/SRAM para ROMs de teste.
- Dependencias: `SNES-001`.

### SNES-003 - Bus basico (WRAM + ROM + open bus)

- Objetivo: implementar `Read8/Write8` com espelhos de WRAM e fallback open bus.
- Aceite: testes unitarios cobrindo regioes espelhadas e leituras invalidas.
- Dependencias: `SNES-001`, `SNES-002`.

### SNES-004 - Core CPU reset e fetch loop

- Objetivo: resetar CPU por vetor e executar loop fetch/decode/execute minimo.
- Aceite: PC inicia pelo vetor de reset e percorre opcodes basicos sem panic.
- Dependencias: `SNES-003`.

### SNES-005 - Nucleo 65C816 (opcodes base)

- Objetivo: implementar conjunto inicial de opcodes para boot de ROMs simples.
- Aceite: suite de testes de instrucoes base passa (LDA/STA/JMP/JSR/RTS/branches).
- Dependencias: `SNES-004`.

### SNES-006 - Flags M/X e modos 8/16

- Objetivo: garantir transicoes corretas de largura de registradores.
- Aceite: testes especificos de mudanca de `M/X` e efeitos em A/X/Y.
- Dependencias: `SNES-005`.

### SNES-007 - Harness de testes de CPU

- Objetivo: criar runner de testes deterministicos para CPU e bus.
- Aceite: pipeline local executa testes e gera relatorio de regressao.
- Dependencias: `SNES-003`, `SNES-005`, `SNES-006`.

## M2 - Video minimo

### SNES-008 - Esqueleto de PPU por scanline

- Objetivo: modelar scanline/dot e transicoes de HBlank/VBlank.
- Aceite: contadores de linha/ciclo evoluem de forma estavel por frame.
- Dependencias: `SNES-003`.

### SNES-009 - INIDISP, TM/TS e BGMODE

- Objetivo: implementar registradores basicos de controle de tela.
- Aceite: forcar blank e ligar/desligar layers altera saida de frame.
- Dependencias: `SNES-008`.

### SNES-010 - Framebuffer e saida de video minima

- Objetivo: publicar buffer de frame 256x224 (ou 239) para frontend.
- Aceite: frame valido gerado continuamente sem corrupcao de memoria.
- Dependencias: `SNES-008`.

### SNES-011 - NMI de VBlank

- Objetivo: disparar NMI com `4200` bit 7 e `4210` com ack de leitura.
- Aceite: ROM de teste detecta NMI na janela correta.
- Dependencias: `SNES-008`, `SNES-004`.

### SNES-012 - BG modo 1 minimo

- Objetivo: renderizar tiles BG com paleta basica no modo 1.
- Aceite: ROM de teste exibe padrao de tiles esperado.
- Dependencias: `SNES-009`, `SNES-010`.

### SNES-013 - Sprite pipeline inicial (OBJ)

- Objetivo: renderizar OBJ com prioridade basica e transparencia.
- Aceite: sprites visiveis e ordenacao minima correta.
- Dependencias: `SNES-010`.

### SNES-014 - Testes de regressao visual (M2)

- Objetivo: capturar frames e fazer diff de imagem em cenarios fixos.
- Aceite: suite detecta regressao visual acima de limiar definido.
- Dependencias: `SNES-012`, `SNES-013`.

## M3 - Transferencias e memoria de video

### SNES-015 - VRAM: VMAIN/VMADD/VMDATA + prefetch

- Objetivo: implementar acesso de VRAM com auto incremento e prefetch.
- Aceite: ROM de teste confirma sequencia esperada de leitura/escrita.
- Dependencias: `SNES-009`.

### SNES-016 - CGRAM: CGADD/CGDATA/RDCGRAM

- Objetivo: implementar escrita/leitura double-step de paleta.
- Aceite: cores carregadas batem com padrao conhecido.
- Dependencias: `SNES-009`.

### SNES-017 - OAM: OAMADD/OAMDATA/RDOAM

- Objetivo: implementar acesso de OAM com regras write/read-twice.
- Aceite: atributos de sprite persistem e leem corretamente.
- Dependencias: `SNES-013`.

### SNES-018 - GP-DMA canais 0..7

- Objetivo: implementar `420B` + `43x*` para transferencias em bloco.
- Aceite: ROM de teste carrega VRAM/OAM/CGRAM via DMA com sucesso.
- Dependencias: `SNES-015`, `SNES-016`, `SNES-017`.

### SNES-019 - HDMA por HBlank

- Objetivo: processar tabelas HDMA direta/indireta por linha.
- Aceite: efeito de scroll por linha funciona em ROM de teste.
- Dependencias: `SNES-008`, `SNES-018`.

### SNES-020 - Acesso indireto WRAM (`2180-2183`)

- Objetivo: suportar ponteiro de WRAM com auto incremento.
- Aceite: testes de leitura/escrita sequencial passam.
- Dependencias: `SNES-003`.

### SNES-021 - Timing minimo de DMA/NMI

- Objetivo: ajustar ordem de eventos entre DMA, HBlank, VBlank e NMI.
- Aceite: testes de sincronizacao deixam de falhar em ROMs sensiveis.
- Dependencias: `SNES-011`, `SNES-018`, `SNES-019`.

## M4 - Input + APU bridge

### SNES-022 - Joypad manual (`4016/4017`)

- Objetivo: implementar latch/strobe e shift serial de bits.
- Aceite: ROM de teste de input manual valida ordem dos botoes.
- Dependencias: nenhuma.

### SNES-023 - Auto joypad (`4218-421F`)

- Objetivo: preencher registradores de joypad no periodo correto.
- Aceite: leitura automatica bate com snapshot de input.
- Dependencias: `SNES-022`, `SNES-011`.

### SNES-024 - Portas APU (`2140-2143`) e espelhos

- Objetivo: implementar barramento de comunicacao CPU/APU.
- Aceite: escrita/leitura e espelhos (`2144-217F`) funcionam.
- Dependencias: `SNES-003`.

### SNES-025 - APU stub com handshake robusto

- Objetivo: evitar deadlock em jogos que aguardam resposta da APU.
- Aceite: jogos de teste avancam da tela de boot.
- Dependencias: `SNES-024`.

### SNES-026 - Infra de input host

- Objetivo: mapear teclado/controle do host para estado interno de joypad.
- Aceite: mapeamento configuravel e polling estavel.
- Dependencias: `SNES-022`.

## M5 - Compatibilidade

### SNES-027 - Open bus consistente

- Objetivo: consolidar `lastBusValue` e excecoes conhecidas.
- Aceite: leituras nao mapeadas reproduzem comportamento esperado.
- Dependencias: `SNES-003`, `SNES-015`.

### SNES-028 - Latches e read side effects

- Objetivo: padronizar registradores com comportamento de ack/read-twice.
- Aceite: `RDNMI/TIMEUP/RD*` passam em ROMs de teste dedicadas.
- Dependencias: `SNES-011`, `SNES-015`, `SNES-016`, `SNES-017`.

### SNES-029 - IRQ HV (`4207-420A`)

- Objetivo: implementar comparadores H/V e disparo de IRQ.
- Aceite: ROM de teste de IRQ HV passa sem desvio de timing critico.
- Dependencias: `SNES-008`, `SNES-021`.

### SNES-030 - Janela e color math

- Objetivo: implementar `2123-212B`, `2130-2132` com casos comuns.
- Aceite: efeitos de mascara e blend funcionam em cenarios de referencia.
- Dependencias: `SNES-012`, `SNES-013`.

### SNES-031 - Mode 7 minimo

- Objetivo: implementar amostragem afim basica com `M7A..M7Y`.
- Aceite: cenario de rotacao/escala renderizado corretamente.
- Dependencias: `SNES-012`.

### SNES-032 - Ferramentas de trace e debug

- Objetivo: logs filtraveis por subsistema e breakpoint em I/O.
- Aceite: reproduzir e isolar divergencia em teste real de compatibilidade.
- Dependencias: `SNES-007`.

### SNES-033 - Suite de ROMs de regressao

- Objetivo: catalogar ROMs de CPU/PPU/DMA/input/timing para CI local.
- Aceite: relatorio por commit com taxa de sucesso e deltas.
- Dependencias: `SNES-014`, `SNES-021`, `SNES-023`.

### SNES-034 - Metricas de compatibilidade

- Objetivo: medir boot rate, tempo ate tela inicial e estabilidade por frame.
- Aceite: dashboard textual com baseline e evolucao por milestone.
- Dependencias: `SNES-033`.

### SNES-035 - Hardening v1

- Objetivo: estabilizar release sem coprocessadores especiais.
- Aceite: criterio minimo de compatibilidade atingido e documentado.
- Dependencias: `SNES-027` a `SNES-034`.

## Tarefas operacionais recomendadas

- Criar template de issue com secoes: contexto, objetivo, aceite, testes, riscos.
- Manter matriz `issue -> testes` para rastreabilidade.
- Fazer PR pequeno (1 a 3 issues) para reduzir regressao.
