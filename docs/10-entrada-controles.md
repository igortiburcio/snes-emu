# 10 - Entrada e controles

## Joypads

O SNES le controles por serializacao de botoes.

Registradores relevantes:

- Escrita `4016` (strobe)
- Leitura `4016/4017` (manual)
- Leitura automatica em `4218-421F`

### Tabela de registradores de controle

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `4016` | JOYWR (W) | W | `0` strobe | Latch dos controles no modo manual |
| `4016` | JOYA (R) | R | serial | Bit serial controle porta A |
| `4017` | JOYB (R) | R | serial | Bit serial controle porta B |
| `4200` | NMITIMEN | W | `0` auto joypad req | Habilita auto leitura no periodo correto |
| `4218/4219` | JOY1L/H | R | 16 bits | Estado do joypad 1 |
| `421A/421B` | JOY2L/H | R | 16 bits | Estado do joypad 2 |
| `421C/421D` | JOY3L/H | R | 16 bits | Estado do joypad 3 |
| `421E/421F` | JOY4L/H | R | 16 bits | Estado do joypad 4 |

## Modos de leitura

- **Manual:** software controla strobe e clock de leitura
- **Auto joypad read:** hardware preenche registradores em janela especifica

## Mapeamento de botoes (padrao)

- B, Y, Select, Start, Up, Down, Left, Right, A, X, L, R

## Estrategia em Go

- Interface de input desacoplada da emulacao
- Snapshot por frame (ou por scanline) para estabilidade

```go
type InputProvider interface {
    Poll() JoypadState
}

type JoypadState struct {
    A, B, X, Y bool
    L, R bool
    Select, Start bool
    Up, Down, Left, Right bool
}
```

## Armadilhas

- Leitura com timing errado gera input fantasma
- Ordem de bits precisa ser consistente
