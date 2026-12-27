---
title: "Güçlü durağanlık zamanları"
source: content/P4-stochastic-processes/04-mixing-first-look/04-mixt-sst.md
source_hash: "406cc371"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:mixt-hypercube içindeki $\tau$ anında durumun her biti hilesiz bir bitle değiştirilmiştir. Demek ki durum, başlangıç ne olursa olsun ve $\tau$'nun değeri ne olursa olsun, düzgün dağılıma yalnızca yakın değildir, tam olarak düzgün dağılımlıdır. Böyle bir zaman bir bağlaşımdan bile iyidir.

$(X_t)$ yolunun göstermediği rastgele seçimleri kullanmak için zincirin bir $(\mathcal{F}_t)$ [[filtration|filtrasyonu]] ile birlikte yaşamasına izin veririz. $X_t$, $\mathcal{F}_t$'ye göre ölçülebilir ise ve şu sağlanıyorsa $(X_t)$ süreci $(\mathcal{F}_t)$'ye göre bir zincirdir:
$$ \mathbb{P}(X_{t + 1} = y \mid \mathcal{F}_t) = P(X_t, y) \quad \text{hemen hemen kesin olarak, şu değerlerin hepsi için: } t \text{ ve } y . $$ {#eq:mixt-filtration}
Hiperküp üzerinde $\mathcal{F}_t$, ilk $t$ adımın koordinatlarını ve bitlerini içerir.

::: definition def:mixt-sst (Güçlü durağanlık zamanı)
$(X_t)$, $x$ başlangıcından, $(\mathcal{F}_t)$'ye göre bir zincir olsun. $(\mathcal{F}_t)$ için bir $\tau$ [[stopping-time|durma zamanı]], $\mathbb{P}_x(\tau < \infty) = 1$ ise ve şu sağlanıyorsa bir **güçlü durağanlık zamanı**dır (strong stationary time):
$$ \mathbb{P}_x(\tau = t, \, X_t = y) = \mathbb{P}_x(\tau = t) \, \pi(y) \qquad \text{şu değerlerin hepsi için: } t \ge 0 \text{ ve } y \in S . $$ {#eq:mixt-sst}
:::

::: lean def:mixt-sst
:::

Koşul iki şey söyler: $X_\tau$ durumunun dağılımı $\pi$'dir ve bu durum $\tau$'dan bağımsızdır. İkisi de gereklidir. Sınır, bağlaşımlar için olandan daha güçlü bir biçimde, yeni bir uzaklıkla gelir.

::: definition def:mixt-separation (Ayrılma uzaklığı)
Zincirin $t$ anındaki **ayrılma uzaklığı** (separation distance) şudur:
$$ s(t) = \max_{x, y \in S} \Big( 1 - \frac{P^t(x, y)}{\pi(y)} \Big) . $$
:::

::: lean def:mixt-separation
:::

Demek ki $s(t) \le \varepsilon$, bütün $x$ ve $y$ için $P^t(x, y) \ge (1 - \varepsilon) \pi(y)$ olması demektir. Hiçbir durumun olasılığı kendi payından çok daha az değildir. Ayrılma, toplam varyasyondan daha sert bir ölçüdür: bir duruma $t$ adımda ulaşılamıyorsa, $d(t)$ küçük olabildiği hâlde, $s(t) = 1$'dir.

::: theorem thm:mixt-sst-bound (Güçlü durağanlık zamanı sınırı) {lean="none: this library has not stated the bound by strong stationary times yet"}
Her $x$ başlangıcı için bir $\tau_x$ güçlü durağanlık zamanı olduğunu varsayın. O zaman her $t \ge 0$ için
$$ d(t) \le s(t) \le \max_{x \in S} \mathbb{P}_x(\tau_x > t) . $$
:::

::: proof
*İkinci eşitsizlik.* $\tau = \tau_x$ olsun. Önce durumun $\tau$'dan sonra durağan kaldığını, yani $r \le t$ için şunu gösteririz:
$$ \mathbb{P}_x(\tau = r, \, X_t = y) = \mathbb{P}_x(\tau = r) \, \pi(y) . $$ {#eq:mixt-after-tau}
$\{\tau = r, X_r = z\}$ olayı $\mathcal{F}_r$'dedir. Demek ki $t - r$ kez kullanılan @eq:mixt-filtration gereğince sol taraf $\sum_z \mathbb{P}_x(\tau = r, X_r = z) P^{t - r}(z, y)$'dir. @eq:mixt-sst gereğince bu, $\mathbb{P}_x(\tau = r) \sum_z \pi(z) P^{t - r}(z, y) = \mathbb{P}_x(\tau = r) \, \pi(y)$'ye eşittir. @eq:mixt-after-tau eşitliğini $r \le t$ üzerinden toplayın:
$$ P^t(x, y) \ge \mathbb{P}_x(\tau \le t, \, X_t = y) = \mathbb{P}_x(\tau \le t) \, \pi(y) . $$ {#eq:mixt-sst-lower}
$\pi(y)$'ye bölün. O zaman $1 - P^t(x, y)/\pi(y) \le \mathbb{P}_x(\tau > t)$'dir.

*Birinci eşitsizlik.* @eq:mixt-tv gereğince
$$ d_{TV}(P^t(x, \cdot), \pi) = \sum_y \pi(y) \Big( 1 - \frac{P^t(x, y)}{\pi(y)} \Big)^+ \le s(t) , $$
çünkü $s(t) \ge 0$'dır: $P^t(x, y)$ ve $\pi(y)$ sayılarının $y$ üzerinden toplamı aynıdır, dolayısıyla bir oran en çok 1'dir.
:::

::: example ex:mixt-cube-sst (Yeniden hiperküp)
$\tau$, $\{0, 1\}^n$ üzerindeki tembel yürüyüşün bütün koordinatlarının seçilmiş olduğu an olsun. Koordinatların bütün seçimleri verildiğinde $\tau$ belirlidir ve $n$ yere son konan bitler bağımsız ve hilesizdir. Demek ki $\tau$ verildiğinde, $\tau$'daki durum düzgün dağılımlıdır. Bu, @eq:mixt-sst koşuludur ve @thm:mixt-sst-bound, $s(t) \le n(1 - \frac1n)^t$ verir. @prop:mixt-hypercube önermesinin sınırı ayrılma uzaklığı için de geçerlidir.
:::

::: pitfall pit:mixt-hitting-top (Düzgün dağılımlı bir durum yetmez)
Döngü üzerinde $U$, $0$ anında çekilen, yürüyüşten bağımsız ve düzgün dağılımlı bir durum olsun ve $\tau$, $X_\tau = U$ olan ilk an olsun. O zaman $X_\tau = U$ düzgün dağılımlıdır. Ama $\tau$ bir güçlü durağanlık zamanı değildir: $\tau = 0$ verildiğinde durum başlangıçtır. Genel olarak @eq:mixt-sst koşulu $\tau$'nun her değeri için kontrol edilmelidir.
:::

## Üstten rastgele yere

$n$ kartlık bir destenin en üstteki kartını alın ve onu, en üst de içinde olmak üzere, $n$ yerden düzgün olarak seçilen birine geri koyun. Bu üstten rastgele yere karma, $n!$ sıra üzerinde bir zincirdir. Her sıraya ulaşılabilir ve her sıra $\frac1n$ olasılıkla olduğu gibi kalır, dolayısıyla zincir indirgenemez ve aperiyodiktir. Matrisin sütun toplamları da 1'dir: bir sıra tam $n$ sıradan, son hareket eden kartının her yeri için birinden, gelebilir. Demek ki düzgün dağılım durağandır.

::: proposition prop:mixt-top-to-random (Üstten rastgele yere karma) {lean="none: the proof needs the mixing bound by a strong stationary time, which is not in Lean yet"}
$B$, en altta başlayan kart olsun ve $\tau$, $B$'nin en üstte olduğu ilk andan bir adım sonrası olsun. O zaman $\tau$ bir güçlü durağanlık zamanıdır ve dağılımı, $n$ çeşit için kupon toplayıcının zamanının dağılımıdır. Dolayısıyla
$$ d(t) \le s(t) \le n \Big( 1 - \frac1n \Big)^t \le n e^{-t/n} \qquad \text{ve} \qquad t_{\mathrm{mix}}(\varepsilon) \le \Big\lceil n \log n + n \log \frac1\varepsilon \Big\rceil . $$
$n \ge 4$ için ayrıca $t_{\mathrm{mix}}(\frac14) > n \log n - 2.4 \, n$'dir.
:::

::: proof
Plan: $B$'nin yerinin geçmişi verildiğinde, $B$'nin altındaki kartların her anda düzgün dağılımlı bir sırada olduğunu gösterin. Alt sınır için son dört karta bakın.

*Bir güçlü durağanlık zamanı.* $K_t$, $B$'nin en üstte olduğu ana kadar, $t$ anında $B$'nin altındaki kartların sayısı olsun. O zaman $K_0 = 0$'dır ve $K$ ya 1 artar ya da aynı kalır. Şunu ileri sürüyoruz: $\tau$'dan önceki her $t$ için, $K_0, \ldots, K_t$ ve $B$'nin üstündeki kartlar sıralarıyla verildiğinde, $B$'nin altındaki kartların $K_t!$ sırasının hepsi eşit olasılıklıdır. Bu, $t = 0$'da doğrudur. Bir adımda en üstteki kart $B$'nin üstüne ya da altına konur. Üstüne konursa $B$'nin altında hiçbir şey değişmez. $K_t = k$ iken altına konursa, $k$ kartın sırası ne olursa olsun, $B$'nin altındaki $k + 1$ yerin her birini aynı olasılıkla alır. Demek ki $(k + 1)!$ sıra eşit olasılıklıdır.

$B$ en üstte olduğunda $K = n - 1$'dir ve, an verildiğinde, öteki $n - 1$ kart düzgün dağılımlı bir sıradadır. Sonraki adımda $B$, geçmişten bağımsız olarak, düzgün seçilen bir yere konur. Demek ki $\tau$ verildiğinde, $\tau$ anında $n!$ sıranın hepsi eşit olasılıklıdır. Bu, zincirin kendi filtrasyonuyla, @eq:mixt-sst koşuludur.

*$\tau$'nun dağılımı.* $B$'nin altında $k$ kart varken ve $k \le n - 2$ iken, en üstteki kart $\frac{k + 1}{n}$ olasılıkla $B$'nin altına gider. Demek ki $\tau$, başarı olasılıkları $\frac1n, \frac2n, \ldots, \frac{n - 1}{n}$ olan bağımsız geometrik zamanların toplamıdır ve son adım 1, yani olasılığı $\frac nn$ olan geometrik bir zaman ekler. $n$ çeşitten $n - j$'sine sahip olan bir toplayıcı, yeni bir çeşit için olasılığı $\frac jn$ olan geometrik bir zaman bekler. Demek ki $\tau$'nun dağılımı toplayıcının zamanının dağılımıdır ve @prop:mixt-hypercube önermesinin ispatındaki kuyruk sınırı uygulanır.

*Alt sınır.* $C$, alttan dördüncü sırada başlayan kart olsun ve $\sigma$, $C$'nin en üstte olduğu ilk an olsun. $\sigma$'ya kadar, başlangıçtaki son dört kart elle hareket ettirilmemiştir, dolayısıyla hâlâ ilk göreli sıralarındadırlar. Düzgün dağılım altında bu olayın olasılığı $\frac{1}{4!}$'dir. Demek ki $d(t) \ge \mathbb{P}(\sigma \ge t) - \frac{1}{24}$'tür. Yukarıdaki gibi $\sigma$, olasılıkları $j = 4, \ldots, n - 1$ için $\frac jn$ olan bağımsız geometrik zamanların toplamıdır. Ortalaması ve varyansı şunları sağlar:
$$ \mathbb{E}[\sigma] = \sum_{j = 4}^{n - 1} \frac nj \ge n \log \frac n4 , \qquad \operatorname{Var}(\sigma) \le \sum_{j \ge 4} \frac{n^2}{j^2} \le \frac{n^2}{3} . $$
$t \le n \log n - 2.4 n$ olsun. $\log 4 < 1.4$ olduğundan $\sigma$'nın ortalaması $t + n$'den büyüktür. Chebyshev eşitsizliği gereğince $\mathbb{P}(\sigma < t) \le \frac13$'tür. Demek ki $d(t) \ge 1 - \frac13 - \frac1{24} = \frac58 > \frac14$'tür.
:::

Demek ki karma, $n$ mertebesinde bir hatayla, yaklaşık $n \log n$ adıma ihtiyaç duyar (@fig:mixt-top-to-random). $n = 52$ için sınırlar $80 < t_{\mathrm{mix}}(\frac14) \le 278$'dir. @exr:mixt-random-to-top kesin uzaklığı ve onunla kesin değer olan 179'u bulur. Her seferinde bir kartı hareket ettiren bir oyuncunun, uzaklığı $\frac14$'e ya da daha aşağısına indirmek için 179 harekete ihtiyacı vardır; iki desteli karmanın ise 8 karmaya.

::: figure fig:mixt-top-to-random {fig=p4-mixt-top-to-random width=1.0}
8 kartın üstten rastgele yere karmasının bir simülasyonu. Sütunlar anlardır ve destenin üstü üsttedir. Koyu mavi olan 8 kartı en altta başlar. Onun altındaki, açık mavi kartlar her anda düzgün dağılımlı bir sıradadır. 8 kartı 22 anında en üsttedir, dolayısıyla $\tau = 23$'tür.
:::

::: check chk:mixt-sst
1. $B$'nin en üstte olduğu ilk an @eq:mixt-sst koşulunu sağlar mı?
2. $s(t) \le \varepsilon$ olsun. $\pi(f) = \sum_y \pi(y) f(y)$ olmak üzere, her $f \ge 0$ fonksiyonu için $\mathbb{E}_x[f(X_t)] \ge (1 - \varepsilon) \pi(f)$ olduğunu gösterin.
3. Sabit bir $\tau = m$ zamanı her başlangıç için bir güçlü durağanlık zamanıdır. Bu, $P^m$ hakkında ne söyler?
:::
