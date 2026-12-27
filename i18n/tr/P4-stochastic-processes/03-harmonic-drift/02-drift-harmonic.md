---
title: "Bir zincirin harmonik fonksiyonları"
source: content/P4-stochastic-processes/03-harmonic-drift/02-drift-harmonic.md
source_hash: "83b56bcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm boyunca $P$, sayılabilir bir $S$ kümesi üzerinde bir geçiş matrisidir; $\mathbb{P}_x$ dağılımları ve $\tau_A$ ulaşma zamanları @sec:cmc-hitting kısmındaki gibidir. $S$ üzerinde bir $f$ fonksiyonu için $Pf(x) = \sum_y P(x, y) f(y)$ yazarız; bu, $f$'nin $x$'ten bir adım sonraki ortalamasıdır.

::: definition def:drift-harmonic (Bir zincirin harmonik fonksiyonu)
$D \subseteq S$ olsun. Her $x \in D$ için $\sum_y P(x, y) |f(y)| < \infty$ ve $Pf(x) = f(x)$ ise $f : S \to \mathbb{R}$ fonksiyonu $D$ üzerinde harmoniktir. $D = S$ ise $f$'ye, matrisi $P$ olan **zincirin harmonik fonksiyonu** (harmonic function of a chain) denir.
:::

::: lean def:drift-harmonic
:::

$\mathbb{Z}^d$ üzerindeki basit rastgele yürüyüş için koşul, $f(x)$'in, $f$'nin $x$'in $2d$ komşusundaki değerlerinin ortalaması olduğunu söyler. $\mathbb{R}^d$'nin açık bir kümesi üzerinde bir [[harmonic-function|harmonik fonksiyon]], kümenin içindeki her küçük yuvar üzerindeki ortalamasına eşittir ve bu, adı açıklar.

P3 böyle fonksiyonların bir yol boyunca ne yaptığını gösterdi. $f$ sınırlı ve $S$ üzerinde harmonik ise $f(X_n)$ bir martingaldir (@prop:mkv-chain-martingale). $f$ sınırlı ve bir $A$ kümesinin dışında harmonik ise $f(X_{n \wedge \tau_A})$ bir martingaldir. Ayrıca hemen hemen kesin olarak $\tau_A < \infty$ ise $f(x) = \mathbb{E}_x[f(X_{\tau_A})]$ olur (@prop:mkv-harmonic-hitting).

::: example ex:drift-two-ends (İki uç arasında bir yürüyüş)
$\{0, \ldots, 20\}$ üzerinde bir yürüyüş $p$ olasılıkla yukarı, $1 - p$ olasılıkla aşağı adım atar ve $0$'da ve $20$'de durur. $f(x) = \mathbb{P}_x(\tau_{20} < \tau_0)$ fonksiyonu $\{1, \ldots, 19\}$ üzerinde harmoniktir ve $f(0) = 0$, $f(20) = 1$'dir. $p = \frac12$ için bu, $f(x) = x/20$ verir. $p = 0.6$ ve $r = (1 - p)/p = \frac23$ için ise P1'deki kumarbazın iflası gereğince $f(x) = (1 - r^x)/(1 - r^{20})$ verir. @fig:drift-harmonic ikisini de gösterir.
:::

::: figure fig:drift-harmonic {fig=p4-drift-harmonic width=1.0}
@ex:drift-two-ends örneğindeki yürüyüş için, $x$'ten başlayıp $0$'dan önce $20$'ye ulaşma olasılığı. $p = \frac12$ için her değer iki komşusunun ortalamasıdır. $p = 0.6$ için halka, $f(2)$'den $f(4)$'e giden kesikli kirişin üzerinde, yolun $0.6$'sı kadar yukarıdadır ve yüksekliği $f(3)$'tür.
:::

Sonsuz bir küme üzerinde denklemlerin çoğu zaman birçok çözümü vardır ve zincir $A$'ya hiç uğramayabilir. O zaman doğru çözüm en küçük olandır.

## Minimal çözüm

$A \subseteq S$ olsun. $\tau_A$ anından önceki her adımın maliyeti $c(X_k)$, $A$'ya varışın maliyeti $\varphi(X_{\tau_A})$'dır. Ortalama toplam maliyet şudur:
$$ u(x) = \mathbb{E}_x\Big[ \sum_{k < \tau_A} c(X_k) + \varphi(X_{\tau_A}) \mathbf{1}_{\{\tau_A < \infty\}} \Big] \in [0, \infty] . $$ {#eq:drift-cost}

::: theorem thm:drift-minimal-solution (Negatif olmayan minimal çözüm) {lean="none: this library has the minimal solution, but not its value as a mean cost"}
$A \subseteq S$ olsun, $c : S \setminus A \to [0, \infty)$ ve $\varphi : A \to [0, \infty)$ olsun. @eq:drift-cost ile verilen $u$ fonksiyonu şunu sağlar:
$$ u = \varphi \ \text{şurada: } A , \qquad u = c + Pu \ \text{şurada: } S \setminus A . $$ {#eq:drift-system}
$w : S \to [0, \infty]$ fonksiyonu $A$ üzerinde $w \ge \varphi$ ve $S \setminus A$ üzerinde $w \ge c + Pw$ koşullarını sağlıyorsa $S$ üzerinde $w \ge u$ olur.
:::

::: proof
Plan: maliyeti $n$ anında kesin ve adım adım karşılaştırın.

$x \in A$ için $\tau_A = 0$ ve $u(x) = \varphi(x)$'tir. $x \notin A$ olsun. $\mathbb{P}_x$ altında maliyet, $c(x)$ ile yolun $1$ anından başlayan kısmının maliyetinin toplamıdır. $1$ anındaki Markov özelliği gereğince ikinci kısmın ortalaması $\sum_y P(x, y) u(y) = Pu(x)$'tir. Bu, @eq:drift-system sistemini ispatlar.

$u_n(x)$, $n$ anından önceki ortalama maliyet olsun:
$$ u_n(x) = \mathbb{E}_x\Big[ \sum_{k < \min(\tau_A, n)} c(X_k) + \varphi(X_{\tau_A}) \mathbf{1}_{\{\tau_A < n\}} \Big] . $$
O zaman $u_0 = 0$'dır. Yukarıdaki adımın aynısı, $A$ üzerinde $u_{n+1} = \varphi$ ve $A$ dışında $u_{n+1} = c + Pu_n$ verir. Şimdi $w \ge 0 = u_0$'dır. $w \ge u_n$ ise $A$ üzerinde $w \ge \varphi = u_{n+1}$ ve $A$ dışında $w \ge c + Pw \ge c + Pu_n = u_{n+1}$ olur. Demek ki tümevarımla her $n$ için $w \ge u_n$'dir. $n \to \infty$ iken maliyetler tam maliyete doğru artar, dolayısıyla monoton yakınsaklık gereğince $u_n \uparrow u$ olur ve $w \ge u$'dur.
:::

Demek ki $u$, değerleri $[0, \infty]$ içinde olan bütün çözümler arasında, @eq:drift-system sisteminin **negatif olmayan minimal çözüm**üdür (minimal nonnegative solution). İki hâl tekrar tekrar karşımıza çıkar. $c = 0$ ve $\varphi = 1$ ile $u$ fonksiyonu $h(x) = \mathbb{P}_x(\tau_A < \infty)$ ulaşma olasılığıdır. $c = 1$ ve $\varphi = 0$ ile $\mathbb{E}_x[\tau_A]$ ortalama ulaşma zamanıdır. P1 bu iki hâli sistemin çözümleri için ispatladı (@thm:first-step-analysis). Teoremin, $w$'nin yalnızca eşitsizlikleri sağladığı son cümlesine ihtiyacımız olacak.

::: example ex:drift-walk-minimal (Doğal sayılar üzerindeki yürüyüş)
$\mathbb{N}$ üzerinde bir yürüyüş $p$ olasılıkla yukarı, $q = 1 - p$ olasılıkla aşağı adım atar. $h(x) = \mathbb{P}_x(\tau_0 < \infty)$ değerini arıyoruz. Sistem, $h(0) = 1$ ve $x \ge 1$ için $h(x) = p h(x + 1) + q h(x - 1)$'dir. $r = q/p \ne 1$ ile çözümleri, $B$ gerçek sayıları için $h(x) = 1 - B + B r^x$'tir.

$p > \frac12$ ise $r < 1$'dir. Çözüm ancak ve ancak $B \le 1$ iken negatif olmaz ve $B = 1$ en küçük olanını verir: $h(x) = r^x$ (@fig:drift-minimal). $p = 0.6$ için $5$'ten başlayan yürüyüş $0$'a herhangi bir anda $(\frac23)^5 \approx 0.1317$ olasılıkla ulaşır. $p < \frac12$ ise $r > 1$'dir ve çözüm yalnızca $B \ge 0$ için negatif olmaz. En küçük olanı $h = 1$'dir. $p = \frac12$ için çözümler $1 + Bx$'tir ve yine $h = 1$'dir.

Sistem, yürüyüşün $0$'da ne yaptığını kullanmaz. Demek ki $0$'da sonsuza dek kalan yürüyüş ile @eq:cmc-reflected-walk yansıtılmış yürüyüşünün $h$'si aynıdır. $p = 0.6$ olan yansıtılmış yürüyüş $0$'a $q + p h(1) = 0.4 + 0.6 \cdot \frac23 = 0.8$ olasılıkla geri döner.
:::

::: figure fig:drift-minimal {fig=p4-drift-minimal width=1.0}
$p = 0.6$ olan yürüyüş için, $0$'a ulaşma sisteminin dört $1 - B + B(\frac23)^x$ çözümü. Ulaşma olasılığı $B = 1$ olandır, yani hiçbir yerde negatif olmayan en küçük çözümdür. $B = 1.3$ olan kesikli çözüm daha küçüktür, ama $0$'ın altına düşer.
:::

## Minimal çözümü hesaplamak

Zincir $\mathbb{N}$ üzerinde $1$ büyüklüğünde adımlarla hareket etsin: her $x \ge 1$'den $p_x$ olasılıkla yukarı, $1 - p_x$ olasılıkla aşağı; burada $0 < p_x < 1$'dir. Sistemi bir $N$ durumunda keseriz ve $h_N(0) = 1$, $h_N(N) = 0$ ile $h_N(x) = \mathbb{P}_x(\tau_0 < \tau_N)$ için çözeriz. Bu, biricik çözümü olan sonlu bir sistemdir. Zincir $\{1, \ldots, N - 1\}$ kümesini hemen hemen kesin olarak terk eder, dolayısıyla $x \le N$ için $\tau_N$'deki güçlü Markov özelliği şunu verir:
$$ h(x) = h_N(x) + \big(1 - h_N(x)\big) h(N) . $$
$\psi \ge 0$ fonksiyonu $\psi(0) \ge 1$ koşulunu ve $\{1, 2, \ldots\}$ üzerinde $P\psi \le \psi$ koşulunu sağlasın. @thm:drift-minimal-solution gereğince $h(N) \le \psi(N)$'dir. Demek ki
$$ h_N(x) \le h(x) \le h_N(x) + \big(1 - h_N(x)\big) \psi(N) . $$ {#eq:drift-truncation}

::: algorithm alg:drift-hitting (Kesilmiş bir durum uzayında ulaşma olasılıkları)
```go file=examples/P4/drift/drift.go region=hitting
// HitZero returns h[x] = P_x(tau_0 < tau_N) for x = 0, ..., N, for a chain on {0, 1, 2, ...} that steps from x >= 1
// up with the probability up(x) and down with the probability 1 - up(x), 0 < up(x) < 1. It solves h[0] = 1, h[N] = 0,
// and h[x] = up(x) h[x+1] + (1 - up(x)) h[x-1] by elimination: h[x] = a[x] h[x+1] + b[x], with a[0] = 0 and b[0] = 1.
// The probability to hit 0 from x lies between h[x] and h[x] + (1 - h[x]) psi(N), for each function psi >= 0 with
// psi(0) >= 1 that satisfies up(x) psi(x+1) + (1 - up(x)) psi(x-1) <= psi(x) at each x >= 1.
func HitZero(up func(x int) float64, N int) []float64 {
    a, b := make([]float64, N+1), make([]float64, N+1)
    b[0] = 1
    for x := 1; x < N; x++ {
        p, q := up(x), 1-up(x)
        a[x] = p / (1 - q*a[x-1])
        b[x] = q * b[x-1] / (1 - q*a[x-1])
    }
    h := make([]float64, N+1)
    for x := N - 1; x >= 0; x-- {
        h[x] = a[x]*h[x+1] + b[x]
    }
    return h
}
```
:::

::: lean alg:drift-hitting
:::

$p = 0.6$ olan yürüyüş için $\psi(x) = 0.8^x$ fonksiyonu kullanılabilir, çünkü $0.6 \cdot 0.8 + 0.4 / 0.8 = 0.98 \le 1$'dir. $N = 20$ ile `HitZero` ve @eq:drift-truncation, $h(5)$'i $0.13142$ ile $0.14145$ arasına yerleştirir. $N = 60$ ile iki sınır arasındaki fark $1.4 \cdot 10^{-6}$'dan küçüktür.

::: pitfall pit:drift-boundary (Kesme yerindeki sınır değeri)
$0$ yerine $h_N(N) = 1$ aldığımızı varsayın. O zaman kesilmiş sistemin çözümü her $N$ için $h_N = 1$'dir ve daha büyük bir $N$ bunu düzeltmez. Program, $0$'a ya da $N$'ye ulaşma olasılığını hesaplamış olurdu. Minimal çözüm, kesme yerinde $0$ değeriyle elde edilen limittir.
:::

::: check chk:drift-harmonic
1. $\mathbb{Z}^2$ üzerindeki basit rastgele yürüyüş için $f(x) = x_1 x_2$ harmonik midir? $f(x) = x_1^2$ harmonik midir?
2. @ex:drift-walk-minimal örneğinde $p = 0.75$ olsun. $h(2)$'yi ve yansıtılmış yürüyüşün $0$'a geri dönme olasılığını bulun.
3. Hangi $c$ ve $\varphi$ maliyet fonksiyonları, $\tau_A$'dan önce bir $y \notin A$ durumuna yapılan ziyaretlerin ortalama sayısını verir?
:::
