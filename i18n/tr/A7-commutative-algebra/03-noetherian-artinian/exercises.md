---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/03-noetherian-artinian/exercises.md
source_hash: "caa20dc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nart-zn-length {level=1}
$n \ge 1$ için $\mathbb{Z}/n$'nin Artin halkası olduğunu ve kendi üzerinde bir modül olarak uzunluğunun, $n$'nin tekrarlarıyla sayılan asal çarpanlarının sayısı olduğunu gösterin. $\ell(\mathbb{Z}/360)$'ı bulun.
:::

::: exercise exr:nart-cubic {level=1}
$\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}$ olduğunu gösterin ve her çarpanın idempotentini, derecesi en çok $2$ olan bir polinom olarak bulun.
:::

::: exercise exr:nart-chain {level=1}
$k[x]/(x^n)$'nin ideallerinin $0 \le i \le n$ için $(x^i)$'ler olduğunu ve bunların bir zincir oluşturduğunu gösterin. Uzunluğunun $n$ olduğunu çıkarın.
:::

::: exercise exr:nart-radical-power {level=2}
@prop:nart-radical-power önermesini ispatlayın. $a_1, \dots, a_m$, $\operatorname{rad}(I)$'yı üretiyorsa ve $a_i^{n_i} \in I$ ise $N = n_1 + \dots + n_m - m + 1$'in işe yaradığını gösterin.
:::

::: exercise exr:nart-primes-maximal {level=2}
@prop:nart-primes-maximal için doğrudan bir ispat verin. $A/\mathfrak{p}$ Artin tamlık bölgesindeki $x \neq 0$ için, $x^n = x^{n + 1} y$ olan bir $y$ bulmak üzere $(x) \supseteq (x^2) \supseteq \cdots$ zincirini kullanın ve $xy = 1$ olduğunu gösterin.
:::

::: exercise exr:nart-finite-algebra {level=2}
@eq:nart-finite-algebra formülünü ispatlayın. Önce, bir $(B, \mathfrak{n})$ yerel halkası üzerindeki basit bir modülün $B/\mathfrak{n}$'ye izomorf olduğunu gösterin.
:::

::: exercise exr:nart-idempotents {level=2}
$r$ maksimal ideali olan bir Artin halkasının tam olarak $2^r$ idempotenti olduğunu gösterin. $\mathbb{Z}/n$ için A4, @prop:rcrt-idempotents-zn içindeki sayıyı yeniden elde edin. $\mathbb{Z}/n$'nin idempotentlerini, $n$'yi bölen asalların kümeleriyle eşleştirin.
:::

::: exercise exr:nart-embedded {level=2}
$A = k[x, y]/(x^2, xy)$ olsun. $A$'nın boyutu $1$ olan bir Noether halkası olduğunu gösterin ve durmayan, azalan bir ideal zinciri bulun.
:::

::: exercise exr:nart-square-zero {level=2}
$A = k[x, y]/(x, y)^2$ olsun. $A$'nın ideallerinin, $A$ ve $\mathfrak{m} = (x, y)$'nin $k$-alt uzayları olduğunu gösterin. $k = \mathbb{F}_2$ için idealleri listeleyin ve $A$'nın bir bileşim serisini bulun.
:::

::: exercise exr:nart-product-primes {level=2}
$A$ bir Noether halkası olsun. Her $I$ has idealinin, $I$'yı içeren asalların bir $\mathfrak{p}_1 \cdots \mathfrak{p}_n$ çarpımını içerdiğini Noether tümevarımıyla ispatlayın. Bölüm 1'in topolojisi olmadan, $I$'nın sonlu sayıda minimal asalı olduğunu çıkarın.
:::

::: exercise exr:nart-cohen {level=3}
@thm:nart-cohen ispatını tamamlayın. Sonlu üreteçli olmayan ideallerden oluşan bir zincirin birleşiminin sonlu üreteçli olmadığını gösterin ve @eq:nart-cohen eşitliğini ispatlayın.
:::

::: exercise exr:nart-structure-unique {level=3}
@thm:nart-structure içindeki tekliği ispatlayın. $B_j$'ler yerel halkalar olmak üzere $A \cong B_1 \times \dots \times B_s$ ise $A$'nın maksimal ideallerini bulun ve $j$. maksimal idealde yerelleştirmenin $B_j$'yi verdiğini gösterin.
:::

::: exercise exr:nart-powers {level=3}
$A$ bir Noether halkası ve $\mathfrak{m}$ bir maksimal ideal olsun. Her $n \ge 1$ için $A/\mathfrak{m}^n$'nin bir yerel Artin halkası olduğunu gösterin. $A = k[x_1, \dots, x_d]$ ve $\mathfrak{m} = (x_1, \dots, x_d)$ için $\ell(A/\mathfrak{m}^n) = \binom{n + d - 1}{d}$ olduğunu gösterin.
:::

::: exercise exr:nart-finite-residue {level=3}
Kalan sınıfı cisimlerinin hepsi sonlu olan bir Artin halkasının sonlu bir halka olduğunu gösterin.
:::

::: exercise exr:nart-akizuki {level=4 source=akizuki1935}
Akizuki, azalan ideal zincirleri duran, $1$ elemanlı değişmeli bir halkanın Noether halkası olduğunu ispatladı.

1. $A$ bir Artin halkası ve $K$ sıfırdan farklı minimal bir ideal olsun. $K$ içindeki her $a \neq 0$ için $K = (a)$ olduğunu ve bir $\mathfrak{m}$ maksimal ideali için $K \cong A/\mathfrak{m}$ olduğunu gösterin.
2. $A$, $1$ elemanlı bir Artin halkası ve $J$ onun Jacobson radikali olsun. $J^N = J^{N + 1}$ olan bir $N$ alın ve $I = J^N$ koyun. $I \neq 0$ ise, $IK \neq 0$ olanlar arasında minimal bir $K$ ideali seçin. $K = (a)$'nın esas olduğunu ve $Ia = (a)$ olduğunu gösterin, $a = ya$, $y \in J$ ile bir çelişkiye varın.
3. A6, @exr:jrad-hopkins1939, $1$ elemanı olmayan bir halkanın Artin olup Noether olmayabileceğini gösterir. 2. madde $1$'i nerede kullanır?
:::

::: exercise exr:nart-hopkins {level=4 source=hopkins1939}
Hopkins ve Levitzki, değişmeli olması gerekmeyen bir sol Artin halkasının sol Noether olduğunu ispatladı [@levitzki1940].

1. $k$ bir cisim ve $T$, $k$ üzerindeki üst üçgen $2 \times 2$ matrislerin halkası olsun. $T$'nin kendi üzerinde bir sol modül olarak bir bileşim serisini ve uzunluğunu bulun.
2. Kesin üst üçgen matrislerin $T$'nin Jacobson radikalini oluşturduğunu ve bunun karesinin $0$ olduğunu gösterin.
3. $R$, Jacobson radikali $J$ olan, $J^n = 0$ olan ve $R/J$'si yarı basit olan bir sol Artin halkası olsun. @lem:nart-chain-length ispatının, $R$'nin sonlu uzunluklu olduğunu nasıl gösterdiğini açıklayın.
:::

::: exercise exr:nart-compute {level=2 compute=true}
@alg:nart-split-zn ve @alg:nart-split-poly algoritmalarını kullanın. $\mathbb{Z}/360$'ı, idempotentleriyle birlikte yerel çarpanlara ayırın. Sonra $\mathbb{Q}[x]/(x^4 - 1)$'in idempotentlerinin, toplamlarıyla birlikte, $e_1 = \tfrac14 (x + 1)(x^2 + 1)$, $e_{-1} = -\tfrac14 (x - 1)(x^2 + 1)$ ve $e_i = \tfrac12 (1 - x^2)$ olduğunu kontrol edin. Bunları $5$ modülünde indirgeyin ve $p = 5$ için elde edilen çıktıyla karşılaştırın. $2$ modülünde ne olur?
:::

::: exercise exr:nart-lean {level=2 lean=true}
Mathlib'de boyutu $0$ olan bir halka, `Ring.KrullDimLE 0 R` koşulunu sağlayan halkadır. @thm:nart-akizuki teoremini ifade edin ve kütüphaneden ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  sorry
```
:::

::: lean exr:nart-lean
:::
