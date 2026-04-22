# 07 - PPU: VRAM, CGRAM e OAM

## VRAM

- 64 KB para tiles e mapas
- Acesso via `2116/2117` (endereco) e `2118/2119` (dados)
- Incremento controlado por `2115`

Detalhe importante: leitura tem prefetch; primeira leitura apos mudar endereco pode repetir valor.

### Registradores de VRAM (bit a bit)

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `2115` | VMAIN | W | `7` inc gate, `3-2` translation, `1-0` step | Define incremento/traducao no acesso |
| `2116` | VMADDL | W | `7-0` | Endereco VRAM low (word addr) |
| `2117` | VMADDH | W | `7-0` | Endereco VRAM high (word addr) |
| `2118` | VMDATAL | W | `7-0` | Escrita byte baixo |
| `2119` | VMDATAH | W | `7-0` | Escrita byte alto |
| `2139` | RDVRAML | R | `7-0` | Leitura byte baixo (prefetch) |
| `213A` | RDVRAMH | R | `7-0` | Leitura byte alto (prefetch) |

## CGRAM

- 512 bytes (256 cores de 15 bits)
- Acesso via `2121` (indice) e `2122`/`213B` (dados)
- Escrita/leitura em duas etapas (low/high)

### Registradores de CGRAM (bit a bit)

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `2121` | CGADD | W | `7-0` | Endereco word (indice de cor 0..255) |
| `2122` | CGDATA | W | write-twice | 1o write = low, 2o write = high (7 bits uteis) |
| `213B` | RDCGRAM | R | read-twice | 1a leitura low, 2a high (bit alto pode vir de open bus) |

## OAM

- Atributos de 128 sprites + tabela extra
- Acesso via `2102/2103` (endereco) e `2104`/`2138` (dados)
- Comportamento write-twice em parte da area

### Registradores de OAM (bit a bit)

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `2102` | OAMADDL | W | `7-0` | Parte baixa do endereco/reload |
| `2103` | OAMADDH | W | `0` addr bit alto, `7` priority rotation | Parte alta + rotacao prioridade |
| `2104` | OAMDATA | W | write-twice parcial | Escrita de dados em OAM |
| `2138` | RDOAM | R | read-twice | Leitura sequencial de OAM |

## Restricoes temporais

- Acesso seguro de video memory em VBlank/Forced Blank
- Fora disso, comportamento parcial/inconsistente

## Estruturas de exemplo

```go
type VRAM [64 * 1024]byte
type CGRAM [512]byte
type OAM [544]byte

type PPUVideoMem struct {
    VRAM VRAM
    CGRAM CGRAM
    OAM OAM
}
```

## Checklist

- Implementar flip-flops de acesso duplo
- Implementar prefetch de VRAM
- Implementar auto-incremento correto
