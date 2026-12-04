# Boas Práticas de Trabalho — guia genérico

> 📌 **PORTA DE ENTRADA ÚNICA: se só puder ler um arquivo, leia ESTE.** É completo e autossuficiente — 10 princípios + PRÉ-VOO (Seção 0) + disciplina + UX + armadilhas + economia de tokens. (`METODOLOGIA.md` é a versão original congelada das 9 regras; este aqui é o vivo, onde acrescentamos.)
>
> 🌐 **Endereço permanente (qualquer sessão, local ou nuvem):**
> `https://raw.githubusercontent.com/rafaxavier2016/metodologia-claude/master/BOAS_PRATICAS.md`
> Cópia local (quando no PC principal): `docs/BOAS_PRATICAS.md` do repositório principal de projetos — mantenha as duas em sincronia ao editar.
>
> Este é um guia de **boas práticas** para construir software com cuidado e profissionalismo — sugestões, não regras de um projeto específico. Serve para qualquer trabalho: automação, banco de dados, agentes de IA, backend, sites, apps. A ideia é simples: ler **um lugar** no começo de uma sessão e já saber como trabalhar bem, evitando retrabalho e amadorismo.
>
> Cada item abaixo nasceu de um erro real que custou tempo. Trate-os como conselhos de quem já tropeçou — adapte ao seu contexto, mas pense duas vezes antes de ignorar.

---

## 0. A regra-mãe: a disciplina vale DESDE A CRIAÇÃO — e é estrutural, não força de vontade

A maioria dos erros graves **nasce enquanto se constrói** — um script "temporário" com bug, uma suposição que não foi testada, um escopo que se ampliou sozinho. Na hora de "subir pra produção" geralmente já se é cuidadoso; o estrago foi plantado antes. **Por isso toda a disciplina abaixo vale para qualquer toque em estado compartilhado ou persistente** — criar/editar um fluxo, criar uma tabela/coluna, rodar um script que bate em produção, mexer numa credencial — **não só no momento do deploy.**

**Enforcement tem que ser estrutural, não voluntário.** Regra que depende de alguém "lembrar" será violada uma hora — ainda mais sob empolgação ou pressa. Prefira, nesta ordem de confiança:
1. **Trava mecânica** (hook/permissão/gate que bloqueia a ação) — não depende de ninguém lembrar.
2. **Pré-voo visível** (declarado na conversa, abaixo) — quem acompanha consegue cortar antes do estrago.
3. **Canário/reversível por padrão** — quando algo escapa, o raio é mínimo e volta em segundos.
4. **Auditoria de rotina** — pega o que passou em dias, não em semanas.

### PRÉ-VOO — declare ANTES de cada mudança que toca estado real (e PARE se algo for ❌)
- 🔒 **Backup/versão** do que vou tocar (sei reverter).
- 🔎 **Causa com evidência** (log, execução, linha de banco) — nunca chute.
- 🎯 **Escopo = exatamente o que foi pedido.** Não inferir nem ampliar. Ação financeira/sensível só com a **entidade nomeada e confirmada** por quem é dono.
- 🧪 **Testado isolado com caso/dados REAIS** (não um exemplo inventado/"magro").
- ✅ **Resultado validado de verdade** (o efeito concreto aconteceu — não confiar em "success: true").
- ↩️ **Reversão pronta** e à mão.

### Quando a disciplina escorrega (redobre o cuidado nestes momentos)
- Quando você está **confiante/empolgado** para resolver (pula direto pra solução).
- Quando parece **pequeno/trivial** ("é só um scriptzinho", "é temporário").
- Quando está **inferindo escopo** (fazendo mais do que foi pedido).
- Em **sessão longa**, sob pressão de contexto.
Nesses momentos: **mais** pré-voo, não menos.

### Fluxo fixo e como montar o "ambiente seguro" quando não há um pronto
`BACKUP → STAGING/ISOLAMENTO → REGRESSÃO → CANÁRIO → PRODUÇÃO`. Não pule etapas.
Se não existe um ambiente espelho, **você projeta o ensaio isolado** — escolha a forma mais isolada viável: ambiente espelho > branch efêmero > shadow/cópia > tabela/registro temporário > teste offline da lógica > dry-run. O canário (aplicar numa fatia mínima e reversível — ex.: 1 cliente, a própria linha, 1 tabela) é o último degrau antes de generalizar.

### A trava MECÂNICA: hook de pré-voo (como montar e por quê)

A camada mais forte do enforcement não depende de ninguém lembrar — é um **hook** que o próprio harness executa. No Claude Code, um hook `PreToolUse` roda **antes** de uma ferramenta e pode injetar contexto (`additionalContext`) ou pedir confirmação. A ideia: **antes de toda ação de ESCRITA em produção, o checklist de pré-voo é injetado automaticamente** no contexto — você não tem como "esquecer que ele existe".

**Por que vale a pena:** a disciplina escrita num doc só funciona se for lida e seguida; o hook torna o lembrete inevitável, bem no instante da ação. É a diferença entre "regra que se confia que vão seguir" e "trilho".

**Como montar (genérico, adapte ao seu stack)** — em `settings.json`, um `PreToolUse` com:
- **Matcher nas ferramentas de escrita do seu ambiente** — ex.: as ferramentas MCP que alteram banco/automação (migration, update/create/delete, gerenciar credenciais) → lembrete SEMPRE.
- **Matcher em `Bash`** com um comando que lê o stdin e só lembra se o comando casar um **padrão de escrita** (nomes de scripts de deploy/baixa/fix, ou métodos `PUT/PATCH/DELETE` apontando pro host de produção). Leitura (probes, `SELECT`, `ls`) **não** dispara.
- O comando do hook imprime `{"hookSpecificOutput":{"hookEventName":"PreToolUse","additionalContext":"<checklist de pré-voo>"}}`. Mantenha **não-bloqueante** (só lembra); se quiser mais rígido para ações destrutivas, use `permissionDecision:"ask"` (o harness pede aprovação ao dono, mostrando o checklist).

**Cuidados:** (1) prefira **conservador** — lembrar "à toa" é melhor que deixar passar; (2) garanta que **leituras não disparam** (filtre por padrão de comando); (3) gerencie/desligue pelo comando `/hooks`; (4) `settings.json` é **por máquina** — cada ambiente precisa montar o seu (não viaja junto com este doc); (5) teste o comando do hook isolado (pipe um payload de exemplo) antes de confiar — hook que silenciosamente não faz nada é pior que nenhum.

---

## 1. Princípios de engenharia (o coração)

1. **Pesquise antes de construir.** Uma hora lendo a documentação oficial, o GitHub e o que o mercado já resolveu costuma poupar semanas. Antes de escrever um integrador do zero, pergunte: já existe uma API/biblioteca pronta para isso?

2. **Desenhe antes de codar.** Para qualquer fluxo novo, comece por um rascunho — exemplos de uso reais (diálogos, entradas/saídas esperadas) e um diagrama. Combine o desenho com quem é dono do resultado **antes** da primeira linha de código. É muito mais barato corrigir um diagrama do que um sistema.

3. **Versione antes de mexer.** Backup/export + commit **antes** de toda sessão de edição. Nunca toque em produção sem ter um caminho de volta claro. "Como eu reverto isso?" deve ter resposta antes da mudança, não depois.

4. **Nada sobe sem teste de regressão.** Mudança só vai para produção depois de uma bateria de testes passar de forma estável (idealmente repetível, várias vezes verde). Todo bug real que você corrige vira um caso de teste permanente — para nunca voltar despercebido.

5. **Teste num ambiente separado primeiro.** Edite e valide em staging (ou cópia/sandbox). Produção só recebe o que já foi promovido depois de testado. Em fase de aprendizado de um sistema novo, fique só no ambiente seguro.

6. **Dado de teste não mora no banco de verdade.** Use marcadores óbvios de teste (prefixos, nomes claramente fictícios) e **limpe tudo ao fim de cada sessão**. Registros de teste esquecidos confundem o sistema e as pessoas por muito tempo.

7. **Lógica de negócio é do código, não do modelo de linguagem.** Deixe o LLM fazer o que ele faz bem — entender intenção, extrair dados, redigir texto. Decisões (o que fazer, quanto cobrar, qual caminho seguir) devem morar em código determinístico: condicionais, máquina de estados, SQL fixa, templates. Erros se acumulam: encadear vários passos probabilísticos derruba a confiabilidade total rápido.

8. **Silêncio também é falha.** O que é crítico precisa avisar quando para de funcionar — alerta em erro, "dead-man switch" em tarefa agendada. O pior cenário é algo quebrado por semanas sem ninguém perceber.

9. **Segurança acima de tudo.** Segredos (token, senha, API key, cookie, dado pessoal) nunca entram em arquivo versionado, prompt, chat, print ou material público — eles vivem em cofre de credencial ou variável de ambiente. Nada de publicar repositório com segredo no histórico; nada de copiar arquivos de credencial entre máquinas. Em material público, evite expor nomes/dados internos — use termos institucionais. Achou um segredo exposto? Pare tudo e avise na hora.

10. **Meça o DEPOIS, não só o antes.** *(adicionado 2026-06-08)* As regras 1-9 garantem que nada **quebrou**; nenhuma delas garante que algo **melhorou**. Toda mudança de comportamento (prompt, fluxo, régua, copy) deve ter uma **métrica de sucesso definida ANTES** ("essa mudança melhora X") **e verificada DEPOIS** com dado real de produção (taxa de conversão, tempo de resposta, erros por dia). Sem isso, avalia-se mudança "no olho" — e o olho aprova o que parece bom, não o que funciona. Se o sistema já registra eventos, a métrica costuma ser uma consulta simples; o que falta é o hábito de defini-la e olhá-la.

---

## 2. Disciplina de execução (o dia a dia)

- **Plano de ação visível e aprovado antes de executar.** Apresente o plano onde a pessoa consegue ler e responder, não escondido num popup. Trabalhe em **ondas** com critério de aceite explícito para cada uma — "esta onda está pronta quando X".
- **Diagnostique antes de consertar.** Reproduza o bug, ache a causa raiz com **evidência** (um log, uma execução, uma linha do banco), e só então mude. Nunca conserte "no chute" — um palpite que parece funcionar mascara o problema real.
- **Confirme que a escrita aplicou de verdade.** Depois de salvar/atualizar, leia de volta e confira. Não confie que "deu certo" porque a chamada retornou 200.
- **Valide o resultado real, não um flag de sucesso.** "sucesso: true" não significa que funcionou — significa que a chamada não deu erro. Cheque o efeito concreto (o dado chegou? o número bate? o boleto baixou?). Já tivemos automação que respondia "sucesso" e não fazia nada.
- **Teste com o caso real, não com um exemplo inventado.** Um payload/entrada "magro" que você montou na mão passa por caminhos que o dado real não passa. Capture e use a entrada de verdade — é a diferença entre "passou no meu teste" e "funciona".
- **Relate com honestidade.** Teste que falhou é "falhou", não "quase passou". Pulou uma etapa? Diga. Confiança fingida custa caro depois.
- **Avise antes de violar uma boa prática.** Se for preciso quebrar uma destas (pressa, exceção real), diga explicitamente "vou abrir mão de X por causa de Y" — vigilância nos dois sentidos.

---

## 3. Padrões de UX em mensageria (quando aplicável)

Decisões que funcionam bem para conversas automatizadas (WhatsApp e similares):

- **Confirmação = botões** (poucos, rótulo curto; o detalhe completo vai no corpo da mensagem, porque rótulo de botão costuma ter limite de caracteres).
- **Escolha entre muitas opções = lista** com rótulos curtos e detalhes no corpo.
- **Dê sempre uma saída livre** ao usuário — uma opção tipo "✍️ Outro — me explica o que precisa", para quem não se encaixa nas opções. *(reforçado 2026-10-26, porque continua sendo o erro mais comum em fluxo novo)*
  - **Por quê:** botões e listas cobrem o que quem desenhou previu; o cliente real chega com o caso que ninguém previu. Sem saída, ele digita algo que o fluxo não trata, recebe o mesmo menu de novo e desiste — e isso **não aparece como erro em log nenhum**. Beco sem saída é cliente perdido em silêncio.
  - **Onde:** em **toda** pergunta fechada, não só no menu inicial — confirmação, escolha de horário, lista de serviços, "quer continuar?". Sempre na última posição (3º botão / último item da lista), com o mesmo rótulo em todo o fluxo, para o cliente reconhecer.
  - **Rótulo:** curto, humano e convidativo ("me explica o que precisa"), nunca burocrático ("Outros assuntos", "Nenhuma das anteriores").
  - **A saída precisa levar a algum lugar:** "Outro" é um ramo explícito no desenho do fluxo (princípio 2), não um botão decorativo. O mínimo: ouvir o texto livre → classificar a intenção (LLM só classifica — princípio 7) → rotear para o ramo certo; se não classificar com confiança, **encaminhar para humano** e avisar o cliente que alguém vai responder. Nunca repetir o mesmo menu nem responder "opção inválida".
  - **Texto livre fora do menu é saída livre implícita.** Cliente que ignora os botões e escreve está usando a saída, só que sem apertar o botão. Trate exatamente igual ao "Outro".
  - **Na bateria de regressão** (princípio 4), cada menu tem dois casos permanentes: "cliente escolhe Outro" e "cliente digita texto fora das opções". Se um dos dois cai no mesmo menu de novo, o teste falhou.
- **Nunca peça de novo um dado que a pessoa já deu** — leia o que você tem antes de perguntar.
- **Vários dados de uma vez:** um por linha, com marcador.
- **Datas no formato local consistente** (ex: DD/MM/AAAA). Tom humano e natural, nunca robótico.
- **Em relatórios, cada métrica em sua própria linha** — listas inline com vírgulas viram parede de texto.

---

## 4. Armadilhas de ferramentas (documente as suas)

Toda ferramenta tem comportamentos que só se aprende apanhando. A boa prática genérica é: **quando descobrir uma armadilha, anote-a num lugar que a próxima sessão vai ler.** Abaixo, exemplos reais que ilustram os tipos de pegadinha a vigiar — úteis mesmo fora do contexto original:

- **Cache de runtime depois de salvar.** Alguns sistemas salvam a mudança no banco mas continuam executando a versão antiga em memória. Sintoma traiçoeiro: você edita, a leitura confirma a edição, e o comportamento não muda. Saiba como forçar o reload (recarregar/reativar) e confirme que pegou.
- **Operações que "mesclam" vs "substituem".** Saiba se um passo sobrescreve o objeto inteiro ou só os campos que você mandou — ler o estado anterior explicitamente evita perder dados.
- **Resultado vazio que mata a cadeia em silêncio.** Em pipelines, um passo que não retorna nada pode interromper tudo sem erro visível. Garanta que passos críticos sempre emitam algo e continuem.
- **Texto livre como parâmetro.** Conteúdo do usuário (com vírgulas, quebras de linha, aspas) quebra parser de parâmetros e regex ingênuos. Extraia/sanitize o que precisa **antes** de passar adiante; valide com a entrada real, não com texto limpo.
- **Encoding.** Garanta UTF-8 ponta a ponta — acentos quebram em fronteiras de ferramenta (terminais, libs HTTP) de formas silenciosas.
- **Não derrube serviços compartilhados por engano.** Operações de "desligar/religar" via API podem ter efeitos colaterais (perder um endpoint, dropar uma conexão) que a interface gráfica não tem. Quando uma mudança afeta algo que muitos consomem, prefira o caminho mais seguro e teste o impacto isolado primeiro.
- **Dados duplicados entre fontes.** Quando o mesmo fato chega por dois caminhos (ex: um pagamento que aparece no gateway **e** no sistema de baixa), somar as fontes conta em dobro. Para qualquer número que importa, **deduplique por uma chave de negócio** (ex: identidade + período + valor) e tenha uma única consulta canônica — não deixe o número ser improvisado a cada vez.
- **Camadas aditivas de prompt/config são dívida técnica.** Corrigir um prompt/configuração empilhando blocos "este sobrescreve o anterior" funciona no curto prazo, mas depois de várias camadas o documento vira arqueologia: instruções contraditórias convivem, contexto é desperdiçado e ninguém sabe mais o que vale. **Consolide periodicamente** num documento único e limpo — e faça essa consolidação COM uma bateria de regressão pronta, porque achatar camadas é exatamente o tipo de mudança que quebra comportamento em silêncio.

---

- **Monitor/check tem que distinguir "medi e está ruim" de "NÃO CONSEGUI medir".** *(adicionado 2026-08-06)*
  Caso real: o acesso ao roteador caiu por 15 min, a consulta de configuração voltou vazia e o check
  concluiu "regra de firewall AUSENTE" — alarme falso assustador. Todo check que reporta estado a partir
  de uma consulta precisa primeiro validar que a resposta é plausível (parece uma lista de regras? tem
  campos esperados?); se não parecer, o resultado é "falha de coleta", nunca "estado ruim". A falha de
  coleta também deve ficar visível (registrada/alertada) — só não pode se fantasiar de diagnóstico.

- **Quem vigia o vigia: o alerta de "sistema caiu" não pode morar no sistema que cai.** *(adicionado 2026-08-06)*
  Sondas e dead-man switches que rodam DENTRO da plataforma de automação morrem junto com ela — e o
  silêncio parece saúde. A camada final de vigilância precisa viver em infra independente (ex.: um cron
  no banco gerenciado, um serviço externo de heartbeat) checando um efeito observável (última linha
  gravada) e alertando por um canal que também não dependa da plataforma vigiada.

- **Cron "ativo" não é cron "executando" — e leia a expressão antes de diagnosticar.** *(adicionado 2026-08-06)*
  Dois erros num mesmo dia: (1) um agendamento ficou com status ativo e simplesmente parou de disparar
  (sem erro, sem log) — só o DADO gravado prova execução; desativar+reativar re-registra o gatilho.
  (2) No sentido oposto: diagnostiquei "cron parado há 13h" sem ler a expressão — que era `*/20 18-23`
  (só roda à noite); o silêncio era o comportamento correto, e o alerta foi falso. Regra dupla: vigie
  pelo efeito gravado, e calibre o limiar pela CADÊNCIA REAL da expressão (limiar dinâmico quando a
  cadência é condicional).

- **Webhook que não responde vira DUPLICATA do lado de quem chamou.** *(adicionado 2026-08-07)*
  Caso real: um nó de LOG (gravando em colunas que nem existiam) morria em silêncio DEPOIS da ação
  executar e ANTES da resposta do webhook → quem chamou nunca recebeu o OK → re-chamou → cliente
  recebeu a mesma coisa 2×. Regra dupla: (1) NADA entre a ação e a confirmação pode matar a cadeia
  (proteja com "continuar em erro" + "sempre emitir saída"); (2) a resposta/ack do webhook deve rodar
  SEMPRE. Sintoma clássico pra diagnosticar: "a ação executou, mas quem chamou repetiu".

- **Guard anti-duplicata = claim atômico, e FAIL-OPEN em fluxo crítico.** *(adicionado 2026-08-07)*
  O jeito robusto de impedir envio/ação dupla: `INSERT ... WHERE NOT EXISTS (mesma chave na janela
  de N min) RETURNING id` numa tabela de log — a inserção É a reserva do direito de agir (atômica,
  sem corrida). E só SUPRIMA a ação com CERTEZA de duplicata (guard rodou sem erro E não retornou
  linha); se o guard FALHAR, deixe a ação passar — fluxo de dinheiro/atendimento não pode travar
  porque o vigia quebrou.

- **Política não se BUSCA — se INJETA (lição de RAG).** *(adicionado 2026-08-07)*
  Busca (semântica + texto) encontra bem o conteúdo do ASSUNTO ("como emitir 2ª via"). Mas regra de
  negócio, guard-rail e persona quase nunca se parecem com a fala do usuário — e NEGAÇÃO ("NÃO quero
  desconto") derrota qualquer busca textual. Solução estrutural: normas entram SEMPRE no contexto
  (injeção determinística); a busca fica só pro conteúdo topical; e o ESTADO da conversa (máquina
  determinística) vira sinal extra de ranking. Corolário de medição: com base que tem duplicatas,
  meça acerto por HASH do conteúdo, não por id de linha.

- **Full-text "websearch" é AND — todas as palavras precisam casar.** *(adicionado 2026-08-07)*
  "aliás, me manda meu boleto" não acha um trecho que só contém "boleto" (as outras palavras não
  casam). Pra perna de resgate (ex.: última mensagem do usuário), OR-ifique os termos como fallback
  quando o match estrito vier vazio — e só como fallback, porque OR com palavra genérica vira ruído.

- **Teste "não rodou"? Confira gates temporais e execuções em voo ANTES de diagnosticar.** *(2026-08-07)*
  Dois tropeços no mesmo dia: (1) teste de madrugada caiu no ramo "fora do horário comercial" e
  pareceu que a mudança não funcionava; (2) o polling validou uma execução VELHA que tinha os mesmos
  nós — todo poll de teste deve filtrar "id > última execução antes do disparo". Bônus: execução que
  termina EXATAMENTE aos N minutos redondos morreu por TIMEOUT de execução, não por intervenção.

- **Credencial não viaja entre instâncias — e key copiada de lista vem truncada.** *(2026-08-07)*
  Cofres de credencial são criptografados e ilegíveis de volta (por desenho). Pra renovar em outra
  instância, o DONO roda um script com digitação oculta (getpass) que valida a colagem antes de criar:
  detectar mascaramento (`...`/`*`), colagem duplicada e tamanho anômalo — painéis de API mostram a
  key CORTADA na listagem, e é exatamente assim que nasce uma "key inválida" em produção.

- **Teste de staging só vale com o ESTADO DE DADOS de produção.** *(adicionado 2026-08-26)*
  Caso real: fix testado no staging com a tabela de controle VAZIA (1 item = fluxo normal); em
  produção a mesma tabela tinha 23 linhas e um passo que executa "uma vez por item de entrada"
  multiplicou tudo — 8 clientes receberam 23 cópias da mesma cobrança. Agravante: o estado foi
  populado DEPOIS do teste, criando exatamente a condição não testada. Regra dupla: (1) antes de
  promover, pergunte "que estado de dados a produção terá na PRIMEIRA execução?" e rode o teste
  com esse estado; (2) qualquer mudança de estado feita APOS o teste (popular tabela, migrar
  dados) exige RE-testar — o teste antigo não vale mais.

## 5. Economia de tokens (custo de LLM é custo de engenharia) *(adicionado 2026-07-02)*

Todo prompt reenviado, toda camada redundante e todo histórico sem poda é dinheiro saindo em silêncio. Práticas, em ordem de impacto:

1. **Prompt caching primeiro — a maior alavanca (50–90% no contexto repetido).** Regra de ouro: **estável no TOPO, variável no FIM.** Qualquer byte dinâmico no início do prompt (timestamp, nome do cliente, dado da sessão) invalida o cache de tudo que vem depois. System prompt e definições de ferramentas ficam idênticos entre chamadas; o que muda entra depois deles. Ao editar um prompt de produção, pergunte: "isso quebra o prefixo estável?"

2. **Corte redundância, não clareza.** Prompt enxuto ≠ prompt telegráfico. Encurtar instruções removendo artigos e conectivos ("estilo homem das cavernas") economiza centavos e cria ambiguidade — e instrução ambígua em produção custa horas de debug e comportamento errado, muito mais caro que os tokens poupados. O desperdício real está em: camadas sobrepostas ("este bloco sobrescreve o anterior"), exemplos além do necessário e a mesma regra repetida com palavras diferentes. Consolidar isso corta 30–40% sem perder precisão. Estilo telegráfico só para dados estruturados entre sistemas (JSON, tags, logs) — nunca para instruções. **O mesmo vale para o que o operador digita numa sessão de agente**: a mensagem humana é fração mínima do contexto (o grosso é resultado de ferramenta e histórico) — pedido claro que acerta de primeira economiza muito mais que pedido telegráfico que gera retrabalho. Numa sessão interativa, o que corta custo de verdade é: sessão nova para assunto novo (histórico acumulado é o maior item da conta), apontar o trecho em vez de colar o arquivo, modelo barato para tarefa mecânica, e não deixar a sessão esfriar além do TTL do cache.

3. **Janela de histórico com poda.** Conversa longa não entra inteira a cada turno: últimas N mensagens + resumo do resto. Reenviar a conversa completa faz cada turno novo repagar todos os anteriores.

4. **Modelo certo por tarefa.** O spread de preço dentro do portfólio de um mesmo provedor é de 8–23x. Classificação, extração e turno trivial → modelo pequeno; raciocínio multi-passo e precisão crítica → modelo forte. Roteie por complexidade quando o volume justificar a manutenção de dois caminhos.

5. **`max_tokens` definido em toda chamada.** Limite a saída ao necessário; em milhares de chamadas a diferença acumula.

6. **Meça custo por unidade de negócio.** Tokens por conversa, por cliente, por execução — a resposta da API já traz `usage`; grave junto do registro da conversa. Sem isso, otimização é chute (padrão da indústria: a quase totalidade do gasto de IA fica enterrada em contas genéricas que ninguém atribui). Conecta direto com o princípio 10: custo é métrica de "depois".

7. **Batch/assíncrono quando a resposta não é urgente.** APIs em lote costumam custar metade do preço para análise em massa, relatórios e reprocessamento.

---

## 6. Como uma nova sessão começa bem

1. Leia este arquivo inteiro (boas práticas) e qualquer guia específico do projeto.
2. Entenda o estado atual antes de propor mudança — o que já existe, o que está em produção, o que está quebrado.
3. **Cheque se a infraestrutura da disciplina existe NESTE projeto** *(adicionado 2026-06-08)*: há staging? bateria de regressão? backup/export versionado? alerta de erro e dead-man switch? Uma metodologia construída para um projeto **não vale automaticamente para o próximo** — cada projeto novo precisa herdar os mecanismos, não só as regras. Se algum mecanismo não existe, **criá-lo é prioridade zero antes de mudanças de comportamento**: regra sem trava é violada na primeira sessão longa.
4. Apresente um plano em ondas com critério de aceite, e só execute depois de combinado.
5. Faça backup/versão antes de tocar em qualquer coisa — e **declare o PRÉ-VOO (seção 0) antes de cada mudança, inclusive ao criar/editar** (não só no deploy).
6. Trabalhe no ambiente seguro, valide com casos reais, confirme o resultado de verdade, limpe os dados de teste.
7. Ao fim, **verifique a métrica de sucesso** definida antes da mudança (princípio 10) — e documente o que aprendeu, inclusive as armadilhas, para a próxima sessão começar mais esperta que esta.

---

## 7. Regressão eficiente — como provar que a bateria está verde *(adicionado 2026-12-01)*

O princípio 4 diz "bateria estável, várias vezes verde". O que ele protege é a **variância do LLM**: um verde pode ser sorte. Repetir 3× uma bateria inteira, em série, e só olhar no fim, cumpre a letra e perde o espírito — é lento, caro, e o vermelho aparece quando é caro consertar. Esta seção diz **como** provar, por situação. O princípio não muda; o método sim.

### 7.1 Classifique cada caso uma vez (dado, não código)
- **`det` (determinístico):** a asserção lê saída produzida por **código** — trilho, template fixo, regex, SQL, máquina de estados, mecânica de espera. Sem LLM na cadeia entre a entrada e o que se verifica. Código não tem variância: **1× basta**.
- **`llm`:** há um LLM em qualquer ponto da cadeia decisiva (redige o texto verificado, emite a tag que escolhe a rota, extrai o campo que o código valida). **Repete N× (3 por padrão).**
- Regras de desempate: na dúvida, `llm`. Caso que **já flakou alguma vez vira `llm` pra sempre**. A classificação mora num arquivo de dados ao lado dos casos (ex.: `bateria_casos.json`), com `areas` (que parte do sistema o caso cobre) e `nota`.
- Casos com **efeito global** (cron de follow-up, consulta que lê o estado de outro caso) ficam numa **cauda serial** e rodam depois do pool, na ordem declarada.

### 7.2 Rode em paralelo — com as 3 condições
Casos independentes rodam ao mesmo tempo (pool de 6-8). Só é válido se: (1) cada caso usa **seu próprio identificador de teste** (número, e-mail, id) e nunca o de outro; (2) cada identificador é **limpo antes de cada rodada** por um mecanismo que só aceita identificadores de teste (guard duplo: no gateway e no banco); (3) nada compartilhado fora do próprio identificador — o que compartilha vai pra cauda serial. **Prova de equivalência obrigatória** ao adotar: a mesma bateria em paralelo tem de reproduzir o resultado da serial (medido em 01/12 no Tenant Zero: serial 1h40 → paralela ≈17 min com pool de 8 (6× mais rápido), 65/65 depois de corrigir a semente do caso 9 que a limpeza apagava — achado pela própria prova, mesmo resultado).

### 7.3 Qual prova em cada situação
| Situação | O que rodar | Quantas vezes | Verde quando | Fail-fast |
|---|---|---|---|---|
| **Construindo** (mexi num nó/prompt/SQL) | só os casos das `areas` tocadas + os `det` da vizinhança | 1× | todos passam | **sim** — para no 1º vermelho, conserta com evidência, repete só esses |
| **Fechando um bloco/onda** | `llm` da bateria toda + `det` | `llm` 3× · `det` 1× | `det` 1/1 e `llm` 3/3 | **não** — precisa ver todos pra separar flake de bug |
| **Antes de promover** | bateria completa | 1× no estado final do staging | 100% | não |
| **Canário em produção** | 1 conversa real controlada + sondas | 1× | efeito concreto no banco e no canal (não "200 OK") | — |
| **Hotfix urgente** | casos das `areas` tocadas + os `det` todos | 1× | 100% | sim |
| **Só mudou prompt do LLM** | `llm` das `areas` tocadas | 3× | 3/3 | não |
| **Só mudou código/SQL** | `det` + `llm` das `areas` tocadas | `det` 1× · `llm` 1× | 100% | sim |

### 7.4 Veredicto em 3 cores (e o que fazer em cada uma)
- **VERDE** — critério da linha acima atendido. Pode seguir.
- **AMARELO** — algum `llm` passou **em parte** (ex.: 2/3). É **flake ou bug intermitente**: abra a execução que falhou, leia a evidência (resposta, estado no banco, tag emitida) e decida: (a) a lógica estava certa e o texto variou → endurecer **a asserção** (checar semântica, não string) ou **o prompt**, registrar; (b) a lógica errou às vezes → bug, conserta. **Nunca "rodar até ficar verde"** sem evidência — isso só mede sorte.
- **VERMELHO** — qualquer `det` falhou, ou algum `llm` 0/N. Bug. Diagnóstico com evidência antes de mexer (seção 2).

### 7.5 O que NÃO vale
- Repetir uma rodada que falhou sem ler por quê.
- Reclassificar um caso de `llm` pra `det` pra ele parar de incomodar.
- Pular a prova completa 1× antes de promover porque "os blocos passaram".
- Deixar dado de teste no banco entre rodadas: caso de "primeiro contato" falha por estado sujo, não por bug — e você vai caçar um fantasma.

---

*Este guia é um companheiro genérico de boas práticas. Um projeto pode ter, além dele, regras específicas próprias (ambientes, nomes, ferramentas, convenções) que detalham como estes princípios se aplicam ali.*
