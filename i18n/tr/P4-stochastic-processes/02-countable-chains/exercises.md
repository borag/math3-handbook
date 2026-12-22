---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/02-countable-chains/exercises.md
source_hash: "690bc3e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cmc-rain-spells-law {level=1}
@eq:cmc-rain-chain yağmur zincirinde bir yağışlı dönem, yağışlı günlerin maksimal bir serisidir.

1. Bir yağışlı dönemin uzunluğunun dağılımını ve ortalamasını bulun. Ortalamayı, kaydın $263$ tam yağışlı döneminin $1.97$ ortalamasıyla karşılaştırın.
2. Aynısını kuru dönemler için, $241$ tam kuru dönemin $7.17$ ortalamasıyla yapın.
3. Kaydın en uzun kuru dönemi $44$ gündür. Zincirin bir kuru döneminin $44$ gün ya da daha uzun olma olasılığını ve $241$ dönem arasında böyle dönemlerin beklenen sayısını bulun.
:::

::: exercise exr:cmc-walk-transient {level=1}
$p \ne \frac12$ ile $0 < p < 1$ ve $q = 1 - p$ olsun. $\mathbb{Z}$ üzerinde $P(x, x + 1) = p$ ve $P(x, x - 1) = q$ olan yürüyüş için $P^{2n}(0, 0) = \binom{2n}{n} (pq)^n \le (4pq)^n$ olduğunu gösterin. @thm:recurrence-criterion ile, güçlü yasa olmadan, yürüyüşün geçici olduğu sonucunu çıkarın.
:::

::: exercise exr:cmc-two-step {level=1}
$(X_n)$, @eq:cmc-rain-chain yağmur zinciri olsun. $Y_n = X_{2n}$'nin, matrisi $P^2$ olan bir Markov zinciri olduğunu gösterin. $P^2(0, 1)$ ve $P^2(1, 1)$ değerlerini bulun ve $Y$'nin durağan dağılımının $X$'inkiyle aynı olduğunu gösterin.
:::

::: exercise exr:cmc-finite-recurrent {level=1}
$P$, sonlu bir $S$ kümesi üzerinde bir zincir olsun.

1. En az bir durumun kalıcı olduğunu gösterin.
2. Her kapalı sınıfın kalıcı olduğunu gösterin.
3. @thm:cmc-positive-recurrence ve @thm:stationary-exists-unique ile, $S$ üzerindeki indirgenemez bir zincirin pozitif kalıcı olduğu sonucunu çıkarın.
:::

::: exercise exr:cmc-reflected-walk {level=2}
$P$, @eq:cmc-reflected-walk yansıtılmış yürüyüşü olsun.

1. $p > \frac12$ olsun. @prop:cmc-transient-invariant önermesindeki $\mathbb{Z}$ üzerindeki yürüyüşü aynı adımlarla çalıştırın. Yansıtılmış yürüyüşün en az o kadar yüksekte olduğunu gösterin ve geçici olduğu sonucunu çıkarın.
2. $p = \frac12$ olsun ve $(S_n)$, $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş olsun. $x \ge 0$ için $g(x) = x$ ve $x < 0$ için $g(x) = -1 - x$ alın. $g(S_n)$'nin yansıtılmış yürüyüş olduğunu gösterin.
3. $p = \frac12$ için yansıtılmış yürüyüşün kalıcı olduğu ve sayma ölçüsünün değişmez olduğu sonucunu çıkarın. Yürüyüşün sıfır kalıcı olduğunu gösterin.
:::

::: exercise exr:cmc-ehrenfest {level=3 source=ehrenfest1907}
$N$ toplu Ehrenfest zincirinde durum, birinci torbadaki topların sayısıdır. Her adımda $N$ toptan biri düzgün dağılımla seçilir ve öteki torbaya taşınır. Durağan dağılımı $\pi(k) = \binom{N}{k} 2^{-N}$'dir (@ex:markov-ehrenfest-stationary).

1. $N$ çift sayı olmak üzere, $N$'ye ve $N/2$'ye ortalama dönüş zamanlarını bulun.
2. $N = 10$ için bunları, $10$'a $3000$ dönüş üzerinden simüle edilmiş $1023.0$ ve $5$'e $10^5$ dönüş üzerinden simüle edilmiş $4.06$ ortalamalarıyla karşılaştırın.
3. $N = 100$ ve saniyede bir adım için $N$'ye ortalama dönüş zamanı kaç yıldır?
:::

::: exercise exr:cmc-dry-counter {level=2}
$(X_n)$, yağışlı bir günden başlayan, yani $X_0 = 1$ olan yağmur zinciri olsun ve $Z_n$, son yağışlı günden bu yana geçen kuru günlerin sayısı olsun; $n$ günü yağışlı olduğunda $Z_n = 0$'dır.

1. $(Z_n)$'nin $\mathbb{N}$ üzerinde, $P(0, 0) = 1 - b$, $P(0, 1) = b$ ve $k \ge 1$ için $P(k, 0) = a$ ve $P(k, k + 1) = 1 - a$ olan bir Markov zinciri olduğunu gösterin.
2. Durağan dağılımını bulun ve $\pi(0) = 269/1343$ olduğunu kontrol edin.
3. $Z_n$'nin durağan ortalamasını bulun.
:::

::: exercise exr:cmc-all-invariant {level=2}
@prop:cmc-transient-invariant önermesindeki $\mathbb{Z}$ üzerindeki yürüyüş için, $p \ne \frac12$ ile, her değişmez ölçünün, $\alpha, \beta \ge 0$ olmak üzere, $\alpha \lambda_1 + \beta \lambda_2$ olduğunu gösterin. $p = \frac12$ için ne değişir?
:::

::: exercise exr:cmc-lazy {level=2}
$P$, $S$ üzerinde indirgenemez olsun.

1. Bir $x$ için $P(x, x) > 0$ ise $P$'nin aperiyodik olduğunu gösterin.
2. $Q = \frac12 (I + P)$ olsun. $Q$'nun indirgenemez ve aperiyodik olduğunu ve ancak ve ancak $\pi P = \pi$ ise $\pi Q = \pi$ olduğunu gösterin.
3. $P$ pozitif kalıcı olsun ve durağan dağılımı $\pi$ olsun. $P$ periyodik olduğunda da, bütün $x, y$'ler için $Q^n(x, y) \to \pi(y)$ olduğu sonucunu çıkarın.
:::

::: exercise exr:cmc-descent {level=2}
$P$, $p < \frac12$ olan @eq:cmc-reflected-walk yansıtılmış yürüyüşü ve $k \ge 1$ olsun.

1. $k$'den başlayan yürüyüşün, $\tau_0$'dan önce, $\mathbb{Z}$ üzerinde aynı adımları atan yürüyüş gibi hareket ettiğini gösterin.
2. $\mathbb{E}_k[\tau_0] = k / (1 - 2p)$ olduğunu göstermek için Wald özdeşliğini (@thm:mart-wald) kullanın.
3. Bunun @eq:cmc-reflected-m0 ile ve @pit:cmc-slow-start içindeki $200$ adımla uyuştuğunu kontrol edin.
:::

::: exercise exr:cmc-pairs {level=3}
$P$, $S$ üzerinde indirgenemez ve pozitif kalıcı olsun, durağan dağılımı $\pi$ olsun ve $S_2 = \{(x, y) : P(x, y) > 0\}$ olsun.

1. $Y_k = (X_k, X_{k+1})$'in $S_2$ üzerinde, durağan dağılımı $\pi_2(x, y) = \pi(x) P(x, y)$ olan indirgenemez bir zincir olduğunu gösterin.
2. Sınırlı her $g$ için, her başlangıçtan, hemen hemen kesin olarak $\frac1n \sum_{k < n} g(X_k, X_{k+1}) \to \sum_{x, y} \pi(x) P(x, y) \, g(x, y)$ olduğu sonucunu çıkarın.
3. $N_n(x, y)$, $x$'ten $y$'ye $k < n$ adımlarını saysın ve $N_n(x) = \sum_y N_n(x, y)$ olsun. $N_n(x, y) / N_n(x) \to P(x, y)$ olduğunu gösterin. Bunun neden @sec:cmc-opening kısmındaki $a$ ve $b$ kestirimlerini haklı çıkardığını açıklayın.
4. Yağmur zinciri için $\pi_2(0, 0)$'ı, kaydın $2678$ ikilisi arasında kuru ikililerin oranıyla karşılaştırın. Bu uyuşma neden modelin bir testi değildir?
:::

::: exercise exr:cmc-birth-death-recurrence {level=3}
$P$, $k \ge 0$ için $p_k > 0$ ve $k \ge 1$ için $q_k > 0$ olan @eq:cmc-birth-death doğum-ölüm zinciri olsun. $\rho_0 = 1$ ve $\rho_j = \prod_{i=1}^{j} q_i / p_i$ olsun.

1. $\varphi(k) = \sum_{j < k} \rho_j$ olsun. $k \ge 1$ için $P\varphi(k) = \varphi(k)$ olduğunu gösterin.
2. $0 < k < n$ olsun. $\mathbb{P}_k(\tau_0 < \tau_n) = 1 - \varphi(k) / \varphi(n)$ olduğunu gösterin.
3. Zincirin ancak ve ancak $\sum_j \rho_j = \infty$ ise kalıcı olduğu sonucunu çıkarın.
4. Bunu yansıtılmış yürüyüşe uygulayın ve @exr:cmc-reflected-walk ile karşılaştırın.
:::

::: exercise exr:cmc-product-walks {level=3}
$X^1, X^2, X^3$, $\mathbb{Z}$ üzerinde $0$'dan başlayan bağımsız basit rastgele yürüyüşler ve $u_n = \binom{2n}{n} 4^{-n}$ olsun.

1. $(X^1_n, X^2_n)$'nin $\mathbb{Z}^2$ üzerinde bir Markov zinciri olduğunu ve $2n$ anında $(0, 0)$'da olma olasılığının $u_n^2$ olduğunu gösterin.
2. Zincirin kendi sınıfı üzerinde kalıcı olduğunu göstermek için @eq:cmc-srw-tail sonucunu kullanın.
3. $(X^1_n, X^2_n, X^3_n)$'nin geçici olduğunu gösterin.
4. İkili zinciri $\mathbb{Z}^2$ üzerinde indirgenemez değildir. $(0, 0)$'ın sınıfını bulun.
5. İkili zincirinin bu sınıf üzerinde indirgenemez ve sıfır kalıcı olduğunu, ama onun bağımsız iki kopyasının çarpım zincirinin geçici olduğunu gösterin. Demek ki iki sıfır kalıcı zincirin çarpımı geçici olabilir.
:::

::: exercise exr:cmc-ratio-limit {level=3}
$P$ indirgenemez ve kalıcı, pozitif ya da sıfır kalıcı, olsun ve $x$'i sabitleyin. $V_y(n)$, $X_k = y$ olan $k < n$ anlarını saysın.

1. @eq:cmc-excursion-measure gezinti ölçüsüyle, $\mathbb{P}_x$-hemen hemen kesin olarak $V_y(n) / V_x(n) \to \mu_x(y)$ olduğunu gösterin.
2. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş için, $V_y(n) / n \to 0$ olduğu hâlde, her $y$ için $V_y(n) / V_0(n) \to 1$ olduğu sonucunu çıkarın.
3. $P$ sıfır kalıcı olsun. Madde 1'den, @prop:slaw-infinite-mean olmadan, $\mathbb{P}_x$-hemen hemen kesin olarak $V_x(n)/n \to 0$ olduğu sonucunu çıkarın.
:::

::: exercise exr:cmc-doeblin1938 {level=4 source=doeblin1938}
Sonlu zincirler için bağlaşım akıl yürütmesi genellikle Doeblin'e atfedilir [@doeblin1938]. $P$, durağan dağılımı $\pi$ olan, sonlu bir küme üzerinde bir zincir olsun ve bir $P^m$ kuvvetinin bütün elemanlarının pozitif olduğunu varsayın. Zincirin, biri $x$'ten, biri $\pi$'den başlayan iki kopyasını, ilk kez buluşana kadar bağımsız, sonra birlikte çalıştırın. Bir $\varepsilon > 0$ için $d_{TV}(P^n(x, \cdot), \pi) \le (1 - \varepsilon)^{\lfloor n/m \rfloor}$ olduğunu ispatlayın. İspatın hangi adımı sonlu bir durum uzayına ihtiyaç duyar ve @thm:cmc-convergence teoreminin ispatı onun yerine ne kullanır?
:::

::: exercise exr:cmc-kac1947 {level=4 source=kac1947}
Bu alıştırmanın formülü Kac'a aittir [@kac1947]. $X_0, X_1, \ldots$, sayılabilir bir $S$ kümesinde değer alan durağan bir dizi ve $A \subseteq S$, $\mathbb{P}(X_0 \in A) > 0$ olan bir küme olsun. Hemen hemen her yolun $A$'yı ziyaret ettiğini varsayın. $r = \min\{n \ge 1 : X_n \in A\}$ olsun.

1. $\mathbb{E}[r \mid X_0 \in A] = 1/\mathbb{P}(X_0 \in A)$ olduğunu ispatlayın. $b_n = \mathbb{P}(X_0 \notin A, \ldots, X_{n-1} \notin A)$'yı kullanın.
2. Hemen hemen her yolun $A$'yı ziyaret ettiği varsayımı olmadan formülün geçersiz olduğunu gösterin. $A = \{1\}$ ile, sabit $0$ ve $1$ dizilerinin eşit olasılıklı bir karışımını kullanın.
3. @eq:cmc-kac sonucunu çıkarın ve formülü @exr:cmc-ehrenfest alıştırmasına uygulayın.
:::

::: exercise exr:cmc-winters-compute {level=2 compute=true}
$a = 269/2148$ ve $b = \frac12$ ile `examples/P4/chains` içindeki `SimulateWinters`, `Spells` ve `Mean` fonksiyonlarını kullanın. Kaydın her biri $90$ ya da $91$ gün olan $30$ kışının uzunluklarını alın.

1. $11$ tohumuyla $30$ kıştan oluşan $1000$ küme çekin ve her kümedeki tam kuru dönemlerin ortalamasını bulun. Bu $1000$ sayının ortalamasını ve standart sapmasını bulun.
2. Ortalaması en çok $7.17$ olan kümelerin oranını bulun. Kayıt model için olağan dışı mıdır?
3. Tam kuru dönemlerin ortalamasının neden $1/a$'dan küçük olduğunu açıklayın.
:::

::: exercise exr:cmc-lean-reversible {level=2 lean=true}
Mathlib, tersinir bir çekirdeği `ProbabilityTheory.Kernel.IsReversible` olarak tanımlar ve tersinir bir ölçünün değişmez olduğunu `Kernel.IsReversible.invariant` ile ispatlar. Bu, çekirdekler için @prop:detailed-balance-stationary önermesidir. Tersinir bir ölçünün iki adımlık çekirdek için değişmez olduğunu ispatlayın ve değişmezliği bir integral olarak yazın.

```lean
import Mathlib.Probability.Kernel.Invariance
open MeasureTheory ProbabilityTheory

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) : (κ ∘ₖ κ).Invariant π := by
  sorry

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) (s : Set α) (hs : MeasurableSet s) : ∫⁻ x, κ x s ∂π = π s := by
  sorry
```
:::
