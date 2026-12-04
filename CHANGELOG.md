# Changelog — Dungeoneer

Histórico de novidades, melhorias e correções do **Dungeoneer**, escrito para jogadores e mestres acompanharem a evolução da plataforma.

---

## Índice por Data

- [2026-12-04](#2026-12-04) — Tabernas (comunidades homebrew), seleção na ficha, alcance e ações vinculadas em armas, categoria Diversos e ganhos de desempenho e segurança
- [2026-12-03](#2026-12-03) — Grimório interativo, PV Temporários, peso e sobrecarga no inventário, slots de mãos e correções de login

---

## 2026-12-04

### Novidades
- **Tabernas (Comunidades Homebrew):** Agora você pode criar e explorar **Tabernas** públicas ou privadas, entrar usando apenas um código de convite, gerenciar solicitações de **Bebuns**, promover **Garçons** (exclusivo do **Taberneiro**), moderar submissões pendentes com pré-visualização completa de detalhes e exibir alcunhas e avatares dos membros.
- **Enciclopédia oficial separada do Homebrew e Seletor de Tabernas na ficha:** A enciclopédia oficial exibe exclusivamente conteúdo SRD 2014 e 2024, enquanto a criação e seleção de personagens, evolução de nível, catálogo de itens e grimório permitem escolher quais Tabernas deseja habilitar.
- **Armas com alcance, peso em kg e ações vinculadas:** Ao criar armas homebrew, agora é possível informar o peso numérico em **kg**, o alcance em **metros** (com conversão automática para pés) e adicionar ações específicas vinculadas à ficha (com cargas consumíveis ao rolar ou pelo botão **Gastar**, recarga automática em descansos curtos/longos, rolagens de ataque múltiplas, alcance próprio, dano e aplicação de condições).
- **Nova categoria "Diversos" no inventário:** Itens gerais agora contam com a categoria dedicada **Diversos**, facilitando a organização e a busca no catálogo e na mochila do personagem.
- **Slot padrão em itens Homebrew e rótulos de mãos:** Na criação de itens personalizados (homebrew), agora é possível escolher o slot padrão de equipamento. A interface também exibe de forma mais clara os rótulos de **Mão Principal** e **Mão Secundária**.
- **Prévia ao compartilhar links:** Links do `dungeoneer.app` compartilhados em redes sociais e mensageiros agora exibem banner e informações de pré-visualização.
- **Base das Tavernas (em preparação):** A estrutura de servidor para as futuras **Tavernas** — comunidades para criar, organizar e moderar conteúdos homebrew separados do material oficial — foi preparada para os próximos lançamentos.

### Melhorias
- **Carregamento mais rápido da ficha e do catálogo:** A abertura da ficha de personagem, a navegação entre abas, a criação/edição de personagens e a consulta ao catálogo de itens e classes ficaram mais ágeis, evitando recarregamentos desnecessários e chamadas repetidas ao alternar entre modais e seções.
- **Atualização instantânea na ficha e navegação fluida:** Ajustes de PV, PV Temporários e espaços de magia respondem imediatamente na tela, e login, cadastro e logout passam a navegar sem recarregar a página inteira.
- **Respostas mais ágeis em produção (VPS):** Otimizado o roteamento interno entre serviços, cache de regras oficiais (SRD), carregamento de fichas, descansos, evolução de nível, inventário e listagem de Tabernas, reduzindo drasticamente atrasos em ações na plataforma.

### Correções
- **Reagrupamento automático ao desequipar:** Ao desequipar um item que veio de uma pilha (como flechas, poções ou adagas), ele agora volta a se juntar automaticamente à pilha de itens idênticos no inventário.
- **Proteção reforçada na conta e na ficha:** Reforçada a verificação de permissão ao gerenciar rerrolagens de atributos e a proteção de acesso entre os serviços em produção.

---

## 2026-12-03

### Novidades
- **Rolagem rápida ao conjurar magias:** O grimório agora abre um modal de rolagem logo após a conjuração, permitindo rolar ataque, dano ou cura diretamente da ficha.
- **Escolha de tipo de dano na conjuração:** Magias com múltiplos tipos de dano elementais (como *Orbe Cromática*) agora permitem selecionar o tipo de dano no momento em que são lançadas.
- **Efeitos em si mesmo aplicados automaticamente:** Magias que aplicam condições ou benefícios no próprio conjurador agora ativam esses efeitos automaticamente na ficha ao serem lançadas.
- **Pontos de Vida Temporários (PV Temporários) e escalonamento:** Magias agora suportam corretamente PV Temporários, controles de escalonamento para espaços de magia superiores e exibição detalhada de suas mecânicas na enciclopédia.
- **Peso do inventário e sobrecarga:** A ficha agora calcula automaticamente o peso total carregado e o estado de sobrecarga de acordo com o sistema de regras do personagem (2014 ou 2024), com indicadores visuais no inventário.
- **Equipar em Mão Principal, Mão Secundária ou Duas Mãos:** Ao equipar armas e escudos, você pode escolher em qual mão equipar; armas de duas mãos passam a exibir claramente que ocupam ambos os slots.
- **Equipar e descartar itens em pilha:** Equipar um item empilhado separa apenas **1 unidade** para o equipamento, mantendo o restante na mochila. Também foi adicionado um modal para descartar quantidades específicas de uma pilha.

### Correções
- **Login e sessão mais estáveis:** Corrigido o problema de redirecionamento em loop após fazer login, falhas ao encerrar a sessão (logout) e atualização de permissões da conta sem precisar entrar novamente.
