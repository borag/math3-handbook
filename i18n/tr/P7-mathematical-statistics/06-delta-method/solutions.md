---
title: Çözümler
source: content/P7-mathematical-statistics/06-delta-method/solutions.md
source_hash: "c5a60ffb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dlth-opening
1. Beklenen sayımlar her satırda $7.5$ ve $12.5$'tir. Demek ki $G = 2 \big( 10 \ln \frac{10}{7.5} + 10 \ln \frac{10}{12.5} + 5 \ln \frac{5}{7.5} + 15 \ln \frac{15}{12.5} \big) = 2.706$'dır.
2. Hiçbiri. $X^2$ ve $G$'de terimlerin yalnızca sırası değişir. $\hat\beta$ sayısı işaret değiştirir ve $W$ onun karesini içerir.
3. $W$, çünkü $\hat\beta$ sayımın logaritmasını, varyansı ise sayımın tersini içerir. $G$'de $0 \ln 0$ terimi $0$'dır.
:::

::: answer chk:dlth-delta
1. $3$'teki türevler $6$ ve $e^3$'tür. Limit dağılımları $N(0, 144)$ ve $N(0, 4 e^6)$'dır.
2. Evet. Her $\varepsilon > 0$ için $P(X_n \ne 0) = \frac1n \to 0$'dır, dolayısıyla $X_n = o_P(1)$ bile sağlanır. Ama her $n$ için $E X_n = 1$'dir.
3. @thm:wconv-mapping gereğince standart normal bir $Z$ ile $n^{1/4} \lvert T_n \rvert^{1/2} = \lvert \sqrt n \, T_n \rvert^{1/2} \Rightarrow \lvert Z \rvert^{1/2}$ olur. $\lvert t \rvert^{1/2}$ fonksiyonunun $0$'da türevi yoktur.
:::

::: answer chk:dlth-quantiles
1. Burada $f(q) = 1$ ve $p = \frac12$'dir, dolayısıyla varyans $\frac14$'tür.
2. Hemen hemen kesin olarak hiçbir veri $(1, 2]$'de değildir. Demek ki örneklem ortancası, $F_n(1) \ge \frac12$ ise en çok $1$, değilse en az $2$'dir. İki durumun da olasılığı $\frac12$'ye gider.
3. $Z_n(t)$'nin tanımında ve $t_n \to t$ limitinde. $f(q) = 0$ için $\hat q_n - q$ hatası $1/\sqrt n$ mertebesinden büyüktür.
:::

::: answer chk:dlth-projections
1. $\mu_2 X_1 + \mu_1 X_2 - \mu_1 \mu_2$.
2. Sabit bir $x$ için $E \max(x, X_2) = x \cdot x + \int_x^1 u \, du = x^2 + \frac12 (1 - x^2) = \frac12 (1 + x^2)$'dir.
3. $\theta$ sayısını ve $h_1$ fonksiyonunu. İkisi de bilinmeyen dağılıma bağlıdır, dolayısıyla $\hat U_n$ bir kestirim değil, ispatlar için bir araçtır.
:::

::: answer chk:dlth-rank
1. $\bar c = \frac nN$ ve $C_N^2 = n - N \bar c^2 = n - \frac{n^2}{N} = \frac{mn}{N}$'dir.
2. $T_n = R_1/(n + 1)$'dir ve $R_1$, $1, \ldots, n$ üzerinde düzgündür. Limit dağılımı $(0, 1)$ üzerindeki düzgün dağılımdır. @eq:dlth-noether koşulu sağlanmaz: maksimum $1 - \frac1n$'dir.
3. $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$ çiftlerinin dördü için iki taraf da $\frac12, 1, 0, \frac12$'dir. Demek ki $\hat\theta$, tek tek gözlemlerin fonksiyonlarının bir toplamıdır. Kendi izdüşümüdür ve $\rho_{mn} = 0$'dır.
:::

::: answer chk:dlth-wilks
1. İki: eşit olan üç ortalama iki denklemi sağlar.
2. Burada $r = k$ ve $\hat\theta^0 = \theta_0$'dır. İstatistikler $2(\ell_n(\hat\theta) - \ell_n(\theta_0))$, $n (\hat\theta - \theta_0)^{\mathsf T} I(\hat\theta) (\hat\theta - \theta_0)$ ve $n (P_n s_{\theta_0})^{\mathsf T} I(\theta_0)^{-1} P_n s_{\theta_0}$'dır.
3. Adım 2'de. Gerçek $\theta_0$ noktası $\Theta_0$'dadır, dolayısıyla $\hat\theta^0$ tutarlı olabilir ve log-olabilirliği en az yaklaşık $\ell_n(\theta_0)$'dır.
:::

::: answer chk:dlth-pearson
1. $8 - 1 - 2 = 5$.
2. $A^{\mathsf T} A$ bilgisi tersinir olmazdı ve $\hat\theta$ tek olmazdı. $\pi$ yalnızca $\theta_1 + \theta_2$'ye bağlıysa gerçekte bir parametre vardır ve o da bir serbestlik derecesine mal olur.
3. Hücreler yalnızca $4$ sayımın en az $3$ olduğunu söyler. $0.61$ ortalaması bu sayımların $3, 3, 3$ ve $4$ olduğunu kullanır.
:::

::: answer chk:dlth-boundary
1. Yanlış dağılım olan $\chi^2_1$, $0.078$ verir. Doğru dağılım bunun yarısını, $0.039$'u verir.
2. $\alpha = \frac\pi2$ için. O zaman $\cos \alpha = 0$ ve $I_{12} = 0$'dır: iki kestirim limitte bağımsızdır.
3. Kısıtlama olmadan $\theta_0$, $B$'nin bir iç noktasıdır, $\theta_1$'in kestirimi negatif olabilir ve limit dağılımı normaldir. Demek ki limit dağılımı $\chi^2_1$'dir. Bu test, mutlak değerce büyük negatif bir kestirim için de reddeder ve böylece düzeyinin yarısını boşa harcar.
:::

::: answer chk:dlth-f-test
1. $j$ numaralı gruptaki bir gözlem için $h_{ii} = 1/n_j$'dir. En büyüğü ancak ve ancak en küçük grup büyüklüğü sonsuza giderse $0$'a gider.
2. Bir izdüşümün izi, rankı olan $p$'dir. Demek ki $p/n$, $h_{ii}$'lerin ortalamasıdır ve en büyüğü $0$'a gidiyorsa o da $0$'a gider.
3. $\operatorname{RSS}/(n - p)$'nin limitinde ve $S_n$'nin $\sigma^2 U^{\mathsf T} U = \sigma^2 \mathbf{1}_q$ kovaryans matrisinde.
:::

::: answer chk:dlth-bootstrap
1. $x = \pm 1$ için. Terim $x$'in çift fonksiyonudur. Demek ki $P(\lvert \cdot \rvert \le x)$ içinde terimin iki katkısı birbirini götürür ve bu mertebede çarpıklık önemli değildir.
2. Son terim için olan $\varepsilon/\tau$ sınırında. $\tau = 0$ için $\Phi_\tau$ fonksiyonu $0$'da sıçrar ve ona yakınsama da düzgün değildir.
3. $0$'daki nokta kütlesidir, çünkü bütün $X_i^*$'lar $\bar X$'e eşittir.
:::

::: answer chk:dlth-computing
1. Ortalamayı ve $\frac1n \big( \sum_i (x_i - \bar x)^2 \big)^{1/2}$'yi. Bu, böleni $n$ olan standart sapmanın $\sqrt n$'ye bölümüdür.
2. $t = (\varphi(\bar X) - \varphi(\mu))/\mathrm{se}$ için $\varphi(\mu) = \varphi(\bar X) - t \, \mathrm{se}$'dir. En büyük $t$ en küçük $\varphi(\mu)$'yü verir.
3. @alg:dlth-delta algoritmasının bir çağrısı $2 \cdot 5 + 1 = 11$ değer gerektirir. Verinin kendisi için olan çağrıyla birlikte $11 \cdot 4001 = 44\,011$ değer vardır.
:::

## Alıştırmalar

::: solution exr:dlth-reciprocal
$1/t$ ve $\ln t$'nin $\mu$'deki türevleri $-1/\mu^2$ ve $1/\mu$'dür. Merkezî limit teoremi ve @thm:dlth-delta gereğince limit dağılımları $N(0, \sigma^2/\mu^4)$ ve $N(0, \sigma^2/\mu^2)$'dir. $\bar X \le 0$ için logaritma tanımlı değildir. Bunun olasılığı $0$'a gider, dolayısıyla orada herhangi bir değer kullanılabilir.

Üstel veri için $\sigma = \mu$'dür, dolayısıyla ikinci dağılım $N(0, 1)$'dir ve bilinmeyen içermez. $\mu$ için $\bar X e^{\pm 1.96/\sqrt n}$ aralığı varyansın bir kestirimini gerektirmez.
:::

::: solution exr:dlth-square
$\varphi(t) = t^2$ olsun. $\mu \ne 0$ için türev $2 \mu$'dür, dolayısıyla $\sqrt n \, (\bar X^2 - \mu^2) \Rightarrow N(0, 4 \mu^2 \sigma^2)$ olur. $\mu = 0$ için türev $0$'dır ve $H = 2$'dir. @thm:dlth-second-order gereğince standart normal bir $Z$ ile $n \bar X^2 \Rightarrow \sigma^2 Z^2$ olur. Demek ki $n \bar X^2/\sigma^2 \Rightarrow \chi^2_1$'dir ve hız $\sqrt n$ değil, $n$'dir.
:::

::: solution exr:dlth-log-odds
$\ln \frac{p}{1 - p}$ fonksiyonunun türevi $\frac{1}{p(1 - p)}$'dir ve $\sqrt{n_1} \, (\hat p_1 - p_1) \Rightarrow N(0, p_1 (1 - p_1))$ olur. @thm:dlth-delta gereğince $\ln \frac{\hat p_1}{1 - \hat p_1}$'in hatasının $\sqrt{n_1}$ ile çarpımının limit dağılımı $N(0, 1/(p_1(1 - p_1)))$'dir. Şunu alalım:
$$ v_1 = \frac{1}{n_1 p_1 (1 - p_1)} = \frac{1}{n_1 p_1} + \frac{1}{n_1 (1 - p_1)} , $$
$v_2$ de ikinci grup için aynısı olsun. Birinci satırdaki sayımların $n_1 p_1$'e ve $n_1 (1 - p_1)$'e bölümleri $1$'e yakınsar. Demek ki sayımların terslerinin toplamının $v_1 + v_2$'ye bölümü olasılıkta $1$'e yakınsar.

İki grup bağımsızdır ve $\hat\beta - \beta$, iki hatanın farkıdır. $\sqrt{v_1 + v_2}$'ye bölünürse $a^2 + b^2 = 1$ ve bağımsız $A_n, B_n \Rightarrow N(0, 1)$ ile $a A_n - b B_n$ olur. $a, b$ sayıları $n$'ye bağlı olabilir. Yakınsadıkları bir alt dizi üzerinde limit dağılımı $N(0, 1)$'dir. Demek ki bütün dizi için de $N(0, 1)$'dir.

Tablo için standart hata $\sqrt{0.475} = 0.689$'dur. $\beta$ için aralık $1.504 \pm 1.96 \cdot 0.689$, yani $(0.153, 2.855)$'tir. Bahis oranlarının oranı için aralık $(1.17, 17.4)$'tür.
:::

::: solution exr:dlth-median-mean
Ortalamanın hatasının $\sqrt n$ ile çarpımı $G_n (x - \mu)$'dür. Ortancadaki yoğunluk $f = \frac{1}{\sigma \sqrt{2 \pi}}$'dir, dolayısıyla @thm:dlth-bahadur gereğince ortancanın hatasına $g(x) = (\frac12 - \mathbf{1}\{x \le \mu\})/f$ fonksiyonu karşılık gelir. $g$'nin varyansı $\frac{1}{4 f^2} = \frac\pi2 \sigma^2$'dir. Kovaryans şudur:
$$ \frac1f E (X - \mu) \big( \tfrac12 - \mathbf{1}\{X \le \mu\} \big) = \frac{1}{2f} E \lvert X - \mu \rvert = \frac{\sigma \sqrt{2 \pi}}{2} \cdot \sigma \sqrt{\frac2\pi} = \sigma^2 . $$
Demek ki çiftin limit dağılımı, ortalaması $0$ ve kovaryans matrisi $\sigma^2 \begin{pmatrix} \pi/2 & 1 \\ 1 & 1 \end{pmatrix}$ olan normal dağılımdır. Farkın ortalamayla kovaryansı $\sigma^2 - \sigma^2 = 0$'dır. Normal bir limit dağılımında bu, bağımsızlık verir.
:::

::: solution exr:dlth-gini
Çekirdek, mertebesi $2$ olan $h(x, y) = \lvert x - y \rvert$'dir ve $E h^2 < \infty$'dur. @thm:dlth-u-statistics gereğince $\theta = E \lvert X_1 - X_2 \rvert$ ve $\zeta_1 = \operatorname{Var} h_1(X_1)$, $h_1(x) = E \lvert x - X_2 \rvert$ ile $\sqrt n \, (U_n - \theta) \Rightarrow N(0, 4 \zeta_1)$ olur.

Üstel dağılım ve $x \ge 0$ için şu sağlanır:
$$ h_1(x) = \int_0^x (x - y) e^{-y} \, dy + \int_x^\infty (y - x) e^{-y} \, dy = (x - 1 + e^{-x}) + e^{-x} . $$
Demek ki $\theta = 1 - 1 + 2 \cdot \frac12 = 1$'dir. $E e^{-X} = \frac12$, $E e^{-2X} = \frac13$ ve $E X e^{-X} = \frac14$ ile $\operatorname{Var} e^{-X} = \frac1{12}$ ve $\operatorname{Cov}(X, e^{-X}) = \frac14 - \frac12 = -\frac14$ elde ederiz. Böylece şu bulunur:
$$ \zeta_1 = \operatorname{Var} X + 4 \operatorname{Var} e^{-X} + 4 \operatorname{Cov}(X, e^{-X}) = 1 + \tfrac13 - 1 = \tfrac13 . $$
Limit dağılımı $N(0, \frac43)$'tür.
:::

::: solution exr:dlth-poisson-tests
Skor $\frac x\theta - 1$ ve bilgi $\frac1\theta$'dır. Kestirim $\bar x = \frac{50}{40} = 1.25$'tir. $\theta_0 = 1$ ile şunlar elde edilir:
$$ \begin{aligned} Q^L &= 2 n \big( \bar x \ln \tfrac{\bar x}{\theta_0} - \bar x + \theta_0 \big) = 80 \, (0.2789 - 0.25) = 2.314 , \\ Q^W &= n (\bar x - \theta_0)^2 / \bar x = 2.5/1.25 = 2.000 , \\ Q^S &= n (\bar x - \theta_0)^2 / \theta_0 = 40 \cdot 0.0625 = 2.500 . \end{aligned} $$
Üçü de $3.841$'in altındadır. Hiçbir test $\%5$ düzeyinde reddetmez.

Bütün sayımlar $0$ ise $\bar x = 0$ ve kestirilen varyans $0$'dır. Demek ki $\theta_0$'ın küçük değerleri veriyle uyuştuğu hâlde $Q^W$ her $\theta_0 > 0$ için sonsuzdur.
:::

::: solution exr:dlth-invariance
$\eta$ parametresine göre log-olabilirlik $\ell_n(g^{-1}(\eta))$'dır. Supremumu aynıdır, dolayısıyla $g(t)$ değeri için istatistik, $t$ değeri için olan eski istatistiğe eşittir. Demek ki $g(t)$ ancak ve ancak $t$ eski kümedeyse yeni kümededir. Artan ve sürekli bir $g$, bir aralığın uçlarını uçlara götürür.

$1.25$ ortalamasının standart hatası $\sqrt{1.25/40} = 0.1768$'dir. Doğrudan Wald aralığı $(0.904, 1.596)$'dır. Delta yöntemi gereğince logaritmanın standart hatası $0.1768/1.25 = 1/\sqrt{50}$'dir. Bu, $1.25 \, e^{\pm 1.96/\sqrt{50}}$, yani $(0.947, 1.649)$ verir. İki aralık farklıdır, demek ki Wald yöntemi parametreye bağlıdır.
:::

::: solution exr:dlth-symmetry
$i < j$ için $S_{ij} = N_{ij} + N_{ji}$ olsun. Hipotez altında log-olabilirlik, $\sum_i \pi_{ii} + \sum_{i < j} 2 \pi_{ij} = 1$ olmak üzere, $\sum_i N_{ii} \ln \pi_{ii} + \sum_{i < j} S_{ij} \ln \pi_{ij}$'dir. $\pi_{ii}$ ve $2 \pi_{ij}$ olasılıklarına göre bu, $\frac{a(a + 1)}{2}$ hücre üzerindeki bir dağılımın olabilirliğidir. Demek ki maksimum $\hat\pi_{ii} = N_{ii}/n$ ve $\hat\pi_{ij} = S_{ij}/2n$'dedir. Köşegendeki hücreler $0$ verir, simetrik iki hücre ise aynı terimi verir. Böylece şu bulunur:
$$ X_n^2 = \sum_{i < j} 2 \, \frac{(N_{ij} - S_{ij}/2)^2}{S_{ij}/2} = \sum_{i < j} \frac{(N_{ij} - N_{ji})^2}{N_{ij} + N_{ji}} . $$
$m = a^2$ hücre ve $k = \frac{a(a + 1)}{2} - 1$ parametre vardır. Parametrelerden $\pi$'ye dönüşüm afin ve birebirdir, dolayısıyla @thm:dlth-pearson teoreminin iki koşulu da sağlanır. Serbestlik derecesi $a^2 - 1 - k = \frac{a(a - 1)}{2}$'dir; her simetrik hücre çifti için bir tane.
:::

::: solution exr:dlth-two-variances
@ex:dlth-correlation örneğindeki gibi, örneklem varyansı iki ortalamanın bir fonksiyonudur ve $\sqrt n \, (S_1^2 - \sigma^2) = G_n \big( (X - \mu)^2 - \sigma^2 \big) + o_P(1)$'dir. Bölenin $n$ ya da $n - 1$ olması yalnızca $o_P(1)$ terimini değiştirir. Limitin varyansı $\sigma^4 (\kappa - 1)$'dir. Logaritmanın türevi $1/\sigma^2$'dir, dolayısıyla $\sqrt n \, (\ln S_1^2 - \ln \sigma^2) \Rightarrow N(0, \kappa - 1)$ olur. Örneklemler bağımsızdır, dolayısıyla şu sağlanır:
$$ \sqrt n \, \ln \frac{S_1^2}{S_2^2} \Rightarrow N(0, 2(\kappa - 1)) . $$
Normal veri için $\kappa = 3$ ve standart sapma $2$'dir. Demek ki test, limitte, mutlak değer $1.96 \cdot 2 = 3.92$'den büyükse reddeder. $\kappa = 6$ için standart sapma $\sqrt{10}$'dur ve büyüklük $2 \Phi(-3.92/\sqrt{10}) = 0.215$'tir. $n$ ile birlikte düzelmez. Ortalamalar için $F$ testinde böyle bir sorun yoktur (@thm:dlth-f-test).
:::

::: solution exr:dlth-quarter
$p$, $S$'nin $Z$'ye en yakın noktası olsun. $S$ bütün $t \ge 0$ için $tp$'yi içerdiğinden $Z - p$ ve $p$ vektörleri ortogonaldir. Demek ki $\lvert Z \rvert^2 - d(Z, S)^2 = \lvert p \rvert^2$'dir. Kutupsal koordinatlarda $Z$'nin açısı $[0, 2\pi)$ üzerinde düzgündür ve $\lvert Z \rvert$'den bağımsızdır. Üç durum vardır.

1. $\frac{\alpha}{2\pi}$ olasılıkla $Z \in S$'dir. O zaman $p = Z$'dir. Bu verildiğinde $\lvert p \rvert^2 = \lvert Z \rvert^2$'nin dağılımı $\chi^2_2$'dir.
2. $Z$ ile $S$'nin bir kenarı arasındaki açı $\frac\pi2$'den küçüktür ve $Z$, $S$'nin dışında, bu kenarın tarafındadır. Bunlar, her birinin açısı $\frac\pi2$ olan iki açısal bölgedir ve birlikte olasılıkları $\frac12$'dir. Böyle bir açısal bölgede koordinatları kenar boyunca ve ona dik olarak alın. İkisi de orada pozitiftir ve $p$ birincisini korur. İşaretler verildiğinde bunun karesinin dağılımı $\chi^2_1$'dir.
3. Kalan, açısı $2\pi - \alpha - \pi = \pi - \alpha$ olan bir açısal bölgedir. Burada $p = 0$'dır.

Bu, @eq:dlth-weights ağırlıklarını verir.

$I^{1/2} \{ h_1, h_2 \ge 0 \}$'ın kenarlarının yönleri $I^{1/2} e_1$ ve $I^{1/2} e_2$'dir. İç çarpımları $e_1^{\mathsf T} I e_2 = I_{12}$, uzunluklarının kareleri $I_{11}$ ve $I_{22}$'dir. Demek ki $\cos \alpha = I_{12} / \sqrt{I_{11} I_{22}}$'dir.

$\alpha = \frac\pi2$ için kritik değer $\frac12 P(\chi^2_1 > c) + \frac14 e^{-c/2} = 0.05$ denklemini çözer. Çözüm $c = 4.231$'dir. $2.706$ ile $\chi^2_2$'nin değeri olan $5.991$ arasındadır.
:::

::: solution exr:dlth-kendall
Çekirdek $h = \operatorname{sgn}(x - x') \operatorname{sgn}(y - y')$'dür. Bağımsız $X_1$ ve $Y_1$ için şu sağlanır:
$$ h_1(x, y) = E \operatorname{sgn}(x - X_2) \cdot E \operatorname{sgn}(y - Y_2) = (2F(x) - 1)(2G(y) - 1) . $$
$2F(X_1) - 1$ ve $2G(Y_1) - 1$ değişkenleri $(-1, 1)$ üzerinde düzgün ve bağımsızdır. Her birinin ortalaması $0$, varyansı $\frac13$'tür. Demek ki $\theta = 0$ ve $\zeta_1 = \frac19$'dur ve izdüşüm şudur:
$$ \frac2n \sum_{i=1}^n (2F(X_i) - 1)(2G(Y_i) - 1) . $$
Hemen hemen kesin olarak $h^2 = 1$ olduğundan $\zeta_2 = 1$'dir. Bir $\{i, j\}$ çifti için, tam olarak bir ortak indisi olan $2(n - 2)$ çift vardır. Böylece şu bulunur:
$$ \operatorname{Var} \hat\tau = \binom n2^{-1} \Big( 2(n - 2) \cdot \frac19 + 1 \Big) = \frac{2(2n + 5)}{9n(n - 1)} . $$
@thm:dlth-u-statistics gereğince $\sqrt n \, \hat\tau \Rightarrow N(0, \frac49)$ olur. Dağılım $F$ ve $G$'ye bağlı değildir.

$Y_1 = X_1$ için çekirdek hemen hemen kesin olarak $1$'dir. O zaman $\hat\tau = 1$ ve $\zeta_1 = 0$'dır.
:::

::: solution exr:dlth-equations
*Madde 1.* $\theta_0$'da $\dot\gamma$'nın $r$ satırı doğrusal bağımsızdır. Bütün $k$ satır $\mathbb{R}^k$'nin bir tabanını oluşturacak biçimde $a_{r+1}, \ldots, a_k$ vektörlerini ekleyin. Şunu alalım:
$$ g(\theta) = \big( \gamma(\theta), \, a_{r+1}^{\mathsf T} (\theta - \theta_0), \ldots, a_k^{\mathsf T} (\theta - \theta_0) \big) . $$
Bu dönüşüm iki kez sürekli türevlenebilirdir ve $\theta_0$'daki türevi tersinirdir. @thm:inverse-function gereğince $\theta_0$'ın bir komşuluğunu açık bir küme üzerine birebir götürür ve tersi olan $\kappa$ sürekli türevlenebilirdir. $\dot\kappa(\lambda) = \dot g(\kappa(\lambda))^{-1}$ türevi yine sürekli türevlenebilirdir, dolayısıyla $\kappa$ iki kez sürekli türevlenebilirdir. $\gamma = 0$ kümesi $g_1 = \cdots = g_r = 0$ kümesidir.

*Madde 2.* $K = I^{-1/2} \dot\gamma^{\mathsf T}$ olsun. @thm:dlth-delta gereğince $\sqrt n \, \gamma(\hat\theta) = \dot\gamma \hat h + o_P(1)$'dir. @thm:dlth-wilks teoreminin ispatının 4. adımındaki gibi şu sağlanır:
$$ Q_n^W = \lvert \Pi_K Z_n \rvert^2 + o_P(1) , $$
burada $\Pi_K$, $K$'nin görüntüsü üzerine izdüşümdür. Bu görüntü, $I^{1/2} \ker \dot\gamma$'nın ortogonal tümleyenidir. Demek ki $\gamma$ ve $\delta$'nın $\theta_0$'daki türevlerinin çekirdeğinin aynı olduğunu göstermek yeterlidir. $s \in \mathbb{R}^{k - r}$ olsun. Küçük $t$ için $\kappa(0, ts)$ noktası $\gamma$'nın, dolayısıyla $\delta$'nın da bir sıfırıdır. $t = 0$'daki türev $\dot\delta \dot\kappa (0, s) = 0$ verir. $\dot\kappa (0, s)$ vektörleri $\dot\gamma$'nın çekirdeğini doldurur. Demek ki bu çekirdek $\dot\delta$'nınkinin içindedir ve ikisinin de boyutu $k - r$'dir.
:::

::: solution exr:dlth-boot-square
$V^* = \sqrt n \, (\bar X^* - \bar X)$ olsun. @thm:dlth-bootstrap teoreminin ispatının, ortalamanın kendisine uygulanan ilk iki adımı gereğince, veri verildiğinde $V^*$'ın dağılım fonksiyonu, hemen hemen kesin olarak, $\Phi(\cdot/\sigma)$'ya düzgün yakınsar.

$n (\bar X^{*2} - \bar X^2) = V^* (V^* + 2 W_n)$'dir. Bu, ancak ve ancak $V^*$, uçlar hariç, $0$ ile $-2 W_n$ arasındaysa negatiftir. Normal dağılımın simetrisi gereğince bu aralığın olasılığı, $0$'a giden bir hata farkıyla, $\Phi(2 \lvert W_n \rvert/\sigma) - \frac12$'dir.

*Sonuç.* $\bar X^2 - 0$'ın gerçek dağılımının $0$'ın altında kütlesi yoktur, dolayısıyla $x < 0$ için $H_n(x) = 0$'dır. Bu yüzden $\sup_x \lvert \hat H_n(x) - H_n(x) \rvert$ en az $P^*(\bar X^{*2} < \bar X^2)$'dir. Merkezî limit teoremi gereğince bu, dağılımda $\Phi(2 \lvert Z \rvert) - \frac12$'ye yakınsar ve bu limit hemen hemen kesin olarak pozitiftir. $\lvert Z \rvert > 0.337$ ise $\frac14$'ten büyüktür ve bunun olasılığı $0.736$'dır. Demek ki uzaklık olasılıkta $0$'a gitmez.

*Doğru bir değişken.* $n (\bar X^* - \bar X)^2 = V^{*2}$'yi alın. Veri verildiğinde $\sigma^2 Z^2$'ye yakınsar ve @exr:dlth-square gereğince bu, $n \bar X^2$'nin limitidir. Demek ki bootstrap, ortalamanın $0$ olduğu hipotezine uymalıdır: önce veriyi ortalaması $0$ olacak biçimde kaydırır.
:::

::: solution exr:dlth-degenerate
*Madde 1.* $h_1(x) = \theta + \sum_j \lambda_j g_j(x) P g_j = \theta$'dır, dolayısıyla $\zeta_1 = 0$'dır. $S_j = \frac{1}{\sqrt n} \sum_i g_j(X_i)$ olsun. Bütün $i \ne l$ üzerinden $g_j(X_i) g_j(X_l)$'lerin toplamı $n S_j^2 - \sum_i g_j(X_i)^2$'dir. Böylece şu bulunur:
$$ n (U_n - \theta) = \frac{n}{n - 1} \sum_{j=1}^m \lambda_j \big( S_j^2 - P_n g_j^2 \big) . $$
@thm:lind-multivariate gereğince $(S_1, \ldots, S_m) \Rightarrow N(0, \mathbf{1}_m)$ ve olasılıkta $P_n g_j^2 \to 1$ olur. Şimdi iddiayı @thm:wconv-mapping ve @lem:dlth-rules lemmasının 3. kuralı verir.

*Madde 2.* Değerler $v_1, \ldots, v_m$, olasılıkları $\pi_a > 0$ olsun. Elemanları $M_{ab} = \sqrt{\pi_a} \, (h(v_a, v_b) - \theta) \sqrt{\pi_b}$ olan $M$ matrisi simetriktir. $u = (\sqrt{\pi_1}, \ldots, \sqrt{\pi_m})^{\mathsf T}$ olsun. $\zeta_1 = 0$ ise $h_1$ her değerde $\theta$'dır ve bu, $M u = 0$ demektir. $M$'nin özvektörlerinden oluşan ve $u$'yu içeren ortonormal bir taban alın. Özdeğerleri $\lambda_j$ olan öteki $e_j$ özvektörleri için $g_j(v_a) = e_{j,a}/\sqrt{\pi_a}$ olsun. O zaman $P g_j = u^{\mathsf T} e_j = 0$ ve $P g_i g_j = e_i^{\mathsf T} e_j$'dir. $M = \sum_j \lambda_j e_j e_j^{\mathsf T}$ eşitliğinden $h(v_a, v_b) - \theta = \sum_j \lambda_j g_j(v_a) g_j(v_b)$ elde ederiz.

*Madde 3.* $\sum_j N_j^2/\pi_j = \sum_{i, l} \mathbf{1}\{X_i = X_l\}/\pi_{X_i}$'dir. Böylece şu bulunur:
$$ X^2 = \sum_j \frac{N_j^2}{n \pi_j} - n = \frac1n \sum_{i, l} h(X_i, X_l) = (n - 1) U_n + \frac1n \sum_i h(X_i, X_i) . $$
Burada $h_1(x) = \pi_x/\pi_x - 1 = 0$'dır, dolayısıyla $\theta = 0$ ve $\zeta_1 = 0$'dır. $M$ matrisinin elemanları $\mathbf{1}\{a = b\} - \sqrt{\pi_a \pi_b}$'dir. Demek ki $M = \mathbf{1}_m - u u^{\mathsf T}$'dir; $u$ için özdeğeri $0$'dır ve $m - 1$ özdeğeri $1$'dir. 1. madde gereğince $n U_n \Rightarrow \sum_{j=1}^{m-1} (Z_j^2 - 1)$ olur. Son ortalama $\sum_j \pi_j (\frac{1}{\pi_j} - 1) = m - 1$'e yakınsar. Demek ki $X^2 \Rightarrow \chi^2_{m-1}$'dir.
:::

::: solution exr:dlth-sizes
Sayımların toplamının, ortalaması $0.2 n$ olan bir Poisson dağılımı vardır. Bir istatistiğin $3.841$'in üstünde olduğu bütün toplamlar üzerinden bunun olasılıklarını toplarız. $0$ toplamı için Wald testini ret sayarız, çünkü istatistiği sonsuzdur.

| $n$ | olabilirlik oranı | Wald | skor |
| --- | --- | --- | --- |
| $20$ | $0.040$ | $0.094$ | $0.069$ |
| $50$ | $0.056$ | $0.074$ | $0.037$ |
| $100$ | $0.043$ | $0.052$ | $0.056$ |
| $200$ | $0.049$ | $0.057$ | $0.047$ |

$n = 20$, $50$ ve $200$ için düzeyine en yakın olan olabilirlik oranı testi, $n = 100$ için ise Wald testidir. Küçük $n$ için Wald testi fazla sık reddeder: küçük bir toplam, kestirilen varyansı da küçültür. Büyüklükler yukarı aşağı sıçrar, çünkü toplam kesiklidir. Program, `examples/P7/asymp/asymp_test.go` içindeki `TestPoissonSizes`'tır.
:::

::: solution exr:dlth-lean
$s$, $\varphi$'nin $\theta$'daki eğim fonksiyonu olsun; $\theta$'nın kendisindeki değeri $\varphi'(\theta)$'dır. Mathlib'de bu, `dslope φ θ`'dır. $\theta$'da süreklidir ve her $t$ için $\varphi(t) - \varphi(\theta) = (t - \theta) \, s(t)$'dir. Demek ki olasılıkta $s(T_n) \to \varphi'(\theta)$ olur ve $r_n (T_n - \theta) \cdot s(T_n)$ çarpımı için Slutsky teoremi ispatı bitirir.

```lean
open MeasureTheory Filter

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {μ : Measure Ω} [IsProbabilityMeasure μ] {ν : Measure Ω'} [IsProbabilityMeasure ν]
    (T : ℕ → Ω → ℝ) (Z : Ω' → ℝ) (r : ℕ → ℝ) (θ : ℝ) (φ : ℝ → ℝ)
    (hφ : Measurable φ) (hd : DifferentiableAt ℝ φ θ) (hm : ∀ n, AEMeasurable (T n) μ)
    (hT : TendstoInMeasure μ T atTop (fun _ => θ))
    (h : TendstoInDistribution (fun n ω => r n * (T n ω - θ)) atTop Z (fun _ => μ) ν) :
    TendstoInDistribution (fun n ω => r n * (φ (T n ω) - φ θ)) atTop
      (fun ω => Z ω * deriv φ θ) (fun _ => μ) ν := by
  have hs : Measurable (dslope φ θ) := by
    have he : dslope φ θ =
        fun b => if b = θ then deriv φ θ else (b - θ)⁻¹ * (φ b - φ θ) := by
      ext b
      split_ifs with hb
      · rw [hb, dslope_same]
      · rw [dslope_of_ne _ hb, slope_def_field, div_eq_inv_mul]
    rw [he]
    exact Measurable.ite (measurableSet_singleton θ) measurable_const (by fun_prop)
  have hc : ContinuousAt (dslope φ θ) θ := continuousAt_dslope_same.mpr hd
  have hY : TendstoInMeasure μ (fun n ω => dslope φ θ (T n ω)) atTop
      (fun _ => deriv φ θ) := by
    rw [tendstoInMeasure_iff_dist] at hT ⊢
    intro ε hε
    obtain ⟨δ, hδ, hb⟩ := Metric.continuousAt_iff.mp hc ε hε
    refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds (hT δ hδ)
      (fun _ => zero_le) (fun n => measure_mono fun ω hω => ?_)
    by_contra hlt
    have h1 := hb (not_le.mp hlt)
    rw [dslope_same] at h1
    exact absurd hω (not_le.mpr h1)
  have key := h.continuous_comp_prodMk_of_tendstoInMeasure_const
    (g := fun p : ℝ × ℝ => p.1 * p.2) (by fun_prop) hY (fun n => hs.comp_aemeasurable (hm n))
  convert key using 3 with n ω
  rw [← sub_smul_dslope φ θ (T n ω), smul_eq_mul, mul_assoc]
```

Bu ispat bir kalan terim gerektirmez. $r_n$ hızı keyfîdir, çünkü `hT` bir varsayımdır. `hs` adımı, eğim fonksiyonunun ölçülebilir olduğunu gösterir.
:::
