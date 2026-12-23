---
title: "İnterpolasyon: Riesz-Thorin ve Marcinkiewicz teoremleri"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/index.md
source_hash: "0918885f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fourier dönüşümünün hiç emek istemeyen iki sınırı vardır. $f \in L^1(\mathbb{R}^n)$ için integral $\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$ verir. $f \in L^2(\mathbb{R}^n)$ için Plancherel teoremi $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ verir. Dönüşüm, bu iki uzayın arasında yer alan $L^{4/3}(\mathbb{R}^n)$ üzerinde ne yapar?

Doğru üzerinde $f = 1_{[-1/2, 1/2]}$ bloğunu alın. Bunun için $\lVert f \rVert_{4/3} = 1$'dir. Dönüşümü $\frac{\sin \pi\xi}{\pi\xi}$'dir ve $\int \big( \frac{\sin \pi\xi}{\pi\xi} \big)^4 d\xi = \frac23$'tür, dolayısıyla $\lVert \hat f \rVert_4 = (\frac23)^{1/4} = 0.9036$'dır ve bu, $\lVert f \rVert_{4/3}$'ün altındadır. N8'in Hausdorff-Young eşitsizliği (@thm:plch-hausdorff-young), her $f$ için $\lVert \hat f \rVert_4 \le \lVert f \rVert_{4/3}$ olduğunu söyler. N8 onu ispatsız kullandı. Bu bölüm onu iki sınırdan ispatlar. @fig:hip-opening içinde bir sınır, bir karenin bir noktasıdır ve bilinen iki nokta, aralarındaki doğru parçasını verir.

::: figure fig:hip-opening {fig=n13-hip-opening width=0.62}
Bir $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ sınırı $(\frac1p, \frac1q)$ noktası olarak çizilir. İki nokta bilinir: $(1, 0)$'da $L^1 \to L^\infty$ ve $(\frac12, \frac12)$'de $L^2 \to L^2$. Riesz ve Thorin teoremi doğru parçasının bütün noktalarını verir. Orta noktası olan $(\frac34, \frac14)$, $L^{4/3} \to L^4$'tür.
:::

Yöntem, böyle iki sınırı olan her doğrusal operatör için işler. İkinci bir biçim, maksimal fonksiyon gibi doğrusal olmayan operatörler için işler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tip diyagramından, hangi sınırların başka ikisinden çıktığını okumak;
- üç doğru teoremini ispatlamak ve hangi büyümeye izin verdiğini söylemek;
- Riesz ve Thorin teoremini ispatlamak ve ondan Hausdorff-Young eşitsizliğini ve evrişimler için Young eşitsizliğini çıkarmak;
- bir operatörü Schur testiyle sınırlamak ve $\frac{1}{x + y}$ çekirdeği için kesin normu bulmak;
- Marcinkiewicz teoremini ispatlamak ve sabitinin uç noktalarda nasıl büyüdüğünü söylemek;
- azalan yeniden düzenlemeyle ve Lorentz uzaylarıyla çalışmak;
- Hardy, Littlewood ve Sobolev eşitsizliğini ispatlamak;
- bir karmaşık sayıya bağlı olan bir operatör ailesi için interpolasyon yapmak;
- bir matrisin $\ell^p$'den $\ell^q$'ya normunu hesaplamak.

## Ön koşullar

Bölüm 1'den $d_f$ dağılım fonksiyonu (@def:hmx-distribution) ve zayıf $L^p$ (@def:hmx-weak-lp) gerekir. N6'dan Hölder eşitsizliği (@thm:lsp-holder), basit fonksiyonların yoğunluğu (@thm:lsp-dense), katmanlı pasta formülü (@prop:fub-layer-cake), Tonelli teoremi (@thm:fub-tonelli) ve maksimal fonksiyon (@prop:ldiff-maximal-lp) gerekir. N5'ten maksimum modül ilkesi (@cor:cif-maximum-boundary) ve @prop:res-keyhole önermesinin integrali gerekir. N8'den Plancherel teoremi (@thm:plch-plancherel) gerekir.

Metin gerçek demedikçe bütün fonksiyonlar karmaşık değerlidir. Bir basit fonksiyon sonlu sayıda değer alır. $S(\mu)$, $\mu$ ölçüsü sonlu olan bir kümenin dışında sıfır olan basit fonksiyonların uzayıdır. $p'$ sayısı $p$'nin eşlenik üssüdür; $1' = \infty$, $\infty' = 1$ ve $\frac{1}{\infty} = 0$'dır.
