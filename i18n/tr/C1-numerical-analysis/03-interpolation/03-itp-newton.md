---
title: Newton biçimi ve bölünmüş farklar
source: content/C1-numerical-analysis/03-interpolation/03-itp-newton.md
source_hash: "398b77cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ölçüm tablosu her seferinde bir değerle büyür. $x_{n + 1}$ düğümünde yeni bir $f_{n + 1}$ değeri geldiğinde, $p_{n + 1}$ interpolasyon polinomu $p_n$'den, $x_0, \dots, x_n$ noktalarında sıfır olan bir polinomla ayrılır, yani
$$ p_{n + 1}(x) = p_n(x) + c \, (x - x_0) \cdots (x - x_n) $$
olacak biçimde bir $c$ sayısı vardır. Newton biçimi $p_n$'yi bu tür düzeltmelerden kurar ve $c$ sayıları bölünmüş farklardır.

## Bölünmüş farklar

::: definition def:itp-divided-difference (Bölünmüş fark)
$x_0, \dots, x_k$ farklı noktalar olsun ve $f$ bu noktalarda tanımlı bir fonksiyon olsun. $f$'yi $x_0, \dots, x_k$ noktalarında interpole eden $p \in \mathcal{P}_k$ polinomunda $x^{k}$'nin katsayısına $f[x_0, \dots, x_k]$ **bölünmüş fark**ı (divided difference) denir.
:::

::: lean def:itp-divided-difference
:::

Yani $f[x_0] = f(x_0)$ ve $f[x_0, x_1] = (f(x_1) - f(x_0))/(x_1 - x_0)$ kirişin eğimidir. İnterpolasyon polinomu düğümlerin sırasına bağlı değildir, bu yüzden $f[x_0, \dots, x_k]$ de bağlı değildir.

::: proposition prop:itp-divided-symmetric (Simetri ve indirgeme bağıntısı)
$f[x_0, \dots, x_k]$ bölünmüş farkı $x_0, \dots, x_k$'nin simetrik bir fonksiyonudur ve $k \ge 1$ için
$$ f[x_0, \dots, x_k] = \frac{f[x_1, \dots, x_k] - f[x_0, \dots, x_{k - 1}]}{x_k - x_0} . $$ {#eq:itp-divided-rec}
:::

::: proof
Simetriyi yukarıda belirttik. $q_0$, $f$'yi $x_0, \dots, x_{k - 1}$ noktalarında, $q_1$ ise $x_1, \dots, x_k$ noktalarında interpole etsin. İkisi de $\mathcal{P}_{k - 1}$ içindedir. Şu polinomu alın:
$$ q(x) = \frac{(x - x_0) q_1(x) - (x - x_k) q_0(x)}{x_k - x_0} $$
Bu polinom $\mathcal{P}_k$ içindedir. $x_0$'da $f(x_0)$ değerini, $x_k$'da $f(x_k)$ değerini alır. $0 < i < k$ için $x_i$'de $\bigl( (x_i - x_0) - (x_i - x_k) \bigr) f(x_i)/(x_k - x_0) = f(x_i)$ verir. Demek ki $q$, $x_0, \dots, x_k$ noktalarındaki interpolasyon polinomudur ve $x^k$'nin katsayısı @eq:itp-divided-rec denkleminin sağ tarafıdır.
:::

::: lean prop:itp-divided-symmetric
:::

## Newton biçimi

::: proposition prop:itp-newton (Newton biçimi) {lean="none: Mathlib has Lagrange interpolation, but not divided differences"}
$f$'yi $x_0, \dots, x_n$ farklı düğümlerinde interpole eden $p_n \in \mathcal{P}_n$ polinomu şudur:
$$ p_n(x) = \sum_{k = 0}^{n} f[x_0, \dots, x_k] \prod_{i = 0}^{k - 1} (x - x_i) . $$ {#eq:itp-newton}
Bu ifade $p_n$'nin **Newton biçimi**dir (Newton form).
:::

::: proof
$k \ge 1$ için $p_k - p_{k - 1}$ farkı $\mathcal{P}_k$ içindedir ve $x_0, \dots, x_{k - 1}$ noktalarında sıfırdır. Bu yüzden $c_k \prod_{i < k} (x - x_i)$ biçimindedir ve $x^{k}$'nin katsayılarını karşılaştırmak $c_k = f[x_0, \dots, x_k]$ verir. Bu farkları $p_0 = f(x_0)$'a ekleyin.
:::

@eq:itp-divided-rec indirgeme bağıntısı, @fig:itp-divided-table içindeki gibi üçgen bir tabloyu sütun sütun doldurur. Tablonun üst kenarı @eq:itp-newton denklemindeki katsayıları verir.

::: example ex:itp-table (Bölünmüş fark tablosu)
$0, 1, 3, 4$ düğümleri ve $1, 3, 1, 5$ değerleri için birinci farklar $2, -1, 4$'tür. Sonra $f[0, 1, 3] = (-1 - 2)/3 = -1$, $f[1, 3, 4] = (4 + 1)/3 = 5/3$ ve $f[0, 1, 3, 4] = (5/3 + 1)/4 = 2/3$ bulunur. Böylece şu elde edilir:
$$ p(x) = 1 + 2x - x(x - 1) + \tfrac{2}{3} x(x - 1)(x - 3) , $$
ve gerçekten $p(4) = 1 + 8 - 12 + 8 = 5$'tir.
:::

::: figure fig:itp-divided-table {fig=c1-itp-divided-table width=0.9}
@ex:itp-table örneğinin bölünmüş fark tablosu. Her eleman, @eq:itp-divided-rec denklemiyle solundaki iki elemandan elde edilir. Üst kenar $1, 2, -1, \frac{2}{3}$ (vurgulu) Newton biçiminin katsayılarını tutar.
:::

Program tek bir sütunu yerinde tutar. $c_i$'yi alttan üzerine yazar, böylece $c_i$ hesaplanırken gereken $c_{i - 1}$ hâlâ eski değerini tutar. Tablo $n(n + 1)/2$ bölme tutar. Newton biçimi sonra iç içe çarpmayla hesaplanır, tıpkı Horner algoritmasının (@def:flp-horner) tek terimli biçimi hesaplaması gibi, $n$ çarpmayla.

```go file=examples/C1/interp/interp.go region=divided
c := append([]float64(nil), f...)
n := len(x) - 1
for k := 1; k <= n; k++ { // column k of the table
    for i := n; i >= k; i-- {
        c[i] = (c[i] - c[i-1]) / (x[i] - x[i-k]) // f[x_(i-k), ..., x_i]
    }
}
return c
```

```go file=examples/C1/interp/interp.go region=newton-eval
n := len(c) - 1
p := c[n]
for k := n - 1; k >= 0; k-- {
    p = p*(t-x[k]) + c[k]
}
return p
```

Paketin testi, bu değerin 13 Chebyshev noktasında barisentrik formülle yaklaşık $10^{-13}$ içinde uyuştuğunu kontrol eder. Yeni bir düğüm tabloya $O(n)$ işlem maliyetiyle bir satır ekler.

## Bölünmüş farklar ve türevler

::: theorem thm:itp-divided-mean (Bölünmüş farklar ve türevler) {lean="none: Mathlib has no divided differences, and the proof needs Rolle's theorem n times"}
$f \in C^{n}[a, b]$ olsun ve $x_0, \dots, x_n$, $[a, b]$ aralığının farklı noktaları olsun. O zaman en küçük ve en büyük düğüm arasında öyle bir $\xi$ vardır ki
$$ f[x_0, \dots, x_n] = \frac{f^{(n)}(\xi)}{n!} . $$
:::

::: proof
$g = f - p_n$ fonksiyonu $n + 1$ düğümde sıfırdır. Rolle teoremine (@thm:rolle) göre $g'$, komşu her iki düğümün arasında, düğümlerin kendisi dışında, birer tane olmak üzere $n$ noktada sıfırdır. Rolle teoremini $n - 1$ kez daha uygulamak $g^{(n)}(\xi) = 0$ olan bir $\xi$ verir. $p_n^{(n)}$ sabit $n! \, f[x_0, \dots, x_n]$ olduğundan iddia çıkar.
:::

$n = 1$ için bu, ortalama değer teoremidir. Bir karşı örnek $\xi$'nin düğümlere bağlı olduğunu gösterir: $f(x) = x^3$ ve $0, 1, 2$ düğümleri için $f[0, 1] = 1$, $f[1, 2] = 7$ ve $f[0, 1, 2] = 3$ bulunur. Bu değer $\xi = 1$ için $f''(\xi)/2 = 3\xi$'ye eşittir, ama $f''(0)/2 = 0$'a eşit değildir.

## Çakışan düğümler

$f \in C^{n}$ olsun. @thm:itp-divided-mean gereğince $x_0, \dots, x_k$ düğümlerinin hepsi tek bir $z$ noktasına yakınsarken $f[x_0, \dots, x_k]$ değeri $f^{(k)}(z)/k!$'ye yakınsar. Bu yüzden tekrarlı düğümlü bölünmüş farkı süreklilikle tanımlarız:
$$ f[\underbrace{z, \dots, z}_{k + 1}] = \frac{f^{(k)}(z)}{k!} , $$ {#eq:itp-confluent}
ve bir elemanın ilk ve son düğümü birbirinden farklı olduğunda @eq:itp-divided-rec denklemini kullanırız. Özel olarak $f[z, z] = f'(z)$'dir. @sec:itp-hermite bu çakışan bölünmüş farkları kullanır.

::: pitfall pit:itp-newton-order
Newton biçiminin katsayıları düğümlerin tek bir sırasına aittir. @eq:itp-newton denklemini düğümler tablodaki sırada olacak şekilde hesaplayın. Çok sayıda düğümde sıra, yuvarlama hatalarını da değiştirir. Artan sırada eşit aralıklı düğümler büyük katsayılar verir. Barisentrik formül bu sorudan kaçınır.
:::

::: check chk:itp-newton
1. $f(x) = 1/x$ için $f[1, 2, 4]$ değerini hesaplayın.
2. $0, 1, 2$ düğümleri ve $1, 2, 5$ değerleri için Newton biçimini yazın.
3. $f \in \mathcal{P}_{n - 1}$ için $f[x_0, \dots, x_n]$ kaçtır?
:::
