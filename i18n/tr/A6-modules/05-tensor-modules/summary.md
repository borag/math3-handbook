---
title: Özet
source: content/A6-modules/05-tensor-modules/summary.md
source_hash: "94f52150"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $M$ bir sağ, $N$ bir sol $R$-modül olmak üzere, $M \times N \to A$ biçimindeki dengeli bir dönüşüm her değişkende toplamsaldır ve skalerleri bir yandan ötekine taşır: $\beta(mr, n) = \beta(m, rn)$ (@def:tnsm-balanced-map). Değişmeli olmayan bir halka üzerinde iki sol modül alınırsa bu tür dönüşümlerin hepsi $0$ olabilir.
- $M \otimes_R N$, $M \times N$ üzerindeki serbest Abel grubunun, dengeli bir dönüşümün bağıntılarına göre bölüm grubudur (@def:tnsm-tensor-product). Her dengeli dönüşüm, onun üzerinden tek bir homomorfizmayla çarpanlarına ayrılır (@thm:tnsm-universal). Değişmeli bir halka üzerinde bu bir $R$-modüldür ve çift modüller modül verir (@prop:tnsm-commutative, @prop:tnsm-bimodule). $R \otimes_R N \cong N$ (@prop:tnsm-unit).
- $\mathbb{Z}$ üzerinde: $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$, bir burulma grubu $T$ için $\mathbb{Q} \otimes T = 0$ ve $\mathbb{Q} \otimes \mathbb{Q} \cong \mathbb{Q}$. Genel olarak $R/I \otimes_R M \cong M/IM$ (@thm:tnsm-quotient). $A \otimes B$ grubunun değişmez çarpanları $\gcd(a_i, b_j)$ sayılarından gelir (@alg:tnsm-groups).
- Tensörleme sağdan tamdır ama soldan tam değildir: $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$, $\mathbb{Z}/2$ ile tensörlenince $0$ olur (@thm:tnsm-right-exact). Direkt toplamları korur ve değişmeli bir halka üzerinde $R^m \otimes R^n \cong R^{mn}$ olur (@prop:tnsm-direct-sums, @thm:tnsm-free).
- Skalerlerin genişletilmesi $S \otimes_R M$, bir modülü daha büyük bir halkaya taşır. Serbest modüllerde $R \to S$ dönüşümünü bir matrisin elemanlarına uygular. Koçekirdekleri korur ama çekirdekleri korumaz (@def:tnsm-extension-of-scalars).
- İki $R$-cebirinin tensör çarpımı, $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$ ile bir cebirdir (@thm:tnsm-algebra). $k[x] \otimes k[y] \cong k[x, y]$, $M_m(k) \otimes M_n(k) \cong M_{mn}(k)$ ve $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$ (@prop:tnsm-matrix-algebras, @prop:tnsm-cc).
- $k[x]/(f) \otimes_k L \cong L[x]/(f)$ olur. Bu, $f$'nin $L$ üzerindeki çarpanları için $L[x]/(g_i^{e_i})$ halkalarının çarpımıdır (@thm:tnsm-fields). Bütün $e_i$ değerleri $1$ ise cisimlerin çarpımıdır, değilse nilpotent elemanlar içerir. $\mathbb{Q}$ üzerinde çarpanlar tek bir polinomdan, bir Kronecker toplamının karakteristik polinomundan gelir (@lem:tnsm-kronecker-sum, @alg:tnsm-fields).
