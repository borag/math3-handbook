---
title: "Dynkin formülü ve kalıcılık"
source: content/P4-stochastic-processes/12-continuous-martingales/07-ctm-dynkin.md
source_hash: "a9cca030"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Q-matrisi $Q$ olan sürekli zamanlı bir zincir ve bir durumda $1$, öteki durumlarda $0$ olan bir $f$ fonksiyonu için, $f(X_t)$'nin ortalamasının türevi $\mathbb{E}[(Qf)(X_t)]$'dir. Bu, Bölüm 6'daki ileri denklemdir. Brown hareketi için $Q$'nun rolünü, $\Delta f = \sum_i \partial_i^2 f$ olmak üzere, $\frac12 \Delta$ operatörü oynar. Genel teori P6'dadır. Burada tek bir formüle ihtiyacımız var.

::: theorem thm:ctm-dynkin (Dynkin formülü) {lean="none: the proof needs the heat semigroup and martingales in continuous time, which are not in Lean yet"}
$f \in C^2(\mathbb{R}^d)$ kompakt destekli olsun ve $B$, $x$'ten başlasın. O zaman
$$ N_t = f(B_t) - \int_0^t \tfrac12 \Delta f(B_s) \, ds $$ {#eq:ctm-dynkin-martingale}
$(\mathcal{F}_t)$ için bir martingaldir. $\tau$, $(\mathcal{F}_{t+})$ için, $\mathbb{E}_x[\tau] < \infty$ olan bir durma zamanıysa **Dynkin formülü** (Dynkin's formula) geçerlidir:
$$ \mathbb{E}_x[f(B_\tau)] = f(x) + \mathbb{E}_x \int_0^\tau \tfrac12 \Delta f(B_s) \, ds . $$ {#eq:ctm-dynkin}
:::

::: proof
*Sabit tutulan anlar.* $x$ başlangıcı için $B_t$'nin yoğunluğu, $p_t(z) = (2 \pi t)^{-d/2} e^{-\lvert z \rvert^2/(2t)}$ ile, $p_t(y - x)$'tir. $t > 0$ için ısı denklemini çözer:
$$ \partial_t p_t(z) = \Big(\frac{\lvert z \rvert^2}{2 t^2} - \frac{d}{2t}\Big) p_t(z) = \tfrac12 \Delta p_t(z) . $$
$\varepsilon > 0$ ile $[\varepsilon, T]$ üzerinde bu türev sınırlıdır ve $f$ kompakt desteklidir. Demek ki integral altında türev alabiliriz (@thm:mct-parameter-derivative) ve sonra her koordinatta iki kez kısmi integrasyon yapabiliriz; sınır terimi çıkmaz:
$$ \frac{d}{dt} \mathbb{E}_x[f(B_t)] = \int \tfrac12 \Delta p_t(y - x) \, f(y) \, dy = \int p_t(y - x) \, \tfrac12 \Delta f(y) \, dy = \mathbb{E}_x\big[\tfrac12 \Delta f(B_t)\big] . $$
$\varepsilon$'dan $t$'ye integral alın ve $\varepsilon \downarrow 0$ alın. $f$ ve $\Delta f$ sınırlı ve sürekli olduğundan ve $B_\varepsilon \to x$ olduğundan baskın yakınsaklık şunu verir:
$$ \mathbb{E}_x[f(B_t)] = f(x) + \int_0^t \mathbb{E}_x\big[\tfrac12 \Delta f(B_s)\big] \, ds . $$ {#eq:ctm-dynkin-fixed}

*Martingal.* $N_t$ sınırlıdır ve uyarlanmıştır. $s < t$ ve $A \in \mathcal{F}_s$ olsun. $s$'den sonra yol, $W$ süreci $\mathcal{F}_s$'den bağımsız olmak üzere, $B_s + W$'dir. Fubini teoremi ve $B_s$ başlangıcı için @eq:ctm-dynkin-fixed gereğince, $N_t - N_s = f(B_t) - f(B_s) - \int_s^t \frac12 \Delta f(B_u) \, du$ farkının $A$ üzerindeki ortalaması $0$'dır.

*Durdurma.* @cor:ctm-unbounded gereğince her $t$ için $\mathbb{E}_x[N_{\tau \wedge t}] = f(x)$ olur. $t \to \infty$ iken $f(B_{\tau \wedge t}) \to f(B_\tau)$ yakınsaması hemen hemen kesin ve sınırlıdır; integral ise en çok, ortalaması sonlu olan $\frac{\tau}{2} \sup \lvert \Delta f \rvert$'dir. Demek ki baskın yakınsaklık @eq:ctm-dynkin eşitliğini verir.
:::

$\tau$ zamanına kadar $\Delta f = 0$ ise $f(B_\tau)$'nun ortalaması $f(x)$'tir. Bunu iki küre arasında kullanırız. $\rho = \lvert y \rvert$'nin bir fonksiyonu için $y \ne 0$ iken $\Delta h = h'' + \frac{d-1}{\rho} h'$'dir, dolayısıyla aşağıdaki fonksiyonlar için $0$'ın dışında $\Delta h = 0$ olur:
$$ h(y) = \lvert y \rvert \;\; (d = 1) , \qquad h(y) = \ln \lvert y \rvert \;\; (d = 2) , \qquad h(y) = \lvert y \rvert^{2 - d} \;\; (d \ge 3) . $$ {#eq:ctm-radial}

::: proposition prop:ctm-recurrence (Kalıcılık ve geçicilik) {lean="none: the proof rests on Dynkin's formula, which is not in Lean yet"}
$S_\rho = \inf\{t \ge 0 : \lvert B_t \rvert = \rho\}$ ve $0 < r < \lvert x \rvert < R$ olsun.

1. @eq:ctm-radial içindeki, $\lvert y \rvert$'nin fonksiyonu olarak yazılan $h$ ile $\displaystyle \mathbb{P}_x(S_r < S_R) = \frac{h(R) - h(\lvert x \rvert)}{h(R) - h(r)}$ olur.
2. $d \le 2$ olsun. Her başlangıç için $B$, hemen hemen kesin olarak, boş olmayan her açık kümeyi istenildiği kadar büyük anlarda ziyaret eder.
3. $d \ge 2$ ve $y \in \mathbb{R}^d$ olsun. Her başlangıç için hemen hemen kesin olarak, bütün $t > 0$ için $B_t \ne y$ olur.
4. $d \ge 3$ olsun. Her başlangıç için hemen hemen kesin olarak $\lvert B_t \rvert \to \infty$ olur.
:::

::: proof
1. $\tau = S_r \wedge S_R$ olsun. Bu, birinci koordinatın $(-R, R)$'den çıkış zamanından büyük değildir ve o çıkış zamanının ortalaması @prop:brown-exit gereğince sonludur. $h$ fonksiyonu $0$'da tanımlı değildir, dolayısıyla onu, $r \le \lvert y \rvert \le R$ için $1$, $\lvert y \rvert \le \frac r2$ ve $\lvert y \rvert \ge 2R$ için $0$ olan bir $C^2$ fonksiyonuyla çarpın. $f$ çarpımı kompakt desteklidir ve $C^2$'dedir, ayrıca $s \le \tau$ için $\Delta f(B_s) = 0$'dır. @thm:ctm-dynkin gereğince, $q = \mathbb{P}_x(S_r < S_R)$ ile, $h(\lvert x \rvert) = q \, h(r) + (1 - q) \, h(R)$ olur.
2. $R \to \infty$ alın. O zaman $h(R) \to \infty$ olur ve yol sınırlı aralıklar üzerinde sınırlı olduğundan $S_R \to \infty$ olur. Demek ki $\lvert x \rvert > r$ için $\mathbb{P}_x(S_r < \infty) = 1$'dir. $n \in \mathbb{N}$ için $n$'den sonraki yol, başlangıcı $B_n$ olan bir Brown hareketidir. Demek ki yol, hemen hemen kesin olarak, bir $t \ge n$ anında $\{\lvert y \rvert \le r\}$ yuvarındadır ve bu, bütün $n$'ler için birlikte geçerlidir. Aynısı merkezi başka olan yuvar için de doğrudur. Boş olmayan her açık küme, merkezi ve yarıçapı rasyonel olan sayılabilir çokluktaki yuvarlardan birini içerir.
3. $y = 0$ alabiliriz. Önce başlangıç $x \ne 0$ ve $d = 2$ olsun. $S_R$'den önce $0$'ı ziyaret eden bir yol, ondan önce yarıçapı $r < \lvert x \rvert$ olan her küreden geçer, dolayısıyla $r \to 0$ iken $\mathbb{P}_x(S_0 < S_R) \le \frac{\ln R - \ln \lvert x \rvert}{\ln R - \ln r} \to 0$ olur. $R \to \infty$ alın: $\mathbb{P}_x(S_0 < \infty) = 0$. Herhangi bir başlangıç için hemen hemen kesin olarak $B_{1/n} \ne 0$'dır, dolayısıyla $\frac1n$'den sonraki yol hemen hemen kesin olarak $0$'ı ziyaret etmez. $n$ üzerinden birleşim alın. $d \ge 3$ için ilk iki koordinata bakın.
4. 1\. maddede $R \to \infty$ alın: $\lvert x \rvert > r$ için $\mathbb{P}_x(S_r < \infty) = (r/\lvert x \rvert)^{d-2}$. $R > \max(r, \lvert x \rvert)$ için $S_R$ zamanı sonludur ve güçlü Markov özelliği gereğince $S_R$'den sonraki yol $\{\lvert y \rvert \le r\}$'yi $(r/R)^{d-2}$ olasılıkla ziyaret eder. Demek ki $B$'nin istenildiği kadar büyük anlarda bu yuvarda olma olasılığı bütün bu $R$'ler için en çok $(r/R)^{d-2}$'dir, dolayısıyla $0$'dır. $r = 1, 2, \ldots$ alın.
:::

Düzlemde geri dönüş uzun sürer (@fig:ctm-annulus). $1$ uzaklığından başlayan bir yol, $\frac{1}{100}$ uzaklığına $100$ uzaklığından önce $\frac12$ olasılıkla, $10^6$ uzaklığından önce $\frac{6}{8} = \frac34$ olasılıkla ulaşır. $3$ boyutta birinci olasılık $\frac{0.99}{99.99} = 0.0099$'dur. P1'de basit rastgele yürüyüş için $2$ ve $3$ boyutları arasında aynı değişim vardır (@thm:polya-recurrence). Düzlemde yürüyüş başlangıç noktasına geri döner, Brown hareketi ise yalnızca onun her komşuluğuna geri döner.

::: figure fig:ctm-annulus {fig=p4-ctm-annulus width=1.0 panels=2}
(a) $0$'a uzaklığı $1$ olan bir noktadan başlayan, $\frac12 < \lvert y \rvert < 2$ dairesel halkasından çıkışa kadar, $12$ numpy tohumuyla simüle edilmiş üç düzlemsel yol. İç çembere $\frac12$ olasılıkla önce ulaşılır. (b) $1$ uzaklığından başlayıp $\frac12$ uzaklığına $R$ uzaklığından önce ulaşma olasılığı. $d = 1$ ve $2$ için $1$'e yakınsar, $d = 2$ için yavaş yakınsar. $d = 3$ için $\frac12$'ye yakınsar.
:::

::: example ex:ctm-ball (Bir yuvardan ortalama çıkış zamanı)
$\lvert x \rvert < R$ olsun. $\lvert y \rvert \le R$ için $f(y) = \lvert y \rvert^2$ olan, dışarıda kesilmiş bir $f$ alın. Orada $\frac12 \Delta f = d$'dir. Demek ki $R^2 = \lvert x \rvert^2 + d \, \mathbb{E}_x[S_R]$ ve $\mathbb{E}_x[S_R] = \frac{R^2 - \lvert x \rvert^2}{d}$ olur. $d = 1$ ve $a = b = R$ için, başlangıç $0$ ise, bu yine $ab$'dir.
:::

$3$ boyutta yolun bir yuvara geldiği bir son an vardır, dolayısıyla yol orada sonlu bir süre geçirir. Bu sürenin ortalaması kısa bir biçimdedir.

::: example ex:ctm-occupation (Birim yuvarda geçen süre)
$d = 3$ olsun. $u = \lvert z \rvert / \sqrt t$ dönüşümü $z \ne 0$ için şunu verir:
$$ \int_0^\infty p_t(z) \, dt = \frac{2}{(2 \pi)^{3/2} \lvert z \rvert} \int_0^\infty e^{-u^2/2} \, du = \frac{1}{2 \pi \lvert z \rvert} . $$
Fubini teoremi gereğince, $0$ başlangıcı için birim yuvarda geçen toplam sürenin ortalaması şudur:
$$ \int_{\lvert y \rvert \le 1} \frac{dy}{2 \pi \lvert y \rvert} = \int_0^1 \frac{4 \pi \rho^2}{2 \pi \rho} \, d\rho = 1 . $$
Yuvardan ilk çıkış ortalama $\frac13$ süre sonra gelir. Demek ki sürenin üçte ikisi sonraki ziyaretlere aittir. $d \le 2$ için $t$ üzerinden integral ıraksar, çünkü $p_t(z)$, $t^{-d/2}$ mertebesindedir.
:::

::: check chk:ctm-dynkin
1. @prop:ctm-recurrence önermesinin 1. maddesinin ispatı neden $r > 0$ alt yarıçapına ihtiyaç duyar?
2. $d = 3$ ve $\lvert x \rvert = 2$ için yolun birim yuvara herhangi bir anda gelme olasılığı nedir?
3. $d = 1$, $0$ başlangıcı, $\tau = T_1$ ve $f(y) = y$ için @eq:ctm-dynkin geçerli midir? Teoremin hangi koşulları sağlanmaz?
:::
