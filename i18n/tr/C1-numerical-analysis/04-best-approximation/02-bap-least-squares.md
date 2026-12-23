---
title: En küçük kareler ve ortogonal polinomlar
source: content/C1-numerical-analysis/04-best-approximation/02-bap-least-squares.md
source_hash: "1f98e44c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunu $[0, 1]$ aralığında 2-normunda $p(x) = c_0 + c_1 x + \dots + c_{n - 1} x^{n - 1}$ polinomuyla yaklaşık olarak yazalım. @prop:bap-unique-2-norm gereğince hata her $x^{i}$ ile ortogonal olmalıdır. Bu, A1'deki [[normal-equations|normal denklemler]]i verir (@def:normal-equations):
$$ \sum_{j = 0}^{n - 1} \Bigl( \int_0^1 x^{i + j} \, dx \Bigr) c_j = \int_0^1 x^{i} f(x) \, dx \qquad (i = 0, \dots, n - 1) . $$ {#eq:bap-normal}
Bu matrisin ünlü bir adı vardır.

::: definition def:bap-hilbert (Hilbert matrisi)
$n$ mertebeli **Hilbert matrisi** (Hilbert matrix), elemanları $(H_n)_{ij} = 1/(i + j + 1)$, $i, j = 0, \dots, n - 1$ olan $n \times n$ boyutlu $H_n$ matrisidir. Bu matris, tek terimlilerin $[0, 1]$ üzerindeki Gram matrisidir: $\int_0^1 x^{i} x^{j} \, dx$.
:::

::: lean def:bap-hilbert
:::

$c \ne 0$ için $c^{\mathsf T} H_n c = \int_0^1 p(x)^2 \, dx > 0$ olduğundan $H_n$ simetrik ve pozitif tanımlıdır. Ama koşul sayısı, @fig:bap-hilbert içindeki resimde görüldüğü gibi, hızla büyür. $n = 12$ için $10^{16}$'yı aşar. Bu yüzden 11. dereceden normal denklemler çift duyarlıkta bütün basamakları kaybedebilir. Nedeni, $x^{10}$ ve $x^{11}$ vektörlerinin 2-normunda neredeyse paralel olmasıdır: aralarındaki açı yaklaşık $0.045$ radyandır, yani 3 dereceden küçüktür.

::: figure fig:bap-hilbert {fig=c1-bap-hilbert width=0.75}
Hilbert matrisinin $\kappa_2(H_n)$ koşul sayısı, $n$'ye göre, 10'un kuvvetleriyle ölçeklenmiş eksende. $n = 2$ için $19.3$, $n = 10$ için $1.6 \cdot 10^{13}$ olur ve $n = 12$ iken $1/u \approx 10^{16}$ değerini (kesikli çizgi) aşar. Her yeni satır onu 25 ile 34 arasında bir çarpanla çarpar.
:::

Çare, daha iyi bir tabandır. Taban ortogonal ise normal denklemlerin matrisi köşegendir ve her katsayı tek bir iç çarpımdır.

## Ortogonal polinomlar

$w$, $(a, b)$ üzerinde bir ağırlık fonksiyonu olsun: sürekli, $(a, b)$ üzerinde pozitif ve her $k$ için $\int_a^b \lvert x \rvert^{k} w(x) \, dx$ sonlu. Bu fonksiyon şu [[inner-product|iç çarpım]]ı verir:
$$ \langle f, g \rangle = \int_a^b f(x) g(x) w(x) \, dx . $$ {#eq:bap-weighted}

::: definition def:bap-orthogonal-polynomials (Ortogonal polinomlar)
$\deg p_k = k$ olan ve $j \ne k$ için $\langle p_j, p_k \rangle = 0$ sağlayan $p_0, p_1, p_2, \dots$ polinom dizisine $w$ ağırlığı için **ortogonal polinomlar** (orthogonal polynomials) dizisi denir. Her $p_k$'nin baş katsayısı 1 ise dizi moniktir.
:::

::: lean def:bap-orthogonal-polynomials
:::

$1, x, x^2, \dots$ üzerine uygulanan [[gram-schmidt|Gram-Schmidt yöntemi]] (@thm:gram-schmidt) böyle bir dizi verir. Dizi, her $p_k$'de bir çarpan farkıyla tektir: $\mathcal{P}_{k - 1}$ ile ortogonal olan en çok $k$ dereceli polinomlar 1 boyutlu bir uzay oluşturur. $p_0, \dots, p_n$, $\mathcal{P}_n$ uzayının ortogonal tabanı olduğundan, ağırlıklı 2-normunda $n$. dereceden en iyi yaklaşım şudur:
$$ p^*(x) = \sum_{k = 0}^{n} \frac{\langle f, p_k \rangle}{\langle p_k, p_k \rangle} \, p_k(x) . $$ {#eq:bap-ls-orth}
Hiçbir matris çözülmez ve dereceyi artırmak, diğer terimleri değiştirmeden bir terim ekler.

Gram-Schmidt, $O(n^2)$ iç çarpıma mal olur ve kayan noktada ortogonalliği kaybedebilir. Çok daha kısa bir yol vardır.

::: theorem thm:bap-three-term (Üç terimli indirgeme bağıntısı) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
Bir $w$ ağırlığı için monik ortogonal polinomlar $p_0 = 1$, $p_1 = x - \alpha_0$ ve **üç terimli indirgeme bağıntısı**nı (three-term recurrence) sağlar:
$$ p_{k + 1}(x) = (x - \alpha_k) \, p_k(x) - \beta_k \, p_{k - 1}(x) \qquad (k \ge 1) , $$ {#eq:bap-three-term}
burada katsayılar şunlardır:
$$ \alpha_k = \frac{\langle x p_k, p_k \rangle}{\langle p_k, p_k \rangle} , \qquad \beta_k = \frac{\langle p_k, p_k \rangle}{\langle p_{k - 1}, p_{k - 1} \rangle} > 0 . $$
:::

::: proof
$x p_k - p_{k + 1}$ polinomunun derecesi en çok $k$'dir. Bu yüzden $\sum_{j \le k} c_j p_j$ biçiminde bir bileşimdir ve $c_j = \langle x p_k - p_{k + 1}, p_j \rangle/\langle p_j, p_j \rangle = \langle p_k, x p_j \rangle/\langle p_j, p_j \rangle$ olur. Burada $\langle p_{k + 1}, p_j \rangle = 0$ ve $\langle x p_k, p_j \rangle = \langle p_k, x p_j \rangle$ eşitliklerini kullandık. İkincisi $x$ gerçek olduğu için geçerlidir. $j \le k - 2$ için $x p_j$ polinomunun derecesi $k$'den küçüktür, dolayısıyla $p_k$ ile ortogonaldir ve $c_j = 0$ olur. $j = k$ için $c_k = \alpha_k$ buluruz. $j = k - 1$ için $x p_{k - 1} = p_k + q$ ve $\deg q < k$ olduğundan $c_{k - 1} = \langle p_k, p_k \rangle/\langle p_{k - 1}, p_{k - 1} \rangle = \beta_k$ olur. $k = 0$ durumu aynıdır, yalnızca $p_{-1}$ yoktur.
:::

Yani her yeni polinom için iki iç çarpım gerekir ve $p_0(x), \dots, p_n(x)$ değerlerini tek bir noktada hesaplamak $O(n)$ işleme mal olur. Bir karşı örnek, bağıntının $\langle x f, g \rangle = \langle f, x g \rangle$ simetrisine dayandığını gösterir. $\langle f, g \rangle + f'(0) g'(0)$ iç çarpımında $x$ ile çarpma simetrik değildir ve ortogonal polinomlar bütün önceki terimlere ihtiyaç duyar.

## Legendre polinomları

$[-1, 1]$ üzerinde $w = 1$ için, $P_k(1) = 1$ ile normalleştirilen ortogonal polinomlar **Legendre polinomları**dır (Legendre polynomials). Bunlar $P_0 = 1$, $P_1 = x$ ve şunu sağlar:
$$ (k + 1) P_{k + 1}(x) = (2k + 1) \, x P_k(x) - k P_{k - 1}(x) , $$ {#eq:bap-legendre}
Bir alıştırma bunu @thm:bap-three-term sonucundan türetir. Böylece $P_2 = \frac{1}{2}(3x^2 - 1)$, $P_3 = \frac{1}{2}(5x^3 - 3x)$ ve $\langle P_k, P_k \rangle = 2/(2k + 1)$ olur. @fig:bap-legendre içindeki resim ilk altısını gösterir.

::: figure fig:bap-legendre {fig=c1-bap-legendre width=0.75}
$[-1, 1]$ üzerinde $P_0, \dots, P_5$ Legendre polinomları; $P_5$ vurgulu. Hepsi $x = 1$ noktasında $1$ değerini alır ve $P_k$ aralığın içinde $k$ sıfıra sahiptir.
:::

Go fonksiyonu bunları indirgeme bağıntısıyla hesaplar:

```go file=examples/C1/approx/approx.go region=legendre
p := make([]float64, n+1)
p[0] = 1
if n > 0 {
    p[1] = x
}
for k := 1; k < n; k++ {
    p[k+1] = (float64(2*k+1)*x*p[k] - float64(k)*p[k-1]) / float64(k+1)
}
return p
```

$[-1, 1]$ üzerinde $e^{x}$ için, $\langle e^{x}, 1 \rangle = e - e^{-1}$ ve $\langle e^{x}, x \rangle = 2 e^{-1}$ ile @eq:bap-ls-orth, @sec:bap-normed içindeki $\sinh 1 + (3/e) x$ doğrusunu yine verir. Legendre tabanıyla 30. dereceden en küçük kareler uyumu, 1. dereceden uyumdan daha zor değildir. Tek terimli taban ise 11. derecede başarısız olur.

## Sıfırlar

@fig:bap-legendre içindeki $P_k$ polinomunun sıfırları gerçek, basit ve aralığın içindedir. Bu her ağırlık için geçerlidir ve Bölüm 6, bu sıfırları Gauss kuadratürünün düğümleri olarak kullanır.

::: proposition prop:bap-zeros-real (Ortogonal polinomların sıfırları) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
$k \ge 1$ için, $(a, b)$ üzerindeki bir $w$ ağırlığına göre ortogonal olan $p_k$ polinomunun $k$ tane farklı gerçek sıfırı vardır ve hepsi $(a, b)$ içindedir.
:::

::: proof
$z_1 < \dots < z_m$, $p_k$'nin $(a, b)$ içinde işaret değiştirdiği noktalar olsun ve $q(x) = (x - z_1) \cdots (x - z_m)$ alalım. $m = 0$ ise $q = 1$ olsun. O zaman $p_k q$, $(a, b)$ üzerinde işaret değiştirmez ve özdeş olarak sıfır değildir, dolayısıyla $\langle p_k, q \rangle \ne 0$ olur. $m < k$ ise $\deg q < k$ ve $\langle p_k, q \rangle = 0$ olurdu, bu yanlıştır. Demek ki $m \ge k$ ve $p_k$'nin derecesi $k$ olduğundan sıfırları tam olarak $z_1, \dots, z_k$'dır ve her biri basittir.
:::

::: pitfall pit:bap-monomial-normal
En küçük kareler polinom uyumlarını tek terimli tabanla kurmayın. @eq:bap-normal normal denklemleri, $[0, 1]$ üzerinde Hilbert matrisini içerir. Başka aralıklarda ise aynı türden ve aynı derecede kötü koşullu bir matris ortaya çıkar. Ortogonal bir taban kullanın ya da ayrık bir nokta kümesi üzerinde Bölüm 7'deki QR ayrışımını kullanın.
:::

::: check chk:bap-least-squares
1. $[0, 1]$ üzerinde $f(x) = x^2$ için en iyi doğrunun normal denklemlerini yazın ve çözün.
2. $[0, 1]$ üzerinde $w = 1$ için monik ortogonal $p_0$, $p_1$, $p_2$ polinomlarını bulun.
3. @eq:bap-legendre ile bulunan $P_2$ polinomunun $[-1, 1]$ üzerinde $1$ ile ortogonal olduğunu kontrol edin.
:::
