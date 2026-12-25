---
title: "Poincaré geri dönüş teoremi"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/06-hmec-recurrence.md
source_hash: "da1ba0ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı bir bölgede, hacimleri aynı pozitif sayı olan ayrık kümelerden yalnızca sonlu sayıda sığar. Hacmi koruyan bir dönüşüm bir küpü böyle kümelere taşır. Demek ki görüntülerden ikisi kesişmek zorundadır ve bundan bir durumun geri geldiği çıkar. Bu akıl yürütme hiçbir hareket denklemi çözmez.

## Teorem

Bu kısımdaki hacimler, $\mathbb{R}^d$'deki Jordan ölçülebilir kümelerin içerikleridir (@def:jordan-measurable). $\Phi$'nin $k$'inci yinelemesi için $\Phi^k$ yazarız. Sonraki teorem **Poincaré geri dönüş teoremi**dir (Poincaré's recurrence theorem).

::: theorem thm:hmec-poincare-recurrence (Poincaré geri dönüş teoremi)
$D \subseteq \mathbb{R}^d$ açık ve sınırlı olsun. $\Phi \colon D \to D$ birebir ve $C^1$ sınıfından olsun ve $D$ üzerinde $\lvert \det D\Phi\rvert = 1$ olsun. $U \subseteq D$ açık olsun ve boş olmasın.

1. $V$, $D$'yi içeren bir kutunun hacmi ve $K \subseteq U$, kenarı $a > 0$ olan bir kapalı küp olsun. O zaman, $1 \le k \le V/a^d$ ve $\Phi^k(x) \in K$ olacak biçimde bir $x \in K$ ve bir $k$ vardır.
2. $\Phi^{k_i}(y) \to y$ olacak biçimde bir $y \in U$ ve $k_1 < k_2 < \cdots$ sayıları vardır. Özel olarak sonsuz sayıda $k$ için $\Phi^k(y) \in U$'dur.
:::

::: proof
1. @thm:inverse-function gereğince $\Phi$, açık bir küme üzerine bir difeomorfizmadır. Demek ki @thm:change-of-variables gereğince $K, \Phi(K), \Phi^2(K), \dots$ kümelerinin her biri kompakttır, Jordan ölçülebilirdir ve hacmi $a^d$'dir. $N$, $V/a^d$'nin tam kısmı olsun. $K, \Phi(K), \dots, \Phi^N(K)$ ikişer ikişer ayrık olsaydı, @prop:volume-additive gereğince birleşimlerinin hacmi $(N + 1)a^d > V$ olurdu. Bu olanaksızdır, çünkü hacmi $V$ olan bir kutunun içindedirler. Demek ki bazı $x, x' \in K$ ve $0 \le i < j \le N$ için $\Phi^i(x') = \Phi^j(x)$'tir. $\Phi^i$ birebir olduğundan $\Phi^{j-i}(x) = x' \in K$'dir. $k = j - i$ alın.
2. $K_0 \subseteq U$, yarıçapı pozitif olan bir kapalı yuvar ve $k_0 = 0$ olsun. Yarıçapı pozitif olan bir $K_{i-1}$ kapalı yuvarının ve bir $k_{i-1}$ sayısının elimizde olduğunu varsayalım. $m = k_{i-1} + 1$ ile $\Phi^m$ dönüşümü teoremin varsayımlarını sağlar. Demek ki $K_{i-1}$'in iç bölgesindeki bir küp için 1. madde, bir $x$ noktası ve $m$'nin bir $k_i \ge m > k_{i-1}$ katını, $x$ ve $\Phi^{k_i}(x)$, $K_{i-1}$'in iç bölgesinde olacak biçimde verir. Süreklilik gereğince, $x$ merkezli, yarıçapı pozitif ve en çok $1/i$ olan, $K_i \subseteq K_{i-1}$ ve $\Phi^{k_i}(K_i) \subseteq K_{i-1}$ koşullarını sağlayan bir $K_i$ kapalı yuvarı vardır.

    $K_i$ yuvarları iç içe ve kompakttır, dolayısıyla ortak bir $y$ noktaları vardır. $i \ge 2$ için $y$ ve $\Phi^{k_i}(y)$'nin ikisi de $K_{i-1}$'dedir, dolayısıyla aralarındaki uzaklık en çok $2/(i - 1)$'dir. Buradan $\Phi^{k_i}(y) \to y$ çıkar. $y \in U$ ve $U$ açık olduğundan, yeterince büyük bütün $i$'ler için $\Phi^{k_i}(y) \in U$'dur.
:::

::: lean thm:hmec-poincare-recurrence
:::

$U$ herhangi bir açık küme olduğundan, 2. maddenin $y$ noktaları $D$'de yoğundur. Teorem bütün noktaların geri döndüğünü söylemez. Poincaré daha fazlasını söyledi: $U$'ya yalnızca sonlu kez geri gelen noktalar istisnadır [@poincare1890, §8]. Bu ifade, Jordan ölçülebilir olmayabilen kümeler için bir ölçü gerektirir ve bu ölçü N6'da vardır.

İspat yalnızca hacmi, $V$ sınırını ve $\Phi$'nin sürekli ve birebir olduğunu kullanır. Demek ki bir simit ya da bir silindir üzerinde de, kutunun yerine $D$'yi içeren bir bölgenin hacmiyle, işler.

::: example ex:hmec-torus (Simidin bir ötelemesi)
Alanı $1$ olan $\mathbb{R}^2/\mathbb{Z}^2$ kare simidi üzerinde $\Phi(x, y) = (x + \sqrt2 - 1,\ y + \sqrt3 - 1)$ olsun. Yarıçapı $0.07$ olan bir diskin alanı $0.0154$'tür ve $1/0.0154$, $64$ ile $65$ arasındadır. Demek ki 1. maddenin akıl yürütmesi gereğince disk, ilk $64$ görüntüsünden biriyle kesişir. Gerçekte ilk kez $34$ numaralı görüntüsüyle kesişir; bunu @fig:hmec-recurrence içindeki (a) resmi gösterir. Simidin $\Phi(x, y) = (2x + y, x + y)$ dönüşümünde bir disk uzar, ama alanı aynı kalır. Demek ki o da ilk $64$ görüntüsünden biriyle kesişir.
:::

::: figure fig:hmec-recurrence {fig=c8-hmec-recurrence panels=2 width=1.0}
Karşılıklı kenarları aynı olan kare simitte, yarıçapı $0.07$ olan bir disk. (a) @ex:hmec-torus örneğindeki öteleme altında $1$'den $34$'e kadar olan görüntüleri. $1$'den $33$'e kadar olan görüntüler diskle kesişmez, $34$ numaralı görüntü (koyu) kesişir. (b) $(x, y) \mapsto (2x + y, x + y)$ altında $1$ ve $2$ numaralı görüntüleri. Her birinin alanı diskin alanıdır.
:::

## Enerji bölgeleri

::: corollary cor:hmec-recurrence-energy (Sınırlı enerjide geri dönüş)
$H$, açık bir $P \subseteq \mathbb{R}^{2n}$ kümesi üzerinde, içinde $t$ olmayan pürüzsüz bir fonksiyon olsun. $D = \{ z \in P : H(z) < E \}$ kümesinin boş olmadığını ve $P$'nin kompakt bir alt kümesinin içinde bulunduğunu varsayalım. O zaman $D$'de başlayan her hareket bütün zamanlar için tanımlıdır. Her $\tau > 0$ ve boş olmayan her açık $U \subseteq D$ kümesi için, sonsuz sayıda $k$ için $\Phi_{k\tau}(y) \in U$ olan bir $y \in U$ durumu vardır.
:::

::: proof
$H$ fonksiyonu her hareket boyunca sabittir, dolayısıyla $D$'de başlayan bir hareket $D$'de kalır. @thm:exu-blowup gereğince sonlu bir anda biten bir hareket $P$'nin her kompakt alt kümesinden çıkar. Demek ki akış $D$ üzerinde bütün zamanlar için tanımlıdır ve $\Phi_\tau$, $D$'yi $D$'nin içine gönderir. Birebirdir ve @thm:hmec-liouville gereğince determinantı $1$'dir, çünkü @eq:hmec-symplectic-matrix $(\det X)^2 = 1$ verir ve $\det X$ zamana göre süreklidir ve başlangıçta $1$'dir. Şimdi @thm:hmec-poincare-recurrence uygulanır.
:::

::: lean cor:hmec-recurrence-energy
:::

Her iki varsayım da önemlidir. Doğru üzerindeki $H = \frac12p^2$ serbest noktası için $\{H < E\}$ kümeleri sınırlı değildir ve $p > 0$ olan bir durum hiçbir zaman geri gelmez. Sönümlü sarkaçta hacim küçülür ve durgun durumlardan uzaktaki küçük bir açık küme bir daha dönmemek üzere ayrılabilir.

## Bir kutudaki gaz

Bir kutunun sol yarısına $100$ molekül koyun ve ortadaki duvarı kaldırın. Gaz kutuyu doldurur. Geri döndüğünü görmeyiz. Ama moleküller bir Hamilton sistemi oluşturur. Duvarların, duvarların yakınında sınırsız büyüyen pürüzsüz bir potansiyel enerjiyle betimlendiğini ve moleküller arasındaki kuvvetlerin, pürüzsüz ve alttan sınırlı bir potansiyel enerjisi olduğunu varsayalım. O zaman verilen bir enerjinin konumları duvarlara istenildiği kadar yaklaşamaz ve momentumlar sınırlıdır. Demek ki sonuç uygulanır: bütün moleküllerin solda olduğu her durumun yakınında, kendi yakınına sonsuz kez geri gelen bir durum vardır.

Bir çelişki yoktur, çünkü teorem işe yarar bir süre vermez. $V/a^d$ sınırı, $600$ boyutlu bir uzaydaki küçük küplerin sayısıdır. Bir model, böyle sayıların büyüklüğünü gösterir. Her saniyede bir kez her molekülün, öbürlerinden bağımsız olarak, $\frac12$ olasılıkla solda olduğunu varsayalım. O zaman hepsi ortalama olarak $2^{100} \approx 1.27 \times 10^{30}$ saniyede bir, yani yaklaşık $4 \times 10^{22}$ yılda bir soldadır. Bu sayı yazı tura modeline aittir. Onu teorem vermez.

::: check chk:hmec-recurrence
1. Geri dönüş teoremi doğrunun $x \mapsto x + 1$ ötelemesine uygulanır mı? Hangi varsayım bozulur?
2. $\Phi(x) = x/2$ dönüşümü $(-1, 1)$ aralığını kendi içine gönderir ve birebirdir. $U = (\frac12, 1)$'in hiçbir noktasının $U$'ya geri gelmediğini gösterin. Hangi varsayım bozulur?
3. 1\. maddede $D$, düzlemin bir birim karesinin içinde bulunsun ve $K$'nin kenarı $0.1$ olsun. İlk $k$ ne kadar büyük olabilir?
:::
