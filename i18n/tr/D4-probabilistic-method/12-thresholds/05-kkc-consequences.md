---
title: "Sonuçlar"
source: content/D4-probabilistic-method/12-thresholds/05-kkc-consequences.md
source_hash: "ceb86e98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:kkc-fknp yayılmış bir ölçüyü bir eşiğe dönüştürür. Minimal elemanlarının $\ell$ noktası olan bir özellik için, bu elemanlar üzerindeki $\tau$-yayılmış bir ölçü $p_c \le 16 \, \tau \big( \lfloor \log_2 \ell \rfloor + 1 \big)$ verir. Bu kısımda ölçü her zaman yapının düzgün dağılımlı rastgele kopyasıdır ve iş, rastgele bir $S$ kopyası için $\mathbb{P}(T \subseteq S)$'yi sınırlamaktır. Bu işin çoğunu azalan faktöriyeller üzerine bir kestirim yapar.

::: lemma lem:kkc-falling (Azalan faktöriyeller için bir sınır)
$m \ge 1$ olmak üzere $0 \le s \le m$ tam sayıları için $m^{\underline{s}} = m (m - 1) \cdots (m - s + 1) \ge (m/e)^s$ olur.
:::

::: proof
$\ln x$ logaritması artar, dolayısıyla her $j \ge 1$ için $\ln j \ge \int_{j-1}^{j} \ln x \, dx$'tir. $j = m - s + 1, \dots, m$ üzerinden toplayınca, $0 \ln 0 = 0$ olmak üzere,
$$ \ln m^{\underline{s}} \ge \int_{m-s}^{m} \ln x \, dx = m \ln m - (m - s) \ln (m - s) - s , $$
olur. $\ln (m - s) \le \ln m$ olduğundan sağ taraf en az $m \ln m - (m - s) \ln m - s = s \ln m - s$'dir.
:::

::: lean lem:kkc-falling
:::

## Hamilton döngüleri

::: theorem thm:kkc-hamilton (Hamilton döngüleri) {lean="none: rests on cor:kkc-fknp"}
$n \ge 3$ olsun ve $\mathcal{F}$, $[n]$ üzerindeki, Hamilton döngüsü olan çizgelerin yukarı kümesi olsun. O zaman
$$ p_c(\mathcal{F}) \le \frac{32 e \big( \lfloor \log_2 n \rfloor + 1 \big)}{n - 1} . $$
:::

::: proof
Minimal elemanlar, $K_n$'nin, her birinde $n$ ayrıt olan $(n - 1)!/2$ Hamilton döngüsüdür, dolayısıyla $\ell = n$'dir. $C$, ayrıt kümesi olarak, düzgün dağılımlı rastgele bir Hamilton döngüsü olsun. Dağılımının $\tau = 2e/(n - 1)$ ile $\tau$-yayılmış olduğunu gösteririz. O zaman @cor:kkc-fknp teoremi verir.

$T$, $s$ ayrıttan oluşan bir küme olsun. $s = n$ ise $T \subseteq C$ olması $T = C$ olmasını zorunlu kılar ve $\mathbb{P}(T \subseteq C) \le 2/(n - 1)!$ olur. @lem:kkc-falling gereğince $(n - 1)! \ge \big( (n - 1)/e \big)^{n-1}$'dir, dolayısıyla bu en çok $2 e^{n-1} / (n - 1)^{n-1}$'dir; bu da, $2(n - 1) < 2^n e$ olduğundan, $\tau^n = 2^n e^n / (n - 1)^n$'nin altındadır.

$s = 0$ için sınır $1 \le 1$'dir. Şimdi $1 \le s \le n - 1$ olsun. $T$ bir Hamilton döngüsünün içindeyse $T$ bir *doğrusal ormandır*: derecesi $3$ ya da daha büyük olan köşesi ve döngüsü olmayan, $c \ge 1$ yolun ayrık birleşimi. Bu yollar $s + c$ köşeyi örter. Her yolu tek bir birime büzün. Öteki $n - s - c$ köşe de birimdir, dolayısıyla $n - s$ birim vardır. $T$'yi içeren bir Hamilton döngüsü, her yol için bir yönle birlikte, birimlerin döngüsel bir sırasıdır. Ters çevirme farkıyla $(n - s - 1)!/2$ döngüsel sıra ve yönler için $2^c$ seçim vardır, dolayısıyla $T$'yi $2^{c-1} (n - s - 1)!$ döngü içerir. Doğrudan bir saymanın gösterdiği gibi, formül $n - s \le 2$ olduğunda da geçerlidir. Demek ki $c \le s$ ve $m = n - 1$ için @lem:kkc-falling ile
$$ \mathbb{P}(T \subseteq C) = \frac{2^{c-1} (n - s - 1)!}{(n - 1)!/2} = \frac{2^c}{(n - 1)^{\underline{s}}} \le \frac{2^s e^s}{(n - 1)^s} = \tau^s . $$
olur. $T$ bir doğrusal orman değilse ve $s < n$ ise $\mathbb{P}(T \subseteq C) = 0$'dır.
:::

Sınırın mertebesi doğrudur. Bir Hamilton döngüsü her köşenin derecesinin en az $2$ olmasını gerektirir, dolayısıyla mükemmel eşlemelerde olduğu gibi, büyük $n$ için $p_c(\mathcal{F}) > \ln n / n$'dir. Gerçek değer, @prop:gnp-hamilton gereğince $(\ln n + \ln \ln n + O(1))/n$'dir. $32e$ sabiti, @fig:kkc-hamilton ile görüldüğü gibi, $1$'den uzaktır, ama ispat, Hamilton döngüleri hakkında bir sayma dışında hiçbir şey kullanmadı. Beklenen değer eşiği $1/n$ mertebesindedir: $1$ köşesindeki ayrıt ikilileri, bedeli $\binom{n-1}{2} p^2$ olan bir örtü oluşturur, dolayısıyla $q(\mathcal{F}) \ge 1/\sqrt{(n - 1)(n - 2)} > 1/(n - 1)$'dir ve @prop:kkc-spread-bound $q(\mathcal{F}) < 2e/(n - 1)$ verir.

::: figure fig:kkc-hamilton {fig=d4-kkc-hamilton width=1}
$G(n, p)$ içinde Hamilton döngüleri; logaritmik eksenler üzerinde $n p$, $n$'ye göre. En üstteki eğri, @thm:kkc-hamilton teoreminin sınırının $n$ katıdır. Kesikli eğri, $n \, p_c$'nin @prop:gnp-hamilton önermesinden gelen $\ln n + \ln \ln n - \ln \ln 2$ limit biçimi, en alttaki eğri $\ln n$'dir. $n = 100$'de sınır $615$, limit biçimi $6.50$'dir. $n = 10^6$'da bunlar $1740$ ve $16.8$'dir. Üstteki iki eğrinin oranı sınırlı kalır.
:::

## Hiperçizgelerde mükemmel eşlemeler

Bölümün başı, rastgele bir $3$-düzgün hiperçizgede bir mükemmel eşlemenin eşiğini sordu. Aynı yöntem bunu, sabit bir çarpan farkıyla, her $k$ düzgünlüğü için yanıtlar.

::: theorem thm:kkc-hypergraph-matching (Düzgün hiperçizgelerin mükemmel eşlemeleri) {lean="none: rests on cor:kkc-fknp"}
$k \ge 2$ olsun ve $n \ge k$, $k$'nin bir katı olsun. $X$, $[n]$'nin büyüklüğü $k$ olan $\binom{n}{k}$ alt kümesinin kümesi; $\mathcal{F}$ de $X$ üzerinde, $[n]$ köşe kümeli ve mükemmel eşlemesi olan $k$-düzgün hiperçizgelerin yukarı kümesi olsun. O zaman
$$ p_c(\mathcal{F}) \le 16 \Big( \frac{e k}{n} \Big)^{k-1} \Big( \Big\lfloor \log_2 \frac{n}{k} \Big\rfloor + 1 \Big) . $$
:::

::: proof
$\Phi(n)$, $n$ köşe üzerindeki tam $k$-düzgün hiperçizgenin mükemmel eşlemelerinin sayısı olsun. Bir mükemmel eşlemenin $1$ köşesini içeren ayrıtı $\binom{n-1}{k-1}$ biçimde seçilebilir ve geri kalanı öteki $n - k$ köşenin bir mükemmel eşlemesidir. Demek ki $\Phi(n) = \binom{n-1}{k-1} \Phi(n - k)$'dir. Her mükemmel eşlemenin $\ell = n/k$ ayrıtı vardır.

$M$ düzgün dağılımlı rastgele bir mükemmel eşleme, $T$ de $s$ ayrıttan oluşan bir küme olsun. $T$ bir eşleme değilse $\mathbb{P}(T \subseteq M) = 0$'dır. Eşlemeyse $T$'yi içeren mükemmel eşlemeler, öteki $n - ks$ köşenin mükemmel eşlemeleridir. $m_j = n - jk$ ile
$$ \mathbb{P}(T \subseteq M) = \frac{\Phi(n - ks)}{\Phi(n)} = \prod_{j=0}^{s-1} \binom{m_j - 1}{k - 1}^{-1} . $$
olur. $\binom{m}{k} \ge (m/k)^k$'den $\binom{m - 1}{k - 1} = \frac{k}{m} \binom{m}{k} \ge (m/k)^{k-1}$ elde ederiz. Demek ki her çarpan en çok $(k/m_j)^{k-1}$'dir ve
$$ \mathbb{P}(T \subseteq M) \le \Big( \prod_{j=0}^{s-1} \frac{k}{n - jk} \Big)^{k-1} = \Big( \frac{1}{(n/k)^{\underline{s}}} \Big)^{k-1} \le \Big( \frac{e k}{n} \Big)^{(k-1)s} , $$
olur; son adım, $m = n/k$ ile @lem:kkc-falling gereğincedir. Demek ki $M$'nin dağılımı, $\tau = (ek/n)^{k-1}$ ile $\tau$-yayılmıştır ve @cor:kkc-fknp sınırı verir.
:::

$k = 3$ için sınır $\ln n / n^2$ mertebesindedir; bu, bölümün başının yalıtılmış köşelerden bulduğu mertebedir. $k = 2$ için, $G(n, p)$'nin mükemmel eşlemeleri için $p_c \le 32 e \big( \lfloor \log_2 (n/2) \rfloor + 1 \big)/n$ verir. Johansson, Kahn ve Vu daha fazlasını ispatladı.

::: proposition prop:kkc-jkv (Shamir problemi, ispatsız) {lean="none: a cited result, stated without proof in the book"}
Her $k \ge 2$ için şöyle bir $C_k$ sabiti vardır. $p = C_k \ln n / n^{k-1}$ olsun ve $n$, $k$'nin katları boyunca sonsuza gitsin. O zaman $[n]$ üzerindeki rastgele $k$-düzgün hiperçizgenin, $1$'e yakınsayan bir olasılıkla, bir mükemmel eşlemesi vardır [@johanssonkahnvu2008].
:::

@thm:kkc-hypergraph-matching, olasılığın $1/2$ olduğu $p_c$'yi sınırlar. @thm:gnp-bollobas-thomason ile birlikte, $p \, n^{k-1} / \ln n \to \infty$ olduğunda yüksek olasılıkla bir mükemmel eşleme verir. Johansson, Kahn ve Vu, $\ln n / n^{k-1}$'in sabit bir katında $1$'e yakın olasılığa ulaşır.

## Derecesi sınırlı kapsayan ağaçlar

$Y$, $n \ge 2$ olmak üzere $[n]$ üzerinde, en büyük derecesi $\Delta$ olan bir ağaç olsun. $Y$'nin bir *kopyası*, $[n]$'nin bir $\sigma$ permütasyonu için $\sigma(Y) = \{ \sigma(u) \sigma(v) : uv \in Y \}$ ayrıt kümesidir. $\mathcal{F}$, $[n]$ üzerindeki, $Y$'nin bir kopyasını içeren çizgelerin yukarı kümesi olsun. Minimal elemanları, her birinde $\ell = n - 1$ ayrıt olan kopyalardır.

::: proposition prop:kkc-spanning-tree (Kapsayan ağaçlar) {lean="none: rests on cor:kkc-fknp"}
$n \ge 2$ olmak üzere $[n]$ üzerinde, en büyük derecesi $\Delta$ olan bir $Y$ ağacı için
$$ p_c(\mathcal{F}) \le \frac{16 e^2 \Delta \big( \lfloor \log_2 (n - 1) \rfloor + 1 \big)}{n} . $$
:::

::: proof
$\sigma$ düzgün dağılımlı rastgele bir permütasyon ve $S = \sigma(Y)$ olsun. Dağılımı, kopyalar üzerinde bir olasılık ölçüsüdür. $T$, $s \ge 1$ ayrıttan oluşan bir küme olsun. $T$'nin bir döngüsü varsa $\mathbb{P}(T \subseteq S) = 0$'dır. Öteki durumda $T$ bir ormandır. $c$, onun ayrıtı olan bileşenlerinin sayısı, $V(T)$ de $s + c$ köşesinin kümesi olsun.

$T \subseteq \sigma(Y)$ olayı, $\varphi = \sigma^{-1}$'in $V(T)$'ye kısıtlanmışının, $T$'nin her ayrıtını $Y$'nin bir ayrıtına götürdüğünü söyler. Böyle dönüşümleri sayalım. $T$'nin her bileşeninde bir kök seçin ve köşeleri, kökten sonraki her köşenin listede daha önce gelen bir komşusu olacak biçimde listeleyin. Kökün en çok $n$ görüntüsü vardır. Sonraki her köşe, daha önce gelen o komşunun görüntüsünün bir komşusuna gitmek zorundadır, dolayısıyla en çok $\Delta$ görüntüsü vardır. $v$ köşeli bir bileşenin $v - 1$ ayrıtı vardır, dolayısıyla en çok $n^c \Delta^s$ tane böyle dönüşüm vardır. $V(T)$'den $[n]$'ye giden her birebir dönüşüm, $1 / n^{\underline{s+c}}$ olasılıkla $\sigma^{-1}$'in kısıtlanmışıdır. @lem:kkc-falling gereğince ve $c \le s$ ile
$$ \mathbb{P}(T \subseteq S) \le \frac{n^c \Delta^s}{n^{\underline{s+c}}} \le \frac{n^c \Delta^s e^{s+c}}{n^{s+c}} = \Big( \frac{e \Delta}{n} \Big)^s e^c \le \Big( \frac{e^2 \Delta}{n} \Big)^s . $$
olur. Demek ki $S$'nin dağılımı, $\tau = e^2 \Delta / n$ ile $\tau$-yayılmıştır ve @cor:kkc-fknp sınırı verir.
:::

Bir yol için $\Delta = 2$'dir ve sınır $\ln n / n$ mertebesindedir; kapsayan bir yolu olan bir çizgenin yalıtılmış köşesi olmadığından bu mertebe doğrudur. Bir yıldız için $\Delta = n - 1$'dir ve sınır işe yaramaz; böyle de olmalıdır: yıldız, derecesi $n - 1$ olan bir köşe gerektirir ve böyle bir köşe yalnızca $1$ yakınındaki $p$ için ortaya çıkar. Derecenin sınırlı olduğu durumda mertebesi doğru olan sınırı Montgomery ispatladı; bu sınırı Kahn sanı olarak ortaya atmıştı.

::: proposition prop:kkc-montgomery (Kapsayan ağaçlar, ispatsız) {lean="none: a cited result, stated without proof in the book"}
Her $\Delta$ için şöyle bir $C_\Delta$ sabiti vardır. Her $n$ için $Y_n$, $[n]$ üzerinde, en büyük derecesi en çok $\Delta$ olan bir ağaç olsun. O zaman $G(n, C_\Delta \ln n / n)$ rastgele çizgesi, $1$'e yakınsayan bir olasılıkla, $Y_n$'nin bir kopyasını içerir [@montgomery2019].
:::

::: check chk:kkc-consequences
1. $n = 4$ için $K_4$'ün, sabit bir ayrıtı içeren Hamilton döngülerini sayın ve $2^{c-1} (n - s - 1)!$ formülüyle karşılaştırın.
2. @thm:kkc-hypergraph-matching, $k = 2$ ve $n = 4$ için ne verir ve bu işe yarar mı?
3. @prop:kkc-spanning-tree önermesinin ispatı neden $c \le s$ olmasını gerektirir?
:::
