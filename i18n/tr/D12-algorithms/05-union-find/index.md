---
title: Birleştir-bul ve ters Ackermann sınırı
source: content/D12-algorithms/05-union-find/index.md
source_hash: "60ef35dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n = 10^6$ elemanla başlayın. Her eleman kendi kümesinde olsun. Rastgele eleman çiftlerinin kümelerini $2n$ kez birleştirin. Her kümeyi bir ağaç olarak tutun ve “$x$ hangi kümede?” sorusunu $x$'ten köke tırmanarak yanıtlayın. @fig:dsu-opening içindeki resim, böyle bir tırmanıştaki düğümlerin ortalama sayısını gösterir. Ranka göre birleştirmeyle tırmanışlar kısa kalır ve ortalama yaklaşık 3'e kadar büyür. Yol sıkıştırma, bir tırmanıştaki her düğümü kökün altına asar ve ortalama bu kez 2'ye yakın kalır. İki kural da yoksa ağaçlar uzar ve $n = 10^4$ için bile ortalama tırmanışta yaklaşık 1150 düğüm vardır.

::: figure fig:dsu-opening {fig=d12-dsu-opening width=0.9}
$n = 10^6$ eleman üzerinde rastgele çiftlerin $2 \cdot 10^6$ birleştirmesi sırasında bir bulma yolundaki düğümlerin ortalama sayısı, her biri $5 \cdot 10^4$ birleştirmeden oluşan 40 blokta. Üç eğri şunlardır: yol sıkıştırma olmadan ranka göre birleştirme, ranka göre birleştirme olmadan yol sıkıştırma ve ikisi birlikte.
:::

Bu bölüm en alttaki eğriyi açıklar. İki kural birlikte kullanıldığında $n$ eleman üzerinde $m$ işlemin $O(m \, \alpha(n))$ adıma mal olduğunu ispatlar. Burada $\alpha$, Ackermann fonksiyonunun tersidir. Uygulamada karşılaşılabilecek her $n$ için $\alpha(n) \le 4$ olur. İspat adım adım kurulur. Yol sıkıştırma olmadan ranka göre birleştirme, her işlem için $O(\log n)$ verir. Yol sıkıştırma, rank blokları üzerinden $O(\log^{*} n)$ sınırını ekler. Sonra Ackermann fonksiyonu, $O(\alpha(n))$ sınırını ispatlayan potansiyeli verir. Alt sınırlar, bu türden hiçbir yapının daha iyisini yapamayacağını gösterir.

Bu yapı, sonraki birçok algoritma için bir araçtır. Kruskal algoritması onu en küçük kapsayan ağaçları kurmak için kullanır ve Bölüm 6, 7 ve 9, bu bölümün `unionfind` Go paketini içe aktarır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ayrık küme problemini ifade etmek ve onu listelerle, ayrıca ranka göre birleştirme ve yol sıkıştırma kullanan ormanlarla çözmek;
- rankların özelliklerini ve ranka göre birleştirmede her işlem için $O(\log n)$ sınırını ispatlamak;
- küçük argümanlar için $\log^{*}$ değerini, Ackermann fonksiyonunu ve tersini hesaplamak ve rank blokları ile $O(m \log^{*} n)$ sınırını ispatlamak;
- düzeylerin ve yinelemelerin potansiyeliyle $O(m \, \alpha(n))$ sınırını ispatlamak;
- alt sınırları ifade etmek ve yapıyı Kruskal algoritması, en küçük ortak ata ve perkolasyon için kullanmak.

## Ön koşullar

D1'in Bölüm 11'inden [[rooted-tree|köklü ağaçları]], [[forest|ormanları]], [[minimum-spanning-tree|en küçük kapsayan ağaçları]], Kruskal algoritmasını (@alg:kruskal) ve büyüklüğe göre birleştirmeli birleştir-bul yapısını (@alg:union-find, @prop:tree-union-size) bilmeniz gerekir. D1'in Bölüm 10'undan [[connected-component|bileşenleri]] ve [[depth-first-search|derinlik öncelikli aramayı]] bilmeniz gerekir. Bölüm 1'den [[amortized-cost|amortize maliyetleri]] ve [[potential-method|potansiyel yöntemini]] (@def:amz-potential, @thm:amz-potential-method) bilmeniz gerekir. F1'den [[partition|bölüntüleri]] ve [[equivalence-relation|denklik bağıntılarını]] bilmeniz gerekir. Okuldan logaritmaları ve yinelenen fonksiyonları bilmeniz gerekir.
