---
title: Kayan noktalı aritmetikte CG
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/06-cgm-finite.md
source_hash: "edc4d84e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cgm-derivation kısmındaki çıkarım artıkların ortogonalliğini kullandı ve yuvarlama bu ortogonalliği bozar. Paige teoremine (@thm:arn-paige) göre, bir Ritz değeri yakınsar yakınsamaz Lanczos vektörleri ortogonalliğini kaybeder. @thm:cgm-lanczos-cg gereğince CG'nin artıkları Lanczos vektörleridir, bu yüzden CG de bu kaybı devralır.

## Gecikme

@fig:cgm-finite, 48. mertebeden köşegen bir matris üzerinde CG'yi çalıştırıyor. Matrisin özdeğerleri Strakoš özdeğerleridir: $\lambda_i = 0.1 + \tfrac{i - 1}{47} (100 - 0.1) \, 0.875^{48 - i}$. Bu özdeğerler 0.1 yakınında yığılır, 100 yakınında seyrekleşir. Kesin aritmetiği taklit eden, artıkların tam yeniden ortogonalleştirilmesiyle hata 47. adımda $10^{-8}$ düzeyine iner. Yeniden ortogonalleştirme olmadan CG 90 adım ister. $10^{-4}$ düzeyinde adım sayıları 40 ve 60'tır.

::: figure fig:cgm-finite {fig=c3-cgm-finite width=0.85}
48\. mertebeden Strakoš köşegen matrisinde çift duyarlıkta CG hatasının enerji normu, tam yeniden ortogonalleştirmeyle (kesikli çizgi) ve onsuz. $10^{-8}$ düzeyine varmak için gereken adımlar 47 ve 90'dır.
:::

Kayan noktalı aritmetikte CG yakınsar, ama daha geç yakınsar. Bir Ritz değeri büyük bir özdeğere her yakınsadığında, ortogonallik kaybı birkaç adım sonra ikinci bir kopyasının belirmesine yol açar. Bu durumda @eq:cgm-ritz-poly ile verilen $p_k$ polinomu, tek bir özdeğer için iki ya da daha fazla sıfır harcar. Başka yerlerde ihtiyaç duyduğu sıfırlar ise daha geç gelir.

## Greenbaum teoremi

A. Greenbaum, gecikmeyi niceliksel olarak açıklayan bir model buldu.

::: theorem thm:cgm-greenbaum (Greenbaum) {lean="none: a statement about rounding errors in floating point with intervals of unspecified width, and the book has no model of floating point in Lean"}
$A x = b$ sisteminde kayan noktalı aritmetikle CG'nin $k$ adımını çalıştırın. Genel olarak daha büyük mertebeden, simetrik ve pozitif tanımlı bir $\hat A$ matrisi vardır ve bu matrisin özdeğerleri $A$'nın özdeğerleri çevresindeki küçük aralıklarda yer alır. Ayrıca öyle bir $\hat b$ sağ tarafı vardır ki, $\hat A \hat x = \hat b$ sistemine uygulanan kesin CG, bu $k$ adım için hesaplanan artık normlarına yakın artık normları üretir. Aralıkların genişliği, birim yuvarlama $u$ ile birlikte 0'a gider.
:::

Bunu ispatlamıyoruz; @exr:cgm-greenbaum alıştırması [@greenbaum1989] kaynağının ispatının ana hatlarını verir. Deneylerde genişlik, $u \lVert A \rVert$'nın mütevazı bir katıdır. $A$'nın tek bir özdeğerine yakın çok sayıda $\hat A$ özdeğeri, sıkı bir küme gibi davranır. Sıkı bir küme, yalnızca hata @prop:cgm-cluster içindeki $C\delta$ ile karşılaştırıldığında büyük olduğu sürece tek bir özdeğer gibi davranır. Burada $C$ çok büyüktür, bu yüzden CG her kopyanın yakınına bir sıfır yerleştirir ve her kopya bir adıma mal olur. Gecikme budur. Model ayrıca, @eq:cgm-minmax içindeki min-max ile küçük aralıklar üzerinde elde edilen sınırların kayan noktalı aritmetikte de geçerli olduğunu, yalnızca noktaların yerine aralıkların geldiğini gösterir [@meurantstrakos2006].

@fig:cgm-greenbaum, Strakoš matrisi üzerinde 120 CG adımından @thm:cgm-lanczos-cg ile kurulan $J_{120}$ Lanczos matrisinin özdeğerlerine bakıyor. $A$'nın her özdeğerinin bunlar arasında $10^{-8}$ içinde en az bir kopyası vardır. En küçük 24 özdeğerin tam birer kopyası vardır ve kopya sayısı $\lambda_i$ ile birlikte artarak en büyük iki özdeğerde 7'ye ulaşır. $\lambda_{48} = 100$ özdeğerinin 7 kopyası ona $5 \cdot 10^{-13}$ içinde yakındır, bu da 50 birim $u \lVert A \rVert$'dan azdır. 120 özdeğerden yaklaşık on tanesi, her $\lambda_i$'ye $10^{-8}$'den daha uzaktadır; kesin sayı makinenin yuvarlamasına bağlıdır.

::: figure fig:cgm-greenbaum {fig=c3-cgm-greenbaum width=0.85}
Strakoš matrisinde CG'den elde edilen $J_{120}$'nin özdeğerleri. (a) Her $\lambda_i$'ye en çok $10^{-8}$ uzaklıktaki özdeğerlerin sayısı: $i \le 24$ için bir, $i = 47, 48$ için 7'ye çıkar. (b) $\lambda_{48} = 100$ özdeğerinin 7 kopyası, $10^{-13}$ birimiyle $\theta - 100$ farkları olarak.
:::

## Çalışma sırasında hatayı kestirmek

Artık normu ucuzdur, ama hatanın enerji normu değildir. Kısa bir özdeşlik bir kestirim verir.

::: theorem thm:cgm-error-estimate (Katsayılardan hata) {lean="none: the identity is about the coefficients and residuals of the CG recurrence, and the CG iteration is not modelled in Lean"}
Kesin aritmetikte, $k \ge 0$ ve $d \ge 1$ için şu eşitlik geçerlidir:
$$ \lVert e_k \rVert_A^{2} - \lVert e_{k + d} \rVert_A^{2} = \sum_{j = k}^{k + d - 1} \alpha_j \lVert r_j \rVert^{2} . $$ {#eq:cgm-estimate}
:::

::: proof
$e_j = e_{j + 1} + \alpha_j p_j$ eşitliğinden şunu elde ederiz:
$$ \lVert e_j \rVert_A^{2} = \lVert e_{j + 1} \rVert_A^{2} + 2 \alpha_j p_j^{\mathsf T} A e_{j + 1} + \alpha_j^{2} p_j^{\mathsf T} A p_j . $$
Burada $A e_{j + 1} = r_{j + 1}$ vektörü $p_j \in \mathcal{K}_{j + 1}$ vektörüne ortogonaldir ve $\alpha_j p_j^{\mathsf T} A p_j = \lVert r_j \rVert^{2}$ olur. Böylece $\lVert e_j \rVert_A^{2} - \lVert e_{j + 1} \rVert_A^{2} = \alpha_j \lVert r_j \rVert^{2}$ bulunur. $j$ üzerinden toplayın.
:::

$\lVert e_{k + d} \rVert_A$, $\lVert e_k \rVert_A$'dan çok küçük olduğunda toplam, $\lVert e_k \rVert_A^{2}$ için bir alt kestirimdir ve $d$ adım geç bilinir. Strakoš ve Tichý, özdeşliğin kayan noktalı aritmetikte küçük terimler farkıyla geçerli olduğunu gösterdi. Çünkü ispatın her adımı yalnızca ardışık vektörler arasındaki yerel ortogonalliği kullanır [@strakostichy2002].

::: algorithm alg:cgm-error-estimate (Gecikmesi $d$ olan hata kestirimi)
1. @alg:cgm-cg algoritmasını çalıştırın ve $\alpha_j$ ile $\lVert r_j \rVert^{2}$ değerlerini saklayın
2. $k + d$ adımından sonra: $\nu_k \leftarrow \bigl( \sum_{j = k}^{k + d - 1} \alpha_j \lVert r_j \rVert^{2} \bigr)^{1/2}$ olsun
3. $\nu_k \le \mathrm{tol} \cdot \nu_0$ olunca durun ve $x_{k + d}$ değerini döndürün
:::

```go file=examples/C3/cg/cg.go region=estimate
for k := 0; k+d <= len(alpha); k++ {
    s := 0.0
    for j := k; j < k+d; j++ {
        s += alpha[j] * rr[j]
    }
    est = append(est, math.Sqrt(s))
}
```

@fig:cgm-estimate, $d = 4$ ile bulunan kestirimi $m = 31$ olan model problemdeki gerçek hatayla karşılaştırıyor. Kestirim hiçbir zaman hatayı aşmaz ve hata $10^{-10}$'un üzerinde olduğu sürece oranları 0.59 ile 1 arasında kalır.

::: figure fig:cgm-estimate {fig=c3-cgm-estimate width=0.85}
$m = 31$ olan model problemde CG hatasının enerji normu (düz çizgi) ve $d = 4$ ile @eq:cgm-estimate kestirimi (kesikli çizgi), ikisi de $\lVert e_0 \rVert_A$'ya bölünmüş. Kestirim hatanın altında kalır ve hatanın en az 0.59 katıdır.
:::

Olağan kural, $\lVert r_k \rVert \le \mathrm{tol} \, \lVert b \rVert$ olunca durur. $\lVert e \rVert_A^{2} = r^{\mathsf T} A^{-1} r$ değeri $\lVert r \rVert^{2}/\lambda_n$ ile $\lVert r \rVert^{2}/\lambda_1$ arasında olduğundan şu eşitsizlik elde edilir:
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \sqrt{\kappa} \, \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} . $$ {#eq:cgm-stop}
Yani artık kuralı $\sqrt{\kappa}$'ya varan bir çarpanla gereğinden erken ya da gereğinden geç durabilir. C1 bunu @pit:itm-cg-stopping içinde tartıştı. @eq:cgm-estimate kestirimi, CG'nin en küçük yaptığı niceliği ölçer.

::: check chk:cgm-finite
1. Ortogonallik kaybı neden önce Strakoš matrisinin büyük özdeğerlerinde görülür?
2. @eq:cgm-estimate içindeki toplam neden $\lVert e_k \rVert_A^{2}$ için bir alt sınırdır?
3. $\lVert r \rVert^{2}/\lambda_n \le \lVert e \rVert_A^{2} \le \lVert r \rVert^{2}/\lambda_1$ eşitsizliklerini ispatlayın.
:::
