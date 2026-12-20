---
title: "Bağlantı: içeriği sıfır ve sıfır ölçülü kümeler"
source: content/N3-real-analysis/13-lebesgue/08-leb-link-n2.md
source_hash: "6f60d1f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, sıfır ölçülü kümeleri N2'deki içeriği sıfır olan kümelerle karşılaştırır. Sonraki bölümler bu kısma dayanmaz.

## İçeriği sıfır ve sıfır ölçülü kümeler {#sec:leb-content-zero link=N2}

N2, $\mathbb{R}^n$ içindeki bölgeler üzerinde integrali [[content-zero|içeriği sıfır]] kümelerle (@def:content-zero) kurar: bunlar, toplam hacmi küçük olan sonlu sayıda kutuyla örtülebilen kümelerdir. Doğru üzerinde kutular kapalı aralıklardır. İçeriği sıfır olan bir küme sıfır ölçülüdür: sonlu sayıdaki kapalı aralıkların her birini, uzunluğu iki katı olan bir açık aralığa genişletin. İki kavram arasındaki fark, sonlu örtülerle sayılabilir örtüler arasındaki farktır. N2, $[0, 1]$ aralığındaki rasyonel sayıları örnek olarak verdi: bu küme sıfır ölçülüdür ve içeriği sıfır değildir (@rem:mult-measure-zero). Kompakt kümelerde iki kavram aynıdır: bir kompakt kümenin açık aralıklarla örtüsünün sonlu bir alt örtüsü vardır (@thm:cpt-heine-borel) ve bu alt örtünün toplam uzunluğu daha da küçüktür.

N2'nin sıçramalı fonksiyonlar hakkındaki teoremi (@thm:mult-integrable-content-zero), süreksizliklerin içeriği sıfır olan bir küme oluşturmasını ister. @thm:leb-criterion yalnızca sıfır ölçülü olmasını ister ve karşıtını da verir. Thomae fonksiyonu farkı gösterir. Süreksizlikleri $[0, 1]$ aralığındaki rasyonel sayılardır ve bu küme içeriği sıfır olan bir küme değildir, bu yüzden N2 teoremi uygulanamaz. Ölçüt ise fonksiyonun integrallenebilir olduğunu gösterir. @thm:leb-criterion ispatı, aralıkların yerine kutular konarak $\mathbb{R}^n$ içindeki bir kutuda değişmeden çalışır.

N2, sınırı içeriği sıfır olan sınırlı bir $A$ kümesine [[jordan-measurable|Jordan ölçülebilir]] der (@def:jordan-measurable). $\mathbf 1_A$ gösterge fonksiyonunun süreksizlik noktaları $\partial A$'nın noktalarıdır: böyle bir noktanın yakınında hem $A$'nın noktaları hem de $A$'nın dışındaki noktalar vardır. Sınır kapalı ve sınırlıdır, dolayısıyla kompakttır ve ancak ve ancak sıfır ölçülü ise içeriği sıfırdır. @thm:leb-criterion ile birlikte bu, $A$'nın ancak ve ancak $\mathbf 1_A$, $A$'yı içeren bir kutuda Riemann integrallenebilir ise Jordan ölçülebilir olduğunun kısa bir ispatını verir.

Şişman Cantor kümesi $S$ kapalıdır ve iç noktası yoktur, yani $\partial S = S$. Küme sıfır ölçülü değildir (@prop:leb-fat-cantor), bu yüzden $[0, 1]$ aralığının kapalı bir alt kümesi olmasına rağmen Jordan ölçülebilir değildir. $[0, 1]$ içindeki tümleyeni $G$ açıktır ve toplam uzunluğu $\frac12$ olan sayılabilir çoklukta ayrık açık aralığın birleşimidir. Sınırı da $S$'yi içerir, bu yüzden o da Jordan ölçülebilir değildir. @pit:mult-not-jordan içindeki rasyonel koordinatlı noktalar kümesi gibi, bu kümelerin de N2 anlamında bir uzunluğu yoktur. Lebesgue ölçüleri $\lambda(S) = \lambda(G) = \frac12$'dir.
