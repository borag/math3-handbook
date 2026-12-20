---
title: Ergodik temel bilgiler
source: content/N10-dynamical-systems/11-ergodic-basics/index.md
source_hash: "d82eac0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönüşümün yörüngesini uzun süre izleyin ve bir fonksiyonun bu yörünge boyunca ortalamasını kaydedin. @fig:erg-opening bunu $\varphi(x) = \cos 2\pi x$ için üç yörünge boyunca yapıyor. Altın sayı kadar dönmede ortalamalar yüz adım içinde $0$ değerine oturur. İkiye katlama dönüşümünde ortalamalar dolaşır ve $0$'a doğru kayar. $L(x) = 4x(1 - x)$ lojistik dönüşümünde ise $0.304$ civarına oturur. Bu sayıyı dönüşümün hiçbir formülü ilk bakışta göstermez.

::: figure fig:erg-opening {fig=n10-erg-opening panels=1 width=1.0}
Üç yörünge boyunca, logaritmik ölçekte $n$'ye karşı $A_n = \frac1n \sum_{k < n} \cos(2\pi x_k)$ ortalamaları. Yörüngeler şunlardır: $x_0 = 0$ noktasından başlayan, $\alpha = \frac{\sqrt5 - 1}{2}$ ile $x \mapsto x + \alpha \bmod 1$ dönmesi (vurgu renginde), kesin aritmetikte $x_0 = \sqrt2 - 1$ noktasından başlayan ikiye katlama dönüşümü (noktalı) ve $x_0 = 0.3$ noktasından başlayan $L$ (düz çizgi). Kesikli çizgi $0.30424$ düzeyindedir. $n = 10^4$ için ortalamalar sırasıyla $10^{-4}$'ün altında, $0.0103$ ve $0.3010$'dur.
:::

Ergodik teori, böyle bir zaman ortalamasının ne zaman var olduğunu, ne olduğunu ve başlangıca bağlı olup olmadığını sorar. Konu adını, bir gazın zaman ortalamasının tüm durumları üzerindeki bir ortalamaya eşit olduğunu öne süren Boltzmann'ın hipotezinden alır. Bu bölümde kompakt metrik uzayların sürekli dönüşümleriyle çalışırız ve ölçüler yerine integralleri kullanırız. Değişmez integral, dönüşümün değiştirmediği bir ortalama alma yoludur. Her dönüşümün bir tane değişmez integrali vardır. Yalnızca bir tane olduğunda zaman ortalamalarının her biri ona düzgün yakınsar. İrrasyonel dönmeler ilk örnektir ve $n\alpha$ için Weyl'in eşit dağılımını ve $2^n$ sayılarının ilk basamaklarını verirler. Son kısımlar ortalamalardan dönüşlere geçer. Bağlantı kısmı Birkhoff ve von Neumann'ın ergodik teoremlerini ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- telafili toplamayla Birkhoff ortalamalarını hesaplamak ve bunların başlangıca ne zaman bağlı olduğunu fark etmek;
- değişmez integralleri tanımlamak, periyodik yörüngelerde ve lojistik dönüşüm için bulmak ve kompakt bir metrik uzayın her sürekli dönüşümünün bir tane değişmez integrali olduğunu ispatlamak;
- tek türlü ergodik bir dönüşümün düzgün yakınsak ortalamaları olduğunu ve irrasyonel dönmelerin tek türlü ergodik olduğunu ispatlamak;
- Weyl ölçütünü ifade edip ispatlamak, sonlu bir dizinin sapmasını sıralama yoluyla hesaplamak ve ikisini de $n\alpha$, $n^2\alpha$ ve $\sqrt n$ üzerinde kullanmak;
- $2^n$ sayılarının ilk basamakları için Benford yasasını türetmek ve dönme sayısı irrasyonel olan bir çember homeomorfizmasının neden tek türlü ergodik olduğunu açıklamak;
- minimal kümeleri bulmak, Birkhoff'un tekrarlama teoremini Zorn lemmasıyla ispatlamak ve Markov zincirleri için Kac lemmasını ifade etmek.

## Ön koşullar

Bölüm 1'den yörüngelere, $\omega$-limit kümelerine ve özelliklerine (@def:orb-forward-orbit, @def:orb-omega-limit, @eq:orb-omega-intersection), ikiye katlama dönüşümüne, çemberin dönmelerine (@thm:orb-irrational-rotation) ve çadır dönüşümünün $L$ ile eşlenikliğine (@prop:orb-tent-logistic) ihtiyacınız var. Bölüm 6'dan dönme sayısına ve Poincaré'nin yarı eşlenikliğine (@def:rotn-rotation-number, @thm:rotn-poincare), Bölüm 8'den kaydırmaya (@def:symb-shift) ihtiyacınız var. N3, Bölüm 14, trigonometrik polinomların yoğunluğunu ve $C(X)$'in ayrılabilirliğini verir (@cor:sw-trigonometric, @cor:sw-separable). A2, Bölüm 1, Zorn lemmasını verir (@thm:fld-zorn). A1, Bölüm 9, Markov zincirlerini ve durağan durumlarını verir (@def:stochastic-matrix, @def:steady-state).
