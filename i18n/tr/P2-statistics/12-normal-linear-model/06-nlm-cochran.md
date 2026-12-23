---
title: Cochran teoremi
source: content/P2-statistics/12-normal-linear-model/06-nlm-cochran.md
source_hash: "577adc0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Standart normal bir vektörün toplam kareler toplamı $\lVert\mathbf{Z}\rVert^2 = \mathbf{Z}^{\mathsf T}I\mathbf{Z}$ çoğu zaman birkaç parçaya ayrılır. Her parça, verideki bir değişim kaynağına karşılık gelir. **Cochran teoremi** (Cochran's theorem) saymaya dayanan bir test verir: parçaların rankları toplamı $n$ ise parçalar bağımsızdır ve ki-karedir. Hiçbir matris çarpımını kontrol etmek gerekmez.

## Teorem

::: theorem thm:nlm-cochran (Cochran teoremi)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör olsun. $A_1, \dots, A_k$ de şu koşulları sağlayan simetrik $n \times n$ matrisler olsun:
$$ A_1 + A_2 + \dots + A_k = I_n , \qquad r_i = \operatorname{rank} A_i . $$
$r_1 + r_2 + \dots + r_k = n$ ise şunlar doğrudur:

1. her $A_i$ için $A_i^2 = A_i$ olur ve $i \ne j$ için $A_iA_j = 0$ olur;
2. $Q_i = \mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$ formları bağımsızdır ve $Q_i \sim \chi^2(r_i)$ olur.

Tersine, her $A_i$ için $A_i^2 = A_i$ ise $r_1 + \dots + r_k = n$ olur.
:::

::: proof
$L_i$, $A_i$ matrisinin sütun uzayı olsun. Bu, $r_i$ boyutlu bir alt uzaydır. Her $\mathbf{x} \in \mathbb{R}^n$ için şu eşitlik geçerlidir:
$$ \mathbf{x} = I_n\mathbf{x} = A_1\mathbf{x} + \dots + A_k\mathbf{x} , \qquad A_i\mathbf{x} \in L_i , $$ {#eq:nlm-cochran-split}
Dolayısıyla $\mathbb{R}^n = L_1 + \dots + L_k$ elde ederiz. Boyutların toplamı $n = \dim\mathbb{R}^n$ eder. Bu yüzden toplam, @thm:inv-direct-sum-many gereğince direkttir: her vektörün, $\mathbf{x}_i \in L_i$ olmak üzere, $\mathbf{x} = \mathbf{x}_1 + \dots + \mathbf{x}_k$ biçiminde tek bir ayrışımı vardır.

$j$ ve $\mathbf{x} \in L_j$ vektörünü sabitleyin. $\mathbf{x}$'in bir ayrışımında $\mathbf{x}$ $j$. yerdedir ve başka yerlerde $\mathbf{0}$ vardır. Başka bir ayrışım @eq:nlm-cochran-split ile verilir. Teklik gereğince $A_j\mathbf{x} = \mathbf{x}$ olur ve $i \ne j$ için $A_i\mathbf{x} = \mathbf{0}$ olur. Şimdi $\mathbf{y}$ herhangi bir vektör olsun ve bunu $\mathbf{x} = A_j\mathbf{y} \in L_j$ için uygulayın: $A_jA_j\mathbf{y} = A_j\mathbf{y}$ ve $A_iA_j\mathbf{y} = \mathbf{0}$ buluruz. Bu her $\mathbf{y}$ için geçerlidir ve madde 1'i ispatlar.

Madde 1'e göre her $A_i$, $A_i^2 = A_i$ olan simetrik bir matristir. Bu yüzden @thm:nlm-idempotent-chi-squared gereğince $Q_i \sim \chi^2(r_i)$ olur. $A_i$ aynı zamanda $L_i$ üzerine izdüşüm matrisidir (@prop:orth-projection-matrix). $A_iA_j = 0$ koşulu da, @prop:nlm-craig ispatındaki gibi, $L_j$'yi $L_i$'ye ortogonal yapar. Bu durumda $A_1\mathbf{Z}, \dots, A_k\mathbf{Z}$ vektörleri @cor:sdist-independent-projections gereğince bağımsızdır. Uzunlukların kareleri $Q_i = \lVert A_i\mathbf{Z}\rVert^2$ de bağımsızdır. Bu, madde 2'yi ispatlar.

Karşıtı için: bir izdüşüm matrisinin rankı, onun [[trace|izine]] eşittir (@thm:sdist-projection-chi-squared). Böylece $\sum_i r_i = \sum_i \operatorname{tr}A_i = \operatorname{tr}I_n = n$ olur.
:::

::: lean thm:nlm-cochran
:::

İspat, son adıma kadar yalnızca doğrusal cebir kullanır. Rankların toplanabilirliği, parçaları karşılıklı ortogonal alt uzaylara zorlar. Sonra normal dağılım, ortogonal parçaları bağımsız yapar. @fig:nlm-cochran içinde bu ayrışım çizilmiştir.

::: figure fig:nlm-cochran {fig=p2-nlm-cochran width=1}
4'erli $k = 3$ gruplu tek yönlü bir düzen için Cochran ayrışımı. Burada $n = 12$ olur. $\mathbb{R}^{12}$ uzayı; $\mathbf{1}$ doğrusunun (boyut 1), $\mathbf{1}$'e ortogonal grup etkileri uzayının (boyut 2) ve grup içi sapmalar uzayının (boyut 9) ortogonal direkt toplamıdır. Veri vektörünün uzunluğunun karesi de aynı biçimde üç bağımsız kareler toplamına ayrışır.
:::

## Ranklar üzerindeki koşul

$\sum_i r_i = n$ koşulu atılamaz. $k = 2$ ve $A_1 = A_2 = \frac12 I_n$ alın. İki matrisin toplamı $I_n$ eder ama her birinin rankı $n$'dir, yani ranklar toplamı $2n$ olur. $Q_1 = Q_2 = \frac12\lVert\mathbf{Z}\rVert^2$ formları eşittir. Bu yüzden bağımsız değildirler ve $\frac12\chi^2(n)$ bir ki-kare dağılımı değildir.

Toplamı $I_n$ olan simetrik matrislerin rankları toplamı her zaman en az $n$ eder, çünkü sütun uzayları $\mathbb{R}^n$'yi germelidir. Teorem şunu söyler: mümkün olan en küçük toplam, mümkün olan en iyi yapıyı zorunlu kılar.

## Merkezî olmayan biçim

Çoğu uygulamada veri, standart normal bir vektör değil, $\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I_n)$ biçimindedir. $\mathbf{Y} = \boldsymbol{\mu} + \sigma\mathbf{Z}$ yazın. @thm:nlm-cochran koşulları altında $A_i\mathbf{Y} = A_i\boldsymbol{\mu} + \sigma A_i\mathbf{Z}$ vektörleri yine bağımsızdır, çünkü bağımsız $A_i\mathbf{Z}$ vektörlerinin fonksiyonlarıdır. @prop:nlm-noncentral-mean önermesinin madde 4'ü gereğince şunlar bulunur:
$$ \frac{\mathbf{Y}^{\mathsf T}A_i\mathbf{Y}}{\sigma^2} \sim \chi^2\Big(r_i, \frac{\boldsymbol{\mu}^{\mathsf T}A_i\boldsymbol{\mu}}{\sigma^2}\Big) , \qquad i = 1, \dots, k , $$ {#eq:nlm-cochran-noncentral}
Bu formlar bağımsızdır. Bir parça ancak ve ancak $A_i\boldsymbol{\mu} = \mathbf{0}$ ise, yani ortalamanın $L_i$ içinde bir bileşeni yoksa merkezîdir.

## İki ayrışım

Sütun uzayları $L_0 \subset L$ olan ve boyutları $p_0 < p$ olan iki iç içe doğrusal model için $P_0$ ve $H$ şapka matrisleri olsun. O zaman şu eşitlik geçerlidir:
$$ I_n = P_0 + (H - P_0) + (I_n - H) , $$ {#eq:nlm-three-pieces}
Ranklar $p_0$, $p - p_0$ ve $n - p$'dir ve toplamları $n$ eder. Ortadaki matris, $L$'nin $L_0$'a ortogonal kısmı üzerine izdüşüm yapar. $\mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y} = \lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$ de @fig:nlm-opening içindeki üçgenin bir dik kenarıdır. @sec:nlm-f-test, $F$ testini bu ayrışımdan kurar.

::: example ex:nlm-one-way-cochran (Tek yönlü düzen)
Her birinde $n_i$ gözlem olan $k$ grup alın. $n = \sum_i n_i$ olsun ve $Y_{ij} = \mu_i + \varepsilon_{ij}$ olsun. Hatalar bağımsız $\mathcal{N}(0, \sigma^2)$ olsun. $L_0$, $\mathbf{1}$ doğrusu; $L$ ise $k$ grup gösterge vektörünün gerdiği uzay olsun. O zaman @eq:nlm-three-pieces şu ayrışımdır:
$$ \sum_{i,j} Y_{ij}^2 = n\bar{Y}^2 + \sum_i n_i(\bar{Y}_i - \bar{Y})^2 + \sum_{i,j}(Y_{ij} - \bar{Y}_i)^2 , $$
Ranklar $1$, $k - 1$ ve $n - k$'dir. Son parça her zaman merkezîdir: $\frac{1}{\sigma^2}\sum_{i,j}(Y_{ij} - \bar Y_i)^2 \sim \chi^2(n - k)$. Ortadaki parça, bütün $\mu_i$ eşit olduğunda merkezîdir. Aksi halde @eq:nlm-cochran-noncentral gereğince merkezî olmama parametresi $\frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$ olur. Burada $\bar\mu = \frac1n\sum_i n_i\mu_i$ alınır. Her biri kendi rankına bölünmüş iki parçanın oranı, [[one-way-anova|tek yönlü varyans analizinin]] $F$ istatistiğidir. Son iki parçanın ayrışımı @thm:anova-decomposition teoremidir. Bölüm 11 bunların dağılımlarını doğrudan ispatlamıştı (@thm:anova-f-null).
:::

William Cochran teoremi 1934'te yayımladı. Makale, normal değişkenlerin kuadratik formlarının dağılımlarını ve bunların kovaryans analizine uygulamalarını ele alıyordu [@cochran1934]. Fisher, 1925 tarihli kitabında iki bölüm ayırdığı varyans analizinde bu tür ayrışımları kullanmıştı [@fisher1925]. Cochran, bunların neden işe yaradığının genel gerekçesini verdi.

::: check chk:nlm-cochran
1. $\mathbb{R}^{20}$ uzayının rankları 1, 4 ve 15 olan üç simetrik parçaya bir ayrışımı vardır. Standart normal bir $\mathbf{Z}$ altında üç formun dağılımları nelerdir?
2. Rankları 2, 2 ve 2 olan üç simetrik matrisin toplamı $I_5$ olabilir mi? Teoremin sonucunu sağlayabilirler mi?
3. @ex:nlm-one-way-cochran içinde 6'şarlı $k = 4$ grup için üç rankı verin.
:::
