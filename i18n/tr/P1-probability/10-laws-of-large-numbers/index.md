---
title: Eşitsizlikler ve büyük sayılar yasaları
source: content/P1-probability/10-laws-of-large-numbers/index.md
source_hash: "ee6a8dff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî para atın ve tura oranını kaydedin. 10 atıştan sonra oran 0.3 ya da 0.7 olabilir. 100 atıştan sonra oran nadiren $[0.4, 0.6]$ aralığının dışına çıkar, 10 000 atıştan sonra ise nadiren $[0.49, 0.51]$ aralığının dışına çıkar. @fig:lln-running-mean bu türden dört kayıt gösteriyor. Her biri başlangıçta dolaşır ve her biri $\frac12$ civarında yerleşir. İnsanlar bunu olasılık teorisi doğmadan çok önce deneyimden biliyordu. Kumarbazlar oyunların fiyatını belirlemek için, sigortacılar poliçelerin fiyatını belirlemek için bundan yararlandı.

::: figure fig:lln-running-mean {fig=p1-running-mean width=1}
Hilesiz bir madenî paranın ilk $n$ atışındaki tura oranı; 10 000 atışlık dört koşu için. Yatay eksen logaritmik ölçektedir. Gri bant $\frac12 \pm 0.02$ aralığıdır. Her koşu başlangıçta dolaşır, sonra $\frac12$ civarında kalır.
:::

Bölüm 2'deki model bu deneyime kesin bir biçim verir. $X_i$, $i$ numaralı atış tura ise 1, yazı ise 0 olsun. $n$ atıştan sonraki tura oranı, bir rastgele değişken olan $\overline{X}_n = \frac1n (X_1 + \cdots + X_n)$ ortalamasıdır. “Ortalama $\frac12$ civarında yerleşir” ifadesi iki anlama gelebilir. Her büyük $n$ için ortalamanın 1'e yakın bir olasılıkla $\frac12$'ye yakın olduğu anlamına gelebilir. Ya da $\overline{X}_1, \overline{X}_2, \ldots$ dizisinin tamamının 1 olasılıkla $\frac12$'ye yakınsadığı anlamına gelebilir. Birinci ifade zayıf büyük sayılar yasasıdır. Jakob Bernoulli bunu yazı tura atma için, yirmi yıllık çalışmadan sonra 1713 tarihli kitabında ispatladı [@bernoulli1713]. İkinci ifade güçlü yasadır. Yazı tura atma için Émile Borel bunu 1909'da ispatladı [@borel1909]. Andrey Kolmogorov bunu 1930'da, ortalaması olan bir değişkenin bütün bağımsız kopyaları için ispatladı. Onu 1933 tarihli kitabına koydu [@kolmogorov1933].

Bu bölüm söz konusu ifadeleri kesinleştirir ve ispatlar. Önce rastgele değişkenler için üç yakınsama türünü tanımlar ve bunların nasıl farklılaştığını gösterir. Sonra Bölüm 4'teki Chebyshev eşitsizliğinden zayıf yasayı ispatlar. Chebyshev sınırı $\frac1n$ gibi azalır, oysa büyük bir sapmanın gerçek olasılığı $n$ ile üstel olarak azalır. Chernoff ve Hoeffding sınırları bunu gösterir ve bir ortalama için iyi hata çubukları verir. Dördüncü moment ve Borel ve Cantelli lemmasıyla bölüm güçlü yasayı ispatlar. Sonda üç kullanım gelir: olasılığın sıklık anlamı, Monte Carlo integrali ve Weierstrass yaklaşım teoreminin yazı tura atarak bir ispatı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- olasılıkta yakınsamayı, hemen hemen kesin yakınsamayı ve dağılımda yakınsamayı tanımlamak, her birinin bir sonrakini gerektirdiğini ispatlamak ve karşıtlarının geçersiz olduğunu gösteren örnekler vermek;
- zayıf büyük sayılar yasasını Chebyshev eşitsizliğinden ispatlamak ve onunla bir örneklem büyüklüğü hesaplamak;
- Chernoff ve Hoeffding sınırlarını ispatlamak ve kullanmak, onları Chebyshev sınırıyla karşılaştırmak;
- güçlü yasayı dördüncü momenti olan değişkenler için ispatlamak ve “hemen hemen kesin” ifadesinin zayıf yasaya ne kattığını açıklamak;
- bir integrali Go ile hata çubuğuyla birlikte Monte Carlo yöntemiyle kestirmek;
- Weierstrass yaklaşım teoremini Bernstein polinomları ve zayıf yasa ile ispatlamak.

## Ön koşullar

Bölüm 1'den $\sigma$-cebirleri, olasılığın sürekliliğini ve birleşim sınırını (@def:sigma-algebra, @thm:continuity-of-probability, @thm:union-bound) bilmeniz gerekir. Bölüm 4'ten beklenen değeri, varyansı ve Markov ile Chebyshev eşitsizliklerini (@thm:markov-inequality, @thm:chebyshev-inequality) bilmeniz gerekir. Bölüm 2'den bağımsızlığı ve Borel ve Cantelli'nin birinci lemmasını (@thm:borel-cantelli-first) bilmeniz gerekir. Bölüm 7'den bağımsız rastgele değişkenleri (@def:independent-random-variables) ve bağımsız değişkenlerin çarpımının ortalamasının ortalamaların çarpımı olduğunu, varyanslarının toplandığını (@thm:expectation-product-independent, @thm:variance-of-sum) bilmeniz gerekir. Örnekler ve alıştırmalar Bölüm 5'teki binom ve Poisson dağılımlarını kullanır (@def:binomial, @def:poisson). @sec:lln-exponential-bounds kısmı, Bölüm 9'daki moment üreten fonksiyonu (@def:mgf) kullanır. Analiz dersinden dizilerin limitlerini, Taylor teoremini (@thm:taylor-lagrange) ve düzgün sürekliliği (@def:uniformly-continuous) bilmeniz gerekir.
