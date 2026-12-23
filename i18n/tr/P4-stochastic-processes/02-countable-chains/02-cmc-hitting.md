---
title: "Ulaşma zamanları ve dönüşler"
source: content/P4-stochastic-processes/02-countable-chains/02-cmc-hitting.md
source_hash: "748aa2f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm boyunca $S$ sayılabilir bir küme ve $P$, $S$ üzerinde bir geçiş matrisidir. P3, kanonik zinciri $S^{\mathbb{N}}$ yollar uzayı üzerinde, $X_n$ koordinatları, $x$'ten başlayan zincirin $\mathbb{P}_x$ dağılımları ve $\theta_n$ kaydırmalarıyla kurdu (@def:mkv-canonical). Onun varlığı Ionescu Tulcea teoremidir (@thm:mkv-ionescu-tulcea). @thm:kext-ionescu-tulcea bunu Polonya durum uzayları için yeniden ispatlar ve ayrık topolojiyle sayılabilir bir küme bir Polonya uzayıdır. $S$ üzerindeki bir $\mu$ dağılımı için $\mathbb{P}_\mu = \sum_x \mu(x) \, \mathbb{P}_x$ yazarız ve $\mathcal{F}_n$, $X_0, \ldots, X_n$'nin $\sigma$-cebiridir.

## Ulaşma ve dönüş zamanları

P1, geçiş olasılıklarıyla verilen zincirler için, bir kümenin $H_A$ ulaşma zamanını ve bir durumun $T_i$ dönüş zamanını kullandı (@def:hitting-probability). Kanonik zincir üzerinde bu zamanlar durma zamanlarıdır ve güçlü Markov özelliği onlara uygulanır. Onlar için $\tau$ harfini kullanıyoruz.

::: definition def:cmc-hitting-time (Ulaşma zamanı)
$A \subseteq S$ olsun. $A$'ya **ulaşma zamanı** (hitting time) şudur:
$$ \tau_A = \inf\{n \ge 0 : X_n \in A\} , $$
burada $\inf \emptyset = \infty$'dur. $\tau_x = \tau_{\{x\}}$ yazarız.
:::

::: lean def:cmc-hitting-time
:::

$\tau_A$ zamanı bir durma zamanıdır (@def:mart-stopping-time), çünkü $\{\tau_A \le n\} = \bigcup_{k \le n} \{X_k \in A\}$ kümesi $\mathcal{F}_n$'dedir. P1'in ulaşma olasılığı $h_x = \mathbb{P}_x(\tau_A < \infty)$'dur.

::: definition def:cmc-return-time (Dönüş zamanları)
$x \in S$ olsun. $x$'e **ilk dönüş zamanı** (first return time) şudur:
$$ \tau_x^+ = \inf\{n \ge 1 : X_n = x\} , $$
$[1, \infty]$'da bir sayı olan $m_x = \mathbb{E}_x[\tau_x^+]$ ise $x$'e ortalama dönüş zamanıdır. $\tau_x^{(0)} = 0$ ve $k \ge 1$ için $\tau_x^{(k)} = \inf\{n > \tau_x^{(k-1)} : X_n = x\}$ olsun.
:::

::: lean def:cmc-return-time
:::

$\tau_x$ ile $\tau_x^+$ arasındaki biricik fark $0$ anıdır. $\mathbb{P}_x$ altında $\tau_x = 0$'dır, $\tau_x^+ = 1 + \tau_x \circ \theta_1$ ise başlangıçtan sonraki ilk ziyaretin zamanıdır. Demek ki $\tau_x^{(1)} = \tau_x^+$'dır ve $\tau_x^{(k)}$, $0$ anından sonra $x$'e $k$-inci ziyaretin zamanıdır. Her $\tau_x^{(k)}$ bir durma zamanıdır ve $\{\tau_x^{(k-1)} < \infty\}$ üzerinde $\tau_x^{(k)} = \tau_x^{(k-1)} + \tau_x^+ \circ \theta_{\tau_x^{(k-1)}}$'dir. P3, $\tau_y^+$ için $T_y$ ve $\tau_y^{(k)}$ için $T_y^{(k)}$ yazdı.

Bu gösterimle bir $x$ durumu, $\mathbb{P}_x(\tau_x^+ < \infty) = 1$ olduğunda kalıcıdır (@def:recurrent-state). Güçlü Markov özelliği (@thm:mkv-strong-markov), bir $T$ durma zamanı ve yollar üzerindeki sınırlı ölçülebilir bir $F$ fonksiyonu için şunu söyler:
$$ \mathbb{E}_\mu\big[F \circ \theta_T \, \mathbf{1}_{\{T < \infty\}} \,\big|\, \mathcal{F}_T\big] = \mathbb{E}_{X_T}[F] \, \mathbf{1}_{\{T < \infty\}} \quad \text{hemen hemen kesin olarak} . $$ {#eq:cmc-strong-markov}
$T = \tau_x^{(k-1)}$ ve $F = \mathbf{1}_{\{\tau_x^+ < \infty\}}$ ile bu, $\mathbb{P}_x(\tau_x^{(k)} < \infty) = \mathbb{P}_x(\tau_x^+ < \infty)^k$ verir. Bu, @prop:markov-returns-geometric önermesidir: $1$ olasılıkla, kalıcı bir durum sonsuz kez, geçici bir durum ise sonlu kez ziyaret edilir.

## Kalıcı sınıflar kapalıdır

P1, kalıcılığın bir haberleşen sınıfın özelliği olduğunu gösterdi (@prop:markov-recurrence-class). Sonsuz bir kümede daha fazlasına ihtiyacımız var: kalıcı bir durumdan başlayan bir zincir sınıfından çıkamaz ve sınıfın her durumuna ulaşır.

::: proposition prop:cmc-recurrent-closed (Kalıcı sınıflar kapalıdır) {lean="none: Mathlib has no strong Markov property and no recurrence theory for Markov chains"}
$x$ kalıcı olsun ve $\mathbb{P}_x(\tau_y < \infty) > 0$ olsun. O zaman $\mathbb{P}_y(\tau_x < \infty) = 1$ ve $\mathbb{P}_x(\tau_y < \infty) = 1$'dir ve $y$ kalıcıdır. Özel olarak, $P$ indirgenemez ve kalıcıysa her $\mu$ başlangıç dağılımı ve her $y$ durumu için $\mathbb{P}_\mu(\tau_y < \infty) = 1$'dir.
:::

::: proof
$y = x$ durumu açıktır. $y \ne x$ olsun. $\mathbb{P}_x$ altında bütün $\tau_x^{(k)}$ zamanları hemen hemen kesin olarak sonludur. $\mathbb{P}_x(\tau_y < \tau_x^+) = 0$ olduğunu varsayın. O zaman, $\tau_x^{(k)}$ zamanlarında @eq:cmc-strong-markov gereğince, $x$'e iki ziyaret arasındaki her gezinti hemen hemen kesin olarak $y$'ye uğramaz ve bütün yol da uğramaz. Bu, $\mathbb{P}_x(\tau_y < \infty) > 0$ ile çelişir. Dolayısıyla $\mathbb{P}_x(\tau_y < \tau_x^+) > 0$'dır.

$\mathcal{F}_{\tau_y}$'de bulunan $\{\tau_y < \tau_x^+\}$ olayı üzerinde, $\tau_y$'den sonraki yol $x$'e hiç ulaşmazsa yol $x$'e geri dönmez. $X_{\tau_y} = y$ olan $\tau_y$ zamanında @eq:cmc-strong-markov gereğince
$$ 0 = \mathbb{P}_x(\tau_x^+ = \infty) \ge \mathbb{P}_x(\tau_y < \tau_x^+) \, \mathbb{P}_y(\tau_x = \infty) . $$
Dolayısıyla $\mathbb{P}_y(\tau_x = \infty) = 0$'dır. O zaman $x$ ve $y$ birbirine ulaşır, dolayısıyla aynı sınıftadırlar ve $y$, @prop:markov-recurrence-class gereğince kalıcıdır. İlk kısım, $x$ ile $y$'nin rolleri değiştirilerek, $\mathbb{P}_x(\tau_y < \infty) = 1$ verir. $P$ indirgenemez ve kalıcıysa bütün $x$ ve $y$'ler için $\mathbb{P}_x(\tau_y < \infty) = 1$ ve $\mathbb{P}_\mu(\tau_y < \infty) = \sum_x \mu(x) \mathbb{P}_x(\tau_y < \infty) = 1$'dir.
:::

Demek ki kalıcı bir $C$ sınıfı kapalıdır: $x \in C$ ve $P(x, y) > 0$ ise $\mathbb{P}_x(\tau_y < \infty) > 0$ ve $y \in C$'dir. Kalıcı bir sınıfa giren bir zincir onun içinde kalır ve her durumunu sonsuz kez ziyaret eder. Geçici bir sınıf da kapalı olabilir. $\mathbb{Z}$ üzerinde, $p \ne \frac12$ olasılıkla yukarı adım atan yürüyüş indirgenemezdir, dolayısıyla biricik sınıfı kapalıdır, ama yürüyüş geçicidir (@exr:cmc-walk-transient). Sonlu bir kümede bu olamaz, çünkü sonlu bir kapalı sınıf kalıcıdır.

@sec:cmc-opening kısmındaki yağmur zincirinde iki durum da kalıcıdır. Kuru bir günden yağmuru bekleme süresi geometriktir: $\mathbb{P}_0(\tau_1 > n) = (1 - a)^n$. Yansıtılmış yürüyüş için cevap $p$'ye bağlıdır. @sec:cmc-positive kısmı onun $p < \frac12$ için pozitif kalıcı olduğunu gösterir, @exr:cmc-reflected-walk ise $p \ge \frac12$ durumunu ele alır. Sonraki kısımlar kalıcı bir durumun $\tau_x^{(k)}$ zamanlarını inceler.

::: check chk:cmc-hitting
1. $\tau_x^+$'nın bir durma zamanı olduğunu ve $\tau_x^+ = 1 + \tau_x \circ \theta_1$ olduğunu gösterin.
2. @eq:cmc-rain-chain yağmur zinciri için $\mathbb{P}_1(\tau_0 > n)$ ve $\mathbb{E}_1[\tau_0]$ değerlerini bulun.
3. $\{0, 1, 2\}$ üzerindeki bir zincir için $P(0, 0) = P(0, 1) = \frac12$, $P(1, 2) = 1$ ve $P(2, 1) = 1$'dir. Hangi sınıflar kapalıdır, hangileri kalıcıdır?
:::
