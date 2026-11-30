# Conectar a Steam ao Game Hub

Conferido em 2026-11-24. Itens marcados com (*) não foram confirmados em página oficial: a Steam pode ter mudado essa tela; se o texto não bater, siga o que aparecer na sua tela.

## O que você vai precisar
- Uma conta Steam **sem restrições**. A Steam limita contas que ainda não gastaram ao menos **US$ 5,00** na loja, e essa limitação inclui o acesso à Web API. Contam: adicionar saldo à Carteira, comprar jogos, adicionar cartão de carteira ou comprar um presente. **Não** contam: ganhar presente, ativar jogo de loja física, jogar grátis. Fonte: https://help.steampowered.com/en/faqs/view/71D3-35C2-AD96-AA3A
- Uma chave de API **sua**. Cada pessoa usa a própria. O app não traz chave nenhuma.
- Seu SteamID64 (um número de 17 dígitos) ou o endereço do seu perfil.

## Passo 1: gerar a chave
1. Entre na sua conta no navegador e abra https://steamcommunity.com/dev/apikey
2. Em "Nome de domínio" (Domain Name), escreva `localhost`. O app roda só no seu computador; esse campo é pedido pela Steam.(*)
3. Marque que aceita os Termos de Uso da Steam Web API (https://steamcommunity.com/dev/apiterms) e confirme.
4. Copie a chave e cole no campo "Chave de API" do Game Hub.

## Cuide da chave
- É **como uma senha**. Não mostre nem envie para ninguém, nem poste em fóruns.
- O Game Hub guarda a chave só neste computador, cifrada, e nunca a coloca em backup nem em arquivo de log.
- Se achar que ela vazou, **revogue** na mesma página (https://steamcommunity.com/dev/apikey)(*) e gere outra. Depois cole a nova no Game Hub.

## Passo 2: achar seu SteamID
O Game Hub aceita qualquer uma destas formas no campo "SteamID":
- o número de **17 dígitos** (SteamID64);
- o endereço do perfil com número, que tem `/profiles/` seguido dos 17 dígitos;
- o endereço do perfil com nome personalizado: `https://steamcommunity.com/id/seunome`, ou só `seunome`. O app descobre o número usando sua chave.

Para ver o endereço do seu perfil: entre em https://steamcommunity.com, clique no seu nome para abrir o perfil e copie o endereço da barra do navegador. Se aparecer `/profiles/` seguido de números, esse número é o seu SteamID64.

## Passo 3: deixar o perfil visível para o app
A Steam só entrega seus jogos e horas se as configurações de privacidade permitirem.
1. Na Steam, abra seu perfil e clique em **Editar perfil**.
2. Abra a aba **Configurações de privacidade** (Privacy Settings). As mudanças são salvas automaticamente. Fonte: https://help.steampowered.com/en/faqs/view/588C-C67D-0251-C276
3. Deixe **"Detalhes do jogo"** como **Público**. (Se o seu perfil estiver Privado, a opção de detalhes do jogo pode não poder ficar pública: deixe o perfil Público também.)(*)
4. Se existir uma opção para manter o **tempo total de jogo privado**, deixe **desmarcada**.(*)

Dica: o ajuste vale só para o que a Steam mostra. Você pode voltar a ocultar depois de testar, mas aí o Game Hub deixa de receber as horas.

## Passo 4: testar
No Game Hub: Configurações > Steam > **Testar conexão**. Se aparecer "Conexão funcionando", clique em **Salvar**. A atualização automática liga sozinha depois de salvar (você pode desligar).

## Se der erro
| Mensagem | O que fazer |
|---|---|
| "A Steam recusou a chave..." | Confira se copiou a chave inteira, sem espaços. Veja se a conta já gastou US$ 5. Gere a chave de novo. |
| "A Steam não devolveu seus jogos..." | Revise o passo 3. |
| "Não encontramos esse perfil..." | Use o número de 17 dígitos. |
| "Sem conexão com a Steam..." | Verifique a internet; o app mostra o último resultado. |

## Como as horas por semana funcionam
A Steam informa o **tempo total** de cada jogo e as **últimas 2 semanas**; ela não informa horas por semana. O Game Hub guarda um "retrato" do tempo total a cada atualização e calcula a semana pela **diferença**. Por isso:
- O histórico semanal **começa na primeira atualização**. Semanas antes disso não existem.
- Se o app ficou fechado enquanto você jogava, as horas aparecem na próxima vez que ele atualizar, e a divisão entre semanas pode ser **aproximada**.
- O Dashboard mostra só seus **20 jogos mais jogados** da Steam, só com texto (sem capas nem ícones).

Steam e o logotipo da Steam são marcas registradas da Valve Corporation. O Game Hub não é afiliado nem endossado pela Valve ou pela Steam.
