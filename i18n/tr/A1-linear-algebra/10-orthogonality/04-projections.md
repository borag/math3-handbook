---
title: Ortogonal izdüşümler
source: content/A1-linear-algebra/10-orthogonality/04-projections.md
source_hash: "9c48ea48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tarlada $\mathbf{b}$ noktasında durun ve orijinden geçen düz bir yolun size en yakın noktasını arayın. Yola dik açıyla yürürsünüz. Yürüdüğünüz patikanın ayağı, yolun $\mathbf{b}$'ye en yakın $\mathbf{p}$ noktasıdır ve $\mathbf{b} - \mathbf{p}$ patikası yola ortogonaldir. Bu bölümün açılış resmi aynı durumu yol yerine bir düzlemle gösterir. Bu kısım, her boyuttan bir alt uzay için $\mathbf{p}$'yi bulur ve onun en yakın nokta olduğunu ispatlar.

## Bir doğru üzerine izdüşüm

Doğru, sıfırdan farklı bir $\mathbf{a}$ vektörü tarafından gerilsin. $\mathbf{p}$ noktası $\mathbf{a}$'nın bir $\hat{t}\mathbf{a}$ katıdır ve $\mathbf{e} = \mathbf{b} - \hat{t}\mathbf{a}$ hatası $\mathbf{a}$'ya ortogonal olmalıdır:
$$ \langle \mathbf{b} - \hat{t}\mathbf{a}, \mathbf{a} \rangle = 0, \qquad \hat{t} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}, \qquad \mathbf{p} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}\mathbf{a} . $$ {#eq:orth-project-line}
Bu, @sec:dot-length-angle kısmındaki izdüşümdür ve $\hat t$ sayısı, @thm:orth-cauchy-schwarz teoreminin ispatında görünen sayıdır. Standart iç çarpımlı $\mathbb{R}^m$ içinde $\mathbf{p} = \mathbf{a}(\mathbf{a}^{\mathsf T}\mathbf{b}) / (\mathbf{a}^{\mathsf T}\mathbf{a}) = P\mathbf{b}$ olur; burada matris şudur:
$$ P = \frac{\mathbf{a}\mathbf{a}^{\mathsf T}}{\mathbf{a}^{\mathsf T}\mathbf{a}} . $$ {#eq:orth-line-matrix}

::: example ex:orth-project-line (Düzlemde bir doğru üzerine izdüşüm)
$\mathbf{a} = (2, 1)$ ve $\mathbf{b} = (1, 3)$ olsun. O zaman $\mathbf{a} \cdot \mathbf{b} = 5$ ve $\mathbf{a} \cdot \mathbf{a} = 5$ olur, yani $\hat t = 1$, $\mathbf{p} = (2, 1)$ ve $\mathbf{e} = (-1, 2)$. Kontrol edin: $\mathbf{e} \cdot \mathbf{a} = -2 + 2 = 0$. Matris
$$ P = \frac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}, \qquad P\mathbf{b} = \frac15 \begin{bmatrix} 4 + 6 \\ 2 + 3 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \end{bmatrix} . $$
@fig:projection-line üç vektörü çiziyor. Doğru, Bölüm 1'deki @fig:dot-shadow içindeki doğrudur ve izdüşüm de aynıdır.
:::

::: figure fig:projection-line {fig=a1-projection-line width=0.6}
$\mathbf{b} = (1, 3)$ vektörünün $\mathbf{a} = (2, 1)$ içinden geçen doğru üzerine izdüşümü. $\mathbf{e} = \mathbf{b} - \mathbf{p} = (-1, 2)$ hatası, doğruyu $\mathbf{p} = (2, 1)$ noktasında dik açıyla keser.
:::

## Bir alt uzay üzerine izdüşüm

::: definition def:orthogonal-projection (Ortogonal izdüşüm)
$W$, bir iç çarpım uzayı $V$'nin bir alt uzayı olsun ve $\mathbf{b}$, $V$ içinde olsun. $\mathbf{p}$ vektörü $W$ içinde ve $\mathbf{b} - \mathbf{p}$ vektörü $W^{\perp}$ içinde ise $\mathbf{p}$ vektörüne $\mathbf{b}$'nin $W$ üzerine **ortogonal izdüşüm**ü (orthogonal projection) denir.
:::

::: lean def:orthogonal-projection
:::

Böyle bir $\mathbf{p}$ en çok bir tanedir. $\mathbf{p}$ ve $\mathbf{p}'$ ikisi de uygunsa $\mathbf{p} - \mathbf{p}' = (\mathbf{b} - \mathbf{p}') - (\mathbf{b} - \mathbf{p})$ vektörü hem $W$ içinde hem $W^{\perp}$ içindedir, dolayısıyla @prop:orth-complement-subspace gereğince $\mathbf{0}$'dır. $W$'nin bir ortonormal tabanı varsa izdüşüm vardır ve bir formül onu verir.

::: proposition prop:orth-projection-formula (Ortonormal tabanla izdüşüm)
$\mathbf{q}_1, \dots, \mathbf{q}_k$, $V$'nin bir $W$ alt uzayının ortonormal tabanı olsun. $V$ içindeki her $\mathbf{b}$ için, $\mathbf{b}$'nin $W$ üzerine ortogonal izdüşümü şudur:
$$ \mathbf{p} = \langle \mathbf{b}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{b}, \mathbf{q}_k \rangle \mathbf{q}_k . $$ {#eq:orth-projection}
:::

::: proof
$\mathbf{p}$ vektörü $\mathbf{q}_i$'lerin bir bileşimidir, bu yüzden $W$ içindedir. Her $j$ için
$$ \langle \mathbf{b} - \mathbf{p}, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \sum_{i=1}^{k} \langle \mathbf{b}, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \langle \mathbf{b}, \mathbf{q}_j \rangle = 0 , $$
çünkü yalnızca $i = j$ terimi kalır. Yani $\mathbf{b} - \mathbf{p}$ her $\mathbf{q}_j$'ye ortogonaldir ve @prop:orth-complement-subspace önermesinin 2. maddesi gereğince $W^{\perp}$ içindedir.
:::

::: lean prop:orth-projection-formula
:::

@eq:orth-projection içindeki her terim, $\mathbf{b}$'nin bir $\mathbf{q}_i$ doğrusu üzerine izdüşümüdür. Ortonormal bir tabanda, doğrular üzerindeki izdüşümlerin toplamı alt uzay üzerindeki izdüşümü verir. $\mathbf{b}$, $W$ içindeyse $\mathbf{p} = \mathbf{b}$ olur ve @eq:orth-projection yine @eq:orth-coordinates olur. @sec:gram-schmidt, her sonlu boyutlu alt uzayın bir ortonormal tabanı olduğunu gösterir, dolayısıyla izdüşüm orada her zaman vardır.

## Normal denklemler

$\mathbb{R}^m$ içinde $W$ alt uzayı çoğu zaman bir ortonormal tabanla değil, sütunları bağımsız olan $m \times n$ boyutlu bir $A$ matrisinin sütun uzayı $C(A)$ olarak gelir. O zaman bir ağırlık vektörü $\hat{\mathbf{x}}$ için $\mathbf{p} = A\hat{\mathbf{x}}$ olur ve @prop:fundamental-orthogonality önermesindeki $\mathbf{b} - A\hat{\mathbf{x}} \in C(A)^{\perp} = N(A^{\mathsf T})$ koşulu $A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$ biçiminde yazılır:
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-normal-equations}
Bunlar [normal denklemler]{.idx}dir: “hata her sütuna ortogonaldir” diyen $n$ denklem. Bölüm 11 bunlarla en küçük kareler denklemleri olarak yeniden karşılaşır.

::: proposition prop:orth-gram-invertible ($A^{\mathsf T}A$ matrisi)
$A$, $m \times n$ boyutlu bir matris olsun. O zaman $N(A^{\mathsf T}A) = N(A)$ olur. Yani $A$'nın sütunları bağımsızsa $n \times n$ boyutlu $A^{\mathsf T}A$ matrisi tersinirdir ve $\mathbf{b}$'nin $C(A)$ üzerine izdüşümü şudur:
$$ \mathbf{p} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-projection-matrix}
:::

::: proof
$A\mathbf{x} = \mathbf{0}$ ise $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ olur. Tersine, $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ ise
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
yani $A\mathbf{x} = \mathbf{0}$ olur. $A$'nın sütunları bağımsızsa @prop:independence-test gereğince $N(A) = \{\mathbf{0}\}$ olur, dolayısıyla kare matris $A^{\mathsf T}A$'nın yalnızca sıfır çözümü vardır ve tersinirdir. O zaman $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$, @eq:orth-normal-equations denklemini çözer ve $A\hat{\mathbf{x}}$ vektörü $C(A)$ içindedir, $\mathbf{b} - A\hat{\mathbf{x}}$ ise $C(A)^{\perp}$ içindedir.
:::

::: lean prop:orth-gram-invertible
:::

$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ matrisi, $C(A)$ üzerine **izdüşüm matrisi**dir (projection matrix). Tek bir $\mathbf{a}$ sütunu için bu @eq:orth-line-matrix olur. $A = Q$'nun sütunları ortonormalse $Q^{\mathsf T}Q = I$ olur ve formül $P = QQ^{\mathsf T}$ biçimine gelir. Bu, @eq:orth-projection eşitliğinin matris biçimidir: $QQ^{\mathsf T}\mathbf{b} = \sum \mathbf{q}_i(\mathbf{q}_i^{\mathsf T}\mathbf{b})$.

::: proposition prop:orth-projection-matrix (İzdüşüm matrisleri)
$P$, $\mathbb{R}^m$ içindeki bir $W = C(A)$ alt uzayı üzerine izdüşüm matrisi olsun. O zaman $P^2 = P$ ve $P^{\mathsf T} = P$ olur. $I - P$ matrisi $W^{\perp}$ üzerine izdüşüm matrisidir ve $\mathbf{b} = P\mathbf{b} + (I - P)\mathbf{b}$, $\mathbf{b}$'nin $\mathbb{R}^m = W \oplus W^{\perp}$ ayrışımıyla bölünmesidir.
:::

::: proof
Simetrik olan $G = A^{\mathsf T}A$ ile, $P^2 = AG^{-1}(A^{\mathsf T}A)G^{-1}A^{\mathsf T} = AG^{-1}A^{\mathsf T} = P$ olur. @prop:transpose-product gereğince $P^{\mathsf T} = (A^{\mathsf T})^{\mathsf T}(G^{-1})^{\mathsf T}A^{\mathsf T} = AG^{-1}A^{\mathsf T}$ olur, çünkü simetrik bir matrisin tersi simetriktir. Son iddialar için, $(I - P)\mathbf{b} = \mathbf{b} - P\mathbf{b}$ vektörü $W^{\perp}$ içindedir ve $\mathbf{b} - (I - P)\mathbf{b} = P\mathbf{b}$ vektörü $W \subseteq (W^{\perp})^{\perp}$ içindedir. Yani $(I - P)\mathbf{b}$, $\mathbf{b}$'nin $W^{\perp}$ üzerine izdüşümüdür.
:::

::: lean prop:orth-projection-matrix
:::

$P^2 = P$, ikinci bir izdüşümün hiçbir şeyi değiştirmediğini söyler, çünkü $P\mathbf{b}$ zaten $W$ içindedir.

::: example ex:orth-project-plane (Bir düzlem üzerine izdüşüm)
$W$, $\mathbb{R}^3$ içinde $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$ tarafından gerilen düzlem olsun ve $\mathbf{b} = (2, 2, 3)$ olsun. Bu vektörler $A$'nın sütunları olduğunda,
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 4 \\ 5 \end{bmatrix} . $$
$2\hat x_1 + \hat x_2 = 4$, $\hat x_1 + 2\hat x_2 = 5$ normal denklemleri $\hat x_1 = 1$ ve $\hat x_2 = 2$ verir. Yani $\mathbf{p} = \mathbf{a}_1 + 2\mathbf{a}_2 = (1, 3, 2)$ ve $\mathbf{e} = \mathbf{b} - \mathbf{p} = (1, -1, 1)$ olur. Kontrol edin: $\mathbf{e} \cdot \mathbf{a}_1 = 0$ ve $\mathbf{e} \cdot \mathbf{a}_2 = 0$. İzdüşüm matrisi
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13 \begin{bmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{bmatrix}, \qquad I - P = \frac13 \begin{bmatrix} 1 & -1 & 1 \\ -1 & 1 & -1 \\ 1 & -1 & 1 \end{bmatrix} . $$
$I - P$ matrisi, $\mathbf{n} = (1, -1, 1)$ için $\mathbf{n}\mathbf{n}^{\mathsf T}/3$ olur; bu, $W^{\perp}$ doğrusu üzerine izdüşümdür. @fig:orthogonality-opening, $\mathbf{b}$, $\mathbf{p}$ ve $\mathbf{e}$ vektörlerini gösteriyor.
:::

## En yakın nokta

::: theorem thm:best-approximation (En iyi yaklaşım)
$W$, bir iç çarpım uzayı $V$'nin bir alt uzayı olsun, $\mathbf{b}$, $V$ içinde olsun ve $\mathbf{p}$, $\mathbf{b}$'nin $W$ üzerine ortogonal izdüşümü olsun. O zaman $W$ içindeki her $\mathbf{w}$ için şu eşitlik geçerlidir:
$$ \lVert \mathbf{b} - \mathbf{w} \rVert^2 = \lVert \mathbf{b} - \mathbf{p} \rVert^2 + \lVert \mathbf{p} - \mathbf{w} \rVert^2 . $$
Yani $W$ içindeki her $\mathbf{w} \neq \mathbf{p}$ için $\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$ olur: izdüşüm, $W$'nin $\mathbf{b}$'ye en yakın tek noktasıdır.
:::

::: lean thm:best-approximation
:::

@fig:best-approximation ispatın dik üçgenini gösteriyor.

::: proof
$\mathbf{b} - \mathbf{w} = (\mathbf{b} - \mathbf{p}) + (\mathbf{p} - \mathbf{w})$ yazın. İlk parça $W^{\perp}$ içindedir, ikinci parça ise $W$ içindedir, çünkü $\mathbf{p}$ ve $\mathbf{w}$ oradadır. Yani iki parça ortogonaldir ve @prop:orth-pythagoras denklemi verir. $\mathbf{w} \neq \mathbf{p}$ ise son terim pozitiftir.
:::

::: figure fig:best-approximation {fig=a1-best-approximation width=0.6}
$W$'nin $\mathbf{p}$'den farklı her $\mathbf{w}$ noktası, $\mathbf{b}$'ye $\mathbf{p}$'den daha uzaktır. $\mathbf{b}$, $\mathbf{p}$ ve $\mathbf{w}$ noktaları, dik açısı $\mathbf{p}$'de olan bir dik üçgen oluşturur ve $\lVert \mathbf{b} - \mathbf{w} \rVert$ onun uzun kenarıdır.
:::

Teorem her iç çarpım uzayında geçerlidir, bu yüzden en yakın fonksiyonu da bulur. $[0, 1]$ üzerindeki sürekli fonksiyonlar uzayında, $f(x) = x$ fonksiyonuna en yakın sabit, sabitler üzerine izdüşümdür: 1 sabitinin uzunluğu 1'dir, bu yüzden $\mathbf{p} = \langle x, 1 \rangle \cdot 1 = \tfrac12$ olur. Hiçbir sabitin $x$ ile arasındaki ortalama kare farkı, $\tfrac12$ sabitininkinden daha küçük değildir. Bölüm 11 fonksiyonları polinomların ve trigonometrik toplamların uzayları üzerine izdüşürür.

## Bir izdüşümü hesaplamak

::: algorithm alg:projection (Bir sütun uzayı üzerine izdüşüm)
1. $A$'nın sütunlarını ortonormal yapın: $\mathbf{q}_1, \dots, \mathbf{q}_n$ (@sec:gram-schmidt)
2. $\mathbf{p} \leftarrow \mathbf{0}$
3. $i = 1, \dots, n$ için:
4. | $c \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
5. | $\mathbf{p} \leftarrow \mathbf{p} + c\,\mathbf{q}_i$
6. $\mathbf{p}$ değerini döndürün
:::

`qr` paketinin `Project` adlı Go fonksiyonu bu adımları izler. Sütunları @sec:gram-schmidt kısmındaki `Modified` fonksiyonuyla ortonormal yapar, sonra $\mathbf{q}_i$ yönlerindeki parçaları toplar. Testi, $\mathbf{b} = (2, 2, 3)$ vektörünü @ex:orth-project-plane içindeki düzlem üzerine izdüşürür ve $(1, 3, 2)$ elde eder.

```go file=examples/A1/qr/project.go region=project
p := make([]float64, len(b))
for i := range q[0] {
    qi := Column(q, i)
    c := Dot(qi, b) // the coordinate of the projection along q_i
    for k := range p {
        p[k] += c * qi[k]
    }
}
return p, nil
```

@eq:orth-normal-equations normal denklemlerini yok etme ile de çözebilirsiniz. Küçük ve kesin hesaplı bir örnek için bu en hızlı yoldur. Kayan noktada, $A$'nın sütunları bağımlıya yakın olduğunda doğruluk kaybeder ve bunun nedenini @sec:householder ile Bölüm 11 açıklar.

::: pitfall pit:orth-sum-needs-orthogonal
Doğrular üzerindeki izdüşümlerin toplamı, alt uzay üzerindeki izdüşümü yalnızca ortogonal bir tabanda verir. @ex:orth-project-plane içindeki düzlem için, $\mathbf{b} = (2, 2, 3)$ vektörünün $\mathbf{a}_1$ ve $\mathbf{a}_2$ doğruları üzerindeki izdüşümleri $2\mathbf{a}_1 = (2, 2, 0)$ ve $\tfrac52\mathbf{a}_2 = (0, \tfrac52, \tfrac52)$'dir. Toplamları olan $(2, \tfrac92, \tfrac52)$ vektörü $(1, 3, 2)$'ye eşit değildir. $\mathbf{a}_1$ ve $\mathbf{a}_2$ vektörleri ortogonal değildir, çünkü $\mathbf{a}_1 \cdot \mathbf{a}_2 = 1$.
:::

::: pitfall pit:orth-projection-not-invertible
$W \neq \mathbb{R}^m$ olan bir $W$ alt uzayı üzerine bir $P$ izdüşüm matrisi tersinir değildir: $W^{\perp}$ içindeki her vektör $\mathbf{0}$'a gider. $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ formülü $AA^{-1}(A^{\mathsf T})^{-1}A^{\mathsf T} = I$ biçimine sadeleşmez, çünkü kare olmayan bir $A$ matrisinin tersi yoktur.
:::

::: check chk:projections
1. $\mathbf{b} = (1, 2, 3)$ vektörünü $\mathbf{a} = (1, 1, 1)$ içinden geçen doğru üzerine izdüşürün ve hatayı bulun.
2. $(1, 2)$ içinden geçen doğru üzerine izdüşüm matrisini bulun ve $P^2 = P$ olduğunu kontrol edin.
3. $\mathbf{b}$, $W^{\perp}$ içindeyse, $\mathbf{b}$'nin $W$ üzerine izdüşümü nedir?
:::
