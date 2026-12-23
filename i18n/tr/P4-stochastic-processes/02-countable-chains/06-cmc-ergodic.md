---
title: "Ergodik teorem"
source: content/P4-stochastic-processes/02-countable-chains/06-cmc-ergodic.md
source_hash: "225a49c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P1, sonlu zincirler için ergodik teoremi ifade etti ve ispatının taslağını verdi (@thm:markov-ergodic). Gezintiler, sayılabilir bir kümede tam ispatı verir. Sabit tutulan bir durumdan her gezinti toplama bağımsız bir terim ekler ve gerisini güçlü yasa yapar. $S$ üzerindeki bir $\pi$ dağılımı ve $\sum_y \pi(y) |f(y)| < \infty$ olan bir $f : S \to \mathbb{R}$ fonksiyonu için $\pi(f) = \sum_y \pi(y) f(y)$ yazarız.

::: theorem thm:cmc-ergodic (Markov zincirleri için ergodik teorem) {lean="none: the ergodic theorem for chains needs recurrence theory, which Mathlib does not have"}
$P$ indirgenemez ve pozitif kalıcı olsun ve durağan dağılımı $\pi$ olsun. $f : S \to \mathbb{R}$, $\sum_y \pi(y) |f(y)| < \infty$ koşulunu sağlasın. O zaman her $\mu$ başlangıç dağılımı için
$$ \frac1n \sum_{k=0}^{n-1} f(X_k) \to \pi(f) \quad \mathbb{P}_\mu\text{-hemen hemen kesin olarak} . $$ {#eq:cmc-ergodic}
:::

::: proof
Önce $f \ge 0$ olsun ve sabit tutulan bir $x$ durumu için $\mu = \delta_x$ olsun.
$$ Y_k = \sum_{j = \tau_x^{(k-1)}}^{\tau_x^{(k)} - 1} f(X_j) $$
toplamı, $f$'nin $x$'ten $k$-inci gezinti üzerindeki toplamı olsun. Bu, $E_k$'nin bir fonksiyonudur, dolayısıyla @prop:cmc-excursions-iid gereğince $Y_k$'ler $\mathbb{P}_x$ altında bağımsız ve aynı dağılımlıdır. $Y_1$ toplamı, ilk gezintide $y$'ye yapılan her ziyaret için $f(y)$'yi bir kez sayar, dolayısıyla @eq:cmc-excursion-measure gereğince $\mathbb{E}_x[Y_1] = \sum_y \mu_x(y) f(y)$'dir. @thm:cmc-invariant-measure ve @eq:cmc-kac gereğince $\mu_x = m_x \pi$'dir, dolayısıyla $\mathbb{E}_x[Y_1] = m_x \pi(f) < \infty$'dur. Ortalaması sonlu olan bağımsız ve aynı dağılımlı değişkenler için güçlü yasa (@prop:slaw-iid-truncation) gereğince hemen hemen kesin olarak $(Y_1 + \cdots + Y_k)/k \to m_x \pi(f)$'dir.

$N = V_x(n)$, $n$ anından önce $x$'e yapılan ziyaretlerin sayısı olsun. $0, \ldots, n - 1$ anları ilk $N - 1$ gezintiyi içerir ve ilk $N$ gezintinin içindedir. $f \ge 0$ olduğundan
$$ \sum_{k=1}^{N-1} Y_k \le \sum_{j=0}^{n-1} f(X_j) \le \sum_{k=1}^{N} Y_k . $$
@eq:cmc-visit-fraction gereğince $N / n \to 1/m_x$'tir ve özel olarak $N \to \infty$'dur. Sol tarafın $n$'ye bölünmüşünü, $\frac{N - 1}{n}$ çarpı $Y_1, \ldots, Y_{N-1}$'in ortalaması olarak yazın. Bu, $\frac{1}{m_x} \, m_x \pi(f) = \pi(f)$'ye yakınsar, sağ taraf da öyle. Genel bir $f$ için bunu, $\pi$ altında ortalamaları sonlu olan $f^+$ ve $f^-$'ye uygulayın ve çıkarın.

Şimdi $A$, $f$'nin ortalamalarının $\pi(f)$'ye yakınsaması olayı ve $y \in S$ olsun. $\mathbb{P}_y$ altında $T = \tau_x$ ulaşma zamanı, @prop:cmc-recurrent-closed gereğince, hemen hemen kesin olarak sonludur. $n > T$ için
$$ \frac1n \sum_{k=0}^{n-1} f(X_k) = \frac1n \sum_{k=0}^{T - 1} f(X_k) + \frac{n - T}{n} \cdot \frac{1}{n - T} \sum_{j=0}^{n - T - 1} f(X_{T + j}) . $$
Birinci terim sonlu bir toplamın $n$'ye bölünmüşüdür, dolayısıyla $0$'a yakınsar ve $(n - T)/n \to 1$'dir. Demek ki $\{T < \infty\}$ üzerinde $\mathbf{1}_A = \mathbf{1}_A \circ \theta_T$'dir. $X_T = x$ olduğundan güçlü Markov özelliği (@thm:mkv-strong-markov) $\mathbb{P}_y(A) = \mathbb{P}_x(A) = 1$ verir. Son olarak $\mathbb{P}_\mu(A) = \sum_y \mu(y) \mathbb{P}_y(A) = 1$'dir.
:::

Buna **Markov zincirleri için ergodik teorem** (ergodic theorem for Markov chains) denir. İspat periyodu kullanmaz, dolayısıyla teorem periyodik zincirler için de geçerlidir. $f \ge 0$ ve $\pi(f) = \infty$ ise, @prop:slaw-infinite-mean ile aynı sıkıştırma, ortalamaların $\infty$'a gittiğini gösterir. $f = \mathbf{1}_{\{y\}}$ ile teorem, $y$'de geçirilen zamanın $V_y(n)/n$ oranının her başlangıçtan $\pi(y)$'ye yakınsadığını söyler. Bu, $y$'den başlamaya ihtiyaç duyan @eq:cmc-visit-fraction sonucunu genişletir. $0 \le V_y(n)/n \le 1$ olduğundan baskın yakınsaklık o zaman şunu verir:
$$ \frac1n \sum_{k=0}^{n-1} P^k(x, y) \to \pi(y) \quad \text{bütün durumlar için: } x, y \in S . $$ {#eq:cmc-cesaro}

::: example ex:cmc-rain-ergodic (Yağmur zincirinin öngördüğü)
@eq:cmc-rain-chain yağmur zinciri için @thm:cmc-ergodic, $f = \mathbf{1}_{\{1\}}$ ile, yağışlı günlerin oranının hem yağışlı hem kuru bir başlangıçtan $\pi(1) = 269/1343 \approx 0.2003$'e yakınsadığını söyler. @ex:cmc-rain-spells içindeki simüle edilmiş $10^6$ günde bu oran $0.1998$'dir. Kayıtta $2708$ günün $536$'sı yağışlıdır, bu da $0.1979$ oranıdır. Teorem model hakkındadır ve kayıt modelin bir yolu değildir. Kayıt, her birinin kendi başlangıcı olan, yaklaşık $90$ günlük $30$ kıştır. $0.1979$'un $0.2003$ ile uyuşması modeli de test etmez, çünkü $a$ ve $b$ aynı günlere uydurulmuştur. Modeli dönemlerin uzunlukları test eder (@exr:cmc-winters-compute). Aynı teoremin ardışık iki durumun fonksiyonları için biçimi, @sec:cmc-opening kısmındaki $a$ ve $b$ kestirimlerini haklı çıkarır (@exr:cmc-pairs).
:::

$p = 0.4$ ve $f(x) = x$ olan yansıtılmış yürüyüş için $\pi(k) = \frac13 (\frac23)^k$ altındaki ortalama $\pi(f) = \sum_k k \, \pi(k) = 2$'dir. @fig:cmc-ergodic içindeki resim, farklı başlangıçlardan beş yolun birikimli ortalamalarını çizer. Bu bölümün giriş sayfasındaki, $0$'dan başlayan $10^6$ adımlık yolun ortalaması $1.980$'dir.

::: figure fig:cmc-ergodic {fig=p4-cmc-ergodic width=1.0}
$p = 0.4$ olan yansıtılmış yürüyüşün $0$, $0$, $10$, $20$ ve $40$ durumlarından $\frac1n (X_0 + \cdots + X_{n-1})$ birikimli ortalamaları, numpy tohumu $8$ ile, $n$'de logaritmik ölçekte. $n = 10^5$'te beşinin de $\pi(f) = 2$'ye uzaklığı en çok $0.15$'tir. $40$'tan başlayan yolun ortalaması $n = 1000$'de hâlâ $3$'ün üzerindedir.
:::

::: pitfall pit:cmc-slow-start (Limit başlangıca bağlı değildir, ama hız bağlıdır)
$40$'tan başlayan, $p = 0.4$ olan yansıtılmış yürüyüşün $0$'a ulaşması için, Wald özdeşliği gereğince, ortalama $40/(1 - 2p) = 200$ adım gerekir ve bu adımlar üzerinden $X_k$'lerin beklenen toplamı $4500$'dür. Birinci adım analizi gereğince $h$'den başlayan ortalama toplam $(5h^2 + 25h)/2$'dir. İspatın gösterdiği gibi, $n$'ye bölündüğünde bu ilk parça $0$'a yakınsar. Ama $n = 1000$'de, limit $2$ iken, ortalamaya hâlâ ortalama $4.5$ ekler. Uzun simülasyonlar çoğu zaman bu nedenle her yolun ilk parçasını atar. Teorem, bu terimin verilmiş bir $n$'deki büyüklüğü hakkında hiçbir şey söylemez.
:::

Pozitif kalıcı olmayan bir zincirin durağan dağılımı yoktur ve zincir her durumda zamanın sıfıra giden bir oranını geçirir.

::: proposition prop:cmc-null-fraction (Pozitif kalıcı olmayan zincirler) {lean="none: the proof rests on the ergodic theorem for Markov chains, which is not in Lean yet"}
$P$ indirgenemez olsun ve pozitif kalıcı olmasın. Her $\mu$ başlangıç dağılımı ve her $y$ durumu için, $\mathbb{P}_\mu$-hemen hemen kesin olarak, $V_y(n)/n \to 0$'dır. Dolayısıyla her sonlu $F \subseteq S$ kümesi için, $k < n$ anları arasında $X_k \in F$ olanların oranı $0$'a yakınsar.
:::

::: proof
Zincir geçici olsun. @prop:markov-returns-geometric gereğince $y$'ye yapılan ziyaretlerin sayısı $\mathbb{P}_y$-hemen hemen kesin olarak sonludur. $\mathbb{P}_\mu$ altında, $y$'ye ilk ziyaretten sonraki yol, $\tau_y$'deki güçlü Markov özelliği gereğince, $y$'den başlayan bir zincirdir. Dolayısıyla ziyaretlerin sayısı $\mathbb{P}_\mu$-hemen hemen kesin olarak sonludur ve $V_y(n)$ sınırlı kalır. Zincir sıfır kalıcı olsun. O zaman @eq:cmc-visit-fraction gereğince, $\mathbb{P}_y$-hemen hemen kesin olarak, $V_y(n)/n \to 1/m_y = 0$'dır. @thm:cmc-ergodic teoreminin ispatının son kısmı, $x = y$ ve $f = \mathbf{1}_{\{y\}}$ ile, bunu $\mathbb{P}_\mu$'ye taşır. Sonlu $F$ kümesi için $y \in F$'lerin oranlarını toplayın.
:::

Demek ki her indirgenemez zincir ve her başlangıç için, $1/\infty = 0$ olmak üzere, $V_y(n)/n \to 1/m_y$'dir. Geçici bir durum için $m_y = \infty$'dur, çünkü pozitif bir olasılıkla $\tau_y^+ = \infty$'dur. $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş, $4$ tohumuyla, $10^6$ adımın $0.0003$ oranını $0$'da geçirir. Yürüyüş sıfır kalıcıdır ve $P^{2n}(0, 0) \approx 1/\sqrt{\pi n}$, $10^{-3}$ mertebesinde bir oran öngörür.

::: check chk:cmc-ergodic
1. $p = 0.4$ olan yansıtılmış yürüyüş için, $k < n$ anları arasında $X_k \ge 3$ olanların oranının limitini bulun.
2. $\{0, 1\}$ üzerinde $P(0, 1) = P(1, 0) = 1$ olan zincirin periyodu $2$'dir. @thm:cmc-ergodic onun hakkında ne söyler ve $P^n(0, 0)$ yakınsar mı?
3. $p = 0.4$ olan yansıtılmış yürüyüş ve $f(x) = 2^x$ için @thm:cmc-ergodic uygulanır mı? Ortalamalar ne yapar?
:::
