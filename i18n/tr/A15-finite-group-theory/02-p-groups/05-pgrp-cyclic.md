---
title: Büyük bir devirli alt grubu olan gruplar
source: content/A15-finite-group-theory/02-p-groups/05-pgrp-cyclic.md
source_hash: "9a1f6799"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi $p^n$ olan ve mertebesi $p^n$ olan bir elemanı olan bir $p$-grubu devirlidir. Mertebesi $p^{n-1}$ olan bir eleman varsa ne olur? O zaman grubu birkaç sayı betimler ve bütün olasılıkları listeleyebiliriz. Listede değişmeli olmayan dört aile vardır ve bunların üçü yalnızca $p = 2$ için vardır.

## Üç 2-grubu ailesi

$n \ge 3$ olsun ve $\langle r \rangle$ devirli ve mertebesi $2^{n-1}$ olsun. $s$, $\langle r \rangle$ üzerinde $srs^{-1} = r^u$ ile etki etmek ve $s^2$, $r$'nin bir kuvveti olmak üzere, elemanları $r^i$ ve $r^is$ olan, mertebesi $2^n$ olan gruplar arıyoruz. $z = r^{2^{n-2}}$ elemanı, $\langle r \rangle$ içinde mertebesi 2 olan tek elemandır.

::: definition def:pgrp-two-groups (Dihedral, yarı dihedral, genelleştirilmiş kuaterniyon) {lean="none: Mathlib has the first and the last family with other names, and not the second"}
$r$'nin mertebesi $2^{n-1}$ olsun ve mertebesi $2^n$ olan bir grup $r$ ve $s$ tarafından üretilsin.

- $n \ge 3$, $srs^{-1} = r^{-1}$ ve $s^2 = 1$ ise grup $D_{2^{n-1}}$ dihedral grubudur.
- $n \ge 4$, $srs^{-1} = r^{-1 + 2^{n-2}}$ ve $s^2 = 1$ ise gruba $SD_{2^n}$ **yarı dihedral grup** (semidihedral group) denir.
- $n \ge 3$, $srs^{-1} = r^{-1}$ ve $s^2 = z$ ise grup $Q_{2^n}$ **genelleştirilmiş kuaterniyon grubu**dur (generalized quaternion group).
:::

Her durumda kurallar her çarpımı belirler, çünkü $r^is \cdot r^js = r^{i + uj}s^2$'dir. Demek ki izomorfizma farkıyla böyle en çok bir grup vardır. Gruplar vardır. $u = -1$ ve $u = -1 + 2^{n-2}$ için $u^2 \equiv 1 \pmod{2^{n-1}}$'dir, çünkü ikinci durumda $n \ge 4$'tür. Demek ki mertebesi 2 olan bir grup $\langle r \rangle$ üzerinde $r \mapsto r^u$ ile etki eder ve yarı direkt çarpımlar $D_{2^{n-1}}$ ve $SD_{2^n}$'dir. $Q_{2^n}$ için mertebesi 4 olan devirli bir $\langle t \rangle$ grubu $trt^{-1} = r^{-1}$ ile etki etsin. Mertebesi $2^{n+1}$ olan yarı direkt çarpımda $zt^2$ elemanı merkezîdir ve mertebesi 2'dir. Ona göre alınan bölüm grubunda $t$'nin görüntüsünün karesi $z$'dir. $n = 3$ için genelleştirilmiş kuaterniyon grubu, $r = i$ ve $s = j$ ile, $Q_8$'dir.

::: proposition prop:pgrp-two-groups (Kareler ve merkezî seriler) {lean="none: checked by the Go tests"}
$P$, mertebesi $2^n$ olan üç gruptan biri olsun ve $u$, $srs^{-1} = r^u$ olan üs olsun.

1. Mertebesi 2 olan elemanların sayısı $D_{2^{n-1}}$ için $2^{n-1} + 1$, $SD_{2^n}$ için $2^{n-2} + 1$ ve $Q_{2^n}$ için 1'dir.
2. $Z(P) = \{1, z\}$'dir ve $i \ge 2$ için $\gamma_i(P) = \langle r^{2^{i-1}} \rangle$'dir. Demek ki $|P : P'| = 4$'tür ve $P$'nin sınıfı $n - 1$'dir.
:::

::: proof
1. $(r^is)^2 = r^i\,(sr^is^{-1})\,s^2 = r^{i(1+u)}s^2$ hesaplarız. $D_{2^{n-1}}$ için bu her zaman 1'dir, dolayısıyla $\langle r \rangle$'nin dışındaki $2^{n-1}$ elemanın hepsinin mertebesi 2'dir. $Q_{2^n}$ için her zaman $z$'dir, dolayısıyla bu elemanların mertebesi 4'tür. $SD_{2^n}$ için $r^{i2^{n-2}} = z^i$'dir. Demek ki $i$'si çift sayı olan elemanların mertebesi 2, $i$'si tek sayı olanların mertebesi 4'tür. Her durumda $\langle r \rangle$'nin $z$ elemanını ekleyin.

2. Üç grup için de $u - 1$ sayısı, tek sayı olan bir sayının $2$ katıdır. Bir $r^i$ elemanı ancak ve ancak $i(u-1)$, $2^{n-1}$'in bir katıysa, yani ancak ve ancak $r^i \in \{1, z\}$ ise $s$ ile değişmelidir. $r^is$ elemanı $r$ ile değişmeli değildir. Demek ki $Z(P) = \{1, z\}$'dir. Sonra $[s, r^k] = r^{(u-1)k}$'dir. $A_k = \langle r^{2^k} \rangle$ alt grubu için bu $[P, A_k] = A_{k+1}$ verir. $P/A_1$ bölüm grubu, orada birbiriyle değişmeli olan $r$ ve $s$ tarafından üretilir. Demek ki $\gamma_2 = P' \le A_1$'dir ve $[s, r]$, $A_1$'i üretir. O zaman $\gamma_i = A_{i-1}$ tümevarımla çıkar. İlk aşikâr terim $A_{n-1} = \gamma_n$'dir.
:::

@fig:pgrp-involutions, 16 mertebesi için kareleri gösterir. Bu, üç grubu birbirinden ayırmanın en hızlı yoludur. @fig:pgrp-cyclic iki üretecin nasıl etki ettiğini gösterir.

::: figure fig:pgrp-involutions {fig=a15-pgrp-involutions width=0.95}
Mertebesi 16 olan üç grupta kareler. Her nokta bir elemandır. Üst satırda $i = 0, \dots, 7$ için $r^is$ elemanları vardır ve bir ok bir elemandan karesine gider. Kare 1 ya da $z = r^4$'tür. $D_8$'de sekiz okun hepsi 1'de biter, $SD_{16}$'da dördü 1'de biter, $Q_{16}$'da ise hiçbiri 1'de bitmez.
:::

::: figure fig:pgrp-cyclic {fig=a15-pgrp-cyclic width=1}
Üç grubun $r$ ve $s$ üreteçleri için Cayley çizgeleri. Dış halkada $r$'nin kuvvetleri, iç halkada $r^is$ elemanları vardır ve her biri $r^i$'nin yanındadır. Düz bir ok $r$ ile sağdan çarpma, kesikli bir çizgi ya da ok $s$ ile sağdan çarpmadır. İç halkayı dolaşırken $r$, $D_8$ ve $Q_{16}$'da bir adım geri, $SD_{16}$'da üç adım ileri gider. $D_8$ ve $SD_{16}$'da $s$ ile iki adım başlangıca döner. $Q_{16}$'da iki adım gri oklarla karşı tarafa götürür ve dört adım başlangıca döner.
:::

## Sınıflandırma

Her asal için bir aile daha vardır. Tek sayı olan $p$ için $n \ge 3$, $p = 2$ için $n \ge 4$ olsun. $1 + p^{n-2}$ sayısının $p^{n-1}$ modülünde mertebesi $p$'dir. Demek ki şu yarı direkt çarpım vardır:
$$
M_{p^n} = \langle r \rangle \rtimes \langle s \rangle, \qquad r^{p^{n-1}} = s^p = 1, \qquad srs^{-1} = r^{1 + p^{n-2}} .
$$ {#eq:pgrp-modular}
@ex:pgrp-look-alike içindeki, mertebesi 16 olan $M$ grubu $M_{16}$'dır. $n = 3$ ve tek sayı olan $p$ için, @prop:cls-p-cubed içindeki, mertebesi $p^3$ olan ve değişmeli olmayan ikinci grubu elde ederiz.

::: theorem thm:pgrp-cyclic-maximal (İndeksi p olan devirli alt gruplar) {lean="none: not in Mathlib"}
$P$, indeksi $p$ olan devirli bir alt grubu olan, mertebesi $p^n$ olan bir grup olsun. O zaman $P$, aşağıdaki gruplardan tam olarak birine izomorftur.

1. $\mathbb{Z}/p^n$ ya da $n \ge 2$ ile $\mathbb{Z}/p^{n-1} \times \mathbb{Z}/p$.
2. $M_{p^n}$; tek sayı olan $p$ için $n \ge 3$, $p = 2$ için $n \ge 4$.
3. $p = 2$ için: $n \ge 3$ ile $D_{2^{n-1}}$, $n \ge 4$ ile $SD_{2^n}$ ya da $n \ge 3$ ile $Q_{2^n}$.
:::

::: proof
Planın üç adımı vardır. Önce devirli alt grup üzerindeki bütün olanaklı etkileri buluruz. Sonra onun dışındaki elemanı olabildiğince iyi seçeriz. Sonunda grupların birbirinden farklı olduğunu kontrol ederiz.

$P$ değişmeliyse @thm:fab-structure 1. maddedeki iki grubu verir, çünkü $P$'nin üssü en az $p^{n-1}$'dir. Şimdi $P$'nin değişmeli olmadığını, dolayısıyla $n \ge 3$ olduğunu varsayalım. $A = \langle r \rangle$ devirli ve mertebesi $p^{n-1}$ olsun. @lem:pgrp-basic gereğince normaldir. $A$'nın dışında $t \in P$ alın ve $trt^{-1} = r^u$ olsun. $t$, $r$ ile değişmeli olsaydı $P = A\langle t \rangle$ değişmeli olurdu. Demek ki $u \not\equiv 1$'dir, ama $t^p \in A$ olduğundan $u^p \equiv 1 \pmod{p^{n-1}}$'dir.

*Adım 1, tek sayı olan $p$.* $u \equiv u^p \equiv 1 \pmod p$ olduğundan, $j \ge 1$ ve $v$, $p$ ile aralarında asal olmak üzere $u = 1 + p^jv$ yazabiliriz. O zaman
$$
u^p = 1 + p \cdot p^jv + \binom p2 p^{2j}v^2 + \dots + p^{pj}v^p .
$$
$p$ tek sayı olduğundan ikinciden sonraki bütün terimler $p^{j+2}$'nin katlarıdır. Demek ki $u^p - 1$'i bölen en büyük $p$ kuvveti $p^{j+1}$'dir ve $j + 1 \ge n - 1$ olur. $u \not\equiv 1$ olduğundan $j = n - 2$ elde ederiz. Demek ki $u \equiv 1 + vp^{n-2}$'dir. Bir $t^k$ kuvveti $u^k \equiv 1 + kvp^{n-2}$ ile etki eder. $kv \equiv 1 \pmod p$ olan bir $k$ seçin ve $t$'nin yerine $t^k$ koyun. O zaman $u = 1 + p^{n-2}$ olur.

*Adım 1, $p = 2$.* Şimdi $(u - 1)(u + 1)$, $2^{n-1}$'in bir katıdır ve çift sayı olan iki çarpandan biri 4'e bölünmez. Demek ki öbürü $2^{n-2}$'nin bir katıdır ve $u \equiv \pm 1 \pmod{2^{n-2}}$ olur. $2^{n-1}$ modülünde olanaklı değerler $-1$, $1 + 2^{n-2}$ ve $-1 + 2^{n-2}$'dir. $n = 3$ için son ikisi $-1$ ve $1$'dir, dolayısıyla yalnızca $u = -1$ kalır.

*Adım 2.* $t^p$ elemanı $A$'dadır ve $t$ ile değişmelidir. Bir $r^i$ kuvveti ancak ve ancak $i(u - 1) \equiv 0 \pmod{p^{n-1}}$ ise $t$ ile değişmelidir.

$u = 1 + p^{n-2}$ olsun ve $p = 2$ ise $n \ge 4$ olsun. O zaman $i$, $p$'nin bir katıdır, dolayısıyla bir $b$ için $t^p = r^{pb}$ olur. $s = r^jt$'nin mertebesi $p$ olacak biçimde bir $j$ arıyoruz. Bütün komütatörler, merkezî olan $r^{p^{n-2}}$'nin kuvvetleridir, bu yüzden $P$'nin sınıfı 2'dir ve @prop:pgrp-class-two şunu verir:
$$
(r^jt)^p = r^{jp}\,t^p\,[t, r^j]^{p(p-1)/2} = r^{p(j + b)}\,r^{jp^{n-2}p(p-1)/2} .
$$
Tek sayı olan $p$ için son çarpan 1'dir ve $j = -b$ bir çözümdür. $p = 2$ için üs $2\bigl(j(1 + 2^{n-3}) + b\bigr)$'dir. $1 + 2^{n-3}$ tek sayı olduğundan bir $j$, parantezi $2^{n-2}$'ye bölünür yapar. Demek ki $s$ vardır. $A$ üzerinde $t$ gibi etki eder ve $P \cong M_{p^n}$ olur.

$p = 2$ ve $u = -1$ olsun. O zaman $r^i$ yalnızca $r^i \in \{1, z\}$ için $t$ ile değişmelidir. Demek ki ya $t^2 = 1$'dir ve $P$ dihedraldir, ya da $t^2 = z$'dir ve $P$ genelleştirilmiş kuaterniyondur.

$p = 2$, $n \ge 4$ ve $u = -1 + 2^{n-2}$ olsun. O zaman $u - 1$, tek sayı olan bir sayının $2$ katıdır, dolayısıyla yine $t^2 \in \{1, z\}$ olur. $t^2 = z$ ise $(rt)^2 = r^{1 + u}t^2 = r^{2^{n-2}}z = 1$'dir ve $t$'nin yerine $rt$ koyarız. Demek ki $P \cong SD_{2^n}$ olur.

*Adım 3.* $M_{p^n}$'nin komütatör alt grubunun mertebesi $p$'dir, dolayısıyla ona göre bölüm grubunun mertebesi $p^{n-1}$'dir. $p = 2$ ve $n \ge 4$ için bu en az 8'dir, ama 3. maddedeki gruplar için bölüm grubunun mertebesi 4'tür. Mertebeleri aynı olan 3. maddedeki grupların, @prop:pgrp-two-groups gereğince, mertebesi 2 olan elemanlarının sayıları farklıdır.
:::

::: example ex:pgrp-four-groups (Mertebesi 16 olan dört grup)
16 mertebesi için teorem, değişmeli olmayan dört grup verir. Tablo her mertebeden elemanları sayar.

| grup | mertebe 2 | mertebe 4 | mertebe 8 | merkez | komütatör alt grubu |
| --- | --- | --- | --- | --- | --- |
| $M_{16}$ | 3 | 4 | 8 | $\langle r^2 \rangle$ | $\langle r^4 \rangle$ |
| $D_8$ | 9 | 2 | 4 | $\langle r^4 \rangle$ | $\langle r^2 \rangle$ |
| $SD_{16}$ | 5 | 6 | 4 | $\langle r^4 \rangle$ | $\langle r^2 \rangle$ |
| $Q_{16}$ | 1 | 10 | 4 | $\langle r^4 \rangle$ | $\langle r^2 \rangle$ |

Maksimal alt gruplar, $SD_{16}$'nın öbür ikisinin arasında bulunduğunu gösterir. $\langle r \rangle$'nin yanında iki tane daha vardır: $\langle r^2, s \rangle$ ve $\langle r^2, rs \rangle$. $D_8$'de ikisi de $D_4$'e, $Q_{16}$'da ikisi de $Q_8$'e izomorftur. $SD_{16}$'da birincisi $D_4$, ikincisi $Q_8$'dir.
:::

## Az sayıda küçük alt grup

$P$'nin $E \cong \mathbb{Z}/p \times \mathbb{Z}/p$ olan normal bir $E$ alt grubu varsa $P$'nin onun üzerindeki etkisi incelenebilir. Pek çok ispat böyle başlar. Sıradaki lemma hangi grupların dışarıda kaldığını söyler.

::: lemma lem:pgrp-no-rank-two (Rankı iki olan normal alt grup yok) {lean="none: not in Mathlib"}
Bir $P$ $p$-grubu için aşağıdakiler denktir.

1. $P$'nin her değişmeli normal alt grubu devirlidir.
2. $P$'nin $\mathbb{Z}/p \times \mathbb{Z}/p$'ye izomorf hiçbir normal alt grubu yoktur.
3. $P$ devirlidir ya da $p = 2$'dir ve $P$, $n \ge 4$ ile $D_{2^{n-1}}$ veya $SD_{2^n}$, ya da $n \ge 3$ ile $Q_{2^n}$'dir.
:::

::: proof
*2'den 1'e.* $A$, devirli olmayan bir değişmeli normal alt grup olsun. $a^p = 1$ olan $a \in A$ elemanları $A$'nın karakteristik bir alt grubunu oluşturur. Bu alt grup elemanter değişmelidir, $P$'de normaldir ve @thm:fab-structure gereğince mertebesi en az $p^2$'dir. @lem:pgrp-basic gereğince, $P$'nin mertebesi $p^2$ olan ve $\mathbb{Z}/p \times \mathbb{Z}/p$'ye izomorf olan normal bir alt grubunu içerir.

*3'ten 2'ye.* Devirli bir grubun ve $Q_{2^n}$'nin mertebesi $p$ olan yalnızca bir alt grubu vardır. $P$, $n \ge 4$ ile $D_{2^{n-1}}$ ya da $SD_{2^n}$ olsun ve $V$, $V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ olan normal bir alt grup olsun. O zaman $V$ bir $t = r^is$ elemanı içerir. $(rtr^{-1})t^{-1} = [r, t] = r^{1-u}$'yu da içerir. Ama $1 - u$, tek sayı olan bir sayının 2 katıdır, dolayısıyla bu elemanın mertebesi $2^{n-2} \ge 4$'tür. Bu bir çelişkidir.

*1'den 3'e.* $A = \langle r \rangle$, değişmeli normal alt gruplar arasında maksimal olsun ve $|A| = p^a$ olsun. @thm:pgrp-self-centralizing gereğince $C_P(A) = A$'dır. Demek ki $P/A$, $p^a$ modülündeki tersinir elemanların bir $U$ grubuna izomorftur; burada $u \in U$, $r \mapsto r^u$ dönüşümüne karşılık gelir. $P = A$ ise $P$ devirlidir. $P \ne A$ olduğunu varsayalım. $U$ grubu değişmelidir, bu yüzden $A$ ile $P$ arasındaki her alt grup $P$'de normaldir.

$u \in U$'nun mertebesi $p$ olsun ve $B$, $A$ ile $P$ arasında, $B/A$'yı $u$'nun ürettiği alt grup olsun. $B$ grubu değişmeli değildir ve indeksi $p$ olan devirli bir alt grubu vardır, bu yüzden ona @thm:pgrp-cyclic-maximal uygulanır. $B$'nin $M_{p^{a+1}}$ olmadığını gösterelim. Üreteçleri $r$ ve $s$ olan bu grupta $x^p = 1$ olan elemanlar, son ispattaki formül gereğince, $i$ sayısı $p^{a-1}$'in bir katı olan $r^is^j$'lerdir. Bunlardan $p^2$ tane vardır ve $\mathbb{Z}/p \times \mathbb{Z}/p$'ye izomorf bir alt grup oluştururlar. Bu alt grup $B$'de karakteristiktir, dolayısıyla $P$'de normaldir; bu, varsayıma aykırıdır.

Demek ki $p = 2$'dir. Son ispatın birinci adımı gereğince $u$ elemanı $2^a$ modülünde $-1$ ya da $-1 + 2^{a-1}$'dir ve $a \ge 3$ iken hiçbir zaman $1 + 2^{a-1}$ değildir. $U$'nun mertebesi 2 ise $P = B$, $D_{2^{n-1}}$, $SD_{2^n}$ ve $Q_{2^n}$ gruplarından biridir. $D_4$ grubunun $\mathbb{Z}/2 \times \mathbb{Z}/2$'ye izomorf normal bir alt grubu vardır, dolayısıyla dihedral durumda $n \ge 4$'tür.

Geriye $|U| \ge 4$ olamayacağını göstermek kalır. O zaman $a \ge 3$ olurdu. $U$'nun mertebesi 2 olan iki elemanı varsa bunlar $-1$ ve $-1 + 2^{a-1}$'dir ve çarpımları, izin verilmeyen $1 - 2^{a-1} \equiv 1 + 2^{a-1}$'dir. $U$'nun mertebesi 2 olan yalnızca bir elemanı varsa mertebesi 4 olan bir $v$ elemanı vardır ve $v^2$, $-1$ ya da $-1 + 2^{a-1}$'dir. Ama tek sayı olan bir sayının karesi 4 modülünde 1'e denktir, bu sayılar ise değildir.
:::

::: theorem thm:pgrp-unique-subgroup (Mertebesi p olan tek alt grup) {lean="none: not in Mathlib"}
Bir $P \ne 1$ $p$-grubunun ancak ve ancak devirliyse ya da $p = 2$ ve $P$ genelleştirilmiş bir kuaterniyon grubuysa mertebesi $p$ olan tam olarak bir alt grubu vardır.
:::

::: proof
Devirli grupların ve @prop:pgrp-two-groups gereğince $Q_{2^n}$ gruplarının mertebesi $p$ olan yalnızca bir alt grubu vardır. Tersine, $P$'nin yalnızca bir tane olsun. $\mathbb{Z}/p \times \mathbb{Z}/p$ grubunun mertebesi $p$ olan $p + 1$ alt grubu vardır, bu yüzden $P$ onu içermez. @lem:pgrp-no-rank-two gereğince $P$ devirlidir ya da listedeki 2-gruplarından biridir. $D_{2^{n-1}}$ ve $SD_{2^n}$ gruplarının mertebesi 2 olan birden çok elemanı vardır, dolayısıyla yalnızca $Q_{2^n}$ kalır.
:::

Bu teorem Bölüm 6'da geri gelir. Orada bir grup bir başkası üzerinde, 1'den başka hiçbir elemanı 1'den farklı bir elemanı sabit bırakmayacak biçimde etki eder. Böyle bir grup $\mathbb{Z}/p \times \mathbb{Z}/p$'yi içeremez. Demek ki Sylow alt grupları devirli ya da genelleştirilmiş kuaterniyondur.

::: check chk:pgrp-cyclic
1. $\langle r, t \mid r^8 = 1, \ t^2 = r^2, \ trt^{-1} = r^5 \rangle$, @thm:pgrp-cyclic-maximal içindeki hangi gruptur?
2. $Z$ merkez olmak üzere $n \ge 4$ için $D_{2^{n-1}}/Z$, $SD_{2^n}/Z$ ve $Q_{2^n}/Z$'nin birbirine izomorf olduğunu gösterin. Bu hangi gruptur?
3. $SD_{2^n}$, hangi $n$'ler için, mertebesi $2^{n-1}$ olan ve devirli olmayan değişmeli bir alt grup içerir?
:::
