# *A árvore dos cantos* (mi_trans_cantos) — revisão de fechamento

**Estado em 5 ago. 2026:** dezoito emendas aplicadas e **staged** (só os `.tex`;
o commit é do Luan). Compila igual ao `HEAD` — 88 pp, zero `Missing character`,
os mesmos 16 overfull/underfull.

**Este livro versiona `LIVRO.pdf` e os auxiliares.** Depois de commitar os
`.tex`, rodar `make` e commitar os derivados num segundo commit.

A emenda mais consequente é tipográfica e **se via no impresso**: um parágrafo
inteiro do texto yanomami saía em itálico por causa de uma chave que não fechava.

---

## 1. Emendas aplicadas (staged)

### As que se viam na página

| # | Onde | O quê |
|---|------|-------|
| 1.1 | `TEXTO.tex:134-136` | **chave de itálico que não fechava.** O `\textit{` da primeira onomatopeia (`Ãë, ãë, ãë…`) só era fechado três linhas adiante, depois de "ihirupɨ pata e rë kui:". Resultado: as duas atribuições ("--- amoa e hi kupɨɨ harema") e a linha de narrativa saíam **todas em itálico**. Conferido na p. 21 do PDF, antes e depois. A versão em português da mesma passagem (l. 39-44) só italiciza a onomatopeia |
| 1.2 | `TEXTO.tex:1355` | mesmo defeito, menor: `\textit{Xiriririri! E mato hërɨɨ tëhë, … pë nɨɨ e waheprarioma.}` engolia a frase inteira. O paralelo em português (l. 1099) só italiciza o "Xiriririri" |
| 1.3 | `TEXTO.tex:255` | "Fez o filho de Naɨyawë**se** tornar papagaio" → "de Naɨyawë **se** tornar". Espaço comido, no português |
| 1.4 | `TEXTO.tex:238` | "arrancou a menina do seu **recluso**" → "**da sua reclusão**". *Recluso* é a pessoa; a l. 226 já dizia "arrancou da reclusão" |

### Espaços e pontuação

| # | Onde | O quê |
|---|------|-------|
| 1.5 | `TEXTO.tex:696` | "sem problema**!---** disse Onça" → "problema! --- disse" |
| 1.6 | `TEXTO.tex:758` | "ha ayaowei**---** ɨra e kuma" → "ayaowei --- ɨra" |
| 1.7 | `TEXTO.tex:747` | "**oponɨɨra** nakɨ tɨkema" → "oponɨ ɨra". A mesma sequência aparece separada na linha anterior |
| 1.8 | `TEXTO.tex:878` | "ha**,ɨ**ranɨ" → "ha, ɨranɨ" |
| 1.9 | `TEXTO.tex:896` | "tikëkonowei**,ɨ̃**hɨ" → "tikëkonowei, ɨ̃hɨ" |
| 1.10 | `TEXTO.tex:234` | `\footnote{ Segundo Lizot` → `\footnote{Segundo` (espaço solto abrindo a nota) |
| 1.11 | `TEXTO.tex:1455` | `\textit{napë.}` → `\textit{napë}.` |
| 1.12 | `TEXTO.tex:504` | "Não ficam **em baixo**. Ficaram em cima." → "**embaixo**" |
| 1.13 | `TEXTO.tex:949` | "lá **em baixo**, bem longe" → "lá **embaixo**" |
| 1.14 | `TEXTO.tex:452` | apagado o comentário interno `%onde?` |

### Compartilhadas com os outros yanomami

| # | Onde | O quê |
|---|------|-------|
| 1.15 | `FEITO.tex:44` | "*Diccionario **enciclopedico***" → "***enciclopédico***" |
| 1.16 | `FEITO.tex:54` | "de uso dos **y**anomami" → "dos **Y**anomami" |
| 1.17 | `PRETAS.tex:3` | "e **o** \\textsc{isa}" → "e **pelo** \\textsc{isa}" |

### Ficha catalográfica

| # | Onde | O quê |
|---|------|-------|
| 1.18 | `2-creditos.tex:34, 42, 43` | `\textsc{ii.}` e `\textsc{iii.}` → ponto **fora** do versalete, como nos outros oito livros (14 × 6 na coleção); `\textsc{ii.} Ballester` ganhou o `\,`; e "**Índice** para catálogo sistemático" → "**Índices**", como em oito dos dez |

---

## 2. Decisões pendentes

### 2a. "Jalouaca" (`TEXTO.tex:447, 448, 455, 468, 499, 507`)

O nome do grupo que convidou as Cobras aparece em português como **Jalouaca** —
grafia que não se parece com nenhuma outra da coleção e que traz o dígrafo `ou`,
francês. No yanomami correspondente o nome é **Ixarowëteri** (l. 567, 568, 573,
586). Não é variação de grafia: são duas palavras diferentes para o mesmo grupo.
Suspeito de empréstimo não transcrito de alguma fonte francesa ou espanhola
(Lizot?). Pergunta para a Anne Ballester — é a mais importante deste livro depois
das duas do itálico.

### 2b. Quantos irmãos, e quem é o mais velho (`TEXTO.tex:408-422`)

- l. 408: "Foram lá longe com as Cobras, **Wataperariwë** e Jiboia, **o irmão
  mais velho**";
- l. 418-420: "**Watawatariwë** e Jiboia moravam com seu grupo. Jiboia era o
  **irmão do meio**. Watawatariwë era o caçula";
- l. 421: "Os dois irmãos mais velhos eram esses: Jiboia e **Sucuriju, que
  nasceu primeiro**".

Jiboia é "o mais velho" na l. 408 e "o do meio" na l. 419. E o par
Wataperariwë/Watawatariwë aparece nas duas línguas (yanomami l. 522 e 534), o
que sugere dois personagens, não uma grafia oscilante. A contagem "eram três"
(l. 421) fecha; a hierarquia não.

### 2c. Grafia yanomami — divergências internas

Não mexi em nenhuma, pela mesma razão dos outros livros.

| onde | uma forma | a outra |
|---|---|---|
| `TEXTO.tex:108` | "Yãrusi" e "**Yarusi**" na mesma linha | — |
| `TEXTO.tex:1509` | "tapramar**nɨ**" | "tapramar**ɨ**nɨ" é a forma do sufixo no resto do corpus; esta é a única ocorrência sem o `ɨ` em toda a coleção |
| `TEXTO.tex:311, 309` | "Motuxi" | "Motuxiwëteri" |
| `TEXTO.tex:1177, 1192, 1205` | "Horemariwë", "Horemaritawë", "Horemari" | — |
| `TEXTO.tex:462` × `:492` | "maraxar**i**" | "maraxa" (podem ser coisas distintas) |

### 2d. `TEXTO.tex:1564` — "**Ele** fez o bambu *sunama* … aparecerem"

"Ele" não tem antecedente: o parágrafo vinha falando dos Yanomami no plural e
dos cabelos. O yanomami correspondente (l. 1586) não nomeia agente nenhum
("Sunamau he kɨ rë pëtamarenowei"). Ou se nomeia quem é, ou a frase vira
impessoal.

### 2e. Menor — a capitular sem espaço

`TEXTO.tex:677` traz `\letra{É}{}um tatu!` e o `mi_trans_noite` traz
`\letra{O}{} tatu`, com espaço. **Medi:** o espaço empurra o texto 3,3 pt para a
direita, então as duas formas não saem iguais. Na coleção são **sete sem espaço
e três com** (`noite` l. 583 e 957, `atanasio` l. 1392). Conferi na página e
nenhuma das duas parece defeito — a `findent=2mm` da `\lettrine` já dá o
respiro. É afinação de diagramação, para a Ana Laura decidir; não toquei.

### 2f. Menores

- `PRETAS.tex:1` — a quarta capa fala do "surgimento **da cobra**"; o capítulo se
  chama "O surgimento **das cobras**".
- `TEXTO.tex:1536` — "sofriam com esse **tipo de ferramentas**".
- `TEXTO.tex:1300, 1326, 1338, 1368` — `\textit{Hɨ̃ɨ! }` com o espaço **dentro**
  da chave. Invisível, mas é fácil de uniformizar quando alguém mexer nessas
  linhas.
- `TEXTO.tex:1302, 1314` — "Xiri!" e "Weo! Weo!" **sem** itálico no lado
  yanomami; no português (l. 1040 e 1052) vão em itálico.

---

## 3. Falsos alarmes — não "corrija"

- **`TEXTO.tex:803` — `\textsc{seguida}`.** Parece intruso, é **desenho**.
  Renderizei a p. 49: a capitular leva as primeiras palavras em versalete
  (`\lettrine` põe o segundo argumento em versalete), e como "Em" tem duas
  letras o versalete foi estendido à palavra seguinte: "E<sub>M SEGUIDA</sub>,
  segue a história…". É o único `\textsc` do arquivo justamente por isso.
- **`\letra{É}{}um tatu!`** — renderizado, sai "É um tatu!" com o respiro certo.
  Ver 2e: a questão é de 3,3 pt, não de palavra colada.
- **"Assim que é" (`TEXTO.tex:1486`)** — a mesma forma de "Assim que foi" do
  noite e do terra. Confirma que é tique do tradutor, não erro de digitação.
- **"dois moços wakusitari --- dois não, um só moço"** (l. 12) — autocorreção da
  narrativa oral, de propósito.
- **ISBN 978-65-89705-69-7** — dígito verificador confere; "3.\\,ed." bate com a
  folha de rosto.
