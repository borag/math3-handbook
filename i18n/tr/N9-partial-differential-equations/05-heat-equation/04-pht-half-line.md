---
title: "Yarı doğru"
source: content/N9-partial-differential-equations/05-heat-equation/04-pht-half-line.md
source_hash: "8879adcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yansıma

Uzun bir çubuk $x > 0$ boyunca uzanıyor; başlangıcı $g$'dir ve $x = 0$ ucu $0$ sıcaklığında tutuluyor. $g$'yi, tek fonksiyon olacak biçimde, yani $g(-y) = -g(y)$ ile, bütün doğruya genişletin. O zaman $y > 0$'daki her sıcak damla için $-y$'de bir soğuk damla, onun yansıması vardır ve $x = 0$'da etkileri birbirini götürür.

::: proposition prop:pht-half-line (Sabit sıcaklıkta bir duvar) {lean="none: needs the solution of the Cauchy problem for the heat equation with odd extension, which Mathlib does not have"}
$g$, $(0, \infty)$ üzerinde sınırlı ve ölçülebilir olsun ve $x \ge 0$ ve $t > 0$ için şunu alın:
$$ u(x, t) = \int_0^\infty \big( K_t(x - y) - K_t(x + y) \big) g(y) \, dy . $$ {#eq:pht-half-line}
O zaman $u$, $[0, \infty) \times (0, \infty)$ üzerinde süreklidir ve $u(0, t) = 0$'dır. $(0, \infty) \times (0, \infty)$ üzerinde pürüzsüzdür ve orada $u_t = u_{xx}$ denklemini çözer. $g$, $x_0 > 0$'da sürekli ise $(x, t) \to (x_0, 0)$ iken $u(x, t) \to g(x_0)$ olur. $g = 1$ için şu geçerlidir:
$$ u(x, t) = \operatorname{erf}\Big( \frac{x}{\sqrt{4t}} \Big) . $$ {#eq:pht-wall}
:::

::: proof
$y > 0$ için $\tilde g(y) = g(y)$, $y < 0$ için $\tilde g(y) = -g(-y)$ ve $\tilde g(0) = 0$ olsun. O zaman $\tilde g$ sınırlı ve ölçülebilirdir ve şu geçerlidir:
$$ (K_t * \tilde g)(x) = \int_0^\infty K_t(x - y) g(y) \, dy - \int_{-\infty}^0 K_t(x - y) g(-y) \, dy . $$
Son integralde $y \to -y$ değişken değiştirmesi @eq:pht-half-line formülünü verir. Demek ki $u$, @thm:pht-cauchy teoreminin $\tilde g$ verileriyle çözümünün kısıtlamasıdır ve bu teoremin 1 ve 2. maddeleri pürüzsüzlüğü, denklemi ve limiti verir. $x = 0$ için iki çekirdek eşittir, dolayısıyla $u(0, t) = 0$'dır.

$g = 1$ için integral $\int_{-\infty}^x K_t(z) \, dz - \int_x^\infty K_t(z) \, dz$'dir. $K_t$ çift fonksiyon olduğundan bu, $\int_{-x}^x K_t(z) \, dz = \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big)$'dir.
:::

@eq:pht-wall fonksiyonu, $\alpha = 0$ olan bir benzerlik çözümüdür. Doğrusallık gereğince, başlangıcı $T_0$ olan ve duvarı $t = 0$'dan itibaren $T_1$'de tutulan bir cismin sıcaklığı şudur:
$$ T_1 + (T_0 - T_1) \operatorname{erf}\Big( \frac{x}{\sqrt{4kt}} \Big) , $$ {#eq:pht-wall-general}
burada artık difüzyon katsayısı $k$'dir. Duvardaki gradyanı $\frac{T_0 - T_1}{\sqrt{\pi k t}}$'dir, çünkü $\operatorname{erf}'(0) = \frac{2}{\sqrt\pi}$'dir. $u_x(0, t) = 0$ olan yalıtılmış bir uç için çift fonksiyona genişletme ve iki çekirdeğin toplamı kullanılır (@exr:pht-odd).

## Dünya'nın yaşı

Bir madende sıcaklık derinlikle birlikte yükselir. Isı Dünya'dan dışarı akar, dolayısıyla Dünya soğur. 1862'de William Thomson, sonraki adıyla Lord Kelvin, bunu bir saate dönüştürdü [@thomson1862]. Dünya'nın bir zamanlar her yerde erime sıcaklığında katı kaya olduğunu ve o zamandan beri yüzeyin soğuk olduğunu varsaydı.

::: example ex:pht-kelvin (Kelvin'e göre Dünya'nın yaşı)
Kaya, yüzeyin sıcaklığının $T_0 = 3900 \, \mathrm{K}$ üstünden başlasın ve difüzyon katsayısı $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$ olsun. Yüzeyin yakınında ölçülen gradyan, $27.4 \, \mathrm{m}$'de $G = 1 \, \mathrm{K}$'dir. Dünya'yı $T_1 = 0$ olan bir yarı uzay olarak ele alıyoruz. O zaman duvardaki gradyanın formülü gereğince $G = T_0/\sqrt{\pi k t}$'dir, dolayısıyla
$$ t = \frac{T_0^2}{\pi k G^2} = \frac{(3900 \cdot 27.4)^2}{\pi \cdot 1.2 \cdot 10^{-6}} \, \mathrm{s} = 3.03 \cdot 10^{15} \, \mathrm{s} , $$
yani $96$ milyon yıldır. Bu sürede $\sqrt{4kt}$ uzunluğu $121 \, \mathrm{km}$'dir; bu, Dünya'nın $6371 \, \mathrm{km}$ olan yarıçapının yanında küçüktür. Demek ki yarı uzay iyi bir yaklaşımdı.

Dünya yaklaşık $4.5$ milyar yaşındadır; bu, neredeyse $50$ katıdır. Aritmetik doğrudur, model yanlıştır. Model, kayadaki radyoaktif elementlerin ısısını, 1862'de kimsenin bilmediği bir $f > 0$ kaynağını dışarıda bırakır. Aşağıdaki sıcak kayanın yavaşça aktığını ve ısıyı yüzeyin yakınındaki soğuk tabakaya taşıdığını da dışarıda bırakır. Bu, yüzeydeki gradyanı büyük tutar. $4.5$ milyar yıl sonra model, ölçülen $36.5$ yerine kilometre başına yalnızca $5.3 \, \mathrm{K}$ olan bir gradyan verir.
:::

## Bir mahzen

Yüzeyin sıcaklığı mevsimlerle birlikte artar ve azalır. Bu, ne kadar derinde hissedilir?

::: proposition prop:pht-cellar (Periyodik bir yüzey sıcaklığı)
$B$ bir gerçek sayı, $\omega, k > 0$ ve $\beta = \sqrt{\frac{\omega}{2k}}$ olsun.
$$ u(x, t) = B e^{-\beta x} \cos(\omega t - \beta x) $$ {#eq:pht-cellar}
fonksiyonu $[0, \infty) \times \mathbb{R}$ üzerinde sınırlıdır, $u_t = k u_{xx}$ denklemini çözer ve yüzeydeki değerleri $u(0, t) = B \cos \omega t$'dir.
:::

::: proof
Karmaşık bir $\mu$ sayısıyla bir $e^{i\omega t - \mu x}$ çözümü arayın. Denklem ancak ve ancak $i\omega = k\mu^2$ ise sağlanır. $(1 + i)^2 = 2i$ olduğundan, gerçek kısmı pozitif olan kök $\mu = (1 + i)\beta$'dır. Denklem doğrusaldır ve katsayıları gerçektir, dolayısıyla $B e^{i\omega t - (1 + i)\beta x}$'in gerçek kısmı da bir çözümdür ve bu, @eq:pht-cellar fonksiyonudur.
:::

::: lean prop:pht-cellar
:::

$x$ derinliğinde genlik $e^{-\beta x}$ katına iner ve salınım $\frac{\beta x}{\omega}$ kadar geç gelir.

::: example ex:pht-cellar (Yıllık dalga)
Yine $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$ ve $\frac{2\pi}{\omega}$ bir yıl olsun. $\frac1\beta = 3.5 \, \mathrm{m}$ derinlik boyunca genlik $e$'de birine iner.

Yüzey sıcaklığı ortalamasının $12 \, \mathrm{K}$ üstüne çıksın ve $12 \, \mathrm{K}$ altına insin. $\frac{\pi}{2\beta} = 5.5 \, \mathrm{m}$ derinlikte genlik $12 \, e^{-\pi/2} = 2.5 \, \mathrm{K}$'dir ve dalga çeyrek yıl gecikir. $\frac{\pi}{\beta} = 10.9 \, \mathrm{m}$'de genlik $0.5 \, \mathrm{K}$'dir ve dalga yarım yıl gecikir: mahzen en sıcak hâlini kışın alır. Günlük dalga için $\frac1\beta$ yalnızca $0.18 \, \mathrm{m}$'dir. @fig:pht-cellar yıllık dalgayı gösteriyor.
:::

::: figure fig:pht-cellar {fig=n9-pht-cellar width=0.95}
$B = 1$ ve $\frac1\beta = 3.5 \, \mathrm{m}$ ile @eq:pht-cellar yıllık dalgası. (a) İki yıl boyunca $0$, $3.5$ ve $7$ metre derinliklerdeki sıcaklık. (b) Yüzeydeki değerlerin $1$, $0$, $-1$ ve $0$ olduğu, yılın $0$, $\frac14$, $\frac12$ ve $\frac34$'ü olan anlarda, $\pm e^{-\beta x}$ eğrilerinin arasında, derinliğe göre sıcaklık. Derinlik aşağı doğru büyür.
:::

Fourier bu problemi 1822 tarihli kitabında ele aldı [@fourier1822].

::: check chk:pht-half-line
1. $20$ derecedeki kalın bir duvarın yüzeyi $t = 0$'dan itibaren $0$ dereceye soğutuluyor. $k = 10^{-6} \, \mathrm{m^2/s}$ olsun. $10^4$ saniye sonra $0.1 \, \mathrm{m}$ derinlikte sıcaklık kaçtır? $\operatorname{erf}(0.5) = 0.5205$'i kullanın.
2. Kelvin'in bulduğu yaş, $T_0$'ın bir kuvvetiyle orantılıdır. Hangi kuvvetiyle? $T_0 = 1950 \, \mathrm{K}$'den hangi yaş çıkar?
3. $k = 1.2 \cdot 10^{-6} \, \mathrm{m^2/s}$ ile, $\frac1\beta$ sönüm uzunluğu hangi periyot için $35 \, \mathrm{m}$'ye eşittir?
:::
