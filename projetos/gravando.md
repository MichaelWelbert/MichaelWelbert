![Gravando — Grave no seu ritmo, cena por cena. O personagem do app acompanha o roteiro no celular apoiado em um tripé.](./imagens/gravando-capa.png)

Criei o **Gravando** para quem apresenta o vídeo e também cuida da câmera. Com o celular no tripé, você pode iniciar a gravação por voz, ler o roteiro na tela e repetir uma cena sem sair do lugar.

## Como funciona

Imagine que você terminou de gravar um tutorial e percebeu que pulou um detalhe no segundo passo. Se você dividiu o roteiro em cenas, basta gravar esse passo de novo. A abertura e o restante do tutorial já estão prontos.

![Do roteiro à câmera. O editor organiza as falas em cenas e o teleprompter exibe a fala da vez sobre a imagem da câmera.](./imagens/gravando-roteiro.png)

**Prepare as falas e diga “Começar”.** Depois de dividir o roteiro no editor, toque em **Gravar**. Quando estiver em posição, dê o comando de voz. O teleprompter mostra a fala da vez sobre a imagem da câmera e pode rolar em velocidade fixa ou acompanhar a sua leitura.

**Aprove ou repita.** Você escolhe quanto tempo de silêncio marca o fim de cada gravação, também chamada de take. Na revisão por voz, diga **“Sim”** para seguir ou **“Não”** para repetir. O app guarda as tentativas para você comparar depois.

![Das cenas ao vídeo. A tela de revisão permite comparar as versões de uma cena e o resumo mostra os takes aprovados na ordem do roteiro.](./imagens/gravando-montagem.png)

**Escolha as melhores falas.** Você pode voltar à primeira tentativa de uma cena mesmo depois de aprovar outra. Confira a seleção, ajuste a pausa entre as cenas e toque em **Gerar vídeo final**. O app reúne as gravações na ordem do roteiro e preserva os originais no celular.

## Por dentro do Gravando

Desenvolvi o app para **Android** em **Kotlin**, com **Jetpack Compose** na interface. Usei a **Camera2** para controlar a câmera e o **Room** para guardar os roteiros, as sessões e a escolha de cada tomada. O reconhecimento de voz funciona no próprio celular, mesmo sem internet.

### Quando “não” faz parte do roteiro

Um dos desafios foi distinguir o comando para refazer uma cena da primeira palavra da cena seguinte. Imagine que a próxima fala seja **“Não precisa decorar o roteiro inteiro”**. Se o app reagisse assim que ouvisse “não”, voltaria à cena anterior bem na hora em que você começou a nova.

No modo de avanço automático, o Gravando consulta o início da próxima fala. Se ela começa com “não”, o app espera **um segundo de silêncio** antes de aceitar a palavra isolada como comando. Se você continuar a frase nesse intervalo, a gravação segue.

O **Vosk** reconhece as palavras e o **WebRTC VAD** detecta a presença de voz. O app combina esses sinais com o roteiro para decidir quando refazer a cena.

### Como o teleprompter acompanha a leitura

O reconhecimento de voz pode corrigir uma palavra enquanto você ainda está falando. Se a tela seguisse cada correção, o texto poderia pular de uma linha para outra. Por isso, o Gravando usa as palavras já confirmadas para localizar sua posição no roteiro. Entre essas referências, estima o avanço pelo seu ritmo de fala. Se você faz uma pausa, o texto espera por você.

### Organização do projeto

Organizei as telas por funcionalidade em **feature**. Em **core**, separei a captura de áudio e vídeo das regras que interpretam a fala. Assim, consigo testar a interpretação de comandos e o avanço do texto com a câmera desligada.

```text
gravando/
├── feature/
│   ├── scripts/       Editor de roteiros
│   ├── recording/     Tela de gravação
│   └── sessions/      Revisão das tomadas
└── core/
    ├── domain/        Regras de gravação e leitura
    ├── capture/       Captura de áudio e vídeo
    ├── voice/         Reconhecimento de voz
    ├── prompt/        Sincronização da fala com o texto
    └── export/        Montagem do vídeo final
```

---

**Em breve na Play Store** · [Política de privacidade](https://github.com/MichaelWelbert/gravando-privacy) · [Voltar ao perfil](../README.md)
