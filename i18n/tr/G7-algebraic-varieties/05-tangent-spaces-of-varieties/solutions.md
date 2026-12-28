---
title: "Çözümler"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/solutions.md
source_hash: "04077c46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tspc-opening
1. $v = (a, b)$ için $(1 + tb)^2 - (1 + ta)^3 = t(2b - 3a) + t^2(\dots)$ olur. Demek ki doğru ancak ve ancak $2b = 3a$ ise değer. Karakteristik $2$'de bu $a = 0$, karakteristik $3$'te $b = 0$'dır.
2. $-2ta + t^2(a^2 + b^2)$ elde ederiz. $\operatorname{char} k \ne 2$ ise sıfır tam olarak $a = 0$ için, yani $x = 0$ doğrusu için en az çift katlıdır. Karakteristik $2$'de polinom $(x + y)^2$'dir ve her doğrunun en az çift katlı bir sıfırı vardır.
3. $F$ doğrunun tamamında sıfırdır, dolayısıyla $t = 0$'daki sıfırın mertebesi her sayıdan büyüktür. $(0, 0, 1)$'de $ta(1 + tc) - t^2b^2$ elde ederiz, dolayısıyla teğet yönler $a = 0$ olanlardır. $(0, 0, 1)$ yönü bunlardan biridir.
:::

::: answer chk:tspc-tangent
1. İdeal $(xy)$'dir ve türevler $(y, x)$'tir. $(0, 0)$'da bunlar sıfırdır, dolayısıyla $T_pX = k^2$ olur. $(1, 0)$'da $(0, 1)$'dirler, dolayısıyla $T_pX = k \times \{ 0 \}$ olur.
2. $e_i$'ye $f \mapsto \partial f/\partial x_i(p)$ aittir. $x_1 - p_1, \dots, x_n - p_n$'nin sınıfları dual tabandır, dolayısıyla $x_i - p_i$'nin sınıfı $e_i$'ye dualdir.
3. $f$ üç eksen üzerinde sıfır olsun. O zaman $f(t, 0, 0) = 0$'dır, dolayısıyla $f$'nin $cx$ terimi yoktur ve aynı biçimde $cy$ ve $cz$ terimleri yoktur. Demek ki orijindeki teğet uzay $k^3$'tür. $\mathbb{A}^2$'nin kapalı bir alt kümesi için bütün teğet uzayların boyutu en çok $2$'dir. Bir izomorfizma bu boyutları korur.
:::

::: answer chk:tspc-differential
1. Matrisin satırları $(1, 0)$ ve $(y, x)$'tir. $x \ne 0$ için tersinirdir, çekirdek $0$'dır ve lif bir noktadır. $x = 0$ için çekirdek $\{ 0 \} \times k$'dir. Lif $x = 0$ doğrusudur ve teğet uzayı aynıdır.
2. Hayır. Böyle bir $\varphi$, bir $X \to Z$ izomorfizmasının ardından kapalı bir $Z$ alt kümesinin içerme dönüşümüdür. Birinci dönüşümün diferansiyeli bir izomorfizmadır, ikincininki ise bir içerme dönüşümüdür. Demek ki $d_p\varphi$ birebir olurdu.
3. $(E + tA)^2 = E + 2tA + t^2A^2$'dir. Demek ki diferansiyel, izi $0$ olan matrisler üzerinde $A \mapsto 2A$'dır. Karakteristik $2$'de bu $0$'dır.
:::

::: answer chk:tspc-smooth
1. $y^2 - x^3 - x$'in türevleri $-3x^2 - 1$ ve $2y$'dir. $\operatorname{char} k \ne 2$ ise tekil bir noktada $y = 0$, dolayısıyla $x = 0$ ya da $x^2 = -1$ olur. O zaman birinci türev $-1$ ya da $2$'dir ve $0$ değildir. Demek ki eğri pürüzsüzdür. Karakteristik $2$'de $x^2 = 1$, dolayısıyla $x = 1$ ve $y^2 = 0$ elde ederiz. Tek tekil nokta $(1, 0)$'dır.
2. Düzlemler pürüzsüzdür ve yalnızca orijinde kesişir, dolayısıyla @eq:tspc-sing-union gereğince $\operatorname{Sing} X = \{ 0 \}$ olur. $X$ üzerinde sıfır olan bir polinom dört eksen üzerinde sıfırdır, dolayısıyla doğrusal terimi yoktur. Bu nedenle $\dim_0 X = 2$ olduğu hâlde $\dim T_0X = 4$'tür.
3. Teğet uzaylarda da varyetelerde de boyutlar toplanır: $\dim T_{(p,q)}(X \times Y) = \dim T_pX + \dim T_qY$ ve bileşenler için @prop:vdim-product gereğince $\dim_{(p,q)}(X \times Y) = \dim_p X + \dim_q Y$ olur. $\dim T_pX - \dim_p X$ ve $\dim T_qY - \dim_q Y$ farklarının ikisi de negatif değildir. Demek ki toplamları ancak ve ancak ikisi de $0$ ise $0$'dır.
:::

::: answer chk:tspc-parameters
1. Teğet doğru $p_1v_1 + p_2v_2 = 0$'dır. $v_1$ doğrusal formu onun üzerinde ancak ve ancak $p_2 \ne 0$ ise özdeş olarak $0$ değildir. Demek ki $x - p_1$, $(1, 0)$ ve $(-1, 0)$ dışındaki her noktada bir yerel parametredir.
2. $y = u + \dots$ ile başlarız ve bunu $y = u + y^3$'e koyarız. Bu $y = u + u^3 + \dots$, sonra da $y^3 = u^3 + 3u^5 + \dots$ verir. Demek ki $T(y) = u + u^3 + 3u^5 + \dots$ olur.
3. Boyut $2 + 2 - 3 = 1$'dir ve teğet uzay, iki teğet düzlemin kesiştiği doğrudur.
:::

::: answer chk:tspc-bertini
1. $[1 : 1 : 1]$'deki türevler $(1, -2, 1)$'dir, dolayısıyla $\mathbb{T}_pX$, $x - 2y + z = 0$ doğrusudur. $X$'in noktaları $[s^2 : st : t^2]$'dir. $ax + by + cz = 0$ doğrusu $X$ ile $as^2 + bst + ct^2$'nin sıfırlarında kesişir. Ancak ve ancak $b^2 = 4ac$ ise yalnızca bir sıfır vardır. Bu doğrular teğet doğrulardır.
2. Türevler $dx^{d - 1}, dy^{d - 1}, dz^{d - 1}$'dir. $k$ içinde $d \ne 0$ ise ortak sıfırları yoktur ve form pürüzsüzdür. $p$ karakteristiği $d$'yi bölüyorsa form bir $p$'inci kuvvettir ve tekildir.
3. $o$ tepe noktası olsun. $p \ne o$ için $\mathbb{T}_pX$ teğet düzlemi $o$'yu içerir. Demek ki $o \notin H$ olan bir $H$ düzlemi, $p \in H$ olan hiçbir $\mathbb{T}_pX$'i içermez ve @prop:tspc-transversal gereğince $X \cap H$ pürüzsüzdür. İspatta $J(a)$'nın rankı her noktada $n - r$ olmalıdır. $o$'da rank $0$'dır. Demek ki minörler, *bütün* $H$ düzlemleriyle $(o, H)$ ikililerinde sıfırdır ve boyutu $3$ olan bir kapalı küme tanımlarlar. $\mathbb{T}_oX = \mathbb{P}^3$ hiçbir düzlemin içinde olmadığından $Z$ kümesinin kendisi hiçbir $(o, H)$ ikilisini içermez. Boyutu $2$'dir, ama kapalı değildir. İspat, boyutu en çok $n - 1 = 2$ olan bir kapalı küme gerektirir.
:::

::: answer chk:tspc-dual
1. Bir çarpan farkıyla formun matrisi, $a_{13} = a_{31} = 1$, $a_{22} = -2$ olan ve başka yerlerinde sıfırlar bulunan $A$'dır. $A^{-1}$'de $-2$ elemanı $-1/2$ olur. Demek ki $C^*$, $2uw - v^2/2 = 0$, yani $v^2 = 4uw$'dir. $[1 : 1 : 1]$'deki teğet doğru $[1 : -2 : 1]$'dir ve $4 = 4$'tür.
2. $X = \{ p \}$ için $\mathbb{T}_pX = \{ p \}$'dir ve $X^*$, $p$'den geçen bütün hiperdüzlemlerin kümesi, yani $\check{\mathbb{P}}^n$ içinde bir hiperdüzlemdir. $\mathbb{P}^2$ içindeki bir $X$ doğrusu için her teğet uzay $X$'tir, dolayısıyla $X^*$ tek bir noktadır.
3. Diferansiyel $(y, x)$'tir ve $W$ her karakteristikte orijindir. $q \ne 0$ üzerindeki lifler pürüzsüzdür. $0$ üzerindeki lif eksenlerin birleşimidir ve tekildir. Demek ki en büyük $V$, $\mathbb{A}^1 \setminus \{ 0 \}$'dır.
:::

::: answer chk:tspc-link-g4
1. $i \le n$ için $x_i - p_i$ fonksiyonları. Bunlar $T_pX$'in bir vektöründe sıfırsa, $B$ tersinir olduğundan vektörün öteki koordinatları da sıfırdır. Demek ki doğrusal kısımları $(T_pX)^*$'ın bir tabanıdır.
2. Gerçek bir $p$ noktasında $f_j$'leri gerçek üreteçler arasından seçebiliriz. Gerçek değişkenler için kapalı fonksiyon teoremi, $n$ gerçek koordinatlı bir harita verir. Demek ki gerçek noktaların kümesi boştur ya da boyutu $n$ olan bir manifolddur. $x^2 + y^2 + 1 = 0$ için boştur.
:::

## Alıştırmalar

::: solution exr:tspc-cone
$xy - z^3$ polinomunun $x$'e göre derecesi $1$'dir ve $y$ ile $z^3$'ün ortak çarpanı yoktur. Demek ki indirgenemezdir ve $I(X)$'i üretir. Türevleri $(y, x, -3z^2)$'dir. Orijinde sıfırdırlar ve $T_0X = k^3$ olur. $(1, 1, 1)$'de $T_pX = \{ v : v_1 + v_2 = 3v_3 \}$ elde ederiz. Karakteristik $3$'te bu $v_1 + v_2 = 0$'dır.

$(x, y, z)$'deki teğet uzay, ancak ve ancak $s \ne 0$ olmak üzere $(y, x, -3z^2) = s(1, 1, -3)$ ise aynıdır. Demek ki $x = y = s$'dir ve $X$'in denklemi $z^3 = s^2$ verir.

- $\operatorname{char} k \ne 3$ ise $z^2 = s$ de olur. O zaman $z \ne 0$ ile $z^3 = z^4$, dolayısıyla $z = 1$ ve $s = 1$ olur. Yalnızca $(1, 1, 1)$ noktasının kendisinde teğet uzay budur.
- Karakteristik $3$'te üçüncü koordinat koşul vermez. $s = t^3$ yazın. O zaman $z^3 = t^6$, dolayısıyla $z = t^2$ olur. Noktalar $t \ne 0$ olmak üzere $(t^3, t^3, t^2)$'dir; bu, $X$ üzerinde bütün bir eğridir.
:::

::: solution exr:tspc-singular-cubic
$x^3 - 3x + 2 = (x - 1)^2(x + 2)$'dir. Derecesi tek sayı olduğundan bu, $k[x]$ içinde bir kare değildir. Demek ki $f = y^2 - x^3 + 3x - 2$ indirgenemezdir ve eğrinin idealini üretir. Türevleri $-3x^2 + 3$ ve $2y$'dir.

*Karakteristik $2$ ya da $3$ değildir.* Burada $y = 0$ ve $x = \pm 1$'dir. $x = -1$ için sağ taraf $4 \ne 0$'dır. Demek ki tek tekil nokta $(1, 0)$'dır.

*Karakteristik $3$.* Birinci türev $0$'dır ve $y = 0$'dır. $2 = -1$ olduğundan sağ taraf $(x - 1)^3$'tür. Demek ki $x = 1$'dir.

*Karakteristik $2$.* İkinci türev $0$'dır. Birincisi $x^2 = 1$, dolayısıyla $x = 1$, sonra da $y^2 = 0$ verir. Bütün durumlarda tekil nokta $(1, 0)$'dır.

$x = 1 + u$ ile denklem $y^2 = u^2(u + 3)$'tür. $\operatorname{char} k \ne 2, 3$ ise en düşük dereceli terimler $y^2 - 3u^2$'dir; bu, iki farklı doğrusal formun çarpımıdır. Bu bir düğümdür. Karakteristik $3$'te $y^2 = u^3$ sivri noktalı eğrisini elde ederiz. Karakteristik $2$'de $y^2 = u^3 + u^2$, yani $(y - u)^2 = u^3$ elde ederiz; bu da sivri noktalı bir eğridir.
:::

::: solution exr:tspc-umbrella
$F = x^2w - y^2z$ olsun. $w$'ye göre derecesi $1$'dir ve $x^2$ ile $y^2z$'nin ortak çarpanı yoktur. Demek ki $F$ indirgenemezdir ve yüzeyin tekil noktaları $F$'nin ve türevlerinin ortak sıfırlarıdır. $x, y, z, w$'ye göre türevler şunlardır:
$$ 2xw , \quad -2yz , \quad -y^2 , \quad x^2 . $$
Son ikisi $x = y = 0$ verir. O zaman ötekiler de sıfırdır ve $F = 0$'dır. Demek ki tekil noktalar kümesi her karakteristikte $x = y = 0$ doğrusudur.
:::

::: solution exr:tspc-cusp-map
@eq:tspc-jacobian gereğince $d_t\varphi$, $(2t, 3t^2)$ sütunudur. $t \ne 0$ olsun. Karakteristik $2$'de ikinci eleman, öteki bütün karakteristiklerde birinci eleman $0$ değildir. Demek ki $d_t\varphi$ birebirdir. Aynı nedenle, $y^2 - x^3$ denkleminin $(t^2, t^3)$'teki $(-3x^2, 2y)$ türevlerinin ikisi birden $0$ değildir. Demek ki $T_{\varphi(t)}C$'nin boyutu $1$'dir ve $d_t\varphi$ bir izomorfizmadır.

$t = 0$ için diferansiyel $0$'dır, dolayısıyla birebir değildir. $T_{(0,0)}C = k^2$ olduğundan örten değildir.
:::

::: solution exr:tspc-product
Teğet uzaylar yalnızca afin komşuluklara bağlıdır. Demek ki $X \subseteq \mathbb{A}^m$ ve $Y \subseteq \mathbb{A}^n$ afin olsun. @eq:tspc-jacobian gereğince izdüşümlerin diferansiyelleri, $k^{m + n}$'den $k^m$'ye ve $k^n$'ye koordinat izdüşümleridir. Demek ki önermenin dönüşümü $(v, w) \mapsto (v, w)$'dir. Birebirdir ve $v \in T_pX$, $w \in T_qY$ olan her $(v, w)$ ikilisinin $T = T_{(p,q)}(X \times Y)$'nin içinde olduğunu göstermeliyiz.

$X \to X \times Y$, $x \mapsto (x, q)$ morfizmasının diferansiyeli $v \mapsto (v, 0)$'dır. Demek ki $(v, 0) \in T$ olur. Aynı biçimde $y \mapsto (p, y)$, $(0, w) \in T$ verir. $T$ bir vektör uzayı olduğundan $(v, w) \in T$ olur.
:::

::: solution exr:tspc-chain
$q = \varphi(p)$ ve $u = \psi(q)$ olsun. Fonksiyonlar için $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$'dır. Demek ki indüklenen dönüşümler şunun üzerinde aynı kuralı sağlar:
$$ \mathfrak{m}_u/\mathfrak{m}_u^2 \to \mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2 . $$
Dual dönüşümler bir bileşkenin sırasını tersine çevirir ve bu, zincir kuralını verir. Türetmelerle söylersek $D \circ (\psi \circ \varphi)^* = (D \circ \varphi^*) \circ \psi^*$'dır.

Birim dönüşümün geri çekmesi birim dönüşümdür, dolayısıyla diferansiyeli birim dönüşümdür. $\varphi$'nin ters morfizması $\psi$ ise $d_q\psi \circ d_p\varphi$ ve $d_p\varphi \circ d_q\psi$ birim dönüşümlerdir. $\varphi$ sabit ise $q$'da sıfır olan bir fonksiyonun geri çekmesi $0$'dır. Demek ki $\varphi^*$, $\mathfrak{m}_q$ üzerinde $0$'dır ve $d_p\varphi = 0$ olur.
:::

::: solution exr:tspc-orthogonal
1. $(E + tA)^{\mathsf{T}}(E + tA) - E = t(A^{\mathsf{T}} + A) + t^2A^{\mathsf{T}}A$'dır. Demek ki $n^2$ denklemin $E$'deki doğrusal kısımları $A^{\mathsf{T}} + A$'nın elemanlarıdır. Bu nedenle $T_E\mathrm{O}_n(k)$, $A^{\mathsf{T}} = -A$ olan matrislerin uzayının içindedir. $2 \ne 0$ olduğundan bunların köşegeni $0$'dır ve köşegenin üstündeki elemanlar serbesttir. Demek ki bu uzayın boyutu $n(n - 1)/2$'dir.

   $A^{\mathsf{T}}A - E$ matrisi simetriktir. Demek ki $\mathrm{O}_n(k)$, $\mathbb{A}^{n^2}$ içinde $n(n + 1)/2$ denklemle verilir ve @cor:vdim-many-equations gereğince her bileşenin boyutu en az $n^2 - n(n + 1)/2 = n(n - 1)/2$'dir. @eq:tspc-dim-bound ile şunu elde ederiz:
   $$ \frac{n(n - 1)}{2} \le \dim_E \mathrm{O}_n(k) \le \dim T_E\mathrm{O}_n(k) \le \frac{n(n - 1)}{2} . $$
   Demek ki hepsi eşittir ve $E$ bir pürüzsüz noktadır.
2. Burada $a^2 - 1 = (a - 1)^2$ olduğundan $\mathrm{O}_1(k) = \{ a : a^2 = 1 \} = \{ 1 \}$'dir. Teğet uzayı $0$'dır. Ama her $1 \times 1$ matris $A^{\mathsf{T}} = -A$ eşitliğini sağlar. $a^2 - 1$ denklemi $(a - 1)$ idealini üretmez.
:::

::: solution exr:tspc-linear-space
Koordinatları, $\Lambda$ doğrusal alt uzayı $x_{m + 1} = \dots = x_n = 0$ ile verilecek biçimde seçeriz. $F \ne 0$ olduğundan $m < n$'dir. $F$, $\Lambda$ üzerinde sıfır olduğundan $F$'nin her tek terimlisi $x_{m + 1}, \dots, x_n$ değişkenlerinden birini içerir. Demek ki, $0$ ya da derecesi $d - 1 \ge 1$ olan formlar olan $G_i$ polinomlarıyla $F = \sum_{i > m} x_iG_i$ olur. $\Lambda$'nın noktalarında $F = 0$'dır ve şunlar geçerlidir:
$$ \frac{\partial F}{\partial x_j} = 0 \ \text{ şunlar için: } j \le m , \qquad \frac{\partial F}{\partial x_i} = G_i \ \text{ şunlar için: } i > m . $$
$n - m \le m$ olduğundan, $\Lambda \cong \mathbb{P}^m$ üzerinde $n - m$ tane $G_i$ polinomunun @cor:vdim-many-equations gereğince bir ortak sıfırı vardır. Bu noktada $F$ ve bütün türevleri sıfırdır.

$X \subseteq \mathbb{P}^3$, bütün bileşenlerinin boyutu $2$ olan pürüzsüz bir yüzey olsun. O zaman tek bir $F$ formu için $I(X) = (F)$'dir (@exr:vdim-codimension-one). Bu $F$'nin katlı çarpanı yoktur, dolayısıyla bir pürüzsüz formdur (@prop:tspc-smooth-form). Burada $n = 3$'tür. Bir düzlem için $m = 2 \ge 3/2$'dir. Demek ki $X$ bir düzlem içeriyorsa $\deg F = 1$'dir ve $X$ bu düzlemdir.
:::

::: solution exr:tspc-euler
1. Türevlerin bir $a$ ortak sıfırında @eq:tspc-euler, $d \cdot F(a) = 0$ verir. $k$ içinde $d \ne 0$ olduğundan $F(a) = 0$'dır. Demek ki $F$, $[a]$'da tekildir. Karşıtı tanımdır.
2. $k$ içinde $d = 0$ olduğundan türevler $z^{d - 1}$, $-y^{d - 2}z$ ve $y^{d - 1} - z^{d - 2}x$'tir. Birincisi $z = 0$ verir. $d \ge 3$ olduğundan üçüncüsü $y = 0$ verir. Demek ki tek ortak sıfır $[1 : 0 : 0]$'dır ve formun oradaki değeri $1$'dir. Demek ki bu bir pürüzsüz formdur.
3. $q = [a]$ ve $e = d/p$ olsun. $G^p$'nin türevleri $pG^{p - 1} \, \partial G/\partial x_j = 0$'dır. Demek ki $F + G^p$ ile $F$'nin türevleri aynıdır ve yalnızca $G(a)^p = -F(a)$ gerekir. $F(a) = 0$ ise, $a$'da sıfır olan bir $\ell \ne 0$ doğrusal formuyla $G = \ell^e$ alın. Aksi hâlde $\ell(a) = 1$ olan bir $\ell$ doğrusal formu ve $c^p = -F(a)$ olan bir $c \in k$ alın ve $G = c\ell^e$ koyun.
:::

::: solution exr:tspc-one-equation
$A = \mathcal{O}_{\mathbb{A}^n,p}$, maksimal ideali $\mathfrak{m}$ ve $I = I(X)A$ olsun. O zaman $\mathcal{O}_{X,p} = A/I$'dır ve $A$, boyutu $n$ olan bir düzenli yerel halkadır (A7, @prop:rlr-polynomial-local). $\mathbb{A}^n$ için @thm:tspc-cotangent gereğince, $f(p) = 0$ olan bir $f$ polinomu için ancak ve ancak $d_pf = 0$ ise $f \in \mathfrak{m}^2$'dir.

*2'den 1'e.* $f \notin \mathfrak{m}^2$ olmak üzere $\mathcal{O}_{X,p} = A/(f)$'dir. A7, @cor:rlr-hypersurface gereğince bu halka düzenlidir. $A$ bir tamlık bölgesi ve $f \ne 0$ olduğundan boyutu $n - 1$'dir. Demek ki $p$ pürüzsüzdür ve $\dim_p X = n - 1$'dir.

*1'den 2'ye.* $A/I$ halkası düzenlidir ve boyutu $n - 1$'dir. A7, @prop:rlr-quotient önermesinin 2. maddesi gereğince $I$, bir düzenli parametre sisteminin bir $u_1, \dots, u_i$ kısmıyla üretilir. 1\. madde gereğince $A/I$'nın boyutu $n - i$'dir. Demek ki $i = 1$'dir ve $u_1 \notin \mathfrak{m}^2$ olmak üzere $I = (u_1)$'dir. $I$'nın bir elemanı, $f \in I(X)$ ve $h(p) \ne 0$ olmak üzere $f/h$ biçimindedir. $u_1 = f/h$ olsun. $h$, $A$'nın bir tersinir elemanı olduğundan $f$ de $I$'yı üretir ve $f \notin \mathfrak{m}^2$'dir. Demek ki $d_pf \ne 0$ olur.
:::

::: solution exr:tspc-determinantal
*Rank en çok $r - 1$.* $A \in M_{r - 1}$ olsun. $tE_{ij}$'nin rankı en çok $1$ olduğundan $A + tE_{ij}$ matrisinin rankı her $t$ için en çok $r$'dir. Demek ki her $f \in I(M_r)$, bütün $t$'ler için $f(A + tE_{ij}) = 0$ eşitliğini sağlar ve $d_Af(E_{ij}) = 0$ olur. Bu nedenle $T_AM_r$ bütün $E_{ij}$'leri içerir ve boyutu $mn$ olan uzayın tamamıdır. Ama @prop:vdim-determinantal gereğince $mn - \dim M_r = (m - r)(n - r) > 0$'dır. Demek ki $A$ tekildir.

*Rank $r$.* $M_r \setminus M_{r - 1}$ kümesi $M_r$ içinde açıktır ve boş değildir. @thm:tspc-smooth-dense gereğince $M_r$'nin bir $A_0$ pürüzsüz noktasını içerir. Rankı $r$ olan başka her $A$ matrisi için $A = gA_0h$ olan $g$ ve $h$ tersinir matrisleri vardır. $B \mapsto gBh$ dönüşümü, $A_0$'ı $A$'ya götüren bir $M_r \to M_r$ izomorfizmasıdır. Demek ki $A$ bir pürüzsüz noktadır.
:::

::: solution exr:tspc-finite-iso
İfade $Y$ üzerinde yereldir. Demek ki $Y$ afin, $A = k[Y]$ ve $B = k[X]$, $A$ üzerinde sonlu bir cebir olsun. $\varphi$ örten olduğundan $\varphi^* : A \to B$ birebirdir ve $A$'yı $B$'nin bir alt halkası olarak görürüz. $A = B$ olduğunu gösterelim. $q \in Y$, maksimal ideali $\mathfrak{n} \subseteq A$ olsun ve $p$, $q$ üzerindeki nokta olsun.

*$B$'nin yerelleştirmesi.* $B_{\mathfrak{n}}$, $B$ halkasının, paydaları $A \setminus \mathfrak{n}$ içinde olan hâli olsun. Bu, $A_{\mathfrak{n}} = \mathcal{O}_{Y,q}$ yerel halkası üzerinde sonlu bir cebirdir. Demek ki maksimal ideallerinin her birinin $A_{\mathfrak{n}}$ ile kesişimi maksimal idealdir (A7, @prop:intx-field). Bu idealler $X$'in $q$ üzerindeki noktalarına aittir ve yalnızca $p$ vardır. Demek ki $B_{\mathfrak{n}}$ yereldir ve $\mathcal{O}_{X,p}$'dir.

*İki kez Nakayama.* $d_p\varphi$ birebir olduğundan $\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$ dual dönüşümü örtendir. Demek ki $\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p} + \mathfrak{m}_p^2$ olur. $\mathfrak{m}_p$ $\mathcal{O}_{X,p}$-modülü için Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p}$ elde ederiz. $\mathcal{O}_{X,p} = k + \mathfrak{m}_p$ olduğundan bu, $\mathcal{O}_{X,p} = \mathcal{O}_{Y,q} + \mathfrak{m}_q\mathcal{O}_{X,p}$ verir. Şimdi $\mathcal{O}_{X,p}$, $\mathcal{O}_{Y,q}$ üzerinde sonlu üreteçli bir modüldür. Nakayama lemmasının ikinci bir kullanımı $\mathcal{O}_{X,p} = \mathcal{O}_{Y,q}$ verir.

Demek ki $A \to B$ içerme dönüşümü, $A$'nın her maksimal idealindeki yerelleştirmeden sonra örten olur. A7, @prop:lclz-exact-local gereğince örtendir. Bu nedenle $A = B$'dir ve $\varphi$, $Y$ üzerinde bir izomorfizmadır.

Sivri noktalı eğrinin üzerine giden dönüşüm birebir örten ve sonludur, ama $t = 0$'daki diferansiyeli $0$'dır.
:::

::: solution exr:tspc-group
$g, h \in G$ ve $c = hg^{-1}$ olsun. $x \mapsto cx$ dönüşümü, $x \mapsto (c, x)$'in ardından çarpma olduğundan bir morfizmadır. Tersi $x \mapsto c^{-1}x$'tir. Demek ki bir $G \to G$ izomorfizmasıdır ve $g$'yi $h$'ye götürür. @thm:tspc-smooth-dense gereğince $G$'nin bir pürüzsüz noktası vardır. Demek ki bütün noktalar pürüzsüzdür.

@prop:tspc-one-component gereğince her nokta yalnızca bir bileşen üzerindedir, dolayısıyla bileşenler ayrıktır. İzomorfizma, $g$'den geçen bileşeni $h$'den geçen bileşene götürür. Demek ki bu ikisinin boyutu aynıdır.
:::

::: solution exr:tspc-pencil
@cor:vdim-many-equations gereğince $X$ boş değildir ve her bileşenin boyutu en az $n - 2$'dir. $p = [v] \in X$ olsun. $v$'deki iki türev satırı $(2v_i)$ ve $(2a_iv_i)$'dir. Bunların doğrusal bağımlı olduğunu varsayın. O zaman, ikisi birden $0$ olmayan ve bütün $i$'ler için $(\lambda + \mu a_i)v_i = 0$ olan $\lambda$ ve $\mu$ vardır. $\mu = 0$ ise $v = 0$ olur, bu yanlıştır. $\mu \ne 0$ ise, $a_i$'ler farklı olduğundan en çok bir $i$ için $\lambda + \mu a_i = 0$ olur. Demek ki yalnız bir $v_i$, $0$ değildir. Bu, $\sum v_i^2 = 0$ ile çelişir. Bu nedenle satırlar bağımsızdır ve $\dim \mathbb{T}_pX \le n - 2$ olur. @eq:tspc-dim-bound ve alt sınır gereğince $\dim_p X = n - 2 = \dim \mathbb{T}_pX$ olur. Demek ki $X$ pürüzsüzdür ve saf boyutu $n - 2$'dir.

Şimdi $n = 3$, $a_0 = a_1$ ve $i = 2, 3$ için $b_i = a_i - a_0 \ne 0$ olsun. $X$ üzerinde $b_2x_2^2 + b_3x_3^2 = 0$'dır. Bu, $c^2 = -b_3/b_2 \ne 0$ olmak üzere $x_2 = \pm cx_3$ düzlemlerinin birleşimidir. Düzlemlerin her birinde, $x_0, x_1, x_3$ koordinatlarıyla, birinci denklem $x_0^2 + x_1^2 + (c^2 + 1)x_3^2 = 0$'dır. $a_2 \ne a_3$ olduğundan burada $c^2 + 1 \ne 0$'dır. Demek ki $X$, farklı düzlemlerdeki iki pürüzsüz koniğin birleşimidir. İkisi de, $\mathrm{i}^2 = -1$ olmak üzere $[1 : \pm\mathrm{i} : 0 : 0]$ noktalarını içerir. @prop:tspc-one-component gereğince bu noktalar $X$ üzerinde tekildir.
:::

::: solution exr:tspc-biduality
$r = \dim X$ ve $X_0$, $X$'in pürüzsüz noktalarının kümesi olsun ve şunları koyun:
$$ C = \{ (p, H) : p \in X_0 , \ \mathbb{T}_pX \subseteq H \} , \qquad C_X = \overline{C} . $$

1. @thm:tspc-bertini teoreminin ispatındaki gibi, $J(a)$'nın $X_0$ üzerindeki rankı $n - r$ olduğundan $C$, $X_0 \times \check{\mathbb{P}}^n$ içinde kapalıdır. @thm:mrat-complete gereğince $C \to X_0$ izdüşümü kapalı kümeleri kapalı kümelere götürür. Lifleri, boyutu $n - r - 1 \ge 0$ olan doğrusal uzaylardır. @thm:vdim-irreducible gereğince $C$ indirgenemezdir ve $\dim C = r + (n - r - 1) = n - 1$'dir. Aynısı kapanışı için geçerlidir. $C_X$'in $\check{\mathbb{P}}^n$ içindeki görüntüsü kapalıdır ve $C$'nin görüntüsü onun içinde yoğundur. Demek ki bu görüntü $X^*$'dır.
2. Baskın $C \to X^*$ morfizması için @lem:tspc-generic-surjective gereğince, her $c = (p, H) \in C'$ noktasında üç özelliği olan, boş olmayan bir $C' \subseteq C$ açık kümesi vardır. $c$ noktası $C$ üzerinde pürüzsüzdür, $H$, $X^*$ üzerinde pürüzsüzdür ve $T_cC \to T_HX^*$ örtendir.

   $p = [a]$ ve $h$, $H$'nin katsayı vektörü olsun. $a_i \ne 0$ ve $h_j \ne 0$ olan $i$ ve $j$ seçin. $a_i = 1$ ve $h_j = 1$ olduğunu varsayabiliriz ve $x_i = 1$ ile $y_j = 1$ haritalarında çalışırız. Orada $C$, $k^{n + 1}$ içindeki vektörlerin $(x, y)$ ikililerinden oluşur ve $\sum_l x_ly_l$ fonksiyonu $C$ üzerinde sıfırdır. Demek ki $C$'nin $c$'deki bir $(v, w)$ teğet vektörü şunu sağlar:
   $$ \sum_l h_lv_l + \sum_l a_lw_l = 0 . $$
   Burada $v$, haritada $X$'in $p$'deki bir teğet vektörüdür. @lem:tspc-chart gereğince $[a + v]$ noktası $\mathbb{T}_pX \subseteq H$'nin içindedir. $p \in H$ de olduğundan $\sum_l h_lv_l = 0$ olur. Demek ki $\sum_l a_lw_l = 0$'dır. Örtenlik gereğince bu, her $w \in T_HX^*$ için geçerlidir. $\sum_l a_lh_l = 0$ da olduğundan @lem:tspc-chart, $\mathbb{T}_HX^*$'ın $\check{\mathbb{P}}^n$'nin $\sum_l a_ly_l = 0$ hiperdüzleminin içinde olduğunu gösterir. Bu, $p \in H'$ olan bütün $H'$'lerin kümesidir.
3. $X^*$ varyetesi $C_X$'in görüntüsü olarak indirgenemezdir ve boyutu en çok $n - 1$'dir. Demek ki 1. madde $X^*$ için geçerlidir ve $C_{X^*}$ indirgenemezdir, boyutu $n - 1$'dir. 2\. madde gereğince bütün $(p, H) \in C'$ için $(H, p) \in C_{X^*}$ olur. $C'$ kümesi $C_X$ içinde yoğundur. Demek ki çarpanlar yer değiştirdikten sonra $C_X \subseteq C_{X^*}$ olur. İkisi de indirgenemez ve kapalıdır ve boyutları aynıdır, dolayısıyla eşittirler (@exr:vdim-proper-subset). $C_X$'in $\mathbb{P}^n$ içindeki görüntüsü kapalıdır ve $X_0$'ı içerir, dolayısıyla $X$'tir. $C_{X^*}$'ın $\mathbb{P}^n$ içindeki görüntüsü 1. madde gereğince $X^{**}$'dır. Bu nedenle $X^{**} = X$ olur.
:::

::: solution exr:tspc-kleiman
$r = \dim X$, $s = \dim Y$ ve $m = \dim G = (n + 1)^2$ olsun. $\mu : G \times X \to \mathbb{P}^n$, $\mu(g, x) = gx$'i ve $W = \mu^{-1}(Y)$'yi ele alın.

*$\mu$'nün diferansiyeli.* $x = [a]$'yı sabit tutun. $\omega : G \to \mathbb{P}^n$, $g \mapsto gx$ dönüşümü, $g \mapsto ga \in k^{n + 1} \setminus \{ 0 \}$'ın ardından $b \mapsto [b]$'dir. Birincinin diferansiyeli $A \mapsto Aa$'dır ve $k^{n + 1}$ üzerine örtendir. İkincinin her noktanın yakınında bir sağ tersi vardır: $U_i$ üzerinde $i$'inci koordinatının değeri sabit bir $c \ne 0$ olan vektörü alın. Zincir kuralı gereğince diferansiyeli örtendir. Demek ki $d_g\omega$ örtendir. @prop:tspc-product ve doğrusallık gereğince şu geçerlidir:
$$ d_{(g,x)}\mu(\alpha, v) = d_g\omega(\alpha) + d_xg(v) \qquad (\alpha \in T_gG , \ v \in T_xX) , $$
burada $g$, $\mathbb{P}^n$'nin $x \mapsto gx$ dönüşümünü de gösterir.

*$W$ pürüzsüzdür.* $(g, x) \in W$ ve $y = gx$ olsun. $\dim T_yY = s$ olduğundan $y$'nin yakınında, $Y$ üzerinde sıfır olan ve $y$'deki doğrusal kısımları bağımsız olan $f_1, \dots, f_{n - s}$ regüler fonksiyonları vardır. Bunların sıfır kümesi $Y$'yi içerir ve $y$'deki teğet uzayının boyutu en çok $s$'dir. @eq:tspc-dim-bound gereğince bu küme $y$'de pürüzsüzdür ve boyutu $s$'dir, @prop:tspc-one-component gereğince de $y$'nin yakınında $Y$'ye eşittir. Demek ki $(g, x)$'in yakınında $W$ kümesi, $G \times X$ üzerindeki $n - s$ tane $\mu^*f_j$ fonksiyonunun sıfır kümesidir. @cor:vdim-many-equations gereğince bileşenlerinin boyutu en az $m + r - n + s$'dir. $d\mu$ örten olduğundan $d_yf_j \circ d\mu$ doğrusal kısımları bağımsızdır. Bunların ortak çekirdeği, boyutu $m + r - n + s$ olan $K = d\mu^{-1}(T_yY)$'dir. $T_{(g,x)}W$'yi içerir. Demek ki $W$, $(g, x)$'te pürüzsüzdür ve $T_{(g,x)}W = K$ olur.

*Genel $g$.* $W = \emptyset$ ise $V = G$ alın. Değilse $W_1, \dots, W_l$, $W$'nin bileşenleri olsun. @prop:tspc-one-component gereğince ayrıktırlar, dolayısıyla her biri $W$ içinde açıktır ve pürüzsüzdür. $W_i \to G$ baskın değilse $V_i$, görüntüsünün kapanışının tümleyeni olsun. Baskınsa $V_i$, @thm:tspc-generic-smooth teoremindeki açık küme olsun. $V = V_1 \cap \dots \cap V_l$ koyun.

$g \in V$ ve $y = gx$, $gX$ ile $Y$'nin bir ortak noktası olsun. O zaman $(g, x)$, $G$'ye baskın olan bir $W_i$ bileşeni üzerindedir ve $T_{(g,x)}W \to T_gG$ örtendir. Demek ki her $\alpha \in T_gG$ için $(\alpha, v) \in K$, yani $d_g\omega(\alpha) + d_xg(v) \in T_yY$ olan bir $v \in T_xX$ vektörü vardır. $d_xg(v) \in T_y(gX)$ olduğundan $d_g\omega(\alpha) \in T_y(gX) + T_yY$ elde ederiz. Sol taraf $T_y\mathbb{P}^n$'nin tamamını dolaşır. Demek ki $T_y(gX) + T_yY = T_y\mathbb{P}^n$ olur. $gX$ varyetesi $X$'e izomorf olduğundan pürüzsüzdür. Demek ki $gX$ ve $Y$, $y$'de transversal kesişir.
:::

::: solution exr:tspc-cubic-count
1. *$F$'nin katlı bir çarpanı vardır.* O zaman cebirsel kapanış üzerindeki $L$ ve $M$ doğrusal formlarıyla $F = L^2M$ olur. Katsayılar üzerindeki $a \mapsto a^q$ Frobenius dönüşümü $F$'yi korur. Tek türlü çarpanlama gereğince $L$'yi bir sabit çarpan farkıyla korur. $L$'nin bir katsayısı $1$ ise $L$'yi korur, dolayısıyla $L$'nin katsayıları $\mathbb{F}_q$ içindedir. $V(L)$ doğrusunun $\mathbb{F}_q$ üzerinde noktaları vardır ve $F$ orada tekildir.

   *$F$'nin katlı çarpanı yoktur.* $F$ indirgenemezse en çok bir tekil noktası vardır. İki tekil noktadan geçen doğru, derecesi $3$ olan eğriyle iki çift katlı sıfırda kesişirdi, dolayısıyla bir bileşen olurdu. $F$ bir doğrusal form ile indirgenemez bir kuadratik formun çarpımı ise tekil noktalar bir doğru ile pürüzsüz bir koniğin ortak noktalarıdır ve en çok iki tanedir. $F$ üç doğrusal formun çarpımı ise tekil noktalar doğrulardan ikisinin ortak noktalarıdır ve en çok üç tanedir. Demek ki tekil noktaların sayısı $1$, $2$ ya da $3$'tür. $[x : y : z] \mapsto [x^q : y^q : z^q]$ Frobenius dönüşümü bunları permüte eder. Demek ki bir $e \le 3$ için onun $e$'inci kuvveti bunlardan birini sabit bırakır. Bu noktanın koordinatları $\mathbb{F}_{q^e}$ içindedir.
2. 1\. madde gereğince noktaları üç cisim üzerinde test etmek yeter. Program (bu bölümün dosyasındaki `Cubics`) bunu her form için yapar.

| $q$ | formlar | pürüzsüz | tekil | tekil olanların payı |
| --- | --- | --- | --- | --- |
| $2$ | $1023$ | $336$ | $687$ | $0.672$ |
| $3$ | $29524$ | $16848$ | $12676$ | $0.429$ |

@prop:tspc-general-hypersurface gereğince tekil formlar $\mathbb{P}^9$ içinde indirgenemez bir hiperyüzeydir, dolayısıyla büyük $q$ için pay $1/q$'ya yakındır (@sec:vdim-computing). $q = 2$ ve $q = 3$ için pay $1/q$'dan hâlâ $0.17$ ve $0.10$ kadar büyüktür. Pürüzsüz formların sayıları $2 \cdot 168$ ve $3 \cdot 5616$'dır. Burada $168$ ve $5616$, $q = 2$ ve $q = 3$ için $\mathrm{PGL}_3(\mathbb{F}_q)$ gruplarının mertebeleridir.
:::

::: solution exr:tspc-fermat-lean
`key` gereğince $x_i$'ye göre türevin $v$'deki değeri $3v_i^2$'dir. $3 \ne 0$ olduğundan bu, ancak ve ancak $v_i = 0$ ise $0$'dır.

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  have key : ∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 3 * v i ^ 2 := by
    intro i
    simp [Derivation.leibniz_pow, pderiv_X, Pi.single_apply]
  simp only [key]
  simp [h3, funext_iff]
```
:::
