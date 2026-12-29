---
title: Üç köşegenli bir matris
source: content/N24-integral-equations/10-toeplitz-szego/01-tplz-opening.md
source_hash: "f90bf6f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Köşegeninde $\frac52$, komşu iki köşegende $-1$ ve başka her yerde $0$ olan, $n$ boyutlu matrisi alın:
$$ T_4 = \begin{pmatrix} \frac52 & -1 & 0 & 0 \\ -1 & \frac52 & -1 & 0 \\ 0 & -1 & \frac52 & -1 \\ 0 & 0 & -1 & \frac52 \end{pmatrix} . $$
$D_n$ onun determinantı olsun. $D_n$, $n$ ile nasıl büyür?

Bu matris için her şeyi hesaplayabiliriz. $D_0 = 1$ koyun ve $D_1 = \frac52$ olduğuna dikkat edin. Birinci satıra göre, sonra ikinci minörün birinci sütununa göre açılım şunu verir:
$$ D_n = \tfrac52 D_{n-1} - D_{n-2} , \qquad n \ge 2 . $$ {#eq:tplz-recursion}
Bu indirgeme bağıntısının çözümleri, $\lambda^2 - \frac52 \lambda + 1 = 0$'ın iki kökü için $\lambda^n$'lerin doğrusal bileşimleridir. Kökler $\lambda = 2$ ve $\lambda = \frac12$'dir. İki başlangıç değeri şunu verir:
$$ D_n = \tfrac43 \, 2^n - \tfrac13 \, 2^{-n} = \tfrac43 \, 2^n \big( 1 - 2^{-2n-2} \big) . $$ {#eq:tplz-opening-formula}

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 2.5 | 5.25 | 10.625 | 21.3125 | 42.65625 | 85.328125 |
| $D_n / D_{n-1}$ | 2.5 | 2.1 | 2.0238 | 2.0059 | 2.0015 | 2.0004 |
| $D_n / 2^n$ | 1.25 | 1.3125 | 1.3281 | 1.3320 | 1.3330 | 1.3333 |

Demek ki determinantlar $\frac43 \cdot 2^n$ gibi büyür (@fig:tplz-ratios). Ardışık iki determinantın oranı 2'ye, $D_n / 2^n$ ise $\frac43$'e yakınsar.

::: figure fig:tplz-ratios {fig=n24-tplz-ratios width=0.8}
$n = 1, \dots, 8$ için $D_n / 2^n$ sayıları. Kesikli doğru $\frac43$ yüksekliğindedir.
:::

2 ve $\frac43$ sayıları nereden gelir? Matris onları göstermez ve beş köşegenli bir matris için indirgeme bağıntısı çok daha uzundur. Bu bölümün cevabı iki sayıyı da çember üzerindeki bir fonksiyondan okur.

## Sembol

Çember, normlanmış $dm = \frac{d\theta}{2\pi}$ ölçüsüyle $\mathbb{T} = \{ z \in \mathbb{C} : |z| = 1 \}$'dir; burada $z = e^{i\theta}$'dır. Bütün çemberin ölçüsü 1'dir ve $\int f \, dm$ integrali $f$'nin ortalamasıdır. $a \in L^1(\mathbb{T})$ için şu sayılar
$$ a_k = \int a(z) \, z^{-k} \, dm = \frac{1}{2\pi} \int_0^{2\pi} a(e^{i\theta}) \, e^{-ik\theta} \, d\theta , \qquad k \in \mathbb{Z} , $$ {#eq:tplz-coefficients}
onun Fourier katsayılarıdır. Bu bölümde $\hat a(k)$ yerine $a_k$ yazarız.

::: definition def:tplz-determinant (Toeplitz determinantı)
$a \in L^1(\mathbb{T})$ ve $n \ge 1$ olsun. $T_n(a) = (a_{j-k})_{0 \le j, k \le n-1}$ matrisi, sembolü $a$ olan $n$ boyutlu Toeplitz matrisidir. $D_n(a) = \det T_n(a)$ sayısına $a$'nın bir **Toeplitz determinantı** (Toeplitz determinant) denir. $D_0(a) = 1$ koyarız.
:::

$j$ satırı ve $k$ sütunundaki eleman yalnızca $j - k$'ye bağlıdır, dolayısıyla elemanlar köşegene paralel her doğru boyunca sabittir. Baştaki matris için $a_0 = \frac52$ ve $a_1 = a_{-1} = -1$'dir. Sembolü şudur:
$$ a(z) = \tfrac52 - z - \tfrac1z , \qquad a(e^{i\theta}) = \tfrac52 - 2\cos\theta . $$ {#eq:tplz-opening-symbol}
Bu sembol pozitiftir; en küçük değeri $\frac12$, en büyük değeri $\frac92$'dir.

Gábor Szegő'nün iki limit teoremi, büyük bir sembol sınıfı için sorumuzu cevaplar. Birincisi 1915'tendir [@szego1915]. $a \ge 0$ için $D_n / D_{n-1}$ oranı $a$'nın geometrik ortalamasına yakınsar:
$$ G(a) = \exp\Big( \int \log a \, dm \Big) . $$ {#eq:tplz-geometric-mean}
İkincisi 1952'dendir [@szego1952]. Fourier katsayıları yeterince hızlı azalan bir $b$ fonksiyonuyla $a = e^b$ ise
$$ \frac{D_n(a)}{G(a)^n} \longrightarrow \exp\Big( \sum_{k=1}^{\infty} k \, b_k b_{-k} \Big) . $$ {#eq:tplz-strong-preview}

İkisini de @eq:tplz-opening-symbol üzerinde test ediyoruz. Sembol bir çarpımdır:
$$ \tfrac52 - z - \tfrac1z = 2 \Big( 1 - \frac z2 \Big) \Big( 1 - \frac{1}{2z} \Big) , $$ {#eq:tplz-opening-factors}
çünkü sağ taraf $2 \big( 1 + \frac14 - \frac z2 - \frac{1}{2z} \big)$'dir. $b = \log a$ logaritması, $\log 2$ ile iki kuvvet serisinin toplamıdır. $\log(1 - w) = -\sum_{k \ge 1} \frac{w^k}{k}$'dan şunu okuruz:
$$ b_0 = \log 2 , \qquad b_k = - \frac{2^{-|k|}}{|k|} \quad (k \ne 0) . $$
$b$'nin ortalaması $b_0 = \log 2$'dir. Demek ki $G(a) = 2$'dir. @eq:tplz-strong-preview içindeki toplam $\sum_{k \ge 1} \frac{4^{-k}}{k} = - \log \frac34 = \log \frac43$'tür, dolayısıyla limit $\frac43$'tür. Tablonun iki sayısı da sembolden çıkar.

Başka semboller için determinantları bir programla hesaplarız.

::: algorithm alg:tplz-determinant (Bir Toeplitz determinantı)
Girdi: $a_k$ Fourier katsayısını döndüren bir `a` fonksiyonu ve $n$ boyutu. Çıktı: $D_n(a)$. Program matrisi kurar ve köşegenin altını yok eder. Her sütunda, mutlak değeri en büyük olan elemanı pivot olarak alır. Bu, `examples/N24/toeplitz` paketinin `Det` fonksiyonudur.

```go file=examples/N24/toeplitz/toeplitz.go region=det
m, det := Matrix(a, n), complex(1, 0)
for c := 0; c < n; c++ {
    p := c
    for j := c + 1; j < n; j++ {
        if cmplx.Abs(m[j][c]) > cmplx.Abs(m[p][c]) {
            p = j
        }
    }
    if m[p][c] == 0 {
        return 0
    }
    if p != c {
        m[p], m[c] = m[c], m[p]
        det = -det
    }
    det *= m[c][c]
    for j := c + 1; j < n; j++ {
        f := m[j][c] / m[c][c]
        for k := c; k < n; k++ {
            m[j][k] -= f * m[c][k]
        }
    }
}
return det
```
:::

Program yaklaşık $\frac{n^3}{3}$ çarpma gerektirir. Daha hızlı yöntemler sabit köşegenleri kullanır, ama bu bölümün boyutları için yok etme yeterince iyidir.

::: pitfall pit:tplz-index (Satırlar, sütunlar ve işaretler)
$T_n(a)$'nın $j$ satırı ve $k$ sütunundaki elemanı $a_{j-k}$'dir, $a_{k-j}$ değildir. Demek ki sembolde $z$'nin pozitif bir kuvveti, köşegenin altında elemanlar verir. Bazı kitaplar öteki anlaşmayı kullanır. Bu, $a(z)$'yi $a(1/z)$ ile, matrisi de devriğiyle değiştirir. Determinantlar aynıdır, ama operatörlerin çarpımlarında sıra değişir.
:::

Bölümün geri kalanı iki teoremi açıklar. $T_n(a)$ matrisi, bir fonksiyon uzayı olan Hardy uzayı üzerindeki bir operatörün sonlu bir kesitidir ve bu operatör sonraki üç kısmın konusudur.

::: check chk:tplz-opening
1. $a(z) = z + 3 z^{-2}$ için $T_3(a)$'yı yazın.
2. $a = c > 0$ sabit sembolü için @eq:tplz-strong-preview ifadesini kullanın. Sonuç her $n$ için doğru mudur?
3. Köşegeninde 2 ve komşu iki köşegeninde $-1$ olan matris için $D_n$ nedir? Onu $n = 1, 2, 3$ için hesaplayın ve baştaki matrisin limitleriyle karşılaştırın.
:::
