---
title: Çözümler
source: content/A6-modules/11-artin-wedderburn/solutions.md
source_hash: "64897a34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:artw-matrix-rings
1. Altı. @prop:artw-left-ideals gereğince bunlar $\mathbb{F}_3^2$ uzayının alt uzaylarına karşılık gelir: $0$, bütün uzay ve $(9 - 1)/2 = 4$ doğru.
2. Her satırının üçüncü elemanı $0$ olan matrisler, yani üçüncü sütunu $0$ olan matrisler.
3. $\mathbb{Z}/6$ basit değildir, çünkü $(2)$, $0$'dan farklı bir has idealdir. $\mathbb{Z}/7$ bir cisimdir, bu yüzden basittir.
:::

::: answer chk:artw-simple-rings
1. @prop:artw-matrix-ideals gereğince bu ideal $M_2(n\mathbb{Z})$'dir ve $n$ elemanların en büyük ortak bölenidir, yani $M_2(3\mathbb{Z})$'dir.
2. @thm:artw-matrix-simple gereğince $M_3(\mathbb{H})$ basittir. $M_2(\mathbb{Z}/4)$ basit değildir, çünkü $M_2(2\mathbb{Z}/4)$, $0$'dan farklı bir has idealdir.
3. İspat, $PX - XP$ içinde $m f_m \neq 0$ olmasını ve $f$'nin $\deg f$ kez türevinin sıfırdan farklı bir sabit olmasını kullanır. Karakteristik $p$ iken ikisi de bozulur: $\partial^p X - X \partial^p = p \partial^{p-1} = 0$ ve $(x^p)' = 0$.
:::

::: answer chk:artw-wedderburn
1. $n = 3$ ve $D \cong \mathbb{H}$. Minimal sol ideal ilk sütun $\mathbb{H}^3$'tür ve $E \cong \mathbb{H}^{\mathrm{op}}$, dolayısıyla $E^{\mathrm{op}} \cong \mathbb{H}$.
2. $R \cong M_n(D)$ ve basit modül $D^n$'nin boyutu $n \dim_k D = 6$'dır. O zaman $36 = n^2 \dim_k D = 6n$, yani $n = 6$ ve $D = k$.
3. $E = \operatorname{End}_R(R) \cong R^{\mathrm{op}}$ ve devrik alma ile $M_2(\mathbb{Q})^{\mathrm{op}} \cong M_2(\mathbb{Q})$.
:::

::: answer chk:artw-artin-wedderburn
1. Üç tane: boyutu $1$ olan $\mathbb{C}$ ve iki $M_3(\mathbb{C})$ çarpanının iki sütun modülü $\mathbb{C}^3$. İki $\mathbb{C}^3$ kopyası izomorf değildir, çünkü onları farklı çarpanlar sıfırlar.
2. @cor:artw-closed gereğince $5 = \sum n_i^2$, yani $5 = 1 + 1 + 1 + 1 + 1$ ya da $5 = 4 + 1$. Halka $\mathbb{C}^5$ ya da $\mathbb{C} \times M_2(\mathbb{C})$'dir.
3. @thm:artw-artin-wedderburn içinde $r = 1$ olan halkalar, yani $M_n(D)$ halkaları, basit Artin halkaları.
:::

::: answer chk:artw-nilpotent
1. $(6) = \{0, 6\}$, çünkü $6^2 = 36 \equiv 0$. $\mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$ yarı basittir.
2. $x \in L$ için $xa = 3x$, çünkü $x E_{12} = 0$ ve $x E_{22} = x$. Böylece $La = 3L = L$. O zaman $e = a/3 = \begin{bmatrix} 0 & 1/3 \\ 0 & 1 \end{bmatrix}$ elemanı $L$ içindedir ve $ea = 3e = a$.
3. Hayır, çünkü Artin halkası değildir: $(x) \supsetneq (x^2) \supsetneq \dots$. Bir tamlık bölgesidir, bu yüzden $0$'dan farklı nilpotent ideali yoktur.
:::

::: answer chk:artw-group-algebras
1. $x^8 - 1 = \Phi_1 \Phi_2 \Phi_4 \Phi_8$, bu yüzden $\mathbb{Q}[C_8] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i) \times \mathbb{Q}(\zeta_8)$. $\mathbb{R}$ üzerinde $\pm 1$ gerçek kökleri $\mathbb{R}^2$ verir ve diğer $6$ kök $3$ eşlenik çift oluşturur, dolayısıyla $\mathbb{R}[C_8] \cong \mathbb{R}^2 \times \mathbb{C}^3$.
2. Sınıf sayısı çarpan sayısına, yani $4$'e eşittir. $\mathbb{C}[G]$ değişmeli olmadığı için $G$ değişmeli değildir.
3. Sınıflardan biri $\{1\}$'dir, bu yüzden $\mathbb{C}[G]$'nin bir $\mathbb{C}$ çarpanı vardır. İki sınıf olsaydı $12 = 1 + n^2$ olurdu ve $11$ bir tam kare değildir.
:::

::: answer chk:artw-commutative
1. $\mathbb{Q}$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ ifadesi $\mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$ verir. $\mathbb{C}$ üzerinde dört doğrusal çarpana ayrılır, bu da $\mathbb{C}^4$ verir.
2. $x^2 + 1$ polinomu $\mathbb{F}_3$ üzerinde indirgenemez polinomdur, çünkü $-1$ mod $3$ için bir kare değildir, bu yüzden halka $\mathbb{F}_9$ cismidir. $\mathbb{F}_2$ üzerinde $x^2 + 1 = (x + 1)^2$, bu yüzden $x + 1$ sıfırdan farklı bir nilpotent elemandır ve halka yarı basit değildir.
3. Ancak ve ancak $n$ kareden arınmış ise. O zaman $\mathbb{Z}/n$, $\mathbb{F}_p$ cisimlerinin çarpımıdır. $p^2 \mid n$ ise $n/p$ sıfırdan farklı bir nilpotent elemandır.
:::

## Alıştırmalar

::: solution exr:artw-q-m2q
1. Basit modüller $\mathbb{Q}$ ve $\mathbb{Q}^2$'dir. $\mathbb{Q}$ üzerinde $M_2(\mathbb{Q})$ sıfır olarak etki eder, $\mathbb{Q}^2$ üzerinde $\mathbb{Q}$ sıfır olarak etki eder. İkisinin de endomorfizma halkası $\mathbb{Q}$'dur.
2. ${}_R R = \mathbb{Q} \oplus C_1 \oplus C_2$ ve $C_j$, $M_2(\mathbb{Q})$'nun sütunlarıdır, her biri $\mathbb{Q}^2$'ye izomorftur. Boyutlar $1 + 2 + 2 = 5$ verir.
:::

::: solution exr:artw-m3h
$\dim_{\mathbb{R}} R = 9 \cdot 4 = 36$. Basit modül sütunlar olan $S = \mathbb{H}^3$'tür ve $\dim_{\mathbb{R}} S = 12$. @thm:artw-matrix-simple gereğince $\operatorname{End}_R(S) \cong \mathbb{H}^{\mathrm{op}}$ ve $q \mapsto \bar q$ ile $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$. Her sütun için bir tane olmak üzere $36 / 12 = 3$ kopya vardır.
:::

::: solution exr:artw-c-c4
$\mathbb{C}[C_4] \cong \mathbb{C}[x]/(x^4 - 1)$ ve $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$ ifadesinin kökleri farklıdır, bu yüzden @thm:artw-commutative, $\mathbb{C}^4$ sonucunu verir. İdempotent $e = \frac{1}{4}(1 - ix - x^2 + ix^3)$'tür. O zaman $xe = \frac{1}{4}(i + x - ix^2 - x^3) = ie$, yani $x^k e = i^k e$. Dolayısıyla $e \cdot e = \frac{1}{4}(1 - i \cdot i - i^2 + i \cdot i^3) e = \frac{1}{4}(1 + 1 + 1 + 1) e = e$.
:::

::: solution exr:artw-which-simple
$M_3(\mathbb{F}_5)$ ve $\mathbb{H}$ basit ve yarı basittir (@thm:artw-matrix-simple). $\mathbb{Z}/7 \times \mathbb{Z}/7$ yarı basittir, ama $\mathbb{Z}/7 \times 0$ ideali yüzünden basit değildir. $T_2(\mathbb{Q})$ ikisi de değildir, çünkü $\mathbb{Q} E_{12}$ nilpotent bir iki yanlı idealdir (@thm:artw-no-nilpotent). $A_1(\mathbb{Q})$ basittir ama yarı basit değildir, çünkü Artin halkası değildir (@prop:artw-weyl-simple). $\mathbb{Z}$ ikisi de değildir.
:::

::: solution exr:artw-m2z-ideals
1. $4, 6, 10$ sayılarının en büyük ortak böleni $2$'dir, bu yüzden @prop:artw-matrix-ideals, $M_2(2\mathbb{Z})$ sonucunu verir.
2. $BA$ matrisinin satırları $A$'nın satırlarının tam sayı katsayılı bileşimleridir, bu yüzden $L$ bir sol idealdir. $A = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix} \in L$ için $A E_{21} = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$ matrisinin $(2, 0)$ satırı $\mathbb{Z}(1, 2)$ içinde değildir.
3. Her elemanın mod $n$ indirgenmesi, çekirdeği $M_2(n\mathbb{Z})$ olan örten bir halka dönüşümü $M_2(\mathbb{Z}) \to M_2(\mathbb{Z}/n)$ verir. İdealleri $m \mid n$ için $M_2(m\mathbb{Z})/M_2(n\mathbb{Z})$'dir, bu yüzden basit olması ancak ve ancak $n$ asal ise mümkündür.
:::

::: solution exr:artw-r-c3
$\mathbb{R}[C_3] \cong \mathbb{R}[x]/(x^3 - 1)$ ve $x^3 - 1 = (x - 1)(x^2 + x + 1)$ ifadesinin ikinci çarpanı $\mathbb{R}$ üzerinde indirgenemez polinomdur. Bu yüzden @thm:artw-commutative, $\mathbb{R} \times \mathbb{C}$ sonucunu verir. $e = \frac{1}{3}(1 + x + x^2)$ için $xe = e$ ve $e^2 = \frac{1}{3}(1 + x + x^2) e = e$. Diğer idempotent $1 - e = \frac{1}{3}(2 - x - x^2)$'dir. $\mathbb{C}$ üzerinde üç kök farklıdır, bu yüzden $\mathbb{C}[C_3] \cong \mathbb{C}^3$ ve $\mathbb{Q}[C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)$.
:::

::: solution exr:artw-d4-q8
1. $r^2$ merkezîdir, bu yüzden $e_\pm = \frac{1}{2}(1 \pm r^2)$ merkezî idempotentlerdir. $\mathbb{R}[D_4] e_+$ içinde $r^2 = 1$ ve bu halka $\mathbb{R}[C_2 \times C_2] \cong \mathbb{R}^4$'tür. $\rho(r)$ ve $\rho(s)$ matrisleri $\rho(r)^4 = \rho(s)^2 = I$ ve $\rho(s)\rho(r)\rho(s)^{-1} = \rho(r)^{-1}$ eşitliklerini, ayrıca $\rho(r)^2 = -I$ eşitliğini sağlar. Böylece $\rho$, $\mathbb{R}[D_4] e_-$ üzerinde tanımlıdır. $e_- r^2 = -e_-$ olduğundan bu halka $e_-$, $e_- r$, $e_- s$, $e_- rs$ ile gerilir, yani boyutu en çok $4$'tür. Görüntüsü $I$, $\rho(r)$, $\rho(s)$ ve $\rho(rs) = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrislerini içerir ve bunlar $M_2(\mathbb{R})$'nin bir tabanıdır. Böylece $\mathbb{R}[D_4] e_- \cong M_2(\mathbb{R})$.
2. @thm:artw-sum-of-squares ispatındaki gibi, sınıf toplamları merkezin bir tabanını oluşturur. Sınıflar $\{1\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, sr^2\}$ ve $\{sr, sr^3\}$'tür, yani taban $1$, $r^2$, $r + r^3$, $s + sr^2$, $sr + sr^3$ elemanlarıdır. $\mathbb{R}^4 \times M_2(\mathbb{R})$'nin merkezi $\mathbb{R}^4 \times \mathbb{R} I$'dır ve onun da boyutu $5$'tir.
:::

::: solution exr:artw-center-mnd
$A$ merkezde olsun. Tüm $i, j$ için $A E_{ij} = E_{ij} A$ olduğundan, $A$'nın köşegen dışındaki elemanları $0$ ve köşegen elemanları eşittir, yani $A = cI$. $A (dI) = (dI) A$ eşitliğinden $c$, her $d \in D$ ile değişmelidir. Tersine, böyle bir $cI$ merkezdedir. Cisimler için, bir $M_n(D) \cong M_m(D')$ izomorfizması merkez $D$'yi merkez $D'$'ye taşır, yani $D \cong D'$. Merkez üzerinde boyutları karşılaştırmak $n^2 = m^2$ verir.
:::

::: solution exr:artw-q-c3c3
@alg:artw-blocks gereğince $C_3 \times C_3$ grubunun mertebesi $3$ olan $8$ elemanı vardır, bu yüzden $a_3 = 8/2 = 4$. $C_9$ grubunun mertebesi $3$ olan $2$ ve mertebesi $9$ olan $6$ elemanı vardır, bu yüzden $a_3 = 1$ ve $a_9 = 6/6 = 1$. İlk halkanın $5$, ikincinin $3$ basit çarpanı vardır, dolayısıyla @thm:artw-artin-wedderburn içindeki teklikten ötürü farklıdırlar. $\mathbb{C}$ üzerinde iki grup da mertebesi $9$ olan değişmeli gruplardır, bu yüzden iki cebir de $\mathbb{C}^9$'dur.
:::

::: solution exr:artw-brauer-fails
1. $A \in R$ için $A E_{11} = a_{11} E_{11}$ ve $A E_{13} = a_{11} E_{13}$, çünkü $A$ üst üçgendir. Böylece iki doğru da sol idealdir ve boyutları $1$ olduğu için minimaldir.
2. $\mathbb{Q} E_{11} = R E_{11}$ ve $E_{11}^2 = E_{11}$, ayrıca $R(1 - E_{11})$ bir tümleyendir. $L = \mathbb{Q} E_{13}$ için $L^2 = 0$. @sec:artw-nilpotent başındaki argüman gereğince, tümleyeni olan bir sol ideal $e^2 = e \in L$ olan $Re$ biçimindedir, bu yüzden $e = e^2 = 0$. Böylece $L$'nin tümleyeni yoktur. Birinci doğru, @lem:artw-brauer lemmasının istediği $L^2 \neq 0$ koşulunu sağlar ve ikincisi bu koşulun kaldırılamayacağını gösterir.
:::

::: solution exr:artw-weyl-char-p
Tümevarımla $\partial X^m - X^m \partial = m X^{m-1}$. $m = p$ için bu $0$'dır, bu yüzden $X^p$ hem $\partial$ hem $X$ ile değişmelidir ve merkezdedir. $k[x]$ üzerinde $X^p$, $x^p$ ile çarpmadır ve bu $0$ değildir, yani $A$ içinde $X^p \neq 0$. $k[x]/(x^p)$ üzerinde operatörler tanımlıdır, çünkü $\frac{d}{dx}(x^p g) = x^p g'$, ve $X^p$ orada $0$ olarak etki eder. Böylece iki yanlı $A X^p$ ideali orada $0$ olarak etki eder, $1$ ise etmez. Dolayısıyla $A X^p \neq A$.
:::

::: solution exr:artw-central-idempotents
$I$ iki yanlı bir ideal ve $e_i$, $R_i$'nin birim elemanı olsun. O zaman $e_i I \subseteq I \cap R_i$ ve bu $R_i$'nin iki yanlı bir idealidir, yani $0$ ya da $R_i$'dir. $x = \sum e_i x$ olduğundan $I = \prod_{i \in S} R_i$ ve $S = \{i : e_i I \neq 0\}$. Merkezî bir $e$ idempotentinin $e e_i$ bileşenleri merkezî ve idempotenttir ve $R_i$ basit halka olduğundan $R_i e e_i$, $0$ ya da $R_i$'dir. İkinci durumda bir $r$ için $e_i = r e e_i$ ve $R_i$'nin birim elemanı $e_i$ olduğundan $e e_i = e_i (e e_i) = r (e e_i)^2 = r e e_i = e_i$. Böylece $e e_i$, $0$ ya da $e_i$'dir. Yani $e = \sum_{i \in S} e_i$ olur ve $e$, ancak ve ancak $|S| = 1$ ise sıfırdan farklı iki ortogonal merkezî idempotentin toplamı değildir.
:::

::: solution exr:artw-dim8
1. @cor:artw-closed gereğince $n_i \leq 2$ olmak üzere $8 = \sum n_i^2$. Bu, $\mathbb{C}^8$, $\mathbb{C}^4 \times M_2(\mathbb{C})$ ve $M_2(\mathbb{C})^2$ verir.
2. Aşikâr modül $\mathbb{C}[G]$'nin bir $\mathbb{C}$ çarpanını verir, $M_2(\mathbb{C})^2$'nin böyle bir çarpanı yoktur. Değişmeli bir $G$, değişmeli bir $\mathbb{C}[G]$ verir, yani $\mathbb{C}^8$ olur ve bu $C_8$, $C_4 \times C_2$ ve $C_2^3$ için gerçekleşir.
:::

::: solution exr:artw-end-infinite
$gf$ ve $fg$'nin rankı $f$'nin rankını, toplamın rankı da rankların toplamını aşmaz, bu yüzden $I$ iki yanlı bir idealdir. $\langle v_1 \rangle$ üzerine izdüşümü içerir ve birim dönüşümü içermez. $J_m = \{f : f(W_m) = 0\}$ bir sol idealdir, çünkü $(gf)(W_m) = 0$. $W_m$'yi sıfırlayan ve diğer $v_j$ üzerinde birim olan dönüşüm $J_m$ içindedir ve $J_{m+1}$ içinde değildir. Böylece $J_0 \supsetneq J_1 \supsetneq \dots$ zinciri durmaz.
:::

::: solution exr:artw-wedderburn1908
1. $I^a = 0$ ve $J^b = 0$ olsun. $I \cup J$ içinden alınan $a + b - 1$ elemanın çarpımında en az $a$ çarpan $I$ içindedir ya da en az $b$ çarpan $J$ içindedir. $I$ ve $J$ iki yanlı olduğundan çarpım $I^a$ ya da $J^b$ içindedir, yani $(I + J)^{a + b - 1} = 0$. Boyutu en büyük olan nilpotent bir $N$ ideali bu durumda her nilpotent ideali içerir.
2. $(I/N)^m = 0$ ise $I^m \subseteq N$ ve $N^t = 0$ için $I^{mt} = 0$, yani $I \subseteq N$. @thm:artw-no-nilpotent sonrasındaki açıklama gereğince, $A/N$'nin $0$'dan farklı nilpotent sol ideali yoktur. $A/N$ sonlu boyutlu olduğundan Artin halkasıdır ve @thm:artw-no-nilpotent uygulanır.
3. $N = k E_{12}$, $N^2 = 0$ olan iki yanlı bir idealdir. Nilpotent bir idealin her elemanı nilpotenttir ve nilpotent bir üst üçgen matrisin köşegeni $0$'dır, yani $k E_{12}$ içindedir. Dolayısıyla $N$ en büyük nilpotent idealdir ve $A/N \cong k \times k$, yani köşegen matrisler halkasıdır.
:::

::: solution exr:artw-artin1927
1. Zincir durur, bu yüzden bir $r$ için $Ra^m = Ra^{m+1}$ ve $a^m = ra^{m+1}$. O zaman $(1 - ra)a^m = 0$ ve $a^m \neq 0$, yani $ra = 1$. Ayrıca $r \neq 0$ elemanının bir $s$ sol tersi vardır, bu yüzden $s = s(ra) = a$ ve $a$ tersinir elemandır.
2. Nilpotent bir sol ideal nilpotent elemanlardan oluşur, yani $0$'dır. @thm:artw-no-nilpotent ve @thm:artw-artin-wedderburn gereğince $R \cong \prod M_{n_i}(D_i)$. Her $n_i = 1$'dir, çünkü $n \geq 2$ için $E_{12}$, $M_n(D)$ içinde sıfırdan farklı bir nilpotent elemandır.
3. $\mathbb{Z}$ Artin halkası değildir, çünkü $(2) \supsetneq (4) \supsetneq \dots$.
:::

::: solution exr:artw-compute
1. Örneğin $n = 8$ için $1, 1, 2, 4$ ve $(2, 3)$, $n = 12$ için $1, 1, 2, 2, 2, 4$ ve $(2, 5)$, $n = 24$ için $1, 1, 2, 2, 2, 4, 4, 8$ ve $(2, 11)$ bulunur. Burada $a$, $x^n - 1$'in gerçek kök sayısıdır ve $1$ ya da $2$'dir.
2. $\mathbb{Q}$ üzerinde bölen sayısı $d(n)$ kadar çarpan vardır, $\mathbb{R}$ üzerinde $a + (n - a)/2$ kadar çarpan vardır. Bunlar yalnızca $n = 1, 2, 3, 4, 6$ için eşittir, yani her $d \mid n$ için $\varphi(d) \leq 2$ olan $n$ değerleri için.
3. $d = 1, 2, 4, 8, 16$ için $a_d$ sayıları $C_{16}$ için $(1, 1, 1, 1, 1)$, $C_8 \times C_2$ için $(1, 3, 2, 2, 0)$, $C_4 \times C_4$ için $(1, 3, 6, 0, 0)$, $C_4 \times C_2^2$ için $(1, 7, 4, 0, 0)$ ve $C_2^4$ için $(1, 15, 0, 0, 0)$'dır. Hepsi farklıdır, bu yüzden @thm:artw-artin-wedderburn içindeki teklik halkaları ayırır.
:::

::: solution exr:artw-lean
`IsSimpleRing.matrix` örneği her basit halka üzerinde sonucu verir ve bir cisim basittir.

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := inferInstance
```
:::
