---
title: Sınırın ötesi
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/05-cgm-superlinear.md
source_hash: "c3c52fa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:cgm-bound sınırı spektrumun yalnızca uçlarını görür. CG ise spektrumun tamamını @eq:cgm-minmax üzerinden görür. @eq:cgm-minmax içindeki başka polinomlar, özdeğerler $[\lambda_1, \lambda_n]$ aralığına eşit dağılmadığında daha iyi sınırlar verir.

## Aykırı değerler

Büyük bir aykırı değer en çok bir adıma mal olur. C1 (@exr:itm-cg-cluster) bu sayımla tanışmıştı. Burada onu ispatlıyoruz.

::: theorem thm:cgm-outlier (Tek bir büyük aykırı değer) {lean="none: the bound needs the optimality of CG over polynomials in the A-norm, and the CG iteration is not modelled in Lean"}
$A$'nın özdeğerleri $\lambda_n$ ve $[a, b]$ aralığındaki diğerleri olsun, $0 < a < b < \lambda_n$. O zaman $k \ge 1$ için şu eşitsizlik sağlanır:
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \frac{1}{T_{k - 1}\bigl( (b + a)/(b - a) \bigr)} \le 2 \sigma_{b/a}^{k - 1} , $$
burada $\sigma_{b/a}$, @eq:cgm-sigma içindeki $\sigma$'nın $\kappa = b/a$ için aldığı değerdir.
:::

::: proof
$q(x) = (1 - x/\lambda_n) \, p^{*}_{k - 1}(x)$ alın. Burada $p^{*}_{k - 1}$, $[a, b]$ için @eq:cgm-pstar ile verilen polinomdur. O zaman $q \in \mathcal{P}_k^0$ ve $q(\lambda_n) = 0$ olur. $a \le x \le b$ için $0 < 1 - x/\lambda_n < 1$ olduğundan $\lvert q(x) \rvert \le 1/T_{k - 1}(\gamma)$ bulunur. @eq:cgm-minmax ile @eq:cgm-minmax-value eşitliklerini uygulayın.
:::

Yani tek bir büyük aykırı değer, ne kadar büyük olursa olsun, en çok bir adıma mal olur. Küçük bir aykırı değer farklıdır. $q(x) = (1 - x/\lambda_1) p^{*}_{k - 1}(x)$ alınır ve diğer özdeğerler $[a, b]$ içindeyse, $\lvert 1 - x/\lambda_1 \rvert$ çarpanı $[a, b]$ üzerinde $(b - \lambda_1)/\lambda_1$ kadar büyük olur. Sınır bu çarpanla çarpılır.

@fig:cgm-outliers ikisini de gösteriyor. $[1, 10]$ aralığında eşit aralıklı 100 özdeğer için CG, $10^{-8}$ düzeyine 29 adımda ulaşır. En büyük özdeğer 1000 ile değiştirildiğinde adım sayısı yine 29 olur ve eğri @thm:cgm-outlier sınırının altında kalır. En küçük özdeğer 0.01 ile değiştirildiğinde $999$ çarpanı ortaya çıkar. Bu çarpan sınıra yaklaşık 11 adım ekler ve CG 35 adım atar.

::: figure fig:cgm-outliers {fig=c3-cgm-outliers width=0.85}
Mertebesi 100 olan dört köşegen matris üzerinde tam yeniden ortogonalleştirmeli CG. Özdeğerler $[1, 10]$ aralığında eşit aralıklıdır; aynısında en büyük özdeğer 1000 ile ya da en küçüğü 0.01 ile değiştirilmiştir; dördüncü durumda özdeğerler 1, 2, 5 ve 10 çevresinde $\%2$ genişliğinde dört kümedir. $10^{-8}$ düzeyine adım sayıları 29, 29, 35 ve 16'dır. Kesikli çizgi, $\kappa = 10$ için @eq:cgm-bound sınırıdır.
:::

## Kümeler

::: proposition prop:cgm-cluster (Kümelenmiş özdeğerler) {lean="none: the bound needs the optimality of CG over polynomials in the A-norm, and the CG iteration is not modelled in Lean"}
$A$'nın her özdeğeri, $c_1, \dots, c_m > 0$ merkezlerinden biri için $\lvert \lambda - c_i \rvert \le \delta c_i$ koşulunu sağlasın, $0 < \delta < 1$. $C$, $c_i$ yakınındaki bütün $\lambda$ özdeğerleri ve bütün $i$ üzerinde $\prod_{j \ne i} \lvert 1 - \lambda / c_j \rvert$ değerlerinin en büyüğü olsun. O zaman $\lVert e_m \rVert_A \le C \delta \lVert e_0 \rVert_A$ olur.
:::

::: proof
$q(\lambda) = \prod_{i = 1}^{m} (1 - \lambda / c_i) \in \mathcal{P}_m^0$ alın. $c_i$ yakınındaki bir özdeğerde $i$ numaralı çarpan en çok $\delta$ büyüklüğündedir, diğerleri ise en çok $C$ verir. @eq:cgm-minmax eşitsizliğini uygulayın.
:::

Her sıkı küme neredeyse tek bir özdeğer gibi davranır. Bu yüzden $m$ küme, hatanın her $C\delta$ katına inmesi için yaklaşık $m$ adıma mal olur. @fig:cgm-outliers içinde dört küme 16 adım ister. Yaklaşık aynı $\kappa$ değerine sahip tek bir aralık ise 29 adım ister.

## Süperlineer yakınsama

@fig:cgm-opening içindeki model problemin aykırı değeri yoktur, yine de CG hızlanır. Nedeni @eq:cgm-ritz-poly eşitliğidir. Uçlardaki Ritz değerleri önce yakınsar (@thm:arn-kaniel-paige, alt uçta $-A$'ya uygulanır). Bir Ritz değeri $\theta$, $\lambda_1$'e yaklaştığında $p_k$'nin $1 - \lambda/\theta$ çarpanı $\lambda_1$'i @eq:cgm-weighted içinden neredeyse tamamen çıkarır. Bu andan sonra CG, en küçük özdeğer $\lambda_2$ imiş gibi davranır.

A. van der Sluis ve H. A. van der Vorst bunu kesin hâle getirdi [@vandersluisvandervorst1986]. Sonuçları sözle şöyle başlar: en küçük Ritz değerinin $\lambda_1$'e yakın olduğu bir $k$ adımı alın. Bu adımdan sonra hata yaklaşık olarak en az, $\lambda_1$'i içermeyen bir matris için $e_k$'den başlatılan CG'nin hatası kadar hızlı azalır. İkisi arasındaki çarpan, Ritz değeri $\lambda_1$'e yaklaştıkça 1'e gider. Aynı sonuç her iki uçtaki birkaç özdeğer için de geçerlidir. Böylece etkin koşul sayısı $\lambda_n / \lambda_{j + 1}$ adım adım düştükçe hız artar.

@fig:cgm-superlinear bunu gösteriyor. Matrisin özdeğerleri 1, 2 ve 4'tür, $[10, 1000]$ aralığında da 397 özdeğeri daha vardır, yani $\kappa = 1000$. 50. adıma kadar hata, $\kappa = 1000$ için $\sigma = 0.9387$ hızına yakın bir hızla düşer. 68. adımda en küçük üç Ritz değeri 1, 2 ve 4'ün $\%1$'i içindedir. 70. adımdan 110. adıma kadar hata, $[10, 1000]$ aralığına ait olan ve $\kappa = 100$ için geçerli $0.8182$ hızından daha hızlı düşer. CG $10^{-10}$ düzeyine 133. adımda ulaşır, sınır ise 375 adım ister.

::: figure fig:cgm-superlinear {fig=c3-cgm-superlinear width=0.85}
Özdeğerleri 1, 2, 4 ve $[10, 1000]$ aralığındaki 397 nokta olan bir köşegen matris üzerinde CG. $k = 68$ işareti, en küçük üç Ritz değerinin 1, 2 ve 4'ün $\%1$'i içine girdiği adımdır. Kesikli çizgilerin eğimleri, $\kappa = 1000$ ve $\kappa = 100$ için $\sigma$ değerlerine aittir.
:::

::: check chk:cgm-superlinear
1. Büyük bir aykırı değer neden birden çok değil de bir adıma mal olur?
2. Diğer özdeğerler $[1, 10]$ içindeyken küçük bir aykırı değer $\lambda_1 = 0.1$ için çarpanı bulun.
3. Model problemin hızlanmasını neden en büyük değil, en küçük özdeğerler belirler?
:::
