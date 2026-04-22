# 14 - Quirks, open bus e compatibilidade

## Open bus

Muitas leituras em areas nao implementadas retornam ultimo valor do barramento.
Alguns jogos dependem desse comportamento implicitamente.

## Casos tipicos de quirk

- Registradores read-twice com latch
- Bits nao implementados preservando valor antigo
- Prioridade de sprite em limites por linha
- VRAM read prefetch com repeticao inesperada

## Politica de implementacao

- Comecar simples: `lastBusValue`
- Registrar divergencias encontradas por jogo
- Evoluir com flags de compatibilidade internas

## Estrategia de depuracao

- Logger com categoria por subsistema (CPU, PPU, DMA)
- Breakpoint por endereco de I/O
- Comparacao de trace com emuladores de referencia

## Meta

Compatibilidade progressiva sem comprometer arquitetura limpa.
