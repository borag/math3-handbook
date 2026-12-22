---
title: Transfer matrisi yöntemi
source: content/D2-combinatorics/06-transfer-matrix/03-tfm-method.md
source_hash: "f10db5c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğru çizgeyi seçtiğinizde birçok sayma problemi yürüyüş sayma problemine dönüşür. Nesneler adım adım kurulur ve küçük bir bellek, yani durum, hangi adımların sonra gelebileceğine karar verir. Bu kısım çizgeyi kurar, onun için sayma teoremini ispatlar ve üç örnek çözer.

## Ağırlıklı çizgeler ve matrisleri

Ayrıtların bir yönü ve bir ağırlığı olmasına izin veriyoruz. Ağırlıklı yönlü bir çizgenin, durum dediğimiz $1, \dots, m$ köşelerinden oluşan sonlu bir kümesi ve sonlu bir ayrıt kümesi vardır. Her ayrıt bir $i$ durumundan bir $j$ durumuna gider. Burada $j = i$ olabilir ve iki ayrıt aynı durumları birleştirebilir. Her $e$ ayrıtının, bir sayı ya da bir polinom olan bir $w(e)$ ağırlığı vardır. Uzunluğu $n$ olan bir yürüyüş, her ayrıtın bir öncekinin bittiği yerden başladığı $n$ ayrıtlık bir listedir. Yürüyüşün ağırlığı ayrıtlarının ağırlıklarının çarpımıdır ve bir durumdaki uzunluğu 0 olan yürüyüşün ağırlığı 1'dir.

::: definition def:tfm-transfer-matrix (Transfer matrisi)
Durumları $1, \dots, m$ olan ağırlıklı yönlü bir çizgenin **transfer matrisi** (transfer matrix), $a_{ij}$ elemanı $i$'den $j$'ye giden ayrıtların ağırlıklarının toplamı olan $m \times m$ boyutlu $A$ matrisidir.
:::

::: lean def:tfm-transfer-matrix
:::

Her ağırlık 1 olduğunda $a_{ij}$, $i$'den $j$'ye giden ayrıtların sayısıdır. A1'deki bir çizge için her ayrıt, her yöne bir tane olmak üzere iki yönlü ayrıttır ve transfer matrisi komşuluk matrisidir.

::: theorem thm:tfm-transfer (Transfer matrisi teoremi)
$A$, ağırlıklı yönlü bir çizgenin transfer matrisi olsun. $W_{ij}(n)$, $i$'den $j$'ye giden uzunluğu $n$ olan yürüyüşlerin ağırlıklarının toplamı olsun ve $Q(x) = \det(I - xA)$ olsun. O zaman $W_{ij}(n) = (A^n)_{ij}$ olur, dolayısıyla
$$ \sum_{n \ge 0} W_{ij}(n) x^n = \frac{(-1)^{i+j} \det (I - xA)_{(j,i)}}{Q(x)} , $$
ve başlangıcı işaretlenmiş, uzunluğu $n \ge 1$ olan kapalı yürüyüşlerin ağırlıkları toplamının üreteç fonksiyonu $-x Q'(x)/Q(x)$ olur.
:::

::: proof
İlk iddia, @thm:walks gibi, $n$ üzerinden tümevarımla ispatlanır. $i$'den $j$'ye giden uzunluğu $n + 1$ olan bir yürüyüş, $i$'den bir $l$'ye giden uzunluğu $n$ olan bir yürüyüş ile $l$'den $j$'ye giden bir ayrıttan oluşur. Ağırlığı, bunların ağırlıklarının çarpımıdır. Sabit bir $l$ için bu ağırlıkların toplamı, dağılma özelliğine göre $W_{il}(n) \, a_{lj}$ olur. Bu yüzden $W_{ij}(n + 1) = \sum_l W_{il}(n) a_{lj}$ olur ve bu, $A^n A$ matrisinin $(i, j)$ elemanıdır. Geri kalanı @prop:tfm-cramer-entries ve @thm:tfm-cycle-trace ile gelir.
:::

::: lean thm:tfm-transfer
:::

Bir nesne kümesini üç adımda sayan yönteme **transfer matrisi yöntemi** (transfer matrix method) denir. Önce durumları seçin: boyutu $n$ olan her nesne durum çizgesinde uzunluğu $n$ olan bir yürüyüş olsun ve her yürüyüş tek bir nesne olsun. Sonra, başka bir parametreyi kaydeden bir ağırlıkla transfer matrisini yazın. Son olarak üreteç fonksiyonu @thm:tfm-transfer ile okuyun. Nesneler çoğu zaman bir $S$ durum kümesinde başlayıp bir $T$ kümesinde biten yürüyüşlerdir. O zaman üreteç fonksiyon, $(I - xA)^{-1}$ matrisinin $i \in S$ ve $j \in T$ olan $(i, j)$ elemanlarının toplamıdır. Bu, $\mathbf{u}^{\mathsf T} (I - xA)^{-1} \mathbf{v}$ ifadesidir. Burada sıfır ve birlerden oluşan $\mathbf{u}$ ve $\mathbf{v}$ vektörleri $S$ ve $T$'yi işaretler.

## Yan yana iki 1 içermeyen kelimeler

$a_n$, 0 ve 1 harflerinden oluşan, uzunluğu $n$ olan ve hiçbir iki 1'in yan yana olmadığı kelimelerin sayısı olsun. D1, bir indirgeme bağıntısıyla $a_n = F_{n+2}$ buldu (@exr:rec-no-adjacent-ones). Aynı sayımı şimdi bir transfer matrisiyle yapalım. Bir kelimenin durumu, son harfidir. 0'dan sonra iki harften birini yazabilirsiniz, 1'den sonra ise yalnızca 0 yazabilirsiniz. @fig:tfm-state-graph içindeki resim çizgeyi ve matrisini gösteriyor.

::: figure fig:tfm-state-graph {fig=d2-tfm-state-graph width=0.8}
Yan yana iki 1 içermeyen kelimelerin durumları, son harf olan 0 ve 1'dir. Renkli ayrıtlar 1 yazan adımlardır. Transfer matrisinin satırları $(1, 1)$ ve $(1, 0)$'dır ve 01001 kelimesi durumlar arasında $0, 1, 0, 0, 1$ yürüyüşüdür.
:::

Uzunluğu $n \ge 1$ olan bir kelime, ilk harfi ve ardından o durumdan başlayan uzunluğu $n - 1$ olan bir yürüyüştür. Bu yüzden $\mathbf{u} = (1, 1)$ ile şunu buluruz:
$$ \sum_{n \ge 1} a_n x^n = x \, \mathbf{u}^{\mathsf T} (I - xA)^{-1} \mathbf{u} = \frac{x \bigl(1 + x + x + (1 - x)\bigr)}{1 - x - x^2} = \frac{2x + x^2}{1 - x - x^2} . $$
Katsayılar $2, 3, 5, 8, \dots$ olur ve matrisin tersi, @sec:tfm-walks kısmında bulduğumuz matristir.

## Bir yolun ve bir döngünün boyamaları

Bir çizgenin $q$ renkle uygun boyaması, her ayrıtın iki ucu farklı renkte olacak biçimde her köşeye bir renk verir. $v_1, \dots, v_n$ yolu için $c_1, c_2, \dots, c_n$ renkleri, renklerin iki rengin farklı olduğunda birleştirildiği $K_q$ çizgesinde uzunluğu $n - 1$ olan bir yürüyüş oluşturur. Bu yüzden transfer matrisi $A = J - I$ olur. Burada $J$, birlerden oluşan $q \times q$ matristir. Yolun boyama sayısı $A^{n-1}$ matrisinin elemanlarının toplamıdır ve $A$'nın her satırının toplamı $q - 1$ olduğundan bu toplam $q (q - 1)^{n-1}$ olur.

$n \ge 3$ olan bir $C_n$ döngüsü, $v_n v_1$ ayrıtını ekler. Şimdi renkler, başlangıcı işaretlenmiş (başlangıç $v_1$'in rengidir) uzunluğu $n$ olan kapalı bir yürüyüş oluşturur. @fig:tfm-cycle-colourings içindeki resim böyle bir boyamayı ve yürüyüşünü çiziyor.

::: figure fig:tfm-cycle-colourings {fig=d2-tfm-cycle-colourings width=0.9}
Solda: $C_5$ döngüsünün, işaretli $v_1$ köşesinden başlayan, üç renkle uygun bir boyaması. Sağda: aynı boyama, üç rengin üçgeninde uzunluğu 5 olan kapalı bir yürüyüş olarak. 30 boyamanın her biri böyle bir yürüyüştür.
:::

@thm:tfm-transfer gereğince boyama sayısı $\operatorname{tr}(A^n)$ olur ve bunu $Q(x) = \det(I - x(J - I))$ ifadesinden buluruz. $J$ matrisinin özdeğerleri, birler vektörü üzerinde bir kez $q$ ve elemanlarının toplamı 0 olan vektörler, yani $q - 1$ boyutlu bir uzay üzerinde 0'dır. Bu yüzden $A = J - I$ matrisinin özdeğerleri bir kez $q - 1$ ve $q - 1$ katlılıkla $-1$ olur ve şunlar geçerlidir:
$$ Q(x) = \bigl(1 - (q - 1)x\bigr)(1 + x)^{q-1} , \qquad \frac{-x Q'(x)}{Q(x)} = \frac{(q - 1)x}{1 - (q - 1)x} - \frac{(q - 1)x}{1 + x} . $$
$x^n$'nin katsayısı, $C_n$ için uygun boyamaların sayısını verir:
$$ \operatorname{tr}(A^n) = (q - 1)^n + (-1)^n (q - 1) . $$ {#eq:tfm-cycle-colourings}
$q = 3$ ve $n = 5$ için bu $32 - 2 = 30$ eder. Bir yol ile bir döngü yalnız bir ayrıtla farklıdır ve $(-1)^n (q - 1)$ terimi, kapatan ayrıt için yapılan düzeltmedir.

## Öbeklerinin uzunluğu tek sayı olan kelimeler

Bir kelimenin öbeği, eşit harflerden oluşan maksimal bir bloktur; örneğin 0001101 kelimesinin öbekleri 000, 11, 0 ve 1'dir. 0 ve 1 harflerinden oluşan, uzunluğu $n$ olan kaç kelimenin bütün öbeklerinin uzunluğu tek sayıdır? Burada son harf yeterli bir bellek değildir: 00'dan sonra bir 0 daha yazmanız gerekir. Bu yüzden durum, son harf ile son öbeğin uzunluğunun paritesinden oluşan çifttir. Bu, dört durum verir: $(0, \text{tek})$, $(0, \text{çift})$, $(1, \text{tek})$ ve $(1, \text{çift})$. $(0, \text{tek})$ durumundan bir 0 ile $(0, \text{çift})$ durumuna veya bir 1 ile $(1, \text{tek})$ durumuna gidebilirsiniz. $(0, \text{çift})$ durumundan ise yalnızca bir 0 ile $(0, \text{tek})$ durumuna gidebilirsiniz. 1'li durumlar da aynı biçimde davranır.

Bir kelime, son öbeğinin uzunluğu 1, yani tek sayı olan bir durumda başlar ve son öbeğinin uzunluğu tek sayı olan bir durumda bitmelidir. Durumlar yukarıdaki sırayla alınınca başlangıcı ve sonu işaretleyen vektörlerin ikisi de $\mathbf{u} = (1, 0, 1, 0)$ olur ve @alg:tfm-faddeev, $\det(I - xA) = 1 - 3x^2 + x^4$ verir. Üreteç fonksiyon şudur:
$$ x \, \mathbf{u}^{\mathsf T} (I - xA)^{-1} \mathbf{u} = \frac{2x (1 + x - x^2)}{(1 - x - x^2)(1 + x - x^2)} = \frac{2x}{1 - x - x^2} , $$
yani sayı $2 F_n$'dir. Determinantın sadeleşen bir çarpanı vardır. Bu sık görülür ve daha küçük bir durum çizgesi indirgenmiş biçimi doğrudan verirdi. Burada nedeni bir eşlemedir. Öbeklerinin uzunluğu tek sayı olan bir kelime, ilk harfi ve öbeklerinin uzunluklarının listesi ile verilir. Bu liste, toplamı $n$ olan tek sayılardan oluşur. Bu tür listelerin sayısı $b_n$ olsun. Son terimi 1 olanlar $b_{n-1}$ tanedir. Son terimi en az 3 olanlar ise bu terimden 2 çıkarıldığında $n - 2$ için olan listelere dönüşür. Bu yüzden $b_1 = b_2 = 1$ ile $b_n = b_{n-1} + b_{n-2}$ olur ve $b_n = F_n$ bulunur.

::: check chk:tfm-method
1. 0, 1 ve 2 harflerinden oluşan ve yan yana hiçbir iki harfin eşit olmadığı kelimelerin transfer matrisini yazın ve uzunluğu 4 olanları sayın.
2. $C_6$ döngüsünün 4 renkle kaç uygun boyaması vardır?
3. Bütün öbeklerinin uzunluğu tek sayı olan, 4 harfli 6 kelimeyi listeleyin.
:::
