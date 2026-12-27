![Gravando — Errou uma fala? Repita só aquela cena.](./imagens/gravando-capa.png)

**Gravando** é um aplicativo Android para quem grava vídeos sozinho. Você divide o roteiro em cenas, lê cada fala na tela da câmera e escolhe por voz quais tomadas entram no vídeo final.

## Como gravar uma receita em três cenas

Imagine que você quer ensinar a fazer café gelado. Divida a receita em três cenas. Na primeira, pergunte como evitar que o café fique aguado. Na segunda, mostre como congelar o café. Na última, coloque os cubos no copo e complete com leite.

![Editor com as três falas de Café gelado e câmera com a pergunta de abertura no teleprompter.](./imagens/gravando-roteiro.png)

**Prepare o roteiro.** Toque em **Gravar** e escreva uma fala por cena. Abra o vídeo com uma pergunta como **“Quer fazer um café gelado sem deixar a bebida aguada?”**

**Grave sem voltar até o celular.** Diga **“Começar”** e leia a fala no teleprompter. Neste exemplo, a tomada termina depois de três segundos de silêncio. Se você voltar a falar antes disso, a gravação continua. Dá para ajustar esse tempo ou encerrar a tomada com um toque.

![Revisão da segunda tomada e resumo de Café gelado com três tomadas aprovadas e duração estimada de 14 segundos.](./imagens/gravando-montagem.png)

**Escolha a versão que ficou melhor.** Se você tropeçar na primeira fala, espere a pergunta **“Usar esta tomada?”** e diga **“Não”** para repetir a abertura. Se gostar da segunda tentativa, diga **“Sim”** para seguir para a próxima cena. Você ainda pode recuperar a primeira versão pelo botão **Tomadas**.

**Gere o vídeo final.** No resumo, confira as três tomadas, ajuste o intervalo entre elas e toque em **Gerar vídeo final**. O app monta as cenas na ordem do roteiro e preserva as gravações originais. Você pode salvar o vídeo completo ou compartilhar uma tomada separadamente.

*Telas do app capturadas no emulador com dados de demonstração e imagem de câmera simulada.*

## Por dentro do Gravando

O app foi desenvolvido em **Kotlin** com **Jetpack Compose**. A câmera usa a API **Camera2** do Android.

**Como o app distingue uma fala de um comando?** O Vosk reconhece comandos no próprio aparelho, sem internet. Durante a gravação, o app suspende os comandos e usa o detector de voz do WebRTC para acompanhar as pausas. Assim, você pode dizer “sim” ou “não” no meio de uma fala sem encerrar a cena.

**O que acontece se o roteiro mudar?** O app guarda uma cópia do roteiro em cada sessão usando o Room. Você pode adaptar a receita para outro vídeo e ainda consultar as falas que usou na gravação anterior.

**Como o app monta o vídeo?** Para cada cena, ele identifica a tomada escolhida e calcula o trecho a aproveitar a partir do início da fala e da pausa final. A montagem roda em segundo plano. Se você começar outra gravação, a câmera ganha prioridade.

---

**Em breve na Play Store** · [Política de privacidade](https://github.com/MichaelWelbert/gravando-privacy) · [Voltar ao perfil](../README.md)
