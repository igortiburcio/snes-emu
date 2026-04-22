# 11 - Cartuchos, mapeamento e coprocessadores

## Escopo da versao 1

Foco em cartuchos sem chips especiais:

- LoROM
- HiROM
- SRAM com bateria

## Header de ROM

Campos uteis:

- Tipo de mapeamento
- Tamanho ROM/SRAM
- Indicadores de velocidade
- Checksums

Heuristicas podem ser necessarias para ROMs homebrew ou dumps inconsistentes.

### Campos praticos do header (guia de parser)

| Offset relativo ao header | Campo | Uso no emulador |
| --- | --- | --- |
| `+0x15` | Map mode | Detectar LoROM/HiROM e velocidade |
| `+0x16` | Cart type | Indica RAM/bateria/chips especiais |
| `+0x17` | ROM size | Tamanho em potencia de 2 |
| `+0x18` | SRAM size | Reserva e mapeamento de save RAM |
| `+0x1E/+0x1F` | Checksum/complement | Validacao basica de dump |

Observacao: offsets exatos dependem se o header base detectado foi LoROM (`0x7FC0`) ou HiROM (`0xFFC0`).

## SRAM

- LoROM: comum em bancos altos (`70-7D` etc.)
- HiROM: comum em faixa `30-3F:6000-7FFF`
- Persistencia em arquivo (`.srm`) no host

## Coprocessadores (apenas documentacao inicial)

- SA-1
- SuperFX (GSU)
- DSP-1/2/3/4
- S-DD1
- SPC7110
- CX4

Eles alteram mapa de memoria, timing e ate modelo de execucao. Devem entrar depois da base estavel.

## API sugerida de cartucho

```go
type Cartridge interface {
    Read(addr uint32) byte
    Write(addr uint32, v byte)
    SaveRAM() []byte
    LoadRAM(data []byte)
}
```
