---
title: "Çözümler"
source: content/P4-stochastic-processes/12-continuous-martingales/solutions.md
source_hash: "f34a7a4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctm-opening
1. $\frac{1 - e^{-2}}{1 - e^{-4}} = \frac{1}{1 + e^{-2}} = 0.8808$ verir.
2. $b \to \infty$ limiti. $\mu = -\frac12$ ve $a = 1$ ile bu, $e^{2 \mu a} = e^{-1} = 0.368$'dir.
3. Fazla büyüktür: yolun aynı adım içinde geri döndüğü çıkışları kaçırır.
:::

::: answer chk:ctm-filtrations
1. $\tau + c$ bir durma zamanıdır, çünkü $\{\tau + c \le t\} = \{\tau \le t - c\}$ olur. $\max(\tau - c, 0)$ genel olarak değildir: $\tau$'yu önceden haber verir.
2. Hemen hemen kesin olarak $T_A = 0$'dır, çünkü yol her $(0, \varepsilon)$ aralığında pozitif değerler alır. Ama $B_{T_A} = 0 \notin A$'dır.
3. Genel olarak hayır. Bu ızgara anında $\tau$'nun bir sonraki ızgara anından önce geldiğini bilmemiz gerekirdi.
:::

::: answer chk:ctm-regularity
1. Birinci adım geçersizdir. Dyadik anlar üzerindeki supremum hemen hemen kesin olarak $0$, $[0, 1]$ üzerindeki ise $1$'dir.
2. $\Lambda$ olayı bütün anlara bağlıdır ve $N_t$, $\Lambda$ üzerinde olup olmamaya göre durumlara ayrılarak tanımlanır. Demek ki $\Lambda$ her bir $\mathcal{F}_t$'de olmalıdır.
3. İkisi de evet. Sınırlı bir aile düzgün integrallenebilirdir, dolayısıyla @prop:ctm-convergence uygulanır.
:::

::: answer chk:ctm-optional
1. $\mu = 0$ için martingal $1$ sabitidir.
2. Hayır. Öyle olsaydı @cor:ctm-unbounded, $1 = \mathbb{E}[B_\tau] = 0$ verirdi.
3. $w = e^{2 \mu a}$ ile olasılık $\frac{w - 1}{w - 1/w} = \frac{w}{w + 1} = \frac{1}{1 + e^{-2 \mu a}}$'dır.
:::

::: answer chk:ctm-strong-markov
1. Evet, @prop:ctm-hitting-times ispatı gereğince. $B_\tau = 0$ olduğundan $B_{\tau + 1}$'in dağılımı $N(0, 1)$'dir.
2. $n \to \infty$ limitinde. Orada $\tau + t_i$ anlarında sağdan süreklilik yeter.
3. Hayır. Hemen hemen kesin olarak $\tau < 1$'dir, çünkü $1$ anından geriye doğru okunan yol hemen pozitif değerler alır. $\tau$'dan sonra yol $1$ anına kadar $B_\tau$'da ya da onun altında kalır, bir Brown hareketi ise hemen pozitif değerler alır.
:::

::: answer chk:ctm-reflection
1. $\mathbb{P}(B_1 \ge 2) = 0.0228$'dir.
2. Hayır. $M$'nin yolları artar, $\lvert B \rvert$'ninkiler artmaz.
3. $\frac2\pi \arcsin \frac12 = \frac13$. $\frac2\pi \arcsin \frac{\sqrt3}{2} = \frac23$ olduğundan ikinci değer de $\frac13$'tür.
:::

::: answer chk:ctm-dynkin
1. $h$ fonksiyonu $d = 1$ için $0$'da $C^2$ sınıfından değildir, $d \ge 2$ için ise $0$'da tanımlı değildir. $r > 0$ için $0$'ın yakınında kesilebilir.
2. $(1/2)^{3 - 2} = \frac12$'dir.
3. Hayır: sol taraf $1$, sağ taraf $0$'dır. Fonksiyon kompakt destekli değildir ve $\mathbb{E}[T_1] = \infty$'dur.
:::

## Alıştırmalar

::: solution exr:ctm-max-numbers
@cor:ctm-maximum gereğince ilk ikisi $2(1 - \Phi(1)) = 0.3173$ ve $2(1 - \Phi(\frac12)) = 0.6171$'dir. @eq:ctm-bridge gereğince sonuncusu $e^{-2} = 0.1353$'tür.
:::

::: solution exr:ctm-exit-numbers
Burada $\mu = 1$, $a = 2$ ve $b = 1$'dir. Demek ki $q = \frac{e^2 - 1}{e^2 - e^{-4}} = 0.8668$ ve $\mathbb{E}[\tau] = 3q - 1 = 1.6004$ olur. Sürüklenme olmadan $ab = 2$'dir.
:::

::: solution exr:ctm-one-martingale
@prop:ctm-wald önermesindeki gibi $e^{-2 \mu X_t}$'yi kullanın. $q e^{-2 \mu a} + (1 - q) e^{2 \mu b} = 1$ denklemi $\mu = 0$ için $0 = 0$ olur. Önce $1$ çıkarın ve $2 \mu$'ye bölün. O zaman $\mu \to 0$ limiti $-qa + (1 - q) b = 0$ verir ve bu, $B_t$ martingalinin denklemidir. $b \to \infty$ iken $\mu > 0$ ise $q \to 1$, $\mu < 0$ ise $q \to e^{2 \mu a}$ olur.
:::

::: solution exr:ctm-hitting
1. $F_n$ kümeleri kapalıdır ve artarak $G$'ye yakınsar, dolayısıyla $T_{F_n}$'ler azalır ve en az $T_G$'dir. $t > T_G$ ise $X_s \in G$ olan bir $s < t$ vardır. O zaman büyük $n$ için $X_s \in F_n$'dir, dolayısıyla $T_{F_n} < t$ olur. Demek ki $\{T_G < t\} = \bigcup_n \{T_{F_n} < t\} \in \mathcal{F}_t$ olur.
2. $[0, 1]$ üzerinde çakışan herhangi iki yolun ya ikisinin de $A$'da ya da ikisinin de $A$'nın dışında olduğu $A \subseteq \Omega$ kümelerinin sınıfını düşünün. Bu bir σ-cebirdir ve $u \le 1$ için $\{X_u \in C\}$'yi içerir, dolayısıyla $\mathcal{F}_1$'i içerir. $w(s) = s$ ve $w'(s) = 1 - \lvert s - 1 \rvert$ yolları $[0, 1]$ üzerinde çakışır. Ama $T_{(1, \infty)}(w) = 1$ ve $T_{(1, \infty)}(w') = \infty$'dur. Demek ki $\{T_{(1, \infty)} \le 1\} \notin \mathcal{F}_1$ olur.
:::

::: solution exr:ctm-drift-passage
1. $\tau_b$, $(-b, a)$'dan çıkış zamanı olsun. $b \to \infty$ iken $\tau_b$ artarak $T$'ye yakınsar, çünkü yol sınırlı aralıklar üzerinde sınırlıdır. @eq:ctm-drift-exit içindeki $q$ ile $\mu \, \mathbb{E}[\tau_b] = a - (a + b)(1 - q)$ ve $1 - q = \frac{1 - e^{-2 \mu a}}{e^{2 \mu b} - e^{-2 \mu a}}$'dır. Demek ki $(a + b)(1 - q) \to 0$ olur ve monoton yakınsaklık $\mathbb{E}[T] = a / \mu$ verir.
2. $\theta = \sqrt{\mu^2 + 2 \lambda} - \mu \ge 0$ olsun. O zaman $\theta \mu + \frac{\theta^2}{2} = \lambda$'dır, dolayısıyla $e^{\theta X_t - \lambda t} = e^{\theta B_t - \theta^2 t/2}$ bir martingaldir. $t \le T$ için en çok $e^{\theta a}$'dır ve hemen hemen kesin olarak $T < \infty$'dur. @cor:ctm-unbounded gereğince $1 = \mathbb{E}[e^{\theta a - \lambda T}]$ olur.
3. $\psi(\lambda) = -a(\sqrt{\mu^2 + 2 \lambda} - \mu)$ olsun. $\lambda \downarrow 0$ iken $\psi''(\lambda) = a (\mu^2 + 2 \lambda)^{-3/2}$, ilk iki momentin monoton yakınsaklığı gereğince, varyansa yakınsar. Demek ki $\operatorname{Var}(T) = a/\mu^3$ olur.
:::

::: solution exr:ctm-maximum-process
1. $M_t$'nin dağılımı $\lvert B_t \rvert$'nin dağılımıdır, dolayısıyla $\mathbb{E}[M_t] = \sqrt{2t/\pi}$ ve $\operatorname{Var}(M_t) = t (1 - \frac2\pi)$ olur.
2. $s \le t$ için $\hat B_s = B_{t-s} - B_t$ olsun. Bu, ortalaması $0$ ve kovaryansı $\min(s, s')$ olan bir Gauss sürecidir ve yolları süreklidir. Demek ki $[0, t]$ üzerinde bir Brown hareketidir ve $M_t - B_t = \max_{s \le t} \hat B_s$'nin dağılımı $\lvert B_t \rvert$'nin dağılımıdır.
3. 2\. madde gereğince $t = \mathbb{E}[(M_t - B_t)^2] = t - 2 \, \mathbb{E}[M_t B_t] + t$'dir, dolayısıyla $\mathbb{E}[M_t B_t] = \frac t2$ ve $\mathbb{E}[M_t (M_t - B_t)] = \frac t2$ olur. İki ortalamanın çarpımı $\frac{2t}{\pi} \ne \frac t2$'dir. Bağımsız değildirler.
:::

::: solution exr:ctm-cauchy
1. @prop:ctm-first-passage gereğince $T + T'$'nün dağılımı $T_2$'nin dağılımıdır; bu da $4 T_1$'in dağılımıdır. Aynı biçimde $n$ kopyanın ortalamasının dağılımı $\frac1n T_n$'nin dağılımıdır; bu da $n T_1$'in dağılımıdır. Ortalama, olasılıkta $\infty$'a ıraksar.
2. $T_a$, $X$'in bir fonksiyonudur, dolayısıyla $Y$'den bağımsızdır. Fubini teoremi gereğince ve $u = \frac1t$ ile $y$'deki yoğunluk şudur:
$$ \int_0^\infty \frac{e^{-y^2/(2t)}}{\sqrt{2 \pi t}} \cdot \frac{a \, e^{-a^2/(2t)}}{\sqrt{2 \pi t^3}} \, dt = \frac{a}{2 \pi} \int_0^\infty e^{-(a^2 + y^2) u/2} \, du = \frac{a}{\pi (a^2 + y^2)} . $$
:::

::: solution exr:ctm-next-zero
1. $t^{-1/2} B_{tu}$, $u \ge 0$, süreci bir Brown hareketidir. Ancak ve ancak bu sürecin $1$'den önceki son sıfırı $\frac st$'den küçükse $B$'nin $[s, t]$'de sıfırı yoktur. @prop:ctm-arcsine-last-zero önermesini kullanın.
2. $t > 1$ için $\{d_1 > t\}$, $[1, t]$'de sıfır olmadığını söyler. Demek ki $s = \frac1t$ ile $\mathbb{P}(1/d_1 < s) = \frac2\pi \arcsin \sqrt s$ olur ve $1/d_1$'in dağılımı arksinüs yasasıdır. $\arcsin x \ge x$ olduğundan $\mathbb{E}[d_1] \ge \int_1^\infty \frac2\pi t^{-1/2} \, dt = \infty$ olur. $d_1$, @prop:ctm-hitting-times ispatının $[1, t]$ üzerinde uygulanmasıyla, bir durma zamanıdır.
:::

::: solution exr:ctm-optional-ui
1. @prop:ctm-convergence gereğince $M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$'dir. @thm:ctm-optional-stopping gereğince $M_{\tau \wedge n} = \mathbb{E}[M_n \mid \mathcal{F}_{(\tau \wedge n)+}]$'dır, dolayısıyla $\mathbb{E} \lvert M_{\tau \wedge n} \rvert \le \mathbb{E} \lvert M_\infty \rvert$ olur ve $M_\tau$, Fatou lemması gereğince integrallenebilirdir. $A \in \mathcal{F}_{\tau+}$ ve $A_n = A \cap \{\tau < n\}$ olsun. Bu olay hem $\mathcal{F}_n$'dedir hem $\mathcal{F}_{(\tau \wedge n)+}$'dadır, dolayısıyla
$$ \mathbb{E}[M_\tau ; A_n] = \mathbb{E}[M_{\tau \wedge n} ; A_n] = \mathbb{E}[M_n ; A_n] = \mathbb{E}[M_\infty ; A_n] . $$
$n \to \infty$ alın ve iki tarafa da $\mathbb{E}[M_\infty ; A \cap \{\tau = \infty\}]$ ekleyin: $\mathbb{E}[M_\tau ; A] = \mathbb{E}[M_\infty ; A]$. Demek ki $M_\tau = \mathbb{E}[M_\infty \mid \mathcal{F}_{\tau+}]$'dır ve aynısı $\sigma$ için de geçerlidir. Kule kuralı iddiayı verir.
2. $s < t$ ve $A \in \mathcal{F}_s$ olsun. $A$ üzerinde $s$, dışında $t$ olan $\tau$ zamanı bir durma zamanıdır; $t$ sabiti de öyledir. Demek ki $\mathbb{E}[X_s ; A] + \mathbb{E}[X_t ; A^c] = \mathbb{E}[X_0] = \mathbb{E}[X_t]$ olur. Buradan $\mathbb{E}[X_s ; A] = \mathbb{E}[X_t ; A]$ çıkar.
:::

::: solution exr:ctm-not-strong
1. $\{X_s > 0\}$ üzerinde $X_t = X_s + t - s$'dir. $\{X_s = 0\} = \{\xi \ge s\}$ üzerinde $u \le s$ olan bütün $X_u$'lar $0$'dır, dolayısıyla $\mathcal{F}_s$ yalnızca bu olayı verir. Üstel dağılımın belleği yoktur, dolayısıyla orada $X_t$'nin dağılımı $\max(t - s - \xi, 0)$'ın dağılımıdır.
2. $\{\xi < t\} = \{X_t > 0\} \in \mathcal{F}_t$'dir. $X_\xi = 0$'dır ve her $u \ge 0$ için $X_{\xi + u} = u$'dur. $0$'dan yeni bir başlangıç ise üstel bir süre beklerdi.
3. Limit. $\tau_n > \xi$ için $X_{\tau_n}$ durumu pozitiftir ve gelecek $X_{\tau_n} + u$ doğrusudur. $n \to \infty$ iken durum $0$'a yakınsar, ama geleceğin dağılımı $0$ başlangıcı için olan dağılıma yakınsamaz. $B$ için olan ispatta $W^n$'nin dağılımı duruma bağlı değildir, dolayısıyla bu sorun ortaya çıkmaz.
:::

::: solution exr:ctm-two-levels
1. $T - T_a$, $W$'nin $-(a + b)$ olduğu ilk zamandır. $T_a$'dan bağımsızdır ve dağılımı $T_{a+b}$'nin dağılımıdır, dolayısıyla @prop:ctm-first-passage gereğince $T$'nin dağılımı $T_{2a+b}$'nin dağılımıdır. $T_a$'da yansıtılan yol $2a + b$'de ilk kez $T$ anında olur ve bu aynı sonucu verir.
2. $E$ ve $E'$, $B$'nin $t$ anına kadar sırasıyla $a$'ya ve $-a$'ya ulaştığı olaylar olsun. İkisinin de olasılığı $\mathbb{P}(M_t \ge a)$'dır ve ortadaki olay $E \cup E'$'dür. Bu, üst sınırı verir. $E \cap E'$ üzerinde yol, $t$ anına kadar bir düzeyden ötekine gider. $b = a$ ile 1. madde gereğince, iki sıralama için de hesaplanınca, $\mathbb{P}(E \cap E') \le 2 \, \mathbb{P}(M_t \ge 3a)$ olur.
3. $4 (1 - \Phi(1)) = 0.6346$ ve $4 (1 - \Phi(1)) - 4 (1 - \Phi(3)) = 0.6292$.
:::

::: solution exr:ctm-closest
1. Hemen hemen kesin olarak $\lvert B_t \rvert \to \infty$ olur, dolayısıyla infimuma ulaşılır. $0 < r < \lvert x \rvert$ için infimum, ancak ve ancak $S_r < \infty$ ise en çok $r$'dir ve bunun olasılığı $r / \lvert x \rvert$'tir.
2. $\tau = S_r \wedge S_R$ ve $q = \mathbb{P}_x(S_r < S_R)$ olsun. Yarıçapı $R$ olan diskin dışında kesilmiş $\lvert y \rvert^2$ için Dynkin formülü $2 \, \mathbb{E}_x[\tau] = \mathbb{E}_x \lvert B_\tau \rvert^2 - \lvert x \rvert^2 \ge (1 - q) R^2 - \lvert x \rvert^2$ verir. $1 - q = \frac{\ln \lvert x \rvert - \ln r}{\ln R - \ln r}$ olduğundan bu, $R$ ile birlikte $\infty$'a ıraksar ve $S_r \ge \tau$'dur.
3. @prop:ctm-recurrence önermesinin 2. maddesini $\{\lvert y \rvert < \frac1n\}$ ve $\{\lvert y \rvert > n\}$ açık kümeleri için kullanın.
:::

::: solution exr:ctm-hunt
1. Bu bir okuma görevidir. @thm:ctm-strong-markov teoremindeki zamanlarla ve $\mathcal{F}_{\tau+}$ σ-cebiriyle karşılaştırın.
2. Sabit tutulan $r$ için $(X_{r+t} - X_r)_t$ sürecinin artımları bağımsızdır ve dağılımları $X$'inkilerdir, dolayısıyla dağılımı $X$'in dağılımıdır. $\mathcal{F}_r$'den bağımsızdır: bağımsız artımlar gereğince, bütün $u_i \le r$ için $X_{u_1}, \ldots, X_{u_k}$'dan bağımsızdır ve böyle olaylar bir π-sistemi oluşturur. Demek ki @eq:ctm-strong-grid, $B$ yerine $X$ ile geçerlidir. Limitte $\tau_n > \tau$ ve $\tau_n \to \tau$'dur, dolayısıyla sağdan süreklilik $X_{\tau_n + t} - X_{\tau_n} \to X_{\tau + t} - X_\tau$ verir. İspatın geri kalanı değişmez.
3. $\{J \le t\} = \{N_t \ge 1\}$'dir, dolayısıyla $J$ bir durma zamanıdır. $J$'den sonra, $J$'den bağımsız yeni bir Poisson süreci başlar. $1$'den önceki son sıçrama, sıçrama yoksa $1$ değeriyle, bir durma zamanı değildir: $1$ anına kadar onu hiçbir sıçrama izlemez.
:::

::: solution exr:ctm-kakutani
1. $\sigma$, $U$'nun içindeki, merkezi $z$ olan bir kapalı diskten çıkış zamanı olsun. $\sigma$'dan sonraki yol, başlangıcı $B_\sigma$ olan bir Brown hareketidir ve $U$'dan aynı noktada çıkar. Demek ki güçlü Markov özelliği ve Fubini teoremi gereğince $\omega(z) = \mathbb{E}_z[\omega(B_\sigma)]$ olur. @prop:bmc-rotation gereğince $B_\sigma$ çember üzerinde düzgün dağılımlıdır. Yarıçaplar üzerinden ortalama almak, $\omega(z)$'nin $\omega$'nın disk üzerindeki ortalaması olduğunu gösterir. Yarıçapları aynı, merkezleri $z$ ve $z'$ olan diskler, alanı $z' \to z$ iken $0$'a yakınsayan bir küme kadar farklıdır ve $0 \le \omega \le 1$'dir. Demek ki $\omega$ süreklidir.
2. $\omega(z) = 0$ ise sürekli $\omega \ge 0$ fonksiyonunun $z$ çevresindeki bir disk üzerindeki ortalaması $0$'dır, dolayısıyla bu disk üzerinde $\omega = 0$'dır. Demek ki $\{\omega = 0\}$ açıktır. Süreklilik gereğince $U$'da kapalıdır. $U$ bağlantılı olduğundan bu küme ya boştur ya da $U$'dur.
3. @prop:ctm-recurrence gereğince $\omega(z) = \frac{\ln R - \ln \lvert z \rvert}{\ln R - \ln r}$'dir. $r \to 0$ iken $0$'a yakınsar: yol tek bir noktayı görmez.
4. Bu bir okuma görevidir. Biz $U$'nun sınırlı olduğunu varsayıyoruz, böylece @ex:ctm-ball gereğince $\mathbb{E}_z[\tau] < \infty$ olur.
:::

::: solution exr:ctm-compute
$6$ tohumuyla on sınıftaki oranlar şunlardır:

| sınıf | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| simülasyon | 0.2061 | 0.0912 | 0.0738 | 0.0665 | 0.0635 | 0.0642 | 0.0666 | 0.0741 | 0.0914 | 0.2028 |
| kesin | 0.2048 | 0.0903 | 0.0738 | 0.0669 | 0.0641 | 0.0641 | 0.0669 | 0.0738 | 0.0903 | 0.2048 |

Yalnızca işaret değişimleriyle birinci sınıf $0.2511$, sonuncusu $0.1636$ alır. İki ızgara anı arasındaki bir sıfır çifti işaret değişimi vermez. Demek ki son işaret değişimi fazla erken gelir ve soldaki sınıflar kazanır.
:::

::: solution exr:ctm-lean
Önerme, Mathlib'in `IsBrownianReal.neg` lemmasıdır. İspatı, sonlu boyutlu dağılımların aynı kovaryanslı Gauss dağılımları olduğunu ve $B$'nin yolları sürekliyse $-B$'ninkilerin de sürekli olduğunu kullanır.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (-B) P :=
  hB.neg
```
:::

::: solution exr:ctm-enlarge
$s_n \downarrow s$ olmak üzere $s < s_n < t$ olsun ve $A \in \mathcal{F}_{s+}$ olsun. O zaman $A \in \mathcal{F}_{s_n}$'dir, dolayısıyla $\mathbb{E}[M_t ; A] = \mathbb{E}[M_{s_n} ; A]$ olur. $M_{s_n} = \mathbb{E}[M_t \mid \mathcal{F}_{s_n}]$ değişkenleri düzgün integrallenebilirdir (@prop:mconv-cexp-ui) ve $M_s$'ye yakınsar, dolayısıyla $L^1$'de yakınsarlar. Demek ki $\mathbb{E}[M_t ; A] = \mathbb{E}[M_s ; A]$'dır ve $M_s$, $\mathcal{F}_{s+}$-ölçülebilirdir. $\bar{\mathcal{F}}_s$'nin bir kümesi böyle bir $A$'dan sıfır ölçülü bir küme kadar farklıdır ve bu, iki ortalamayı da değiştirmez.
:::

::: solution exr:ctm-second-moment
1. $s < t$ için $D = B_t - B_s$ olsun. $D$, $\mathcal{F}_s$'den bağımsızdır ve $\mathbb{E}[D^2] = t - s$, $\mathbb{E}[D^4] = 3 (t - s)^2$'dir. Demek ki $B_t^4 - 6 t B_t^2 + 3 t^2$'nin koşullu ortalaması şudur:
$$ B_s^4 + 6 (t - s) B_s^2 + 3 (t - s)^2 - 6t (B_s^2 + t - s) + 3 t^2 = B_s^4 - 6 s B_s^2 + 3 s^2 . $$
2. @prop:ctm-wald önermesindeki gibi $\mathbb{P}(\tau > n)$ en az geometrik hızla azalır, dolayısıyla $\mathbb{E}[\tau^2] < \infty$ olur. $\tau$'da durdurulan martingal mutlak değerce en çok $a^4 + 6 a^2 \tau + 3 \tau^2$'dir. Baskın yakınsaklık gereğince $a^4 - 6 a^2 \, \mathbb{E}[\tau] + 3 \, \mathbb{E}[\tau^2] = 0$ olur. $\mathbb{E}[\tau] = a^2$ ile bu, $\mathbb{E}[\tau^2] = \frac53 a^4$ ve $\operatorname{Var}(\tau) = \frac23 a^4$ verir.
:::
