---
title: "İki boyut"
source: content/N9-partial-differential-equations/06-wave-equation/06-pwv-poisson.md
source_hash: "ba642576"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Boyut indirme yöntemi

$\mathbb{R}^2$ üzerindeki bir fonksiyon, $\mathbb{R}^3$ üzerinde üçüncü değişkene bağlı olmayan bir fonksiyondur da. Aynısı dalga denkleminin çözümleri için de geçerlidir. Hadamard, $n + 1$ boyuttaki bir formülden $n$ boyuttaki bir formüle geçişe **boyut indirme yöntemi** (method of descent) adını verdi [@hadamard1923]. Onu Kirchhoff formülüne uygularız. $\mathbb{R}^3$'teki $\partial B(x, t)$ küresi o zaman, @fig:pwv-descent içindeki gibi, $\mathbb{R}^2$'deki $B(x, t)$ diskinin üzerinde uzanır ve küre üzerindeki bir integral disk üzerinde bir integrale dönüşür.

::: theorem thm:pwv-poisson (İki boyutta Poisson formülü) {lean="none: needs Kirchhoff's formula and the method of descent, which Mathlib does not have"}
$g \in C^3(\mathbb{R}^2)$ ve $h \in C^2(\mathbb{R}^2)$ olsun. $\mathbb{R}^2 \times [0, \infty)$ üzerinde $C^2$ sınıfından ve $u_{tt} = \Delta u$, $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$ olan tek bir $u$ fonksiyonu vardır. $t > 0$ için bu fonksiyon şudur:
$$ u(x, t) = \frac{1}{2\pi} \frac{\partial}{\partial t} \int_{B(x, t)} \frac{g(y)}{\sqrt{t^2 - |y - x|^2}} \, dy + \frac{1}{2\pi} \int_{B(x, t)} \frac{h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson}
$t$'ye göre türev içermeyen bir başka biçim şudur:
$$ u(x, t) = \frac{1}{2\pi t} \int_{B(x, t)} \frac{g(y) + \nabla g(y) \cdot (y - x) + t \, h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson-disc}
:::

Buna **dalga denklemi için Poisson formülü** (Poisson's formula for the wave equation) denir.

::: proof
*Varlık.* $\mathbb{R}^2$ üzerindeki $w$ için $\bar w(x_1, x_2, x_3) = w(x_1, x_2)$ olsun. O zaman $\bar g \in C^3(\mathbb{R}^3)$ ve $\bar h \in C^2(\mathbb{R}^3)$'tür. $\bar u$, bu veriler için @thm:pwv-kirchhoff teoreminin çözümü olsun. Veriler $x_3$ yönündeki bir ötelemede değişmez, dolayısıyla @eq:pwv-kirchhoff gereğince $\bar u$ da $x_3$'e bağlı değildir. Demek ki $u(x_1, x_2, t) = \bar u(x_1, x_2, 0, t)$, $C^2$ sınıfındandır, doğru verileri vardır ve $u_{tt} = \bar u_{tt} = \Delta \bar u = u_{x_1x_1} + u_{x_2x_2}$'dir.

*Teklik.* $u$, $C^2$ sınıfından bir çözümse $\bar u$, $\bar g$ ve $\bar h$ verileriyle $\mathbb{R}^3 \times [0, \infty)$ üzerinde $C^2$ sınıfından bir çözümdür. Böyle yalnızca bir çözüm vardır.

*Formül.* $x \in \mathbb{R}^2$, $w \in C(\mathbb{R}^2)$ ve $y \in B(x, t)$ için $\gamma(y) = \sqrt{t^2 - |y - x|^2}$ olsun. $\mathbb{R}^3$'teki $\partial B\big( (x, 0), t \big)$ küresi, $y_3 = \pm\gamma(y)$ iki grafiğinden ve alanı $0$ olan bir çemberden oluşur. $\gamma$'nın gradyanı $-\frac{y - x}{\gamma}$'dır, dolayısıyla grafiğin alan elemanı şudur:
$$ \sqrt{1 + |\nabla \gamma|^2} \, dy = \sqrt{1 + \frac{|y - x|^2}{\gamma^2}} \, dy = \frac{t}{\gamma(y)} \, dy . $$
$\bar w$ fonksiyonunun iki grafik üzerindeki değerleri aynıdır. Dolayısıyla şu geçerlidir:
$$ t \, M_{\bar w}\big( (x, 0), t \big) = \frac{t}{4\pi t^2} \cdot 2 \int_{B(x, t)} w(y) \, \frac{t}{\gamma(y)} \, dy = \frac{1}{2\pi} \int_{B(x, t)} \frac{w(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-disc-mean}
@eq:pwv-kirchhoff içinde $w = g$ ve $w = h$ ile bu, @eq:pwv-poisson formülüdür. Öteki biçim için aynı adımları @eq:pwv-kirchhoff-surface formülüne uygulayın. Küre üzerinde $\nabla \bar g(y) \cdot (y - x)$ fonksiyonu $y_3$'ü içermez, çünkü $\partial \bar g / \partial y_3 = 0$'dır.
:::

::: figure fig:pwv-descent {fig=n9-pwv-descent width=0.75}
Düzlemdeki $B(x, t)$ diski ve onun üzerinde kürenin üst yarısı. Kürenin $dy$ üzerindeki küçük parçasının alanı $\frac{t}{\gamma} \, dy$'dir; burada $\gamma = \sqrt{t^2 - |y - x|^2}$ onun yüksekliğidir. Ağırlık, diskin kenarının yakınında büyüktür.
:::

## Huygens ilkesi

İki formül bir noktada farklıdır. $\mathbb{R}^3$'te integral bir küre üzerinden, $\mathbb{R}^2$'de ise bütün disk üzerindendir. $u(x, t)$'nin yalnızca $g$, $\nabla g$ ve $h$'nin $x$'e uzaklığı tam $ct$ olan noktalardaki değerlerine bağlı olduğu ifadesine **Huygens ilkesi** (Huygens' principle) denir.

::: proposition prop:pwv-huygens (Huygens ilkesi ve sonlu hız) {lean="none: needs Kirchhoff's and Poisson's formulas for the wave equation, which Mathlib does not have"}
$c = 1$ olsun ve $u$, $C^3$ sınıfından $g$ ve $C^2$ sınıfından $h$ verileri için $C^2$ sınıfından çözüm olsun.

1. $\mathbb{R}^3$'te $t > 0$ olsun. $g$ ve $h$, $\partial B(x, t)$ küresini içeren bir açık kümede $0$ ise $u(x, t) = 0$'dır. Özel olarak, $g$ ve $h$, $B(0, a)$'nın dışında $0$ ise $t \ge |x| + a$ için ve $0 \le t \le |x| - a$ için $u(x, t) = 0$'dır.
2. $\mathbb{R}^2$'de $g = 0$ olsun ve $h \ge 0$, $B(0, a)$'nın dışında $0$ olsun, ama özdeş olarak $0$ olmasın. $I = \int_{\mathbb{R}^2} h \, dy$ olsun. O zaman bütün $x$'ler ve bütün $t > |x| + a$ için şu geçerlidir:
$$ 0 < \frac{I}{2\pi t} \le u(x, t) \le \frac{I}{2\pi \sqrt{t^2 - (|x| + a)^2}} . $$ {#eq:pwv-tail}
Demek ki Huygens ilkesi $\mathbb{R}^3$'te geçerlidir ve $\mathbb{R}^2$'de geçerli değildir.
3. İki boyutta da $t > 0$ olsun. $g$ ve $h$, $B(x, t)$'de $0$ ise $u(x, t) = 0$'dır. Demek ki hiçbir sinyal $1$'den hızlı değildir.
:::

::: proof
*Madde 1.* Küre üzerinde $g$, $\nabla g$ ve $h$, $0$'dır ve @eq:pwv-kirchhoff-surface $u(x, t) = 0$ verir. İkinci iddia için $y \in \partial B(x, t)$ olsun. $t > |x| + a$ ise $|y| \ge t - |x| > a$'dır. $0 < t < |x| - a$ ise $|y| \ge |x| - t > a$'dır. İki durumda da küre $|y| > a$ açık kümesinin içindedir. Eşitlik işaretleri, $u$ sürekli olduğu için çıkar.

*Madde 2.* $t > |x| + a$ için $B(x, t)$ diski $B(0, a)$'yı içerir. $|y| < a$ için $0 \le |y - x| \le |x| + a$'dır, dolayısıyla $\frac{1}{\sqrt{t^2 - |y - x|^2}}$ ağırlığı $\frac1t$ ile $\frac{1}{\sqrt{t^2 - (|x| + a)^2}}$ arasındadır. $h \ge 0$ ile çarpın ve integral alın. $I > 0$'dır, çünkü $h$ süreklidir, $\ge 0$'dır ve $0$ değildir. $\partial B(x, t)$ çemberi, $h \ne 0$ olan hiçbir noktadan geçmez, ama $u(x, t) \ne 0$'dır.

*Madde 3.* Süreklilik gereğince $g$, $\nabla g$ ve $h$ kapalı yuvar üzerinde $0$'dır. Demek ki @eq:pwv-kirchhoff-surface ve @eq:pwv-poisson-disc içindeki integraller $0$'dır.
:::

::: example ex:pwv-flat-sound (Aynı ses düzlemde)
$g = 0$ olsun; birim disk üzerinde $h = 1$, başka yerlerde $h = 0$ olsun. @ex:pwv-sound içindeki gibi, @eq:pwv-poisson, pürüzsüz $h_k$'ler için çözümlerin limitidir. $5$ uzaklığında $4$ anına kadar hiçbir şey duyulmaz. Sonra şu geçerlidir:
$$ u(x, t) = \frac{1}{2\pi} \int_{B(0, 1) \cap B(x, t)} \frac{dy}{\sqrt{t^2 - |y - x|^2}} , \qquad |x| = 5 . $$
Sayısal integral alma $t = 5$'te $u = 0.1736$, $t = 6$'da $0.1828$, $t = 10$'da $0.0580$ ve $t = 20$'de $0.0258$ verir. $I$ integrali $\pi$'dir, dolayısıyla büyük $t$ için değer yaklaşık $\frac{1}{2t}$'dir. Bir daha hiçbir zaman $0$ olmaz. @fig:pwv-sound iki sesi karşılaştırıyor.
:::

::: figure fig:pwv-sound {fig=n9-pwv-sound width=0.85}
$g = 0$ ve $\mathbb{R}^3$'ün birim yuvarı üzerinde (@ex:pwv-sound) ve $\mathbb{R}^2$'nin birim diski üzerinde (@ex:pwv-flat-sound) $h = 1$ için, merkezden $5$ uzaklığındaki çözümler. $\mathbb{R}^3$'te çözüm $t \le 4$ için ve $t \ge 6$ için $0$'dır.
:::

Kuyruğun arkasında bir resim vardır. $\mathbb{R}^2$'deki disk, $\mathbb{R}^3$'teki sonsuz bir silindire karşılık gelir. Onun uzak parçalarından gelen ses daha geç gelir ve sesin şimdi ulaştığı bir parça her zaman vardır.

Doğru üzerinde, d'Alembert formülünde $h$'nin bütün aralık üzerindeki integrali vardır. Demek ki ilke $n = 1$ için de geçerli değildir, ama $h = 0$ olan çözümler için geçerlidir. Tek sayı olan $n \ge 3$ için geçerlidir, çift sayı olan $n$ için ise geçerli değildir [@evans2010, Kısım 2.4.1]. @exr:pwv-five alıştırması $n = 5$'i ele alır. $c$ hızı için, @eq:pwv-scale içindeki gibi, bütün formüllerde $t$ yerine $ct$, $h$ yerine $\frac hc$ koyun.

::: check chk:pwv-poisson
1. @eq:pwv-poisson formülünü $g = 0$, $h = 1$ için kullanın ve $u = t$ olduğunu kontrol edin.
2. $\mathbb{R}^3$'te veriler $B(0, 2)$ yuvarının dışında $0$'dır. $|x| = 7$ olan bir noktada hangi zamanlarda $u(x, t) \ne 0$ olabilir?
3. Büyük ve düz bir zara merkezinin yakınında bir kez vuruluyor. Orada hızı $h \ge 0$'dır. Merkez bir süre sonra durgun hâle gelir mi? @prop:pwv-huygens ne söyler?
:::
