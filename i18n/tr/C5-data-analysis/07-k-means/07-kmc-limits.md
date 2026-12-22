---
title: "Kümelemenin yapamayacakları"
source: content/C5-data-analysis/07-k-means/07-kmc-limits.md
source_hash: "5136dd11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:kmc-opening, kümelemenin doğru bir cevabı olmadığını söyledi. Kleinberg bunu bir teoreme dönüştürdü [@kleinberg2002].

## Kleinberg'in olanaksızlık teoremi

$S$, $n \ge 2$ noktalı bir küme olsun. $S$ üzerinde bir uzaklık fonksiyonu her $i \ne j$ çiftine bir $d(i, j) = d(j, i) > 0$ sayısı verir ve $d(i, i) = 0$'dır. Üçgen eşitsizliğini sağlaması gerekmez. Bir $f$ kümeleme fonksiyonu, $S$ üzerindeki her $d$ uzaklık fonksiyonunu $S$'nin bir $f(d)$ bölüntüsüne götürür. Kleinberg üç özellik istedi.

1. Ölçek değişmezliği: her $d$ ve her $\alpha > 0$ için $f(\alpha d) = f(d)$'dir. Uzaklığın birimleri önemli değildir.
2. Zenginlik: $S$'nin her bölüntüsü bir $d$ için $f(d)$'dir. Hiçbir bölüntü, kümelerin sayısı dahil, önceden dışlanmaz.
3. Tutarlılık: $\Gamma = f(d)$ olsun ve $d'$, $\Gamma$'nın aynı kümesindeki $i$ ve $j$ için $d'(i, j) \le d(i, j)$, farklı kümelerdeki $i$ ve $j$ için $d'(i, j) \ge d(i, j)$ koşulunu sağlasın. O zaman $f(d') = \Gamma$'dır. Kümeleri sıkılaştırmak ve birbirinden uzaklaştırmak onları değiştirmez.

::: theorem thm:kmc-kleinberg (Kleinberg)
$n \ge 2$ için, $n$ noktalı bir küme üzerindeki hiçbir kümeleme fonksiyonu aynı anda hem ölçek değişmez hem zengin hem de tutarlı değildir.
:::

::: lean thm:kmc-kleinberg
:::

Teoremi ispatsız ifade ediyoruz; ispatı @exr:kmc-kleinberg izler. Kleinberg, tek bağlantıyla ve birleştirmenin ne zaman duracağına ilişkin üç kuralla, özelliklerden herhangi ikisinin birlikte sağlanabileceğini gösterir. $k$ kümede durmak ölçek değişmezliğini ve tutarlılığı verir, ama zenginliği vermez, çünkü kümelerin sayısı sabittir. Yalnızca sabit bir $r$'den daha yakın çiftleri birleştirmek zenginliği ve tutarlılığı verir, ama ölçek değişmezliğini vermez. Yalnızca en büyük uzaklığın $\alpha$ katından daha yakın çiftleri birleştirmek ölçek değişmezliğini ve zenginliği verir, ama tutarlılığı vermez.

Demek ki her yöntem bir özellikten vazgeçer. Sabit bir $k$ ile k-ortalamalar zengin değildir ve Kleinberg onun genel olarak tutarlı olmadığını da gösterir: kümeleri birbirinden uzaklaştırmak en iyi bölüntüyü değiştirebilir.

## k-ortalamalar yuvarlak kümeler ister

k-ortalamaların yanlılığı @prop:kmc-voronoi önermesinden çıkar. Optimal bir bölüntü, ortalamalarının Voronoi bölüntüsüdür; dolayısıyla kümeler hiperdüzlemlerle ayrılır ve her küme dışbükey bir hücrede bulunur. Birbirinin çevresinden dolanan kümeler sonuç olarak çıkamaz. @fig:kmc-rings, ortak bir merkezin çevresinde her biri 150 noktalı iki halka gösterir. $k = 2$ ile k-ortalamalar düzlemi merkezden geçen bir doğruyla keser ve her küme her halkanın yarısını alır.

::: figure fig:kmc-rings {fig=c5-kmc-rings width=0.95}
Yarıçapları 1 ve 3 olan, yarıçapta standart sapması 0.1 olan normal gürültülü, her biri 150 noktalı iki halka. Solda: $k = 2$ ile k-ortalamalar (20 çalıştırmanın en iyisi) düzlemi bir sol ve bir sağ yarıya böler; iki merkezi büyük noktalardır. Halkalara göre düzeltilmiş Rand indeksi $-0.0012$'dir. Sağda: iki kümede kesilen tek bağlantı, 1 indeksiyle iki halkayı bulur.
:::

Bu, aramanın bir başarısızlığı değildir. İki yarı için $W = 1005.77$'dir ve iki halkanın $W$'si daha büyüktür, çünkü dış halkanın kendi ortalaması çevresindeki yayılımı büyüktür. Demek ki yarıları yeğleyen, k-ortalamalar probleminin kendisidir. Tek bağlantı halkaları bulur, çünkü en küçük kapsayan ağacın 1.4506 uzunluğundaki en uzun ayrıtı halkaları birleştirir ve sonraki en uzun ayrıt 0.5145'tir. Ama tek bağlantı, birkaç noktayla birleşen iki halkada, @sec:kmc-hierarchical kısmındaki zincirleme yüzünden başarısız olurdu.

Kareler toplamının ikinci bir yanlılığı vardır. Her noktayı aynı sayar, dolayısıyla yayılımı büyük olan büyük bir grup, küçük ve sıkı bir gruptan çok daha fazla öder. Grupların büyüklükleri ya da yayılımları çok farklı olduğunda k-ortalamalar çoğu zaman büyük grubu böler ve küçük grubu onun bir parçasına katar. Uzamış gruplar da, @fig:kmc-linkage içindeki şeritlerin Ward bağlantısı için gösterdiği gibi, aynı biçimde başarısızlığa yol açar.

Bu cildin Bölüm 8'i, her kümenin kendi büyüklüğü, ortalaması ve kovaryansı olduğu bir normal dağılımlar karışımını veriye uydurur. Lloyd algoritması, bütün kovaryanslar aynı küçük $\sigma$ ile $\sigma^2 I$ olduğunda onun limitidir. Bölüm 9 noktaları, yakın komşular çizgesinin özvektörleriyle kümeler ve halkaları bulur.

::: check chk:kmc-limits
1. Tek bağlantıyı $k$ kümede durdurmanın ölçek değişmez olduğunu gösterin.
2. k-ortalamalardan gelen bir bölüntünün, dışbükey örtüleri örtüşen iki kümesi olabilir mi? Optimal bir bölüntü için @prop:kmc-voronoi önermesini kullanın.
3. $n \ge 2$ iken sabit bir $k$ neden bir kümeleme fonksiyonunun zengin olmamasına yol açar?
:::
