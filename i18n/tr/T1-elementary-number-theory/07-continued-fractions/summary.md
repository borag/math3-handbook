---
title: Özet
source: content/T1-elementary-number-theory/07-continued-fractions/summary.md
source_hash: "9c120630"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $a$ ve $b$ üzerinde Öklid algoritması, $a/b = [a_0; a_1, \dots, a_n]$ açılımını verir (@alg:cfr-expand). Bir sayı ancak ve ancak açılımı sonlu ise rasyoneldir ve her rasyonel sayının tam olarak iki açılımı vardır (@prop:cfr-rational-finite).
- $p_n/q_n$ yakınsayanları $p_n = a_n p_{n-1} + p_{n-2}$, $q_n = a_n q_{n-1} + q_{n-2}$ bağıntısını izler (@thm:cfr-recurrence). $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$ özdeşliği (@prop:cfr-determinant), Bézout özdeşliğini ve $ax - by = c$ denkleminin çözümlerini verir.
- İrrasyonel $x$ için açılım sonsuzdur, yakınsayanlar $x$'in iki yanında sırayla yer alır (@prop:cfr-alternating) ve $1/(q_n(q_n + q_{n+1})) < |x - p_n/q_n| < 1/(q_n q_{n+1})$ olur (@thm:cfr-error).
- Yakınsayanlar $x$'in en iyi yaklaşımlarıdır (@thm:cfr-best-approximation). $|x - p/q| < 1/(2q^2)$ koşulunu sağlayan her kesir bir yakınsayandır (@thm:cfr-legendre-criterion) ve $|x - p/q| < 1/(c q^2)$ koşulunda en iyi sabit $\sqrt 5$'tir (@prop:cfr-hurwitz). Paydası sınırlı olan en yakın kesir bir yakınsayan ya da bir ara kesirdir (@alg:cfr-best).
- $x$'in açılımı ancak ve ancak $x$ bir karesel irrasyonel ise periyodiktir (@prop:cfr-euler-periodic, @thm:cfr-lagrange-periodic), ancak ve ancak $x$ indirgenmiş ise saf periyodiktir (@prop:cfr-galois). Böylece $\sqrt d = [a_0; \overline{a_1, \dots, a_{k-1}, 2a_0}]$ olur ve $2a_0$'dan önceki kısım bir palindromdur. Bu açılım @prop:cfr-sqrt-algorithm ile tam sayılarla hesaplanır.
- $e$ sayısının açılımında $1, 2k, 1$ örüntüsü vardır. $\pi$ sayısının açılımında bilinen bir örüntü yoktur. Hemen hemen bütün sayıların kısmi bölümleri Gauss-Kuzmin yasasını izler (@prop:cfr-gauss-kuzmin).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[a_0; a_1, \dots, a_n]$ | $a_0 + 1/(a_1 + 1/(\dots + 1/a_n))$ sürekli kesri | @sec:cfr-finite |
| $x_k$ | $x$'in $k$. tam bölümü; $x = [a_0; a_1, \dots, a_{k-1}, x_k]$ | @sec:cfr-finite |
| $p_n/q_n$ | bir sürekli kesrin en sade biçimdeki $n$. yakınsayanı | @sec:cfr-convergents |
| $x'$ | $x = (P + \sqrt d)/Q$ karesel irrasyonelinin $(P - \sqrt d)/Q$ eşleniği | @sec:cfr-periodic |
| $\overline{a_m, \dots, a_{m+k-1}}$ | periyodik bir sürekli kesrin periyodu | @sec:cfr-periodic |
