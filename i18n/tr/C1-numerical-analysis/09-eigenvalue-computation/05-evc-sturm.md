---
title: Simetrik üç köşegenli matrisler, Sturm dizileri ve Jacobi
source: content/C1-numerical-analysis/09-eigenvalue-computation/05-evc-sturm.md
source_hash: "829861b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek simetrik bir matrisin özdeğerleri gerçek ve iyi koşulludur (@cor:man-weyl); iş bir indirgemeyle başlar. @thm:nla-hessenberg içindeki Householder yansımaları simetrik bir $A$ matrisine uygulandığında simetrik bir Hessenberg matrisi verir, bu da üç köşegenlidir. Simetri kullanıldığında indirgeme yaklaşık $\frac{4}{3} n^{3}$ flop tutar [@golubvanloan2013, Kısım 8.3]. Bu kısımda üç köşegenli matrisin özdeğerlerini hesaplamadan sayacağız; sonra Jacobi'nin, dolu matris üzerinde çalışan daha eski yöntemine döneceğiz.

## Sturm sayımı

$T$, köşegeni $a_1, \dots, a_n$ ve köşegen dışı elemanları $b_1, \dots, b_{n - 1}$ olan simetrik üç köşegenli bir matris olsun. $T_i$ de onun baştaki $i \times i$ bloğu olsun.

::: definition def:evc-sturm (Sturm dizisi)
$T$ matrisinin $x$ noktasındaki **Sturm dizisi** (Sturm sequence), $q_0(x), q_1(x), \dots, q_n(x)$ dizisidir; burada $q_i(x) = \det(T_i - xI)$ olur. Bu dizi şu bağıntıları sağlar:
$$ q_0 = 1 , \qquad q_1 = a_1 - x , \qquad q_i = (a_i - x) \, q_{i - 1} - b_{i - 1}^{2} \, q_{i - 2} \quad (i \ge 2) . $$ {#eq:evc-sturm}
[Sturm sayımı]{.idx} $\nu(x)$, dizideki işaret değişimlerinin sayısıdır.
:::

::: lean def:evc-sturm
:::

İndirgeme bağıntısı, $\det(T_i - xI)$ determinantının son satır boyunca açılmasından gelir. Bu bağıntı, ortogonal polinomların üç terimli indirgeme bağıntısıyla (@eq:bap-three-term) aynı biçimdedir ve Kısım 6'nın göstereceği gibi bu bir rastlantı değildir. Kayan noktada $q_i$ değerlerini hesaplamayız, çünkü taşarlar. Bunun yerine $d_i = q_i / q_{i - 1}$ oranlarını hesaplarız. Bunlar $T - xI$ üzerindeki Gauss yok etmesinin pivotlarıdır:
$$ d_1 = a_1 - x , \qquad d_i = a_i - x - \frac{b_{i - 1}^{2}}{d_{i - 1}} . $$
Dizi $q_{i - 1}$ değerinden $q_i$ değerine geçerken ancak ve ancak $d_i < 0$ ise işaret değiştirir. Bu yüzden $\nu(x)$, negatif pivotların sayısıdır.

::: theorem thm:evc-sturm-count (Sturm sayımı) {lean="none: the proof needs Cauchy interlacing for the leading submatrices, which Mathlib does not have"}
$T$ gerçek simetrik üç köşegenli bir matris olsun. $x$ de $i = 1, \dots, n$ için $q_i(x) \ne 0$ olan bir gerçek sayı olsun. O zaman $\nu(x)$, $T$ matrisinin $x$'ten küçük özdeğerlerinin sayısıdır.
:::

::: proof
$\nu_i$, $T_i$ matrisinin $x$'ten küçük özdeğerlerinin sayısı olsun ve $\nu_0 = 0$ olsun. Çarpım $T_i$ matrisinin $\mu$ özdeğerleri üzerinden alınmak üzere $q_i(x) = \prod (\mu - x)$ olduğundan ve hiçbir çarpan 0 olmadığından $q_i(x)$ değerinin işareti $(-1)^{\nu_i}$ olur. Şimdi $T_{i - 1}$, $T_i$ matrisinin son satırı ve sütunu silinmiş hâlidir. Bu yüzden @cor:man-interlacing gereğince $T_{i - 1}$ matrisinin $\mu'_1 \le \dots \le \mu'_{i - 1}$ özdeğerleri ile $T_i$ matrisinin $\mu_1 \le \dots \le \mu_i$ özdeğerleri $\mu_j \le \mu'_j \le \mu_{j + 1}$ eşitsizliğini sağlar. $m = \nu_{i - 1}$ olsun. $m \ge 1$ ise $\mu_m \le \mu'_m < x$ olur, yani $\nu_i \ge m$. $m + 2 \le i$ ise $\mu_{m + 2} \ge \mu'_{m + 1} \ge x$ olur, yani $\nu_i \le m + 1$. Dolayısıyla $\nu_i - \nu_{i - 1}$ farkı 0 ya da 1'dir. Fark ancak ve ancak $q_{i - 1}(x)$ ile $q_i(x)$ zıt işaretli ise 1'dir. $i$ üzerinden toplayınca $\nu_n = \nu(x)$ bulunur.
:::

İkinci bir ispat daha vardır. Pivotsuz yok etme, $D = \operatorname{diag}(d_1, \dots, d_n)$ olmak üzere $T - xI = L D L^{\mathsf T}$ yazar. Sylvester'ın eylemsizlik yasasına göre $D$ ile $T - xI$ matrislerinin negatif özdeğer sayıları aynıdır. Kod sıfır pivotu, $x$ değerini sağa doğru çok az kaydırarak ele alır.

## İkiye bölme

Demek ki $k$. en küçük özdeğer $\lambda_{(k)}$, ancak ve ancak $\nu(x) \ge k$ ise $x$'ten küçüktür. Bütün özdeğerleri içeren bir $[\ell, h]$ aralığından, örneğin Gershgorin aralıklarının birleşiminden (@thm:man-gershgorin) başlayın ve aralığı yarıya bölün:

```go file=examples/C1/eigen/eigen.go region=sturm-bisect
for hi-lo > tol {
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break // the interval holds no more floating point numbers
    }
    if SturmCount(a, b, mid) >= k {
        hi = mid // at least k eigenvalues lie below mid
    } else {
        lo = mid
    }
}
```

Her adım $O(n)$ flop tutar ve bir bit kazandırır; bu yüzden yaklaşık 50 adım, özdeğeri $\lVert T \rVert$ değerine göre birim yuvarlama doğruluğunda verir. @fig:evc-sturm içindeki resim, sayımı her özdeğerde bir basamak yükselen bir merdiven olarak ve $\lambda_{(3)}$ için ilk ikiye bölme aralıklarını gösterir.

::: figure fig:evc-sturm {fig=c1-evc-sturm width=0.8}
Köşegeni $(2, -1, 3, 0, 1, 4)$ ve köşegen dışı elemanları 1 olan $6 \times 6$ üç köşegenli matris için Sturm sayımı $\nu(x)$. Sayım her özdeğerde bir artar (vurgulu çentikler). Eksenin altındaki çubuklar, Gershgorin aralığı $[-3, 5]$ ile başlayan, üçüncü özdeğer $1.2245$ için ilk beş ikiye bölme aralığıdır.
:::

Hesaplanan sayım, elemanları $T$ matrisinin elemanlarından bağıl anlamda birkaç yuvarlama birimi kadar farklı olan bir üç köşegenli matrisin kesin sayımıdır. Bu yüzden hesaplanan özdeğerlerin hataları $u \lVert T \rVert$ mertebesindedir [@parlett1998]. İkiye bölmenin üç yararı daha vardır. Yalnızca verilen bir aralıktaki özdeğerleri ya da yalnızca $\lambda_{(k)}$ değerini bulabilir. Farklı özdeğerler paralel olarak bulunabilir. Ayrıca özvektörler için ters yinelemenin gerek duyduğu iyi kaydırmaları verir (@pit:evc-rqi-target).

## Jacobi yöntemi

Dolu simetrik matris üzerinde çalışan yönteme **Jacobi özdeğer yöntemi** (Jacobi eigenvalue method) denir [@jacobi1846]. Her adım, $p$ ve $q$ koordinatlarının düzleminde $a_{pq}$ elemanını sıfırlayan bir $A \mapsto J^{\mathsf T} A J$ dönmesidir; açı @eq:jacobi-angle eşitliğiyle verilir. A1 yöntemi devirli sırayla çalıştırır (@alg:jacobi-eigen) ve bütün $n(n - 1)/2$ çiftin üzerinden geçen her tura [tarama]{.idx} denir. Go sürümümüzde bir tarama şöyledir:

```go file=examples/C1/eigen/eigen.go region=jacobi-eig
for p := 0; p < n-1; p++ {
    for q := p + 1; q < n; q++ {
        if a[p][q] == 0 {
            continue
        }
        theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
        t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // the smaller root of t^2 + 2 theta t = 1
        if theta < 0 {
            t = -t
        }
        c := 1 / math.Sqrt(t*t+1)
        rotate(a, V, p, q, c, t*c) // A <- J^T A J makes a_pq zero
    }
}
```

Sonraki bir dönme, öncekinin sıfırladığı elemanları yeniden sıfırdan farklı yapar; bu yüzden yöntem sonlu adımda bitmez. İlerlemenin ölçüsü $\operatorname{off}(A)$ değeridir, yani köşegen dışı kısmın Frobenius normudur.

::: proposition prop:evc-jacobi-off (Bir Jacobi dönmesinin ilerlemesi) {lean="none: this library has no Jacobi rotation as a matrix yet, and the proof is a long computation"}
$a_{pq}$ elemanını sıfırlayan bir dönme $\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{pq}^{2}$ verir. $\lvert a_{pq} \rvert$, köşegen dışı elemanların mutlak değerlerinin en büyüğü ise
$$ \operatorname{off}(A')^{2} \le \Bigl( 1 - \frac{2}{n (n - 1)} \Bigr) \operatorname{off}(A)^{2} . $$ {#eq:evc-jacobi-off}
:::

::: proof
Frobenius normu $A \mapsto J^{\mathsf T} A J$ altında değişmez. Dönme, $p, q$ satır ve sütunlarındaki $2 \times 2$ bloğa bir benzerlik olarak etki eder. Bu yüzden o bloğun Frobenius normu da değişmez. Bloğun köşegen dışı elemanları $a_{pq}$ değerinden 0'a iner. Böylece $a_{pp}^{2} + a_{qq}^{2}$ toplamı $2 a_{pq}^{2}$ kadar artar. Öteki köşegen elemanları değişmez ve toplam sabittir; bu yüzden $\operatorname{off}^{2}$ değeri $2 a_{pq}^{2}$ kadar azalır. Köşegen dışında $n(n - 1)$ eleman vardır, bu yüzden en büyüğü için $\operatorname{off}(A)^{2} \le n(n - 1) a_{pq}^{2}$ olur ve bu @eq:evc-jacobi-off eşitsizliğini verir.
:::

Bu sınır yalnızca doğrusal yakınsama verir: her $n(n - 1)/2$ dönmede $\operatorname{off}$ değeri yaklaşık $e^{-1/2}$ çarpanıyla küçülür. En büyük elemanı aramak $O(n^{2})$ işlem tutar, yani dönmeden fazladır; devirli sıranın kullanılma nedeni budur. $\operatorname{off}(A)$, özdeğerler arasındaki boşluklara göre küçük olunca devirli yöntem tarama başına karesel yakınsar [@wilkinson1965; @golubvanloan2013, Kısım 8.5]. @fig:evc-jacobi içindeki resim iki evreyi de gösterir.

::: figure fig:evc-jacobi {fig=c1-evc-jacobi width=0.8}
Rastgele simetrik bir $8 \times 8$ matris için devirli Jacobi yönteminin her dönmesinden sonra $\operatorname{off}(A)$. Noktalı çizgiler 28 dönmelik taramaların sonunu gösterir. Her taramadan sonra $\operatorname{off}(A)$ değeri sırasıyla $5.4$, $2.6$, $0.29$, $8.4 \cdot 10^{-3}$, $1.5 \cdot 10^{-6}$ ve $5 \cdot 10^{-14}$ olur.
:::

Özvektörlerle birlikte bir tarama yaklaşık $6 n^{3}$ çarpma tutar ve altı ile on tarama olağandır; bu yüzden Jacobi yöntemi, üç köşegenleştirme ve ardından QR uygulamaktan daha yavaştır. Yine de iki nedenle kullanılmaya devam eder. Dönmeleri gruplar hâlinde bağımsızdır, bu da paralel makinelere uygundur. Ayrıca bazı matrislerin küçük özdeğerlerini yüksek bağıl doğrulukla bulur; QR yöntemi ise orada yalnızca mutlak doğruluk verir [@golubvanloan2013, Kısım 8.5].

::: check chk:evc-sturm
1. Köşegeni $(1, -2, 1)$ ve köşegen dışı elemanları $(1, 1)$ olan üç köşegenli matris için $x = 0$ noktasındaki Sturm sayımını hesaplayın.
2. İkiye bölme, uzunluğu 8 olan bir aralıkta başlıyor. Özdeğeri $10^{-10}$ doğrulukla vermek için kaç adım gerekir?
3. Simetrik bir $3 \times 3$ matrisin $\operatorname{off}(A)^{2} = 6$ değeri ve köşegen dışı mutlak değerce en büyük elemanı $a_{12} = \sqrt{2}$ olsun. $(1, 2)$ düzlemindeki dönmeden sonra $\operatorname{off}(A')^{2}$ kaçtır?
:::
