---
title: Çözümler
source: content/N24-integral-equations/12-numerical-methods/solutions.md
source_hash: "87ac434d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nyst-opening
1. Düğüm, ağırlığı 1 olan $\frac12$'dir. Denklem $z \big( 1 - \frac12 e^{1/4} \big) = g(\frac12) = .488158$'dir, dolayısıyla $z = 1.363619$'dur. Kesin değer $e^{1/2} = 1.648721$'dir ve hata $.285$'tir.
2. $i$ ve $j$ numaralı eleman $w_j$ ağırlığını, $j$ ve $i$ numaralı eleman $w_i$'yi içerir. $i$ satırını $\sqrt{w_i}$ ile çarpar ve $j$ sütununu $\sqrt{w_j}$'ye bölersek elemanlar $\delta_{ij} - \frac12 \sqrt{w_i w_j} \, e^{x_i x_j}$ olur ve bu matris simetriktir.
3. Yamuk kuralının hatası $n^{-2}$ gibi azalır. 64 adımla $3.1 \cdot 10^{-4}$'tür. $3.4 \cdot 10^{-7}$ için $64 \sqrt{3.1 \cdot 10^{-4} / (3.4 \cdot 10^{-7})} \approx 1900$ adım gerekir.
:::

::: answer chk:nyst-method
1. Denklemler $z_i - c \sum_j w_j z_j = 1$'dir. Bütün $z_i$'ler eşittir ve $z = \frac{1}{1 - c(b - a)}$'dır. $c(b - a) = 1$ için çözüm yoktur. Bu, integral denklemindeki sayının aynısıdır.
2. Eşit iki $x_i = x_j$ düğümü için, $b_i \ne b_j$ ise $g(x_i) = b_i$ ve $g(x_j) = b_j$ olan bir $g$ fonksiyonu yoktur. Düğümü bir kez yazar ve ona iki ağırlığın toplamını veririz. Bu, $K_n$'yi değiştirmez.
3. Spline'lar yalnızca $z_i$ sayılarını bilir. Formül ayrıca $g$'nin ve $k(\cdot, x_j)$'nin düğümler arasındaki değerlerini kullanır. @thm:nyst-anselone gereğince hatası her yerde kuralın hatasının büyüklüğündedir. Spline'lar kendi hatalarını ekler ve bu çok daha büyük olabilir.
:::

::: answer chk:nyst-convergence
1. İspatta $K_n - K$ operatörleri kapanışı kompakt olan bir kümeye etki eder. $\lVert K_n - K \rVert$ için bu kümenin $X$'in birim yuvarı olması gerekirdi ve $X$'in boyutu sonsuzsa bu yuvar kompakt değildir.
2. Birim yuvarın bütün $K_n$'ler altındaki görüntüleri sınırlı bir kümededir ve sonlu boyutta bu kümenin kapanışı kompakttır. Birim yuvarın kendisi de kompakttır. Demek ki lemmadaki akıl yürütme, $\mathcal{S}$ yerine birim yuvarla, $\lVert K_n - K \rVert \to 0$ verir.
3. Adım 3'te alternatif, $I - K_n$'nin örten olduğunu göstermek için kullanılır. Kompaktlık olmadan yalnızca onun birebir ve görüntüsünün kapalı olduğunu elde ederiz.
:::

::: answer chk:nyst-rates
1. Hata yaklaşık $1.266 \, n^{-2}$'dir. Demek ki $n = \sqrt{1.266 \cdot 10^6} \approx 1125$ adım gerekir.
2. $k(\cdot, y)$'nin kutbu $-1 - y$'dir. $y \in [0, 1]$ için en yakın kutup, $y = 0$ için $-1$'dir. $[0, 1]$'den $[-1, 1]$'e doğrusal dönüşüm $-1$'i $-3$'e gönderir. Demek ki $E_\rho$, $-3$'ü içermemelidir ve en büyük değer $\rho = 3 + \sqrt8 = 5.83$'tür. $\rho = 5.83$'ün kendisi için çekirdek sınırlı değildir, dolayısıyla teorem daha küçük her $\rho$ için geçerlidir.
3. Düğüm, ağırlığı 1 olan $\frac12$'dir. Demek ki $D_1(1) = 1 - 1 \cdot k(\frac12, \frac12) = 1 - 1 = 0$'dır.
:::

::: answer chk:nyst-periodic
1. @eq:nyst-aliasing gereğince, 8'in katı olmayan bütün $m$'ler ve $m = 0$ için.
2. Hata $\frac{\pi}{3^N - 1}$'dir. $3^N > \pi \cdot 10^{12}$ için, yani $N > 26.2$ için $10^{-12}$'den küçüktür. Demek ki $N = 27$'dir.
3. $a = \log \frac{11}{9} = .2007$'dir ve her yeni düğüm hatayı $\frac{11}{9} = 1.22$'ye böler.
:::

::: answer chk:nyst-logarithm
1. $m \le 8$ için, çünkü $\cos 8s$, $\mathcal{T}_8$ uzayındadır. $\sin 8s$'nin düğümlerdeki bütün değerleri 0'dır, dolayısıyla kural 0 verir. Kesin değer $-\frac{2\pi}{8} \sin 8t$'dir ve bu da bir düğümde 0'dır. Düğümlerin arasında kural bu fonksiyon için yanlıştır.
2. 1 kapasitesi için $S_0 \psi = 0$ denkleminin bir $\psi \ne 0$ çözümü vardır. O zaman @thm:nyst-log-convergence teoreminin ispatındaki $I - H$ birebir değildir. Matrisler tekildir ya da terslerinin normları büyüktür.
3. İlk adım $10^{-4}$, sonuncusu $1 - .9^4 = .344$'tür.
:::

::: answer chk:nyst-close
1. $d = .01$ ile önerme $N \ge 100 \log(1 + 10^{10})$, yani $N = 2303$ verir. $|z| = .999$'da $N = 23\,026$'dır. Düğüm sayısı $\frac1d$ ile orantılıdır.
2. $S_{100}(.999) = \frac{1}{1 - .999^{100}} = 10.5$'tir. Öteki nokta için $z^{100} = -.999^{100}$'dür, dolayısıyla değer $\frac{1}{1 + .999^{100}} = .525$'tir. İntegralin kesin değeri iki noktada da 1'dir.
3. Sınır $M \cdot 2^{-p}$'dir. $p \ge 20$ için $10^{-6} M$'den küçüktür ve bu 21 terim demektir.
:::

::: answer chk:nyst-multipole
1. $Q = 0$, $a_1 = -\big( \frac12 + \frac12 \big) = -1$, $a_2 = -\frac12 \big( \frac14 - \frac14 \big) = 0$ ve $a_3 = -\frac13 \big( \frac18 + \frac18 \big) = -\frac{1}{12}$'dir.
2. İkisi için de 12'dir. 2. düzeyde 16 kare vardır, ebeveynlerinin hepsi birbirine yakındır ve 4 kare köşedekine yakındır. 3. düzeyde köşedeki ebeveynin, 16 çocuğu olan 4 yakın karesi vardır ve bu çocukların 4'ü yakındır.
3. Bu düzeylerde bütün kareler birbirine yakındır. Uzak kare çifti yoktur.
4. @eq:nyst-fast-error içindeki birinci sınır $p = 20$'den başlayarak $10^{-6} A$'dan küçüktür. Basit $A c^{-p}$ sınırı $p = 23$ ister.
:::

::: answer chk:nyst-projection
1. @ex:nyst-strip örneğinin serisi $-\frac{1}{4\pi} \sum_m 3^{-|m|} e^{im(t + \tau)}$ çekirdeğini verir. $\int_0^{2\pi} e^{im\tau} \sin m\tau \, d\tau = i\pi$ ve $\int_0^{2\pi} e^{im\tau} \cos m\tau \, d\tau = \pi$ olduğundan bu, $m \ge 1$ için $2K \cos mt = -3^{-m} \cos mt$ ve $2K \sin mt = 3^{-m} \sin mt$ verir. Ayrıca $2K 1 = -1$'dir.
2. $Kv = \ell(v) w$ için $K^2 = \ell(w) K$'dir. $\mu = \ell(w) \ne 1$ ile $p(z) = \frac{z (z - \mu)}{1 - \mu}$ polinomu için $p(1) = 1$ ve $p(K) = 0$'dır. Demek ki iki adım yeterlidir.
3. $\frac12 I$ operatörü kompakt değildir. @eq:nyst-projection denklemi $u_n - \frac12 P_n u_n = P_n g$'dir, dolayısıyla $u_n = 2P_n g \to 2g = u$'dur. Yöntem yakınsar. Varsayım yeterlidir, gerekli değildir.
:::

## Alıştırmalar

::: solution exr:nyst-two-nodes
1. $A$'nın elemanları $\frac12 \cdot \frac12 e^{x_i x_j}$, yani $\frac14, \frac14, \frac14, \frac e4$'tür. Sağ taraflar $g(0) = 1 - \frac{e - 1}{2}$ ve $g(1) = e - \frac{e^2 - 1}{4}$'tür. Sistem şudur:
$$ \begin{pmatrix} \frac34 & -\frac14 \\ -\frac14 & 1 - \frac e4 \end{pmatrix} \begin{pmatrix} z_0 \\ z_1 \end{pmatrix} = \begin{pmatrix} .140859 \\ 1.121018 \end{pmatrix} . $$
Determinant $\frac34 - \frac{3e}{16} - \frac1{16} = .177822$'dir. Cramer kuralı $z_0 = 1.829861$ ve $z_1 = 4.926147$ verir.
2. Hatalar 0'da $.83$, 1'de $2.21$'dir. Formül $u_1(\frac12) = g(\frac12) + \frac14 \big( z_0 + e^{1/2} z_1 \big) = 2.976$ verir ve $e^{1/2} = 1.649$'dur. Tek adım fazlasıyla kabadır. @ex:nyst-bound gereğince teorem bu kural için hiçbir şey söylemez, çünkü $\delta_1 = 1.012$'dir.
:::

::: solution exr:nyst-degenerate
1. $(K_n u)(x) = \sum_j w_j \sum_i a_i(x) b_i(x_j) u(x_j) = \sum_i Q_n(b_i u) \, a_i(x)$'tir. $M = \big( Q_n(b_i a_j) \big)$ olsun. $u - K_n u = g$ ise $u = g + \sum_j c_j a_j$ olduğundan $c_i = Q_n(b_i u)$ sayıları $c_i - \sum_j Q_n(b_i a_j) c_j = Q_n(b_i g)$ sistemini sağlar. Tersine, $c$ bu sistemi çözerse $u = g + \sum_j c_j a_j$ için $Q_n(b_i u) = c_i$'dir ve bu fonksiyon denklemi çözer. Demek ki tersinir bir $I - M$ matrisi $I - K_n$'yi birebir örten yapar.

   $I - M$ tersinir değilse $c \ne 0$, $c = Mc$ eşitliğini sağlasın ve $u = \sum_j c_j a_j$ olsun. O zaman $Q_n(b_i u) = c_i$'dir. Demek ki $u \ne 0$ ve $K_n u = \sum_i c_i a_i = u$'dur ve $I - K_n$ birebir değildir.
2. $K$ için aynı hesap, $Q_n$ yerine $Q$ integraliyle geçerlidir. Varsayım gereğince iki sistemin $M$ matrisi ve sağ tarafı aynıdır. $I - M$ matrisi tersinirdir, çünkü madde 1'in ispatı, $Q$ ile ve $I - K$'nin birebir örten olmasıyla, bunu verir. Demek ki $c_i$ sayıları eşittir ve $u_n = g + \sum_j c_j a_j = u$'dur.
3. $u = \alpha + \beta x$ koyun. O zaman $Ku = \int_0^1 u \, dy + x \int_0^1 y u \, dy = \alpha + \frac\beta2 + x \big( \frac\alpha2 + \frac\beta3 \big)$'tür. $u - Ku = 1$ denklemi $-\frac\beta2 = 1$ ve $\beta = \frac\alpha2 + \frac\beta3$ verir. Demek ki $\beta = -2$, $\alpha = -\frac83$ ve $u = -\frac83 - 2x$'tir. $b_i a_j$ fonksiyonları $1$, $y$ ve $y^2$'dir. İki düğümlü Gauss kuralı 3'e kadar dereceler için kesindir, dolayısıyla $u$'yu kesin olarak verir. Yamuk kuralı $y^2$ için kesin değildir ve $n$ adımla $-\frac83 + \frac{2}{3n^2} - 2x$ verir.
:::

::: solution exr:nyst-three-charges
1. $Q = 4$'tür. $a_1 = -\big( 1 - \frac i2 - \frac32 \big) = \frac{1 + i}{2}$, $a_2 = -\frac12 \big( \frac12 + \frac14 + \frac34 \big) = -\frac34$ ve $a_3 = -\frac13 \big( \frac14 + \frac i8 - \frac38 \big) = \frac{1 - i}{24}$'tür.
2. Doğrudan toplam $2 \log 3.5 - \log |4 - \frac i2| + 3 \log 4.5 = 5.62371$'dir. Açılım $\operatorname{Re} \big( 4 \log 4 + \frac{a_1}{4} + \frac{a_2}{16} + \frac{a_3}{64} \big) = 5.62395$ verir. Fark $2.4 \cdot 10^{-4}$'tür. Teoremde $R = \frac12$, $c = 8$ ve $A = 6$'dır ve sınır $\frac{6}{4 \cdot 7} \cdot 8^{-3} = 4.2 \cdot 10^{-4}$'tür.
:::

::: solution exr:nyst-cosines
1. $\omega = e^{2\pi i k / N}$ olsun. $0 < k < N$ için $\omega \ne 1$ ve $\omega^N = 1$'dir. Demek ki $\sum_{j=0}^{N-1} e^{ik t_j} = \sum_j \omega^j = \frac{\omega^N - 1}{\omega - 1} = 0$'dır. Gerçek ve sanal kısım, $\cos kt$ ve $\sin kt$ için kuralın değerini verir; integraller de 0'dır. $k = 0$ için kuralın 1 için değeri ve 1'in integrali $2\pi$'dir.
2. Bütün düğümlerde $\cos Nt_j = 1$ ve $\sin Nt_j = 0$'dır. Demek ki kural $\cos Nt$ için $2\pi$ verir, integral ise 0'dır. $\sin Nt$ için kesin değer olan 0'ı verir.
3. $s_1, \dots, s_N$ düğümler olsun. $f(t) = \prod_{j=1}^N \big( 1 - \cos(t - s_j) \big)$ fonksiyonu $N$. dereceden bir trigonometrik polinomdur. Bütün düğümlerde 0'dır, dolayısıyla bu düğümleri kullanan her kural 0 verir. Ama $f \ge 0$ süreklidir ve yalnızca düğümlerde 0'dır, dolayısıyla integrali pozitiftir.
:::

::: solution exr:nyst-positive
1. Çekirdek ve ağırlıklar negatif olmadığından, $\lVert u \rVert \le 1$ için $|(K_n u - Ku)(x)| \le (K_n 1)(x) + (K1)(x)$'tir. Bu, “$\le$” verir. $x_0$, sağ tarafın $m$ maksimumunu aldığı bir nokta olsun. $\delta > 0$ için $u$, düğümlerde 1, düğümlerin çevresindeki, toplam uzunluğu $\delta$ olan aralıkların dışında $-1$ ve arada doğrusal olan sürekli fonksiyon olsun. O zaman $(K_n u)(x_0) = (K_n 1)(x_0)$ ve $(Ku)(x_0) \le -(K1)(x_0) + 2 \delta \max k$'dir. Demek ki $(K_n u - Ku)(x_0) \ge m - 2\delta \max k$'dir ve $\delta$ keyfîdir.
2. $K_n 1$ ve $K1$ fonksiyonlarının ikisi de $x$ ile artar, dolayısıyla maksimum $x = 1$'dedir. Orada $K1 = \frac{e - 1}{2} = .8591$ ve $K_n 1 = \frac12 \big( \frac14 + \frac12 e^{1/2} + \frac14 e \big) = .8770$'dir. Toplam $1.7361$'dir, tabloda ise $1.74$ vardır.
3. @prop:nyst-collective gereğince düzgün olarak $K_n 1 \to K1$'dir. Demek ki $\lVert K_n - K \rVert \to 2 \max K1 = 2 \lVert K \rVert$'dir. Madde 2'de bu limit $e - 1 = 1.7183$'tür. Demek ki uzaklık, @prop:nyst-no-norm önermesindeki sınırın söylediğinin iki katıdır bile.
:::

::: solution exr:nyst-weights-four
1. $n = 2$ için @eq:nyst-log-weights içindeki toplamda yalnızca $m = 1$ terimi vardır, dolayısıyla $t_j = \frac{\pi j}{2}$ ile $R_j(0) = -\pi \cos t_j - \frac\pi4 \cos 2t_j$'dir. Bu, $-\frac{5\pi}{4}$, $\frac\pi4$, $\frac{3\pi}{4}$ ve $\frac\pi4$ verir.
2. $\cos s$'nin düğümlerdeki değerleri 1, 0, $-1$, 0'dır. Kural $-\frac{5\pi}{4} - \frac{3\pi}{4} = -2\pi$ verir. $m = \pm 1$ ile @eq:nyst-log-modes gereğince integral $-2\pi \cos 0 = -2\pi$'dir. Kural, $\cos s \in \mathcal{T}_2$ olduğundan olması gerektiği gibi, kesindir.
3. $\cos 2s$'nin değerleri 1, $-1$, 1, $-1$'dir ve kural $-\frac{5\pi}{4} - \frac\pi4 + \frac{3\pi}{4} - \frac\pi4 = -\pi$ verir. Bu kesindir, çünkü $\cos 2s$ de $\mathcal{T}_2$'dedir. Düğümlerde $\cos 3s = \cos s$'dir, dolayısıyla kural yine $-2\pi$ verir. İntegral $-\frac{2\pi}{3}$'tür ve kural yanlıştır.
:::

::: solution exr:nyst-simpson
1. Uzunluğu $\frac h2$ olan $2n$ adımlı yamuk kuralının ağırlıkları iç düğümlerde $\frac h2$, uçlarda $\frac h4$'tür. $n$ adımlı kuralın ağırlıkları, iki düğümde bir, $h$ ve $\frac h2$'dir. Demek ki $\frac13 (4T_{2n} - T_n)$'nin ağırlıkları yeni düğümlerde $\frac{2h}{3}$, eski iç düğümlerde $\frac{2h}{3} - \frac h3 = \frac h3$ ve uçlarda $\frac h3 - \frac h6 = \frac h6$'dır. Bu, ağırlıkları $\frac{h/2}{3} (1, 4, 2, 4, \dots, 4, 1)$ olan, $\frac h2$ adımlı Simpson kuralıdır. Operatörler kurala doğrusal olarak bağlıdır.
2. Bu çekirdek için her $K_n u$, $x$'in bir katıdır. Demek ki çözüm, $c - c \, q = 1$ olan $cx$'tir; burada $q$, kuralın $y^2$ için değeridir. Tek adımlı yamuk kuralı için $q = \frac12$ ve $c = 2$'dir. İki adım için $q = \frac12 \cdot \frac14 + \frac14 = \frac38$ ve $c = \frac85$'tir. Demek ki $\frac13 (4u_2 - u_1) = \frac{22}{15} x$'tir. Simpson kuralı için $q = \frac13$'tür ve kural kesin çözüm olan $c = \frac32$'yi verir. İki fonksiyon farklıdır.
3. Çözüm operatöre $I - K_n$'nin tersi yoluyla bağlıdır ve bu, doğrusal değildir. @exr:nyst-richardson ve @thm:nyst-rates teoreminin 2. maddesi gereğince iki fonksiyonun da $u$'dan farkı $O(h^4)$'tür. Demek ki aralarındaki fark $O(h^4)$'tür, ama 0 olması gerekmez. @sec:nyst-opening kısmının denkleminde 4 ve 8 adım için hatalar, $\frac13 (4u_8 - u_4)$ için $5.6 \cdot 10^{-4}$, 8 adımlı Simpson kuralı için $6.9 \cdot 10^{-5}$'tir.
:::

::: solution exr:nyst-abs-sine
1. $\omega = \frac{2\pi}{N}$ olsun. $N$ çift sayı ise bir periyot üzerindeki toplam, $[0, \pi)$'deki düğümler üzerindeki toplamın iki katıdır. $M\omega = \pi$ için $\sum_{j=0}^{M-1} \sin j\omega = \cot \frac\omega2$ ile $T_N |\sin t| = \frac{2\pi}{N} \cdot 2 \cot \frac\pi N$ elde ederiz. (Formülü ispatlamak için toplamı $2 \sin \frac\omega2$ ile çarpın: terimler kosinüslerin farklarıdır ve $2 \cos \frac\omega2$ kalır.) $N$ tek sayı ise $|\sin t|$ fonksiyonunun $\pi$ periyodunu kullanırız. $2j$ sayıları $N$ modülündeki bütün kalanlardan geçer, dolayısıyla $|\sin \frac{2\pi j}{N}|$ değerleri, başka bir sırada, $0 \le j < N$ olan $\sin \frac{\pi j}{N}$ değerleridir. Toplamları $\cot \frac{\pi}{2N}$'dir.
2. $x \cot x = 1 - \frac{x^2}{3} + O(x^4)$'ten, $N$ çift sayı olduğunda $4 \cdot \frac\pi N \cot \frac\pi N = 4 - \frac{4\pi^2}{3N^2} + O(N^{-4})$, $N$ tek sayı olduğunda $4 \cdot \frac{\pi}{2N} \cot \frac{\pi}{2N} = 4 - \frac{\pi^2}{3N^2} + O(N^{-4})$ değerini elde ederiz. $|\sin t|$'nin Fourier serisi yalnızca frekansı çift sayı olan terimler içerir. @eq:nyst-aliasing içinde, $N$ ve $l$ tek sayı olduğunda $c_{lN}$ terimi 0'dır. Kalan terimler $2N$'nin terimleridir. Örneğin hatalar $N = 8$ için $-.208$, $N = 16$ için $-.0515$ ve $N = 9$ için $-.0407$'dir.
3. $|\sin t|$'nin türevi 0'da ve $\pi$'de sıçrar. Demek ki Fourier katsayıları yalnızca $m^{-2}$ gibi azalır ve @thm:nyst-periodic teoreminin 1. maddesi uygulanamaz. $[0, \pi]$ üzerinde ve $[\pi, 2\pi]$ üzerinde fonksiyon bir tam fonksiyona eşittir. Bu yüzden iki aralığın her birinde $\frac N2$ düğümlü bir Gauss kuralı kullanırız. Onun hatası, @eq:nyst-gauss-error gereğince, her geometrik diziden daha hızlı azalır.
:::

::: solution exr:nyst-shift
1. $s_j = z_j - z_0$ ile $z_j = z_0 + s_j$'dir. Demek ki $b_1 = -\sum_j q_j (z_0 + s_j) = -Qz_0 + a_1$'dir ve
$$ b_2 = -\frac12 \sum_j q_j (z_0^2 + 2z_0 s_j + s_j^2) = -\frac{Q z_0^2}{2} + z_0 a_1 + a_2 . $$
Bunlar @eq:nyst-shift eşitliğinin $l = 1$ ve $l = 2$ durumlarıdır.
2. Madde 1 gereğince $z_0$ merkezi için katsayı $a_1 = b_1 + Qz_0$'dır. Bu, ancak ve ancak $Q = 0$ ise bütün $z_0$'lar için aynıdır. O zaman dipol terimi bulutun bir özelliğidir.
3. $a_1 = b_1 + Qz_0 = 0$, yüklerin merkezi olan $z_0 = -\frac{b_1}{Q} = \frac1Q \sum_j q_j z_j$ için doğrudur. Üç yük için bu $-\frac{1 + i}{8}$'dir. $z = 4$'te bu $4 \log |4 + \frac{1+i}{8}| = 5.6701$ verir, doğrudan toplam ise $5.6237$'dir. 0 merkeziyle logaritma $5.5452$ verir. $z = 40$'ta hatalar $4.7 \cdot 10^{-4}$ ve $1.2 \cdot 10^{-2}$'dir. Yüklerin merkeziyle hata $O(|z|^{-2})$'dir, başka bir merkezle yalnızca $O(|z|^{-1})$'dir.
:::

::: solution exr:nyst-far-lists
1. Uzak listede, ebeveynin yakın karelerinin, karenin kendi yakın kareleri dışındaki çocukları vardır. Düzeyinin köşesindeki, kenarındaki ya da içindeki bir karenin 4, 6 ya da 9 yakın karesi vardır. Demek ki köşedeki bir ebeveynin yakın karelerinin $4 \cdot 4 = 16$ çocuğu, kenardaki bir ebeveyninkilerin 24, içteki bir ebeveyninkilerin 36 çocuğu vardır.

   - Köşedeki ebeveyn: bir çocuk köşededir, ikisi kenardadır ve biri içtedir. Sayılar $16 - 4 = 12$, $16 - 6 = 10$ (iki kez) ve $16 - 9 = 7$'dir.
   - Kenardaki ebeveyn: iki çocuk kenardadır ve sayıları $24 - 6 = 18$'dir, ikisininki $24 - 9 = 15$'tir.
   - İçteki ebeveyn: dört çocuğun da sayısı $36 - 9 = 27$'dir.

   Demek ki sayı, ancak ve ancak ebeveynin sekiz komşusu da varsa 27'dir.
2. Köşelerde, her birinin $12 + 10 + 10 + 7 = 39$ elemanı olan 4 ebeveyn, kenarlarda $2 \cdot 18 + 2 \cdot 15 = 66$ elemanlı $4(m - 2)$ ebeveyn ve içte 108 elemanlı $(m - 2)^2$ ebeveyn vardır. Toplam şudur:
$$ 156 + 264 (m - 2) + 108 (m - 2)^2 = 108 m^2 - 168 m + 60 = 12 (m - 1)(9m - 5) . $$
3. $l = 2, 3, 4, 5$ için sayılar 156, 1116, 5628 ve 25 020'dir. $L$'ye kadar toplamlar 156, 1272, 6900 ve 31 920'dir. Bunlar tablodaki ötelemelerdir.
:::

::: solution exr:nyst-step-collocation
1. $y_i = \hat u_m(ih) = 1 + h \sum_{j \le i} c_j$ olsun; demek ki $y_0 = 1$'dir. $i$ aralığının orta noktasında denklem $c_i = 1 + h \sum_{j < i} c_j + \frac h2 c_i = y_{i-1} + \frac h2 c_i$'dir. Demek ki $c_i = \frac{y_{i-1}}{1 - h/2}$ ve $y_i = y_{i-1} + hc_i = \rho \, y_{i-1}$'dir. Tümevarımla $y_i = \rho^i$'dir.
2. Logaritmanın serisi $\log \rho = 2 \sum_{k \ge 0} \frac{(h/2)^{2k+1}}{2k + 1}$ verir. İlk terim $h$'dir. $h \le 1$ için ötekiler pozitiftir ve en çok $\frac23 \big( \frac h2 \big)^3 \frac{1}{1 - h^2/4} \le \frac{h^3}{12} \cdot \frac43 = \frac{h^3}{9}$'dur. $t = ih \le 1$ ile $1 \le \rho^i e^{-t} \le e^{h^2 t / 9}$ elde ederiz. Demek ki uçlardaki hata en çok $e \, (e^{h^2/9} - 1) = O(h^2)$'dir.

   $t = (i - \frac12)h$ bir orta nokta olsun. O zaman $\log(c_i e^{-t}) = (i - 1)(\log \rho - h) - \frac h2 - \log \big( 1 - \frac h2 \big)$'dir. İlk terim 0 ile $\frac{h^2}{9}$ arasındadır. Kalan $\sum_{k \ge 2} \frac1k \big( \frac h2 \big)^k$'dir; bu, 0 ile $\frac{h^2}{8} \cdot \frac{1}{1 - h/2} \le \frac{h^2}{4}$ arasındadır. Demek ki $0 \le c_i - e^t \le e \, (e^{13 h^2 / 36} - 1) = O(h^2)$'dir.
3. Serinin sonraki terimleri $\log \rho - h = \frac{h^3}{12} + O(h^5)$ ve $-\frac h2 - \log(1 - \frac h2) = \frac{h^2}{8} + O(h^3)$'tür. Demek ki $t = 1$ yakınında hata, $O(h^3)$ dışında, uçlarda $\hat u_m$ için $\frac{e}{12} h^2 = .2265 \, h^2$, orta noktalarda $u_m$ için $e \big( \frac1{12} + \frac18 \big) h^2 = \frac{5e}{24} h^2 = .566 \, h^2$'dir. $m = 64$ için bunlar $5.53 \cdot 10^{-5}$ ve $1.38 \cdot 10^{-4}$'tür, program ise $5.53 \cdot 10^{-5}$ ve $1.37 \cdot 10^{-4}$ verir.
:::

::: solution exr:nyst-subtract
1. $D_N \varphi$, $x$'teki düz toplam olsun. Bu, $\varphi$'ye göre doğrusaldır ve $D_N 1 = -1 + e_N$'dir. Demek ki $\hat u_N = -\varphi(\zeta_0) + D_N \varphi - \varphi(\zeta_0) D_N 1 = u_N - \varphi(\zeta_0) \, e_N$'dir.
2. @eq:nyst-double-cauchy ve @eq:nyst-close-sum gereğince $D_N 1 = -\operatorname{Re} \frac{1}{1 - z^N}$'dir. 1 ekler ve $e_N = \operatorname{Re} \big( 1 - \frac{1}{1 - z^N} \big) = -\operatorname{Re} \frac{z^N}{1 - z^N}$ elde ederiz.
3. Çember üzerinde $\cos t = \frac12 (\zeta + \zeta^{-1})$'dir. @prop:nyst-close-example önermesinin ispatındaki gibi, geometrik seri $|z| < 1$ için şunu verir:
$$ \frac1N \sum_j \frac{\zeta_j}{\zeta_j - z} \, \zeta_j = \frac{z}{1 - z^N} , \qquad \frac1N \sum_j \frac{\zeta_j}{\zeta_j - z} \, \zeta_j^{-1} = \frac{z^{N-1}}{1 - z^N} . $$
$\varphi$'nin kesin Cauchy integrali $\frac z2$'dir. Demek ki $z = x$'teki hatalar şunlardır:
$$ u_N - u = -\frac{x^{N+1} + x^{N-1}}{2 (1 - x^N)} , \qquad \hat u_N - u = u_N - u + \frac{x^N}{1 - x^N} = -\frac{x^{N-1} (1 - x)^2}{2 (1 - x^N)} . $$
Çıkarma, hatayı $\frac{(1 - x)^2}{1 + x^2}$ ile çarpar. Bu, $N$'ye bağlı değildir. $x = .9$ için çarpan $.0055$'tir. $N = 32$ ile hatalar $-.0358$ ve $-.000198$'dir. $x^N$ hızı aynı kalır.
:::

::: solution exr:nyst-richardson
1. @eq:nyst-expansion gereğince maksimum normunda $u_n = u + h^2 v + O(h^4)$ ve $u_{2n} = u + \frac{h^2}{4} v + O(h^4)$'tür. $\frac13 (4u_{2n} - u_n)$'de $h^2$'li terimler birbirini götürür.
2. $u_{2n} - u_n = -\frac34 h^2 v + O(h^4)$'tür, dolayısıyla $\frac13 (u_{2n} - u_n) = -\frac{h^2}{4} v + O(h^4) = u - u_{2n} + O(h^4)$'tür.
3. @thm:nyst-rates teoreminin ispatındaki gibi $u$'nun altı sürekli türevi vardır. $y \mapsto k(x, y) u(y)$ fonksiyonları için Euler-Maclaurin formülü şunu verir:
$$ K_n u - Ku = h^2 w_1 + h^4 w_2 + O(h^6) , \qquad w_i(x) = \beta_i \Big[ \frac{\partial^{2i-1}}{\partial y^{2i-1}} \big( k(x, y) u(y) \big) \Big]_{y=a}^{y=b} , $$
burada $\beta_1 = \frac1{12}$ ve $\beta_2 = -\frac{1}{720}$'dir. $k$'nin, toplam mertebesi 6'ya kadar olan sürekli kısmi türevleri varsa $w_1$'in beş, $w_2$'nin üç sürekli türevi vardır. @eq:nyst-error-equation gereğince $u_n - u = (I - K_n)^{-1} (h^2 w_1 + h^4 w_2) + O(h^6)$'dır.

   $v_1 = (I - K)^{-1} w_1$ olsun. Beş sürekli türevi vardır. Yine @eq:nyst-error-equation gereğince
$$ (I - K_n)^{-1} w_1 = v_1 + (I - K_n)^{-1} (K_n v_1 - Kv_1) , \qquad K_n v_1 - Kv_1 = h^2 w' + O(h^4) , $$
burada $w'$, $w_1$'in $k(x, y) u(y)$'ye ait olduğu biçimde, $k(x, y) v_1(y)$'ye ait olan fonksiyondur. $w'$ ve $w_2$ fonksiyonlarının iki sürekli türevi vardır. Demek ki @thm:nyst-rates teoreminin 1. maddesi, $v_2 = (I - K)^{-1} (w' + w_2)$ ile, $(I - K_n)^{-1} (w' + w_2) = v_2 + O(h^2)$ verir. Birlikte $u_n = u + h^2 v_1 + h^4 v_2 + O(h^6)$'dır.

   Bundan $r_n = u + \frac13 \big( \frac{4}{16} - 1 \big) h^4 v_2 + O(h^6) = u - \frac{h^4}{4} v_2 + O(h^6)$ çıkar. Demek ki $\frac{1}{15} (16 r_{2n} - r_n) = u + O(h^6)$'dır.
4. Tabloda $[0, 1]$'in 201 noktasındaki en büyük hatalar vardır. İkinci sütun, üçüncü sütundaki hata için $\max \frac13 |u_{2n} - u_n|$ kestirimidir.

| $n$ | kestirim | $u_{2n}$'nin hatası | $r_n$'nin hatası | $\frac{1}{15}(16 r_{2n} - r_n)$'nin hatası |
| --- | --- | --- | --- | --- |
| 2 | $.0913$ | $.0814$ | $9.9 \cdot 10^{-3}$ | $6.3 \cdot 10^{-5}$ |
| 4 | $.0205$ | $.0199$ | $5.6 \cdot 10^{-4}$ | $8.8 \cdot 10^{-7}$ |
| 8 | $.00499$ | $.00495$ | $3.4 \cdot 10^{-5}$ | $1.3 \cdot 10^{-8}$ |
| 16 | $.00124$ | $.00124$ | $2.1 \cdot 10^{-6}$ | $2.1 \cdot 10^{-10}$ |

Son satırda, son iki sütunun hataları $2^4$ ve $2^6$'nın söylediği gibi $16.1$ ve $64.4$ çarpanlarıyla azalır.
:::

::: solution exr:nyst-graded
1. $[0, t_1]$ üzerinde $\Pi_m u$'nun bütün değerleri $u(0)$ ile $u(t_1)$ arasındadır. Demek ki $|\Pi_m u - u| \le |u(t_1) - u(0)| + |u(t) - u(0)| \le 2C t_1^\beta = 2C m^{-r\beta}$'dır. (Karmaşık $u$ için değerler bir doğru parçası üzerindedir ve aynı sınır geçerlidir.)
2. $[t_{i-1}, t_i]$ üzerinde doğrusal interpolasyonun hatası, $h_i = t_i - t_{i-1}$ ile, en çok $\frac{h_i^2}{8} \max |u''|$'dir. Ortalama değer teoremi gereğince $h_i \le \frac rm \big( \frac im \big)^{r-1}$'dir. $i \ge 2$ için $\frac{i-1}{i} \ge \frac12$'dir, dolayısıyla $t_{i-1} \ge 2^{-r} t_i$ ve $|u''| \le C t_{i-1}^{\beta - 2} \le C \, 2^{r(2 - \beta)} \big( \frac im \big)^{r(\beta - 2)}$'dir. Üç sınırın çarpımı $C' m^{-2} \big( \frac im \big)^{2(r-1) + r(\beta - 2)}$'dir ve üs $r\beta - 2$'dir.
3. $r\beta \ge 2$ ise $\big( \frac im \big)^{r\beta - 2} \le 1$ ve $m^{-r\beta} \le m^{-2}$'dir. $r\beta < 2$ ise $m^{-2} \big( \frac im \big)^{r\beta - 2} = i^{r\beta - 2} m^{-r\beta} \le m^{-r\beta}$'dır.
4. $u' = u - \frac{1}{\sqrt{\pi t}}$'dir, dolayısıyla $u'' = u' + \frac{1}{2\sqrt\pi} t^{-3/2} = u - \frac{1}{\sqrt{\pi t}} + \frac{1}{2\sqrt\pi} t^{-3/2}$'dir. $0 < t \le 1$ için $u$ fonksiyonu $(0, 1]$'dedir: pozitiftir, $u(0) = 1$'dir ve $\operatorname{erfc} x < \frac{e^{-x^2}}{x \sqrt\pi}$ sınırı gereğince $u'< 0$'dır. Demek ki $|u''| \le \big( 1 + \frac{1}{\sqrt\pi} + \frac{1}{2\sqrt\pi} \big) t^{-3/2} \le 2 t^{-3/2}$ ve $|u(t) - 1| \le \int_0^t \frac{ds}{\sqrt{\pi s}} = 2 \sqrt{t / \pi}$'dir. Varsayımlar $\beta = \frac12$ ve $C = 2$ ile sağlanır.

   @ex:nyst-graded örneğinde $h(t, s)$ sabittir. Demek ki @prop:nyst-product-integration, $u_m$'nin hatasını bir sabit çarpı $\lVert \Pi_m u - u \rVert$ ile sınırlar. Bu, $r = 4$ için $O(m^{-2})$, $r = 2$ için $O(m^{-1})$ ve $r = 1$ için $O(m^{-1/2})$'dir. Bir program şu interpolasyon hatalarını bulur:

| $m$ | 10 | 20 | 40 | 80 |
| --- | --- | --- | --- | --- |
| $r = 1$ | $.087$ | $.062$ | $.044$ | $.031$ |
| $r = 2$ | $.028$ | $.014$ | $.0071$ | $.0035$ |
| $r = 4$ | $5.4 \cdot 10^{-3}$ | $1.4 \cdot 10^{-3}$ | $3.5 \cdot 10^{-4}$ | $8.8 \cdot 10^{-5}$ |

Hızlar madde 3 ile uyuşur. @ex:nyst-graded örneğinde $u_m$'nin ağın noktalarındaki değerleri, $r = 1$ ve $r = 2$ için bu sınırdan daha iyidir.
:::

::: solution exr:nyst-bounded-inverses
1. Bu $n$'ler ve her $v$ için $\lVert v \rVert \le C \lVert v - K_n v \rVert$'dir. $n$ sonsuza giderken sağ taraf $C \lVert v - Kv \rVert$'ye yakınsar. Demek ki bütün $v$'ler için $\lVert v \rVert \le C \lVert v - Kv \rVert$'dir ve $I - K$ birebirdir. @lem:nyst-product gereğince $K$ kompakttır. @thm:fred-alternative gereğince $I - K$ birebir örtendir.
2. Normlar sonsuza gitmiyorsa, bir $C$ sayısı ve $\lVert (I - K_n)^{-1} \rVert \le C$ olan sonsuz çoklukta $n$ vardır. Madde 1 gereğince $I - K$ birebir örtendir ve 1 bir özdeğer değildir.
3. $s(x) = \sin \frac{\pi x}{2}$ olsun. $v(x) = \int_0^1 \min(x, y) s(y) \, dy$ fonksiyonu için $v'' = -s$, $v(0) = 0$ ve $v'(1) = 0$'dır. $\frac{4}{\pi^2} s$ fonksiyonunun aynı üç özelliği vardır, dolayısıyla $v = \frac{4}{\pi^2} s$ ve $Ks = s$'dir.

   Kural için $s_i = s(ih)$ ve $v_i = \sum_j w_j \min(ih, jh) s_j$ olsun. O zaman $v_0 = 0$'dır. $0 < i < n$ için $\min(ih, jh)$'nin $i$'ye göre ikinci farkı $i = j$ için $-h$, aksi hâlde 0'dır. Demek ki $v_{i+1} - 2v_i + v_{i-1} = -h w_i s_i = -h^2 s_i$'dir. Aynı biçimde $v_n - v_{n-1} = h w_n s_n = \frac{h^2}{2}$'dir. $\lambda = \frac{h^2}{4 \sin^2 y}$ ile $\lambda s_i$ sayıları aynı denklemleri sağlar, çünkü $s_{i+1} - 2s_i + s_{i-1} = -4 \sin^2 y \, s_i$ ve $s_n - s_{n-1} = 1 - \cos 2y = 2 \sin^2 y$'dir. Demek ki $v_i = \lambda s_i$'dir. $A$ matrisinde $\frac{\pi^2}{4}$ çarpanı vardır ve özdeğeri $\mu_n = \frac{\pi^2 h^2}{16 \sin^2 y} = \big( \frac{y}{\sin y} \big)^2$'dir.

   Bu, 1'den büyüktür. Demek ki $\lVert (I - A)^{-1} \rVert \ge \frac{1}{\mu_n - 1}$'dir. $\big( \frac{y}{\sin y} \big)^2 = 1 + \frac{y^2}{3} + O(y^4)$ olduğundan sınır $\frac{3}{y^2} = \frac{48 n^2}{\pi^2}$ gibi büyür. Bir program şunları bulur:

| $n$ | 4 | 8 | 16 | 32 |
| --- | --- | --- | --- | --- |
| $\frac{1}{\mu_n - 1}$ | 77.2 | 310.7 | 1244 | 4980 |
| maksimum normunda $\lVert (I - A)^{-1} \rVert$ | 97.4 | 394.6 | 1584 | 6339 |
:::

::: solution exr:nyst-eigenvalue
1. $\mathcal{A}(v, s) = 0$ olsun. O zaman $su = -(\mu - K)v$'dir. $u$, $\mu - K$'nin görüntüsünde olmadığından $s = 0$'dır. Demek ki $v = cu$ ve $\ell(v) = c = 0$'dır. Böylece $\mathcal{A}$ birebirdir. $\mathcal{K}(v, s) = \big( \mu^{-1} (Kv - su) , \; s - \mu^{-1} \ell(v) \big)$ ile $\mathcal{A} = \mu (I - \mathcal{K})$'dir. Bu operatör kompakttır, çünkü $K$ kompakttır ve öteki terimler sonlu ranklıdır. @thm:fred-alternative gereğince $\mathcal{A}$ birebir örtendir.
2. Aynı biçimde $\mathcal{A}_n(\mu) = \mu (I - \mathcal{K}_n)$'dir; burada $K$'nin yerini $K_n$ alır. $\mathcal{K}_n$ operatörleri topluca kompakttır ve her noktada $\mathcal{K}$'ye yakınsar. @thm:nyst-anselone gereğince öyle $n_0$ ve $C_0$ vardır ki $n \ge n_0$ için $\mathcal{A}_n(\mu)$ birebir örtendir ve tersinin normu en çok $C_0$'dır. $\mathcal{A}_n(z) - \mathcal{A}_n(\mu)$'nün normu en çok $|z - \mu|$'dür. $r = \frac{1}{2C_0}$ ile Neumann serisi (@prop:cmap-neumann) iddiayı $C = 2C_0$ ile verir.
3. $s_n = 0$ ise $(z - K_n)v_n = 0$ ve $\ell(v_n) = 1$'dir. Demek ki $v_n \ne 0$'dır ve $z$ bir özdeğerdir. Tersine, $v \ne 0$ ile $(z - K_n)v = 0$ olsun. $\ell(v) = 0$ olsaydı $\mathcal{A}_n(z)(v, 0) = 0$ olurdu ve bu olanaksızdır. Demek ki $\ell(v) = 1$ olduğunu varsayabiliriz. O zaman $\mathcal{A}_n(z)(v, 0) = (0, 1)$ ve $s_n = 0$'dır. (Demek ki özuzayın boyutu 1'dir.)

   İkinci iddia için $\mathcal{A}_n(z)(u, \mu - z) = (zu - K_n u + (\mu - z)u , \, 1) = (Ku - K_n u , \, 1)$'i hesaplarız. Bunu $\mathcal{A}_n(z)(v_n, s_n) = (0, 1)$'den çıkarırız:
$$ \mathcal{A}_n(z) \big( v_n - u , \; s_n - (\mu - z) \big) = (K_n u - Ku , \; 0) . $$
Demek ki $|s_n(z) - (\mu - z)|$ ve $\lVert v_n - u \rVert$, $\varepsilon_n = \lVert K_n u - Ku \rVert$ ile, en çok $C \varepsilon_n$'dir.
4. $s_n$ fonksiyonu $|z - \mu| < r$ için holomorftur, çünkü $\mathcal{A}_n(z)$'nin tersi yerel olarak $z$'ye göre bir kuvvet serisidir. $n$, $C\varepsilon_n < r$ olacak kadar büyük olsun ve $C\varepsilon_n < \rho < r$ olsun. $|z - \mu| = \rho$ çemberi üzerinde $|s_n(z) - (\mu - z)| < |\mu - z|$'dir. Rouché teoremi gereğince (@thm:argp-rouche) $s_n$'nin diskteki sıfırlarının sayısı $\mu - z$'ninkilerin sayısına eşittir ve bu birdir. Bu, böyle her $\rho$ için geçerlidir. Demek ki $K_n$'nin $|\mu_n - \mu| < r$ olan tam olarak bir $\mu_n$ özdeğeri vardır ve $|\mu_n - \mu| \le C\varepsilon_n$'dir. $\ell(v_n) = 1$ olan $v_n$ özvektörü $\lVert v_n - u \rVert \le C\varepsilon_n$'yi sağlar.
5. Çekirdek simetriktir, dolayısıyla $u = \sin \frac{\pi x}{2}$, $\mu - K$'nin görüntüsünde değildir, çünkü bu görüntü $u$'ya diktir. @exr:nyst-bounded-inverses alıştırmasının 3. maddesi gereğince $K_n$'nin özdeğeri $\mu_n = \frac{h^2}{4 \sin^2 (\pi h / 4)}$'dir. Demek ki $\mu_n - \mu = \frac{h^2}{12} + O(h^4)$'tür. $n = 4$, 8, 16 ve 32 için program $.410533$, $.406589$, $.405610$ ve $.405366$ verir ve $\mu = .405285$'tir. $y \mapsto \min(x, y) u(y)$ fonksiyonunun $y = x$'te bir kırılması vardır, ama parçalarının her biri pürüzsüzdür. Bir $x$ düğümünde kırılma da bir düğümdedir. Demek ki kuralın hatası $O(h^2)$'dir ve teorem $h$'nin doğru kuvvetini verir.
:::

::: solution exr:nyst-two-discs
Bu çözümde $C$; $\delta$, $N$, $f$ ve $\varepsilon$'a bağlı olmayan bir sayıdır. Her yerde farklı bir sayı olabilir.

1. *Denklem.* $\lambda(x) = \log \frac{|x - c_1|}{|x - c_2|}$ logaritması $\Omega'$'da harmoniktir ve sonsuzda 0'a yakınsar. $D\varphi$ potansiyeli, iki çemberin $D_1 \varphi$ ve $D_2 \varphi$ potansiyellerinin toplamıdır. $\Gamma_1$ üzerinde yalnızca birincisi sıçrar. Demek ki $\Omega'$'dan gelen değerler iki çember üzerinde de $(K + \frac12)\varphi$'dir ve denklem şudur:
$$ \big( K + \tfrac12 \big) \varphi + \int_\Gamma \varphi \, ds + m(\varphi) \lambda = f , \qquad m(\varphi) = \int_{\Gamma_1} \varphi \, ds - \int_{\Gamma_2} \varphi \, ds . $$
Denklem, kompakt bir $K'$ operatörüyle $\varphi - K'\varphi = 2f$ biçimindedir. @thm:fred-alternative gereğince $f = 0$'dan $\varphi = 0$ çıktığını göstermemiz gerekir.

   $f = 0$ olsun. O zaman $u$, $\Omega'$'da sınır değerleri 0 olan sınırlı bir harmonik fonksiyondur. @thm:layr-exterior teoremindeki tekliğin ispatı gereğince $u = 0$'dır. Birinci diskin çevresindeki bir eğriden geçen $u$ akısı 0'dır. $\Gamma$'yı kesmeyen kapalı bir eğriden geçen, bir çift tabaka potansiyelinin akısı 0'dır: çemberin çevresindeki bir eğri için bu, büyük çemberler üzerinde @eq:layr-double-decay eşitsizliğinden çıkar. $\lambda$'nın akısı $2\pi$'dir. Demek ki $m(\varphi) = 0$'dır. $u$'nun sonsuzdaki limiti $\int_\Gamma \varphi \, ds = 0$ verir. Demek ki iki $\int_{\Gamma_i} \varphi \, ds$ integrali de 0'dır ve $\Omega'$'da $D_1 \varphi + D_2 \varphi = 0$'dır.

   Birinci kapalı diskin dışında $w = D_1 \varphi$, ikincinin dışında $w = -D_2 \varphi$ olsun. Ortak parça olan $\Omega'$'da iki tanım uyuşur. Kapalı disklerin ortak noktası olmadığından $w$ bütün düzlemde harmoniktir. Sonsuzda 0'a yakınsar, dolayısıyla büyük diskler üzerinde maksimum ilkesi gereğince (@thm:harm-maximum) $w = 0$'dır. Böylece birinci diskin dışında $D_1 \varphi = 0$'dır. @sec:layr-double gereğince $D_1 \varphi$'nin çember üzerindeki dışarıdan değerleri $\frac12 (\varphi - \overline{\varphi}_1)$'dir; burada $\overline{\varphi}_1$, $\varphi$'nin $\Gamma_1$ üzerindeki ortalamasıdır. Bu ortalama 0'dır, dolayısıyla $\Gamma_1$ üzerinde ve aynı biçimde $\Gamma_2$ üzerinde $\varphi = 0$'dır.
2. *Çekirdekler.* Bir çember üzerinde $K$'nin çekirdeği $-\frac{1}{4\pi}$ sabitidir. Karmaşık sayılar olarak $x = c_1 + e^{it}$ ve $y = c_2 + e^{i\tau}$ olsun ve $\xi(t) = x - c_2 = -(2 + \delta) + e^{it}$ olsun. $y$'deki normal $e^{i\tau}$'dur, dolayısıyla çemberler arasındaki çekirdek şudur:
$$ \frac{1}{2\pi} \operatorname{Re} \frac{e^{i\tau}}{\xi(t) - e^{i\tau}} = \frac{1}{4\pi} \Big( \frac{e^{i\tau}}{\xi(t) - e^{i\tau}} + \frac{e^{-i\tau}}{\xi(-t) - e^{-i\tau}} \Big) . $$
Gerçek $t$ için $|\xi(\pm t)| \ge 1 + \delta$'dır. Sağ taraf $|\operatorname{Im} \tau| < \log(1 + \delta)$ için $\tau$'ya göre holomorftur ve $t = 0$'da bu uzaklıkta bir kutup vardır. Bir sınırımız olsun diye bu genişliğin yarısını alırız:
$$ a = \tfrac12 \log(1 + \delta) \ge \tfrac\delta3 , \qquad q = e^a = \sqrt{1 + \delta} . $$
Gerçek $t$ ve $|\operatorname{Im} \tau| < a$ için paydalar en az $1 + \delta - q = q(q - 1)$, paylar en çok $q$'dur. Gerçek $\tau$ ve $|\operatorname{Im} t| < a$ için $|\xi(\pm t)| \ge 2 + \delta - q$'dur ve paydalar yine en az $1 + \delta - q$'dur. Demek ki çekirdek en çok $\frac{1}{2\pi (q - 1)} \le \frac C\delta$'dır, çünkü $q - 1 = \frac{\delta}{q + 1} \ge .4 \delta$'dır. $\Gamma_1$ üzerinde $\lambda$ fonksiyonu $-\frac12 \big( \operatorname{Log}(-\xi(t)) + \operatorname{Log}(-\xi(-t)) \big)$'dir. Şeritte $-\xi(\pm t)$'nin gerçek kısmı en az $2 + \delta - q \ge 1$'dir, dolayısıyla $\lambda$ orada bir $C$ sınırıyla holomorftur. $\Gamma_2$ çemberi simetri gereğince aynıdır. Demek ki $K'$'nin bütün $\kappa$ çekirdeği, yarı genişliği $a$ olan şeritte her değişkende holomorftur ve öteki değişken gerçek olduğunda $|\kappa| \le \frac C\delta$'dır.
3. *Düğüm sayısı.* @cor:nyst-closed-curve sonucunu izler ve $\delta$'yı takip ederiz. Önce $\lVert \varphi \rVert \le 2 \Lambda F$'dir. $\varphi = 2f + K'\varphi$ denklemi $\varphi$'yi, $|\varphi| \le 2F + \frac{C}{\delta} \cdot 2 \Lambda F \le \frac{C \Lambda F}{\delta}$ ile, şeride genişletir. $\eta = \frac{1}{e^{aN} - 1}$ olsun. Her çember üzerinde @eq:nyst-periodic-bound gereğince
$$ \lVert K'_N \varphi - K'\varphi \rVert \le \frac{C \Lambda F}{\delta^2} \, \eta , \qquad \lVert (K'_N - K') K'_N \rVert \le \frac{C}{\delta^2} \, \eta . $$
İkinci sınır için, kuralın $\tau \mapsto \kappa(t, \tau) \kappa(\tau, s)$ fonksiyonuna uygulandığı @eq:nyst-defect eşitliğini kullanırız. Ayrıca $\lVert K'_N \rVert \le \frac C\delta$'dır. $\frac{C\Lambda}{\delta^2} \eta \le \frac12$ ise @eq:nyst-anselone-inverse $\lVert (I - K'_N)^{-1} \rVert \le 2 \big( 1 + \frac{C\Lambda}{\delta} \big) \le \frac{C\Lambda}{\delta}$ verir ve
$$ \lVert \varphi_N - \varphi \rVert \le \frac{C \Lambda^2 F}{\delta^3} \, \eta . $$
$0 < \varepsilon \le 1$ için, $e^{aN} - 1 \ge \frac{C \Lambda^2}{\delta^3 \varepsilon}$ ise bu en çok $\varepsilon F$'dir ve koşul sağlanır. Demek ki şu yeterlidir:
$$ N \ge \frac3\delta \log \Big( 1 + \frac{C \Lambda^2}{\delta^3 \varepsilon} \Big) . $$
$\Lambda$ en çok $\frac1\delta$'nın bir kuvveti gibi büyüyorsa $N$, $\frac1\delta \log \frac{1}{\delta \varepsilon}$ ile orantılıdır. $\Lambda$ için bir sınır ispatlamadık. Program, $\delta = 1$, $.3$, $.1$ ve $.03$ için ters matrislerin normlarını 4.7, 5.8, 10.6 ve 23.5 olarak bulur.
4. *Program.* Test için bilinen $u = 2 + \frac{x_1 - c_1}{|x - c_1|^2} - \frac{3 x_2}{|x - c_2|^2} + \lambda(x)$ fonksiyonunu alırız; burada paydaki $x_1 - c_1$, $x - c_1$'in birinci koordinatı demektir. Bu, $f$'yi verir ve $\max |\varphi|$ yaklaşık 6'dır. Birinci tabloda $\delta = .1$ için $\varphi$'nin düğümlerdeki en büyük hatası vardır. $\varphi$'nin yerini her çember üzerinde 1024 düğümlü çözüm tutar.

| her çember üzerinde $N$ | 16 | 32 | 64 | 128 | 256 |
| --- | --- | --- | --- | --- | --- |
| $\varphi$'nin hatası, $\delta = .1$ | $2.2$ | $.54$ | $.016$ | $3.1 \cdot 10^{-5}$ | $1.4 \cdot 10^{-10}$ |

128 düğümden 256 düğüme hata $e^{-.0963 N}$ gibi azalır. Şeridin tam genişliği $\log 1.1 = .0953$'tür. $\delta = .01$ için hatalar $N = 256$'ya kadar 2'den büyüktür ve $N = 512$ için $.16$'dır. Bu, madde 3'teki düğüm sayısındaki $\frac1\delta$ çarpanının etkisidir. İkinci tabloda $u$'nun $(0, 2)$'deki hatası vardır.

| $N$ | $\delta = 1$ | $\delta = .3$ | $\delta = .1$ | $\delta = .03$ | $\delta = .01$ |
| --- | --- | --- | --- | --- | --- |
| 16 | $3.3 \cdot 10^{-6}$ | $1.2 \cdot 10^{-4}$ | $2.0 \cdot 10^{-4}$ | $9.8 \cdot 10^{-6}$ | $1.2 \cdot 10^{-4}$ |
| 32 | $4.9 \cdot 10^{-13}$ | $1.7 \cdot 10^{-7}$ | $3.5 \cdot 10^{-6}$ | $1.2 \cdot 10^{-5}$ | $1.7 \cdot 10^{-5}$ |
| 64 | $< 10^{-13}$ | $1.0 \cdot 10^{-11}$ | $2.2 \cdot 10^{-8}$ | $1.2 \cdot 10^{-7}$ | $2.0 \cdot 10^{-7}$ |
| 128 | $< 10^{-13}$ | $< 10^{-13}$ | $8.4 \cdot 10^{-12}$ | $6.2 \cdot 10^{-10}$ | $1.5 \cdot 10^{-9}$ |

$\delta = .01$ ve $N = 128$ için yoğunluk boşluğun yakınında tamamen yanlıştır, $u(0, 2)$'nin ise dokuz doğru basamağı vardır. $\varphi$'nin büyük hataları boşluğun yakınındadır ve uzak bir nokta için integralde orada birbirini götürür. İspatımız bunu açıklamaz. Örnek, yoğunluğun hatasının cevap için her zaman doğru ölçü olmadığını gösterir.

   Küçük bir $\delta$ için eşit adımlar düğümlerin çoğunu boşa harcar. Yoğunluk yalnızca boşluğun yakınında, $\delta$ ile küçülen bir uzunluk boyunca hızlı değişir. @sec:nyst-logarithm kısmındaki gibi, boşluğa doğru kısalan ve her birinde bir Gauss kuralı olan paneller alınır. Her yeni panel öncekinin yarısı uzunluğundaysa panellerin sayısı yalnızca $\log \frac1\delta$ gibi büyür. Bilinmeyen de değiştirilebilir: yükleri iki çemberin ayna noktalarında olan bir toplam, çözümün zor parçasını içerir.
:::

::: solution exr:nyst-fast-ellipse
1. Lemmanın ispatındaki gibi, $|s| \le R$ olmak üzere $z_0 + s$'deki tek bir $q$ yüküne bakarız. Çokkutup açılımının $k > p$ olan terimlerinin türevi $q \sum_{k > p} s^k (z - z_0)^{-k-1}$'dir. $|z - z_0| \ge cR$ olduğundan bu en çok şudur:
$$ |q| \sum_{k > p} \frac{R^k}{(cR)^{k+1}} = \frac{|q| \, c^{-p-1}}{(c - 1) R} . $$
$m(z)$'nin Taylor katsayıları en çok $\frac{|q|}{l (cR)^l}$'dir. Demek ki $l > p$ olan terimlerin türevi en çok şudur:
$$ \sum_{l > p} \frac{|q| \, R^{l-1}}{(cR)^l} = \frac{|q| \, c^{-p}}{(c - 1)R} . $$
İki sınırın toplamı en çok $\frac{2|q| c^{-p}}{(c-1)R}$'dir. Bunu yükler üzerinden toplarız. Yöntemde her yük, yarıçapı en az en küçük karelerin yarıçapı kadar olan bir karede, çokkutuptan yerele en çok bir ötelemeyle etki eder. Üçüncü türden ötelemeler polinomlar için eşitliklerdir, dolayısıyla türevleri korurlar. @thm:nyst-cost teoreminin ispatındaki gibi hataların toplamı en çok $\frac{2A c^{-p}}{(c - 1) R}$'dir. Burada çok değerli bir logaritma yoktur, dolayısıyla yükler karmaşık olabilir.
2. @sec:nyst-multipole kısmının `apply` fonksiyonu çarpımları verir. Test makinemizde $N = 10\,000$, $p = 30$, $10^{-12}$ toleransı ve köşesi $(-2.1, -2.1)$, kenarı $4.2$ olan kareyle bir çalıştırma, her $L$ için GMRES'in 7 adımını gerektirir. $L = 8$ ile her çarpım için $582\,568$ doğrudan çift ve çokkutuptan yerele 6100 öteleme vardır ve bütün çözüm $.57$ saniye sürer. $L = 4$ ile $3.8$ saniye sürer. Hata $(.5, .3)$'te $6 \cdot 10^{-15}$, $(1.9, 0)$'da $4 \cdot 10^{-14}$'tür.
3. Denediğimiz $L$ değerleri için $p = 20$ ile hatalar $(.5, .3)$'te $1 \cdot 10^{-12}$ ile $6 \cdot 10^{-12}$ arasında, $(1.9, 0)$'da $2 \cdot 10^{-11}$ ile $5 \cdot 10^{-11}$ arasındadır. Sınırda $c^{-20} = 5.7 \cdot 10^{-6}$ ve $c^{-30} = 1.4 \cdot 10^{-8}$'dir. Demek ki sınır, 10'un birçok kuvveti kadar fazla büyüktür. Bütün yüklerin karelerinin en kötü köşelerinde bulunduğunu ve bütün hataların işaretlerinin aynı olduğunu varsayar. Bu örnekte 14 doğru basamak için $p = 30$ yeterliydi.
:::

::: solution exr:nyst-lean-unit
$x = 1 - ab$ koyun. O zaman $\lVert x \rVert < 1$'dir ve $1 - x = ab$, Neumann serisi gereğince tersinirdir. Aynı biçimde $ba$ tersinirdir. Birinci olgudan $a \, (b (ab)^{-1}) = 1$, ikincisinden $((ba)^{-1} b) \, a = 1$ çıkar. Bir sol tersi ve bir sağ tersi olan bir eleman tersinirdir.

```lean
import Mathlib.Analysis.Normed.Ring.Units

theorem isUnit_of_two_products {R : Type*} [NormedRing R] [CompleteSpace R]
    {a b : R} (h1 : ‖a * b - 1‖ < 1) (h2 : ‖b * a - 1‖ < 1) : IsUnit a := by
  have hab : IsUnit (a * b) := by
    have h := isUnit_one_sub_of_norm_lt_one (x := 1 - a * b)
      (by rwa [norm_sub_rev])
    rwa [sub_sub_cancel] at h
  have hba : IsUnit (b * a) := by
    have h := isUnit_one_sub_of_norm_lt_one (x := 1 - b * a)
      (by rwa [norm_sub_rev])
    rwa [sub_sub_cancel] at h
  obtain ⟨u, hu⟩ := hab
  obtain ⟨v, hv⟩ := hba
  have hr : a * (b * ↑u⁻¹) = 1 := by
    rw [← mul_assoc, ← hu, Units.mul_inv]
  have hl : (↑v⁻¹ * b) * a = 1 := by
    rw [mul_assoc, ← hv, Units.inv_mul]
  have hc : (↑v⁻¹ * b : R) = b * ↑u⁻¹ := left_inv_eq_right_inv hl hr
  exact ⟨⟨a, b * ↑u⁻¹, hr, hc ▸ hl⟩, rfl⟩
```

Şimdi $a = I - K_n$ ve $b = I + LK_n$ alın. @eq:nyst-left-inverse gereğince $ba - I = -L(K_n - K)K_n$'dir. Öteki çarpım için $L = I + KL$'yi kullanırız; demek ki $LK_n = K_n + KLK_n$'dir ve
$$ ab - I = LK_n - K_n - K_n L K_n = -(K_n - K) L K_n = -(K_n - K) K_n - (K_n - K) K L K_n . $$
@lem:nyst-product gereğince $(K_n - K)K_n$ ve $(K_n - K)K$'nin normları 0'a yakınsar ve $\lVert K_n \rVert$ sınırlıdır. Demek ki büyük $n$ için iki çarpım da $I$'ya yakındır ve bu alıştırmanın ifadesi $I - K_n$'nin tersinir olduğunu ispatlar. @thm:nyst-anselone teoreminin ispatı, ikinci çarpımın yerine Fredholm alternatifini kullanır. O zaman tek $\delta_n < 1$ koşulu yeterlidir ve $(K_n - K)K$ için bir sınıra ihtiyacımız yoktur.
:::
