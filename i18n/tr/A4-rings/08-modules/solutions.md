---
title: Çözümler
source: content/A4-rings/08-modules/solutions.md
source_hash: "64f58e4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:modh-modules
1. $\mathbb{Z}$, $\mathbb{Q}$ üzerinde bir modül değildir: $\tfrac12 \cdot 1 = \tfrac12$ çarpımı $\mathbb{Z}$ içinde değildir. $\mathbb{Q}$, her değişmeli grup gibi (@prop:modh-abelian-z), $\mathbb{Z}$ üzerinde bir modüldür.
2. $\mathbb{Z}/6$ içinde $4 \cdot 5 = 20 = 2$ ve $(-2) \cdot 3 = -6 = 0$.
3. $T(1, 2) = (2, 0)$ ve $T^2(1, 2) = T(2, 0) = (0, 0)$. Böylece $(x^2 + 3x + 1) \cdot (1, 2) = (0, 0) + (6, 0) + (1, 2) = (7, 2)$.
4. $n \mapsto n + 1$ bir homomorfizma değildir, çünkü $0$'ı $1$'e gönderir. $n \mapsto 3n$ bir homomorfizmadır.
:::

::: answer chk:modh-submodules
1. Birinci küme bir alt modüldür: $a + b$ ve $c + d$ çiftse $r(a + b) + (c + d)$ de çifttir. İkincisi değildir: $(1, 0)$ ve $(0, 1)$ onun içindedir ama toplamları $(1, 1)$ içinde değildir.
2. Alt modüller, $T$ altında değişmez olan alt uzaylardır. Değişmez bir doğruyu bir özvektör gerer ve $\operatorname{diag}(1, 2)$ matrisinin özvektörleri $e_1$'in ve $e_2$'nin sıfırdan farklı katlarıdır. Böylece alt modüller $0$, $\mathbb{R}e_1$, $\mathbb{R}e_2$ ve $\mathbb{R}^2$'dir.
3. $\mathbb{Z}/6$ içinde $\varphi(5, 7) = 15 - 7 = 8 = 2$ ve $\varphi(0, j) = -j$. Yani $(5, 7)$, $(0, 4)$'ün sınıfındadır.
:::

::: answer chk:modh-homomorphisms
1. @prop:modh-hom-cyclic gereğince $\gcd(12, 18) = 6$ tane vardır. Bunların $1$'deki değerleri $18/6 = 3$'ün katlarıdır: $0, 3, 6, 9, 12, 15$.
2. $\mathbb{Z}/9$ içinde ancak ve ancak $3 \mid x$ ise $6x = 0$ olur, bu yüzden çekirdek $\{0, 3, 6\}$'dır. Görüntü $\{0, 6, 3\}$'tür, yani aynı kümedir. Koçekirdek $(\mathbb{Z}/9)/\{0, 3, 6\} \cong \mathbb{Z}/3$'tür.
3. $x \mapsto 2x$ bir homomorfizmadır: $1$'deki değeri $2$'dir ve $\mathbb{Z}/6$ içinde $3 \cdot 2 = 6 = 0$. $x \mapsto x$ dönüşümü iyi tanımlı değildir: $\mathbb{Z}/3$ içinde $3 = 0$ ama $\mathbb{Z}/6$ içinde $3 \neq 0$.
:::

::: answer chk:modh-direct-sums
1. $\mathbb{Z}/10 = \{0, 5\} \oplus \{0, 2, 4, 6, 8\}$. İkisi yalnızca $0$'da kesişir ve toplamlarının $2 \cdot 5 = 10$ elemanı vardır.
2. Evet. $D = \mathbb{Z}(1, 1)$ alt modülünün tümleyeni $K = \mathbb{Z}(1, 0)$'dır: $D \cap K = 0$ ve $D + K$, $(1, 0)$'ı ve $(1, 1) - (1, 0) = (0, 1)$'i içerir.
3. Hayır. $\mathbb{Z}/4$ içinde $1$ elemanının mertebesi $4$'tür. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ içinde her $y$ elemanı için $2y = 0$ olur.
:::

::: answer chk:modh-free
1. $(1, 1)$ ve $(1, -1)$ vektörleri bir taban oluşturur. $a + b$ çift olan her $(a, b)$, $s = (a + b)/2$ ve $t = (a - b)/2$ ile $s(1, 1) + t(1, -1)$ biçimindedir. Bunlar tam sayıdır ve yazılış yalnızca bu biçimdedir.
2. Birinci matrisin determinantı $4 - 3 = 1$'dir, bu yüzden $\mathbb{Z}^2$'nin bir otomorfizmasıdır (@prop:modh-free-matrices). İkincisinin determinantı $2$'dir ve bu, $\mathbb{Z}$'nin bir tersinir elemanı değildir, bu yüzden otomorfizma değildir: $(1, 0)$ onun görüntüsünde değildir.
3. $\mathbb{Z}[x]$ serbesttir ve tabanı $1, x, x^2, \dots$'dir. $\mathbb{Z}[\tfrac12]$ serbest değildir, bunu @prop:modh-q-not-free ispatı gösterir: iki elemanı her zaman bağımlıdır ve içindeki her $q \neq 0$ için $q/2$ de onun içindedir ama $\mathbb{Z}q$ içinde değildir (@exr:modh-q-not-free).
:::

::: answer chk:modh-exact
1. Tamdır: $\mathbb{Z}/9$ içinde $3 \cdot 3 = 0$ olduğu için $f$ iyi tanımlıdır ve $\mathbb{Z}/9$ içinde $3x = 0$ yalnızca $\mathbb{Z}/3$ içinde $x = 0$ için olduğundan $f$ birebirdir. $g$ örtendir ve $\ker g = \{0, 3, 6\} = \operatorname{im} f$. Parçalanmaz: $\mathbb{Z}/9$ içinde mertebesi $9$ olan bir eleman vardır, $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ içinde ise yoktur.
2. Tamdır: $\operatorname{im} f = \{0, 3\} = \ker g$, $f$ birebir ve $g$ örtendir. Parçalanır: $\mathbb{Z}/6$ içinde $3 \cdot 4 = 12 = 0$ olduğundan $s(x) = 4x$, $\mathbb{Z}/3 \to \mathbb{Z}/6$ bir homomorfizmasıdır ve $\mathbb{Z}/3$ içinde $g(s(1)) = 4 = 1$.
3. $s(t) = (t, 0, 0)$ için $\varphi(s(t)) = t$. Çekirdeğin tabanı $(1, -1, 0)$ ve $(0, 1, -1)$'dir: $a + b + c = 0$ ise $(a, b, c) = a(1, -1, 0) + (a + b)(0, 1, -1)$ ve bu iki vektör bağımsızdır.
:::

::: answer chk:modh-torsion
1. Bir $(x, a, b)$ elemanı ancak ve ancak $a = b = 0$ ise burulma elemanıdır. Yani burulma alt modülü $\mathbb{Z}/6 \oplus 0 \oplus 0$'dır.
2. Bir tam sayı ancak ve ancak $4$'ün ve $6$'nın katıysa $\mathbb{Z}/4 \oplus \mathbb{Z}/6$'yı sıfırlar. Yani sıfırlayan $12\mathbb{Z}$'dir.
3. $T(1, 0) = (0, 0)$ olduğundan $x \in \operatorname{Ann}((1, 0))$ ve sıfırdan farklı hiçbir sabit $(1, 0)$'ı sıfırlamaz. Yani $\operatorname{Ann}((1, 0)) = (x)$. $(0, 1)$ için: $T(0, 1) = (1, 0)$ ve $T^2(0, 1) = 0$. Bir $c_0 + c_1 x + \dots$ polinomu ancak ve ancak $c_0 (0, 1) + c_1 (1, 0) = 0$, yani $c_0 = c_1 = 0$ ise $(0, 1)$'i sıfırlar. Yani $\operatorname{Ann}((0, 1)) = (x^2)$.
:::

::: answer chk:modh-presentations
1. Sütunları $(4, 0, 0)$ ve $(0, 6, 0)$ olan $3 \times 2$ matris: üç üreteç vardır, $4e_1 = 0$ ve $6e_2 = 0$ geçerlidir, $e_3$ üzerinde bağıntı yoktur.
2. $\det A = 16 - 36 = -20$, bu yüzden modülün $20$ elemanı vardır.
3. Tek satır $(4 \ \ 6)$'dır. 3. ve 4. adımlar onu önce $(6 \ \ 4)$'e, sonra $(4 \ \ 2)$'ye, sonra $(2 \ \ 0)$'a çevirir. Pivot $2$'dir ve modül $\mathbb{Z}/(4\mathbb{Z} + 6\mathbb{Z}) = \mathbb{Z}/2$'dir.
:::

## Alıştırmalar

::: solution exr:modh-modules-or-not
1. Evet. $\mathbb{R}$, @ex:modh-examples örneğinin 4. maddesinde olduğu gibi, $\mathbb{Q}$ alt cismi üzerinde bir vektör uzayıdır.
2. Hayır. $\tfrac12 \cdot 1$ çarpımı $\mathbb{Z}$ içinde değildir.
3. Evet. Çarpım iyi tanımlıdır: $4$ modülünde $a \equiv a'$ ise $2$ modülünde $ab \equiv a'b$ olur; $2$ modülünde $b \equiv b'$ ise $2$ modülünde $ab \equiv ab'$ olur. Aksiyomlar $\mathbb{Z}$ içinde geçerli olduğu için burada da geçerlidir. Bu, $\mathbb{Z}/4 \to \mathbb{Z}/2$ halka homomorfizmasının verdiği modüldür.
4. Hayır. Çarpım iyi tanımlı değildir: $\mathbb{Z}/2$ içinde $0 = 2$ ama $\mathbb{Z}/4$ içinde $0 \cdot 1 = 0$ ve $2 \cdot 1 = 2$ farklıdır.
:::

::: solution exr:modh-submodules-z12
1. @ex:modh-correspondence gereğince $12$'nin her böleni $d$ için bir tane olmak üzere altı alt modül vardır: $d$'nin ürettiği $d\mathbb{Z}/12\mathbb{Z}$ alt grupları, $12/d$ elemanlıdır. Bunlar $\{0\}$, $\{0, 6\}$, $\{0, 4, 8\}$, $\{0, 3, 6, 9\}$, $\{0, 2, 4, 6, 8, 10\}$ ve $\mathbb{Z}/12$'dir. $d$'nin ürettiği alt modül, ancak ve ancak $d' \mid d$ ise $d'$'nün ürettiğinin içindedir. Yani çizim, $12$'nin bölenlerinin kafesinin baş aşağı çevrilmiş hâlidir.
2. Aynı altı alt modül. $r + 12\mathbb{Z}$ ile çarpım, $r$ tam sayısıyla çarpımdır. Bu yüzden bir alt grup ancak ve ancak $\mathbb{Z}$'nin skalerleri altında kapalıysa $\mathbb{Z}/12$'nin skalerleri altında kapalıdır.
3. Altısı da devirlidir: her biri $d$ tarafından üretilir.
:::

::: solution exr:modh-is-hom
1. Evet: $2(a + a') - (b + b') = (2a - b) + (2a' - b')$ ve $2(ra) - rb = r(2a - b)$.
2. Hayır: $2 \cdot 1 = 2$, $4$'e gider ama $2 \cdot 1^2 = 2$.
3. Evet: $3 \mid 6$ olduğu için iyi tanımlıdır ve toplamları ve katları korur.
4. $v \mapsto -v$ dönüşümü, $T(-v) = -Tv$ olduğundan bir homomorfizmadır. $P(a, b) = (a, 0)$ izdüşümü homomorfizma değildir: $PT(1, 0) = P(0, 1) = (0, 0)$ ama $TP(1, 0) = T(1, 0) = (0, 1)$. Yani $v = (1, 0)$ için $P(x \cdot v) \neq x \cdot P(v)$.
:::

::: solution exr:modh-presentation-z2-z
1. $\mathbb{Z}/2 \oplus \mathbb{Z}$: $\binom{2}{0}$ sütunu. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$: $\operatorname{diag}(4, 6)$ matrisi. $\mathbb{Z}^3$: uzunluğu $3$ olan sıfır sütunu, yani hiçbir şey söylemeyen bir bağıntı.
2. Determinant $4 - 6 = -2$'dir, bu yüzden @prop:modh-quotient-order gereğince modülün iki elemanı vardır. Bu, iki elemanlı tek grup olan $\mathbb{Z}/2$'dir.
:::

::: solution exr:modh-hom-zm-zn
1. @prop:modh-hom-cyclic gereğince $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18) \cong \mathbb{Z}/6$'dır ve $1$'deki değerler $0, 3, 6, 9, 12, 15$'tir. $\gcd(5, 7) = 1$ olduğu için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7) = 0$'dır: $1$'deki tek değer $0$'dır.
2. Birinci ifade, $R = \mathbb{Z}$ için @prop:modh-hom-from-r önermesidir. İkincisi için, bir $\varphi: \mathbb{Z}/n \to \mathbb{Z}$ homomorfizması $\mathbb{Z}$ içinde $n\varphi(1) = \varphi(n \cdot 1) = \varphi(0) = 0$ sağlar, yani $\varphi(1) = 0$ ve $\varphi = 0$.
3. $\varphi: \mathbb{Q} \to \mathbb{Z}$ bir homomorfizma ve $q \in \mathbb{Q}$ olsun. Her $n \geq 1$ için $\varphi(q) = \varphi(n \cdot \tfrac{q}{n}) = n\varphi(\tfrac{q}{n})$, yani $n$, $\varphi(q)$'yu böler. Her $n \geq 1$'in böldüğü tek tam sayı $0$'dır.
:::

::: solution exr:modh-ideal-free
1. $a, b \in I$ için $b \cdot a - a \cdot b = 0$. $a$ ve $b$ sıfır değilse bu, katsayıları sıfırdan farklı bir bağıntıdır. Biri sıfırsa, örneğin $a = 0$ ise, $1 \cdot a = 0$ böyle bir bağıntıdır.
2. $I$ serbestse, 1. madde gereğince bir tabanın en çok bir elemanı vardır ve $I \neq 0$ olduğundan taban boş değildir. Yani taban elemanı $a$ için $I = Ra$'dır ve $I$ esastır. Tersine, $a \neq 0$ için $I = Ra$ ise, $R$ bir tamlık bölgesi olduğundan $ra = 0$ eşitliği $r = 0$ verir. Yani $\{a\}$ bir tabandır.
3. 2\. madde gereğince $(2, x)$'in esas olmadığını göstermek yeter. $(2, x) = (f)$ ise $f$, $2$'yi böler, yani $f = \pm 1$ ya da $\pm 2$. Ama $\pm 2$, $x$'i bölmez ve $1 \notin (2, x)$, çünkü her $2g + xh$ elemanının sabit terimi çifttir.
:::

::: solution exr:modh-q-not-free
1. $\mathbb{Q} = \mathbb{Z}q_1 + \dots + \mathbb{Z}q_k$ ve $q_i = a_i / b_i$ olsun. $b = b_1 \cdots b_k$ alalım. O zaman $\mathbb{Q}$'nun her elemanı $1/b$'nin bir tam sayı katıdır. Ama $1/(2b)$ değildir, çünkü $1/(2b) = n/b$ olsaydı $n = 1/2$ olurdu.
2. $\mathbb{Z}[\tfrac12]$, $\mathbb{Q}$'nun bir alt modülüdür ve $\mathbb{Q}$ burulmasızdır: $n \neq 0$ için $nq = 0$ ise $q = 0$. @prop:modh-q-not-free ispatındaki gibi, $\mathbb{Z}[\tfrac12]$'nin herhangi iki elemanı bağımlıdır, bu yüzden bir taban tek bir $q = a/2^k \neq 0$ elemanı olurdu. Ama $q/2 = a/2^{k+1}$, $\mathbb{Z}[\tfrac12]$ içindedir ve $\mathbb{Z}q$ içinde değildir.
:::

::: solution exr:modh-torsion-quotient
$f_1 = (1, 2)$ ve $f_2 = (0, 1)$ yazalım. Bunlar $\mathbb{Z}^2$'nin bir tabanını oluşturur, çünkü $(a, b) = af_1 + (b - 2a)f_2$ ve $(2, 4) = 2f_1$.

1. $2(1, 2) = (2, 4)$, $\mathbb{Z}(2, 4)$ içindedir, bu yüzden $f_1$'in sınıfı $2$ ile sıfırlanır. Sıfır değildir, çünkü $(1, 2)$, $(2, 4)$'ün bir tam sayı katı değildir.
2. $n \neq 0$ için $n(a, b) \in \mathbb{Z}(2, 4)$ olsun. $f_1, f_2$ tabanında sağ tarafın $f_2$ bileşeni yoktur, bu yüzden $n(b - 2a) = 0$ ve $b = 2a$. Yani burulma sınıfları $af_1$'in sınıflarıdır, bunlar $0$ ve $f_1$'in sınıfıdır. O zaman $M_{\mathrm{tors}} \cong \mathbb{Z}/2$ ve $(a, b) \mapsto b - 2a$ ile $M/M_{\mathrm{tors}} = \mathbb{Z}^2 / \mathbb{Z}f_1 \cong \mathbb{Z}$.
3. $\mathbb{Z}^2$'nin $(a, b) \mapsto (a, b - 2a)$ otomorfizması $f_1$'i $e_1$'e ve $(2, 4)$'ü $(2, 0)$'a gönderir. Yani $M \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \oplus \mathbb{Z}$.
:::

::: solution exr:modh-invariant-subspaces
1. $V_T$'nin bir $W$ alt modülü toplamlar ve sabitler altında kapalıdır, yani bir alt uzaydır. $x$ altında kapalıdır, yani $T(W) \subseteq W$. Tersine, değişmez bir alt uzay her $T^i$ kuvveti altında, dolayısıyla her $f(T) = \sum c_i T^i$ altında kapalıdır.
2. $\operatorname{diag}(1, 2)$ için: @chk:modh-submodules sorusundaki gibi $0$, $\mathbb{R}e_1$, $\mathbb{R}e_2$ ve $\mathbb{R}^2$. $T(a, b) = (b, 0)$ için: değişmez bir doğruyu bir özvektör gerer. $(b, 0) = \lambda(a, b)$ eşitliğinden $\lambda b = 0$ ve $b = \lambda a$ bulunur, yani $b = 0$. Alt modüller $0$, $\mathbb{R}e_1$ ve $\mathbb{R}^2$'dir.
3. $v \neq 0$ için $v$ ve $Tv$ bağımsızdır, çünkü $Tv$, $v$'nin bir dik açı döndürülmüş hâlidir. Yani $\mathbb{R}[x]v \supseteq \mathbb{R}v + \mathbb{R}Tv = \mathbb{R}^2$ ve $v$ üretir. $v$'nin sıfırlayanı $x^2 + 1$'i içerir. Derecesi en çok $1$ olan sıfırdan farklı hiçbir polinom $v$'yi sıfırlamaz, çünkü $c_0 v + c_1 Tv = 0$ eşitliği $c_0 = c_1 = 0$ gerektirir. Yani $\operatorname{Ann}(v) = (x^2 + 1)$: bu ideal, içindeki en küçük dereceli monik $g$ için $(g)$'dir ve $g = x^2 + 1$. @prop:modh-cyclic gereğince $V_T \cong \mathbb{R}[x]/(x^2 + 1)$.
:::

::: solution exr:modh-cokernel
$A$ için: $A(u, v) = (u + 2v)(2, 1)$. Çekirdek $\mathbb{Z}(2, -1)$, görüntü $\mathbb{Z}(2, 1)$'dir. $\mathbb{Z}^2$'den $\mathbb{Z}$'ye giden örten $\psi(a, b) = a - 2b$ dönüşümünün çekirdeği $\mathbb{Z}(2, 1)$'dir, bu yüzden koçekirdek $\cong \mathbb{Z}$'dir.

$B$ için: çekirdek $0$'dır, görüntü $2\mathbb{Z} \oplus 4\mathbb{Z}$'dir ve koçekirdek $\mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür.
:::

::: solution exr:modh-isomorphism-proof
1. $K = \ker\varphi$ olsun. $m + K = m' + K$ ise $m - m' \in K$, yani $\varphi(m) = \varphi(m')$ ve $\bar\varphi$ iyi tanımlıdır. Bir homomorfizmadır: $\bar\varphi(r(m + K) + (m' + K)) = \varphi(rm + m') = r\varphi(m) + \varphi(m')$. $\bar\varphi(m + K) = 0$ ise $m \in K$ ve $m + K$, $M/K$'nın sıfırıdır. Yani $\bar\varphi$ birebirdir. Görüntüsü $\operatorname{im}\varphi$'dir.
2. $A = 4\mathbb{Z}$ ve $B = 6\mathbb{Z}$ ile: $A + B = 2\mathbb{Z}$ ve $A \cap B = 12\mathbb{Z}$. Yani $(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong 4\mathbb{Z}/12\mathbb{Z}$, bu da $4$ tarafından üretilen, mertebesi $3$ olan devirli bir gruptur.
3. $N$ üzerinde $p(n) = n$ olan bir $p: M \to N$ homomorfizması olsun (@prop:modh-summand). Onun $L$'ye kısıtlaması, $N$'yi sabit bırakan bir $L \to N$ homomorfizmasıdır, bu yüzden $N$, $L$'nin bir direkt toplam terimidir. Karşıtı yanlıştır: $N = L = 2\mathbb{Z}$, $L$'nin bir direkt toplam terimidir ama $M = \mathbb{Z}$'nin değildir (@ex:modh-not-summand).
:::

::: solution exr:modh-rank-proof
1. $\varphi: R^m \to R^n$ örten, $\mathfrak{m}$ bir maksimal ideal ve $k = R/\mathfrak{m}$ olsun. @thm:modh-rank ispatındaki gibi $\varphi$, $k$-doğrusal bir $k^m \cong R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n \cong k^n$ dönüşümü üretir. $\varphi$ örten olduğu için bu da örtendir. $k^n$'ye örten bir doğrusal dönüşümün rankı $n$'dir ve rankı en çok $m$'dir. Yani $m \geq n$.
2. $n$ ranklı bir serbest modül $m$ elemanla gerilirse @prop:modh-quotient-of-free örten bir $R^m \to R^n$ dönüşümü verir. Yani $m \geq n$.
3. İspat bir maksimal ideale ihtiyaç duyar ve sıfır halkanın maksimal ideali yoktur: tek ideali halkanın kendisidir. Sıfır halka üzerinde her modül $0$'dır, bu yüzden her $m$ ve $n$ için $R^m \cong R^n$.
:::

::: solution exr:modh-splitting-lemma
$k(m) = (r(m), g(m))$ koyalım. Bu, bir $M \to N \oplus P$ homomorfizmasıdır.

Birebirdir. $r(m) = 0$ ve $g(m) = 0$ ise $M$'deki tamlık gereğince bir $n$ için $m = f(n)$ olur. O zaman $n = rf(n) = r(m) = 0$, yani $m = 0$.

Örtendir. $(n, p)$ verilsin, $g(m_0) = p$ olan bir $m_0$ seçelim ve $m = m_0 + f(n - r(m_0))$ koyalım. O zaman $gf = 0$ olduğundan $g(m) = p$ ve $r(m) = r(m_0) + n - r(m_0) = n$.

$h = k^{-1}$ olsun. $k(f(n)) = (rf(n), gf(n)) = (n, 0)$ olduğundan $h(n, 0) = f(n)$ bulunur. $k(h(n, p)) = (n, p)$ ikilisinin ikinci bileşeni $g(h(n, p))$'dir, yani $g(h(n, p)) = p$.
:::

::: solution exr:modh-not-finitely-generated
1. $I = (f_1, \dots, f_k)$ olsun. $f_i$'ler yalnızca sonlu sayıda değişken kullanır; bunlar $x_1, \dots, x_N$ arasında olsun. O zaman bazı $g_i \in R$ için $x_{N+1} = \sum_i g_i f_i$. $x_1, \dots, x_N$'yi $0$'a gönderen ve diğer değişkenleri sabit bırakan $R \to R$ halka homomorfizmasını uygulayın. Her $f_i$, $I$ içindedir, yani sabit terimi $0$'dır ve $0$'a gönderilir. Sol taraf $x_{N+1}$ sabit kalır. Yani $x_{N+1} = 0$ olur ve bu yanlıştır.
2. $R$ modülü $1$ tarafından üretilir ve alt modülü $I$ sonlu üreteçli değildir.
3. $R \to R/I$, $r \mapsto r(1 + I)$ dönüşümünün çekirdeği $I$'dir. Bu üreteç için bir sunum matrisinin $I$'yı geren sonlu sayıda sütunu olurdu ve 1. madde bunu dışlar.
:::

::: solution exr:modh-noether
Bir çözüm, izomorfizma teoremlerinin [@noether1927] içinde göründüğü kısmı belirtir ve orada hangi varsayımların yapıldığını listeler. Liste şunları içerir: bir modül, ona etki eden bir operatör kümesi, operatörlerin kendi içine gönderdiği alt modüller ve toplamı ve operatörleri koruyan dönüşümler. Sonra bunları @thm:modh-isomorphism-theorems teoreminin varsayımlarıyla karşılaştırır ve makalenin hangilerine ihtiyaç duymadığını söyler, örneğin skalerlerin değişmeli bir halka olmasına. Bizim sözlerimizle birinci teorem şöyle okunur. $\varphi$, $M$'den $N$'ye örten bir homomorfizma ise $N$, $M$'nin, $\varphi$'nin $0$'a gönderdiği elemanlardan oluşan alt modüle göre bölüm modülüne izomorftur. Alıştırmanın amacı, makalenin teoremleri modüller için bir kez ispatlaması ve sonra idealler için kullanmasıdır.
:::

::: solution exr:modh-projective
1. Bu, @prop:modh-free-splits önermesidir.
2. $P$ projektif olsun. @prop:modh-quotient-of-free gereğince $F$ serbest olmak üzere örten bir $\pi: F \to P$ vardır. $0 \to \ker\pi \to F \to P \to 0$ dizisi parçalanır, yani @thm:modh-split gereğince $F \cong \ker\pi \oplus P$ ve $P$, $F$'nin bir direkt toplam terimidir. Tersine, $F = P \oplus Q$ serbest olsun ve $0 \to N \to M \xrightarrow{g} P \to 0$ tam olsun. $M \oplus Q$'dan $P \oplus Q = F$'ye giden örten $g'(m, q) = (g(m), q)$ dönüşümü 1. madde gereğince parçalanır: $g's' = \mathrm{id}$ olan bir $s'$ vardır. $s'(p, 0) = (m, q)$ yazalım. O zaman $(g(m), q) = (p, 0)$, yani $s(p) = m$, $gs = \mathrm{id}_P$ olan bir $s: P \to M$ homomorfizması tanımlar.
3. $\mathbb{Z}$ üzerinde $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisi parçalanmaz (@ex:modh-split), bu yüzden $\mathbb{Z}/n$ projektif değildir. $\mathbb{Z}/n$ üzerinde $\mathbb{Z}/n$ modülü, tabanı $1$ olan serbest bir modüldür, yani projektiftir. $\mathbb{Z}/6 = \{0, 3\} \oplus \{0, 2, 4\}$ içinde (@ex:modh-z6) iki parça da $\mathbb{Z}/6$-alt modüldür. Yani $\{0, 2, 4\}$, serbest $\mathbb{Z}/6$-modül $\mathbb{Z}/6$'nın bir direkt toplam terimidir ve 2. madde gereğince projektiftir. @ex:modh-free örneğinin 4. maddesi gereğince serbest değildir.
:::

::: solution exr:modh-zmodule-compute
1. `Order` birinci matris için $20$ döndürür, çünkü determinantı $-20$'dir. İkinci matrisin rankı $1$'dir: ikinci satırı birinci satırın $\tfrac32$ katıdır, bu yüzden basamak biçiminin ikinci satırında pivot yoktur ve modül sonsuzdur. Üçüncü matrisin determinantı $-3$'tür ve mertebe $3$'tür.
2. Basamak biçimi $H = \begin{pmatrix} 2 & 0 \\ -2 & 10 \end{pmatrix}$'dır, bu yüzden `Elements`, $0 \leq v_1 \leq 1$ ve $0 \leq v_2 \leq 9$ olan $20$ tane $(v_1, v_2)$ vektörünü listeler. $e_1$'in sınıfının mertebesi $10$'dur. Bir $te_1$ katı yalnızca $t = 2s$ çift ise gerilen uzayın içindedir. O zaman $(2s, 0) - s(2, -2) = (0, 2s)$, $\mathbb{Z}(0, 10)$ içinde olmalıdır, yani $5 \mid s$. Dolayısıyla hiçbir elemanın mertebesi $20$ değildir ve modül devirli değildir. Bölüm 9, bunun $\mathbb{Z}/2 \oplus \mathbb{Z}/10$ olduğunu gösterir.
3. Her $N$ için $10^5$ matrisle yapılan bir çalıştırma şu oranları verdi. $N = 5$ için: modüllerin $0.0408$'i $0$, $0.0559$'u sonsuzdu. $N = 20$ için: $0.0029$ ve $0.0059$. $N = 100$ için: $0.0001$ ve $0.0005$. $N$ büyüdükçe iki oran da hızla düşer, çünkü determinant daha fazla değere yayılır. Yani rastgele bir tam sayı matrisi neredeyse her zaman birden çok elemanı olan sonlu bir modül sunar.
:::
