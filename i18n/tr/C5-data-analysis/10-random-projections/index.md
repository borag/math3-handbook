---
title: "Rastgele izdüşümler ve Johnson-Lindenstrauss lemması"
source: content/C5-data-analysis/10-random-projections/index.md
source_hash: "abee984d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:jll-opening içindeki resim, Bölüm 1'in 1797 el yazısı rakamını 32'ye 32 piksellik bit eşlemler olarak, yani $\mathbb{R}^{1024}$'ün noktaları olarak alır [@alpaydin1998]. Rastgele normal sayılardan oluşan bir matris onları $\mathbb{R}^k$'ye gönderir; burada $k$, 1024'ten çok daha küçüktür.

::: figure fig:jll-opening {fig=c5-jll-opening width=0.95}
$\mathbb{R}^{1024}$'ün noktaları olarak 1797 bit eşlem, bağımsız standart normal sayılardan oluşan bir $G$ matrisiyle (tohum 10) $x \mapsto Gx/\sqrt{k}$ dönüşümü altında $\mathbb{R}^k$'ye gönderilmiştir. Her panel, rastgele 2000 bit eşlem çifti (tohum 12) için, uzaklığın dönüşümden sonraki karesinin dönüşümden önceki karesine oranının histogramıdır. Soldan sağa $k = 10$, $40$ ve $160$. Oranların standart sapmaları 0.399, 0.218 ve 0.119'dur; bunlar $\sqrt{2/k} = 0.447$, $0.224$ ve $0.112$ değerlerine yakındır.
:::

Dönüşüm veriye bakmaz, yine de oranlar 1'in çevresinde toplanır ve $k$ büyüdükçe 1'e daha çok yaklaşır. $k = 160$ için 2000 oranın her biri 0.673 ile 1.515 arasındadır.

Bu bölüm bunun nedenini Johnson ve Lindenstrauss'un lemmasıyla açıklar. $O(\varepsilon^{-2} \log n)$ boyuta giden rastgele bir dönüşüm, $d$ boyutu ne olursa olsun, $n$ noktanın bütün uzaklık karelerini $1 \pm \varepsilon$ çarpanları içinde korur. Aynı akıl yürütme, bir taslak üzerinde en küçük kareleri verir ve C3'ün rastgele tekil değer ayrışımını açıklar.

Programlar `examples/C5/sketch/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- veriyi Gauss matrisleri ve işaret matrisleriyle izdüşürmek ve bütün ikili uzaklıkların bozulmasını ölçmek;
- alt Gauss rastgele değişkenleri tanımlamak, kuyruk sınırlarını ve ağırlıklı toplamlarının sınırını ispatlamak;
- ki-kare ortalamasının kuyruk sınırını ve Johnson-Lindenstrauss lemmasını ispatlamak ve lemmanın satır sayısını hesaplamak;
- kürenin bir ağını kurmak ve $O(d/\varepsilon^2)$ rastgele satırın, boyutu $d$ olan bir alt uzayı gömdüğünü ispatlamak;
- en küçük kareleri bir taslak üzerinde çözmek ve artığını sınırlamak;
- C3'ün rastgele tekil değer ayrışımını bir rastgele izdüşüm olarak okumak ve en yakın komşular için rastgele izdüşümleri temel bileşenlerle karşılaştırmak.

## Ön koşullar

P1'den [[moment-generating-function|moment üreten fonksiyon]] (@def:mgf, @prop:mgf-normal, @thm:mgf-sum-independent), Markov eşitsizliği ve Chernoff sınırı (@thm:markov-inequality, @thm:chernoff-bound), birleşim sınırı (@thm:union-bound), Hoeffding lemması ve eşitsizliği (@lem:lln-hoeffding-lemma, @thm:hoeffding) gerekir. Ayrıca [[standard-normal-distribution|standart normal dağılım]] ve afin dönüşümleri (@thm:normal-affine) gerekir. P2'den [[chi-squared-distribution|ki-kare dağılımı]] ve moment üreten fonksiyonu (@prop:sdist-chi-squared-mgf) gerekir. N3'ten [[epsilon-net|ağlar]] (@def:cpt-epsilon-net) gerekir. A1'den [[least-squares-solution|en küçük kareler]] (@thm:normal-equations, @thm:least-squares-qr), [[singular-value|tekil değerler]], Rayleigh teoremi (@thm:rayleigh) ve [[condition-number|koşul sayısı]] (@def:condition-number) gerekir. C1'den [[preconditioner|ön koşullandırıcı]] (@def:itm-preconditioner), C3'ten [[randomized-svd|rastgele tekil değer ayrışımı]] (@alg:svdc-randomized, @prop:svdc-randomized) gerekir. Bu ciltteki Bölüm 1'den uzaklık kareleri ve Gram matrisi (@def:dmx-gram, @thm:dmx-gram-distance), Bölüm 3'ten ise [[principal-score|temel bileşen skorları]] ve düşük ranklı en iyi yaklaşım (@def:eym-scores, @thm:eym-mirsky-approximation) gerekir.
