---
title: "6'yı çarpanlara ayırmanın iki yolu"
source: content/A7-commutative-algebra/10-valuations-dedekind/01-dede-opening.md
source_hash: "974612a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A = \mathbb{Z}[\sqrt{-5}]$ halkasında A4 şunu buldu:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) , $$ {#eq:dede-six}
burada dört çarpan da indirgenemezdir ve $2$ ile $3$'ün hiçbiri $1 \pm \sqrt{-5}$ ile ilişkili değildir (A4, @prop:ufd-sqrt-minus-five). Bu denklemin arkasındaki idealleri hatırlıyoruz ve sonra onlara her seferinde bir asalda bakıyoruz.

## Dört ideal çarpanı

$P = (2, 1 + \sqrt{-5})$, $Q = (3, 1 + \sqrt{-5})$ ve $Q' = (3, 1 - \sqrt{-5})$ olsun. Sayı kümeleri olarak bunlar şöyledir (A4, @exr:ufd-3-sqrt-minus-five):
$$ P = \{a + b\sqrt{-5} : a \equiv b \bmod 2\}, \quad Q = \{a + b\sqrt{-5} : a \equiv b \bmod 3\}, \quad Q' = \{a + b\sqrt{-5} : a \equiv -b \bmod 3\} . $$
$A$ içindeki indeksleri $2$, $3$ ve $3$'tür. Demek ki bölüm halkaları $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_3$ cisimleridir ve üç ideal de maksimaldir. A4, @ex:ufd-ideal-factorization gereğince şu olur:
$$ (2) = P^2, \qquad (3) = QQ', \qquad (1 + \sqrt{-5}) = PQ, \qquad (1 - \sqrt{-5}) = PQ' . $$ {#eq:dede-four-products}
@eq:dede-six eşitliğinin iki tarafı da aynı ideal çarpımını, $(6) = P^2QQ'$'yü verir. Yalnızca onu iki biçimde, $(P^2)(QQ')$ ve $(PQ)(PQ')$ olarak gruplar. $P$, $Q$, $Q'$'nün hiçbiri esas değildir. $P$'nin bir üretecinin normu $N(2) = 4$'ü ve $N(1 + \sqrt{-5}) = 6$'yı bölerdi. $Q$ ve $Q'$ için ise $N(3) = 9$'u ve $6$'yı bölerdi. Bu norm $1$ değildir, çünkü idealler $A$ değildir. Demek ki $2$ ya da $3$ olurdu, oysa $A$'nın hiçbir elemanının $a^2 + 5b^2$ normu $2$'ye ya da $3$'e eşit değildir. Dolayısıyla üçünden hiçbiri sayıların bir çarpanlara ayrılışında görünemez.

## Her seferinde bir asal

$P$'de yerelleştirin. $A_P$ içinde $3$ sayısı tersinirdir, çünkü $3 \notin P$'dir. Demek ki
$$ 2 = \frac{(1 + \sqrt{-5})(1 - \sqrt{-5})}{3} $$
sayısı, $A_P$ içinde $\pi = 1 + \sqrt{-5}$'in bir katıdır. $PA_P$ ideali $2$ ve $\pi$ ile üretilir, dolayısıyla $PA_P = (\pi)$ olur. $P$ idealinin tek başına onu üreten bir elemanı yoktur, ama yerelleştirmeden sonra böyle bir elemanı olur. Daha ileri gidebiliriz:
$$ \pi^2 = -4 + 2\sqrt{-5} = 2(-2 + \sqrt{-5}) , $$
ve $-2 + \sqrt{-5} \notin P$, $A_P$'nin bir tersinir elemanıdır. Demek ki $2$, tersinir bir eleman çarpı $\pi^2$'dir ve $1 - \sqrt{-5} = 2 - \pi$, tersinir bir eleman çarpı $\pi$'dir. Her sayı $P$'de bir üs alır. Aynısı $Q$'da ve $Q'$'de de işler ve üsler @eq:dede-four-products ile uyuşur.

| Üssün alındığı asal | $2$ | $3$ | $1 + \sqrt{-5}$ | $1 - \sqrt{-5}$ | $6$ |
| --- | --- | --- | --- | --- | --- |
| $P$ | 2 | 0 | 1 | 1 | 2 |
| $Q$ | 0 | 1 | 1 | 0 | 1 |
| $Q'$ | 0 | 1 | 0 | 1 | 1 |

$6$'nın sütunu, $2$ ve $3$'ün sütunlarının toplamıdır ve aynı zamanda $1 + \sqrt{-5}$ ve $1 - \sqrt{-5}$'in sütunlarının toplamıdır. Bu tablo bölümün planını içerir. Bir asaldaki üs bir değerlemedir ve @sec:dede-valuation kısmı, değerlemelerin tanımladığı halkaları inceler. Üsleri tam sayı olan halkalar @sec:dede-dvr kısmının konusudur. @sec:dede-dedekind ve @sec:dede-fractional kısımları bütün asallardaki üsleri bir araya getirir ve bunların bir ideali belirlediğini ispatlar. @sec:dede-class-group kısmı, hangi tabloların sayılardan geldiğini sorar.

::: check chk:dede-opening
1. $\sqrt{-5}$'in tablodaki sütununu ve $1 + 2\sqrt{-5}$'in sütununu bulun.
2. Hangi idealin sütunu $(1, 1, 1)$'dir ve öteki her asaldaki üssü $0$'dır? Bu ideal esas mıdır?
3. $QA_Q$'nun $1 + \sqrt{-5}$ ile üretildiğini gösterin.
:::
