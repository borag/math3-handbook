---
title: "Hiperbolik gruplar"
source: content/G17-geometric-group-theory/04-hyperbolic-groups/index.md
source_hash: "4369a7d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki büyük bir üçgende bir kenarın ortası diğer iki kenardan uzak olabilir. Bir ağaçta bu olanaksızdır: her kenar diğer ikisinin içinde ilerler. Hiperbolik düzlem neredeyse bir ağaç gibi davranır. Bir üçgen ne kadar büyük olursa olsun, her kenar diğer ikisine $0.8814$ uzaklığı içinde kalır (@fig:hypg-opening).

::: figure fig:hypg-opening {fig=g17-hypg-opening width=1.0}
Düzlemde, bir ağaçta ve hiperbolik düzlemin disk modelinde birer üçgen. Renkli bölge iki kenarın komşuluğudur; yarıçapı (a)'da $1$, (c)'de $0.8814$'tür. (b)'de üçüncü kenar diğer ikisinin içinde yatar.
:::

Gromov, üçgenlerin bu özelliğini tanım olarak aldı. Bu tanım her jeodezik uzay için, dolayısıyla bir grubun Cayley çizgesi için de anlamlıdır. Bu özellik grubun sunumlarını, kelime problemini, alt gruplarını ve sonsuzdaki şeklini denetler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örneklerde bir uzayın hiperbolik olup olmadığına karar vermek ve bir sabit hesaplamak;
- hiperbolik bir uzaydaki bir kuazi jeodeziğin bir jeodeziğin yakınında kaldığını ispatlamak;
- hiperbolik bir grupta kelime problemini Dehn algoritmasıyla çözmek;
- bir grubun hiperbolik olmadığını, içerdiği bir alt grup yardımıyla göstermek;
- pinpon lemmasıyla serbest alt gruplar bulmak;
- grupları birbirinden ayırt etmek için hiperbolik bir grubun sınırını kullanmak.

## Ön koşullar

Bölüm 1'den jeodezik uzaylar (@def:wmet-geodesic-space), Cayley çizgeleri, bir kelimenin alanı ve Dehn fonksiyonları (@def:wmet-area, @def:wmet-dehn-function) gerekir. Bölüm 2'den kuazi izometriler (@def:qiso-quasi-isometry), Švarc-Milnor lemması (@thm:qiso-svarc-milnor), uzaklığıyla birlikte hiperbolik düzlem (@prop:qiso-hyperbolic) ve sekizgen döşemesi (@thm:qiso-octagon) gerekir. Kısım 4.7 kompakt ve metriklenebilir uzayları, Kısım 4.8 ise simpleksel kompleksleri (@def:shom-simplicial-complex) kullanır.

Hiçbir uzay boş değildir. Bir jeodezik uzayın $x, y$ noktaları için $[x, y]$, $x$'ten $y$'ye bir jeodeziktir ve aynı zamanda onun görüntüsüdür. $[x, y]$ hakkındaki bir önerme böyle her jeodezik için geçerlidir. Bir grubun elemanları için $[a, b]$ komütatördür. Sonlu bir $S$ üreteç kümesi olan bir grupta $|g|$ kelime uzunluğudur, $B(r)$, $1$ etrafındaki $r$ yarıçaplı yuvardır ve $\ell(w)$ bir $w$ kelimesindeki harflerin sayısıdır. Bir $A$ kümesi için $d(p, A) = \inf_{a \in A} d(p, a)$ yazarız. $\delta$ harfi her zaman bir hiperbolik uzayın sabitidir ve “Dehn fonksiyonu” ifadesini sözcüklerle yazarız.
