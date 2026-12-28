---
title: Householder yansımaları
source: content/A1-linear-algebra/10-orthogonality/07-householder.md
source_hash: "990ff523"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gram-Schmidt, $Q$'yu $A$'nın sütunlarından sütun sütun kurar ve $R$ bir yan ürün olarak çıkar. $A = QR$ ayrışımına giden ikinci bir yol vardır ve bu yol tersten ilerler. $A$'yı soldan ortogonal matrislerle çarparız. Bu matrisler, yok etme yönteminin satır işlemleriyle yaptığı gibi, köşegenin altındaki elemanları sütun sütun sıfırlayacak biçimde seçilir. Sonuç üçgendir ve bu $R$'dir. Her çarpan bir aynadaki yansımadır. Bu yansımalar, $A$'nın sütunları doğrusal bağımlıya ne kadar yakın olursa olsun, sütunları makinenin son basamağına kadar ortonormal olan bir $Q$ verir.

## Yansımalar

::: definition def:householder-reflection (Householder yansıması)
$\mathbf{v}$, $\mathbb{R}^m$ içinde sıfırdan farklı bir vektör olsun. Normali $\mathbf{v}$ olan **Householder yansıması** (Householder reflection) şu $m \times m$ boyutlu matristir:
$$ H = I - \frac{2\,\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}} . $$ {#eq:orth-householder}
:::

::: lean def:householder-reflection
:::

$\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$ matrisi, @eq:orth-line-matrix gereğince $\mathbf{v}$ doğrusu üzerine izdüşümdür. Demek ki $H\mathbf{x}$, $\mathbf{x}$ eksi onun $\mathbf{v}$ boyunca olan parçasının iki katıdır: $\mathbf{v}^{\perp}$ düzlemindeki parça yerinde kalır, $\mathbf{v}$ boyunca olan parça ters döner. Bu, $\mathbf{v}^{\perp}$ aynasına göre yansımadır. @ex:orth-symmetric-reflection bunu $\mathbb{R}^3$ içinde bir $\mathbf{v}$ için bulmuştu. Yalnızca $\mathbf{v}$'nin yönü önemlidir: her $c \neq 0$ için $c\mathbf{v}$ aynı $H$'yi verir.

::: proposition prop:orth-householder (Bir yansımanın özellikleri)
$H$, normali $\mathbf{v}$ olan Householder yansıması olsun. O zaman $H^{\mathsf T} = H$, $H^{\mathsf T}H = H^2 = I$, $H\mathbf{v} = -\mathbf{v}$ olur ve $\mathbf{v}$'ye ortogonal her $\mathbf{w}$ için $H\mathbf{w} = \mathbf{w}$ olur. Özellikle $H$ ortogonaldir.
:::

::: proof
$P = \mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$ yazalım, böylece $H = I - 2P$ olur. Her izdüşüm matrisinde olduğu gibi (@prop:orth-projection-matrix) $P^{\mathsf T} = P$ ve $P^2 = P$'dir. Dolayısıyla $H^{\mathsf T} = H$ ve $H^2 = I - 4P + 4P^2 = I$ olur. Sonra $P\mathbf{v} = \mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{v})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{v}$ olduğundan $H\mathbf{v} = \mathbf{v} - 2\mathbf{v} = -\mathbf{v}$ bulunur. $\mathbf{v}^{\mathsf T}\mathbf{w} = 0$ ise $P\mathbf{w} = \mathbf{0}$ ve $H\mathbf{w} = \mathbf{w}$ olur.
:::

::: lean prop:orth-householder
:::

Bir yansıma, bir vektörü aynı uzunluktaki herhangi bir vektöre gönderebilir. Ayna, ikisinin tam ortasındaki düzlemdir.

::: proposition prop:orth-householder-target (Verilen bir vektöre yansıma)
$\mathbf{x} \neq \mathbf{y}$, $\mathbb{R}^m$ içinde $\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$ olan vektörler olsun ve $H$, normali $\mathbf{v} = \mathbf{x} - \mathbf{y}$ olan Householder yansıması olsun. O zaman $H\mathbf{x} = \mathbf{y}$ olur.
:::

::: proof
$\lVert \mathbf{x} \rVert^2 = \lVert \mathbf{y} \rVert^2$ olduğundan
$$ \mathbf{v}^{\mathsf T}\mathbf{v} = \lVert \mathbf{x} \rVert^2 - 2\,\mathbf{x}^{\mathsf T}\mathbf{y} + \lVert \mathbf{y} \rVert^2 = 2(\lVert \mathbf{x} \rVert^2 - \mathbf{y}^{\mathsf T}\mathbf{x}) = 2\,\mathbf{v}^{\mathsf T}\mathbf{x} . $$
Böylece $H\mathbf{x} = \mathbf{x} - \mathbf{v}\,(2\mathbf{v}^{\mathsf T}\mathbf{x})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{x} - \mathbf{v} = \mathbf{y}$ olur.
:::

::: lean prop:orth-householder-target
:::

Bir sütunu ilk elemanının altında sıfırlamak için $\mathbf{y} = \alpha\mathbf{e}_1$ alın; burada $\alpha = \pm\lVert \mathbf{x} \rVert$. İki işaret de işe yarar.

::: example ex:orth-reflect-34 (Bir vektör için iki ayna)
$\mathbf{x} = (3, 4)$ olsun, yani $\lVert \mathbf{x} \rVert = 5$. $\mathbf{y} = (5, 0)$ için normal $\mathbf{v} = (-2, 4)$, $\mathbf{v}^{\mathsf T}\mathbf{v} = 20$ olur ve
$$ H = I - \frac{2}{20}\begin{bmatrix} 4 & -8 \\ -8 & 16 \end{bmatrix} = \begin{bmatrix} 0.6 & 0.8 \\ 0.8 & -0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} 1.8 + 3.2 \\ 2.4 - 2.4 \end{bmatrix} = \begin{bmatrix} 5 \\ 0 \end{bmatrix} . $$
$\mathbf{y} = (-5, 0)$ için normal $\mathbf{v} = (8, 4)$, $\mathbf{v}^{\mathsf T}\mathbf{v} = 80$ olur ve
$$ H = I - \frac{2}{80}\begin{bmatrix} 64 & 32 \\ 32 & 16 \end{bmatrix} = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} -5 \\ 0 \end{bmatrix} . $$
@fig:householder-mirror iki aynayı gösteriyor.
:::

::: figure fig:householder-mirror {fig=a1-householder-mirror width=0.95}
$\mathbf{x} = (3, 4)$ vektörünü birinci eksene gönderen iki yansıma. (a) $\mathbf{v} = (-2, 4)$ vektörüne ortogonal ayna, $\mathbf{x}$'i $(5, 0)$'a gönderir. (b) $\mathbf{v} = (8, 4)$ vektörüne ortogonal ayna, $\mathbf{x}$'i $(-5, 0)$'a gönderir. Yarıçapı 5 olan yay, uzunluğun aynı kaldığını gösterir.
:::

Kesin aritmetikte iki seçim de eşit derecede iyidir. Kayan noktalı aritmetikte biri çok daha iyidir. $\mathbf{v} = \mathbf{x} - \alpha\mathbf{e}_1$ vektörünün ilk elemanı $x_1 - \alpha$'dır. $\alpha$, $x_1$ ile aynı işaretliyse ve $\mathbf{x}$ neredeyse $\mathbf{e}_1$ boyunca uzanıyorsa, $x_1$ ile $\alpha$ neredeyse eşittir ve farkları sadeleşme yüzünden basamaklarının çoğunu kaybeder. $\alpha$, $x_1$'in tersi işaretliyse fark aynı işaretli iki sayıyı toplar ve hiçbir şey kaybolmaz. Bu yüzden $\alpha = -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$ alırız. Go dilindeki `Reflector` fonksiyonu bu seçimi yapar.

```go file=examples/A1/qr/householder.go region=reflector
alpha = Norm(x)
if x[0] > 0 {
    alpha = -alpha // alpha has the sign opposite to x_1
}
v = append([]float64(nil), x...)
v[0] -= alpha // v = x - alpha e_1, the normal of the mirror
return v, alpha
```

$\mathbf{x} = (3, 4)$ için $\mathbf{v} = (8, 4)$ ve $\alpha = -5$ döndürür; bu, @fig:householder-mirror içindeki ikinci aynadır.

::: pitfall pit:orth-householder-sign
$\mathbf{x} = (1, 10^{-9})$ alın ve onu $+\lVert \mathbf{x} \rVert\mathbf{e}_1$'e gönderen işareti seçin. Çift duyarlıkta $\lVert \mathbf{x} \rVert = \sqrt{1 + 10^{-18}}$ değeri 1'e yuvarlanır. Bu yüzden hesaplanan $\mathbf{v}$'nin ilk elemanı $1 - 1 = 0$ olur, oysa gerçek değeri yaklaşık $-5 \cdot 10^{-19}$'dur. Hesaplanan $\mathbf{v} = (0, 10^{-9})$ vektörü $\mathbf{e}_2$ boyunca uzanır ve yansıması $\mathbf{x}$'i $(1, 0)$'a değil $(1, -10^{-9})$'a gönderir: 0 olması gereken eleman $10^{-9}$ olur, bu da makinenin yuvarlama hatasının on milyon katıdır. Öbür işaretle $\mathbf{v} = (2, 10^{-9})$ olur ve sonuç son basamağa kadar doğrudur.
:::

## Yansımalarla QR

$A$, $m \ge n$ olmak üzere $m \times n$ boyutlu olsun. İlk yansıma $H_1$, $A$'nın ilk sütununu $\alpha_1\mathbf{e}_1$'e gönderir; böylece $H_1A$'nın ilk elemanının altında sıfırlar bulunur. İkinci yansıma yalnızca $2, \dots, m$ elemanlarına etki eder: normalinin 1. yerinde 0 vardır, bu yüzden 1. satırı korur ve 1. sütunun sıfırlarını korur. 2. sütunu köşegenin altında sıfırlar. $n$ adımdan sonra ($m = n$ ise $n - 1$ adımdan sonra) $R = H_n \cdots H_2H_1A$ matrisi üst üçgendir. Her $H_k$ ortogonaldir ve kendi tersine eşittir, bu yüzden
$$ A = H_1H_2 \cdots H_n R = QR, \qquad Q = H_1H_2 \cdots H_n . $$ {#eq:orth-householder-qr}
Burada $Q$, @prop:orth-matrix-group gereğince ortogonal bir $m \times m$ matristir ve $R$, köşegenin altında sıfırlar olan bir $m \times n$ matristir. $Q$'nun ilk $n$ sütunu ve $R$'nin ilk $n$ satırı, @def:qr-factorization içindeki gibi bir ayrışım verir.

::: algorithm alg:householder-qr (Householder QR)
1. $R \leftarrow A$, $Q \leftarrow I_m$
2. $k = 1, \dots, \min(n, m - 1)$ için:
3. | $\mathbf{x} \leftarrow$ $R$'nin $k$. sütununun $k, \dots, m$ elemanları
4. | $\alpha \leftarrow -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$, $\mathbf{v} \leftarrow \mathbf{x} - \alpha\mathbf{e}_1$
5. | $R$'nin her $j = k, \dots, n$ sütunu için: $k, \dots, m$ elemanlarını, diyelim $\mathbf{r}$'yi, $\mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/\mathbf{v}^{\mathsf T}\mathbf{v}$ ile değiştirin
6. | $Q$'nun her satırı için: $k, \dots, m$ elemanlarını, diyelim $\mathbf{s}^{\mathsf T}$'yi, $\mathbf{s}^{\mathsf T} - 2(\mathbf{s}^{\mathsf T}\mathbf{v})\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$ ile değiştirin
7. $Q$ ve $R$'yi döndürün
:::

5\. adım $H_k$'yi $R$'ye uygular, 6. adım $Q$'yu sağdan $H_k$ ile çarpar; ikisi de $H_k$'yi oluşturmadan yapılır. Go dilindeki `Householder` fonksiyonu bu adımları izler. Go saymaya 0'dan başladığı için döngü `k < n` ve `k < m-1` olduğu sürece çalışır.

```go file=examples/A1/qr/householder.go region=factor
for k := 0; k < n && k < m-1; k++ {
    v, _ := Reflector(Column(r, k)[k:]) // the part of column k on and below the diagonal
    vv := Dot(v, v)
    if vv == 0 {
        continue // that part is already zero
    }
    for j := k; j < n; j++ { // r <- H r, one column at a time
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i-k] * r[i][j]
        }
        for i := k; i < m; i++ {
            r[i][j] -= 2 * s / vv * v[i-k]
        }
    }
    for i := 0; i < m; i++ { // q <- q H, one row at a time
        s := 0.0
        for l := k; l < m; l++ {
            s += q[i][l] * v[l-k]
        }
        for l := k; l < m; l++ {
            q[i][l] -= 2 * s / vv * v[l-k]
        }
    }
}
```

::: example ex:orth-householder-qr (Bir $2 \times 2$ matrisin Householder QR ayrışımı)
$A = \begin{bmatrix} 3 & 1 \\ 4 & 3 \end{bmatrix}$ olsun. 1. sütun $(3, 4)$'tür, bu yüzden $\alpha = -5$ ve $\mathbf{v} = (8, 4)$ olur; $H_1$, @ex:orth-reflect-34 içindeki ikinci matristir. O zaman $H_1(3, 4) = (-5, 0)$ ve $H_1(1, 3) = (-0.6 - 2.4, -0.8 + 1.8) = (-3, 1)$ bulunur:
$$ R = H_1A = \begin{bmatrix} -5 & -3 \\ 0 & 1 \end{bmatrix}, \qquad Q = H_1 = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix} . $$
`Householder` testinin kontrol ettiği sayılar bunlardır. $R$'nin köşegeninde $-5 < 0$ elemanı vardır. $R$'nin 1. satırının ve $Q$'nun 1. sütununun işaretini değiştirin. Bu çarpımı korur, çünkü $D = \operatorname{diag}(-1, 1)$ için $D^2 = I$ ekler. Sonuç $R = \begin{bmatrix} 5 & 3 \\ 0 & 1 \end{bmatrix}$ ve $Q = \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}$ olur. @thm:qr gereğince bu, Gram-Schmidt'in verdiği sonuç olmalıdır ve öyledir: $\mathbf{q}_1 = (3, 4)/5$, $r_{12} = (1, 3) \cdot \mathbf{q}_1 = 3$, $\mathbf{v}_2 = (1, 3) - 3\mathbf{q}_1 = (-0.8, 0.6)$, $r_{22} = 1$.
:::

## Maliyet ve doğruluk

$k$. aşamadaki 5. adım, her eleman için yaklaşık 4 işlemle $m - k + 1$ satırlık ve $n - k + 1$ sütunluk bir blok üzerinde çalışır. $k$ üzerinden toplam, $R$ için yaklaşık $2mn^2 - \tfrac23 n^3$ işlemdir; kare matris için $\tfrac43 n^3$ eder [@trefethenbau1997, Ders 10]. Gram-Schmidt yaklaşık $2mn^2$ işlem harcar. Yani kare matris için Householder daha ucuzdur, satır sayısı sütun sayısından çok büyük olan bir matris için ikisinin maliyeti yaklaşık aynıdır. 6. adım fazladan iştir ve yalnızca $Q^{\mathsf T}\mathbf{b}$'ye ihtiyaç duyan programlar onu atlar: $\mathbf{v}$ vektörlerini saklarlar ve yansımaları $\mathbf{b}$'ye tek tek uygularlar.

Doğruluktaki fark büyüktür. @fig:loss-of-orthogonality, @sec:cost kısmındaki, sütunları doğrusal bağımlıya yakın olan Hilbert matrisleri üzerinde bunu ölçüyor. Her yöntem için $\lVert Q^{\mathsf T}Q - I \rVert$ hesaplanır; bu, elemanların karelerinin toplamının kareköküdür ve sütunlar tam ortonormalse 0'dır. Go testi `TestLossOfOrthogonality` aynısını 10. mertebe için yapar ve klasik Gram-Schmidt için yaklaşık $3.5$, değiştirilmiş Gram-Schmidt için $2.6 \cdot 10^{-4}$, Householder için $2.5 \cdot 10^{-15}$ bulur.

::: figure fig:loss-of-orthogonality {fig=a1-loss-of-orthogonality width=0.75}
$n$. mertebeden Hilbert matrisi için hesaplanan $Q$'nun $\lVert Q^{\mathsf T}Q - I \rVert$ ortogonallik kaybı, 10'un kuvvetleri ölçeğinde. Klasik Gram-Schmidt $n = 7$ olduğunda bütün ortogonalliği kaybeder, değiştirilmiş Gram-Schmidt birkaç basamağı korur, Householder ise her $n$ için hepsini korur.
:::

Her Householder adımı, yuvarlama hatasına kadar ortogonal olan bir matrisle çarpar ve ortogonal matrislerin çarpımı ortogonal kalır. Bu yüzden hesaplanan $Q$, $A$ ne olursa olsun son basamaklara kadar ortogonaldir [@higham2002, Bölüm 19]. $A$'nın sütunları doğrusal bağımlıya yakın olduğunda Gram-Schmidt'in ürettiği sütunlar neredeyse eşit vektörlerin farklarıdır ve onlardaki yuvarlama hatası, geriye kalanla karşılaştırıldığında küçük değildir. Değiştirilmiş Gram-Schmidt, sütunların doğrusal bağımlıya ne kadar yakın olduğuyla orantılı olarak ortogonalliği kaybeder. Klasik Gram-Schmidt bu yakınlığın karesiyle orantılı olarak kaybedebilir. Bölüm 11, “doğrusal bağımlıya yakın” olmayı bir sayıyla, yani koşul sayısıyla ölçer ve normal denklemler ile QR arasında aynı ayrımı gösterir.

$R$'ye ulaşmanın üçüncü bir yolu yansımalar yerine dönmeler kullanır. İki koordinatın düzlemindeki bir dönme, yani Givens dönmesi, her seferinde bir elemanı sıfırlar. Dolu bir matris için daha pahalıdır ama $A$'nın köşegen altında az sayıda sıfırdan farklı elemanı varsa tercih edilen yöntemdir.

::: pitfall pit:orth-householder-form-h
$H$'yi hiçbir zaman $m \times m$ boyutlu bir matris olarak oluşturmayın. $H\mathbf{r} = \mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/(\mathbf{v}^{\mathsf T}\mathbf{v})$ çarpımı yaklaşık $4m$ işlem alır. $H$'yi oluşturup onunla çarpmak ise her sütun için $m^2$ bellek ve $2m^2$ işlem ister.
:::

::: check chk:householder
1. $(0, 1)$'i $(1, 0)$'a gönderen Householder yansımasını bulun ve aynasını betimleyin.
2. $\mathbf{x} = (-3, 4)$ için `Reflector` hangi $\mathbf{v}$'yi döndürür ve yansıma $\mathbf{x}$'i nereye gönderir?
3. QR sürecinin ikinci yansıması, birincinin 1. sütunda oluşturduğu sıfırları neden korur?
:::
