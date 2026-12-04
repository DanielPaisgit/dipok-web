# Poker de Dados — Regras do Jogo / Game Rules

> Bem-vindo ao Poker de Dados! Divirta-se a jogar este clássico jogo português.
> Esta página contém primeiro uma referência rápida, e depois as regras completas.

> 📌 No fim desta página encontra um [**Resumo Visual**](#resumo) de todas as regras.

---

## Referência Rápida

| | |
|---|---|
| **Jogadores** | 2 a 4 |
| **Dados** | 5 dados com faces: A · K · Q · J · 10 · 9 |
| **Turno** | Até 3 lançamentos |
| **Objectivo** | Maior pontuação total quando o jogo termina |
| **Fim do jogo** | Quando 6 das 7 linhas não-poker estão fechadas |

**Faces (hierarquia decrescente):**

| Face | Nome |
|---|---|
| A | Ás |
| K | Rei |
| Q | Dama |
| J | Valete |
| 10 | Dez |
| 9 | Noves (joker) |

<!-- FACE_LEGEND -->

O **9 (Noves)** é um joker: conta 1 ponto para qualquer figura em que o jogador esteja a jogar.

> **Nota:** Não há naipes — o jogo baseia-se apenas nas faces dos dados.

---

## Regras Completas

### 1. Estrutura do Turno

Um turno consiste em **até 3 lançamentos**. Em cada lançamento, o jogador pode:

- **Segurar dados** — seleccionar dados para manter e relançar os restantes no próximo lançamento.
- **Marcar pontos** — inscrever o resultado numa linha elegível e recolher todos os 5 dados para o próximo lançamento.
- **Passar** — avançar para o próximo lançamento sem marcar nem segurar.

> **Nota:** No início de cada turno, lanças os 5 dados — automaticamente, ou com o botão «Lançar» se tiveres o *primeiro lançamento manual* activo. Este é o primeiro lançamento.

Se no fim das 3 lançamentos o jogador **não tiver marcado pontos nenhuns**, perde a vez (sem penalização).

Pode-se marcar em **linhas diferentes** ao longo do mesmo turno (ex: marcar Ases no lançamento 1 e Reis no lançamento 2), e também **na mesma linha em lançamentos diferentes** dentro do mesmo turno (cada marcação vai para a coluna seguinte disponível).

---

### 2. Tabela de Pontuação

A tabela de cada jogador tem **8 linhas**:

| # | Linha | Tipo |
|---|---|---|
| 1 | Ases (A) | Figura |
| 2 | Reis (K) | Figura |
| 3 | Damas (Q) | Figura |
| 4 | Valetes (J) | Figura |
| 5 | Dez (10) | Figura |
| 6 | Sequências | Especial |
| 7 | Fullens | Especial |
| 8 | Poker | Especial |

**Aspecto da tabela antes de qualquer entrada:**

| Linha | ≥7 | ≥6 | ≥6 | ≥8 | ≥8 |
|---|:---:|:---:|:---:|:---:|:---:|
| A (×6) | | | | | |
| K (×5) | | | | | |
| Q (×4) | | | | | |
| J (×3) | | | | | |
| 10 (×2) | | | | | |
| Sequências | | | | | |
| Fullens | | | | | |
| Poker | | | | | |

---

### 3. Linhas de Figura (A, K, Q, J, 10)

#### Cálculo de pontos

Ao marcar para uma figura, conta-se:

```
pontos = (nº de dados com a figura × 2) + (nº de 9s × 1)
```

Exemplos (a marcar para Damas):

**[Q, Q, Q, 9, K]** → 3×2 + 1×1 = **7 pts**
<!-- DICE: Q,Q,Q,9,K -->

**[Q, 9, 9, 9, A]** → 1×2 + 3×1 = **5 pts**
<!-- DICE: Q,9,9,9,A -->

**[Q, Q, Q, Q, 9]** → 4×2 + 1×1 = **9 pts**
<!-- DICE: Q,Q,Q,Q,9 -->

#### Colunas e mínimos

Cada linha de figura tem **5 colunas** que têm de ser preenchidas da esquerda para a direita:

| Coluna | Nome | Mínimo |
|---|---|---|
| 1ª | Abrir | **≥ 7** |
| 2ª | — | **≥ 6** |
| 3ª | — | **≥ 6** |
| 4ª | — | **≥ 8** |
| 5ª | Fechar | **≥ 8** |

Se os pontos do lançamento não atingirem o mínimo da coluna seguinte, **não é possível marcar** nessa linha.

#### Fechar uma linha

Uma linha fica **fechada** quando um jogador preenche as 5 colunas. Ninguém mais pode marcar nessa linha depois disso — todos ficam com os pontos que tinham registados até então.

#### Multiplicadores (aplicados ao total final da linha)

| Linha | Multiplicador |
|---|---|
| Ases (A) | × 6 |
| Reis (K) | × 5 |
| Damas (Q) | × 4 |
| Valetes (J) | × 3 |
| Dez (10) | × 2 |

**Bónus de fecho sem abertura:** Se o fechador fechar uma linha sem que algum jogador a tenha aberto, a pontuação de **todos os jogadores que a abriram** (incluindo o fechador) **duplica**. Esta regra aplica-se também às linhas de Sequências e Fullens (o Poker não conta).

Exemplo (Ases, ×6):

| Jogador | Colunas | Cálculo | Total |
|---|---|---|---|
| Ana (fechou) | 7 · 8 · 9 · 8 · 9 = 41 | 41 × 6 × 2 | **492** |
| Bruno (abriu) | 7 · 8 = 15 | 15 × 6 × 2 | **180** |
| Carla (nunca abriu) | — | 0 | **0** |

---

### 4. Regra "De Mão"

Uma combinação é **"de mão"** quando é conseguida num lançamento em que **todos os 5 dados foram lançados** (sem dados segurados). Isto pode acontecer em qualquer um dos 3 lançamentos:
- Sempre no 1º lançamento.
- No 2º ou 3º sempre que relanças os 5 dados sem segurar nenhum — quer tenhas marcado pontos no lançamento anterior (recolheste todos os dados), quer tenhas simplesmente optado por relançar tudo.

Quando se verifica "de mão", a pontuação das combinações especiais **duplica**.

---

### 5. Combinações Especiais

#### 5.1 Sequências

Uma sequência é um conjunto específico de 5 faces diferentes (a ordem dos dados não importa):

| Sequência | Faces | Pontos | De mão |
|---|---|---|---|
| Mínima | K · Q · J · 10 · 9 | 15 | **30** |
| Máxima | A · K · Q · J · 10 | 30 | **60** |

Sequência mínima:
<!-- DICE: K,Q,J,10,9 -->

Sequência máxima:
<!-- DICE: A,K,Q,J,10 -->

Registam-se na linha de **Sequências**.

#### 5.2 Fullen (Full House)

Qualquer combinação de **3 de uma face + 2 de outra face** (incluindo 9s).

Exemplo: **[A, A, A, K, K]** (3 Ases + 2 Reis)
<!-- DICE: A,A,A,K,K -->

Outros exemplos: [Q, Q, 9, 9, 9], [J, J, J, 10, 10]

| Pontos | De mão |
|---|---|
| 15 | **30** |

Registam-se na linha de **Fullens** (o total é a soma de todos os fullens inscritos).

#### 5.3 Cinco Iguais

Cinco dados com a mesma face (excluindo 9s):

Exemplo: **[K, K, K, K, K]**
<!-- DICE: K,K,K,K,K -->

| Pontos | De mão |
|---|---|
| 20 | **40** |

Inscreve-se na **coluna seguinte da figura correspondente**.
Também conta como Fullen (o jogador pode optar por registar na linha de fullens).

#### 5.4 Cinco 9s (Noves)

Cinco dados com face 9:

Exemplo: **[9, 9, 9, 9, 9]**
<!-- DICE: 9,9,9,9,9 -->

| Pontos | De mão |
|---|---|
| 30 | **60** |

Pode ser inscrito na coluna seguinte de **qualquer linha de figura** (à escolha do jogador).

#### 5.5 Poker (4 de uma face — apenas de mão)

**Só conta se for de mão** (nenhum dado segurado no lançamento). Quatro dados com a mesma face (incluindo 9s — quatro 9s é um poker válido):

| Tipo | Condição | Pontos |
|---|---|---|
| Poker | 4 iguais de mão | **100** |
| Poker Real | 4 Ases + 1 Rei de mão | **200** |

Poker — **[K, K, K, K, Q]**:
<!-- DICE: K,K,K,K,Q -->

Poker Real — **[A, A, A, A, K]**:
<!-- DICE: A,A,A,A,K -->

Registam-se na linha de **Poker**. Esta linha nunca "fecha" e não conta para o fim do jogo.

---

### 6. Modo Acumulação

O modo acumulação é activado **automaticamente** quando, ao marcar numa linha de figura, **todos os 5 dados** mostram a figura alvo ou 9.

Exemplo (a jogar para Damas — todos contam): **[Q, Q, Q, 9, 9]**
<!-- DICE: Q,Q,Q,9,9 -->

**Mecânica:**
1. O jogador marca o lançamento corrente — esse valor torna-se o **acumulado**.
2. Pode **continuar** (relançar todos os 5 dados) e adicionar ao acumulado.
3. Se após um relançamento nem todos os dados correspondem, pode **segurar dados** e relançar os restantes.
4. A qualquer momento pode **finalizar** — o acumulado é registado na coluna (se atingir o mínimo).
5. **Passar** durante acumulação finaliza automaticamente.

**Limitações:**
- Em modo acumulação não é possível marcar noutras linhas.
- Combinações especiais detectadas durante acumulação são ignoradas.
- A regra "de mão" não se aplica em acumulação.

---

### 7. Fim do Jogo e Vencedor

O jogo termina quando **6 das 7 linhas não-poker** estão fechadas. Contam para o fim: as 5 linhas de figura + Sequências + Fullens. O **Poker não conta** para o fim do jogo.

A pontuação final de cada jogador é:

```
Total = (soma das 5 linhas de figura × multiplicadores) + Sequências + Fullens + Poker
```

Vence o jogador com a **maior pontuação total**.

#### 7.1 Jogo por pontos (opcional)

No ecrã inicial podes ativar **Jogo por pontos** e escolher um alvo entre **450 e 1200 pontos** (por omissão 700). É uma partida mais rápida:

- Quando, no fim de um turno, algum jogador tiver **atingido o alvo**, a ronda **completa-se**: jogam os restantes jogadores dessa ronda, até ao último. Assim todos terminam com o **mesmo número de turnos**.
- No fim dessa ronda vence quem tiver a **maior pontuação total** — não necessariamente quem chegou primeiro ao alvo.
- Em caso de **empate**, joga-se uma ronda extra só entre os empatados, até haver vencedor.
- Se o jogo terminar pela regra normal (6 das 7 linhas fechadas) antes de alguém chegar ao alvo, termina normalmente.
---

### 8. Resumo Visual

```
┌─────────────────────────────────────────────────────────────┐
│  TURNO: 3 lançamentos                                       │
│                                                             │
│  Lançamento → Segurar dados?                                │
│              └─ Sim → próximo lançamento (mantém dados)     │
│              └─ Não  → Marcar numa linha elegível           │
│                        (recolhe todos, conta como de mão)   │
│                      → Passar (sem pontos, sem segurar)     │
│                                                             │
│  Após 3 lançamentos → perde a vez                           │
└─────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│  LINHAS DE FIGURA: 5 colunas, preenchidas da esq. p/ dir.  │
│  Min: ≥7 · ≥6 · ≥6 · ≥8 · ≥8                               │
│  Total final × multiplicador (×2 se fechou sem abertura)   │
└────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│  ESPECIAIS (somam, não multiplicam)          │
│  Seq mínima: 15 / de mão: 30                 │
│  Seq máxima: 30 / de mão: 60                 │
│  Fullen:     15 / de mão: 30                 │
│  5 iguais:   20 / de mão: 40                 │
│  5 noves:    30 / de mão: 60                 │
│  Poker:     100 / Royal:  200 (só de mão)    │
└──────────────────────────────────────────────┘
```

---

*Poker de Dados v1.0 — Baseado no Poker de Dados tradicional português.*

