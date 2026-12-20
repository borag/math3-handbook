---
title: Kompakt yüzeyler
source: content/G3-curves-and-surfaces/06-gauss-curvature/05-gcv-compact.md
source_hash: "c6048e08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simidin $K > 0$ olan noktaları ve $K < 0$ olan noktaları vardır, kürede ise her yerde $K > 0$'dır. Silindirde $K = 0$'dır, eyerin merkezine yakın yerlerde $K < 0$'dır, ama ikisi de kompakt değildir. Bu kısım, $\mathbb{R}^3$ içindeki kompakt bir yüzeyin her zaman $K > 0$ olan bir noktası olduğunu gösterir.

## En uzak nokta

::: theorem thm:gcv-compact-elliptic (Kompakt bir yüzeyin eliptik bir noktası vardır)
$S$ kompakt bir regüler yüzey olsun ve $\mathbf{p}_0$, $S$ üzerinde orijine en uzak olan bir nokta olsun. Uzaklığı $r > 0$ olsun. O zaman $K(\mathbf{p}_0) \ge 1/r^2$'dir. Özellikle, $S$ yüzeyinin $K > 0$ olan bir noktası vardır.
:::

::: proof
$f(\mathbf{q}) = \lVert \mathbf{q} \rVert^2$ fonksiyonu [[compact-set|kompakt küme]] $S$ üzerinde süreklidir, bu yüzden bir $\mathbf{p}_0$ noktasında en büyük değeri $r^2$'yi alır (@thm:extreme-value-rn). Bir yüzeyin $\mathbf{0}$ dışında da noktaları vardır, bu yüzden $r > 0$'dır.

$\boldsymbol{\alpha}$, $S$ üzerinde birim hızlı ve $\boldsymbol{\alpha}(0) = \mathbf{p}_0$ olan bir eğri olsun ve $g(t) = \lVert \boldsymbol{\alpha}(t) \rVert^2$ olsun. O zaman $g$'nin $0$'da bir yerel maksimumu vardır. Yani $g'(0) = 2\langle \boldsymbol{\alpha}'(0), \mathbf{p}_0 \rangle = 0$'dır ve $\mathbf{p}_0$, $\mathbf{p}_0$ noktasındaki her teğet vektöre ortogonaldir. $\mathbf{p}_0$ yakınında birim normali $\mathbf{N}(\mathbf{p}_0) = \mathbf{p}_0/r$ olacak biçimde seçin. Ayrıca
$$ g''(0) = 2\big( \lVert \boldsymbol{\alpha}'(0) \rVert^2 + \langle \boldsymbol{\alpha}''(0), \mathbf{p}_0 \rangle \big) = 2\big( 1 + r\,k_n \big) \le 0 , $$
burada $k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}_0) \rangle$, $\boldsymbol{\alpha}$ eğrisinin normal eğriliğidir (@def:gmap-normal-curvature). Yani $k_n \le -1/r$'dir. $\mathbf{p}_0$ noktasındaki her birim teğet vektör böyle bir eğrinin teğetidir, bu yüzden $k_1 \le -1/r$ ve $k_2 \le -1/r$'dir. O zaman $K(\mathbf{p}_0) = k_1k_2 \ge 1/r^2$ olur.
:::

Orijin merkezli $r$ yarıçaplı küre $S$ yüzeyini içerir ve ona $\mathbf{p}_0$ noktasında değer. $\mathbf{p}_0$ yakınında yüzey bu kürenin içinde kalır, bu yüzden her doğrultuda en az küre kadar bükülür. @fig:gcv-compact içindeki resim, bir çıkıntısı olan bir yüzeyi, onun en uzak noktasını ve küreyi gösterir.

::: figure fig:gcv-compact {fig=g3-gcv-compact width=1.0}
Solda: kapalı bir yüzey, yani pürüzsüz bir çıkıntısı olan birim küre ve onu içeren, orijin merkezli $r = 1.4$ yarıçaplı küre; küre iki çemberiyle çizilmiştir. İki yüzey en uzak nokta $\mathbf{p}_0$'da birbirine değer. Sağda: orijinden, $\mathbf{p}_0$'dan ve düşey eksenden geçen düzlemle alınan kesit. $\mathbf{p}_0$ yakınında kesit, $r$ yarıçaplı çemberin içinde kalır.
:::

İspat yalnızca $S$ üzerindeki eğrilerin ikinci türevlerini kullanır. Bu yüzden teorem, şekil operatörünün ve $K$'nin pürüzsüz yüzeylerdeki gibi tanımlandığı $C^2$ sınıfından her kompakt yüzey için geçerlidir.

## İki sonuç

::: corollary cor:gcv-no-compact-nonpositive (Her yerde K ≤ 0 olan kompakt yüzey yoktur)
$\mathbb{R}^3$ içinde, her noktasında $K \le 0$ olan kompakt bir regüler yüzey yoktur. Özellikle, her noktasında $K = 0$ olan kompakt bir yüzey yoktur.
:::

Yani her noktasında $K = 0$ olan düz bir simit, $\mathbb{R}^3$ içinde pürüzsüz bir yüzey olamaz. Bölüm 7, karşıt kenarları yapıştırılmış karenin $K = 0$ olan bir birinci temel forma sahip olduğunu gösterir. Bölüm 12, onun gömülmesi sorusuna geri döner.

::: corollary cor:gcv-no-compact-minimal (Her yerde H = 0 olan kompakt yüzey yoktur)
$\mathbb{R}^3$ içinde, her noktasında $H = 0$ olan kompakt bir regüler yüzey yoktur.
:::

::: proof
@thm:gcv-compact-elliptic ispatında $\mathbf{p}_0$'da $k_1 \le -1/r$ ve $k_2 \le -1/r$'dir. Yani $H(\mathbf{p}_0) \le -1/r$'dir, diğer normalle ise $H(\mathbf{p}_0) \ge 1/r$'dir. Her iki durumda da $H(\mathbf{p}_0) \ne 0$'dır.
:::

Her noktasında $H = 0$ olan yüzeyler, Bölüm 11'deki minimal yüzeylerdir. Bir telin gerdiği sabun filmi bunlardan birinin modelidir. Sonuç, sabun filminin teline ihtiyacı olduğunu söyler: sınırı olmayan kompakt bir yüzey olarak kendi üzerine kapanamaz.

::: check chk:gcv-compact
1. $a > b > c > 0$ olsun. $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidinin orijine en uzak noktasını ve oradaki $K$ için @thm:gcv-compact-elliptic ile bulunan sınırı bulun. Bunu bu noktadaki $K = a^2/(b^2c^2)$ formülüyle karşılaştırın.
2. @eq:gmap-torus simidinin en uzak noktalarını bulun ve @thm:gcv-compact-elliptic sınırını @eq:gcv-torus ile kontrol edin.
:::
