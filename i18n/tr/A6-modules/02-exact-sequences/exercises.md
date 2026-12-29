---
title: Alıştırmalar
source: content/A6-modules/02-exact-sequences/exercises.md
source_hash: "87e05063"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:exsq-z3-exact {level=1}
$f(n) = 3n$ ve $g(n) = n \bmod 3$ olmak üzere $0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \xrightarrow{g} \mathbb{Z}/3 \to 0$ dizisinin üç yerinin her birinde tam olduğunu gösterin. Dizi parçalanır mı?
:::

::: exercise exr:exsq-ker-coker {level=1}
$A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ matrisi $\mathbb{Z}^2$ üzerinde etki etsin.

1. $\ker A$'yı bulun.
2. $A$'nın Smith normal biçimini ve $\mathbb{Z}^2 / A\mathbb{Z}^2$ koçekirdeğini bulun.
3. Eşçekirdeğin mertebesini $\det A$ ile karşılaştırın.
:::

::: exercise exr:exsq-alternating {level=1}
$0 \to V_1 \to V_2 \to \cdots \to V_n \to 0$, sonlu boyutlu vektör uzaylarının bir tam dizisi olsun. Diziyi @sec:exsq-diagrams içindeki gibi kısa tam dizilere ayırın ve $\sum_i (-1)^i \dim V_i = 0$ olduğunu gösterin.
:::

::: exercise exr:exsq-commute {level=1}
Bir diyagramın iki satırı da $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ olsun. Düşey dönüşümler $\mathbb{Z}$ üzerinde $a(x) = \alpha x$ ve $b(x) = \beta x$ olsun, bir de $c: \mathbb{Z}/2 \to \mathbb{Z}/2$ verilsin. Diyagram hangi $\alpha$, $\beta$ ve $c$ için değişmelidir?
:::

::: exercise exr:exsq-homology-small {level=1}
$C_1 = C_0 = \mathbb{Z}^2$ ve $d_1 = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ olmak üzere $0 \to \mathbb{Z}^2 \xrightarrow{d_1} \mathbb{Z}^2 \to 0$ kompleksinin homolojisini bulun.
:::

::: exercise exr:exsq-not-split {level=2}
$k$ bir cisim olsun ve $x$, $k$ üzerinde $0$ olarak etki etsin. $f(a) = ax$ ve $g(p) = p(0)$ olmak üzere $0 \to k \xrightarrow{f} k[x]/(x^2) \xrightarrow{g} k \to 0$ dizisinin, parçalanmayan bir $k[x]$-modülleri kısa tam dizisi olduğunu gösterin. Bu dizi, $k$-modülleri dizisi olarak parçalanır mı?
:::

::: exercise exr:exsq-extension-pq {level=2}
$p \neq q$ asal sayılar olsun. $\mathbb{Z}/q$'nun $\mathbb{Z}/p$ ile her genişlemesinin parçalandığını gösterin. (İpucu: $1$'in üstünde bir $e$ seçin, $qe = f(c)$ yazın ve $e$'yi, $\mathbb{Z}/p$ içinde $qa = -c$ olacak biçimde $f(a)$ ile düzeltin.) @prop:exsq-zp-extensions ile karşılaştırın.
:::

::: exercise exr:exsq-snake-three {level=2}
Yılan lemmasını, $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$ üzerinde $3$ ile çarpmaya uygulayın. Altı terimi, $\mathbb{Z}/6$ üzerinde $c$'nin çekirdeğini ve @sec:exsq-snake içindeki dört adımla $\delta(2)$'yi bulun.
:::

::: exercise exr:exsq-index-matrix {level=2}
$A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ matrisinin $\mathbb{Z}^2$ üzerindeki çekirdeğini, koçekirdeğini ve indeksini bulun.
:::

::: exercise exr:exsq-four-lemma {level=2}
@thm:exsq-five içindeki diyagramı alın.

1. Teoremdeki madde 1'in, $A_5$, $B_5$ ve $\varepsilon$ çıkarılınca da geçerli olduğunu gösterin: dört terimli satırlar tamsa, $\alpha$ örtense ve $\beta$ ile $\delta$ birebirse, $\gamma$ birebirdir.
2. Madde 2'nin ikiz sonucunu, ilk sütun çıkarılarak ifade edin.
3. Üst satır $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$, alt satır $\mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z}$ ve $\beta = 1$ olsun. Değişmeli diyagramın $\gamma = 0$ olmasını gerektirdiğini gösterin. Madde 1'in hangi koşulu sağlanmaz?
:::

::: exercise exr:exsq-compute-homology {level=2 compute=true}
Bir simit bir köşe, üç ayrıt ve iki üçgenden, bir projektif düzlem ise iki köşe, üç ayrıt ve iki yüzden kurulabilir. Bunların sınır matrisleri şunlardır:
$$ \begin{aligned} \text{simit: } d_1 &= \begin{pmatrix} 0 & 0 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & -1 \end{pmatrix}; \\ \text{düzlem: } d_1 &= \begin{pmatrix} -1 & 1 & 0 \\ 1 & -1 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & 1 \end{pmatrix}. \end{aligned} $$
$d_1 d_2 = 0$ olduğunu kontrol edin ve her kompleksin $H_0$, $H_1$ ve $H_2$'sini @prop:exsq-homology-smith ile bulun. Sonra böyle herhangi bir kompleksin homolojisini hesaplayan bir program yazın ya da `examples/A6/exact` programını kullanın ve cevaplarınızı kontrol edin.
:::

::: exercise exr:exsq-lean-exact {level=2 lean=true}
Mathlib'de `Function.Exact f g`, `f`'nin görüntüsünün, `g`'nin $0$'a gönderdiği elemanların kümesi olduğunu söyler. $3$ ile çarpmanın ardından $\mathbb{Z} \to \mathbb{Z}/3$ indirgemesinin gelmesinin ortada tam olduğunu ispatlayın.

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  sorry
```

(İpucu: `ZMod.intCast_zmod_eq_zero_iff_dvd`, `(n : ZMod 3) = 0` ifadesini `(3 : ℤ) ∣ n` ifadesine çevirir.)
:::

::: exercise exr:exsq-five-onto {level=3}
@thm:exsq-five içindeki madde 2'yi ispatlayın: $\beta$ ve $\delta$ örtense ve $\varepsilon$ birebirse, $\gamma$ örtendir. $u \in B_3$ ve $g_3(u) = \delta(v)$ ile başlayın ve kovalamanızın her adımını @fig:exsq-five-chase içindeki resmin bir kopyası üzerinde çizin.
:::

::: exercise exr:exsq-snake-ends {level=3}
@thm:exsq-snake ispatını tamamlayın. @eq:exsq-snake dizisinin $\ker b$ ve $\operatorname{coker} b$ terimlerinde tam olduğunu, $f$ birebir olduğunda $\ker a \to \ker b$ dönüşümünün birebir olduğunu ve $g'$ örten olduğunda $\operatorname{coker} b \to \operatorname{coker} c$ dönüşümünün örten olduğunu gösterin.
:::

::: exercise exr:exsq-extensions-z4 {level=3}
$0 \to \mathbb{Z}/2 \to E \to \mathbb{Z}/4 \to 0$ genişlemelerini denklik farkıyla sınıflandırın. (İpucu: @prop:exsq-zp-extensions ispatındaki gibi $1$'in üstünde bir $e$ seçin ve $4e = f(c)$ yazın.) Kaç sınıf vardır ve hangi $E$ modülleri ortaya çıkar?
:::

::: exercise exr:exsq-index-det {level=3}
$A$, $\det A \neq 0$ olan $n \times n$ bir tam sayı matrisi olsun.

1. $A$'nın $\mathbb{Z}^n$ üzerinde birebir olduğunu ve $|\mathbb{Z}^n / A\mathbb{Z}^n| = |\det A|$ olduğunu gösterin. (İpucu: $PAQ = D$ Smith normal biçimini kullanın.)
2. $i(A) = |\det A|$ olduğunu çıkarın.
3. Böyle matrisler için $|\det AB| = |\det A| \, |\det B|$ olduğunu ispatlamak üzere @thm:exsq-index-product teoremini kullanın.
:::

::: exercise exr:exsq-three-by-three {level=4 source=maclane1963}
$A$, $B$ ve $C$ olmak üzere üç satırda, $j = 1, 2, 3$ için dokuz modülden $A_j$, $B_j$, $C_j$ oluşan değişmeli bir diyagram alın. Her $0 \to A_j \to B_j \to C_j \to 0$ sütunu kısa tamdır.

1. $B$ ve $C$ satırlarının kısa tam olduğunu varsayın. Yılan lemmasını, sütunların verdiği $B$ satırından $C$ satırına giden dönüşüme uygulayın ve $0 \to A_1 \to A_2 \to A_3 \to 0$ satırının tam olduğunu gösterin. Yılan dizisinin dönüşümlerinin $A$ satırının dönüşümleri olduğunu kontrol edin.
2. $A$ ve $B$ satırlarının kısa tam olduğunu varsayın. $C$ satırının kısa tam olduğunu diyagram kovalamayla gösterin.
:::

::: exercise exr:exsq-mod-two {level=4 source=cartaneilenberg1956}
$C$, serbest $\mathbb{Z}$-modüllerinden oluşan bir kompleks olsun ve bir değişmeli $M$ grubu için $M[2]$, $2m = 0$ olan $m \in M$ elemanlarının kümesi olsun.

1. $0 \to C \xrightarrow{2} C \to C / 2C \to 0$ dizisinin, komplekslerin bir kısa tam dizisi olduğunu gösterin.
2. $0 \to H_k(C) / 2H_k(C) \to H_k(C/2C) \to H_{k-1}(C)[2] \to 0$ tam dizilerini elde etmek için @thm:exsq-long-exact teoremini kullanın.
3. @exr:exsq-compute-homology içindeki projektif düzlem için, $C/2C$'nin $H_0$, $H_1$ ve $H_2$'sinin her birinin $\mathbb{F}_2$ üzerinde $1$ boyutlu olduğunu çıkarın. Bunu $d_1$ ve $d_2$'nin $2$ modülündeki ranklarından kontrol edin.
:::
