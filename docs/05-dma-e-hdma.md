# 05 - DMA e HDMA

## Conceitos

O SNES possui 8 canais. Cada canal pode operar como:

- **DMA geral (GP-DMA):** transferencia em bloco, CPU pausa
- **HDMA:** transferencia por HBlank, por linha

## Registradores-chave

- `420B`: inicia DMA por mascara de canais
- `420C`: habilita HDMA por mascara
- `43x0-43xA`: parametros por canal

### Tabela bit a bit por canal (`x = 0..7`)

| Endereco | Nome | Tipo | Bits | Resumo |
| --- | --- | --- | --- | --- |
| `43x0` | DMAPx | R/W | `7` dir, `6` indirect(HDMA), `4-3` A step, `2-0` mode | Parametros do canal |
| `43x1` | BBADx | R/W | `7-0` | Porta B-bus (`21xx`) alvo/fonte |
| `43x2/3/4` | A1TxL/H/B | R/W | `23-0` | Endereco A-bus (DMA) ou tabela HDMA |
| `43x5/6` | DASxL/H | R/W | `15-0` | Contador de bytes (DMA) ou endereco indireto (HDMA) |
| `43x7` | DASBx | R/W | `7-0` | Banco do endereco indireto HDMA |
| `43x8/9` | A2AxL/H | R/W | `15-0` | Endereco atual da tabela HDMA |
| `43xA` | NTRLx | R/W | `7` repeat, `6-0` line count | Estado de linhas HDMA |

### `DMAPx` (detalhamento)

| Campo | Valores | Efeito |
| --- | --- | --- |
| Direcao (`bit7`) | `0` A->B, `1` B->A | Define sentido da transferencia |
| End. mode HDMA (`bit6`) | `0` direto, `1` indireto | Origem de dados no HDMA |
| A-bus step (`bit4-3`) | `0` inc, `2` dec, `1/3` fixo | Como A1T avanca (DMA) |
| Transfer mode (`bit2-0`) | `0..7` | Quantidade/padrao por unidade |

### Transfer mode (`0..7`)

| Modo | Bytes/unidade | Padrao no B-bus |
| --- | --- | --- |
| 0 | 1 | `xx` |
| 1 | 2 | `xx, xx+1` |
| 2 | 2 | `xx, xx` |
| 3 | 4 | `xx, xx, xx+1, xx+1` |
| 4 | 4 | `xx, xx+1, xx+2, xx+3` |
| 5 | 4 | `xx, xx+1, xx, xx+1` |
| 6 | 2 | igual modo 2 |
| 7 | 4 | igual modo 3 |

## Campos essenciais (`43x0`)

- Direcao A->B ou B->A
- Modo direto/indireto (HDMA)
- Passo de endereco A-bus
- Transfer unit mode (0-7)

## Estrategia de emulacao

- Em `420B`, iterar canais 0..7 ativos
- Debitar ciclos por byte/unidade
- Bloquear CPU durante GP-DMA
- No inicio de frame/VBlank, preparar estado de HDMA
- A cada HBlank, processar canais HDMA ativos

## Exemplo simplificado

```go
func (d *DMAController) Start(mask byte) {
    for ch := 0; ch < 8; ch++ {
        if (mask & (1 << ch)) == 0 {
            continue
        }
        d.runChannel(ch)
    }
}
```

## Armadilhas comuns

- Uso simultaneo de mesmo canal em DMA e HDMA
- Modo de unidade incorreto (quebra VRAM/OAM/CGRAM)
- Timing de inicio HDMA fora de VBlank
