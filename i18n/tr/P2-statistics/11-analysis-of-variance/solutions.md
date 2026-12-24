---
title: Çözümler
source: content/P2-statistics/11-analysis-of-variance/solutions.md
source_hash: "a8b8c340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anova-one-way
1. $N = 20$ ve modelin dört parametresi vardır: $\mu_1$, $\mu_2$, $\mu_3$ ve $\sigma^2$.
2. $\hat\mu = \frac{40 + 72 + 150}{20} = 13.1$ ve $\hat\alpha = (-3.1, -1.1, 1.9)$. Kontrol: $4(-3.1) + 6(-1.1) + 10(1.9) = 0$.
3. Bu koşul olmazsa, her $c$ için $\mu + c$ ve $\alpha_i - c$ aynı grup ortalamalarını verir. Bu yüzden parametreler verinin dağılımı tarafından belirlenmez.
:::

::: answer chk:anova-sums-of-squares
1. Genel ortalama 7'dir, $\operatorname{SSB} = 4(4 + 0 + 4) = 32$ ve $\operatorname{SSW} = 3(2 + 3 + 1) = 18$. O hâlde $F = \frac{32/2}{18/9} = 8$.
2. Gruplar arası 3, gruplar içi 26, toplam 29.
3. Alternatif hipotez altında $\operatorname{MSB}$ genellikle $\sigma^2$'den büyüktür. Bu yüzden büyük $F$, $H_0$'a karşı kanıttır. Küçük bir $F$ ise $H_0$ ile uyumludur.
:::

::: answer chk:anova-expected
1. $\mathbb{E}[\operatorname{MSW}] = 9$ ve $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{2} = 33$.
2. $f = \frac{\sqrt{8/3}}{3} = 0.54$.
3. Kareler ortalamalarının beklenen değerleri hakkındaki teorem yalnızca ortalaması 0 ve varyansı $\sigma^2$ olan, korelasyonsuz hatalar ister. $F$'nin sıfır hipotezi altındaki dağılımı ise normal hatalar ister.
:::

::: answer chk:anova-contrasts
1. Evet, çünkü $1 + 1 - 2 = 0$. Evet, çünkü $1 \cdot 1 + 1 \cdot (-1) + (-2) \cdot 0 = 0$.
2. $s\sqrt{\frac14 + \frac14} = \sqrt{2 \cdot \frac12} = 1$.
3. Scheffé'nin $3.117$ değeri, altı çift için Bonferroni'nin $3.008$ değerinden büyüktür.
:::

::: answer chk:anova-two-way
1. $A$: 2, $B$: 3, $AB$: 6, hata: $12(2 - 1) = 12$, toplam: 23.
2. Genel ortalama 6.5'tir, satır ortalamaları 6 ve 7'dir, sütun ortalamaları 5.5 ve 7.5'tir. Böylece $\gamma_{11} = 5 - 6 - 5.5 + 6.5 = 0$: etkileşim yoktur.
3. $n = 1$ ise hatanın serbestlik derecesi $ab(n - 1) = 0$ olur. Bu yüzden etkileşimin kendisi dışında $\sigma^2$'yi kestiren hiçbir şey kalmaz.
:::

::: answer chk:anova-blocks
1. İşlemler 2, bloklar 5, hata 10.
2. $\frac{10 \cdot 1.58^2}{1.513} = 16.50$.
3. Bloklar birbirinden farklı olmadığında. O zaman tasarım hatanın $b - 1$ serbestlik derecesini kaybeder ve karşılığında hiçbir şey kazanmaz.
:::

::: answer chk:anova-assumptions
1. Fazla serbest olur: küçük grubun varyansı büyüktür, bu yüzden $\operatorname{MSW}$ çok küçük çıkar.
2. $H_0$ altında birimler değiştirilebilirdir. Bu yüzden veri verildiğinde her yeniden etiketleme eşit olasılıklıdır. Test, hataların bir modelini değil, bu dağılımı kullanır.
3. Birimler arasında bağımlılık, örneğin aynı bir nedeni paylaşan, aynı gruptan parseller.
:::

::: answer chk:anova-regression
1. $p_0 = 1$, $p_1 = 5$ ve $F$'nin serbestlik dereceleri $4$ ve $25$'tir.
2. $\mu_2 - \mu_1$, yani taban grup olan grup 1'den farkı.
3. $F = \frac{10/2}{40/20} = 2.5$.
:::

## Alıştırmalar

::: solution exr:anova-table-from-summaries
Genel ortalama $\frac{496 + 700 + 792}{30} = 66.27$'dir. Buradan $\operatorname{SSB} = 8(4.27)^2 + 10(3.73)^2 + 12(0.27)^2 = 285.9$ olur ve serbestlik derecesi 2'dir. $\operatorname{SSW} = 7 \cdot 50 + 9 \cdot 40 + 11 \cdot 45 = 1205$ olur ve serbestlik derecesi 27'dir. Kareler ortalamaları $142.9$ ve $44.63$'tür, dolayısıyla $F = 3.20$. Toplam, 29 serbestlik derecesiyle $1490.9$'dur.
:::

::: solution exr:anova-f-point
$F_{3,16,0.05} = 3.239$ ve $F_{2,27,0.01} = 5.488$. $F_{2,27,0.05} = 3.354 > 3.20$ olduğu için test 0.05 düzeyinde reddetmez ($p = 0.056$).
:::

::: solution exr:anova-two-way-df
$A$: 3, $B$: 2, $AB$: 6, hata: $12 \cdot 2 = 24$, toplam: 35. Gerçekten $3 + 2 + 6 + 24 = 35 = 36 - 1$.
:::

::: solution exr:anova-decomposition-hand
Genel ortalama 4.4'tür ve grup ortalamaları 2 ile 6'dır. $\operatorname{SST} = 3.4^2 + 1.4^2 + 0.4^2 + 1.6^2 + 3.6^2 = 29.2$, $\operatorname{SSB} = 2 \cdot 2.4^2 + 3 \cdot 1.6^2 = 19.2$ ve $\operatorname{SSW} = 2 + 8 = 10$. Gerçekten $19.2 + 10 = 29.2$.
:::

::: solution exr:anova-f-equals-t2
$s_p^2 = \frac{10}{3}$ ve farkın standart hatası $\sqrt{\frac{10}{3}(\frac12 + \frac13)} = \frac53$'tür. Böylece $t = \frac{4}{5/3} = 2.4$. Ayrıca $F = \frac{19.2/1}{10/3} = 5.76 = 2.4^2$.
:::

::: solution exr:anova-ems
$\mathbb{E}[\operatorname{MSW}] = 9$ ve $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{3} = 25$. Oran 2.78'dir.
:::

::: solution exr:anova-contrast-interval
$\hat\psi = 26 - \frac{68}{3} = 3.33$ ve $\sum_i \frac{c_i^2}{n_i} = \frac{3 \cdot \frac19 + 1}{5} = \frac{4}{15}$, dolayısıyla standart hata $\sqrt{3 \cdot \frac{4}{15}} = 0.894$'tür. $t$ aralığı $3.33 \pm 2.120 \cdot 0.894 = (1.44, 5.23)$'tür. Scheffé aralığı $3.33 \pm 3.117 \cdot 0.894 = (0.54, 6.12)$'dir.
:::

::: solution exr:anova-paired-block
Farklar $3, 4, 1, 4, 1$'dir ve $\overline{d} = 2.6$, $s_d^2 = 2.3$. Böylece $t = \frac{2.6}{\sqrt{2.3/5}} = 3.83$ ve $t^2 = 14.70$. Blok tablosunda $\operatorname{SS}_{\text{tr}} = 16.9$, $\operatorname{SS}_{\text{bl}} = 17.0$, 4 serbestlik derecesiyle $\operatorname{SSE} = 4.6$ ve $\operatorname{SST} = 38.5$'tir. O zaman $F = \frac{16.9}{4.6/4} = 14.70$.
:::

::: solution exr:anova-unbalanced
Genel ortalama 4'tür, satır ortalamaları ve sütun ortalamaları 2.5 ile 5.5'tir, hücre ortalamaları 2, 4, 4, 6'dır. $\operatorname{SST} = 6 \cdot 4 = 24$. $\operatorname{SSA} = \operatorname{SSB} = 8 \cdot 1.5^2 = 18$. Etkileşimler 1, 0, 0, $-1$'dir, dolayısıyla $\operatorname{SSAB} = 3 + 3 = 6$ ve $\operatorname{SSE} = 0$. Parçaların toplamı $42 \ne 24$ eder. Satır 1 çoğunlukla sütun 1'in birimlerini içerir, bu yüzden satır parçası ile sütun parçası ortogonal değildir.
:::

::: solution exr:anova-f-null-direct
$H_0$ altında bütün $\mu_i = \mu$'dür. Grup ortalamaları bağımsızdır, dolayısıyla $W_i = \frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}$ değişkenleri bağımsız $\mathcal{N}(0, 1)$'dir. $\mathbf{u} = (\sqrt{n_i/N})_i$ olsun, bu bir birim vektördür. $\overline{Y} - \mu = \frac1N\sum_j n_j(\overline{Y}_{j\cdot} - \mu)$ olduğundan $\frac{\sqrt{n_i}(\overline{Y} - \mu)}{\sigma} = u_i(\mathbf{u}^{\mathsf T}\mathbf{W})$ buluruz. Böylece $\frac{\operatorname{SSB}}{\sigma^2} = \lVert\mathbf{W} - (\mathbf{u}^{\mathsf T}\mathbf{W})\mathbf{u}\rVert^2$ olur. Bu, $\mathbf{W}$'nin $\mathbf{u}$ doğrusuna olan uzaklığının karesidir ve @thm:sdist-projection-chi-squared gereğince $\chi^2(k - 1)$'dir. $i$ grubunda @thm:sdist-normal-sample, $\frac{(n_i - 1)S_i^2}{\sigma^2}$'yi $\overline{Y}_{i\cdot}$'den bağımsız bir $\chi^2(n_i - 1)$ yapar. Gruplar bağımsızdır, bu yüzden $\frac{\operatorname{SSW}}{\sigma^2}$, $\chi^2(N - k)$'dir ve bütün grup ortalamalarından, dolayısıyla $\operatorname{SSB}$'den bağımsızdır. Oran $F(k - 1, N - k)$'dir.
:::

::: solution exr:anova-scheffe-f
İspattaki Cauchy-Schwarz adımını, $\overline{Y}_{i\cdot} - \mu_i$ yerine $D_i = \overline{Y}_{i\cdot}$ alarak uygulayın. Bu, şu sonucu verir:
$$ \max_c \frac{\hat\psi_c^2}{s^2\sum_i c_i^2/n_i} = \frac{\operatorname{SSB}}{\operatorname{MSW}} = (k - 1)F . $$
$c$'nin Scheffé aralığı 0'ı ancak ve ancak $\hat\psi_c^2 > S^2 s^2\sum_i c_i^2/n_i$ ise dışarıda bırakır. Bu yüzden bir aralığın 0'ı dışarıda bırakması ancak ve ancak $(k - 1)F > (k - 1)F_{k-1,N-k,\alpha}$ ise olur ve bu, $F$ testinin reddidir. Kontrast, $c_i = n_i(\overline{Y}_{i\cdot} - \overline{Y})$ olan maksimumlayıcıdır.
:::

::: solution exr:anova-two-way-proof
$r$, $c$, $g$'nin her biri hücreler üzerinde sabittir ve $e$'nin her hücredeki toplamı 0'dır, bu yüzden $e$ diğer üçüne ortogonaldir. Sonra $r \cdot c = n(\sum_i r_i)(\sum_j c_j) = 0$, $r \cdot g = n\sum_i r_i\sum_j g_{ij} = 0$ ve $c \cdot g = n\sum_j c_j\sum_i g_{ij} = 0$, çünkü $g$'nin satır ve sütun toplamları 0'dır. Satır uzayı, satırlar üzerinde sabit ve toplamı 0 olan vektörleri içerir: boyutu $a - 1$'dir. Sütun uzayının boyutu $b - 1$'dir. Etkileşim uzayı, satır ve sütun toplamları sıfır olan $a \times b$ dizilerini içerir: boyutu $(a - 1)(b - 1)$'dir. Hücre içi uzay, her hücrede toplamı 0 olan vektörleri içerir: boyutu $ab(n - 1)$'dir. Dört uzay birbirine ve $\mathbf{1}$'e ortogonaldir ve boyutların toplamı $abn - 1$ eder. Böylece bu uzaylar $\mathbf{1}^{\perp}$'yi gerer ve $\mathbf{Y} - \overline{Y}\mathbf{1}$'in her parçası, kendi uzayına izdüşümüdür.
:::

::: solution exr:anova-contrast-f
@prop:anova-orthogonal-contrasts ispatında $\operatorname{SS}_l$, $\mathbf{Y}$'nin $\mathbf{v}_l$ doğrusuna izdüşümünün uzunluğunun karesidir. Bu doğrular ortogonaldir ve $L \subset V_T$ içinde yer alır. $H_0$ altında ortalama vektörü $\mathbf{1}$'in bir katıdır, yani bu doğrulara ve $V_T^{\perp}$'ye ortogonaldir. $\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$ için @thm:sdist-projection-chi-squared, $\frac{\operatorname{SS}_l}{\sigma^2}$ değişkenlerini bağımsız $\chi^2(1)$ yapar ve bunlar $\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$'dan bağımsızdır. Böylece $\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$. $k = 3$ için: $(1, -1, 0)$ ve $(1, 1, -2)$.
:::

::: solution exr:anova-fisher-z
$F \mapsto \frac12\ln F$ dönüşümü artandır, bu yüzden $\mathbb{P}(z > \frac12\ln F_{m,n,\alpha}) = \mathbb{P}(F > F_{m,n,\alpha}) = \alpha$. Canan için $z = \frac12\ln 9.44 = 1.12$ ve nokta $\frac12\ln 3.239 = 0.59$'dur. $z$'nin dağılımı $F$'ninkinden daha çok normale yakındır ve noktaları serbestlik derecesiyle yavaş değişir. Bu yüzden enterpolasyonlu kısa bir tablo pek çok durumda işe yarar [@fisher1925].
:::

::: solution exr:anova-scheffe-tukey
$k = 2$ için $\max - \min = |Z_1 - Z_2| = \sqrt2|Z|$ olur ve $Z \sim \mathcal{N}(0, 1)$'dir, dolayısıyla $\frac{q_{2,\nu,\alpha}}{\sqrt2} = t_{\nu,\alpha/2}$. Ayrıca $F(1, \nu)$, $T^2$'nin dağılımı olduğu için $\sqrt{F_{1,\nu,\alpha}} = t_{\nu,\alpha/2}$. $k = 4$ için: $\frac{4.046}{\sqrt2} = 2.861$, buna karşılık $\sqrt{3 \cdot 3.239} = 3.117$. Yani Tukey aralıkları $\%8$ daha kısadır [@scheffe1953].
:::

::: solution exr:anova-tukey-gaps
Sıralı ortalamalar A 21, C 22, B 25, D 26'dır ve boşluklar 1, 3 ve 1'dir. Hiçbir boşluk 3.13'ü aşmaz. A ile B, A ile D ve C ile D arasındaki farklar 3.13'ten büyüktür. Yani A ile C arasında fark görünmez, C ile B arasında da görünmez, B ile D arasında da görünmez: kümeler örtüşür ve boşluklar ortalamaları ayrı gruplara bölmez [@tukey1949].
:::

::: hint exr:anova-compute
Etkileri $\sqrt{\frac1k\sum_i \alpha_i^2} = 0.25\sigma$ olacak şekilde seçin, örneğin $\sigma = 1$ ve $0.25\frac{(-1.5, -0.5, 0.5, 1.5)}{\sqrt{1.25}}$. Güçlerin 0.21, 0.42, 0.61 ve 0.84'e yakın olmasını bekleyin, dolayısıyla ilk uygun değer $n = 50$'dir. İlk ikisi, @fig:anova-power içinde $f = 0.2$ ve $f = 0.3$ noktaları arasında yer alır.
:::
