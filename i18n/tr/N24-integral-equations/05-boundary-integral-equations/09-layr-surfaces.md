---
title: Yüzeyler ve köşeler
source: content/N24-integral-equations/05-boundary-integral-equations/09-layr-surfaces.md
source_hash: "6da16e1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlem resimler ve programlar için iyidir, ama fizik problemlerinin çoğu uzaydadır. Dört denklem orada, başka bir temel çözümle, aynı kalır. Neyin değiştiğini söylüyor ve ispatlıyoruz. İkinci yarıda eğrinin köşeleri olur. Orada denklem hâlâ iyidir, ama $K$ artık kompakt değildir.

## Uzayda bir yüzey

$\Omega \subset \mathbb{R}^3$ sınırlı, açık ve bağlantılı bir küme olsun, $\Gamma$ onun sınırı ve $\Omega'$, $\Omega \cup \Gamma$'nın tümleyeni olsun. $\Omega'$'nın bağlantılı olduğunu ve $\Gamma$'nın bir [$C^2$ sınıfından kapalı yüzey]{.idx} olduğunu varsayarız. Bu, $\Gamma$'nın her noktasının bir $U$ komşuluğu ve $U$ üzerinde $C^2$ sınıfından, $\nabla h \ne 0$ olan gerçek bir $h$ fonksiyonu olması demektir; öyle ki $U$'da
$$ \Omega = \{ h < 0 \} , \qquad \Gamma = \{ h = 0 \} , \qquad \Omega' = \{ h > 0 \} . $$
$n = \nabla h / |\nabla h|$ vektörü, $\Gamma$'nın $\Omega$'dan dışarı bakan birim normalidir. @thm:implicit-function gereğince $\Gamma$, her noktasının yakınında, teğet düzlemin bir parçası üzerinde $C^2$ sınıfından bir fonksiyonun grafiğidir. Alan elemanı için $d\sigma$ yazarız. Temel çözüm ve çift tabakanın çekirdeği şimdi şunlardır:
$$ \Phi(x) = \frac{1}{4\pi |x|} , \qquad \nabla \Phi(x) = - \frac{x}{4\pi |x|^3} , \qquad k(x, y) = \frac{\partial \Phi(x - y)}{\partial n(y)} = \frac{(x - y) \cdot n(y)}{4\pi |x - y|^3} . $$ {#eq:layr-surface-kernel}
Doğrudan bir hesap, $\Phi$'nin $x \ne 0$ için harmonik olduğunu gösterir. $D\varphi$, $S_0\psi$, $K$ ve $K'$'yi, bu $\Phi$ ile ve $ds$ yerine $d\sigma$ ile, @sec:layr-double ve @sec:layr-single kısımlarının formülleriyle tanımlarız. Bir taraftan normal türevler @def:layr-normal-derivative içindeki gibi tanımlanır.

Düzlemde paralel eğrileri ve bunların her biri için Green teoremini kullandık. Uzayda, $\Gamma$'nın yakınında 0 olan pürüzsüz bir çarpan kullanmak daha kısadır. O zaman yalnızca $x = y + s \, n(y)$ değişken değiştirmesi gerekir.

::: lemma lem:layr-surface-tube (Bir yüzeyin komşuluğu) {lean="none: the library has no closed surfaces in space with their area and normal"}
Şu özellikleri olan $C \ge 1$ ve $\varepsilon_0 > 0$ sayıları vardır.

1. $x, y \in \Gamma$ için $|(x - y) \cdot n(y)| \le C |x - y|^2$ ve $|n(x) - n(y)| \le C |x - y|$'dir. $\Gamma$'nın $\rho$ yarıçaplı bir yuvarın içindeki noktalarının alanı en çok $C\rho^2$'dir.
2. $0 < |s| < \varepsilon_0$, $y \in \Gamma$ ve $x = y + s \, n(y)$ olsun. O zaman $y$, $\Gamma$'nın $x$'e en yakın olan tek noktasıdır ve bu uzaklık $|s|$'dir. $s < 0$ için $x \in \Omega$, $s > 0$ için $x \in \Omega'$'dür. $\Gamma$'ya uzaklığı $\varepsilon_0$'dan küçük olan her nokta, tam olarak bir $(y, s)$ çiftiyle, bu biçimdedir.
3. $G$, $\Omega$ üzerinde $C^1$ sınıfından, diverjansı negatif olmayan ya da integrallenebilir bir alan olsun ve $s \to 0$, $s < 0$ iken $\Gamma$ üzerinde düzgün olarak $n(y) \cdot G(y + s \, n(y)) \to g(y)$ olsun. O zaman $\int_\Omega \operatorname{div} G \, dx = \int_\Gamma g \, d\sigma$'dır.
4. $G$, $\Omega'$ üzerinde $C^1$ sınıfından, diverjansı negatif olmayan ya da integrallenebilir ve büyük $|x|$ için $|G(x)| \le A |x|^{-3}$ olan bir alan olsun; ayrıca $s \to 0$, $s > 0$ iken $\Gamma$ üzerinde düzgün olarak $n(y) \cdot G(y + s \, n(y)) \to g(y)$ olsun. O zaman $\int_{\Omega'} \operatorname{div} G \, dx = - \int_\Gamma g \, d\sigma$'dır.
:::

::: proof
*Madde 1.* $\Gamma$ her noktasının yakınında, bir döndürmeden sonra, bir disk üzerinde türevleri sınırlı olan, $C^2$ sınıfından bir $q$ fonksiyonunun grafiğidir. Bu parçaların sonlu sayıda olanı $\Gamma$'yı örter ve öyle bir $\eta > 0$ vardır ki, $\Gamma$'nın aralarındaki uzaklık $\eta$'dan küçük olan iki noktası ortak bir parçanın içindedir. Bir parçada $x = (x', q(x'))$ ve $y = (y', q(y'))$'dür ve $n(y)$, $\pm(-\nabla q(y'), 1)$'in kendi uzunluğuna bölümüdür. Demek ki $|(x - y) \cdot n(y)| \le |q(x') - q(y') - \nabla q(y') \cdot (x' - y')|$'dür ve Taylor formülü bunu $|x' - y'|^2 \le |x - y|^2$'nin bir katıyla sınırlar. $n$ fonksiyonunun $y'$'ye göre türevleri sınırlıdır. Bu ikinci sınırı verir. $|x - y| \ge \eta$ ise iki sınır da $C = \frac2\eta$ ile doğrudur. Bir parçanın, $\rho$ yarıçaplı bir yuvarın içindeki $y$ noktalarının $y'$'leri $\rho$ yarıçaplı bir diskin içindedir ve alan elemanı $dy'$'nün sınırlı bir katıdır.

*Madde 2.* $2|s|C < 1$ olsun. $y' \in \Gamma$ için madde 1 şunu verir:
$$ |x - y'|^2 = |y - y'|^2 + 2s \, n(y) \cdot (y - y') + s^2 \ge s^2 + (1 - 2|s|C) \, |y - y'|^2 . $$
Demek ki $y$ en yakın olan tek noktadır. Onu $x$ belirler ve sonra $x - y = s \, n(y)$ de $s$'yi belirler. $h(y + s \, n(y))$'nin $s$'ye göre $s = 0$'daki türevi $|\nabla h(y)| > 0$'dır. Demek ki küçük $s < 0$ için $y + s \, n(y)$, $\Omega$'nın içindedir. Bu noktaların $-\varepsilon_0 < s < 0$ için oluşturduğu doğru parçası bağlantılıdır ve $\Gamma$ ile kesişmez, dolayısıyla tamamı $\Omega$'nın içindedir. $s > 0$ için aynı yolla $\Omega'$'nın içindedir. Tersine, $y$, $x$ için $\varepsilon_0$'dan küçük bir uzaklıkta bir en yakın nokta olsun. $|x - \cdot|^2$'nin $\Gamma$ boyunca türevleri $y$'de 0'dır, dolayısıyla $x - y$, $n(y)$'nin bir katıdır.

*Değişken değiştirme.* $y = p(w)$, $\Gamma$'nın parçalarından biri, $w \in \mathbb{R}^2$ onun parametresi olsun. $p(w) + s \, n(p(w))$'nin $w_1$, $w_2$ ve $s$'ye göre türevlerinin determinantı, $s$'nin sürekli katsayılı bir polinomudur. $s = 0$'da bu $\pm|\partial_1 p \times \partial_2 p|$'dir, çünkü $n$, $\partial_1 p$ ve $\partial_2 p$'ye ortogonal bir birim vektördür. Demek ki $\varepsilon_0$'ı küçülttükten sonra, @thm:inverse-function gereğince ters fonksiyonun sürekli türevleri vardır. $\Gamma$'nın sonlu sayıda ayrık parçası üzerinde @thm:cvar-change-of-variables gereğince
$$ dx = J(y, s) \, ds \, d\sigma(y) \qquad \text{burada } J(y, s) \to 1 \text{, } y \text{'ye göre düzgün olarak, limit: } s \to 0 . $$
$s(x)$ fonksiyonu $C^1$ sınıfındandır ve $|s(x)|$, $\Gamma$'ya uzaklıktır. Bir uzaklık en çok $|x - x'|$ kadar değişir, dolayısıyla $|\nabla s| \le 1$'dir. $s$'nin $n(y)$ yönündeki türevi 1'dir. Demek ki $x = y + s \, n(y)$'de $\nabla s(x) = n(y)$'dir.

*Madde 3.* $\chi \colon \mathbb{R} \to [0, 1]$ azalmayan ve $C^1$ sınıfından olsun, $(-\infty, \frac12]$ üzerinde $\chi = 0$ ve $[1, \infty)$ üzerinde $\chi = 1$ olsun. $0 < \varepsilon < \varepsilon_0$ için, $\Omega$'nın $\Gamma$'ya uzaklığı $\varepsilon_0$'dan küçük olan noktalarında $\lambda(x) = \chi(-s(x)/\varepsilon)$, $\Omega$'nın öteki noktalarında $\lambda = 1$ olsun. 0 ile sürdürülen $\lambda G$ alanı $\mathbb{R}^3$'te $C^1$ sınıfındandır ve bir yuvarın dışında 0'dır. $\partial_i (\lambda G_i)$'nin $x_i$ üzerinden integrali 0'dır, dolayısıyla $\int \operatorname{div}(\lambda G) \, dx = 0$'dır. $\operatorname{div}(\lambda G) = \lambda \operatorname{div} G + \nabla\lambda \cdot G$ olduğundan şunu elde ederiz:
$$ \int_\Omega \lambda \operatorname{div} G \, dx = \int_\Gamma \int_{-\varepsilon}^{-\varepsilon/2} \frac1\varepsilon \, \chi' \Big( \! - \frac s\varepsilon \Big) \, n(y) \cdot G(y + s \, n(y)) \, J(y, s) \, ds \, d\sigma(y) . $$
$\varepsilon \to 0$ iken sağ taraf $\int_\Gamma g \, d\sigma$'ya yakınsar, çünkü $\frac1\varepsilon \chi'(-\frac s\varepsilon)$'un $s$ üzerinden integrali 1'dir. Sol tarafta $\lambda$ artarak 1'e gider. Demek ki sol taraf, @thm:mct-monotone ya da @thm:mct-dominated gereğince $\int_\Omega \operatorname{div} G \, dx$'e yakınsar.

*Madde 4.* Şimdi $\lambda(x) = \chi(s(x)/\varepsilon) \, \chi(2 - \varepsilon|x|)$'tir; burada birinci çarpan, $\Gamma$'ya uzaklığı en az $\varepsilon_0$ olan noktalarda 1'dir. İkinci çarpan $|x| \le \frac1\varepsilon$ için 1, $|x| \ge \frac{3}{2\varepsilon}$ için 0'dır. Gradyanı en çok $\varepsilon \max \chi'$'dür. Bu gradyanı içeren terim en çok bir sabit çarpı $\varepsilon \cdot \varepsilon^3 \cdot \varepsilon^{-3} = \varepsilon$'dur. Kalanı madde 3'teki gibidir; burada $\nabla\lambda$'nın yönü şimdi $+n$'nin yönüdür.
:::

Madde 1, $\Gamma$'nın $d = 2$ ile @sec:fdet-alternative kısmındaki uzaylardan biri olduğunu söyler. Demek ki @eq:fdet-ball-integral geçerlidir ve bir $C_1$ sabitiyle
$$ \int_{|y - x_0| < \rho} \frac{d\sigma(y)}{|y - x_0|} \le C_1 \rho \qquad \text{şunlar için: } x_0 \in \Gamma , \; \rho > 0 . $$ {#eq:layr-surface-ball}

::: theorem thm:layr-surface (Uzayda dört problem) {lean="none: the library has no layer potentials and no integral equations on a surface"}
$\Gamma$ yukarıdaki gibi $C^2$ sınıfından bir kapalı yüzey olsun ve $\varphi, \psi, f, g \in C(\Gamma)$ olsun.

1. $K$, $K'$ ve $S_0$ operatörleri $C(\Gamma)$ üzerinde kompakttır. $k(x, y)$'nin $y \in \Gamma$ üzerinden integrali $x \in \Omega$ için $-1$, $x \in \Gamma$ için $-\frac12$ ve $x \in \Omega'$ için 0'dır.
2. $S_0\psi$, $\mathbb{R}^3$'te süreklidir ve @eq:layr-double-jump ile @eq:layr-single-jump sıçrama bağıntıları doğrudur.
3. Büyük $|x|$ için $|S_0\psi(x)|$ ve $|D\varphi(x)|$ fonksiyonları en çok $\frac{A}{|x|}$, gradyanları en çok $\frac{A}{|x|^2}$'dir. $\Gamma$ üzerinde $S_0\psi = 0$ ise $\psi = 0$'dır.
4. *İçeride.* $(K - \frac12)\varphi = f$'nin tam olarak bir çözümü vardır ve $D\varphi$ Dirichlet problemini çözer. $(K' + \frac12)\psi = g$'nin ancak ve ancak $\int_\Gamma g \, d\sigma = 0$ ise bir çözümü vardır ve $S_0\psi$ Neumann problemini çözer. $K + \frac12$'nin sıfır uzayı sabitlerden, $K' + \frac12$'nin sıfır uzayı $\int_\Gamma \psi_0 \, d\sigma = 1$ olan bir $\psi_0$ fonksiyonunun katlarından oluşur.
5. *Dışarıda.* $(K' - \frac12)\psi = g$'nin tam olarak bir çözümü vardır. $S_0\psi$, $\Omega'$'da dışarıdan normal türevi $g$ olan ve sonsuzda 0'a yakınsayan tek harmonik fonksiyondur. $z \in \Omega$ olsun. Şu denklemin
$$ \big( K + \tfrac12 \big) \varphi + \Phi(\cdot - z) \int_\Gamma \varphi \, d\sigma = f $$ {#eq:layr-surface-exterior}
tam olarak bir çözümü vardır. $u = D\varphi + \Phi(\cdot - z) \int_\Gamma \varphi \, d\sigma$ fonksiyonu, $\Omega'$'da sınır değerleri $f$ olan ve sonsuzda 0'a yakınsayan tek harmonik fonksiyondur.
:::

::: proof
Plan: Kısım 5.2'den 5.6'ya kadar olan kısımları baştan geçirir ve 2 boyutunu kullanan her adımı ispatlarız.

*Madde 1.* @lem:layr-surface-tube içindeki madde 1 gereğince $K$ ve $K'$'nin çekirdekleri en çok $\frac{C}{4\pi|x - y|}$'dir ve $\Phi(x - y) = \frac{1}{4\pi |x - y|}$'dir. Üçü de $x \ne y$ için süreklidir. Demek ki $1 < 2$ üssüyle zayıf bir tekillikleri vardır ve @thm:fdet-weak-compact uygulanır.

İntegral için $x \in \mathbb{R}^3$ olsun ve $\chi$ lemmanın ispatındaki gibi olsun. $G_r(y) = \chi(|y - x|/r) \, \nabla_y \Phi(x - y)$ alanı $\mathbb{R}^3$'te $C^1$ sınıfındandır ve $\rho = |y - x|$ ile diverjansı $- \frac{1}{4\pi \rho^2 r} \, \chi'(\rho/r)$'dir. $a(\rho)$, $x + \rho\omega \in \Omega$ olan $\omega$ birim vektörlerinin kümesinin alanı olsun. Lemmanın 3. maddesi ve kutupsal koordinatlar (@thm:cvar-polar) gereğince
$$ \int_\Gamma \chi \Big( \frac{|y - x|}{r} \Big) \, k(x, y) \, d\sigma(y) = - \int_{1/2}^1 \frac{a(r\tau)}{4\pi} \, \chi'(\tau) \, d\tau . $$
$\rho \to 0$ iken $a(\rho)$, $x \in \Omega$ için $4\pi$'ye, $x \in \Omega'$ için 0'a yakınsar. $x \in \Gamma$ için $2\pi$'ye yakınsar. Gerçekten de $x \mp \varepsilon \, n(x)$ çevresindeki $\varepsilon < \varepsilon_0$ yarıçaplı açık yuvarlar $\Omega$'nın ve $\Omega'$'nın içindedir ve $|\omega \cdot n(x)| \le \frac{\rho}{2\varepsilon}$ olan $\omega$ yönlerinin alanı 0'a yakınsar. $r \to 0$ olsun. $k(x, \cdot)$ integrallenebilir olduğundan sol taraf, baskın yakınsaklık gereğince, $k(x, y)$'nin integraline yakınsar.

*Madde 2, çift tabaka.* $x \notin \Gamma$ olsun, $x_0$, $\Gamma$'nın en yakın bir noktası olsun, $\delta = |x - x_0|$ ve $r = |x_0 - y|$ olsun. O zaman $|x - y| \ge \delta$'dır ve ispatı burada da doğru olan @eq:layr-near gereğince $|x - y| \ge \frac r2$'dir. Demek ki $3|x - y| \ge \delta + r$'dir ve
$$ |k(x, y)| \le \frac{27}{4\pi} \cdot \frac{\delta + C r^2}{(\delta + r)^3} \le \frac{3\delta}{(\delta + r)^3} + \frac{3C}{r} . $$
$\Gamma$ üzerinde integral alırız. İkinci terim @eq:layr-surface-ball gereğince sınırlıdır. Birinci terim için $\Gamma$'yı, alanı en çok $C\delta^2$ olan $r < \delta$ parçasına ve alanları en çok $C 4^{j+1} \delta^2$ olan $2^j\delta \le r < 2^{j+1}\delta$ kabuklarına ayırırız. Bunlar en çok şunu verir:
$$ 3\delta \Big( \frac{C\delta^2}{\delta^3} + \sum_{j \ge 0} \frac{C 4^{j+1} \delta^2}{8^j \delta^3} \Big) = 3C(1 + 8) = 27C . $$
Demek ki $|k(x, y)|$'nin $y$ üzerinden integrali, bütün $x$'ler için en çok bir $M$ sayısıdır. Bu, @thm:layr-double-jump teoreminin ispatındaki 1. adımdı. 2. ve 3. adımlar yalnızca bu sayıyı, çekirdeğin köşegen dışındaki sürekliliğini ve Gauss lemmasını kullanır. Değişmeden geçerlidirler.

*Madde 2, tek tabaka.* $\Phi_\delta(x) = \frac{1}{4\pi \max(|x|, \delta)}$ olsun. $x - y$'deki $\Phi - \Phi_\delta$ farkı yalnızca $|x - y| < \delta$ ise 0'dan farklıdır. O zaman $r < 2\delta$'dır ve fark en çok $\frac{1}{4\pi|x - y|} \le \frac{1}{2\pi r}$'dir. @eq:layr-surface-ball gereğince integrali en çok $C_1 \delta$'dır. Demek ki $S_0\psi$, sürekli fonksiyonların düzgün limitidir. Normal türev için @eq:layr-single-compare eşitliğini kullanırız. Sağ taraftaki çekirdek şimdi en çok şudur:
$$ \frac{|n(x_0) - n(y)|}{4\pi |x - y|^2} \le \frac{C r}{\pi r^2} = \frac{C}{\pi r} . $$
Sınırlı değildir, ama @eq:layr-surface-ball gereğince $r < \eta$ olan noktalar en çok bir sabit çarpı $\eta$ verir. İspatın kalanı aynıdır.

*Madde 3.* Sınırlar, $|x| \ge 2 \max_\Gamma |y|$ için $\Phi(x - y) \le \frac{1}{2\pi|x|}$ ve $|\nabla\Phi(x - y)| \le \frac{1}{\pi |x|^2}$ olmasından çıkar. $D$'nin çekirdeği ve onun gradyanı, bunlara göre $\frac{1}{|x|}$ mertebesinden bir çarpan daha içerir.

Uzayda bir [maksimum ilkesi]{.idx} gerekir. $W$ sınırlı ve açık olsun; $v$ gerçek, $W$'nin kapanışında sürekli ve $W$'de harmonik olsun. $\varepsilon > 0$ için $v + \varepsilon|x|^2$ fonksiyonunun Laplasyeni $6\varepsilon > 0$'dır. $W$'deki bir maksimumda eksenler yönündeki bütün ikinci türevler en çok 0 olurdu. Demek ki maksimumu sınırdadır ve $\varepsilon \to 0$ aynısını $v$ için verir. Özel olarak, sınırda $v = 0$ ise $v = 0$'dır. Aynısı, $\Omega'$'da olan, $\Gamma$ üzerinde 0 olan ve sonsuzda 0'a yakınsayan bir fonksiyon için de doğrudur: $\Omega'$'nın büyük bir yuvarın içindeki parçasını kullanın.

$\Gamma$ üzerinde $S_0\psi = 0$ ise bu ilke gereğince $\Omega$'da ve $\Omega'$'da $S_0\psi = 0$'dır. Demek ki iki normal türev de 0'dır ve farkları $\psi$ 0'dır.

*Green özdeşlikleri.* $v$, $\Omega$'da harmonik ve $\partial_n^{\mathrm{in}} v = g$ olsun. $\bar v \nabla v$ alanı için @lem:layr-surface-tube içindeki madde 3 ve 4, @eq:layr-energy-inside içindeki birinci formülü ve, 3. maddenin sınırlarını sağlayan $\Omega'$'daki $v$ için, @eq:layr-energy-outside içindeki birinci formülü verir. $\Omega$'daki $\nabla v$ alanı $\int_\Gamma g \, d\sigma = 0$ verir. $\Omega'$'daki $\nabla v$ için bu doğru değildir, çünkü $|x|^{-2}$ sınırı fazla zayıftır.

*Madde 4.* $K'\psi = \frac12\psi$ ve $v = S_0\psi$ olsun. Madde 3 gereğince $v$, her $\psi$ için sonsuzdaki sınırları sağlar. Demek ki toplam yük adımı gerekmez. @thm:layr-dirichlet teoreminin ispatındaki gibi $\partial_n^{\mathrm{ex}} v = 0$'dır, dolayısıyla $v$, bağlantılı $\Omega'$ kümesinde sabittir ve 0'a yakınsar. Buradan $\Gamma$ üzerinde ve $\Omega$'da $v = 0$'dır ve $\psi = 0$'dır. Alternatif, $(K - \frac12)\varphi = f$'nin çözümünü verir. @thm:layr-neumann teoreminin ispatı, @eq:layr-pairing ve $K1 = -\frac12$ ile, olduğu gibi geçerlidir. $\Omega$'nın bağlantılı olmasını kullanır.

*Madde 5.* Birinci denklemin tam olarak bir çözümü vardır, çünkü $K' - \frac12$'nin sıfır uzayında yalnızca 0 fonksiyonu vardır. Şimdi $\varphi$, $f = 0$ ile @eq:layr-surface-exterior denklemini çözsün. Denklemi $\psi_0$ ile çarpar ve integral alırız. Birinci terim 0, ikincisi $S_0\psi_0(z) \int_\Gamma \varphi \, d\sigma$ verir. $S_0\psi_0$ fonksiyonu $\Omega$'da ve $\Gamma$ üzerinde sabittir, çünkü içeriden normal türevi 0'dır. Madde 3 gereğince sabit 0 değildir. Demek ki $\int_\Gamma \varphi \, d\sigma = 0$ ve $(K + \frac12)\varphi = 0$'dır. O zaman $\varphi$ sabittir ve 0'dır. @eq:layr-surface-exterior denkleminin çekirdeğinin zayıf bir tekilliği vardır, dolayısıyla alternatif her $f$ için tam olarak bir çözüm verir. $u$ fonksiyonu, maksimum ilkesi gereğince tektir.

Geriye, dış Neumann probleminin 0'a yakınsayan yalnızca bir çözümünün olduğunu göstermek kalır. $w$, iki çözümün farkı olsun. $w$, kendi sınır değerleri için dış Dirichlet probleminin çözümüdür. Demek ki $w$, $u$'nun biçimindedir ve 3. maddenin sınırlarını sağlar. Green özdeşliği gereğince $\int_{\Omega'} |\nabla w|^2 \, dx = 0$'dır, dolayısıyla $w$, $\Omega'$'da sabittir ve 0'dır.
:::

Tablo iki durumu karşılaştırıyor. $K$'nin çekirdeği, boyut yüzünden farklıdır. Öteki bütün farklar $\Phi$'nin sonsuzdaki büyüklüğünden gelir.

| | düzlemde eğri | uzayda yüzey |
| --- | --- | --- |
| $\Phi(x)$ | $\frac{1}{2\pi} \log\frac{1}{\lvert x \rvert}$ | $\frac{1}{4\pi \lvert x \rvert}$ |
| $K$'nin çekirdeği | sürekli | en çok $\frac{C}{\lvert x - y \rvert}$ |
| sonsuzda $S_0\psi$ | yalnızca $\int \psi = 0$ ise sınırlı | 0'a yakınsar |
| dışarıda teklik için koşul | $u$ sınırlıdır | $u$ 0'a yakınsar |
| $\Gamma$ üzerinde $S_0\psi = 0$ | $c(\Gamma) \ne 1$ ise yalnızca $\psi = 0$ | yalnızca $\psi = 0$ |
| dış Neumann, $u \to 0$ | yalnızca $\int g = 0$ ise | her $g$ için |

::: example ex:layr-ball (Elektrik alanında iletken bir yuvar)
$\Gamma$, 0 çevresindeki $r$ yarıçaplı küre olsun. $x, y \in \Gamma$ için, bir çemberdeki gibi, $(x - y) \cdot n(y) = - \frac{|x - y|^2}{2r}$'dir. Demek ki $k(x, y) = - \frac{1}{8\pi r |x - y|}$ ve
$$ K = K' = - \frac{1}{2r} \, S_0 . $$ {#eq:layr-ball}
$K1 = -\frac12$ gereğince 1 yoğunluğunun potansiyeli küre üzerinde $r$'dir. Demek ki $\psi_0 = \frac{1}{4\pi r^2}$'dir ve yuvar üzerindeki bir birim yükün potansiyeli $\frac{1}{4\pi r}$'dir.

Şimdi yüksüz yuvarı, potansiyeli $-E x_3$ olan düzgün $E e_3$ alanına koyun. Yuvardaki yükler, $-E x_3 + u$ toplam potansiyeli $\Gamma$ üzerinde sabit oluncaya kadar hareket eder. Sabiti 0 alırız. Yüksüz bir yuvar için bu doğrudur, çünkü aşağıdaki yoğunluğun integrali 0'dır. Demek ki $u$, $f = E x_3$ ile dış Dirichlet problemini çözer ve sonsuzda $u \to 0$'dır. $\frac{x_3}{|x|^3} = - \partial_3 \frac{1}{|x|}$ fonksiyonu harmoniktir, dolayısıyla
$$ u(x) = E \, r^3 \, \frac{x_3}{|x|^3} . $$
İçeride $u = E x_3$ alanı yok eder. $x_3 = |x| \cos\theta$ ile içeriden normal türev $E \cos\theta$, dışarıdan normal türev $-2E \cos\theta$'dır. $\psi$, bunların $3E \cos\theta$ farkı olsun. O zaman $w = u - S_0\psi$ süreklidir ve 0'a yakınsar; iki normal türevi de eşittir. @eq:layr-energy-inside ve @eq:layr-energy-outside gereğince $w$'nin $\Omega$ ve $\Omega'$'daki toplam enerjisi 0'dır. Demek ki $w = 0$ ve $u = S_0\psi$'dir. Buradan
$$ \psi = 3E \cos\theta , \qquad K'\psi = - \tfrac12 E \cos\theta = - \tfrac16 \psi . $$
Kutuplarda dışarıdaki alan $3E$'dir; bu, yuvar yokken olan alanın üç katıdır ve yuvarın büyüklüğüne bağlı değildir. @eq:layr-two-energies içindeki gibi, $u$'nun enerjisinin $\lambda + \frac12 = \frac13$'lük payı içeridedir.
:::

Bir çember üzerinde $\cos\theta$'nın özdeğeri 0'dır. Bir küre üzerinde $-\frac16$'dır. @eq:layr-ball ve teoremin 3. maddesi gereğince 0, küre üzerinde $K$'nin bir özdeğeri değildir. Bu özelliği olan kompakt bir operatörün rankı sonlu değildir ve $K$ burada öz-eşleniktir, dolayısıyla 0 olmayan sonsuz sayıda özdeğeri vardır. $l$ dereceli homojen harmonik polinomlar $-\frac{1}{2(2l + 1)}$ özdeğerini verir. Bu sayıların hepsi negatiftir, demek ki $\pm\lambda$ çiftleri düzleme özgüdür.

## Bir köşe

Düzleme geri dönüyor ve $\Gamma$'yı bir [çokgen]{.idx} alıyoruz: sonlu sayıda doğru parçasından oluşan bir basit kapalı eğri. Bir $P$ köşesinde $\alpha_P$, $\Omega$'nın içindeki açı olsun; $0 < \alpha_P < 2\pi$ ve $\alpha_P \ne \pi$. Aynı kenarın iki noktası için $(x - y) \cdot n(y) = 0$'dır. Demek ki çekirdeğin, $x$'in bulunduğu kenarla hiçbir ilgisi yoktur ve bütün güçlük köşenin yakınındadır.

Kenarları pozitif eksenler üzerinde olan ve $\Omega$'yı arasında bulunduran bir dik açı alın. $x = (u, 0)$ ve $y = (0, v)$ olsun. $y$'deki dış normal $(-1, 0)$'dır, dolayısıyla
$$ k(x, y) = - \frac{u}{2\pi (u^2 + v^2)} , \qquad \int_0^\infty k(x, y) \, dv = - \frac14 . $$ {#eq:layr-corner}
$u \to 0$ iken çekirdek daha yüksek ve daha dar olur, integrali ise aynı kalır (@fig:layr-corner). İntegral, $-\frac{1}{2\pi}$ çarpı öteki kenarın $x$'ten görüldüğü açıdır. Açısı $\alpha$ olan bir köşede bu açı, $x \to P$ iken $\pi - \alpha$'ya yakınsar ve $\alpha > \pi$ için negatif sayılır.

::: figure fig:layr-corner {fig=n24-layr-corner width=0.98}
Birim karenin bir köşesi. Solda: $x = (u, 0)$'dan düşey eksen üzerindeki kenar, $u \to 0$ iken $\frac\pi2$'ye yakınsayan bir açı altında görülür. Sağda: $u = .4$, $.2$ ve $.1$ için, $y = (0, v)$'nin $-k(x, y)$ fonksiyonu. Üç eğrinin altındaki, $0 \le v \le 1$ için alanlar .189, .219 ve .234'tür ve $\frac14$'e yakınsar.
:::

**Sıçrama bağıntıları.** @prop:green-flux-form önermesini, @lem:layr-gauss lemmasının ispatındaki, $x$'in yakınında pürüzsüz olan $G_r$ alanıyla, çokgenin kendisine uygularız. O ispatın kalanı aynı kalır. $x = P$ için, $P$ çevresindeki küçük bir çemberin $\Omega$'nın içindeki açısı $\alpha_P$'dir, dolayısıyla küçük $\rho$ için $a(\rho) = \alpha_P$'dir. Demek ki bir köşedeki değer $-\frac12$ yerine $-\frac{\alpha_P}{2\pi}$'dir ve $K1$ sürekli değildir. Operatörü köşelerde onarırız:
$$ (\widetilde K\varphi)(x) = (K\varphi)(x) \; \text{ eğer } x \text{ köşe değilse} , \qquad (\widetilde K\varphi)(P) = (K\varphi)(P) + \Big( \frac{\alpha_P}{2\pi} - \frac12 \Big) \varphi(P) . $$ {#eq:layr-corner-operator}
O zaman her yerde $\widetilde K1 = -\frac12$'dir. $|k(x, y)|$'nin bir kenar üzerindeki integrali, $\frac{1}{2\pi}$ çarpı kenarın $x$'ten görüldüğü açıdır ve bu en çok $\frac12$'dir. Demek ki $m$ kenarlı bir çokgen için, bütün $x \in \mathbb{R}^2$'ler için, @eq:layr-kernel-integral içindeki sınır $M = \frac m2$'dir.

$\varphi \in C(\Gamma)$ için $\widetilde K\varphi$'nin sürekli olduğunu gösterelim. Köşe olmayan bir noktada bu doğrudur, çünkü çekirdek noktanın kenarı üzerinde 0'dır ve öteki her kenar üzerinde süreklidir. $P$ bir köşe olsun ve $x \in \Gamma$ için
$$ W(x) = \int_\Gamma k(x, y) \, \big( \varphi(y) - \varphi(P) \big) \, ds(y) . $$
olsun. $\widetilde K1 = -\frac12$'den $W(x) = (\widetilde K\varphi)(x) + \frac12 \varphi(P)$ elde ederiz; bu, $\varphi - \varphi(P)$ için ek terimin 0 olduğu $x = P$'de de doğrudur. $\varepsilon > 0$ olsun ve $\eta > 0$, $|y - P| < \eta$ için $|\varphi(y) - \varphi(P)| \le \varepsilon$ olacak biçimde olsun. Bu $y$'ler $W(x)$'e ve $W(P)$'ye en çok $M\varepsilon$ verir. $|y - P| \ge \eta$ için $k(x, y)$ çekirdeği, $\Gamma$ üzerinde $x \to P$ iken $y$'ye göre düzgün olarak $k(P, y)$'ye yakınsar. Demek ki $x$, $P$'ye yakınsa $|W(x) - W(P)| \le 3M\varepsilon$'dur. Buradan $\widetilde K\varphi$, $P$'de süreklidir.

Şimdi @thm:layr-double-jump teoreminin ispatındaki 2. ve 3. adımları alırız; orada $x_0$, $\Gamma$'nın en yakın bir noktasıdır ve bir köşe olabilir. Bunlar yalnızca $M$ sınırını, çekirdeğin her kenar üzerinde $x \ne y$ için sürekliliğini, Gauss lemmasını ve $\widetilde K\varphi$'nin sürekliliğini kullanır. Şunu verirler:
$$ (D\varphi)^{\mathrm{in}} = \widetilde K\varphi - \tfrac12\varphi , \qquad (D\varphi)^{\mathrm{ex}} = \widetilde K\varphi + \tfrac12\varphi . $$
$K$'nin kendisiyle yazılınca, bir köşedeki iki limit $K\varphi - (1 - \frac{\alpha_P}{2\pi})\varphi$ ve $K\varphi + \frac{\alpha_P}{2\pi}\varphi$'dir. Sıçrama yine $\varphi$'dir, ama iki parçası artık eşit değildir.

**Operatör kompakt değildir.** $\alpha_P = \frac\pi2$ olsun ve yukarıdaki koordinatları alın. Küçük $\varepsilon > 0$ için $\varphi_\varepsilon$, değerleri $[0, 1]$'de olan sürekli bir fonksiyon olsun. $\varepsilon^{3/2} \le v \le \varepsilon^{1/2}$ olan $(0, v)$ noktalarında 1'dir. $P$'de, birinci kenar üzerinde, $v \ge 2\varepsilon^{1/2}$ olan $(0, v)$ noktalarında ve öteki bütün kenarlar üzerinde 0'dır. O zaman $(\widetilde K\varphi_\varepsilon)(P) = 0$'dır. $x = (\varepsilon, 0)$'da
$$ (\widetilde K\varphi_\varepsilon)(x) \le - \frac{1}{2\pi} \Big( \arctan \varepsilon^{-1/2} - \arctan \varepsilon^{1/2} \Big) \to - \frac14 . $$
Demek ki $\lVert \varphi_\varepsilon \rVert = 1$ olduğu hâlde $\widetilde K\varphi_\varepsilon$ fonksiyonları eş sürekli değildir. @thm:asc-arzela-ascoli gereğince $\widetilde K$ kompakt değildir. Öteki açılar, $\frac14$ yerine $\frac{|\pi - \alpha|}{2\pi}$ ile aynı sonucu verir.

$\frac14$ sayısı $\frac12$'den küçüktür ve denklemi bu kurtarır.

::: proposition prop:layr-square (Kare) {lean="none: the library has no layer potentials"}
$\Gamma$ bir karenin sınırı olsun. O zaman $\frac12 - \widetilde K$, $C(\Gamma)$ üzerinde operatör indeksi 0 olan bir Fredholm operatörüdür. Tersinirdir ve $(\widetilde K - \frac12)\varphi = f$ olan $u = D\varphi$, her $f \in C(\Gamma)$ için karedeki Dirichlet problemini çözer.
:::

::: proof
Plan: $\widetilde K$'yi, köşelerin yakınında normu $\frac12$'den küçük olan bir parçaya ve kompakt bir parçaya ayırırız. Bu, operatörün indeksini verir. Sonra sıfır uzayının 0 olduğunu gösteririz.

*Ayrışım.* Kenarların uzunluğu 1 olsun, $0 < \rho < \frac18$ olsun ve $\omega \colon \Gamma \to [0, 1]$ sürekli olsun. $\omega$, bir köşeye uzaklığı en çok $\rho$ olan noktalarda 1, bütün köşelere uzaklığı en az $2\rho$ olan noktalarda 0 olsun. Şunu yazarız:
$$ \widetilde K = \omega \widetilde K \omega + L , \qquad L = (1 - \omega) \widetilde K + \omega \widetilde K (1 - \omega) , $$
burada $\omega$, bu fonksiyonla çarpmayı gösterir.

*$L$ kompakttır.* $x$ bir kenar üzerinde, $y$ başka bir kenar üzerinde olsun. $1 - \omega(x) \ne 0$ ya da $1 - \omega(y) \ne 0$ ise $|x - y| \ge \rho$'dur. Bu küme üzerinde, $y$ sabit bir kenar üzerindeyken, $\frac{(x - y) \cdot n(y)}{2\pi|x - y|^2}$ fonksiyonu sınırlıdır ve $x$'e göre düzgün süreklidir. $x$ ve $y$ aynı kenarın üzerindeyse çekirdek 0'dır. Bu, $x$ bir köşeden geçerek $y$'nin kenarına gelirken fonksiyonun limitidir de. Bir $P$ köşesinde @eq:layr-corner-operator içindeki ek terimin çarpanı $1 - \omega(P) = 0$'dır. Demek ki $\lVert\varphi\rVert \le 1$ için $L\varphi$ fonksiyonları sınırlı ve eş süreklidir ve $L$, @thm:asc-arzela-ascoli gereğince kompakttır.

*$\omega\widetilde K\omega$'nın normu.* $x$, $P$ köşesine uzaklığı $u$ olan, $0 < u < 2\rho$, bir nokta olsun. $P$'deki açının öteki kenarı üzerindeki $y$ noktaları, @eq:layr-corner gereğince en çok $\frac14 \lVert\varphi\rVert$ verir. $\omega(y) \ne 0$ ve $k(x, y) \neq 0$ olan öteki bütün $y$'ler başka köşelerin yakınındadır. Bunlar için $|x - y| \ge 1 - 4\rho \ge \frac12$'dir ve toplam uzunlukları en çok $12\rho$'dur, dolayısıyla en çok $\frac{12\rho}{\pi} \lVert\varphi\rVert \le 4\rho \lVert\varphi\rVert$ verirler. $x = P$'de çekirdek açının iki kenarı üzerinde de 0'dır ve ek terim $-\frac14\varphi(P)$'dir. Demek ki $\lVert\omega\widetilde K\omega\rVert \le \frac14 + 4\rho$'dur. $\rho = \frac{1}{32}$ için bu $\frac38 < \frac12$'dir.

*Operatörün indeksi.* $B = \frac12 - \omega\widetilde K\omega$ operatörü Neumann serisi gereğince tersinirdir. Demek ki $\frac12 - \widetilde K = B(I - B^{-1}L)$'dir; burada $B^{-1}L$ kompakttır (@prop:fred-ideal). @prop:fred-solvability gereğince $I - B^{-1}L$'nin görüntüsünün koboyutu, sıfır uzayının boyutudur. Aynısı $\frac12 - \widetilde K$ için de doğrudur.

*Sıfır uzayı.* $\widetilde K\varphi = \frac12\varphi$ olsun. Çekirdek gerçektir, dolayısıyla $\varphi$'nin gerçek olduğunu varsayabiliriz. $M = \max|\varphi|$ olsun ve $M > 0$ olduğunu ve bir $x$'te $\varphi(x) = M$ olduğunu varsayın; değilse $-\varphi$'yi alın. Kare dışbükeydir, dolayısıyla $-2k(x, y) \ge 0$'dır. Önce $x$'in bir köşe olmadığını varsayın. O zaman
$$ -M = -2(\widetilde K\varphi)(x) = \int_\Gamma \big( {-2k(x, y)} \big) \, \varphi(y) \, ds(y) $$
$\varphi$'nin, öteki üç kenar üzerinde pozitif olan bir ağırlıkla ortalamasıdır. Demek ki bu üç kapalı kenar üzerinde $\varphi = -M$'dir. Şimdi karşı kenarın iç kısmında bir $x'$ noktası alın. $\varphi(x') = -M$'dir ve $-\varphi$ için aynı nedenle $\varphi$ fonksiyonu, bu kenara komşu iki kenar üzerinde $M$'dir. Bu bir çelişkidir. $x = P$ bir köşeyse
$$ -M = -2(\widetilde K\varphi)(P) = \tfrac12 \varphi(P) + \int_\Gamma \big( {-2k(P, y)} \big) \, \varphi(y) \, ds(y) \ge \tfrac12 M - \tfrac12 M = 0 , $$
çünkü integraldeki ağırlığın toplamı $\frac12$'dir. Bu da bir çelişkidir. Demek ki $\varphi = 0$'dır.

Buradan $\frac12 - \widetilde K$ birebir ve örtendir. Sıçrama bağıntısı gereğince $D\varphi$, Dirichlet probleminin çözümüdür.
:::

İspat dışbükeyliği yalnızca sıfır uzayı için kullandı. Ayrışım her çokgen için çalışır ve çok daha genel bir teoremin özel bir durumudur. Onu ispatsız veriyoruz.

**Radon teoremi.** $\Gamma$, açıları $\alpha_1, \dots, \alpha_m$ olan ve bu açıların hepsi 0'dan ve $2\pi$'den farklı olan bir çokgen olsun. $C(\Gamma)$ üzerinde maksimum normu için $\widetilde K$'nin kompakt operatörlere uzaklığı şudur:
$$ \inf \big\{ \lVert \widetilde K - L \rVert : L \text{ kompakt, uzay: } C(\Gamma) \big\} = \max_j \frac{|\pi - \alpha_j|}{2\pi} < \frac12 . $$ {#eq:layr-radon}
Demek ki modülü bu sayıdan büyük olan her $\lambda$ için, özel olarak $\lambda = \pm\frac12$ için, $\widetilde K - \lambda$, operatör indeksi 0 olan bir Fredholm operatörüdür. Radon bunu 1919'da, sivri ucu olmayan bütün sınırlı dönmeli eğriler için ispatladı [@radon1919]. Bu eğrilerde teğetin yönü sınırlı değişimli bir fonksiyondur ve sayı, $\frac{1}{2\pi}$ çarpı yönün en büyük sıçramasıdır. [@kral1980] kitabı bu teoriyi bütün boyutlarda sürdürür.

**Verchota teoremi.** $\Omega$ sınırlı bir Lipschitz bölgesi olsun: her sınır noktasının yakınında, bir döndürmeden sonra, $|q(s) - q(t)| \le A|s - t|$ olan bir $q$ fonksiyonunun grafiğinin üstündeki kümedir. $\Gamma$ bağlantılı olsun. $K$ ve $K'$'nin integralleri hemen hemen her $x \in \Gamma$ için esas değer olarak, yani $\varepsilon \to 0$ için $|x - y| > \varepsilon$ üzerindeki integrallerin limiti olarak, yakınsar. $L^2(\Gamma)$ üzerinde sınırlı operatörler tanımlarlar. $K - \frac12$ ve $K' - \frac12$ operatörleri $L^2(\Gamma)$ üzerinde, $K' + \frac12$ ise $L^2(\Gamma)$'nın integrali 0 olan fonksiyonları üzerinde tersinirdir. Verchota bunu 1984'te ispatladı [@verchota1984]. $K$ ve $K'$'nin $L^2(\Gamma)$ üzerinde sınırlı olması, Coifman, McIntosh ve Meyer'in Lipschitz eğrileri boyunca Cauchy integralleri üzerine teoremine dayanır. [@chandlerwildespence2021] makalesinin girişi bu sonuçları kısaca anlatır.

Bir köşede $\varphi$ yoğunluğu süreklidir, ama genel olarak pürüzsüz değildir. Bu yüzden @alg:layr-dirichlet içindeki eşit adımlı kural hızlı yakınsaklığını yitirir. Kısım 12.6, köşenin yakınında ince olan ağlar alır.

::: check chk:layr-surfaces
1. $\Gamma$ birim küre ve $f = 1$ olsun. $z = 0$ ile @eq:layr-surface-exterior denklemini çözün. $u$ hangi fonksiyondur?
2. @thm:layr-dirichlet teoreminin ispatındaki hangi adımı uzayda atlayabiliriz ve neden?
3. Bir çokgenin, iç açısı $\frac{3\pi}{2}$ olan bir köşesi var. $K1$'in orada değeri nedir? İçeriden limitte $\varphi$'nin hangi kesri çıkarılır ve dışarıdan hangi kesri eklenir?
:::
