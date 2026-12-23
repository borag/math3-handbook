---
title: "Sıfır olan momentler"
source: content/C6-signal-processing/07-wavelets/06-wvlt-moments.md
source_hash: "3e21abf6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:wvlt-four-taps örneğindeki rampada dört katsayılı filtrenin ayrıntıları $0$'dır, Haar'ınkiler ise değildir. Nedeni, filtrenin $\pi$ frekansındaki bir denklemidir. Bu kısımda $h$, @thm:wvlt-cohen teoremindeki gibi bir filtre, $\varphi$ ve $\psi$ de onun fonksiyonlarıdır. İkisinin de desteği sınırlıdır, dolayısıyla aşağıdaki bütün integraller vardır.

::: definition def:wvlt-vanishing-moments (Sıfır olan momentler)
Desteği sınırlı bir $\psi$ fonksiyonu şu koşulu sağlıyorsa $\psi$'nin $p$ tane **sıfır olan moment**i (vanishing moments) vardır:
$$ \int_{\mathbb{R}} x^m \, \psi(x) \, dx = 0 \qquad \text{şu değerler için: } m = 0, 1, \dots, p - 1 . $$ {#eq:wvlt-moments}
:::

::: lean def:wvlt-vanishing-moments
:::

O zaman $\psi$, derecesi $p$'den küçük olan her polinoma ortogonaldir, her $\psi_{j, k}$ de öyle. Haar dalgacığının bir tane sıfır olan momenti vardır, çünkü birinci momenti $\int x \, \psi(x) \, dx = -\frac14$'tür.

::: proposition prop:wvlt-strang-fix (Momentler, sıfırlar ve polinomlar) {lean="none: the equivalence of vanishing moments, zeros of m_0 and the reproduction of polynomials needs the Strang-Fix theory on L^2 of the line, which Mathlib does not have"}
$p \ge 1$ için şunlar denktir.

1. $\psi$ dalgacığının $p$ tane sıfır olan momenti vardır.
2. $m_0$ fonksiyonunun $\omega = \pi$'de, mertebesi en az $p$ olan bir sıfırı vardır.
3. Derecesi $m < p$ olan her $q$ polinomu için, derecesi $m$ olan ve şu eşitliği sağlayan bir $\tilde q$ polinomu vardır:
$$ q(x) = \sum_{k \in \mathbb{Z}} \tilde q(k) \, \varphi(x - k) \qquad \text{hemen her değer için: } x . $$ {#eq:wvlt-polynomials}
:::

3\. maddedeki toplamın her $x$'te sonlu sayıda sıfırdan farklı terimi vardır. Demek ki her noktanın yakınında, derecesi $p$'den küçük bir polinom, $\varphi$ pürüzlü görünebildiği hâlde, $\varphi$'nin ötelemelerinin bir bileşimidir.

::: proof
*1 ve 2.* $\hat\psi$ dönüşümü pürüzsüzdür ve $m$ kez kullanılan @prop:ftr-derivative gereğince $0$'daki $m$. mertebeden türevi $(-2\pi i)^m \int x^m \psi(x) \, dx$'tir. Demek ki 1. madde, $\hat\psi$'nin $0$'da mertebesi en az $p$ olan bir sıfırı olduğunu söyler. @eq:wvlt-psi ve @eq:wvlt-m1 gereğince şu geçerlidir:
$$ \hat\psi(\xi) = m_1(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) = -e^{-i\pi\xi} \, \overline{m_0(\pi\xi + \pi)} \, \hat\varphi\big( \tfrac\xi2 \big) , \qquad \hat\varphi(0) = 1 . $$
Demek ki $\hat\psi$'nin $0$'daki ve $m_0$'ın $\pi$'deki sıfırının mertebeleri aynıdır.

*2, 3'ü gerektirir.* Önce, $\hat\varphi$'nin her $l \ne 0$ tam sayısında mertebesi en az $p$ olan bir sıfırı vardır. $l'$ tek sayı olmak üzere $l = 2^r l'$ yazın. $\hat\varphi$ için @eq:wvlt-iterate çarpımında $m_0(2\pi\xi/2^{r + 1})$ çarpanının $\xi = l$'deki argümanı $\pi l'$'dür ve bu çarpanın orada mertebesi en az $p$ olan bir sıfırı vardır. Öbür çarpanlar pürüzsüzdür.

$m < p$ olsun. $\sum_k (x - k)^m \varphi(x - k)$ fonksiyonunun periyodu $1$'dir. @prop:psum-periodization-coefficients gereğince $l$ indisli Fourier katsayısı, $x^m \varphi(x)$'in $l$'deki dönüşümüdür. @prop:ftr-derivative gereğince bu, $\hat\varphi$'nin $l$'deki $m$. mertebeden türevinin bir katıdır, dolayısıyla $l \ne 0$ için $0$'dır. @thm:fser-uniqueness gereğince
$$ \sum_{k \in \mathbb{Z}} (x - k)^m \, \varphi(x - k) = \mu_m , \qquad \mu_m = \int_{\mathbb{R}} x^m \varphi(x) \, dx , \quad \mu_0 = 1 , $$ {#eq:wvlt-constant-sums}
ve bu, hemen her $x$ için geçerlidir. Şimdi $k = x - (x - k)$ yazın ve açın:
$$ \sum_k k^m \, \varphi(x - k) = \sum_{i=0}^m \binom mi x^{m - i} (-1)^i \mu_i = x^m + (\text{derecesi daha küçük terimler}) . $$
Demek ki $\tilde q \mapsto \sum_k \tilde q(k) \varphi(x - k)$ doğrusal dönüşümü, derecesi $p$'den küçük olan polinomları, aynı dereceden ve başkatsayısı aynı olan polinomlara gönderir. $1, x, \dots, x^{p - 1}$ tabanındaki matrisi, köşegeninde $1$ bulunan bir üçgen matristir. Demek ki bir tersi vardır.

*3, 1'i gerektirir.* @eq:wvlt-polynomials toplamının yalnızca sonlu sayıda terimi $\psi$'nin desteğinin bir yerinde sıfırdan farklıdır. Her $\varphi(x - k)$, $V_0$'da ve $\psi$, $W_0$'dadır, dolayısıyla $\langle \psi, q \rangle = \sum_k \tilde q(k) \langle \psi, \varphi(\cdot - k) \rangle = 0$'dır. $q = x^m$ için bu, bir eşlenik dışında, @eq:wvlt-moments eşitliğidir.
:::

$p = 1$ için @eq:wvlt-constant-sums denklemi $\sum_k \varphi(x - k) = 1$ olduğunu söyler. Bu, burada her zaman geçerlidir, çünkü @eq:wvlt-sum gereğince $m_0(\pi) = 0$'dır.

## Pürüzsüz fonksiyonların katsayıları küçüktür

@def:mcont-holder gereğince $|f(x) - f(y)| \le K |x - y|^\alpha$ ise bir fonksiyon, $\alpha \le 1$ mertebesinden Hölder'dir. $\alpha > 1$ için $m$, $\alpha$'dan küçük olan en büyük tam sayı olsun. $f$'nin $m$ sürekli türevi varsa ve $f^{(m)}$, $K$ sabitiyle $\alpha - m$ mertebesinden Hölder ise $f$'ye, $K$ sabitiyle $\alpha$ *mertebesinden Hölder* deriz. $\alpha = 2$ için, $|f''| \le K$ ise bu geçerlidir.

::: theorem thm:wvlt-decay (Katsayıların büyüklüğü) {lean="none: the decay of wavelet coefficients of Holder functions needs the vanishing moments and the decay of the wavelet, with a Taylor bound that has no short proof from Mathlib"}
$\psi$'nin $p$ tane sıfır olan momenti olsun ve $f$, $\mathbb{R}$ üzerinde, $K$ sabitiyle, $\alpha \le p$ mertebesinden Hölder olsun. O zaman bütün $j$ ve $k$ için şu geçerlidir:
$$ |\langle \psi_{j, k}, f \rangle| \le C \, 2^{-j(\alpha + 1/2)} , \qquad C = K \int_{\mathbb{R}} |y|^\alpha \, |\psi(y)| \, dy . $$ {#eq:wvlt-decay}
Verilen $j$ ve $k$ için $f$'nin koşulu, $k 2^{-j}$'yi ve $\psi_{j, k}$'nin desteğini içeren en kısa aralıkta sağlaması yeter.
:::

::: proof
$x = 2^{-j}(y + k)$ koyun:
$$ \langle \psi_{j, k}, f \rangle = 2^{-j/2} \int_{\mathbb{R}} \overline{\psi(y)} \, f\big( k 2^{-j} + 2^{-j} y \big) \, dy . $$
$T$, $f$'nin $x_0 = k 2^{-j}$ noktasındaki, $m$. dereceden Taylor polinomu olsun. Taylor teoremi gereğince $x_0$ ile $x_0 + u$ arasında, şunu sağlayan bir $z$ noktası vardır:
$$ |f(x_0 + u) - T(u)| = \frac{|u|^m}{m!} \, \big| f^{(m)}(z) - f^{(m)}(x_0) \big| \le K |u|^\alpha . $$
Karmaşık bir $f$ için kalanın integral biçimi aynı sınırı verir. $m < \alpha \le p$ olduğundan $\psi$ fonksiyonu $y \mapsto T(2^{-j} y)$ polinomuna ortogonaldir. Demek ki onu integralin içinde çıkarabiliriz. Kalan, en çok $2^{-j/2} \cdot K 2^{-j\alpha} \int |y|^\alpha |\psi(y)| \, dy$'dir.
:::

Demek ki daha çok sıfır olan moment, daha küçük katsayılar demektir, ama yalnızca $f$'nin pürüzsüzlüğü elverdiği ölçüde. $p$ sınırlı türevi olan bir fonksiyon her ölçekte $2^{-p - 1/2}$ çarpanını alır.

*Bir sıçramada.* $f$, $x_0$'daki, yüksekliği $c$ olan bir sıçrama dışında pürüzsüz olsun. $D$ bir doğal sayı olmak üzere $\psi$, $D$ uzunluğunda bir aralık üzerinde yaşasın. Her ölçekte en çok $D$ tane $\psi_{j, k}$ fonksiyonunun desteğinin içinde $x_0$ noktası vardır. Bunlar için, $t = 2^j x_0 - k$ ile, şu geçerlidir:
$$ \langle \psi_{j, k}, f \rangle = c \, 2^{-j/2} \int_t^\infty \overline{\psi(y)} \, dy + O\big( 2^{-3j/2} \big) . $$ {#eq:wvlt-jump-size}
Demek ki bir sıçramadaki az sayıda katsayı, Haar için @eq:wvlt-jump-third içindeki gibi, yalnızca $2^{-j/2}$ gibi azalır. Öbürlerinin hepsi teoreme uyar (@fig:wvlt-jump).

::: figure fig:wvlt-jump {fig=c6-wvlt-jump width=0.95}
Solda: $0.3$'te yüksekliği $1$ olan bir sıçramasıyla $\sin 2\pi x$ fonksiyonu. Sağda: dört katsayılı dalgacık için her ölçeğin en büyük katsayısı, $2$'nin kuvvetlerinin ölçeğinde. Üstteki noktalar sıçramayla karşılaşan üç dalgacığa aittir. Eğimi $-\frac12$ olan bir doğrunun altında kalırlar, aradaki çarpan $4$'ten küçüktür. Alttaki noktalar öbürlerinin hepsine aittir ve eğimi $-\frac52$ olan bir doğrunun üzerindedir.
:::

::: example ex:wvlt-two-rates (Sayılarla iki hız)
Dört katsayılı dalgacık için $\int \psi = \int y \, \psi = 0$ ve $\int y^2 \psi(y) \, dy = -\frac{\sqrt3}{8}$'dir. Demek ki $f$'nin pürüzsüz olduğu yerde $|\langle \psi_{j, k}, f \rangle| \approx \frac{\sqrt3}{16} \, |f''| \, 2^{-5j/2}$'dir. $f = \sin 2\pi x$ için $|f''|$'nün en büyük değeri $4\pi^2$'dir ve bu, $4.274 \cdot 2^{-5j/2}$ verir. $j = 10$ ölçeğinde bu $1.3 \cdot 10^{-7}$'dir. @fig:wvlt-jump içindeki sıçramada en büyük katsayı bu ölçekte $4.4 \cdot 10^{-3}$'tür, yani öbürünün $30\,000$ katından büyüktür.
:::

Kısmi bir karşıt vardır. $\psi$'nin kendisinin $\alpha$'dan büyük bir mertebeden Hölder olduğunu, $\alpha < p$'nin tam sayı olmadığını ve $f$'nin sınırlı ve sürekli olduğunu varsayalım. @eq:wvlt-decay, bir $C$ sabitiyle, her $j \ge 0$ ve her $k$ için geçerliyse $f$, $\alpha$ mertebesinden Hölder'dir [@daubechies1992, Bölüm 9]. Bunu ispatlamıyoruz. Fourier dönüşümünde katsayıların büyüklüğü yalnızca bütün fonksiyonun pürüzsüzlüğünü anlatır. Dalgacık katsayıları ayrıca pürüzsüz parçaların nerede olduğunu gösterir.

::: check chk:wvlt-moments
1. @eq:wvlt-four filtresinin dalgacığının kaç tane sıfır olan momenti vardır?
2. Bir fonksiyonun üç sınırlı türevi ve $\psi$'nin iki tane sıfır olan momenti vardır. Katsayıların sınırı bir ölçekten sonrakine hangi çarpanla iner?
3. Bir filtrenin $8$ katsayısı vardır. Her ölçeğin kaç katsayısı tek bir sıçramayla karşılaşabilir?
:::
