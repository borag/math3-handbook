---
title: "Katlılığı yüksek sıfırlar"
source: content/D5-coding-theory/13-list-decoding/05-ldec-multiplicity.md
source_hash: "695dfddc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:ldec-sudan içinde, iki çarpanın buluştuğu yerde $Q$'nun sıfırı çift katlıdır. Guruswami ve Sudan, alınan bütün noktalarda çok katlı sıfırlar ister. O zaman her nokta daha çok doğrusal koşula mal olur, ama her uyuşma da $Q(x, f(x))$'in daha çok sıfırını verir. Önce iki değişkende çok katlı bir sıfırı tanımlıyoruz.

$F$ bir cisim ve $Q = \sum q_{ij} x^i y^j \in F[x, y]$ olsun. Binom teoremi şunu verir:
$$ Q(x + a, y + b) = \sum_{u, v} \Bigl( \sum_{i, j} \binom{i}{u} \binom{j}{v} q_{ij} a^{i-u} b^{j-v} \Bigr) x^u y^v , $$ {#eq:ldec-shift}
burada iç toplamda $i \ge u$ ve $j \ge v$ olan terimler vardır.

::: definition def:ldec-hasse (Hasse türevi)
$u, v \ge 0$ için $Q$'nun $(u, v)$'inci **Hasse türevi** (Hasse derivative) şudur:
$$ Q^{[u,v]}(x, y) = \sum_{i \ge u, \, j \ge v} \binom{i}{u} \binom{j}{v} q_{ij} x^{i-u} y^{j-v} . $$
Demek ki $Q^{[u,v]}(a, b)$, $Q(x + a, y + b)$'deki $x^u y^v$'nin katsayısıdır.
:::

::: lean def:ldec-hasse
:::

Tek değişkenli durumda $g^{[u]} = \sum_i \binom{i}{u} g_i x^{i-u}$, $g^{(u)}$ bildiğimiz $u$. türev olmak üzere, $u! \, g^{[u]} = g^{(u)}$ eşitliğini sağlar. $F$'de $u! = 0$ ise $g^{(u)}$ her zaman 0'dır, ama $g^{[u]}$'nun 0 olması gerekmez. $\mathbb{F}_2$ üzerinde $g = x^2$ bir örnektir. Formal türev (@def:sepn-formal-derivative) $2x = 0$'dır ve ikinci türev de 0'dır. Ama $g^{[2]} = 1$'dir ve bu, 0 kökünün katlılığının 2 olduğunu, daha büyük olmadığını gösterir.

::: definition def:ldec-multiplicity (Bir noktadaki katlılık)
$Q \ne 0$ olan bir $Q \in F[x, y]$ alın. $Q$'nun $(a, b) \in F^2$ noktasındaki katlılığı, $Q(x + a, y + b)$'deki $x^u y^v$ tek terimlilerinin $u + v$ toplam derecelerinin en küçüğüdür. Buna **bir noktadaki katlılık** (multiplicity at a point) denir.
:::

::: lean def:ldec-multiplicity
:::

Bir tek terimlinin bir polinomdaki katsayısı 0 değilse, bu tek terimli o polinomda bulunur deriz. Katlılık, ancak ve ancak $Q(a, b) = 0$ ise pozitiftir. Örneğin $xy$'nin katlılığı $(0, 0)$'da 2, $(1, 0)$'da 1 ve $(1, 1)$'de 0'dır. @fig:ldec-multiplicity içinde katlılığın 3 olması için koşulları görüyoruz.

::: figure fig:ldec-multiplicity {fig=d5-ldec-multiplicity width=0.55}
Bir noktada katlılığın en az 3 olması. Dolu noktalar olarak çizilen, $u + v \le 2$ olan altı $Q^{[u,v]}$ Hasse türevi orada sıfır olmalıdır. Ötekiler serbesttir.
:::

::: proposition prop:ldec-hasse-conditions (r katlılığı için koşullar) {lean="none: needs the Hasse derivatives of polynomials in two variables, which Mathlib does not have"}
$Q \ne 0$ ve $r \ge 1$ olsun. $Q$'nun $(a, b)$'deki katlılığı, $Q^{[u,v]}(a, b) \ne 0$ olan en küçük $u + v$'dir. Bu katlılık, ancak ve ancak $u + v < r$ olan bütün $u, v \ge 0$ için $Q^{[u,v]}(a, b) = 0$ ise en az $r$'dir. Bunlar $Q$'nun katsayıları üzerinde $r(r + 1)/2$ doğrusal koşuldur.
:::

::: proof
@eq:ldec-shift gereğince $Q(x + a, y + b)$'deki $x^u y^v$'nin katsayısı $Q^{[u,v]}(a, b)$'dir. Bu, ilk iki iddiayı verir. Sabit $a$ ve $b$ için bu sayı $q_{ij}$'lerin doğrusal bir fonksiyonudur. $0 \le m < r$ olan her $m$ için $u + v = m$ olan $m + 1$ ikili vardır ve $1 + 2 + \dots + r = r(r + 1)/2$'dir.
:::

::: proposition prop:ldec-composition (Bir eğri boyunca katlılık)
$Q \ne 0$'ın $(a, b)$'deki katlılığı en az $r$ olsun ve $f \in F[x]$, $f(a) = b$ olan bir polinom olsun. O zaman $(x - a)^r$, $Q(x, f(x))$'i böler.
:::

::: proof
$c_{uv} = Q^{[u,v]}(a, b)$ olsun. @eq:ldec-shift eşitliğinde $x$ yerine $x - a$, $y$ yerine $y - b$ koyun. Bu şunu verir:
$$ Q(x, y) = \sum_{u + v \ge r} c_{uv} (x - a)^u (y - b)^v . $$
$y = f(x)$ koyun. $f(a) = b$ olduğu için çarpan teoremi (@prop:pring-factor-theorem), bir $h \in F[x]$ için $f(x) - b = (x - a) h(x)$ verir. Demek ki $(u, v)$'nin terimi $c_{uv} h^v (x - a)^{u + v}$'dir ve $u + v \ge r$'dir.
:::

::: lean prop:ldec-composition
:::

Demek ki $Q(x, f(x)) \ne 0$ ise $a$, katlılığı en az $r$ olan bir köktür (@def:pgr-multiplicity). Sonraki teorem, @prop:ldec-divides önermesinin katlılıklar için biçimidir.

::: theorem thm:ldec-multiplicity (Çok sıfır bir çarpan verir)
$k \ge 2$ ve $r \ge 1$ olsun. $Q \in \mathbb{F}_q[x, y]$, $Q \ne 0$ polinomunun ağırlıklı derecesi en çok $D$, her $(\alpha_i, y_i)$ noktasındaki katlılığı da en az $r$ olsun. $\deg f < k$ ise ve $rt > D$ olmak üzere $t$ tane $i$ indisi için $f(\alpha_i) = y_i$ ise $y - f(x)$, $Q(x, y)$'yi böler.
:::

::: proof
$g(x) = Q(x, f(x))$ olsun. Derecesi en çok $D$'dir ya da $g$ 0'dır. @prop:ldec-composition gereğince $(x - \alpha_i)^r$, $t$ indisin her biri için $g$'yi böler. Noktalar birbirinden farklıdır, dolayısıyla bu $t$ kuvvetin herhangi ikisinin ortak çarpanı yoktur ve çarpımları $g$'yi böler. Çarpımın derecesi $rt > D$'dir. Demek ki $g = 0$'dır ve $y - f$, @prop:ldec-divides önermesinin ispatındaki gibi $Q$'yu böler.
:::

::: lean thm:ldec-multiplicity
:::

Ne kazanırız? $r = 1$ ile yaklaşık $\sqrt{2n(k - 1)}$ uyuşma gerekir. $r$ katlılığı $nr(r + 1)/2$ koşula mal olur. Demek ki $D$ yaklaşık $\sqrt{nr(r + 1)(k - 1)}$'dir ve $t > D/r$ uyuşma yeter. Bunların sayısı yaklaşık $\sqrt{(1 + 1/r) \, n(k - 1)}$'dir. Büyük $r$ için bu $\sqrt{n(k - 1)}$'e yakındır ve bir $\sqrt{2}$ çarpanı kazanırız.

::: check chk:ldec-multiplicity
1. $\mathbb{F}_5$ üzerinde $Q = y^2 - x^3$ olsun. $(0, 0)$'daki, $(1, 1)$'deki ve $(1, 2)$'deki katlılığını bulun.
2. $\mathbb{F}_3$ üzerinde $g = x^3$ için $g^{[1]}$, $g^{[2]}$ ve $g^{[3]}$'ü bulun. Bildiğimiz türevlerle karşılaştırın.
3. 32 noktanın her birinde 3 katlılığı kaç doğrusal koşul verir? Kısım 13.1'deki tablonun hangi satırında bu sayı vardır?
:::
