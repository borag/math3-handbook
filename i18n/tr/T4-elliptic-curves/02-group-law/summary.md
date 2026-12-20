---
title: Özet
source: content/T4-elliptic-curves/02-group-law/summary.md
source_hash: "bca3ecee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Weierstrass biçiminde tekil olmayan bir kübiğin noktaları, sonsuzdaki $O$ noktasıyla birlikte, bir değişmeli grup $E(K)$ oluşturur ve $P + Q$, $P * Q$ noktasının yansımasıdır (@def:glaw-group, @thm:glaw-group-law). $y^2 = x^3 + 1$ eğrisinde bu grup $\mathbb{Z}/6\mathbb{Z}$'dir (@prop:glaw-e1-z6).
- Eğim $\lambda$, kısa biçimde $x_3 = \lambda^2 - x_1 - x_2$ ve $y_3 = \lambda(x_1 - x_3) - y_1$ eşitliklerini verir (@eq:glaw-short-add, @prop:glaw-formulas, @alg:glaw-add).
- Birleşme özelliği Cayley-Bacharach teoremine dayanır: iki kübiğin kesiştiği dokuz noktadan sekizinden geçen bir kübik dokuzuncudan da geçer (@thm:glaw-cayley-bacharach).
- Bir Weierstrass denkleminin $b_i$, $c_4$, $c_6$ nicelikleri ve $1728\Delta = c_4^3 - c_6^2$ eşitliğini sağlayan bir diskriminantı vardır. Denklem ancak ve ancak $\Delta \neq 0$ ise tekil değildir (@def:glaw-discriminant, @thm:glaw-nonsingular-delta, @alg:glaw-invariants).
- İzin verilebilir dönüşümler $c_4$'ü $u^{-4}$ ile, $\Delta$'yı $u^{-12}$ ile ölçekler, bu yüzden $j = c_4^3/\Delta$ korunur (@prop:glaw-delta-scale). Cebirsel kapalı bir cisim üzerinde $j$ eğrileri sınıflandırır (@thm:glaw-j-classifies), ama $\mathbb{Q}$ üzerinde burgular birbirinden farklıdır (@ex:glaw-twists-j-zero).
- Rasyonel bir bükümü olan bir kübiğin Weierstrass biçimi vardır (@thm:glaw-cubic-to-weierstrass) ve $u^3 + v^3 = k$ eğrisi $y^2 = x^3 - 432k^2$ eğrisine dönüşür (@prop:glaw-fermat-cubic).
- $E(\mathbb{R})$ grubu bir ya da iki çemberdir (@prop:glaw-real-components), $E(\mathbb{C})$ ise bir simittir. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin 9 noktalı devirli bir grubu vardır (@prop:glaw-f5-cyclic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E(K)$ | $K$ cismi üzerindeki bir eliptik eğrinin, sonsuzdaki noktayla birlikte, noktalarının grubu | @sec:glaw-group |
| $a_1$ | bir Weierstrass denkleminin $a_1, a_2, a_3, a_4, a_6$ katsayıları | @sec:glaw-formulas |
| $b_2$ | bir Weierstrass denkleminin $b_2, b_4, b_6, b_8$ nicelikleri | @sec:glaw-weierstrass |
| $c_4$ | bir Weierstrass denkleminin $c_4, c_6$ nicelikleri | @sec:glaw-weierstrass |
| $\Delta$ | bir Weierstrass denkleminin diskriminantı, $a_1, \dots, a_6$ cinsinden bir polinom | @sec:glaw-weierstrass |
| $j$ | bir Weierstrass denkleminin $c_4^3/\Delta$ ile verilen j-değişmezi | @sec:glaw-j-invariant |
