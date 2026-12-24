---
title: "Çözümler"
source: content/P4-stochastic-processes/02-countable-chains/solutions.md
source_hash: "43f6c889"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmc-opening
1. Ertesi günü olan $530$ yağışlı günün $265$'inin ardından yağışlı bir gün gelir, bu da $\frac12$ oranıdır. Bu, bütün günler arasında yağışlı olanların $0.1979$ oranından çok daha büyüktür, dolayısıyla günler bağımsız değildir.
2. Bir kuru dönem, ilk gününden sonraki $14$ gün kuru olduğunda $14$ günden uzun sürer. Bunun olasılığı $(1 - a)^{14} = (1879/2148)^{14} \approx 0.1536$'dır.
3. $0$'da $\pi(0)(1 - p) + \pi(1)(1 - p) = 0.6 \big(\frac13 + \frac29\big) = \frac13 = \pi(0)$'dır. $1$'de $\pi(0) p + \pi(2)(1 - p) = 0.4 \cdot \frac13 + 0.6 \cdot \frac{4}{27} = \frac{2}{15} + \frac{4}{45} = \frac29 = \pi(1)$'dir.
:::

::: answer chk:cmc-hitting
1. $\{\tau_x^+ = n\} = \{X_1 \ne x, \ldots, X_{n-1} \ne x, X_n = x\}$ kümesi $\mathcal{F}_n$'dedir. $x$'e bir $n \ge 1$ anındaki ilk ziyaret, $1$ artı $(X_{k+1})_{k \ge 0} = (X_k \circ \theta_1)_k$ yolunun $x$'e bir $n \ge 0$ anındaki ilk ziyaretidir.
2. Yağışlı bir günden başlayınca $\tau_0 > n$ olması, $0$'dan $n$'ye kadarki günlerin yağışlı olması demektir, dolayısıyla $\mathbb{P}_1(\tau_0 > n) = (1 - b)^n = 2^{-n}$'dir. O zaman $\mathbb{E}_1[\tau_0] = \sum_{n \ge 0} 2^{-n} = 2$'dir.
3. $\{1, 2\}$ sınıfı kapalıdır ve zincir $1$ ile $2$ arasında gidip geldiğinden kalıcıdır. $P(0, 1) > 0$ olduğundan $\{0\}$ sınıfı kapalı değildir. Bu sınıf geçicidir: $\mathbb{P}_0(\tau_0^+ < \infty) = \frac12$.
:::

::: answer chk:cmc-excursions
1. Sonraki gün kuruysa, $1 - a$ olasılıkla, $0$'dan bir gezintinin uzunluğu $1$'dir. Öteki durumda gezinti bir yağışlı dönemden sonra biter, dolayısıyla $k \ge 2$ uzunluğunun olasılığı $a (1 - b)^{k-2} b$'dir. Ortalama $1 + a/b = 1 + 2a = 1343/1074$'tür; bu $1/\pi(0)$'dır.
2. Evet. Bir kuru dönem, kuru durumdan uzunluğu $1$ olan gezintilerin, daha uzun tek bir gezintiyle kapanan bir serisidir. Dönemleri yağışlı dönemler ayırır ve $0$ durumunda uygulanan @prop:cmc-excursions-iid gereğince uzunluklar bağımsız ve aynı dağılımlıdır ve ortalaması $1/a$ olan geometrik dağılıma sahiptir.
3. Gezintiler yalnızca $\tau_x^{(k)}$ dönüşleri sonlu olduğunda tanımlıdır. Geçici bir $x$ için bir dönüş pozitif bir olasılıkla gerçekleşmez ve yolun o zaman sonlu sayıda gezintisi vardır.
:::

::: answer chk:cmc-invariant
1. $\lambda P = \lambda$, $a \lambda(0) = b \lambda(1)$ biçimini alır. Dolayısıyla değişmez ölçüler, $c > 0$ olmak üzere, $c \, (b, a)$'dır, ya da $c \, (1074, 269)$'dur.
2. @thm:cmc-invariant-measure ve yürüyüşün kalıcılığı gereğince her değişmez ölçü, sayma ölçüsü olan $\mu_0$'ın bir katıdır. Kütlesi sonsuzdur, dolayısıyla hiçbir katı bir olasılık değildir.
3. $0$'da @eq:cmc-invariant, $\lambda(0) = 0$ der, çünkü hiçbir durumdan $0$'a gidilmez. $k \ge 1$'de $\lambda(k) = \lambda(k - 1)$ der. Dolayısıyla $\lambda = 0$'dır; bu bir değişmez ölçü değildir.
:::

::: answer chk:cmc-positive
1. $p = 0.25$ için, $r = p/(1 - p) = \frac13$ ile, $\pi(k) = (1 - r) r^k$'dir, dolayısıyla $\pi(0) = \frac23$ ve $m_0 = 1/\pi(0) = 1.5$'tir. Bu, @eq:cmc-reflected-m0 ile uyuşur: $(1 - p)/(1 - 2p) = 0.75/0.5$.
2. Burada $w_k = p^k / q^k$'dir ve ancak ve ancak $p < q$ ise $\sum_k w_k < \infty$'dur.
3. $\mathbb{P}_0(\tau_0^+ > 200) = u_{100} \le 1/\sqrt{201} \approx 0.0705$.
:::

::: answer chk:cmc-ergodic
1. $f = \mathbf{1}_{\{3, 4, \ldots\}}$ alın. Limit $\pi(f) = \sum_{k \ge 3} \frac13 (\frac23)^k = (\frac23)^3 = \frac{8}{27}$'dir.
2. Zincir indirgenemezdir ve $\pi = (\frac12, \frac12)$'dir. Teorem, $0$'da geçirilen anların oranının $\frac12$'ye yakınsadığını söyler; yol iki durum arasında gidip geldiğinden bu açıktır. Ama $P^n(0, 0)$, çift $n$'ler için $1$, tek $n$'ler için $0$'dır, dolayısıyla yakınsamaz.
3. $\pi(f) = \frac13 \sum_k (\frac43)^k = \infty$'dur, dolayısıyla $f$, $\pi$'ye göre integrallenebilir değildir ve teorem $f$'ye uygulanmaz. Teorem her $M$ için $f \wedge M$'ye uygulanır, dolayısıyla $f$'nin ortalamalarının alt limiti en az $\pi(f \wedge M)$'dir ve bu $\infty$'a gider. Ortalamalar $\infty$'a gider.
:::

::: answer chk:cmc-convergence
1. $\lambda = 1 - a - b \approx 0.3748$ ile $P^n(0, 1) - \pi(1) = -\lambda^n \pi(1)$'dir. $\lambda^n \pi(1) < 10^{-3}$ sınırı ilk kez $n = 6$'da geçerlidir.
2. Aperiyodiklik çarpım zincirini indirgenemez yapar (@lem:cmc-product-chain). Pozitif kalıcılık $\pi$ durağan dağılımını ve çarpım zincirinin $\pi \otimes \pi$ dağılımını verir, dolayısıyla çarpım zinciri kalıcıdır ve bağlaşım zamanı sonludur.
3. $4 \in C_2$ ve $0 \in C_0$'dır, dolayısıyla her $n$ için $P^{3n+1}(0, 4) = 0$'dır. $C_0$'dan başlayan zincir $3n + 2$ anlarında $C_2$'dedir ve @eq:cmc-cyclic, $P^{3n+2}(0, 4) \to 3 \pi(4) = 3 \cdot \frac{8}{42} = \frac47$ verir.
:::

## Alıştırmalar

::: solution exr:cmc-rain-spells-law
1. İlk yağışlı günden başlayarak dönem, Markov özelliği gereğince, her gün $1 - b$ olasılıkla sürer. Dolayısıyla $L$ uzunluğu için $k \ge 1$ iken $\mathbb{P}(L = k) = (1 - b)^{k-1} b = 2^{-k}$ ve $\mathbb{E}[L] = 1/b = 2$'dir. Kayıttaki değer $1.97$'dir.
2. Uzunluk, parametresi $a$ olan geometrik dağılıma sahiptir ve ortalaması $1/a = 2148/269 \approx 7.985$'tir. Kayıttaki değer $7.17$'dir. Kayıt yalnızca bir kışın içinde başlayan ve biten dönemleri sayar ve uzun bir dönemin bir kışın sonunda kesilmesi daha olasıdır. Dolayısıyla kaydın tam dönemleri kısa olanların lehine yanlıdır (@exr:cmc-winters-compute).
3. $\mathbb{P}(L \ge 44) = (1 - a)^{43} \approx 0.0032$'dir. $241$ dönem arasında beklenen sayı yaklaşık $0.76$'dır, dolayısıyla $44$ günlük tek bir dönem şaşırtıcı değildir.
:::

::: solution exr:cmc-walk-transient
$0$'dan $0$'a $2n$ adımlık bir yolun $n$ yukarı ve $n$ aşağı adımı vardır, dolayısıyla $P^{2n}(0, 0) = \binom{2n}{n} p^n q^n$ ve $P^{2n+1}(0, 0) = 0$'dır. $\binom{2n}{n} \le \sum_k \binom{2n}{k} = 4^n$ olduğundan bu en çok $(4pq)^n$'dir. Ayrıca $4pq = 1 - (p - q)^2 < 1$'dir, dolayısıyla $\sum_n P^n(0, 0) \le \sum_n (4pq)^n < \infty$'dur ve $0$, @thm:recurrence-criterion gereğince geçicidir. Zincir indirgenemezdir, dolayısıyla her durum geçicidir. @prop:cmc-srw-null önermesinin ispatındaki seri gereğince toplamın kesin değeri $\sum_n \binom{2n}{n} (pq)^n = (1 - 4pq)^{-1/2} = 1/\lvert p - q \rvert$'dur. $p = 0.6$ için yürüyüş $0$'ı ortalama $5$ kez ziyaret eder ve $1 - \frac15 = 0.8$ olasılıkla döner.
:::

::: solution exr:cmc-two-step
$2n$ anındaki Markov özelliği gereğince $\mathbb{P}(X_{2n+2} = y \mid \mathcal{F}_{2n}) = P^2(X_{2n}, y)$'dir. Bu, $Y_0, \ldots, Y_n$'nin daha küçük olan $\sigma$-cebiri verildiğinde de geçerlidir, dolayısıyla $Y$, matrisi $P^2$ olan bir Markov zinciridir. @eq:cmc-rain-chain ile
$$ P^2(0, 1) = (1 - a) a + a (1 - b) = a (2 - a - b) \approx 0.1722 , \qquad P^2(1, 1) = b a + (1 - b)^2 \approx 0.3126 . $$
$\pi P = \pi$'den $\pi P^2 = \pi P = \pi$ elde ederiz. $P^2(0, 1) > 0$ ve $P^2(1, 0) > 0$ olduğundan $Y$ zinciri indirgenemezdir, dolayısıyla durağan dağılımı biriciktir.
:::

::: solution exr:cmc-finite-recurrent
1. $X_0 = x$ olsun. Yol, sonlu $S$ kümesi üzerinde sonsuz sayıda adım atar, dolayısıyla bir $y$ durumu için pozitif bir olasılıkla $\sum_n \mathbf{1}_{\{X_n = y\}} = \infty$'dur. Her durum geçici olsaydı, @prop:markov-returns-geometric ve güçlü Markov özelliği gereğince, her biri hemen hemen kesin olarak sonlu kez ziyaret edilirdi. Demek ki en az bir durum kalıcıdır.
2. Kapalı bir $C$ sınıfı, zincirin $C$'ye kısıtlamasının durum uzayıdır ve bu kısıtlama sonlu bir küme üzerinde bir zincirdir. Madde 1 gereğince kalıcı bir durumu vardır ve @prop:markov-recurrence-class gereğince $C$'nin her durumu kalıcıdır.
3. @thm:stationary-exists-unique gereğince $S$ üzerindeki indirgenemez bir zincirin bir durağan dağılımı vardır. @thm:cmc-positive-recurrence gereğince her durum pozitif kalıcıdır.
:::

::: solution exr:cmc-reflected-walk
1. $\xi_1, \xi_2, \ldots$, $\mathbb{P}(\xi_k = 1) = p$ olan bağımsız ve aynı dağılımlı $\pm 1$ adımları olsun. $S_n = \xi_1 + \cdots + \xi_n$ ve $X_0 = 0$ ile $X_{n+1} = \max(X_n + \xi_{n+1}, 0)$ olsun. O zaman $X$ yansıtılmış yürüyüştür. Tümevarımla $X_n \ge S_n$'dir: $X_n \ge S_n$ ise $X_{n+1} \ge X_n + \xi_{n+1} \ge S_{n+1}$'dir. Güçlü yasa gereğince $S_n / n \to p - q > 0$'dır, dolayısıyla hemen hemen kesin olarak $X_n \to \infty$'dur ve $0$ sonlu kez ziyaret edilir. Yürüyüş geçicidir.
2. $x \ge 1$ olsun. O zaman $g(x \pm 1) = g(x) \pm 1$'dir ve $x \le -2$ için $g(x \pm 1) = g(x) \mp 1$'dir. İki durumda da, her biri $\frac12$ olasılıkla, $g(S_{n+1}) = g(S_n) \pm 1$'dir. $x = 0$ ve $x = -1$'de $g(x) = 0$'dır ve $g$'nin sonraki değeri, her biri $\frac12$ olasılıkla, $0$ ya da $1$'dir. Bu olasılıklar yalnızca $g(S_n)$'ye bağlıdır ve $p = \frac12$ ile @eq:cmc-reflected-walk zincirininkilerdir. Dolayısıyla $g(S_n)$ yansıtılmış yürüyüştür.
3. $S$ yürüyüşü $0$'ı sonsuz kez ziyaret eder (@thm:polya-recurrence) ve o zaman $g(S_n) = 0$'dır. Dolayısıyla yansıtılmış yürüyüş kalıcıdır. $\lambda = 1$ sayma ölçüsü @eq:cmc-invariant eşitliğini sağlar: $0$'da eşitlik $\frac12 + \frac12 = 1$, $y \ge 1$'de de $\frac12 + \frac12 = 1$ biçimindedir. @thm:cmc-invariant-measure gereğince $\mu_0 = \lambda$'dır, dolayısıyla $m_0 = \sum_y \mu_0(y) = \infty$'dur ve yürüyüş sıfır kalıcıdır.
:::

::: solution exr:cmc-ehrenfest
1. Zincir $\{0, \ldots, N\}$ üzerinde indirgenemezdir, dolayısıyla pozitif kalıcıdır (@exr:cmc-finite-recurrent) ve @eq:cmc-kac, $m_N = 2^N$ ve $m_{N/2} = 2^N / \binom{N}{N/2}$ verir.
2. $N = 10$ için $m_{10} = 1024$ ve $m_5 = 1024/252 \approx 4.06$'dır. Simülasyonlar $1023.0$ ve $4.06$ verir.
3. $2^{100}$ saniye yaklaşık $4 \cdot 10^{22}$ yıldır. Bütün toplar aynı torbadayken başlayan bir zincir oraya döner, ama gözleyebileceğimiz hiçbir sürede değil.
:::

::: solution exr:cmc-dry-counter
1. $X_0 = 1$ olduğundan her anın, o anda ya da ondan önce bir son yağışlı günü vardır, $Z_n$, $X_0, \ldots, X_n$'nin bir fonksiyonudur ve ancak ve ancak $X_n = 1$ ise $Z_n = 0$'dır. Dolayısıyla $X_{n+1} = 1$ ise $Z_{n+1} = 0$, öteki durumda $Z_{n+1} = Z_n + 1$'dir. Geçmiş verildiğinde $X_{n+1} = 1$'in olasılığı, $Z_n = 0$ iken $1 - b$, $Z_n \ge 1$ iken $a$'dır. Bu, belirtilen matrisi verir.
2. $k \ge 2$ için $\pi(k) = (1 - a) \pi(k - 1)$ ve $\pi(1) = b \, \pi(0)$ denklemleri, $k \ge 1$ için $\pi(k) = \pi(0) \, b (1 - a)^{k-1}$ verir. $0$'daki denklem o zaman $\pi(0) = (1 - b) \pi(0) + a \sum_{k \ge 1} \pi(k) = (1 - b) \pi(0) + b \, \pi(0)$'dır ve bu geçerlidir. Kütle $\pi(0) (1 + b/a) = 1$'dir, dolayısıyla $\pi(0) = a/(a + b) = 269/1343$'tür; bu, yağışlı bir günün durağan olasılığıdır.
3. $\sum_k k \, \pi(k) = \pi(0) \, b \sum_{k \ge 1} k (1 - a)^{k-1} = \pi(0) \, b / a^2 \approx 6.39$ gündür.
:::

::: solution exr:cmc-all-invariant
@eq:cmc-invariant eşitliği her $y \in \mathbb{Z}$ için $\lambda(y) = p \lambda(y - 1) + q \lambda(y + 1)$ biçimini alır. Bu, ikinci mertebeden doğrusal bir indirgeme bağıntısıdır, dolayısıyla çözümleri iki boyutlu bir uzay oluşturur. $q t^2 - t + p = 0$'ın kökleri $1$ ve $p/q$'dur, dolayısıyla çözümler $\alpha + \beta (p/q)^y$'dir. $\alpha < 0$ ve $p < q$ ise $y \to \infty$ iken $(p/q)^y \to 0$'dır ve çözüm büyük $y$'ler için negatiftir; $p > q$ durumu, $y \to -\infty$ ile, aynıdır. Dolayısıyla $\alpha \ge 0$'dır ve aynı biçimde $\beta \ge 0$'dır. $p = \frac12$ için kökler çakışır, çözümler $\alpha + \beta y$'dir ve @thm:cmc-invariant-measure teoreminin kalıcı bir zincir için söylediği gibi, negatif olmayanlar yalnızca $\alpha \ge 0$ sabitleridir.
:::

::: solution exr:cmc-lazy
1. $x$'in periyodu, $P^n(x, x) > 0$ olan her $n$'yi böler ve $n = 1$ bunlardan biridir. @prop:markov-period-class gereğince bütün durumların periyodu $1$'dir.
2. $x \ne y$ için $Q(x, y) \ge \frac12 P(x, y)$'dir, dolayısıyla $P$'nin her yolu $Q$'nun da bir yoludur ve $Q$ indirgenemezdir. $Q(x, x) \ge \frac12$'dir, dolayısıyla $Q$, madde 1 gereğince aperiyodiktir. Son olarak $\pi Q = \frac12 \pi + \frac12 \pi P$'dir ve bu, ancak ve ancak $\pi P = \pi$ ise $\pi$'dir.
3. $Q$ indirgenemez ve aperiyodiktir ve durağan dağılımı $\pi$'dir, dolayısıyla @thm:cmc-positive-recurrence gereğince pozitif kalıcıdır ve @thm:cmc-convergence, $Q^n(x, y) \to \pi(y)$ verir.
:::

::: solution exr:cmc-descent
1. @eq:cmc-reflected-walk kuralı $\mathbb{Z}$ üzerindeki yürüyüşten yalnızca $0$'da farklıdır. $\tau_0$'dan önce yürüyüş $0$'da değildir, dolayısıyla adımları aynı olan iki yürüyüş $\tau_0$ zamanına kadar uyuşur.
2. Ortalama adımı $p - q < 0$ olan $S_n = k + \xi_1 + \cdots + \xi_n$ ve $T = \min\{n : S_n = 0\}$ olsun. Sınırlı $T \wedge n$ zamanındaki Wald özdeşliği $\mathbb{E}[S_{T \wedge n}] = k + (p - q) \, \mathbb{E}[T \wedge n]$ verir. $S_{T \wedge n} \ge 0$ olduğundan $\mathbb{E}[T \wedge n] \le k/(q - p)$'dir ve monoton yakınsaklıkla $\mathbb{E}[T] < \infty$'dur. Şimdi $T$'deki Wald özdeşliği $0 = k + (p - q) \mathbb{E}[T]$ verir, dolayısıyla $\mathbb{E}_k[\tau_0] = k/(q - p) = k/(1 - 2p)$'dir.
3. $0$'dan yürüyüş $1 - p$ olasılıkla kalır ve $p$ olasılıkla $1$'e gider. Dolayısıyla $m_0 = (1 - p) \cdot 1 + p \, (1 + \mathbb{E}_1[\tau_0])$'dır; bu, @eq:cmc-reflected-m0 eşitliğidir. $p = 0.4$ ve $k = 40$ için $40/(1 - 0.8) = 200$'dür.
:::

::: solution exr:cmc-pairs
1. $Y$, $(x, y)$'den $(y, z)$'ye $P(y, z)$ olasılıkla geçer ve bu yalnızca $Y_k$'ye bağlıdır. $S_2$'de $(x, y)$'den $(u, v)$'ye gitmek için $P$'nin $y$'den $u$'ya bir yolunu, sonra $u$'dan $v$'ye adımı alın. Dolayısıyla $Y$ indirgenemezdir. Ayrıca $\sum_x \pi(x) P(x, y) P(y, z) = \pi(y) P(y, z)$'dir, dolayısıyla $\pi_2$ durağandır.
2. @thm:cmc-positive-recurrence gereğince $Y$ zinciri pozitif kalıcıdır ve $Y$ ve sınırlı $g$ fonksiyonu için @thm:cmc-ergodic, $Y_0 = (X_0, X_1)$'in her başlangıç dağılımından, $\pi_2(g)$ limitini verir.
3. $g = \mathbf{1}_{\{(x, y)\}}$ ve $g = \mathbf{1}_{\{x\} \times S}$ alın. O zaman $N_n(x, y)/n \to \pi(x) P(x, y)$ ve $N_n(x)/n \to \pi(x) > 0$'dır ve oran $P(x, y)$'ye yakınsar. $a = 269/2148$ kestirimi, kayıt için $N(0, 1)/N(0)$'dır. Günler zincirin tek bir uzun yolu olsaydı, kayıt büyüdükçe bu, gerçek $P(0, 1)$'e yakınsardı.
4. $\pi_2(0, 0) = \pi(0) (1 - a) = \frac{1074}{1343} \cdot \frac{1879}{2148} \approx 0.6996$'dır ve kayıttaki değer $1879/2678 \approx 0.7016$'dır. İki sayı kuruluş gereği yakındır: $a$ ve $b$ aynı ikililere uydurulmuştur, dolayısıyla karşılaştırma modeli test etmez. Bir test, @exr:cmc-winters-compute alıştırmasındaki dönem uzunlukları gibi, uydurmanın belirlemediği bir niceliğe ihtiyaç duyar.
:::

::: solution exr:cmc-birth-death-recurrence
1. $\varphi(k + 1) - \varphi(k) = \rho_k$ ve $p_k \rho_k = q_k \rho_{k-1}$'dir. Dolayısıyla $P\varphi(k) - \varphi(k) = p_k \rho_k - q_k \rho_{k-1} = 0$'dır.
2. $T = \tau_0 \wedge \tau_n$ olsun. Zincir sonlu $\{1, \ldots, n - 1\}$ kümesinden hemen hemen kesin olarak çıkar, çünkü kümenin her durumundan pozitif bir olasılıkla kümenin dışına gidilir, dolayısıyla $T < \infty$'dur. Madde 1 gereğince $M_m = \varphi(X_{m \wedge T})$, $\mathbb{P}_k$ altında sınırlı bir martingaldir, dolayısıyla $\mathbb{E}_k[M_m] = \varphi(k)$'dir. $m \to \infty$ olsun: $\varphi(0) = 0$ olduğundan $\varphi(k) = \varphi(n) \, \mathbb{P}_k(\tau_n < \tau_0)$'dır.
3. Zincir en çok $1$ kadar hareket eder, dolayısıyla $\mathbb{P}_1$ altında $\tau_n \ge n - 1$'dir ve $\mathbb{P}_1(\tau_0 < \infty) = \lim_n \mathbb{P}_1(\tau_0 < \tau_n) = 1 - \lim_n 1/\varphi(n)$'dir. Bu, ancak ve ancak $\varphi(n) = \sum_{j < n} \rho_j \to \infty$ ise $1$'dir. Son olarak $\mathbb{P}_0(\tau_0^+ < \infty) = 1 - p_0 + p_0 \, \mathbb{P}_1(\tau_0 < \infty)$'dur ve bu, aynı koşul altında $1$'dir.
4. Yansıtılmış yürüyüş için $\rho_j = (q/p)^j$'dir ve ancak ve ancak $p \le \frac12$ ise $\sum_j \rho_j = \infty$'dur. Bu, @sec:cmc-positive ve @exr:cmc-reflected-walk ile uyuşur.
:::

::: solution exr:cmc-product-walks
1. İkili, bağımsızlık gereğince, dört işaret seçiminin her biri $\frac14$ olasılıkla, $(x, y)$'den $(x \pm 1, y \pm 1)$'e geçer. Bu yalnızca şimdiki ikiliye bağlıdır. İki yürüyüş $2n$ anında birbirinden bağımsız olarak $0$'dadır, dolayısıyla olasılık $u_n^2$'dir.
2. @eq:cmc-srw-tail gereğince $u_n^2 \ge \frac{1}{4n}$ ve $\sum_n \frac{1}{4n} = \infty$'dur. @thm:recurrence-criterion gereğince $(0, 0)$ durumu kalıcıdır.
3. Şimdi $2n$ anındaki dönüş olasılığı $u_n^3 \le (2n + 1)^{-3/2}$'dir ve toplam sonludur. Dolayısıyla $(0, 0, 0)$ geçicidir, sınıfı da öyledir.
4. Her adım $x + y$'yi $-2$, $0$ ya da $2$ kadar değiştirir, dolayısıyla $x + y$ çift sayı kalır. $(1, 1)$ ve $(1, -1)$ adımları ve bunların negatifleri, $x + y$'nin çift sayı olduğu her noktaya ulaşır. $(0, 0)$'ın sınıfı $\{(x, y) : x + y \text{ çift}\}$, $(1, 0)$'ın sınıfı ise geri kalanıdır.
5. $C$, $(0, 0)$'ın sınıfı olsun. $C$ üzerindeki ikili zinciri madde 4 gereğince indirgenemezdir ve $\sum_n u_n^2 = \infty$ olduğundan madde 2 gereğince kalıcıdır. $C$'nin her noktasının $C$'de dört $(x \pm 1, y \pm 1)$ komşusu vardır ve bunların her biri o noktaya $\frac14$ olasılıkla adım atar. Dolayısıyla $C$ üzerindeki sayma ölçüsü değişmezdir. @thm:cmc-invariant-measure gereğince her değişmez ölçü onun bir katıdır, dolayısıyla hiçbirinin toplam kütlesi $1$ değildir. Zincirin durağan dağılımı yoktur ve zincir @thm:cmc-positive-recurrence gereğince sıfır kalıcıdır. Onun $(0, 0)$'dan başlayan bağımsız iki kopyası, dört bağımsız basit yürüyüştür. Bunların çarpım zinciri $2n$ anında $u_n^4 \le (2n + 1)^{-2}$ olasılıkla başlangıcındadır ve $\sum_n (2n + 1)^{-2} < \infty$'dur. @thm:recurrence-criterion gereğince başlangıç geçicidir ve çarpım zincirinin onu içeren sınıfı da öyledir.
:::

::: solution exr:cmc-ratio-limit
1. $W_j(y)$, $E_j$ gezintisinde $y$'ye yapılan ziyaretlerin sayısı olsun. @prop:cmc-excursions-iid gereğince $W_j(y)$'ler bağımsız ve aynı dağılımlıdır ve ortalamaları $\mu_x(y) < \infty$'dur, dolayısıyla güçlü yasa gereğince $\frac1k \sum_{j \le k} W_j(y) \to \mu_x(y)$'dir. $\tau_x^{(k-1)} < n \le \tau_x^{(k)}$ için $V_x(n) = k$'dir ve
$$ \sum_{j < k} W_j(y) \le V_y(n) \le \sum_{j \le k} W_j(y) . $$
$k$'ye bölün ve $n \to \infty$ alın; o zaman $k \to \infty$'dur.
2. @prop:cmc-transient-invariant önermesinden sonraki metin gereğince her $y$ için $\mu_0(y) = 1$'dir. Yürüyüş sıfır kalıcıdır, dolayısıyla @prop:cmc-null-fraction gereğince $V_y(n)/n \to 0$'dır.
3. $M > 0$ olsun. $\sum_y \mu_x(y) = m_x = \infty$ olduğundan $\sum_{y \in F} \mu_x(y) > M$ olan sonlu bir $F$ kümesi vardır. $n \ge \sum_{y \in F} V_y(n)$ olduğundan
$$ \frac{V_x(n)}{n} \le \frac{V_x(n)}{\sum_{y \in F} V_y(n)} \to \frac{1}{\sum_{y \in F} \mu_x(y)} < \frac1M . $$
Dolayısıyla $V_x(n)/n$'nin üst limiti $0$'dır.
:::

::: solution exr:cmc-doeblin1938
Sonlu bir küme üzerindeki bağlaşım akıl yürütmesinin bir biçimi şudur. Zincirin iki kopyasını, $x$'ten başlayan $X$'i ve $\pi$'den başlayan $Y$'yi, aynı anda ilk kez aynı durumda oldukları $T$ zamanına kadar bağımsız çalıştırın. Ondan sonra birlikte hareket etsinler. İkinci kopya $\mathbb{P}_\pi$ dağılımını korur, dolayısıyla her andaki dağılımı $\pi$'dir ve iki kopya $T$'den sonra uyuşur. @thm:cmc-convergence teoreminin ispatındaki gibi, $d_{TV}(P^n(x, \cdot), \pi) \le \mathbb{P}(T > n)$'dir. $\delta$, $P^m$'nin en küçük elemanı olsun; küme sonlu olduğundan bu pozitiftir; bir $z$ durumunu sabitleyin. Her $(u, v)$ durum ikilisinden başlayan bağımsız kopyaların ikisi de, en az $\delta^2 = \varepsilon$ olasılıkla, $m$ anında $z$'dedir, dolayısıyla en az bu olasılıkla $m$ adım içinde buluşurlar. İkilinin $m, 2m, \ldots$ anlarındaki Markov özelliği gereğince, $km$ adımda buluşmama olasılıkları en çok $(1 - \varepsilon)^k$'dir. Dolayısıyla $\mathbb{P}(T > n) \le (1 - \varepsilon)^{\lfloor n/m \rfloor}$'dir ve yakınsama geometriktir. Yalnızca $\delta > 0$ sınırı sonlu durum uzayına ihtiyaç duyar. @thm:cmc-convergence teoreminin ispatı onun yerine çarpım zincirinin kalıcılığını koyar; bu, sonlu bir buluşma zamanı verir, ama bir hız vermez.
:::

::: solution exr:cmc-kac1947
1. $b_0 = 1$ olsun. Durağanlık gereğince $b_n = \mathbb{P}(X_1 \notin A, \ldots, X_n \notin A)$'dır ve
$$ \mathbb{P}(X_0 \in A, \, X_1 \notin A, \ldots, X_n \notin A) = b_n - b_{n+1} \quad (n \ge 0) . $$
Sol taraf $\mathbb{P}(X_0 \in A, \, r > n)$'dir. $n \ge 0$ üzerinden toplayın: $\mathbb{E}[r; X_0 \in A] = \sum_{n \ge 0} \mathbb{P}(X_0 \in A, \, r > n) = 1 - \lim_n b_n$. $b_n$'nin limiti, hiçbir $X_n$'nin $A$'da olmamasının olasılığıdır ve bu, varsayım gereğince $0$'dır. Dolayısıyla $\mathbb{E}[r; X_0 \in A] = 1$'dir ve $\mathbb{P}(X_0 \in A)$'ya böleriz. İspat Markov özelliğini değil, durağanlığı kullanır.
2. $\mathbb{P}(\xi = 0) = \mathbb{P}(\xi = 1) = \frac12$ ile, her $n$ için $X_n = \xi$ olsun. Dizi durağandır ve $\mathbb{P}(X_0 \in A) = \frac12$'dir. $X_0 = 1$ verildiğinde $r = 1$'dir, dolayısıyla $\mathbb{E}[r \mid X_0 \in A] = 1 \ne 2$'dir. $\xi = 0$ olan yollar $A$'yı hiç ziyaret etmez ve madde 1'in toplamı $1 - \lim_n b_n = \frac12$ verir.
3. $P$ indirgenemez ve pozitif kalıcı olsun ve onu $\pi$'den başlatın. Dizi durağandır ve @prop:cmc-recurrent-closed gereğince hemen hemen her yol $x$'i ziyaret eder. $X_0 = x$ verildiğinde dizi, $x$'ten başlayan zincirdir, dolayısıyla $\mathbb{E}[r \mid X_0 = x] = m_x$'tir ve madde 1, $m_x = 1/\pi(x)$ verir; bu, @eq:cmc-kac eşitliğidir. $N$ toplu Ehrenfest modeli için $\pi(k) = \binom{N}{k} 2^{-N}$'dir, dolayısıyla $k$'ye ortalama dönüş zamanı $2^N / \binom{N}{k}$'dir. Bu, $N/2$'den uzak $k$ ve büyük $N$ için devasadır. $k = N/2$ için $\sqrt{N}$ mertebesindedir: $N = 10$ için $2^{10}/\binom{10}{5} \approx 4.06$'dır ve Stirling formülü $\sqrt{\pi N / 2} \approx 3.96$ verir.
:::

::: solution exr:cmc-winters-compute
1. Tam kuru dönemlerin $1000$ ortalamasının ortalaması $7.31$, standart sapması $0.41$'dir.
2. Kümelerin $0.383$ oranında ortalama en çok $7.17$'dir. Kayıt, modelden tipik bir çekiliştir.
3. Bir dönem yalnızca yaklaşık $90$ günlük bir kışın içinde başlar ve biterse sayılır. Uzunluğu $\ell$ olan bir dönem yaklaşık $90 - \ell$ yere sığar, dolayısıyla uzun dönemler daha sık kesilir ve tam olanlar kısa uzunlukların lehine yanlıdır. Aynı etki, tam yağışlı dönemlerin ortalamasını $1.98$ yapar; bu, $1/b = 2$'den biraz küçüktür.
:::

::: solution exr:cmc-lean-reversible
`Kernel.IsReversible.invariant`, `π.bind κ = π` diyen `κ.Invariant π`'yi verir. Bileşke çekirdeğin değişmezliği `Kernel.Invariant.comp` ile çıkar. İntegral için `Measure.bind_apply`, `(π.bind κ) s`'yi `κ x s`'nin `π`'ye göre integrali olarak yazar.

```lean
import Mathlib.Probability.Kernel.Invariance
open MeasureTheory ProbabilityTheory

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) : (κ ∘ₖ κ).Invariant π := by
  have hi := h.invariant
  exact hi.comp hi

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) (s : Set α) (hs : MeasurableSet s) : ∫⁻ x, κ x s ∂π = π s := by
  rw [← Measure.bind_apply hs κ.aemeasurable, h.invariant.def]
```
:::
