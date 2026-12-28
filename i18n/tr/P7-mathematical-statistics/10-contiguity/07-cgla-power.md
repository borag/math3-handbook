---
title: Hipotezin yakınındaki güç
source: content/P7-mathematical-statistics/10-contiguity/07-cgla-power.md
source_hash: "01f76399"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım testleri hipotezin yakınındaki güçleriyle karşılaştırır. P2'nin ispatsız verdiği iki formülü de ispatlar.

$\theta_0 + h/\sqrt n$ biçimindeki parametrelere **yerel alternatif**ler (local alternatives) denir. $\phi_n$ testlerinin $\theta_0 + h/\sqrt n$'deki gücü her $h$ için $\pi(h)$'ye gidiyorsa, $\pi$ bunların **asimptotik güç fonksiyonu**dur (asymptotic power function).

::: theorem thm:cgla-slope (Eğim ve güç) {lean="none: rests on thm:cgla-lan"}
Modelin $\theta_0 \in \mathbb{R}^k$'de, $s$ skoruyla, yerel asimptotik normalliği olsun. $T_n$ şu koşulu sağlayan gerçek değerli istatistikler olsun:
$$ \sqrt n \, (T_n - \mu_0) = \frac{1}{\sqrt n} \sum_{i=1}^n \psi(X_i) + o_P(1) \quad \text{şunun altında: } \theta_0 , $$ {#eq:cgla-influence}
Burada $E_{\theta_0} \psi = 0$ ve $\tau^2 = E_{\theta_0} \psi^2 \in (0, \infty)$'dur. $0 < \alpha < 1$ olsun ve test, $\theta_0$ altında olasılıkta $k_n \to \tau z_\alpha$ olmak üzere, $\sqrt n \, (T_n - \mu_0) > k_n$ ise reddetsin. O zaman $\theta_0$'daki büyüklük $\alpha$'ya gider ve $h_n \to h$ için $\theta_0 + h_n/\sqrt n$'deki güç şuna gider:
$$ \Phi( c^{\mathsf T} h - z_\alpha ) , \qquad c = \frac{E_{\theta_0} [ \psi \, s ]}{\tau} \in \mathbb{R}^k . $$ {#eq:cgla-slope}
:::

::: proof
@cor:cgla-linear sonucunun 2. maddesi gereğince @eq:cgla-influence eşitliğinin sol tarafı $\theta_0 + h_n/\sqrt n$ altında $N(\tau c^{\mathsf T} h, \tau^2)$'ye yakınsar. Dağılımlar $\theta_0$ altındakilere bitişiktir. Demek ki @thm:cgla-first-lemma teoreminin 4. ifadesi gereğince orada da olasılıkta $k_n \to \tau z_\alpha$ olur. @thm:wconv-slutsky gereğince güç, $Z \sim N(0, 1)$ ile, $P(\tau c^{\mathsf T} h + \tau Z > \tau z_\alpha)$'ya gider. $h_n = 0$ için bu $\alpha$'dır.
:::

$c$ vektörü testin *eğimidir*. $k_n$ sayısı bir kestirim içerebilir: $\hat\tau_n \to \tau$ olmak üzere $k_n = \hat\tau_n z_\alpha$. $k_n$'ler sayılar ise ve büyüklük $\alpha$'ya gidiyorsa $k_n \to \tau z_\alpha$ olur, çünkü limit dağılımının yoğunluğu pozitiftir.

Cauchy-Schwarz eşitsizliği gereğince $c^{\mathsf T} h \le (h^{\mathsf T} I h)^{1/2}$'dir. Gerçek bir parametre için hiçbir eğim $\sqrt I$'dan büyük değildir ve $I > 0$ için $\Delta_n$ istatistiğinin eğimi budur.

::: example ex:cgla-sign-slope (Ortalama ve işaretler)
$\theta_0 = 0$'da $N(\theta, 1)$ için ortalamada $\psi(x) = x$'tir ve eğim $1 = \sqrt I$'dır. Pozitif değerlerin payında, @ex:cgla-sign içindeki gibi, $\psi = \mathbf{1}\{x > 0\} - \frac12$, $\tau = \frac12$ ve eğim $2 \varphi_0(0) = 0.7979$'dur. $h = \sqrt n \, \theta$ olduğundan, aynı güç için işaret testi $1/0.7979^2 = 1.57$ katı veriye ihtiyaç duyar.
:::

## Eğimlerden örneklem büyüklüklerine

@def:perm-are tanımındaki etkinlik, en küçük örneklem büyüklüklerinin bir limitidir. Sıradaki lemma onu bir olabilirlik oranı olmadan bulur.

$[0, \bar\theta)$'daki her $\theta$ ve her $n \ge n_0$ için $n$ büyüklüğündeki örneklemin dağılımı $P_{n, \theta}$ olsun. $\mu$ ve $\tau$, $\theta$'nın gerçek değerli fonksiyonları, $T_n$ ve $\hat\tau_n > 0$ istatistikler olsun. Test, şu sağlanırsa $\theta = 0$ hipotezini reddeder:
$$ S_n = \sqrt n \, \frac{T_n - \mu(0)}{\hat\tau_n} > k_n , $$ {#eq:cgla-studentized}
Burada $k_n$, büyüklüğü en çok $\alpha$ yapan en küçük sayıdır. Böyle bir sayı vardır, çünkü $P_{n, 0}(S_n > x)$, $x$'e göre sağdan süreklidir.

::: lemma lem:cgla-sample-sizes (En küçük örneklem büyüklükleri) {lean="none: Mathlib has no tests and no power functions"}
$0 < \alpha < \beta < 1$ olsun. Şunları varsayın:

1. her $n$ için, $\theta \downarrow 0$ iken toplam varyasyonda $P_{n, \theta} \to P_{n, 0}$ olur;
2. $\theta_n \to 0$ olan her $\theta_n \ge 0$ dizisi için, $P_{n, \theta_n}$ altında,
$$ \sqrt n \, \frac{T_n - \mu(\theta_n)}{\tau(\theta_n)} \Rightarrow N(0, 1) \quad \text{ve} \quad \frac{\hat\tau_n}{\tau(0)} \to 1 \text{ olasılıkta} ; $$
3. $\tau$, $\tau(0) > 0$ ile $0$'da süreklidir ve $\mu$'nün sağdan $\mu'(0) > 0$ türevi vardır.

$n(\theta)$, testin $\theta$'daki gücünün en az $\beta$ olduğu en küçük $n \ge n_0$ olsun. O zaman $n(\theta)$ küçük $\theta > 0$ için sonludur ve şu sağlanır:
$$ \theta^2 \, n(\theta) \to \big( z_\alpha + \Phi^{-1}(\beta) \big)^2 \, \frac{\tau(0)^2}{\mu'(0)^2} , \qquad \theta \downarrow 0 . $$ {#eq:cgla-sample-size}
:::

::: proof
*Kritik değerler.* $\theta_n = 0$ için koşul 2, $S_n \Rightarrow N(0, 1)$ verir. $\delta > 0$ için $z_\alpha + \delta$ kritik değerinin verdiği büyüklüğün limiti $\alpha$'nın altında, $z_\alpha - \delta$'nınkinin limiti $\alpha$'nın üstündedir. Buradan $k_n \to z_\alpha$ olur.

*Bir dizi boyunca güç.* $\theta_n \ge 0$, $\theta_n \to 0$ olsun ve bir alt dizi boyunca $\sqrt n \, \theta_n \to b \in [0, \infty]$ olsun. Şöyle yazarız:
$$ S_n = \frac{\tau(\theta_n)}{\hat\tau_n} \cdot \sqrt n \, \frac{T_n - \mu(\theta_n)}{\tau(\theta_n)} + \frac{\sqrt n \, ( \mu(\theta_n) - \mu(0) )}{\hat\tau_n} . $$
İlk terim dağılımda $N(0, 1)$'e yakınsar, ikincisi olasılıkta $b \, \mu'(0)/\tau(0)$'a gider. Demek ki alt dizi boyunca güç şuna gider:
$$ G(b) = \Phi \Big( b \, \frac{\mu'(0)}{\tau(0)} - z_\alpha \Big) , \qquad G(\infty) = 1 . $$ {#eq:cgla-power-b}
$b^* = (z_\alpha + \Phi^{-1}(\beta)) \, \tau(0)/\mu'(0)$ olsun. $\beta > \alpha$ olduğundan $b^* > 0$'dır. $G(b^*) = \beta$'dır ve $G$ kesin artandır.

*Büyüklük dizileri.* Her $\theta_j \downarrow 0$ dizisi için, limiti doğru olan bir alt dizi bulmak yeterlidir. $n_1 < n_2 < \cdots$ büyüklükleri $\theta_1, \theta_2, \ldots$'ye aitse öteki büyüklüklere $0$ parametresini veririz. Bu, $0$'a giden tam bir dizidir, dolayısıyla son adım $n_j$ büyüklükleri boyunca geçerlidir.

*Üst sınır.* $b > b^*$ ve $n_j = \lceil b^2/\theta_j^2 \rceil$ olsun. $n_j$'lerin bir alt dizisi kesin artandır ve $\sqrt{n_j} \, \theta_j \to b$ olur. Demek ki güç $G(b) > \beta$'ya gider. Buradan, alt dizideki büyük $j$'ler için $n(\theta_j) \le n_j$'dir. Demek ki $n(\theta)$ küçük $\theta$ için sonludur ve $\theta^2 n(\theta)$'nın üst limiti en çok $b^{*2}$'dir.

*Alt sınır.* Sabit her $n$ için $\theta$'daki güç, koşul 1 gereğince $0$'daki güce gider ve bu en çok $\alpha < \beta$'dır. Demek ki $\theta \downarrow 0$ iken $n(\theta) \to \infty$ olur. $n_j = n(\theta_j)$ olsun. Bir alt diziye geçtikten sonra bu büyüklükler kesin artandır ve $\sqrt{n_j} \, \theta_j \to b \in [0, b^*]$ olur. $n_j$ için $\theta_j$'deki güç en az $\beta$'dır, dolayısıyla $G(b) \ge \beta$ ve $b \ge b^*$'dır.
:::

Demek ki $\mu_1, \tau_1$ ve $\mu_2, \tau_2$ fonksiyonları olan böyle iki testin, her biri düzeyi koruyan en küçük kritik değeri alıyorsa, @def:perm-are tanımındaki anlamda bir etkinliği vardır. Test 2'nin test 1'e göre etkinliği, bütün $\alpha < \beta$'lar için ve her $\theta \downarrow 0$ dizisi boyunca, şudur:
$$ \lim_{\theta \downarrow 0} \frac{n_1(\theta)}{n_2(\theta)} = \frac{\mu_2'(0)^2 / \tau_2(0)^2}{\mu_1'(0)^2 / \tau_1(0)^2} , $$ {#eq:cgla-efficiency}
@thm:cgla-slope aynı istatistik için $\tau = \tau(0)$ ile geçerliyse, $h/\sqrt n$ altındaki iki limit dağılımı aynıdır. Demek ki eğim $c = \mu'(0)/\tau(0)$'dır.

## Bir öteleme için üç test

::: theorem thm:cgla-wilcoxon (İşaret testinin ve Wilcoxon testlerinin etkinliği) {lean="none: rests on lem:cgla-sample-sizes"}
$f$, $\mathbb{R}$ üzerinde, varyansı $\sigma^2 > 0$ sonlu olan bir yoğunluk olsun. Verinin yoğunluğu $f(x - \theta)$, hipotez $\theta = 0$, alternatif $\theta > 0$'dır. t testine göre etkinlikler vardır ve değerleri şunlardır:

1. İşaret testi için: $f$, $0$'a göre simetrikse ve $f(0) > 0$ ile $0$'da sürekliyse $4 \sigma^2 f(0)^2$.
2. Wilcoxon işaretli rank testi için: $f$, $0$'a göre simetrikse ve $\int f^2 < \infty$ ise $12 \sigma^2 \big( \int f^2 \big)^2$.
3. İki örneklem için t testine karşı rank toplamı testi için: $\int f^2 < \infty$ ise madde 2'dekiyle aynı sayı. Burada $m$ değerin yoğunluğu $f(x)$, $n$ değerin yoğunluğu $f(x - \theta)$'dır ve $N = m + n \to \infty$ ile $m/N \to \nu \in (0, 1)$ olur. Simetri gerekmez.
:::

Madde 1, @prop:perm-are-sign önermesini, madde 2 de @eq:perm-are-wilcoxon formülünü ispatlar. Modelin yerel asimptotik normalliği olması gerekmez, çünkü $f$ düzgün dağılımın yoğunluğu olabilir.

::: proof
*Koşul 1.* Ötelemeler $L^1(\mathbb{R})$'de süreklidir, çünkü kompakt destekli sürekli fonksiyonlar yoğundur. Demek ki tek bir gözlemin dağılımı $\theta$'ya göre toplam varyasyonda süreklidir ve sabit her $n$ için çarpım dağılımı da öyledir.

*t testi.* $T_n = \bar X$, $\mu(\theta) = \theta$ ve $\tau = \sigma$ olsun; $\hat\tau_n$, $n \ge 2$ için $1$ olasılıkla pozitif olan örneklem standart sapması olsun. $\theta_n$ altında $\bar X - \theta_n$ ve $\hat\tau_n$ değişkenlerinin ortak dağılımı $0$ altındakiyle aynıdır. Demek ki koşul 2, merkezî limit teoreminden ve büyük sayılar yasasından çıkar. Burada $\mu'(0)^2/\tau(0)^2 = 1/\sigma^2$'dir.

*İşaret testi.* $T_n$ pozitif değerlerin payı ve $\hat\tau_n = \frac12$ olsun. Simetri gereğince $\mu(\theta) = P_\theta(X_1 > 0) = \frac12 + \int_0^\theta f$'dir. Bunun $0$'daki türevi $f(0)$'dır. $n T_n$ sayısı bağımsız göstergelerin bir toplamıdır ve varyansı $n \tau(\theta_n)^2$'dir; burada $\tau^2 = \mu (1 - \mu) \to \frac14$'tür. Merkezlenmiş göstergeler sınırlıdır ve toplamın varyansı sonsuza gider. Demek ki Lindeberg koşulu sağlanır ve @thm:lind-lindeberg-feller koşul 2'yi verir. Oran $\mu'(0)^2/\tau(0)^2 = 4 f(0)^2$'dir.

*İşaretli rank testi.* $F$, $f$'nin dağılım fonksiyonu olsun. $1$ olasılıkla eşitlik yoktur ve işaretli rank istatistiği, $X_i + X_j > 0$ olan $i \le j$ çiftlerinin sayısıdır (@lem:perm-walsh). $\binom n2$'ye bölünmüşü şudur:
$$ T_n = U_n + \frac{2 \hat p}{n - 1} , \qquad U_n = \binom n2^{-1} \sum_{i < j} \mathbf{1} \{ X_i + X_j > 0 \} , $$
Burada $\hat p$ pozitif değerlerin payıdır. Son terim, $\sqrt n$ ile ölçeklendikten sonra kaybolur. $\mu(\theta) = P_\theta(X_1 + X_2 > 0)$ olsun. Yoğunluğu $f$ olan iki değerin toplamının yoğunluğu $g(u) = \int f(x) f(u - x) \, dx$'tir. $f \in L^2$ için bu fonksiyon, Cauchy-Schwarz eşitsizliği ve ötelemelerin $L^2$'deki sürekliliği gereğince, süreklidir. Simetri gereğince $g(0) = \int f^2$'dir. Demek ki $\mu(\theta) = \frac12 + \int_0^{2 \theta} g$'nin $0$'daki türevi $2 \int f^2$'dir.

Limit dağılımı için Kısım 6.4'teki izdüşümü kullanırız. $X_i = \theta + e_i$ ile çekirdek için $P_\theta(x + X_2 > 0) = F(x + \theta)$'dır. Demek ki @thm:dlth-hajek-projection gereğince
$$ U_n - \mu(\theta) = \frac2n \sum_{i=1}^n \big( F(e_i + 2 \theta) - \mu(\theta) \big) + R_n , $$ {#eq:cgla-signed-projection}
olur ve $E R_n = 0$'dır. $\zeta_1(\theta) = \operatorname{Var} F(e_1 + 2 \theta)$ olsun ve $\zeta_2(\theta) \le \frac14$ çekirdeğin varyansı olsun. @thm:unbi-u-variance ve @eq:dlth-pythagoras gereğince şu sağlanır:
$$ E R_n^2 = \frac{4 (n - 2) \zeta_1 + 2 \zeta_2}{n (n - 1)} - \frac{4 \zeta_1}{n} = \frac{2 \zeta_2 - 4 \zeta_1}{n (n - 1)} \le \frac{1}{2 n (n - 1)} . $$ {#eq:cgla-rest-bound}
Bu sınır bütün $\theta$'lar için birden geçerlidir, dolayısıyla $\theta_n$ altında olasılıkta $\sqrt n \, R_n \to 0$ olur. $F(e_i + 2 \theta_n)$ değişkenleri bağımsız ve sınırlıdır ve varyansları, baskın yakınsaklık gereğince $\operatorname{Var} F(e_1) = \frac1{12}$'ye gider. Demek ki @thm:lind-lindeberg-feller, $\tau(\theta) = \hat\tau_n = 1/\sqrt 3$ sabitleriyle koşul 2'yi verir. Oran $\mu'(0)^2/\tau(0)^2 = 4 (\int f^2)^2 \cdot 3$'tür.

*İki örneklem.* Örneklem büyüklüğü $N$'dir. Koşul 1 yukarıdaki gibi sağlanır. t testi için $T_N = \bar Y - \bar X$, $\mu(\theta) = \theta$, $\tau^2 = \sigma^2/(\nu (1 - \nu))$ ve, $S_p^2$ birleştirilmiş varyans olmak üzere, $\hat\tau_N^2 = S_p^2 N^2/(mn)$ olsun. Yine hataların ortak dağılımı bir öteleme altında değişmez. Rank toplamı testi için $T_N = \hat\theta$, $X_i < Y_j$ olan çiftlerin payı olsun. @eq:dlth-wilcoxon izdüşümü herhangi iki dağılım için doğrudur. Burada şu biçimi alır:
$$ \hat\theta - \mu(\theta) = \frac1n \sum_{j=1}^n \big( F(e'_j + \theta) - \mu(\theta) \big) - \frac1m \sum_{i=1}^m \big( F(e_i - \theta) - 1 + \mu(\theta) \big) + \rho_{mn} , $$
Burada $e_i$ ve $e'_j$ hatalardır ve her $\theta$ için $E \rho_{mn}^2 \le \frac{1}{4mn}$'dir. Yukarıdaki gibi, $\theta_N \to 0$ altında bütün varyanslar $\frac1{12}$'ye gider. Demek ki $\tau(\theta)^2 = \hat\tau_N^2 = 1/(12 \nu (1 - \nu))$ sabitlerini alabiliriz. $e'_1 - e_1$ farkının $u$'daki yoğunluğu $\int f(x + u) f(x) \, dx$'tir. Bu yoğunluk simetrik ve süreklidir, $u = 0$'daki değeri de $\int f^2$'dir. Demek ki $\mu(\theta) = P_\theta(X_1 < Y_1)$'in türevi $\int f^2$'dir. $(\int f^2)^2 \cdot 12 \nu (1 - \nu)$'nün $\nu (1 - \nu)/\sigma^2$'ye oranı $12 \sigma^2 (\int f^2)^2$'dir.
:::

Wilcoxon testinin etkinliği her $f$ için en az $0.864$'tür (@thm:perm-hodges-lehmann-bound). Dört dağılım aşağıdaki değerleri verir ve @fig:cgla-slopes bunlardan ikisini gösterir:

| dağılım | işaret testi | Wilcoxon testi |
| --- | --- | --- |
| normal | $\frac2\pi = 0.637$ | $\frac3\pi = 0.955$ |
| lojistik | $\frac{\pi^2}{12} = 0.822$ | $\frac{\pi^2}{9} = 1.097$ |
| Laplace | $2$ | $1.5$ |
| $(-a, a)$ üzerinde düzgün | $\frac13$ | $1$ |

::: figure fig:cgla-slopes {fig=p7-cgla-slopes width=0.98 panels=2}
$h \sigma/\sqrt n$ ötelemesi için, $\%5$ düzeyindeki t testinin (düz), Wilcoxon işaretli rank testinin (kesikli) ve işaret testinin (noktalı) $\Phi(c h - z_\alpha)$ asimptotik güç fonksiyonları. Burada $c$, eğimin $\sigma$ katıdır. (a) Normal veri. (b) Laplace verisi: üç testin sırası tersine döner.
:::

## Ki-kare istatistikleri

::: proposition prop:cgla-noncentral (Merkezî olmayan limit dağılımları) {lean="none: rests on thm:dlth-wilks"}
$\theta_0$, $r$ koşullu $\gamma(\theta) = 0$ hipotezini sağlasın ve @thm:dlth-wilks teoreminin bütün varsayımları $\theta_0$'da geçerli olsun. $h_n \to h \in \mathbb{R}^k$ olsun. O zaman $\theta_0 + h_n/\sqrt n$ altında olabilirlik oranı, Wald ve skor istatistikleri dağılımda, merkezî olmama parametresi şu olan [[noncentral-chi-squared-distribution|merkezî olmayan ki-kare dağılımına]], $\chi^2(r, \lambda)$'ya yakınsar:
$$ \lambda = (\dot\gamma h)^{\mathsf T} \big( \dot\gamma \, I^{-1} \dot\gamma^{\mathsf T} \big)^{-1} \dot\gamma h . $$ {#eq:cgla-noncentral}
:::

::: proof
Varsayımlar, $\theta_0$ çevresindeki bir yuvar üzerinde bilgi koşullarını içerir. Demek ki modelin $\theta_0$'da yerel asimptotik normalliği vardır ve $I$ tersinirdir. $\Sigma = \dot\gamma I^{-1} \dot\gamma^{\mathsf T}$ ve $Y_n = \dot\gamma I^{-1} \Delta_n$ olsun. @thm:dlth-wilks teoreminin ispatı, teoremin söylediğinden fazlasını gösterir: $\theta_0$ altında üç istatistiğin her biri şudur:
$$ Y_n^{\mathsf T} \Sigma^{-1} Y_n + o_P(1) . $$ {#eq:cgla-quadratic-form}
Orada istatistik, $\gamma$'nın doğrusal olduğu koordinatlarda, $K = I^{-1/2} \dot\gamma^{\mathsf T}$ ve $Z_n = I^{-1/2} \Delta_n$ ile $Z_n^{\mathsf T} K (K^{\mathsf T} K)^{-1} K^{\mathsf T} Z_n + o_P(1)$'dir. Demek ki $K^{\mathsf T} Z_n = Y_n$ ve $K^{\mathsf T} K = \Sigma$'dır. Pürüzsüz bir koordinat değişimi $Y_n$'yi ve $\Sigma$'yı değiştirmez.

Bitişiklik gereğince kalan, $\theta_0 + h_n/\sqrt n$ altında da $o_P(1)$'dir. Orada $\Delta_n \Rightarrow N(Ih, I)$ olur, dolayısıyla $Y_n \Rightarrow N(\dot\gamma h, \Sigma)$ ve $\Sigma^{-1/2} Y_n \Rightarrow N(\Sigma^{-1/2} \dot\gamma h, \mathbf{1}_r)$'dir. Bu vektörün uzunluğunun karesinin dağılımı, $\lambda = \lvert \Sigma^{-1/2} \dot\gamma h \rvert^2$ ile, @def:nlm-noncentral-chi-squared tanımındaki dağılımdır.
:::

*Tek koşul.* $r = 1$ için bir ki-kare istatistiği $\gamma$'nın işaretini görmez. $\gamma(\theta) \le 0$'ın tek yönlü bir testi, Wald istatistiğinin işaretli karekökünü kullanır. $\hat v$, $\dot\gamma I^{-1} \dot\gamma^{\mathsf T}$'nin $\hat\theta$'daki değeri olmak üzere, $\sqrt n \, \gamma(\hat\theta) > z_\alpha \hat v^{1/2}$ ise reddeder. @thm:dlth-wilks teoreminin ispatı, $\theta_0$ altında $\sqrt n \, \gamma(\hat\theta) = \dot\gamma I^{-1} \Delta_n + o_P(1)$ olduğunu gösterir. Demek ki @thm:cgla-slope gereğince $\theta_0 + h/\sqrt n$'deki gücü şuna gider:
$$ \Phi \Big( \frac{\dot\gamma h}{\sqrt{\dot\gamma I^{-1} \dot\gamma^{\mathsf T}}} - z_\alpha \Big) . $$ {#eq:cgla-one-sided}
Kısım 10.9, $\theta_0$ yakınında düzeyi koruyan hiçbir testin daha iyi olmadığını gösterir.

::: check chk:cgla-power
1. İki testin eğimleri $1$ ve $\frac12$'dir. Aynı güç için ikincisi kaç katı veriye ihtiyaç duyar?
2. Laplace dağılımı ve düzgün dağılım için Wilcoxon testinin işaret testine göre etkinliğini hesaplayın.
3. İşaretli rank testi için olan ispat neden bütün $\theta$'lar için geçerli bir @eq:cgla-rest-bound sınırına ihtiyaç duyar?
:::
