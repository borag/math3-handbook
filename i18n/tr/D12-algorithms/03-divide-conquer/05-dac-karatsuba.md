---
title: Tam sayıların hızlı çarpımı
source: content/D12-algorithms/03-divide-conquer/05-dac-karatsuba.md
source_hash: "65d5486f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$B$ tabanında $n$ basamaklı bir tam sayı, $0 \le x_j < B$ basamaklarıyla $x = \sum_{j<n} x_j B^j$ biçimindedir. Okul yöntemi $x$'in her basamağını $y$'nin her basamağıyla çarpar, bu da $n^2$ basamak çarpımı eder, sonra satırları toplar. D1'in Kısım 16.5'i, Karatsuba'nın fikrini ve ana teoremle elde edilen sınırını göstermişti. Bu kısım fikri basamak dizileri üzerinde çalışan bir algoritmaya dönüştürür ve çarpımları kesin olarak sayar.

## Dört çarpım yerine üç çarpım

Basamakları bir polinomun katsayıları olarak ele alın: $x = a(B)$ ve $a(t) = \sum_j x_j t^j$. Önce polinomları çarpın, eldeleri en sonda taşıyın. $c = ab$ çarpımının katsayıları $c_k = \sum_{i+j=k} x_i y_j$ olur ve bunlar $B$'yi aşabilir. Sonra elde geçişi, $c(B)$'yi $B$ tabanında $O(n)$ adımda yazar. Go paketinde $B = 10^4$ alınır ve denediğimiz her büyüklükte bir katsayı bir kelimeye sığar.

$a = a_0 + t^h a_1$ ve $b = b_0 + t^h b_1$ biçiminde bölün. Burada $a_0$ ve $b_0$, $h = \lfloor n/2 \rfloor$ tane düşük katsayıyı tutar. Okul yöntemi şu ifadedeki dört çarpımı ister:
$$
ab = a_0 b_0 + t^h (a_0 b_1 + a_1 b_0) + t^{2h} a_1 b_1 .
$$
Ortadaki terim $(a_0 + a_1)(b_0 + b_1) - a_0 b_0 - a_1 b_1$ olduğundan, yarı büyüklükte üç çarpım yeter.

::: algorithm alg:dac-karatsuba (Karatsuba çarpması)
1. $n$ katsayılı iki polinom olan $a$ ve $b$'nin katsayıları ile bir $s \ge 1$ büyüklüğü verilsin
2. $n \le s$ ise $a$ ile $b$'nin okul çarpımını döndürün
3. $h = \lfloor n/2 \rfloor$ olsun ve $a = a_0 + t^h a_1$ ile $b = b_0 + t^h b_1$ biçiminde bölün
4. $z_0 = a_0 b_0$ ve $z_2 = a_1 b_1$ olsun, iki çağrıyla
5. $z_1 = (a_0 + a_1)(b_0 + b_1)$ olsun, bir çağrıyla
6. $z_0 + t^h (z_1 - z_0 - z_2) + t^{2h} z_2$ değerini döndürün
:::

$a_1$ ve $b_1$ yarıları ile $a_0 + a_1$ ve $b_0 + b_1$ toplamlarının her birinde $n - h$ katsayı vardır. Bu yüzden her çağrı aynı uzunlukta iki polinom alır. Henüz elde taşınmadığı için $z_1 - z_0 - z_2 = a_0 b_1 + a_1 b_0$ sonucu kesindir. $s$ büyüklüğünün altında okul yöntemi, daha fazla çağrıdan hızlıdır; alıştırmalar bunu ölçer.

```go file=examples/D12/divide/karatsuba.go region=karatsuba
func Karatsuba(a, b []int, cut int) []int {
    n := len(a)
    if n <= max(cut, 1) {
        return School(a, b)
    }
    h := n / 2
    a0, a1, b0, b1 := a[:h], a[h:], b[:h], b[h:]
    z0 := Karatsuba(a0, b0, cut)
    z2 := Karatsuba(a1, b1, cut)
    z1 := Karatsuba(addPoly(a0, a1), addPoly(b0, b1), cut)
    c := make([]int, 2*n-1)
    for i, v := range z0 { // z0 + (z1 - z0 - z2) B^h + z2 B^2h
        c[i] += v
        c[i+h] -= v
    }
    for i, v := range z2 {
        c[i+2*h] += v
        c[i+h] -= v
    }
    for i, v := range z1 {
        c[i+h] += v
    }
    return c
}
```

@alg:dac-karatsuba ile ardından yapılan elde geçişine **Karatsuba algoritması** (Karatsuba algorithm) denir. Maliyeti basamak çarpımlarıyla sayılır.

::: theorem thm:dac-karatsuba (Karatsuba sınırı)
$s = 1$ iken @alg:dac-karatsuba, $n = 2^k$ için tam $3^k = n^{\log_2 3}$ basamak çarpımı yapar. Her $n$ için $\Theta(n^{\log_2 3})$ adım alır ve $\log_2 3 \approx 1.585$ olur.
:::

::: proof
Algoritma, ortadaki terim özdeşliğinden $n$ üzerinde güçlü tümevarımla doğrudur. $n = 2^k$ için basamak çarpımı sayısına $K(n)$ deyin. O zaman $K(1) = 1$ ve $K(2^k) = 3K(2^{k-1})$ olur, bu yüzden $K(2^k) = 3^k$ ve $3^k = 2^{k \log_2 3} = n^{\log_2 3}$ bulunur. Her $n$ için adımlar $T(n) = T(\lfloor n/2 \rfloor) + 2T(\lceil n/2 \rceil) + \Theta(n)$ bağıntısını sağlar, çünkü toplamalar, çıkarmalar ve kaydırmalar $\Theta(n)$ adım alır. Bu, tavanlı bir Akra-Bazzi indirgeme bağıntısıdır ve $\sum_i a_i b_i^p = 3 \cdot 2^{-p}$ olur. Böylece $p = \log_2 3$ bulunur ve @thm:dac-akra-bazzi teoremindeki integral, @ex:dac-master-case içindeki gibi sınırlıdır.
:::

::: lean thm:dac-karatsuba
:::

@fig:dac-karatsuba iki sayımı karşılaştırıyor. $n = 1024$ için okul yöntemi 1 048 576 basamak çarpımı, Karatsuba yöntemi 59 049 basamak çarpımı yapar; bu, yaklaşık 18'de biridir. Her çağrı toplamalar da yapar ve bunlar gerçek maliyeti çarpım sayısından büyük kılar. $s = 32$ ile Go paketinde yöntem, $10^4$ tabanında yaklaşık 256 basamaktan sonra okul yöntemini geçer.

::: figure fig:dac-karatsuba {fig=d12-dac-karatsuba width=0.7}
Okul yönteminin basamak çarpımları $n^2$ ve Karatsuba yönteminin basamak çarpımları, $n = 2^k$ için $3^k$; logaritmik ölçeklerle. Doğruların eğimleri 2 ve $\log_2 3 \approx 1.585$'tir ve $n = 1024$ için aralarındaki oran yaklaşık 18'dir.
:::

## Üç çarpımın ötesi

A. L. Toom 1963'te her sayıyı üç parçaya böldü [@knuth1997, Kısım 4.3.3]. Parçalar, çarpımı 4. dereceden olan iki 2. dereceden polinomun katsayılarıdır. @sec:dac-point-value kısmının gösterdiği gibi çarpımın beş değeri onu belirler ve her değer, $n/3$ büyüklüğündeki sayıların bir çarpımıdır. Böylece $T(n) = 5T(n/3) + O(n)$ olur ve $\log_3 5 \approx 1.465$ ile $T(n) = \Theta(n^{\log_3 5})$ bulunur. $k$ parça ile $2k - 1$ çarpım, $\log_k(2k - 1)$ üssünü verir. Bu üs $k$ büyüdükçe 1'e yakınsar ama toplamaların maliyeti $k$ ile artar.

A. Schönhage ve V. Strassen 1971'de $O(n \log n \log \log n)$ bit işlemiyle çarptı [@schonhage1971]. Yöntemleri, @sec:dac-fft kısmındaki hızlı Fourier dönüşümünü kullanır. D. Harvey ve J. van der Hoeven 2021'de $O(n \log n)$ bit işlemine ulaştı [@harvey2021]. @fig:dac-multiplication-history üsleri yıllara göre gösteriyor.

::: figure fig:dac-multiplication-history {fig=d12-dac-multiplication-history width=0.8}
$n$ basamaklı iki sayıyı çarpmak için bilinen en iyi yöntemin üssü, 2021'e kadar, yıllara göre. Okul yönteminde 2, Karatsuba (1962) için $\log_2 3$ ve Toom (1963) için $\log_3 5$'tir. $\log n \log \log n$ (1971) ve $\log n$ (2021) çarpanlarıyla 1'dir. Kesikli eğri, Toom'un $k$ parçaya bölmesinin $\log_k(2k - 1)$ üslerini gösterir ve tarihsiz çizilmiştir.
:::

::: check chk:dac-karatsuba
1. $12 \cdot 34$ çarpımını, Karatsuba yönteminin üç çarpımıyla 10 tabanında yapın.
2. Yöntem $n = 64$ için $s = 1$ ile kaç basamak çarpımı yapar? Okul yönteminin 8 büyüklüğünün altında 64 çarpım yaptığı $s = 8$ ile kaç çarpım yapar?
3. Karatsuba yöntemi neden elde taşımadan önce polinomları çarpar?
:::
