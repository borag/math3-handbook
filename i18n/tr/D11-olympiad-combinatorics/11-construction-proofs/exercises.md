---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/11-construction-proofs/exercises.md
source_hash: "3971ebac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cons-kings-seven {level=1}
$7 \times 7$ bir tahtada birbirine saldırmayan en çok kaç şah yerleştirilebileceğini bulun. Bir yerleşim verin ve tahtayı, her biri en çok bir şah içeren parçalara ayırın.
:::

::: exercise exr:cons-rooks-small {level=1}
(a) $6 \times 6$ bir tahtada, boş $3 \times 3$ kare içermeyen, 6 kaleden oluşan barışçıl bir yerleşim bulun. (b) 5 kaleden oluşan hiçbir barışçıl yerleşimin boş bir $3 \times 3$ kare bırakmadığını gösterin. İki maddenin de @prop:cons-rooks ile uyuştuğunu kontrol edin.
:::

::: exercise exr:cons-gray-four {level=1}
@def:cons-gray içindeki $G_4$ kodunu yazın. $t$ yerinden $t + 1$ yerine geçen her adım için hangi bitin değiştiğini bulun. Bitlerin yerlerini sağdan başlayarak 0'dan sayın. Cevabı $t + 1$ sayısının ikili yazılışının sağ ucundaki sıfırların sayısıyla karşılaştırın.
:::

::: exercise exr:cons-de-bruijn-small {level=1}
$0011$ dizisinin 2. mertebeden, $0000100110101111$ dizisinin de 4. mertebeden bir de Bruijn dizisi olduğunu kontrol edin. İkincisi için 16 pencereyi sırayla yazın.
:::

::: exercise exr:cons-egyptian-run {level=1}
@prop:cons-egyptian içindeki açgözlü kuralı $\frac{3}{7}$, $\frac{5}{6}$ ve $\frac{2}{9}$ üzerinde çalıştırın. Her cevabı birim kesirleri toplayarak kontrol edin.
:::

::: exercise exr:cons-coins-seven {level=1}
Madenî paraların değerleri 1, 7 ve 10'dur. Açgözlü kuralın en az sayıda para kullanmadığı en küçük tutarı bulun ve kuralın daha küçük bütün tutarlar için en iyi olduğunu gösterin.
:::

::: exercise exr:cons-gray-formula {level=2}
$G_d$ içinde 0'dan başlayarak $t$ yerindeki kelimenin $t \oplus \lfloor t/2 \rfloor$ sayısının ikili yazılışı olduğunu ispatlayın. Burada $\oplus$ iki sayıyı bit bit birleştirir: $0 \oplus 0 = 1 \oplus 1 = 0$ ve $0 \oplus 1 = 1 \oplus 0 = 1$. ($d$ üzerinden tümevarım kullanın ve $G_{d+1}$ kodunun ikinci yarısındaki yansımadan yararlanın.)
:::

::: exercise exr:cons-de-bruijn-letters {level=2}
$q \ge 2$ ve $k \ge 1$ olsun. Harfleri $\{0, 1, \dots, q - 1\}$ kümesinden gelen, uzunluğu $q^k$ olan ve uzunluğu $k$ olan her kelimenin tam olarak bir kez pencere olarak göründüğü döngüsel bir dizi bulunduğunu gösterin. $q = 3$ ve $k = 2$ için bir tane yazın.
:::

::: exercise exr:cons-de-bruijn-three {level=2}
$000$ ile başlayan 3. mertebeden tam olarak iki de Bruijn dizisi olduğunu gösterin. (Önce dördüncü ve son harfi bulun.)
:::

::: exercise exr:cons-egyptian-split {level=2}
(a) $n \ge 1$ için $\frac{1}{n} = \frac{1}{n + 1} + \frac{1}{n(n + 1)}$ eşitliğini kontrol edin. (b) Her $k \ge 3$ için 1 sayısının, paydaları farklı $k$ birim kesrin toplamı olduğunu gösterin. (c) Bu, $k = 2$ için neden yanlıştır?
:::

::: exercise exr:cons-boxes-finite {level=2}
@prop:cons-boxes içindeki oyunda herhangi bir durumdan başlayın. Her hamle dizisinin sonlu olduğunu gösterin. (@def:mono-lex ve @thm:mono-lex-wellfounded kullanın.)
:::

::: exercise exr:cons-knights {level=2}
$8 \times 8$ bir tahtada birbirine saldırmayan en çok kaç at yerleştirilebileceğini bulun. (Üst sınır için tahtayı $2 \times 4$ hücrelik sekiz parçaya ayırın ve her parçanın hücrelerini ikişer ikişer eşleyin.)
:::

::: exercise exr:cons-stones-small {level=2}
@prop:cons-stones içindeki oyunu, bir $m \ge 1$ tam sayısı için $1 \le x, y \le 4m$ olan $(x, y)$ yerlerinde oynayın. Amy'nin yerleştireceğinden emin olabileceği en çok kırmızı taş sayısını bulun.
:::

::: exercise exr:cons-japanese-four {level=2}
(a) @prop:cons-japanese içindeki örneği $n = 4$ için çizin. 8 ninja yolunu yazın ve her yoldaki kırmızı daireleri sayın. (b) 4 satırlı herhangi bir Japon üçgeni için @lem:cons-ninja-sum ile $S_2$, $S_3$ ve $S_4$ için alt sınırlar bulun ve bir yolun 3 kırmızı daire içerdiğini çıkarın.
:::

::: exercise exr:cons-coins-best {level=2}
Madenî paraların değerleri 1, 2, 5 ve 10'dur. Açgözlü kuralın her tutar için en az sayıda para kullandığını ispatlayın. (En az paralı bir ödeme alın. Bu ödemede en çok bir tane 1'lik, en çok iki tane 2'lik bulunduğunu, iki tane 2'lik ile bir tane 1'liğin birlikte bulunmadığını ve en çok bir tane 5'lik bulunduğunu gösterin.)
:::

::: exercise exr:cons-egyptian-code {level=2 compute=true}
examples/D11/debruijn içindeki `Egyptian` fonksiyonunu kullanın. En sade biçimde olan ve $1 \le p < q \le 50$ koşulunu sağlayan her $p/q$ kesri için açgözlü açılımın terim sayısını bulun. En büyük terim sayısı kaçtır, hangi kesirler ona ulaşır ve bunlardan hangisinin son paydası en büyüktür?
:::

::: exercise exr:cons-fleas {level=3}
Bu, Taejon'da yapılan olimpiyatın 3. problemidir [@imo2000]:

$k$ pozitif bir gerçek sayıdır. $N$, 1'den büyük bir tam sayıdır. Bir doğru üzerine, hepsi çakışık olmayan $N$ nokta konur. Bir hamle şöyle yapılır. Çakışık olmayan herhangi iki $A$ ve $B$ noktasını seçin. $A$'nın $B$'nin sağında olduğunu varsayın. $B$ noktasını, $AB' = kBA$ olacak biçimde $A$'nın sağındaki başka bir $B'$ noktasıyla değiştirin. $k$'nın hangi değerleri için noktaları tekrarlanan hamlelerle istenildiği kadar sağa taşıyabiliriz?
:::

::: exercise exr:cons-caro-wei {level=3}
$G$ bir çizge olsun ve $d(v)$, $v$ köşesinin derecesi olsun. $G$ çizgesinin en az $\sum_v \frac{1}{d(v) + 1}$ köşeli bir bağımsız küme içerdiğini gösterin. Bu sınırın @ex:cons-independent içindeki sınırı verdiğini gösterin ve sınırın daha büyük olduğu bir çizge bulun.
:::

::: exercise exr:cons-line-graph {level=3}
$D_{k+1}$ çizgesinde oklar yönünde giden ve her köşeyi bir kez ziyaret eden bir döngü, $D_{k+1}$ çizgesinin bir Hamilton döngüsüdür. $k$ sıfırla başlayan $k$. mertebeden de Bruijn dizilerinin, $D_{k+1}$ çizgesinin Hamilton döngüleriyle birebir eşleştiğini gösterin. Burada bir döngünün ilk köşesi yoktur. $D_4$ çizgesinin kaç Hamilton döngüsü vardır?
:::

::: exercise exr:cons-prefer-one {level=3}
$k \ge 2$ olsun. $k$ tane sıfır yazın. Sonra harfleri birer birer ekleyin: son $k$ harf daha önce görünmemiş bir kelime oluşturuyorsa 1 ekleyin, değilse ve bu yeni bir kelime veriyorsa 0 ekleyin, aksi hâlde durun. Uzunluğu $k$ olan her kelimenin tam olarak bir kez göründüğünü ve böylece satırın uzunluğunun $2^k + k - 1$ olduğunu ispatlayın. M. H. Martin bu kuralı 1934'te verdi [@martin1934].
:::

::: exercise exr:cons-de-bruijn-count {level=4 source=debruijn1946}
$k$ sıfırla başlayan $k$. mertebeden de Bruijn dizilerinin sayısının $2^{2^{k-1} - k}$ olduğunu gösterin. Formülü $k = 2, 3, 4$ için examples/D11/debruijn programıyla kontrol edin.
:::

::: exercise exr:cons-cape-town {level=4 source=imo2014}
Bu, Cape Town'da yapılan olimpiyatın 5. problemidir [@imo2014]:

<!-- mhb:allow W003 the problem statement is quoted from the IMO -->
Her pozitif $n$ tam sayısı için Cape Town Bankası $\frac{1}{n}$ değerinde madenî paralar basar. Toplam değeri en çok $99 + \frac{1}{2}$ olan, değerleri farklı olmak zorunda olmayan sonlu bir madenî para topluluğu verilsin. Bu topluluğun, her grubun toplam değeri en çok 1 olacak biçimde 100 ya da daha az gruba ayrılabileceğini ispatlayın.
:::

## Konuşalım

- Bu bölümdeki birçok ispat bir algoritmadır. Bir arkadaşınızla bunlardan hangilerini bir bilgisayarda çalıştırabileceğinizi, hangilerinin çok uzun süreceğini ve yavaş bir algoritmanın nesnenin var olduğunu neden yine de ispatladığını konuşun.
- 3. mertebeden de Bruijn dizisini bir arkadaşınıza, masa üzerinde her biri 0 ya da 1 gösteren sekiz kartla öğretin. Arkadaşınızdan çember boyunca sekiz pencereyi okumasını, sonra $D_4$ çizgesinden 4. mertebeden bir dizi kurmasını isteyin.
- Küçük bir proje: @prop:cons-stones içindeki taş oyununu, Ben'in stratejisi ve rastgele seçen bir Amy ile oynayan bir program yazın ve Amy'nin hiçbir zaman 100'den çok taş yerleştiremediğini kontrol edin.
