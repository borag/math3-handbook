---
title: Fourier integralleri
source: content/N5-complex-analysis/06-residues/05-res-fourier.md
source_hash: "ed79a0e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\int_{-\infty}^{\infty} f(x) e^{iax} \, dx$ biçimindeki integrallere, $a$ gerçek olmak üzere, Fourier integralleri denir. Bunların gerçek ve sanal kısımları $\cos ax$ ve $\sin ax$ içeren integralleri verir. $a > 0$ ve üst yarı düzlemde $z = x + iy$ için $|e^{iaz}| = e^{-ay} \le 1$ olur, bu yüzden bu çarpan $S_R$ yarım çemberi üzerinde işimize yarar. Bu kısım, $f$'nin $\frac{1}{|z|}$ gibi azalmasının o zaman yeterli olduğunu gösterir.

## Jordan lemması

İspat şu eşitsizliğe dayanır:
$$ \sin \theta \ge \frac{2\theta}{\pi} , \qquad 0 \le \theta \le \frac{\pi}{2} . $$ {#eq:res-sine-chord}
Sinüs, $[0, \frac{\pi}{2}]$ üzerinde içbükeydir. Bu yüzden grafiği, @fig:res-jordan içindeki resimde görüldüğü gibi, $(0, 0)$ noktasından $(\frac{\pi}{2}, 1)$ noktasına çizilen kirişin üstünde kalır.

::: figure fig:res-jordan {fig=n5-res-jordan width=0.55}
$[0, \pi]$ üzerinde $\sin \theta$ grafiği ve $[0, \frac{\pi}{2}]$ üzerinde $\frac{2\theta}{\pi}$ kirişi; kirişin $[\frac{\pi}{2}, \pi]$ üzerindeki ayna görüntüsü de çizilmiştir. Aradaki fark en büyük değerine $\theta = \arccos \frac{2}{\pi} \approx 0.881$ noktasında ulaşır ve bu değer yaklaşık $0.211$'dir.
:::

::: theorem thm:res-jordan-lemma (Jordan lemması)
$a > 0$ olsun ve $f$, $S_R$ üzerinde sürekli olsun; $M(R) = \max_{S_R} |f|$ olsun. O zaman
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le \frac{\pi}{a} M(R) . $$ {#eq:res-jordan}
Özellikle, $R \to \infty$ iken $M(R) \to 0$ ise integral $0$'a yakınsar.
:::

::: proof
$S_R$ üzerinde $z = R e^{i\theta}$, $|e^{iaz}| = e^{-aR \sin \theta}$ ve $|dz| = R \, d\theta$ olur. İntegrand $\theta = \frac{\pi}{2}$ etrafında simetriktir. @lem:cint-modulus-integral ve @eq:res-sine-chord gereğince şu elde edilir:
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le M(R) \, 2 \int_0^{\pi/2} e^{-aR \sin \theta} R \, d\theta \le 2 M(R) \int_0^{\pi/2} e^{-2aR\theta/\pi} R \, d\theta = \frac{\pi}{a} M(R) \big( 1 - e^{-aR} \big) . $$
Son çarpan $1$'den küçüktür.
:::

::: lean thm:res-jordan-lemma
:::

Buna **Jordan lemması** (Jordan's lemma) denir. Uzunluk kestirimi $\pi R M(R)$ sınırını verir; Jordan lemması $R$ çarpanını ortadan kaldırır. Nedeni şudur: $e^{iaz}$ yayın büyük bölümünde küçüktür ve modülü yalnızca iki ucunun yakınında $1$'e yakındır.

::: example ex:res-cauchy-fourier ($\cos ax/(1 + x^2)$ integrali)
$a > 0$ ve $f(z) = \frac{e^{iaz}}{1 + z^2}$ olsun. Üst yarı düzlemdeki tek kutup $i$'dir ve rezidüsü $\frac{e^{-a}}{2i}$'dir. $S_R$ üzerinde $\frac{1}{1 + z^2}$ çarpanı en çok $\frac{1}{R^2 - 1}$ olur, bu yüzden yay integrali $0$'a yakınsar. Dolayısıyla
$$ \int_{-\infty}^{\infty} \frac{e^{iax}}{1 + x^2} \, dx = 2\pi i \cdot \frac{e^{-a}}{2i} = \pi e^{-a} . $$
Gerçek kısım $\int_{-\infty}^{\infty} \frac{\cos ax}{1 + x^2} \, dx = \pi e^{-a}$ verir. Sinüs kısmı tek fonksiyon olduğu için sanal kısım $0$'dır. İntegral $a$'ya göre çifttir, bu yüzden değeri her gerçek $a$ için $\pi e^{-|a|}$'dır.
:::

$\frac{\cos az}{1 + z^2}$ fonksiyonunun kendisinin integralini almayız. Üst yarı düzlemde $\cos az = \frac12 (e^{iaz} + e^{-iaz})$ olur ve ikinci terim $e^{ay}$ gibi büyür. Olasılıkta bu sonuç, $\frac{1}{\pi(1 + x^2)}$ Cauchy yoğunluğunun karakteristik fonksiyonunun $e^{-|a|}$ olduğunu söyler.

## Girintili konturlar

$\frac{\sin x}{x}$ integrandına $0$'da $1$ değerini verirsek $\mathbb{R}$ üzerinde süreklidir. Jordan lemması için gereken $\frac{e^{iz}}{z}$ fonksiyonunun ise doğru üzerinde, $0$'da bir kutbu vardır. Kutbun etrafından küçük bir yarım çemberle dolanırız. Şu kapalı eğriye **girintili kontur** (indented contour) denir:
$$ [-R, -\varepsilon] + (-T_\varepsilon) + [\varepsilon, R] + S_R , $$
burada $T_\varepsilon$, $C(0, \varepsilon)$ çemberinin $\varepsilon$'dan $-\varepsilon$'a giden üst yarısıdır; böylece $-T_\varepsilon$, $-\varepsilon$'dan $\varepsilon$'a saat yönünde gider. @fig:res-indented konturu gösteriyor. Kutup, eğrinin sınırladığı bölgenin dışında kalır.

::: figure fig:res-indented {fig=n5-res-indented width=0.6}
$\varepsilon = 0.3$ ve $R = 2$ için $\frac{e^{iz}}{z}$ fonksiyonunun girintili konturu: $[-R, -\varepsilon]$ doğru parçası, $0$'ın üstündeki saat yönünde dolaşılan küçük yarım çember, $[\varepsilon, R]$ doğru parçası ve büyük $S_R$ yarım çemberi. $0$ kutbu, yarım dairesel halkayı sınırlayan kapalı eğrinin dışında kalır.
:::

::: lemma lem:res-small-arc (Basit bir kutup etrafında yarım çember)
$f$'nin $c$ noktasında rezidüsü $b$ olan basit bir kutbu olsun ve $T_\varepsilon(t) = c + \varepsilon e^{it}$, $0 \le t \le \pi$ olsun. O zaman $\varepsilon \to 0$ iken $\int_{T_\varepsilon} f(z) \, dz \to \pi i b$ olur.
:::

::: proof
$c$ yakınında $f(z) = \frac{b}{z - c} + g(z)$ yazılır ve $g$ holomorftur; dolayısıyla $c$ merkezli küçük bir disk üzerinde $|g| \le K$ olur. İlk terim $\int_0^\pi \frac{b}{\varepsilon e^{it}} \, i \varepsilon e^{it} \, dt = \pi i b$ verir. İkinci terim, uzunluk kestirimiyle, en çok $\pi \varepsilon K$ verir.
:::

::: lean lem:res-small-arc
:::

Yarım çember, rezidünün yarısını toplar. @exr:res-small-arc başka açılı yayları ele alır.

::: proposition prop:res-dirichlet-integral (Dirichlet integrali) {lean="none: the Dirichlet integral is not in Mathlib; the proof with an indented contour is long"}
$$ \int_0^\infty \frac{\sin x}{x} \, dx = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} . $$
:::

::: proof
$\frac{e^{iz}}{z}$ fonksiyonu $U = \mathbb{C} \setminus \{0\}$ üzerinde holomorftur. Girintili kontur kapalı üst yarı düzlemde yer alır ve $0$'dan kaçınır; bu yüzden $0$'dan negatif sanal eksen boyunca aşağı inen ışın konturla kesişmez. Dolayısıyla $0$, tümleyenin sınırsız bileşenindedir ve $0$ etrafındaki indis $0$'dır (@thm:cint-index-integer). @thm:cint-general gereğince şu eşitlik sağlanır:
$$ \int_{-R}^{-\varepsilon} \frac{e^{ix}}{x} \, dx - \int_{T_\varepsilon} \frac{e^{iz}}{z} \, dz + \int_\varepsilon^R \frac{e^{ix}}{x} \, dx + \int_{S_R} \frac{e^{iz}}{z} \, dz = 0 . $$
$x \mapsto -x$ değişimi birinci integrali $-\int_\varepsilon^R \frac{e^{-ix}}{x} \, dx$ biçimine getirir. Böylece birinci ve üçüncü integrallerin toplamı $\int_\varepsilon^R \frac{e^{ix} - e^{-ix}}{x} \, dx = 2i \int_\varepsilon^R \frac{\sin x}{x} \, dx$ olur. @lem:res-small-arc gereğince ikinci terim $\varepsilon \to 0$ iken $-\pi i$'ye yakınsar. $M(R) = \frac1R$ ile Jordan lemması gereğince dördüncü terim $R \to \infty$ iken $0$'a yakınsar. Böylece $2i \int_0^\infty \frac{\sin x}{x} \, dx - \pi i = 0$ olur.
:::

İntegral yakınsaktır ama mutlak yakınsak değildir, çünkü $\int_0^\infty \frac{|\sin x|}{x} \, dx$ ıraksar. Burada rezidü teoremi hem yakınsaklığı hem de değeri verir.

## Bir dikdörtgen ve Gauss fonksiyonu

Cauchy teoremi tek başına bir integral doğrusunu kaydırır. $e^{-x^2}$ Gauss fonksiyonunun $\mathbb{R}$ üzerindeki integrali N1'e göre $\sqrt\pi$'dir (@thm:gaussian-integral) ve bir dikdörtgen bu integrali paralel bir doğruya taşır.

::: proposition prop:res-gaussian-fourier (Gauss fonksiyonunun Fourier dönüşümü)
Her gerçek $\xi$ için
$$ \int_{-\infty}^{\infty} e^{-x^2} e^{-i\xi x} \, dx = \sqrt\pi \, e^{-\xi^2/4} . $$ {#eq:res-gaussian-fourier}
:::

::: proof
$b = \frac{\xi}{2}$ olsun ve $e^{-z^2}$ tam fonksiyonunun, @fig:res-rectangle içindeki köşeleri $-R$, $R$, $R + ib$ ve $-R + ib$ olan dikdörtgen boyunca integralini alın. Cauchy teoremi (@thm:cint-cauchy-disc) gereğince integral $0$'dır. $b$ yüksekliğindeki kenarda $z = x + ib$ olur ve
$$ e^{-z^2} = e^{-x^2 + b^2 - 2ibx} = e^{b^2} e^{-x^2} e^{-i\xi x} . $$
Düşey kenarlarda $z = \pm R + it$ ve $t$, $0$ ile $b$ arasındadır; $|e^{-z^2}| = e^{-R^2 + t^2} \le e^{-R^2 + b^2}$ olur. Kenarların uzunluğu $|b|$ olduğundan integralleri $0$'a yakınsar. Üst kenar sağdan sola gider, dolayısıyla
$$ \int_{-R}^{R} e^{-x^2} \, dx - e^{b^2} \int_{-R}^{R} e^{-x^2} e^{-i\xi x} \, dx \to 0 . $$
İlk integral $\sqrt\pi$'ye yakınsar ve $e^{-b^2} = e^{-\xi^2/4}$'tür.
:::

::: lean prop:res-gaussian-fourier
:::

::: figure fig:res-rectangle {fig=n5-res-rectangle width=0.6}
Köşeleri $\pm R$ ve $\pm R + ib$ olan dikdörtgen; burada $R = 3$ ve $b = 0.8$'dir ve saat yönünün tersine dolaşılır. Düşey kenarlarda $|e^{-z^2}| \le e^{-R^2 + b^2} \approx 2.3 \cdot 10^{-4}$ olur. Üst kenar boyunca integral, Gauss fonksiyonunun $\xi = 2b = 1.6$ noktasındaki Fourier integralinin $e^{b^2} \approx 1.896$ katıdır.
:::

Böylece Fourier dönüşümü bir Gauss fonksiyonunu yine bir Gauss fonksiyonuna götürür. N8 bu olguyu başlangıcında kullanır. @eq:res-gaussian-fourier eşitliğinin gerçek kısmı $\int_{-\infty}^{\infty} e^{-x^2} \cos \xi x \, dx = \sqrt\pi \, e^{-\xi^2/4}$ olur.

::: check chk:res-fourier
1. Jordan lemması ile, $R > 1$ için $\big| \int_{S_R} \frac{e^{2iz}}{z + i} \, dz \big|$ ifadesini sınırlayın.
2. @prop:res-dirichlet-integral ispatı neden $\frac{\sin z}{z}$ yerine $\frac{e^{iz}}{z}$ kullanıyor?
3. $\int_{-\infty}^{\infty} e^{-x^2} \cos 2x \, dx$ integralini hesaplayın.
:::
