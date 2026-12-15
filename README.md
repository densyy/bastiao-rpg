<img src="./favicon.svg" alt="Bastião RPG" width="64" />

# Bastião RPG

**Acesse em:** [https://rpg.densyy.com](https://rpg.densyy.com)

<img src="./assets/inicio.png" alt="Tela inicial do Bastião RPG com sessão ativa rodando e os dados do herói no topo" width="100%" />

## O que é este projeto

Este é um app de produtividade. Ele organiza seus projetos. Você liga um
cronômetro e trabalha. Cada sessão concluída vira progresso em um jogo de RPG.
Você ganha níveis, itens e ouro. O app não pede conta. O app não tem servidor.
Seus dados ficam no seu navegador.

## Projetos

Você cria projetos e escolhe no que vai trabalhar. Cada projeto tem um valor
por hora. O app soma suas sessões concluídas e mostra o tempo investido em
cada um.

<img src="./assets/projetos.png" alt="Tela de projetos com a lista de projetos e o detalhe do projeto selecionado" width="100%" />

## Sessão e método aleatório

A procrastinação aparece. Você não sabe por onde começar. O modo aleatório
resolve isso. Um clique e o app sorteia o projeto. Ele também sorteia a
duração. Você só começa. Depois é só seguir o cronômetro até o fim da sessão.

<img src="./assets/sessao.png" alt="Sessão de foco com o cronômetro rodando, o tempo decorrido e o total planejado" width="100%" />

## O jogo

O jogo tem 50 níveis. Você começa com um herói. Ele ganha experiência e ouro
a cada sessão concluída. São quatro classes: Guerreiro, Mago, Arqueiro e
Gatuno. Você distribui pontos de atributo entre vida, ataque, defesa,
velocidade e chance de crítico quando sobe de nível. O Pergaminho do
Esquecimento devolve esses pontos para você redistribuir.

### Herói

A ficha do herói com o sprite equipado, os atributos e o equipamento atual.

<img src="./assets/rpg-heroi.png" alt="Quartel na aba Herói com o sprite do herói equipado, seus atributos e equipamentos" width="100%" />

### Loja

A loja tem 11 níveis de itens e 66 produtos. Cada nível tem 4 armas, uma para
cada classe, mais 1 armadura e 1 acessório. Cada item tem um bônus de
atributo. A venda devolve 40% do preço.

<img src="./assets/rpg-loja.png" alt="Quartel na aba Loja do Armazém do Aldevan com itens à venda por ouro" width="100%" />

### Mochila

O que você compra vai para a mochila. Lá ficam os itens guardados e os
consumíveis, como as poções que curam vida durante o combate.

<img src="./assets/rpg-mochila.png" alt="Quartel na aba Mochila com os itens guardados e os consumíveis do herói" width="100%" />

### Chefes

São 10 chefes em sequência. Cada vitória libera o próximo nível da loja. A
escada começa no Vigia Corrompido e termina no Rei Sem Nome.

<img src="./assets/rpg-chefes.png" alt="Quartel na aba Chefes com o desafio do chefe e a escada de chefes com a progressão" width="100%" />

### Arena

O combate é por turnos. A velocidade define quem ataca primeiro. O crítico
multiplica o dano por 1,6. Você pode atacar, usar item ou fugir.

<img src="./assets/rpg-arena.png" alt="Arena do Quartel com o combate por turnos em andamento entre o herói e o chefe" width="100%" />

## Sprites

No site, a galeria de sprites fica na rota `/sprites`. Ela reúne todos os
sprites do jogo na mesma caixa de exibição, em 9 grupos.

### Classes

<img src="./assets/sprites-classes.png" alt="Seção Classes da galeria de sprites com os sprites das quatro classes do jogo" width="100%" />

### Chefões

<img src="./assets/sprites-chefoes.png" alt="Seção Chefões da galeria de sprites com os sprites dos dez chefes do jogo" width="100%" />

### Armas do guerreiro

<img src="./assets/sprites-armas-guerreiro.png" alt="Seção Armas do guerreiro da galeria de sprites com espadas, machados e martelos" width="100%" />

### Armas do mago

<img src="./assets/sprites-armas-mago.png" alt="Seção Armas do mago da galeria de sprites com os cajados do mago" width="100%" />

### Armas do gatuno

<img src="./assets/sprites-armas-gatuno.png" alt="Seção Armas do gatuno da galeria de sprites com adagas e picaretas" width="100%" />

### Armas do arqueiro

<img src="./assets/sprites-armas-arqueiro.png" alt="Seção Armas do arqueiro da galeria de sprites com os arcos do arqueiro" width="100%" />

### Mantos

<img src="./assets/sprites-mantos.png" alt="Seção Mantos da galeria de sprites com os mantos do jogo" width="100%" />

### Acessórios

<img src="./assets/sprites-acessorios.png" alt="Seção Acessórios da galeria de sprites com os acessórios do jogo" width="100%" />

### Consumíveis

<img src="./assets/sprites-consumiveis.png" alt="Seção Consumíveis da galeria de sprites com poções, elixir e pergaminho" width="100%" />

## Relatórios

Cada projeto tem um valor por hora. O app soma as sessões concluídas. Ele
mostra o total de horas. Ele calcula o dinheiro. Assim você vê o tempo
investido e o retorno, por projeto e por dia.

<img src="./assets/relatorios.png" alt="Relatórios com o total de sessões, horas e ganhos por projeto e por dia" width="100%" />

## Histórico e Configurações

Aqui você revê o que já fez e cuida dos dados do app.

### Histórico

Todas as sessões registradas ficam aqui, da mais recente para a mais antiga.

<img src="./assets/historico.png" alt="Histórico com as sessões de foco concluídas, do projeto, data e duração de cada uma" width="100%" />

### Configurações

Existem duas formas de backup. A primeira é exportar um arquivo JSON na aba
de configurações. O app valida o arquivo antes de importar. A segunda é
sincronizar com o seu Bunny Storage. O app envia o backup a cada hora e a
cada level up. Você também pode enviar na hora.

<img src="./assets/configuracoes.png" alt="Tela de configurações com exportação do backup completo e save do herói" width="100%" />

## Para onde vão os dados

Os dados ficam no IndexedDB do navegador. Não existe servidor. Não existe
conta. Não existe telemetria. Se você limpar os dados do site, tudo se perde.

Acesse em [https://rpg.densyy.com](https://rpg.densyy.com) e comece a sua
próxima sessão.
