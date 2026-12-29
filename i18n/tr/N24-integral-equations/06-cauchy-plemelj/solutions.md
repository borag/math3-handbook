---
title: Çözümler
source: content/N24-integral-equations/06-cauchy-plemelj/solutions.md
source_hash: "3754eb78"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plem-opening
1. $x = 0$ için @eq:plem-log-limits içindeki logaritma 0'dır. Demek ki $\Phi^+(0) = \frac12$ ve $\Phi^-(0) = -\frac12$'dir.
2. İki limit de, gerçek logaritmayla, $\Phi(x) = \frac{1}{2\pi i} \log \frac{x - 1}{x + 1}$'dir. $x$ noktası doğru parçası üzerinde değildir ve $\Phi$ orada süreklidir.
3. Her şey 3 ile çarpılır, dolayısıyla sıçrama 3'tür. Bu, yoğunluktur.
:::

::: answer chk:plem-hoelder
1. $|e^{i\sigma} - e^{is}| = 2 |\sin \frac{\sigma - s}{2}|$'dir. $|\sigma - s| \le \pi$ için bu, $\frac2\pi |\sigma - s|$ ile $|\sigma - s|$ arasındadır ve $c = \frac2\pi$ ve $A = 1$ sabitlerinin ikisi de en iyi sabitlerdir: birincisine $|\sigma - s| = \pi$ için, ikincisine $\sigma \to s$ limitinde erişilir.
2. Evet, çünkü $\big| |t - 1|^{1/2} - |\tau - 1|^{1/2} \big| \le \big| |t - 1| - |\tau - 1| \big|^{1/2} \le |t - \tau|^{1/2}$'dir. $\alpha > \frac12$ olan hiçbir $C^\alpha(\Gamma)$'da değildir, çünkü $\tau = 1$ için $\frac{|\varphi(t) - \varphi(1)|}{|t - 1|^\alpha} = |t - 1|^{1/2 - \alpha}$ oranı sınırlı değildir.
3. Eğrinin kendini kestiği noktada, farklı iki $s \ne \sigma$ parametresi için $\gamma(s) = \gamma(\sigma)$'dır. O zaman uzaklık 0'dır, ama $c \, |\sigma - s| > 0$'dır.
:::

::: answer chk:plem-principal-value
1. $\frac{\tau - t}{\tau - t} = 1$'dir ve $d\tau$'nun bir kapalı eğri üzerindeki integrali 0'dır. Demek ki $S\varphi(t) = t$'dir.
2. İntegral işaret değiştirir: $-\pi i$.
3. Hayır. $\frac ab = 1 + \frac{a - b}{b} \to 1$'dir, dolayısıyla $\kappa = 1$ ve $\log \kappa = 0$'dır.
:::

::: answer chk:plem-jump
1. 3 sabiti $D$'de holomorftur; $\tau^{-2}$ ise, $\infty$'daki limiti 0 olmak üzere, dış bölgede holomorftur. Demek ki $D$'de $\Phi = 3$, dış bölgede $\Phi(z) = -z^{-2}$'dir. Limitlerin farkı $3 + t^{-2} = \varphi(t)$'dir. Toplam $3 - t^{-2}$'dir ve bu, aynı ayrışımla $S\varphi$'dir.
2. $\Phi^- = 0$'dır, dolayısıyla @eq:plem-jump $S\varphi = \varphi$ verir.
3. $\frac{|z - t|}{|\tau - z|}$ çarpanı sınırlı olmalıdır. En yakın nokta için, bütün $\tau \in \Gamma$'lar için $|\tau - z| \ge |z - t|$'dir. Başka bir $t$ noktası için $|z - t|$ uzaklığı, $z$'nin $\Gamma$'ya uzaklığından çok daha büyük olabilir, örneğin $z$, $\Gamma$'ya teğet olan bir eğri boyunca $t$'ye yaklaşıyorsa.
:::

::: answer chk:plem-involution
1. $\tau^3$ ve 1 için $S\varphi = \varphi$, $\tau^{-1}$ için $S\varphi = -\varphi$'dir. $\operatorname{Re} \tau = \frac12 (\tau + \tau^{-1})$ hiçbirini sağlamaz.
2. Birim çember üzerinde evet. Orada $P_+$, Fourier serisinin $n \ge 0$ olan terimlerini korur ve ötekileri siler; $e^{ins}$ fonksiyonları da $L^2$'de ortogonaldir. Başka bir eğri ve $\int_\Gamma \varphi \bar\psi \, ds$ iç çarpımı için yalnızca $S$ öz-eşlenikse ortogonaldir ve @exr:plem-self-adjoint gereğince bu yalnızca çemberlerde böyledir.
3. Üçü de 0'dır. Solda iç integral $\int_\Gamma d\tau_1 = 0$'dır. $\varphi(t, t)$ değeri 0'dır. Sağda iç integral $\operatorname{PV} \int_\Gamma \frac{d\tau}{\tau - t} = \pi i$'dir ve $\int_\Gamma \pi i \, d\tau_1 = 0$'dır.
:::

::: answer chk:plem-circle
1. $\sin 2s = \frac{1}{2i} (e^{2is} - e^{-2is})$'dir, dolayısıyla $S\varphi = \frac{1}{2i} (e^{2is} + e^{-2is}) = -i \cos 2s$'dir.
2. $\gamma(s) = a + re^{is}$ ile $a$ ve $r$ sayıları $\frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)}$ içinde sadeleşir. Demek ki @eq:plem-cot gereğince $w = \frac i2$'dir.
3. Evet. $e^{ins}$ ortogonal sisteminde, gerçek 1 ve $-1$ değerleri olan bir çarpandır.
:::

::: answer chk:plem-line
1. $x = 1 + x'$ koyun. Alttaki işaretle ve $\psi(x') = e^{-(1 + x')^2}$ ile @eq:plem-i-zero gereğince limit $\operatorname{PV} \int_{-\infty}^\infty \frac{e^{-x^2}}{x - 1} \, dx - \frac{\pi i}{e}$'dir.
2. Hayır. $S\varphi = iH\varphi$'dir ve $\varphi$ gerçekse $H\varphi$ gerçektir. Demek ki $\varphi = iH\varphi$ aynı anda hem gerçek hem salt sanaldır ve $\varphi = 0$'dır.
3. İntegraller sonsuzda yakınsamalıdır. Örneğin $\varphi = 1$ yoğunluğu için $\int_0^R \frac{d\tau}{\tau - z}$, $\log R$ gibi büyür.
:::

::: answer chk:plem-arcs
1. $\varphi(0) = 0$'dır, dolayısıyla $\Phi$'nin 0'da bir limiti vardır. 1'de $\varphi(1) = 1$'dir, dolayısıyla $\Phi(z)$, $\frac{1}{2\pi i} \log(z - 1)$ artı limiti olan bir fonksiyondur. Modülü $\frac{1}{2\pi} \log \frac{1}{|z - 1|}$ gibi büyür.
2. Hepsi için. Çarpanlar $\lambda$ ve $\lambda e^{-2\pi i\gamma}$'dır ve ikisinin de modülü $\frac{1}{2 \sin \pi\gamma}$'dır.
3. @prop:plem-ends içindeki madde 1 gereğince iç noktalarda $\Phi^- = \frac12 (S\varphi - \varphi) = 0$'dır. Bir $t$ iç noktası ve onun çevresinde, $\Gamma$'nın bir sol ve bir sağ parçaya kestiği küçük bir disk alın. Sol parçada ve $\Gamma$ üzerinde $G = 0$, sağ parçada $G = \Phi$ koyun. O zaman $G$ diskte süreklidir, dolayısıyla @lem:plem-glue gereğince holomorftur ve bir açık küme üzerinde 0'dır. Demek ki sağ parçada $\Phi = 0$'dır. @prop:plem-ends önermesinin ispatının gösterdiği gibi $\Gamma$'nın tümleyeni bağlantılıdır, dolayısıyla $\Gamma$ üzerinde olmayan her yerde $\Phi = 0$'dır. O zaman iç noktalarda $\varphi = \Phi^+ - \Phi^- = 0$'dır ve süreklilik gereğince uçlarda da öyledir.
:::

## Alıştırmalar

::: solution exr:plem-square
1. $\tau^2$ holomorftur, dolayısıyla $|z| < 1$ için $\Phi(z) = z^2$ ve $|z| > 1$ için $\Phi(z) = 0$'dır. Demek ki $\Phi^+(t) = t^2$, $\Phi^-(t) = 0$ ve $S\varphi(t) = t^2$'dir.
2. Çember üzerinde $\operatorname{Re} \tau = \frac12 (\tau + \tau^{-1})$'dir, dolayısıyla $\varphi(\tau) = \frac14 \tau^2 + \frac12 + \frac14 \tau^{-2}$'dir. İlk iki terim diskte holomorftur; sonuncusu, limiti 0 olmak üzere, dış bölgede holomorftur. Demek ki $|z| < 1$ için $\Phi(z) = \frac14 z^2 + \frac12$ ve $|z| > 1$ için $\Phi(z) = -\frac{1}{4z^2}$'dir. Limitler $\Phi^+(t) = \frac14 t^2 + \frac12$ ve $\Phi^-(t) = -\frac14 t^{-2}$'dir, toplamları ise $S\varphi(t) = \frac14 t^2 + \frac12 - \frac14 t^{-2}$'dir.
:::

::: solution exr:plem-inverse
1. $\frac1\tau - \frac1t = -\frac{\tau - t}{\tau t}$ olduğundan @eq:plem-subtracted içindeki integral şudur:
$$ \frac{1}{\pi i} \int_\Gamma \frac{-1}{\tau t} \, d\tau = -\frac{1}{\pi i t} \cdot 2\pi i \, n(\Gamma, 0) = -\frac2t . $$
Demek ki $S\varphi(t) = \frac1t - \frac2t = -\frac1t$'dir.
2. O zaman $n(\Gamma, 0) = 0$ ve $S\varphi = \varphi$'dir. İki sonuç da @eq:plem-pole ile uyuşur.
:::

::: solution exr:plem-segment-value
1. İntegrand, $\frac12 \log \big( (t - x)^2 + \varepsilon^2 \big)$'nin türevidir. Demek ki integral şudur:
$$ \frac12 \log \frac{(1 - x)^2 + \varepsilon^2}{(1 + x)^2 + \varepsilon^2} \to \log \frac{1 - x}{1 + x} \qquad (\varepsilon \to 0) . $$
Bu, esas değerdir. İntegrand, $\frac{1}{t - x - i\varepsilon}$'un gerçek kısmıdır, yani $\frac{1}{t - z}$'nin $z = x + i\varepsilon$ ve $z = x - i\varepsilon$ için değerlerinin ortalamasıdır. Demek ki esas değer, iki tarafın ortalamasının limitidir.
2. $\frac{t}{t - x} = 1 + \frac{x}{t - x}$'tir, dolayısıyla değer $2 + x \log \frac{1 - x}{1 + x}$'tir.
3. @eq:plem-log-principal içindeki gibi integral $\log \frac{\varepsilon}{1 + x} + \log \frac{1 - x}{\varepsilon^2} = \log \frac{1 - x}{1 + x} + \log \frac1\varepsilon$'dur. $\infty$'a ıraksar.
:::

::: solution exr:plem-ray
1. Işının sol tarafı onun üstüdür. Orada sanal kısım 0'a, altında $2\pi$'ye yakınsar. Gerçek kısımlar uyuşur. Demek ki sıçrama $-2\pi i$'dir.
2. Sol taraf yine üsttür. Orada sanal kısım $\pi$'ye, altta $-\pi$'ye yakınsar. Demek ki sıçrama $2\pi i$'dir.
3. $a$'nın yakınında yay, $\log(z - a)$ için bir kesiktir. $a$'nın çevresini dolaşarak sol taraftan sağ tarafa gidersek sanal kısım, madde 1'deki gibi, $2\pi$ kadar artar, dolayısıyla $\log(z - a)$'nın sıçraması $-2\pi i$'dir. O zaman $-\frac{\varphi(a)}{2\pi i} \log(z - a)$ fonksiyonunun sıçraması $\varphi(a)$'dır. Bu, $\Phi$'nin $a$'nın yakınında sahip olması gereken sıçramadır.
:::

::: solution exr:plem-small-circle
1. Küçük $\varepsilon$ için boşluk, @prop:plem-principal-value önermesinin ispatındaki gibi, $s - a$'dan $s + b$'ye bir parametre aralığıdır. $p = \gamma(s - a)$, $q = \gamma(s + b)$ olsun; $\delta_\varepsilon$, $\Gamma$'nın $p$'den $q$'ya giden, diskteki parçası olsun ve $\Gamma'$, $\Gamma_\varepsilon$ ve $c_\varepsilon$'dan oluşan kapalı eğri olsun.

   $\rho > 0$ sayısı, $z = z_\rho(s)$ noktası $|\tau - t| < \varepsilon$ diskinde olacak kadar küçük olsun. $\Gamma'$'nün hiçbir noktası bu açık diskte değildir, dolayısıyla $\Gamma'$'nün $t$'ye göre ve $z$'ye göre indisi aynıdır. $\Gamma$ ve $\Gamma'$'nün $z$'ye göre indislerinin farkı, $\delta_\varepsilon$'dan ve ters yönde $c_\varepsilon$'dan oluşan kapalı eğrinin indisidir. Bu eğri kapalı diskin içindedir. $z$'den başlayarak normal boyunca, artan $\rho'$ ile $z_{\rho'}(s)$ üzerinden, diskten çıkıncaya kadar gidin. @lem:plem-chord-arc gereğince bu yolda $\Gamma$ ile karşılaşmayız. Diskten $i\gamma'(s)$ yönünde, sol taraftan çıkarız, oysa $c_\varepsilon$ sağ taraftadır. Demek ki $c_\varepsilon$ ile karşılaşmayız. Diskin dışında eğrinin indisi 0'dır, dolayısıyla $z$'ye göre de 0'dır. Buradan $n(\Gamma', t) = n(\Gamma', z) = n(\Gamma, z) = 1$ çıkar.
2. $c_\varepsilon$ üzerinde $\tau = t + \varepsilon e^{i\vartheta}$ ve $\frac{d\tau}{\tau - t} = i \, d\vartheta$'dır. Açıları $\gamma'(s)$ yönünden başlayarak ölçün. $\varepsilon \to 0$ için $p - t$'nin yönü $\pi$ açısına, $q - t$'nin yönü $2\pi$'ye yakınsar. Sağ taraftaki yay $\pi$'den $\frac{3\pi}{2}$ üzerinden $2\pi$'ye gider. Demek ki $c_\varepsilon$ üzerindeki integral $\pi i$'ye yakınsar. Madde 1 gereğince
$$ \int_{\Gamma_\varepsilon} \frac{d\tau}{\tau - t} = 2\pi i - \int_{c_\varepsilon} \frac{d\tau}{\tau - t} \to \pi i , $$
ve bu, $S1 = 1$'dir.
3. Karenin bir köşesinde, karenin dışındaki $c_\varepsilon$ yayının açısı $2\pi - \frac\pi2 = \frac{3\pi}{2}$'dir. Akıl yürütme aynıdır; $z$, karenin içinde, $t$'den geçen köşegen üzerinde bir noktadır. Demek ki esas değer, @pit:plem-corner içinde söylendiği gibi, $2\pi i - \frac{3\pi i}{2} = \frac{\pi i}{2}$'dir.
:::

::: solution exr:plem-unequal
1. Burada $a = \varepsilon$ ve $b = 3\varepsilon$'dur, dolayısıyla $\kappa = \frac13$'tür. @ex:plem-real-part gereğince $S\varphi(t) = i \sin s$'dir. Demek ki @prop:plem-principal-value içindeki madde 3, $\pi i \cdot i \sin s + \cos s \, \log \frac13 = -\pi \sin s - \cos s \, \log 3$ limitini verir. $s = 1$ için bu $-3.23714$'tür. İntegrali hesaplayan bir program $\varepsilon = 0.001$ için $-3.23377 - 0.00108 i$ verir.
2. @eq:plem-gap gereğince $\frac{d\tau}{\tau - t}$'nin integrali $\log \frac{\varepsilon}{\varepsilon^2} + \pi i + O(\varepsilon)$'dur. Demek ki @eq:plem-split-value gereğince integral, $\varphi(t) \log \frac1\varepsilon$ artı limiti olan bir terimdir. Limit ancak ve ancak $\varphi(t) = \cos s = 0$ ise, yani $t = \pm i$'de vardır.
3. $\Gamma$'nın $s - a$ ile $s$ parametreleri arasındaki uzunluğu $\int_{s-a}^s |\gamma'(\sigma)| \, d\sigma = |\gamma'(s)| \, a \, (1 + O(a))$'dır, öteki tarafta ise $|\gamma'(s)| \, b \, (1 + O(b))$'dir. İkisi eşitse $\frac ab \to 1$'dir. Demek ki $\kappa = 1$'dir ve @prop:plem-principal-value içindeki madde 3 esas değeri verir.
:::

::: solution exr:plem-from-jump
1. Basit kesirlere ayırma $\varphi(t) = -\frac13 \Big( \frac{1}{t - \frac12} - \frac{1}{t - 2} \Big)$ verir. İkinci kesir diskte, birincisi dış bölgede holomorftur. Demek ki
$$ \Phi(z) = \frac{1}{3(z - 2)} \quad (|z| < 1) , \qquad \Phi(z) = \frac{1}{3 \big( z - \frac12 \big)} \quad (|z| > 1) $$
fonksiyonunun sıçraması $\varphi$, $\infty$'daki limiti 0'dır. $\Phi_1$ böyle başka bir fonksiyonsa $\Phi - \Phi_1$'in sıçraması yoktur, dolayısıyla @lem:plem-glue gereğince bir tam fonksiyona genişler. $\infty$'da 0'a yakınsar, dolayısıyla Liouville teoremi gereğince 0'dır.
2. Böyle iki fonksiyonun $E$ farkı, $|E(z)| \le B'(1 + |z|)$ olan bir tam fonksiyondur. O zaman 0'daki değeri $E'(0)$ olan $\frac{E(z) - E(0)}{z}$ tam ve sınırlıdır, dolayısıyla sabittir. Demek ki bütün bu fonksiyonlar $c_0, c_1 \in \mathbb{C}$ ile $\Phi(z) + c_0 + c_1 z$'dir; burada $\Phi$, 1. maddedeki fonksiyondur.
3. Hayır. 1. maddedeki fonksiyondan başkası yoktur ve $\Phi(0) = -\frac16$'dır.
:::

::: solution exr:plem-double-pole
1. $\frac{1}{(x - i\varepsilon)^2}$, $-\frac{1}{x - i\varepsilon}$'un türevidir ve $\psi$ kompakt desteklidir. Demek ki kısmi integrasyon $\int \frac{\psi(x)}{(x - i\varepsilon)^2} \, dx = \int \frac{\psi'(x)}{x - i\varepsilon} \, dx$ verir. $\psi'$ fonksiyonu kompakt destekli ve sürekli türevlenebilirdir. Demek ki $\psi'$ için @eq:plem-i-zero limiti verir.
2. Boşluğun iki tarafında kısmi integrasyon yapın:
$$ \int_{|x| > \varepsilon} \frac{\psi(x)}{x^2} \, dx = \frac{\psi(\varepsilon) + \psi(-\varepsilon)}{\varepsilon} + \int_{|x| > \varepsilon} \frac{\psi'(x)}{x} \, dx . $$
Taylor formülü gereğince $\psi(\varepsilon) + \psi(-\varepsilon) - 2\psi(0) = O(\varepsilon^2)$'dir. Demek ki $\frac{2\psi(0)}{\varepsilon}$'u çıkardıktan sonra limit, esas değerdir.
3. Bu $\psi$ kompakt destekli değildir, ama kendisi ve türevleri o kadar hızlı azalır ki ispat aynıdır. Burada $\psi'(x) = -2x e^{-x^2}$'dir, dolayısıyla $\psi'(0) = 0$'dır ve limit $-2 \int_{-\infty}^\infty e^{-x^2} \, dx = -2\sqrt\pi = -3.54491$'dir. Bir program $\varepsilon = 0.01$ için $-3.48278$, $\varepsilon = 0.001$ için $-3.53863$ verir. 2. maddede $\frac{\psi(x)}{x^2}$'nin integralleri pozitiftir, ama $\infty$'a ıraksarlar ve onlardan $\frac2\varepsilon$ çıkarırız. 1. maddede de $\frac{1}{(x - i\varepsilon)^2}$'nin gerçek kısmı $|x| < \varepsilon$ için negatiftir. Orada $-\frac{1}{\varepsilon^2}$ gibidir.
:::

::: solution exr:plem-transpose
1. $\varepsilon > 0$ için $\frac{\varphi(\tau) \psi(t)}{\tau - t}$ fonksiyonu, $|\tau - t| > \varepsilon$ olan bütün $(t, \tau)$'ların kümesi üzerinde sınırlıdır. @thm:fub-fubini gereğince
$$ \int_\Gamma \psi(t) \int_{|\tau - t| > \varepsilon} \frac{\varphi(\tau)}{\tau - t} \, d\tau \, dt = -\int_\Gamma \varphi(\tau) \int_{|t - \tau| > \varepsilon} \frac{\psi(t)}{t - \tau} \, dt \, d\tau . $$
$\varepsilon \to 0$ için soldaki iç integral her $t$ için $\pi i (S\varphi)(t)$'ye yakınsar. Ayrıca $\varepsilon$'a ve $t$'ye bağlı olmayan bir sayıyla sınırlıdır: @eq:plem-split-value içinde birinci integral @prop:plem-principal-value içindeki madde 4 gereğince sınırlıdır, ikincisi ise en çok $\lVert \varphi \rVert_\alpha \int_\Gamma |\tau - t|^{\alpha - 1} \, |d\tau|$'dur. Demek ki @thm:mct-dominated gereğince sol taraf $\pi i \int_\Gamma \psi \, S\varphi \, dt$'ye yakınsar. Aynı yolla sağ taraf $-\pi i \int_\Gamma \varphi \, S\psi \, d\tau$'ya yakınsar. Bu ispat $\alpha = 1$ için de geçerlidir.
2. $\psi = 1$ alın. $S1 = 1$ olduğundan @eq:plem-pairing birinci eşitliktir. $\psi = \varphi$ için, $\int_\Gamma \varphi \, S\varphi \, dt$'nin kendi negatifine eşit olduğunu söyler.
:::

::: solution exr:plem-conjugate
1. @eq:plem-circle-kernel içinde ikinci terim $m$'dir. Birinci terimde $\sigma = s - u$ koyun. Kotanjant tek fonksiyondur, dolayısıyla
$$ \frac{1}{2\pi i} \operatorname{PV} \int_{-\pi}^\pi \varphi(e^{i\sigma}) \cot \frac{\sigma - s}{2} \, d\sigma = -\frac{1}{2\pi i} \operatorname{PV} \int_{-\pi}^\pi \varphi(e^{i(s - u)}) \cot \frac u2 \, du = i \tilde\varphi(e^{is}) . $$
Son integraldeki bütün sayılar gerçektir.
2. $C\varphi$ diskte holomorftur ve sınır değerleri $\frac12 (\varphi + S\varphi)$'dir. Demek ki $F$'nin sınır değerleri $\varphi + S\varphi - m = \varphi + i\tilde\varphi$'dir. Ve $F(0) = 2 \cdot \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau)}{\tau} \, d\tau - m = 2m - m = m$ gerçektir.
3. $F(z) = z^n$ fonksiyonunun sınır değerleri $\cos ns + i \sin ns$'dir ve $F(0) = 0$'dır. Madde 2, çember üzerindeki gerçek kısmı $\cos ns$ ve 0'daki değeri gerçek olan başka bir $F_1$ fonksiyonu verir. $F_1 - F$ farkının gerçek kısmı harmoniktir ve sınır değerleri 0'dır, dolayısıyla 0'dır. O zaman $F_1 - F$ sabit ve salt sanaldır, 0'da ise gerçektir. Demek ki $F_1 = F$ ve $\tilde\varphi = \sin ns$'dir.

   İkinci fonksiyon için
$$ \frac{1 + re^{is}}{1 - re^{is}} = \frac{(1 + re^{is})(1 - re^{-is})}{1 - 2r \cos s + r^2} = \frac{1 - r^2 + 2ir \sin s}{1 - 2r \cos s + r^2} . $$
   $r = 2 - \sqrt3$ için $1 + r^2 = 4r$ ve $1 - r^2 = 2\sqrt3 \, r$'dir. Demek ki gerçek kısım $\frac{\sqrt3}{2 - \cos s}$, sanal kısım $\frac{\sin s}{2 - \cos s}$'dir. $\sqrt3$'e böleriz. $\frac{1}{\sqrt3} \cdot \frac{1 + rz}{1 - rz}$ fonksiyonu $|z| \le 1$ için holomorftur ve 0'da gerçektir. Demek ki $\tilde\varphi(e^{is}) = \frac{\sin s}{\sqrt3 \, (2 - \cos s)}$'dir. $s = 1$ için bu 0.33282'dir ve @eq:plem-conjugate-kernel ifadesini hesaplayan bir program aynısını verir.
:::

::: solution exr:plem-lorentz
1. $\frac{1}{1 + x^2} = \frac i2 \Big( \frac{1}{x + i} - \frac{1}{x - i} \Big)$'dir. $F(z) = \frac{i}{2(z + i)}$ olsun. @cor:plem-half-plane koşullarını sağlar, dolayısıyla doğru üzerinde $SF = F$ ve $HF = -iF$'dir. $H$ gerçek fonksiyonları gerçek fonksiyonlara gönderir, dolayısıyla $H\bar F = \overline{HF} = i\bar F$'dir. $\bar F(x) = \frac{-i}{2(x - i)}$ olduğundan doğru üzerinde $\varphi = F + \bar F$'dir. Buradan
$$ H\varphi = -iF + i\bar F = 2 \operatorname{Im} F = \operatorname{Im} \frac{i(x - i)}{x^2 + 1} = \frac{x}{1 + x^2} . $$
Burada $\Phi^+ = F$ ve $\Phi^- = -\bar F$'dir.
2. $x = \tan \vartheta$ ile $\frac{1}{(1 + x^2)^2}$ ve $\frac{x^2}{(1 + x^2)^2}$'nin integralleri $\int_{-\pi/2}^{\pi/2} \cos^2 \vartheta \, d\vartheta$ ve $\int_{-\pi/2}^{\pi/2} \sin^2 \vartheta \, d\vartheta$'dır. İkisi de $\frac\pi2$'dir. $H^2 = -I$ olduğundan $\frac{x}{1 + x^2}$'nin Hilbert dönüşümü $-\frac{1}{1 + x^2}$'dir.
3. Hayır. $\frac{x}{1 + x^2}$ büyük $x$ için $\frac1x$ gibidir ve $[0, R]$ üzerindeki integrali $\frac12 \log(1 + R^2)$'dir.
:::

::: solution exr:plem-residue-line
1. $\operatorname{Im} z > 0$ ve $R > 2|z|$ olsun. $|\tau| \le R$, $\operatorname{Im} \tau \ge 0$ yarım diskinin sınırının $z$'ye göre indisi 1'dir. Demek ki @thm:cif-general-formula gereğince $\frac{F(\tau)}{\tau - z}$'nin onun boyunca integrali $2\pi i F(z)$'dir. Yarım çember üzerinde integrand en çok $\frac BR \cdot \frac2R$ ve uzunluk $\pi R$'dir, dolayısıyla bu parça $R \to \infty$ iken 0'a yakınsar. Doğru üzerinde integrand $O(|\tau|^{-2})$'dir, dolayısıyla $[-R, R]$ üzerindeki integral, doğru üzerindekine yakınsar. $\operatorname{Im} z < 0$ için integrand, yarım diski içeren bir açık küme üzerinde holomorftur ve integral her $R$ için 0'dır.
2. Doğru üzerindeki $F$ fonksiyonu süreklidir ve $|F(x)| \le \frac{B}{1 + |x|}$'tir, dolayısıyla $L^2(\mathbb{R})$'dedir. Varsayımlar, doğru üzerinde $F$ için, büyük $|x|$ için düzgün olarak geçerli bir Hölder koşulu vermez. Bu yüzden $0 < \eta \le 1$ ile $F_\eta(z) = F(z + i\eta)$ olsun. $\frac\eta2$ yarıçaplı diskler üzerinde Cauchy kestirimi, $F_\eta'$ türevinin doğru üzerinde sınırlı olduğunu gösterir. Demek ki $F_\eta$, @eq:plem-line-class koşulunu sağlar ve madde 1 gereğince Cauchy integrali alt yarı düzlemde 0'dır. O zaman @eq:plem-line-jump içinde $\Phi^- = 0$, $SF_\eta = F_\eta$ ve $HF_\eta = -iF_\eta$ verir. $\eta \to 0$ iken doğrunun her noktasında $F_\eta \to F$'dir ve $|F_\eta(x)| \le \frac{B}{1 + |x|}$'tir. Demek ki @thm:mct-dominated gereğince $L^2(\mathbb{R})$'de $F_\eta \to F$'dir. $H$, $L^2(\mathbb{R})$ üzerinde süreklidir, dolayısıyla $HF = -iF$'dir. Bu, $H(u + iv) = v - iu$'dur; gerçek kısımlar ve sanal kısımlar $Hu = v$ ve $Hv = -u$ verir.
3. $\frac{1}{(z + i)^2}$ fonksiyonu $\operatorname{Im} z > -1$ için holomorftur ve $\operatorname{Im} z \ge 0$ için $|z + i| \ge \max(1, |z|)$ olduğundan sınırı sağlar. Doğru üzerinde
$$ \frac{1}{(x + i)^2} = \frac{(x - i)^2}{(1 + x^2)^2} = \frac{x^2 - 1}{(1 + x^2)^2} - i \, \frac{2x}{(1 + x^2)^2} . $$
Demek ki $\frac{x^2 - 1}{(1 + x^2)^2}$'nin $H$'si $-\frac{2x}{(1 + x^2)^2}$, $\frac{2x}{(1 + x^2)^2}$'nin $H$'si $\frac{x^2 - 1}{(1 + x^2)^2}$'dir. $x = 0.7$'de bunlar $-0.63060$ ve $-0.22972$'dir ve esas değerleri hesaplayan bir program aynısını verir.
:::

::: solution exr:plem-not-continuous
1. $|z| < 1$ için $1 - z$ sayısının gerçek kısmı pozitif, modülü 2'den küçüktür. Demek ki $L(z) = \log \frac{4}{1 - z}$ için $\operatorname{Re} L > \log 2 > 0$ ve $|\operatorname{Im} L| < \frac\pi2$'dir. Buradan $L$'nin esas logaritması tanımlıdır ve $f = \log L$ holomorftur. 1 dışındaki bir sınır noktasında aynı formüller holomorf bir devam tanımlar. $z \to 1$ iken $\operatorname{Re} L = \log \frac{4}{|1 - z|} \to \infty$'dur, $\operatorname{Im} L$ ise sınırlı kalır. Demek ki $v = \arg L = \arctan \frac{\operatorname{Im} L}{\operatorname{Re} L} \to 0$'dır ve $v$, $v(1) = 0$ ile, kapalı disk üzerinde süreklidir. Ama $u = \log |L| \to \infty$'dur. Büyüme yavaştır: $z = 1 - 10^{-6}$'da $u = 2.72$'dir.
2. $0 \le \varrho \le 1$ ve $|s| \le \frac\pi2$ olan $z = \varrho e^{is}$'nin 1'e uzaklığı en az $|\sin s| \ge \frac2\pi |s|$'dir ve $\frac\pi2 \le |s| \le \pi$ için en az 1'dir. Demek ki $|s| \le \frac\pi2$ için $|L| \le \log \frac{2\pi}{|s|} + \frac\pi2$'dir ve
$$ |f(\varrho e^{is})| \le |v| + |\log |L|| \le \frac\pi2 + |\log \log 2| + \log \Big( 1 + \frac\pi2 + \log \frac{2\pi}{|s|} \Big) . $$
Bu biçimde bir sınır bütün $s$'ler için geçerlidir ve karesi integrallenebilirdir. $\varrho \to 1$ iken $s \ne 0$ için $f(\varrho e^{is}) \to f(e^{is})$'dir, dolayısıyla @thm:mct-dominated gereğince yakınsama $L^2(\Gamma)$'da geçerlidir. $\varrho < 1$ için $f(z) = \sum_{n \ge 0} c_n z^n$ kuvvet serisi, $f(\varrho e^{is})$'nin Fourier katsayılarının $n \ge 0$ için $c_n \varrho^n$, $n < 0$ için 0 olduğunu gösterir. Limitte $f$'nin katsayıları $c_n$ ve 0'dır.
3. @thm:plem-l2 ve @eq:plem-circle gereğince $L^2(\Gamma)$'da $Sf = f$'dir. $\bar f$ fonksiyonunun $n = 0$ için katsayısı $\bar c_0$'dır ve ötekilerin hepsi $n < 0$ içindir. Demek ki $S(\bar f - \bar c_0) = -(\bar f - \bar c_0)$ ve $S\bar f = -\bar f + 2\bar c_0$'dır. Burada $c_0 = f(0) = \log \log 4$ gerçektir. $v = \frac{1}{2i} (f - \bar f)$ ile
$$ Sv = \frac{1}{2i} \big( f + \bar f - 2c_0 \big) = \frac1i \big( u - f(0) \big) . $$
$u$ fonksiyonu 1'in yakınında sınırlı değildir ve başka yerlerde süreklidir. Demek ki $v$ sürekli olduğu hâlde $Sv$, hiçbir sınırlı fonksiyona hemen hemen her yerde eşit değildir.
4. $P_+ v = \frac12 (v + Sv)$ fonksiyonu $\frac{1}{2i} (f - c_0)$'dır. $|z| < 1$ için $\frac{1}{\tau - z}$'yi bir geometrik seriye açın. Bu $(Cv)(z) = \sum_{n \ge 0} \hat v(n) z^n$ verir ve $\hat v(n)$, $n \ge 0$ için $P_+ v$'nin katsayısıdır. Demek ki diskte $(Cv)(z) = \frac{1}{2i} (f(z) - f(0))$'dır. Modülü $z \to 1$ iken $\infty$'a ıraksar.
:::

::: solution exr:plem-not-lipschitz
1. $-i = e^{-i\pi/2}$ olduğundan $1 - e^{is} = -2i \sin \frac s2 \, e^{is/2} = r \, e^{i(s - \pi)/2}$'dir. $\beta = \frac{s - \pi}{2}$ açısı $-\frac\pi2$ ile $\frac\pi2$ arasındadır, dolayısıyla $\log(1 - z) = \log r + i\beta$'dır. $\cos \beta = \sin \frac s2 = \frac r2$ ve $\sin \beta = -\cos \frac s2$ ile
$$ \begin{aligned} u &= r \, (\log r \, \cos \beta - \beta \sin \beta) = \frac{r^2}{2} \log r + \beta r \cos \frac s2 , \\ v &= r \, (\beta \cos \beta + \log r \, \sin \beta) = \frac{\beta r^2}{2} - r \log r \, \cos \frac s2 . \end{aligned} $$
2. $s \in [0, 2\pi]$'nin $r$, $\beta$ ve $\cos \frac s2$ fonksiyonlarının türevleri sınırlıdır. $r^2 \log r$'nin $r$'ye göre türevi $2r \log r + r$'dir ve bu $0 < r \le 2$ için sınırlıdır. Demek ki $u$'nun $(0, 2\pi)$ üzerinde sınırlı bir türevi vardır. $[0, 2\pi]$ üzerinde süreklidir ve iki uçtaki değeri 0'dır. Demek ki $u$, $2\pi$ periyotlu bir fonksiyon olarak Lipschitz süreklidir. Ama $\frac{v(e^{is})}{s} = \frac{\beta r^2}{2s} - \frac rs \log r \, \cos \frac s2$, $\frac rs \to 1$ olduğundan, $s \to 0+$ için $\log \frac1s$ gibidir. Sınırlı değildir, oysa $v(1) = 0$'dır. Demek ki $v$ Lipschitz sürekli değildir. Örneğin $s = 0.001$ için $\frac us = -1.574$ ve $\frac vs = 6.907$'dir.
3. $w \to 0$ iken $w \log w \to 0$ olduğundan $f$ fonksiyonu kapalı disk üzerinde süreklidir ve açık diskte holomorftur. $|z| \le 1$ için $F = \frac12 f$ ve $|z| \ge 1$ için $G(z) = -\frac12 \overline{f(1/\bar z)}$ koyun. $\overline{f(\bar w)}$'nin $w$'ye göre bir kuvvet serisi olduğundan $G$ fonksiyonu $|z| > 1$ için holomorftur. $\infty$'da $-\frac12 \overline{f(0)} = 0$'a yakınsar. Çember üzerinde $F - G = \frac12 (f + \bar f) = u$'dur. @thm:plem-boundary-values teoreminin ispatındaki teklik gereğince $F$ ve $G$, $Cu$'nun iki taraftaki değerleridir. Demek ki $Su = F + G = \frac12 (f - \bar f) = iv$'dir.
4. @eq:plem-privalov-split içinde yalnızca üçüncü terim $\alpha < 1$'i kullandı. $\alpha = 1$ için bu terim en çok $B\delta \int_{2\delta}^{2\pi} \frac{du}{u} = B\delta \log \frac\pi\delta$'dır. Öteki terimler en çok $B\delta$'dır. Demek ki $|t - t'|$ küçükse $|S\varphi(t) - S\varphi(t')| \le B \, \lVert \varphi \rVert_1 \, |t - t'| \, \big( 1 + \log \frac{1}{|t - t'|} \big)$'dir. Madde 2 gereğince logaritma atılamaz.
:::

::: solution exr:plem-bertrand-product
1. Solda iç integral $\pi i \, \varphi(\tau) (S\psi)(\tau)$'dur, dolayısıyla sol taraf $(\pi i)^2 S(\varphi \, S\psi)(t) = -\pi^2 S(\varphi \, S\psi)(t)$'dir. Sağda @eq:plem-fractions şunu verir:
$$ \operatorname{PV} \int_\Gamma \frac{\varphi(\tau) \psi(\tau_1)}{(\tau - t)(\tau_1 - \tau)} \, d\tau = \pi i \, \psi(\tau_1) \, \frac{(S\varphi)(t) - (S\varphi)(\tau_1)}{\tau_1 - t} . $$
$\tau_1$ üzerinden integral $(\pi i)^2 \big( S\varphi \, S\psi - S(\psi \, S\varphi) \big)(t)$'dir. Demek ki @eq:plem-poincare-bertrand eşitliğinin $-\pi^2$'ye bölümü $S(\varphi \, S\psi) = \varphi\psi + S\varphi \, S\psi - S(\psi \, S\varphi)$'dir ve bu, @eq:plem-tricomi eşitliğidir.
2. $\Phi = C\varphi$ ve $\Psi = C\psi$ olsun. @eq:plem-products gereğince $\varphi \, S\psi + \psi \, S\varphi = 2\Phi^+ \Psi^+ - 2\Phi^- \Psi^-$'dir. Birinci çarpım içeriden, ikincisi, $\infty$'daki limiti 0 olmak üzere, dışarıdan bir sınır değeridir. @thm:plem-boundary-values gereğince toplamın $S$ ile görüntüsü $2\Phi^+ \Psi^+ + 2\Phi^- \Psi^-$'dir. Öteki tarafta
$$ \varphi\psi + S\varphi \, S\psi = (\Phi^+ - \Phi^-)(\Psi^+ - \Psi^-) + (\Phi^+ + \Phi^-)(\Psi^+ + \Psi^-) = 2\Phi^+ \Psi^+ + 2\Phi^- \Psi^- . $$
3. $S = iH$ ile sol taraf $i^2 H(\varphi \, H\psi + \psi \, H\varphi)$'dir ve $S\varphi \, S\psi = -H\varphi \, H\psi$'dir. Demek ki
$$ H(\varphi \, H\psi + \psi \, H\varphi) = H\varphi \, H\psi - \varphi\psi . $$
$\varphi = \psi = \frac{1}{1 + x^2}$ için $H\varphi = \frac{x}{1 + x^2}$'dir. Sol taraf $\frac{2x}{(1 + x^2)^2}$'nin $H$'sidir, o da $\frac{x^2 - 1}{(1 + x^2)^2}$'dir. Sağ taraf $\frac{x^2}{(1 + x^2)^2} - \frac{1}{(1 + x^2)^2}$'dir. İkisi uyuşur.
:::

::: solution exr:plem-double-layer
1. $D$, eğrinin sol tarafındadır, dolayısıyla $y$'deki birim teğet vektör $i\nu(y)$ ve $dy = i\nu(y) \, ds$'dir. Buradan
$$ \frac{1}{2\pi i} \cdot \frac{dy}{y - x} = \frac{\nu(y)}{2\pi (y - x)} \, ds = \frac{\overline{(y - x)} \, \nu(y)}{2\pi \, |y - x|^2} \, ds . $$
$p$ ve $q$ karmaşık sayıları için $\bar p q$'nun gerçek kısmı $p \cdot q$ iç çarpımıdır. Demek ki son kesrin gerçek kısmı $\frac{(y - x) \cdot \nu(y)}{2\pi |y - x|^2}$'dir. Gerçek $\varphi(y)$ sayısıyla çarpın ve integral alın: $\operatorname{Re} C\varphi(x) = -W(x)$.
2. @eq:plem-difference-kernel içindeki kotanjant gerçek olduğundan, parametreyle, $ds$ ile birlikte çekirdek $-\operatorname{Re} \frac{1}{2\pi i} \frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)} = -\frac{1}{2\pi} \operatorname{Im} \frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)} = -\frac{1}{2\pi} \operatorname{Im} w(s, \sigma)$'dır. @prop:plem-hilbert-kernel gereğince $w$ süreklidir, dolayısıyla çekirdek sınırlıdır. Bu aynı zamanda @lem:layr-kernel lemmasının bir parçasıdır. $|\tau - t| > \varepsilon$ üzerindeki integralde madde 1'in hesabı $x = t$ ile geçerlidir. $\varepsilon \to 0$ için $K\varphi = -\operatorname{Re} \frac{1}{2\pi i} \cdot \pi i S\varphi = -\frac12 \operatorname{Re} S\varphi$ verir.
3. @eq:plem-jump gereğince $W = -\operatorname{Re} \Phi$'nin limitleri içeriden $-\frac12 \varphi - \frac12 \operatorname{Re} S\varphi = K\varphi - \frac12 \varphi$, dışarıdan $K\varphi + \frac12 \varphi$'dir. $\varphi = 1$ için madde 2 gereğince $K1 = -\frac12$'dir (@lem:layr-gauss lemmasına da bakın), dolayısıyla limitler $-1$ ve 0'dır. Bunlar, her sürekli yoğunluk için doğru olan, Bölüm 5'in sıçrama formülleridir (@eq:layr-double-jump). Bu, @exr:plem-not-continuous ile çelişmez: gerçek sürekli bir yoğunluk için $\operatorname{Re} \Phi$'nin $\Gamma$ üzerinde limitleri vardır, limitleri olmayabilen yalnızca $\operatorname{Im} \Phi$'dir.
4. @eq:plem-ellipse gereğince $\Phi^+ = \frac23 \tau$'dur, dolayısıyla $W$'nin içeriden limiti $-\frac23 \varphi$'dir. Madde 3 gereğince $K\varphi = -\frac23 \varphi + \frac12 \varphi = -\frac16 \varphi$'dir. Demek ki $\varphi$, $K$'nin $-\frac16$ özdeğerli bir özfonksiyonudur. @prop:layr-ellipse içinde bu, $q = \frac13$ ile $n = 1$ durumudur. Bir program $K\varphi(\gamma(1)) = -0.18010$ verir ve $\varphi(\gamma(1)) = 1.08060$'tır.
:::

::: solution exr:plem-self-adjoint
1. $\alpha < 1$ ile $\varphi, \psi \in C^\alpha(\Gamma)$ olsun. $ds = \bar T \, dt$ olduğundan ve $T$'nin parametreye göre sürekli bir türevi olduğundan $\bar\psi \bar T \in C^\alpha(\Gamma)$'dır. @eq:plem-pairing gereğince
$$ \int_\Gamma S\varphi \; \bar\psi \, ds = \int_\Gamma S\varphi \; \bar\psi \bar T \, dt = -\int_\Gamma \varphi \, S(\bar\psi \bar T) \, dt = -\int_\Gamma \varphi \, T \, S(\bar\psi \bar T) \, ds . $$
Demek ki $S^* \psi$, $-T \, S(\bar\psi \bar T)$'nin karmaşık eşleniğidir. $S(\bar\psi \bar T)$ içinde $\bar\psi \bar T \, d\tau = \bar\psi \, ds$'dir. $-\frac{1}{\pi i}$'nin eşleniği $\frac{1}{\pi i}$'dir. Bu, formülü verir.
2. $\psi \in C^\alpha(\Gamma)$ için iki operatörün farkı şudur:
$$ (S\psi - S^* \psi)(t) = \frac{1}{\pi i} \int_\Gamma k(t, \tau) \, \psi(\tau) \, ds(\tau) , \qquad k(t, \tau) = \frac{T(\tau)}{\tau - t} - \frac{\overline{T(t)}}{\bar\tau - \bar t} . $$
$\sigma$, $\Gamma$ boyunca $t$'den $\tau$'ya olan işaretli uzunluk olsun. O zaman $\tau - t = T(t) \sigma + O(\sigma^2)$ ve $T(\tau) = T(t) + O(\sigma)$'dır, dolayısıyla iki kesir de $\frac1\sigma + O(1)$'dir. Buradan $k$ sınırlıdır ve integral mutlak yakınsar. $S^* = S$ ise her $\psi \in C^1(\Gamma)$ için bu integral hemen hemen her $t$ için 0'dır. $t \ne \tau$ için $k$ fonksiyonu süreklidir ve sınırlıdır, dolayısıyla @thm:mct-dominated gereğince integral $t$'ye göre süreklidir ve bütün $t$'ler için 0'dır. Sabit bir $t$ için, küçük bir yayın dışında 0 olan $\psi$ fonksiyonlarını alın. Bu, bütün $\tau \ne t$'ler için $k(t, \tau) = 0$ olduğunu gösterir ve $|T(t)| = 1$ olduğundan iddia budur.
3. Düzlemi, $t = 0$ ve $T(0) = 1$ olacak biçimde öteleyin ve döndürün. 2. maddenin eşitliği değişmez: $\vartheta$ açısı kadar döndürürsek iki tarafa da $e^{2i\vartheta}$ çarpanı gelir. Şimdi $\tau = re^{i\beta} \ne 0$ için $T(\tau) = \frac{\tau}{\bar\tau} = e^{2i\beta}$'dır. $\sigma$, $\Gamma$ üzerinde 0'dan $\tau$'ya olan uzunluk olsun ve $0 < \sigma < \ell$ olsun; burada $\ell$, $\Gamma$'nın uzunluğudur. O zaman $r > 0$'dır ve $\beta$ sürekli seçilirse $r$ ve $\beta$, $\sigma$'nın türevlenebilir fonksiyonlarıdır. $T = \frac{d\tau}{d\sigma} = (r' + ir\beta') e^{i\beta}$ eşitliğinden $r' + ir\beta' = e^{i\beta}$, yani $r' = \cos \beta$ ve $r\beta' = \sin \beta$ elde ederiz. Demek ki
$$ \Big( \frac{\sin \beta}{r} \Big)' = \frac{\cos \beta \; r\beta' - \sin \beta \; r'}{r^2} = \frac{\cos \beta \sin \beta - \sin \beta \cos \beta}{r^2} = 0 . $$
4. Demek ki bir $\kappa$ sabitiyle $\sin \beta = \kappa r$'dir. $r$ ile çarpın: $\tau = x + iy$ ile $\Gamma$'nın bütün noktaları $y = \kappa (x^2 + y^2)$'yi sağlar. $\kappa = 0$ ise $\Gamma$ bir doğrunun üzerindedir. Bu olanaksızdır, çünkü $x$'i en büyük olan noktada $\gamma'$ türevi 0 olurdu. Demek ki $\Gamma$, yarıçapı $\frac{1}{2|\kappa|}$ ve merkezi $\frac{i}{2\kappa}$ olan çemberin üzerindedir. Bu çemberin bir noktası $\Gamma$ üzerinde olmasaydı, çember üzerindeki açıyı $\Gamma$ üzerinde sürekli bir gerçek fonksiyon olarak kullanabilirdik. En büyük değerinde $\gamma'$ yine 0 olurdu. Demek ki $\Gamma$ bütün çemberdir.

   Tersine, $\Gamma$, $R$ yarıçaplı bir çember olsun. $\gamma(s) = a + Re^{is}$ ile, parametreyle yazılan $S$ operatörü $a$ ve $R$'ye bağlı değildir ve $ds$, $R$ çarpı birim çember üzerindeki uzunluktur. Demek ki birim çembere bakmak yeter. Orada $S$, @thm:plem-l2 gereğince üniterdir, dolayısıyla $S^* = S^{-1}$'dir ve $S^2 = I$, $S^{-1} = S$ verir.
:::

::: solution exr:plem-compute-near
1. $a = 0$ ve $b = 3$ ile @ex:plem-one-over gereğince $\varphi(\tau) = -\frac{1}{3\tau} + \frac{1}{3(\tau - 3)}$'tür. İkinci terim $\Gamma$'nın iç bölgesinde, birincisi dış bölgesinde holomorftur. Demek ki içeride $C\varphi(z) = \frac{1}{3(z - 3)}$'tür.
2. Hatalar bu tablonun “düz” ve “$\varphi(t)$” sütunlarındadır.

| $d$ | $n$ | düz | $\varphi(t)$ | doğrusal terim |
| --- | --- | --- | --- | --- |
| 0.1 | 64 | $9.4 \cdot 10^{-3}$ | $5.9 \cdot 10^{-4}$ | $2.6 \cdot 10^{-5}$ |
| 0.1 | 256 | $1.5 \cdot 10^{-7}$ | $9.3 \cdot 10^{-9}$ | $4.0 \cdot 10^{-10}$ |
| 0.1 | 1024 | $< 10^{-15}$ | $< 10^{-15}$ | $< 10^{-15}$ |
| 0.01 | 64 | $0.25$ | $1.6 \cdot 10^{-3}$ | $6.8 \cdot 10^{-6}$ |
| 0.01 | 256 | $7.9 \cdot 10^{-2}$ | $5.2 \cdot 10^{-4}$ | $2.1 \cdot 10^{-6}$ |
| 0.01 | 1024 | $1.1 \cdot 10^{-3}$ | $6.9 \cdot 10^{-6}$ | $2.9 \cdot 10^{-8}$ |
| 0.001 | 64 | $0.31$ | $2.0 \cdot 10^{-4}$ | $8.3 \cdot 10^{-8}$ |
| 0.001 | 256 | $0.22$ | $1.5 \cdot 10^{-4}$ | $6.0 \cdot 10^{-8}$ |
| 0.001 | 1024 | $0.43$ | $2.8 \cdot 10^{-4}$ | $1.2 \cdot 10^{-7}$ |

3. İlk iki terim $\tau$'ya göre bir polinomdur, dolayısıyla $\Gamma$'nın içinde Cauchy integralleri, $\varphi'(t) = -\frac{2t - 3}{t^2 (t - 3)^2}$ ile, $\varphi(t) + \varphi'(t)(z - t)$'dir. Hatalar son sütundadır. $d = 0.01$ ve $d = 0.001$ için her çıkarma hatayı yaklaşık $d$ çarpanıyla küçültür. Hata $t$'ye yakın düğümlerden gelir ve kabaca, yoğunluğun $t$'ye $d$ uzaklığındaki büyüklüğü kadardır. Bu büyüklük $\varphi$ için 1, $\varphi - \varphi(t)$ için yaklaşık $d$ ve $\varphi_2$ için yaklaşık $d^2$'dir. Ama bu, türevini hesaplayabildiğimiz bir yoğunluk gerektirir.
:::

::: solution exr:plem-lean
$|x| > \varepsilon$ kümesi $x \mapsto -x$ altında değişmez ve $\frac{f(x)}{x}$ bir tek fonksiyondur. Demek ki her $\varepsilon$ için integral, `integral_neg_eq_self` gereğince, kendi negatifine eşittir ve 0'dır. Bu, $\frac{f(x)}{x}$ integrallenebilir değilse de doğrudur, çünkü o zaman Mathlib integrale 0 değerini verir.

```lean
import Mathlib.MeasureTheory.Group.Integral
import Mathlib.MeasureTheory.Integral.Bochner.Set
import Mathlib.MeasureTheory.Measure.Haar.Unique
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory Filter Topology

theorem pv_even (f : ℝ → ℝ) (hf : ∀ x, f (-x) = f x) :
    Tendsto (fun ε : ℝ => ∫ x in {x : ℝ | ε < |x|}, f x / x) (𝓝[>] 0) (𝓝 0) := by
  have h (ε : ℝ) : ∫ x in {x : ℝ | ε < |x|}, f x / x = 0 := by
    have hm : MeasurableSet {x : ℝ | ε < |x|} :=
      (isOpen_lt continuous_const continuous_abs).measurableSet
    rw [← integral_indicator hm]
    set g : ℝ → ℝ := Set.indicator {x : ℝ | ε < |x|} fun x => f x / x with hg
    have odd (x : ℝ) : g (-x) = -g x := by
      by_cases hx : ε < |x|
      · simp [hg, hx, hf, div_neg]
      · simp [hg, hx]
    have key := integral_neg_eq_self g volume
    simp only [odd, integral_neg] at key
    linarith
  simp only [h]
  exact tendsto_const_nhds
```
:::
