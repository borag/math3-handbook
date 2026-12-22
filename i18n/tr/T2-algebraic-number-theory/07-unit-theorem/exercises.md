---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/07-unit-theorem/exercises.md
source_hash: "10f40810"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:unth-ranks {level=1}
$\mathbb{Q}(\zeta_7)$, $\mathbb{Q}(\sqrt[3]2)$ ve $\mathbb{Q}(\sqrt2, \sqrt3)$'ün birim rankını bulun.
:::

::: exercise exr:unth-minus-three {level=1}
$\mathbb{Q}(\sqrt{-3})$'ün bütün birimlerini, teoremi kullanmadan, $\operatorname{N}(u) = 1$ denkleminden bulun.
:::

::: exercise exr:unth-not-square {level=1}
$1 + \sqrt2$'nin de $-(1 + \sqrt2)$'nin de $\mathbb{Z}[\sqrt2]$'de bir kare olmadığını gösterin.
:::

::: exercise exr:unth-finite {level=1}
Sonlu sayıda birimi olan bir sayı cisminin $\mathbb{Q}$ ya da bir sanal kuadratik cisim olduğunu gösterin.
:::

::: exercise exr:unth-fundamental {level=2}
@cor:unth-fundamental sonucunu ispatlayın.
:::

::: exercise exr:unth-regulator {level=2}
@prop:unth-regulator önermesini ispatlayın. 1. ve 3. maddeler için ipucu: $M$'ye $(1, \dots, 1)/\sqrt{r+1}$ satırını ekleyin ve bütün sütunları bunlardan birine ekleyin.
:::

::: exercise exr:unth-minus-23 {level=2}
$a = 1.324\ldots$, $x^3 - x - 1$'in gerçek kökü ve $K = \mathbb{Q}(a)$ olsun.

1. $d_K = -23$ olduğunu gösterin ve $a^2 - 1$ birimini $a$'nın bir kuvveti olarak yazın.
2. $\varepsilon$, $1 < \varepsilon \leq a$ olan ve karakteristik polinomu $g = x^3 - sx^2 + tx - 1$ olan bir birim olsun. $s \geq 0$ ve $t \leq s - 1$ olduğunu gösterin. $a^3 = a + 1$ ile $g(a)$'yı hesaplayın ve $\varepsilon = a$ sonucunu çıkarın.
:::

::: exercise exr:unth-sqrt-ten {level=2}
$\mathbb{Q}(\sqrt{10})$'un regülatörünün $\log(3 + \sqrt{10})$ olduğunu gösterin.
:::

::: exercise exr:unth-gauss-s-units {level=2}
$K = \mathbb{Q}(i)$ olsun ve $S$, $2$'nin üstündeki ve $5$'in üstündeki asallardan oluşsun. $S$-birimler grubunun rankını ve üreteçlerini bulun. $\frac{3 + i}{10}$ sayısını üreteçlerinizle yazın.
:::

::: exercise exr:unth-finite-index {level=2}
$r \geq 1$ olsun ve $\eta_1, \dots, \eta_r$, $K$'nin, $\operatorname{Log}_K(\eta_i)$ vektörleri doğrusal bağımsız olan birimleri olsun. $\mu_K\langle\eta_1, \dots, \eta_r\rangle$'nin $\mathcal{O}_K^{\times}$'teki indeksinin sonlu olduğunu ve @eq:unth-index eşitliğini ispatlayın.
:::

::: exercise exr:unth-artin {level=3}
@lem:unth-artin lemmasını ispatlayın. $x = \sqrt u$ olsun, $x^{-1}e^{\pm i\varphi}$, $u$'nun öteki eşlenikleri olsun ve $c = \cos\varphi$ ve $2\xi = x^3 + x^{-3}$ koyun.

1. $\mathbb{Z}[u]$'nun $\mathcal{O}_K$'deki indeksinin sonlu ve $\lvert\operatorname{disc}\mathbb{Z}[u]\rvert = 16(1 - c^2)(\xi - c)^2$ olduğunu gösterin.
2. $c \in [-1, 1]$'in bu fonksiyonunun en büyük değerini $2c^2 - \xi c - 1$'in bir $c_0 \in (-\frac12, 0)$ sıfırında aldığını ve en büyük değerin $16(\xi^2 + 1 - c_0^2 - c_0^4)$ olduğunu gösterin.
3. $c_0 < -\frac1{2x^3}$ olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:unth-cm {level=3}
@prop:unth-cm önermesini ispatlayın. 2. madde için $u \mapsto u/\bar u$'nun $\mathcal{O}_K^{\times}$ üzerindeki çekirdeğini ve $\mu_KE^+$'nın görüntüsünü bulun.
:::

::: exercise exr:unth-cyclic-cubic {level=3}
$K$, $\mathbb{Q}$'nun bir Galois genişlemesi olan bir kübik cisim olsun, $\sigma$ onun Galois grubunu üretsin ve $u \neq \pm1$ bir birim olsun. $\operatorname{Log}_K(u)$ ve $\operatorname{Log}_K(\sigma(u))$'nun doğrusal bağımsız olduğunu ispatlayın. Demek ki $u$ ve onun başka bir eşleniği, $-1$ ile birlikte, birimlerin indeksi sonlu olan bir alt grubunu üretir. İfadenin gerçek kuadratik cisimlerin birimleri için yanlış olduğunu bir örnekle gösterin.
:::

::: exercise exr:unth-zeta-8 {level=3}
$K = \mathbb{Q}(\sqrt2, i)$ olsun. $[\mathcal{O}_K^{\times} : \mu_K\mathcal{O}_{K^+}^{\times}]$ indeksinin $1$ mi yoksa $2$ mi olduğuna karar verin ve $R_K$'yi bulun. İpucu: $K = \mathbb{Q}(\zeta_8)$'dir. Bir birimi, normu $2$ olan $\lambda = 1 - \zeta_8$ ile karşılaştırın.
:::

::: exercise exr:unth-two-three {level=3}
@prop:unth-two-three önermesini ispatlayın.
:::

::: exercise exr:unth-remak {level=4 source=remak1952}
Remak, CM cismi olmayan bütün sayı cisimleri için $\lvert d_K\rvert$'nin $R_K$'nin ve $n$ derecesinin bir fonksiyonuyla sınırlı olduğunu ispatladı [@remak1952]. Demek ki regülatörün, diskriminantla birlikte büyüyen bir alt sınırı vardır. Aşağıdaki maddeleri ispatlayın.

1. Bir gerçek kuadratik cisim için $d_K \leq 4\cosh^2R_K$'dir. Eşitlik hangi cisimler için geçerlidir?
2. $d_K < 0$ olan bir kübik cisim için $\lvert d_K\rvert < 4e^{3R_K} + 24$'tür.
3. Derecesi $4$ olan CM cisimleri için böyle bir sınır yoktur: tek sayı olan $q$ asalları için $\mathbb{Q}(\sqrt2, \sqrt{-q})$ cisimlerinin en çok iki farklı regülatörü vardır, ama diskriminantları sınırlı değildir.
:::

::: exercise exr:unth-pure-table {level=2 compute=true}
$2 \leq m \leq 30$ olan bütün küpsüz $m$'ler için $\mathbb{Q}(\sqrt[3]m)$'nin temel birimini ve regülatörünü hesaplayın. En küçük regülatör hangi $m$'nindir, en büyüğü hangi $m$'nindir? $\varepsilon \leq A_K^2$ sınırı hangi $m$'ler için birimin temel olduğunu hemen ispatlar? @alg:unth-cubic algoritmasının araması $m = 29$ için fazla yavaştır. Orada, büyüyen $s$ değerleri için, gerçek koordinatı $e^{-s}$ ile ve karmaşık koordinatı $e^{s/2}$ ile uzattıktan sonra $j_K(\mathcal{O}_K)$ kafesinin bir tabanını indirgeyin.
:::

::: exercise exr:unth-lean {level=2 lean=true}
$k \in \mathbb{N}$ olan her $(1 + \sqrt2)^k$ kuvvetinin $\mathbb{Z}[\sqrt2]$'nin bir birimi olduğunu ispatlayın. Mathlib'de bu halka `ℤ√2`'dir ve `⟨1, 1⟩`, $1 + \sqrt2$ elemanıdır.

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic

example (k : ℕ) : IsUnit ((⟨1, 1⟩ : ℤ√2) ^ k) := by
  sorry
```
:::
