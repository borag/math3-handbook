---
title: "Bileşenler"
source: content/A15-finite-group-theory/07-fitting-subgroups/04-gfit-components.md
source_hash: "07c58ed2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_5$ grubu $A_5$ basit grubuna, mertebesi 240 olan $\mathrm{SL}_2(5) \cdot \langle 2I \rangle$ grubu ise $\mathrm{SL}_2(5)$'e gerek duyuyordu. $\mathrm{SL}_2(5)$ grubu basit değildir, ama $A_5$'e yakındır. Şimdi bu gruplar sınıfını tanımlıyor, üyelerini $G$'nin altnormal alt grupları arasında arıyor ve birbirlerini bozamayacaklarını ispatlıyoruz.

## Kuazi basit gruplar

::: definition def:gfit-quasisimple (Kuazi basit grup) {lean="none: not in Mathlib"}
$K = [K, K]$ ise ve $K/Z(K)$ bir basit grup ise sonlu bir $K$ grubuna **kuazi basit grup** (quasisimple group) denir.
:::

$K = [K, K]$ olan bir gruba mükemmel denir (@def:tnsf-perfect). O zaman $K/Z(K)$ bölüm grubu da mükemmeldir, dolayısıyla bu basit grup değişmeli değildir. Değişmeli olmayan her basit grup, merkezi $1$ olan bir kuazi basit gruptur. @prop:tnsf-a5-cover gereğince $\mathrm{SL}_2(5)$ grubu mükemmeldir ve $\mathrm{SL}_2(5)/\{\pm I\} \cong A_5$'tir. $\mathrm{SL}_2(5)$'in merkezî bir elemanının $A_5$'teki görüntüsü merkezîdir, dolayısıyla merkez $\{\pm I\}$'dır ve $\mathrm{SL}_2(5)$ kuazi basittir. Kısım 4.8'in diliyle, kuazi basit bir grup, değişmeli olmayan bir basit grubun mükemmel bir merkezî genişlemesidir.

İki koşul da gereklidir. Kısım 7.1'deki mertebesi 240 olan grubun merkezine göre bölüm grubu basit $A_5$ grubudur, ama grup mükemmel değildir. Komütatör alt grubu $\mathrm{SL}_2(5)$'tir. Mükemmel bir grubun büyük bir çözülebilir kısmı olabilir; $\mathbb{F}_5^2$'nin, $A \in \mathrm{SL}_2(5)$ olan bütün $v \mapsto Av + b$ dönüşümlerinin grubu bunu gösterir. Bu grubun merkezi $1$'dir ve grup basit değildir.

::: lemma lem:gfit-quasisimple (Alt gruplar ve bölüm grupları) {lean="none: Mathlib has no quasisimple groups"}
$K$ kuazi basit bir grup olsun.

1. $U$, $K$'nin altnormal bir alt grubu ve $U \ne K$ ise $U \le Z(K)$ olur.
2. $N$, $K$'nin bir normal alt grubu ve $N \ne K$ ise $K/N$ kuazi basittir.
:::

::: proof
*Madde 1.* $U$ grubu $K$'nin bir $N$ has normal alt grubunun içindedir, dolayısıyla $N \le Z(K)$ olduğunu göstermek yeter. $Z = Z(K)$ olsun. $NZ/Z$ görüntüsü $K/Z$ basit grubunda normaldir. $K/Z$'ye eşitse $K = NZ$ ve $K = [K, K] = [NZ, NZ] = [N, N] \le N$ olur; bu yanlıştır. Demek ki $NZ = Z$'dir.

*Madde 2.* Madde 1 gereğince $N \le Z$'dir. $K/N$ bölüm grubu mükemmeldir ve $1$ değildir, dolayısıyla değişmeli değildir. $Z(K/N)$'nin ters görüntüsü $K$'nin bir has normal alt grubudur, dolayısıyla madde 1 gereğince $Z$'nin içindedir. Ayrıca $Z$'yi içerir. Demek ki $Z(K/N) = Z/N$'dir ve ona göre bölüm grubu, basit bir grup olan $K/Z$'dir.
:::

## Bileşenler ve katman

::: definition def:gfit-component (Bileşen) {lean="none: not in Mathlib"}
$G$ sonlu bir grup olsun. $G$'nin altnormal ve kuazi basit bir alt grubuna bu **grubun bileşeni** (component of a group), kısaca $G$'nin bir *bileşeni* denir.
:::

$A_5 \times A_5$'in iki çarpanı bileşendir. $A_5 \wr \mathbb{Z}/2$'de de bileşendirler, ama normal değildirler, çünkü mertebesi 2 olan eleman onların yerlerini değiştirir. Genel olarak $G$'nin bir otomorfizması bileşenleri bileşenlere gönderir. Demek ki $G$, bileşenlerini eşlemeyle permüte eder. Çözülebilir bir grubun bileşeni yoktur, çünkü $1$'den farklı mükemmel bir grup çözülebilir değildir.

$G$'nin değişmeli olmayan bir $N$ minimal normal alt grubu da bileşenler verir. @thm:prim-minimal-normal gereğince bu, basit grupların bir $T_1 \times \dots \times T_k$ çarpımıdır. Her $T_i$, $N$'de normaldir, dolayısıyla $G$'de altnormaldir ve bir bileşendir. Sıradaki lemma, basit gruplar yalnızca merkezî bir alt gruba göre bölüm grubunda ortaya çıktığında bileşenleri bulur. Kısım 7.5'te ona iki kez gerek duyacağız.

::: lemma lem:gfit-lift (Merkezî bir alt grubun üzerindeki bileşenler) {lean="none: Mathlib has no quasisimple groups"}
$D$, sonlu bir $G$ grubunun altnormal bir alt grubu olsun ve $Z \le Z(D)$ olsun. $L/Z$, $D/Z$'nin, değişmeli olmayan basit bir grup olan bir normal alt grubu olsun. O zaman $[L, L]$, $G$'nin bir bileşenidir ve $L = [L, L]Z$'dir.
:::

::: proof
$K = [L, L]$ olsun. $K$'nin $L/Z$'deki görüntüsü $L/Z$'nin komütatör alt grubudur ve bu, $L/Z$'nin tamamıdır. Demek ki $L = KZ$'dir. $Z$, $L$'de merkezî olduğundan $K = [KZ, KZ] = [K, K]$ elde ederiz ve $K$ mükemmeldir.

$K/(K \cap Z)$ grubu $L/Z$'ye izomorftur, dolayısıyla basittir ve değişmeli değildir. Merkezi $1$'dir. $Z(K)$'nin görüntüsü bu merkezin içindedir, dolayısıyla $Z(K) \le K \cap Z$ olur. Öteki yönde $K \cap Z$, $K$'de merkezîdir. Demek ki $K/Z(K)$ basittir ve $K$ kuazi basittir.

$K$ grubu $L$'de karakteristik, $L$ de $D$'de normaldir. Demek ki $K$, $D$'de normaldir ve $K$, $G$'de altnormaldir.
:::

Bileşenler üzerine ana olgu, bir bileşenin altnormal bir alt grubun ya içinde olduğunu ya da onunla değişmeli olduğunu söyler. Arada bir şey yoktur.

::: theorem thm:gfit-layer (Bileşenler ve katman) {lean="none: Mathlib has no components of groups"}
$G$ sonlu bir grup olsun.

1. $K$, $G$'nin bir bileşeni ve $U$, $G$'nin altnormal bir alt grubu olsun. O zaman $K \le U$ ya da $[K, U] = 1$ olur.
2. $G$'nin birbirinden farklı herhangi iki bileşeni birbiriyle değişmelidir.
3. $K_1, \dots, K_n$, $G$'nin bütün bileşenleri ve $E = \langle K_1, \dots, K_n \rangle$ olsun. O zaman $E = K_1K_2 \cdots K_n$, $G$'nin mükemmel bir normal alt grubudur ve $Z(E) = Z(K_1) \cdots Z(K_n)$'dir. $E/Z(E)$ bölüm grubu, değişmeli olmayan basit $K_iZ(E)/Z(E) \cong K_i/Z(K_i)$ gruplarının direkt çarpımıdır.
:::

Madde 1, $K$'yi ve $U$'yu içeren $N$ ve $M$ has normal alt gruplarıyla $|G|$ üzerinde bir tümevarımdır. Son durumda üç alt grup lemması yardım eder, çünkü $K$ mükemmeldir.

::: proof
*Madde 1.* $|G|$ üzerinde tümevarım kullanıyoruz ve $K \not\le U$ olduğunu varsayıyoruz. O zaman $U \ne G$'dir.

$K = G$ ise $U$, $K$ kuazi basit grubunun bir has altnormal alt grubudur. Demek ki @lem:gfit-quasisimple gereğince $U \le Z(K)$ ve $[K, U] = 1$ olur.

$K \ne G$ olsun. O zaman $K$, $G$'nin bir $N$ has normal alt grubunun, $U$ da $G$'nin bir $M$ has normal alt grubunun içindedir. $K$ grubu $N$'nin bir bileşenidir ve $U$, $M$'de altnormaldir. $K \le M$ ise $K$, $M$'nin bir bileşenidir. $M$ için tümevarım varsayımı $[K, U] = 1$ verir.

$K \not\le M$ olduğunu varsayalım. $N \cap M$ grubu $N$'de normaldir ve $K$'yi içermez. $N$ için tümevarım varsayımı $[K, N \cap M] = 1$ verir. $N$ ve $M$'nin ikisi de $G$'de normaldir, dolayısıyla $[M, K] \le M \cap N$ olur. Demek ki
$$
[[M, K], K] = 1 \quad \text{ve} \quad [[K, M], K] = 1 ,
$$ {#eq:gfit-three}
çünkü $[K, M] = [M, K]$'dir. @lem:pgrp-three-subgroups gereğince $[[K, K], M] = 1$ de olur. $K$ mükemmel olduğundan $[K, M] = 1$'dir. $U \le M$ olduğundan $[K, U] = 1$ elde ederiz.

*Madde 2.* $K \ne L$ iki bileşen olsun. $K \le L$ ise $K$, $L$'nin bir has altnormal alt grubudur. @lem:gfit-quasisimple gereğince $Z(L)$'nin içindedir ve değişmelidir. Kuazi basit bir grup için bu yanlıştır. Demek ki $K \not\le L$'dir ve madde 1 gereğince $[K, L] = 1$'dir.

*Madde 3.* $K_i$ çarpanları birbiriyle değişmelidir, dolayısıyla herhangi bir sıradaki çarpımları $E$ grubudur. Bu grup mükemmeldir, çünkü $[E, E]$ her $[K_i, K_i] = K_i$'yi içerir. Normaldir, çünkü $G$ bileşenleri permüte eder. Hiç bileşen yoksa $E = 1$'dir ve madde 3 açıktır.

$Z = Z(K_1) \cdots Z(K_n)$ olsun. $Z(K_i)$'nin bir elemanı $K_i$ ile ve öteki bütün $K_j$'lerle değişmelidir, dolayısıyla $Z \le Z(E)$ olur. $K_i \cap Z$'nin bir elemanı $K_i$'de merkezîdir, dolayısıyla $K_i \cap Z = Z(K_i)$'dir. Demek ki $K_i$'nin $E/Z$'deki $\bar{K}_i$ görüntüsü, değişmeli olmayan basit $K_i/Z(K_i)$ grubuna izomorftur. $\bar{K}_i$ grubu öteki görüntülerin çarpımıyla değişmelidir. Demek ki $\bar{K}_i$'nin bu çarpımla kesişimi $\bar{K}_i$'de merkezîdir ve $1$'dir. @thm:sdp-internal-direct gereğince $E/Z$, $\bar{K}_i$'lerin direkt çarpımıdır. $E/Z$'nin merkezi $\bar{K}_i$'lerin merkezlerinin çarpımıdır ve bu $1$'dir. Demek ki $Z(E) \le Z$ ve $Z(E) = Z$ olur.
:::

Madde 1, mükemmel olmayan altnormal alt gruplar için yanlıştır. $D_4$'te $\langle s \rangle$ alt grubu $\langle r \rangle$'nin içinde değildir ve onunla değişmeli de değildir.

$G$ grubu için, 3. maddedeki $E$ alt grubuna bu **grubun katmanı** (layer of a group) denir ve $E(G)$ yazılır.

::: example ex:gfit-two-sl25 (Ortak merkezli iki bileşen)
$G$, $A, B \in \mathrm{SL}_2(5)$ olmak üzere, $\mathrm{SL}_2(5)$ kümesinden kendisine giden bütün $X \mapsto AXB^{-1}$ dönüşümlerinin grubu olsun. $(A, B)$ ikilisi birim dönüşümü yalnızca $AB^{-1} = I$ ise ($X = I$ alın) ve $A$ her $X$ ile değişmeli ise verir. Demek ki $\mathrm{SL}_2(5) \times \mathrm{SL}_2(5) \to G$'nin çekirdeği $(I, I)$ ve $(-I, -I)$'dan oluşur. Böylece $|G| = 120^2/2 = 7200$'dür.

Soldan çarpmalar bir $K_1 \cong \mathrm{SL}_2(5)$ normal alt grubunu, sağdan çarpmalar bir $K_2 \cong \mathrm{SL}_2(5)$ normal alt grubunu oluşturur. Bunlar bileşendir ve $G = K_1K_2 = E(G)$'dir. $X \mapsto -X$ dönüşümü ikisinin de içindedir, dolayısıyla $K_1 \cap K_2$'nin mertebesi 2'dir. Bu, $G$'nin merkezidir ve $G/Z(G) \cong A_5 \times A_5$'tir. Demek ki katman her zaman bileşenlerin direkt çarpımı değildir, bkz. @fig:gfit-components.
:::

::: figure fig:gfit-components {fig=a15-gfit-components width=0.8}
İkisi de $\mathrm{SL}_2(5)$'e izomorf olan $K_1$ ve $K_2$ bileşenleriyle, mertebesi 7200 olan grup. Bileşenler, mertebesi 2 olan $Z$ merkezini paylaşır. $Z$ modülünde $A_5 \times A_5$'in iki direkt çarpanı olurlar.
:::

$F(G)$ alt grubu normaldir ve bir bileşen nilpotent değildir. Demek ki teoremin 1. maddesi $U = F(G)$ ile şunu verir:
$$
[E(G), F(G)] = 1 .
$$ {#eq:gfit-ef}

::: check chk:gfit-components
1. $S_5 \times S_5$'in kaç bileşeni vardır ve katmanının mertebesi nedir?
2. $\mathrm{SL}_2(3)$ kuazi basit midir? Buna karar veren koşulu söyleyin.
3. $K$, $G$'nin bir bileşeni ve $N$ çözülebilir bir normal alt grup olsun. $K$ neden $N$ ile değişmelidir?
:::
