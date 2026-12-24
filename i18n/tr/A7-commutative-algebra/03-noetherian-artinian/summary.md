---
title: "Özet"
source: content/A7-commutative-algebra/03-noetherian-artinian/summary.md
source_hash: "1a3beceb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Noether halkalarının bölüm halkaları, yerelleştirmeleri, sonlu üreteçli cebirleri ve sonlu çarpımları Noether halkasıdır (@prop:nart-stability). Bir Noether halkasında Noether tümevarımı, bir özelliği bütün idealler için bir tek adımdan ispatlar (@prop:nart-noetherian-induction).
- Bir Noether halkasında $\operatorname{rad}(I)$'nın bir kuvveti $I$'nın içindedir ve nilradikal nilpotenttir (@prop:nart-radical-power). Bu, $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ içinde geçersizdir.
- Cohen teoremi: asalları sonlu üreteçli olan bir halka Noether halkasıdır (@thm:nart-cohen). Asalları esas olan bir halka esas ideal halkasıdır (@prop:nart-principal-primes).
- Bir Artin halkasında her asal maksimaldir (@prop:nart-primes-maximal), sonlu sayıda maksimal ideal vardır (@prop:nart-finite-maximal) ve bunların kesişimi olan nilradikal nilpotenttir (@cor:nart-artinian-radical).
- Maksimal ideallerin bir çarpımı $0$ ise halka ancak ve ancak Artin halkası ise Noether halkasıdır ve o zaman sonlu uzunlukludur (@lem:nart-chain-length).
- Akizuki teoremi: bir halka ancak ve ancak Noether halkası ise ve her asalı maksimal ise Artin halkasıdır (@thm:nart-akizuki).
- Bir Artin halkası, sonlu sayıdaki maksimal ideallerinde yerelleştirmelerinin çarpımıdır ve yerel halkalara bu ayrılış biriciktir (@thm:nart-structure). $r$ maksimal ideallerin sayısı olmak üzere $2^r$ idempotenti vardır.
- Bir $(A, \mathfrak{m}, k)$ yerel Artin halkası için $\mathfrak{m}^n = 0$ ve $\ell(A) = \sum_i \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1}$ olur (@prop:nart-local-length).
- Bir $k$ cismi üzerindeki sonlu bir cebir için $\dim_k A = \sum_i \ell(A_{\mathfrak{m}_i}) [A/\mathfrak{m}_i : k]$ olur (@prop:nart-finite-algebra).
- Bir Noether halkası ancak ve ancak spektrumu sonlu ve ayrık ise Artin halkasıdır (@cor:nart-discrete).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ell(M)$ | bir $M$ modülünün uzunluğu, bir bileşim serisinin uzunluğu | @sec:nart-akizuki |
| $(P : a)$ | $xa$ çarpımı $P$ içinde olan $x$ elemanlarının ideali | @sec:nart-cohen |
| $(A, \mathfrak{m}, k)$ | maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k$ olan bir $A$ yerel halkası | @sec:nart-local |
