---
title: İki kesin örnek
source: content/N10-dynamical-systems/13-julia-sets/02-jul-examples.md
source_hash: "d42d5c79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ailenin iki üyesi tamamen çözülebilir: $c = 0$ ve $c = -2$. Bunlar, sonrakilerin iki uç örneğidir: birinde Julia kümesi pürüzsüz bir eğridir, ötekinde içi olmayan bir doğru parçasıdır.

## Çember

::: proposition prop:jul-circle (Kare alma dönüşümü)
$c = 0$ olsun, yani $f(z) = z^2$.

1. $K_0$ kapalı birim disktir ve $J_0$ birim çemberdir.
2. $J_0$ üzerinde, $z = e^{2\pi i t}$ için, dönüşüm $t \mapsto 2t \bmod 1$ olur. Bu, ikiye katlama dönüşümüdür.
3. $J_0$'ın periyodu $n$'yi bölen noktaları $e^{2\pi i k/(2^n - 1)}$, $0 \le k < 2^n - 1$ köklerdir. Bu noktalar $J_0$'da yoğundur ve periyodu $n$ olan her çevrim üzerinde $f^n$'nin türevinin modülü $2^n$'dir.
:::

::: proof
1. $|f^n(z)| = |z|^{2^n}$ olur. Bu değer $|z| < 1$ ise $0$'a yakınsar, $|z| = 1$ ise $1$ kalır, $|z| > 1$ ise $\infty$'a ıraksar. Demek ki $K_0 = D_1$ ve sınırı birim çemberdir.
2. $(e^{2\pi i t})^2 = e^{2\pi i \cdot 2t}$ olur ve $e^{2\pi i s}$ yalnızca $s \bmod 1$'e bağlıdır.
3. $z \ne 0$ noktası için $f^n(z) = z$ ancak ve ancak $z^{2^n - 1} = 1$ ise sağlanır. Bu kökler, bir turun $k/(2^n - 1)$ açılarında eşit aralıklarla dizilir. @prop:orb-doubling-periodic içindeki gibi, bu açılar $n$ büyüdükçe yoğun olur. Zincir kuralına göre $(f^n)'(z) = 2^n z^{2^n - 1}$ olur ve bunun modülü $J_0$ üzerinde $2^n$'dir.
:::

Böylece çemberin içindeki her yörünge $0$ sabit noktasına yakınsar, dışındaki her yörünge $\infty$'a ıraksar. Çember üzerinde ise dönüşüm, @def:chao-devaney anlamında kaotik olan ikiye katlama dönüşümüdür. Çember, iki tür yörüngenin buluştuğu yerdir. $z$'nin çemberden küçük bir sapması kaderini belirler. Bu sırada $|f^n(z)|$ modülleri $2^n$ hızıyla birbirinden ayrılır. @fig:jul-circle içindeki resim iki taraftaki yörüngeleri gösterir.

İkiye katlama dönüşümünün bir kodu vardır. $t \in [0, 1)$ sayısını ikilik düzende $t = 0.t_1 t_2 t_3 \ldots$ diye yazın. O zaman $2t \bmod 1 = 0.t_2 t_3 \ldots$ olur. Yani $J_0$ üzerinde $f$ ilk basamağı siler. Bu, basamak dizisi üzerinde @def:symb-shift ile verilen kaydırmadır. Kod bir eşleniklik değildir: diyadik açıların iki açılımı vardır, örneğin $0.1000\ldots = 0.0111\ldots$. Dizilerden çembere giden dönüşüm bu çiftleri yapıştırır. Periyodik noktalar, periyodik açılımı olan açılardır. Örneğin $1/7 = 0.001001\ldots$ açısının yörüngesi $1/7, 2/7, 4/7$ olup @fig:jul-circle içinde görünür.

::: figure fig:jul-circle {fig=n10-jul-circle panels=1 width=0.7}
$z \mapsto z^2$ dönüşümünün yörüngeleri. $0.93\,e^{6\pi i/7}$ noktasından başlayınca modüller $0$'a küçülür, açılar bir turun $3/7$, $6/7$, $5/7$ değerlerinden geçer. $1.04\,e^{0.05 i}$ noktasından başlayınca modüller büyür, açılar ikiye katlanır. Çember üzerinde üçgen, $1/7$, $2/7$, $4/7$ açılarının çevrimini birleştirir.
:::

## Doğru parçası

$c = -2$ için kritik yörünge $0, -2, 2, 2, \ldots$ olur ve $2$ sabit noktasına düşer. $f(z) = z^2 - 2$ dönüşümü Chebyshev dönüşümüdür ve bir değişken değişikliği onu kare alma dönüşümüne çevirir.

::: theorem thm:jul-chebyshev (Chebyshev dönüşümü)
$f(z) = z^2 - 2$ ve $h(w) = w + 1/w$ olsun.

1. $h$, $\{ w : |w| > 1 \}$ kümesinden $\mathbb{C} \setminus [-2, 2]$ üzerine birebir örten bir fonksiyondur ve $h(w^2) = f(h(w))$ olur.
2. $f(2\cos t) = 2\cos 2t$ olur, dolayısıyla $[-2, 2]$ değişmezdir.
3. $K_{-2} = J_{-2} = [-2, 2]$.
:::

::: proof
1. Özdeşlik şudur: $h(w)^2 - 2 = w^2 + 2 + w^{-2} - 2 = h(w^2)$. $z$'yi sabitleyin. $h(w) = z$ denklemi $w^2 - zw + 1 = 0$ biçimindedir ve iki kökünün çarpımı $1$'dir. $t$ gerçek olmak üzere $z = 2\cos t$ ise kökler $e^{\pm it}$ olur ve ikisinin de modülü $1$'dir. Köklerden birinin modülü $1$ ise, diyelim $e^{it}$, o zaman $z = e^{it} + e^{-it} = 2\cos t$ olur. Dolayısıyla $z \notin [-2, 2]$ için hiçbir kökün modülü $1$ değildir ve çarpımları $1$ olduğundan köklerden tek birinin modülü $1$'den büyüktür. Bu, birebir örtenliği verir.
2. $4\cos^2 t - 2 = 2\cos 2t$.
3. Madde 2 gereğince $[-2, 2]$ noktalarının yörüngeleri $[-2, 2]$ içinde kalır. $z \notin [-2, 2]$ ise $|w| > 1$ olacak biçimde $z = h(w)$ yazın. Madde 1 ve tümevarımla $f^n(z) = h(w^{2^n})$ olur ve $|h(w^{2^n})| \ge |w|^{2^n} - 1 \to \infty$ bulunur. Demek ki $K_{-2} = [-2, 2]$. Bu kümenin $\mathbb{C}$ içinde iç noktası yoktur, bu yüzden sınırına eşittir.
:::

Madde 2, $f^n(2\cos t) = 2\cos(2^n t)$ verir. Dolayısıyla @def:sw-chebyshev-polynomial içindeki Chebyshev polinomu için $f^n(z) = 2T_{2^n}(z/2)$ olur ve ad buradan gelir. Doğru parçası üzerinde $t$ açısı ikiye katlanır, yani $f$ orada, çember üzerinde $t \mapsto 2t$ dönüşümüne, $t \mapsto -t$ ile katlanmış hâliyle eşleniktir. Dışarıda $h$, $|w| > 1$ üzerindeki $w \mapsto w^2$ dönüşümünden $\mathbb{C} \setminus [-2, 2]$ üzerindeki $f$'ye giden bir eşleniklik olur. @fig:jul-chebyshev içindeki resim bunu gösterir.

Eşleniklik, @eq:jul-escape-rate ile verilen kaçış hızını da verir. $|w| > 1$ olmak üzere $z = h(w)$ ise $f^n(z) = w^{2^n} + w^{-2^n}$ olur. Buradan $2^{-n} \log |f^n(z)| \to \log |w|$ ve $G_{-2}(z) = \log |w|$ bulunur. $G_{-2}$'nin seviye eğrileri resimdeki elipslerdir. $c = 0$ için eşleniklik birim dönüşümdür ve birim diskin dışında $G_0(z) = \log |z|$ olur, seviye eğrileri çemberlerdir. Her iki durumda da $K_c$'nin yakınındaki seviye eğrileri onun biçimini izler ve bu bölümdeki kaçış zamanı resimleri bu tür eğrileri çizer.

::: figure fig:jul-chebyshev {fig=n10-jul-chebyshev panels=2 width=1.0}
$h(w) = w + 1/w$ dönüşümü. Solda birim çemberin dışındaki $|w| = r$ çemberleri ve ışınlar. Sağda bunların görüntüleri: $h$, $|w| = r$ çemberini yarı eksenleri $r + 1/r$ ve $r - 1/r$, odakları $\pm 2$ olan elipsin üzerine, birim çemberi ise $[-2, 2]$ doğru parçasının üzerine, onu iki kez örtecek biçimde gönderir.
:::

$z = 2 - 4x$ yerine koyması şunu verir:
$$ f(2 - 4x) = 2 - 16x + 16x^2 = 2 - 4L(x), \qquad L(x) = 4x(1 - x) , $$ {#eq:jul-logistic-chebyshev}
Demek ki doğru parçası üzerinde $f$, $\mu = 4$ için lojistik dönüşümdür (@def:logi-logistic-map). Bu dönüşümün kaosu, çadır dönüşümüyle eşlenikliğinden gelir (@prop:orb-tent-logistic). $f$'nin sabit noktaları $z^2 - z - 2 = 0$ denkleminin kökleri olan $2$ ve $-1$'dir ve türevleri $f'(2) = 4$ ile $f'(-1) = -2$'dir. Bunlar $L$'nin $x = 0$ ve $x = 3/4$ sabit noktalarına karşılık gelir ve türevleri, bir eşleniklikten beklendiği gibi, aynıdır.

İki örnek, $c \in M$ için bir Julia kümesinin alabileceği iki biçimi gösterir. $c = 0$ için dolu kümenin iç noktaları vardır ve $J_0$ onu sınırlar. $c = -2$ için dolu küme baştan sona sınırdır. Her ikisinde de $J_c$ periyodik noktaların kapanışıdır, $J_c$ üzerindeki dönüşüm kaotiktir ve $J_c$ içindeki her periyodik nokta iter. Bu özelliklerin her $c$ için geçerli olduğunu @sec:jul-basins ve @sec:jul-properties gösterir.

::: check chk:jul-examples
1. $z \mapsto z^2$ ve $z \mapsto z^2 - 2$ dönüşümlerinin periyodu $2$ olan noktalarını bulun.
2. $h$, $|w| > 1$ olan hangi $w$ noktasını $z = 3$ noktasına gönderir?
3. Yalnızca $|h(w)| \ge |w| - 1/|w|$ eşitsizliğini kullanarak, $c = -2$ iken $[-2, 2]$ dışındaki her $z$ için $f^n(z) \to \infty$ olduğunu gösterin.
:::
