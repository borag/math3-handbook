---
title: Tümevarımla ispatlar
source: content/F1-proofs/07-induction/02-induction-proofs.md
source_hash: "4cb0d5d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul öğretmeni bir keresinde sınıfı meşgul etmek için öğrencilerden 1'den 100'e kadar olan sayıları toplamalarını istedi. Dokuz yaşındaki bir çocuk, Carl Friedrich Gauss, cevabı hemen yazdı: 5050. Hikâye pek çok biçimde anlatılır ve cevabı bulmanın bir yolu bir resimdir. $1, 2, \dots, n$ kareden oluşan sütunlarla bir merdiven yapın. Bu merdivenin ters çevrilmiş ikinci bir kopyası birincinin üstüne oturur ve ikisi, @fig:gauss-staircase içindeki gibi, $n$ çarpı $n + 1$ karelik bir dikdörtgen oluşturur. Böylece toplamın iki katı $n(n + 1)$ olur ve $n = 100$ için toplam $100 \cdot 101 / 2 = 5050$ eder.

::: figure fig:gauss-staircase {fig=f1-gauss-staircase width=0.4}
$n = 5$ için: boyalı merdiven $1 + 2 + 3 + 4 + 5$ kareden oluşur, beyaz merdiven ise aynı merdivenin ters çevrilmiş hâlidir. Birlikte $5 \cdot 6 = 30$ karelik bir dikdörtgeni doldururlar, bu yüzden $1 + 2 + 3 + 4 + 5 = 15$.
:::

Resim ikna eder ama $n$'nin yalnızca bir değerini gösterir. Tümevarım onu her $n$ için bir ispata dönüştürür. Bu kısımda önce toplamlar için formüller, sonra eşitsizlikler, sonra bölünebilme olguları ve döşemelerle ilgili bir olgu ispatlanır. Kısım, bu tür ispatları yazmak için bir şablonla biter.

## Toplamlar

::: proposition prop:gauss-sum (İlk n sayının toplamı)
Her $n \geq 1$ için,
$$ 1 + 2 + \dots + n = \frac{n(n + 1)}{2} . $$
:::

::: proof
$n = 1$'den başlayan tümevarımı kullanırız (@cor:ind-start-at-m). $P(n)$, önermedeki eşitlik olsun.

Başlangıç adımı. $n = 1$ için sol taraf 1, sağ taraf $1 \cdot 2 / 2 = 1$'dir.

Tümevarım adımı. $k \geq 1$ olsun ve $1 + 2 + \dots + k = k(k + 1)/2$ olduğunu varsayalım. Her iki tarafa $k + 1$ ekleyelim:
$$ 1 + 2 + \dots + k + (k + 1) = \frac{k(k + 1)}{2} + (k + 1) = \frac{k(k + 1) + 2(k + 1)}{2} = \frac{(k + 1)(k + 2)}{2} . $$
Bu, $P(k + 1)$'dir. Tümevarımla, $P(n)$ her $n \geq 1$ için doğrudur.
:::

::: lean prop:gauss-sum
:::

Tümevarım adımının, toplamlarla ilgili ispatların çoğunda yeniden görülen bir örüntüsü vardır. $k + 1$'e kadar olan toplam, $k$'ye kadar olan toplamın bir terim fazlasıdır. Tümevarım hipotezi $k$'ye kadar olan toplamın yerine onun formülünü koyar, sonra cebir sonucu $k + 1$ için formülün biçimine getirir. Cebire başlamadan önce hedef $P(k + 1)$'i yazın, böylece cebirin nereye varması gerektiğini bilirsiniz.

::: example ex:ind-odd-sum (Tek sayıların toplamı)
@sec:natural-numbers kısmındaki örüntüyü ispatlayalım: her $n \geq 1$ için,
$$ 1 + 3 + 5 + \dots + (2n - 1) = n^2 . $$
Başlangıç adımı: $n = 1$ için iki taraf da 1'dir. Tümevarım adımı: $k \geq 1$ olsun ve $1 + 3 + \dots + (2k - 1) = k^2$ olduğunu varsayalım. Sonraki tek sayı $2(k + 1) - 1 = 2k + 1$'dir ve
$$ 1 + 3 + \dots + (2k - 1) + (2k + 1) = k^2 + 2k + 1 = (k + 1)^2 . $$
Bu, $k + 1$ için iddiadır. @fig:odd-squares içindeki resim adımı gösteriyor: $2k + 1$ tek sayısı, kenarı $k$ olan bir kareyi kenarı $k + 1$ olan bir kareye çeviren bir L biçimidir.
:::

::: figure fig:odd-squares {fig=f1-odd-squares width=0.38}
L biçimleri olarak tek sayılar. $2k + 1$ kareli L biçimi, $k$ çarpı $k$ karelik bir kareyi $(k + 1)$ çarpı $(k + 1)$ karelik bir kareye sarar, bu yüzden $1 + 3 + 5 + 7 + 9 = 5^2$.
:::

Sıradaki toplam, bileşik faizin, devirli ondalık gösterimlerin ve bir uzaklığın tekrar tekrar yarıya bölünmesinin arkasındaki toplamdır.

::: proposition prop:finite-geometric-sum (Sonlu geometrik toplam)
$r$, $r \neq 1$ olan bir gerçek sayı olsun. Her $n \in \mathbb{N}$ için,
$$ 1 + r + r^2 + \dots + r^n = \frac{r^{n+1} - 1}{r - 1} . $$
:::

::: proof
Başlangıç adımı. $n = 0$ için sol taraf $1$'dir ve $r \neq 1$ olduğundan sağ taraf $(r - 1)/(r - 1) = 1$'dir.

Tümevarım adımı. $k \in \mathbb{N}$ olsun ve formülün $k$ için doğru olduğunu varsayalım. O zaman
$$ 1 + r + \dots + r^k + r^{k+1} = \frac{r^{k+1} - 1}{r - 1} + r^{k+1} = \frac{r^{k+1} - 1 + r^{k+2} - r^{k+1}}{r - 1} = \frac{r^{k+2} - 1}{r - 1} , $$
bu da $k + 1$ için formüldür. Tümevarımla, formül her $n \in \mathbb{N}$ için doğrudur.
:::

$r = 2$ için önerme $1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1$ verir. $r = \tfrac12$ için $1 + \tfrac12 + \dots + \tfrac{1}{2^n} = 2 - \tfrac{1}{2^n}$ verir. Bu sayı, $n$ ne kadar büyük olursa olsun, her $n$ için 2'den küçüktür. Her dakikada kalan yolun yarısını kat eden bir koşucu bitiş çizgisini hiçbir zaman geçemez.

## Eşitsizlikler

Tümevarım eşitsizlikleri de aynı biçimde ispatlar. Fark şudur: tümevarım adımında bir eşitlikler zinciri yerine bir eşitsizlikler zinciri vardır ve zincirin her halkası bir gerekçe ister.

::: proposition prop:bernoulli-inequality (Bernoulli eşitsizliği)
$x$, $x \geq -1$ olan bir gerçek sayı olsun. Her $n \in \mathbb{N}$ için,
$$ (1 + x)^n \geq 1 + nx . $$
:::

::: proof
Başlangıç adımı. $n = 0$ için iki taraf da 1'dir.

Tümevarım adımı. $k \in \mathbb{N}$ olsun ve $(1 + x)^k \geq 1 + kx$ olduğunu varsayalım. $x \geq -1$ olduğundan $1 + x$ sayısı en az 0'dır, bu yüzden tümevarım hipotezinin iki tarafını eşitsizliğin yönünü değiştirmeden onunla çarpabiliriz:
$$ (1 + x)^{k+1} = (1 + x)^k (1 + x) \geq (1 + kx)(1 + x) = 1 + (k + 1)x + kx^2 \geq 1 + (k + 1)x . $$
Son adımda $kx^2 \geq 0$ kullanılır. Bu, $k + 1$ için iddiadır.
:::

İspat, $x \geq -1$ varsayımını bir yerde kullanır: bir eşitsizliği $1 + x$ ile çarparken. Bu varsayım olmadan önerme yanlış olabilir: $x = -3$ ve $n = 5$ için sol taraf $(-2)^5 = -32$, sağ taraf $1 - 15 = -14$'tür.

## Bölünebilme

Bir $a$ tam sayısının bir $b$ tam sayısını böldüğünü hatırlayın: bu, bir $m$ tam sayısı için $b = am$ olması demektir. Bölüm 8 bu bağıntıyı inceler. Burada bağıntı, üçüncü türden bir tümevarım ispatı verir.

::: example ex:ind-divisibility (Bir bölünebilme olgusu)
Her $n \in \mathbb{N}$ için 3'ün $4^n - 1$'i böldüğünü ispatlayalım. İlk değerler $0, 3, 15, 63, 255$'tir ve her biri 3'ün katıdır.

Başlangıç adımı: $4^0 - 1 = 0 = 3 \cdot 0$.

Tümevarım adımı: $k \in \mathbb{N}$ olsun ve bir $m$ tam sayısı için $4^k - 1 = 3m$ olduğunu varsayalım. $4^{k+1} - 1$'i, içinde $4^k - 1$ ifadesi olacak biçimde yazarız:
$$ 4^{k+1} - 1 = 4 \cdot 4^k - 1 = 4(4^k - 1) + 3 = 4 \cdot 3m + 3 = 3(4m + 1) . $$
Demek ki 3, $4^{k+1} - 1$'i böler.
:::

## Bir döşeme

Tümevarım yalnızca formüller için değildir. $2^n$ çarpı $2^n$ karelik bir tahta alın ve herhangi bir yerden bir kareyi çıkarın. Geri kalanı, üç kareli L biçimli parçalarla, yani L-trominolarla, üst üste binmeden ve boşluk bırakmadan kaplayabilir misiniz?

::: proposition prop:ind-tromino (Tromino döşemeleri)
Her $n \geq 1$ için ve $2^n$ çarpı $2^n$ karelik bir tahtanın her karesi için, bu kare çıkarılmış tahta L-trominolarla döşenebilir.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $P(n)$ şu önerme olsun: “$2^n$ çarpı $2^n$ karelik tahtanın her karesi için, bu kare çıkarılmış tahta döşenebilir”.

Başlangıç adımı. Bir karesi çıkarılmış 2 çarpı 2 karelik bir tahta, bir L-trominodur.

Tümevarım adımı. $k \geq 1$ olsun ve $P(k)$'yi varsayalım. Bir karesi çıkarılmış, $2^{k+1}$ çarpı $2^{k+1}$ karelik bir tahta alın. Tahtayı $2^k$ çarpı $2^k$ karelik dört çeyreğe bölün. Çıkarılan kare çeyreklerden birindedir. Tahtanın merkezine bir tromino, diğer üç çeyreğin her birinden merkeze komşu köşedeki bir kareyi örtecek biçimde yerleştirin. Şimdi dört çeyreğin her biri, bir karesi eksik ya da örtülü olan $2^k$ çarpı $2^k$ karelik bir tahtadır. Tümevarım hipotezine göre her çeyrek döşenebilir. Dört döşeme ve merkezdeki tromino tahtayı döşer. Bu, $P(k + 1)$'i ispatlar.
:::

@fig:tromino-tiling içindeki resim ispatı iş başında gösteriyor. Tümevarım hipotezi, dört farklı yerdeki delikler için dört kez kullanılır. $P(n)$'nin “her kare için” demesinin nedeni budur. Sabit bir köşedeki bir delik hakkında daha zayıf bir önerme, çeyreklere gerekeni vermezdi, çünkü deliklerinin üçü tahtanın merkezindedir. Burada daha güçlü bir önerme daha zayıf bir önermeden daha kolay ispatlanır, çünkü daha güçlü bir tümevarım hipotezi verir.

::: figure fig:tromino-tiling {fig=f1-tromino-tiling width=1.0}
Bir karesi çıkarılmış (siyah) tahtaların döşemeleri. (b) 4 çarpı 4 karelik tahta dört çeyreğe bölünür. Merkezdeki boyalı tromino, deliği olmayan her çeyrekte bir kareyi örter ve her çeyrek artık (a) durumudur. (c) 8 çarpı 8 karelik tahta (b)'yi dört kez kullanır. $2^n$ çarpı $2^n$ karelik tahta $(4^n - 1)/3$ tromino ister ve @ex:ind-divisibility bunun bir tam sayı olduğunu gösterir.
:::

## Tümevarımla bir ispat nasıl yazılır

Bir tümevarım ispatını okuyan kişi, parçalarını arama yapmadan görmek ister. Bu bölümdeki her ispatı aynı sırayla yazarız.

1. İspatın tümevarımla olduğunu ve hangi değişken üzerinden yapıldığını söyleyin. İddiadan açıkça anlaşılmıyorsa $P(n)$ önermesini yazın.
2. Başlangıç adımı: $P(0)$'ı ya da iddianın ilk $m$ sayısı için $P(m)$'yi ispatlayın.
3. Tümevarım adımı: “$k \geq m$ olsun ve $P(k)$'yi varsayalım.” $P(k)$'nin ne dediğini yazın. Sonra $P(k + 1)$'i ispatlayın ve tümevarım hipotezini nerede kullandığınızı söyleyin.
4. Sonuç: “Tümevarımla, $P(n)$ her $n \geq m$ için doğrudur.”

Tümevarım adımında $k$ sabit ama keyfî bir sayıdır. Önermeyi tüm $k$ için varsaymayın, çünkü ispatlamak istediğiniz iddia budur.

::: pitfall pit:ind-horses
İşte bütün atların aynı renkte olduğunu söyleyen yanlış bir ispat. $P(n)$ şunu desin: “$n$ atlık her kümede bütün atlar aynı renktedir”. $P(1)$ doğrudur. $P(k)$'yi varsayın ve $h_1, \dots, h_{k+1}$ olmak üzere $k + 1$ atlık bir küme alın. $h_{k+1}$ olmadan $k$ at vardır ve $P(k)$'ye göre hepsi tek renktedir. $h_1$ olmadan da $k$ at vardır ve bunlar da tek renktedir. İki grupta da bulunan bir at, iki rengi birbirine bağlar, bu yüzden $k + 1$ atın hepsi tek renktedir.

Adım $k = 1$ için bozulur. İki grup $\{h_1\}$ ve $\{h_2\}$'dir ve @fig:horses-flaw içindeki resimde görüldüğü gibi ortak atları yoktur. “İki grupta da bulunan bir at” akıl yürütmesi $k \geq 2$ gerektirir. Yani tümevarım adımı her $k \geq 2$ için $P(k) \Rightarrow P(k + 1)$'i ispatlar ama $P(1) \Rightarrow P(2)$'yi ispatlamaz ve zincir ilk halkada kopar. Tümevarım adımınızı, kullandığınız en küçük $k$ değerinde deneyin.
:::

::: figure fig:horses-flaw {fig=f1-horses-flaw width=0.8}
Yanlış ispatın iki grubu. (a) Dört atla, $h_4$ olmayan grup (düz çizgi) ve $h_1$ olmayan grup (kesikli çizgi) $h_2$ ve $h_3$'ü paylaşır. (b) İki atla gruplar hiçbir atı paylaşmaz, bu yüzden bir attan iki ata geçen adım bozulur.
:::

::: check chk:ind-proofs
1. @prop:finite-geometric-sum ile $1 + 3 + 9 + \dots + 3^6$ toplamını hesaplayın.
2. Her $n \geq 1$ için $2 + 4 + \dots + 2n = n(n + 1)$ olduğunu tümevarımla ispatlayın. Sonra bunu @prop:gauss-sum önermesinden tümevarım kullanmadan çıkarın.
3. @prop:bernoulli-inequality önermesinin ispatında $x \geq -1$ nerede kullanılıyor?
4. Bir karesi çıkarılmış 16 çarpı 16 karelik bir tahtayı kaç tromino döşer?
:::
