---
title: "Üst harmonik fonksiyonlar ve kalıcılık"
source: content/P4-stochastic-processes/03-harmonic-drift/03-drift-superharmonic.md
source_hash: "fc4cd027"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:drift-minimal-solution teoreminde bir eşitsizlik yetti. Şimdi bu eşitsizliği sağlayan fonksiyonlara bir ad veriyoruz ve onları bir yol boyunca izliyoruz.

::: definition def:drift-superharmonic (Bir zincirin üst harmonik fonksiyonu)
$D \subseteq S$ olsun. Her $x \in D$ için $\sum_y P(x, y) |f(y)| < \infty$ ve $Pf(x) \le f(x)$ ise $f : S \to \mathbb{R}$ fonksiyonu $D$ üzerinde üst harmoniktir. $D = S$ ise $f$'ye, matrisi $P$ olan **zincirin üst harmonik fonksiyonu** (superharmonic function of a chain) denir.
:::

::: lean def:drift-superharmonic
:::

Her $A \subseteq S$ için $h(x) = \mathbb{P}_x(\tau_A < \infty)$ ulaşma olasılığı üst harmoniktir: $A$ dışında harmoniktir ve $A$ üzerinde $Ph \le 1 = h$'dir.

::: lemma lem:drift-supermartingale (Bir yol boyunca üst harmonik fonksiyonlar) {lean="none: the proof needs the Markov property of the path law of a chain in a usable form, which Mathlib does not have"}
$F \subseteq S$ olsun ve $V : S \to [0, \infty)$, $S \setminus F$ üzerinde üst harmonik olsun. Her $\mathbb{P}_x$ altında $V(X_{n \wedge \tau_F})$ süreci negatif olmayan bir üst martingaldir. Hemen hemen kesin olarak sonlu bir limite yakınsar ve
$$ \mathbb{E}_x\big[ V(X_{\tau_F}) \mathbf{1}_{\{\tau_F < \infty\}} \big] \le V(x) . $$ {#eq:drift-stopped}
:::

::: proof
$M_n = V(X_{n \wedge \tau_F})$ olsun. $\{\tau_F \le n\}$ üzerinde $M_{n+1} = M_n$'dir. $\{\tau_F > n\}$ üzerinde $X_n$ durumu $F$'de değildir, dolayısıyla Markov özelliği $\mathbb{E}_x[M_{n+1} \mid \mathcal{F}_n] = PV(X_n) \le V(X_n) = M_n$ verir. Demek ki tümevarımla $\mathbb{E}_x[M_{n+1}] \le \mathbb{E}_x[M_n] \le V(x)$ olur. Her $M_n$ integrallenebilirdir ve $M$ bir üst martingaldir. @prop:mconv-supermartingale gereğince hemen hemen kesin olarak, ortalaması en çok $V(x)$ olan bir limite yakınsar, dolayısıyla limit sonludur. $\{\tau_F < \infty\}$ üzerinde limit $V(X_{\tau_F})$'dir.
:::

$F = \emptyset$ ile lemma, zincirin negatif olmayan her $V$ üst harmonik fonksiyonu için $V(X_n)$'nin yakınsadığını söyler. P3'teki ispat Doob'un yakınsaklık teoremine (@thm:mconv-doob) dayanır. Kalıcı bir zincir her durumu tekrar tekrar ziyaret eder ve bu, $V$'ye hiç seçenek bırakmaz.

::: theorem thm:drift-recurrence-superharmonic (Kalıcılık ve üst harmonik fonksiyonlar) {lean="none: the proof rests on superharmonic functions along a path and on recurrence theory for chains, which are not in Lean yet"}
$P$ indirgenemez olsun. $P$ ancak ve ancak $P$'nin negatif olmayan her üst harmonik fonksiyonu sabit ise kalıcıdır.
:::

::: proof
$P$ kalıcı olsun ve $f \ge 0$ üst harmonik olsun. $x$ ve $y$'yi sabitleyin. @lem:drift-supermartingale gereğince $\mathbb{P}_x$ altında $f(X_n)$ dizisi hemen hemen kesin yakınsar. Zincir $x$'i ve $y$'yi sonsuz kez ziyaret eder (@prop:cmc-recurrent-closed). Demek ki limit $f(x)$'tir ve limit $f(y)$'dir. Dolayısıyla $f(x) = f(y)$'dir.

Tersine, negatif olmayan her üst harmonik fonksiyon sabit olsun. Bir $a$ durumunu sabitleyin. $f(x) = \mathbb{P}_x(\tau_a < \infty)$ fonksiyonu üst harmoniktir ve $f(a) = 1$'dir, dolayısıyla $f = 1$'dir. O zaman $\mathbb{P}_a(\tau_a^+ < \infty) = Pf(a) = 1$ olur. Demek ki $a$ kalıcıdır ve @prop:markov-recurrence-class gereğince her durum kalıcıdır.
:::

$\mathbb{Z}$ üzerindeki, kalıcı olan basit rastgele yürüyüş için bu şunu söyler: bütün $x$'ler için $f(x) \ge \frac12 (f(x + 1) + f(x - 1))$ olan bir fonksiyon, negatif değilse sabittir. Böyle bir fonksiyon konkavdır ve $\mathbb{Z}$ üzerinde sabit olmayan konkav bir fonksiyon bir tarafta $-\infty$'a ıraksar.

## Sınırlı harmonik fonksiyonlar

::: proposition prop:drift-liouville (Kalıcı bir zincirin sınırlı harmonik fonksiyonları) {lean="none: the proof rests on the link between recurrence and superharmonic functions, which is not in Lean yet"}
$P$ indirgenemez ve kalıcı olsun. O zaman $P$'nin sınırlı her harmonik fonksiyonu sabittir.
:::

::: proof
$|f| \le M$ ve $Pf = f$ olsun. O zaman $f + M$ negatif değildir ve harmoniktir, dolayısıyla @thm:drift-recurrence-superharmonic gereğince sabittir.
:::

Bir zincirin sınırlı harmonik fonksiyonlarının her birinin sabit olduğu ifadesine **zincirin Liouville özelliği** (Liouville property of a chain) denir. Ad, sınırlı tam fonksiyonlar hakkındaki Liouville teoreminden gelir. Yukarıdaki önerme gereğince indirgenemez ve kalıcı her zincir bu özelliğe sahiptir. Geçici bir zincir ona sahip olabilir de olmayabilir de.

::: example ex:drift-outward (İki geçici yürüyüş)
1. $\frac12 < p < 1$ olsun ve $\mathbb{Z}$ üzerinde, yukarı adım olasılığı her yerde aynı $p$ olan yürüyüşü alın. $r = (1 - p)/p < 1$ ile harmonik fonksiyonları $\alpha + \beta r^x$'tir. Bu, $x \to -\infty$ iken yalnızca $\beta = 0$ için sınırlıdır. Demek ki yürüyüş geçicidir ve Liouville özelliğine sahiptir.
2. $\mathbb{Z}$ üzerindeki dışa doğru yürüyüş $x > 0$'da $0.6$, $x < 0$'da $0.4$ ve $0$'da $\frac12$ olasılıkla yukarı adım atar. Şöyle olsun:
$$ h(x) = 1 - \tfrac12 \big(\tfrac23\big)^{x} \ (x \ge 0) , \qquad h(x) = \tfrac12 \big(\tfrac23\big)^{|x|} \ (x < 0) . $$ {#eq:drift-outward}
$x > 0$'da $(\frac23)^x$ fonksiyonu, $p = 0.6$ ile birinci madde gereğince harmoniktir. $x < 0$ hâli simetriden çıkar, çünkü $h(-x) = 1 - h(x)$'tir. $0$'da $\frac12 (h(1) + h(-1)) = \frac12 (\frac23 + \frac13) = \frac12 = h(0)$ olur. Demek ki $h$ sınırlıdır, harmoniktir ve sabit değildir.
:::

Dışa doğru yürüyüşün $h(X_n)$ martingali, yürüyüş $+\infty$'a gittiğinde $1$'e, $-\infty$'a gittiğinde $0$'a yakınsar (@fig:drift-supermartingale). Limiti olan $\mathbf{1}_{\{X_n \to \infty\}}$ sınırlıdır, dolayısıyla baskın yakınsaklık gereğince $h(x) = \mathbb{P}_x(X_n \to \infty)$'dur. Sabit olmayan, sınırlı bir harmonik fonksiyon, sonsuza gitmenin iki farklı yolundan doğar.

::: figure fig:drift-supermartingale {fig=p4-drift-supermartingale width=1.0 panels=2}
Negatif olmayan üst martingaller bir değere yerleşir. (a) $p = 0.6$ olan yansıtılmış yürüyüş için $(\frac23)^{X_n}$'nin $2$'den başlayan beş yolu. Yürüyüş sonsuza gider ve değerler $0$'a yakınsar. (b) $0$'dan başlayan dışa doğru yürüyüş için, @eq:drift-outward ile verilen $h$ ile, $h(X_n)$'nin altı yolu. Her yol $0$'a ya da $1$'e yakınsar.
:::

::: check chk:drift-superharmonic
1. $P$'nin iki üst harmonik fonksiyonunun minimumunun üst harmonik olduğunu gösterin.
2. $p = 0.6$ olan yansıtılmış yürüyüş geçicidir. Sabit olmayan, negatif olmayan bir üst harmonik fonksiyon verin.
3. @thm:drift-recurrence-superharmonic teoreminin ispatı $f \ge 0$ koşulunu nerede kullanır? $\mathbb{Z}$ üzerinde $f(x) = x$ ile koşulun gerekli olduğunu gösterin.
:::
