---
title: Çin kalan teoremi
source: content/F1-proofs/09-primes-congruences/06-chinese-remainder.md
source_hash: "19852ef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kadının bir sepet yumurtası var. Yumurtaları üçer üçer çıkardığında iki yumurta artıyor. Beşer beşer çıkardığında üç yumurta artıyor. Kaç yumurta olabilir? 5 ile bölündüğünde kalanı 3 olan sayıları deneyin: 3, 8, 13, 18 ve böyle devam eder. Bu sayıların 3 ile bölündüğünde kalanları 0, 2, 1, 0 ve böyle devam eder. Demek ki 8 yumurta uyar, $8 + 15 = 23$ ve $38$ de uyar, ayrıca $\equiv 8 \pmod{15}$ olan her sayı uyar. İki koşul birlikte 15 modülünde tek bir şey söyler.

## Aynı anda iki denklik

::: theorem thm:chinese-remainder (Çin kalan teoremi)
$m, n \geq 1$ ve $\gcd(m, n) = 1$ olsun, $a$ ve $b$ de tam sayılar olsun. O zaman şu koşulları sağlayan bir $x$ tam sayısı vardır:
$$ x \equiv a \pmod{m} \quad \text{ve} \quad x \equiv b \pmod{n} . $$
$x'$ böyle başka bir tam sayıysa $x' \equiv x \pmod{mn}$ olur. Yani $0 \leq x < mn$ koşuluyla tek bir çözüm $x$ vardır.
:::

::: proof
Bézout özdeşliğine (@thm:bezout) göre $um + vn = 1$ olacak şekilde $u$ ve $v$ tam sayıları vardır. O zaman $vn = 1 - um \equiv 1 \pmod{m}$ ve $vn \equiv 0 \pmod{n}$ olur. Aynı biçimde $um \equiv 0 \pmod{m}$ ve $um \equiv 1 \pmod{n}$ olur. Şunu alalım:
$$ x = a \cdot vn + b \cdot um . $$
$m$ modülünde bu, $a \cdot 1 + b \cdot 0 = a$ eder. $n$ modülünde ise $a \cdot 0 + b \cdot 1 = b$ eder.

Tekliği göstermek için $x'$ ikinci bir çözüm olsun. O zaman $m \mid x' - x$ ve $n \mid x' - x$ olur. $\gcd(m, n) = 1$ olduğundan $mn \mid x' - x$ de olur (@cor:div-coprime-product).
:::

::: lean thm:chinese-remainder
:::

Bu, **Çin kalan teoremi**dir (Chinese remainder theorem). Adını, 3. ile 5. yüzyıl arasında yazılmış Çinli Sunzi'nin kitabındaki, bu türden bilinen en eski problemden alır. Yumurtalar için $m = 3$ ve $n = 5$ olur ve $2 \cdot 3 + (-1) \cdot 5 = 1$ olduğundan $u = 2$ ve $v = -1$ bulunur. İspat şunu verir:
$$ x = 2 \cdot (-1) \cdot 5 + 3 \cdot 2 \cdot 3 = -10 + 18 = 8 . $$
@fig:crt-grid, $m = 3$ ve $n = 5$ için bütün tabloyu gösteriyor. 0'dan 14'e kadar her sayıyı, 3 modülündeki kalanının satırına ve 5 modülündeki kalanının sütununa yerleştirin. Her hücreye tek bir sayı düşer. Teorem de bunu söyler.

::: figure fig:crt-grid {fig=f1-crt-grid width=0.55}
0'dan 14'e kadar sayılar, 3 modülündeki (satırlar) ve 5 modülündeki (sütunlar) kalanlarına göre bir tabloda. $x$'ten $x + 1$'e geçmek bir satır aşağı ve bir sütun sağa gitmektir, kenarlarda başa dönülür. Bu yürüyüş 15 hücrenin her birine bir kez uğrar. Renkli hücrede 8 var, yani yumurta probleminin cevabı.
:::

İspat aynı zamanda bir algoritmadır: $u$ ve $v$'yi bulmak için genişletilmiş Öklid algoritmasını çalıştırın, sonra $x$'i hesaplayın. Go dilinde:

```go file=examples/F1/crt/crt.go region=crt
// Solve returns the x with 0 <= x < m*n, x = a mod m and x = b mod n. The
// moduli must be coprime, with m, n >= 1; ok is false when gcd(m, n) != 1.
// With u*m + v*n = 1 from the extended algorithm, the number v*n is 1 mod m
// and 0 mod n, and u*m is 0 mod m and 1 mod n. So a*v*n + b*u*m works.
func Solve(a, m, b, n int64) (x int64, ok bool) {
    g, u, v := extendedGCD(m, n)
    if g != 1 {
        return 0, false
    }
    x = mod(a*v, m)*n + mod(b*u, n)*m
    return x % (m * n), true
}
```

Teorem, denklik sayısı üzerinde tümevarımla ikiden çok denkliğe genişler.

::: corollary cor:pc-crt-many (Birkaç denklik)
$n_1, \dots, n_k \geq 1$ ikişer ikişer aralarında asal olsun, yani $i \neq j$ için $\gcd(n_i, n_j) = 1$ olsun. O zaman her $a_1, \dots, a_k$ tam sayıları için $x \equiv a_i \pmod{n_i}$ denkliklerinin ortak bir çözümü vardır ve bu çözüm $n_1 n_2 \cdots n_k$ modülünde tektir.
:::

::: proof
$k$ üzerinde tümevarımla. $k = 1$ durumu açıktır. $k \geq 2$ için tümevarım hipotezi, ilk $k - 1$ denkliğin $N = n_1 \cdots n_{k-1}$ modülünde tek olan bir $y$ çözümünü verir. Demek ki $x$, ancak ve ancak $x \equiv y \pmod{N}$ ve $x \equiv a_k \pmod{n_k}$ ise $k$ denkliğin hepsini sağlar. $N$'nin her asal çarpanı $i < k$ olan bir $n_i$'yi böler, bu yüzden $n_k$'yi bölmez. Böylece $\gcd(N, n_k) = 1$ olur ve @thm:chinese-remainder, $N n_k$ modülünde tek olan bir çözüm verir.
:::

::: lean cor:pc-crt-many
:::

::: example ex:pc-sunzi (Sunzi'nin problemi)
Sunzi, 3'e bölündüğünde kalanı 2, 5'e bölündüğünde kalanı 3, 7'ye bölündüğünde kalanı 2 olan bir sayı ister. İlk iki koşul, yumurtalarda olduğu gibi $x \equiv 8 \pmod{15}$ verir. Şimdi $8, 23, 38, \dots$ sayılarını 7 modülünde deneyin: $8 \equiv 1$ ve $23 \equiv 2$. Böylece $x \equiv 23 \pmod{105}$ olur ve 23, Sunzi'nin verdiği cevaptır.
:::

## Yine Euler phi fonksiyonu

Teorem, $\varphi$'yi hesaplamayı kolaylaştırır. @fig:crt-grid içinde bir $x$ sayısı ancak ve ancak hem 3 ile hem de 5 ile aralarında asalsa 15 ile aralarında asaldır. Yani satırı 0. satır değilse ve sütunu da 0. sütun değilse. Böyle $2 \cdot 4 = 8$ hücre vardır, dolayısıyla $\varphi(15) = 8 = \varphi(3) \varphi(5)$ olur.

::: proposition prop:pc-phi-multiplicative (Bir çarpımın phi değeri)
$\gcd(m, n) = 1$ ise $\varphi(mn) = \varphi(m) \varphi(n)$ olur.
:::

::: proof
$0 \leq x < mn$ olan her $x$'i $(x \bmod m, x \bmod n)$ ikilisine gönderin. @thm:chinese-remainder gereğince bu, $0 \leq r < m$ ve $0 \leq s < n$ olan $(r, s)$ ikililerine giden birebir örten bir fonksiyondur. Bir $x$ sayısı ancak ve ancak hem $m$ hem $n$ ile aralarında asalsa $mn$ ile aralarında asaldır, çünkü bir asal ancak ve ancak $m$'yi veya $n$'yi bölüyorsa $mn$'yi böler (@thm:euclid-lemma). Ayrıca $\gcd(x, m) = \gcd(x \bmod m, m)$ olur (@lem:gcd-step). Bu yüzden bu fonksiyon, $mn$ ile aralarında asal olan $x$'leri tam olarak $r$'nin $m$ ile, $s$'nin $n$ ile aralarında asal olduğu ikililerin üzerine gönderir. Böyle $\varphi(m) \varphi(n)$ ikili vardır.
:::

::: lean prop:pc-phi-multiplicative
:::

Bir $p^k$ asal kuvveti için, 1'den $p^k$'ye kadar olan ve $p^k$ ile aralarında asal olmayan sayılar $p$'nin katlarıdır ve bunlardan $p^{k-1}$ tane vardır. Yani $\varphi(p^k) = p^k - p^{k-1}$ olur. Önermeyle $\varphi(n)$'yi, $n$'nin asal çarpanlara ayrılışından hesaplayabilirsiniz. Örneğin $\varphi(100) = \varphi(4) \varphi(25) = 2 \cdot 20 = 40$. İki farklı asal $p$ ve $q$ için
$$ \varphi(pq) = (p - 1)(q - 1) . $$
Bu durum, bir sonraki kısmın temelidir.

::: pitfall pit:pc-crt-coprime
Teorem, aralarında asal modüller ister. $x \equiv 1 \pmod{4}$ ve $x \equiv 2 \pmod{6}$ denkliklerinin ortak çözümü yoktur: ilki $x$'i tek sayı, ikincisi çift sayı yapar. Aralarında asal olmayan modüller için bir çözüm varsa, bu çözüm çarpım modülünde değil, yalnızca en küçük ortak kat modülünde tektir. Ayrıca koşul olmadan $\varphi(mn) = \varphi(m) \varphi(n)$ geçerli değildir: $\varphi(4) = 2$ ama $\varphi(2) \varphi(2) = 1$.
:::

::: check chk:pc-crt
1. $x \equiv 1 \pmod{4}$ ve $x \equiv 2 \pmod{5}$ denkliklerini çözün.
2. 2, 3, 4, 5 ve 6'ya bölündüğünde kalanı 1 olan ve 7'nin katı olan en küçük pozitif $x$'i bulun.
3. $\varphi(100)$'ü ikinci bir yolla hesaplayın: 1'den 100'e kadar olan sayılardan ne 2'ye ne de 5'e bölünenleri sayın.
:::
