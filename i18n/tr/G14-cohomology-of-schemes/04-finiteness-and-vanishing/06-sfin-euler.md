---
title: "Euler karakteristiği"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/06-sfin-euler.md
source_hash: "af9c2b1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sıçrayan sayılar ve sıçramayan bir sayı

$\mathbb{P}^1_k$ üzerinde $\mathcal{O}(m)$'nin $h^0$ ve $h^1$ sayıları $m \geq 0$ için ve $m \leq -2$ için farklı kurallara uyar. Farkları tek bir kurala uyar.

| $m$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $2$ | $3$ |
| $h^1$ | $3$ | $2$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $h^0 - h^1$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |

@cor:cpsp-numbers sonucunda bütün $\mathbb{P}^n_k$'ler için aynısını gördük. Kısım 4.5, alterne toplamı has bir şema üzerindeki her koherent demet için kurmamıza izin verir.

::: definition def:sfin-euler (Euler karakteristiği) {lean="none: the definition uses the cohomology of coherent sheaves on schemes, which this library has not stated yet"}
$X$, bir $k$ cismi üzerinde has bir şema ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun. Burada **koherent demetin Euler karakteristiği** (Euler characteristic of a coherent sheaf) şu tam sayıdır:
$$ \chi(X, \mathcal{F}) = \sum_{i \geq 0} (-1)^i h^i(X, \mathcal{F}) , \qquad h^i(X, \mathcal{F}) = \dim_k H^i(X, \mathcal{F}) . $$ {#eq:sfin-euler}
$\chi(\mathcal{F})$ de yazarız.
:::

@thm:sfin-proper gereğince bütün $h^i$'ler sonludur ve sonlu sayıda olanı dışında hepsi $0$'dır. Sayı $k$'ye bağlıdır: $\mathbb{P}^1_{\mathbb{C}}$ üzerindeki $\mathcal{O}$'nun Euler karakteristiği $\mathbb{R}$ üzerinde $2$, $\mathbb{C}$ üzerinde $1$'dir.

::: proposition prop:sfin-euler (Euler karakteristiği için kurallar) {lean="none: the statement uses the cohomology of coherent sheaves on schemes, which this library has not stated yet"}
$X$ ve $X'$, bir $k$ cismi üzerinde has şemalar ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. $X$ üzerindeki koherent demetlerin bir $0 \to \mathcal{F}_1 \to \mathcal{F}_2 \to \cdots \to \mathcal{F}_r \to 0$ tam dizisi için $\sum_{j=1}^r (-1)^j\chi(\mathcal{F}_j) = 0$'dır. $r = 3$ için bu, $\chi(\mathcal{F}_2) = \chi(\mathcal{F}_1) + \chi(\mathcal{F}_3)$'tür.
2. Bir $K/k$ cisim genişlemesi için $\chi(X_K, \mathcal{F}_K) = \chi(X, \mathcal{F})$'dir.
3. $X'$ üzerindeki bir $\mathcal{G}$ koherent demeti için $\chi(X \times_k X', \mathcal{F} \boxtimes \mathcal{G}) = \chi(X, \mathcal{F})\,\chi(X', \mathcal{G})$'dir.
4. $k$ üzerinde bir $f : X \to X'$ sonlu morfizması için $\chi(X', f_\ast\mathcal{F}) = \chi(X, \mathcal{F})$'dir.
:::

::: proof

1. $r = 3$ için uzun tam kohomoloji dizisi, sonlu boyutlu uzayların sınırlı bir tam kompleksidir. @prop:chcx-euler gereğince boyutlarının alterne toplamı $0$'dır. Terimleri demetlere göre gruplar ve iddiayı elde ederiz. $r > 3$ için $\mathcal{N}$, $\mathcal{F}_{r-2} \to \mathcal{F}_{r-1}$'in görüntüsü olsun. Dizi, $0 \to \mathcal{F}_1 \to \cdots \to \mathcal{F}_{r-2} \to \mathcal{N} \to 0$ ve $0 \to \mathcal{N} \to \mathcal{F}_{r-1} \to \mathcal{F}_r \to 0$ dizilerine ayrılır. $r$ üzerinden tümevarımla alterne toplam $\pm(\chi(\mathcal{N}) - \chi(\mathcal{F}_{r-1}) + \chi(\mathcal{F}_r)) = 0$'dır. $r = 1$ ve $r = 2$ için iddia geçerlidir, çünkü izomorf demetlerin $\chi$'si aynıdır.

2. $X_K$ şeması $K$ üzerinde hastır. Bir cisim genişlemesi düzdür, dolayısıyla @thm:cech-flat-base-change gereğince $H^i(X_K, \mathcal{F}_K) \cong K \otimes_k H^i(X, \mathcal{F})$'dir. Boyutlar eşittir.

3. $a_i = h^i(X, \mathcal{F})$ ve $b_j = h^j(X', \mathcal{G})$ olsun. @thm:cech-kunneth gereğince sol taraf $\sum_{i,j} (-1)^{i+j}a_ib_j$'dir. Bu, $\bigl(\sum_i (-1)^ia_i\bigr)\bigl(\sum_j (-1)^jb_j\bigr)$'dir.

4. Bütün $h^i$'ler @cor:cech-affine-morphism gereğince uyuşur.
:::

Örneğin $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ üzerinde $\chi(\mathcal{O}(a, b)) = (a + 1)(b + 1)$, 3. maddeden çıkar. 1\. madde $\chi$'yi hesaplamayı kolaylaştırır: yalnızca bir dizideki demetlere ihtiyacımız vardır, hiçbir bağlantı dönüşümüne yoktur. $X$, $\mathbb{P}^n_k$'nin bir kapalı alt şeması ise @thm:sfin-serre şunu verir:
$$ \chi(X, \mathcal{F}(m)) = h^0(X, \mathcal{F}(m)) \quad \text{bütün büyük değerler için: } m . $$ {#eq:sfin-euler-large}
Demek ki $\chi$, büyük derecelerdeki kesitleri sayar. Bölüm 9, onun $m$'nin bir polinomu olduğunu gösterir.

## Aritmetik cins

::: definition def:sfin-arithmetic-genus (Aritmetik cins) {lean="none: the definition uses the cohomology of coherent sheaves on schemes, which this library has not stated yet"}
$X$, bir $k$ cismi üzerinde, boyutu $n$ olan, boş olmayan bir has şema olsun. $X$'in **aritmetik cins**i (arithmetic genus) şudur:
$$ p_a(X) = (-1)^n\bigl(\chi(X, \mathcal{O}_X) - 1\bigr) . $$ {#eq:sfin-arithmetic-genus}
:::

$X$ bir eğri olsun; bu, burada $n = 1$ demektir. @thm:shfc-vanishing gereğince $i > 1$ için $H^i(X, \mathcal{O}_X) = 0$'dır. Demek ki $p_a(X) = 1 - h^0(\mathcal{O}_X) + h^1(\mathcal{O}_X)$'dir. $H^0(X, \mathcal{O}_X) = k$ ise $p_a(X) = h^1(X, \mathcal{O}_X)$'dir.

::: example ex:sfin-plane-curves (Düzlem eğrileri ve uzaydaki yüzeyler)
$F \neq 0$, üç değişkenli, derecesi $d \geq 1$ olan bir form ve $X = V_+(F) \subset \mathbb{P}^2_k$ olsun. @prop:cpsp-hypersurface gereğince $h^0(\mathcal{O}_X) = 1$'dir ve
$$ p_a(X) = h^1(\mathcal{O}_X) = \binom{d-1}{2} . $$ {#eq:sfin-plane-genus}
Bu, $d = 1, 2, 3, 4, 5$ için $0, 0, 1, 3, 6$'dır. $X$ eğrisi tekil, indirgenebilir ya da indirgenmemiş olabilir: yalnızca $d$ işe karışır (@fig:sfin-genus). Özel olarak $x^2 = 0$ çift katlı doğrusu için, pürüzsüz bir konikte olduğu gibi, $p_a = 0$'dır.

Dört değişkenli, derecesi $d$ olan bir form ve onun $X \subset \mathbb{P}^3_k$ yüzeyi için $\chi(\mathcal{O}_X) = 1 + \binom{d-1}{3}$ elde ederiz. Bu, $d = 2, 3, 4, 5$ için $1, 1, 2, 5$'tir ve $p_a(X) = \binom{d-1}{3}$'tür.
:::

::: figure fig:sfin-genus {fig=g14-sfin-genus width=1.0}
Derecesi $4$ olan, hepsinin $p_a$'sı $3$ olan üç düzlem eğrisinin gerçek noktaları. Solda: pürüzsüz bir eğri. Ortada: üç katlı bir noktası olan $(x^2 + y^2)^2 = x^3 - 3xy^2$. Sağda: dört noktada kesişen iki elips.
:::

::: example ex:sfin-three-leaves (Üç yapraklı eğri)
$X$, @fig:sfin-genus içindeki ortadaki eğri olsun, $\mathbb{C}$ üzerinde. $t = y/x$ ile şu parametrizasyonu elde ederiz:
$$ x = \frac{1 - 3t^2}{(1 + t^2)^2} , \qquad y = \frac{t(1 - 3t^2)}{(1 + t^2)^2} . $$
Bu, $\nu : \mathbb{P}^1 \to X$ normalleştirmesidir. $\mathcal{T}$, birebir $\mathcal{O}_X \to \nu_\ast\mathcal{O}_{\mathbb{P}^1}$ dönüşümünün koçekirdeği olsun. Desteği tekil noktalardadır, dolayısıyla $\chi(\mathcal{T}) = h^0(\mathcal{T})$'dir. @prop:sfin-euler önermesinin 1. ve 4. maddeleri gereğince
$$ h^0(\mathcal{T}) = \chi(\mathcal{O}_{\mathbb{P}^1}) - \chi(\mathcal{O}_X) = 1 - (1 - 3) = 3 . $$
Bu sayıyı üç katlı noktada görebiliriz. $\mathbb{P}^1$'in üç noktası onun üzerindedir. $X$ üzerindeki bir fonksiyonun orada tek bir değeri vardır ve bu $2$ koşuldur. $x$ ve $y$'ye göre bir fonksiyonun doğrusal kısmının yalnızca $2$ katsayısı vardır, ama üç dalın birlikte $3$ eğimi vardır. Bu, $1$ koşul daha demektir ve $2 + 1 = 3$'tür. Demek ki $X$'in başka tekil noktası yoktur.
:::

$X$'in normalleştirmesi için $p_a = 0$'dır. Demek ki $X$'in aritmetik cinsi, aynı fonksiyon cismine sahip bir pürüzsüz eğrinin cinsi değildir. Tekil noktaları görür. Bu bir güçtür: $F$'nin katsayıları değiştiğinde pürüzsüz eğri tekil olabilir, $p_a$ ise aynı kalır. Birçok ailede sabittir ve Bölüm 8 bunun nedenini söyler.

## Negatif değerler

$X$, iki $X_1$ ve $X_2$ eğrisinin ayrık birleşimi olsun. O zaman $\chi(\mathcal{O}_X) = \chi(\mathcal{O}_{X_1}) + \chi(\mathcal{O}_{X_2})$'dir, dolayısıyla
$$ p_a(X) = p_a(X_1) + p_a(X_2) - 1 . $$ {#eq:sfin-disjoint}
İki ayrık doğru için bu, $-1$'dir.

::: example ex:sfin-skew (İki aykırı doğru)
$\mathbb{P}^3_k$'de $L_1 = V_+(x_0, x_1)$ ve $L_2 = V_+(x_2, x_3)$, $X = L_1 \cup L_2$ ve $\mathcal{I}$ onun ideal demeti olsun. $\mathcal{O}_X(m)$'nin kesitleri, ikisinin de derecesi $m$ olmak üzere, $x_2, x_3$'e göre bir form ile $x_0, x_1$'e göre bir formun çiftleridir. $m \geq 1$ için her çift, iki formun toplamının kısıtlamasıdır. $m = 0$ için sabitlerin çiftleri $k^2$'yi oluşturur ve yalnızca $(c, c)$ çiftleri $S_0 = k$'den gelir. @eq:sfin-gap gereğince
$$ h^1(\mathcal{I}(m)) = \begin{cases} 1 & \text{eğer } m = 0 , \\ 0 & \text{eğer } m \neq 0 . \end{cases} $$ {#eq:sfin-skew}
Eksik sınıf, @fig:sfin-skew içindeki gibi, $L_1$ üzerinde $0$, $L_2$ üzerinde $1$ olan $f$ fonksiyonudur.
:::

::: example ex:sfin-double-line ($p_a = -1$ olan bir çift katlı doğru)
Şimdi $X$, $\mathbb{P}^3_k$'de $x_0^2, x_0x_1, x_1^2$ ve $x_0x_2 - x_1x_3$ ile verilsin. İndirgenmiş alt şeması $L = L_1$ doğrusudur. $\mathcal{N}$, $X$'te $L$'nin ideal demeti olsun. O zaman $\mathcal{N}^2 = 0$'dır, dolayısıyla $\mathcal{N}$ bir $\mathcal{O}_L$-modülüdür. $x_0$ ve $x_1$ ile, tek bir $x_2x_0 = x_3x_1$ bağıntısıyla üretilir. Bu, şu tam diziyi verir:
$$ 0 \to \mathcal{O}_L(-2) \xrightarrow{(x_2, -x_3)} \mathcal{O}_L(-1)^2 \to \mathcal{N} \to 0 . $$
$\mathcal{O}_L(-1)^2$'den $\mathcal{O}_L$'ye $(a, b) \mapsto ax_3 + bx_2$ dönüşümü örtendir ve çekirdeği aynıdır. Demek ki $\mathcal{N} \cong \mathcal{O}_L$ ve $\chi(\mathcal{O}_X) = \chi(\mathcal{O}_L) + \chi(\mathcal{N}) = 2$'dir. Bu yüzden $p_a(X) = -1$'dir; bu, iki aykırı doğrunun değeridir. Bir düzlemdeki çift katlı doğru için $p_a = 0$'dır. Demek ki $p_a$ yalnızca $X_{\mathrm{red}}$'e değil, nilpotent fonksiyonlara da bağlıdır.
:::

::: check chk:sfin-euler

1. Kısım 4.1'in rasyonel kuartiğinin ideal demeti için $\chi(\mathcal{I}(m))$'yi bulun. $m = 2$'yi $h^i(\mathcal{I}(2))$ sayılarıyla karşılaştırın.
2. $X_1$ ve $X_2$, $k$ üzerinde, $H^0 = k$ olan ve cinsleri $p_a = g_1$ ve $g_2$ olan eğriler olsun. $X_1 \times_k X_2$'nin $\chi(\mathcal{O})$'sunu ve $p_a$'sını bulun.
3. $V_+(F)$ ve $V_+(G)$, dereceleri $d$ ve $e$ olan düzlem eğrileri olsun. Kesiştiklerini @eq:sfin-plane-genus ve @eq:sfin-disjoint eşitliklerinden gösterin.
:::
