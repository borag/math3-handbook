---
title: "Yansıma ilkesi"
source: content/P4-stochastic-processes/12-continuous-martingales/06-ctm-reflection.md
source_hash: "f586d414"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $d = 1$'dir. $\tau$ bir durma zamanı olsun. Yolu $\tau$'ya kadar izleyin ve kalanını $B_\tau$ düzeyinde yansıtın (@fig:ctm-reflection). $\tau$'dan sonraki hareket simetriktir ve geçmişe bağlı değildir, dolayısıyla yeni yolun dağılımı aynıdır. D1 bunu bir yürüyüşün yolları için (@thm:reflection-principle), P3 ise bir rastgele yürüyüş için (@thm:brown-walk-reflection) yapar.

::: theorem thm:ctm-reflection (Brown hareketi için yansıma ilkesi) {lean="none: the proof rests on the strong Markov property of Brownian motion, which is not in Lean yet"}
$\tau$, $(\mathcal{F}_{t+})$ için bir durma zamanı olsun. O zaman yansıtılmış süreç
$$ \widetilde{B}_t = \begin{cases} B_t & \text{eğer } t \le \tau , \\ 2 B_\tau - B_t & \text{eğer } t > \tau \end{cases} $$ {#eq:ctm-reflected}
bir Brown hareketidir. Buna **Brown hareketi için yansıma ilkesi** (reflection principle for Brownian motion) denir.
:::

::: proof
Önce hemen hemen kesin olarak $\tau < \infty$ olsun. $Y_t = B_{\tau \wedge t}$ ve $W_t = B_{\tau + t} - B_\tau$ olsun. O zaman şunlar geçerlidir:
$$ B_t = Y_t + W_{\max(t - \tau, 0)} , \qquad \widetilde{B}_t = Y_t - W_{\max(t - \tau, 0)} . $$
$\tau$ zamanı ve bütün $Y_t$'ler $\mathcal{F}_{\tau+}$-ölçülebilirdir. @thm:ctm-strong-markov gereğince $W$, $(\tau, Y)$'den bağımsız bir Brown hareketidir ve $-W$ de öyledir (@thm:brown-invariance). Demek ki $(\tau, Y, W)$ ile $(\tau, Y, -W)$'nin dağılımı aynıdır. $W_{\max(t - \tau, 0)}$ değeri $W_{\lceil n \max(t - \tau, 0) \rceil / n}$'nin limitidir, dolayısıyla $\tau$'nun ve sayılabilir çoklukta $W_r$'nin ölçülebilir bir fonksiyonudur. Demek ki $B$ ve $\widetilde{B}$, bu iki üçlünün aynı ölçülebilir dönüşüm altındaki görüntüleridir ve sonlu boyutlu dağılımları aynıdır. $\widetilde{B}$'nin yolları süreklidir.

Genel bir $\tau$ için $T > 0$ olsun ve bu sonucu $\tau \wedge T$ için kullanın. $\tau \wedge T$'de yansıtılan yol, $[0, T]$ üzerinde $\widetilde{B}$ ile çakışır. Demek ki $\widetilde{B}$'nin her $[0, T]$ üzerindeki sonlu boyutlu dağılımları $B$'ninkilerdir.
:::

::: figure fig:ctm-reflection {fig=p4-ctm-reflection width=1.0}
$32$ numpy tohumuyla simüle edilmiş bir yol ve onun, $a = 1$ düzeyindeki ilk $T_a$ zamanından sonraki yansıması. Yol $a$'nın altındaki $x = B_t$'de, yansıtılmış yol $a$'nın üstündeki $2a - x$'te biter.
:::

## Maksimum

$M_t = \max_{s \le t} B_s$ ve $T_a = \inf\{t \ge 0 : B_t = a\}$ olsun. $a \ge 0$ için $\{M_t \ge a\}$ ve $\{T_a \le t\}$ olayları eşittir.

::: corollary cor:ctm-maximum (Maksimum ve son değer) {lean="none: the proof rests on the reflection principle for Brownian motion, which is not in Lean yet"}
$t > 0$ olsun.

1. $a \ge 0$ ve $x \le a$ için $\mathbb{P}(M_t \ge a, \, B_t \le x) = \mathbb{P}(B_t \ge 2a - x)$ olur.
2. $a \ge 0$ için $\mathbb{P}(M_t \ge a) = 2 \, \mathbb{P}(B_t \ge a) = \mathbb{P}(\lvert B_t \rvert \ge a)$ olur.
3. $(M_t, B_t)$ çiftinin bir yoğunluğu vardır. Bu yoğunluk $m \ge 0$ ve $x \le m$ olan kümenin dışında $0$'dır, bu küme üzerinde ise şudur:
$$ h(m, x) = \frac{2 (2m - x)}{\sqrt{2 \pi t^3}} \, e^{-(2m - x)^2 / (2t)} . $$ {#eq:ctm-joint-density}
:::

::: proof
1. $\widetilde{B}$, $\tau = T_a$'da yansıtılmış olsun. $T_a \le t$ ise $\widetilde{B}_t = 2a - B_t$'dir. $T_a > t$ ise $\widetilde{B}_t = B_t < a \le 2a - x$'tir. Demek ki soldaki olay $\{\widetilde{B}_t \ge 2a - x\}$'tir ve olasılığını @thm:ctm-reflection verir.
2. $B_t > a$ ise $M_t \ge a$'dır. Demek ki $\mathbb{P}(M_t \ge a) = \mathbb{P}(M_t \ge a, B_t \le a) + \mathbb{P}(B_t > a)$ olur ve $x = a$ ile 1. madde $2 \, \mathbb{P}(B_t \ge a)$ verir.
3. $\phi_t$, $B_t$'nin yoğunluğu olsun. O zaman $h(m, x) = -2 \phi_t'(2m - x)$'tir. $m \ge a$ üzerinden, sonra $x' \le x$ üzerinden integral alın: $x \le a$ için sonuç $\int_{-\infty}^x \phi_t(2a - x') \, dx' = \mathbb{P}(B_t \ge 2a - x)$'tir. Demek ki $(M_t, B_t)$'nin dağılımı ile yoğunluğu $h$ olan ölçü, $0 \le a$ ve $x \le a$ olmak üzere $[a, \infty) \times (-\infty, x]$ kümeleri üzerinde çakışır. Bu kümeler, $\{m > 0, \, x < m\}$'nin Borel kümelerini üreten bir π-sistemi oluşturur ve bunların sayılabilir çokluktaki bazıları bu kümeyi örter. $h$'nin bu küme üzerindeki integrali $\int_0^\infty 2 \phi_t(m) \, dm = 1$'dir, dolayısıyla düzlemin geri kalanına hiçbir şey kalmaz.
:::

2\. madde, P3'ün ispatsız verdiği @prop:brown-maximum önermesidir. Özel olarak $\Phi$, $N(0, 1)$'in dağılım fonksiyonu olmak üzere $\mathbb{P}(M_1 > 1) = 2 (1 - \Phi(1)) = 0.3173$'tür. @fig:ctm-maximum, 2. maddeyi bir simülasyonla karşılaştırır.

::: figure fig:ctm-maximum {fig=p4-ctm-maximum width=1.0 panels=2}
$5$ numpy tohumuyla simüle edilmiş, $100$ adımlı $20000$ yolda $M_1$ maksimumu, $\lvert B_1 \rvert$'in yoğunluğuna karşı. (a) Izgara anları üzerinden maksimum. Fazla sayıda küçük değer vardır. (b) Her adımda iki ızgara anı arasındaki maksimum, @ex:ctm-bridge ile, kesin dağılımından çekilir.
:::

::: example ex:ctm-bridge (İki ızgara anı arasındaki maksimum)
$h(m, x)$'i $B_t$'nin $x$'teki yoğunluğuna bölün ve $m \ge a$ üzerinden integral alın. $a \ge \max(0, x)$ için şu elde edilir:
$$ \mathbb{P}(M_t \ge a \mid B_t = x) = e^{-((2a - x)^2 - x^2)/(2t)} = e^{-2a(a - x)/t} . $$ {#eq:ctm-bridge}
$t = 1$ için yolun koşullu dağılımı, $X$ bir [[brownian-bridge|Brown köprüsü]] olmak üzere, $(X_s + sx)_{0 \le s \le 1}$'in dağılımıdır (@prop:gpr-bridge). Bu yolun $a$'ya ulaşma olasılığı $x$ ile artar, dolayısıyla formül her $x < a$ için geçerlidir. $x = 0$ için köprünün maksimumu $e^{-2a^2}$ olasılıkla en az $a$'dır.

Demek ki $h$ süresinde $x$'ten $y$'ye giden bir yol, ikisi de $a$'nın altındayken, $a$'ya $e^{-2(a - x)(a - y)/h}$ olasılıkla ulaşır. Bir sürüklenme hiçbir şeyi değiştirmez: $X_s = B_s + \mu s$ için, $s \le h$ iken, $X_s - \frac sh X_h = B_s - \frac sh B_h$ olur ve bu süreç $B_h$'den bağımsızdır. Demek ki $X_h = y$ son değeri verildiğinde yolun dağılımında $\mu$ bulunmaz. Izgara anlarındaki değerler verilmişse, ızgara anları arasındaki değerler adımdan adıma bağımsızdır. Demek ki bu adımı ekleyen bir program, $\{T_a \le kh\}$ olayını her $h$ için kesin olasılığıyla bulur.
:::

::: algorithm alg:ctm-passage (Bir ızgara üzerinde ilk geçiş)
```go file=examples/P4/ctmart/ctmart.go region=passage
// Passage returns the first k <= n for which a Brownian path reaches the
// level a > 0 in the step from (k-1)h to kh, and 0 if there is none. With
// bridge = false it looks only at the times of the grid.
func Passage(rng *rand.Rand, a, h float64, n int, bridge bool) int {
    x := 0.0
    for k := 1; k <= n; k++ {
        y := x + math.Sqrt(h)*rng.NormFloat64()
        if y >= a || bridge && Crosses(rng, x, y, a, h) {
            return k
        }
        x = y
    }
    return 0
}
```
:::

::: lean alg:ctm-passage
:::

$10^5$ yol ve $3$ tohumuyla, $M_1 \ge 1$ olanların oranı $50$ adım için $0.3163$'tür. Köprü adımı olmadan $0.2821$'dir. Yalnız bir adım için köprü adımıyla $0.3157$, köprü adımı olmadan $0.1598$'dir.

## Geçiş zamanları

::: proposition prop:ctm-first-passage (Geçiş zamanları) {lean="none: the proof rests on the joint law of the maximum and the final value, which is not in Lean yet"}
1. $a > 0$ için $T_a$ zamanı hemen hemen kesin olarak sonludur ve dağılımı $a^2 / B_1^2$'nin dağılımıdır. Yoğunluğu $t > 0$ için $\frac{a}{\sqrt{2 \pi t^3}} \, e^{-a^2/(2t)}$'dir ve $\mathbb{E}[T_a] = \infty$'dur.
2. $a \ge 0$ ve $\lambda \ge 0$ için $\mathbb{E}[e^{-\lambda T_a}] = e^{-a \sqrt{2 \lambda}}$ olur.
3. $(T_a)_{a \ge 0}$ sürecinin artımları bağımsızdır, $a < b$ için $T_b - T_a$'nın dağılımı $T_{b-a}$'nın dağılımıdır ve yolları artan ve soldan süreklidir. $T_{a+} = \inf\{t : B_t > a\}$ süreci onun, bir [[levy-process|Lévy süreci]] olan bir modifikasyonudur.
:::

::: proof
1. @cor:ctm-maximum ve ölçekleme gereğince $\mathbb{P}(T_a \le t) = \mathbb{P}(\lvert B_t \rvert \ge a) = \mathbb{P}(a^2 / B_1^2 \le t)$ olur. Bu, $t \to \infty$ iken $1$'e yakınsar. Yoğunluk, $2 \big(1 - \Phi(a/\sqrt t)\big)$ ifadesinin türevidir. Büyük $t$ için yoğunluğun $t$ katı $a / \sqrt{2 \pi t}$'ye yakındır, dolayısıyla ortalama sonsuzdur.
2. $\theta = \sqrt{2 \lambda}$ için $e^{\theta B_t - \lambda t}$ martingali $t \le T_a$ iken en çok $e^{\theta a}$'dır. @cor:ctm-unbounded gereğince $1 = \mathbb{E}[e^{\theta a - \lambda T_a}]$ olur.
3. $a < b$ için $T_b - T_a$ farkı, $W_t = B_{T_a + t} - a$'nın $b - a$ olduğu ilk zamandır. @thm:ctm-strong-markov gereğince dağılımı $T_{b-a}$'nın dağılımıdır ve $\mathcal{F}_{T_a+}$'dan bağımsızdır. $c \le a$ olan bütün $T_c$'ler $\mathcal{F}_{T_a+}$-ölçülebilirdir. Demek ki ardışık aralıklar üzerindeki artımlar bağımsızdır. $a_n \uparrow a$ ise $T_{a_n}$ artarak, $B_S = \lim_n a_n = a$ olan bir $S \le T_a$ zamanına yakınsar, dolayısıyla $S = T_a$'dır. Son iddia için: hemen hemen kesin olarak bütün $T_b$'ler sonludur. $B_t > a$ ise $a$'ya yakın her $b > a$ için $T_b \le t$'dir ve her $b > a$ için $T_b \ge T_{a+}$'dır. Demek ki $T_{a+} = \lim_{b \downarrow a} T_b$ olur. Bu limit $a$'ya göre artan ve sağdan süreklidir ve soldan limitleri vardır. $T_{a+} - T_a$ artımının dağılımı $\lim_n T_{1/n}$'nin dağılımıdır; bu limit $0$'dır, çünkü $T_{1/n}$'nin dağılımı $n^{-2} T_1$'in dağılımıdır. Demek ki her bir $a$ için hemen hemen kesin olarak $T_{a+} = T_a$ olur ve artımların dağılımları aktarılır.
:::

Geçiş zamanlarının kuyruğu kalındır. $T_1$'in ortancası $2.198$'dir, ama $\mathbb{P}(T_1 > 100) = 0.0797$'dir (@fig:ctm-passage). $a \mapsto T_a$ yolu, $B$ yolunun bir süre, $a$ olan maksimumunda ya da onun altında kaldığı her $a$ düzeyinde sıçrar.

::: figure fig:ctm-passage {fig=p4-ctm-passage width=1.0 panels=2}
(a) $T_1$'in yoğunluğu, ortancasıyla birlikte. (b) Logaritmik ölçeklerde $\mathbb{P}(T_1 > t)$ olasılığı ve onun asimptotik olduğu $\sqrt{2/(\pi t)}$ doğrusu. Noktalar, @alg:ctm-passage algoritmasının köprü adımıyla, $40$ anına kadar, $4$ numpy tohumuyla simüle edilmiş $20000$ yoldan gelir.
:::

::: example ex:ctm-round-trips (İki düzey arasında gidiş gelişler)
$R_1$, $T_1$'den sonra $0$'daki ilk zaman, $R_2$, $1$'e sonraki ziyaretten sonra $0$'daki ilk zaman olsun ve böyle sürsün. Güçlü Markov özelliği gereğince bir gidiş geliş, $1$ uzaklığı üzerinden iki bağımsız geçişten oluşur ve ardışık gidiş gelişler bağımsızdır. Demek ki $R_n$'nin dağılımı $T_{2n}$'nin dağılımıdır. $K_t$, $t$ anına kadar tamamlanmış gidiş gelişlerin sayısı olsun. O zaman $n \ge 1$ için şu geçerlidir:
$$ \mathbb{P}(K_t \ge n) = \mathbb{P}(R_n \le t) = \mathbb{P}(T_{2n} \le t) = \mathbb{P}(\lvert B_t \rvert \ge 2n) . $$
Demek ki $K_t$'nin dağılımı $\big\lfloor \tfrac12 \lvert B_t \rvert \big\rfloor$'nin dağılımıdır. Gidiş gelişlerin sayısı $t$ gibi değil $\sqrt t$ gibi büyür, çünkü gidiş gelişlerin sonlu bir ortalama süresi yoktur. $t = 100$ için $K_t$'nin ortalaması $3.5027$'dir ve $0.1585$ olasılıkla tamamlanmış hiçbir gidiş geliş yoktur.
:::

## Son sıfır

::: proposition prop:ctm-arcsine-last-zero (Son sıfır için arksinüs yasası) {lean="none: the proof rests on the joint law of the maximum and the final value, which is not in Lean yet"}
$g = \sup\{t \le 1 : B_t = 0\}$ olsun. $0 \le s \le 1$ için şu geçerlidir:
$$ \mathbb{P}(g \le s) = \frac2\pi \arcsin \sqrt s . $$ {#eq:ctm-arcsine}
Dağılım fonksiyonu bu olan dağılıma **arksinüs yasası** (arcsine law) denir. Yoğunluğu $(0, 1)$ üzerinde $\frac{1}{\pi \sqrt{s (1 - s)}}$, ortalaması $\frac12$ ve varyansı $\frac18$'dir.
:::

::: proof
$0 < s < 1$ olsun ve $W_u = B_{s + u} - B_s$ olsun; bu, $B_s$'den bağımsızdır. O zaman ancak ve ancak $W$, $1 - s$ anına kadar $-B_s$'ye ulaşmazsa $g < s$ olur. Simetri ve @cor:ctm-maximum gereğince $W$'nin bu ana kadar $-x$ düzeyine ulaşma olasılığı $\mathbb{P}(\lvert W_{1 - s} \rvert \ge \lvert x \rvert)$'tir. Fubini teoremi gereğince, bağımsız $Z, Z' \sim N(0, 1)$ ile, şu elde edilir:
$$ \mathbb{P}(g < s) = \mathbb{P}\big(\sqrt{1 - s} \, \lvert Z' \rvert < \sqrt s \, \lvert Z \rvert\big) = \frac2\pi \arctan \sqrt{\frac{s}{1 - s}} = \frac2\pi \arcsin \sqrt s , $$
çünkü $(Z, Z')$'nün yönü düzgün dağılımlıdır. Bu, $s$'ye göre süreklidir, dolayısıyla $\mathbb{P}(g \le s)$ aynı değeri alır. Yoğunluk $\frac12$'ye göre simetriktir ve bu, ortalamayı verir. $s = \sin^2 \alpha$ dönüşümü $\mathbb{E}[g^2] = \frac2\pi \int_0^{\pi/2} \sin^4 \alpha \, d\alpha = \frac38$ verir, dolayısıyla varyans $\frac38 - \frac14$'tür.
:::

Yoğunluk iki uçta en büyüktür (@fig:ctm-arcsine). Hilesiz paralarla oynanan bir oyunda son beraberliğin başlangıca ya da sona yakın olması olasıdır.

::: figure fig:ctm-arcsine {fig=p4-ctm-arcsine width=1.0 panels=2}
(a) $27$ numpy tohumuyla simüle edilmiş beş yol, her biri $1$'den önceki son sıfırıyla birlikte. (b) $100$ adımla ve köprü adımıyla simüle edilmiş $20000$ yolda son sıfır, $20$ sınıfta, arksinüs yoğunluğuna karşı.
:::

::: algorithm alg:ctm-last-zero (Son sıfır)
Aynı işaretli iki değer arasında yolun, @ex:ctm-bridge örneğindeki olasılıkla bir sıfırı vardır. Demek ki son sıfırı içeren adımın dağılımı kesindir.

```go file=examples/P4/ctmart/ctmart.go region=last
// LastZero cuts [0, 1] into n steps and returns the number k of the last step,
// from (k-1)/n to k/n, in which a Brownian path has a zero.
func LastZero(rng *rand.Rand, n int) (last int) {
    h := 1 / float64(n)
    x := 0.0
    for k := 1; k <= n; k++ {
        y := x + math.Sqrt(h)*rng.NormFloat64()
        if x*y <= 0 || Crosses(rng, -math.Abs(x), -math.Abs(y), 0, h) {
            last = k
        }
        x = y
    }
    return last
}
```
:::

::: lean alg:ctm-last-zero
:::

::: check chk:ctm-reflection
1. $\mathbb{P}(M_1 \ge 1, B_1 \le 0)$ olasılığını hesaplayın.
2. Sabit tutulan $t$ için $M_t$ ile $\lvert B_t \rvert$'nin dağılımı aynıdır. $(M_t)$ ve $(\lvert B_t \rvert)$ süreçlerinin dağılımı aynı mıdır?
3. $\mathbb{P}(g \le \frac14)$ ve $\mathbb{P}(\frac14 < g \le \frac34)$ olasılıklarını hesaplayın.
:::
