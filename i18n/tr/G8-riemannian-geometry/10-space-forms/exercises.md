---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/10-space-forms/exercises.md
source_hash: "293cbea2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:scc-volume {level=1}
$K = 1$ ile $L(p, q)$ ve $\mathbb{R}P^3$'ün hacimlerini bulun. Metrik, $\theta \le \pi$ dönmesinin $1$'e uzaklığı $\theta$ olacak biçimde ölçeklenirse $SO(3)$'ün hacmi ne olur? O zaman $K$ nedir?
:::

::: exercise exr:scc-area {level=1}
1. $K = -1$ ile ve $K = k < 0$ ile, cinsi $g \ge 2$ olan kapalı yönlendirilmiş bir yüzeyin alanını bulun.
2. $K = -1$ olan kapalı bir hiperbolik yüzey, bütün açıları $\frac{\pi}{7}$ olan $N$ üçgene kesiliyor. Cins $3$ için $N$'yi bulun.
:::

::: exercise exr:scc-seven {level=1}
$L(7, 1), \dots, L(7, 6)$ mercek uzaylarından hangileri izometriktir? Kaç farklı uzay vardır?
:::

::: exercise exr:scc-spherical-triangle {level=1}
1. @eq:scc-angle-law ile $S^2$'deki bir üçgenin açı toplamının $\pi$'den büyük olduğunu gösterin.
2. $S^2$'deki bir üçgenin üç açısı $120°$'dir. Alanını ve kenarını bulun. Böyle kaç üçgen küreyi doldurur?
:::

::: exercise exr:scc-hyperboloid {level=2}
@eq:scc-side-law eşitliğini $k = -1$ için hiperboloit modeliyle ispatlayın.
:::

::: exercise exr:scc-orientable {level=2}
Boyutu tek sayı olan her küresel uzay formunun yönlendirilebilir olduğunu gösterin.
:::

::: exercise exr:scc-rpn {level=2}
$n \ge 2$ için $\mathbb{R}P^n$'nin izometri grubunun $O(n+1)/\{1, -1\}$ olduğunu ve çift sayı olan $n$ için bunun $SO(n+1)$'e izomorf olduğunu gösterin.
:::

::: exercise exr:scc-even-order {level=2}
Sonlu bir $G$ grubu, @prop:lef-free-action içindeki gibi, bir $X$ uzayı üzerinde serbest ve sürekli etki etsin.

1. $|G|$'nin $\chi(X)$'i böldüğünü gösterin. $G$'nin her temsili için $\frac{1}{|G|}\sum_{g \in G} \operatorname{tr}(g)$'nin sabit vektörler uzayının boyutu olduğunu kullanın.
2. Çift sayı olan $n$ ile $S^n$ için ve $S^n \times S^n$ için buradan ne çıkar? @thm:scc-even teoreminin hangi kısmı çıkmaz?
3. $S^2 \times S^2$ üzerinde serbest olarak ve izometrilerle etki eden, mertebesi $4$ olan bir grup bulun.
:::

::: exercise exr:scc-klein-group {level=2}
$\Gamma = \langle \alpha, \beta \rangle$, @eq:scc-klein içindeki $K_{a,b}$'nin grubu olsun.

1. $\alpha\beta\alpha^{-1} = \beta^{-1}$ olduğunu ve her elemanın tam olarak bir $l$, $m$ tam sayı çifti için $\beta^l\alpha^m$ olduğunu gösterin.
2. $\langle \alpha^2, \beta \rangle \cong \mathbb{Z}^2$'nin indeksinin $2$ olduğunu gösterin.
3. $\mathbb{R}^2/\langle \alpha, \beta^2 \rangle$ hangi yüzeydir? Klein şişesi kendisini iki yapraklı olarak örter mi?
:::

::: exercise exr:scc-quaternion {level=3}
$Q_8$, $S^3$ üzerinde soldan çarpmayla etki etsin ve $M = S^3/Q_8$ olsun.

1. $\mathrm{vol}(M)$'yi ve $H_1(M)$'yi bulun ve $M$'nin izometrilerinin geçişli etki ettiğini gösterin.
2. $M$'nin izometri grubunun $S_3 \times SO(3)$'e izomorf olduğunu gösterin. $O(4)$'ün her elemanının, $p$, $q$ birim kuaterniyonlarıyla, $x \mapsto pxq^{-1}$ ya da $x \mapsto p\bar{x}q^{-1}$ olduğunu kullanabilirsiniz.
:::

::: exercise exr:scc-noncompact {level=3}
$M$, kompakt olmayan, tam ve bağlantılı bir düz yüzey olsun. $M$'nin düzlem, bir $\mathbb{R}^2/\langle (x, y) \mapsto (x + c, y) \rangle$ silindiri ya da bir $\mathbb{R}^2/\langle (x, y) \mapsto (x + c, -y) \rangle$ Möbius şeridi olduğunu gösterin. $M$'nin bir noktasının ya da bir kapalı jeodeziğinin $M$'nin bir deformasyon retraktı olduğunu gösterin.
:::

::: exercise exr:scc-hw-homology {level=3}
Hantzsche-Wendt manifoldunun $H_1$'inin $(\mathbb{Z}/4)^2$ olduğunu gösterin.
:::

::: exercise exr:scc-opposite {level=3}
$N$ kenarlı düzgün bir çokgenin karşılıklı kenarlarını, @thm:scc-gluing teoreminin koşulunun geçerli olduğu bir geometride, ötelemelerle yapıştırın.

1. $g \ge 2$ ile $N = 4g$ olsun. Bütün köşelerin aynı sınıfta olduğunu gösterin. Açıyı, çevrel yarıçapı ve cinsi bulun.
2. $g \ge 1$ ile $N = 4g + 2$ olsun. İki köşe sınıfı olduğunu gösterin. Açıyı ve cinsi bulun. $g = 1$ için ne olur?
:::

::: exercise exr:scc-seifert-weber {level=3}
Bir onikiyüzlünün yüzlerini numaralayın: $0$ üst yüzdür, $1, \dots, 5$ sırasıyla onun komşularıdır ve $f'$, $f$'nin karşıtıdır. $f'$'yü $f$'ye $\frac{3}{10}$'luk dönmeyle yapıştırın. Ayrıtların beşerli altı sınıf oluşturduğunu gösterin. Sonra $\chi = 0$'dan tek bir köşe sınıfı olduğunu çıkarın.
:::

::: exercise exr:scc-buser {level=4 source=buser1985}
@thm:scc-bieberbach teoreminin Adım 3'ünün, Adım 1 olmadan, ikinci bir ispatını verin. $\Gamma$'nın $0 < |A - 1| \le \frac12$ olan elemanları olduğunu varsayın ve $|a|$'sı en küçük olan böyle bir $g$ alın. $E$, $|(A - 1)x| = |A - 1|\,|x|$ olan $x$ vektörlerinin uzayı olsun. $|B - 1|$ küçük olan ve $b$'si $E$'ye $E^\perp$'den daha yakın olan $h \in \Gamma$'ları ele alın. Bir en kısa $b \ne 0$ alın ve $[g, h]$'ye bakın. Sonra ispatınızı makaledeki geometrik ispatla karşılaştırın.
:::

::: exercise exr:scc-wolf {level=4 source=wolf2011}
$S^3$ üzerinde serbest olarak ve izometrilerle etki eden sonlu grupların, yani boyutu $3$ olan bir küresel uzay formunun $\pi_1$'i olan sonlu grupların listesine bakın. Listenin her grubu için, gerçekten böyle etki ettiğini kontrol edin.
:::

::: exercise exr:scc-words {level=2 compute=true}
Sekizgen grubundaki en çok $8$ harfli bütün indirgenmiş kelimeleri kesin sayılarla hesaplayın. Kapalı jeodeziklerin en küçük on uzunluğunu, her birini en küçük harf sayısıyla, listeleyin. Hiçbir uzunluğun eksik olmadığını nereden biliyorsunuz?
:::

::: exercise exr:scc-lean {level=2 lean=true}
@thm:scc-even teoreminin adımını $n = 2$ için Lean'de ispatlayın.

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  sorry
```
:::
