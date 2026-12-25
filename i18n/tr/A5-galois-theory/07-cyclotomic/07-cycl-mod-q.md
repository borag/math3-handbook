---
title: Asal sayı modülünde siklotomik polinomlar
source: content/A5-galois-theory/07-cyclotomic/07-cycl-mod-q.md
source_hash: "28499eaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\Phi_n$, $\mathbb{Q}$ üzerinde indirgenemezdir ama bir $q$ asalı modülünde çarpanlara ayrılabilir. A4, $q \nmid n$ olduğunda çarpanların derecelerini bulmuştu (@prop:irrt-cyclotomic-mod-q). Burada Bölüm 5'in Frobenius otomorfizması aynı cevabı tek satırda verir. Bunun bir sonucu, $q \equiv 1 \pmod n$ olan asallar için Öklid'in yöntemiyle yapılan ispattır.

## Çarpanlara ayırma

$q$, $q \nmid n$ olan bir asal olsun. $e$ de $q$'nun $n$ modülündeki mertebesi olsun, yani $q^e \equiv 1 \pmod n$ olan en küçük $e \geq 1$ sayısı. $\Phi_n$'nin $\mathbb{F}_q[x]$ içindeki görüntüsünü $\bar\Phi_n$ ile gösterelim.

::: theorem thm:cycl-mod-q (Asal sayı modülünde siklotomik polinomlar)
$q$, $q \nmid n$ olan bir asal ve $e$, $q$'nun $n$ modülündeki mertebesi olsun. O zaman $\bar\Phi_n$, $\mathbb{F}_q[x]$ içinde her biri $e$ dereceli, birbirinden farklı $\varphi(n)/e$ tane monik indirgenemez polinomun çarpımıdır. Özel olarak:

1. $\bar\Phi_n$ ancak ve ancak $q \equiv 1 \pmod n$ ise doğrusal çarpanların çarpımıdır;
2. $\bar\Phi_n$ ancak ve ancak $q$, $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunu üretiyorsa indirgenemezdir.
:::

::: proof
$F$, $x^n - 1$ polinomunun $\mathbb{F}_q$ üzerindeki bir parçalanma cismi olsun. @prop:cycl-roots-cyclic gereğince, $n$. dereceden birim kökleri $n$ mertebeli bir devirli grup oluşturur. Önce her $d \mid n$ için $\bar\Phi_d$ polinomunun, mertebesi $d$ olan $\beta \in F$ elemanları üzerinden $x - \beta$ çarpımı olduğunu gösterelim. @prop:cycl-product eşitliğini $q$ modülünde indirgemek $x^d - 1 = \prod_{c \mid d} \bar\Phi_c$ verir. $x^d - 1$ polinomunun köklerini mertebelerine göre gruplamak da $x^d - 1 = \prod_{c \mid d} \prod_{\operatorname{ord}\beta = c} (x - \beta)$ verir. $d$ üzerinden tümevarımla $c < d$ için çarpanlar aynıdır. Bunları $F[x]$ içinde sadeleştirmek $d$ için iddiayı verir.

$\beta \in F$ elemanının mertebesi $n$ olsun. @prop:ffld-conjugates gereğince, $\beta$'nın $\mathbb{F}_q$ üzerindeki eşlenikleri $\beta, \beta^q, \beta^{q^2}, \dots$ elemanlarıdır, yani $\beta$'nın Frobenius otomorfizması altındaki yörüngesidir. Şimdi $\beta^{q^k} = \beta$ eşitliği ancak ve ancak $q^k \equiv 1 \pmod n$ ise sağlanır, bu yüzden yörüngenin $e$ elemanı vardır. Yani $\beta$'nın minimal polinomunun derecesi $e$'dir. $\bar\Phi_n$'nin her indirgenemez çarpanı köklerinden birinin minimal polinomudur, dolayısıyla derecesi $e$'dir. $x^n - 1$ polinomunun katlı kökü olmadığı için çarpanlar birbirinden farklıdır. Sayıları $\varphi(n)/e$'dir.

Madde 1 $e = 1$ durumudur. Madde 2 $e = \varphi(n)$ durumudur: bu durumda $q$'nun kuvvetleri $\varphi(n)$ mertebeli grubu doldurur.
:::

::: lean thm:cycl-mod-q
:::

İspat, Galois eşlemesinin küçük bir örneğidir. $F$'nin Frobenius otomorfizması ilkel köklere $\beta \mapsto \beta^q$ olarak etki eder, bu da $q \in (\mathbb{Z}/n\mathbb{Z})^\times$ elemanının etkisidir. $\bar\Phi_n$'nin çarpanları, $q$'nun ürettiği alt grubun yan kümelerine karşılık gelir.

::: example ex:cycl-phi7-mod-q (Küçük asallar modülünde Φ_7 polinomu)
2'nin 7 modülündeki kuvvetleri $2, 4, 1$'dir, yani $e = 3$ ve $\Phi_7$, 2 modülünde iki kübik polinomun çarpımıdır:
$$ x^6 + x^5 + \dots + 1 \equiv (x^3 + x + 1)(x^3 + x^2 + 1) \pmod 2 . $$
$q = 3$ için mertebe 6'dır ve $\Phi_7$, 3 modülünde indirgenemezdir. $q = 13$ için mertebe 2'dir ve üç tane ikinci dereceden çarpan elde edilir. $q = 29 = 4 \cdot 7 + 1$ için mertebe 1'dir ve $\Phi_7$'nin $\mathbb{F}_{29}$ içinde altı kökü vardır, bunlar mertebesi 7 olan elemanlardır. @fig:cycl-mod-q içindeki resim, 50'den küçük asallar için örüntüyü gösterir.
:::

::: figure fig:cycl-mod-q {fig=a5-cycl-mod-q width=0.95}
$q \neq 7$ olan her $q < 50$ asalı modülünde $\Phi_7$ polinomunun çarpan dereceleri, çarpanlara bölünmüş çubuklar olarak. Renk, $q$'nun 7 modülündeki mertebesi $e$'yi gösterir: $e = 1$ için altı doğrusal çarpan ($q = 29, 43$), $e = 2$ için üç ikinci dereceden çarpan, $e = 3$ için iki kübik, $e = 6$ için bir altıncı dereceden çarpan. Mertebeler yalnızca $q \bmod 7$ değerine bağlıdır.
:::

Dereceler çarpanlara ayırmadan hesaplanabilir. Algoritma $q$'nun mertebesini bulur ve $e$ sayısının $\varphi(n)/e$ kopyasını döndürür. `TestModQ` testi onu A4'teki deneme bölmesiyle yapılan çarpanlara ayırmayla karşılaştırır. $n \leq 30$, $q < 50$, $q \nmid n$ ve $q^{\varphi(n)/2} \leq 10^5$ koşullarını sağlayan 224 ikiliyi denetler.

::: algorithm alg:cycl-mod-q (Bir siklotomik polinomun q modülünde çarpan dereceleri)
1. $e \gets$ $q^k \equiv 1 \pmod n$ olan en küçük $k \geq 1$
2. $e$ derecesinin $\varphi(n)/e$ kopyasını döndürün
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=modq
// ModQDegrees returns the degrees of the irreducible factors of Phi_n
// modulo a prime q that does not divide n: phi(n)/e factors, each of
// degree e, the order of q modulo n. The Frobenius map a -> a^q acts on
// the primitive n-th roots as zeta -> zeta^q, and its orbits have e
// elements.
func ModQDegrees(n, q int) []int {
    if n == 1 {
        return []int{1}
    }
    e := MultOrder(q, n)
    ds := make([]int, Totient(n)/e)
    for i := range ds {
        ds[i] = e
    }
    return ds
}
```

## 1'e denk asallar

Teoremin 1. maddesinin, $\Phi_n$ polinomunun tam sayılardaki değerleri için bir karşıtı vardır.

::: proposition prop:cycl-primes-1-mod-n (n modülünde 1'e denk asallar)
1. $a$ bir tam sayı ve $q$, $q \nmid n$ olan bir asal olsun. $q$, $\Phi_n(a)$ sayısını bölüyorsa $q \equiv 1 \pmod n$ olur.
2. Her $n \geq 1$ için $q \equiv 1 \pmod n$ olan sonsuz sayıda asal vardır.
:::

::: proof
1. $\bar a \in \mathbb{F}_q$ sınıfı $\bar\Phi_n$ polinomunun bir köküdür. @thm:cycl-mod-q teoreminin ispatı gereğince $\mathbb{F}_q^\times$ içinde mertebesi $n$'dir. Lagrange teoremi gereğince $n$, $q - 1$ sayısını böler.

2. $n = 1$ için her asal uygundur, bu yüzden $n \geq 2$ olsun. $q_1, \dots, q_r$ sayılarının $\equiv 1 \pmod n$ olan bütün asallar olduğunu varsayalım ve $a = nq_1 \cdots q_r$ alalım. $\Phi_n(0) = 1$ olduğundan, $a$'nın her asal çarpanı modülünde $\Phi_n(a) \equiv 1$ olur. Ayrıca $\lvert\Phi_n(a)\rvert > 1$'dir: her ilkel $\zeta$ kökü 1'den farklıdır, bu yüzden $\lvert a - \zeta\rvert^2 = a^2 - 2a\operatorname{Re}\zeta + 1 > (a - 1)^2 \geq 1$ olur. $q$, $\Phi_n(a)$ sayısının bir asal çarpanı olsun. O zaman $q \nmid a$ olur, dolayısıyla $q \nmid n$ ve $q$, $q_i$ sayılarının hiçbiri değildir. Madde 1'den $q \equiv 1 \pmod n$ bulunur, bu bir çelişkidir.
:::

::: lean prop:cycl-primes-1-mod-n
:::

$n = 7$ ve $a = 7$ için $\Phi_7(7) = (7^7 - 1)/6 = 137\,257 = 29 \cdot 4733$ olur ve iki çarpan da $\equiv 1 \pmod 7$'dir. `TestPrimeFactors` testi 1. maddeyi pek çok $n$ ve $a$ için denetler. Dirichlet teoremi, $\gcd(a, n) = 1$ olan her $a, a + n, a + 2n, \dots$ aritmetik dizisinde sonsuz sayıda asal olduğunu söyler. İspatı analiz ister, oysa $a = 1$ durumu için yalnızca $\Phi_n$ yeterliydi.

::: check chk:cycl-mod-q
1. $\Phi_{12}$, 5 modülünde kaç çarpana ve hangi derecelere ayrılır? 13 modülünde?
2. Hangi $q$ asalları için $\Phi_5$ polinomu $q$ modülünde indirgenemezdir?
3. $\Phi_5(2) = 31$ ve $\Phi_5(3)$ sayılarının birer asal çarpanını bulun ve her birinin $\equiv 1 \pmod 5$ olduğunu kontrol edin.
:::
