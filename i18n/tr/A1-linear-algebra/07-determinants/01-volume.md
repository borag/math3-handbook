---
title: Alan ve hacim
source: content/A1-linear-algebra/07-determinants/01-volume.md
source_hash: "744f354f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde $\mathbf{u} = (a, b)$ ve $\mathbf{v} = (c, d)$ vektörlerini alın. Bunlar, bir köşesi orijinde olan bir paralelkenarın iki kenarıdır. Alanı nedir? Bölüm 1'de bunu bulmanın bir yolu var. Vektörleri uzaya $(a, b, 0)$ ve $(c, d, 0)$ olarak yerleştirin. Bunların [[cross-product|vektörel çarpımı]] $(0, 0, ad - bc)$ olur ve @prop:cross-orthogonal gereğince uzunluğu alandır. Böylece
$$ \text{alan} = |ad - bc| . $$ {#eq:area-two}
$\mathbf{u} = (3, 1)$ ve $\mathbf{v} = (1, 2)$ için alan $|3 \cdot 2 - 1 \cdot 1| = 5$ olur. Bunu bir resimle kontrol edebilirsiniz: paralelkenar, alanı 12 olan $[0, 4] \times [0, 3]$ dikdörtgeninin içinde durur. Dikdörtgenin paralelkenarın dışında kalan parçaları, alanı $\tfrac32$ olan iki üçgen, alanı 1 olan iki üçgen ve iki birim karedir. Bunların toplamı 7 eder.

## İşaretli alan

$ad - bc$ sayısı alandan fazlasını taşır. İşareti, iki kenarın sırasını söyler. $\mathbf{u}$'yu $\mathbf{v}$'ye doğru $180^\circ$'den küçük açıyla döndürün. Dönüş, $\mathbf{e}_1$'den $\mathbf{e}_2$'ye olduğu gibi saat yönünün tersine ise $ad - bc > 0$ olur. Dönüş saat yönünde ise $ad - bc < 0$ olur. $\mathbf{u}$ ile $\mathbf{v}$'nin yerini değiştirirseniz sayının işareti değişir: $cb - da = -(ad - bc)$. @fig:signed-area, bir paralelkenarı iki sırasıyla gösteriyor.

::: figure fig:signed-area {fig=a1-signed-area width=0.85}
Aynı paralelkenarın iki işareti. (a) $\mathbf{u} = (3, 1)$'den $\mathbf{v} = (1, 2)$'ye dönüş saat yönünün tersinedir ve işaretli alan $3 \cdot 2 - 1 \cdot 1 = 5$'tir. (b) $\mathbf{v}$'den $\mathbf{u}$'ya dönüş saat yönündedir ve işaretli alan $1 \cdot 1 - 2 \cdot 3 = -5$'tir.
:::

İşaret neden dönüşü izler? İki vektörü de aynı açıyla öyle döndürün ki $\mathbf{u}$ pozitif $x$ ekseni boyunca uzansın. Dönüş $ad - bc$ sayısını değiştirmez. Mutlak değeri alandır ve bir dönme alanı korur. Vektörler dönerken sayı sürekli hareket eder, bu yüzden $5$'ten $-5$'e 0'dan geçmeden sıçrayamaz. 0 ise yalnızca yassı bir paralelkenar için olur. Dönüşten sonra $a > 0$ olmak üzere $\mathbf{u} = (a, 0)$ olur ve $ad - bc = ad$ olur. Bu sayı ancak ve ancak $d > 0$ ise, yani $\mathbf{v}$ eksenin üstünde kalıyorsa pozitiftir. O durumda $\mathbf{u}$'dan $\mathbf{v}$'ye dönüş saat yönünün tersinedir. @sec:volume-scaling bu savın her boyut için kesin biçimini verir.

$ad - bc$ sayısına, sıralı $\mathbf{u}$, $\mathbf{v}$ ikilisinin [işaretli alan]{.idx}ı deriz. İşaret bir kusur değildir. İşaretli alanın toplamada düzgün davranmasını sağlayan şey odur. Bunu sonraki kısım gösterir.

## Paralelyüzler

Uzayda üç vektör, kenarları eğik bir kutu oluşturur. $\mathbb{R}^n$ içinde $n$ vektör de aynısını yapar.

::: definition def:parallelepiped (Paralelyüz)
$\mathbf{v}_1, \dots, \mathbf{v}_n$, $\mathbb{R}^n$ içinde vektörler olsun. $\mathbf{v}_1, \dots, \mathbf{v}_n$ üzerindeki **paralelyüz** (parallelepiped), şu noktaların kümesidir:
$$ t_1 \mathbf{v}_1 + t_2 \mathbf{v}_2 + \dots + t_n \mathbf{v}_n \quad \text{koşul: } 0 \le t_i \le 1 \text{, şu değerlerin her biri için: } i . $$
$\mathbf{v}_i$ vektörleri, onun orijindeki [ayrıt]{.idx}larıdır.
:::

::: lean def:parallelepiped
:::

$n = 2$ için paralelyüz, iki vektör üzerindeki paralelkenardır. $n = 1$ için 0'dan $v_1$'e giden doğru parçasıdır. $\mathbf{e}_1, \dots, \mathbf{e}_n$ için paralelyüz, bütün koordinatları 0 ile 1 arasında olan noktaların kümesi olan [birim küp]{.idx}tür. Vektörlerden biri diğerlerinin bir bileşimiyse paralelyüz yassıdır: daha küçük bir uzayda durur, tıpkı iki ayrıtı paralel olan bir paralelkenarın bir doğru üzerinde durması gibi.

$\mathbb{R}^3$ içinde hacmi Bölüm 1 buldu. $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ [[triple-product|karma çarpımı]], işaret farkıyla $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ üzerindeki paralelyüzün hacmidir ve @prop:triple-product bunu koordinatların altı çarpımının toplamı olarak verir. @fig:parallelepiped bir örnek gösteriyor. İşaret yine bir sıradır: $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vektörleri $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ gibi, sağ el kuralının sırasıyla uzanıyorsa pozitiftir.

::: figure fig:parallelepiped {fig=a1-parallelepiped width=0.5}
$\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 2, 0)$ ve $\mathbf{w} = (0.5, 0.5, 1.5)$ üzerindeki paralelyüz. $\mathbf{u}$ ve $\mathbf{v}$ üzerindeki tabanın alanı 4'tür, $\mathbf{w}$'nin tabandan yüksekliği 1.5'tir ve hacim $4 \cdot 1.5 = 6$'dır. Bu, $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ karma çarpımıdır.
:::

::: example ex:area-triangle (Bir üçgenin alanı)
Köşeleri $P = (1, 1)$, $Q = (4, 2)$ ve $R = (2, 5)$ olan üçgenin alanını bulun. $P$'den çıkan iki kenar $\overrightarrow{PQ} = (3, 1)$ ve $\overrightarrow{PR} = (1, 4)$'tür. Bunlar üzerindeki paralelkenarın işaretli alanı $3 \cdot 4 - 1 \cdot 1 = 11$'dir ve üçgen bunun yarısıdır. Alan $\tfrac{11}{2}$'dir. İşaret pozitiftir, yani $P$, $Q$, $R$ köşeleri saat yönünün tersine birbirini izler.
:::

## Hacmin üç özelliği

Her $n$ için $\mathbb{R}^n$ içindeki $n$ vektöre bir işaretli hacim vermek istiyoruz. $ad - bc$ gibi formüller nasıl daha ileri gidileceğini göstermez, bu yüzden bunun yerine özellikleri ararız. İşaretli alan için $D(\mathbf{u}, \mathbf{v}) = ad - bc$ yazın. Üç özellik öne çıkar.

Birincisi, birim karenin alanı 1'dir: $D(\mathbf{e}_1, \mathbf{e}_2) = 1$.

İkincisi, bir kenarı bir $t$ sayısının katına uzatırsak alan $t$ ile çarpılır: $D(t\mathbf{u}, \mathbf{v}) = t\, D(\mathbf{u}, \mathbf{v})$. $t > 0$ için taban $t$ katına çıkar ve yükseklik aynı kalır. $t < 0$ için kenar ayrıca ters döner ve işaret değişir. Aynısı ikinci kenar için de geçerlidir.

Üçüncüsü, iki kenar eşitse paralelkenar yassıdır: $D(\mathbf{u}, \mathbf{u}) = 0$.

Dördüncü bir özellik bunlardan ve sonraki kısmın bir kuralından çıkar ama onu doğrudan da görebilirsiniz. Bir kenara, öbür kenarın bir katını ekleyin. Paralelkenar biçimini değiştirir ama alanını değiştirmez: $D(\mathbf{u}, \mathbf{v} + t\mathbf{u}) = D(\mathbf{u}, \mathbf{v})$. Yeni paralelkenarın tabanı yine $\mathbf{u}$'dur ve $\mathbf{v} + t\mathbf{u}$'nun ucu, $\mathbf{v}$'nin ucundan geçen ve $\mathbf{u}$'ya paralel olan doğru üzerinde durur, bu yüzden yükseklik de aynıdır. @fig:shear-preserves-area bu [kayma]{.idx}yı gösteriyor. Koordinatlarla, $a(d + tb) - b(c + ta) = ad - bc$.

::: figure fig:shear-preserves-area {fig=a1-shear-preserves-area width=0.6}
Kayma alanı korur. $\mathbf{u}$, $\mathbf{v}$ üzerindeki ve $\mathbf{u}$, $\mathbf{v} + t\mathbf{u}$ üzerindeki paralelkenarların tabanı aynı $\mathbf{u}$'dur ve yükseklikleri aynı 2'dir, çünkü $\mathbf{v}$ ile $\mathbf{v} + t\mathbf{u}$'nun uçları $\mathbf{u}$'ya paralel aynı doğru üzerinde durur. İkisinin de alanı 6'dır.
:::

Bir satıra başka bir satırın katını eklemek, yok etmenin ana adımıdır. Demek ki işaretli alan, yok etmenin değiştirmediği bir sayıdır ve determinantın yok etmeyle hesaplanabilmesinin nedeni budur (@sec:by-elimination). Sonraki kısımda kenarları bir matrisin satırları olarak yazıp bu özellikleri, her boyutta determinantın tanımı olarak alacağız.

::: pitfall pit:triangle-half
Determinant, üçgenin değil paralelkenarın alanını verir. İki kenarı $\mathbf{u}$ ve $\mathbf{v}$ olan bir üçgenin alanı bunun yarısıdır. Uzayda $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ üzerindeki dörtyüzlünün hacmi, paralelyüzün hacminin altıda biridir.
:::

::: pitfall pit:sign-order
İşaretli alan, kenarların sırasına bağlıdır. İki işaretli alanı karşılaştırmadan önce kenarları aynı sırayla aldığınızı kontrol edin. Alan için mutlak değeri alın.
:::

::: check chk:volume
1. $(2, 5)$ ve $(1, 3)$ üzerindeki paralelkenarın işaretli alanını, sonra $(1, 3)$ ve $(2, 5)$ üzerindeki paralelkenarın işaretli alanını bulun.
2. Düzlemdeki her $\mathbf{u}$ için $D(\mathbf{u}, 3\mathbf{u}) = 0$ olduğunu gösterin ve paralelkenarı betimleyin.
3. $(1, 0, 0)$, $(0, 2, 0)$ ve $(1, 1, 3)$ üzerindeki paralelyüzün hacmini bulun.
:::
