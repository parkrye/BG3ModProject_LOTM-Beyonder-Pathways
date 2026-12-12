# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · **Português (Brasil)** · [Deutsch](README.de.md) · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **Mod não oficial feito por fã.** Sem relação com os detentores dos direitos de 诡秘之主 (*Lord of the Mysteries*, autor 爱潜水的乌贼, China Literature). Distribuído de graça e sem fins comerciais (é uma descrição de como é compartilhado, não uma condição de licença).

Adiciona a Baldur's Gate 3 os 22 Caminhos Beyonder de *Lord of the Mysteries*. Qualquer classe pode preparar e beber uma poção para virar Beyonder e subir da Sequência 9 à 3.

- Poções: fórmula + ingrediente principal (ou Característica Beyonder) + ingrediente auxiliar → prepare na tela de alquimia → beba
- Avanço: digira a poção atual (descansos longos, uso de habilidades do caminho) e depois beba a poção da próxima sequência
- Espiritualidade (recurso das habilidades), sanidade e loucura, mudanças no corpo de cada caminho, livros pelo mundo (as regras são explicadas dentro do mundo)
- Beyonders entre os inimigos originais: 15 chefes são Beyonders fixos. Em grupos de facção, o líder (maior nível) é sempre Beyonder e 10% dos outros membros também (fixo por inimigo). Líderes de nível 17+ chegam até a Sequência 4
- Seis lojas de ingredientes: o comerciante da entrada do Santuário Esmeralda e o alquimista da Colônia Miconídea (Sequências 9–8), a quartel-mestre harpista da Estalagem Última Luz e Araj nas Torres do Luar (7–6), o Machado Dançarino de Danthelon e a Sortidos Encantados (5–3) vendem ingredientes principais e auxiliares (fórmulas não são vendidas)
- Beyonders derrotados deixam a Característica Beyonder; use Falar com Mortos no cadáver para aprender a fórmula daquela sequência
- Crescimento das habilidades: todas as habilidades de caminho melhoram um pouco a cada nível (dano +1 a cada 2 níveis) e muito a cada nova sequência (dano extra, +1 turno de duração, +1 na CD). Um "↑" na descrição indica que o valor sobe a partir do inicial
- Oficina Mística: Artesãos do caminho do Sábio (Sequência 6) recebem uma Caixa da Oficina Mística (a quartel-mestre harpista do Ato 2 também vende). Coloque ingredientes e um item base dentro e use Ativar oficina para criar uma receita correspondente (amuleto, material ritual, equipamento do caminho ou artefato selado); os materiais que sobram ficam na caixa
- **Wiki**: [Português (Brasil)](wiki/pt-BR/Home.md) e mais 9 idiomas — caminhos, sequências, ingredientes e lojas, habilidades, inimigos Beyonder, locais de artefatos selados e documentos (**spoilers**)

## Alerta de spoiler
Nomes de caminhos e sequências, ingredientes, artefatos selados e textos dos livros vêm direto do romance. Se você ainda está lendo, os nomes das sequências altas (5–3) e as páginas de `wiki/` têm conteúdo do fim da história. Alguns chefes originais carregam Características Beyonder, então partes da história de Baldur's Gate 3 também são reveladas.

## Requisitos
- **Para um jogador.** O multijogador não foi testado.

| Tipo | Nome | Motivo |
|---|---|---|
| Obrigatório | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20+ | Regras centrais: efeitos das poções (conceder habilidades), loucura, pagar habilidades com PV ou sanidade |
| Obrigatório | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366) (no Patch 8, uma versão compatível ou fork) | Ícones do mod, como os de antecedente na criação de personagem. Sem ele ficam em branco |
| Compatível (opcional) | UnlockLevelCurve - Level 13-20 | Alcançar os níveis recomendados (14/17/20) das sequências altas (5/4/3) |

- O UnlockLevelCurve não é dependência. Sem ele dá para beber qualquer sequência, mas beber abaixo do nível recomendado aumenta o risco de perder o controle. Ordem de carregamento juntos: UnlockLevelCurve → este mod.

### Sem o Script Extender
O jogo abre, mas quase todo o mod não funciona.
- Beber a poção não concede habilidades (você não vira Beyonder)
- Os menus de escolha dentro do antecedente (Profissão de Fé, Despertar, Entrar numa Reunião etc.) não aparecem
- Não é possível pagar com PV ou sanidade quando falta Espiritualidade — o custo só é mostrado e descontado, e sem o suficiente você não conjura
- Invocações não reservam Espiritualidade
- A Caixa da Oficina Mística não funciona (sem fabricação)
- A loucura de longo prazo só adiciona um estágio em ordem fixa; não piora e não há loucura permanente
- Os livros não aparecem no mundo (só com comerciantes)
- Os inimigos originais não viram Beyonder e Falar com Mortos não revela fórmulas

## Instalação
- **Gerenciador de mods (recomendado)**: baixe pelo gerenciador de mods do jogo (mod.io) ou pelo BG3 Mod Manager e ative.
- **Manual**: coloque `LotM_BeyonderPathways.pak` em `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` e ative num gerenciador de mods.
- Recomenda-se começar um jogo novo.

## Desinstalação · compatibilidade de saves
- Remover o mod no meio da campanha pode corromper saves que ainda tenham habilidades, condições ou itens dele, ou travar o carregamento. Remova só para jogos novos.
- Se o nome da pasta do mod (`MOD_FOLDER`) mudar, o UUID do mod muda e **saves antigos deixam de funcionar.** Nesta versão o nome mudou de `SeerPathway` para `LotM_BeyonderPathways`, então saves de versões de teste antigas não podem ser usados.
- Feche o jogo pela opção Sair do Jogo no menu. Forçar o fechamento pode travar o menu principal ou desativar mods na próxima inicialização.

## Idiomas
- Texto do jogo: coreano (original), inglês, chinês simplificado, chinês tradicional, russo, espanhol, espanhol latino-americano, português do Brasil, alemão, francês. As traduções foram feitas com IA e conferidas com a terminologia oficial de BG3, mas não foram revisadas por falantes nativos.
- Os outros idiomas de BG3 (italiano, polonês, japonês, turco, ucraniano) mostram inglês. Uma linha sem tradução aparece nesta ordem: o idioma → idioma próximo (espanhol latino-americano → espanhol, tradicional → simplificado) → inglês → coreano.
- As notificações do Script Extender usam os mesmos arquivos de texto e acompanham novas traduções.

## Substituição de interface · conflitos com outros mods
Para adicionar a categoria "Poções Beyonder" à tela de alquimia, o mod substitui por inteiro 2 arquivos de interface originais:
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

Com mods de interface que mudam os mesmos arquivos (reformulações da ficha de personagem ou da alquimia), só vale o arquivo do mod que vier depois na ordem de carregamento. Se este mod vier depois, as mudanças do outro nessas telas somem; se vier antes, a categoria "Poções Beyonder" não aparece (as poções continuam podendo ser preparadas pela lista "Poções"). Os arquivos de interface são gerados a partir da versão do jogo extraída na compilação, então uma atualização que mude essas telas pode exigir extrair e compilar de novo.

## Problemas conhecidos
- Várias notificações ao mesmo tempo aparecem uma por vez, a cada 4,5 segundos (evita travar a janela de notificações do jogo).
- Sem o Script Extender não dá para obter materiais de artefatos selados (Características de Sequência 5). Mais fontes de curiosidades e artefatos selados estão planejadas.
- Não há introdução dentro do jogo (itens iniciais ou tutorial). Este README e os livros do mundo servem de guia.
- Se o jogo travar e fechar, anexe ao relato de bug o arquivo `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt` (o registro do mod logo antes do travamento, criado na próxima inicialização). Ele só existe com o Script Extender.

## Feedback · relatar bugs
- Bugs, sugestões, correções de tradução: [GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) — escolha um formulário e ele pede o que for preciso
- Perguntas e opiniões livres: [GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- Se o jogo travou e fechou, anexe `LotM_trace_prev.txt` (veja Problemas conhecidos).
- Comentários na página do Nexus também são bem-vindos.

Pode escrever em qualquer idioma. Tudo é lido ao preparar a próxima versão, e a decisão e o resultado ficam registrados no issue.
