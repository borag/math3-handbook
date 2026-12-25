---
title: "Dereceler mertebeyi böler"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/03-bpq-degrees.md
source_hash: "b818191a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$'ün dereceleri $1, 1, 2, 3, 3$'tür ve her biri $24$'ü böler. $A_5$'in dereceleri $1, 3, 3, 4, 5$'tir ve her biri $60$'ı böler. Bu kısım bunun her zaman olduğunu ispatlar. İspat, ortogonallik bağıntısını $\chi(1)$'e böler ve bir cebirsel tam sayılar ailesi daha gerektirir: merkezî karakterlerin değerleri.

## Merkezî karakterler

$\chi \in \operatorname{Irr}(G)$ olsun ve $C$, sınıf toplamı $z_C$ olan bir sınıf olsun (@prop:chor-class-sums). @def:chor-central-character gereğince $z_C$, $\chi$'nin temsili üzerinde $\omega_\chi(z_C)$ skaleri olarak etki eder. Bu skaleri $\omega_\chi(C)$ ile gösteririz. $g \in C$ için
$$ \omega_\chi(C) = \frac{|C|\,\chi(g)}{\chi(1)} . $$

::: proposition prop:bpq-central-integral (Merkezî karakterlerin değerleri cebirsel tam sayılardır) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ olsun. $G$'nin her $C$ sınıfı için $\omega_\chi(C)$ bir cebirsel tam sayıdır.
:::

::: proof
$M$, bütün $E$ sınıfları için sonlu sayıdaki $\omega_\chi(E)$ sayılarının $\mathbb{Z}$ üzerinde gerdiği modül olsun. $1$'in sınıfının sınıf toplamı $1$'dir ve bu, birim dönüşüm olarak etki eder; dolayısıyla $1 = \omega_\chi(\{1\}) \in M$ olur. @prop:chor-class-sums gereğince $a_{CEF}$ tam sayılarıyla $z_Cz_E = \sum_F a_{CEF}z_F$ olur. $\omega_\chi$ dönüşümü bir cebir homomorfizmasıdır, dolayısıyla
$$ \omega_\chi(C)\,\omega_\chi(E) = \sum_F a_{CEF}\,\omega_\chi(F) \in M . $$
Demek ki $\omega_\chi(C)M \subseteq M$'dir ve @prop:bpq-module-criterion önermesinin 3. maddesi uygulanır.
:::

$S_4$ için bütün $\omega_\chi(C)$ değerleri tam sayıdır (@fig:bpq-central). Örneğin $\chi_2 = 2, 0, 2, -1, 0$, $(1\ 2\ 3)$'ün sınıfında $\omega_{\chi_2} = 8 \cdot (-1)/2 = -4$ verir. Bu değerler rasyonel olmak zorunda değildir. $A_5$ için, derecesi $3$ olan $\chi_3$ karakteri Bölüm 4'ün $K$ sınıfında $\omega_{\chi_3} = 12\varphi/3 = 2 + 2\sqrt 5$ verir ve bu, $x^2 - 4x - 16$'nın bir köküdür.

::: figure fig:bpq-central {fig=a8-bpq-central width=0.95}
Solda: $S_4$'ün tablosu; sütunların üstünde $1, 6, 3, 8, 6$ sınıf büyüklükleri vardır. Sağda: $\omega_\chi(C) = |C|\chi(g)/\chi(1)$ merkezî karakterleri. Sağdaki her eleman bir tam sayıdır ve sağdaki her satır $1$ ile başlar.
:::

## Teorem

::: theorem thm:bpq-degree-divides (Dereceler mertebeyi böler) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
Her $\chi \in \operatorname{Irr}(G)$ için $\chi(1)$ derecesi $|G|$'yi böler.
:::

::: proof
$C_1, \dots, C_r$ sınıflar, $g_k \in C_k$ olsun. $\langle \chi, \chi \rangle = 1$ olduğundan (@thm:chor-orthogonality)
$$ |G| = \sum_{g \in G}\chi(g)\overline{\chi(g)} = \sum_{k=1}^r |C_k|\,\chi(g_k)\overline{\chi(g_k)} . $$
$\chi(1)$'e bölün:
$$ \frac{|G|}{\chi(1)} = \sum_{k=1}^r \omega_\chi(C_k)\,\overline{\chi(g_k)} . $$
Her $\omega_\chi(C_k)$, @prop:bpq-central-integral gereğince bir cebirsel tam sayıdır. Her $\overline{\chi(g_k)} = \chi(g_k^{-1})$, @prop:bpq-character-values gereğince bir cebirsel tam sayıdır. Demek ki @thm:bpq-ring gereğince toplam bir cebirsel tam sayıdır. Toplam rasyoneldir, dolayısıyla @prop:bpq-rational gereğince bir tam sayıdır.
:::

Bölüm 4'ün @alg:ctab-check kontrolü, kurduğu her tablo için bu bölünebilmeyi test eder. Daha keskin bir sınır, $|G|$'nin yerine merkezin indeksini koyar.

::: corollary cor:bpq-center-degree (Dereceler merkezin indeksini böler) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
Her $\chi \in \operatorname{Irr}(G)$ için $\chi(1)$ derecesi $[G : Z(G)]$'yi böler.
:::

Bunu burada ispatsız ifade ediyoruz. İspatı, @thm:bpq-degree-divides teoremini $\chi$'nin tensör kuvvetlerine, $G \times \dots \times G$ gruplarının karakterleri olarak, uygular ve @exr:bpq-tate bunu ayrıntısıyla yapar [@serre1977, Kısım 6.5]. $D_4$ ve $Q_8$ için indeks $8/2 = 4$'tür ve $2$ derecesi onu böler. $\mathrm{GL}_2(\mathbb{F}_3)$ için merkez, indeksi $24$ olan $\{\pm I\}$'dır ve $1, 2, 3, 4$ dereceleri $24$'ü böler.

## Mertebesi $p^2$ ve $p^3$ olan gruplar

::: corollary cor:bpq-order-p2 (Mertebesi p kare ve p küp olan gruplar)
$p$ bir asal olsun.

1. Mertebesi $p^2$ olan bir grup değişmelidir.
2. Mertebesi $p^3$ olan ve değişmeli olmayan bir grubun $p^2$ doğrusal karakteri ve derecesi $p$ olan $p - 1$ indirgenemez karakteri vardır.
:::

::: proof
$n \le 3$ olmak üzere $|G| = p^n$ olsun. @thm:bpq-degree-divides gereğince her derece $p^n$'yi böler, @cor:chor-sum-squares gereğince de $\chi(1)^2 \le |G|$'dir. @prop:rgal-linear-abelianization ve @thm:rgal-abelian-degree-one gereğince doğrusal karakterlerin $\ell$ sayısı $[G : G']$'dür ve bu, $p$'nin bir kuvvetidir.

1. $n = 2$ için her derece $1$ ya da $p$'dir. Derecesi $p$ olan bir karakter ile aşikâr karakter, @cor:chor-sum-squares sonucunda $1 + p^2 > |G|$ verirdi. Demek ki bütün dereceler $1$'dir, $\ell = |G|$ ve $G' = 1$ olur.
2. $n = 3$ için, $p^4 > p^3$ olduğundan, her derece $1$ ya da $p$'dir. Derecesi $p$ olan $k$ karakter bulunsun; o zaman $p^3 = \ell + kp^2$ olur. $G$ değişmeli olmadığından $G' \ne 1$ ve $\ell < p^3$'tür. Demek ki $k \ge 1$'dir ve $\ell = p^3 - kp^2$, $p^2$'nin $p^3$'ten küçük bir katıdır. Buradan $\ell = p^2$ ve $k = p - 1$ olur.
:::

::: lean cor:bpq-order-p2
:::

A3 1. maddeyi merkezle ispatladı (A3, @cor:act-order-p-squared). $p = 2$ için 2. madde, $D_4$'ün ve $Q_8$'in $1, 1, 1, 1, 2$ derecelerini verir.

$p = 3$ için 2. madde $9$ doğrusal karakter ve derecesi $3$ olan $2$ karakter verir ve $9 + 2 \cdot 9 = 27$'dir. Bir örnek, $\mathbb{F}_3$ üzerinde köşegeninde $1$ bulunan üst üçgensel $3 \times 3$ matrislerin grubudur. Merkezi, $I$'dan yalnızca köşe elemanında farklı olan matrislerden oluşur; dolayısıyla mertebesi $3$, indeksi $9$'dur. $3$ derecesi, @cor:bpq-center-degree sonucunun gerektirdiği gibi $9$'u böler. $\chi$'nin derecesi $3$ olsun. @cor:rgal-center-scalar gereğince merkezdeki her $z$ bir skaler olarak etki eder, dolayısıyla $|\chi(z)|^2 = 9$'dur. Merkezin üç elemanı, $|G|\langle \chi, \chi \rangle = \sum_g |\chi(g)|^2$ toplamında $3 \cdot 9 = 27 = |G|$ verir. Demek ki $\chi$ merkezin dışında $0$'dır.

Derece testi, kareler toplamının izin verdiği bazı derece listelerini dışlar. Mertebesi $20$ olan bir grup için $1, 1, 3, 3$ listesinin kareler toplamı $20$'dir, ama $3 \nmid 20$'dir. Demek ki mertebesi $20$ olan hiçbir grubun dereceleri bunlar değildir. $1, 1, 1, 1, 4$ listesi iki testi de geçer ve Kısım 7.6'nın $F_{20}$ grubunun dereceleri bunlardır.

::: check chk:bpq-degrees
1. $A_5$'in $\chi_4 = 4, 0, 1, -1, -1$ karakteri için, büyüklükleri $1, 15, 20, 12, 12$ olan beş sınıfında $\omega_\chi(C)$'yi hesaplayın.
2. Mertebesi $12$ olan bir grubun derecesi $3$ olan indirgenemez bir karakteri olabilir mi? Derecesi $4$ olan?
3. $|G| = 4|Z(G)|$ olsun. İndirgenemez karakterlerinin dereceleri neler olabilir?
:::
