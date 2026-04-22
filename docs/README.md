# Documentacao do emulador SNES em Go

Este diretorio concentra a base tecnica para construir um emulador de SNES (foco inicial: console base, sem coprocessadores especiais).

## Escopo da versao 1

- CPU 5A22/65C816
- PPU (BG/OBJ, VRAM, OAM, CGRAM, modos 0-7)
- DMA/HDMA
- APU em nivel de arquitetura e sincronizacao inicial
- Controle de entrada
- Cartuchos LoROM/HiROM e SRAM
- Timing, interrupcoes e ciclo de frame

## Fora do escopo inicial (documentado como avancado)

- SA-1, SuperFX, DSP-n, S-DD1, SPC7110, CX4 e chips similares
- Mappers exoticos de multicart/piratas

## Ordem sugerida de leitura

1. `01-visao-geral-snes.md`
2. `02-cpu-5a22-e-65c816.md`
3. `03-mapa-de-memoria.md`
4. `04-io-registers.md`
5. `05-dma-e-hdma.md`
6. `06-ppu-fundamentos.md`
7. `07-ppu-vram-cgram-oam.md`
8. `08-ppu-modos-bg-e-mode7.md`
9. `09-apu-spc700-e-dsp.md`
10. `10-entrada-controles.md`
11. `11-cartuchos-mapeamento-e-coprocessadores.md`
12. `12-timing-interrupcoes-e-sincronizacao.md`
13. `13-boot-sequencia-reset-e-vetores.md`
14. `14-quirks-open-bus-e-compatibilidade.md`
15. `15-arquitetura-do-emulador-em-go.md`
16. `16-plano-de-implementacao-e-testes.md`
17. `17-backlog-tecnico-issues.md`

## Fonte principal

- fullsnes: `https://problemkaputt.de/fullsnes.htm`

Use esta documentacao como base de projeto. O ideal e implementar por milestones pequenos, sempre com ROMs de teste e validacao de regressao.

## Atualizacoes

- Os documentos tecnicos agora incluem tabelas de registradores com foco bit a bit.
- O plano (`16`) foi desdobrado em backlog executavel com issues (`17`).
