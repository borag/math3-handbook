---
title: "Kuazi izometriler ve Švarc-Milnor lemması"
source: content/G17-geometric-group-theory/02-quasi-isometries/index.md
source_hash: "500452d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}^2$'nin noktalarına gittikçe daha uzaktan bakın. Yakından, aralarında boşluklar olan tek tek noktalar görürsünüz. Çok uzaktan boşluklar görülemeyecek kadar küçüktür ve resim dolu bir karedir (@fig:qiso-opening). Bir kelime metriği de aynı biçimde davranır: yeni bir üreteç kümesi küçük uzaklıkları değiştirir ama büyük uzaklıklardaki şekil kalır. Bu bölüm bunu kesinleştirir.

::: figure fig:qiso-opening {fig=g17-qiso-opening width=1.0}
$\mathbb{Z}^2$'nin $[-3, 3]^2$, $[-9, 9]^2$ ve $[-27, 27]^2$ karelerindeki noktaları; karenin boyu da noktaların boyu da hepsinde aynı çizilmiştir.
:::

Bir kuazi izometri uzaklıkları bir çarpan ve bir hata farkıyla korur. Ana teorem, bir grubun, üzerinde iyi etki ettiği her uzaya kuazi izometrik olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün kuazi izometri olduğunu ya da olmadığını açık sabitlerle göstermek;
- Švarc-Milnor lemmasının varsayımlarını kontrol etmek ve lemmayı kompakt bir uzayın temel grubu için kullanmak;
- hiperbolik düzlemi döşeyen sekizgenleri ve onları hareket ettiren yüzey grubunu inşa etmek;
- iki grubun kuazi izometrik olmadığını, kuazi izometrilerin koruduğu bir özellikle ispatlamak;
- $\mathbb{Z}^n$'nin asimptotik konisini hesaplamak.

## Ön koşullar

Bölüm 1'den kelime metriklerine (@def:wmet-word-metric), jeodezik uzaylara (@def:wmet-geodesic-space), ortak ölçülebilir gruplara (@def:wmet-commensurable) ve Dehn fonksiyonlarına (@def:wmet-dehn-function) ihtiyacınız var. A3'ten Cayley çizgelerine ve sunumlara (@def:cos-cayley-graph, @def:pres-presentation), G5'ten de örtü uzaylarına (@def:covr-covering, @thm:covr-deck-group) ve yüzey gruplarına (@prop:svk-surfaces) ihtiyacınız var. Kısım 2.4, G3'teki hiperbolik düzlemi (@def:ccs-hyperbolic-plane), Kısım 2.7 ise ultrafiltreleri (@def:club-ultrafilter) kullanır.

Bu bölümdeki bütün metrik uzaylar boş kümeden farklıdır. $B(x, r)$, $x$ merkezli $r$ yarıçaplı kapalı yuvardır. Sonlu üreteçli bir $G$ grubunun bir $d(g, h) = |g^{-1}h|$ kelime metriği vardır. $\mathrm{Cay}(G, S)$ Cayley çizgesinin ayrıtlarının uzunluğu $1$'dir ve $G$ bu çizge üzerinde soldan izometrilerle etki eder.
