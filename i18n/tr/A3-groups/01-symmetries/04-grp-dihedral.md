---
title: Dihedral gruplar
source: content/A3-groups/01-symmetries/04-grp-dihedral.md
source_hash: "bc36f7aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karenin 8, üçgenin 6 simetrisi vardır. Düzgün altıgenin simetrilerine sahip olan kar tanesinin ise 12 simetrisi vardır. Bu kısım örüntüyü her düzgün çokgen için ispatlar: düzgün bir $n$-genin tam olarak $2n$ simetrisi vardır. Bunlar bir dönmeden ve bir yansımadan kurulur.

## Üç nokta bir simetriyi belirler

::: lemma lem:grp-three-points (Üç nokta, uzaklıkları koruyan bir dönüşümü belirler)
$g$, düzlemi kendisine götüren ve uzaklıkları koruyan bir dönüşüm olsun. $g$, bir doğru üzerinde olmayan $A$, $B$, $C$ noktalarını sabit bırakırsa $g$ birim dönüşümdür. Dolayısıyla $A$, $B$ ve $C$ noktalarında aynı değerleri alan, uzaklıkları koruyan iki dönüşüm eşittir.
:::

::: proof
$P$ herhangi bir nokta ve $P' = g(P)$ olsun. O zaman $|P' - A| = |g(P) - g(A)| = |P - A|$ olur ve aynısı $B$ ile $C$ için de geçerlidir. $P' \neq P$ olduğunu varsayalım. $P$ noktasına ve $P'$ noktasına eşit uzaklıktaki noktalar bir doğru oluşturur: bu doğru $PP'$ doğru parçasının orta dikmesidir. O hâlde $A$, $B$ ve $C$ bu doğru üzerindedir, bu ise yanlıştır. Demek ki her $P$ için $P' = P$ olur. İkinci iddia için, $g$ ve $h$ uzaklıkları koruyan birebir örten fonksiyonlar olsun ve $A$, $B$, $C$ noktalarında aynı değerleri alsın. O zaman $h^{-1}g$ uzaklıkları korur ve üç noktayı sabit bırakır, bu yüzden $h^{-1}g = e$ ve $g = h$ olur.
:::

## Dönme ve yansıma

$n \geq 3$ olsun ve $P$, merkezi $O$ olan düzgün bir $n$-gen olsun. Köşelerini saat yönünün tersine $p_1, p_2, \dots, p_n$ diye numaralandırın. İndisleri $n$ modülünde okuruz: $p_{n+1} = p_1$ ve $p_0 = p_n$.

::: definition def:grp-dihedral (Dihedral grup)
Düzgün bir $n$-genin simetrilerinin, bileşke işlemiyle oluşturduğu gruba **dihedral grup** (dihedral group) denir ve bu grup $D_n$ ile gösterilir. Bu grupta $r$, merkez etrafında saat yönünün tersine $360/n$ derecelik dönmedir; $s$ ise merkezden ve $p_1$ köşesinden geçen doğruya göre yansımadır.
:::

::: lean def:grp-dihedral
:::

$r$ dönmesi her $p_k$ köşesini $p_{k+1}$ köşesine götürür. $s$ yansıması $p_1$ köşesini sabit bırakır ve $p_k$ köşesini $p_{2-k}$ köşesine götürür: $p_2$ ile $p_n$ yer değiştirir, $p_3$ ile $p_{n-1}$ yer değiştirir ve böyle devam eder. Bazı kitaplar bu grup için mertebesini indise yazarak $D_{2n}$ gösterimini kullanır. Ad, Yunancada “iki yüz” anlamına gelen kelimeden gelir: kartondan kesilmiş düzgün bir çokgenin iki yüzü vardır ve yansımalar onu ters çevirir.

::: theorem thm:grp-dihedral-elements ($D_n$ grubunun elemanları)
$D_n$ grubunun tam olarak $2n$ elemanı vardır:
$$ e, \ r, \ r^2, \ \dots, \ r^{n-1}, \qquad s, \ rs, \ r^2 s, \ \dots, \ r^{n-1} s . $$
$r^k$ elemanları $360k/n$ derecelik dönmelerdir, $r^k s$ elemanları ise yansımalardır.
:::

::: proof
$g$, $P$ çokgeninin bir simetrisi olsun. @sec:grp-symmetries kısmında olduğu gibi $g$ köşeleri köşelere götürür, çünkü bir köşe, $P$ içindeki hiçbir doğru parçasının içinde bulunmayan bir $P$ noktasıdır. $p_i$ ile $p_j$ arasındaki uzaklık, ikisi komşu olduğunda, yani $j = i \pm 1$ olduğunda en küçüktür. Bu yüzden $g$ komşuları komşulara götürür. $g(p_1) = p_{1+k}$ olsun. O zaman $g(p_2)$, $p_{1+k}$ köşesinin bir komşusudur, yani $p_{2+k}$ ya da $p_k$ köşesidir.

Birinci durumda $g$, $p_1$ ve $p_2$ köşelerinde $r^k$ ile aynı değerleri alır. $p_3$ köşesinde de aynı değeri alır: $p_3$, $p_2$ köşesinin $p_1$ dışındaki komşusudur. Bu yüzden $g(p_3)$, $p_{2+k}$ köşesinin $p_{1+k}$ dışındaki komşusudur ve bu köşe $p_{3+k}$ köşesidir. $p_1$, $p_2$, $p_3$ noktaları bir doğru üzerinde değildir, bu yüzden @lem:grp-three-points gereğince $g = r^k$ olur. İkinci durumda $g$, $p_1$ ve $p_2$ köşelerinde $r^k s$ ile aynı değerleri alır, çünkü $r^k s$, $p_1$ köşesini $p_{1+k}$ köşesine ve $p_2$ köşesini $p_{n+k} = p_k$ köşesine götürür. Aynı akıl yürütme $g = r^k s$ sonucunu verir.

Demek ki her simetri listededir. Listedeki $2n$ elemanın hepsi farklıdır, çünkü $(p_1, p_2)$ ikilisini $2n$ farklı ikiliye götürürler. Her $r^k s$, köşelerin merkez etrafındaki sırasını ters çevirir, bu yüzden bir dönme değildir. Bu kısmın sonundaki matrisler, onun bir yansıma olduğunu gösterir.
:::

::: lean thm:grp-dihedral-elements
:::

## D_n içinde hesap yapmak

$D_n$ içindeki bir çarpım üç kuralla hesaplanabilir.

::: proposition prop:grp-dihedral-relations ($D_n$ grubunun kuralları)
$D_n$ içinde
$$ r^n = e, \qquad s^2 = e, \qquad srs = r^{-1} . $$
Dolayısıyla her $k$ tam sayısı için $s r^k = r^{-k} s$ olur ve her $r^k s$ yansıması kendi tersidir.
:::

::: proof
$r^n$ dönmesi $360$ derecelik dönmedir, yani $e$ elemanıdır. İki kez yapılan bir yansıma $e$ elemanıdır. Üçüncü kural için $srs$ ile $r^{-1}$ elemanlarını iki komşu köşede karşılaştırın. $srs$ dönüşümü $p_1$ köşesini $s(r(p_1)) = s(p_2) = p_n$ köşesine, $p_2$ köşesini $s(r(p_n)) = s(p_1) = p_1$ köşesine götürür. $r^{-1}$ dönmesi de $p_1$ köşesini $p_n$ köşesine, $p_2$ köşesini $p_1$ köşesine götürür. @thm:grp-dihedral-elements ispatında olduğu gibi, bir simetri iki komşu köşenin görüntüleriyle belirlenir, bu yüzden $srs = r^{-1}$ olur.

$srs = r^{-1}$ ve $s = s^{-1}$ eşitliklerinden $sr = r^{-1}s$ elde ederiz. Sonra $k \geq 1$ için $sr^k = r^{-1}sr^{k-1} = \dots = r^{-k}s$ olur ve $k < 0$ durumu terslerin alınmasıyla çıkar. Son olarak $(r^k s)(r^k s) = r^k r^{-k} s s = e$ olur.
:::

::: lean prop:grp-dihedral-relations
:::

@fig:grp-dihedral-polygon içindeki resim üçüncü kuralı bir beşgen üzerinde izler. Bu kurallarla her çarpım $r^a$ ya da $r^a s$ normal biçimine indirgenir. Bütün $a$ ve $b$ tam sayıları için şu eşitlikler geçerlidir:
$$ r^a \cdot r^b = r^{a+b}, \quad r^a \cdot r^b s = r^{a+b} s, \quad r^a s \cdot r^b = r^{a-b} s, \quad r^a s \cdot r^b s = r^{a-b} , $$ {#eq:grp-dihedral-products}
Burada üsler $n$ modülünde okunur. Örneğin $D_4$ içinde $(rs)(r^3 s) = r^{1-3} = r^{-2} = r^2$ olur.

::: figure fig:grp-dihedral-polygon {fig=a3-grp-dihedral-polygon width=0.95}
Düzgün bir beşgen üzerinde $srs = r^{-1}$ kuralı. Soldan sağa: başlangıç, $s$ sonrası (kesikli düşey eksene göre yansıma), $r$ sonrası (saat yönünün tersine $72$ derecelik dönme) ve yeniden $s$ sonrası. Son beşgen, ilk beşgenin saat yönünde bir adım döndürülmüş hâlidir.
:::

::: example ex:grp-dihedral-table-rule (Üçgenin tablosunu okumak)
$n = 3$ için @eq:grp-dihedral-products, @fig:grp-triangle-table içindeki tabloyu verir. $s$ satırı ile $r$ sütununda $s \cdot r = r^0 s \cdot r^1 = r^{-1} s = r^2 s$ bulunur. $r^2 s$ satırı ile $rs$ sütununda $r^{2-1} = r$ bulunur. Dört formül, resmin dört bloğudur: dönme çarpı dönme bir dönmedir ve yansıma çarpı yansıma bir dönmedir.
:::

## Matrislerden oluşan bir grup olarak D_n

Çokgenin merkezini orijine ve $p_1$ köşesini $(1, 0)$ noktasına koyun. O zaman köşeler $\theta_k = 2\pi(k - 1)/n$ için $p_k = (\cos\theta_k, \sin\theta_k)$ olur. $\theta = 2\pi/n$ olsun. $r$ dönmesi ve yatay eksene göre $s$ yansıması şu ortogonal matrislerdir:
$$ r = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \qquad s = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} . $$
Bunların çarpımları şöyledir:
$$ r^k = \begin{bmatrix} \cos k\theta & -\sin k\theta \\ \sin k\theta & \cos k\theta \end{bmatrix}, \qquad r^k s = \begin{bmatrix} \cos k\theta & \sin k\theta \\ \sin k\theta & -\cos k\theta \end{bmatrix} . $$
@prop:orth-two-by-two gereğince $r^k s$ matrisi, orijinden geçen ve $k\theta/2 = \pi k/n$ açısını yapan doğruya göre yansımadır. Demek ki $n$ yansımanın eksenleri arasında $180/n$ derece vardır. $n$ tek sayıysa her eksen bir köşeden ve karşısındaki kenarın orta noktasından geçer. $n$ çift sayıysa eksenlerin yarısı iki karşılıklı köşeden, yarısı iki karşılıklı kenarın orta noktalarından geçer; @fig:grp-opening içindeki kare de böyledir.

Böylece $D_n$, $\mathrm{O}(2)$ içinde çarpımlar ve terslerle kapalı olan $2n$ matrislik bir kümedir. $r^k$ dönmelerinin determinantı $1$, $r^k s$ yansımalarının determinantı $-1$'dir. Bir çarpımın determinantı determinantların çarpımı olduğundan, üçgenin tablosunun gösterdiği gibi iki yansımanın çarpımı bir dönmedir.

Aynı kurallar $n = 2$ için de anlamlıdır. İki köşeli bir “çokgen” bir doğru parçasıdır ve $r$ yarım dönüşü ile $s$ yansımasının ürettiği grup, dikdörtgenin Klein dörtlü grubudur. Bazı kitaplar $n = 1$ durumuna da izin verir ve o zaman $D_1$ grubunun $e$ ve $s$ olmak üzere iki elemanı olur.

::: check chk:grp-dihedral
1. $D_5$ içinde $r^3 s r^2$ elemanını $r^a s$ normal biçiminde yazın.
2. $D_6$ içinde $r^2$ elemanının tersi nedir? $r^2 s$ elemanının tersi nedir?
3. $D_4$ içindeki hangi elemanlar $D_4$ grubunun her elemanıyla değişmelidir?
:::
