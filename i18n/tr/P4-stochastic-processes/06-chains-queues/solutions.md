---
title: "Çözümler"
source: content/P4-stochastic-processes/06-chains-queues/solutions.md
source_hash: "0f27019f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctq-opening
1. İki temsilci. Uzun vadede bütün çağrılara hizmet verilir, dolayısıyla temsilcilerin sayısı ne olursa olsun her saatte $120$ dakikalık iş yapılır.
2. $\mu$ saatte $20$ olmak üzere $\operatorname{Exp}(2\mu)$; dolayısıyla ortalama $1.5$ dakikadır.
3. $k$'den $k - 1$'e geçiş hızı $\mu \min(k, 4)$ olur. Varış hızı aynı kalır.
:::

::: answer chk:ctq-construction
1. $P_t(x, x) = 1$ ve $y \ne x$ için $P_t(x, y) = 0$'dır.
2. Her $t > 0$ için. Sıçrama zincirinin bazı yolları için $R < \infty$'dur ve ortalamalarının toplamı sonlu olan bağımsız üstel sürelerin toplamı pozitif olasılıkla $t$'nin altındadır.
3. $1 - e^{-0.2} \approx 0.181$.
:::

::: answer chk:ctq-explosion
1. Birincisi patlar, çünkü $\sum n^{-3/2} < \infty$'dur. İkincisi patlamaz, çünkü $\sum 1/(5n + 7) = \infty$'dur.
2. Bir $0$ durumundan $1$ hızıyla yutucu bir duruma ve $1$ hızıyla, hızları $n^2$ olan saf doğum zincirinin $1$ durumuna gidin. O zaman $\mathbb{P}_0(\zeta < \infty) = \frac12$'dir.
3. Hayır; bu, @prop:ctq-nonexplosion önermesinin ikinci hâlinden çıkar.
:::

::: answer chk:ctq-kolmogorov
1. Elemanlar için $u_t(x, n)$ yazın. Geri: $\frac{d}{dt} u_t(1, n) = -u_t(1, n) + u_t(2, n)$. İleri: $\frac{d}{dt} u_t(1, n) = -n \, u_t(1, n) + (n - 1) u_t(1, n - 1)$.
2. Bu, $\sum_z P_t(x, z) \sum_y q(z, y) = 0$, dolayısıyla sabit $1$ satır toplamlarını verir. Patlamalı her zincir için bu yanlıştır, dolayısıyla orada toplamların yerinin değiştirilmesine izin yoktur.
:::

::: answer chk:ctq-invariant
1. $\pi = (\frac34, \frac14)$'tür, çünkü $\frac34 \cdot 1 = \frac14 \cdot 3$'tür. Ayrıca $m_1 = 1 + \frac13 = \frac43 = 1/(q(1) \pi(1))$'dir. Sıçrama zinciri iki durum arasında gidip gelir ve durağan dağılımı $(\frac12, \frac12)$'dir.
2. $\min(H_0, \zeta)$'nın ortalaması sonludur, ama bu, $\zeta$ sonlu olduğu için geçerlidir. Pozitif olasılıkla $H_0 = \infty$'dur.
:::

::: answer chk:ctq-ergodic
1. $1$'den başlayan sıçrama zinciri çift sayılı anlarda $1$'de, tek sayılı anlarda $2$'dedir, dolayısıyla dağılımı yakınsamaz. $X_t$'nin dağılımı $(\frac12, \frac12)$'ye yakınsar.
2. Pozitif kalıcılık kalıcılığı içerir ve kalıcı bir zincir patlamaz.
:::

::: answer chk:ctq-mmc
1. Burada $\rho = \frac12$'dir, dolayısıyla $1/\pi(0) = 1 + 1 + \frac12 \cdot 2 = 3$ ve $C(2, 1) = \frac{1}{2 \cdot \frac12} \cdot \frac13 = \frac13$'tür. İndirgeme bağıntısı $B_1 = \frac12$, $B_2 = \frac{1/2}{5/2} = \frac15$ ve $C = \frac{1/5}{1 - \frac12 \cdot \frac45} = \frac13$ verir.
2. Yük $\frac12$'dir. $B_4 = \frac{8/19}{4 + 8/19} = \frac{2}{21}$ ile $C(4, 2) = \frac{2/21}{1 - 19/42} = \frac{4}{23} \approx 0.174$ elde ederiz. Ortalama bekleme $\frac{4}{23} \cdot 1.5 \approx 0.26$ dakikadır.
:::

::: answer chk:ctq-networks
1. $\pi = (\frac13, \frac13, \frac13)$'tür. Ters hızlar $\hat q(2, 1) = \hat q(3, 2) = \hat q(1, 3) = 1$'dir.
2. $\rho = \frac34 < 1$'dir, dolayısıyla ayrılışlar hızı $3$ olan bir Poisson sürecidir ve olasılık $e^{-3} \approx 0.050$'dir.
3. Trafik denklemleri aynı kalır, dolayısıyla $\lambda_2 = 10$, $c_2 \mu_2$'ye eşittir. $\lambda_2 < c_2 \mu_2$ varsayımı bozulur ve $2$ istasyonundaki geometrik dağılım yoktur.
:::

## Alıştırmalar

::: solution exr:ctq-mm2-matrix
1. $0$ olmayan elemanları listeliyoruz. $Q$'da $0$ satırında, $0, 1$ durumlarında $-\lambda, \lambda$ vardır. $1$ satırında, $0, 1, 2$'de $\mu, -(\lambda + \mu), \lambda$ vardır. $k = 2, 3$ satırında, $k - 1, k, k + 1$'de $2\mu, -(\lambda + 2\mu), \lambda$ vardır. Sıçrama matrisinde $0$ satırında, $1$ durumunda $1$ vardır. $1$ satırında $0$'da $\frac{\mu}{\lambda + \mu}$, $2$'de $\frac{\lambda}{\lambda + \mu}$ vardır. $k = 2, 3$ satırında $k - 1$'de $\frac{2\mu}{\lambda + 2\mu}$, $k + 1$'de $\frac{\lambda}{\lambda + 2\mu}$ vardır.
2. $a = 2\rho$ ile @eq:ctq-mmc-law gereğince $k \ge 1$ için $\pi(k) = 2 \pi(0) \rho^k$'dir. Toplam $\pi(0) \big(1 + \frac{2\rho}{1 - \rho}\big) = \pi(0) \frac{1 + \rho}{1 - \rho}$'dur, dolayısıyla $\pi(0) = \frac{1 - \rho}{1 + \rho}$'dur.
:::

::: solution exr:ctq-mean-holding
1. Dakikada $q(k) = \frac23 + \frac13 \min(k, 3)$'tür. Dolayısıyla ortalama kalma süreleri $0$, $1$ ve $2$ durumlarında $1.5$, $1$ ve $0.75$ dakika, her $k \ge 3$ durumunda $0.6$ dakikadır.
2. Belleksizlik özelliği gereğince son dört dakikanın önemi yoktur. Ortalama süre $0.75$ dakikadır ve zincir $\frac{2/3}{4/3} = \frac12$ olasılıkla yukarı gider.
3. Her varış, saatte $40$ hızıyla, bir yukarı sıçramadır. Uzun vadede aşağı sıçramalar da o kadar sıktır, dolayısıyla saatte $80$ sıçrama vardır. Dakikada $\sum_k \pi(k) q(k) = \frac43$ toplamı bununla uyuşur.
:::

::: solution exr:ctq-yule-geometric
$z = e^{-t}$ ve $p_t(n) = z (1 - z)^{n-1}$ yazın; o zaman $\frac{dz}{dt} = -z$ ve $\frac{d}{dt} p_t(n) = z (1 - z)^{n-2} (nz - 1)$'dir. İleri denklem $-n p_t(n) + (n - 1) p_t(n - 1) = z (1 - z)^{n-2} \big( -n(1 - z) + n - 1 \big)$ ister; bu da aynıdır. $t = 0$'da $p_0(n) = \mathbf{1}\{n = 1\}$'dir. $p_t(n)$'ler negatif değildir, toplamları $1$'dir ve Yule süreci patlamaz. İleri denklemin $1$ satırı için @prop:ctq-uniqueness önermesindeki akıl yürütme, $p_t(n)$'nin bu olasılık olduğunu gösterir. Parametresi $z$ olan bir geometrik dağılımın ortalaması $1/z$'dir, dolayısıyla $\mathbb{E}[N_t] = e^t$'dir.
:::

::: solution exr:ctq-nonexplosion
1. $\zeta = \sum_n E_n / q(Y_{n-1}) \ge \frac1M \sum_n E_n$'dir. $E_n$'ler bağımsız ve aynı dağılımlıdır, ortalamaları $1$'dir; dolayısıyla $\frac1n \sum_{k \le n} E_k \to 1$'dir ve toplam hemen hemen kesin olarak sonsuzdur.
2. $n_1 < n_2 < \cdots$, $Y_{n-1} = x$ olan ve sayıları sonsuz olan zamanlar olsun. Bunlar yalnızca sıçrama zincirine bağlıdır, dolayısıyla $E_{n_1}, E_{n_2}, \ldots$ yine bağımsız ve aynı dağılımlıdır, dağılımları $\operatorname{Exp}(1)$'dir. Dolayısıyla $\zeta \ge \frac{1}{q(x)} \sum_i E_{n_i} = \infty$'dur. $q(x) = 0$ ise hemen $\zeta = \infty$'dur.
3. İntegral testi gereğince $\sum_n \frac{1}{n (\ln(n + 1))^\beta}$ ancak ve ancak $\beta > 1$ ise sonludur. Demek ki zincir ancak ve ancak $\beta > 1$ ise patlar.
:::

::: solution exr:ctq-uniformization
1. $Q = \begin{pmatrix} -2 & 2 \\ 1 & -1 \end{pmatrix}$ ve $K = \begin{pmatrix} \frac13 & \frac23 \\ \frac13 & \frac23 \end{pmatrix}$'tür. İki satır da $\pi = (\frac13, \frac23)$'tür, dolayısıyla $n \ge 1$ için $K^n = K$'dir. Demek ki $P_t = e^{-3t} I + (1 - e^{-3t}) K$'dir.
2. $d_t = P_t(1, 1) - P_t(2, 1)$ olsun. Geri denklem $\frac{d}{dt} P_t(1, 1) = -2 d_t$ ve $\frac{d}{dt} P_t(2, 1) = d_t$ verir, dolayısıyla $d_t = e^{-3t}$'dir. O zaman, 1. maddedeki gibi, $P_t(1, 1) = 1 - 2 \int_0^t e^{-3s} \, ds = \frac13 + \frac23 e^{-3t}$'dir.
:::

::: solution exr:ctq-mmc-loss
1. Bu, $\{0, \ldots, c\}$ üzerinde, $k < c$ için $\lambda_k = \lambda$ ve $\mu_k = k \mu$ olan bir doğum-ölüm zinciridir. Sonlu bir kümede patlama yoktur ve @prop:mkv-birth-death-stationary gereğince, $G_c = \sum_{j \le c} a^j / j!$ ile, $\pi(k) = \frac{a^k / k!}{G_c}$'dir. $a$ üzerinde bir koşul yoktur.
2. Bütün çağrılar bir Poisson süreci oluşturur, dolayısıyla uzun vadede $\lambda$ hızıyla gelir. @thm:ctq-ergodic gereğince kabul edilenler $\sum_{k < c} \pi(k) \lambda = (1 - \pi(c)) \lambda$ hızıyla gelir. Dolayısıyla yitirilen oran, @prop:ctq-erlang-c önermesinin ispatının 3. maddesi gereğince, $\pi(c) = b_c = B_c$'ye yakınsar.
3. $C(3, 2) = \frac49$'a karşı $B_3 = \frac{4}{19} \approx 0.211$'dir. Çekip giden arayanlar bir sıra oluşturmaz.
:::

::: solution exr:ctq-erlang-c
1. $B_1 = \frac{\rho}{1 + \rho}$'dur, dolayısıyla $C(1, \rho) = \frac{\rho/(1 + \rho)}{1 - \rho/(1 + \rho)} = \rho$'dur. İki sunucu ve $a = 2\rho$ için @exr:ctq-mm2-matrix $\pi(0) = \frac{1 - \rho}{1 + \rho}$ verir, dolayısıyla $C(2, 2\rho) = \frac{(2\rho)^2}{2(1 - \rho)} \cdot \frac{1 - \rho}{1 + \rho} = \frac{2\rho^2}{1 + \rho}$'dur.
2. Ayrı sıralarla bir arayan $\rho$ olasılıkla bekler ve $\frac{2\rho}{1 + \rho} < 1$'dir. Ortalama bekleme ayrı sıralarla $\frac{\rho}{\mu - \lambda}$, ortak bir sırayla $\frac{2\rho^2/(1 + \rho)}{2\mu - 2\lambda}$'dır. Oran $\frac{\rho}{1 + \rho} < \frac12$'dir.
:::

::: solution exr:ctq-series
$X^1$ ve $X^2$, iki istasyondaki sayılar olsun ve $D$ birincinin ayrılışlarını saysın. @thm:ctq-burke gereğince $D$, hızı $\lambda$ olan bir Poisson sürecidir ve $(D_s)_{s \le t}$, $X^1_t$'den bağımsızdır. $X^2_t$ sayısı, $X^2_0$'ın, $2$ istasyonundaki hizmetlerin ve $(D_s)_{s \le t}$'nin bir fonksiyonudur. İlk ikisi birinci kuyruğun bütününden bağımsızdır, dolayısıyla $X^2_t$, $X^1_t$'den bağımsızdır. İkinci kuyruğun, başlangıcından ve hizmetlerinden bağımsız Poisson varışları vardır, dolayısıyla durağan bir M/M/$c_2$ kuyruğudur.

Süreçler bağımsız değildir. $1$ istasyonundan her ayrılış, aynı anda $2$ istasyonuna bir varıştır.
:::

::: solution exr:ctq-explosion-drift
1. $q(x) > 0$ ise, @eq:ctq-drift-condition koşulunun $q(x)$'e bölünmüşü $\sum_y \Pi(x, y) V(y) \le \big(1 + \frac{c}{q(x)}\big) V(x) = \frac{q(x) + c}{q(x)} V(x)$ der. Dolayısıyla $V(Y_{n+1}) \frac{q(Y_n)}{q(Y_n) + c}$'nin, geçmiş verildiğindeki koşullu ortalaması en çok $V(Y_n)$'dir. $q(Y_n) = 0$ ise çarpan $0$'dır, $M_{n+1}$ de öyledir. $n - 1$'e kadarki, $n$ anında bilinen çarpımla çarpın.
2. $1 + u \le e^u$ gereğince $\prod_k \big(1 + \frac{c}{q(Y_k)}\big)^{-1} \ge e^{-cR} > 0$'dır. $M_n \ge 0$ üst martingali hemen hemen kesin olarak sonlu bir limite yakınsar (@prop:mconv-supermartingale), dolayısıyla hemen hemen her yol boyunca sınırlıdır. Demek ki $V(Y_n) \le e^{cR} M_n$ de sınırlıdır.
3. $\{R < \infty\}$ üzerinde sıçrama zincirinin hemen hemen her yolu, sonlu olan bir $\{V \le K\}$ kümesinde kalır. Orada $q$ sınırlıdır, dolayısıyla $R = \infty$'dur. Bu çelişki, hemen hemen kesin olarak $R = \infty$ olduğunu gösterir. @thm:ctq-explosion gereğince zincir patlamaz.
4. $V(k) = k + 1$ alın. O zaman, $\mu_0 = 0$ olmak üzere, $\sum_y q(k, y) V(y) = \lambda_k - \mu_k \le c V(k)$'dir.
:::

::: solution exr:ctq-explosion-law
1. $\zeta$, ortalamaları $n^{-2}$ ve varyansları $n^{-4}$ olan bağımsız $S_n \sim \operatorname{Exp}(n^2)$'lerin toplamıdır. Dolayısıyla $\mathbb{E}[\zeta] = \pi^2/6$ ve $\operatorname{Var}(\zeta) = \pi^4/90 \approx 1.082$'dir.
2. $e^{-s S_n}$'nin ortalaması $\frac{n^2}{n^2 + s}$'dir ve çarpım, bağımsızlık ve baskın yakınsaklıktan çıkar. $s = 1/t$ ile her $m$ için $\mathbb{P}(\zeta \le t) \le e \, \mathbb{E}[e^{-\zeta/t}] \le e \prod_{n \le m} \frac{n^2 t}{n^2 t + 1} \le e \, (m!)^2 \, t^m$'dir.
:::

::: solution exr:ctq-yule-limit
1. Bağımsız $n$ Yule süreci $1$'den başlayarak çalışsın. Toplamları $k$ iken, dağılımı $\operatorname{Exp}(1)$ olan bağımsız $k$ saatten ilki $\operatorname{Exp}(k)$ dağılımlı bir süre sonra çalar ve o zaman toplam $1$ artar. Demek ki toplam, $n$'den başlayan saf doğum zinciridir. @exr:ctq-yule-geometric gereğince $h$ anındaki ortalaması $n e^h$'dir. Markov özelliğiyle $\mathbb{E}[N_{(k+1)h} \mid \mathcal{F}_{kh}] = e^h N_{kh}$'dir, dolayısıyla $(M_k)$ bir martingaldir.
2. $M_k \ge 0$ martingali hemen hemen kesin yakınsar (@thm:mconv-doob). $h = 1/m$ için $kh$ zamanları tam sayıları içerir, dolayısıyla limit, tam sayılar boyunca alınan $W$ limitidir. $kh \le t \le (k + 1)h$ için monoton $N$, $e^{-h} M_k \le e^{-t} N_t \le e^h M_{k+1}$ verir. Dolayısıyla $e^{-t} N_t$'nin alt ve üst limitleri $[e^{-h} W, e^h W]$'dedir. Bu, bütün $h = 1/m$'ler için geçerlidir, dolayısıyla $e^{-t} N_t \to W$'dir.
3. $w \ge 0$ için, $n = \lfloor w e^t \rfloor$ ile, $\mathbb{P}(N_t > w e^t) = (1 - e^{-t})^{n}$'dir. Bu, $e^{-w}$'ye yakınsar. Dolayısıyla $e^{-t} N_t$ dağılımda $\operatorname{Exp}(1)$'e yakınsar ve $W$'nin dağılımı budur.
:::

::: solution exr:ctq-backward-many
1. @eq:ctq-row-sum gereğince $g_t(x) = 1 - \sum_y P_t(x, y)$'dir ve $\zeta > 0$ olduğundan $g_0 = 0$'dır. İlk sıçrama, @eq:ctq-first-jump eşitliğini $P_t(x, y)$ ve $P_{t-s}(z, y)$ yerine $g_t(x)$ ve $g_{t-s}(z)$ ile ve birinci terim olmadan verir. @lem:ctq-markov gereğince $1 - g_{t+h}(x) = \sum_z P_h(x, z) (1 - g_t(z))$'dir. @eq:ctq-continuity sınırlarının ispatındaki gibi $|g_{t+h}(x) - g_t(x)| \le 1 - e^{-q(x) h}$'dir, dolayısıyla $g$, $t$'ye göre süreklidir. Şimdi @thm:ctq-backward teoreminin ispatının Adım 2'si sözcüğü sözcüğüne uygulanır.
2. Denklem doğrusaldır ve yalnızca $x$'e etki eder. Dolayısıyla $g_t(x) \nu(y)$ onu $0$ başlangıcıyla, $u$ ise $I$ başlangıcıyla sağlar. Satır toplamları $1 - g_t(x) + g_t(x) = 1$'dir.
3. $Q$ patlamasız ise @prop:ctq-uniqueness yalnız bir çözüm verir. $Q$ patlamalı ise bir $x$ ve bir $t$ için $g_t(x) > 0$'dır, dolayısıyla $P$ ve $u$ iki çözümdür.
:::

::: solution exr:ctq-invariant
$\nu$ sıçrama zinciri için değişmez olsun. Teorem ve ispatı gereğince, kalıcı bir $X$ ancak ve ancak $\sum_k \nu(k)/q(k) < \infty$ ise pozitif kalıcıdır. Bütün maddelerde sıçrama zinciri kalıcıdır, dolayısıyla $X$ kalıcıdır ve patlamaz. Bu, 3. maddeyi yanıtlar.

1. $\nu(0) = \frac23 \nu(1)$ ve $\frac13 \nu(k) = \frac23 \nu(k + 1)$ dengesi, $\nu(0) = 1$ ile, $k \ge 1$ için $\nu(k) = 3 \cdot 2^{-k}$ verir. $q(k) = 2^{-k}$ için $\nu(k)/q(k)$'nin toplamı sonsuzdur, dolayısıyla $X$ sıfır kalıcıdır.
2. Şimdi $\nu(0) = 1$ ve $k \ge 1$ için $\nu(k) = 2$'dir. Toplam $1 + \sum_{k \ge 1} \frac{2}{(k + 1)^2} = 1 + 2 \big(\frac{\pi^2}{6} - 1\big) = \frac{\pi^2}{3} - 1$'dir, dolayısıyla $X$ pozitif kalıcıdır. $\nu(0) = 1$ olduğundan $\nu = \mu_0$'dır ve @eq:ctq-occupation gereğince toplam $m_0 = \frac{\pi^2}{3} - 1 \approx 2.290$'dır.
:::

::: solution exr:ctq-burke
1. $(0, h]$'deki bir ayrılış, bir varış ve sonra bir hizmetin bitmesini gerektirir. Dolayısıyla dağılımları $\operatorname{Exp}(\lambda)$ ve $\operatorname{Exp}(\mu)$ olan bağımsız iki değişkenin toplamı en çok $h$'dir ve her ikisi de en çok $h$'dir. Olasılık en çok $\lambda h \cdot \mu h$'dir. Hızı $\lambda$ olan bir Poisson süreci için bu olasılık $1 - e^{-\lambda h}$'dir; bu, $\lambda h$'ye yakındır ve küçük $h$'ler için daha büyüktür. Kuyruk durağan dağılımıyla başlamaz.
2. 1\. madde gereğince sol taraf en çok $\lambda \mu h^2$'dir. @thm:ctq-burke gereğince sağ taraf $1 - e^{-\lambda h}$'dir ve bu, küçük $h$'ler için daha büyüktür.
:::

::: solution exr:ctq-feller
1. $\zeta_1$'den sonra $\zeta_{k+1} - \zeta_k$ boşlukları bağımsız ve aynı dağılımlıdır; dağılımları, $1$'den başlayarak patlama zamanının dağılımıdır. Ortalamaları $\pi^2/6 > 0$'dır, dolayısıyla güçlü yasa (@prop:slaw-iid-truncation) gereğince $\zeta_k \to \infty$'dur. Demek ki $\tilde X_t$ her $t$ için bir durumdur.
2. Yeniden başlatma yeni saatler kullanır ve saatlerin belleği yoktur, dolayısıyla $\tilde X$ bir Markov sürecidir ve $\tilde P_{s+t} = \tilde P_s \tilde P_t$'dir. İlk sıçramasından sonra $\tilde X$ yeni durumdan yeniden başlar. Dolayısıyla $\tilde P$, @eq:ctq-first-jump eşitliğini sağlar ve @eq:ctq-continuity içindeki gibi $t$'ye göre süreklidir. @thm:ctq-backward teoreminin ispatının Adım 2'si o zaman geri denklemi verir. $\tilde P_t$'nin satır toplamları $1$'dir, $P_t$'ninkiler ise $t > 0$ için $\mathbb{P}_x(\zeta > t) < 1$'dir.
3. Hiçbir durumdan $1$'e pozitif bir hız yoktur. Dolayısıyla $(1, 1)$ elemanı için ileri denklem $\frac{d}{dt} \tilde P_t(1, 1) = -\tilde P_t(1, 1)$ olurdu ve çözümü $e^{-t} = P_t(1, 1)$'dir. Ama $\tilde P_t(1, 1)$ daha büyüktür, çünkü zincir $t$'den önce patlayıp $t$'de yeniden $1$'de olabilir. Denklem, sonsuzdan geri gelen akışı kaçırır.
:::

::: solution exr:ctq-jackson
1. @eq:ctq-kelly denklemi, $\hat q$'nun @def:ctq-reversal tanımındaki ters Q-matrisi olduğunu söyler. $\hat q$, $\hat \alpha$ ve $\hat r$ ile @eq:ctq-jackson-rates biçimindedir. $\lambda_i > 0$ olduğundan, $\alpha_{j_1} > 0$ olan ve yönlendirme olasılıkları pozitif olan bir $j_1, \ldots, j_m = i$ yolu vardır. Ters ağda bir müşteri bu yolu $i$'den geriye $j_1$'e kadar izleyebilir ve $\hat r_{j_1 0} = \alpha_{j_1}/\lambda_{j_1} > 0$ olduğundan orada ayrılabilir. Demek ki bu ağ açıktır.
2. Her durumda ters ağın $i$ istasyonuna dışarıdan gelen varışların hızı $\hat \alpha_i = \lambda_i r_{i0}$'dır. @lem:ctq-arrivals içindeki gibi, her $i$ için bir saat, bu varışların $\hat X_0$'dan bağımsız olan bağımsız Poisson süreçleri oluşturduğunu gösterir. İlk ağdan $s$ anında $i$'den ayrılan bir müşteri, ters ağda $T - s$ anında $i$'ye dışarıdan bir varıştır. Şimdi @thm:ctq-burke için yapıldığı gibi akıl yürütün.
3. Trafik denklemlerinin çözümü $\gamma (40, 10, 8)$'dir. Bir temsilcinin yükleri $\frac23 \gamma$, $\frac23 \gamma$ ve $\frac12 \gamma$'dır, dolayısıyla koşul $0 < \gamma < \frac32$'dir. $1$ ve $2$ istasyonları sınırlarına aynı anda ulaşır.
:::

::: solution exr:ctq-agents
1. Sunulan yük $a = 100 \cdot \frac{3}{60} = 5$'tir. `ErlangC` fonksiyonu $C(6, 5) \approx 0.5875$, $C(7, 5) \approx 0.3241$ ve $C(8, 5) \approx 0.1673$ verir. Demek ki sekiz temsilci yeter.
2. `CallCentre` fonksiyonu her hattı, yaklaşık bir milyon çağrıyla, $2 \cdot 10^5$ ortalama hizmet süresi boyunca çalıştırdı. Bekleyen arayanların oranı $c = 8$ ve $8$ tohumu için $0.1663$, $c = 7$ ve $7$ tohumu için $0.3241$ oldu.
:::

::: solution exr:ctq-lean-semigroup
$sQ$ ve $tQ$ matrisleri aynı matrisin katlarıdır, dolayısıyla değişmelidir.

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

example {n : Type*} [Fintype n] [DecidableEq n] (Q : Matrix n n ℝ) (s t : ℝ) :
    NormedSpace.exp ((s + t) • Q) = NormedSpace.exp (s • Q) * NormedSpace.exp (t • Q) := by
  rw [add_smul]
  exact Matrix.exp_add_of_commute _ _ (((Commute.refl Q).smul_left s).smul_right t)
```
:::
