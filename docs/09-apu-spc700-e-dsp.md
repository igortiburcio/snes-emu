# 09 - APU (SPC700 e DSP)

## Arquitetura separada

O audio do SNES roda em um subsistema proprio:

- CPU SPC700
- DSP de audio
- 64 KB de Sound RAM

A CPU principal nao acessa Sound RAM diretamente.

## Ponte CPU principal <-> APU

- Portas `2140-2143` no lado da CPU principal
- Portas equivalentes no lado SPC700
- Protocolo de handshake por software

### Registradores de comunicacao (lado CPU principal)

| Endereco | Nome | Tipo | Descricao |
| --- | --- | --- | --- |
| `2140` | APUI00 | R/W | Porta 0 CPU <-> APU |
| `2141` | APUI01 | R/W | Porta 1 CPU <-> APU |
| `2142` | APUI02 | R/W | Porta 2 CPU <-> APU |
| `2143` | APUI03 | R/W | Porta 3 CPU <-> APU |

Observacoes:

- `2144-217F` sao espelhos das quatro portas.
- Essas portas nao substituem emulacao de SPC700/DSP, mas viabilizam boot de varios jogos com APU stub.

## Estrategia de v1

- Implementar registradores de porta com semantica correta
- Manter APU como stub inicialmente
- Garantir que jogos que esperam handshake nao travem

## Evolucao posterior

1. Emular SPC700 completo
2. Implementar timers e I/O da APU
3. Implementar DSP com mixagem precisa

## Exemplo de interface

```go
type APU interface {
    Step()
    ReadPort(i int) byte
    WritePort(i int, v byte)
}
```

## Testes uteis

- ROMs que testam upload de driver de audio
- Jogos com tela inicial dependente de resposta da APU
