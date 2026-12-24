---
title: "Yarı uzay"
source: content/N9-partial-differential-equations/04-green-poisson/03-pgn-half-space.md
source_hash: "f1ae449b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yük ve görüntüsü

$\mathbb{R}^n_+ = \{ x \in \mathbb{R}^n : x_n > 0 \}$ olsun. $x \in \mathbb{R}^n_+$'da bir yük durur ve sınır düzlemi, potansiyeli $0$ olan bir iletkendir. Yarı uzayda harmonik ve düzlem üzerinde $\Phi(y - x)$'e eşit olan bir fonksiyon arıyoruz.
$$ x^* = (x_1, \dots, x_{n-1}, -x_n) $$
noktası $x$'in ayna görüntüsü olsun. Düzlemin bir $y$ noktasının $x$'e ve $x^*$'a uzaklıkları eşittir. Demek ki $\Phi(y - x^*)$ düzlem üzerinde doğru değerleri alır. Tekilliği $x^*$'dadır, yani yarı uzayın dışındadır. Bu, **görüntüler yöntemi**dir (method of images): iletkenin yerine bölgenin dışındaki yükleri koyun (@fig:pgn-images).

::: figure fig:pgn-images {fig=n9-pgn-images width=0.95}
(a) $x$'teki $+1$ yükü ve $x^*$'daki $-1$ görüntüsü, üst yarıdaki eşit potansiyel eğrileriyle birlikte. Düzlem üzerinde iki potansiyel birbirini götürür. (b) Yarı düzlemin Poisson çekirdeği, $1$, $\frac12$ ve $\frac14$ yüksekliklerindeki noktalar için, $y$'ye göre. Her eğrinin altındaki alan $1$'dir.
:::

Şunu tanımlıyoruz:
$$ G(x, y) = \Phi(y - x) - \Phi(y - x^*) , \qquad x \in \mathbb{R}^n_+ , \ y \in \overline{\mathbb{R}^n_+} , \ y \ne x . $$ {#eq:pgn-half-space-green}
Yarı uzay sınırlı değildir, dolayısıyla @def:pgn-green onu kapsamaz. Ama $G$ aynı özellikleri taşır. $y_n = 0$ için sıfırdır. İçeride pozitiftir, çünkü $y$, $x$'e $x^*$'dan daha yakındır ve $\Phi$ uzaklıkla azalır. Simetriktir, çünkü $|y - x^*| = |y^* - x|$'tir. Her $n \ge 2$ için $|y| \to \infty$ iken $0$'a yakınsar.

Dışa doğru normal $-e_n$'dir, dolayısıyla $-\partial_\nu G$, $G$'nin $y_n$'ye göre türevidir. @eq:pgn-gradient gereğince $y_n = 0$ için şu geçerlidir:
$$ -\partial_\nu G(x, y) = \frac{x_n}{n\omega_n |x - y|^n} + \frac{x_n}{n\omega_n |x^* - y|^n} = \frac{2 x_n}{n \omega_n |x - y|^n} . $$ {#eq:pgn-half-space-kernel}
$x \in \mathbb{R}^n_+$ ve düzlemin bir noktası olarak $y \in \mathbb{R}^{n-1}$ olmak üzere bu fonksiyona $P(x, y)$ diyoruz. Burada $-P(x, y)$, $x$'in düzlem üzerine çektiği yükün yoğunluğudur.

## Poisson formülü

@eq:pgn-green-solution formülü $\int P(x, y) g(y) \, dy$ çözümünü akla getirir. Formül, sınırlı olmayan bir küme için ispatlanmadı, dolayısıyla sonucu doğrudan kontrol ediyoruz.

Çekirdeğin toplam kütlesi $1$'dir. Bunu görmek için $x' = (x_1, \dots, x_{n-1})$ olmak üzere $y = x' + x_n w$ alın. $x_n$ çarpanları sadeleşir ve $|w| = \tan\theta$ ile $\mathbb{R}^{n-1}$'deki kutupsal koordinatlar şunu verir:
$$ \int_{\mathbb{R}^{n-1}} P(x, y) \, dy = \frac{2}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{dw}{(1 + |w|^2)^{n/2}} = \frac{2 (n - 1) \omega_{n-1}}{n \omega_n} \int_0^{\pi/2} \sin^{n-2}\theta \, d\theta . $$ {#eq:pgn-half-space-mass}
$W_m = \int_0^{\pi/2} \sin^m \theta \, d\theta$ olsun. Birim yuvarın dilimleri $\omega_n = 2\omega_{n-1} W_n$ verir, bir kısmi integrasyon da $n W_n = (n - 1) W_{n-2}$ verir. Demek ki $n \omega_n = 2 (n - 1) \omega_{n-1} W_{n-2}$'dir ve kütle $1$'dir.

::: proposition prop:pgn-half-space (Yarı uzay için Poisson formülü) {lean="none: Mathlib has no Poisson kernel of the half-space and no boundary limits of its integral"}
$g$, $\mathbb{R}^{n-1}$ üzerinde sınırlı ve sürekli olsun ve şunu alın:
$$ u(x) = \int_{\mathbb{R}^{n-1}} P(x, y) \, g(y) \, dy = \frac{2 x_n}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{g(y)}{|x - y|^n} \, dy , \qquad x_n > 0 . $$ {#eq:pgn-half-space-formula}
O zaman $u$, $\mathbb{R}^n_+$ üzerinde harmoniktir, $|u| \le \sup |g|$'dir ve her $y_0 \in \mathbb{R}^{n-1}$ için $x \to (y_0, 0)$ iken $u(x) \to g(y_0)$ olur. Sınırlı fonksiyonlar arasında, $\mathbb{R}^n_+$ üzerinde sınır değerleri bunlar olan biricik harmonik fonksiyon budur.
:::

@exr:pgn-half-space ispatı ister. Varlık iddiasının ispatındaki adımlar, yuvar için @thm:pgn-poisson-ball teoreminin, bir sonraki kısımda tam olarak verilen ispatının adımlarıyla aynıdır. Teklik iddiasının ispatı @prop:pgn-reflection önermesini kullanır; o önermenin ispatı bu kısma değil, yuvar için olan formüle dayanır.

“Sınırlı” sözcüğü olmadan iddia yanlıştır: $x_n$ fonksiyonu harmoniktir ve düzlem üzerinde $0$'dır.

::: example ex:pgn-half-plane (Yarı düzlem)
$n = 2$ için $n\omega_n = 2\pi$'dir. Üst yarı düzlemin Green fonksiyonu ve Poisson çekirdeği şunlardır:
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - x^*|}{|y - x|} , \qquad P(x, y) = \frac{1}{\pi} \, \frac{x_2}{(x_1 - y)^2 + x_2^2} . $$ {#eq:pgn-half-plane}
Sınırın $y > 0$ ışınının sıcaklığı $1$, $y < 0$ ışınının sıcaklığı $0$ olsun. İntegral $u = \frac12 + \frac1\pi \arctan \frac{x_1}{x_2}$'dir. $\theta$, $x$'in kutupsal açısı olmak üzere bu, $1 - \frac{\theta}{\pi}$'dir. $g$ fonksiyonu $0$'da sıçrar ve orada $u$'nun limiti yoktur: $0$'dan çıkan her ışın boyunca başka bir sabit değeri vardır. Bütün öteki sınır noktalarında $u$, $g$'nin değerlerini alır.
:::

## Birden çok ayna

Dik açı yapan iki iletken üç görüntü gerektirir.

::: example ex:pgn-quarter-plane (Çeyrek düzlem)
$Q = \{ x_1 > 0, \ x_2 > 0 \}$ ve $x = (a, b) \in Q$ olsun. $x_2 = 0$ ekseni üzerinde potansiyeli $0$ yapmak için $(a, -b)$'ye $-1$ yükünü koyun. Bu, öteki ekseni bozar. $(-a, b)$'ye $-1$ ve $(-a, -b)$'ye $+1$ koyun. Şimdi iki eksen, üzerlerinde dört potansiyelin ikişer ikişer birbirini götürdüğü simetri doğrularıdır. Demek ki şu elde edilir:
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - (a, -b)| \, |y - (-a, b)|}{|y - (a, b)| \, |y - (-a, -b)|} . $$ {#eq:pgn-quarter-plane}
$x = (1, 1)$ ve $y = (2, 1)$ için bu, $\frac{1}{2\pi} \log \frac{\sqrt5 \cdot 3}{1 \cdot \sqrt{13}} = 0.0988$'dir. $x_2 > 0$ yarı düzleminde değer $\frac{1}{2\pi} \log \sqrt5 = 0.1281$'dir. İkinci soğuk duvar onu düşürür.
:::

$60°$'lik bir köşe beş görüntü, $\frac{\pi}{k}$'lik bir açı $2k - 1$ görüntü gerektirir. Açıların çoğunda görüntüler hiçbir zaman kapanmaz ya da içlerinden biri bölgenin kendisinin içine düşer. İki düzlem arasındaki bir levha için sonsuz bir görüntüler dizisi vardır.

::: check chk:pgn-half-space
1. $\mathbb{R}^3$'te bir birim yük, iletken bir düzlemin üstünde, $a$ yüksekliğinde duruyor. Düzlem üzerindeki yük yoğunluğu nerede mutlak değerce en büyüktür ve orada kaçtır?
2. $x = (0, x_n)$ ve $n = 2$ için $\int_{|y| < x_n} P(x, y) \, dy$ kaçtır?
3. $|y| \to \infty$ iken $g \to 0$ olsun. $x_n \to \infty$ iken $u(0, x_n) \to 0$ olduğunu gösterin.
:::
