---
title: Gama ve beta dağılımları
source: content/P1-probability/06-continuous-distributions/04-cl-gamma-beta.md
source_hash: "4f86ec32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yardım hattına dakikada 3 çağrı geliyor. İlk çağrıyı bekleme süresi $\operatorname{Exp}(3)$ dağılımına sahiptir. Üçüncü çağrıyı ne kadar beklersiniz? Bölüm 5'te $r$'inci başarıyı bekleme süresi negatif binom dağılımına sahipti. Bunun dilim modelindeki limiti gama dağılımıdır. Beta dağılımı ise 0 ile 1 arasındaki bir oranı tanımlar.

## r'inci olayı bekleme süresi

@sec:dl-rare-events kısmındaki dilim modelini $\lambda$ hızıyla alın ve $r$'inci olayın zamanına $T_r^{(n)}$ deyin. $r$'inci olay ancak ve ancak $t$ zamanına kadar en çok $r - 1$ olay gelirse $t$ zamanından sonra gelir. Böylece, @prop:dl-slots-limit içindeki $N_n(t)$ sayısıyla şu bulunur:
$$ \mathbb{P}\big( T_r^{(n)} > t \big) = \mathbb{P}\big( N_n(t) \le r - 1 \big) \to \sum_{k=0}^{r-1} e^{-\lambda t} \frac{(\lambda t)^k}{k!} \qquad (n \to \infty) , $$
Çünkü $r$ tane $\mathbb{P}(N_n(t) = k)$ olasılığının her biri Poisson olasılığına yakınsar. $t \ge 0$ için limite $Q(t)$ deyin. Türevi teleskopik bir toplamdır:
$$ Q'(t) = \sum_{k=0}^{r-1} \Big( -\lambda e^{-\lambda t} \frac{(\lambda t)^k}{k!} + \lambda e^{-\lambda t} \frac{(\lambda t)^{k-1}}{(k-1)!} \Big) = -\lambda e^{-\lambda t} \frac{(\lambda t)^{r-1}}{(r-1)!} , $$
Burada ikinci terim $k = 0$ için yoktur. Demek ki $1 - Q$, $(0, \infty)$ üzerinde $\lambda^r t^{r-1} e^{-\lambda t} / (r - 1)!$ yoğunluğuna sahip bir dağılım fonksiyonudur. $r = 1$ için bu üstel yoğunluktur. $(r - 1)! = \Gamma(r)$ faktöriyeli, $r$ yerine gerçek bir üs kullanmayı akla getirir.

## Gama dağılımı

::: definition def:gamma-law (Gama dağılımı)
$\alpha > 0$ ve $\lambda > 0$ olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in şekil parametresi $\alpha$ ve hız parametresi $\lambda$ olan **gama dağılımı** (gamma distribution) vardır denir:
$$ f(x) = \begin{cases} \dfrac{\lambda^\alpha}{\Gamma(\alpha)} \, x^{\alpha - 1} e^{-\lambda x} , & x > 0 , \\[1ex] 0 , & x \le 0 . \end{cases} $$
Bunu $X \sim \operatorname{Gamma}(\alpha, \lambda)$ diye yazarız.
:::

::: lean def:gamma-law
:::

$t = \lambda x$ dönüşümü $\int_0^\infty \lambda^\alpha x^{\alpha - 1} e^{-\lambda x} \, dx$ integralini $\int_0^\infty t^{\alpha - 1} e^{-t} \, dt = \Gamma(\alpha)$ integraline çevirir, bu yüzden $f$ bir yoğunluktur. $\operatorname{Gamma}(1, \lambda)$ dağılımı $\operatorname{Exp}(\lambda)$ dağılımıdır. $\alpha = r$ tam sayısı için bu dağılım, yukarıda bulduğumuz $r$'inci olayı bekleme süresinin limit dağılımıdır. Bölüm 7, $r$ tane bağımsız $\operatorname{Exp}(\lambda)$ değişkeninin toplamının $\operatorname{Gamma}(r, \lambda)$ dağılımına sahip olduğunu ispatlar. Bu, @prop:dl-negative-binomial-sum önermesinin sürekli karşılığıdır.

Şekil parametresi yoğunluğun biçimini belirler (@fig:cl-gamma). $\alpha < 1$ için yoğunluk 0 yakınında sınırsızdır. $\alpha = 1$ için yoğunluk 0'daki $\lambda$ değerinden azalır. $\alpha > 1$ için yoğunluk 0'dan başlar, $(\alpha - 1)/\lambda$ noktasında en büyük değerine çıkar ve yeniden azalır. Hız yalnızca ölçeği değiştirir: $X \sim \operatorname{Gamma}(\alpha, \lambda)$ ve $c > 0$ ise, $(0, \infty)$ üzerinde $g(x) = cx$ ile @thm:density-transform gereğince $cX \sim \operatorname{Gamma}(\alpha, \lambda / c)$ olur.

::: figure fig:cl-gamma {fig=p1-gamma-family width=1}
Gama yoğunlukları. (a) $\alpha = \frac12$, 1, 2 ve 5 için $\operatorname{Gamma}(\alpha, 1)$. (b) $\alpha = 1$, 4 ve 16 için $\operatorname{Gamma}(\alpha, \alpha)$. Üçünün de beklenen değeri 1'dir ve $1/\alpha$ varyansı, $\alpha$ büyüdükçe çanı daraltır.
:::

::: theorem thm:gamma-mean-variance (Gama dağılımının momentleri)
$X \sim \operatorname{Gamma}(\alpha, \lambda)$ olsun ve $s > -\alpha$ bir gerçek sayı olsun. O zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[X^s] = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} . $$
Özel olarak $\mathbb{E}[X] = \dfrac{\alpha}{\lambda}$ ve $\operatorname{Var}(X) = \dfrac{\alpha}{\lambda^2}$ olur.
:::

::: proof
@thm:lotus ve $t = \lambda x$ dönüşümüyle şu bulunur:
$$ \mathbb{E}[X^s] = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha + s - 1} e^{-\lambda x} \, dx = \frac{\lambda^\alpha}{\Gamma(\alpha)} \cdot \frac{1}{\lambda^{\alpha + s}} \int_0^\infty t^{\alpha + s - 1} e^{-t} \, dt = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} , $$
Burada integral $\alpha + s > 0$ olduğu için yakınsar. Beklenen değer ve varyans için gerçek $x > 0$ olmak üzere $\Gamma(x + 1) = x \Gamma(x)$ eşitliğine ihtiyacımız var. $0 < c < b$ olmak üzere $t^x e^{-t}$ fonksiyonunu $[c, b]$ üzerinde, @prop:gamma-factorial ispatındaki gibi kısmi integralle alın: $c^x e^{-c}$ ve $b^x e^{-b}$ sınır terimleri 0'a yakınsar ve $x \int_c^b t^{x-1} e^{-t} \, dt$ terimi $x \Gamma(x)$'e yakınsar (@exr:tech-gamma-recursion). Böylece $\mathbb{E}[X] = \Gamma(\alpha + 1) / (\Gamma(\alpha) \lambda) = \alpha / \lambda$ ve $\mathbb{E}[X^2] = (\alpha + 1) \alpha / \lambda^2$ bulunur. @prop:variance-formula gereğince $\operatorname{Var}(X) = (\alpha^2 + \alpha - \alpha^2) / \lambda^2 = \alpha / \lambda^2$ olur.
:::

::: lean thm:gamma-mean-variance
:::

$r$'inci çağrıyı bekleme süresinin beklenen değeri ve varyansı, tek bir bekleme süresininkilerin $r$ katıdır. Bölüm 7 bunu bağımsız bekleme sürelerinin toplamlarıyla açıklar.

::: example ex:cl-third-call (Çözümlü bir örnek: üçüncü çağrı)
Çağrılar dakikada $\lambda = 3$ hızıyla geliyor. Üçüncü çağrının bir dakikadan sonra gelme olasılığını, ayrıca zamanının beklenen değerini ve standart sapmasını bulun.

Süre $T_3 \sim \operatorname{Gamma}(3, 3)$ dağılımına sahiptir. Yukarıdaki $Q$ kuyruğundan, $\lambda t = 3$ ile şu bulunur:
$$ \mathbb{P}(T_3 > 1) = e^{-3} \Big( 1 + 3 + \frac{9}{2} \Big) = 8.5 \, e^{-3} \approx 0.423 . $$
Yani dakikaların $\%42$'sinde yardım hattına en çok iki çağrı gelir. @thm:gamma-mean-variance gereğince beklenen değer $\frac33 = 1$ dakikadır ve standart sapma $\sqrt 3 / 3 \approx 0.58$ dakikadır.
:::

Örnek olmayan bir durum: bir ofise dakikada 3 e-posta geliyor ama bunlar öbekler hâlinde geliyor. Ayrık aralıklardaki sayılar bağımsız değildir, bu yüzden üçüncü e-postayı bekleme süresi gama dağılımına sahip değildir.

## Beta fonksiyonu ve beta dağılımı

Bir makine şişeleri dolduruyor ve şişelerin bir kısmı eksik doluyor. Bu oran günden güne değişir ve beta dağılımları onu modeller. Beta dağılımları düzgün sayılardan da çıkar. $U_1, \ldots, U_n$ bağımsız ve $[0, 1]$ üzerinde düzgün ise, maksimumları $M$'nin $[0, 1]$ üzerinde dağılım fonksiyonu $x^n$ ve yoğunluğu $n x^{n-1}$ olur (@exr:rv-max-uniforms). Bu yoğunluk, bir sabit farkıyla, $\alpha = n$ ve $\beta = 1$ ile $x^{\alpha - 1} (1 - x)^{\beta - 1}$ biçimindedir.

$\alpha > 0$ ve $\beta > 0$ için beta fonksiyonu şudur:
$$ \mathrm{B}(\alpha, \beta) = \int_0^1 x^{\alpha - 1} (1 - x)^{\beta - 1} \, dx . $$ {#eq:cl-beta-function}
İntegral $\alpha < 1$ iken 0'da, $\beta < 1$ iken 1'de has olmayan integraldir. Karşılaştırma ile yakınsar (@prop:improper-comparison): $(0, \frac12]$ üzerinde integrand en çok $2^{\lvert \beta - 1 \rvert} x^{\alpha - 1}$ kadardır ve $[\frac12, 1)$ üzerinde en çok $2^{\lvert \alpha - 1 \rvert} (1 - x)^{\beta - 1}$ kadardır.

::: proposition prop:cl-beta-function (Beta fonksiyonu)
$\alpha, \beta > 0$ olsun. O zaman:

1. $\mathrm{B}(\alpha, \beta) = \mathrm{B}(\beta, \alpha)$;
2. $\mathrm{B}(\alpha + 1, \beta) = \dfrac{\alpha}{\alpha + \beta} \, \mathrm{B}(\alpha, \beta)$;
3. $m, n \ge 1$ tam sayıları için $\mathrm{B}(m, n) = \dfrac{(m - 1)! \, (n - 1)!}{(m + n - 1)!}$.
:::

::: proof
1. @eq:cl-beta-function içinde, $0 < c < d < 1$ olmak üzere $[c, d]$ üzerinde $x = 1 - u$ yerine koyun ve $c \to 0$, $d \to 1$ alın.
2. $x^{\alpha} = x^{\alpha - 1} - x^{\alpha - 1}(1 - x)$ olduğundan $\mathrm{B}(\alpha + 1, \beta) = \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha, \beta + 1)$ olur. Şimdi $\mathrm{B}(\alpha + 1, \beta)$ integralini $[c, d]$ üzerinde, $x^\alpha$ ve $(1 - x)^{\beta - 1} = \big( -(1 - x)^\beta / \beta \big)'$ çarpanlarıyla kısmi integralle alın:
$$ \int_c^d x^\alpha (1 - x)^{\beta - 1} \, dx = \Big[ -\frac{x^\alpha (1 - x)^\beta}{\beta} \Big]_c^d + \frac{\alpha}{\beta} \int_c^d x^{\alpha - 1} (1 - x)^\beta \, dx . $$
$c \to 0$ ve $d \to 1$ iken, $\alpha, \beta > 0$ olduğu için köşeli parantez 0'a yakınsar. Böylece $\mathrm{B}(\alpha + 1, \beta) = \frac\alpha\beta \mathrm{B}(\alpha, \beta + 1) = \frac\alpha\beta \big( \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha + 1, \beta) \big)$ olur. $\mathrm{B}(\alpha + 1, \beta)$ için çözün: $\frac{\alpha}{\alpha + \beta} \mathrm{B}(\alpha, \beta)$ bulunur.
3. $m = 1$ için $\mathrm{B}(1, n) = \int_0^1 (1 - x)^{n - 1} \, dx = \frac1n = \frac{(n - 1)!}{n!}$. Formül $m$ için geçerliyse, madde 2 $\mathrm{B}(m + 1, n) = \frac{m}{m + n} \cdot \frac{(m - 1)! (n - 1)!}{(m + n - 1)!} = \frac{m! \, (n - 1)!}{(m + n)!}$ verir. Bu, $m + 1$ için formüldür.
:::

::: lean prop:cl-beta-function
:::

Madde 3, her $\alpha, \beta > 0$ için geçerli olan şu genel özdeşliği akla getirir:
$$ \mathrm{B}(\alpha, \beta) = \frac{\Gamma(\alpha) \, \Gamma(\beta)}{\Gamma(\alpha + \beta)} , $$ {#eq:cl-beta-gamma}
İspatı $\Gamma(\alpha)\Gamma(\beta)$ çarpımını bir çeyrek düzlem üzerinde integral olarak yazar ve değişkenleri değiştirir. Bölüm 7 bunu, gereken ortak yoğunluklarla birlikte verir.

::: definition def:beta-law (Beta dağılımı)
$\alpha > 0$ ve $\beta > 0$ olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in parametreleri $\alpha$ ve $\beta$ olan **beta dağılımı** (beta distribution) vardır denir:
$$ f(x) = \begin{cases} \dfrac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{\mathrm{B}(\alpha, \beta)} , & 0 < x < 1 , \\[1ex] 0 , & \text{aksi hâlde.} \end{cases} $$
Bunu $X \sim \operatorname{Beta}(\alpha, \beta)$ diye yazarız.
:::

::: lean def:beta-law
:::

$\operatorname{Beta}(1, 1)$ dağılımı $\operatorname{Unif}(0, 1)$ dağılımıdır. $n$ bağımsız düzgün sayının maksimumu $\operatorname{Beta}(n, 1)$ dağılımına sahiptir, çünkü $\mathrm{B}(n, 1) = \frac1n$. $X \sim \operatorname{Beta}(\alpha, \beta)$ ise, @thm:density-transform ve @prop:cl-beta-function önermesinin 1. maddesi gereğince $1 - X \sim \operatorname{Beta}(\beta, \alpha)$ olur. @fig:cl-beta içindeki resim biçimleri gösteriyor. $\alpha = \beta$ için yoğunluk $\frac12$ etrafında simetriktir. İki parametre de 1'in altındaysa U biçimlidir, ikisi de 1'in üstündeyse tek tepelidir.

::: figure fig:cl-beta {fig=p1-beta-family width=1}
Beta yoğunlukları. (a) $a = \frac12$, 1, 2 ve 8 için simetrik $\operatorname{Beta}(a, a)$ dağılımları: bir U biçimi, düz düzgün yoğunluk, bir tepe ve $\frac12$ etrafında dar bir tepe. (b) $\operatorname{Beta}(2, 5)$ ve ayna görüntüsü $\operatorname{Beta}(5, 2)$, beklenen değerleri $\frac27$ ve $\frac57$ işaretli.
:::

::: proposition prop:cl-beta-moments (Beta dağılımının beklenen değeri ve varyansı)
$X \sim \operatorname{Beta}(\alpha, \beta)$ ise şu eşitlikler geçerlidir:
$$ \mathbb{E}[X] = \frac{\alpha}{\alpha + \beta} , \qquad \operatorname{Var}(X) = \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} . $$
:::

::: proof
@thm:lotus gereğince, @prop:cl-beta-function önermesinin 2. maddesiyle $\mathbb{E}[X] = \mathrm{B}(\alpha + 1, \beta) / \mathrm{B}(\alpha, \beta) = \frac{\alpha}{\alpha + \beta}$ olur. Madde 2'yi iki kez uygulayın: $\mathbb{E}[X^2] = \mathrm{B}(\alpha + 2, \beta) / \mathrm{B}(\alpha, \beta) = \frac{(\alpha + 1) \alpha}{(\alpha + \beta + 1)(\alpha + \beta)}$. O zaman şu bulunur:
$$ \operatorname{Var}(X) = \frac{\alpha (\alpha + 1)}{(\alpha + \beta)(\alpha + \beta + 1)} - \frac{\alpha^2}{(\alpha + \beta)^2} = \frac{\alpha \big( (\alpha + 1)(\alpha + \beta) - \alpha (\alpha + \beta + 1) \big)}{(\alpha + \beta)^2 (\alpha + \beta + 1)} , $$
Paydaki parantezin değeri $\beta$'dır.
:::

::: lean prop:cl-beta-moments
:::

$\operatorname{Beta}(\alpha, \beta)$ dağılımının beklenen değeri, $\alpha + \beta$ içinde $\alpha$'nın payıdır. İki parametre sabit bir oranla büyüdüğünde varyans 0'a yakınsar ve dağılım beklenen değerinin yakınında toplanır.

::: pitfall pit:cl-gamma-parameters (İki gama ve iki gösterim)
$\Gamma(x)$ gama fonksiyonu, her $x > 0$ için bir sayıdır. $\operatorname{Gamma}(\alpha, \lambda)$ gama dağılımı ise bir dağılımdır ve $\Gamma(\alpha)$ yalnızca onun normalleştirme sabitidir. Ayrıca gama dağılımının ikinci parametresi bu kitapta ve Mathlib'de (`ProbabilityTheory.gammaMeasure a r`) bir hızdır, ama birçok kitap ve program $\theta = 1/\lambda$ ölçeğini kullanır. Bir formülü ya da programı kullanmadan önce gösterimi kontrol edin.
:::

::: check chk:cl-gamma-beta
1. $X \sim \operatorname{Gamma}(4, 2)$ olsun. $\mathbb{E}[X]$, $\operatorname{Var}(X)$ ve $\mathbb{E}[1/X]$ değerlerini bulun.
2. $\mathrm{B}(2, 3)$ değerini ve $\operatorname{Beta}(2, 3)$ dağılımının yoğunluğunu hesaplayın. Beklenen değerini ve en büyük değerini bulun.
3. On bağımsız sayı $[0, 1]$ üzerinde düzgündür. Maksimumlarının dağılımını ve maksimumun 0.8'in altında olma olasılığını bulun.
:::
