# IA_REPORT.md

## 1. Identificação

- **Nome completo:** Laís Carlos Rodrigues
- **Matrícula:** 681

---

## 2. Histórico de Prompts

### Modelo utilizado: Gemini Hydrogen

---

### Prompt 1

**Pergunta enviada à IA:**

> Na regra `troca`, por que `produz(C1, Produto)` tem que vir antes de `\+ produz(C2, Produto)`? O que acontece se eu inverter a ordem?

```prolog
% ==========================================
% RELATÓRIO 15 - BANCO DE DADOS: ROTAS COMERCIAIS DE VALDORIA
% ==========================================

% Fatos: Reino de cada cidade (cidade, reino)
reino(solaris, aurelia).
reino(vila_rio, aurelia).
reino(porto_azul, aurelia).
reino(pinhal, norvia).
reino(forte_cinza, norvia).
reino(gelo_alto, norvia).
reino(coral, sulmar).
reino(areia_dourada, sulmar).
reino(brasa, kragh).
reino(rocha_negra, kragh).

% Fatos: Alianças entre reinos (reinoA, reinoB) - valem nos DOIS sentidos
alianca(aurelia, norvia).
alianca(sulmar, aurelia).

% Fatos: Rotas de mão única (origem, destino, meio) - meio: estrada, rio ou mar
rota(solaris, vila_rio, estrada).
rota(solaris, pinhal, estrada).
rota(vila_rio, porto_azul, rio).
rota(vila_rio, pinhal, rio).
rota(pinhal, forte_cinza, estrada).
rota(pinhal, rocha_negra, estrada).
rota(forte_cinza, gelo_alto, estrada).
rota(porto_azul, coral, mar).
rota(porto_azul, areia_dourada, mar).
rota(coral, areia_dourada, mar).
rota(areia_dourada, brasa, estrada).
rota(brasa, rocha_negra, estrada).
rota(gelo_alto, rocha_negra, rio).

% Fatos: Cidades sitiadas (cidade) - ninguém entra nem passa por elas
sitiada(pinhal).
sitiada(coral).

% Fatos: Produção de cada cidade (cidade, produto)
produz(solaris, tecido).
produz(solaris, vinho).
produz(vila_rio, trigo).
produz(vila_rio, peixe).
produz(porto_azul, peixe).
produz(porto_azul, sal).
produz(pinhal, madeira).
produz(pinhal, ferro).
produz(forte_cinza, ferro).
produz(gelo_alto, pele).
produz(coral, perola).
produz(coral, peixe).
produz(areia_dourada, especiaria).
produz(areia_dourada, sal).
produz(brasa, carvao).
produz(rocha_negra, ferro).
produz(rocha_negra, carvao).

% Fatos: Cidade-base de cada mercador (mercador, cidade)
base(lia, solaris).
base(oren, forte_cinza).
base(tavi, coral).
base(bruk, rocha_negra).
base(mira, porto_azul).
base(sael, areia_dourada).
base(ivo, gelo_alto).
base(dara, brasa).

% Fatos: Licenças de comércio (mercador, reino)
licenca(lia, aurelia).
licenca(oren, aurelia).
licenca(oren, norvia).
licenca(tavi, aurelia).
licenca(bruk, aurelia).
licenca(mira, sulmar).
licenca(sael, aurelia).
licenca(ivo, norvia).
licenca(dara, aurelia).

% Fatos: Mercadores banidos (mercador)
banido(sael).

% Regra 1:
aliado(R1, R2) :-
    alianca(R1, R2) ; alianca(R2, R1).

mercador_apto(Mercador, Reino) :-
    licenca(Mercador, Reino),
    base(Mercador, Cidade),
    reino(Cidade, ReinoBase),
    ( ReinoBase = Reino ; aliado(ReinoBase, Reino) ),
    \+ banido(Mercador).

% ?- mercador_apto(Mercador, aurelia).


% Regra 2:
troca(C1, C2) :-
    ( rota(C1, C2, _) ; rota(C2, C1, _) ),
    reino(C1, ReinoC1),
    reino(C2, ReinoC2),
    ReinoC1 \= ReinoC2,
    produz(C1, Produto),
    \+ produz(C2, Produto).

% ?- troca(rocha_negra, C2).


% Regra 3:
por_meio(Origem, Destino, Meio) :-
    rota(Origem, Destino, Meio).

por_meio(Origem, Destino, Meio) :-
    rota(Origem, Z, Meio),
    por_meio(Z, Destino, Meio).

% ?- por_meio(solaris, Destino, estrada).


% Regra 4:
rota_segura(Origem, Destino) :-
    rota(Origem, Destino, _),
    \+ sitiada(Destino).

rota_segura(Origem, Destino) :-
    rota(Origem, Z, _),
    \+ sitiada(Z),
    rota_segura(Z, Destino).

% ?- rota_segura(solaris, Destino).
% ?- rota_segura(solaris, forte_cinza).
```

**Resposta obtida:**

Em Prolog, isso acontece por causa da **negação por falha** (`\+`) e do conceito de **variável instanciada vs. não instanciada**.

**Por que `produz(C1, Produto)` precisa vir primeiro**

O operador `\+` não funciona como um "não lógico" clássico — ele significa "não é possível provar que isso é verdade" e **nunca atribui valores a variáveis livres**, apenas testa valores que já existem.

Mantendo a ordem original: `produz(C1, Produto)` encontra um produto específico e instancia `Produto` (por exemplo, `Produto = ferro`). Em seguida, `\+ produz(C2, Produto)` testa com esse valor concreto: "Não é possível provar que `C2` produz `ferro`?". Como `Produto` já tem um valor fixo, o Prolog consegue verificar exatamente se aquele item falta em `C2`.

**O que acontece se você inverter a ordem**

Se `\+ produz(C2, Produto)` vier antes, no momento em que o Prolog chegar nessa linha `Produto` ainda será uma variável livre. O Prolog interpretará a condição como: "Não é possível provar que `C2` produz **alguma coisa**?". Como todas as cidades do banco produzem pelo menos um item, o Prolog facilmente prova que `produz(C2, Produto)` é verdadeiro. Como o objetivo interno teve sucesso, a negação `\+` **sempre falhará** — e a regra `troca` retornará `false` para absolutamente qualquer par de cidades.

**Resumo da regra de ouro**

Sempre garanta que todas as variáveis dentro de um `\+` já tenham sido instanciadas por objetivos positivos anteriores. Esse é um problema clássico chamado de *floundering* (negação não segura).

---

### Prompt 2

**Pergunta enviada à IA:**

> Rodei `rota_segura(solaris, forte_cinza)` e deu `false`, mas existe uma rota de Solaris até Forte Cinza passando por Pinhal. O programa está errado?

**Resposta obtida:**

Não, o programa está **correto**! O resultado `false` acontece exatamente porque a regra está respeitando a restrição das cidades sitiadas.

O único caminho de `solaris` até `forte_cinza` no banco de fatos é `solaris → pinhal → forte_cinza`. Quando você consulta `rota_segura(solaris, forte_cinza)`, o Prolog tenta a cláusula recursiva:

```prolog
rota_segura(Origem, Destino) :-
    rota(Origem, Z, _),    % Encontra rota(solaris, pinhal, estrada) -> Z = pinhal
    \+ sitiada(Z),         % Testa \+ sitiada(pinhal) -> FALHA!
    rota_segura(Z, Destino).
```

Como `pinhal` está na lista de `sitiada`, a condição `\+ sitiada(pinhal)` falha. Sem nenhum outro caminho no mapa que contorne `pinhal` para chegar em `forte_cinza`, o Prolog esgota as possibilidades e retorna `false`.

A lógica da regra funcionou perfeitamente: a rota existe fisicamente no mapa, mas não é uma rota **segura**.

---

### Prompt 3

**Pergunta enviada à IA:**

> Rodei `rota_segura(solaris, forte_cinza)` e deu `false`, mas existe uma rota de Solaris até Forte Cinza passando por Pinhal. O programa está errado?

**Resposta obtida:**

Não, o programa está **correto**! O resultado `false` acontece exatamente porque a regra está respeitando a restrição das cidades sitiadas.

O único caminho de `solaris` até `forte_cinza` no banco de fatos é `solaris → pinhal → forte_cinza`. Quando você consulta `rota_segura(solaris, forte_cinza)`, o Prolog tenta a cláusula recursiva:

```prolog
rota_segura(Origem, Destino) :-
    rota(Origem, Z, _),    % Encontra rota(solaris, pinhal, estrada) -> Z = pinhal
    \+ sitiada(Z),         % Testa \+ sitiada(pinhal) -> FALHA!
    rota_segura(Z, Destino).
```

Como `pinhal` está na lista de `sitiada`, a condição `\+ sitiada(pinhal)` falha. Sem nenhum outro caminho no mapa que contorne `pinhal` para chegar em `forte_cinza`, o Prolog esgota as possibilidades e retorna `false`.

A lógica da regra funcionou perfeitamente: a rota existe fisicamente no mapa, mas não é uma rota **segura**.

---

## 3. Relatório de Aprendizado

### Como a resposta me ajudou (ou falhou em me ajudar) na solução do problema:

As respostas foram diretas e esclarecedoras. A primeira explicou o conceito de *floundering* de forma prática, mostrando exatamente o que acontece quando uma variável está livre dentro do `\+`. A segunda (e terceira) foi um bom lembrete de que nem sempre o `false` indica um bug, que às vezes é exatamente o comportamento esperado.

### De que forma ela solucionou a minha dúvida:

No Prompt 1, entendi que `\+` não descobre valores, ele apenas testa algo que já está preenchido. Se `Produto` estiver livre quando o `\+` for avaliado, o Prolog interpreta como "essa cidade produz alguma coisa?" e, como todas as cidades produzem algo, a negação sempre falha. Nos Prompts 2 e 3, a IA mostrou o passo a passo do backtracking e confirmou que `false` era a resposta correta, já que `pinhal` está sitiada e bloqueia o único caminho disponível.

### O que aprendi com aquele retorno para aplicar em problemas futuros:

Aprendi que toda variável usada dentro de `\+` precisa estar instanciada por um fato positivo antes. Também aprendi a não assumir automaticamente que um `false` indica erro, ele pode significar que a regra está funcionando conforme esperado. Vale sempre reler os requisitos do problema antes de concluir que o código está errado.