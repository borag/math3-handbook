---
title: Çözümler
source: content/A3-groups/05-sylow/solutions.md
source_hash: "371df53d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:syl-question
1. $40 = 8 \cdot 5$, bu yüzden bir Sylow 2-alt grubunun mertebesi 8, bir Sylow 5-alt grubunun mertebesi 5'tir.
2. $\mathbb{Z}/12$ içinde bu alt grup $\{0, 4, 8\}$'dir ve mertebesi 3'tür. $\mathbb{Z}/9$ içinde bu alt grup, $9 = 3^2$ olduğu için grubun tamamıdır.
3. $n_2 = 5$'tir: her yansıma için bir $\{e, sr^i\}$ alt grubu vardır. $n_5 = 1$'dir: bu alt grup dönmelerdir.
4. Mertebe 12 için $n_3$, 4'ü böler ve 3 modülünde 1'e denktir, bu yüzden $n_3 \in \{1, 4\}$. Mertebe 15 için $n_3$, 5'i böler ve 3 modülünde 1'e denktir, bu yüzden $n_3 = 1$.
:::

::: answer chk:syl-existence
1. $20 = 4 \cdot 5$, bu yüzden $\binom{20}{4} \equiv 5 \equiv 1 \pmod 2$. Ayrıca $10 = 5 \cdot 2$, bu yüzden $\binom{10}{5} \equiv 2 \pmod 5$. Gerçekten $\binom{20}{4} = 4845$ ve $\binom{10}{5} = 252$.
2. $X$ kümesinin $\binom{6}{3} = 20$ elemanı vardır ve $20 \equiv 2 \pmod 3$. $A_3$'ün sabitleyeni $A_3$'tür, çünkü ancak ve ancak $g \in A_3$ ise $gA_3 = A_3$ olur.
3. Bu alt grup, $G$'nin $X$ üzerindeki etkisinde $X$'in $A$ noktasının sabitleyenidir ve sabitleyenler @prop:act-stabilizer-subgroup gereğince alt gruptur.
:::

::: answer chk:syl-conjugacy
1. Mertebesi 7 olan bir alt grubun eşleniği de mertebesi 7 olan bir alt gruptur, bu yüzden alt grup bütün eşleniklerine eşittir. Bu aynı zamanda @cor:syl-normal-iff-unique sonucudur, çünkü 7, 21'i bölen en büyük 7 kuvvetidir.
2. $48 = 16 \cdot 3$. Bu yüzden $n_2$, 3'ü böler ve tek sayıdır: $n_2 \in \{1, 3\}$. Ayrıca $n_3$, 16'yı böler ve 3 modülünde 1'e denktir: $n_3 \in \{1, 4, 16\}$.
3. $n_3 = [G : N_G(P)]$, bu yüzden $|N_G(P)| = 24/4 = 6$.
4. Kesişimleri her ikisinin de alt grubudur, bu yüzden mertebesi 5'i böler. Alt gruplar farklı olduğu için mertebe 5 değildir. Yani 1'dir.
:::

::: answer chk:syl-matrix
1. $(49 - 1)(49 - 7) = 48 \cdot 42 = 2016 = 7 \cdot 288$. Sylow 7-alt gruplarının mertebesi 7'dir ve $U_2(\mathbb{F}_7)$ bunlardan biridir.
2. $b \mapsto \begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$ dönüşümü $\mathbb{Z}/p$ kümesinden $U_2(\mathbb{F}_p)$ kümesine birebir örten bir fonksiyondur ve $b$ ile $b'$ için matrislerin çarpımı $b + b'$ için matristir. Yani bir izomorfizmadır.
3. $2^{4 \cdot 3/2} = 2^6 = 64$. Gerçekten $|\mathrm{GL}_4(\mathbb{F}_2)| = 15 \cdot 14 \cdot 12 \cdot 8 = 20160 = 64 \cdot 315$.
:::

::: answer chk:syl-not-simple
1. $77 = 7 \cdot 11$ ve $7 \nmid 10$, bu yüzden @prop:syl-order-pq-cyclic uygulanır.
2. Hayır. Mertebesi 7 olan alt grup @cor:syl-normal-iff-unique gereğince normaldir ve ne $\{e\}$ ne de grubun tamamıdır.
3. Bir elemanın mertebesi tek bir sayıdır. Mertebesi 3 olan bir eleman mertebesi 3 olan bir alt grupta, mertebesi 5 olan bir eleman mertebesi 5 olan bir alt grupta bulunur.
4. 105, 108, 112, 120, 132, 144 ve 150.
:::

::: answer chk:syl-frattini
1. 4'ü sabitleyen $x = (1\ 2)$ alın. O zaman $h = (1\ 4)(1\ 2) = (1\ 2\ 4)$ çifttir ve $(1\ 2\ 4)(1\ 2) = (1\ 4)$.
2. $P$, @cor:syl-normal-iff-unique gereğince $H$'nin tek Sylow $p$-alt grubudur. $g \in G$ için $gPg^{-1}$ eşleniği, $H$ normal olduğu için $H$ içindedir ve $H$'nin bir Sylow $p$-alt grubudur. Yani $gPg^{-1} = P$.
3. Bu, her alt grup için doğru olan $G = G \, N_G(P)$ eşitliğini söyler. Argüman yalnızca $H$, $G$'den küçükse içerik taşır.
:::

## Alıştırmalar

::: solution exr:syl-small-groups
1. @ex:syl-examples içindeki gibi: $n_2 = 3$ ve alt gruplar $\{e, (1\ 2)\}$, $\{e, (1\ 3)\}$, $\{e, (2\ 3)\}$'tür. $n_3 = 1$ ve alt grup $A_3$'tür. Burada 3, 3'ü böler ve tek sayıdır, 1 de 2'yi böler.
2. $|D_5| = 10$. Sylow 2-alt grupları $i = 0, \dots, 4$ için $\{e, sr^i\}$'dir, yani $n_2 = 5$ olur; bu sayı 5'i böler ve tek sayıdır. Sylow 5-alt grubu $\langle r \rangle$'dir, yani $n_5 = 1$.
3. $\mathbb{Z}/12$ devirlidir, bu yüzden her mertebe için tek bir alt grubu vardır. Sylow 2-alt grubu $\{0, 3, 6, 9\}$, Sylow 3-alt grubu $\{0, 4, 8\}$'dir.
:::

::: solution exr:syl-admissible-orders
1. $20 = 4 \cdot 5$: $n_2 \in \{1, 5\}$ ve $n_5 = 1$. Sylow 5-alt grubu normaldir.
2. $42 = 2 \cdot 3 \cdot 7$: $n_2 \in \{1, 3, 7, 21\}$, $n_3 \in \{1, 7\}$ ve $n_7 = 1$. Sylow 7-alt grubu normaldir.
3. $63 = 9 \cdot 7$: $n_3 \in \{1, 7\}$ ve $n_7 = 1$. Sylow 7-alt grubu normaldir.
4. $100 = 4 \cdot 25$: $n_2 \in \{1, 5, 25\}$ ve $n_5 = 1$. Sylow 5-alt grubu normaldir.
:::

::: solution exr:syl-gl2-f2
$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$, $C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $D = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ yazın. $A$, $B$, $C$ matrislerinin her birinin karesi $I$'dır, bu yüzden Sylow 2-alt grupları $\{I, A\}$, $\{I, B\}$ ve $\{I, C\}$'dir ve $n_2 = 3$. $D$ için $D^2 = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ ve $D^3 = I$, bu yüzden Sylow 3-alt grubu $\{I, D, D^2\}$'dir. $U_2(\mathbb{F}_2)$ alt grubu $\{I, A\}$'dır.
:::

::: solution exr:syl-order-45
$45 = 9 \cdot 5$. $n_3$, 5'i böler ve 3 modülünde 1'e denktir. $5 \equiv 2$ olduğu için $n_3 = 1$. $n_5$, 9'u böler ve 5 modülünde 1'e denktir. $3 \equiv 3$ ve $9 \equiv 4$ olduğu için $n_5 = 1$. İki Sylow alt grubu da @cor:syl-normal-iff-unique gereğince normaldir.
:::

::: solution exr:syl-pq-examples
1. $3 \nmid 4$, $3 \nmid 10$ ve $5 \nmid 6$, bu yüzden @prop:syl-order-pq-cyclic, $15$, $33$ ve $35$ için uygulanır.
2. $21 = 3 \cdot 7$ için $n_7 = 1$ hâlâ geçerlidir. Ama $n_3$, 7'yi böler ve $7 \equiv 1 \pmod 3$ olduğu için $n_3 = 7$ değerine izin verilir. İspat, mertebesi 3 olan alt grubun normal olduğu sonucuna varamaz.
3. $q > 3$ asalı için koşul $3 \nmid q - 1$, yani $q \equiv 2 \pmod 3$ olmasıdır: $q = 5, 11, 17, 23, \dots$. $q = 2$ için mertebesi 6 olan $S_3$ grubu devirli değildir, $q = 3$ için mertebesi 9 olan $\mathbb{Z}/3 \times \mathbb{Z}/3$ grubu devirli değildir.
:::

::: solution exr:syl-not-simple-orders
1. $20 = 4 \cdot 5$: $n_5$, 4'ü böler ve 5 modülünde 1'e denktir, bu yüzden $n_5 = 1$ olur ve Sylow 5-alt grubu normaldir.
2. $80 = 16 \cdot 5$: $n_5 \in \{1, 16\}$. $n_5 = 16$ ise mertebesi 5 olan $16 \cdot 4 = 64$ eleman vardır. Bir Sylow 2-alt grubunun 16 elemanı vardır ve hiçbirinin mertebesi 5 değildir. Bu yüzden alt grup diğer 16 elemandan oluşur ve $n_2 = 1$ olur. Her iki durumda da bir Sylow alt grubu normaldir.
3. $105 = 3 \cdot 5 \cdot 7$: $n_5 \in \{1, 21\}$ ve $n_7 \in \{1, 15\}$. İkisi de 1'den büyükse mertebesi 5 olan $21 \cdot 4 = 84$ eleman ve mertebesi 7 olan $15 \cdot 6 = 90$ eleman vardır ve $84 + 90 > 105$.
:::

::: solution exr:syl-units
$U(13)$, 13 modülünde sıfır olmayan 12 sınıfın kümesidir. Sylow 2-alt grubu $\{1, 5, 8, 12\}$'dir: $5^2 = 25 \equiv 12$, $5^3 \equiv 60 \equiv 8$ ve $5^4 \equiv 1$, bu yüzden 5 ile üretilen devirli bir gruptur. Sylow 3-alt grubu $\{1, 3, 9\}$'dur.

$U(28) = \{1, 3, 5, 9, 11, 13, 15, 17, 19, 23, 25, 27\}$. $x^2 \equiv 1 \pmod{28}$ koşulunu sağlayan elemanlar $1, 13, 15, 27$'dir: örneğin $13^2 = 169 = 6 \cdot 28 + 1$. Bunlar Sylow 2-alt grubunu oluşturur. Mertebesi 4 olan bir eleman içermediği için bu grup devirli değildir. Sylow 3-alt grubu $\{1, 9, 25\}$'tir, çünkü $9^2 = 81 \equiv 25$ ve $9^3 \equiv 225 \equiv 1$.
:::

::: solution exr:syl-gl2-f3
1. $U_2(\mathbb{F}_3)$, $b = 0, 1, 2$ için $\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$ matrislerinden oluşur. Kendi tersi olan $W$ yer değiştirme matrisiyle eşlemek hem satırların hem sütunların yerini değiştirir, bu yüzden eşlenik, $b = 0, 1, 2$ için $\begin{bmatrix} 1 & 0 \\ b & 1 \end{bmatrix}$ matrislerinden oluşur.
2. 4 Sylow 3-alt grubunun her birinde mertebesi 3 olan 2 eleman vardır ve herhangi ikisi yalnızca $I$ içinde kesişir. Yani $G$'de mertebesi 3 olan 8 eleman vardır.
3. $48 = 16 \cdot 3$, bu yüzden $n_2$, 3'ü böler ve tek sayıdır: $n_2 \in \{1, 3\}$. 3 değerine izin verilir.
:::

::: solution exr:syl-dihedral
1. $|D_n| = 2n$ ve $n$ tek sayıdır. Mertebesi $p$'nin bir kuvveti olan her eleman bir dönmedir, çünkü yansımaların mertebesi 2'dir. Bu yüzden Sylow $p$-alt grupları devirli $\langle r \rangle$ grubunun içindedir ve bu grubun her mertebe için yalnızca bir alt grubu vardır. Yani $n_p = 1$. $2n$'yi bölen en büyük 2 kuvveti 2'dir ve $n$ yansımanın her biri mertebesi 2 olan bir $\{e, sr^i\}$ alt grubu verir.
2. $|D_6| = 12 = 4 \cdot 3$. $r^3$ dönmesi her elemanla değişmelidir, çünkü $sr^3 = r^{-3}s = r^3 s$. Bu yüzden $i = 0, 1, 2$ için $\{e, r^3, sr^i, sr^{i+3}\}$ mertebesi 4 olan bir alt gruptur ve bunlar üç farklı alt gruptur. @thm:syl-third gereğince $n_2 \in \{1, 3\}$, yani $n_2 = 3$ olur. $[D_6 : N] = 3$ olduğundan $|N| = 4$ çıkar, bu yüzden her alt grup kendi normalleyenidir.
:::

::: solution exr:syl-compute
1. Her $n$ için ve `Primes(n)` içindeki her $p$ için `Admissible(n, p)` çağırın. $p = 2$ için en çok değer, yani 12, $n = 630 = 2 \cdot 315$ ve $n = 990 = 2 \cdot 495$ için görülür: tek sayı olan kısımlar 315 ve 495'in 12'şer böleni vardır ve hepsi tek sayıdır, bu yüzden hepsine izin verilir.
2. `Open(999)` 12 ile 992 arasında 92 mertebe döndürür. 60, 168, 360, 504 ve 660 mertebeleri bunların arasındadır.
:::

::: solution exr:syl-binomial-proof
1. $\binom{n}{p^k} = \frac{n (n - 1) \cdots (n - p^k + 1)}{p^k (p^k - 1) \cdots 1}$. $n / p^k = m$ çarpanı ilk terimlerden gelir ve diğer terimler $1 \leq i < p^k$ için $(n - i)/(p^k - i)$ biçiminde eşleşir.
2. $i < p^k$ olduğu için $v < k$. $n - i = p^v (n/p^v - i/p^v)$ yazın. Burada $n/p^v$, $p^k$ sayısı $n$'yi böldüğü ve $v < k$ olduğu için $p$'nin katıdır, $i/p^v$ ise değildir. Bu yüzden $n/p^v - i/p^v$, $p$'nin katı değildir. Aynısı $p^k - i$ için de geçerlidir.
3. $a_i = (n - i)/p^v$ ve $b_i = (p^k - i)/p^v$ olsun. İkisi de $p$ modülünde $-i/p^v$'ye denktir, bu yüzden $a_i \equiv b_i \not\equiv 0$.
4. $A$ ve $B$, sırasıyla $a_i$ ve $b_i$ değerlerinin çarpımı olsun. 1. madde $\binom{n}{p^k} B = m A$ verir ve 3. madde ile Öklid lemması gereğince $A \equiv B \not\equiv 0 \pmod p$. Yani $\binom{n}{p^k} B \equiv m B$ olur ve $p \nmid B$ olduğu için $B$'yi sadeleştirebiliriz: $\binom{n}{p^k} \equiv m \pmod p$.
:::

::: solution exr:syl-normalizer-overgroup
$M = N_G(H)$ olsun, yani $H$, $M$ içinde normaldir. $P \subseteq N_G(P) \subseteq H$ olduğu için $P$, $H$'nin bir Sylow $p$-alt grubudur. $M$ grubunda @prop:syl-frattini gereğince $M = H \, N_M(P)$. Ama $N_M(P) \subseteq N_G(P) \subseteq H$, bu yüzden $M \subseteq H$. $H \subseteq M$ olduğu için $M = H$. $H = N_G(P)$ için bu @prop:syl-normalizer-self sonucudur.
:::

::: solution exr:syl-p-subgroup-normalizer
1. $q \in Q$ için $qP = Pq$, çünkü $q$, $P$'yi normaller. Bu yüzden $QP = PQ$ olur ve sonra $(QP)(QP) = Q(PQ)P = Q(QP)P = QP$ ve $(QP)^{-1} = P^{-1}Q^{-1} = PQ = QP$. Yani $QP$ bir alt gruptur. @prop:cos-product-formula gereğince $|QP| = |Q| \, |P| / |Q \cap P|$, bu da $p$'nin bir kuvvetidir.
2. $QP$, $P$'yi içeren bir $p$-alt grubudur. Mertebesi $|G|$'yi bölen bir $p$ kuvvetidir, bu yüzden en çok $p^k = |P|$ olur. Dolayısıyla $QP = P$ ve $Q \subseteq P$.
3. $P$'nin etkisinin bir sabit noktası olan $Q$ için $P \subseteq N_G(Q)$. 2. madde, $P$ ile $Q$'nun rolleri değiştirilerek uygulanırsa $P \subseteq Q$ olur. İkisinin de mertebesi $p^k$ olduğu için $P = Q$. Yani tek sabit nokta $P$'dir ve @prop:act-fixed-points-mod-p gereğince $n_p \equiv 1 \pmod p$.
:::

::: solution exr:syl-p2q
1. $n_p$, $q$'yu böler ve $n_p \equiv 1 \pmod p$. $1 < q < p$ olduğu için $q$ sayısı $p$ modülünde 1'e denk değildir. Yani $n_p = 1$ ve Sylow $p$-alt grubu normaldir.
2. $n_q$, $p^2$'yi böler, bu yüzden $n_q \in \{1, p, p^2\}$. $1 < p < q$ olduğu için $p \not\equiv 1 \pmod q$. Yani $n_q > 1$ ise $n_q = p^2$ olur ve $q$, $p^2 - 1 = (p - 1)(p + 1)$ sayısını böler. $0 < p - 1 < q$ olduğu için Öklid lemması $q \mid p + 1$ verir. $q > p$ olduğundan $q = p + 1$. Farkı 1 olan iki asal 2 ve 3'tür.
3. O zaman mertebe $2^2 \cdot 3 = 12$ olur ve @prop:syl-not-simple ispatının 1. durumu $n_3 = 1$ ya da $n_2 = 1$ olduğunu gösterir.
:::

::: solution exr:syl-a5-counts
1. $n_5 \in \{1, 6\}$ ve $n_5 = 1$ mertebesi 5 olan normal bir alt grup verirdi. Yani $n_5 = 6$ ve mertebesi 5 olan $6 \cdot 4 = 24$ eleman vardır.
2. $n_3 \in \{1, 4, 10\}$ ve $n_3 \neq 1$. $n_3 = 4$ ise dört Sylow 3-alt grubu üzerindeki eşleme bir $G \to S_4$ homomorfizması verir. Çekirdeği normaldir, etki geçişli olduğu için $G$ değildir ve $60 > 24$ olduğu için $\{e\}$ de değildir. Bu, basitlikle çelişir, bu yüzden $n_3 = 10$.
3. $n_2 \in \{1, 3, 5, 15\}$. $n_2 = 3$ ise etki $G \to S_3$ verir ve $60 > 6$ olduğu için çekirdek ne $G$ ne de $\{e\}$'dir. $A_5$ içinde @ex:syl-counts, $n_5 = 6$ ve $n_3 = 10$ bulmuştu.
:::

::: solution exr:syl-order-132
$G$'nin mertebesi 132 olan basit bir grup olduğunu varsayın. O zaman $n_{11} \in \{1, 12\}$ olduğundan $n_{11} = 12$ ve mertebesi 11 olan $12 \cdot 10 = 120$ eleman vardır. Sonra $n_3 \in \{1, 4, 22\}$ olduğundan $n_3 \geq 4$ ve mertebesi 3 olan en az $8$ eleman vardır. $n_3 = 22$ ise bunlardan 44 tane vardır ve $120 + 44 > 132$. Yani $n_3 = 4$ ve mertebesi 3 olan 8 eleman vardır; geriye 4 eleman kalır. Bir Sylow 2-alt grubunun 4 elemanı vardır ve hiçbirinin mertebesi 3 ya da 11 değildir, bu yüzden bu alt grup bu 4 elemandan oluşur ve $n_2 = 1$. Bu, basitlikle çelişir.
:::

::: solution exr:syl-sylow-1872
1. Sonlu bir $G$ grubu, @thm:act-cayley gereğince bir $G'$ permütasyon grubuna izomorftur. Bir izomorfizma alt grupları aynı mertebeli alt gruplara, eşlenikleri eşleniklere taşır. Bu yüzden $G'$ için her ifade $G$ için aynı ifadeyi verir.
2. $S_p$ grubunun bir Sylow $p$-alt grubunun mertebesi $p$'dir, çünkü $p!$ sayısını bölen en büyük $p$ kuvveti $p$'dir. $S_p$ içinde mertebesi $p$ olan elemanlar $p$-devirleridir ve bunlardan $(p - 1)!$ tane vardır. Mertebesi $p$ olan her alt grup bunlardan $p - 1$ tanesini içerir ve böyle iki alt grup yalnızca $e$ içinde kesişir. Yani $n_p = (p - 1)!/(p - 1) = (p - 2)!$. @thm:syl-third gereğince $(p - 2)! \equiv 1 \pmod p$. $p - 1 \equiv -1$ ile çarpın: $(p - 1)! \equiv -1 \pmod p$.
3. $\{1, \dots, p^2\}$ içindeki $p$'nin katları $p, 2p, \dots, p \cdot p$'dir. Her biri bir $p$ çarpanı verir ve sonuncusu olan $p^2$ bir tane daha verir. Diğerleri Öklid lemması gereğince $p$ ile aralarında asaldır. Yani kuvvet $p^{p + 1}$'dir.
4. $c_i$ ayrık blokları hareket ettirir, bu yüzden değişmelidirler ve $0 \leq a_i < p$ için $c_1^{a_1} \cdots c_p^{a_p}$ çarpımları farklıdır. Bunlar her bloğu kendisine götüren, mertebesi $p^p$ olan bir $C$ alt grubunu oluşturur. $t$ permütasyonu $i$ bloğunu devirli olarak $i + 1$ bloğuna taşır ve $t c_i t^{-1} = c_{i+1}$, bu yüzden $tCt^{-1} = C$. $0 < j < p$ için $t^j$ kuvvetleri her bloğu hareket ettirir, bu yüzden $C$ içinde değildir. Dolayısıyla $C, tC, \dots, t^{p-1}C$ yan kümeleri farklıdır ve $t$, $C$'yi normallediği ve $t^p = e$ olduğu için $C \langle t \rangle = \bigcup_j t^j C$ bir alt gruptur. Mertebesi $p \cdot p^p = p^{p+1}$'dir ve 3. madde gereğince bu bir Sylow $p$-alt grubunun mertebesidir.
:::

::: solution exr:syl-wielandt-general
1. $\binom{n}{p^j} = \frac{n}{p^j} \binom{n - 1}{p^j - 1}$ ve $n/p^j = p^{k-j} m$. $\binom{n - 1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$ ifadesinde, @exr:syl-binomial-proof alıştırmasının 2. maddesi, $i < p^j \leq p^k$ olduğu için $n - i$ ile $i$'nin $p$'nin aynı en büyük kuvvetine sahip olduğunu gösterir. Bu yüzden payların çarpımı ile paydaların çarpımı $p$'nin aynı en büyük kuvvetine sahiptir ve $p$ bunların bölümünü bölmez.
2. 1\. madde gereğince $p^{k-j}$, $|X|$'i böler ama $p^{k-j+1}$ bölmez. $p^{k-j+1}$ her yörüngenin büyüklüğünü bölseydi $|X|$'i de bölerdi.
3. $A$ böyle bir yörüngede olsun ve $H$ onun sabitleyeni olsun. O zaman $|G| = |G \cdot A| \, |H|$ ve $|G \cdot A|$ içindeki $p$ kuvveti en çok $p^{k-j}$'dir, bu yüzden $p^j$, $|H|$'yi böler. @thm:syl-first ispatındaki gibi $|H| \leq |A| = p^j$. Yani $|H| = p^j$.
4. $k$ üzerinden tümevarım; $k = 0$ için ispatlanacak bir şey yoktur. $|P| = p^k$ ve $k \geq 1$ olsun. Merkezi $\{e\}$ değildir (@prop:act-p-group-center), bu yüzden Cauchy teoremi gereğince mertebesi $p$ olan bir $z$ elemanı vardır ve $Z = \langle z \rangle$, $P$ içinde normaldir. $1 \leq j \leq k$ için mertebesi $p^{k-1}$ olan $P/Z$ grubunun tümevarımla mertebesi $p^{j-1}$ olan bir alt grubu vardır ve bunun $P \to P/Z$ altındaki ters görüntüsü @thm:hom-correspondence gereğince mertebesi $p^j$ olan bir alt gruptur.
:::
