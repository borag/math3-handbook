---
title: "Tek bir denklemi çözmek: ikiye bölme, Newton yöntemi ve sabit noktalar"
source: content/C1-numerical-analysis/02-nonlinear-equations/index.md
source_hash: "6ca4219c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1669'da Newton, $x^3 - 2x - 5 = 0$ denklemini, günümüzdeki biçimiyle her adımda eğriyi o noktadaki teğetiyle değiştiren bir yöntemle çözdü. @fig:nle-opening içindeki resim, onun yöntemini aynı denklem üzerinde ikiye bölme ile karşılaştırır.

::: figure fig:nle-opening {fig=c1-nle-opening width=0.9}
$x^3 - 2x - 5 = 0$ denkleminde Newton yöntemi ve ikiye bölme. $x_0 = 3$ noktasından çizilen teğetler $x_1 = 2.36$ ve $x_3 = 2.0951$ değerlerini verir. Bu son değer, $p = 2.0945515$ kökünün $6 \cdot 10^{-4}$ yakınındadır. Dört yarılamadan sonra ikiye bölmenin çubukları hâlâ $0.0625$ uzunluğundadır.
:::

İkiye bölme güvenlidir ve yavaştır. Newton yöntemi köke yakınken hızlıdır ve köke uzakken başarısız olabilir. Bu bölüm, bu tür yöntemlerin hızını mertebeleriyle ölçer ve hem güvenli hem hızlı yöntemler kurar. Regula falsi, Aitken hızlandırmasıyla sabit nokta yinelemesi, Newton yöntemi ve kiriş yöntemi ile kütüphanelerde standart seçim olan Brent yöntemi ele alınır. Son iki kısımda polinomların kökleri bulunur ve denklem sistemleri çözülür.

Mümkün olduğunda bütün çalıştırmalar Newton'un denklemini kullanır. Kök, çift duyarlıkta $p = 2.0945514815423265$ değerindedir. Programlar `examples/C1/roots/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ikiye bölme, regula falsi ve Illinois yöntemiyle bir kök bulmak ve bir durdurma testi seçmek;
- bir sabit nokta yinelemesinin mertebesini ve asimptotik hata sabitini, dönüşümünün türevlerinden bulmak;
- doğrusal bir yinelemeyi Aitken $\Delta^2$ yöntemi ve Steffensen yöntemiyle hızlandırmak;
- Newton yönteminin yerel karesel yakınsamasını ispatlamak ve katlı bir kökü ele almak;
- kiriş yönteminin $\phi = (1 + \sqrt{5})/2$ mertebesine sahip olduğunu ispatlamak ve maliyetini Newton yöntemiyle karşılaştırmak;
- Brent yönteminin ikiye bölmeyi, kiriş yöntemini ve ters ikinci dereceden interpolasyonu nasıl birleştirdiğini açıklamak;
- bir polinomun köklerini, kararlı bir sırayla deflasyonlu Newton yöntemiyle bulmak;
- doğrusal olmayan bir denklem sistemini Newton yöntemiyle çözmek ve hatasını sınırlamak.

## Ön koşullar

N1'den, hızıyla ve kayan noktadaki sınırıyla [[bisection-method|ikiye bölme yöntemi]] (@prop:bisection-rate, @prop:num-bisection-rounding), [[order-of-convergence|yakınsama mertebesi]] (@def:order-of-convergence), [[contraction|büzülme dönüşümleri]] ve [[fixed-point|sabit noktaları]] (@thm:contraction-fixed-point) ile [[newton-method|Newton yöntemi]] (@thm:newton-quadratic) gerekir. N2'den [[jacobian-matrix|Jacobi matrisi]] ve [[mean-value-inequality|ortalama değer eşitsizliği]] gerekir. Bölüm 1'den Horner algoritması (@sec:flp-horner) ve bir kökün koşullanması (@eq:flp-root-shift) gerekir.
