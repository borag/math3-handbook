---
title: Fonksiyonlardan kulplara ve geriye
source: content/G9-differential-topology/07-handle-decompositions/03-hndl-morse.md
source_hash: "f65fd4a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:mrse-cell iki alt düzey kümesini homotopi farkıyla karşılaştırır. @lem:hndl-recognition ile aynı resim bir difeomorfizma verir.

## Bir kritik nokta bir kulptur

::: theorem thm:hndl-morse (Kritik bir düzeyi geçmek) {lean="none: Mathlib has no Morse functions"}
$f$, bir $n$-manifold $X$ üzerinde $\xi$ gradyan benzeri alanıyla verilen bir Morse fonksiyonu olsun ve $a < c < b$ olsun. $f^{-1}([a, b])$ kompakt olsun ve $f^{-1}(a)$, $\partial X$ ile kesişmesin. $f^{-1}([a, b])$ kümesi, $\partial X$'in üzerinde $f = b$ ve yakınında $f \leq b$ olan bileşenlerini içerebilir ve $\partial X$'in başka hiçbir bileşeniyle kesişmez. $f^{-1}([a, b])$ içindeki $p_1, \dots, p_k$ kritik noktalarının hepsi $c$ düzeyinde bulunsun. $p_i$'nin indeksi $\lambda_i$ olsun.

1. $X_b$, $X_a$'ya indeksleri $\lambda_1, \dots, \lambda_k$ olan $k$ kulp eklenmiş manifolda difeomorftur. Kulplar $f^{-1}(a)$'ya aynı anda, ayrık yapıştırma bölgeleriyle yapıştırılır. Difeomorfizma, $f^{-1}([a, b])$'nin verilen bir komşuluğunun dışında özdeşlik olacak şekilde seçilebilir.
2. $h_i$ kulbunun yapıştırma küresi, inen diskin sınırı $S_-(p_i)$'dir. Kuşak küresi, çıkan diskin sınırı $S_+(p_i)$'ye gider.
:::

::: proof
*Kulplar.* $p_i$ noktalarında $\xi = (-\mathbf{x}, \mathbf{y})$ olan ayrık Morse haritaları alalım. Ayrıca $\varepsilon > 0$ sayısını, her harita $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 3\varepsilon$ yuvarını içerecek ve $a < c - \varepsilon$, $c + \varepsilon < b$ olacak şekilde alalım. $p_i$'nin haritasında şöyle tanımlayalım:
$$ h_i(x, y) = (\mathbf{x}, \mathbf{y}) = \Bigl( \sqrt{\varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr)} \; x , \ \sqrt{\varepsilon/2} \; y \Bigr) . $$ {#eq:hndl-morse-model}
$D^{\lambda_i} \times D^{n - \lambda_i}$ üzerinde $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$ olur, bu yüzden $h_i$ bu çarpımın bir komşuluğunun gömmesidir. $f$'nin değeri şudur:
$$ f(h_i(x, y)) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 = c - \varepsilon - \varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr) \bigl( |x|^2 - 1 \bigr) . $$ {#eq:hndl-morse-level}
Demek ki $f \leq c - \varepsilon$ eşitsizliği ancak ve ancak $|x| \geq 1$ ise sağlanır. Bu, $W = X_{c - \varepsilon}$ için @eq:hndl-inside koşuludur. Kulpta $f \leq c + \varepsilon/2$ olur, bu yüzden kulplar $Y = X_{c + \varepsilon}$ manifoldunun içinde bulunur. @fig:hndl-cross bu bölgeyi gösterir.

*Alan.* $K = \overline{Y \setminus Z}$ kümesi $f^{-1}([c - \varepsilon, c + \varepsilon])$ içinde bulunur, bu yüzden kompakttır. Kritik noktalar kulpların iç noktalarıdır, bu yüzden $K$'nin bir komşuluğunda $\xi f > 0$ olur. $\eta = \xi$ ve $g = f$ alırız. $f$ arttığı için $\xi$ alanı $W$'nin dışına ve $Y$'nin dışına doğru yönelir. Alan boyunca $|\mathbf{y}|^2$, $2|\mathbf{y}|^2 > 0$ hızıyla artar, bu yüzden alan kulpların dışına doğru yönelir. @lem:hndl-recognition gereğince $X_{c+\varepsilon}$, $X_{c-\varepsilon}$'a $h_1, \dots, h_k$ kulplarının eklenmiş hâlidir. $X$'in bir sınırı varsa bu sınır $K$ ile kesişmez, çünkü $a < c - \varepsilon$ ve $c + \varepsilon < b$ olur. Bu yüzden lemmayı $X \setminus \partial X$ içinde ya da biraz daha büyük bir manifoldda uygularız.

*Diğer düzeyler.* @thm:mrse-regular-interval gereğince $a$ ile $c - \varepsilon$ arasındaki ve $c + \varepsilon$ ile $b$ arasındaki parçalar, $\xi$'nin akış çizgileri boyunca çarpımlardır. Dolayısıyla $X_b \cong X_{c + \varepsilon}$ olur ve $X_{c-\varepsilon}$'dan $X_a$'ya, $f^{-1}(c - \varepsilon)$'u akış çizgileri boyunca $f^{-1}(a)$'ya taşıyan bir difeomorfizma vardır. Bunu @lem:hndl-side içindeki madde 3 için kullanırız.

*Madde 2.* $h_i$'nin özü $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$ kümesidir. @prop:mrse-discs için verilen ispat gereğince bu, $D_-(p_i)$'nin $c - \varepsilon$ düzeyinin üstünde kalan parçasıdır ve sınırından geçen akış çizgileri $S_-(p_i)$ üzerinde biter. $\{ \mathbf{x} = \mathbf{0}, |\mathbf{y}|^2 \leq \varepsilon/2 \}$ eş özü, $D_+(p_i)$'nin bir parçasıdır. @lem:hndl-recognition ile verilen difeomorfizma onun sınırını akış çizgileri boyunca taşır ve bunlar $S_+(p_i)$ üzerinde biter.
:::

::: figure fig:hndl-cross {fig=g9-hndl-cross width=0.9}
Bir kritik noktanın yakınında $c - \varepsilon$ ve $c + \varepsilon$ düzeyleri arasındaki bölge, @eq:hndl-morse-model ile verilen kulp ve $\xi$'nin akış çizgileriyle birlikte. Yatay eksen $\mathbf{x}$, düşey eksen $\mathbf{y}$'dir. Akış çizgileri alt parçadan ve kulptan çıkar ve bölgenin geri kalanını $c + \varepsilon$ düzeyine kadar doldurur.
:::

## Kulp ayrışımları

::: definition def:hndl-decomposition (Kulp ayrışımı) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir manifold olsun; burada $V$ ve $V'$ bileşenlerin birleşimleridir ve boş olabilir. $W$'nin $V$'ye göre bir **kulp ayrışımı** (handle decomposition) şu manifoldlardan oluşur:
$$ V \times [0, 1] \cong W_0 \subset W_1 \subset \dots \subset W_m \cong W . $$
Burada $W_j$, $W_{j-1}$'den *üst sınır* $\partial_+W_{j-1} = \partial W_{j-1} \setminus V$'ye bir kulp yapıştırılarak elde edilir ve difeomorfizmalar $V = V \times 0$ üzerinde özdeşliktir. $V = \emptyset$ için $W_0 = \emptyset$ olur ve $W$'nin bir kulp ayrışımından söz ederiz.
:::

::: corollary cor:hndl-existence (Kulp ayrışımları vardır) {lean="none: Mathlib has no Morse functions"}
$W$, yukarıdaki gibi $\partial W = V \sqcup V'$ olan kompakt bir manifold olsun. O hâlde $W$'nin $V$'ye göre bir kulp ayrışımı vardır. @cor:mrse-cobordism içindeki gibi her $f \colon W \to [0, 1]$ Morse fonksiyonu için, indeksi $\lambda$ olan her kritik noktaya karşılık bir $\lambda$-kulbu olan ve kulpları değerlerin sırasıyla gelen bir ayrışım vardır.
:::

::: proof
@cor:mrse-cobordism $f$'yi verir. $c_1 < \dots < c_m$ kritik değerler olsun ve $(0, 1)$ içinde $a_0 < c_1 < a_1 < \dots < c_m < a_m$ regüler düzeylerini seçelim. @thm:mrse-regular-interval gereğince, $V$ üzerinde özdeşlik olan dönüşümlerle $W_{a_0} \cong V \times [0, a_0]$ ve $W_{a_m} \cong W$ olur. @thm:hndl-morse gereğince $W_{a_j}$, $W_{a_{j-1}}$'in bir kulp eklenmiş hâlidir.
:::

Karşıtı da doğrudur.

::: proposition prop:hndl-function (Kulplardan bir fonksiyona) {lean="none: Mathlib has no Morse functions"}
$W$'nin $V$'ye göre, indeksleri $\lambda_1, \dots, \lambda_m$ olan $h_1, \dots, h_m$ kulplarıyla bir kulp ayrışımı olsun. O hâlde $f^{-1}(0) = V$ ve $f^{-1}(m + 1) = V'$ olan bir $f \colon W \to [0, m + 1]$ Morse fonksiyonu ve $f$ için gradyan benzeri bir $\xi$ alanı vardır ve bunlar şu özellikleri taşır. Kritik noktalar $p_1, \dots, p_m$'dir; $f(p_j) = j$ olur ve indeks $\lambda_j$'dir. $\{ f \leq j + \tfrac12 \}$ kümesi, bir difeomorfizma farkıyla $W_j$'dir. @thm:hndl-morse ile $p_j$'de elde edilen kulbun yapıştırma küresi ve çatılaması $h_j$'ninkilerdir.
:::

::: proof
*Bir yaka üzerinde bir kulp.* $N = \partial_+W_{j-1}$ olsun, $\varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to N$, $h = h_j$ kulbunun yapıştırma dönüşümü olsun ve $P = (N \times [-1, 0]) \cup_\varphi h$, $N \times 0$ boyunca yapıştırılmış olsun. $[-1, 0]$ içindeki koordinat için $s$ yazarız ve @lem:hndl-side içinde $\kappa(q, s') = (q, -s')$ yakasını kullanırız. Böylece yapıştırma bölgesinin yakınında $s$ ve $t$, @eq:hndl-brick-coordinates ile verilen koordinatlardır ve kulp üzerinde $s = 1 - |x|^2$ ve $t = |y|^2 - 1$ olur. $N$ üzerinde, $\beta(\varphi(u, y)) = |y|^2$ olan ve $C$'nin yakınında, $C$'nin öbür tarafında $\beta = 1 + t$ olan pürüzsüz bir $\beta \geq 0$ fonksiyonu seçelim. Şöyle tanımlayalım:
$$ F_0 = -|x|^2 + |y|^2 \ \text{ şurada: } h , \qquad F_0 = s - 1 + \beta \ \text{ şurada: } N \times [-1, 0] . $$ {#eq:hndl-glued-function}
$\varphi(S^{\lambda-1} \times D^{n-\lambda})$ yakınında her iki formül de $s + t$'dir. Demek ki $F_0$, $P$ üzerinde $C$ ayrıtının dışında pürüzsüzdür. Yalnız bir kritik noktası vardır, o da $h$'nin merkezidir, çünkü $N \times [-1, 0]$ üzerinde $\partial F_0/\partial s = 1$ olur. Bu nokta yozlaşmamıştır ve indeksi $\lambda$'dır.

*Bir alan.* $h$ üzerinde $\xi = (-x, y)$ olsun. O zaman $\xi s = 2(1 - s)$ ve $\xi t = 2(1 + t)$ olur. $N \times [-1, 0]$ üzerinde $\xi = 2(1 - s) \, \partial/\partial s + \zeta$ olsun. Burada $\zeta$, yapıştırma bölgesi üzerinde $y \, \partial/\partial y$ alanıdır; bu bölgenin dışında ise $2(1+t) \, \partial/\partial t$ alanının, $C$'nin yakınında $1$ olan ve desteği $C$'nin yakınında bulunan bir fonksiyonla çarpımıdır. O zaman $\zeta\beta \geq 0$ olur, bu yüzden $h$'nin merkezi dışında $\xi F_0 > 0$ olur. $\xi$ alanı $C$'nin dışında pürüzsüzdür. Üst sınırda $C$'nin dışında $P$'nin dışına doğru, $N \times \{-1\}$ boyunca ise $P$'nin içine doğru yönelir.

*Pürüzsüz sınır.* @lem:hndl-recognition için verilen ispatın Adım 2'sindeki gibi $P$, $P$'nin $C$ ile kesişmeyen ve üst sınırı $\xi$'ye transversal olan bir $P_\delta$ parçasına difeomorftur. Difeomorfizma, $P$'nin üst sınırından uzakta özdeşliktir. $P_\delta$ üzerinde hem $F_0$ hem $\xi$ pürüzsüzdür.

*Sabit sınır değerleri.* $-\varepsilon \leq r \leq 0$ olmak üzere $(q, r)$, $P_\delta$'nın üst sınırının yakınında, sınırda $r = 0$ ve $\xi = \partial/\partial r$ olacak şekilde koordinatlar olsun. $M > \varepsilon + \max |F_0|$ sayısını ve $\mu' \geq 0$ olan, $-\varepsilon$ yakınında $0$, $0$ yakınında $1$ olan pürüzsüz bir $\mu(r)$ fonksiyonunu seçelim. Orada $F_0$ yerine şunu koyalım:
$$ F = (1 - \mu) F_0 + \mu \cdot (M + r) , \qquad \xi F = (1 - \mu) \, \xi F_0 + \mu + \mu' \cdot (M + r - F_0) > 0 . $$ {#eq:hndl-level-top}
Sınırın yakınında $F = M + r$ olur. Aynı yolla alt sınırın yakınında $F = -M + r'$ olmasını sağlarız; burada $r' \geq 0$, alt sınırdan başlayarak $\xi$ boyunca geçen zamandır. Demek ki $F$, $P_\delta \cong P$ üzerinde bir kritik noktası olan bir Morse fonksiyonudur, $\xi$ onun için gradyan benzeridir ve $F$ her iki sınırda da sabittir. Kritik noktanın inen diski, öz ile $\varphi(u, 0)$'dan dümdüz aşağı inen doğruların birleşimidir, çünkü orada $\zeta = 0$ olur. Demek ki sınırı yapıştırma küresidir. @thm:hndl-morse ile verilen kulbun çatısı, $h$ için olduğu gibi, haritanın $\mathbf{y}$ koordinatlarıyla verilir.

*Bütün kulplar.* $W_{j-1}$'den bir yaka kesip alalım. O zaman $W_j$, $W_{j-1}$ ile $P$'nin bir $P_j$ kopyasının $\partial_+W_{j-1}$ boyunca yapıştırılmış hâlidir. $P_j$ üzerinde $F$'nin ardından $\mathbb{R}$'nin artan bir difeomorfizmasını uygulayalım; öyle ki değerler $j - \frac12$'den $j + \frac12$'ye gitsin, kritik değer $j$ olsun ve her iki ucun yakınında $F$, bir sabit artı $r$ olsun. $W_0 = V \times [0, 1]$ üzerinde, ikinci koordinatın $0$'dan $\frac12$'ye giden ve üst ucun yakınında aynı biçimde olan bir fonksiyonunu alalım ve sona, değerleri $m + \frac12$'den $m + 1$'e giden bir yaka ekleyelim. Yaka olarak $\xi$'nin sınırların yakınındaki akış çizgilerini kullanırız. O zaman fonksiyonlar ve alanlar birbirine uyar ve pürüzsüz bir fonksiyon ile pürüzsüz bir alan oluşturur.
:::

::: example ex:hndl-spheres (Küreler ve projektif uzaylar)
$S^n$ üzerindeki yükseklik fonksiyonunun, indeksleri $0$ ve $n$ olan iki kritik noktası vardır. Demek ki $S^n$, bir $n$-kulp eklenmiş bir 0-kulptur: sınırları boyunca yapıştırılmış iki yuvar. @ex:mrse-rpn içindeki $\mathbb{R}P^2$ üzerindeki fonksiyonun, $0, 1, 2$ indekslerinin her biri için bir kritik noktası vardır. 1-kulp, yarım dönüşlü şerit olmalıdır. Düz bir şerit eklenmiş bir diskin iki sınır çemberi vardır ve bir kapak her ikisini birden kapatmaz. Bu, Kısım 7.1'deki tabloyla uyuşur.

@ex:mrse-torus içindeki simit üzerindeki fonksiyonun indeksleri $0, 1, 1, 2$'dir. $\mathbb{C}P^n$ üzerinde indeksleri $0, 2, 4, \dots, 2n$ olan bir fonksiyon vardır (@ex:mrse-cpn). Demek ki $\mathbb{C}P^n$'nin bu ayrışımda indeksi tek sayı olan kulbu yoktur.
:::

@lem:hndl-core gereğince her kulp bir hücre yapıştırır. Demek ki $W$, homotopi farkıyla, her $\lambda$-kulp için bir $\lambda$-hücre eklenmiş $V$'dir. Özel olarak şu eşitlik geçerlidir:
$$ \chi(W) = \chi(V) + \sum_{\lambda=0}^{n} (-1)^\lambda c_\lambda , $$ {#eq:hndl-euler}
burada $c_\lambda$, $\lambda$-kulpların sayısıdır.

::: check chk:hndl-morse
1. Neden $\{ |\mathbf{x}|^2 \leq \varepsilon, |\mathbf{y}|^2 \leq \varepsilon/2 \}$ çarpımına değil de $1 + \frac12|y|^2$ çarpanını içeren @eq:hndl-morse-model eşitliğine ihtiyacımız var?
2. $f$'nin bir yerel maksimumunda hangi kulp eklenir? Düzey kümesine ne olur?
3. Bir kobordizmin hiç kulbu yok. Bu kobordizm nedir?
4. @cor:hndl-existence içindeki kulpların sırası $f$'ye bağlı mıdır?
:::
