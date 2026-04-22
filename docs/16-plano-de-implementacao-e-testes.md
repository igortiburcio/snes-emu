# 16 - Plano de implementacao e testes

## Milestones

Backlog acionavel com issues detalhadas: `17-backlog-tecnico-issues.md`.

### M1 - Base executavel

- Loader de ROM (LoROM/HiROM)
- CPU reset + execucao basica
- Bus com WRAM/ROM/I/O minimo
- Issues: `SNES-001` a `SNES-007`

### M2 - Video minimo

- PPU scanline skeleton
- INIDISP, BGMODE e frame buffer simples
- NMI de VBlank
- Issues: `SNES-008` a `SNES-014`

### M3 - Transferencias e memoria de video

- DMA para VRAM/CGRAM/OAM
- Acesso indireto WRAM (`2180`)
- Ajustes de timing essenciais
- Issues: `SNES-015` a `SNES-021`

### M4 - Input + APU bridge

- Joypad manual/auto
- Portas 2140-2143 com handshake confiavel
- Issues: `SNES-022` a `SNES-026`

### M5 - Compatibilidade

- Quirks prioritarios
- Testes com jogos reais
- Regressao automatizada
- Issues: `SNES-027` a `SNES-035`

## Tipos de teste

- Unitarios de instrucoes CPU
- ROMs de validacao de PPU/DMA
- Smoke test de boot por conjunto de ROMs

## Indicadores de progresso

- Percentual de ROMs que chegam a tela inicial
- Frames sem crash em benchmark fixo
- Divergencias de trace por subsistema

## Ferramentas recomendadas

- Comparacao de log contra emulador de referencia
- Captura de frame para diff visual
- CI com testes deterministas
