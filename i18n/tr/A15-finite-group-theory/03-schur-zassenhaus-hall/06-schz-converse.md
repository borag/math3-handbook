---
title: Hall alt grupları bir grubu çözülebilir yapar
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/06-schz-converse.md
source_hash: "cdf19771"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hall teoreminin bir karşıtı vardır. Bir grubun yeterince Hall alt grubu varsa grup çözülebilirdir. Demek ki $A_5$'in eksik alt grupları bir rastlantı değildir: çözülebilir olmayan bir grupta bunların bazıları eksik olmak zorundadır. İspat, A8'in karakterlerle ispatladığı, Burnside'ın iki asal üzerine teoremine ve üç çözülebilir alt grup üzerine bir lemmaya dayanır.

## Üç çözülebilir alt grup

::: lemma lem:schz-three-subgroups (Wielandt'ın üç çözülebilir alt grup üzerine lemması) {lean="none: not in Mathlib"}
$H_1$, $H_2$ ve $H_3$, sonlu bir $G$ grubunun çözülebilir alt grupları olsun ve $|G : H_i|$ indeksleri ikişer ikişer aralarında asal olsun. O zaman $G$ çözülebilirdir.
:::

::: proof
$|G|$ üzerinde tümevarım kullanıyoruz. $H_1 = 1$ ise $|G|$ ile $|G : H_2|$ aralarında asaldır. Bu indeks $|G|$'yi böler, dolayısıyla 1'dir ve $G = H_2$ çözülebilirdir.

$H_1 \ne 1$ olsun ve $M$, $H_1$'in bir minimal normal alt grubu olsun. $H_1$ çözülebilir olduğundan $M$, bir $p$ asalı için bir $p$-grubudur. Plan, $M$'nin bütün eşlenikleriyle birlikte $H_2$'nin ya da $H_3$'ün içinde olduğunu göstermektir.

$p$ asalı $|G : H_2|$ ile $|G : H_3|$'ün ikisini birden bölmez. $|G : H_2|$'yi bölmediğini varsayabiliriz. @lem:schz-coprime-index gereğince $G = H_1H_2$ ve $|H_1 : H_1 \cap H_2| = |G : H_2|$ olur. Demek ki $H_1 \cap H_2$, $H_1$'in bir Sylow $p$-alt grubunu içerir. $H_1$'in $M$ normal $p$-alt grubu, $H_1$'in her Sylow $p$-alt grubunun içindedir. Böylece $M \le H_2$ olur.

$g \in G$ olsun. $G = H_2H_1$ olduğundan $h_i \in H_i$ olmak üzere $g = h_2h_1$ yazabiliriz. O zaman $gMg^{-1} = h_2Mh_2^{-1} \le H_2$ olur. Demek ki $M$'nin bütün eşleniklerinin ürettiği $N$ alt grubu $H_2$'nin içindedir. $N$, $G$'de normaldir, 1 değildir ve çözülebilirdir.

$G/N$'de $H_iN/N$ alt grupları çözülebilirdir. İndeksleri $|G : H_i|$ indekslerini böler, dolayısıyla ikişer ikişer aralarında asaldır. Tümevarımla $G/N$ çözülebilirdir. Demek ki @thm:solv-closure gereğince $G$ çözülebilirdir.
:::

İki alt grup yetmez. $A_5$'te $A_4$ ve $D_5$ alt grupları çözülebilirdir ve indeksleri olan 5 ile 6 aralarında asaldır.

## Karşıt

::: theorem thm:schz-converse (Hall teoreminin karşıtı) {lean="none: not in Mathlib"}
$G$ sonlu bir grup olsun. $|G|$'yi bölen her $p$ asalı için, $p^a$, $p$'nin $|G|$'deki tam kuvveti olmak üzere, mertebesi $|G|/p^a$ olan bir alt grup bulunduğunu varsayın. O zaman $G$ çözülebilirdir.
:::

::: proof
$k$, $|G|$'yi bölen asalların sayısı olsun. $k$ üzerinde tümevarım kullanıyoruz. $k \le 2$ ise $|G| = p^aq^b$ olur ve Burnside teoremi, @thm:bpq-burnside, gereğince $G$ çözülebilirdir.

$k \ge 3$ olsun. $|G|$'yi bölen her $p$ asalı için $H_p$, $G$'nin bir $p$-tümleyeni, yani indeksi $p^a$ olan bir alt grubu olsun. Her $H_p$'nin çözülebilir olduğunu gösteriyoruz. Mertebesinin $k - 1$ asal böleni vardır. $q$ bunlardan biri olsun. @lem:schz-coprime-index gereğince $H_p \cap H_q$'nun $G$'deki indeksi $|G : H_p|\,|G : H_q|$'dur. Demek ki $H_p$'deki indeksi $|G : H_q|$'dur; bu, $q$'nun $|H_p|$'deki tam kuvvetidir. Böylece $H_p \cap H_q$, $H_p$'nin bir $q$-tümleyenidir. Tümevarımla $H_p$ çözülebilirdir.

Şimdi bu alt grupların üçünü alın. İndeksleri üç farklı asalın kuvvetleridir. @lem:schz-three-subgroups gereğince $G$ çözülebilirdir.
:::

::: corollary cor:schz-solvable-iff (Hall alt gruplarıyla çözülebilir gruplar) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubu için aşağıdakiler denktir.

1. $G$ çözülebilirdir.
2. $G$'nin her $\pi$ asallar kümesi için bir Hall $\pi$-alt grubu vardır.
3. $G$'nin her $p$ asalı için bir $p$-tümleyeni vardır.
:::

::: proof
@thm:schz-hall gereğince 1. madde 2. maddeyi gerektirir. Madde 3, 2. maddenin bir durumudur. @thm:schz-converse gereğince 3. madde 1. maddeyi gerektirir.
:::

Çözülebilir bir grubun tanımı normal alt gruplardan ve komütatörlerden söz eder. Madde 3 yalnızca alt grupların mertebelerinden söz eder.

::: example ex:schz-a5-gl32 (Hangi tümleyenler eksiktir?)
$A_5$ grubunun bir 5-tümleyeni olan $A_4$ vardır, ama ne 2-tümleyeni ne de 3-tümleyeni vardır, çünkü bunların mertebeleri 15 ve 20 olurdu. Mertebesi $168 = 8 \cdot 3 \cdot 7$ olan $\mathrm{GL}_3(2)$ grubunun, mertebesi 24 olan bir 7-tümleyeni ve mertebesi 21 olan bir 2-tümleyeni, yani bir Sylow 7-alt grubunun normalleyeni vardır. @ex:schz-two-classes gereğince $\{2, 3\}$ için eşlenik olmayan iki Hall alt grubu vardır, dolayısıyla @thm:schz-hall gereğince $\mathrm{GL}_3(2)$ çözülebilir değildir. @thm:schz-converse gereğince mertebesi 56 olan 3-tümleyeni eksik olmak zorundadır.
:::

Burnside teoremi olmadan yapılabilir mi? $k = 2$ için @thm:schz-converse teoreminin varsayımı yalnızca Sylow alt gruplarının var olduğunu söyler ve bu her zaman doğrudur. Demek ki teorem, Burnside teoremini bir özel durum olarak içerir ve her ispat onu yol üzerinde ispatlamak zorundadır.

::: check chk:schz-converse
1. @thm:schz-converse teoreminin ispatı, ikinci kısmında neden $k \ge 3$ koşulunu gerektirir?
2. Mertebesi $4 \cdot 9 \cdot 25 = 900$ olan bir grubun mertebeleri 36, 100 ve 225 olan alt grupları vardır. Grubun çözülebilir olduğunu gösterin.
3. $S_5$'in bir 5-tümleyeni olduğunu gösterin ve $p$-tümleyeni olmayan bütün $p$ asallarını bulun.
:::
