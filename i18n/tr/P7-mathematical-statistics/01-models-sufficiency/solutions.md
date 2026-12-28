---
title: Çözümler
source: content/P7-mathematical-statistics/01-models-sufficiency/solutions.md
source_hash: "6f92fd13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smod-opening
1. İki kutuyla @eq:smod-given-sum gereğince olasılık $\frac{6!}{4! \, 2!} \, 2^{-6} = \frac{15}{64}$'tür.
2. En büyük değer $(1, 0)$, $(0, 1)$ ve $(1, 1)$ ikilileri için $1$'dir; bunların olasılıkları $p(1 - p)$, $p(1 - p)$ ve $p^2$'dir. En büyük değerin $1$ olduğu verildiğinde $(1, 1)$ ikilisinin olasılığı $\frac{p^2}{2p(1 - p) + p^2} = \frac{p}{2 - p}$'dir. Bu $p$'ye bağlıdır, dolayısıyla $p$ olmadan kimse ikiliyi çekemez.
3. İlk beş sayımın toplamı ve son beş sayımın toplamı. Bu iki toplam verildiğinde her yarının parçacıkları kendi beş saniyesine eşit olasılıklarla düşer.
:::

::: answer chk:smod-models
1. $\theta_j = j$ alın. $N$, $(0, j)$ üzerindeki her düzgün dağılım için sıfır kümesiyse $N \cap (0, \infty)$'un Lebesgue ölçüsü $0$'dır, dolayısıyla $N$ modelin her dağılımı için sıfır kümesidir. Bir $\theta_1$ değeri yetmez: $(\theta_1, \theta_1 + 1)$ aralığı $P_{\theta_1}$ için sıfır kümesidir ama $P_{\theta_1 + 1}$ için değildir.
2. Birinci aile baskın ölçülü değildir. Her gerçek noktadaki nokta kütlesini içerir, dolayısıyla bir baskın ölçü her noktada pozitif olur; @ex:smod-not-dominated içindeki akıl yürütme bunu dışlar. İkinci ailenin baskın ölçüsü sayma ölçüsüdür.
3. $\mu$'nün yerine sonlu bir ölçü koyan ilk adımda. O zaman $\mu(S_C) \le \mu(\mathcal{X}) < \infty$ olur, dolayısıyla $s$ supremumu sonludur ve @eq:smod-largest içindeki $s - s = 0$ anlamlıdır.
:::

::: answer chk:smod-sufficiency
1. $T(x) = (t_1, t_2) = \big( \sum_i x_i, \sum_i x_i^2 \big)$, $h = 1$ ve $g_{m, \sigma}(t_1, t_2) = (2\pi\sigma^2)^{-n/2} \exp\big( \frac{m t_1}{\sigma^2} - \frac{t_2}{2\sigma^2} - \frac{n m^2}{2\sigma^2} \big)$ alın.
2. Evet. $\kappa(t, \cdot)$ çekirdeği $t$ noktasındaki nokta kütlesidir. Önerme hemen hemen kesin olarak $X' = X$ verir, dolayısıyla yeni örneklem eskisidir.
3. $T = t_0$ olsun. $\kappa(t_0, \cdot) = N(0, 1)$ çekirdeği @eq:smod-sufficient eşitliğini sağlar. $P^* = N(0, 1)$'e göre yoğunluk $1$'dir ve bu, $T$'nin bir fonksiyonudur. Lebesgue ölçüsüne göre yoğunluk sabit değildir. Bu yoğunluk, @eq:smod-factorization içindeki $h$ çarpanıdır.
:::

::: answer chk:smod-minimal
1. Toplam, @eq:smod-poisson-joint ve @thm:smod-factorization gereğince yeterlidir. Bütün dağılımların sıfır kümeleri aynıdır ve @eq:smod-poisson-joint gereğince $p_2(x)/p_1(x) = e^{-10} \, 2^s$'dir. Demek ki $s = 10/\ln 2 + \log_2 (p_2/p_1)$, tek bir oranın bir fonksiyonudur ve @cor:smod-ratio-test uygulanır.
2. $S$, ikilinin birinci bileşenidir, dolayısıyla ikilinin bir fonksiyonudur. İkili, $S$'nin bir fonksiyonu değildir: toplamı $36$ olan iki örneklemin ilk değerleri farklı olabilir ve ikisinin de olasılığı pozitiftir.
3. İlk satır. Baskın bir ölçü yoktur, dolayısıyla @lem:smod-halmos-savage bir $P^*$ vermez ve $f_\theta$ yoğunlukları yoktur.
:::

::: answer chk:smod-exponential
1. $A''(\eta) = n \frac{e^\eta}{(1 + e^\eta)^2} = n p (1 - p)$.
2. Üs $(\eta_1 + 2\eta_2) x$'tir ve $h$, $N(0, 1)$'in yoğunluğudur. Bu biçim tam ranklı değildir, çünkü $\langle (2, -1), T \rangle = 2x - 2x = 0$ sabittir. $\eta \mapsto P_\eta$ dönüşümü birebir değildir: $\eta_1 + 2\eta_2 = \theta$ değeri aynı olan bütün $\eta$'lar $N(\theta, 1)$ dağılımını verir.
3. $\Xi$'nin sınırında olan bir noktasında $T$'nin ortalaması sonsuz olabilir. Bir örnek, $T(x) = x$ ve Lebesgue ölçüsü ile $(0, \infty)$ üzerindeki $h(x) = \frac{1}{1 + x^2}$'dir. Burada $\Xi = (-\infty, 0]$ ve $\int_0^\infty \frac{x}{1 + x^2} dx = \infty$'dur.
:::

::: answer chk:smod-completeness
1. $X$ tam değildir, çünkü bütün $\theta$ değerleri için $E_\theta X = 0$'dır ve $X$, $0$ değildir. $\lvert X \rvert$ istatistiği tamdır: $(0, \frac12)$ içindeki bütün $\theta$'lar için $\varphi(0)(1 - 2\theta) + 2\theta \varphi(1) = 0$ olsun. Sol taraf $\theta$'ya göre bir polinomdur, dolayısıyla $\varphi(0) = 0$ ve ardından $\varphi(1) = 0$ olur.
2. $U$ yeterlidir, dolayısıyla $a$, $\theta$'ya bağlı değildir ve $a(U)$ bir istatistiktir. $T$ yeterlidir, dolayısıyla $b$, $\theta$'ya bağlı değildir. $b - J$ ancak o zaman, tamlığın uygulanabileceği tek bir fonksiyondur.
3. $c_1 = -W_1 = -3$ ve $2 c_2 = -(W_1 c_1 + W_2) = 9 - 5 = 4$'tür, dolayısıyla $P(z) = 1 - 3z + 2z^2 = (1 - z)(1 - 2z)$ olur. Sıfırlar $1$ ve $\frac12$'dir, dolayısıyla $x_1 = 1$ ve $x_2 = 2$'dir.
:::

::: answer chk:smod-basu
1. Maksimum yeterlidir, çünkü $(0, \infty)^n$ üzerindeki $\theta^{-n} \mathbf{1}\{x_{(n)} < \theta\}$ yoğunluğu onun bir fonksiyonudur. Maksimum tamdır. $X_{(1)}/X_{(n)}$ oranı, bütün değerler $\theta$ ile çarpılırsa değişmez, dolayısıyla dağılımı bütün $\theta$ değerleri için aynıdır. Basu teoremi bağımsızlığı verir.
2. Tek bir dağılım altında, sıfır kümeleri farkıyla, yoktur. Böyle bir $V$ istatistiği kendisinden bağımsızdır, dolayısıyla her $D$ Borel kümesi için $P_\theta(V \in D) = P_\theta(V \in D)^2$ olur. Bütün bu olasılıklar $0$ ya da $1$'dir. Demek ki $V$'nin dağılım fonksiyonu yalnızca $0$ ve $1$ değerlerini alır ve $V$, $P_\theta$ altında hemen hemen kesin olarak sabittir. Bu sabit $\theta$'ya bağlı olabilir: $j$ doğal sayı olmak üzere $(j, j + 1)$ üzerindeki düzgün dağılımlar için $V = \lfloor X \rfloor$ alın.
3. $R = 0.5$ verildiğinde $M - \theta$ farkı $(-0.25, 0.25)$ üzerinde düzgün dağılımlıdır. Pay $0.225/0.25$, yani $\%90$'dır.
:::

::: answer chk:smod-conditional
1. Koşullu dağılım, deneme sayısı $6$ ve olasılığı $\frac{e^\theta}{1 + e^\theta} = \frac23$ olan binom dağılımıdır. Demek ki $6$'nın olasılığı $\big( \frac23 \big)^6 = \frac{64}{729} = 0.088$'dir.
2. $p$ ve $p'$ olasılıkları $1 - p$ ve $1 - p'$ olur. İki bahis oranı da çarpmaya göre tersine dönüşür, dolayısıyla $\psi$, $1/\psi$ olur.
3. $\mu$ ölçüsü, Lebesgue ölçüsü gibi sonsuz olabilir ve $\{T \in C\}$ kümelerinin bile ölçüsü sonsuz olabilir. O zaman $\mu$ altında bir koşullu dağılım yoktur. Modelin bir dağılımı bir olasılıktır, dolayısıyla @thm:cexp-regular-exists uygulanır.
:::

::: answer chk:smod-computing
1. Burada $T(x) = x$ ve $K = [0, \infty)$'dur. Kestirim ancak ve ancak $\bar x$ ortalaması pozitifse vardır. Bu, hemen hemen kesin olarak geçerlidir.
2. $\ell(\eta) = 2\eta - e^\eta$'dır, dolayısıyla $\ell'(0) = 1$, $A''(0) = 1$ ve $d = 1$ olur. Yeni değer $\ell(1) = 2 - e = -0.718$'dir; bu, $\ell(0) = -1$'den ve programın $-1 + \frac14 = -0.75$ sınırından da büyüktür. Bu yüzden adım yarıya indirilmez. Adım çözümü aşar: $\lambda = e$, $\bar t = 2$'den büyüktür.
3. Gözlenen küme $B + 1$ kümeden biridir ve $D$ değeri en az kendisi kadardır. $0$ değeriyle, $p$-değerinin en çok $\alpha$ olma olasılığı her $\alpha > 0$ için pozitif olurdu ve $\alpha < \frac{1}{B + 1}$ için $\alpha$'dan büyük olabilirdi.
:::

## Alıştırmalar

::: solution exr:smod-uniform-likelihood
$(0, \infty)^n$ üzerinde yoğunluk $p_\theta(x) = \theta^{-n} \mathbf{1}\{x_{(n)} < \theta\}$'dır. Bu, $\theta$'nın ve $T(x) = x_{(n)}$'nin bir fonksiyonudur, dolayısıyla maksimum, $h(x) = \mathbf{1}\{x_{(1)} > 0\}$ ile @thm:smod-factorization gereğince yeterlidir. $0.5$, $2$, $1.2$ örneklemi için olabilirlik fonksiyonu $\theta \le 2$ için $0$, $\theta > 2$ için $\theta^{-3}$'tür. Grafik $\theta = 2$ noktasında $0$'dan $\frac18$'e sıçrar, sonra azalır.
:::

::: solution exr:smod-beta
Yoğunluk $(0, 1)$ üzerinde $\frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} x^{a - 1} (1 - x)^{b - 1}$'dir. $(0, 1)$ üzerindeki Lebesgue ölçüsüne göre $\eta = (a, b)$, $T(x) = (\ln x, \ln(1 - x))$ ve $h(x) = \frac{1}{x(1 - x)}$ alın. O zaman şu geçerlidir:
$$ A(\eta) = \ln \Gamma(\eta_1) + \ln \Gamma(\eta_2) - \ln \Gamma(\eta_1 + \eta_2) . $$
$x^{\eta_1 - 1} (1 - x)^{\eta_2 - 1}$'in integrali ancak ve ancak iki sayı da pozitifse sonludur, dolayısıyla $\Xi = (0, \infty)^2$'dir. @eq:smod-cumulants gereğince şu geçerlidir:
$$ E \ln X = \partial_1 A(a, b) = \frac{\Gamma'(a)}{\Gamma(a)} - \frac{\Gamma'(a + b)}{\Gamma(a + b)} . $$
:::

::: solution exr:smod-exponential-split
$(x_1, x_2) \mapsto (x_1, x_1 + x_2)$ dönüşümünün determinantı $1$'dir. Dolayısıyla $(X_1, S)$'nin yoğunluğu $0 < x_1 < s$ için $b^2 e^{-bs}$, başka yerlerde $0$'dır. $S$'nin yoğunluğu $x_1$ üzerinden integral, yani $b^2 s e^{-bs}$'dir. Oran $(0, s)$ üzerinde $\frac1s$'dir; bu, düzgün yoğunluktur. $b$'yi içermez. Yeni bir ikili için $(0, 1)$ üzerindeki düzgün dağılımdan $U$ çekin ve $(sU, s(1 - U))$ alın.
:::

::: solution exr:smod-geometric
$p (1 - p)^x = e^{x \ln(1 - p) + \ln p}$'dir. Demek ki $\eta = \ln(1 - p)$, $\Xi = (-\infty, 0)$, sayma ölçüsüne göre $h = 1$ ve $A(\eta) = -\ln p = -\ln(1 - e^\eta)$ olur. O zaman şunlar geçerlidir:
$$ E X = A'(\eta) = \frac{e^\eta}{1 - e^\eta} = \frac{1 - p}{p} , \qquad \operatorname{Var} X = A''(\eta) = \frac{e^\eta}{(1 - e^\eta)^2} = \frac{1 - p}{p^2} . $$
:::

::: solution exr:smod-one-to-one
1. $\kappa$, $T$'nin çekirdeği olsun, $V = f(T)$ olsun, $D$, $f$'nin görüntüsü olsun ve bir $t_0$ değeri sabitleyin. $v \in D$ için $\kappa'(v, B) = \kappa(f^{-1}(v), B)$, $v \notin D$ için $\kappa'(v, B) = \kappa(t_0, B)$ alın. $D$ ve $f^{-1}$ ölçülebilir olduğundan bu bir olasılık çekirdeğidir. $V \in C$ olayı $T \in f^{-1}(C)$ olayıdır. Dolayısıyla şu geçerlidir:
$$ \begin{aligned} P_\theta(X \in B, \, V \in C) &= \int_{f^{-1}(C)} \kappa(t, B) \, P_\theta^T(dt) = \int_{f^{-1}(C)} \kappa'(f(t), B) \, P_\theta^T(dt) \\ &= \int_C \kappa'(v, B) \, P_\theta^V(dv) . \end{aligned} $$
$\kappa'$ çekirdeği $\theta$'ya bağlı değildir, dolayısıyla $V$ yeterlidir.
2. $T = t_0$ sabit olsun. $T$ yeterliyse, $C$ olarak bütün uzay alındığında @eq:smod-sufficient bütün $\theta$ değerleri için $P_\theta(X \in B) = \kappa(t_0, B)$ verir, dolayısıyla bütün dağılımlar eşittir. Bütün dağılımlar $P$'ye eşitse $\kappa(t_0, \cdot) = P$, bütün $\theta$ değerleri için iş gören bir çekirdektir.
:::

::: solution exr:smod-three-normals
$s = \sum_i x_i$ toplamı yeterlidir, çünkü $p_\theta(x) = e^{\theta s - n\theta^2/2} \, p_0(x)$'tir. Üç dağılımın sıfır kümeleri aynıdır ve $p_1(x)/p_0(x) = e^{s - n/2}$'dir. Demek ki $s$ bu oranın bir fonksiyonudur ve @cor:smod-ratio-test gereğince minimal yeterlidir.

Toplam tam değildir. $\varphi = c_1 \mathbf{1}_{[0, 1)} + c_2 \mathbf{1}_{[1, 2)} + c_3 \mathbf{1}_{[2, 3)} + c_4 \mathbf{1}_{[3, 4)}$ olsun. $\theta = 0, 1, 2$ için $E_\theta \varphi(S) = 0$ koşulları, dört sayı için üç doğrusal denklemdir. Demek ki $0$ olmayan bir çözüm vardır. Bu $\varphi$ sınırlıdır ve $\varphi(S)$'nin hemen hemen kesin olarak $0$ olduğu doğru değildir. Demek ki toplam, sınırlı tam bile değildir.
:::

::: solution exr:smod-uniform-max
$0 < t < \theta$ için $P_\theta(X_{(n)} \le t) = (t/\theta)^n$'dir, dolayısıyla maksimumun $(0, \theta)$ üzerindeki yoğunluğu $n t^{n - 1} \theta^{-n}$'dir. Bütün $\theta > 0$ için $E_\theta \varphi(X_{(n)}) = 0$ olsun. O zaman şu geçerlidir:
$$ \int_0^\theta \varphi^+(t) \, t^{n - 1} dt = \int_0^\theta \varphi^-(t) \, t^{n - 1} dt < \infty \qquad \text{şu değerlerin hepsi için: } \theta > 0 . $$
Demek ki $(0, \infty)$ üzerindeki $\nu_\pm(dt) = \varphi^\pm(t) \, t^{n - 1} dt$ ölçüleri her $(0, \theta]$ aralığında sonlu değerlerle aynıdır. Bu aralıklar kesişim altında kapalıdır ve Borel kümelerini üretir, dolayısıyla $\nu_+ = \nu_-$ olur. İki ölçüden biri $\{\varphi > 0\}$ üzerinde, öteki tümleyen üzerinde $0$'dır, dolayısıyla ikisi de $0$'dır. Buradan $(0, \infty)$ üzerinde hemen her yerde $\varphi = 0$ ve her $\theta$ için hemen hemen kesin olarak $\varphi(X_{(n)}) = 0$ çıkar.
:::

::: solution exr:smod-shifted
$b$'yi sabitleyin ve yalnızca $a$ değişsin. Örneklemin yoğunluğu şudur:
$$ e^{nba} \, \mathbf{1}\{x_{(1)} > a\} \cdot b^n e^{-b \sum_i x_i} , $$
Dolayısıyla $X_{(1)}$, @thm:smod-factorization gereğince bu model için yeterlidir. $t > a$ için $P(X_{(1)} > t) = e^{-nb(t - a)}$'dır, dolayısıyla $X_{(1)}$'in $(a, \infty)$ üzerindeki yoğunluğu $nb \, e^{-nb(t - a)}$'dır.

*$X_{(1)}$ tamdır.* Bütün $a$'lar için $E_a \varphi(X_{(1)}) = 0$ olsun. O zaman $\varphi^\pm(t) \, e^{-nbt} dt$ ölçüleri her $(a, \infty)$ yarı doğrusunda sonlu değerlerle aynıdır. Dolayısıyla bütün $(a, a']$ aralıklarında, yani bütün Borel kümelerinde aynıdır ve önceki çözümdeki gibi hemen her yerde $\varphi = 0$ olur.

*İkinci istatistik yardımcıdır.* Bütün değerlerden $a$ çıkarılırsa $\sum_i (X_i - X_{(1)})$ toplamı değişmez. Bu yüzden dağılımı her $a$ için, $a = 0$'a ait olan dağılımdır. @thm:smod-basu gereğince iki istatistik her $a$ ve sabit $b$ için bağımsızdır. $b$ keyfî olduğundan modelin her dağılımı altında bağımsızdırlar.
:::

::: solution exr:smod-bounded-only
$(0, 1)$ içindeki bütün $\theta$'lar için $E_\theta \varphi(X) = 0$ olsun. Bu şu demektir:
$$ \sum_{x = 0}^\infty \varphi(x) \, \theta^x = -\varphi(-1) \, \frac{\theta}{(1 - \theta)^2} = -\varphi(-1) \sum_{x = 0}^\infty x \, \theta^x . $$
$(0, 1)$ üzerinde aynı olan iki kuvvet serisinin katsayıları aynıdır, dolayısıyla $x \ge 0$ için $\varphi(x) = -x \, \varphi(-1)$ olur. $\varphi$ sınırlıysa $\varphi(-1) = 0$ ve $\varphi = 0$'dır. Demek ki $X$ sınırlı tamdır. $\varphi(-1) = -1$ için bütün değerlerde $\varphi(x) = x$ elde ederiz. Demek ki bütün $\theta$ değerleri için $E_\theta X = 0$'dır, $\lvert X \rvert$'in ortalaması sonludur ve $X$, $0$ değildir. Dolayısıyla $X$ tam değildir.
:::

::: solution exr:smod-space-shapes
$\int e^{\eta x} h(x) \, dx$ integraline $\infty$ ve $-\infty$ yakınında bakarız.

- $h(x) = \frac{e^{-\lvert x \rvert}}{1 + x^2}$ için integrand $x > 0$ iken $\frac{e^{(\eta - 1) x}}{1 + x^2}$'dir ve ancak ve ancak $\eta \le 1$ ise integrallenebilirdir. Aynı biçimde $x < 0$ parçası $\eta \ge -1$ ister. Demek ki $\Xi = [-1, 1]$'dir.
- $x \ge 0$ için $h(x) = \frac{e^{-x}}{1 + x^2}$, $x < 0$ için $h(x) = e^x$ olsun. Birinci parça $\eta \le 1$ ister. İkinci parça $\int_{-\infty}^0 e^{(\eta + 1) x} dx$'tir ve ancak ve ancak $\eta > -1$ ise sonludur. Demek ki $\Xi = (-1, 1]$'dir.
- $h(x) = \frac{1}{1 + x^2}$ için integral $\eta = 0$ iken $\pi$'dir. $\eta > 0$ için integrand $x \to \infty$ iken, $\eta < 0$ için ise $x \to -\infty$ iken sonsuza ıraksar. Demek ki $\Xi = \{0\}$'dır.
:::

::: solution exr:smod-double-exponential
Sıralanmış örneklem @ex:smod-ordered gereğince yeterlidir. Bütün dağılımların yoğunlukları pozitiftir, dolayısıyla sıfır kümeleri aynıdır. $\theta_1, \theta_2, \ldots$ rasyonel sayıların bir listesi olsun. Rasyonel bir $\theta$ için $p_\theta(x)/p_0(x)$ oranı, @cor:smod-ratio-test içindeki dizinin iki teriminin oranıdır ve $e^{-D(\theta)}$'ya eşittir; burada
$$ D(\theta) = \sum_i \lvert x_i - \theta \rvert - \sum_i \lvert x_i \rvert . $$
Dolayısıyla bir sıfır kümesinin dışında dizi, her rasyonel $\theta$ için $D(\theta)$'yı belirler. $D$ fonksiyonu parçalı doğrusaldır ve $\theta$'nın sağındaki eğimi, $x_i \le \theta$ olanların sayısı eksi $x_i > \theta$ olanların sayısıdır. $r(\theta)$, $x_i \le \theta$ olanların sayısı olsun. Rasyonel bir $\theta$ için şu geçerlidir:
$$ 2 r(\theta) - n = \lim_{m \to \infty} m \Big( D\big( \theta + \tfrac1m \big) - D(\theta) \Big) , $$
Bu, dizinin ölçülebilir bir fonksiyonudur. $1 \le j \le n$ için $x_{(j)}$ değeri, $r(\theta) \ge j$ olan bütün rasyonel $\theta$'ların infimumudur. Sayılabilir bir küme üzerinden infimum ölçülebilirdir: $x_{(j)} < c$ ancak ve ancak bir rasyonel $\theta < c$ için $r(\theta) \ge j$ ise geçerlidir. Demek ki sıralanmış örneklem dizinin ölçülebilir bir fonksiyonudur ve @cor:smod-ratio-test onun minimal yeterli olduğunu gösterir.
:::

::: solution exr:smod-subfamily
$T(x) = x$ birim dönüşümü, çekirdeği $t$ noktasındaki nokta kütlesi olmak üzere, her model için yeterlidir. $\{P_1, P_2\}$ için iki dağılımın sıfır kümeleri aynıdır ve $P_1(x)/P_2(x)$ oranı $0$ noktasında $\frac32$, $1$ noktasında $\frac34$'tür. $\{2, 3\}$ kümesi bu model için sıfır kümesidir. Demek ki bir sıfır kümesinin dışında $x$, oranın bir fonksiyonudur ve $T$, @cor:smod-ratio-test gereğince $\{P_1, P_2\}$ için minimal yeterlidir.

Şimdi üç dağılımın hepsini ve $S(x) = \min(x, 2)$'yi alın. $S$ yeterlidir: çekirdek $0$ ve $1$ için o noktadaki nokta kütlesidir, $t = 2$ için ise $2$ ve $3$'ün her birine $\frac12$ olasılık verir. Ama $T$, bir sıfır kümesinin dışında $S$'nin bir fonksiyonu değildir, çünkü $2$ ve $3$'ün $P_3$ altındaki olasılıkları pozitiftir ve $S(2) = S(3)$'tür. Demek ki $T$ minimal değildir. @thm:smod-minimal-ratio teoreminin 2. maddesinde alt ailenin sıfır kümeleri bütün modelinkiler olmalıdır. Burada $\{2, 3\}$, $P_1$ ve $P_2$ için sıfır kümesidir ama $P_3$ için değildir.

$S$ istatistiği minimal yeterlidir. $P_1, P_2, P_3, P_3, \ldots$ dizisi $P^* = \frac12 P_1 + \frac14 P_2 + \frac14 P_3$ verir. $\frac{dP_1}{dP^*}$ yoğunluğu $0$ noktasında $\frac32$, $1$ noktasında $\frac65$, $2$ ve $3$ noktalarında $0$'dır. Bunlar üç farklı sayıdır, dolayısıyla $S$ bu yoğunluğun bir fonksiyonudur ve @cor:smod-ratio-test uygulanır.
:::

::: solution exr:smod-koopman
1. $g$, merkezi $c$ olan açık bir disk üzerinde sürekli gerçek bir fonksiyon olsun ve diskin içinde, $c$ çevresinde yarıçapı $r > 0$ olan bir çember alın. $f(t) = g(c + r(\cos t, \sin t))$ ve $k(t) = f(t) - f(t + \pi)$ olsun. O zaman $k(\pi) = f(\pi) - f(2\pi) = -k(0)$ olur. Demek ki sürekli $k$ fonksiyonunun $[0, \pi]$ içinde bir $t$ sıfırı vardır. $g$ fonksiyonu çemberin karşılıklı iki noktasında aynı değeri alır ve birebir değildir.
2. Varsayım, her $P$ için $\sum_i q_P(x_i)$'nin $T(x)$'in bir fonksiyonu olduğunu söyler, çünkü bu toplam oranın logaritmasıdır. Bazı $P$, $R$, $x$ ve $y$ için $q_P'(x) \, q_R'(y) \ne q_P'(y) \, q_R'(x)$ olduğunu varsayın. $c \in I$ sabitleyin ve $x_3 = \cdots = x_n = c$ alın. Şu dönüşümü ele alın:
$$ \Phi(u, v) = \big( q_P(u) + q_P(v), \ q_R(u) + q_R(v) \big) \qquad (u, v \in I) . $$
Bu dönüşümün kısmi türevleri süreklidir. Türevinin $(x, y)$ noktasındaki determinantı $q_P'(x) \, q_R'(y) - q_P'(y) \, q_R'(x) \ne 0$'dır. @thm:inverse-function gereğince $\Phi$, $(x, y)$ çevresindeki açık bir disk üzerinde birebirdir. Ama $\Phi(u, v)$, $T(u, v, c, \ldots, c)$'nin bir fonksiyonudur, çünkü toplamların öteki terimleri sabittir. Demek ki sürekli gerçek $(u, v) \mapsto T(u, v, c, \ldots, c)$ fonksiyonu bu disk üzerinde birebirdir. Bu, 1. maddeyle çelişir.
3. Bütün $P$'ler için $I$ üzerinde $q_P' = 0$ ise her $p_P/p_{P_0}$ oranı sabittir. Sabit $1$'dir, çünkü iki yoğunluğun da integrali $1$'dir; dolayısıyla $\mathcal{P}$'nin tek bir dağılımı vardır ve iddia geçerlidir. Aksi hâlde $q_R'(y) \ne 0$ olacak şekilde $R \in \mathcal{P}$ ve $y \in I$ seçin. 2. madde gereğince bütün $x \in I$ için $a(P) = q_P'(y)/q_R'(y)$ ile $q_P'(x) = a(P) \, q_R'(x)$ olur. $x$ üzerinden integral alın: $q_P = a(P) \, q_R + c(P)$ olacak şekilde bir $c(P)$ sabiti vardır. Dolayısıyla şu geçerlidir:
$$ p_P(x) = \exp\big( a(P) \, q_R(x) + c(P) \big) \, p_{P_0}(x) . $$
Bu, istatistiği $q_R$, fonksiyonu $h = p_{P_0}$ ve doğal parametresi $a(P)$ olan bir üstel ailedir.
:::

::: solution exr:smod-fit-compute
On sayımın ortalaması $3.6$, kareler toplamı $150$'dir, dolayısıyla varyans $\frac{150 - 10 \cdot 3.6^2}{9} = 2.27$ olur. Poisson dağılımında varyans ortalamaya eşittir, dolayısıyla $3.6$'ya yakın bir değer olağan olurdu ve $2.27$ büyük değildir. Bütün kümelerin toplamı aynıdır. Bu yüzden büyük bir varyans, büyük bir kareler toplamıyla aynı şeydir ve program doğal sayıları karşılaştırabilir. $100\,000$ yeni kümeyle $p$-değeri yaklaşık $0.81$'dir: her beş yeni kümeden yaklaşık dördünün varyansı en az $2.27$'dir. Veri, sabit tek bir hıza karşı hiçbir kanıt vermez. Simülasyonun standart hatası yaklaşık $\sqrt{0.81 \cdot 0.19 / 100\,000} = 0.0012$'dir, dolayısıyla başka bir tohum sonucu üçüncü ondalık basamakta birkaç birim değiştirir. Kesin değer $0.8072$'dir.
:::

::: solution exr:smod-lean
$f(T(y)) = f(T(x))$ koşulu $T(y) = T(x)$ ile aynıdır. Dolayısıyla $\kappa'(v, x) = \kappa(T(x), x)$ çekirdeği işe yarar ve $v$ değerine ihtiyaç duymaz.

```lean
example {Θ X 𝒯 𝒱 : Type*} [Fintype X] [DecidableEq 𝒯] [DecidableEq 𝒱]
    (P : Θ → X → ℝ) (T : X → 𝒯) (f : 𝒯 → 𝒱) (hf : Function.Injective f)
    (h : ∃ κ : 𝒯 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with T y = T x, P θ y) * κ (T x) x) :
    ∃ κ : 𝒱 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with f (T y) = f (T x), P θ y) * κ (f (T x)) x := by
  obtain ⟨κ, hκ⟩ := h
  refine ⟨fun _ x => κ (T x) x, fun θ x => ?_⟩
  simp only [hf.eq_iff]
  exact hκ θ x
```
:::
