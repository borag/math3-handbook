---
title: Özet
source: content/P2-statistics/11-analysis-of-variance/summary.md
source_hash: "57ec7ff2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tek yönlü model, $i$ grubundaki $j$ biriminin yanıtını, varyansı aynı olan normal hatalarla $\mu + \alpha_i + \varepsilon_{ij}$ olarak yazar. Çiftler arasında birçok $t$ testi yapmak aile bazında hata oranını şişirir (@def:anova-one-way-model, @pit:anova-many-t-tests).
- Toplam kareler toplamı, ortogonallik sayesinde gruplar arası ve gruplar içi parçalara ayrılır (@thm:anova-decomposition).
- $H_0$ altında $F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$ oranı, iki ortogonal izdüşüm sayesinde $F(k - 1, N - k)$ dağılımına sahiptir. İki grup için $F = t^2$ olur (@thm:anova-f-null, @prop:anova-f-two-groups).
- $\mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_i n_i\alpha_i^2$ olur ve bu, testin gücünü açıklar. Ret vermeyen bir test ortalamaların eşit olduğunu göstermez (@thm:anova-expected-mean-squares, @pit:anova-no-difference).
- Bir kontrast için bir $t$ aralığı vardır. Ortogonal kontrastlar $\operatorname{SSB}$'yi bağımsız parçalara ayırır. Bonferroni, Tukey ve Scheffé eşzamanlı aralıklar verir ve yalnızca Scheffé aralıkları, verilerden seçilen kontrastlara izin verir (@prop:anova-contrast-interval, @prop:anova-orthogonal-contrasts, @prop:anova-tukey, @thm:anova-scheffe).
- Dengeli bir iki yönlü düzen, ana etkilere, etkileşime ve hataya ayrılır ve her birinin kendi $F$ testi vardır (@thm:anova-two-way-decomposition). Dengesiz düzenler model karşılaştırmaları ister (@pit:anova-unbalanced).
- Bloklar, benzer birimler arasındaki değişimi hatadan çıkarır. Eşleştirilmiş $t$ testi, iki işlemli bir blok analizidir (@def:anova-block-design, @prop:anova-paired-as-block).
- Gruplar farklı büyüklükteyken eşit olmayan varyanslar, $F$ testinin düzeyini bozar. Kruskal-Wallis testi ve permütasyon $F$ testi daha az varsayım ister (@sec:anova-assumptions).
- Bölümdeki her $F$ testi, iç içe geçmiş iki doğrusal modeli karşılaştırır (@prop:anova-nested-models).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{Y}_{i\cdot}$ | $i$ grubundaki yanıtların ortalaması | @sec:anova-one-way |
| $\alpha_i$ | $i$ grubunun işlem etkisi | @sec:anova-one-way |
| $\operatorname{SST}$ | genel ortalama etrafındaki toplam kareler toplamı | @sec:anova-sums-of-squares |
| $\operatorname{SSB}$ | gruplar arası kareler toplamı | @sec:anova-sums-of-squares |
| $\operatorname{SSW}$ | gruplar içi kareler toplamı | @sec:anova-sums-of-squares |
| $\operatorname{MSB}$ | gruplar arası kareler ortalaması, $\operatorname{SSB}/(k - 1)$ | @sec:anova-sums-of-squares |
| $\operatorname{MSW}$ | gruplar içi kareler ortalaması, $\operatorname{SSW}/(N - k)$ | @sec:anova-sums-of-squares |
| $\psi$ | grup ortalamalarının bir kontrastı, $\sum_i c_i = 0$ olan bir $\sum_i c_i\mu_i$ bileşimi | @sec:anova-contrasts |
| $q_{k,\nu,\alpha}$ | studentlaştırılmış açıklık dağılımının üst $\alpha$ noktası | @sec:anova-contrasts |
| $\gamma_{ij}$ | iki yönlü bir düzenin $(i, j)$ hücresinin etkileşimi | @sec:anova-two-way |
