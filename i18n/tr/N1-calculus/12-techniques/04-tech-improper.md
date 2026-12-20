---
title: Has olmayan integraller
source: content/N1-calculus/12-techniques/04-tech-improper.md
source_hash: "0befd6ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'daki Riemann integrali, kapalı ve sınırlı bir aralıkta sınırlı bir fonksiyon ister. İki doğal soru bu koşulların ikisini de bozar. $1/x^2$ fonksiyonunun grafiği altında, 1'den sonsuza kadar kalan alan nedir? $1/\sqrt x$ fonksiyonunun grafiği altında 0'dan 1'e kadar kalan alan nedir? Fonksiyon burada sınırsızdır. İki durumda da integralin var olduğu daha küçük bir aralık üzerinde integral alırız ve aralığı büyütürüz.

## İki tür has olmayan integral

@fig:tech-improper-tail içindeki resme yeniden bakın. Her $b > 1$ için
$$ \int_1^b \frac{dx}{x^2} = \Big[ -\frac1x \Big]_1^b = 1 - \frac1b , \qquad \int_1^b \frac{dx}{x} = \ln b . $$
$b \to \infty$ iken birincisi 1'e yakınsar, ikincisi sınırsız büyür. $(0, 1]$ üzerinde sınırsız olan $1/\sqrt x$ fonksiyonu için, $[c, 1]$ üzerindeki integral her $c \in (0, 1)$ için vardır, çünkü fonksiyon orada süreklidir. @fig:tech-improper-singular bölgeyi gösterir.

::: figure fig:tech-improper-singular {fig=n1-improper-singular width=0.8}
$(0, 1]$ üzerinde $1/\sqrt x$ fonksiyonunun grafiği. Fonksiyon 0 yakınında sınırsızdır. $c = 0.04$ için $[c, 1]$ üzerindeki bölge boyalıdır ve alanı $2 - 2\sqrt c = 1.6$'dır. $c \to 0^+$ iken alan 2'ye yakınsar ve eksene yakın ince sivri uç giderek daha az alan ekler.
:::

$2 \sqrt x$ ters türevi $\int_c^1 dx/\sqrt x = 2 - 2 \sqrt c$ verir ve bu, $c \to 0^+$ iken 2'ye yakınsar. Bu limitler tanımın kendisidir.

::: definition def:improper-integral (Has olmayan integral)
1. $f$, $[a, \infty)$ üzerinde tanımlı ve her $b > a$ için $[a, b]$ üzerinde integrallenebilir bir fonksiyon olsun. $f$ fonksiyonunun $a$'dan $\infty$'a **has olmayan integral**i (improper integral) şudur:
$$ \int_a^\infty f = \lim_{b \to \infty} \int_a^b f , $$ {#eq:tech-improper-infinite}
limit $\mathbb{R}$ içinde varsa.
2. $f$, $(a, b]$ üzerinde tanımlı ve her $c \in (a, b)$ için $[c, b]$ üzerinde integrallenebilir bir fonksiyon olsun. $f$ fonksiyonunun $a$'dan $b$'ye has olmayan integrali şudur:
$$ \int_a^b f = \lim_{c \to a^+} \int_c^b f , $$ {#eq:tech-improper-singular}
limit $\mathbb{R}$ içinde varsa.

$\int_{-\infty}^b f$ integrali ve $[a, b)$ üzerinde tanımlı bir fonksiyon için $\int_a^b f$ integrali de aynı biçimde tanımlanır; sırasıyla $a \to -\infty$ ve $c \to b^-$ alınır.
:::

Limitler, @def:limit-at-infinity ve @def:one-sided-limit içindeki gibi, $b$ ve $c$ değişkenlerinin fonksiyonlarının limitleridir. $f$, Bölüm 10 anlamında $[a, b]$ üzerinde integrallenebilirse, @eq:tech-improper-singular Riemann integraliyle aynı sayıyı verir. Gerçekten de $\lvert f \rvert$ için bir $B$ sınırı alınırsa $\lvert \int_a^b f - \int_c^b f \rvert = \lvert \int_a^c f \rvert \le B (c - a)$ olur. Bu yüzden $\int_a^b f$ gösteriminde bir çelişki yoktur.

::: definition def:improper-converges (Has olmayan integralin yakınsaklığı)
Has olmayan bir integral, @def:improper-integral içindeki limit $\mathbb{R}$ içinde varsa *yakınsar*, yoksa *ıraksar*. $\lvert f \rvert$ fonksiyonunun integrali yakınsıyorsa, $f$ fonksiyonunun integrali *mutlak olarak* yakınsar. $f$'nin integrali bir $(a, b)$ aralığının iki ucunda da has olmayan bir integralse ($a$ değeri $-\infty$, $b$ değeri $\infty$ olabilir), bir $m \in (a, b)$ noktası seçin. O zaman $\int_a^m f$ ve $\int_m^b f$ ikisi de yakınsıyorsa $\int_a^b f$ yakınsar ve değeri bunların toplamıdır.
:::

Son kısımdaki değer, integralin toplamsallığı (@thm:integral-properties) sayesinde $m$'ye bağlı değildir. Aynı kural, $f$'nin sınırsız olduğu bir iç noktada da aralığı ikiye böler.

::: example ex:tech-power-integrals (x'in kuvvetleri)
$p$ bir gerçek sayı olsun. Bölüm 16'daki gerçek üslü kuvvetleri kullanıyoruz (@def:real-power).

1. $p \ne 1$ ve $b > 1$ için $\int_1^b x^{-p} \, dx = \frac{b^{1-p} - 1}{1 - p}$. $b \to \infty$ iken $p > 1$ için $b^{1-p} \to 0$, $p < 1$ için $b^{1-p} \to \infty$ olur. $p = 1$ için integral $\ln b \to \infty$ olur. Böylece $\int_1^\infty x^{-p} \, dx$ ancak ve ancak $p > 1$ ise yakınsar ve o zaman değeri $\frac{1}{p - 1}$'dir.
2. $p \ne 1$ ve $0 < c < 1$ için $\int_c^1 x^{-p} \, dx = \frac{1 - c^{1-p}}{1 - p}$. $c \to 0^+$ iken $p < 1$ için $c^{1-p} \to 0$, $p > 1$ için $c^{1-p} \to \infty$ olur. $p = 1$ için integral $-\ln c \to \infty$ olur. Böylece $\int_0^1 x^{-p} \, dx$ ancak ve ancak $p < 1$ ise yakınsar ve o zaman değeri $\frac{1}{1 - p}$'dir.
3. Dolayısıyla $\int_0^\infty x^{-p} \, dx$ her $p$ için ıraksar: iki uçtan birinde limit her zaman bozulur.
:::

::: example ex:tech-exponential-tail (Üstel bir kuyruk)
$a > 0$ için $b \to \infty$ iken $\int_0^b e^{-ax} \, dx = \frac{1 - e^{-ab}}{a} \to \frac1a$ olur, yani $\int_0^\infty e^{-ax} \, dx = \frac1a$. Aynı biçimde, Bölüm 16'ya göre $\int_0^\infty \frac{dx}{1 + x^2} = \lim_{b \to \infty} \arctan b = \frac\pi2$. $1/(1 + x^2)$ fonksiyonunun simetrisi sayesinde $\int_{-\infty}^{\infty} \frac{dx}{1 + x^2} = \pi$.
:::

::: pitfall pit:tech-symmetric-limit
$\int_{-\infty}^{\infty} f$ için iki uç birbirinden ayrı olarak sonsuza gider. $f(x) = x$ fonksiyonunda her $b$ için $\int_{-b}^{b} x \, dx = 0$'dır, ama $\int_0^\infty x \, dx$ ıraksar, bu yüzden $\int_{-\infty}^{\infty} x \, dx$ ıraksar. $\int_{-b}^{b} f$ ifadesinin limiti farklı bir kavramdır, esas değerdir; integral ıraksadığında bile var olabilir.
:::

@pit:ftc-unbounded içindeki integral artık 0 iç noktasında has olmayan bir integraldir. Onun $\int_0^1 dx/x^2$ parçası, @ex:tech-power-integrals örneğinin 2. maddesine göre ($p = 2$) ıraksar. Böylece $\int_{-1}^{1} dx/x^2$ ıraksar. Yanlış $-2$ değeri, ters türevin var olmadığı bir noktanın üzerinden ters türev kullanılmasından gelmişti.

## Karşılaştırma

Has olmayan integrallerin çoğunun kapalı formda bir ters türevi yoktur. O zaman yakınsaklığa, bilinen bir integralle karşılaştırarak karar veririz. Negatif olmayan bir fonksiyon için yakınsaklık yalnızca bir sınıra bağlıdır, tıpkı terimleri negatif olmayan seriler gibi (@prop:ser-nonneg-bounded).

::: proposition prop:improper-comparison (Has olmayan integraller için karşılaştırma testi)
$f$ ve $g$, $[a, \infty)$ üzerinde tanımlı ve her $b > a$ için $[a, b]$ üzerinde integrallenebilir fonksiyonlar olsun ve her $x \ge a$ için $0 \le f(x) \le g(x)$ olsun.

1. $\int_a^\infty g$ yakınsıyorsa $\int_a^\infty f$ yakınsar ve $\int_a^\infty f \le \int_a^\infty g$ olur.
2. $\int_a^\infty f$ ıraksıyorsa $\int_a^\infty g$ ıraksar.

Aynısı, $(a, b]$ üzerindeki fonksiyonlar ve @eq:tech-improper-singular has olmayan integrali için de geçerlidir.
:::

::: proof
$b > a$ için $F(b) = \int_a^b f$ ve $G(b) = \int_a^b g$ olsun. $f \ge 0$ olduğundan $F$ artandır: $b < b'$ için $F(b') - F(b) = \int_b^{b'} f \ge 0$ olur, bu @thm:integral-properties teoremindeki sıralama özelliğinden gelir. Aynısı $G$ için de geçerlidir, bu yüzden her $b$ için $G(b) \le \lim_{b' \to \infty} G(b') = \int_a^\infty g$ olur. Sıralama özelliğine göre $F(b) \le G(b) \le \int_a^\infty g$. Yani $F$ artan ve üstten sınırlıdır. $L = \sup_{b > a} F(b)$ olsun. $\varepsilon > 0$ için $F(b_0) > L - \varepsilon$ olan bir $b_0$ vardır ve $b > b_0$ için $L - \varepsilon < F(b_0) \le F(b) \le L$ elde ederiz. Böylece $b \to \infty$ iken $F(b) \to L$ olur. Bu, madde 1'dir ve $L \le \int_a^\infty g$ olur. Madde 2, madde 1'in karşıt tersidir. $(a, b]$ üzerindeki fonksiyonlar için, $c$ değeri $a$'ya azalırken $c \mapsto \int_c^b f$ fonksiyonu artar ve aynı ispat işler.
:::

::: lean prop:improper-comparison
:::

İspat daha fazlasını gösterir: $f \ge 0$ için $\int_a^\infty f$ integrali ancak ve ancak $\int_a^b f$ integralleri sınırlı ise yakınsar. Seriler için olduğu gibi (@prop:absolute-implies-convergent), mutlak yakınsaklık yakınsaklığı gerektirir.

::: proposition prop:tech-absolute-convergence (Mutlak yakınsaklık yakınsaklığı gerektirir)
$f$, her $b > a$ için $[a, b]$ üzerinde integrallenebilir olsun. $\int_a^\infty \lvert f \rvert$ yakınsıyorsa $\int_a^\infty f$ yakınsar ve $\big\lvert \int_a^\infty f \big\rvert \le \int_a^\infty \lvert f \rvert$ olur.
:::

::: proof
$\lvert f \rvert$ fonksiyonu @thm:integral-properties teoremine göre her $[a, b]$ üzerinde integrallenebilirdir, $f + \lvert f \rvert$ fonksiyonu da öyledir. $0 \le f + \lvert f \rvert \le 2 \lvert f \rvert$ olur. @prop:improper-comparison önermesine göre $\int_a^\infty (f + \lvert f \rvert)$ yakınsar. O zaman $\int_a^b f = \int_a^b (f + \lvert f \rvert) - \int_a^b \lvert f \rvert$ ifadesinin $b \to \infty$ iken bir limiti vardır. Sınır, $-\lvert f \rvert \le f \le \lvert f \rvert$ eşitsizliğinden ve limitte sıralama özelliğinden çıkar.
:::

::: example ex:tech-comparisons (Karşılaştırmalar)
1. $x \ge 1$ için $0 \le e^{-x^2} \le e^{-x}$, çünkü $x^2 \ge x$ ve $\exp$ artandır. @ex:tech-exponential-tail örneğine göre $\int_1^\infty e^{-x^2} \, dx$ yakınsar ve en fazla $\int_1^\infty e^{-x} \, dx = 1/e$ kadardır.
2. $x \ge 1$ için $\lvert \sin x / x^2 \rvert \le 1/x^2$. Bu yüzden $\int_1^\infty \frac{\sin x}{x^2} \, dx$ integrali, @ex:tech-power-integrals örneğinin 1. maddesine göre ($p = 2$) mutlak olarak yakınsar.
3. $x \ge 2$ için $\ln x < x$, çünkü $e^x \ge 1 + x > x$ (@prop:elem-exp-positive). Böylece $\frac{1}{\ln x} > \frac1x$ olur ve $\int_2^\infty \frac{dx}{\ln x}$ integrali, önermenin 2. maddesine göre ıraksar.
4. $(0, 1]$ üzerinde $0 < \frac{e^{-x}}{\sqrt x} \le \frac{1}{\sqrt x}$, bu yüzden $\int_0^1 \frac{e^{-x}}{\sqrt x} \, dx$ yakınsar ve değeri en fazla 2'dir.
:::

Bir integral, mutlak olarak yakınsamadan yakınsayabilir. @exr:tech-sin-over-x bunu $\int_1^\infty \frac{\sin x}{x} \, dx$ için gösterir. $\sin x / x$ fonksiyonunun tümseklerinin alanları, alterne bir serinin terimleri gibi (@thm:alternating-series-test), işaret değiştirir ve küçülür.

::: check chk:tech-improper
1. $\int_0^\infty x e^{-x^2} \, dx$ ve $\int_0^1 \frac{dx}{\sqrt{1 - x}}$ integrallerini hesaplayın.
2. $\int_1^\infty \frac{dx}{x^3 + x}$ yakınsar mı? $\int_0^1 \frac{dx}{x^3 + x}$ yakınsar mı?
3. $\int_1^\infty f$ integralinin yakınsaklığı, $x \to \infty$ iken $f(x) \to 0$ olduğunu gerektirir mi? Cevap vermeden önce @exr:tech-tail-not-zero alıştırmasını düşünün.
:::
