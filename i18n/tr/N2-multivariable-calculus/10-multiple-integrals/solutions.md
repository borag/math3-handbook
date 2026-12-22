---
title: Çözümler
source: content/N2-multivariable-calculus/10-multiple-integrals/solutions.md
source_hash: "affc5937"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mult-boxes
1. Dört alt kutu $[0, \tfrac12] \times [0, 1]$, $[\tfrac12, 1] \times [0, 1]$, $[0, \tfrac12] \times [1, 2]$ ve $[\tfrac12, 1] \times [1, 2]$ kutularıdır ve her birinin alanı $\tfrac12$'dir. Fonksiyon $x$'te ve $y$'de artar, bu yüzden bir alt kutudaki en küçük değeri sol alt köşede, en büyük değeri sağ üst köşede alır. En küçük değerler $0, \tfrac12, 1, \tfrac32$'tür, dolayısıyla $L(f, P) = \tfrac12 \cdot 3 = \tfrac32$. En büyük değerler $\tfrac32, 2, \tfrac52, 3$'tür, dolayısıyla $U(f, P) = \tfrac12 \cdot 9 = \tfrac92$. İntegral olan 3, bu ikisinin arasındadır.
2. $Q$'nun her $P$ bölüntüsü için her $m_R$ ve her $M_R$ değeri $c$'dir, bu yüzden @lem:mult-volume-sum gereğince $L(c, P) = U(c, P) = c \sum_R v(R) = c \, v(Q)$ olur. Yani alt integral de üst integral de $c \, v(Q)$'dur.
:::

::: answer chk:mult-continuous
1. $\eta = f(\mathbf{a})/2 > 0$ olsun. Süreklilikten, $\mathbf{a}$'yı içeren, $v(R) > 0$ olan ve üzerinde $f \ge \eta$ olan bir $R \subseteq Q$ kutusu vardır. $R$'yi alt kutularından biri olarak içeren, $Q$ kutusunun bir $P$ bölüntüsünü alın. Diğer alt kutularda $f \ge 0$ olduğu için $\int_Q f \ge L(f, P) \ge \eta \, v(R) > 0$ olur.
2. Çapı $\delta$ olan bir alt kutuda $f$'nin en büyük ve en küçük değeri en çok $2\sqrt2 \, \delta$ kadar farklıdır. Dolayısıyla $U(f, P) - L(f, P) \le 2\sqrt2 \, \delta \, v(Q) = 2\sqrt2 \, \delta$ olur ve $\delta \le 0.01/(2\sqrt2) \approx 0.0035$ yeterlidir. Kenarı $h$ olan karelerde çap $h\sqrt2$'dir, bu yüzden $h \le 0.0025$ yeterlidir. Bu da her kenarda 400 aralık demektir.
:::

::: answer chk:mult-content
1. Sınır, üç doğru parçasının birleşimidir. Her parça bir aralık üzerinde sürekli bir fonksiyonun grafiğidir: $x \in [0, 1]$ için $y = 0$ ve $y = 1 - x$, ya da $y \in [0, 1]$ için $x = 0$. @prop:content-zero-graph gereğince her birinin içeriği sıfırdır ve içeriği sıfır olan üç kümenin birleşiminin içeriği de sıfırdır.
2. Fonksiyon sınırlıdır ve çember dışında süreklidir; çemberin içeriği sıfırdır. Bu yüzden @thm:mult-integrable-content-zero gereğince $D$ üzerinde integrallenebilirdir. $f - 1$ fonksiyonu çemberin dışında sıfırdır, dolayısıyla integrali 0'dır ve $\int_D f = \int_D 1 = v(D)$ olur. 5 değeri integrali değiştirmez; integral, diskin alanı olan $\pi$'dir.
:::

::: answer chk:mult-fubini
1. İçte $y$ varken: $\int_0^1 \int_1^2 (x^2 + y) \, dy \, dx = \int_0^1 (x^2 + \tfrac32) \, dx = \tfrac13 + \tfrac32 = \tfrac{11}{6}$. İçte $x$ varken: $\int_1^2 \int_0^1 (x^2 + y) \, dx \, dy = \int_1^2 (\tfrac13 + y) \, dy = \tfrac13 + \tfrac32 = \tfrac{11}{6}$.
2. @ex:mult-product gereğince $\iiint_{[0,1]^3} xyz \, dV = (\tfrac12)^3 = \tfrac18$. Sonra $\iiint x \, dV = \tfrac12$ ve $\iiint yz \, dV = \tfrac14$, dolayısıyla ikinci integral $\tfrac34$'tür.
:::

::: answer chk:mult-regions
1. Eğriler $x = 0$ ve $x = 1$'de kesişir ve aralarında $x^2 \le x$ olur. Birinci tür bölge olarak alan $\int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$'dir. İkinci tür bölge olarak, $0 \le y \le 1$ için $y \le x \le \sqrt y$ olur ve alan $\int_0^1 (\sqrt y - y) \, dy = \tfrac23 - \tfrac12 = \tfrac16$'dir.
2. Bölge, $0 \le y \le x \le 1$ üçgenidir. Diğer sırayla,
$$ \int_0^1 \int_0^x \sin(x^2) \, dy \, dx = \int_0^1 x \sin(x^2) \, dx = \Big[ -\tfrac12 \cos(x^2) \Big]_0^1 = \frac{1 - \cos 1}{2} \approx 0.2298 . $$
:::

::: answer chk:mult-mass
1. Alan $\tfrac12$'dir ve $\iint x \, dA = \int_0^1 x (1 - x) \, dx = \tfrac16$. Bu yüzden $\bar x = \tfrac13$ olur ve $x \leftrightarrow y$ simetrisinden $\bar y = \tfrac13$ de olur. Ağırlık merkezi, üç köşenin ortalaması olan $(\tfrac13, \tfrac13)$ noktasıdır.
2. Kütle $\iint (x + y) \, dA = \tfrac12 + \tfrac12 = 1$'dir. Sonra $\iint x (x + y) \, dA = \tfrac13 + \tfrac14 = \tfrac{7}{12}$, dolayısıyla $\bar x = \tfrac{7}{12}$ ve simetriden $\bar y = \tfrac{7}{12}$ olur. Kütle merkezi $(\tfrac12, \tfrac12)$ noktasından ağır köşe $(1, 1)$'e doğru kayar.
:::

::: answer chk:mult-cubature
1. $k = 1$ için tek nokta $(\tfrac12, \tfrac12)$'dir ve kural $\tfrac12$ verir; hata $\tfrac23 - \tfrac12 = \tfrac16$'dir. $k = 2$ için noktalar $(\tfrac14, \tfrac14)$, $(\tfrac34, \tfrac14)$, $(\tfrac14, \tfrac34)$ ve $(\tfrac34, \tfrac34)$'tür ve değerler $\tfrac18, \tfrac58, \tfrac58, \tfrac98$'dur. Ortalamaları $\tfrac58 = 0.625$'tir ve hata $\tfrac{1}{24}$'dir. Kenarları yarıya bölmek hatayı 4'e böldü; @prop:mult-midpoint-error de bunu öngörür.
2. Kural $2^{20} = 1\,048\,576$ nokta kullanır. Monte Carlo'nun standart hatası $\sigma \, v(Q)/\sqrt N = 1/\sqrt N$'dir ve bu, $N = 10^4$ için $0.01$ eder; boyuttan bağımsızdır.
:::

::: answer chk:mult-improper
1. $Q_a$ karesi üzerinde @ex:mult-product, $\int_{-a}^a e^{-x^2} \, dx \cdot \int_{-a}^a e^{-4y^2} \, dy$ verir. $u = 2y$ ile ikinci çarpan $\tfrac12 \int_{-2a}^{2a} e^{-u^2} \, du$ olur. $a \to \infty$ iken çarpım $\sqrt\pi \cdot \tfrac12 \sqrt\pi = \tfrac{\pi}{2}$'ye yakınsar.
2. $[1, a]^2$ üzerinde integral $\big( \int_1^a x^{-2} \, dx \big)^2 = (1 - 1/a)^2$'dir ve 1'e doğru artar. Yani integral sonludur ve 1'e eşittir.
:::

## Alıştırmalar

::: solution exr:mult-box-practice
1. $\int_0^2 \int_0^1 (x^2 y + 3y^2) \, dy \, dx = \int_0^2 (\tfrac12 x^2 + 1) \, dx = \tfrac43 + 2 = \tfrac{10}{3}$.
2. @ex:mult-product gereğince integral $\int_0^\pi \sin x \, dx \cdot \int_0^{\pi/2} \cos y \, dy = 2 \cdot 1 = 2$'dir.
3. Kutunun hacmi 6'dır ve $\iiint x \, dV = 6 \cdot \tfrac12$, $\iiint y \, dV = 6 \cdot 1$, $\iiint z \, dV = 6 \cdot \tfrac32$. Böylece integral $3 + 6 + 9 = 18$'dir.
:::

::: solution exr:mult-region-practice
1. Üçgen, $0 \le x \le 2$, $0 \le y \le 2 - x$ bölgesidir. $x \leftrightarrow y$ simetrisinden integral $2 \iint_D x \, dA = 2 \int_0^2 x (2 - x) \, dx = 2 \cdot \tfrac43 = \tfrac83$'dir.
2. $\int_0^4 \int_0^{\sqrt x} y \, dy \, dx = \int_0^4 \tfrac12 x \, dx = 4$.
3. Paraboller $x^2 = 2 - x^2$ olduğu yerde, yani $x = \pm 1$'de kesişir. Alan $\int_{-1}^1 (2 - 2x^2) \, dx = 4 - \tfrac43 = \tfrac83$'dir.
:::

::: solution exr:mult-sums-practice
1. Fonksiyon her iki değişkende de artar, bu yüzden her birim karede en küçük değeri sol alt köşede, en büyük değeri sağ üst köşede alır. $[0,1] \times [0,1]$, $[1,2] \times [0,1]$, $[0,1] \times [1,2]$ ve $[1,2] \times [1,2]$ karelerinde en küçük değerler $0, 1, 2, 3$ ve en büyük değerler $3, 4, 5, 6$'dır. Her karenin alanı 1'dir, dolayısıyla $L(f, P) = 6$ ve $U(f, P) = 18$.
2. Merkezler $(\tfrac12, \tfrac12)$, $(\tfrac32, \tfrac12)$, $(\tfrac12, \tfrac32)$ ve $(\tfrac32, \tfrac32)$'dir ve değerler $\tfrac32, \tfrac52, \tfrac72, \tfrac92$'dur. Orta nokta toplamı $12$'dir.
3. $\int_0^2 \int_0^2 (x + 2y) \, dy \, dx = \int_0^2 (2x + 4) \, dx = 4 + 8 = 12$ ve $6 \le 12 \le 18$. Fonksiyonun derecesi 1'dir, bu yüzden bir karenin $\mathbf{c}$ merkezi için $f(\mathbf{c} + \mathbf{v}) - f(\mathbf{c}) = -\big( f(\mathbf{c} - \mathbf{v}) - f(\mathbf{c}) \big)$ olur. $\mathbf{c} + \mathbf{v}$ ve $\mathbf{c} - \mathbf{v}$ noktalarının ikisi de karenin içindedir, bu yüzden kare üzerindeki integral, karenin alanı çarpı $f(\mathbf{c})$'dir. Bu aynı zamanda $M = 0$ için @prop:mult-midpoint-error sonucudur.
:::

::: solution exr:mult-mass-practice
1. $m = \int_0^1 \int_0^1 (1 + x) \, dy \, dx = 1 + \tfrac12 = \tfrac32$.
2. $\iint x (1 + x) \, dA = \tfrac12 + \tfrac13 = \tfrac56$, dolayısıyla $\bar x = \tfrac56 / \tfrac32 = \tfrac59$. @ex:mult-product gereğince $\iint y (1 + x) \, dA = \tfrac12 \cdot \tfrac32 = \tfrac34$, dolayısıyla $\bar y = \tfrac12$. Kütle merkezi $(\tfrac59, \tfrac12)$, karenin merkezi $(\tfrac12, \tfrac12)$'nin sağındadır, çünkü yoğunluk $x$ ile artar ve sağ yarı daha ağırdır. Yoğunluk $y$'ye bağlı değildir, bu yüzden $\bar y$ o yöndeki merkezdir.
3. $z$ eksenine uzaklığın karesi $x^2 + y^2$'dir. Böylece şu bulunur:
$$ I = \iint (x^2 + y^2)(1 + x) \, dA = \int_0^1 (x^2 + x^3) \, dx + \int_0^1 (1 + x) \, dx \int_0^1 y^2 \, dy = \frac{7}{12} + \frac32 \cdot \frac13 = \frac{13}{12} . $$
:::

::: solution exr:mult-order-practice
1. Bölge $0 \le y \le 1$, $\sqrt y \le x \le 1$'dir; bu aynı zamanda $0 \le x \le 1$, $0 \le y \le x^2$ bölgesidir. Dolayısıyla integral $\int_0^1 x^2 \sqrt{1 + x^3} \, dx = \big[ \tfrac29 (1 + x^3)^{3/2} \big]_0^1 = \tfrac29 (2\sqrt2 - 1) \approx 0.4063$'tür.
2. Bölge $0 \le x \le 1$, $0 \le y \le 2x$'tir. Dolayısıyla integral $\int_0^1 2x \, e^{x^2} \, dx = e - 1$'dir.
3. Bölge $0 \le x \le y \le 1$'dir. Dolayısıyla integral $\int_0^1 \frac{\sin y}{y} \cdot y \, dy = 1 - \cos 1 \approx 0.4597$'dir. $\frac{\sin y}{y}$ fonksiyonunun temel fonksiyonlarla ifade edilen bir ters türevi yoktur, bu yüzden birinci sıra elle yapılamaz.
:::

::: solution exr:mult-cone
1. $\int_0^1 \int_0^{1-x} \int_0^{1-x-y} dz \, dy \, dx = \int_0^1 \int_0^{1-x} (1 - x - y) \, dy \, dx = \int_0^1 \tfrac12 (1 - x)^2 \, dx = \tfrac16$; bu, $a = b = c = 1$ için @ex:mult-tetrahedron örneğindeki sonuçtur.
2. Tepeyi orijine, ekseni $z$ eksenine koyun. $z$ yüksekliğindeki dilim, yarıçapı $rz/h$ olan bir disktir ve alanı $\pi r^2 z^2/h^2$'dir. @eq:mult-slices gereğince hacim $\int_0^h \pi r^2 z^2/h^2 \, dz = \tfrac13 \pi r^2 h$'dir.
3. $z$ yüksekliğindeki dilim, kenarı $sz/h$ olan bir karedir, bu yüzden hacim $\int_0^h s^2 z^2/h^2 \, dz = \tfrac13 s^2 h$'dir. İki durumda da hacim, taban çarpı yüksekliğin üçte biridir.
:::

::: solution exr:mult-centroid
1. Alan $\int_0^\pi \sin x \, dx = 2$'dir. Bölge $x = \pi/2$ doğrusuna göre simetriktir, bu yüzden $\bar x = \pi/2$. Sonra,
$$ \iint_D y \, dA = \int_0^\pi \int_0^{\sin x} y \, dy \, dx = \int_0^\pi \tfrac12 \sin^2 x \, dx = \frac{\pi}{4} , $$
dolayısıyla $\bar y = \pi/8 \approx 0.39$.
2. Simetriden $\bar x = \bar y = 0$. $z$ yüksekliğindeki dilim, yarıçapı $\sqrt{1 - z^2}$ olan bir disktir, bu yüzden
$$ \iiint z \, dV = \int_0^1 z \, \pi (1 - z^2) \, dz = \pi \Big( \frac12 - \frac14 \Big) = \frac{\pi}{4} , $$
ve $\bar z = \frac{\pi/4}{2\pi/3} = \frac38$ olur.
:::

::: solution exr:mult-parallel-axis
1. $\mathbf{x} = (x, y, z)$ noktasının $L_0$'a uzaklığı $\sqrt{x^2 + y^2}$, $L$'ye uzaklığı $\sqrt{(x - s)^2 + y^2}$'dir. Böylece şu elde edilir:
$$ I_L = \int_D \big( (x - s)^2 + y^2 \big) \rho = \int_D (x^2 + y^2) \rho - 2s \int_D x \rho + s^2 \int_D \rho = I_{L_0} - 0 + m s^2 , $$
çünkü kütle merkezi $z$ ekseni üzerindeyken $\int_D x \rho = m \bar x = 0$'dır.
2. Ayrıt etrafında $I = \iiint (x^2 + y^2) \, dV = \tfrac13 + \tfrac13 = \tfrac23$. Merkezden geçen paralel eksen etrafında $I_0 = \iiint \big( (x - \tfrac12)^2 + (y - \tfrac12)^2 \big) dV = \tfrac{1}{12} + \tfrac{1}{12} = \tfrac16$. İki eksen arasındaki uzaklık $s = \sqrt2/2$'dir ve $\tfrac16 + 1 \cdot \tfrac12 = \tfrac23$; 1. maddenin söylediği gibi.
:::

::: solution exr:mult-improper-practice
1. @ex:mult-product gereğince $\iint_{[1,a]^2} (xy)^{-p} \, dA = \big( \int_1^a x^{-p} \, dx \big)^2$. $p > 1$ için iç integral $\frac{1 - a^{1-p}}{p - 1} \to \frac{1}{p - 1}$'dir, bu yüzden integral $\frac{1}{(p - 1)^2}$'dir. $p = 1$ için $(\ln a)^2$, $p < 1$ için $\big( \frac{a^{1-p} - 1}{1 - p} \big)^2$'dir. İkisi de sonsuza ıraksar.
2. $p > 2$ olsun. Sabit bir $x$ için
$$ \int_1^a (x + y)^{-p} \, dy = \frac{(x + 1)^{1-p} - (x + a)^{1-p}}{p - 1} . $$
İkinci terimin $1 \le x \le a$ üzerindeki integrali en çok $(a - 1)(a + 1)^{1-p}$'dir ve $p > 2$ olduğu için bu 0'a yakınsar. Dolayısıyla
$$ \iint_{[1,\infty)^2} (x + y)^{-p} \, dA = \frac{1}{p - 1} \int_1^\infty (x + 1)^{1-p} \, dx = \frac{2^{2-p}}{(p - 1)(p - 2)} . $$
$p = 3$ için bu $\frac{1/2}{2 \cdot 1} = \frac14$'dir.
3. $p = 2$ için iç integral $\frac{1}{x + 1} - \frac{1}{x + a}$'dir ve
$$ \int_1^a \Big( \frac{1}{x + 1} - \frac{1}{x + a} \Big) dx = \ln \frac{a + 1}{2} - \ln \frac{2a}{a + 1} = \ln \frac{(a + 1)^2}{4a} \to \infty . $$
$p < 2$ için, $x + y \ge 2 > 1$ olduğundan $(x + y)^{-p} \ge (x + y)^{-2}$ olur; integraller daha büyüktür ve onlar da sonsuza ıraksar. Karşılaştırma için, bölgede $xy + 1 - x - y = (x - 1)(y - 1) \ge 0$ ve $1 \le xy$ olduğundan $x + y \le 2xy$ ve $(x + y)^{-p} \ge 2^{-p} (xy)^{-p}$ olur. 2. maddenin integrandı, $2^{-p}$ çarpanı farkıyla, daha büyük olandır; bu yüzden integralin sonlu olması için daha büyük bir kuvvet ister. Resimle: $x + y$ yaklaşık olarak iki koordinatın büyüğü kadardır, $xy$ ise iki koordinat da orta büyüklükte olur olmaz büyüktür. $[1, a]^2$ karesi üzerinde $(x + y)^{-p}$ fonksiyonu, $(a - 1)^2$ alanın tamamında en az $(2a)^{-p}$'dir.
:::

::: solution exr:mult-differentiate-under
$\partial f/\partial x$ fonksiyonu kompakt bir kutu üzerinde süreklidir, bu yüzden düzgün süreklidir (@thm:uniform-continuity-rn). $\varepsilon > 0$ olsun ve $|s - t| < \delta$ iken $|\partial_x f(s, y) - \partial_x f(t, y)| < \varepsilon$ olacak biçimde bir $\delta$ alın. O zaman $|s - t| < \delta$ iken $|G(s) - G(t)| \le \varepsilon (d - c)$ olur, yani $G$ süreklidir.

$[a, b]$ içinde bir $x$ sabitleyin. $\partial_x f$ fonksiyonu $[a, x] \times [c, d]$ üzerinde süreklidir, bu yüzden @thm:fubini-box gereğince sırayı değiştirebiliriz:
$$ \int_a^x G(t) \, dt = \int_c^d \int_a^x \frac{\partial f}{\partial x}(t, y) \, dt \, dy = \int_c^d \big( f(x, y) - f(a, y) \big) \, dy = F(x) - F(a) . $$
Ortadaki adım, $t \mapsto f(t, y)$ fonksiyonu için analizin temel teoremidir (@thm:ftc-second). Yani $F(x) = F(a) + \int_a^x G(t) \, dt$. $G$ sürekli olduğu için temel teoremin birinci biçimi (@thm:ftc-first), $F$'nin türevlenebilir olduğunu ve $F' = G$ olduğunu söyler.

Bu, @lem:tech-differentiate-under içindeki sonuçtur. Buradaki ispat, ortalama değer teoremiyle yapılan tahmini, tek bir sıra değişimiyle değiştirir.
:::

::: solution exr:mult-graph-content-zero
1. $\varepsilon > 0$ olsun ve $U(f, P) - L(f, P) < \varepsilon$ olan bir $P$ bölüntüsünü $[a, b]$ için alın. $[x_{i-1}, x_i]$ aralığı üzerinde grafik, alanı $(M_i - m_i)(x_i - x_{i-1})$ olan $[x_{i-1}, x_i] \times [m_i, M_i]$ dikdörtgeninin içindedir. Bu alanların toplamı $U(f, P) - L(f, P) < \varepsilon$'dur. ($m_i = M_i$ olan bir dikdörtgen yassıdır; onu biraz genişletin.) Yani grafiğin içeriği sıfırdır.
2. $[0, 1]$ aralığını $[\frac{j-1}{k}, \frac{j}{k}]$ biçimindeki $k$ aralığa bölün. $j$. aralıktaki $t$ için $\lVert \boldsymbol{\gamma}(t) - \boldsymbol{\gamma}(\tfrac{j}{k}) \rVert \le K/k$ olur, bu yüzden aralığın görüntüsü, merkezi $\boldsymbol{\gamma}(\tfrac jk)$ olan, kenarı $2K/k$ olan karenin içinde kalır. $k$ karenin toplam alanı $k \cdot 4K^2/k^2 = 4K^2/k$'dır ve bu, $k$ yeterince büyükken $\varepsilon$'dan küçüktür.
3. İki küme de sınırlıdır. $\partial (D_1 \cap D_2) \subseteq \partial D_1 \cup \partial D_2$ olduğunu gösteriyoruz. $\mathbf{x}$ ne $\partial D_1$'de ne de $\partial D_2$'de olsun. O zaman $\mathbf{x}$, her $D_i$ için bir iç nokta ya da bir dış noktadır. İkisinin de iç noktasıysa, $\mathbf{x}$ çevresindeki küçük bir yuvar $D_1 \cap D_2$ içinde kalır. Birinin dış noktasıysa, $\mathbf{x}$ çevresindeki küçük bir yuvar $D_1 \cap D_2$ ile kesişmez. Her iki durumda da $\mathbf{x}$, $D_1 \cap D_2$'nin bir sınır noktası değildir. İçeriği sıfır olan iki kümenin birleşiminin bir alt kümesinin içeriği sıfırdır, bu yüzden $D_1 \cap D_2$ Jordan ölçülebilirdir. $D_1 \setminus D_2 = D_1 \cap (\mathbb{R}^n \setminus D_2)$ için, $\mathbb{R}^n \setminus D_2$ kümesinin sınırının $D_2$'nin sınırıyla aynı olduğu bilgisiyle aynı argümanı kullanın.
:::

::: solution exr:mult-iterated-differ
1. Bölüm kuralıyla,
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} . $$
$x > 0$ için $\int_0^1 f(x, y) \, dy = \frac{1}{(x + 1)^2}$ ve $\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$.
2. $f(y, x) = -f(x, y)$ olduğundan diğer sıra $-\frac12$ verir. Bunda bir çelişki yoktur. Fonksiyon orijinin yakınında sınırlı değildir: $f(x, 0) = 1/x^2$. Bu yüzden bu bölümün anlamında $[0, 1]^2$ üzerinde integrallenebilir değildir ve @thm:fubini-box uygulanamaz.
3. $[\delta, 1]^2$ karesi $(x, y) \mapsto (y, x)$ yansımasında değişmez ve $f$ bu yansımada işaret değiştirir. Bu yüzden bir noktanın ve ayna noktasının katkıları birbirini götürür ve integral 0'dır. $[\delta, 1]^2$ kareleri ve iki ardışık integral üç farklı cevap verir. Burada @pit:mult-improper-sign iş başındadır: orijinin yakınında $\iint |f| = \infty$.
:::

::: solution exr:mult-cubature-compute
`examples/N2/cubature/exercise_test.go` dosyası iki kısmı da hesaplar. Çıktıları aşağıya yapıştırılmıştır.

1. Sütunlar sırasıyla $N$, orta nokta kuralının hatası, Monte Carlo'nun hatası ve Monte Carlo'nun standart hatasıdır. Kesin değer $\pi(1 - e^{-1}) \approx 1.98587$'dir.
```text
N=100      +0.02273  +0.04705  0.12548
N=900      +0.01498  +0.06236  0.04192
N=10000    +0.00089  +0.00793  0.01217
N=90000    +0.00004  -0.00251  0.00407
N=1000000  +0.00009  +0.00084  0.00122
```
Düzlemde orta nokta kuralı her $N$'de kazanır. Fonksiyon çember üzerinde sıçradığı için hataları düzenli değildir ama Monte Carlo'nunkilerden çok daha küçüktür. Monte Carlo hataları, $1/\sqrt N$ gibi azalan standart hatanın yaklaşık iki katı içinde kalır.

2. Sütunlar sırasıyla $k$, $N = k^6$, orta nokta kuralının bağıl hatası, Monte Carlo'nun bağıl hatası ve bağıl standart hatasıdır.
```text
k=2  N=64      -0.0605  -0.0735  0.0820
k=3  N=729     -0.0274  +0.0181  0.0291
k=4  N=4096    -0.0155  +0.0000  0.0119
k=5  N=15625   -0.0099  -0.0013  0.0061
k=6  N=46656   -0.0069  +0.0024  0.0036
```
$N = 64$'ten $N = 46\,656$'ya, yani $729 = 3^6$ katına çıkarken orta nokta hatası $8.8$ kat azalır, eğim $\ln 8.8/\ln 729 \approx 0.33$ olur. Bu, @prop:mult-midpoint-error içindeki $k^{-2} = N^{-2/6} = N^{-1/3}$ hızıdır. Standart hata $23$ kat azalır, eğim yaklaşık $0.48$'dir ve $\frac12$'e yakındır. Monte Carlo'nun standart hatası, yaklaşık $N = 4000$'den sonra orta nokta hatasının altındadır. 6 boyutta Monte Carlo şimdiden daha iyi yöntemdir ve boyut arttıkça aradaki fark büyür.
:::

::: solution exr:mult-fubini-lean
```lean
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Function.LocallyIntegrable

open MeasureTheory

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ p in Set.Icc a b ×ˢ Set.Icc c d, f p
      = ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  exact setIntegral_prod f hi

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y)
      = ∫ y in Set.Icc c d, ∫ x in Set.Icc a b, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  rw [IntegrableOn, ← Measure.prod_restrict] at hi
  exact integral_integral_swap hi
```
İki ispatta da ilk adım integrallenebilirliktir: kompakt bir küme üzerinde sürekli bir fonksiyon integrallenebilirdir. `Measure.prod_restrict` lemması, dikdörtgen üzerindeki ölçüyü iki kenardaki ölçülerin çarpımı olarak yeniden yazar; `integral_integral_swap` bu biçime ihtiyaç duyar.
:::

::: solution exr:mult-basel
1. $0 \le x, y \le a$ için $0 \le xy \le a^2 < 1$ olur, bu yüzden $\frac{1}{1 - xy} = \sum_{n \ge 1} (xy)^{n-1}$ ve seri $[0, a]^2$ üzerinde düzgün yakınsar. Bu yüzden terim terim integral alabiliriz ve @ex:mult-product gereğince
$$ \iint_{[0,a]^2} (xy)^{n-1} \, dA = \Big( \frac{a^n}{n} \Big)^2 = \frac{a^{2n}}{n^2} . $$
$a \to 1$ iken, integrand pozitif olduğu için sol taraf has olmayan integrale doğru artar. Her $a^{2n}/n^2$ terimi $1/n^2$'ye doğru artar ve en çok $1/n^2$'dir, bu yüzden toplam $\sum 1/n^2$'ye yakınsar. ($N$'yi sabitleyin: toplam en az $\sum_{n \le N} a^{2n}/n^2$'dir ve bu $\sum_{n \le N} 1/n^2$'ye yakınsar, ayrıca toplam en çok $\sum 1/n^2$'dir.)
2. Aynı biçimde $\frac{1}{1 - x^2 y^2} = \sum_{k \ge 0} (xy)^{2k}$ ve $\iint_{[0,a]^2} (xy)^{2k} \, dA = \frac{a^{4k+2}}{(2k + 1)^2}$.
3. $S = \sum 1/n^2$ olsun ve $O$, tek $n$'ler üzerindeki toplam olsun. Çift $n = 2m$'ler üzerindeki toplam $\sum 1/(4m^2) = S/4$'tür. Yani $S = O + S/4$ ve $S = \frac43 O$.
4. $(u, v)$, $T$'de olsun. O zaman $0 < v < \frac{\pi}{2} - u$, dolayısıyla $\cos v > \cos(\frac{\pi}{2} - u) = \sin u > 0$ ve $0 < x < 1$. Aynı biçimde $0 < y < 1$. $\Phi$'yi tersine çevirmek için $x \cos v = \sin u$ ve $y \cos u = \sin v$ eşitliklerinin karesini alın. $p = \sin^2 u$ ve $q = \sin^2 v$ ile bu, $x^2 (1 - q) = p$ ve $y^2 (1 - p) = q$ verir, dolayısıyla
$$ p = \frac{x^2 (1 - y^2)}{1 - x^2 y^2} , \qquad q = \frac{y^2 (1 - x^2)}{1 - x^2 y^2} . $$
İkisi de $(0, 1)$ içindedir ve $(0, \frac{\pi}{2})$ içindeki $u$ ile $v$'yi belirler. Yani $\Phi$ birebirdir. $(0, 1)^2$ içindeki $(x, y)$ için bu $u$ ve $v$, $\cos v = \sin u / x > \sin u$ koşulunu sağlar, bu yüzden $u + v < \frac{\pi}{2}$ olur ve $\Phi$, $T$'yi kareye örten biçimde gönderir. Jacobi matrisi şudur:
$$ \begin{pmatrix} \frac{\cos u}{\cos v} & \frac{\sin u \sin v}{\cos^2 v} \\[2pt] \frac{\sin u \sin v}{\cos^2 u} & \frac{\cos v}{\cos u} \end{pmatrix} , $$
ve determinantı $1 - \frac{\sin^2 u \sin^2 v}{\cos^2 u \cos^2 v} = 1 - x^2 y^2$'dir. @thm:change-of-variables teoremini, $T$'nin $\Phi$ ile $[0, a]^2$ karelerinin üzerine gönderilen kompakt parçalarına uygulayıp $a \to 1$ limitini alırsak şunu elde ederiz:
$$ \iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \iint_T \frac{1 - x^2 y^2}{1 - x^2 y^2} \, du \, dv = v(T) = \frac12 \Big( \frac{\pi}{2} \Big)^2 = \frac{\pi^2}{8} . $$
5. Madde 2 ve 4'ten $O = \pi^2/8$, madde 3'ten $S = \frac43 \cdot \frac{\pi^2}{8} = \frac{\pi^2}{6}$ bulunur.
:::

::: hint exr:mult-differentiate-under
$f(x, y) - f(a, y)$ ifadesini, $\partial f/\partial x$ fonksiyonunun birinci değişkendeki integrali olarak yazın ve sonra sırayı değiştirin.
:::

::: hint exr:mult-graph-content-zero
Madde 1'de, $P$'nin bir aralığı üzerindeki dikdörtgenin alanı, o aralığın $U - L$ farkına katkısıdır. Madde 3'te, iki kümenin de iç ya da dış noktası olan bir nokta, kesişimlerinin sınır noktası olamaz.
:::

::: hint exr:mult-iterated-differ
$x$ ile $y$ yer değiştirince fonksiyon işaret değiştirir.
:::

::: hint exr:mult-basel
Madde 4'te, $(0, \frac{\pi}{2})$ içindeki açılar için $\cos v > \sin u$ eşitsizliği $v < \frac{\pi}{2} - u$ ile aynıdır. Determinant için köşegen dışı elemanları $x$ ve $y$ ile yazın: ikisinin çarpımı, $x^2 y^2$ çarpı $\frac{\cos u \cos v}{\cos u \cos v}$'dir.
:::
