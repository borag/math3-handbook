---
title: Çözümler
source: content/P3-probability-theory/10-martingales/solutions.md
source_hash: "c585c002"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mart-fair-games
1. K (kazanç, Y: yenilgi) olasılığı $\frac12$, YK olasılığı $\frac14$ ve YYK olasılığı $\frac18$ ile her biri $1$ kazandırır. Olasılığı $\frac18$ olan YYY ise $1 + 2 + 4 = 7$ kaybettirir. Ortalama kazanç $\frac78 - \frac78 = 0$'dır.
2. $\{\tau > n\}$ üzerinde yürüyüş en çok $0$'dadır ve $\mathbb{E}[S_n \mathbf{1}\{\tau > n\}] = -\mathbb{P}(\tau \le n)$ olur, bu da $-1$'e yakınsar. $\mathbb{P}(\tau > n) \to 0$ olduğundan, yürüyüş bu olay üzerinde ortalamada $0$'ın çok altındadır.
:::

::: answer chk:mart-martingales
1. $\mathbb{E}[\xi] = \mathbb{E}[\xi^3] = 0$ ve $\mathbb{E}[\xi^2] = 1$ olduğundan $\mathbb{E}[(S_n + \xi)^3 \mid \mathcal{F}_n] = S_n^3 + 3 S_n$ bulunur. Böylece $\mathbb{E}[S_{n+1}^3 - 3(n + 1) S_{n+1} \mid \mathcal{F}_n] = S_n^3 - 3n S_n$ olur ve bu bir martingaldir. $\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$ olduğundan $S_n^2$ bir alt martingaldir, martingal değildir.
2. İlk $k$ atıştaki tura sayısına $H_k$ deyin. O zaman $X_k = H_k + \frac{3 - k}{2}$ olur. Yani $X_2 = H_2 + \frac12$, $X_1 = H_1 + 1$ ve $X_0 = \frac32$.
3. $\mathbb{E}[X_n] = \mathbb{E}[X_0] = 0$ ve $X_n \ge 0$ olduğundan hemen hemen kesin olarak $X_n = 0$ olur.
:::

::: answer chk:mart-transforms
1. $\mathbf{1}\{X_{n-1} > 0\}$ değişkeni $\mathcal{F}_{n-1}$-ölçülebilirdir, dolayısıyla öngörülebilirdir. $\mathbf{1}\{X_{n+1} > X_n\}$ geleceğe bağlıdır ve genel olarak uyarlanmış bile değildir.
2. $X_k^2 - X_{k-1}^2 = 2 X_{k-1} (X_k - X_{k-1}) + (X_k - X_{k-1})^2$ eşitliğini $k \le n$ üzerinden toplayın. Adil yürüyüşte artımların kareleri $1$'dir ve $(H \cdot S)_n = \frac12 (S_n^2 - n)$ olur.
:::

::: answer chk:mart-stopping
1. $\{\tau + 1 = n\} = \{\tau = n - 1\} \in \mathcal{F}_{n-1} \subseteq \mathcal{F}_n$ olduğundan $\tau + 1$ bir durma zamanıdır. $\{\tau - 1 = n\} = \{\tau = n + 1\}$ kümesi $\mathcal{F}_{n+1}$ içindedir ama genel olarak $\mathcal{F}_n$ içinde değildir. Adil yürüyüşün ilk kez $1$'de olduğu $\tau$ zamanı için $\tau - 1$ bir durma zamanı değildir.
2. Hayır. Son zamanın $n$ olması olayı $X_{n+1}, \ldots, X_{10} \notin B$ koşulunu ister ve bu koşul $n$ zamanında bilinmez. @exr:mart-hit-time bir örnek verir.
3. $\{\tau \le \sigma\} \cap \{\tau = n\} = \{\tau = n\} \cap \{\sigma \le n - 1\}^c \in \mathcal{F}_n$.
:::

::: answer chk:mart-optional-stopping
1. Durdurulmuş yürüyüş sınırlıdır, bu yüzden $0 = b \, \mathbb{P}(S_\tau = b) - a \, \mathbb{P}(S_\tau = -a)$ olur ve $\mathbb{P}(S_\tau = b) = \frac{a}{a + b}$ bulunur. @prop:mart-gambler-ruin önermesindeki gibi $\mathbb{E}[\tau] = \mathbb{E}[S_\tau^2] = \frac{a b^2 + b a^2}{a + b} = ab$ olur.
2. HTTH için örtüşmeler $1$ ve $4$'tür, bu yüzden ortalama $2 + 16 = 18$'dir. HHTT için yalnızca $4$ örtüşmesi vardır, bu yüzden ortalama $16$'dır.
3. 1\. madde geçerli değildir, çünkü $\tau$ sınırlı değildir. (a) koşulu sağlanmaz: $\mathbb{E}[\tau] = 2$ olsa da $2^{k-1}$ artımları sınırlı değildir. (b) koşulu da sağlanmaz, çünkü $\{\tau > n\}$ üzerinde $X_{\tau \wedge n} = 1 - 2^n$ olur.
:::

::: answer chk:mart-wald
1. Zar atışları bağımsız ve aynı dağılımlıdır, ortalamaları $\frac72$'dir. İlk $6$ ortalaması $6$ olan geometrik bir zamanda gelir. Böylece ortalama toplam $21$'dir.
2. Sınırların oranı $1$'e yakınsar, bu yüzden $\mathbb{E}[\tau] \sim a^2/\sigma^2$.
3. Adil yürüyüşün ilk kez $1$'de olduğu $\tau$ zamanı için $\tau < \infty$ ve $\mathbb{E}[S_\tau] = 1$'dir, ama $\mathbb{E}[\xi_1] \, \mathbb{E}[\tau] = 0 \cdot \infty = 0$ olur. Yani eşitlik sağlanmaz. İntegrallenebilir $W$ sınırı için ispat $\mathbb{E}[\tau] < \infty$ koşulunu ister.
:::

::: answer chk:mart-doob
1. $\mathbb{E}[S_k^2 - S_{k-1}^2 \mid \mathcal{F}_{k-1}] = 2\mu S_{k-1} + \sigma^2 + \mu^2$. $S_0 = 0$ ile $A_n = n(\sigma^2 + \mu^2) + 2\mu \sum_{k < n} S_k$ ve $M_n = S_n^2 - A_n$ bulunur.
2. $p = 2$ için @eq:mart-maximal-p eşitsizliğine göre olasılık en çok $\frac{1}{100}$'dür. @thm:mart-doob-lp gereğince $\mathbb{E}[\max_{k \le n} M_k^2] \le 4$.
3. $\mathbb{E}\lvert S_1 \rvert = 1$, $\mathbb{E}\lvert S_2 \rvert = \frac{2 + 0 + 0 + 2}{4} = 1$ ve $\mathbb{E}\lvert S_3 \rvert = \frac{2 \cdot 3 + 6 \cdot 1}{8} = \frac32$. Formül $1$, $1 + 0$ ve $1 + 0 + \frac12$ verir.
:::

::: answer chk:mart-azuma
1. $\exp(-900/200) = e^{-4.5} = 0.0111$. Kesin değer $\mathbb{P}(\text{en az } 65 \text{ tura}) = 0.00176$'dır.
2. Top bir kutudan çıkar, o kutu boş kalabilir; başka bir kutuya girer, o kutu artık boş olmayabilir. Diğer kutular değişmez, bu yüzden $Z$ değeri $-1$, $0$ ya da $1$ kadar değişir.
3. $I$, $G$'nin en büyük bağımsız kümesiyse $I \setminus \{v\}$ yeni $G'$ çizgesinde bağımsızdır. Böylece $\alpha(G') \ge \alpha(G) - 1$ olur ve simetri gereği $\alpha(G) \ge \alpha(G') - 1$ bulunur.
:::

## Alıştırmalar

::: solution exr:mart-which
1. $\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$, bu yüzden $S_n^2$ bir alt martingaldir. $\mathbb{E}[S_{n+1} - (n + 1) \mid \mathcal{F}_n] = S_n - n - 1$, bu yüzden $S_n - n$ bir üst martingaldir. İkisi de martingal değildir.
2. $\mathbb{E}[S_{n+1}^4 \mid \mathcal{F}_n] = S_n^4 + 6 S_n^2 + 1$ ve $\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$. Böylece sürecin $n + 1$ zamanındaki koşullu ortalaması $S_n^4 + 6 S_n^2 + 1 - 6(n + 1)(S_n^2 + 1) + 3(n + 1)^2 + 2(n + 1)$ olur, bu da $S_n^4 - 6n S_n^2 + 3n^2 + 2n$'e eşittir. Süreç bir martingaldir.
3. $\max_{k \le n + 1} S_k \ge \max_{k \le n} S_k$ ve ikisi de $n + 1$ ile sınırlıdır. Dolayısıyla bir alt martingaldir.
4. $\mathbb{E}[e^{S_{n+1}} \mid \mathcal{F}_n] = e^{S_n} \cosh 1 \ge e^{S_n}$, bu yüzden $e^{S_n}$ bir alt martingaldir. @prop:mart-examples içindeki 3. maddeyi $e^{\xi_k} / \cosh 1$ çarpanlarıyla uygularsanız $e^{S_n} / \cosh(1)^n$ bir martingal olur.
:::

::: solution exr:mart-hit-time
1. $\{\tau + \sigma = n\} = \bigcup_{k \le n} \{\tau = k\} \cap \{\sigma = n - k\}$ ve her küme $\mathcal{F}_n$ içindedir.
2. $\{\lambda = 0\}$, yürüyüşün $10$ zamanına kadar $0$'a dönmemesi olayıdır. Olasılığı $2^{-10}$ olan on yukarı adımlık yolu içerir ve olasılığı $\frac12$ olan $\{S_2 = 0\}$ olayını içermez. Bu yüzden olasılığı ne $0$ ne $1$'dir ve $\mathcal{F}_0 = \{\emptyset, \Omega\}$ içinde değildir.
:::

::: solution exr:mart-ruin-numbers
Burada $\rho = \frac{19}{18}$.

1. $r_{10} = 0.6320$ ve $k_{10} = 97.66$.
2. $r_{50} = 0.9372$ ve $k_{50} = 1617.7$.
3. Bu, $i = 1$ ve $N = 2$ olan oyundur: $r_1 = \frac{\rho - \rho^2}{1 - \rho^2} = \frac{\rho}{1 + \rho} = \frac{19}{37} = 0.5135$. Her tur ona ortalamada bahsin $\frac{1}{37}$'ine mal olur. Cesur oyun, kasanın avantajına işleyecek daha az tur bırakır ve iflas olasılığını düşürür.
:::

::: solution exr:mart-likelihood
1. $g(X_k)/f(X_k) \ge 0$ çarpanları bağımsız ve aynı dağılımlıdır, ortalamaları $\int (g/f) f \, dx = \int g \, dx = 1$'dir. @prop:mart-examples içindeki 3. madde uygulanır.
2. $g(x)/f(x) = e^{\theta x - \theta^2/2}$, bu yüzden $L_n = \exp(\theta S_n - n\theta^2/2)$.
3. Güçlü yasa (@thm:slaw-kolmogorov) gereğince hemen hemen kesin olarak $\frac1n \log L_n = \theta \frac{S_n}{n} - \frac{\theta^2}{2} \to -\frac{\theta^2}{2} < 0$ olur. Yani hemen hemen kesin olarak $L_n \to 0$ olur, oysa her $n$ için $\mathbb{E}[L_n] = 1$'dir.
:::

::: solution exr:mart-transform-l2
$H_k (X_k - X_{k-1})$ çarpımı Cauchy-Schwarz eşitsizliğiyle integrallenebilirdir, bu yüzden $H \cdot X$ uyarlanmış ve integrallenebilirdir. Bilineni dışarı çıkarmak (@thm:cexp-properties) integrallenebilir bir çarpım için geçerlidir ve $\mathbb{E}[H_{n+1} (X_{n+1} - X_n) \mid \mathcal{F}_n] = H_{n+1} \, \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n] = 0$ verir.
:::

::: solution exr:mart-polya
$k - 1$ kırmızı ve $n - k + 1$ mavi içeren $n$ çekilişlik bir dizinin olasılığı her sırada $\frac{(k - 1)! \, (n - k + 1)!}{(n + 1)!}$'dir, çünkü paylar $1, \ldots, k - 1$ ve $1, \ldots, n - k + 1$ değerlerini, paydalar $2, \ldots, n + 1$ değerlerini dolaşır. $\binom{n}{k - 1}$ sıra vardır, bu yüzden $\mathbb{P}(R_n = k) = \frac{n!}{(n + 1)!} = \frac{1}{n + 1}$. Sonra $\mathbb{E}[R_n] = \frac{n + 2}{2}$ ve $\operatorname{Var}(R_n) = \frac{(n + 1)^2 - 1}{12} = \frac{n(n + 2)}{12}$. Bunları $n + 2$ ve $(n + 2)^2$'ye bölün. $n = 1000$ için kesin değerler $0.5$ ve $0.08317$, çalıştırmanın değerleri olan $0.50021$ ve $0.08296$ ile uyuşur.
:::

::: solution exr:mart-ruin-drift
1. $\rho = q/p > 1$ olsun ve $\tau$, $b$'ye ilk varış zamanı olsun. $\rho^{S_{\tau \wedge n}}$ martingali $(0, \rho^b]$ aralığındadır. $\{\tau < \infty\}$ üzerinde $\rho^b$'ye yakınsar. $\{\tau = \infty\}$ üzerinde güçlü yasa gereğince $S_n / n \to p - q < 0$ olur, bu yüzden $S_n \to -\infty$ ve $\rho^{S_n} \to 0$. Sınırlı yakınsaklık $1 = \rho^b \, \mathbb{P}(\tau < \infty)$ verir.
2. $\sigma$, $-1$'e ilk varış zamanı olsun. $S_n - (p - q)n$ bir martingal ve $S_{\sigma \wedge n} \ge -1$ olduğundan @thm:mart-optional-stopping içindeki 1. madde $(q - p) \, \mathbb{E}[\sigma \wedge n] = -\mathbb{E}[S_{\sigma \wedge n}] \le 1$ verir. Monoton yakınsaklık $\mathbb{E}[\sigma] < \infty$ verir. Sonra @thm:mart-wald gereğince $-1 = (p - q) \, \mathbb{E}[\sigma]$ olur.
:::

::: solution exr:mart-lundberg
$M_k = e^{R W_k}$, ortalaması $1$ olan bağımsız ve aynı dağılımlı $e^{R Z_j} \ge 0$ çarpanlarının çarpımıdır. Dolayısıyla @prop:mart-examples içindeki 3. madde gereğince $M_0 = 1$ olan bir martingaldir. $\tau = \min\{k : W_k > u\}$ olsun. @thm:mart-optional-stopping içindeki 1. madde sınırlı $\tau \wedge n$ zamanında şunu verir:
$$ 1 = \mathbb{E}[M_{\tau \wedge n}] \ge \mathbb{E}\big[M_\tau \mathbf{1}\{\tau \le n\}\big] \ge e^{Ru} \, \mathbb{P}(\tau \le n) , $$
çünkü $M \ge 0$ ve $M_\tau > e^{Ru}$. $n \to \infty$ alın.
:::

::: solution exr:mart-azuma-lcs
$L_n$, $2n$ bağımsız harfin fonksiyonudur. Bir harf değişirse, $L$ uzunluğundaki ortak bir alt dizi en çok bir eşleşmiş çifti kaybeder, bu yüzden yeni $L_n$ en az $L - 1$ olur. Simetri gereği $L_n$ en çok $1$ kadar değişir. @prop:mart-azuma içindeki 2. maddeyi $2n$ koordinat ve $c_k = 1$ ile uygularsanız her kuyruk için $e^{-s^2/(4n)}$ bulunur.
:::

::: solution exr:mart-doob-l1
1. $\sup_n M_n \ge m$ olması, $1$'den başlayan yürüyüşün $0$'dan önce $m$'ye varmasıyla aynıdır. @prop:mart-gambler-ruin gereğince bunun olasılığı $\frac1m$'dir. $\sup_n M_n$ tam sayı değerleri aldığından $\mathbb{E}[\sup_n M_n] = \sum_{m \ge 1} \frac1m = \infty$.
2. Her $n$ için $M_n \ge 0$ ve $\mathbb{E}[M_n] = 1$. Monoton yakınsaklıkla $\mathbb{E}[\max_{k \le n} M_k] \to \infty$ olur, bu yüzden bütün $n$ için işleyen bir $C$ sabiti yoktur.
:::

::: solution exr:mart-mcdiarmid
1. $\mathbb{E}[D_k \mid \mathcal{F}_{k-1}] = 0$ olduğundan hemen hemen kesin olarak $A_k \le 0 \le A_k + c_k$ olur. $x \in [A_k, A_k + c_k]$ için dışbükeylik $e^{\theta x} \le \frac{A_k + c_k - x}{c_k} e^{\theta A_k} + \frac{x - A_k}{c_k} e^{\theta (A_k + c_k)}$ verir. $x = D_k$ koyun ve $\mathbb{E}[\,\cdot \mid \mathcal{F}_{k-1}]$ alın. Sağ taraf, Hoeffding lemmasının ispatında her $A_k$ değeri için $e^{\theta^2 c_k^2/8}$ ile sınırlanan fonksiyona dönüşür. @prop:mart-azuma içindeki tümevarım $v = \sum_k c_k^2$ ile $\mathbb{E}[e^{\theta(M_n - M_0)}] \le e^{\theta^2 v/8}$ verir ve Markov eşitsizliğinde $\theta = 4s/v$ almak $e^{-2s^2/v}$ verir.
2. $A_k = \min_y g_k(\xi_1, \ldots, \xi_{k-1}, y) - M_{k-1}$ olsun; bu, sonlu sayıda ölçülebilir fonksiyonun minimumudur. $g_k$'nin yalnızca $k$ koordinatında farklı olan noktalardaki değerleri en çok $c_k$ kadar farklı olduğundan $D_k = g_k(\xi_1, \ldots, \xi_k) - M_{k-1}$ değeri $[A_k, A_k + c_k]$ içindedir. 1. maddeyi uygulayın.
:::

::: solution exr:mart-exponential-hitting
1. @prop:mart-examples içindeki 3. madde gereğince $M_n = e^{\theta S_n} / \cosh(\theta)^n$ bir martingaldir. $S_{\tau \wedge n} \le 1$ olduğundan $0 < M_{\tau \wedge n} \le e^\theta$. $\{\tau < \infty\}$ üzerinde $M_{\tau \wedge n} \to e^\theta \cosh(\theta)^{-\tau}$. $\{\tau = \infty\}$ üzerinde $M_n \le e^\theta \cosh(\theta)^{-n} \to 0$. Sınırlı yakınsaklık, $s^\infty = 0$ ile $\mathbb{E}[\cosh(\theta)^{-\tau}] = e^{-\theta}$ verir. $s = 1/\cosh \theta$ koyun. O zaman $e^\theta = \frac{1 + \sqrt{1 - s^2}}{s}$ ve $e^{-\theta} = \frac{1 - \sqrt{1 - s^2}}{s}$.
2. $s \uparrow 1$ alın: monoton yakınsaklık $\mathbb{P}(\tau < \infty) = 1$ verir. Ayrıca $\frac{1 - s^\tau}{1 - s} = 1 + s + \cdots + s^{\tau - 1}$ ifadesi $\tau$'ya doğru artar. Ortalaması $\frac{1}{s}\Big(\sqrt{\frac{1 + s}{1 - s}} - 1\Big)$'dir ve bu sonsuza ıraksar.
:::

::: solution exr:mart-ville1939
1. Ville'in martingali, bir sonraki atışa adil oranla bahis oynayan, bahsi geçmiş atışlara bağlı olan ve hiç borca girmeyen bir kumarbazın sermayesidir. $n$ atıştan sonraki sermaye, bir sonraki atıştan sonraki iki değerinin ortalamasıdır. Bu, hilesiz atışların doğal filtrasyonu için negatif olmayan bir martingaldir.
2. $\tau = \min\{n : M_n \ge \lambda\}$ olsun. Üst martingaller için @thm:mart-optional-stopping içindeki 1. madde ve $M \ge 0$ koşulu $\mathbb{E}[M_0] \ge \mathbb{E}[M_{\tau \wedge n}] \ge \lambda \, \mathbb{P}(\tau \le n)$ verir. $n \to \infty$ alın.
3. Ville, herhangi bir sayılabilir seçim kuralı ailesini aldı. Seçilen her alt dizide $1$'in sıklığı $\frac12$'e yaklaşan, ama her başlangıç diliminde en az $\frac12$ kalan bir $0$ ve $1$ dizisi kurdu. Bu tür diziler olasılığı $0$ olan bir olay oluşturur ve $1$'e bahis oynayan bir martingal bu olay üzerinde sınırsız büyür. Yani bahsi değişen bahis sistemleri, rastgeleliği seçim kurallarından daha iyi sınar.
:::

::: solution exr:mart-doob1953
1. Doob'un yarı martingali $\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \ge X_n$ koşulunu sağlar, yani bizim alt martingalimizdir. Onun alt yarı martingali bizim üst martingalimizdir.
2. Sınırlı durma zamanları için Doob'un teoremi 1. maddedir. Sınırsız zamanlar için $X_\tau$'nun integrallenebilir olmasını ve $\liminf_n \mathbb{E}\big[\lvert X_n \rvert \mathbf{1}\{\tau > n\}\big] = 0$ olmasını ister. 2. maddenin iki koşulu da bunu verir. (b) altında $\{\tau > n\}$ üzerinde $\lvert X_n \rvert \le K$. (a) altında $\{\tau > n\}$ üzerinde $\lvert X_n \rvert \le \lvert X_0 \rvert + c\tau$ olur ve baskın yakınsaklık uygulanır.
3. Doob eşitsizliği $\lambda \, \mathbb{P}(\max_{k \le n} X_k \ge \lambda) \le \mathbb{E}[X_n \mathbf{1}\{\max_{k \le n} X_k \ge \lambda\}]$ biçimindedir ve @thm:mart-doob-maximal ile aynıdır. $L^p$ eşitsizliğini ondan @thm:mart-doob-lp içindeki gibi türetir.
:::

::: solution exr:mart-waiting-compute
1. HHH ve TTT: $14$. HTH ve THT: $10$. HHT, HTT, THH ve TTH: $8$.
2. GATTACA için yalnızca $7$ örtüşmesi vardır, bu yüzden ortalama $4^7 = 16\,384$'tür.
3. HHHHH ve TTTTT için örtüşmeler $1, \ldots, 5$'tir ve ortalama $62$'dir. HHHHT ve HHTHT dahil on iki kelimenin yalnızca $5$ örtüşmesi vardır ve en küçük ortalama $32$'dir.
:::

::: solution exr:mart-lean-optional
$X$ için alt martingal eşitsizliği bir yönü verir. Öbür yön için eşitsizliği $-X$'e uygulayın ve eksi işaretini integrallerin dışına taşıyın.

```lean
open MeasureTheory

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} {τ σ : Ω → WithTop ℕ}
    (hX : Martingale X 𝒢 μ) (hτ : IsStoppingTime 𝒢 τ) (hσ : IsStoppingTime 𝒢 σ)
    (hle : τ ≤ σ) {N : ℕ} (hbdd : ∀ ω, σ ω ≤ N) :
    ∫ ω, stoppedValue X τ ω ∂μ = ∫ ω, stoppedValue X σ ω ∂μ := by
  apply le_antisymm (hX.submartingale.expected_stoppedValue_mono hτ hσ hle hbdd)
  have h := hX.neg.submartingale.expected_stoppedValue_mono hτ hσ hle hbdd
  have e : ∀ ρ : Ω → WithTop ℕ, stoppedValue (-X) ρ = -stoppedValue X ρ := fun ρ => rfl
  simp only [e, Pi.neg_apply, integral_neg] at h
  linarith
```
:::
