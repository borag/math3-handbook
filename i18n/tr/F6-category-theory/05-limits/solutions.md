---
title: Çözümler
source: content/F6-category-theory/05-limits/solutions.md
source_hash: "a84e65c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lim-products
1. En küçük eleman $0$ bir başlangıç nesnesidir, çünkü her $x$ için $0 \le x$ olur ve bu yüzden tek bir $0 \to x$ morfizması vardır. Bir son nesne en büyük eleman olurdu, bu yüzden son nesne yoktur.
2. $\langle f, g \rangle(t) = (t^2, t + 1)$. Örneğin $2$'yi $(4, 3)$'e gönderir.
3. Çarpım en büyük ortak bölen olan $1$'dir, koçarpım ise en küçük ortak kat olan $12$'dir.
:::

::: answer chk:lim-equalizers
1. Eşitleyici $\{x : x^2 = x\} = \{0, 1\}$ kümesidir ve $\mathbb{R}$'ye içerme fonksiyonuyla birlikte verilir.
2. Fark $n \mapsto -3n$ homomorfizmasıdır ve görüntüsü $3\mathbb{Z}$'dir. Bu yüzden koeşitleyici $\mathbb{Z} \to \mathbb{Z}/3$ homomorfizmasıdır.
3. Bağıntı $x$'i $x + 3$'e yapıştırır ve $\{0, 3\}$, $\{1, 4\}$, $\{2, 5\}$ sınıflarını verir. Yani $3$ sınıf vardır.
:::

::: answer chk:lim-pullbacks
1. Bu, $m \equiv n \pmod 3$ olan $(m, n) \in \mathbb{Z}^2$ ikililerinin kümesidir ve iki izdüşümle birlikte verilir.
2. $f$'nin $0, 1, 2$ üzerindeki liflerinde $2, 2, 2$ eleman vardır, $g$'ninkilerde ise $2, 1, 1$ eleman vardır. Bu yüzden $|X \times_Z Y| = 2 \cdot 2 + 2 \cdot 1 + 2 \cdot 1 = 8$.
3. İleri itme $\{1, 2, 3\}$ kümesidir ve iki içerme fonksiyonuyla birlikte verilir.
:::

::: answer chk:lim-general
1. Tepe nesnesi $T$ olan bir koni, $f \circ t_X = t_Y$ koşulunu sağlayan $t_X \colon T \to X$ ve $t_Y \colon T \to Y$ ikilisidir. Bu yüzden $t_X$ ile belirlenir. $(X, 1_X, f)$ üçlüsü bir konidir. Bir $(T, t_X, t_Y)$ konisi bu koni üzerinden $m$ ile ancak ve ancak $1_X \circ m = t_X$ ise çarpanlanır. Yani tek çarpanlama $m = t_X$'tir ve ikinci eşitlik $f \circ m = t_Y$ sağlanır.
2. Uyumlu bir aile, $x_1 \in \mathbb{Z}/3$, $x_2 \in \mathbb{Z}/9$ ve $x_1 = x_2 \bmod 3$ olan bir $(x_1, x_2)$ ikilisidir. Aile $x_2$ ile belirlenir, bu yüzden limitin $9$ elemanı vardır ve $\mathbb{Z}/9$'a izdüşümü birebir örtendir. $5$'in ailesi $(5 \bmod 3^n)_n = (2, 5, 5, 5, \dots)$'tir.
3. Tepe nesnesi $T$ olan bir koni, her $g$ ve $\tau$ için $g \cdot t(\tau) = t(\tau)$ olan bir $t \colon T \to X$ fonksiyonudur. Yani $t$ değerlerini sabit noktaların $X^G$ kümesinde alır ve koni $X^G \to X$ içermesi üzerinden tek bir biçimde çarpanlanır. @prop:lim-set gereğince kolimit, $X$'in $x \sim g \cdot x$ ile üretilen bağıntıya göre bölüm kümesidir. Bu bağıntı zaten bir denklik bağıntısıdır. Sınıfları yörüngelerdir.
:::

::: answer chk:lim-construction
1. İlk çarpım $X \times Y$'dir, her nesne için bir çarpan vardır. İkincisinde her morfizma için bir çarpan vardır: $1_X$, $1_Y$, $f$ ve $g$. Yani çarpım $X \times Y \times Y \times Y$'dir. O zaman $s(x, y) = (x, y, y, y)$ ve $t(x, y) = (x, y, f(x), g(x))$. Bunlar $y = f(x) = g(x)$ olduğunda eşittir. Yani eşitleyici, $f(x) = g(x)$ olan $(x, f(x))$ ikililerinin kümesidir, $f$ ile $g$'nin eşitleyicisinin bir kopyasıdır.
2. En büyük alt sınır, $(0, 1) \cap (2, 3) = \varnothing$ kümesinin içidir, yani boş kümedir. En küçük üst sınır, açık olan $(0, 1) \cup (2, 3)$ birleşimidir.
3. Bir $\mathbb{Q} \to K$ homomorfizması birebirdir, bu yüzden $K$, $\mathbb{Q}$'nun bir kopyasını içerir ve $n \ne 0$ için $n \cdot 1 \ne 0$ olur. Yani $K$'nın karakteristiği $0$'dır. Tersine, $K$'nın karakteristiği $0$ ise $n \ne 0$ için her $n \cdot 1$ tersinirdir ve $m/n \mapsto (m \cdot 1)(n \cdot 1)^{-1}$ iyi tanımlı bir homomorfizmadır.
:::

::: answer chk:lim-preservation
1. Hayır. İçermeler $n \mapsto (n, 0)$ ve $n \mapsto (0, n)$'dir. $\mathbb{Z} \sqcup \mathbb{Z}$ ayrık birleşiminden $\mathbb{Z} \oplus \mathbb{Z}$'ye giden fonksiyon $(1, 1)$'i kaçırır ve iki sıfırı da $(0, 0)$'a gönderir. Kümelerin bir koçarpımı bu fonksiyonu birebir örten yapardı.
2. Tek noktalı bir uzaydan her dönüşüm süreklidir, bu yüzden $h \mapsto h(\ast)$, $\operatorname{Hom}(\{\ast\}, X)$'ten $X$ kümesine birebir örten bir fonksiyondur. Sürekli bir $f \colon X \to Y$ için $f \circ h$ dönüşümü $f(h(\ast))$'e gider, bu yüzden bu birebir örten fonksiyonlar bir doğal izomorfizma oluşturur.
3. Çarpım $X \times Y$'dir, $2$ elemanı vardır ve $G$ birinci koordinatta etki eder. $1$ yörüngesi vardır. Koçarpım ayrık birleşimdir, $3$ elemanı ve $2$ yörüngesi vardır.
:::

::: answer chk:lim-filtered
1. İlk kısmi sıralı küme filtrelidir: en büyük elemanı $c$ vardır, bu da bir son nesnedir. İkincisi filtreli değildir, çünkü $a$ ile $b$'nin üst sınırı yoktur.
2. $(n, x)$ ve $(n + 1, 2x)$ ikilileri, $n \to n + 1$ morfizması ve $n + 1$'in birimi ile ilişkilidir. $[(n, x)] \mapsto x / 2^n$ fonksiyonu iyi tanımlıdır, çünkü $2x / 2^{n+1} = x / 2^n$. Zincirin homomorfizmaları birebirdir, bu yüzden @prop:lim-filtered-set gereğince $n \le m$ olan $(n, x)$ ve $(m, y)$ aynı sınıfta ancak ve ancak $2^{m - n} x = y$ ise, yani $x / 2^n = y / 2^m$ ise bulunur. Böylece fonksiyon birebirdir. Örtendir, çünkü $a / 2^n$, $(n, a)$'nın görüntüsüdür.
3. $3 \in \mathbb{Z}/8$ elemanının sınıfı, $\mathbb{Z}[1/2] / \mathbb{Z}$ içinde $3/8$'dir. Mertebesi $8$'dir.
:::

## Alıştırmalar

::: solution exr:lim-grp-terminal
Her grubun aşikâr gruba giden tek bir homomorfizması vardır ve aşikâr grubun her gruba giden tek bir $e \mapsto e$ homomorfizması vardır. Yani aşikâr grup hem son hem başlangıç nesnesidir.

$\mathsf{Ring}$ içinde $\mathbb{Z}$ halkası bir başlangıç nesnesidir: bir homomorfizma $1$'i $1$'e göndermelidir, yani $n \mapsto n \cdot 1$'dir. $1 = 0$ olan $\{0\}$ sıfır halkası bir son nesnedir. Bunlar izomorf değildir, çünkü $\mathbb{Z}$'nin birden fazla elemanı vardır.
:::

::: solution exr:lim-poset-product
İzdüşümler monotondur. $f \colon T \to P$ ve $g \colon T \to Q$ monoton olsun. $t \mapsto (f(t), g(t))$ fonksiyonu monotondur, çünkü $t \le t'$ iken $f(t) \le f(t')$ ve $g(t) \le g(t')$ olur. $\mathsf{Set}$'te olduğu gibi, iki izdüşümü $f$ ve $g$ olan tek fonksiyondur. İkişer elemanlı iki tam sıralamanın çarpımı tam değildir: $(0, 1)$ ve $(1, 0)$ karşılaştırılamaz.
:::

::: solution exr:lim-z-equalizer
Eşitleyici $\{n : 4n = 10n\} = \{n : 6n = 0\} = \{0\}$ kümesidir. $\mathsf{Ab}$ içindeki koeşitleyici, bölüm dönüşümüyle birlikte $\mathbb{Z} / \operatorname{im}(f - g) = \mathbb{Z} / 6\mathbb{Z}$'dir.

Her $\mathbb{Z} \to \mathbb{Z}$ homomorfizması, $a$ sayısı $1$'in görüntüsü olmak üzere $n \mapsto a n$'dir. $n \mapsto a n$ ve $n \mapsto b n$ için eşitleyici $\{n : (a - b) n = 0\}$'dır. Bu küme $a = b$ ise $\mathbb{Z}$, değilse $\{0\}$'dır.
:::

::: solution exr:lim-sets-two-three
Koçarpım $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$ kümesidir ve $5$ elemanı vardır. Çarpım $X \times Y$'dir ve $6$ ikilisi vardır. $X \sqcup Y \to Z$ fonksiyonlarının sayısı $4^5 = 1024$, fonksiyon ikililerinin sayısı $4^2 \cdot 4^3 = 1024$'tür. İki sayı eşittir, çünkü koçarpımın evrensel özelliği $\operatorname{Hom}(X \sqcup Y, Z) \to \operatorname{Hom}(X, Z) \times \operatorname{Hom}(Y, Z)$, $h \mapsto (h \circ \iota_1, h \circ \iota_2)$ birebir örten fonksiyonunu verir.
:::

::: solution exr:lim-mono-kernel-pair
Kare değişmelidir, çünkü $f \circ 1_X = f \circ 1_X$. Kare, $f \circ a = f \circ b$ olan her $a, b \colon T \to X$ için $1_X \circ m = a$ ve $1_X \circ m = b$ olan tek bir $m \colon T \to X$ varsa bir geri çekme karesidir. Böyle bir $m$ ancak ve ancak $a = b$ ise vardır ve o zaman $m = a$'dır. Yani kare ancak ve ancak $f \circ a = f \circ b$ eşitliği $a = b$'yi gerektiriyorsa, yani $f$ bir monomorfizma ise bir geri çekme karesidir.

$\mathsf{Set}$ içinde $f$'nin kendisi boyunca geri çekmesi $\{(x, x') : f(x) = f(x')\}$ kümesidir. Bu küme köşegeni içerir ve $f$ birebir değilse $x \ne x'$ olan ikilileri de içerir.
:::

::: solution exr:lim-cring-coproduct
Özet olarak. $A \otimes_{\mathbb{Z}} B$ üzerindeki çarpma işlemi, tensör çarpımının evrensel özelliği iki kez uygulanarak iyi tanımlanır ve $A \otimes_{\mathbb{Z}} B$'yi birimi $1 \otimes 1$ olan bir değişmeli halka yapar. İki fonksiyon da halka homomorfizmasıdır. $\varphi \colon A \to R$ ve $\psi \colon B \to R$, bir değişmeli halkaya giden halka homomorfizmaları olsun. $(a, b) \mapsto \varphi(a) \psi(b)$ fonksiyonu her değişkende toplamsaldır, bu yüzden $h(a \otimes b) = \varphi(a) \psi(b)$ olan toplamsal bir $h$ fonksiyonu verir. $R$ değişmeli olduğundan $a \otimes b$ biçimindeki elemanların çarpımlarını, toplamsallıkla da bütün elemanların çarpımlarını korur. $h(a \otimes 1) = \varphi(a)$ ve $h(1 \otimes b) = \psi(b)$ sağlanır. Tektir, çünkü $a \otimes b = (a \otimes 1)(1 \otimes b)$ elemanları $A \otimes_{\mathbb{Z}} B$'yi bir grup olarak üretir.

$\mathbb{Z}[x]$ ile $\mathbb{Z}[y]$'nin koçarpımı $\mathbb{Z}[x, y]$'dir: bir $\mathbb{Z}[x, y] \to R$ homomorfizması $R$'nin bir eleman ikilisidir, yani $\mathbb{Z}[x]$ ve $\mathbb{Z}[y]$'den gelen bir homomorfizma ikilisidir. $\mathbb{Z}/2$ ile $\mathbb{Z}/3$'ün koçarpımı sıfır halkasıdır. İkisinden de homomorfizma alan bir halkada $2 = 0$ ve $3 = 0$ olur, bu yüzden $1 = 3 - 2 = 0$ olur ve halka sıfır halkasıdır.
:::

::: solution exr:lim-divisibility-lattice
Bu sıralamada en büyük alt sınır, en büyük ortak bölendir. $S \subseteq \mathbb{N}$ boş olmasın. $S$'nin ürettiği $\mathbb{Z}$ alt grubu, bir $d \ge 0$ için $d \mathbb{Z}$'dir. O zaman $d$, $S$'nin her elemanını böler ve $d$, $S$'nin elemanlarının katlarının toplamıdır. Yani $S$'nin her ortak böleni $d$'yi böler ve $d$ en büyük alt sınırdır. Boş kümenin en büyük alt sınırı, en büyük eleman olan $0$'dır, çünkü her $n$, $0$'ı böler. @prop:lim-complete-lattice gereğince bu kısmi sıralı küme tam bir kafestir.

Bütün asalların çarpımı, onların en büyük ortak böleni olan $1$'dir. Koçarpımları en küçük üst sınırlarıdır. Her asalın böldüğü tek sayı $0$'dır, bu yüzden koçarpım $0$'dır. Boş ailenin çarpımı son nesne $0$'dır ve koçarpımı başlangıç nesnesi $1$'dir.
:::

::: solution exr:lim-grp-coproduct
@ex:lim-coproducts örneğinde görüldüğü gibi $\mathbb{Z} \ast \mathbb{Z}$, $a = \iota_1(1)$ ve $b = \iota_2(1)$ üzerindeki serbest gruptur. Fonksiyon, $\mathbb{Z} \sqcup \mathbb{Z}$'nin iki sıfırını birim $e$'ye gönderir, bu yüzden birebir değildir. Görüntüsü $a$ ve $b$'nin kuvvetlerinin kümesidir. İndirgenmiş kelime $a b$ bunların hiçbiri değildir, bu yüzden fonksiyon örten değildir. $\mathsf{Set}$ içindeki bir koçarpım bu fonksiyonu birebir örten yapardı, bu yüzden $(U(\mathbb{Z} \ast \mathbb{Z}), U(\iota_1), U(\iota_2))$ bir koçarpım değildir.
:::

::: solution exr:lim-wedge-pushout
$\iota_X$, $\iota_Y$ içermeleriyle birlikte ayrık birleşim $X \sqcup Y$, @thm:lim-top gereğince $\mathsf{Top}$ içinde bir koçarpımdır. $q \colon X \sqcup Y \to X \vee Y$, $x_0$'ı $y_0$'a yapıştıran bölüm dönüşümü olsun ve $j_X = q \circ \iota_X$, $j_Y = q \circ \iota_Y$ olsun. Bunlar noktada eşittir, çünkü $q(x_0) = q(y_0)$. $a \colon X \to T$ ve $b \colon Y \to T$ sürekli olsun ve $a(x_0) = b(y_0)$ sağlansın. $[a, b] \colon X \sqcup Y \to T$ dönüşümü süreklidir ve $q$'nun sınıfları üzerinde sabittir. G1, @thm:spq-quotient-universal gereğince, tek bir sürekli $m$ için $m \circ q$ olarak çarpanlara ayrılır. O zaman $m \circ j_X = a$ ve $m \circ j_Y = b$ olur. Böyle bir başka $m'$, $m' \circ q = [a, b]$ sağlar, bu yüzden $q$ örten olduğundan $m' = m$'dir.
:::

::: solution exr:lim-colimits-construction
$\sigma, \tau \colon \coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$ morfizmaları, $u$'ya karşılık gelen toplanan üzerinde $\sigma \circ \iota_u = \iota_i$ ve $\tau \circ \iota_u = \iota_j \circ D(u)$ ile verilsin. $c \colon \coprod_i D(i) \to S$, $\sigma$ ile $\tau$'nun bir koeşitleyicisi olsun ve $s_i = c \circ \iota_i$ olsun. $u \colon i \to j$ için
$$ s_j \circ D(u) = c \circ \tau \circ \iota_u = c \circ \sigma \circ \iota_u = s_i , $$
yani $(S, s)$ bir kokonidir. $(T, t)$ bir kokoni olsun ve $h \colon \coprod_i D(i) \to T$, $h \circ \iota_i = t_i$ olan morfizma olsun. O zaman her $u$ için $h \circ \sigma \circ \iota_u = t_i = t_j \circ D(u) = h \circ \tau \circ \iota_u$ olur, bu yüzden $h \circ \sigma = h \circ \tau$. $m \circ c = h$ olan tek bir $m \colon S \to T$ vardır ve o zaman $m \circ s_i = t_i$ olur. Her $i$ için $m' \circ s_i = t_i$ de sağlanırsa, koçarpım özelliği gereğince $m' \circ c = h$ olur ve $c$ bir epimorfizma olduğundan $m' = m$'dir.

$\mathsf{Set}$ içinde koçarpım $(i, x)$ ikililerinin kümesidir ve koeşitleyici $\sigma(u, x) = (i, x)$'i $\tau(u, x) = (j, D(u)(x))$'e yapıştırır. Bu, @prop:lim-set önermesindeki bağıntıdır.
:::

::: solution exr:lim-hom-colimits
$i \mapsto \operatorname{Hom}(D(i), X)$ diyagramının biçimi $J^{\mathrm{op}}$'dur: bir $u \colon i \to j$ morfizması, $\operatorname{Hom}(D(j), X)$'ten $\operatorname{Hom}(D(i), X)$'e $h \mapsto h \circ D(u)$ fonksiyonunu verir. @prop:lim-set gereğince limiti, her $u$ için $h_j \circ D(u) = h_i$ olan $(h_i)$ ailelerinin kümesidir. Böyle bir aile, $D$ üzerinde tepe nesnesi $X$ olan bir kokonidir. Kolimit özelliği gereğince bu aile, tek bir $h \colon S \to X$ için $(h \circ s_i)_i$'dir. Yani fonksiyon birebir örtendir. @thm:lim-hom-preserves teoreminin ispatındaki gibi, bu birebir örten fonksiyon bir koni izomorfizmasıdır, bu yüzden $h \mapsto h \circ s_i$ fonksiyonlarıyla birlikte $\operatorname{Hom}(S, X)$ bir limittir. $\mathcal{C}$ içindeki bir kolimit, $\mathcal{C}^{\mathrm{op}}$ içinde bir limittir, bu yüzden $\operatorname{Hom}(-, X)$ kolimitleri limitlere gönderir.

$\mathsf{Grp}$ içinde $f, g \colon A \to B$'nin bir koeşitleyicisi $q \colon B \to Q$ için, $Q \to X$ homomorfizmaları, $h \mapsto h \circ q$ ile, $k \circ f = k \circ g$ olan $k \colon B \to X$ homomorfizmalarına karşılık gelir.
:::

::: solution exr:lim-pushout-pasting
*Önerme.* @prop:lim-pasting önermesindeki diyagramda iki kare de değişmeli olsun ve sol kare bir ileri itme karesi olsun. O zaman sağ kare, ancak ve ancak dış dikdörtgen bir ileri itme karesi ise bir ileri itme karesidir.

*İspat.* $\mathcal{C}^{\mathrm{op}}$ içinde oklar döner ve diyagram, $F$ kaynağın köşesinde olacak biçimde yan yana iki kareye dönüşür. $\mathcal{C}$'nin sol karesi $\mathcal{C}^{\mathrm{op}}$'un sağ karesi olur ve $\mathcal{C}$ içindeki ileri itmeler $\mathcal{C}^{\mathrm{op}}$ içinde geri çekmelerdir. Yani bu önerme, $\mathcal{C}^{\mathrm{op}}$ içindeki @prop:lim-pasting önermesidir ve @thm:cat-duality gereğince doğrudur.

*Yapıştırma.* $P = B \sqcup_A C$, $A \to B$ ve $A \to C$'nin ileri itmesi olsun ve $Q = P \sqcup_C E$, $C \to P$ ve $C \to E$'nin ileri itmesi olsun. İki kare, sol kare ileri itme olmak üzere yukarıdaki gibi bir diyagram oluşturur. Sağ kare bir ileri itmedir, bu yüzden dış dikdörtgen de bir ileri itmedir. Yani $Q$, $A \to B$ ile $A \to C \to E$ bileşkesinin bir ileri itmesidir, yani $Q \cong B \sqcup_A E$.
:::

::: solution exr:lim-filtered-groups
1. $(k, u, v)$ ve $(k', u', v')$ iki seçim olsun. @lem:lim-finite-cocone gereğince $i$, $j$, $k$, $k'$ ve dört morfizmadan oluşan sonlu diyagramın, $a \colon k \to m$ ve $a' \colon k' \to m$, $a \circ u = a' \circ u'$ ve $a \circ v = a' \circ v'$ olan bir kokonisi vardır. O zaman $D(a)$, $D(u)(x) D(v)(y)$'yi $D(a u)(x) D(a v)(y)$'ye gönderir ve $D(a')$, $D(u')(x) D(v')(y)$'yi aynı elemana gönderir. Yani iki sınıf eşittir. $[i, x]$'in farklı bir temsilcisi $(i', x')$ için bir $w \colon i \to l$ ve bir $w' \colon i' \to l$ ile $D(w)(x) = D(w')(x')$ olur ve çarpım, $l$ ile $j$'den sonra gelen bir nesnede, $w$ ve $w'$ üzerinden bileşkelerle hesaplanabilir. Yani işlem iyi tanımlıdır. Koşul 2 gereğince herhangi üç eleman tek bir $D(k)$ içinde temsilcilere sahiptir ve orada işlem $D(k)$ grubunun işlemidir. Bu yüzden işlem birleşmelidir, birimi $[i, e]$, tersi $[i, x^{-1}]$'dir.
2. Her $s_i$ bir homomorfizmadır: $k = i$ ve $u = v = 1_i$ alın. $t_i \colon D(i) \to H$ homomorfizmalardan oluşan bir kokoni olsun ve $h([i, x]) = t_i(x)$ kümeler arasındaki fonksiyon olsun. O zaman
$$ h([i, x] \cdot [j, y]) = t_k(D(u)(x)) \, t_k(D(v)(y)) = t_i(x) \, t_j(y) , $$
yani $h$ bir homomorfizmadır. Kümeler arasında bir fonksiyon olarak tek olduğundan tektir. Yaratma için, kümelerin başka bir kolimitindeki grup yapısı, @prop:lim-grp-creates önermesinin ispatındaki gibi $S$'den taşınır. Grupların, kümeler olarak kolimit olan bir $(T, t)$ kokonisi, $m \circ s_i = t_i$ olan bir $m$ ile küme olarak $S$'ye izomorftur ve yukarıdaki hesap $m$'nin bir homomorfizma olduğunu gösterir. Yani $(T, t)$, $\mathsf{Grp}$ içinde bir kolimittir ve funktör filtreli kolimitleri yansıtır.
3. Değişmeli grupların bir zincirinin birleşiminin herhangi iki elemanı, zincirin tek bir grubunda bulunur ve orada değişmelidir. $x \mapsto 2x$ homomorfizmalarıyla sonlu grupların $\mathbb{Z}/2 \subseteq \mathbb{Z}/4 \subseteq \mathbb{Z}/8 \subseteq \cdots$ zincirinin kolimiti sonsuz Prüfer grubudur.
:::

::: solution exr:lim-fields-square
Bir $\mathbb{F}_4 \to \mathbb{F}_4$ homomorfizması $\mathbb{F}_2$'yi sabit tutar ve $x^2 + x + 1$'in bir kökü $\omega$'yı bir köke, yani $\omega$'ya ya da $\omega^2$'ye gönderir. Yani $2$ homomorfizma vardır: birim ve $x \mapsto x^2$.

$(P, p_1, p_2)$, $\mathbb{F}_4$'ün kendisiyle bir çarpımı olsun. O zaman $p_1 \colon P \to \mathbb{F}_4$ birebirdir, bu yüzden $P$, $\mathbb{F}_4$'ün bir alt cismine, yani $\mathbb{F}_2$'ye ya da $\mathbb{F}_4$'e izomorftur. Çarpım özelliği gereğince $\mathbb{F}_4 \to P$ homomorfizmaları, $\mathbb{F}_4 \to \mathbb{F}_4$ homomorfizma ikililerine karşılık gelir ve böyle $4$ ikili vardır. Ama $\mathbb{F}_4 \to \mathbb{F}_2$ homomorfizması yoktur ve $\mathbb{F}_4 \to \mathbb{F}_4$ homomorfizması yalnızca $2$ tanedir. Bu bir çelişkidir.

@prop:lim-fields önermesinin ispatı karakteristikleri karşılaştırır. Burada iki çarpanın da karakteristiği $2$'dir, bu yüzden karakteristiği $2$ olan bir cismin ikisine de morfizmaları olabilir ve bunun yerine morfizmaları saymamız gerekir.
:::

::: solution exr:lim-kan
1. $f \colon T \to T'$ için $\Delta f$'nin her $i$'deki bileşeni $f$ olsun. Doğallık kareleri $1_{T'} \circ f = f \circ 1_T$ biçimindedir. Funktör kuralları bileşen bileşen sağlanır. Bir $\Delta T \Rightarrow D$ doğal dönüşümü, $D(u) \circ t_i = t_j \circ 1_T$ olan bir $t_i \colon T \to D(i)$ ailesidir; bu, @sec:lim-general kısmındaki gibi bir konidir.
2. $\alpha \colon D \Rightarrow D'$ için $\alpha_i \circ p_i$ morfizmaları $D'$ üzerinde bir koni oluşturur, çünkü $D'(u) \circ \alpha_i \circ p_i = \alpha_j \circ D(u) \circ p_i = \alpha_j \circ p_j$. $\lim \alpha$, bu koninin $\lim D'$ üzerinden tek çarpanlaması olsun. Funktör kuralları, çarpanlamaların tekliğinden çıkar. Birebir örten fonksiyon, $h \colon T \to \lim D$'yi $(p_i \circ h)_i$ konisine gönderir. $g \colon T' \to T$ için $h \circ g$'yi $(p_i \circ h \circ g)_i$'ye, $\alpha$ için $\lim \alpha \circ h$'yi $(\alpha_i \circ p_i \circ h)_i$'ye gönderir. Bunlar $g$ ve $\alpha$'nın koniler üzerindeki etkileridir, bu yüzden birebir örten fonksiyon doğaldır.
3. İki nesneli ayrık kategori için funktör, bir küme ikilisi $(A, B)$'yi $A \times B$'ye ve bir fonksiyon ikilisi $(f, g)$'yi $f \times g$'ye gönderir. Paralel çift için $f, g \colon X \to Y$'yi eşitleyici $\{x : f(x) = g(x)\}$'e, bir $(\alpha_0, \alpha_1)$ morfizmasını da $\alpha_0$'ın eşitleyicilere kısıtlamasına gönderir.
:::

::: solution exr:lim-compactly-generated
Özet olarak.

1. $(S, s)$, kompakt üretilmiş $D(i)$ uzaylarının $\mathsf{Top}$ içindeki bir kolimiti olsun ve $A \subseteq S$, her $u \colon K \to S$ için $u^{-1}(A)$ kapalı olacak biçimde olsun. $v \colon K \to D(i)$ için $v^{-1}(s_i^{-1}(A)) = (s_i \circ v)^{-1}(A)$ kümesi kapalıdır. $D(i)$ kompakt üretilmiş olduğundan $s_i^{-1}(A)$ kapalıdır ve $A$, varış topolojisinde kapalıdır. Yani $S$ kompakt üretilmiştir ve tam alt kategori $\mathsf{CG}$ içinde bir kolimittir.
2. $kX$'in kapalı kümeleri sonlu birleşimler ve bütün kesişimler altında kapalıdır, çünkü ters görüntüler öyledir. Bu yüzden $kX$ bir uzaydır. $X$'in kapalı bir kümesi $kX$ içinde kapalıdır, bu yüzden $kX \to X$ birim fonksiyonu süreklidir. Bir $u \colon K \to X$ dönüşümü, tanım gereğince $kX$'e sürekli gider. Yani kompakt Hausdorff uzaylardan $X$'e ve $kX$'e giden dönüşümler aynıdır ve $kX$ kompakt üretilmiştir. Kompakt üretilmiş bir $T$ ve sürekli bir $f \colon T \to X$ için $A$, $kX$ içinde kapalı olsun. Her $u \colon K \to T$ için $f \circ u$ dönüşümü $K$'dan $X$'e gider, bu yüzden $u^{-1}(f^{-1}(A))$ kapalıdır ve $f^{-1}(A)$, $T$ içinde kapalıdır.
3. $(L, p)$, $\mathsf{Top}$ içinde bir limit olsun. $kL$'den giden $p_i$ dönüşümleri süreklidir, bu yüzden $\mathsf{CG}$ içinde bir koni oluştururlar. Kompakt üretilmiş bir $T$'den giden bir koni, $L$ üzerinden tek bir sürekli $m$ ile çarpanlara ayrılır ve $m$, madde 2 gereğince $kL$'ye süreklidir. $\mathsf{Top}$ içinde tek olduğundan tektir.
:::

::: solution exr:lim-coeq-compute
1. Bağıntı $0 \sim 1$, $1 \sim 2$, $2 \sim 0$, $3 \sim 5$ ve $4 \sim 6$ yapıştırmalarını yapar. Sınıflar $\{0, 1, 2\}$, $\{3, 5\}$, $\{4, 6\}$ ve $\{7\}$'dir, yani $4$ sınıf vardır. `Coequalizer`, $(0, 0, 0, 1, 2, 1, 2, 3)$ sınıf numaralarını döndürür.
2. $B$'nin noktasına $b$, $C$'nin noktalarına $c_0, c_1, c_2$ diyelim. $A$'nın $0$ elemanı $b$'yi $c_0$'a, $1$ elemanı $b$'yi $c_2$'ye yapıştırır. Yani sınıflar $\{b, c_0, c_2\}$ ve $\{c_1\}$'dir ve `Pushout` $2$ sınıf bulur.
3. Her çift sınıf sayısını en çok bir azaltır, bu yüzden $5$ çift en az $8 - 5 = 3$ sınıf bırakır. Tam olarak $3$ sınıf için her çift iki farklı sınıfı birleştirmelidir. $g = (1, 2, 5, 6, 7)$ tablosu işe yarar: $\{0, 1, 2, 5\}$, $\{3, 6\}$ ve $\{4, 7\}$ sınıflarını verir.
:::

::: solution exr:lim-lean-terminal
Morfizmalar son nesnelere giden morfizmalardır ve iki bileşke de bir son nesneye giden morfizmadır, bu yüzden `hom_ext` bunların birime eşit olduğunu ispatlar:

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := hT'.from T
  inv := hT.from T'
  hom_inv_id := hT.hom_ext _ _
  inv_hom_id := hT'.hom_ext _ _

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' :=
  hT.uniqueUpToIso hT'
```

`hom_inv_id` alanı `hom ≫ inv = 𝟙 T` ister. Bu, son nesne $T$'ye giden iki $T \to T$ morfizmasıdır ve @prop:lim-terminal-unique önermesindeki argümandır.
:::
