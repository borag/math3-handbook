---
title: Çözümler
source: content/P3-probability-theory/12-markov-processes/solutions.md
source_hash: "6e290a7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mkv-kernels
1. $Pf(x) = \frac{x^2}{4} + 1$, bu yüzden $P^2 f(x) = \frac14 \big(\frac{x^2}{4} + 1\big) + 1 = \frac{x^2}{16} + \frac54$. Ayrıca $P^2(x, \cdot) = \mathcal{N}(\frac{x}{4}, \frac54)$ olur ve bunun ikinci momenti $\frac{x^2}{16} + \frac54$'tür.
2. $(\pi P)(1) = \frac14 \cdot 0.5 + \frac12 \cdot 0.25 = \frac14$, $(\pi P)(2) = 0.5 \, (\frac14 + \frac12 + \frac14) = \frac12$ ve simetriden $(\pi P)(3) = \frac14$.
3. Her $\delta_{2x}$ bir olasılıktır ve $x \mapsto 2x$ ölçülebilir olduğundan $x \mapsto \delta_{2x}(B) = \mathbf{1}_B(2x)$ de ölçülebilirdir. Zincir, $X_n = 2^n X_0$ dizisidir ve başlangıçtan sonra hiçbir rastgelelik yoktur.
:::

::: answer chk:mkv-canonical
1. $\mathbb{P}(X_0 \in B_0, X_1 \in B_1, X_2 \in B_2) = \sum_{x_0 \in B_0} \sum_{x_1 \in B_1} \sum_{x_2 \in B_2} \mu(x_0) P(x_0, x_1) P(x_1, x_2)$.
2. $C = \{\omega : \omega_k \in B \text{ şu değerlerin biri için: } k \ge 0\} = \bigcup_k \{X_k \in B\}$, çünkü $X_k \circ \theta_5 = X_{k+5}$.
3. Her $\nu_{n+1}$, $S^{n+1}$ kümesine $1$ kütle verir, bu yüzden limit dağılım her $\{x_n \in S\}$ kümesine $1$ kütle verir. $S^{\mathbb{N}}$ kümesi bu kümelerin sayılabilir kesişimidir.
:::

::: answer chk:mkv-strong-markov
1. $\{\tau + 1 = n\} = \{\tau = n - 1\} \in \mathcal{F}_{n-1} \subseteq \mathcal{F}_n$, bu yüzden $\tau + 1$ bir durma zamanıdır. Genel olarak $\tau - 1$ değildir: $\{\tau - 1 = n\} = \{\tau = n + 1\}$ olayı $X_{n+1}$'i gerektirir. $3$'e ilk ziyaret için bu olay, yürüyüşün $n$ zamanında $2$'de olması ve sonraki adımda yukarı çıkmasıdır.
2. Yürüyüş $3$'ün altından başlar ve $\pm 1$ adımlarla ilerler, bu yüzden $3$'e ilk kez $2$'den yukarı bir adımla ulaşır. $\tau$'dan sonra yürüyüş yeniden başlar, yani sonraki adımı $0.6$ olasılıkla yukarıdır.
3. $\frac12 \big(\frac{i-1}{6} + \frac{i+1}{6}\big) = \frac{i}{6}$. Yürüyüş hemen hemen kesin olarak $\{0, 6\}$ kümesine ulaşır, bu yüzden @prop:mkv-harmonic-hitting gereğince $\mathbb{P}_2(6\text{'ya } 0\text{'dan önce ulaşma}) = \frac13$.
:::

::: answer chk:mkv-poisson
1. $\mathbb{P}(T_1 > t) = \mathbb{P}(G_1 > t) = e^{-\lambda t}$ ve $\mathbb{P}(N_t = 0) = e^{-\lambda t}$. İkisi uyuşur, çünkü $\{T_1 > t\} = \{N_t = 0\}$.
2. $\mathbb{E}[N_t N_s] = \mathbb{E}[N_s^2] + \mathbb{E}[N_s] \, \mathbb{E}[N_t - N_s] = \lambda s + \lambda^2 s^2 + \lambda s \cdot \lambda (t - s) = \lambda s + \lambda^2 s t$.
3. @prop:mkv-order-statistics gereğince, $N_1 = 1$ verildiğinde $T_1$ zamanı $[0, 1]$ üzerinde düzgündür. $N_1 = 2$ verildiğinde $T_1$, iki bağımsız düzgün noktanın küçüğüdür ve $\mathbb{E}[T_1] = \int_0^1 (1 - u)^2 \, du = \frac13$.
:::

::: answer chk:mkv-poisson-operations
1. @thm:mkv-thinning gereğince uzun aramalar hızı saatte $1$ olan bir Poisson süreci oluşturur. İki saatte hiç uzun arama olmaması olasılığı $e^{-2} \approx 0.135$'tir.
2. $\mathbb{P}(N^1_1 = k \mid N_1 = 5) = \mathbb{P}(N^1_1 = k) \mathbb{P}(N^2_1 = 5 - k) / \mathbb{P}(N_1 = 5) = \binom{5}{k} r^k (1 - r)^{5-k}$, burada $r = \lambda_1 / (\lambda_1 + \lambda_2)$. Yani dağılım $\operatorname{Bin}(5, r)$'dir.
3. @prop:mkv-inspection önermesinin 1. maddesini kullanın. $e^{-\lambda t}$ olasılıkla yaş $t$'dir ve bu durumda $L_t > x$ demek $R_t > x - t$ demektir. Aksi hâlde $a < t$ yaşının yoğunluğu $\lambda e^{-\lambda a}$'dır. Böylece
$$ \mathbb{P}(L_t > x) = e^{-\lambda t} e^{-\lambda (x - t)} + \int_0^t \lambda e^{-\lambda a} e^{-\lambda (x - a)} \, da = (1 + \lambda t) e^{-\lambda x} . $$
Yaş en çok $t$ olduğundan, $x > t$ için bu değer $(1 + \lambda x) e^{-\lambda x}$'ten küçüktür.
:::

::: answer chk:mkv-continuous-time
1. Çıkış hızları $q = (3, 2, 3)$'tür. Sıçrama matrisinin satırları $(0, \frac23, \frac13)$, $(\frac12, 0, \frac12)$ ve $(\frac13, \frac23, 0)$'dır. Ortalama kalma süreleri $\frac13$, $\frac12$ ve $\frac13$'tür.
2. $\mathbb{P}_1(X_t = 2) = \frac12 + e^{-4t} (0 - \frac12) = \frac12 - \frac12 e^{-4t}$. $t = 0.5$ için bu değer $\frac12 - \frac12 e^{-2} = 0.4323$'tür.
3. Her $y$ için, $\pi Q = 0$ denkleminin $y$ sütunundan $\sum_{x \ne y} \pi(x) q(x) \Pi(x, y) = \sum_{x \ne y} \pi(x) q(x, y) = \pi(y) q(y)$ bulunur. Yani $\tilde\pi$, sıçrama matrisi için durağandır. Burada $\pi(x) q(x) = (\frac34, 1, \frac34)$ ve $\tilde\pi = (0.3, 0.4, 0.3)$ olur, yani sıçramaların $0.4$'ü $2$ biçimine gider. $2$ biçimine her ziyaret ortalama $\frac12$ sürer, diğerleri için bu süre $\frac13$'tür. Bu yüzden daha az ziyaret ona zamanın yarısını verir.
:::

::: answer chk:mkv-queue
1. $\sum_{k \ge 3} \frac13 (\frac23)^k = (\frac23)^3 = \frac{8}{27} \approx 0.296$.
2. $L = \rho / (1 - \rho)$ ve $W = 1 / (\mu - \lambda)$ ikisi de sonsuza ıraksar. $\rho = 0.9$ için $L = 9$, $\rho = 0.99$ için $L = 99$.
3. @prop:mkv-little gereğince $W = L / \lambda = 10 / 40$ saat, yani $15$ dakika.
:::

## Alıştırmalar

::: solution exr:mkv-ar1-square
1. Tümevarım $P^n f(x) = a^{2n} x^2 + 1 + a^2 + \cdots + a^{2(n-1)}$ verir. Bu, $a^2 \ne 1$ için $a^{2n} x^2 + \frac{1 - a^{2n}}{1 - a^2}$, $a^2 = 1$ için $x^2 + n$ olur. Bu, $P^n(x, \cdot) = \mathcal{N}(a^n x, \frac{1 - a^{2n}}{1 - a^2})$ dağılımının ortalamasının karesi artı varyansıdır.
2. $\mathbb{E}[\varepsilon^2] = 1$, $\mathbb{E}[\varepsilon^4] = 3$ ve mertebesi tek sayı olan momentler $0$ olduğundan $Pg(x) = \mathbb{E}[(ax + \varepsilon)^4] = a^4 x^4 + 6 a^2 x^2 + 3$.
:::

::: solution exr:mkv-no-arrival
1. $N_{s+t} - N_s \sim \operatorname{Poisson}(\lambda t)$, bu yüzden olasılık $e^{-\lambda t}$'dir.
2. $u = \lambda t$ olsun. $\mathbb{P}(N_t \ge 2) = 1 - e^{-u}(1 + u)$. $u$'nun bu fonksiyonu $u = 0$'da $0$'dır ve türevi $u e^{-u} \le u$'dur, bu yüzden en çok $u^2 / 2$'dir. O hâlde $\mathbb{P}(N_t \ge 2) / t \le \lambda^2 t / 2 \to 0$.
:::

::: solution exr:mkv-order-mean
@prop:mkv-order-statistics gereğince $T_k$, $[0, t]$ içindeki $n$ bağımsız düzgün noktanın $k$-inci en küçüğüdür. Noktalar $[0, t]$ aralığını, toplamı $t$ olan $n + 1$ aralığa $D_1, \ldots, D_{n+1}$ böler. Simpleks üzerindeki $n! / t^n$ yoğunluğu, aralıkların her permütasyonu altında değişmez. Bu permütasyon, $(D_1, \ldots, D_n)$'nin determinantı $\pm 1$ olan ve simpleksi kendisine götüren afin bir dönüşümüdür. Yani aralıkların dağılımı aynıdır, her birinin ortalaması $t / (n + 1)$'dir ve $\mathbb{E}[T_k] = \mathbb{E}[D_1 + \cdots + D_k] = k t / (n + 1)$.
:::

::: solution exr:mkv-two-state-q
$$ Q = \begin{pmatrix} -\alpha & \alpha \\ \beta & -\beta \end{pmatrix} , \qquad \Pi = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
$\pi Q = 0$ denklemi $\alpha \pi(0) = \beta \pi(1)$ olarak okunur, bu yüzden $\pi = \big(\frac{\beta}{\alpha + \beta}, \frac{\alpha}{\alpha + \beta}\big)$.
:::

::: solution exr:mkv-ar1-stationary
1. $P^n(x, \cdot)$ dağılımının karakteristik fonksiyonu $\exp\big(i s a^n x - \frac{s^2}{2} \frac{1 - a^{2n}}{1 - a^2}\big)$'dir. Her $s$ için bu, $\pi$'nin karakteristik fonksiyonu olan $\exp\big(-\frac{s^2}{2(1 - a^2)}\big)$'ye yakınsar. Yani @thm:chf-levy-continuity gereğince $P^n(x, \cdot) \Rightarrow \pi$.
2. $\nu$ durağan olsun, yani $\nu = \nu P^n$. Sınırlı sürekli $h$ için $\int h \, d\nu = \int P^n h(x) \, \nu(dx)$. 1. maddeden her $x$ için $P^n h(x) \to \int h \, d\pi$ ve $\lvert P^n h \rvert \le \sup \lvert h \rvert$. Baskın yakınsaklık, bütün sınırlı sürekli $h$ için $\int h \, d\nu = \int h \, d\pi$ verir, yani $\nu = \pi$.
3. $a = 1$ için $P^n(x, \cdot) = \mathcal{N}(x, n)$ ve $\mathcal{N}(x, n)$ yoğunluğu en çok $1 / (2 \sqrt{n})$ olduğundan $P^n(x, [-K, K]) \le K / \sqrt{n}$. Durağan bir $\nu$ için her $n$'de $\nu([-K, K]) = \int P^n(x, [-K, K]) \, \nu(dx) \le K / \sqrt{n}$ olurdu. Bu yüzden her $K$ için $\nu([-K, K]) = 0$ ve $\nu(\mathbb{R}) = 0$ çıkar.
:::

::: solution exr:mkv-superposition-race
$S \sim \operatorname{Exp}(\lambda_2)$, $N^2$ sürecinin ilk varışı olsun. $S$, $N^1$'den bağımsızdır ve $K = N^1_S$. Böylece
$$ \mathbb{P}(K = k) = \int_0^\infty \lambda_2 e^{-\lambda_2 s} e^{-\lambda_1 s} \frac{(\lambda_1 s)^k}{k!} \, ds = \frac{\lambda_2 \lambda_1^k}{(\lambda_1 + \lambda_2)^{k+1}} = r^k (1 - r) , $$
$\int_0^\infty s^k e^{-cs} \, ds = k! / c^{k+1}$ eşitliğinden.
:::

::: solution exr:mkv-two-state-exp
Doğrudan bir çarpım $Q^2 = (\alpha + \beta) \begin{pmatrix} \alpha & -\alpha \\ -\beta & \beta \end{pmatrix} = -(\alpha + \beta) Q$ verir. $c = \alpha + \beta$ ile $k \ge 1$ için $Q^k = (-c)^{k-1} Q$, bu yüzden
$$ e^{tQ} = I + \sum_{k \ge 1} \frac{t^k (-c)^{k-1}}{k!} Q = I + \frac{1 - e^{-ct}}{c} Q . $$
Böylece $P_{00}(t) = 1 - \alpha \frac{1 - e^{-ct}}{c} = \frac{\beta + \alpha e^{-(\alpha + \beta) t}}{\alpha + \beta}$ olur ve bu, $\pi(0) = \beta / (\alpha + \beta)$'ya yakınsar.
:::

::: solution exr:mkv-mm1-line
Bekleyenlerin sayısı $(Q - 1)^+$'dır, bu yüzden $L_q = L - \mathbb{P}(Q \ge 1) = \frac{\rho}{1 - \rho} - \rho = \frac{\rho^2}{1 - \rho}$. Sistemde geçen süre, bekleme artı ortalaması $1 / \mu$ olan bir hizmettir, bu yüzden $W_q = \frac{1}{\mu - \lambda} - \frac{1}{\mu} = \frac{\lambda}{\mu (\mu - \lambda)}$. O hâlde $\lambda W_q = \frac{\lambda^2}{\mu (\mu - \lambda)} = \frac{\rho^2}{1 - \rho} = L_q$ olur ve bu, bekleyenler için Little yasasıdır. $\lambda = 2$ ve $\mu = 3$ için $L_q = \frac43$ ve $W_q = \frac23$.
:::

::: solution exr:mkv-expected-exit
$H = H_A$ olsun. $k < H$ için $(Pg - g)(X_k) = -1$, bu yüzden @prop:mkv-chain-martingale içindeki martingalin $H$'de durdurulmuşu $g(X_{n \wedge H}) - g(i) + n \wedge H$'dir. Durdurulmuş bir martingal bir martingaldir (@thm:mart-transform), bu yüzden $\mathbb{E}_i[n \wedge H] = g(i) - \mathbb{E}_i[g(X_{n \wedge H})] \le 2 \sup \lvert g \rvert$. Monoton yakınsaklıkla $\mathbb{E}_i[H] < \infty$, yani $H < \infty$ hemen hemen kesin olarak. O zaman $g(X_{n \wedge H}) \to g(X_H) = 0$ sınırlı biçimde yakınsar ve $g(i) = \mathbb{E}_i[H]$.

Denklem $0.4 \, g(i+1) + 0.6 \, g(i-1) - g(i) = -1$'dir. Bir özel çözüm $5i$'dir, çünkü $q - p = 0.2$; $-1$ yerine $0$ konunca elde edilen denklemin çözümleri $A + B \cdot 1.5^i$'dir. Sınır değerleri şunu verir:
$$ g(i) = 5i - 30 \, \frac{1.5^i - 1}{1.5^6 - 1} = 5 \big(i - 6 f(i)\big) , $$
burada $f$, önce $6$'ya ulaşma olasılığıdır. Böylece $g(3) = 15 - 30 \cdot \frac{8}{35} = \frac{57}{7} \approx 8.14$.
:::

::: solution exr:mkv-inspection-limit
1. @prop:mkv-inspection önermesinin 3. maddesi gereğince, $t \ge x$ olur olmaz $\mathbb{P}(L_t \le x) = \int_0^x \lambda^2 y e^{-\lambda y} \, dy$. Yani dağılım fonksiyonları her $x$'te yakınsar ve @prop:wconv-cdf dağılımda yakınsamayı verir.
2. $\int_0^\infty y g(y) \, dy = 1 / \lambda$ ve $x g(x) \lambda = \lambda^2 x e^{-\lambda x}$. Uzun bir zaman boyunca, uzunluğu $x$ civarında olan boşluklar zamanın, sayıları çarpı $x$ ile orantılı bir kısmını kaplar. Çok ileride sabit bir zaman, böyle bir boşluğa $x g(x)$ ile orantılı bir olasılıkla düşer. Bu, sabit bir zamanı kapsayan boşluğun boyut yanlılığıdır.
:::

::: solution exr:mkv-restart-route
$n \ge 0$ için $A_n = A \cap \{\tau = n, X_n = y\}$ olsun. $A \in \mathcal{F}_\tau$ olduğundan $A \cap \{\tau = n\}$ olayı yalnızca $X_0, \ldots, X_n$'ye bağlıdır, $A_n$ de öyledir ve $A_n \subseteq \{X_n = y\}$. $\mathbb{P}(A_n) > 0$ ise P1, @prop:markov-restart şunu verir:
$$ \mathbb{P}(A_n, X_{n+i} = z_i \text{ şu değerler için: } 1 \le i \le m) = \mathbb{P}(A_n) \, \mathbb{P}_y(X_i = z_i \text{ şu değerler için: } 1 \le i \le m) , $$
ve $\mathbb{P}(A_n) = 0$ ise iki taraf da $0$'dır. $A_n$ üzerinde $X_{\tau + i} = X_{n+i}$. $n$ üzerinden toplayın: $A_n$ olayları ayrıktır ve birleşimleri $A \cap \{\tau < \infty, X_\tau = y\}$'dir. Bu argüman yalnızca $\tau$'nun bir durma zamanı olduğunu kullanır, bu yüzden $H_B$'yi de kapsar.
:::

::: solution exr:mkv-grid-route
1. $(t_{i-1}, t_i]$ aralıklarındaki artımlar ayrık dilim kümelerindeki başarıları sayar, bu yüzden bağımsızdırlar ve dağılımları $\operatorname{Bin}(n_i, \lambda / m)$'dir. Burada $n_i$, $(t_{i-1}, t_i]$ içindeki dilim sayısıdır ve $\lvert n_i - m (t_i - t_{i-1}) \rvert \le 1$, bu yüzden $n_i \lambda / m \to \lambda (t_i - t_{i-1})$. P1, @thm:poisson-limit ortak olasılık fonksiyonunun her çarpanının limitini verir ve limit Poisson dağılımlarının çarpımıdır.
2. Başarıların dilim numaraları arasındaki $G^{(m)}_1, G^{(m)}_2, \ldots$ boşlukları bağımsızdır ve $\lambda / m$ parametreli geometriktir; ayrıca $\mathbb{P}(G^{(m)}_1 / m > x) = (1 - \lambda / m)^{\lfloor m x \rfloor} \to e^{-\lambda x}$. Yani $E \sim \operatorname{Exp}(\lambda)$ için $G^{(m)}_1 / m \Rightarrow E$ (@prop:wconv-cdf) ve karakteristik fonksiyonlar yakınsar. $s \in \mathbb{R}^K$ için $\sum_j s_j G^{(m)}_j / m$ toplamının karakteristik fonksiyonu terimlerinkinin çarpımıdır, bu yüzden $E$'nin bağımsız kopyaları $E_1, \ldots, E_K$ ile $\sum_j s_j E_j$'nin karakteristik fonksiyonuna yakınsar. @thm:chf-levy-continuity ve @thm:chf-cramer-wold gereğince $(G^{(m)}_j / m)_{j \le K}$, $(E_j)_{j \le K}$'ye dağılımda yakınsar. Kısmi toplamlar sürekli bir dönüşümdür, bu yüzden @thm:wconv-mapping iddiayı verir.
3. $n_1, \ldots, n_k \ge 0$ sabit olsun, $s_i = n_1 + \cdots + n_i$ ve $K = s_k + 1$ alın. Artımların $n_1, \ldots, n_k$ olması olayı, $T_0 = 0$ ile $N$ için $\{T_{s_i} \le t_i < T_{s_i + 1} \text{ şu değerlerin her biri için: } i\}$'dir ve $N^{(m)}$ için de aynı biçimdedir. Bu olay, sınırı $\{T_j = t_i\}$ kümelerinin birleşiminde yer alan bir $D$ kümesi için $\{(T_1, \ldots, T_K) \in D\}$ olur. Bunların olasılığı $0$'dır, çünkü $T_j$'nin yoğunluğu vardır. @thm:wconv-portmanteau ve 2. madde gereğince $N^{(m)}$ için olasılık, $N$ için olasılığa yakınsar. 1. madde gereğince Poisson olasılıklarının çarpımına da yakınsar. Bu, tanımın 2. ve 3. maddelerini ispatlar.
:::

::: solution exr:mkv-colouring
$0 = t_0 < \cdots < t_k$ sabit olsun, $\Delta_j = t_j - t_{j-1}$ ve $n_j = \sum_c a_{jc}$ olacak biçimde $a_{jc} \ge 0$ alın. $N$'nin aralıklardaki sayıları $n_j$ verildiğinde, $j$ aralığındaki noktaların renkleri bağımsız renklerden oluşan bir blok oluşturur. Bu yüzden oradaki renk sayıları multinomiyaldir ve $j$'ler üzerinden bağımsızdır. Böylece her $j$ ve $c$ için $j$ aralığının $c$ renginden $a_{jc}$ nokta içermesi olasılığı
$$ \prod_{j=1}^{k} e^{-\lambda \Delta_j} \frac{(\lambda \Delta_j)^{n_j}}{n_j!} \cdot \frac{n_j!}{\prod_c a_{jc}!} \prod_c p_c^{a_{jc}} = \prod_{j=1}^{k} \prod_{c=1}^{m} e^{-p_c \lambda \Delta_j} \frac{(p_c \lambda \Delta_j)^{a_{jc}}}{a_{jc}!} , $$
olur, çünkü $\sum_c p_c = 1$. Yani $mk$ artım bağımsızdır ve ortalamaları $p_c \lambda \Delta_j$ olan Poisson dağılımlıdır. Her renk süreci $N$'nin noktalarının bir kısmını sayar, bu yüzden @def:mkv-poisson-process tanımının 1. maddesini sağlar. $m$ sürecin sonlu boyutlu dağılımları çarpımdır, bu yüzden süreçler bağımsızdır.
:::

::: solution exr:mkv-finite-queue
1. $\pi Q = 0$ denkleminin $y \in C$ sütunlarını toplayın: $\sum_{y \in C} \sum_x \pi(x) q(x, y) = 0$. $x \in C$ için satır toplamları $0$'dır, bu yüzden $\sum_{y \in C} q(x, y) = -\sum_{y \notin C} q(x, y)$. Toplam $-\sum_{x \in C, y \notin C} \pi(x) q(x, y) + \sum_{x \notin C, y \in C} \pi(x) q(x, y) = 0$ olur. Bir doğum-ölüm zinciri ve $C = \{0, \ldots, k\}$ için kesimi yalnızca $q(k, k+1) = \lambda_k$ ve $q(k+1, k) = \mu_{k+1}$ hızları geçer, bu da @eq:mkv-detailed-balance eşitliğini verir. Karşıtı, @prop:mkv-birth-death-stationary ispatının son adımıdır.
2. Burada $k < N$ için $\lambda_k = \lambda$, $\lambda_N = 0$ ve $\mu_k = \mu$. Böylece $\rho \ne 1$ için $\pi_N(k) = \rho^k (1 - \rho) / (1 - \rho^{N+1})$. Kuyrukta $N$ kişi varken gelen müşteri geri çevrilir. Varışlar durumdan bağımsız olarak $\lambda$ hızıyla gelir, bu yüzden durağan rejimde gelen bir müşteri sistemde $\pi_N(N) = \rho^N (1 - \rho) / (1 - \rho^{N+1})$ olasılıkla $N$ kişi bulur. $\rho < 1$ için $\pi_N(k) \to (1 - \rho) \rho^k$, yani @thm:mkv-mm1 dağılımı. $\lambda = \mu$ için dağılım $\{0, \ldots, N\}$ üzerinde düzgündür.
:::

::: solution exr:mkv-erlang1909
Erlang, çağrıların birbirinden bağımsız geldiğini, zamana eşit biçimde yayıldığını ve birim zamandaki ortalama sayılarının sabit olduğunu varsayar. Sabit uzunluklu bir aralıktaki çağrı sayısının, ortalaması uzunlukla orantılı bir Poisson dağılımına sahip olduğunu bulur. Bizim terimlerimizle çağrılar bir Poisson süreci oluşturur: $t$ uzunluklu bir aralıktaki sayı, @def:mkv-poisson-process tanımının 3. maddesi gereğince $\operatorname{Poisson}(\lambda t)$'dir ve ayrık aralıklardaki sayılar, 2. madde gereğince bağımsızdır. @thm:mkv-poisson-increments, çağrılar arasındaki üstel boşlukların aynı modeli verdiğini gösterir.
:::

::: solution exr:mkv-kolmogorov1931
Kolmogorov, $s < u < t$ için Chapman-Kolmogorov denklemini sağlayan $P(s, x; t, A)$ geçiş olasılıklarından başlar. Sonlu sayıda durum için, kısa sürelerdeki geçiş olasılıklarının türevleri olduğunu, yani bir durumdan ötekine geçiş hızlarının bulunduğunu varsayar. Bu koşullar altında biri sonraki zamanda, biri önceki zamanda olmak üzere iki denklem sistemi türetir. Zamana bağlı olmayan hızlar için bunlar, @prop:mkv-forward-backward içindeki $P'(t) = P(t) Q$ ve $P'(t) = Q P(t)$ denklemleridir. $\mathbb{R}$ içindeki durumlar için, küçük yer değiştirmelerin ilk iki momentinin zamanda doğrusal davrandığını varsayar ve difüzyon denklemlerini bulur.
:::

::: solution exr:mkv-gillespie-compute
1. $s = 1, \ldots, 5$ tohumları ve $T = 10^4$ ile oranlar $(0.2485, 0.4988, 0.2527)$, $(0.2487, 0.4998, 0.2515)$, $(0.2509, 0.4987, 0.2504)$, $(0.2486, 0.5011, 0.2503)$ ve $(0.2541, 0.4936, 0.2523)$'tür. En büyük hata $0.0064$'tür.
2. Çalıştırmalar birim zamanda $2.5068$, $2.5099$, $2.5213$, $2.5342$ ve $2.5402$ sıçrama yapar; karşılaştırılacak değer $\sum_x \pi(x) q(x) = \frac34 + 1 + \frac34 = 2.5$'tir.
3. $1$ tohumuyla $T = 10^2$, $10^3$, $10^4$ ve $10^5$ için en büyük hatalar $0.0391$, $0.0144$, $0.0027$ ve $0.0018$'dir. Yaklaşık olarak $1 / \sqrt{T}$ gibi azalırlar; merkezî limit teoreminin zaman ortalamaları için önerdiği hız budur.
:::

::: solution exr:mkv-lean-poisson-sum
Mathlib teoremini uygulayın ve toplamın dağılımını `HasLaw.measureReal_eq` ile `poissonMeasure_real_singleton` kullanarak $\{k\}$ üzerinde değerlendirin.

```lean
open MeasureTheory ProbabilityTheory Real
open scoped NNReal Nat

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X Y : Ω → ℕ}
    (hXY : IndepFun X Y P) (hX : HasLaw X Po(2) P) (hY : HasLaw Y Po(3) P) (k : ℕ) :
    P.real {ω | X ω + Y ω = k} = exp (-5) * 5 ^ k / k ! := by
  have h := hXY.hasLaw_add_poissonMeasure hX hY
  have e := h.measureReal_eq (p := fun n => n = k) (measurableSet_singleton k)
  simp only [Pi.add_apply] at e
  rw [e, Set.ofPred_eq_eq_singleton, poissonMeasure_real_singleton]
  norm_num
```
:::
