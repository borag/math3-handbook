---
title: Çözümler
source: content/F6-category-theory/06-adjunctions/solutions.md
source_hash: "9dd1222b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:adj-free
1. $3$ harfli serbest gruptan $\mathbb{Z}/2$'ye bir homomorfizma, $3$ harften $\mathbb{Z}/2$'ye bir fonksiyondur, bu yüzden $2^3 = 8$ tanedir. Bir $\mathbb{Z}^3 \to \mathbb{Z}/2$ homomorfizması $3$ taban vektörünün görüntüleriyle belirlenir, bu yüzden bunlar da $8$ tanedir.
2. $\bar\varphi(a b a^{-1}) = (1\,2)(1\,2\,3)(1\,2)$. Sağdan sola, $1 \mapsto 2 \mapsto 3 \mapsto 3$, $2 \mapsto 1 \mapsto 2 \mapsto 1$ ve $3 \mapsto 3 \mapsto 1 \mapsto 2$. Böylece değer $(1\,3\,2)$ olur.
3. $F(u)$, $c$ üretecini $b$ harfine gönderir, dolayısıyla $c^n$'yi $b^n$'ye gönderir. $\varphi(\bar\varphi \circ F(u))$ fonksiyonu, $\bar\varphi \circ F(u)$ homomorfizmasının $c$ harfine kısıtlamasıdır, bu yüzden $c$'yi $\bar\varphi(b) = (1\,2\,3)$'e gönderir.
:::

::: answer chk:adj-definition
1. $\varepsilon_A$, $\sum_a n_a e_a$ elemanını $A$ içindeki $\sum_a n_a a$ toplamına gönderen homomorfizmadır. $A = \mathbb{Z}/7$ için $\varepsilon_A(3 e_1 - 2 e_5) = 3 \cdot 1 - 2 \cdot 5 = -7 \equiv 0$.
2. $F(\eta_S)(s)$, harfi $F(S)$ içindeki tek harfli $s$ kelimesi olan tek harfli kelimedir. Kobirim $\varepsilon_{F(S)}$, $F(S)$ içindeki bir kelimenin harflerini çarpar, bu yüzden bu kelimeyi $s$'ye gönderir. Dolayısıyla $\varepsilon_{F(S)} \circ F(\eta_S)$ her üreteci sabit bırakır ve birim morfizmadır.
3. $F(f)$ her $s$ harfini $F(U(G))$ içindeki $f(s)$ harfine gönderir ve $\varepsilon_G$ bu harfi $G$ içindeki $f(s)$ elemanına gönderir. Yani $\varepsilon_G \circ F(f)$, harfler üzerinde $f$ ile uyuşan bir homomorfizmadır. @thm:pres-universal gereğince bu $\bar f$'dir.
:::

::: answer chk:adj-gallery
1. $Q_8$'in komütatör alt grubu $\{\pm 1\}$'dir, bu yüzden $Q_8^{\mathrm{ab}} = Q_8/\{\pm 1\} \cong (\mathbb{Z}/2)^2$. Bir $(\mathbb{Z}/2)^2 \to \mathbb{Z}/4$ homomorfizması iki üreteci mertebesi en çok $2$ olan elemanlara, yani $0$ ve $2$'ye gönderir. Böylece $2 \cdot 2 = 4$ homomorfizma vardır.
2. $f_\ast(\{1\}) = \{a\}$, $f^\ast(\{a\}) = \{1, 2\}$, $\forall_f(\{1, 3\}) = \{b\}$, çünkü $a$'nın $\{1, 2\}$ lifi $\{1, 3\}$ içinde değildir; ayrıca $\forall_f(\{1, 2\}) = \{a\}$.
3. Birim, $\ast$'ı $Y$'den $X \times Y$'ye giden $y \mapsto (\ast, y)$ fonksiyonuna gönderir. $X \times Y \to Z$ biçiminde $3^{2 \cdot 2} = 81$ fonksiyon vardır ve $X \to Z^Y$ biçiminde $(3^2)^2 = 81$ fonksiyon vardır.
:::

::: answer chk:adj-reflective
1. Burulma alt grubu $\mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$'dir, çünkü $\mathbb{Q}/\mathbb{Z}$'nin her elemanının mertebesi sonludur. Bu yüzden yansıma $\mathbb{Z}^2$'dir.
2. $X$'in boş olmayan her açık kümesi $1$'i içerir, bu yüzden boş olmayan herhangi iki açık küme her zaman kesişir. $X$'ten bir Hausdorff uzayına giden sürekli bir $f$ dönüşümü iki değer alsaydı, bu değerlerin ayrık açık komşulukları ayrık ve boş olmayan açık kümelere geri çekilirdi. Yani $f$ sabittir. Bu yüzden Hausdorff yansıması bir noktadır ve $3$ noktalı ayrık bir uzaya $3$ sürekli dönüşüm vardır.
3. Birim $S \to U(D(S))$ birim fonksiyondur, yani bir izomorfizmadır, bu yüzden @thm:adj-reflective gereğince $D$ tam sadıktır. Kobirim $D(U(X)) \to X$ yalnızca $X$ ayrık olduğunda bir izomorfizmadır, bu yüzden $U$ tam sadık değildir. Gerçekten de $2$ noktalı aşikâr bir uzaydan $2$ noktalı ayrık bir uzaya giden birim fonksiyon sürekli değildir.
:::

::: answer chk:adj-preserves
1. $S \sqcup T$, $\mathsf{Set}$ içinde $S$ ve $T$'nin bir koçarpımıdır. Sol eşlenik $\mathbb{Z}[-]$ koçarpımları korur, bu yüzden $\mathbb{Z}[S \sqcup T]$, $\mathsf{CRing}$ içinde $\mathbb{Z}[S]$ ve $\mathbb{Z}[T]$'nin bir koçarpımıdır. Koçarpımlar izomorfizma farkıyla tektir, bu yüzden $\mathbb{Z}[S \sqcup T] \cong \mathbb{Z}[S] \otimes \mathbb{Z}[T]$.
2. Hayır. Bir sol eşlenik koçarpımları korur. $\mathbb{Z}$ ile $\mathbb{Z}$'nin $\mathsf{Ab}$ içindeki koçarpımı değişmeli olan $\mathbb{Z} \oplus \mathbb{Z}$'dir, ama $\mathsf{Grp}$ içindeki koçarpımları değişmeli olmayan $\mathbb{Z} \ast \mathbb{Z}$ serbest grubudur. Bu yüzden $I$ bu koçarpımı korumaz ve bir sol eşlenik değildir.
3. $U$'nun bir sol eşleniği $D$ vardır, bu yüzden bütün limitleri korur. Bir sağ eşleniği $I$ vardır, bu yüzden bütün kolimitleri korur.
:::

::: answer chk:adj-galois
1. $3n \le k$ ancak ve ancak $n \le k/3$ ise, yani $n \le \lfloor k/3 \rfloor$ ise doğrudur. Bu yüzden üst eşlenik $k \mapsto \lfloor k/3 \rfloor$'tür. Aynı biçimde $k \le 3n$ ancak ve ancak $\lceil k/3 \rceil \le n$ ise doğrudur, bu yüzden $m$'nin alt eşleniği $k \mapsto \lceil k/3 \rceil$'tür.
2. Zincir bir tam kafestir. @prop:adj-galois-meets önermesinin duali gereğince, monoton bir fonksiyonun üst eşleniği ancak ve ancak bütün en küçük üst sınırları koruyorsa vardır. Bir zincir üzerindeki monoton bir fonksiyon ikili olanları korur, boş kümenin en küçük üst sınırı ise $0$'dır, bu yüzden koşul $f(0) = 0$'dır. Bu fonksiyonlar $f(0) = 0 \le f(1) \le f(2)$ olanlardır ve bunlar $6$ tanedir.
3. $\{1, 2, 3\}$'ün kapalı alt kümeleri $\varnothing$, $\{1, 2\}$, $\{3\}$ ve $\{1, 2, 3\}$'tür. $\{a, b, c\}$'nin kapalı alt kümeleri $\varnothing$, $\{a\}$, $\{b\}$ ve $\{a, b\}$'dir. O zaman $f_\ast(\{1\} \cap \{2\}) = \varnothing$ ama $f_\ast(\{1\}) \cap f_\ast(\{2\}) = \{a\}$.
:::

::: answer chk:adj-equivalence
1. $\mathcal{C}_1$, liflerin birleşimleri olan $\varnothing$, $\{1, 2\}$, $\{3\}$ ve $\{1, 2, 3\}$ kümelerini içerir. $\mathcal{D}_1$, görüntünün alt kümeleri olan $\varnothing$, $\{a\}$, $\{b\}$ ve $\{a, b\}$ kümelerini içerir.
2. Birim, $S$'nin birim fonksiyonudur, bu yüzden $\mathcal{C}_1$ bütün $\mathsf{Set}$'tir. Kobirim $D(U(X)) \to X$ ancak ve ancak $X$ ayrık ise bir izomorfizmadır. Bu yüzden $\mathcal{D}_1$ ayrık uzaylar kategorisidir ve $\mathsf{Set}$ ona denktir.
3. $X \to \{1, 2\}$ biçiminde $2! = 2$ birebir örten fonksiyon vardır ve her seçim bir eşlenik denklik verir. Gerçekten, $R(X)$ $\mathsf{FinOrd}$ içinde olduğundan $R(\beta_X) = \beta_{R(X)} \circ \beta_X \circ \beta_X^{-1} = 1$, ve $A$ $\mathsf{FinOrd}$ içinde olduğunda $\beta_{I(A)} = 1$. Kobirim olarak birim doğal dönüşüm alındığında bunlar iki üçgen özdeşliğidir.
:::

## Alıştırmalar

::: solution exr:adj-free-abelian-counit
Birim $a$'yı $e_a$'ya ve $b$'yi $e_b$'ye gönderir. Kobirim $\sum_x n_x e_x$ elemanını $\mathbb{Z}/3$ içindeki $\sum_x n_x x$'e gönderir, burada $x$, $0, 1, 2$ değerlerini alır. Böylece $\varepsilon_A(2 e_1 + e_2) = 2 + 2 = 4 \equiv 1$. Dönüşüm örtendir, çünkü $\varepsilon_A(e_x) = x$. Birebir değildir, çünkü $\varepsilon_A(e_0) = 0$ iken $e_0 \ne 0$.
:::

::: solution exr:adj-coproduct-count
$X \sqcup Y \to Z$ biçiminde $3^3 = 27$ fonksiyon ve $3^2 \cdot 3^1 = 27$ çift vardır. $Z \to X \times Y$ biçiminde $(2 \cdot 1)^3 = 8$ fonksiyon ve $2^3 \cdot 1^3 = 8$ çift vardır. İlk eşitlik $\sqcup \dashv \Delta$ eşlenikliğidir, ikincisi $\Delta \dashv \times$ eşlenikliğidir.
:::

::: solution exr:adj-floor
Bir $k$ tam sayısı için $k \le \lfloor r + n \rfloor$ ancak ve ancak $k \le r + n$ ise, yani $k - n \le r$ ise, yani $k - n \le \lfloor r \rfloor$ ise, yani $k \le \lfloor r \rfloor + n$ ise doğrudur. Altlarında aynı tam sayılar bulunan iki tam sayı eşittir. İkinci özdeşlik için, $k \le \lfloor \lfloor r \rfloor / m \rfloor$ ancak ve ancak $k \le \lfloor r \rfloor / m$ ise, yani $km \le \lfloor r \rfloor$ ise doğrudur. $km$ bir tam sayı olduğundan bu, ancak ve ancak $km \le r$ ise, yani $k \le r/m$ ise, yani $k \le \lfloor r/m \rfloor$ ise doğrudur.
:::

::: solution exr:adj-dihedral
$r s r^{-1} s^{-1} = r^2$ komütatörü komütatör alt grubunun içindedir, bu yüzden bu alt grup $\{1, r^2\}$'yi içerir. $D_4/\{1, r^2\}$ bölüm grubunun mertebesi $4$'tür ve her elemanının mertebesi en çok $2$'dir, bu yüzden değişmelidir ve $(\mathbb{Z}/2)^2$'ye izomorftur. Böylece komütatör alt grubu $\{1, r^2\}$'dir ve $D_4^{\mathrm{ab}} \cong (\mathbb{Z}/2)^2$. @prop:adj-abelianization gereğince $D_4 \to \mathbb{C}^{\times}$ homomorfizmaları, $(\mathbb{Z}/2)^2 \to \mathbb{C}^{\times}$ homomorfizmalarıdır. Her üreteç $1$'e ya da $-1$'e gider, bu yüzden $4$ tane vardır.
:::

::: solution exr:adj-group-ring
Bir $h$ halka homomorfizması, tersi $e_{g^{-1}}$ olan $e_g$ tersinir elemanını bir tersinir elemana gönderir ve $h(e_g e_{g'}) = h(e_{g g'})$ olur, bu yüzden $g \mapsto h(e_g)$ bir $G \to R^{\times}$ grup homomorfizmasıdır. Tersine, $k \colon G \to R^{\times}$ bir homomorfizma olsun. $\mathbb{Z}[G]$, $e_g$ üzerinde serbest bir değişmeli grup olduğundan $h(\sum_g a_g e_g) = \sum_g a_g k(g)$ toplamsal dönüşümü iyi tanımlıdır. Tabanda çarpımsaldır, çünkü $h(e_g e_{g'}) = k(g g') = k(g) k(g')$, bu yüzden çift doğrusallıkla bir halka homomorfizmasıdır ve $h(e_1) = 1$. $e_g$'ler $\mathbb{Z}[G]$'yi gerdiğinden, $h(e_g) = k(g)$ olan tek halka homomorfizması odur. Bir $u \colon G' \to G$ grup homomorfizması ve bir $v \colon R \to R'$ halka homomorfizması için, @eq:adj-natural eşitliğinin iki tarafı da $g'$ elemanını $v(h(e_{u(g')}))$ elemanına gönderir, bu yüzden birebir örten fonksiyon doğaldır. Birim $G \to \mathbb{Z}[G]^{\times}$, $g \mapsto e_g$'dir. Kobirim $\mathbb{Z}[R^{\times}] \to R$, $\sum a_u e_u$'yu $\sum a_u u$'ya gönderir.
:::

::: solution exr:adj-pi0
1. $x \in X$ olsun ve $U$, $x$'in yol bağlantılı bir açık komşuluğu olsun. $U$'nun her noktası $x$'e bir yolla bağlanır, bu yüzden $U$, $x$'in yol bileşeninin içindedir. Dolayısıyla yol bileşenleri açıktır. Ayrık bir uzaya giden sürekli bir $f$ dönüşümü her yol bileşeni üzerinde sabittir, çünkü bir yolun görüntüsü bağlantılıdır ve ayrık bir uzayın bağlantılı alt kümesi bir noktadır. Tersine, $f$ her yol bileşeni üzerinde sabitse, $f^{-1}(V)$ yol bileşenlerinin bir birleşimidir ve bu açıktır.
2. Madde 1 gereğince $X \to D(S)$ sürekli dönüşümleri, bir noktayı yol bileşenine gönderen $q \colon X \to \pi_0(X)$ fonksiyonu ile bileşkesi alınmış $\pi_0(X) \to S$ fonksiyonlarıdır. Sürekli bir $u \colon X' \to X$ dönüşümü yol bileşenlerini yol bileşenlerine gönderir, bu yüzden $\pi_0$ bir funktördür. @eq:adj-natural eşitliğinin iki tarafı da $q$ ile ve kümeler arasındaki fonksiyonlarla aynı sırada bileşke alır, bu yüzden birebir örten fonksiyon doğaldır.
3. $\mathbb{Q}$ içindeki bir yolun görüntüsü bağlantılı bir alt kümedir ve $\mathbb{Q}$'nun bağlantılı alt kümeleri noktalardır. Yani her yol bileşeni bir noktadır ve $\pi_0(\mathbb{Q}) = \mathbb{Q}$. $0$'da $1$, başka yerlerde $0$ olan fonksiyon her yol bileşeni üzerinde sabittir, ama sürekli değildir, çünkü $\{0\}$, $\mathbb{Q}$ içinde açık değildir.
:::

::: solution exr:adj-fractions
Cisimler arasındaki bütün homomorfizmalar birebirdir, bu yüzden $\mathsf{Field}$, $\mathsf{Dom}_1$'in tam alt kategorisidir. $R$ bir tamlık bölgesi ve $K$ bir cisim olsun. @thm:idom-universal gereğince, birebir her $\varphi \colon R \to K$ homomorfizması, tek bir $\Phi \colon \operatorname{Frac} R \to K$ cisim homomorfizması için $\Phi \circ \iota$ biçimindedir, burada $\iota(a) = a/1$. Yani $(\operatorname{Frac} R, \iota)$, $R$'den içerme funktörüne giden evrensel bir oktur ve @thm:adj-universal-arrows birimi $\iota$ olan sol eşlenik $\operatorname{Frac}$'i verir. Dolayısıyla $\mathsf{Field}$, $\mathsf{Dom}_1$ içinde yansıtıcıdır. $\mathbb{Z} \to \mathbb{Z}[i]$ içermesi, $\mathbb{Q} \to \mathbb{Q}(i)$, $a/b \mapsto a/b$ içermesine gider.
:::

::: solution exr:adj-ring-forgetful
Bir sol eşlenik başlangıç nesnesini başlangıç nesnesine gönderir. Başlangıç halkası, kümesi sonsuz olan $\mathbb{Z}$'dir ve başlangıç değişmeli grubu, kümesi tek noktalı olan $\{0\}$'dır. Başlangıç kümesi boştur, bu yüzden iki unutkan funktörün hiçbiri sol eşlenik değildir. $\mathsf{Ab} \to \mathsf{Grp}$ içermesinin @prop:adj-abelianization gereğince $(-)^{\mathrm{ab}}$ sol eşleniği vardır, bu yüzden @thm:adj-preserves-limits gereğince limitleri korur. Doğrudan: değişmeli grupların çarpımı değişmelidir ve $\mathsf{Grp}$ içindeki çarpımdır. İki homomorfizmanın eşitleyicisi her iki kategoride de $\{x : f(x) = g(x)\}$ alt grubudur.
:::

::: solution exr:adj-mono
$m \colon Y \to Y'$ bir monomorfizma olsun ve $G(m) \circ a = G(m) \circ b$ olacak biçimde $a, b \colon X \to G(Y)$ alalım. $u = 1$ için @eq:adj-natural-inverse eşitliğinden $\varphi^{-1}(G(m) \circ a) = m \circ \varphi^{-1}(a)$ ve $b$ için de aynısı olur. Bu yüzden $m \circ \varphi^{-1}(a) = m \circ \varphi^{-1}(b)$, dolayısıyla $\varphi^{-1}(a) = \varphi^{-1}(b)$ ve $a = b$. $\mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü bir sağ eşleniktir, bu yüzden $\mathsf{Grp}$'un her monomorfizmasını $\mathsf{Set}$'in bir monomorfizmasına, yani birebir bir fonksiyona gönderir. Değişmelileştirme bir sol eşleniktir ve birebir $A_3 \to S_3$ içermesini, monomorfizma olmayan $\mathbb{Z}/3 \to \mathbb{Z}/2$ sıfır homomorfizmasına gönderir.
:::

::: solution exr:adj-two-origins
İki orijinli doğruda $1/n$ noktalarının dizisi hem $0_1$ hem de $0_2$ orijinlerine yakınsar. Bir Hausdorff uzayında limitler tektir, bu yüzden bir Hausdorff uzayına giden sürekli her dönüşüm $0_1$ ve $0_2$'yi aynı noktaya gönderir. $0_1$ ile $0_2$'yi özdeşleştiren bölüm uzayı, bir Hausdorff uzayı olan $\mathbb{R}$'dir. Yani yansıma, iki orijini de $0$'a gönderen dönüşümle birlikte $\mathbb{R}$'dir. $\mathbb{R}$ üzerindeki sonlu tümleyenler topolojisinde boş olmayan herhangi iki açık küme her zaman kesişir. Bir Hausdorff uzayına giden sürekli bir $f$ iki değer alsaydı, bu değerlerin ayrık açık komşulukları ayrık ve boş olmayan açık kümelere geri çekilirdi. Yani $f$ sabittir ve yansıma bir noktadır.
:::

::: solution exr:adj-representable
$F \dashv G$ ise eşleniklik gereğince $\mathcal{C}(X, G(-)) \cong \mathcal{D}(F(X), -)$, yani funktör $F(X)$ ile temsil edilir. Tersine, $\mathcal{C}(X, G(-))$ funktörü $A$ ile temsil edilsin ve $\alpha \colon \mathcal{D}(A, -) \Rightarrow \mathcal{C}(X, G(-))$ doğal bir izomorfizma olsun. @cor:yon-covariant gereğince $\alpha$, $\eta = \alpha_A(1_A) \colon X \to G(A)$ elemanıyla verilir ve $\alpha_Y(h) = G(h) \circ \eta$. $\alpha_Y$ birebir örten olduğundan, her $f \colon X \to G(Y)$ morfizması, tek bir $h$ için $G(h) \circ \eta$ biçimindedir. Yani $(A, \eta)$ evrensel bir oktur ve bu, $\eta$'nın funktörün bir evrensel elemanı olduğu anlamına gelir. Her $X$ için böyle bir eleman varsa @thm:adj-universal-arrows sol eşleniği verir.
:::

::: solution exr:adj-polarity
1. İki koşul da bütün $a \in A$ ve $b \in B$ için $(a, b) \in R$ olduğunu söyler.
2. İki fonksiyon içermeleri ters çevirir, bu yüzden $\mathcal{P}(X)$ ile $\mathcal{P}(Y)^{\mathrm{op}}$ arasında bir Galois bağlantısı oluştururlar. @prop:adj-galois-closure gereğince $A \mapsto A''$ bir kapanış operatörüdür, kapalı kümeler $B'$ kümeleridir ve iki fonksiyon, $X$'in ve $Y$'nin kapalı kümeleri arasında sırayı ters çeviren, birbirinin tersi olan birebir örten fonksiyonlardır. $B_i'$ kümelerinin kesişimi $(\bigcup B_i)'$ olur, bu yüzden kapalı kümeler kesişim altında kapalıdır. Dolayısıyla en büyük alt sınır kesişim, en küçük üst sınır birleşimin kapanışı olmak üzere bir tam kafes oluştururlar.
3. $A = \{2, 3\}$ için $A' = \{6, 12\}$, yani ortak katlar, ve $A'' = \{1, 2, 3, 6\}$, yani $6$ ile $12$'nin ortak bölenleridir. $A = \{4\}$ için $A' = \{4, 12\}$ ve $A'' = \{1, 2, 4\}$. Genel olarak $B'$, $B$'nin elemanlarının en büyük ortak böleninin bölenlerinden oluşan kümedir, ya da $B = \varnothing$ için bütün $X$'tir. Bu yüzden kapalı kümeler, $d$ değeri $\{1, 2, 3, 4, 6, 12\}$ içinde olmak üzere $d$'nin bölenlerinden oluşan altı kümedir.
:::

::: solution exr:adj-faithful
@thm:adj-reflective ispatına göre, $b \colon Y \to Y'$ için $G(b) = \varphi(b \circ \varepsilon_Y)$. $\varphi$ birebir örten olduğundan, $G(b) = G(b')$ ancak ve ancak $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$ ise doğrudur. Yani $G$ ancak ve ancak, bütün $Y'$ için $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$ ifadesi $b = b'$ sonucunu veriyorsa, yani her $\varepsilon_Y$ bir epimorfizma ise sadıktır. Dual olarak $F$ ancak ve ancak her $\eta_X$ bir monomorfizma ise sadıktır. $D \dashv U$ için kobirim $D(U(X)) \to X$ noktalar üzerindeki birim fonksiyondur, örtendir, bu yüzden $\mathsf{Top}$ içinde bir epimorfizmadır. $U$ da, ifadenin öngördüğü gibi, sadıktır.
:::

::: solution exr:adj-reflective-limits
1. $p_i \colon L \to D(i)$ limit konisi olsun. Her $D(i)$, $\mathcal{A}$ içindedir, bu yüzden $p_i$, bir $q_i \colon R(L) \to D(i)$ için $q_i \circ \eta_L$ biçiminde çarpanlara ayrılır. Teklik gereğince $q_i$'ler bir koni oluşturur, bu yüzden $p_i \circ s = q_i$ olan bir $s \colon R(L) \to L$ vardır. O zaman $p_i \circ s \circ \eta_L = p_i$, dolayısıyla $s \circ \eta_L = 1_L$. Ayrıca $\eta_L \circ s \circ \eta_L = \eta_L$ ve hem $\eta_L \circ s$ hem de $1_{R(L)}$, $\eta_L$'yi $\eta_L$ üzerinden çarpanlara ayırır, bu yüzden teklik gereğince eşittirler. Dolayısıyla $\eta_L$ bir izomorfizmadır ve $\mathcal{A}$ tam alt kategori olduğundan, $q_i$ konisiyle $R(L)$, $D$'nin $\mathcal{A}$ içindeki bir limitidir.
2. $s_i \colon D(i) \to S$ kolimit kokonisi olsun. $\mathcal{A}$ tam alt kategori olduğundan, $\eta_S \circ s_i \colon D(i) \to R(S)$ morfizmaları $\mathcal{A}$ içinde bir kokoni oluşturur. $\mathcal{A}$'nın bir $A$ nesnesi için, $D$'den $A$'ya giden kokoniler, $I \circ D$'den $I(A)$'ya giden kokonilerdir. Bunlar $S \to I(A)$ morfizmalarına, $\eta_S$'nin evrensel özelliği gereğince de $R(S) \to A$ morfizmalarına karşılık gelir. Yani $A$'ya giden her kokoni, $\eta_S \circ s_i$ morfizmaları üzerinden tek bir biçimde çarpanlara ayrılır ve $R(S)$, $D$'nin bir kolimitidir.
3. $\mathsf{Top}$ tam ve kotamdır (@thm:lim-top) ve @prop:adj-stone-cech gereğince $\mathsf{CHaus}$ yansıtıcıdır, bu yüzden madde 1 ve madde 2, $\mathsf{CHaus}$'un tam ve kotam olduğunu gösterir. İki kompakt Hausdorff uzayının koçarpımı, kompakt Hausdorff olan ayrık birleşimleridir, bu yüzden yansıma onu değiştirmez. Sayılabilir sonsuz sayıda noktanın koçarpımı, ayrık $\mathbb{N}$ uzayının yansıması olan $\beta \mathbb{N}$'dir.
:::

::: solution exr:adj-kan
1. $A \otimes B \to C$ homomorfizması, $A \times B \to C$ çift doğrusal dönüşümüdür ve bir $\beta$ çift doğrusal dönüşümü, $A$'dan $\operatorname{Hom}(B, C)$'ye giden $a \mapsto \beta(a, -)$ homomorfizmasıdır. $u \colon A' \to A$ ve $k \colon C \to C'$ ile bileşke almak iki tarafta da aynı biçimde etki eder, bu yüzden birebir örten fonksiyon doğaldır.
2. @thm:adj-preserves-limits gereğince sol eşlenik $- \otimes B$, direkt toplamlar ve koeşitleyici olan koçekirdekler gibi kolimitleri korur. Sağ eşlenik $\operatorname{Hom}(B, -)$, çarpımlar ve çekirdekler gibi limitleri korur.
3. $\mathbb{Z}/m$, $m \colon \mathbb{Z} \to \mathbb{Z}$ homomorfizmasının koçekirdeğidir. $\mathbb{Z}/n$ ile tensör çarpımı alıp $\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$ izomorfizmasını kullanınca, $\mathbb{Z}/m \otimes \mathbb{Z}/n$'nin, $\mathbb{Z}/n$ üzerinde $m$ ile çarpmanın koçekirdeği olduğunu buluruz. Bu çarpmanın görüntüsü $\gcd(m, n)$ ile üretilen alt gruptur, bu yüzden koçekirdek $\mathbb{Z}/\gcd(m, n)$'dir.
:::

::: solution exr:adj-lawvere
1. $\exists_p(A) \subseteq B$ ifadesi $(x, y) \in A$ olmasının $y \in B$ sonucunu verdiğini söyler, bu da $A \subseteq p^{-1}(B)$ demektir. $p^{-1}(B) \subseteq A$ ise $y \in B$ olmasının her $x$ için $(x, y) \in A$ sonucunu verdiğini söyler, bu da $B \subseteq \forall_p(A)$ demektir. Bunlar $f = p$ için @sec:adj-gallery kısmındaki $f_\ast$ ve $\forall_f$'dir.
2. Bir sol eşlenik en küçük üst sınırları, bir sağ eşlenik en büyük alt sınırları korur (@thm:adj-preserves-limits). $A = \{0\} \times Y$ ve $B = \{1\} \times Y$ için $\forall_p(A) = \forall_p(B) = \varnothing$ ama $\forall_p(A \cup B) = Y$.
3. İki taraf da, en az bir $x \in X$ için $(x, g(y')) \in A$ olan $y' \in Y'$ elemanlarının kümesidir.
:::

::: solution exr:adj-galois-compute
1. $f$'nin lifleri $\{0, 1\}$, $\{2\}$ ve $\{3\}$'tür. Böylece $f_\ast(\{0, 3\}) = \{0, 2\}$, yani $5$ maskesi, ve $\forall_f(\{0, 1, 2\}) = \{0, 1\}$, yani $3$ maskesi olur, çünkü $2$'nin lifi $\{3\}$, $\{0, 1, 2\}$ içinde değildir. Program aynı değerleri bulur.
2. $\{0, 1, 2, 3\}$'ün kapalı alt kümeleri liflerin $8$ birleşimidir. $f$ örten olduğundan, $\{0, 1, 2\}$'nin $8$ alt kümesinin hepsi kapalıdır. İki listenin de uzunluğu $8$'dir.
3. En büyük elemana giden sabit fonksiyon bütün en büyük alt sınırları korur, bu yüzden bir alt eşleniği vardır: $x \le G(y)$ her $y$ için doğrudur ve en küçük $y$ $\varnothing$'dir. Yani `LeftAdjoint`, $\varnothing$ değerli sabit fonksiyonu döndürür.
:::

::: solution exr:adj-lean-triangle
İlk ifade `right_triangle_components` alanıdır ve ikincisi, devriği `adj.unit.app _ ≫ G.map _` olarak yeniden yazan `homEquiv_unit` ile elde edilir:

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  rw [Adjunction.homEquiv_unit, adj.right_triangle_components]
```

İkinci ispat, @thm:adj-unit-counit içindeki $\varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)}$ hesabıdır.
:::
