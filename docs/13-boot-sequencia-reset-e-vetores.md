# 13 - Boot, reset e vetores

## Sequencia de inicializacao

Em alto nivel:

1. Estado inicial de registradores
2. Leitura do vetor de reset
3. Inicio da execucao no endereco apontado
4. Setup de PPU/APU/stack/DP pelo codigo da ROM

## Vetores

O 65C816 possui vetores distintos para modo emulacao e nativo.
Seu core precisa resolver corretamente bancos e offsets ao buscar vetores.

### Tabela de vetores mais usados

| Vetor | Endereco | Uso |
| --- | --- | --- |
| RESET | `FFFC-FFFD` | Ponto de entrada apos reset |
| NMI (emulacao) | `FFFA-FFFB` | Rotina de VBlank |
| IRQ/BRK (emulacao) | `FFFE-FFFF` | IRQ geral e BRK |
| NMI (nativo) | `FFEA-FFEB` | NMI em modo nativo |
| IRQ (nativo) | `FFEE-FFEF` | IRQ em modo nativo |
| BRK (nativo) | `FFE6-FFE7` | BRK em modo nativo |

### Registradores de estado no reset (guia inicial)

| Bloco | Estado inicial tipico |
| --- | --- |
| CPU | `E=1`, `P~0x34`, `S=0x01FF`, `PB=0` |
| PPU | display em estado seguro ate setup da ROM |
| DMA/HDMA | desativados |
| APU ports | valores zerados ou indefinidos conforme fase de boot |

## Registradores com valor de reset

Diversos I/O iniciam com valores padrao conhecidos. Nem todos resetam igual em soft reset/power-on.
Para v1, priorize comportamento que permita boot da maioria das ROMs comerciais.

## Exemplo de reset em Go

```go
func (c *CPU) Reset() {
    c.Emulation = true
    c.P = 0x34
    c.S = 0x01FF
    lo := c.Bus.Read8(0x00FFFC)
    hi := c.Bus.Read8(0x00FFFD)
    c.PB = 0x00
    c.PC = uint16(lo) | (uint16(hi) << 8)
}
```

## Checklist

- Vetor de reset correto para LoROM/HiROM
- Flags e stack coerentes
- I/O defaults minimamente compativeis
