---
title: Alıştırmalar
source: content/P2-statistics/12-normal-linear-model/exercises.md
source_hash: "52e95789"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nlm-blue-mean {level=1}
Üç alet aynı $\mu$ uzunluğunu ölçüyor. Okumalar $10.2$, $9.8$ ve $10.6$'dır; hata varyansları $\sigma^2$, $\sigma^2$ ve $4\sigma^2$'dir ve hatalar bağımsızdır.

1. Modeli, $X = \mathbf{1}$ ve köşegen bir $V$ ile @sec:nlm-gls içindeki biçimde yazın.
2. $\mu$ için en iyi doğrusal yansız kestiricinin ağırlıklarını ve değerini bulun.
3. Varyansını, üç okumanın sade ortalamasının varyansıyla karşılaştırın.
:::

::: exercise exr:nlm-one-coefficient {level=1}
$n = 24$ gözlem ve $p = 4$ katsayılı bir regresyon, standart hatası $0.6$ olan $\hat\beta_3 = 1.5$ değerini ve $\operatorname{RSS} = 40$ değerini verir.

1. $H_0 : \beta_3 = 0$ için $F$ istatistiğini ve serbestlik derecelerini bulun.
2. Onu $F_{1, 20, 0.05} = 4.351$ ile karşılaştırın. $H_0$, $0.05$ düzeyinde reddedilir mi?
3. Üçüncü sütun olmadan kurulan modelin $\operatorname{RSS}_0$ değerini bulun.
:::

::: exercise exr:nlm-cochran-df {level=1}
Tek yönlü bir düzende 4, 4, 6, 6 ve 10 gözlemli beş grup vardır.

1. $n$ değerini ve @ex:nlm-one-way-cochran içindeki üç parçanın ranklarını verin.
2. Grup ortalamalarının eşitliği için kurulan $F$ testinin serbestlik derecelerini verin.
3. İlkinden sonraki iki parçanın ranklarının toplamının $n - 1$ olduğunu gösterin ve nedenini söyleyin.
:::

::: exercise exr:nlm-mle-bias {level=2}
Normal doğrusal modelde $m = n - p$ olsun ve $c > 0$ için $\sigma^2$'nin $\frac{\operatorname{RSS}}{c}$ kestiricilerini ele alın.

1. $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(m)$ bağıntısını kullanarak hata kareler ortalamasının $\sigma^4\big(\frac{2m}{c^2} + (\frac{m}{c} - 1)^2\big)$ olduğunu gösterin.
2. $c = m + 2$ seçiminin en küçük hata kareler ortalamasını verdiğini gösterin.
3. $n = 10$ ve $p = 3$ için $c = 7$, $c = 9$ ve $c = 10$ değerlerini karşılaştırın. Hangisi en çok olabilirlik kestiricisidir?
:::

::: exercise exr:nlm-projection-form {level=2}
$\mathbf{Z}$, $\mathbb{R}^3$ içinde standart normal olsun; $J$ birlerden oluşan $3 \times 3$ matris, $A = I - \frac13J$ ve $B = \frac13J$ olsun.

1. $A$ ve $B$'nin simetrik olduğunu ve $A^2 = A$, $B^2 = B$ eşitliklerini sağladığını gösterin; ranklarını bulun.
2. $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ ve $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$ formlarının dağılımlarını bulun ve bağımsız olduklarını gösterin.
3. İki formu $\bar Z$ ve $Z_i - \bar Z$ terimleriyle yazın.
:::

::: exercise exr:nlm-noncentral-direct {level=2}
$\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$ olsun; @prop:nlm-noncentral-mean içindeki üreten fonksiyonu kullanmayın.

1. $E\,Y_i^2 = 1 + \mu_i^2$ olduğunu gösterin ve $E\lVert\mathbf{Y}\rVert^2 = r + \lVert\boldsymbol{\mu}\rVert^2$ sonucunu çıkarın.
2. $Z_i$ standart normal olmak üzere $Y_i^2 = \mu_i^2 + 2\mu_iZ_i + Z_i^2$ yazın ve $\operatorname{Var}Y_i^2 = 2 + 4\mu_i^2$ olduğunu gösterin.
3. $\chi^2(r, \lambda)$ dağılımının varyansını çıkarın.
:::

::: exercise exr:nlm-two-rss {level=2}
$n = 40$ ve $p = 6$ olan bir modelde $\operatorname{RSS} = 120$ olsun. Üç sütunu çıkarılınca $\operatorname{RSS}_0 = 150$ olsun.

1. $F$ değerini ve serbestlik derecelerini bulun.
2. $F_{3, 34, 0.05} = 2.883$ olduğuna göre, indirgenmiş model $0.05$ düzeyinde reddedilir mi?
3. İki model de sabit terimi içerdiğinde $F$'yi iki modelin $R^2$ ve $R_0^2$ değerleriyle ifade edin.
:::

::: exercise exr:nlm-wh-anscombe {level=2}
Anscombe'un ilk veri kümesinde $n = 11$, $\bar x = 9$, $S_{xx} = 110$, doğru $\hat y = 3.0001 + 0.5001x$ ve $s = 1.2366$'dır (@ex:ols-anscombe-bands). $F_{2, 9, 0.05} = 4.2565$ ve $t_{9, 0.025} = 2.2622$ değerlerini kullanın.

1. Working-Hotelling bandının çarpanını bulun.
2. Bandın ve noktasal aralığın $x = 9$ ve $x = 14$ noktalarındaki yarı genişliklerini bulun.
3. $x = 4$ ve $x = 14$ noktalarındaki yarı genişlikler neden eşittir?
:::

::: exercise exr:nlm-m-positive {level=2}
$G$, $p \times p$ boyutlu pozitif tanımlı bir matris ve $C$, rankı $q$ olan $q \times p$ boyutlu bir matris olsun. $M = CGC^{\mathsf T}$ matrisinin pozitif tanımlı olduğunu gösterin. İspat $C$'nin rankını nerede kullanır?
:::

::: exercise exr:nlm-ellipsoid-order {level=3}
$\Sigma_1$ ve $\Sigma_2$, $\Sigma_2 - \Sigma_1$ pozitif yarı tanımlı olacak biçimde $p \times p$ boyutlu pozitif tanımlı matrisler olsun ve bir $k > 0$ için $E_i = \{\mathbf{u} : \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u} \le k\}$ olsun.

1. @prop:nlm-scheffe-shadows ispatını kullanarak, ancak ve ancak her $\mathbf{a}$ için $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}$ ise $\mathbf{u} \in E_i$ olduğunu gösterin.
2. $E_1 \subseteq E_2$ sonucunu çıkarın.
3. Bunu @ex:nlm-endpoint içindeki kestiricilere uygulayın ve @fig:nlm-gauss-markov içindeki iki temas noktasını açıklayın.
:::

::: exercise exr:nlm-restricted {level=3}
$\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$, @thm:nlm-f-test ispatındaki kısıtlı kestirici olsun.

1. $C\mathbf{b} = \mathbf{0}$ kısıtı için bir Lagrange çarpanı kullanarak $\tilde{\boldsymbol{\beta}}$'yi yeniden türetin.
2. $\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2(G - GC^{\mathsf T}M^{-1}CG)$ olduğunu gösterin.
3. $H_0$ altında $\tilde{\boldsymbol{\beta}}$'nin yansız olduğunu ve kovaryansının pozitif yarı tanımlı matrislerin sıralamasında $\hat{\boldsymbol{\beta}}$'nin kovaryansından büyük olmadığını gösterin. Bu, @thm:nlm-gauss-markov ile neden çelişmez?
:::

::: exercise exr:nlm-three-tests {level=3}
@thm:nlm-f-test koşullarında $\rho = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$ olsun. Üç büyük örneklem istatistiği şunlardır: Wald istatistiği $W = n(\rho - 1)$, olabilirlik oranı istatistiği $\mathrm{LR} = n\ln\rho$ ve skor istatistiği $\mathrm{LM} = n(1 - \frac1\rho)$.

1. $W \ge \mathrm{LR} \ge \mathrm{LM}$ olduğunu gösterin.
2. Her birinin $F$'nin artan bir fonksiyonu olduğunu gösterin.
3. Her biri kendi kesin kritik değerini kullandığında üç testin neden aynı kararları verdiğini, her biri $\chi^2_{q, \alpha}$ kullandığında ise neden farklı kararlar verebildiğini açıklayın.
:::

::: exercise exr:nlm-independence-converse {level=3}
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal olsun; $A$ ve $B$, $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$ ve $\mathbf{Z}^{\mathsf T}B\mathbf{Z}$ bağımsız olacak biçimde izdüşüm matrisleri olsun.

1. Her simetrik $S$ için $\operatorname{Var}\mathbf{Z}^{\mathsf T}S\mathbf{Z} = 2\operatorname{tr}S^2$ olduğunu gösterin.
2. Bunu $S = A + B$ için uygulayın ve $\operatorname{tr}(AB) = 0$ sonucunu çıkarın.
3. $\operatorname{tr}(AB) = \operatorname{tr}\big((BA)^{\mathsf T}BA\big)$ olduğunu gösterin ve $AB = 0$ sonucuna varın.
:::

::: exercise exr:nlm-cochran-1934 {level=4 source=cochran1934}
Cochran'ın 1934 tarihli makalesinin ilk bölümünü okuyun [@cochran1934]. Kuadratik formlar üzerine teoremini @thm:nlm-cochran içindeki gösterimle yazın. Hangi koşulları varsayıyor ve ispatı, bu bölümdeki direkt toplamlarla yapılan ispattan nasıl ayrılıyor? Sonra onun kovaryans analizine uygulamasını bulun ve bunun $\mathbb{R}^n$'nin hangi ayrışımını kullandığını söyleyin.
:::

::: exercise exr:nlm-aitken-1936 {level=4 source=aitken1936}
Aitken'in 1936 tarihli makalesini okuyun [@aitken1936]. Korelasyonlu gözlemler için kestiricisini bulun ve onu @eq:nlm-gls biçiminde yazın. Sonra en küçük varyansa sahip olduğunu gösteren ispatını izleyin ve onu @thm:nlm-aitken içindeki beyazlatma ispatıyla karşılaştırın.
:::

::: exercise exr:nlm-plackett-1950 {level=4 source=plackett1950}
Plackett'in 1950 tarihli makalesi en küçük kareler üzerine teoremler verir [@plackett1950]. Bunlar arasında, bir gözlem eklendiğinde kestirimi güncelleme yolu da vardır. $A = X^{\mathsf T}X$ olsun ve yanıtı $y$ olan bir $\mathbf{x}$ satırı ekleyin.

1. $(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} - \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$ olduğunu gösterin.
2. Yeni kestirimin, $\mathbf{k} = \frac{A^{-1}\mathbf{x}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$ olmak üzere $\hat{\boldsymbol{\beta}} + \mathbf{k}(y - \mathbf{x}^{\mathsf T}\hat{\boldsymbol{\beta}})$ olduğunu gösterin.
3. Bulduğunuz formülleri makaledeki formüllerle karşılaştırın.
:::

::: exercise exr:nlm-compute {level=2 compute=true}
`examples/P2/linmodel` ve `examples/P2/dist` paketlerini kullanın.

1. `OneWay` ile 5'erli üç grubun tasarımını kurun. Grup ortalamaları eşit ve $\sigma = 1$ iken `SimulateF` ile 4000 $F$ değeri üretin ve bunların $F(2, 12)$ dağılımına olan `KS` uzaklığını hesaplayın. Onu $\frac{1.36}{\sqrt{4000}}$ ile karşılaştırın.
2. Grup ortalamaları $0$, $1.5$ ve $3$ ve $\sigma = 2$ ile yeniden simüle edin. $F_{2, 12, 0.05}$ değerinin üstünde kalan değerlerin payını bulun ve onu `FPower(0.05, 2, 12, 5.625)` ile karşılaştırın.
3. Bu ortalamalar için $0.9$ gücünü veren en küçük ortak grup büyüklüğünü bulun.
:::

## Konuşalım

- En küçük kareler, en iyi doğrusal yansız kestiricidir. Birçok istatistikçi yine de bazı veriler için neden yanlı ya da doğrusal olmayan bir kestiriciyi tercih eder?
- Bir çalışma anlamlı bir genel $F$ testi bildiriyor, sonra başlık olarak grup ortalamalarının en büyük farkını seçiyor. Yazarlar @sec:nlm-ellipsoids içindeki aralıklardan hangilerini kullanmalı ve neden?
- Bir iktisatçı 15 gözlemle bile her zaman sandviç standart hataları bildiriyor. Ona ne söylerdiniz?
