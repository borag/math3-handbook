---
title: Kötü koşullu matrisler resimlerde
source: content/C3-numerical-linear-algebra/01-norms-conditioning/07-cond-pictures.md
source_hash: "aab5343e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kötü koşullanmanın örneği olarak iki matris ailesi sürekli karşımıza çıkar: Hilbert matrisleri ve Vandermonde matrisleri. İkisi de $1, x, x^2, \dots$ tek terimlilerinden gelir. Bu tek terimliler, derece büyüdükçe bir aralıkta birbirine daha çok benzer. Bu kısım, bu matrislerin koşul sayılarını hesaplar ve ne kadar hızlı büyüdüklerini gösterir.

## Hilbert matrisi

[[hilbert-matrix|Hilbert matrisi]] $H_n$'nin elemanları $i, j = 0, \dots, n - 1$ için $1/(i + j + 1)$'dir (@def:bap-hilbert). Bu matris, tek terimlilerin $[0, 1]$ üzerindeki Gram matrisidir ve C1 onunla polinom en küçük kareler problemindeki normal denklemlerde karşılaşmıştı. Tersinin elemanları tam sayıdır. Örneğin şunlar bulunur:
$$ H_2 = \begin{bmatrix} 1 & \frac12 \\ \frac12 & \frac13 \end{bmatrix} , \qquad H_2^{-1} = \begin{bmatrix} 4 & -6 \\ -6 & 12 \end{bmatrix} , $$ {#eq:cond-hilbert-two}
Böylece $\lVert H_2 \rVert_\infty = \frac32$, $\lVert H_2^{-1} \rVert_\infty = 18$ ve $\kappa_\infty(H_2) = 27$ olur. @exr:cond-lean-hilbert alıştırması bu olguları Lean'de kontrol eder.

Daha büyük $n$ için büyümeyi yuvarlama hataları olmadan görmek amacıyla $H_n$'yi rasyonel aritmetikle tersleriz. $[H_n \mid I]$ üzerinde Gauss-Jordan yok etmesi, doğruluk için pivotlama gerektirmez, çünkü aritmetik kesindir ve sıfırdan farklı her pivot işe yarar.

::: algorithm alg:cond-hilbert-exact (Gauss-Jordan yok etmesiyle kesin ters)
1. elemanları rasyonel olan $n \times 2n$ türünden $[A \mid I]$ matrisini kurun
2. $k = 1, \dots, n$ için:
3. | $k$ sütununda sıfırdan farklı bir elemanı olan bir $p \ge k$ satırı bulun ve $p$ ile $k$ satırlarının yerini değiştirin
4. | $k$ satırını, bu satırın $k$ sütunundaki elemanına bölün
5. | $i \ne k$ olan her $i$ satırından, $k$ satırının $a_{ik}$ katını çıkarın
6. sağ yarıyı, yani $A^{-1}$ matrisini döndürün
:::

`norms` paketindeki `InverseRat` fonksiyonu bunu Go standart kütüphanesindeki `big.Rat` türüyle yapar. `HilbertKappaInf` ise kesin $\kappa_\infty(H_n)$ değerini verir.

```go file=examples/C3/norms/norms.go region=hilbert-exact
n := len(A)
a := make([][]*big.Rat, n) // the rows of [A | I]
for i := range a {
    a[i] = make([]*big.Rat, 2*n)
    for j := 0; j < n; j++ {
        a[i][j] = new(big.Rat).Set(A[i][j])
        a[i][n+j] = new(big.Rat)
    }
    a[i][n+i].SetInt64(1)
}
t := new(big.Rat)
for k := 0; k < n; k++ {
    p := k
    for p < n && a[p][k].Sign() == 0 { // any nonzero pivot will do: the arithmetic is exact
        p++
    }
    if p == n {
        return nil
    }
    a[k], a[p] = a[p], a[k]
    inv := new(big.Rat).Inv(a[k][k])
    for j := k; j < 2*n; j++ {
        a[k][j].Mul(a[k][j], inv)
    }
    for i := 0; i < n; i++ {
        if i == k || a[i][k].Sign() == 0 {
            continue
        }
        f := new(big.Rat).Set(a[i][k])
        for j := k; j < 2*n; j++ {
            a[i][j].Sub(a[i][j], t.Mul(f, a[k][j]))
        }
    }
}
X := make([][]*big.Rat, n)
for i := range X {
    X[i] = a[i][n:]
}
```

`TestHilbertExact` testi, $H_n X = I$ eşitliğinin kesin olarak sağlandığını ve $n \le 12$ için $X$'in elemanlarının tam sayı olduğunu kontrol eder. Ayrıca şu kesin değerleri de kontrol eder:
$$ \kappa_\infty(H_n) = 27,\ 748,\ 28375,\ 943656,\ 29070279 \quad (n = 2, \dots, 6) , $$
ve $\kappa_\infty(H_{12}) = 288\,081\,178\,160\,274\,733/7 \approx 4.12 \cdot 10^{16}$. @fig:cond-hilbert içinde kesin değerler ile kısmi pivotlamalı LU ile bulunan bir tersten çift duyarlıkla hesaplanan değerler çizilmiştir. İkisi yaklaşık $16 - \log_{10} \kappa$ basamağa kadar uyuşur ve bunu @eq:cond-rule-of-thumb kuralı da öngörür: hesaplanan değerin bağıl hatası $n = 4$ için $9.2 \cdot 10^{-14}$, $n = 10$ için $1.0 \cdot 10^{-4}$ ve $n = 12$ için $6.9 \cdot 10^{-2}$ olur.

::: figure fig:cond-hilbert {fig=c3-cond-hilbert width=0.8}
Hilbert matrisinin $n = 1, \dots, 13$ için $\kappa_\infty(H_n)$ koşul sayısı, logaritmik ölçekte. Kesin değerler (noktalar), @alg:cond-hilbert-exact algoritmasıyla rasyonel aritmetikte hesaplanmıştır. Çift duyarlıkla hesaplanan değerler (daireler), $\kappa_\infty(H_n) u$ küçük kaldığı sürece kesin değerlerle uyuşur. $\kappa_\infty(H_n)$ değeri $1/u$ sınırını (kesikli çizgi) geçtiği $n = 12$'den itibaren bu değerlerin altına düşerler.
:::

Noktalar bir doğruya yakın durur, yani büyüme üsteldir. $n = 6$'dan itibaren $\kappa_\infty(H_n) / \kappa_\infty(H_{n-1})$ oranı 30 ile 35 arasında kalır ve $(1 + \sqrt2)^4 \approx 33.97$ değerine yakındır. $n = 12$ için oran $33.4$'tür. Aynı hız $\kappa_2$ için de geçerlidir: $\kappa_2(H_n)$ koşul sayısı, $n$ ile yavaş değişen bir çarpan farkıyla $(1 + \sqrt2)^{4n}$ gibi büyür [@higham2002, Kısım 28.1]. Yani $n$'deki her adım yaklaşık bir buçuk ondalık basamağa mal olur. $n = 12$'de $\kappa_\infty(H_n) u$ sınırı 1'den büyüktür ve $H_{12} x = b$ sisteminin çift duyarlıkla bulunan çözümünde hiç doğru basamak olmayabilir.

## Vandermonde matrisleri

$x_0, \dots, x_{n-1}$ düğümlerinin [[vandermonde-matrix|Vandermonde matrisi]]nin elemanları $x_i^j$'dir (@def:itp-vandermonde). Onunla bir sistem çözmek, interpolasyon polinomunun tek terimli tabandaki katsayılarını verir. Koşulu düğümlere bağlıdır. @fig:cond-vandermonde, $n$ düğüm için üç seçimi karşılaştırır: $[0, 1]$ içinde eşit aralıklı noktalar, $[-1, 1]$ içinde eşit aralıklı noktalar ve $T_n$ Chebyshev polinomunun $\cos((2i + 1)\pi/(2n))$ sıfırları. Bu sıfırlar, C1'deki [[chebyshev-points|Chebyshev noktalarının]] yakın akrabalarıdır (@def:itp-chebyshev-points).

::: figure fig:cond-vandermonde {fig=c3-cond-vandermonde width=0.8}
$n$ düğümlü Vandermonde matrisinin $n = 2, \dots, 20$ için $\kappa_\infty(V)$ koşul sayısı, logaritmik ölçekte: $[0, 1]$ içindeki düğümler (üstte), $[-1, 1]$ içindeki düğümler (ortada) ve Chebyshev sıfırları (altta). Eşit aralıklı düğümler rasyonel aritmetikle yapılmıştır. $[0, 1]$ için değerler $n = 20$'de $1/u$ sınırını (kesikli çizgi) geçer.
:::

Üç eğri de üstel olarak büyür. $n = 10$ ile $n = 20$ arasında, her adımda ortalama olarak sırasıyla $8.0$, $3.1$ ve $2.5$ çarpanlarıyla büyürler. $n = 10$'da değerler $4.8 \cdot 10^7$, $2.1 \cdot 10^4$ ve $6.7 \cdot 10^3$'tür. $[-1, 1]$ içindeki düğümler $[0, 1]$ içindekilerden daha iyidir, çünkü tek terimliler simetrik bir aralıkta birbirine daha az benzer. Chebyshev düğümleri üçünün en iyisidir ama onlarda bile büyüme üsteldir. Gautschi, $V^{-1}$ normunu düğümler cinsinden sınırladı [@gautschi1974] ve Beckermann, gerçek düğümlerin her seçimi için büyümenin $n$ bakımından en az üstel olduğunu ispatladı [@beckermann2000].

Demek ki sorun düğümlerde değil, tek terimli tabandadır. İnterpolasyon polinomunun kendisi Chebyshev noktalarında iyi koşulludur, nitekim C1 bunu Lebesgue sabitiyle göstermişti. Hesaplaması zor olan yalnızca onun $1, x, x^2, \dots$ tabanındaki katsayılarıdır. Çare daha iyi bir tabandır: barisentrik formüllü Lagrange biçimi ya da Chebyshev polinomları. İkisinde de tersini almak gerekecek matris ya iyi koşulludur ya da hiç gerekmez.

## İntegraller için Hölder eşitsizliği {#sec:cond-link-n6 link=N6}

Bu kısım, bölümü N6'nın integrallerine bağlar. @thm:cond-holder ispatı yalnızca Young eşitsizliğini @eq:cond-young ve bir toplamı kullandı. Toplamı bir integralle değiştirirseniz aynı ispat, fonksiyonlar için Hölder eşitsizliğini verir: bir ölçü uzayında ölçülebilir $f$ ve $g$ fonksiyonları ile $1 < p, q < \infty$ eşlenik üsleri için
$$ \int |f g| \le \Big( \int |f|^p \Big)^{1/p} \Big( \int |g|^q \Big)^{1/q} . $$ {#eq:cond-holder-integral}
Sağdaki iki integral sonlu ve pozitif olduğunda, bunların 1 olması için $f$ ve $g$'yi normalleştirin, her noktada $a = |f|$ ve $b = |g|$ için @eq:cond-young eşitsizliğini uygulayın ve integral alın. Vektörlerde olduğu gibi eşitsizlik Minkowski eşitsizliğini verir ve böylece $L^p$ uzaylarının $\lVert f \rVert_p = (\int |f|^p)^{1/p}$ normlarını verir. @def:cond-dual-norm tanımındaki dual norm da aynen geçer: $1 < p < \infty$ için $L^p$ üzerindeki her sürekli doğrusal fonksiyonel, $L^q$ içindeki bir $g$ fonksiyonu için $f \mapsto \int f g$ biçimindedir ve normu $\lVert g \rVert_q$'dur. Bizim vektörlerimiz, her birinin kütlesi 1 olan $n$ noktalı bir ölçü uzayının durumudur. Bu yolla bu bölümün $p$-normları, N6'nın kurduğu fonksiyon uzaylarının sonlu bir modelidir.

::: check chk:cond-pictures
1. $H_2 x = (1, 0)$ ve $H_2 x = (1, 1)$ sistemlerini çözmek için @eq:cond-hilbert-two denklemini kullanın.
2. $\kappa_\infty(H_8) \approx 3.4 \cdot 10^{10}$ ise $H_8 x = b$ sistemini çift duyarlıkla çözerken yaklaşık kaç doğru basamak beklenebilir?
3. $0$ ve $1$ düğümlerinin Vandermonde matrisini ve onun $\kappa_\infty$ değerini bulun.
:::
