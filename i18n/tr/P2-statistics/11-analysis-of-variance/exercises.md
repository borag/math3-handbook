---
title: Alıştırmalar
source: content/P2-statistics/11-analysis-of-variance/exercises.md
source_hash: "6bee9963"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:anova-table-from-summaries {level=1}
Üç sınıf aynı sınava giriyor. Sınıf büyüklükleri 8, 10 ve 12, ortalamalar 62, 70 ve 66, örneklem varyansları 50, 40 ve 45'tir. ANOVA tablosunu doldurun ve $F$ istatistiğini bulun.
:::

::: exercise exr:anova-f-point {level=1}
Tabloları (@sec:p2-tables) kullanarak $F_{3,16,0.05}$ ve $F_{2,27,0.01}$ değerlerini bulun. @exr:anova-table-from-summaries alıştırmasındaki $F$, 0.05 düzeyinde reddeder mi?
:::

::: exercise exr:anova-two-way-df {level=1}
$4 \times 3$ bir tasarımda her hücrede $n = 3$ birim vardır. $A$, $B$, $AB$, hata ve toplam için serbestlik derecelerini verin ve toplamlarının tuttuğunu kontrol edin.
:::

::: exercise exr:anova-decomposition-hand {level=2}
İki grubun verileri $1, 3$ ve $4, 6, 8$'dir. $\operatorname{SST}$, $\operatorname{SSB}$ ve $\operatorname{SSW}$ değerlerini tanımlarından hesaplayın ve @thm:anova-decomposition teoremini kontrol edin.
:::

::: exercise exr:anova-f-equals-t2 {level=2}
@exr:anova-decomposition-hand alıştırmasının verileri için birleştirilmiş iki örneklem $t$ istatistiğini ve $F$ istatistiğini hesaplayın ve $F = t^2$ olduğunu kontrol edin.
:::

::: exercise exr:anova-ems {level=2}
$n = 6$ olan dört grubun etkileri $\alpha = (-2, 0, 0, 2)$ ve $\sigma = 3$'tür. $\mathbb{E}[\operatorname{MSB}]$, $\mathbb{E}[\operatorname{MSW}]$ ve bunların oranını bulun.
:::

::: exercise exr:anova-contrast-interval {level=2}
Canan'ın verileri için $\mu_D - \frac13(\mu_A + \mu_B + \mu_C)$ kontrastının $\%95$'lik aralığını önce @prop:anova-contrast-interval ile, sonra Scheffé yöntemiyle verin.
:::

::: exercise exr:anova-paired-block {level=2}
Beş öğrenci bir kurstan önce ve sonra sınava giriyor. Puanlar $(12, 15)$, $(10, 14)$, $(14, 15)$, $(9, 13)$ ve $(11, 12)$'dir. Eşleştirilmiş $t$ istatistiğini, sonra blok tablosunu hesaplayın ve @prop:anova-paired-as-block önermesini kontrol edin.
:::

::: exercise exr:anova-unbalanced {level=2}
$2 \times 2$ bir tasarımda hücrelerin verileri şöyledir: satır 1'de $(2, 2, 2)$, $(4)$; satır 2'de $(4)$, $(6, 6, 6)$. @sec:anova-two-way kısmındaki formüllerle $\operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$ toplamının $\operatorname{SST}$ olmadığını gösterin.
:::

::: exercise exr:anova-f-null-direct {level=3}
@thm:anova-f-null teoremini izdüşümler kullanmadan ispatlayın. $H_0$ altında $\big(\frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}\big)_i$ vektörünün $\mathcal{N}(\mathbf{0}, I_k)$ olduğunu, $\frac{\operatorname{SSB}}{\sigma^2}$ ifadesinin bu vektörün bir doğruya olan uzaklığının karesi olduğunu gösterin ve $\operatorname{SSW}$ için her grupta @thm:sdist-normal-sample teoremini kullanın.
:::

::: exercise exr:anova-scheffe-f {level=3}
@thm:anova-scheffe teoreminin ispatından yararlanarak, $\alpha$ düzeyindeki $F$ testinin $H_0$'ı ancak ve ancak Scheffé aralığı 0'ı içermeyen bir kontrast varsa reddettiğini gösterin. Bu hangi kontrasttır?
:::

::: exercise exr:anova-two-way-proof {level=3}
@thm:anova-two-way-decomposition teoreminin ispatını tamamlayın. Dört parçanın altı ortogonallik bağıntısının hepsini kontrol edin ve dört alt uzayın her birinin boyutunu bulun.
:::

::: exercise exr:anova-contrast-f {level=3}
$c^{(1)}, \ldots, c^{(k-1)}$ ikişer ikişer ortogonal kontrastlar olsun. $H_0$ altında $\frac{\operatorname{SS}_l}{\sigma^2}$ ifadelerinin bağımsız $\chi^2(1)$ olduğunu ve $\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$ olduğunu gösterin. Eşit büyüklükte $k = 3$ grup için böyle bir küme verin.
:::

::: exercise exr:anova-fisher-z {level=4 source=fisher1925}
Fisher'ın 1925 tarihli kitabı $F$ yerine $z = \frac12\ln F$ istatistiğini tablolaştırdı. $z$'nin üst $\alpha$ noktasının $\frac12\ln F_{m,n,\alpha}$ olduğunu gösterin. Canan'ın verileri için $z$'yi ve $(3, 16)$ ve $\alpha = 0.05$ için $z$ noktasını hesaplayın. Fisher basılı bir tablo için neden $z$'yi tercih etmiş olabilir?
:::

::: exercise exr:anova-scheffe-tukey {level=4 source=scheffe1953}
Scheffé, yöntemini ikili farklar için Tukey'in yöntemiyle karşılaştırdı. $k = 2$ için ikisinin de iki örneklem $t$ aralığını verdiğini gösterin. $k = 4$, $\nu = 16$ ve $\alpha = 0.05$ için iki ortalamanın farkına ait $\frac{q}{\sqrt2}$ ve $\sqrt{3F}$ yarı genişliklerini $q_{4,16,0.05} = 4.046$ ile karşılaştırın.
:::

::: exercise exr:anova-tukey-gaps {level=4 source=tukey1949}
1949'da Tukey sıralı ortalamaları komşular arasındaki boşluklara göre gruplara ayırdı. Canan'ın ortalamalarını sıralayın ve boşlukları bulun. @ex:anova-lan-pairs örneğindeki Tukey yarı genişliği $3.13$'ten büyük bir boşluk var mı? Hangi çiftler $3.13$'ten fazla farklıdır ve hangi gübre kümelerinin içinde fark görülmez?
:::

::: exercise exr:anova-compute {level=2 compute=true}
`examples/P2/anova` içindeki `PowerSim` ile $k = 4$ grup, $f = 0.25$ etki büyüklüğü ve grup başına $n = 10, 20, 30, 50$ için, her biri 4000 çalıştırmayla, $\%5$'lik $F$ testinin gücünü kestirin. Bu listede gücü en az 0.8 olan en küçük $n$ değerini bulun ve @fig:anova-power ile karşılaştırın.
:::

## Konuşalım

- Bir makale diyetlerin çiftleri arasında yirmi $t$ testi bildiriyor ve bunlardan birinde $p = 0.03$ buluyor. Yazarlara ne sorardınız?
- @ex:anova-minh örneğindeki etkileşim testinde $p = 0.098$'dir. Etkileşimi atıp toplamsal modelde ana etkileri test etmek doğru mudur?
- Canan rastgeleleştirme yapamadı: eski gübre yolun yakınındaki parsellere konmak zorunda. Varyans analizi yine de ne söyleyebilir?
