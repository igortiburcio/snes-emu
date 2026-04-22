# 03 - Mapa de memoria

## Visao geral

O SNES usa endereco de 24 bits (`0x000000` a `0xFFFFFF`), dividido em banco (8 bits) + offset (16 bits).

Regioes principais:

- WRAM: `7E:0000-7F:FFFF`
- Espelho de 8 KB de WRAM: `00-3F/80-BF:0000-1FFF`
- I/O: `00-3F/80-BF:2100-21FF`, `4200+`, `4300+`
- ROM cartucho: variando por LoROM/HiROM

### Tabela resumida de mapeamento

| Bancos | Offset | Conteudo |
| --- | --- | --- |
| `00-3F`, `80-BF` | `0000-1FFF` | Espelho dos primeiros 8 KB de WRAM |
| `00-3F`, `80-BF` | `2100-21FF` | I/O B-bus (PPU/APU/WRAM ind.) |
| `00-3F`, `80-BF` | `4200-5FFF` | I/O CPU, DMA, timers, joypad |
| `7E-7F` | `0000-FFFF` | WRAM (128 KB total) |
| LoROM | `xx:8000-FFFF` | Janela de ROM de 32 KB |
| HiROM | `40-7D/C0-FF:0000-FFFF` | Janela de ROM de 64 KB |

### Portas de memoria indireta (`2180-2183`)

| Endereco | Nome | Tipo | Descricao |
| --- | --- | --- | --- |
| `2180` | WMDATA | R/W | Le/escreve byte em WRAM no ponteiro atual e auto incrementa |
| `2181` | WMADDL | W | Bits 7-0 do endereco WRAM |
| `2182` | WMADDM | W | Bits 15-8 do endereco WRAM |
| `2183` | WMADDH | W | Bit 16 do endereco WRAM |

## LoROM vs HiROM

- **LoROM:** blocos de 32 KB tipicamente em `xx:8000-FFFF`
- **HiROM:** blocos de 64 KB em bancos altos

Seu parser de header deve detectar mapeamento e tamanho de SRAM.

## Open bus

Leituras em regioes invalidas podem retornar ultimo valor no barramento.
No comeco, pode-se modelar com `lastBusValue` para subir compatibilidade.

## Exemplo de roteamento de bus em Go

```go
func (b *Bus) Read8(addr uint32) byte {
    bank := byte(addr >> 16)
    off := uint16(addr)

    switch {
    case b.isLowWRAMMirror(bank, off):
        return b.wram[off&0x1FFF]
    case bank == 0x7E || bank == 0x7F:
        return b.wram[addr-0x7E0000]
    case b.isIO(bank, off):
        return b.io.Read(off)
    case b.isROM(bank, off):
        return b.cart.Read(addr)
    default:
        return b.lastBusValue
    }
}
```

## Cuidados

- Espelhos por banco/offset
- Waitstates diferentes (impactam timing)
- Regioes expandidas e chips especiais (fora do escopo v1)
