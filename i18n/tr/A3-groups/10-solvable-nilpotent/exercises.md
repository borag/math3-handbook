---
title: Alıştırmalar
source: content/A3-groups/10-solvable-nilpotent/exercises.md
source_hash: "0d13e354"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:solv-derived-small {level=1}
$S_3$, $D_4$ ve $Q_8$ gruplarının türetilmiş serisini bulun. Her grup için terimlerin mertebelerini ve türetilmiş uzunluğu verin.
:::

::: exercise exr:solv-which-solvable {level=1}
Aşağıdaki gruplardan hangileri çözülebilirdir? Her biri için bir gerekçe verin.

1. $\mathbb{Z}/7 \times S_4$.
2. $S_3 \times A_5$.
3. $D_{10}$.
4. $\mathrm{GL}_2(\mathbb{F}_2)$.
5. $A_6$.
:::

::: exercise exr:solv-central-d4 {level=1}
$D_4$ grubunun alt merkezî serisini ve üst merkezî serisini bulun. İkisinin de aynı alt grupları kullandığını kontrol edin ve $D_4$ grubunun sınıfını bulun.
:::

::: exercise exr:solv-abelian-class {level=1}
Bir grubun ancak ve ancak değişmeli ise nilpotentlik sınıfının en çok 1 olduğunu gösterin. Hangi grupların sınıfı 0'dır?
:::

::: exercise exr:solv-dihedral {level=2}
Her $n \geq 3$ için $D_n' = \langle r^2 \rangle$ olduğunu gösterin. $n$ tek sayı olduğunda ve $n$ çift sayı olduğunda $D_n'$ grubunun mertebesini bulun ve $D_n$ grubunun türetilmiş uzunluğunun 2 olduğunu gösterin.
:::

::: exercise exr:solv-p2q {level=2}
1. @cor:solv-pq sonucunu kullanarak mertebesi 12, 18, 20 ya da 45 olan her grubun çözülebilir olduğunu gösterin.
2. $\mathbb{Z}/12$, $D_6$ ve $A_4$ gruplarının her biri için hangi Sylow alt gruplarının normal olduğunu söyleyin.
:::

::: exercise exr:solv-s4-series {level=2}
$S_4$ grubunun türetilmiş serisini elle bulun.

1. $[(1\ 2), (1\ 3)]$ elemanının bir 3-devir olduğunu gösterin ve $S_4' \supseteq A_4$ olduğu sonucuna varın. $S_4' \subseteq A_4$ neden doğrudur?
2. $[(1\ 2\ 3), (1\ 2\ 4)] \in V$ olduğunu gösterin ve $A_4' = V$ olduğu sonucuna varın.
:::

::: exercise exr:solv-heisenberg-class {level=2}
$H_p$, @eq:solv-heisenberg çarpımıyla tanımlanan, $p$ modülündeki Heisenberg grubu olsun.

1. $n \geq 1$ için $(a, b, c)^n = (na, \; nb + \tbinom{n}{2} ac, \; nc)$ olduğunu gösterin.
2. $p$ tek sayı ise $e$ dışındaki her elemanın mertebesinin $p$ olduğunu gösterin.
3. $H_2$ grubunun mertebesi 4 olan bir elemanı olduğunu gösterin. $H_2$ mertebesi 8 olan hangi gruptur?
:::

::: exercise exr:solv-upper-d8 {level=2}
$D_8$, düzgün sekizgenin simetri grubu olsun. Mertebesi 8 olan $r$ dönmesi ve bir $s$ yansıması verilmiş olsun.

1. $Z(D_8) = \{e, r^4\}$ olduğunu gösterin.
2. $Z_2$ ve $Z_3$ gruplarını bulun ve $Z_3 = D_8$ olduğunu kontrol edin.
3. @ex:solv-dihedral içindeki alt merkezî seriyle karşılaştırın.
:::

::: exercise exr:solv-generate-s5 {level=2}
$S_5$ içinde $\sigma$ bir 5-devir, $\tau$ bir transpozisyon olsun.

1. $\sigma$'nın bir kuvvetinin, $\tau$'nun bir noktasını diğerine gönderen bir 5-devir olduğunu gösterin. Bu kuvvet $(1\ 2\ 3\ 4\ 5)$ ve $\tau = (1\ 2)$ olacak biçimde noktaları yeniden adlandırın.
2. @exr:alt-two-generators sonucunu kullanarak $\sigma$ ve $\tau$ elemanlarının $S_5$ grubunu ürettiği sonucuna varın.
3. $(1\ 2\ 3\ 4)$ ve $(1\ 3)$ elemanlarının $S_4$ grubunu üretmediğini gösterin. Akıl yürütmenin hangi kısmı çöker?
:::

::: exercise exr:solv-compute {level=2 compute=true}
@alg:solv-derived-series içindeki `solvable` paketini kullanın.

1. $(1\ 2\ 3\ 4\ 5)$ ve $(1\ 2\ 4\ 3)$ elemanlarının ürettiği grubun türetilmiş serisini ve alt merkezî serisini bulun. Grup çözülebilir mi? Nilpotent mi?
2. Aynısını $(1\ 2\ 3\ 4\ 5\ 6\ 7)$ ve $(1\ 2\ 4)(3\ 6\ 5)$ elemanlarının ürettiği grup için yapın.
3. $(1\ 2\ 3)$, $(2\ 3\ 4)$ ve $(3\ 4\ 5)$ 3-devirlerinin, komütatör alt grubuna eşit bir grup ürettiğini programla gösterin. Bu hangi gruptur?
:::

::: exercise exr:solv-series-proof {level=3}
Bu alıştırma, @thm:solv-closure teoreminin 1. ve 2. maddelerini türetilmiş seri yerine herhangi bir seriyle ispatlar. $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$, çarpanları değişmeli olan bir alt normal seri olsun.

1. $H$, $G$ grubunun bir alt grubu olsun. $H \cap G_{i+1}$ alt grubunun $H \cap G_i$ içinde normal olduğunu ve $(H \cap G_i)/(H \cap G_{i+1})$ bölüm grubunun $G_i/G_{i+1}$ grubunun bir alt grubuna izomorf olduğunu gösterin. Birinci izomorfizma teoremini (@thm:hom-first-isomorphism) kullanın.
2. $N$, $G$ grubunun bir normal alt grubu olsun. $G_i N / N$ görüntülerinin, çarpanları $G_i/G_{i+1}$ gruplarının bölüm grupları olan, $G/N$ grubunun bir alt normal serisini oluşturduğunu gösterin.
:::

::: exercise exr:solv-order-p-cubed {level=3}
$G$, $p$ asal olmak üzere mertebesi $p^3$ olan değişmeli olmayan bir grup olsun.

1. $|Z(G)| = p$ olduğunu gösterin. @prop:act-p-group-center ve @exr:hom-center-cyclic-quotient sonuçlarını kullanın.
2. $G' = Z(G)$ olduğunu gösterin ve $G$ grubunun sınıfının 2 olduğu sonucuna varın.
3. Bunu $D_4$, $Q_8$ ve $H_p$ Heisenberg grubu için kontrol edin.
:::

::: exercise exr:solv-maximal-normal {level=3}
$G$ sonlu bir nilpotent grup olsun ve $M$ bir maksimal alt grup olsun: $M \neq G$ ve $M$ ile $G$ arasında kesin olarak yer alan bir alt grup yoktur.

1. @prop:solv-normalizers-grow sonucunu kullanarak $M$ alt grubunun $G$ içinde normal olduğunu gösterin.
2. $G/M$ grubunun mertebesinin asal olduğunu gösterin.
3. $S_3$ grubunda normal olmayan bir maksimal alt grup bulun.
:::

::: exercise exr:solv-every-order {level=3}
$G$ sonlu bir nilpotent grup olsun ve $d$, $|G|$ sayısını bölsün. $G$ grubunun mertebesi $d$ olan bir alt grubu olduğunu gösterin. @thm:solv-finite-nilpotent ve @prop:jh-p-group-series sonuçlarını kullanın. Çözülebilir olan $A_4$ grubunun, 12'yi bölen mertebelerden en az birinde alt grubu olmadığını bir örnekle gösterin.
:::

::: exercise exr:solv-below-sixty {level=3}
Burnside teoremini (@thm:solv-burnside) kabul edin.

1. En az üç farklı asal çarpanı olan $n < 60$ mertebelerini listeleyin.
2. $|G| = 30$ olsun. Elemanları sayarak $n_3 = 1$ ya da $n_5 = 1$ olduğunu gösterin. $G$ grubunun çözülebilir olduğu sonucuna varın.
3. $|G| = 42$ olsun. $n_7 = 1$ olduğunu gösterin ve $G$ grubunun çözülebilir olduğu sonucuna varın.
4. Mertebesi 60'tan küçük her grubun çözülebilir olduğu sonucuna varın.
:::

::: exercise exr:solv-burnside-proof {level=4 source=burnside1904}
Burnside'ın ispatı iki kısımdan oluşur. Karakterlere ihtiyaç duyan ilk kısım şu lemmadır: sonlu bir $G$ grubunun, $p$ asal ve $k \geq 1$ olmak üzere $p^k$ elemanlı bir eşlenik sınıfı varsa $G$ basit değildir. Bu lemmayı kabul edin ve $|G| = p^a q^b$ olsun; burada $p \neq q$ asaldır ve $a, b \geq 1$'dir.

1. $Q$ bir Sylow $q$-alt grubu ve $z \neq e$, $Z(Q)$ içinde bir eleman olsun. $z$ elemanının eşlenik sınıfının büyüklüğünün $p^a$ sayısını böldüğünü gösterin.
2. $z$ elemanının sınıfı tek elemanlıysa $Z(G) \neq \{e\}$ olduğunu gösterin. Her iki durumda da $G$ grubunun basit olmadığı sonucuna varın.
3. @thm:solv-burnside teoremini, @thm:solv-closure teoremini kullanarak $|G|$ üzerinden tümevarımla ispatlayın.
:::

::: exercise exr:solv-hall {level=4 source=hall1928}
Hall, mertebesi $mn$ olan ve $\gcd(m, n) = 1$ koşulunu sağlayan sonlu bir çözülebilir grubun mertebesi $m$ olan bir alt grubu olduğunu ispatladı.

1. Bunu mertebesi 60 olan $G = A_4 \times \mathbb{Z}/5$ grubu için kontrol edin: mertebeleri 12, 15 ve 20 olan alt gruplar bulun.
2. $A_5$ grubunun mertebesi 20 olan bir alt grubu olmadığını gösterin. $H$ böyle bir alt grup olsun ve $A_5$, $H$'nin üç sol yan kümesi üzerinde etki etsin. Bu etkinin çekirdeğinin $\{e\}$ ve $A_5$ dışında bir normal alt grup olduğunu gösterin.
3. Aynı biçimde $A_5$ grubunun mertebesi 15 olan bir alt grubu olmadığını gösterin. Bu, Hall teoremiyle neden çelişmez?
:::

::: exercise exr:solv-twice-odd {level=4 source=feitthompson1963}
$G$, mertebesi $2m$ olan bir grup olsun; burada $m$ tek sayıdır.

1. $G$ kendi üzerinde soldan çarpmayla etki etsin. Bu, bir $G \to S_{2m}$ homomorfizması verir (Cayley teoremi). Mertebesi 2 olan bir $t$ elemanının, $m$ tane ayrık transpozisyonun çarpımı olarak etki ettiğini gösterin.
2. Çift permütasyon olarak etki eden elemanların, mertebesi $m$ olan bir normal alt grup oluşturduğu sonucuna varın.
3. @thm:solv-feit-thompson ve @thm:solv-closure sonuçlarını kullanarak $G$ grubunun çözülebilir olduğunu gösterin.
:::
