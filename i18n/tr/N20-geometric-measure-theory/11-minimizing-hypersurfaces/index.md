---
title: Alanı en küçükleyen hiperyüzeylerin düzgünlüğü
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/index.md
source_hash: "b78a41e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük alanlı bir hiperyüzey zayıf bir nesne olarak bulunur: sınırı çok düzensiz olabilen sonlu çevreli bir küme olarak. Bu hiperyüzey gerçekte ne kadar pürüzsüzdür? Düzlemde köşesi olan bir sınır hiçbir zaman en kısa sınır değildir, çünkü köşeyi kesip atan bir kesme daha kısadır. @fig:mnsr-opening bu kesmeyi ve kazandırdığı uzunluğu gösteriyor. Bu bölüm, bu akıl yürütmeden daha yüksek boyutlarda geriye ne kaldığını bulur.

::: figure fig:mnsr-opening {fig=n20-mnsr-opening width=0.95}
(a) Açısı $\theta$ olan bir köşe ve köşe noktasından $t$ uzaklığında bir kesme. (b) $t$'nin birimi başına kazanılan uzunluk, $\theta$'nın fonksiyonu olarak. Bütün $\theta < 180°$ için pozitiftir.
:::

Planın üç adımı vardır. Birincisi, *bir* yuvarda neredeyse düz olan en küçük alanlı bir sınır, daha küçük bir yuvarda pürüzsüzdür. İkincisi, sınırı herhangi bir noktada büyütürsek limitte bir koni görürüz ve böyle bir koni düz olduğunda nokta pürüzsüzdür. Üçüncüsü, yüksek boyutlardaki koniler daha düşük boyutlardaki konilere indirgenir. Böylece tekil küme küçüktür ve ne kadar küçük olduğunu bir sayı belirler: en küçük alanlı tekil bir koninin bulunduğu ilk boyut.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir kümenin en küçük çevreye sahip olmadığına bir rakip küme ile karar vermek;
- çevreyi en küçükleyen bir kümenin küçük yuvarlardaki hacmi ve çevresi için iki yandan sınırlar ispatlamak;
- çevreyi en küçükleyen kümelerin bir limitinin de çevreyi en küçükleyen bir küme olduğunu göstermek ve neyin yakınsadığını söylemek;
- çevreyi en küçükleyen kümeler ile minimal yüzey denkleminin çözümleri arasında geçiş yapmak;
- Allard teoremiyle küçük bir fazlalıktan düzgünlük elde etmek;
- bir kümenin bir noktadaki büyütme konilerini bulmak ve bunları noktanın regüler olup olmadığına karar vermek için kullanmak;
- tekil kümenin boyutu için sınırı Federer boyut indirgemesiyle ispatlamak;
- $\mathbb{R}^2$ içinde ve $\mathbb{R}^3$ içinde tekil en küçükleyen koni olmadığını göstermek;
- hangi kümelerin hemen hemen en küçükleyen olduğunu ve bunlar hakkında ne bilindiğini söylemek;
- bir minimal grafiği Newton yöntemiyle hesaplamak ve sonucu test etmek.

## Ön koşullar

N6'dan: yakınsaklık teoremleri (@thm:mct-fatou, @thm:mct-dominated). N11'den: zayıf çözümlerin pürüzsüzlüğü (@thm:edg-smooth, @ex:edg-area), minimal yüzey denklemi (@def:eql-minimal-surface) ve iki çözümün karşılaştırılması (@thm:eql-comparison).

Bölüm 1'den: Hausdorff ölçüsü ve içeriği (@def:hcov-hausdorff, @prop:hcov-content-density) ve zayıf yıldız limitler (@prop:hcov-weak-limits). Bölüm 3'ten: bir grafiğin alanı (@prop:arco-surfaces). Bölüm 6'dan: çevre ve indirgenmiş sınır (@def:fper-perimeter, @def:fper-reduced-boundary), kompaktlık (@thm:fper-compactness), izoperimetrik eşitsizlikler (@cor:fper-isoperimetric, @thm:fper-relative), bir yuvarla kesme (@lem:fper-cut) ve De Giorgi ile Federer'in teoremleri (@thm:fper-degiorgi, @thm:fper-federer). Bölüm 10'dan: birinci varyasyon (@thm:vrfd-first-variation), monotonluk formülü (@thm:vrfd-monotonicity) ve Allard teoremi (@thm:vrfd-allard).

“Kısım 11.3” ve benzerleri bu bölüme gönderme yapar. Her zaman $n \ge 2$ olur ve $U$, $\mathbb{R}^n$'nin açık bir alt kümesidir. $W$'nin kapanışı $U$'nun kompakt bir alt kümesiyse $W \Subset U$ yazarız. $B(x, r)$ yuvarı açıktır, $\overline{B}(x, r)$ ise kapalıdır. $\mathbb{R}^m$'nin birim yuvarının hacmi $\omega_m$'dir. $C$ harfi bir sabiti ya da bir koniyi gösterir.
