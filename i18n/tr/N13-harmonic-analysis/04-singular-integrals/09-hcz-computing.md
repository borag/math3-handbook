---
title: "Hesaplama"
source: content/N13-harmonic-analysis/04-singular-integrals/09-hcz-computing.md
source_hash: "c59ad21e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{nm}$ sayılık bir tablo, $[0, 2^m)^n$ küpü üzerinde, birim küplerde sabit ve dışarıda $0$ olan bir fonksiyonun yerine geçer. Birim küpleri, her dyadik küp ardışık sayılardan oluşan bir dilim olacak biçimde numaralarız. Doğru üzerinde bu, alışılmış sıradır. Düzlemde numaranın bitleri sırayla bir $x_1$'den, bir $x_2$'den gelir: bir karenin dört alt küpü, art arda gelen dört çeyreğidir. Demek ki tek bir program, her küpün $B = 2^n$ alt küpüyle, bütün $n$ için işler. Birikimli toplamlar bir dilim üzerindeki ortalamayı tek adımda verir.

::: algorithm alg:hcz-decomposition (Bir tablonun Calderón-Zygmund ayrışımı)
1. girdi: $N = B^m$ olmak üzere $a_0, \dots, a_{N-1}$ sayıları ve $\alpha > 0$
2. $|a_0|, \dots, |a_{N-1}|$'in ortalaması $\alpha$'nın üstünde olduğu sürece tabloya $(B - 1) N$ sıfır ekleyin ve $N$'nin yerine $BN$ koyun
3. $g = a$ olsun ve bütün $N$ sayının küpüyle başlayın
4. bir küp için: $|a_j|$'nin üzerindeki ortalaması $\alpha$'nın üstündeyse bu bir durma küpüdür ve içindeki her $j$ için $g_j$'yi $a$'nın küp üzerindeki ortalaması yapın. Değilse ve küpte birden çok sayı varsa, alt küplerinin her biri için 4. adımı uygulayın
5. $g$'yi ve durma küplerini döndürün; $b = a - g$
:::

2\. adım gereklidir, çünkü bir durma küpü tablonun küpünden büyük olabilir. Adım sayısı en çok son $N$'nin sabit bir katıdır.

```go file=examples/N13/singular/singular.go region=decompose
F, S := sums(a)
for F[len(a)] > alpha*float64(len(a)) {
    a = append(a[:len(a):len(a)], make([]float64, (kids-1)*len(a))...)
    F, S = sums(a)
}
g = append(g, a...)
var cut func(lo, size int)
cut = func(lo, size int) {
    hi, n := lo+size, float64(size)
    if F[hi]-F[lo] > alpha*n {
        for j := lo; j < hi; j++ {
            g[j] = (S[hi] - S[lo]) / n
        }
        stop = append(stop, Run{lo, size})
    } else if size > 1 {
        for q := lo; q < hi; q += size / kids {
            cut(q, size/kids)
        }
    }
}
cut(0, len(a))
```

İkinci türevler için simit üzerinde, $x_1$ ve $x_2$'de periyodu $1$ olan fonksiyonlarla çalışırız. Orada $R_j$, $\hat f(k)$ katsayısını $k \ne 0$ için $-i k_j / |k|$ ile, $k = 0$ için $0$ ile çarpar. $f = \Delta u$ ise $f$'nin ortalaması $0$'dır ve @eq:hcz-second-derivatives içindeki gibi $\partial_i \partial_j u = -R_i R_j f$'dir.

::: algorithm alg:hcz-riesz (Bir simit üzerinde Riesz dönüşümü)
1. girdi: $N = 2^m$ olmak üzere $0 \le p, q < N$ için $f(\frac pN, \frac qN)$ değerleri ve $j \in \{1, 2\}$
2. $k_1, k_2 \in \{-\frac N2, \dots, \frac N2 - 1\}$ için $F(k)$ ayrık Fourier dönüşümünü hesaplayın
3. $F(k)$'nin yerine $k \ne 0$ için $-i \frac{k_j}{|k|} F(k)$, $F(0)$'ın yerine $0$ koyun
4. ters dönüşümü döndürün
:::

```go file=examples/N13/singular/singular.go region=riesz
return Multiply(f, n, func(k1, k2 float64) complex128 {
    if k1 == 0 && k2 == 0 {
        return 0
    }
    k := [2]float64{k1, k2}
    return complex(0, -k[j-1]/math.Hypot(k1, k2))
})
```

Hızlı dönüşümle bu, $O(N^2 \log N)$ adım alır. Frekansları $\frac N2$'nin altında olan trigonometrik polinomlar için kesindir. Ortalaması $0$ olan $f$ için testler $R_1^2 f + R_2^2 f = -f$'yi $12$ basamağa kadar doğrular. @exr:hcz-compute, $\partial_1 \partial_2 u$ ve $\Delta u$'nun $L^p$'deki normlarını karşılaştırmak için programı kullanır.

::: check chk:hcz-computing
1. @alg:hcz-decomposition algoritmasını doğru üzerinde $3, -1, 0, 0$ tablosuna $\alpha = \frac32$ ile uygulayın.
2. $N = 1$, $B = 4$ ve $\alpha = \frac18$ ile $1$ tablosu için hangi küpleri bulur?
3. $f(x) = \cos 2\pi (3 x_1 + 4 x_2)$ için $R_1 f$ simit üzerinde hangi fonksiyondur?
:::
