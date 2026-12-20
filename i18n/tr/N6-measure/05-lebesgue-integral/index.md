---
title: "Lebesgue integrali"
source: content/N6-measure/05-lebesgue-integral/index.md
source_hash: "dcb3df7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir basit fonksiyon birkaç değer alır ve her değeri ölçülebilir bir küme üzerinde alır. Alanını bulmak kolaydır: her değer, fonksiyonun o değeri aldığı kümenin ölçüsüyle çarpılır. @fig:lint-opening içinde basit fonksiyon, $f$ grafiğinin altında dört değer alır ve her düzeyin kendi rengi vardır. En üst düzeyin yüksekliği $2$'dir ve ölçüsü yaklaşık $0.56$ olan bir kümenin üzerinde durur, bu yüzden alana yaklaşık $1.11$ ekler. Dört düzey birlikte yaklaşık $3.76$ verir, $f$'nin altındaki alan ise yaklaşık $4.44$'tür. Bölüm 4, bu tür merdivenlerin $f$'ye yükseldiğini gösterdi. Bu bölüm onların yükselmesine izin verir ve alanlarının limitine $f$'nin integrali der.

::: figure fig:lint-opening {fig=n6-lint-opening width=0.9}
$[0, 3]$ üzerinde $f(x) = 1 + \sin(3x)/2 + x/4$ fonksiyonu ve altındaki $\varphi = \frac12 \lfloor 2f \rfloor$ basit fonksiyonu. $\varphi$'nin her değerinin kendi rengi vardır ve kümesi aralıkların birleşimidir. $\varphi$'nin altındaki alan, dört değerin kendi kümelerinin ölçüleriyle çarpımlarının toplamıdır: yaklaşık $0.5 \cdot 0.46 + 1 \cdot 1.11 + 1.5 \cdot 0.87 + 2 \cdot 0.56 \approx 3.76$.
:::

Bir basit fonksiyonun integrali sonlu bir toplamdır ve fonksiyonu nasıl yazdığımıza bağlı değildir (@sec:lint-simple). Ölçülebilir bir $f \ge 0$ fonksiyonunun integrali, $f$'nin altındaki basit fonksiyonların integrallerinin supremumudur ve $f$'ye yakınsayan her artan basit fonksiyon dizisi ona ulaşır (@sec:lint-nonnegative). Sayma ölçüsüne göre integral bir toplamdır, bir nokta kütlesine göre ise bir değerdir (@sec:lint-examples). İki işarette de değer alan bir fonksiyon, pozitif ve negatif kısımlarının farkıdır ve $\int |f| < \infty$ olduğunda integrallenebilirdir (@sec:lint-integrable). Yeni integral, N1'deki Riemann integraliyle ve N3'teki integralle uyuşur, has olmayan integraller konusunda ise daha katıdır (@sec:lint-riemann). Son olarak, bir küme üzerindeki integral ötelemeler ve genişletmeler altında iyi davranır ve küçük kümeler onun küçük bir kısmını taşır (@sec:lint-functional). Bağlantı kısmı, P1'deki beklenen değerin bu integral olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir basit fonksiyonun integralini, yazılışlarından herhangi birinden hesaplamak;
- ölçülebilir bir $f \ge 0$ fonksiyonunun integralini tanımlamak ve onu artan bir basit fonksiyon dizisinden hesaplamak;
- serilerin toplamlarını ve ağırlıklı toplamları, sayma ölçüsüne ve nokta kütlelerine göre integral olarak yazmak;
- bir fonksiyonun integrallenebilir olup olmadığına karar vermek ve doğrusallığı, $|\int f| \le \int |f|$ eşitsizliğini ve Markov eşitsizliğini kullanmak;
- Riemann integrallenebilir bir fonksiyonun Lebesgue integralinin de aynı olduğunu göstermek ve mutlak yakınsak has olmayan integralleri diğerlerinden ayırmak;
- bir küme üzerindeki integrali, ötelemeler ve genişletmeler altındaki davranışını ve mutlak sürekliliğini kullanmak.

## Ön koşullar

Bölüm 2'den ölçülere ve onların sürekliliğine (@def:salg-measure, @thm:salg-continuity) ve sayma ölçüsüyle Dirac ölçülerine (@ex:salg-measure-examples) ihtiyacınız var. Bölüm 3'ten Lebesgue ölçüsüne (@def:omeas-lebesgue-measure) ve onun ötelemeler ve genişletmeler altındaki davranışına (@prop:omeas-translate-line, @prop:omeas-dilation) ihtiyacınız var. Bölüm 4'ten ölçülebilir fonksiyonlara (@def:mfn-measurable, @thm:mfn-operations), basit fonksiyonlara (@def:mfn-simple) ve onların merdivenlerine (@thm:mfn-simple-approx), ayrıca sıfır ölçülü bir küme üzerindeki değişikliklere (@prop:mfn-ae-change) ihtiyacınız var. N1'den Riemann integraline (@def:riemann-integral) ve has olmayan integrallere (@def:improper-integral) ihtiyacınız var. N3'ten Lebesgue ölçütüne (@thm:leb-criterion) ihtiyacınız var.
