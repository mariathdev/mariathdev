<h1 align="center">
  <img src="docs/images/banner.svg" width="100%" alt="Matheus Mariath">
</h1>

<p align="center">
  <strong>Founder <a href="https://github.com/waguridev">@waguridev</a></strong>
</p>

<p align="center">
  <a href="https://waguri.dev/">waguri.dev</a> ·
  <a href="#projetos">Projetos</a> ·
  <a href="#demonstrações">Demonstrações</a> ·
  <a href="#ferramentas">Ferramentas</a> ·
  <a href="#contato">Contato</a>
</p>

Sou o Matheus, desenvolvedor full stack e fundador da [Waguri](https://waguri.dev/).

Hoje, meu foco é criar agentes de IA que trabalham juntos no desenvolvimento de software. Gosto especialmente da parte em que um agente precisa mostrar ao outro, com um teste que dá para repetir, onde o código falhou.

Também trabalho como freelancer. Crio **sites corporativos** e **sistemas sob medida**. Posso cuidar do projeto inteiro, do desenho das primeiras telas à publicação, ou entrar na sua equipe para desenvolver um produto que já está em andamento.

## Projetos

| [Waguri Agents](https://github.com/mariathdev/WaguriAgents) | [Waguri Tools](https://github.com/mariathdev/WaguriTools) |
| :--- | :--- |
| [![QA identifica uma cobrança incorreta de frete](docs/images/agents.png)](https://mariathdev.github.io/WaguriAgents/) | [![Comparação da imagem original com o SVG gerado](docs/images/tools.png)](https://github.com/mariathdev/WaguriTools#how-it-works) |
| Frete grátis a partir de R$ 200. E se a compra der exatamente R$ 200? [Veja o QA devolver a falha ao DEV](https://mariathdev.github.io/WaguriAgents/) e o teste passar na segunda rodada. | O navegador converte PNG e JPEG em SVG sem enviar sua imagem para um servidor. [Um Web Worker](https://github.com/mariathdev/WaguriTools/blob/main/apps/modules/svg-converter/web/src/modules/svg/workers/trace.worker.ts) executa o [código em Rust](https://github.com/mariathdev/WaguriTools/blob/main/apps/modules/svg-converter/vtracer-src/waguri-vtracer/src/lib.rs) via WebAssembly. |

### Por dentro do código

| Projeto | O que vale explorar |
| :--- | :--- |
| [Waguri LMS](https://github.com/mariathdev/WaguriLMS) | Como separar empresas, turmas e permissões na mesma plataforma de ensino. |
| [Waguri Tools](https://github.com/mariathdev/WaguriTools#how-it-works) | Como manter a interface responsiva durante a vetorização de uma imagem. |
| [Waguri Access](https://github.com/mariathdev/WaguriAccess) | Como permitir que cada pessoa troque a própria senha no Active Directory. |
| [Waguri Portal](https://github.com/mariathdev/WaguriPortal) | Como reunir avisos, sistemas e pedidos de suporte em um portal de TI. |
| [HCLEAN](https://github.com/mariathdev/HClean-Portfolio#da-cotação-ao-pdf) | Como transformar os itens de uma cotação em uma proposta comercial em PDF. |
| [Waguri Inventory](https://github.com/mariathdev/WaguriInventory) | Como consultar o estoque do Bling durante um atendimento, com OAuth e testes de API. |

## Demonstrações

| [Waguri CRM](https://mariathdev.github.io/WaguriCRM/) | [Waguri Studio](https://mariathdev.github.io/WaguriStudio/) |
| :--- | :--- |
| [![Funil de vendas com oportunidades por etapa](docs/images/crm.png)](https://mariathdev.github.io/WaguriCRM/) | [![Fila de conteúdo com formatos e datas de publicação](docs/images/studio.png)](https://mariathdev.github.io/WaguriStudio/) |
| Mova uma proposta e veja o valor de cada etapa mudar. [Código da demo](https://github.com/mariathdev/WaguriCRM) | Revise um post e escolha o dia de publicação no calendário. [Código da demo](https://github.com/mariathdev/WaguriStudio) |

As duas demos abrem sem cadastro, com dados fictícios. Recarregue a página para começar de novo.

### HCLEAN · Do catálogo à proposta comercial

Para a HCLEAN, desenvolvi o site e a geração de propostas em PDF. Um detalhe importante foi tratar os produtos sem preço definido. Quando um pedido inclui um item sob medida, a equipe precisa revisá-lo antes de fechar o valor.

| [Explorar o catálogo](https://mariathdev.github.io/HClean-Portfolio/) | [Simular uma proposta](https://mariathdev.github.io/HClean-Portfolio/proposta.html) |
| :--- | :--- |
| [![Página inicial da HCLEAN](docs/images/hclean.webp)](https://mariathdev.github.io/HClean-Portfolio/) | [![Proposta com itens e valores de demonstração](docs/images/proposta.png)](https://mariathdev.github.io/HClean-Portfolio/proposta.html) |

[Ver o código do simulador](https://github.com/mariathdev/HClean-Portfolio) · O exemplo usa produtos e preços fictícios.

### Outros sites que desenvolvi

[![Página inicial do catálogo da Lanchas Coral](docs/images/coral.webp)](https://mariathdev.github.io/LanchasCoral-Portfolio/)

Na [Lanchas Coral](https://mariathdev.github.io/LanchasCoral-Portfolio/), o desafio era facilitar a escolha entre lanchas de tamanho parecido. Coloquei as fichas lado a lado, inclusive no celular. [Ver o projeto no GitHub](https://github.com/mariathdev/LanchasCoral-Portfolio)

- [O Mariath Quiro](https://mariathdev.github.io/OMariathQuiro-Portfolio/) · Da escolha do tratamento ao agendamento da consulta.
- [Follow Leadz](https://mariathdev.github.io/FollowLeadz-Portfolio/) · Da apresentação dos serviços ao agendamento de uma consultoria.
- [Bistrô Ancestral](https://github.com/mariathdev/BistroAncestral) · Do cardápio à reserva de uma mesa.
- [FAZ Environmental](https://mariathdev.github.io/FazEnvironmental-Portfolio/) · Da escolha do treinamento ao pedido de proposta.

### Produtos da Waguri

| [Waguri LMS](https://github.com/mariathdev/WaguriLMS) | [Waguri Portal](https://github.com/mariathdev/WaguriPortal) |
| :--- | :--- |
| [![Painel do aluno com o ponto de retomada da aula e o progresso dos cursos](docs/images/lms.webp)](https://github.com/mariathdev/WaguriLMS#interface-tour) | [![Portal de TI com o estado dos sistemas e os avisos da equipe](docs/images/portal.webp)](https://github.com/mariathdev/WaguriPortal#interface-tour) |
| O aluno retoma a aula de onde parou. O instrutor acompanha o progresso da turma. | A equipe vê quais sistemas estão em manutenção e onde pedir ajuda. |

## Ferramentas

- **Agentes de IA** · Orquestração de DEV e QA, saídas estruturadas e testes de regressão.
- **Interfaces** · TypeScript, React, Next.js e CSS.
- **APIs e dados** · C#, .NET, Node.js, Bun, Python, FastAPI e PostgreSQL.
- **Integrações** · Active Directory, OAuth 2.0, webhooks e APIs REST.
- **Testes e operação** · AWS, Azure, Docker, Linux, GitHub Actions e Playwright.

<details>
<summary>Mais projetos da Waguri</summary>

- [Signature](https://github.com/mariathdev/WaguriSignature) cria assinaturas de e-mail para a equipe.
- [Proposals](https://github.com/mariathdev/WaguriProposals) gera uma proposta em Word e uma prévia em HTML a partir dos mesmos dados.
- [WeHandle](https://github.com/mariathdev/WaguriWeHandle) mostra como reconstruir um histórico de acesso a partir de eventos simulados.
- [Bot](https://github.com/mariathdev/WaguriBot) organiza a ordem dos turnos, rola os dados e cuida da música nas sessões de RPG pelo Discord.

</details>

## Contato

### Matheus Mariath

Tem um projeto em mente ou uma vaga na sua equipe? Me conte o que você quer construir e como posso ajudar.

[Instagram](https://www.instagram.com/mariathdev/) · [LinkedIn](https://www.linkedin.com/in/mariathdev/) · [contato@mariath.dev](mailto:contato@mariath.dev)

### Waguri

Quer levar a Waguri para a sua empresa? Conte pra gente qual tarefa mais toma tempo da sua equipe.

[Instagram](https://instagram.com/waguri.dev) · [LinkedIn](https://www.linkedin.com/company/waguri-dev/) · [contato@waguri.dev](mailto:contato@waguri.dev)
