---
title: Gruplar ve mertebeleri
source: content/A15-finite-group-theory/09-classical-groups/04-liet-orders.md
source_hash: "8110210f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İzometrik uzayların izometri grupları izomorftur. Demek ki formların sınıflandırılması gruplara ad vermemizi sağlar.

::: definition def:liet-groups (Sonlu klasik gruplar) {lean="none: Mathlib has Matrix.symplecticGroup, Matrix.unitaryGroup and QuadraticMap.IsometryEquiv, and the ties are not made yet"}
$n, m \ge 1$ olsun, $q$ bir asalın kuvveti olsun ve $\varepsilon$, $+$ ve $-$ işaretlerinden biri olsun.

1. $\mathbb{F}_q^{2m}$ üzerindeki dejenere olmayan bir alterne formun izometrilerinin grubu olan $\mathrm{Sp}_{2m}(q)$'ya **sonlu simplektik grup** (finite symplectic group) denir. $\{1, -1\}$'e göre bölüm grubu $\mathrm{PSp}_{2m}(q)$'dur.
2. $\mathbb{F}_{q^2}^n$ üzerindeki dejenere olmayan bir Hermitsel formun izometrilerinin grubu olan $\mathrm{GU}_n(q)$'ya **sonlu üniter grup** (finite unitary group) denir. Determinantı 1 olan elemanların alt grubu $\mathrm{SU}_n(q)$'dur ve $\mathrm{PSU}_n(q)$, bunun kendi skaler matrislerinin grubuna göre bölüm grubudur.
3. $\mathbb{F}_q^{2m}$ üzerindeki, tipi $\varepsilon$ olan bir kuadratik formun izometrilerinin grubu olan $\mathrm{O}_{2m}^\varepsilon(q)$'ya **sonlu ortogonal grup** (finite orthogonal group) denir. Boyutun tek sayı olması durumunda $\mathrm{O}_{2m+1}(q)$, $\mathbb{F}_q^{2m+1}$ üzerindeki dejenere olmayan bir kuadratik forma karşılık gelir.

Bu gruplara, $\mathrm{GL}_n(q)$ gruplarına ve bunlardan komütatör alt grupları olarak ve skalerlere göre bölüm grupları olarak elde ettiğimiz gruplara **sonlu klasik grup**lar (finite classical groups) denir.
:::

Boyut tek sayı ise ve $q$ tek sayı ise iki form birbirinin katıdır, bu yüzden izometrileri aynıdır. Üniter gruplar $\mathbb{F}_{q^2}$ üzerindeki matrislerden oluşur, bu yüzden bazı kitaplar $\mathrm{U}_n(q^2)$ yazar.

Mertebeyi bulmak için @ex:liet-order-720 içindeki saymayı izleriz. Hiperbolik ikililerin sayısı gerekir.

::: lemma lem:liet-isotropic-count (İzotrop vektörler) {lean="none: not in Mathlib"}
$V$, dejenere olmayan bir formu olan $n$ boyutlu bir uzay olsun. İzotrop vektörlerin $I$ sayısı ve verilen izotrop bir $e$ ile $(e, f)$ hiperbolik ikilisini oluşturan $f$ vektörlerinin $J$ sayısı şöyledir.

| form | $I$ | $J$ |
| --- | --- | --- |
| alterne, $n = 2m$ | $q^{2m} - 1$ | $q^{2m-1}$ |
| Hermitsel | $(q^n - (-1)^n)(q^{n-1} - (-1)^{n-1})$ | $q^{2n-3}$ |
| kuadratik, $n = 2m$, tip $\varepsilon$ | $(q^m - \varepsilon)(q^{m-1} + \varepsilon)$ | $q^{2m-2}$ |
| kuadratik, $n = 2m + 1$ | $q^{2m} - 1$ | $q^{2m-1}$ |

Formüllerde $\varepsilon$, $1$ ya da $-1$ yerine geçer.
:::

::: proof
*$I$ sayısı.* Alterne form için sıfırdan farklı bütün vektörler sayılır. Kuadratik formlar için, $Z(V)$ @eq:liet-zeros içindeki sayı olmak üzere $I = Z(V) - 1$'dir ve $q^{2m-1} + \varepsilon q^m - \varepsilon q^{m-1} - 1$ tablodaki çarpımdır.

$V_n$, ortonormal bir $u_1, \dots, u_n$ tabanı olan $n$ boyutlu bir Hermitsel uzay olsun ve $Z_n$, sıfır vektörüyle birlikte, $B(v, v) = 0$ olan $v \in V_n$'lerin sayısı olsun. $w \in V_{n-1} = \langle u_1, \dots, u_{n-1} \rangle$ olmak üzere $v = w + au_n$ yazın. O zaman $B(v, v) = B(w, w) + a\bar a$'dır. $B(w, w) = 0$ ise yalnızca $a = 0$, 0 verir. Öbür $w$'lerin her biri için $a$'nın $q + 1$ değeri vardır. Demek ki $Z_n = Z_{n-1} + (q + 1)(q^{2n-2} - Z_{n-1}) = (q + 1)q^{2n-2} - qZ_{n-1}$ olur. $Z_1 = 1$ ile, tümevarımla $Z_n = q^{2n-1} + (-1)^n(q^n - q^{n-1})$ elde ederiz ve $I = Z_n - 1$ tablodaki çarpımdır.

*$J$ sayısı.* $A$, $B(e, w) = 1$ olan $w \in V$'lerin kümesi olsun. $q^{n-1}$ elemanı, Hermitsel durumda $q^{2(n-1)}$ elemanı vardır. $a$ cismi taramak üzere $\{w + ae\}$ kümelerinin birleşimidir. Alterne durumda $A$'nın bütün elemanları izotroptur. Kuadratik durumda $Q(w + ae) = Q(w) + a$'dır, bu yüzden $q^{n-2}$ kümenin her birinde tam olarak bir izotrop vektör vardır. Hermitsel durumda $B(w + ae, w + ae) = B(w, w) + a + \bar a$, $a$'nın $q$ değeri için 0'dır. $q^{2n-4}$ küme vardır ve $q^{2n-3}$ vektör elde ederiz.
:::

::: theorem thm:liet-orders (Klasik grupların mertebeleri) {lean="none: not in Mathlib"}
$m, n \ge 1$ için şunlar geçerlidir:
$$
\begin{aligned}
|\mathrm{Sp}_{2m}(q)| &= q^{m^2}\prod_{i=1}^{m}(q^{2i} - 1), \\
|\mathrm{GU}_n(q)| &= q^{n(n-1)/2}\prod_{i=1}^{n}(q^i - (-1)^i), \qquad |\mathrm{SU}_n(q)| = \frac{|\mathrm{GU}_n(q)|}{q + 1}, \\
|\mathrm{O}_{2m}^\varepsilon(q)| &= 2q^{m(m-1)}(q^m - \varepsilon)\prod_{i=1}^{m-1}(q^{2i} - 1), \\
|\mathrm{O}_{2m+1}(q)| &= \gcd(2, q - 1)\,q^{m^2}\prod_{i=1}^{m}(q^{2i} - 1) .
\end{aligned}
$$ {#eq:liet-orders}
Ayrıca $|\mathrm{PSp}_{2m}(q)| = |\mathrm{Sp}_{2m}(q)|/\gcd(2, q - 1)$ ve $|\mathrm{PSU}_n(q)| = |\mathrm{SU}_n(q)|/\gcd(n, q + 1)$'dir.
:::

::: proof
$G$, $V$'nin izometri grubu olsun ve bir hiperbolik ikili bulunduğunu varsayalım. @cor:liet-witt gereğince $G$, $IJ$ hiperbolik ikili üzerinde geçişlidir. $(e, f)$'nin sabitleyeni $V' = \{e, f\}^\perp$ uzayını korur. $V'$'ye kısıtlama, bu sabitleyenden $V'$'nün izometri grubu üzerine bir izomorfizmadır. Gerçekten, $V = \langle e, f \rangle \oplus V'$'dür ve $V'$'nün her izometrisi, $e$ ve $f$ üzerinde birim dönüşüm alınarak genişler. @lem:liet-hyperbolic ve @thm:liet-forms gereğince $V'$ üzerindeki form dejenere değildir, aynı tür ve tiptendir ve boyut $n - 2$'dir. Demek ki $G'$, $V'$'nün izometri grubu olmak üzere $|G| = I \cdot J \cdot |G'|$'dür. $V' = 0$ ise $|G'| = 1$'dir. @lem:liet-isotropic-count lemmasındaki çarpanları @fig:liet-orders içindeki gibi çarparız.

*Simplektik gruplar.* $2i$ boyutunun çarpanı $(q^{2i} - 1)q^{2i-1}$'dir ve $1 + 3 + \cdots + (2m - 1) = m^2$'dir.

*Üniter gruplar.* $i$ boyutunun çarpanı $(q^i - (-1)^i)(q^{i-1} - (-1)^{i-1}) \cdot q^{(i-1)+(i-2)}$'dir. Bu, @eq:liet-orders içinde $i$ ve $i - 1$'e ait iki çarpanın çarpımıdır. $n = 1$ için grup, $a\bar a = 1$ olan $a \in \mathbb{F}_{q^2}$'lerden oluşur. Formüldeki gibi $q + 1$ elemanı vardır. Herhangi bir $n$ için $M$, $g \in \mathrm{GU}_n(q)$'nun ortonormal bir tabandaki matrisi olsun. O zaman $\overline{M}^{\,T}M = 1$'dir, bu yüzden $a = \det M$, $a\bar a = 1$'i sağlar. Bütün bu $a$'lar ortaya çıkar, örneğin elemanları $a, 1, \dots, 1$ olan köşegen matris için. Demek ki $\mathrm{SU}_n(q)$'nun indeksi $q + 1$'dir.

*Boyutu $2m$ olan ortogonal gruplar.* $2i$ boyutunun çarpanı $(q^i - \varepsilon)(q^{i-1} + \varepsilon)q^{2i-2}$'dir. $\varepsilon = +$ için $i = 1, \dots, m$ üzerinde çarparız. $i < m$ olan $(q^i - 1)(q^i + 1)$ çarpanları $q^{2i} - 1$ verir ve 2 çarpanı $q^0 + 1$'dir. $\varepsilon = -$ için son uzay anizotrop düzlemdir ve bunu $N$ normuyla $\mathbb{F}_{q^2}$ olarak alırız. $N(a) = 1$ olan bir $a$ ile yapılan $q + 1$ çarpma izometridir. Bunlar normu 1 olan vektörler üzerinde geçişlidir. $g$, $g(1) = 1$ olan bir izometri olsun ve $z \in \mathbb{F}_{q^2}$ olsun. O zaman $g(z)$ ile $z$'nin normu aynıdır ve polar formun 1 ile verdiği değer olan $z + \bar z$ de aynıdır. Demek ki $g(z)$, $X^2 - (z + \bar z)X + z\bar z$'nin bir köküdür ve $g(z) \in \{z, \bar z\}$'dir. Bir $z \notin \mathbb{F}_q$'yu sabitleyin. $g$ doğrusal olduğundan birim dönüşüm ya da $z \mapsto \bar z$ dönüşümüdür. Demek ki mertebe $2(q + 1)$'dir. Bunun, $i = 2, \dots, m$ için olan çarpanlarla çarpımı teoremdeki sayıdır.

*Boyutu $2m + 1$ olan ortogonal gruplar.* $2i + 1$ boyutunun çarpanı $(q^{2i} - 1)q^{2i-1}$'dir. 1 boyutunda izometriler $a^2 = 1$ olan $a$ çarpanlarıdır ve bunlardan $\gcd(2, q - 1)$ tane vardır.

*Bölüm grupları.* $\lambda$ skaleri bir alterne formu ancak ve ancak $\lambda^2 = 1$ ise korur ve bunlar $\{1, -1\}$'deki skalerlerdir. $\lambda$ ancak ve ancak $\lambda^{q+1} = 1$ ve $\lambda^n = 1$ ise $\mathrm{SU}_n(q)$'dadır. $\mathbb{F}_{q^2}^\times$ devirli grubunda böyle $\gcd(n, q + 1)$ eleman vardır.
:::

::: figure fig:liet-orders {fig=a15-liet-orders width=0.92}
İspattaki seçimler. Üstte: $\mathrm{Sp}_4(3)$ için 4 boyutta $80 \cdot 27$ hiperbolik ikili, sonra 2 boyutta $8 \cdot 3$ ikili vardır. Altta: $\mathrm{O}_4^-(2)$ için $5 \cdot 4$ ikili vardır. Sonra geriye anizotrop bir düzlem kalır ve bunun 6 izometrisi vardır.
:::

::: example ex:liet-small-orders (Birkaç küçük mertebe)
Teorem şu sayıları verir.

- $|\mathrm{Sp}_4(2)| = 2^4 \cdot 3 \cdot 15 = 720$, Kısım 9.1'de saydığımız gibi.
- $|\mathrm{Sp}_4(3)| = 3^4 \cdot 8 \cdot 80 = 51\,840$ ve $|\mathrm{PSp}_4(3)| = 25\,920$.
- $|\mathrm{PSU}_3(3)| = |\mathrm{SU}_3(3)| = 3^3 \cdot 8 \cdot 28 = 6048$, çünkü $\gcd(3, 4) = 1$'dir.
- $|\mathrm{PSU}_4(2)| = |\mathrm{SU}_4(2)| = 2^6 \cdot 3 \cdot 9 \cdot 15 = 25\,920$.
- $|\mathrm{O}_4^-(2)| = 2 \cdot 2^2 \cdot 5 \cdot 3 = 120$ ve $|\mathrm{O}_4^+(2)| = 2 \cdot 2^2 \cdot 3 \cdot 3 = 72$.
- $|\mathrm{O}_6^+(2)| = 2 \cdot 2^6 \cdot 7 \cdot 3 \cdot 15 = 40\,320 = 8!$.

Kısım 9.7, $6!$ ve $8!$'i açıklar. $q$ çift sayı ise $\mathrm{O}_{2m+1}(q)$ ile $\mathrm{Sp}_{2m}(q)$'nun mertebeleri aynıdır. Nedenini @thm:liet-witt ispatındaki Adım 5 verir: $g \mapsto \tilde g$ iki grup arasında bir izomorfizmadır.
:::

Mertebeler formları da sayar. Sabit bir uzay üzerinde bir türden formların sayısı, $|\mathrm{GL}_n(q)|$'nun izometri grubunun mertebesine oranıdır. $\mathbb{F}_2^2$ üzerinde, @ex:liet-two-planes içindeki gibi, tipi $+$ olan $6/2 = 3$ ve tipi $-$ olan $6/6 = 1$ kuadratik form vardır.

::: check chk:liet-orders
1. $\mathbb{F}_4^3$ üzerindeki dejenere olmayan bir Hermitsel formun kaç izotrop noktası vardır? $\mathrm{PSU}_3(2)$'nin mertebesi nedir?
2. $\mathrm{O}_3(3)$'ün mertebesini hesaplayın ve $|\mathrm{PGL}_2(3)|$ ile karşılaştırın.
3. $\mathrm{O}_4^+(3)$ ve $\mathrm{O}_4^-(3)$'ün mertebelerini hesaplayın. $\mathbb{F}_3^4$ üzerinde her tipten kaç kuadratik form vardır?
:::
