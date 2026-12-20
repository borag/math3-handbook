---
title: Özet
source: content/N4-ordinary-differential-equations/05-variable-coefficients/summary.md
source_hash: "7d8e30ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $J$ aralığında sürekli katsayılı $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ doğrusal sisteminin, her başlangıç değeri için $J$ aralığının tamamında tek bir çözümü vardır ve çözüm @eq:lvar-bound sınırını sağlar (@thm:lvar-global). $J$ içinde patlama olmaz.
- Homojen sistemin çözümleri $n$ boyutlu bir uzay oluşturur ve bir andaki değer, bu uzaydan $\mathbb{R}^n$ üzerine bir izomorfizmadır (@thm:lvar-dimension). Bir taban temel sistemdir. $\Phi(t, s) = X(t) X(s)^{-1}$ esas matris çözümü, $s$ anındaki durumu $t$ anındaki duruma taşır (@def:lvar-fundamental-matrix, @prop:lvar-principal). Genel olarak $\Phi(t, s) \ne \exp \int_s^t A$ olur (@ex:lvar-noncommuting).
- $W = \det X$ Wronskiyeni, $W(t) = W(s) \exp \int_s^t \operatorname{tr} A$ Abel formülünü sağlar (@thm:lvar-abel). $y'' + py' + qy = 0$ için bu eşitlik $W = C e^{-\int p}$ biçimini alır. Çözümlerin Wronskiyeni ya hiçbir zaman sıfır olmaz ya da her zaman sıfırdır (@prop:lvar-wronskian-zero).
- Sabitlerin değişimi, zorlanmış sistemin çözümünü $\mathbf{x}_p(t) = \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds$ olarak verir (@thm:lvar-variation). İkinci mertebeden bir denklem için bu, @eq:lvar-green formülündeki $G(t, s)$ çekirdeğiyle yazılan integraldir.
- Sıfırı olmayan bir çözüm, mertebe düşürmeyle ikinci bir çözüm verir (@prop:lvar-reduction). $t^2 y'' + a t y' + b y = 0$ Euler-Cauchy denklemi, $r(r - 1) + ar + b = 0$ denkleminin kökleri için $t^r$ çözümlerine sahiptir. Çift kökte ayrıca $\ln t$ çarpanı gelir, karmaşık köklerde $\cos(\beta \ln t)$ ve $\sin(\beta \ln t)$ gelir (@prop:lvar-euler-cauchy).
- Periyodu $T$ olan bir matris için $M = \Phi(T, 0)$ monodromi matrisi, her çözümü bir periyot ilerletir (@def:lvar-monodromy). Her tersinir matrisin bir karmaşık logaritması vardır (@lem:lvar-log) ve Floquet teoremi, $P$'nin periyodu $T$ olmak üzere $\Phi(t) = P(t) e^{tB}$ yazar (@thm:lvar-floquet).
- $M$ matrisinin özdeğerleri Floquet çarpanlarıdır ve çarpımları $\exp \int_0^T \operatorname{tr} A$ olur (@def:lvar-floquet-multiplier). Sabit matris durumunda $e^{TA}$ matrisinin özdeğerlerinin yaptığı gibi, bunlar da kararlılığı belirler (@prop:lvar-multiplier-stability). Ancak dondurulmuş $A(t)$ matrislerinin özdeğerleri kararlılığı belirlemez (@ex:lvar-frozen).
- $y'' + Q(t) y = 0$ Hill denklemi için, $|\operatorname{tr} M| < 2$ olduğunda çözümler sınırlıdır ve $|\operatorname{tr} M| > 2$ olduğunda bazı çözümler büyür (@thm:lvar-hill). Mathieu denkleminin kararlılık haritasında $a = k^2$ noktalarında kararsız dil biçimli bölgeler vardır. Bunlar parametrik rezonansı ve kararlı ters sarkacı açıklar (@fig:lvar-mathieu-chart).
