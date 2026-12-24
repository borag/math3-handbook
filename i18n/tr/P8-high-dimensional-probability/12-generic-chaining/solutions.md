---
title: Çözümler
source: content/P8-high-dimensional-probability/12-generic-chaining/solutions.md
source_hash: "aae55bfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gnc-opening
1. $T_1 = \{t_{100}, t_1, t_2, t_3\}$ ve $T_2 = \{t_{100}, t_1, \ldots, t_{15}\}$.
2. $t_1$ için yalnızca $m = 0$ bir terim verir: $\lvert t_1 - t_{100} \rvert = \sqrt{1 + 1/(1 + \log 100)} = 1.09$. $t_4$ noktasına $2$ düzeyinde ulaşılır, bu yüzden toplamı $(1 + \sqrt2) \sqrt{a_4^2 + a_{100}^2} = 2.414 \cdot 0.773 = 1.87$ olur.
:::

::: answer chk:gnc-gamma
1. $n = 1$'den itibaren üç noktanın hepsine izin vardır. Bu yüzden yalnızca $n = 0$ terimi kalır ve $\gamma_2$, bir noktadan en büyük uzaklığın en küçük değeridir. $1$ noktası $\gamma_2 = 2$ verir.
2. @eq:gnc-failure içindeki halkaların sayısını sınırlar. $2^{4^n}$ nokta için terimler $\exp(1.25 \cdot 4^n \log 2 - 2^n u^2)$ olur ve toplamları her $u$ için sonsuzdur. Ağırlıkların $2^{n/2}$ yerine $2^n$ olması gerekirdi.
:::

::: answer chk:gnc-growth
1. $F(\{t_l\}) = 0$ olduğundan bu, $t_1, \ldots, t_N$ noktaları için Sudakov eşitsizliğidir.
2. Sol taraf $F(H)$'dir, sağ taraf ise $F(H)$ artı pozitif bir sayıdır. $r \ge 2$ için farklı $t_l$'ler etrafındaki yuvarlar ayrıktır, bu yüzden bu durum ortaya çıkamaz.
:::

::: answer chk:gnc-partition
1. İspat $F(H_l) \ge F(H_N) - \eta$ olmasını gerektirir. Bu yüzden alınan küçük yuvarlar, $F$ için, $\eta$ farkıyla, en az kalan küçük yuvarlar kadar büyük olmalıdır. Başka bir seçimde @eq:gnc-growth-condition içindeki minimum, $F$ değeri küçük olan bir yuvara ait olabilirdi ve kalanın noktaları için hiçbir sonuç çıkmazdı.
2. Bir dal üzerindeki indisler $\infty$'a gider, bu yüzden çaplar $0$'a gider. Sonlu sayıda uzaklık vardır, bu yüzden bir düzeyden itibaren bütün çaplar $0$'dır. O zaman toplamın sonlu sayıda terimi vardır.
:::

::: answer chk:gnc-majorizing
1. $S > \gamma_2(T, d)$ olsun. Uygun bir dizi için bütün $t$'ler için $d(t, T_n) \le 2^{-n/2} S$ olur. Bu yüzden $\varepsilon > 2^{-n/2} S$ için $N(T, d, \varepsilon) \le 2^{2^n}$ olur. Dolayısıyla $\varepsilon \sqrt{\log N(T, d, \varepsilon)} \le CS$ olur ve bu yine Sudakov eşitsizliğidir.
2. @thm:gcp-sudakov-fernique şunu verir: $\mathbb{E} \sup X_t \le 2 \, \mathbb{E} \sup Y_t$. $\gamma_2(T, d_X) \le 2 \gamma_2(T, d_Y)$ ve @thm:gnc-majorizing birlikte yalnızca $10/c$ sabitini verir.
:::

::: answer chk:gnc-comparison
1. $\mathbb{E} \max(X_s, X_t) = \frac12 \mathbb{E} \lvert X_s - X_t \rvert$. Bu yüzden iddia $\mathbb{E} \lvert X_s - X_t \rvert \le CK \lVert Y_s - Y_t \rVert_{L^2}$ olur ve bu zaten $\lVert \cdot \rVert_{L^1} \le \lVert \cdot \rVert_{L^2} \le \lVert \cdot \rVert_{\psi_2}$ eşitsizliklerinden çıkar.
2. Hayır. Bu değişkenlerin varyansları $1$'in altındadır, bu yüzden farkların ikinci momentleri en çok $Y_i = g_i$'ninkiler kadardır. Ama çıkarmadan önceki maksimum, $\sqrt n$ değerini $1 - (1 - \frac1n)^n \ge 0.63$ olasılıkla alır. Bu yüzden ortalaması en az $0.63 \sqrt n - 1$'dir ve $\mathbb{E} \max_i g_i \le \sqrt{2 \log n}$ olur.
:::

::: answer chk:gnc-deviation
1. $\mathbb{E} \xi_i = (\lvert x \rvert^2 - \lvert y \rvert^2)/\delta = 0$ eşitliğinde. Bernstein eşitsizliği ortalamanın $0$ olmasını gerektirir.
2. $r = n$. $\frac nN$ en çok küçük bir sabitin $K^8$'e bölümü kadarsa sınır en çok $\frac{1}{10}$ olur. Bu yüzden $N \ge C K^8 n$ örneklem yeterlidir.
:::

::: answer chk:gnc-measures
1. $B(t, \varepsilon)$ yuvarı $\varepsilon \le a$ için $\{t\}$, $\varepsilon > a$ için bütün kümedir. Bu yüzden integral $a \sqrt{\log N}$ olur.
2. $\ell^1$ yuvarı için $T_1 = T$ ve $T_2 = \{0\}$ alın. $\ell^2$ yuvarı için $T_1 = \{0\}$ ve $T_2 = T$ alın, çünkü $b(T) = \sqrt n \ge w(T)$ olur.
:::

::: answer chk:gnc-computing
1. $0$, $1$, $3$ noktalarından en büyük uzaklıklar $3$, $2$, $3$'tür. Bu yüzden $c_1$, $1$ noktasıdır ve toplamlar $1, 0, 2$ olur. $1$ düzeyinde önce $3$ noktası, sonra $0$ noktası merkez olur. Artık bütün uzaklıklar $0$'dır ve $Q = 2$ olur.
2. Adım 7 yalnızca merkezine uzaklığı pozitif olan noktaları alır. Her adım yeni bir merkez ekler ve bir merkezin kopyasının uzaklığı $0$'dır. Bu yüzden en çok $V$ adım vardır.
:::

## Alıştırmalar

::: solution exr:gnc-two-points
Noktalardan biri $T_0$'dır ve $T_1 = T$ olur. Bu yüzden $\gamma_2(T, d) = a$ olur. Ortalama $\mathbb{E} \max(X_s - X_t, 0) = a/\sqrt{2\pi}$ olur. Oran $\sqrt{2\pi} = 2.51$'dir.
:::

::: solution exr:gnc-sizes
1. $2^{2^n}$ sayıları $2, 4, 16, 256, 65\,536$'dır. $\sqrt{\log 2^{2^n}}$ kökleri $0.83, 1.18, 1.67, 2.35, 3.33$'tür ve $2^{n/2}$ değerleri $1, 1.41, 2, 2.83, 4$'tür. Oran her zaman $\sqrt{\log 2} = 0.833$'tür.
2. $n < k$ için $V_n$ kümesi noktaların hepsini içermez ve $V_{k-1}$'de eksik olan bir nokta önceki bütün kümelerde de eksiktir. Bu yüzden en küçük supremum $1 + \sum_{n=1}^{k-1} \sqrt n$'dir ve bunun mertebesi $k^{3/2}$'dir. Ama $\gamma_2(T, d)$'nin mertebesi $\sqrt k$'dir. $2^n$ büyüklükleriyle aynı uzaklık yaklaşık $k$ düzeyde ödenir. $2^{2^n}$ büyüklükleriyle ağırlıklar bir geometrik seri oluşturur ve son düzey toplamın sabit bir payını taşır.
:::

::: solution exr:gnc-lipschitz
$(T_n)$, $T$ için kabul edilebilir olsun. O zaman $(f(T_n))$, $f(T)$ için kabul edilebilirdir, çünkü bir görüntünün daha fazla noktası olmaz. Ayrıca $d'(f(t), f(T_n)) \le L \, d(t, T_n)$ olur. Bütün diziler üzerinden infimum alın. Bir izdüşüm için $L = 1$'dir, bu yüzden izdüşüm $\gamma_2$'yi artırmaz.
:::

::: solution exr:gnc-cardinality
$n = 0$ için ve $2^{2^n} < N$ olan bütün $n \ge 1$ için $T_n = \{t_0\}$, diğer $n$'ler için $T_n = T$ olsun. $N \ge 3$ ise sıfırdan farklı terimi olan her $n$ için $2^n \le \log_2 N$ olur. Böyle $n$'lerin en büyüğüyle şu elde edilir:
$$ \sum_{j \le n} 2^{j/2} \le (2 + \sqrt2) \, 2^{n/2} \le (2 + \sqrt2) \sqrt{\log_2 N} \le 4.2 \sqrt{\log N} . $$
$N = 2$ için toplam $1 \le 4.2 \sqrt{\log 2}$ olur. Her uzaklık en çok $\Delta(T)$'dir.
:::

::: solution exr:gnc-dudley
$N(\varepsilon) = N(T, d, \varepsilon)$ yazalım. $I < \infty$ olduğundan her $\varepsilon > 0$ için $N(\varepsilon) < \infty$ olur. Şunu sık sık kullanırız: farklı $n \ge 0$'lar için $2^{n/2}$ sayılarının bir toplamı, en büyük teriminin en çok $2 + \sqrt2$ katıdır.

1. $N(\varepsilon) = 1$ ise $T$, yarıçapı $\varepsilon$ olan bir yuvarın içindedir ve $\Delta(T) \le 2 \varepsilon$ olur. Bu yüzden $N(\varepsilon) \ge 2$ eşitsizliği $\varepsilon < \Delta(T)/2$ için geçerlidir ve $I \ge \frac12 \Delta(T) \sqrt{\log 2}$ olur. $\varepsilon < \varepsilon_n$ ise $N(\varepsilon) > 2^{2^n}$ olur, bu yüzden $2^{n/2} < \sqrt{\log N(\varepsilon)/\log 2}$ olur. Dolayısıyla şu geçerlidir:
$$ \sum_n 2^{n/2} \varepsilon_n = \int_0^\infty \sum_{n : \, \varepsilon < \varepsilon_n} 2^{n/2} \, d\varepsilon \le \frac{2 + \sqrt2}{\sqrt{\log 2}} \int_0^\infty \sqrt{\log N(\varepsilon)} \, d\varepsilon . $$
2. $\eta > 0$ olsun. En çok $2^{2^n}$ noktası olan ve yarıçapı $\varepsilon_n + \eta 2^{-n}$ olan bir $S_n$ ağı vardır. $T_0 = \{t_0\}$ ve $n \ge 1$ için $T_n = T_0 \cup S_0 \cup \cdots \cup S_{n-1}$ olsun. O zaman $\lvert T_1 \rvert \le 3$ ve $\lvert T_{n+1} \rvert \le 2^{2^n} + 2^{2^n} \le 2^{2^{n+1}}$ olur. $t$ için toplam en çok şudur:
$$ \Delta(T) + \sqrt2 \sum_{n \ge 0} 2^{n/2} ( \varepsilon_n + \eta 2^{-n} ) \le \frac{2 + \sqrt2 (2 + \sqrt2)}{\sqrt{\log 2}} \, I + C \eta \le 8.3 \, I + C \eta . $$
$\eta \to 0$ alın.
:::

::: solution exr:gnc-partitions
$\Delta = \Delta(T) \le 2S$ olsun. $\Delta = 0$ ise bütün toplamlar $0$'dır.

1. $j(t)$, $j \le n$ sayıları içinde $d(t, T_n) \le 2^{-j} \Delta$ koşulunu sağlayan en büyük $j$ olsun. İki noktanın $j$'si ve $T_n$'deki en yakın noktası (sabit bir sıralamada ilki) aynıysa bu iki nokta $\mathcal{B}_n$'nin aynı hücresindedir. $t$'nin hücresinin bütün noktalarının en yakın noktası aynı $s \in T_n$'dir, bu yüzden çap, $s$'den en büyük uzaklığın en çok iki katıdır. $j(t) = j < n$ ise bu uzaklık en çok $2^{-j} \Delta$'dır ve $d(t, T_n) > 2^{-j-1} \Delta$ olur. Bu yüzden çap en çok $4 d(t, T_n)$'dir. $j(t) = n$ ise çap en çok $2 \cdot 2^{-n} \Delta$'dır.
2. $\mathcal{A}_0 = \mathcal{A}_1 = \{T\}$ olsun. $n \ge 2$ için iki nokta, $k \le n - 2$ olan her $\mathcal{B}_k$'nin aynı hücresindeyse $\mathcal{A}_n$'nin aynı parçasındadır. Bu bölüntüler $n$ ile incelir. $\mathcal{B}_k$'nin en çok $(k + 1) 2^{2^k}$ hücresi vardır. Bu yüzden $\mathcal{A}_n$'nin en çok $(n-1)! \, 2^{2^0 + \cdots + 2^{n-2}} \le (n-1)! \, 2^{2^{n-1}}$ parçası vardır ve tümevarımla $(n-1)! \le 2^{2^{n-1}}$ olur. Bu, $\lvert \mathcal{A}_n \rvert \le 2^{2^n}$ verir. $n \ge 2$ için $A_n(t)$ parçası, $t$'nin $\mathcal{B}_{n-2}$'deki hücresinin içindedir. Dolayısıyla şu geçerlidir:
$$ \sum_n 2^{n/2} \Delta(A_n(t)) \le (1 + \sqrt2) \Delta + 2 \sum_{k \ge 0} 2^{k/2} \big( 4 d(t, T_k) + 2 \cdot 2^{-k} \Delta \big) \le 8 S + 17 \Delta \le 42 S . $$
Diziler üzerinden infimum alın. Bu yüzden $C = 42$ olur.
:::

::: solution exr:gnc-equal
$L$, toplamdaki düzeylerin kümesi, $M$ de onun en büyük elemanı olsun. Kabul edilebilir bir dizi için $\lvert T_M \rvert < N$ olur, bu yüzden bir $t \notin T_M$ noktası vardır. Kümeler artandır, bu yüzden $d(t, T_n) = a$ eşitliği bütün $n \in L$ için geçerlidir. Bu, alt sınırdır. Üst sınır için $T_n$, $n \in L$ için tek noktalı bir küme olsun ve diğer $n$'ler için $T_n = T$ olsun.

$\sqrt{\log N}$ içeren üst kestirim @exr:gnc-cardinality alıştırmasıdır. Alt kestirim için $2^{2^{M+1}} \ge N$ eşitsizliği $2^{M/2} \ge \sqrt{\log_2 N / 2} \ge 0.84 \sqrt{\log N}$ verir.
:::

::: solution exr:gnc-union
$t_* \in T \cap S$ olsun; $(T_n)$ ve $(S_n)$ kabul edilebilir olsun ve toplamlarının supremumları $A$ ve $B$ olsun. $U_0 = \{t_*\}$ ve $U_n = \{t_*\} \cup T_{n-1} \cup S_{n-1}$ olsun; ikincisi $n \ge 1$ içindir. O zaman $\lvert U_1 \rvert \le 3$ olur ve $\lvert U_n \rvert \le 1 + 2 \cdot 2^{2^{n-1}} \le 2^{2^n}$ eşitsizliği $n \ge 2$ için geçerlidir. $t \in T$ için şu elde edilir:
$$ \sum_n 2^{n/2} d(t, U_n) \le \Delta(T) + \sqrt2 \sum_{n \ge 0} 2^{n/2} d(t, T_n) \le (2 + \sqrt2) A . $$
Aynısı $t \in S$ için $B$ ile geçerlidir. Ortak bir nokta olmadan $T$ ve $S$, aralarındaki uzaklık ne olursa olsun, birer noktadan oluşabilir. O zaman sağ taraf $0$'dır, sol taraf ise değildir.
:::

::: solution exr:gnc-tail
$\gamma_2(T, d) = 0$ ise $\Delta(T) = 0$ olur ve hemen hemen kesin olarak $Y = 0$ olur. Aksi hâlde $S \le 1.05 \, \gamma_2(T, d)$ olan bir dizi alın. Bütün kuyruklar @thm:sgv-equivalence teoreminden gelir.

1. $K \sqrt{2^m + u^2} \, d(v, t_0)$ eşiğini $X_v - X_{t_0}$ değişkenleri için, $v \in T_m$ olmak üzere, kullanın; $K \sqrt{3 \cdot 2^n} \, d(v, w)$ eşiğini de $n > m$ düzeylerinin halkaları için kullanın. $m \ge 1$ için $v \in T_m$ olan değişkenler en çok şu olasılıkla eşiği aşar:
$$ 2 \cdot 2^{2^m} e^{-2^m - u^2} = 2 e^{-u^2} e^{-(1 - \log 2) 2^m} \le 0.55 \cdot 2 e^{-u^2} . $$
$m = 0$ için yalnızca $v = t_0$ vardır ve hiçbir eşik aşılmaz. $n > m$ düzeylerinin halkaları en çok $2 \sum_{n > m} \exp( - 2^n (3 - \frac32 \log 2) )$ olasılıkla eşiği aşar. Burada $3 - \frac32 \log 2 > 1.96$, $2^n \ge 2 \cdot 2^m$ ve $u^2 \le 2^m$ olur. Bu yüzden toplam en çok $2 e^{-u^2} \sum_{n > m} \exp(-1.96 \cdot 2^n + 2^m) \le 0.06 \cdot 2 e^{-u^2}$ olur. Hepsi birlikte en çok $2 e^{-u^2}$ eder.

   $m \ge 1$ ise $2^m < 2 u^2$ olur, bu yüzden ilk eşik en çok $\sqrt3 \, K u \, \Delta(T)$'dir. @eq:gnc-chain içindeki gibi, $m$ düzeyinden sonraki halkalar en çok $\sqrt3 \, K (1 + \sqrt2) S$ ekler. Her $X_t$, hemen hemen kesin olarak, zinciri boyunca limittir ve ayrılabilirlik gereği sayılabilir sayıda $t$ yeterlidir. Bu yüzden $\lvert X_t - X_{t_0} \rvert \le \sqrt3 \, K (u \Delta(T) + (1 + \sqrt2) S)$ eşitsizliği bütün bu $t$'ler için geçerlidir. İki nokta için bunun iki katını alın: $2 \sqrt3 \, (1 + \sqrt2) \cdot 1.05 < 9$.
2. $\gamma = \gamma_2(T, d)$ koyun ve $U \ge 0$, $Y \le 9K(\gamma + U \Delta(T))$ koşulunu sağlayan en küçük sayı olsun. O zaman $\mathbb{P}(U > u) \le 2 e^{-u^2}$ olur ve şu geçerlidir:
$$ \mathbb{E} U^2 = \int_0^\infty \mathbb{P}(U^2 > v) \, dv \le \int_0^\infty \min(1, 2e^{-v}) \, dv = 1 + \log 2 . $$
$\Delta(T) \le 2 \gamma$ ile $L^2$'deki üçgen eşitsizliği $(\mathbb{E} Y^2)^{1/2} \le 9 K \gamma (1 + 2 \sqrt{1.7}) \le 40 K \gamma$ verir.
:::

::: solution exr:gnc-chevet
1. Fark $\sum_{i,j} a_{ij} (y_i x_j - y'_i x'_j)$ olur. @prop:sgv-sum gereğince normu, ağırlıkların kareleri toplamının karekökünün en çok $CK$ katıdır. Bu karekök, şu matrisin Öklid normudur:
$$ y x^{\mathsf T} - y' x'^{\mathsf T} = y (x - x')^{\mathsf T} + (y - y') x'^{\mathsf T} , $$
bu yüzden en çok $\lvert y \rvert \lvert x - x' \rvert + \lvert y - y' \rvert \lvert x' \rvert$ olur.
2. $Y_{x,y} = r(S) \langle g, x \rangle + r(T) \langle h, y \rangle$ için $\mathbb{E} (Y_{x,y} - Y_{x',y'})^2 = r(S)^2 \lvert x - x' \rvert^2 + r(T)^2 \lvert y - y' \rvert^2$ olur. $\alpha + \beta \le \sqrt2 (\alpha^2 + \beta^2)^{1/2}$ ile madde 1, @eq:gnc-comparison-increments koşulunu $CK$ ile verir. $X$ süreci merkezlenmiştir. Bu yüzden @thm:gnc-comparison, sürecin supremumunu $CK \, \mathbb{E} \sup Y_{x,y} = CK \big( r(S) w(T) + r(T) w(S) \big)$ ile sınırlar.
:::

::: solution exr:gnc-subset
1. $(T_n)$, $T$ için kabul edilebilir olsun. Her $p \in T$'nin sonlu $S$ kümesinde bir en yakın noktası $\sigma(p)$ vardır. $\sigma(T_n)$ kümeleri $S$ için kabul edilebilirdir. $s \in S$ ve $s$'ye en yakın $p \in T_n$ noktası için şu geçerlidir:
$$ d(s, \sigma(p)) \le d(s, p) + d(p, \sigma(p)) \le 2 d(s, p) = 2 d(s, T_n) . $$
2. $T = \{-1, 0, 1\}$ ve $S = \{-1, 1\}$ olsun. $T_0 = \{0\}$ ve $T_1 = T$ ile $\gamma_2(T) = 1$ buluruz. Ama @exr:gnc-two-points gereğince $\gamma_2(S) = 2$ olur.
:::

::: solution exr:gnc-hull
$\gamma_2(T, d) = 0$ ise bütün $X_t$'ler hemen hemen kesin olarak $0$'dır ve $Y_k = 0$ yeterlidir. @thm:gnc-majorizing gereğince $\gamma_2(T, d) \le CM$ olur. Ayrıca, o teoremin ispatındaki gibi, $\Delta(T) \le \sqrt{2\pi} \, M$ olur.

1. $\sup_t \sum_n 2^{n/2} d(t, T_n) \le 2 \gamma_2(T, d)$ olan kabul edilebilir bir dizi alın. $T_0' = \{t_0\}$ ve $T_n' = T_{n-1} \cup \{t_0\}$ olsun; ikincisi $n \ge 1$ içindir. $\pi_n(t)$, $T_n'$'de bir en yakın nokta olsun. $(T_n')$ dizisi kabul edilebilirdir. Üçgen eşitsizliği gereğince, @eq:gnc-chain içindeki gibi, toplam en çok şudur:
$$ (1 + \sqrt2) \sum_{n \ge 0} 2^{n/2} d(t, T_n') \le (1 + \sqrt2) \big( \Delta(T) + 2 \sqrt2 \, \gamma_2(T, d) \big) =: \theta \le CM . $$
2. $u \in T_n'$ ve $v \in T_{n-1}'$ noktaları için, $d(u, v) > 0$ ise, $\theta \, 2^{-n/2} (X_u - X_v)/d(u, v)$ değişkenini alın. $n \ge 1$ düzeyinden bir değişkenin $L^2$ normu $\theta 2^{-n/2}$'dir ve bu değişken süreçle birlikte ortak Gauss dağılımlıdır. Bunlardan en çok $2^{2^n} \cdot 2^{2^{n-1}} \le 2^{2^{n+1}}$ tane vardır. Değişkenleri düzey düzey sıralayın. $n$ düzeyinden bir değişkenin indisi $k \le \sum_{j \le n} 2^{2^{j+1}} \le 2^{2^{n+2}}$ koşulunu sağlar, bu yüzden $1 + \log k \le 2^{n+2}$ olur. Dolayısıyla normu en çok $2 \theta / \sqrt{1 + \log k}$'dir. Liste sonluysa onu sıfırlarla doldurun.
3. $X_{t_0} = 0$ ve $d(t, T_n') \to 0$ olduğundan $L^2$'de şu geçerlidir:
$$ X_t = \sum_{n \ge 1} ( X_{\pi_n(t)} - X_{\pi_{n-1}(t)} ) = \sum_{n \ge 1} \lambda_n Y^{(n)} , \qquad \lambda_n = \frac{2^{n/2} d(\pi_n(t), \pi_{n-1}(t))}{\theta} , $$
burada $Y^{(n)}$ listenin bir değişkenidir ya da halkanın uzunluğu $0$ ise $0$'dır. Madde 1 gereğince $\sum_n \lambda_n \le 1$ olur. Her kısmi toplam, $0$'ın ve listedeki değişkenlerin bir dışbükey bileşimidir.
:::

::: solution exr:gnc-measure
1. $(T_n)$, supremumu $S$ olan kabul edilebilir bir dizi olsun; $\mu_n$, $T_n$ üzerindeki düzgün ölçü olmak üzere $\mu = \sum_n 2^{-n-1} \mu_n$ olsun ve $\delta_n = d(t, T_n)$ olsun. $\varepsilon > \delta_n$ için $B(t, \varepsilon)$ yuvarı $T_n$'nin bir noktasını içerir. Bu yüzden ölçüsü en az $2^{-n-1} 2^{-2^n} \ge 2^{-2 \cdot 2^n}$ olur. $\varepsilon > \Delta(T)$ için ölçü $1$'dir. $\delta_n$ sayıları azalarak $0$'a gider ve şu geçerlidir:
$$ \int_0^\infty \sqrt{\log \frac{1}{\mu(B(t, \varepsilon))}} \, d\varepsilon \le \sqrt{2 \log 2} \, \Big( \Delta(T) + \sum_{n \ge 1} 2^{n/2} (\delta_{n-1} - \delta_n) \Big) \le \sqrt{2 \log 2} \, (2 + \sqrt2) S . $$
2. $J < \infty$, @eq:gnc-measure içindeki supremumun $\mu$ için değeri olsun ve $d(s, t) = \delta > 0$ olsun. $s$ ve $t$ etrafındaki $\delta/2$ yarıçaplı yuvarlar ayrıktır, bu yüzden birinin ölçüsü en çok $\frac12$'dir. Dolayısıyla $J \ge \frac\delta2 \sqrt{\log 2}$ ve $\Delta(T) \le 2J/\sqrt{\log 2}$ olur. $\varepsilon < r_n(t)$ ise $\mu(B(t, \varepsilon)) < 2^{-2^n}$ olur, bu yüzden $2^{n/2}$ sayısı $( \log \mu(B(t, \varepsilon))^{-1} / \log 2 )^{1/2}$ sayısından küçüktür. @exr:gnc-dudley alıştırmasının 1. maddesindeki gibi $n$ üzerinden toplayın ve $\varepsilon$ üzerinden integral alın. Bu, $\sum_n 2^{n/2} r_n(t) \le (2 + \sqrt2) J/\sqrt{\log 2}$ verir.
3. $\Delta = \Delta(T) > 0$ olsun. $0 \le j \le n$ için $U_{n,j}$, $r_n(t) \le 2^{-j} \Delta$ koşulunu sağlayan ve karşılıklı uzaklıkları en az $4 \cdot 2^{-j} \Delta$ olan $t$ noktalarından oluşan maksimal bir küme olsun. $B(t, 2 \cdot 2^{-j} \Delta)$ yuvarları, $t \in U_{n,j}$ olmak üzere, ayrıktır. Her birinin ölçüsü en az $2^{-2^n}$'dir, çünkü yarıçapı $r_n(t)$'den büyüktür. Bu yüzden $\lvert U_{n,j} \rvert \le 2^{2^n}$ olur ve maksimal bir küme vardır. $U_n = U_{n,0} \cup \cdots \cup U_{n,n}$ olsun.

   $t \in T$ için $r_n(t) \le \Delta$ olur. $j \le n$, $r_n(t) \le 2^{-j} \Delta$ koşulunu sağlayan en büyük sayı olsun. $U_{n,j}$ maksimal olduğundan $d(t, U_n) \le 4 \cdot 2^{-j} \Delta$ olur. $j < n$ ise bu, $8 r_n(t)$'den küçüktür. Her durumda $d(t, U_n) \le 8 r_n(t) + 4 \cdot 2^{-n} \Delta$ olur.

   $T_0 = T_1 = \{t_0\}$ ve $T_n = \{t_0\} \cup U_0 \cup \cdots \cup U_{n-2}$ olsun; ikincisi $n \ge 2$ içindir. $\lvert U_k \rvert \le (k + 1) 2^{2^k} \le 2^{2^{k+1}}$ olduğundan $\lvert T_n \rvert \le 1 + \sum_{k \le n-1} 2^{2^k} \le 2^{2^n}$ olur. $t$ için toplam en çok şudur:
$$ (1 + \sqrt2) \Delta + 2 \sum_{k \ge 0} 2^{k/2} \big( 8 r_k(t) + 4 \cdot 2^{-k} \Delta \big) \le C \Delta + 16 \sum_k 2^{k/2} r_k(t) \le C J . $$
:::

::: solution exr:gnc-ellipsoid
$\sigma^2 = \sum_i a_i^2$ olsun; $I_k$, $i \le n$ sayıları içinde $2^k \le i < 2^{k+1}$ olanların kümesi olsun ve $2^k > n$ ise $\alpha_k = 0$ olsun.

1. $k \ge 1$ için $2^{k-1}$ tane $i$ sayısı, yani $2^{k-1} < i \le 2^k$ olanlar, $a_i \ge \alpha_k$ koşulunu sağlar. Bu yüzden $\sum_{k \ge 1} 2^k \alpha_k^2 \le 2 \sigma^2$ ve $\alpha_0^2 = a_1^2 \le \sigma^2$ olur. Bu yüzden $\sum_k 2^k \alpha_k^2 \le 3 \sigma^2$ olur. $c_k^2 = \sum_{i \in I_k} x_i^2/a_i^2$ olsun. Bu sayıların toplamı en çok $1$'dir. $a_i \le \alpha_k$ eşitsizliği $i \in I_k$ için geçerli olduğundan $\lvert x^{(k)} \rvert \le \alpha_k c_k$ olur.
2. Bir $k < l$ bloğunda $c_k$'yi, $0 \le j \le l$ olan bir $2^{-j}$ sayısına yukarı yuvarlayın ve $\alpha_k 2^{-j}$ yarıçaplı yuvarın, yarıçapı $2^{-(l-k)} \alpha_k 2^{-j}$ olan bir ağını kullanın. $k \ge l$ bloklarında $0$ alın. $V_l$, böyle noktaların bütün toplamlarının kümesi olsun. @prop:rmn-volume gereğince $k$ bloğundaki ağın en çok $(1 + 2 \cdot 2^{l-k})^{2^k} \le 2^{(l-k+2) 2^k}$ noktası vardır. $j$'nin $l + 1$ değeri vardır ve bu her $k < l$ için böyledir. Bu yüzden nokta sayısının $2$ tabanındaki logaritması en çok şudur:
$$ l \log_2(l + 1) + \sum_{k < l} (l - k + 2) 2^k \le 4 \cdot 2^l + 2^l \sum_{i \ge 1} (i + 2) 2^{-i} = 8 \cdot 2^l . $$
   Bu yüzden $\lvert V_l \rvert \le 2^{2^{l+3}}$ olur.
3. Yuvarlanan sayı en çok $2 c_k + 2^{-l}$'dir. Blokların toplamının hatası en çok hataların toplamıdır, bu yüzden şu geçerlidir:
$$ d(x, V_l) \le \sum_{k < l} 2^{-(l-k)} \alpha_k (2 c_k + 2^{-l}) + \sum_{k \ge l} \alpha_k c_k . $$
$2^{l/2}$ ile çarpın ve önce $l$ üzerinden toplayın. $c_k$ içeren terimler en çok $C \sum_k 2^{k/2} \alpha_k c_k$ verir, çünkü $l$ üzerinden toplamlar geometriktir. Cauchy ve Schwarz eşitsizliği gereğince bu en çok $C \sqrt3 \, \sigma$'dır. $2^{-l}$ içeren terimler en çok $\sum_k \alpha_k 2^k \sum_{l > k} 2^{-3l/2} \le C \sigma \sum_k 2^{-k/2}$ verir.

   $W_n = \{0\}$ kümesini $n \le 3$ için, $W_n = \{0\} \cup V_0 \cup \cdots \cup V_{n-4}$ kümesini $n \ge 4$ için alın. O zaman $\lvert W_n \rvert \le 1 + \sum_{l \le n-4} 2^{2^{l+3}} \le 2^{2^n}$ olur. $x \in \mathcal{E}$ için $\sum_n 2^{n/2} d(x, W_n)$ toplamı en çok $8 \lvert x \rvert + 4 \sum_l 2^{l/2} d(x, V_l) \le C \sigma$ olur. $W_n$'nin noktaları $\mathcal{E}$'nin dışında olabilir. $\mathcal{E}$ kümesi kompakttır, bu yüzden $\mathcal{E}$'de en yakın noktalar vardır. Her noktanın yerine bunlardan birini koyun. @exr:gnc-subset alıştırmasının 1. maddesindeki gibi, bunun bedeli $2$ çarpanıdır.
:::

::: solution exr:gnc-escape
$W = \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert$ olsun. @thm:gnc-deviation teoreminden sonraki açıklama gereğince $W \le 2 w(T) + 1$ olur. $C_1$, @eq:gnc-deviation-tail içindeki sabit olsun ve $r(T) = 1$ olur.

1. $x \in \ker A \cap T$ ise $\lvert R_x \rvert = \sqrt m$ olur. $u = \sqrt m/(4 C_1 K^2)$ koyun ve $\sqrt m \ge 4 C_1 K^2 \cdot 2 (w(T) + 1)$ olduğunu varsayın. O zaman $C_1 K^2 (W + u) \le \frac12 \sqrt m < \sqrt m$ olur. Bu yüzden olay istisnanın içindedir ve olasılığı en çok $2 e^{-u^2} = 2 \exp(-m/(16 C_1^2 K^4))$ olur.
2. @thm:gcp-escape teoreminde $\sqrt m$'nin $w(T)$'den biraz büyük olması bile yeterlidir. Satır sayısı küçük bir hata farkıyla doğrudur ve üsteki sabit $\frac12$'dir. Burada bütün sabitler bilinmiyor, ama elemanların Gauss olması gerekmez, hatta bir satırda bağımsız olmaları bile gerekmez.
3. $T = \{ (e_1 - e_2)/\sqrt2, (e_1 + e_2)/\sqrt2 \}$ olsun. $A$'nın ilk iki sütunu eşitse birinci nokta, ters işaretliyse ikinci nokta çekirdektedir. Her olayın olasılığı $2^{-m}$'dir ve olaylar ayrıktır.
:::

::: solution exr:gnc-bernoulli
1. $T$ sonlu olsun. İşaretler ve $g_i$'ler bağımsızsa $\varepsilon_i \lvert g_i \rvert$ değişkenleri bağımsız standart Gauss değişkenleridir. İşaretleri sabit tutarsak maksimum, $\lvert g_i \rvert$ sayılarının dışbükey bir fonksiyonudur. Bu sayılar üzerinden ortalama için Jensen eşitsizliği şunu verir:
$$ w(T) = \mathbb{E} \max_{t \in T} \sum_i \varepsilon_i \lvert g_i \rvert t_i \ge \mathbb{E} \max_{t \in T} \sum_i \varepsilon_i \, \mathbb{E} \lvert g_i \rvert \, t_i = \sqrt{2/\pi} \; b(T) . $$
$t = x + y$ için, $x \in T_1$ ve $y \in T_2$ olmak üzere, $\sum_i \varepsilon_i t_i \le \sum_i \lvert x_i \rvert + \sum_i \varepsilon_i y_i$ olur. Maksimumu ve ortalamayı alın ve ilk iddiayı $T_2$ için kullanın.
2. $P_k$ ilk $k$ koordinatı korusun ve $S_k = \{ P_k t^1, \ldots, P_k t^k \}$ olsun. $k$'den sonraki işaretler üzerinden ortalama için Jensen eşitsizliği gereğince $b(S_k) \le b(\{t^1, \ldots, t^k\}) \le b(T) =: b$ olur. Bu yüzden $P_k t^j = x^{j,k} + y^{j,k}$ yazılır; burada $j \le k$, $\sum_i \lvert x^{j,k}_i \rvert \le Cb$ ve $w(\{ y^{1,k}, \ldots, y^{k,k} \}) \le Cb$ olur. $x^{j,k}$'nin her koordinatı mutlak değerce en çok $Cb$'dir. Köşegen yöntemiyle, $k$'lerin öyle bir alt dizisi vardır ki bu alt dizi boyunca $x^{j,k}_i \to x^j_i$ yakınsaması bütün $i$ ve $j$ için geçerlidir. O zaman $y^{j,k}_i \to y^j_i = t^j_i - x^j_i$ de olur.

   Fatou lemması gereğince $\sum_i \lvert x^j_i \rvert \le Cb$ olur. Bu yüzden $x^j \in \ell^2$ ve $y^j \in \ell^2$ olur. Yine Fatou lemması gereğince $\lvert y^j - y^l \rvert \le \liminf_k \lvert y^{j,k} - y^{l,k} \rvert$ olur. $m$'yi ve $\delta > 0$'ı sabit tutalım. Alt dizideki büyük $k$'ler için $\lvert y^j - y^l \rvert^2 \le \lvert y^{j,k} - y^{l,k} \rvert^2 + 2 \delta^2$ eşitsizliği bütün $j, l \le m$ için geçerlidir. Sağ taraf, $\langle g, y^{j,k} \rangle + \delta g'_j$ sürecinin artışlarının ikinci momentidir; burada $g'_j$'ler yeni bağımsız değişkenlerdir. @thm:gcp-sudakov-fernique şunu verir:
$$ w(\{ y^1, \ldots, y^m \}) \le Cb + \delta \sqrt{2 \log m} . $$
   $\delta \to 0$ alın. $m$ keyfî olduğundan $T_1 = \{x^1, x^2, \ldots\}$ ve $T_2 = \{y^1, y^2, \ldots\}$ teoremi sağlar.
3. $\ell^2$ ayrılabilirdir, bu yüzden $T$'nin sayılabilir yoğun bir $\{t^1, t^2, \ldots\}$ alt kümesi vardır. Onun ayrışımını alın. $t \in T$ için $t^{j_l} \to t$ olan noktaları öyle seçin ki $x^{j_l}$'ler her koordinatta yakınsasın; limite $x$ diyelim. O zaman $\sum_i \lvert x_i \rvert \le Cb$ olur ve her koordinatta $y^{j_l} \to y = t - x$ olur. $T_1$ bütün bu $x$'lerin kümesi, $T_2$ de bütün bu $y$'lerin kümesi olsun. $T_2$'nin sonlu bir alt kümesi, $\{y^1, y^2, \ldots\}$ kümesinin genişlikleri en çok $Cb$ olan sonlu alt kümelerinin limitidir. Madde 2'deki akıl yürütme $w(T_2) \le Cb$ verir.
:::

::: solution exr:gnc-computing
Paketin `TestRandomSets` testi bunu sabit bir tohumla yapar. En küçük oran $1.27$, en büyük oran $2.28$'dir. @eq:gnc-computing gereğince, $w(T)$'nin kestirimi kesinse, oran $\frac15$'ten küçük olamaz. Oran için bir üst sınır metinden bilinmiyor.
:::

::: solution exr:gnc-lean-sums
İlk ispat tümevarımladır. Adım $4 + \sqrt2 \le 4\sqrt2$ eşitsizliğini gerektirir ve bu, $\sqrt2 \ge \frac43$ eşitsizliğinden çıkar.

```lean
open Finset

example (m : ℕ) :
    ∑ n ∈ range (m + 1), (√2 : ℝ) ^ n ≤ 4 * √2 ^ m := by
  have h : (4 : ℝ) / 3 ≤ √2 := Real.le_sqrt_of_sq_le (by norm_num)
  induction m with
  | zero => norm_num
  | succ m ih =>
    rw [sum_range_succ, pow_succ]
    have hp : (0 : ℝ) < √2 ^ m := by positivity
    nlinarith [mul_le_mul_of_nonneg_left h hp.le]

example {α : Type*} (T : Finset α) (n : ℕ) (h : #T ≤ 2 ^ 2 ^ n) :
    #(T ×ˢ T) ≤ 2 ^ 2 ^ (n + 1) := by
  rw [card_product, pow_succ 2 n, mul_two, pow_add]
  exact Nat.mul_le_mul h h
```
:::
