# Arsenal Impossível — jogo de cartas

Jogo gratuito de cartas colecionáveis com **1.002 cartas** de anime, mitologia, folclore, animação, games e mitologia bíblica. Sem dinheiro real, sem venda de pacotes ou cartas e sem apostas.

## Jogar

Abra a página do GitHub Pages deste repositório ou baixe o `index.html` e abra no navegador. Não precisa de conta, login nem senha.

## Nesta versão (v6)

- **Catálogo completo**: 1.002 cartas — **19 ★ Divinas**, **51 ☠ proibidas** (4 duais Divina + proibida) e **250 cartas de evento** (Desafio Diário e Caçada de Franquia, fora de pacote) — com busca, filtros e ficha de cada carta.
- **38 builds de franquia** de 5 peças com efeito individual, incluindo a bíblica Exército Celestial e a nova **Sombras Mitológicas** (Manopla de Chronos + Marca de Caim + Olho de Rá + Escudo de Svalinn + Joia Yasakani no Magatama; peso bruto 17, com a redução de 2 da Marca fechando 15/15), ligada ao personagem **Lúcifer**.
- **Marca de Caim só ☠ proibida** (sai só na trilha Pacto) e **Escudo de Svalinn** como carta nova lendária.
- **19 personagens por raridade** no desenho clássico do jogo, desbloqueando jogando (Arena 25/50/75/100 e divinos ao completar 1 ciclo do Julgamento ou Pacto). O Lúcifer tem **seis asas** em três pares atrás do corpo e se transforma com a build Sombras Mitológicas completa ao cair para 50% do HP.
- **Adversários com identidade própria**: cor, marca e características de cada inimigo da Arena (250), da Guerra Mitologia (100), dos chefes do Julgamento ou Pacto, do Desafio Diário e da Caçada de Franquia.
- **Pacotes**: kit inicial com 5 Pacotes Comuns grátis, carta comum grátis todo dia, Pacote Raro grátis aos sábados e Pacote Épico grátis nos dias 1 e 16 (guardados sem expirar enquanto travados), além dos pacotes com pontos do jogo (Comum 200, Raro 400, Épico 800, Lendário 1.600 e Mítico 3.200, liberados pelo nível).
- **Arena** com 250 inimigos em 125 níveis e **eventos** (Desafio Diário, Caçada de Franquia, Guerra Mitologia e Julgamento ou Pacto), ranking, som, combate automático opcional, ⚡ Equipar rápido nas builds e giro lateral 360° do personagem no Perfil e na batalha.

## Progresso (versão pública estática)

Não há servidor: o progresso de cada jogador fica salvo **no navegador do próprio aparelho** (`localStorage`) e volta ao reabrir o jogo no mesmo navegador. Quem já jogava a versão pública anterior no mesmo navegador mantém o progresso ao atualizar; não sincroniza entre aparelhos/navegadores, e limpar os dados do navegador apaga o progresso.

Jogador novo começa do zero: sem cartas, com o kit inicial de 5 Pacotes Comuns e a carta diária disponíveis e personagem Ajudante de Rua — tudo desbloqueia jogando. Esta versão pública não tem nenhuma opção de teste: sem painel, sem botão e sem ação que libere cartas, eventos ou personagens. Se um progresso antigo salvo no navegador tiver qualquer flag de teste ligada, ela é forçada desligada na leitura e o progresso é normalizado (nome/conjunto restaurados, coleção liberada por teste removida e personagem travado de volta ao Ajudante de Rua).

## Como baixar

Na página do repositório, use **Code → Download ZIP**, extraia e abra o `index.html` no navegador.

## Observações

- Projeto de fã, sem afiliação com os donos das obras citadas nas cartas.
- As fontes (Bungee, Chakra Petch e IBM Plex Mono) são carregadas do Google Fonts quando há internet; sem internet o jogo usa fontes do sistema.
