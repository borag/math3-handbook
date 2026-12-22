---
title: "Bağlantı: C5'teki çekirdekler"
source: content/P4-stochastic-processes/09-gaussian-processes/08-gpr-link-c5.md
source_hash: "a913bcd3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bu bölümün formüllerini C5'in dilinde okur. Sonraki hiçbir şey ona bağlı değildir.

## Çekirdek ridge regresyonu {#sec:gpr-ridge-link link=C5}

C5, Bölüm 11, bir $\mathcal{X}$ kümesi üzerinde bir [[positive-definite-kernel|pozitif tanımlı çekirdek]]le başlar; bu, kuadratik formları negatif olmayan simetrik bir fonksiyondur (@def:krn-kernel). Bu, $\mathcal{X} = T$ ile @def:gpr-covariance-function tanımıdır. Dolayısıyla @thm:gpr-existence gereğince pozitif tanımlı çekirdekler tam olarak Gauss süreçlerinin kovaryans fonksiyonlarıdır. C5; toplamlar, çarpımlar ve limitler için kuralları matrislerle ispatlar (@prop:krn-closure). @prop:gpr-closure onları rastgele değişkenlerle ispatlar. C5, $0$ olabilen formlar için de tanımlı der; bunlar burada yarı tanımlıdır.

[[kernel-ridge-regression|Çekirdek ridge regresyonu]], $K$'ye bağlanan bir fonksiyon uzayında bir $f$ fonksiyonu arar. $\lambda > 0$ ile $\sum_i (y_i - f(t_i))^2 + \lambda \|f\|^2$ ifadesini minimum yapar. @prop:krn-ridge gereğince çözüm şudur:
$$ f(s) = \sum_{i=1}^{n} \alpha_i K(s, t_i) , \qquad (K_n + \lambda I) \alpha = y , \qquad K_n = (K(t_i, t_j))_{i, j} . $$
$m = 0$ ve $\sigma^2 = \lambda$ için bu, @eq:gpr-posterior içindeki $\hat m_y(s)$'dir.

| | C5 | bu bölüm |
| --- | --- | --- |
| $K$ | iki girdinin benzerliğini ölçer | bir kovaryanstır |
| $\lambda$ | büyük bir normun bedeli | gürültünün varyansı |
| cevap | bir fonksiyon | ortalaması $\hat m_y$ olan, fonksiyonlar üzerinde bir dağılım |

Süreç, $\hat K$ varyansını ve olabilirliği ekler, bunun bedelini de daha güçlü bir varsayımla öder. Model yanlışsa $\hat m_y$ yine ridge çözümüdür, ama bandın hiçbir anlamı yoktur.
