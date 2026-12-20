---
title: Ötesinde ne var
source: content/D1-discrete-mathematics/16-asymptotics/07-what-lies-beyond.md
source_hash: "cb6a89f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birleştirmeli sıralama $O(n \log n)$ karşılaştırma yapar. Daha akıllıca bir yöntem bundan daha iyisini yapabilir mi? Böyle bir soruyu yanıtlamak için bütün algoritmalardan aynı anda söz etmemiz gerekir; henüz kimsenin bulmadığı algoritmalar da buna dâhildir. Karşılaştırmayla sıralama için bu mümkündür ve cevap hayırdır. Başka birçok problemde soru açıktır ve bu kısım, bu soruların en ünlüsüyle biter.

## Karar ağaçları

Karşılaştırmayla sıralayan bir algoritma, girdisi hakkında yalnızca “$a_i \le a_j$ mi?” sorularının cevapları yoluyla bilgi edinir. Bir sonraki soru, önceki cevaplara bağlı olabilir. Bu yüzden algoritma, sabit bir $n$ uzunluğundaki girdiler için bir sorular ağacıyla tanımlanır.

::: definition def:asy-decision-tree (Karar ağacı)
$n$ elemanı sıralamak için bir **karar ağacı** (decision tree), çocukları olan her köşesinin “$a_i \le a_j$ mi?” sorusunu taşıdığı bir ikili ağaçtır. Evet cevabına sol çocuk, hayır cevabına sağ çocuk karşılık gelir. Her yaprak, $0, \dots, n - 1$ konumlarının bir permütasyonunu, yani algoritmanın çıktı olarak verdiği sırayı taşır.
:::

Algoritmanın bir girdi üzerindeki çalışması, cevapların seçtiği, kökten bir yaprağa giden yoldur. Bu girdideki karşılaştırma sayısı, yolun uzunluğudur. Bu yüzden en kötü durumdaki karşılaştırma sayısı, ağacın yüksekliğidir. @fig:decision-tree, $n = 3$ için eklemeli sıralamanın ağacını gösteriyor.

::: figure fig:decision-tree {fig=d1-decision-tree width=1.0}
Eklemeli sıralamanın $a, b, c$ üç elemanı üzerindeki karar ağacı. Her iç köşe iki elemanı karşılaştırır; sol dal evet cevabıdır. 6 yaprağın her biri girdinin bir sırasını verir. Yükseklik 3'tür ve $\lceil \log_2 6 \rceil = 3$ olduğu için hiçbir yöntem üç elemanı en kötü durumda daha az karşılaştırmayla sıralayamaz.
:::

::: theorem thm:comparison-lower-bound (Sıralama için alt sınır)
$n$ farklı sayıyı karşılaştırmayla sıralayan her algoritma, bir girdide en az $\lceil \log_2 n! \rceil$ karşılaştırma yapar. Yani en kötü durumda $\Omega(n \log n)$ karşılaştırmaya ihtiyaç duyar.
:::

::: proof
Algoritmayı ve $n$'yi sabitleyin ve karar ağacına bakın. $1, 2, \dots, n$ sayılarının sıralamaları olan $n!$ girdiyi alın. İki farklı sıralama farklı çıktılar gerektirir, çünkü birini sıralayan permütasyon ötekini sıralamaz. Bu yüzden bunlar farklı yapraklarda biter ve ağacın en az $n!$ yaprağı vardır.

Yüksekliği $h$ olan bir ikili ağacın en çok $2^h$ yaprağı vardır. Bu, ağacın tek bir yaprak olduğu $h = 0$ için doğrudur. Yüksekliği $h \ge 1$ olan bir ağacın kökü vardır ve kökün yüksekliği en çok $h - 1$ olan en çok iki alt ağacı vardır. Tümevarım gereğince bunların her birinin en çok $2^{h-1}$ yaprağı vardır. Böylece $2^h \ge n!$ olur. Bu da $h \ge \log_2 n!$ verir ve $h$ bir tam sayı olduğu için $h \ge \lceil \log_2 n! \rceil$ olur. @eq:asy-log-factorial gereğince $\log_2 n! \ge \frac{n}{2} \log_2 \frac{n}{2}$ olur ve bu, $\Omega(n \log n)$'dir.
:::

::: lean thm:comparison-lower-bound
:::

Demek ki birleştirmeli sıralama, sabit bir çarpan farkıyla en iyisidir. Küçük $n$ için sınır kesin değere yakındır. $n = 4$ için $\lceil \log_2 24 \rceil = 5$ verir ve birleştirmeli sıralama en çok 5 karşılaştırma yapar. $n = 5$ için $\lceil \log_2 120 \rceil = 7$ verir ve birleştirmeli sıralama 8 karşılaştırma yapabilir; L. R. Ford ile S. M. Johnson'ın daha akıllıca bir yöntemi beş elemanı 7 karşılaştırmayla sıralar.

Sınır, girdinin düzgün rastgele bir sıralaması üzerinden alınan ortalama için de geçerlidir: $N$ yapraklı bir ikili ağacın yapraklarının ortalama derinliği en az $\log_2 N$'dir (@exr:asy-sorting-average). Bu yüzden ortalama olarak $2 n \ln n \approx 1.39 \, n \log_2 n$ karşılaştırma yapan hızlı sıralama, mümkün olan en iyi ortalamanın en çok yaklaşık 1.4 katıdır.

::: pitfall pit:asy-lower-bound-model (Bir alt sınır kendi modelinde geçerlidir)
Teorem yalnızca karşılaştırma kullanan algoritmalarla ilgilidir. Sayıların basamaklarına bakan bir algoritma bu sınırla bağlı değildir. Örneğin $0, \dots, k - 1$ aralığındaki $n$ tam sayıyı sıralamak için her değerin kaç kez geçtiğini sayın ve her değeri geçtiği kadar yazın. Bu, $O(n + k)$ adım alır; $k$ küçükse bu, $n \log_2 n$'den azdır.
:::

## Kolay ve zor problemler

Bu kitabın algoritmalarının çoğu, girdinin büyüklüğünün bir kuvveti olan bir sürede çalışır: genişlik öncelikli arama için $O(n + m)$, sıralama için $O(n \log n)$, Dijkstra algoritması için $O((n + m) \log n)$. Aynısı, bir çizgenin iki parçalı olup olmadığının test edilmesi (@thm:bipartite-odd-cycle), bir çizgede Euler patikası olup olmadığının test edilmesi (@thm:euler-trail) ve iki parçalı bir çizgenin en büyük eşlemesi (@alg:bipartite-matching) için de geçerlidir. Başka problemler bu tür algoritmalara direnir gibi görünür. Verilen bir çizgenin 3 renkle boyaması var mı? Bir çizgede Hamilton döngüsü var mı (@def:hamiltonian-cycle)? Her iki problemde de bilinen bütün yöntemler, en kötü durumda köşe sayısıyla üstel olarak büyüyen bir süre alır.

Karmaşıklık teorisi bu farkı kesinleştirir. Bir karar problemi, büyüklüğü $n$ olan bir girdi hakkında cevabı evet ya da hayır olan bir soru sorar.

- [P]{.idx} sınıfı, bir algoritmanın sabit bir $k$ için $O(n^k)$ adımda çözdüğü karar problemlerinden oluşur.
- [NP]{.idx} sınıfı, her evet cevabının bir sertifikası olan karar problemlerinden oluşur. Sertifika, büyüklüğü $O(n^k)$ olan ve bir algoritmanın evet cevabını $O(n^k)$ adımda kontrol etmesini sağlayan ek bir bilgidir.

3 renkli bir boyama, “bu çizge 3 renkle boyanabilir” için bir sertifikadır: bunu kontrol etmek için her ayrıta bir kez bakarsınız. Bir Hamilton döngüsü, “bu çizgede bir Hamilton döngüsü var” için bir sertifikadır. Yani her iki problem de NP içindedir. P içindeki her problem NP içinde de yer alır, çünkü algoritma bir evet cevabını hiçbir sertifika olmadan kontrol edebilir.

1971'de S. Cook, NP içindeki bazı problemlerin en zor problemler olduğunu ispatladı [@cook1971]: bunlardan biri P içindeyse NP içindeki her problem P içindedir. Böyle problemlere [NP-tam]{.idx} denir. Bir yıl sonra R. Karp, tanınmış 21 problemin NP-tam olduğunu gösterdi [@karp1972]; bunların arasında çizgelerin 3 renkle boyanması ve Hamilton döngüsü de vardır. Bugün binlercesi daha bilinmektedir.

P'nin NP'ye eşit olup olmadığı açıktır. Çoğu araştırmacı P'nin NP'ye eşit olmadığına, yani hiçbir NP-tam problemin polinom zamanda çalışan bir algoritması olmadığına inanır. Clay Matematik Enstitüsü, hangi yönde olursa olsun bir ispat için bir milyon dolarlık ödül sunar. C2 Algoritmalar bu sınıfları kesin hesaplama modelleriyle ele alır ve problemlerin NP-tam olduğunu ispatlar.

::: check chk:asy-beyond
1. $n = 6$ için $\lceil \log_2 n! \rceil$ kaçtır? Birleştirmeli sıralama buna ulaşır mı?
2. $n = 3$ için birleştirmeli sıralamanın karar ağacını çizin. Yüksekliği kaçtır?
3. “Bu çizgede bir döngü var mı?” problemi P içinde mi? NP içinde mi? Bir sertifika verin.
:::
