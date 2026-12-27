---
title: "Sürekli kesirler ve Gauss dönüşümü"
source: content/N16-ergodic-theory/06-continued-fraction-digits/index.md
source_hash: "fa437258"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi$ sayısı, $3$ artı payı $1$ olan bir kesirdir. Bunun paydası $7$ artı böyle bir kesir, bir sonraki de $15$ artı böyle bir kesirdir. Bu, $1, 292, 1, 1, 1, 2, 1, 3, \dots$ doğal sayılarıyla sürer. Bütün bu sayıların, $7$'den başlayarak, ilk $1000$ tanesi arasında $1$ sayısının oranı $0.413$, $2$ sayısının oranı $0.178$'dir. @fig:gkm-opening, oranları Gauss'un bulduğu bir yasayla karşılaştırır. Bu yasa nereden gelir ve hangi sayılar ona uyar?

::: figure fig:gkm-opening {fig=n16-gkm-opening width=0.8}
Çubuklar: $\pi$'nin sürekli kesrinin $3$'ten sonraki ilk $1000$ basamağı arasında $1$'den $10$'a kadar olan basamakların oranları. Noktalar: Gauss yasası.
:::

Basamaklar birim aralığın bir $G$ dönüşümünden gelir. $G$ dönüşümü uzunluğu korumaz. Yoğunluğu $\frac{1}{(1 + x) \log 2}$ olan bir ölçüyü korur ve ergodiktir. Demek ki ergodik teorem, hemen hemen her sayı için, her basamağın oranını, paydaların büyümesini ve $n$ ondalık basamağın belirlediği basamakların sayısını verir. $\pi$ gibi verilmiş tek bir sayı hakkında ise hiçbir şey söylemez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen basamaklarla başlayan bütün sayıların aralığını bulmak;
- Gauss ölçüsünün değişmez ve ergodik olduğunu ispatlamak ve onu bir kare üzerindeki bir ölçünün gölgesi olarak görmek;
- hemen hemen her sayının basamaklarının sıklıklarını ve ortalamalarını hesaplamak;
- yoğunluğu pürüzsüz olan bir başlangıç için $G^n x$'in dağılımının üstel bir hızla yakınsadığını ispatlamak;
- hemen hemen her sayının basamaklarının ne kadar büyüdüğüne ve kesirlerin ona ne kadar iyi yaklaştığına karar vermek.

## Ön koşullar

Bölüm 1'den aktarma operatörüne (@prop:mps-transfer), Gauss dönüşümü örneğine (@ex:mps-gauss), doğal genişlemeye (@thm:mps-natural-extension) ve ergodik sistem tanımına (@def:mps-ergodic) ihtiyacınız var. Bölüm 3'ten noktasal ergodik teoreme (@thm:bkh-birkhoff, @cor:bkh-time-space), Bölüm 4'ten yoğun bir aile üzerinde karıştırma testine (@prop:wmx-dense-family) ihtiyacınız var. N6, Lebesgue ölçüsünün düzenliliğini (@thm:omeas-regularity) ve Borel ile Cantelli'nin birinci lemmasını (@prop:mct-borel-cantelli) verir. Kısım 6.2, sürekli kesirler hakkında ihtiyacımız olanı ispatlar.

Bu bölümde $m$, $[0, 1)$ üzerindeki Lebesgue ölçüsü, $\mu$, @sec:gkm-gauss-measure kısmındaki Gauss ölçüsü, $\log$ da doğal logaritmadır. Fibonacci sayıları $F_1 = F_2 = 1$ ve $F_{n+2} = F_{n+1} + F_n$'dir.
