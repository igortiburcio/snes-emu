# 04 - Registradores de I/O

## Blocos principais

- `0x2100-0x21FF`: PPU e portas relacionadas
- `0x2140-0x2143`: comunicacao CPU <-> APU
- `0x2180-0x2183`: acesso indireto a WRAM
- `0x4016-0x4017`: joypad manual
- `0x4200-0x421F`: controle CPU, interrupcoes, joypad auto, math
- `0x4300-0x437F`: configuracao DMA/HDMA (8 canais)

## Tabela de registradores centrais (bit a bit)

### Controle CPU e interrupcoes

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `4200` | NMITIMEN | W | `7` NMI en, `5` V-IRQ en, `4` H-IRQ en, `0` auto joypad | Habilita NMI/IRQ HV e auto leitura de joypad |
| `4201` | WRIO | W | `7-0` | Porta programavel de I/O |
| `4207/4208` | HTIME | W | `8-0` | Valor alvo de H counter para IRQ |
| `4209/420A` | VTIME | W | `8-0` | Valor alvo de V counter para IRQ |
| `4210` | RDNMI | R/Ack | `7` NMI pendente | Ler faz ack do flag de NMI |
| `4211` | TIMEUP | R/Ack | `7` IRQ pendente | Ler faz ack do flag de IRQ HV |
| `4212` | HVBJOY | R | `7` VBlank, `6` HBlank, `0` joy busy | Estado de blanking e auto joypad |

### Math on-chip

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `4202` | WRMPYA | W | `7-0` | Multiplicando 8 bits |
| `4203` | WRMPYB | W | `7-0` | Multiplicador 8 bits; inicia multiplicacao |
| `4204/4205` | WRDIVL/H | W | `15-0` | Dividendo 16 bits |
| `4206` | WRDIVB | W | `7-0` | Divisor 8 bits; inicia divisao |
| `4214/4215` | RDDIVL/H | R | `15-0` | Quociente da divisao |
| `4216/4217` | RDMPYL/H | R | `15-0` | Resto da divisao ou produto da multiplicacao |

### Joypad

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `4016` | JOYWR/JOYA | W/R | serial | Strobe de escrita e leitura manual porta A |
| `4017` | JOYB | R | serial | Leitura manual porta B |
| `4218-421F` | JOY1-4 L/H | R | 16 bits por controle | Resultado de auto joypad read |

### DMA/HDMA start

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `420B` | MDMAEN | W | `7-0` mask | Inicia GP-DMA em canais setados |
| `420C` | HDMAEN | W | `7-0` mask | Habilita HDMA para o frame |

### PPU base (subset essencial)

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `2100` | INIDISP | W | `7` force blank, `3-0` brightness | Controle geral de display |
| `2105` | BGMODE | W | `2-0` modo BG, `7-4` tile size | Seleciona modo e tamanho de tile por BG |
| `2115` | VMAIN | W | `7` inc no high/low, `3-2` translate, `1-0` step | Modo de acesso a VRAM |
| `2121` | CGADD | W | `7-0` | Endereco de CGRAM |
| `212C/212D` | TM/TS | W | `4-0` OBJ/BG4..BG1 | Layers em main/sub screen |
| `2133` | SETINI | W | interlace/hires/etc | Config de display extendida |

## Semantica importante

- Registradores write-only devem retornar open bus quando lidos
- Alguns registradores sao latched/read-twice
- Leituras podem limpar flags (ex.: NMI/TIMEUP)

## Exemplo de dispatcher

```go
func (io *IO) Read(off uint16) byte {
    switch off {
    case 0x4210:
        v := io.rdnmi
        io.rdnmi &^= 0x80
        return v
    case 0x4212:
        return io.hvbjoy
    default:
        return io.openBus
    }
}

func (io *IO) Write(off uint16, v byte) {
    io.openBus = v
    switch off {
    case 0x4200:
        io.nmitimen = v
    case 0x420B:
        io.StartDMA(v)
    case 0x420C:
        io.hdmaen = v
    }
}
```

## Checklist

- Definir tabela de registradores implementados
- Marcar comportamento de read side effects
- Cobrir espelhos e enderecos nao usados
