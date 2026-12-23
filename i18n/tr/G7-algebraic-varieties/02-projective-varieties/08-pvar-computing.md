---
title: "Noktaları saymak"
source: content/G7-algebraic-varieties/02-projective-varieties/08-pvar-computing.md
source_hash: "ed3fdf42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu bir cisim üzerindeki noktalar

Sonlu bir cisim üzerinde her varyetenin noktalarını sayabiliriz. $\mathbb{F}_q$, $q$ elemanlı cisim olsun. Cebirsel kapalı değildir, dolayısıyla @thm:pvar-nullstellensatz gibi, sıfırlar gerektiren teoremler onun üzerinde geçerli değildir. Projektif uzayın tanımı ve doğrusal cebir ise geçerlidir.

::: proposition prop:pvar-count-space (Projektif uzayın noktaları)
$\mathbb{P}^n(\mathbb{F}_q)$'nun nokta sayısı şudur:
$$ 1 + q + q^2 + \dots + q^n = \frac{q^{n + 1} - 1}{q - 1} $$ {#eq:pvar-count-space}
Özel olarak bir doğrunun $q + 1$, düzlemin $q^2 + q + 1$ noktası vardır.
:::

::: proof
İki kez sayarız. Birincisi, $\mathbb{F}_q^{n + 1}$'de sıfırdan farklı $q^{n + 1} - 1$ vektör vardır. Her $[a]$ noktasının, $\lambda \ne 0$ olmak üzere $q - 1$ tane $\lambda a$ koordinat vektörü vardır. Bu, sağdaki oranı verir.

İkincisi, @eq:pvar-cells eşitliğindeki gibi, projektif uzay, boyutları $n, n - 1, \dots, 0$ olan afin uzayların ayrık birleşimidir. Boyutu $m$ olan parçanın noktaları, $a_i$'ler $\mathbb{F}_q$'da olmak üzere $[0 : \dots : 0 : 1 : a_1 : \dots : a_m]$'dir ve bunlardan $q^m$ tane vardır. Bu, soldaki toplamı verir.
:::

::: lean prop:pvar-count-space
:::

$q = 2$ için düzlemin $7$ noktası vardır. $7$ doğrusu da vardır, çünkü bir doğru, denkleminin $[a : b : c]$ katsayılarıyla, bir çarpan farkıyla, verilir. Her doğrunun $3$ noktası vardır ve her noktadan üç doğru geçer (@fig:pvar-fano).

::: figure fig:pvar-fano {fig=g7-pvar-fano width=0.5}
$\mathbb{P}^2(\mathbb{F}_2)$'nin yedi noktası ve yedi doğrusu. $110$ etiketi $[1 : 1 : 0]$ demektir. Her doğru üzerindeki üç vektörün toplamı $0$'dır. Doğrulardan biri bir çember olarak çizilmiştir.
:::

Resme *Fano düzlemi* denir. Çember, $x + y + z = 0$ doğrusudur.

## Bir koniğin noktaları

$\mathbb{F}_q$ üzerinde bir koniğin kaç noktası vardır? $xz = y^2$ koniğinin $q + 1$ noktası vardır, çünkü @prop:pvar-conic-line her cisim üzerinde geçerlidir. @thm:pvar-quadrics bu sayıyı $\mathbb{F}_q$ üzerinde rankı $3$ olan öteki koniklere taşımaz, çünkü ispatı karekökler alır.

::: proposition prop:pvar-count-conic (Rankı 3 olan bir koniğin noktaları) {lean="none: Mathlib has the number of solutions of quadratic equations over finite fields only through Gauss sums, not the q + 1 points of a conic in P^2"}
$q$ tek sayı olsun ve $Q(x, y, z)$, $\mathbb{F}_q$ üzerinde derecesi $2$ ve rankı $3$ olan bir form olsun. O zaman $Q = 0$ koniğinin $\mathbb{P}^2(\mathbb{F}_q)$'da tam $q + 1$ noktası vardır.
:::

::: proof
*Bir nokta vardır.* Simetrik bir matrisin köşegen biçimi, karakteristiği $2$ olmayan her cisim üzerinde vardır (A2, @thm:form-orthogonal-basis). Öyleyse $a, b, c \ne 0$ olmak üzere $Q = ax^2 + by^2 + cz^2$ olsun. $z = 1$ olan bir sıfır, yani $ax^2 = -c - by^2$ arıyoruz. $\mathbb{F}_q$'daki kareler, $0$ ile sıfırdan farklı $q - 1$ elemanın yarısıdır, dolayısıyla bunlardan $(q + 1)/2$ tane vardır. O zaman $ax^2$, $(q + 1)/2$ değer alır ve $-c - by^2$, $(q + 1)/2$ değer alır. Bunlar birlikte, $q$ elemanlı bir kümede $q + 1$ değerdir. Demek ki iki tarafın ortak bir değeri vardır.

*Bu noktadan geçen doğrular.* Koordinatları, nokta $p = [1 : 0 : 0]$ olacak biçimde değiştirin. O zaman $Q$'nun $x^2$ terimi yoktur ve bir $\ell$ doğrusal formu ile derecesi $2$ olan bir $g$ formu için
$$ Q = x\,\ell(y, z) + g(y, z) $$ {#eq:pvar-through-point}
olur. $\ell = 0$ ise $Q$, $x$'i içermez ve rankı en çok $2$'dir. Demek ki $\ell \ne 0$'dır. Her $[b : c] \in \mathbb{P}^1(\mathbb{F}_q)$ için $p$ ve $[0 : b : c]$'den geçen doğruyu alın. Bunlar $p$'den geçen $q + 1$ doğrudur. Doğrunun $p$ dışındaki noktaları, $t \in \mathbb{F}_q$ olmak üzere $[t : b : c]$'dir. $\ell(b, c) \ne 0$ ise yalnız bir $t$, $t\,\ell(b, c) + g(b, c) = 0$ eşitliğini sağlar. Bu, doğruların $q$ tanesi için olur.

Son doğru için $\ell(b, c) = 0$'dır ve bu doğru koniğin ikinci bir noktasını yalnızca $g(b, c) = 0$ ise içerir. Ama o zaman $\ell$ ile $g$'nin $[b : c]$ ortak sıfırı vardır, dolayısıyla $\ell$, $g$'yi böler. O hâlde bir $m$ doğrusal formuyla $Q = \ell \cdot (x + m)$'dir ve rank en çok $2$'dir. Demek ki son doğru ikinci bir nokta içermez ve koniğin $1 + q$ noktası vardır.
:::

İspattaki son doğru, $p$'deki teğettir. Rankı daha küçük olan formlar için nokta sayıları başkadır.

- Rank $1$: $q + 1$ noktalı bir çift katlı doğru.
- Rank $2$, $\mathbb{F}_q$ üzerinde bir çarpanlara ayrılışla: tek bir ortak noktası olan iki doğru, dolayısıyla $2(q + 1) - 1 = 2q + 1$ nokta.
- Rank $2$, $\mathbb{F}_q$ üzerinde bir çarpanlara ayrılış olmadan: iyi koordinatlarda $Q = a(y^2 - ez^2)$'dir; burada $e$ bir kare değildir. Tek nokta $[1 : 0 : 0]$'dır.

@exr:pvar-conics-f5, $q = 5$ için her durumun kaç kez ortaya çıktığını bulur.

## İki program

Birinci program, @prop:pvar-five-points önermesinin koniğini, altı katsayısı için beş doğrusal denklemden bulur. Cramer kuralı gereğince matrisin, boyutu $5$ olan minörleri, değişen işaretlerle, bir çözümdür. Ancak ve ancak beş denklem bağımsızsa bunların en az biri $0$ değildir.

::: algorithm alg:pvar-conic (Beş noktadan geçen konik)
Girdi: $\mathbb{P}^2$'nin tam sayı koordinatlı beş noktası. Çıktı: noktalarda sıfır olan $Q$ formundaki $x^2, xy, y^2, xz, yz, z^2$'nin katsayıları ya da $Q$'nun biricik olmadığı cevabı.

1. Her nokta için $(x^2, xy, y^2, xz, yz, z^2)$ satırı olan matrisi yazın.
2. $j = 0, \dots, 5$ için $q_j$, $(-1)^j$ ile, $j$ sütunu olmadan alınan determinantın çarpımı olsun. Sütunları $0$'dan başlayarak sayın.
3. Bütün $q_j$'ler $0$ ise form biricik değildir. Aksi hâlde en büyük ortak bölene bölün.
:::

```go file=examples/G7/projective/projective.go region=conic
g := 0
for j := range q { // the minor without the column j, with its sign
    var rows [][]int
    for _, p := range pts {
        rows = append(rows, without(monomials(p), j))
    }
    q[j] = det(rows)
    if j%2 == 1 {
        q[j] = -q[j]
    }
    g = gcd(g, q[j])
}
if g == 0 {
    return q, false // the five conditions are dependent
}
for j := range q {
    q[j] /= g
}
```

@ex:pvar-five-points örneğinin noktaları için program, işaret farkıyla, $3xy + yz - 4xz$'yi döndürür. @prop:pvar-five-points gereğince, beş farklı nokta için formun biricik olmaması yalnızca bunların dördü bir doğru üzerindeyse olur.

İkinci program noktaları sayar. Her noktayı bir kez, @prop:pvar-count-space önermesinin ikinci sayımındaki gibi, sıfırdan farklı ilk bileşeni $1$ olan koordinat vektörüyle alır.

::: algorithm alg:pvar-count ($\mathbb{F}_p$ üzerindeki noktalar)
Girdi: bir $n$ sayısı, bir $p$ asalı ve $n + 1$ değişkenli, tam sayı katsayılı bir $f$ formu. Çıktı: $f$'nin $\mathbb{P}^n(\mathbb{F}_p)$'deki sıfırlarının sayısı.

1. Her $i = 0, \dots, n$ yeri için, $i$ yerindeki bileşeni $1$ olan $(0, \dots, 0, 1, *, \dots, *)$ vektörlerini alın.
2. $i$ yerinden sonraki bileşenlerin $p^{n - i}$ seçimini dolaşın ve $f \equiv 0 \pmod p$ olanları sayın.
:::

$f = 0$ ile algoritma bütün uzayı sayar. Tablonun ilk iki satırı iki önermeyle uyuşur.

| $p$ | $3$ | $5$ | $7$ | $11$ |
|---|---|---|---|---|
| $\mathbb{P}^2(\mathbb{F}_p)$'nin noktaları | $13$ | $31$ | $57$ | $133$ |
| $xz = y^2$'nin noktaları | $4$ | $6$ | $8$ | $12$ |
| $3xy + yz - 4xz = 0$'ın noktaları | $7$ | $6$ | $8$ | $12$ |

Son satırda bir sayı farklıdır: $p = 3$ için koniğin $4$ değil, $7$ noktası vardır. Burada rank $2$'dir: $3xy + yz - 4xz \equiv z(y - x) \pmod 3$, $2 \cdot 3 + 1 = 7$ noktalı bir doğru çiftidir.

::: check chk:pvar-computing
1. $\mathbb{P}^3(\mathbb{F}_2)$'nin kaç noktası vardır ve onun içindeki bir düzlemin kaç noktası vardır?
2. $\mathbb{F}_7$ üzerinde $xz = y^2$'nin kaç noktası $x \ne 0$ parçasındadır?
3. $\mathbb{F}_3$ üzerinde $x^2 + y^2 = 0$'ın düzlemde kaç noktası vardır, $x^2 - y^2 = 0$'ın kaç noktası vardır?
:::
