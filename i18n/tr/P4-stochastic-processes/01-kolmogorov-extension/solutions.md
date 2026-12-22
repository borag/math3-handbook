---
title: "Çözümler"
source: content/P4-stochastic-processes/01-kolmogorov-extension/solutions.md
source_hash: "f65e0f52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kext-opening
1. $\operatorname{Cov}(S_i, S_j) = \min(i, j)$'dir, dolayısıyla matrisin satırları $(1, 1, 1)$, $(1, 2, 2)$ ve $(1, 2, 3)$'tür. $S_3 - S_1 = Z_2 + Z_3$ farkının dağılımı $\mathcal{N}(0, 2)$'dir.
2. $A$'nın satırları $(1, 0, 0)$ ve $(0, 0, 1)$ olsun. O zaman $(S_1, S_3) = A (S_1, S_2, S_3)$'ün dağılımı $\mathcal{N}(0, A K A^{\top})$'dir ve $A K A^{\top}$'nin satırları $(1, 1)$ ve $(1, 3)$'tür.
3. Tek tek dağılımlar ortak davranış hakkında hiçbir şey söylemez. $S_n$ yürüyüşünün ve $\sqrt{n} \, Z_1$ dizisinin ikisinde de her $n$ için $S_n \sim \mathcal{N}(0, n)$'dir. İkinci dizide $S_2 - S_1$, $S_1$'in bir katıdır, dolayısıyla $\mathbb{R}^{\mathbb{N}}$ üzerindeki iki dağılım farklıdır.
:::

::: answer chk:kext-processes
1. $J = \{1, 2\}$'dir ve taban $(0, \infty)^2$'dir: olay, $\mathbb{R}^{\mathbb{N}}$'nin bir rastgele elemanı olarak görülen yürüyüş için $\pi_{\{1, 2\}}^{-1}((0, \infty)^2)$'dir.
2. $J = T$ için $\pi_T$ dönüşümü $E^T$'nin birim dönüşümüdür. Dolayısıyla her $B \in \mathcal{E}^{\otimes T}$, $\pi_T^{-1}(B)$ silindiridir.
3. Hayır. $\{\omega : \omega(n) > 0 \text{, her } n \text{ için}\}$ kümesinin, sonlu bir $J$ ile, $\pi_J^{-1}(B)$ olduğunu varsayın. $N = \max J$ olsun. Her $n$ için $\omega(n) = 1$ olan yol bu kümededir ve $n \le N$ için $1$, $N$'den sonra $-1$ olan yol onunla $J$ üzerinde uyuşur. Dolayısıyla ikinci yol $\pi_J^{-1}(B)$'dedir, ama kümede değildir.
:::

::: answer chk:kext-projective
1. $\sum_{s, t} a_s a_t s t = (\sum_t a_t t)^2 \ge 0$. Standart normal bir $Z$ ile $X_t = t Z$ süreci için $\operatorname{Cov}(X_s, X_t) = st$'dir.
2. $\nu_{t_1 t_2}(x_1, x_2) = p^{x_1 + x_2} (1 - p)^{2 - x_1 - x_2}$. $x_2 \in \{0, 1\}$ üzerinden toplam $p^{x_1} (1 - p)^{1 - x_1} \, (p + 1 - p) = \nu_{t_1}(x_1)$'dir.
3. $X_2 = 0$ olan kütleler $(0, 0)$'da $0.81$, $(1, 0)$'da $0.02$ ve $(2, 0)$'da $0$'dır; toplamları $0.83$'tür. Ayrıca $(\mu P^2)(0) = P^2(0, 0) = 0.9 \cdot 0.9 + 0.1 \cdot 0.2 = 0.83$'tür.
:::

::: answer chk:kext-extension
1. $S^J$ sonlu olduğundan hepsi. Ulam lemması $K = B$ ile geçerlidir.
2. $\mu_0(A_n) = 2^{-n}$'dir ve $\bigcap_n A_n$, bütün koordinatları pozitif olan yolların kümesidir; bu küme boş değildir. Adım 2, $\mu_0(A_n) \ge \varepsilon > 0$ olan azalan bir dizinin kesişiminin boş olmadığını söyler. $\mu_0(A_n) \to 0$ olduğunda hiçbir şey söylemez.
3. Adım 1'de: $\pi_L^{-1}(B') = \pi_L^{-1}(C')$ eşitliğinden $B' = C'$ yalnızca $\pi_L$ örten olduğu için çıkar. $S$ boş değilse $\pi_L$ örtendir: $S^L$'nin bir noktasını $L$'nin dışında, sabit tutulan bir $s_0 \in S$ ile genişletin. $S$ boşsa ve $T$ boş değilse $S^J$ üzerinde hiçbir dağılım yoktur, dolayısıyla teorem hiçbir şey söylemez.
:::

::: answer chk:kext-canonical
1. $\{X_1 = X_2\} = \{\omega : \omega(1) = \omega(2)\} = \pi_{\{1, 2\}}^{-1}(\{(0, 0), (1, 1)\})$'dir ve olasılığı $\frac14 + \frac14 = \frac12$'dir.
2. $g(x) = \max(x_1, x_2, x_3)$ ile $\Phi = g \circ \pi_{\{1, 2, 3\}}$'tür. @thm:pexp-change-variables gereğince $\mathbb{E}\, \Phi(Y) = \int g \, d\mu_{\{1, 2, 3\}}$'tür.
3. Kanonik süreç $(S^T, \mathcal{B}(S)^{\otimes T}, \mu)$ üzerinde yaşar ve $\mu$, bir projektif aileye ihtiyaç duyan @thm:kext-extension teoreminden gelir. O zaman sürecin sonlu boyutlu dağılımları $\mu_J$'lerdir ve bunlar @eq:kext-proj-compose gereğince projektiftir.
:::

::: answer chk:kext-countable
1. Küme, $q \in [0, 1]$ rasyonel sayıları üzerinden $\bigcap_q \{\omega(q) > 0\}$'dır, yani silindirlerin sayılabilir bir kesişimidir. $T_0 = \mathbb{Q} \cap [0, 1]$ işe yarar.
2. $B'_t - B_t = \mathbf{1}_{\{t = U\}}$'dur ve bunun $t$ üzerinden supremumu her $\omega$ için $1$'dir. Dolayısıyla olasılık $1$'dir, oysa sabit tutulan her $t$ için $\mathbb{P}(B'_t - B_t = 1) = 0$'dır.
3. $T_0$ sayılabilir ve $s \in [0, 1] \setminus T_0$ olsun. $\mathbf{1}_{\{s\}}$ yolu $T_0$ üzerinde $0$ ile uyuşur, ama $\{0\}$'da değildir. Bu, @thm:kext-countable-coordinates ile çelişir.
:::

::: answer chk:kext-ionescu
1. $\varphi$ standart normal yoğunluğu ile $\mathbb{P}(X_0 \in B_0, X_1 \in B_1) = \int_{B_0} \varphi(x_0) \int_{B_1} \varphi(x_1 - x_0) \, dx_1 \, dx_0$'dır. Dolayısıyla, $X_0$'dan bağımsız bir $Z \sim \mathcal{N}(0, 1)$ ile, $X_1 = X_0 + Z$'dir. İkili, ortalaması $0$ olan bir Gauss vektörüdür ve $\operatorname{Var} X_0 = 1$, $\operatorname{Cov}(X_0, X_1) = 1$ ve $\operatorname{Var} X_1 = 2$'dir.
2. $\frac12 \cdot \frac23 \cdot \frac34 \cdot \frac45 = \frac15$.
3. Yalnızca Adım 2'de, @thm:kext-extension ve dolayısıyla Ulam lemması yoluyla. Adım 1, 3 ve 4 her $E$ ölçülebilir uzayı için geçerlidir.
:::

::: answer chk:kext-uses
1. Değiştirilebilirlik gereğince herhangi iki çekilişin dağılımı ilk ikisininkidir. $\mathbb{P}(\text{kırmızı}, \text{kırmızı}) = \frac12 \cdot \frac23 = \frac13$'tür, oysa her çekiliş $\frac12$ olasılıkla kırmızıdır ve $\frac13 \ne \frac14$'tür.
2. $(X_1, \ldots, X_n)$'nin dağılımı $\frac12 \lambda_1^{\otimes n} + \frac12 \lambda_2^{\otimes n}$'dir. Koordinatların yerlerini değiştirdiğimizde iki çarpım dağılımı da değişmez, dolayısıyla karışım da değişmez.
3. $\lambda_1(B) \ne \lambda_2(B)$ olan bir $B$ Borel kümesi ve $\frac1n \sum_{k \le n} \mathbf{1}_B(X_k) \to \lambda_1(B)$ olması olayını alın. Sonlu bir permütasyon limiti değiştirmez, dolayısıyla olay $\mathcal{E}_X$'tedir. Güçlü yasa gereğince olasılığı, $\lambda_1$ seçimi verildiğinde $1$, $\lambda_2$ verildiğinde $0$'dır.
:::

::: solution exr:kext-coin-cylinders
1. $\{(\omega(1), \ldots, \omega(n)) \in B\}$'nin tümleyeni, tabanı $\{0, 1\}^n \setminus B$ olan silindirdir. $n$ koordinat üzerindeki bir silindir, $B \times \{0, 1\}^{m - n}$ tabanıyla, $m \ge n$ koordinat üzerinde de bir silindirdir. Dolayısıyla iki silindir aynı $m$ üzerinde silindirlerdir ve birleşimleri, tabanı tabanların birleşimi olan silindirdir.
2. Küme $\bigcup_k \{\omega(k) = 1\}$'dir. Bunun $\{1, \ldots, n\}$ üzerinde bir silindir olduğunu varsayın. $0$ yolu bu kümede değildir, $\mathbf{1}_{\{n + 1\}}$ yolu ise bu kümededir. Bunlar $\{1, \ldots, n\}$ üzerinde uyuşur; bu bir çelişkidir.
:::

::: solution exr:kext-coins-consistent
Listeyi permüte etmek çarpımın çarpanlarını permüte eder, dolayısıyla @eq:kext-permute geçerlidir. @eq:kext-remove için $x_k \in \{0, 1\}$ üzerinden toplayın. $t_k$'nin çarpanı $p_{t_k} + (1 - p_{t_k}) = 1$ verir, öteki çarpanlar ise $\nu_{t_1 \ldots t_{k-1}}$'i verir.
:::

::: solution exr:kext-walk-positive
$S_1 = Z_1$ ve $S_2 = Z_1 + Z_2$'dir. $(Z_1, Z_2)$ düzleminde $\{Z_1 > 0\}$, açıları $(-\frac{\pi}{2}, \frac{\pi}{2})$'de olan dilimdir, $\{Z_1 + Z_2 > 0\}$ ise açıları $(-\frac{\pi}{4}, \frac{3\pi}{4})$'te olan dilimdir. Kesişimleri, açısı $\frac{3\pi}{4}$ olan $(-\frac{\pi}{4}, \frac{\pi}{2})$ dilimidir. $(Z_1, Z_2)$'nin dağılımı dönmeler altında değişmez, dolayısıyla olasılık $\frac{3\pi/4}{2\pi} = \frac38$'dir. Go testi `TestWalkCylinder`, $0.375$'i kontrol eder.
:::

::: solution exr:kext-sup-not-measurable
$A$ kümesinin, @thm:kext-countable-coordinates teoremindeki sayılabilir $T_0$ ile, σ-cebirde olduğunu varsayın. $s \in [0, 1] \setminus T_0$ seçin. $0$ yolu $A$'dadır ve $2 \cdot \mathbf{1}_{\{s\}}$ onunla $T_0$ üzerinde uyuşur. Dolayısıyla $2 \cdot \mathbf{1}_{\{s\}} \in A$'dır, ama supremumu $2$'dir.
:::

::: solution exr:kext-cylinder-product
1. $E^T = \pi_J^{-1}(E^J)$ ve $E^T \setminus \pi_J^{-1}(B) = \pi_J^{-1}(E^J \setminus B)$'dir. $\pi_J^{-1}(B)$ ve $\pi_K^{-1}(C)$ silindir ve $L = J \cup K$ olsun. @eq:kext-proj-compose gereğince $\pi_J^{-1}(B) = \pi_L^{-1}(\pi_{LJ}^{-1}(B))$'dir ve $\pi_{LJ}$ ölçülebilir olduğundan $\pi_{LJ}^{-1}(B) \in \mathcal{E}^{\otimes L}$'dir. Aynısı $C$ için de geçerlidir. Dolayısıyla birleşim $\pi_L^{-1}(\pi_{LJ}^{-1}(B) \cup \pi_{LK}^{-1}(C))$'dir, yani bir silindirdir.
2. $T = \{1, 2\}$ ve $A \ne \varnothing, E$ olan bir $A \in \mathcal{E}$ alın. $a \in A$ ve $b \notin A$ seçin. $U = (A \times E) \cup (E \times A)$ kümesi iki tek noktalı silindirin birleşimidir. $(b, a)$'yı içerir, ama $(b, b)$'yi içermez, dolayısıyla $B \times E$ biçiminde değildir. Simetri gereğince $E \times B$ biçiminde de değildir. $\pi_{t_1}^{-1}(B_1) \cap \cdots \cap \pi_{t_n}^{-1}(B_n)$ kutuları bir π-sistemi oluşturur ve tek noktalı silindirler $\mathcal{E}^{\otimes T}$'yi ürettiği için onlar da üretir (@def:fub-product-sigma).
:::

::: solution exr:kext-gaussian-consistent
1. Sonlu $J$ ve gerçek $a_t$'ler için $\sum_{s, t \in J} a_s a_t K(s, t) = \operatorname{Var}(\sum_{t \in J} a_t X_t) \ge 0$'dır. Bir Gauss vektörünün dağılımı, ortalaması $m$ ve kovaryansı $C$ ile, $\mathcal{N}(m, C)$'dir (@def:lind-gaussian-vector), dolayısıyla $(X_t)_{t \in J}$'nin dağılımı $\mathcal{N}(m_J, K_J)$'dir.
2. $\operatorname{Cov}(X_s, X_t) = \cos s \cos t + \sin s \sin t = \cos(s - t)$'dir. Her $(X_t)_{t \in J}$ vektörü $(Z_1, Z_2)$'nin bir doğrusal görüntüsüdür, dolayısıyla bir Gauss vektörüdür (@prop:lind-gaussian-linear). Madde 1 gereğince $\cos(s - t)$ fonksiyonu pozitif yarı tanımlıdır.
:::

::: solution exr:kext-markov-chain
1. @eq:kext-markov-fdd ile verilen dağılımlar, @ex:kext-markov-family gereğince bir projektif aile oluşturur. @thm:kext-extension, $\mathbb{N}^{\mathbb{N}}$ üzerinde görüntüleri bunlar olan bir olasılık verir ve kanonik sürecin dağılımları @eq:kext-markov-fdd ile verilenlerdir.
2. $A = \{X_0 = x_0, \ldots, X_n = x_n\}$ olsun. @eq:kext-markov-fdd gereğince $\mathbb{P}(A \cap \{X_{n+1} = y\}) = \mathbb{P}(A) P(x_n, y) = \mathbb{E}[\mathbf{1}_A P(X_n, y)]$'dir. $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$'nin her kümesi böyle $A$ kümelerinin sayılabilir bir ayrık birleşimidir, dolayısıyla özdeşlik her $A \in \mathcal{F}_n$ için geçerlidir.
3. $X_1 = 1$'dir, dolayısıyla $\mathbb{P}(X_2 = 0) = 1 - p$'dir. $4$ anında $0$'a varan yollar $0, 1, 0, 1, 0$ ve $0, 1, 2, 1, 0$'dır, dolayısıyla $\mathbb{P}(X_4 = 0) = (1 - p)^2 + p (1 - p)^2 = (1 - p)^2 (1 + p)$'dir.
:::

::: solution exr:kext-polya
1. $n = 0$ için değer $1$'dir. $k$ tanesi kırmızı olan $n$ çekilişten sonra torbada $n + 2$ top vardır ve bunların $k + 1$ tanesi kırmızıdır. Kırmızı bir çekiliş olasılığı $\frac{k + 1}{n + 2}$ ile çarpar ve $\frac{(k + 1)! \, (n - k)!}{(n + 2)!}$ verir. Siyah bir çekiliş onu $\frac{n - k + 1}{n + 2}$ ile çarpar ve $\frac{k! \, (n + 1 - k)!}{(n + 2)!}$ verir. Değer sıraya yalnızca $k$ yoluyla bağlıdır, dolayısıyla çekilişler değiştirilebilirdir.
2. $\binom{n}{k}$ tane sıra vardır ve $\binom{n}{k} \frac{k! \, (n - k)!}{(n + 1)!} = \frac{1}{n + 1}$'dir.
3. $n$ çekilişten sonra oran, $K_n$, $\{0, \ldots, n\}$ üzerinde düzgün olmak üzere, $R_n = \frac{1 + K_n}{n + 2}$'dir. Dolayısıyla $x \in [0, 1]$ için $\mathbb{P}(R_n \le x) \to x$'tir. Hemen hemen kesin yakınsama dağılımda yakınsamayı verir, dolayısıyla limit düzgün dağılır.
4. Go testi `TestPolya`, $1$ tohumuyla, $10^3$ çekilişlik $10^3$ çalıştırma için $0.0353$, $10^5$ çekilişlik $10^4$ çalıştırma için $0.0057$ uzaklığını verir. $N$ tane bağımsız düzgün nokta için ortalama uzaklık $\sqrt{\pi / 2} \, \ln 2 / \sqrt{N}$'ye yakındır, dolayısıyla iki değer de tipik büyüklüktedir. $10^3$ çekilişte durmanın yanlılığı $10^{-3}$ mertebesindedir ve görünmez.
:::

::: solution exr:kext-not-measurable-sets
Her maddede, $A$ kümesinin ölçülebilir olduğunu varsayın ve @thm:kext-countable-coordinates teoremindeki sayılabilir $T_0$'ı alın. $[0, 1] \setminus T_0$ kümesi sayılamazdır. $T_0$ üzerinde uyuşan ve biri $A$'da olan, öteki olmayan $\omega$ ve $\omega'$ veriyoruz.

1. $\omega = 1$, $A$'da değildir. $s \notin T_0$ ile $\omega' = 1 - \mathbf{1}_{\{s\}}$, $A$'dadır.
2. $\omega = 0$ artandır. $s \in [0, 1) \setminus T_0$ ile $\omega' = \mathbf{1}_{\{s\}}$ artan değildir.
3. $\omega = 0$ sınırlıdır. Birbirinden farklı $s_1, s_2, \ldots \notin T_0$ seçin; $\omega'(s_k) = k$ ve başka yerde $\omega' = 0$ olsun. Bu yol sınırlı değildir.
4. $\omega = 0$ bir Borel fonksiyonudur. $T_0$ sayılabilir olduğundan $V \setminus T_0$ Borel değildir, dolayısıyla $\omega' = \mathbf{1}_{V \setminus T_0}$ bir Borel fonksiyonu değildir.
:::

::: solution exr:kext-bridge
1. $\operatorname{Cov}(B_s - s B_1, B_t - t B_1) = \min(s, t) - t s - s t + s t = \min(s, t) - st$. Bir kovaryans, @exr:kext-gaussian-consistent alıştırmasındaki gibi, pozitif yarı tanımlıdır.
2. $m = 0$ ile @cor:kext-existence sonucunun 2. maddesi süreci verir. Onun $t$ anındaki varyansı $t - t^2 = t (1 - t)$'dir; bu, $t = \frac12$'de en büyüktür ve değeri $\frac14$'tür.
:::

::: solution exr:kext-ulam
1. $B \cap V = B' \cap V$ ise $D = B \triangle B'$ Borel kümesi $V$ ile kesişmez. Dolayısıyla $V \subseteq [0, 1] \setminus D$ ve $\lambda([0, 1] \setminus D) \ge \lambda^*(V) = 1$'dir. Buradan $\lambda(D) = 0$ ve $\lambda(B) = \lambda(B')$ çıkar. $B_k \cap V$ kümeleri ayrıksa aynı akıl yürütme $j \ne k$ için $\lambda(B_j \cap B_k) = 0$ verir. Dolayısıyla $\lambda(\bigcup_k B_k) = \sum_k \lambda(B_k)$ ve $\mu(V) = \lambda([0, 1]) = 1$'dir.
2. Kompakt bir $K \subseteq V$ kümesi $[0, 1]$'de kompakttır, dolayısıyla Boreldir. $[0, 1] \setminus K$ Borel kümesi $[0, 1] \setminus V$'yi içerir, dolayısıyla $\lambda([0, 1] \setminus K) \ge 1$'dir. Buradan $\mu(K) = \lambda(K) = 0$ çıkar ve hiçbir kompakt $K \subseteq V$ için $\mu(V \setminus K) < 1$ değildir.
3. İlk adım, $V$'de kapalı ve tümüyle sınırlı olan, $\mu(V \setminus K_0) \le \varepsilon$ koşulunu sağlayan bir $K_0$ kümesi verir. $V$ tam olmadığından @cor:cpt-closed-totally-bounded uygulanamaz ve madde 2 gereğince böyle bir $K_0$ hiçbir zaman kompakt değildir. Kapalı ve açık kümelerin kullanıldığı ikinci adım her metrik uzayda işler.
:::

::: solution exr:kext-extension-from-it
1. $Y = (Y_0, \ldots, Y_n)$ olsun; dağılımı $\lambda_n$'dir. @thm:cexp-regular-exists gereğince $Y_{n+1}$'in, $Y$ verildiğinde, bir $P_n$ düzenli koşullu dağılımı (@def:cexp-regular), yani $\mathbb{R}^{n+1}$'den $\mathbb{R}$'ye bir çekirdek vardır. $A \subseteq \mathbb{R}^{n+1}$ ve $B \subseteq \mathbb{R}$ Borel kümeleri için
$$ \lambda_{n+1}(A \times B) = \mathbb{E}[\mathbf{1}_A(Y) \, P_n(Y, B)] = \int_A P_n(x, B) \, \lambda_n(dx) . $$
Demek ki $\lambda_{n+1}$ ve @eq:kext-it-step eşitliğinin sağ tarafı kutular üzerinde uyuşur. İkisi de olasılıktır, dolayısıyla @thm:pspace-law-unique gereğince $\mathcal{B}(\mathbb{R}^{n+2})$ üzerinde uyuşurlar.
2. $(\mu_J)$, $J \subseteq \mathbb{N}$ sonlu olmak üzere $\mathbb{R}^J$ uzayları üzerinde bir projektif aile ve $\lambda_n = \mu_{\{0, \ldots, n\}}$ olsun. @eq:kext-remove gereğince $\lambda_{n+1}(C \times \mathbb{R}) = \lambda_n(C)$'dir. $\mu = \lambda_0$ ve madde 1'in çekirdekleriyle @thm:mkv-ionescu-tulcea, $\mathbb{R}^{\mathbb{N}}$ üzerinde bir $\mathbb{P}$ olasılığı verir. @eq:kext-it-fdd ve madde 1 gereğince, tümevarımla, $(X_0, \ldots, X_n)$'nin $\mathbb{P}$ altındaki dağılımı $\lambda_n$'dir. Sonlu bir $J$ ve $n \ge \max J$ için $\mu_J$, @eq:kext-projective gereğince $\lambda_n$'nin görüntüsüdür. Demek ki $\mathbb{P}$'nin görüntüleri $\mu_J$'lerdir ve $\mathbb{P}$, @prop:kext-fdd-determine gereğince biriciktir.
:::

::: solution exr:kext-countable-functions
1. Her rasyonel $q$ için $\{f < q\} \in \mathcal{E}^{\otimes T}$'dir, dolayısıyla @thm:kext-countable-coordinates gereğince yalnızca sayılabilir bir $T_q$'ya bağlıdır. $T_0 = \bigcup_q T_q$ olsun; bu küme sayılabilirdir. $\omega$ ve $\omega'$, $T_0$ üzerinde uyuşuyorsa, her rasyonel $q$ için, $f(\omega) < q$ ancak ve ancak $f(\omega') < q$ iken doğrudur. Dolayısıyla $f(\omega) = f(\omega')$'dür.
2. $[0, 1]$ üzerindeki sürekli bir yolun $[0, 1]$'in rasyonel sayıları üzerinden supremumu aynıdır, dolayısıyla $\sup_t X_t = \sup_q X_q$'dur; bu, rastgele değişkenlerin sayılabilir bir supremumudur. $\omega \mapsto \sup_q \omega(q)$ dönüşümü $\mathbb{R}^{[0, 1]}$ üzerinde ölçülebilirdir ve sürekli yolların dışında $\omega \mapsto \sup_t \omega(t)$'den farklı olabilir. Burada $X$ yalnızca sürekli yolları değer olarak alır ve orada iki dönüşüm uyuşur.
:::

::: solution exr:kext-uncountable-coins
1. $S = \{0, 1\}$ ve $T = [0, 1]$ ile @cor:kext-existence sonucunun 1. maddesi.
2. Her sayılabilir $T_0$ için bir $s \notin T_0$ seçin. $0$ ve $\mathbf{1}_{\{s\}}$ yolları $T_0$ üzerinde uyuşur ve yalnızca ikincisi kümededir. Dolayısıyla küme, @thm:kext-countable-coordinates gereğince ölçülebilir değildir. Küme, $q$ rasyonel sayıları üzerinden $\bigcup_q \{\omega(q) = 1\}$'i içerir ve bunun olasılığı $1 - \lim_n 2^{-n} = 1$'dir.
3. $(t, \omega) \mapsto (X_t(\omega) - \frac12)(X_s(\omega) - \frac12)$ dönüşümü $A \times A \times \Omega$ üzerinde sınırlı ve ölçülebilirdir, dolayısıyla Fubini teoremi gereğince
$$ \mathbb{E}\Big[\Big(\int_A (X_t - \tfrac12) \, dt\Big)^2\Big] = \int_A \int_A \mathbb{E}\big[(X_s - \tfrac12)(X_t - \tfrac12)\big] \, ds \, dt . $$
İntegrali alınan fonksiyon, bağımsızlık gereğince, $s = t$ için $\frac14$ ve $s \ne t$ için $0$'dır. Köşegenin alanı $0$'dır, dolayısıyla değer $0$'dır. Demek ki, hemen hemen kesin olarak, uçları rasyonel olan bütün $A$ aralıkları için $\int_A (X_t - \frac12) \, dt = 0$'dır. O zaman $(X_t(\omega) - \frac12) \, dt$ sonlu işaretli ölçüsü, $\mathcal{B}[0, 1]$'i üreten bir π-sistemi üzerinde $0$'dır, dolayısıyla $0$'dır ve hemen hemen her $t$ için $X_t(\omega) = \frac12$'dir. Ama $X_t \in \{0, 1\}$'dir.
:::

::: solution exr:kext-doob1953
Doob, Daniell-Kolmogorov teoremini Bölüm I'de ele alır ve Bölüm II'nin 1. kısmı, sonlu boyutlu dağılımların tutarlı bir ailesinden bir süreç kurar. Bölüm II'nin 2. kısmı, @sec:kext-countable kısmının problemiyle karşılaşır. Orada hangi durum uzaylarına izin verdiğini ve hangi koşulun @lem:kext-ulam lemmasındaki kompakt kümelerin rolünü oynadığını kontrol edin.

1. $B \cap A_n = B' \cap A_n$ ise $D = B \triangle B'$ Borel kümesi $A_n$ ile kesişmez. Dolayısıyla $A_n \subseteq D^c$'dir ve $A_n \supseteq V_n$ olduğundan $\lambda(D^c) \ge \lambda^*(A_n) = 1$'dir. Buradan $\lambda(D) = 0$ ve $\lambda(B) = \lambda(B')$ çıkar. $B_k \cap A_n$ kümeleri ayrıksa aynı akıl yürütme $j \ne k$ için $\lambda(B_j \cap B_k) = 0$ verir. Dolayısıyla $\lambda(\bigcup_k B_k) = \sum_k \lambda(B_k)$'dir ve $P_n$ sayılabilir toplamsaldır.
2. $k \le n$ için $A_n \subseteq A_k$ olduğundan köşegen dönüşümü $A_n$'yi $A_1 \times \cdots \times A_n$ içine gönderir. Bir $D \subseteq [0, 1]^n$ Borel kümesi ile $C = D \cap (A_1 \times \cdots \times A_n)$ ve $D' = \{x : (x, \ldots, x) \in D\}$ olsun; $D'$ bir Borel kümesidir. O zaman $\mu_n(C) = P_n(D' \cap A_n) = \lambda(D')$ ve $\mu_{n+1}(C \times A_{n+1}) = P_{n+1}(D' \cap A_{n+1}) = \lambda(D')$'dür. Demek ki $\mu_n$'ler tutarlıdır.
3. $C_n = \{\omega_1 = \cdots = \omega_n\}$ kümesi çarpım σ-cebirindedir: tümleyeni, $\{\omega_k < q < \omega_{k+1}\}$ ve $\{\omega_{k+1} < q < \omega_k\}$ kümelerinin $k < n$ ve rasyonel $q$'lar üzerinden birleşimidir. Görüntüleri $\mu_n$'ler olan bir $\mu$ olasılığı için, her $n$ için, $\mu(C_n) = \mu_n(\text{köşegen}) = 1$'dir, dolayısıyla $\mu(\bigcap_n C_n) = 1$'dir. $\bigcap_n C_n$'deki bir yol sabittir ve değeri, her $n$ için $x \in A_n$ olan bir $x$'tir. Ama $V_k$'ler ayrık olduğundan $\bigcap_n A_n = \varnothing$'dir. Dolayısıyla $\bigcap_n C_n = \varnothing$'dir; bu bir çelişkidir.
:::

::: solution exr:kext-daniell1919
Okuma kısmı okura aittir. Daniell, 2. ve 3. maddelerin yaptığı gibi, kümelerin ölçüleri yerine fonksiyonların integralleriyle çalışır.

1. $\rho(\omega, \omega') = \sum_k 2^{-k} \min(d(\omega(k), \omega'(k)), 1)$ ile $S^{\mathbb{N}}$ uzayı, çarpım topolojisine sahip bir metrik uzaydır. @thm:tych-tychonoff gereğince kompakttır.
2. $L = J \cup K$ ile $g \circ \pi_J + h \circ \pi_K = (g \circ \pi_{LJ} + h \circ \pi_{LK}) \circ \pi_L$'dir ve aynısı çarpımlar için de geçerlidir. Dolayısıyla $\mathcal{C}$ bir cebirdir ve sabitleri içerir. $\omega(k) \ne \omega'(k)$ ise $S^{\{k\}}$ üzerindeki $x \mapsto d(x, \omega(k))$ fonksiyonu $\omega$ ile $\omega'$'yü ayırır. Dolayısıyla $\mathcal{C}$, @thm:sw-stone-weierstrass gereğince yoğundur.
3. $g \circ \pi_J = h \circ \pi_K$ ise, $\pi_L$ örten olduğundan, $g \circ \pi_{LJ} = h \circ \pi_{LK}$'dir ve @eq:kext-projective, $\int g \, d\mu_J = \int g \circ \pi_{LJ} \, d\mu_L = \int h \, d\mu_K$ verir. Demek ki $\Lambda$ iyi tanımlıdır, pozitif ve doğrusaldır ve $\lvert \Lambda f \rvert \le \lVert f \rVert_\infty$'dur. Düzgün süreklilikle $C(S^{\mathbb{N}})$ üzerinde, $\Lambda 1 = 1$ olan pozitif bir doğrusal fonksiyonele genişler. @thm:rmk-riesz gereğince $\Lambda f = \int f \, d\mu$ olan bir $\mu$ olasılığı vardır. Dolayısıyla her sürekli $g$ için $\int g \, d(\mu \circ \pi_J^{-1}) = \int g \, d\mu_J$'dir ve $\mu$'nün $\pi_J$ altındaki görüntüsü $\mu_J$'dir. $S$ ayrılabilir olduğundan $S^{\mathbb{N}}$'nin Borel kümeleri $\mathcal{B}(S)^{\otimes \mathbb{N}}$'nin kümeleridir.
:::

::: solution exr:kext-brownian-grid
1. $j \le i$ için $L_{ij} = \sqrt{1/1000}$, öteki durumda $0$ olsun. O zaman $(L L^{\top})_{ij} = \min(i, j) / 1000 = \min(t_i, t_j)$'dir. Köşegeni pozitif olan Cholesky çarpanı biriciktir, dolayısıyla `Cholesky` fonksiyonunun döndürdüğü çarpan budur. Go testi `TestCholeskyMin` bunu kontrol eder.
2. Go testi `TestIncrementVariances` ortalama olarak $0.9998 \cdot 10^{-3}$, en küçük değer olarak $0.9137 \cdot 10^{-3}$ ve en büyük değer olarak $1.0951 \cdot 10^{-3}$ verir. Bunlar $1$ tohumuyla simüle edilmiş değerlerdir.
3. Varyansı $\sigma^2$ olan $2000$ normal değerin $s^2$ örneklem varyansı için $1999 \, s^2 / \sigma^2$'nin dağılımı $1999$ serbestlik dereceli ki-kare dağılımıdır. Dolayısıyla $s^2 / \sigma^2$'nin standart sapması $\sqrt{2 / 1999} \approx 0.0316$'dır. $1000$ değer arasında uç değerler, madde 2'deki değerler gibi, $1$'den yaklaşık üç standart sapma uzaktadır.
:::

::: solution exr:kext-lean-unique
Her iki ölçü de $\mu$'nün görüntülerinden oluşan ailenin projektif limitidir. Bir olasılığın görüntüleri sonlu ölçülerdir ve `IsProjectiveLimit.unique`, $\mu = \nu$ verir.

```lean
open MeasureTheory

example {ι : Type*} {α : ι → Type*} [∀ i, MeasurableSpace (α i)]
    (μ ν : Measure (∀ i, α i)) [IsProbabilityMeasure μ]
    (h : ∀ I : Finset ι, μ.map I.restrict = ν.map I.restrict) : μ = ν := by
  have hμ : IsProjectiveLimit μ (fun I => μ.map I.restrict) := fun I => rfl
  have hν : IsProjectiveLimit ν (fun I => μ.map I.restrict) := fun I => (h I).symm
  exact hμ.unique hν
```

Her görüntünün sonlu olduğunu söyleyen örnek (instance) `IsProbabilityMeasure μ`'den gelir, çünkü `Measure.map` sonlu ölçüleri korur.
:::
