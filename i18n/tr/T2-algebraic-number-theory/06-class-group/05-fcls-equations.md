---
title: "Yeniden denklemler"
source: content/T2-algebraic-number-theory/06-class-group/05-fcls-equations.md
source_hash: "2f82d414"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, $y^2 + 5 = x^3$ ve $y^2 + 26 = x^3$ denklemleriyle bitti (@sec:idfn-equations). İdeallerin bunlar hakkında ne söylediğini sınıf sayısı belirledi. Artık birçok cismin sınıf sayısını bildiğimize göre bütün bir aileyi bir arada ele alırız. Bu kısımda denklemi
$$ x^2 + d = y^3 , $$
biçiminde yazarız; kitapların büyük kısmı da böyle yapar. Demek ki burada küpü alınan değişken $y$'dir, Bölüm 3'te ise $x$ idi.

## Teorem

::: theorem thm:fcls-cubes ($x^2 + d = y^3$ denklemi) {lean="none: the equation x squared plus d equals y cubed needs the factorization of ideals in an imaginary quadratic field whose class number is prime to 3 and a case analysis, which Mathlib does not have"}
$d > 1$ karesiz ve $d \not\equiv 3 \pmod 4$ olsun ve $K = \mathbb{Q}(\sqrt{-d})$ için $3 \nmid h_K$ olsun. O zaman $x^2 + d = y^3$ denkleminin ancak ve ancak pozitif bir $a$ tam sayısı için $d = 3a^2 + 1$ ya da $d = 3a^2 - 1$ ise bir tam sayı çözümü vardır. Bu durumda tam olarak iki çözüm vardır:
$$ x = \pm a(a^2 - 3d), \qquad y = a^2 + d . $$ {#eq:fcls-cubes-solution}
:::

::: proof
$-d \equiv 2$ ya da $3 \pmod 4$ olduğundan $\mathcal{O}_K = \mathbb{Z}[\sqrt{-d}]$ olur (@ex:nfld-quadratic). $x^2 + d = y^3$ olsun ve $\delta = x + \sqrt{-d}$ ve $\delta' = x - \sqrt{-d}$ koyun. Demek ki $\delta\delta' = y^3$ olur.

*$y$ sayısı tek sayıdır.* $y$ çift sayı ise $x^2 \equiv -d \equiv 2$ ya da $3 \pmod 4$ olur, bunlar ise $4$ modülünde kare değildir.

*$(\delta)$ ve $(\delta')$ idealleri aralarında asaldır.* $p$ asal sayısının üstündeki bir $\mathfrak{p}$ asalı ikisini de bölsün. O zaman $\mathfrak{p}$, $y^3$'ü ve $\delta - \delta' = 2\sqrt{-d}$'yi içerir, dolayısıyla $p$, $y$'yi ve $\operatorname{N}(2\sqrt{-d}) = 4d$'yi böler. $y$ tek sayı olduğundan $p$ tek sayıdır ve $d$'yi böler. O zaman $p$, $x^2 = y^3 - d$'yi böler, dolayısıyla $p^2$, $x^2$'yi ve $y^3$'ü böler ve $p^2 \mid d$ olur. Ama $d$ karesizdir.

*Bir küpkök.* Aralarında asal olan $(\delta)$ ve $(\delta')$ ideallerinin çarpımı $(y)^3$'tür. Demek ki bir $\mathfrak{a}$ ideali için $(\delta) = \mathfrak{a}^3$ olur (@prop:idfn-product-power). $\mathfrak{a}^3$ ideali esastır ve $3$, $h_K$ ile aralarında asaldır. Demek ki $\mathfrak{a}$ esastır (@lem:idfn-power-principal). İspatın sınıf sayısını kullandığı tek yer burasıdır. $\mathfrak{a} = (\gamma)$ olsun. O zaman $\delta$, bir birim ile $\gamma^3$'ün çarpımıdır. $d > 1$ olduğundan $\mathbb{Z}[\sqrt{-d}]$'nin bir $u + v\sqrt{-d}$ birimi için $u^2 + dv^2 = 1$, dolayısıyla $v = 0$'dır. Birimler $1$ ve $-1$'dir ve ikisi de küptür. Demek ki $\gamma = a + b\sqrt{-d}$'yi $\delta = \gamma^3$ olacak biçimde seçebiliriz.

*İki katsayı.* Açarız:
$$ x + \sqrt{-d} = (a + b\sqrt{-d})^3 = a(a^2 - 3b^2d) + b(3a^2 - b^2d)\sqrt{-d} . $$
Demek ki $b(3a^2 - b^2d) = 1$ ve $b = \pm1$ olur. $b = 1$ için $d = 3a^2 - 1$, $b = -1$ için $d = 3a^2 + 1$ elde ederiz. Her iki durumda da $x = a(a^2 - 3d)$ ve $y = \operatorname{N}(\gamma) = a^2 + d$ olur. $a = 0$ ise $d = 1$ ya da $d = -1$ olur, bu ise dışlanmıştır.

*Tersine*, $a > 0$ ile $d = 3a^2 \mp 1$ ve ona karşılık gelen işaretle $b = \pm 1$ olsun. O zaman $x = a(a^2 - 3d)$ ile $(a + b\sqrt{-d})^3 = x + \sqrt{-d}$ olur ve normlar $x^2 + d = (a^2 + d)^3$ verir.

*Çözümlerin sayısı.* $d$ sayısı aynı anda iki biçimde birden olamaz, çünkü $3$ modülünde biçimlerden biri $1$, öteki $2$'dir. Her biçimde $d$, $a^2$'yi belirler. Demek ki yalnızca $a$ ve $-a$ seçilebilir ve bunlar $x$'in iki işaretini verir. $x$ sayısı $0$ değildir, çünkü $a^2 = 3d$, $d > a^2$ ile çelişir.
:::

Demek ki sınıf sayısı tek türlü çarpanlamanın işini görür. İspat $h_K = 1$ olmasını istemez. Yalnızca hiçbir sınıfın mertebesinin $3$ olmamasını gerektirir ve Cauchy teoremi gereğince (@thm:act-cauchy) bu, $3 \nmid h_K$ ile aynı şeydir.

::: example ex:fcls-cubes (Dört denklem)
1. $d = 5$ için $h_K = 2$'dir. $5$ sayısı $3a^2 \pm 1$ biçiminde değildir, dolayısıyla $x^2 + 5 = y^3$'ün çözümü yoktur. Bu, Bölüm 3'ün birinci denklemidir.
2. $d = 13$ için $h_K = 2$ ve $13 = 3 \cdot 2^2 + 1$'dir. Demek ki $a = 2$, $y = 4 + 13 = 17$ ve $x = \pm2(4 - 39) = \mp70$ olur. Çözümler yalnızca $(\pm70, 17)$'dir ve $4900 + 13 = 4913 = 17^3$'tür.
3. $d = 14$ için $h_K = 4$'tür (@ex:fcls-minus-14). Çözüm yoktur.
4. $d = 74$ için $h_K = 10$ ve $74 = 3 \cdot 5^2 - 1$'dir. Demek ki $a = 5$, $y = 99$ ve $x = \pm5(25 - 222) = \mp985$ olur. Çözümler yalnızca $(\pm985, 99)$'dur.
:::

@fig:fcls-cubes, $d = 13$ ve $d = 74$ için eğrileri gösterir. Her eğrinin sonsuz sayıda gerçek noktası vardır ve teorem bunlardan yalnızca ikisinin koordinatlarının tam sayı olduğunu söyler.

::: figure fig:fcls-cubes {fig=t2-fcls-cubes width=0.95}
$y$ ekseni yatay çizilmiş olarak $x^2 + 13 = y^3$ ve $x^2 + 74 = y^3$ eğrileri ve bunların tam sayı noktaları. @thm:fcls-cubes gereğince resimlerin dışında tam sayı noktası yoktur.
:::

## Program

::: algorithm alg:fcls-cubes ($x^2 + d = y^3$'ün tam sayı çözümleri) {lean="none: the algorithm rests on the theorem for x squared plus d equals y cubed, whose proof needs a factorization of ideals that Mathlib does not have"}
Girdi: karesiz bir $d > 1$ tam sayısı. Çıktı: @eq:fcls-cubes-solution çözümlerinden $x \geq 0$ olanlar ve @thm:fcls-cubes teoreminin başka çözüm olmadığını gösterip göstermediği.

```go file=examples/T2/classgroup/classgroup.go region=cubes
// Cubes returns the solutions x >= 0, y of x^2 + d = y^3 that come from
// d = 3a^2 + 1 or d = 3a^2 - 1, for squarefree d > 1: y = a^2 + d and
// x = |a(a^2 - 3d)|. It reports whether the list is complete by thm:fcls-cubes,
// that is, whether d is not 3 modulo 4 and 3 does not divide the class number
// of Q(sqrt -d).
func Cubes(d int64) (sol [][2]int64, complete bool) {
    for a := int64(1); 3*a*a-1 <= d; a++ {
        if d == 3*a*a+1 || d == 3*a*a-1 {
            x := a * (a*a - 3*d)
            sol = append(sol, [2]int64{max(x, -x), a*a + d})
        }
    }
    return sol, d%4 != 3 && len(Classes(-d))%3 != 0
}
```
:::

$1 < d \leq 200$ ve $d \not\equiv 3 \pmod 4$ olan $79$ karesiz $d$ sayısı vardır. Bunların $63$'ü için $3 \nmid h_K$'dir, dolayısıyla teorem denklemi çözer. Bunlardan yalnızca $d = 2, 13, 74, 146, 193$ için çözüm vardır:

| $d$ | $h_K$ | $a$ | $x$ | $y$ |
| --- | --- | --- | --- | --- |
| $2$ | $1$ | $1$ | $\pm5$ | $3$ |
| $13$ | $2$ | $2$ | $\pm70$ | $17$ |
| $74$ | $10$ | $5$ | $\pm985$ | $99$ |
| $146$ | $16$ | $7$ | $\pm2723$ | $195$ |
| $193$ | $4$ | $8$ | $\pm4120$ | $257$ |

İlk satır, T1'in kalanlı bir bölmeyle ispatladığı, Fermat ve Euler'in teoremidir (@prop:dio-mordell-minus-two).

## Dışarıda bırakılan durumlar

$d = 26$ ve $d = 11$'in gösterdiği gibi, iki varsayımdan hiçbiri atılamaz. $79$ sayının $16$'sı için, ki bunların ilkleri $d = 26$, $29$ ve $38$'dir, sınıf sayısı $3$'e bölünür. O zaman $\mathfrak{a}$ idealinin esas olması gerekmez. $d = 26$ için fazladan çözümler vardır ve @exr:fcls-fails-26 alıştırması yanlış adımı bulur.

$d \equiv 3 \pmod 4$ için $\mathcal{O}_K$ halkası $\mathbb{Z}[\sqrt{-d}]$'den büyüktür ve $\gamma$'nın koordinatları yarım tam sayılar olabilir. $d \equiv 3 \pmod 8$ ve $d > 3$ olsun. O zaman $8$ modülündeki bir denklik $y$'nin tek sayı olduğunu gösterir, birimler hâlâ $1$ ve $-1$'dir ve yalnızca son adım değişir.

::: example ex:fcls-eleven ($x^2 + 11 = y^3$ denklemi)
Burada $h_K = 1$'dir. $y$ çift sayı ise $x^2 \equiv -11 \equiv 5 \pmod 8$ olur, bu ise imkânsızdır. Demek ki $y$ tek sayıdır, $(\delta)$ ve $(\delta')$ idealleri önceki gibi aralarında asaldır ve $u$ ile $v$'nin ikisi de çift sayı ya da ikisi de tek sayı olmak üzere $\gamma = \frac12(u + v\sqrt{-11})$ ile $\delta = \gamma^3$ olur. $\sqrt{-11}$'in katsayısı şunu verir:
$$ v(3u^2 - 11v^2) = 8 . $$
Demek ki $v$, $8$'i böler. $v = 1, 4, 8, -2, -4, -8$ değerleri $3u^2 = 19, 178, 705, 40, 174, 703$ verir ve bu sayıların hiçbiri bir karenin üç katı değildir. $v = -1$ için $3u^2 = 3$, dolayısıyla $u = \pm1$, $y = \operatorname{N}(\gamma) = 3$ ve $x = \pm4$ elde ederiz. $v = 2$ için $3u^2 = 48$, dolayısıyla $u = \pm4$, $y = 15$ ve $x = \pm58$ elde ederiz. Demek ki tam sayı çözümler $(\pm4, 3)$ ve $(\pm58, 15)$'tir. İkinci çift @eq:fcls-cubes-solution ile $11 = 3 \cdot 2^2 - 1$'den, birinci çift ise yarım tam sayılardan gelir.
:::

$d \equiv 7 \pmod 8$ ise $y$ çift sayı olabilir ve $(\delta)$ ile $(\delta')$'nün aralarında asal olması gerekmez. $d = 7$ için $(\pm1, 2)$ ve $(\pm181, 32)$ çözümleri vardır. Bu durum bir küp ile $2$'nin üstündeki bir idealin bir çarpımını gerektirir ve onu dışarıda bırakırız.

::: check chk:fcls-equations
1. Hangi $d \leq 30$ sayıları @thm:fcls-cubes teoreminin bütün varsayımlarını sağlar ve bir çözüm verir? Sınıf sayılarını @sec:fcls-opening kısmının tablosu verir.
2. İspat, $d$'nin karesiz olduğunu nerede kullanır?
3. $d = 1$ için $x^2 + 1 = y^3$'ün bütün tam sayı çözümlerini bulun. İspatın hangi adımları değişir?
:::
