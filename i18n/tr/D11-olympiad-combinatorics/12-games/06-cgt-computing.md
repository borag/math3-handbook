---
title: Grundy değerlerini hesaplamak
source: content/D11-olympiad-combinatorics/12-games/06-cgt-computing.md
source_hash: "bc85d60f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sprague-Grundy teoremi bir oyunu bir sayı listesine dönüştürür. Bu teoremi kullanmak için değerleri bulmamız gerekir ve çoğu oyun için bilinen bir formül yoktur. Bu kısım üç yaygın durumu gösteriyor. Bir çıkarma oyununun değerleri her zaman bir periyotla tekrar eder. Kayles oyununun değerleri, uzun ve düzensiz bir başlangıçtan sonra tekrar eder. Wythoff oyununun P-konumları altın oranlı bir formülü izler, ama değerlerin kendisi izlemez.

## Çıkarma oyunları periyodiktir

Kısım 1'de $S = \{1, 3, 4\}$ ile verilen çıkarma oyununun P-konumları 7 periyoduyla tekrar ediyordu. Değerler de tekrar eder: $0, 1, 0, 1, 2, 3, 2$ ve sonra yine aynıları. Sonraki lemma, her sonlu $S$ için değerlerin bir noktadan sonra tekrar ettiğini gösterir.

::: lemma lem:cgt-subtraction-period (Çıkarma oyunları periyodiktir)
$S$ pozitif tam sayılardan oluşan sonlu ve boş olmayan bir küme olsun ve $m$ onun en büyük elemanı olsun. $S$ ile verilen çıkarma oyununun Grundy değerleri bir noktadan sonra periyodiktir: her $n \ge n_0$ için $\mathcal{G}(n + p) = \mathcal{G}(n)$ olacak şekilde $n_0 \ge 0$ ve $p \ge 1$ vardır.
:::

::: proof
Bir yığının en çok $|S|$ seçeneği vardır, bu yüzden @eq:cgt-grundy içindeki mex en çok $|S|$ olur. Dolayısıyla her değer $\{0, 1, \dots, |S|\}$ kümesinde yer alır.

$n \ge 0$ için $w_n$ penceresi $(\mathcal{G}(n), \mathcal{G}(n + 1), \dots, \mathcal{G}(n + m - 1))$ listesi olsun. $n + m$ yığınının seçenekleri $s \in S$ için $n + m - s$ yığınlarıdır ve hepsi $w_n$ penceresinin içindedir. Yani $\mathcal{G}(n + m)$, $w_n$'nin bir fonksiyonudur ve bu fonksiyon her $n$ için aynıdır. Sonuç olarak $w_{n + 1}$ penceresi $w_n$'nin bir fonksiyonudur.

En çok $(|S| + 1)^m$ pencere vardır, bu yüzden güvercin yuvası ilkesi gereğince bir $i < j$ için $w_i = w_j$ olur. $p = j - i$ olsun. Her pencere kendinden öncekinin aynı fonksiyonu olduğu için, $t$ üzerinden tümevarımla her $t \ge 0$ için $w_{i + t} = w_{j + t}$ olur. İlk elemanları karşılaştırmak, her $n \ge i$ için $\mathcal{G}(n + p) = \mathcal{G}(n)$ sonucunu verir.
:::

İspat periyot için büyük bir sınır verir, ama aynı zamanda bir test de verir. Uzunluğu $m$ olan iki pencere birbirine eşit olduğunda, değerler oradan sonra tekrar eder. $S = \{1, 3, 4\}$ için $w_0$ ve $w_7$ pencerelerinin ikisi de $(0, 1, 0, 1)$ olur. Bu yüzden 7 periyodu bütün yığınlar için geçerlidir ve Kısım 1'deki kontrol eksiksizdi. @exr:cgt-sub-25 ve @exr:cgt-grundy-code aynı testi kullanır, @exr:cgt-two-moves ise iki hamleli her oyunun P-konumlarını bulur.

## Kayles

Kayles oyununda $n$ lobut bir sıra hâlinde dizilidir. Bir hamle, bir lobutu ya da yan yana duran iki lobutu devirir. Son lobutu deviren oyuncu kazanır. Bir hamle sırayı iki kısa sıraya bölebilir, bu yüzden bir konum sıraların toplamıdır ve Sprague-Grundy teoremi uygulanır.

$n$ lobutluk bir sıranın değerini $K(n)$ ile gösterin. $t \in \{1, 2\}$ olmak üzere $t$ lobutu deviren bir hamle, $a$ lobutluk bir sıra ve $n - t - a$ lobutluk bir sıra bırakır; burada $0 \le a \le n - t$. Yani şu bağıntı geçerlidir:
$$ K(n) = \operatorname{mex} \{ K(a) \oplus K(n - t - a) : t \in \{1, 2\}, \ 0 \le a \le n - t \} . $$ {#eq:cgt-kayles}
Go fonksiyonu Kayles'in @alg:cgt-grundy algoritmasına verdiği kural budur. $n = 0, 1, \dots, 23$ için ilk değerler şunlardır:
$$ 0, 1, 2, 3, 1, 4, 3, 2, 1, 4, 2, 6, 4, 1, 2, 7, 1, 4, 3, 2, 1, 4, 6, 7 , $$
$n \ge 1$ olan her $K(n)$ pozitiftir, bu yüzden ilk oyuncu her sırayı kazanır. Bunun eşleştirme stratejisiyle kısa bir ispatı da vardır (@exr:cgt-kayles-first). Değerler daha fazlasını söyler: birkaç sıralı bir konumu nasıl kazanacağımızı gösterirler ve eşleştirme stratejisinin gözden kaçırdığı kazandıran hamleleri ortaya çıkarırlar.

@fig:cgt-kayles 11 lobutluk bir sırayı gösteriyor. Burada $K(11) = 6$. Simetrik hamle ortadaki lobutu devirir ve 5'er lobutluk iki sıra bırakır. Resim başka bir kazandıran hamleyi de gösteriyor: 4. ve 5. lobutları devirir, 3 ve 6 lobutluk sıralar bırakır ve $K(3) \oplus K(6) = 3 \oplus 3 = 0$ olur.

::: figure fig:cgt-kayles {fig=d11-cgt-kayles}
Üstte: 11 lobutluk bir sıra. Hamle yan yana duran 4. ve 5. lobutları devirir ve 3 ile 6 lobutluk sıralar bırakır. Altta: $n = 0$'dan $83$'e kadar olan $K(n)$ değerleri, $K(n)$ ve $K(n + 12)$ alt alta gelecek şekilde 12'şerli satırlar hâlinde yazılmıştır. Bir hücrenin değeri, sütununun son satırındaki değerden farklıysa hücre boyalıdır. 14 boyalı hücre vardır ve sonuncusu $n = 70$'tir.
:::

R. K. Guy ve C. A. B. Smith bu değerleri 1956'da hesapladı [@guy1956]. Resimde değerler 12 periyoduna oturur ve bunun sonsuza kadar sürdüğünü ispatladılar: her $n \ge 71$ için $K(n + 12) = K(n)$. Böyle bir önermeyi sonlu bir hesap ispatlayabilir. Nedeni şudur: uzun bir sıra iki sıraya bölünür ve bunlardan en az biri hâlâ uzundur. Bu yüzden periyot yeterince uzun bir aralıkta geçerli olduğunda, sonraki sıraya da taşınır. @exr:cgt-kayles-period testi belirtir ve ispatını ister. examples/D11/grundy içindeki program 2000'e kadar olan değerleri hesaplar ve periyodu bu aralıkta kontrol eder.

Bu türdeki her oyunun periyodik olduğu bilinmiyor. Aynı türden birçok oyun için insanlar milyonlarca değer hesapladı ve periyot bulamadı, ama kimse değerlerin periyodik olmadığını ispatlamadı.

## Wythoff oyunu

Wythoff oyununda iki yığın vardır. Bir hamle, bir yığından istenen pozitif sayıda taşı ya da iki yığından da aynı pozitif sayıda taşı alır. Son taşı alan oyuncu kazanır. Bir konumu $(a, b)$ ikilisi olarak yazarız ve kafesin bir noktası olarak çizeriz. Hamle, @fig:cgt-wythoff resminin sağındaki gibi sola, aşağıya ya da sol aşağıya çapraz gider.

Elle bulunan ilk P-konumları $(0, 0)$, $(1, 2)$, $(3, 5)$, $(4, 7)$, $(6, 10)$ ve $(8, 13)$ ile bunların ayna görüntüleridir. Her ikilide iki bileşenin farkı ikilinin sıra numarası $k$'dir ve küçük bileşen, daha önce kullanılmamış en küçük sayıdır. W. A. Wythoff bu ikililer için bir formülü 1907'de buldu [@wythoff1907]. Formül, @def:golden-ratio içindeki [[golden-ratio|altın oranı]] $\phi = (1 + \sqrt{5})/2$ kullanır; $\phi^2 = \phi + 1$.

::: lemma lem:cgt-beatty (Pozitif tam sayıları dolduran iki dizi)
$a_k = \lfloor k \phi \rfloor$ ve $b_k = \lfloor k \phi^2 \rfloor$ olsun. O zaman $b_k = a_k + k$ olur ve her pozitif tam sayı, $k \ge 1$ için $a_k$ ve $b_k$ sayılarından tam olarak birine eşittir.
:::

::: proof
$\phi^2 = \phi + 1$ ve $k$ tam sayı olduğu için $\lfloor k \phi^2 \rfloor = \lfloor k \phi \rfloor + k$ olur.

İkinci iddia için sayarız. $N \ge 1$ olsun. $\phi$ irrasyonel olduğundan $k \ge 1$ için $k \phi \ne N$ olur. Bu yüzden ancak ve ancak $k \phi < N$, yani $k < N / \phi$ ise $\lfloor k \phi \rfloor < N$ olur. Böyle $\lfloor N / \phi \rfloor$ tane $k \ge 1$ vardır. Aynı biçimde, $k \ge 1$ için $N$'den küçük $\lfloor N / \phi^2 \rfloor$ tane $b_k$ sayısı vardır. Şimdi $1/\phi + 1/\phi^2 = (\phi + 1)/\phi^2 = 1$. $N/\phi$ ve $N/\phi^2$ sayıları irrasyoneldir ve toplamları $N$'dir, bu yüzden kesir kısımlarının toplamı 1'dir. Böylece $N$'den küçük terimlerin sayısı şudur:
$$ \lfloor N / \phi \rfloor + \lfloor N / \phi^2 \rfloor = N - 1 . $$
Bu her $N \ge 1$ için geçerlidir. $N$ ile $N + 1$'i karşılaştırmak, tekrarlarla birlikte sayıldığında $N$'ye eşit tek bir terim olduğunu gösterir.
:::

::: proposition prop:cgt-wythoff (Wythoff oyununun P-konumları)
Wythoff oyununun P-konumları, $k \ge 0$ için $(a_k, b_k)$ ve $(b_k, a_k)$ ikilileridir.
:::

::: proof
$W$ bu ikililerin kümesi olsun. Kısım 1'deki iki koşulu kontrol ederiz. Üç olgu kullanırız. $k$ numaralı ikilinin farkı $b_k - a_k = k$'dir, bu yüzden farklı ikililerin farkları farklıdır. Her pozitif tam sayı, @lem:cgt-beatty gereğince, sıra farkıyla $W$'nin tam olarak bir ikilisinde yer alır. 0 ise yalnızca $(0, 0)$ içinde yer alır.

*$W$'den $W$'ye giden bir hamle yoktur.* $(a_k, b_k)$ konumundan tek bir yığından taş alan bir hamle diğer bileşeni korur. Korunan bileşen pozitifse, $W$ içinde bu bileşeni bu yerde taşıyan tek ikili $(a_k, b_k)$'nin kendisidir. İki yığından da taş alan bir hamle $k$ farkını korur ve $b - a = k$ farkına sahip $W$ ikilisi yine yalnızca $(a_k, b_k)$'dir. $k = 0$ ise hamle yoktur. $(b_k, a_k)$ ikilileri, yığınların yerleri değiştirilmiş aynı durumdur.

*$W$ dışındaki her konumdan $W$ içine giden bir hamle vardır.* $(x, y) \notin W$ olsun. $W$ simetrik olduğu için $x \le y$ varsayabiliriz. $x = 0$ ise $y > 0$ olur ve $y$'nin hepsini alırız. Aksi hâlde $x$, bir $k \ge 1$ için $a_k$ ya da $b_k$'ye eşittir.

- $x = b_k$ ise $y$'yi $a_k$'ye kadar indirin. $a_k < b_k \le y$ olduğu için bu bir hamledir ve $(b_k, a_k)$'ye ulaşır.
- $x = a_k$ ve $y > b_k$ ise $y$'yi $b_k$'ye kadar indirin.
- $x = a_k$ ve $y < b_k$ ise $d = y - x$ olsun. O zaman $0 \le d < k$ olur, yani $a_d < a_k$. İki yığından da $a_k - a_d$ alın. Bu, $(a_d, a_d + d) = (a_d, b_d)$ konumuna ulaşır.

$x = a_k$ ve $y = b_k$ durumu olamaz, çünkü $(x, y) \notin W$.
:::

::: figure fig:cgt-wythoff {fig=d11-cgt-wythoff}
Solda: iki yığını da en çok 20 olan Wythoff oyununun P-konumları. Bunlar, orijinden geçen ve eğimleri $\phi$ ile $1/\phi$ olan iki kesikli doğrunun yakınında yer alır. Sağda: $(6, 5)$ konumu ve üç hamle yönü. İçi boş noktalar P-konumlarıdır. Sola giden hamle $(3, 5)$'e ulaşır ve kazandırır, $(2, 1)$'e giden çapraz hamle de öyle.
:::

Önerme P-konumlarını verir ama diğer değerleri vermez. Wythoff oyununun bir konumu tek bir Nim yığını değildir ve kafesteki Grundy değerleri için bilinen bir formül yoktur. @exr:cgt-wythoff-mex tablonun bir köşesini hesaplar.

::: check chk:cgt-computing
1. $S = \{1, 2, 3\}$ ile verilen çıkarma oyununda 0'dan 8'e kadar olan yığınların değerlerini ve uzunluğu 3 olan iki eşit pencereyi bulun.
2. Kayles değerlerini kullanarak, 4 ve 7 lobutluk iki sıradan oluşan bir konumda kazandıran bir hamle bulun.
3. $k = 6$ ve $k = 7$ için $a_k$ ve $b_k$ değerlerini hesaplayın ve $b_k - a_k = k$ olduğunu kontrol edin.
4. Wythoff oyununda $(4, 6)$ konumundan kazandıran bir hamle bulun.
:::
