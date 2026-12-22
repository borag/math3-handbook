---
title: Çözümler
source: content/F2-logic/09-definability-theories/solutions.md
source_hash: "5b104158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dfn-definable
1. $\exists y \, (y < x \wedge \forall z \, (z < x \to z = y))$ formülü, $x$'in altında tek bir elemanın bulunduğunu söyler. Bu formül $\{1\}$ kümesini tanımlar.
2. $\{0\}$ kümesi $x + x = x$ ile tanımlanır. $\{1\}$ kümesi parametresiz tanımlanamaz: $x \mapsto -x$ otomorfizması $1$'i $-1$'e götürür. Bu yüzden @thm:dfn-automorphism gereğince, $1$'i içeren tanımlanabilir bir küme $-1$'i de içerir.
3. Dil sayılabilir olduğu için sayılabilir çoklukta formül vardır (@lem:henk-formulas-countable). Tanımlanabilir her $a$ elemanı bir $\varphi(x)$ formülüyle tanımlanır ve bir formül bu yolla en çok bir elemanı tanımlar. Bu yüzden en çok sayılabilir çoklukta tanımlanabilir eleman vardır ve sayılamaz $A$ kümesinin tanımlanamayan bir elemanı bulunur.
:::

::: answer chk:dfn-theories
1. Hayır. $\forall x \, (x = x)$ cümlesi her yapıda doğrudur, dolayısıyla $\emptyset \models \forall x \, (x = x)$ olur, ama cümle $\emptyset$ içinde değildir. $\operatorname{Cn}(\emptyset)$ kümesi, $\mathcal{L}$'nin bütün $\mathcal{L}$-yapılarında doğru olan cümlelerinin kümesidir.
2. $\operatorname{Th}(\mathbb{Z}, <)$, @prop:dfn-th-complete gereğince tamdır. Doğrusal sıralamaların teorisi tam değildir: ne $\exists x \, \forall y \, (x = y \vee x < y)$ cümlesine ne de onun değillemesine karar verir.
3. $T \subseteq T'$ olduğundan $\operatorname{Cn}(T) \subseteq \operatorname{Cn}(T')$ olur. $T' \models \sigma$ olsun. $T \not\models \sigma$ ise tamlık gereğince $T \models \neg \sigma$ olur, dolayısıyla $T' \models \neg \sigma$ olur ve $T'$'nin modeli kalmaz. Demek ki $T \models \sigma$.
:::

::: answer chk:dfn-categoricity
1. $0$ ile $1$ arasında hiçbir şey yoktur. $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ yoğunluk aksiyomu sağlanmaz.
2. Evet, @thm:dfn-cantor gereğince. İkisi de $\mathrm{DLO}$'nun sayılabilir modelleridir.
3. Bir yapı boş olmayan bir kümedir ve iki küme arasındaki her birebir örten fonksiyon bir izomorfizmadır. Bu yüzden aynı sonsuz büyüklükteki iki model izomorftur. $\forall x \, \forall y \, (x = y)$ cümlesi bir elemanlı kümede doğru, iki elemanlı kümede yanlıştır; bu yüzden $T$ ne bu cümleye ne de onun değillemesine karar verir. Sağlanmayan hipotez, $T$'nin sonlu modelinin olmamasıdır.
:::

::: answer chk:dfn-ef-games
1. Derece $1 + \max(1, 2) = 3$'tür.
2. Bozan kazanır. 1. turda $L_3$'ün orta noktası $2$'yi oynar. Kopyalayan $L_2$'de $1$ ile karşılık verirse Bozan $L_3$'te $2$'nin altındaki $1$'i oynar ve $L_2$'de $1$'in altında hiçbir şey yoktur. Kopyalayan $2$ ile karşılık verirse Bozan $L_3$'te $3$'ü oynar ve $L_2$'de $2$'nin üstünde hiçbir şey yoktur.
3. Bir turdan sonra $\{(a, b)\}$ eşlemesinin tek noktası vardır. $a = a$ ve $b = b$ koşulları sağlanır, $a < a$ ve $b < b$ ise ikisi de sağlanmaz. Dolayısıyla bu eşleme bir kısmi izomorfizmadır.
:::

::: answer chk:dfn-qe
1. $\mathrm{DLO}$'nun bir modelinde en küçük eleman yoktur ve $x$ ile $z$'nin küçüğünün altında bir eleman vardır. Bu yüzden formül $\neg \bot$'a denktir. Algoritma da aynı sonucu verir: $y$'nin üst sınırı yoktur, dolayısıyla hiçbir koşul kalmaz.
2. Hayır. Formül $(0, 1)$'de yanlış, $(0, 2)$'de doğrudur. $x, y$ içindeki bir atomik formül $x < y$, $y < x$, $x = y$, $x < x$, $y < y$, $x = x$, $y = y$ formüllerinden biridir ve her biri $(0, 1)$'de ve $(0, 2)$'de aynı doğruluk değerine sahiptir. Dolayısıyla niceleyicisiz her formül de öyledir.
3. Çift sayılar $\exists y \, (y + y = x)$ ile tanımlanır. $2$'nin kuvvetleri kümesi hiçbir noktadan sonra periyodik değildir, çünkü $2^k$ ile $2^{k + 1}$ arasındaki fark büyür. @prop:dfn-presburger-periodic gereğince bu küme tanımlanamaz.
:::

::: answer chk:dfn-interpretations
1. $a - b = -2$ olan $(a, b)$ ikilileri, yani $(0, 2), (1, 3), (2, 4)$ ve bu böyle sürer.
2. Her karmaşık sayı, gerçek sayıların tek bir $(a, b)$ ikilisi için $a + i b$ biçimindedir. Bu yüzden $h$ dönüşümü $\mathbb{R}^2$ üzerinde birebirdir.
3. $\delta$, $x_1 = x_1$ olsun ve sıralama için @ex:dfn-z-in-n içindeki formül kullanılsın. Çeviri şudur:
$$
\forall y_1 \, \forall y_2 \, \big( y_1 = y_1 \to \exists z_1 \, \exists z_2 \, ( z_1 = z_1 \wedge \exists w \, (\neg (w = w + w) \wedge y_1 + z_2 + w = y_2 + z_1) ) \big) .
$$
:::

::: answer chk:dfn-ax-grothendieck
1. $a < b$ ise $a^3 < b^3$ olur, dolayısıyla dönüşüm birebirdir. Ortak asal çarpanı olmayan $p, q$ tam sayıları için $(p / q)^3 = 2$ olsun. O zaman $p^3 = 2 q^3$ olur, yani $p$ çifttir, $8$ sayısı $2 q^3$'ü böler ve $q$ çifttir; bu bir çelişkidir. Demek ki $2$ görüntüde değildir. $\mathbb{Q}$ cebirsel olarak kapalı değildir, dolayısıyla $\mathrm{ACF}_0$'ın modeli değildir ve $\mathrm{ACF}_0$'dan bir cisme geçiş adımı başarısız olur.
2. Tek değişkenli ve derecesi en çok $2$ olan tek terimliler $1, x, x^2$'dir, bu yüzden
$$
\forall c_1 \, \forall c_2 \, \forall c_3 \, \big( \forall x \, \forall y \, (c_1 + c_2 x + c_3 x x = c_1 + c_2 y + c_3 y y \to x = y) \to \forall z \, \exists x \, (c_1 + c_2 x + c_3 x x = z) \big) .
$$
3. @lem:dfn-lefschetz ispatında, (2)'den (3)'e geçiş adımında, @cor:lsk-compactness-consequence aracılığıyla. (4)'ten (2)'ye geçiş adımı, (2)'den (3)'e geçiş adımı aracılığıyla bunu yeniden kullanır.
:::

## Alıştırmalar

::: solution exr:dfn-small-definable
1. $0$ elemanı $\forall y \, \neg (y < x)$ ile, her eleman da @ex:dfn-n-order içindeki $\delta_k$ ile tanımlanır. $\{a_1, \dots, a_r\}$ kümesi $\delta_{a_1}(x) \vee \dots \vee \delta_{a_r}(x)$ ile, $\emptyset$ ise $\neg (x = x)$ ile tanımlanır.
2. $4$ modülünde $i \mapsto i + 1$ döndürmesi $C_4$'ün bir otomorfizmasıdır. @thm:dfn-automorphism gereğince tanımlanabilir bir $X$ kümesi kendi üzerine gönderilir. $X$ bir köşe içeriyorsa dördünü de içerir.
3. $0$'ı sabit bırakan otomorfizmalar, birim dönüşüm ile $1$ ile $3$'ün yerini değiştiren dönüşümdür. Dolayısıyla $0$ parametreli tanımlanabilir bir küme, $\{0\}$, $\{2\}$ ve $\{1, 3\}$ kümelerinden bazılarının birleşimidir. Bu tür her birleşim tanımlanabilir: $\{0\}$ kümesi $x = c$ ile, $\{1, 3\}$ kümesi $E(x, c)$ ile, $\{2\}$ kümesi $\neg (x = c) \wedge \neg E(x, c)$ ile, birleşimler de tikel evetlemelerle tanımlanır. Dolayısıyla böyle $8$ küme vardır.
:::

::: solution exr:dfn-which-complete
1. Tam, @prop:dfn-th-complete gereğince.
2. Tam değil: $(\mathbb{N}, <)$'de en küçük eleman vardır, $(\mathbb{Z}, <)$'de yoktur.
3. Tam: modelleri bir elemanlı kümelerdir, bunlardan herhangi ikisi izomorftur, dolayısıyla elemanter denktirler ve @prop:dfn-complete-iff-equivalent uygulanır.
4. Tam değil, @chk:dfn-categoricity gereğince.
5. Tam, @prop:dfn-acf-complete gereğince.
6. Tam değil: $\exists x \, (x \cdot x = 1 + 1)$ cümlesi $\mathbb{R}$'de doğru, $\mathbb{Q}$'da yanlıştır.
:::

::: solution exr:dfn-two-rounds
1. 1\. turda Kopyalayan herhangi bir noktayla karşılık verir. 2. turda Bozan daha önce seçilen noktayı oynarsa Kopyalayan onun eşiyle karşılık verir. Bozan onun altında bir nokta oynarsa Kopyalayan eşin altındaki herhangi bir noktayla karşılık verir; üstü için de aynı şekilde. İki sıralamanın da uç noktası olmadığı için karşılık vardır ve iki ikili bir kısmi izomorfizma oluşturur.
2. Bozan $\mathbb{Z}$'de önce $0$'ı, sonra $1$'i oynar. Kopyalayan $q < q'$ rasyonelleriyle karşılık vermelidir, yoksa kaybetmiştir. 3. turda Bozan $\mathbb{Q}$'da $(q + q') / 2$'yi oynar. Kopyalayan'ın $0$'dan büyük ve $1$'den küçük bir tam sayıya ihtiyacı vardır ve böyle bir sayı yoktur.
3. $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ yoğunluk cümlesinin derecesi $3$'tür. Bu cümle $\mathbb{Q}$'da doğru, $\mathbb{Z}$'de yanlıştır. Bozan'ın ilk iki hamlesi cümleyi $\mathbb{Z}$'de yanlış yapan $x$ ve $y$ değerleridir; üçüncü hamlesi ise $\mathbb{Q}$'da eşi olmayan bir $z$ değeridir.
:::

::: solution exr:dfn-real-order
$\{0\}$ kümesi $x + x = x$ ile, $\{1\}$ kümesi $x \cdot x = x \wedge \neg (x + x = x)$ ile tanımlanır. Bir gerçek sayı ancak ve ancak bir kare ise $\geq 0$ olduğundan, ancak ve ancak $(a, b)$'de $\exists z \, (b = a + z \cdot z)$ sağlanıyorsa $a \leq b$ olur. $n = 2$ ile @thm:dfn-automorphism gereğince, bir $\pi$ otomorfizması için ancak ve ancak $\pi(a) \leq \pi(b)$ ise $a \leq b$ olur.
:::

::: solution exr:dfn-evens-z
$x \mapsto x + 1$ dönüşümü $(\mathbb{Z}, <)$'in bir otomorfizmasıdır. Çift sayılar kümesini tek sayılar kümesinin üzerine götürür, bu yüzden @thm:dfn-automorphism gereğince çift sayılar kümesi parametresiz tanımlanamaz. $(\mathbb{Z}, +)$'de $\exists y \, (y + y = x)$ formülü bu kümeyi tanımlar. $x \mapsto x + c$ otomorfizmaları, $(\mathbb{Z}, <)$'de parametresiz tanımlanabilen alt kümelerin yalnızca $\emptyset$ ve $\mathbb{Z}$ olduğunu gösterir.
:::

::: solution exr:dfn-infinite-sets
$T$'nin bir modeli sonsuz bir kümedir. Aynı büyüklükteki iki küme arasında birebir örten bir fonksiyon vardır ve boş dilde böyle bir fonksiyon bir izomorfizmadır. Dolayısıyla $T$ her sonsuz büyüklükte kategoriktir. $T$'nin bir modeli, $\mathbb{N}$, vardır ve sonlu modeli yoktur. Dil sayılabilir olduğundan @thm:dfn-vaught gereğince $T$ tamdır. @prop:dfn-complete-iff-equivalent gereğince $\operatorname{Th}(\mathbb{N}) = \operatorname{Cn}(T) = T$.
:::

::: solution exr:dfn-z-plus-z
$d(u, v)$, $\mathbb{Z}$'deki uzaklık olsun; $\mathbb{Z} + \mathbb{Z}$'de ise $u$ ve $v$ aynı kopyadaysa uzaklık, değilse $\infty$ olsun. Kopyalayan, @prop:dfn-linear-orders-rank ispatındaki özelliği $i$. turdan sonra korur: seçilen noktalar eşleriyle aynı sıradadır ve uzaklıklar ya eşittir ya da ikisi de en az $2^{n - i}$'dir. Nöbetçi nokta gerekmez. Bozan, seçilmiş en yakın $u < v$ noktalarının arasında bir $x$ oynarsa Kopyalayan o ispattaki gibi karşılık verir. $x$ seçilmiş bütün noktaların altındaysa, en küçük eşten uzaklığı $e = 2^{n - i - 1}$'den küçük olduğunda aynı uzaklıkta onun altında bir noktayla, aksi hâlde $e$ uzaklıkta altında bir noktayla karşılık verir. İki sıralamanın da uç noktası olmadığı için bu noktalar vardır. Kopyalar arasındaki uzaklıklar $\infty$'dur ve bu her sınırdan büyük ya da ona eşittir, dolayısıyla durum incelemesi yürür. $n$. turdan sonra seçilen noktalar bir kısmi izomorfizma oluşturur. @thm:dfn-ef gereğince her $n$ için $(\mathbb{Z}, <) \equiv_n \mathbb{Z} + \mathbb{Z}$ olur ve her cümlenin bir $n$ derecesi vardır. Demek ki $(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$.
:::

::: solution exr:dfn-finite-structure
$A = \{a_1, \dots, a_m\}$ olsun ve $a_i$'ler farklı olsun. $\Delta(x_1, \dots, x_m)$, $\mathfrak{A}$'da $a_1, \dots, a_m$ noktalarında geçerli olan şu formüllerin tümel evetlemesi olsun: her $R$ bağıntı sembolü için $R(x_{i_1}, \dots, x_{i_r})$ ya da değillemesi; her $f$ fonksiyon sembolü için $f(x_{i_1}, \dots, x_{i_r}) = x_j$; her $c$ sabiti için $c = x_j$. $\mathcal{L}$ ve $m$ sonlu olduğundan bu tür formüller sonlu sayıdadır. Şunu alalım:
$$
\sigma = \exists x_1 \cdots \exists x_m \, \Big( \textstyle\bigwedge_{i < j} \neg (x_i = x_j) \wedge \forall y \, \textstyle\bigvee_{i} y = x_i \wedge \Delta \Big) .
$$
$x_i = a_i$ ile $\mathfrak{A} \models \sigma$ olur. $\mathfrak{B} \models \sigma$ ise ve tanıklar $b_1, \dots, b_m$ ise $a_i \mapsto b_i$ birebir örten bir fonksiyondur ve $\Delta$, bu fonksiyonun bağıntıları, fonksiyonları ve sabitleri koruduğunu söyler. Dolayısıyla $\mathfrak{B} \cong \mathfrak{A}$. $\operatorname{Th}(\mathfrak{A})$'nın her modeli $\sigma$'yı sağlar, yani $\mathfrak{A}$'ya izomorftur. $\mathfrak{B} \equiv \mathfrak{A}$ sonluysa $\mathfrak{B} \models \sigma$ olur ve $\mathfrak{B} \cong \mathfrak{A}$ olur.
:::

::: solution exr:dfn-z-not-categorical
@exr:dfn-z-plus-z gereğince $\mathbb{Z} + \mathbb{Z}$, $\operatorname{Th}(\mathbb{Z}, <)$'in bir modelidir ve sayılabilirdir. $\mathbb{Z}$'de herhangi iki elemanın arasında yalnızca sonlu sayıda eleman vardır. $\mathbb{Z} + \mathbb{Z}$'de ise $(0, 0)$ ile $(1, 0)$ arasında sonsuz sayıda eleman vardır. Bir izomorfizma bu özelliği korur, dolayısıyla iki sıralama izomorf değildir. Bir çelişki yoktur: @thm:dfn-vaught kategorikliğin tamlığı verdiğini söyler, karşıtını söylemez.
:::

::: solution exr:dfn-compute
Program, Kopyalayan'ın kazandığı en büyük tur sayısının tablosunu yazdırır; köşegende $4$ vardır. Köşegen dışında, $\min(m, k) \leq 2$ ise eleman $1$, $3 \leq \min(m, k) \leq 6$ ise $2$, $\min(m, k) \geq 7$ ise $3$ olur. Dolayısıyla $m \neq k$ için eleman, $\min(m, k) \geq 2^n - 1$ olan en büyük $n$'dir, yani $\lfloor \log_2 (\min(m, k) + 1) \rfloor$. Üst sınır @exr:dfn-linear-orders-sharp, alt sınır @prop:dfn-linear-orders-rank ile gelir. $4$ köşeli yolda ve $C_4$'te Kopyalayan $2$ turu kazanır: iki çizgede de her köşenin bir komşusu ve komşu olmayan başka bir köşesi vardır. Bozan, yolun tek komşusu olan bir ucu üzerinden $3$ turu kazanır ve derecesi $3$ olan $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$ cümlesi bunu gösterir. examples/F2/efgame testleri her iki sonucu da denetler.
:::

::: solution exr:dfn-embed-q
$A$'yı $a_0, a_1, a_2, \dots$ diye listeleyin. $h(a_k)$'yi $k$ üzerinde özyinelemeyle tanımlayın. $\{(a_i, h(a_i)) : i < k\}$ eşlemesi sıralamayı korur. $\mathbb{Q}$ yoğundur ve uç noktaları yoktur, dolayısıyla $h(a_0), \dots, h(a_{k - 1})$'e göre konumu, $a_k$'nin $a_0, \dots, a_{k - 1}$'e göre konumuyla aynı olan bir $q$ rasyoneli vardır. Bu, @lem:dfn-extension ispatının ileri yarısıdır ve sağdaki sıralamanın yalnızca bu özelliklerini kullanır. $h(a_k) = q$ olsun. O zaman $h$ sıralamayı korur ve sıralama kesin olduğundan $h$ birebirdir.
:::

::: solution exr:dfn-dlo-completions
1. $M$ sayılabilir bir model olsun ve $M'$, $M$'nin uç noktaları çıkarılmış hâli olsun. $M$'de $a < b$ ise aralarında bir eleman vardır ve bu bir uç nokta değildir, dolayısıyla $M' \neq \emptyset$. $M'$ yoğundur. En küçük elemanı yoktur: $m \in M'$ için altında, varsa $M$'nin en küçük elemanı vardır ve yoğunluk arada $M'$'den bir eleman verir. $M$'nin en küçük elemanı yoksa $m$'nin altındaki bir eleman $M'$'dedir. Aynı şekilde $M'$'nin en büyük elemanı yoktur. @thm:dfn-cantor gereğince $M' \cong \mathbb{Q} \cap (0, 1)$. İzomorfizmayı, varsa $M$'nin en küçük elemanını $0$'a, en büyük elemanını $1$'e göndererek genişletin.
2. $\lambda$ en küçük elemanın, $\gamma$ en büyük elemanın var olduğunu söylesin. İşaretlerin dört seçimi için $T_{\pm \pm}$, $\operatorname{Cn}(T_0 \cup \{\pm \lambda, \pm \gamma\})$ olsun. Madde 1 gereğince her birinin bir modeli vardır, sonlu modeli yoktur ve sayılabilir kategoriktir. @thm:dfn-vaught gereğince her biri tamdır. Birbirlerinden $\lambda$ ya da $\gamma$ üzerinde ayrıldıkları için farklıdırlar. $T_0$'ın tam bir $T'$ genişlemesi $\lambda$ ve $\gamma$'ya karar verir, dolayısıyla bir $T_{\pm \pm}$'yi içerir ve @chk:dfn-theories gereğince ona eşittir. Demek ki tam olarak dört tane vardır.
:::

::: solution exr:dfn-linear-orders-sharp
İpucundaki iddiayı ispatlayalım. Aralıkların içindeki oyun, uçların eşleştirilmesi anlamına gelir ve Bozan'ın bir aralığın dışında oynadığı nokta hiç gerekmez. Kopyalayan bir aralığın içinde, eşleşen aralığın dışındaki bir noktayla ya da bir uçla karşılık verirse hemen kaybeder.

$n = 0$ için ispatlanacak bir şey yoktur, çünkü $g, g' \geq 1$. İddia $n$ için geçerli olsun ve $g < 2^{n + 1}$ olan $g < g'$ alalım. $g < 2^n$ ise Bozan, $n$ için iddia gereğince $n$ turda kazanır. Aksi hâlde $2^n \leq g < g'$ olur ve Bozan uzun aralığın $u' + 2^n$ noktasını oynar. $g' > 2^n$ olduğundan bu nokta aralığın içindedir. Kopyalayan $1 \leq s \leq g - 1$ olacak şekilde $u + s$ ile karşılık verir.

- $s < 2^n$ ise sol parçaların uzunlukları $s \neq 2^n$'dir ve $\min = s < 2^n$.
- $s \geq 2^n$ ise sağ parçaların uzunlukları $g - s$ ve $g' - 2^n$'dir. Burada $g - s \leq g - 2^n < g' - 2^n$ ve $g - s \leq 2^{n + 1} - 1 - 2^n < 2^n$.

İki durumda da Bozan kalan $n$ turu, bu parçalarda oynayarak, $n$ için iddia gereğince kazanır.

Alıştırma için $L_m$'e $0$ ve $m + 1$'i, $L_k$'ye $0$ ve $k + 1$'i ekleyin. $m + 1 \neq k + 1$ uzunlukları $m + 1 < 2^n$ koşulunu sağlar, dolayısıyla Bozan $n$ turu kazanır.
:::

::: solution exr:dfn-infinite-sets-qe
@lem:dfn-qe-one gereğince, $\psi$ literallerin bir tümel evetlemesi olmak üzere $\exists y \, \psi$ durumunu ele almak yeter. $y$ içermeyen literaller $\exists y$'nin kapsamının dışına çıkar. $y = y$ literali atılabilir, $\neg (y = y)$ ise $\psi$'yi $\bot$'a denk yapar. Bileşenlerden biri $y = x_i$ ise $\exists y \, \psi$, $\psi$'de $y$ yerine $x_i$ konmuş formüle denktir. Aksi hâlde $\psi$, $\neg (y = x_i)$ formüllerinin tümel evetlemesidir ve sonsuz bir kümede böyle bir $y$ her zaman vardır, dolayısıyla $\exists y \, \psi$, $\neg \bot$'a denktir. Demek ki $T$ niceleyici elemeye sahiptir. yalnızca $x$ değişkenini içeren, niceleyicisiz ve $c_1, \dots, c_k$ parametreli bir formül $x = c_i$, $c_i = c_j$ ve doğruluk değerlerinden kurulur. Bu yüzden $\{c_i\}$ kümelerinin bir Boole bileşimini tanımlar; bu küme sonludur ya da tümleyeni sonludur. Tersine, $\{c_1, \dots, c_k\}$ kümesi $x = c_1 \vee \dots \vee x = c_k$ ile, tümleyeni ise onun değillemesi ile tanımlanır.
:::

::: solution exr:dfn-ax-frobenius
1. $1 + 1 = 0$ cümlesi.
2. $p$ karakteristiğinde $0 < i < p$ için $\binom{p}{i}$ binom katsayıları $0$'dır, dolayısıyla $(a - b)^p = a^p - b^p$. $a^p = b^p$ ise $(a - b)^p = 0$ olur ve bir cisimde kuvveti $0$ olan sıfırdan farklı eleman yoktur, yani $a = b$. Dönüşüm, tek değişkenli $p$ dereceli bir polinom dönüşümüdür. @lem:dfn-ax-closure gereğince örtendir, dolayısıyla $K_p$'nin her elemanı bir $p$-inci kuvvettir.
3. Birebirlik madde 2'deki gibi sağlanır. $g$ ve $h \neq 0$ polinomları için $t = (g / h)^p$ olsun. O zaman $t \cdot h^p = g^p$ olur. Soldaki derece $1 + p \deg h$'dir ve $p$'ye bölününce kalan $1$ olur; sağdaki derece $p \deg g$'dir ve kalan $0$ olur. Bu bir çelişkidir.
:::

::: solution exr:dfn-vaught
Vaught testi, sonlu modeli olmayan ve büyüklüğü en az dilin büyüklüğü kadar olan bir sonsuz büyüklükte kategorik olan bir teori ister. Sayılabilir bir dil için bu, @thm:dfn-vaught teoremidir. Alıştırmadaki $T$ teorisi için, $<$ ve $P$'yi koruyan sonlu bir $p$ kısmi izomorfizması ve yeni bir $a$ noktası alın. $a$, tanım kümesinin iki noktası arasında yer alsın. Öbür modelin eşleşen aralığında $P$'li bir nokta ve $P$'siz bir nokta vardır. $a$ ile aynı $P$ değerine sahip olanı seçin. $a$ tanım kümesinin bütün noktalarının üstünde olsun. Öbür modelin uç noktası olmadığından en büyük noktanın görüntüsünün üstünde bir nokta vardır ve aralarında $P$'li ve $P$'siz noktalar bulunur. Altı için durum aynıdır. Dolayısıyla @lem:dfn-extension içindeki genişletme adımı $T$ için geçerlidir ve @thm:dfn-cantor ispatı $T$'nin sayılabilir kategorik olduğunu verir. $T$'nin bir modeli vardır: $P$, paydası $2$'nin kuvveti olan rasyonellerin kümesi olacak şekilde $\mathbb{Q}$. $T$'nin modelleri sonsuzdur, dolayısıyla @thm:dfn-vaught gereğince $T$ tamdır.
:::

::: solution exr:dfn-ehrenfeucht
1. $\mathfrak{A}$ ve $\mathfrak{B}$, $\mathrm{DLO}$'nun modelleri olsun. @lem:dfn-extension gereğince Kopyalayan, her sonlu kısmi izomorfizmayı iki taraftan herhangi birinin herhangi bir noktasıyla genişletebilir; dolayısıyla her $n$ için $n$ turluk oyunu kazanır. @thm:dfn-ef gereğince her $n$ için $\mathfrak{A} \equiv_n \mathfrak{B}$ olur, yani $\mathfrak{A} \equiv \mathfrak{B}$.
2. @exr:dfn-z-plus-z içindeki stratejiyi bir nöbetçi ile kullanın: $\mathbb{N}$'nin en küçük elemanı $0$, oyundan önce $\mathbb{N} + \mathbb{Z}$'nin en küçük elemanıyla eşleştirilir. $\mathbb{N}$'nin bir noktası ile $\mathbb{Z}$ kopyasının bir noktası arasındaki uzaklık $\infty$'dur. İki sıralamanın da en büyük elemanı yoktur, dolayısıyla seçilmiş bütün noktaların üstünde karşılıklar vardır; seçilmiş en küçük noktanın altında ise nöbetçi, @prop:dfn-linear-orders-rank içindeki gibi aralığı sınırlar. Böylece Kopyalayan her $n$ için $n$ turu kazanır ve @thm:dfn-ef, $(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$ sonucunu verir.
:::

::: solution exr:dfn-langford
Terimler değişkenler ile $b$ ve $e$ sabitleridir. @lem:dfn-qe-one ve @alg:dfn-dlo-qe içindeki normal biçim gereğince, $u, v, w$, $y$'den farklı değişkenler ya da sabitler olmak üzere $u < y$, $y < v$ ve $y = w$ formüllerinin bir tümel evetlemesinden $\exists y$'yi kaldırmak yeter. $y < y$ bileşeni $\bot$ verir. Bileşenlerden biri $y = w$ ise $y$ yerine $w$ konur. Aksi hâlde $U$ alt sınırlar $u$'nun, $V$ üst sınırlar $v$'nin kümesi olsun. O zaman $\exists y \, \psi$, $T$'de şuna denktir:
$$
\textstyle\bigwedge_{u \in U, \, v \in V} u < v \ \wedge \ \textstyle\bigwedge_{u \in U} u < e \ \wedge \ \textstyle\bigwedge_{v \in V} b < v .
$$
$U$ ve $V$ ikisi de boş değilse yoğunluk, en büyük $u$ ile en küçük $v$ arasında bir $y$ verir. $V$ boşsa her $u < e$ olduğunda $y = e$ işe yarar; bir $u$, $e$'ye eşitse $y$ yoktur. $U$ boş olduğunda durum, $b$ ile aynıdır. Demek ki $T$ niceleyici elemeye sahiptir.

Sabitler olmadan, tek değişkeni $x$ olan bir atomik formül $x = x$ ya da $x < x$'tir; dolayısıyla yalnızca $x$ değişkenini içeren, niceleyicisiz bir formül $\emptyset$'i ya da bütün evreni tanımlar. $\forall y \, (x = y \vee x < y)$ formülü, tek elemanı en küçük eleman olan kümeyi tanımlar; en az iki elemanlı bir modelde bu küme ne $\emptyset$ ne de bütün evrendir.
:::
