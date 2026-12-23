---
title: "Sürekli zamanda ergodik teorem"
source: content/P4-stochastic-processes/06-chains-queues/06-ctq-ergodic.md
source_hash: "e8b63c1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, M/M/1 kuyruğunun durağan dağılımını uzun bir simülasyondaki zaman oranları olarak gördü ve ispatı bu kitaba bıraktı. Aşağıdaki teorem bunu bütün pozitif kalıcı zincirler için, her sıçrama türünün sıklığıyla birlikte verir.

$x \ne y$ olan $(x, y)$ çiftlerinden oluşan bir $A$ kümesi için $N_T(A)$, $T$'ye kadar olan ve bir $x$'ten bir $y$'ye $(x, y) \in A$ ile giden sıçramaların sayısı olsun. $d_{TV}$ [[total-variation-distance|toplam varyasyon uzaklığı]] olsun.

::: theorem thm:ctq-ergodic (Sürekli zamanda ergodik teorem) {lean="none: the proof rests on the ergodic theorem for Markov chains, which is not in Lean yet"}
$Q$ indirgenemez olsun ve zincir, durağan dağılımı $\pi$ olmak üzere, pozitif kalıcı olsun. O zaman her $\mu$ başlangıç dağılımı için şunlar geçerlidir.

1. $\sum_x \pi(x) |f(x)| < \infty$ ise $T \to \infty$ iken hemen hemen kesin olarak $\frac1T \int_0^T f(X_s) \, ds \to \sum_x \pi(x) f(x)$'tir. Özel olarak $x$'te geçirilen zamanın oranı $\pi(x)$'e yakınsar.
2. $r(A) = \sum_{(x, y) \in A} \pi(x) q(x, y) < \infty$ ise hemen hemen kesin olarak $N_T(A) / T \to r(A)$'dır.
3. $t \to \infty$ iken $d_{TV}(\mu P_t, \pi) \to 0$'dır. Özel olarak bütün $x, y$'ler için $P_t(x, y) \to \pi(y)$'dir.
:::

::: proof
Bir $z$ durumunu sabitleyin ve $H^0 < H^1 < H^2 < \cdots$, zincirin $z$'ye girdiği ardışık zamanlar olsun; $X_0 = z$ ise $H^0 = 0$'dır. Sıçrama zinciri indirgenemez ve kalıcıdır, dolayısıyla hemen hemen kesin olarak $z$'ye ulaşır (@prop:cmc-recurrent-closed) ve zincir patlamaz. Dolayısıyla bütün $H^k$'ler sonludur. Sıçrama zamanlarındaki yeniden başlatma gereğince, $k \ge 1$ için yolun $H^{k-1}$ ile $H^k$ arasındaki parçaları bağımsız ve aynı dağılımlıdır; dağılımları, $z$'den $H_z$'ye kadarki yolun dağılımıdır. $H^0$'a kadarki ilk parça sonludur ve aşağıdaki hiçbir limiti değiştirmez. Ortalaması sonlu olan bağımsız ve aynı dağılımlı değişkenler için güçlü yasa (@prop:slaw-iid-truncation) $H^k / k \to m_z$ verir.

(1) $f \ge 0$ almak yeter. $f(X_s)$'nin tek bir parça üzerindeki integralinin ortalaması, @eq:ctq-occupation ve $\lambda_z = m_z \pi$ gereğince, $\sum_x \lambda_z(x) f(x) = m_z \sum_x \pi(x) f(x)$'tir. Güçlü yasa gereğince $H^k$'ye kadarki integralin $k$'ye oranı bu ortalamaya yakınsar. $H^k \le T < H^{k+1}$ için $T$'ye kadarki integral, $H^k$'ye ve $H^{k+1}$'e kadarki integrallerin arasındadır ve $H^{k+1}/H^k \to 1$'dir. Dolayısıyla oranın limiti $m_z \sum_x \pi(x) f(x) / m_z$'dir.

(2) Tek bir parçada sıçrama zinciri $x$'i ortalama $\mu_z(x)$ kez ziyaret eder ve her seferinde $\Pi(x, y)$ olasılıkla $y$'ye gider. Dolayısıyla $A$ türündeki sıçramaların ortalama sayısı $\sum_{(x, y) \in A} \mu_z(x) \Pi(x, y)$'dir. Şimdi $\mu_z(x) = q(x) \lambda_z(x) = m_z \pi(x) q(x)$'tir, dolayısıyla bu ortalama $m_z r(A)$'dır. (1)'deki gibi bitirin.

(3) Zinciri yalnızca $0, 1, 2, \ldots$ anlarında ele alın. Bu, matrisi $P_1$ olan ayrık zamanlı bir zincirdir; patlama olmadığından $P_1$ stokastiktir. @prop:ctq-recurrence gereğince $P_1$'in bütün elemanları pozitiftir. Dolayısıyla $P_1$ indirgenemezdir ve $P_1(x, x) > 0$ olduğundan aperiyodiktir. $\pi$ dağılımı $P_1$ için durağandır, dolayısıyla $P_1$ pozitif kalıcıdır (@thm:cmc-positive-recurrence). @thm:cmc-convergence gereğince $d_{TV}(\mu P_1^n, \pi) \to 0$'dır. $0 \le s < 1$ olmak üzere $t = n + s$ için $\mu P_t = \mu P_1^n P_s$ ve $\pi = \pi P_s$'dir. $P_s \ge 0$ matrisinin satır toplamları $1$'dir, dolayısıyla $\sum_x |\mu P_1^n(x) - \pi(x)|$ toplamını artırmaz ve $d_{TV}(\mu P_t, \pi) \le d_{TV}(\mu P_1^n, \pi)$'dir.
:::

Ayrık zamanda yakınsama [[aperiodic-chain|aperiyodiklik]] gerektirir. Burada kalma süreleri rastgeledir, dolayısıyla her $h > 0$ için $P_h(x, x) \ge e^{-q(x) h} > 0$'dır ve hiçbir periyot ayakta kalmaz (@fig:ctq-ergodic). Sıçrama zincirinin yine de bir periyodu olabilir. Bir doğum-ölüm zinciri için sıçrama zinciri çift sayılı ve tek sayılı durumlar arasında gidip gelir, dolayısıyla sabit tutulan bir başlangıçtan $Y_n$'nin dağılımı yakınsamaz.

::: figure fig:ctq-ergodic {fig=p4-ctq-ergodic width=1.0}
Destek hattının simüle edilmiş tek bir yolunun, dakika cinsinden $T$ anına kadar, $0$, $1$, $3$ ve $4$ arayanla geçirdiği zamanın oranları, numpy tohumu $1$ ile. Kesikli çizgiler $\frac19$, $\frac29$, $\frac{4}{27}$ ve $\frac{8}{81}$ durağan olasılıklarıdır.
:::

2\. madde gereğince @eq:ctq-balance denge denklemi, $y$'ye sıçramaların $y$'den çıkan sıçramalar kadar sık olduğunu söyler. 2. madde, gelen bir müşterinin hangi durumları gördüğünü de söyler.

::: example ex:ctq-arrivals-see (Gelen bir müşterinin gördüğü)
Yeni müşteriler her durumda $\lambda$ hızıyla gelsin; yani bir varış, hızı $\lambda$ olan bir $x \to x + 1$ sıçramasıdır. 2. madde gereğince varışlar $\sum_x \pi(x) \lambda = \lambda$ hızıyla gelir ve sistemi $x$'te bulanlar $\pi(x) \lambda$ hızıyla gelir. Demek ki sistemde başka $x$ kişi bulan müşterilerin oranı $\pi(x)$'e, yani $x$'te geçirilen zamanın oranına yakınsar. Varış hızı duruma bağlıysa iki oran farklıdır. Örneğin müşteriler kuyruk doluyken çekip giderse, katılan hiçbir müşteri kuyruğu dolu bulmaz.
:::

::: check chk:ctq-ergodic
1. $\{1, 2\}$ üzerindeki zincirin hızları $q(1, 2) = q(2, 1) = 1$'dir. $1$'den başlayan sıçrama zincirinin dağılımı yakınsar mı? $X_t$'nin dağılımı yakınsar mı?
2. Teorem, patlamanın olmamasını neden bir varsayım olarak saymaz?
:::
