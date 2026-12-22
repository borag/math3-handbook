---
title: "Çözümler"
source: content/C8-classical-mechanics/03-variational-principles/solutions.md
source_hash: "aba0c264"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:varp-opening
1. $a = 0$ ile süre $\sqrt{2b/g}$'dir. Durgun hâlden serbest düşmede $b = \frac12 gT^2$'dir; bu aynıdır.
2. $T^2 = \frac2g\big(\frac{a^2}{b} + b\big)$. $b$'ye göre türev $\frac2g(1 - a^2/b^2)$'dir, dolayısıyla en küçük değer $b = a$'dadır; orada tel $45$ derecelik açıyla iner. Süre $2\sqrt{a/g}$'dir.
3. İntegrand $\sqrt{1 + 4s^2}/(\sqrt{2g}\,s)$'dir ve integrali $s = 0$'da ıraksar. Boncuk başlangıçta, telin yatay olduğu bir noktada durgundur. Tel boyunca hiçbir kuvvet etki etmez ve boncuk orada kalır.
:::

::: answer chk:varp-first-variation
1. $\delta S(q)[h] = \int_0^1 2q'h' \, dt = 2\int_0^1 h' \, dt = 2(h(1) - h(0)) = 0$.
2. $\delta S(q)[h] = \int_0^1 h \, dt$. $h = t(1 - t)$ için bu, her $q$'da, $\frac16 \ne 0$'dır.
3. İntegrand $q^2/2$'nin türevidir. Demek ki $S(q) = \frac12(q(b)^2 - q(a)^2)$'dir ve uçları sabit bir varyasyonda değişmez. Formülle ise $\delta S(q)[h] = \int_a^b (q'h + qh') \, dt = [qh]_a^b = 0$'dır.
:::

::: answer chk:varp-euler-lagrange
1. Denklem $(t\,q')' = 0$'dır. Demek ki $q' = A/t$ ve $q = A\log t + B$'dir. Lagranjiyen $t$'ye bağlıdır. Burada $q'L_v - L = \frac12 t\,q'^2 = A^2/(2t)$, $A \ne 0$ için sabit değildir.
2. Hayır. $y = c$ boyunca $L_v = 0$'dır, ama $L_y = -\frac{1}{2\sqrt{2g}}\,c^{-3/2} \ne 0$'dır. Bu, @pit:varp-constants içindeki durumdur.
3. $r = 1$ olan sikloit bu noktadan $\theta_1 = \pi/2$'de geçer. @prop:varp-brachistochrone önermesinin 2. maddesi gereğince böyle başka bir sikloit yoktur. Süre $\frac\pi2/\sqrt{9.81} = 0.501517$ s'dir.
:::

::: answer chk:varp-hamilton
1. Hareket $x = dt/T$'dir ve etkisi $\frac12 m(d/T)^2 T = md^2/(2T)$'dir. $h(0) = h(T) = 0$ olan $h$ için karma terim $m\frac dT\int h' \, dt = 0$'dır. Demek ki $S(x + h) = S(x) + \frac m2\int h'^2 \, dt$'dir ve bu, $h \ne 0$ için daha büyüktür.
2. $x = 0$'ın etkisi $0$'dır. @eq:varp-second-variation-sine gereğince $\sin(\pi t/4)$ eğrisinin etkisi $\frac12 I = -0.383150$'dir. $\sin(\pi t/2)$ eğrisi için $I = \frac42(\frac{4\pi^2}{16} - 1) = 2.934802$, etki ise $1.467401$'dir.
3. $[a, b]$ üzerindeki her eğrinin etkisi $-c(b - a)$ kadar değişir. Bu, bütün eğriler için aynı sayıdır, dolayısıyla durağan eğriler aynı kalır.
:::

::: answer chk:varp-constraints
1. Burada $L = y'^2$ ve $K = y$'dir. $K_y = 1$ olduğundan $G$ için durağan olan hiçbir eğri yoktur. Demek ki $2y'' = -\lambda$'dır ve uçlarla $y = \frac\lambda4 x(1 - x)$ olur. Kısıt $\frac{\lambda}{24} = 1$ verir. Demek ki $\lambda = 24$ ve $y = 6x(1 - x)$'tir.
2. Eksenin üstündeki, saat yönünde katedilen yarım çember için $y_0 = 0$'dır. Tepede $x'/\lvert v \rvert = 1$ ve $y = R$'dir, dolayısıyla $\lambda = R = \ell/\pi$'dir. Ayrıca $A(\ell) = \ell^2/(2\pi)$ ve $A'(\ell) = \ell/\pi$'dir. Demek ki $\lambda = A'(\ell)$'dir: çarpan, birim ip başına alan kazancıdır.
3. Kapalı fonksiyon teoremi $\partial_u\Phi(0, 0) = \delta G(q)[h_1] \ne 0$ gerektirir. O zaman $q + sh$'yi, kısıt sağlanacak biçimde, $h_1$'in bir katıyla düzeltir.
:::

::: answer chk:varp-geodesics
1. $L = \frac12(r'^2 + r^2\theta'^2)$'den $r'' - r\theta'^2 = 0$ ve $(r^2\theta')' = 0$, yani $\theta'' + \frac2r r'\theta' = 0$ elde ederiz. Demek ki $\Gamma^r_{\theta\theta} = -r$ ve $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$'dir. Öbür semboller $0$'dır.
2. $\varphi$ açısı ve $z$ ile metrik $d\varphi^2 + dz^2$'dir. Demek ki $\varphi'' = z'' = 0$'dır ve $\varphi$ ile $z$, $t$'nin afin fonksiyonlarıdır. Hareketler durgunluk, çemberler, düşey doğrular ve helislerdir. $(1, 0, 0)$'dan $(1, 0, 1)$'e giden bir jeodezik, bir $k$ tam sayısıyla, $2\pi k$ kadar döner. Bunlardan sonsuz sayıda vardır ve uzunlukları $\sqrt{1 + 4\pi^2k^2}$'dir.
3. Jacobi metriği $2gy(dx^2 + dy^2)$'dir, iniş süresi ise $(dx^2 + dy^2)/(2gy)$ için uzunluktur. İki çarpan birbirinin çarpmaya göre tersidir. Birincinin jeodezikleri serbest uçuşun yolları, yani paraboller ve düşey doğrulardır. İkincininkiler sikloitleri içerir.
:::

::: answer chk:varp-maupertuis
1. Momentum $mv$'dir, dolayısıyla $S_0 = mvd = d\sqrt{2mE}$'dir. Etki $S = \frac12 mv^2T = ET = md^2/(2T)$'dir. Demek ki $S_0 = 2ET$'dir.
2. $A$'dan $B$'ye giden ve $\sqrt{2E/m}$ sabit hızıyla katedilen eğrilerin bütün pürüzsüz aileleri. Süre, uzunluğun bu hıza bölümüdür, dolayısıyla başka her eğri doğru parçasından daha uzun sürer.
3. $\sin\alpha_2 = \frac43\sin\alpha_1$, $\sin\alpha_1 > \frac34$ için, yani $\alpha_1$, $48.59$ dereceden büyük olduğunda $1$'den büyüktür. O zaman ışık yüzeyde yansır.
:::

## Alıştırmalar

::: solution exr:varp-lines
Burada $L_y = 0$ ve $L_v = y'/\sqrt{1 + y'^2}$'dir. Denklem $\frac{d}{dx}\big(y'/\sqrt{1 + y'^2}\big) = 0$'dır. $w/\sqrt{1 + w^2}$ fonksiyonu $w$'ye göre kesin artandır; türevi $(1 + w^2)^{-3/2}$'dir. Demek ki $y'/\sqrt{1 + y'^2}$, ancak ve ancak $y'$ bir $m$ sabitiyse, yani $y = mx + c$ ise sabittir.
:::

::: solution exr:varp-oscillator-equation
$L_v = x'$ ve $L_x = -x$'tir, dolayısıyla denklem $x'' = -x$'tir. İlk integral $x' \cdot x' - L = \frac12 x'^2 + \frac12 x^2$, yani enerjidir. $x(0) = 0$ olan çözümler $x = c\sin t$'dir ve $x(T) = c\sin T$'dir. $T$, $\pi$'nin bir katı değilse tek bir durağan eğri vardır: $\sin t/\sin T$. $k \ge 1$ olmak üzere $T = k\pi$ ise her $c$ için $x(T) = 0$'dır ve hiç durağan eğri yoktur.
:::

::: solution exr:varp-beltrami
$q$ $C^2$ eğrisi boyunca $L_v$ ve $L$ fonksiyonları $t$'ye göre $C^1$ sınıfındandır. $L$, $t$'ye bağlı olmadığından zincir kuralı $\frac{d}{dt}L = L_q \cdot q' + L_v \cdot q''$ verir. Demek ki
$$ \frac{d}{dt}\big(q' \cdot L_v - L\big) = q'' \cdot L_v + q' \cdot \frac{d}{dt}L_v - L_q \cdot q' - L_v \cdot q'' = q' \cdot \Big(\frac{d}{dt}L_v - L_q\Big) . $$
$q$ Euler-Lagrange denklemini çözerse sağ taraf $0$'dır, sol taraf ise bir sabitin türevidir.

Tersine, $n = 1$ olsun ve ilk integral sağlansın. $q'$ ile sürekli $f = \frac{d}{dt}L_v - L_q$ fonksiyonunun çarpımı $0$'dır. Demek ki $q'(t) \ne 0$ olan her $t$'de $f(t) = 0$'dır. Her alt aralıkta böyle noktalar vardır, dolayısıyla bunlar yoğundur ve süreklilik gereği $f = 0$'dır.
:::

::: solution exr:varp-total-derivative
Bir $q$ $C^1$ eğrisi boyunca eklenen terim $\frac{d}{dt}F(q(t), t)$'dir. Demek ki fonksiyoneller $\tilde{S}(q) = S(q) + F(q(b), b) - F(q(a), a)$ eşitliğini sağlar. Uçları sabit bir varyasyonda son iki terim değişmez. Demek ki $\tilde{S}(q_s)$ ile $S(q_s)$'nin $s = 0$'daki türevleri aynıdır ve aynı eğriler durağandır. Eklenen $\sum_i F_{q^i}v^i + F_t$ terimi $C^1$ sınıfındandır, dolayısıyla $\tilde{L}$, @def:varp-functional anlamında bir Lagranjiyendir.
:::

::: solution exr:varp-catenary
$D = \sqrt{1 + y'^2}$ olsun. O zaman $L_y = D$ ve $L_v = yy'/D$'dir. $\frac{d}{dx}(y'/D) = y''/D^3$ olduğundan denklem şudur:
$$ \frac{y'^2}{D} + \frac{y\,y''}{D^3} = D . $$
$D^3$ ile çarpın: $y'^2D^2 + y\,y'' = D^4$. $D^4 - y'^2D^2 = D^2(D^2 - y'^2) = D^2$ olduğundan bu, $y\,y'' = 1 + y'^2$'dir. Bütün adımlar geriye çevrilebilir.

$y = c\cosh((x - x_0)/c)$ zincir eğrisi için $y' = \sinh((x - x_0)/c)$ ve $y'' = \frac1c\cosh((x - x_0)/c)$'dir. Demek ki $y\,y'' = \cosh^2((x - x_0)/c) = 1 + y'^2$'dir.

Şimdi $y$ herhangi bir çözüm olsun ve $y(x_1) = y_1 > 0$ ve $y'(x_1) = m$ olan bir $x_1$ noktası alın. $c = y_1/\sqrt{1 + m^2}$ koyun ve $x_0$'ı $\sinh((x_1 - x_0)/c) = m$ olacak biçimde seçin. Bu sabitlere sahip zincir eğrisinin $x_1$'deki eğimi $m$, değeri $c\sqrt{1 + m^2} = y_1$'dir. $y'' = (1 + y'^2)/y$ denkleminin sağ tarafı $y > 0$ için pürüzsüzdür. @thm:exu-picard-lindelof gereğince, başlangıç değerleri aynı olan iki çözüm ortak aralıklarında çakışır. Demek ki $y$, bu zincir eğrisinin bir parçasıdır.
:::

::: solution exr:varp-half-circles
$D = \sqrt{1 + y'^2}$ ve $L = D/y$ olsun. O zaman $L_v = y'/(yD)$ ve $L_y = -D/y^2$'dir. Denklem şudur:
$$ \frac{y''}{yD^3} - \frac{y'^2}{y^2D} = -\frac{D}{y^2} . $$
$y^2D^3$ ile çarpın. $D^4 - y'^2D^2 = D^2$ olduğundan denklem $y\,y'' = -(1 + y'^2)$ olur.

$y = \sqrt{R^2 - (x - x_0)^2}$ yarım çemberi üzerinde $y\,y' = -(x - x_0)$'dır ve bir türev daha $y'^2 + y\,y'' = -1$ verir. Demek ki merkezi eksen üzerinde olan yarım çemberler çözümdür. $y$, $y(x_1) = y_1$ ve $y'(x_1) = m$ olan herhangi bir çözüm olsun. $x_0 = x_1 + y_1m$ ve $R = y_1\sqrt{1 + m^2}$ olan yarım çemberin $x_1$'deki değerleri aynıdır. $y'' = -(1 + y'^2)/y$ denklemi $y > 0$ için pürüzsüzdür, dolayısıyla @thm:exu-picard-lindelof gereğince $y$, bu yarım çemberin bir yayıdır. Bir ucun ötesine geçemez, çünkü orada $y$, $0$ olurdu.
:::

::: solution exr:varp-fundamental
$f \ne 0$ olduğunu varsayalım. Süreklilik gereği, $f^i(t_0) \ne 0$ olan bir $i$ bileşeni ve $a < t_0 < b$ olan bir $t_0$ noktası vardır. Gerekirse $f$'nin işaretini değiştirin; öyle ki $f^i(t_0) = 2\mu > 0$ olsun. Süreklilik gereği, $[t_0 - R, t_0 + R] \subset (a, b)$ ve $\lvert t - t_0 \rvert \le R$ için $f^i(t) \ge \mu$ olan bir $R > 0$ vardır. $n = 1$ için @eq:pou-bump-rn tümsek fonksiyonuyla $\beta(t) = b_{R/2,R}(t - t_0)$ olsun. @lem:pou-step gereğince bu fonksiyon pürüzsüzdür, değerleri $[0, 1]$'dedir, $\lvert t - t_0 \rvert \le R/2$ için $1$, $\lvert t - t_0 \rvert \ge R$ için $0$'dır. $h$'nin bileşeni $h^i = \beta$ ve bütün öbür bileşenleri $0$ olsun. $h$ pürüzsüzdür ve $a$ ve $b$ yakınında sıfırdır. Ama
$$ \int_a^b f \cdot h \, dt = \int_{t_0 - R}^{t_0 + R} f^i\beta \, dt \ge \int_{t_0 - R/2}^{t_0 + R/2} \mu \, dt = \mu R > 0 , $$
Bu bir çelişkidir. Demek ki $(a, b)$ üzerinde ve süreklilik gereği $[a, b]$ üzerinde $f = 0$'dır.
:::

::: solution exr:varp-great-circles
$L = \sqrt{1 + \sin^2\theta\,\varphi'^2}$ Lagranjiyeni $\varphi$'ye bağlı değildir. Demek ki
$$ L_{\varphi'} = \frac{\sin^2\theta\,\varphi'}{\sqrt{1 + \sin^2\theta\,\varphi'^2}} = k $$
sabittir. $k = 0$ ise $\varphi$ sabittir ve eğri bir meridyen üzerinde, merkezden geçen bir düzlemde bulunur. $k \ne 0$ olsun. Bir $\varphi \to -\varphi$ yansıması $k$'nin işaretini değiştirir, dolayısıyla $k > 0$ olsun. Formül eğri boyunca $k < \sin\theta \le 1$ verir. $\varphi' > 0$ için çözmek şunu verir:
$$ \varphi' = \frac{k}{\sin\theta\sqrt{\sin^2\theta - k^2}} . $$
$w = \cot\theta$ koyun; dolayısıyla $dw/d\theta = -1/\sin^2\theta$ ve $\sin^2\theta = 1/(1 + w^2)$'dir. O zaman
$$ \frac{d\varphi}{dw} = -\frac{k\sin\theta}{\sqrt{\sin^2\theta - k^2}} = -\frac{k}{\sqrt{1 - k^2 - k^2w^2}} . $$
Bu, $A = \sqrt{1 - k^2}/k$ ile $\arccos(w/A)$'nın türevidir. Demek ki $\varphi - \varphi_0 = \arccos(w/A)$, yani $\cot\theta = A\cos(\varphi - \varphi_0)$'dır. $\sin\theta$ ile çarpın. $x = \sin\theta\cos\varphi$, $y = \sin\theta\sin\varphi$ ve $z = \cos\theta$ ile bu şudur:
$$ z = A(x\cos\varphi_0 + y\sin\varphi_0) , $$
Bu, merkezden geçen bir düzlemin denklemidir.
:::

::: solution exr:varp-tautochrone
Enerjinin korunumu gereğince $\theta$ parametresindeki hız $\sqrt{2g(y(\theta) - y(\theta_0))} = \sqrt{2gr(\cos\theta_0 - \cos\theta)}$'dır. Uzunluk elemanı $r\sqrt{2(1 - \cos\theta)} \, d\theta$'dır. Demek ki süre şudur:
$$ T = \sqrt{\frac rg}\int_{\theta_0}^\pi \sqrt{\frac{1 - \cos\theta}{\cos\theta_0 - \cos\theta}} \, d\theta . $$
$w = \cos(\theta/2)$ ve $w_0 = \cos(\theta_0/2) \in (0, 1]$ olsun. O zaman $1 - \cos\theta = 2\sin^2(\theta/2)$, $\cos\theta_0 - \cos\theta = 2(w_0^2 - w^2)$ ve $dw = -\frac12\sin(\theta/2) \, d\theta$'dır. $[\theta_0 + \delta, \pi]$ üzerinde değişken değiştirme, $w_1 = \cos((\theta_0 + \delta)/2)$ ile, $2\int_0^{w_1} dw/\sqrt{w_0^2 - w^2} = 2\arcsin(w_1/w_0)$ verir. $\delta \to 0$ iken $w_1 \to w_0$'dır ve değer $\pi$'ye yakınsar. Demek ki has olmayan integral yakınsar ve her $\theta_0$ için $T = \pi\sqrt{r/g}$'dir. $r = 1$ ve $g = 9.81$ için bu $1.00303$ s'dir. Huygens sikloidin bu özelliğini ispatladı ve onu sarkaçlı saati için kullandı.
:::

::: solution exr:varp-snell
Süre şudur:
$$ T(x) = \frac{\sqrt{x^2 + a^2}}{v_1} + \frac{\sqrt{(d - x)^2 + b^2}}{v_2} . $$
$\sqrt{x^2 + a^2}$ fonksiyonunun ikinci türevi $a^2(x^2 + a^2)^{-3/2} > 0$'dır ve aynısı ikinci terim için de geçerlidir. Demek ki $T'' > 0$'dır ve $T'$, $\mathbb{R}$ üzerinde kesin artandır. Şimdi
$$ T'(x) = \frac{1}{v_1}\frac{x}{\sqrt{x^2 + a^2}} - \frac{1}{v_2}\frac{d - x}{\sqrt{(d - x)^2 + b^2}} , $$
dolayısıyla $T'(0) < 0 < T'(d)$'dir. Ara değer teoremi gereğince $T'$'nün $(0, d)$'de bir $x^*$ sıfırı vardır ve başka sıfırı yoktur. $x^*$'ın solunda $T' < 0$, sağında $T' > 0$ olduğundan, $x^*$ biricik minimumdur. $T'(x^*)$'daki iki kesir $\sin\alpha_1$ ve $\sin\alpha_2$'dir; bu, @eq:varp-snell eşitliğini verir.
:::

::: solution exr:varp-short-minimum
*Adım 1.* $k \ge 1$ için $c_k = \cos\frac{k\pi t}{T}$ ve $s_k = \sin\frac{k\pi t}{T}$ olsun. $[0, T]$ üzerindeki sürekli fonksiyonların $\int_0^T fg \, dt$ iç çarpımlı uzayında $\sqrt{2/T}\,c_k$ fonksiyonları ortonormal bir liste oluşturur, $\sqrt{2/T}\,s_k$'ler de öyle. $h(0) = h(T) = 0$ olduğundan kısmi integrasyon şunu verir:
$$ \frac2T\int_0^T h'c_k \, dt = \frac2T \cdot \frac{k\pi}{T}\int_0^T h\,s_k \, dt = \frac{k\pi}{T}\,b_k . $$
$h'$ için Bessel eşitsizliği, her $N$ için $\frac T2\sum_{k \le N} \frac{k^2\pi^2}{T^2}b_k^2 \le \int_0^T h'^2 \, dt$ verir, dolayısıyla bu sonsuz toplam için de geçerlidir.

*Adım 2.* $h$'yi önce tek fonksiyon olacak biçimde $[-T, T]$'ye, sonra $2T$ periyoduyla $\mathbb{R}$'ye genişletin. $h(0) = h(T) = 0$ olduğundan genişletme süreklidir. $\varepsilon > 0$ olsun. Bir ölçek değişikliğinden sonra @cor:sw-trigonometric, periyodu $2T$ olan ve $\lvert h - P \rvert < \varepsilon$ eşitsizliğini sağlayan gerçek bir $P$ trigonometrik polinomu verir. $\frac12(P(t) - P(-t))$ tek kısmı, bir $N$ için, $s_1, \dots, s_N$'nin bir doğrusal bileşimidir. $h$ tek fonksiyon olduğundan, bunun da $h$'ye uzaklığı $\varepsilon$'dan küçüktür. $s_1, \dots, s_N$'nin doğrusal bileşimleri arasında, iç çarpımın normunda $h$'ye en yakın olan, $\sum_{k \le N} b_ks_k$ ortogonal izdüşümüdür. Demek ki
$$ 0 \le \int_0^T h^2 \, dt - \frac T2\sum_{k \le N} b_k^2 = \int_0^T \Big( h - \sum_{k \le N} b_ks_k \Big)^2 dt \le \varepsilon^2T . $$
$\varepsilon$ keyfî olduğundan $\int_0^T h^2 \, dt = \frac T2\sum_{k \ge 1} b_k^2$'dir.

*Adım 3.* İki adım şunu verir:
$$ \int_0^T h'^2 \, dt \ge \frac T2\sum_{k \ge 1}\frac{k^2\pi^2}{T^2}b_k^2 \ge \frac{\pi^2}{T^2}\int_0^T h^2 \, dt . $$
Demek ki her $T$ için $I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$'dir.

$T < \pi$ olsun. $h \ne 0$ ise $h$ sabit değildir, çünkü $h(0) = 0$'dır. Demek ki $\int h'^2 \, dt > 0$ ve $I(h) > 0$'dır. @eq:varp-second-variation gereğince hareketin etkisi en küçüktür ve başka hiçbir eğrinin etkisi bu değildir.

$T = \pi$ olsun. O zaman $I(h) \ge \frac\pi2\sum_k (k^2 - 1)b_k^2 \ge 0$'dır. $I(h) = 0$ ise $k \ge 2$ için $b_k = 0$'dır. 2. adım gereğince $\int_0^\pi (h - b_1\sin t)^2 \, dt = 0$'dır, dolayısıyla $h = b_1\sin t$'dir. Tersine, $I(c\sin t) = c^2\int_0^\pi \cos 2t \, dt = 0$'dır.

$T > \pi$ olsun. $h = s_k$ için $I(s_k) = \frac T2\big(\frac{k^2\pi^2}{T^2} - 1\big)$'dir. Bu, $k = 1$ için negatif, $k > T/\pi$ için pozitiftir. $I(\eta h) = \eta^2I(h)$ olduğundan, $x$'e istediğimiz kadar yakın $x + \eta s_k$ eğrilerinden bazılarının etkisi daha küçük, bazılarınınki daha büyüktür.
:::

::: solution exr:varp-hamilton-principle
$\gamma$ bir hareket ve $\gamma_s$ uçları sabit bir varyasyon olsun. $h(t) = \partial_s\gamma_s(t)|_{s=0}$ alanı, $Q$'nun $\gamma(t)$'deki bir teğet vektörüdür. $\gamma$ eğrisi, haritaların açık tanım kümeleriyle örtülür. Kompaktlık gereği, $\gamma([t_{i-1}, t_i])$ bir $q_{(i)}$ haritasının tanım kümesinde bulunacak biçimde $a = t_0 < \dots < t_k = b$ bölme noktaları vardır. Yine kompaktlık gereği, küçük $\lvert s \rvert$ için $\gamma_s([t_{i-1}, t_i])$ aynı tanım kümesinde bulunur. Bu haritada $[t_{i-1}, t_i]$ üzerinde @thm:varp-first-variation teoremini kullanın. $\gamma$ Lagrange denklemlerini çözdüğünden, @eq:varp-first-variation-parts içindeki integral $0$'dır. Demek ki
$$ \frac{d}{ds}S(\gamma_s)\Big|_{s=0} = \sum_{i=1}^k \big[ L_v \cdot h \big]_{t_{i-1}}^{t_i} , $$
burada $L_v \cdot h$, $i$'inci haritada hesaplanır. Ama
$$ L_v \cdot h = \frac{d}{d\eta}L\big(\gamma(t), \gamma'(t) + \eta\,h(t), t\big)\Big|_{\eta=0} . $$
Sağ taraf yalnızca $T_{\gamma(t)}Q$ vektör uzayını kullanır, dolayısıyla her haritada değeri aynıdır. $t_1, \dots, t_{k-1}$'deki terimler birbirini götürür ve $h(a) = h(b) = 0$'dır. Türev $0$'dır.

Tersine, $\gamma$ durağan olsun ve $q$, $a \le c < d \le b$ olmak üzere, tanım kümesi $\gamma([c, d])$'yi içeren bir harita olsun. $h \colon [c, d] \to \mathbb{R}^n$ pürüzsüz ve $c$ ve $d$ yakınında sıfır olsun. Haritada $[c, d]$ üzerinde $\gamma_s = q + sh$ ve dışında $\gamma_s = \gamma$ olsun. Küçük $\lvert s \rvert$ için bu, uçları sabit bir varyasyondur. @thm:varp-first-variation gereğince $\int_c^d (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$'dır. @lem:varp-fundamental gereğince $\gamma$, $[c, d]$ üzerinde, $q$ haritasında Lagrange denklemlerini çözer. $\gamma$'nın uğradığı her harita için, her an böyle bir aralıkta bulunur. Demek ki $\gamma$ bir harekettir.
:::

::: solution exr:varp-jacobi-metric
$\gamma_s$, $\gamma$'nın uçları sabit bir varyasyonu olsun. Kompakt $[a, b]$ aralığı üzerinde $U(\gamma) < E$ olduğundan, küçük $\lvert s \rvert$ için $\gamma_s$ eğrileri $Q_E$ içinde kalır. Enerji koşulu $\lvert\gamma'\rvert_g^2 = 2(E - U(\gamma)) > 0$ der, dolayısıyla $\gamma$ regülerdir ve küçük $\lvert s \rvert$ için $\gamma_s$ de regülerdir. Demek ki $A = \sqrt{2(E - U(\gamma_s))}$ ve $B = \lvert\gamma_s'\rvert_g$, $(s, t)$'nin pozitif ve pürüzsüz fonksiyonlarıdır ve $s = 0$'da $A = B$'dir. $\gamma_s$'nin $g_E$ için uzunluğu $\int_a^b AB \, dt$'dir. Etki ise şudur:
$$ S(\gamma_s) = \int_a^b \big( \tfrac12B^2 - U(\gamma_s) \big) \, dt = \int_a^b \tfrac12(A^2 + B^2) \, dt - E(b - a) . $$
$s = 0$'da
$$ \partial_s(AB) = B\,\partial_sA + A\,\partial_sB = A\,\partial_sA + B\,\partial_sB = \partial_s\big( \tfrac12(A^2 + B^2) \big) . $$
Demek ki her varyasyon için, $g_E$ için uzunluğun ve etkinin $s = 0$'daki türevleri aynıdır. Biri, ancak ve ancak öbürü bütün varyasyonlar için sıfırsa bütün varyasyonlar için sıfırdır. @thm:varp-hamilton-principle gereğince bu, iddianın kendisidir.
:::

::: solution exr:varp-isoperimetric-circle
1. Regüler kapalı bir eğri uzunluk için durağan değildir. @ex:varp-lines gereğince durağan bir eğri, tek yönde katedilen bir doğru parçasıdır ve iki ucu farklıdır. Demek ki @prop:varp-isoperimetric, $L = y\,v_x$ ve $K = \lvert v \rvert$ ile uygulanır. Denklemler @eq:varp-dido denklemleridir ve @ex:varp-semicircle-multiplier örneğindeki gibi $(x - x_0)^2 + (y - y_0)^2 = \lambda^2$ verirler. Burada $\lambda \ne 0$'dır, çünkü regüler bir eğri bir nokta değildir. Demek ki eğri bir çember üzerinde hareket eder. Regülerdir, dolayısıyla tek yönde gider. $P$'de başlar ve biter, dolayısıyla çemberin tamamını bir ya da daha çok kez dolaşır.
2. @thm:arc-length-parametrization gereğince eğri $[0, 2\pi]$ üzerinde sabit hızlı olsun. $P$ ve $P'$ onun $0$ ve $\pi$ anlarındaki noktaları olsun. Düzlemi, $P$ ve $P'$ $x$ ekseni üzerinde bulunacak biçimde döndürün ve kaydırın. Bu, işaretli alanı değiştirmez. Her yarının uzunluğu $\ell/2$'dir ve uçları eksen üzerindedir. @prop:varp-semicircle gereğince her yarı için $\int y\,x' \, dt \le (\ell/2)^2/(2\pi) = \ell^2/(8\pi)$'dir. Toplam $A \le \ell^2/(4\pi)$'dir.

   Eşitlik sağlansın. O zaman her iki yarı için de sağlanır ve yarıların her biri, uçları eksen üzerinde olan, saat yönünde katedilen, uzunluğu $\ell/2$ ve dolayısıyla yarıçapı $\ell/(2\pi)$ olan bir yarım çemberdir. Birincisi $P$'den $P'$'ye, ikincisi $P'$'den $P$'ye gider, dolayısıyla her ikisinin de çapı $PP'$'dir. Her ikisi de saat yönünde gider, dolayısıyla biri eksenin üstünde, öbürü altındadır. Birlikte, saat yönünde bir kez katedilen bir çemberdirler. Tersine, böyle bir çember için $A = \pi R^2$ ve $\ell = 2\pi R$'dir, dolayısıyla $\ell^2 = 4\pi A$'dır.
:::

::: solution exr:varp-bernoulli
1. İki katman arasındaki her sınırda @eq:varp-snell, iki katmanın hızlarıyla $\sin\alpha/v = \sin\alpha'/v'$ verir. $v = \sqrt{2gy}$ ile $\sin\alpha/\sqrt y$ oranı bütün katmanlarda aynıdır. Limitte, pürüzsüz bir ışından, $\sin\alpha/\sqrt y$'nin onun boyunca sabit olmasını isteriz. Düşeyle yapılan açı için $\sin\alpha = dx/\sqrt{dx^2 + dy^2} = 1/\sqrt{1 + y'^2}$'dir. Sabit pozitiftir. Onu $1/\sqrt{2r}$ olarak yazın ve karesini alın: $y(1 + y'^2) = 2r$.
2. Işın aşağı inerken $y' = \sqrt{(2r - y)/y}$'dir, dolayısıyla $dx = \sqrt{y/(2r - y)} \, dy$'dir. $y = r(1 - \cos\theta)$, $0 < \theta < \pi$ ile
$$ \sqrt{\frac{y}{2r - y}} = \sqrt{\frac{1 - \cos\theta}{1 + \cos\theta}} = \tan\frac\theta2 , \qquad dx = \tan\frac\theta2 \cdot r\sin\theta \, d\theta = 2r\sin^2\frac\theta2 \, d\theta = r(1 - \cos\theta) \, d\theta . $$
$\theta = 0$'da $x = 0$ ile bu, $x = r(\theta - \sin\theta)$, yani sikloidi verir.
3. $A$ orijin, $a, b > 0$ ile $B = (a, b)$ olsun ve kemerin yarıçapı $r_0$ olsun. Kemerin bir noktası, ancak ve ancak $x/y = a/b$ ise $AB$ doğrusu üzerindedir. @prop:varp-brachistochrone önermesinin 2. maddesinin ispatında, bunun tek bir $\theta_1 \in (0, 2\pi)$ için sağlandığını gördük. Demek ki böyle tek bir $Q$ noktası vardır ve uzaklığı $AQ > 0$'dır. $A$'dan $\rho = AB/AQ$ ile ölçekleme $Q$'yu $B$'ye götürür. Yarıçapı $r_0$ olan kemeri, $A$'dan başlayan ve yarıçapı $\rho r_0$ olan kemere götürür, çünkü her iki koordinat da yarıçapla orantılıdır. Demek ki ölçeklenmiş kemer, önermenin 2. maddesindeki sikloittir ve 3. madde gereğince grafikler arasında brakistokrondur.
4. Madde 3'ü ispatlamaz. Kırılma yasası, durağan bir yol için bir koşuldur ve pürüzsüz bir ışın için, ancak ispat gerektiren bir limitten sonra geçerlidir. Demek ki akıl yürütme biricik adayı bulur. Sikloidin öbür bütün grafiklerden hızlı olduğu ayrı bir önermedir ve @prop:varp-brachistochrone bunu dışbükeylikle ispatlar.
:::

::: solution exr:varp-euler
1. Uzunluk elemanı $\sqrt{r^2 + r'^2} \, d\theta$'dır, dolayısıyla integral $\int v(r)\sqrt{r^2 + r'^2} \, d\theta$'dır. Lagranjiyeni $\theta$'ya bağlı değildir. İlk integral şudur:
$$ r'\,\frac{v\,r'}{\sqrt{r^2 + r'^2}} - v\sqrt{r^2 + r'^2} = -\frac{v\,r^2}{\sqrt{r^2 + r'^2}} . $$
Demek ki $v\,r^2/\sqrt{r^2 + r'^2} = C$ sabittir.
2. Yörüngenin bir noktasında $\mathbf{e}_r$ ve $\mathbf{e}_\theta$ birim vektörleri $(r'\mathbf{e}_r + r\mathbf{e}_\theta)/\sqrt{r^2 + r'^2}$ teğet yönünü verir. Konum $r\mathbf{e}_r$'dir. Merkezden teğete uzaklık, $r\mathbf{e}_r$'nin teğete dik parçasının uzunluğudur: $P = r \cdot r/\sqrt{r^2 + r'^2}$. Demek ki $vP = C$'dir: hız, merkezden teğete uzaklıkla ters orantılıdır. Birim kütle için $vP = \lvert\mathbf{x} \times \mathbf{x}'\rvert$, açısal momentumun uzunluğudur. @cor:nwtn-areal gereğince bu, alanın taranma hızının iki katıdır, dolayısıyla Euler'in sonucu alanlar yasasıdır.
3. Burada $u = 1/r$ ile $v^2 = 2(E + u)$'dur. $r' = -u'/u^2$ olduğundan $r^2 + r'^2 = (u^2 + u'^2)/u^4$'tür ve 1. madde $C^2 = v^2/(u^2 + u'^2)$ olur. Demek ki
$$ u'^2 + u^2 = \frac{2(E + u)}{C^2} . $$
Türev $2u'(u'' + u - 1/C^2) = 0$'dır. $u' = 0$ olan noktalar yalıtılmıştır, dolayısıyla süreklilik gereği $u'' + u = 1/C^2$ her yerde sağlanır. Çözümler, $e > 0$ ile $u = \frac{1}{C^2}(1 + e\cos(\theta - \theta_0))$'dır, yani
$$ r = \frac{C^2}{1 + e\cos(\theta - \theta_0)} . $$
Bunlar, $p = C^2 = \lvert\mathbf{M}\rvert^2$ ile @thm:nwtn-kepler-orbit teoreminin konikleridir.
4. İlke, enerji yasasının verdiği gibi, yalnızca yere bağlı olan bir hız gerektirir. $-kv$ direnci varken ve başka kuvvet yokken $v\,dv/ds = -kv$'dir. Demek ki, $s$ cismin aldığı yolun uzunluğu olmak üzere, $v = v_0 - ks$'dir. Bir noktadaki hız, oraya giden yola bağlıdır. O zaman $\int v \, ds$, yerin ve yönün bir fonksiyonunun integrali değildir ve enerji sabit değildir. @thm:varp-maupertuis uygulanamaz.
:::

::: solution exr:varp-compute
1. Sarkaç için $U = -\cos q$'dur, dolayısıyla $U' = \sin q$ ve $U'' = \cos q$'dur. Çağrı `DiscretePath(math.Sin, math.Cos, 0, 1, 2, n)`'dir. Hiç negatif pivot vermez ve şu değerleri verir:

   | $n$ | $q(1)$ | $v_h$ |
   | --- | --- | --- |
   | $20$ | $0.844864$ | $0.995157$ |
   | $200$ | $0.844489$ | $0.996138$ |

2. $F(v)$, `Shoot(math.Sin, 0, v, 2, 2000)` eksi $1$ olsun. $0.5$ ile $1.9$ arasında ikiye bölme $v = 0.996148$ verir ve hareket için $q(1) = 0.844485$'tir. $q(1)$'in hataları $3.8 \cdot 10^{-4}$ ve $3.8 \cdot 10^{-6}$, $v_h$'ninkiler $9.9 \cdot 10^{-4}$ ve $9.9 \cdot 10^{-6}$'dır. Mertebesi $h^2$ olan bir hatada olduğu gibi, $n$, $10$ katına çıkınca her ikisi de yaklaşık $100$'de birine iner.
3. $q$ hareket ve $\eta \ne 0$, $\eta(0) = \eta(2) = 0$ olan bir $C^1$ fonksiyonu olsun. $U'' = \cos q \le 1$ olduğundan Taylor teoremi $U(q + \eta) \le U(q) + U'(q)\eta + \frac12\eta^2$ verir. $q$ bir hareket olduğundan $\int (q'\eta' - U'(q)\eta) \, dt$ terimi $0$'dır. Demek ki
$$ S(q + \eta) - S(q) \ge \tfrac12\int_0^2 (\eta'^2 - \eta^2) \, dt > 0 $$
Burada $2 < \pi$ olduğundan @prop:varp-short-minimum önermesinin 1. maddesi geçerlidir. Demek ki etkisi en küçük olan biricik eğri harekettir ve bu uçlara sahip yalnız bir hareket vardır.
:::

::: solution exr:varp-lean-stationary
Gerçek bir fonksiyonun bir yerel minimumdaki türevi $0$'dır ve `hmin.hasDerivAt_eq_zero` bunu `HasDerivAt` için ifade eder.

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 :=
  hmin.hasDerivAt_eq_zero hd
```
:::
