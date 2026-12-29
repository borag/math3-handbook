---
title: Eğriler üzerinde tekil integral denklemleri
source: content/N24-integral-equations/07-singular-equations/index.md
source_hash: "2b306ec5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İnce düz bir levha, bir hava akımı içinde küçük bir $\alpha$ açısıyla duruyor. Kaldırma kuvveti ne kadar büyüktür? Cevap, $[-1, 1]$ aralığı üzerindeki bilinmeyen bir $\gamma$ fonksiyonuna bağlıdır ve bu fonksiyon bir integral denklemini çözer:
$$ \frac{1}{2\pi} \operatorname{PV} \int_{-1}^1 \frac{\gamma(t)}{x - t} \, dt = \alpha U \qquad (-1 < x < 1) . $$
İntegral bir esas değerdir. Sağ taraf bir sabittir, ama denklemin yine de birden çok çözümü vardır.

::: figure fig:siec-two-solutions {fig=n24-siec-two-solutions width=0.72}
Levhanın denkleminin, $\alpha U$'ya bölünmüş iki çözümü: arka kenar $x = 1$'de 0'a yakınsayan $2\sqrt{\frac{1 - x}{1 + x}}$ ve iki kenarın hiçbirinde sınırlı olmayan $-\frac{2x}{\sqrt{1 - x^2}}$.
:::

Bölüm 1, 2 ve 5'in denklemlerinin operatörleri kompakttır ve Fredholm alternatifi, varlık ile tekliğin birlikte gittiğini söyler. Burada ikisi de, her biri kendi yolunda, geçerli olmayabilir. $\frac{1}{t - x}$ çekirdekli operatör kompakt değildir. Bu türden denklemlerin incelenmesi David Hilbert ve Henri Poincaré ile başladı. 1920'de Fritz Noether, çözümlerin sayısı ile koşulların sayısının farklı olabileceğini gösterdi [@noether1920f].

Bölümün ilk yarısı kapalı eğrileri ele alır. Orada $S^2 = I$, sabit katsayılı $a\varphi + bS\varphi = f$ denklemini hemen çözer. $a$ ve $b$ birer fonksiyonsa aynı formül, kompakt bir operatör farkıyla çözümü verir ve bu, bir çözümün ne zaman var olduğunu söylemeye yeter. İkinci yarı, uçların cevapları değiştirdiği aralığı ele alır. Chebyshev polinomları üç denklemi köşegen denklemlere dönüştürür: kanadın denklemi, logaritmalı bir denklem ve bir çatlağın denklemi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kapalı bir eğri üzerinde, $a$ ve $b$ sabitken $a\varphi + bS\varphi = f$ denklemini çözmek;
- bir tekil integral denkleminin bir düzenlileştiricisini bulmak ve denklemin neden yalnızca sonlu sayıda bağımsız çözümü olduğunu söylemek;
- bir çözümün var olup olmadığına devrik denklemle karar vermek;
- çözümlerin ne kadar pürüzsüz olduğunu söylemek;
- kanat profili denklemini çözmek ve çözümü uçlardaki davranışına göre seçmek;
- ince bir kanadın kaldırma kuvvetini hesaplamak;
- Symm denklemini bir aralık ve kapalı bir eğri üzerinde çözmek ve hangi büyüklükler için bunun mümkün olmadığını söylemek;
- sonlu kısım integralleriyle hesap yapmak ve bir çatlağın açıklığını bulmak;
- bu denklemleri bir aralık üzerinde kısa bir programla çözmek.

## Ön koşullar

Bu bölüm Bölüm 6'ya dayanır. $S$ operatörü (@def:plem-singular-operator, @prop:plem-principal-value), bir eğri üzerinde zayıf tekilliği olan çekirdekler (@prop:plem-weak-kernel) ve Privalov teoremi (@thm:plem-privalov) gerekir. Ayrıca $S^2 = I$ (@thm:plem-boundary-values), eşleme (@prop:plem-pairing), Hilbert çekirdeği (@prop:plem-hilbert-kernel), $L^2$ üzerinde $S$ (@thm:plem-l2) ve bir yayın uçlarındaki davranış (@prop:plem-ends) gerekir. Bölüm 2'den zayıf tekilliği olan çekirdekler (@def:fdet-weak, @thm:fdet-weak-compact, @lem:fdet-regularity) gerekir. Kısım 7.6, Bölüm 5'in logaritmik operatörünü ve kapasitesini de kullanır (@thm:layr-single-jump, @thm:layr-equilibrium).

N7'den kompakt operatörler (@prop:fred-ideal, @thm:fred-riesz), Fredholm operatörleri ve onların indeksi (@def:fred-operator, @def:fred-index, @thm:fred-index-stable) ve bir Hilbert uzayında izdüşümler (@prop:hilb-perp-perp) gerekir. N8'den $L^2$'de Fourier serileri (@thm:ltwo-riesz-fischer) ve Fejér teoremi (@thm:fejr-fejer) gerekir. N3'ten Chebyshev polinomları (@def:sw-chebyshev-polynomial) gerekir. N6'dan baskın yakınsaklık (@thm:mct-dominated) ve Fubini teoremi (@thm:fub-fubini) gerekir.

Fonksiyonların değerleri karmaşıktır.
