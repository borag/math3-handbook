---
title: "π'nin basamakları"
source: content/N16-ergodic-theory/06-continued-fraction-digits/01-gkm-opening.md
source_hash: "52ab21f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x = \pi - 3 = 0.141593$ alın. $\frac1x$'in tam kısmı $7$, geri kalanı $\frac1x - 7 = 0.062513$'tür. Aynısını geri kalanla yapın ve böyle sürdürün. Demek ki $7, 15, 1, 292, \dots$ sayıları bir dönüşümün yörüngesinden okunur.

::: definition def:gkm-map (Gauss dönüşümü)
$G(0) = 0$ ve aşağıdaki eşitlikle verilen $G : [0, 1) \to [0, 1)$ dönüşümüne **sürekli kesirlerin Gauss dönüşümü** (Gauss map of continued fractions) denir:
$$ Gx = \frac1x - \Big\lfloor \frac1x \Big\rfloor \qquad (0 < x < 1) . $$ {#eq:gkm-map}
$0 < x < 1$ için $x$'in ilk basamağı $a_1(x) = \lfloor 1/x \rfloor$'tir. $G^{n-1}x \ne 0$ olduğu sürece $n$ numaralı basamak $a_n(x) = a_1(G^{n-1}x)$'tir.
:::

@eq:gkm-map gereğince $x = \frac{1}{a_1 + Gx}$'tir. Bunu tekrar tekrar kendi içine yerleştirir ve şunu elde ederiz:
$$ x = \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{\ddots + \cfrac{1}{a_n + G^n x}}}} . $$ {#eq:gkm-expansion}
Bu, $x$'in sürekli kesridir ve $x = [0; a_1, a_2, a_3, \dots]$ yazarız. $a_n$ sayılarına kısmi bölümler de denir. Biz basamak diyoruz, çünkü $G$ dönüşümü onları kaydırır:
$$ G[0; a_1, a_2, a_3, \dots] = [0; a_2, a_3, a_4, \dots] . $$ {#eq:gkm-shift}

::: example ex:gkm-pi (Pi'nin ilk basamakları)
$x = \pi - 3$ ile başlayın. Yörünge ve basamaklar şunlardır:

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $G^{n-1}x$ | 0.141593 | 0.062513 | 0.996594 | 0.003417 | 0.634591 |
| $a_n$ | 7 | 15 | 1 | 292 | 1 |

$\pi$'nin basamaklarını $3$'ten sonra sayarız, dolayısıyla $a_1 = 7$'dir.
:::

## Hangi noktaların basamakları vardır?

$x$ irrasyonelse $Gx$ de irrasyoneldir. Yörünge hiçbir zaman $0$'a gelmez ve $x$'in sonsuz çoklukta basamağı vardır. $0 < b < d$ doğal sayılarıyla $x = \frac bd$ ise $Gx = \frac rb$'dir; burada $r$, $d$'nin $b$ ile bölümünden kalandır. Bu, Öklid algoritmasının bir adımıdır. Paydalar küçülür, dolayısıyla bir $G^n x$, $0$ olur ve basamaklar durur.

$X$, $(0, 1)$'deki irrasyonel sayıların kümesi olsun. Rasyonel sayılar sayılabilirdir, dolayısıyla $m(X) = 1$'dir. $y \in X$'in ters görüntüleri, $k = 1, 2, \dots$ için, $X$'teki $\frac{1}{k + y}$ sayıları olduğundan, $G$ dönüşümü $X$'i $X$'in üzerine gönderir. Pozitif tam sayıların her dizisi tek bir $x \in X$'e aittir (@prop:gkm-expansion). Demek ki $X$ üzerinde $G$ dönüşümü, basamak dizileri üzerindeki @eq:gkm-shift kaydırmasıdır.

## Sorular

İlk basamak, $(\frac{1}{k+1}, \frac1k]$'deki $x$'ler için $k$'dir; $k = 1$ için $1$ noktası dışarıda kalır. Demek ki rastgele bir $x$ için ilk basamağın $1$ olma olasılığı $\frac12$'dir. Ama @fig:gkm-opening içinde $1$ basamağının oranı $0.5$'in değil, $0.415$'in yakınındadır. Bunun nedeni $G$'nin uzunluğu korumamasıdır.

Gauss 1812'de Laplace'a bir mektupta $G^n x$'in limit yasasını verdi [@shallit1992]. Bundan üç soru çıkar. Hangi sayılar yasanın oranlarını taşır? $G^n x$'in dağılımı limitine ne kadar hızlı gelir? Basamaklar ne kadar büyür? Ergodik teorem birinci soruyu “hemen hemen hepsi” diye yanıtlar.

Yasa bazı sayılar için geçerli değildir. $e$ sayısı $[2; 1, 2, 1, 1, 4, 1, 1, 6, 1, 1, 8, \dots]$'dir ve basamaklarının üçte ikisi $1$'dir [@euler1744].

::: check chk:gkm-opening
1. $\frac{5}{13}$'ün basamaklarını $G$ dönüşümüyle hesaplayın. Sonda ne olur?
2. $a_1(x) = 3$ olsun. $x$ hangi sayılar arasındadır?
3. $Gx = x$ ve $a_1(x) = 1$ olan bir $x$ bulun.
:::
