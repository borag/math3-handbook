---
title: "Yumuşak ve sert kümeler"
source: content/C5-data-analysis/08-mixture-models/05-gmm-hard.md
source_hash: "e9da810a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Lloyd algoritmasının EM'nin bir limiti olduğunu söyleyen, Bölüm 7'deki açıklamayı ispatlar ve penguenler üzerinde yumuşak ve sert kümeleri karşılaştırır.

## Bir limit olarak Lloyd algoritması

$\sigma > 0$'ı sabitleyin ve ağırlıkları eşit, $\pi_j = 1/k$, kovaryansları $\Sigma_j = \sigma^2 I$ olan karışımı alın; böylece yalnızca ortalamalar serbesttir. O zaman normal yoğunlukların sabiti ortaktır ve @eq:gmm-responsibility şu biçimi alır:
$$ \gamma_{ij} = \frac{\exp\big( -\lVert x_i - \mu_j \rVert^2 / (2\sigma^2) \big)}{\sum_{l=1}^{k} \exp\big( -\lVert x_i - \mu_l \rVert^2 / (2\sigma^2) \big)} . $$ {#eq:gmm-spherical}
Ortalamalar için M adımı, @eq:gmm-m-step içindeki orta parçadır. $M = (\mu_1, \dots, \mu_k)$ ortalamalarından EM'nin bir adımından sonraki ortalamaları $E_\sigma(M)$ ile gösterin. $M$ ortalamalarından Lloyd algoritmasının (@def:kmc-lloyd) bir turundan sonraki ortalamaları $L(M)$ ile gösterin: her noktayı $M$ içindeki en yakın merkezine atayın ve her merkezi kümesinin ortalamasına taşıyın.

::: theorem thm:gmm-hard-limit (Lloyd algoritması EM'nin limitidir) {lean="none: this library has only the limit of the responsibilities, not the limit of the run of EM"}
1. $x_i$'nin $M$ içinde tek bir en yakın merkezi $\mu_c$ olsun. O zaman $\sigma \to 0$ iken $\gamma_{ij} \to [j = c]$ olur.
2. $M^0$ bir başlangıç ve $M^{t+1} = L(M^t)$, Lloyd algoritmasının çalıştırması olsun. $t < T$ için her noktanın $M^t$ içinde tek bir en yakın merkezi olduğunu ve hiçbir kümenin boş olmadığını varsayalım. $M_\sigma^0 = M^0$ ve $M_\sigma^{t+1} = E_\sigma(M_\sigma^t)$ olsun. O zaman her $t \le T$ için, $\sigma \to 0$ iken $M_\sigma^t \to M^t$ olur.
:::

::: proof
$d_{il} = \lVert x_i - \mu_l \rVert^2$ yazın. @eq:gmm-spherical içindeki payı ve paydayı $\exp(-d_{ic}/(2\sigma^2))$'ye bölün:
$$ \gamma_{ij} = \frac{\exp\big( -(d_{ij} - d_{ic}) / (2\sigma^2) \big)}{1 + \sum_{l \ne c} \exp\big( -(d_{il} - d_{ic}) / (2\sigma^2) \big)} . $$
$l \ne c$ için $d_{il} - d_{ic}$ farkı pozitiftir, dolayısıyla terimi 0'a yakınsar. Bu, madde 1'i verir.

Madde 2 için biraz daha fazlasını ispatlarız: $\sigma \to 0$ iken $M_\sigma \to M$ oluyorsa, noktaların $M$ içinde tek birer en yakın merkezi varsa ve boş küme yoksa $E_\sigma(M_\sigma) \to L(M)$ olur. $\delta > 0$, $M$ için hesaplanan $d_{il} - d_{ic}$ farklarının bütün $i$'ler ve bütün $l \ne c$'ler üzerinden en küçüğü olsun. Farklar merkezlere göre süreklidir, dolayısıyla küçük $\sigma$ için $M_\sigma$'daki farklar en az $\delta / 2$'dir ve en yakın merkezler aynıdır. O zaman $l \ne c$ olan her terim en çok $\exp(-\delta / (4\sigma^2))$'dir, dolayısıyla $M_\sigma$ için sorumluluklar, $M$'nin $C_j$ kümelerinin göstergelerine yakınsar. Demek ki $N_j \to \lvert C_j \rvert > 0$ ve $\sum_i \gamma_{ij} x_i \to \sum_{i \in C_j} x_i$ olur. Oran, $C_j$'nin ortalamasına yakınsar; bu, $L(M)$'nin $j$. merkezidir. Madde 2, $t$ üzerinden tümevarımla çıkar.
:::

Varsayımlar önemlidir. Bir eşitlik varsa ve $M$ sabitse madde 1'deki limit, noktayı en yakın merkezler arasında böler. Madde 2'de bir eşitlik, limiti eşitlik bozma kuralıyla çalışan Lloyd algoritmasından farklı yapabilir. @fig:gmm-hard, limiti simüle veri üzerinde, bütün $\sigma$'lar için aynı başlangıçtan gösterir.

::: figure fig:gmm-hard {fig=c5-gmm-hard width=0.95}
Simüle veri: $\mathcal{N}((0, 0), I)$'dan 60 ve $\mathcal{N}((3, 0), I)$'dan 60 nokta, tohum 20261222. $\pi_j = \frac12$ ve $\Sigma_j = \sigma^2 I$ ile, ortalama olarak ilk iki noktadan başlayan EM; $\sigma = 2$, $0.5$ ve $0.1$ için. Her çalıştırma hiçbir sert etiket değişmediğinde durur ve her nokta sorumluluğuna göre tonlanmıştır. $\sigma = 2$ için 120 noktanın hepsinin sorumlulukları 0.1 ile 0.9 arasındadır, $\sigma = 0.5$ için böyle 7 nokta vardır, $\sigma = 0.1$ için hiç yoktur.
:::

$\sigma = 0.1$ için son kümeler, aynı başlangıçtan çalışan ve 6 adımdan sonra duran Lloyd algoritmasınınkilerdir.

Demek ki k-ortalamalar, sorumlulukları 0'a ya da 1'e yuvarlanmış, büyüklükleri ve ağırlıkları eşit yuvarlak bileşenler için EM'dir. Tam Gauss karışımı ilk iki varsayımı bırakır.

## Penguenlerin yumuşak kümeleri

342 penguenin dört [[standardized-data|standartlaştırılmış]] ölçümüne $k = 3$ tam Gauss bileşenini, 20 çalıştırmanın en iyisi olarak uydururuz. Tablo sert kümeleri türlerle karşılaştırır.

| küme | ağırlık | Adelie | Chinstrap | Gentoo |
| --- | --- | --- | --- | --- |
| 1 | 0.4457 | 149 | 3 | 0 |
| 2 | 0.1946 | 2 | 65 | 0 |
| 3 | 0.3596 | 0 | 0 | 123 |

Karışım 5 kuşu yanlış yerleştirir (@fig:gmm-penguins) ve türlerle düzeltilmiş Rand indeksi 0.960'tır (@def:kmc-ari). Aynı veri üzerinde k-ortalamalar 29 kuşu yanlış yerleştirir, indeksi 0.793'tür. Bir türün içinde gaga uzunluğu ile yüzgeç uzunluğu birlikte büyür, dolayısıyla kümeler eğik elipsoitlerdir ve k-ortalamalar onları düz duvarlarla keser.

::: figure fig:gmm-penguins {fig=c5-gmm-penguins width=0.95}
Gaga uzunluğu ve gaga derinliğiyle, mm cinsinden, 342 penguen; kümeler, dört standartlaştırılmış ölçüme uydurulan $k = 3$ bileşenli Gauss karışımınınkilerdir. Her kuşun işareti, Bölüm 7'deki gibi, kümesinin eşleştiği türün işaretidir. Bir halka, kümesi türüyle eşleşmeyen 5 kuşu; bir kare, en büyük sorumluluğu 0.9'un altında olan 8 kuşu gösterir. Kesikli elipsler, iki gaga ölçümü için uydurulan dağılımların, mm cinsinden, Mahalanobis uzaklığı 2'deki elipsleridir.
:::

Sorumluluklar kuşkuyu da ölçer: @fig:gmm-penguins içindeki resimde belirsiz 8 kuşun hepsi Adelie ve Chinstrap kümelerinin arasındadır.

::: check chk:gmm-hard
1. $k = 2$ ile @eq:gmm-spherical içinde bir noktanın $\mu_1$'e uzaklığının karesi 1, $\mu_2$'ye uzaklığının karesi 3'tür. $\sigma = 1$ için $\gamma_{i1}$ nedir?
2. Bir nokta iki merkeze aynı uzaklıkta olduğunda @thm:gmm-hard-limit teoreminin hangi varsayımı bozulur?
3. k-ortalamalar neden tek bir kuş için kuşkunun bir ölçüsünü veremez?
:::
