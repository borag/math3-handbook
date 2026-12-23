---
title: "Euler'in polinomu"
source: content/T2-algebraic-number-theory/08-quadratic-fields/09-qfld-euler.md
source_hash: "7886ef18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1772'de Euler, $x^2 - x + 41$'in $x = 1, \dots, 40$ için bir asal olduğunu belirtti [@euler1772]. $n = x - 1$ ile bu, $n = 0, \dots, 39$ için $n^2 + n + 41$'dir. Tek bir polinomdan art arda kırk asalın (@fig:qfld-euler) bir nedeni olmalıdır. Neden, bir cismin sınıf sayısının $1$ olmasıdır.

## Asallar ve esas idealler

$n^2 + n + q$ değeri, $\omega = (1 + \sqrt{1 - 4q})/2$ ile $n + \omega$'nın normudur. Bir sınıra kadar bütün değerler asalsa küçük asallar bir normu bölmez, dolayısıyla atıldırlar. Küçük idealleri olmayan bir cismin az sınıfı vardır.

::: theorem thm:qfld-rabinowitsch (Rabinowitsch) {lean="none: the criterion of Rabinowitsch needs class number one for the discriminant 1 minus 4q and the splitting of small primes, a long proof that Mathlib does not have"}
$q \geq 2$, $d = 1 - 4q$'nun bir temel diskriminant olduğu bir tam sayı olsun. O zaman $n^2 + n + q$, ancak ve ancak $h(d) = 1$ ise bütün $0 \leq n \leq q - 2$ tam sayıları için bir asaldır.
:::

::: proof
$\omega = (1 + \sqrt d)/2$ için $\operatorname{N}(x + y\omega) = x^2 + xy + qy^2$'dir.

*$h(d) = 1$ olsun.* Bir $0 \leq n \leq q - 2$ için $v = n^2 + n + q$'nun asal olmadığını varsayın. O zaman $q > 1$ için $1 < v \leq (q - 2)(q - 1) + q = q^2 - 2q + 2 < q^2$ olur. Demek ki $v$'nin bir $p < q$ asal çarpanı vardır. $n + \omega$ ile eşleniğinin çarpımı $p$'ye bölünür, ama çarpanların hiçbiri bölünmez. Demek ki $p\mathcal{O}_K$ bir asal ideal değildir ve normu $p$ olan bir ideal vardır. Bu ideal esastır, dolayısıyla $x, y$ tam sayıları ile $p = x^2 + xy + qy^2$, yani $4p = (2x + y)^2 + (4q - 1)y^2$'dir. Burada $y \neq 0$'dır, çünkü $p$ bir kare değildir. Buradan $4p \geq 4q - 1$, dolayısıyla $p \geq q$ olur. Bu bir çelişkidir.

*Bütün değerler asal olsun.* $h(d) > 1$ olduğunu varsayın. @prop:idfn-class-bound gereğince her sınıf, $\mathcal{O}_K$'nin normu en çok $\sqrt{\lvert d \rvert/3}$ olan bir idealini içerir. Demek ki normu en çok bu sınır olan ve esas olmayan bir asal ideal vardır. Atıl bir asal esastır, dolayısıyla bu idealin normu bir $p$ asalıdır ve @prop:idfn-quadratic-ideals gereğince bu ideal, $0 \leq b \leq p - 1$ ve $p \mid \operatorname{N}(b + \omega) = b^2 + b + q$ ile $\mathbb{Z}p + \mathbb{Z}(b + \omega)$'dır. Şu geçerlidir:
$$ p \leq \sqrt{\frac{4q - 1}{3}} < q, \qquad \text{çünkü } 3q^2 - 4q + 1 = (3q - 1)(q - 1) > 0 . $$
Demek ki $b \leq q - 2$'dir ve varsayım gereğince $b^2 + b + q$ bir asaldır. $p$'ye bölünür, dolayısıyla $p$'dir. Ama $b^2 + b + q \geq q > p$'dir. Bu bir çelişkidir.
:::

$q = 2$ için teorem, biricik $n = 0$ değerinin $2$ asalını verdiğini ve $h(-7) = 1$ olduğunu söyler. $q - 2$ sınırı olabilecek en iyi sınırdır, çünkü $n = q - 1$ için değer $q^2$'dir.

::: figure fig:qfld-euler {fig=t2-qfld-euler width=0.9}
$0 \leq n \leq 45$ için $n^2 + n + 41$ değerleri. Dolu bir nokta bir asaldır, içi boş bir nokta ise asal olmayan bir değerdir. Bunların ilk ikisi $n = 40$'ta $41^2$ ve $n = 41$'de $41 \cdot 43$'tür.
:::

::: example ex:qfld-lucky (Euler'in şanslı sayıları)
$q \geq 2$ olan ve $\lvert d \rvert < 10\,000$ aralığında sınıf sayısı $1$ olan $1 - 4q$ temel diskriminantları $-7, -11, -19, -43, -67, -163$'tür. Bunlar $q = 2, 3, 5, 11, 17, 41$ verir. $q = 41$ için $n^2 + n + 41$ değerleri $41$'den $39 \cdot 40 + 41 = 1601$'e kadar gider ve $40$ tanesinin hepsi asaldır (@fig:qfld-euler). $q = 7$ için $1 - 4q = -27$ sayısı bir temel diskriminant değildir ve $n = 1$, $9$ verir. $q = 6$ için $h(-23) = 3$'tür ve $n = 0$, $6$ verir.
:::

## Sınıf sayıları nasıl büyür

$1 - 4q$ temel diskriminant olmak üzere, bütün $0 \leq n \leq q - 2$ için $n^2 + n + q$'nun bir asal olduğu daha büyük bir $q$ var mıdır? Teorem gereğince bu, sınıf sayısı $1$ olan başka bir cisim olup olmadığını sorar. Cevap yüz yıldan uzun sürdü ve onu ispatsız ifade ediyoruz.

::: theorem thm:qfld-class-number-one (Heegner, Baker, Stark) {lean="none: Mathlib does not have the theorem of Heegner, Baker and Stark"}
Sınıf sayısı $1$ olan tam olarak dokuz sanal kuadratik cisim vardır. Bunların diskriminantları şunlardır:
$$ -3, \ -4, \ -7, \ -8, \ -11, \ -19, \ -43, \ -67, \ -163 . $$
:::

İspatlar Heegner'e [@heegner1952], Baker'a [@baker1966] ve Stark'a [@stark1967] aittir. @fig:qfld-class-numbers, $-1000 < d < 0$ için sınıf sayılarını gösterir. Bu aralıkta $305$ temel diskriminant vardır. En büyük sınıf sayısı, $d = -959$'da $36$'dır. Teoremin dokuz cisminin hepsi soldadır. Sınıf sayısı şu $18$ diskriminant için $2$'dir:
$$ \begin{gathered} -15, -20, -24, -35, -40, -51, -52, -88, -91, \\ -115, -123, -148, -187, -232, -235, -267, -403, -427 , \end{gathered} $$
ve $-10\,000$'e kadar başka hiçbiri için $2$ değildir.

::: figure fig:qfld-class-numbers {fig=t2-qfld-class-numbers width=0.95}
$-1000 < d < 0$ olan $305$ temel diskriminantın $h(d)$ sınıf sayıları. Daha büyük noktalar, $h(d) = 1$ olan dokuz cisim ve $h(d) = 2$ olan on sekiz cisimdir. Eğri $\sqrt{\lvert d \rvert}$'dir.
:::

Resim, $h(d)$'nin, büyük sıçramalarla, $\sqrt{\lvert d \rvert}$ gibi büyüdüğünü düşündürür. Siegel bu türden bir ifade ispatladı [@siegel1935]. Her $\delta > 0$ için, öyle bir $c > 0$ sabiti vardır ki bütün temel $d < 0$ diskriminantları için $h(d) > c\lvert d \rvert^{1/2 - \delta}$ olur. Demek ki her sınıf sayısı sonlu sayıda sanal cisme aittir. İspat $c$'yi hesaplamak için bir yol vermez.

Gerçek cisimler için resim farklıdır. $0 < d < 1000$ olan $302$ temel diskriminanttan $176$ tanesinin sınıf sayısı $1$'dir. Sınıf sayısı $1$ olan sonsuz sayıda gerçek kuadratik cisim olup olmadığı bilinmemektedir. Farkın nedeni, büyük olabilen $\varepsilon$ birimidir. Uzun bir devir birçok indirgenmiş formu tüketir.

::: check chk:qfld-euler
1. $n^2 + n + 17$'nin $0 \leq n \leq 15$ için asal olduğunu doğrudan gösterin. Bu hangi sınıf sayısını verir?
2. $n^2 + n + 41$'in sonsuz sayıda $n$ için $41$'e bölündüğünü ve hiçbir $n$ için hiçbir $p < 41$ asalına bölünmediğini gösterin.
3. $q = 11$ için, $n^2 + n + 11$'in yeniden asal olduğu ilk $n > 9$'u bulun.
:::
