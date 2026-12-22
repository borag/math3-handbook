---
title: Çözümler
source: content/F6-category-theory/03-equivalences/solutions.md
source_hash: "4fa247e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eqv-opening
1. $2$'den $3$'e bir morfizma, $K$ içinde $6$ elemanı olan bir $3 \times 2$ matristir, dolayısıyla $q^6$ tane vardır. Bir $K^2 \to K^3$ doğrusal dönüşümü, iki standart vektörün görüntüleriyle belirlenir. Bunların her biri $q^3$ vektörden biridir, dolayısıyla bu da $q^6$ eder. Bu, @prop:fnt-mat-vect ile verilen birebir örten fonksiyondur.
2. Örneğin $\mathbb{R}^3$, derecesi $3$'ten küçük polinomlar ve $3$ elemanlı bir kümeden $\mathbb{R}$'ye giden fonksiyonlar.
3. $3$ ve $-3$ nesneleri.
:::

::: answer chk:eqv-isomorphism
1. Evet: birim funktör kendi tersidir. Evet: $G$, $F$'nin tersi ve $G'$, $F'$'nün tersi ise $G \circ G'$, $F' \circ F$'nin tersidir.
2. Evet. $x \mapsto 1 - x$ dönüşümü birebir örtendir ve ancak ve ancak $Q$ içinde $1 - x \le 1 - y$ ise $P$ içinde $x \le y$ olur. Dolayısıyla bir sıra izomorfizmasıdır.
3. Nesneler üzerinde birebir örten değildir. Hiçbir değişmeli grup $S_3$'e eşit değildir, dolayısıyla $S_3$ görüntüde yer almaz ve @prop:eqv-iso-bijective sağlanmaz.
:::

::: answer chk:eqv-equivalence
1. Sınıflar $\{0\}$ ve her $n \ge 1$ için $\{n, -n\}$'dir. Dolayısıyla $P/{\sim}$, $(\mathbb{N}, \le)$'nin bir kopyası olan $0 < 1 < 2 < \dots$ zinciridir. $5$'in sınıfında $G$, $5$ ya da $-5$'tir.
2. Türev $1$'i $0$'a ve $t$'yi $1$'e gönderir. Bu yüzden $G(T)$'nin sütunları $(0, 0)$ ve $(1, 0)$'dır ve $G(T)$, satırları $(0, 1)$ ve $(0, 0)$ olan matristir.
3. $(F, G, \eta, \varepsilon)$, $\mathcal{C}$'den bir $\mathcal{D}$ grupoidine giden bir denklik ve $f \colon X \to X'$, $\mathcal{C}$'nin bir morfizması olsun. O zaman $F(f)$ bir izomorfizmadır, dolayısıyla @prop:fnt-preserves-iso gereğince $G(F(f))$ de öyledir. Doğallıktan $f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$ elde edilir, bu da izomorfizmaların bir bileşkesidir.
:::

::: answer chk:eqv-criterion
1. Hayır: gruplar boş olmadığından boş küme, bir grubun altta yatan kümesine izomorf değildir. Gruplar için de hayır. Boş küme üzerindeki serbest grup aşikârdır, boş olmayan bir küme üzerindeki serbest grup ise her üreteci $1$'e göndererek $\mathbb{Z}$ üzerine örten bir dönüşüm verir, dolayısıyla sonsuzdur. Yani $\mathbb{Z}/2$ bir serbest gruba izomorf değildir. Bu iki funktörün hiçbiri her nesneye izomorfizma farkıyla ulaşmaz, dolayısıyla hiçbiri bir denklik değildir.
2. Hayır. İçerme funktörü tam sadıktır, ama $\mathbb{Z}$ sonlu bir gruba izomorf değildir, dolayısıyla her değişmeli grubun alt kategorinin bir nesnesine izomorf olduğu doğru değildir.
3. $\mathcal{D}'$'nün hom-kümeleri $\mathcal{D}$'ninkilerdir, dolayısıyla $F$, $\mathcal{D}'$'ye giden bir funktör olarak hâlâ tam sadıktır. $\mathcal{D}'$'nün her nesnesi, $\mathcal{D}'$'nün tanımı gereğince bir $F(X)$'e izomorftur ve alt kategori tam olduğundan bu izomorfizma $\mathcal{D}'$ içindedir. Şimdi @thm:eqv-criterion uygulanır.
:::

::: answer chk:eqv-skeleton
1. Mertebesi en çok $4$ olan gruplar, izomorfizma farkıyla, aşikâr grup, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Bir iskelet, bu $5$ grup üzerindeki tam alt kategoridir.
2. Evet. Tek nesnesi vardır, dolayısıyla nesnelerinden herhangi ikisi eşittir.
3. $a$ ve $b$ nesneleri izomorftur, çünkü $a \to b$ ve $b \to a$ morfizmalarının bileşkeleri, $a \to a$ ve $b \to b$ için tek morfizma olan birimlerdir. Bu yüzden tek $a$ nesnesi üzerindeki tam alt kategori bir iskelettir. Bu, $\mathsf{1}$ kategorisidir.
:::

::: answer chk:eqv-duality
1. Birebir bir doğrusal dönüşümün duali örtendir ve sıfır uzayının duali sıfır uzayıdır. @prop:eqv-preserves diliyle, bir dual denklik monomorfizmalar ile epimorfizmaların yerini değiştirir.
2. $\mathcal{P}(\{1, 2\}) \to \mathcal{P}(\{1, 2, 3\})$ homomorfizmaları, $\{1, 2, 3\} \to \{1, 2\}$ dönüşümlerinin ters görüntüleridir, dolayısıyla $2^3 = 8$ tanedir. Öbür yönde $3^2 = 9$ tane vardır.
3. $2$ elemanlı Boole cebiri, tek elemanlı bir kümenin $\mathcal{P}$'sidir. $0 = 1$ olan $1$ elemanlı cebir $\mathcal{P}(\varnothing)$'dir.
:::

::: answer chk:eqv-invariance
1. Evet: boş dönüşüm, $\varnothing$'den bir kümeye giden tek dönüşümdür. İskelette bu, $0$ nesnesidir, yani $\{0, \dots, -1\}$ boş kümesidir. $\mathsf{FinBool}$ içinde bu, tek elemanlı cebir olan $\mathcal{P}(\varnothing)$'dir. Bir dual denklik okları tersine çevirir, dolayısıyla bu cebir son nesnedir: her Boole cebirinin ona giden tek bir homomorfizması vardır.
2. Evet. İskeletinin her doğal sayı için tek bir nesnesi vardır ve her hom-kümesi bir kümedir, dolayısıyla iskelet küçüktür. @thm:eqv-skeleton gereğince $\mathsf{FinSet}$ ona denktir.
3. Nesne sayısı ya da iskeletsel olmak. $\mathsf{1}$ kategorisi ile iki nesnesi olan ve herhangi ikisi arasında tek bir morfizma bulunan kategori denktir ve ikisinde de farklıdırlar.
:::

## Alıştırmalar

::: solution exr:eqv-exponent-two
$\mathbb{F}_2$ üzerinde bir vektör uzayı için $0 \cdot a = 0$ ve $1 \cdot a = a$ gerekir, dolayısıyla skaler çarpma grup tarafından belirlenir. Bu çarpma aksiyomları sağlar: kontrol edilecek tek aksiyom $(1 + 1) a = a + a = 0 = 0 \cdot a$'dır ve $a + a = 0$ olduğundan sağlanır. Yani bu gruplardan $\mathbb{F}_2$ üzerindeki uzaylara geçiş, nesneler üzerinde birebir örtendir ve unutkan dönüşüm tersidir. Bir $f$ homomorfizması $f(0 \cdot a) = 0$ ve $f(1 \cdot a) = f(a)$ sağlar, dolayısıyla doğrusaldır. Bir doğrusal dönüşüm de bir homomorfizmadır. Hom-kümeleri eşittir ve @prop:eqv-iso-bijective izomorfizmayı verir.
:::

::: solution exr:eqv-two-one
Bir $\mathsf{1} \to \mathsf{2}$ funktörü bir nesneye, $0$ ya da $1$'e gider. Öbür nesne ona izomorf değildir, çünkü $\mathsf{2}$'nin $1 \to 0$ morfizması yoktur. Dolayısıyla funktör @thm:eqv-criterion teoreminin ikinci koşulunu sağlamaz. Bir $\mathsf{2} \to \mathsf{1}$ funktörü boş $\mathsf{2}(1, 0)$ hom-kümesini, tek elemanlı olan $\mathsf{1}$'in hom-kümesine gönderir. Dolayısıyla tam değildir. @thm:eqv-criterion gereğince bu funktörlerin hiçbiri bir denklik değildir. Başka bir ispat: iki kategori de iskeletseldir, dolayısıyla bir denklik @exr:eqv-skeletons-iso gereğince bir izomorfizma olurdu ve nesne sayıları farklıdır.
:::

::: solution exr:eqv-preorder-skeleton
Her $a$, $a$'yı böler ve $a$, $b$'yi, $b$ de $c$'yi bölerse $a$, $c$'yi böler. Dolayısıyla bölünebilme bir ön sıralamadır. İki tam sayı ancak ve ancak $b = \pm a$ ise birbirini böler, dolayısıyla sınıflar $\{0\}$ ve her $n \ge 1$ için $\{n, -n\}$'dir. $0, 1, 2, \dots$ üzerindeki tam alt kategori bir iskelettir: bölünebilmeyle sıralanmış doğal sayılar. Her tam sayı $0$'ı böler, dolayısıyla $0$ en büyük elemandır ve $1$ en küçüktür.
:::

::: solution exr:eqv-initial
$\mathrm{Mat}_K$ içinde $0$ nesnesinin tek bir $0 \to m$ morfizması (boş $m \times 0$ matrisi) ve tek bir $m \to 0$ morfizması (boş $0 \times m$ matrisi) vardır. Dolayısıyla $0$ hem başlangıç nesnesi hem son nesnedir ve $\mathrm{Mat}_K$ iskeletsel olduğundan böyle tek nesnedir. $\mathsf{FinVect}_K$ içinde sıfır uzayları başlangıç ve son nesnelerdir: bir sıfır uzayından çıkan doğrusal dönüşüm $0$'ı $0$'a gönderir ve bir sıfır uzayına giden tek dönüşüm sıfır dönüşümdür. $V \ne 0$ uzayı bunlardan hiçbiri değildir, çünkü en az iki $V \to V$ ve en az iki $K \to V$ dönüşümü vardır. $M$ funktörü $0$'ı bir sıfır uzayı olan $K^0$'a gönderir.
:::

::: solution exr:eqv-group-categories
Bir $\varphi \colon G \to H$ izomorfizması, kategorilerin izomorfizması olan bir $\mathsf{B}G \to \mathsf{B}H$ funktörünü verir, dolayısıyla kategoriler denktir. Tersine, iki kategorinin de tek nesnesi vardır, dolayısıyla iskeletseldirler ve aralarındaki bir denklik @exr:eqv-skeletons-iso gereğince kategorilerin izomorfizmasıdır. Bir $\mathsf{B}G \to \mathsf{B}H$ izomorfizması, çarpımları ve birimi koruyan bir $G \to H$ birebir örten dönüşümüdür, yani bir grup izomorfizmasıdır.
:::

::: solution exr:eqv-opposite-equivalence
1. $(F, G, \eta, \varepsilon)$ bir denklik olsun. $F^{\mathrm{op}}$ ve $G^{\mathrm{op}}$ funktörleri nesneler ve morfizmalar üzerinde $F$ ve $G$ ile aynı şeyi yapar. $\mathcal{C}$'nin $\eta_X^{-1} \colon G(F(X)) \to X$ bileşenleri, $\mathcal{C}^{\mathrm{op}}$'un $X \to G(F(X))$ morfizmalarıdır ve doğallık kareleri, $\eta$'nın karelerinin tersten okunuşudur. Böylece $\eta^{-1}$, $1 \Rightarrow G^{\mathrm{op}} \circ F^{\mathrm{op}}$ doğal izomorfizmasını verir ve aynı biçimde $\varepsilon^{-1}$ öbürünü verir.
2. $n \mapsto -n$ dönüşümü birebir örtendir ve ancak ve ancak $-n \le -m$ ise $m \le n$ olur, dolayısıyla $(\mathbb{Z}, \le) \to (\mathbb{Z}, \le)^{\mathrm{op}}$ bir izomorfizmadır.
3. $(\mathbb{N}, \le)$ içinde, her $n$ için $0 \le n$ olduğundan $0$ nesnesi başlangıç nesnesidir. Karşıt kısmi sıralı kümede bir başlangıç nesnesi, $\mathbb{N}$'nin en büyük elemanı olurdu ve böyle bir eleman yoktur. @prop:eqv-preserves gereğince bir denklik başlangıç nesnelerini korur, dolayısıyla iki kısmi sıralı küme denk değildir.
:::

::: solution exr:eqv-polynomials
1. $P_n$ uzayının $1, t, \dots, t^{n-1}$ tabanı vardır, dolayısıyla boyutu $n$'dir. Böylece $P_n$ uzaylarının hiçbir ikisi izomorf değildir ve $n$ boyutlu her sonlu boyutlu uzay $P_n$'ye izomorftur. Tam alt kategori bir iskelettir.
2. $n$'yi $P_n$'ye ve bir $m \times n$ matrisi $A$'yı, seçilen tabanlarda matrisi $A$ olan $P_n \to P_m$ doğrusal dönüşümüne gönderin. Bir bileşkenin matrisi çarpım olduğundan bu bir funktördür. Nesneler üzerinde birebir örten ve tam sadıktır, dolayısıyla @prop:eqv-iso-bijective gereğince kategorilerin izomorfizmasıdır ve böylece bir denkliktir.
3. Türev $1, t, t^2$'yi $0, 1, 2t$'ye gönderir. Matrisinin sütunları $(0, 0, 0)$, $(1, 0, 0)$ ve $(0, 2, 0)$'dır, dolayısıyla satırları $(0, 1, 0)$, $(0, 0, 2)$ ve $(0, 0, 0)$'dır.
:::

::: solution exr:eqv-bijections-skeleton
$\mathcal{B}$'nin, $n \ge 0$ için $[n] = \{1, \dots, n\}$ kümeleri üzerindeki tam alt kategorisi bir iskelettir, çünkü iki sonlu küme $\mathcal{B}$ içinde ancak ve ancak aynı sayıda elemanı varsa izomorftur. $m \ne n$ için $[m] \to [n]$ birebir örten dönüşümü yoktur ve $[n] \to [n]$ birebir örten dönüşümleri $S_n$'yi oluşturur. Dolayısıyla bu iskelet, $[n]$ için $n$ nesnesi olan $\mathcal{S}$'dir ve @thm:eqv-skeleton, $\mathcal{B} \simeq \mathcal{S}$ verir. @ex:eqv-bijections, $n$ elemanlı kümeler kısmıdır: orada $\mathcal{B}_n \simeq \mathsf{B}S_n$.
:::

::: solution exr:eqv-pointed
1. $X$'in birimi her yerde tanımlıdır. Bileşkesi alınabilen $g$, $h$ ve $k$ için $k \circ (h \circ g)$ ve $(k \circ h) \circ g$ ikisi de ancak ve ancak $g(x)$, $h(g(x))$ ve $k(h(g(x)))$'in hepsi tanımlı ise $x$'te tanımlıdır ve o zaman eşittirler. Dolayısıyla $\mathsf{Par}$ bir kategoridir.
2. Kısıtlamayı $P(f)$ ile gösterin. $f(x) \ne y_0$ ve $f'(f(x)) \ne z_0$ ise $P(f')(P(f)(x)) = f'(f(x))$ olur. $f(x) = y_0$ ise $f'(f(x)) = z_0$ olur, dolayısıyla $P(f' \circ f)$ ve $P(f') \circ P(f)$ ikisi de $x$'te tanımsızdır. $f(x) \ne y_0$ ve $f'(f(x)) = z_0$ ise ikisi de tanımsızdır. Birim, birime gider. Dolayısıyla $P$ bir funktördür.
3. Sadık: $P(f)$'in tanımsız olduğu yerde $f(x) = y_0$ olduğundan $f$, $P(f)$ ile belirlenir. Tam: bir $g \colon X \setminus \{x_0\} \rightharpoonup Y \setminus \{y_0\}$ kısmi fonksiyonu, $g$'nin tanımlı olduğu yerde $g$, başka yerde $y_0$ olan $f$ dönüşümü için $P(f)$'dir. Her nesneye ulaşılır: $Z \notin Z$ olduğundan bir $Z$ kümesi, $Z$ noktasıyla $Z \cup \{Z\}$ noktalı kümesinin $P$'sidir. Dolayısıyla $P$ bir denkliktir. Kategorilerin izomorfizması değildir: $(\{0, 1\}, 0)$ ve $(\{1, 2\}, 2)$ noktalı kümeleri farklıdır ve ikisi de $\{1\}$'e gider.
:::

::: solution exr:eqv-character-compute
1. $A$'nın bir $\chi$ karakteri, $2\chi(1, 0) = 0$ sağlayan $\chi(1, 0)$ ve $4\chi(0, 1) = 0$ sağlayan $\chi(0, 1)$ ile belirlenir. Dolayısıyla $\mathbb{Z}$ modülünde $\chi(1, 0) \in \{0, \tfrac12\}$ ve $\chi(0, 1) \in \{0, \tfrac14, \tfrac12, \tfrac34\}$ olur ve böyle her ikili bir karakter verir. $8$ karakter vardır: $k \in \{0, 1\}$ ve $l \in \{0, 1, 2, 3\}$ için $\mathbb{Z}$ modülünde $\chi(1, 0) = k/2$ ve $\chi(0, 1) = l/4$. $\chi \mapsto (k \bmod 2, l \bmod 4)$ dönüşümü toplamsal ve birebir örtendir, dolayısıyla bir $\widehat{A} \to \mathbb{Z}/2 \times \mathbb{Z}/4$ izomorfizmasıdır.
2. $\mathbb{Z}/4$'ün $\chi(1) = \tfrac{k}{4}$ olan bir $\chi$ karakteri, $(\chi \circ i)(1) = \chi(2) = \tfrac{k}{2}$ olan $\chi \circ i$'ye gider. Dolayısıyla $\widehat{i}$, $\chi(1) = \tfrac14$ olan karakteri, $\mathbb{Z}/2$'nin $1$'deki değeri $\tfrac12$ olan karakterine gönderir ve $\widehat{i}$ örtendir. $i$ dönüşümü birebirdir, çünkü $\mathbb{Z}/4$ içinde $2x = 0$ eşitliği yalnızca $\mathbb{Z}/2$ içindeki $x = 0$ için sağlanır.
:::

::: solution exr:eqv-skeletons-iso
1. Bu, @thm:eqv-skeleton ispatının son paragrafıdır. $F \colon \mathcal{S} \to \mathcal{S}'$, iskeletsel kategoriler arasında bir denklik olsun. $\mathcal{S}'$'nün her nesnesi bir $F(X)$'e izomorftur, dolayısıyla ona eşittir. $F(X) = F(X')$ ise @lem:eqv-reflect gereğince $X \cong X'$ olur, dolayısıyla $X = X'$. Yani $F$ nesneler üzerinde birebir örtendir ve tam sadıktır ve @prop:eqv-iso-bijective uygulanır.
2. @thm:eqv-skeleton gereğince $\mathcal{S} \simeq \mathcal{C}$ ve $\mathcal{T} \simeq \mathcal{D}$. $\mathcal{C} \simeq \mathcal{D}$ ise @prop:eqv-inverse ve @prop:eqv-compose gereğince $\mathcal{S} \simeq \mathcal{T}$ olur ve madde 1 bunu bir izomorfizma yapar. Tersine, bir $\mathcal{S} \cong \mathcal{T}$ izomorfizması bir denkliktir ve bileşke $\mathcal{C} \simeq \mathcal{S} \simeq \mathcal{T} \simeq \mathcal{D}$ verir.
:::

::: solution exr:eqv-unique-inverse
$\mathcal{D}$ içindeki $Y$ için şu dönüşümü tanımlayalım:
$$ \theta_Y = \eta^{-1}_{G'(Y)} \circ G(\varepsilon'_Y)^{-1} \colon G(Y) \to G(F(G'(Y))) \to G'(Y) . $$
Her çarpan bir izomorfizmadır, ikincisi @prop:fnt-preserves-iso gereğince. $g \colon Y \to Y'$ için $\varepsilon'$'nün doğallığı $G(\varepsilon'_{Y'})^{-1} \circ G(g) = G(F(G'(g))) \circ G(\varepsilon'_Y)^{-1}$ verir ve $\eta$'nın $G'(g)$ üzerindeki doğallığı $\eta^{-1}_{G'(Y')} \circ G(F(G'(g))) = G'(g) \circ \eta^{-1}_{G'(Y)}$ verir. Birlikte bunlar $\theta_{Y'} \circ G(g) = G'(g) \circ \theta_Y$ verir. Dolayısıyla $\theta \colon G \Rightarrow G'$ bir doğal izomorfizmadır. @thm:eqv-criterion ispatındaki $G$ funktörleri $F$'nin ters denklikleridir, dolayısıyla herhangi ikisi doğal olarak izomorftur.
:::

::: solution exr:eqv-boolean-atoms
1. Her $x_i \in \{0, 1\}$ olmak üzere $b = 2^{x_1} 3^{x_2} 5^{x_3}$ yazın ve $b$'yi, $p \mid b$ olan $p$ asallarının kümesine gönderin. Bu, $B$'den $\mathcal{P}(\{2, 3, 5\})$'e birebir örten bir dönüşümdür. $\gcd$'yi $\cap$'ya, $\operatorname{lcm}$'yi $\cup$'ya, $30/b$'yi tümleyene, $1$'i $\varnothing$'ye ve $30$'u $\{2, 3, 5\}$'e gönderir. Dolayısıyla $\mathcal{P}(\{2, 3, 5\})$ aksiyomları sağladığı için $B$ de sağlar. Atomlar $2$, $3$ ve $5$'tir ve $X = \{2, 3, 5\}$.
2. @thm:eqv-boolean gereğince sonlu bir $B$ Boole cebiri, atomlarının kümesi $A$ olmak üzere, $2^{|A|}$ elemanı olan $\mathcal{P}(A)$'ya izomorftur. $12$'nin bölenleri $6$ elemandır ve $6$ ikinin kuvveti değildir.
3. $6$'nın bölenlerinin atomları $2$ ve $3$'tür, $30$'un bölenlerinin atomları ise $2$, $3$ ve $5$'tir. $h$ homomorfizması $2$ atomunu, altında $2$ atomu bulunan $2$'ye ve $3$ atomunu, altında $3$ ve $5$ atomları bulunan $15$'e gönderir. Dolayısıyla $f(2) = 2$ ve $f(3) = f(5) = 3$ olan $f \colon \{2, 3, 5\} \to \{2, 3\}$ dönüşümü için $h = f^{-1}$.
:::

::: solution exr:eqv-groupoid-connected
1. Seçilen $X_c$ nesneleri üzerindeki tam alt kategori $\mathcal{S}$, $\mathcal{G}$'nin bir iskeletidir. Seçilen iki farklı nesne izomorf değildir ve bir grupoitte her morfizma bir izomorfizmadır, dolayısıyla aralarında morfizma yoktur. $X_c \to X_c$ morfizmaları $G_c$'nin elemanlarıdır. Yani $\mathcal{S}$, alıştırmadaki kategoridir ve @thm:eqv-skeleton, $\mathcal{G} \simeq \mathcal{S}$ verir.
2. @exr:eqv-skeletons-iso gereğince iki grupoit ancak ve ancak bu iskeletler izomorf ise denktir. İskeletlerin bir izomorfizması, @exr:eqv-group-categories alıştırmasındaki gibi, her $c$ için bir $G_c \to G'_{c'}$ izomorfizmasıyla birlikte sınıfların bir $c \mapsto c'$ birebir örten dönüşümüdür.
:::

::: solution exr:eqv-stone
1. $x + x = (x + x)^2 = x + x + x + x$, dolayısıyla $x + x = 0$. Sonra $x + y = (x + y)^2 = x + xy + yx + y$, dolayısıyla $xy + yx = 0$ ve $xy = -yx = yx$.
2. $\wedge$ işlemi birleşmeli ve değişmelidir, hesapla $\vee$ da öyledir. Dağılma: $x^2 = x$ kullanarak $x(y + z + yz) = xy + xz + xyz = xy + xz + (xy)(xz)$. Aynı biçimde $\vee$, $\wedge$ üzerine dağılır. Ayrıca $x \vee 0 = x$, $x \wedge 1 = x$, $x \wedge x' = x + x^2 = 0$ ve $x \vee x' = x + 1 + x + x + x^2 = 1$.
3. Toplam, bir kuvvet kümesinde simetrik farktır, dolayısıyla halka yasaları her $\mathcal{P}(X)$ içinde geçerlidir ve @thm:eqv-boolean gereğince her sonlu Boole cebirinde de geçerlidir. Sonsuz bir cebir için her yasa, sonlu sayıda eleman içerir ve bunlar sonlu bir Boole cebiri üretir: elemanları, üreteçlerin ve tümleyenlerinin kesişimlerinin birleşimleridir. Yasa orada geçerlidir. Ayrıca $x^2 = x \wedge x = x$ ve $1$ çarpımın birimidir.
4. Bir halkadan başlayınca, $x(1 + x) = 0$ olduğundan $(x \wedge y') \vee (x' \wedge y)$, $x(1 + y) + (1 + x)y + x(1 + y)(1 + x)y = x + y$ olur. Bir cebirden başlayınca, yeni toplamla hesaplanan $x + y + xy$, bir kuvvet kümesinde görüldüğü gibi $x \vee y$'dir. Dolayısıyla geçişler birbirinin tersidir. $\wedge$, $\vee$, tümleyeni, $0$'ı ve $1$'i koruyan bir dönüşüm, bunlardan kurulan halka işlemlerini korur ve karşıtı da aynı biçimde geçerlidir. Yani iki kategorinin, bu birebir örten fonksiyon farkıyla, nesneleri ve morfizmaları aynıdır ve @prop:eqv-iso-bijective gereğince izomorftur. $\mathcal{P}(X)$ içinde toplam, $(S \setminus T) \cup (T \setminus S)$ simetrik farkıdır.
:::

::: solution exr:eqv-morita
1. $u \in M^n$ sütunu ve $a \in S$ için $(a u)_i = \sum_j a_{ij} u_j$. Modül yasaları, $M$'nin yasalarından ve matris çarpımının kurallarından çıkar. Bir $\varphi \colon M \to M'$ doğrusal dönüşümü her elemana ayrı ayrı etki eder ve bu çarpımla değişmelidir. Dolayısıyla $M \mapsto M^n$ bir funktördür.
2. $r e_{11}$ matrisleri $r e_{11} \cdot s e_{11} = rs\,e_{11}$ biçiminde çarpılır, dolayısıyla $r \mapsto r e_{11}$, hedefin birimi $e_{11}$'i koruyan bir $R \to e_{11} S e_{11}$ halka homomorfizmasıdır. Bu halka $e_{11} N$ üzerine etki eder. Bir $\psi \colon N \to N'$ doğrusal dönüşümü $e_{11} N$'i $e_{11} N'$ içine gönderir ve bu funktörü verir.
3. $u \in M^n$ sütunu için $e_{11} u = (u_1, 0, \dots, 0)$, dolayısıyla ilk eleman aracılığıyla $e_{11}(M^n) \cong M$ olur. $N$ için, $e_{11} e_{1j} = e_{1j}$ olduğundan $u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$ dönüşümü $(e_{11} N)^n$ içine düşer. Tersi $(v_1, \dots, v_n) \mapsto \sum_j e_{j1} v_j$'dir: gerçekten $e_{1k} \sum_j e_{j1} v_j = e_{11} v_k = v_k$ ve $\sum_j e_{j1} e_{1j} u = \sum_j e_{jj} u = u$. $e_{1i} a = \sum_j a_{ij} e_{1j}$ olduğundan $S$ üzerinde doğrusaldır. İki dönüşüm de, her doğrusal dönüşümün değişmeli olduğu sabit matrislerin etkisinden kurulduğu için doğaldır. Dolayısıyla iki funktör, birbirinin ters denklikleridir.
4. $M_2(K)$ halkası değişmeli değildir: $e_{12} e_{21} = e_{11}$ ve $e_{21} e_{12} = e_{22}$. Dolayısıyla $K$ cismine izomorf değildir.
:::

::: solution exr:eqv-finset-count
1. $m$ elemanlı bir kümeden $n$ elemanlı bir kümeye $n^m$ dönüşüm vardır, $0^0 = 1$ olmak üzere. $0 \le m, n \le 4$ üzerindeki toplam, hedef $n = 0, 1, 2, 3, 4$ için $1 + 5 + 31 + 121 + 341 = 499$'dur.
2. İzomorfizmalar, bir kümeden kendine birebir örten dönüşümlerdir: $0! + 1! + 2! + 3! + 4! = 1 + 1 + 2 + 6 + 24 = 34$.
3. `Classes` $5$ sınıf bulur, her nesne için bir tane, ve `Skeleton` her nesneyi ve her morfizmayı korur. İki farklı $\{0, \dots, n - 1\}$ kümesinin büyüklükleri farklıdır ve izomorf değildir, dolayısıyla `FinSets(4)` iskeletseldir ve kendi iskeletidir.
:::

::: solution exr:eqv-lean-faithful
`F ⋙ G` altında aynı görüntüye sahip iki morfizma, `G` sadık olduğundan `F` altında da aynı görüntüye sahiptir ve `F` sadık olduğundan eşittirler:

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := fun h => F.map_injective (G.map_injective h)
```
:::
