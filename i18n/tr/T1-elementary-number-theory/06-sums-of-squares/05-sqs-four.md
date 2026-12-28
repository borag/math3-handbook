---
title: Dört kare
source: content/T1-elementary-number-theory/06-sums-of-squares/05-sqs-four.md
source_hash: "133d6099"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

7 sayısı üç karenin toplamı değildir: 7'den küçük kareler 0, 1 ve 4'tür ve bunlardan üçünün toplamı 7 etmez. Ama $7 = 2^2 + 1^2 + 1^2 + 1^2$ olur. Bachet 1621'de her pozitif tam sayının dört karenin toplamı olduğu sanısını ileri sürdü. Fermat ise bunun bir ispatını bulduğunu söyledi ama ispatı hiç yayımlamadı [@weil1984]. İlk ispatı 1770'te Lagrange verdi [@lagrange1770].

## Euler özdeşliği

İki kare durumunda olduğu gibi, ilk adım bir özdeşliktir. Euler onu 1748'de, bu problem üzerindeki çalışmasında buldu [@weil1984].

::: proposition prop:sqs-euler-identity (Euler'in dört kare özdeşliği)
Bütün $a, b, c, d, w, x, y, z$ sayıları için şu eşitlik geçerlidir:
$$
\begin{aligned} (a^2 + b^2 + c^2 + d^2)(w^2 + x^2 + y^2 + z^2) = {} & (aw + bx + cy + dz)^2 + (ax - bw + cz - dy)^2 \\ & + (ay - bz - cw + dx)^2 + (az + by - cx - dw)^2 . \end{aligned}
$$
:::

::: proof
Sağ tarafı açın. Kareler, sol tarafın $a^2 w^2, a^2 x^2, \dots, d^2 z^2$ biçimindeki 16 çarpımını verir. Birinci karedeki $2 aw \cdot bx$ gibi 24 çapraz terimin her biri, ters işaretle bir kez daha görünür; bu örnekte ikinci karede $-2 ax \cdot bw$ olarak. Böylece çapraz terimler birbirini götürür.
:::

::: lean prop:sqs-euler-identity
:::

Demek ki dört karenin toplamı olan sayıların çarpımı da dört karenin toplamıdır. $1 = 1^2 + 0^2 + 0^2 + 0^2$ ve $2 = 1^2 + 1^2 + 0^2 + 0^2$ olduğundan tek sayı olan asalları ele almak yeterlidir.

## Lagrange teoremi

::: theorem thm:sqs-four-squares (Lagrange'ın dört kare teoremi)
Negatif olmayan her tam sayı, dört tam sayı karesinin toplamıdır.
:::

::: proof
$p$ tek sayı olan bir asal olsun. Önce $p$'nin, dört karenin toplamı olan bir katını buluruz. $0 \leq x \leq (p - 1)/2$ için $x^2$ biçimindeki $(p + 1)/2$ sayı $p$ modülünde birbirinden farklıdır, çünkü $x^2 \equiv x'^2$ ise $p \mid (x - x')(x + x')$ olur ve $x = x' = 0$ değilse $0 < x + x' < p$ olur. $-1 - y^2$ biçimindeki $(p + 1)/2$ sayı da öyledir. Bunlar birlikte $p + 1$ sayı eder; bu, $p$ tane kalandan fazladır. Bu yüzden güvercin yuvası ilkesine göre bazı $x$ ve $y$ için $x^2 \equiv -1 - y^2$ olur. O zaman şu eşitlik geçerlidir:
$$
m p = x^2 + y^2 + 1^2 + 0^2 \quad \text{ve} \quad 0 < m p \leq 2 \bigl( \tfrac{p}{2} \bigr)^2 + 1 < p^2 ,
$$
Buradan $0 < m < p$ çıkar.

Şimdi $m$, $mp$'nin dört karenin toplamı olduğu en küçük pozitif tam sayı olsun; böylece $m < p$ olur. $m = 1$ olduğunu gösteririz. $m > 1$ olduğunu varsayalım ve $mp = a^2 + b^2 + c^2 + d^2$ yazalım.

$m$ çift sayı ise $a, b, c, d$ arasında çift sayıda tek sayı vardır. Bu yüzden onları $a \equiv b$ ve $c \equiv d \pmod 2$ olacak biçimde sıralayabiliriz. O zaman şu eşitlik geçerlidir:
$$
\frac{m}{2} \, p = \Bigl( \frac{a + b}{2} \Bigr)^2 + \Bigl( \frac{a - b}{2} \Bigr)^2 + \Bigl( \frac{c + d}{2} \Bigr)^2 + \Bigl( \frac{c - d}{2} \Bigr)^2 ,
$$
Bu, dört tam sayı karesinin toplamıdır ve $m$'nin seçimiyle çelişir.

$m$ tek sayı ise $m \geq 3$ olur. $|w|, |x|, |y|, |z| < m/2$ olacak biçimde $w \equiv a$, $x \equiv b$, $y \equiv c$, $z \equiv d \pmod m$ seçin. O zaman $w^2 + x^2 + y^2 + z^2 \equiv mp \equiv 0 \pmod m$ olur, yani bu toplam $0 \leq r < m$ olan bir $r$ için $m r$'ye eşittir. $r = 0$ ise $w = x = y = z = 0$ olur, dolayısıyla $m$, $a, b, c, d$ sayılarını böler ve $m^2 \mid mp$ olur. O zaman $m \mid p$ olur ve bu $1 < m < p$ için olanaksızdır. Demek ki $0 < r < m$ olur. Euler özdeşliği gereğince $(mp)(mr) = m^2 r p$, özdeşliğin sağ tarafındaki dört karenin toplamıdır. Oradaki dört terimin her biri $m$ ile bölünür: birincisi $\equiv a^2 + b^2 + c^2 + d^2 \equiv 0$, ikincisi $\equiv ab - ba + cd - dc = 0$ ve böyle devam eder. Her terim $m$'ye bölününce $rp$, $0 < r < m$ olmak üzere dört karenin toplamı olarak yazılmış olur. Bu, $m$'nin seçimiyle çelişir.

Demek ki $m = 1$ ve $p$ dört karenin toplamıdır. Her $n \geq 2$ asalların çarpımıdır, bu yüzden Euler özdeşliği gereğince dört karenin toplamıdır. $0$ ve $1$ için durum açıktır.
:::

::: lean thm:sqs-four-squares
:::

Buna **dört kare teoremi** (four-square theorem) denir. İspat bir iniş argümanıdır: $mp$'nin bir gösteriminden, $r < m$ olmak üzere $rp$'nin bir gösterimini kurar. Bölüm 9'da iniş yöntemi, bazı denklemlerin çözümü olmadığını göstermek için kullanılır.

Küçük $n$ için bir arama dört kareyi çabuk bulur. `squares` paketinin `FourSquares` fonksiyonu, $a \geq b \geq c \geq d$ dörtlülerini en büyük değerlerden başlayarak dener ve $d$'yi bir tam sayı karekökü ile bulur. Fonksiyonun testi, $n \leq 10^4$ olan bütün $n$ değerlerini kontrol eder.

```go file=examples/T1/squares/squares.go region=four
    for a := isqrt(n); ; a-- {
        for b := min(a, isqrt(n-a*a)); ; b-- {
            m := n - a*a - b*b // left for c^2 + d^2, with c >= d
            for c := min(b, isqrt(m)); 2*c*c >= m; c-- {
                d := isqrt(m - c*c)
                if d*d == m-c*c {
                    return [4]uint64{a, b, c, d}
                }
                if c == 0 {
                    break
                }
            }
            if b == 0 {
                break
            }
        }
    }
```

Gösterim sayısı için de bir formül vardır. $r_4(n)$, $a^2 + b^2 + c^2 + d^2 = n$ olan $(a, b, c, d) \in \mathbb{Z}^4$ dörtlülerini saysın. Jacobi 1829'da şu eşitliği ispatladı:
$$
r_4(n) = 8 \sum_{d \mid n, \ 4 \nmid d} d
$$
Bu eşitlik her $n \geq 1$ için geçerlidir [@hardy2008]. Örneğin $r_4(1) = 8$ olur; bu sayı, dört yerden birinde $\pm 1$ bulunmasından gelir. Ayrıca $r_4(2) = 8 (1 + 2) = 24$ olur. Toplam en az $8$'dir, bu yüzden formül Lagrange teoreminin ikinci bir ispatını verir.

::: check chk:sqs-four
1. 15, 23 ve 30'u dört karenin toplamı olarak yazın.
2. $p = 11$ için, ispatın ilk adımındaki gibi, $x^2 + y^2 + 1 \equiv 0 \pmod{11}$ olacak biçimde $x$ ve $y$ bulun.
3. Jacobi formülünden $r_4(3)$'ü hesaplayın ve listeleyerek kontrol edin.
:::
