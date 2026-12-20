---
title: Özet
source: content/A6-modules/08-tensor-algebras/summary.md
source_hash: "86567c7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $T(M) = \bigoplus_k T^k(M)$ tensör cebiri, tensörleri art arda yazarak çarpar (@def:talg-tensor-algebra). $M$'den bir $R$-cebirine giden her doğrusal dönüşüm bu cebire genişler (@thm:talg-universal) ve $T(R^n)$, $R\langle x_1, \dots, x_n \rangle$ serbest cebiridir (@def:talg-free-algebra).
- $S(M)$ simetrik cebiri, $M$'nin elemanlarını değişmeli yapar. $S(R^n) \cong R[x_1, \dots, x_n]$ (@thm:talg-polynomials) ve $S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$ (@ex:talg-sym-z2).
- $\Lambda(M)$ dış cebiri $x \wedge x = 0$ olmasını sağlar. Her değişmeli halka üzerinde $\Lambda^k(R^n)$, $e_S$ tabanıyla $\binom{n}{k}$ rankında serbesttir (@thm:talg-exterior-basis).
- En üst kuvvet, bir halka üzerinde determinantı (@prop:talg-det-top), ek matris özdeşliğini (@prop:talg-adjugate), Cayley-Hamilton teoremini (@thm:talg-cayley-hamilton) ve sonlu üreteçli modüllerin örten endomorfizmalarının bire bir olduğu bilgisini (@prop:talg-surjective-injective) verir.
- Bir sunum matrisinin minörlerinin idealleri olan Fitting idealleri sunuma bağlı değildir (@thm:talg-fitting-invariant) ve $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$ olur (@prop:talg-fitting-annihilator).
- $\operatorname{Cl}(V, q)$ Clifford cebirinde $v^2 = q(v)$ olur (@def:talg-clifford-algebra). Boyutu $2^{\dim V}$'dir (@thm:talg-clifford-dimension) ve $\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{H}$ olur (@prop:talg-clifford-quaternions).
