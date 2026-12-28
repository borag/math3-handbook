---
title: Maksimal sınıf
source: content/A15-finite-group-theory/02-p-groups/08-pgrp-maximal-class.md
source_hash: "dc86f963"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son kısımdaki grupların çoğunun sınıfı 2'dir. Şimdi karşı uca bakıyoruz: alt merkezî serisi olabildiğince uzun olan gruplara. Bunlardan az sayıda vardır ve $p = 2$ için hepsini zaten biliyoruz.

## Seri ne kadar uzun olabilir?

$P$'nin mertebesi, $n \ge 2$ olmak üzere $p^n$ ve sınıfı $c$ olsun. $P' \le \Phi(P)$ olduğundan, $P$ devirli olmadıkça $P/P'$ bölüm grubu devirli değildir. Demek ki $|P : P'| \ge p^2$'dir. Öbür $\gamma_2 > \gamma_3 > \dots > \gamma_{c+1} = 1$ adımlarının her birinin indeksi en az $p$'dir. Dolayısıyla $n \ge 2 + (c - 1)$ ve $c \le n - 1$ olur.

::: definition def:pgrp-maximal-class (Maksimal sınıf, eş sınıf) {lean="none: not in Mathlib"}
$P$, mertebesi $n \ge 2$ olmak üzere $p^n$ ve sınıfı $c$ olan bir grup olsun. $n - c$ sayısına $P$'nin **eş sınıf**ı (coclass) denir. $n \ge 3$ ve $c = n - 1$ ise $P$'ye **maksimal sınıflı p-grubu** (p-group of maximal class) denir.
:::

Demek ki maksimal sınıflı bir grubun eş sınıfı 1'dir, $|P : P'| = p^2$'dir ve alt merkezî serisinin öbür bütün adımlarının indeksi $p$'dir. Bu, az serbestlik bırakır. $N$, indeksi $i \ge 2$ olmak üzere $p^i$ olan normal bir alt grupsa $P/N$'nin sınıfı en çok $i - 1$'dir, dolayısıyla $\gamma_i(P) \le N$ olur. İkisinin de indeksi $p^i$'dir, dolayısıyla $N = \gamma_i(P)$'dir. Maksimal sınıflı bir grupta, $p^{n-2}$'ye kadar her mertebeden yalnızca bir normal alt grup vardır. @fig:pgrp-class, 32 mertebesi için üç sınıfı karşılaştırır.

::: figure fig:pgrp-class {fig=a15-pgrp-class width=0.95}
Mertebesi 32 olan üç grubun alt merkezî serisi. Her düzey, mertebede 2 çarpanıdır. Maksimal sınıflı bir grup olan $D_{16}$'da ilk adım iki düzey, öbür her adım bir düzeydir, dolayısıyla sınıf 4'tür. $D_8 \times \mathbb{Z}/2$ grubunun sınıfı 3'tür. $M_{32}$ grubunun sınıfı 2'dir ve ilk adımı dört düzeydir.
:::

@prop:pgrp-two-groups gereğince $D_{2^{n-1}}$, $SD_{2^n}$ ve $Q_{2^n}$ grupları maksimal sınıflıdır. Sıradaki teorem, karşıtından daha fazlasını söyler. Serinin ilk adımı her şeyi belirler.

::: theorem thm:pgrp-maximal-class (Küçük bir değişmeli bölüm grubu olan 2-grupları) {lean="none: not in Mathlib"}
$P$, $|P : P'| = 4$ olan, değişmeli olmayan bir 2-grubu olsun. O zaman $P$ dihedral, yarı dihedral ya da genelleştirilmiş kuaterniyondur. Özellikle maksimal sınıflı bütün 2-grupları bunlardır.
:::

::: proof
Plan, $|P|$ üzerine tümevarımdır. Mertebesi 2 olan merkezî bir alt gruba göre bölüm grubu listededir, dolayısıyla büyük bir devirli alt grubu vardır. Bu alt grubu $P$'ye kaldırırız. $|P| = 8$ ise @thm:pgrp-cyclic-maximal gereğince $P$, $D_4$ ya da $Q_8$'dir, çünkü mertebesi 8 olan ve değişmeli olmayan bir grubun mertebesi 4 olan bir elemanı vardır.

$|P| = 2^n$ ve $n \ge 4$ olsun. Alt merkezî serinin aşikâr olmayan son terimi merkezîdir. $Z_0$, onun mertebesi 2 olan bir alt grubu olsun. O zaman $Z_0 \le P'$'dür, dolayısıyla $P/Z_0$'ın komütatör alt grubu $P'/Z_0$'dır ve indeksi 4'tür. $|P/Z_0| \ge 8$ olduğundan $P/Z_0$ grubu değişmeli değildir. Tümevarımla dihedral, yarı dihedral ya da genelleştirilmiş kuaterniyondur. Demek ki indeksi 2 olan devirli bir alt grubu vardır ve $A$ bunun $P$ içindeki ters görüntüsü olsun. Demek ki $|P : A| = 2$'dir. $A/Z_0$ devirli ve $Z_0$ merkezî olduğundan $A$ değişmelidir.

*$A$ grubu devirlidir.* Devirli olmadığını varsayalım ve $rZ_0$, $A/Z_0$'ı üretsin. O zaman $A = Z_0 \times \langle r \rangle$ olur ve $r$'nin mertebesi $2^{n-2} \ge 4$'tür. $t \in P$, $A$'nın dışında bir eleman olsun. $f : A \to A$, $a \mapsto [t, a] = (tat^{-1})a^{-1}$ dönüşümü, $A$ değişmeli ve normal olduğundan bir homomorfizmadır. Çekirdeği $C_A(t)$'dir. $B$ görüntüsü $P'$'nün içindedir. $tf(a)t^{-1} = f(tat^{-1})$'dir, dolayısıyla $B$, $P = A\langle t \rangle$'de normaldir. $P/B$'de $t$ elemanı $A$ ile değişmelidir, dolayısıyla $P/B$ değişmelidir. Demek ki $B = P'$ ve
$$
|C_A(t)| = |A|/|P'| = 2^{n-1}/2^{n-2} = 2 .
$$
Dolayısıyla $C_A(t) = Z_0$'dır. $A$'nın elemanlarının kareleri, $A$'da karakteristik olan $\langle r^2 \rangle \ne 1$ grubunu oluşturur. Demek ki bu grup $P$'de normaldir ve mertebesi 2 olan tek elemanı $y$, $P$'de merkezîdir. Bu, $y \in C_A(t) = Z_0$ verir. Ama $y \in \langle r \rangle$ ve $\langle r \rangle \cap Z_0 = 1$'dir; bu bir çelişkidir.

Demek ki $P$, indeksi 2 olan devirli bir alt grubu olan ve değişmeli olmayan bir gruptur. @thm:pgrp-cyclic-maximal gereğince üç gruptan biri ya da $M_{2^n}$'dir. Son durum dışlanır, çünkü $|M_{2^n} : M_{2^n}'| = 2^{n-1} \ge 8$'dir.
:::

İspatta, indeksi $p$ olan değişmeli bir alt grubu olan gruplar için $|P| = p|P'||Z(P)|$ veren hesabın aynısı kullanılır, bkz. @exr:pgrp-abelian-index-p. Tek sayı olan $p$ için çok daha fazla maksimal sınıflı grup vardır. @exr:pgrp-sylow-p-squared gereğince $S_{p^2}$'nin Sylow $p$-alt grubu bunlardan biridir. Blackburn bunları 1958'de inceledi [@blackburn1958].

## Mertebesi 16 olan on dört grup

Artık mertebesi 16 olan bütün grupları ayırmaya yetecek kadar değişmezimiz vardır. Tablo bunları sınıfa ve $d(P)$'ye göre sıralar. Son sütunlar mertebesi 2, 4, 8 ve 16 olan elemanların sayısını verir.

| Grup | Sınıf | $d(P)$ | 2 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}/16$ | 1 | 1 | 1 | 2 | 4 | 8 |
| $\mathbb{Z}/8 \times \mathbb{Z}/2$ | 1 | 2 | 3 | 4 | 8 | 0 |
| $\mathbb{Z}/4 \times \mathbb{Z}/4$ | 1 | 2 | 3 | 12 | 0 | 0 |
| $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ | 1 | 3 | 7 | 8 | 0 | 0 |
| $(\mathbb{Z}/2)^4$ | 1 | 4 | 15 | 0 | 0 | 0 |
| $D_4 \times \mathbb{Z}/2$ | 2 | 3 | 11 | 4 | 0 | 0 |
| $Q_8 \times \mathbb{Z}/2$ | 2 | 3 | 3 | 12 | 0 | 0 |
| $D_4 \circ \mathbb{Z}/4$ | 2 | 3 | 7 | 8 | 0 | 0 |
| $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$ | 2 | 2 | 3 | 12 | 0 | 0 |
| $M_{16}$ | 2 | 2 | 3 | 4 | 8 | 0 |
| $(\mathbb{Z}/2)^2 \rtimes \mathbb{Z}/4$ | 2 | 2 | 7 | 8 | 0 | 0 |
| $D_8$ | 3 | 2 | 9 | 2 | 4 | 0 |
| $SD_{16}$ | 3 | 2 | 5 | 6 | 4 | 0 |
| $Q_{16}$ | 3 | 2 | 1 | 10 | 4 | 0 |

$D_4 \circ \mathbb{Z}/4$'te $\mathbb{Z}/4$'ün mertebesi 2 olan alt grubu $Z(D_4)$'e yapıştırılır. $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$'te bir üreteç $r \mapsto r^{-1}$ ile etki eder. $(\mathbb{Z}/2)^2 \rtimes \mathbb{Z}/4$'te bir üreteç iki taban vektörünün yerlerini değiştirir. Hiçbir iki satır aynı değildir, dolayısıyla 14 grup ikişer ikişer farklıdır. Bu bölümün Go paketi hepsini kurar ve tabloyu kontrol eder. Başka grup olmadığını göstermek sonlu bir hesaptır ve onu burada yapmıyoruz [@besche2002].

## Eş sınıf

Maksimal sınıflı grupların eş sınıfı 1'dir. Ya sabit bir $r$ eş sınıfı için ne olur? $p = 2$ ve $r = 1$ için, mertebesi ne olursa olsun, her grubun indeksi 2 olan devirli bir alt grubu vardır. Leedham-Green ve Newman 1980'de, her sabit eş sınıf için grupların, sınırlı bir parça dışında, şimdi kesinleştireceğimiz bir anlamda değişmeli olduğunu öne sürdü [@leedhamgreennewman1980]. Bu sanı artık bir teoremdir; 1994'te Leedham-Green ve Shalev tarafından ispatlandı [@leedhamgreen1994; @shalev1994].

Öyle bir $f(p, r)$ fonksiyonu vardır ki eş sınıfı $r$ olan her $P$ $p$-grubunun, sınıfı en çok 2 ve $|P : N| \le f(p, r)$ olan normal bir $N$ alt grubu vardır. $p = 2$ için $N$ alt grubu değişmeli seçilebilir.

Bunu burada ispatlamıyoruz. Mertebesi büyük, eş sınıfı küçük olan bir $p$-grubunun, üstünde sınırlı bir parça bulunan, değişmeli bir gruba yakın olduğunu söyler. Demek ki iki sayı, $n$ ve $c$, $p$-gruplarının dünyasını böler. $n - c$'nin küçük olduğu yerde bir yapı teorisi vardır. $c$'nin küçük ve $n$'nin büyük olduğu yerde o kadar çok grup vardır ki yalnızca sayılabilirler.

::: check chk:pgrp-maximal-class
1. $\mathbb{Z}/p^n$'nin ve mertebesi $p^{1+2n}$ olan ekstra özel bir grubun eş sınıfı kaçtır?
2. Bir $P$ 2-grubunda $P/P' \cong \mathbb{Z}/2 \times \mathbb{Z}/2$'dir ve mertebesi 2 olan tam olarak beş eleman vardır. Hangi gruplar olanaklıdır?
3. Mertebesi $2^n$ olan maksimal sınıflı bir 2-grubunun kaç normal alt grubu vardır?
:::
