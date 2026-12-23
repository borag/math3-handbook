---
title: "Kalıcılık ve değişmez dağılımlar"
source: content/P4-stochastic-processes/06-chains-queues/05-ctq-invariant.md
source_hash: "79eeae55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zincirin bir duruma geri gelip gelmediğine sıçrama zinciri karar verir. Bir durağan dağılım ise saatlere de bağlıdır. Bu kısımda $Q$ indirgenemezdir; bu, $\Pi$'nin indirgenemez olması demektir. $S$'nin en az iki durumu varsa bütün $x$'ler için $q(x) > 0$'dır. Bunu varsayıyoruz, çünkü tek durumlu bir zincir hiç hareket etmez.

## Kalıcılık {#sec:ctq-recurrence}

Bir $x$ durumu, $\mathbb{P}_x$ altında $\{t : X_t = x\}$ zamanlar kümesi hemen hemen kesin olarak sınırsızsa minimal zincir için kalıcı, bu küme hemen hemen kesin olarak sınırlıysa geçicidir.

::: proposition prop:ctq-recurrence (Sıçrama zinciriyle kalıcılık) {lean="none: the proof rests on recurrence theory for chains and on the Markov property of the minimal chain, which are not in Lean yet"}
Her durum ya kalıcı ya geçicidir ve türü, minimal zincir ve sıçrama zinciri için aynıdır. Bütün durumlar aynı türdendir. Bütün $x$'ler için
$$ \int_0^\infty P_t(x, x) \, dt = \frac{1}{q(x)} \sum_{n=0}^{\infty} \Pi^n(x, x) , $$ {#eq:ctq-green}
ve $x$ ancak ve ancak bu değer sonsuz ise kalıcıdır. Kalıcı bir zincir patlamaz. Ayrıca bütün $x, y \in S$ ve bütün $t > 0$ için $P_t(x, y) > 0$'dır.
:::

::: proof
$x$ sıçrama zinciri için kalıcı olsun. @prop:ctq-nonexplosion gereğince $x$'ten başlayan zincir patlamaz, dolayısıyla $J_n \to \infty$'dur. Sıçrama zinciri sonsuz sayıda $n$'de $x$'tedir, dolayısıyla $X$ istenildiği kadar büyük zamanlarda $x$'tedir. $x$ sıçrama zinciri için geçici olsun. O zaman yalnızca sonlu sayıda $n$ için $Y_n = x$'tir. Son ziyaret sonlu bir sıçrama zamanında biter, dolayısıyla zamanlar kümesi sınırlıdır. Sıçrama zinciri indirgenemezdir, dolayısıyla bütün durumları aynı türdendir (@prop:markov-recurrence-class). @eq:ctq-green eşitliğinin sol tarafı $x$'te geçirilen toplam sürenin ortalamasıdır. Sıçrama zincirinin $x$'e her ziyareti, ortalaması $1/q(x)$ olan bir kalma süresi ekler; bu da sağ tarafı verir. @thm:recurrence-criterion gereğince toplam ancak ve ancak $x$ kalıcı ise sonsuzdur. Son olarak $x = y_0, y_1, \ldots, y_n = y$ hızları pozitif olan bir yol olsun. O zaman @eq:ctq-path-weight her $t > 0$ için pozitiftir ve $P_t(x, y)$ en az bu sayıdır.
:::

## Ortalama dönüş zamanları {#sec:ctq-return}

$H_x = \inf \{t \ge J_1 : X_t = x\}$, $x$'e ilk dönüşün zamanı olsun; dönüş yoksa $H_x = \infty$'dur. $m_x = \mathbb{E}_x[H_x]$ olsun. Kalıcı bir durum, $m_x < \infty$ ise pozitif kalıcı, $m_x = \infty$ ise sıfır kalıcıdır. Burada $m_x$ kalma sürelerini içerir.

Bir $\pi$ dağılımı için $\pi Q = 0$ denklemi, her $y$ için $y$'ye giren akışın çıkan akışa eşit olması demektir:
$$ \sum_{x \ne y} \pi(x) q(x, y) = \pi(y) q(y) . $$ {#eq:ctq-balance}
$\nu(x) = \pi(x) q(x)$ cinsinden bu, $\nu \Pi = \nu$'dür. Demek ki $\pi Q = 0$ ancak ve ancak $\nu$ sıçrama zincirinin bir değişmez ölçüsü ise geçerlidir. $\nu$ ölçüsü sıçramaları sayar, $\pi$ ise her ziyareti ortalama uzunluğu olan $1/q(x)$ ile ağırlıklandırır.

::: theorem thm:ctq-invariant (Değişmez dağılımlar ve pozitif kalıcılık) {lean="none: the proof rests on the Markov property of the minimal chain, which is not in Lean yet"}
$Q$ indirgenemez ve patlamasız olsun. Aşağıdakiler denktir.

1. En az bir durum pozitif kalıcıdır.
2. Her durum pozitif kalıcıdır.
3. $S$ üzerinde $\pi Q = 0$ olan bir $\pi$ dağılımı vardır.

Bu hâlde $\pi$ biriciktir, bütün $t \ge 0$ için $\pi P_t = \pi$'dir ve
$$ \pi(x) = \frac{1}{q(x) \, m_x} \quad \text{her bir durum için: } x \in S . $$ {#eq:ctq-kac}
:::

::: proof
$x \in S$ için $\mu_x(y)$, sıçrama zincirinin $x$'e ilk dönüşünden önce $y$'ye yaptığı ziyaretlerin ortalama sayısı olsun; burada $0$ anı sayılır (@eq:cmc-excursion-measure). Sıçrama zinciri verildiğinde, $y$'ye her ziyaret ortalama $1/q(y)$ süresi kadar sürer. Dolayısıyla
$$ \lambda_x(y) = \mu_x(y) / q(y) , \qquad \sum_y \lambda_x(y) = \mathbb{E}_x[\min(H_x, \zeta)] , $$ {#eq:ctq-occupation}
burada $\lambda_x(y)$, $x$'ten başlayan zincirin $\min(H_x, \zeta)$'dan önce $y$'de geçirdiği ortalama süredir.

(1, 3'ü gerektirir.) $x$ pozitif kalıcı olsun. O zaman sıçrama zinciri kalıcıdır ve @thm:cmc-invariant-measure gereğince $\mu_x$, $\mu_x(x) = 1$ olan bir değişmez ölçüdür. Dolayısıyla $\lambda_x Q = 0$'dır. $\lambda_x$'in toplam kütlesi $m_x < \infty$'dur. Demek ki $\pi = \lambda_x / m_x$, $\pi Q = 0$ ve $\pi(x) = 1/(q(x) m_x)$ olan bir dağılımdır.

(3, 2'yi gerektirir; teklik.) $\pi$, $\pi Q = 0$ olan bir dağılım ve $\nu(y) = \pi(y) q(y)$ olsun; o zaman $\nu \Pi = \nu$'dür. $\nu(x) > 0$ ve $\Pi(x, y) > 0$ ise $\nu(y) > 0$'dır. $\Pi$ indirgenemez olduğundan her yerde $\nu > 0$'dır. $x$'i sabitleyin ve $\tau$, sıçrama zincirinin $x$'e ilk dönüş zamanı olsun. Her $n \ge 1$ ve $y \ne x$ için şunu iddia ediyoruz:
$$ \nu(y) \ge \nu(x) \sum_{k=1}^{n} \mathbb{P}_x(Y_k = y, k < \tau) . $$
$n = 1$ için bu, $\nu(y) \ge \nu(x) \Pi(x, y)$'dir. $n$ için geçerliyse, onu $\nu(y) = \nu(x) \Pi(x, y) + \sum_{z \ne x} \nu(z) \Pi(z, y)$'de yerine koyun; $n + 1$ için iddia Markov özelliğinden çıkar. Dolayısıyla $\nu \ge \nu(x) \mu_x$'tir. $q(y)$'ye bölün ve $y$ üzerinden toplayın: $\mathbb{E}_x[\min(H_x, \zeta)] \le \frac{1}{\nu(x)} \sum_y \pi(y) = \frac{1}{\pi(x) q(x)} < \infty$. Demek ki hemen hemen kesin olarak $\min(H_x, \zeta) < \infty$'dur. Burada $Q$'nun patlamasız olduğunu kullanıyoruz: $\zeta = \infty$'dur, dolayısıyla hemen hemen kesin olarak $H_x < \infty$ ve $m_x < \infty$'dur. O hâlde $x$ pozitif kalıcıdır. Sıçrama zinciri kalıcıdır, dolayısıyla @thm:cmc-invariant-measure gereğince $\nu = \nu(x) \mu_x$'tir. O zaman $\pi$, $\lambda_x$'in bir katıdır ve bir dağılım olarak $\lambda_x / m_x$'tir. Bu, tekliği ve @eq:ctq-kac eşitliğini ispatlar. 2'nin 1'i gerektirdiği açıktır.

($\pi P_t = \pi$.) $x$'i sabitleyin ve $H = H_x$ yazın. $\{s < H\}$ olayı $\mathcal{F}_s$'dedir, dolayısıyla @lem:ctq-markov gereğince
$$ (\lambda_x P_t)(y) = \int_0^\infty \mathbb{P}_x(s < H, X_{s+t} = y) \, ds = \mathbb{E}_x \int_t^{H + t} \mathbf{1}\{X_s = y\} \, ds . $$
Bunu $0$'dan $H$'ye kadar olan, ortalaması $\lambda_x(y)$ olan integralle karşılaştırın. $0$'dan $t$'ye kadar olan parçayı yitirir, $H$'den $H + t$'ye kadar olan parçayı kazanırız. $H$'den sonra zincir $x$'ten yeniden başlar, dolayısıyla iki parçanın ortalaması aynıdır ve sonludur. Demek ki $\lambda_x P_t = \lambda_x$'tir.
:::

Bütün $t$'ler için $\pi P_t = \pi$ olan bir $\pi$ dağılımı bir [[stationary-distribution|durağan dağılımdır]]: $X_0 \sim \pi$ olan bir zincirin her andaki dağılımı $\pi$'dir. Kısım 6.7'nin bulduğu $\pi(0) = \frac19$ ile, destek hattı için @eq:ctq-kac $m_0 = 9 / \lambda = 13.5$ dakika verir. Demek ki hat ortalama her $13.5$ dakikada bir boşalır.

İspat, patlamanın olmadığını yalnızca 3'ten 2'ye geçişte kullanır. Orada bu gereklidir.

::: example ex:ctq-false-law (Patlayan bir zincir için πQ = 0 olan bir dağılım)
$S = \{0, 1, 2, \ldots\}$ olsun; doğum hızları $k \ge 0$ için $\lambda_k = 2 \cdot 4^k$, ölüm hızları $k \ge 1$ için $\mu_k = 4^k$ olsun. $\pi(k) = 2^{-(k+1)}$ dağılımı $\pi(k) \lambda_k = 2^k = \pi(k+1) \mu_{k+1}$ eşitliğini sağlar. Dolayısıyla $\pi Q = 0$'dır (@prop:mkv-birth-death-stationary). Ama sıçrama zinciri her $k \ge 1$'den $\frac23$ olasılıkla yukarı gider. Ortalama adımı $\frac13$ olan bir rastgele yürüyüşün yukarısında kalır, dolayısıyla güçlü yasa gereğince bütün büyük $n$'ler için $Y_n \ge n/4$'tür. O hâlde sıçrama zinciri geçicidir ve $q(k) \ge 4^k$ olduğundan $R = \sum_n 1/q(Y_n) < \infty$'dur. Zincir hemen hemen kesin olarak patlar ve hiçbir durum kalıcı değildir.

$\pi$ dağılımı durağan değildir. $\pi P_t$'nin toplamı $\mathbb{P}_\pi(\zeta > t)$'dir ve bu, $t \to \infty$ iken $0$'a yakınsar.
:::

::: pitfall pit:ctq-invariant (πQ = 0'ı çözün, sonra patlamayı kontrol edin)
$\pi Q = 0$'ın normalleştirilmiş bir çözümü, patlama dışlanana kadar uzun vade hakkında hiçbir şey ispatlamaz. Sınırlı hızlar ya da kalıcı bir sıçrama zinciri yeter. Her $K$ için $\{V \le K\}$ sonluysa @eq:ctq-drift-condition koşulu da yeter.
:::

::: check chk:ctq-invariant
1. İki durumlu bir zincirin hızları $q(1, 2) = 1$ ve $q(2, 1) = 3$'tür. $\pi$'yi, $m_1$'i ve sıçrama zincirinin durağan dağılımını bulun.
2. @ex:ctq-false-law örneğinde, 3'ün 2'yi gerektirdiğinin ispatı nerede bozulur?
:::
