---
title: "Üç yerel parçada bir diskriminant"
source: content/T5-local-fields/08-different-discriminant/01-ldif-opening.md
source_hash: "1ff9a24c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$h(x) = x^3 - 10$ ve $E = \mathbb{Q}(\sqrt[3]{10})$ olsun. $x^3 - m$'nin diskriminantı $-27m^2$'dir, dolayısıyla
$$ \operatorname{disc}h = -2700 = -2^2 \cdot 3^3 \cdot 5^2 , \qquad d_E = -300 = -2^2 \cdot 3 \cdot 5^2 . $$ {#eq:ldif-opening}
İkinci sayı @prop:nrmd-pure-cubic önermesindedir, çünkü $10 \equiv 1 \pmod 9$'dur. T2'de bunun ispatı bir tam taban gerektirir ve burada taban, tuhaf $\frac13(1 + \sqrt[3]{10} + \sqrt[3]{10}^{\,2})$ sayısını içerir. Şimdi bunun yerine $E$'nin tamlamalarına bakıyoruz. Bunlar @ex:lext-cube-root-ten örneğindedir.

*$2$ ve $5$ asalları.* $\mathbb{Q}_2$ üzerinde ve $\mathbb{Q}_5$ üzerinde $x^3 - 10$ polinomu bir Eisenstein polinomudur. Demek ki tek bir $L$ tamlaması vardır ve @thm:lunr-eisenstein gereğince $\mathcal{O}_L = \mathbb{Z}_p[\sqrt[3]{10}]$'dur. Bu halkanın $1, x, x^2$ tabanının diskriminantı $-2700$'dür. Bu, $p = 2$ için ve $p = 5$ için de $2$ üssünü verir.

*$3$ asalı.* Burada $c \in \mathbb{Z}_3$ ile $10 = c^3$'tür. Demek ki
$$ x^3 - 10 = (x - c)(x^2 + cx + c^2) , $$ {#eq:ldif-opening-three}
ve iki tamlama vardır: $\mathbb{Q}_3$ ve $\mathbb{Q}_3(\zeta_3)$. Kuadratik çarpanın diskriminantı $c^2 - 4c^2 = -3c^2$'dir ve $c$ bir birimdir. Demek ki ikinci tamlama $1$ üssünü verir. Birincisi $0$ verir.

Ama polinomun üssü $3$'tür. Öteki iki $3$ çarpanı nerededir? Kuadratik çarpanın $c$'deki değeri $3c^2$'dir. Bir $h_1h_2$ çarpımının diskriminantı, $\operatorname{disc}(h_1)\operatorname{disc}(h_2)$ ile, $h_1(x)$'in bir kökü ile $h_2(x)$'in bir kökü arasındaki bütün farkların çarpımının karesinin çarpımıdır. Bu kare $(3c^2)^2 = 9c^4$'tür. Demek ki
$$ -2700 = 1 \cdot (-3c^2) \cdot 9c^4 . $$
$9$ çarpanı iki cisimden hiçbirine ait değildir. İki çarpanın köklerinin birbirine yakın olduğunu, yani $x^3 - 10$'un $3$ asalı için kötü bir polinom olduğunu söyler.

*Öteki asallar.* $p \neq 2, 3, 5$ için $-2700$ diskriminantı $\mathbb{Z}_p$'de bir birimdir ve üs $0$'dır.

Cisimlerin üslerini bir araya getirirsek $2^2 \cdot 3 \cdot 5^2 = 300$ elde ederiz. Bu, $\lvert d_E \rvert$'dir. Hesap bir program önerir.

1. $\mathbb{Q}_p$'nin bir genişlemesi için diskriminantı tanımlayın ve onun için kurallar bulun (@sec:ldif-different).
2. Onu tek bir polinomdan (@sec:ldif-derivative) ya da Galois grubundan (@sec:ldif-hilbert) hesaplayın. Ne kadar büyük olabilir (@sec:ldif-exponent)?
3. $\lvert d_E \rvert$'nin her zaman yerel parçaların çarpımı olduğunu ispatlayın (@sec:ldif-local-global) ve bunu cisim ailelerinin bütünü için kullanın (@sec:ldif-pure, @sec:ldif-finite).

::: check chk:ldif-opening
1. Aynısını $x^3 - 2$ için yapın. Hangi asallar ortaya çıkar ve $p = 3$ için hangi polinomu kullanırsınız?
2. $m \equiv \pm1 \pmod 9$ karesiz ve $m > 1$ olsun. $3$'ün hangi kuvveti $\mathbb{Q}(\sqrt[3]m)$'nin diskriminantını, hangi kuvveti $x^3 - m$'nin diskriminantını böler?
3. $\mathbb{Q}(\sqrt{-5})$'in diskriminantının yerel parçalarını bulun.
:::
