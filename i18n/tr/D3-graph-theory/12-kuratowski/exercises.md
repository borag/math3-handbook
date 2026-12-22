---
title: Alıştırmalar
source: content/D3-graph-theory/12-kuratowski/exercises.md
source_hash: "ea19b997"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:kur-cube-dual {level=1}
$Q_3$ küpünün dualini ve sekizyüzlünün dualini çizin. Bunlar hangi çizgelerdir? Köşe, ayrıt ve yüz sayılarını @prop:kur-dual-faces ile kontrol edin.
:::

::: exercise exr:kur-dual-dual {level=2}
$G$ bağlantılı bir düzlem çizgesi olsun. $G^{*}$ çizgesinin her yüzünün $G$'nin tek bir köşesini içerdiğini ve $(G^{*})^{*}$ çizgesinin yine $G$ olduğunu gösterin. @prop:kur-dual-faces önermesini kullanın.
:::

::: exercise exr:kur-dual-loops {level=2}
$G$ bağlantılı bir düzlem çoklu çizgesi ve $e$ bir ayrıt olsun. $e^{*}$ ayrıtının ancak ve ancak $e$, $G$'nin bir köprüsüyse $G^{*}$ çizgesinin bir ilmeği olduğunu gösterin. Ayrıca $e^{*}$ ayrıtının ancak ve ancak $e$, $G$'nin bir ilmeğiyse $G^{*}$ çizgesinin bir köprüsü olduğunu gösterin.
:::

::: exercise exr:kur-petersen-two-ways {level=1}
Petersen çizgesinin düzlemsel olmadığını iki yolla gösterin. Önce Euler formülünü ve çizgenin 5'ten kısa döngüsü olmadığı bilgisini kullanın. Sonra @fig:kur-subdivision içindeki alt çizgeden farklı bir Kuratowski alt çizgesi kullanın.
:::

::: exercise exr:kur-k44-matching {level=1}
$K_{4,4}$ çizgesinden bir mükemmel eşleme silin. Sonuç düzlemsel midir? $K_6$ çizgesinden bir mükemmel eşleme silin. Sonuç düzlemsel midir?
:::

::: exercise exr:kur-cubic-minor {level=2}
$H$, en büyük derecesi en çok 3 olan bir çizge olsun. $H$'nin ancak ve ancak $G$'nin bir topolojik minörüyse $G$'nin bir minörü olduğunu gösterin.
:::

::: exercise exr:kur-outerplanar {level=3}
Bütün köşeleri dış yüzün sınırında olan bir çizimi varsa çizgeye [dış düzlemsel]{.idx} denir.

1. $G$'nin, ancak ve ancak $G$'nin bütün köşelerine bağlanan yeni bir $v$ köşesiyle elde edilen $G + v$ çizgesi düzlemselse dış düzlemsel olduğunu gösterin.
2. $G$'nin, ancak ve ancak $K_4$'ün hiçbir altbölüntüsünü ve $K_{2,3}$'ün hiçbir altbölüntüsünü içermiyorsa dış düzlemsel olduğunu gösterin.
:::

::: exercise exr:kur-program-planarity {level=1 compute=true}
Şu çizgelerden hangilerinin düzlemsel olduğuna karar vermek için `examples/D3/planarity` içindeki `Embed` ve `Kuratowski` fonksiyonlarını kullanın: bir ayrıt daha eklenmiş $K_{3,3}$, bir mükemmel eşlemesi silinmiş $K_6$, $Q_4$ küpü ve bir köşesi silinmiş Petersen çizgesi. Düzlemsel olmayan her çizge için, programın bulduğu Kuratowski alt çizgesinin türünü yazın.
:::

::: exercise exr:kur-tutte-prism {level=1 compute=true}
Üçgen prizmanın bir dış üçgeni $u_1 u_2 u_3$, bir iç üçgeni $v_1 v_2 v_3$ ve $u_i v_i$ ayrıtları vardır. $u_1$, $u_2$, $u_3$ köşelerini $(0, 0)$, $(3, 0)$ ve $(0, 3)$ noktalarına koyun ve Tutte çizimini elle hesaplayın. Sonra `Tutte` fonksiyonunun kullandığı $(0, 0)$, $(1, 1)$ ve $(2, 4)$ köşe noktalarıyla aynısını yapın ve sonucu programla kontrol edin.
:::

::: exercise exr:kur-tutte-two-connected {level=2}
@eq:kur-barycentre denkleminin bir iç köşeyi çokgenin bir kenarına koyduğu, 2-bağlantılı bir düzlemsel çizge ve bir yüz döngüsü $C$ verin. İki iç köşenin aynı noktaya gittiği başka bir örnek verin. @prop:kur-barycentre-solution ispatının hangi adımı ilk durumda bozulur?
:::

::: exercise exr:kur-dmp-k33 {level=2}
@alg:kur-dmp algoritmasını $K_{3,3}$ üzerinde, bir 6-döngüden başlayarak elle çalıştırın. Algoritmanın kabul edilebilir yüzü olmayan bir parçacığa ulaştığını gösterin.
:::

::: exercise exr:kur-blocks {level=1}
Bir çizgenin ancak ve ancak bloklarının her biri düzlemselse düzlemsel olduğunu gösterin.
:::

::: exercise exr:kur-degree-five-count {level=1}
$T$, en küçük derecesi 5 olan bir düzlem üçgenlemesi olsun ve $n_d$ onun derecesi $d$ olan köşelerinin sayısı olsun. $n_5 = 12 + \sum_{d \ge 7} (d - 6)\, n_d$ olduğunu gösterin. Buradan $T$'nin en az 12 köşesi olduğunu çıkarın ve tam 12 köşeli bir örnek verin.
:::

::: exercise exr:kur-heawood-table {level=1 compute=true}
$g = 0, 1, \dots, 10$ için $H(g)$ değerini `Heawood` ile hesaplayın. Her $g$ için $h = H(g)$ değerinin $(h - 3)(h - 4) \le 12 g < (h - 2)(h - 3)$ koşulunu sağladığını kontrol edin.
:::

::: exercise exr:kur-k4-rotation {level=1 compute=true}
$K_4$ çizgesinin 16 döndürme sistemi vardır. Her birinin yüz yürüyüşü sayısını `Faces` ile ve her cins için döndürme sistemi sayısını bulun. $f$ sayısının neden her zaman çift olduğunu açıklayın.
:::

::: exercise exr:kur-genus-k5-k33 {level=2}
$\gamma(K_5) = \gamma(K_{3,3}) = 1$ olduğunu gösterin. $n \ge 3$ köşeli bağlantılı bir iki parçalı çizge ve cinsi $g$ olan bir döndürme sistemi için $m \le 2(n - 2 + 2g)$ olduğunu gösterin.
:::

::: exercise exr:kur-genus-kn-lower {level=2}
$n \ge 3$ için $\gamma(K_n) \ge (n - 3)(n - 4)/12$ olduğunu göstermek üzere @eq:kur-genus-edges eşitsizliğini kullanın. Bu, @thm:kur-ringel-youngs teoreminin kolay yarısıdır. Bu, $K_8$ için ne verir?
:::

::: exercise exr:kur-papers-kuratowski {level=4}
Kuratowski'nin makalesini [@kuratowski1930] ve Thomassen'in ispatını [@thomassen1981] okuyun. Kuratowski düzlemdeki eğrilerle, Thomassen çizgelerle çalışır. Thomassen'in lemması (@thm:kcon-contractible-edge) Kuratowski'nin ispatının hangi adımlarının yerini alır? Wagner'in makalesiyle [@wagner1937] de karşılaştırın.
:::

::: exercise exr:kur-papers-drawing {level=4}
Tutte'nin “How to draw a graph” makalesini [@tutte1963] ve Hopcroft ile Tarjan'ın makalesini [@hopcroft1974] okuyun. 3-bağlantılı çizgelerin hangi özelliği Tutte çizimini kesişmesiz yapar? Hopcroft ve Tarjan'ın doğrusal çalışma süresini hangi veri yapısı sağlar?
:::

::: exercise exr:kur-papers-four-color {level=4}
Gonthier'nin anlatımını [@gonthier2008] ve Robertson, Sanders, Seymour ve Thomas'ın makalesini [@robertson1997] okuyun. Her ispat için okuyucunun nelere güvenmesi gerektiğini listeleyin. Sonra Ringel ve Youngs'ın $K_n$ çizgesinin cinsini nasıl belirlediğini [@ringel1968] okuyun ve cinsi $g \ge 1$ olan yüzeyler için neden bilgisayara gerek olmadığını açıklayın.
:::
