---
title: "İsteğe bağlı durdurma"
source: content/P4-stochastic-processes/12-continuous-martingales/04-ctm-optional.md
source_hash: "e8500ee6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ayrık zamanda, iki sınırlı durma zamanında durdurulan bir martingal hâlâ bir martingaldir (@thm:mart-optional-stopping). @lem:ctm-dyadic içindeki yaklaştırma bunu sürekli zamana taşır.

::: theorem thm:ctm-optional-stopping (İsteğe bağlı durdurma) {lean="none: the proof needs the limit of the dyadic stopping times and uniform integrability, a long argument that is not in Lean yet"}
$M$ bir martingal olsun, bütün yolları sağdan sürekli olsun ve $\sigma \le \tau \le N$, $(\mathcal{F}_{t+})$ için durma zamanları olsun; burada $N$ bir sabittir. O zaman $M_\sigma$ ve $M_\tau$ integrallenebilirdir ve hemen hemen kesin olarak $\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$ olur. $\sigma$, $(\mathcal{F}_t)$ için bir durma zamanıysa ayrıca hemen hemen kesin olarak $\mathbb{E}[M_\tau \mid \mathcal{F}_\sigma] = M_\sigma$ olur.
:::

::: proof
$N$ bir tam sayı olsun ve @lem:ctm-dyadic lemmasından $\sigma_n \le \tau_n \le N + 1$ zamanlarını alın. Bunlar, $N + 1$'e kadar, ayrık $(M_{k 2^{-n}})_{k \ge 0}$ martingalinin durma zamanlarıdır. @thm:mart-optional-stopping gereğince hemen hemen kesin olarak şunlar geçerlidir:
$$ \mathbb{E}[M_{\tau_n} \mid \mathcal{F}_{\sigma_n}] = M_{\sigma_n} , \qquad M_{\tau_n} = \mathbb{E}[M_{N+1} \mid \mathcal{F}_{\tau_n}] , \qquad M_{\sigma_n} = \mathbb{E}[M_{N+1} \mid \mathcal{F}_{\sigma_n}] . $$ {#eq:ctm-dyadic-stopping}
Demek ki $(M_{\tau_n})$ ve $(M_{\sigma_n})$, @prop:mconv-cexp-ui gereğince düzgün integrallenebilirdir. Sağdan süreklilik gereğince $M_\tau$'ya ve $M_\sigma$'ya yakınsarlar, dolayısıyla @thm:mct-vitali gereğince $L^1$'de de yakınsarlar. $A \in \mathcal{F}_{\sigma+}$ olsun. O zaman her $n$ için $A \in \mathcal{F}_{\sigma_n}$'dir, dolayısıyla $\mathbb{E}[M_{\tau_n} ; A] = \mathbb{E}[M_{\sigma_n} ; A]$ ve limitte $\mathbb{E}[M_\tau ; A] = \mathbb{E}[M_\sigma ; A]$ olur. $M_\sigma$, $\mathcal{F}_{\sigma+}$-ölçülebilir olduğundan bu, birinci iddiadır. İkinci durumda $M_\sigma$, $\mathcal{F}_\sigma$-ölçülebilirdir ve $\mathcal{F}_\sigma \subseteq \mathcal{F}_{\sigma+}$'dır, dolayısıyla kule kuralı iddiayı verir.
:::

$N$ sınırı kaldırılamaz. $\tau = \inf\{t : B_t = 1\}$ için $B_\tau = 1$'dir, ama $\mathbb{E}[B_0] = 0$'dır. Aşağıdaki sonuç en çok kullandığımız biçimdir.

::: corollary cor:ctm-unbounded (Sınırı olmayan bir durma zamanı) {lean="none: the proof rests on optional stopping in continuous time, which is not in Lean yet"}
$M$ bir martingal olsun, bütün yolları sağdan sürekli olsun ve $\tau$, $(\mathcal{F}_{t+})$ için bir durma zamanı olsun. O zaman her $t \ge 0$ için $\mathbb{E}[M_{\tau \wedge t}] = \mathbb{E}[M_0]$ olur. Hemen hemen kesin olarak $\tau < \infty$ ise ve $(M_{\tau \wedge t})_{t \ge 0}$ ailesi düzgün integrallenebilirse, örneğin sınırlıysa, $\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$ olur.
:::

::: proof
Teoremi $0 \le \tau \wedge t \le t$ için kullanın. $t \to \infty$ iken hemen hemen kesin olarak $M_{\tau \wedge t} \to M_\tau$ olur, çünkü $t \ge \tau$ için ikisi eşittir. @thm:mct-vitali gereğince ortalamalar yakınsar.
:::

## Sürüklenme varken çıkış

$\mu = 0$ için $B_t$ martingali çıkış olasılığını, $B_t^2 - t$ ise ortalama süreyi verir (@prop:brown-exit). Sürüklenme varken birinci görevi üstel martingal, ikincisini $B_t$ üstlenir.

::: proposition prop:ctm-wald (Sürüklenmeli Brown hareketinin çıkışı) {lean="none: the proof rests on optional stopping in continuous time, which is not in Lean yet"}
$a, b > 0$ ve $\mu \ne 0$ olsun ve $X$ ile $\tau$, @eq:ctm-opening içindeki gibi olsun. O zaman $\mathbb{E}[\tau] < \infty$ olur ve şunlar geçerlidir:
$$ \mathbb{P}(X_\tau = a) = \frac{e^{2 \mu b} - 1}{e^{2 \mu b} - e^{-2 \mu a}} , \qquad \mathbb{E}[\tau] = \frac{(a + b) \, \mathbb{P}(X_\tau = a) - b}{\mu} . $$ {#eq:ctm-drift-exit}
$\mu \to 0$ iken iki değer $\frac{b}{a+b}$'ye ve $ab$'ye yakınsar.
:::

::: proof
*Ortalama sonludur.* $\tau > n$ ise $k = 1, \ldots, n$ için $\lvert X_k - X_{k-1} \rvert < a + b$ olur. Bu artımlar bağımsızdır ve dağılımları $N(\mu, 1)$'dir. Demek ki bir $p > 0$ sayısı için $\mathbb{P}(\tau > n) \le (1 - p)^n$ ve $\mathbb{E}[\tau] \le \sum_{n \ge 0} \mathbb{P}(\tau > n) \le \frac1p$ olur.

*Olasılık.* $M_t = e^{-2 \mu X_t} = e^{-2 \mu B_t - 2 \mu^2 t}$ süreci, $\theta = -2\mu$ olan üstel martingaldir. $t \le \tau$ için $-b \le X_t \le a$'dır, dolayısıyla $M_{\tau \wedge t}$ sınırlıdır. @cor:ctm-unbounded gereğince $\mathbb{E}[M_\tau] = 1$ olur. $X_\tau \in \{-b, a\}$ olduğundan $q = \mathbb{P}(X_\tau = a)$ sayısı şu denklemi çözer:
$$ q \, e^{-2 \mu a} + (1 - q) \, e^{2 \mu b} = 1 . $$

*Ortalama.* $\mathbb{E}[B_{\tau \wedge t}] = 0$ eşitliğinden $\mathbb{E}[X_{\tau \wedge t}] = \mu \, \mathbb{E}[\tau \wedge t]$ elde ederiz. $t \to \infty$ iken sol taraf sınırlı yakınsaklık gereğince $\mathbb{E}[X_\tau] = qa - (1 - q) b$'ye, sağ taraf monoton yakınsaklık gereğince $\mu \, \mathbb{E}[\tau]$'ya yakınsar.

*Küçük sürüklenme.* $e^x = 1 + x + \frac{x^2}{2} + O(x^3)$ açılımı $q = \frac{b}{a+b} \big(1 + \mu a + O(\mu^2)\big)$ verir, dolayısıyla $(a + b) q - b = \mu a b + O(\mu^2)$ olur.
:::

Birinci formül, @eq:ctm-walk-guess ile verilen tahminin payının ve paydasının $e^{2 \mu b}$ ile çarpılmış hâlidir.

::: example ex:ctm-firm (Firma için cevap)
$\mu = -\frac12$, $a = 1$ ve $b = 2$ için $q = \frac{1 - e^{-2}}{e - e^{-2}} = 0.3348$ ve $\mathbb{E}[\tau] = 2(2 - 3q) = 1.9914$ elde ederiz. Ortalama süre, $ab = 2$ olduğu kayıpsız durumdakiyle hemen hemen aynıdır (@fig:ctm-optional). Firma alt ucuna daha hızlı gider ve bu uç daha uzaktır.

$\mu < 0$ için $b \to \infty$ alın. “$-b$'den önce $a$'ya ulaşılır” olayları artarak “herhangi bir anda $a$'ya ulaşılır” olayına yakınsar. Demek ki şu geçerlidir:
$$ \mathbb{P}\Big(\sup_{t \ge 0} (B_t + \mu t) \ge a\Big) = e^{-2 \lvert \mu \rvert a} , \qquad \mu < 0 , $$ {#eq:ctm-sup-drift}
ve supremumun dağılımı, hızı $2 \lvert \mu \rvert$ olan üstel dağılımdır. Firma için bu değer $a = 1$'de $e^{-1} = 0.368$'dir. $\mu > 0$ için her $a > 0$ düzeyine hemen hemen kesin olarak ulaşılır.
:::

::: figure fig:ctm-optional {fig=p4-ctm-optional width=1.0 panels=2}
$\mu$ sürüklenmesinin fonksiyonu olarak $(-2, 1)$ aralığından çıkış. Eğriler @prop:ctm-wald önermesinin formülleridir ve her dolu nokta, @alg:ctm-exit algoritmasının köprü adımıyla, $\frac{1}{50}$ inceliğiyle ve $12$ numpy tohumuyla simüle edilen $4000$ çıkıştan gelir. (a) $1$'den çıkışın olasılığı. İçi boş nokta, formülün firma için değeridir. (b) Ortalama çıkış zamanı. En büyük değerini $\mu \approx -0.23$'te, yani yakın uç olan $1$'den uzaklaşan bir sürüklenmede alır.
:::

Çıkış zamanının bütün dağılımı da aynı yolla bulunabilir. İki uçta aynı değeri alan bir fonksiyon, bilinmeyen çıkış yerini bir sabite çevirir.

::: example ex:ctm-exit-transform (Çıkış zamanının dağılımı)
$\mu = 0$, $\lambda > 0$, $\theta = \sqrt{2 \lambda}$ ve $c = \frac{b - a}{2}$ olsun. Şu süreç bir martingaldir ve $(-b, a)$ aralığından $\tau$ çıkış zamanına kadar sınırlıdır:
$$ Y_t = e^{-\lambda t} \cosh\big(\theta (B_t + c)\big) = \tfrac12 e^{\theta c} e^{\theta B_t - \theta^2 t/2} + \tfrac12 e^{-\theta c} e^{-\theta B_t - \theta^2 t/2} $$
$B_\tau = a$ iken de $B_\tau = -b$ iken de $\lvert B_\tau + c \rvert = \frac{a+b}{2}$ olur. Demek ki @cor:ctm-unbounded, $\cosh(\theta c) = \mathbb{E}[e^{-\lambda \tau}] \cosh \frac{\theta (a+b)}{2}$ verir, yani
$$ \mathbb{E}[e^{-\lambda \tau}] = \frac{\cosh\big(\frac{a - b}{2} \sqrt{2 \lambda}\big)}{\cosh\big(\frac{a + b}{2} \sqrt{2 \lambda}\big)} . $$ {#eq:ctm-exit-transform}
Küçük $\lambda$ için sağ taraf $1 - \lambda \big(\frac{(a+b)^2}{4} - \frac{(a-b)^2}{4}\big) + O(\lambda^2) = 1 - \lambda ab + O(\lambda^2)$'dir ve bu, $ab$ ortalamasını yeniden verir.
:::

::: check chk:ctm-optional
1. $\mu = 0$ için @prop:ctm-wald önermesindeki olasılığın ispatı neden hiçbir şey vermez?
2. $\tau = \inf\{t : B_t = 1\}$ olsun. $(B_{\tau \wedge t})_{t \ge 0}$ düzgün integrallenebilir midir?
3. $a = b$ için $\mathbb{P}(X_\tau = a)$ olasılığını $\frac{1}{1 + e^{-2 \mu a}}$ biçiminde bulun.
:::
