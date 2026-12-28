---
title: "Bir koniyi dilimlemek: çemberler, elipsler, paraboller ve hiperboller"
source: content/S24-precalculus/04-conic-sections/index.md
source_hash: "da71c511"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir el fenerini doğrudan duvara tutun: ışığın düştüğü yer yuvarlak bir disktir. Feneri biraz eğin, disk bir ovale doğru uzar. Biraz daha eğin, oval açılır: bir ucu duvar boyunca uzaklaşır ve bir daha geri dönmez. Fenerin ışını bir ışık konisidir, duvar ise onu kesen düz bir düzlemdir. Bir düzlem bir koniden kaç farklı eğri kesebilir ve bu eğrilerin denklemleri nedir?

::: figure fig:con-opening {fig=s24-con-opening width=0.95}
Yandan görülen bir çift koni ve kenardan görülen bir kesen düzlem (kalın doğru). (a) Eksene dik bir düzlemin kesiti çemberdir. (b) Koninin kenarlarından daha az eğik bir düzlemin kesiti kapalı bir oval, yani bir elipstir. (c) Bir ana doğruya paralel bir düzlemin kesiti paraboldür. (d) Daha dik bir düzlem koninin iki yarısını da keser ve bir hiperbolün iki kolunu oluşturur.
:::

@fig:con-opening, Yunanlıların iki bin yıldan uzun süre önce bulduğu cevabı gösteriyor. Koninin tepe noktasından geçen birkaç kesit dışında tam dört çeşit eğri vardır: çember, elips, parabol ve hiperbol. Bu bölüm bunu ispatlar, her eğriye düzlemdeki uzaklıklarla bir tanım verir ve denklemini bulur. Sonunda $x$ ve $y$ cinsinden, $xy$ terimi olmayan her ikinci dereceden denklemin bu eğrilerden biri ya da bunların dejenere bir hâli olduğu görülür.

::: note {for=teachers}
@sec:con-slices bir koniyi bir düzlemle keser ve kesitin denklemini düzlemin koordinatlarında bulur; eğrinin çeşidini tek bir işaret belirler. @sec:con-ellipse elipsi iki odağa olan uzaklıkların toplamıyla tanımlar, denklemini bulur ve Dandelin kürelerini kullanarak @sec:con-slices kısmındaki kesitlerin bu anlamda elips olduğunu ispatlar. @sec:con-hyperbola aynı işi uzaklıkların farkı için yapar ve asimptotları bulur. @sec:con-parabola her parabolün aynı biçimde olduğunu ve parabolün, bir ucu sabit tutulan elipslerin limiti olduğunu gösterir. @sec:con-general, $Ax^2 + Cy^2 + Dx + Ey + F = 0$ denklemlerini tam kareye tamamlayarak sınıflandırır. Sık yapılan hatalar işaretlerle ilgilidir: öğrenciler elips için $c^2 = a^2 + b^2$, hiperbol için $c^2 = a^2 - b^2$ yazar. Öğrenciler ayrıca büyük paydayı $y^2$'nin altında görüp $x$ doğrultusu sanar ve tam kareye tamamlamanın sabiti değiştirdiğini unutur. Her eğrinin odağı ve doğrultmanı Bölüm 5'e kalır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. düzlemin eğimine bakarak bir düzlemin koniden hangi eğriyi kestiğini söylemek ve tepe noktasından geçen kesitleri adlandırmak;
2. elipsi ve hiperbolü iki odağa olan uzaklıklarla tanımlamak ve $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ ile $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ denklemlerini elde etmek;
3. bir denklemden tepe noktalarını, odakları, eksenleri ve asimptotları bulmak ve eğriyi çizmek;
4. bütün parabollerin neden aynı biçimde olduğunu ve bir parabolün elipslerin limiti olduğunu açıklamak;
5. $Ax^2 + Cy^2 + Dx + Ey + F = 0$ denklemini tam kareye tamamlamak, hangi eğri olduğuna karar vermek ve merkezini ya da tepe noktasını bulmak.

## Başlamadan önce

S1'den [[cone|koni]] ve [[sphere|küre]] kavramlarına ihtiyacınız var. S12'den [[distance-formula|uzaklık formülü]], [[equation-of-circle|çemberin denklemi]], [[pythagorean-theorem|Pisagor bağıntısı]] ve [[similar-figures|benzer şekiller]] gerekir. S15'ten [[completing-the-square|tam kareye tamamlama]], [[axis-of-symmetry|simetri ekseni]] ile birlikte $y = ax^2$ [[parabola|parabolü]] ve [[vertex-form|tepe noktası biçimi]] gerekir. S16'dan [[tangent-to-circle|çembere teğetler]] ve @thm:cir-equal-tangents, S17'den bir grafiğin [[slant-asymptote|eğik asimptotları]] gerekir. @sec:new-from-old içinden, @sec:nfo-transformations kısmındaki grafiğin ötelenmesi ve uzatılması gerekir.
