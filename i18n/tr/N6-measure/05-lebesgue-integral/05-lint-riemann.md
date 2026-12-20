---
title: Riemann integrali ve N3'ün integrali
source: content/N6-measure/05-lebesgue-integral/05-lint-riemann.md
source_hash: "064eb121"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann tanım kümesini küçük aralıklara böler ve değer çarpı uzunluk toplar. Lebesgue görüntü kümesini küçük dilimlere böler ve yükseklik çarpı ölçü toplar. @fig:lint-riemann-lebesgue bir fonksiyon için iki toplamı da gösterir. $[a, b]$ üzerinde sürekli bir fonksiyon için iki toplam da aynı sayıya yakınsar. Bu kısım, Riemann integrali var olduğunda iki integralin eşit olduğunu ispatlar.

::: figure fig:lint-riemann-lebesgue {fig=n6-lint-riemann-lebesgue width=0.95}
$[0, 3]$ üzerinde $f(x) = 1 + \sin(3x)/2 + x/4$ fonksiyonu. Solda: genişliği $\frac14$ olan $12$ sütunlu bir Riemann toplamı, her sütunda $f$'nin o sütundaki en küçük değeriyle. Sağda: yüksekliği $\frac14$ olan dilimlerle bir Lebesgue toplamı. Her dilimin altındaki küme, $f$'nin dilimin üst kenarının üstünde kaldığı kümedir. Bu yüzden dilimler grafiğin altında kalır ve bu kümelerin bazıları iki aralığın birleşimidir.
:::

## Riemann integrallenebilir fonksiyonlar

::: theorem thm:lint-riemann (Riemann integrallenebilir fonksiyonlar)
$f : [a, b] \to \mathbb{R}$ Riemann integrallenebilir olsun. O zaman $f$ Lebesgue ölçülebilirdir, $[a, b]$ üzerinde Lebesgue ölçüsüne göre integrallenebilirdir ve
$$ \int_{[a, b]} f \, dm = \int_a^b f(x) \, dx . $$
:::

::: proof
Riemann integrallenebilir bir fonksiyon sınırlıdır, bu yüzden bir $c$ sabiti için $f + c \ge 0$ olur. Sabitin integrali iki anlamda da aynıdır, bu yüzden @thm:lint-linear gereğince $f \ge 0$ alabiliriz. $P_n$, $[a, b]$ aralığını $2^n$ eşit parçaya bölsün. $s_n$, her açık parçada $f$'nin infimumuna, $P_n$'nin noktalarında ise $f$'ye eşit olsun. N3'teki @thm:leb-riemann-agree ispatında olduğu gibi $s_n$ basamak fonksiyonlarıdır, $0 \le s_1 \le s_2 \le \dots \le f$ olur ve $\int_a^b s_n = L(f, P_n) \to \int_a^b f$ olur. Bir basamak fonksiyonu basittir ve $m$'ye göre integrali onun Riemann integralidir.

$f$'nin sürekli olduğu ve hiçbir $P_n$ içinde bulunmayan her noktada $s_n(x) \to f(x)$ olur. Lebesgue ölçütü (@thm:leb-criterion) gereğince süreksizlik noktaları sıfır ölçülü bir küme oluşturur ve bütün $P_n$'lerin noktaları sayılabilirdir. Böylece $s_n \to f$ yakınsaması sıfır ölçülü bir $N$ kümesi dışında geçerlidir. Lebesgue ölçüsü tam olduğundan @prop:mfn-ae-change gereğince $f$ Lebesgue ölçülebilirdir. $s_n \mathbf{1}_{N^c}$ basit fonksiyonları her noktada $f \mathbf{1}_{N^c}$'ye artarak yakınsar. @thm:lint-simple-increasing ve @prop:lint-zero-ae gereğince şunu buluruz:
$$ \int f \, dm = \int f \mathbf{1}_{N^c} \, dm = \lim_n \int s_n \mathbf{1}_{N^c} \, dm = \lim_n L(f, P_n) = \int_a^b f(x) \, dx . $$
:::

Bu yüzden $[a, b]$ üzerinde Lebesgue ölçüsüyle alınan integral için $\int_a^b f(x) \, dx$ gösterimini koruruz. Noktaların ölçüsü $0$'dır, bu yüzden $[a, b]$, $(a, b)$ ve $[a, b)$ üzerindeki integraller eşittir.

N3'ün integrali de bununla aynıdır. @def:leb-upper-function içindeki bir $u$ üst fonksiyonu, integralleri sınırlı olan $\varphi_n \uparrow u$ basamak fonksiyonlarının hemen her yerdeki limitidir. $\varphi_n - \varphi_1 \ge 0$ basit fonksiyonları hemen her yerde $u - \varphi_1$'e artarak yakınsar. Yukarıdaki ispatta olduğu gibi @thm:lint-simple-increasing, $\int (u - \varphi_1) \, dm = \lim \int_a^b (\varphi_n - \varphi_1)$ eşitliğini verir ve bu sonludur. Böylece $u$ integrallenebilirdir ve $\int u \, dm$ N3'ün integralidir. N3'ün Lebesgue integrallenebilir bir fonksiyonu, hemen her yerde iki üst fonksiyonun farkıdır (@def:leb-integrable), bu yüzden iki integrali de aynıdır.

## Has olmayan integraller

Has olmayan bir integral, $b \to \infty$ iken $[a, b]$ üzerindeki integrallerin limitidir. Negatif olmayan bir fonksiyon için $[a, \infty)$ üzerindeki Lebesgue integrali bu limittir.

::: theorem thm:lint-improper (Has olmayan integraller)
$f : [a, \infty) \to \mathbb{R}$ her $[a, b]$ üzerinde Riemann integrallenebilir olsun. O zaman ancak ve ancak $\int_a^\infty |f(x)| \, dx$ yakınsaksa $f$, $[a, \infty)$ üzerinde Lebesgue ölçüsüne göre integrallenebilirdir. Bu durumda
$$ \int_{[a, \infty)} f \, dm = \int_a^\infty f(x) \, dx = \lim_{b \to \infty} \int_a^b f(x) \, dx . $$
$f$'nin sınırlı olmadığı bir uçta da aynısı geçerlidir. Örneğin $(0, 1]$ üzerindeki $f$ için $\int_0^1$ integrali böyledir.
:::

::: proof
@thm:lint-riemann gereğince $f$ her $[a, n]$ üzerinde ölçülebilirdir, bu yüzden bunların birleşimi olan $[a, \infty)$ üzerinde de ölçülebilirdir. Önce $g \ge 0$, $[a, \infty)$ üzerinde ölçülebilir olsun. $\int g \, dm = \lim_{b \to \infty} \int g \mathbf{1}_{[a, b]} \, dm$ olduğunu gösteririz. Sağ taraf en çok sol taraf kadardır ve $b$'nin artan bir fonksiyonunun limitidir. $\varphi \le g$ basit olsun. @sec:lint-simple içindeki $\nu(E) = \int \varphi \mathbf{1}_E \, dm$ ölçüsü süreklidir, bu yüzden $b$ tam sayılar boyunca $\infty$'a giderken $\int \varphi \mathbf{1}_{[a, b]} \, dm \to \int \varphi \, dm$ olur. Her terim en çok $\int g \mathbf{1}_{[a, b]} \, dm$ kadardır. Böylece $\int \varphi \, dm$ en çok sağ taraf kadardır ve supremumları olan $\int g \, dm$ de öyledir.

Bunu $g = |f|$ için uygulayın ve her $[a, b]$ üzerinde @thm:lint-riemann kullanın: $\int |f| \, dm = \lim_b \int_a^b |f(x)| \, dx$. Bu, ancak ve ancak $|f|$'nin has olmayan integrali yakınsaksa sonludur. Bu durumda aynı adımı $f^+$ ve $f^-$ için uygulayın ve çıkarın. $f^+ = \max(f, 0)$ fonksiyonu $f$'nin sürekli olduğu her yerde süreklidir, bu yüzden @thm:leb-criterion gereğince her $[a, b]$ üzerinde Riemann integrallenebilirdir, $f^-$ de öyledir. $f$'nin sınırlı olmadığı bir uç için durum aynıdır, yalnızca $[a, b]$ yerine $[c, 1]$ ve $c \to 0^+$ alınır.
:::

Demek ki Lebesgue integrali yalnızca mutlak yakınsayan has olmayan integralleri görür. Diğerleri, sonraki örneğin gösterdiği gibi kaybolur. @fig:lint-sinc içindeki resim bu örneği çizer.

::: figure fig:lint-sinc {fig=n6-lint-sinc width=0.9}
$(0, 4\pi]$ üzerinde $\sin x / x$ fonksiyonu ve kesikli çizgiyle $|\sin x| / x$. $\sin x / x$ fonksiyonunun tümsekleri işaret değiştirerek küçülür, bu yüzden has olmayan integral yakınsar. $|\sin x| / x$ fonksiyonunun bütün tümsekleri eksenin üstündedir. $[(n - 1)\pi, n\pi]$ üzerindeki tümseğin alanı en az $2/(n\pi)$'dir ve bu sayıların toplamı sonsuzdur.
:::

::: proposition prop:lint-sinc (sin x / x fonksiyonu)
$\int_0^\infty \frac{\sin x}{x} \, dx$ has olmayan Riemann integrali yakınsar, ama $\frac{\sin x}{x}$ fonksiyonu $(0, \infty)$ üzerinde Lebesgue ölçüsüne göre integrallenebilir değildir.
:::

::: proof
N1, has olmayan integralin yakınsadığını gösterir (@exr:tech-sin-over-x). $[(n - 1)\pi, n\pi]$ üzerinde $x \le n\pi$ olur, bu yüzden
$$ \int_{(n - 1)\pi}^{n\pi} \frac{|\sin x|}{x} \, dx \ge \frac{1}{n\pi} \int_{(n - 1)\pi}^{n\pi} |\sin x| \, dx = \frac{2}{n\pi} . $$
Böylece $\int_0^{N\pi} \frac{|\sin x|}{x} \, dx \ge \frac{2}{\pi} \sum_{n=1}^N \frac1n \to \infty$ olur ve @thm:lint-improper, $\frac{\sin x}{x}$ fonksiyonunun integrallenebilir olmadığını gösterir.
:::

$\int (\sin x / x)^+ \, dm$ ve $\int (\sin x / x)^- \, dm$ integrallerinin ikisi de $\infty$'dur. Bu yüzden $\sin x / x$ fonksiyonunun $(0, \infty)$ üzerindeki Lebesgue integrali yoktur, has olmayan integralin değeri $\pi/2$ olsa da. Bu, fonksiyonların toplamının integralinin her zaman integrallerinin toplamı olduğu ve yeniden düzenlemenin değeri değiştirmediği bir teorinin bedelidir.

## Bilgisayarda Lebesgue toplamları

::: algorithm alg:lint-level-sum (Bir Lebesgue toplamı ve bir Riemann toplamı)
1. girdi: $[0, 1]$ üzerinde bir $f$, $2^{-n}$ dilim yüksekliği ve orta noktaları $x_i$ olan $M$ eşit hücre
2. her $i$ için $k = \lfloor 2^n f(x_i) \rfloor$ diliminin ölçüsüne $1/M$ ekleyin
3. Lebesgue toplamı $\sum_k k \, 2^{-n} \cdot (\text{şu dilimin ölçüsü: } k)$ değerini ve Riemann toplamı $\frac1M \sum_i f(x_i)$ değerini döndürün
:::

Adım 2'deki dilimlerin ölçüleri ızgara üzerinde tahmin edilir. Bu yüzden Lebesgue toplamı, $f$'yi dilimlerin ızgarasına aşağı yuvarlayan $2^{-n} \lfloor 2^n f \rfloor$ basit fonksiyonunun integralidir. Ölçü her orta noktaya $1/M$ ağırlık verir. Adım 2 ve 3 şöyledir:

```go file=examples/N6/integral/integral.go region=levels
h := math.Ldexp(1, -n) // the height 2^-n of a slab
count := map[int]int{} // slab k = [k h, (k + 1) h) -> number of cells
for i := 0; i < m; i++ {
    x := (float64(i) + 0.5) / float64(m)
    count[int(math.Floor(f(x)/h))]++
}
sum := 0.0
for k, c := range count {
    sum += float64(k) * h * float64(c) / float64(m)
}
return sum
```

Testlerde $f(x) = x \sin(1/x)$ kullanılır. Bu fonksiyonun $[0, 1]$ üzerindeki kesin integrali $\frac12 \sin 1 + \frac12 (\cos 1 - \frac{\pi}{2} + \operatorname{Si}(1)) \approx 0.37853$'tür, burada $\operatorname{Si}(1) = \int_0^1 \frac{\sin t}{t} \, dt$. $M = 2^{20}$ için Riemann toplamının bu değerden uzaklığı $10^{-5}$'ten azdır ve her $n$ için Lebesgue toplamı Riemann toplamının $2^{-n}$'den az altındadır. @exr:lint-level-compute alıştırması hataları sorar.

::: check chk:lint-riemann
1. $\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ Riemann integrallenebilir mi? Lebesgue integrallenebilir mi ve integrali kaçtır?
2. $\int_1^\infty \frac{\cos x}{x^2} \, dx$ bir Lebesgue integrali olarak var mıdır?
3. @alg:lint-level-sum algoritmasının Lebesgue toplamı, aynı ızgara üzerinde neden Riemann toplamının altında kalır?
:::
