---
title: Kuvvet yöntemi
source: content/A1-linear-algebra/08-eigenvalues/08-power-method.md
source_hash: "75594b9f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2 \times 2$ ya da $3 \times 3$ bir matris için karakteristik polinomu ve köklerini elle bulabilirsiniz. Bir uygulamadan gelen matrisin binlerce ya da milyonlarca satırı olabilir ve @rem:eig-no-formula polinomun bu iş için neden yanlış bir araç olduğunu açıklar. Ama @sec:diagonalization daha basit bir olguyu göstermişti: bir vektörü $A$ ile tekrar tekrar çarptığınızda, vektörün yönü büyüklüğü en fazla olan özdeğerin özvektörüne doğru döner. Bir bilgisayar $A$ ile çarpmada hızlıdır. O hâlde çarpın ve yöne bakın.

$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ ve $\mathbf{x}_0 = (1, 0)$ ile başlayın:
$$ A\mathbf{x}_0 = (4, 2), \quad A^2\mathbf{x}_0 = (18, 14), \quad A^3\mathbf{x}_0 = (86, 78), \quad A^4\mathbf{x}_0 = (422, 406) . $$
Elemanların oranı $0.5$, $0.78$, $0.91$, $0.96$ olur ve $(1, 1)$ özvektörünün oranı olan 1'e yaklaşır. Her yeni vektör bir öncekinin yaklaşık 5 katıdır ve 5 özdeğerdir. Bu kısım gözlemi bir yönteme dönüştürür ve yöntemin ne zaman işlediğini ispatlar.

## Yöntem

$A^k\mathbf{x}_0$ vektörünün elemanları $5^k$ gibi büyür ve büyük $k$ için bilgisayarın sayı sınırlarını aşar. Yalnızca yön önemlidir, bu yüzden her adımda bir sayıya böleriz. Basit bir seçim, büyüklüğü en fazla olan elemandır. Özdeğeri okumak için özvektörlerde tam sonuç veren bir oran kullanırız.

::: definition def:eig-rayleigh (Rayleigh bölümü)
$n \times n$ bir $A$ matrisinin sıfırdan farklı bir $\mathbf{x}$ vektöründeki [Rayleigh bölümü]{.idx} şudur:
$$ R(\mathbf{x}) = \frac{\mathbf{x} \cdot A\mathbf{x}}{\mathbf{x} \cdot \mathbf{x}} . $$ {#eq:eig-rayleigh}
$A\mathbf{x} = \lambda\mathbf{x}$ ise $R(\mathbf{x}) = \lambda(\mathbf{x} \cdot \mathbf{x})/(\mathbf{x} \cdot \mathbf{x}) = \lambda$ olur. Ayrıca $c \neq 0$ olan her sayı için $R(c\mathbf{x}) = R(\mathbf{x})$ olur.
:::

::: lean def:eig-rayleigh
:::

Bölüm 12, bu $R$ oranını simetrik matrisler için inceler (@def:rayleigh-quotient). Orada bu oranın daha fazla yapısı vardır.

::: algorithm alg:power-method (Kuvvet yöntemi)
1. bir $\mathbf{x}_0 \neq \mathbf{0}$ başlangıcı seçin
2. $k = 0, 1, 2, \dots$ için, tahminler değişmeyi bırakana kadar:
3. $\quad \mathbf{y} \gets A\mathbf{x}_k$
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y} / m$; burada $m$, $\mathbf{y}$ elemanlarının en büyük büyüklüğüdür
5. özvektör olarak $\mathbf{x}_k$ vektörünü, özdeğer olarak $R(\mathbf{x}_k)$ değerini döndürün
:::

Ölçekleme yönü değiştirmez, bu yüzden $\mathbf{x}_k$, $A^k\mathbf{x}_0$ vektörünün pozitif bir katıdır. Go ile:

```go file=examples/A1/eigen/power.go region=iterate
x = append([]float64(nil), x...)
for range k {
    x = scale(mulVec(a, x)) // x <- Ax, divided by its largest entry
}
return x, Rayleigh(a, x)
```

```go file=examples/A1/eigen/power.go region=rayleigh
ax := mulVec(a, x)
return dot(x, ax) / dot(x, x)
```

::: example ex:eig-power-table ($A$ için kuvvet yöntemi)
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ ve $\mathbf{x}_0 = (1, 0)$ için $\mathbf{x}_k$ vektörlerinin ilk elemanı 1'dir. İkinci elemanları ve Rayleigh bölümleri şöyledir:

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| $\mathbf{x}_k$ vektörünün ikinci elemanı | 0 | 0.5 | 0.7778 | 0.9070 | 0.9621 | 0.9847 | 0.9939 |
| $R(\mathbf{x}_k)$ | 4 | 5 | 5.0769 | 5.0415 | 5.0182 | 5.0075 | 5.0030 |

$1 - (\text{ikinci eleman})$ hatası $0.5, 0.222, 0.093, 0.038, 0.015, 0.006$ olur. Her hata bir öncekinin yaklaşık $0.4$ katıdır ve $0.4 = 2/5$ iki özdeğerin oranıdır. @fig:power-method yönleri gösteriyor.
:::

::: figure fig:power-method {fig=a1-power-method width=0.7}
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için $\mathbf{x}_0 = (1, 0)$ başlangıcından kuvvet yönteminin ilk yinelemeleri, birim vektörler olarak çizilmiştir. Yinelemeler 5 özdeğerinin özdoğrusuna (vurgu renginde) doğru döner ve ona olan açı her adımda yaklaşık $2/5$ katına iner. 2 özdeğerinin özdoğrusu kesik çizgiyle gösterilmiştir.
:::

## Neden işler

::: proposition prop:power-method (Kuvvet yönteminin yakınsaması)
$A$, $\mathbf{v}_1, \dots, \mathbf{v}_n$ özvektörlerinden oluşan bir tabanı ve gerçek $\lambda_1, \dots, \lambda_n$ özdeğerleri olan $n \times n$ bir matris olsun; özdeğerler şöyle sıralansın:
$$ |\lambda_1| > |\lambda_2| \ge |\lambda_3| \ge \dots \ge |\lambda_n| . $$
$\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ ve $c_1 \neq 0$ olsun. O zaman
$$ \frac{A^k\mathbf{x}_0}{c_1\lambda_1^k} = \mathbf{v}_1 + \mathbf{e}_k , \qquad \|\mathbf{e}_k\| \le K \left|\frac{\lambda_2}{\lambda_1}\right|^k , $$ {#eq:eig-power-error}
olur. Burada $K = \sum_{i \ge 2} |c_i/c_1|\,\|\mathbf{v}_i\|$ sayısı $k$'ye bağlı değildir. Böylece $A^k\mathbf{x}_0$ vektörünün yönü $\mathbf{v}_1$ yönüne yaklaşır ve $k \to \infty$ iken $R(A^k\mathbf{x}_0) \to \lambda_1$ olur.
:::

::: proof
$|\lambda_1| > |\lambda_2|$ koşulu $\lambda_1 \neq 0$ verir. @prop:eig-recurrence gereğince
$$ A^k\mathbf{x}_0 = c_1\lambda_1^k\mathbf{v}_1 + \sum_{i \ge 2} c_i\lambda_i^k\mathbf{v}_i = c_1\lambda_1^k\Big(\mathbf{v}_1 + \sum_{i \ge 2} \frac{c_i}{c_1}\Big(\frac{\lambda_i}{\lambda_1}\Big)^k\mathbf{v}_i\Big) . $$
Bu, $\mathbf{e}_k$ son toplama eşit olacak biçimde @eq:eig-power-error ifadesidir. Üçgen eşitsizliğinden ve $i \ge 2$ için $|\lambda_i| \le |\lambda_2|$ olmasından
$$ \|\mathbf{e}_k\| \le \sum_{i \ge 2} \Big|\frac{c_i}{c_1}\Big|\,\Big|\frac{\lambda_i}{\lambda_1}\Big|^k\|\mathbf{v}_i\| \le K\Big|\frac{\lambda_2}{\lambda_1}\Big|^k . $$
$|\lambda_2/\lambda_1| < 1$ olduğundan sınır 0'a gider, dolayısıyla $\mathbf{e}_k \to \mathbf{0}$ olur.

Oran için: $R$, argümanı sıfırdan farklı bir sayıyla çarpıldığında değişmez, bu yüzden $R(A^k\mathbf{x}_0) = R(\mathbf{v}_1 + \mathbf{e}_k)$ olur. $R(\mathbf{v}_1 + \mathbf{e}_k)$ ifadesinin payı ve paydası, $\mathbf{v}_1 + \mathbf{e}_k$ elemanlarının çarpımlarının toplamlarıdır, bu yüzden $\mathbf{v}_1 \cdot A\mathbf{v}_1$ ve $\mathbf{v}_1 \cdot \mathbf{v}_1 \neq 0$ değerlerine yaklaşırlar. Oranları $R(\mathbf{v}_1) = \lambda_1$ değerine yaklaşır.
:::

::: lean prop:power-method
:::

İspat hızı da verir. Hata her adımda $|\lambda_2/\lambda_1|$ çarpanıyla küçülür. En büyük iki özdeğer büyüklükçe birbirine yakınsa yöntem yavaştır. @fig:power-convergence üç matrisi karşılaştırıyor.

::: figure fig:power-convergence {fig=a1-power-convergence width=0.8}
Üç matris için $\mathbf{x}_k/\|\mathbf{x}_k\|$ vektöründen en büyük özdeğere ait en yakın birim özvektöre olan uzaklık, 10'un kuvvetleri ölçeğinde. Bu bölümün $A$ matrisi için oran $|\lambda_2/\lambda_1| = 0.4$, @ex:eig-three-by-three içindeki $B$ matrisi için $0.5$, 1 ve 0.9 özdeğerlerine sahip $G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$ için $0.9$'dur. Her çizgi $\log_{10}|\lambda_2/\lambda_1|$ eğimiyle düşer.
:::

::: example ex:eig-power-fail (Bir karşı örnek)
$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisinin özdeğerleri 1 ve $-1$'dir ve büyüklükleri aynıdır. $\mathbf{x}_0 = (1, 0)$ başlangıcından yöntem $(0, 1), (1, 0), (0, 1), \dots$ verir ve hiç durulmaz. $|\lambda_1| > |\lambda_2|$ hipotezi sağlanmaz. @ex:eig-real-form içindeki dönme-ölçekleme matrisinde en büyük iki özdeğer aynı modüle sahip bir eşlenik çifttir ve yinelemeler sonsuza kadar döner.
:::

## Ters yineleme

Kuvvet yöntemi yalnızca büyüklüğü en fazla olan özdeğeri bulur. Başka bir özdeğeri bulmak için matrisi değiştirin. $A\mathbf{v} = \lambda\mathbf{v}$ ise ve $\sigma$ bir özdeğer değilse $(A - \sigma I)\mathbf{v} = (\lambda - \sigma)\mathbf{v}$ olur ve @prop:eig-powers gereğince
$$ (A - \sigma I)^{-1}\mathbf{v} = \frac{1}{\lambda - \sigma}\mathbf{v} . $$
$(A - \sigma I)^{-1}$ matrisinin büyüklüğü en fazla olan özdeğeri, $A$'nın $\sigma$ [kaydırma]{.idx} değerine en yakın $\lambda$ özdeğerine aittir. Bu yüzden $(A - \sigma I)^{-1}$ üzerinde kuvvet yöntemi o $\lambda$'yı bulur. Tersi hiç hesaplamayız. Her adım, yok etme ile bir sistem çözer.

::: algorithm alg:inverse-iteration (Ters yineleme)
1. aranan özdeğere yakın bir $\sigma$ kaydırması ve bir $\mathbf{x}_0 \neq \mathbf{0}$ başlangıcı seçin
2. $k = 0, 1, 2, \dots$ için, tahminler değişmeyi bırakana kadar:
3. $\quad$ $(A - \sigma I)\mathbf{y} = \mathbf{x}_k$ sistemini çözün
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y}/m$; burada $m$, $\mathbf{y}$ elemanlarının en büyük büyüklüğüdür
5. $\mathbf{x}_k$ ve $R(\mathbf{x}_k)$ değerlerini döndürün
:::

```go file=examples/A1/eigen/power.go region=inverse
n := len(a)
m := make(Matrix, n) // the matrix A - sI
for i := range a {
    m[i] = append([]float64(nil), a[i]...)
    m[i][i] -= s
}
for range k {
    y, err := det.Solve(m, x) // solve (A - sI) y = x
    if err != nil {
        return nil, 0, err
    }
    x = scale(y)
}
return x, Rayleigh(a, x), nil
```

::: example ex:eig-inverse-iteration (Küçük özdeğeri bulmak)
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için $\sigma = 1.5$ alın. $(A - 1.5I)^{-1}$ matrisinin özdeğerleri $1/(5 - 1.5) \approx 0.29$ ve $1/(2 - 1.5) = 2$ olduğundan yöntem $A$'nın 2 özdeğerini $0.29/2 \approx 0.14$ hızıyla bulur. $\mathbf{x}_0 = (1, 0)$ başlangıcından $k \ge 1$ için $\mathbf{x}_k$ vektörünün ikinci elemanı $-1$'dir ve:

| $k$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $\mathbf{x}_k$ vektörünün birinci elemanı | 0.75 | 0.53125 | 0.50439 | 0.50063 | 0.50009 |
| $R(\mathbf{x}_k)$ | 1.92 | 1.9772 | 1.9965 | 1.9995 | 1.9999 |

Vektörler, $(1, -2)$ özvektörünün bir katı olan $(0.5, -1)$ vektörüne yaklaşır.
:::

$\lambda$'ya daha yakın bir kaydırma daha küçük bir oran ve daha hızlı bir yöntem verir. Her adımdaki en iyi kaydırma, o anki $R(\mathbf{x}_k)$ tahminidir. Bu seçim [Rayleigh bölümü yinelemesi]{.idx}dir ve simetrik matrislerde her adımda doğru basamak sayısını yaklaşık üç katına çıkarır [@trefethenbau1997, Ders 27].

::: remark rem:eig-power-practice (Kuvvet yönteminin kullanıldığı yerler)
Bölüm 9, web sayfalarını sıralamak için kuvvet yöntemini kullanır: oradaki matrisin milyonlarca satırı vardır ama sıfırdan farklı elemanları azdır, bu yüzden her $A\mathbf{x}$ çarpımı ucuzdur. Orta büyüklükte yoğun matrisler için programlar QR algoritmasını kullanır. Bu algoritma, kuvvet yönteminin bir biçimini bütün özvektörler üzerinde aynı anda çalıştırır [@trefethenbau1997, Ders 28].
:::

::: pitfall pit:eig-power-start
$c_1 = 0$ ise tam yinelemeler hiçbir zaman $\mathbf{v}_1$'e ulaşmaz. $A$ ve $\mathbf{x}_0 = (1, -2)$ için yöntem 2 özdeğerinin özvektöründe kalır. Kayan noktalı sayılarda yuvarlama hataları genellikle küçük bir $c_1$ oluşturur ve bu sonra büyür, ama buna güvenmemelisiniz. Rastgele bir başlangıç $c_1 = 0$ olasılığını düşük tutar.
:::

::: pitfall pit:eig-power-stop
“Tahminler değişmeyi bırakıyor” ifadesi, tahminlerin doğru olduğunun ispatı değildir. $|\lambda_2/\lambda_1|$ değeri 1'e yakınsa, tahminler $\lambda_1$'e yaklaşmadan çok önce yavaş değişir. Sonucu $\|A\mathbf{x} - R(\mathbf{x})\mathbf{x}\|$ değerini hesaplayarak kontrol edin. Bu değer tam bir özçift için 0'dır.
:::

::: check chk:eig-power
1. $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$ için $\mathbf{x}_0 = (1, 1)$ başlangıcından kuvvet yönteminin iki adımını elle yapın. Hangi özdeğeri buluyor ve ne kadar hızlı?
2. Özdeğerleri 10, 9 ve 1 olan bir matris için hatayı 1000 kat küçültmek için yaklaşık kaç adım gerekir?
3. $B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ matrisinin 2 özdeğerini ters yinelemeyle bulmak için hangi kaydırmayı kullanırsınız?
:::
