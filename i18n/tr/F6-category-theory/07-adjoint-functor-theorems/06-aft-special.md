---
title: Özel eşlenik funktör teoremi
source: content/F6-category-theory/07-adjoint-functor-theorems/06-aft-special.md
source_hash: "ef04ba03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çözüm kümesi koşulu $G$ funktörüne bağlıdır ve her yeni funktör için büyüklük üzerine yeni bir sınır gerekir. Özel eşlenik funktör teoremi bu koşulu yalnızca $\mathcal{D}$ kategorisi üzerine konan iki koşulla değiştirir. Birincisi her nesnenin alt nesnelerini sınırlar, ikincisi morfizmaları birbirinden ayıran bir nesneler kümesi ister.

## Alt nesneler

::: definition def:aft-subobject (Alt nesne)
$X$, bir $\mathcal{C}$ kategorisinin nesnesi olsun. Bir $u \colon A \to A'$ izomorfizması için $m = m' \circ u$ ise $m \colon A \to X$ ve $m' \colon A' \to X$ [[monomorphism|monomorfizmaları]] denktir. $X$'e giden monomorfizmaların bir denklik sınıfına **alt nesne** (subobject) denir; böyle bir sınıf $X$'in bir alt nesnesidir. $X$'in alt nesnelerini $\operatorname{Sub}(X)$ ile yazarız ve bir $u$ morfizması için $m = m' \circ u$ ise $[m] \le [m']$ yazarız.
:::

::: lean def:aft-subobject
:::

$m = m' \circ u$ eşitliğindeki $u$ morfizması tektir, çünkü $m'$ bir monomorfizmadır. $u$ ayrıca bir monomorfizmadır, çünkü $m$ bir monomorfizmadır. $[m] \le [m']$ ve $[m'] \le [m]$ ise $m = m' \circ u$ ve $m' = m \circ u'$ olur. Bu durumda $m \circ u' \circ u = m$ ve $u' \circ u = 1$ elde edilir, aynı biçimde $u \circ u' = 1$ olur. Böylece $\le$, $\operatorname{Sub}(X)$ üzerinde bir kısmi sıralamadır. Dört örnek verelim.

1. $\mathsf{Set}$ kategorisinde monomorfizmalar birebir fonksiyonlardır (@thm:cat-mono-concrete). Bunlardan ikisi, ancak ve ancak görüntüleri aynıysa denktir. Yani $\operatorname{Sub}(X)$, içerme ile sıralanmış olarak $X$'in alt kümelerinin kümesidir. @fig:aft-subobjects içindeki resim $|X| = 3$ durumunu gösterir.
2. $\mathsf{Grp}$ kategorisinde monomorfizmalar birebir homomorfizmalardır ve $\operatorname{Sub}(G)$, $G$'nin alt gruplarının kümesidir.
3. $\mathsf{Top}$ kategorisinde monomorfizmalar birebir sürekli dönüşümlerdir. $X$'in bir alt nesnesi, alt uzay topolojisini kapsayan bir topolojiyle donatılmış bir $A$ alt kümesidir. Bu topoloji alt uzay topolojisi olmak zorunda değildir: ayrık bir uzaydan aşikâr topolojili bir uzaya giden birim dönüşüm bir monomorfizmadır.
4. $\mathsf{CHaus}$ kategorisinde bir $m \colon A \to K$ monomorfizması birebirdir, bunu tek noktalı uzaydan gelen dönüşümler gösterir. $A$'nın kapalı bir alt kümesinin görüntüsü kompakttır, dolayısıyla @thm:tcpt-compact-closed gereğince $K$'de kapalıdır. Böylece $m$, kapalı bir alt küme üzerine bir homeomorfizmadır ve $\operatorname{Sub}(K)$, $K$'nin kapalı alt kümelerinin kümesidir.

::: figure fig:aft-subobjects {fig=f6-aft-subobjects width=0.9}
$3$ elemanlı bir kümenin alt nesneleri, onun $8$ alt kümesidir. $\mathsf{Set}$ kategorisinde $X = \{1, 2, 3\}$ kümesine giden bir monomorfizma, birebir bir $m \colon \{1, \dots, k\} \to X$ fonksiyonudur. Bunlardan ikisi, $\{1, \dots, k\}$ kümesinin bir birebir örten fonksiyonuyla birbirinden elde ediliyorsa aynı alt nesneyi verir. Solda: $2$ elemanlı bir kümeden $\{1, 3\}$ alt kümesi üzerine giden ve $1$ ile $2$'nin yer değiştirmesiyle birbirinden elde edilen iki monomorfizma. Sağda: $X$'in $8$ alt kümesi Hasse diyagramıyla gösterilmiştir. Her alt kümenin yanında, görüntüsü o alt küme olan $\{1, \dots, k\} \to X$ monomorfizmalarının sayısı $k!$ yazılıdır. Program $k \le 3$ için $16$ tane birebir $\{1, \dots, k\} \to X$ fonksiyonunu listeler ve bunları, bir $\sigma$ birebir örten fonksiyonu için $m' = m \circ \sigma$ bağıntısıyla sınıflara ayırır. $8$ sınıf olduğunu, sınıfların görüntülerinin $8$ alt küme olduğunu ve $k$ elemanlı bir alt kümenin sınıfında $k!$ üye bulunduğunu kontrol eder.
:::

Bir denklik sınıfı öz sınıf olabilir, çünkü $A$ yerine onunla izomorf herhangi bir nesne alınabilir. Dolayısıyla $\operatorname{Sub}(X)$ ilk bakışta sınıflardan oluşan bir sınıftır. Yukarıdaki dört örnekte ise $\operatorname{Sub}(X)$ ile bir küme arasında birebir örten bir fonksiyon vardır.

::: definition def:aft-well-powered (İyi kuvvetli kategori)
Her $X$ nesnesi için, $X$'e giden ve $X$'in her alt nesnesinden bir üye içeren bir monomorfizmalar kümesi varsa $\mathcal{C}$ kategorisine **iyi kuvvetli** (well-powered) denir.
:::

::: lean def:aft-well-powered
:::

Yukarıdaki dört kategori iyi kuvvetlidir: $X$'in alt kümeleri, $G$'nin alt grupları, bir topolojiyle donatılmış $X$ alt kümeleri ve $K$'nin kapalı alt kümeleri her biri bir küme oluşturur. Halkalar, modüller ve vektör uzayları kategorileri de öyledir. $\mathsf{Ord}^{\mathrm{op}}$ kategorisi ise değildir. Bir ön sıralamanın her morfizması monomorfizmadır ve izomorf ordinaller eşittir, bu yüzden $\mathsf{Ord}^{\mathrm{op}}$ içinde $\alpha$'nın alt nesneleri $\beta \ge \alpha$ ordinalleridir. Bunlar bir öz sınıf oluşturur.

## Koayırıcı kümeler

::: definition def:aft-coseparating (Koayırıcı küme)
Birbirinden farklı her $f, g \colon X \to Y$ morfizma çifti için, $h \circ f \ne h \circ g$ olacak biçimde $q \in Q$ ve $h \colon Y \to q$ varsa, bir $\mathcal{C}$ kategorisinin nesnelerinden oluşan $Q$ kümesine **koayırıcı küme** (coseparating set) denir. $\{q\}$ bir koayırıcı küme ise $q$ nesnesine **koayırıcı** (coseparator) denir.
:::

::: lean def:aft-coseparating
:::

Üç örnek verelim.

1. $\mathsf{Set}$ kategorisinde $\{0, 1\}$ kümesi bir koayırıcıdır. $f(x) \ne g(x)$ ise $h \colon Y \to \{0, 1\}$ fonksiyonu $f(x)$'i $1$'e, diğer bütün noktaları $0$'a göndersin. O zaman $h(f(x)) = 1$ ve $h(g(x)) = 0$ olur.
2. $K$ cismi üzerindeki [[vector-space|vektör uzayları]] kategorisi $\mathsf{Vect}_K$ içinde $K$ uzayı bir koayırıcıdır. $f(v) \ne g(v)$ ise $w = f(v) - g(v) \ne 0$ olsun. $\{w\}$ kümesini $Y$'nin bir tabanına tamamlayın ve $h$, $h(w) = 1$ olan ve diğer taban vektörlerinde $0$ olan [[linear-functional|doğrusal fonksiyonel]] olsun. O zaman $h(f(v)) - h(g(v)) = 1$ olur.
3. $\mathsf{CHaus}$ kategorisinde $[0, 1]$ aralığı bir koayırıcıdır. $Y$ içinde $f(x) \ne g(x)$ ise $\{f(x)\}$ ve $\{g(x)\}$ kapalı kümeleri ayrıktır ve @thm:sax-compact-normal gereğince $Y$ normaldir. Urysohn lemması (@thm:ury-urysohn), $h(f(x)) = 0$ ve $h(g(x)) = 1$ olan sürekli bir $h \colon Y \to [0, 1]$ dönüşümü verir. @fig:aft-coseparator içindeki resim, $h$'nin açıkça yazılabildiği bir durumu gösterir.

::: figure fig:aft-coseparator {fig=f6-aft-coseparator width=0.9}
Kompakt Hausdorff uzayları arasındaki iki dönüşümü ayıran, $[0, 1]$ içine giden bir dönüşüm. $[0, 1]$ aralığından $S^1$ çemberine giden $f(t) = e^{i \pi t}$ ve $g(t) = e^{-i \pi t}$ dönüşümleri farklıdır: $f$ çemberin üst yarısı boyunca, $g$ alt yarısı boyunca, $1$'den $-1$'e gider. Solda: çember üzerindeki iki yol. Sağda: iki sürekli $S^1 \to [0, 1]$ dönüşümü olan $h(z) = (1 + \operatorname{Im} z)/2$ ve $k(z) = (1 + \operatorname{Re} z)/2$ ile bileşkeler. $h \circ f$ ve $h \circ g$ bileşkeleri farklıdır, yani $h$, $f$ ile $g$'yi ayırır, ama $k \circ f = k \circ g$ olur. Program $t$'yi $201$ noktada örnekler. $h \circ f$ ve $h \circ g$ bileşkelerinin, $0$ ile $1$ arasında kalan ve uç nokta olmayan her $t$'de farklı olduğunu, her $t$'de $k \circ f = k \circ g$ olduğunu ve bütün değerlerin $[0, 1]$ içinde kaldığını kontrol eder.
:::

Koayırıcı kümesi olmayan tam kategoriler de vardır.

::: proposition prop:aft-grp-no-coseparator (Gruplar kategorisinin koayırıcı kümesi yoktur) {lean="none: the proof needs simple groups of every large cardinality, and Mathlib proves that alternating groups are simple only on finite sets"}
$\mathsf{Grp}$ kategorisinin bir koayırıcı kümesi yoktur.
:::

::: proof
$Q$ bir gruplar kümesi olsun ve $\kappa$, her $q \in Q$ için $\kappa > |q|$ olan sonsuz bir kardinal olsun. $|S| = \kappa$ olan bir $S$ kümesi alın ve $A$, yalnızca sonlu sayıda noktayı oynatan, $S$'nin çift permütasyonlarının grubu olsun. Her sonlu $F \subseteq S$ için $A_F \le A$, yalnızca $F$'nin noktalarını oynatan çift permütasyonlar olsun. Bu, $|F|$ nokta üzerindeki [[alternating-group|alterne grubun]] bir kopyasıdır.

$A$ grubu [[simple-group|basittir]]. $N \ne 1$ normal bir alt grup olsun ve $\sigma \in N$, $\sigma \ne 1$, $\sigma \in A_{F_0}$ olsun. $F \supseteq F_0$ ve $|F| \ge 5$ olan her sonlu $F$ için $N \cap A_F$ grubu $A_F$ içinde normaldir ve $\sigma$'yı içerir, dolayısıyla @thm:alt-an-simple gereğince $N \cap A_F = A_F$ olur. $A$'nın her elemanı böyle bir $A_F$ içinde bulunur, bu yüzden $N = A$ olur.

$S$'nin $b \ne c$ olan iki noktasını sabitleyin. $a \notin \{b, c\}$ olan $(a \ b \ c)$ $3$-devirleri $A$'nın $\kappa$ tane farklı elemanıdır, yani $|A| \ge \kappa$ olur. $f = 1_A$ olsun ve $g \colon A \to A$ her elemanı $1$'e göndersin, yani $f \ne g$ olur. $q \in Q$ için $h \colon A \to q$ olsun. Çekirdeği normaldir, dolayısıyla $1$ ya da $A$'dır. $|A| > |q|$ olduğundan $1$ değildir. Yani $h$ her elemanı $1$'e gönderir ve $h \circ f = h \circ g$ olur. Böylece $Q$ koayırıcı değildir.
:::

Dolayısıyla aşağıdaki özel teorem $\mathsf{Grp}$ için geçerli değildir, ama genel teorem @prop:aft-free-group gereğince geçerlidir. İki teorem farklı alanları kapsar.

## Teorem

İspat için bir lemma daha gerekir: virgül kategorileri koşulları miras alır. Limitleri koruyan bir funktör monomorfizmaları da korur, çünkü $m$, ancak ve ancak $1$, $1$, $m$, $m$ ile kurulan kare bir geri çekme karesi ise bir monomorfizmadır (@exr:lim-mono-kernel-pair).

::: lemma lem:aft-comma-special (Virgül kategorileri koşulları miras alır)
$\mathcal{D}$ tam ve iyi kuvvetli olsun ve bir $Q$ koayırıcı kümesi bulunsun. $G \colon \mathcal{D} \to \mathcal{C}$ limitleri koruyan bir funktör ve $X$, $\mathcal{C}$'nin bir nesnesi olsun. O zaman $(X \downarrow G)$ tam ve iyi kuvvetlidir ve $q \in Q$ ile $f \colon X \to G(q)$ olan $(q, f)$ ikililerinin $Q'$ kümesi, $(X \downarrow G)$'nin bir koayırıcı kümesidir.
:::

::: proof
Virgül kategorisi @lem:aft-comma-complete gereğince tamdır ve unutkan funktörü limitleri korur, dolayısıyla monomorfizmaları da korur. Her $\mathcal{C}(X, G(q))$ bir küme olduğu için $Q'$ bir kümedir.

$m \colon (A, a) \to (B, b)$ ve $m' \colon (A', a') \to (B, b)$, $(X \downarrow G)$'nin monomorfizmaları olsun. O zaman $m$ ve $m'$, $\mathcal{D}$'nin monomorfizmalarıdır. Bir $u$ izomorfizması için $m' = m \circ u$ olacak biçimde $\mathcal{D}$ içinde denk olduklarını varsayalım. O zaman $G(m) \circ G(u) \circ a' = G(m') \circ a' = b = G(m) \circ a$ olur. $G$ monomorfizmaları koruduğu için $G(u) \circ a' = a$ olur. Yani $u$ bir $(A', a') \to (A, a)$ morfizmasıdır ve $G(u^{-1}) \circ a = a'$ olduğundan $u^{-1}$ bir $(A, a) \to (A', a')$ morfizmasıdır. Böylece $u$, $(X \downarrow G)$ içinde bir izomorfizmadır ve $m$ ile $m'$ orada denktir. Şimdi $m_i \colon A_i \to B$, $\mathcal{D}$ içinde $\operatorname{Sub}(B)$'nin bir temsilciler kümesini dolaşsın. Her $i$ için $G(m_i) \circ a_i = b$ olan en çok bir $a_i$ vardır, çünkü $G(m_i)$ bir monomorfizmadır. $m = m_i \circ u$ ise $a_i = G(u) \circ a$ böyle bir morfizmadır. Dolayısıyla var olan $(A_i, a_i)$ ikilileri, $(B, b)$'nin alt nesnelerinin bir temsilciler kümesini verir ve $(X \downarrow G)$ iyi kuvvetlidir.

$h \ne k \colon (A, a) \to (B, b)$ olsun. O zaman $\mathcal{D}$ içinde $h \ne k$ olur, dolayısıyla $t \circ h \ne t \circ k$ olacak biçimde $q \in Q$ ve $t \colon B \to q$ vardır. O zaman $t$ bir $(B, b) \to (q, G(t) \circ b)$ morfizmasıdır ve $(q, G(t) \circ b) \in Q'$ olur.
:::

::: lean lem:aft-comma-special
:::

::: lemma lem:aft-special-initial (Koayırıcı kümeden başlangıç nesneleri)
$\mathcal{A}$, bir $Q$ koayırıcı kümesi olan tam ve iyi kuvvetli bir kategori olsun. O zaman $\mathcal{A}$'nın bir başlangıç nesnesi vardır.
:::

::: proof
$P = \prod_{q \in Q} q$ olsun ve izdüşümleri $\pi_q$ olsun. $P$'nin her alt nesnesinden bir üye içeren, $m_i \colon A_i \to P$, $i \in I$ monomorfizmalarının bir kümesini seçin. $M$, bacakları $n_i \colon M \to A_i$ ve $m \colon M \to P$ olan, bütün $m_i$ diyagramının limiti olsun. Yani her $i$ için $m = m_i \circ n_i$ olur. O zaman $m$ bir monomorfizmadır: $m \circ a = m \circ b$ ise $m_i \circ n_i \circ a = m_i \circ n_i \circ b$ olur, dolayısıyla her $i$ için $n_i \circ a = n_i \circ b$ olur ve limitteki teklikten $a = b$ çıkar. Böylece $[m]$, $\operatorname{Sub}(P)$'nin en küçük elemanıdır.

Teklik için $f, g \colon M \to Y$ olsun ve $e \colon E \to M$ bunların eşitleyicisi olsun. O zaman $m \circ e$ bir monomorfizmadır, dolayısıyla bir $i$ ve bir $v$ izomorfizması için $m \circ e = m_i \circ v$ olur. O zaman şu olur:
$$ m \circ e \circ v^{-1} \circ n_i = m_i \circ n_i = m , $$
dolayısıyla $m$ bir monomorfizma olduğundan $e \circ v^{-1} \circ n_i = 1_M$ elde edilir. Böylece $f = f \circ e \circ v^{-1} \circ n_i = g \circ e \circ v^{-1} \circ n_i = g$ olur.

Varlık için $Y$ bir nesne olsun. $J$, $q \in Q$ ve $h \colon Y \to q$ olan $(q, h)$ ikililerinin kümesi olsun. $j \colon Y \to \prod_{(q, h) \in J} q$ morfizmasının bileşenleri $h$ olsun ve $k \colon P \to \prod_{(q, h) \in J} q$ morfizmasının bileşenleri $\pi_q$ olsun. $j \circ a = j \circ b$ ise her $(q, h) \in J$ için $h \circ a = h \circ b$ olur, $Q$ koayırıcı olduğundan $a = b$ olur. Yani $j$ bir monomorfizmadır. $(V, v_1, v_2)$, $v_1 \colon V \to P$ ve $v_2 \colon V \to Y$ olmak üzere $k$ ile $j$'nin bir geri çekmesi olsun. @prop:lim-mono-pullback gereğince $v_1$ bir monomorfizmadır, dolayısıyla $[m] \le [v_1]$ olur ve bir $w$ için $m = v_1 \circ w$ olur. O zaman $v_2 \circ w$, $M$'den $Y$'ye giden bir morfizmadır, yani $Y$, $M$'den bir morfizma alır.
:::

::: lean lem:aft-special-initial
:::

::: theorem thm:aft-special (Özel eşlenik funktör teoremi)
$\mathcal{D}$, koayırıcı kümesi olan tam ve iyi kuvvetli bir kategori olsun ve $G \colon \mathcal{D} \to \mathcal{C}$ bir funktör olsun. O zaman $G$'nin bir sol eşleniği, ancak ve ancak $G$ limitleri koruyorsa vardır.
:::

::: proof
Bir sağ eşlenik limitleri korur (@thm:adj-preserves-limits). Tersine, $G$ limitleri korusun. $\mathcal{C}$'nin her $X$ nesnesi için $(X \downarrow G)$ kategorisi, @lem:aft-comma-special gereğince @lem:aft-special-initial lemmasının koşullarını sağlar. Dolayısıyla bir başlangıç nesnesi vardır ve @lem:aft-comma-initial gereğince $G$'nin bir sol eşleniği vardır.
:::

::: lean thm:aft-special
:::

Bu teoreme **özel eşlenik funktör teoremi** (special adjoint functor theorem) denir. İspatı $F(X)$'i, $P = \prod_{(q, f) \in Q'} q$ ve bileşenleri $f$ olan $p \colon X \to G(P)$ için, $(P, p)$'nin en küçük alt nesnesi olarak kurar. Üç örnek bunun ne verdiğini gösterir.

1. $I \colon \mathsf{CHaus} \to \mathsf{Top}$ içerme funktörü olsun. $\mathsf{CHaus}$ kategorisi tamdır (@prop:aft-compact-complete), iyi kuvvetlidir ve $[0, 1]$ koayırıcısına sahiptir. Burada $Q'$, $X \to [0, 1]$ sürekli dönüşümlerinin $J$ kümesidir, dolayısıyla $P = [0, 1]^J$ olur ve $p = e$, @prop:adj-stone-cech içindeki dönüşümdür. $(P, e)$'nin bir alt nesnesi, $e(X)$'i içeren kapalı bir $P$ alt kümesidir. En küçüğü $e(X)$'in kapanışıdır ve bu, Bölüm 6'daki $\beta X$'tir.
2. $U \colon \mathsf{Vect}_K \to \mathsf{Set}$ unutkan funktör olsun. $\mathsf{Vect}_K$ kategorisi tamdır, $U$ limitleri korur, alt nesneler alt uzaylardır ve $K$ bir koayırıcıdır. Bir $S$ kümesi için $Q'$, $S \to K$ fonksiyonlarının $K^S$ kümesidir, dolayısıyla $P = K^{K^S}$ ve $p(s) = (u(s))_{u \in K^S}$ olur. $(P, p)$'nin en küçük alt nesnesi $p(S)$'nin gerdiği alt uzaydır, yani $S$ üzerindeki serbest vektör uzayıdır.
3. $\mathsf{Set}$ tamdır, iyi kuvvetlidir ve $\{0, 1\}$ koayırıcısına sahiptir. Bu kategoride limitleri koruyan her $\mathsf{Set} \to \mathcal{C}$ funktörünün bir sol eşleniği vardır. Örneğin $Z \mapsto Z^Y$ limitleri korur ve sol eşleniği $- \times Y$'dir (@prop:adj-exponential).

::: check chk:aft-special
1. Mertebesi $6$ olan bir devirli grubun $\mathsf{Grp}$ içinde kaç alt nesnesi vardır?
2. $\mathbb{Z}$, $\mathsf{Ab}$ içinde bir koayırıcı mıdır? $\mathbb{Z}/2$'nin birim homomorfizması ve sıfır homomorfizması üzerinde test edin.
3. @lem:aft-special-initial lemmasının ispatında, bütün $m_i$ diyagramı neden küçüktür?
:::
