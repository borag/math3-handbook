---
title: "Weierstrass noktaları"
source: content/G6-riemann-surfaces/06-riemann-roch/06-rroc-weierstrass.md
source_hash: "08b639fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük $n$ için, biricik kutbu $p$'de olan ve bu kutbun mertebesi tam olarak $n$ olan bir fonksiyon vardır. Küçük $n$ için bazı mertebeler eksiktir. Hangilerinin eksik olduğu $p$'ye bağlı olabilir ve bu, $X$'in sonlu sayıda noktasını öne çıkarır.

## Boşluklar

::: definition def:rroc-gap (Boşluk)
$p \in X$ olsun. $l(np) = l((n - 1)p)$ ise, yani $X$ üzerinde, $p$'de mertebesi tam olarak $n$ olan bir kutbu olan ve başka kutbu olmayan hiçbir meromorf fonksiyon yoksa, $n \geq 1$ tam sayısına $p$'de bir **Weierstrass boşluğu** (Weierstrass gap) denir. $p$'deki boşlukların artan listesine $p$'deki **boşluk dizisi** (gap sequence) denir.
:::

::: lean def:rroc-gap
:::

$p$'deki kutuplarının mertebeleri $m$ ve $n$ olan fonksiyonların çarpımının mertebesi $m + n$ olan bir kutbu vardır. Demek ki boşluk olmayan $n \geq 0$ sayıları toplama altında kapalıdır. Bunlar $p$'deki *kutup mertebeleri yarı grubunu* oluşturur. $y^2 = x^5 - 1$ üzerinde $\infty$'da bu yarı grubu, $x$ ve $y$'nin kutup mertebeleri olan $2$ ve $5$ üretir (@fig:rroc-semigroup).

::: figure fig:rroc-semigroup {fig=g6-rroc-semigroup width=0.85}
$y^2 = x^5 - 1$ üzerindeki, başka kutbu olmayan fonksiyonların $\infty$'daki kutup mertebeleri. Dolu noktalar, her biri için bir fonksiyonla birlikte, ortaya çıkan mertebelerdir. İçi boş iki nokta $1$ ve $3$ boşluklarıdır.
:::

::: proposition prop:rroc-gaps (Boşluklar ve diferansiyeller) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
$p \in X$ olsun.

1. Bir $n \geq 1$ tam sayısı ancak ve ancak $X$ üzerinde $p$'deki mertebesi $n - 1$ olan bir holomorf diferansiyel varsa $p$'de bir boşluktur.
2. $p$'de tam olarak $g$ boşluk vardır ve bunlar $1$ ile $2g - 1$ arasında yer alır. $g \geq 1$ ise $1$ bir boşluktur.
:::

::: proof
1. @eq:rroc-riemann-roch eşitliğinin $np$ için ve $(n - 1)p$ için olan biçimlerinin farkı şudur:
$$ \big( l(np) - l((n - 1)p) \big) + \big( l(K - (n - 1)p) - l(K - np) \big) = 1 . $$ {#eq:rroc-gap-step}
İki parantezin her biri $0$ ya da $1$'dir. Demek ki $n$ ancak ve ancak ikinci parantez $1$ ise bir boşluktur. @eq:rroc-omega-dimension gereğince bu, $\Omega((n - 1)p) \neq \Omega(np)$ demektir. $n \geq 1$ olduğundan, birinci uzayda olup ikincide olmayan bir diferansiyel holomorftur ve $p$'deki mertebesi $n - 1$'dir.
2. @lem:rroc-products içindeki gibi, $\Omega(X)$'in sıfırdan farklı elemanlarının $p$'de tam olarak $\dim \Omega(X) = g$ farklı mertebesi vardır. Her mertebe en az $0$ ve en çok $2g - 2$'dir, çünkü sıfırdan farklı bir holomorf diferansiyelin, katlılıklarıyla sayıldığında, $2g - 2$ sıfırı vardır. $g \geq 1$ için $0$ mertebesi @prop:rroc-canonical gereğince ortaya çıkar.
:::

Örneğin $y^2 = x^5 - 1$ üzerinde $\infty$'da, @ex:rroc-pairing gereğince, $x \, dx/y$ diferansiyelinin mertebesi $0$, $dx/y$'nin mertebesi $2$'dir. Bu, $1$ ve $3$ boşluklarını yeniden verir.

Beklenen boşluk listesi $1, 2, \dots, g$'dir.

::: definition def:rroc-weierstrass-point (Weierstrass noktası) {lean="none: the definition compares the gaps with the numbers 1 to g, where g is the genus, which Mathlib does not have"}
Boşlukları $1, 2, \dots, g$ sayıları olmayan bir $p \in X$ noktasına **Weierstrass noktası** (Weierstrass point) denir.
:::

::: definition def:rroc-weight (Ağırlık)
$n_1 < n_2 < \dots < n_g$, $p$'deki boşluklar olsun. $p$'nin *ağırlığı* şudur:
$$ w(p) = \sum_{i = 1}^{g} (n_i - i) = \sum_{i = 1}^{g} n_i - \frac{g(g + 1)}{2} . $$ {#eq:rroc-weight}
:::

::: lean def:rroc-weight
:::

$n_i \geq i$ olduğundan $w(p) \geq 0$'dır ve $w(p) > 0$ ancak ve ancak $p$ bir Weierstrass noktasıysa doğrudur. $g = 0$ için boşluk yoktur, $g = 1$ için ise biricik boşluk $1$'dir. Demek ki cinsi $0$ ve $1$ olan yüzeylerin Weierstrass noktası yoktur. $g \geq 2$ için $p$ ancak ve ancak $l(gp) \geq 2$ ise, yani sabit olmayan bir fonksiyonun biricik kutbu $p$'de ve mertebesi en çok $g$ ise bir Weierstrass noktasıdır. Bütün öteki noktalarda @thm:hodg-functions-exist teoreminin $g + 1$ mertebesi mümkün olanın en iyisidir.

## Toplam ağırlık

::: theorem thm:rroc-weierstrass-weight (Weierstrass noktalarının toplam ağırlığı) {lean="none: the proof uses the Riemann-Roch theorem and a Wronskian of holomorphic differentials, which Mathlib does not have"}
Cinsi $g$ olan kompakt bir $X$ Riemann yüzeyi üzerinde yalnızca sonlu sayıda nokta Weierstrass noktasıdır ve
$$ \sum_{p \in X} w(p) = g^3 - g . $$ {#eq:rroc-total-weight}
Özel olarak, cinsi $g \geq 2$ olan her yüzeyin bir Weierstrass noktası vardır.
:::

::: proof
$g = 0$ için iki taraf da $0$'dır. $g \geq 1$ olsun ve $\omega_1, \dots, \omega_g$, $\Omega(X)$'in bir tabanı olsun. Bir $z$ haritasında $\omega_j = h_j \, dz$ olsun ve
$$ W_z = \det \big( h_j^{(i - 1)} \big)_{1 \leq i, j \leq g} , $$ {#eq:rroc-wronskian}
$h_1, \dots, h_g$'nin, türevleri $z$'ye göre alınan Wronskiyen determinantı olsun. Bu, haritanın tanım kümesi üzerinde holomorf bir fonksiyondur. Başka bir taban onu sıfırdan farklı bir sabitle çarpar.

*Adım 1. $W_z$'nin $p$'deki mertebesi $w(p)$'dir.* $z$, $p$ merkezli olsun. @prop:rroc-gaps gereğince tabanı, $h_j$'nin $p$'deki mertebesi $n_j - 1$ olacak ve $h_j$, $z^{n_j - 1}$ ile başlayacak biçimde seçebiliriz. O zaman holomorf $e_{ij}$'lerle
$$ h_j^{(i - 1)} = z^{n_j - i} \, e_{ij}(z) , \qquad e_{ij}(0) = (n_j - 1)(n_j - 2) \cdots (n_j - i + 1) , $$
olur. $n_j < i$ için çarpım $0$'dır ve ifade yalnızca $h_j^{(i - 1)}$'in holomorf olduğunu söyler. $z$'nin kuvvetlerini sütunlardan ve satırlardan dışarı alarak şunu buluruz:
$$ W_z = z^{\sum n_j - \sum i} \det(e_{ij}(z)) = z^{w(p)} \det(e_{ij}(z)) . $$
$e_{ij}(0)$ sayısı, derecesi $i - 1$ ve başkatsayısı $1$ olan bir polinomun $n_j$'deki değeridir. Satır işlemleriyle $\det(e_{ij}(0))$, $0$ olmayan $\prod_{j < k} (n_k - n_j)$ Vandermonde determinantıdır. Demek ki $W_z$'nin $p$'deki mertebesi $w(p)$'dir. Özel olarak $W_z$, $0$ fonksiyonu değildir ve sıfırları, haritadaki Weierstrass noktalarıdır. Bunların yığılma noktası yoktur ve $X$ kompakttır, dolayısıyla sayıları sonludur.

*Adım 2. Haritanın değişmesi.* $t$ başka bir harita olsun, $\omega_j = k_j \, dt$ ve $t' = dt/dz$ olsun. O zaman $h_j = k_j \, t'$ ve $\frac{d}{dz} = t' \, \frac{d}{dt}$'dir. Tümevarımla
$$ h_j^{(i - 1)} = (t')^i \, \frac{d^{\,i - 1} k_j}{dt^{\,i - 1}} + (\text{daha düşük mertebeli türevleri içeren terimler, fonksiyon: } k_j) , $$
olur; burada düşük terimlerin katsayıları $j$'ye bağlı değildir. Satır işlemleri bu terimleri yok eder. Demek ki
$$ W_z = (t')^N \, W_t , \qquad N = 1 + 2 + \dots + g = \frac{g(g + 1)}{2} . $$ {#eq:rroc-wronskian-change}

*Adım 3. Sayım.* $\omega_0$, $X$ üzerinde sıfırdan farklı bir meromorf diferansiyel olsun ve $z$ haritasında $\omega_0 = h_0 \, dz$ olsun. Başka bir haritada, $h_0 = k_0 \, t'$ ile, $\omega_0 = k_0 \, dt$'dir. Demek ki $W_z/h_0^N = W_t/k_0^N$'dir ve bu oranlar $X$ üzerinde, $0$ olmayan tek bir meromorf fonksiyon oluşturur. Bu fonksiyonun böleninin derecesi $0$'dır. Adım 1 ve @thm:sdf-degree ile
$$ \sum_{p \in X} w(p) = N \sum_{p \in X} \operatorname{ord}_p \omega_0 = \frac{g(g + 1)}{2} \, (2g - 2) = g^3 - g . $$
$g \geq 2$ için bu pozitiftir, dolayısıyla bir $w(p)$ pozitiftir.
:::

Bölüm 5'in diliyle $W$, derecesi $N(2g - 2)$ olan $O(NK)$ doğru demetinin holomorf bir kesitidir.

## Hipereliptik yüzeyler

::: proposition prop:rroc-genus-two (Cins 2) {lean="none: the proof uses the Riemann-Roch theorem and the hyperelliptic equation of a surface of genus 2, which Mathlib does not have"}
$X$, cinsi $2$ olan kompakt bir Riemann yüzeyi ve $\omega_1, \omega_2$, $\Omega(X)$'in bir tabanı olsun. $f = \omega_1/\omega_2$ meromorf fonksiyonu, derecesi $2$ olan bir $X \to \mathbb{P}^1$ holomorf dönüşümüdür. Demek ki $X$ hipereliptiktir. $f$ dönüşümünün altı dallanma noktası vardır. Bunlar $X$'in Weierstrass noktalarıdır, her birinin boşlukları $1, 3$ ve ağırlığı $1$'dir ve $f$ bunlarda altı farklı değer, yani dal noktalarını alır.
:::

::: proof
$K = \operatorname{div} \omega_2$ olsun. @prop:rroc-canonical gereğince $\omega_1$ ve $\omega_2$'nin ortak sıfırı yoktur. Demek ki $f$ sabit değildir ve $\omega_2$'nin her $p$ sıfırında, mertebesi $\operatorname{ord}_p \omega_2$ olan bir kutbu vardır. O hâlde $\deg f = \deg K = 2$'dir. Gerisi, bir sonraki önermenin $g = 2$ durumudur. Dal noktaları birbirinden farklıdır, çünkü $f$'nin bir lifi en çok bir dallanma noktası içerir.
:::

@fig:rroc-genus-two, $f$ dönüşümünü ve altı noktayı gösterir.

::: figure fig:rroc-genus-two {fig=g6-rroc-genus-two width=0.9}
Cinsi $2$ olan bir yüzeyden $\mathbb{P}^1$'e giden $f = \omega_1/\omega_2$ dönüşümü. Dönüşüm, kesikli eksen çevresindeki yarım dönüşün yerlerini değiştirdiği noktaları özdeşleştirir. Eksen üzerindeki altı sabit nokta (yukarıda) $f$'nin dallanma noktalarıdır ve bunlar Weierstrass noktalarıdır. Görüntüleri (aşağıda) altı dal noktasıdır.
:::

::: proposition prop:rroc-hyperelliptic-weierstrass (Hipereliptik bir yüzeyin Weierstrass noktaları) {lean="none: the proof uses the Riemann-Roch theorem and the basis of the functions on y² = h(x) with poles only at infinity, which Mathlib does not have"}
$f \colon X \to \mathbb{P}^1$, cinsi $g \geq 2$ olan bir yüzeyden çıkan ve derecesi $2$ olan bir holomorf dönüşüm olsun. $X$'in Weierstrass noktaları, $f$'nin $2g + 2$ dallanma noktasıdır. Bunların her birinde boşluklar $1, 3, 5, \dots, 2g - 1$ ve ağırlık $g(g - 1)/2$'dir.
:::

::: proof
Riemann-Hurwitz formülü gereğince $2g - 2 = 2 \cdot (-2) + b$'dir; burada, her dallanma noktasının katlılığı $2$ olduğundan, $b$ dallanma noktalarının sayısıdır. Demek ki $b = 2g + 2$'dir. $p$ bunlardan biri olsun. $1/(f - f(p))$ fonksiyonunun ya da $f(p) = \infty$ ise $f$'nin kendisinin biricik kutbu $p$'dedir ve mertebesi $2$'dir. Demek ki $2$ bir boşluk değildir ve hiçbir çift sayı boşluk değildir. $g$ boşluk, @prop:rroc-gaps gereğince, $1$ ile $2g - 1$ arasındaki $g$ tane tek sayının arasında yer alır, dolayısıyla bunların hepsidir. Ağırlık şudur:
$$ (1 + 3 + \dots + (2g - 1)) - \frac{g(g + 1)}{2} = g^2 - \frac{g(g + 1)}{2} = \frac{g(g - 1)}{2} . $$
Dallanma noktalarının ağırlığı birlikte $(2g + 2) \, g(g - 1)/2 = g^3 - g$'dir. Bu, toplam ağırlıktır, dolayısıyla başka Weierstrass noktası yoktur.
:::

Demek ki $y^2 = x^5 - 1$ üzerinde Weierstrass noktaları $\infty$ ile $y = 0$ olan beş noktadır. Bütün öteki noktalarda boşluklar $1, 2$'dir ve başka kutbu olmayan, sabit olmayan bir fonksiyonun oradaki mertebesi, Kısım 4.7'nin duyurduğu gibi, en az $3$'tür.

## İki düzlem kuartiği

$C$ pürüzsüz bir düzlem kuartiği olsun; demek ki $g = 3$ ve toplam ağırlık $24$'tür. $p \in C$ olsun ve koordinatları, $p$, $Z \neq 0$ afin kısmında olacak biçimde seçin. @prop:rroc-plane-differentials gereğince holomorf diferansiyeller, $\deg P \leq 1$ olan $P \, dx/f_y$'lerdir. $dx/f_y$'nin afin kısımda sıfırı olmadığından, $P \, dx/f_y$'nin $p$'deki mertebesi, $C$ üzerinde $P$'nin $p$'deki mertebesidir. $P$ bir sabitse ya da $P = 0$ doğrusu $p$'den geçmiyorsa bu mertebe $0$'dır. Doğru, $C$ ile $p$'de teğet olmadan kesişiyorsa $1$'dir. Teğet doğru için bu mertebe, $m \geq 2$ değme mertebesidir. Demek ki boşluklar ve ağırlık şudur:
$$ 1, \ 2, \ m + 1 , \qquad w(p) = m - 2 . $$ {#eq:rroc-quartic-weight}
$C$'nin Weierstrass noktaları onun *bükümleridir*, yani $m \geq 3$ olan noktalardır.

::: example ex:rroc-fermat (Fermat kuartiği)
$C$, $x^4 + y^4 + z^4 = 0$ eğrisi olsun. $C$'nin bir $(0 : b : c)$ noktasında teğet doğru $b^3 y + c^3 z = 0$'dır. Noktaları $(x : t c^3 : -t b^3)$'tür ve orada, $c^4 = -b^4$ olduğundan, $x^4 + y^4 + z^4 = x^4 + t^4 (c^{12} + b^{12}) = x^4$'tür. Demek ki $m = 4$ ve ağırlık $2$'dir. Böyle dört nokta vardır ve simetriden, bir koordinatı $0$ olan $12$ nokta vardır. Ağırlıklarının toplamı $24$'tür. Demek ki Fermat kuartiğinin tam olarak $12$ Weierstrass noktası vardır ve her birinin ağırlığı $2$'dir.
:::

::: example ex:rroc-klein (Klein kuartiği)
$C$, $x^3 y + y^3 z + z^3 x = 0$ eğrisi olsun. $(0 : 1 : 0)$'da, $y = 1$ haritasında $z = -x^3 + \cdots$'tür, dolayısıyla $z = 0$ teğet doğrusu için $m = 3$'tür. @eq:brc-klein-maps ile verilen $\beta$ simetrisi gereğince üç koordinat noktası, ağırlığı $1$ olan bükümlerdir. Öteki noktaların toplam ağırlığı $21$'dir.

Biholomorf dönüşümler ağırlığı korur. @prop:brc-klein-automorphisms gereğince $C$'nin $21$ otomorfizmadan oluşan bir $G$ grubu vardır; bu grubu, $\beta \alpha \beta^{-1} = \alpha^4$ ile, mertebesi $7$ olan $\alpha$ ve mertebesi $3$ olan $\beta$ üretir. $\langle \alpha \rangle$'nın birim dışındaki elemanları yalnızca koordinat noktalarını sabit bırakır. $\alpha^k \beta \alpha^{-k} = \alpha^{-3k} \beta$ gereğince öteki $14$ eleman $\beta$'ya ya da $\beta^{-1}$'e eşleniktir ve bu ikisinin sabit noktaları aynıdır. $\beta$'nın $C$ üzerindeki sabit noktaları, $\lambda^2 + \lambda + 1 = 0$ olan $(1 : \lambda : \lambda^2)$'lerdir. Orada denklemin gradyanı $(1 + 3 \lambda)(1, 1, 1)$'dir, dolayısıyla teğet doğru $x + y + z = 0$'dır. $z = -x - y$ ile denklem $-(x^2 + xy + y^2)^2 = 0$ olur. Demek ki bu doğru $C$'ye iki sabit noktada da $m = 2$ ile değer ve bunlar büküm değildir.

Demek ki $G$'nin birim dışındaki hiçbir elemanı koordinat noktaları dışındaki bir bükümü sabit bırakmaz, çünkü $G$ bükümleri bükümlere gönderir. Bu bükümler, ağırlıkları eşit $21$ noktadan oluşan yörüngeler oluşturur. Toplam $21$ olduğundan, ağırlığı $1$ olan yalnız bir yörünge vardır. Klein kuartiğinin tam olarak $24$ Weierstrass noktası vardır ve her birinin ağırlığı $1$'dir (@fig:rroc-flexes).
:::

::: figure fig:rroc-flexes {fig=g6-rroc-flexes width=0.6}
$x + y + z = 1$ düzleminde Klein kuartiğinin gerçek noktaları; $\beta$ dönmesi üçte bir turluk bir dönme olacak biçimde çizilmiştir. Noktalar, bir bilgisayarın ikinci türevlerden bulduğu altı gerçek bükümdür. Bunlardan üçü, teğet doğruları da gösterilen koordinat noktalarıdır. Öteki $18$ büküm gerçek değildir.
:::

## Bilgisayarla boşluklar

::: algorithm alg:rroc-semigroup (Kutup mertebelerinden boşluklar ve ağırlık)
Girdi: en büyük ortak böleni $1$ olan ve $p$'deki kutup mertebeleri yarı grubunu üreten $s_1, \dots, s_k$ pozitif tam sayıları.

Çıktı: $p$'deki boşluklar ve $p$'nin ağırlığı.

1. $0$'a ulaşılmış olsun. $n = 1, 2, \dots$ için, bir $s_i \leq n$ için $n - s_i$'ye ulaşılmışsa $n$'ye de ulaşılmış olsun. Aksi hâlde $n$ bir boşluktur.
2. $\min_i s_i$ ardışık sayıya ulaşıldıktan sonra durun.
3. $g$ boşlukların sayısı olsun. Ağırlık, boşlukların toplamı eksi $g(g + 1)/2$'dir.
:::

::: lean alg:rroc-semigroup
:::

Adım 2 doğrudur, çünkü daha büyük her sayı, ardışık sayılardan biri artı $\min_i s_i$'nin bir katıdır. $2$ ve $5$ için çıktı $1, 3$ ve $1$ ağırlığıdır.

::: algorithm alg:rroc-table (Teoremin tablosu)
Girdi: bir $g \geq 0$ cinsi ve bir $N$ tam sayısı.

Çıktı: $n = 0, 1, \dots, N$ için, $h$'nin köklerinin birbirinden farklı ve $\deg h = 2g + 1$ olduğu $y^2 = h(x)$ üzerinde $D = n \infty$ için $l(D)$, $l(K - D)$ ve $\deg D + 1 - g$ sayıları.

1. $2$ ve $2g + 1$'in ürettiği yarı grubun boşluklarını @alg:rroc-semigroup ile bulun.
2. $m \geq 0$ için $l(m)$, $0$'dan $m$'ye kadar boşluk olmayan tam sayıların sayısı olsun. $m < 0$ için $l(m) = 0$ olsun.
3. Her $n$ için $l(n)$, $l(2g - 2 - n)$ ve $n + 1 - g$'yi çıktı olarak verin.
:::

::: lean alg:rroc-table
:::

Adım 3, $dx/y$'nin böleni olan $K = (2g - 2) \infty$'u kullanır. $g = 0$ için üreteçler $2$ ve $1$'dir ve $x$ ile $y$, $\mathbb{P}^1$ üzerinde kutup mertebeleri bunlar olan fonksiyonlardır. Go paketi `riemannroch` içindeki `Gaps` ve `Table` fonksiyonları bunu yapar.

```go file=examples/G6/riemannroch/riemannroch.go region=gaps
// Gaps returns the gaps of the semigroup generated by the positive integers
// gens, whose greatest common divisor must be 1, in increasing order.
func Gaps(gens []int) []int {
    least := slices.Min(gens)
    reached := []bool{true}
    var gaps []int
    for n, run := 1, 1; run < least; n++ {
        ok := false
        for _, s := range gens {
            ok = ok || s <= n && reached[n-s]
        }
        reached = append(reached, ok)
        if ok {
            run++
        } else {
            run = 0
            gaps = append(gaps, n)
        }
    }
    return gaps
}

// Weight returns the sum of the gaps minus g(g+1)/2, where g is their number.
func Weight(gaps []int) int {
    w := 0
    for i, n := range gaps {
        w += n - (i + 1)
    }
    return w
}
```

::: check chk:rroc-weierstrass
1. Kutup mertebeleri yarı grubunu $3$ ve $4$'ün ürettiği bir noktadaki boşlukları ve ağırlığı bulun. Bu hangi cins içindir?
2. $n = 2g - 1$'in ancak ve ancak $K \sim (2g - 2) p$ ise $p$'de bir boşluk olduğunu gösterin.
3. $y^2 = x^7 - 1$'in kaç Weierstrass noktası vardır ve her birinin ağırlığı nedir?
:::
