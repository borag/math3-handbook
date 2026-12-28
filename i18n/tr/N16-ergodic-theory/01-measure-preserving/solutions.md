---
title: "Çözümler"
source: content/N16-ergodic-theory/01-measure-preserving/solutions.md
source_hash: "a75c4f71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mps-opening
1. $\frac17$'nin yörüngesi, periyodu $3$ olan $\frac17, \frac27, \frac47, \frac17, \dots$'dir. $\frac{1}{12}$'nin yörüngesi $\frac{1}{12}, \frac16, \frac13, \frac23, \frac13, \dots$'tür, dolayısıyla üçüncü noktadan itibaren periyodu $2$'dir.
2. Tam olarak $k$ adım sonra. $n < k$ adım sonra nokta $(2^n a \bmod 2^k)/2^k$'dir ve $2^n a$, $2^k$'ye bölünmez.
3. $T^{-1}J = [\frac18, \frac14) \cup [\frac58, \frac34)$'ün uzunluğu $\frac14$'tür, bu da $J$'nin uzunluğudur. $TJ = [\frac12, 1)$ görüntüsünün uzunluğu $\frac12$'dir.
:::

::: answer chk:mps-systems
1. Permütasyonlar. $T$ ölçüyü koruyorsa her $j$ noktası için $\mu(T^{-1}\{j\}) = \frac1n$'dir, dolayısıyla $j$'nin tam olarak bir ters görüntüsü vardır.
2. $\{\emptyset\}$ ailesi bir π-sistemidir ve $\{\emptyset, Y\}$'yi üretir. $\mu(X) = 1$ ve $\nu(Y) = 2$ olsun. Her $T$ dönüşümü için koşul bu aile üzerinde geçerlidir, çünkü $\mu(\emptyset) = \nu(\emptyset)$'dir, ama $\mu(T^{-1}Y) \ne \nu(Y)$'dir.
3. $A$'ya uğrayan noktaların kümesi $\bigcup_{n \ge 0} T^{-n}A$'dır. Her $T^{-n}A$'nın ölçüsü $\mu(A) = 0$'dır, dolayısıyla birleşim sıfır ölçülü bir kümedir.
:::

::: answer chk:mps-torus
1. Simidin bir noktası, $k \in \mathbb{Z}^d$ olmak üzere $x + k$ vektörlerinin bir sınıfıdır. $A(x + k) = Ax + Ak$'nin sınıfı, ancak ve ancak her $k$ tam sayı vektörü için $Ak$ bir tam sayı vektörüyse $k$'ye bağlı değildir. $A$'nın sütunları böyle $Ak$ vektörleridir.
2. Bütün $x$'ler için $Ax - x$ bir tam sayı vektörüyse dönüşüm birim dönüşümdür. $x$'in bu fonksiyonu süreklidir, dolayısıyla sabittir ve $x = 0$'daki değeri olan $0$'a eşittir. Demek ki $A$ birim matristir. Aynı biçimde dönüşüm yalnızca $A = 0$ için sabittir.
3. Kedi dönüşümü $m$'yi korur, dolayısıyla integral $\int \cos(2 \pi (3x + 5y)) \, dm = 0$'dır.
:::

::: answer chk:mps-shifts
1. Bu, $x_1 = 0$ olmasının olasılığıdır, dolayısıyla $(pP)_0 = 0.9$'dur. Ama $\mu_{p,P}[0] = 1$'dir ve kaydırma ölçüyü korumaz.
2. Birim matris: her olasılık vektörü durağandır.
3. Hemen hemen kesin olarak $x = 000\dots$'dır, dolayısıyla $h_*\mu$, $0$'daki nokta kütlesidir. İkiye katlama dönüşümü onu korur, çünkü $T0 = 0$'dır. Bu, $h \circ \sigma = T \circ h$ eşitliğinden de çıkar.
:::

::: answer chk:mps-density
1. İkiye katlama dönüşümü için $\mathcal{L}1(y) = \frac12 + \frac12 = 1$'dir. $x \mapsto x^2$ için biricik ters görüntü $\sqrt y$'dir, dolayısıyla $\mathcal{L}1(y) = \frac{1}{2 \sqrt y}$'dir.
2. $\mathcal{L}((f \circ T) g)(y)$ toplamında $y$'nin her $x$ ters görüntüsü için $f(Tx) = f(y)$'dir ve bu çarpan toplamın dışına çıkar.
3. Her dönüşümün sıfır ölçüsünü koruduğunu söyler. Bir çözüm yalnızca integrali pozitifse işe yarar. İntegral ayrıca sonluysa ona böleriz ve bir sistem elde ederiz.
:::

::: answer chk:mps-constructions
1. $\varphi : X' \to Y$ ve $\psi : Y' \to Z$ çarpan dönüşümleri olsun ve $X'' = \{ x \in X' : \varphi(x) \in Y' \}$ olsun. O zaman $\mu(X'') = \nu(Y') = 1$'dir. $x \in X''$ ise $Tx \in X'$ ve $\varphi(Tx) = S\varphi(x) \in SY' \subseteq Y'$'dür, dolayısıyla $Tx \in X''$'dür. $X''$ üzerinde $\psi \circ \varphi$ dönüşümü iki sistemin dönüşümleriyle değişmelidir ve $\mu$'yü $Z$'nin ölçüsüne gönderir.
2. Sıfır ölçülü kümeler farkıyla, sistemin kendisidir. $T$, $\mu(X') = 1$ olan $X'$'nün birebir örten bir dönüşümü olsun. Hemen hemen her geçmişin bütün koordinatları $X'$'dedir ve o zaman $x_i = T^{-i}x_0$'dır. Demek ki $\varphi$, tam ölçülü bir küme üzerinde birebirdir ve tersi $x \mapsto (x, T^{-1}x, T^{-2}x, \dots)$'tir.
3. $p$'nin iki yönlü Bernoulli kaydırması. Bir geçmiş, $\Sigma_k$'nin noktalarının, $\sigma x^{(i+1)} = x^{(i)}$ olan bir $x^{(0)}, x^{(1)}, \dots$ dizisidir. Her adım sola bir sembol ekler. Demek ki geçmişler iki yönlü dizilerdir ve $x^{(i)}$, $-i$ yerinde başlayan parçadır. İki yönlü ölçü altında $x^{(i)}$'nin dağılımı $\mu_p$'dir, dolayısıyla @thm:mps-natural-extension teoreminin 1. maddesi ölçülerin uyuştuğunu gösterir.
:::

::: answer chk:mps-koopman
1. $\mathcal{L}e_n(y) = \frac12 \left( e^{\pi i n y} + e^{\pi i n (y + 1)} \right) = \frac{1 + (-1)^n}{2} e^{\pi i n y}$'dir. Bu, $n$ çift sayı ise $e_{n/2}$, $n$ tek sayı ise $0$'dır.
2. $(fg)(Tx) = f(Tx) g(Tx)$'tir. $-U_T$ operatörü $1$ sabitini $-1$'e gönderir, ama her Koopman operatörü $1$ sabitini korur. Demek ki bir Koopman operatörü değildir.
3. İki yönlü kaydırma tersinirdir, dolayısıyla $U_\sigma$ üniterdir. Tek yönlü kaydırma standart bir uzay üzerinde yaşar ve $p_j$ sayılarından ikisi pozitifse tersinir değildir. O zaman @prop:mps-koopman gereğince $U_\sigma$ üniter değildir.
:::

::: answer chk:mps-ergodic
1. Tek bir döngüden oluşan permütasyonlar. Bir permütasyonun her döngüsü değişmez bir kümedir.
2. Evet. $f \in L^2(0, 1)$ değişmez olsun. $[-1, 1]$'e çift fonksiyon olarak genişlemesinin bir Fourier serisi vardır, dolayısıyla $L^2$'de $f(x) = \sum_{n \ge 0} a_n \cos(\pi n x)$'tir. $T$ çadır dönüşümü için iki yarıda da $\cos(\pi n T x) = \cos(2 \pi n x)$'tir, çünkü $\cos(\pi n (2 - 2x)) = \cos(2 \pi n x)$'tir. Demek ki $f \circ T = \sum_n a_n \cos(2 \pi n x)$ ve $a_{2n} = a_n$'dir. @prop:mps-doubling önermesinde olduğu gibi, $n \ge 1$ için $a_n = 0$'dır ve $f$ sabittir.
3. Bir yerden sonra $0$ olan dizilerin $A$ kümesi değişmezdir. Hemen hemen her dizi, her birinin olasılığı $\frac12$ olmak üzere, $000\dots$ ya da $111\dots$'dir. Demek ki $A$'nın ölçüsü $\frac12$'dir.
:::

::: answer chk:mps-computing
1. Paylar $1, 2, 4, 8, 16, 9, 18, 13, 3, 6, 12$ ve sonra yine $1$'dir. Periyot $11$'dir.
2. $I_1$ ve $I_3$ hücreleri $[0, \frac12)$ üzerine, $I_2$ ve $I_4$ ise $[\frac12, 1)$ üzerine gider. Demek ki birinci ve üçüncü satır $(\frac12, \frac12, 0, 0)$, ikinci ve dördüncü satır $(0, 0, \frac12, \frac12)$'dir. Her sütunun toplamı $1$'dir, dolayısıyla $(\frac14, \frac14, \frac14, \frac14)$ durağandır.
3. Program $a < q$ ile $2a$'yı $64$ bitte hesaplar. Bu sayı $2^{64}$'ten küçük olmalıdır.
:::

## Çözümler

::: solution exr:mps-square
Hayır: $T^{-1}[0, \frac14] = [0, \frac12]$'nin ölçüsü $\frac12$'dir, ama $m[0, \frac14] = \frac14$'tür. $0$ ve $1$ noktaları sabit kalır. Demek ki $T$, $\delta_0$ ve $\delta_1$ nokta kütlelerini korur, çünkü ancak ve ancak $T0 = 0 \in A$ ise $\delta_0(T^{-1}A) = 1$'dir ve aynısı $1$ için de geçerlidir.
:::

::: solution exr:mps-tent
$0 \le a < b \le 1$ olsun. $[0, \frac12]$ üzerinde dönüşüm $2x$, $[\frac12, 1]$ üzerinde $2 - 2x$'tir. Demek ki $T^{-1}[a, b)$, $[\frac a2, \frac b2)$ ile $(1 - \frac b2, 1 - \frac a2]$'nin birleşimidir ve bu aralıkların ortak noktası yoktur. Birleşimin ölçüsü $2 \cdot \frac{b - a}{2} = b - a$'dır. $[a, b)$ aralıkları ve $\emptyset$, $[0, 1]$'in Borel kümelerini üreten bir π-sistemi oluşturur ve @prop:mps-pi-system uygulanır.
:::

::: solution exr:mps-words
$\mu[00] = \frac56 \cdot \frac{9}{10} = \frac34$, $\mu[01] = \frac56 \cdot \frac1{10} = \frac1{12}$, $\mu[10] = \frac16 \cdot \frac12 = \frac1{12}$ ve $\mu[11] = \frac1{12}$'dir. Toplam $1$'dir. $\mu[00] + \mu[01] = \mu[0]$ ve $\mu[00] + \mu[10] = \mu(\sigma^{-1}[0]) = \mu[0]$'dır, dolayısıyla $\mu[01] = \mu[10]$'dur. Bu, iki durumlu her Markov kaydırması için geçerlidir.
:::

::: solution exr:mps-kernel
$x, y \in [0, 1)$ olmak üzere $3x + y$ ve $x + y$'nin tam sayı olması gerekir. $2x$ farkı bir tam sayıdır, dolayısıyla $x = 0$ ya da $x = \frac12$'dir. $x + y$ tam sayı olduğundan bu durumlarda $y = 0$ ya da $y = \frac12$'dir. İki nokta $(0, 0)$ ve $(\frac12, \frac12)$'dir ve ikisi de $0$'a gider. $2$ sayısı $3 \cdot 1 - 1 \cdot 1$ determinantıdır.
:::

::: solution exr:mps-increase
$g = \arctan f$ fonksiyonu sınırlıdır ve hemen her yerde $g \circ T \ge g$'dir, çünkü $\arctan$ artandır. @prop:mps-integral gereğince $\int (g \circ T - g) \, d\mu = 0$'dır. $\ge 0$ olan ve integrali $0$ olan bir fonksiyon hemen her yerde $0$'dır. Demek ki hemen hemen her $x$ için $\arctan f(Tx) = \arctan f(x)$'tir ve $\arctan$ birebirdir.
:::

::: solution exr:mps-factor-ergodic
$\varphi : X' \to Y$ bir çarpan dönüşümü ve $Y$'de $S^{-1}A = A$ olsun. $C = \varphi^{-1}(A) \subseteq X'$ koyun, dolayısıyla $\mu(C) = \nu(A)$'dır. $x \in X'$ için $Tx \in X'$'dür ve $Tx \in C$, ancak ve ancak $S\varphi(x) = \varphi(Tx) \in A$ ise, yani $\varphi(x) \in A$ ise, yani $x \in C$ ise geçerlidir. Demek ki $C \mathbin{\triangle} T^{-1}C$, sıfır ölçülü $X \setminus X'$ kümesinin içindedir. @thm:mps-ergodic-forms teoreminin 2. biçimi gereğince $\nu(A) = \mu(C)$, $0$ ya da $1$'dir.

Ergodik bir sistemin bir genişlemesi ergodik olmayabilir. Tek noktalı sistem ergodiktir ve her sistemin bir çarpanıdır.
:::

::: solution exr:mps-square-not-ergodic
Her noktanın ölçüsü $\frac12$ olmak üzere $X = \{0, 1\}$ olsun ve $T$ noktaların yerlerini değiştirsin. $T$'nin değişmez kümeleri yalnızca $\emptyset$ ve $X$'tir, dolayısıyla $T$ ergodiktir. Ama $T^2$ birim dönüşümdür ve $\{0\}$, onun altında değişmezdir ve ölçüsü $\frac12$'dir.
:::

::: solution exr:mps-boole
$x \ne 0$ için $x - \frac1x = y$ denklemi $x^2 - yx - 1 = 0$ der. $y^2 + 4$ diskriminantı pozitiftir, dolayısıyla $x + x' = y$ ve $xx' = -1$ olan iki $x, x'$ gerçek kökü vardır. Biri pozitif, biri negatiftir ve $T$, $T'(x) = 1 + x^{-2} > 0$ ile $(-\infty, 0)$ üzerinde ve $(0, \infty)$ üzerinde artandır. Demek ki kökler, türevleri $\frac{1}{T'(x)}$ ve $\frac{1}{T'(x')}$ olan $C^1$ sınıfından $x(y)$, $x'(y)$ fonksiyonlarıdır. $x(y) + x'(y) = y$'nin türevi şudur:
$$ \frac{1}{T'(x)} + \frac{1}{T'(x')} = 1 . $$
Bu, $\mathcal{L}1 = 1$ olduğunu söyler. $\rho = 1$ ile @prop:mps-transfer gereğince $T$, $m$'yi korur.
:::

::: solution exr:mps-translation
$T$ öteleme ve $k = (k_1, k_2) \in \mathbb{Z}^2$ olsun. O zaman $e_k \circ T = e^{2 \pi i (k_1 \alpha_1 + k_2 \alpha_2)} e_k$'dir.

$1, \alpha_1, \alpha_2$'nin $\mathbb{Q}$ üzerinde bağımsız olduğunu varsayın. $k \ne 0$ için $k_1 \alpha_1 + k_2 \alpha_2$ sayısı tam sayı değildir, dolayısıyla $e_k$'nin çarpanı $1$ değildir. $f \circ T = f$ olan $f = \sum_k c_k e_k \in L^2$ alın. @lem:mps-fourier gereğince dalgalar bir ortonormal tabandır, dolayısıyla katsayıları karşılaştırabiliriz ve $k \ne 0$ için $c_k = 0$ elde ederiz. Demek ki $f$ sabittir. Değişmez bir kümenin $f$ gösterge fonksiyonu için bu, $T$'nin ergodik olduğunu gösterir.

Bağımlı olduklarını varsayın. Ortak bir paydayla çarptıktan sonra, en az biri $0$'dan farklı olan ve $k_0 + k_1 \alpha_1 + k_2 \alpha_2 = 0$ olan $k_0, k_1, k_2$ tam sayıları vardır. $k_1 = k_2 = 0$ ise $k_0 = 0$ da olur, dolayısıyla $k \ne 0$'dır. $e_k$ fonksiyonu değişmezdir ve sabit değildir; @thm:mps-ergodic-forms teoreminin 4. biçimi gereğince $T$ ergodik değildir.
:::

::: solution exr:mps-det-preimages
$N(y)$, $Tx = y$ olan $x \in \mathbb{T}^d$ noktalarının sayısı olsun. $T$ dönüşümü bir grup homomorfizmasıdır. Örtendir, çünkü $A$, $\mathbb{R}^d$'yi $\mathbb{R}^d$ üzerine götürür. Demek ki $y$'nin ters görüntülerinin kümesi çekirdeğin bir ötelemesidir ve $N(y) = N$, $y$'ye bağlı değildir.

Simidin noktalarını $Q = [0, 1)^d$ küpünde alın. $y \in Q$ için $Tx = y$'nin $x \in Q$ çözümleri, bir $k \in \mathbb{Z}^d$ için $Ax = y + k$ olan noktalardır. $A$ birebir olduğundan $N(y)$, $y + k \in AQ$ olan $k$'lerin sayısıdır. Buradan
$$ N = \int_Q N(y) \, dy = \sum_{k \in \mathbb{Z}^d} m \big( (AQ - k) \cap Q \big) = \sum_{k \in \mathbb{Z}^d} m \big( AQ \cap (Q + k) \big) = m(AQ) = \lvert \det A \rvert . $$
Son adım, $Q$'nun içi için kullanılan @thm:cvar-change-of-variables teoremidir.
:::

::: solution exr:mps-interval-exchange
$J_1, J_2, J_3$ aralıklar olsun ve $T$ her birinin üzerinde bir öteleme olsun. $TJ_i$ görüntüleri ayrıktır ve $[0, 1)$'i doldurur. Bir $E$ Borel kümesi için
$$ m(T^{-1}E) = \sum_i m(J_i \cap T^{-1}E) = \sum_i m(TJ_i \cap E) = m(E) , $$
çünkü bir öteleme $J_i \cap T^{-1}E$'yi $TJ_i \cap E$ üzerine götürür.

Parçaları $J_2, J_1, J_3$ sırasıyla geri koyun. İlk ikisi yer değiştirir ve $J_3$ olduğu yerde kalır. Demek ki $J_3$ değişmezdir, ölçüsü $c$'dir ve $0 < c < 1$'dir. Dönüşüm hiçbir uzunluk seçimi için ergodik değildir. Aynısı $J_1, J_3, J_2$ sırası için de geçerlidir.
:::

::: solution exr:mps-extension-ergodic
Sistem, doğal genişlemesinin bir çarpanıdır. Demek ki @exr:mps-factor-ergodic gereğince, genişleme ergodikse sistem de ergodiktir.

Tersine, sistem ergodik olsun ve $E \subseteq \widehat{X}$, $\widehat{T}^{-1}E = E$ olsun. $\{ x_n \in B \}$ kümelerinin $\mathcal{F}_n$ σ-cebirleri $n$ ile büyür, çünkü $x_n = T x_{n+1}$'dir ve hepsi birlikte $\widehat{X}$'in Borel kümelerini üretirler. $j \ge 1$ olsun. @lem:indep-approximation gereğince öyle bir $n$ ve öyle bir $B_j \in \mathcal{B}$ vardır ki $E$ ile $\{ x_n \in B_j \} = \widehat{T}^n \varphi^{-1}(B_j)$, ölçüsü $2^{-j}$'den küçük bir küme kadar farklıdır. $\widehat{\mu}$'yü ve $E$'yi koruyan $\widehat{T}^{-n}$'yi uygulayın. Demek ki
$$ \widehat{\mu} \big( E \mathbin{\triangle} \varphi^{-1}(B_j) \big) < 2^{-j} . $$
@prop:mct-borel-cantelli gereğince hemen hemen her nokta bu farkların yalnızca sonlu sayıdakindedir. Demek ki $B = \bigcap_i \bigcup_{j \ge i} B_j$ için $E$ ve $\varphi^{-1}(B)$ kümeleri sıfır ölçülü bir küme kadar farklıdır. $\varphi \circ \widehat{T} = T \circ \varphi$ eşitliğinden şunu elde ederiz:
$$ \mu(B \mathbin{\triangle} T^{-1}B) = \widehat{\mu} \big( \varphi^{-1}(B) \mathbin{\triangle} \widehat{T}^{-1} \varphi^{-1}(B) \big) = \widehat{\mu}(E \mathbin{\triangle} \widehat{T}^{-1}E) = 0 . $$
@thm:mps-ergodic-forms teoreminin 2. biçimi gereğince $\widehat{\mu}(E) = \mu(B)$, $0$ ya da $1$'dir.
:::

::: solution exr:mps-baker
$T$ ikiye katlama dönüşümü olsun.

*$m$'yi koruyan birebir örten bir dönüşüm.* Ters dönüşüm $(u, v) \mapsto \left( \frac{u + \lfloor 2v \rfloor}{2}, 2v \bmod 1 \right)$'dir. Gerçekten, $(u, v) = B(x, y)$ ve $e = \lfloor 2x \rfloor \in \{0, 1\}$ olsun. O zaman $2v = y + e$'dir, dolayısıyla $\lfloor 2v \rfloor = e$ ve $2v \bmod 1 = y$'dir; $u = 2x - e$ ise $x = \frac{u + e}{2}$ verir. Öteki bileşke aynı biçimde hesaplanır. $x < \frac12$ ve $x \ge \frac12$ yarılarının her birinde $B$ dönüşümü, determinantı $2 \cdot \frac12 = 1$ olan afin bir dönüşümdür. Demek ki her $E$ Borel kümesi için $m(BE) = m(E)$'dir ve $E = B^{-1}C$ ile $m(B^{-1}C) = m(C)$ elde ederiz.

*Bir çarpan dönüşümü.* $Bw$'nin birinci koordinatı, $w$'nin birinci koordinatının $T$ altındaki görüntüsüdür. $w = B^{-n-1}z$ ile bu, $T \Phi(z)_{n+1} = \Phi(z)_n$ verir. Demek ki $\Phi(z)$ bir geçmiştir ve $\Phi(Bz) = \widehat{T}\Phi(z)$'dir. $\Phi$ dönüşümü ölçülebilirdir. Kare üzerinde dağılımı $m$ olan bir noktanın birinci koordinatının dağılımı $[0, 1)$ üzerinde $m$'dir ve $B^{-n}$, $m$'yi korur. Demek ki $\Phi_* m$, $\{ x_n \in C \}$ kümesine $m(C)$ ölçüsünü verir ve @thm:mps-natural-extension teoreminin 1. maddesi gereğince $\widehat{\mu}$'dür.

*Birebir.* $z = (x, y)$ olsun ve $\varepsilon_1, \varepsilon_2, \dots$, $\varepsilon_1 = \lfloor 2y \rfloor$ ve benzeri olmak üzere $y$'nin ikili basamakları olsun. $B^{-1}$'in formülü ikinci koordinatın ilk basamağını siler ve onu birinci koordinatın önüne koyar. Demek ki $x_n = \Phi(z)_n$ koordinatları $x_0 = x$ ve $x_n = \frac{x_{n-1} + \varepsilon_n}{2}$ eşitliklerini sağlar ve $\varepsilon_n = \lfloor 2 x_n \rfloor$'dir. Buradan $\Phi(z)$, $x$'i ve $y$'nin bütün basamaklarını belirler.

*Görüntü.* Bir $y \in [0, 1)$ sayısının $\lfloor 2y \rfloor, \dots$ basamaklarının bir yerden sonra hepsi $1$ olamaz ve başka her basamak dizisi tam olarak bir $y$'ye aittir. Demek ki $\Phi$'nin görüntüsü, $\lfloor 2 x_n \rfloor$ basamakları bir yerden sonra hep $1$ olan geçmişler dışındaki bütün geçmişlerin Borel kümesidir. Ölçüsü $\widehat{\mu}(\Phi[0,1)^2) = m([0, 1)^2) = 1$'dir. Bir geçmişi, $y = \sum_{n \ge 1} \lfloor 2 x_n \rfloor 2^{-n}$ olmak üzere $(x_0, y)$ noktasına gönderen ters dönüşüm ölçülebilirdir.
:::

::: solution exr:mps-piecewise-linear
$P_{ij} = \frac{m(I_i \cap T^{-1}I_j)}{m(I_i)}$ olsun. Sonlu sayıda nokta farkıyla $I_j \subseteq T(I_i)$ ise $P_{ij} = \frac{\lvert I_j \rvert}{\lvert s_i \rvert \, \lvert I_i \rvert}$'dir, değilse $P_{ij} = 0$'dır. $P$ matrisi stokastiktir.

Bir durağan dağılımı vardır. $q$ herhangi bir olasılık vektörü ve $q_N = \frac1N \sum_{n=0}^{N-1} q P^n$ olsun. O zaman $q_N P - q_N = \frac1N (q P^N - q)$'nun her elemanının mutlak değeri en çok $\frac1N$'dir. Olasılık vektörleri kompakt bir küme oluşturur, dolayısıyla $(q_N)$'nin bir alt dizisi bir $p$ olasılık vektörüne yakınsar ve $pP = p$'dir.

$I_j$ üzerinde $\rho = \frac{p_j}{\lvert I_j \rvert}$ olsun. Bu bir yoğunluktur. Sonlu bir kümenin dışındaki bir $y \in I_j$ noktasının, $I_j \subseteq T(I_i)$ olan her $I_i$'de tam olarak bir ters görüntüsü vardır, ötekilerde hiç yoktur. Demek ki
$$ \mathcal{L}\rho(y) = \sum_{i \, : \, I_j \subseteq T(I_i)} \frac{p_i}{\lvert I_i \rvert \, \lvert s_i \rvert} = \sum_i \frac{p_i P_{ij}}{\lvert I_j \rvert} = \frac{p_j}{\lvert I_j \rvert} = \rho(y) , $$
ve @prop:mps-transfer gereğince $T$, $\rho \, dm$'yi korur. Altın dönüşüm için bu, @ex:mps-golden örneğindeki hesaptır.
:::

::: solution exr:mps-boole-ergodic
*$\omega_z$ dağılımları.* $H$, $y > 0$ olan $z = x + iy$'lerin kümesi olsun. $\omega_z$'nin yoğunluğu $P_z(t) = - \frac1\pi \operatorname{Im} \frac{1}{z - t}$'dir ve $\mathbb{R}$ üzerindeki integrali $1$'dir. $z \in H$ için $Tz = z - \frac1z$ sayısının sanal kısmı $y + \frac{y}{\lvert z \rvert^2} > 0$'dır, dolayısıyla $T$, $H$'yi $H$'nin içine götürür.

*$T$'nin $\omega_z$ altındaki dağılımı $\omega_{Tz}$'dir.* $s \in \mathbb{R}$'yi sabit tutun ve $t_1, t_2$, $t - \frac1t = s$'nin gerçek kökleri olsun, dolayısıyla $t_1 t_2 = -1$'dir. $w \in H$ için
$$ \begin{gathered} \frac{1}{Tw - s} = \frac{w}{w^2 - sw - 1} = \frac{w}{(w - t_1)(w - t_2)} = \frac{r_1}{w - t_1} + \frac{r_2}{w - t_2} , \\ r_1 = \frac{t_1}{t_1 - t_2} = \frac{t_1}{t_1 + t_1^{-1}} = \frac{1}{1 + t_1^{-2}} . \end{gathered} $$
Demek ki $r_1 = \frac{1}{T'(t_1)}$'dir ve aynı biçimde $r_2 = \frac{1}{T'(t_2)}$'dir. $w = z$'de sanal kısmın $- \frac1\pi$ katını alın. Bu, $P_{Tz}(s) = \sum_{Tt = s} \frac{P_z(t)}{T'(t)}$ verir. @prop:mps-transfer gereğince sağ taraf $T_*\omega_z$'nin yoğunluğudur.

*$u$ fonksiyonu.* $T^{-1}A = A$ ve $z \in H$ için $u(z) = \omega_z(A)$ olsun. O zaman $u(Tz) = \omega_z(T^{-1}A) = u(z)$'dir. $u$'nun sabit olduğunu gösteririz.

$z_n = T^n z = x_n + i y_n$ olsun. O zaman
$$ x_{n+1} = x_n \Big( 1 - \frac{1}{\lvert z_n \rvert^2} \Big) , \qquad y_{n+1} = y_n \Big( 1 + \frac{1}{\lvert z_n \rvert^2} \Big) . $$
$y_n$ sayıları artar. Sınırlı olduklarını varsayın. O zaman $\sum_n \frac{y_n}{\lvert z_n \rvert^2}$ sonludur, dolayısıyla $\lvert z_n \rvert \to \infty$ ve $\lvert x_n \rvert \to \infty$'dur. Ama $\lvert z_n \rvert \ge 1$ olur olmaz $\lvert x_{n+1} \rvert \le \lvert x_n \rvert$'dir; bu bir çelişkidir. Demek ki $y_n \to \infty$'dur ve o zaman $\lvert x_n \rvert$ büyük $n$ için azalandır, dolayısıyla sınırlıdır. Buradan
$$ y_{n+1}^2 - y_n^2 = \frac{2 y_n^2}{\lvert z_n \rvert^2} + \frac{y_n^2}{\lvert z_n \rvert^4} \to 2 , \qquad \text{dolayısıyla} \qquad \frac{y_n^2}{2n} \to 1 . $$

$z'_n = x'_n + i y'_n$, ikinci bir $z' \in H$ noktasının yörüngesi olsun. $t = x'_n + y'_n s$ değişken değiştirmesi, $\zeta_n = \frac{x_n - x'_n}{y'_n} + i \frac{y_n}{y'_n}$ ile $\omega_{z'_n}$'yi $\omega_i$'ye ve $\omega_{z_n}$'yi $\omega_{\zeta_n}$'ye çevirir. İki limit gereğince $\zeta_n \to i$'dir. Demek ki $P_{\zeta_n}(s)$ yoğunlukları her $s$ için $P_i(s)$'ye yakınsar ve büyük $n$ için bir $C$ sabitiyle en çok $\frac{C}{1 + s^2}$'dir. @thm:mct-dominated gereğince
$$ \lvert u(z) - u(z') \rvert = \lvert u(z_n) - u(z'_n) \rvert \le \lVert P_{z_n} - P_{z'_n} \rVert_1 = \lVert P_{\zeta_n} - P_i \rVert_1 \to 0 . $$
Demek ki $u$ bir $c$ sabitidir.

*$A$'ya dönüş.* $R > 0$ ve $f = 1_{A \cap [-R, R]}$ olsun. $y > 0$ için $f_y(x) = \int f(t) P_{x + iy}(t) \, dt = \int f(x + ys) P_i(s) \, ds$ koyun. O zaman
$$ \lVert f_y - f \rVert_1 \le \int \lVert f(\cdot + ys) - f \rVert_1 \, P_i(s) \, ds . $$
@prop:lsp-translation gereğince integraldeki norm $y \to 0$ iken $0$'a yakınsar ve en çok $2 \lVert f \rVert_1$'dir. Demek ki baskın yakınsaklıkla $L^1$'de $f_y \to f$'dir. $\lvert x \rvert \le \frac R2$ için
$$ \lvert f_y(x) - u(x + iy) \rvert \le \omega_{x + iy} \{ \lvert t \rvert > R \} \le \omega_i \{ \lvert s \rvert > \tfrac{R}{2y} \} \to 0 \qquad (y \to 0) . $$
Ama $u(x + iy) = c$'dir. Demek ki her $R$ için, $[-\frac R2, \frac R2]$ üzerinde hemen her yerde $1_A = c$'dir. Buradan $c = 0$ ve $m(A) = 0$'dır ya da $c = 1$ ve $m(\mathbb{R} \setminus A) = 0$'dır.
:::

::: solution exr:mps-ulam-converges
$I_i = (t_{i-1}, t_i)$ ve $g = \frac{1}{\lvert T' \rvert}$ olsun, dolayısıyla $g \le \frac1\lambda < \frac12$'dir. Her $\overline{I_i}$ üzerinde $g$ fonksiyonu $C^1$ sınıfındandır. $K$, $\lvert g' \rvert$'nün bütün parçalar üzerindeki maksimumu olsun. $(0, 1)$ üzerinde sonlu bir kümenin dışında tanımlı bir $f$ fonksiyonu için $V(f)$, $f$'nin tanımlı olduğu noktaların $u_0 < u_1 < \dots$ sonlu dizileri üzerinden $\sum_k \lvert f(u_k) - f(u_{k-1}) \rvert$ toplamlarının supremumu olsun. $V_i(f)$, $I_i$ için aynı sayı olsun.

*Adım 1. $\alpha = \frac2\lambda < 1$ olmak üzere öyle bir $\beta$ vardır ki $V(f) < \infty$ olan her $f$ için $V(\mathcal{L}f) \le \alpha V(f) + \beta \lVert f \rVert_1$'dir.* $\mathcal{L}f = \sum_i h_i$'dir; burada $h_i$, $T$ ile $I_i$'den $T(I_i)$ aralığına taşınan ve $T(I_i)$'nin dışında $0$ olan $fg$ fonksiyonudur. $T$ dönüşümü $I_i$ üzerinde monotondur, dolayısıyla
$$ V(h_i) \le V_i(fg) + \frac1\lambda \big( \lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \big) , $$
burada son iki terim $T(I_i)$'nin uçlarındaki sıçramalar içindir. Tek yanlı limitler vardır, çünkü $f$ sınırlı değişimlidir. $f(u)g(u) - f(v)g(v) = g(u)(f(u) - f(v)) + f(v)(g(u) - g(v))$ eşitliğinden şunu elde ederiz:
$$ V_i(fg) \le \frac1\lambda V_i(f) + K \int_{I_i} \lvert f \rvert \, dm , $$
çünkü bölüntü inceldikçe $\sum_k \lvert f(u_{k-1}) \rvert (u_k - u_{k-1})$ toplamları integrale yakınsar. Her $w \in I_i$ için $\lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \le V_i(f) + 2 \lvert f(w) \rvert$'dir. $w$ üzerinden ortalama şunu verir:
$$ \lvert f(t_{i-1}+) \rvert + \lvert f(t_i-) \rvert \le V_i(f) + \frac{2}{\lvert I_i \rvert} \int_{I_i} \lvert f \rvert \, dm . $$
$i$ üzerinden toplayın. İddia $\beta = K + \frac{2}{\lambda \min_i \lvert I_i \rvert}$ ile geçerlidir.

*Adım 2. Hücreler üzerinde ortalama.* $E_n f$, her hücre üzerinde değeri $f$'nin bu hücre üzerindeki ortalaması olan fonksiyon olsun. O zaman $\lVert E_n f \rVert_1 \le \lVert f \rVert_1$'dir. Bir hücre üzerinde $\lvert f - E_n f \rvert$, en çok $f$'nin hücredeki değişimi kadardır, dolayısıyla
$$ \lVert E_n f - f \rVert_1 \le \frac1n V(f) . $$
Ayrıca $V(E_n f) \le V(f)$'dir. $a_1, \dots, a_n$ ortalamalar olsun. $\sum_j \lvert a_j - a_{j-1} \rvert$ toplamında yalnızca dizinin artmadan azalmaya ya da azalmadan artmaya geçtiği $j_1 < j_2 < \dots$ yerlerini ve iki ucu tutabiliriz. Yerel maksimum olan bir yerde hücrenin $f(u) \ge a_j$ olan bir $u$ noktasını, yerel minimumda $f(u) \le a_j$ olan bir noktayı seçin. O zaman $E_n f$ için olan toplam, en çok $\lvert f(u_{j_k}) - f(u_{j_{k-1}}) \rvert$ sayılarının toplamıdır ve bu en çok $V(f)$'dir.

*Adım 3. $\rho_n$ yoğunlukları.* Ulam yönteminin bir adımı, hücreler üzerinde sabit olan fonksiyonlar üzerinde $f \mapsto E_n \mathcal{L} f$'dir. Bu, @eq:mps-ulam ile verilen stokastik matrisle belirlenir. @exr:mps-piecewise-linear çözümündeki ortalamalarla bu matrisin bir durağan dağılımı vardır. Demek ki $\rho_n$ vardır. Değişimi sonludur ve ilk iki adım gereğince
$$ V(\rho_n) = V(E_n \mathcal{L} \rho_n) \le V(\mathcal{L}\rho_n) \le \alpha V(\rho_n) + \beta , \qquad \text{dolayısıyla} \qquad V(\rho_n) \le M = \frac{\beta}{1 - \alpha} . $$
O zaman $V(\mathcal{L}\rho_n) \le \alpha M + \beta = M$ de olur. $\int \rho_n \, dm = 1$ olduğundan $0 \le \rho_n \le 1 + M$'dir.

*Adım 4. Limit.* Hücreleri yarı açık, sonuncusunu kapalı alın. O zaman $\rho_n$'nin $[0, 1]$'in her noktasında bir değeri vardır ve değişimi aynıdır. Helly seçim teoremi (@exr:bv-helly) gereğince $(\rho_n)$'nin her alt dizisinin, her noktada bir $h$ fonksiyonuna yakınsayan bir alt dizisi daha vardır. @thm:mct-dominated gereğince bu, $L^1$'de yakınsar, dolayısıyla $h \ge 0$ ve $\int h \, dm = 1$'dir. Bu alt dizi boyunca, @prop:mps-transfer önermesindeki $\lVert \mathcal{L} f \rVert_1 \le \lVert f \rVert_1$ ile
$$ \lVert \mathcal{L}h - h \rVert_1 \le \lVert \mathcal{L}(h - \rho_n) \rVert_1 + \lVert \mathcal{L}\rho_n - E_n \mathcal{L}\rho_n \rVert_1 + \lVert \rho_n - h \rVert_1 \le 2 \lVert h - \rho_n \rVert_1 + \frac Mn \to 0 . $$
Demek ki $h$ değişmez bir yoğunluktur ve hemen her yerde $h = \rho$'dur, çünkü yalnızca bir tane vardır. $(\rho_n)$'nin her alt dizisinin, $L^1$'de $\rho$'ya yakınsayan bir alt dizisi daha vardır. Demek ki dizinin tamamı $\rho$'ya yakınsar.
:::

::: solution exr:mps-beta
`systems` paketinin `Ulam` ve `Share` fonksiyonları bu tabloyu verir. Yörünge $0.1234$'te başlar ve kayan noktalı sayılarla hesaplanır. $\beta$ ile çarpma burada yuvarlama hataları yapar ve yörünge $0$'da bitmez.

| $\beta$ | $0$'ın yakınında yoğunluk | $1$'in yakınında yoğunluk | $[0, \frac12)$'nin ölçüsü | yörüngenin $[0, \frac12)$'deki oranı |
| --- | --- | --- | --- | --- |
| $1.5$ | 1.5510 | 0.5170 | 0.6657 | 0.6659 |
| $1.8$ | 1.2317 | 0.5474 | 0.5979 | 0.5982 |
| $\pi$ | 1.3231 | 0.9019 | 0.5482 | 0.5486 |

Yoğunluk $0$'dan $1$'e kademeler hâlinde azalır. Bu kademeleri Parry'nin formülü açıklar: $\rho(x)$, $T^0 1 = 1$, $T1 = \beta - \lfloor \beta \rfloor$ ve benzeri olmak üzere, $x < T^n 1$ olan $n \ge 0$'lar üzerinden $\beta^{-n}$'lerin toplamıyla orantılıdır [@parry1960]. Demek ki $1$'in yörüngesinin noktalarında sıçrar. Bu formül ile $1024$ hücreli Ulam yöntemi arasındaki $L^1$ uzaklığı, üç sayının hepsi için $0.002$'den küçüktür. Tek bir yörüngenin yoğunluğu izlemesi burada bir hesaptır, bir ispat değildir.
:::

::: solution exr:mps-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

theorem measure_iterate_preimage {X : Type*} [MeasurableSpace X]
    {μ : Measure X} {T : X → X} (hT : MeasurePreserving T μ μ)
    {A : Set X} (hA : MeasurableSet A) (n : ℕ) :
    μ (T^[n] ⁻¹' A) = μ A := by
  induction n with
  | zero => rfl
  | succ n ih =>
    rw [Function.iterate_succ, Set.preimage_comp,
      hT.measure_preimage (hT.measurable.iterate n hA).nullMeasurableSet, ih]
```

İspat tümevarımladır. $T^{-(n+1)}A$ kümesi, ölçülebilir $T^{-n}A$ kümesinin $T$ altındaki ters görüntüsüdür ve $T$ onun ölçüsünü korur. $\mu$ ölçüsünün sonlu olması gerekmez. Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
