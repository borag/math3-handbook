---
title: Özet
source: content/F5-computability/13-hilberts-tenth-problem/summary.md
source_hash: "668470c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Diofant kümesi, tam sayı katsayılı bir polinom denkleminin $\mathbb{N}$ içinde çözümü olduğu parametrelerin kümesidir. Bu tür kümeler $\vee$, $\wedge$ ve $\exists$ altında kapalıdır (@def:mrdp-diophantine, @prop:mrdp-closure, @fig:mrdp-examples).
- Diofant kümeleri h.s. kümelerdir ve MRDP teoremi bunun karşıtını verir. Bu yüzden Hilbert'in onuncu problemini çözen bir algoritma yoktur; evrensel bir denklem ve asal sayılar için bir polinom vardır (@thm:mrdp-ce, @thm:mrdp-mrdp, @thm:mrdp-tenth, @prop:mrdp-primes).
- $x^2 - (a^2 - 1) y^2 = 1$ denkleminin çözümleri Pell dizileridir. Bu dizilerin denklikleri ve aşağı inme lemması, kalanlardan bir indisi geri kazandırır (@def:mrdp-pell-sequence, @thm:mrdp-pell-solutions, @prop:mrdp-congruences, @prop:mrdp-step-down).
- $y = y_k(a)$ ve $m = n^k$ Diofant bağıntılarıdır. Binom katsayıları, faktöriyeller, çarpımlar ve $\preceq$ de öyledir (@thm:mrdp-exponential, @prop:mrdp-binomial).
- Çin kalan teoremi, sınırlı bir $\forall$ niceleyicisini tek bir sayıya sığdırır (@thm:mrdp-bounded, @cor:mrdp-bounded).
- MRDP teoreminin iki ispatı vardır: sınırlı formüller üzerinde tümevarımla ve bir yazmaç makinesi çalışmasının basamaklarıyla (@prop:mrdp-register, @alg:mrdp-arithmetize).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x_n(a)$, $y_n(a)$ | Pell dizileri, $x_n + y_n \sqrt{a^2 - 1} = (a + \sqrt{a^2 - 1})^n$ | @sec:mrdp-pell |
| $a \preceq b$ | $a$'nın ikilik tabandaki her $1$ basamağı $b$'nin de bir $1$ basamağıdır | @sec:mrdp-exponential |
