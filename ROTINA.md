# Rotina diária do Radar da Reforma Tributária

Instruções para a verificação automática que roda todo dia às 7h (horário de Brasília).
O painel público é o `index.html` deste repositório, servido pelo GitHub Pages.

## Onde ficam os dados

Todo o conteúdo do painel está no bloco JSON entre `<!--DADOS-INICIO-->` e `<!--DADOS-FIM-->`
do `index.html` (`<script type="application/json" id="dados">`). **Altere apenas esse bloco.**
Não mexa no HTML, no CSS nem no JavaScript.

Estrutura:

- `painel`: `ultimaVerificacao` (ISO com `-03:00`), `novidadesHoje` (número), `resumo` (texto, `\n` para quebras), `historico` (lista de `{data, novidades, obs}`).
- `atualizacoes`: novidades. Campos: `id`, `data` (data da publicação, AAAA-MM-DD), `registradoEm` (data de hoje), `categoria`, `orgao`, `titulo`, `texto`, `ato` (opcional), `fonte`, `url`, `fonteOficial` (true/false).
  Itens da carga inicial têm `"inicial": true`; **itens novos não levam esse campo** (é o que faz aparecer a etiqueta "Novo").
  Categorias em uso: Receita Federal, CGIBS, Documentos fiscais, Simples Nacional, Legislação, TCU, STF, Congresso, Cadastros, Transporte e combustíveis, Transporte de passageiros. Crie outra só se nenhuma servir.
- `temas`: situação por tema. Campos: `id`, `tema`, `status` (`definido`, `tramitacao`, `pendente`, `implantacao`, `andamento`), `situacao`, `fontes` (lista de `{nome, url}`), `ordem`, `atualizadoEm`.
- `cronograma`: `id`, `data`, `evento`, `curto` (até ~50 caracteres, aparece em "Próximos prazos"), `fonte`, `url`, `fonteOficial`.
- `normas`: `id`, `ato`, `data`, `ementa`, `situacao`, `url`, `obs` (opcional).
- `segmentos`: lista dos segmentos do menu lateral (`geral`, `transporte`, `passageiros`). Não altere sem pedido da Dani.
- `glossario`: `{termo, explicacao}`. Acrescente um termo quando uma sigla nova aparecer nas novidades.
- `diesel`: dados do simulador (preço médio do diesel S10 por estado, ANP; crédito de PIS/Cofins de 9,25%; CBS de R$ 0,3515/litro).
- `guias`: cartões explicativos fixos (ex.: subcontratação no transporte). Campos: `id`, `segmentos`, `ordem`, `titulo`, `tom` (`ok`, `atencao`, `info`, `risco`), `resumo`, `detalhe`, `fontes`.

## Linguagem do painel (público: empresários)

**Público-alvo: todos os clientes do escritório**, empresários de qualquer setor (comércio, indústria, serviços, produtor rural, transporte). Não são contadores. O painel cobre **a reforma tributária como um todo** na "Visão geral" (segmento `geral`) e tem segmentos específicos com aprofundamento (hoje: transporte de cargas e transporte de passageiros, onde está boa parte da carteira).
- Todo assunto geral da reforma entra no segmento `geral`: cadastros, CNPJ, regime regular, Simples Nacional, documentos fiscais, split payment, alíquotas, prazos, obrigações, regulamentos.
- Quando um assunto geral também afetar transportadoras de um jeito específico, inclua também o segmento correspondente e diga o efeito para elas.
- Assuntos só de transporte (diesel, CT-e, TAC, BP-e, ônibus) ficam nos segmentos de transporte.

**Nunca escreva no painel nada sobre o próprio painel**: mudanças de layout, ajustes, novos recursos, testes, rotina, falhas de sites ou de verificação. Isso não interessa ao cliente. Essas informações vão só no `obs` do `historico`, que não aparece para o cliente.

Cada novidade e cada tema têm duas camadas:

1. **Balão (linguagem simples)** — campos `chamada` e `simples`, obrigatórios em todo item novo de `atualizacoes` e em todo tema novo ou alterado:
   - `chamada`: frase curta e direta, até ~70 caracteres, dizendo o que muda para a empresa (ex.: "Diesel: CBS de R$ 0,3515 por litro a partir de 2027").
   - `simples`: 1 a 3 frases curtas, sem juridiquês e sem número de artigo. Explique as siglas (ex.: "Comitê Gestor do IBS, o órgão dos estados e municípios"). Diga para quem vale e a partir de quando. Pode sugerir uma ação prática (ex.: "confira com o fornecedor do seu sistema").
   - Sem opinião, previsão ou exagero. Os números e datas têm de bater com a fonte oficial.
2. **Detalhe (fonte oficial)** — campos `titulo`, `texto`, `ato`, `fonte`, `url`: continuam reproduzindo a publicação oficial, com trechos literais. É o que aparece quando o cliente clica em "Ler mais".

Também obrigatório em todo item novo de `atualizacoes`, `temas` e `cronograma`: `segmentos`, lista com `"geral"`, `"transporte"` e/ou `"passageiros"`.
- `"transporte"` (cargas): combustíveis, diesel, frete, CT-e, MDF-e, TAC, ANTT, subcontratação, Imposto Seletivo sobre veículos de carga.
- `"passageiros"`: ônibus urbano, metropolitano, intermunicipal e interestadual, fretamento e turismo, BP-e (bilhete de passagem eletrônico), transporte ferroviário, hidroviário e aéreo regional de passageiros, Imposto Seletivo sobre ônibus, regime específico da LC 214/2025 (arts. 157 e 284 a 287), diesel e combustíveis.
- `"geral"`: o que vale para empresas em geral.
Pode usar mais de um.

O `resumo` do painel também é em linguagem simples, para empresários em geral: até 3 parágrafos curtos, o primeiro com o que entrou hoje (assuntos gerais e de transporte), o último com o principal prazo ou ponto de atenção. Nada sobre o painel, a rotina ou sites que não abriram.

## Preço do diesel (toda segunda e terça-feira)

Às segundas e terças, confira se a ANP publicou uma semana nova em https://www.gov.br/anp/pt-br/assuntos/precos-e-defesa-da-concorrencia/precos/levantamento-de-precos-de-combustiveis-ultimas-semanas-pesquisadas (primeiro link "Preços médios semanais: Brasil, regiões, estados e municípios"). Se a semana for mais nova que `diesel.semana`, baixe a planilha, leia a aba ESTADOS (produto "OLEO DIESEL S10", coluna de preço médio de revenda) e a aba BRASIL, e atualize `diesel.estados` (por sigla da UF, 2 casas decimais), `diesel.brasil` e `diesel.semana` ("dd/mm/aaaa a dd/mm/aaaa"). Se não conseguir baixar, mantenha os valores e registre no histórico.

## Guias fixos

- Se sair o ato conjunto do Ministério da Fazenda e do Comitê Gestor com o percentual do crédito presumido do transportador autônomo (LC 214/2025, art. 169, § 4º), atualize o guia `sub-tac` com o percentual e o link oficial, e registre a novidade.
- Dispensa de CNPJ do transportador autônomo e do produtor rural (01/01/2027 a 31/12/2028): o ato conjunto RFB/CGIBS foi aprovado em 10/11/2026, mas ainda não tinha número nem publicação no DOU. Quando for publicado, atualize a novidade `2026-11-12-cgibs-dispensa-cnpj-tac-produtor` (campo `ato`, link oficial e texto) e o guia `sub-tac`, e registre como novidade.
- Se mudar a CBS por litro do diesel, atualize `diesel.cbsPorLitro`, `diesel.cbsFonte` e `diesel.cbsUrl`.

## Canais a consultar

1. Receita Federal · Reforma Tributária do Consumo – últimas notícias: https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/programas-e-atividades/reforma-tributaria-do-consumo/ultimas-noticias
2. Comitê Gestor do IBS: https://cgibs.gov.br (notícias e https://cgibs.gov.br/regulamentos)
3. Diário Oficial da União: https://www.in.gov.br (atos sobre IBS, CBS, Imposto Seletivo, CGIBS, LC 214/2025)
4. Ministério da Fazenda: https://www.gov.br/fazenda/pt-br
5. Agência Senado: https://www12.senado.leg.br/noticias
6. Agência Câmara: https://www.camara.leg.br/noticias
7. TCU · Notícias: https://portal.tcu.gov.br/imprensa/noticias
8. Portal Nacional da NF-e (notas técnicas): https://www.nfe.fazenda.gov.br/portal
9. Portal do Simples Nacional: https://www8.receita.fazenda.gov.br/SimplesNacional/
10. NFS-e Nacional: https://www.gov.br/nfse
11. Agência Gov: https://agenciagov.ebc.com.br

12. Portal do CT-e (notas técnicas de CT-e, MDF-e e BP-e): https://www.cte.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=Y0nErnoZpsg%3D
13. Receita Federal · Normas (portarias, instruções normativas e atos): https://normas.receita.fazenda.gov.br
15. ANP · Preços de combustíveis (ver seção "Preço do diesel")
16. Receita Federal · página principal da Reforma Tributária do Consumo (legislação, perguntas e respostas, cronogramas, documentos técnicos): https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/reforma-tributaria-do-consumo
14. Planalto · LC 214/2025 compilada: https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp214compilado.htm
17. STF · Notícias: https://noticias.stf.jus.br (ações e julgamentos sobre a EC 132/2023, a LC 214/2025, a LC 227/2026, o IBS, a CBS e o Imposto Seletivo; se a página não abrir, WebSearch com `allowed_domains` ["stf.jus.br"] e termos como "reforma tributária", "LC 214", "IBS", "CBS")

**Consulte canal por canal.** Para cada um dos canais acima, faça ao menos uma consulta: WebFetch na página e, se ela não abrir, WebSearch com `allowed_domains` do próprio site (ex.: "CBS IBS" + mês atual). Não encerre a verificação com uma ou duas buscas gerais.
Procure também atos dos últimos 60 dias que ainda não estejam no painel (portarias, portarias conjuntas, resoluções do CGIBS, atos conjuntos, decretos, notas técnicas).
Se um site não abrir, registre no `obs` do histórico quais canais ficaram sem verificação direta e siga com os demais.
**Tente todos os canais em toda verificação**, inclusive o site da Leila Fuchter. Nunca pule um canal porque o histórico diz que ele falhou antes: a rede e os sites mudam.

## Tema fixo: cadastros (vale para todos os clientes)

Em toda verificação, procure especificamente novidades sobre cadastros ligados à reforma:
- CNPJ: inscrição de pessoa física contribuinte, produtor rural e transportador autônomo (e dispensas temporárias), CNPJ alfanumérico, situação cadastral;
- cadastro de contribuintes do IBS e da CBS, inscrições estaduais e municipais no novo modelo, cadastro único/sincronizado entre Receita e Comitê Gestor;
- opção pelo regime regular (Simples Nacional, produtor rural, autônomo, MEI) e prazos de opção;
- Cadastro Imobiliário Brasileiro (CIB) e outros cadastros exigidos pela reforma;
- domicílio tributário eletrônico e acesso aos sistemas (Portal da Reforma, Plataforma CBS, sistemas do Comitê Gestor).
Novidades desse assunto vão na categoria "Cadastros", com `segmentos` incluindo `"geral"` (e os de transporte quando houver efeito específico). Atualize o tema `cadastros` quando houver mudança.

## Tema fixo: transporte e combustíveis

Muitos clientes do escritório são transportadoras. Em toda verificação, procure especificamente:
- alíquotas da CBS e do IBS sobre combustíveis (cobrança ad rem, Portaria MF 3.074/2026 e atualizações), diesel, biodiesel, Imposto Seletivo;
- crédito de CBS/IBS sobre insumos do transporte (combustível, pedágio, pneus, manutenção), crédito presumido na contratação de transportador autônomo (LC 214, art. 169);
- CT-e, CT-eOS, MDF-e e BP-e (notas técnicas, prazos, rejeições);
- transporte coletivo de passageiros e regimes específicos de transporte;
- notícias da ANTT e do Ministério dos Transportes sobre a reforma.
Novidades desse assunto vão na categoria "Transporte e combustíveis", e o tema `transporte-combustiveis` deve ser atualizado quando houver mudança.

## Tema fixo: transporte de passageiros

Há clientes que são empresas de ônibus. Em toda verificação, procure também:
- regras do transporte coletivo de passageiros na LC 214/2025 (isenção do urbano e metropolitano, art. 157; redução de 40% do intermunicipal e interestadual, art. 286) e qualquer regulamentação ou mudança;
- tributação do fretamento e do turismo;
- Imposto Seletivo sobre ônibus e micro-ônibus (MP 1.399/2026, conversão em lei, emendas);
- BP-e (notas técnicas, prazos, rejeições);
- notícias da ANTT, da ANTP, do Ministério dos Transportes e do Marco Legal do Transporte Público ligadas à reforma.
Novidades desse assunto vão na categoria "Transporte de passageiros", com `segmentos` incluindo `"passageiros"`. Atualize o tema `transporte-passageiros` e os guias `pas-*` quando houver mudança.

### Outras fontes de pistas (não oficiais)

Consulte também, em toda verificação, com as mesmas regras de "só pista" da seção da Leila Fuchter abaixo:
- **Fin – Confederação Nacional das Instituições Financeiras**: https://fin.org.br/noticias/ — útil principalmente para split payment e pagamentos ligados à CBS e ao IBS.
- **Jornal Contábil**: https://jornalcontabil.com.br/ — portal de notícias contábeis e tributárias.
Se uma pista dessas fontes não tiver ato ou comunicado oficial correspondente, não publique; anote no `obs` do histórico "Pista não confirmada: <assunto> (<fonte>)". Nunca cite essas fontes no painel nem copie os textos delas.

### Fonte de pistas (não oficial): Leila Fuchter

Leila Fuchter é tributarista especializada em transportadoras de carga. Em toda verificação, consulte o site dela (https://leilafuchter.com.br, incluindo blog e notícias, se houver) e, se possível, busque publicações recentes dela com WebSearch ("Leila Fuchter" + CBS, diesel, CT-e, transportadoras + mês atual). O Instagram dela (@leilafuchter) não abre sem login; não tente.

Use o conteúdo dela **só como pista**:
- Se ela mencionar um ato, prazo, alíquota ou mudança que ainda não esteja no painel, procure o **ato ou comunicado oficial** correspondente e registre o que está escrito nele, com o link oficial e `fonteOficial: true`.
- Se não achar o ato oficial, não inclua nada; anote no `obs` do histórico: "Pista não confirmada: <assunto>".
- **Nunca** cite, copie ou resuma o texto, a opinião ou a análise dela no painel, nem a mencione como fonte. O painel continua só com fontes oficiais.

## O que conta como novidade

- Publicação sobre a reforma tributária do consumo (IBS, CBS, Imposto Seletivo, CGIBS, documentos fiscais, Simples Nacional na reforma, transição) com data **posterior à última verificação**, ou anterior mas que ainda não esteja no painel.
- Antes de incluir, compare com `atualizacoes` por `url`, `titulo` e assunto. Nada de duplicata.
- Só fontes oficiais (gov.br, leg.br, tcu.gov.br, in.gov.br, cgibs.gov.br, planalto.gov.br, stf.jus.br, Agência Gov). Fonte não oficial só quando trouxer ato oficial ainda não localizado; nesse caso `fonteOficial: false` e o campo `ato` diz o que conferir.

## Como escrever

- O painel é lido por clientes. **Nunca cite estimativas, cálculos ou qualquer informação interna do escritório** (por exemplo, a estimativa interna de 9,2% de CBS).
- Se confirmar no texto oficial um item que hoje está com `fonteOficial: false` (ex.: número do ato conjunto RFB/CGIBS do DOU de 31/07/2026), troque pela fonte oficial.
- `texto` com até ~600 caracteres; `resumo` com até ~700.
- Nos campos de detalhe (`titulo`, `texto`, `ato`, `situacao`), reproduza o que está escrito no ato ou comunicado, **sem interpretação, opinião ou previsão**. Trechos literais entre aspas. A linguagem simples fica só em `chamada`, `simples` e `resumo` (ver "Linguagem do painel").
- `titulo`: o título da publicação oficial.
- `texto`: 1 a 3 frases com os pontos objetivos (o que muda, para quem, a partir de quando, número do ato). Pode ficar vazio se a página não trouxer mais que o título.
- Datas no texto no formato dd/mm/aaaa. Valores e percentuais exatamente como na fonte.
- `id`: `AAAA-MM-DD-assunto-curto` (minúsculas, hífens, sem acento).

## Atualizações além das novidades

- Se a novidade mudar a situação de um tema, atualize `situacao`, `status`, `fontes` e `atualizadoEm` do tema. Tema novo só se o assunto for relevante e duradouro.
- Data nova prevista em ato ou comunicado oficial → adicione ao `cronograma`. Se uma data mudar, corrija o item e cite a nova fonte.
- Ato normativo novo e estruturante (lei complementar, decreto, resolução do CGIBS, resolução do Senado sobre alíquota) → adicione a `normas`.
- Não apague itens antigos.

## Quando uma data ou regra mudar (revisão geral obrigatória)

Se uma novidade adiar, antecipar ou alterar uma data, alíquota ou regra, não basta incluir a novidade. Na mesma verificação, revise o painel inteiro:
- `temas` (`simples` e `situacao`), `cronograma`, `guias`, `glossario` e `resumo`: corrija a data ou regra antiga. Prazo futuro que deixou de existir sai do `cronograma`.
- `atualizacoes` antigas: não reescreva a notícia. Preencha o campo `aviso` (1 frase curta, com a informação que vale agora). Ele aparece no balão como "Atualização: ...".
- Textos fixos do HTML, como os do simulador do diesel: você não altera o HTML. Se algum ficou desatualizado, avise no resumo final da execução e no `obs` do histórico.
- Leia a notícia inteira, inclusive perguntas e respostas, e leve para `simples` o que exige ação da empresa e a data mais próxima.
- Confira os prazos dos documentos fiscais em https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/reforma-tributaria-do-consumo/orientacoes-da-reforma-tributaria/cronograma

Situação em 28/12/2026: cobrança da CBS, do IBS e do Imposto Seletivo a partir de 01/03/2027, por acordo homologado pelo relator no STF e ainda sujeito a referendo do Plenário. Procure o resultado do referendo em toda verificação. Se o Plenário não confirmar, faça a revisão geral acima e trate como prioridade do `resumo`.
O comunicado conjunto RFB/CGIBS foi publicado em dois endereços, Ministério da Fazenda (23/12/2026) e Receita Federal (24/12/2026). É a mesma notícia: não inclua de novo.

## Painel

- `ultimaVerificacao`: a hora real de agora em Brasília. Obtenha com `TZ=America/Sao_Paulo date +%Y-%m-%dT%H:%M:%S-03:00` (nunca estime a hora).
- `novidadesHoje`: quantidade de itens com `registradoEm` igual à data de hoje e sem `"inicial": true` (soma as verificações do mesmo dia).
- Se já houve verificação hoje, o `resumo` deve continuar citando o que entrou mais cedo no mesmo dia, acrescentando o que entrou agora.
- `resumo`: em linguagem simples, para empresários em geral. Primeiro parágrafo: o que entrou hoje, em poucas palavras (assuntos gerais e de transporte). Se não houver novidade, mantenha o resumo anterior sobre os assuntos em aberto (não escreva "sem novidades" nem nada sobre a verificação). Depois, em um parágrafo, o principal prazo ou ponto de atenção. Sem opinião. Nunca fale do painel, da rotina ou de sites que não abriram.
- `historico`: acrescente `{"data": "AAAA-MM-DD", "novidades": N, "obs": "..."}` e mantenha só os 60 últimos.

## Gravar e publicar

1. Grave o JSON de volta no bloco, com `ensure_ascii=False`. Garanta que nenhum texto contenha `</` (troque por `<\/`).
2. Valide: extraia o bloco de novo e rode `json.loads`; confira que o arquivo ainda tem `<!--DADOS-FIM-->` e o `<script>` final.
3. `git add index.html && git commit -m "Verificação dd/mm/aaaa: N novidade(s)" && git push origin HEAD:main`.
4. Se não houver novidade, ainda assim atualize `ultimaVerificacao`, `novidadesHoje: 0`, `resumo` e `historico`, e faça o commit (o cliente vê que a verificação rodou).
5. Termine com um resumo de 2 a 4 linhas do que foi incluído.
