# 12 - Timing, interrupcoes e sincronizacao

## Por que timing importa

No SNES, varios bugs visuais e travamentos aparecem por diferencas pequenas de timing:

- NMI fora da janela correta
- DMA/HDMA em momento errado
- Leitura de status antes/depois do latch

## Eventos principais

- HBlank por scanline
- VBlank por frame
- NMI de VBlank
- IRQ por HV timer (`4207-420A` + `4200`)

### Registradores de timing/IRQ

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `4200` | NMITIMEN | W | `7` NMI, `5` VIRQ, `4` HIRQ | Habilita fontes de interrupcao |
| `4207/4208` | HTIME | W | `8-0` | Comparador horizontal |
| `4209/420A` | VTIME | W | `8-0` | Comparador vertical |
| `4210` | RDNMI | R/Ack | `7` NMI flag | Leitura reconhece NMI |
| `4211` | TIMEUP | R/Ack | `7` IRQ flag | Leitura reconhece IRQ HV |
| `4212` | HVBJOY | R | `7` VBlank, `6` HBlank, `0` joy busy | Estado instantaneo de video/input |

## Modelo de sincronizacao recomendado

- Clock mestre virtual
- CPU/PPU/APU andam com razao fixa
- Scheduler de eventos (NMI, IRQ, HBlank, VBlank, DMA)

## Exemplo de scheduler simples

```go
func (e *Emulator) Step() {
    e.cpuStepBudget()
    e.ppuStepBudget()
    e.apuStepBudget()
    e.handleVideoEvents()
    e.handleInterrupts()
}
```

## Ordem pratica de precisao

1. Scanline-level consistente
2. Ajustar timings de DMA/NMI
3. Refinar casos ciclo-a-ciclo quando necessario
