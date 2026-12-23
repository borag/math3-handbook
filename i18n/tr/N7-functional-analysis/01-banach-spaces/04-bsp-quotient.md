---
title: Bölüm uzayları ve tümleyenler
source: content/N7-functional-analysis/01-banach-spaces/04-bsp-quotient.md
source_hash: "d5a0b913"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lVert (a, b) \rVert_\infty = \max(|a|, |b|)$ normuyla verilen düzlemde $M$, $(1, 1)$ noktasından geçen doğru olsun. $\mathbb{R}^2 / M$ [[quotient-space|bölüm uzayı]] içindeki sınıflar, $M$'ye paralel $a - b = c$ doğrularıdır. Böyle bir doğrunun uzunluğu nedir? Doğal bir cevap, doğrunun $M$'ye uzaklığıdır. $(a, b)$ noktasından $(t, t)$ noktasına uzaklık $\max(|a - t|, |b - t|)$'dir ve bu uzaklık en küçük değerini $t = (a + b)/2$ için alır, değeri $|a - b|/2$ olur. Böylece $a - b = c$ doğrusunun uzunluğu $|c|/2$ olur. @fig:bsp-quotient içindeki resim bu doğruları gösteriyor. $(2, 0)$ noktasının sınıfı $a - b = 2$ doğrusudur ve uzunluğu $1$'dir. Bu doğrunun $0$'a en yakın noktası, yani normu en küçük olan noktası, $(2, 0) - (1, 1) = (1, -1)$'dir ve bu nokta birim yuvarın bir köşesidir.

::: figure fig:bsp-quotient {fig=n7-bsp-quotient width=0.5}
$(1, 1)$ noktasından geçen $M$ doğrusu ve maksimum normunun birim karesi. $c = \pm 1, \pm 2$ için $a - b = c$ doğruları $\mathbb{R}^2/M$ uzayının sınıflarıdır ve bölüm normları olan $\frac12$ ve $1$ ile işaretlenmiştir. $(2, 0)$ noktasının sınıfı birim kareye $(1, -1)$ köşesinde değer, bu yüzden normu $1$'dir.
:::

## Bölüm normu

::: definition def:bsp-quotient-norm (Bölüm normu)
$M$, $X$ normlu uzayının kapalı bir alt uzayı olsun ve $[x] = x + M$, $x$'in $X/M$ bölüm uzayındaki sınıfı olsun (@def:quo-quotient-space). $[x]$ sınıfının **bölüm normu** (quotient norm) şudur:
$$ \lVert [x] \rVert = \inf_{m \in M} \lVert x - m \rVert , $$
yani $x$'in $M$'ye uzaklığı. Bölüm dönüşümü $\pi \colon X \to X/M$, $\pi x = [x]$ olarak tanımlanır.
:::

::: lean def:bsp-quotient-norm
:::

İnfimum, $x$'in kendi sınıfı içinden seçimine bağlı değildir, çünkü $x + M = x' + M$ ise farkların kümesi aynıdır. Bu bir normdur. $\lambda \ne 0$ için $\lVert \lambda x - m \rVert = |\lambda| \, \lVert x - m/\lambda \rVert$ olur ve $m/\lambda$, $m$ ile birlikte $M$'nin tamamını dolaşır. Üçgen eşitsizliği için $\lVert x + y - (m + m') \rVert \le \lVert x - m \rVert + \lVert y - m' \rVert$ yazılır; önce $m$ üzerinden, sonra $m'$ üzerinden infimumu alın. $\lVert [x] \rVert = 0$ ise $x$, $M$'nin noktalarının limitidir. $M$ kapalı olduğundan $x \in M$ olur ve $[x] = 0$ çıkar. $M$'nin kapalı olmasını gerektiren adım budur. $m = 0$ almak $\lVert \pi x \rVert \le \lVert x \rVert$ verir, yani $\pi$ sınırlıdır ve $\lVert \pi \rVert \le 1$'dir.

::: theorem thm:bsp-quotient-banach (Banach uzaylarının bölüm uzayları)
$X$ bir Banach uzayı ve $M$ kapalı bir alt uzayı olsun. O zaman bölüm normuyla $X/M$ bir Banach uzayıdır.
:::

::: lean thm:bsp-quotient-banach
:::

İspat @thm:nsp-absolute-series testini kullanır. $X/M$ içinde $\sum \lVert \xi_k \rVert$ yakınsak olsun. İnfimumun tanımı gereğince her $\xi_k$ sınıfının $\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$ olan bir $x_k$ elemanı vardır. O zaman $\sum x_k$ serisi $X$ içinde mutlak yakınsaktır, dolayısıyla bir $x$ toplamı vardır. $\pi$ doğrusal ve sınırlı olduğundan $\sum \xi_k = \pi x$ olur. Ayrıntılar için @exr:bsp-quotient-proof alıştırmasına bakın.

::: example ex:bsp-quotient-c01 (Fonksiyonlar, $0$'da sıfır olanlara göre)
$X = C[0, 1]$ içinde $M = \{ f : f(0) = 0 \}$ olsun. $|f(0)| \le \lVert f \rVert_\infty$ olduğundan $M$ kapalıdır. $g \in M$ için $\lVert f - g \rVert_\infty \ge |f(0) - g(0)| = |f(0)|$ olur ve $g = f - f(0)$ için eşitlik sağlanır. Böylece $\lVert [f] \rVert = |f(0)|$ olur ve $[f] \mapsto f(0)$ dönüşümü, $X/M$ uzayından $\mathbb{R}$ üzerine normu koruyan doğrusal bir birebir örten dönüşümdür.
:::

$M$, $0$'dan geçen bir doğru ve $v$, $\mathbb{R}^n$ içinde bir vektör ise $[x]$ sınıfının bölüm normu, $t \mapsto \lVert x - t v \rVert_p$ dışbükey fonksiyonunun en küçük değeridir. $|t| \, \lVert v \rVert > 2 \lVert x \rVert$ ise $\lVert x - t v \rVert > \lVert x \rVert$ olur ve bu, $t = 0$ noktasındaki değerdir. Dolayısıyla en küçük değer, $T = 2 \lVert x \rVert / \lVert v \rVert$ olmak üzere $[-T, T]$ aralığındadır ve altın oran araması onu bulur.

::: algorithm alg:bsp-quotient (Bir doğruya göre bölüm normu)
1. girdi: $\mathbb{R}^n$ içinde $x$, $v \ne 0$ ve $p$; $g(t) = \lVert x - t v \rVert_p$ olsun
2. $T = 2 \lVert x \rVert_p / \lVert v \rVert_p$, $a = -T$, $b = T$ ve $r = (\sqrt5 - 1)/2$ olsun
3. $b - a$ küçük olmadığı sürece:
4. | $c = b - r(b - a)$ ve $d = a + r(b - a)$ olsun
5. | $g(c) \le g(d)$ ise $b = d$ olsun; değilse $a = c$ olsun
6. $g((a + b)/2)$ değerini döndürün
:::

```go file=examples/N7/normspace/normspace.go region=quotient
T := 2 * PNorm(x, p) / PNorm(v, p)
a, b := -T, T
r := (math.Sqrt(5) - 1) / 2
for b-a > 1e-12*(1+T) {
    c, d := b-r*(b-a), a+r*(b-a)
    if g(c) <= g(d) {
        b = d
    } else {
        a = c
    }
}
return g((a + b) / 2)
```

$g$ dışbükey ise $g(c) \le g(d)$ olduğunda en küçük değerin alındığı noktalardan biri $[a, d]$ aralığındadır, bu yüzden her adım böyle bir noktayı aralıkta tutar. Testler, $(2, 0)$ noktasının $(1, 1)$'den geçen doğruya göre sınıfı için, $p = \infty$, $2$ ve $1$ değerlerinde sırasıyla $1$, $\sqrt2$ ve $2$ sonucunu bulur.

## Tümlenmiş alt uzaylar

Doğrusal cebirde her $M$ alt uzayının, $M \cap N = \{0\}$ ve $M + N = X$ olan bir $N$ tümleyeni vardır. Bir Banach uzayında $N$'nin de kapalı olmasını isteriz.

::: definition def:bsp-complemented (Tümlenmiş alt uzay)
$X$ Banach uzayının kapalı bir $M$ alt uzayı, $M \cap N = \{0\}$ ve $M + N = X$ olan kapalı bir $N$ alt uzayı varsa **tümlenmiş** (complemented) alt uzaydır.
:::

::: lean def:bsp-complemented
:::

$P^2 = P$ olan sınırlı doğrusal $P \colon X \to X$ dönüşümü sınırlı bir [[projection-operator|izdüşümdür]]. Görüntü kümesi $M$ ise $M$ tümlenmiştir. Gerçekten, $P$'nin çekirdeği olan $N$ kapalıdır, $x = Px + (x - Px)$ ve $x - Px \in N$ olur, $x \in M \cap N$ ise $x = Px = 0$ çıkar. Kısım 5.6, bunun karşıtını kapalı grafik teoremiyle ispatlar.

$P f = f - f(0)$ dönüşümü, $C[0, 1]$ uzayından @ex:bsp-quotient-c01 örneğindeki $M$ alt uzayı üzerine sınırlı bir izdüşümdür ve çekirdeği sabitlerdir. Aynı biçimde $\mathbf{1} = (1, 1, \ldots)$ olmak üzere $P x = x - (\lim x_n) \mathbf{1}$ dönüşümü $c$ uzayını $c_0$ üzerine izdüşürür. Her iki durumda da $X/M$ uzayının boyutu $1$'dir ve genel örüntü budur.

::: proposition prop:bsp-finite-codim (Sonlu koboyut)
$M$, $X$ Banach uzayının kapalı bir alt uzayı olsun ve $X/M$ uzayının boyutu sonlu bir $n$ sayısı olsun. O zaman $M$ tümlenmiştir.
:::

::: proof
$X/M$ uzayının bir $\xi_1, \dots, \xi_n$ tabanını ve $\pi x_k = \xi_k$ olan $x_k \in X$ noktalarını alın. Her $\xi \in X/M$ elemanını $\xi = \sum_k c_k(\xi) \xi_k$ olarak yazın. $c_k$ koordinat dönüşümleri sonlu boyutlu bir uzayda doğrusaldır, dolayısıyla sınırlıdır (@cor:nsp-finite-dim). Böylece $Q x = \sum_k c_k(\pi x) \, x_k$ sınırlı doğrusal bir dönüşümdür ve $\pi Q x = \pi x$ sağlar. $P = I - Q$ olsun. O zaman $\pi P x = 0$ olur, yani $P x \in M$'dir. $m \in M$ için $\pi m = 0$ olduğundan $Q m = 0$ ve $P m = m$ çıkar. Demek ki $P$, görüntü kümesi $M$ olan sınırlı bir izdüşümdür.
:::

::: lean prop:bsp-finite-codim
:::

::: example ex:bsp-codim-two (İki uçta sıfır olan fonksiyonlar)
$X = C[0, 1]$ içinde $M = \{ f : f(0) = f(1) = 0 \}$ olsun. $f \mapsto (f(0), f(1))$ dönüşümü $X$'ten $\mathbb{R}^2$ üzerine doğrusaldır ve çekirdeği $M$'dir, dolayısıyla $X/M$ uzayının boyutu $2$'dir. Yukarıdaki ispat, $x_1(t) = 1 - t$ ve $x_2(t) = t$ ile $Q f(t) = f(0) (1 - t) + f(1) t$ dönüşümünü verir. Bu, $f$'nin grafiğinin uç noktalarından geçen doğrudur. İspat ayrıca $M$ üzerine $P f = f - Q f$ izdüşümünü verir. Her $Q f(t)$ değeri $f(0)$ ile $f(1)$ arasındadır, dolayısıyla şu olur:
$$ \lVert Q f \rVert_\infty = \max(|f(0)|, |f(1)|) \le \lVert f \rVert_\infty , \qquad \lVert P \rVert \le 2 . $$
@ex:bsp-quadratics örneğindeki $q(x) = 1 - 8x(1 - x)$ için $Q q = 1$ ve $P q(\frac12) = -2$ olur, oysa $\lVert q \rVert_\infty = 1$'dir. Demek ki $\lVert P \rVert = 2$'dir. Her $g \in M$ için $\lVert f - g \rVert_\infty \ge |f(0)|$ ve $\lVert f - g \rVert_\infty \ge |f(1)|$ olur, $g = P f$ ise $f - g = Q f$ verir. Böylece bölüm normu $\lVert [f] \rVert = \max(|f(0)|, |f(1)|)$ olur.
:::

Bölüm 4, sonlu boyutlu bir alt uzayın da tümlenmiş olduğunu ispatlar. Her kapalı alt uzay tümlenmiş değildir: Kısım 5.6, $c_0$ uzayının $\ell^\infty$ içinde tümlenmiş olmadığını söyleyen Phillips teoremini verir.

::: check chk:bsp-quotient
1. $\lVert \cdot \rVert_1$ normuyla verilen düzlemde, $(2, 0)$ noktasının $(1, 1)$'den geçen doğruya göre sınıfının normunu bulun.
2. $P x = x - (\lim x_n) \mathbf{1}$ dönüşümünün $c$ üzerinde $\lVert P \rVert = 2$ olduğunu gösterin.
3. @def:bsp-quotient-norm içinde $M$ neden kapalı olmalıdır?
:::
