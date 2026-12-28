---
title: Sylow alt grupları devirli olan gruplar
source: content/A15-finite-group-theory/04-transfer/05-tnsf-cyclic-sylow.md
source_hash: "e5069635"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün Sylow alt grupları devirli olan sonlu bir grup neye benzer? Mertebesi karesiz olan her grup böyledir, çünkü orada her Sylow alt grubunun mertebesi asaldır. $n$ tek sayı iken $D_n$ dihedral grupları birer örnektir; @fig:tnsf-metacyclic içindeki, mertebesi 21 olan grup da öyledir. Cevap kısadır: böyle bir grup, iki devirli grubun bir çarpımıdır.

::: definition def:tnsf-metacyclic (Metadevirli grup) {lean="none: not in Mathlib as a definition"}
Bir $G$ grubunun, $G/N$ devirli olacak biçimde devirli bir $N$ normal alt grubu varsa $G$'ye **metadevirli grup** (metacyclic group) denir.
:::

$D_n$ grupları ve $Q_8$ metadevirlidir. $A_4$ grubu değildir, çünkü normal alt grupları yalnızca 1, $V_4$ ve $A_4$'tür.

::: figure fig:tnsf-metacyclic {fig=a15-tnsf-metacyclic width=0.6}
$\mathbb{Z}/7$'nin yedi noktası üzerinde, mertebesi 21 olan grup. Gri oklar $a : x \mapsto x + 1$'i, renkli oklar $b : x \mapsto 2x$'i gösterir. $b$ elemanı 0'ı sabit bırakır ve uzunluğu 3 olan iki devri vardır. Bağıntı $bab^{-1} = a^2$'dir.
:::

## Yapı

::: theorem thm:tnsf-metacyclic (Sylow alt grupları devirli olan gruplar) {lean="none: Mathlib has the equivalence as isZGroup_iff_exists_mulEquiv, with a semidirect product in place of the relations"}
$G$, bütün Sylow alt grupları devirli olan sonlu bir grup olsun. O zaman $G$'yi şunları sağlayan iki $a$, $b$ elemanı üretir:
$$
a^m = 1, \qquad b^n = 1, \qquad bab^{-1} = a^r ,
$$ {#eq:tnsf-metacyclic}
burada $|G| = mn$'dir, $G' = \langle a \rangle$'nın mertebesi $m$'dir, $r^n$, $m$ modülünde 1'dir ve $m$ ile $n(r - 1)$ aralarında asaldır.

Tersine $m, n \ge 1$ ve $r$, $r^n$ $m$ modülünde 1 olacak ve $m$ ile $n(r-1)$ aralarında asal olacak biçimde tam sayılar olsun. O zaman @eq:tnsf-metacyclic, mertebesi $mn$ olan bir grup tanımlar ve bunun bütün Sylow alt grupları devirlidir.
:::

::: proof
Plan şudur: Burnside teoremi $G$'yi çözülebilir yapar. Sonra, devirli bir grubun otomorfizma grubu değişmeli olduğundan $G'$ devirlidir. Son olarak $a$ ve $b$'yi seçip hesap yaparız. $G$'nin alt gruplarının ve bölüm gruplarının da Sylow alt gruplarının devirli olduğunu kullanıyoruz. Sylow alt grupları devirli olan değişmeli bir grup devirlidir, çünkü onların direkt çarpımıdır.

*$G$ çözülebilirdir.* $|G|$ üzerinde tümevarım kullanıyoruz; $G = 1$ açıktır. $p$, $|G|$'nin en küçük asal böleni olsun. @cor:tnsf-smallest-prime gereğince bir $K$ normal $p$-tümleyeni vardır. $K$, $G$'den küçüktür, dolayısıyla tümevarımla çözülebilirdir. $G/K$ bölüm grubu bir $p$-grubudur. @thm:solv-closure gereğince $G$ çözülebilirdir.

*$G'$ devirlidir.* Sonraki komütatör alt grupları için $G''$ ve $G'''$ yazın. $G/G'$, $G'/G''$ ve $G''/G'''$ grupları değişmelidir, dolayısıyla devirlidir. $G$ grubu $G''/G'''$ üzerinde eşlemeyle etki eder. @prop:hom-aut-cyclic gereğince devirli bir grubun otomorfizmaları değişmeli bir grup oluşturur, dolayısıyla $G'$'nin her elemanı birim dönüşüm olarak etki eder. Böylece $G''/G'''$, $G'/G'''$'nin merkezindedir ve $G'/G''$ bölüm grubu devirlidir. Merkezî bir alt gruba göre bölüm grubu devirli olan bir grup değişmelidir. Demek ki $G'/G'''$ değişmelidir ve $G'' \le G'''$ olur. Çözülebilir bir grupta $G'' = G'''$ yalnızca $G'' = 1$ için olanaklıdır. Demek ki $G'$ değişmelidir ve devirlidir.

*Bağıntılar.* $G' = \langle a \rangle$'nın mertebesi $m$ olsun ve $bG'$, mertebesi $n$ olan $G/G'$'yi üretsin. O zaman $|G| = mn$ ve bir $r$ için $bab^{-1} = a^r$ olur. $\langle a^{r-1} \rangle$ grubu $\langle a \rangle$'da karakteristiktir, dolayısıyla $G$'de normaldir. Bu grup modülünde $a$ ile $b$ birbiriyle değişmelidir. Demek ki bölüm grubu değişmelidir ve $G' \le \langle a^{r-1} \rangle$ olur. Böylece $a^{r-1}$, $\langle a \rangle$'yı üretir ve $m$ ile $r - 1$ aralarında asaldır.

$b^n$ elemanı $\langle a \rangle$'dadır, dolayısıyla bir $j$ için $b^n = a^j$ olur. Bu eleman $b$ ile değişmelidir, dolayısıyla $a^j = ba^jb^{-1} = a^{rj}$ olur. Böylece $m$, $j(r-1)$'i, dolayısıyla $j$'yi böler. Bu, $b^n = 1$ verir. O zaman $a = b^nab^{-n} = a^{r^n}$ olur ve $r^n$, $m$ modülünde 1'dir.

*$m$ ile $n$ aralarında asaldır.* Bir $p$ asalının ikisini de böldüğünü varsayın. $a$'nın bir $a_1$ kuvvetinin ve $b$'nin bir $b_1$ kuvvetinin mertebesi $p$'dir. $\langle a_1 \rangle$ grubu $G$'de normaldir ve $b$'nin $\langle a \rangle$ modülündeki mertebesi $n$ olduğundan $\langle b \rangle \cap \langle a \rangle = 1$'dir. Demek ki $\langle a_1, b_1 \rangle$, mertebesi $p$ olan iki farklı alt grubu bulunan, mertebesi $p^2$ olan bir gruptur. Bir Sylow $p$-alt grubunun içindedir ve bu devirlidir. Ama devirli bir grubun mertebesi $p$ olan yalnızca bir alt grubu vardır (@thm:cos-cyclic-subgroups); bu bir çelişkidir.

*Tersine* $m$, $n$ ve $r$ ikinci kısımdaki gibi verilsin. $r^n$, $m$ modülünde 1 olduğundan $a \mapsto a^r$ dönüşümü, $\langle a \rangle \cong \mathbb{Z}/m$'nin, $n$. kuvveti birim dönüşüm olan bir otomorfizmasıdır. Demek ki bu bağıntıları sağlayan, mertebesi $mn$ olan bir $\langle a \rangle \rtimes \langle b \rangle$ yarı direkt çarpımı vardır. Bağıntılar gereğince, @eq:tnsf-metacyclic koşullarını sağlayan bir grubun her elemanı $a^ib^k$ biçimindedir, dolayısıyla bunlardan en çok $mn$ tane vardır. Böylece bağıntılar bu yarı direkt çarpımı tanımlar. $m$ ile $n$ aralarında asal olduğundan her Sylow alt grubu, $\langle a \rangle$'nın ya da $\langle b \rangle$'nin bir alt grubuna eşleniktir ve devirlidir.
:::

Bütün Sylow alt grupları devirliyse $G$, teorem gereğince metadevirlidir. $Q_8$'in gösterdiği gibi karşıtı yanlıştır.

## Mertebesi karesiz olan gruplar

Karesiz bir $n$ sayısı için mertebesi $n$ olan kaç grup vardır? Teorem gereğince, grupların izomorfizması farkıyla sayı üçlülerini saymalıyız. $G'$'den biraz daha büyük olan bir alt grup kullanmak daha kolaydır.

::: theorem thm:tnsf-holder (Hölder) {lean="none: not in Mathlib"}
$n$ karesiz olsun. $n$'nin bir $d$ böleni ve $n/d$'nin bir $p$ asal böleni için $c_d(p)$, $d$'nin, $p$'nin $q - 1$'i böldüğü $q$ asal bölenlerinin sayısı olsun. İzomorfizma farkıyla, mertebesi $n$ olan grupların sayısı şudur:
$$
f(n) = \sum_{d \mid n}\ \prod_{p \mid n/d} \frac{p^{c_d(p)} - 1}{p - 1} .
$$ {#eq:tnsf-holder}
:::

::: proof
Plan, $G$'de kendi merkezleyenine eşit olan devirli bir $F$ normal alt grubu bulmaktır. O zaman $G$, $G$'nin $\operatorname{Aut}(F)$'deki görüntüsüyle belirlenir ve bu görüntüleri sayarız.

*$F$ alt grubu.* $|G| = n$ olsun ve $F = C_G(G')$ olsun. @thm:tnsf-metacyclic gereğince $G'$ devirlidir, dolayısıyla $G' \le F$ olur. $F/G'$ bölüm grubu devirlidir ve $G'$, $F$'nin merkezindedir. Demek ki $F$ değişmelidir ve mertebesi karesiz olduğundan devirlidir. $C_G(F) \le C_G(G') = F$, dolayısıyla $C_G(F) = F$ olur. $d = |F|$ olsun.

*Tümleyen.* $b$'yi @thm:tnsf-metacyclic teoremindeki gibi alın. O zaman $G = F\langle b \rangle$'dir, dolayısıyla $G/F$, mertebesi $n/d$ olan devirli bir gruptur ve bu sayı $b$'nin mertebesini böler. $C$, $\langle b \rangle$'nin mertebesi $n/d$ olan alt grubu olsun. $n$ karesiz olduğundan $n/d$ ile $d$ aralarında asaldır, dolayısıyla $F \cap C = 1$ olur. Böylece $G = F \rtimes C$ olur. $C_G(F) = F$ olduğundan $\varphi : C \to \operatorname{Aut}(F)$ etkisi birebirdir.

*Bu türden bütün çarpımlar ortaya çıkar.* Tersine $d$, $n$'yi bölsün, $F$ ve $C$, mertebeleri $d$ ve $n/d$ olan devirli gruplar ve $\varphi : C \to \operatorname{Aut}(F)$ birebir olsun. $G = F \rtimes_\varphi C$ olsun. O zaman $C_G(F) = F$ olur. $F = C_G(G')$ olduğunu öne sürüyoruz. $G/F$ değişmeli olduğundan $G' \le F$ ve $F \le C_G(G')$ olur. Birinci adım gereğince $C_G(G')$ değişmelidir, dolayısıyla $C_G(F) = F$'nin içindedir.

*Bunlardan ikisi ne zaman izomorftur?* $\varphi$ ve $\psi$, birebir $C \to \operatorname{Aut}(F)$ homomorfizmaları olsun. Çarpımların ancak ve ancak $\varphi(C) = \psi(C)$ ise izomorf olduğunu öne sürüyoruz. Görüntüler eşitse $\alpha = \psi^{-1}\varphi \in \operatorname{Aut}(C)$ olmak üzere $\varphi = \psi \circ \alpha$ olur ve @prop:sdp-isomorphic-twists bir izomorfizma verir. Tersine, çarpımların bir izomorfizması $C_G(G')$'yi öbür grubun aynı biçimde tanımlanan alt grubuna gönderir. Demek ki $F$'nin bir $\beta$ otomorfizmasını indükler. Eşleme altında $G$'nin $\operatorname{Aut}(F)$'deki görüntüsü $\varphi(C)$'dir. Demek ki $\psi(C) = \beta\varphi(C)\beta^{-1}$ olur ve $\operatorname{Aut}(F)$ değişmeli olduğundan bu $\varphi(C)$'dir.

*Sayma.* $d = |C_G(G')|$ olduğundan $d$'leri farklı olan gruplar izomorf değildir. Demek ki $f(n)$, $\operatorname{Aut}(\mathbb{Z}/d)$'nin mertebesi $n/d$ olan devirli alt gruplarının sayısının $d$ üzerinden toplamıdır. Bu $A$ grubu değişmelidir. $A$'nın mertebesi karesiz olan bir alt grubu devirlidir ve $n/d$'yi bölen her $p$ için mertebesi $p$ olan bir alt grubun direkt çarpımıdır. Demek ki her $p$ için mertebesi $p$ olan alt grupları sayar ve çarparız. @cor:sdp-units-crt ve @prop:fab-field-cyclic gereğince $A$ grubu, $d$'yi bölen $q$ asalları için mertebesi $q - 1$ olan devirli grupların çarpımıdır. Demek ki $x^p = 1$'in $A$'da $p^{c_d(p)}$ çözümü vardır. 1'den farklı çözümler, mertebesi $p$ olan her alt grup için bir tane olmak üzere $p - 1$ elemanlı kümelere ayrılır.
:::

Boş çarpım 1'dir, dolayısıyla $d = n$ devirli grubu verir. En az bir $c_d(p) = 0$ olduğunda terim 0'dır.

::: example ex:tnsf-holder (30 ve 210 mertebeleri)
$n = 30$ olsun. Bir $p$ asalı ancak $p \mid q - 1$ olan bir $q$ asalı üzerinde etki edebilir. 2, 3 ve 5 arasında yalnızca $q = 3$ ve $q = 5$ ile $p = 2$ olanaklıdır. Demek ki 0'dan farklı terimler $d = 30$ ve $d = 15$ terimleridir ve
$$
f(30) = 1 + \frac{2^2 - 1}{2 - 1} = 1 + 3 = 4 .
$$
Gruplar $\mathbb{Z}/30$, $D_{15}$, $S_3 \times \mathbb{Z}/5$ ve $D_5 \times \mathbb{Z}/3$'tür.

$n = 210 = 2 \cdot 3 \cdot 5 \cdot 7$ olsun. Şimdi 2 asalı 3, 5 ve 7 üzerinde, 3 asalı da 7 üzerinde etki edebilir. Tabloda 0 olmayan bütün terimler vardır.

| $d$ | $n/d$ | $c_d(2)$ | $c_d(3)$ | terim |
| --- | --- | --- | --- | --- |
| 210 | 1 | | | 1 |
| 105 | 2 | 3 | | 7 |
| 70 | 3 | | 1 | 1 |
| 35 | 6 | 2 | 1 | $3 \cdot 1 = 3$ |

Demek ki mertebesi 210 olan $1 + 7 + 1 + 3 = 12$ grup vardır.
:::

::: check chk:tnsf-cyclic-sylow
1. @thm:tnsf-metacyclic teoremindeki $m$, $n$ ve $r$ sayılarını $D_{15}$ için, mertebesi 12 olan devirli grup için ve mertebesi 12 olup Sylow 2-alt grubu devirli olan, değişmeli olmayan grup için bulun.
2. @thm:tnsf-holder gereğince mertebesi 42 olan kaç grup vardır?
3. $1 < n < 40$ olan hangi karesiz $n$ sayıları için, $n$ asal olmadığı hâlde $f(n) = 1$'dir?
:::
