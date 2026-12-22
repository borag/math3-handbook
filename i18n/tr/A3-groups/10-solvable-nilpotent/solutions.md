---
title: Çözümler
source: content/A3-groups/10-solvable-nilpotent/solutions.md
source_hash: "fe6c9037"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:solv-solvable
1. $D_4$ içinde komütatör alt grubu $\{e, r^2\}$ olur ve bu alt grup değişmelidir, bu yüzden türetilmiş seri $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ olur. $\mathbb{Z}/2 \times S_3$ içinde komütatörler her koordinatta ayrı ayrı hesaplanır, bu yüzden komütatör alt grubu $\{0\} \times A_3$ olur ve türetilmiş serinin mertebeleri $12, 3, 1$ olur.
2. $A_4$ çözülebilirdir ve türetilmiş serisinin mertebeleri $12, 4, 1$'dir. $\mathbb{Z}/5$ değişmelidir, bu yüzden $A_4 \times \mathbb{Z}/5$ çözülebilirdir (@cor:solv-product). $A_5 \times \mathbb{Z}/2$ grubu çözülebilir değildir, çünkü $A_5$'in bir kopyasını içerir ve $A_5' = A_5$'tir.
3. Bu, @prop:solv-derived-criterion önermesidir. $G^{(i)} \subseteq G_i$ ise $G^{(i+1)} \subseteq G_i'$ olur. $G_i/G_{i+1}$ değişmeli olduğu için $G_i' \subseteq G_{i+1}$ olur.
:::

::: answer chk:solv-closure
1. $S_4$ çözülebilirdir, bu yüzden her alt grubu @thm:solv-closure teoreminin 1. maddesine göre çözülebilirdir.
2. $n \geq 5$ için $1, \dots, 5$ üzerindeki çift permütasyonlar $S_n$ içinde $A_5$'in bir kopyasını oluşturur. $S_n$ çözülebilir olsaydı, bu kopya 1. maddeye göre çözülebilir olurdu.
3. $75 = 5^2 \cdot 3$ sayısı $p^2 q$ biçimindedir, bu yüzden @cor:solv-pq uygulanır.
:::

::: answer chk:solv-galois
1. $p = 3$ alın. $p$, $-6$'yı ve $3$'ü böler, baş katsayı 1'i bölmez ve $9$, $3$'ü bölmez.
2. $5x^4 - 6$ türevi $x = \pm (6/5)^{1/4} \approx \pm 1.0466$ noktalarında sıfır olur. Oradaki değerler yaklaşık $8.02 > 0$ ve $-2.02 < 0$'dır. $x^5 - 4x + 2$ için olduğu gibi, polinomun üç gerçek kökü vardır.
3. Galois grubu $S_4$'ün bir alt grubudur. $S_4$ çözülebilir olduğu için her alt grubu da çözülebilirdir (@thm:solv-closure).
:::

::: answer chk:solv-nilpotent
1. Alt merkezî seri $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ olur. Üst merkezî seri $\{e\} \subseteq \{e, r^2\} \subseteq D_4$ olur, çünkü $D_4/\{e, r^2\}$ mertebesi 4 olan değişmeli bir gruptur.
2. $\gamma_2 = S_4' = A_4$. $\gamma_3 = [S_4, A_4]$ alt grubu $S_4$ içinde normaldir ve $A_4$ içinde yer alır. $[(1\ 2), (1\ 2\ 3)]$ 3-devrini içerir, bu yüzden $S_4$ içinde eşlenik olan bütün 3-devirleri içerir ve $\gamma_3 = A_4$ olur. Seri hiçbir zaman $\{e\}$'ye ulaşmaz, bu yüzden $S_4$ nilpotent değildir.
3. $16 = 2^4$ olduğu için @ex:solv-dihedral örneğine göre $D_{16}$'nın sınıfı 4'tür.
:::

::: answer chk:solv-finite-nilpotent
1. Hayır. $S_3$'ün üç transpozisyonu $\tau$ için $\mathbb{Z}/4 \times \langle \tau \rangle$ alt grupları üç farklı Sylow 2-alt grubudur, bu yüzden normal değildir.
2. @thm:solv-finite-nilpotent teoremine göre $|P_3| = 9$ ve $|P_5| = 5$ olmak üzere $G \cong P_3 \times P_5$ olur. İkisi de değişmelidir (@cor:act-order-p-squared), bu yüzden $G$ değişmelidir.
3. Mertebesi 2 olan $(1\ 2)$ ve mertebesi 3 olan $(1\ 2\ 3)$. Bunların $S_4$ içindeki iki çarpımı, birbirinden farklı $(1\ 3)$ ve $(2\ 3)$ transpozisyonlarıdır.
:::

::: answer chk:solv-outlook
1. $100 = 2^2 \cdot 5^2$ Burnside'a göre, $105 = 3 \cdot 5 \cdot 7$ Feit-Thompson'a göre ve $225 = 3^2 \cdot 5^2$ her ikisine göre çözülebilirdir. $120 = 2^3 \cdot 3 \cdot 5$ mertebesi kapsanmaz ve $S_5$ bu mertebeye sahiptir ama çözülebilir değildir.
2. Değişmeli olmayan bir basit grup çözülebilir değildir (@lem:solv-simple). Feit-Thompson'a göre mertebesi çifttir ve Burnside'a göre en az üç farklı asal çarpanı vardır.
3. $60 = 2^2 \cdot 3 \cdot 5$ çifttir ve üç farklı asal çarpanı vardır, bu yüzden iki teorem de uygulanmaz.
:::

## Alıştırmalar

::: solution exr:solv-derived-small
$S_3' = A_3$, çünkü $S_3/A_3$ değişmelidir ve $S_3$ değişmeli değildir. $A_3' = \{e\}$: mertebeler $6, 3, 1$. $D_4$ ve $Q_8$ için komütatör alt grubu merkezdir ve mertebesi 2'dir: mertebeler $8, 2, 1$. Üçünün de türetilmiş uzunluğu 2'dir.
:::

::: solution exr:solv-which-solvable
1. Çözülebilirdir, çözülebilir grupların çarpımı olarak (@cor:solv-product).
2. Çözülebilir değildir: $\{e\} \times A_5$ alt grubunu içerir ve $A_5$ çözülebilir değildir.
3. Çözülebilirdir, her dihedral grup gibi.
4. Çözülebilirdir: $\mathrm{GL}_2(\mathbb{F}_2)$ grubunun mertebesi 6'dır ve $S_3$'e izomorftur.
5. Çözülebilir değildir: $A_6$ basittir ve değişmeli değildir, bu yüzden $A_6' = A_6$ olur (@thm:solv-sn).
:::

::: solution exr:solv-central-d4
@chk:solv-nilpotent sorularının cevabına bakın. $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ alt serisi ile $\{e\} \subseteq \{e, r^2\} \subseteq D_4$ üst serisi aynı üç alt grubu kullanır ve sınıf 2'dir.
:::

::: solution exr:solv-abelian-class
Sınıf ancak ve ancak $\gamma_2 = G' = \{e\}$ ise, yani $G$ değişmeli ise en çok 1'dir. Sınıf ancak ve ancak $\gamma_1 = G = \{e\}$ ise 0'dır, bu yüzden yalnızca aşikâr grubun sınıfı 0'dır.
:::

::: solution exr:solv-dihedral
@ex:solv-dihedral örneğinden önceki hesaplara göre $D_n$'nin her komütatörü $r^2$'nin bir kuvvetidir ve $[r, s] = r^2$'dir. Yani $D_n' = \langle r^2 \rangle$. $n$ tek sayı ise $r^2$, $\langle r \rangle$'yi üretir ve $|D_n'| = n$ olur. $n$ çift ise $|D_n'| = n/2$ olur. $D_n'$ devirlidir, bu yüzden $D_n'' = \{e\}$ olur. $n \geq 3$ için $D_n$ değişmeli olmadığından $D_n' \neq \{e\}$ olur ve türetilmiş uzunluk 2'dir.
:::

::: solution exr:solv-p2q
1. $12 = 2^2 \cdot 3$, $18 = 3^2 \cdot 2$, $20 = 2^2 \cdot 5$ ve $45 = 3^2 \cdot 5$ sayılarının hepsi $p^2 q$ biçimindedir.
2. $\mathbb{Z}/12$ içinde her alt grup normaldir. $D_6$ içinde Sylow 3-alt grubu $\langle r^2 \rangle$ normaldir ve üç Sylow 2-alt grubu vardır. $A_4$ içinde Sylow 2-alt grubu $V$ normaldir ve dört Sylow 3-alt grubu vardır.
:::

::: solution exr:solv-s4-series
1. Bir transpozisyonun tersi kendisidir, bu yüzden $[(1\ 2), (1\ 3)] = ((1\ 2)(1\ 3))^2$ olur. $(1\ 2)(1\ 3)$ çarpımı bir 3-devirdir ve karesi de öyledir. Bir komütatörün eşleniği bir komütatördür ve bütün 3-devirler $S_4$ içinde eşleniktir, bu yüzden $S_4'$ bütün 3-devirleri içerir. Bunlar $A_4$'ü üretir (@prop:alt-three-cycles-generate), yani $A_4 \subseteq S_4'$. $S_4/A_4$ değişmeli olduğu için $S_4' \subseteq A_4$ olur.
2. İki çift permütasyonun komütatörü çift permütasyondur ve kısa bir hesap $[(1\ 2\ 3), (1\ 2\ 4)]$'ün iki ayrık transpozisyonun çarpımı olduğunu gösterir. $A_4/V$ mertebesi 3 olan değişmeli bir gruptur, bu yüzden $A_4' \subseteq V$ olur. @lem:solv-derived-normal lemmasını $S_4$'ün elemanlarıyla eşlemeye uygularsak $A_4'$'nin $S_4$ içinde normal olduğunu buluruz, bu yüzden iki ayrık transpozisyonun çarpımı olan üç elemanın hepsini içerir. Dolayısıyla $A_4' = V$.
:::

::: solution exr:solv-heisenberg-class
1. Tümevarımla: $(na, nb + \binom{n}{2} ac, nc)(a, b, c) = ((n+1)a, (n+1)b + (\binom{n}{2} + n) ac, (n+1)c)$ ve $\binom{n}{2} + n = \binom{n+1}{2}$.
2. $n = p$ tek sayı ise $p$, $\binom{p}{2} = p(p-1)/2$'yi böler, bu yüzden her $x$ için $x^p = e$ olur.
3. $H_2$ içinde $(1, 0, 1)^2 = (0, 1, 0) \neq e$ olur, bu yüzden $(1, 0, 1)$'in mertebesi 4'tür. Mertebesi 4 olan elemanlar $(1, b, 1)$ biçimindedir ve iki tanedir. Değişmeli olmayan ve mertebesi 4 olan tam iki elemanı bulunan 8 mertebeli grup $D_4$'tür, çünkü $Q_8$'in altı tane vardır.
:::

::: solution exr:solv-upper-d8
1. $r^j$, $s$ ile ancak ve ancak $r^{2j} = e$ ise, yani $j = 0$ ya da $j = 4$ ise değişmelidir. Hiçbir yansıma merkezde değildir, çünkü $r \, r^j s = r^{j+1} s$ ile $r^j s \, r = r^{j-1} s$ birbirinden farklıdır.
2. $D_8/\{e, r^4\}$ mertebesi 8 olan bir dihedral gruptur ve merkezi $r^2$'nin görüntüsü tarafından üretilir, bu yüzden $Z_2 = \langle r^2 \rangle$ olur ve mertebesi 4'tür. $D_8/\langle r^2 \rangle$ bölüm grubunun mertebesi 4'tür, bu yüzden değişmelidir ve $Z_3 = D_8$ olur.
3. Alt merkezî seri $D_8 \supseteq \langle r^2 \rangle \supseteq \langle r^4 \rangle \supseteq \{e\}$ olur. İki seri aynı alt grupları ters sırayla kullanır.
:::

::: solution exr:solv-generate-s5
1. $\tau = (a\ b)$ olsun. $1 \leq k \leq 4$ olan bir $\sigma^k$ kuvveti $a$'yı $b$'ye gönderir. 5 asal olduğu için $\sigma^k$ yine bir 5-devirdir. Noktaları $\sigma^k = (1\ 2\ 3\ 4\ 5)$ ve $a = 1$, $b = 2$ olacak şekilde numaralayın.
2. @exr:alt-two-generators alıştırmasına göre $(1\ 2)$ ve $(1\ 2\ 3\ 4\ 5)$ permütasyonları $S_5$'i üretir ve ikisi de $\langle \sigma, \tau \rangle$ içindedir.
3. $(1\ 2\ 3\ 4)$'ün 1'i 3'e gönderen tek kuvveti $(1\ 3)(2\ 4)$'tür ve bu bir 4-devir değildir. 1. adım, 4 asal olmadığı için başarısız olur. İki permütasyon, köşeleri $1, 2, 3, 4$ olan karenin dihedral grubunu üretir ve bu grubun mertebesi 8'dir.
:::

::: solution exr:solv-compute
1. Grubun mertebesi 20'dir, türetilmiş serisi $20, 5, 1$'dir ve alt merkezî serisi $20, 5$'tir, sonra mertebe 5'te kalır. Grup çözülebilirdir ve nilpotent değildir.
2. Grubun mertebesi 21'dir, türetilmiş serisi $21, 7, 1$'dir ve alt merkezî serisi $21, 7$'dir. Grup çözülebilirdir ve nilpotent değildir.
3. Program mertebe olarak 60'ı verir ve türetilmiş seri $60$ olur, yani $G' = G$ olur. Grup $A_5$'tir, çünkü beş noktanın çift permütasyonlarından oluşur ve mertebesi 60'tır.
:::

::: solution exr:solv-series-proof
1. $H \cap G_{i+1} = (H \cap G_i) \cap G_{i+1}$ ve $G_{i+1}$, $G_i$ içinde normaldir, bu yüzden $H \cap G_i$ içinde de normaldir. $H \cap G_i \to G_i/G_{i+1}$, $x \mapsto x G_{i+1}$ dönüşümü çekirdeği $H \cap G_{i+1}$ olan bir homomorfizmadır. Birinci izomorfizma teoremine göre $(H \cap G_i)/(H \cap G_{i+1})$, görüntüsüne, yani değişmeli bir grubun bir alt grubuna izomorftur.
2. $N$ normal olduğu için $G_i N$ bir alt gruptur. $g \in G_i$ için $g G_{i+1} N g^{-1} = G_{i+1} N$ olur ve $N$'nin elemanları $G_{i+1}N$ içindedir, bu yüzden $G_{i+1}N$, $G_i N$ içinde normaldir. Karşılık ve üçüncü izomorfizma teoremlerine göre $(G_i N/N)/(G_{i+1}N/N) \cong G_i N / G_{i+1} N$ olur. $G_i \to G_i N/G_{i+1} N$, $g \mapsto g G_{i+1} N$ dönüşümü örtendir ve çekirdeği $G_{i+1}$'i içerir, bu yüzden çarpan $G_i/G_{i+1}$'in bir bölüm grubudur ve değişmelidir.
:::

::: solution exr:solv-order-p-cubed
1. @prop:act-p-group-center önermesine göre $Z(G) \neq \{e\}$ ve $Z(G) \neq G$. $|Z(G)| = p^2$ olsaydı $G/Z(G)$'nin mertebesi $p$ olur ve devirli olurdu, böylece $G$ değişmeli olurdu (@exr:hom-center-cyclic-quotient). Yani $|Z(G)| = p$.
2. $G/Z(G)$'nin mertebesi $p^2$'dir, bu yüzden değişmelidir (@cor:act-order-p-squared) ve $G' \subseteq Z(G)$ olur. $G$ değişmeli olmadığından $G' \neq \{e\}$ olur, yani $G' = Z(G)$. O zaman $\gamma_2 = Z(G)$ ve $\gamma_3 = [G, Z(G)] = \{e\}$ olur ve sınıf 2'dir.
3. $D_4$ ve $Q_8$ içinde merkez ile komütatör alt grubu mertebesi 2 olan aynı alt gruptur. $H_p$ içinde ikisi de $\{(0, b, 0)\}$'dır ve mertebesi $p$'dir.
:::

::: solution exr:solv-maximal-normal
1. $M \subsetneq N_G(M)$ ve $M$ ile $G$ arasında kesin olarak hiçbir alt grup yoktur, bu yüzden $N_G(M) = G$.
2. Karşılık teoremine göre $G/M$'nin alt grupları $M$ ile $G$ arasındaki alt grupların görüntüleridir, bu yüzden $G/M$'nin yalnızca iki alt grubu vardır. Birim eleman dışındaki her eleman $G/M$'yi üretir, bu yüzden devirlidir ve tam olarak iki alt grubu olan devirli bir grubun mertebesi asaldır (@thm:cos-cyclic-subgroups).
3. $\langle (1\ 2) \rangle$ alt grubunun $S_3$ içindeki indeksi 3'tür, bu yüzden maksimaldir ve normal değildir.
:::

::: solution exr:solv-every-order
$|G| = p_1^{a_1} \cdots p_k^{a_k}$ ve $e_j \leq a_j$ olmak üzere $d = p_1^{e_1} \cdots p_k^{e_k}$ yazın. @prop:jh-p-group-series önermesine göre $P_j$ Sylow alt grubunun mertebesi $p_j^{e_j}$ olan bir $Q_j$ alt grubu vardır. @thm:solv-finite-nilpotent teoremindeki $G \cong P_1 \times \dots \times P_k$ izomorfizması altında $Q_1 \times \dots \times Q_k$ mertebesi $d$ olan bir alt gruptur. $A_4$ grubunun mertebesi 6 olan bir alt grubu yoktur (@prop:cos-a4-no-six).
:::

::: solution exr:solv-below-sixty
1. Üç farklı asalın çarpımları $30 = 2 \cdot 3 \cdot 5$, $42 = 2 \cdot 3 \cdot 7$, sonra $66$ ve daha büyükleridir; bir de $2^2 \cdot 3 \cdot 5 = 60$ vardır. Yani mertebeler 30 ve 42'dir.
2. $n_3$, 10'u böler ve $1 \bmod 3$'tür, bu yüzden $n_3 \in \{1, 10\}$ olur ve $n_5 \in \{1, 6\}$ olur. $n_3 = 10$ ve $n_5 = 6$ ise $G$'nin mertebesi 3 olan $20$ ve mertebesi 5 olan $24$ elemanı olur, bu da 30'dan fazladır. Yani bir Sylow alt grubu $N$ normaldir ve mertebesi 3 ya da 5'tir. O zaman $G/N$'nin mertebesi 10 ya da 6'dır, bu yüzden çözülebilirdir (@cor:solv-pq) ve $G$ çözülebilirdir (@thm:solv-closure).
3. $n_7$, 6'yı böler ve $1 \bmod 7$'dir, bu yüzden $n_7 = 1$ olur. Mertebesi 7 olan normal alt gruba göre bölüm grubunun mertebesi 6'dır ve $G$ çözülebilirdir.
4. 60'tan küçük bir mertebe 1, bir asal kuvveti, $p^a q^b$ çarpımı, 30 ya da 42'dir. Asal kuvvet mertebeli gruplar nilpotenttir, bu yüzden çözülebilirdir. Burnside $p^a q^b$'yi kapsar, 2. ve 3. maddeler 30 ile 42'yi kapsar.
:::

::: solution exr:solv-burnside-proof
1. $z$'nin merkezleyeni $Q$'yu içerir, bu yüzden $z$'nin sınıfının büyüklüğü $[G : C_G(z)]$, $[G : Q] = p^a$'yı böler.
2. Sınıfın tek bir elemanı varsa $z \in Z(G)$ olur, yani $Z(G) \neq \{e\}$. Ya $Z(G) \neq G$ olur ve $\{e\}$ ile $G$ dışında bir normal alt grup elde ederiz, ya da $G$ mertebesi asal olmayan değişmeli bir gruptur. İki durumda da $G$ basit değildir. Sınıfın $p^k > 1$ elemanı varsa lemma uygulanır.
3. $|G|$ üzerinden tümevarım. $a = 0$ ya da $b = 0$ ise $G$ bir $p$-grubu ya da bir $q$-grubudur ve nilpotenttir, dolayısıyla çözülebilirdir. Aksi hâlde $G$, 2. maddeye göre basit değildir, bu yüzden $\{e\}$ ve $G$ dışında bir normal alt grubu $N$ vardır. $N$ ve $G/N$ gruplarının ikisinin de mertebeleri $p^{a'} q^{b'}$ biçiminde ve daha küçüktür, bu yüzden tümevarımla çözülebilirdirler ve @thm:solv-closure teoreminin 3. maddesine göre $G$ çözülebilirdir.
:::

::: solution exr:solv-hall
1. $A_4 \times \{0\}$ grubunun mertebesi 12, $\langle (1\ 2\ 3) \rangle \times \mathbb{Z}/5$ grubunun mertebesi 15 ve $V \times \mathbb{Z}/5$ grubunun mertebesi 20'dir.
2. Üç yan küme üzerindeki etki bir $A_5 \to S_3$ homomorfizması verir. Çekirdeği normaldir. Görüntünün en çok 6 elemanı vardır, bu yüzden çekirdek $\{e\}$ değildir. Etki geçişlidir, bu yüzden görüntü aşikâr değildir ve çekirdek $A_5$ değildir. Bu, @thm:alt-a5-simple ile çelişir.
3. Mertebesi 15 olan bir alt grubun indeksi 4'tür ve yan kümeleri üzerindeki etki, çekirdeğinin mertebesi en az $60/24 > 1$ olan ve görüntüsü aşikâr olmayan bir $A_5 \to S_4$ homomorfizması verir. Hall teoremi çözülebilir bir grup ister ve $A_5$ çözülebilir değildir.
:::

::: solution exr:solv-twice-odd
1. Cauchy teoremine göre (@thm:act-cauchy) $G$'nin mertebesi 2 olan bir $t$ elemanı vardır. $t$ ile soldan çarpmanın sabit noktası yoktur, çünkü $tx = x$ olursa $t = e$ olur, ve mertebesi 2'dir. Bu yüzden $2m$ elemanı $\{x, tx\}$ biçiminde $m$ çifte ayırır ve $m$ ayrık transpozisyonun çarpımıdır.
2. $m$ tek sayı olduğu için $t$'nin etkisi tek permütasyondur. Etkinin işareti $G \to \{\pm 1\}$ örten bir homomorfizmadır ve çekirdeği indeksi 2 olan, yani mertebesi $m$ olan normal bir alt gruptur.
3. Çekirdeğin mertebesi olan $m$ tek sayıdır, bu yüzden @thm:solv-feit-thompson teoremine göre çözülebilirdir. Bölüm grubunun mertebesi 2'dir. @thm:solv-closure teoreminin 3. maddesine göre $G$ çözülebilirdir.
:::
