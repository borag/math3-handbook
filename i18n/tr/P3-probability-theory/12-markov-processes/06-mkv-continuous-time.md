---
title: Sürekli zamanlı zincirler
source: content/P3-probability-theory/12-markov-processes/06-mkv-continuous-time.md
source_hash: "4bdeb45e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir molekül $1$, $2$ ve $3$ olmak üzere üç biçim arasında geçiş yapıyor. $1$ biçiminde iken $2$ biçimine $2$ hızıyla, $3$ biçimine $1$ hızıyla dönüşüyor. Bu yüzden @prop:mkv-superposition gereğince hızı $3$ olan üstel bir süre bekler, sonra $\frac23$ olasılıkla $2$'ye, $\frac13$ olasılıkla $3$'e gider. Öbür biçimler de aynı şekilde işler; hızlar şu matrisin satırlarındadır:
$$ Q = \begin{pmatrix} -3 & 2 & 1 \\ 1 & -2 & 1 \\ 1 & 2 & -3 \end{pmatrix} . $$ {#eq:mkv-q3}
Go dilindeki `Gillespie` fonksiyonu bu kuralı $10^4$ zamanına kadar $7$ tohumuyla çalıştırır. Molekül $24\,902$ sıçrama yapar ve zamanın $0.2513$, $0.5007$ ve $0.2480$ kadarını üç biçimde geçirir. Bu değerler $\frac14$, $\frac12$ ve $\frac14$'e yakındır.

::: definition def:mkv-q-matrix (Q-matrisi)
$S$ sayılabilir bir küme olsun. $S$ üzerinde bir **Q-matrisi** (Q-matrix), $x \ne y$ için $q(x, y) \ge 0$ ve her $x$ için $\sum_y q(x, y) = 0$ olan $Q = (q(x, y))_{x, y \in S}$ matrisidir. $q(x) = -q(x, x) = \sum_{y \ne x} q(x, y)$ sayısı $x$'ten ayrılma hızıdır ve sonludur.
:::

::: definition def:mkv-jump-chain (Sıçrama zinciri ve kalma süreleri)
$Q$'nun sıçrama matrisinin elemanları, $q(x) > 0$ iken $y \ne x$ için $\Pi(x, y) = q(x, y) / q(x)$ ve $\Pi(x, x) = 0$'dır; $q(x) = 0$ iken $\Pi(x, x) = 1$'dir. $\Pi$ matrisli bir Markov zinciri $(Y_n)$, $Q$'nun bir **sıçrama zinciri**dir (jump chain). $E_1, E_2, \ldots$ kendi aralarında bağımsız, $\operatorname{Exp}(1)$ dağılımlı ve $(Y_n)$'den bağımsız olsun. $Y_{n-1}$ durumundaki **kalma süresi** (holding time) $S_n = E_n / q(Y_{n-1})$'dir; $q(Y_{n-1}) = 0$ ise $S_n = \infty$'dur.
:::

Yani $Y_{n-1} = x$ verildiğinde $S_n$'nin dağılımı $\operatorname{Exp}(q(x))$'tir. Sıçrama zamanları $J_0 = 0$ ve $J_n = S_1 + \cdots + S_n$'dir.

::: definition def:mkv-continuous-chain (Sürekli zamanlı Markov zinciri)
$Q$, sonlu bir $S$ kümesi üzerinde bir Q-matrisi olsun; $(Y_n)$ ve $(S_n)$ @def:mkv-jump-chain içindeki gibi olsun ve $Y_0 \sim \mu$ olsun. Şu süreç
$$ X_t = Y_n \quad \text{şu değerler için: } J_n \le t < J_{n+1} $$
Q-matrisi $Q$ ve başlangıç dağılımı $\mu$ olan **sürekli zamanlı Markov zinciri**dir (Markov chain in continuous time).
:::

$S_n \ge E_n / \max_x q(x)$ olduğundan ve güçlü yasa gereğince $\sum_n E_n = \infty$ olduğundan, $J_n \to \infty$ olur ve $X_t$ her $t$ için tanımlıdır. Sonsuz bir kümede sıçramalar sonlu bir zamandan önce yığılabilir; o zaman daha fazla özen gerekir [@norris1997, Bölüm 2]. Bu kurulum Gillespie algoritmasıdır [@gillespie1977].

::: algorithm alg:mkv-gillespie (Q-matrisinden sürekli zamanlı bir zincir)
```go file=examples/P3/markov/markov.go region=gillespie
// Gillespie runs the chain in continuous time with the Q-matrix q from the
// state x0 up to the time T. In the state x it waits an exponential time of
// rate -q[x][x], then jumps to y with probability q[x][y] / (-q[x][x]). The
// result holds the jump times (from 0) and the states entered at them.
func Gillespie(rng *rand.Rand, q [][]float64, x0 int, T float64) (times []float64, states []int) {
    t, x := 0.0, x0
    times, states = []float64{0}, []int{x0}
    for {
        rate := -q[x][x]
        if rate <= 0 {
            return times, states
        }
        t += rng.ExpFloat64() / rate
        if t > T {
            return times, states
        }
        u := rng.Float64() * rate
        y := -1
        for z, r := range q[x] {
            if z == x || r <= 0 {
                continue
            }
            y = z
            u -= r
            if u < 0 {
                break
            }
        }
        x = y
        times = append(times, t)
        states = append(states, x)
    }
}

```
:::

@fig:mkv-q-matrix, @eq:mkv-q3 zincirini bir çizge olarak çizer ve onu çalıştırır.

::: figure fig:mkv-q-matrix {fig=p3-mkv-q-matrix width=1.0 panels=2}
Q-matrisi @eq:mkv-q3 olan zincir. (a) Her $q(x, y) > 0$ hızı için $x$'ten $y$'ye bir okla gösterilen üç durum. (b) numpy tohumu $7$ ile $1$ durumundan $5$ zamanına kadar bir yol. Kalma süreleri üsteldir ve sıçramalar sıçrama matrisini izler.
:::

## Matris üsteli

::: theorem thm:mkv-matrix-exponential (Geçiş olasılıkları $e^{tQ}$'dur)
$(X_t)$, sonlu bir $S$ kümesi üzerinde Q-matrisi $Q$ olan sürekli zamanlı bir Markov zinciri olsun. O zaman
$$ \mathbb{P}_x(X_t = y) = \big(e^{tQ}\big)(x, y) \quad \text{şu değerlerin hepsi için: } x, y \in S \text{ ve } t \ge 0 . $$
Yani $P(t) = e^{tQ}$ bir stokastik matristir ve $P(s + t) = P(s) P(t)$'dir.
:::

::: proof
$p_t(x, y) = \mathbb{P}_x(X_t = y)$ olsun. $q(x) = 0$ ise her $t$ için $X_t = x$'tir ve $Q$'nun $x$ satırı $0$'dır, dolayısıyla $e^{tQ}$'nun $x$ satırı $I$'nın satırıdır. $q(x) > 0$ olsun ve ilk sıçrama $J_1 = E_1 / q(x)$ anında ayıralım. $\{J_1 > t\}$ üzerinde $X_t = x$'tir ve $\mathbb{P}_x(J_1 > t) = e^{-q(x) t}$'dir. $J_1$'den sonra süreç, aynı kuralla $(Y_1, Y_2, \ldots)$ ve $(E_2, E_3, \ldots)$ ile kurulur. $(Y_n)$'nin $1$ anındaki Markov özelliği ve $E_n$'lerin bağımsızlığı gereğince, $Y_1 = z$ verildiğinde bu süreç $z$'den başlayan zincirdir ve $J_1$'den bağımsızdır. Böylece
$$ p_t(x, y) = e^{-q(x) t} \, \mathbf{1}_{\{x = y\}} + \int_0^t q(x) e^{-q(x) s} \sum_{z \ne x} \Pi(x, z) \, p_{t-s}(z, y) \, ds . $$
$u = t - s$ yazın, $q(x) \Pi(x, z) = q(x, z)$ eşitliğini kullanın ve $e^{q(x) t}$ ile çarpın:
$$ e^{q(x) t} p_t(x, y) = \mathbf{1}_{\{x = y\}} + \int_0^t e^{q(x) u} \sum_{z \ne x} q(x, z) \, p_u(z, y) \, du . $$
İntegrant sınırlıdır, bu yüzden sağ taraf $t$'de süreklidir. Böylece $p_t$ süreklidir, integrant süreklidir ve sağ taraf türevlenebilirdir. Türev şunu verir:
$$ \frac{d}{dt} p_t(x, y) = -q(x) p_t(x, y) + \sum_{z \ne x} q(x, z) \, p_t(z, y) = \big(Q P(t)\big)(x, y) . $$
Yani $P(0) = I$ iken $P'(t) = Q P(t)$'dir. O zaman $\frac{d}{dt}\big(e^{-tQ} P(t)\big) = e^{-tQ}\big(-Q P(t) + Q P(t)\big) = 0$ olur, dolayısıyla $e^{-tQ} P(t) = I$ ve $P(t) = e^{tQ}$'dir (A1, Bölüm 9). $P(t)$'nin satırları dağılımdır ve $e^{(s+t)Q} = e^{sQ} e^{tQ}$'dir.
:::

::: proposition prop:mkv-forward-backward (İleri ve geri denklemler)
Sonlu bir kümede $P(t) = e^{tQ}$, $P(0) = I$ ile $P'(t) = Q P(t)$ geri denklemini ve $P'(t) = P(t) Q$ ileri denklemini sağlar. Bir $\pi$ dağılımı, ancak ve ancak $\pi Q = 0$ ise her $t \ge 0$ için $\pi P(t) = \pi$ koşulunu sağlar.
:::

::: proof
$e^{tQ} = \sum_n t^n Q^n / n!$ serisi terim terim türevlenebilir ve $Q$ her $Q^n$ ile değişmelidir, dolayısıyla $P' = QP = PQ$'dur. $\pi Q = 0$ ise $\frac{d}{dt} \pi P(t) = \pi Q P(t) = 0$ olur, yani $\pi P(t) = \pi P(0) = \pi$'dir. Her $t$ için $\pi P(t) = \pi$ ise $t = 0$ anındaki türev $\pi Q = 0$ verir.
:::

Geri denklem ilk sıçramadan geldi. İleri denklem ise $t$'den önceki son sıçramadan gelir: $\frac{d}{dt} p_t(x, y) = \sum_z p_t(x, z) q(z, y)$, yani $y$'ye giren akış eksi ondan çıkan akış. Kolmogorov iki denklemi de 1931'de yazdı [@kolmogorov1931b].

@eq:mkv-q3 için $\pi = (\frac14, \frac12, \frac14)$, $\pi Q = 0$ denklemini çözer. $\Pi_\infty$, üç satırı da $\pi$'ye eşit olan matris olsun. O zaman $Q = 4(\Pi_\infty - I)$ ve $\Pi_\infty^2 = \Pi_\infty$'dir, dolayısıyla
$$ e^{tQ} = e^{-4t} e^{4t \Pi_\infty} = e^{-4t}\big(I + (e^{4t} - 1) \Pi_\infty\big) = \Pi_\infty + e^{-4t}(I - \Pi_\infty) . $$
Örneğin $\mathbb{P}_1(X_t = 1) = \frac14 + \frac34 e^{-4t}$'dür. Go dilindeki `ExpQ` fonksiyonu $e^{tQ}$'yu ölçekleme ve kare alma ile hesaplar. İlk satırı $t = 0.5$ için $(0.3515, 0.4323, 0.2162)$, $t = 2$ için $(0.2503, 0.4998, 0.2499)$'dur. `TransitionAt` fonksiyonu $1$ durumundan başlayan $10^5$ zinciri $8$ tohumuyla $0.5$ zamanına kadar çalıştırır ve $0.3511$, $0.4335$ ve $0.2155$ oranlarını bulur. @fig:mkv-matrix-exponential ilk satırı $t$'ye karşı çizer.

::: figure fig:mkv-matrix-exponential {fig=p3-mkv-matrix-exponential width=0.62}
@eq:mkv-q3 için $e^{tQ}$'nun ilk satırı: $y = 1, 2, 3$ ve $t \le 1.5$ için $\mathbb{P}_1(X_t = y)$ eğrileri. Eğriler $e^{-4t}$ hızıyla $\frac14$, $\frac12$ ve $\frac14$'e yakınsar. Noktalar, $1$ durumundan başlayan zincirin numpy tohumu $8$ ile yapılan $4000$ çalıştırmasının oranlarıdır.
:::

Yakınsama, her durumdan her duruma gidebilen her sonlu zincir için geçerlidir. $Q$ böyle bir Q-matrisi olsun ve $c = \max_x q(x)$ olsun. $Q + cI$ matrisinin negatif elemanı yoktur ve $e^{hQ} = e^{-ch} \sum_n h^n (Q + cI)^n / n!$'dir. Dolayısıyla her $h > 0$ için $P(h)$'nin bütün elemanları pozitiftir. P1, @thm:stationary-exists-unique ve @thm:markov-convergence gereğince, $P(h)$ matrisli $X_0, X_h, X_{2h}, \ldots$ zincirinin tek bir durağan dağılımı $\pi$ vardır ve $P(nh) \to \Pi_\infty$'dir; burada $\Pi_\infty$ satırları $\pi$'ye eşit olan matristir. $0 \le s < h$ olmak üzere $t = nh + s$ için $P(s) \Pi_\infty = \Pi_\infty$ olduğundan $P(t) - \Pi_\infty = P(s)\big(P(nh) - \Pi_\infty\big)$'dir. Böylece $t \to \infty$ iken $P(t)(x, y) \to \pi(y)$'dir. $P(t)$ ve $P(h)$ değişmeli olduğundan $\pi P(t)$, $P(h)$ için durağandır, dolayısıyla $\pi P(t) = \pi$ ve @prop:mkv-forward-backward gereğince $\pi Q = 0$'dır. $\pi' Q = 0$ olan her dağılım için $\pi' P(h) = \pi'$'dir, yani $\pi' = \pi$.

## Doğum-ölüm zincirleri

$S = \{0, 1, 2, \ldots\}$ ya da $\{0, \ldots, N\}$ üzerinde bir **doğum-ölüm zinciri** (birth and death chain) yalnızca bir komşuya geçer. Hızları $q(k, k + 1) = \lambda_k$ ve $q(k, k - 1) = \mu_k$'dır; $\mu_0 = 0$'dır ve $\{0, \ldots, N\}$ üzerinde $\lambda_N = 0$'dır. Köşegen dışındaki bütün öbür hızlar $0$'dır. Sonsuz bir $S$ üzerinde, her biri en çok üç terimli olan $\sum_x \pi(x) q(x, y) = 0$ denklemleri için $\pi Q = 0$ yazarız.

::: proposition prop:mkv-birth-death-stationary (Doğum-ölüm zincirlerinin durağan dağılımları)
$S$ içindeki her $k \ge 1$ için $\mu_k > 0$ olsun. $S$ üzerindeki bir $\pi$ dağılımı, ancak ve ancak
$$ \pi(k) \lambda_k = \pi(k + 1) \mu_{k+1} \quad \text{şu koşulu sağlayan her } k \text{ için: } k + 1 \in S , $$ {#eq:mkv-detailed-balance}
yani $\pi(k) = \pi(0) \prod_{j=1}^{k} \lambda_{j-1} / \mu_j$ ise $\pi Q = 0$ koşulunu sağlar. Dolayısıyla böyle bir dağılım ancak ve ancak $\sum_k \prod_{j=1}^{k} \lambda_{j-1} / \mu_j < \infty$ ise vardır ve o zaman tektir.
:::

::: proof
$\pi Q = 0$ denkleminin $0$ sütunu $-\pi(0) \lambda_0 + \pi(1) \mu_1 = 0$ biçimindedir; bu, $k = 0$ için @eq:mkv-detailed-balance eşitliğidir. $k \ge 1$ sütunu şöyledir:
$$ \pi(k - 1) \lambda_{k-1} - \pi(k) (\lambda_k + \mu_k) + \pi(k + 1) \mu_{k+1} = 0 . $$
@eq:mkv-detailed-balance $k - 1$ için geçerliyse, birinci terim $\pi(k) \mu_k$'yi götürür ve geriye $k$ için @eq:mkv-detailed-balance kalır. Böylece tümevarımla $\pi Q = 0$, @eq:mkv-detailed-balance eşitliğini verir. Tersine, $k - 1$ ve $k$ için @eq:mkv-detailed-balance, $k$ sütununu verir. Çarpım formülü bunlardan çıkar ve $\pi(0)$, $\sum_k \pi(k) = 1$ ile belirlenir.
:::

@eq:mkv-detailed-balance, $k$'den $k + 1$'e akışın geri akışa eşit olduğunu söyler; bu, P1, @def:reversible-chain içindeki ayrıntılı denge gibidir.

::: check chk:mkv-continuous-time
1. @eq:mkv-q3 için sıçrama matrisini yazın ve her durumdaki ortalama kalma süresini bulun.
2. $e^{tQ} = \Pi_\infty + e^{-4t}(I - \Pi_\infty)$ eşitliğinden $\mathbb{P}_1(X_t = 2)$'yi bulun ve $t = 0.5$ için $0.4323$ değeriyle kontrol edin.
3. @eq:mkv-q3 için $\tilde\pi(x) = \pi(x) q(x) / \sum_z \pi(z) q(z)$ dağılımının sıçrama matrisi için durağan olduğunu gösterin. Sıçramaların hangi kesri $2$ biçimine gider ve bu neden $\frac12$'den küçüktür?
:::
