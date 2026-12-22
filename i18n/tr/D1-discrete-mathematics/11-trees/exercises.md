---
title: Alıştırmalar
source: content/D1-discrete-mathematics/11-trees/exercises.md
source_hash: "3007d776"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tree-check-examples {level=1}
Bu çizgelerden hangileri ağaç, hangileri orman, hangileri ikisi de değil? Her orman için bileşen sayısını verin.

1. $1, \dots, 7$ köşeleri ve $12$, $13$, $24$, $25$, $36$, $37$ ayrıtları.
2. $1, \dots, 6$ köşeleri ve $12$, $23$, $13$, $45$, $46$ ayrıtları.
3. $1, \dots, 8$ köşeleri ve $12$, $23$, $34$, $56$, $67$, $78$, $18$ ayrıtları.
4. $1, \dots, 9$ köşeleri ve $12$, $34$, $35$, $67$, $68$, $69$ ayrıtları.
:::

::: exercise exr:tree-forest-count {level=1}
1. Bir ormanın 40 köşesi ve 33 ayrıtı vardır. Kaç bileşeni vardır?
2. Bir ormanın $n$ köşesi ve $c$ bileşeni vardır ve derecesi 0 olan köşesi yoktur. En az $2c$ yaprağı olduğunu gösterin.
3. Bir çizgenin 12 köşesi, 11 ayrıtı ve bir döngüsü vardır. Çizgenin bağlantılı olmadığını gösterin.
:::

::: exercise exr:tree-mst-change {level=1}
@fig:cut-property içindeki ağırlıklı çizgede $ac$ ayrıtının ağırlığı 7 yerine 12 olsun.

1. Kruskal algoritmasını çalıştırın ve yeni en küçük kapsayan ağacı ve ağırlığını verin.
2. Diğer ağırlıklar şekildeki gibi kalırsa, $ac$ ayrıtı, ağırlığının hangi değerleri için en küçük kapsayan ağaçta yer alır?
:::

::: exercise exr:tree-pruefer-hand {level=1}
1. $\{1, \dots, 6\}$ üzerindeki, ayrıtları $12$, $13$, $14$, $45$, $46$ olan ağacın Prüfer kodunu bulun.
2. $\{1, \dots, 6\}$ üzerinde Prüfer kodu $(1, 1, 2, 2)$ olan ağacı bulun.
3. @prop:tree-code-degree önermesini her iki ağaçta kontrol edin.
:::

::: exercise exr:tree-degree-k {level=2}
$T$, derecesi $k \ge 1$ olan bir köşesi bulunan bir ağaç olsun.

1. $T$'nin en az $k$ yaprağı olduğunu gösterin. (İpucu: köşedeki her ayrıt boyunca bir yol başlatın.)
2. Bunun her $k$ için en iyi mümkün sonuç olduğunu gösterin.
3. $\Delta$, $T$'nin en büyük derecesi ve $n_3$, derecesi en az 3 olan köşelerin sayısı olsun. $\Delta \ge 3$ iken $T$'nin en az $\Delta + n_3 - 1$ yaprağı olduğunu gösterin.
:::

::: exercise exr:tree-cycles-count {level=2}
$G$, $n$ köşeli, $m$ ayrıtlı ve $c$ bileşenli bir çizge olsun.

1. $G$'nin birbirinden farklı en az $m - n + c$ döngüsü olduğunu gösterin. (İpucu: bir kapsayan orman alın ve onun dışındaki her ayrıtı ekleyin.)
2. $K_4$'ün $m - n + c$'den çok döngüsü olduğunu gösterin.
3. $G$'nin hiçbir iki döngüsü ortak ayrıt paylaşmıyorsa eşitliğin sağlandığını gösterin.
:::

::: exercise exr:tree-centre {level=2}
Bağlantılı bir çizgenin $v$ köşesinin dış merkezliği, bütün $u$ köşeleri üzerinden en büyük $d(v, u)$ uzaklığıdır. Merkez, dış merkezliği en küçük olan köşelerin kümesidir.

1. $T$, en az 3 köşeli bir ağaç olsun ve $T'$, $T$'den bütün yapraklar çıkarılarak elde edilen ağaç olsun. $T$ ile $T'$'nin merkezlerinin aynı olduğunu gösterin.
2. Bir ağacın merkezinin tek bir köşe ya da iki komşu köşe olduğunu çıkarın.
3. Merkezi üç köşeden oluşan bağlantılı bir çizge verin.
:::

::: exercise exr:tree-dyck {level=2}
Bir ikili ağaç $T$ için $w(T)$, @sec:rooted-trees kısmındaki kelime olsun: boş ağaç boş kelimeyi verir; sol alt ağacı $L$ ve sağ alt ağacı $R$ olan ağaç $U \, w(L) \, D \, w(R)$ kelimesini verir.

1. 3 köşeli beş ikili ağacı çizin ve kelimelerini yazın.
2. $T$'nin $n$ köşesi varsa $w(T)$'nin $n$ tane $U$ ve $n$ tane $D$ harfi olduğunu ve $w(T)$'nin hiçbir önekinde $D$ harflerinin $U$ harflerinden çok olmadığını güçlü tümevarımla gösterin.
3. $w$'nin, $n$ köşeli ikili ağaçlardan bu özelliklere sahip kelimelere birebir örten bir fonksiyon olduğunu gösterin. (İpucu: bu türden boş olmayan bir kelime $U$ ile başlar; önekinde $D$ sayısının ilk kez $U$ sayısına eşit olduğu yere bakın.)
:::

::: exercise exr:tree-degree-sequence {level=2}
$n \ge 2$ olsun ve $d_1, \dots, d_n \ge 1$, toplamı $2n - 2$ olan sayılar olsun.

1. @prop:tree-code-degree önermesini kullanarak, $\{1, \dots, n\}$ üzerindeki ağaçlardan tam olarak
$$ \frac{(n-2)!}{(d_1 - 1)! \, (d_2 - 1)! \cdots (d_n - 1)!} $$
tanesinin her $i$ için $\deg i = d_i$ sağladığını gösterin.
2. $\{1, \dots, 6\}$ üzerindeki kaç ağaçta 1 ve 2 köşelerinin derecesi 3, diğer bütün köşelerin derecesi 1'dir?
3. $\{1, \dots, n\}$ üzerindeki kaç ağaçta $\deg 1 = k$ olur?
:::

::: exercise exr:tree-k2n {level=2}
$K_{2,n}$ çizgesinin bir tarafında $a$, $b$ köşeleri, öbür tarafında $n$ köşe vardır.

1. $K_{2,n}$ çizgesinin her kapsayan ağacında, $n$ köşeden tek birinin derecesinin 2 olduğunu gösterin.
2. $\tau(K_{2,n}) = n \, 2^{n-1}$ olduğunu çıkarın.
:::

::: exercise exr:tree-union-height {level=2}
$0, \dots, 2^k - 1$ elemanları üzerinde, büyüklüğe göre birleştirme kullanan ve yol sıkıştırması olmayan birleştir-bul yapısını kullanın.

1. $2^k - 1$ birleştirmeden oluşan öyle bir liste verin ki bu birleştirmelerden sonra bir elemanın köküne $k$ adım uzaklığı olsun.
2. @prop:tree-union-size gereğince hiçbir birleştirme listesinin bundan daha kötü olmadığını gösterin.
3. Şimdi yol sıkıştırmasını da kullanın. Birleştirmelerinizden sonra her elemanda herhangi bir sırayla bir kez `Find` çalıştırın. Bundan sonra her elemanın köküne en çok bir adım uzaklıkta olduğunu gösterin.
:::

::: exercise exr:tree-kruskal-prim-compute {level=2 compute=true}
`examples/D1/mst` içindeki `Kruskal` ve `Prim` fonksiyonlarını kullanın.

1. $K_n$'nin ayrıtlarına 0 ile 1 arasında düzgün dağılımlı rastgele ağırlıklar verin. $n = 50, 100, 200, 400$ için ve her biri için 20 çizgede, en küçük kapsayan ağacı iki fonksiyonla hesaplayın ve toplamları karşılaştırın.
2. Her $n$ için ortalama toplamı hesaplayın. Neye yaklaşıyor gibi görünüyor?
3. İki fonksiyon her zaman aynı ayrıt kümesini veriyor mu? Ne zaman farklı olabilirler?
:::

::: exercise exr:tree-cycle-property {level=3}
$G$, bütün ağırlıkları birbirinden farklı, bağlantılı ve ağırlıklı bir çizge olsun.

1. Döngü özelliğini ispatlayın: $G$'nin bir döngüsündeki en ağır ayrıt hiçbir en küçük kapsayan ağaçta yer almaz.
2. Ters silme algoritması ayrıtları en ağırdan en hafife doğru gezer ve bir ayrıtı, çizge onsuz da bağlantılı kalıyorsa siler. Algoritmanın en küçük kapsayan ağaçla bittiğini ispatlayın.
3. En küçük kapsayan ağacın tek olduğunu, kesim özelliğiyle ya da döngü özelliğiyle gösterin.
:::

::: exercise exr:tree-bottleneck {level=3}
$T$, bağlantılı ve ağırlıklı bir $G$ çizgesinin bir en küçük kapsayan ağacı olsun. Bir $P$ yolu için $\max P$, $P$'nin ayrıtlarının en büyük ağırlığı olsun.

1. Her $u$ ve $v$ köşe çifti için, $T$ içindeki $u$'dan $v$'ye giden $P$ yolunun, $G$ içindeki $u$'dan $v$'ye giden bütün yollar arasında en küçük $\max P$ değerine sahip olduğunu gösterin.
2. En küçük darboğaz kapsayan ağacı, en ağır ayrıtı olabildiğince hafif olan kapsayan ağaçtır. Her en küçük kapsayan ağacın böyle bir ağaç olduğunu gösterin ve en küçük kapsayan ağaç olmayan bir en küçük darboğaz kapsayan ağacı örneği verin.
:::

::: exercise exr:tree-rooted-labelled {level=3}
$\{1, \dots, n\}$ üzerinde, bir köşesi kök olarak seçilmiş bir ağaca köklü etiketli ağaç denir.

1. $n^{n-1}$ köklü etiketli ağaç olduğunu gösterin.
2. Köklü orman, her bileşeninde bir kök seçilmiş bir ormandır. $\{1, \dots, n\}$ üzerindeki bir köklü ormandan, 0'ı her köke bağlayarak $\{0, 1, \dots, n\}$ üzerinde bir ağaç yapın. Bunun bir birebir eşleme olduğunu ve $\{1, \dots, n\}$ üzerinde $(n+1)^{n-1}$ köklü orman bulunduğunu gösterin.
3. $\{1, \dots, n\}$ üzerindeki kaç köklü ormanın tam olarak $k$ bileşeni vardır? (İpucu: @exr:tree-degree-sequence alıştırmasının madde 3'ünü kullanın.)
:::

::: exercise exr:tree-pruefer-compute {level=3 compute=true}
`examples/D1/pruefer` içindeki `Encode` ve `Decode` fonksiyonlarını kullanın. Uzunluğu $n - 2$ olan rastgele bir kelime rastgele bir ağaç verir ve $n^{n-2}$ ağacın her biri eşit olasılıklıdır.

1. $n = 1000$ ve 2000 rastgele kelime için, `Decode` sonucuna uygulanan `Encode` fonksiyonunun kelimeyi geri verdiğini kontrol edin.
2. $n = 10, 100, 1000$ köşeli rastgele bir ağacın ortalama yaprak sayısını bulun.
3. @prop:tree-code-degree önermesini kullanarak beklenen yaprak sayısının $n (1 - 1/n)^{n-2}$ olduğunu gösterin ve bunu $n / e$ ile karşılaştırın.
:::

::: exercise exr:tree-kirchhoff-cayley {level=4}
Bu alıştırma A1'deki determinantları ve özdeğerleri kullanır ve atlanabilir. $1, \dots, n$ köşeli bir çizgenin Laplace matrisinde $(v, v)$ yerinde $\deg v$, $u$ ve $v$ komşuysa $(u, v)$ yerinde $-1$, başka yerlerde 0 bulunur. Kirchhoff [@kirchhoff1847], $\tau(G)$ değerinin, Laplace matrisinden bir satır ve aynı sütun silindiğinde kalan matrisin determinantı olduğunu ispatladı.

1. $K_n$ için bu matrisin, $J$ bütün elemanları 1 olan matris olmak üzere, $n - 1$ boyutlu $n I - J$ olduğunu gösterin.
2. $J$ ve $n I - J$ matrislerinin özdeğerlerini bulun ve Cayley formülünü, yani $\tau(K_n) = n^{n-2}$ eşitliğini çıkarın [@cayley1889].
3. Aynı yöntemi, bir ayrıtı silinmiş $K_n$ çizgesi için kullanın ve bu çizgenin $(n - 2) \, n^{n-3}$ kapsayan ağacı olduğunu gösterin. Bunu $n = 4$ için kontrol edin.
:::
