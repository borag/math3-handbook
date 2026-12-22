---
title: Çözümler
source: content/P3-probability-theory/11-martingale-convergence/solutions.md
source_hash: "3e450227"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mconv-polya
1. Kırmızının olasılığı $\frac23$, sonra $(3, 1)$ durumundan mavinin olasılığı $\frac14$, sonra $(3, 2)$ durumundan kırmızının olasılığı $\frac35$ olur. Böylece dizinin olasılığı $\frac23 \cdot \frac14 \cdot \frac35 = \frac{1}{10}$ eder. $r = 2$, $b = 1$, $n = 3$ ve $k = 2$ için tek bir dizinin formülü $B(4, 2) / B(2, 1) = \frac{1}{20} / \frac12 = \frac{1}{10}$ verir. Üç sıra birlikte, @eq:mconv-beta-binomial içindeki gibi $\mathbb{P}(R_3 = 4) = \frac{3}{10}$ verir.
2. $M_2 = \frac12$, iki çekilişin birinin kırmızı olduğu anlamına gelir. Bu yüzden $\mathbb{P}(R_2 = 2) = \frac13$.
3. Her çekiliş torbayı değiştirir. $r = b = 1$ için ilk çekiliş kırmızı ise ikinci çekilişin kırmızı olma olasılığı $\frac23$'dir, ama toplamda bu olasılık $\frac12$'dir.
:::

::: answer chk:mconv-upcrossings
1. Yol $0$'dan $2$'ye çıkar, $-1$'e düşer, $1$'e çıkar, $0$'a düşer ve $3$'e çıkar. Bu $3$ yukarı geçiştir.
2. Burada $b - a = 1$ ve $(X_n + \frac12)^+ \le \frac32$ olduğundan, her $n$ için $\mathbb{E}\big[U_n[-\frac12, \frac12]\big] \le \frac32$ olur.
3. Son açık işlem sırasında $X$, $a$'nın çok altına düşebilir ve bu kaybın bir sınırı yoktur. $Y$ için açık işlem $Y_n \ge 0$ kazanmıştır, bu yüzden sınır, kayıp terimi olmadan geçerlidir.
:::

::: answer chk:mconv-doob
1. Hayır. $\mathbb{E}\lvert S_n \rvert$, $\sqrt{2n / \pi}$ gibi büyür, bu yüzden sınırlı değildir. Yürüyüş her adımda $1$ değiştiği için yakınsamaz.
2. $(X_n)$ negatif olmayan bir martingaldir (@prop:mart-examples), bu yüzden @prop:mconv-supermartingale gereğince hemen hemen kesin yakınsar. $\log x \le x - 1$ eşitsizliği yalnızca $x = 1$ için eşitlik olduğundan ve $\xi_1$ sabit olmadığından, $\mathbb{E}[\log \xi_1] < \mathbb{E}[\xi_1] - 1 = 0$ olur. Burada $-\infty$ değerine izin verilir. $Y_k = \max(\log \xi_k, -K)$ olsun. $K$ büyüdükçe $Y_1$ değerleri $\log \xi_1$'e azalır ve en çok $\xi_1 - 1$ olur. Bu yüzden monoton yakınsaklıkla, büyük bir $K$ için $\mathbb{E}[Y_1] < 0$ olur. Güçlü yasa $\frac1n \sum_{k \le n} Y_k \to \mathbb{E}[Y_1]$ verir ve $\log X_n \le \sum_{k \le n} Y_k$ olur. Böylece $\log X_n \to -\infty$ ve $X_n \to 0$.
3. Yürüyüş hemen hemen kesin olarak $1$'e ulaşır, bu yüzden $X_\infty = 1$ ve $\mathbb{E}[X_\infty] = 1 \ne 0$ olur. Yakınsama $L^1$ içinde değildir. Henüz durmamış az sayıdaki yürüyüş $0$'ın çok altındadır ve ortalamayı $0$'da tutar.
:::

::: answer chk:mconv-ui
1. $2^{-n}$ olasılıkla $X_n = 2^n$, aksi hâlde $X_n = 0$ olur. Böylece hemen hemen kesin olarak $X_n \to 0$ olur, ama $\mathbb{E}[X_n] = 1$'dir. Yakınsama $L^1$ içinde değildir, bu yüzden @thm:mconv-ui gereğince martingal düzgün integrallenebilir değildir ve kapalı değildir.
2. $\lvert X_n \rvert \le c$ ise $K \ge c$ için $\mathbb{E}[\lvert X_n \rvert ; \lvert X_n \rvert > K] = 0$ olur. Böylece martingal düzgün integrallenebilirdir ve @thm:mconv-ui gereğince $L^1$ içinde yakınsar.
3. Hiçbiri geçerli değildir. Hemen hemen kesin olarak $X_n \to 1$ olur, ama $\mathbb{E}[X_n] = 0$ olduğundan 2. ifade sağlanmaz. Üçü denk olduğundan 1. ve 3. ifadeler de sağlanmaz.
:::

::: answer chk:mconv-levy-upward
1. $\mathcal{D}_1$'in atomları $[0, \frac12)$ ve $[\frac12, 1)$'dir. Birincisinde $\mathbb{E}[U^2 \mid \mathcal{D}_1] = 2 \int_0^{1/2} u^2 \, du = \frac{1}{12}$ olur. İkincisinde $2 \int_{1/2}^1 u^2 \, du = \frac{7}{12} = 0.583333$ olur, bu da $U = 0.7$ noktasındaki değerdir.
2. O zaman $\mathcal{F}_\infty = \mathcal{F}_0$ olur ve teorem, sabit $\mathbb{E}[X \mid \mathcal{F}_0]$ dizisinin kendisine yakınsadığını söyler. Yeni bir şey söylemez.
3. Uzunluğu $2^{-N}$ olan her dyadik aralıkta, sıfır ölçülü bir küme farkıyla sabit olan $f$ fonksiyonları için. Bunlar $\mathcal{D}_N$'ye göre ölçülebilir $f$ fonksiyonlarıdır.
:::

::: answer chk:mconv-zero-one
1. Mavi bir çekilişten sonra torbada $1$ kırmızı ve $2$ mavi top vardır, bu yüzden $M_\infty$'in yoğunluğu $\beta_{1,2}(\theta) = 2(1 - \theta)$ olur. Böylece $\mathbb{P}(A \mid \mathcal{F}_1) = \int_{1/2}^1 2(1 - \theta) \, d\theta = \frac14$.
2. Hayır. $A$ bir kuyruk olayıdır, bu yüzden $\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$'den bağımsızdır. Bu durumda $\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A)$ olur ve bu değer $0$ ya da $1$'dir.
3. Burada $\mathcal{F}_\infty = \sigma(X_1)$ ve her $n$ için $\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A \mid X_1)$ olur. Bu, ancak ve ancak $A$, $\sigma(X_1)$'in bir olayıyla hemen hemen kesin olarak çakışıyorsa $1_A$'ya eşit olur: $\emptyset$, $\Omega$, $\{X_1 = 1\}$ ya da $\{X_1 = 0\}$.
:::

::: answer chk:mconv-backward
1. $S_3 = 1$ olan sonuçlar $100$, $010$ ve $001$'dir ve her birinin olasılığı $\frac18$'dir. Bunların birinde $X_1 = 1$ olur, bu yüzden $\mathbb{E}[X_1 \mid S_3 = 1] = \frac13$.
2. Geriye doğru martingal, ilk terimiyle kapalı olan $X_n = \mathbb{E}[X_0 \mid \mathcal{G}_n]$'dir, bu yüzden @prop:mconv-cexp-ui uygulanır. İleriye doğru bir martingali kapatan bir değişken olmak zorunda değildir. $1$'de durdurulan yürüyüş bunu gösterir.
3. $(X_k, S_n)$ ve $(X_1, S_n)$ ikililerinin aynı dağılıma sahip olduğu iddiasında. $X_k$ değişkenleri bağımsız ve aynı dağılımlıysa, $X_1$ ile $X_k$'nin yer değiştirmesi dizinin dağılımını değiştirmez.
:::

::: answer chk:mconv-likelihood
1. $g_k(1) = 1 + 2\varepsilon_k$ ve $g_k(0) = 1 - 2\varepsilon_k$ olduğundan $\rho_k = \frac12 \sqrt{1 + 2\varepsilon_k} + \frac12 \sqrt{1 - 2\varepsilon_k} = 1 - \frac12 \varepsilon_k^2 + O(\varepsilon_k^4)$ olur. Böylece $\prod_k \rho_k > 0$ ancak ve ancak $\sum_k \varepsilon_k^2 < \infty$ ise olur.
2. Her $g_k = 1$ olduğundan $L_n = 1$ ve $L_\infty = 1$ olur.
3. Hemen hemen kesin olarak $M_n \to 0$ olur ama $L^1$ içinde değil, bu yüzden $(M_n)$ düzgün integrallenebilir değildir. Ortalaması, $M_n$'nin büyük olduğu seyrek yollarda durur. Fatou lemması yalnızca $\mathbb{E}[M_\infty] \le 1$ verir.
:::

## Alıştırmalar

::: solution exr:mconv-urn-one-two
1. @prop:mconv-polya gereğince $M_\infty$'in yoğunluğu $\beta_{1,2}(\theta) = 2(1 - \theta)$'dir, bu yüzden $\mathbb{E}[M_\infty] = \int_0^1 2\theta(1 - \theta) \, d\theta = \frac13$.
2. $\int_{1/2}^1 2(1 - \theta) \, d\theta = \frac14$.
3. Doğrudan hesaplarsak $\frac13 \cdot \frac24 = \frac16$ olur. @eq:mconv-mixture gereğince olasılık $\int_0^1 \theta^2 \cdot 2(1 - \theta) \, d\theta = 2\big(\frac13 - \frac14\big) = \frac16$'dir.
:::

::: solution exr:mconv-upcrossing-list
Terimleri $0$'dan başlayarak numaralandırın. $[0, 2]$ için yukarı geçişler $(1, 2)$, $(3, 4)$ ve $(5, 7)$ zaman çiftleridir, yani $3$ tanedir. $[-1, 3]$ için $(1, 2)$ ve $(5, 7)$ çiftleridir, yani $2$ tanedir.
:::

::: solution exr:mconv-bounded
1. Aile $K$ sabitiyle baskılanır, bu yüzden düzgün integrallenebilirdir (@prop:pexp-bounded-lp-ui). @thm:mconv-ui iki iddiayı da verir.
2. @thm:mconv-doob gereğince $X_n$, hemen hemen kesin olarak sonlu bir limite yakınsar. Tam sayılardan oluşan yakınsak bir dizi, belli bir indisten sonra sabittir.
:::

::: solution exr:mconv-urn-hit
1. $(M_n)$ sınırlıdır, bu yüzden düzgün integrallenebilirdir ve @prop:mconv-ui-stopping içindeki 2. madde $\mathbb{E}[M_\tau] = \mathbb{E}[M_\infty] = \mathbb{E}[M_0] = \frac12$ verir. $\{\tau < \infty\}$ üzerinde $M_\tau \ge \frac34$, $\{\tau = \infty\}$ üzerinde $M_\tau = M_\infty \ge 0$ olur. Böylece $\frac12 \ge \frac34 \, \mathbb{P}(\tau < \infty)$.
2. $\{M_\infty > \frac34\}$ üzerinde, yeterince büyük her $n$ için $M_n > \frac34$ olur, bu yüzden $\tau < \infty$ olur. $M_\infty$ düzgün olduğundan $\mathbb{P}(\tau < \infty) \ge \mathbb{P}(M_\infty > \frac34) = \frac14$.
:::

::: solution exr:mconv-branching-l2
1. $\mathcal{F}_n$ verildiğinde $Z_{n+1}$, $Z_n$ tane bağımsız yavru sayısının toplamıdır, bu yüzden $\mathbb{E}[Z_{n+1}^2 \mid \mathcal{F}_n] = \sigma^2 Z_n + m^2 Z_n^2$ olur. $m^{2n+2}$'ye bölün.
2. Beklenen değerleri alın: $\mathbb{E}[W_{n+1}^2] = \mathbb{E}[W_n^2] + \sigma^2 m^n / m^{2n+2} = \mathbb{E}[W_n^2] + \sigma^2 m^{-n-2}$. $W_0 = 1$ ve $\mathbb{E}[W_n] = 1$ ile şunu elde ederiz:
$$ \operatorname{Var}(W_n) = \sum_{k=0}^{n-1} \sigma^2 m^{-k-2} = \frac{\sigma^2 (1 - m^{-n})}{m (m - 1)} . $$
3. Böylece $\mathbb{E}[W_n^2] \le 1 + \sigma^2 / (m(m - 1))$ olur ve @prop:mconv-lp gereğince $W_n \to W$ yakınsaması $L^2$ içinde, dolayısıyla $L^1$ içinde de geçerlidir. Bu durumda $\mathbb{E}[W] = \lim_n \mathbb{E}[W_n] = 1$ ve $W \ge 0$ olduğundan $\mathbb{P}(W > 0) > 0$.
4. Burada $m = \frac54$ ve $\sigma^2 = \frac94 - \frac{25}{16} = \frac{11}{16}$, bu yüzden $\operatorname{Var}(W) = \frac{11}{16} \big/ \frac{5}{16} = \frac{11}{5}$. Sonra $\operatorname{Var}(W_{30}) = \frac{11}{5}(1 - 0.8^{30}) = 2.1973$, çalıştırmadaki değer ise $2.2266$'dır.
:::

::: solution exr:mconv-double-or-nothing
1. Bir $\xi_k = 0$ olur olmaz $M_n = 0$ olur ve $\mathbb{P}(\xi_1, \ldots, \xi_n \ne 0) = 2^{-n} \to 0$. Böylece hemen hemen kesin olarak $M_n \to 0$ olur, ama $\mathbb{E}[M_n] = 1$'dir. $L^1$ içinde yakınsama yoktur, bu yüzden @thm:mconv-ui gereğince aile düzgün integrallenebilir değildir.
2. $\rho_k = \frac12 \sqrt{2} = 0.7071$ olduğundan $\prod_k \rho_k = 0$ olur ve @thm:mconv-kakutani içindeki 2. madde, 1. maddedeki gibi $M_\infty = 0$ verir.
3. Düzgün integrallenebilir olsaydı @thm:mconv-ui, $L^1$ içinde $M_n \to M_\infty$ verirdi ve $\mathbb{E}[M_\infty] = \mathbb{E}[M_0] = 1$ olurdu.
:::

::: solution exr:mconv-dyadic-square
1. $h = 2^{-n}$ ile ortalama $\frac1h \int_{jh}^{(j+1)h} u^2 \, du = \frac{h^2}{3} \big(3j^2 + 3j + 1\big)$ olur.
2. $U^2$ ve ortalama, uzunluğu $(2j + 1) h^2 \le 2h$ olan $[(jh)^2, ((j+1)h)^2]$ aralığındadır, çünkü $(j + 1) h \le 1$. $U = 0.7$ ve $n = 8$ için $j = 179$, ortalama $96\,661 / 196\,608 = 0.491643$ ve hata $0.001643$, yani $2^{-7} = 0.0078$'in altındadır.
:::

::: solution exr:mconv-l2-cauchy
1. $m < n$ için artımların ortogonalliği $\mathbb{E}[(X_n - X_m)^2] = \sum_{k=m+1}^n \mathbb{E}[D_k^2]$ verir. @eq:mconv-orthogonal gereğince $\sum_k \mathbb{E}[D_k^2]$ serisi yakınsar, bu yüzden kuyrukları $0$'a yakınsar.
2. $X_n = \sum_{k \le n} \varepsilon_k / k$ bir martingaldir ve $\mathbb{E}[X_n^2] = \sum_{k \le n} k^{-2} \le \frac{\pi^2}{6}$ olur. @prop:mconv-lp gereğince hemen hemen kesin olarak ve $L^2$ içinde yakınsar. Toplamın ortalaması $0$, varyansı $\frac{\pi^2}{6}$'dır.
:::

::: solution exr:mconv-polya-general
$R_n$ ve $T_n = r + b + nc$ sırasıyla kırmızı ve toplam sayılar, $M_n = R_n / T_n$ olsun. O zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[R_{n+1} \mid \mathcal{F}_n] = R_n + c M_n = R_n \frac{T_n + c}{T_n} , $$
Bu yüzden $(M_n)$ sınırlı bir martingaldir ve hemen hemen kesin yakınsar. $k$ tanesi kırmızı olan $n$ çekilişlik bir dizinin olasılığı, her çarpan $c$'ye bölündükten sonra şudur:
$$ \frac{\prod_{i<k} (r + ic) \, \prod_{i<n-k} (b + ic)}{\prod_{i<n} (r + b + ic)} = \frac{B(r/c + k, \, b/c + n - k)}{B(r/c, \, b/c)} , $$
Bu, @sec:mconv-polya içindeki formüldür ve $r$ ile $b$ yerine $r/c$ ile $b/c$ gelmiştir. @prop:mconv-polya ispatı gerçek parametreler için de çalışır. Böylece limitin yoğunluğu $\beta_{r/c, \, b/c}$ beta yoğunluğudur.
:::

::: solution exr:mconv-levy-borel-cantelli
1. $M_n$ integrallenebilirdir ve $p_{n+1}$'in tanımı gereğince $\mathbb{E}[1_{A_{n+1}} - p_{n+1} \mid \mathcal{F}_n] = 0$ olur.
2. Her $p_k$, $\mathcal{F}_{k-1}$-ölçülebilirdir, bu yüzden $\{\tau = n\}$ olayını $\mathcal{F}_n$-ölçülebilir olan $p_1, \ldots, p_{n+1}$ belirler. $\tau \wedge n$ zamanına kadar $p_k$ değerlerinin toplamı en çok $K$'dir, bu yüzden $M_{\tau \wedge n} \ge -\sum_{k \le \tau \wedge n} p_k \ge -K$.
3. Durdurulmuş $-M_{\tau \wedge n}$ martingali için $(-M_{\tau \wedge n})^+ \le K$ olur, bu yüzden @thm:mconv-doob gereğince hemen hemen kesin yakınsar. $\{\sum_n p_n \le K\}$ üzerinde $\tau = \infty$ olur, bu yüzden $M_n$ yakınsar ve $\sum_{k \le n} 1_{A_k} = M_n + \sum_{k \le n} p_k$ sınırlı kalır. $K = 1, 2, \ldots$ üzerinden birleşimi alın.
:::

::: solution exr:mconv-tail-zero-one
1. $1, -1, 1, -1, \ldots$ yolunda her çift $n$ için $S_n = 0$ olur. İlk adımını $-1$ yapın. O zaman her $S_n$ değeri $2$ düşer, bu yüzden $n \ge 1$ için $S_n \in \{-1, -2\}$ olur ve yeni yol $A$'da değildir. İki yol ikinci adımdan itibaren çakışır, bu yüzden $A \notin \sigma(X_2, X_3, \ldots)$.
2. $X_1, \ldots, X_n$ üzerindeki bir permütasyon, $m \ge n$ için $S_m$'yi değiştirmez, bu yüzden $A$'yı da değiştirmez. @thm:indep-hewitt-savage uygulanır.
3. $k \ge 1$ sabit olsun ve $\tau_k = \min\{n : S_n = k\}$ olsun. Durdurulmuş $S_{\tau_k \wedge n}$ yürüyüşü bir martingaldir (@prop:mart-stopped) ve değerleri en çok $k$'dir, bu yüzden @thm:mconv-doob gereğince hemen hemen kesin yakınsar. Adımları $\tau_k$'den önce $\pm 1$'dir, bu yüzden $\tau_k < \infty$ olur. Simetri gereği yürüyüş $-k$'ye de ulaşır. Böylece hemen hemen kesin olarak $\limsup_n S_n = \infty$ ve $\liminf_n S_n = -\infty$ olur. Adımları $\pm 1$ olan bir yürüyüş, pozitif bir değerle sonraki negatif bir değer arasında $0$'dan geçer. Böylece $\mathbb{P}(A) = 1$.
:::

::: solution exr:mconv-doob1953
1. Doob, @thm:mconv-doob koşulu olan $\sup_n \mathbb{E}\lvert x_n \rvert < \infty$ koşulunu ister.
2. $n \to -\infty$ için hiçbir koşul olmadan yakınsamayı ispatlar, çünkü en üst indisteki değer martingali kapatır. Bir martingal için yakınsama $L^1$ içinde de geçerlidir. Bu @thm:mconv-backward teoremidir.
3. İntegrallenebilir bir $x$ ve monoton bir σ-cebir ailesi için $\mathbb{E}[x \mid \mathcal{F}_n]$ limitini bulur: artan bir ailede bu $\mathbb{E}[x \mid \mathcal{F}_\infty]$, azalan bir ailede kesişime göre koşullu beklenen değerdir. Bunlar @thm:mconv-levy-upward ve @thm:mconv-backward teoremleridir.
:::

::: solution exr:mconv-kakutani1948
1. $\int (\sqrt{g} - 1)^2 \, d\mu = \int g \, d\mu - 2 \int \sqrt{g} \, d\mu + 1 = 2 - 2\rho$.
2. $x \in (0, 1]$ için $1 - x \le -\log x$ ve $x \in [\frac12, 1]$ için $-\log x \le 2(1 - x)$ eşitsizliklerini kullanın. $\prod_k \rho_k > 0$ ise $\sum_k (1 - \rho_k) \le -\sum_k \log \rho_k < \infty$ olur. $\sum_k (1 - \rho_k) < \infty$ ise yeterince büyük her $k$ için $\rho_k \ge \frac12$ olur ve ikinci sınır $-\sum_k \log \rho_k < \infty$ verir.
3. Kakutani, denk çarpanlar için sonsuz çarpım ölçülerinin $\prod_k \rho(\mu_k, \nu_k) > 0$ iken denk, $0$ iken ortogonal olduğunu ispatlar. Bu @prop:mconv-kakutani-measures önermesidir. Martingallerle değil, doğrudan $\rho$ integralleriyle çalışır.
:::

::: solution exr:mconv-ks-compute
1. $1$'den $5$'e kadar olan tohumlar $0.00597$, $0.00292$, $0.00258$, $0.00333$ ve $0.00210$ verir. Bunlar, örnekleme hatasının büyüklüğü olan $1/\sqrt{10^5} = 0.0032$ düzeyindedir. $M_{1000}$'in kendi dağılımı düzgün dağılımdan $1/1002$ uzaklıktadır.
2. $3$ tohumuyla $\beta_{1,2}$'ye uzaklık $0.00261$, düzgün dağılıma uzaklık $0.25074$'tür. Kesin değer $\max_\theta \big((2\theta - \theta^2) - \theta\big) = \max_\theta \theta(1 - \theta) = \frac14$'dir.
3. $M_{10}$, $k = 0, \ldots, 10$ için $(k + 1)/12$ değerlerini alır ve her birinin olasılığı $\frac{1}{11}$'dir (@exr:mart-polya). Düzgün dağılıma uzaklığı uç noktalarda $\frac{1}{12}$'dir ve beş tohum da $0.08333$ verir. Genel olarak uzaklık $1/(n + 2)$'dir.
:::

::: solution exr:mconv-lean-convergence
Normların supremumunu sonlu olan $R$ ile sınırlayın ve Mathlib teoremini $X$ alt martingaline uygulayın.

```lean
open MeasureTheory Filter Topology
open scoped ENNReal NNReal

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} (hX : Martingale X 𝒢 μ) (R : ℝ≥0)
    (hbdd : ∀ n, eLpNorm (X n) 1 μ ≤ R) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => X n ω) atTop (𝓝 c) := by
  have h : ⨆ n, eLpNorm (X n) 1 μ < ∞ := lt_of_le_of_lt (iSup_le hbdd) ENNReal.coe_lt_top
  filter_upwards [hX.submartingale.ae_tendsto_limitProcess h] with ω hω
  exact ⟨_, hω⟩
```
:::
