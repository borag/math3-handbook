---
title: "Paraboller: $y = ax^2 + bx + c$ grafiği"
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/index.md
source_hash: "3f47d6ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fıskiye, havuzun 0.5 m üstündeki bir ağızdan dümdüz yukarı bir su jeti fırlatıyor. Bir kamera, bir damlanın yüksekliğini her 0.1 saniyede bir ölçüyor:

| zaman $t$ (s) | 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 |
|---|---|---|---|---|---|---|---|---|---|
| yükseklik $h$ (m) | 0.5 | 0.85 | 1.1 | 1.25 | 1.3 | 1.25 | 1.1 | 0.85 | 0.5 |

Yükseklikler artıyor, 1.3 m'de duruyor ve aynı adımlarla yeniden azalıyor (@fig:par-opening). Tablo $t = 0.4$ noktasına göre simetriktir. Damla havuza, yani 0 yüksekliğine ne zaman ulaşır? Tablo bunu söylemek için çok erken bitiyor.

::: figure fig:par-opening {fig=s15-par-opening width=0.8}
Su damlasının $0, 0.1, \dots, 0.8$ s anlarındaki yükseklikleri ve bu noktalardan geçen $h = 0.5 + 4t - 5t^2$ eğrisi. En yüksek nokta $(0.4, 1.3)$ noktasıdır. Eğri son noktanın altında da sürer ve 0 yüksekliğine $t = 0.91$ s civarında ulaşır.
:::

Noktalar $h = 0.5 + 4t - 5t^2$ eğrisi üzerinde yer alır. Böyle bir eğri bir paraboldür, yani ikinci dereceden bir polinomun grafiğidir. Bu bölümde bir parabolü denkleminden okumayı öğreneceğiz: hangi yöne açıldığını, en yüksek ya da en alçak noktasının nerede olduğunu ve eksenlerle nerede kesiştiğini. Sonunda fıskiyenin denklemini üç noktasından bulacak ve soruyu cevaplayacağız.

::: note {for=teachers}
Kısım 1, $y = x^2$ grafiğini bir tablodan çizer, simetrisini ve büyümesini ispatlar, parabolü, tepe noktasını ve eksenini adlandırır. Kısım 2, $y = ax^2$ grafiğini sağa $h$, yukarı $k$ kadar öteler ve ispatı her noktayı izleyerek yapar. Kısım 3 bunu Bölüm 7'deki tam kareye tamamlama ile birleştirir: her $y = ax^2 + bx + c$ grafiği, tepe noktası $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$ olan, $y = ax^2$ grafiğinin ötelenmiş bir kopyasıdır. Kısım 4 kabaca çizim için bir yöntem verir, Kısım 5 ise üç noktadan geçen bir parabol bulur. Öğrencilerin $y = x^2$ grafiğini bir kez kareli kâğıda elle, tepe noktasının yakınında çok nokta alarak çizmesini isteyin. Tipik hatalar şunlardır: $-\frac{b}{2a}$ yerine $\frac{b}{2a}$ ile tepe noktası bulmak, $(x - 3)^2$ için sola öteleme yapmak ve yuvarlak bir tepe noktası yerine sivri bir V çizmek.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $y = ax^2$ grafiğini çizmek ve $a$'nın grafiği nasıl değiştirdiğini söylemek;
2. $y = a(x - h)^2 + k$ tepe noktası biçiminden tepe noktasını, simetri eksenini ve yönü okumak;
3. $y = ax^2 + bx + c$ grafiğinin tepe noktasını ve eksenleri kestiği noktaları bulmak, $a$ ve $D$ değerlerinden altı resimden hangisi olduğunu söylemek;
4. hesaplanmış birkaç noktadan ve simetriden bir parabolü kabaca çizmek;
5. bir parabolün denklemini tepe noktasından ve bir noktasından ya da üç noktasından bulmak.

## Başlamadan önce

Önceki yıllardan doğruların grafiklerini ve koordinat düzlemindeki noktaları bilmeniz gerekir. Bölüm 7'den $a(x - h)^2 + k$ tam kareye tamamlama biçimini (@prop:cs-general-form) bilmeniz gerekir. Bölüm 8'den $D = b^2 - 4ac$ diskriminantını ve kök sayısını (@thm:qf-discriminant) bilmeniz gerekir.
