# Nanatsu — Arsenal, Relíquias & Itens de RPG

Projeto web desenvolvido para a atividade prática de **HTML5 semântico e CSS3 moderno (Flexbox e Grid)**, com o tema **Nanatsu**: uma loja fictícia de equipamentos, alquimia e artefatos para campanhas de RPG de mesa. Durante a criação, a Inteligência Artificial atuou como tutora técnica e parceira criativa para acelerar ideias de textos, refinar detalhes de layout e destravar ajustes no código.

## Sobre o Trabalho

A proposta do projeto foi construir uma página temática completa e estilizada em `index.html` e `style.css` com foco na loja **Nanatsu**, onde aventureiros e mestres encontram itens catalogados por raridade, descrição, preço em peças de ouro (PO) e fluxo de reserva. Além da estrutura semântica e do layout responsivo, o trabalho explorou organização visual por abas, identidade sombria com detalhes em dourado, roxo e âmbar, tipografia personalizada (`Cinzel` e `Plus Jakarta Sans`) e um cofre secreto interativo.

## O Que Fizemos

* Estruturamos o `index.html` com marcação semântica (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`), navegação horizontal alinhada com Flexbox, seção principal (Hero), vitrine em cards, aba institucional, formulário de contato/reserva e a aba oculta do **Cofre Oculto**.
* Estilizamos o `style.css` com fundo preto contínuo, tipografia do Google Fonts, organização em CSS Grid e Flexbox, além de estados `:hover` e transições (`transition`) nos botões, abas e cards.
* Preparamos as imagens na pasta `img/` e ajustamos os caminhos (`src`) e extensões (`.png`, `.jpg` e `.webp`) para que cada card exibisse seu respectivo item sem quebras.
* Adicionamos interatividade em JavaScript para alternar abas, desbloquear o **Cofre Oculto** (via cliques no selo superior ou sequência no teclado), simular o envio de reservas e ativar um som ambiente opcional via Web Audio API.

## Realização dos Requisitos da Tarefa

* **HTML Semântico:** o documento organiza cabeçalho, navegação, conteúdo principal, blocos temáticos, cards de itens e rodapé com tags semânticas apropriadas.
* **Cabeçalho e Navegação:** a barra superior reúne a logo **Nanatsu** e os botões de navegação alinhados horizontalmente com Flexbox.
* **Seção Principal (Hero):** apresenta título chamativo, subtítulo temático da loja e botões de ação com efeitos de `:hover` e `transition`.
* **Vitrine de Cards:** exibe os itens em grade (Grid) lado a lado com imagem, categoria, título, descrição, preço em PO e botão de reserva/reivindicação.
* **Identidade Visual:** combina paleta escura com destaque dourado e tons de mana/âmbar, fontes `Cinzel` e `Plus Jakarta Sans` e efeitos visuais ao passar o mouse.
* **Rodapé:** reúne informações de contato fictícias da guilda/loja e créditos do autor do projeto.

* ## Apresentação do Site e Prints

A seguir, vamos mostrar o site da **Nanatsu** na prática e explicar como cada seção funciona e se conecta com os requisitos da atividade, acompanhado dos prints reais da interface.

### Menu Inicial (Cabeçalho, Hero e Fundo Temático)

Menu inicial e seção Hero da Nanatsu com o dragão ao fundo <img width="1887" height="831" alt="image" src="https://github.com/user-attachments/assets/9e276216-bcbc-45df-b16d-a11dea40e952" />

O menu inicial apresenta a identidade visual sombria da **Nanatsu** sobre fundo preto contínuo com o dragão soltando chamas ao fundo e a tipografia `Cinzel` combinada com `Plus Jakarta Sans`:

* **Barra superior e navegação:** reúne o título/logo **NANATSU** à esquerda, os botões de navegação horizontal alinhados com Flexbox (**Início**, **Produtos (6)**, **Sobre a Nanatsu** e **Contato**) e o controle **Som: Desligado** à direita.
* **Seção principal (Hero):** exibe o selo superior interativo (*ARSENAL ARCANO • ALQUIMIA • RELÍQUIAS*), o título principal chamativo, o subtítulo da loja e os botões de ação (**Explorar catálogo completo** e **Conhecer a Nanatsu**) com efeitos de transição ao passar o mouse.
* **Dica do segredo no início:** logo abaixo dos botões aparece a pista sobre o selo superior e a sequência no teclado para desbloquear o **Cofre Oculto**.


### Diferenciais da Loja e Rodapé

Seção de diferenciais da Nanatsu e rodapé com créditos do autor<img width="1867" height="466" alt="image" src="https://github.com/user-attachments/assets/f90e8c3f-06cd-41b8-ac24-4f34b2028875" />


Descendo na página inicial, o site apresenta os pilares de confiança da loja e encerra com o rodapé semântico (`<footer>`):

* **Por que aventureiros confiam na Nanatsu?:** grade com três cartões informativos (**Forja Sem Maldições**, **Troca em Qualquer Posto** e **Sob Medida para o Grupo**) explicando o padrão dos itens e a proposta para mesas de RPG.
* **Rodapé com contato fictício e créditos:** na parte inferior da página aparece o endereço fictício (*Travessa do Dragão Adormecido, 42*), o e-mail (*guilda@nanatsu.ficticio*) e o crédito **"Desenvolvido por João Cristianini • Projeto Nanatsu (HTML5 + CSS3 + Abas)"**, cumprindo o requisito de informações de contato fictícias e autoria do trabalho.


### Vitrine de Produtos (6 Itens)

Vitrine de produtos da Nanatsu com 6 cartões de itens<img width="1848" height="944" alt="image" src="https://github.com/user-attachments/assets/f7a80044-2a59-4553-9388-b1a80b44e3c1" />

Na aba **Produtos (6)**, o site apresenta a vitrine principal da loja organizada em grelha com cartões lado a lado sobre o fundo escuro com o dragão:

* **Estrutura de cada cartão:** reúne imagem do item (`img/`), etiqueta de categoria e raridade, título em `Cinzel`, descrição com efeito/mecânica de RPG, valor em peças de ouro (**PO**) e botão **Reservar** com transição ao passar o mouse.
* **Catálogo disponível:** exibe os 6 itens da loja (**Poção de Cura Maior**, **Lâmina Sussurro da Sombra**, **Anel do Passo Etéreo**, **Tomo das Chamas Contidas**, **Botas da Marcha Silenciosa** e **Elixir do Foco Eterno**), cobrindo alquimia, armas, acessórios, itens arcanos e vestuário.

### Sobre a Nanatsu

Aba Sobre a Nanatsu com história, indicadores, pilares e rodapé<img width="1024" height="501" alt="image" src="https://github.com/user-attachments/assets/09a6630e-70c5-417a-bc81-22abf6c68199" />


Na aba **Sobre a Nanatsu**, o site aprofunda a história da guilda e a proposta da loja num layout organizado em grelha sobre o fundo escuro com o dragão:

* **Nossa História:** relata como sete antigos companheiros de expedição transformaram o porão de uma taverna de encruzilhada num arsenal confiável para campanhas de RPG, definindo regras de segurança, rotulagem e um cofre subterrâneo.
* **Indicadores em destaque:** na coluna lateral aparecem os números da loja (**+4.800** aventuras equipadas, **7 Selos** de inspeção arcana e física e **24h** de balcão aberto antes do amanhecer).
* **Pilares da loja:** logo abaixo, dois cartões reforçam os compromissos de **Alquimia Controlada** e **Forja Rúnica Ética**, mantendo o rodapé visível na base da página.


### Contato & Encomendas

Aba Contato & Encomendas da Nanatsu com canais da guilda e formulário de reserva<img width="1024" height="498" alt="image" src="https://github.com/user-attachments/assets/d9fa847c-e28a-4bd8-90f7-048a14962da8" />


Na aba **Contato & Encomendas**, o utilizador encontra os canais da loja e o formulário de pedidos organizado em duas colunas sobre o fundo escuro com o dragão:

* **Canais da Nanatsu:** apresenta o endereço fictício (*Travessa do Dragão Adormecido, 42 — Distrito das Guildas*), o e-mail (*guilda@nanatsu.ficticio*), o comunicador arcano (*+55 (11) 99999-0000*), o horário de funcionamento e uma dica para encomendas especiais indicando nível do grupo, tipo de campanha e prazo da próxima sessão.
* **Formulário de pedido / reserva:** inclui campos para **Nome do Aventureiro ou Mestre**, **E-mail para Retorno**, seleção de **Item de Interesse** (com os itens do catálogo, relíquias secretas e encomenda personalizada), **Detalhes da Encomenda** e o botão **Registrar solicitação** para simular o registo na página.



### Cofre Oculto (Relíquias Secretas)

Aba do Cofre Oculto desbloqueada exibindo três relíquias em cartões<img width="1023" height="513" alt="image" src="https://github.com/user-attachments/assets/2143b753-cd5e-41bf-a822-f85bc6d8069f" />


A aba **??? Cofre Oculto (3)** fica escondida na navegação inicial e só aparece depois que o visitante faz a interação secreta da página (clicar 5 vezes no selo superior do início ou digitar a sequência `Cima, Cima, Baixo, Baixo` no teclado). Uma vez desbloqueada, ela revela as peças mais raras da loja sobre o fundo escuro com o dragão:

* **Cartões de relíquias:** apresenta os 3 itens secretos (**Olho de Dragão Desperto**, **Diapasão do Silêncio Oco** e **Ampulheta do Meio-Turno**) com imagem, etiqueta de raridade/categoria, descrição do efeito no jogo, valor em **PO** e botão **Reivindicar** que leva para a aba de pedidos.
* **Camada extra de exploração:** mostra que o projeto foi além do básico da aula ao esconder conteúdo interativo que recompensa quem testa os elementos e atalhos da página.
