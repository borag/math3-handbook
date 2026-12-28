---
title: Stein olgusu
source: content/P7-mathematical-statistics/02-decision-theory/06-dcsn-stein.md
source_hash: "5b04e3e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$'in dağılımı, $\theta \in \mathbb{R}^d$ olmak üzere $N(\theta, \mathbf{1}_d)$ olsun ve kayıp, $\lvert a - \theta \rvert^2 = \sum_i (a_i - \theta_i)^2$ toplam kare hatası olsun. $X$ kuralının riski $d$'dir. 1956'da Charles Stein, bu kuralın $d \ge 3$ için kabul edilebilir olmadığını ispatladı [@stein1956a]. Daha sonra Willard James ile birlikte daha iyi bir kural için bir formül verdi. Onların teoremini Stein'ın bir özdeşliğiyle ispatlıyoruz [@stein1981].

## Stein özdeşliği

$d = 1$ için özdeşlik tek bir kısmi integrasyondur: $\varphi_0'(x) = -x \, \varphi_0(x)$'tir, dolayısıyla $\int x \, g(x) \, \varphi_0(x) \, dx = \int g'(x) \, \varphi_0(x) \, dx$ olur. Ona $\mathbb{R}^d$'nin bir noktasında pürüzsüz olmayan bir fonksiyon için ihtiyacımız var, dolayısıyla varsayımlar önemlidir.

::: lemma lem:dcsn-stein-identity (Stein özdeşliği) {lean="none: Mathlib has integration by parts, but not this identity for the normal law"}
$X$'in dağılımı $N(\theta, \mathbf{1}_d)$ olsun ve $g \colon \mathbb{R}^d \to \mathbb{R}^d$ ölçülebilir olsun. Her $i = 1, \ldots, d$ için şunları varsayın:

1. $i$ numaralı eksene paralel hemen her doğru üzerinde $g_i$, her sınırlı aralıkta [[absolutely-continuous-function|mutlak sürekli]]dir;
2. $\partial_i g_i(X)$ ve $(X_i - \theta_i) \, g_i(X)$ integrallenebilirdir.

O zaman $\operatorname{div} g = \sum_i \partial_i g_i$ diverjansı ile şu geçerlidir:
$$ E_\theta \langle X - \theta, g(X) \rangle = E_\theta \operatorname{div} g(X) . $$ {#eq:dcsn-stein-identity}
Buna ek olarak $E_\theta \lvert g(X) \rvert^2 < \infty$ ise 2. koşulun ikinci kısmı kendiliğinden sağlanır ve şu geçerlidir:
$$ E_\theta \lvert X + g(X) - \theta \rvert^2 = d + E_\theta \big( 2 \operatorname{div} g(X) + \lvert g(X) \rvert^2 \big) . $$ {#eq:dcsn-stein-risk}
:::

::: proof
1\. koşul gereğince $\partial_i g_i$ kısmi türevi $\mathbb{R}^d$'nin hemen her noktasında vardır.

*Tek bir doğru.* $h \colon \mathbb{R} \to \mathbb{R}$ her sınırlı aralıkta mutlak sürekli olsun, $s \in \mathbb{R}$ ve $w(t) = \varphi_0(t - s)$ olsun ve $h' w$ ile $(t - s) h w$, $\mathbb{R}$ üzerinde integrallenebilir olsun. O zaman $hw$ sınırlı aralıklarda mutlak süreklidir ve türevi $h' w - (t - s) h w$'dir. Dolayısıyla $a < b$ için @thm:ldiff-ftc şunu verir:
$$ h(b) w(b) - h(a) w(a) = \int_a^b \big( h'(t) - (t - s) h(t) \big) w(t) \, dt . $$ {#eq:dcsn-one-line}
$b \to \infty$ iken sağ taraf yakınsar, dolayısıyla $h(b) w(b)$'nin bir limiti vardır. Limit $0$ olmasaydı, $\lvert (t - s) h(t) w(t) \rvert$ bütün büyük $t$'ler için pozitif bir sabitten büyük olurdu ve integrallenebilir olmazdı. Demek ki limit $0$'dır. Aynı biçimde $a \to -\infty$ iken $h(a) w(a) \to 0$ olur. Dolayısıyla $\int h' w = \int (t - s) h w$'dir.

*Bütün doğrular.* $i$'yi sabitleyin. $X$'in yoğunluğu, $\varphi_0(x_k - \theta_k)$'ların çarpımıdır. 2. koşul ve Fubini teoremi (@thm:fub-fubini) gereğince, $i$ numaralı eksene paralel hemen her doğru üzerinde $h(t) = g_i(x_1, \ldots, t, \ldots, x_d)$ fonksiyonu, $s = \theta_i$ ile birinci adımın varsayımlarını sağlar. Demek ki doğru üzerindeki iki integral eşittir. Öteki koordinatlar üzerinden integral alın; bu, $E_\theta (X_i - \theta_i) g_i(X) = E_\theta \, \partial_i g_i(X)$ verir. Sonra $i$ üzerinden toplayın.

*Risk.* $E_\theta \lvert g(X) \rvert^2 < \infty$ ise $(X_i - \theta_i) g_i(X)$, ikinci momentleri sonlu iki değişkenin çarpımıdır, dolayısıyla integrallenebilirdir. $\lvert (X - \theta) + g(X) \rvert^2$'yi açın ve ortadaki terim için @eq:dcsn-stein-identity eşitliğini kullanın.
:::

Yalnızca $\partial_i g_i(X)$'in integrallenebilir olması, **Stein özdeşliği**nin (Stein's identity) 2. koşulunun yerini tutmaz. $d = 2$ ve $g(x) = (c(x_2), 0)$ için diverjans $0$'dır. $c(X_2)$ integrallenebilir değilse, örneğin $c(x_2) = e^{x_2^2}$ ise, @eq:dcsn-stein-identity eşitliğinin sol tarafının anlamı yoktur.

@eq:dcsn-stein-risk eşitliğinin sağ tarafı, $\theta$ içermeyen $d + 2 \operatorname{div} g(X) + \lvert g(X) \rvert^2$'nin ortalamasıdır. Demek ki veriler, kuralın riskinin yansız bir kestirimini verir.

## James ve Stein teoremi

Her yerde $2 \operatorname{div} g + \lvert g \rvert^2 < 0$ ise risk $d$'den küçüktür. Bu, $-c x/\lvert x \rvert^2$ biçimindeki uygun bir $g$ için geçerlidir.

::: theorem thm:dcsn-james-stein (James ve Stein) {lean="none: Mathlib has no estimators for the normal mean"}
$X$'in dağılımı $d \ge 3$ olmak üzere $N(\theta, \mathbf{1}_d)$ olsun.
$$ \delta_{JS}(X) = \Big( 1 - \frac{d - 2}{\lvert X \rvert^2} \Big) X , \qquad \delta_{JS}(0) = 0 , $$ {#eq:dcsn-james-stein}
kuralının riski şudur:
$$ R(\theta, \delta_{JS}) = d - (d - 2)^2 \, E_\theta \lvert X \rvert^{-2} < d \qquad \text{şu değerlerin her biri için: } \theta \in \mathbb{R}^d . $$ {#eq:dcsn-james-stein-risk}
Demek ki $X$ kabul edilebilir değildir. $\theta = 0$ noktasında $\delta_{JS}$'nin riski her $d \ge 3$ için $2$'dir.
:::

::: proof
*Sonlu bir ortalama.* $X$'in yoğunluğu en çok $1$'dir. Kutupsal koordinatlarda $\lvert x \rvert^{-2}$'nin birim yuvar üzerindeki integrali, bir sabit çarpı $\int_0^1 r^{d - 3} \, dr$'dir ve bu $d \ge 3$ için sonludur. Yuvarın dışında $\lvert x \rvert^{-2} \le 1$'dir. Demek ki $E_\theta \lvert X \rvert^{-2} < \infty$'dur ve bu ortalama pozitiftir.

*Lemmanın varsayımları.* $g(x) = -(d - 2) x/\lvert x \rvert^2$ ve $g(0) = 0$ olsun. Bir eksene paralel olan ve $0$'ı içermeyen bir doğru, $g$'nin pürüzsüz olduğu kümede kalır, dolayısıyla 1. koşul sağlanır. $x \ne 0$ için şunlar geçerlidir:
$$ \begin{aligned} \partial_i g_i(x) &= -(d - 2) \Big( \frac{1}{\lvert x \rvert^2} - \frac{2 x_i^2}{\lvert x \rvert^4} \Big) , \\ \operatorname{div} g(x) &= -\frac{(d - 2)^2}{\lvert x \rvert^2} , \\ \lvert g(x) \rvert^2 &= \frac{(d - 2)^2}{\lvert x \rvert^2} . \end{aligned} $$
Bütün bu fonksiyonların mutlak değeri en çok $(d - 2)^2/\lvert x \rvert^2$'dir. Demek ki $\partial_i g_i(X)$ integrallenebilirdir ve $E_\theta \lvert g(X) \rvert^2 < \infty$'dur. Şimdi @eq:dcsn-stein-risk, @eq:dcsn-james-stein-risk eşitliğidir.

*$0$ noktasındaki değer.* $\theta = 0$ olsun ve @eq:dcsn-stein-identity eşitliğini $x/\lvert x \rvert^2$ için kullanın. Sol taraf $E_0 \, 1 = 1$, sağ taraf $(d - 2) E_0 \lvert X \rvert^{-2}$'dir. Dolayısıyla $E_0 \lvert X \rvert^{-2} = \frac{1}{d - 2}$ ve risk $d - (d - 2) = 2$'dir.
:::

Bu, **James-Stein kestiricisi**dir (James-Stein estimator). Verileri sabit bir noktaya ya da bir kümeye doğru, burada $0$'a doğru çeken bir kestiriciye **büzme kestiricisi** (shrinkage estimator) denir. Her $v \in \mathbb{R}^d$ için $v + \delta_{JS}(X - v)$ kuralının riski her $\theta$ için $d$'nin altındadır ve $\theta$, $v$'ye yakınsa kazanç büyüktür.

Riski hesaplamak için $\lvert X \rvert^2$'nin [[noncentral-chi-squared-distribution|merkezî olmayan ki-kare dağılımı]]na sahip olduğunu kullanın; bu dağılım, ortalaması $\frac12 \lvert \theta \rvert^2$ olan bir $K$ Poisson değişkeni üzerinden bir karışımdır (@prop:nlm-noncentral-mean). $K = k$ verildiğinde bu, serbestlik derecesi $d + 2k$ olan ki-kare dağılımıdır ve ispatın son adımı, $d$ yerine $d + 2k$ ile, çarpmaya göre tersinin ortalamasını verir. Dolayısıyla şu geçerlidir:
$$ E_\theta \lvert X \rvert^{-2} = E \, \frac{1}{d - 2 + 2K} \ge \frac{1}{d - 2 + \lvert \theta \rvert^2} , $$ {#eq:dcsn-poisson}
burada eşitsizlik Jensen eşitsizliğidir. Aşağıdaki tablo $d = 10$ için bu formülden bulunan riski içerir. $X$ kuralının riski $10$'dur.

| $\lvert \theta \rvert^2$ | $0$ | $5$ | $10$ | $20$ | $40$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\delta_{JS}$'nin riski | $2.00$ | $4.78$ | $6.21$ | $7.59$ | $8.62$ | $9.40$ |

$d = 3$ için risk $\theta = 0$ noktasında $2.00$, $\lvert \theta \rvert^2 = 3$ için $2.59$'dur.

Çarpan nereden geliyor? $\theta$'nın önselinin $N(0, \tau^2 \mathbf{1}_d)$ olduğunu varsayın. Bayes kuralı $\big( 1 - \frac{1}{1 + \tau^2} \big) X$'tir. $\tau^2$'yi bilmiyorsak onu kestirebiliriz. Bu önsel altında $X$'in dağılımı $N(0, (1 + \tau^2) \mathbf{1}_d)$'dir ve $0$ noktasındaki değer gereğince $\frac{d - 2}{\lvert X \rvert^2}$'nin ortalaması $\frac{1}{1 + \tau^2}$'dir. Demek ki $\delta_{JS}$, bilinmeyen çarpanın yansız bir kestirimini kullanan Bayes kuralıdır.

## Hiçbir zaman negatif olmayan bir çarpan

$\lvert X \rvert^2 < d - 2$ ise @eq:dcsn-james-stein içindeki çarpan negatiftir. $0$'da durmak daha iyidir.

::: proposition prop:dcsn-positive-part (Pozitif kısım) {lean="none: Mathlib has no estimators for the normal mean"}
$d \ge 3$ ve $\delta_+(X) = \max\big( 0, \, 1 - \frac{d - 2}{\lvert X \rvert^2} \big) X$ olsun. O zaman her $\theta \in \mathbb{R}^d$ için $R(\theta, \delta_+) < R(\theta, \delta_{JS})$ olur.
:::

::: proof
$u(x) = \frac{d - 2}{\lvert x \rvert^2} - 1$ ve $B = \{x : 0 < \lvert x \rvert^2 < d - 2\}$ olsun. $B$ üzerinde $u > 0$, $\delta_{JS}(x) = -u(x) x$ ve $\delta_+(x) = 0$'dır. $B$'nin dışında iki kural hemen her yerde aynıdır. Dolayısıyla şu geçerlidir:
$$ \begin{aligned} R(\theta, \delta_{JS}) - R(\theta, \delta_+) &= E_\theta \, \mathbf{1}_B(X) \big( \lvert u(X) X + \theta \rvert^2 - \lvert \theta \rvert^2 \big) \\ &= E_\theta \, \mathbf{1}_B(X) \big( u(X)^2 \lvert X \rvert^2 + 2 u(X) \langle X, \theta \rangle \big) . \end{aligned} $$
$B$ üzerinde $u(x) \lvert x \rvert \le (d - 2)/\lvert x \rvert$ olduğundan bütün terimler integrallenebilirdir. Birinci terimin ortalaması pozitiftir. İkinci terim için, $B$ ve $u$, $x \mapsto -x$ altında değişmez. $X$'in $p_\theta$ yoğunluğu, bir $q > 0$ çift fonksiyonuyla $p_\theta(x) = q(x) \, e^{\langle x, \theta \rangle}$ eşitliğini sağlar. $x$ üzerinden ve $-x$ üzerinden alınan integrallerin ortalamasını alın:
$$ E_\theta \, \mathbf{1}_B(X) \, u(X) \langle X, \theta \rangle = \frac12 \int_B u(x) \, q(x) \, \langle x, \theta \rangle \big( e^{\langle x, \theta \rangle} - e^{-\langle x, \theta \rangle} \big) \, dx \ge 0 , $$
çünkü her $s$ gerçek sayısı için $s (e^s - e^{-s}) \ge 0$'dır. Demek ki risklerin farkı $\theta = 0$ için de pozitiftir.
:::

$\theta = 0$ noktasında risk $2$'den, $d = 10$ için $1.26$'ya, $d = 3$ için $1.60$'a iner. @fig:dcsn-stein-risk iki kuralı da gösteriyor. $\delta_+$ kuralı da kabul edilebilir değildir ([@brown1971a] kaynağından, yalnızca ifade): bu problem için kabul edilebilir bir kural $x$'in pürüzsüz bir fonksiyonudur, $\delta_+$'nın ise $\lvert x \rvert^2 = d - 2$ olduğunda bir köşesi vardır.

::: figure fig:dcsn-stein-risk {fig=p7-dcsn-stein-risk width=1.0 panels=2}
$\mathbb{R}^d$ içindeki normal bir ortalama için üç kuralın riski, $\lvert \theta \rvert^2$'nin fonksiyonu olarak: $X$ gözlemi ($d$ yüksekliğindeki doğru), James-Stein kuralı (düz) ve onun pozitif kısmı (kesikli). (a) $d = 3$. (b) $d = 10$.
:::

## On sekiz vurucu

::: example ex:dcsn-players (Vuruş ortalamaları)
Bradley Efron ve Carl Morris, 18 beyzbol oyuncusunun 1970 sezonundaki ilk 45 vuruş hakkından sonraki vuruş ortalamalarını ele aldı [@efronmorris1975]. Görev, her oyuncunun sezonun geri kalanındaki $p_i$ ortalamasını öngörmektir. Vuruş ortalaması, isabetli vuruşların payıdır. Bir oyuncunun her vuruş hakkında isabetli vuruş olasılığı $q_i$ ise $y_i$'nin varyansı $q_i(1 - q_i)/45$'tir ve $y_i$ yaklaşık olarak normaldir. Sonraki çok sayıda vuruş hakkı üzerinden alınan $p_i$ ortalaması, bilinmeyen $q_i$'nin yerini tutar.

18 ortalamanın ortalaması $\bar y = 0.265$'tir. Bütün $y_i$'lerin varyansı olarak $v = \bar y (1 - \bar y)/45$ alındığında büzülmüş değerler şunlardır:
$$ z_i = \bar y + c \, (y_i - \bar y) , \qquad c = 1 - \frac{(18 - 3) \, v}{\sum_i (y_i - \bar y)^2} = 0.212 . $$ {#eq:dcsn-players}
$\bar y$ aynı verilerden geldiği için $d - 2$ sayısının yerini $d - 3$ alır (@exr:dcsn-common-mean). Bu, onların 1977 tarihli makalesindeki hesaptır [@efronmorris1977]. Ortalaması $0.400$ olan Roberto Clemente için bu $0.294$ verir; sezonun geri kalanında ortalaması $0.346$ oldu. Thurman Munson için $0.178$, $0.247$ olur; onun ortalaması $0.316$ oldu.

Kare hataların toplamı ilk ortalamalar için $\sum_i (y_i - p_i)^2 = 0.075$, büzülmüş olanlar için $\sum_i (z_i - p_i)^2 = 0.021$'dir. (Makalede $0.077$ ve $0.022$ yazar. Biz üç ondalık basamaklı tablodan hesapladık.) 18 oyuncunun 16'sı için $z_i$ sayısı $p_i$'ye $y_i$'den daha yakındır. @fig:dcsn-players hepsini gösteriyor.
:::

::: figure fig:dcsn-players {fig=p7-dcsn-players width=0.75}
18 oyuncunun her biri için çizgilerle birleştirilmiş üç sayı: 45 vuruş hakkından sonraki $y_i$ ortalaması (üstte), büzülmüş $z_i$ değeri (ortada) ve sezonun geri kalanındaki $p_i$ ortalaması (altta). Noktalı düşey çizgi $0.265$ ortak ortalamasıdır. $y_i$'nin $p_i$'ye daha yakın olduğu iki oyuncunun çizgileri kesiklidir. $y_i$'leri aynı olan oyuncular aynı noktayı paylaşır.
:::

::: pitfall pit:dcsn-one-coordinate (Kazanç toplamdadır)
Stein olgusu, toplam kare hata hakkında bir ifadedir. Tek bir koordinatın hatası büyüyebilir. $d = 10$ ve $\theta = (3, 0, \ldots, 0)$ olsun. Birinci koordinatın $E_\theta (\delta_{JS}(X)_1 - \theta_1)^2$ riski $2.84$'tür, $X_1$'in riski ise $1$'dir. Ötekiler $0$'a yakınken $0$'dan uzakta olan bir koordinat, geri kalanların kazancının bedelini öder.
:::

::: check chk:dcsn-stein
1. Bir $c$ gerçek sayısı için $cX$'in riskini @eq:dcsn-stein-risk ile bulun. Doğrudan bir hesapla karşılaştırın.
2. $d = 2$ için @eq:dcsn-james-stein formülü ne verir? Teorem $d = 2$ hakkında neden hiçbir şey söylemez?
3. $X$'in dağılımı, bilinen bir $\sigma^2$ ile $N(\theta, \sigma^2 \mathbf{1}_d)$ olsun. James-Stein kuralını ve $\theta = 0$ noktasındaki riskini yazın.
:::
