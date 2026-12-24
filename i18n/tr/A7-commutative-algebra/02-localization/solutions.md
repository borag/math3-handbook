---
title: "Çözümler"
source: content/A7-commutative-algebra/02-localization/solutions.md
source_hash: "177de722"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lclz-opening
1. Bir $a$ elemanı $3a = 0$ ya da $9a = 0$ ise, yani $4 \mid a$ ise çekirdektedir. Dolayısıyla çekirdek $(4) = \{0, 4, 8\}$'dir ve $S^{-1}(\mathbb{Z}/12) \cong \mathbb{Z}/4$'tür.
2. Evet. $\mathbb{Z}$ halkası bir tamlık bölgesidir ve $0 \notin S$'dir, dolayısıyla $s \in S$ ile $sa = 0$ olması $a = 0$ olmasını zorunlu kılar.
3. Bir $u \in S$ için $u(1 \cdot 1 - 2 \cdot 2) = -3u = 0$ olması gerekir. $6 = 0$ olduğundan $u = 2$ seçimi işe yarar.
:::

::: answer chk:lclz-examples
1. $\mathbb{Z}_6 = \{a/6^n : a \in \mathbb{Z}, n \ge 0\} \subseteq \mathbb{Q}$, yani paydalarında $2$ ve $3$'ten başka asal bulunmayan kesirler.
2. $4^2 = 4$ olduğundan burada $S = \{1, 4\}$'tür. Çekirdek $4a = 0$ olan $a$'ların kümesidir ve bu $(3)$'tür. $\mathbb{Z}/12 \to \mathbb{Z}/3$ dönüşümü $4$'ü $1$ tersinir elemanına götürür, dolayısıyla @thm:lclz-universal örten bir $(\mathbb{Z}/12)_4 \to \mathbb{Z}/3$ dönüşümü verir. Bir $a/4^n$ kesri yalnızca $a \in (3)$ iken $0$'a gider ve o zaman $a/4^n = 0$'dır, dolayısıyla $(\mathbb{Z}/12)_4 \cong \mathbb{Z}/3$'tür.
3. Bir $f$ polinomu, ancak ve ancak $f \notin (x, y)$ ise, yani $f(0, 0) \neq 0$ ise $k[x, y]_{(x, y)}$'nin tersinir bir elemanıdır.
:::

::: answer chk:lclz-ideals
1. $\mathbb{Z}_{(3)}$ halkasının asalları $(0)$ ve $3\mathbb{Z}_{(3)}$'tür. $\mathbb{Z}_6$ halkasının asalları $(0)$ ve $p \ge 5$ asalları için $p\mathbb{Z}_6$'dır, çünkü $\mathbb{Z}$'nin bu asalları $6$'nın kuvvetleriyle kesişmez.
2. $(x)$'in içindeki asallar yaşamaya devam eder. Sıfırdan farklı bir $\mathfrak{p} \subseteq (x)$ asalı, $x \nmid g$ olan bir $x^n g$ içerir. O zaman $g \notin \mathfrak{p}$'dir, dolayısıyla $x \in \mathfrak{p}$ ve $\mathfrak{p} = (x)$'tir. Demek ki asallar $(0)$ ve $(x)$'tir ve boyut $1$'dir.
3. $3$, $\mathbb{Z}[\tfrac13]$'ün tersinir bir elemanı olduğundan @lem:lclz-ideals gereğince genişletilmiş ideal bütün halkadır.
:::

::: answer chk:lclz-modules
1. @prop:lclz-z12 gereğince $(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$'tür. $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$ ise $\mathbb{Z} \setminus \{0\}$'da yerelleştirmedir ve $12$ her elemanı sıfırladığından $0$'dır.
2. Burada $x^2 - x = x(x - 1)$'dir ve $x - 1$, $k[x]_{(x)}$'in tersinir bir elemanıdır. Dolayısıyla ideal $(x)$ olur ve bölüm $k[x]_{(x)}/(x) \cong k$'dir.
3. $N \cap P = (12)$ ve $(12)\mathbb{Z}_{(2)} = 4\mathbb{Z}_{(2)}$'dir. Öte yandan $N_{(2)} = 4\mathbb{Z}_{(2)}$ ve $P_{(2)} = 2\mathbb{Z}_{(2)}$'dir ve bunların kesişimi $4\mathbb{Z}_{(2)}$'dir.
:::

::: answer chk:lclz-local
1. $f_{(p)}$ dönüşümü, $\mathbb{Z}_{(p)}$ üzerinde $10$ ile çarpmadır. Ancak ve ancak $10$ orada tersinir ise, yani $p \nmid 10$ ise örtendir. Dolayısıyla $2$ ve $5$'te örten değildir.
2. Hayır, çünkü $2^2 = 0$'dır. Bir asalı vardır, o da $(2)$'dir ve tek sayıların sınıfları zaten tersinir olduğundan $(\mathbb{Z}/4)_{(2)} = \mathbb{Z}/4$'tür.
3. Asallar $(2)$ ve $(3)$'tür ve @exr:lclz-z12 gereğince yerel halkaları $\mathbb{F}_2$ ve $\mathbb{F}_3$'tür. Her ikisi de cisimdir, dolayısıyla @prop:lclz-reduced-local gereğince $\mathbb{Z}/6$ indirgenmiştir.
:::

::: answer chk:lclz-support
1. $\operatorname{Supp}\mathbb{Z}/60 = V(60) = \{(2), (3), (5)\}$'tir. $\mathbb{Z} \oplus \mathbb{Z}/2$'nin desteği $\operatorname{Spec}\mathbb{Z} \cup \{(2)\} = \operatorname{Spec}\mathbb{Z}$'dir.
2. $\operatorname{Ann} = (4) \cap (6) = (12)$'dir ve destek $V(12) = \{(2), (3)\}$'tür.
3. $y$-ekseni ile $y = 1$ doğrusunun $V(x) \cup V(y - 1)$ birleşimi.
:::

::: answer chk:lclz-fibres
1. $k[x, y] \to k[x]$, $y \mapsto x^2$ dönüşümü $A/\mathfrak{p} \cong k[x]$ verir. Dolayısıyla $k(\mathfrak{p}) \cong k(x)$'tir.
2. Lif halkası $\mathbb{F}_3[x]/(x^2 + 5) = \mathbb{F}_3[x]/((x - 1)(x + 1)) \cong \mathbb{F}_3 \times \mathbb{F}_3$'tür. Lifin iki noktası vardır: $(3, \sqrt{-5} - 1)$ ve $(3, \sqrt{-5} + 1)$.
3. $(x - 1)$ üzerinde lif halkası $k[y]/(y^2 - 1) \cong k \times k$'dir; $1 \neq -1$ olduğundan bu, iki $y = \pm 1$ noktasıdır. $(x)$ üzerinde $k[y]/(y^2)$'dir; bu, $y$ nilpotentini taşıyan bir noktadır.
:::

::: answer chk:lclz-nakayama
1. $M_{(2)}/2M_{(2)} \cong \mathbb{F}_2^2$ olduğundan $M_{(2)} = \mathbb{Z}/4 \oplus \mathbb{Z}/2$ için $2$ üreteç gerekir. $M_{(3)} = \mathbb{Z}/3$ için $1$ üreteç gerekir, $M_{(5)} = 0$ için üreteç gerekmez.
2. Köşegen elemanları $4$ ve $6$ olan köşegen matris $M$'yi sunar. Dolayısıyla $\operatorname{Fitt}_0 = (24)$ ve $\operatorname{Fitt}_1 = (4, 6) = (2)$'dir. $2$'de her ikisi de $(2)$'nin içindedir, $\operatorname{Fitt}_2 = \mathbb{Z}$ ise değildir, dolayısıyla $2$ üreteç. $3$'te yalnızca $\operatorname{Fitt}_0$ asalın içindedir, dolayısıyla $1$. $5$'te hiçbiri asalın içinde değildir, dolayısıyla $0$.
3. @prop:lclz-generators gereğince bu sayı, tabanı $x$ ve $y$'nin sınıfları olmak üzere $\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$'dir.
:::

## Alıştırmalar

::: solution exr:lclz-z6
Burada $\mathbb{Z}/6$ içinde $2 \cdot 4 = 2$ ve $4^2 = 4$'tür, dolayısıyla $S$ çarpımlar altında kapalıdır. $3$ modülünde $2 \equiv -1$ ve $4 \equiv 1$ tersinirdir, dolayısıyla @thm:lclz-universal $\psi(a/s) = a s^{-1} \bmod 3$'ü verir. $\psi(a/1) = a \bmod 3$ olduğundan örtendir. $a s^{-1} \equiv 0 \pmod 3$ ise $3 \mid a$'dır, dolayısıyla $\mathbb{Z}/6$ içinde $2a = 0$'dır ve $2 \in S$ olduğundan $a/s = 0$'dır. Demek ki $\psi$ bir izomorfizmadır. $1/2$'yi $2^{-1} = 2$'ye, $5/4$'ü $5 \cdot 1 = 2$'ye götürür.
:::

::: solution exr:lclz-odd
Tek tam sayılar $(2)$ asalının tümleyenidir, dolayısıyla @def:lclz-at-prime gereğince $S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$'dir. $\mathbb{Z}$'nin $S$ ile kesişmeyen asalları $(2)$'nin içindeki asallar, yani $(0)$ ve $(2)$'dir. Dolayısıyla $\mathbb{Z}_{(2)}$'nin asalları $(0)$ ve $2\mathbb{Z}_{(2)}$'dir.
:::

::: solution exr:lclz-nilpotent
Ancak ve ancak $1/1 = 0/1$ ise $A_f = 0$'dır. @eq:lclz-equivalence gereğince bu, bir $u = f^n$ için $u \cdot 1 = 0$, yani bir $n$ için $f^n = 0$ demektir.
:::

::: solution exr:lclz-residue
@sec:lclz-fibres kısmı gereğince $k(\mathfrak{p})$, $\mathbb{Z}[x]/\mathfrak{p}$'nin kesirler cismidir. Bölüm halkaları $\mathbb{Z}[x]$, $\mathbb{F}_3[x]$, $\mathbb{Z}$ ve $\mathbb{F}_3$'tür. Dolayısıyla kalan sınıfı cisimleri $\mathbb{Q}(x)$, $\mathbb{F}_3(x)$, $\mathbb{Q}$ ve $\mathbb{F}_3$'tür.
:::

::: solution exr:lclz-away-quotient
$B = A[x]/(fx - 1)$ ve $\varphi : A \to B$ olsun. $f$'nin sınıfı $B$'nin tersinir bir elemanıdır ve tersi $x$'tir, dolayısıyla @thm:lclz-universal, $\psi(a/f^n) = a x^n$ olan $\psi : A_f \to B$'yi verir. $A$ üzerinde $\iota$ olan ve $x$'i $1/f$'ye götüren $A[x] \to A_f$ dönüşümü $fx - 1$'i sıfırlar, dolayısıyla $\chi : B \to A_f$'yi verir. O zaman $\chi\psi\iota = \chi\varphi = \iota$'dır, dolayısıyla @thm:lclz-universal teoremindeki biriciklik gereğince $\chi\psi$ birim dönüşümdür. $\psi\chi$ ise $A$'nın sınıflarını ve $x$ sınıfını sabit bırakır; bunlar $B$'yi ürettiğinden $\psi\chi$ de birim dönüşümdür.
:::

::: solution exr:lclz-z12
$p \nmid m$ olmak üzere $n = p^e m$ yazın ve $S$, $p$ ile aralarında asal olan sınıflar olsun. Her $s \in S$, $p^e$ modülünde tersinirdir, dolayısıyla @thm:lclz-universal, örten olan $\psi(a/s) = a s^{-1} \bmod p^e$'yi verir. $p^e \mid a$ ise $\mathbb{Z}/n$ içinde $ma = 0$'dır ve $m \in S$'dir, dolayısıyla $a/s = 0$'dır. Demek ki $\psi$ birebirdir. $\mathbb{Z}/12$ için asallar $(2)$ ve $(3)$, yerel halkaları $\mathbb{Z}/4$ ve $\mathbb{Z}/3$'tür.
:::

::: solution exr:lclz-radical
$a^n \in I$ ise $(a/s)^n = a^n/s^n \in S^{-1}I$'dır. Tersine, $b \in I$ olmak üzere $(a/s)^n = b/t$ olsun. O zaman bir $u \in S$ için $u(ta^n - s^n b) = 0$'dır, dolayısıyla $uta^n = us^n b \in I$'dır. Buradan $(uta)^n = (ut)^{n - 1} \cdot uta^n \in I$ olur, dolayısıyla $uta \in \operatorname{rad}(I)$'dır. $a/s = uta/(uts)$ de $S^{-1}\operatorname{rad}(I)$'nın içindedir.
:::

::: solution exr:lclz-support-qz
$(0)$'da yerelleştirme $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$'dır, çünkü $b$, $a/b + \mathbb{Z}$'yi sıfırlar. Bir $p$ asalında, $s \notin (p)$, $1/p + \mathbb{Z}$'yi sıfırlasaydı $s/p \in \mathbb{Z}$ ve $p \mid s$ olurdu; bu ise yanlıştır. Dolayısıyla $1/p + \mathbb{Z}$, $(\mathbb{Q}/\mathbb{Z})_{(p)}$ içinde sıfırdan farklıdır ve destek, sıfırdan farklı asalların kümesidir. $\operatorname{Spec}\mathbb{Z}$'nin kapalı kümeleri $V(0)$, yani bütün uzay, ve $n \neq 0$ için sonlu $V(n)$ kümeleridir. Dolayısıyla sonsuz bir has alt küme kapalı değildir. $n$, $1/(2n) + \mathbb{Z}$'yi sıfırlamadığından $\operatorname{Ann}(\mathbb{Q}/\mathbb{Z}) = 0$'dır ve $V(0) \neq \operatorname{Supp}$'tır.
:::

::: solution exr:lclz-ann-local
$a \in \operatorname{Ann}(M)$ ise $(a/s)(m/t) = am/(st) = 0$'dır. Tersine, $m_1, \dots, m_n$, $M$'yi üretsin ve $a/s$, $S^{-1}M$'yi sıfırlasın. O zaman $am_i/s = 0$'dır, dolayısıyla bir $u_i \in S$ için $u_i a m_i = 0$'dır. $u = u_1 \cdots u_n$ ile $ua \in \operatorname{Ann}(M)$ ve $a/s = ua/(us) \in S^{-1}\operatorname{Ann}(M)$'dir. $M = \mathbb{Q}/\mathbb{Z}$ ve $S = \mathbb{Z} \setminus \{0\}$ için @exr:lclz-support-qz $S^{-1}M = 0$ verir. Dolayısıyla $\operatorname{Ann}(S^{-1}M) = \mathbb{Q}$'dur, oysa $S^{-1}\operatorname{Ann}(M) = S^{-1}0 = 0$'dır.
:::

::: solution exr:lclz-domain-not-local
@eq:prsp-spec-product gereğince asallar $\mathfrak{p}_1 = k \times 0$ ve $\mathfrak{p}_2 = 0 \times k$'dir. $\mathfrak{p}_1$'in tümleyeni, $b \neq 0$ olan $(a, b)$'lerin kümesidir. $(a, 0)$'ı sıfırlayan $(0, 1)$'i içerir. $(a, b) \mapsto b$ izdüşümü bu kümeyi $k$'nin tersinir elemanlarına götürür, dolayısıyla @thm:lclz-universal, örten olan $\psi((a, b)/(c, d)) = b/d$'yi verir. $b = 0$ ise $(0, 1)$, $(a, b)$'yi sıfırlar, dolayısıyla $\psi$ birebirdir ve yerelleştirme $k$'dir. $\mathfrak{p}_2$ asalı benzerdir. Ama $(1, 0)(0, 1) = 0$'dır, dolayısıyla $k \times k$ bir tamlık bölgesi değildir.
:::

::: solution exr:lclz-prime-correspondence
$\mathfrak{p}$, $\mathfrak{p} \cap S = \emptyset$ olan bir asal olsun. $b \in \mathfrak{p}$ olmak üzere $a/s = b/t$ ise bir $u \in S$ için $u(at - bs) = 0$'dır. Dolayısıyla $uta = usb \in \mathfrak{p}$ ve $ut \notin \mathfrak{p}$'dir, buradan $a \in \mathfrak{p}$ çıkar. Demek ki $\iota^{-1}(S^{-1}\mathfrak{p}) = \mathfrak{p}$ ve $1 \notin S^{-1}\mathfrak{p}$'dir. $(a/s)(b/t) \in S^{-1}\mathfrak{p}$ ise aynı adım gereğince $ab \in \mathfrak{p}$'dir, dolayısıyla $a$ ya da $b$, $\mathfrak{p}$ içindedir. Demek ki $S^{-1}\mathfrak{p}$ asaldır.

Tersine, $S^{-1}A$'nın bir $\mathfrak{q}$ asalı için $\iota^{-1}(\mathfrak{q})$ ideali, bir asalın ters görüntüsü olarak asaldır. Her $\iota(s)$ tersinir ve $\mathfrak{q}$ has ideal olduğundan $S$ ile kesişmez. @lem:lclz-ideals gereğince de $S^{-1}\iota^{-1}(\mathfrak{q}) = \mathfrak{q}$'dur. Dolayısıyla iki dönüşüm birbirinin tersi olan birebir eşlemelerdir. Genişletme ve ters görüntü kapsamaları koruduğundan her ikisi de kapsamaları korur.
:::

::: solution exr:lclz-fitting-generators
$m_1, \dots, m_n$ elemanları $M$'yi üretsin ve $K \subseteq A^n$ bunların bağıntılarının modülü olsun. Yerelleştirme tamdır (A6, @prop:injf-localization-exact), dolayısıyla $m_i$'lerin $M_{\mathfrak{p}}$ içindeki görüntülerinin bağıntıları $K_{\mathfrak{p}}$'yi oluşturur. $K_{\mathfrak{p}}$ içindeki her sütun, $K$ içindeki bir sütunun görüntüsünün tersinir bir $1/s$ elemanıyla çarpımıdır. Demek ki sütunları $K_{\mathfrak{p}}$ içinde olan matrislerin minörleri ile sütunları $K$ içinde olan matrislerin minörlerinin görüntüleri aynı ideali üretir. A6, @def:talg-fitting-ideal gereğince $j < n$ için $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$'dir ve $j \ge n$ için her ikisi de bütün halkadır. @lem:lclz-ideals gereğince ancak ve ancak $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$ ise $\operatorname{Fitt}_j(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$'dir.

Dolayısıyla, maksimal ideali $\mathfrak{m}$ olan bir $R$ yerel halkası ve $d = \dim M/\mathfrak{m}M$ için, ancak ve ancak $j \ge d$ ise $\operatorname{Fitt}_j(M) = R$ olduğunu göstermek yeterlidir. A6, @prop:jrad-minimal-generators gereğince $M$'nin, görüntüleri $M/\mathfrak{m}M$'nin bir tabanını oluşturan bir $m_1, \dots, m_d$ üreteç kümesi vardır. Bir $\sum r_i m_i = 0$ bağıntısı, bu taban elemanları arasında bir bağıntıya indirgenir, dolayısıyla her $r_i \in \mathfrak{m}$'dir. O zaman bir bağıntı matrisinin her minörü $\mathfrak{m}$'nin içindedir ve $j < d$ için $\operatorname{Fitt}_j(M) \subseteq \mathfrak{m}$'dir. $j \ge d$ için @def:talg-fitting-ideal gereğince $\operatorname{Fitt}_j(M) = R$'dir. Bu idealler üreteçlere bağlı değildir (A6, @thm:talg-fitting-invariant). Son olarak, yine A6, @prop:jrad-minimal-generators gereğince $M$, ancak ve ancak $j \ge d$ ise $j$ elemanla üretilir.
:::

::: solution exr:lclz-product-fields
1. Her koordinat $0$ ya da $1$'dir ve $0^2 = 0$, $1^2 = 1$'dir, dolayısıyla $a^2 = a$'dır. $I_n$, $n$'inci yerden sonra sıfır olan dizilerin ideali olsun. O zaman $I_1 \subsetneq I_2 \subsetneq \cdots$'dir, dolayısıyla $A$ Noether halkası değildir.
2. $\mathfrak{p}$ asal olsun. Her $a$ için $a(1 - a) = 0 \in \mathfrak{p}$'dir, dolayısıyla $a \in \mathfrak{p}$ ya da $1 - a \in \mathfrak{p}$'dir. Demek ki $A/\mathfrak{p}$'nin her sınıfı $0$ ya da $1$'dir ve $A/\mathfrak{p} \cong \mathbb{F}_2$ bir cisimdir. Dolayısıyla $\mathfrak{p}$ maksimaldir. $a \in \mathfrak{p}$ için $1 - a$ elemanı $\mathfrak{p}$ içinde değildir ve $a$'yı sıfırlar, dolayısıyla $A_{\mathfrak{p}}$ içinde $a/1 = 0$'dır. $A \to A/\mathfrak{p}$ dönüşümü $A \setminus \mathfrak{p}$'yi $1$'e götürür, dolayısıyla @thm:lclz-universal örten bir $A_{\mathfrak{p}} \to \mathbb{F}_2$ dönüşümü verir. Çekirdeği $a \in \mathfrak{p}$ olan $a/s$'lerin kümesidir ve bu $0$'dır. Dolayısıyla $A_{\mathfrak{p}} \cong \mathbb{F}_2$'dir.
:::

::: solution exr:lclz-sqrt-5
@thm:lclz-fibre gereğince $p$ üzerindeki lif halkası $\mathbb{F}_p[x]/(x^2 + 5)$'tir.

1. $2$'de $x^2 + 5 \equiv (x + 1)^2$'dir. Lif tek bir noktadan, $(x + 1)$'in ters görüntüsü olan $(2, 1 + \sqrt{-5})$'ten oluşur ve $x + 1$ nilpotenttir.
2. $3$'te $x^2 + 5 \equiv (x - 1)(x + 1)$'dir, dolayısıyla lif halkası, iki $(3, \sqrt{-5} \mp 1)$ noktası olan $\mathbb{F}_3 \times \mathbb{F}_3$'tür.
3. $5$'te $x^2 + 5 \equiv x^2$'dir. $5 = -(\sqrt{-5})^2$ olduğundan lif tek bir noktadan, $(5, \sqrt{-5}) = (\sqrt{-5})$'ten oluşur ve $x$ nilpotenttir.

Dolayısıyla $2$ ve $5$ üzerindeki lifler sıfırdan farklı nilpotentler içerir. @alg:lclz-fibre-quadratic algoritmasının testleri üç durumu doğrular.
:::

::: solution exr:lclz-krull
1. Asalların her zinciri bir $\mathfrak{p}$ asalında biter, dolayısıyla uzunluğu en çok $\operatorname{ht}\mathfrak{p}$'dir. $\mathfrak{p}$ asalı bir $\mathfrak{m}$ maksimal idealinin içindedir ve $\mathfrak{p} \neq \mathfrak{m}$ olduğunda $\mathfrak{p}$'de biten bir zincir $\mathfrak{m}$ ile uzar. Dolayısıyla $\operatorname{ht}\mathfrak{p} \le \operatorname{ht}\mathfrak{m}$'dir ve @prop:lclz-height gereğince $\dim A = \sup_{\mathfrak{m}} \operatorname{ht}\mathfrak{m} = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$'dir.
2. $A_{\mathfrak{m}}$'nin elemanları $h(a) \neq 0$ olan $g/h$'lerdir. Her biri, $a$'yı içeren $D(h)$ açık kümesi üzerinde bir fonksiyondur. Dolayısıyla $A_{\mathfrak{m}}$, yalnızca $a$ noktasının, yani Stelle'nin yakınında olanı tutar. 1. madde gereğince $A$'nın boyutu bu halkalardan, her seferinde bir noktada okunur. Bu, Krull'un makalesinin bakış açısıdır.
:::

::: solution exr:lclz-chevalley
1. $\mathfrak{m}$ ideali, $g(P) = 0$ olan $g \in A$'ların kümesidir. Dolayısıyla ancak ve ancak $h(P) \neq 0$ ise $h \notin \mathfrak{m}$'dir. $A$ bir tamlık bölgesi olduğundan $A_{\mathfrak{m}}$, $h \notin \mathfrak{m}$ olan $g/h \in K$'lerin alt halkasıdır ve bu, $P$'de tanımlı fonksiyonların halkasıdır.
2. Her $A_{\mathfrak{m}}$, $A$'yı içerir. $f$ her $A_{\mathfrak{m}}$'nin içinde olsun ve $J$, $af \in A$ olan $a \in A$'ların ideali olsun. Her $\mathfrak{m}$ için, $h \notin \mathfrak{m}$ olmak üzere $f = g/h$ yazın. O zaman $hf = g \in A$'dır, dolayısıyla $h \in J$ ve $J \not\subseteq \mathfrak{m}$'dir. Demek ki $J$ hiçbir maksimal idealin içinde değildir, $J = A$'dır ve $f = 1 \cdot f \in A$'dır. Nullstellensatz (Bölüm 6) gereğince $A$'nın maksimal idealleri noktaların maksimal idealleridir, dolayısıyla $A$, her noktada tanımlı fonksiyonların halkasıdır.
:::

::: solution exr:lclz-compute-360
$360 = 2^3 \cdot 3^2 \cdot 5$ olduğundan @alg:lclz-zn-local algoritmasının `Locals(360)` programı $\mathbb{Z}/8$, $\mathbb{Z}/9$ ve $\mathbb{Z}/5$'i döndürür. @alg:lclz-fraction algoritmasının `AtPrime` programı $2$, $3$ ve $5$'teki kesirler halkalarını kurar ve bunların $8$, $9$ ve $5$ elemanı vardır. `Image` fonksiyonu $a$'yı $(a \bmod 8, a \bmod 9, a \bmod 5)$'e götürür ve `TestLocals` testi onun $\mathbb{Z}/360$ üzerinde birebir olduğunu kontrol eder. Her iki tarafın da $360$ elemanı vardır, dolayısıyla Çin kalan teoreminin söylediği gibi dönüşüm bir birebir eşlemedir. $100$'ün görüntüsü $(4, 1, 0)$'dır.
:::

::: solution exr:lclz-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  infer_instance
```

`infer_instance`'ın bulduğu örnek (instance), @prop:lclz-local önermesinin Mathlib'deki karşılığı olan `Localization.AtPrime.isLocalRing`'dir.
:::
