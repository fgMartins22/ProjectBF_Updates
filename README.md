# Game Hub (BiGFifas)

Aplicativo de Windows para organizar seus jogos, consultar builds durante a partida (inclusive por cima do Baldur's Gate 3, com a sobreposição opcional) e acompanhar as horas jogadas na Steam. Este repositório existe **só para distribuir o instalador** e as atualizações. Não há código-fonte aqui; além dos Releases, ele tem só este `README.md` e o [PASSO-A-PASSO-STEAM.md](PASSO-A-PASSO-STEAM.md).

## Baixar

1. Abra a página de versões: https://github.com/fgMartins22/ProjectBF_Updates/releases
2. Na versão mais recente, em **Assets**, baixe o arquivo `BiGFifas-Setup-<versão>.exe`.
3. Os arquivos `latest.yml` e `.blockmap` são usados pelo próprio aplicativo para atualizar. Você não precisa deles.

## Aviso do Windows (esperado)

O instalador ainda não tem assinatura digital. Por isso o Windows pode mostrar a tela azul **"O Windows protegeu o computador"** e o antivírus pode comentar.

1. Clique em **Mais informações**.
2. Clique em **Executar assim mesmo**.

Só instale arquivos baixados **desta página**. O instalador não pede senha de administrador.

## Instalar

1. Abra o `BiGFifas-Setup-<versão>.exe`.
2. Escolha a pasta (ou deixe a sugerida) e conclua. O instalador é por usuário, não pede administrador.
3. Abra o **BiGFifas** pelo atalho da Área de Trabalho ou do Menu Iniciar.

## Conectar a Steam (opcional)

Para ver suas horas, o aplicativo usa uma **chave da Steam que é sua**. Ela fica só no seu computador, cifrada, e nunca vai no instalador. Passo a passo, que é um arquivo deste repositório: [PASSO-A-PASSO-STEAM.md](PASSO-A-PASSO-STEAM.md).

## Sobreposição dentro do jogo (opcional)

O aplicativo pode mostrar, por cima do **Baldur's Gate 3**, a sua build ativa, as magias e os itens, para você consultar sem sair do jogo. Vem **desligada**; você liga em **Configurações > Baldur's Gate 3**.

- Abre e fecha por um atalho global (padrão **Ctrl+Shift+F9**, configurável). Usa-se com o **mouse**; as teclas Ctrl+Shift com setas e PgUp/PgDn mudam nível, ato e armas.
- Funciona com o jogo em **janela sem bordas**. **Tela cheia exclusiva não é suportada.** Precisa de monitor com pelo menos **1366 px de largura útil**.
- Não tira o foco do jogo. **Não injeta código, não lê a memória nem os arquivos do jogo, não faz captura de tela, não altera o BG3 e não usa a internet.** Só confere se o jogo está aberto (a cada 10 segundos, e só se você ligar a opção).
- Limitações conhecidas (não testado): jogo ou Steam como administrador, overlay do Steam por cima, Vulkan, escala do Windows em 125% e FPS (não medido).
- Memória: medida em janelas ocultas e sem o jogo, usa cerca de +450 MB enquanto aberta; ao fechar, o app retém cerca de 130 MB a mais após a primeira abertura.
- Para instruções detalhadas, abra o cartão **Baldur's Gate 3** nas Configurações do aplicativo.

## Atualizar

No aplicativo: **Configurações > Atualizações > Verificar atualizações**. Se houver versão nova, aparece **Atualizar para a versão X**. O aplicativo **só baixa e instala depois do seu clique**, e pede para reiniciar. Ele nunca atualiza sozinho com o programa fechado.

Para a consulta, o aplicativo acessa o GitHub, que pode registrar seu endereço IP e o horário. Nenhum dado seu, sua chave da Steam ou seus jogos são enviados.

Você também pode instalar uma versão nova baixando o instalador aqui e executando-o por cima: seus dados são mantidos.

## Desinstalar

Configurações do Windows > Aplicativos > BiGFifas > Desinstalar (ou pelo botão em Configurações do aplicativo). Por padrão seus dados (builds, histórico, chave) são mantidos; a tela do aplicativo pergunta se você quer apagá-los.

## Problemas

- A atualização falhou: tente de novo mais tarde, ou baixe o instalador novo aqui.
- Aviso do SmartScreen: veja "Aviso do Windows" acima.
- Abra uma *Issue* neste repositório para relatar problemas (não inclua chaves, senhas nem seu SteamID).

Steam e o logotipo da Steam são marcas registradas da Valve Corporation. Este aplicativo não é afiliado nem endossado pela Valve ou pela Steam.
