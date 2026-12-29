---
title: "Fonksiyon olarak kökler"
source: content/N15-several-complex-variables/07-weierstrass-preparation/07-wprp-puiseux.md
source_hash: "28f8d7f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Weierstrass polinomunun katsayıları $z'$'ye göre holomorftur. Sıfırları öyle olmayabilir. Onları nerede holomorf fonksiyonlar olarak seçebiliriz ve öteki noktalarda ne olur?

::: proposition prop:wprp-discriminant (Diskriminant) {lean="none: Mathlib has the discriminant as Polynomial.discr; the statement on germs is new"}
$W$, $z_n$'ye göre, derecesi $k \ge 1$ olan bir Weierstrass polinomu, $P = P' \times D$, $W$ için iyi ve $z' \in P'$ için $w_1(z'), \dots, w_k(z')$, $W(z', \cdot)$'nin sıfırları olsun. Şunu koyun:
$$ \Delta(z') = \prod_{i < j} (w_i(z') - w_j(z'))^2 . $$ {#eq:wprp-discriminant}

1. $\Delta$, $P'$ üzerinde holomorftur.
2. $\Delta$, ancak ve ancak $W$'nin $\mathcal{O}_n$'de katlı çarpanı yoksa özdeş olarak $0$ değildir: $p(0) = 0$ olan ve $p^2$'si $W$'yi bölen hiçbir $p \in \mathcal{O}_n$ yoktur.
3. $\Delta(c') \ne 0$ olan bir $c' \in P'$ alın. O zaman $c'$'nin bir $U'$ komşuluğu ve $U'$ üzerinde holomorf $h_1, \dots, h_k$ fonksiyonları vardır; öyle ki $U' \times \mathbb{C}$ üzerinde $W = \prod_i (z_n - h_i(z'))$'dir. $U'$'nin her noktasında bu fonksiyonların değerleri birbirinden farklıdır.
:::

::: proof
1. $\prod_{i < j}(w_j - w_i)$ çarpımı, elemanları $w_j^{i - 1}$ olan matrisin determinantıdır. Bu matrisi devriğiyle çarpın: $s_m = \sum_l w_l^m$ kuvvet toplamlarıyla $\Delta = \det (s_{i + j - 2})_{i, j = 1, \dots, k}$. Bunlar @eq:wprp-power-sums gereğince holomorftur.
2. $p(0) = 0$ olmak üzere $p^2$, $W$'yi bölsün. O zaman $p$, $z_n$'ye göre, mertebesi $\ge 1$ olan düzenli bir filizdir. Demek ki küçük her $z'$ için $W(z', \cdot)$'nin mertebesi en az 2 olan bir sıfırı vardır ve $0$ yakınında, dolayısıyla $P'$ üzerinde $\Delta = 0$'dır. Öteki yönde, $W$'nin katlı çarpanı olmasın. @prop:wprp-coprime ispatındaki gibi $W$, $\mathcal{O}_{n - 1}[z_n]$'de monik indirgenemez polinomların bir çarpımıdır. Bunlar birbirinden farklıdır ve $K$ kesirler cismi üzerinde indirgenemezdir. Karakteristik 0'da, @thm:sepn-multiple-root gereğince, indirgenemez bir polinomun $K$'nin bir genişlemesinde katlı kökü yoktur ve farklı iki monik indirgenemez polinomun ortak kökü yoktur. Demek ki $W$'nin $K$'nin bir genişlemesinde $k$ farklı kökü vardır ve diskriminantı (@def:cgal-discriminant) $0$ değildir. Newton formülleri ve determinant onu, $\Delta$ ile aynı biçimde, $W$'nin katsayılarıyla ifade eder. Demek ki bu, $\Delta$'nın filizidir.
3. $(c', w_i(c'))$'de $W = 0$ ve $\partial_nW \ne 0$'dır. Kapalı fonksiyon teoremi (@thm:hsev-inverse) gereğince $c'$ yakınında $h_i(c') = w_i(c')$ ve $W(z', h_i(z')) = 0$ olan holomorf bir $h_i$ vardır. $c'$ yakınında $k$ tane $h_i(z')$ değeri birbirinden farklıdır, dolayısıyla $W(z', \cdot)$'nin bütün sıfırları bunlardır.
:::

$W = w^2 + a_1w + a_2$ için diskriminant $a_1^2 - 4a_2$'dir. @sec:wprp-opening kısmındaki $e^w - 1 - w + z$ fonksiyonu için şudur:
$$ \Delta(z) = -8z + \frac{8}{9}z^2 - \frac{16}{405}z^3 + \cdots . $$
Demek ki $z = 0$ yakınında, $z \ne 0$ için iki sıfır farklıdır. $\mathcal{O}_2$ üzerinde, $(a, b)$ koordinatlarıyla, $w^3 + aw + b$ için diskriminant @prop:cgal-cubic-formula gereğince $-4a^3 - 27b^2$'dir.

$w^3 - 3w + 2z$ polinomu bir Weierstrass polinomu değildir, çünkü $z = 0$ için $w^3 - 3w$'dir. Ama @eq:wprp-discriminant, katsayıları $z'$'nin holomorf fonksiyonları olan, $z_n$'ye göre monik her polinom için anlamlıdır. @prop:wprp-discriminant önermesinin 1. maddesi de geçerlidir, çünkü Newton formülleri gereğince kuvvet toplamları katsayıların polinomlarıdır. 3. madde aynı ispatla geçerlidir. @fig:wprp-discriminant bu örneği gösterir.

::: figure fig:wprp-discriminant {fig=n15-wprp-discriminant width=0.95}
Gerçek $z$ için $w^3 - 3w + 2z$'nin sıfırları, $z$-doğrusu üzerinde bir eğri olarak. Diskriminant $108(1 - z^2)$'dir. $z = 1$ ve $z = -1$ üzerinde iki sıfır buluşur. Öteki her noktanın üzerinde sıfırlar birbirinden farklıdır ve o noktanın yakınında $z$'nin holomorf fonksiyonlarıdır. $|z| > 1$ için bunların ikisi gerçek değildir.
:::

## Orijin çevresinde bir tur

Şimdi $n = 2$ olsun. Katlı çarpanı olmayan bir $W$ polinomunun diskriminantı, tek bir $z$ değişkeninin, özdeş olarak $0$ olmayan bir fonksiyonudur. Demek ki $0 < |z| < R$ için $\Delta(z) \ne 0$ olan bir $R > 0$ vardır. Bu delinmiş diskin üzerinde sıfırlar yerel olarak holomorf fonksiyonlardır. Onları $0$'ın çevresindeki bir çember üzerinde izleriz. Bir turdan sonra sıfırların kümesi aynıdır, ama her sıfır bir başkasının yerine geçmiş olabilir.

$W = w^3 - z^2$ alın. $z = re^{i\theta}$ için sıfırlar, $r^{2/3}e^{2i\theta/3}$ ile 1'in üç küpkökünün çarpımlarıdır. Bir turdan sonra her sıfır $e^{4\pi i/3}$ ile çarpılır. Demek ki üç sıfır devirli olarak yer değiştirir, bkz. @fig:wprp-loop. Üç turdan sonra her biri yerine dönmüştür ve $0$'ın çevresinde iki kez dolaşmıştır. $z = t^3$ ile sıfır $t^2$'dir ve bu, $t$'nin holomorf bir fonksiyonudur.

::: figure fig:wprp-loop {fig=n15-wprp-loop width=1.0}
$w^3 - z^2$'nin sıfırları bir tur sırasında. Solda: $z$ çemberi bir kez dolaşır. Sağda: her sıfır tam bir turun $\frac23$'ünü yapar ve başka bir sıfırın yerinde durur. Sıfırların yolları çemberin yanında sarmallar olarak çizilmiştir.
:::

::: definition def:wprp-puiseux (Puiseux serisi) {lean="none: convergent Puiseux series are not in Mathlib"}
$z$'ye göre bir **Puiseux serisi** (Puiseux series), $\sum_{j \ge m} c_jt^j$ küçük $t \ne 0$ için yakınsamak üzere, $d \ge 1$, $m \in \mathbb{Z}$ ve $c_j \in \mathbb{C}$ olan bir $\sum_{j \ge m} c_jz^{j/d}$ ifadesidir. Her $e \ge 1$ için $z^{1/d}$'yi $(z^{1/(de)})^e$ ile özdeşleştiririz. Serinin *mertebesi* $c_j \ne 0$ olan en küçük $j/d$'dir ve $0$ serisi için $\infty$'dur.
:::

Demek ki bir Puiseux serisi, $0$ yakınında holomorf olan ya da orada bir kutbu olan bir $h$ fonksiyonuyla $h(z^{1/d})$'dir. Bir $z \ne 0$ noktasında $z^{1/d}$ kökünün $d$ değeri vardır. Bunlar, $t^d = z$ ve $\zeta^d = 1$ ile $h(\zeta t)$ değerlerini verir.

::: theorem thm:wprp-puiseux (Puiseux teoremi) {lean="none: rests on prop:wprp-discriminant"}
$W \in \mathcal{O}_1[w]$, derecesi $d \ge 1$ olan ve $\mathcal{O}_2$'de indirgenemez olan bir Weierstrass polinomu olsun.

1. $0 \in \mathbb{C}$ yakınında holomorf, $h(0) = 0$ olan ve $0$ yakınındaki bütün $t$'ler ve bütün $w \in \mathbb{C}$ için
$$ W(t^d, w) = \prod_{\zeta^d = 1} (w - h(\zeta t)) $$ {#eq:wprp-puiseux}
eşitliğini sağlayan bir $h$ fonksiyonu vardır. Demek ki $W$'nin sıfırları $h(z^{1/d})$ Puiseux serisinin değerleridir. $0$ yakınındaki $t \ne 0$ için $d$ tane $h(\zeta t)$ sayısı birbirinden farklıdır.
2. $h_1$'in de @eq:wprp-puiseux özelliği varsa, $\zeta^d = 1$ olan bir $\zeta$ için $h_1(t) = h(\zeta t)$'dir.
:::

İspatın planı: $z = e^s$ dönüşümü delinmiş diski, sıfırların $d$ global holomorf fonksiyon olduğu bir yarı düzleme açar. Bir tur, $s \mapsto s + 2\pi i$ kaydırmasıdır ve bu fonksiyonları permüte eder. Bu permütasyonun bir devri $W$'nin bir çarpanını verir. Demek ki yalnızca bir devir vardır. Onun fonksiyonlarının periyodu $2\pi i d$'dir ve bunlar $e^{s/d}$'nin fonksiyonlarıdır.

::: proof
*Yarı düzlem.* $\{|z| < R\} \times D(0, \rho)$, $W$ için iyi olsun ve $0 < |z| < R$ için $\Delta(z) \ne 0$ olsun. $W$ indirgenemez olduğundan bu, @prop:wprp-discriminant gereğince mümkündür. $H = \{s : \operatorname{Re} s < \log R\}$ olsun. $s \in H$ için $W(e^s, \cdot)$'nin $d$ sıfırı birbirinden farklıdır ve her $s \in H$ yakınında bunlar, $s$'nin, değerleri birbirinden farklı $d$ tane holomorf $h_i$ fonksiyonunun değerleridir. Bir $s_0$ noktasında bunlardan biriyle başlayın. O, $H$ içindeki her yol boyunca devam ettirilebilir. Bunun için yolu, böyle fonksiyonları olan sonlu sayıda diskle örteriz. İki diskin kesişimi bağlantılıdır, dolayısıyla onun üzerinde birinci diskin her fonksiyonu ikincinin tam olarak bir fonksiyonuyla uyuşur. $H$ kümesi dışbükeydir, dolayısıyla basit bağlantılıdır. @thm:gz-monodromy gereğince $H$ üzerinde, $s_0$'da $d$ sıfırla başlayan holomorf $\varphi_1, \dots, \varphi_d$ fonksiyonları vardır. Özdeşlik teoremi gereğince $H$ üzerinde $W(e^s, \varphi_i(s)) = 0$'dır. $\varphi_i$ ve $\varphi_j$'nin aynı değeri aldığı bir yerin yakınında, dolayısıyla her yerde bu fonksiyonlar uyuşur. Demek ki $i \ne j$ için değerleri bütün $H$ üzerinde farklıdır ve
$$ W(e^s, w) = \prod_{i = 1}^{d} (w - \varphi_i(s)) , \qquad s \in H . $$

*Kaydırma.* $\varphi_i(s + 2\pi i)$ fonksiyonu da $W(e^s, \cdot)$'nin sürekli bir sıfırıdır, dolayısıyla $s$'ye bağlı olmayan bir $\tau(i)$ indisiyle $\varphi_{\tau(i)}(s)$'dir. $\tau$ dönüşümü $\{1, \dots, d\}$'nin bir permütasyonudur. $T$, $1$'in $\tau$ altındaki yörüngesi olsun.
$$ V(s, w) = \prod_{i \in T} (w - \varphi_i(s)) $$
çarpımının katsayıları $H$ üzerinde holomorftur ve $2\pi i$ periyotludur. Demek ki bunlar $z = e^s$'nin fonksiyonlarıdır. Her noktanın yakınında $z$'ye göre holomorfturlar, çünkü $s$ yerel olarak $z$'nin holomorf bir logaritmasıdır. $|\varphi_i| < \rho$ olduğundan sınırlıdırlar. @thm:laur-riemann-removable gereğince $z = 0$'a holomorf olarak genişlerler. Demek ki $V$, $\mathcal{O}_1[w]$'de monik bir polinomdur. Aynısı öteki indisler üzerindeki çarpım için de geçerlidir, dolayısıyla $V$, $\mathcal{O}_1[w]$'de $W$'yi böler. @lem:wprp-factors gereğince $W$ bu halkada indirgenemezdir, dolayısıyla $V = W$'dir ve $T$'nin $d$ elemanı vardır.

*Seri.* Artık $\varphi_1(s + 2\pi i j) = \varphi_{\tau^j(1)}(s)$, $j = 0, \dots, d - 1$ için bütün sıfırları dolaşır ve $\varphi_1$'in periyodu $2\pi i d$'dir. Demek ki $0 < |t| < R^{1/d}$ için holomorf ve sınırlı bir $h$ fonksiyonuyla $\varphi_1(s) = h(e^{s/d})$'dir. $h$, $t = 0$'a genişler. $t = e^{s/d}$ için $\varphi_1(s + 2\pi i j) = h(e^{2\pi i j/d}t)$ elde ederiz ve bu, $t \ne 0$ için @eq:wprp-puiseux eşitliğidir. Süreklilikle $t = 0$ için de geçerlidir. O zaman $w^d = W(0, w) = (w - h(0))^d$'dir, dolayısıyla $h(0) = 0$'dır.

*Teklik.* Küçük $t \ne 0$ için $h_1(t)$ sayısı $W(t^d, \cdot)$'nin bir sıfırıdır, dolayısıyla tam olarak bir $\zeta$ için $h(\zeta t)$'dir. Farklı $\zeta$'lara ait $t$ kümeleri delinmiş diskte kapalı ve ayrıktır, sayıları da sonludur. Delinmiş disk bağlantılıdır, dolayısıyla yalnızca bir $\zeta$ ortaya çıkar.
:::

İndirgenemez olmayan bir Weierstrass polinomu indirgenemez olanların bir çarpımıdır ve her çarpanın kendi $d$'si vardır. Demek ki bütün sıfırları $z$'ye göre Puiseux serileridir.

## Newton çokgeni

Bir Puiseux serisinin ilk terimini nasıl buluruz? $W = w^3 - 3zw + z^2$ alın. $c \ne 0$ ile $w \sim cz^\lambda$ ise üç terimin mertebeleri $3\lambda$, $1 + \lambda$ ve $2$'dir. En küçük iki mertebe eşit olmalıdır, çünkü yoksa en küçük terimi götürecek bir şey yoktur. İki olanak vardır: $\lambda = \frac12$ ve $\lambda = 1$. Newton çokgeni bunu her polinom için gösterir. $w^i$'nin $b_i(z)$ katsayıları için $(i, \operatorname{ord} b_i)$ noktalarını işaretleyin. $b_i = 0$ olan bir katsayı nokta vermez. Bunların dışbükey örtüsünün alt sınırı *Newton çokgenidir*, bkz. @fig:wprp-newton.

::: figure fig:wprp-newton {fig=n15-wprp-newton width=1.0}
Solda: $w^3 - 3zw + z^2$'nin Newton çokgeni. Eğimi $-\frac12$ olan kenar mertebesi $\frac12$ olan iki sıfıra, eğimi $-1$ olan kenar mertebesi 1 olan bir sıfıra aittir. Sağda: $w^4 - 2z^3w^2 - 4z^5w + z^6 - z^7$'nin çokgeninin, eğimi $-\frac32$ olan bir kenarı vardır. $(1, 5)$ noktası bu kenarın yukarısındadır.
:::

::: proposition prop:wprp-newton (Newton çokgeninden ilk terimler) {lean="none: rests on thm:wprp-puiseux"}
$W = \sum_{i = 0}^{k} b_i(z)w^i$, $\mathcal{O}_1[w]$'de $b_k = 1$ ve $b_0 \ne 0$ olan bir Weierstrass polinomu olsun. $\alpha_1, \dots, \alpha_k$, Puiseux serileri olarak, mertebeleri kadar yinelenen sıfırları olsun. $\lambda > 0$ olsun.

1. Mertebesi $\lambda$ olan sıfırların sayısı, Newton çokgeninin $(i_1, \operatorname{ord} b_{i_1})$'den $(i_2, \operatorname{ord} b_{i_2})$'ye giden ve eğimi $-\lambda$ olan kenarının $i_2 - i_1$ uzunluğudur. Böyle bir kenar yoksa hiçbir sıfırın mertebesi $\lambda$ değildir.
2. Bu $cz^\lambda + \cdots$ sıfırlarının ilk $c$ katsayıları, $\sum_i \beta_iX^{i - i_1}$'in, mertebeleri kadar yinelenen $i_2 - i_1$ sıfırıdır. Toplam, kenar üzerindeki noktalar üzerinden alınır ve $\beta_i$, $b_i$'nin ilk katsayısıdır.
:::

::: proof
Sıfırları, mertebeleri için $\lambda_1 \le \dots \le \lambda_k$ olacak biçimde sıralayın ve $c_1, \dots, c_k$ ilk katsayıları olsun. $b_{k - j}$, işaret farkıyla, sıfırların $e_j$ temel simetrik fonksiyonudur. Terimlerinin her birinin mertebesi en az $m_j = \lambda_1 + \dots + \lambda_j$'dir. $j = k$ ya da $\lambda_j < \lambda_{j + 1}$ ise tam olarak bir terimin mertebesi budur, dolayısıyla $\operatorname{ord} b_{k - j} = m_j$'dir. $j = 0$ için $b_k = 1$ ve $m_0 = 0$'dır. $j = 0, \dots, k$ için $(k - j, m_j)$ noktalarını birleştirin. Bu, dışbükey bir kırık doğru verir, çünkü $\lambda_j$'ler azalmaz. Köşeleri, $j = 0$, $j = k$ ya da $\lambda_j < \lambda_{j + 1}$ olan noktalar arasındadır. Eğimi $-\lambda$ olan kenarının uzunluğu $\lambda_j = \lambda$ olan $j$'lerin sayısıdır. Bütün $(i, \operatorname{ord} b_i)$ noktaları bu kırık doğrunun üzerinde ya da yukarısındadır ve köşeleri bu noktalar arasındadır. Demek ki kırık doğru Newton çokgenidir.

2\. madde için, $\lambda_{q + 1} = \dots = \lambda_{q + l} = \lambda$, $\lambda$'ya eşit olan mertebeler olsun. $0 \le j \le l$ için $e_{q + j}$'deki $m_{q + j}$ mertebesinin katsayısı, $c_1 \cdots c_q$ ile $e_j(c_{q + 1}, \dots, c_{q + l})$ temel simetrik fonksiyonunun çarpımıdır. İşaretlerle birlikte, 2. maddedeki toplam, bir sabit ile $\prod_{j = 1}^{l} (X - c_{q + j})$'nin çarpımıdır.
:::

::: example ex:wprp-cubic (Her sıfırın iki terimi)
$w^3 - 3zw + z^2$ için eğimi $-\frac12$ olan kenar $X^2 - 3 = 0$, eğimi $-1$ olan kenar $-3X + 1 = 0$ verir. Demek ki sıfırlar $\pm\sqrt3 \, z^{1/2}$ ve $\frac13z$ ile başlar. Denklemi $w = \frac{z}{3} + \frac{w^3}{3z}$ olarak yazar ve küçük sıfırın ilk terimini sağ tarafta yerine koyarız:
$$ w_1 = \frac{z}{3} + \frac{z^2}{81} + \cdots . $$
Bu türden tam olarak bir sıfır vardır, dolayısıyla $w - w_1$, $W$'nin bir çarpanıdır. Öteki sıfırlar için $w = \pm\sqrt3 \, z^{1/2} + bz + \cdots$ koyun. $W$'de $z^2$'nin katsayısı $3 \cdot 3b - 3b + 1$'dir, dolayısıyla $b = -\frac16$ ve
$$ w_{2, 3} = \pm\sqrt3 \, z^{1/2} - \frac{z}{6} + \cdots . $$
elde ederiz. Üç sıfırın toplamı $0$ olmalıdır ve $\frac13 - \frac16 - \frac16 = 0$'dır. $z = 0.001$ için ilk iki terim $0.054606$, $-0.054939$ ve $0.000333346$ verir. Sayısal bir çözüm $0.054605$, $-0.054938$ ve $0.000333346$ verir.
:::

Sonraki program parçası kenarları bulur. Sağ uçta, $(k, 0)$'da başlar. Bu noktadan solundaki noktalara giden doğrular arasından, sola doğru her adımda en az yükseleni alır. Bu doğru üzerindeki en uzak noktadan devam eder.

```go file=examples/N15/weierstrass/weierstrass.go region=polygon
// Polygon returns the edges of the lower boundary of the convex hull of the
// points (i, order[i]), from the right to the left. Here order[i] is the
// order of the coefficient of w^i, and it is negative if that is 0.
func Polygon(order []int) []Edge {
    var edges []Edge
    for i := len(order) - 1; i > 0; {
        next, best := -1, new(big.Rat)
        for j := i - 1; j >= 0; j-- {
            if order[j] < 0 {
                continue
            }
            slope := big.NewRat(int64(order[j]-order[i]), int64(i-j))
            if next < 0 || slope.Cmp(best) <= 0 {
                next, best = j, slope
            }
        }
        if next < 0 { // the other coefficients are 0, and so are i roots
            break
        }
        edges = append(edges, Edge{i - next, best})
        i = next
    }
    sort.Slice(edges, func(a, b int) bool {
        return edges[a].Order.Cmp(edges[b].Order) < 0
    })
    return edges
}
```

::: check chk:wprp-puiseux
1. $w^4 - z^2$'nin sıfırlarının hangi permütasyonu bir tura aittir? Polinom indirgenemez midir?
2. $w^2 - z^3$'ün Newton çokgeninin bir kenarı vardır. Eğimi ve uzunluğu nedir ve hangi Puiseux serisini verir?
:::
