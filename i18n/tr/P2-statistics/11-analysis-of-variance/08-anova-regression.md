---
title: Regresyon olarak ANOVA
source: content/P2-statistics/11-analysis-of-variance/08-anova-regression.md
source_hash: "d34a5fcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek yönlü model, Bölüm 10'daki bir [[linear-regression-model|doğrusal modeldir]]. Bu bakış, $F$ testini iki modelin karşılaştırılması olarak açıklar ve önceki kısımlardaki formüllerin ele alamadığı tasarımları da ele alır.

## Gösterge sütunları

$N$ yanıtı $\mathbf{Y}$ içinde alt alta dizin. Her $i$ grubu için $\mathbf{x}_i$, $i$ grubunun birimlerinde 1, başka yerlerde 0 olan [[indicator-regressor|gösterge sütunu]] olsun. $\mathbb{E}\mathbf{Y} = \sum_i \mu_i\mathbf{x}_i$ modelinin [[design-matrix|tasarım matrisi]] $X = [\mathbf{x}_1 \cdots \mathbf{x}_k]$'dir ve rankı $k$'dır. Sütunlar ortogonaldir ve $\mathbf{x}_i^{\mathsf T}\mathbf{x}_i = n_i$ olur. Bu yüzden $X^{\mathsf T}X$ köşegendir ve $\mu_i$'nin [[least-squares-estimator|en küçük kareler kestirimi]] $\overline{Y}_{i\cdot}$'dir. [[fitted-value|Uyum değerleri]] grup ortalamalarıdır, artık kareler toplamı $\operatorname{SSW}$'dir ve $s^2 = \frac{\operatorname{SSW}}{N - k}$, @prop:ols-rss-expectation ile verilen kestirimdir.

Yazılımlar çoğu zaman sabit terimi ve $k - 1$ göstergeyi kullanır; bir grup taban grup olur. Sütun uzayı aynıdır, bu yüzden uyum da aynıdır. Ancak her katsayı artık taban grupla arasındaki farktır.

::: example ex:anova-lan-coding (Canan'ın verisi, taban grupla)
A'yı taban grup alın: sütunlar $\mathbf{1}$ ile B, C ve D'nin göstergeleridir. En küçük kareler katsayıları $21$, $4$, $1$ ve $5$'tir: A'nın ortalaması ile B, C ve D'nin ondan farkları. Her birinin standart hatası $\sqrt{3 \cdot \frac25} = 1.10$'dur ve $t$ istatistikleri 16 serbestlik derecesinde 3.65, 0.91 ve 4.56'dır. Bunlar, @ex:anova-lan-pairs içindeki altı çiftin üçüdür ve düzeltme yapılmamıştır.
:::

## İç içe modeller

::: proposition prop:anova-nested-models (İç içe modellerin F testi)
$\mathbf{Y} \sim \mathcal{N}(\boldsymbol\mu, \sigma^2 I_N)$ olsun ve $V_0 \subset V_1$, boyutları $p_0 < p_1 < N$ olan $\mathbb{R}^N$ alt uzayları olsun. $\operatorname{RSS}_0$ ve $\operatorname{RSS}_1$, $V_0$ ve $V_1$ içindeki en küçük kareler uyumlarının artık kareler toplamları olsun. $\boldsymbol\mu \in V_0$ ise şu doğrudur:
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS}_1)/(p_1 - p_0)}{\operatorname{RSS}_1/(N - p_1)} \sim F(p_1 - p_0, N - p_1) . $$
:::

::: proof
$P_0$ ve $P_1$, $V_0$ ve $V_1$ üzerine ortogonal izdüşümler, yani iki uyumun [[hat-matrix|şapka matrisleri]] olsun. $V_0 \subset V_1$ olduğundan $P_1 - P_0$, boyutu $p_1 - p_0$ olan $L = V_1 \cap V_0^{\perp}$ üzerine ortogonal izdüşümdür. Pisagor teoremi gereğince şu eşitlik geçerlidir:
$$ \operatorname{RSS}_0 = \lVert(I - P_0)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \lVert(I - P_1)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \operatorname{RSS}_1 . $$
$\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$ olsun. $\boldsymbol\mu \in V_0 \subset V_1$ olduğundan iki izdüşüm de $\boldsymbol\mu$'yü 0'a götürür. Bu yüzden $\operatorname{RSS}_0 - \operatorname{RSS}_1 = \sigma^2\lVert(P_1 - P_0)\mathbf{Z}\rVert^2$ ve $\operatorname{RSS}_1 = \sigma^2\lVert(I - P_1)\mathbf{Z}\rVert^2$ olur. $L$ ve $V_1^{\perp}$ uzayları ortogonaldir. @thm:sdist-projection-chi-squared gereğince iki uzunluk karesi bağımsızdır ve sırasıyla $\chi^2(p_1 - p_0)$ ve $\chi^2(N - p_1)$ dağılımına sahiptir. $F$ ise @def:sdist-f içindeki dağılıma sahiptir.
:::

::: lean prop:anova-nested-models
:::

Tek yönlü model için $V_1$, göstergelerin gerdiği uzaydır ve $V_0$, $\mathbf{1}$ doğrusudur; bu, $H_0$'ın modelidir. O zaman $\operatorname{RSS}_1 = \operatorname{SSW}$, $\operatorname{RSS}_0 = \operatorname{SST}$ olur ve istatistik, @thm:anova-f-null içindeki $F$'dir. $\frac{\operatorname{SSB}}{\operatorname{SST}}$ payı, @prop:ols-r2-decomposition içindeki $R^2$'dir: Canan'ın verisi için $\frac{85}{133} = 0.64$.

::: example ex:anova-minh-nested (Etkileşim bir model karşılaştırması olarak)
Minh'in $2 \times 3$ tasarımı için hücre ortalamaları modelinin altı gösterge sütunu vardır ve $\operatorname{RSS}_1 = 12$, serbestlik derecesi $12 - 6 = 6$'dır. $\mu + \alpha_i + \beta_j$ toplamsal modelinin tasarım matrisinin rankı $1 + 1 + 2 = 4$ ve $\operatorname{RSS}_0 = 26$'dır. O zaman şu bulunur:
$$ F = \frac{(26 - 12)/2}{12/6} = 3.5 , $$
bu, @ex:anova-minh içindeki etkileşim $F$'sidir. Go testleri her iki artık kareler toplamını bir regresyon uyumuyla karşılaştırarak kontrol eder.
:::

Bu karşılaştırma dengeli bir tasarım gerektirmez. Hücre büyüklükleri eşit değilse bir faktörün testi, onu içeren modeli onu içermeyen modelle karşılaştırır. Sonuç, iki modelde de bulunan diğer terimlere bağlı olabilir; @pit:anova-unbalanced bu konuda uyarır.

## Bölüm 12'ye köprü

Bu bölümdeki her test, normal hatalı iki iç içe doğrusal modeli karşılaştırır. Bölüm 12 bunu her $C\boldsymbol\beta = 0$ doğrusal hipotezi için ifade eder. Hipotez yanlış olduğunda $F$'nin dağılımını, yani merkezî olmayan bir $F$ dağılımını bulur ve bir kareler toplamını bağımsız parçalara ayıran Cochran teoremini ispatlar. O zaman @fig:anova-power içindeki güç eğrilerinin bir formülü olur.

::: check chk:anova-regression
1. Tek yönlü bir tasarımda $k = 5$ grup ve $N = 30$ birim vardır. $p_0$, $p_1$ ve $F$'nin serbestlik derecelerini verin.
2. Bir sabit terim ve $k - 1$ gösterge varken grup 2'nin katsayısı neyi kestirir?
3. İki iç içe model, $p_1 - p_0 = 2$ ve $N - p_1 = 20$ iken $\operatorname{RSS}_0 = 50$ ve $\operatorname{RSS}_1 = 40$ verir. $F$'yi bulun.
:::
