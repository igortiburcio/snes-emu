# 15 - Arquitetura do emulador em Go

## Estrutura de pacotes sugerida

```text
internal/
  cpu/
  ppu/
  apu/
  dma/
  bus/
  cart/
  input/
  scheduler/
cmd/
  snes-emu/
```

## Principios

- Componentes desacoplados por interfaces
- Estado explicito (evitar globais)
- Determinismo para facilitar replay e testes
- Ferramentas de debug desde cedo

## Contratos centrais

```go
type Bus interface {
    Read8(addr uint32) byte
    Write8(addr uint32, v byte)
}

type Clocked interface {
    Step()
}
```

## Loop principal

- Avancar CPU/PPU/APU por budget sincronizado
- Processar eventos (NMI/IRQ/DMA/HDMA)
- Gerar frame e audio buffer
- Sincronizar com host (janela/audio/input)

## Persistencia

- Save RAM (`.srm`)
- Save state (fase posterior)

## Testabilidade

- Testes unitarios por bloco (CPU, mapeamento, DMA)
- Testes de integracao com ROM de teste
