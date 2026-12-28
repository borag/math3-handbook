---
title: Bir permütasyonun paritesi
source: content/D11-olympiad-combinatorics/02-invariants/05-ivt-permutations.md
source_hash: "b450399a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok süreç nesneleri yerler arasında taşır: bir kutudaki taşlar, bir destedeki kâğıtlar, bir kuyruktaki insanlar. O zaman bir durum bir [[permutation|permütasyon]] olur ve her hamle permütasyonu değiştirir. Bu kısım, böyle bütün süreçler için işe yarayan bir değişmez bulur: inversiyon sayısının paritesi. Sonra bunu on beş bulmacasını çözmek için kullanır.

## İnversiyonlar

$1, 2, \dots, n$ sayılarının bir permütasyonunu, değerlerinin $p_1 p_2 \dots p_n$ listesi olarak yazın. $p$ permütasyonunun bir inversiyonu, $p_i > p_j$ olan $i < j$ yer çiftidir: yanlış sırada duran iki bileşen. İnversiyon sayısını $\operatorname{inv}(p)$ ile yazarız. $1 2 \dots n$ özdeşliğinin hiç inversiyonu yoktur. Ters çevrilmiş $n \dots 2 1$ listesinde ise $\binom{n}{2}$ çiftin hepsi inversiyondur.

Örneğin $p = 3\,6\,1\,5\,2\,4$ permütasyonunun inversiyonları şunlardır:
$$ (3,1),\ (3,2),\ (6,1),\ (6,5),\ (6,2),\ (6,4),\ (5,2),\ (5,4) , $$
burada değer çiftleri olarak yazılmıştır, yani $\operatorname{inv}(p) = 8$. @fig:ivt-inversions, $p$'yi iplerle çiziyor ve her inversiyon iki ipin kesişmesidir. İnversiyonlar kendi başlarına D2'de incelenir. Burada yalnızca paritelerine ihtiyacımız var.

::: figure fig:ivt-inversions {fig=d11-ivt-inversions}
$3\,6\,1\,5\,2\,4$ permütasyonu iplerle. Bir ip, üst satırdaki her sayıyı alt satırdaki yerine bağlar. İki ip ancak ve ancak sayıları bir inversiyon oluşturuyorsa kesişir ve 8 kesişme vardır.
:::

## Bir takas pariteyi değiştirir

Bir takas, yani transpozisyon, listenin iki bileşeninin yerini değiştirir ve diğerlerini yerinde bırakır. İki bileşenin yan yana olması gerekmez.

::: theorem thm:ivt-swap-parity (Bir takas inversiyonların paritesini değiştirir)
$q$, $p$ permütasyonundan iki bileşenin takasıyla elde edilmişse $\operatorname{inv}(q) - \operatorname{inv}(p)$ tek sayıdır.
:::

::: proof
Takas edilen bileşenler $i < j$ yerlerinde dursun ve değerleri $a = p_i$ ile $b = p_j$ olsun. $i$ ya da $j$'yi içermeyen bir yer çiftinde, aynı iki değer $p$'de ve $q$'da aynı sıradadır. $k < i$ olan bir yer alalım. İki listede de $p_k$ bileşeni hem $a$'nın hem $b$'nin önünde durur, bu yüzden $\{k, i\}$ ve $\{k, j\}$ çiftleri birlikte $p$'de ve $q$'da aynı sayıda inversiyon içerir. $k > j$ durumu da benzerdir. Yani sayıyı yalnızca iki tür çift değiştirebilir.

$\{i, j\}$ çiftinin kendisi $p$'de $a, b$ ve $q$'da $b, a$ değerlerini içerir. İki listeden yalnızca birinde inversiyondur, bu yüzden sayıyı $\pm 1$ değiştirir.

$i < k < j$ olan bir $k$ yeri ve $c = p_k$ değeri alalım. $p$'de $\{i, k\}$ ve $\{k, j\}$ çiftleri “$a$, $c$'den önce” ve “$c$, $b$'den önce” karşılaştırmasını yapar. $q$'da “$b$, $c$'den önce” ve “$c$, $a$'dan önce” karşılaştırmasını yapar. $c$ büyüklükçe $a$ ile $b$ arasındaysa iki çift de listelerden birinde inversiyondur, ötekinde hiçbiri değildir, bu yüzden sayı $\pm 2$ değişir. $c$ ikisinden de küçükse ya da ikisinden de büyükse her listede iki çiftten yalnızca biri inversiyondur ve sayı değişmez.

Toplam değişim, $\pm 1$ ile $\{-2, 0, 2\}$ kümesinden terimlerin toplamıdır, yani tek sayıdır.
:::

::: lean thm:ivt-swap-parity
:::

@fig:ivt-swap, ispattaki sayımı bir takas için gösteriyor.

::: figure fig:ivt-swap {fig=d11-ivt-swap}
$2\,5\,3\,6\,1\,4$ listesinde 5 ile 1 bileşenlerini takas etmek $2\,1\,3\,6\,5\,4$ verir ve inversiyon sayısı 7'den 4'e düşer. Takas edilen çift 1 inversiyon kaybeder, aradaki 3 bileşeni 2 kaybeder, aradaki 6 bileşeni ise ne kaybeder ne kazanır.
:::

İki sonuç çıkar. Her permütasyon takaslarla özdeşliğe sıralanabilir ve her takas $\operatorname{inv}$ değerini tek sayı kadar değiştirir. Yani $k$ takas $p$'yi özdeşliğe götürüyorsa $k \equiv \operatorname{inv}(p) \pmod 2$ olur.

::: corollary cor:ivt-swap-count (Takas sayısının paritesi sabittir)
Bir $p$ permütasyonu bir yolla $k$ takasın, başka bir yolla $l$ takasın çarpımı olarak yazılıyorsa $k \equiv l \equiv \operatorname{inv}(p) \pmod 2$ olur.
:::

::: lean cor:ivt-swap-count
:::

$\operatorname{inv}(p)$ çiftse permütasyon çifttir, değilse tektir. Doğrusal cebirdeki permütasyon işareti, çift için $+1$, tek için $-1$, bu sonuca dayanır. [[cycle-decomposition|Devir ayrışımı]] açısından, uzunluğu $m$ olan bir devir $m - 1$ takasın çarpımıdır. Bu yüzden sabit noktalar dahil $c$ devri olan $n$ nesnelik bir permütasyon, $n - c$ takasın çarpımıdır.

## On beş bulmacası

Dörde dört kutunun karelerini sol üstten başlayarak satır satır 1'den 16'ya numaralayın ve boş kareye boşluk deyin. Bir konumu 16 bileşenli bir liste olarak okuyun: taşlar karelerin sırasıyla yazılır, boşluk ise 16 bileşenidir. Çözülmüş konum, boşluğun sağ alt köşede olduğu $1\,2 \dots 16$ özdeşliğidir.

Bir hamle, bir taşı boşluğa kaydırır. Listede bu, 16 bileşenini komşu bir karenin bileşeniyle takas etmektir. Bu bir takastır, bu yüzden @thm:ivt-swap-parity gereğince her hamle $\operatorname{inv}$'in paritesini değiştirir. Aynı anda boşluk bir kare yukarı, aşağı, sola ya da sağa gider. $d$, boşlukla sağ alt köşe arasındaki satır sayısı ile sütun sayısının toplamı olsun. Her hamle $d$'yi tam 1 değiştirir, yani $d$'nin paritesini de değiştirir.

::: theorem thm:ivt-fifteen (On beş bulmacası)
On beş bulmacasının bir konumu için $\operatorname{inv}$, listesinin inversiyon sayısı ve $d$, yukarıdaki gibi boşluğun sağ alt köşeye uzaklığı olsun. $\operatorname{inv} + d$ sayısının paritesi bir değişmezdir. $\operatorname{inv} + d$ tek sayı olan bir konum çözülemez.
:::

::: proof
Bir hamle $\operatorname{inv}$ değerini tek sayı kadar, $d$'yi $\pm 1$ kadar değiştirir, bu yüzden $\operatorname{inv} + d$'yi çift sayı kadar değiştirir. Çözülmüş konumda $\operatorname{inv} = 0$ ve $d = 0$'dır. Değişmez testi, yani @prop:ivt-unreachable gereğince, $\operatorname{inv} + d$ tek sayı olan bir konum ona ulaşamaz.
:::

@fig:ivt-opening içinde sağda duran 1880 konumunda 14 ve 15 numaralı taşların yerleri değişmiştir ve boşluk köşesindedir. Listesinde tek bir inversiyon vardır: $(15, 14)$ çifti. $d = 0$ olduğundan $\operatorname{inv} + d = 1$ tek sayıdır. Hiçbir hamle dizisi bunu çözmez.

Teorem, W. W. Johnson ve W. E. Story'nin 1879 tarihli makalesinin ilk yarısıdır [@johnson1879]. İkinci yarı, $\operatorname{inv} + d$ çift olan her konumun çözülebileceğini gösterir. Böylece değişmez, $16!$ konumu eşit büyüklükte iki sınıfa ayırır ve her sınıfın içinde her konum ötekilerin hepsine ulaşır. Kısım 6, böyle bir önermeyi daha küçük olan 8 bulmacası için bir bilgisayar araması ile ispatlar. @exr:ivt-fifteen-solvable ise on beş bulmacası için ispatı ister.

::: check chk:ivt-permutations
1. $2\,4\,1\,3$ ve $4\,3\,2\,1$ listelerinin inversiyonlarını sayın.
2. Bir on beş bulmacası taşları satır satır 15, 14, $\dots$, 1 sırasıyla gösteriyor ve boşluk sağ alt köşede. Çözülebilir mi?
3. $2\,3\,1$ permütasyonunu takasların çarpımı olarak yazın. Kaç takas gerekir ve inversiyonlarının paritesi nedir?
:::
