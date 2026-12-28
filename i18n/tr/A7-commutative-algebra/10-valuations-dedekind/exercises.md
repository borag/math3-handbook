---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/10-valuations-dedekind/exercises.md
source_hash: "d9e4e2b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada $k$ bir cisimdir, $P$, $Q$ ve $Q'$, @sec:dede-opening kısmındaki ideallerdir ve $v_{\mathfrak{p}}$, bir Dedekind bölgesinin sıfırdan farklı bir $\mathfrak{p}$ asalının değerlemesidir.

::: exercise exr:dede-p-squared {level=1}
$A = \mathbb{Z}[\sqrt{-5}]$ olsun. $P^2$'yi $2$ ve $1 + \sqrt{-5}$ üreteçlerinden hesaplayın ve $P^2 = (2)$ olduğunu gösterin. $P^{-1} = A + \tfrac12(1 + \sqrt{-5})A$ olduğunu çıkarın.
:::

::: exercise exr:dede-z-p {level=1}
$p$ bir asal sayı olsun. Tanımlardan, $v_p$'nin $\mathbb{Q}$ üzerinde bir ayrık değerleme olduğunu, halkasının $\mathbb{Z}_{(p)}$ olduğunu ve $p$'nin bir yerel üreteç olduğunu gösterin. $\mathbb{Z}_{(p)}$'nin ideallerini listeleyin.
:::

::: exercise exr:dede-power-series {level=1}
$k[[x]]$ içinde sabit terimi sıfırdan farklı olan bir serinin tersinir olduğunu gösterin. $k[[x]]$'in kesirler cisminin sıfırdan farklı elemanlarının, $n \in \mathbb{Z}$ ve $u$ tersinir olmak üzere $x^nu$'lar olduğunu ve $k[[x]]$'in bir DVR olduğunu çıkarın.
:::

::: exercise exr:dede-which {level=1}
$\mathbb{Q}$, $\mathbb{Z}_{(5)}$, $\mathbb{Z}[1/5]$, $\mathbb{Z}[\sqrt{-3}]$, $k[x, y]$ tamlık bölgelerinin ve @ex:dede-lex örneğindeki halkanın her biri için, bunun bir değerleme halkası, bir DVR ve bir Dedekind bölgesi olup olmadığına karar verin.
:::

::: exercise exr:dede-intersection {level=2}
$A$, bir $K$ cisminin bir alt halkası olsun ve $\alpha \in K$, $A$ üzerinde tam olmasın.

1. $\alpha^{-1}$'in $A[\alpha^{-1}]$'in tersinir bir elemanı olmadığını gösterin.
2. $K$'nin $A \subseteq V$ ve $\alpha \notin V$ olan bir $V$ değerleme halkasını bulmak için @thm:dede-existence teoremini kullanın. Bu, @cor:dede-intersection ispatını tamamlar.
:::

::: exercise exr:dede-lex {level=2}
$V \subset k(x, y)$, @ex:dede-lex örneğindeki değerleme halkası olsun.

1. $v(k(x, y)^\times) = \mathbb{Z}^2$ olduğunu ve $V/(y) \cong k$ olduğunu gösterin.
2. $W = k(y)[x]_{(x)}$ olsun ve $h \in W$'nin $x \mapsto 0$ altındaki görüntüsü için $h(0, y) \in k(y)$ yazın. $V = \{h \in W : h(0, y) \in k[y]_{(y)}\}$ olduğunu gösterin.
3. $V$'nin $\mathfrak{p} = xW$ asalı için $W = V_{\mathfrak{p}}$ olduğunu gösterin.
:::

::: exercise exr:dede-three-splits {level=2}
$A = \mathbb{Z}[\sqrt{-5}]$ olsun.

1. $QQ' = (3)$, $PQ = (1 + \sqrt{-5})$ ve $PQ' = (1 - \sqrt{-5})$ olduğunu normlarla ve kapsamayla gösterin.
2. $(21)$'i çarpanlara ayırın ve $21$'in indirgenemez sayılara bütün ayrılışlarını sıra ve tersinir eleman farkıyla bulun.
:::

::: exercise exr:dede-two-generators {level=2}
$A$ bir Dedekind bölgesi ve $I$ sıfırdan farklı bir ideal olsun.

1. Sıfırdan farklı bir $\mathfrak{p}$ asalı ve $n \ge 1$ için $A/\mathfrak{p}^n$'nin her idealinin esas olduğunu gösterin.
2. $A/I$'nın her idealinin esas olduğunu gösterin.
3. $A$'nın idealleri için @prop:dede-two-generators önermesini 2. maddeden çıkarın.
:::

::: exercise exr:dede-semilocal {level=2}
Yalnızca sonlu sayıda asal ideali olan bir Dedekind bölgesinin bir esas ideal bölgesi olduğunu gösterin. İspatınız cisimleri kapsar mı?
:::

::: exercise exr:dede-hyperelliptic {level=2}
$k$'nin karakteristiği $2$'den farklı, $f \in k[x]$ derecesi en az $1$ olan karesiz bir polinom ve $B = k[x, y]/(y^2 - f)$ olsun.

1. $B$'nin, $k[x]$'in $k(x)(\sqrt f)$ içindeki tam kapanışı olduğunu gösterin. $B$'nin bir Dedekind bölgesi olduğunu çıkarın.
2. $k[x, y]/(y^2 - x^2(x + 1))$'in bir tamlık bölgesi olduğunu ve bir Dedekind bölgesi olmadığını gösterin.
:::

::: exercise exr:dede-dvr {level=3}
$A$, boyutu $1$ olan ve maksimal ideali $\mathfrak{m}$ olan bir yerel Noether bölgesi olsun.

1. @thm:dede-dvr teoreminin koşullarının şunların her birine denk olduğunu ispatlayın: (5) $\dim_{A/\mathfrak{m}} \mathfrak{m}/\mathfrak{m}^2 = 1$; (6) $A$ bir değerleme halkasıdır.
2. Teoremin 2'den 3'e giden adımını @eq:dede-inverse dilinde ispatlayın. $\mathfrak{m}^{-1} \ne A$ olduğunu ve $A$ tam kapalı ise $\mathfrak{m}\mathfrak{m}^{-1} = A$ olduğunu gösterin. Sonra bir yerel tamlık bölgesinin tersinir bir idealinin esas olduğunu gösterin.
:::

::: exercise exr:dede-factorization {level=3}
@thm:dede-factorization teoreminin 1. maddesini ters idealler olmadan ispatlayın. $I$, bir $A$ Dedekind bölgesinin sıfırdan farklı bir ideali olsun.

1. $I$'yı yalnızca sonlu sayıda asalın içerdiğini gösterin.
2. Sıfırdan farklı bir $\mathfrak{p}$ asalı için $n_{\mathfrak{p}}$, $IA_{\mathfrak{p}} = \mathfrak{p}^{n_{\mathfrak{p}}}A_{\mathfrak{p}}$ olan üs olsun. $I$ ile $\prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$'nin her maksimal idealdeki yerelleştirmesinin aynı olduğunu gösterin ve bunların eşit olduğu sonucuna varın.
3. Üsleri $I$'nın belirlediğini gösterin.
:::

::: exercise exr:dede-class-group {level=3}
@prop:dede-class-z-sqrt-5 önermesini kafesler olmadan ispatlayın. $a, b \in \mathbb{Q}$ için $N(a + b\sqrt{-5}) = a^2 + 5b^2$ ile $A = \mathbb{Z}[\sqrt{-5}]$ ve $K = \mathbb{Q}(\sqrt{-5})$ olsun.

1. Her $\alpha \in K$ için $N(t\alpha - \gamma) < 1$ olan $t \in \{1, 2\}$ ve $\gamma \in A$ bulunduğunu gösterin.
2. $I$ sıfırdan farklı bir ideal ve $\beta \in I$, normu en küçük olan, sıfırdan farklı bir eleman olsun. $2I \subseteq \beta A$ olduğunu gösterin.
3. Her sınıfın $(2)$'yi bölen bir ideal içerdiğini çıkarın ve ispatı bitirin.
:::

::: exercise exr:dede-sum {level=3}
$R$ bir Dedekind bölgesi olsun.

1. $I$ ve $J$, bir $a \in I$, $b \in J$ için $a + b = 1$ olan, sıfırdan farklı idealler olsun. $(x, y) \mapsto (x + y, bx - ay)$'nin bir $I \oplus J \to R \oplus IJ$ izomorfizması olduğunu gösterin. Bunu $P \oplus Q$ için açıkça yazın.
2. @prop:dede-sum önermesini ve @thm:dede-steinitz teoreminin 2. maddesini çıkarın.
3. $M$, $M'$ ve $N$, $M \oplus N \cong M' \oplus N$ olan sonlu üreteçli projektif $R$-modülleri olsun. $M \cong M'$ olduğunu gösterin.
:::

::: exercise exr:dede-kummer {level=4 source=kummer1847}
Kummer, 23. dereceden bir birim kökten kurulan tam sayıların çarpanlara tek türlü ayrılmadığını buldu. $\zeta = e^{2\pi i/23}$ ve $A = \mathbb{Z}[\zeta]$ olsun.

1. $\zeta \mapsto 2$'nin $A$'dan $\mathbb{F}_{47}$ üzerine bir halka homomorfizması tanımladığını gösterin. $\mathfrak{q}$ bunun çekirdeği olsun. O zaman $\mathfrak{q}$'nun indeksi $47$'dir.
2. $\mathbb{Q}(\zeta)$ cismi $\mathbb{Q}(\sqrt{-23})$'ü içerir (A5, @prop:cycl-quadratic-subfield). $A$'nın bir elemanının $\mathbb{Q}(\zeta)$'dan $\mathbb{Q}$'ya normunun, $a, b \in \mathbb{Z}$ ile $(a^2 + 23b^2)/4$ biçiminde olduğunu gösterin.
3. $\mathfrak{q}$'nun esas olmadığını gösterin. Kummer'in dilinde $47$'nin, $A$'nın hiçbir elemanının temsil etmediği bir ideal asal çarpanı vardır.
:::

::: exercise exr:dede-pruefer {level=4 source=prufer1932}
$A$'nın sıfırdan farklı ve sonlu üreteçli her ideali tersinir olduğunda bir $A$ tamlık bölgesi bir *Prüfer bölgesidir*.

1. $A$'nın ancak ve ancak her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$ bir değerleme halkası ise bir Prüfer bölgesi olduğunu ispatlayın.
2. Bir Noether bölgesinin ancak ve ancak bir Dedekind bölgesi ise bir Prüfer bölgesi olduğunu gösterin. Noether halkası olmayan bir Prüfer bölgesi verin.
:::

::: exercise exr:dede-compute {level=2 compute=true}
Her $p < 30$ asal sayısı için $\mathbb{Z}[\sqrt{-5}]$'in normu $p$ olan asal ideallerini listeleyin. Hangilerinin esas olduğuna karar verin ve bir üreteç verin. Sonucu, $20$ modülünde $p$ ile karşılaştırın.
:::

::: exercise exr:dede-lean {level=2 lean=true}
Bir esas ideal bölgesi bir Dedekind bölgesidir. Bunu Lean'de ispatlayın ve Mathlib'deki ispatın halkalar hakkında kullandığı üç olguyu bulun.

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  sorry
```
:::

::: lean exr:dede-lean
:::
