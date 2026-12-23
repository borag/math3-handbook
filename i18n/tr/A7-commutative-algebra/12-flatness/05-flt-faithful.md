---
title: "Sadık düzlük"
source: content/A7-commutative-algebra/12-flatness/05-flt-faithful.md
source_hash: "db1dbbb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z} \to \mathbb{Q}$ homomorfizması düzdür, ama $\mathbb{Q}$ ile tensörlemek çok şeyi unutur: her $n \ge 1$ için $\mathbb{Z}/n \otimes \mathbb{Q} = 0$'dır. Spektrumlar üzerinde, $\operatorname{Spec} \mathbb{Q}$ tek bir noktadır; bu nokta $(0)$'a gider ve $\operatorname{Spec} \mathbb{Z}$'nin hiçbir kapalı noktası görüntüde değildir (@fig:flt-faithful). Bu kısım iki kaybın aynı olduğunu gösterir.

::: figure fig:flt-faithful {fig=a7-flt-faithful width=0.9}
$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ dönüşümü. Biricik nokta olan $(0)$, içi dolu nokta olarak çizilen $(0)$ jenerik noktasına gider. İçi boş çizilen $(2), (3), (5), \dots$ kapalı noktaları görüntüde değildir.
:::

## Halkayı değiştirmek

$\varphi : A \to B$ bir halka homomorfizması, $X$ bir $B$-modülü ve $M$ bir $A$-modülü olsun. O zaman
$$ X \otimes_B (B \otimes_A M) \cong X \otimes_A M, \qquad x \otimes (b \otimes m) \mapsto xb \otimes m , $$ {#eq:flt-cancel}
olur; tersi $x \otimes m \mapsto x \otimes (1 \otimes m)$'dir. Aynı biçimde, bir $N$ $A$-modülü için $(N \otimes_A B) \otimes_B X \cong N \otimes_A X$ olur. İki izomorfizma da $X$, $M$ ve $N$'nin dönüşümleriyle uyumludur. Yerel halkaların bir $\varphi : A \to B$ homomorfizması, @sec:kpit-fibres kısmındaki gibi, $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$ ise yereldir.

::: proposition prop:flt-base-change (Düzlük ve halka değiştirme)
$\varphi : A \to B$ bir halka homomorfizması olsun.

1. $M$ düz bir $A$-modülü ise $B \otimes_A M$ düz bir $B$-modülüdür. Demek ki $A \to C$ düz bir halka homomorfizması ise $B \to B \otimes_A C$ düzdür.
2. $\varphi$ düz ve $X$ düz bir $B$-modülü ise $X$ düz bir $A$-modülüdür. Demek ki düz halka homomorfizmalarının bir bileşkesi düzdür.
3. $\varphi$ düz, $\mathfrak{q}$, $B$'nin bir asalı ve $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$ ise $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ yerel homomorfizması düzdür.
:::

::: proof
1. $X' \to X$, $B$-modüllerinin birebir bir dönüşümü olsun. @eq:flt-cancel gereğince, onu $B$ üzerinde $B \otimes_A M$ ile tensörlemek, birebir olan $X' \otimes_A M \to X \otimes_A M$'yi verir.
2. $N' \to N$, $A$-modüllerinin birebir bir dönüşümü olsun. O zaman $N' \otimes_A B \to N \otimes_A B$, $B$-modüllerinin birebir bir dönüşümüdür ve $B$ üzerinde $X$ ile tensörlemek, birebir $N' \otimes_A X \to N \otimes_A X$ dönüşümünü verir.
3. $B \to B_{\mathfrak{q}}$ yerelleştirmesi düzdür, dolayısıyla 2. madde gereğince $B_{\mathfrak{q}}$ düz bir $A$-modülüdür. 1. madde gereğince $A_{\mathfrak{p}} \otimes_A B_{\mathfrak{q}}$, $A_{\mathfrak{p}}$ üzerinde düzdür. Bu, $B_{\mathfrak{q}}$'nun, $A \setminus \mathfrak{p}$'nin görüntüsünde yerelleştirilmişidir; o görüntünün elemanları $B_{\mathfrak{q}}$'nun zaten tersinir elemanlarıdır, dolayısıyla bu, $B_{\mathfrak{q}}$'dur.
:::

::: lean prop:flt-base-change
:::

## Sadık düz modüller

::: definition def:flt-faithfully-flat (Sadık düz modül)
$M$ $A$-modülü düz ise ve her $N \ne 0$ $A$-modülü için $N \otimes_A M \neq 0$ ise $M$'ye **sadık düz modül** (faithfully flat module) denir. $B$ sadık düz bir $A$-modülü ise $A \to B$ halka homomorfizması sadık düzdür.
:::

::: lean def:flt-faithfully-flat
:::

$J \ne \emptyset$ olmak üzere serbest bir $A^{(J)}$ modülü sadık düzdür, çünkü $N \otimes_A A^{(J)} \cong N^{(J)}$'dir. Demek ki $A \to A[x]$ sadık düzdür. Sıfır modülü her halka üzerinde düzdür ve yalnızca sıfır halkası üzerinde sadık düzdür.

::: proposition prop:flt-faithful-module (Sadık düzlük için testler)
Düz bir $M$ $A$-modülü için aşağıdakiler denktir.

1. $M$ sadık düzdür.
2. $A$'nın her $\mathfrak{m}$ maksimal ideali için $\mathfrak{m}M \neq M$'dir.
3. $A$-modüllerinin bir $N' \xrightarrow{f} N \xrightarrow{g} N''$ dizisi, $N' \otimes_A M \to N \otimes_A M \to N'' \otimes_A M$ tam olduğu her durumda $N$'de tamdır.
:::

::: proof
*1, 2'yi gerektirir.* $M/\mathfrak{m}M \cong A/\mathfrak{m} \otimes_A M \ne 0$'dır.

*2, 1'i gerektirir.* $n \neq 0$, $N$'nin bir elemanı ve $I \neq A$, $an = 0$ olan bütün $a$'ların ideali olsun. O zaman $A/I \cong An \subseteq N$ olur. Bir $\mathfrak{m} \supseteq I$ maksimal ideali seçin. O zaman $IM \subseteq \mathfrak{m}M \ne M$'dir, dolayısıyla $An \otimes_A M \cong M/IM \neq 0$ olur. $M$ düz olduğundan bu modül $N \otimes_A M$'ye gömülür.

*1, 3'ü gerektirir.* $M$ düz olduğundan $M$ ile tensörlemek çekirdekleri, görüntüleri ve bölüm modüllerini korur. $gf$'nin $H$ görüntüsü için $H \otimes_A M \cong \operatorname{im}(gf \otimes 1) = 0$'dır, dolayısıyla $H = 0$ ve $\operatorname{im} f \subseteq \ker g$ olur. O zaman $(\ker g/\operatorname{im} f) \otimes_A M \cong \ker(g \otimes 1)/\operatorname{im}(f \otimes 1) = 0$'dır, dolayısıyla $\ker g = \operatorname{im} f$ olur.

*3, 1'i gerektirir.* $N \otimes_A M = 0$ ise $0 \to N \to 0$, $M$ ile tensörlendikten sonra tam olur. Demek ki kendisi tamdır ve $N = 0$ olur.
:::

::: lean prop:flt-faithful-module
:::

Halka homomorfizmaları için sadık düzlük, spektrumların dönüşümünün bir özelliğidir.

::: theorem thm:flt-faithful (Sadık düz halka homomorfizmaları)
Düz bir $\varphi : A \to B$ halka homomorfizması için aşağıdakiler denktir.

1. $\varphi$ sadık düzdür.
2. $A$'nın her $\mathfrak{m}$ maksimal ideali için $\mathfrak{m}B \ne B$'dir.
3. $\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$ örtendir.
:::

::: proof
@prop:flt-faithful-module gereğince 1. ve 2. maddeler denktir.

*1, 3'ü gerektirir.* $\mathfrak{p}$, $A$'nın bir asalı olsun. $k(\mathfrak{p}) \neq 0$ olduğundan $B \otimes_A k(\mathfrak{p})$ halkası sıfır değildir, dolayısıyla bir asal ideali vardır. @thm:lclz-fibre gereğince bu, $B$'nin $\mathfrak{p}$'nin üstünde bulunan bir asalını verir.

*3, 2'yi gerektirir.* $\mathfrak{q}$, $B$'nin $\mathfrak{m}$'nin üstünde bulunan bir asalı olsun. O zaman $\mathfrak{m}B \subseteq \mathfrak{q} \neq B$ olur.
:::

::: lean thm:flt-faithful
:::

::: corollary cor:flt-local-faithful (Düz yerel homomorfizmalar)
Yerel halkaların düz bir $A \to B$ yerel homomorfizması sadık düzdür, dolayısıyla $\operatorname{Spec} B \to \operatorname{Spec} A$ örtendir.
:::

::: proof
$\mathfrak{m}$ ve $\mathfrak{n}$ maksimal idealler olsun. O zaman $\mathfrak{m}B \subseteq \mathfrak{n} \neq B$'dir ve $\mathfrak{m}$, $A$'nın biricik maksimal idealidir. Demek ki @thm:flt-faithful teoreminin 2. maddesi geçerlidir.
:::

::: lean cor:flt-local-faithful
:::

Sonuç aşağı inmeyi verecektir. Karşıtı @exr:flt-local-faithful alıştırmasındadır.

::: example ex:flt-faithful (Tam sayılardan çıkan homomorfizmalar)
1. $\mathbb{Z} \to \mathbb{Q}$ düzdür ve her $p$ asalı için $p\mathbb{Q} = \mathbb{Q}$'dur. Demek ki @fig:flt-faithful içinde görüldüğü gibi sadık düz değildir.
2. $\mathbb{Z} \to \mathbb{Z}[\frac12] \times \mathbb{Z}[\frac13]$ düzdür. Spektrumun görüntüsü $D(2) \cup D(3) = \operatorname{Spec}\mathbb{Z}$'dir, dolayısıyla sadık düzdür. $\mathbb{Z}[\frac12]$ ve $\mathbb{Z}[\frac13]$ çarpanlarının hiçbiri öyle değildir.
3. $\mathbb{Z}[i]$, rankı $2$ olan serbest bir modül olduğundan $\mathbb{Z} \to \mathbb{Z}[i]$ sadık düzdür. Demek ki her $p$ asalının üstünde $\mathbb{Z}[i]$'nin bir asalı bulunur; bu, üstte bulunmanın (@thm:intx-lying-over) bu durumdaki hâlidir.
4. $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}/2$ spektrumlar üzerinde örtendir, ama düz olmadığından sadık düz değildir. Teorem yalnızca düz homomorfizmalardan söz eder.
:::

Sadık düz bir homomorfizma hiçbir şey kaybetmez. $\varphi : A \to B$ sadık düz ve $N$ bir $A$-modülü ise $N \to N \otimes_A B$, $n \mapsto n \otimes 1$ birebirdir. @prop:flt-faithful-module gereğince bunu $B$ ile tensörledikten sonra görmek yeter. $n \otimes b \mapsto n \otimes 1 \otimes b$ dönüşümünün $n \otimes c \otimes b \mapsto n \otimes cb$ sol tersi vardır, dolayısıyla birebirdir. $N = A/I$ için bu şunu söyler:
$$ \varphi^{-1}(IB) = I \quad \text{şu ideallerin her biri için: } I \text{, içinde bulunduğu halka: } A . $$ {#eq:flt-contract}
Özel olarak $\varphi$ birebirdir. Ayrıca $A$ üzerindeki, $B$ içinde bir çözümü olan bir $Px = c$ doğrusal sisteminin $A$ içinde de bir çözümü vardır. $m \times n$ büyüklüğünde bir $P$ matrisi için $N = A^m/PA^n$ alın. $c$'nin sınıfı $N \otimes_A B = B^m/PB^n$ içinde $0$ olur, dolayısıyla $N$ içinde $0$'dır.

::: check chk:flt-faithful
1. $\mathbb{Z} \to \mathbb{Z}_{(2)}$ sadık düz müdür? Hangi asallar görüntüde değildir?
2. $f \in A$ olsun. $A \to A_f$ ne zaman sadık düzdür?
3. $\mathbb{Z} \to \mathbb{Q}$ homomorfizması düz ve birebirdir. @eq:flt-contract eşitliğinin onun için geçersiz olduğunu gösterin.
:::
