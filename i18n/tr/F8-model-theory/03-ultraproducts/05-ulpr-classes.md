---
title: Hangi sınıfların aksiyomları vardır
source: content/F8-model-theory/03-ultraproducts/05-ulpr-classes.md
source_hash: "9d1c3fe7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir cümle kümesi, grupların sınıfını ya da karakteristiği 0 olan cisimlerin sınıfını betimler. Hangi yapı sınıflarının böyle bir betimlemesi vardır? Cevap hiçbir cümle anmaz: yapılardan yapılara götüren iki işlem kullanır.

## İki işlem

$\mathcal{L}$-yapılarının bir $\mathcal{C}$ sınıfının elemanlarının her ultraçarpımı, boş olmayan bütün indis kümeleri ve bütün ultrafiltreler için, $\mathcal{C}$ içindeyse $\mathcal{C}$ sınıfına *ultraçarpımlar altında kapalı* denir. $\mathfrak{M} \in \mathcal{C}$ ve $\mathfrak{N} \equiv \mathfrak{M}$ olması $\mathfrak{N} \in \mathcal{C}$ olmasını gerektiriyorsa sınıfa *elemanter denklik altında kapalı* denir. İzomorf yapılar elemanter denktir, dolayısıyla ikinci özellik izomorfizma altında kapalılığı içerir. Bir sınıf, bir cümle kümesinin bütün modellerinin sınıfıysa aksiyomlaştırılabilirdir (@def:dfn-axiomatizable).

::: theorem thm:ulpr-elementary-class (Aksiyomları olan sınıflar)
$\mathcal{L}$-yapılarının bir $\mathcal{C}$ sınıfı, ancak ve ancak ultraçarpımlar ve elemanter denklik altında kapalıysa aksiyomlaştırılabilirdir.
:::

İspat, @fig:ulpr-classes içinde görüldüğü gibi, işlemleri art arda kullanır.

::: figure fig:ulpr-classes {fig=f8-ulpr-classes width=0.9}
$\mathcal{C}$ sınıfının tamamında doğru olan bütün cümleleri sağlayan bir $\mathfrak{M}$ yapısı. $\mathfrak{M}$ içinde doğru olan cümlelerden oluşan her sonlu $\Delta$ kümesi için $\mathcal{C}$'nin, $\Delta$'nın cümlelerinin içinde de doğru olduğu bir $\mathfrak{N}_\Delta$ elemanı vardır. Birinci işlem bu elemanların bir $\mathfrak{N}$ ultraçarpımına, ikincisi $\mathfrak{M}$'ye götürür. Resim elemanlardan yalnızca üçünü gösterir.
:::

::: proof
$\mathcal{C}$, $T$'nin modellerinin sınıfı olsun. Łoś teoremi gereğince $T$'nin modellerinin bir ultraçarpımı $T$'nin bir modelidir. $T$'nin bir modeline elemanter denk olan bir yapı $T$'nin bir modelidir.

Tersine, $\mathcal{C}$ iki işlem altında da kapalı olsun. $T$, $\mathcal{C}$'nin her elemanında doğru olan bütün cümlelerin kümesi olsun. O zaman $\mathcal{C}$'nin bütün elemanları $T$'nin modelleridir. $T$'nin her $\mathfrak{M}$ modelinin $\mathcal{C}$ içinde olduğunu gösteriyoruz.

$I$, $\operatorname{Th}(\mathfrak{M})$'nin sonlu alt kümelerinin kümesi olsun. Her $\Delta \in I$ için $\mathcal{C}$'nin, $\Delta$'nın bütün cümlelerinin doğru olduğu bir elemanı vardır. Aksi hâlde $\Delta$'nın tümel evetlemesinin değillemesi $\mathcal{C}$'nin her elemanında doğrudur. O zaman bu değilleme $T$'ye aittir ve $\mathfrak{M}$ içinde doğrudur; bu, $\Delta \subseteq \operatorname{Th}(\mathfrak{M})$ ile çelişir. Her $\Delta$ için böyle bir $\mathfrak{N}_\Delta$ elemanı seçin.

$\sigma \in \operatorname{Th}(\mathfrak{M})$ için $X_\sigma = \{\Delta \in I : \sigma \in \Delta\}$ olsun. Bu kümelerden alınan herhangi sonlu sayıda kümenin ortak bir elemanı vardır, bu yüzden @lem:lsk-fip gereğince $I$ üzerinde bunların hepsini içeren bir $U$ ultrafiltresi vardır. $\mathfrak{N} = \prod_{\Delta \in I} \mathfrak{N}_\Delta / U$ olsun. $\Delta \in X_\sigma$ için $\sigma$ cümlesi $\mathfrak{N}_\Delta$ içinde doğrudur, dolayısıyla $\sigma$, $\mathfrak{N}$ içinde doğrudur. Demek ki $\mathfrak{N}$, $\operatorname{Th}(\mathfrak{M})$'nin her cümlesini sağlar ve $\mathfrak{N} \equiv \mathfrak{M}$ olur. Şimdi birinci kapalılık özelliği gereğince $\mathfrak{N} \in \mathcal{C}$, ikincisi gereğince $\mathfrak{M} \in \mathcal{C}$ olur.
:::

$\mathcal{C}$ bir öz sınıf olabilir, ama $I$ sonlu cümle kümelerinden oluşan bir kümedir. @thm:mstr-downward gereğince her $\mathfrak{N}_\Delta$'yı en çok $\lvert \mathcal{L} \rvert$ elemanlı seçebiliriz, dolayısıyla bu yapılar da bir kümeden gelir. Boş sınıf iki işlem altında da kapalıdır ve $\neg \exists x \, (x = x)$ onun için bir aksiyomdur.

::: corollary cor:ulpr-finite-axioms (Sonlu sayıda aksiyom)
$\mathcal{C}$, $\mathcal{L}$-yapılarının bir sınıfı ve $\mathcal{C}'$, $\mathcal{C}$ içinde olmayan $\mathcal{L}$-yapılarının sınıfı olsun. O zaman $\mathcal{C}$, ancak ve ancak hem $\mathcal{C}$ hem $\mathcal{C}'$ ultraçarpımlar ve elemanter denklik altında kapalıysa tek bir cümlenin modellerinin sınıfıdır.
:::

::: proof
$\mathcal{C}$, $\sigma$'nın modellerinin sınıfıysa $\mathcal{C}'$, $\neg \sigma$'nın modellerinin sınıfıdır ve teorem ikisine de uygulanır.

Tersine, teorem gereğince $\mathcal{C}$, $T$'nin modellerinin sınıfı ve $\mathcal{C}'$, $T'$'nin modellerinin sınıfı olsun. Hiçbir yapı $T \cup T'$'nin bir modeli değildir. Kompaktlık gereğince $T_0 \cup T'$'nin modeli olmayacak biçimde sonlu bir $T_0 \subseteq T$ vardır. $\sigma$, $T_0$'ın tümel evetlemesi olsun; $T_0$ boşsa $\forall x \, (x = x)$ olsun. $\mathcal{C}$'nin her elemanı $\sigma$'nın bir modelidir. $\sigma$'nın bir modeli $T'$'nin modeli değildir, dolayısıyla $\mathcal{C}'$ içinde değildir ve bu yüzden $\mathcal{C}$ içindedir.
:::

Örneğin bütün sonsuz kümelerin sınıfının aksiyomları @prop:fol-at-least-n önermesindeki $\lambda_n$ cümleleridir ve sonlu bir aksiyom listesi yoktur. Tümleyeni olan sonlu kümeler, @thm:ulpr-size-countable gereğince ultraçarpımlar altında kapalı değildir.

## Aksiyomları olmayan sınıflar

Bir sınıfın aksiyomları olmadığını göstermek için, elemanlarının, sınıfın elemanı olmayan bir ultraçarpımını ararız.

::: example ex:ulpr-no-axioms (Burulma grupları ve iyi sıralamalar)
Bir *burulma grubunda* her elemanın mertebesi sonludur. $n \geq 1$ için $\mathbb{Z}/n$ grupları burulma gruplarıdır. Esas olmayan bir $U$ ile $\prod_{n \geq 1} (\mathbb{Z}/n) / U$ ultraçarpımında $e$, değeri her $n$'de $1$ olan fonksiyonun sınıfı olsun. $k \geq 1$ için $\mathbb{Z}/n$ içinde $k \cdot 1 = 0$ eşitliği yalnızca $n$, $k$'yi bölerse, yani yalnızca sonlu sayıda $n$ için geçerlidir. Demek ki her $k \geq 1$ için $k e \neq 0$ olur ve burulma gruplarının aksiyomları yoktur.

Her sonlu doğrusal sıralama bir iyi sıralamadır. $n \geq 1$ için $L_n = \{0 < 1 < \dots < n - 1\}$ ve esas olmayan bir $U$ ile $L = \prod_{n \geq 1} L_n / U$ olsun. $k \in \mathbb{N}$ için, $n > k$ ise $z_k(n) = n - 1 - k$, değilse $z_k(n) = 0$ olsun. O zaman $[z_0] > [z_1] > [z_2] > \cdots$, $L$ içinde sonsuz bir azalan dizidir. Demek ki $L$ bir iyi sıralama değildir ve iyi sıralamaların aksiyomları yoktur.
:::

::: example ex:ulpr-cycles (Döngülerin bir ultraçarpımı)
$n \geq 3$ için $C_n$, köşeleri $0, 1, \dots, n - 1$ olan ve $n$ modülünde $y = x \pm 1$ ise $x$ ile $y$'nin birleştirildiği döngü olsun. Esas olmayan bir $U$ ile $G = \prod_{n \geq 3} C_n / U$ olsun.

Bir cümle, her köşenin tam olarak iki komşusu olduğunu söyler ve her $C_n$ içinde doğrudur. $k \geq 3$ için bir cümle, $k$ köşeli bir döngü olmadığını söyler ve bütün $n > k$ için $C_n$ içinde doğrudur. Demek ki $G$'de her köşenin tam olarak iki komşusu vardır ve hiçbir döngü yoktur. Dolayısıyla $G$'nin her bağlantılı bileşeni, @fig:ulpr-cycles içinde görüldüğü gibi, iki yönde de sonsuz olan bir yoldur.

Bir bileşen sayılabilirdir ve @thm:ulpr-size-countable gereğince $G$'nin $2^{\aleph_0}$ köşesi vardır. Demek ki $G$'nin $2^{\aleph_0}$ bileşeni vardır. Özel olarak $G$ bağlantılı değildir ve bağlantılı çizgelerin aksiyomları yoktur. İzomorfizma farkıyla $G$, $U$'ya bağlı değildir.
:::

::: figure fig:ulpr-cycles {fig=f8-ulpr-cycles width=0.95}
4, 6, 9 ve 13 köşeli döngüler ve sağda, döngülerin bir $G$ ultraçarpımının bileşenlerinden birkaçı. Büyük bir döngünün küçük bir parçası bir yolun bir parçası gibi görünür. $G$'de her bileşen, uçları olmayan bütün bir yoldur. Resim $2^{\aleph_0}$ bileşenin dördünü gösterir ve bunların hiçbir ikisini bir ayrıt birleştirmez.
:::

Her $C_n$ içinde $0$ ve $\lfloor n/2 \rfloor$ köşelerini bir yol birleştirir, ama bu yolun uzunluğu sınırlı değildir. Bir cümle, uzunluğu en çok 100 olan bir yol isteyebilir; hiçbir cümle, bir sınır olmadan sonlu uzunlukta bir yol isteyemez.

::: check chk:ulpr-classes
1. Bütün sonlu grupların sınıfı elemanter denklik altında kapalı mıdır? Ultraçarpımlar altında kapalı mıdır?
2. Karakteristiği 0 olan cisimlerin sınıfı aksiyomlaştırılabilirdir. Cisim aksiyomlarıyla birlikte bu sınıf için tek başına aksiyom olan hiçbir cümle bulunmadığını $\mathbb{K}$'yi kullanarak gösterin.
3. @thm:ulpr-elementary-class teoreminin ispatı neden $I$ üzerinde herhangi bir ultrafiltre değil de bütün $X_\sigma$ kümelerini içeren bir ultrafiltre kullanmak zorundadır?
:::
