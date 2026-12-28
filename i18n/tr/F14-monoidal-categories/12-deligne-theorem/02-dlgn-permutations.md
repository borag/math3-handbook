---
title: Tensör kuvvetlerinin permütasyonları
source: content/F14-monoidal-categories/12-deligne-theorem/02-dlgn-permutations.md
source_hash: "1bf8e0a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K^d \otimes K^d$'nin iki çarpanını takas edin. $e_i \otimes e_j$ taban vektörü ancak ve ancak $i = j$ ise sabit kalır. Demek ki takasın izi $d$, birim dönüşümün izi $d^2$'dir. Genel olarak $n$ çarpanın bir $w$ permütasyonu, $e_{i_1} \otimes \dots \otimes e_{i_n}$ taban vektörünü ancak ve ancak indis $w$'nin her devri üzerinde sabitse sabit bırakır. İz, $d$'nin, devirlerin sayısına eşit olan kuvvetidir. Bu, tabanı olmayan bir nesne için doğru mudur?

$X$, bir simetrik monoidal kategorinin bir nesnesi olsun. $i$ ve $i + 1$ yerlerindeki $\sigma_{X, X}$ simetrileri, $S_n$'nin $s_i$ üreteçlerinin bağıntılarını sağlar (@thm:brcr-symmetric-presentation). Demek ki $S_n$'den $X^{\otimes n}$'nin otomorfizmalarına, $s_i$'yi bu yerlerdeki simetriye gönderen tam olarak bir homomorfizma vardır. Onu $w \mapsto P_w$ olarak yazarız. $P_w$, $i$ yerindeki çarpanı $w(i)$ yerine taşır ve $P_v \circ P_w = P_{v w}$ olur. Paritesi tek olan doğru için $P_w = \operatorname{sgn}(w)$'dir.

## Bir ipi kapatmak

$X^{\otimes n}$'nin bir izini hesaplamak için ipleri birbiri ardına kapatırız. $\mathcal{C}$ bir pivotal kategori olsun. Bir $h \colon Z \otimes X \to Y \otimes X$ morfizmasının *kısmi izi* şudur:
$$ \operatorname{ptr}_X(h) = (1_Y \otimes \widetilde{\operatorname{ev}}_X) \circ (h \otimes 1_{X^*}) \circ (1_Z \otimes \operatorname{coev}_X) \colon Z \to Y . $$ {#eq:dlgn-partial-trace}

::: lemma lem:dlgn-partial-trace (Kısmi izin kuralları)
$h \colon Z \otimes X \to Y \otimes X$, bir pivotal kategorinin bir morfizması olsun.

1. $f \colon Z' \to Z$ için $\operatorname{ptr}_X(h \circ (f \otimes 1_X)) = \operatorname{ptr}_X(h) \circ f$ ve $g \colon Y \to Y'$ için $\operatorname{ptr}_X((g \otimes 1_X) \circ h) = g \circ \operatorname{ptr}_X(h)$ olur.
2. $Y = Z$ ise $\operatorname{tr}_r(h) = \operatorname{tr}_r(\operatorname{ptr}_X(h))$ olur.
3. Bir kompakt kapalı kategoride $\operatorname{ptr}_X(\sigma_{X, X}) = 1_X$'tir.
:::

::: proof
*Madde 1.* $f$ morfizması yalnızca birinci çarpan üzerinde etki eder, dolayısıyla yer değiştirme yasası gereğince $1 \otimes \operatorname{coev}_X$'in ötesine geçer. Aynısı $g$ ve $1 \otimes \widetilde{\operatorname{ev}}_X$ için de geçerlidir.

*Madde 2.* @eq:rgpv-dual-tensor ve @eq:rgpv-pivotal gereğince $Z \otimes X$'in dönüşleri iç içedir: $\operatorname{coev}_{Z \otimes X} = (1_Z \otimes \operatorname{coev}_X \otimes 1_{Z^*}) \circ \operatorname{coev}_Z$ ve $\widetilde{\operatorname{ev}}_{Z \otimes X} = \widetilde{\operatorname{ev}}_Z \circ (1_Z \otimes \widetilde{\operatorname{ev}}_X \otimes 1_{Z^*})$ olur. Bunları @eq:rgpv-trace içindeki $\operatorname{tr}_r(h)$'de yerine koyarız ve ortada @eq:dlgn-partial-trace ifadesini görürüz.

*Madde 3.* Altıgen $\sigma_{X, X \otimes X^*} = (1_X \otimes \sigma_{X, X^*}) \circ (\sigma_{X, X} \otimes 1_{X^*})$ der ve @eq:rgpv-symmetric-turns gereğince $\widetilde{\operatorname{ev}}_X = \operatorname{ev}_X \circ \sigma_{X, X^*}$'dır. Demek ki
$$ \operatorname{ptr}_X(\sigma_{X, X}) = (1_X \otimes \operatorname{ev}_X) \circ \sigma_{X, X \otimes X^*} \circ (1_X \otimes \operatorname{coev}_X) = (1_X \otimes \operatorname{ev}_X) \circ (\operatorname{coev}_X \otimes 1_X) = 1_X . $$
İkinci adım $\sigma$'nın doğallığıdır, sonuncusu ise @eq:rgpv-zigzag eşitliğidir.
:::

Kendisiyle çaprazlanan bir ip üzerindeki bir ilmek çekilip düzleştirilebilir.

::: proposition prop:dlgn-cycles (Bir permütasyonun izi devirleri sayar)
$\mathcal{C}$ bir kompakt kapalı kategori, $X$ bir nesne ve $t = \dim X \in \operatorname{End}(I)$ olsun. $w \in S_n$ için $\operatorname{cyc}(w)$, sabit noktalar da devir sayılmak üzere, $w$'nin devirlerinin sayısı olsun. O zaman
$$ \operatorname{tr}(P_w) = t^{\operatorname{cyc}(w)} . $$ {#eq:dlgn-cycles}
:::

::: proof
*Adım 1: bir devir.* $w = s_1 s_2 \cdots s_{n - 1}$, yani uzunluğu $n$ olan bir devir olsun. $v = s_1 \cdots s_{n - 2} \in S_{n - 1}$ yazın. O zaman $P_w = (P_v \otimes 1_X) \circ (1 \otimes \sigma_{X, X})$ olur. Son ipi kapatırız. $1 \otimes \sigma_{X, X}$'in solda kalan öbür ipleri bundan etkilenmez. @lem:dlgn-partial-trace içindeki madde 1 ve 3 gereğince
$$ \operatorname{ptr}_X(P_w) = P_v \circ (1 \otimes \operatorname{ptr}_X(\sigma_{X, X})) = P_v . $$
Madde 2 gereğince $\operatorname{tr}(P_w) = \operatorname{tr}(P_v)$ olur. Bunu bir ip kalana kadar yineleriz ve $\operatorname{tr}(P_w) = \operatorname{tr}(1_X) = t$ olur.

*Adım 2: bütün permütasyonlar.* $w$'nin devir uzunlukları $n_1, \dots, n_r$ olsun. $w$, ilk $n_1$ yer üzerinde adım 1'in devri, sonraki $n_2$ yer üzerinde adım 1'in devri olan ve böyle süren $w'$ permütasyonuna eşleniktir. $w = v w' v^{-1}$ ise @prop:rgpv-trace-rules içindeki madde 1 gereğince $\operatorname{tr}(P_w) = \operatorname{tr}(P_v P_{w'} P_v^{-1}) = \operatorname{tr}(P_{w'})$ olur. @thm:rgpv-symmetric-pivotal gereğince kategori küreseldir, dolayısıyla aynı önermenin madde 2'si gereğince bir tensör çarpımının izi izlerin çarpımıdır. Adım 1 gereğince $r$ çarpanın her biri $t$'dir.
:::

::: example ex:dlgn-four-factors (Dört çarpanın 24 permütasyonu)
$S_4$'te 4 devri olan bir permütasyon vardır, 6 transpozisyonun 3 devri, 11 permütasyonun 2 devri (8'inin türü $(3, 1)$, 3'ünün türü $(2, 2)$), 6'sının da bir devri vardır. İzlerin toplamı şudur:
$$ t^4 + 6 t^3 + 11 t^2 + 6 t = t(t + 1)(t + 2)(t + 3) . $$
Karakteristik 0'da $\frac{1}{24} \sum_w P_w$ simetrikleştiricisi bir idempotenttir ve izi $\binom{t + 3}{4}$'tür. $t = d$ için bu, $K^d$'nin dördüncü simetrik kuvvetinin boyutudur.
:::

## Bütün permütasyonların toplamı bir çarpımdır

İzlerin toplamı neden doğrusal çarpanlara ayrılır? Bunun nedeni, daha hiçbir iz almadan, grup cebirindeki bir özdeşliktir. *Jucys-Murphy elemanları* şunlardır:
$$ J_i = \sum_{j < i} (j \ \ i) \in K[S_n] , \qquad 1 \leq i \leq n , $$ {#eq:dlgn-jucys-murphy}
dolayısıyla $J_1 = 0$, $J_2 = (1 \ 2)$ ve $J_3 = (1 \ 3) + (2 \ 3)$ olur.

::: lemma lem:dlgn-product (Jucys-Murphy elemanlarının bir çarpımı)
Her $t \in K$ için $K[S_n]$ içinde şu eşitlik vardır:
$$ \sum_{w \in S_n} t^{\operatorname{cyc}(w)} \, w = (t + J_1)(t + J_2) \cdots (t + J_n) . $$ {#eq:dlgn-product}
:::

::: proof
$n$ üzerinde tümevarımla. $n = 1$ için her iki yan $t$'dir. $n > 1$ olsun ve $S_{n - 1} \subset S_n$, $n$'yi sabit bırakan permütasyonlar olsun. $w(n) = n$ olan bir $w$ permütasyonu $S_{n - 1}$'in bir elemanıdır ve bir devir olarak ayrıca $n$ sabit noktası vardır. $w(n) \neq n$ olan bir $w$ permütasyonu, $j < n$ ve $v \in S_{n - 1}$ olmak üzere, tam olarak bir yolla $w = v \, (j \ \ n)$ olarak yazılabilir: burada $j = w^{-1}(n)$'dir. $v$'nin $j \mapsto v(j)$'den geçen devri, $w$'de $j \mapsto n \mapsto v(j)$ olur. Demek ki $w$ ve $v$'nin devir sayıları aynıdır. Hepsi birlikte
$$ \sum_{w \in S_n} t^{\operatorname{cyc}(w)} \, w = \sum_{v \in S_{n - 1}} t^{\operatorname{cyc}(v)} \, v \, \Bigl( t + \sum_{j < n} (j \ \ n) \Bigr) = \Bigl( \sum_{v \in S_{n - 1}} t^{\operatorname{cyc}(v)} \, v \Bigr) (t + J_n) . $$
:::

$K[S_n]$'den $K$'ye giden $w \mapsto 1$ ve $w \mapsto \operatorname{sgn}(w) = (-1)^{n - \operatorname{cyc}(w)}$ homomorfizmaları $J_i$'yi $i - 1$'e ve $1 - i$'ye gönderir. Demek ki @eq:dlgn-product şunu verir:
$$ \sum_w t^{\operatorname{cyc}(w)} = \prod_{i = 1}^{n} (t + i - 1) , \qquad \sum_w \operatorname{sgn}(w) \, t^{\operatorname{cyc}(w)} = \prod_{i = 1}^{n} (t - i + 1) . $$ {#eq:dlgn-two-characters}
Bunlar $n!$'ye bölündüğünde, @eq:dlgn-half-powers içindeki gibi, $n$. simetrik ve dış kuvvetin boyutlarıdır.

::: check chk:dlgn-permutations
1. $S_6$'daki $w = (1 \ 3)(2 \ 5 \ 4)$ için $\operatorname{tr}(P_w)$'yi bulun.
2. $(t + J_1)(t + J_2)(t + J_3)$ çarpımını açın ve $(1 \ 2 \ 3)$'ün katsayısını bulun.
3. @prop:dlgn-cycles ispatı, kategorinin küresel olmasını nerede kullanır?
:::
