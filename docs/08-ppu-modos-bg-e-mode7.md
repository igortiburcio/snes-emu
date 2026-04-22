# 08 - PPU: modos BG e Mode 7

## Modos graficos

- Modo 0: 4 BGs 4 cores
- Modo 1: 2 BGs 16 cores + 1 BG 4 cores (muito comum)
- Modos 2/4/6: offset-per-tile
- Modo 3/4: BG1 em 256 cores
- Modo 7: plano afim com rotacao/escala

## BG tilemap e tileset

- Base do mapa: `2107-210A`
- Base de caracteres: `210B/210C`
- Scroll: `210D-2114`

Cada tilemap carrega indice de tile, paleta e bits de prioridade/flip.

### Registradores de modo BG (bit a bit)

#### `2105` - BGMODE

| Bits | Campo | Descricao |
| --- | --- | --- |
| 7-4 | Tile size BG4..BG1 | `0` 8x8, `1` 16x16 (dependendo do modo) |
| 3 | BG3 priority (modo 1) | Ajusta ordem de prioridade do BG3 |
| 2-0 | Mode | Seleciona modo `0..7` |

#### `2106` - MOSAIC

| Bits | Campo | Descricao |
| --- | --- | --- |
| 7-4 | Mosaic size | Tamanho de bloco `1x1` ate `16x16` |
| 3-0 | Enable BG4..BG1 | Liga efeito por BG |

#### `2107-210A` - BGnSC

| Bits | Campo | Descricao |
| --- | --- | --- |
| 7-2 | Screen base | Base do tilemap em VRAM (passo de 2 KB) |
| 1-0 | Screen size | 32x32, 64x32, 32x64, 64x64 tiles |

#### `210B/210C` - BG12NBA/BG34NBA

| Campo | Descricao |
| --- | --- |
| Nibbles por BG | Base de tiles de cada BG (passo de 8 KB) |

#### `210D-2114` - BGnHOFS/BGnVOFS

| Tipo | Descricao |
| --- | --- |
| Write-twice | Scroll horizontal/vertical por BG |

## Mode 7

- Matriz afim por registradores `211B-2120`
- Base unica de dados em VRAM
- Usado para efeitos de rotacao/chao/pseudo-3D

### Registradores principais de Mode 7

| Endereco | Nome | Tipo | Resumo |
| --- | --- | --- | --- |
| `211A` | M7SEL | W | Configura flip/overflow/wrapping |
| `211B` | M7A | W (twice) | Matriz A |
| `211C` | M7B | W (twice) | Matriz B |
| `211D` | M7C | W (twice) | Matriz C |
| `211E` | M7D | W (twice) | Matriz D |
| `211F` | M7X | W (twice) | Centro X |
| `2120` | M7Y | W (twice) | Centro Y |

## Ordem de implementacao recomendada

1. Modo 1 sem janela/color math
2. Sprites com prioridade basica
3. Modo 3 (256 cores)
4. Mode 7 minimo
5. Refinar modos especiais

## Exemplo de pipeline pixel

```go
func (p *PPU) ResolvePixel(x, y int) uint16 {
    bg := p.sampleBGsByPriority(x, y)
    obj := p.sampleOBJ(x, y)
    top := p.compose(bg, obj)
    return p.applyColorMath(top, x, y)
}
```
