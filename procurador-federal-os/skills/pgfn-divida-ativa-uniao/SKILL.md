---
name: pgfn-divida-ativa-uniao
description: >-
  A cobrança do crédito da União pela ótica de quem inscreve e executa: a atribuição da PGFN na LC
  73/93 (art. 12, I e II — apurar liquidez e certeza da dívida ativa tributária, inscrever e
  representar privativamente a União na execução), o comando da LEF art. 2º §4º ("A Dívida Ativa da
  União será apurada e inscrita na Procuradoria da Fazenda Nacional"), os seis requisitos do Termo
  de Inscrição (§5º) que a CDA repete (§6º), a janela de emenda ou substituição da certidão até a
  decisão de primeira instância com devolução do prazo de embargos (§8º) e a presunção de certeza e
  liquidez que é relativa (art. 3º, parágrafo único). Fecha com a decisão que antecede o
  ajuizamento — executar, protestar, transacionar ou não cobrar — porque nem todo crédito inscrito
  compensa virar processo. Aciona: "inscrever em dívida ativa da União", "requisitos da CDA",
  "vício na certidão", "posso substituir a CDA?", "vale a pena ajuizar essa inscrição?", "dívida
  ativa federal", "atribuição da PGFN".
---

# pgfn-divida-ativa-uniao — do crédito inscrito à decisão de executar

A execução fiscal da União começa muito antes da petição inicial: começa na inscrição, que é ato de
controle de legalidade, e na decisão de que aquele crédito merece um processo. Esta skill trata das
duas pontas. O rito judicial em si — citação, penhora, embargos, arquivamento — está em
`execucao-fiscal-lef`, que é do chassi e vale igual nas três esferas.

Este produto atende a **União**. Texto verbatim em `context/lef-6830.md` e `context/lc-73-agu.md`;
nada aqui sai de memória.

## Quando esta skill entra

- Antes de inscrever: o crédito reúne liquidez e certeza para virar título?
- Quando o executado ataca a CDA por vício formal e a pergunta é se dá para emendar ou substituir.
- Quando se decide o destino da inscrição: ajuizar, protestar, propor transação ou não cobrar.
- Quando é preciso demonstrar que a matéria é de atribuição da PGFN e não de outro órgão da AGU.

## 1. Quem inscreve e quem executa — a atribuição, com o texto

**LC 73/93, art. 12** (`context/lc-73-agu.md`) — à Procuradoria-Geral da Fazenda Nacional, órgão
administrativamente subordinado ao titular do Ministério da Fazenda, compete especialmente:

- **I** — "apurar a liquidez e certeza da dívida ativa da União de natureza tributária,
  inscrevendo-a para fins de cobrança, amigável ou judicial";
- **II** — "representar privativamente a União, na execução de sua dívida ativa de caráter
  tributário";
- **V** — "representar a União nas causas de natureza fiscal".

O **parágrafo único** fecha o perímetro listando o que são causas de natureza fiscal: tributos de
competência da União e infrações à legislação tributária; empréstimos compulsórios; apreensão de
mercadorias, nacionais ou estrangeiras; decisões de órgãos do contencioso administrativo fiscal;
benefícios e isenções fiscais; créditos e estímulos fiscais à exportação; responsabilidade
tributária de transportadores e agentes marítimos; e incidentes processuais suscitados em ações de
natureza fiscal.

Ler esse parágrafo antes de assumir a causa é o que evita o erro de atribuição — a matéria que não
cabe em nenhum dos oito incisos provavelmente não é da PGFN. O mapa completo dos ramos da AGU está
em `pgu-e-estrutura-da-agu` (trava TV7).

**LEF, art. 2º §4º** (`context/lef-6830.md`), verbatim: "A Dívida Ativa da União será apurada e
inscrita na Procuradoria da Fazenda Nacional." É o dispositivo que casa o rito nacional da LEF com
a atribuição da LC 73.

## 2. A inscrição — o que ela é e o que ela produz

**Art. 2º §3º:** "A inscrição, que se constitui no ato de controle administrativo da legalidade,
será feita pelo órgão competente para apurar a liquidez e certeza do crédito e suspenderá a
prescrição, para todos os efeitos de direito, por 180 dias, ou até a distribuição da execução
fiscal, se esta ocorrer antes de findo aquele prazo."

Duas leituras que o texto impõe:

- **Inscrição é controle de legalidade, não carimbo.** O órgão que inscreve é o mesmo que apura
  liquidez e certeza — inscrever crédito que não passa nesse exame é criar título que o embargante
  derruba.
- **A suspensão de 180 dias está no texto da LEF.** A extensão dessa suspensão ao crédito
  **tributário**, diante das regras de prescrição do CTN, é discussão que este anexo não resolve →
  `[VERIFICAR]` antes de contar prazo com base nela em peça.

**Art. 2º §1º:** qualquer valor cuja cobrança seja atribuída por lei ao ente é dívida ativa —
tributária ou não. **§2º:** a dívida abrange atualização monetária, juros e multa de mora e demais
encargos previstos em lei ou contrato.

## 3. Os requisitos — os seis do Termo, que a CDA repete

**Art. 2º §5º** — o Termo de Inscrição de Dívida Ativa deverá conter:

| # | Requisito |
|---|---|
| I | nome do devedor, dos corresponsáveis e, sempre que conhecido, o domicílio ou residência de um e de outros |
| II | valor originário da dívida, o termo inicial e a forma de calcular os juros de mora e demais encargos |
| III | origem, natureza e fundamento legal ou contratual da dívida |
| IV | indicação, se for o caso, de estar a dívida sujeita a atualização monetária, com o fundamento legal e o termo inicial do cálculo |
| V | data e número da inscrição no Registro de Dívida Ativa |
| VI | número do processo administrativo ou do auto de infração, se neles estiver apurado o valor |

**§6º:** "A Certidão de Dívida Ativa conterá os mesmos elementos do Termo de Inscrição e será
autenticada pela autoridade competente." **§7º:** ambos podem ser preparados e numerados por
processo manual, mecânico ou eletrônico.

Os seis incisos são a checklist real da certidão. O inciso **III** é o que mais derruba CDA na
prática, porque "origem, natureza e fundamento legal" não se satisfaz com a menção genérica ao
tributo — e o **VI** é o que liga a certidão ao processo administrativo que a originou, sem o qual
o executado alega cerceamento.

## 4. A presunção é relativa — e a certidão é emendável

**Art. 3º:** "A Dívida Ativa regularmente inscrita goza da presunção de certeza e liquidez."
**Parágrafo único:** "A presunção a que se refere este artigo é relativa e pode ser ilidida por
prova inequívoca, a cargo do executado ou de terceiro, a quem aproveite."

Duas consequências para quem executa: o ônus de desconstituir é do executado, e a presunção só
protege a inscrição **regular** — vício nos requisitos do §5º devolve a discussão para o campo em
que o ente tem de provar.

**Art. 2º §8º — a janela:** "Até a decisão de primeira instância, a Certidão de Dívida Ativa poderá
ser emendada ou substituída, assegurada ao executado a devolução do prazo para embargos."

| Momento | Cabe emenda/substituição? | Efeito |
|---|---|---|
| Antes da decisão de primeira instância | **Sim** | Devolve ao executado o prazo para embargos |
| Depois da decisão de primeira instância | **Não**, pelo texto do §8º | O vício se discute como está |

A janela existe para vício **formal** da certidão. Alteração que troque o sujeito passivo ou o
fundamento do lançamento não é emenda — é outro título. A hipótese de redirecionamento por sucessão
sem alterar a CDA (Tema 1.049) está em `redirecionamento-socios`, no chassi.

## 5. A petição inicial — o que a LEF exige, e só

**Art. 6º:** a inicial indicará apenas **I** o juiz a quem é dirigida, **II** o pedido e **III** o
requerimento para a citação. **§1º:** é instruída com a CDA, "que dela fará parte integrante, como
se estivesse transcrita". **§2º:** inicial e CDA podem constituir um único documento, inclusive por
processo eletrônico. **§3º:** a produção de provas pela Fazenda independe de requerimento na
inicial. **§4º:** o valor da causa é o da dívida constante da certidão, com os encargos legais.

Inicial de execução fiscal não é petição de conhecimento: o título já está pronto. O rito a partir
do despacho do art. 7º corre em `execucao-fiscal-lef`.

## 6. Ajuizar, protestar, transacionar — ou não cobrar

Inscrição não obriga ajuizamento. A decisão vem antes, e o produto a trata como decisão econômica e
institucional, não como automatismo:

| Situação | Caminho | Onde está |
|---|---|---|
| Crédito de valor baixo diante do custo de cobrança | Não ajuizar / extinguir — Tema 1184/STF, custo mínimo ≈ **R$ 9.277,00**, **52,3%** das execuções pendentes abaixo de R$ 10.000 | `triagem-baixo-valor` (chassi) |
| Crédito íntegro, devedor com bens localizáveis | Ajuizar | `execucao-fiscal-lef` |
| Cobrança antes do processo | Protesto da CDA | `protesto-e-cobranca-extrajudicial` (chassi) |
| Devedor sem capacidade de quitar à vista, crédito de recuperação difícil | Transação | `transacao-tributaria-federal` |
| Execução parada há anos sem citação/constrição efetiva | Medir o prazo antes de insistir — Temas 566-571/STJ | `prescricao-intercorrente` (chassi) |

Ajuizar abaixo do custo de cobrança trabalha contra a eficiência do próprio órgão — é por isso que
a triagem é de primeira camada nesta família, não acessório.

## Travas desta skill

- **P1 — esfera.** Aqui só entra crédito da **União**. Tributo estadual ou municipal não aparece
  neste produto: matéria de Estado vai para `procurador-estadual-os`, de Município para
  `procurador-municipal-os`. A LEF é rito nacional (art. 1º) — o rito é comum, o crédito não.
- **P2 — nada sem lastro.** Todo dispositivo citado está em `context/lef-6830.md` ou
  `context/lc-73-agu.md`. Portaria da PGFN, valor de alçada de ajuizamento e prazo de inscrição não
  estão nos anexos → `[VERIFICAR]`, nunca de memória.
- **P7 — prazo próprio.** A LEF fixa prazos próprios (5 dias do art. 8º, 30 dias dos arts. 16 e 17).
  Nenhuma afirmação de prazo em dobro neste rito sem a checagem do CPC 183 §2º em
  `prerrogativas-processuais`.
- **P4 — conformidade.** A minuta aqui é estudo. Conferência da certidão nos autos, protocolo e
  responsabilidade pelo conteúdo são do procurador, indelegáveis (Portaria Normativa AGU nº
  226/2026 — `context/governanca-ia-procuradorias.md`).

**Próximo passo:** rito judicial → `execucao-fiscal-lef`. Quem responde além do devedor →
`redirecionamento-socios`. Crédito discutido no administrativo antes da inscrição →
`carf-contencioso-administrativo`. Toda entrega fecha por `suprema-corte-fazendaria`.
