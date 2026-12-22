---
title: İnterpolasyon
source: content/A4-rings/07-chinese-remainder-rings/04-rcrt-interpolation.md
source_hash: "e03e2f0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul ciltleri verilen noktalardan geçen bir polinom bulur (S17). A2, Bölüm 3 bunun için Lagrange tabanını kurar (@def:dual-lagrange-basis). Bu kısım, interpolasyonun $F[x]$ halkasındaki Çin kalan teoremi olduğunu gösterir. $f$'nin $x - a$ modülündeki kalanı $f(a)$ değeridir, bu yüzden bir kalanlar sistemi bir değerler listesidir. $(x - a)^m$ idealleri daha fazlasını verir: türevlerin değerlerini de belirler.

## Lagrange interpolasyonu

$F$ bir cisim olsun ve $a_0, a_1, \dots, a_n$, $F$'nin farklı elemanları olsun. $(x - a_i)$ idealleri @ex:rcrt-coprime-poly gereğince ikişer ikişer aralarında asaldır ve çarpımları $(m)$'dir. Burada
$$ m = (x - a_0)(x - a_1) \cdots (x - a_n) . $$
@prop:pring-factor-theorem gereğince $a_i$ noktasında değerlendirme $F[x]/(x - a_i) \cong F$ verir ve $f$'nin sınıfı $f(a_i)$'ye gider. Böylece @thm:rcrt-crt bir izomorfizma verir:
$$ F[x]/(m) \;\cong\; F^{n+1}, \qquad f \mapsto (f(a_0), f(a_1), \dots, f(a_n)) . $$ {#eq:rcrt-values}
$m$ ile bölme (@thm:pring-division), $m$ modülündeki her sınıfa, $0$ olan ya da derecesi en çok $n$ olan tek bir temsilci verir. Bu iki olgu birlikte teoremi verir.

::: theorem thm:rcrt-interpolation (İnterpolasyon)
$F$ bir cisim olsun, $a_0, \dots, a_n$, $F$'nin farklı elemanları olsun ve $b_0, \dots, b_n$, $F$'nin herhangi elemanları olsun. $F[x]$ içinde, $0$ olan ya da derecesi en çok $n$ olan ve her $i$ için $f(a_i) = b_i$ sağlayan tek bir $f$ polinomu vardır. Bu polinom şudur:
$$ f = \sum_{i=0}^{n} b_i \, l_i, \qquad l_i = \prod_{j \neq i} \frac{x - a_j}{a_i - a_j} . $$
:::

::: proof
@eq:rcrt-values gereğince $m$ modülünde değerleri $b_0, \dots, b_n$ olan bir sınıf vardır ve yalnızca bir tanedir. Bu sınıfın $m$ ile bölümündeki kalan, sınıftaki derecesi en çok $n$ olan tek $f$'dir. Aynı değerleri alan, derecesi en çok $n$ olan iki polinom aynı sınıftadır. Çünkü farkları $n + 1$ tane $a_i$ köküne sahiptir ve bu yüzden $m$'nin katıdır (@thm:pring-roots). Farkın derecesi en çok $n$'dir, o hâlde fark $0$'dır.

Formül için @thm:rcrt-crt ispatını izleyin. $e_i$ elemanı, $j \neq i$ için $(x - a_j)$ ideallerinin çarpımında olmalı ve $x - a_i$ modülünde $1$ olmalıdır. $l_i$ polinomu, $j \neq i$ olan her $x - a_j$'nin katıdır ve $l_i(a_i) = 1$'dir. Böylece $e_i = l_i$ işe yarar ve $f = \sum b_i l_i$ polinomunun değerleri $b_i$'dir. Her $l_i$'nin derecesi $n$'dir, bu yüzden $f$, $0$'dır ya da derecesi en çok $n$'dir.
:::

::: lean thm:rcrt-interpolation
:::

$l_i$ polinomları A2'deki Lagrange tabanıdır ve teorem, @prop:dual-lagrange önermesidir. @eq:rcrt-idempotents eşitlikleri şu özdeşliklere dönüşür:
$$ l_i \, l_j \equiv 0 \ (i \neq j), \qquad l_i^2 \equiv l_i, \qquad l_0 + l_1 + \dots + l_n \equiv 1 \pmod m . $$
Sonuncusu yalnızca bir denklik değil, polinomlar arasında bir eşitliktir. İki tarafın da derecesi en çok $n$'dir ve $n + 1$ düğümde aynı değerleri alırlar.

::: example ex:rcrt-three-points (Üç nokta)
$\mathbb{Q}[x]$ içinde derecesi en çok $2$ olan, $f(0) = 1$, $f(1) = 3$ ve $f(3) = 2$ sağlayan $f$'yi bulun. $0$, $1$, $3$ düğümleri için Lagrange tabanı şudur:
$$ l_0 = \frac{(x - 1)(x - 3)}{3}, \qquad l_1 = -\frac{x(x - 3)}{2}, \qquad l_2 = \frac{x(x - 1)}{6} . $$
Böylece
$$ f = l_0 + 3 l_1 + 2 l_2 = \frac{-5x^2 + 17x + 6}{6} . $$
Kontrol: $f(1) = 18/6 = 3$ ve $f(3) = 12/6 = 2$.
:::

@fig:rcrt-interpolation içindeki resim, üç taban polinomunu ve bunların birleşimini çiziyor.

::: figure fig:rcrt-interpolation {fig=a4-rcrt-interpolation width=0.95}
(a) $0$, $1$ ve $3$ düğümleri için $l_0$, $l_1$ ve $l_2$ Lagrange taban polinomları. Her biri kendi düğümünde, bir noktayla işaretli, $1$ değerini; diğer iki düğümde $0$ değerini alır. (b) $(0, 1)$, $(1, 3)$ ve $(3, 2)$ noktalarından geçen $f = l_0 + 3 l_1 + 2 l_2$ polinomu.
:::

$\mathbb{F}_p$ sonlu cismi üzerinde aynı yöntem en çok $p$ düğüm için işler, çünkü düğümler $\mathbb{F}_p$'nin farklı elemanları olmalıdır. Cisim olmayan bir halka üzerinde yöntem başarısız olabilir. $\mathbb{Z}[x]$ içinde $(x)$ ve $(x - 2)$ idealleri aralarında asal değildir (@ex:rcrt-coprime-poly) ve gerçekten de $f(0) = 0$ ve $f(2) = 1$ sağlayan polinom $x/2$'dir, bu da $\mathbb{Z}[x]$ içinde değildir.

::: algorithm alg:rcrt-polynomials (Asal cisim üzerinde interpolasyon)
1. $m \gets (x - a_0)(x - a_1) \cdots (x - a_n)$, $f \gets 0$
2. $i = 0, \dots, n$ için:
3. | kalanlı bölmeyle $m_i \gets m / (x - a_i)$
4. | $v \gets m_i(a_i)$; $v = 0$ ise durun: iki düğüm eşittir
5. | $e_i \gets v^{-1} m_i$
6. | $f \gets f + b_i e_i$
7. $f$'yi döndürün
:::

3\. adım $\prod_{j \neq i}(x - a_j)$ çarpımını tek bir bölmeyle değiştirir, 5. adım ise onu $a_i$ noktasındaki değeri $1$ olacak biçimde ölçekler. `crt` paketi, $\mathbb{F}_p$ üzerindeki polinomlar için Bölüm 2'deki `fpoly` paketini kullanır:

```go file=examples/A4/crt/crt.go region=polynomials
m := fpoly.New(p, 1) // m = (x - a_0)(x - a_1) ... (x - a_n)
for _, a := range xs {
    m = m.Mul(fpoly.New(p, -a, 1))
}
f := fpoly.Zero(p)
for i, a := range xs {
    mi, r := m.DivMod(fpoly.New(p, -a, 1)) // m_i = m / (x - a_i)
    if !r.IsZero() {
        panic("crt: impossible remainder")
    }
    v := mi.Eval(a) // m_i(a_i), not 0 when the nodes are distinct
    if v == 0 {
        panic("crt: two nodes are equal modulo p")
    }
    e := mi.Scale(fpoly.InvMod(v, p)) // e_i(a_i) = 1, e_i(a_j) = 0
    f = f.Add(e.Scale(ys[i]))
}
return f
```

## Hermite interpolasyonu

Şimdi $x - a$ yerine bir $(x - a)^m$ kuvveti alın. $f$'yi $x - a$ kuvvetleri cinsinden yazın: $x = (x - a) + a$ koyup açın:
$$ f = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots . $$
O zaman $f \bmod (x - a)^m$, $c_0 + c_1(x - a) + \dots + c_{m-1}(x - a)^{m-1}$ olur. $F = \mathbb{Q}$, $\mathbb{R}$ ya da $\mathbb{C}$ için $j$ kez türev alıp $x = a$ koyarsanız $f^{(j)}(a) = j! \, c_j$ bulursunuz. Böylece $f$'nin $(x - a)^m$ modülündeki sınıfı $f(a), f'(a), \dots, f^{(m-1)}(a)$ değerleriyle belirlenir ve her değer oluşabilir.

::: corollary cor:rcrt-hermite (Hermite interpolasyonu)
$F$, $\mathbb{Q}$, $\mathbb{R}$ ya da $\mathbb{C}$ olsun. $a_1, \dots, a_k$, $F$'nin farklı elemanları olsun ve $m_1, \dots, m_k \geq 1$ için $N = m_1 + \dots + m_k$ olsun. $F$ içindeki $b_{ij}$ değerleri nasıl seçilirse seçilsin, $0$ olan ya da derecesi $N$'den küçük olan ve şu koşulları sağlayan tek bir $f$ polinomu vardır:
$$ f^{(j)}(a_i) = b_{ij} \qquad \text{şu durumlarda: } 1 \leq i \leq k \text{ ve } 0 \leq j < m_i . $$
:::

::: proof
$(x - a_i)$ idealleri ikişer ikişer aralarında asaldır, bu yüzden $(x - a_i)^{m_i}$ idealleri de @lem:rcrt-coprime-product gereğince ikişer ikişer aralarında asaldır. Çarpımları $(h)$'dir, burada $h = \prod (x - a_i)^{m_i}$ ve derecesi $N$'dir. @thm:rcrt-crt gereğince
$$ F[x]/(h) \cong F[x]/(x - a_1)^{m_1} \times \dots \times F[x]/(x - a_k)^{m_k} . $$
Bu sonuçtan önceki açıklama gereğince $b_{ij}$ değerleri her çarpanda bir sınıf belirler. Böylece $h$ modülünde bir sınıf belirlerler ve bu sınıfın $h$ ile bölümündeki kalan, derecesi $N$'den küçük olan tek $f$'dir.
:::

Tek nokta için sonuç, polinomlar için Taylor formülüdür. $m_i = 1$ için ise @thm:rcrt-interpolation teoremidir.

::: example ex:rcrt-hermite (İki noktada değerler ve eğimler)
Derecesi en çok $3$ olan, $f(0) = 0$, $f'(0) = 1$, $f(1) = 1$ ve $f'(1) = 0$ sağlayan $f$'yi bulun. İlk iki koşul $f \equiv x \pmod{x^2}$ demektir, bu yüzden $f = x + x^2 (c + dx)$ olur. O zaman $f(1) = 1 + c + d = 1$ ve $f'(1) = 1 + 2(c + d) + d = 0$. Böylece $d = -1$, $c = 1$ ve
$$ f = x + x^2 - x^3 . $$
@fig:rcrt-hermite içindeki resim grafiği iki teğet doğrusuyla gösteriyor.
:::

::: figure fig:rcrt-hermite {fig=a4-rcrt-hermite width=0.7}
$f(0) = 0$, $f'(0) = 1$, $f(1) = 1$ ve $f'(1) = 0$ sağlayan $f = x + x^2 - x^3$ üçüncü dereceden polinomu. Kısa doğrular $0$ ve $1$ noktalarındaki teğetlerdir ve eğimleri $1$ ve $0$'dır.
:::

::: check chk:rcrt-interpolation
1. $\mathbb{Q}[x]$ içinde derecesi en çok $2$ olan, $f(-1) = 4$, $f(0) = 1$ ve $f(1) = 0$ sağlayan $f$'yi bulun.
2. $\mathbb{F}_5$ üzerinde derecesi en çok $2$ olan, $f(1) = 1$, $f(2) = 0$ ve $f(3) = 0$ sağlayan $f$ polinomunu bulun.
3. Derecesi en çok $2$ olan, $f(0) = 1$, $f'(0) = 2$ ve $f(1) = 0$ sağlayan $f$'yi bulun.
:::
