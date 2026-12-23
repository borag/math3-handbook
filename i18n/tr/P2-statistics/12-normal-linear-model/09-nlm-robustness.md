---
title: Varsayımlar sağlanmadığında
source: content/P2-statistics/12-normal-linear-model/09-nlm-robustness.md
source_hash: "7b274594"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal doğrusal model, hatalar hakkında üç varsayım yapar: ortalaması sıfırdır, kovaryansı $\sigma^2 I_n$'dir ve dağılımı normaldir. Gerçek hatalar nadiren tam olarak normaldir ve varyansları çoğu zaman eşit değildir. Bu kısım, bölümün sonuçlarını neye ihtiyaç duyduklarına göre sınıflandırır ve eşit olmayan varyanslar için bir çare verir.

## Normallik olmadan

Gauss ve Markov teoremi ile @thm:ols-moments içindeki momentler yalnızca ilk iki varsayıma ihtiyaç duyar. Bu yüzden normallik olmadan da $\hat{\boldsymbol{\beta}}$ yansızdır ve kovaryansı $\sigma^2(X^{\mathsf T}X)^{-1}$'dir. Yine en iyi doğrusal yansız kestiricidir ve $s^2$ yine yansızdır. Bozulan şey kesin dağılımdır: $\frac{\operatorname{RSS}}{\sigma^2}$ artık $\chi^2(n - p)$ değildir, $\hat{\boldsymbol{\beta}}$ artık normal değildir ve $F$ istatistiği artık $F(q, n - p)$ dağılımına sahip değildir.

Büyük örneklemlerde kesin dağılım bir limit olarak geri gelir. $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} = G X^{\mathsf T}\boldsymbol{\varepsilon}$ kestiricisi, bağımsız hataların ağırlıklı bir toplamıdır. Hiçbir ağırlık baskın olmadığında bir merkezî limit teoremi onu normale yaklaştırır. Ağırlıklar [[hat-value|şapka değerleri]] $h_{ii}$ ile ölçülür.

::: proposition prop:nlm-large-sample (Büyük örneklemlerde F testi) {lean="none: needs the central limit theorem for triangular arrays in several dimensions; Mathlib does not have it"}
Hatalar bağımsız ve aynı dağılımlı olsun, ortalamaları 0 ve varyansları sonlu bir $\sigma^2$ olsun. Tasarım $n$ ile öyle değişsin ki $p$ ve $C$ sabitken $n \to \infty$ için $\max_i h_{ii} \to 0$ olsun. O zaman $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ altında $qF$ istatistiği dağılımda $\chi^2(q)$'ye yakınsar ve $\alpha$ düzeyindeki $F$ testinin ret olasılığı $\alpha$'ya yakınsar.
:::

Önermeyi burada ispatlamıyoruz. İspat, $\mathbf{a}^{\mathsf T}X^{\mathsf T}\boldsymbol{\varepsilon}$ ağırlıklı toplamları için Lindeberg'in merkezî limit teoremini, $s^2$ için de büyük sayılar yasasını kullanır. İspatı P7 Matematiksel İstatistik verir. Şapka değerleri üzerindeki koşul gereklidir. Bir gözlemin şapka değeri 1'e yakın kalırsa, onun hatası kestirimde büyük bir ağırlık taşır. $n$ ne olursa olsun, kestirimin dağılımı o hatanın dağılımına yakın kalır.

$qF(q, m)$, $m \to \infty$ için $\chi^2(q)$'ye yakınsadığından, büyük örneklemlerde $F$ noktaları ile ki-kare noktaları birbirine uyar. $F$ testi normallik altında kesindir ve normallik olmadan da yaklaşık olarak doğrudur, bu yüzden her iki durumda da güvenli bir seçimdir.

## Eşit olmayan varyanslar

Şimdi hatalar bağımsız olsun, ortalamaları 0 olsun ve varyansları farklı olabilen $\sigma_1^2, \dots, \sigma_n^2$ olsun. Buna değişen varyans denir. $\sigma^2V = \operatorname{diag}(\sigma_i^2)$ alınarak @eq:nlm-ols-wrong-cov gereğince $\hat{\boldsymbol{\beta}}$'nın kovaryansı şudur:
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = G\Big(\sum_{i=1}^n \sigma_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G , \qquad G = (X^{\mathsf T}X)^{-1} . $$ {#eq:nlm-sandwich-true}
Klasik kestirim $s^2G$, bütün $\sigma_i^2$ değerlerinin eşit olduğunu varsayar ve fazla küçük ya da fazla büyük çıkabilir. Varyanslar bilinseydi @thm:nlm-aitken uygulanırdı. Bilinmediklerinde de @eq:nlm-sandwich-true ifadesini kestirebiliriz. Formülde $G$ matrisi bir orta kısmın iki yanında durur. Aşağıdaki kestiricinin adı buradan gelir.

::: proposition prop:nlm-sandwich (Sandviç kestiricisi)
Hatalar bağımsız olsun, ortalamaları 0 ve varyansları $\sigma_i^2$ olsun. $\mathbf{e} = (I - H)\mathbf{Y}$ artıklar olsun.

1. $E\,e_i^2 = (1 - h_{ii})^2\sigma_i^2 + \sum_{j \ne i} h_{ij}^2\sigma_j^2$. Bütün $\sigma_j^2 = \sigma^2$ ise bu, $(1 - h_{ii})\sigma^2$ olur.
2. @eq:nlm-sandwich-true için $\hat V = G\big(\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\big)G$ **sandviç kestiricisi** (sandwich estimator) şunu sağlar:
$$ E\hat V = G\Big(\sum_{i=1}^n E(e_i^2)\,\mathbf{x}_i\mathbf{x}_i^{\mathsf T}\Big)G . $$
:::

::: proof
1. $(I - H)X = 0$ olduğundan $\mathbf{e} = (I - H)\boldsymbol{\varepsilon}$ ve dolayısıyla $e_i = \sum_j(\delta_{ij} - h_{ij})\varepsilon_j$ olur. Burada $\delta_{ij}$, $i = j$ için 1, diğer durumlarda 0'dır. $\varepsilon_j$ bağımsızdır ve ortalamaları 0'dır, bu yüzden $E\,e_i^2 = \sum_j(\delta_{ij} - h_{ij})^2\sigma_j^2$ olur ve bu formülün kendisidir. Varyanslar eşitse bu, $\sigma^2(1 - 2h_{ii} + \sum_j h_{ij}^2) = \sigma^2(1 - h_{ii})$ olur, çünkü $\sum_j h_{ij}^2 = (H^2)_{ii} = h_{ii}$.
2. $\hat V$ matrisi, sabit matris katsayılarıyla $e_i^2$ sayılarına göre doğrusaldır. Her terimin beklenen değerini alın.
:::

::: lean prop:nlm-sandwich
:::

Bütün $h_{ij}$ küçük olduğunda $E\,e_i^2$, $\sigma_i^2$'ye yakındır ve $\hat V$ ortalamada gerçeğe yakındır. @prop:nlm-large-sample koşulları altında, varyanslar eşit olmasa da sınırlıysa, $\hat\beta_j \pm z_{\alpha/2}\sqrt{\hat V_{jj}}$ aralıklarının kapsaması, varyansların örüntüsü ne olursa olsun, büyük $n$ için $1 - \alpha$'ya yakındır. Halbert White 1980'de bu türden bir sonuç ispatladı ve bununla birlikte eşit olmayan varyanslar için bir test verdi [@white1980].

::: example ex:nlm-spring-sandwich (Yay için sandviç standart hataları)
Yay artıkları $\mathbf{e} = (-0.2, -0.1, 1.0, -0.9, 0.2)$ ve şapka değerleri $0.6, 0.3, 0.2, 0.3, 0.6$'dır. Orta matris $\sum_i e_i^2\mathbf{x}_i\mathbf{x}_i^{\mathsf T} = \begin{pmatrix} 1.9 & 6.5 \\ 6.5 & 23.04 \end{pmatrix}$ olur ve şu bulunur:
$$ \hat V = \begin{pmatrix} 0.0826 & -0.0302 \\ -0.0302 & 0.0114 \end{pmatrix} . $$
Sandviç standart hataları $0.287$ ve $0.107$'dir. Klasik olanlar ise $0.835$ ve $0.252$'dir. Burada çok daha küçüktürler, çünkü iki büyük artık ortaya yakın olan $x = 3$ ve $x = 4$ noktalarındadır ve orada eğimi az değiştirirler. İki uç noktanın şapka değeri $0.6$'dır ve artıkları ortalama $1 - h_{ii} = 0.4$ çarpanıyla küçültülür.
:::

@fig:nlm-sandwich hikâyenin iki yarısını da gösteriyor. Eşit olmayan varyanslar klasik aralığı her örneklem büyüklüğünde yanlış yapar ve daha fazla veri yardımcı olmaz. Sandviç aralığı büyük örneklemlerde doğrudur ama küçük örneklemlerde, yukarıdaki örnekte görüldüğü gibi, fazla kısadır.

::: figure fig:nlm-sandwich {fig=p2-nlm-sandwich width=1}
Eşit olmayan varyanslar altında eğim için nominal $\%95$'lik $t$ aralığının kapsaması, örneklem büyüklüğüne göre; her $n$ için 4000 simülasyondan (tohum 3). Tasarım $(0, 1)$ üzerinde $x_i = \frac{i - 0.5}{n}$, ortalama $1 + 2x$ ve sağ uçta en büyük olan hata standart sapması $0.1 + 2x^2$ ile kurulmuştur. Klasik aralık her $n$ için $\%89$ civarında kalır. Sandviç aralığı $n = 10$ için daha kötüdür ve $n$ büyüdükçe $\%95$'e yaklaşır.
:::

::: pitfall pit:nlm-sandwich-small-n (Sandviç standart hataları küçük örneklemlerde fazla küçüktür)
@prop:nlm-sandwich önermesinin madde 1'i gereğince şapka değeri büyük olan noktalardaki artıklar küçültülür, bu yüzden sandviç kestiricisi aşağı yönde yanlıdır. $n = 10$ ya da 20 iken yanlılık büyüktür ve aralıklar iddia ettiklerinden daha seyrek kapsar. Programlar, $e_i^2$'yi $1 - h_{ii}$'ye bölen ya da $\hat V$'yi $\frac{n}{n - p}$ ile çarpan düzeltmeler sunar. Küçük örneklemlerde bunlardan birini kullanın ve bir şapka değeri 1'e yakın olduğunda hiçbir sürüme güvenmeyin.
:::

::: check chk:nlm-robustness
1. Bu bölümün hangi sonuçları normal olmayan hatalar altında geçerlidir, hangileri değildir?
2. $n = 100$ satırlı bir tasarımda bir şapka değeri $0.9$'dur. @prop:nlm-large-sample $F$ testini korur mu?
3. @ex:nlm-spring-sandwich içinde, eşit varyanslar altında $E\,e_1^2$ değerini hesaplayın.
:::
