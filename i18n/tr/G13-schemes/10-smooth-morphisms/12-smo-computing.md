---
title: "Programla kötü asallar"
source: content/G13-schemes/10-smooth-morphisms/12-smo-computing.md
source_hash: "2d90e92b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tam sayılar üzerinde bir eğri

$g \in \mathbb{Z}[x, y]$ ve $X = \operatorname{Spec}\mathbb{Z}[x, y]/(g)$ olsun. $g$, $p$ modülünde sabit değilse bir $p$ asalı üzerindeki lif $\mathbb{F}_p$ üzerindeki $g = 0$ eğrisidir. $X_p$ lifi $\mathbb{F}_p$ üzerinde göreli boyutu $1$ olan pürüzsüz bir şema değilse $p$ asalına $g$ için *kötü* deriz. @thm:smo-regular ve @lem:smo-minor gereğince $p$, ancak ve ancak $g$, $\partial g/\partial x$ ve $\partial g/\partial y$'nin $\overline{\mathbb{F}}_p$'de ortak bir sıfırı varsa kötüdür. Buna $p$'nin $g$'yi böldüğü durum da dahildir. İyi bir asal üzerindeki her noktada $X$, $\mathbb{Z}$ üzerinde pürüzsüzdür. $\mathbb{Q}$ üzerindeki eğri de pürüzsüz ise $g$, $\partial g/\partial x$ ve $\partial g/\partial y$ ile üretilen ideal $0$ olmayan bir tam sayı içerir. Demek ki yalnızca sonlu sayıda kötü asal vardır ve $X$, $\operatorname{Spec}\mathbb{Z}$'nin öteki noktalarının açık kümesi üzerinde göreli boyutu $1$ olan pürüzsüz bir şemadır.

Sıfırın koordinatları $\mathbb{F}_p$'den daha büyük bir cisimde olabilir. Demek ki koordinatları $\mathbb{F}_p$'de olan bütün noktaları denemek yetmez. Doğrusal cebir kullanırız. $g$, $y$'de monik ve derecesi $e \ge 1$ olsun. Bir $K$ halkası için $K[x, y]/(g)$ halkası $K[x]$ üzerinde $1, y, \dots, y^{e - 1}$ tabanıyla serbesttir. $h \in K[x, y]$ için $M(h)$, $h$ ile çarpmanın $e \times e$ matrisi olsun. Determinantı $\operatorname{Res}_y(g, h)$ resültantıdır. @eq:talg-adjugate gereğince bu, $K[x, y]/(g)$'de $h$'nin bir katıdır, dolayısıyla $(g, h)$ idealindedir.

::: algorithm alg:smo-bad-primes (Bir afin düzlem eğrisinin kötü asalları)
*Girdi:* $y$'de monik bir $g \in \mathbb{Z}[x, y]$. *Çıktı:* $g$'nin kötü asalları, her biri, $\overline{\mathbb{F}}_p$ üzerindeki tekil noktaların, bir polinomun kökleri olarak verilen $x$ koordinatlarıyla birlikte; ya da “yanıt yok”.

1. $\mathbb{Z}[x]$'te $R_1 = \det M(\partial g/\partial y)$ ve $R_2 = \det M(\partial g/\partial x)$'i hesaplayın.
2. $N = \operatorname{Res}_x(R_1, R_2) \in \mathbb{Z}$'yi hesaplayın. $R_i$'lerden biri bir $c \neq 0$ sabiti ise $N = c$ alın. Aksi hâlde bunlardan biri $0$ ise $N = 0$ alın. $N = 0$ ise “yanıt yok” ile durun.
3. $N$'yi bölen her $p$ asalı için: $e \times 2e$ boyutlu $(M(\partial g/\partial y) \mid M(\partial g/\partial x))$ matrisini $\mathbb{F}_p[x]$ üzerinde sütun işlemleriyle üçgen bir matrise indirgeyin. $D_p$, köşegeninin çarpımı olsun. $D_p$, $\mathbb{F}_p[x]$'te tersinir değilse $p$ kötüdür ve $D_p$'nin kökleri $x$ koordinatlarıdır. $D_p = 0$ için her $x$ bir köktür.
:::

*Neden doğrudur.* $N$ sayısı $\mathbb{Z}[x]$'in $(R_1, R_2)$ idealindedir, dolayısıyla $(g, \partial g/\partial y, \partial g/\partial x)$'tedir. $p$ kötü ise $N$ ortak sıfırda $0$'dır ve $p$, $N$'yi böler. Şimdi $p$'yi sabit tutun. Matrisin sütunları, $\mathbb{F}_p[x, y]/(g)$'de $\partial g/\partial x$ ve $\partial g/\partial y$'nin idealini üretir. Demek ki koçekirdek $Q = \mathbb{F}_p[x, y]/(g, \partial g/\partial x, \partial g/\partial y)$'dir. Sütun işlemleri onu değiştirmez. $\operatorname{Spec} Q$'nun noktaları tekil noktalardır. $Q$'nun, $x$'in bir değeri üzerindeki lifi, ancak ve ancak üçgen matris orada tersinir değilse, yani orada $D_p = 0$ ise $0$ değildir.

`examples/G13/smooth/` içinde 3. adım `Singular` fonksiyonudur ve 1-3. adımlar şu fonksiyondur:

```go file=examples/G13/smooth/smooth.go region=bad
// Bad returns D_p for each bad prime p of the curve g = 0, where g is monic in y. The answer false means "no answer".
func Bad(g Curve) (map[int][]int, bool) {
    N := resultant(det(g.matrix(g.dy())), det(g.matrix(g.dx())))
    if N.Sign() == 0 {
        return nil, false
    }
    bad := map[int][]int{}
    for _, p := range primes(N) {
        if D := Singular(g, p); len(D) != 1 { // D is not a constant, or it is 0 and has length 0
            bad[p] = D
        }
    }
    return bad, true
}
```

$R_1$ ve $R_2$'nin, $y$'nin iki farklı değerine ait olan ortak bir kökü varsa, jenerik lif pürüzsüz olduğu hâlde “yanıt yok” yanıtı gelebilir. Koordinatların değiştirilmesi genellikle yardımcı olur.

## İki kübik eğri

::: example ex:smo-bad-primes ($2$ ve $37$ asalları)
1. $g = y^2 - x^3 + x$ olsun. O zaman $M(2y) = \begin{pmatrix} 0 & 2(x^3 - x) \\ 2 & 0 \end{pmatrix}$'dır ve $M(1 - 3x^2)$ birim matrisin bir katıdır. Demek ki $R_1 = -4(x^3 - x)$ ve $R_2 = (3x^2 - 1)^2$'dir. Program $\lvert N \rvert = 4096 = 2^{12}$ bulur. $p = 2$'de matrisin sütunları $0$, $0$ ve $(x + 1)^2$ çarpı birim matrisin sütunlarıdır. Demek ki $D_2 = (x + 1)^4$'tür ve $2$, @ex:smo-good-reduction örneğindeki gibi, $(1, 0)$ noktasıyla kötüdür.
2. $g = y^2 + y - x^3 + x$ olsun. Şimdi $\partial g/\partial y = 2y + 1$ ve $R_1 = -(4x^3 - 4x + 1)$'dir. $4x^3 - 4x + 1$'in $3x^2 - 1$'in sıfırlarındaki değeri, çarpımı $1 - 64/27 = -37/27$ olmak üzere, $1 \pm 8/(3\sqrt{3})$'tür. Bu, programın $\lvert N \rvert = 37^2$ sonucunu açıklar. Demek ki $37$ biricik adaydır ve $D_{37}$'nin biricik kökü $5$'tir. $x = 5$ için $2y + 1 = 0$, dolayısıyla $y = 18$ gerekir. Gerçekten de $3 \cdot 5^2 - 1 = 74$, $2 \cdot 18 + 1 = 37$ ve $18^2 + 18 - 5^3 + 5 = 222 = 6 \cdot 37$'nin hepsi $37$ modülünde $0$'dır. $2$ asalı iyidir, çünkü $2$ modülünde $2y + 1 = 1$'dir (@fig:smo-bad-primes).
:::

::: figure fig:smo-bad-primes {fig=g13-smo-bad-primes width=0.95}
$y^2 + y = x^3 - x$'in, koordinatları $\mathbb{F}_p$'de olan noktaları, beş asal için. Eğri $p = 2, 3, 5, 7$ için pürüzsüzdür. $p = 37$ için program $(5, 18)$ tekil noktasını bulur.
:::

Algoritma afin eğriyi ele alır. Sonsuzdaki noktalar ne olacak? İkinci eğrinin projektif kapanışı $y^2z + yz^2 = x^3 - xz^2$'dir. $z = 0$ için $x = 0$ elde ederiz, dolayısıyla her asal üzerinde tek bir $(0 : 1 : 0)$ noktası vardır. $y = 1$ haritasında denklem $z + z^2 - x^3 + xz^2 = 0$'dır ve $z$'ye göre türev $(0, 0)$'da $1$'dir. Demek ki bu nokta her asal üzerinde pürüzsüzdür. Aynı gerekçe her $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ denklemi için işler, çünkü $a_1, \dots, a_6$ içeren terimler $z$ doğrusal kısmını değiştirmez. Böyle eğriler için projektif eğrinin kötü asalları afin eğrinin kötü asallarıdır. Başka eğriler için sonsuzdaki noktaları içeren haritaları test etmelisiniz.

::: check chk:smo-computing
1. $y^2 = x^3 + 1$'in kötü asallarını elle bulun.
2. $g = y - x^5$ için algoritma ne verir?
3. Afin düzlemde $x^2 + y^2 = 1$'in kötü asallarını ve projektif kapanışınınkileri bulun.
4. $\mathbb{Q}$ üzerinde $y^2 = x^3 - x$'te $x = 4X$ ve $y = 8Y$ koyun. Yeni koordinatlar için, $\mathbb{Z}$ üzerinde, $\mathbb{F}_2$ üzerinde pürüzsüz olan bir denklem bulun. $\mathbb{F}_2$ üzerinde projektif kapanışına ne olur? $\mathbb{Z}$ üzerinde başka bir kübik form, $\mathbb{Q}$ üzerinde aynı projektif eğriyi ve $\mathbb{F}_2$ üzerinde pürüzsüz bir eğri verebilir mi? Bir “hayır”ı ispatlamak için neye ihtiyacınız olurdu?
:::
