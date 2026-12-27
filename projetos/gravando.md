![Gravando — Errou uma fala? Repita só aquela cena. Telas de início por voz e de take finalizado.](./imagens/gravando-capa.png)

**Gravando** é um aplicativo Android para quem grava vídeos sozinho. Você escreve um roteiro, acompanha as falas na tela da câmera e usa a voz para começar a gravar ou repetir uma cena.

## Do roteiro ao vídeo final

**Por que os últimos 10 minutos mudam tudo no futebol?** Esse é o tema do vídeo que aparece nas capturas da Play Store. O roteiro tem cinco cenas. A abertura precisou de quatro tentativas, e as outras quatro cenas ficaram prontas de primeira.

![Roteiro dividido em cinco cenas e gravação da primeira fala sobre os minutos finais de uma partida, com teleprompter e indicador de voz.](./imagens/gravando-roteiro.png)

**Divida o texto em cenas.** Na abertura, o apresentador pergunta por que os minutos finais de uma partida parecem valer mais que os anteriores. Na cena seguinte, ele explica como o time que está ganhando recua para proteger o resultado. Cada trecho pode ser gravado separadamente.

**Grave sem voltar até o celular.** Toque em **Gravar** e diga **“Começar”** quando estiver pronto. O teleprompter mostra a fala da cena junto à câmera. Na configuração da imagem, dois segundos de silêncio encerram o take. Se você voltar a falar antes disso, a gravação continua.

![Quatro versões da primeira cena e resumo com o Take 4 aprovado na abertura, cinco takes aprovados e três descartados.](./imagens/gravando-montagem.png)

**Escolha a melhor abertura.** Ao terminar uma fala, diga **“Não”** para refazer a cena. Na tela **Takes desta cena**, você pode assistir às tentativas, selecionar a que preferir e tocar em **Usar**. No exemplo, o **Take 4** foi escolhido para abrir o vídeo.

**Monte o vídeo.** Confira a lista de **Takes aprovados** e toque em **Gerar vídeo final**. O Gravando reúne os cinco trechos na ordem do roteiro. Você também pode baixar um take individual para editar ou compartilhar.

## Por dentro do Gravando

Desenvolvi o aplicativo em **Kotlin** com **Jetpack Compose** e usei a API **Camera2** do Android para controlar a câmera.

**Como o app distingue uma fala de um comando?** O Vosk reconhece comandos no próprio aparelho, sem internet. Durante a gravação, o app suspende os comandos e usa o detector de voz do WebRTC para acompanhar as pausas. Assim, você pode dizer “sim” ou “não” no meio de uma fala sem encerrar a cena.

**O que acontece se o roteiro mudar?** Cada sessão guarda uma cópia do roteiro no banco de dados local, com o Room. Você pode atualizar a análise para outra partida e ainda consultar as falas da gravação anterior.

**Como o app monta o vídeo?** Para cada cena, ele identifica o take escolhido e calcula o trecho a aproveitar a partir do início da fala e da pausa final. A montagem roda em segundo plano. Se você começar outra gravação, a câmera ganha prioridade.

---

**Em breve na Play Store** · [Política de privacidade](https://github.com/MichaelWelbert/gravando-privacy) · [Voltar ao perfil](../README.md)
