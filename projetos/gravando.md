![Gravando — Grave no seu ritmo, cena por cena. O personagem do app acompanha o roteiro no celular apoiado em um tripé.](./imagens/gravando-capa.png)

## O desafio de gravar sozinho

Quem grava sozinho também opera a câmera. Para corrigir uma frase, o apresentador interrompe a explicação, volta ao celular, reinicia a gravação e tenta recuperar o ritmo. Na edição, precisa localizar a melhor versão de cada fala entre arquivos com nomes e imagens quase idênticos.

O **Gravando** é um aplicativo Android para produzir vídeos com o celular, do roteiro à montagem final. Com a câmera posicionada, o apresentador pode iniciar a gravação por voz, acompanhar o texto na tela e repetir uma cena sem sair do enquadramento. O aplicativo mantém cada tentativa vinculada à fala correspondente.

## Do roteiro ao vídeo final

O roteiro funciona como um plano de gravação. Em um tutorial, por exemplo, cada etapa pode ocupar uma cena. Se a explicação do segundo passo precisar de uma correção, basta regravar essa cena. A abertura e os demais passos continuam disponíveis para a montagem.

![Do roteiro à câmera. O editor organiza as falas em cenas e o teleprompter exibe a fala da vez sobre a imagem da câmera.](./imagens/gravando-roteiro.png)

### Gravação por voz

O comando **“Começar”** inicia a gravação. O teleprompter exibe o texto da cena sobre a imagem da câmera, próximo à lente. A rolagem pode seguir uma velocidade fixa ou acompanhar a leitura em tempo real, inclusive quando o apresentador faz uma pausa para demonstrar algo.

Depois da primeira fala, um intervalo de silêncio configurável encerra a tomada, também chamada de *take*. Na revisão por voz, **“Sim”** aprova a tomada e **“Não”** inicia outra tentativa da mesma cena. No modo automático, a sessão segue para a próxima cena ao fim do tempo de decisão. Os controles por toque continuam à disposição.

![Das cenas ao vídeo. A tela de revisão permite comparar as versões de uma cena e o resumo mostra os takes aprovados na ordem do roteiro.](./imagens/gravando-montagem.png)

### Revisão e montagem

A tela de revisão agrupa os takes de cada cena, inclusive os que ficaram de fora da primeira seleção. É possível comparar as versões e recuperar uma fala anterior sem procurar o trecho na linha do tempo de um vídeo longo.

Depois da seleção, o Gravando reúne os takes na ordem do roteiro e aplica o intervalo escolhido entre as cenas. Os arquivos originais ficam no aparelho. Quem preferir editar em outro aplicativo também pode exportar as cenas individualmente.

## Por dentro do Gravando

O Gravando foi desenvolvido em **Kotlin** para **Android**. Uma das decisões centrais foi processar a voz no próprio aparelho. Isso permite gravar sem conexão com a internet e mantém o áudio da apresentação no celular durante o reconhecimento.

### Quando “não” é a primeira palavra da cena

Na transição automática entre cenas, dizer **“Não”** permite repetir a gravação anterior. Mas e se a próxima fala começar com **“Não precisa decorar o roteiro inteiro”**? Executar o comando imediatamente cortaria a primeira frase da nova cena.

O **Vosk** reconhece as palavras e o **WebRTC VAD** detecta os períodos de fala e silêncio. O Gravando combina esses sinais com o texto da próxima cena. Se a fala prevista começa com “não”, o app só aceita a palavra isolada como comando depois de **um segundo de silêncio**. Se a frase continuar nesse intervalo, a gravação segue.

### Um teleprompter que acompanha as pausas

Uma dificuldade do reconhecimento de voz é que a última palavra pode mudar enquanto a frase ainda está sendo pronunciada. Mover o texto a cada resultado parcial faria o apresentador perder a linha de leitura.

O teleprompter compara as palavras já confirmadas com o roteiro para localizar a linha atual. Entre essas referências, estima o avanço pelo ritmo da fala. Quando o apresentador faz uma pausa, a rolagem também para.

### Arquitetura e Clean Code

O Gravando usa um único módulo Android. A **camada de apresentação** fica em **feature**, com telas e ViewModels agrupados por funcionalidade. Em **core**, o domínio define as regras da sessão, os repositórios cuidam dos dados e os componentes de mídia controlam a captura e a montagem.

O editor de roteiros ilustra a separação de responsabilidades. A tela mostra o texto e indica se as alterações foram salvas. O ViewModel coordena as edições e recebe pelo construtor um repositório definido por uma interface. A implementação que usa o Room concentra o acesso ao banco de dados.

**Estrutura resumida dos pacotes**

```text
gravando/
├── feature/
│   ├── preparation/    Editor de roteiro
│   ├── scripts/        Lista de roteiros
│   ├── recording/      Tela de gravação
│   └── sessions/       Revisão dos takes
├── navigation/         Rotas entre telas
└── core/
    ├── domain/         Regras da sessão
    │   ├── repository/ Contratos de dados
    │   └── usecase/    Casos de uso
    ├── data/           Repositórios
    │   └── local/      Banco Room e DAOs
    ├── capture/        Captura de áudio e vídeo
    ├── voice/          Reconhecimento de voz
    ├── prompt/         Leitura do roteiro
    ├── generation/     Coordenação da montagem
    └── export/         Geração do arquivo final
```

A **injeção de dependências é manual**. O **AppContainer** cria e conecta os componentes do aplicativo. Em um teste do editor, um repositório em memória simula um salvamento lento. Se o autor continuar escrevendo, a confirmação da versão anterior precisa deixar claro que ainda há alterações pendentes.

### Tecnologias e decisões de implementação

**Interface Android.** O **Jetpack Compose** e o **Material 3** dão forma às telas do aplicativo. Os ViewModels publicam as mudanças de estado via **StateFlow**. As **corrotinas do Kotlin** permitem que a interface continue respondendo enquanto o app salva um roteiro ou prepara uma sessão.

**Armazenamento local.** O **Room** guarda os roteiros, as sessões e os registros dos takes. Ao iniciar uma sessão a partir de um roteiro, o app cria uma cópia das cenas. Assim, é possível atualizar o roteiro para outro vídeo e consultar o texto original na sessão anterior. O **DataStore** guarda preferências como idioma, tema e ajustes da câmera.

**Idiomas.** O **ML Kit** analisa o texto para identificar o idioma do roteiro. O Gravando inclui modelos de voz do **Vosk** para português, inglês e espanhol. O reconhecimento funciona offline desde o primeiro uso.

**Captura de mídia.** A API **Camera2** controla a câmera e o **AudioRecord** fornece o áudio do microfone para a gravação e a análise da fala. O **MediaCodec** codifica áudio e vídeo, e o **MediaMuxer** reúne as duas faixas em um arquivo MP4.

**Geração do vídeo.** Antes de iniciar a montagem, o Gravando salva a seleção dos takes e os pontos de corte. Assim, uma montagem interrompida pode ser retomada com as escolhas originais, mesmo que a seleção mude depois. O **Media3 Transformer** gera o vídeo em segundo plano. Se outra gravação começar, a câmera tem prioridade e a montagem é pausada.

**Testes.** Os testes com **JUnit** verificam situações como pausas durante a leitura, comandos incorporados ao roteiro e alterações feitas durante o salvamento. O **Robolectric** permite testar componentes que dependem do Android sem precisar de um aparelho físico.

## Disponibilidade

O Gravando está em **fase de testes fechados na Google Play**. O lançamento para o público geral está previsto para breve, com distribuição pela **Play Store em todos os países**.

[Política de privacidade](https://github.com/MichaelWelbert/gravando-privacy) · [Voltar ao perfil](../README.md)
