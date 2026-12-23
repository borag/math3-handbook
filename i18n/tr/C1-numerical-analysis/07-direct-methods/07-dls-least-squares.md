---
title: En küçük kareler problemleri
source: content/C1-numerical-analysis/07-direct-methods/07-dls-least-squares.md
source_hash: "8d99ff4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim aralık $[0, 1]$ üzerinde eşit aralıklı 50 değere derecesi 9 olan bir polinom uyduralım. Değerler $p(t) = 1 + t + \dots + t^{9}$ polinomundan alınsın, böylece kesin katsayıların hepsi 1 olur ve uyum kesindir. Normal denklemler ve Cholesky ile çözülünce hesaplanan katsayıların hatası $1.5 \cdot 10^{-4}$ olur. Householder QR ile çözülünce hata $1.8 \cdot 10^{-10}$ olur. İki yöntem de çözdükleri sistem için geriye doğru kararlıdır, bu yüzden altı basamaklık fark sistemlerin kendisinden gelmelidir. Bu kısım farkı açıklar ve ne zaman önem taşıdığını gösterir.

## Problemi çözmenin iki yolu

$A$, $m \times n$ boyutunda olsun; $m \ge n$ olsun ve rankı $n$ olsun. [[least-squares-solution|En küçük kareler çözümü]], $\lVert Ax - b \rVert_2$ değerini en küçük yapar. @thm:normal-equations gereğince bu çözüm, $A^{\mathsf T} A x = A^{\mathsf T} b$ ile verilen [[normal-equations|normal denklemleri]] sağlar. $A^{\mathsf T} A$ matrisi simetrik pozitif tanımlıdır, bu yüzden Cholesky uygulanabilir: simetrisinden yararlanarak $A^{\mathsf T} A$ matrisini $mn^{2}$ flopta oluşturun ve $\frac{1}{3} n^{3}$ flopta ayrıştırın.

Öbür yol, $A = QR$ [[qr-factorization|QR ayrışımını]] [[householder-reflection|Householder yansımaları]] ile hesaplar (@alg:householder-qr). $Q$ ortogonal olduğu için $\lVert Ax - b \rVert_2 = \lVert Rx - Q^{\mathsf T} b \rVert_2$ olur. Minimum, $R_1 x = c_1$ üçgen sisteminin çözümünde elde edilir. Burada $R_1$, $R$ matrisinin üstteki $n \times n$ bloğudur ve $c_1$, $Q^{\mathsf T} b$ vektörünün ilk $n$ elemanıdır. Go fonksiyonu `LeastSquares` yansımaları genişletilmiş $[A \; b]$ matrisine uygular, bu yüzden $Q$ matrisini hiç oluşturmaz:

```go file=examples/C1/linsys/linsys.go region=householder-ls
for k := 0; k < n; k++ {
    norm := 0.0
    for i := k; i < m; i++ {
        norm = math.Hypot(norm, a[i][k])
    }
    if a[k][k] > 0 { // map column k to -sign(a_kk)||x|| e_k: no cancellation in v_k
        norm = -norm
    }
    vv := 0.0
    for i := k; i < m; i++ {
        v[i] = a[i][k]
        vv += v[i] * v[i]
    }
    vv += -2*v[k]*norm + norm*norm
    v[k] -= norm
    for j := k; j <= n; j++ { // apply I - 2vv^T/(v^Tv) to column j of [A b]
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i] * a[i][j]
        }
        s *= 2 / vv
        for i := k; i < m; i++ {
            a[i][j] -= s * v[i]
        }
    }
}
x := make([]float64, n)
for i := range x {
    x[i] = a[i][n] // the first n entries of Q^T b
}
BackSub(a[:n], x) // Rx = (Q^T b)_{1..n}
```

Maliyet $2mn^{2} - \frac{2}{3} n^{3}$ floptur. Bu, $m \gg n$ olduğunda normal denklemlerin maliyetinin yaklaşık iki katıdır. @prop:nla-householder-stable gereğince hesaplanan $\hat{x}$, her sütun için $\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$ koşulunu sağlayan bir $A + \Delta A$ matrisi ve biraz değişmiş bir $b$ için kesin en küçük kareler çözümüdür [@higham2002, Bölüm 20].

## Koşul sayısının karesi

Tam ranklı bir matris için $\kappa_2(A) = \sigma_1 / \sigma_n$ kullanırız. Bu, en büyük ve en küçük [[singular-value|tekil değerlerin]] oranıdır. Kare bir matris için bu, 2-normundaki [[condition-number|koşul sayısıdır]].

::: proposition prop:dls-normal-equations-condition (Normal denklemlerin koşulu) {lean="none: Mathlib has no singular values of a rectangular matrix, so no condition number kappa_2"}
$A$, rankı $n$ olan $m \times n$ boyutunda bir matris ise $\kappa_2(A^{\mathsf T} A) = \kappa_2(A)^{2}$ olur.
:::

::: proof
$A = U \Sigma V^{\mathsf T}$ [[svd|tekil değer ayrışımını]] yazın. Burada $\Sigma$, köşegeninde $\sigma_1 \ge \dots \ge \sigma_n > 0$ bulunan $m \times n$ boyutunda bir matristir. O zaman $A^{\mathsf T} A = V (\Sigma^{\mathsf T} \Sigma) V^{\mathsf T}$ olur ve $\Sigma^{\mathsf T} \Sigma = \operatorname{diag}(\sigma_1^{2}, \dots, \sigma_n^{2})$ eşitliği geçerlidir. Bu, simetrik $A^{\mathsf T} A$ matrisinin ortogonal bir köşegenleştirmesidir, bu yüzden tekil değerleri $\sigma_i^{2}$ olur ve $\kappa_2(A^{\mathsf T} A) = \sigma_1^{2} / \sigma_n^{2}$ bulunur.
:::

Normal denklemlerde $A^{\mathsf T} A$ ve $A^{\mathsf T} b$ oluşturulurken ve Cholesky sırasında ortaya çıkan yuvarlama hataları $u$ büyüklüğünde bağıl hatalardır. Bu yüzden @thm:man-perturbation gereğince hesaplanan çözümün bağıl hatası, veri kesin olarak uysa bile $\kappa_2(A)^{2} u$ büyüklüğündedir. Householder QR bu durumda $\kappa_2(A) u$ büyüklüğünde bir hata verir. Yukarıdaki örnekte derece 9 için $\kappa_2(A) \approx 3.6 \cdot 10^{6}$ olur, dolayısıyla $\kappa_2(A) u \approx 4 \cdot 10^{-10}$ ve $\kappa_2(A)^{2} u \approx 1.4 \cdot 10^{-3}$ bulunur. İki hata da bu büyüklüklerde ya da bunların altındadır.

@fig:dls-least-squares, 14'e kadar bütün dereceler için iki hatayı gösterir. 10'un kuvvetleri ölçeğinde vurgu rengindeki çizgi, koşul sayısının karesinin öngördüğü gibi siyah çizgiden yaklaşık iki kat hızlı yükselir. $d = 12$ için $\kappa_2(A) \approx 6.8 \cdot 10^{8}$ ve $\kappa_2(A)^{2} \approx 4.6 \cdot 10^{17}$ değeri $1/u$ değerinin yaklaşık 50 katıdır. Bu yüzden hesaplanan $A^{\mathsf T} A$ pozitif tanımlı olmaz ve Cholesky başarısız olur, QR ise hâlâ 7 doğru basamak verir.

::: figure fig:dls-least-squares {fig=c1-dls-least-squares width=0.9}
$[0, 1]$ aralığının eşit aralıklı 50 noktasında, tek terimli tabanda $1 + t + \dots + t^{d}$ polinomuna yapılan en küçük kareler uyumunda katsayı hatalarının en büyüğü, $d$ derecesine göre ve 10'un kuvvetleri ölçeğinde. Siyah: Householder QR. Vurgulu: Cholesky ile normal denklemler. $\kappa_2(A)^{2} u$ değerinin 50 ya da daha büyük olduğu $d = 12$ ve sonrasında Cholesky pozitif olmayan bir pivotla karşılaşır. Üstteki içi boş noktalar bu başarısızlıkları işaretler.
:::

Karşı örnek: $A$ kullanılan duyarlık için iyi koşullu olsa da normal denklemler başarısız olabilir. Läuchli matrisini alın [@lauchli1961]:
$$ A = \begin{pmatrix} 1 & 1 \\ \epsilon & 0 \\ 0 & \epsilon \end{pmatrix} , \qquad A^{\mathsf T} A = \begin{pmatrix} 1 + \epsilon^{2} & 1 \\ 1 & 1 + \epsilon^{2} \end{pmatrix} . $$
$\epsilon = 10^{-9}$ için $A$ matrisinin rankı 2'dir ve $\kappa_2(A) \approx 1.4 \cdot 10^{9}$ olur, bu yüzden QR problemi yaklaşık 7 doğru basamakla çözer. Ama $\epsilon^{2} = 10^{-18}$ değeri $u$ değerinin altındadır, dolayısıyla $\operatorname{fl}(1 + \epsilon^{2}) = 1$ olur ve hesaplanan $A^{\mathsf T} A$ matrisi bütün elemanları 1 olan tekil matristir. $A$ içindeki bilgi, daha hiçbir denklem çözülmeden, çarpımlar oluşturulurken kaybolmuştur.

## Artık büyük olduğunda

Koşul sayısının karesi yalnızca normal denklemlerin bir kusuru değildir. Uyum kötü olduğunda en küçük kareler probleminin kendisi daha duyarlıdır. $A$ matrisinde $\epsilon$ bağıl büyüklüğündeki bir değişiklik, çözümü şu mertebede bir bağıl miktarda değiştirir:
$$ \epsilon \left( \kappa_2(A) + \kappa_2(A)^{2} \frac{\lVert r \rVert_2}{\lVert A \rVert_2 \lVert x \rVert_2} \right) , $$
burada $r = b - Ax$, çözümdeki artıktır [@bjorck1996, Bölüm 1]. Artık küçük olduğunda ilk terim baskındır ve QR daha iyidir: normal denklemlerin hatası QR'ninkinin $\kappa_2(A)$ katı büyüklüğündedir. Artık büyük olduğunda her yöntemde $\kappa^{2}$ terimi vardır ve normal denklemler çok az şey kaybeder. Normal denklemler ayrıca daha hızlıdır ve $\kappa_2(A)$ küçük olduğunda, örneğin $10^{3}$'ün altında olduğunda, tercih edilen yöntemdir, çünkü o zaman $\kappa_2(A)^{2} u$ hâlâ küçüktür.

::: pitfall pit:dls-monomials
$[0, 1]$ üzerindeki $1, t, \dots, t^{d}$ tek terimlileri kötü koşullu bir taban oluşturur: @fig:dls-least-squares içinde $\kappa_2(A)$, derece 1 arttıkça yaklaşık 6 katına çıkar. Hiçbir çözücü bunu düzeltemez. Yüksek dereceli uyumlar için [[orthogonal-polynomial|ortogonal polinomlardan]] ya da Chebyshev polinomlarından oluşan bir taban kullanın (@sec:bap-least-squares).
:::

::: check chk:dls-least-squares
1. $\kappa_2(A) = 10^{5}$ ise, artığı küçük olan veriler için çift duyarlıkta normal denklemler ve Householder QR yaklaşık kaç doğru basamak verir?
2. `LeastSquares` neden $Q$ matrisini oluşturmak yerine yansımaları $[A \; b]$ matrisine uygular?
3. Läuchli matrisinin hesaplanan $A^{\mathsf T} A$ matrisi hangi $\epsilon$ değerleri için tam olarak tekil olur?
:::
