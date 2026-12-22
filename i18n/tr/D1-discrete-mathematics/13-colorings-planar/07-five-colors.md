---
title: Beş renk teoremi
source: content/D1-discrete-mathematics/13-colorings-planar/07-five-colors.md
source_hash: "84e12b58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi bölümün sorusuna dönüyoruz: bir harita için kaç renk gerekir? Derecesi en çok 5 olan bir köşeyi çıkarın, geri kalanı boyayın ve köşeyi yerine koyun. Bu plan altı renk verir. Bir zincir boyunca iki rengi değiştirirsek, beş renk verir.

## Altı renk

::: proposition prop:col-six-colors (Altı renk yeter) {lean="none: rests on cor:col-degree-five and the deletion of a vertex from a drawing"}
Her düzlemsel çizge 6 renkle boyanabilir.
:::

::: proof
$n$ köşe sayısı üzerinden tümevarım kullanırız. En çok 6 köşeli bir çizge 6 renkle boyanabilir, çünkü her köşenin kendine ait bir rengi olabilir. $G$, $n \ge 7$ köşeli düzlemsel bir çizge olsun. @cor:col-degree-five gereğince $G$'nin derecesi en çok 5 olan bir $v$ köşesi vardır. $G - v$ düzlemseldir, çünkü $G$'nin bir çiziminden $v$ noktasını ve $v$'deki yayları çıkarınca $G - v$'nin bir çizimi elde edilir. Tümevarımla $G - v$'nin 6 renkli bir boyaması vardır. $v$'nin komşuları en çok 5 renk kullanır, bu yüzden 6 renkten biri $v$ için boştur.
:::

## Kempe zincirleri

Beş renk için bu plan yalnızca $v$'nin beş farklı renkte beş komşusu varsa işe yaramaz. O zaman bir rengi boşaltmak için $G - v$'nin boyamasını değiştiririz. Bu araç A. B. Kempe'den gelir. Kempe onu 1879'da dört rengin yeterli olduğunu ispatlama girişiminde kullandı [@kempe1879].

::: definition def:col-kempe-chain (Kempe zinciri)
$c$, bir $G$ çizgesinin bir boyaması olsun ve $i \ne j$ iki renk olsun. $G_{ij}$, $G$'nin $i$ ya da $j$ renkli köşeleri tarafından üretilmiş alt çizgesi olsun. $i$ ve $j$ renklerinde bir **Kempe zinciri** (Kempe chain), $G_{ij}$'nin bir bağlantılı bileşenidir. $i$ ya da $j$ renkli bir $u$ köşesi için $u$'nun Kempe zinciri, $G_{ij}$'nin $u$'yu içeren bileşenidir.
:::

::: lean def:col-kempe-chain
:::

::: lemma lem:col-kempe-swap (Bir zincir üzerinde renkleri değiştirmek)
$c$, $G$'nin bir boyaması olsun ve $K$, $i$ ve $j$ renklerinde bir Kempe zinciri olsun. $K$'nin köşelerinde $i$ ve $j$ renklerini birbiriyle değiştirin, diğer bütün renkleri koruyun. Sonuç $G$'nin bir boyamasıdır.
:::

::: proof
$xy$ bir ayrıt olsun. Uçlardan hiçbiri $K$'de değilse $xy$'de hiçbir şey değişmez. İki uç da $K$'deyse iki renk de değişir ve farklı kalır. $x \in K$ ve $y \notin K$ olsun. $c(y)$, $i$ ya da $j$ olsaydı $y$, $G_{ij}$'de $x$'e bağlı bir köşe olurdu ve böylece $x$'in bileşeni olan $K$'de yer alırdı. Dolayısıyla $c(y)$ ne $i$ ne de $j$'dir ve $x$'in $i$ ya da $j$ olan yeni rengi $c(y)$'den farklıdır.
:::

::: lean lem:col-kempe-swap
:::

## Beş renk

::: theorem thm:five-color (Beş renk teoremi) {lean="none: rests on cor:col-degree-five and on the order of the neighbours of a vertex in a drawing"}
Her düzlemsel çizge 5 renkle boyanabilir.
:::

::: proof
$n$ köşe sayısı üzerinden tümevarım kullanırız. En çok 5 köşeli bir çizge 5 renkle boyanabilir. $G$, $n \ge 6$ köşeli bir düzlem çizgesi olsun. @cor:col-degree-five gereğince $G$'nin derecesi en çok 5 olan bir $v$ köşesi vardır ve tümevarımla $G - v$'nin 5 renkli bir $c$ boyaması vardır. $v$'nin komşuları $c$ altında en çok 4 renk kullanıyorsa $v$'ye beşinci rengi veririz ve işimiz biter.

O hâlde $v$'nin beş farklı renkli beş komşusu olsun. Bunlara, yaylarının $v$'den saat yönünde çıkış sırasına göre $v_1, \dots, v_5$ adını verin ve renkleri $c(v_k) = k$ olacak biçimde adlandırın. @fig:five-color-kempe içindeki resim bu durumu gösteriyor.

$K$, $G - v$'nin $c$ boyaması için $v_1$'in 1 ve 3 renklerindeki Kempe zinciri olsun. Önce $v_3 \notin K$ olsun. $K$ üzerinde 1 ve 3 renklerini değiştirin. @lem:col-kempe-swap gereğince sonuç $G - v$'nin bir boyamasıdır. Şimdi $v_1$'in rengi 3'tür ve $v_3$'ün rengi hâlâ 3'tür, çünkü $v_3$, $K$'de değildir. Diğer komşular 2, 4 ve 5 renklerini korur. $v$'nin hiçbir komşusu 1 renkli değildir, bu yüzden $v$ bu rengi alabilir.

Şimdi $v_3 \in K$ olsun. O zaman $G - v$'de $v_1$'den $v_3$'e giden ve bütün köşeleri 1 ya da 3 renkli olan bir $P$ yolu vardır. $P$, $v v_1$ ve $v v_3$ ayrıtlarıyla birlikte $v$'den geçen bir $C$ döngüsü oluşturur ve bu döngü kapalı bir çokgen olarak çizilir. $v$'nin yakınında, $v_1$ ve $v_3$'e giden yaylar $v$ çevresindeki küçük bir diski iki dilime ayırır. Saat yönü sırası nedeniyle $v_2$'ye giden yay bu dilimlerden birinde, $v_4$ ve $v_5$'e giden yaylar ise diğerinde başlar. Bu yaylar $v$ dışında $C$ ile kesişmez, bu yüzden @thm:col-jordan gereğince $v_2$ köşesi $C$'nin bir tarafında, $v_4$ ise öbür tarafında yer alır. Bu nedenle $G - v$'de $v_2$'den $v_4$'e giden her yol, $C$'nin $v$ dışındaki bir köşesine rastlar ve bu köşeler 1 ya da 3 renklidir. Dolayısıyla $v_2$'nin 2 ve 4 renklerindeki Kempe zinciri olan $L$, $v_4$'ü içermez. $L$ üzerinde 2 ve 4 renklerini değiştirin. Şimdi $v_2$'nin rengi 4'tür, $v_4$'ün rengi hâlâ 4'tür ve $v$'nin hiçbir komşusu 2 renkli değildir. $v$'ye 2 rengini verin.
:::

::: figure fig:five-color-kempe {fig=d1-five-color-kempe width=1.0}
Beş renk teoreminin ispatındaki adım. $v$ köşesi henüz boyanmamıştır ve komşuları $v_1, \dots, v_5$ köşelerinin renkleri 1'den 5'e kadardır. (a) $v_1$'in 1 ve 3 renklerindeki kalın çizilmiş Kempe zinciri $v_3$'e ulaşmaz. (b) Bu zincir üzerinde 1 ile 3 değiştirildikten sonra $v$'nin hiçbir komşusu 1 renkli değildir ve $v$ bu rengi alır. (c) Başka bir çizgede $v_1$'in zinciri $v_3$'e ulaşır. $v$ ile birlikte, içinde $v_2$, dışında $v_4$ bulunan gölgeli bir döngü kapatır, bu yüzden $v_2$'nin 2 ve 4 renklerindeki zinciri $v_4$'e ulaşamaz.
:::

İspat bir algoritmadır. Derecesi en çok 5 olan köşeleri birer birer çıkarır, sonra onları ters sırayla geri koyar ve her seferinde bir zincir boyunca en çok bir değiştirme yapar. @exr:col-five-color alıştırması sizden bunu eksiksiz yazmanızı ister.

## Dört renk

::: theorem thm:four-color (Dört renk teoremi) {lean="none: every known proof checks hundreds of configurations by computer, and there is no Lean form of it to build on"}
Her düzlemsel çizge 4 renkle boyanabilir.
:::

Kempe'nin 1879 tarihli ispatı, P. J. Heawood onun işlemediği bir çizge bulana kadar on bir yıl boyunca kabul gördü. İlk doğru ispat 1976'da K. Appel ve W. Haken'den geldi [@appel1977]. İspat teoremi 1936 konfigürasyona indirger ve her birini bir bilgisayar kontrol eder.

Mathlib'de henüz düzlemsel çizgeler yoktur, bu yüzden bu kitap dört renk teoremini Lean'de ispatsız bir önerme olarak, `def FourColorTheorem : Prop` biçiminde kaydeder. Dört sınırı iyileştirilemez, çünkü $K_4$ düzlemseldir ve dört renk gerektirir; @fig:map-coloring içindeki harita da öyledir.

::: pitfall pit:col-kempe-error (Aynı anda iki değiştirme başarısız olabilir)
Kempe dört rengi aynı yolla ispatlamaya çalıştı. Zor durumda $v$'nin derecesi 5'tir ve komşuları dört renk kullanır, bunlardan biri iki kez geçer. Kempe iki zincir boyunca iki değiştirme yaptı ve her biri kendi başına bir rengi boşaltır. Ama ilk değiştirme ikinci zinciri değiştirebilir ve Heawood'un örneği, iki değiştirmenin birlikte hiçbir rengi boş bırakmayabileceğini gösterir. Her değiştirmeden sonra her zinciri yeniden hesaplayın.
:::

::: check chk:col-five-colors
1. $G - v$'nin 5 renkli bir boyaması, $v$'nin beş komşusuna 1, 2, 2, 3, 4 renklerini veriyor. $v$ hangi rengi alabilir?
2. İspatta ilk zincir için neden 1 ve 2 değil de 1 ve 3 renklerini seçiyoruz?
3. @prop:col-six-colors ispatı neden olduğu gibi 5 renk vermez?
:::
