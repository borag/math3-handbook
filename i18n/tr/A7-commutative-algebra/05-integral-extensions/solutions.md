---
title: "Çözümler"
source: content/A7-commutative-algebra/05-integral-extensions/solutions.md
source_hash: "9aa65a6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:intx-opening
1. @eq:intx-omega gereğince $\omega^3 = \omega^2 - \omega = -1$ olur. O zaman $\omega^5 = \omega^3 \omega^2 = -(\omega - 1) = 1 - \omega$ olur.
2. $x^2 - x - 1$, çünkü $\bigl((1 + \sqrt 5)/2\bigr)^2 = (3 + \sqrt 5)/2 = (1 + \sqrt 5)/2 + 1$ olur.
3. $N(2 + \omega) = 4 + 2 + 1 = 7$ olur ve eşleniği $2 + \bar\omega = 3 - \omega$'dır. Gerçekten $(2 + \omega)(3 - \omega) = 6 + \omega - \omega^2 = 7$ olur.
:::

::: answer chk:intx-integral
1. Burada $i \cdot 1 = i$ ve $i \cdot i = -1$, dolayısıyla $P = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ve $\det(xI_2 - P) = x^2 + 1$ olur. Hile $i^2 + 1 = 0$'ı geri verir.
2. Halka olarak onu $\tfrac12$ üretir. $\mathbb{Z}[\tfrac12]$'nin sonlu sayıda elemanının ortak bir $2^N$ paydası vardır, dolayısıyla $\mathbb{Z}$-gergileri $2^{-N-1}$'i içermez.
3. @eq:intx-integral-equation eşitliğini $a^n$ ile çarpmak $(ab)^n + a a_1 (ab)^{n-1} + \dots + a^n a_n = 0$ verir. $a + b$ için $f(x - a)$ polinomu, $A$ üzerinde derecesi $n$ olan monik bir polinomdur ve $a + b$ onun bir köküdür.
:::

::: answer chk:intx-closure
1. $(3 + \sqrt{-7})/2$ için $t = 3$ ve $n = (9 + 7)/4 = 4$'tür, dolayısıyla tamdır, $x^2 - 3x + 4$'ün bir köküdür. $(1 + \sqrt{-7})/4$ için $t = \tfrac12$'dir, dolayısıyla tam değildir.
2. $3 \equiv 3$ ve $-6 \equiv 2 \pmod 4$, dolayısıyla $\mathbb{Z}[\sqrt 3]$ ve $\mathbb{Z}[\sqrt{-6}]$ tam kapalıdır. $13 \equiv 1 \pmod 4$, dolayısıyla $\mathbb{Z}[\sqrt{13}]$'te $(1 + \sqrt{13})/2$ eksiktir.
3. $S = \mathbb{Z} \setminus p\mathbb{Z}$ olsun. $\mathbb{Z}[\sqrt{-3}]$'ün $\mathbb{Q}(\sqrt{-3})$ içindeki tam kapanışı @prop:intx-quadratic gereğince $\mathbb{Z}[\omega]$'dır. @prop:intx-normal-local önermesinin 1. maddesi gereğince $S^{-1}\mathbb{Z}[\sqrt{-3}]$'ün $\mathbb{Q}(\sqrt{-3})$ içindeki tam kapanışı $S^{-1}\mathbb{Z}[\omega]$'dır. $p = 3$ için $2 \in S$ olur ve $\omega = (1 + \sqrt{-3})/2$, $S^{-1}\mathbb{Z}[\sqrt{-3}]$'ün içindedir, dolayısıyla iki halka örtüşür. $p = 2$ için $S^{-1}\mathbb{Z}[\sqrt{-3}]$'ün her elemanı, $s$ tek sayı olmak üzere $(a + b\sqrt{-3})/s$'dir ve $\omega$ bu biçimde değildir.
:::

::: answer chk:intx-going-up
1. $\mathbb{Z}[\sqrt{-5}]/(2) \cong \mathbb{F}_2[x]/(x^2 + 1) = \mathbb{F}_2[x]/((x + 1)^2)$'nin yalnız bir asalı vardır. Demek ki $2$'nin üstündeki biricik asal $(2, 1 + \sqrt{-5})$'tir ve karşılaştırılamazlık için kontrol edilecek bir şey yoktur.
2. $(x - 1, y - 1)$ ve $(x - 1, y + 1)$; bunlar, $x = y^2$ parabolünün $x = 1$ üzerindeki iki noktasıdır.
3. $\tfrac12$ tam olmadığından $\mathbb{Q}$, $\mathbb{Z}$ üzerinde tam değildir. Ayrıca $\dim \mathbb{Q} = 0 \ne 1 = \dim \mathbb{Z}$ olur.
:::

::: answer chk:intx-going-down
1. $(5)$'in üstündeki asallar $(2 + i)$ ve $(2 - i)$'dir. $(5)$'in üstündeki bir asal $5 = (2 + i)(2 - i)$'yi içerir, dolayısıyla $2 + i$'yi ya da $2 - i$'yi içerir. $(2 + i)$ de $(2 - i)$ de $(5)$'in üstünde bulunur, dolayısıyla @prop:intx-incomparability gereğince asal bunlardan biridir. $(x - 2, 2 - i)$ modülünde $i \equiv 2$, dolayısıyla $\mathbb{F}_5$ içinde $2 + i \equiv 4 \not\equiv 0$ olur. Yalnızca $(2 - i)$ onun içindedir.
2. $B$ tamlık bölgesinde $as = 0$ ise $a = 0$ ya da $s = 0$ olur. Ama $0 \in \mathfrak{p}'$ ve $0 \in \mathfrak{q}$ olur.
3. Evet. $\mathbb{Z}$ tabanı tam kapalıdır ve $\mathbb{Z}[\sqrt{-3}]$ bir tamlık bölgesidir. Kendisinin tam kapalı olması gerekmez. Doğrudan: $(p)$'nin üstündeki herhangi bir $\mathfrak{q}$, $(0)$'ın üstünde bulunan $(0)$'ı içerir.
:::

::: answer chk:intx-gaussian
1. $x^2 + 1$'in $13$ modülündeki kökleri $5$ ve $8$'dir. O zaman $3 + 2 \cdot 5 = 13$ ve $N(3 + 2i) = 13$ olduğundan $(13, i - 5) = (3 + 2i)$ olur. Aynı şekilde $(13, i - 8) = (13, i + 5) = (3 - 2i)$ olur.
2. $(3) = IJ$ olduğunu varsayalım. $(3)$ ideali asaldır ve $IJ$'yi içerir, dolayısıyla diyelim ki $I$'yı içerir. Ayrıca $(3) = IJ \subseteq I$, dolayısıyla $I = (3)$ olur. O zaman $3 \in 3J$, dolayısıyla $1 \in J$ olur.
3. $7$ modülünde $x^2 + 5 \equiv x^2 - 2 = (x - 3)(x + 3)$, dolayısıyla $g = 2$ ve $f = 1$ olur. $11$ modülünde $x^2 + 5 \equiv x^2 - 6$ olur ve $6$, $11$ modülünde bir kare değildir. Demek ki $g = 1$ ve $f = 2$ olur.
:::

::: answer chk:intx-finite
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(2i) = 0$ ve $\operatorname{Tr}(-4) = -8$, dolayısıyla $\operatorname{disc}\mathbb{Z}[2i] = -16 = 2^2 \cdot (-4)$ olur. İndeks $2$'dir.
2. $1/2$ ve $\sqrt 2/4$. Örneğin $\operatorname{Tr}(\sqrt 2 \cdot \sqrt 2/4) = \operatorname{Tr}(\tfrac12) = 1$ olur.
3. Burada $L = K$'dir ve $L$'den $K$'ye iz birim dönüşümdür. Demek ki $\omega$, $A$ üzerinde tam olsa da $\operatorname{Tr}(\omega) = \omega \notin A$ olur. $x - \omega$ minimal polinomu $A[x]$'in içinde değildir, dolayısıyla @lem:intx-minpoly geçersizdir.
:::

## Alıştırmalar

::: solution exr:intx-sqrt2-sqrt3
$\alpha = \sqrt 2 + \sqrt 3$ olsun. O zaman $\alpha^2 = 5 + 2\sqrt 6$, dolayısıyla $(\alpha^2 - 5)^2 = 24$ ve $\alpha^4 - 10\alpha^2 + 1 = 0$ olur. Sonra, $\alpha^3 = 11\sqrt 2 + 9\sqrt 3$, dolayısıyla $\sqrt 2 = (\alpha^3 - 9\alpha)/2$ ve $\sqrt 3 = \alpha - \sqrt 2$, $\mathbb{Q}(\alpha)$'nın içindedir. Demek ki $\mathbb{Q}(\alpha) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olur. $a, b \in \mathbb{Q}$ olmak üzere $\sqrt 3 = a + b\sqrt 2$ ise $2ab = 0$ ve $a^2 = 3$ ya da $2b^2 = 3$ olur; bu olanaksızdır. Demek ki $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$ olur, derece $4$'tür ve derecesi $4$ olan polinom indirgenemezdir. $\mathbb{Z}$ üzerinde moniktir, dolayısıyla $\alpha$ tamdır.
:::

::: solution exr:intx-half
$a_i \in \mathbb{Z}$ olmak üzere $2^{-n} + a_1 2^{-n+1} + \dots + a_n = 0$ olduğunu varsayalım. $2^n$ ile çarpmak $1 + 2a_1 + 4a_2 + \dots + 2^n a_n = 0$ verir. $2$ modülünde bu, $1 \equiv 0$ der.
:::

::: solution exr:intx-sqrt5
$\varphi = (1 + \sqrt 5)/2$ ile $\varphi^2 = (3 + \sqrt 5)/2 = \varphi + 1$ olur. $\mathbb{Z}[\sqrt 5]$'in elemanları $a, b$ tam sayılarıyla $a + b\sqrt 5$'tir ve $\varphi$ için $a = b = \tfrac12$'dir. $\mathbb{Q}(\sqrt 5)$ kesirler cisminin içindedir ve tamdır, dolayısıyla $\mathbb{Z}[\sqrt 5]$ tam kapalı değildir.
:::

::: solution exr:intx-tower
1. $z \in A''$'yü $a'_j \in A'$ olmak üzere $\sum_j a'_j y_j$ olarak ve her $a'_j$'yi $a_{ij} \in A$ olmak üzere $a'_j = \sum_i a_{ij} x_i$ olarak yazın. O zaman $z = \sum_{i, j} a_{ij} x_i y_j$ olur.
2. $a_i \in A$ olan bir @eq:intx-integral-equation denkleminin katsayıları her $A' \supseteq A$ halkasının içindedir.
3. Önermenin 2. maddesi için, 2. adım gereğince $b_l$, $A_{l-1}$ üzerinde tamdır. Demek ki @thm:intx-integral-criteria gereğince $A_l$ sonlu bir $A_{l-1}$-modülüdür ve tümevarımla birlikte 1. adım iddiayı verir. 4. madde, $B' \subseteq B'[c]$ için aynı argümandır. $\mathbb{Z}[\sqrt 2, \sqrt 3]$ için, $\mathbb{Z}[\sqrt 2]$'nin üreteçleri $1, \sqrt 2$'dir, $\mathbb{Z}[\sqrt 2][\sqrt 3]$'ün onun üzerindeki üreteçleri ise $1, \sqrt 3$'tür. Demek ki $1, \sqrt 2, \sqrt 3, \sqrt 6$ üretir.
:::

::: solution exr:intx-ufd-normal
1. $a$ ve $b$'yi tersinir elemanlar çarpı asalların çarpımları olarak yazın. İkisinde de geçen her asalı, ikisinde birden geçtiği kadar kez sadeleştirin. $b$'nin sonlu sayıda asal çarpanı olduğundan bu durur.
2. İspat, @prop:intx-ufd-normal için verilendir. $k[x, y]$ halkası A4, @cor:pring-z-ufd gereğince bir tek türlü çarpanlama bölgesidir, dolayısıyla tam kapalıdır.
3. $\omega$, $\mathbb{Q}(\sqrt{-3})$'ün içindedir, tamdır ve $\mathbb{Z}[\sqrt{-3}]$'ün içinde değildir. Demek ki $\mathbb{Z}[\sqrt{-3}]$ tam kapalı değildir ve önerme gereğince bir tek türlü çarpanlama bölgesi değildir. @eq:intx-four içinde $2$ ve $1 \pm \sqrt{-3}$ elemanlarının normu $4$'tür ve $a^2 + 3b^2 = 2$'nin çözümü olmadığından hiçbir elemanın normu $2$ değildir. Demek ki üçü de indirgenemezdir. $a^2 + 3b^2 = 1$, $b = 0$ olmasını zorunlu kıldığından $\mathbb{Z}[\sqrt{-3}]$'ün tersinir elemanları $\pm 1$'dir. Demek ki $2$, tersinir bir eleman çarpı $1 \pm \sqrt{-3}$ değildir.
:::

::: solution exr:intx-quadratic
1. $t = 2r$ ve $w = 2s$ koyun. O zaman $4n = t^2 + 3w^2$, dolayısıyla $3w^2 \in \mathbb{Z}$ olur ve $w$'nun paydasının karesi $3$'ü böldüğünden $w \in \mathbb{Z}$ olur. Şimdi $t^2 + 3w^2 \equiv t^2 - w^2 \equiv 0 \pmod 4$ olur ve kareler $4$ modülünde $0$ ya da $1$'dir, dolayısıyla $t \equiv w \pmod 2$ olur. O zaman $x = (t - w)/2 + w\omega \in \mathbb{Z}[\omega]$ olur.
2. 1\. adımdaki gibi $w \in \mathbb{Z}$ ve $t^2 + 5w^2 \equiv t^2 + w^2 \equiv 0 \pmod 4$ olur. Bu, $t$ ve $w$'nun çift sayı olmasını zorunlu kılar, dolayısıyla $r, s \in \mathbb{Z}$ olur. Tersine, $\omega$ ve $\sqrt{-5}$ tam sayı katsayılı monik polinomların kökleri olduğundan iki halka da $\mathbb{Z}$ üzerinde tamdır. Demek ki her halka tam kapanışın bütünüdür.
3. $N(a + b\omega) = a^2 + ab + b^2$ olur. $4N = (2a + b)^2 + 3b^2$ olduğundan normun $1$ olması $|b| \le 1$, normun $3$ olması $|b| \le 2$ olmasını zorunlu kılar. Bu $b$'leri denemek listeleri verir. Norm $1$, altı tersinir elemanı, $\pm 1$, $\pm\omega$ ve $\pm(1 - \omega)$'yı verir. Norm $3$ ise $\sqrt{-3} = 2\omega - 1$'in altı ilişkili elemanını, $\pm(1 + \omega)$, $\pm(2 - \omega)$ ve $\pm(1 - 2\omega)$'yı verir.
:::

::: solution exr:intx-field
1. $a_n = 0$ ise $b(b^{n-1} + \dots + a_{n-1}) = 0$ olur. Bir tamlık bölgesindeki $b \ne 0$ için ikinci çarpan sıfırdır; bu, derecesi daha küçük olan bir denklemdir.
2. İspat, @prop:intx-field için verilendir. $k[x]/(x^2)$ içinde $x$'in sınıfı $T^2$'nin bir köküdür, dolayısıyla halka $k$ cismi üzerinde tamdır, ama $x$ nilpotenttir ve tersinir değildir.
3. İspat, 2. madde için verilendir. $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$, dolayısıyla $(1 + i)$ maksimaldir. $2 = -i(1 + i)^2$'yi içerir ve $1$'i içermez, dolayısıyla $(1 + i) \cap \mathbb{Z} = (2)$ olur; bu, önermenin söylediği gibi maksimaldir.
:::

::: solution exr:intx-cusp
1. $A \subseteq k[x] \subseteq k(x)$ olur ve $x = x^3/x^2$, $A$'nın kesirler cisminin içindedir. Demek ki iki cisim de $k(x)$'tir.
2. $x$, $T^2 - x^2 \in A[T]$'nin bir köküdür, dolayısıyla $k[x] = A[x]$, @prop:intx-tower gereğince tamdır. Bir tek türlü çarpanlama bölgesidir, dolayısıyla tam kapalıdır.
3. $k(x)$'in $A$ üzerinde tam olan bir elemanı $k[x]$ üzerinde tamdır, dolayısıyla $k[x]$'in içindedir. Tersine, $k[x]$, $A$ üzerinde tamdır. Demek ki kapanış, $x \notin A$'yı içeren $k[x]$'tir.
:::

::: solution exr:intx-discriminant
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\sqrt{-5}) = 0$ ve $\operatorname{Tr}(-5) = -10$ olur. Dual taban $1/2$ ve $-\sqrt{-5}/10$'dur. $\mathbb{Z}\tfrac12 + \mathbb{Z}\tfrac{\sqrt{-5}}{10}$ kafesi $\mathbb{Z} + \mathbb{Z}\sqrt{-5}$'i indeksi $2 \cdot 10 = 20 = \lvert -20 \rvert$ olacak biçimde içerir.
2. $\sqrt 2$ ile çarpmanın $\mathbb{Q}(\sqrt 2, \sqrt 3)$ üzerindeki karakteristik polinomu $(x^2 - 2)^2$'dir, dolayısıyla $\operatorname{Tr}(\sqrt 2) = 0$ olur; $\sqrt 3$ ve $\sqrt 6$ için de aynı şekildedir. Farklı iki taban vektörünün çarpımı $\sqrt 2$, $\sqrt 3$ ya da $\sqrt 6$'nın rasyonel bir katıdır ve izi $0$'dır. $1, 2, 3, 6$ karelerinin izleri $4, 8, 12, 24$'tür. Demek ki diskriminant $4 \cdot 8 \cdot 12 \cdot 24 = 9216$'dır.
3. $y = (\sqrt 2 + \sqrt 6)/2$ için $y^2 = (8 + 4\sqrt 3)/4 = 2 + \sqrt 3$, dolayısıyla $(y^2 - 2)^2 = 3$ ve $y^4 - 4y^2 + 1 = 0$ olur. $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanında $y$'nin koordinatları $0, \tfrac12, 0, \tfrac12$'dir, dolayısıyla $y \notin \mathbb{Z}[\sqrt 2, \sqrt 3]$ olur.
:::

::: solution exr:intx-integral-criteria
1. $\theta(m_i) = p_{i1} m_1 + p_{i2} m_2$ ve $Q = xI_2 - P$ olsun. Ek matrisi $\begin{pmatrix} x - p_{22} & p_{12} \\ p_{21} & x - p_{11} \end{pmatrix}$'dir ve $Q (m_1, m_2)^{\mathsf T} = 0$'ı bununla çarpmak $\det(Q) m_i = 0$ verir. Burada, iki alt katsayısı da $I$'nın içinde olmak üzere $\det Q = x^2 - (p_{11} + p_{22})x + (p_{11}p_{22} - p_{12}p_{21})$ olur.
2. $C = \mathbb{Z}[\sqrt[3]{2}, \sqrt 2]$'yi $a < 3$ ve $b < 2$ olan altı $\sqrt[3]{2}^a \sqrt 2^b$ çarpımı gerer. $\sqrt[3]{2} + \sqrt 2$'yi içerir.
3. $A = \mathbb{Z}$, $b = \tfrac12 \in \mathbb{Q}$ ve $M = \mathbb{Z}/3$ alın; burada $\tfrac12$, $2$'nin $3$ modülündeki tersi olan $2$ olarak etki eder. O zaman $M$, $\mathbb{Z}$ üzerinde sonlu olan sıfırdan farklı bir $\mathbb{Z}[\tfrac12]$-modülüdür, ama $3M = 0$ olur, dolayısıyla sadık değildir.
:::

::: solution exr:intx-lying-over
1. @eq:intx-integral-equation denklemi olan $b \in B$ ve $s \in S$ için, @prop:intx-normal-local ispatındaki gibi $s^n$'ye bölün.
2. Sıfırdan farklı bir halkanın Zorn lemması gereğince bir maksimal ideali vardır (A4, @prop:rquo-maximal-exists). $0 \notin A \setminus \mathfrak{p}$ olduğundan $A_{\mathfrak{p}}$ halkası sıfır değildir. A6, @prop:injf-localization-exact gereğince $B_{\mathfrak{p}}$'nin içine gömülür, dolayısıyla $B_{\mathfrak{p}} \ne 0$ olur.
3. İspat, @thm:intx-lying-over için verilendir. $x - 4$ modülünde halka, asalları $(x - 4, y - 2)$ ve $(x - 4, y + 2)$ olan $k[y]/((y - 2)(y + 2))$ olur. $x$ modülünde $k[y]/(y^2)$ olur; bunun yalnız bir asalı, $(x, y)$ vardır.
:::

::: solution exr:intx-normal-local
1. @eq:intx-integral-equation eşitliğini $s^n$'ye bölün.
2. Bu, @prop:intx-normal-local ispatının ikinci yarısıdır. $(tb)^{n-i}$'nin katsayısı $\alpha_i = a_i s^i t^i / s_i$'dir; $s_i$, $t$'yi böldüğünden bu $A$'nın içindedir. $E$ sol taraf olsun; böylece $B$ içinde $uE = 0$ olur. O zaman $u^n E = (utb)^n + \sum_i u^i \alpha_i (utb)^{n - i} = 0$ olur; bu, $utb$ için $A$ üzerinde monik bir denklemdir. $u$ elemanı gerekir, çünkü $E = 0$ yalnızca $S^{-1}B$ içinde geçerlidir.
3. $A_{x^2}$, $x = x^3/x^2$'yi ve $1/x = x/x^2$'yi içerir ve her $f/x^{2j}$, $k[x, 1/x]$'in içindedir. Bu halka tam kapalı $k[x]$'in bir yerelleştirmesidir, dolayısıyla @prop:intx-normal-local önermesinin 1. maddesi gereğince tam kapalıdır. $\mathfrak{m}$, $x^2$'yi içeriyorsa $(x^3)^2 = (x^2)^3 \in \mathfrak{m}$, dolayısıyla $x^3 \in \mathfrak{m}$ ve $\mathfrak{m} = (x^2, x^3)$ olur. Aksi hâlde $A_{\mathfrak{m}}$, $A_{x^2}$'nin bir yerelleştirmesidir, dolayısıyla tam kapalıdır.
:::

::: solution exr:intx-going-down
1. İkisi de asal olduğundan $aa' \notin \mathfrak{p}'$ ve $ss' \notin \mathfrak{q}$ olmak üzere $(as)(a's') = (aa')(ss')$ olur ve $1 = 1 \cdot 1 \in U$ olur. $0$ için @chk:intx-going-down yanıtına bakın.
2. $h(x) = a^{-r} m_y(ax)$ koyun. Moniktir ve $h(s) = a^{-r} m_y(as) = a^{-r} m_y(y) = 0$ olur. $K$ üzerinde bir $h = h_1 h_2$ çarpanlara ayrılışı $m_y(x) = a^r h_1(x/a) h_2(x/a)$ verir; bu, $m_y$'nin aynı derecelerdeki bir çarpanlara ayrılışıdır. Demek ki $h$ indirgenemezdir ve $s$'nin minimal polinomudur.
3. Asalın $B \setminus \mathfrak{q}$ ile kesişmediğini görmek için $a = 1$, $A \setminus \mathfrak{p}'$ ile kesişmediğini görmek için $s = 1$ alın. Örnekte $(2 + i)$, $5$'i içerir, $(x, 2 + i)$'nin içindedir ve daraltılmışı $(5)$'tir. $a \in \mathbb{Z}[x]$ olmak üzere $as \in (2 + i)$ ise $a \in (2 + i) \cap \mathbb{Z}[x] = (5)$ ya da $s \in (2 + i) \subseteq \mathfrak{q}$ olur. Demek ki $U$ ile kesişmez.
:::

::: solution exr:intx-cusp-curve
1. $y^2 - x^3$ modülünde her $f$, $f_0(x) + y f_1(x)$'tir. O zaman $\varphi(f) = f_0(t^2) + t^3 f_1(t^2)$ olur; burada birinci kısmın yalnızca çift dereceleri, ikincinin yalnızca tek dereceleri vardır. Demek ki $\varphi(f) = 0$ olması $f_0 = f_1 = 0$ olmasını zorunlu kılar.
2. $R$, $k[t]$'nin bir alt halkası olan $k[t^2, t^3]$ görüntüsüne izomorftur. Kesirler cismi, $y/x$'in görüntüsü olan $t = t^3/t^2$'yi içerir, dolayısıyla $k(t)$'dir.
3. Bu, $x$ yerine $t$ ile @exr:intx-cusp alıştırmasıdır.
:::

::: solution exr:intx-going-down-fails
1. $y \in A$ ve $x^2 - x \in A$ olur ve $x$, $T^2 - T - (x^2 - x)$'in bir köküdür. Demek ki $B = A[x]$ tamdır. Bir $f \in \mathfrak{p}'$, $x + y = 1$ doğrusu üzerinde sıfır olur, dolayısıyla $f(1, 0) = 0$ olur. $f \in A$ olduğundan $f(0, 0) = f(1, 0) = 0$ da olur, dolayısıyla $f \in \mathfrak{p}$ olur. $x^2 - x$ elemanı $\mathfrak{p}$'nin içindedir, ama $y = 1 - x$ koymak onu $x^2 - x \neq 0$ olarak bırakır, dolayısıyla $(x + y - 1)B$'nin içinde değildir.
2. $g = (x + y - 1)(y - x)$ için $g(0, y) = y(y - 1) = g(1, y)$, dolayısıyla $g \in \mathfrak{p}' \subseteq \mathfrak{q}'$ olur. Şimdi, orijindeki değeri $-1$ olduğundan $x + y - 1 \notin \mathfrak{q}$ olur. Demek ki $x + y - 1 \notin \mathfrak{q}'$ ve $y - x \in \mathfrak{q}'$ olur.
3. $f(0, y) = 0 = f(1, y)$, dolayısıyla $f \in A$ olur. $(y - x)B \subseteq \mathfrak{q}'$ içindedir, dolayısıyla $f \in \mathfrak{q}' \cap A = \mathfrak{p}' \subseteq (x + y - 1)B$ olur. Ama $f(x, 1 - x) = x(x - 1)(1 - 2x) \ne 0$ olur. Demek ki böyle bir $\mathfrak{q}'$ yoktur.
:::

::: solution exr:intx-cohen-seidenberg
1. $\mathfrak{p}_0$'ın üstündeki $\mathfrak{q}_0$ verildiğinde @thm:intx-going-up, $\mathfrak{p}_1$'in üstünde $\mathfrak{q}_1 \supseteq \mathfrak{q}_0$ verir ve tümevarım sürer. Aşağı inme için, $A \subseteq B$, $A$'sı tam kapalı olan, tamlık bölgelerinin bir tam genişlemesi olsun. $\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$, $A$'nın bir asallar zinciri ve $\mathfrak{q}_n$, $\mathfrak{p}_n$'nin üstünde bir asal olsun. O zaman $\mathfrak{q}_i$'si $\mathfrak{p}_i$'nin üstünde olan $\mathfrak{q}_0 \subseteq \dots \subseteq \mathfrak{q}_n$ asalları vardır. $\mathfrak{q}_n$'den başlayın ve @thm:intx-going-down teoremini $n$ kez uygulayın.
2. $\mathfrak{p} \subseteq \mathfrak{p}B \cap A$ olur. $a \in \mathfrak{p}B \cap A$ ise @lem:intx-ideal-integral, $a_i \in \mathfrak{p}$ olmak üzere $a^n = -(a_1 a^{n-1} + \dots + a_n)$ verir, dolayısıyla $a^n \in \mathfrak{p}$ ve $a \in \mathfrak{p}$ olur.
3. $S = A \setminus \mathfrak{p}$ koyun. 2. madde gereğince $\mathfrak{p}B$, $S$ ile kesişmez ve Zorn lemması $\mathfrak{q}$'yu verir. $b, b' \notin \mathfrak{q}$ ise $\mathfrak{q} + bB$ ve $\mathfrak{q} + b'B$, $S$ ile $s$ ve $s'$ elemanlarında kesişir. O zaman $ss' \in \mathfrak{q} + bb'B$, dolayısıyla $bb' \notin \mathfrak{q}$ olur. Demek ki $\mathfrak{q}$ asaldır. $\mathfrak{p}$'yi içerir ve $S$ ile kesişmez, dolayısıyla $\mathfrak{q} \cap A = \mathfrak{p}$ olur.
:::

::: solution exr:intx-compute
$2$ asalı $1$ köküyle dallanandır. Parçalanan asallar $5$, $13$, $17$ ve $29$'dur; kökleri sırasıyla $2, 3$, sonra $5, 8$, sonra $4, 13$, sonra $12, 17$'dir. Bunlar $30$'dan küçük, $\equiv 1 \pmod 4$ olan asallardır. Atıl asallar $3$, $7$, $11$, $19$ ve $23$'tür. Küçük kökler için $(5, i - 2) = (2 - i)$, $(13, i - 5) = (3 + 2i)$, $(17, i - 4) = (4 - i)$ ve $(29, i - 12) = (5 + 2i)$ olur. Her durumda $a + br \equiv 0 \pmod p$ ve $a^2 + b^2 = p$ olur.
:::

::: solution exr:intx-lean
Kütüphane önermeyi `UniqueFactorizationMonoid.instIsIntegrallyClosed` örneği (instance) olarak ispatlar.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  exact UniqueFactorizationMonoid.instIsIntegrallyClosed
```
:::
