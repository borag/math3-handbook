---
title: Morera teoremi ve limitler
source: content/N5-complex-analysis/04-integral-formula/04-cif-morera.md
source_hash: "ab33d37d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Goursat teoremi, bir holomorf fonksiyonun her üçgenin sınırı üzerindeki integralinin $0$ olduğunu söyler. Bunun karşıtı sürekli fonksiyonlar için geçerlidir ve holomorf fonksiyonların limitlerinin holomorf olduğunu gösteren araç budur.

## Morera teoremi

::: theorem thm:cif-morera (Morera teoremi)
$U$ açık ve $f \colon U \to \mathbb{C}$ sürekli olsun. $U$ içindeki her kapalı üçgen $T$ için $\oint_{\partial T} f(z) \, dz = 0$ olduğunu varsayalım. O zaman $f$, $U$ üzerinde holomorftur.
:::

::: proof
Holomorflik her noktadaki bir özelliktir, bu yüzden bunu $U$ içindeki her $D$ diski üzerinde ispatlamak yeterlidir. Bir disk merkezine göre yıldız biçimlidir, bu yüzden @cor:cint-primitive-star gereğince $f$ fonksiyonunun $D$ üzerinde $F' = f$ olacak şekilde bir ilkeli $F$ vardır. O zaman $F$, $D$ üzerinde holomorftur ve @cor:cif-smooth gereğince türevi $f$ de holomorftur.
:::

::: lean thm:cif-morera
:::

Bu, **Morera teoremi**dir (Morera's theorem). Goursat teoremiyle birlikte şunu söyler: sürekli bir fonksiyon, ancak ve ancak küçük üçgenler üzerindeki integralleri sıfırsa holomorftur. Karmaşık türevlenebilirlikten farklı olarak bu koşul integraller hakkındadır ve integraller limit altında iyi davranır.

::: example ex:cif-morera-line (Bir doğru önemli değildir)
$f$, bir gerçek nokta çevresindeki $D$ diski üzerinde sürekli ve $D \setminus \mathbb{R}$ üzerinde holomorf olsun. O zaman $f$, $D$ üzerinde holomorftur. $T \subseteq D$, gerçek ekseni kesen bir kapalı üçgen olsun ve $T_\varepsilon^{\pm}$, $T$'nin $\pm \operatorname{Im} z \ge \varepsilon$ olan parçaları olsun. Her parça, $f$'nin holomorf olduğu dışbükey açık $D \cap \{ \pm \operatorname{Im} z > 0 \}$ kümesinin içinde bir dışbükey çokgendir, bu yüzden sınır integrali @thm:cint-cauchy-disc gereğince $0$'dır. $\varepsilon \to 0$ iken bu integraller, $f$'nin $T$ üzerindeki düzgün sürekliliği sayesinde, $T$'nin eksenin üstündeki ve altındaki parçaları üzerindeki integrallere yakınsar. Eksen boyunca iki yol birbirini götürdüğü için bunların toplamı $\oint_{\partial T} f$ olur. Böylece Morera teoremi uygulanır. Bölüm 8 bu olguyu yansıma ilkesi için kullanır.
:::

## Yerel düzgün yakınsaklık

Geometrik seri $\sum_n z^n$, $\mathbb{D}$ üzerinde $1/(1 - z)$'ye yakınsar ama düzgün yakınsamaz: her $n$ için $|z|^n / |1 - z|$ hatası $\mathbb{D}$ üzerinde sınırsızdır. $\rho < 1$ olan her daha küçük $\bar D(0, \rho)$ diski üzerinde hata en fazla $\rho^n/(1 - \rho)$'dur ve bu $0$'a yakınsar. @fig:cif-weierstrass bunu gerçek eksenin $[0, 1)$ parçası üzerinde gösterir. Bu türden yakınsaklık, holomorf fonksiyonlar için doğal olandır.

::: figure fig:cif-weierstrass {fig=n5-cif-weierstrass width=0.62}
Geometrik serinin $1 + x + \dots + x^{n-1}$ kısmi toplamının $x \in [0, 1)$ için $x^n/(1 - x)$ hatası; $n = 4$, $8$ ve $16$ için. Gölgeli $[0, 0.8]$ kısmında en büyük hata $0.8^n/0.2$'dir ve bu $0$'a yakınsar. $1$ yakınında hata her $n$ için sınırsızdır.
:::

::: definition def:cif-locally-uniform (Yerel düzgün yakınsaklık)
$U \subseteq \mathbb{C}$ açık olsun ve $f_n$ ile $f$, $U$ üzerinde fonksiyonlar olsun. $(f_n)$ dizisi $U$ içindeki her kompakt $K$ kümesi üzerinde $f$'ye düzgün yakınsıyorsa (@def:nsp-uniform-convergence), dizinin $U$ üzerinde $f$'ye yerel düzgün yakınsadığı söylenir; bu yakınsama türüne **yerel düzgün yakınsaklık** (locally uniform convergence) denir. Bir serinin kısmi toplamları yerel düzgün yakınsıyorsa seri yerel düzgün yakınsar.
:::

::: lean def:cif-locally-uniform
:::

Her nokta çevresindeki bir kapalı disk üzerinde düzgün yakınsaklığı denetlemek yeterlidir. $U$ içindeki kompakt bir $K$ kümesi, noktaları çevresindeki, kapanışları $U$ içinde kalan ve üzerlerinde dizinin düzgün yakınsadığı açık disklerle örtülür. Bunlardan sonlu tanesi $K$'yı örter ve sonlu sayıda küme üzerinde düzgün yakınsaklık, bunların birleşimi üzerinde düzgün yakınsaklıktır.

::: theorem thm:cif-weierstrass (Limitler üzerine Weierstrass teoremi)
$U$ açık olsun, $f_n$ fonksiyonları $U$ üzerinde holomorf olsun ve $f_n \to f$ yakınsaması $U$ üzerinde yerel düzgün olsun. O zaman $f$, $U$ üzerinde holomorftur ve her $k \ge 1$ için $f_n^{(k)}$ türevleri $U$ üzerinde $f^{(k)}$'ya yerel düzgün yakınsar.
:::

::: proof
$f$ limiti, sürekli fonksiyonların düzgün limiti olarak $U$ içindeki her kapalı disk üzerinde süreklidir (@thm:nsp-uniform-limit), bu yüzden $U$ üzerinde süreklidir. $T \subseteq U$ bir kapalı üçgen olsun. Sınırı kompakttır, bu yüzden üzerinde $f_n \to f$ düzgün yakınsar ve @prop:cint-uniform-limit ile @thm:cint-goursat gereğince
$$ \oint_{\partial T} f(z) \, dz = \lim_{n \to \infty} \oint_{\partial T} f_n(z) \, dz = 0 . $$
@thm:cif-morera gereğince $f$ holomorftur.

Türevler için $\bar D(a, 2\rho) \subseteq U$ olsun ve $\varepsilon_n$, bu kapalı disk üzerinde $|f_n - f|$ fonksiyonunun en büyük değeri olsun. $|z - a| \le \rho$ için $\bar D(z, \rho)$ kapalı diski $\bar D(a, 2\rho)$ içinde kalır. $f_n - f$ için $C(z, \rho)$ üzerinde Cauchy kestirimi @eq:cif-estimates şunu verir:
$$ |f_n'(z) - f'(z)| \le \frac{\varepsilon_n}{\rho} \to 0 . $$
Böylece $\bar D(a, \rho)$ üzerinde $f_n' \to f'$ düzgün yakınsar, dolayısıyla $U$ üzerinde yerel düzgün yakınsar. Bunu $f_n$ yerine $f_n'$ için uygulayın ve $k$ üzerinden tümevarım kullanın.
:::

::: lean thm:cif-weierstrass
:::

Teoremin gerçek sayı doğrusunda bir benzeri yoktur. N3'teki Weierstrass teoremine (@thm:sw-weierstrass) göre $[-1, 1]$ üzerinde $|x|$ fonksiyonu polinomların düzgün limitidir ve $0$'da türevi yoktur. Gerçek türevlenebilir fonksiyonların düzgün limitleri hiçbir yerde türevlenemez olabilir. Holomorf fonksiyonlarda ise limit bütün yapıyı korur.

::: corollary cor:cif-series (Holomorf fonksiyonların serileri)
$f_n$ fonksiyonları $U$ üzerinde holomorf olsun ve $U$ içindeki her noktanın, $\sum_n \max_{\bar D} |f_n| < \infty$ olacak şekilde bir $\bar D \subseteq U$ kapalı diski olsun. O zaman $f = \sum_n f_n$, $U$ üzerinde holomorftur ve her $k$ için $f^{(k)} = \sum_n f_n^{(k)}$ olur.
:::

::: proof
M-testi gereğince seri böyle her disk üzerinde düzgün yakınsar, dolayısıyla yerel düzgün yakınsar. @thm:cif-weierstrass teoremini kısmi toplamlara uygulayın.
:::

::: lean cor:cif-series
:::

::: example ex:cif-zeta (Zeta fonksiyonu)
$n \ge 1$ tam sayısı için $n^{-z} = e^{-z \ln n}$ olsun. Bu, $|n^{-z}| = n^{-\operatorname{Re} z}$ olan bir tam fonksiyondur. $\sigma > 1$ olmak üzere $\operatorname{Re} z \ge \sigma$ yarı düzleminde terimler $n^{-\sigma}$ ile sınırlıdır ve $\sum_n n^{-\sigma} < \infty$ olur. $\operatorname{Re} z > 1$ yarı düzleminin her noktasının, böyle bir yarı düzlemin içinde bir kapalı diski vardır. Böylece @cor:cif-series gereğince
$$ \zeta(z) = \sum_{n = 1}^{\infty} \frac{1}{n^z} $$
fonksiyonu $\operatorname{Re} z > 1$ için holomorftur ve $\zeta'(z) = -\sum_n (\ln n) \, n^{-z}$ olur. Bölüm 12 $\zeta$'yı $\mathbb{C} \setminus \{1\}$ kümesine genişletir.
:::

## İntegrallerle tanımlanan fonksiyonlar

Birçok fonksiyon, bir parametreye bağlı integrallerdir: Laplace ve Fourier dönüşümleri ve Bölüm 12'deki gama fonksiyonu. Morera teoremi, bunların parametreye göre holomorf olduğunu gösterir.

::: proposition prop:cif-integral-holomorphic (Holomorf parametreli integraller)
$U$ açık olsun, $[\alpha, \beta]$ kompakt bir aralık olsun ve $\varphi \colon [\alpha, \beta] \times U \to \mathbb{C}$ sürekli olsun; her $t$ için $z \mapsto \varphi(t, z)$ fonksiyonu $U$ üzerinde holomorf olsun. O zaman
$$ F(z) = \int_\alpha^\beta \varphi(t, z) \, dt $$
fonksiyonu $U$ üzerinde holomorftur.
:::

::: proof
$\bar D \subseteq U$ kapalı diski üzerinde $\varphi$, $[\alpha, \beta] \times \bar D$ kompakt kümesi üzerinde düzgün süreklidir (@thm:mcont-heine-cantor), bu yüzden $F$, $\bar D$ üzerinde ve dolayısıyla $U$ üzerinde süreklidir. $T \subseteq U$ bir kapalı üçgen olsun. $\partial T$'nin her kenarı bir $z(s)$, $0 \le s \le 1$ doğru parçasıdır ve $[\alpha, \beta] \times [0, 1]$ karesi üzerinde $\varphi(t, z(s)) z'(s)$ fonksiyonu süreklidir. Gerçek ve sanal kısımlarına uygulanan Fubini teoremi (@thm:fubini-box) gereğince integrallerin sırası değiştirilebilir:
$$ \oint_{\partial T} F(z) \, dz = \int_\alpha^\beta \oint_{\partial T} \varphi(t, z) \, dz \, dt = 0 , $$
Son eşitlik her $t$ için @thm:cint-goursat gereğince geçerlidir. Böylece @thm:cif-morera gereğince $F$ holomorftur.
:::

::: lean prop:cif-integral-holomorphic
:::

Örneğin $F(z) = \int_0^1 e^{tz} \, dt$ bir tam fonksiyondur. $z \neq 0$ için $(e^z - 1)/z$'ye eşittir, bu yüzden bu bölüm, $0$'da $1$ değerini alan bir tam fonksiyona genişler.

::: check chk:cif-morera
1. $f_n(z) = z^n$ dizisi $\mathbb{D}$ üzerinde yerel düzgün yakınsar mı? $\bar{\mathbb{D}}$ üzerinde? $\mathbb{D}$ üzerindeki limit nedir?
2. $\sum_{n \ge 1} z^n / n^2$ serisinin $\mathbb{D}$ üzerinde holomorf olduğunu gösterin ve türevini bir seri olarak yazın.
3. $\mathbb{R}$ üzerinde $f(x) = \sum_{n \ge 1} 2^{-n} \cos(4^n x)$ olsun. @thm:cif-weierstrass teoremi $f$'nin türevlenebilir olduğunu neden göstermez?
:::
