---
title: "F sistemi ne hesaplar"
source: content/F7-type-theory/06-girard-normalization/06-girsn-representable.md
source_hash: "f57476ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F sisteminin kapalı bir $F : \mathrm{Nat} \to \mathrm{Nat}$ terimi, doğal sayılar üzerinde bir fonksiyon tanımlar: @thm:girsn-girard, @thm:sysf-subject-reduction ve @thm:sysf-church-rosser gereğince $F\,\overline{n}$, $\mathrm{Nat}$ tipinin tek bir kapalı normal terimine indirgenir ve @prop:sysf-booleans bu terimleri listeler. Bu terim her $n$ için bir $\overline{f(n)}$ sayı terimi ise, $F$ terimi bir $f$ fonksiyonu tanımlar ve böyle bir fonksiyon tam ve hesaplanabilirdir. Bu kısım bunların hangileri olduğunu sorar.

## İspatlanabilir biçimde tam fonksiyonlar

Bir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu, $k$ argümanlı kapalı bir $F : \mathrm{Nat} \to \dots \to \mathrm{Nat}$ terimi bütün argümanlar için $F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)}$ eşitliğini sağlıyorsa F sisteminde *tanımlanabilir*. Hesaplanabilir bir fonksiyon için yazılmış bir programın her girdide durduğu $\mathsf{PA}_2$ içinde ispatlanabiliyorsa, bu fonksiyon $\mathsf{PA}_2$ içinde ispatlanabilir biçimde tamdır.

::: theorem thm:girsn-representable (Girard) {lean="none: the statement needs provable totality in second-order arithmetic, which is not defined in Lean"}
Bir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu, ancak ve ancak hesaplanabilir ve $\mathsf{PA}_2$ içinde ispatlanabilir biçimde tam ise F sisteminde tanımlanabilirdir.
:::

Teorem ispatsız olarak verilmiştir [@girard1972; @girard1989]. Bir yön, F sisteminin terimlerinin $\mathrm{Nat}$ tipindeki normalleşmesini $\mathsf{PA}_2$ içinde biçimselleştirir. @sec:girsn-consistency kısmında söylendiği gibi bu, her terim için ayrı ayrı çalışır. Öbür yön, $\mathsf{PA}_2$'nin F sistemindeki, @thm:girsn-unprovable teoreminin arkasında duran yorumudur. Bu sınıf büyüktür. Peano aritmetiğinin tam olduğunu ispatladığı her fonksiyonu ve daha fazlasını içerir, çünkü T sisteminin bütün terimlerinin normalleşmesi üzerinde köşegenleştiren bir fonksiyon $\mathsf{PA}_2$ içinde ispatlanabilir biçimde tamdır ama $\mathsf{PA}$ içinde değildir.

## Ackermann-Péter fonksiyonu

Sayıları tek bir tipte kullanan basit tipli hesap, yalnızca genişletilmiş polinomları tanımlar (@thm:stlc-schwichtenberg). F sistemi her tipte yineleme yapar ve $\mathrm{Nat} \to \mathrm{Nat}$ tipindeki bir yineleme ilkel özyinelemenin ötesine geçer. Şunları alalım:
$$ \mathrm{ack} = \lambda m{:}\mathrm{Nat}.\,m\,[\mathrm{Nat} \to \mathrm{Nat}]\,G\,\mathrm{succ}, \qquad G = \lambda f{:}\mathrm{Nat} \to \mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\,n\,[\mathrm{Nat}]\,f\,(f\,\overline{1}). $$

::: proposition prop:girsn-ackermann (F sisteminde Ackermann-Péter) {lean="none: only the typing and the equations are in reach; the bound on the number of reduction steps needs a cost model of reduction in System F"}
1. $\mathrm{ack}$ terimi $\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$ tipindedir ve @def:prec-ackermann içindeki Ackermann-Péter fonksiyonu $A$ için $\mathrm{ack}\,\overline{m}\,\overline{n} =_\beta \overline{A(m, n)}$ olur.
2. $\mathrm{ack}\,\overline{m}\,\overline{m}$ teriminin silinmiş hâlinin normal biçimine giden herhangi bir indirgemenin adım sayısı, $m$'nin hiçbir ilkel özyinelemeli fonksiyonuyla sınırlanamaz. Aynısı terimin kendisi için de geçerlidir, çünkü onun indirgemeleri en az silinmiş hâlleri kadar adım içerir.
:::

::: proof
1. Tip kurallardan çıkar: $f : \mathrm{Nat} \to \mathrm{Nat}$ iken $n\,[\mathrm{Nat}]\,f\,(f\,\overline{1})$ terimi $\mathrm{Nat}$ tipindedir, dolayısıyla $G : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$ olur. Her $k$ için $h\,\overline{k} =_\beta \overline{g(k)}$ ise $h$ terimi bir $g : \mathbb{N} \to \mathbb{N}$ fonksiyonunu temsil eder diyelim. $\mathrm{ack}\,\overline{m} =_\beta G^m\,\mathrm{succ}$ olur, burada $G$'nin $m$ kopyası vardır. $G^m\,\mathrm{succ}$ teriminin $A(m, \cdot)$ fonksiyonunu temsil ettiğini $m$ üzerinde tümevarımla gösteririz. $m = 0$ için $\mathrm{succ}$, $n \mapsto n + 1$ fonksiyonunu temsil eder (@prop:sysf-numerals). $h$, $g = A(m, \cdot)$ fonksiyonunu temsil etsin. O zaman $G\,h\,\overline{n} =_\beta \overline{n}\,[\mathrm{Nat}]\,h\,(h\,\overline{1}) =_\beta h^{n+1}\,\overline{1} =_\beta \overline{g^{n+1}(1)}$ olur. $n$ üzerinde tümevarımla $A(m + 1, n) = g^{n+1}(1)$ olur: $n = 0$ için iki taraf da $A(m, 1)$ değerindedir ve $A(m + 1, n + 1) = g(A(m + 1, n)) = g(g^{n+1}(1))$ olur. Böylece $G\,h$, $A(m + 1, \cdot)$ fonksiyonunu temsil eder.
2. Bir terimin boyutu, değişkenlerinin, soyutlamalarının ve uygulamalarının sayısıdır. Boyutu $s$ olan bir terimin içindeki $(\lambda x.P)\,Q \to_\beta P[x := Q]$ adımı, boyutu en çok $s^2$ olan bir terim verir. Nedeni şudur: $P$ içindeki $x$ kopyalarının sayısı en çok $P$'nin boyutu kadardır ve her kopya, boyutu $Q$'nun boyutu olan bir terimle değiştirilir. Böylece boyutu $s_0$ olan bir terimden $k$ adım, boyutu en çok $s_0^{2^k}$ olan bir terim verir. Silinmiş $\mathrm{ack}\,\overline{m}\,\overline{m}$ teriminin boyutu, bir $c$ sabiti için $s_0 \le c\,(m + 1)$ olur ve normal biçimi, $A(m, m)$ sayısının, boyutu $A(m, m)$'den büyük olan sayı terimidir. Adım sayısı, ilkel özyinelemeli bir $p$ için en çok $p(m)$ olsaydı, sağ tarafı ilkel özyinelemeli bir $q(m)$ olmak üzere $A(m, m) < (c\,(m + 1))^{2^{p(m)}}$ olurdu. @thm:prec-ackermann-dominates gereğince $q(m) < A(m_0, m)$ eşitsizliğini bütün $m$ değerleri için birden sağlayan bir $m_0$ vardır ve @prop:prec-ackermann-monotone gereğince $m \ge m_0$ için $A(m_0, m) \le A(m, m)$ olur. Böylece $m \ge m_0$ için $A(m, m) < A(m, m)$ çıkar, bu yanlıştır.
:::

Program, $\mathrm{ack}$ terimini @sec:sysf-encodings kısmındaki denetleyicinin sözdiziminde yazar:

```go file=examples/F7/girsn/ack.go region=girsn-ack
// Ack is the Ackermann function in System F. The step from row m to row
// m + 1 takes f to the function n ↦ f^(n+1)(1), by an iteration at Nat.
const Ack = "λm:Nat.m [Nat → Nat] (λf:Nat → Nat.λn:Nat.n [Nat] f (f 1)) succ"
```

`ExampleAckF` tipini denetler ve `AckF`, silinmiş $\mathrm{ack}\,\overline{m}\,\overline{n}$ terimini normal sırayla normalleştirir. Değerler @def:prec-ackermann içindeki özyinelemeyle uyuşur ve adım sayıları değerlerle birlikte büyür:

```text
ack : Nat → Nat → Nat
A(m,n)/steps      n=0      n=1      n=2      n=3
m=0               1/6      2/6      3/6      4/6
m=1              2/10     3/13     4/16     5/19
m=2              3/17     5/33     7/55     9/83
m=3              5/37   13/191   29/881  61/3795
```

Aynı yineleme daha yüksek bir tipte Gödel'in T sisteminde de yapılabilir, bu yüzden Ackermann-Péter fonksiyonu F sistemini T sisteminden ayırmaz. Onları ayıran şey @thm:girsn-representable teoremidir: T sistemi Peano aritmetiğinin tam olduğunu ispatladığı fonksiyonları, F sistemi ise $\mathsf{PA}_2$'nin tam olduğunu ispatladığı fonksiyonları tanımlar.
