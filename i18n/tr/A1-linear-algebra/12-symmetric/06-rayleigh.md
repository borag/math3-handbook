---
title: Rayleigh bölümü ve Jacobi yöntemi
source: content/A1-linear-algebra/12-symmetric/06-rayleigh.md
source_hash: "65633ff0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{x}^{\mathsf T}A\mathbf{x}$ enerjisi, $\mathbf{x}$'in uzunluğuyla birlikte büyür: $\mathbf{x}$'i iki katına çıkarmak enerjiyi 4 ile çarpar. Uzunluğun karesine bölerseniz geriye kalan yalnızca $\mathbf{x}$'in yönüne bağlıdır.

::: definition def:rayleigh-quotient (Rayleigh bölümü)
Simetrik bir $A$ matrisinin $\mathbf{x} \neq \mathbf{0}$ vektöründeki **Rayleigh bölümü** (Rayleigh quotient) şu sayıdır:
$$ R(\mathbf{x}) = \frac{\mathbf{x}^{\mathsf T}A\mathbf{x}}{\mathbf{x}^{\mathsf T}\mathbf{x}} . $$
:::

::: lean def:rayleigh-quotient
:::

Bir özvektörde $A\mathbf{q} = \lambda\mathbf{q}$ olduğundan $R(\mathbf{q}) = \lambda\,\mathbf{q}^{\mathsf T}\mathbf{q}/\mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$ bulunur. Özvektörlerin arasında $R$, özdeğerler arasındaki değerleri alır.

::: theorem thm:rayleigh (Rayleigh)
$A$ simetrik olsun. Özdeğerleri $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$, ortonormal özvektörleri $\mathbf{q}_1, \dots, \mathbf{q}_n$ olsun. Her $\mathbf{x} \neq \mathbf{0}$ için
$$ \lambda_n \le R(\mathbf{x}) \le \lambda_1 . $$
En büyük değer $\lambda_1$, $\mathbf{x} = \mathbf{q}_1$ için, en küçük değer $\lambda_n$ ise $\mathbf{x} = \mathbf{q}_n$ için alınır.
:::

::: proof
$\mathbf{y} = Q^{\mathsf T}\mathbf{x}$ alalım. @cor:principal-axes sonucundan $\mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_k \lambda_ky_k^2$ olur. $Q$ uzunlukları koruduğu için $\mathbf{x}^{\mathsf T}\mathbf{x} = \mathbf{y}^{\mathsf T}\mathbf{y} = \sum_k y_k^2$ olur. Böylece
$$ R(\mathbf{x}) = \frac{\lambda_1y_1^2 + \dots + \lambda_ny_n^2}{y_1^2 + \dots + y_n^2} , $$
bu da özdeğerlerin ağırlıklı ortalamasıdır. Ağırlıklar $y_k^2 \ge 0$ değerleridir ve en az biri 0'dan farklıdır. Bir ortalama, ortalaması alınan sayıların en küçüğü ile en büyüğü arasındadır. $\mathbf{x} = \mathbf{q}_1$ için $\mathbf{y}$ vektörü $\mathbf{e}_1$ olur ve $R = \lambda_1$ çıkar. $\mathbf{q}_n$ için $R = \lambda_n$ çıkar.
:::

::: lean thm:rayleigh
:::

Teorem, en büyük özdeğeri bir maksimum probleminin cevabına çevirir: $\lambda_1$, bir birim vektörün en büyük enerjisidir. Birim küre üzerinde $R$, enerjinin kendisidir. @fig:rayleigh-sphere, $A = \operatorname{diag}(3, 2, 1)$ için küreyi $R$ değerine göre renklendiriyor. En koyu noktalar $\pm\mathbf{e}_1$, en açık noktalar $\pm\mathbf{e}_3$ noktalarıdır. $\mathbf{e}_2$ noktasında Rayleigh bölümü ne maksimum ne de minimumdur: $\mathbf{e}_1$ yönünde artar, $\mathbf{e}_3$ yönünde azalır. Ortadaki özdeğer bir eyer değeridir ve ona bir maksimum ile bir minimumu birlikte kullanarak nasıl ulaşılacağını @exr:sym-courant-fischer gösterir.

::: figure fig:rayleigh-sphere {fig=a1-rayleigh-sphere width=0.5}
$A = \operatorname{diag}(3, 2, 1)$ matrisinin $3x^2 + 2y^2 + z^2$ Rayleigh bölümü, birim küre üzerinde; büyük değerler daha koyu. En büyük değer $\mathbf{e}_1$ özvektöründe, en küçük değer $\mathbf{e}_3$ özvektöründe alınır; $\mathbf{e}_2$ noktasında bir eyer vardır.
:::

Teorem, elimizde hiçbir özvektör olmadan özdeğerler için sınırlar verir. Her vektör, $\lambda_1$ için bir alt sınır ve $\lambda_n$ için bir üst sınır verir. @ex:sym-second-difference içindeki $K$ matrisi için $\mathbf{x} = (1, 1, 1)$ vektörü $R = (2 + 2 + 2 - 2 - 2)/3 = \tfrac23$ verir. Böylece $\lambda_3 \le 0.667$ olur ve gerçek değer $2 - \sqrt2 \approx 0.586$'dır. Köşegen elemanlar $R(\mathbf{e}_i) = a_{ii}$ değerleridir, bu yüzden her köşegen eleman $\lambda_n$ ile $\lambda_1$ arasındadır.

Rayleigh bölümü, kaba bir vektörden bile iyi bir tahmin verir. $\mathbf{x} = \mathbf{q}_1 + \varepsilon\mathbf{w}$ olsun; burada $\mathbf{w}$, $\mathbf{q}_1$'e ortogonal bir birim vektördür. O zaman $\mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1 + \varepsilon^2\mathbf{w}^{\mathsf T}A\mathbf{w}$ olur, çünkü çapraz terimler $2\varepsilon\,\mathbf{w}^{\mathsf T}A\mathbf{q}_1 = 2\varepsilon\lambda_1\,\mathbf{w} \cdot \mathbf{q}_1 = 0$ eder. Ayrıca $\mathbf{x}^{\mathsf T}\mathbf{x} = 1 + \varepsilon^2$ olur. Böylece şu bulunur:
$$ R(\mathbf{x}) - \lambda_1 = \frac{\varepsilon^2\,(R(\mathbf{w}) - \lambda_1)}{1 + \varepsilon^2} . $$
Vektördeki $\varepsilon$ hatası, özdeğerde $\varepsilon^2$ mertebesinde bir hata verir: 3 basamağı doğru bir vektör, yaklaşık 6 basamağı doğru bir özdeğer verir.

## Jacobi yöntemi

1846'da Jacobi, gezegenlerin yörüngelerinden gelen simetrik matrislerin özdeğerlerini bir dönme dizisiyle hesapladı [@jacobi1846]. Her dönme, $p < q$ olan iki koordinatın düzleminde etki eder ve $a_{pq}$ elemanını sıfır yapar. $J$ dönme matrisi, dört eleman dışında birim matristir:
$$ j_{pp} = j_{qq} = c , \qquad j_{pq} = s , \qquad j_{qp} = -s , \qquad c^2 + s^2 = 1 , $$
ve yöntem $A$ yerine $J^{\mathsf T}AJ$ matrisini alır; bu matris aynı özdeğerlere sahiptir ve yine simetriktir. $(p, q)$ konumundaki yeni eleman $cs(a_{pp} - a_{qq}) + (c^2 - s^2)a_{pq}$ olur. $c^2a_{pq}$ ile bölün ve $t = s/c$, $\tau = (a_{qq} - a_{pp})/(2a_{pq})$ yazın. Eleman şu durumda sıfırdır:
$$ t^2 + 2\tau t - 1 = 0 , \qquad t = \frac{\operatorname{sign}\tau}{|\tau| + \sqrt{\tau^2 + 1}} , $$ {#eq:jacobi-angle}
yani $t$, büyüklüğü daha küçük olan köktür; bu kök dönmenin açısını en çok $45^\circ$ tutar. Sonra $c = 1/\sqrt{t^2 + 1}$ ve $s = tc$ olur.

$\operatorname{off}(A)$, köşegen dışındaki elemanların karelerinin toplamının karekökü olsun. Bir dönme yalnızca $p$ ve $q$ numaralı satır ve sütunları değiştirir. $\begin{bmatrix} a_{pp} & a_{pq} \\ a_{pq} & a_{qq} \end{bmatrix}$ biçimindeki $2 \times 2$ köşe, aynı özdeğerlerle köşegen olur. Bu yüzden @eq:sym-sum-squares gereğince köşegeninin kareler toplamı $2a_{pq}^2$ artar. Özdeğerleri değişmediği için bütün matris de kareler toplamını korur; bu da @eq:sym-sum-squares sonucudur. Böylece her dönme $\operatorname{off}(A)^2$ değerini tam olarak $2a_{pq}^2$ kadar düşürür. Sonraki dönmeler bazı sıfırları yeniden sıfırdan farklı yapar, ama $\operatorname{off}(A)$ her adımda azalır ve 0'a yaklaşır. Köşegen özdeğerlere yaklaşır, dönmelerin çarpımı da özvektörlerin $Q$ matrisine yaklaşır.

::: algorithm alg:jacobi-eigen (Döngüsel Jacobi yöntemi)
1. $V = I$ olsun
2. $\operatorname{off}(A)$ toleranstan büyük olduğu sürece
3. | her $p < q$ çifti için, satır satır
4. | | $a_{pq} \neq 0$ ise @eq:jacobi-angle ile $c$ ve $s$ değerlerini bulun
5. | | $A$ yerine $J^{\mathsf T}AJ$ matrisini, $V$ yerine $VJ$ matrisini koyun
6. $A$'nın köşegenini ve $V$'yi döndürün
:::

Bütün çiftlerden bir kez geçmeye [tarama]{.idx} denir. Go'daki dönme, $J$'yi oluşturmadan $A$'nın iki sütununu ve sonra iki satırını, $V$'nin de iki sütununu değiştirir. Bunun maliyeti yaklaşık $12n$ çarpmadır.

```go file=examples/A1/jacobi/jacobi.go region=rotation
if a[p][q] == 0 {
    return
}
theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // tan of the angle
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range a { // columns p and q of a J
    akp, akq := a[k][p], a[k][q]
    a[k][p], a[k][q] = c*akp-s*akq, s*akp+c*akq
}
for k := range a { // rows p and q of J^T (a J)
    apk, aqk := a[p][k], a[q][k]
    a[p][k], a[q][k] = c*apk-s*aqk, s*apk+c*aqk
}
a[p][q], a[q][p] = 0, 0 // zero in exact arithmetic
for k := range v {      // the eigenvectors collect the rotations
    vkp, vkq := v[k][p], v[k][q]
    v[k][p], v[k][q] = c*vkp-s*vkq, s*vkp+c*vkq
}
```

Taramalar, köşegen dışındaki kısım matrisin büyüklüğü yanında ihmal edilebilir olana kadar tekrarlanır:

```go file=examples/A1/jacobi/jacobi.go region=sweep
n := len(a0)
a := clone(a0)
v = make(Matrix, n)
for i := range v {
    v[i] = make([]float64, n)
    v[i][i] = 1
}
size := 0.0
for i := range a {
    for j := range a[i] {
        size += a[i][j] * a[i][j]
    }
}
size = math.Sqrt(size)
for sweeps = 0; sweeps < 30 && Off(a) > tol*size; sweeps++ {
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            rotate(a, v, p, q)
        }
    }
}
vals = make([]float64, n)
for i := range vals {
    vals[i] = a[i][i]
}
return vals, v, sweeps
```

@fig:jacobi-sweeps iki rastgele matris için $\operatorname{off}(A)$ değerini izliyor. İlk taramalarda ilerleme yavaştır. Sonra büyüklük hızla düşer: köşegen dışındaki elemanlar küçüldükten sonra her tarama bu büyüklüğün yaklaşık karesini alır, bu yüzden doğru basamak sayısı bir taramadan ötekine iki katına çıkar. Paketin testleri, mertebesi 50 olan rastgele bir simetrik matris için $A = V\Lambda V^{\mathsf T}$ ve $V^{\mathsf T}V = I$ eşitliklerini kontrol eder. Bu matris için $\operatorname{off}(A)$ değerini $A$'nın büyüklüğünün $10^{-15}$ katının altına indirmek 8 tarama ister.

::: figure fig:jacobi-sweeps {fig=a1-jacobi-sweeps width=0.8}
Mertebesi 10 (kesikli) ve 50 (sürekli) olan rastgele simetrik matrisler için döngüsel Jacobi yönteminin her taramasından sonra $\operatorname{off}(A)/\operatorname{off}(A_0)$ değerinin $\log_{10}$'u. Son noktadan sonra hesaplanan değer tam olarak 0'dır ve noktalı oklarla gösterilmiştir: köşegen dışında kalan elemanlar yuvarlamada kaybolur.
:::

Bir taramada yaklaşık $n^2/2$ dönme vardır ve maliyeti yaklaşık $6n^3$ çarpmadır. Bir matris için 6 ile 10 arasında tarama gerekir. Büyük matrisler için yazılan programlar daha hızlı bir yöntem kullanır: önce $A$'yı ortogonal adımlarla üç köşegenli bir matrise indirger, sonra bu matris üzerinde QR algoritmasını çalıştırır [@trefethenbau1997, Ders 26-29]. Jacobi yöntemi kullanılmaya devam eder, çünkü programlaması kısadır ve paralel çalışmaya uygundur: ayrık koordinat çiftlerindeki dönmeler aynı anda çalışabilir.

::: check chk:sym-rayleigh
1. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ için $R(\mathbf{x})$ değerini $\mathbf{x} = (1, 0)$, $(1, 1)$ ve $(1, -1)$ noktalarında hesaplayın. Hangi değerler özdeğerdir?
2. @ex:sym-three-eigen içindeki matrisin en büyük özdeğeri için bir alt sınır bulmak üzere $\mathbf{x} = (1, 1, 1)$ vektörünü kullanın. Bu sınır keskin mi?
3. $\begin{bmatrix} 3 & 2 \\ 2 & 0 \end{bmatrix}$ matrisine bir Jacobi dönmesi uygulanıyor. $c$ ve $s$ değerlerini hesaplamadan sonuç nedir?
:::
