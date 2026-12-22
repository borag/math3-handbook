---
title: Aynı problem, çok kez daha hızlı
source: content/C3-numerical-linear-algebra/13-preconditioning/01-pcd-opening.md
source_hash: "0946137e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cit-opening içindeki model problemin $63 \times 63$ ızgaradaki hâlinde $n = 3969$ bilinmeyen vardır ve 5 noktalı $A$ matrisinin koşul sayısı $\kappa = 1659.4$'tür. @cor:cgm-kappa-bound gereğince CG adım sayısı $\sqrt{\kappa}$ gibi büyür ve @fig:pcd-opening içindeki resim, artığı $10^{8}$'de birine indirmek için 118 adım gerektiğini gösterir.

[[preconditioner|Ön koşullandırıcı]], iki özelliği olan simetrik pozitif tanımlı bir $M$ matrisidir (@def:itm-preconditioner, C1'den hatırlatılmıştır). $M z = r$ çözümü ucuzdur ve $M^{-1} A$, birim matrise $A$'dan daha yakındır. Ön koşullandırılmış CG (@prop:itm-pcg, hatırlatılmıştır) her adımda $M$ ile bir çözüm ister. Yakınsama hızını $\kappa(A)$ yerine $\kappa(M^{-1} A)$ belirler. Resimde $M$ için beş seçim denenir.

- $M = I$ sade CG'dir.
- $M = \operatorname{diag}(A)$ Jacobi ön koşullandırıcısıdır. Burada köşegen $4I$'dır, bu yüzden yaklaşık çözümler değişmez (@pit:itm-jacobi-constant).
- Eksik Cholesky ayrışımından gelen $M = L L^{\mathsf T}$, yani IC(0), çarpanında $A$'nın desenini korur ve bütün dolguyu atar (@sec:pcd-incomplete). 51 adım gerektirir.
- Değiştirilmiş biçim MIC, atılan dolguyu köşegene aktarır. 36 adım gerektirir.
- @eq:cit-omega-opt içindeki SOR en iyi değeri $\omega = 2/(1 + \sin \pi h) = 1.9065$ ile SSOR, $A$'nın üçgen kısımlarını kullanır (@sec:pcd-splitting). 34 adım gerektirir.

Son üçünün her biri adım başına iki üçgen çözüm ister. Bu, yaklaşık olarak $A$ ile bir çarpım kadar işe denktir. Yani bir adımın işi en çok iki katına çıkar, adım sayısı ise 2.3 ile 3.5 arasında bir çarpana bölünür.

Bu neden işe yarar? @fig:pcd-spectra, $15 \times 15$ ızgarada IC(0) için $A$'nın ve $M^{-1} A$'nın özdeğerlerini karşılaştırır. $A$'nın 225 özdeğeri 0.0769 ile 7.923 arasına yayılır, dolayısıyla $\kappa = 103.1$'dir. $M^{-1} A$'nın özdeğerleri $[0.1202, 1.1976]$ aralığındadır, dolayısıyla $\kappa = 9.96$'dır ve bunların 182'si 0.9'u aşar. @prop:cgm-cluster gereğince birkaç aykırı değerle birlikte bir küme, CG'ye çok az maliyet getirir.

::: figure fig:pcd-spectra {fig=c3-pcd-spectra width=0.85}
$15 \times 15$ ızgaranın 5 noktalı $A$ matrisinin (üstte) ve IC(0) çarpanı $M$ için $M^{-1} A$'nın (altta) özdeğerleri, logaritmik ölçekte. İlkler $[0.0769, 7.923]$ aralığındadır. İkinciler $[0.1202, 1.1976]$ aralığındadır ve 225 özdeğerin 218'i $(0.5, 1.5)$ aralığındadır.
:::

Bir ön koşullandırıcının simetrik olması gerekmez ve Krylov yönteminin CG olması gerekmez. @sec:pcd-forms kısmı $M$'yi sola, sağa ya da iki yana koyar ve her durumda GMRES'in neyi en küçük yaptığını gösterir. @sec:pcd-equivalence kısmı $\kappa(M^{-1} A)$'yı kuadratik formlar yoluyla sınırlar ve köşegen ölçeklemeyi ele alır. @sec:pcd-incomplete kısmı eksik ayrışımları kurar, @sec:pcd-splitting kısmı ise parçalanışlardan, polinomlardan ve en küçük karelerden ön koşullandırıcılar kurar. @sec:pcd-saddle kısmı eyer noktası sistemlerini ön koşullandırır, @sec:pcd-next kısmı da bunun ötesinde neler olduğunu özetler.

::: check chk:pcd-opening
1. Jacobi ön koşullandırıcısı model problemde CG'yi neden değiştirmez?
2. $\kappa = 103.1$ ve $\kappa = 9.96$ değerlerinden yola çıkarak @prop:cgm-steps, IC(0)'ın adım sayısını hangi çarpana böleceğini öngörür?
3. $M^{-1} A = I$ olmasına rağmen $M = A$ neden işe yaramaz bir ön koşullandırıcıdır?
:::
