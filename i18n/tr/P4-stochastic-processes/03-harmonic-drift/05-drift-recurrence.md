---
title: "Sürüklenme ile kalıcılık"
source: content/P4-stochastic-processes/03-harmonic-drift/05-drift-recurrence.md
source_hash: "4da0c0c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzaklarda daha küçük olan sınırlı bir test fonksiyonu geçiciliği ispatlar. Şimdi, bir yükseklik gibi, uzaklarda daha büyük olan ve ortalamada azalan bir fonksiyon istiyoruz. Bir adımdaki ortalama değişim bir ad alır.

::: definition def:drift-drift (Bir fonksiyonun sürüklenmesi)
$V : S \to [0, \infty)$ olsun ve $x \in S$, $PV(x) < \infty$ koşulunu sağlasın. $V$ için $x$'te **fonksiyonun sürüklenmesi** (drift of a function) şudur:
$$ PV(x) - V(x) = \mathbb{E}_x\big[ V(X_1) - V(X_0) \big] . $$ {#eq:drift-def}
:::

::: lean def:drift-drift
:::

Bir $V \ge 0$ fonksiyonu ancak ve ancak sürüklenmesi $D$ üzerinde en çok $0$ ise $D$ üzerinde üst harmoniktir. Sıradaki algoritma, herhangi bir $S$ kümesi üzerindeki bir zincir için, bir sürüklenmeyi $P$'nin bir durumdaki satırından hesaplar.

::: algorithm alg:drift-check (Bir test fonksiyonunun sürüklenmesi)
```go file=examples/P4/drift/drift.go region=drift
// Move is a transition of a chain on S: the next state and its probability.
type Move[S any] struct {
    To S
    P  float64
}

// Drift returns the drift PV(x) - V(x), the sum of P(x, y) (V(y) - V(x)) over the moves y from x. The function row
// lists the moves from each state.
func Drift[S any](row func(x S) []Move[S], V func(x S) float64, x S) float64 {
    d, v := 0.0, V(x)
    for _, m := range row(x) {
        d += m.P * (V(m.To) - v)
    }
    return d
}
```
:::

::: lean alg:drift-check
:::

$\{x : V(x) \le M\}$ kümesi her $M$ sayısı için sonlu ise $V$, $S$ üzerinde sonsuza ıraksar deriz.

::: proposition prop:drift-recurrence-criterion (Sürüklenme ile kalıcılık) {lean="none: the proof rests on the link between recurrence and superharmonic functions, which is not in Lean yet"}
$P$ indirgenemez olsun. $V : S \to [0, \infty)$, $S$ üzerinde sonsuza ıraksasın ve $V$'nin sürüklenmesi, sonlu bir $F$ kümesinin dışındaki her durumda en çok $0$ olsun. O zaman $P$ kalıcıdır.
:::

::: proof
Plan: geçici bir zincir $F$'den kaçınabilir ve o zaman $V(X_n)$ hem sonsuza ıraksar hem de sonlu bir limite yakınsar.

$F$'ye durum ekleyebiliriz, dolayısıyla $F \ne \emptyset$ olsun. $P$'nin geçici olduğunu varsayın. O zaman zincir, her başlangıçtan, her durumu hemen hemen kesin olarak yalnızca sonlu kez ziyaret eder (güçlü Markov özelliği ile birlikte @prop:markov-returns-geometric). Önce her $y \in S$ için $\mathbb{P}_y(\tau_F < \infty) = 1$ olduğunu varsayın. $1, 2, \ldots$ anlarındaki Markov özelliği gereğince zincir $F$'yi sonsuz kez ziyaret ederdi. $F$ sonlu olduğundan bir durumu pozitif olasılıkla sonsuz kez ziyaret ederdi; bu bir çelişkidir. Demek ki $\mathbb{P}_y(\tau_F = \infty) > 0$ olan bir $y$ vardır.

@lem:drift-supermartingale gereğince $V(X_n)$ dizisi $\{\tau_F = \infty\}$ üzerinde hemen hemen kesin olarak sonlu bir limite yakınsar. Demek ki yola bağlı bir $M$ ile sınırlıdır ve yol, sonlu $\{V \le M\}$ kümesinde kalır. O zaman bir durumu sonsuz kez ziyaret eder. Bu olayın olasılığı $0$'dır; bu bir çelişkidir.
:::

::: example ex:drift-recurrent-walks (Sürüklenmesi olmayan iki yürüyüş)
1. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş için $V(x) = |x|$ olsun. Sürüklenme her $x \ne 0$'da $0$'dır, dolayısıyla yürüyüş kalıcıdır.
2. @eq:drift-queue kuyruğu için $V(x) = x$ olsun. Sürüklenme şudur:
$$ PV(x) - V(x) = \rho - 1 \ (x \ge 1) , \qquad PV(0) - V(0) = \rho . $$ {#eq:drift-queue-x}
$\rho \le 1$ için bu, $F = \{0\}$ dışında en çok $0$'dır, dolayısıyla kuyruk kalıcıdır. Bu, @fig:drift-opening içindeki resmin $\rho = 1$ için sorusunu çözer: sıra $1$ olasılıkla yeniden boşalır.
:::

::: pitfall pit:drift-bounded-v (Sınırlı bir fonksiyon hiçbir şey ispatlamaz)
$V$'nin sonsuza ıraksaması koşulu atılamaz. $p = 0.6$ olan yansıtılmış yürüyüş geçicidir ve $V(x) = (\frac23)^x$'in sürüklenmesi her $x \ge 1$'de $0$'dır. $V = 1$ sabit fonksiyonunun sürüklenmesi her zincir için $0$'dır.
:::

## Dışa doğru küçük bir itme

Yansıtılmış yürüyüş $p = \frac12$ için kalıcı, $p > \frac12$ için geçicidir. İkisinin arasına, $\mathbb{N}$ üzerinde, dışa doğru itmesi uzaklıkla sönen bir yürüyüşe bakıyoruz. Yürüyüş $x$'ten
$$ p_x = \frac12 + \frac{c}{x} $$ {#eq:drift-near-half}
olasılıkla yukarı, $1 - p_x$ olasılıkla aşağı adım atsın. Kural $x = 0$'da anlamsızdır ve küçük $x$ için başka bir biçimde de bozulabilir. $c = \frac12$ için $p_1 = 1$ verir, dolayısıyla yürüyüş $1$'den $0$'a hiç dönemezdi ve indirgenemez olmazdı. Bu yüzden @eq:drift-near-half kuralını yalnızca bir $x_0$ durumundan itibaren isteriz. Resimlerde ve Go'da $x \ge 1$ için $p_x = \min(\frac12 + \frac{c}{x}, \frac34)$ kullanırız. Sıradaki sonuç bu seçime bağlı değildir.

::: proposition prop:drift-birth-death (1/x mertebesinde itmesi olan bir yürüyüş) {lean="none: the proof rests on the drift criteria for recurrence and transience in this chapter, which are not in Lean yet"}
$c \in \mathbb{R}$ ve $x_0 > 2|c|$ olsun. $\mathbb{N}$ üzerinde bir zincir $0$'dan $1$'e adım atar; $x \ge 1$'den $p_x \in (0, 1)$ olasılıkla yukarı, $1 - p_x$ olasılıkla aşağı adım atar ve bütün $x \ge x_0$ için $p_x = \frac12 + \frac{c}{x}$'tir. Zincir $c \le \frac14$ ise kalıcı, $c > \frac14$ ise geçicidir.
:::

::: proof
Zincir indirgenemezdir. $x \ge x_0$ ve $x \ge 2$ olsun ve $t = 1/x$ yazın. Bir $V$ fonksiyonunun $x$'teki sürüklenmesi şudur:
$$ \tfrac12 \big( V(x + 1) + V(x - 1) - 2 V(x) \big) + c \, t \, \big( V(x + 1) - V(x - 1) \big) . $$ {#eq:drift-near-half-drift}

$c \le \frac14$ olsun. $x \ge 1$ için $V(x) = \log x$ ve $V(0) = 0$ alın. Bu fonksiyon sonsuza ıraksar. @eq:drift-near-half-drift ve logaritmanın kuvvet serisi gereğince $x$'teki sürüklenmesi şudur:
$$ \tfrac12 \log(1 - t^2) + ct \log \frac{1 + t}{1 - t} = \sum_{k=1}^{\infty} \Big( \frac{2c}{2k - 1} - \frac{1}{2k} \Big) t^{2k} \le - \sum_{k=1}^{\infty} \frac{k - 1}{2k (2k - 1)} \, t^{2k} \le 0 . $$
Birinci eşitsizlik $2c \le \frac12$'yi kullanır. Demek ki @prop:drift-recurrence-criterion gereğince zincir kalıcıdır.

$c > \frac14$ olsun. $0 < \alpha < 4c - 1$ ile, $x \ge 1$ için $f(x) = x^{-\alpha}$ ve $f(0) = 1$ alın. @eq:drift-near-half-drift ve binom serisi gereğince
$$ Pf(x) - f(x) = x^{-\alpha} \Big( \frac{\alpha (\alpha + 1)}{2} t^2 - 2 c \alpha \, t^2 + O(t^4) \Big) = \frac{\alpha}{2} \, x^{-\alpha - 2} \big( \alpha + 1 - 4c + O(x^{-2}) \big) . $$
Bu, bir $R$ için, bütün $x \ge R$ değerlerinde negatiftir. $F = \{0, \ldots, R - 1\}$ ile $f$ fonksiyonu sınırlıdır ve $0$'a iner, dolayısıyla @prop:drift-transience-criterion zincirin geçici olduğunu gösterir.
:::

Kritik değer $\frac14$'tür. $c = \frac14$ için zincir kalıcıdır, ama @fig:drift-birth-death onun ne kadar yavaş geri döndüğünü gösterir. $10^4$ adımdan sonra yürüyüşlerin yaklaşık $\%30$'u hâlâ uzaktadır, oysa her biri $1$ olasılıkla geri gelir.

::: figure fig:drift-birth-death {fig=p4-drift-birth-death width=1.0}
$p_x = \min(\frac12 + \frac{c}{x}, \frac34)$ olan $20\,000$ yürüyüşten, $n$ anına kadar $0$'a geri dönmüş olanların oranı, numpy tohumu $12$. $c = 0.1$ ve $c = 0.25$ için yürüyüş kalıcıdır ve eğriler yavaşça $1$'e yükselir. $c = 0.5$ için geçicidir ve eğri $\frac25$ dönüş olasılığında yatıklaşır (@ex:drift-half-exact).
:::

::: example ex:drift-half-exact (c = 1/2 için dönüş olasılığı)
@fig:drift-birth-death içindeki kuralla $c = \frac12$ olsun. O zaman $p_1 = \frac34$'tür ve $x \ge 2$ için $p_x = \frac{x + 1}{2x}$'tir. $w(0) = 1$ ve $x \ge 1$ için $w(x) = \frac{2}{5x}$ olan $w$ fonksiyonu, $h(x) = \mathbb{P}_x(\tau_0 < \infty)$ için olan sistemi sağlar. $x \ge 2$'de $\frac{x + 1}{2x} \cdot \frac{1}{x + 1} + \frac{x - 1}{2x} \cdot \frac{1}{x - 1} = \frac1x$, $1$'de ise $\frac34 \cdot \frac15 + \frac14 = \frac25$ olur. Demek ki $h \le w$'dir ve $h$, $0$'a yakınsar. $w - h$ farkı sınırlıdır, $0$ dışında harmoniktir ve $0$'da $0$'dır. $\tau_0 \wedge \tau_n$'de durdurarak, @prop:mkv-harmonic-hitting gereğince, her $n$ için en çok $\max(w(n), h(n))$'dir. Demek ki $h = w$'dir ve yürüyüş $0$'a $h(1) = \frac25$ olasılıkla geri döner.
:::

::: check chk:drift-recurrence
1. @prop:drift-birth-death önermesindeki yürüyüş için $V(x) = x^2$'nin $x \ge x_0$'daki sürüklenmesini bulun.
2. $\rho = 1$ olan kuyruk için $x^2$'nin $x \ge 1$'deki ve $0$'daki sürüklenmesini bulun. Bu, kalıcılığı ispatlamaya yardım eder mi?
3. @prop:drift-recurrence-criterion önermesinde neden yalnızca $F$ değil, $\{V \le M\}$ de sonlu olmak zorundadır?
:::
