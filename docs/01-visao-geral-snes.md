# 01 - Visao geral do SNES

## O que e o SNES em termos de emulacao

O SNES e um sistema com varios blocos rodando em paralelo:

- CPU principal Ricoh 5A22 (baseado em 65C816)
- PPU1/PPU2 para video
- APU (SPC700 + DSP de audio)
- Memorias separadas (WRAM, VRAM, OAM, CGRAM, Sound RAM)
- DMA/HDMA para transferencia rapida

Para emular bem, nao basta executar instrucoes de CPU. E preciso coordenar tempo, barramentos e registradores de I/O.

## Macro arquitetura

- **CPU (5A22):** executa codigo do jogo, controla registradores de video/audio e inicia DMA.
- **PPU:** renderiza scanline por scanline, com BGs, sprites, janelas, color math e Mode 7.
- **APU:** processa audio de forma quase independente; comunicacao via portas 2140-2143.
- **Bus:** roteia leituras/escritas para WRAM, cartucho, I/O e espelhos.

## Estrategia de implementacao recomendada

1. Boot de ROM simples + loop CPU funcional.
2. Mapa de memoria LoROM/HiROM + I/O basico.
3. Render BG minimo (modo 1) + paleta.
4. DMA para VRAM/CGRAM/OAM.
5. NMI/VBlank + polling de controle.
6. APU stub com handshake correto.
7. Melhorar compatibilidade/timing.

## Niveis de precisao

- **Funcional:** roda parte dos jogos, sem sincronismo fino.
- **Scanline-level:** comportamento visual consistente para maioria dos jogos.
- **Cycle-level:** necessario para edge cases e hacks mais sensiveis.

Versao 1 recomendada: scanline-level com pontos criticos de ciclo (DMA, NMI, registradores sensiveis).

## Exemplo de topologia em Go

```go
type Emulator struct {
    CPU *CPU
    PPU *PPU
    APU *APU
    Bus *Bus
    DMA *DMAController

    MasterCycles uint64
}

func (e *Emulator) StepMasterCycle() {
    e.CPU.Step()
    e.PPU.Step()
    e.APU.Step()
    e.DMA.Step()
    e.MasterCycles++
}
```

## Checklist da fase inicial

- Carregar ROM e detectar mapeamento
- Reset com vetores corretos
- Ler/escrever WRAM e I/O base
- Gerar VBlank/NMI
- Exibir frame minimo
