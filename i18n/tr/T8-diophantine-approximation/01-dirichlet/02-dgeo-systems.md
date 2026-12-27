---
title: Doğrusal form sistemleri
source: content/T8-diophantine-approximation/01-dirichlet/02-dgeo-systems.md
source_hash: "025f54d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok sayı için bir payda bulmak bir problemdir. Birçok tam sayıda bir doğrusal formun küçük bir değerini bulmak başka bir problemdir. Her ikisi de bir matris üzerine olan aynı teoremin durumlarıdır.

## Teorem

::: theorem thm:dgeo-dirichlet (Bir sistem için Dirichlet teoremi) {lean="none: Mathlib has Dirichlet's theorem only for one number"}
$A$, $n$ satırlı ve $m$ sütunlu bir gerçek matris, $Q \geq 1$ de bir gerçek sayı olsun. Öyle $q \in \mathbb{Z}^m$, $q \neq 0$ ve $p \in \mathbb{Z}^n$ vardır ki
$$ |q|_\infty \leq Q, \qquad |Aq - p|_\infty < Q^{-m/n} . $$ {#eq:dgeo-dirichlet}
:::

::: proof
$m + n$ tane $q_j$ ve $(Aq)_i - p_i$ doğrusal formunu, $m + n$ tane $q_j$ ve $p_i$ değişkeninde alalım. Matrisleri üçgenseldir ve köşegen elemanları $\pm1$'dir, bu yüzden determinantı $\pm1$'dir. İlk $m$ formun her biri için $Q$ sınırını, son $n$ formun her biri için $Q^{-m/n}$ sınırını alalım. Sınırların çarpımı $1$'dir. Minkowski'nin [[linear-forms-theorem|doğrusal formlar üzerine teoremi]] (T2, @prop:geon-linear-forms) gereğince, hepsi birden $0$ olmayan ve bütün sınırları sağlayan $q_j$ ve $p_i$ tam sayıları vardır. Yalnızca ilk formun eşitsizliği kesin değildir. $q = 0$ ise bütün $i$'ler için $|p_i| < Q^{-m/n} \leq 1$ olur. Buradan $p = 0$ çıkar, bu bir çelişkidir.
:::

Yalnızca ikinci eşitsizlik kesindir. İkisi birden kesin olamaz: $m = n = 1$, bir $Q \geq 2$ tam sayısı ve $A = \frac1Q$ için, $1 \leq q < Q$ koşulunu sağlayan her $q$'da $\lVert \frac qQ \rVert \geq \frac1Q$ olur. $Q$ sayısının tam sayı olması gerekmez. İlk sınır $|q|_\infty \leq \lfloor Q \rfloor$ der, ama ikinci sınırda $Q$'nun kendisi vardır ve bu daha iyidir. @fig:dgeo-box, teoremi $\sqrt2$ ve $Q = 6$ için gösterir.

::: figure fig:dgeo-box {fig=t8-dgeo-box width=0.95}
$q$ ve $p$ tam sayı olmak üzere $(q, q\sqrt2 - p)$ noktaları, eş hacmi $1$ olan bir kafestir. $|x| \leq 6$, $|y| \leq \frac16$ kutusunun alanı $4 = 2^2$'dir. Kutu $\pm(5, 0.071\ldots)$ kafes noktalarını içerir.
:::

::: corollary cor:dgeo-infinitely-many (Sonsuz çoklukta yaklaşım) {lean="none: Mathlib has no such theorem for systems"}
Her gerçek $n \times m$ matrisi $A$ için, $\mathbb{Z}^m \times \mathbb{Z}^n$ içinde $q \neq 0$ koşulunu ve şu eşitsizliği sağlayan sonsuz çoklukta $(q, p)$ ikilisi vardır:
$$ |Aq - p|_\infty < |q|_\infty^{-m/n} . $$ {#eq:dgeo-infinitely-many}
:::

::: proof
@thm:dgeo-dirichlet içindeki gibi bir ikili @eq:dgeo-infinitely-many eşitsizliğini sağlar, çünkü $Q^{-m/n} \leq |q|_\infty^{-m/n}$. $q \neq 0$ olan en az bir ikili için $Aq = p$ ise, $k \geq 1$ olan bütün $(kq, kp)$ ikilileri de onu sağlar. Aksi hâlde sonlu sayıda ikilinin en küçük bir $\varepsilon > 0$ hatası vardır. Teorem, $Q^{-m/n} < \varepsilon$ koşulunu sağlayan bir $Q$ için yeni bir ikili verir.
:::

## İki uç durum

$\alpha = (\alpha_1, \dots, \alpha_n) \in \mathbb{R}^n$ olsun.

- $A$, $\alpha$ sütunu olsun. $n$ sayı için bir $q \leq Q$ paydası elde ederiz ve bütün $\lVert q\alpha_i \rVert$ hataları $Q^{-1/n}$'nin altındadır.
- $A$, $\alpha$ satırı olsun. $|a|_\infty \leq Q$ ve $\lVert a \cdot \alpha \rVert < Q^{-n}$ koşullarını sağlayan bir $a \in \mathbb{Z}^n$, $a \neq 0$ elde ederiz.

::: example ex:dgeo-forms (Bir formun küçük değerleri)
$\alpha = (\sqrt2, \sqrt3)$ olsun. $a = (5, 4)$ için $5\sqrt2 + 4\sqrt3 - 14 = -0.000728\ldots$ elde ederiz, oysa $Q = 5$ ile teorem yalnızca $\frac1{25}$'in altında bir hata vadeder. $a = (58, 71)$ için $58\sqrt2 + 71\sqrt3 - 205 = -0.00000604\ldots$ elde ederiz. $58$ ve $71$ sayıları @ex:dgeo-41 içindeki paylardır ve $58^2 + 71^2 = 5 \cdot 41^2$. Böylece $\varepsilon_1 = 58 - 41\sqrt2$ ve $\varepsilon_2 = 71 - 41\sqrt3$ hatalarıyla değer $-\frac1{82}(\varepsilon_1^2 + \varepsilon_2^2)$ olur.
:::

## Üsler

::: definition def:dgeo-exponents (Yaklaşım üsleri) {lean="none: Mathlib has no exponents for a point of n-space"}
$\alpha \in \mathbb{R}^n$ olsun.

1. $\omega(\alpha)$, sonsuz çoklukta $a \in \mathbb{Z}^n$, $a \neq 0$ için $\lVert a \cdot \alpha \rVert \leq |a|_\infty^{-w}$ olmasını sağlayan bütün $w > 0$ sayılarının en küçük üst sınırıdır.
2. $\lambda(\alpha)$, sonsuz çoklukta $q \geq 1$ tam sayısı için $\max_i\lVert q\alpha_i \rVert \leq q^{-l}$ olmasını sağlayan bütün $l > 0$ sayılarının en küçük üst sınırıdır.

Her iki sayı da $(0, \infty]$ içindedir.
:::

Sabit bir çarpan üsleri değiştirmez, çünkü $l' < l$ ve bütün büyük $q$'lar için $Cq^{-l} \leq q^{-l'}$ olur.

::: proposition prop:dgeo-exponents (Üsler üzerine ilk bilgiler) {lean="none: Mathlib has no exponents for a point of n-space"}
$\alpha \in \mathbb{R}^n$ olsun.

1. $\omega(\alpha) \geq n$ ve $\lambda(\alpha) \geq \frac1n$.
2. $1, \alpha_1, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımlı ise $\omega(\alpha) = \infty$ olur.
3. Bütün $\alpha_i$'ler rasyonel ise $\lambda(\alpha) = \infty$ da olur.
4. $n = 1$ için $\omega(\alpha) = \lambda(\alpha)$ olur.
:::

::: proof
1. Bu, $\alpha$ satırı ve $\alpha$ sütunu için @cor:dgeo-infinitely-many ile verilen sonuçtur. Sonsuz çoklukta farklı $q$ ortaya çıkar, çünkü her $q$ için hatası en çok $1$ olan sonlu sayıda $p$ vardır.
2. Hepsi birden $0$ olmayan ve $a \cdot \alpha = r$ eşitliğini sağlayan $a_1, \dots, a_n, r$ tam sayıları vardır. $a = 0$ ise $r = 0$ olur, bu ise dışlanmıştır. Demek ki bütün $k \geq 1$ için $\lVert ka \cdot \alpha \rVert = 0$ olur.
3. $d \geq 1$ bir ortak payda olsun. O zaman bütün $k \geq 1$ ve bütün $i$'ler için $\lVert kd\alpha_i \rVert = 0$ olur.
4. $n = 1$ için iki koşul aynıdır, çünkü $\lVert -x \rVert = \lVert x \rVert$.
:::

Örneğin $\lambda(\sqrt2) = 1$. $q\sqrt2$ yakınındaki bir $p \geq 1$ tam sayısı için $|q\sqrt2 - p| = \frac{|2q^2 - p^2|}{q\sqrt2 + p} \geq \frac1{4q}$ olur, çünkü $2q^2 - p^2$, $0$ olmayan bir tam sayıdır.

::: check chk:dgeo-systems
1. @thm:dgeo-dirichlet ile verilen teoremi $2$ satırlı ve $3$ sütunlu bir matris ve $Q = 8$ için yazın.
2. $\alpha = (\sqrt2, 3\sqrt2)$ için $\omega(\alpha)$ değerini bulun.
3. $\lVert q\sqrt2 \rVert < \frac1{20}$ koşulunu sağlayan en küçük $q \geq 1$ sayısını bulun. Teorem $q$ için hangi sınırı verir?
:::
