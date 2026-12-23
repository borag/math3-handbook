---
title: Ortalamalar
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/02-php-averages.md
source_hash: "f3871cc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Güvercin yuvası ilkesinin kutusuz bir biçimi vardır: gerçek sayılar arasında en az ortalama kadar olan bir sayı ve en çok ortalama kadar olan bir sayı vardır (@prop:pig-average). D1 bunu bir çemberin çevresindeki 1'den 10'a kadar olan sayılar için kullandı: bu sayılar arasında toplamı en az 17 olan üç komşu sayı vardır (@ex:pig-circle). Yöntemin iki adımı vardır. Önce büyük olmasını istediğiniz niceliği birkaç sayıdan biri olarak yazın. Sonra bu sayıların toplamını hesaplayın. Çoğu zaman bunu iki yoldan sayarak yaparsınız.

## Bir tahtada yol

::: example ex:php-board (Satranç tahtasında komşular)
$1, 2, \dots, 64$ sayıları bir satranç tahtasının karelerine, her kareye bir sayı gelecek biçimde yazılmıştır. O zaman ortak kenarı olan öyle iki kare vardır ki üzerlerindeki sayıların farkı en az 5'tir.
:::

Ortalamasını aldığımız sayılar, bir yol boyunca farklardır. 1'in karesi $r$ satırında ve $c$ sütununda, 64'ün karesi $r'$ satırında ve $c'$ sütununda olsun. 1'in karesinden $r$ satırı boyunca $c'$ sütununa, oradan da $c'$ sütunu boyunca 64'ün karesine yürüyün. Her adım komşu bir kareye gider ve en çok $7 + 7 = 14$ adım vardır. Yol üzerindeki sayılar $x_0 = 1, x_1, \dots, x_k = 64$ olsun ve $k \le 14$ olsun. Farkların toplamı şudur:
$$ (x_1 - x_0) + (x_2 - x_1) + \dots + (x_k - x_{k-1}) = x_k - x_0 = 63 . $$
Yani bir fark en az ortalama kadardır: $63/k \ge 63/14 = 4.5$. Tam sayıların farkı en az 4.5 ise en az 5'tir ve bu farkın iki karesi komşudur. @fig:php-board bir tahtayı gösteriyor.

::: figure fig:php-board {fig=d11-php-board}
1'den 64'e kadar olan sayılar bir satranç tahtasında rastgele sırayla. Gölgeli yol 1'den başlar, satırı boyunca gider, sonra 64'ün sütunundan aşağı iner ve 6 adım sürer. Farklarının toplamı 63'tür, bu yüzden bunlardan biri en az $63/6$'dır. Ok, 12'den 57'ye giden en büyük farkı gösterir.
:::

Yol kısadır, çünkü iki karenin satırını ve sütununu kullanır. Daha uzun bir yol daha zayıf bir sınır verirdi. $n \times n$ bir tahtada aynı argüman, en az $(n^2 - 1)/(2n - 2) = (n + 1)/2$ olan bir fark verir. Sayıları satır satır yazmak, bir sayı ile altındaki sayı arasında tam olarak $n$ olan en büyük farkı verir. Yani $n = 8$ için gerçek değer 5 ile 8 arasındadır. @exr:php-board-n bunun 8 olduğunu, bakılacak anı daha akıllıca seçerek ispatlar.

## Bir çemberin çevresindeki toplamlar

Ortalamalar bize iyi bir yer verir. Bazen aynı anda birçok bakımdan iyi olan bir yere ihtiyacımız olur. Sıradaki lemma, bir çember üzerinde, kendisinden başlayınca bütün kısmi toplamların pozitif olduğu bir başlangıç noktası bulur.

::: lemma lem:php-cycle (Devir lemması)
$a_0, a_1, \dots, a_{n-1}$ bir çemberin çevresindeki, toplamı 1 olan tam sayılar olsun. O zaman $n$ kısmi toplamın
$$ a_s, \quad a_s + a_{s+1}, \quad \dots, \quad a_s + a_{s+1} + \dots + a_{s+n-1} $$
hepsinin pozitif olduğu tek bir $s$ başlangıcı vardır. Burada indisler $n$ modülünde alınır.
:::

::: proof
$P_0 = 0$ olsun ve $k \ge 1$ için $P_k = a_0 + \dots + a_{k-1}$ olsun, burada $a_{k+n} = a_k$ alınır. O zaman her $k$ için $P_{k+n} = P_k + 1$ olur. $s$ başlangıcından itibaren kısmi toplamlar $m = 1, \dots, n$ için $P_{s+m} - P_s$ değerleridir. Yani $m = 1, \dots, n$ için $P_{s+m} > P_s$ ise $s$ iyi bir başlangıçtır.

$L$, $P_0, \dots, P_{n-1}$ değerlerinin en küçüğü olsun ve $s$, $0, \dots, n-1$ arasında $P_s = L$ olan son indis olsun. $s + m \le n - 1$ için $P_{s+m} \ge L$ olur ve $s$, $L$ değerini alan son indis olduğundan $P_{s+m} \ne L$ olur. $s + m \ge n$ için $P_{s+m} = P_{s+m-n} + 1 \ge L + 1$ olur. Yani her iki durumda da $P_{s+m} > P_s$ olur ve $s$ iyi bir başlangıçtır.

$t$, $0, \dots, n-1$ arasında herhangi bir iyi başlangıç olsun. $t < j \le n - 1$ için $P_j > P_t$ olur. $0 \le j < t$ için $P_j + 1 = P_{j+n} > P_t$ olur ve bunlar tam sayı olduğundan $P_j \ge P_t$ olur. Yani $P_t$ en küçük değer $L$'dir ve sonraki hiçbir indis $L$ değerini almaz. Yani $t = s$.
:::

::: lean lem:php-cycle
:::

@fig:php-circle ispatı gösteriyor. Kısmi toplamların yürüyüşü en düşük değerine iki kez ulaşır. Bu ikisinin ikincisinden sonra yürüyüşün sonraki her noktası alçak çizginin üzerinde kalır ve tam bir turdan sonra yürüyüş, başladığından bir basamak yüksekte biter.

::: figure fig:php-circle {fig=d11-php-circle}
Solda: bir çemberin çevresindeki $2, -3, 1, 3, -4, 2, -1, 1$ tam sayıları, üstten başlayıp saat yönünde okunmuş, toplamları 1. Sağda: kısmi toplamları $P_0, \dots, P_8$. En küçük değer $-1$, 2 ve 5. yerlerde alınır. Son en küçük kısmi toplamdan sonraki başlangıç olan 5. yer, sekiz kısmi toplamın hepsinin pozitif olduğu tek başlangıçtır.
:::

Lemma, Bölüm 4'teki gibi bir ekstremal seçimdir ve güvercin yuvası ilkesi onun sayımında gizlenir. $n$ başlangıç $n$ yürüyüş verir ve bunlardan yalnızca biri pozitif kalır. Lemma yolları ve ağaçları sayar. @exr:php-cycle-count onu, kısmi toplamları pozitif kalan $+1$ ve $-1$ dizilerini saymak için kullanır. Aynı ispat, gerçek sayıların toplamlarıyla, sıradaki bulmacayı çözer.

::: example ex:php-gas (Benzin istasyonları)
Dairesel bir yolun çevresinde benzin istasyonları vardır. Hepsi birlikte bir arabanın bir tam turu için tam yetecek kadar benzin tutar. O zaman deposu boş olan bir araba istasyonlardan birinden başlayabilir, geçtiği her istasyonda depoyu doldurabilir ve tam bir tur atabilir. $a_i$, $i$ istasyonundaki benzinden $i + 1$ istasyonuna ulaşmak için gereken benzin çıkarılmış hâli olsun. $a_i$ sayılarının toplamı 0'dır ve $s$'den başlayan araba, $s$'den itibaren bütün kısmi toplamlar en az 0 olduğunda hiç benzinsiz kalmaz. Son en küçük kısmi toplamdan sonraki başlangıç işe yarar: bunu @lem:php-cycle ispatı, $>$ yerine $\ge$ konarak gösterir.
:::

## Kızlar ve erkeklerin tablosu

Sıradaki problem 2001 olimpiyatının üçüncü problemiydi. İspatı iki kez, tablonun satırları ve sütunları üzerinden ortalama alır.

::: proposition prop:php-common-problem (IMO 2001, Problem 3)
Yirmi bir kız ve yirmi bir erkek bir yarışmaya katıldı. Her yarışmacı en çok altı problem çözdü. Her kız ve her erkek için, ikisinin de çözdüğü en az bir problem vardı. O zaman en az üç kızın ve en az üç erkeğin çözdüğü bir problem vardır [@imo2001].
:::

@fig:php-grid içindeki gibi, her kız için bir satırı ve her erkek için bir sütunu olan bir tablo yapın. $g$ kızı ile $b$ erkeğinin hücresine, ikisinin de çözdüğü bir problemi yazın. Bir problemi, en az üç erkek çözdüyse erkek-ağır, en çok iki erkek çözdüyse erkek-hafif diye adlandırın. Her problem bunlardan biridir.

::: proof
Hiçbir problemin üç kız ve üç erkek tarafından çözülmediğini varsayın. O zaman her erkek-ağır problem en çok iki kız tarafından çözülmüştür.

Bir $g$ kızının satırına bakın. Kız en çok altı problem çözdü. Erkek-hafif bir problem onun satırında en çok iki hücrede görünür, çünkü satırda bu problemin yazılı olduğu her hücre, o problemi çözen bir erkeğe aittir. Tüm problemleri erkek-hafif olsaydı, satırının en çok $6 \cdot 2 = 12$ hücresini doldururlardı ama satırın 21 hücresi var. Yani kız en az bir erkek-ağır problem çözmüştür, en çok beş erkek-hafif problem çözmüştür ve erkek-hafif problemler satırının en çok 10 hücresini doldurur. Diğer en az 11 hücrede erkek-ağır problemler vardır. 21 satır üzerinden, en az $21 \cdot 11 = 231$ hücrede erkek-ağır problemler vardır.

Şimdi aynısını bir $b$ erkeğinin sütunu için yapın. Bir problemi, en az üç kız çözdüyse kız-ağır diye adlandırın. Aynı sayımla, sütunun en az 11 hücresinde kız-ağır problemler vardır. Kız-ağır bir problemi en çok iki erkek çözmüştür, bu yüzden o problem erkek-hafiftir. 21 sütun üzerinden, en az 231 hücrede erkek-hafif problemler vardır.

Bir hücrede bir problem vardır ve bu problem hem erkek-ağır hem erkek-hafif olamaz. Yani tabloda en az $231 + 231 = 462$ hücre vardır. Oysa tabloda $21 \cdot 21 = 441$ hücre var. Bu çelişki iddiayı ispatlar.
:::

::: figure fig:php-grid {fig=d11-php-grid}
@prop:php-common-problem ispatındaki 21 kız ve 21 erkeğin tablosu. Gölgeli bir hücre, en az üç erkeğin çözdüğü bir problemi tutar. Her satırın en az 11 gölgeli hücreye ihtiyacı vardır ve bu durumda bir sütunda ortalama yalnızca 10 beyaz hücre vardır. Her sütunun, üç kızın çözdüğü problemlerin bulunduğu en az 11 hücreye ihtiyacı vardır ve bunlar beyaz olmalıdır.
:::

Resim sayımı gösteriyor. Satırların sayımı tablonun yarısından fazlasının gölgeli olduğunu, sütunların sayımı yarısından fazlasının beyaz olduğunu gösterir. 21 sayısı tam yetecek kadar büyüktür, hiç payı yoktur: bir satırın hafif problemlerine en çok $5 \cdot 2 = 10$ hücre ayrılınca en az $21 - 10 = 11$ hücre kalır ve $11 > 21/2$ olur.

İspat doğrudan ortalama almadı. Her satırda küçük bir güvercin yuvası adımıyla bir alt sınır buldu: ikişer erkeği kapsayan altı problem yalnızca on iki erkeği kapsar. Sonra sınırları satırlar üzerinden topladı. Yerel bir sayımın toplanması biçimindeki bu yapı, Bölüm 6'daki iki yoldan saymada geri döner.

::: check chk:php-averages
1. $1, \dots, 9$ sayılarını $3 \times 3$ bir tahtaya, komşuların en büyük farkı olabildiğince küçük olacak biçimde yerleştirin. Yol argümanı bu tahta için ne veriyor?
2. Bir çemberin çevresindeki $1, -2, 1, 1$ tam sayıları için kısmi toplamları ve @lem:php-cycle içindeki iyi başlangıcı bulun.
3. @prop:php-common-problem ispatında, her yarışmacının en çok altı problem çözdüğü bilgisi nerede, 21 erkek olduğu bilgisi nerede kullanıldı?
:::
