---
title: "Fourier dönüşümünün kısıtlaması ve Stein-Tomas teoremi"
source: content/N13-harmonic-analysis/11-restriction/index.md
source_hash: "508fe452"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^p(\mathbb{R}^n)$'nin Fourier dönüşümünün ne kadarı bir küre üzerinde görülebilir?

$p = 1$ için dönüşüm süreklidir ve her noktada bir değeri vardır (@fig:hrs-opening). $p = 2$ için dönüşüm $L^2$'deki herhangi bir fonksiyon olabilir ve böyle bir fonksiyonun, ölçüsü $0$ olan bir küme üzerinde değerleri yoktur. İkisinin arasında yanıt yüzeyin biçimine bağlıdır. Bazı $p > 1$'ler için dönüşümün kürenin hemen her noktasında değeri vardır, çünkü küre eğridir. Bir düzlem için bu geçersizdir.

::: figure fig:hrs-opening {fig=n13-hrs-opening width=0.95}
Solda: düzlemde $f(x) = \sum_{j=1}^3 e^{-\pi |x - x_j|^2}$ fonksiyonu. Üç tümseği vardır. Sağda: birim çember üzerinde $\theta$ açısına göre $e^{\pi} |\hat f|$. Bu, üç $e^{-2\pi i x_j \cdot \xi}$ dalgasının toplamının modülüdür ve alabileceği en büyük değer $3$'tür.
:::

Sorunun birçok biçimi vardır. Dual biçimde, frekansları bir yüzey üzerinde olan düzlem dalgaları toplar ve toplamın ne kadar büyük olduğunu sorarız. Bir paraboloit için bu toplamlar Schrödinger denkleminin çözümleridir. Bir çember ve tam sayı frekanslar için bunlar trigonometrik polinomlardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısıtlama problemini $R$, $E$ ve $E R$ operatörleriyle üç denk biçimde ifade etmek;
- sabit bir fonksiyonun ve küçük bir takkenin izin verdiği üsleri bulmak;
- Stein-Tomas teoremini uç noktasıyla birlikte ispatlamak;
- Schrödinger denklemi için uzay-zaman sınırını ispatlamak ve bir Gauss fonksiyonu için iki tarafı hesaplamak;
- düzlemdeki eğriler için tam teoremi ispatlamak;
- Bochner-Riesz ortalamaları için sınırları kısıtlamadan çıkarmak;
- frekansları bir çember üzerinde olan polinomların $L^4$ normunu, toplamları sayarak sınırlamak;
- genişletmeleri toplamlarla ve $L^4$ normlarını kesin olarak hesaplamak.

## Ön koşullar

Bölüm 2'nin interpolasyon teoremleri ve Hardy-Littlewood-Sobolev eşitsizliği (@thm:hip-riesz-thorin, @cor:hip-hausdorff-young, @thm:hip-hls) ile Bölüm 10'daki, bir yüzey ölçüsünün dönüşümünün azalması (@thm:hos-surface-decay, @eq:hos-sphere) gerekir. Kısım 11.5 Schrödinger denkleminin çözümünü kullanır (@thm:fpde-schrodinger, @prop:fpde-dispersion).

Önceki gibi, $p'$, $p$'nin eşlenik üssüdür ve $\check\mu(x) = \hat\mu(-x)$ ters dönüşümdür. $R$ ve $E$ harfleri kısıtlama ve genişletme operatörüdür, Riesz dönüşümleri değildir. $TT^*$'daki yıldız eşlenik operatördür. $C$ sabiti satırdan satıra değişebilir ve fonksiyonlara bağlı değildir.
