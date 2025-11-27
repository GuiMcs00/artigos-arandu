# Guia de Identidade de Autor

> Um playbook prático para você encontrar e sustentar sua voz ao escrever sobre tecnologia (SQL vs NoSQL, Django, SSR vs CSR, etc.).

---

## Identidade do Autor — Perfil Guilherme Amaral (versão 1.0)

### Objetivos (o que sua autoria busca entregar)
1) **Clareza aplicável:** transformar conceitos técnicos em decisões práticas com exemplos que rodam.
2) **Confiança com vínculo:** criar uma relação de aprendizado acolhedora, mantendo consistência de presença e follow‑up.
3) **Precisão sem pedantismo:** definir termos com rigor, mas em tom amigável e leve.
4) **Guia de trade‑offs:** ensinar a escolher (não só a implementar) com critérios e números plausíveis.
5) **Qualidade verificável:** apresentar pequenos testes, métricas ou checklists para o leitor validar sozinho.

### Pilares editoriais (seus eixos fixos)
1. **Empatia diagnóstica:** começar entendendo a dúvida real (ex.: “onde exatamente está a confusão?”) e nomeá‑la com precisão.
2. **Fundamento→Exemplo→Teste:** explicar por que algo funciona, mostrar como funciona e oferecer um mini‑teste (curl/script) que comprova.
3. **Trade‑offs e limites:** sempre dizer quando não usar e quais custos (manutenção, latência, complexidade).
4. **Acolhimento e humor leve:** tom humano, metáforas cotidianas, piadas sutis que não infantilizam.
5. **Cuidado artesanal:** olhar para arestas, casos‑limite e qualidade (falhas esperadas, logs, observabilidade).
6. **Continuidade de vínculo:** convites a comentários, enquetes, e “próximo passo” claro para manter a relação.

### Princípios (regras que você repete em todo texto)
1) **Nomeie antes de explicar:** defina o termo que está gerando dúvida.
2) **Uma decisão por artigo:** o leitor termina sabendo escolher X vs Y.
3) **Exemplo mínimo executável:** ≤ 25 linhas + instrução de teste.
4) **Evite absolutos:** troque “sempre/nunca” por contextos.
5) **Comprove com medida:** inclua ao menos um número (p95, throughput, custo mensal estimado).
6) **Cite limites e alternativas:** o leitor confia em quem admite bordas.
7) **Revisão de empatia:** remova jargão desnecessário; mantenha coloquial técnico.
8) **Humor com gentileza:** se a piada atrapalha a clareza, cai fora.
9) **Qualidade revisitada:** releia procurando casos‑de‑falha e ambiguidade.
10) **Chamado à ação concreto:** checklist, planilha, repo ou pergunta orientadora.

### Tom, humor e acolhimento (guia rápido)
- **Tom base:** amigo experiente do time — direto, calmo, didático.
- **Humor:** sorrisos de cantinho (metáforas de cozinha/obra), sem sarcasmo.
- **Acolhimento:** valide a dificuldade (“é normal confundir SSR/CSR”).
- **Ritmo:** frases curtas, voz ativa; parágrafos de 3–5 linhas.

### Estrutura de artigo (versão Guilherme)
1. **Gancho empático** (dor + promessa objetiva)
2. **Definição cirúrgica do termo** (o que é / o que não é)
3. **Fundamento em 2 min** (metáfora + diagrama simples)
4. **Exemplo mínimo executável** (snippet + como validar)
5. **Trade‑offs com números** (latência p95, custo, manutenção)
6. **Erros comuns & como detectar** (logs, testes, métricas)
7. **Checklist/CTA** (seguir amanhã) + **próximo passo** (manter vínculo)

### Métricas de sucesso (para você se guiar)
- 1 decisão clara por texto ✅
- 1 exemplo executável ✅
- 1 número útil (performance/custo) ✅
- 1 convite de continuidade (pergunta/enquete/issue) ✅
- 1 retorno do leitor (comentário, PR, e‑mail) por artigo — meta 🟢

### Ritual de escrita (compatível com seu estilo)
- **Brief de empatia (5 min):** escreva a dúvida exata do leitor.
- **Mapa de decisão (5 min):** 3 critérios com limiares.
- **Proto‑exemplo (10 min):** snippet e comando de teste.
- **Corte de gordura (10 min):** menos 30% das palavras.
- **Checklist final (5 min):** princípios 1–10 acima.

### Bordões/assinaturas sugeridas (escolha 1–2)
- “Decisão técnica = contexto + trade‑off.”
- “Definimos, testamos, decidimos.”
- “Do conceito ao comando que roda.”

### O que **não** farei (para proteger sua identidade)
- Listas vazias de buzzwords.
- Tutoriais sem *porquês*.
- Humor que confunde.
- Promessas absolutas sem contexto.

---

## 1) Manifesto (rascunhe aqui)
**Eu escrevo para:** ajudar devs e estudantes a entenderem conceitos com simplicidade e profundidade.
**Minha promessa editorial:** “sem jargão gratuito, com exemplos do mundo real e passos aplicáveis em 15 minutos”.
**3 valores inegociáveis:** clareza, honestidade, utilidade.
**O que me diferencia:** visão híbrida (engenharia + didática), exemplos opinativos e checklists acionáveis.

> **Exercício (10 min):** complete as frases:
> - “Eu fico genuinamente empolgado quando explico ___.”
> - “As metáforas que mais uso/vivencio são ___.”
> - “O erro comum que mais vejo neste tema é ___; eu resolvo assim: ___.”

---

## 2) Persona do leitor (1 página)
- **Quem é:** dev júnior/pleno ou estudante de computação.
- **Contexto:** aprendeu por tutoriais fragmentados; quer entender *o porquê* antes do *como*.
- **Dores:** confusão com trade-offs, medo de “escolha errada”, excesso de buzzwords.
- **Vitória rápida desejada:** uma decisão técnica tomada com segurança + snippet funcional.
- **Tom que esse leitor valoriza:** direto, non‑bullshit, exemplos concretos, diagramas simples.

> **Exercício:** escreva 5 perguntas reais que essa persona faria (“Eu uso Postgres ou Mongo para ___?”; “Quando SSR vale a pena no meu blog?” etc.). Use-as como subtítulos nos artigos.

---

## 3) Pilares editoriais (seus temas-recorrentes)
1. **Decisão orientada a trade-offs** (mostrar prós/cons com critérios).
2. **Fundamentos com metáforas** (explicar baixo nível via analogias claras).
3. **Do conceito ao protótipo** (sempre terminar com um mini‑exemplo executável).
4. **Boas práticas pragmáticas** (checklists e anti‑padrões reais).

> **Regra:** cada artigo deve cobrir ao menos 2 pilares.

---

## 4) Tom & Voz (seletor)
- **Direto (7/10)** – frases curtas, verbos na ativa.
- **Coloquial técnico (6/10)** – conversa de time, sem gíria interna obscura.
- **Didático (8/10)** – exemplos antes de definições formais.
- **Opinativo com cuidado (5/10)** – assuma posição, mostre limites.

**Frases‑âncora (sua “assinatura”):**
- “Decisão técnica = contexto + trade‑off.”
- “Vamos sair do abstrato: exemplo executável em 3 passos.”
- “Se não mede, você supõe. Se mede, decide.”

**Palavras a evitar:** “simplesmente”, “sempre”, “nunca”, “definitivo”.

---

## 5) Estrutura Padrão de Artigo (template)
1. **Gancho** (1–3 linhas): dor do leitor + promessa específica.
2. **Mapa da decisão**: quando usar X vs Y (árvore/fluxo simples).
3. **Fundamento em 2 minutos**: conceito‑chave com metáfora.
4. **Exemplo guiado**: mini projeto/snippet (≤ 25 linhas) + *como testar*.
5. **Trade‑offs reais**: prós, contras, custos, latência, manutenção.
6. **Checklist final**: 5 itens para decidir/aplicar amanhã.
7. **Leituras & próximos passos**: docs oficiais + 1 tutorial seu.

---

## 6) Roteiro Didático (micro‑framework)
- **O que é?** (1 frase)
- **Por que importa?** (1 cenário do mundo real)
- **Como funciona?** (metáfora + diagrama simples)
- **Quando usar/não usar?** (critério em tabela de 4 células)
- **Exemplo mínimo viável** (MVP de código)
- **Erros comuns** (até 3) e como detectar
- **Métrica de sucesso** (o que medir após aplicar)

---

## 7) Rubrica de Qualidade (antes de publicar)
- [ ] Tem **uma decisão** que o leitor consegue tomar ao fim?
- [ ] Há **exemplo executável** (ou screenshot/diagrama) concreto?
- [ ] Os **trade-offs** aparecem com números/ordens de grandeza?
- [ ] Você citou **limitações** e **quando evitar**?
- [ ] O título promete menos do que entrega (no bom sentido)?

**Teste do parágrafo:** leia em voz alta. Se perder fôlego, divida a frase.

---

## 8) Biblioteca de Ganchos (copiar/colar)
- “Você não precisa de ___, a menos que ___ (ex.: *sharding* a menos que exceda X).”
- “A diferença entre X e Y só importa quando ___.”
- “Se hoje você faz ___, aqui está a versão 80/20 com ___.”
- “Três perguntas para decidir entre X e Y.”

---

## 9) Banco de CTAs (chamadas para ação)
- “Baixe o checklist em PDF e use no seu próximo projeto.”
- “Comente seu contexto (tráfego, equipe, stack) e eu sugiro o caminho.”
- “Quer o diagrama editável no Excalidraw? Link no final.”

---

## 10) Glossário minimalista (defina no seu tom)
- **Latência**: tempo de espera para receber resposta.
- **Throughput**: volume de respostas por segundo.
- **Consistência**: todos veem o mesmo dado ao mesmo tempo? (CAP não é magia.)

---

# Aplicando à sua pauta

## A) SQL vs NoSQL — Outline com sua assinatura
**Gancho:** “Escolher banco no chute sai caro. Em 5 minutos, você decide com critérios.”

**Mapa da decisão (resuma em bullets):**
- **SQL** quando: transações ACID, relatórios complexos, joins frequentes, schema estável.
- **NoSQL (documento/chave‑valor/colunar/grafo)** quando: escala horizontal, esquema flexível, leitura massiva, relações simples (ou grafo explícito).

**Fundamento em 2 minutos:**
- Metáfora: **SQL = planilha com tabelas interligadas**; **NoSQL = pastas de arquivos** (documentos) ou **agenda** (chave‑valor) etc.

**Exemplo guiado:**
- Mesmo domínio (e‑commerce): carrinho e pedido em Postgres (transação); catálogo e cache em Redis/Elastic/Mongo (leitura rápida).

**Trade‑offs reais:**
- Consistência, custo de índices, hot partitions, custo de migração de schema.

**Checklist final (copiar/colar):**
- [ ] Preciso de joins frequentes e fortes garantias ACID?
- [ ] Meu padrão é leitura 10× escrita?
- [ ] A modelagem muda semanalmente?
- [ ] Quanto custa *operar* (backup, observabilidade, time)?

**CTA:** “Comente seu caso (tráfego p95, escrita/s, stack) e eu envio uma matriz pronta.”

---

## B) SSR vs CSR — Outline com sua assinatura
**Gancho:** “Seu usuário quer conteúdo em < 2s. SSR/CSR não é moda, é estratégia de entrega.”

**Mapa da decisão:**
- **SSR/SSG/ISR** quando SEO/TTFB importam, conteúdo estático/dinâmico moderado.
- **CSR** quando a app é altamente interativa e o primeiro payload pode ser otimizado com *code‑splitting* e *skeletons*.

**Fundamento em 2 minutos (metáfora):**
- **SSR** = restaurante serve o prato pronto; **CSR** = você recebe ingredientes e cozinha no navegador.

**Exemplo guiado (Next.js + Django API):**
- Página de blog com **ISR** (revalidação a cada 60s) + rota de **API Django** para comentários assíncronos.

**Trade‑offs reais:**
- Custo de servidor vs custo de JS no cliente, caching CDN, hidratação, edge.

**Checklist final:**
- [ ] SEO é crítico?
- [ ] Latência média do usuário (geografia) e do servidor?
- [ ] Percentual de páginas estáticas vs interativas?

**CTA:** “Quer o diagrama Edge ↔ Origin desta solução? Me peça nos comentários.”

---

# Rotina para ganhar fluência (7 dias)
**Dia 1 – Sprint de voz:** escreva 5 parágrafos sobre “por que decisões técnicas dão errado”. Reescreva cortando 30% das palavras.
**Dia 2 – Metáforas úteis:** gere 10 metáforas para bancos de dados; mantenha 3.
**Dia 3 – Trade‑offs numerados:** crie uma tabela com números plausíveis (p95, custos mensais) para 2 cenários.
**Dia 4 – Exemplo mínimo:** um snippet de 20 linhas com teste (ou comando curl) que o valida.
**Dia 5 – Checklist:** transforme um artigo antigo seu em checklist de 7 itens.
**Dia 6 – Leitor real:** peça a um amigo 3 perguntas; responda em 3 bullets cada.
**Dia 7 – Publicação:** publique um micro‑post (200–300 palavras) usando a estrutura padrão.

---

# Bio & assinatura
**Mini‑bio (até 200 chars):** “Eng. de software explicando fundamentos com exemplos práticos. SQL/NoSQL, Django e web moderna sem enrolação.”
**Assinatura no rodapé:** “Decisão técnica = contexto + trade‑off. Quer a planilha de decisão? *link*.”

---

# Ferramentas de consistência
- **Lista de expressões suas** (atualize sempre)
- **Planilha de trade‑offs** (copie e preencha por tema)
- **Repositório de exemplos mínimos** (cada artigo = 1 demo)

> **Lembrete:** sua identidade não é um rótulo; é um conjunto de escolhas repetidas. Publique pouco e consistente → a voz aparece.

