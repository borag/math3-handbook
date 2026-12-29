---
title: Alıştırmalar
source: content/N24-integral-equations/06-cauchy-plemelj/exercises.md
source_hash: "e5bf5a51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:plem-square {level=1}
$\Gamma$ birim çember olsun.

1. $\varphi(\tau) = \tau^2$ için $\Phi$, $\Phi^+$, $\Phi^-$ ve $S\varphi$'yi bulun.
2. Aynısını $\varphi(\tau) = (\operatorname{Re} \tau)^2$ için yapın.
:::

::: exercise exr:plem-inverse {level=1}
$\Gamma$, 0'ı $D$ iç bölgesinde bulunduran, $C^2$ sınıfından bir kapalı eğri ve $\varphi(\tau) = \frac1\tau$ olsun.

1. $S\varphi$'yi @eq:plem-subtracted eşitliğinden hesaplayın.
2. 0, $\Gamma$'nın dış bölgesindeyse $S\varphi$ nedir?
:::

::: exercise exr:plem-segment-value {level=1}
$-1 < x < 1$ olsun.

1. $\int_{-1}^1 \frac{t - x}{(t - x)^2 + \varepsilon^2} \, dt$'yi hesaplayın ve $\varepsilon \to 0$ alın. @eq:plem-log-principal içindeki $\operatorname{PV} \int_{-1}^1 \frac{dt}{t - x}$ ile karşılaştırın.
2. $\operatorname{PV} \int_{-1}^1 \frac{t}{t - x} \, dt$'yi hesaplayın.
3. $x - \varepsilon$'dan $x + \varepsilon^2$'ye kadar olan aralığı dışarıda bırakırsak $\int \frac{dt}{t - x}$'te ne olur?
:::

::: exercise exr:plem-ray {level=1}
1. $\log z$, $[0, \infty)$ ışını üzerinde olmayan noktalarda, sanal kısmı 0 ile $2\pi$ arasında olan dal olsun. Işın 0'dan $\infty$'a gider. $\log z$'nin sıçramasını, yani soldan limit eksi sağdan limiti hesaplayın.
2. Esas logaritmanın, $-\infty$'dan 0'a giden ışın üzerindeki sıçramasını hesaplayın.
3. @eq:plem-end-log ifadesinin birinci terimindeki $-\frac{1}{2\pi i}$ çarpanını madde 1 ile açıklayın.
:::

::: exercise exr:plem-small-circle {level=2}
Bu alıştırmada $S1 = 1$'i başka bir yolla ispatlayacaksınız. $t = \gamma(s)$, $C^2$ sınıfından $\Gamma$ kapalı eğrisinin bir noktası olsun ve $\varepsilon$ küçük olsun. $\Gamma_\varepsilon$, $\Gamma$'nın $|\tau - t| > \varepsilon$ olan parçası ve $c_\varepsilon$, $|\tau - t| = \varepsilon$ çemberinin bir yayı olsun. Bu yay $\Gamma_\varepsilon$'un sonundan başına gider ve $\Gamma$'nın sağ tarafından geçer.

1. $\Gamma_\varepsilon$ ve $c_\varepsilon$'dan oluşan kapalı eğrinin $t$'ye göre indisinin 1 olduğunu gösterin. *İpucu: Onu, küçük bir $\rho > 0$ ile, $\Gamma$'nın bir $z_\rho(s)$ noktasına göre indisiyle karşılaştırın.*
2. $\varepsilon \to 0$ için $\int_{c_\varepsilon} \frac{d\tau}{\tau - t}$'nin limitini hesaplayın ve $S1 = 1$ olduğu sonucunu çıkarın.
3. $\Gamma$ bir karenin sınırı olsun. $t$ bir köşeyse $\operatorname{PV} \int_\Gamma \frac{d\tau}{\tau - t}$'nin değeri nedir?
:::

::: exercise exr:plem-unequal {level=2}
$\Gamma$ birim çember, $\varphi(\tau) = \operatorname{Re} \tau$ ve $t = e^{is}$ olsun. $\Gamma$'nın bir parçasını dışarıda bırakır ve $\varepsilon \to 0$ için $\int \frac{\varphi(\tau)}{\tau - t} \, d\tau$'nun limitine bakarız.

1. $s - \varepsilon$ ile $s + 3\varepsilon$ arasındaki açıları dışarıda bırakın. Limiti bulun.
2. $s - \varepsilon$ ile $s + \varepsilon^2$ arasındaki açıları dışarıda bırakın. Limit hangi $s$ için vardır?
3. Şimdi $\Gamma$, $C^2$ sınıfından herhangi bir kapalı eğri ve $\varphi \in C^\alpha(\Gamma)$ olsun. $t$'nin iki tarafında eşit uzunlukta iki yayı dışarıda bırakırsak esas değeri elde ettiğimizi gösterin.
:::

::: exercise exr:plem-from-jump {level=2}
$\Gamma$ birim çember ve $\varphi(t) = \frac{1}{(2t - 1)(t - 2)}$ olsun.

1. $\Gamma$ üzerinde olmayan noktalarda holomorf olan, iki taraftan $\Gamma$'ya $\Phi^+ - \Phi^- = \varphi$ olan sürekli genişlemeleri olan ve $\infty$'da 0'a yakınsayan bir $\Phi$ fonksiyonu bulun. Hiçbir integral hesaplamayın. Neden yalnızca bir tane vardır?
2. Sıçraması aynı olan ve bir $B$ sayısıyla, $\Gamma$ üzerinde olmayan noktalarda $|\Phi(z)| \le B \, (1 + |z|)$'yi sağlayan bütün fonksiyonları bulun.
3. 1. maddedeki gibi olan ve ayrıca $\Phi(0) = 0$'ı sağlayan bir fonksiyon var mıdır?
:::

::: exercise exr:plem-double-pole {level=2}
$\psi$, $\mathbb{R}$ üzerinde, iki sürekli türevi olan, kompakt destekli bir fonksiyon olsun.

1. $\displaystyle \lim_{\varepsilon \to 0+} \int_{-\infty}^\infty \frac{\psi(x)}{(x - i\varepsilon)^2} \, dx = \operatorname{PV} \int_{-\infty}^\infty \frac{\psi'(x)}{x} \, dx + \pi i \, \psi'(0)$ olduğunu gösterin.
2. 1. maddedeki esas değerin, $\int_{|x| > \varepsilon} \frac{\psi(x)}{x^2} \, dx - \frac{2\psi(0)}{\varepsilon}$'un limiti olduğunu gösterin.
3. 1. maddedeki limiti $\psi(x) = e^{-x^2}$ için hesaplayın. Nasıl negatif olabilir?
:::

::: exercise exr:plem-transpose {level=2}
$0 < \alpha \le 1$ ile $\varphi, \psi \in C^\alpha(\Gamma)$ olsun.

1. @eq:plem-pairing eşitliğini sıçrama formülleri olmadan ispatlayın. *İpucu: $|\tau - t| > \varepsilon$ olan bütün $(t, \tau)$'ların kümesi üzerinde Fubini teoremini, limit için de @prop:plem-principal-value içindeki madde 4'ü kullanın.*
2. $\int_\Gamma S\varphi \, dt = -\int_\Gamma \varphi \, dt$ ve $\int_\Gamma \varphi \, S\varphi \, dt = 0$ olduğunu gösterin.
:::

::: exercise exr:plem-conjugate {level=2}
$\Gamma$ birim çember olsun ve $0 < \alpha < 1$ ile $\varphi \in C^\alpha(\Gamma)$'nın değerleri gerçek olsun. $m = \frac{1}{2\pi} \int_{-\pi}^\pi \varphi(e^{i\sigma}) \, d\sigma$ olsun.

1. Aşağıdaki gerçek fonksiyonla $S\varphi = m + i\tilde\varphi$ olduğunu gösterin:
$$ \tilde\varphi(e^{is}) = \frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi \varphi(e^{i(s - u)}) \cot \frac u2 \, du . $$ {#eq:plem-conjugate-kernel}
2. $F = 2C\varphi - m$'nin birim diskte holomorf olduğunu, sınır değerlerinin $\varphi + i\tilde\varphi$ olduğunu ve $F(0)$'ın gerçek olduğunu gösterin. Demek ki $\tilde\varphi$, sınır değerleri $\varphi$ olan harmonik fonksiyonun harmonik eşleniğinin sınır değeridir.
3. $n \ge 1$ ile $\varphi(e^{is}) = \cos ns$ için ve $\varphi(e^{is}) = \frac{1}{2 - \cos s}$ için $\tilde\varphi$'yi hesaplayın. *İpucu: İkinci fonksiyon için $r = 2 - \sqrt3$ ile $\frac{1 + rz}{1 - rz}$'ye bakın.*
:::

::: exercise exr:plem-lorentz {level=2}
Doğru üzerinde $\varphi(x) = \frac{1}{1 + x^2}$ olsun.

1. $\varphi$'yi $\Phi^+ - \Phi^-$ olarak yazın ve $H\varphi(x) = \frac{x}{1 + x^2}$ olduğunu gösterin.
2. İki integrali de hesaplayarak $\lVert H\varphi \rVert_2 = \lVert \varphi \rVert_2$ olduğunu kontrol edin ve $\frac{x}{1 + x^2}$'nin $H$'sini bulun.
3. $\varphi$ fonksiyonu integrallenebilirdir. $H\varphi$ integrallenebilir midir?
:::

::: exercise exr:plem-residue-line {level=2}
$F$, kapalı üst yarı düzlemi içeren bir açık küme üzerinde holomorf olsun ve $\operatorname{Im} z \ge 0$ için $|F(z)| \le \frac{B}{1 + |z|}$ olduğunu varsayın. Bu alıştırmada @cor:plem-half-plane sonucunu $F$ için, @lem:plem-glue olmadan, rezidülerle ispatlayacaksınız.

1. $\frac{F(\tau)}{\tau - z}$'nin, büyük bir yarım diskin sınırı boyunca integralini alın. $\frac{1}{2\pi i} \int_{-\infty}^\infty \frac{F(\tau)}{\tau - z} \, d\tau$'nun $\operatorname{Im} z > 0$ için $F(z)$, $\operatorname{Im} z < 0$ için 0 olduğunu gösterin.
2. $u$ ve $v$, doğru üzerinde $F$'nin gerçek kısmı ve sanal kısmı olsun. $Hu = v$ ve $Hv = -u$ olduğunu gösterin.
3. $\frac{x^2 - 1}{(1 + x^2)^2}$'nin ve $\frac{2x}{(1 + x^2)^2}$'nin $H$'sini hesaplamak için $F(z) = \frac{1}{(z + i)^2}$'yi kullanın.
:::

::: exercise exr:plem-not-continuous {level=3}
$\Gamma$ birim çember olsun ve $|z| < 1$ için, esas logaritmalarla, $f(z) = \log \log \frac{4}{1 - z}$ olsun.

1. $f$'nin diskte holomorf olduğunu gösterin. $v = \operatorname{Im} f$'nin kapalı diske sürekli bir genişlemesi olduğunu ve $u = \operatorname{Re} f$'nin $z = 1$'in yakınında sınırlı olmadığını gösterin.
2. $f$'nin $L^2(\Gamma)$'da sınır değerleri olduğunu ve bunların Fourier katsayılarının $n < 0$ için 0 olduğunu gösterin.
3. $Sv = \frac1i (u - f(0))$ olduğunu gösterin. Demek ki $S$, $C(\Gamma)$'yı $C(\Gamma)$'ya, hatta sınırlı fonksiyonlara göndermez.
4. $v$ sürekli yoğunluğunun Cauchy integralinin 1'de içeriden limiti olmadığını gösterin.
:::

::: exercise exr:plem-not-lipschitz {level=3}
$\Gamma$ birim çember olsun ve esas logaritmayla $f(z) = (1 - z) \log(1 - z)$ ve $f(1) = 0$ olsun.

1. $0 < s < 2\pi$ ile $z = e^{is}$ ve $r = 2 \sin \frac s2$ olsun. $1 - z = r e^{i(s - \pi)/2}$ olduğunu gösterin ve $u = \operatorname{Re} f$ ile $v = \operatorname{Im} f$'yi $s$ ve $r$ ile yazın.
2. $\Gamma$ üzerinde $u$'nun Lipschitz sürekli olduğunu, $v$'nin olmadığını gösterin.
3. $Su = iv$ olduğunu gösterin. Demek ki $S$, $C^1(\Gamma)$'yı $C^1(\Gamma)$'ya göndermez.
4. $C^2$ sınıfından herhangi bir kapalı eğri üzerinde $\varphi \in C^1(\Gamma)$ olsun. @thm:plem-privalov teoreminin ispatı $|S\varphi(t) - S\varphi(t')|$ için ne verir?
:::

::: exercise exr:plem-bertrand-product {level=3}
$0 < \alpha < 1$ ile $\varphi, \psi \in C^\alpha(\Gamma)$ olsun.

1. $\varphi(\tau) \psi(\tau_1)$ yoğunluğu için @eq:plem-poincare-bertrand eşitliğinin iki tarafını $S$ operatörüyle yazın. Böyle yoğunluklar için formülün şununla aynı olduğunu gösterin:
$$ S(\varphi \, S\psi + \psi \, S\varphi) = \varphi\psi + S\varphi \, S\psi . $$ {#eq:plem-tricomi}
2. @eq:plem-tricomi eşitliğini $C\varphi$ ve $C\psi$'nin sınır değerleriyle ispatlayın.
3. Doğru üzerinde Hilbert dönüşümü için hangi eşitlik @eq:plem-tricomi eşitliğine karşılık gelir? Onu $\varphi = \psi = \frac{1}{1 + x^2}$ için @exr:plem-lorentz ve @exr:plem-residue-line ile kontrol edin.
:::

::: exercise exr:plem-double-layer {level=3}
$0 < \alpha \le 1$ ile $\varphi \in C^\alpha(\Gamma)$'nın değerleri gerçek olsun. $\nu(y)$, $y \in \Gamma$'daki, dış bölgeye bakan birim normal vektör ve $ds$, $\Gamma$ üzerindeki uzunluk olsun. Düzlemin noktalarını $\mathbb{R}^2$'de vektörler olarak da alırız. $\varphi$'nin *çift tabaka potansiyeli* şudur:
$$ W(x) = \int_\Gamma \frac{(x - y) \cdot \nu(y)}{2\pi \, |x - y|^2} \, \varphi(y) \, ds(y) , \qquad x \notin \Gamma . $$ {#eq:plem-double-layer}
@eq:layr-double içinde bu fonksiyona $D\varphi$, normale $n$ denir. Burada $D$ iç bölge olduğundan $W$ ve $\nu$ yazıyoruz.

1. $W = -\operatorname{Re} C\varphi$ olduğunu gösterin.
2. $x \in \Gamma$ için $K\varphi(x)$, @eq:plem-double-layer içindeki integral olsun. Çekirdeğinin sınırlı olduğunu ve $K\varphi = -\frac12 \operatorname{Re} S\varphi$ olduğunu gösterin.
3. $\Gamma$ üzerinde $W$'nin iki taraftan limitlerini bulun. $\varphi = 1$ için bunlar nedir?
4. $\gamma(s) = 2 \cos s + i \sin s$ elipsi üzerinde $\varphi(\tau) = \operatorname{Re} \tau$ için $K\varphi$'yi hesaplayın.
:::

::: exercise exr:plem-self-adjoint {level=4}
$\Gamma$, $C^2$ sınıfından bir kapalı eğri olsun ve $S^*$, $L^2(\Gamma)$'nın $\int_\Gamma \varphi \bar\psi \, ds$ iç çarpımı için $S$'nin eşleniği olsun. $T(t)$, karmaşık sayı olarak, $\Gamma$'nın $t$'deki birim teğet vektörü olsun; demek ki $d\tau = T(\tau) \, ds$'dir. $S^* = S$ olduğunu varsayın. $\Gamma$'nın bir çember olduğunu gösterin. Şu adımları izleyebilirsiniz.

1. $\psi \in C^\alpha(\Gamma)$ için $(S^* \psi)(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\overline{T(t)}}{\bar\tau - \bar t} \, \psi(\tau) \, ds(\tau)$ olduğunu gösterin.
2. $\Gamma$ üzerindeki bütün $t \ne \tau$ için $T(\tau) \, T(t) = \frac{\tau - t}{\bar\tau - \bar t}$ olduğunu gösterin.
3. $t = 0$ ve $T(0) = 1$ olsun. $\tau = re^{i\beta}$'yı $\Gamma$ üzerindeki uzunluğun fonksiyonu olarak yazın ve $\frac{\sin \beta}{r}$'nin sabit olduğunu gösterin.
4. İspatı bitirin. Her çember için $S^* = S$ olduğunu da gösterin.
:::

::: exercise exr:plem-compute-near {level=2 compute=true}
$\Gamma$, $\gamma(s) = 2 \cos s + i \sin s$ elipsi ve $\varphi(\tau) = \frac{1}{\tau (\tau - 3)}$ olsun. $t = \gamma(1)$ ve $z$, normal üzerinde $t$'ye $d$ uzaklığındaki iç nokta olsun.

1. $\Gamma$'nın içinde $C\varphi$'yi kapalı biçimde bulun.
2. $d = 0.1$, $0.01$, $0.001$ için $C\varphi(z)$'yi, $n = 64$, $256$, $1024$ düğümlü yamuk kuralıyla, $\varphi(t)$'yi çıkarmadan ve çıkararak hesaplayın. Hataları verin.
3. Doğrusal terimi de çıkarın: $\varphi(\tau) = \varphi(t) + \varphi'(t)(\tau - t) + \varphi_2(\tau)$ yazın; burada $\varphi'$, rasyonel fonksiyonun türevidir. İlk iki terimin Cauchy integrali nedir? Hatalar şimdi ne kadar büyüktür ve neden?
:::

::: exercise exr:plem-lean {level=2 lean=true}
$f \colon \mathbb{R} \to \mathbb{R}$ çift fonksiyon olsun. Her $\varepsilon$ için $\int_{|x| > \varepsilon} \frac{f(x)}{x} \, dx = 0$ olduğunu, dolayısıyla $\frac1x$'in $f$'ye karşı esas değerinin 0 olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Esas değer, var olmayan bir integrale bir değer vermek için bir hiledir.” Ne cevap verirdiniz? Sıçrama formüllerini kullanın.
2. İfade yalnızca bir tekil integral içerdiği hâlde $S^2 = I$'yı holomorf fonksiyonlarla ispatladık. Çember üzerinde onlarsız bir ispat bulabilir misiniz? Ya başka bir eğri üzerinde?
3. Bir kapalı eğri üzerindeki gerçek bir fonksiyon, hatalı ölçüm değerleriyle verilmiştir. Onun, içeride holomorf olan bir fonksiyonun gerçek kısmı olup olamayacağını bilmek istiyorsunuz. Bu iyi bir soru mudur? Ölçülen fonksiyonun değerleri karmaşıksa ne olur?
