---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/exercises.md
source_hash: "ab0a518f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kpit-heights-xyz {level=1}
$k$ bir cisim olsun. $k[x, y, z]$'nin $(x)$ ve $(x, y)$ ideallerinin yüksekliklerini ve bölüm halkalarının boyutlarını bulun. @eq:kpit-height-dim eşitsizliğini kontrol edin.
:::

::: exercise exr:kpit-heights-z {level=1}
$\mathbb{Z}$ içinde $(6)$'nın ve $\mathbb{Z}[x]$ içinde $(2, x)$'in yüksekliğini bulun.
:::

::: exercise exr:kpit-principal-prime {level=1}
@prop:kpit-principal-prime önermesini @thm:kpit-principal teoreminden ispatlayın.
:::

::: exercise exr:kpit-avoidance {level=2}
@prop:kpit-avoidance önermesinin şu daha güçlü biçimini ispatlayın. $I_1, \dots, I_n$, belki $I_1$ ve $I_2$ dışında hepsi asal olan, $A$'nın idealleri olsun. Bir $I$ ideali $I_1 \cup \dots \cup I_n$'nin içindeyse bir $I_j$'nin içindedir.
:::

::: exercise exr:kpit-avoidance-fails {level=2}
$A = \mathbb{F}_2[x, y]/(x, y)^2$ ve $\mathfrak{m} = (x, y)$ olsun. $\mathfrak{m}$'nin $(x)$, $(y)$ ve $(x + y)$ ideallerinin birleşimi olduğunu ve bu üç idealin hiçbirinin içinde olmadığını gösterin. @prop:kpit-avoidance önermesinin hangi varsayımı bozulur?
:::

::: exercise exr:kpit-local-finite {level=2}
@cor:kpit-local-finite sonucunu ispatlayın.
:::

::: exercise exr:kpit-height-dim {level=2}
1. $A$, $(x, y, z)$'de yerelleştirilmiş $k[x, y, z]/(xy, xz)$ ve $I = (y, z)$ olsun. $\operatorname{ht}(I)$, $\dim A/I$ ve $\dim A$'yı bulun ve @eq:kpit-height-dim eşitsizliğinin kesin olduğunu gösterin.
2. $A$, boyutu $1$ olan bir yerel Noether bölgesi olsun. Her $I$ has ideali için @eq:kpit-height-dim içinde eşitliğin geçerli olduğunu gösterin.
:::

::: exercise exr:kpit-xy-zw {level=2}
$xy - zw$'nin $k[x, y, z, w]$ içinde indirgenemez olduğunu ve $(xy - zw)$'nin yüksekliği $1$ olan bir asal olduğunu gösterin.
:::

::: exercise exr:kpit-nonzerodivisor {level=3}
$A$ bir Noether halkası olsun ve $x \in A$ ne $0$, ne tersinir, ne de sıfır bölen olsun.

1. $\mathfrak{p}$, $A$'nın bir minimal asalı olsun. $\mathfrak{p}$'nin sıfırdan farklı her elemanının bir sıfır bölen olduğunu gösterin. $\mathfrak{p}A_{\mathfrak{p}}$'nin $A_{\mathfrak{p}}$'nin biricik asalı olduğunu kullanın.
2. $(x)$ üzerinde minimal olan her asalın yüksekliğinin tam olarak $1$ olduğunu, dolayısıyla $\operatorname{ht}((x)) = 1$ olduğunu çıkarın.
:::

::: exercise exr:kpit-height-quotient {level=3}
$A$ bir Noether halkası, $\mathfrak{p}$ bir asal ve $x_1, \dots, x_n \in \mathfrak{p}$ olsun. $I = (x_1, \dots, x_n)$ diyelim.

1. $n = 1$ için $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + 1$ olduğunu gösterin. $A/I$ içindeki $\mathfrak{p}/I$'ya @thm:kpit-converse teoremini, sonra $A$ içinde @thm:kpit-height teoremini uygulayın.
2. $n$ üzerinden tümevarımla $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/I) + n$ olduğunu gösterin.
:::

::: exercise exr:kpit-converse-ideals {level=3}
$A$ bir Noether halkası ve $I$, $\operatorname{ht}(I) = n$ olan bir has ideal olsun. Her $i \le n$ için $\operatorname{ht}((x_1, \dots, x_i)) = i$ olan $x_1, \dots, x_n \in I$'nın var olduğunu gösterin. @thm:kpit-converse teoreminin ispatını izleyin.
:::

::: exercise exr:kpit-ufd {level=3}
@prop:kpit-ufd önermesini ispatlayın. Yüksekliği $1$ olan asallardan tek türlü çarpanlamaya giden yön için önce, bir Noether bölgesinin sıfırdan farklı ve tersinir olmayan her elemanının indirgenemez elemanların bir çarpımı olduğunu gösterin.
:::

::: exercise exr:kpit-polynomial-bound {level=3}
$A \neq 0$ bir halka olsun; Noether halkası olmayabilir.

1. $A[x]$'in bir asallar zincirinde, $A$'ya daraltılmışı aynı olan en çok iki asal bulunduğunu gösterin. @thm:lclz-fibre teoremini kullanın.
2. $\dim A + 1 \le \dim A[x] \le 2 \dim A + 1$ olduğunu çıkarın.
3. @thm:kpit-polynomial ispatı, $A$'nın Noether halkası olduğunu nerede kullanır?
:::

::: exercise exr:kpit-nagata {level=4 source=nagata1962}
@sec:kpit-examples kısmındaki Nagata'nın $B = S^{-1}A$ halkası hakkındaki iddiaları adım adım ispatlayın.

1. $J$, $A$'nın $\bigcup_i \mathfrak{p}_i$'nin içinde olan bir ideali olsun. $J$'nin bir $\mathfrak{p}_i$'nin içinde olduğunu gösterin. $J$ içinde bir $f \neq 0$ alın ve $f$'de ve $J$'nin birkaç başka elemanında geçen sonlu sayıda değişkenin polinom halkasında çalışın.
2. $B$'nin maksimal ideallerinin $\mathfrak{p}_i B$'ler olduğunu ve $B$'nin sıfırdan farklı bir elemanının bunların sonlu sayıda olanının içinde bulunduğunu çıkarın.
3. $B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$'nin, bir cisim üzerinde $i$ değişkenli bir polinom halkasının bir yerelleştirmesi olduğunu gösterin. Demek ki bu, boyutu $i$ olan bir Noether halkasıdır.
4. $R$, bir maksimal idealdeki her $R_{\mathfrak{m}}$ yerel halkasının Noether halkası olduğu ve sıfırdan farklı her elemanın sonlu sayıda maksimal idealin içinde bulunduğu bir halka olsun. $R$'nin Noether halkası olduğunu gösterin. $B$'nin $\dim B = \infty$ olan bir Noether halkası olduğu sonucuna varın.
:::

::: exercise exr:kpit-not-noetherian {level=3}
$k$ bir cisim, $K = k(t)$, $D = k[t]_{(t)}$ ve $A = \{ f \in K[s] : f(0) \in D \}$ olsun.

1. $\mathfrak{q} = sK[s]$ ve $\mathfrak{m} = \{ f \in A : f(0) \in tD \}$'nin $A$'nın asalları olduğunu ve $\mathfrak{m}$'nin maksimal olduğunu gösterin.
2. $\mathfrak{m} = tA$ olduğunu gösterin. Demek ki $\mathfrak{m}$ bir esas ideal üzerinde minimaldir, oysa $(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$, $\operatorname{ht}(\mathfrak{m}) \ge 2$ verir.
3. @thm:kpit-principal teoreminin hangi varsayımı bozulur? $A$'nın ideallerinden oluşan, artan ve durmayan bir zincir bulun.
:::

::: exercise exr:kpit-krull-argument {level=4 source=beachyweakley1984}
@thm:kpit-principal teoreminin sembolik kuvvet argümanı, Noether varsayımından daha azını gerektirir. $(A, \mathfrak{m})$, Noether halkası olmayabilen bir yerel halka ve $x \in \mathfrak{m}$, $A/(x)$'in bir $A$-modülü olarak uzunluğu sonlu olan bir eleman olsun. $\mathfrak{q} \subsetneq \mathfrak{m}$, $\mathfrak{q}^{(n)}$'nin sonsuz sayıda $n$ için sonlu üreteçli olduğu bir asal olsun.

1. $x \notin \mathfrak{q}$ olduğunu ve bütün $n \ge N$ için $\mathfrak{q}^{(n)} + (x) = \mathfrak{q}^{(n + 1)} + (x)$ olan bir $N$'nin var olduğunu gösterin.
2. $\mathfrak{q}^{(n)}$'nin sonlu üreteçli olduğu her $n \ge N$ için $\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$ olduğunu gösterin.
3. $\operatorname{ht}(\mathfrak{q}) = 0$ olduğunu çıkarın.
4. @thm:kpit-principal teoremini çıkarın. @exr:kpit-not-noetherian alıştırmasındaki $A$ halkasının $\mathfrak{m}$'de yerelleştirilmişi için, $\mathfrak{q}A_{\mathfrak{m}}$'nin yalnızca sonlu sayıda sembolik kuvvetinin sonlu üreteçli olduğunu çıkarın.
:::

::: exercise exr:kpit-compute {level=2 compute=true}
@alg:kpit-monomial-height algoritmasını $k[x, y, z]$ içinde $(xy, xz)$ ve $(xy, yz, xz)$ üzerinde çalıştırın. Minimal asalları ve yükseklikleri listeleyin ve sıfır kümelerini betimleyin. Sonra @alg:kpit-minors algoritmasını, satırları $(x, y, z, w)$ ve $(y, z, w, v)$ olan matris üzerinde çalıştırın ve minörleri sayın.
:::

::: exercise exr:kpit-lean {level=2 lean=true}
Mathlib'de bir idealin yüksekliği `Ideal.height`'tır ve $I$ üzerindeki minimal asallar `I.minimalPrimes`'tır. Esas ideal teoremini ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 := by
  sorry
```
:::

::: lean exr:kpit-lean
:::
