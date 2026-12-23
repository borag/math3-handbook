---
title: "Çözümler"
source: content/N11-elliptic-equations/07-lp-estimates/solutions.md
source_hash: "fec414d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:ecz-opening
1. $\partial_{11} (xy \log r) = \frac{3xy}{r^2} - \frac{2x^3 y}{r^4}$ ve $\partial_{22} (xy \log r) = \frac{3xy}{r^2} - \frac{2xy^3}{r^4}$'tür. İkisi de sınırlıdır. Yalnızca karışık türev sınırlı değildir.
2. İkisinin toplamı $\frac{6xy}{r^2} - \frac{2xy}{r^2} = \frac{4xy}{r^2} = 2 \sin 2\theta$'dır. Mutlak değeri iki köşegen üzerinde $2$'dir.
3. İki kısmi integrasyonla $\int (\partial_{12} u)^2 = \int \partial_{11} u \, \partial_{22} u$'dur ve $4ab \le (a + b)^2$'dir. Demek ki $4 \int (\partial_{12} u)^2 \le \int (\Delta u)^2$'dir.
4. Hayır. $|\partial_{12} \Phi| > t$ olan küme $\{ r^2 < \frac{1}{2\pi t} \}$'nin içindedir ve ölçüsü en çok $\frac{1}{2t}$'dir. Yine de onun üzerindeki integral sonsuzdur.
:::

::: answer chk:ecz-cubes
1. İki yükseklikte de tek bir aralık vardır: ortalaması $1$ olan $(0, \frac12)$. $(0, 1)$ üzerindeki $\frac12$ ortalaması $\frac12$'nin üstünde değildir.
2. $(0, \frac18)$. $(0, 2^{-k})$ üzerindeki ortalama $2 \cdot 2^{k/2}$'dir ve $k = 3$, bunun $4$'ün üstünde olduğu ilk $k$'dir.
3. $Q_0$ üzerindeki ortalama $t$'nin üstündeyse $Q_0$ küpünün durması gerekirdi ve ortalamasını $2^n t$ ile sınırlayacak daha büyük bir küp yoktur.
4. $Q$, $t$ yüksekliğinde dursun. Ortalaması $s$'nin de üstündedir. Demek ki $Q_0$'dan $Q$'ya inen küpler zincirinde, ortalaması $s$'nin üstünde olan bir ilk küp vardır. O, $s$ yüksekliğinde durur. $\mathbb{R}^n$ için iki yükseklikte de aynı ızgarayı kullanın.
:::

::: answer chk:ecz-weak-bound
1. $\omega_2 = \pi$'dir, dolayısıyla formül $\frac{1}{2\pi} \cdot \frac{2xy}{r^4}$ verir. Gradyan $-3$ dereceden homojendir ve birim çember üzerinde sınırlıdır.
2. Kutupsal koordinatlarda bu, $r^2 < \frac{|\cos\theta \sin\theta|}{\pi t}$ kümesidir. Ölçüsü $\frac{1}{\pi t}$'dir. Bu, teoremin izin verdiği en büyük büyümedir.
3. Her $b_k$ için, azalma $Q_k$ küpünden ölçülerek, @lem:ecz-cancellation lemmasında. Yalnızca $\int b \, dx = 0$ olsaydı $T b_k$ fonksiyonları $B_k$'nin dışında integrallenebilir olmazdı.
4. Çarpanların toplamı $-\sum_i \xi_i^2 / |\xi|^2 = -1$'dir.
:::

::: answer chk:ecz-inequality
1. Parantez $6 + 12 = 18$'dir. Demek ki $\lVert Sf \rVert_{3/2} \le 18^{2/3} \lVert f \rVert_{3/2} \approx 6.87 \, \lVert f \rVert_{3/2}$'dir.
2. Cauchy-Schwarz eşitsizliği gereğince her noktada $|\Delta u| \le \sqrt n \, |D^2 u|$'dur. $p = 2$ ve $u \in W^{2,2}(\mathbb{R}^n)$ için @eq:ecz-l2 gereğince sabit $1$'dir.
3. Hayır. $u = x_1^2 - x_2^2$ için $\Delta u = 0$'dır ve $D^2 u$, $0$ olmayan bir sabittir. Teorem, $D^2 u$'nun baştan $L^p$'de olmasını gerektirir.
4. Tek fonksiyon olarak genişletilmişi düzlemde $-1$'den $1$'e sıçrar. Demek ki $W^{1,p}$'de değildir.
:::

::: answer chk:ecz-variable
1. @thm:ecz-interior, $A$'nın düzgün sürekli ve eliptik, $b$ ve $c$'nin sınırlı ve ölçülebilir olmasını gerektirir. @thm:esc-interior bunların hepsinin $C^{0,\gamma}$'da olmasını gerektirir.
2. $D^2 |x|^\alpha = \alpha |x|^{\alpha-2} \big( I + (\alpha - 2) \frac{x \otimes x}{|x|^2} \big)$'dir. $I$ ile çarpım $n + \alpha - 2$, $\beta \frac{x \otimes x}{|x|^2}$ ile çarpım $\beta(\alpha - 1)$ verir.
3. $\alpha = 1 - \frac28 = \frac34$ ve $p < \frac{3}{5/4} = \frac{12}{5}$.
4. Yarım küplerde: $\mathbb{R}^n_+$ üzerindeki fonksiyonlar için @lem:ecz-small-support, fonksiyonun izinin $0$ olmasını gerektirir.
:::

::: answer chk:ecz-solvability
1. $p < \frac32$ için. $\mathbb{R}^3$'te $\Delta \log |x| = |x|^{-2}$ olduğundan çözüm $u = -\log |x|$'tir.
2. $0$'dan ve sınırın tümünden uzak duran bir kümenin sınıra uzaklığı pozitiftir. Demek ki orada @thm:ecz-interior uygulanır ve $u$ sınırlıdır.
3. $u \in L^6(U)$'dur, dolayısıyla $u^4 \in L^{3/2}(U)$ ve $u \in W^{2,3/2}(U)$'dur. Bu uzay bütün $q < \infty$ için $L^q(U)$'nun içindedir.
:::

::: answer chk:ecz-oscillation
1. $|w - w_Q| \le |w - m| + |m - w_Q|$'dur ve $|m - w_Q|$ en çok $|m - w|$'nin ortalamasıdır.
2. Ortalama $\frac12$'dir ve her yerde $|w - \frac12| = \frac12$'dir. Demek ki $\frac12$'dir. Ortalaması $\lambda$ olan bir gösterge fonksiyonu için $2\lambda(1 - \lambda) \le \frac12$'dir.
3. Evet. $x = a e^{-s}$ ve $\ell = \log \frac1a$ ile $\sqrt{\ell + s} - \sqrt\ell \le \sqrt s$'dir. Demek ki $|w - \sqrt\ell|$'nin ortalaması en çok $\int_0^\infty \sqrt s \, e^{-s} \, ds < 1$'dir.
4. $c_1 = \frac14 \log 2$ ve $c = \frac18 \log 2 \approx 0.087$.
:::

::: answer chk:ecz-meyers
1. Tek bir yuvar üzerinde $\big( \frac{1}{|B|} \int_B g \, dx \big)^q \le \frac{1}{|B|} \int_B g^q \, dx$.
2. $n = 2$ için $s = 1$ ve $q = 2$, $n = 3$ için $s = \frac65$ ve $q = \frac53$.
3. $\sqrt2 \cdot \frac34 \approx 1.061$ ve $4^{1/3} \cdot \frac34 \approx 1.191$.
4. $1 - \sqrt{a_0/a_1} = \frac23$, dolayısıyla $\frac{a_1}{a_0} = 9$.
:::

::: answer chk:ecz-computing
1. Ortalama $3 \le 4$'tür. Tek bir kesmeden sonra parçalar tek hücrelerdir ve $9$ değerli hücre durur. Tek bir hücre üzerindeki ortalama onun değeridir. Demek ki $g = f$ ve $b = 0$'dır.
2. $\Delta u$'nun bir periyot üzerindeki integrali kısmi integrasyon gereğince $0$'dır.
3. Ortalaması $0$ olan her $f$ için $-\int f^2 \, dx$ ile $0$ arasındadır.
4. $6.1179 + 2 \log 2 \approx 7.504$.
:::

## Alıştırmaların çözümleri

::: solution exr:ecz-symbol
1. $|m| = |\cos\theta \sin\theta| = \frac12 |\sin 2\theta| \le \frac12$'dir. Plancherel teoremi gereğince $\lVert T_{12} f \rVert_2 \le \frac12 \lVert f \rVert_2$'dir. $\hat f$, $\theta = \frac\pi4$ köşegeni çevresindeki küçük bir dilimin ve onun karşısındaki dilimin dışında $0$ ise oran $\frac12$'ye istediğimiz ölçüde yakındır.
2. Çarpan $-\frac{4\pi^2 \xi_1 \xi_2}{1 + 4\pi^2 |\xi|^2}$'dir. Supremumu, köşegenler üzerinde sonsuzda, yine $\frac12$'dir. Demek ki norm aynıdır. $u$ terimi yalnızca düşük frekansları değiştirir.
:::

::: solution exr:ecz-circle-mean
$r$ yarıçaplı küre üzerinde, $x_i \mapsto -x_i$ yansıtması gereğince, $i \ne j$ için $x_i x_j$'nin integrali $0$'dır. $i = j$ için $x_1^2, \dots, x_n^2$'nin integralleri eşittir ve toplamları $r^2 \cdot |\partial B_r|$'dir. Demek ki $\frac{n x_i^2}{r^{n+2}} - \frac{1}{r^n}$'nin integrali $|\partial B_r| \, \big( \frac{1}{r^n} - \frac{1}{r^n} \big) = 0$'dır.
:::

::: solution exr:ecz-scaling
1. $D^2 v(x) = \lambda^2 D^2 u(\lambda x)$'tir ve $y = \lambda x$ değişken değiştirmesi $\lambda^{-n/p}$ çarpanını verir. Aynısı $\Delta v$ için de geçerlidir.
2. $v$ için eşitsizlik $\lambda^{2 - n/p} \lVert D^2 u \rVert_p \le C \lambda^{2 - n/q} \lVert \Delta u \rVert_q$'dur. $p \ne q$ ise $\lambda \to 0$ ya da $\lambda \to \infty$ alın, öyle ki $\lambda^{n/p - n/q} \to 0$ olsun. Bu, bütün $u$'lar için $D^2 u = 0$ verir ki bu yanlıştır.
:::

::: solution exr:ecz-indicator
$(0, 1)$, $(0, \frac12)$, $(0, \frac14)$, $(0, \frac18)$ üzerindeki ortalamalar $\frac18, \frac14, \frac12, 1$'dir.

$t = \frac12$ için $(0, \frac18)$ aralığı durur, başka hiçbiri durmaz. Demek ki $g = f$ ve $b = 0$'dır. $t = \frac25$ için $(0, \frac14)$ aralığı durur. O zaman onun üzerinde $g = \frac12$, dışında $0$'dır ve $(0, \frac18)$ üzerinde $b = \frac12$, $(\frac18, \frac14)$ üzerinde $b = -\frac12$'dir.
:::

::: solution exr:ecz-weak-not-strong
1. @eq:ecz-off-support gereğince $Tf(x) - K(x) = \int_{(0,1)^2} (K(x - y) - K(x)) \, dy$'dir. $|y| \le \sqrt2$ ve $|x| \ge 4$ için $x - y$'den $x$'e giden doğru parçası $B_{|x|/2}$'nin dışında kalır. Demek ki fark en çok $C|x|^{-3}$'tür ve bu, $|x| \ge 4$ için integrallenebilirdir. Ama $\int_{|x| > 4} |K| \, dx = \frac2\pi \int_4^\infty \frac{dr}{r} = \infty$'dur.
2. $\{ |K| > t \}$'nin ölçüsü $\frac{1}{2\pi t} \int_0^{2\pi} |\cos\theta \sin\theta| \, d\theta = \frac{1}{\pi t}$'dir. $0 < \delta < 1$ olsun. $|x| \ge R = \big( \frac{C}{\delta t} \big)^{1/3}$ için $|Tf - K| \le \delta t$'dir. Demek ki $B_R$'nin dışında $\{ |Tf| > t \}$ kümesi $\{ |K| > (1 + \delta) t \}$ ile $\{ |K| > (1 - \delta) t \}$ arasındadır. $t \, |B_R|$, $t^{1/3}$'ün bir katı olduğundan $0$'a gider ve $t \, |\{ |Tf| > t \}|$'nin limitleri $\frac{1}{\pi (1 + \delta)}$ ile $\frac{1}{\pi (1 - \delta)}$ arasındadır.
:::

::: solution exr:ecz-cubes-maximal
1. $x \in Q_k$ olsun ve $s$ kenar olsun. $x$ çevresindeki $s \sqrt n$ yarıçaplı $B$ yuvarı $Q_k$'yi içerir. Demek ki $Mf(x) \ge \frac{|Q_k|}{|B|} \, |f|_{Q_k} > \frac{t}{\omega_n n^{n/2}}$'dir.
2. $x$ bütün $3Q_k$'lerin dışında ve $B = B_r(x)$ olsun. $Q_k$, $B$ ile kesişiyorsa kenarı en çok $r$'dir, çünkü $x$'in $Q_k$'ye uzaklığı en az bu kenardır. Demek ki $Q_k$, $(1 + \sqrt n) r$ yarıçaplı yuvarın içindedir. Küplerin dışında $|f| \le t$'dir, dolayısıyla
$$ \int_B |f| \, dx \le t |B| + \sum_{Q_k \cap B \ne \emptyset} 2^n t \, |Q_k| \le \big( 1 + 2^n (1 + \sqrt n)^n \big) \, t \, |B| . $$
3. @eq:ecz-stop-volume gereğince $|\{ Mf > Ct \}| \le \sum_k 3^n |Q_k| \le \frac{3^n}{t} \lVert f \rVert_1$'dir.
:::

::: solution exr:ecz-best-l2
1. $\partial_{ij} u$'nun dönüşümü $-4\pi^2 \xi_i \xi_j \hat u$'dur. Karelerin toplamı $16\pi^4 |\xi|^4 |\hat u|^2$'dir, yani $\Delta u$'nun dönüşümünün karesidir.
2. $\frac{\xi_1^2}{|\xi|^2}$ çarpanı en çok $1$'dir. $\hat u$ gerçek, çift fonksiyon ve $\xi_1$ ekseni çevresindeki küçük bir koninin dışında $0$ ise oran $1$'e yakındır. Eşitlik, hemen her yerde $\big( 1 - \frac{\xi_1^4}{|\xi|^4} \big) |\xi|^4 |\hat u|^2 = 0$ olmasını gerektirir. Parantez yalnızca eksen üzerinde $0$'dır, eksen ise sıfır ölçülü bir kümedir. Demek ki $\hat u = 0$'dır.
:::

::: solution exr:ecz-gradient-product
$\mathbb{R}^n$'yi kenarı $2\varepsilon$ olan küplere kesin ve her biri üzerinde @lem:ecz-tiling lemmasını $r = \varepsilon$ ile kullanın. $p$'inci kuvvetlerin toplamı ve Minkowski eşitsizliği her $\varepsilon > 0$ için $\lVert \nabla u \rVert_p \le \varepsilon \lVert D^2 u \rVert_p + \frac C\varepsilon \lVert u \rVert_p$ verir. $D^2 u = 0$ ise $\varepsilon \to \infty$ alın. Değilse $\varepsilon^2 = \lVert u \rVert_p / \lVert D^2 u \rVert_p$ alın. Bu, $\lVert \nabla u \rVert_p^2 \le (1 + C)^2 \lVert u \rVert_p \lVert D^2 u \rVert_p$ verir. Şimdi @thm:ecz-inequality teoremini kullanın.

$p = 2$ için: $\int |\nabla u|^2 \, dx = -\int u \, \Delta u \, dx \le \lVert u \rVert_2 \lVert \Delta u \rVert_2$.
:::

::: solution exr:ecz-reverse-power
*$|y| \ge 2r$.* $B$ üzerinde $\frac12 |y| \le |x| \le \frac32 |y|$'dir. Demek ki $g$'nin $B$ üzerindeki en büyük değeri en küçük değerinin en çok $3^a$ katıdır ve $M = 3^{aq}$ yeter.

*$|y| < 2r$.* O zaman $B \subset B_{3r}(0)$'dır. Demek ki $g^q$'nun $B$ üzerindeki ortalaması, $B_{3r}(0)$ üzerindeki ortalamasının en çok $3^n$ katıdır ve bu ikincisi $\frac{n}{n - aq} (3r)^{-aq}$'dur. $g$'nin $B$ üzerindeki ortalaması en az $(3r)^{-a}$'dır. Demek ki $M = \frac{3^n n}{n - aq}$ yeter.

$aq \ge n$ için sol taraf, $0$'ı içeren her yuvar için sonsuzdur. $a < n$ için sağ taraf sonludur, dolayısıyla böyle bir $M$ yoktur.
:::

::: solution exr:ecz-helmholtz
1. $w = -\Phi * \operatorname{div} F$ olsun. Pürüzsüzdür ve $\Delta w = \operatorname{div} F$'dir. @prop:ecz-operator önermesinin 2. maddesi gereğince $\partial_i w = -\sum_j \partial_{ij} (\Phi * F_j) = -\sum_j T_{ij} F_j = G_i$'dir. Demek ki $\operatorname{div} H = \operatorname{div} F - \Delta w = 0$'dır. Sınır @eq:ecz-operator-lp eşitsizliğidir.
2. $h = \nabla w_1 - G = H - H_1$, $w_1 - w$'nin gradyanıdır ve diverjansı $0$'dır. Demek ki $w_1 - w$, Weyl lemması gereğince harmoniktir ve $h$'nin bileşenleri $L^p$'de harmonik fonksiyonlardır. Ortalama değer özelliği ve Hölder eşitsizliği gereğince $r \to \infty$ iken $|h(x)| \le |B_r|^{-1/p} \lVert h \rVert_p \to 0$'dır.
3. $F \mapsto G$ dönüşümü $L^p$'de yoğun bir küme üzerinde süreklidir, dolayısıyla genişler. $L^p$'de gradyanların bir limiti, $W^{1,p}_{\mathrm{loc}}$'da bir fonksiyonun gradyanıdır: $B_1$ üzerindeki ortalamaları çıkarın ve büyük yuvarlar üzerinde @cor:esm-sobolev-poincare sonucunu kullanın. $\operatorname{div} H = 0$ denklemi zayıf anlamda geçerlidir. $p = 2$ için $\frac{\xi_i \xi_j}{|\xi|^2}$ çarpanlarının matrisi her $\xi$ için bir dik izdüşümdür. Demek ki $\int G \cdot H \, dx = 0$'dır ve $F \mapsto G$'nin normu $1$'dir.
:::

::: solution exr:ecz-neumann
1. $\tilde u$, $u$'nun çift fonksiyon olarak genişletilmişi olsun. @lem:ecz-half-space lemmasının ispatındaki gibi $W^{1,p}(\mathbb{R}^n)$'dedir. $i < n$ için $\partial_i \tilde u$ türevi $\partial_i u$'nun çift fonksiyon olarak genişletilmişidir ve $\partial_n \tilde u$, $\partial_n u$'nun tek fonksiyon olarak genişletilmişidir. Çift fonksiyon olarak genişletilmişler her zaman $W^{1,p}$'dedir, tek fonksiyon olarak genişletilmiş olan da oradadır, çünkü $\partial_n u$'nun izi $0$'dır. Demek ki $\tilde u \in W^{2,p}(\mathbb{R}^n)$'dir ve $\Delta \tilde u$, $\Delta u$'nun çift fonksiyon olarak genişletilmişidir. @eq:ecz-inequality eşitsizliğini kullanın.
2. Koşul $A_0 \nabla u \cdot e_n = 0$'dır. $S A_0 S^T = I$ ile $u(x) = v(Sx)$ olsun. O zaman $A_0 \nabla u(x) = A_0 S^T \nabla v(Sx) = S^{-1} \nabla v(Sx)$'tir. $S$, $\{ x_n = 0 \}$ düzlemini kendisine gönderdiğinden $S^{-T} e_n$, $e_n$'nin bir katıdır. Demek ki koşul $\partial_n v = 0$ olur. Bu, zayıf biçimin doğal koşuludur. $\partial_n u = 0$ için, $A_0 e_n$, $e_n$'nin bir katı değilse yansıtma işlemez.
:::

::: solution exr:ecz-gradient-continuous
1. $k = 2$ ile @thm:esm-embedding gereğince $\gamma = 1 - \frac np$ ile $W^{2,p}(U) \subset C^{1,\gamma}(\bar U)$'dır ve @eq:ecz-solvability gereğince norm en çok $C \lVert u \rVert_{W^{2,p}(U)} \le C \lVert f \rVert_{L^p(U)}$'dir.
2. $s = -\log r$ ve $g = s^\beta$ olsun. $H = x_1$ ile @exr:esc-product-laplacian gereğince $\Delta u = x_1 \big( g'' + \frac{n+1}{r} g' \big)$'dir. $0$'ın yakınında $|g'| \le C r^{-1} s^{\beta-1}$ ve $|g''| \le C r^{-2} s^{\beta-1}$ olduğundan $u$'nun bütün ikinci türevleri en çok $C r^{-1} s^{\beta - 1}$'dir. $n$'inci kuvvetin integrali $\int s^{-n(1-\beta)} \frac{dr}{r} = \int s^{-n(1 - \beta)} \, ds$'nin bir katıdır ve bu, $n(1 - \beta) > 1$ olduğundan sonludur. Ama $\partial_1 u = s^\beta + O(1)$'dir. Bir kesme fonksiyonuyla $\zeta u$, $0 \in U$ ise, $f = -\Delta(\zeta u) \in L^n(U)$ için çözümdür.
:::

::: solution exr:ecz-corner-coefficients
1. $\theta = \frac\pi2$'de değerler $\cos \frac{\alpha\pi}{4}$ ve $c \sin \frac{\alpha\pi}{4}$'tür. $A$ ve $\varphi'$'nin çarpımları $-a \alpha \sin \frac{\alpha\pi}{4}$ ve $-b c \alpha \cos \frac{\alpha\pi}{4}$'tür. Demek ki $c = \cot \frac{\alpha\pi}{4}$ ve
$$ \tan^2 \frac{\alpha\pi}{4} = \frac ba , \qquad \alpha = \frac4\pi \arctan \sqrt{b/a} . $$
$\theta = \pi$'de aynı iki denklemi elde ederiz, çünkü $\varphi(\pi) = -\varphi(0)$'dır.
2. Her çeyrek düzlemde $\varphi'' = -\alpha^2 \varphi$'dir, dolayısıyla $u$ orada harmoniktir. $\eta \in C_c^\infty(B_1)$ için $B_\varepsilon$'un dışındaki dört dilimde kısmi integrasyon uygulayın. Eksenler üzerinde $A \, \partial_\nu u \, \eta$ terimleri birbirini götürür, çünkü $A$ ve $\varphi'$'nin çarpımı süreklidir. $\partial B_\varepsilon$ çemberi en çok $C \varepsilon^{\alpha - 1} \cdot \varepsilon \to 0$ verir. $|\nabla u| \le C r^{\alpha-1}$, $L^2$'de olduğundan limit $\int A \nabla u \cdot \nabla \eta \, dx = 0$'dır. Aynı biçimde noktasal gradyan zayıf gradyandır, dolayısıyla $u \in H^1(B_1)$'dir.
3. $(1 - \alpha) p < 2$ için. $a = 4$ ve $b = 1$ için $\alpha = 0.5903$ ve sınır $4.88$'dir. @eq:ecz-meyers-limit içinde aynı oran $4$ verir. Bu uyuşur: $[0, 1]$ üzerinde $\arctan x \ge \frac\pi4 x$'tir, dolayısıyla $\alpha \ge \sqrt{b/a}$'dır.
4. $u \in W^{2,p}(B_1)$ ise $\nabla u \in W^{1,p}$'nin, $x_2$ ekseninin her doğru parçası üzerinde yalnız bir izi vardır. Ama $\frac1r \partial_\theta u = r^{\alpha-1} \varphi'$'nin iki yandan değerlerinin oranı $\frac ba \ne 1$'dir ve bunlar $0$ değildir.
:::

::: solution exr:ecz-meyers-limit
1. $v(x_1, x_2)$, @ex:ecz-radial örneğinin fonksiyonu ve $u(x) = v(x_1, x_2)$ olsun. İlk iki değişken için örneğin matrisini, ötekiler için köşegen üzerinde $a_0$'ı alın. O zaman $u$, $B_1$'de $f = 0$ ile bir zayıf çözümdür ve $p \ge 2 / (1 - \sqrt{a_0/a_1})$ için $\nabla u$, $L^p(B_{1/2})$'de değildir. Demek ki $2 < p_0 < 2 / (1 - \sqrt{a_0/a_1})$'dir ve sağ taraf $2$'ye gider.
2. $\frac{1}{a_1} A$'nın özdeğerleri $\frac{a_0}{a_1}$ ile $1$ arasındadır. Demek ki $|E\xi| \le \big( 1 - \frac{a_0}{a_1} \big) |\xi|$'dir. $G \mapsto P(EG) + \frac{1}{a_1} PF$ dönüşümü, $C_2 = 1$ olduğundan $L^2$'de, varsayım gereğince de $L^p$'de bir büzülmedir. $0$'dan başlayan yineleme terimleri iki uzayda da yakınsar. Demek ki limitler aynı $G \in L^2 \cap L^p$ fonksiyonudur. Bu bir gradyandır, $G = \nabla w$. $\varphi \in C_c^\infty$ için $\int P(V) \cdot \nabla \varphi \, dx = \int V \cdot \nabla \varphi \, dx$'tir. Demek ki $\int (G - EG) \cdot \nabla \varphi \, dx = \frac{1}{a_1} \int F \cdot \nabla \varphi \, dx$'tir ve bu, $\operatorname{div}(A \nabla w) = \operatorname{div} F$'nin zayıf biçimidir. $2$'ye yakın $p$ için, $F$ $L^p$'deyse $w$'nin gradyanı da $L^p$'dedir. Kazanç yalnızca $\frac{a_0}{a_1}$'e ve $C_p$'ye bağlıdır.
:::

::: solution exr:ecz-principal-value
1. $|K(x)| \le C|x|^{-n}$ ve $|\nabla K(x)| \le C |x|^{-n-1}$'dir. $\xi = 0$ için dönüşüm $0$'dır. $\xi \ne 0$ ve $\rho = \frac{1}{|\xi|}$ olsun. $|x| < \rho$ olan parça şudur:
$$ \Big| \int_{\varepsilon < |x| < \min(\rho, R)} K(x) \big( e^{-2\pi i x \cdot \xi} - 1 \big) \, dx \Big| \le \int_{|x| < \rho} C |x|^{-n} \, 2\pi |x| |\xi| \, dx = C \rho |\xi| = C . $$
$\varepsilon' = \max(\varepsilon, \rho)$ ile $D = \{ \varepsilon' < |x| < R \}$ parçası için $z = \frac{\xi}{2|\xi|^2}$ olsun. O zaman $e^{-2\pi i (x - z) \cdot \xi} = -e^{-2\pi i x \cdot \xi}$'dir, dolayısıyla $D$ üzerindeki $I$ integrali şunu sağlar:
$$ 2I = \int_D K(x) \, e^{-2\pi i x \cdot \xi} \, dx - \int_{D + z} K(x - z) \, e^{-2\pi i x \cdot \xi} \, dx . $$
$D \cap (D + z)$ üzerinde, $|z| = \frac\rho2 \le \frac12 |x|$ olduğundan, çekirdeklerin farkı en çok $C |z| |x|^{-n-1}$'dir ve integrali en çok $\frac{C|z|}{\rho} = C$'dir. Geri kalanı, ikisi de en az $\rho$ olan $\varepsilon'$ ve $R$ yarıçaplarında, kalınlığı $|z|$ olan kabuklardadır. Orada $|K| \le C r^{-n}$'dir ve bir kabuğun hacmi en çok $C r^{n-1} |z|$'dir. Demek ki katkısı en çok $C$'dir.
2. $f \in C_c^\infty$ olsun. $\varepsilon' < \varepsilon$ için ortalamanın $0$ olması $\big| \int_{\varepsilon' < |y| < \varepsilon} K(y) (f(x - y) - f(x)) \, dy \big| \le C \varepsilon \sup |\nabla f|$ verir ve bu, sabit tutulan bir yuvarın dışında $0$'dır. $R' > R$ için $K$'nin $R < |y| < R'$'deki parçasının supremumu $C R^{-n}$, $L^2$'deki normu ise en çok $C R^{-n/2}$'dir. Demek ki onun $f$ ile konvolüsyonu hem düzgün olarak hem $L^2$'de küçüktür. Bu yüzden konvolüsyonlar hem düzgün olarak hem $L^2$'de yakınsar. 1. madde gereğince onların $L^2$ üzerindeki operatörlerinin normları ortak bir sabitin altındadır. $f \in L^2$'ye $C_c^\infty$'daki fonksiyonlarla yaklaşmak iddiayı verir.
3. $T$ limiti $L^2$ üzerinde sınırlıdır. $f \in L^2$ bir $V$ açık kümesi üzerinde $0$ ise $x \in V$ için $K_{\varepsilon,R} * f(x)$ integralleri $\int K(x - y) f(y) \, dy$'ye yakınsar. Demek ki @eq:ecz-off-support geçerlidir. Ve @eq:ecz-kernel-difference, $\nabla K$'nin sınırından çıkar. Demek ki @thm:ecz-weak-bound teoreminin ispatı işler. @lem:ecz-interpolation $1 < p < 2$'yi verir. $p > 2$ için dualiteyi kullanın: eşlenik operatörün çekirdeği $K(-x)$'tir ve aynı varsayımları sağlar.
:::

::: solution exr:ecz-quasiconformal
1. $s_1 \ge s_2$, $J > 0$ olan bir noktada $Df$'nin tekil değerleri olsun. O zaman $J = s_1 s_2$'dir ve $A$'nın özdeğerleri $\frac{s_1 s_2}{s_1^2} = \frac{s_2}{s_1}$ ve $\frac{s_1}{s_2}$'dir. Varsayım $s_1^2 \le \kappa s_1 s_2$'dir, dolayısıyla $\frac{s_1}{s_2} \le \kappa$'dır.
2. $Df^T$'nin sütunları $\nabla u$ ve $\nabla v$'dir. Demek ki $A \nabla u = J \, Df^{-1} Df^{-T} Df^T e_1 = J \, Df^{-1} e_1 = (\partial_2 v, -\partial_1 v)$'dir. Aynı biçimde $A \nabla v = (-\partial_2 u, \partial_1 u)$'dur. $J = 0$ olan yerde varsayım $Df = 0$ verir ve iki taraf da $0$'dır. $\varphi \in C_c^\infty(B_1)$ için $\int A \nabla u \cdot \nabla \varphi \, dx = \int (\partial_2 v \, \partial_1 \varphi - \partial_1 v \, \partial_2 \varphi) \, dx = \int v \, (\partial_{12} \varphi - \partial_{12} \varphi) \, dx = 0$ elde ederiz.
3. $u$ ve $v$ için @thm:ecz-meyers teoremini $a_0 = \frac1\kappa$ ve $a_1 = \kappa$ ile kullanın. Hölder eşitsizliği gereğince $\int_E J \, dx \le \int_E |Df|^2 \, dx \le \lVert Df \rVert_{L^p(B_{1/2})}^2 \, |E|^{1 - 2/p}$'dir. $f$ pürüzsüz ve birebir bir dönüşümse $J$'nin $E$ üzerindeki integrali $f(E)$'nin alanıdır. Demek ki $f$ alanları en çok bir kuvvet ölçüsünde bozar.
4. Tekil değerler $r^{\alpha-1}$ ve $\alpha r^{\alpha-1}$'dir. Demek ki $\kappa = \frac1\alpha$'dır. Ve ancak ve ancak $(1 - \alpha) p < 2$ ise, yani $p < \frac{2\kappa}{\kappa - 1}$ ise $r^{\alpha - 1} \in L^p(B_1)$'dir. Sanı, böyle bütün dönüşümler için sınırın bu olduğuydu. Astala bunu ispatladı [@astala1994].
:::

::: solution exr:ecz-power-bound
1. $0 < \beta < \frac2p$ ile $g = r^{-\beta}$ olsun. @eq:esc-product-laplacian gereğince $\Delta (xy \, g) = xy \big( g'' + \frac5r g' \big) = -\frac12 \beta (4 - \beta) r^{-\beta} \sin 2\theta$'dır. Bir hesap $\partial_{12} (xy \, g) = r^{-\beta} \big( 1 - \beta + \beta(\beta + 2) \frac{x^2 y^2}{r^4} \big)$ verir ve $\frac{x^2y^2}{r^4} = \frac14 \sin^2 2\theta$'dır. $B_1$ üzerinde $\zeta = 1$ ile $\zeta \in C_c^\infty(\mathbb{R}^2)$ ve $v = \zeta \, xy \, g$ olsun. $\beta p < 2$ olduğundan $v \in W^{2,p}(\mathbb{R}^2)$ ve $T_{12}(\Delta v) = -\partial_{12} v$'dir. $p$'inci kuvvetlerin $B_1$ üzerindeki integralleri, açı üzerindeki integraller çarpı $\int_0^1 r^{1 - \beta p} \, dr = \frac{1}{2 - \beta p}$'dir. $B_1$'in dışındaki parçalar $\beta \to \frac2p$ iken sınırlı kalır. Demek ki normların oranı @eq:ecz-power-bound eşitsizliğinin sağ tarafına gider.
2. $u = r^{2-\beta}$ için $\Delta u = (2 - \beta)^2 r^{-\beta}$ ve $\partial_{12} u = -\frac12 \beta (2 - \beta) r^{-\beta} \sin 2\theta$'dır. Oran, $\beta = \frac2p$ ile $\frac{\beta}{2(2 - \beta)} \, \mu_p$'ye gider ve $\frac{\beta}{2 - \beta} = \frac{1}{p-1}$'dir.
3. Değerler şunlardır:

| $p$ | $1.1$ | $2$ | $4$ | $16$ |
| --- | --- | --- | --- | --- |
| Madde 1 | $0.438$ | $0.433$ | $0.997$ | $4.172$ |
| Madde 2 | $3.228$ | $0.354$ | $0.130$ | $0.030$ |
| norm | $5$ | $0.5$ | $1.5$ | $7.5$ |

$1$'e yakın $p$ için $\beta$ üssü $2$'ye yakındır. 2. maddede Laplasyen pozitiftir ve bir nokta kütlesine yakındır ve $\partial_{12} u$, $\partial_{12} \Phi$'nin bir katına yakındır. Bu, @prop:ecz-endpoint önermesinin $p = 1$ için kötü durumudur. 1. maddede, $p$ büyükken, $p = \infty$ için kötü durum olan $xy \log r$'nin yakınındayız. $p < 2$ için 2. maddenin sınırı, normun $\mu_p$ ile çarpılmışıdır ve $\frac2\pi < \mu_p < \frac{1}{\sqrt2}$'dir.
:::

::: solution exr:ecz-lean-cubes
Bir parçanın ortalamasının yarısı en çok bütünün ortalamasıdır, çünkü öteki parçanın ortalaması negatif değildir. Bu $m \le 2t$ verir ve gerisi ağaç üzerinde tümevarımdır.

```lean
import Mathlib

namespace Stopping

inductive Tree where
  | leaf : ℚ → Tree
  | node : Tree → Tree → Tree

def mean : Tree → ℚ
  | .leaf v => v
  | .node l r => (mean l + mean r) / 2

def Nonneg : Tree → Prop
  | .leaf v => 0 ≤ v
  | .node l r => Nonneg l ∧ Nonneg r

def stops (t : ℚ) : Tree → List ℚ
  | .leaf _ => []
  | .node l r =>
      (if t < mean l then [mean l] else stops t l) ++
      (if t < mean r then [mean r] else stops t r)

theorem mean_nonneg : ∀ s, Nonneg s → 0 ≤ mean s
  | .leaf _, h => h
  | .node l r, h => by
      have hl := mean_nonneg l h.1
      have hr := mean_nonneg r h.2
      simp only [mean]
      linarith

theorem stops_bound (t : ℚ) : ∀ s, Nonneg s → mean s ≤ t →
    ∀ m ∈ stops t s, t < m ∧ m ≤ 2 * t
  | .leaf _, _, _, m, hm => by simp [stops] at hm
  | .node l r, h, hs, m, hm => by
      have hl := mean_nonneg l h.1
      have hr := mean_nonneg r h.2
      simp only [mean] at hs
      rw [stops, List.mem_append] at hm
      rcases hm with hm | hm
      · split_ifs at hm with c
        · rw [List.mem_singleton] at hm
          subst hm
          exact ⟨c, by linarith⟩
        · exact stops_bound t l h.1 (not_lt.mp c) m hm
      · split_ifs at hm with c
        · rw [List.mem_singleton] at hm
          subst hm
          exact ⟨c, by linarith⟩
        · exact stops_bound t r h.2 (not_lt.mp c) m hm

example : stops 2 (.node (.node (.leaf 5) (.leaf 1)) (.node (.leaf 0) (.leaf 1))) = [3] := by
  norm_num [stops, mean]

end Stopping
```
:::
