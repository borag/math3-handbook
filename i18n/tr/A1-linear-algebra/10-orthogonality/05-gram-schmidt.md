---
title: Gram-Schmidt yöntemi
source: content/A1-linear-algebra/10-orthogonality/05-gram-schmidt.md
source_hash: "eb248d5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki kısımdaki formüller, taban ortonormal olduğunda kısadır. Ama uygulamada karşımıza çıkan tabanlar nadiren ortonormaldir: bir matrisin sütunları, $1, x, x^2$ tek terimlileri, bir sistemin temel çözümleri. Bu kısım, herhangi bir tabanı aynı uzayın bir ortonormal tabanına, her seferinde bir vektör olacak biçimde dönüştürür. Her adım bir izdüşümdür: sıradaki vektörden, daha önce elde edilen vektörlerin gerdiği uzaya olan izdüşümü çıkarın ve geriye kalanı 1 uzunluğuna ölçekleyin.

## Üç vektör üzerinde yöntem

$\mathbb{R}^3$ içinde $\mathbf{a}_1 = (1, 1, 0)$, $\mathbf{a}_2 = (1, 0, 1)$ ve $\mathbf{a}_3 = (0, 1, 1)$ vektörlerini alın. @fig:gram-schmidt-steps üç adımı gösteriyor.

Adım 1. $\mathbf{a}_1$ vektörünü 1 uzunluğuna ölçekleyin: $\mathbf{q}_1 = \mathbf{a}_1 / \sqrt2 = (1, 1, 0)/\sqrt2$.

Adım 2. $\mathbf{a}_2$ vektöründen, $\mathbf{q}_1$ doğrusuna olan izdüşümünü çıkarın. $\mathbf{a}_2 \cdot \mathbf{q}_1 = 1/\sqrt2$ olduğundan,
$$ \mathbf{v}_2 = \mathbf{a}_2 - (\mathbf{a}_2 \cdot \mathbf{q}_1)\mathbf{q}_1 = (1, 0, 1) - (\tfrac12, \tfrac12, 0) = (\tfrac12, -\tfrac12, 1) . $$
Kontrol edin: $\mathbf{v}_2 \cdot \mathbf{q}_1 = 0$. Sonra $\lVert \mathbf{v}_2 \rVert = \sqrt{3/2}$ ve $\mathbf{q}_2 = \mathbf{v}_2 / \lVert \mathbf{v}_2 \rVert = (1, -1, 2)/\sqrt6$ olur.

Adım 3. $\mathbf{a}_3$ vektöründen, $\mathbf{q}_1$ ve $\mathbf{q}_2$ düzlemine olan izdüşümünü çıkarın. $\mathbf{a}_3 \cdot \mathbf{q}_1 = 1/\sqrt2$ ve $\mathbf{a}_3 \cdot \mathbf{q}_2 = 1/\sqrt6$ olduğundan izdüşüm $(\tfrac12, \tfrac12, 0) + \tfrac16(1, -1, 2) = (\tfrac23, \tfrac13, \tfrac13)$ olur ve
$$ \mathbf{v}_3 = (0, 1, 1) - (\tfrac23, \tfrac13, \tfrac13) = (-\tfrac23, \tfrac23, \tfrac23) . $$
Sonra $\lVert \mathbf{v}_3 \rVert = 2/\sqrt3$ ve $\mathbf{q}_3 = (-1, 1, 1)/\sqrt3$ olur. Üç $\mathbf{q}_i$ vektörünün ortonormal olduğunu kontrol edebilirsiniz.

::: figure fig:gram-schmidt-steps {fig=a1-gram-schmidt-steps width=0.95}
$\mathbf{a}_1 = (1, 1, 0)$, $\mathbf{a}_2 = (1, 0, 1)$, $\mathbf{a}_3 = (0, 1, 1)$ üzerinde Gram-Schmidt yöntemi. (a) Birinci vektör 1 uzunluğuna ölçeklenir. (b) İkinci vektör, $\mathbf{q}_1$ doğrusuna olan izdüşümünü kaybeder ve geriye kalan $\mathbf{q}_1$'e ortogonaldir. (c) Üçüncü vektör, $\mathbf{q}_1$ ve $\mathbf{q}_2$ düzlemine olan izdüşümünü kaybeder ve geriye kalan bu düzleme ortogonaldir.
:::

## Yöntem

::: algorithm alg:gram-schmidt (Gram-Schmidt)
1. girdi: bir iç çarpım uzayının doğrusal bağımsız $\mathbf{a}_1, \dots, \mathbf{a}_n$ vektörleri
2. $j = 1, \dots, n$ için:
3. | $\mathbf{v}_j \leftarrow \mathbf{a}_j$
4. | $i = 1, \dots, j - 1$ için:
5. | | $r_{ij} \leftarrow \langle \mathbf{a}_j, \mathbf{q}_i \rangle$
6. | | $\mathbf{v}_j \leftarrow \mathbf{v}_j - r_{ij}\mathbf{q}_i$
7. | $r_{jj} \leftarrow \lVert \mathbf{v}_j \rVert$
8. | $\mathbf{q}_j \leftarrow \mathbf{v}_j / r_{jj}$
9. $\mathbf{q}_1, \dots, \mathbf{q}_n$ vektörlerini ve $r_{ij}$ sayılarını döndürün
:::

3'ten 6'ya kadar olan adımlar $\mathbf{v}_j = \mathbf{a}_j - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \mathbf{q}_i$ vektörünü hesaplar. Bu vektör, $\mathbf{a}_j$ eksi onun $\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_{j-1})$ üzerindeki @eq:orth-projection izdüşümüdür. Buna **Gram-Schmidt yöntemi** (Gram-Schmidt process) denir.

::: theorem thm:gram-schmidt (Gram-Schmidt)
$\mathbf{a}_1, \dots, \mathbf{a}_n$, bir iç çarpım uzayının doğrusal bağımsız vektörleri olsun. O zaman @alg:gram-schmidt algoritmasındaki her $r_{jj}$ pozitiftir, $\mathbf{q}_1, \dots, \mathbf{q}_n$ vektörleri ortonormaldir ve
$$ \operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j) \quad\text{şu değerler için: } j = 1, \dots, n . $$ {#eq:orth-gs-span}
:::

::: proof
$j$ üzerinden tümevarım kullanırız. $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ vektörlerinin ortonormal olduğunu ve gerdikleri $S$ uzayının $\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$ olduğunu varsayalım. $j = 1$ için liste boştur ve $S = \{\mathbf{0}\}$ olur.

$\mathbf{v}_j$ vektörü $\mathbf{0}$ değildir. Aksi hâlde $\mathbf{a}_j = \sum_{i<j} r_{ij}\mathbf{q}_i$ vektörü $S = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_{j-1})$ içinde yer alır ve @prop:independence-criterion gereğince $\mathbf{a}$ vektörleri bağımlı olur. Demek ki $r_{jj} = \lVert \mathbf{v}_j \rVert > 0$ ve $\mathbf{q}_j$ bir birim vektördür.

$k < j$ için, toplamda yalnızca $i = k$ terimi kaldığından,
$$ \langle \mathbf{v}_j, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \sum_{i<j} \langle \mathbf{a}_j, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_k \rangle = \langle \mathbf{a}_j, \mathbf{q}_k \rangle - \langle \mathbf{a}_j, \mathbf{q}_k \rangle = 0 . $$
Böylece $\mathbf{q}_j$, $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ vektörlerine ortogonaldir ve $\mathbf{q}_1, \dots, \mathbf{q}_j$ ortonormaldir.

Gerilen uzaylar için: $\mathbf{q}_j = (\mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i)/r_{jj}$ vektörü, $\mathbf{a}_j$ ile $S$ içindeki vektörlerin bir bileşimidir, dolayısıyla $\operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_j)$ içinde yer alır. Tersine, $\mathbf{a}_j = r_{1j}\mathbf{q}_1 + \dots + r_{j-1,j}\mathbf{q}_{j-1} + r_{jj}\mathbf{q}_j$ vektörü $\operatorname{span}(\mathbf{q}_1, \dots, \mathbf{q}_j)$ içinde yer alır. Her uzay ötekinin vektörlerini içerir, bu yüzden iki uzay eşittir.
:::

::: lean thm:gram-schmidt
:::

İspat, teoremin ifadesinden fazlasını gösterir: yöntem bağımlılığı da saptayabilir. Girdi vektörleri bağımlıysa bir $\mathbf{v}_j$ vektörü $\mathbf{0}$ olur ve böyle ilk $j$, kendisinden öncekilerin gerdiği uzayda yer alan ilk $\mathbf{a}_j$ vektörüdür.

::: corollary cor:orth-basis-exists (Ortonormal tabanlar vardır)
Sonlu boyutlu her $V$ iç çarpım uzayının bir ortonormal tabanı vardır. $V$'nin her ortonormal listesi, $V$'nin bir ortonormal tabanına tamamlanabilir.
:::

::: proof
Yöntemi $V$'nin bir tabanına uygulayın. @thm:gram-schmidt gereğince sonuç, aynı $V$ uzayını geren bir ortonormal listedir, yani bir ortonormal tabandır. İkinci iddia için $\mathbf{q}_1, \dots, \mathbf{q}_k$ ortonormal olsun. @thm:orthogonal-independent gereğince liste bağımsızdır ve @thm:basis-exists gereğince $V$'nin $\mathbf{q}_1, \dots, \mathbf{q}_k, \mathbf{a}_{k+1}, \dots, \mathbf{a}_n$ tabanına tamamlanabilir. Yöntemi uygulayın. $j \le k$ için $\mathbf{q}_j$ vektörü kendisinden öncekilere ortogonaldir, bu yüzden $\mathbf{v}_j = \mathbf{q}_j$ olur ve yöntem onu korur. Sonuç, $\mathbf{q}_1, \dots, \mathbf{q}_k$ ile başlayan bir ortonormal tabandır.
:::

::: lean cor:orth-basis-exists
:::

Şimdi @thm:complement, $\mathbb{R}^n$'den sonlu boyutlu her iç çarpım uzayına genişler.

::: corollary cor:orth-complement-any (Sonlu boyutlu her uzayda tümleyenler)
$W$, sonlu boyutlu bir $V$ iç çarpım uzayının alt uzayı olsun. O zaman $V$ içindeki her $\mathbf{b}$ vektörünün $W$ üzerinde bir ortogonal izdüşümü vardır ve
$$ V = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = \dim V, \qquad (W^{\perp})^{\perp} = W . $$
:::

::: proof
@prop:subspace-dimension gereğince $W$ sonlu boyutludur ve $V$'nin iç çarpımı $W$ üzerinde de bir iç çarpımdır. @cor:orth-basis-exists gereğince $W$'nin bir ortonormal tabanı vardır ve @prop:orth-projection-formula her $\mathbf{b}$ için $\mathbf{p}$ izdüşümünü verir. O zaman $\mathbf{b} = \mathbf{p} + (\mathbf{b} - \mathbf{p})$ olur; burada $\mathbf{p}$, $W$ içinde ve $\mathbf{b} - \mathbf{p}$, $W^{\perp}$ içindedir, dolayısıyla $W + W^{\perp} = V$ olur. $W \cap W^{\perp} = \{\mathbf{0}\}$ olduğundan toplam, @thm:direct-sum-criterion gereğince direkt toplamdır ve @thm:dimension-of-sum, $\dim W + \dim W^{\perp} = \dim V$ eşitliğini verir. Son iddia, @thm:complement ispatındaki gibi ikinci iddiadan çıkar.
:::

::: lean cor:orth-complement-any
:::

## $A = QR$ ayrışımı

$\mathbf{a}_j$ vektörleri, standart iç çarpımla birlikte, $m \times n$ boyutlu bir $A$ matrisinin sütunları olsun. @thm:gram-schmidt ispatının son satırı, $A$'nın $j$. sütununun ilk $j$ tane $\mathbf{q}_i$ sütununun bir bileşimi olduğunu söyler:
$$ \mathbf{a}_j = r_{1j}\mathbf{q}_1 + r_{2j}\mathbf{q}_2 + \dots + r_{jj}\mathbf{q}_j . $$
Matris biçiminde bu, $A = QR$ olur. Burada $Q$'nun sütunları $\mathbf{q}_j$ vektörleridir ve $R$'nin $j$. sütunu $r_{1j}, \dots, r_{jj}$ ağırlıklarını, sonra da sıfırları taşır. @fig:qr-columns bunu gösteriyor.

::: definition def:qr-factorization (QR ayrışımı)
$m \times n$ boyutlu bir $A$ matrisinin **QR ayrışımı** (QR factorization), $m \times n$ boyutlu $Q$ matrisinin sütunlarının ortonormal, $n \times n$ boyutlu $R$ matrisinin üst üçgen olduğu $A = QR$ çarpımıdır.
:::

::: lean def:qr-factorization
:::

::: figure fig:qr-columns {fig=a1-qr-columns width=0.8}
$5 \times 3$ boyutlu bir matris için $A = QR$ çarpımındaki matrislerin biçimleri. $A$'nın 2. sütunu $r_{12}\mathbf{q}_1 + r_{22}\mathbf{q}_2$ olur: $R$'nin köşegen altındaki elemanları 0 olduğundan yalnızca $Q$'nun ilk iki sütununu kullanır.
:::

::: theorem thm:qr (QR ayrışımı)
$A$, sütunları doğrusal bağımsız olan $m \times n$ boyutlu bir matris olsun. O zaman $A = QR$ biçiminde tek bir ayrışım vardır; burada $Q$, sütunları ortonormal olan $m \times n$ boyutlu bir matristir ve $R$, köşegen elemanları pozitif olan $n \times n$ boyutlu bir üst üçgen matristir. $A$'nın sütunlarına uygulanan Gram-Schmidt yöntemi bu ayrışımı verir.
:::

::: proof
@thm:gram-schmidt, sütunları ortonormal olan $Q$'yu ve $r_{jj} > 0$ olmak üzere $i \le j$ için $r_{ij}$ sayılarını verir; yukarıdaki denklem de $A = QR$ sonucunu verir.

Teklik için $A = QR$ böyle bir ayrışım olsun ve $Q$'nun sütunları $\mathbf{q}_j$ olsun. $Q$'nun ve $R$'nin $j$. sütununun yöntemin verdiği sütunlar olduğunu $j$ üzerinden tümevarımla gösteririz. $A = QR$ eşitliğinin $j$. sütunu $\mathbf{a}_j = \sum_{i \le j} r_{ij}\mathbf{q}_i$ der. $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ vektörlerinin yöntemin vektörleri olduğunu varsayalım. $i < j$ için $\mathbf{q}_i$ ile standart iç çarpım, $r_{ij} = \mathbf{a}_j \cdot \mathbf{q}_i$ verir; bu, 5. adımdaki sayıdır. Sonra $r_{jj}\mathbf{q}_j = \mathbf{a}_j - \sum_{i<j} r_{ij}\mathbf{q}_i = \mathbf{v}_j$ olur. $r_{jj}\mathbf{q}_j = \mathbf{v}_j$ eşitliğini sağlayan bir $\mathbf{q}_j$ birim vektörü ve $r_{jj} > 0$ sayısı için $r_{jj} = \lVert \mathbf{v}_j \rVert$ ve $\mathbf{q}_j = \mathbf{v}_j / \lVert \mathbf{v}_j \rVert$ olmak zorundadır.
:::

::: lean thm:qr
:::

::: example ex:orth-qr (Örnekteki matrisin QR ayrışımı)
$(1, 1, 0)$, $(1, 0, 1)$, $(0, 1, 1)$ sütunları için yukarıdaki üç adımın sayıları şunu verir:
$$ \begin{bmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1/\sqrt2 & 1/\sqrt6 & -1/\sqrt3 \\ 1/\sqrt2 & -1/\sqrt6 & 1/\sqrt3 \\ 0 & 2/\sqrt6 & 1/\sqrt3 \end{bmatrix} \begin{bmatrix} \sqrt2 & 1/\sqrt2 & 1/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 2/\sqrt3 \end{bmatrix} . $$
2\. sütunu kontrol edin: $\tfrac{1}{\sqrt2}\mathbf{q}_1 + \sqrt{\tfrac32}\,\mathbf{q}_2 = (\tfrac12, \tfrac12, 0) + (\tfrac12, -\tfrac12, 1) = (1, 0, 1)$. $Q^{\mathsf T}Q = I$ olduğundan, $Q$'yu bildikten sonra $R$'yi $R = Q^{\mathsf T}A$ olarak da bulabilirsiniz.
:::

Bu ayrışım, $C(A)$ üzerine izdüşümü, ters gerektirmeyen bir biçimde verir. @eq:orth-gs-span gereğince $Q$'nun sütunları $C(A)$'yı gerer, bu yüzden izdüşüm matrisi $QQ^{\mathsf T}$ olur. @eq:orth-normal-equations normal denklemleri de $R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$ olur, yani $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$. Bu, geriye doğru yerine koymanın çözdüğü üçgen bir sistemdir. Bölüm 11 bunu kullanır.

## Go ile Gram-Schmidt

`qr` paketinin `Classical` Go fonksiyonu, bir matrisin sütunları üzerinde @alg:gram-schmidt algoritmasını izler. $\mathbf{q}_j$ vektörlerini `q` içinde sütun olarak, $r_{ij}$ sayılarını da `r` içinde saklar ve bir $\mathbf{v}_j$ tam olarak $\mathbf{0}$ olduğunda `ErrDependent` hatasını döndürür.

```go file=examples/A1/qr/gramschmidt.go region=classical
for j := 0; j < n; j++ {
    aj := Column(a, j)
    v := Column(a, j)
    for i := 0; i < j; i++ {
        qi := Column(q, i)
        r[i][j] = Dot(qi, aj) // the coordinate of a_j along q_i
        for k := range v {
            v[k] -= r[i][j] * qi[k]
        }
    }
    r[j][j] = Norm(v) // what is left of a_j is orthogonal to q_1, ..., q_{j-1}
    if r[j][j] == 0 {
        return nil, nil, ErrDependent
    }
    for k := range v {
        q[k][j] = v[k] / r[j][j]
    }
}
```

Aynı sayıları hesaplamanın ikinci bir yolu var. 5. adımda $\mathbf{q}_i$ ile $\mathbf{a}_j$'nin değil, $\mathbf{v}_j$ vektörünün o andaki hâlinin iç çarpımını alın. O anda $\mathbf{v}_j = \mathbf{a}_j - \sum_{l<i} r_{lj}\mathbf{q}_l$ olur ve $l < i$ olan her $\mathbf{q}_l$ vektörü $\mathbf{q}_i$'ye ortogonaldir, bu yüzden $\langle \mathbf{v}_j, \mathbf{q}_i \rangle = \langle \mathbf{a}_j, \mathbf{q}_i \rangle$ olur. Kesin aritmetikte iki sürüm aynı $Q$ ve $R$'yi verir. İkincisi [değiştirilmiş Gram-Schmidt]{.idx} yöntemidir ve `Modified` fonksiyonu yalnızca iç döngüyü değiştirir:

```go file=examples/A1/qr/gramschmidt.go region=modified
r[i][j] = Dot(qi, v) // v, not a_j: the part along q_1, ..., q_{i-1} is gone
for k := range v {
    v[k] -= r[i][j] * qi[k]
}
```

Kayan noktalı aritmetikte ikisi birbirinden farklıdır. Hesaplanan her $\mathbf{q}_i$ vektörü, ötekilere yalnızca yuvarlama hatası kadar bir sapmayla ortogonaldir. Klasik sürüm $\mathbf{a}_j$'nin koordinatlarını bu vektörlerin hepsine göre bir seferde alır ve ortogonallikteki hatalar $\mathbf{v}_j$'ye olduğu gibi geçer. Değiştirilmiş sürüm her parçayı geriye kalan vektörden çıkarır, bu yüzden daha önceki bir hatanın geri koyduğu parçayı yeniden çıkarır. @sec:householder kısmındaki @fig:loss-of-orthogonality farkı ölçer.

::: pitfall pit:orth-gs-order
Sonuç, vektörlerin sırasına bağlıdır. İlk vektör $\mathbf{q}_1$ her zaman $\mathbf{a}_1 / \lVert \mathbf{a}_1 \rVert$ vektörüdür ve yöntem ilk vektörün yönünü asla değiştirmez. $(1, 0, 1)$, $(1, 1, 0)$, $(0, 1, 1)$ için $\mathbf{q}_1$ vektörü $(1, 0, 1)/\sqrt2$ olur ve bu, yukarıdaki $\mathbf{q}_i$ vektörlerinden biri değildir. Liste yalnızca @eq:orth-gs-span içindeki gerilen uzayları belirler.
:::

::: pitfall pit:orth-gs-normalize
5\. adımda $\mathbf{q}_i$ vektörlerinin uzunluğu 1 olmalıdır. 8. adımdaki ölçeklemeyi atlayıp $\mathbf{v}_i$ vektörlerine izdüşüm alırsanız, @prop:orth-coordinates içindeki gibi $\langle \mathbf{v}_i, \mathbf{v}_i \rangle$ ile bölmeniz gerekir. Bölme olmadan sonuç ortogonal olmaz.
:::

::: check chk:gram-schmidt
1. Yöntemi $\mathbb{R}^2$ içindeki $(3, 4)$ ve $(1, 0)$ vektörlerine uygulayın.
2. Yöntemi $\langle f, g \rangle = \int_0^1 f g \, dx$ ile $1$ ve $x$ fonksiyonlarına uygulayın.
3. $A$'nın sütunları zaten ortonormal. $A = QR$ içinde $Q$ ve $R$ nedir?
:::
