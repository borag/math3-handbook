---
title: Limitler, integraller ve türevler
source: content/N3-real-analysis/07-normed-spaces/04-nsp-limits.md
source_hash: "f290a8e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, sürekli fonksiyonların integrallerinin düzgün limitlere geçtiğini (@thm:uniform-limit-integral) ve türevler düzgün yakınsadığında türevlerin limite geçtiğini (@thm:uniform-limit-derivative) ispatladı. Bu kısım her iki olguyu normlu uzayların diliyle yeniden ifade eder ve birincisini Riemann integrallenebilir fonksiyonlara genişletir. Ayrıca Dini teoremini her kompakt metrik uzay üzerinde ispatlar.

## İntegraller

İntegrallenebilir fonksiyonların düzgün limiti integrallenebilirdir ve integral, sup normu için süreklidir.

::: proposition prop:nsp-integral-limit (Düzgün limitlerin integralleri)
$f_n$, $[a, b]$ üzerinde Riemann integrallenebilir olsun ve $[a, b]$ üzerinde $f_n \to f$ düzgün olsun. O zaman $f$ Riemann integrallenebilirdir ve
$$ \left| \int_a^b f_n - \int_a^b f \right| \le (b - a) \, \lVert f_n - f \rVert_\infty . $$
:::

::: proof
$\delta_n = \lVert f_n - f \rVert_\infty$ olsun. $|f| \le |f_n| + \delta_n$ olduğundan $f$ sınırlıdır. $P$, $[a, b]$ aralığının bir bölüntüsü olsun. $P$'nin her aralığında $f$'nin sup değeri en çok $f_n$'nin sup değeri artı $\delta_n$'dir ve $f$'nin inf değeri en az $f_n$'nin inf değeri eksi $\delta_n$'dir. Aralıkların uzunlukları toplamı $b - a$ eder, bu yüzden
$$ U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + 2 (b - a) \delta_n . $$
$\varepsilon > 0$ olsun. $2(b - a)\delta_n < \varepsilon/2$ olacak şekilde $n$'yi seçin, sonra @thm:riemann-criterion ile $U(f_n, P) - L(f_n, P) < \varepsilon/2$ olacak şekilde $P$'yi seçin. O zaman $U(f, P) - L(f, P) < \varepsilon$ olur ve @thm:riemann-criterion, $f$'nin integrallenebilir olduğunu gösterir. $f_n - f$ farkı, değerleri $[-\delta_n, \delta_n]$ aralığında olan integrallenebilir bir fonksiyondur, bu yüzden @thm:integral-properties gereğince integrali $[-(b - a)\delta_n, (b - a)\delta_n]$ aralığındadır.
:::

Böylece Riemann integrallenebilir fonksiyonlar, $B([a, b])$ Banach uzayının kapalı bir alt uzayı olan $R[a, b]$'yi oluşturur ve $R[a, b]$ sup normuyla bir Banach uzayıdır. $I(f) = \int_a^b f$ integrali bu uzay üzerinde $|I(f)| \le (b - a) \lVert f \rVert_\infty$ olan doğrusal bir dönüşümdür. @prop:nsp-norm-metric gereğince $|I(f) - I(g)| \le (b - a) \lVert f - g \rVert_\infty$ olur, yani $I$ bir Lipschitz dönüşümüdür. @sec:nsp-operators bu biçimde sınırları olan doğrusal dönüşümleri inceler.

Noktasal limitlerde bunların hepsi bozulur. $[0, 1]$ üzerinde $f_n(x) = n^2 x (1 - x)^n$ olsun. Her $x$ için değerler $0$'a yakınsar, ama
$$ \int_0^1 f_n = \frac{n^2}{(n + 1)(n + 2)} \to 1 . $$
Grafikler $0$ yakınında tümseklerdir. Tepe noktası $x = 1/(n + 1)$ noktasındadır ve yüksekliği $n \big( n/(n + 1) \big)^{n+1}$'dir; bu yükseklik $n/e$ gibi büyür. Dolayısıyla $\lVert f_n \rVert_\infty \to \infty$ olur ve yakınsama düzgün değildir.

## Türevler

$f_n$'nin düzgün yakınsaması türevler hakkında hiçbir şey söylemez. $\sin(nx)/n$ fonksiyonları düzgün olarak $0$'a yakınsar, oysa türevleri olan $\cos(nx)$ çoğu noktada yakınsamaz. Sup normu türevi görmez, @ex:nsp-normed-spaces içindeki $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normu ise görür.

::: proposition prop:nsp-derivative-limit ($C^1[a, b]$ uzayı tamdır)
$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normuyla $C^1[a, b]$ uzayı bir Banach uzayıdır. Bu norm yerine sup normuyla alınırsa tam değildir.
:::

::: proof
$(f_n)$, $\lVert \cdot \rVert_{C^1}$ için bir Cauchy dizisi olsun. Hem $\lVert f_n - f_m \rVert_\infty$ hem de $\lVert f_n' - f_m' \rVert_\infty$ en çok $\lVert f_n - f_m \rVert_{C^1}$ kadardır. Böylece $(f_n)$ ve $(f_n')$, $C[a, b]$ Banach uzayında birer Cauchy dizisidir ve sırasıyla $f$ ve $g$ limitleri vardır. @thm:uniform-limit-derivative gereğince $f$ türevlenebilirdir, $f' = g$ olur ve $g$ süreklidir. Yani $f \in C^1[a, b]$ ve
$$ \lVert f_n - f \rVert_{C^1} = \lVert f_n - f \rVert_\infty + \lVert f_n' - g \rVert_\infty \to 0 . $$
İkinci iddia için $[-1, 1]$ üzerinde $f_n(x) = \sqrt{x^2 + 1/n}$ olsun. Her $f_n$, $C^1[-1, 1]$ içindedir ve
$$ 0 \le f_n(x) - |x| = \frac{1/n}{\sqrt{x^2 + 1/n} + |x|} \le \frac{1}{\sqrt n} . $$
Böylece $C[-1, 1]$ içinde $f_n \to |x|$ olur ve $(f_n)$, sup normu için bir Cauchy dizisidir. Limiti $0$'da türevlenebilir değildir. $(f_n)$'nin sup normu için $C^1[-1, 1]$ içinde bir $h$ limiti olsaydı $h = |x|$ olurdu, bu bir çelişkidir.
:::

## Dini teoremi

Limiti sürekli olan, sürekli fonksiyonlardan oluşan monoton bir dizi, kompakt bir küme üzerinde düzgün yakınsar. N1 bunu $[a, b]$ üzerinde Bolzano-Weierstrass teoremiyle ispatladı (@prop:fs-dini). Açık örtülerle ispat her kompakt metrik uzayda çalışır ve kısalır.

::: proposition prop:nsp-dini (Dini teoremi)
$K$ bir kompakt metrik uzay olsun ve $f_n, f \colon K \to \mathbb{R}$ sürekli olsun. Her $n$ ve $x$ için $f_n(x) \le f_{n+1}(x)$ ise ve $f_n \to f$ noktasal olarak oluyorsa, $K$ üzerinde $f_n \to f$ düzgün olur. Her $n$ ve $x$ için $f_n(x) \ge f_{n+1}(x)$ olduğunda da aynısı geçerlidir.
:::

::: proof
$g_n = f - f_n$ olsun. Her $g_n$ süreklidir, $g_n \ge g_{n+1} \ge 0$ ve her $x$ için $g_n(x) \to 0$ olur. $\varepsilon > 0$ olsun ve $U_n = \{ x \in K : g_n(x) < \varepsilon \}$ alalım. Her $U_n$, sürekli bir dönüşümün altında açık bir kümenin ters görüntüsü olduğu için açıktır. $g_{n+1} \le g_n$ olduğundan $U_n \subseteq U_{n+1}$ olur. $g_n(x) \to 0$ olduğundan her $x$ bir $U_n$ içindedir. Böylece $U_n$ kümeleri $K$'nin bir açık örtüsünü oluşturur ve bunlardan sonlu sayıda tanesi $K$'yi örter. Bu kümeler artan olduğundan, bunların en büyüğü $U_N$, $K$'nin tamamıdır. $n \ge N$ ve her $x$ için bu, $0 \le g_n(x) \le g_N(x) < \varepsilon$ verir. Azalan $f_n$ için bunu $-f_n$ üzerine uygulayın.
:::

::: lean prop:nsp-dini
:::

İspat dört varsayımın hepsine ihtiyaç duyar. Kompakt olmayan $[0, 1)$ üzerinde $x^n$ fonksiyonları sürekli $0$ limitine azalır ve yakınsama düzgün değildir. $[0, 1]$ üzerinde ise sürekli olmayan bir limite azalırlar. @exr:nsp-dini-fails, monotonluk koşulu olmayan örnekleri ister.

::: example ex:nsp-dini-exp (Artan bir dizi)
$[0, 1]$ üzerinde $f_n(x) = (1 + x/n)^n$ olsun. N1, her $x$ için $f_n(x) \to e^x$ olduğunu gösterir. Dizi, $1, 1 + x/n, \dots, 1 + x/n$ olan $n + 1$ sayıya uygulanan aritmetik ve geometrik ortalama arasındaki eşitsizlik gereğince $n$'de artandır:
$$ \Big( 1 + \frac{x}{n} \Big)^n \le \Big( \frac{1 + n(1 + x/n)}{n + 1} \Big)^{n+1} = \Big( 1 + \frac{x}{n + 1} \Big)^{n+1} . $$
Dini teoremi gereğince $[0, 1]$ üzerinde $f_n$, $e^x$ fonksiyonuna düzgün yakınsar. @fig:nsp-dini, $f_1$, $f_2$, $f_4$ ve $f_8$ fonksiyonlarını gösteriyor. $e^x - f_n(x)$ hatası $x$ ile büyür ve bu $n$ değerleri için maksimumu olan $e - (1 + 1/n)^n$ yaklaşık $0.718$, $0.468$, $0.277$ ve $0.152$'dir.
:::

::: figure fig:nsp-dini {fig=n3-nsp-dini width=0.6}
$n = 1, 2, 4, 8$ için $(1 + x/n)^n$ fonksiyonları, $[0, 1]$ üzerinde kalın eğri olan $e^x$'e doğru artar. Hepsi süreklidir, bu yüzden Dini teoremi düzgün yakınsama verir. En büyük fark $x = 1$ noktasındadır.
:::

## Sertifikalı bir sup normu

Bir düzgün tahmini bilgisayarda kontrol etmek için, $[a, b]$ üzerinde verilen bir $f$ için, örneğin $f = f_n - f$ için, $\lVert f \rVert_\infty$ için sınırlar bulmamız gerekir. $f$'nin sonlu sayıda noktadaki değerleri bir alt sınır verir. Üst sınır vermezler, çünkü $f$ iki nokta arasında yüksek ve ince bir tepeye sahip olabilir. $f$ için bir $L$ Lipschitz sabiti bu tür tepeleri dışarıda bırakır. $x < y$, bir ızgaranın komşu iki noktası olsun ve $|f(x)| = u$, $|f(y)| = v$ olsun. Aralarındaki her $t$ için $|f(t)| \le u + L(t - x)$ ve $|f(t)| \le v + L(y - t)$ olur. İki sınırın ortalaması şunu verir:
$$ |f(t)| \le \frac{u + v + L(y - x)}{2} \qquad (x \le t \le y) . $$

::: algorithm alg:nsp-certified-sup (Bir sup normu için sertifikalı sınır)
1. girdi: $[a, b]$ üzerinde Lipschitz sabiti $L$ olan bir $f$ ve $n \ge 1$ hücre sayısı
2. $h = (b - a)/n$ ve $i = 0, \dots, n$ için $x_i = a + ih$ olsun
3. $m = \max_i |f(x_i)|$ olsun
4. $M = \max_{i < n} \big( |f(x_i)| + |f(x_{i+1})| + Lh \big)/2$ olsun
5. $m$ ve $M$ değerlerini döndürün; $m \le \lVert f \rVert_\infty \le M$ olur
:::

Her hücrede 4. adımın sınırı, iki değerin büyüğünü en çok $Lh/2$ kadar aşar, bu yüzden $M - m \le Lh/2$ olur. Go programı ızgara üzerinde tek bir geçiş yapar.

```go file=examples/N3/supnorm/supnorm.go region=grid
for i := 1; i <= n; i++ {
    x := a + float64(i)*h
    if i == n {
        x = b
    }
    v := math.Abs(f(x))
    r.Evals++
    if v > r.Lower {
        r.Lower, r.Arg = v, x
    }
    if c := (prev + v + lip*h) / 2; c > r.Upper {
        r.Upper = c
    }
    prev = v
}
```

$\tau$ büyüklüğünde bir fark için yaklaşık $L(b - a)/(2\tau)$ değer gerekir. Paket ayrıca uyarlanabilir bir sürüm de içerir: bu sürüm bir hücreyi, yalnızca sınırı o ana kadar bulunan en iyi değeri $\tau$'dan fazla aşarken ikiye böler. $[0, 1]$ üzerinde $x^{20}(1 - x)$ için, $L = 41$ ve $\tau = 10^{-6}$ ile ızgara $2.05 \times 10^7$ değer ister, uyarlanabilir sürüm ise $54\,441$ değer kullanır. Testler ayrıca @ex:nsp-cosine-series içindeki $s_n$ kısmi toplamının limitine olan uzaklığını bulur ve bunun M-testinin $t_n$ kuyruğuna eşit olduğunu doğrular.

::: check chk:nsp-limits
1. $[0, 1]$ üzerinde $f_n(x) = x^n/n$ olsun. $f_n$, $C[0, 1]$ içinde yakınsar mı? $\lVert \cdot \rVert_{C^1}$ ile $C^1[0, 1]$ içinde yakınsar mı?
2. $[0, 1]$ üzerinde $f_n(x) = n x^n (1 - x)$ olsun. Noktasal limiti ve $\lVert f_n \rVert_\infty$ değerini bulun. Yakınsama düzgün müdür? İntegraller, limitin integraline yakınsar mı?
3. @alg:nsp-certified-sup algoritmasını $[0, 1]$ üzerinde $f(x) = x(1 - x)$ için $L = 1$ ve $n = 2$ ile elle çalıştırın.
:::
