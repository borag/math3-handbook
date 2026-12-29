---
title: Çözümler
source: content/F8-model-theory/04-quantifier-elimination/solutions.md
source_hash: "ce55d10e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qelm-opening
1. Birinci gölge bütün $y \neq 0$'ların kümesidir. İkincisi $-1 \leq y \wedge y \leq 1$ ya da $y^2 \leq 1$'dir.
2. $9 - 4c$ diskriminantı bir rasyonel sayının karesi olmalıdır; bu diskriminant bir tam sayıdır ve tek sayıdır. $-10 \leq c \leq 2$ için $1, 5, \dots, 49$ değerlerini alır ve bunların arasındaki kareler $1, 9, 25, 49$'dur. Bunlar $c = 2, 0, -4, -10$ verir. $c > 2$ için diskriminant negatiftir.
3. $(1, 1)$ dışındaki bütün ikililer için. $x = 0$ ve $x = 1$ değerleri $c$ ve $1 + b + c$ verir ve ikisi birden yalnızca $b = c = 1$ için $0$'dan farklıdır. Formül tam kareye tamamlamadan gelir. Bu, $2$'ye böler ve bu cisimde $2 = 0$'dır.
:::

::: answer chk:qelm-meaning
1. Hayır. Niceleyicisiz $c = d$ cümlesi bazı modellerde doğru, bazılarında yanlıştır. $c = d$ olan bir yapı $c \neq d$ olan bir modele gömülmez ve @prop:qelm-complete uygulanmaz.
2. Formül $\neg \exists y \, (y < a \wedge \neg y < b)$'ye denktir. $b \leq y < a$ olan bir $y$, ancak ve ancak $b < a$ ise vardır. Demek ki sonuç $\neg b < a$'dır.
3. Her zaman değil, çünkü $\mathfrak{A}$'nın $T$'nin bir modeli olması gerekmez. Örneğin sonsuz bir kümenin sonlu bir alt kümesi elemanter bir alt yapı değildir. $\mathfrak{A}$, $T$'nin bir modeliyse @prop:qelm-elementary gereğince cevap evettir.
:::

::: answer chk:qelm-test
1. $0$ ve $2$ parametreleriyle $0 < x \wedge x < 2$'yi alın. $\mathfrak{N}$'de $0$ ve $2$ noktaları komşudur, dolayısıyla çözüm yoktur. $\mathfrak{M}$'de $1$ noktası bir çözümdür.
2. 2. koşulun $\mathfrak{M}$ ve $\mathfrak{N}$ için kullanıldığı yerde. Bu koşul yalnızca $T$'nin modellerinden söz eder ve bu yüzden $T$, modeli bulunan cümleler kümesinin içindedir.
3. Çünkü $\exists x$ bir tikel evetlemenin içine geçer: $\exists x \, (\varphi_1 \vee \varphi_2)$, $\exists x \, \varphi_1 \vee \exists x \, \varphi_2$'ye denktir. Her niceleyicisiz formül, @lem:dfn-qe-one lemmasındaki gibi, literallerin tümel evetlemelerinin bir tikel evetlemesine denktir.
:::

::: answer chk:qelm-model-complete
1. Hayır. $[0, 2]$ sıralaması $[0, 1]$'e izomorftur, dolayısıyla aynı teorinin bir modelidir ve $[0, 1] \subseteq [0, 2]$'dir. $1$ noktası $[0, 1]$ içinde son noktadır, ama $[0, 2]$ içinde değildir. Demek ki alt yapı elemanter değildir.
2. $\mathfrak{N} \supseteq \mathfrak{M}$, $T$'nin bir modeli olsun. O zaman $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur, dolayısıyla $M$ içindeki parametrelerle $\mathfrak{N}$'de doğru olan her formül $\mathfrak{M}$'de doğrudur. Bu, özel olarak ilkel formüller için geçerlidir.
3. Hayır. $\exists y \, (y + y = 1)$ formülü $\mathbb{Q}$ içinde doğru, $\mathbb{Z}$ içinde yanlıştır.
:::

::: answer chk:qelm-examples
1. $3a < 2b$. Koşul $3a < 6x < 2b$ der. $3a < 2b$ ise bunların tam ortasındaki $y$'yi ve $6x = y$ olan $x$'i alın.
2. $0$ grubu öbür bütün aksiyomları sağlar, ama $\exists x \, \neg x = 0$ onda yanlıştır. Dolayısıyla teori tam olmazdı. Test de başarısız olur: $0$, $0$'ın ve $\mathbb{Q}$'nun bir ortak alt yapısıdır ve $0 < x$'in yalnızca $\mathbb{Q}$ içinde bir çözümü vardır.
3. Örneğin bütün $g > 0$'ların kümesi. Hiçbir doğru tanımlanabilir değildir. @cor:qelm-doag-line gereğince sonsuz bir tanımlanabilir küme, bir $g < h$ ikilisi için $g$ ile $h$ arasındaki bütün noktaları içerir. Bunların arasında $g$'ye yakın, birinci koordinatı aynı olan iki nokta vardır. Demek ki yalnızca birinci koordinatı sabit olan doğrular kalır. Böyle bir doğrunun grupta üst sınırları vardır, ama en küçük üst sınırı yoktur. Aralıkların ve noktaların, bir üst sınırı olan, boş olmayan sonlu bir birleşiminin ise bir en küçük üst sınırı vardır.
:::

::: answer chk:qelm-presburger
1. $15$ ile $2b$'nin kesin olarak arasında $6$'nın bir katına ihtiyacımız vardır. Birincisi $18$'dir, dolayısıyla $2b > 18$ olur ve en küçük tam sayı $b = 10$'dur. Çözüm $x = 3$'tür.
2. $B$ boştur ve $\Delta = 2$'dir. $\varphi_{-\infty}(r)$ formülü $\neg \bot \wedge D_2(r)$'dir. $r = 2$ için doğrudur, dolayısıyla sonuç $\neg \bot$'tur.
3. 1. ve 2. aksiyomlar doğrudur: $(0, 0)$ ile $(0, 1)$ arasında hiçbir şey yoktur. 3. aksiyom $n = 2$ için yanlıştır, çünkü $(1, 0)$ ve $(1, 0) - (0, 1)$'in hiçbiri bir elemanın iki katı değildir. $\mathbb{Q} \times \mathbb{Z}$ içinde birinci koordinat her zaman bölünebilir, dolayısıyla üç aksiyom da doğrudur. 4. aksiyomdaki gibi $D_n$ ile bu, $T_{\mathbb{Z}}$'nin bir modelidir.
:::

::: answer chk:qelm-existentially-closed
1. Sıralamanın sonlu olduğunu varsayalım. Bir son $a$ noktası vardır (bir sıralama boş değildir). Daha büyük bir sıralamada $a$'nın üstünde bir nokta vardır, dolayısıyla $\exists y \, (a < y)$ orada doğru, verilen sıralamada yanlıştır.
2. @thm:qelm-robinson-test gereğince ya da @chk:qelm-model-complete içindeki ikinci soru gereğince, $T$'nin bütün modelleri.
3. Tam olarak $8$ elemanlı uzaylar. Böyle bir uzayın, teorinin daha büyük bir modeli yoktur. Daha küçük bir $V$ uzayı $8$ elemanlı bir uzayın içindedir ve $V$'nin bütün elemanlarından farklı bir $y$ bulunduğunu söyleyen formül orada doğru, $V$'de yanlıştır.
:::

::: answer chk:qelm-companions
1. İlk elemanı $c$ olan ve son elemanı olmayan yoğun doğrusal sıralamaların teorisi. Bu dilde onda niceleyici eleme vardır (@exr:qelm-first-element), dolayısıyla model tamdır. İlk elemanı $c$ olan her $L$ doğrusal sıralaması, $m \mapsto (m, 0)$ ile $L \times \mathbb{Q}$'nun $\{z \geq (c, 0)\}$ parçasının içindedir.
2. $T$'nin kendisi. Model tamdır ve her model kendisinin içindedir.
3. Hayır. Sonsuz bir küme, en çok $5$ elemanlı bir kümenin alt kümesi değildir. O teorinin eşlikçisi, tam olarak $5$ elemanlı kümelerin teorisidir.
:::

::: answer chk:qelm-computing
1. $l = 2$. $2x$ yerine $x$ ile formül $y < x \wedge x < z \wedge D_2(x)$ olur. Demek ki $\Delta = 2$ ve $B = \{y\}$'dir ve $\varphi_{-\infty}$, $\bot$'tur. Sonuç $(y + 1 < z \wedge D_2(y + 1)) \vee (y + 2 < z \wedge D_2(y + 2))$'dir. $y < y + r$ parçaları doğrudur ve yazılmayabilir.
2. Örneğin $x < y$ ya da $x < y \wedge D_3(x)$. Alt sınır yoktur, ama çözümler vardır.
3. Evet. $x \mapsto -x$ dönüşümü iki tür sınırı birbiriyle değiştirir. O zaman test noktaları, $x < t$ parçalarındaki $t$ terimleri için $t - r$'dir ve bir $\varphi_{+\infty}$ formülü gerekir. Daha az sınırı olan yanı seçmek iyidir.
:::

## Alıştırmalar

::: solution exr:qelm-between
1. Sonuç $b < a$'dır. $x$ bir çözümse $b < x < a$, dolayısıyla $b < a$ olur. $b < a$ ise sıralama yoğun olduğundan aralarında bir nokta vardır.
2. Sonuç $c < a \wedge c < b$'dir. Bir $x$ çözümü için $c < x < a$ ve $c < x < b$ olur. Tersine, $c < a$ ve $c < b$ olsun ve $e$, $a$ ile $b$'nin küçük olanı olsun. Yoğunluk gereğince $c$ ile $e$ arasında sonsuz sayıda nokta vardır. Bunlardan biri $d$'den farklıdır.
:::

::: solution exr:qelm-two-points
1. Sonsuz bir kümede her zaman üçüncü bir nokta vardır, dolayısıyla sonuç $\neg \bot$'tur.
2. İki elemanlı bir kümede $a$ ve $b$'den farklı bir nokta, ancak ve ancak $a = b$ ise vardır. Demek ki sonuç $a = b$'dir.
:::

::: solution exr:qelm-binary-space
$T_K$'de niceleyici eleme vardır, dolayısıyla $\{v\}$ üzerinde tanımlanabilen bir kümenin $v$ parametresiyle niceleyicisiz bir tanımı vardır. $x$ ve $v$'deki terimler, denklik farkıyla, $0$, $v$, $x$ ve $x + v$'dir. Bunlardan ikisi arasındaki bir denklem her zaman doğrudur, her zaman yanlıştır ya da $x = 0$'a veya $x = v$'ye denktir ya da $x$ içermeyen $v = 0$'dır.

$v \neq 0$ ise tanımlanabilir kümeler $\{0\}$, $\{v\}$ ve $V \setminus \{0, v\}$ kümelerinin birleşimleridir. Bu $8$ küme eder. $v = 0$ ise bunlar $\{0\}$ ve $V \setminus \{0\}$'ın birleşimleridir ve $4$ tanedir: $\emptyset$, $\{0\}$, $V \setminus \{0\}$ ve $V$.
:::

::: solution exr:qelm-three-x
Bir çözüm, ancak ve ancak $3$'ün $a$'dan sonraki ilk katı $b$'den küçükse vardır. $D_3(a)$ ise bu kat $a + 3$'tür. $a \equiv 1 \pmod 3$ ise $a + 2$, $a \equiv 2 \pmod 3$ ise $a + 1$'dir. Demek ki sonuç şudur:
$$ (a + 3 < b \wedge D_3(a)) \vee (a + 2 < b \wedge D_3(a + 2)) \vee (a + 1 < b \wedge D_3(a + 1)) . $$
$b > a + 3$ için her zaman bir çözüm vardır.
:::

::: solution exr:qelm-integer-order
1. $(0, 1)$ ve $(0, 2)$ ikilileri aynı $x < y$, $y < x$, $x = y$, $x < x$ ve benzeri atomik formülleri sağlar. Dolayısıyla aynı niceleyicisiz formülleri sağlarlar. Ama $\exists z \, (x < z \wedge z < y)$ yalnızca ikinci ikili için doğrudur.
2. $T$ bu teori olsun. Modellerinde $S$, sıralamayı iki yönde de koruyan bir birebir örten dönüşümdür, $S^{-1}$ onun tersidir ve $S(x)$, $x$'ten sonraki noktadır. @lem:dfn-qe-one gereğince $\exists x$'i literallerin bir tümel evetlemesinden kaldırırız. Her terim, $k \in \mathbb{Z}$ ile $S^k(y)$'dir ve $S^k(x) < t$, $x < S^{-k}(t)$'ye denktir. İki yanında da $x$ bulunan bir $S^k(x) < S^j(x)$ ya da $S^k(x) = S^j(x)$ atomik formülü her zaman doğrudur ya da her zaman yanlıştır. Demek ki öbür her literal, $x$'i $x$ içermeyen bir $t$ terimiyle karşılaştırır. $\neg x < t$ yerine $x = t \vee t < x$, $\neg t < x$ yerine $x = t \vee x < t$ ve $\neg x = t$ yerine $x < t \vee t < x$ koyun ve dağıtın. Bir tümel evetleme $x = t$ içeriyorsa $x$'in yerine $t$ koyun. Öbürlerinde, $x$ içermeyen literallerle birlikte $\bigwedge t_i < x \wedge \bigwedge x < u_j$ kalır. Hiç $t_i$ yoksa ya da hiç $u_j$ yoksa bir çözüm vardır, çünkü hiçbir modelin ilk ya da son noktası yoktur. Aksi hâlde en küçük aday, en büyük $t = t_i$ için $S(t)$'dir. Demek ki $\exists x$, bütün $S(t_i) < u_j$'lerin tümel evetlemesine denktir.
:::

::: solution exr:qelm-first-element
$\{q \in \mathbb{Q} : q \geq 0\}$ modelini alın. $0$ ve $1$ noktaları bir $x$ değişkeninde aynı niceleyicisiz formülleri sağlar, çünkü ikisi için de $x = x$ doğru, $x < x$ yanlıştır. Ama $\exists y \, (y < x)$, $1$ için doğru, $0$ için yanlıştır. Demek ki $T$'de niceleyici eleme yoktur.

İlk eleman için bir $c$ sabiti ekleyin. @lem:dfn-qe-one gereğince $\exists x$'i literallerin bir tümel evetlemesinden kaldırın. Son çözümdeki gibi bunun $\bigwedge t_i < x \wedge \bigwedge x < u_j$ ve $x$ içermeyen literaller olduğunu varsayabiliriz; burada $c$, terimlerden biri olabilir. En az bir $t_i$ varsa, yoğunluk gereğince ve son eleman olmadığından, $\exists x$ bütün $t_i < u_j$'lerin tümel evetlemesine denktir. Hiç $t_i$ yoksa en iyi aday $x = c$'dir ve sonuç bütün $c < u_j$'lerin tümel evetlemesidir.
:::

::: solution exr:qelm-divisible
*Eleme.* $G$ bir model olsun. $g \in G$ ve $n \geq 1$ için $nh = g$ olan tam olarak bir $h$ vardır, çünkü $G$ burulmasızdır. Demek ki $G$, $\frac{m}{n} g = m h$ ile, tam olarak bir yolla $\mathbb{Q}$ üzerinde bir vektör uzayıdır. $0$ olmadığından sonsuzdur. Demek ki $T$'nin modelleriyle $T_{\mathbb{Q}}$'nun modelleri aynı gruplardır. $\varphi$, $\{+, -, 0\}$'ın bir formülü olsun. @thm:qelm-examples gereğince bu, $T_{\mathbb{Q}}$ modülünde $\mathcal{L}_{\mathbb{Q}}$'nun niceleyicisiz bir $\theta$ formülüne denktir. $\theta$'nın her atomik formülü, $\lambda_i x_i$ terimlerinin bir toplamının $0$ olduğunu söyler. Onu $\lambda_i$'lerin bir ortak paydasıyla çarpın. Sonuç, tam sayı katsayılı bir denklemdir ve bu $\{+, -, 0\}$'ın bir formülüdür.

*Eşlikçi.* @prop:qelm-elementary gereğince $T$ model tamdır ve $T$'nin her modeli burulmasız bir değişmeli gruptur. Şimdi $A$ burulmasız bir değişmeli grup olsun. $a \in A$ ve $n \geq 1$ olan $(a, n)$ ikilileri üzerinde $(a, n) \sim (b, m)$, $ma = nb$ demek olsun. Bu geçişlidir: $ma = nb$ ve $kb = mc$ ise $m k a = n k b = n m c$ ve, $A$ burulmasız olduğundan, $ka = nc$ olur. $\frac{a}{n}$ sınıfları, kesirlerin toplamasıyla bölünebilir ve burulmasız bir değişmeli grup oluşturur ve $a \mapsto \frac{a}{1}$ bir gömmedir. $A = 0$ ise onun yerine $\mathbb{Q}$'yu alın.
:::

::: solution exr:qelm-even
$\theta(x)$, parametreleri $\mathbb{Z}$ içinde olan niceleyicisiz bir formül olsun. İçindeki her atomik formül, $k$ ve $b$ tam sayılarıyla $kx + b = 0$'a ya da $0 < kx + b$'ye denktir. $k = 0$ için doğruluğu $x$'e bağlı değildir. $k \neq 0$ için doğruluğu bütün $x > \lvert b \rvert$ için sabittir. Demek ki, $\theta(x)$'in doğruluk değeri bütün $x > N$ için aynı olacak biçimde bir $N$ vardır. Çift sayıların kümesinin bu özelliği yoktur.
:::

::: solution exr:qelm-inductive
$T$ model tam olsun ve $(\mathfrak{M}_i)_{i \in I}$, bir $I$ doğrusal sıralaması için $T$'nin modellerinin bir zinciri olsun. $i < j$ için $\mathfrak{M}_i \subseteq \mathfrak{M}_j$, dolayısıyla $\mathfrak{M}_i \preccurlyeq \mathfrak{M}_j$ olur. Zincir elemanterdir ve @thm:mstr-elementary-chain gereğince birleşimi her $\mathfrak{M}_i$'nin bir elemanter genişlemesidir. Demek ki birleşim $T$'nin bir modelidir ve $T$ tümevarımsaldır.

Doğrusal sıralamaların teorisi evrenseldir, dolayısıyla tümevarımsaldır. Model tam değildir: $0$ ve $1$ noktalarından oluşan sıralama, $0 < 2 < 1$ sıralamasının bir alt yapısıdır, ama yalnızca ikincisinde $0$ ile $1$ arasında bir nokta vardır.
:::

::: solution exr:qelm-not-model-complete
$T = \operatorname{Th}(\mathbb{Z}, <)$ olsun. Bir yapının teorisi olduğu için tamdır. Sıralamasıyla çift sayıların $2\mathbb{Z}$ kümesi $x \mapsto 2x$ ile $\mathbb{Z}$'ye izomorftur, dolayısıyla $T$'nin bir modelidir ve $\mathbb{Z}$'nin bir alt yapısıdır. $\exists y \, (0 < y \wedge y < 2)$ formülü $\mathbb{Z}$ içinde doğru, $2\mathbb{Z}$ içinde yanlıştır. Demek ki $2\mathbb{Z}$ elemanter bir alt yapı değildir.
:::

::: solution exr:qelm-fields
$K$ varlıksal kapalı bir cisim ve $f = a_n X^n + \dots + a_0$, $n \geq 1$, katsayıları $K$ içinde ve $a_n \neq 0$ olan bir polinom olsun. @thm:splf-existence gereğince $K$'nin, içinde $f$'nin bir kökü olan bir $L$ genişleme cismi vardır. Dolayısıyla $K$ içindeki parametrelerle $\exists y \, (a_n y^n + \dots + a_1 y + a_0 = 0)$ ilkel formülü $L$ içinde doğrudur. $L$ cismi, cisimler teorisinin daha büyük bir modelidir, dolayısıyla formül $K$ içinde doğrudur. Pozitif dereceli her polinomun $K$ içinde bir kökü vardır ve $K$ cebirsel kapalıdır.
:::

::: solution exr:qelm-frobenius
1. $y$'yi sabit tutalım. $4x = c - 7y$ olan bir $x \geq 0$, ancak ve ancak $7y \leq c$ ve $D_4(c - 7y)$, yani $D_4(c + y)$ ise vardır. $D_4(c + y)$ olan en küçük $y \geq 0$, $0, 1, 2, 3$'ten biridir ve en iyi seçim odur. Demek ki sonuç $\bigvee_{r = 0}^{3} (7r \leq c \wedge D_4(c + r))$'dir. $D_4(c + r)$ olan $c$'lerin sınıfında $7r$'nin altındaki sayılar eksiktir. En büyüğü $7r - 4$'tür ve $r = 3$ için bu $17$'dir.
2. $c \geq 0$ için $r \in \{0, \dots, a - 1\}$, $a \mid c - br$ olan sayı olsun. $b$, $a$ modülünde tersinir olduğundan bu sayı vardır ve tektir. Bir çözüm, ancak ve ancak $br \leq c$ ise vardır. Bu sınıfta eksik olan en büyük sayı $br - a$'dır. $r = a - 1$ için bu, hepsinin en büyüğüdür: $b(a - 1) - a = ab - a - b$. Pozitiftir, çünkü böyle iki sayı için $(a - 1)(b - 1) \geq 2$'dir.
:::

::: solution exr:qelm-equivalence
1. @lem:dfn-qe-one gereğince $\exists x$'i literallerin bir tümel evetlemesinden kaldırın. Her zaman doğru olan $x = x$ ve $E(x, x)$'i atarız. Bunların değillemelerinden birini içeren bir tümel evetleme $\bot$'a denktir. $x = t$ geçiyorsa $x$'in yerine $t$ koyun. Aksi hâlde $x$ içeren literaller birkaç $E(x, t_i)$, $\neg E(x, u_j)$ ve $\neg x = w_k$'dir. En az bir $E(x, t_1)$ geçiyorsa $\exists x$, $\bigwedge_i E(t_1, t_i) \wedge \bigwedge_j \neg E(t_1, u_j)$'ye denktir. Gerçekten, $t_1$'in sınıfı sonsuzdur, dolayısıyla sonlu sayıda $w_k$ onu doldurmaz. Hiç $E(x, t_i)$ geçmiyorsa her zaman bir çözüm vardır: hiçbir $u_j$ ve hiçbir $w_k$ içermeyen bir sınıfta bir nokta alın. Demek ki $T$'de niceleyici eleme vardır. Sabitsiz bir dilde tek niceleyicisiz cümleler $\bot$'tan kurulanlardır, dolayısıyla her cümle ya da değillemesi $T$'den çıkar ve $T$ tamdır.
2. $a$'nın sınıfının bir öbür $a'$ elemanı vardır ve tek aday $x = a'$'dür. Bu, ancak ve ancak $b \neq a'$ ise bir çözümdür. Bu da $a = b \vee \neg E(a, b)$'ye denktir.
:::

::: solution exr:qelm-no-product
Parametreli bir formülün $(\mathbb{R}, +, -, 0, <)$ içinde $xy = z$ olan bütün $(x, y, z)$'lerin kümesini tanımladığını varsayalım. $y$'nin yerine $x$ koyun. O zaman parametreli bir formül $P = \{(x, z) : z = x^2\}$ kümesini tanımlar.

$\mathbb{R}$ grubu $\operatorname{DOAG}$'nin bir modelidir. @thm:qelm-doag gereğince $P$'yi tanımlayan, parametreli niceleyicisiz bir $\theta(x, z)$ formülü vardır. İçindeki her atomik formül $f_i(x, z) = 0$'a ya da $0 < f_i(x, z)$'ye denktir; burada $m_i, n_i$ tam sayıları ve $b_i \in \mathbb{R}$ ile $f_i(x, z) = m_i x + n_i z + b_i$'dir. $m_i = n_i = 0$ ise doğruluğu sabittir. Öbür durumlarda $f_i = 0$ bir doğrudur. Bir doğru parabolle en çok iki noktada buluşur. Demek ki bu sonlu sayıda doğrunun hiçbiri üzerinde olmayan bir $p \in P$ noktası vardır.

$p$'de bu $f_i$'lerin hepsi $0$'dan farklıdır. Süreklidirler, dolayısıyla $p$'nin çevresinde, hiçbirinin işaret değiştirmediği bir disk vardır. Demek ki $\theta$'nın doğruluk değeri diskin tamamında aynıdır. $p$'de doğrudur, dolayısıyla diskin tamamı $P$'nin içindedir. Bu yanlıştır, çünkü $P$ her düşey doğru üzerinde yalnızca bir nokta içerir.
:::

::: solution exr:qelm-dense-codense
1. $\mathbb{Q}$'yu alın ve $P$, $k / 2^n$ kesirlerinin kümesi olsun. İki rasyonel sayı arasında böyle bir kesir vardır; ayrıca $3 \nmid k$ ve $n \geq 1$ ile $k / 3^n$ biçiminde, $P$ içinde olmayan bir kesir de vardır.

   Eleme için literallerin bir tümel evetlemesini alın. $x = t$ geçiyorsa $x$'in yerine $t$ koyun. $<$ ve $=$'nin değillemelerini yoğun sıralamalardaki gibi kaldırın. Geriye $\bigwedge t_i < x$, $\bigwedge x < u_j$, belki $P(x)$ ya da $\neg P(x)$ ve $x$ içermeyen literaller kalır. $P(x)$ ve $\neg P(x)$'in ikisi de geçiyorsa sonuç $\bot$'tur. Aksi hâlde sonuç, bütün $t_i < u_j$'lerin tümel evetlemesidir. Bunlar doğruysa en büyük $t_i$ ile en küçük $u_j$ arasında iki nokta vardır ve bunların arasında $P$ içinde bir nokta ve $P$ dışında bir nokta vardır. Hiç $t_i$ yoksa ya da hiç $u_j$ yoksa ilk ve son nokta bulunmadığını kullanın. Dilin sabiti yoktur, dolayısıyla niceleyicisiz cümleler yalnızca $\bot$'tan kurulur ve $T$ tamdır.
2. $T$'de niceleyici eleme vardır, dolayısıyla @prop:qelm-elementary gereğince model tamdır ve modelleri bir yüklemi olan doğrusal sıralamalardır. $\mathfrak{M}$, bir $P$ yüklemi olan bir doğrusal sıralama olsun. $M \times \mathbb{Q}$ üzerinde sözlük sıralamasını alın. $(m, 0)$, ancak ve ancak $m \in P$ ise yeni yüklemin içinde olsun ve $q \neq 0$ olan $(m, q)$, ancak ve ancak $q$ bir $k / 2^n$ kesriyse onun içinde olsun. O zaman $m \mapsto (m, 0)$ bir gömmedir. $M \times \mathbb{Q}$'nun iki noktası arasında, bir $\{m\} \times \mathbb{Q}$ kopyasının $(m, 0)$'ı içermeyen bir aralığı vardır ve bu aralıkta iki türden de noktalar vardır. Demek ki $M \times \mathbb{Q}$, $T$'nin bir modelidir.
:::

::: solution exr:qelm-steps
1. $k_i$, $i$. atomik formülde $x$'in katsayısının mutlak değeri ve $l$, $k_i$'lerin en küçük ortak katı olsun. O zaman $l \leq k_1 \cdots k_n \leq A^n$ olur. 2. adımda bir $D_{m_i}$ formülü $D_{m_i l / k_i}$ olur ve $D_l$ eklenir. Bu sayıların hepsi $l \cdot \prod m_i$'yi böler, dolayısıyla $\Delta \leq A^n M^n$ olur. $B$ kümesinin en çok $n$ elemanı vardır, dolayısıyla 5. adım en çok $(n + 1)(AM)^n$ formülü birleştirir.
2. Burada $l = p_1 \cdots p_n$'dir ve 2. adımdan sonraki tek bölünebilme $D_l(x)$'tir. Demek ki $\Delta = p_1 \cdots p_n \geq 2^n$'dir ve $B$'nin $n$ elemanı vardır. Ama yeterince büyük her $x$, $\varphi$'yi sağlar, dolayısıyla $\exists x \, \varphi$, $\neg \bot$'a denktir. Algoritma, testler elinde olmadan bunu görmez.
3. Bütün $k_i$'ler $\operatorname{lcm}(1, \dots, A)$'yı, bütün $m_i$'ler $\operatorname{lcm}(1, \dots, M)$'yi böler. Demek ki $\Delta$, $\operatorname{lcm}(1, \dots, A) \cdot \operatorname{lcm}(1, \dots, M)$'yi böler.
:::

::: solution exr:qelm-groups
1. $k$, $K$ içinde $K \models \psi(k)$ olan bir sıralı olsun. $G \times K$ içinde $G \times \{1\}$ alt grubu $G$'nin bir kopyasıdır, $\{1\} \times K$ ise $K$'nin bir kopyasıdır. $\psi$ formülü niceleyicisizdir, dolayısıyla $G \times K$ içindeki $(1, k)$ sıralısı için doğrudur. Demek ki $\exists x \, \psi(x)$, $G$'yi içeren bir grupta doğrudur. $\psi$'yi literallerin tümel evetlemelerinin bir tikel evetlemesi olarak yazın. Böylece elde edilen ilkel cümlelerden biri $G \times K$ içinde doğrudur, dolayısıyla $G$ içinde doğrudur.

   Sonlu bir $F$ grubu için $\psi$, her $f \in F$ için bir $x_f$ değişkeniyle, bütün $f, g$ için $x_f x_g = x_{fg}$ olduğunu ve bütün $x_f$'lerin farklı olduğunu söylesin. $F$ grubu $\psi$'yi sağlar, dolayısıyla $G$, $F$'nin bir kopyasını içerir.
2. *Yeni semboller:* $G$'nin elemanları için adlar ve iki $a$ ve $c$ sabiti. *Cümleler:* $G$'nin elemanter diyagramı, $a \neq 1$, $\chi(a, c)$ ve her $j \in \mathbb{Z}$ için $c \neq a^j$. *Sonlu bir parça*, $c \neq a^j$ cümlelerini, bir $m \geq 1$ ile, yalnızca $\lvert j \rvert \leq m$ için içerir. *Onun bir modeli:* 1. madde gereğince $G$'nin mertebesi $2m + 2$ olan bir $g$ elemanı vardır. $a$'ya $g$ değerini, $c$'ye $g^{m + 1}$ değerini verin. $g$ ile değişmeli olan her şey onun kuvvetiyle de değişmelidir, dolayısıyla $\chi(a, c)$ doğrudur. $g^{m + 1} = g^j$ ise $2m + 2$, $m + 1 - j$'yi böler. $\lvert j \rvert \leq m$ için bu imkânsızdır, çünkü o zaman $1 \leq m + 1 - j \leq 2m + 1$'dir. Kompaktlık gereğince bütün cümlelerin birlikte bir modeli vardır ve bu, $G$'nin bir $G'$ elemanter genişlemesidir (@prop:mstr-diagram).
3. $\langle a \rangle$, $a$'nın kuvvetlerinin kümesi olsun. $x \in \langle a \rangle$ için $t(x) = ax$ ve öbür bütün $x \in G'$ için $t(x) = x$ olsun. Bu, $G'$'nün bir permütasyonudur. $x \mapsto ax$ dönüşümüyle değişmelidir: iki bileşke de $x \in \langle a \rangle$'yı $a^2 x$'e, öbür bütün $x$'leri $\langle a \rangle$ içinde olmayan $ax$'e gönderir. $x \mapsto cx$ ile değişmeli değildir. $1$'den başlayın. $c \notin \langle a \rangle$ olduğundan $t(c \cdot 1) = c$'dir. Ama $c \cdot t(1) = ca \neq c$'dir. Özdeşleştirme grupların bir gömmesidir, çünkü $g(hx) = (gh)x$ ve $g \cdot 1 = g$'dir.
4. 2. maddeden $G'$, $a$, $c$'yi ve 3. maddeden $H$, $t$'yi alın. $H$'nin, $\operatorname{Th}(G)$'nin bir $K$ modelinin alt yapısı olduğunu gösteririz. @thm:cpct-universal-part gereğince $G$ içinde doğru olan her evrensel cümlenin $H$ içinde doğru olması yeter. $\theta$ niceleyicisiz olmak üzere $\forall x \, \theta(x)$'in $H$ içinde yanlış olduğunu varsayalım. O zaman $H$ içindeki bir sıralı $\neg \theta$'yı sağlar. 1. madde gereğince $G$ içindeki bir sıralı onu sağlar ve cümle $G$ içinde yanlıştır.

   Şimdi $G' \subseteq H \subseteq K$'dir ve $G'$ ile $K$, $\operatorname{Th}(G)$'nin modelleridir. $\chi(a, c)$ formülü $G'$'nde doğrudur. $K$ içinde yanlıştır, çünkü $t \in K$, $a$ ile değişmelidir ve $c$ ile değişmeli değildir. Demek ki $G'$, $K$'nin elemanter bir alt yapısı değildir ve $\operatorname{Th}(G)$ model tam değildir.
:::

::: solution exr:qelm-three-coins
`Eliminate(Combination(Var("c"), 6, 10, 15))`, tek değişkeni $c$ olan bir formül verir. `Sub` ile $c = 0, 1, 2, \dots$ sayılarını koyun. Formül $1, 2, 3, 4, 5, 7, 8, 9, 11, 13, 14, 17, 19, 23, 29$ için yanlış, $58$'e kadar öbür bütün $c$'ler için doğrudur. Sonra `Decide`, $\theta$ bu formül olmak üzere, $\forall c \, (c \leq 29 \vee \theta(c))$ cümlesinin doğru olduğunu söyler. Demek ki daha büyük bütün sayıların bir çözümü vardır ve liste tamdır. `TestCombinations` testi bu adımları yapar.

Elle: $c = 29$ için $z$ bir tek sayı olmalıdır, çünkü $6x + 10y$ çift sayıdır. Demek ki $z = 1$'dir ve $6x + 10y = 14$'ün çözümü yoktur: $y = 0$ ve $y = 1$ geriye $14$ ve $4$ bırakır ve bunlar $6$'nın katları değildir. Öte yandan $30 = 5 \cdot 6$, $31 = 6 + 10 + 15$, $32 = 2 \cdot 6 + 2 \cdot 10$, $33 = 3 \cdot 6 + 15$, $34 = 4 \cdot 6 + 10$ ve $35 = 2 \cdot 10 + 15$'tir. Altılar ekleyerek $30$'dan başlayarak bütün sayılar elde edilir.
:::

::: solution exr:qelm-lean
Birinci durumda denklem tek adayı verir. İkinci durumda sonsuz bir tipin her sonlu kümenin dışında bir elemanı vardır.

```lean
import Mathlib.Data.Set.Finite.Basic

theorem exists_eq_and {X : Type*} (a : X) (s : Finset X) :
    (∃ x, x = a ∧ ∀ b ∈ s, x ≠ b) ↔ a ∉ s := by
  constructor
  · rintro ⟨x, rfl, h⟩ hx
    exact h x hx rfl
  · exact fun ha => ⟨a, rfl, fun b hb hab => ha (hab ▸ hb)⟩

theorem exists_forall_ne {X : Type*} [Infinite X] (s : Finset X) :
    ∃ x, ∀ b ∈ s, x ≠ b := by
  obtain ⟨x, hx⟩ := Infinite.exists_notMem_finset s
  exact ⟨x, fun b hb hxb => hx (hxb ▸ hb)⟩
```
:::
