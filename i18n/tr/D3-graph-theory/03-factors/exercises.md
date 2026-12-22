---
title: Alıştırmalar
source: content/D3-graph-theory/03-factors/exercises.md
source_hash: "a830cf10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fctr-small {level=1}
1. $K_4$ ve $K_{3,3}$ için birer 1-faktörizasyon bulun.
2. $K_5$'in her 2-faktörünün bir Hamilton döngüsü olduğunu gösterin ve $K_5$ için bir Hamilton ayrışımı bulun.
3. $K_4$'ün hiçbir mükemmel eşlemesinin bir üçgenin üç ayrıtının üçünden de kaçınmadığını gösterin. Böylece @thm:fctr-schonberger içindeki iki sayısı üçe çıkarılamaz.
:::

::: exercise exr:fctr-figures {level=1 compute=true}
Bu bölümdeki resimleri kontrol etmek için `examples/D3/factors` programlarını kullanın.

1. `Walecki(3)` çıktısını yazdırın ve döngüleri @fig:fctr-walecki ile karşılaştırın.
2. @fig:fctr-euler-split içindeki sekizyüzlüyü kurun ve `TwoFactorization` ile ayırın. Sonuç, @fig:fctr-two-factor içindeki faktörizasyon mudur?
3. Petersen çizgesi üzerinde `FFactor` fonksiyonunu bütün $v$ için $f(v) = 1$ ve bütün $v$ için $f(v) = 2$ alarak çalıştırın ve faktörlerin derecelerini kontrol edin.
:::

::: exercise exr:fctr-claw-check {level=1}
Şu çizgelerden hangileri pençesizdir: $C_n$ döngüsü, $K_n$ tam çizgesi, $K_{2,2}$ tam iki parçalı çizgesi, $Q_3$ küpü ve $K_4$'ün ayrıt çizgesi?
:::

::: exercise exr:fctr-count-k6 {level=2}
$K_6$'nın tam olarak altı 1-faktörizasyonu olduğunu gösterin. Önce $01$ ayrıtını içeren mükemmel eşlemeleri sayın, sonra $K_6$'dan bunlardan biri çıkarıldığında kalan çizgenin 1-faktörizasyonlarını sayın.
:::

::: exercise exr:fctr-hamiltonian-cubic {level=2}
Bir Hamilton döngüsü olan her kübik çizgenin 1-faktörize edilebilir olduğunu ispatlayın.
:::

::: exercise exr:fctr-gadget-count {level=2}
Bütün $v$ için $f(v) \le \deg_G(v)$ olsun. @thm:fctr-gadget ispatında $G$'nin her $f$-faktörünün, $G_f$'nin tam olarak $\prod_v (\deg_G(v) - f(v))!$ mükemmel eşlemesinden geldiğini gösterin. $n$ köşeli kübik bir çizgenin tek bir mükemmel eşlemesine $G_f$'nin kaç mükemmel eşlemesi karşılık gelir?
:::

::: exercise exr:fctr-claw-critical {level=2}
Köşe sayısı tek sayı olan her 2-bağlantılı pençesiz çizgenin faktör-kritik olduğunu ispatlayın (@def:gmat-factor-critical).
:::

::: exercise exr:fctr-paths-two {level=2}
$H$, ayrıt sayısı çift olan bağlantılı bir çizge olsun. $H$'nin ayrıtlarının uzunluğu 2 olan yollara ayrıldığını ispatlayın. $H$'nin ayrıt çizgesi için @thm:fctr-sumner teoremini kullanın.
:::

::: exercise exr:fctr-erdos-gallai-small {level=2 compute=true}
@thm:fctr-erdos-gallai ile şu dizilerden hangilerinin basit bir çizgenin dereceleri olduğuna karar verin: $3, 3, 2, 2, 2$; $\ 5, 5, 4, 3, 2, 1$; $\ 3, 3, 3, 3, 3, 3$. Çizge varsa çizin. Sonra cevaplarınızı $K_n$ üzerinde `FFactor` ile kontrol edin.
:::

::: exercise exr:fctr-plesnik-sharp {level=3}
$r \ge 3$ tek sayı olsun. Köşe sayısı çift olan, mükemmel eşlemesi olmayan, $r$-düzenli ve $(r - 2)$-ayrıt-bağlantılı bir çizge kurun. Böylece @thm:fctr-regular-edge-connected içindeki ayrıt bağlantılılığı koşulu zayıflatılamaz. $r = 3$ durumu olan @fig:tutte-odd içindeki çizgeden başlayın.
:::

::: exercise exr:fctr-bipartite-coloring {level=3}
1. En büyük derecesi $\Delta$ olan bir iki parçalı çoklu çizgenin, $\Delta$-düzenli bir iki parçalı çoklu çizgenin alt çizgesi olduğunu gösterin.
2. Kőnig'in ayrıt boyama teoremini çıkarın: iki parçalı her çoklu çizgenin $\Delta$ renkli bir ayrıt boyaması vardır.
:::

::: exercise exr:fctr-petersen-paper {level=4}
[@petersen1891] makalesinin ilk kısmını okuyun. Petersen, polinomlarla ilgili bir soruyu yanıtlamak için çizgeleri inceledi. Bağlantıyı ve kapsayan bir alt çizgeye neden faktör dendiğini açıklayın.
:::

::: exercise exr:fctr-tutte-paper {level=4}
@thm:fctr-f-factor içindeki gerekliliği ispatlayın: $H$ bir $f$-faktör olsun ve $G - S - T$ çizgesinin her $C$ tek bileşeni için $H$'nin $C$'den $S$'ye giden bir ayrıtı veya $G - H$'nin $C$'den $T$'ye giden bir ayrıtı olduğunu gösterin. Sonra [@tutte1954] makalesinin yeterliliği düzenekten nasıl ispatladığını okuyun.
:::

::: exercise exr:fctr-sumner-square {level=4}
Bir $G$ çizgesinin *karesi* $G^2$'nin köşeleri $G$'nin köşeleridir ve iki köşe, $G$ içindeki uzaklıkları 1 ya da 2 ise komşudur. Sumner [@sumner1974] makalesinde, köşe sayısı çift olan bağlantılı bir çizgenin karesinin bir mükemmel eşlemesi olduğunu ispatladı.

1. Bağlantılı bir çizgenin karesinin pençesiz olmak zorunda olmadığını gösterin, yani bu sonuç @thm:fctr-sumner teoreminden çıkmaz.
2. Teoremi ispatlayın. Bir kapsayan ağaç alın ve en büyük derinlikteki bir yaprağı bir kardeşiyle ya da ebeveyniyle eşleyin.
:::
