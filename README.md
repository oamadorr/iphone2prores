# iphone2prores

Script de linha de comando que converte vídeos gravados no iPhone (HEVC/H.264)
para **Apple ProRes 422 HQ**, o formato de edição nativo do DaVinci Resolve —
sem perder nenhuma informação além da já perdida na compressão original do
iPhone.

## Por que isso existe

O vídeo do iPhone vem em HEVC, um codec *long-GOP*: cada frame depende dos
vizinhos, então editar (cortar, arrastar no timeline, aplicar cor) exige
decodificar uma janela inteira de frames a cada movimento — pesado até em Mac
Apple Silicon. ProRes é *intra-frame*: cada frame é independente, então o
Resolve escrubbeia e grada em tempo real.

A conversão não é "sem perda" no sentido matemático estrito (o HEVC já
descartou informação na gravação), mas é **visualmente transparente** — nada
de detalhe adicional é jogado fora, só se reempacota num formato melhor para
editar.

## Pré-requisitos

- macOS
- [ffmpeg](https://ffmpeg.org) (inclui `ffprobe`):
  ```bash
  brew install ffmpeg
  ```

## Instalação

```bash
cp iphone2prores ~/.local/bin/
chmod +x ~/.local/bin/iphone2prores
```

(garanta que `~/.local/bin` está no seu `PATH`)

## Windows

O script é bash, então no Windows ele precisa rodar dentro de um ambiente
com bash + ffmpeg. Não é preciso reescrever nada — só escolher uma das opções
abaixo (a 1 é a mais robusta).

### Opção 1 — WSL (recomendado)

1. No PowerShell **como administrador**: `wsl --install` (pede reinício na
   primeira vez)
2. Dentro do Ubuntu/WSL, instale o ffmpeg:
   ```bash
   sudo apt update && sudo apt install -y ffmpeg
   ```
3. Copie o script para dentro do WSL (ou rode direto de onde ele já estiver —
   seus arquivos do Windows ficam acessíveis em `/mnt/c/Users/SeuUsuario/...`,
   então dá pra apontar direto pra pasta de vídeos sincronizada do iPhone):
   ```bash
   chmod +x iphone2prores
   ./iphone2prores /mnt/c/Users/SeuUsuario/Videos/iPhone
   ```

### Opção 2 — Git Bash

1. Instale o [Git for Windows](https://git-scm.com/download/win) (já traz o
   Git Bash)
2. Instale o ffmpeg:
   ```powershell
   winget install Gyan.FFmpeg
   ```
   (ou baixe manualmente em https://www.gyan.dev/ffmpeg/builds/ e adicione a
   pasta `bin` ao PATH do Windows)
3. Abra o Git Bash na pasta do script e rode:
   ```bash
   bash iphone2prores video.mov
   ```

> Não testei essas duas rotas numa máquina Windows real — segui a forma
> padrão de rodar bash + ffmpeg lá. Se algo não bater, abra uma issue.

## Uso

```bash
iphone2prores <arquivo.mov|pasta> [pasta_saida] [profile]
```

Exemplos:

```bash
iphone2prores IMG_1234.MOV                          # um arquivo único
iphone2prores ~/Movies/iPhone                        # pasta inteira -> ./ProRes ao lado
iphone2prores ~/Movies/iPhone ~/Desktop/Saida        # pasta de saída customizada
iphone2prores ~/Movies/iPhone ~/Desktop/Saida standard  # perfil menor
```

### Perfis (`profile`, opcional — padrão `hq`)

| Perfil     | Quando usar                                              |
|------------|-----------------------------------------------------------|
| `proxy`    | Preview rápido, menor arquivo                             |
| `lt`       | Corte rápido, qualidade reduzida                           |
| `standard` | Corte simples, boa qualidade, arquivo menor que `hq`       |
| `hq`       | **Padrão.** Edição/grading pesado, qualidade máxima prática|
| `4444`     | Só faz sentido com canal alfa (vídeo de iPhone não tem)    |
| `4444xq`   | Idem, ainda mais pesado                                    |

## Observações

- **Dolby Vision / HDR**: se você grava com Dolby Vision ativado nas
  configurações de câmera (iPhone 12 Pro ou mais recente), o metadado
  dinâmico (RPU) não sobrevive à conversão — só a camada base HLG/bt2020
  fica. Isso é esperado: o Resolve não usa esse RPU para grading, então não
  se perde nada que importe na prática de edição.
- **Cor preservada**: o script detecta `color_primaries`/`color_trc`/
  `color_space` do arquivo original via `ffprobe` e retagueia o ProRes de
  saída com os mesmos valores, evitando cores "lavadas" ou saturadas demais.
- **Tamanho do arquivo**: ProRes 422 HQ gera arquivos bem maiores que o
  original. É esperado — é um codec de edição, não de entrega.
- **Áudio**: convertido para PCM 24-bit sem compressão, evitando uma segunda
  geração de perda.
- **Lote**: apontando para uma pasta, o script converte todos os `.mov`/`.mp4`
  (case-insensitive) e pula os que já foram convertidos antes.
