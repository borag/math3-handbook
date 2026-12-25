---
title: "Alıştırmalar"
source: content/A10-homological-algebra/06-group-cohomology/exercises.md
source_hash: "296e7e46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:grco-order-five {level=1}
$n \leq 4$ için $H^n(C_5, \mathbb{Z})$, $H_n(C_5, \mathbb{Z})$ ve $H^n(C_5, \mathbb{Q})$'yu bulun.
:::

::: exercise exr:grco-degree-one {level=1}
$\mathbb{Z}$ aşikâr $G$-modülü olsun. Sonlu bir $G$ grubu için $H^1(G, \mathbb{Z}) = 0$ olduğunu gösterin. $H^1(G, \mathbb{Z}) = 0$ olan sonsuz bir grup bulun.
:::

::: exercise exr:grco-permutation {level=1}
$G$ bir $X$ kümesi üzerinde etki etsin ve $\mathbb{Z}[X]$, bu etkiyle $X$ üzerindeki serbest Abel grubu olsun. $\mathbb{Z}[X]_G$ ve $\mathbb{Z}[X]^G$'yi yörüngeler cinsinden bulun.
:::

::: exercise exr:grco-one-value {level=1}
$f\colon C_n \to A$ çaprazlanmış bir homomorfizma ve $s$, $f(s) = a$ olan bir üreteç olsun.

1. $k \geq 1$ için $f(s^k)$'yi $a$ ile ifade edin ve $Na = 0$ olduğunu gösterin.
2. Tersine, $Na = 0$ olsun. $f(s) = a$ olan çaprazlanmış bir homomorfizma olduğunu gösterin.
:::

::: exercise exr:grco-four-group {level=2}
$V = C_2 \times C_2$ ve $\mathbb{F}_2$ aşikâr $V$-modülü olsun. Normalleştirilmiş bir $f$ koçevrimi için $q(v) = f(v, v)$ olsun.

1. $q$'nun yalnızca $f$'nin sınıfına bağlı olduğunu ve $q(v)$'nin, $f$'nin genişlemesinde $v$'nin her kaldırmasının karesi olduğunu gösterin.
2. $q = 0$ olan bir sınıfın $0$ olduğunu ve $q$'nun, $V$ üzerinde $q(0) = 0$ olan her fonksiyon olabileceğini gösterin. Demek ki $H^2(V, \mathbb{F}_2)$'nin sekiz elemanı vardır.
3. Her sınıf için mertebesi $8$ olan grubun adını verin.
:::

::: exercise exr:grco-automorphisms {level=2}
$E$, $A$ bir $G$-modülü olmak üzere, $\pi$ izdüşümüyle $A$'nın $G$ ile bir genişlemesi olsun.

1. $f\colon G \to A$ çaprazlanmış bir homomorfizma olsun. $\alpha_f(x) = f(\pi(x))x$'in, $E$'nin $A$ üzerinde ve $G$ üzerinde birim olan bir otomorfizması olduğunu ve böyle her otomorfizmanın bu biçimde olduğunu gösterin.
2. Hangi $\alpha_f$'ler $A$'nın bir elemanıyla eşlemedir?
3. $D_4$'ün, her dönmeyi sabit bırakan ve bir dönmeyle eşleme olmayan bir otomorfizmasını bulun.
:::

::: exercise exr:grco-finite {level=2}
$G$ sonlu ve $A$, değişmeli grup olarak sonlu üreteçli olan bir $G$-modülü olsun. Bütün $n \geq 1$ için $H^n(G, A)$'nın sonlu olduğunu gösterin.
:::

::: exercise exr:grco-inner {level=2}
$g \in G$ ve $A$ bir $G$-modülü olsun.

1. Bir $f \in C^n(G, A)$ kozinciri için $(f^g)(x_1, \dots, x_n) = g^{-1}f(gx_1g^{-1}, \dots, gx_ng^{-1})$ olsun. $f \mapsto f^g$'nin $H^n(G, A)$ üzerinde birim dönüşümü indüklediğini gösterin. (İpucu: bu, $F_n$ üzerinde $c \mapsto cg^{-1}$, yani her elemanın sağdan çarpılmasıdır.)
2. $g$, $G$'nin merkezinde olsun ve $A$ üzerinde bir $m$ tam sayısıyla çarpma olarak etki etsin. Bütün $n$ için $(m - 1)H^n(G, A) = 0$ olduğunu gösterin.
3. Bütün $n$ için $H^n(\mathrm{GL}_2(\mathbb{F}_3), \mathbb{F}_3^2) = 0$ olduğunu gösterin.
:::

::: exercise exr:grco-normalized {level=2}
$D_n \subseteq F_n$'yi, bir $i$ için $g_i = g_{i+1}$ olan $(g_0, \dots, g_n)$ demetleri gersin.

1. $D$'nin bir alt kompleks olduğunu ve $F/D \to \mathbb{Z}$'nin bir serbest çözülüm olduğunu gösterin.
2. Buradan, normalleştirilmiş kozincirlerin $H^n(G, A)$'yı hesapladığını çıkarın.
:::

::: exercise exr:grco-rational {level=2}
$G$ sonlu olsun ve $\mathbb{Q}$ ile $\mathbb{Q}/\mathbb{Z}$ üzerinde aşikâr etki etsin.

1. $n \geq 1$ için $H^n(G, \mathbb{Q}) = 0$ ve $H^n(G, \mathbb{Q}/\mathbb{Z}) \cong H^{n+1}(G, \mathbb{Z})$ olduğunu gösterin.
2. $H^2(G, \mathbb{Z})$'nin $G^{\mathrm{ab}}$ kadar elemanı olduğunu gösterin. $H^2(S_3, \mathbb{Z})$'yi bulun.
:::

::: exercise exr:grco-coprime {level=3}
$E$, mertebesi ve indeksi aralarında asal olan bir $N$ normal alt grubu bulunan sonlu bir grup olsun. Değişmeli durumu, yani @thm:grco-schur-zassenhaus teoremini ve $\lvert E \rvert$ üzerinde tümevarımı kullanın.

1. $N$'nin bir $P$ Sylow alt grubunun $E$'de normal olmadığını varsayın. $N$'nin bir tümleyenini bulmak için $E = N \cdot N_E(P)$ eşitliğini (@prop:syl-frattini) kullanın.
2. $N$'nin bütün Sylow alt gruplarının $E$'de normal olduğunu varsayın. Bir tümleyen bulmak için bunlardan birinin merkezini kullanın.
3. $N$ çözülebilir olsun. $N$'nin bütün tümleyenlerinin eşlenik olduğunu gösterin.
:::

::: exercise exr:grco-periodic {level=3}
$H^n(G, A) \cong H^{n+d}(G, A)$ koşulunu bütün $n \geq 1$ ve bütün $A$ için sağlayan bir $d > 0$ varsa sonlu bir $G$ grubunun *periyodik kohomolojisi* vardır.

1. Böyle bir grubun her alt grubunun periyodik kohomolojisi olduğunu gösterin.
2. $\dim H^n(C_p \times C_p, \mathbb{F}_p) = n + 1$ olduğunu gösterin. (İpucu: @eq:grco-periodic çözülümünün iki kopyasının tensör çarpımını alın.)
3. Buradan, periyodik kohomolojisi olan bir grubun $C_p \times C_p$ alt grubu olmadığını çıkarın. Mertebesi $8$ olan gruplardan hangileri kalır?
:::

::: exercise exr:grco-gaussian {level=3}
$G$, $\mathbb{Q}(i)/\mathbb{Q}$'nun Galois grubu olsun.

1. $H^2(G, \mathbb{Q}(i)^\times)$'in, tabanı $-1$'in ve $p \equiv 3 \pmod 4$ asallarının sınıfları olan, $\mathbb{F}_2$ üzerinde bir vektör uzayı olduğunu gösterin.
2. $\mathbb{Q}$ üzerinde boyutu $4$ olan, $\mathbb{Q}(i)$'yi içeren ve $i^2 = j^2 = -1$ ve $ij = -ji$ olan kuaterniyon cebirine izomorf olmayan bir merkezî bölme cebiri bulun.
:::

::: exercise exr:grco-koszul {level=3}
$G = \mathbb{Z}^2$, $s$ ve $t$ üreteçleriyle olsun.

1. Dönüşümler $z \mapsto (-(t-1)z, (s-1)z)$ ve $(x, y) \mapsto (s-1)x + (t-1)y$ olmak üzere, $0 \to \mathbb{Z}[G] \to \mathbb{Z}[G]^2 \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$'ın bir serbest çözülüm olduğunu gösterin.
2. Bütün $n$ için $H^n(G, \mathbb{Z})$'yi bulun.
3. $f((a, b), (a', b')) = ab'$'nin, sınıfı $H^2(G, \mathbb{Z})$'yi üreten bir koçevrim olduğunu gösterin. $m \in \mathbb{Z}$ için $E_{mf}$ grubunu betimleyin.
:::

::: exercise exr:grco-dimension-one {level=4 source=stallings1968}
Bütün $n \geq 2$ ve bütün $A$ için $H^n(G, A) = 0$ ise bir $G$ grubunun *kohomolojik boyutu en çok $1$'dir*.

1. Bunun ancak ve ancak $I_G$ projektif bir modül ise geçerli olduğunu gösterin.
2. Böyle bir grubun her alt grubunun aynı özelliği taşıdığını ve grubun $1$ dışında sonlu mertebeli elemanı olmadığını gösterin.
3. Proje. Stallings bu türden sonlu üreteçli bir grubun serbest olduğunu ispatlar, Swan ise üreteçler üzerindeki koşulu kaldırır [@swan1969]. Stallings'in ispatını okuyun. İspat, grubun birden çok ucu olduğunu nerede kullanır?
:::

::: exercise exr:grco-quillen {level=4 source=quillen1971}
1. $x$, $1$ dereceli olmak üzere $H^\ast(C_2, \mathbb{F}_2) = \mathbb{F}_2[x]$ olduğunu gösterin.
2. $E = C_2^r$ olsun. $\dim H^n(E, \mathbb{F}_2) = \binom{n + r - 1}{r - 1}$ olduğunu gösterin.
3. Proje. Quillen, sonlu bir grubun $H^\ast(G, \mathbb{F}_p)$ halkasının Krull boyutunun, $G$'nin bir $C_p^r$ alt grubu olacak biçimdeki en büyük $r$ olduğunu ispatlar ($p$ tek sayıysa derecesi çift sayı olan elemanları alın). $G$'nin halkasını bu alt grupların halkalarıyla nasıl karşılaştırdığını okuyun. Sonucu, $G = Q_8$ ve $G = D_4$ için $\dim H^n(G, \mathbb{F}_2)$'nin büyümesiyle karşılaştırın.
:::

::: exercise exr:grco-compute-eight {level=2 compute=true}
@alg:grco-cochains algoritmasını kullanarak, mertebesi $8$ olan beş grup ve $n \leq 3$ için $H^n(G, \mathbb{F}_2)$'nin boyutunu bulun. $n = 1$ için değerleri elle kontrol edin.
:::

::: exercise exr:grco-lean-hilbert {level=2 lean=true}
Noether'in biçimindeki Hilbert 90 teoremini Mathlib'in lemmasıyla ispatlayın. Adı `groupCohomology.isMulCoboundary₁` ile başlar.

```lean
import Mathlib

example {K L : Type*} [Field K] [Field L] [Algebra K L]
    [FiniteDimensional K L] (f : Gal(L/K) → Lˣ)
    (hf : ∀ g h, f (g * h) = g • f h * f g) :
    ∃ b : Lˣ, ∀ g, g • b / b = f g := by
  sorry
```
:::

::: lean exr:grco-lean-hilbert
:::
