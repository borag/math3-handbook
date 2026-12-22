---
title: "Çözümler"
source: content/A7-commutative-algebra/08-completion-artin-rees/solutions.md
source_hash: "39e95e4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:acmp-opening
1. @eq:acmp-four-squares gereğince $182^2 + 1 = 53 \cdot 625$'tir. Demek ki $(182 + 625s)^2 + 1 \equiv 625(53 + 364s) \pmod{5^5}$ olur. $53 + 364s \equiv 3 + 4s \equiv 0 \pmod 5$ olması gerekir, dolayısıyla $s = 3$ ve kök $182 + 1875 = 2057$ olur.
2. $4$ modülündeki kareler $0$ ve $1$'dir, $-1 \equiv 3$'tür. $p = 2$ için $1^2 + 1 = 2$ ile başlayın. $s$'nin $2x$ katsayısı $2$ modülünde $0$'dır, dolayısıyla $s$ için denklem, çözümü olmayan $1 + 0 \cdot s \equiv 0 \pmod 2$'dir.
3. Hayır. $x^2 = 5$ ise $x \equiv 0 \pmod 5$, dolayısıyla $x^2 \equiv 0 \pmod{25}$ olur, ama $5 \not\equiv 0 \pmod{25}$'tir.
:::

::: answer chk:acmp-topology
1. Farklar $28$, $31$ ve $81 = 3^4$'tür. İlk ikisi $3$'e bölünmez, dolayısıyla en yakını $80$'dir.
2. $2 \cdot M_0 = (2)$, $M_1 = (4)$'ün içinde değildir.
3. $x + I^2 = \{x\}$ olduğundan her alt küme açıktır. Topoloji ayrık topolojidir.
:::

::: answer chk:acmp-completion
1. Basamaklar $2, 3, 1$'dir, dolayısıyla bileşenler $2$, $2 + 3 \cdot 5 = 17$ ve $17 + 25 = 42$'dir. Kontrol: $3 \cdot 2 = 6 \equiv 1 \pmod 5$, $3 \cdot 17 = 51 \equiv 1 \pmod{25}$ ve $3 \cdot 42 = 126 \equiv 1 \pmod{125}$.
2. $1 + x + 2x^3$. Gerçekten de $\mathbb{F}_3$ üzerinde $(1 + 2x + x^2)(1 + x + 2x^3) \equiv 1 + 3x + 3x^2 + 3x^3 \equiv 1 \pmod{x^4}$ olur.
3. $(x^2)$'de tamlama $k[[x]]$'tir. $k[x]/(x^{2n})$ bölüm halkaları, $(x)$'in kulesinin iki katta bir alınan katlarıdır ve uyumlu bir dizi, iki bileşende biri bilindiğinde bilinir. $(1)$'de tamlama $0$'dır.
:::

::: answer chk:acmp-artin-rees
1. $40 = 2^3 \cdot 5$'tir, dolayısıyla $I = (2)$ için $c = 3$, $I = (5)$ için $c = 1$ olur.
2. En düşük terim olan $y^2$'nin derecesi $2$'dir, dolayısıyla @ex:acmp-artin-rees gereğince $N \cap I^5 = I^3N$ olur.
3. $x^n \mid a_n$ olan $\sum_n a_n t^n$ polinomları. $z = xt$ ile bu, $k[x][z] = k[x, z]$'dir; $x$ ile $xt$ cebirsel bağımsız olduğundan bu, iki değişkenli bir polinom halkasıdır.
:::

::: answer chk:acmp-exact
1. $n \ge 2$ için $2^n(\mathbb{Z}/12) = 4\mathbb{Z}/12$'dir, dolayısıyla tamlama $\mathbb{Z}/4$'tür. Ayrıca $3$, $\mathbb{Z}_2$'nin tersinir bir elemanı olduğundan $\mathbb{Z}_2 \otimes \mathbb{Z}/12 \cong \mathbb{Z}_2/12\mathbb{Z}_2 = \mathbb{Z}_2/4\mathbb{Z}_2 \cong \mathbb{Z}/4$ olur.
2. $(5)$'te: $0 \to \mathbb{Z}_5 \xrightarrow{5} \mathbb{Z}_5 \to \mathbb{Z}/5 \to 0$. $(3)$'te: $3^n(\mathbb{Z}/5) = \mathbb{Z}/5$ olduğundan $0 \to \mathbb{Z}_3 \xrightarrow{5} \mathbb{Z}_3 \to 0 \to 0$. Burada $5$, $\mathbb{Z}_3$'ün tersinir bir elemanıdır.
3. $(N \cap I^nM)$ filtrasyonunun kararlı olduğunu gösteren Artin-Rees lemmasında.
:::

::: answer chk:acmp-noetherian
1. $50 = 2 \cdot 5^2$'dir, dolayısıyla $\operatorname{in}(50)$, $50$'nin $(25)/(125)$ içindeki sınıfıdır; bu, $\mathbb{F}_5[x]$ içinde $2x^2$'dir. $f = y^2 - x^2 - x^3$ için $y^2 - x^2$'dir.
2. $\mathfrak{a} = (x)$ için $\operatorname{in}(x) = x$, $1$. derecededir ve $x \cdot x = 0$'dır. Demek ki $\operatorname{in}(x)^2 = 0$ olur.
3. @ex:acmp-quotient gereğince $k[[x, y]]/(xy)$'dir. @thm:acmp-noetherian gereğince Noether halkasıdır. $x, y \neq 0$ iken $xy = 0$ olduğundan bir tamlık bölgesi değildir.
:::

::: answer chk:acmp-krull-intersection
1. $n \ge 2$ için $I^n = (4)$'tür, dolayısıyla kesişim $(4) = \{0, 4, 8\}$'dir. $4(1 - r) \equiv 0 \pmod{12}$ olan bir $r \in (2)$ gerekir, örneğin $r = 4$.
2. $M \cong k[x]/(x^3) \times k[x]/(x - 1)$'dir. Birinci çarpanda $x$ nilpotenttir, ikincide $x$, $1$ olarak etki eder. Demek ki kesişim ikinci çarpandır, yani $x^3$'ün ürettiği alt modüldür.
3. @cor:acmp-embeds sonucunun 3. maddesi gereğince $J_1 = J_1\hat{A} \cap A = J_2\hat{A} \cap A = J_2$ olur.
:::

::: answer chk:acmp-hensel
1. $6$ ve $11$. İkisi de $5$ modülünde $1$'dir ve $x^2 - 6$ ile $x^2 - 11$'in $1$ basit kökü vardır. $5$ modülündeki kareler $0, 1, 4$'tür, dolayısıyla $2$ bir kare değildir.
2. $3 \cdot 17 = 51 \equiv 1 \pmod{25}$ olmak üzere $f(1) = -5$ ve $f'(1) = 3$'tür. Demek ki kök $1 + 5 \cdot 17 = 86 \equiv 11 \pmod{25}$ olur. Kontrol: $11^3 = 1331 = 53 \cdot 25 + 6$.
3. Dört. $5$ modülünde $1, 2, 3, 4$'ün hepsi köktür ve orada $4x^3 \not\equiv 0$'dır, dolayısıyla her biri tek bir köke kaldırılır. Her kök bunlardan birine indirgenir, dolayısıyla başka kök yoktur. Bunlar, $x^2 + 1$'in $i \equiv 2$ kökü ile, $1$, $i$, $-i$ ve $-1$'dir.
:::

## Alıştırmalar

::: solution exr:acmp-roots
$5$ modülünde çözümler $2$ ve $3$, $25$ modülünde $7$ ve $18$, $125$ modülünde $57$ ve $68$'dir. $5^{n+1}$ modülündeki bir çözüm $5^n$ modülündeki bir çözüme indirgenir. Tersine, $n \ge 1$ ile $x^2 + 1 = 5^nc$ olsun. O zaman $(x + 5^ns)^2 + 1 \equiv 5^n(c + 2xs) \pmod{5^{n+1}}$ olur ve $2x$, $5$ ile aralarında asaldır. Demek ki $5$ modülünde tek bir $s$ işe yarar ve her çözümün tek bir çocuğu vardır. Ağacın iki yolu vardır: $2, 7, 57$ ve $3, 18, 68$.
:::

::: solution exr:acmp-geometric
$(1 - x)(1 + x + x^2 + \cdots)$ içinde sabit terim $1$'dir ve $n \ge 1$ için $x^n$'nin katsayısı $1 - 1 = 0$'dır. Demek ki ters eleman $\sum x^n$'dir. Aynı biçimde $(1 - 2x)\sum 2^nx^n = 1$ olur, çünkü $x^n$'nin katsayısı $2^n - 2 \cdot 2^{n-1} = 0$'dır.
:::

::: solution exr:acmp-six
$(6^n)$'nin sıfırdan farklı her elemanının mutlak değeri en az $6^n$'dir. Demek ki $|a| < 6^n$ olan, sıfırdan farklı bir $a$, $(6^n)$ içinde değildir ve kesişim $0$'dır. Teoremle: $\mathbb{Z}$ bir Noether bölgesidir ve $(6) \neq \mathbb{Z}$'dir, dolayısıyla 3. madde uygulanır.
:::

::: solution exr:acmp-kx
$f = \sum a_nx^n$'yi, $k[x]/(x^m)$ içindeki $f_m = \sum_{n < m} a_nx^n$ kesilmişlerinin dizisine gönderin. Bu dizi uyumludur. $f + g$ ve $fg$'nin derecesi $m$'den küçük olan katsayıları, $f_m + g_m$ ve $f_mg_m$'ninkilerdir, dolayısıyla bu bir halka homomorfizmasıdır. Birebirdir, çünkü $f_{n+1}$, $a_n$'yi gösterir. Örtendir: uyumlu bir dizide, derecesi $m + 1$'den küçük olan temsilci, derecesi $m$'den küçük olanı tek bir $a_mx^m$ terimiyle genişletir ve $\sum a_mx^m$ diziye gider.

$f$, $(x)$'in dışında olsun, yani $a_0 \neq 0$ olsun. $fg = 1$ denklemi, $g$'nin $b_n$ katsayıları için $b_0 = a_0^{-1}$ ve $a_0b_n = -\sum_{i=1}^{n} a_ib_{n-i}$ olduğunu söyler ve bu onları belirler. Demek ki $f$ tersinirdir. Sıfırdan farklı her $f$, $n$, $a_n \neq 0$ olan en küçük indis ve $v$ tersinir olmak üzere $x^nv$'dir. $J \neq 0$ bir ideal ve $n$, $J$ içindeki böyle en küçük üs ise $x^n \in J$ olur ve $J$'nin bütün elemanları $x^n$'nin katlarıdır. Demek ki $J = (x^n)$ olur.
:::

::: solution exr:acmp-rees-noetherian
1. $A$ Noether halkası olduğundan $I = (a_1, \dots, a_s)$'dir. $I^nt^n$'nin her elemanı, $a_it$ elemanlarının $n$ tanesinin çarpımlarının, katsayıları $A$ içinde olan bir toplamıdır. Demek ki $x_i \mapsto a_it$, $A[x_1, \dots, x_s]$'yi $A[It]$ üzerine gönderir. Polinom halkası Hilbert taban teoremi gereğince Noether halkasıdır, bölüm halkaları da öyledir.
2. $I = (x, y)$ olduğundan $u \mapsto xt$ ve $v \mapsto yt$ olan $\varphi : k[x, y, u, v] \to A[It]$ dönüşümü örtendir. $xv - yu$'yu $xyt - yxt = 0$'a gönderir. $xv - yu$ modülünde her $xv$ çarpımının yerine $yu$ koyabiliriz ve $x$'in üssü düştüğünden bu sona erer. Demek ki her sınıf, $x^ay^bu^c$ tek terimlileri ile $d \ge 1$ olan $y^bu^cv^d$ tek terimlilerinin bir bileşimidir. Görüntüleri şunlardır:
$$ x^{a+c}y^bt^c \qquad \text{ve} \qquad x^cy^{b+d}t^{c+d} . $$
Birinci türde $x$'in üssü en az $t$'nin üssü kadardır, ikinci türde ondan küçüktür. Her türde $a, b, c$ ya da $b, c, d$ üsleri okunabilir. Demek ki bu görüntüler farklı tek terimlilerdir ve doğrusal bağımsızdır. O hâlde $0$'a giden bir bileşim $0$'dır ve çekirdek $(xv - yu)$'dur.
:::

::: solution exr:acmp-z-six
Çin kalan teoremi (A4, @thm:rcrt-crt) gereğince $\mathbb{Z}/6^n \cong \mathbb{Z}/2^n \times \mathbb{Z}/3^n$ olur ve bu izomorfizmalar indirgemelerle değişmelidir. Demek ki limit $\varprojlim \mathbb{Z}/2^n \times \varprojlim \mathbb{Z}/3^n = \mathbb{Z}_2 \times \mathbb{Z}_3$'tür. İdempotentler $(0, 0)$, $(1, 1)$, $(1, 0)$ ve $(0, 1)$'dir. $(1, 0)$ elemanı $4$ modülünde $1$, $9$ modülünde $0$'dır, dolayısıyla $36$ modülünde $9$'dur. $9 = 3 + 1 \cdot 6$ olduğundan basamakları $3, 1$'dir. $(0, 1)$ elemanı $1 - 9 \equiv 28 = 4 + 4 \cdot 6$'dır; basamakları $4, 4$'tür. Kontrol: $9^2 = 81 = 2 \cdot 36 + 9$ ve $28^2 = 784 = 21 \cdot 36 + 28$.
:::

::: solution exr:acmp-nilpotent
$I^m = 0$ olsun. $n \ge m$ için $M/I^nM = M$ olur ve bu bölüm modülleri arasındaki dönüşümler birim dönüşümdür. Uyumlu bir dizide $n \ge m$ için $x_n = x_m$ olur ve $n < m$ için $x_n$, $x_m$'nin sınıfıdır. Demek ki $x \mapsto (x \bmod I^nM)_n$ birebir ve örtendir. Bir yerel Artin halkasında maksimal ideal biricik asaldır, dolayısıyla $0$'ın radikalidir ve bir kuvveti $0$'dır (bir Artin halkası Noether halkası olduğundan, @prop:nart-radical-power). Demek ki halka $\mathfrak{m}$-adik tamdır.
:::

::: solution exr:acmp-local
1. $(a_n) \mapsto a_1$ olan $\hat{A} \to A/\mathfrak{m}$ dönüşümü örtendir; çekirdeği, bir maksimal ideal olan $\hat{\mathfrak{m}}$'dir. $a_1 \neq 0$ ise hiçbir $a_n$, $\mathfrak{m}/\mathfrak{m}^n$ içinde değildir. $A/\mathfrak{m}^n$'nin bir asalı, $A$'nın $\mathfrak{m}^n$'yi içeren bir asalından gelir, dolayısıyla $\mathfrak{m}$'yi içerir ve ona eşittir. Demek ki $A/\mathfrak{m}^n$ yereldir ve $a_n$ tersinirdir. $a_{n+1}^{-1}$'in indirgenmişi $a_n$'nin bir tersidir, dolayısıyla $a_n^{-1}$'dir. O hâlde $(a_n^{-1})$, $\hat{A}$ içindedir ve $(a_n)$ tersinirdir. Demek ki $\hat{\mathfrak{m}}$ biricik maksimal idealdir. $A \to \hat{A} \to A/\mathfrak{m}$ bileşkesi bölüm dönüşümüdür, dolayısıyla $A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$ bir izomorfizmadır. $\mathfrak{m}$ sonlu üreteçli ise @prop:acmp-complete, $\hat{\mathfrak{m}} = \mathfrak{m}\hat{A}$ olduğunu ve $\hat{A}$'nın bu ideal için tam olduğunu verir.
2. $\mathbb{Z}/p^n \to \mathbb{Z}_{(p)}/p^n\mathbb{Z}_{(p)}$ dönüşümü birebirdir: $p \nmid s$ ile $a = p^nb/s$ ise $p^n \mid sa$, dolayısıyla $p^n \mid a$ olur. Örtendir: $b/s$ verildiğinde $ss' \equiv 1 \pmod{p^n}$ olan bir $s'$ seçin; o zaman $b/s - bs' = b(1 - ss')/s \in p^n\mathbb{Z}_{(p)}$ olur. Bu izomorfizmalar uyumludur, dolayısıyla limitler aynıdır.
:::

::: solution exr:acmp-radical
1. $b = \sum_{n \ge 0} (-a)^n$ toplamının terimleri $I^n$ içindedir, dolayısıyla $A$ içinde vardır. $I^n$ modülünde $(1 + a)b \equiv (1 + a)\sum_{j < n} (-a)^j = 1 - (-a)^n \equiv 1$ olur. Demek ki $(1 + a)b - 1 \in \bigcap I^n = 0$ olur. $a \in I$ ve $x \in A$ için $1 - xa$ elemanı tersinirdir, dolayısıyla $a$, Jacobson radikalinin içindedir (A6, @thm:jrad-characterizations).
2. $c \in I$ ile $ab = 1 + c$ ise $ab$, 1. madde gereğince tersinirdir, $a$ da öyledir. Tersine, $A \to A/I$ halka homomorfizması tersinir elemanları tersinir elemanlara gönderir.
3. $1/6 = 1 - 5 + 25 - 125 + \cdots$. $125$ modülünde bu $21$'dir ve $6 \cdot 21 = 126$ olur. $21 = 1 + 4 \cdot 5 + 0 \cdot 25$ olduğundan basamaklar $1, 4, 0$'dır.
:::

::: solution exr:acmp-zp-power-series
$\varphi$ dönüşümü $\sum a_nx^n$'yi yakınsak $\sum a_np^n$ toplamına gönderir.

1. Basamakları $c_n$ olan bir $p$-adik tam sayı $\varphi(\sum c_nx^n)$'dir.
2. $S_n = a_0 + a_1p + \dots + a_np^n$ olsun. O zaman $p^{n+1}\mathbb{Z}_p$ modülünde $S_n \equiv \varphi(f) = 0$ olur. $\mathbb{Z}/p^{n+1}$ içindeki sınıfı $0$ olan bir tam sayı $p^{n+1}$'e bölünür, dolayısıyla $g_n = -S_n/p^{n+1}$ bir tam sayıdır. $g = \sum g_nx^n$ koyun. $(x - p)g$'nin sabit terimi $-pg_0 = S_0 = a_0$'dır. $n \ge 1$ için $x^n$'nin katsayısı şudur:
$$ g_{n-1} - pg_n = \frac{-S_{n-1} + S_n}{p^n} = a_n . $$
Demek ki $f = (x - p)g$ olur. $\varphi$'nin çekirdeği $(x - p)$'dir ve $\varphi$ örtendir.
:::

::: solution exr:acmp-artin-rees
1. $m_1, \dots, m_q$, $M$'yi üretsin. O zaman $I^nMt^n$, $a_i \in I^n$ olan $\sum_i a_im_it^n$ toplamlarından oluşur ve $a_im_it^n = (a_it^n)m_i$ olur. Demek ki $0$. derecedeki $m_1, \dots, m_q$ elemanları $M^*$'ı üretir.
2. $m \in N \cap I^nM$ ve $a \in I^i$ ise $am \in N \cap I^{n+i}M$ olur, dolayısıyla $N^*$, $M^*$'ın bir alt modülüdür. @prop:acmp-rees-noetherian gereğince $A[It]$ Noether halkasıdır, dolayısıyla $N^*$ sonlu üreteçlidir. $N^*$'ın bir elemanının her bileşeni $N^*$ içindedir, dolayısıyla üreteçlerin sonlu sayıdaki bileşenleri $N^*$'ı üretir.
3. $d_j \le c$ ve $y_j \in N \cap I^{d_j}M$ olmak üzere $y_jt^{d_j}$'ler üreteçler olsun. $n \ge c$ ve $y \in N \cap I^nM$ olsun. $yt^n = \sum_j b_j \cdot y_jt^{d_j}$ içinde derecesi $n$ olan terimleri karşılaştırın. $a_j \in I^{n-d_j} = I^{n-c}I^{c-d_j}$ ile $b_j = a_jt^{n - d_j}$ alabiliriz. $I^{c-d_j}y_j \subseteq N \cap I^cM$ olduğundan $y = \sum a_jy_j \in I^{n-c}(N \cap I^cM)$ elde ederiz. Öteki kapsama $I^{n-c}I^cM = I^nM$ eşitliğinden çıkar.
4. $N = (y)$ için: ancak ve ancak $x^n \mid g$ ise $x^n \mid yg$ olur. Demek ki $N \cap I^n = I^nN$ ve $c = 0$ olur. $N = (xy)$ ve $n \ge 1$ için: $N \cap I^n = (x^ny) = I^{n-1}N$. Demek ki $c = 1$ işe yarar, $c = 0$ ise yaramaz, çünkü $N \cap I = N \neq IN$'dir. $N = (x^2, y)$ için: ancak ve ancak $g \in (x, y)$ ise $xg \in (x^2, y)$ olduğundan $N \cap I = (x^2, xy)$, $n \ge 2$ için ise $N \cap I^n = (x^n)$ olur. Demek ki $c = 2$ işe yarar, ama $c = 1$ yaramaz, çünkü $I(N \cap I) = (x^3, x^2y) \neq (x^2)$'dir.
:::

::: solution exr:acmp-exact
1. $L = M/N$ ile $I^nL = (I^nM + N)/N$ olur. Demek ki $M/I^nM \to L/I^nL = M/(I^nM + N)$ örtendir ve çekirdeği $(I^nM + N)/I^nM \cong N/(N \cap I^nM)$'dir. Lemma için $\varprojlim P_n$ çekirdektir, çünkü bir $(q_n)$ dizisi, ancak ve ancak her $q_n$, $0$'a gidiyorsa $0$'a gider. $(r_n)$ uyumlu olsun. $q_0, \dots, q_n$'nin uyumlu olduğunu ve $r_0, \dots, r_n$'nin üstünde bulunduğunu varsayalım. $r_{n+1}$'in üstünde bir $q'$ alın. Bunun $Q_n$ içindeki görüntüsü ve $q_n$, ikisi de $r_n$'nin üstünde bulunur, dolayısıyla $q_n$ eksi bu görüntü, bir $p \in P_n$'nin görüntüsüdür. $p$'nin üstünde bir $p' \in P_{n+1}$ seçin ve $q_{n+1} = q' + p'$ olsun. Bu, $r_{n+1}$'in üstünde bulunur ve $q_n$'ye gider.
2. $N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$ dönüşümleri örtendir, dolayısıyla lemma, birinci terimi $\varprojlim N/(N \cap I^nM)$ olan bir tam dizi verir. @eq:acmp-sandwich gereğince $I^nN \subseteq N \cap I^nM$ ve $N \cap I^{n+c}M \subseteq I^nN$ olur. Demek ki @lem:acmp-compare, birinci terimin $\hat{N}$ olduğunu gösterir.
3. Birinci kulenin dönüşümleri $p^{n+1}\mathbb{Z} \to p^n\mathbb{Z}$ içermeleridir, dolayısıyla limiti $\bigcap p^n\mathbb{Z} = 0$'dır. İkincisi sabittir, limiti $\mathbb{Z}$'dir. Üçüncünün limiti $\mathbb{Z}_p$'dir. $\mathbb{Z} \to \mathbb{Z}_p$ dönüşümü örten değildir. Örneğin $p \neq 2$ ise $1/(1 - p)$'yi, $p = 2$ ise $1/3$'ü kaçırır. Bozulan koşul, $P_{n+1} \to P_n$'nin örten olmasıdır.
:::

::: solution exr:acmp-krull
1. $c$, @eq:acmp-artin-rees içindeki gibi olsun. Her $n$ için $N \subseteq I^nM$ olduğundan $N = N \cap I^{c+1}M = I(N \cap I^cM) = IN$ olur.
2. $A$ Noether halkası olduğundan $N$ sonlu üreteçlidir. $N = (y_1, \dots, y_q)$ ve $p_{ij} \in I$ olan $y_i = \sum_j p_{ij}y_j$ ile, bağıntıları $1 - (p_{ij})$'nin ek matrisiyle çarpın. $\delta = \det(1 - (p_{ij}))$ determinantı her $y_j$'yi sıfırlar ve $\delta \equiv 1 \pmod I$ olur. Demek ki $r = 1 - \delta \in I$ için $(1 - r)N = 0$ olur. Demek ki her $x \in N$, $(1 - r)x = 0$ eşitliğini sağlar. Tersine, $a \in I$ ile $x = ax$ ise her $n$ için $x = a^nx \in I^nM$, dolayısıyla $x \in N$ olur. $I$, Jacobson radikalinin içindeyse $1 - r$ tersinirdir, dolayısıyla $N = 0$ olur. Bir yerel halkada her $I \neq A$ ideali maksimal idealin, yani Jacobson radikalinin içindedir. $A$ bir tamlık bölgesi, $M = A$ ve $I \neq A$ ise $1 \notin I$ olduğundan $1 - r \neq 0$'dır. Demek ki $(1 - r)N = 0$, $N = 0$ olmasını zorunlu kılar.
3. Burada $x^2 = x$'tir, dolayısıyla $n \ge 1$ için $I^n = I$ ve $N = I = (x)$ olur. $r = x$ elemanı için $(1 - x)x = 0$ olur. Tamlama $\hat{A} = A/I = k$'dir. Aslında $A \cong k \times k$'dir ve tamlama, $x = 0$ olan çarpanı tutar.
:::

::: solution exr:acmp-hensel
1. Doğrusallık gereğince $f = x^j$ almak yeterlidir. Binom teoremi $(a + h)^j = a^j + ja^{j-1}h + h^2\sum_{i \ge 2} \binom{j}{i}a^{j-i}h^{i-2}$ verir ve binom katsayıları tam sayıdır.
2. $a_0 = a$ olan $a_{n+1} = a_n - f(a_n)/f'(a_n)$ Newton dizisi için, tümevarımla, $a_n \equiv a \pmod{\mathfrak{m}}$ ve $f(a_n) \in \mathfrak{m}^{2^n}$ olur. Gerçekten de $f'(a_n) \equiv f'(a)$ tersinirdir, $h$ adımı $\mathfrak{m}^{2^n}$ içindedir ve 1. madde geriye yalnızca $gh^2 \in \mathfrak{m}^{2^{n+1}}$ bırakır. Tam olmaktan dolayı dizinin, $b - a_n \in \mathfrak{m}^{2^n}$ olan bir $b$ limiti vardır ve $f(b) \in \bigcap \mathfrak{m}^{2^n} = 0$ olur. $b'$, $b' \equiv b \pmod{\mathfrak{m}}$ olan ikinci bir kök ise $h = b' - b$ için 1. madde, parantezin içi tersinir olmak üzere $0 = h(f'(b) + gh)$ verir. Demek ki $h = 0$ olur.
3. $f(3) = 7$ ve $f'(3) = 6 \equiv -1 \pmod 7$'dir. Demek ki $49$ modülünde kök $3 + 7 = 10$'dur. Sonra $f(10) = 98 = 2 \cdot 49$ ve $f'(10) = 20 \equiv -1 \pmod 7$'dir. Demek ki $343$ modülünde kök $10 + 2 \cdot 49 = 108$'dir. Kontrol: $108^2 - 2 = 11662 = 34 \cdot 343$.
4. $\mathbb{Z}_p$ içindeki bir kare $p$ modülünde bir karedir. Tersine, $a \equiv b^2 \pmod p$ olsun. O zaman $p \nmid b$ olur ve $p$ tek sayı olduğundan $f = x^2 - a$ için $f(b) \equiv 0$ ve $f'(b) = 2b \not\equiv 0 \pmod p$ olur. Demek ki $f$'nin $\mathbb{Z}_p$ içinde bir kökü vardır. $p = 2$ için: $5 \equiv 1$, $2$ modülünde ve $4$ modülünde bir karedir. Tek sayıların kareleri $8$ modülünde $1$'dir ve $5 \not\equiv 1 \pmod 8$'dir, dolayısıyla $5$, $8$ modülünde bir kare değildir, o hâlde $\mathbb{Z}_2$ içinde de değildir.
:::

::: solution exr:acmp-cohen
1. Sıfırdan farklı bir tam sayının $k$ içindeki görüntüsü sıfırdan farklıdır, dolayısıyla $\mathfrak{m}$'nin dışındadır ve $A$'nın tersinir bir elemanıdır. Demek ki $\mathbb{Q} \subseteq A$ olur. Alt cisimlerden oluşan bir zincirin birleşimi bir alt cisimdir, dolayısıyla Zorn lemması gereğince bir maksimal $K$ alt cismi vardır. $K \to k$ dönüşümü birebirdir. $\bar{K}$ onun görüntüsü olsun.
2. $\bar{u} \in k$'nin $\bar{K}$ üzerinde aşkın olduğunu varsayalım ve $u \in A$ bir kaldırılmışı olsun. Sıfırdan farklı bir $P \in K[X]$ için $P(u)$'nun $k$ içindeki görüntüsü $\bar{P}(\bar{u}) \neq 0$'dır, dolayısıyla $P(u)$, $A$'nın tersinir bir elemanıdır. O zaman $A$, $K[u]$'nun kesirler cismini, yani $K$'den büyük bir alt cismi içerir. Bu, $K$'nin seçimiyle çelişir.
3. $\bar{u} \in k$ olsun. 2. adım gereğince $\bar{K}$ üzerinde bir $\bar{f}$ minimal polinomu vardır. $f \in K[X]$, ona karşılık gelen monik polinom olsun. Karakteristik $0$ iken indirgenemez $\bar{f}$ ayrılabilirdir, dolayısıyla $\bar{f}'(\bar{u}) \neq 0$ olur. $\bar{u}$'nun bir $u$ kaldırılmışı için bu, $f(u) \in \mathfrak{m}$ ve $f'(u) \notin \mathfrak{m}$ demektir. @prop:acmp-hensel gereğince $f(b) = 0$ ve $b \equiv u \pmod{\mathfrak{m}}$ olan bir $b \in A$ vardır. $f$, $K$ üzerinde indirgenemez olduğundan $K[X]/(f)$ bir cisimdir ve $K[b]$ üzerine izomorf olarak gider. Demek ki $K[b]$, $A$'nın $K$'yi içeren bir alt cismidir ve maksimallik gereğince $K[b] = K$ olur. O zaman $b \in K$, $\bar{u}$'ya gider. Demek ki $K \to k$ bir izomorfizmadır.
4. $c_\alpha \in K$ ile $F = \sum c_\alpha x^\alpha$ olsun. Derecesi $m$ olan parça, $x_i = a_i$'de $\mathfrak{m}^m$ içinde bir değer alır, dolayısıyla bu değerlerin toplamı $A$ tam halkasında vardır. $\mathfrak{m}^m$ modülünde yalnızca derecesi $m$'den küçük olan terimler hesaba katılır, dolayısıyla dönüşüm toplamları ve çarpımları korur. Örtenlik için $a \in A$ olsun. $K \to A/\mathfrak{m}$ örten olduğundan $A = K + \mathfrak{m}$ olur. $\mathfrak{m}^m$'nin bir elemanı, $b \in A$ ve $\alpha_1 + \dots + \alpha_n = m$ olan $b\,a_1^{\alpha_1} \cdots a_n^{\alpha_n}$ çarpımlarının bir toplamıdır. $b \in K + \mathfrak{m}$ yazarak, bunun, $K$ üzerinde derecesi $m$ olan bir $G_m$ formu için $\mathfrak{m}^{m+1}$ modülünde $G_m(a_1, \dots, a_n)$ olduğunu görürüz. $a$ ile başlayarak $a - \sum_{j \le m} G_j(a_1, \dots, a_n) \in \mathfrak{m}^{m+1}$ olacak biçimde sırayla $G_0, G_1, \dots$ seçin. O zaman $\bigcap \mathfrak{m}^m = 0$ olduğundan $\sum G_j$, $a$'ya gider. $J$ çekirdek olmak üzere $K \cong k$ ile $A \cong k[[x_1, \dots, x_n]]/J$ elde ederiz.
:::

::: solution exr:acmp-rees
1. $I = (a_1, \dots, a_s)$ ise $S$, $A$ üzerinde $a_1t, \dots, a_st$ ve $u$ ile üretilir, dolayısıyla $A$ üzerindeki bir polinom halkasının bir bölüm halkasıdır ve Noether halkasıdır. $A[t, t^{-1}]$ içinde $u$ elemanı tersinirdir, dolayısıyla $S$ alt halkasında bir sıfır bölen değildir. $S$'nin elemanları, $a_i \in I^i$ ve $i \le 0$ için $I^i = A$ olmak üzere, $i$ tam sayıları üzerinden $\sum_i a_it^i$ toplamlarıdır. $A$'nın $0$. derecedeki bir elemanı, ancak ve ancak $a \in I^n$ ile $u^n \cdot at^n$ ise $u^nS$ içindedir. Demek ki $u^nS \cap A = I^n$ olur.
2. $u$ bir sıfır bölen olmadığından $r = u^ns_n = u^{n+1}s_{n+1}$'den $s_n = us_{n+1}$ elde ederiz. Demek ki $(s_n) \subseteq (s_{n+1})$ olur. Zincir durur, dolayısıyla bir $n$ ve bir $b \in S$ için $s_{n+1} = bs_n$ olur. O zaman $s_n = ubs_n$ ve $r = u^ns_n = ub\,u^ns_n = bur$ olur.
3. $r \in \bigcap I^n$ olsun. 1. adım gereğince $r \in \bigcap u^nS$'dir, dolayısıyla 2. adım gereğince $b \in S$ ile $r = bur$ olur. $a \in I$ ile $at$, $b$'nin derecesi $1$ olan parçası olsun. $bur$'nin derecesi $0$ olan parçası $at \cdot u \cdot r = ar$'dir. Demek ki $r = ar$ olur.
4. $B = JA[t, t^{-1}] \cap S$, $a_i \in J \cap I^i$ olan $\sum a_it^i$ toplamlarının kümesidir. $S$'nin bir idealidir, dolayısıyla sonlu üreteçlidir. Elemanlarının parçaları onun içindedir, dolayısıyla $y_j \in J \cap I^{d_j}$ olmak üzere $y_jt^{d_j}$, $j = 1, \dots, q$, homojen üreteçleri vardır. $c \ge 0$ en az bütün $d_j$'ler kadar büyük olsun. $n \ge c$ ve $y \in J \cap I^n$ için $yt^n = \sum b_jy_jt^{d_j}$ içinde derecesi $n$ olan parçaları karşılaştırın. Bu, $a_j \in I^{n - d_j}$ ile $y = \sum a_jy_j$ verir. $d_j \ge 0$ için $I^{n-d_j} = I^{n-c}I^{c-d_j}$ ve $I^{c-d_j}y_j \subseteq J \cap I^c$ olur. $d_j < 0$ için $I^{n-d_j} \subseteq I^n = I^{n-c}I^c$ ve $I^cy_j \subseteq J \cap I^c$ olur. Demek ki $J \cap I^n \subseteq I^{n-c}(J \cap I^c)$ olur, öteki kapsama ise $I^{n-c}I^c = I^n$ olduğundan geçerlidir.
:::

::: solution exr:acmp-compute
Sonuçlar $7$, $57$, $182$, $2057$ ve $14557$'dir. $14557 = 2 + 5 + 2 \cdot 25 + 125 + 3 \cdot 625 + 4 \cdot 3125$ olduğundan $14557$'nin basamakları $2, 1, 2, 1, 3, 4$'tür ve daha kısa sonuçlar $7$, $57$, $182$ ve $2057$ kısmi toplamlarıdır. $n = 1000$ için $e$ sayısı $1, 2, 4, \dots, 512, 1000$ değerlerini alır. Bunlar algoritmanın on adımıdır; her birinde $f$ ve $f'$ bir kez hesaplanır.
:::

::: solution exr:acmp-lean
Mathlib'de yerel halkalar için bu teorem vardır.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ :=
  I.iInf_pow_eq_bot_of_isLocalRing h
```
:::
