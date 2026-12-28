---
title: Öz-uyumluluk
source: content/C4-optimization/09-interior-point/04-ipm-self-concordance.md
source_hash: "b8800a77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Engel yönteminin her merkezleme adımı, sönümlü Newton yönteminin bir çalıştırmasıdır. @thm:qnwt-damped içindeki adım sınırı, Hesse matrisinin $\mu$, $M$ ve $L$ sabitlerini içerir ve bu sabitler koordinatlara bağlıdır. Bir engel fonksiyonunun böyle sabitleri yoktur: Hesse matrisi sınırda sonsuza gider. Y. Nesterov ve A. Nemirovski doğru fonksiyon sınıfını buldu [@nesterov1994]. Bu sınıfın koşulu üçüncü türevi ikinci türeve bağlar ve iki taraf da koordinat değişiminde aynı biçimde değişir.

::: definition def:ipm-self-concordant (Öz-uyumlu fonksiyon)
$f$, açık ve dışbükey bir $D \subseteq \mathbb{R}^n$ kümesinde dışbükey ve $C^3$ sınıfından olsun. Her $x \in D$ ve $v \in \mathbb{R}^n$ için $\phi(s) = f(x + sv)$ fonksiyonu
$$ \lvert \phi'''(s) \rvert \le 2 \, \phi''(s)^{3/2} $$ {#eq:ipm-self-concordant}
eşitsizliğini, $x + sv \in D$ olan her $s$ için sağlıyorsa $f$ fonksiyonuna **öz-uyumlu** (self-concordant) denir.
:::

::: lean def:ipm-self-concordant
:::

Doğrusal ve dışbükey kuadratik fonksiyonlar öz-uyumludur, çünkü $\phi''' = 0$. $\phi(s) = -\log s$ için $\phi'' = 1/s^2$ ve $\phi''' = -2/s^3$ bulunur, dolayısıyla @eq:ipm-self-concordant eşitlikle sağlanır. $2$ sabiti bir ölçek seçimidir ve $-\log$ fonksiyonunun eşitliği tam sağlaması için yapılmıştır. $e^s$ fonksiyonu öz-uyumlu değildir, çünkü $\phi'''/\phi''^{3/2} = e^{-s/2}$ sınırlı değildir (@exr:ipm-log-self-concordant).

::: proposition prop:ipm-self-concordant-calculus (Öz-uyumluluk için kurallar) {lean="none: the three rules need third derivatives of sums and compositions, which are long to handle in Lean"}
1. $f$ öz-uyumluysa ve $a \ge 1$ ise $a f$ öz-uyumludur.
2. $f_1$ ve $f_2$ öz-uyumluysa $f_1 + f_2$, tanım kümelerinin kesişiminde öz-uyumludur.
3. $f$ öz-uyumluysa, her $B$ matrisi ve $d$ vektörü için $x \mapsto f(Bx + d)$ öz-uyumludur.
:::

::: proof
1. $\lvert a \phi''' \rvert \le 2 a \phi''^{3/2} \le 2 (a \phi'')^{3/2}$, çünkü $a \le a^{3/2}$. 2. $u_k = \phi_k'' \ge 0$ ile $\lvert \phi_1''' + \phi_2''' \rvert \le 2 (u_1^{3/2} + u_2^{3/2}) \le 2 (u_1 + u_2)^{3/2}$ olur, çünkü $u \mapsto u^{3/2}$ dışbükeydir ve $0$'da sıfırdır, dolayısıyla süpertoplamsaldır. 3. $x \mapsto f(Bx + d)$ fonksiyonunun bir doğruya kısıtlaması, $f$ fonksiyonunun bir doğruya kısıtlamasıdır.
:::

Böylece her $t \ge 0$ için $t \langle c, x \rangle - \sum_i \log (b_i - a_i^{\mathsf T} x)$ öz-uyumludur: her terim afin bir değişken değişiminden sonra $-\log$ fonksiyonudur ve doğrusal terim $\phi''$ ve $\phi'''$ değerlerine bir şey eklemez. Bu, bir doğrusal programın her merkezleme problemini kapsar.

## Öz-uyumlu bir fonksiyonda Newton yöntemi

::: theorem thm:ipm-self-concordant-newton (Öz-uyumlu bir fonksiyonda sönümlü Newton) {lean="none: Mathlib has no convergence results for the Newton method on self concordant functions"}
$f$ kesin dışbükey ve öz-uyumlu olsun; alt düzey kümeleri kapalı olsun ve en küçük değeri $p^*$ olsun. @alg:qnwt-damped-newton algoritmasını $\alpha \in (0, \frac12)$ ve $\beta \in (0, 1)$ ile çalıştırın ve şunları tanımlayın:
$$ \eta = \frac{1 - 2\alpha}{4} , \qquad \gamma = \frac{\alpha \beta \eta^2}{1 + \eta} . $$

1. $\lambda(x_k) > \eta$ ise $f(x_{k+1}) \le f(x_k) - \gamma$ olur.
2. $\lambda(x_k) \le \eta$ ise doğru araması $t = 1$ alır ve $2 \lambda(x_{k+1}) \le \big( 2 \lambda(x_k) \big)^2$ olur.

Böylece $\varepsilon \in (0, \frac12)$ için, en az $(f(x_0) - p^*)/\gamma + \log_2 \log_2 (1/\varepsilon)$ olan her $k$ için $f(x_k) - p^* \le \varepsilon$ olur.
:::

İspatın planı üç adımdan oluşur [@boyd2004, Kısım 9.6]. $p$, $x$ noktasındaki Newton adımı olsun ve $\lambda = \lambda(x)$ alalım.

1. @eq:ipm-self-concordant eşitsizliğini ışın boyunca iki kez integre etmek, $0 \le s < 1/\lambda$ için $f(x + sp) \le f(x) - s \lambda^2 - s \lambda - \log(1 - s\lambda)$ verir. $s = 1/(1 + \lambda)$ adımı Armijo testini geçer, bu yüzden geri izleme $s \ge \beta / (1 + \lambda)$ iken durur. O zaman azalma, $\lambda > \eta$ olduğunda en az $\alpha \beta \lambda^2 / (1 + \lambda) \ge \gamma$ olur.
2. $\lambda \le \eta$ için, birinci adımdaki sınır $s = 1$ değerinde testi geçer. Gradyan için aynı integrasyon $\lambda(x + p) \le \lambda^2 / (1 - \lambda)^2 \le 2 \lambda^2$ verir, çünkü $\lambda \le \frac14$.
3. Birinci madde en çok $(f(x_0) - p^*)/\gamma$ adımda geçerli olabilir. İkinci maddede $2\lambda$ sayısının her adımda karesi alınır ve bu sayı $\frac12$'nin altından başlar; $\lambda(x) \le 0.68$ iken $f(x) - p^* \le \lambda(x)^2$ olur.

Sınır ne boyutu ne de $f$ fonksiyonunun herhangi bir sabitini içerir. Yalnızca $\alpha$, $\beta$ ve başlangıçtaki farka bağlıdır. $\alpha = 0.1$ ve $\beta = 0.8$ için $1/\gamma = (20 - 8\alpha)/\big(\alpha \beta (1 - 2\alpha)^2\big)$ çarpanı $375$ eder ve bu, uygulamada görülen sayıların çok üstündedir. @exr:ipm-barrier-counts-compute içindeki, $100$ kısıtlı bir doğrusal program üzerindeki çalıştırmalarda her merkezleme $1$ ile $12$ arasında Newton adımı alır.

Teorem, bir doğrusal programın her merkezleme adımına uygulanır. Eski merkez $x^*(t)$ noktasında, yeni $\kappa t f + \varphi$ fonksiyonu en küçük değerini en çok $m(\kappa - 1 - \log \kappa)$ kadar aşar. $\kappa = 1 + 1/\sqrt m$ için bu değer $\frac12$'den küçüktür, dolayısıyla her merkezleme sınırlı sayıda Newton adımı alır. Yaklaşık $\sqrt m \log (m/(t_0 \varepsilon))$ merkezleme yeter ve Newton adımlarının toplam sayısı $O(\sqrt m \log (m/(t_0 \varepsilon)))$ olur [@boyd2004, Kısım 11.5]. @sec:ipm-path-following kısmında doğrusal programlar için bu biçimde bir sınır doğrudan ispatlanır.

## Dikin elipsoiti

Öz-uyumlu bir fonksiyonun Hesse matrisi, bir adımın ne kadar ileri gidebileceğini de söyler. $x$ çevresindeki $\{ y : (y - x)^{\mathsf T} \nabla^2 f(x) (y - x) < 1 \}$ elipsoiti, $f$ fonksiyonunun tanım kümesinin içinde kalır [@nesterov2018, Kısım 5.1]. I. Dikin bu elipsoitleri 1967'de doğrusal programlar için kullandı [@dikin1967]. Bir çokyüzlünün engel fonksiyonu için ispat kısadır. $s_i = b_i - a_i^{\mathsf T} x$ ile @prop:ipm-barrier-convex şunu verir:
$$ (y - x)^{\mathsf T} \nabla^2 \varphi(x) (y - x) = \sum_i \Big( \frac{a_i^{\mathsf T} (y - x)}{s_i} \Big)^2 . $$
Bu değer $1$'den küçükse her terim $1$'den küçüktür ve $b_i - a_i^{\mathsf T} y = s_i - a_i^{\mathsf T}(y - x) > 0$ olur. Yani $y$ kesin olurludur. @fig:ipm-self-concordance içindeki resim bu tür elipsoitleri gösterir.

::: figure fig:ipm-self-concordance {fig=c4-ipm-self-concordance width=0.75}
@fig:ipm-central-path içindeki dörtgenin engel fonksiyonunun $(y - x)^{\mathsf T} \nabla^2 \varphi(x) (y - x) < 1$ elipsleri: analitik merkezde, $3x + y = 6$ kenarına yakın $(1.5, 0.9)$ noktasında ve $(0, 2)$ köşesine yakın $(0.25, 1.75)$ noktasında. Her elips dörtgenin içinde kalır ve yakındaki kenarların doğrultularında incedir.
:::

Newton adımının Hesse matrisi normunda uzunluğu $\lambda(x)$'tir. Bu yüzden $\lambda(x) < 1$ için tam Newton adımı tanım kümesinde kalır. Teoremin saf aşamasının işlemesinin nedenlerinden biri budur.

::: check chk:ipm-self-concordance
$(0, 1)$ aralığında $f(x) = -\log x - \log(1 - x)$ olsun. $f''$ ve $f'''$ değerlerini hesaplayın ve @eq:ipm-self-concordant eşitsizliğini $x = \frac14$ noktasında doğrudan kontrol edin. $x = \frac14$ için $\{ y : f''(x) (y - x)^2 < 1 \}$ aralığını bulun ve bu aralığın $(0, 1)$ içinde kaldığını kontrol edin.
:::
