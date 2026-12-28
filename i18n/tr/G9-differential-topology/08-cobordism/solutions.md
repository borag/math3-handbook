---
title: Çözümler
source: content/G9-differential-topology/08-cobordism/solutions.md
source_hash: "f5b25278"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cobd-opening
1. Bir örnek, dört açık diski çıkarılmış bir küredir ve bu bağlantılıdır. İki silindir, iki bileşenli başka bir örnektir. İlk yüzeye dikilen bir tüp yeni örnekler verir.
2. Bir aralık üç noktadan ikisini birleştirir. İkinci bir aralık üçüncü noktadan tek başına duran noktaya gider. Böylece iki bileşen vardır ve bunlara çemberler ekleyebiliriz.
3. Sınırı iki değil, bir çemberdir. Bu yüzden $S^1$'den $\emptyset$'ye yönlendirmesiz bir kobordizmdir.
:::

::: answer chk:cobd-groups
1. Difeomorfizma, $M \to -M$ dönüşümü olarak yönlendirmeyi korur. Bu yüzden $[M] = [-M] = -[M]$ ve $2[M] = 0$.
2. Tek $m$ dereceli $x = y$ için işaret $(-1)^{m \cdot m} = -1$'dir. Bu yüzden $x^2 = -x^2$, yani $2x^2 = 0$.
3. Simidin ve Klein şişesinin sınıfı $0$'dır. İlk sınıf $[\mathbb{R}P^2]$'dir. İkincisi $5[\mathbb{R}P^2] = [\mathbb{R}P^2]$'dir. Bu iki yüzeyin hiçbiri bir sınır değildir.
:::

::: answer chk:cobd-surgery
1. Klein şişesi. Tüp küreye bir ucu ters çevrilerek dikilir. Sonuçta $\chi = 0$ olur ve yönlendirme yoktur.
2. Her kürede bir tane olmak üzere, $\lambda = 3$ olan üç cerrahi. Kobordizm üç yuvardır. Başka bir yol, önce $\lambda = 1$ olan iki cerrahiyle küreleri birleştirir, sonra $\lambda = 3$ olan bir cerrahi kullanır. Bunun kobordizmi, iki küçük açık yuvarı çıkarılmış bir yuvardır.
3. Burada $\lambda = 2$ ve $m = 4$'tür, bu yüzden sağ taraf $(-1)^2 (1 + 1) = 2$'dir. Sol taraf $\chi(S^4) - \chi(S^1 \times S^3) = 2 - 0$'dır.
:::

::: answer chk:cobd-framed
1. Değeri $c$ olan sabit bir dönüşümün her $y \neq c$ noktasındaki ters görüntüsü boştur ve $y$ bir regüler değerdir. Bu yüzden boş küme ona karşılık gelir. Bir başkası, çatısı bir disk üzerine genişleyen $(U, u_0)$ çemberidir. Bu çember için $\operatorname{lk}(U, U^+) = 0$.
2. Sayı, bütün ikililer üzerinden toplamdır: $\operatorname{lk}(K_1, K_1^+) + \operatorname{lk}(K_2, K_2^+) + 2 \operatorname{lk}(K_1, K_2) = -1 - 1 + 2 = 0$. Bu yüzden $f$ sabit bir dönüşüme homotoptur.
3. $\mathbf{x}$ vektörü ve teğet vektör düzlemde bir kez döner, $\mathbf{e}_3$ ve $\mathbf{e}_4$ ise hareket etmez. Bu yüzden $\delta_1 = 1$ ve $\delta = 1 + 1 = 0$. $\mathbf{x}$ düzlemde olmak üzere, $[0, 2] \times \mathbb{R}^4$ içindeki $\{ (t, \mathbf{x}) : t^2 + |\mathbf{x}|^2 = 1 , \ t \geq 0 \}$ yarım küresi bunu açıklar. Çatısı, $\mathbf{e}_3$ ve $\mathbf{e}_4$ ile birlikte $(t, \mathbf{x})$ vektörüdür.
:::

::: answer chk:cobd-thom
1. Aşikâr demet için $D(E)$ bir silindirdir ve her iki sınır çemberi aynı noktaya gider. Bu yüzden Thom uzayı, iki noktası özdeşleştirilmiş bir küredir. Möbius demeti için $D(E)$ bir sınır çemberi olan bir Möbius şerididir ve Thom uzayı $\mathbb{R}P^2$'dir.
2. Evet, ayrıca $N \geq n + k + 1$ ise. Küre bir sınırdır, bu yüzden $c_M$'nin sınıfı $0 \in \mathfrak{N}_n$'dir. Sabit $\infty$ dönüşümü iyidir ve ters görüntüsü boştur, bu yüzden aynı sınıftadır. @thm:cobd-thom içindeki birebir örten dönüşüm, iki dönüşümü homotop kılar.
3. $k$ üzerindeki koşul, $n + 1$ boyutlu $W$ kobordizmini $n + k + 1 \geq 2(n + 1) + 1$ boyutuna yerleştirir. $M$'nin kendisi için $k \geq n + 1$ yeterlidir. $N$ üzerindeki koşul $L_x$ dönüşümleri için kullanılır: $(x, u)$ ikilileri $n + k$ boyutlu bir manifold oluşturur ve bu boyut $N$'den küçük olmalıdır.
:::

::: answer chk:cobd-numbers
1. $\sigma(M) = \sigma(-M) = -\sigma(M)$, bu yüzden $\sigma(M) = 0$. $\sigma(\mathbb{C}P^2) = 1$ olduğundan $\mathbb{C}P^2$ düzleminin böyle bir difeomorfizması yoktur.
2. $\sigma = 1 + 1 - 1 = 1$ ve $\chi = 3 + 3 + 3 - 2 - 2 = 5$. Her iki sayı da onun yönlendirmeli olarak bir sınır olmadığını gösterir. $\chi$ tek olduğundan yönlendirmesiz olarak da bir sınır değildir.
3. @eq:cobd-stokes içinde, çünkü $W$ üzerindeki integral bir yönlendirme gerektirir. $\mathbb{C}P^2 \sqcup \mathbb{C}P^2$ örneği koşulun gerekli olduğunu gösterir. Bu, bir ucunda yanlış yönlendirmeyle $[0, 1] \times \mathbb{C}P^2$'nin sınırıdır ve imzası $2$'dir.
:::

::: answer chk:cobd-computing
1. Köşegen $0$'dır. İkinci taban vektörünü birincisine ekleyin. Matris, pivotu $2$ olan $\begin{pmatrix} 2 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix}$ olur. Geri kalan, pivotu $-\frac{1}{2}$ olan $\frac{1}{2} \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$ matrisidir ve sonra $0$ kalır. İmza $0$'dır. Form dejeneredir: $(1, 0, -1)$ bütün vektörlere ortogonaldir.
2. $x_8$, $x_6x_2$, $x_4^2$, $x_4x_2^2$ ve $x_2^4$. $x_5$ üreteci $3$ dereceli bir eş gerektirir ve böyle bir eş yoktur.
3. Evet. $\mathbb{C}P^1 = S^2$, $D^3$'ün sınırıdır. Bu yüzden çarpım, $D^3 \times \mathbb{C}P^3$'ün sınırıdır.
:::

## Alıştırmalar

::: solution exr:cobd-three-two
Beş açık diski çıkarılmış bir kürenin beş sınır çemberi vardır. Bunların üçüne başlangıç, ikisine son deyin ve çemberlere tanımın istediği yönlendirmeleri verin. Genel olarak $W$ böyle bir kobordizm olsun. Beş çemberi disklerle kapatın. Bu, cinsi bir $g \geq 0$ olan kapalı, bağlantılı, yönlendirilmiş bir yüzey verir, bu yüzden
$$ \chi(W) = 2 - 2g - 5 = -3 - 2g . $$
Her $g \geq 0$ ortaya çıkar. Bu yüzden sayılar $-3, -5, -7, \dots$'dır ve beş diski çıkarılmış küre için $\chi = -3$'tür.
:::

::: solution exr:cobd-zero
(a) $[M] = 1 + 1 + 1 - 1 = 2$ ve $[M'] = 2$. Bu yüzden ikisi kobordanttır.

(b) Bir aralığın $\partial W = M' - M$ içinde ters işaretli iki ucu vardır. Her iki uç da $M$'deyse $M$'deki işaretleri terstir. Biri $M$'de, öbürü $M'$'deyse işaretleri aynıdır. Her ikisi de $M'$'deyse $M'$'deki işaretler terstir. Burada $M'$'nün yalnızca pozitif noktaları vardır, bu yüzden hiçbir aralığın iki ucu birden $M'$'de değildir. Bu yüzden $M'$'nün her iki noktası $M$'nin pozitif noktalarıyla birleştirilir ve $M$'nin kalan pozitif noktası negatif noktayla birleştirilir. Sayılar $1$, $2$ ve $0$'dır.

(c) $M'$'nün negatif noktasına bakın. Ya $M$'nin negatif noktasıyla birleştirilir. O zaman yalnızca pozitif noktalar kalır ve sayılar $0$, $4$ ve $0$ olur. Ya da $M'$'nün pozitif bir noktasıyla birleştirilir. O zaman $M$'nin negatif noktası $M$'nin pozitif bir noktasıyla birleştirilir. Her iki yanda ikişer pozitif nokta kalır ve sayılar $1$, $2$ ve $1$ olur.
:::

::: solution exr:cobd-sphere-two
$D^{n+1}$ yuvarı bunlardan biridir. Öbürü için $S^1 \times S^n$ kapalı manifoldunu alın ve açık bir yuvar çıkarın. Sınırı $S^n$'dir; manifold bağlantılı ve yönlendirilebilirdir. Yuvar büzülebilirdir. $S^1 \times S^n$ içinde $S^1 \times \{w\}$ çemberi küçük bir yuvara değmez. $S^1$'e izdüşüm, yuvar çıkarıldıktan sonra da, bu çemberi $1$ derecesiyle dönüştürür. Bu yüzden ikinci manifoldun birinci homoloji grubu $0$ değildir ve ikisi difeomorf değildir.

Sonsuz sayıda vardır. $S^1 \times S^n$'nin $g$ kopyasının bağlantılı toplamı olan kapalı, bağlantılı, yönlendirilmiş $X_g$ manifoldunu alın ve açık bir yuvar çıkarın. @prop:tubn-sum-homology gereğince $H^1(X_g; \mathbb{R})$'nin boyutu $n \geq 2$ için $g$, $n = 1$ için $2g$'dir. Bir yuvarı çıkarmak $H^1$'i değiştirmez, çünkü yuvar, $n + 1$ boyutlu bir hücreyi $n$ boyutlu bir küre boyunca geri yapıştırır ve $n = 1$ için bu çember bir sınırdır.
:::

::: solution exr:cobd-sphere-signature
*Tanımdan.* $k \geq 1$ için $H^{2k}(S^{4k}; \mathbb{R}) = 0$'dır, bu yüzden form yalnızca sıfır vektöründen oluşan uzay üzerindedir ve imzası $0$'dır. $S^{2k} \times S^{2k}$ için $x$ ve $y$, iki çarpanın üreteçlerinden gelen sınıflar olsun. O zaman $x^2 = y^2 = 0$'dır ve $x \smile y = y \smile x$ en üst derecede bir üreteçtir. Matris, yönlendirmeye bağlı bir işaret farkıyla, $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dır. Pozitif bir $(1, 1)$ vektörü ve ona ortogonal negatif bir $(1, -1)$ vektörü vardır. Bu yüzden $\sigma = 0$.

*Teoremden.* $S^{4k} = \partial D^{4k+1}$ ve $S^{2k} \times S^{2k} = \partial(D^{2k+1} \times S^{2k})$. Her ikisi de kompakt yönlendirilmiş manifoldların sınırıdır, bu yüzden madde 2, $\sigma = 0$ verir. Çarpım için bunu madde 3 de verir, çünkü $\sigma(S^{2k}) \sigma(S^{2k}) = 0$.
:::

::: solution exr:cobd-one
(a) Bu, @prop:cobd-low önermesinin 2. maddesidir. Kapalı bir 1-manifold çemberlerin sonlu bir birleşimidir ve her çember, uygun yönlendirmeyle bir diskin sınırıdır.

(b) $W$ iki sınır çemberi olan bağlantılı kompakt bir yüzey olsun. Bu çemberlere iki disk yapıştırın. Sonuçta elde edilen $\Sigma$ kapalı bağlantılı bir yüzeydir ve $W$, iki açık diski çıkarılmış $\Sigma$'dır. İki kez kullanılan @cor:tubn-disc-complement gereğince $W$, difeomorfizma farkıyla yalnızca $\Sigma$'ya bağlıdır. İkinci disk için bunu, birinci kapalı diski çıkarılmış $\Sigma$'nın içinde kullanırız. O hâlde liste şudur: $g \geq 0$ için iki diski çıkarılmış $\#^g \, T^2$ ve $h \geq 1$ için iki diski çıkarılmış $\#^h \, \mathbb{R}P^2$. $\Sigma$ yüzeylerinin herhangi ikisi difeomorf değildir. $W$ yüzeylerinin de herhangi ikisi difeomorf değildir. $W$'den $W'$'ye bir difeomorfizma kapalı yüzeylere genişler, çünkü bir çemberin difeomorfizması diske genişler.

$W$ ancak ve ancak $\Sigma$ yönlendirilebilir ise yönlendirilebilirdir, yani yalnızca birinci aile için. $\chi(W) = \chi(\Sigma) - 2$'dir. $\chi(\Sigma)$'nın en büyük değeri, küre için, $2$'dir. Bu yüzden en büyük Euler karakteristiği silindirindir: $\chi = 0$. Bir sonraki $\chi = -1$'dir: açık bir diski çıkarılmış bir Möbius şeridi.
:::

::: solution exr:cobd-handlebody
$D^3$'ün sınırı bir küredir. $1$ indeksli bir kulp, sınır yüzeyinden iki açık disk çıkarır ve yerine bir $D^1 \times S^1$ tüpü koyar. İki ayrık diski çıkarılmış bağlantılı bir yüzey bağlantılıdır, tüp de bağlantılıdır ve ona değer. Bu yüzden $\partial V_g$ bağlantılı kalır. $V_g$ yönlendirilebilirdir, bu yüzden sınırı da yönlendirilebilirdir. $\chi$ için @eq:hndl-euler-boundary eşitliğini kullanırız. Yuvar için $\chi = 1$'dir ve $1$ indeksli her kulp onu $-1$ kadar değiştirir. Bu yüzden $\chi(\partial V_g) = 2\chi(V_g) = 2(1 - g)$.

$\Sigma$ bağlantılı, kapalı, yönlendirilmiş bir yüzey olsun. @thm:hndl-surfaces gereğince, difeomorfizma farkıyla, $2 - 2g$ Euler karakteristiğiyle belirlenir. Bu yüzden $\Sigma \cong \partial V_g$. Bu difeomorfizma yönlendirmeyi ters çeviriyorsa $-V_g$'yi kullanın. Aynısı birkaç bileşenli kapalı yönlendirilmiş bir yüzey için de geçerlidir: ayrık birleşimi alın.
:::

::: solution exr:cobd-rp-odd
(a) $M \times [-1, 1]$ üzerinde $\hat\tau(x, t) = (\tau(x), -t)$ olsun. Bu, sabit noktası olmayan bir difeomorfizmadır ve $\hat\tau \circ \hat\tau = \mathrm{id}$'dir. $W$, $(x, t)$ ile $\hat\tau(x, t)$'nin bir nokta olduğu bölüm uzayı olsun. Her noktanın $V \cap \hat\tau(V) = \emptyset$ olan bir $V$ komşuluğu vardır ve $V$, $W$'nin içine birebir dönüştürülür. Bu yüzden $W$ sınırı olan bir manifolddur ve izdüşüm iki yapraklı bir örtüdür. Hausdorff'tur, çünkü ikişer noktalı iki farklı yörüngenin ayrık komşulukları vardır. $W$, kompakt bir uzayın görüntüsü olarak kompakttır. Sınırı, $M \times \{-1, 1\}$'in bölüm uzayıdır. Her yörüngede tek bir $(x, 1)$ noktası vardır. Bu yüzden $\partial W \cong M$.

(b) $z \in \mathbb{C}^k$, $|z| = 1$ için $\tau([z]) = [iz]$ olsun. $i(-z) = -(iz)$ olduğundan iyi tanımlıdır ve bir difeomorfizmadır. $\tau(\tau([z])) = [-z] = [z]$'dir. Sabit bir nokta için $iz = z$ ya da $iz = -z$ olurdu ve bu, $z \neq 0$ için olanaksızdır. Bu yüzden $\mathbb{R}P^{2k-1}$ bir sınırdır.
:::

::: solution exr:cobd-double
$D(W)$ çiftlenmişi, $\dim M + 1$ boyutlu kapalı bir manifolddur ve bu boyut tek sayıdır. Bu yüzden @prop:pdual-odd-euler gereğince $\chi(D(W)) = 0$'dır. $D(W)$, $W$'nin kesişimleri $M$ olan iki kopyasının birleşimidir. Kopyaları yakalarla büyütürüz. O zaman Mayer-Vietoris dizisi (@thm:exc-mayer-vietoris) şunu verir:
$$ 0 = \chi(D(W)) = 2\chi(W) - \chi(M) . $$
Bu yüzden $\chi(M) = 2\chi(W)$ çifttir.
:::

::: solution exr:cobd-sum-signature
(a) @eq:cobd-sum gereğince $\Omega_{4k}$ içinde $[M \mathbin{\#} N] = [M] + [N]$'dir. @thm:cobd-signature gereğince $\sigma$ bu grup üzerinde bir homomorfizmadır.

(b) $M$ böyle bir manifold olsun. Formu köşegenleştirin: $p$ pozitif ve $q$ negatif karesi vardır ve dejenere olmadığından $p + q = b$'dir. Bu yüzden $s = p - q$, $|s| \leq b$ koşulunu sağlar ve $b - s = 2q$ çifttir.

Şimdi $|s| \leq b$ ve $2$ modülüne göre $s \equiv b$ olsun. O zaman $p = (b + s)/2$ ve $q = (b - s)/2$ tam sayıdır ve negatif değildir. $b = 0$ için $S^4$'ü alın. Aksi hâlde $\mathbb{C}P^2$'nin $p$ kopyasının ve $-\mathbb{C}P^2$'nin $q$ kopyasının bağlantılı toplamını alın. @prop:tubn-sum-homology gereğince $H^2$ boyutlarının toplamı $p + q = b$'dir. (a) gereğince imza $p - q = s$'dir.
:::

::: solution exr:cobd-cp-signature
$a$ ve $b$, iki çarpanın $H^2$ gruplarının üreteçleri olsun. $\mathbb{C}P^2 \times \mathbb{C}P^2$ içinde $a^3 = b^3 = 0$ ve $\langle a^2b^2, [M] \rangle = 1$'dir. Künneth teoremi gereğince $a^2, ab, b^2$ sınıfları $H^4$'ün bir tabanıdır. Çarpımlar $a^2 \cdot b^2 = 1$, $ab \cdot ab = 1$'dir ve bütün ötekiler $0$'dır. Matrisler şunlardır:
$$ \begin{pmatrix} 0 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 0 \end{pmatrix} \quad \text{ve} \quad \begin{pmatrix} 1 \end{pmatrix} . $$
Birincisi, $ab$ üzerindeki $(1)$ ile $a^2, b^2$ üzerindeki $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisinin ortogonal toplamıdır. Bu yüzden imzası $1 + 0 = 1$'dir. İkincisi, $\mathbb{C}P^4$'ün $a^2$ ile gerilen $H^4$ üzerindeki formudur ve imzası $1$'dir. @thm:cobd-signature teoreminin 3. maddesi çarpım için $1 \cdot 1 = 1$ verir ve bu uyuşur.

Ayrık birleşimin imzası $1 - 1 = 0$'dır. Bu yüzden imza onun bir sınır olmasını yasaklamaz. Bir sınır olduğu sonucuna varmaya da izin vermez. Gerçekte kompakt yönlendirilmiş bir manifoldun sınırı değildir: @thm:cobd-ring gereğince $\mathbb{C}P^2 \times \mathbb{C}P^2$ ve $\mathbb{C}P^4$'ün sınıfları doğrusal bağımsızdır.
:::

::: solution exr:cobd-cube
(a) $1$'in ters görüntüleri, $\zeta = e^{2\pi i/3}$ olmak üzere, $j = 0, 1, 2$ için $\zeta^j$'dir. Türev, $3z^2$ ile çarpmadır. Bu yüzden $z$'deki çatı $(1/(3z^2), \ i/(3z^2))$'dir. $z = \zeta^j$'de $\zeta^{-2j} = \zeta^j$'dir, bu yüzden birinci vektör $\frac{1}{3} \zeta^j$'dir. Bu vektör $0$'dan dışarıyı gösterir ve ikinci vektör, birincinin saat yönünün tersine $90$ derece döndürülmüşüdür. Üç noktanın işareti $+$ ve derece $3$'tür. Çizimde üç çatı birbirinden $120$ derecelik bir dönmeyle elde edilir.

(b) Kobordizm $W = \{ (s, z) : z^3 = e^{is} \}$'dir. $z = e^{i(s + 2\pi j)/3}$ ile verilen üç yaydan oluşur. $j$ numaralı yay, $\zeta^3 = \zeta^0$ olmak üzere, $\zeta^j$'de başlar ve $\zeta^{j+1}$'de biter. Bu yüzden noktalar bir devir içinde yer değiştirir. (Uçların yakınında çarpımlar elde etmek için $s$'yi orada durdurun.) Birinci çatı vektörü $\frac{1}{3} z^{-2} = \frac{1}{3} e^{-2i(s + 2\pi j)/3}$'tür. Nokta saat yönünün tersine $120$ derece hareket ederken çatı saat yönünde $240$ derece döner. Yarıçapın yönüne göre bu, saat yönünde bir tam dönüştür. Bu yüzden sonda birinci vektör, olması gerektiği gibi, yine $0$'dan dışarıyı gösterir.
:::

::: solution exr:cobd-sphere-bundle
(a) $q(v) = |v|^2$ fonksiyonu $E$ manifoldu üzerinde pürüzsüzdür. $|v| = 1$ olan $v$'de, lif içinde $v$ yönündeki türev $2$'dir. Bu yüzden $1$ bir regüler değerdir ve $D(E) = \{ q \leq 1 \}$, sınırı $S(E)$ olan bir manifolddur. Kompakttır, çünkü $B$ kompakttır ve lifler kapalı yuvarlardır. Ayrıntılı olarak: $E$'nin her birinin üzerinde aşikâr olduğu sonlu sayıda kompakt küme $B$'yi örter ve bunların üzerinde $D(E)$, homeomorfizma farkıyla bir çarpımdır.

(b) Kapalı bir $B$ manifoldu için $E = TB$ alın. $B = S^2$ için birim teğet demet, @ex:cobd-rp3 gereğince $SO(3) \cong \mathbb{R}P^3$'tür.

(c) $\tau \colon M \to M$ her lifin iki noktasını değiş tokuş etsin. Bu, sabit noktası olmayan bir difeomorfizmadır. $E$, $M \times \mathbb{R}$'nin $(x, t)$ ile $(\tau(x), -t)$'nin bir nokta olduğu bölüm uzayı olsun. $B$'nin, üzerinde $M$'nin aşikâr olduğu açık bir $V$ kümesi üzerinde $M = V \times \{ \pm 1 \}$'dir ve $(x, 1, t)$ noktaları aracılığıyla $E$, $V \times \mathbb{R}$'dir. Bu yüzden $E$, $B$ üzerinde bir doğru demetidir ve $|t|$ bir uzunluktur. Uzunluğu $1$ olan her vektör, tek bir $x \in M$ için $(x, 1)$'in sınıfıdır. Bu yüzden $S(E) \cong M$. $D(E)$ manifoldu, $M \times [-1, 1]$'in $(x, t) \sim (\tau(x), -t)$ bağıntısına göre bölümüdür. Bu, @exr:cobd-rp-odd alıştırmasındaki $W$ manifoldudur.
:::

::: solution exr:cobd-points
(a) $c \colon [0, 1] \to M$ yolunu pürüzsüz ve $0$ yakınında ve $1$ yakınında sabit alın. $[0, 1]$ üzerindeki $c^*TM$ demeti aşikârdır. Bu yüzden $x$'teki taban, $T_{c(t)}M$'nin uçların yakınında sabit olan $b(t)$ tabanlarına genişler. $W = \{ (t, c(t)) \} \subset [0, 1] \times M$ olsun. $W$'nin teğet doğrusu, $t$ bileşeni $1$ olan bir vektör içerir. $b_i(t)$ vektörlerinin $t$ bileşeni $0$'dır, bu yüzden bunlar $W$'nin bir çatısıdır. Bu yüzden $(W, b)$, $(x, b(0))$'dan $(y, b(1))$'e çatılı bir kobordizmdir. $y$'de aynı yönlendirmeli iki taban, tabanlardan oluşan bir yolla birleştirilir, çünkü determinantı pozitif olan matrisler bağlantılıdır. Çatıların bir homotopisi çatılı bir kobordizmdir. Bu yüzden verilen bir $c$ yolu için sınıf yalnızca yönlendirmeye bağlıdır. Başka çatılı noktalar varsa $c$'yi onların tümleyeninde seçin. Bu mümkündür, çünkü $n \geq 2$ için sonlu sayıda noktası çıkarılmış $M$ bağlantılıdır.

(b) Görüntüsü bir yuvar içeren bir harita alın. (a) gereğince noktaları haritanın içinde $(\varepsilon, 0, \dots, 0)$ ve $(-\varepsilon, 0, \dots, 0)$'a taşıyabiliriz ve bu, haritadaki yönlendirmeyi değiştirmez. $[0, 1] \times \mathbb{R}^n$ içinde $A$, $t^2 + y_1^2 = \varepsilon^2$, $t \geq 0$, $y_2 = \dots = y_n = 0$ yarım çemberi olsun. Çatısı $\frac{1}{\varepsilon}(t, y_1, 0, \dots, 0), \mathbf{e}_2, \dots, \mathbf{e}_n$'dir. $y_1 = \varepsilon$ noktasında bu, $\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$'dir. $y_1 = -\varepsilon$'da ise $-\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$'dir. Yarım çember $t = 0$ seviyesiyle dik açıyla buluşur ve onu orada bir çarpım yaparız. Bu yüzden, ters yönlendirmeli iki noktadan $\emptyset$'ye çatılı bir kobordizmdir. (a) gereğince tabanlar bu yönlendirmelere sahip herhangi iki taban olabilir.

(c) $(W, w)$, $[0, 1] \times M$ içinde çatılı bir kobordizm olsun. Bu manifold yönlendirilmiştir, bu yüzden çatı $W$'ye bir yönlendirme verir. $\partial W$'nin işaretlerinin toplamı $0$'dır (@eq:oint-sum-zero). $t = 1$ olan bir noktada işaret, ortak bir çarpan farkıyla, çatının $\epsilon$ işaretidir. $t = 0$ olan bir noktada ise aynı çarpanla $-\epsilon$'dur, çünkü dışarı yönelen vektör terstir. Bu yüzden her iki uçta işaretlerin toplamı aynı $d$'dir.

$d$, çatılı bir kümenin işaretlerinin toplamı olsun. Kümenin ters işaretli iki noktası varsa (a) gereğince bunlardan birini öbürünün bir haritasının içine taşıyın. $M$ yönlendirilmiş olduğundan işaret değişmez. (b) gereğince ikisini de kaldırın. Sonunda aynı işaretli $|d|$ nokta kalır. Aynı işaretli $|d|$ noktadan oluşan iki küme, noktalar birer birer ele alınarak, (a) gereğince kobordanttır. Bu yüzden sınıflar $\mathbb{Z}$'dir. $M = S^n$ için @thm:cobd-pontryagin, $\pi_n(S^n)$ ile $\mathbb{Z}$ arasında birebir örten bir dönüşüm verir. Bir regüler değerin ters görüntülerinin işaretlerinin toplamı derecedir.

(d) Çatılı bir kobordizm kompakt bir 1-manifolddur, bu yüzden sınır noktalarının sayısı çifttir. Bu yüzden nokta sayısının $2$ modülüne göre değeri bir değişmezdir ve $\emptyset$ ile bir nokta farklı sınıflardadır. $M$ bağlantılı olduğundan ve yönlendirilebilir olmadığından $x$'te yönlendirmeyi ters çeviren bir ilmek vardır. Bu ilmek sonlu sayıda başka noktadan kaçınabilir. (a) gereğince, $b$ tabanıyla $x$ noktası, öbür yönlendirmeden bir tabanla $x$'e kobordanttır. Bu yüzden herhangi iki çatılı nokta birlikte bir sınırdır: birini öbürünün bir haritasının içine taşıyın, gerekirse yönlendirmesini değiştirin ve (b)'yi kullanın. O hâlde her çatılı küme $\emptyset$'ye ya da bir noktaya kobordanttır ve bütün çatılı noktalar kobordanttır.
:::

::: solution exr:cobd-mapping-torus
(a) @thm:cobd-group teoreminin ispatındaki gibi, $M \times D^2$'nin sınırı, $m = \dim M$ olmak üzere, $(-1)^m M \times S^1$'dir. Bu yüzden $M \times S^1$, $(-1)^m (M \times D^2)$'nin yönlendirilmiş sınırıdır.

(b) Bütün kohomoloji gerçek katsayılıdır. $T = T_\varphi$ yazın. $\varphi$ yönlendirmeyi koruduğundan $T$ yönlendirilmiştir. $F \subset T$, $t = 0$'daki lif olsun. O zaman $H^j(T, F) \cong H^j([0, 1] \times F, \{0, 1\} \times F) \cong H^{j-1}(F)$. $a \in H^{j-1}(F)$'nin sınıfı $\rho'(t) \, dt \wedge \alpha$ ile temsil edilir. Burada $\alpha$, $a$ sınıfında kapalı bir formdur ve $\rho \colon [0, 1] \to [0, 1]$ pürüzsüzdür, $0$ yakınında $0$ ve $1$ yakınında $1$'dir. $(T, F)$'nin tam dizisi şudur:
$$ H^{2k-1}(F) \xrightarrow{\ \psi\ } H^{2k-1}(F) \xrightarrow{\ \Delta\ } H^{2k}(T) \xrightarrow{\ i^*\ } H^{2k}(F) \xrightarrow{\ \psi\ } H^{2k}(F) . $$
$\psi$ dönüşümü $[0, 1] \times F$'nin iki ucunu karşılaştırır, bu yüzden $\pm (1 - \varphi^*)$'dır. $L$, $\Delta$'nın görüntüsü olsun.

*$L$ izotropiktir.* $L$'nin iki sınıfı $\rho' dt \wedge \alpha$ ve $\rho' dt \wedge \alpha'$ ile temsil edilir. $dt \wedge dt = 0$ olduğundan çarpım $0$'dır.

*$L$ yarı boyutludur.* Tamlık gereğince
$$ \dim L = \dim \operatorname{coker}(1 - \varphi^* | H^{2k-1}(F)) , \qquad \dim H^{2k}(T) - \dim L = \dim \ker(1 - \varphi^* | H^{2k}(F)) . $$
$H^{2k-1}(F)$ ile $H^{2k}(F)$'nin $(a, b) \mapsto \langle a \smile b, [F] \rangle$ eşlemesi dejenere değildir ve $\varphi^*$ onu korur. $\varphi_*$, $\varphi^*$'ın tersi olsun. O zaman
$$ \langle (a - \varphi^* a) \smile b, [F] \rangle = \langle a \smile (b - \varphi_* b), [F] \rangle . $$
Bu yüzden $1 - \varphi^*$'ın görüntüsüne ortogonal olan $b$ sınıfları, $1 - \varphi_*$'ın $H^{2k}(F)$ üzerindeki çekirdeğidir. Bu, $1 - \varphi^*$'ın çekirdeğiyle aynı uzaydır. Ortogonal uzayın boyutu koçekirdeğin boyutudur. Bu yüzden iki sayı eşittir ve $\dim H^{2k}(T) = 2 \dim L$. @lem:cobd-half gereğince $\sigma(T) = 0$.
:::

::: solution exr:cobd-rp4
(a) $i$ içerme dönüşümü olmak üzere $M = \partial W$ olsun. $M$ boyunca, dışarı yönelen vektör birinci sırada olmak üzere, $TW = \mathbb{R} \oplus TM$'dir. Bu yüzden $M$'deki bir ilmek ancak ve ancak $W$'de yönlendirmeyi ters çeviriyor ise $M$'nin yönlendirmesini ters çevirir. Bu, $w_1(M) = i^* w_1(W)$ demektir. $2$ modülüne göre $[M]$ temel sınıfı, $(W, M)$'nin sınıfının sınırıdır, bu yüzden $i_*[M] = 0$. O hâlde
$$ \langle w_1(M)^n, [M] \rangle = \langle i^* (w_1(W)^n), [M] \rangle = \langle w_1(W)^n, i_*[M] \rangle = 0 . $$
Sayı, ayrık birleşimler için toplamsaldır. $M$ ve $M'$ kobordant ise $M \sqcup M'$ bir sınırdır ve bu yüzden iki sayı eşittir.

(b) $\mathbb{R}P^4$ yönlendirilebilir değildir, bu yüzden $w_1(\mathbb{R}P^4)$, $0$ değildir. Bu sınıf, $H^1(\mathbb{R}P^4; \mathbb{Z}/2) = \mathbb{Z}/2$'nin $a$ üretecidir. $a^4 \neq 0$ olduğundan sayı $1$'dir. Çarpım için $a$ ve $b$, $a^3 = b^3 = 0$ olmak üzere, iki çarpandan gelen üreteçler olsun. O zaman $w_1 = a + b$ ve
$$ (a + b)^4 = \tbinom{4}{2} a^2b^2 = 6a^2b^2 = 0 \pmod 2 . $$
Bu yüzden sayı $0$'dır. Burada çarpım için belirtilen kuralı kullandık.

$(\chi \bmod 2, \ w_1^4)$ ikililerini alın. Bunlar $(1, 1)$ ($\mathbb{R}P^4$ için) ve $(1, 0)$ ($\mathbb{R}P^2 \times \mathbb{R}P^2$ için) olur. Ayrık birleşim için $(0, 1)$, $\emptyset$ için $(0, 0)$ elde ederiz. Dört ikili farklıdır, bu yüzden bunlar $\mathfrak{N}_4$'ün dört elemanıdır.
:::

::: solution exr:cobd-arf
$\delta$'yı $S^{n+2}$ içindeki çemberler için, yani $n + 1$ çatı vektörüyle kullanırız. $v$ çatısı ve $S^{n+2}$'nin yönlendirmesi $S$'yi yönlendirir. Bu yüzden $S$ içindeki bir çemberin normal alanı vardır. Her çembere, $(v, \nu, \tau)$'nun pozitif olduğu $\tau$ yönünü verin. $\nu$ yerine $-\nu$ koyarsak $\tau$ da $-\tau$ olur. $(v, \nu, \tau)$ ilmeği sabit bir dönmeyle değişir, bu yüzden $\delta_j$ sınıfı değişmez. O hâlde $q(C)$, $\nu$'ye bağlı değildir.

(e) maddesinde $q$ biraz daha genel bir durumda gerekir. $(W, w)$, $[0, 1] \times S^{n+2}$ içinde çatılı bir 3-manifold olsun. Kürenin bir noktasına değmez, bu yüzden $[0, 1] \times \mathbb{R}^{n+2} \subset \mathbb{R}^{n+3}$ içindedir. $N \subset W$, $W$ içinde $o$ normal alanı olan kapalı bir yüzey olsun. $N$ içindeki $r$ çemberin bir $C$ birleşimi için $q_N(C) = \sum_j \delta_j + r$ olsun; burada $\delta_j \in \pi_1(SO(n+3))$, $(w, o, \nu, \tau)$ ilmeğinin sınıfıdır. $N = S$ ucunda $o = \partial_t$'dir ve bu vektör sabittir. Bu yüzden @lem:cobd-rotations gereğince orada $q_N = q$'dur. (a) ve (b)'nin ispatları, $v$'nin yerinde $(w, o)$ vektörleriyle, $q_N$ için de geçerlidir.

(a) $F$'nin sınırı olmayan bileşenlerini atabiliriz. $r$, $C = \partial F$'nin çemberlerinin sayısı olsun. @thm:cobd-hopf-classes teoreminin ispatının 2. maddesindeki sayımı, $P$'nin yerinde $F$ ve $o$'nun yerinde dışarı yönelen $\nu$ alanıyla kullanırız. $F$ bölgesinin teğet düzlemlerinin pozitif bir $(a_1, a_2)$ tabanı vardır ve $\partial F$ üzerinde $(v, a_1, a_2)$'nin ilmeklerinin toplamı $0$'dır. $\rho_j$ dönüş sayılarıyla bu, $2$ modülüne göre $\sum \delta_j = \sum \rho_j$ verir. Kapalı $\hat F$ yüzeyi üzerindeki sıfırlar $r + \sum_j \rho_j = \chi(\hat F)$ verir ve bu çifttir. Bu yüzden $q(C) = \sum_j \delta_j + r = 0$.

(b) *İlmeklerin toplamı.* Bir kesişme noktasında $C$ ve $C'$'nün yönleri $\tau$ ve $\tau'$ olsun. Bunlar teğet düzlemi gerer, bu yüzden aralarındaki $\theta$ açısı $180$ dereceden küçüktür. Önce bir homotopiyle $v$ çatısını ve metriği kesişme noktasının yakınında sabit yapın. Düzleştirme her iki çemberi kesişme noktasında keser. Yönün $\tau$'dan $\tau'$'ne $\theta$ kadar döndüğü kısa bir yol ve $\tau'$'nden $\tau$'ya $-\theta$ kadar döndüğü kısa bir yol ekler. Çatılardan oluşan bu iki yol, ters yönlerde aynı yoldur. Bu yüzden $H_1(SO(n+2)) = \pi_1(SO(n+2))$ içinde $C''$'nün ilmeklerinin toplamı, $C$ ve $C'$'nün ilmeklerinin toplamıdır.

*Çemberlerin sayısı.* Kesişme noktalarını birer birer ele alın. İki yay bir çembere aitse düzleştirme onu ikiye keser. İki çembere aitlerse onları bir çemberde birleştirir. Burada yönlerin uyduğunu kullanırız. Bu yüzden çemberlerin sayısı, $2$ modülüne göre $\#(C \cap C')$ kadar değişir. İki olgu birlikte $q(C'')$ formülünü verir.

*Homoloji üzerindeki fonksiyon.* $2$ modülüne göre $C''$'nün sınıfı $[C] + [C']$'dür, çünkü $C''$, $C \cup C'$'den küçük üçgenlerin sınırları kadar farklıdır. Standart çemberler $H_1(S; \mathbb{Z}/2)$'yi üretir, bu yüzden düzleştirmeyle her sınıf bir $C$ ile temsil edilir. $C$ ve $C'$ aynı $x$ sınıfını temsil etsin. $C'$'nü, $C$'ye transversal olacak şekilde biraz hareket ettirin. Bu, $q(C')$'nü değiştirmez. $\#(C \cap C')$ sayısı $2$ modülüne göre $x \cdot x = 0$'dır, çünkü $C$, $\nu$ boyunca kendisinden ayrılacak şekilde itilebilir. $C''$ düzleştirmesinin sınıfı $0$'dır. Bu yüzden $S$ içinde $C''$'ne transversal olan her kapalı eğri onu çift sayıda keser. $S \setminus C''$'nün her bileşeninin noktalarını, $S$'nin aynı bileşenindeki bir taban noktasından gelen bir yol üzerindeki kesişme sayısının çift ya da tek oluşuna göre boyayın. Renk, $C''$'nün her çemberinde değişir. Bu yüzden $C''$, bir renkteki $F$ bölgesinin sınırıdır ve (a) gereğince $q(C'') = 0$'dır. O hâlde $q(C) + q(C') + 0 = 0$, yani $q(C) = q(C')$. Bu yüzden $q$, $H_1(S; \mathbb{Z}/2)$ üzerinde bir fonksiyondur ve düzleştirmelerin formülü alıştırmanın formülüdür.

(c) $W$, üst ucuna $\nu$'nün verdiği şeritle $C$ boyunca $2$ indeksli bir $D^2 \times D^1$ kulbu yapıştırılmış $[0, 1] \times S$ olsun. Bu, cerrahinin izidir.

*$W$, $[0, 1] \times S^{n+2}$ içindedir.* $S$'ye izdüşüm bir $W \to S^{n+2}$ dönüşümüne genişler, çünkü $S^{n+2}$ basit bağlantılıdır. İki uçta $0$ ve $1$ olan, $[0, 1]$'e bir fonksiyonla birlikte, $W$'den $[0, 1] \times S^{n+2}$'ye bir dönüşüm elde ederiz. $n + 2 \geq 2 \cdot 2 + 1$ olduğundan onu üst sınırda bir gömme, sonra da uçların yakınında bir çarpım yaparız. $n + 3 \geq 7 = 2 \cdot 3 + 1$ olduğundan onu uçların yakınında değiştirmeden $W$'nin bir gömmesi yaparız. Bu, @lem:cobd-one-circle lemmasının ispatındaki gibi, @prop:trnv-discs önermesinin yöntemidir. $n \geq 4$ burada kullanılır.

*Çatı genişler.* Kulp, yapıştırma bölgesiyle birlikte özüne büzülebilir. Bu yüzden $v$'yi $C$'den $D$ öz diski üzerine genişletmek yeterlidir. $W$'nin $D$ üzerindeki normal demeti aşikârdır. $u$ bunun bir çatısı olsun ve $\nu$ aynı zamanda $D$ üzerinde, $W$ içinde $D$'ye normal olan ve $C$ üzerindeki $\nu$'yü sürdüren alan olsun. $C$ üzerinde, $SO(n)$ içindeki bir $g$ ilmeği için $v = u \cdot g$'dir. $D$'nin $(u, \nu)$ çatısı $(C, (u, \nu))$'yü çatılı bir sınır yapar, bu yüzden bunun $\delta$ sayısı $0$'dır. $(C, (v, \nu))$'nün sayısı $q(C) = 0$'dır. İki sayının farkı, $g$'nin $\pi_1(SO(n+1))$ içindeki sınıfıdır. Bu yüzden bu sınıf $0$'dır ve @lem:cobd-rotations gereğince $g$, $\pi_1(SO(n))$ içinde aşikârdır. O hâlde $v$, $C$ üzerinde $u$'ya homotoptur ve $D$ üzerine genişler.

Bu yüzden $W$, $S$'den cerrahiden sonraki $S'$ yüzeyine çatılı bir kobordizmdir. Euler karakteristiği $2$ daha büyüktür. $S \setminus C$ bağlantılı olduğundan bu yüzey bağlantılıdır. Bu yüzden cinsi $1$ daha küçüktür.

(d) *Bağlantılı.* Uygun yönlendirmeyle yapıştırılan $1$ indeksli bir kulp iki bileşeni birleştirir. (c)'deki yapı onu yerleştirir ve $SO(n)$ bağlantılı olduğundan çatı genişler. Bu yüzden $S$ bağlantılı olsun.

*Cins 0.* O zaman $S$ bir küredir ve $S^2 \to S^{n+2}$ sabit bir dönüşüme homotop olduğundan $W = [0, 1] \times S \cup D^3$, (c)'deki gibi yerleştirilebilir. $\pi_2(SO(n)) = 0$ ise, yani her $S^2 \to SO(n)$ dönüşümü sabit bir dönüşüme homotop ise çatı $D^3$ üzerine genişler. $n = 3$ için böyle bir dönüşüm, $SO(3)$'ün çift örtüsü olan $S^3$'e yükselir. Pürüzsüz bir $S^2 \to S^3$ dönüşümü bir noktayı almaz, bu yüzden sabit bir dönüşüme homotoptur. $n$'den $n + 1$'e geçiş adımı @lem:cobd-rotations lemmasındaki adımdır: oradaki $Z$ kümesinin koboyutu $n \geq 3$'tür. Bu yüzden bir $S^2 \to SO(n + 1)$ dönüşümü $Z$'den ayrılacak şekilde, sonra da $SO(n)$'nin içine hareket ettirilebilir. Bu yüzden çatılı bir küre $\emptyset$'ye kobordanttır.

*Her sınıf için bir çember.* $x \neq 0$, $H_1(S; \mathbb{Z}/2)$ içinde bir sınıf olsun ve $C$ onu olabildiğince az çemberle temsil etsin. $C$'nin iki ya da daha çok çemberi varsa, iki farklı çemberi birleştiren ve arada $C$ ile buluşmayan bir yay vardır. Aksi hâlde $S \setminus C$'nin her bileşeni yalnızca bir çembere değerdi ve o zaman $S$ bağlantılı olmazdı. İki çemberi kesin ve yayın iki yanı boyunca birleştirin. $2$ modülüne göre sınıf aynı kalır ve bir çember eksilir. Bu bir çelişkidir. Bu yüzden $x$ bir çemberle temsil edilir ve $x \neq 0$ olduğundan bu çember $S$'yi ayırmaz.

*İndirgeme.* Bu yüzden bir $x \neq 0$ için $q(x) = 0$ ise (c) maddesi cinsi $1$ küçültür. Cins en az $2$ ise ve bütün $x \neq 0$ için $q(x) = 1$ ise $q(e_1 + e_2) = 1 + 1 + 0 = 0$ olur; bu bir çelişkidir. Bu yüzden $S$ bir küre, sonra da $\emptyset$ olana kadar, ya da sıfırdan farklı üç sınıf üzerinde $q = 1$ olan bir simit olana kadar devam edebiliriz.

*Böyle iki simit kobordanttır.* $n + 3 \geq 7 > 3 + 3$ olduğundan iki çatılı kobordizmi ayrık olacak şekilde hareket ettirebiliriz. Bu yüzden çatılı yüzeylerin ayrık birleşimi, sınıfların bir toplamasıdır. $T$ ve $T'$, sıfırdan farklı bütün sınıflarda $q = 1$ olan iki çatılı simit olsun ve onları, tabanı $e, f, e', f'$ olan $2$ cinsli bir $S$ yüzeyinde birleştirin. $x = e + e'$ için $q(x) = 1 + 1 + 0 = 0$'dır. (c)'deki cerrahiyi $x$ sınıfındaki bir $C$ çemberi üzerinde yapın. $y = f + f'$ olsun. O zaman $q(y) = 0$ ve $x \cdot y = 1 + 1 = 0$'dır. Bu yüzden $y$'yi $C$'den ayrık çemberlerle temsil edebiliriz. Bunlar $C$ ile buluşuyorsa $C$ üzerinde komşu olan iki kesişme noktası alın, orada kesin ve $C$'nin bunların arasındaki yayının iki yanı boyunca birleştirin. $x \cdot e = 0$ olduğundan aynısı $e$ için de doğrudur. Bu çemberler, aynı çatılarla, yeni $S'$ simidinin de içindedir. Orada $e \cdot y = 1$'dir, bu yüzden $y$, $S'$ içinde $0$ değildir ve $q(y) = 0$'dır. İndirgeme gereğince $S'$, $\emptyset$'ye kobordanttır. Bu yüzden böyle bütün $T$ ve $T'$ için $[T] + [T'] = 0$. $T' = T$ ile bu, $2[T] = 0$ der. O hâlde $[T'] = [T'] + 2[T] = [T]$. Bu yüzden en çok iki eleman vardır.

(e) $(W, w)$, $S$'den $S'$'ne çatılı bir kobordizm olsun. @cor:mrse-cobordism gereğince, $S = h^{-1}(0)$ ve $S' = h^{-1}(1)$ olan ve her kritik seviyede bir kritik noktası bulunan bir $h \colon W \to [0, 1]$ Morse fonksiyonu vardır. Kritik olmayan bir $c$ seviyesi için $N_c = h^{-1}(c)$ olsun, $o$ normal alanı $h$'nin büyüdüğü yönde olsun ve baştaki gibi $q_c = q_{N_c}$ olsun. İki kritik seviye arasında yüzeyler ve çemberler sıçramadan hareket eder, bu yüzden $q_c$'nin Arf değişmezi değişmez. Şimdi $c$, $N$'den $N'$'ne, bir kritik seviyeyi geçsin.

*İndeks 0 ya da 3.* Küçük bir küre ortaya çıkar ya da kaybolur. Bu, $H_1$'i ve $q$'yu değiştirmez.

*İndeks 1.* $N$'nin iki diskinin yerine bir tüp konur. Disklerin dışındaki çemberler seviyeyi sıçramadan geçer, bu yüzden $q$ onlar üzerinde değişmez. Diskler farklı bileşenlerdeyse eski taban çemberleri $H_1(N'; \mathbb{Z}/2)$'nin de bir tabanıdır. Bu yüzden değişmez aynıdır. Aynı bileşendelerse iki taban elemanı daha vardır. Biri, tüpün çevresindeki $e$ çemberidir. Onu $N$ içindeki iki diskten birinin sınırına indirebiliriz, bu yüzden (a) gereğince $q(e) = 0$'dır. Öbürü, tüpten bir kez geçen bir $f$ sınıfıdır, bu yüzden $e \cdot f = 1$'dir. $f$ eski taban elemanlarının hepsine ortogonal olacak şekilde $f$'ye eski taban elemanları ekleyin. Alıştırmanın yeni toplamında bir terim daha vardır: $q(e)q(f) = 0$. Bu yüzden Arf değişmezi aynıdır.

*İndeks 2.* Adımı $-h$ ile öbür yönde okuyun. O zaman indeksi $1$'dir. $o$ alanı $-o$ olur. $\nu$'nün yerine de $-\nu$ koyarsak çatılar sabit bir dönmeyle değişir, bu yüzden $q$ aynıdır.

Bu yüzden $S$ ve $S'$'nün Arf değişmezleri aynıdır.

(f) $\mathbb{R}^3$ içinde $U$, $u_0$'dan bir dönüş fazla yapan iki vektörlük $u$ çatısıyla yuvarlak çember olsun. O zaman $\delta(U, u) = 1$, bu yüzden $\delta_1 = 0$: $SO(3)$ içindeki $(u, \tau)$ ilmeği aşikârdır. $\mathbb{R}^3 \times \mathbb{R}^3 = \mathbb{R}^6$ içinde, her iki çarpanın $u$ vektörlerinden oluşan dört vektörlük çatıyla $S = U \times U$ simidini alın. Bu yüzden $n = 4$'tür. $n > 4$ için $n - 4$ sabit vektör ekleyin. $e = U \times \{x\}$ çemberinin normal vektörü, ikinci çarpanın $\nu = \tau(x)$ vektörüdür. $e$ boyunca ikinci çarpanın vektörleri sabittir. Bu yüzden $(v, \nu, \tau)$ ilmeği, sabit bir dönme farkıyla, $(u, \tau)$'nun görüntüsüdür ve aşikârdır. O hâlde $q(e) = 0 + 1 = 1$. Aynı şekilde $f = \{x\} \times U$ için $q(f) = 1$'dir ve $e \cdot f = 1$'dir. Arf değişmezi $q(e)q(f) = 1$'dir.

(e) gereğince bu simit $\emptyset$'ye kobordant değildir. Bu yüzden (d) gereğince tam olarak iki sınıf vardır. Arf değişmezi ayrık birleşimler için toplamsaldır ve $n \geq 4$ için $\pi_{n+2}(S^n) \cong \mathbb{Z}/2$ verir.
:::

::: solution exr:cobd-even
Program, `examples/G9/cobordism/` içindeki `TestEven` testidir.

(a) En çok iki $\pm E_8$ toplananı ve son formun bir ile üç arası kopyasıyla, 1000 matrisin imzaları şunlardır.

| imza | $-16$ | $-8$ | $0$ | $8$ | $16$ |
|---|---|---|---|---|---|
| form sayısı | 77 | 175 | 496 | 170 | 82 |

Bu yüzden $8$ modülüne göre ortaya çıkan kalan yalnızca $0$'dır. Bu formlar için cevabı biliyoruz. Bir kaydırma imzayı değiştirmez ve toplamın imzası, $E_8$ kopyalarının sayısının $8$ katı eksi $-E_8$ kopyalarının sayısının $8$ katıdır. Bu yüzden hesap @alg:cobd-signature algoritmasını test eder. Aritmetiğin bir teoremi, elemanları tam sayı, köşegeni çift ve determinantı $\pm 1$ olan *her* formun imzasını $8$'in böldüğünü söyler. Deney bunu ispatlamaz.

(b) $(\pm 1)$'in bir ile dokuz arası kopyasının toplamları için 1000 formda sekiz kalanın hepsi ortaya çıkar.

| $8$ modülüne göre kalan | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| form sayısı | 173 | 187 | 83 | 98 | 71 | 79 | 110 | 199 |

Fark köşegendedir. Bu formların determinantı da $\pm 1$'dir, ama $Q(x, x)$'in tek olduğu bir $x$ vektörleri vardır. Hiçbir taban değişikliği onu ortadan kaldırmaz.
:::

::: solution exr:cobd-lean
Üzerinde bütün $x \neq 0$ için $Q(x, x) \neq 0$ olan bir alt uzay $L$ ile yalnızca $0$'da buluşur. Bu yüzden boyutu en çok $2r - r = r$'dir. Bu, $P$ için ve $N$ için geçerlidir ve iki boyutun toplamı $2r$'dir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

theorem half_isotropic {V : Type*} [AddCommGroup V] [Module ℝ V]
    [FiniteDimensional ℝ V] (B : LinearMap.BilinForm ℝ V)
    (L P N : Submodule ℝ V) (hL : ∀ x ∈ L, ∀ y ∈ L, B x y = 0)
    (hdim : 2 * finrank ℝ L = finrank ℝ V)
    (hP : ∀ x ∈ P, x ≠ 0 → 0 < B x x) (hN : ∀ x ∈ N, x ≠ 0 → B x x < 0)
    (h : IsCompl P N) : finrank ℝ P = finrank ℝ N := by
  have small : ∀ Q : Submodule ℝ V, (∀ x ∈ Q, x ≠ 0 → B x x ≠ 0) →
      finrank ℝ L + finrank ℝ Q ≤ finrank ℝ V := by
    intro Q hQ
    have hd : Disjoint L Q := by
      rw [Submodule.disjoint_def]
      intro x hx hy
      by_contra h0
      exact hQ x hy h0 (hL x hx x hx)
    exact Submodule.finrank_add_finrank_le_of_disjoint hd
  have h1 := small P fun x hx h0 => (hP x hx h0).ne'
  have h2 := small N fun x hx h0 => (hN x hx h0).ne
  have h3 := Submodule.finrank_add_eq_of_isCompl h
  omega
```

Simetri burada kullanılmaz. Ona bir adım önce ihtiyacımız vardır: simetrik bir formun, köşegen olduğu bir tabanı vardır ve bu taban $P$ ile $N$'yi verir.
:::
