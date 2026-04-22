# 06 - PPU fundamentos

## Componentes

- PPU1/PPU2
- Layers BG1-BG4
- OBJ (sprites)
- Main screen e sub screen
- Janela (window mask)
- Color math (add/sub)

## Fluxo de renderizacao

1. Avaliar pixel por prioridade de layers
2. Aplicar mascara de janela
3. Combinar main/sub (color math)
4. Aplicar brilho global

## Registradores de controle inicial

- `2100` (INIDISP): brilho e forced blank
- `212C/212D`: enable de layers em main/sub
- `2130-2132`: color math
- `2133`: modo interlace/hires

### Tabelas bit a bit (base de render)

#### `2100` - INIDISP

| Bits | Campo | Descricao |
| --- | --- | --- |
| 7 | Force blank | `1` = tela preta e acesso amplo a VRAM/OAM/CGRAM |
| 6-4 | Unused | Manter como escrito/open bus conforme modelo |
| 3-0 | Brightness | Brilho mestre (`0` apaga, `1-15` niveis) |

#### `212C` / `212D` - TM / TS

| Bit | Layer |
| --- | --- |
| 4 | OBJ |
| 3 | BG4 |
| 2 | BG3 |
| 1 | BG2 |
| 0 | BG1 |

`212C` controla main screen; `212D` controla sub screen.

#### `2130` - CGWSEL (resumo)

| Campo | Descricao |
| --- | --- |
| Window/mask | Como janela afeta color math |
| Main/Sub select | Fonte para combinacao de cor |

#### `2131` - CGADSUB (resumo)

| Campo | Descricao |
| --- | --- |
| Add/Sub | Soma ou subtracao de cores |
| Half | Meio brilho no resultado |
| Enable per layer | Quais layers participam |

#### `2133` - SETINI (subset)

| Bit | Campo | Descricao |
| --- | --- | --- |
| 3 | Pseudo-hires | 512 horizontal via main+sub |
| 2 | Overscan vertical | 224 vs 239 linhas (NTSC/PAL depende do contexto) |
| 1 | OBJ interlace mode | Ajuste de escala vertical de OBJ |
| 0 | Interlace | Habilita varredura interlace |

## Modelo de scanline

Um modelo pratico inicial:

- Render por scanline em buffer de frame
- Atualizar flags HBlank/VBlank por janela temporal
- Emitir NMI no inicio de VBlank (se habilitado)

## Exemplo de API em Go

```go
type PPU struct {
    Scanline int
    Dot      int
    Framebuf [240][256]uint16
}

func (p *PPU) Step() {
    p.Dot++
    if p.Dot >= 341 {
        p.Dot = 0
        p.Scanline++
    }
}
```

## Meta da v1

- Render estavel em modos comuns (0/1/3)
- Sprite basico funcional
- Janela/color math progressivos
