# Estudos de Skills de IA
Skills são pastas com um arquivo SKILL.md que ensinam uma IA de programação, como o Claude Code, a trabalhar melhor em tarefas específicas. Esta lista reúne fontes gratuitas e confiáveis para estudar e instalar depois, com calma e uma de cada vez.

## Comece por aqui (oficial)
- Anthropic Skills — https://github.com/anthropics/skills — repositório oficial da Anthropic com skills de documentos (Word, PDF, PowerPoint e Excel), criação de skills, design de interface e testes de aplicativos web. Instalação no Claude Code: /plugin marketplace add anthropics/skills e depois /plugin install document-skills@anthropic-agent-skills ou /plugin install example-skills@anthropic-agent-skills.
- Especificação Agent Skills — https://agentskills.io/specification — regras oficiais do formato SKILL.md.

## Listas curadas para garimpar
- Awesome Claude Skills — https://github.com/karanb192/awesome-claude-skills — coleção verificada com mais de 50 skills: testes, depuração, Git, documentos, dados e automação.
- Awesome Agent Skills — https://github.com/Sagargupta16/awesome-skills — lista curada e conferida de skills para Claude Code, Codex, Cursor, Gemini CLI e Copilot.
- Awesome Agent Skills (JackyST0) — https://github.com/JackyST0/awesome-agent-skills — diretório por caso de uso: desenvolvimento, testes, dados, escrita e produtividade.

## Coleções para estudar engenharia
- Addy Osmani Agent Skills — https://github.com/addyosmani/agent-skills — skills de engenharia de produção: requisitos, revisão de código e entrega.
- Matt Pocock Skills — https://github.com/mattpocock/skills — processo real de engenharia em vez de chute.
- Microsoft Skills — https://github.com/microsoft/skills — skills oficiais da Microsoft para Azure, útil para os estudos de nuvem.

## Vídeo com IA
- HyperFrames (HeyGen) — https://github.com/heygen-com/hyperframes — editor de vídeo com IA gratuito e de código aberto (Apache 2.0): você pede o vídeo em texto, pelo Claude Code, pelo aplicativo gratuito Studio ou pelo terminal, e ele gera/edita o MP4. Tem plano gratuito no Studio; recursos avançados são pagos. Instalação das skills: npx skills add heygen-com/hyperframes.

## Novidades salvas em 17/12/2026

- Superpowers — https://github.com/obra/superpowers — metodologia gratuita e de código aberto (MIT) de skills para agentes de IA, em alta no GitHub Trending de hoje: antes de construir, a IA pergunta o objetivo, monta o plano, testa e revisa. Útil para estudar como organizar projetos com IA em etapas, sem sair executando. Só salvar para estudar por enquanto, sem instalar.

- Gemini Skills (Google) — https://github.com/google-gemini/gemini-skills — coleção oficial do Google, gratuita e de código aberto (Apache 2.0), de skills para a API do Gemini: texto, imagem, vídeo, áudio e busca em documentos. Complementa as skills da Anthropic e da Microsoft já salvas aqui. Atenção: usar a API do Gemini pode ter limites e custo, então por enquanto é só para estudar, sem instalar e sem cadastrar cartão.

## Novidades salvas em 18/12/2026

- OpenAI Plugins (oficial) — https://github.com/openai/plugins — coleção oficial da OpenAI, em 1º lugar no GitHub Trending de hoje, com exemplos de plugins para o Codex: cada plugin junta skills, comandos e conexões com ferramentas (ex.: Notion para planejamento e reuniões, Google Slides, Remotion para vídeo). Útil para comparar como Anthropic, Microsoft, Google e agora a OpenAI organizam skills/plugins, antes de criar as suas. Atenção: o repositório não tem uma licença única — a licença é de cada plugin (muitos MIT, alguns proprietários ou sem licença declarada), então é só para estudar a estrutura, sem copiar nem instalar por enquanto; usar o Codex pode exigir conta/plano.

## Segurança antes de instalar
- Instale só de repositórios oficiais ou bem conhecidos e leia o SKILL.md antes de ativar.
- Nunca cole senhas, chaves ou dados internos da empresa em skill de terceiros.
- Comece com uma skill de cada vez e teste em projeto sem importância.

## Roteiro de estudo
- [ ] Entender o que é um arquivo SKILL.md
- [ ] Ler uma skill oficial da Anthropic
- [ ] Instalar as skills de documentos
- [ ] Testar uma skill de planilha com dados fictícios
- [ ] Criar minha primeira skill própria com a skill-creator
- [ ] Anotar o que funcionou

## Anotações
Espaço para registrar aprendizados.

## Equipe de skills no Claude — versão corrigida (17/12/2026)

A lista de 42 itens do post tinha vários links errados ou inventados. Abaixo só ficaram os itens conferidos, com o link certo:


- [Superpowers](https://github.com/obra/superpowers) — metodologia de skills para planejar, construir e revisar com IA (o post citava um repositório errado).
- [Skills oficiais da Anthropic](https://github.com/anthropics/skills) — coleção oficial, onde ficam Skill Creator, Frontend Design e Canvas Design.

- [Context7](https://github.com/upstash/context7) — documentação atualizada de bibliotecas para a IA consultar.
- [Playwright](https://github.com/microsoft/playwright) — testar e automatizar páginas no navegador.

- [Claude-Mem](https://github.com/thedotmack/claude-mem) — memória para o Claude lembrar do contexto entre sessões (o post citava o dono errado).
- [Excalidraw](https://github.com/excalidraw/excalidraw) — desenhar diagramas e esquemas simples.

- [n8n](https://github.com/n8n-io/n8n) — automatizar tarefas ligando aplicativos.
- [Claude Code](https://github.com/anthropics/claude-code) — agente de programação da Anthropic no terminal.

Não instale nada por enquanto: esta lista é só para estudo e referência.



## Agentes estilo J.A.R.V.I.S. (Homem de Ferro) — salvos em 19/12/2026

Três projetos gratuitos e de código aberto inspirados no J.A.R.V.I.S.:

1. **JARVIS Mark LVII** — https://github.com/mohitraj8503/JARVIS-Mark-LVII — assistente de voz para Windows, Mac e Linux com tela holográfica 3D; responde por voz, controla o computador, funciona com Gemini, OpenAI ou modelo local pelo Ollama sem chave paga e tem instalador pronto. Licença CC BY-NC 4.0 (uso não comercial).
2. **ZEHEN** — https://github.com/priyanshusta/ZEHEN — agente gratuito para Windows 10/11 que controla o PC por voz, enxerga a tela e trabalha nos aplicativos, sem chave de API; usa Claude/ChatGPT/Gemini já existentes ou roda offline. Licença AGPL-3.0.
3. **aceFelix/jarvis** — https://github.com/aceFelix/jarvis — mordomo de IA que mora no computador: conversa, ouve, fala, opera arquivos, navegador, mouse e teclado e fica de prontidão. Licença Apache-2.0.

**Avisos:** são projetos de comunidade, recentes e pequenos, e podem ter erros. Alguns pedem Python e outras ferramentas. Como controlam o computador, instalar só de fonte conferida e nunca no computador da empresa sem autorização. Para estudar em casa.

## Freefall — agente de voz que controla a tela (salvo em 19/12/2026)

[Freefall](https://github.com/walidboulanouar/freefall) é uma alternativa gratuita e de código aberto (licença MIT) ao Skydive da OpenAI, que é pago e só para assinantes caros.

Você segura uma tecla, fala o que quer, e ele olha a tela, clica, digita e rola por você, começando antes de você terminar de falar.

Aceita Claude, ChatGPT, Gemini, OpenRouter ou modelo local pelo Ollama. O programa é gratuito, mas modelo de nuvem pode pedir chave de API com custo.

Nasceu para Mac (macOS 14 ou mais novo), com versões de teste para Windows e Linux. O instalador não tem assinatura digital.

**Avisos:** agente que controla a tela pode errar, então testar primeiro em tarefa sem risco. Conferir o que sai do computador para a nuvem. Nunca instalar no computador da empresa sem autorização.


## OpenJarvis — o Jarvis de Stanford (salvo em 20/12/2026)

[OpenJarvis](https://github.com/open-jarvis/OpenJarvis) é um assistente pessoal gratuito e de código aberto (licença Apache-2.0), desenvolvido em laboratórios de IA de Stanford, que roda no próprio computador com modelo local pelo Ollama, sem assinatura.

Tem um agente de resumo da manhã que lê e-mails, agenda e tarefas e fala os mais importantes em voz alta, além de agentes de pesquisa e de código.

**Instalação:** tem instalador para Windows e aplicativo de desktop para baixar nas releases. O vídeo que indicou sugere colar o link no Claude Code e pedir para instalar, mas o Claude Code pede plano pago.

**Avisos:** conectar Gmail e agenda dá acesso aos seus dados ao programa, então conferir as permissões; modelo local pede um computador razoável; nunca instalar no computador da empresa sem autorização.

## DeepSeek Harness — agente de código aberto (salvo em 21/12/2026)

O DeepSeek Harness é o agente oficial da DeepSeek, gratuito e de código aberto (licença MIT), no estilo do Claude Code: ele trabalha numa pasta do computador, lê e edita arquivos, roda comandos e escreve código. Aceita os modelos do DeepSeek e de outros provedores, como Claude e GPT, e também modelo local pelo Ollama.

Ressalvas: o programa é grátis, mas a IA que ele usa pode custar. Conectando na API do DeepSeek, Claude ou GPT, paga por uso. Só fica totalmente grátis com modelo local pelo Ollama, que pesa no computador. Ainda é versão de prévia para desenvolvedor, muda bastante de uma versão para outra, e o próprio projeto avisa que é experimental e pode apagar arquivo ou vazar credencial se usado sem cuidado. Instalar pede Node.js e rodar comando no terminal. Nunca instalar no computador da empresa sem autorização. Nada foi instalado; salvo para estudar.

- Projeto oficial: https://github.com/deepseek-ai/deepseek-harness
- Para baixar o código: na página do projeto, botão verde Code e depois Download ZIP, extrair e ler o README antes de rodar qualquer coisa.


## Novidades salvas em 23/12/2026

- UI UX Pro Max — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill — skill gratuita e de código aberto (MIT), em alta no GitHub Trending de hoje, que ensina o agente de programação (Claude Code, Codex, Cursor etc.) a caprichar na tela dos aplicativos: estilos de interface, cores, fontes, gráficos e regras de usabilidade para consultar antes de construir a tela. Útil quando você criar suas próprias ferramentas e telas com IA, para não ficarem com cara de improviso. Ressalvas: só estudar por enquanto, nada instalado; usar de verdade pede um agente de programação, que pode exigir conta/plano/chave com custo; existe uma versão Premium paga à parte (marca, logo e slides) — não assinar, a versão gratuita do GitHub já basta para estudar.


## Open Ultron — assistente de voz para Windows (salvo em 24/12/2026)

- Projeto oficial: https://github.com/codeWithNitish01/OpenUltron
- O que é: assistente gratuito e de código aberto, feito em cima do OpenJarvis (Stanford). No Windows 10/11, responde por voz ao chamar “Ultron”, abre programas e, no modo Pilot, pode olhar e controlar a tela com mouse e teclado.
- Como funciona: a chave gratuita da NVIDIA pode ser o cérebro na nuvem, mas tem limite e as perguntas vão para o servidor da NVIDIA. Não deixar ler e-mail privado, documento da empresa ou senha. Modelo local pelo Ollama evita a nuvem, mas pesa no computador.
- Instalação: não é um instalador simples. Pelo Claude Code pede plano pago do Claude; pelo caminho manual precisa instalar uv e Node.js e rodar comandos. Só estudar por enquanto, nada instalado.
- Cuidado: como pode controlar a tela, testar só em casa, nunca no computador da empresa sem autorização, e começar sem conta de banco aberta. Para baixar o código: botão verde Code → Download ZIP → extrair e ler o README antes de executar qualquer coisa.


## Novidades salvas em 25/12/2026

### Docling — transformar PDF e documentos em texto para IA
- Projeto: https://github.com/docling-project/docling
- O que é: ferramenta gratuita e de código aberto (licença MIT, projeto iniciado na IBM e hoje na LF AI & Data Foundation) que converte PDF, Word, PowerPoint, Excel, HTML e imagens em texto organizado (Markdown/JSON), mantendo tabelas, ordem de leitura e fórmulas.
- Para que serve para você: transformar apostilas e PDFs de estudo em texto limpo para resumir, perguntar e organizar com IA — base prática para estudar com IA no dia a dia.
- Cuidados: só estudar por enquanto, nada foi instalado. Usar de verdade pede Python 3.10+ e instalação no computador (pode pesar no notebook; testar com calma, de preferência fora do horário de estudo). Os modelos de IA que ele baixa têm licenças próprias, separadas da MIT do código. Nunca usar documento interno da empresa; testar só com material seu de estudo.


## Novidades salvas em 26/12/2026

- [Thysrael/Horizon](https://github.com/Thysrael/Horizon) — radar de notícias com IA, gratuito e de código aberto (licença MIT), em alta no GitHub Trending em 26/12/2026. Ele reúne itens de fontes como RSS, GitHub, Hacker News e Reddit, usa um modelo de IA para dar nota, tirar repetidos e montar um resumo diário do que importa. Para estudar: dá para adaptar a ideia para acompanhar novidades de IA, engenharia e qualidade sem ler tudo. Ressalvas: só estudar por enquanto, nada foi instalado; rodar pede Python 3.11.5+ e um modelo de IA (chave de API pode custar, ou modelo local pode pesar no notebook); as notas e resumos são opinião do modelo e podem errar, então confira a fonte antes de confiar.


## Novidades salvas em 27/12/2026

### Colab MCP — agente de IA usando o Google Colab (googlecolab/colab-mcp)
- Link: https://github.com/googlecolab/colab-mcp
- O que é: servidor MCP oficial do Google Colab, gratuito e de código aberto (licença Apache-2.0). Ele liga um agente de IA rodando no seu computador a uma sessão do Google Colab aberta no navegador, para o agente criar e executar células de Python lá na nuvem.
- Por que serve para você: o Colab roda o código nos computadores do Google, com GPU gratuita dentro dos limites do plano grátis. Isso ajuda a estudar Python e a treinar o YOLO (visão computacional para inspeção de qualidade) sem pesar no seu notebook.
- Ressalvas: só estudar por enquanto, nada foi instalado. Para usar, pede um agente local compatível (por exemplo Gemini CLI, Claude Code ou Windsurf), Python/uv e conta Google; o agente pode exigir conta, plano ou chave com custo. O Colab gratuito tem limite de tempo e de GPU e a sessão pode cair. Nunca envie foto, documento ou dado interno da empresa para o Colab sem autorização.


## ECC — equipe de agentes para o Claude Code (salvo em 30/12/2026)

Projeto gratuito e de código aberto (licença MIT), com mais de 320 mil estrelas no GitHub. Em vez de um assistente sozinho, o Claude Code vira uma equipe: um agente planeja, outro programa, outro testa, outro revisa o código e outro cuida da segurança. São cerca de 72 agentes, 329 skills e 99 comandos.

- Projeto oficial: https://github.com/affaan-m/ECC
- O ECC é grátis, mas quem executa é o Claude Code, que pede plano pago da Anthropic. Sem ele, o ECC serve como biblioteca de arquivos de instrução para estudar.
- Não instalar tudo de uma vez: o próprio projeto recomenda começar pelo perfil mínimo e escolher poucos agentes e skills.
- Tudo em inglês e pensado para quem já programa. Para estudar como uma equipe de agentes se organiza.
- Existe uma versão paga para empresas (ECC Pro), mas o repositório aberto continua grátis.
- Para baixar o projeto oficial: abrir o link, clicar no botão verde Code → Download ZIP → extrair → abrir a pasta e ler o README.


## FreeLLMAPI — Claude Code com modelos gratuitos (salvo em 30/12/2026)

- Projeto: https://github.com/tashfeenahmed/freellmapi (gratuito, código aberto, licença MIT)
- O que faz: junta as cotas gratuitas de dezenas de provedores de IA (Gemini, DeepSeek, GLM, Kimi, Mistral e outros) num endereço só. Quando um modelo atinge o limite gratuito, ele troca automaticamente para o próximo.
- Dá para apontar o Claude Code para ele e usar sem pagar o plano do Claude. Mas atenção: quem responde NÃO é o Claude, é o modelo gratuito da vez, com qualidade variável.
- Os "bilhões de tokens grátis" dos vídeos são a soma das cotas de todos os provedores. Para aproveitar bem, precisa criar conta e chave gratuita em cada provedor.
- Suas perguntas e seu código vão para o provedor da vez: nunca usar com dado ou código da empresa.
- Tem catálogo opcional pago de US$ 19/ano; dá para ignorar.
- O próprio projeto diz que é para experimento pessoal e estudo, não para trabalho sério.
- Instalar só em casa, quando o notebook estiver leve, guiado passo a passo. Nada instalado ainda.


## Novidades salvas em 31/12/2026

### Orca — vários agentes de IA trabalhando lado a lado
- Projeto: https://github.com/stablyai/orca
- O que é: ambiente gratuito e de código aberto (licença MIT) para rodar vários agentes de programação com IA ao mesmo tempo, cada um na sua cópia separada do projeto (worktree do Git), sem um atrapalhar o outro. Funciona no computador e tem aplicativo companheiro para celular.
- Para que serve no estudo: entender como organizar uma "equipe" de agentes de IA em tarefas paralelas, combinando com as skills e agentes já salvos neste repositório.
- Ressalvas: só estudar por enquanto, nada instalado. O Orca é grátis, mas os agentes que ele comanda (como Claude Code ou Codex) podem exigir conta, plano ou chave com custo — rodar vários ao mesmo tempo multiplica o consumo. Pode pesar no notebook. Nunca usar com código, documento ou dado interno da empresa sem autorização.

## Novidades salvas em 01/01/2027

### Speech-to-Speech (Hugging Face) — agente de voz com IA rodando no próprio computador
- Projeto: huggingface/speech-to-speech — https://github.com/huggingface/speech-to-speech
- O que é: projeto gratuito e de código aberto (Apache-2.0) da Hugging Face para montar um assistente de voz completo com modelos abertos: ele percebe quando você fala, transcreve a fala, o modelo de linguagem responde e a voz sintetizada fala a resposta. No caminho padrão roda tudo no próprio computador, sem chave de API nem nuvem, e cada etapa pode ser trocada por outro modelo.
- Por que é útil para você: é a base para entender e um dia montar um assistente de voz tipo Jarvis seu, sem depender de serviço pago, combinando com o Whisper e o VoxCPM já salvos.
- Ressalvas: só estudar por enquanto, nada foi instalado. Pede Python e baixar modelos de IA, o que pode pesar e travar no seu notebook atual. Modelos opcionais têm licenças próprias — confira antes de usar. Clonagem de voz só com a própria voz ou com autorização, avisando que é voz de IA. Nunca use dado, documento ou código interno da empresa sem autorização.
