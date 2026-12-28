---
title: "İzomorf olan küçük gruplar"
source: content/A15-finite-group-theory/08-projective-special-linear/06-pslq-isomorphisms.md
source_hash: "d7633f9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{PSL}_n(q)$ grupları ve alterne gruplar, basit grupların iki sonsuz listesidir. Listelerin başında bazı gruplar çakışır. Böyle bir durumda tek bir grup iki doğal biçimde etki eder ve beklenmedik bir etki sık sık işe yarar.

::: theorem thm:pslq-isomorphisms (Dört alterne ve simetrik grup) {lean="none: not in Mathlib"}
$$
\mathrm{PSL}_2(2) \cong S_3, \qquad \mathrm{PSL}_2(3) \cong A_4, \qquad \mathrm{PSL}_2(4) \cong \mathrm{PSL}_2(5) \cong A_5, \qquad \mathrm{PSL}_2(9) \cong A_6 .
$$ {#eq:pslq-isomorphisms}
:::

::: proof
*q = 2 ve q = 3.* $\mathrm{PSL}_2(2)$ grubunun mertebesi 6'dır ve 3 nokta üzerinde sadık olarak etki eder, dolayısıyla $S_3$'tür. $\mathrm{PSL}_2(3)$ grubunun mertebesi 12'dir ve 4 nokta üzerinde sadık olarak etki eder, dolayısıyla $S_4$'ün, indeksi 2 olan bir alt grubudur. Bölüm grubunun mertebesi 2'dir, dolayısıyla mertebesi 3 olan her eleman bu alt gruptadır. Bu alt grup $A_4$'tür, çünkü 3-devirler $A_4$'ü üretir.

*q = 4 ve q = 5.* İki grubun da mertebesi 60'tır ve @thm:pslq-simple gereğince basittirler. @thm:tnsf-below-168 gereğince $A_5$'e izomorfturlar. $q = 4$ için beş harfi görebiliriz: bunlar projektif doğrunun noktalarıdır (@prop:prim-pgl2).

*q = 9.* $A_6$'nın üzerinde etki ettiği on şey arıyoruz. $a_0, a_1, a_2, b_0, b_1, b_2$ altı harfini alın. *Yarılama*, harflerin üçer elemanlı iki kümeye bir bölüntüsüdür. $\binom{6}{3}/2 = 10$ yarılama vardır. Bunları, @ex:pslq-nine içindeki gibi, $\mathbb{F}_9 = \{r + si\}$ üzerindeki projektif doğrunun noktalarıyla adlandırıyoruz. $\infty$, $\{a_0, a_1, a_2\}, \{b_0, b_1, b_2\}$ yarılaması olsun ve $r + si$, $a_r$ ile $b_s$'nin yerlerini değiştirdiğimizde $\infty$'dan elde edilen yarılama olsun. Şimdi hepsi çift olan şu üç permütasyonu ele alalım.

1. $(a_0\, a_1\, a_2)$ 3-devri $\infty$'u sabit bırakır ve $r + si$'yi $(r + 1) + si$'ye gönderir. Demek ki $x \mapsto x + 1$ olarak etki eder.
2. Aynı biçimde $(b_0\, b_1\, b_2)$, $x \mapsto x + i$ olarak etki eder.
3. $(a_0\, b_0)(a_1\, a_2)$ permütasyonu $\infty$ ile $0$'ın, $1$ ile $2$'nin, $1 + i$ ile $1 + 2i$'nin, $2 + i$ ile $2 + 2i$'nin yerlerini değiştirir. $i$ ve $2i$'yi sabit bırakır. Bu, $x \mapsto -1/x$ dönüşümüdür.

Örneğin $1 + i$, $\{b_1, a_0, a_2\}, \{a_1, b_0, b_2\}$ yarılamasıdır. Üçüncü permütasyon onu $\{b_1, b_0, a_1\}, \{a_2, a_0, b_2\}$ yarılamasına gönderir. Bu $1 + 2i$'dir ve gerçekten de $-1/(1 + i) = (1 - i)\cdot(-1/2) = 1 - i = 1 + 2i$'dir.

İlk iki dönüşüm bütün $x \mapsto x + b$ ötelemelerini, yani $u_{12}(b)$ matrislerinin görüntülerini verir. Bunların $x \mapsto -1/x$ ile eşleniklerini alırsak $u_{21}(c)$ matrislerinin görüntülerini elde ederiz. @thm:pslq-generate gereğince üç dönüşüm $\mathrm{PSL}_2(9)$ grubunu üretir. Demek ki $A_6$'dan on yarılamanın permütasyonlarına giden homomorfizmanın görüntüsü $\mathrm{PSL}_2(9)$ grubunu içerir. İki grubun da 360 elemanı vardır. Böylece homomorfizma, $A_6$'dan $\mathrm{PSL}_2(9)$ üzerine bir izomorfizmadır.
:::

## Mertebesi 168 olan basit grup

Kısım 8.1'de $\mathrm{GL}_3(2)$ ile $\mathrm{PSL}_2(7)$'nin izomorf olup olmadığını sormuştuk. $q = 2$ için bütün determinantlar ve sıfırdan farklı bütün skalerler 1'dir, dolayısıyla $\mathrm{GL}_3(2) = \mathrm{PSL}_3(2)$'dir. @thm:pslq-simple gereğince iki grup da basittir. Demek ki sıradaki teorem soruyu cevaplar.

::: theorem thm:pslq-168 (Mertebesi 168 olan basit grup) {lean="none: not in Mathlib"}
Mertebesi 168 olan her basit grup $\mathrm{PSL}_2(7)$'ye izomorftur. Özel olarak $\mathrm{GL}_3(2) \cong \mathrm{PSL}_2(7)$'dir.
:::

::: proof
*İspatın planı.* $G$, mertebesi $168 = 2^3 \cdot 3 \cdot 7$ olan bir basit grup olsun. $G$, sekiz Sylow 7-alt grubu üzerinde etki eder. Bu sekiz şeye $\infty, 0, 1, \dots, 6$ adlarını, mertebesi 7 olan bir eleman $x \mapsto x + 1$ olacak biçimde veriyoruz. Sonra $G$'nin, $x \mapsto -1/x$ olarak etki eden bir elemanını buluyoruz. Bu iki dönüşüm $\mathrm{PSL}_2(7)$'yi üretir.

*Adım 1: sekiz nokta.* Sylow 7-alt gruplarının sayısı 7 modülünde $1$'dir ve 24'ü böler (@thm:syl-third). $G$ basit olduğundan bu sayı 1 değildir. Demek ki 8'dir. $G$ grubu bunları eşlemeyle, @thm:syl-second gereğince geçişli olarak permüte eder. Bu etkinin çekirdeği $G$'den farklı bir normal alt gruptur, dolayısıyla 1'dir. Böylece $G$'yi $S_8$'in bir alt grubu olarak görebiliriz. $G \cap A_8$ grubu $G$'de normaldir ve indeksi en çok 2'dir. Demek ki $G \le A_8$'dir.

*Adım 2: bir noktanın sabitleyeni.* $P = \langle u \rangle$ bir Sylow 7-alt grubu olsun ve nokta olarak ona $\infty$ deyin. Sabitleyeni, mertebesi $168/8 = 21$ olan $N_G(P)$'dir. $u \ne 1$'in mertebesi 7 olduğundan öteki yedi noktayı tek bir devirde hareket ettirir. Bunlardan birini $0$ olarak seçin ve $x \in \mathbb{F}_7$ için $u^x(0)$'a $x$ noktası deyin. O zaman $u(x) = x + 1$'dir. $k \in N_G(P)$ için bir $a \ne 0$ ile $kuk^{-1} = u^a$'dır. Demek ki $k(x + 1) = k(x) + a$ ve $b = k(0)$ olmak üzere $k(x) = ax + b$'dir. $a = 1$ olan elemanlar $P$'nin 7 elemanıdır. Demek ki ortaya çıkan $a$ sayıları $\mathbb{F}_7^\times$'in, mertebesi $21/7 = 3$ olan bir alt grubunu oluşturur. Bu, $Q = \{1, 2, 4\}$'tür ve
$$
G_\infty = \{x \mapsto ax + b : a \in Q,\ b \in \mathbb{F}_7\} .
$$

*Adım 3: bir involüsyon.* $G_\infty$ grubu $\infty$'dan farklı noktalar üzerinde geçişlidir. Demek ki $G$, 2 kat geçişlidir ve $0$ ile $\infty$'un yerlerini değiştiren bir $g \in G$ vardır. $G_{0,\infty}$ sabitleyeni, $h(x) = 2x$ olmak üzere $H = \langle h \rangle$'dir ve $g^2 \in H$'dir. Demek ki $t = g^3$, $0$ ile $\infty$'un yerlerini değiştirir ve $t^2 = (g^2)^3 = 1$'dir. $t$, $\{0, \infty\}$'u koruduğundan $H$'yi normaller.

$tht^{-1} = h^{-1}$ olduğunu öne sürüyoruz. $H$ grubu $G$'nin bir Sylow 3-alt grubudur. $0$ ve $\infty$ dışında hiçbir noktayı sabit bırakmaz, dolayısıyla $N_G(H)$, $\{0, \infty\}$'u korur ve $N_G(H) = H \cup tH$'nin mertebesi 6'dır. İddia yanlışsa $t$, $h$ ile değişmelidir ve $H$, $N_G(H)$'nin merkezinin içindedir. O zaman Burnside teoremi (@thm:tnsf-burnside) gereğince $G$'nin, indeksi 3 olan bir normal alt grubu vardır. Mertebesi 168 olan bir basit grupta bu olanaksızdır.

*Adım 4: involüsyon şudur:* $x \mapsto -1/x$. $th = h^{-1}t$'den $t(2x) = t(x)/2$ elde ederiz, dolayısıyla
$$
t(a) = t(1)/a, \qquad t(-a) = t(-1)/a \qquad (a \in Q) .
$$ {#eq:pslq-involution}
Her $j$ için $h^jt$ elemanı da $0$ ile $\infty$'un yerlerini değiştirir ve $(h^jt)^2 = h^jh^{-j}t^2 = 1$'dir. $1$'i $2^jt(1)$'e gönderir. Demek ki $t$'nin yerine bir $h^jt$ koyabilir ve $t(1) = 1$ ya da $t(1) = -1$ olduğunu varsayabiliriz, çünkü $\mathbb{F}_7^\times$'in her elemanı $Q$'da ya da $-Q$'dadır.

$t(1) = 1$ olduğunu varsayalım. @eq:pslq-involution gereğince $t$, 1'i sabit bırakır ve 2 ile 4'ün yerlerini değiştirir. $-Q$'yu kendisine gönderir, dolayısıyla bir $c \in Q$ ile $t(-1) = -c$ ve $t(-a) = -c/a$'dır. Bu, ancak ve ancak $a^2 = c$ ise $-a$'yı sabit bırakır ve bu denklemin tek bir $a \in Q$ çözümü vardır. Demek ki $t$, $-Q$'nun iki elemanının da yerlerini değiştirir. $0$ ve $\infty$ ile birlikte bunlar üç transpozisyondur, dolayısıyla $t$ tek permütasyondur. Bu, $G \le A_8$ ile çelişir.

Demek ki $t(1) = -1$'dir ve $a \in Q$ için $t(a) = -1/a$'dır. $t^2 = 1$ olduğundan $t(-1/a) = a$ da olur. $a \in Q$ olan $-1/a$ elemanları $-Q$'nun bütün elemanlarıdır. Demek ki bütün $x$'ler için $t(x) = -1/x$'tir.

*Adım 5: son.* Yukarıda $q = 9$ için verilen ispattaki gibi, $x \mapsto x + 1$ ve $x \mapsto -1/x$, $\mathrm{PSL}_2(7)$'yi üretir. Demek ki $\mathrm{PSL}_2(7) \le G$'dir ve iki grubun da 168 elemanı vardır.
:::

::: example ex:pslq-matrices (Matrislerle izomorfizma)
$\theta^3 = \theta + 1$ olmak üzere $\mathbb{F}_8 = \mathbb{F}_2[\theta]$ cismini, $1, \theta, \theta^2$ tabanıyla $\mathbb{F}_2^3$ uzayı olarak alın. $A$, $\theta$ ile çarpma, $B$, $v \mapsto v^2$ dönüşümü olsun ve $C$, $\theta$ ile $\theta^2$'nin yerlerini değiştirsin ve 1'i sabit bıraksın:
$$
A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix}, \qquad C = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} .
$$
O zaman $B(\theta v) = \theta^2v^2$'dir, dolayısıyla $BAB^{-1} = A^2$'dir. Bu, $x \mapsto 2x$ ile $x \mapsto x + 1$ arasındaki bağıntıdır. Şu koşulları sağlayan bir $\mathrm{PSL}_2(7) \to \mathrm{GL}_3(2)$ izomorfizması vardır:
$$
(x \mapsto x + 1) \mapsto A, \qquad (x \mapsto 2x) \mapsto B, \qquad (x \mapsto -1/x) \mapsto C .
$$
$C$'yi bu bölümün bir programı buldu. $\mathrm{GL}_3(2)$'nin bütün involüsyonlarını $C$'nin yerinde denedi ve yalnızca bu bir homomorfizma verdi. Bu $C$ için, bir dönüşüm ile onun matrisinden oluşan üç ikili yalnızca 168 elemanlı bir grup üretir, dolayısıyla bir izomorfizma tanımlar.
:::

## Mertebesi 20 160 olan iki grup

168 mertebesi için bir tane basit grup vardır. Bir basit grubu her zaman mertebesi belirler mi? İlk karşıt örneğin mertebesi $20\,160 = 8!/2$'dir.

::: proposition prop:pslq-20160 (Aynı mertebeli iki basit grup) {lean="none: not in Mathlib"}
$A_8$, $\mathrm{PSL}_4(2)$ ve $\mathrm{PSL}_3(4)$ basit gruplarının $20\,160$ elemanı vardır. $\mathrm{PSL}_3(4)$'ün bütün involüsyonları eşleniktir, ama $A_8$ ve $\mathrm{PSL}_4(2)$'nin birden çok involüsyon sınıfı vardır. Demek ki $\mathrm{PSL}_3(4)$ bunların hiçbirine izomorf değildir.
:::

::: proof
Gruplar @thm:alt-an-simple ve @thm:pslq-simple gereğince basittir ve mertebeler @thm:pslq-orders teoreminden gelir.

$\mathrm{PSL}_3(4)$'ün bir involüsyonu, skaler olmayan ve $g^2 = \lambda 1$ olan bir $g \in \mathrm{SL}_3(4)$ matrisinden gelir. O zaman $\lambda^3 = \det(g^2) = 1$'dir, dolayısıyla $\lambda 1 \in \mathrm{SL}_3(4)$'tür. $\lambda g$ matrisi aynı involüsyonu verir ve $(\lambda g)^2 = \lambda^31 = 1$'dir. Demek ki $g^2 = 1$ olduğunu varsayabiliriz. Karakteristik 2'de bu, $(g - 1)^2 = 0$ demektir. Demek ki $g - 1$'in görüntüsü çekirdeğin içindedir ve $n = 3$ olduğundan görüntünün boyutu 1'dir. Böylece $g$ bir transveksiyondur. @thm:pslq-perfect gereğince bütün transveksiyonlar eşleniktir.

$A_8$'de $(1\,2)(3\,4)$ ve $(1\,2)(3\,4)(5\,6)(7\,8)$ involüsyonlarının devir tipleri farklıdır. $\mathrm{PSL}_4(2) = \mathrm{SL}_4(2)$'de $g = 1 + E_{12}$ ve $g = 1 + E_{13} + E_{24}$ matrisleri involüsyondur ve $g - 1$'in rankları 1 ve 2'dir. Eşlenik $g$ matrisleri aynı rankı verir.
:::

$A_8$ ve $\mathrm{PSL}_4(2)$ grupları izomorftur. Bunu Bölüm 9 ispatlar ve Dickson bir izomorfizma verir [@dickson1901, § 268]. Başka çakışma yoktur. Basit olan iki farklı $\mathrm{PSL}_n(q)$ grubunu ya da bunlardan biri ile bir alterne grubu alın. Schreier ve van der Waerden, bunların yalnızca burada karşılaştığımız durumlarda izomorf olduğunu ispatladı [@schreierwaerden1928]. @fig:pslq-isomorphisms küçük durumları gösterir.

::: figure fig:pslq-isomorphisms {fig=a15-pslq-isomorphisms width=0.95}
$q \le 13$ için $\mathrm{PSL}_2(q)$, $q \le 4$ için $\mathrm{PSL}_3(q)$ ve $\mathrm{PSL}_4(2)$ grupları, mertebeleriyle birlikte, ve bazı alterne ve simetrik gruplar. Bir çizgi izomorf grupları birleştirir. Üzerinde çarpı olan kesikli çizgi, mertebeleri aynı olan ve izomorf olmayan iki grubu birleştirir. Basit olmayan grupların adları gridir.
:::

::: check chk:pslq-isomorphisms
1. $\mathrm{PSL}_2(9)$ grubu altı harf üzerinde etki eder. Bir harfin sabitleyeninin mertebesi nedir ve bu sabitleyen hangi gruba izomorftur?
2. @thm:pslq-168 teoreminin ispatı $G$'nin basit olduğunu nerelerde kullanır? Dört yer bulun.
3. $\mathrm{SL}_4(2)$'deki $1 + E_{13} + E_{24}$ neden bir transveksiyon değildir?
:::
