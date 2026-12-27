![VaiVolta — Onde estão os seus retornáveis?](./imagens/vaivolta-capa.png#gh-light-mode-only)![VaiVolta — Onde estão os seus retornáveis?](./imagens/vaivolta-capa-dark.png#gh-dark-mode-only)

## Há galões suficientes para a próxima entrega?

Um restaurante pede 15 galões de água para a manhã seguinte. A distribuidora tem 20 galões no total, mas parte deles ainda está com os clientes. Antes de confirmar a entrega, a equipe precisa saber **quantos estão no depósito e quem ainda tem galões para devolver**.

O comprovante de venda informa quanta água saiu. Para saber quantos galões estão disponíveis, é preciso conferir também as devoluções, que podem ocorrer dias depois. Quando a equipe anota essas quantidades em cadernos ou conversas de WhatsApp, até uma consulta simples pode exigir a revisão de várias visitas.

O **VaiVolta** é um aplicativo Android que registra entregas e devoluções, calcula o saldo de cada cliente e mostra quantos itens estão disponíveis para a próxima rota. Funciona **sem login e sem internet**, inclusive durante as entregas. Cada negócio escolhe um tipo de retornável para acompanhar, como galões de água, botijões de gás, engradados de bebidas, paletes ou um item personalizado.

## Da entrega à conferência do estoque

![O cadastro da Padaria Modelo mostra cinco galões. O formulário permite registrar quantos o cliente levou e quantos devolveu na mesma visita.](./imagens/vaivolta-registro.png)

### O saldo de cada cliente

A **Padaria Modelo** já estava com cinco galões quando a distribuidora começou a usar o VaiVolta. O campo **Saldo inicial** permite registrar esses cinco galões sem precisar reconstruir as entregas anteriores.

Na última visita, a padaria recebeu mais três galões e não devolveu nenhum. Na ficha do cliente, o entregador toca em **Registrar movimentação**, informa três em **Levou** e mantém **Devolveu** em zero. Quando há entrega e recolhimento na mesma visita, os dois valores ficam juntos no histórico.

![O histórico mostra o saldo inicial de cinco galões e uma saída de três. Dos 20 galões da distribuidora, oito estão com clientes e 12 estão disponíveis.](./imagens/vaivolta-estoque.png)

### O que pode sair na próxima rota

A Padaria Modelo está com **oito galões**. O histórico mostra os cinco do saldo inicial e os três da última entrega. Como os demais estão no depósito, a distribuidora tem **12 galões disponíveis** dos 20 que possui. Para atender ao pedido do restaurante, precisa recolher pelo menos **três galões vazios** antes da saída.

Uma devolução muda a localização dos galões. Já uma compra, perda ou quebra altera o total que pertence ao negócio. O VaiVolta registra esses ajustes separadamente para que a equipe possa explicar tanto a mudança no estoque quanto o saldo de cada cliente.

O histórico permite pesquisar por cliente e filtrar as movimentações por período. No plano Premium, a distribuidora também pode compartilhar um relatório em **PDF** ou exportar os dados em **CSV** para conferência em planilha.

## Por dentro do VaiVolta

O desafio central foi manter a ficha do cliente, o histórico e a quantidade disponível coerentes, mesmo quando uma movimentação precisa ser corrigida no fim do dia.

### Uma entrega lançada duas vezes

Se a saída de três galões para a padaria fosse registrada em duplicidade, o saldo passaria de oito para onze e sobrariam apenas nove galões disponíveis. Corrigir só a ficha da padaria deixaria o estoque errado.

O VaiVolta usa consultas SQL no **Room** para calcular o saldo a partir das entregas e devoluções válidas. Ao cancelar o lançamento duplicado, o registro continua visível no histórico como cancelado e sai do cálculo. A padaria volta a ter oito galões e a distribuidora volta a ter 12 disponíveis. O total de 20 permanece o mesmo.

### Quando a devolução supera o saldo

Um cliente que tinha dois galões recebe quatro e devolve três na mesma visita. A diferença entre entradas e saídas parece plausível, mas a devolução inclui um galão a mais do que o saldo registrado. Somar a entrega nova antes de conferir a devolução esconderia essa diferença.

Por isso, o VaiVolta compara o que voltou com o saldo **anterior à visita**. Se houver uma divergência, o aplicativo mostra o saldo e pede confirmação. O entregador pode corrigir a quantidade ou confirmar o que recebeu e deixar a diferença pendente para conferência. O Room grava a movimentação e a pendência em uma única transação. Se uma das etapas falhar, o banco desfaz a operação inteira.

### Arquitetura e Clean Code

A separação de responsabilidades é um dos princípios de **Clean Code** aplicados no VaiVolta. Durante o preenchimento, o **ViewModel** calcula uma prévia do saldo para a interface. Ao receber a confirmação, o repositório consulta novamente os registros locais e valida a movimentação antes de salvá-la.

O **Hilt** injeta os repositórios pelo construtor dos ViewModels. Nos testes, essa separação permite simular uma entrega com estoque insuficiente e verificar se o formulário preserva os dados quando o usuário cancela a confirmação.

### Tecnologias e decisões de implementação

**Interface Android.** O **Kotlin**, o **Jetpack Compose** e o **Material 3** formam a base da interface. O **Navigation Compose** conecta a lista de clientes, a ficha individual e o formulário de movimentação.

**Atualização dos saldos.** O **Room** mantém os registros no SQLite do aparelho. Com **Kotlin Coroutines**, **Flow** e **StateFlow**, as telas acompanham mudanças nos registros e atualizam o resumo do estoque sem exigir uma nova consulta manual.

**Preferências e privacidade.** O **DataStore** guarda preferências, como o tema da interface. Os cadastros e as movimentações permanecem no aparelho. Se o backup do Android estiver ativo, o sistema pode incluir esses dados na cópia de segurança da conta Google.

**Relatórios e assinatura.** O **PdfDocument** do Android gera os relatórios, e o **FileProvider** permite compartilhar os arquivos com outros aplicativos. A biblioteca **Google Play Billing** gerencia a assinatura Premium, que inclui exportação em PDF e CSV e remove o limite de 30 clientes ativos do plano gratuito.

**Testes.** Os testes com **JUnit**, **Robolectric** e **Room em memória** verificam como entregas, devoluções e cancelamentos afetam os saldos. Outros cenários cobrem toques repetidos ao salvar e observações com vírgulas que precisam permanecer em uma única coluna do CSV.

## Disponibilidade

O lançamento do VaiVolta está previsto para breve na **Play Store**. O plano gratuito permite cadastrar até **30 clientes ativos**. A assinatura **Premium** oferece clientes ilimitados e relatórios em PDF e CSV.

O código-fonte fica em **repositório privado** por se tratar de um produto comercial com monetização por assinatura via Google Play.

[Política de privacidade](https://github.com/MichaelWelbert/vaivolta-privacy) · [Voltar ao perfil](../README.md)
