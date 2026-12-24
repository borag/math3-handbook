---
title: Simetri
source: content/F9-forcing/04-forcing-posets/08-fpos-homogeneous.md
source_hash: "6a9afed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{Fn}(\omega, 2)$ içinde 0 ve 1 değerleri aynı rolü oynar. Bu kısım, bağdaşmayan koşulları karşılaştırmak için böyle simetrileri kullanır.

## Bir değiş tokuş

$p = \{(0, 1), (2, 0)\}$ ve $q = \{(0, 0), (2, 0), (3, 1)\}$ olsun. Bunlar 0 yeri yüzünden bağdaşmaz. Şimdi bütün koşullarda, 0 yerindeki 0 ve 1 değerlerini birbiriyle değiştirin. $p$ koşulu $i(p) = \{(0, 0), (2, 0)\}$ olur ve bu, $q$ ile bağdaşır. @fig:fpos-swap daha küçük bir durumu gösterir.

::: figure fig:fpos-swap {fig=f9-fpos-swap width=0.95}
0 yerinde 0 ile 1'in değiş tokuşu, $\operatorname{Fn}(2, 2)$ kümesinden kendisine bir dönüşüm olarak. $p = 1{\cdot}$ ve $q = 01$ koşulları bağdaşmaz. $i(p) = 0{\cdot}$ görüntüsü $q$ ile bağdaşır. Oklar koşulların nasıl hareket ettiğini gösterir. Bir okun başında ya da sonunda olmayanlar yerinde kalır.
:::

::: definition def:fpos-homogeneous (Zayıf homojen kısmi sıralı küme)
Bir $\mathbb{P}$ zorlama kısmi sıralı kümesinin bir *otomorfizması*, $i(\mathbb{1}) = \mathbb{1}$ koşulunu ve bütün $p, q \in \mathbb{P}$ için $p \le q \iff i(p) \le i(q)$ koşulunu sağlayan birebir örten bir $i: \mathbb{P} \to \mathbb{P}$ fonksiyonudur. Bütün $p, q \in \mathbb{P}$ için, $\mathbb{P}$'nin $i(p)$ ile $q$ bağdaşacak şekilde bir $i$ otomorfizması varsa, $\mathbb{P}$ zorlama kısmi sıralı kümesine **zayıf homojen kısmi sıralı küme** (weakly homogeneous poset) denir.
:::

“Zayıf” sözcüğü, $i(p) = q$ olmasını istemediğimiz için oradadır. Bu, fazla şey istemek olurdu: hiçbir otomorfizma $\mathbb{1}$'i başka bir koşula göndermez.

::: proposition prop:fpos-cohen-homogeneous (Kısmi fonksiyonlar homojendir)
$I$ ve $J \ne \emptyset$ kümeler, $\kappa$ da sonsuz bir kardinal olsun. O zaman $\operatorname{Fn}(I, J, \kappa)$ zayıf homojendir. $I$, $J$ ve $\kappa$, $M$'nin elemanlarıysa ve $\kappa$, $M$'de sonsuz bir kardinalse, $\operatorname{Fn}(I, J, \kappa)^M$ için otomorfizmalar $M$'de bulunabilir.
:::

::: proof
$p$ ve $q$ koşullar olsun. $x \in \operatorname{dom}(p) \cap \operatorname{dom}(q)$ için $\pi_x: J \to J$, $p(x)$ ile $q(x)$'i birbiriyle değiştiren ve diğer bütün değerleri yerinde bırakan dönüşüm olsun. Diğer $x \in I$ için $\pi_x$ özdeşlik olsun. Bir $r$ koşulu için $i(r)$, tanım kümesi aynı olan ve $i(r)(x) = \pi_x(r(x))$ eşitliğini sağlayan fonksiyon olsun. O zaman $i(r)$ bir koşuldur, çünkü $r$ ile aynı sayıda elemanı vardır. $i$ dönüşümü $\supseteq$ bağıntısını ve $\emptyset$ kümesini korur ve $i(i(r)) = r$ olur, çünkü $\pi_x \circ \pi_x$ özdeşliktir. Demek ki $i$ bir otomorfizmadır. $p$ ile $q$'nun her ortak $x$ yerinde $i(p)(x) = \pi_x(p(x)) = q(x)$ olur. Demek ki $i(p)$ ile $q$ bağdaşır.

Birinci iddia ZFC'nin bir teoremidir, bu yüzden $M$'de doğrudur. Bu da ikinci iddiadır. $i$'nin formülü yalnızca $p$, $q$, $I$ ve $J$'yi kullanır.
:::

## Simetrinin verdiği

::: proposition prop:fpos-invariant (Değişmez koşul kümeleri)
$\mathbb{P}$ zayıf homojen olsun ve $U \subseteq \mathbb{P}$, $\mathbb{P}$'nin her $i$ otomorfizması için $i[U] = U$ eşitliğini sağlayan, boş olmayan bir açık küme olsun. O zaman $U$ yoğundur.
:::

::: proof
Bir $p \in U$ alın ve $q \in \mathbb{P}$ olsun. Öyle bir $i$ otomorfizması vardır ki $i(p)$ ile $q$'nun ortak bir $r$ genişlemesi vardır. Şimdi $i(p) \in U$ olur ve $U$ açıktır, bu yüzden $r \in U$ ve $r \le q$ olur.
:::

$\sigma$, jenerik nesne hakkında, hiçbir özel koşulun adını anmayan bir önerme olsun ve $U$, $\sigma$'yı garanti eden koşulların kümesi olsun. Otomorfizmalar $U$'yu değiştirmez. Demek ki bir koşul $\sigma$'yı garanti ediyorsa $U$ yoğundur, her jenerik filtre $U$ ile kesişir ve $\sigma$ *bütün* jenerik filtreler için geçerlidir. Bölüm 5 “garanti etmek” sözünü kesinleştirir, Bölüm 6 da bu akıl yürütmeyi kullanır.

Bir $i \in M$ otomorfizması, $\mathbb{P}$'den $\mathbb{P}$'ye bir yoğun gömmedir. Demek ki $G$, $M$ üzerinde jenerikse $i[G]$ de $M$ üzerinde jeneriktir (@lem:fpos-dense-embedding). Örneğin $s: \omega \to 2$, $M$'nin elemanı olsun ve $s(k) = 1$ olan her $k$ yerinde 0 ile 1'i birbiriyle değiştirin. $g$ bir jenerik filtrenin fonksiyonuysa, $g'(k) = g(k) + s(k) \bmod 2$ ile verilen $g'$ de öyledir. Özel olarak, jenerik bir gerçek sayının sonlu sayıda değerini değiştirebilirsiniz ve sayı jenerik kalır.

::: example ex:fpos-not-homogeneous (İki farklı yanı olan bir kısmi sıralı küme)
$\mathbb{P} = \{\mathbb{1}, a, b, a_1, a_2\}$ olsun; burada $a_1, a_2 < a$ olur, ayrıca $a \perp b$ ve $a_1 \perp a_2$ geçerlidir. Bir otomorfizma $a$'yı $a$'ya göndermek zorundadır, çünkü yalnızca $a$ ve $\mathbb{1}$ koşullarının bağdaşmayan iki genişlemesi vardır. Demek ki her $i$ otomorfizması için $i(a) = a$, $b$ ile bağdaşmaz ve $\mathbb{P}$ zayıf homojen değildir. $\{a, a_1, a_2\}$ kümesi açık ve değişmezdir ama yoğun değildir. Bazı jenerik filtreler $a$'yı içerir, bir tanesi de $b$'yi içerir.
:::

::: pitfall
Zayıf homojenlik, bütün jenerik filtrelerin eşit olduğunu ya da $g(0)$'ın hepsi için aynı değeri aldığını söylemez. “$g(0) = 1$” önermesi özel 0 yerini ve 1 değerini anar. Bir otomorfizma onu değiştirebilir.
:::

::: check chk:fpos-homogeneous
1. $p = \{(0, 1), (1, 1), (4, 0)\}$ ve $q = \{(1, 0), (4, 0), (5, 1)\}$ olsun. İspattaki otomorfizmayı betimleyin ve $i(p)$ ile $i(q)$'yu verin.
2. $a \perp b$ olmak üzere $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesi zayıf homojen midir?
3. Şu kümelerden hangileri $\operatorname{Fn}(\omega, 2)$'nin bütün otomorfizmaları altında değişmezdir: $\{p : |p| \ge 3\}$, $\{p : 0 \in \operatorname{dom}(p)\}$?
:::
