# Receita na Medida

Quanto pesa uma xícara de farinha? O aplicativo leva o ingrediente em conta ao converter medidas. Com IA, você pode adaptar uma receita inteira ao seu idioma e às medidas da sua cozinha, inclusive a temperatura do forno.

[Ver código-fonte no GitHub](https://github.com/MichaelWelbert/ReceitaNaMedida)

## Telas do aplicativo

<p align="center"><img src="./imagens/receita-inicio.png" width="38%" alt="Tela inicial com as opções Converter medida e Adaptar receita"> &nbsp; <img src="./imagens/receita-medida.png" width="38%" alt="Conversão de xícaras de farinha de trigo para gramas"></p>

## Como funciona a conversão

Tanto a conversão de um ingrediente quanto a adaptação da receita inteira passam pela mesma função do Firebase. O Gemini interpreta o texto e identifica os ingredientes. O servidor aplica as regras de conversão de unidades e valida a resposta. O aplicativo confere o resultado e o exibe na tela.

## Por dentro do app

A interface em Jetpack Compose mostra o resultado da conversão e permite ajustar as porções. Para acompanhar esse fluxo no código, comece pela [camada de apresentação](https://github.com/MichaelWelbert/ReceitaNaMedida/tree/main/app/src/main/java/br/com/receitanamedida/presentation). Os [casos de uso](https://github.com/MichaelWelbert/ReceitaNaMedida/tree/main/app/src/main/java/br/com/receitanamedida/domain/usecase) coordenam a conversão e o registro no histórico. A [camada de dados](https://github.com/MichaelWelbert/ReceitaNaMedida/tree/main/app/src/main/java/br/com/receitanamedida/data) faz a comunicação com o Firebase e salva o histórico no aparelho.

**Android** · Kotlin · Jetpack Compose · Hilt · Firebase · Gemini

Em desenvolvimento.

[Voltar ao perfil](../README.md)
