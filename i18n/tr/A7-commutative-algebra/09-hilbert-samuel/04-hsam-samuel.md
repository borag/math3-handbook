---
title: "Hilbert-Samuel fonksiyonu"
source: content/A7-commutative-algebra/09-hilbert-samuel/04-hsam-samuel.md
source_hash: "f16046c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan bölümün sonuna kadar $(A, \mathfrak{m}, k)$ bir yerel Noether halkasıdır. Derecelendirmesi yoktur, ama $A/\mathfrak{m}^n$ bölüm halkalarının uzunlukları onu katman katman sayar. $\mathfrak{m}$'den başka ideallere de izin vermek işe yarar.

::: definition def:hsam-ideal-of-definition (Tanım ideali)
Bir $N \ge 1$ için $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$ olan bir $\mathfrak{q}$ idealine $(A, \mathfrak{m}, k)$'nin bir **tanım ideali** (ideal of definition) denir.
:::

::: lean def:hsam-ideal-of-definition
:::

Bir $\mathfrak{q} \subseteq \mathfrak{m}$ ideali için aşağıdakiler denktir.

1. $\mathfrak{q}$ bir tanım idealidir.
2. $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$'dir ya da buna denk olarak $\mathfrak{q}$'yu içeren biricik asal $\mathfrak{m}$'dir.
3. $A/\mathfrak{q}$ halkası Artin halkasıdır ya da buna denk olarak $\ell(A/\mathfrak{q})$ sonludur.

$\mathfrak{m}^N \subseteq \mathfrak{q}$ ise $\mathfrak{q}$'yu içeren bir asal $\mathfrak{m}^N$'yi, dolayısıyla $\mathfrak{m}$'yi içerir. Radikal, $\mathfrak{q}$'yu içeren asalların kesişimidir (@cor:prsp-radical-primes), dolayısıyla 1. madde 2. maddeyi verir. 2. maddede $\mathfrak{m}$'nin bir kuvveti @prop:nart-radical-power gereğince $\mathfrak{q}$ içindedir. Ayrıca 2. madde, $A/\mathfrak{q} \ne 0$ Noether halkasının boyutunun $0$ olduğunu söyler; bu, @thm:nart-akizuki gereğince 3. maddedir.

Örneğin $\mathfrak{q} = (x^2, y^2)$, $A = k[x, y]_{(x, y)}$'nin bir tanım idealidir, çünkü $\mathfrak{m}^3 \subseteq \mathfrak{q}$ olur. Uzunlukları $\ell(A/\mathfrak{q}^n) = 2n(n + 1)$'dir (@exr:hsam-independent).

## Uzunluklar polinomdur

::: theorem thm:hsam-samuel (Samuel teoremi)
$(A, \mathfrak{m}, k)$ bir yerel Noether halkası, $\mathfrak{q}$, $r$ elemanla üretilen bir tanım ideali ve $M$ sonlu üreteçli bir $A$-modülü olsun. O zaman her $n \ge 0$ için $\ell(M/\mathfrak{q}^nM)$ sonludur. Şu koşulu sağlayan biricik bir $\chi_{\mathfrak{q}, M} \in \mathbb{Q}[n]$ polinomu vardır:
$$ \chi_{\mathfrak{q}, M}(n) = \ell(M/\mathfrak{q}^nM) \qquad \text{yeterince büyük şu değerlerin her biri için: } n , $$
ve derecesi en çok $r$'dir.
:::

::: proof
@lem:hsam-associated-graded gereğince $\operatorname{gr}_{\mathfrak{q}}(A)$ halkası, Artin halkası olan $A/\mathfrak{q}$ üzerinde $1$. dereceden $r$ elemanla üretilir ve $\operatorname{gr}_{\mathfrak{q}}(M)$ onun üzerinde sonlu üreteçlidir. Demek ki @thm:hsam-hilbert uygulanır. $H(n) = \ell(\mathfrak{q}^nM/\mathfrak{q}^{n + 1}M)$ fonksiyonunun değerleri sonludur ve bu fonksiyon büyük $n$ için derecesi en çok $r - 1$ olan bir polinomdur. Burada $A/\mathfrak{q}$ üzerindeki ve $A$ üzerindeki uzunluk aynıdır, çünkü alt modüller aynıdır. $M \supseteq \mathfrak{q}M \supseteq \dots \supseteq \mathfrak{q}^nM$ zinciri ve toplamsallık şunu verir:
$$ \ell(M/\mathfrak{q}^nM) = \sum_{i = 0}^{n - 1} \ell(\mathfrak{q}^iM/\mathfrak{q}^{i + 1}M) = \sum_{i = 0}^{n - 1} H(i) . $$ {#eq:hsam-sum}
Demek ki bu uzunluk sonludur ve $n$'den $n + 1$'e farkı $H(n)$'dir. @lem:hsam-difference gereğince büyük $n$ için derecesi en çok $r$ olan bir polinomdur.
:::

::: lean thm:hsam-samuel
:::

::: definition def:hsam-samuel-function (Hilbert-Samuel fonksiyonu)
@thm:hsam-samuel teoremindeki durumda $n \mapsto \ell(M/\mathfrak{q}^nM)$ fonksiyonuna $M$'nin $\mathfrak{q}$'ya göre **Hilbert-Samuel fonksiyonu** (Hilbert-Samuel function), $\chi_{\mathfrak{q}, M}$'ye ise **Hilbert-Samuel polinomu** (Hilbert-Samuel polynomial) denir. $M = A$ ve $\mathfrak{q} = \mathfrak{m}$ için $A$'nın fonksiyonundan ve polinomundan söz ederiz.
:::

::: lean def:hsam-samuel-function
:::

Şimdi ortada iki fonksiyon vardır. $\operatorname{gr}_{\mathfrak{m}}(A)$'nın Hilbert fonksiyonu her katmanın büyüklüğünü verir. Hilbert-Samuel fonksiyonu katmanları toplar, dolayısıyla katmanlar büyük $n$ için sıfır olmadığında derecesi bir fazladır. Büyük $n$ için geçerli bir polinom özdeşliği, uzunluğun her zaman $0$ olduğu $n = 0$'da geçerli olmayabilir.

::: proposition prop:hsam-independent (Derece ideale bağlı değildir)
$M$ sonlu üreteçli bir $A$-modülü olsun. $\chi_{\mathfrak{q}, M}$'nin derecesi, $A$'nın bütün $\mathfrak{q}$ tanım idealleri için aynıdır. $M \ne 0$ ise bu derece en az $0$'dır.
:::

::: proof
$\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$ olsun. O zaman her $n$ için $\mathfrak{m}^{Nn}M \subseteq \mathfrak{q}^nM \subseteq \mathfrak{m}^nM$ olur, dolayısıyla büyük $n$ için şu geçerlidir:
$$ \chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn) . $$
Dıştaki polinomların dereceleri aynıdır ve üçünden hiçbiri büyük $n$ için negatif değer almaz. Demek ki ortadakinin derecesi de budur. $M \ne 0$ ise Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $M \ne \mathfrak{q}M$ olur. Demek ki uzunluklar $n \ge 1$ için en az $1$'dir ve polinom sıfır değildir.
:::

::: lean prop:hsam-independent
:::

Bu dereceyi $d(M)$ ile gösteriyoruz. Demek ki $M \ne 0$ için $d(M) \ge 0$ ve $d(0) = -\infty$ olur.

## Bir noktada hiperyüzeyler

::: proposition prop:hsam-hypersurface-lengths (Bir hiperyüzey için uzunluklar)
$k$ bir cisim ve $r \ge 1$ olsun.

1. $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ için $R/\mathfrak{M}^n$'nin uzunluğu her $n \ge 0$ için $\binom{n + r - 1}{r}$'dir.
2. $f$, mertebesi $s \ge 1$ olan, sıfırdan farklı bir polinom olmak üzere $A = R/(f)$ olsun. O zaman $n \ge s$ için $\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r}$ ve $n \le s$ için $\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r}$ olur.
:::

::: proof
1. @eq:hsam-gr-regular gereğince $\mathfrak{M}^i/\mathfrak{M}^{i + 1}$ katmanının boyutu $\binom{i + r - 1}{r - 1}$'dir. $i < n$ üzerinden toplam, Pascal kuralı ve tümevarım gereğince $\binom{n + r - 1}{r}$'dir.
2. @lem:hsam-lowest-form gereğince $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ katmanı, $k[x_1, \dots, x_r]/(f_s)$'nin $i$ dereceli parçasıdır. Boyutu, derecesi $i$ olan formların sayısı eksi derecesi $i - s$ olan formların sayısıdır. 1. maddedeki gibi $i < n$ üzerinden toplayın.
:::

::: lean prop:hsam-hypersurface-lengths
:::

Bir düzlem eğrisi için $r = 2$ ve $\binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$'dir. Demek ki şu olur:
$$ \ell(A/\mathfrak{m}^n) = sn - \binom{s}{2} \qquad \text{şu değerler için: } n \ge s . $$ {#eq:hsam-curve-length}
Düğüm ve sivri nokta için $s = 2$'dir. Katmanları $1, 2, 2, 2, \dots$'dir ve uzunluk her $n \ge 1$ için $2n - 1$'dir (@fig:hsam-samuel). $n = 0$'da uzunluk $-1$ değil $0$'dır. Koni için $r = 3$ ve $s = 2$'dir ve $1, 3, 5, \dots$ katmanlarının toplamı $\ell(A/\mathfrak{m}^n) = n^2$'dir. $1$ ve $2$ dereceleri, eğrilerin ve yüzeyin boyutlarıdır.

::: figure fig:hsam-samuel {fig=a7-hsam-samuel width=0.65}
Düğüm için $A/\mathfrak{m}^n$'nin uzunlukları. İlk basamağın yüksekliği $1$, sonraki her basamağınki $2$'dir, dolayısıyla $n = 1$'den itibaren değerler $2n - 1$'dir.
:::

::: algorithm alg:hsam-samuel (Bir düzlem eğrisinin Hilbert-Samuel fonksiyonu)
Girdi: katsayılar tablosu olarak, sıfırdan farklı ve $f(0, 0) = 0$ olan bir $f \in k[x, y]$ polinomu ve bir $n \ge 0$ tam sayısı. Çıktı: $f = 0$ eğrisinin orijindeki $A$ yerel halkası için $A/\mathfrak{m}^n$'nin uzunluğu. $s$, $f$'nin mertebesi olmak üzere $i$. katmanın uzunluğu $\min(i + 1, s)$'dir.

```go file=examples/A7/hilbert/hilbert.go region=samuel
// Curve holds the nonzero coefficients of f, with the key {i, j} for x^i y^j.
type Curve map[[2]int]int

// Order returns the least degree of a term of f, for f not zero.
func Order(f Curve) int {
    s := -1
    for m, c := range f {
        if d := m[0] + m[1]; c != 0 && (s < 0 || d < s) {
            s = d
        }
    }
    return s
}

// Samuel returns the length of A/m^n for the local ring A of the curve
// f = 0 at the origin, for f not zero with f(0, 0) = 0.
func Samuel(f Curve, n int) int {
    s, total := Order(f), 0
    for i := 0; i < n; i++ {
        total += min(i+1, s)
    }
    return total
}
```
:::

::: check chk:hsam-samuel
1. Sivri nokta için $\mathfrak{q} = (x)$ ile $\ell(A/\mathfrak{q}^n)$'yi bulun ve @prop:hsam-independent önermesini kontrol edin.
2. $\mathbb{Z}_{(p)}$'nin ve $k[x]/(x^3)$'ün Hilbert-Samuel fonksiyonunu hesaplayın.
3. $x^3 + y^3 = x^5$ eğrisi için orijinde $\ell(A/\mathfrak{m}^n)$ nedir?
:::
