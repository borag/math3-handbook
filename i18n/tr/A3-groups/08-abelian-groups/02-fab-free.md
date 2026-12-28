---
title: Serbest Abel grupları
source: content/A3-groups/08-abelian-groups/02-fab-free.md
source_hash: "2a7da930"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e_1 = (1, 0)$ ve $e_2 = (0, 1)$ vektörleri $\mathbb{Z}^2$'yi üretir ve bundan fazlasını da yapar: $\mathbb{Z}^2$'nin her elemanı $x e_1 + y e_2$ biçiminde tek bir yolla yazılır. $u = (2, 1)$ ve $v = (3, 2)$ vektörleri de aynısını yapar. $(x, y) = a u + b v$ yazmak için $2a + 3b = x$ ve $a + 2b = y$ denklemlerini çözeriz ve şunu buluruz:
$$ a = 2x - 3y, \qquad b = 2y - x , $$
bunlar her $x$ ve $y$ tam sayısı için tam sayıdır. $(2, 1)$ ve $(1, 3)$ vektörleri $\mathbb{Z}^2$'yi üretmez. Aynı hesap $a = (3x - y)/5$ ve $b = (2y - x)/5$ değerlerini verir. Bunlar $(x, y) = (1, 0)$ için tam sayı değildir. @fig:fab-lattice-bases üç ikiliyi gösteriyor. $\mathbb{Z}^2$'yi üreten bir ikilinin paralelkenarının alanı 1'dir ve ızgaranın başka hiçbir noktasını içermez. $(2, 1)$ ve $(1, 3)$ ikilisinin paralelkenarının alanı 5'tir ve dört nokta daha içerir.

::: figure fig:fab-lattice-bases {fig=a3-fab-lattice-bases width=1.0}
$\mathbb{Z}^2$ içindeki üç vektör ikilisi ve onların gerdiği paralelkenarlar. (a) Standart taban. (b) $(2, 1)$ ve $(3, 2)$ vektörleri $\mathbb{Z}^2$'nin başka bir tabanını oluşturur; paralelkenarlarının alanı 1'dir. (c) $(2, 1)$ ve $(1, 3)$ vektörleri indeksi 5 olan bir alt kafesi gerer; paralelkenarlarının içindeki dört nokta, bu vektörlerin tam sayı katsayılı bileşimi değildir.
:::

## Tabanlar

::: definition def:fab-free-abelian (Serbest Abel grubu)
$F$ bir değişmeli grup olsun. $F$'nin her elemanı, $a_i$ tam sayılar olmak üzere $a_1 f_1 + \dots + a_n f_n$ biçiminde tek bir yolla yazılabiliyorsa $F$'nin elemanlarından oluşan $f_1, \dots, f_n$ listesine $F$'nin bir *taban*ı denir. Sonlu bir tabanı olan değişmeli bir gruba **serbest Abel grubu** (free abelian group) denir. Aşikâr grubu da boş tabanla serbest sayarız.
:::

::: lean def:fab-free-abelian
:::

$f_1, \dots, f_n$ listesi ancak ve ancak $\mathbb{Z}^n \to F$, $(a_1, \dots, a_n) \mapsto a_1 f_1 + \dots + a_n f_n$ dönüşümü bir izomorfizma ise $F$'nin bir tabanıdır. $f_i$ elemanları $F$'yi ürettiğinde dönüşüm örtendir. $0$'a eşit tek bileşimin bütün $a_i$ katsayıları $0$ olduğunda dönüşüm birebirdir. Yani $n$ elemanlı bir tabanı olan serbest bir Abel grubu $\mathbb{Z}^n$'ye izomorftur. Bu, bir vektör uzayının [[basis|tabanının]] (@def:basis) benzeridir. Burada bir cismin skalerleri yerine tam sayılar vardır.

Benzetmenin sınırları vardır. Serbest bir Abel grubu burulmasızdır, çünkü $n \neq 0$ olmak üzere $n f = 0$ olması, $f$'nin bütün katsayılarının $0$ olmasını gerektirir. Bu yüzden $\mathbb{Z}/2$ serbest değildir: üreteci $1$, $2 \cdot 1 = 0$ eşitliğini sağlar. Bir vektör uzayında her bağımsız liste bir tabana genişler. Oysa $2 \in \mathbb{Z}$ bağımsızdır ve $\mathbb{Z}$'nin bir tabanının parçası değildir, çünkü $\mathbb{Z}$'nin tek tabanları $1$ ve $-1$'dir.

## Taban değişimleri

$\mathbb{Z}^n$'nin $f_1, \dots, f_n$ vektörlerini $n \times n$ boyutlu bir $B$ matrisinin satırları olarak yazın. $a_1 f_1 + \dots + a_n f_n$ bileşimi $aB$ satır vektörüdür. Burada $a = (a_1, \dots, a_n)$.

::: proposition prop:fab-unimodular ($\mathbb{Z}^n$'nin tabanları)
Tam sayılardan oluşan $n \times n$ boyutlu bir $B$ matrisinin satırları ancak ve ancak $\det B = \pm 1$ ise $\mathbb{Z}^n$'nin bir tabanını oluşturur.
:::

::: proof
Satırların bir taban oluşturduğunu varsayın. Her $e_i$, satırların tam sayı katsayılı bir bileşimidir. Bu yüzden tam sayılardan oluşan öyle bir $C$ matrisi vardır ki $CB = I$ olur. Çarpım kuralına (@thm:det-product) göre $\det C \cdot \det B = 1$. İki çarpan da tam sayıdır, bu yüzden $\det B = \pm 1$.

Tersine, $\det B = \pm 1$ olsun. @prop:adjugate gereğince $B^{-1} = (\det B)^{-1} \operatorname{adj} B = \pm \operatorname{adj} B$. Ek matris, $B$'nin kofaktörlerinden oluşur ve kofaktörler tam sayıdır. Yani $C = B^{-1}$ tam sayılardan oluşan bir matristir. Her $x \in \mathbb{Z}^n$ için $x = (xC) B$ yazılır. Bu, satırların $xC$ katsayılarıyla tam sayı katsayılı bir bileşimidir. Bileşim tektir, çünkü $aB = a'B$ eşitliği $C$ ile çarpınca $a = a'$ verir.
:::

::: lean prop:fab-unimodular
:::

Determinantı $\pm 1$ olan, tam sayılardan oluşan bir kare matrise *unimodüler* denir. Bu matrisler çarpma altında $\mathrm{GL}_n(\mathbb{Z})$ grubunu oluşturur, çünkü bunlardan birinin tersi yine determinantı $\pm 1$ olan, tam sayılardan oluşan bir matristir. $u = (2, 1)$ ve $v = (3, 2)$ için determinant $2 \cdot 2 - 1 \cdot 3 = 1$'dir ve bu kısmın başındaki $a$ ile $b$ formülü ters matristir. $(2, 1)$ ve $(1, 3)$ için determinant $5$'tir.

## Rank

$\mathbb{Z}^2$ grubunun iki elemanlı tabanları vardır ve bütün tabanları iki elemanlı görünür. Vektör uzaylarında bu, boyutun değişmezliğidir. $\mathbb{Z}$ üzerinde bunu bir sayma işlemine indirgeriz.

::: theorem thm:fab-rank-invariant (Rank iyi tanımlıdır)
$\mathbb{Z}^m \cong \mathbb{Z}^n$ ise $m = n$ olur. Yani serbest bir Abel grubunun herhangi iki tabanı aynı sayıda elemana sahiptir.
:::

::: proof
$\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$ bir izomorfizma olsun. $\varphi(2x) = 2\varphi(x)$ olduğundan ve $\varphi$ örten olduğundan, $\varphi$, $2x$ biçimindeki katların kümesi olan $2\mathbb{Z}^m$'yi $2\mathbb{Z}^n$ üzerine gönderir. Böylece $\varphi$ şu izomorfizmayı indükler:
$$ \mathbb{Z}^m / 2\mathbb{Z}^m \to \mathbb{Z}^n / 2\mathbb{Z}^n . $$
$\mathbb{Z}^m$'nin bir vektörü, ancak ve ancak bütün koordinatları çift ise $2\mathbb{Z}^m$ içindedir. Yani iki vektör, koordinatları 2 modülünde denk olduğunda aynı yan kümededir ve bölüm grubunun $2^m$ elemanı vardır. Aynı biçimde ikinci bölüm grubunun $2^n$ elemanı vardır. Dolayısıyla $2^m = 2^n$ ve $m = n$.
:::

::: lean thm:fab-rank-invariant
:::

::: definition def:fab-rank (Rank)
Serbest bir $F$ Abel grubunun **rank**ı, $F$'nin bir tabanının eleman sayısıdır. @thm:fab-rank-invariant gereğince taban seçimine bağlı değildir.
:::

::: lean def:fab-rank
:::

## Serbest grupların alt grupları

$n$ boyutlu bir vektör uzayında her alt uzayın boyutu en çok $n$'dir. Aynısı $\mathbb{Z}^n$'nin alt grupları için de doğrudur. Bölme yapamadığımız için ispat yenidir.

::: theorem thm:fab-subgroup-free ($\mathbb{Z}^n$'nin alt grupları)
$\mathbb{Z}^n$'nin her $H$ alt grubu serbesttir ve rankı en çok $n$'dir.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 0$ için $\mathbb{Z}^0$ aşikâr gruptur ve $H$ de öyledir.

$n \geq 1$ olsun ve $\pi \colon \mathbb{Z}^n \to \mathbb{Z}$ bir vektörü son koordinatına göndersin. $\pi(H)$ görüntüsü $\mathbb{Z}$'nin bir alt grubudur, bu yüzden @thm:cos-subgroups-of-z gereğince bir $d \geq 0$ tam sayısı için $\pi(H) = d\mathbb{Z}$ olur. $H' = \{ h \in H : \pi(h) = 0 \}$ çekirdeği, $\mathbb{Z}^{n-1}$'nin $\mathbb{Z}^{n-1} \times \{0\}$ kopyasının bir alt grubudur. Tümevarım hipotezine göre $H'$'nin $k \leq n - 1$ olmak üzere $h_1, \dots, h_k$ tabanı vardır.

$d = 0$ ise $H = H'$ olur ve işimiz biter. Aksi hâlde $\pi(h) = d$ olacak biçimde bir $h \in H$ seçin. $h_1, \dots, h_k, h$ listesinin $H$'nin bir tabanı olduğunu gösteririz. $x \in H$ olsun. Bir $c$ tam sayısı için $\pi(x) = cd$ olur, bu yüzden $x - ch$, $H$ içindedir ve son koordinatı $0$'dır. Yani $x - ch \in H'$ ve $x - ch = a_1 h_1 + \dots + a_k h_k$. Bu, $x$'i bir bileşim olarak yazar. Teklik için $a_1 h_1 + \dots + a_k h_k + ch = 0$ olduğunu varsayın. $\pi$ uygulayın: $cd = 0$, bu yüzden $c = 0$. Sonra $h_i$ elemanları $H'$'nin tabanı olduğundan $a_1 = \dots = a_k = 0$ olur. Yani $H$ serbesttir ve rankı $k + 1 \leq n$'dir.
:::

::: lean thm:fab-subgroup-free
:::

İspat, basamak biçimine indirgemenin bir türüdür. İspatın kurduğu tabanda her vektörün sıfırdan farklı son elemanı, kendinden önceki vektörünkinden daha sağdadır. İki uyarı yapmak gerekir. Rankı $n$ olan bir alt grup $\mathbb{Z}^n$'nin tamamı olmak zorunda değildir: $\mathbb{Z}$'nin $2\mathbb{Z}$ alt grubunun rankı 1'dir. Ayrıca $H$'nin bir tabanı, $\mathbb{Z}^n$'nin bir tabanına genişlemek zorunda değildir. @sec:fab-structure, $\mathbb{Z}^n$'nin ve $H$'nin birbirine uyan birer tabanını bulur.

::: corollary cor:fab-subgroup-fg (Alt gruplar sonlu üreteçlidir)
Sonlu üreteçli bir değişmeli grubun her alt grubu sonlu üreteçlidir.
:::

::: proof
$G$, $n$ elemanla üretilsin, $\varphi \colon \mathbb{Z}^n \to G$, @prop:fab-quotient-of-zn içindeki dönüşüm olsun ve $H \leq G$ olsun. $\varphi^{-1}(H)$ ters görüntüsü $\mathbb{Z}^n$'nin bir alt grubudur, bu yüzden @thm:fab-subgroup-free gereğince sonlu bir tabanı vardır. $\varphi$ örten olduğundan, taban vektörlerinin görüntüleri $\varphi(\varphi^{-1}(H)) = H$'yi üretir.
:::

::: lean cor:fab-subgroup-fg
:::

::: check chk:fab-free
1. $\begin{pmatrix} 3 & 5 \\ 4 & 7 \end{pmatrix}$ matrisinin satırları $\mathbb{Z}^2$'nin bir tabanını oluşturur mu? $(1, 0)$'ı bu satırların bir bileşimi olarak yazın.
2. $\mathbb{Z}/3$ grubunun tabanı olmadığını gösterin.
3. $H = \{(x, y) \in \mathbb{Z}^2 : x + y \text{ çifttir}\}$ olsun. $H$'nin bir tabanını bulmak için @thm:fab-subgroup-free ispatını izleyin.
:::
