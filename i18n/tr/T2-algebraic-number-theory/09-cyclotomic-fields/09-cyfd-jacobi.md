---
title: "Jacobi toplamları ve kübik bir eğri"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/09-cyfd-jacobi.md
source_hash: "2fe005ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fermat'nın $x^3 + y^3 = 1$ denkleminin yalnızca iki rasyonel noktası vardır. Sonlu bir $\mathbb{F}_p$ cismi üzerinde yaklaşık $p$ noktası vardır ve $p$'den farkı aritmetik bir sayıdır. Bu kısımda onu birim köklerin toplamlarıyla buluyor ve $\mathbb{Z}[\omega]$ halkasını bir kez daha kullanıyoruz. Bu kısımda $p$, sonlu cismin asalıdır ve $\mathbb{Z}[\omega]$'daki birim köklerin mertebesi $3$'tür.

## Karakterler ve toplamlar

$\mathbb{F}_p^\times$'in bir karakteri, bu gruptan $\mathbb{C}^\times$'e bir $\chi$ homomorfizmasıdır. Değerleri birim köklerdir. $\chi_0$ aşikâr karakterinin bütün değerleri $1$'dir. Karakterleri $\chi_0(0) = 1$ ve $\chi \neq \chi_0$ için $\chi(0) = 0$ ile $0$'a genişletiyoruz. $\chi \neq \chi_0$ için $\sum_t \chi(t) = 0$ olur. $\chi \neq \chi_0$'ın Gauss toplamı $g(\chi) = \sum_{t \in \mathbb{F}_p}\chi(t)\zeta_p^t$'dir. T1'de Legendre sembolü için tanımlanmıştı (T1, @def:rcp-gauss-sum).

::: definition def:cyfd-jacobi (Jacobi toplamı)
$\mathbb{F}_p^\times$'in iki $\chi$ ve $\psi$ karakterinin **Jacobi toplamı** (Jacobi sum) şudur:
$$ J(\chi, \psi) = \sum_{t \in \mathbb{F}_p}\chi(t)\psi(1 - t) . $$ {#eq:cyfd-jacobi}
:::

::: lean def:cyfd-jacobi
:::

$\chi$ ve $\psi$'nin değerleri $n$-inci birim kökler ise $J(\chi, \psi)$, $\mathbb{Z}[\zeta_n]$'de bir siklotomik tam sayıdır. Mutlak değeri bütün durumlarda bilinir.

::: proposition prop:cyfd-jacobi (Jacobi toplamlarının değerleri)
$\chi$ ve $\psi$, $\mathbb{F}_p^\times$'in aşikâr olmayan karakterleri olsun.

(a) $J(\chi_0, \chi_0) = p$ ve $J(\chi_0, \chi) = J(\chi, \chi_0) = 0$.

(b) $J(\chi, \bar\chi) = -\chi(-1)$.

(c) $g(\chi)g(\bar\chi) = \chi(-1)p$ ve $\lvert g(\chi) \rvert = \sqrt p$.

(d) $\chi\psi \neq \chi_0$ ise $g(\chi)g(\psi) = J(\chi, \psi)\,g(\chi\psi)$ ve $\lvert J(\chi, \psi) \rvert = \sqrt p$ olur.
:::

::: lean prop:cyfd-jacobi
:::

@exr:cyfd-jacobi ispatı ister. Bütün maddeler toplama sırasının değiştirilmesidir. @fig:cyfd-jacobi, mertebesi $3$ olan karakterler için (d) maddesini gösterir.

## Noktaları saymak

$p \equiv 1 \pmod 3$ olsun ve $\chi$ mertebesi $3$ olan bir karakter olsun. $x^3 = a$ olan $x \in \mathbb{F}_p$'lerin sayısı şudur:
$$ \chi_0(a) + \chi(a) + \bar\chi(a) . $$ {#eq:cyfd-cube-count}
$a = 0$ için bu $1$'dir. $a \neq 0$ için $3$ ya da $0$'dır. $a$ bir küp ise üç terim de $1$'dir ve $\mathbb{F}_p$, $1$'in üç küpkökünü içerdiğinden üç küpkök vardır. $a$ bir küp değilse $\chi(a)$, $\omega$ ya da $\omega^2$'dir ve toplam $1 + \omega + \omega^2 = 0$'dır.

::: theorem thm:cyfd-cubic-count (Kübik bir eğrinin noktaları) {lean="none: the count of the points modulo p through the form of 4p as A squared plus 27 times B squared is a long computation with cubic characters that Mathlib does not have"}
$p \equiv 1 \pmod 3$ bir asal olsun. Şu koşulları sağlayan $A$ ve $B$ tam sayıları vardır:
$$ 4p = A^2 + 27B^2 \quad \text{ve} \quad A \equiv 1 \pmod 3 . $$ {#eq:cyfd-four-p}
Bunlar $A$ ve $\lvert B \rvert$'yi tek bir biçimde belirler. $x^3 + y^3 = 1$ olan $(x, y) \in \mathbb{F}_p^2$ çiftlerinin sayısı $p - 2 + A$'dır.
:::

::: proof
*Sayım.* @eq:cyfd-cube-count gereğince noktaların sayısı şudur:
$$ \sum_{t \in \mathbb{F}_p}\bigl(\chi_0(t) + \chi(t) + \bar\chi(t)\bigr)\bigl(\chi_0(1 - t) + \chi(1 - t) + \bar\chi(1 - t)\bigr) . $$
Bu, dokuz Jacobi toplamının toplamıdır. @prop:cyfd-jacobi gereğince $J(\chi_0, \chi_0)$ terimi $p$'dir, $\chi_0$ içeren öteki dört terim ise $0$'dır. $\chi(-1) = \chi((-1)^3) = \chi(-1)^3 = 1$'dir, dolayısıyla $J(\chi, \bar\chi)$ ve $J(\bar\chi, \chi)$, $-1$'dir. Geriye son iki terim, $J = J(\chi, \chi)$ ve $J(\bar\chi, \bar\chi) = \bar J$ kalır. Demek ki noktaların sayısı $p - 2 + J + \bar J$'dir. $A = J + \bar J$ koyuyoruz.

*Denklik.* @prop:cyfd-jacobi gereğince $g(\chi)^2 = J\,g(\bar\chi)$ ve $g(\chi)g(\bar\chi) = p$ olur. Demek ki $g(\chi)^3 = pJ$'dir. Bütün cebirsel tam sayıların halkasında $3$ modülünde üçüncü kuvvet toplamsaldır, dolayısıyla şu geçerlidir:
$$ g(\chi)^3 \equiv \sum_{t \neq 0}\chi(t)^3\zeta_p^{3t} = \sum_{t \neq 0}\zeta_p^{3t} = -1 \pmod 3 . $$
$p \equiv 1 \pmod 3$ ile $J \equiv -1 \pmod 3$ elde ederiz. Demek ki $\frac{J+1}{3}$, $\mathbb{Q}(\omega)$'da bir cebirsel tam sayıdır ve $\mathbb{Z}[\omega]$'nın içindedir. $a$ ve $b$ tam sayılarıyla $J = a + b\omega$ yazın. O zaman $a \equiv -1$ ve $b \equiv 0 \pmod 3$ olur. Demek ki $A = J + \bar J = 2a - b \equiv 1 \pmod 3$ olur. $b = 3B$ olsun. $\lvert J \rvert^2 = p$'den şunu elde ederiz:
$$ 4p = 4(a^2 - ab + b^2) = (2a - b)^2 + 3b^2 = A^2 + 27B^2 . $$

*Biriciklik.* $4p = A^2 + 27B^2$ olsun. O zaman $A$ ve $B$'nin paritesi aynıdır. Demek ki
$$ \pi = \frac{A + 3B\sqrt{-3}}{2} = \frac{A + 3B}{2} + 3B\omega $$
$\mathbb{Z}[\omega]$'nın içindedir ve $\operatorname{N}(\pi) = p$'dir. $3$ modülünde bir tam sayıya denktir ve $3 \nmid p$ olduğundan bu tam sayı $0$ değildir. Demek ki $\pi \equiv \pm1 \pmod 3$ olur. $\pi'$, ikinci bir $A', B'$ çözümünden aynı biçimde gelsin. İki sayı da $p$'nin üstündeki bir asalı üretir ve böyle yalnızca iki asal vardır: $(\pi)$ ve $(\bar\pi)$. $B'$'nün işaretini değiştirebiliriz, dolayısıyla $(\pi') = (\pi)$ olsun. O zaman bir $u$ birimiyle $\pi' = u\pi$ ve $u \equiv \pm1 \pmod 3$ olur. @lem:cyfd-unit-three gereğince $u = \pm1$'dir, dolayısıyla $A' = \pm A$ ve $B' = \pm B$ olur. $A \equiv A' \equiv 1 \pmod 3$ ise $A' = A$ olur.
:::

::: figure fig:cyfd-jacobi {fig=t2-cyfd-jacobi width=0.95}
$p = 7$, $13$ ve $19$ için, mertebesi $3$ olan bir karakterin $J(\chi, \chi)$ Jacobi toplamı, $\mathbb{Z}[\omega]$ halkasında. Yarıçapı $\sqrt p$ olan çemberin üzerindedir. $A$ sayısı, gerçek kısmının iki katıdır.
:::

::: example ex:cyfd-counts (Beş sayım)
| $p$ | $7$ | $13$ | $19$ | $31$ | $37$ |
|---|---|---|---|---|---|
| $A$ | $1$ | $-5$ | $7$ | $4$ | $-11$ |
| $\lvert B \rvert$ | $1$ | $1$ | $1$ | $2$ | $1$ |
| nokta | $6$ | $6$ | $24$ | $33$ | $24$ |

$p = 7$ için küpler $0, 1, 6$'dır. Bunlardan ikisinin toplamı yalnızca $0 + 1$ ve $1 + 0$ olarak $1$'dir ve her yol $3$ nokta verir. $p = 13$ için noktaların sayısı yine $6$'dır, $13$'ten çok daha küçüktür. Afin noktaları, yani $(x, y)$ çiftlerini sayıyoruz. $x^3 + y^3 = z^3$ projektif eğrisinin $z = 0$ olan üç noktası daha vardır, dolayısıyla $p + 1 + A$ noktası vardır.
:::

$4p = A^2 + 27B^2$'den $\lvert A \rvert < 2\sqrt p$ elde ederiz. Demek ki noktaların sayısının $p - 2$'den farkı $2\sqrt p$'den küçüktür (@fig:cyfd-counts). $p \equiv 2 \pmod 3$ için her elemanın tek bir küpkökü vardır ve noktaların sayısı tam olarak $p$'dir. $p = 3$ için denklem $x + y = 1$'dir ve $3$ nokta vardır.

::: figure fig:cyfd-counts {fig=t2-cyfd-counts width=0.95}
$200$'den küçük $p \equiv 1 \pmod 3$ asalları için $x^3 + y^3 = 1$'in noktalarının sayısı eksi $p - 2$. Bu sayı $A$'dır. Eğriler $\pm2\sqrt p$'dir.
:::

::: algorithm alg:cyfd-jacobi (Jacobi toplamları ve noktalar) {lean="none: the output of the algorithm rests on the count of points through a Jacobi sum, which Mathlib does not have"}
Girdi: bir $p \equiv 1 \pmod 3$ asalı. Çıktı: en küçük $h$ ilkel kökünde $\chi(h) = \omega$ olan karakter için $J(\chi, \chi) = a + b\omega$ olan $a, b$ tam sayıları. Bunlardan noktaların sayısını, $A$'yı ve $B$'yi elde ederiz.

```go file=examples/T2/cyclotomic/cyclotomic.go region=jacobi
// Jacobi returns a and b with J(chi, chi) = a + b*omega for a cubic character
// chi of F_p. The prime p must be 1 modulo 3.
func Jacobi(p int64) (a, b int64) {
    g := PrimitiveRoot(p)
    ind := make([]int64, p) // chi(x) = omega^ind[x]
    for k, x := int64(0), int64(1); k < p-1; k++ {
        ind[x] = k % 3
        x = x * g % p
    }
    var n [3]int64 // n[i] counts the t with chi(t)chi(1-t) = omega^i
    for t := int64(2); t < p; t++ {
        n[(ind[t]+ind[p+1-t])%3]++
    }
    return n[0] - n[2], n[1] - n[2] // omega^2 = -1 - omega
}

// CubicCount returns the number of points of x^3 + y^3 = 1 over F_p, and the
// integers A and B with 4p = A^2 + 27B^2 and A = 1 modulo 3.
func CubicCount(p int64) (points, A, B int64) {
    a, b := Jacobi(p)
    A, B = 2*a-b, b/3
    return p - 2 + A, A, B
}
```
:::

Bütün çiftlerin doğrudan bir sayımı $p^2$ adım gerektirir, bu program ise yaklaşık $p$ adım gerektirir.

## 2 ne zaman bir küptür?

Sayımın bir simetrisi vardır ve bu, Bölüm 4'ten bir soruyu yanıtlar (@sec:ramk-shapes).

::: corollary cor:cyfd-two-cube ($2$'nin kübik karakteri) {lean="none: the proof uses the count of points through a Jacobi sum, which Mathlib does not have"}
$p \equiv 1 \pmod 3$ olsun. O zaman $2$, $p$ modülünde ancak ve ancak $c$ ve $d$ tam sayılarıyla $p = c^2 + 27d^2$ ise bir küptür.
:::

::: proof
$(x, y) \mapsto (y, x)$ dönüşümü noktaları noktalara gönderir. Demek ki noktaların sayısının paritesi, sabit noktaların, yani $2x^3 = 1$ olan $x$'lerin sayısının paritesidir. Bu sayı, $2$ bir küp ise $3$, değilse $0$'dır. Demek ki $2$ ancak ve ancak $p - 2 + A$ tek sayı ise, yani $A$ çift sayı ise bir küptür. O zaman $B$ de çift sayıdır ve $p = (A/2)^2 + 27(B/2)^2$ olur. Tersine $p = c^2 + 27d^2$ olsun. O zaman $4p = (2c)^2 + 27(2d)^2$ olur ve biriciklik gereğince $A = \pm2c$ çift sayıdır.
:::

Böyle ilk asallar $31 = 2^2 + 27$, $43 = 4^2 + 27$, $109 = 1 + 27 \cdot 4$ ve $127 = 10^2 + 27$'dir. Örneğin $4^3 = 64 \equiv 2 \pmod{31}$ olur.

## Bir Jacobi toplamının asal ideali

$J = J(\chi, \chi)$ sayısının normu $p$'dir, dolayısıyla $(J)$, $p$'nin üstündeki iki asaldan biridir. Hangisidir? Bunu karakter belirler. $p$'nin üstündeki bir $\mathfrak{p}$ asalı için $\mathbb{Z}[\omega]/\mathfrak{p}$ kalan sınıfı cismi $\mathbb{F}_p$'dir ve $1, \omega, \omega^2$ onun içinde birbirinden farklıdır. $a \not\equiv 0$ için $a^{(p-1)/3}$ kuvveti, $\mathbb{F}_p$'de $1$'in bir küpköküdür. Demek ki şu koşulu sağlayan tek bir karakter vardır:
$$ \chi(a) \equiv a^{(p-1)/3} \pmod{\mathfrak{p}} \quad \text{şu elemanların her biri için: } a \in \mathbb{F}_p . $$ {#eq:cyfd-cubic-symbol}

::: proposition prop:cyfd-jacobi-prime (3 üssü için çarpan) {lean="none: the factorization of the Jacobi sum in the Eisenstein integers needs the factorization of p there together with a cubic character, a long argument that Mathlib does not have"}
@eq:cyfd-cubic-symbol ile verilen karakter için $(J(\chi, \chi)) = \mathfrak{p}$ olur.
:::

::: proof
$m = \frac{p-1}{3}$ olsun. O zaman $J(\chi, \chi) \equiv \sum_{t \in \mathbb{F}_p}t^m(1 - t)^m \pmod{\mathfrak{p}}$ olur. Bu, derecesi $2m < p - 1$ olan bir polinomun değerlerinin bir toplamıdır. $0 \leq j < p - 1$ için $\mathbb{F}_p$ üzerinde $\sum_t t^j$ toplamı $0$'dır. $j = 0$ için $p$'dir, $j > 0$ için ise, bir $h$ ilkel köküyle $t$ yerine $ht$ koyarsak $h^j \neq 1$ ile çarpılır. Demek ki $J(\chi, \chi) \in \mathfrak{p}$ olur. $(J(\chi, \chi))$ idealinin normu $p$'dir, dolayısıyla bu ideal $\mathfrak{p}$'dir.
:::

Demek ki Jacobi toplamı, $\mathfrak{p}$'nin bir formülden elde edilen bir üretecidir. Daha büyük $n$ için $\chi$ ve $\psi$, mertebesi $n$'yi bölen ve $\chi$, $\psi$ ve $\chi\psi$ aşikâr olmayacak biçimde karakterler olsun. O zaman $\mathbb{Z}[\zeta_n]$'deki $(J(\chi, \psi))$ ideali, $\mathfrak{p}$'nin eşleniklerinin, genelde birden çoğunun, bir çarpımıdır. Bunu ispatsız ifade ediyoruz. Bu, ideal sınıfları arasında bir bağıntıdır ve sonraki kısım onun hakkında daha fazlasını söyler.

::: check chk:cyfd-jacobi
1. $p = 7$ ve $\chi(3) = \omega$ olan karakter için $J(\chi, \chi)$'yi doğrudan tanımdan hesaplayın.
2. $p = 61$ için $A$'yı, $\lvert B \rvert$'yi ve noktaların sayısını bulun.
3. $x^3 + y^3 = 1$'in $\mathbb{F}_{11}$ üzerinde kaç noktası vardır?
:::
