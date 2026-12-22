---
title: Yan kümeler
source: content/A2-advanced-linear-algebra/02-quotients/01-quo-cosets.md
source_hash: "5a5173e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $V$, bir $F$ cismi üzerinde bir vektör uzayıdır ve $W$, $V$'nin bir alt uzayıdır. A1, $v + W$ kümeleriyle daha önce karşılaşmıştı: bir doğrusal denklem sisteminin çözümleri, bir çözüm ile sıfır uzayının toplamıdır (@thm:solution-structure). Bu kısım, bu kümelere bir ad verir ve onların $V$'yi ayrık parçalara böldüğünü ispatlar.

## Yan kümeler ve arkasındaki bağıntı

::: definition def:quo-coset (Yan küme)
$V$ içindeki bir $v$ için, $W$'nin $v$'den geçen **yan küme**si (coset) şu kümedir:
$$ v + W = \{v + w : w \in W\} . $$
:::

::: lean def:quo-coset
:::

$\mathbb{R}^2$'de bir $W$ doğrusu için yan kümeler, @fig:quo-opening içindeki resimde olduğu gibi, $W$'ye paralel doğrulardır. $\mathbb{R}^3$'te bir $W$ düzlemi için yan kümeler, $W$'ye paralel düzlemlerdir (@fig:quo-cosets-planes). $0 + W$ yan kümesi $W$'nin kendisidir.

::: figure fig:quo-cosets-planes {fig=a2-quo-cosets-planes width=0.75}
$\mathbb{R}^3$'te $z = 0$ ile verilen $W$ düzleminin yan kümeleri, $z = c$ düzlemleridir. $v$ ve $v'$ vektörleri aynı düzlemde biter, bu yüzden $v + W = v' + W$ olur. Üstteki düzlem $2v + W$'dir.
:::

$u - v$, $W$'de olduğunda $u \sim v$ yazın. Bu, F1'deki anlamıyla bir denklik bağıntısıdır (@def:equivalence-relation). Yansıyandır, çünkü $v - v = 0$, $W$'dedir. Simetriktir, çünkü $v - u = -(u - v)$. Geçişkendir, çünkü $u - x = (u - v) + (v - x)$. Bu adımların her biri alt uzayın bir kuralını kullanır: $W$, 0'ı içerir ve negatiflere ve toplamlara göre kapalıdır. Yan kümeler bu bağıntının sınıflarıdır.

::: proposition prop:quo-coset-equal (Eşit yan kümeler)
$V$ içindeki $u$ ve $v$ için şunlar denktir: (1) $u + W = v + W$; (2) $u$, $v + W$ içindedir; (3) $u - v$, $W$ içindedir. İki yan küme ya eşittir ya da ayrıktır ve $W$'nin yan kümeleri $V$'yi örter.
:::

::: proof
\(1) doğruysa $u = u + 0$, $u + W = v + W$ içindedir ve bu (2)'dir. (2) doğruysa $W$'de bir $w$ için $u = v + w$ olur ve $u - v = w$ olur, bu da (3)'tür. (3) doğruysa $u + W$, $u$'nun $\sim$ bağıntısına göre sınıfıdır, $v + W$, $v$'nin sınıfıdır ve $u \sim v$ olur. Dolayısıyla sınıflar eşittir (@thm:equivalence-partition). Bir denklik bağıntısının sınıfları ya eşittir ya da ayrıktır ve her $v$, kendi sınıfı $v + W$ içindedir.
:::

::: lean prop:quo-coset-equal
:::

Demek ki bir yan kümenin birçok adı vardır. Yan kümenin her vektörü onun bir [temsilci]{.idx}sidir ve ancak ve ancak $v - v'$ farkı $W$ içindeyse $v + W = v' + W$ olur. @fig:quo-cosets-planes içindeki resimde $v$ ve $v'$ vektörleri, $z = 0$ düzleminin bir vektörü kadar farklıdır, bu yüzden aynı düzleme ad verirler.

::: example ex:quo-solution-set (Bir sistemin çözüm kümesi)
$A$, $F$ üzerinde $m \times n$ bir matris olsun, sıfır uzayı $N(A)$ olsun ve $x_p$, $Ax = b$ denkleminin bir çözümü olsun. @thm:solution-structure gereğince çözüm kümesi, $x_p + N(A)$ yan kümesidir. Örneğin $\mathbb{R}$ üzerinde $x + y + z = 3$ denkleminin çözümleri, $(1, 1, 1) + W$ düzlemini oluşturur. Burada $W$, $x + y + z = 0$ düzlemidir. $(3, 0, 0)$ temsilcisi aynı yan kümeye ad verir, çünkü $(3, 0, 0) - (1, 1, 1) = (2, -1, -1)$, $W$'dedir.
:::

Bir alt uzayın yan kümesine [afin alt uzay]{.idx} da denir. A1, sistemlerin çözüm kümelerini orijinden geçmeyen doğrular ve düzlemler olarak çizmişti. Bunlar afin alt uzaylardır.

::: pitfall pit:quo-coset-not-subspace (Bir yan küme nadiren bir alt uzaydır)
$v + W$ yan kümesi yalnızca $W$'ye eşit olduğunda bir alt uzaydır. Bir alt uzay 0'ı içerir ve ancak ve ancak $-v$, dolayısıyla $v$, $W$ içindeyse 0, $v + W$ içindedir. O zaman @prop:quo-coset-equal gereğince $v + W = W$ olur. $x + y + z = 3$ düzlemi $\mathbb{R}^3$'ün bir alt uzayı değildir ama bir sonraki kısmın bölüm uzayının bir elemanıdır.
:::

::: check chk:quo-cosets
1. $W$, $\mathbb{R}^2$'de $(1, 2)$'nin gerdiği alt uzay olsun. $(3, 1) + W = (5, 5) + W$ mi? $(3, 1) + W = (4, 4) + W$ mi?
2. $\mathbb{R}^3$'te $(0, 0, 1)$'in gerdiği doğrunun yan kümelerini betimleyin.
3. $\mathbb{F}_2$ üzerinde, $\mathbb{F}_2^4$'ün 2 boyutlu bir alt uzayının kaç yan kümesi vardır ve her biri kaç vektör içerir?
:::
