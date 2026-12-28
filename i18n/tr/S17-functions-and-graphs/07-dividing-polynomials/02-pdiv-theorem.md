---
title: Bölme teoremi
source: content/S17-functions-and-graphs/07-dividing-polynomials/02-pdiv-theorem.md
source_hash: "9719f85e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$$ 47 = 5 \cdot 9 + 2 \qquad \text{ve} \qquad 47 = 5 \cdot 8 + 7 $$
eşitliklerinin ikisi de doğrudur. Ama yalnızca birincisi, 47'nin 5'e kalanlı bölünmesidir. İkincisinde 7, 5'ten küçük değildir, bu yüzden artan kısma bir 5 daha sığar (@fig:pdiv-number-line). Doğal sayılarda kural şudur: kalan en az 0'dır ve bölenden küçüktür. Bu kurala uyan yalnızca bir bölüm ve bir kalan vardır.

::: figure fig:pdiv-number-line {fig=s17-pdiv-number-line width=1}
47'yi 5'lik sıçramalarla yazmanın iki yolu. Dokuz sıçrama 2 bırakır ve bu 5'ten küçüktür. Sekiz sıçrama 7 bırakır ve 7'ye bir sıçrama daha sığar.
:::

Polinomlarda artan kısmın büyüklüğü, onun derecesidir. Bu kısımda, Kısım 1'deki kuralın, cevabı hangi yöntemle bulursak bulalım tek bir cevap verdiğini ispatlıyoruz.

## Bölüm ve kalan

::: definition def:pdiv-quotient (Bölüm ve kalan)
$p$ ve $d$ polinom olsun ve $d \ne 0$ olsun. $q$ ve $r$ polinomları şu koşulu sağlasın:
$$ p = d\,q + r, \qquad r = 0 \ \text{ ya da } \ \text{(derece } r) < (\text{derece } d). $$
O zaman $q$, $p$'nin $d$'ye bölünmesinin **bölüm**ü, $r$ ise **kalan**ıdır. $p$'ye *bölünen*, $d$'ye *bölen* diyoruz. $r = 0$ ise $p$, $d$'ye tam bölünür (kalansız bölünür) ve $d$, $p$'nin bir çarpanıdır. Okulda $p(x)$ polinomunun derecesi $\operatorname{der}[p(x)]$ ile gösterilir; buna göre koşul $\operatorname{der}[r(x)] < \operatorname{der}[d(x)]$ olur.
:::

Kalan bir sayı olabilir; Kısım 1'deki ilk bölmenin kalanı 3 gibi. Derecesi 2 olan bir bölen için kalanın derecesi 1 olabilir; @ex:pdiv-long-examples[(b)] içindeki $7 - 2x$ kalanı gibi.

::: example ex:pdiv-not-remainder
$$ x^3 - 2x^2 - 5x + 6 = (x - 2)\left(x^2 - 4\right) + (-x - 2) $$
eşitliği her $x$ için doğrudur. Ama $-x - 2$, $x - 2$'ye bölmenin kalanı değildir, çünkü derecesi olan 1, $x - 2$'nin derecesi olan 1'den küçük değildir. Yani $x^2 - 4$ bölüm değildir. Bölüm $x^2 - 5$, kalan $-4$'tür.
:::

@fig:pdiv-graphs kalanı iki grafik arasındaki fark olarak gösteriyor. $p = d\,q + r$ ise $p$'nin grafiği, her $x$ sayısı üzerinde, $d\,q$'nun grafiğinin $r(x)$ kadar yukarısındadır ($r(x) < 0$ ise altındadır).

::: figure fig:pdiv-graphs {fig=s17-pdiv-graphs width=1}
(a) $p(x) = x^3 - 2x^2 - 5x + 6$ ve $(x - 2)\left(x^2 - 5\right)$ grafikleri. Kalan $-4$'tür, bu yüzden birinci grafik, ikincinin 4 birim aşağı ötelenmiş hâlidir. (b) $2x^3 - 3x^2 + 4$ ve $\left(x^2 + 1\right)(2x - 3)$ grafikleri. Kalan $7 - 2x$'tir, bu yüzden fark $x$ ile değişir: $x = -0.5$ için 8, $x = 2$ için 3'tür.
:::

## Bölme teoremi

::: theorem thm:pdiv-division (Bölme teoremi)
$p$ ve $d$ polinom olsun ve $d \ne 0$ olsun. O zaman şu koşulu sağlayan $q$ ve $r$ polinomları vardır:
$$ p = d\,q + r, \qquad r = 0 \ \text{ ya da } \ \text{(derece } r) < (\text{derece } d). $$
Böyle yalnızca bir $q$, $r$ ikilisi vardır.
:::

::: proof
Varlık, yazılı bölmeden gelir. @prop:pdiv-stops gereğince $p$'yi $d$'ye yazılı bölmeyle böldüğümüzde yöntem durur ve sonunda $p = d\,q + r$ olur; burada $r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçüktür.

Teklik için $n$, $d$'nin derecesi olsun ve iki ikilinin de koşulu sağladığını varsayalım:
$$ p = d\,q_1 + r_1 \qquad \text{ve} \qquad p = d\,q_2 + r_2, $$
burada $r_1$ ve $r_2$'nin her biri ya 0'dır ya da derecesi $n$'den küçüktür. İki eşitliği çıkarırsak $0 = d\,(q_1 - q_2) + r_1 - r_2$ buluruz, yani
$$ d\,(q_1 - q_2) = r_2 - r_1. $$
$q_1 \ne q_2$ olsun. O zaman $q_1 - q_2 \ne 0$ olur. @prop:poly-degree-product gereğince sol taraf 0 değildir ve derecesi $n + (\text{derece } q_1 - q_2)$'dir; bu da en az $n$'dir. Sağ tarafta $r_1$ ve $r_2$'nin derecesi $n$ ya da daha büyük olan terimi yoktur, bu yüzden @prop:poly-degree-sum gereğince $r_2 - r_1$ ya 0'dır ya da derecesi $n$'den küçüktür. İki taraf eşit olamayacağından bu durum imkânsızdır.

O hâlde $q_1 = q_2$. Bu durumda sol taraf $d \cdot 0 = 0$ olur, dolayısıyla $r_2 - r_1 = 0$ ve $r_1 = r_2$ bulunur.
:::

Tekliğin bir yararı vardır. Doğru dereceden bir kalanla $p = d\,q + r$ veren her yöntem, bölümü ve kalanı verir. Onları tahmin bile edebiliriz.

::: example ex:pdiv-guess
$x^4 + 1$'in $x^2 + 1$'e bölümünü ve kalanını bulun. $\left(x^2 + 1\right)\left(x^2 - 1\right) = x^4 - 1$ olduğunu biliyoruz. Yani
$$ x^4 + 1 = \left(x^2 + 1\right)\left(x^2 - 1\right) + 2. $$
2 sayısının derecesi 0'dır ve bu 2'den küçüktür. @thm:pdiv-division gereğince bölüm $x^2 - 1$, kalan 2'dir.
:::

::: pitfall pit:pdiv-remainder-degree
Kalan kuralı derecelerle ilgilidir. $x^2 + 1$'e böldüğünüzde $7 - 2x$ gibi bir kalan doğrudur. $x + 2$'ye böldüğünüzde kalan bir sayı olmalıdır: $x + 5$ bulduysanız bir adım erken durmuşsunuzdur.
:::

## Bölümün derecesi

Bölünenin derecesi bölenin derecesinden küçükse yapılacak bir şey yoktur: $p = d \cdot 0 + p$ olduğundan bölüm 0, kalan $p$'dir. Diğer durumda bölümün derecesi, derecelerin farkıdır.

::: proposition prop:pdiv-quotient-degree (Bölümün derecesi)
$p$ ve $d$, 0 olmayan polinomlar olsun; dereceleri $k$ ve $n$, baş katsayıları $a$ ve $b$ olsun. $q$, $p$'nin $d$'ye bölümü olsun.

1. $k < n$ ise $q = 0$ ve kalan $p$'dir.
2. $k \ge n$ ise $q$'nun derecesi $k - n$, baş katsayısı $\frac{a}{b}$'dir.
:::

::: proof
1. $p = d \cdot 0 + p$ eşitliği doğrudur ve $p$'nin derecesi $k < n$'dir. Yani $q = 0$ ve $r = p$ bir bölüm ve bir kalandır; @thm:pdiv-division içindeki teklik gereğince tek olanlar bunlardır.

2. $r$ kalan olsun. O zaman $p - r = d\,q$ olur. $r$ ya 0'dır ya da derecesi $n$'den küçüktür ve $n \le k$'dir. Yani $r$'nin derecesi $k$ olan terimi yoktur ve $p - r$'nin baş terimi de $p$'ninki gibi $ax^k$'dir. Özellikle $d\,q = p - r \ne 0$ olduğundan $q \ne 0$ bulunur. @prop:poly-degree-product gereğince $d\,q$'nun derecesi $n + (\text{derece } q)$'dur ve baş katsayısı, $q$'nun baş katsayısının $b$ katıdır. Bunlar $k$ ve $a$ olmalıdır. Yani $q$'nun derecesi $k - n$, baş katsayısı $\frac{a}{b}$'dir.
:::

## Tam sayı katsayılar

@ex:pdiv-long-examples[(c)] içinde $x^2 + 1$'in $2x + 1$'e bölünmesi kesirli bir bölüm verdi. Kesirler, bölenin 2 olan baş katsayısından geldi.

::: definition def:pdiv-monic (Monik polinom)
Baş katsayısı 1 olan polinoma **monik** denir.
:::

Yani $x - 3$, $x^2 + 1$ ve $x^3 - 2x^2 - 5x + 6$ monik polinomlardır. $2x - 1$ ve $-x^2 + 4$ monik değildir; baş katsayısı olmayan 0 polinomu da monik değildir.

::: proposition prop:pdiv-integer (Monik bölen tam sayıları korur)
$p$ ve $d$, katsayıları tam sayı olan polinomlar olsun ve $d$ monik olsun. O zaman $p$'nin $d$'ye bölümünün ve kalanının katsayıları tam sayıdır.
:::

::: proof
$p$'yi $d$'ye yazılı bölmeyle bölelim. Başlangıçta ara kalan $r = p$'dir ve katsayıları tam sayıdır. Bir adımdan önce $r$'nin katsayılarının tam sayı olduğunu ve baş teriminin $ax^k$ olduğunu varsayalım. O zaman $a$ bir tam sayıdır. $d$'nin baş terimi $x^n$'dir, bu yüzden bölümün yeni terimi $m = \frac{a}{1}x^{k - n} = ax^{k - n}$ olur ve katsayısı tam sayıdır. $m\,d$ çarpımının katsayıları tam sayıdır, çünkü her katsayısı tam sayı çarpımlarının toplamıdır. Yani yeni ara kalan $r - m\,d$ de tam sayı katsayılıdır.

Böylece her ara kalanın ve bölümün her yeni teriminin katsayıları tam sayıdır. @thm:pdiv-division gereğince sonuçtaki $q$ ve $r$, bölüm ve kalandır.
:::

Koşul yeterlidir ama gerekli değildir: $2x - 1$ monik olmadığı hâlde $6x^3 + x^2 - 4x + 1 = (2x - 1)\left(3x^2 + 2x - 1\right)$ olur. Bölüm 9, tam sayı katsayılı polinomların köklerini bulmak için @prop:pdiv-integer önermesini kullanır.

::: check chk:pdiv-theorem
1. $x^3 + x = \left(x^2 + 1\right) \cdot x + 0$ eşitliği, bölme teoreminin koşullarını sağlar mı? $x^3 + x$'in $x^2 + 1$'e bölümü ve kalanı nedir?
2. $x^4 + 3$'ün $x^2 - 1$'e bölümünü ve kalanını yazılı bölme yapmadan bulun.
3. Derecesi 7 ve baş katsayısı 6 olan bir polinom, derecesi 3 ve baş katsayısı 2 olan bir polinoma bölünüyor. Bölümün derecesini ve baş katsayısını verin.
4. $x + 5$, $x^2 + 1$'e bölmenin kalanı olabilir mi? $x - 1$'e bölmenin kalanı olabilir mi?
:::
