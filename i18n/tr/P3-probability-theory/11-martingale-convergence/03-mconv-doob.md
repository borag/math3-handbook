---
title: Doob'un yakınsaklık teoremi
source: content/P3-probability-theory/11-martingale-convergence/03-mconv-doob.md
source_hash: "ee9e2605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yakınsamayan bir yol, uç noktaları rasyonel olan bir aralığı sonsuz kez yukarı doğru geçer. Yukarı geçiş eşitsizliği, $L^1$ içinde sınırlı bir alt martingalin her aralığı yalnızca sonlu kez geçtiğini söyler.

::: theorem thm:mconv-doob (Doob'un yakınsaklık teoremi)
$(X_n)$, $\sup_n \mathbb{E}[X_n^+] < \infty$ koşulunu sağlayan bir alt martingal olsun. O zaman $X_n$ hemen hemen kesin olarak bir $X_\infty$ limitine yakınsar ve $\mathbb{E}\lvert X_\infty \rvert < \infty$ olur.
:::

::: proof
$K = \sup_n \mathbb{E}[X_n^+]$ olsun ve $a < b$ rasyonel sayılarını sabitleyin. $U_n[a, b]$ sayıları, bütün yukarı geçişlerin sayısı olan $U_\infty[a, b]$ değerine doğru artar. @thm:mconv-upcrossing ve $(x - a)^+ \le x^+ + \lvert a \rvert$ eşitsizliği gereğince
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le K + \lvert a \rvert \quad \text{şu değerlerin her biri için: } n . $$
Monoton yakınsaklıkla (N6, @thm:mct-monotone) $\mathbb{E}\big[U_\infty[a, b]\big] < \infty$ olur, dolayısıyla $U_\infty[a, b] < \infty$ hemen hemen kesin olarak sağlanır. $\{\liminf_n X_n < a < b < \limsup_n X_n\}$ olayında yol $[a, b]$ aralığını sonsuz kez yukarı doğru geçer, bu yüzden bu olayın olasılığı sıfırdır. Bu olayların sayılabilir çoklukta rasyonel çift üzerindeki birleşiminin olasılığı da sıfırdır. Bu birleşimin dışında $\liminf_n X_n = \limsup_n X_n$ olur, yani $X_n$ hemen hemen kesin olarak $[-\infty, \infty]$ içinde yakınsar.

İntegrallenebilirlik için Fatou lemması (N6, @thm:mct-fatou) $\mathbb{E}[X_\infty^+] \le \liminf_n \mathbb{E}[X_n^+] \le K$ verir. $\mathbb{E}[X_n] \ge \mathbb{E}[X_0]$ olduğundan şunu elde ederiz:
$$ \mathbb{E}[X_n^-] = \mathbb{E}[X_n^+] - \mathbb{E}[X_n] \le K - \mathbb{E}[X_0] , $$
ve Fatou lemması $\mathbb{E}[X_\infty^-] \le K - \mathbb{E}[X_0]$ verir. Böylece $\mathbb{E}\lvert X_\infty \rvert < \infty$ olur ve özellikle $X_\infty$ hemen hemen kesin olarak sonludur.
:::

Bu teoreme **martingal yakınsaklık teoremi** (martingale convergence theorem) denir. Aynı hesap, $\sup_n \mathbb{E}[X_n^+] < \infty$ koşulunun ancak ve ancak $\sup_n \mathbb{E}\lvert X_n \rvert < \infty$ ise sağlandığını gösterir. Yani koşul, alt martingalin $L^1$ içinde sınırlı olduğunu söyler. Üst martingal için teoremi $-X$'e uygulayın.

::: proposition prop:mconv-supermartingale (Negatif olmayan üst martingaller yakınsar)
$(X_n)$, her $n$ için $X_n \ge 0$ olan bir üst martingal olsun. O zaman $X_n \to X_\infty$ hemen hemen kesin olarak sağlanır ve $\mathbb{E}[X_\infty] \le \mathbb{E}[X_0]$ olur.
:::

::: proof
$(-X_n)$, $(-X_n)^+ = 0$ olan bir alt martingaldir, bu yüzden @thm:mconv-doob uygulanır. Fatou lemmasına göre $\mathbb{E}[X_\infty] \le \liminf_n \mathbb{E}[X_n] \le \mathbb{E}[X_0]$ olur.
:::

## Üç örnek

Teorem hemen hemen kesin yakınsaklık verir, daha fazlasını vermez. İlk örnek, ortalamaların yakınsamak zorunda olmadığını gösteriyor.

::: proposition prop:mconv-not-l1 (Ortalamada yakınsamayan bir martingal)
$S_n$, $0$'dan başlayan adil yürüyüş olsun; $\tau = \min\{n : S_n = 1\}$ ve $X_n = S_{\tau \wedge n}$ olsun. O zaman $\tau < \infty$ ve $X_n \to 1$ hemen hemen kesin olarak sağlanır, oysa her $n$ için $\mathbb{E}[X_n] = 0$ olur. Dolayısıyla $X_n$, $L^1$ içinde yakınsamaz.
:::

::: proof
$(X_n)$, $X_n \le 1$ olan bir martingaldir (@prop:mart-stopped). Bu yüzden $\mathbb{E}[X_n^+] \le 1$ olur ve @thm:mconv-doob gereğince $X_n$ hemen hemen kesin olarak sonlu bir limite yakınsar. $X$'in adımları $\tau$'ya kadar $\pm 1$, ondan sonra $0$'dır. Tam sayı değerli yakınsak bir yol bir andan sonra sabittir, dolayısıyla $\tau < \infty$ olur ve limit $X_\tau = 1$ olur. $\mathbb{E}[X_n] = \mathbb{E}[X_0] = 0$ olduğundan $\mathbb{E}\lvert X_n - 1 \rvert \ge 1 - \mathbb{E}[X_n] = 1$ elde edilir.
:::

İspat, $\tau < \infty$ olduğunu hesap yapmadan yeniden gösterir. Ortalama $0$'da kalır, çünkü henüz durmamış yürüyüşler $0$'ın çok altındadır. Yansıma ilkesine göre (D1, Bölüm 3) $n = 100$ için $\mathbb{P}(\tau > n) = \mathbb{P}(S_n = 0) = 0.0796$ olur ve bu yürüyüşlerin ortalaması $-0.9204 / 0.0796 = -11.56$ olur. Go fonksiyonu `StoppedWalk`, $5$ tohumuyla $100\,000$ yürüyüş çalıştırır; yürüyüşlerin $0.9206$'sının durduğunu, diğerlerinin ortalamasının ise $-11.51$ olduğunu bulur. @fig:mconv-not-l1 yolları gösteriyor.

::: figure fig:mconv-not-l1 {fig=p3-mconv-not-l1 width=1.0 panels=2}
$1$'de durdurulan adil yürüyüş, numpy tohumu $5$. (a) $n = 400$'e kadar yirmi durdurulmuş yol. Çoğu $1$'e erken ulaşır, birkaçı çok aşağılara sapar. (b) $10\,000$ yürüyüş için $n$ anına kadar durmuş olanların oranı (yükselen eğri) ve $X_n$'in ortalaması ($0$'da yatay).
:::

::: proposition prop:mconv-polya (Pólya torbasının limiti)
$r$ kırmızı ve $b$ mavi topla başlayan Pólya torbasında $M_n \to M_\infty$ hemen hemen kesin olarak sağlanır ve $M_\infty$, @eq:mconv-mixture içindeki $\beta_{r,b}$ beta yoğunluğuna sahiptir. $r = b = 1$ için limit $[0, 1]$ üzerinde düzgündür.
:::

::: proof
$(M_n)$, değerleri $[0, 1]$ içinde olan bir martingaldir, dolayısıyla @thm:mconv-doob gereğince hemen hemen kesin yakınsar. $f$, $[0, 1]$ üzerinde sürekli olsun. @eq:mconv-mixture eşitliğinden $\mathbb{E}[f(M_n)] = \int_0^1 g_n(\theta) \, \beta_{r,b}(\theta) \, d\theta$ olur. Burada $g_n(\theta) = \mathbb{E}\big[f\big((r + N)/(n + r + b)\big)\big]$ ve $N$, parametreleri $n$ ile $\theta$ olan binom dağılımlıdır. Zayıf yasaya göre $(r + N)/(n + r + b) \to \theta$ olasılıkta yakınsar, dolayısıyla sınırlı yakınsaklıkla $g_n(\theta) \to f(\theta)$ olur. Yine sınırlı yakınsaklıkla $\mathbb{E}[f(M_n)] \to \int_0^1 f \beta_{r,b}$ elde edilir. Ayrıca $\mathbb{E}[f(M_n)] \to \mathbb{E}[f(M_\infty)]$ olduğundan $M_\infty$'in dağılımı $\beta_{r,b}$'dir.
:::

Üçüncü örnek, P1'deki dallanma sürecidir (@def:branching-process); yavru dağılımı $(p_k)$'nin ortalaması $m \in (0, \infty)$'dur.

::: proposition prop:mconv-branching (Dallanma süreçleri)
$(Z_n)$, yavru ortalaması $m \in (0, \infty)$ olan bir dallanma süreci ve $\mathcal{F}_n = \sigma(Z_0, \ldots, Z_n)$ olsun.

1. $W_n = Z_n / m^n$ negatif olmayan bir martingaldir, dolayısıyla $W_n \to W$ hemen hemen kesin olarak sağlanır.
2. $m \le 1$ ve $p_1 < 1$ ise hemen hemen kesin olarak, yeterince büyük her $n$ için $Z_n = 0$ olur.
:::

::: proof
1. $\mathcal{F}_n$ verilmişken $Z_{n+1}$, $Z_n$ tane bağımsız yavru sayısının toplamıdır. Bu yüzden $\mathbb{E}[Z_{n+1} \mid \mathcal{F}_n] = m Z_n$ olur ve $W$ bir martingaldir. @prop:mconv-supermartingale önermesini uygulayın.
2. Şimdi $\mathbb{E}[Z_{n+1} \mid \mathcal{F}_n] = m Z_n \le Z_n$ olur, yani $(Z_n)$ negatif olmayan bir üst martingaldir ve hemen hemen kesin yakınsar. Değerleri tam sayı olduğundan bir andan sonra sabittir. $k \ge 1$ sabitleyin. $p_1 < 1$ olduğundan ya $p_0 > 0$ ya da bir $j \ge 2$ için $p_j > 0$ olur. Dolayısıyla $Z_n = k$ verilmişken $Z_{n+1} \ne k$ olması bir $c_k > 0$ olasılığıyla gerçekleşir ve Markov özelliği gereğince $\mathbb{P}(Z_N = Z_{N+1} = \cdots = Z_{N+i} = k) \le (1 - c_k)^i$ olur. $i \to \infty$ alın ve $N$ üzerinden birleşimi alın: yolun $k$'da kalma olasılığı $0$'dır. Demek ki sabit değer $0$'dır.
:::

2\. madde, $m \le 1$ için @thm:extinction-probability teoreminin 2. maddesidir ve üreten fonksiyonlar kullanılmadan ispatlanmıştır. $m > 1$ için $W$ limiti büyümeyi ölçer: $Z_n \approx W m^n$. P1'deki $p_0 = p_1 = \frac14$ ve $p_2 = \frac12$ yavru dağılımını alın; burada $m = \frac54$ ve tükenme olasılığı $q = \frac12$ olur. Döl varyansı $\frac{11}{16}$'dir ve $\operatorname{Var}(W_n) = \frac{11}{16} (1 - m^{-n}) / (m(m - 1))$ olur (@exr:mconv-branching-l2). Go fonksiyonu `Branching`, $6$ tohumuyla $20\,000$ süreci $30$ nesil boyunca çalıştırır. $W_{30}$ için ortalamayı $0.9865$, varyansı $2.2266$ bulur; kesin değerler $1$ ve $2.1973$'tür. Çalıştırmaların $0.5072$'sinde $Z_{30} = 0$ olur; kesin değer $\mathbb{P}(Z_{30} = 0) = 0.49997$'dir. @fig:mconv-branching yirmi çalıştırmayı gösteriyor.

::: figure fig:mconv-branching {fig=p3-mconv-branching width=1.0}
$p_0 = p_1 = \frac14$, $p_2 = \frac12$ ve $m = \frac54$ olan yirmi dallanma süreci için $W_n = Z_n / m^n$, numpy tohumu $6$. Çalıştırmaların yaklaşık yarısı tükenir ve $W = 0$ verir. Diğerleri rastgele pozitif düzeylere yerleşir.
:::

::: check chk:mconv-doob
1. Adil yürüyüş $S_n$, @thm:mconv-doob teoreminin koşulunu sağlar mı? Yakınsar mı?
2. Ortalaması $1$ olan, sabit olmayan, bağımsız ve aynı dağılımlı $\xi_k \ge 0$ için $X_n = \prod_{k \le n} \xi_k$ olsun. $X_n$'in hemen hemen kesin yakınsadığını ve limitin $0$ olduğunu gösterin.
3. @prop:mconv-not-l1 içinde limit neden $\mathbb{E}[X_\infty] = \mathbb{E}[X_0]$ eşitliğini sağlamaz?
:::
