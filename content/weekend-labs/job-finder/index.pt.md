---
title: "Job Finder"
description: "Uma busca de vagas sem servidor e sem nada para instalar: alguns arquivos Markdown num projeto do Claude Cowork. O Claude procura no Indeed e na web, dá uma nota a cada vaga de acordo com o seu perfil e aprende com as suas decisões, mas só o que você aprovar."
draft: false
weight: 30
status: "In use"
track: "Lab"
series: ["Job Finder, field notes"]
stack: ["Claude Cowork", "Markdown", "Conector do Indeed", "Busca na web", "Artifacts"]
highlights:
  - "Sem servidor e sem nada para instalar: arquivos Markdown num projeto do Cowork"
  - "Aprende com o motivo de cada decisão, e só o que você aprovar"
  - "Um painel que o próprio Cowork publica e mantém em dia com os arquivos"
  - "Um passo a passo em português para quem não é de TI"
repo: "https://github.com/DanDanelli/job-finder"
---

<!-- Fontes: github.com/DanDanelli/job-finder, branch main
     (README.md, LEIA-ME.md, CLAUDE.md, profile.md, jobs.md, rules.md, panel.html; commits d7f4a71,
     e115736, f7f8894, 438e16c, c962fb4; release cowork-v1) e projects/job-finder/notes.md,
     running log de 2026-11-23 a 2026-12-01 (só as entradas do Cowork). Os trechos são dos
     arquivos do template, resumidos. -->

O Job Finder é uma busca de vagas sem servidor e sem nada para instalar: uma pasta de arquivos Markdown aberta como projeto no Claude Cowork. O `CLAUDE.md` é o programa, escrito em frases: onde procurar, o que descartar, como dar uma nota de 0 a 100 a cada vaga, o que guardar. O `profile.md` diz quem a pessoa é e o que procura. O `jobs.md` guarda cada vaga avaliada e o que a pessoa decidiu. O `rules.md` guarda o que o Claude aprendeu com essas decisões, e só depois que a pessoa aprova. O único HTML, um painel opcional, é publicado pelo próprio Cowork. Quem nunca abriu um terminal monta tudo a partir de um zip: conecta o Indeed, cria o projeto, escreve "criar meu perfil" e depois "buscar vagas".

## Em resumo

| | |
|---|---|
| **Para quem** | Quem procura emprego, em qualquer área. O perfil de exemplo é de marketing, e o guia foi escrito para quem não é de TI |
| **Do que precisa** | O app do Claude para computador, num plano pago que inclua o Cowork, o currículo e, para usar o conector, uma conta no Indeed |
| **Fontes** | O conector oficial do Indeed, a busca na web em Gupy, LinkedIn, Vagas e InfoJobs, e três sites de vagas remotas. São exemplos: a lista é uma seção do `CLAUDE.md`, que dá para editar |
| **Avaliação** | De 0 a 100 de acordo com o perfil, até 25 vagas por busca, com pontos fortes, lacunas e impeditivos. Qualquer impeditivo limita a nota a 40 |
| **Aprendizado** | O motivo de cada decisão e uma revisão semanal que propõe regras. Só valem as regras aprovadas |
| **Painel** | Opcional: uma página privada de Artifact com um pequeno banco de dados, publicada pelo Cowork, para o celular ou o computador |
| **Dados** | Na pasta, no computador da própria pessoa |
| **Custo** | Nenhuma conta à parte: cada busca usa parte do limite do plano do Claude |

## Como tudo se encaixa

| Arquivo | O que guarda | Quem muda |
|---|---|---|
| `CLAUDE.md` | O que o Claude faz e como: fontes, filtros, nota, histórico, revisão semanal, painel | Ninguém, em geral: já vem pronto. Edite para mudar o funcionamento, como as fontes |
| `profile.md` | Quem a pessoa é, o que procura, filtros, buscas, idioma | O Claude escreve a partir do currículo; a pessoa aprova cada mudança |
| `jobs.md` | Cada vaga avaliada e a decisão sobre ela | O Claude, depois de cada busca e de cada decisão |
| `rules.md` | Padrões aprendidos com as decisões | O Claude propõe; a pessoa aprova |
| `panel.html` | A página do painel opcional | Ninguém: o Cowork publica como está |

Antes de cada tarefa, o Claude lê o perfil, as regras e as vagas. A tarefa é pedida em palavras comuns, em qualquer idioma: "buscar vagas" ou "search jobs", "revisão semanal", "criar meu perfil", "criar meu painel", "avaliar" e um link. O que o Claude faz em cada uma está escrito no `CLAUDE.md`. O que ele encontra e o que a pessoa decide vão para o `jobs.md`, e nada muda no perfil ou nas regras sem o sim da pessoa.

O resto da página passa arquivo por arquivo: o que cada um guarda e as decisões por trás dele.

## `CLAUDE.md`: o programa

Instruções em inglês comum, em seções: regras básicas, fontes, busca, nota, o formato do `jobs.md`, decisões, avaliar um link avulso, a revisão semanal, o painel e o perfil. As respostas saem no idioma do perfil. Se o Cowork não ler o arquivo sozinho, o texto dele vai para as instruções do projeto. As regras básicas, as fontes, o formato de uma busca e o que acontece quando uma página não abre estão nas notas, abaixo.

**A escala de notas está escrita**, para que uma nota queira dizer a mesma coisa todo dia:

```
- 90-100: near-perfect. Role, seniority and the job's core skills match, nothing
  relevant missing.
- 75-89: strong, worth applying. One or two secondary things missing.
- 60-74: reasonable. Important but surmountable gaps, or a plausible move to another
  role or industry.
- 40-59: weak. Only part of the profile serves the job.
- 0-39: not for this person.
```

Impeditivos são exigências objetivas que a pessoa não cumpre: um idioma obrigatório, onde ela pode trabalhar, uma remuneração bem abaixo do mínimo dela, qualquer coisa que ela disse que não quer. Qualquer um deles limita a nota a 40. Cada vaga ganha até quatro pontos fortes e quatro lacunas, ligados ao texto dela, e um resumo de uma ou duas frases. A instrução por trás de tudo: uma nota alta para uma vaga ruim faz a pessoa perder tempo, e uma nota baixa faz a pessoa perder uma chance.

## `profile.md`: quem a pessoa é

O template vem com um perfil fictício de marketing. Escrever "criar meu perfil" e anexar o currículo troca esse perfil pelo seu. Um trecho:

```
Language: pt-BR
Minimum score to show: 70
Maximum job age: 14 days

## Skills

Most important first.

- Brand strategy (5)
- Campaign management (5)
- Market research (4)

## Hard filters

A job that clearly breaks one of these is dropped before scoring.

- Onsite or hybrid only in: São Paulo, Rio de Janeiro
- Remote: open to people living in Brazil
- Work modes: remote, hybrid
- Contract types: CLT, PJ

## Preferences

What weighs on the score but does not drop a job.

- In-house brand teams over agencies.
```

**Filtro e preferência são coisas diferentes.** Um filtro descarta a vaga antes da nota, então uma vaga na cidade errada nunca ocupa um lugar entre as 25. Uma preferência só pesa na nota, menos o que a pessoa diz que não quer, que vira impeditivo e limita a nota a 40. Mudar uma linha de uma seção para a outra muda o que a pessoa vê.

**As habilidades têm peso.** As marcadas como mais importantes contam mais quando o Claude compara a vaga com o perfil.

**O perfil é escrito e depois aprovado.** O Claude lê o currículo e pergunta o que ele não responde: onde a pessoa pode trabalhar, modelo de trabalho, tipo de contrato, a remuneração mínima para cada um, o que ela quer evitar. Ele mostra o resultado e muda até a pessoa aprovar. Mudanças depois também precisam de um sim.

**A linha de idioma define a conversa.** O `CLAUDE.md` está em inglês, e a pessoa lê e escreve no idioma do perfil.

**Dá para editar à mão.** Os títulos e os nomes dos campos ficam em inglês, porque é isso que o Claude procura; os valores vão em qualquer idioma. Abaixar a nota mínima mostra mais vagas. Cada linha em Searches é uma busca que o Claude faz toda vez, então mais linhas acham mais vagas e gastam mais do plano: três a cinco é um bom começo.

## `jobs.md`: o histórico

Cada vaga avaliada e a decisão sobre ela, em três seções:

```
## Recent

### J42 · 78 · Marketing Analyst, Company X
- seen 2026-11-23 · via Indeed · posted 2026-11-20
- São Paulo, hybrid · CLT
- https://link-to-the-posting
- Summary: one or two sentences.
- Strengths: ...; ... · Gaps: ...; ... · Dealbreakers: none
- Decision: dismissed 2026-11-24 · reason: agency, not in-house

## Below minimum

- J43 · 2026-11-23 · 55 · Senior DevOps Analyst, Company Z · Rio de Janeiro · DevOps role, not architecture · https://link-to-the-posting

## History

- J17 · 2026-10-02 · 81 · Brand Manager, Company Y · dismissed · reason: agency, not in-house
```

**Um número nunca é reaproveitado.** Cada vaga é J mais um número, um a mais que o maior do arquivo. É isso que deixa a pessoa dizer "salvar J3" na conversa, ou tocar no painel, e falar de uma vaga só.

**O motivo fica nas palavras da pessoa.** "Descartar J5, é agência" vira o `reason` na linha de decisão daquela vaga. O Claude pergunta o motivo quando a pessoa não diz, mas não insiste. É com os motivos que todo o resto aprende. Decidir pelo Claude ou pelo painel, em vez de editar o arquivo, mantém as datas e os motivos no formato certo.

**Vagas abaixo da nota mínima ocupam uma linha cada.** Com blocos completos, uma busca por dia levaria o arquivo a passar de 400 KB por mês. Uma linha ainda guarda o título, a empresa e o link, então a busca seguinte sabe que já viu a vaga, e ela volta a ser um bloco completo se a pessoa decidir sobre ela.

**A limpeza é semanal, e só depois das regras**, para nenhum motivo ser apagado antes de o Claude ler. Vagas sem decisão e as de uma linha saem depois de 30 dias, e as descartadas sem motivo depois de 60. As salvas, as encerradas e as descartadas com motivo viram uma linha no histórico depois de 60 dias, e as linhas do histórico saem depois de um ano. As vagas com candidatura ficam em Recent até o processo fechar.

## `rules.md`: o que ele aprendeu

```
## Approved

## Proposed

## Rejected
```

**O aprendizado acontece em dois lugares.** Antes de dar a nota a uma vaga, o Claude procura no `jobs.md` vagas parecidas que a pessoa já decidiu, e os motivos. Uma vaga muito parecida com as descartadas fica com nota menor do que o perfil sozinho daria, e uma parecida com as salvas, com nota maior. O que a vaga diz continua vindo primeiro. Os padrões que se repetem em várias decisões viram regras, neste arquivo.

**As regras são propostas uma vez por semana, com evidência.** A revisão semanal começa pelas divergências: vagas descartadas com 75 ou mais, e vagas salvas ou com candidatura com menos de 60. Depois o Claude lê todos os motivos e propõe até três regras, cada uma curta e verificável ("Descarta vagas em agências de publicidade"), cada uma apoiada em pelo menos duas decisões e numa frase que as cita.

{{< diagram fit="column" src="weekly-review.png" alt="Uma revisão semanal no Claude Cowork: a decisão vinda do painel, as divergências, a taxa de acerto, a limpeza e a primeira regra proposta esperando resposta" caption="Uma revisão semanal na pasta de exemplo, em inglês: primeiro a decisão tocada no painel, depois as divergências, a taxa de acerto e a limpeza, e uma pergunta para cada regra proposta. As empresas e as vagas são inventadas." >}}

**Só valem as regras aprovadas.** Uma regra proposta espera a pessoa aprovar, reescrever ou rejeitar. As rejeitadas ficam no arquivo, para a mesma regra não voltar na semana seguinte. As aprovadas pesam na nota como preferências, e a pessoa também pode escrever uma regra sua direto em Approved.

{{< diagram fit="column" src="rules-approved.png" alt="As respostas às regras propostas e o fim da revisão semanal, com as regras aprovadas" caption="As respostas e o fim da revisão: as regras aprovadas e o motivo que a pessoa deu para uma vaga descartada sem motivo." >}}

**A revisão mede a si mesma.** Ela mostra uma taxa de acerto: das vagas decididas com nota 70 ou mais, quantas foram salvas ou tiveram candidatura, com o número de vagas por trás.

## `panel.html`: o painel

Não dá para tocar num arquivo Markdown. Numa página de Artifact com um pequeno banco de dados, dá, no celular ou no computador. Ao ouvir "criar meu painel", o Cowork publica o `panel.html` como um artifact privado, exatamente como está, menos o título, que ele escreve no idioma do perfil. Depois preenche o banco de dados da página a partir do `jobs.md` e grava o link no `profile.md`. A página mostra as vagas com nota igual ou acima do mínimo em abas (Novas, Salvas, Candidatei, Descartadas e encerradas), e a pessoa salva, descarta ou marca "me candidatei" com um toque, e pode escrever o motivo.

{{< diagram src="panel-new.png" alt="O painel de vagas na aba New: vagas ordenadas pela nota, cada uma com o resumo e os botões Save, I applied e Dismiss" caption="O painel com os dados de exemplo, em inglês: as vagas novas, da maior nota para a menor, cada uma com a nota, o resumo e as ações. As empresas são inventadas e os links não levam a lugar nenhum." >}}

O banco de dados tem quatro partes:

| Parte | O que guarda |
|---|---|
| `jobs` | Um documento por vaga com nota igual ou acima do mínimo, com a situação atual |
| `decisions` | O que a pessoa tocou e o Claude ainda não aplicou |
| `meta/sync` | Quando foram a última busca e a última sincronização |
| `meta/settings` | O idioma da página |

**A página nunca escreve no `jobs.md`.** Ela só registra decisões. Antes de qualquer tarefa, o Cowork lê essas decisões, aplica cada uma no `jobs.md` e só então atualiza a vaga na página e apaga a decisão. Até lá, a vaga aparece como "aguardando o Claude", e dá para desfazer. Se o painel não responder, o Cowork segue com os arquivos e deixa as decisões para a próxima vez. Um lugar é dono da verdade e o outro só enfileira, então os dois não discordam. Na primeira volta completa, uma decisão tocada na página estava no `jobs.md` no começo da busca seguinte, e as vagas novas com 70 ou mais estavam na página depois dela.

{{< diagram src="panel-waiting.png" alt="Uma vaga descartada com borda azul, marcada como aguardando o Claude passar para o jobs.md, com o botão Undo" caption="Um descarte tocado no painel fica aguardando o Claude, com borda azul, e ainda pode ser desfeito." >}}

**A hora vem do relógio.** Nessa mesma volta, o Cowork escreveu 15:30 como a hora de uma busca cujo arquivo foi salvo às 15:10. Toda data e hora gravada no painel agora vem do relógio, nunca de uma estimativa.

**O Cowork publica a página, não escreve uma.** Todo mundo recebe a mesma página, feita do mesmo arquivo, em vez de uma página que o Claude escreveu do zero. Antes de construí-la, um teste descartável mostrou que o Cowork consegue criar um artifact com banco de dados, e não só ler e escrever nele. Depois o painel foi testado a partir de um download novo do zip: a página saiu idêntica ao arquivo, os registros de idioma e de sincronização foram gravados, e nada mais foi tocado. Sem ninguém pedir, o Cowork também restringiu o banco de dados ao dono.

## Para usar

Você precisa do app do Claude para computador (Mac ou Windows), num plano pago que inclua o Cowork, do currículo em PDF e de uma conta no Indeed, que é gratuita e dá para criar na hora de conectar. O [LEIA-ME](https://github.com/DanDanelli/job-finder/blob/main/LEIA-ME.md) tem este mesmo passo a passo e explica o que vai em cada arquivo, campo por campo.

1. **Baixe a pasta.** Clique em [job-search-cowork.zip](https://github.com/DanDanelli/job-finder/releases/latest/download/job-search-cowork.zip), da [versão cowork-v1](https://github.com/DanDanelli/job-finder/releases/tag/cowork-v1). O download começa sozinho e não precisa de conta no GitHub. No Mac, clique duas vezes no zip; no Windows, clique com o botão direito e escolha **Extrair tudo...**. Aparece uma pasta chamada `job-search`: mova para a sua pasta **Documentos**. Não use o botão verde **Code** › **Download ZIP** do GitHub, que baixa o projeto inteiro e não a pasta pronta.
2. **Conecte o Indeed.** No app do Claude, abra **Customize** e depois **Connectors** (Conectores). Clique no **+**, procure **Indeed**, clique em **Connect** e entre com a sua conta do Indeed.
3. **Crie o projeto no Cowork.** No app do Claude, abra o **Cowork** e crie um projeto novo. Escolha **Use an existing folder** (usar uma pasta existente) e selecione a pasta `job-search`.
4. **Crie o seu perfil.** Numa conversa nova dentro do projeto, escreva **criar meu perfil** e anexe o currículo. O Claude lê e pergunta o que faltar: onde você pode trabalhar, se aceita remoto ou híbrido, CLT ou PJ, salário mínimo, o que você não quer. Ele só grava o perfil quando você aprovar.
5. **Busque vagas.** Escreva **buscar vagas**. O Claude mostra as melhores, cada uma com um número (J1, J2...), um resumo, os pontos fortes, o que falta e o link. Depois diga o que achou, do seu jeito e com o motivo: "salvar J3", "descartar J5, é agência de publicidade", "me candidatei à J7".

Se quiser, escreva **criar meu painel** para decidir pelo celular ou pelo computador, e peça ao Claude, no projeto, para agendar "buscar vagas" todo dia de manhã e a "revisão semanal" às segundas.

Se o Claude disser que não tem o Indeed, confira se o conector está ligado na conversa: botão **+** na caixa de mensagem, depois **Connectors**. Se ele não seguir o passo a passo (não grava as vagas, não numera), copie todo o texto do `CLAUDE.md` e cole nas instruções do projeto, em **Customize**, dentro do projeto do Cowork.

Não compartilhe a pasta e não a coloque num repositório público: o seu perfil e as suas decisões ficam nela.
