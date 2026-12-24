---
title: "Kaç cisim vardır?"
source: content/T5-local-fields/08-different-discriminant/08-ldif-finite.md
source_hash: "a26f0f1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $p$ asalı ve bir $n$ derecesi için $\mathbb{Q}_p$'nin derecesi $n$ olan sonlu sayıda genişlemesi vardır (@thm:lunr-finitely-many). $\mathbb{Q}$ için bu yanlıştır: sonsuz sayıda kuadratik cisim vardır. Ama dallanabilecek asalları sabit tutarsak diferent için yerel sınır, diskriminant için bir sınır verir.

::: theorem thm:ldif-finite (Dallanan asalları verilen cisimler) {lean="none: Mathlib has the finiteness of number fields with bounded discriminant, but not the bound from the ramified primes"}
$S$ sonlu bir asallar kümesi ve $n \geq 1$ olsun. Derecesi $n$ olan ve $S$'nin dışında dallanmayan her $E$ sayı cismi için
$$ \lvert d_E \rvert \leq \prod_{p \in S} p^{\,n(1 + \lfloor \log_p n \rfloor) - 1} . $$ {#eq:ldif-finite}
Demek ki derecesi $n$ olan ve $S$'nin dışında dallanmayan yalnızca sonlu sayıda $E \subset \mathbb{C}$ sayı cismi vardır.
:::

::: proof
$\mathfrak{P}$, $E$'nin $p$'nin üstündeki, $e$ ve $f$ ile bir asalı olsun. @thm:ldif-exponent gereğince diferentteki üssü en çok $e - 1 + e\,v_p(e)$'dir. Bu, uysal asallar için de doğrudur. $p^{v_p(e)} \leq e \leq n$'den $v_p(e) \leq \lfloor \log_p n \rfloor = c$ elde ederiz. Demek ki $f \cdot d \leq ef(1 + c) - f$'dir. Bütün $\mathfrak{P} \mid p$'ler üzerinden $ef$'lerin toplamı $n$'dir ve $f$'lerin toplamı en az $1$'dir. @thm:ldif-local-global gereğince $p$'nin $d_E$'deki üssü en çok $n(1 + c) - 1$'dir. $S$'nin dışındaki bir asal $d_E$'yi bölmez. Bu, sınırı ispatlar ve gerisi Hermite teoremidir (@thm:geon-hermite).
:::

$n > 1$ için boş $S$ kümesi hiçbir cisim vermez (@thm:geon-ramified-prime).

::: pitfall pit:ldif-finite (Derece sabit tutulmalıdır)
Derece için bir sınır olmadan cisimlerin sayısı sonsuz olabilir. $k = 2, 3, \dots$ ile $\mathbb{Q}(\zeta_{2^k})$ cisimlerinin hepsi $2$'nin dışında dallanmaz. Diskriminantları sınırsız büyür ve $\lvert d_E \rvert^{1/n}$ sayıları da öyle büyür: @eq:ldif-upper içinde en büyük üst sıçrama $k - 1$'dir.
:::

## 2 ve 3 asalları için cisimler

Teoremi $S = \{2, 3\}$ için açık hâle getiriyoruz. $S$'nin dışında dallanmayan kuadratik cisimler, $c = -1, \pm2, \pm3, \pm6$ ile $\mathbb{Q}(\sqrt c)$'dir. Diskriminantları şunlardır:
$$ -3 , \quad -4 , \quad \pm8 , \quad 12 , \quad \pm24 . $$

Kübik cisimler için @eq:ldif-finite içindeki sınır $2^5 \cdot 3^5$'tir. Daha iyisini yapabiliriz. $2$ dallanıyorsa ya $d = 2$ ile $e = 3$'tür ya da $e = 2$ ve $f = 1$ olan bir yer vardır ve o zaman $d \leq 3$'tür. Demek ki $2$'nin üssü en çok $3$'tür. $3$ için $5$ sınırına $\mathbb{Q}_3(\sqrt[3]3)$ ile ulaşılır. Demek ki $\lvert d_E \rvert \leq 2^3 \cdot 3^5 = 1944$'tür.

::: example ex:ldif-two-three (Dokuz kübik cisim)
Hunter'ın bir teoremi gereğince $E$'nin şu üç özelliği taşıyan bir $\alpha$ tam sayısı vardır [@cohen1993, Teorem 6.4.2]: $\alpha \notin \mathbb{Z}$'dir, izi $0$ ya da $1$'dir ve eşleniklerinin mutlak değerlerinin karelerinin toplamı en çok $\frac13 + \frac2{\sqrt3}\sqrt{\frac{\lvert d_E \rvert}3}$'tür. Derece $3$ olduğundan $\alpha$, $E$'yi üretir. $\lvert d_E \rvert \leq 1944$ için toplam $30$'dan küçüktür. Demek ki $\alpha$'nın minimal polinomu sonlu sayıda polinomdan biridir. Bir bilgisayar, bunların hepsi için $d_E$'yi @alg:ldif-discriminant ile bulur. İzomorfizma farkıyla, $\{2, 3\}$'ün dışında dallanmayan dokuz kübik cisim vardır.

| $d_E$ | polinom | $d_E$ | polinom | $d_E$ | polinom |
| --- | --- | --- | --- | --- | --- |
| $81 = 3^4$ | $x^3 - 3x - 1$ | $-243 = -3^5$ | $x^3 - 3$ | $-972 = -2^2 \cdot 3^5$ | $x^3 - 6$ |
| $-108 = -2^2 \cdot 3^3$ | $x^3 - 2$ | $-324 = -2^2 \cdot 3^4$ | $x^3 - 3x - 4$ | $-972 = -2^2 \cdot 3^5$ | $x^3 - 12$ |
| $-216 = -2^3 \cdot 3^3$ | $x^3 + 3x - 2$ | $-648 = -2^3 \cdot 3^4$ | $x^3 - 3x - 10$ | $1944 = 2^3 \cdot 3^5$ | $x^3 - 9x - 6$ |

Hepsi için $3$'ün üssü $3$, $4$ ya da $5$'tir. Demek ki $3$ her cisimde tam dallanır ve @ex:ldif-exponents örneğindeki üç değerin üçü de ortaya çıkar. Yalnızca $2$'de dallanan bir kübik cisim yoktur. $d_E = -972$ olan iki cisim farklıdır. $\mathbb{Q}_7$ üzerinde $6 \equiv -1$ sayısı bir küptür, $12 \equiv 5$ ise değildir. Demek ki $7$ birinci cisimde tam parçalanır, ikincisinde atıldır. @fig:ldif-finite cisimleri bir doğru üzerinde gösterir.
:::

::: figure fig:ldif-finite {fig=t5-ldif-finite width=0.95}
$2$ ve $3$'ün dışında dallanmayan $7$ kuadratik ve $9$ kübik cisim, $\log\lvert d_E \rvert$'ye göre bir doğru üzerinde. Diskriminantı pozitif olan cisimler doğrunun yukarısında, ötekiler aşağısındadır. Her satırdaki kalın işaret @thm:ldif-finite teoreminin sınırıdır: derece $2$ için $24$, derece $3$ için $7776$.
:::

## Bir diskriminantı asal asal hesaplamak

Bir kübik cisim için yerel yöntem, bir program için yeterince kısadır. $h(x)$, katsayıları tam sayı, derecesi $3$ ve diskriminantı $D$ olan monik indirgenemez bir polinom olsun. @thm:nrmd-index gereğince $p$'nin $D$'deki ve $d_E$'deki üsleri bir çift sayı kadar farklıdır. Demek ki yalnızca $p^2 \mid D$ olan asallar ilginçtir.

$h(x)$'in $\mathbb{Z}_p$'de bir $c$ kökü varsa $h(x) = (x - c)q(x)$ ve $D = \operatorname{disc}(q) \cdot q(c)^2$'dir. Demek ki $\mathbb{Q}_p[x]/(q) \cong \mathbb{Q}_p[x]/(x^2 - D)$'dir; bu, $\sqrt D$'nin cebiridir ve üs yalnızca $D$'nin kareler modülündeki sınıfına bağlıdır.

::: algorithm alg:ldif-discriminant (Bir kübik cismin diskriminantı)
Girdi: $\mathbb{Q}$ üzerinde indirgenemez olan $h(x) = x^3 + bx^2 + cx + d$'nin katsayıları. Çıktı: bir kökün $E$ cismi için $d_E$.

1. $D = \operatorname{disc}h$'yi hesaplayın ve $p^2 \mid D$ olan $p$ asallarını bulun. Her biri için $p$'nin $d_E$'deki $s_p$ üssünü 2-5. adımlarla hesaplayın. O zaman $d_E = D\prod_p p^{s_p - v_p(D)}$'dir.
2. $h(x)$, $p$ modülünde bir $(x - a)^3$ küpü değilse 5. adıma gidin. Küp ise $h(x)$'in yerine $h(x + a)$ koyun. Şimdi $p$ sayısı $b$, $c$ ve $d$'yi böler.
3. $h(x)$'in Newton çokgeninin birden çok kenarı varsa 5. adıma gidin. Yoksa $r = v_p(d)$ olsun. $3 \mid r$ ise $h(x)$'in yerine $p^{-r}h(p^{r/3}x)$ koyun ve 2. adıma gidin.
4. Şimdi $L = \mathbb{Q}_p[x]/(h)$ tam dallanır. $p \neq 3$ ise $s_p = 2$'dir. $p = 3$ ise, $\alpha$, $h(x)$'in bir kökü olmak üzere, $r \equiv 1 \pmod 3$ için $\Pi = \alpha/3^{(r - 1)/3}$'ün ya da $r \equiv 2 \pmod 3$ için $\Pi = \alpha^2/3^{(2r - 1)/3}$'ün Eisenstein polinomunu bulun. O zaman @alg:ldif-exponent gereğince $s_p = d(L/\mathbb{Q}_3)$'tür.
5. $h(x)$'in $\mathbb{Z}_p$'de bir kökü vardır ya da $h(x)$, $p$ modülünde indirgenemezdir. Tek sayı olan $p$ için $s_p$, $v_p(D)$ çift sayı ise $0$, tek sayı ise $1$ olsun. $p = 2$ için, $4 \nmid D'$ ile $D = 4^jD'$ yazın. O zaman $s_2$, $D' \equiv 1 \pmod 4$ için $0$, $D' \equiv 3 \pmod 4$ için $2$ ve çift sayı olan $D'$ için $3$'tür.
:::

5\. adımda son polinomun $D$'sini kullanıyoruz. 3. adımdaki her değiştirme onu $p^{2r}$'ye böler, dolayısıyla sınıfı değişmez ve algoritma durur. $h(x)$, $p$ modülünde indirgenemezse $L$ dallanmamıştır ve $D$ bir birimdir. $p = 2$ için bu durumda $\sqrt D$'nin cismi de dallanmamıştır, dolayısıyla $D \equiv 1 \pmod 4$'tür ve adım $0$ verir.

::: example ex:ldif-algorithm (Algoritma elle)
$D = 108 - 2700 = -2592 = -2^5 \cdot 3^4$ ile $h(x) = x^3 - 3x - 10$ olsun.

*$p = 2$.* $2$ modülünde $h(x) \equiv x^3 + x = x(x + 1)^2$'dir. Bu bir küp değildir. Demek ki 5. adım $D = 4^2 \cdot (-162)$ ile uygulanır ve $s_2 = 3$'tür.

*$p = 3$.* $3$ modülünde $h(x) \equiv x^3 - 1 = (x - 1)^3$'tür. O zaman $h(x + 1) = x^3 + 3x^2 - 12$'dir. $(0, 1)$, $(2, 1)$ ve $(3, 0)$ noktaları, $r = 1$ ile tek bir kenar verir. Bu bir Eisenstein polinomudur. @eq:ldif-eisenstein içinde $i = 1$ olan terim eksiktir, $i = 2$ olan $3 + 1 = 4$ ve $i = 3$ olan $5$'tir. Demek ki $s_3 = 4$ ve $d_E = -2^3 \cdot 3^4 = -648$'dir.
:::

```go file=examples/T5/different/different.go region=cubic
// local returns the exponent of p in the discriminant of the field of a root
// of x^3 + bx^2 + cx + d.
func local(b, c, d, p int64) int {
    for {
        a := mod(-d, p) // for p = 3 the cube root of -d modulo 3 is -d
        if p != 3 {
            a = mod(-b*inverse(3, p), p)
        }
        b, c, d = b+3*a, c+2*a*b+3*a*a, d+a*(c+a*(b+a))
        r := val(d, p)
        if b%p != 0 || c%p != 0 || d%p != 0 || 3*val(b, p) < r || 3*val(c, p) < 2*r {
            return quadratic(Disc(b, c, d), p) // step 5
        }
        if r%3 == 0 {
            q := power(p, r/3)
            b, c, d = b/q, c/(q*q), d/(q*q*q)
            continue
        }
        if p != 3 {
            return 2
        }
        if r%3 == 2 { // pass to the square of the root
            b, c, d = 2*c-b*b, c*c-2*b*d, -d*d
            r *= 2
        }
        q := power(p, r/3)
        return Exponent(p, []int64{d / (q * q * q), c / (q * q), b / q, 1})
    }
}
```

`Discriminant` fonksiyonu $D$'yi çarpanlarına ayırır, $p^2 \mid D$ olan asallar için `local` fonksiyonunu çağırır ve çarpar. Testler onu, $m \leq 200$ olan bütün saf kübik cisimler için @prop:nrmd-pure-cubic ile, `Exponent` fonksiyonunu ise kuadratik cisimlerin bilinen diskriminantlarıyla karşılaştırır. Ayrıca `Exponent` fonksiyonunu Bölüm 7'nin Galois genişlemeleri için Hilbert formülüyle karşılaştırır ve @ex:ldif-two-three örneğindeki dokuz cismi bulurlar.

::: check chk:ldif-finite
1. Kuadratik cisimler ve $S = \{2\}$ için teoremin sınırını verin. Hangi cisimler vardır?
2. Algoritmayı $x^3 - 9x - 6$ için kullanın.
3. $E$, yalnızca $5$'te dallanan bir kübik cisim olsun. $\lvert d_E \rvert$'nin $5$ ya da $25$ olduğunu gösterin. Sonra $\pm5$'i ve $-25$'i @eq:geon-lower ve @thm:nrmd-stickelberger ile dışlayın.
:::
