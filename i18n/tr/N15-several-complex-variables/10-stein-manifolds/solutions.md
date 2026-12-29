---
title: "Çözümler"
source: content/N15-several-complex-variables/10-stein-manifolds/solutions.md
source_hash: "faade6cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stei-opening
1. $\mathcal{R}$, $f_1, f_2, f_3$ arasındaki bağıntılar demeti olsun. Dizi, $(a_1, a_2, a_3) \mapsto a_1f_1 + a_2f_2 + a_3f_3$ dönüşümüyle $0 \to \mathcal{R} \to \mathcal{O}^3 \to \mathcal{O} \to 0$'dır. Dönüşüm her sap üzerinde örtendir, çünkü en az bir $f_i$ o noktada $0$ değildir. Üçüncü demetin kesiti $1$'dir.
2. Bütün $\mathbb{C}$ üzerindeki $m = 1/z$ fonksiyonu bir çözümdür: $0$ yakınında $m - m_1 = 0$'dır ve $m - m_2 = 1/z$, $\mathbb{C} \setminus \{0\}$ üzerinde holomorftur.
:::

::: answer chk:stei-manifolds
1. $U_0$ üzerinde $(u_1, u_2) = (z_1/z_0, z_2/z_0)$ ve $U_1$ üzerinde $(v_0, v_2) = (z_0/z_1, z_2/z_1)$ olsun. O zaman $u_1 \ne 0$ olan yerde $v_0 = 1/u_1$ ve $v_2 = u_2/u_1$'dir.
2. $a$ çevresindeki bir haritada $f_i$ fonksiyonu, merkezi çıkarılmış bir yuvar üzerinde holomorftur. $n \ge 2$ olduğundan @cor:hart-isolated gereğince merkeze genişler. Demek ki $f_i$, $X$ üzerindeki holomorf bir fonksiyonun kısıtlamasıdır ve bu, @prop:stei-constant gereğince sabittir.
3. $F$ dönüşümünün kurulması geçerli olmaz. Hopf yüzeyinde $E$, gerçek boyutu 3 olan kompakt bir manifoldun sınırının görüntüsüdür. Simit, karmaşık boyutu 1 olan kompakt bir $E$ altmanifoldu içeriyorsa simidin $\omega$ Kähler formu için $\int_E\omega > 0$'dır. Demek ki Stokes teoremi gereğince $E$ için böyle bir dönüşüm yoktur.
:::

::: answer chk:stei-stein
1. Birincisi, $\mathbb{C}$'deki iki açık kümenin çarpımı olarak, Stein'dır (@prop:stei-examples). İkincisi $\mathbb{C}^2 \setminus \{0\}$'dır ve Stein değildir.
2. $[1 : 0 : 0]$'da $q = 1$'dir ve $S$'nin $0$ olmayan biricik elemanı $S_{00} = 1$'dir. $[1 : 1 : 0]$'da $q = 2$ ve $S_{00} = S_{01} = S_{10} = S_{11} = \frac12$'dir, öteki elemanlar ise $0$'dır. $S^2$'nin üst bloktaki elemanları $\frac14 + \frac14 = \frac12$'dir, dolayısıyla $S^2 = S$'dir.
3. Evet, çünkü ikinci bileşen $x/2$ birebirdir. $x^2 - 2$ fonksiyonunun $x$ ve $-x$'teki değerleri aynıdır. Demek ki iki aralığı yalnızca $x/2$ ayırır.
:::

::: answer chk:stei-dolbeault
1. İspat, kesitleri bir birimin ayrışımının $\chi_i$ fonksiyonlarıyla çarpar. Holomorf bir fonksiyonun $\chi_i$ ile çarpımı genel olarak holomorf değildir, dolayısıyla $\mathcal{O}$, $\mathcal{C}^\infty$ üzerinde bir modül değildir.
2. Fonksiyon $w^{-2} + 2z^{-1}w^{-1} + z^{-2}$'dir. İlk terim $\mathcal{O}(V)$'de, sonuncusu $\mathcal{O}(U)$'dadır. Demek ki sınıf $2/(zw)$'nin sınıfıdır ve $0$ değildir.
3. İki küme manifoldu örttüğünden, @eq:stei-two-sets gereğince ikisi de $0$'dır.
:::

::: answer chk:stei-matrices
1. İlk iki çarpan $\begin{pmatrix} 1 - \varepsilon^2 & \varepsilon z \\ 0 & 1 \end{pmatrix}$'i verir. Üçüncüyle çarpımın birinci satırı $(1 - \varepsilon^2 + \varepsilon z \cdot \varepsilon/z, \, \varepsilon z) = (1, \varepsilon z)$, ikinci satırı $(\varepsilon/z, 1)$'dir.
2. Nokta her yanda $s - \eta/2 = \frac34$ kadar genişletilir. Demek ki $R$, $|\operatorname{Re}\zeta| \le \frac34$, $|\operatorname{Im}\zeta| \le \frac34$ karesidir.
3. $z_0$ merkezinden $z$'ye giden, üzerinde $M$'nin tanımlı ve tersinir olması gereken doğru parçalarını kullanır. Polinomlarla yaklaşımı ve integrali bir dikdörtgenin kenarı boyunca alınan @lem:stei-close lemmasını da kullanır.
:::

::: answer chk:stei-box
1. $d$ boyutlu bir kutuyu levhalara keseriz. Komşu iki levha, bir kenarının daha uzunluğu $0$ olan bir dilimde kesişir. Dilim üzerinde iki teoremi de $d - 1$ boyutu için kullanırız.
2. $s'' = s'A$ ve $s' = s''B$'den $A = B = 1$ alabiliriz. O zaman determinantı $1$ olan $T = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ elde edilir.
3. 2\. maddeden 3. maddenin ispatında ve 4. adımda. Orada teoremleri $\mathcal{R}$ çekirdeğine uygularız, dolayısıyla bağıntılar için de sonlu sayıda üretece ihtiyaç duyarız.
:::

::: answer chk:stei-theorem-b
1. $\sin\pi z$ fonksiyonunun her tam sayıda $1$. mertebeden bir sıfırı vardır, başka sıfırı yoktur. Demek ki her sapı üretir.
2. $x_1 = 0$ ve $P_{\nu + 1}$'e kısıtlanmış olarak $x_{\nu + 1} = x_\nu - Y_\nu$ koyun. Demek ki $x_\nu = -(Y_1 + \dots + Y_{\nu - 1})$'dir.
3. @prop:stei-polyhedra önermesinden gelen, $K_\nu$ çokyüzlüleriyle tüketme ve kutulara giden $F$ dönüşümleri. @lem:stei-density lemmasındaki yaklaşım, $F$'nin bileşenlerinin bütün $X$ üzerinde holomorf olmasını kullanır.
:::

::: answer chk:stei-consequences
1. Eğri üzerinde $z^{-3} = w^3$ ve $z^2 = z^3w$'dir. Demek ki $z^2 + w^3$ ve $z^3w + w^3$ genişlemelerdir. Farkları $z^3w - z^2 = z^2(zw - 1)$'dir.
2. $a_1 = w$ ve $a_2 = 1$ alın: $wz + 1 - zw = 1$.
3. Hayır. $H^3(\mathbb{C}^2 \setminus \{0\}, \mathbb{C}) \cong \mathbb{C}$ grubu $0$ değildir ve $3 > 2$'dir.
:::

::: answer chk:stei-further
1. $\varphi = |z|^2 + 1/|z|^2$'yi, yani eğri üzerindeki $|z|^2 + |w|^2$ fonksiyonunu alın. Levi formu $1 + 1/|z|^4 > 0$'dır. $c > 0$ için $\{\varphi \le c\}$ kümesi $\mathbb{C}$'de kapalıdır ve $\{c^{-1/2} \le |z| \le c^{1/2}\}$'nin içindedir, dolayısıyla kompakttır.
2. $\frac{3n}{2} < 2n$ olduğundan bütün $n \ge 1$'ler için. $n = 1$ için teorem küçük olan sayının yeterli olduğunu söylemez.
3. @thm:stei-picard teoremidir. Grup $H^2(X, \mathbb{Z})$'dir.
:::

## Alıştırmalar

::: solution exr:stei-six
1. Evet. $\mathbb{C} \setminus \{0\}$'ın iki kopyasının çarpımıdır.
2. Hayır. @thm:hart-extension gereğince kabuk üzerindeki her holomorf fonksiyon $\{|x| < 2\}$ yuvarına genişler. Demek ki kabuk bir holomorfluk bölgesi değildir.
3. Evet. $(2z, 2w)$ türevlerinin ikisi birden bu küme üzerinde $0$ olmaz, dolayısıyla @prop:hsev-equations gereğince $\mathbb{C}^2$'nin kapalı bir altmanifoldudur.
4. Hayır. Kompakt ve bağlantılı $\{0\} \times \mathbb{C}/\Lambda$ manifoldunu içerir ve fonksiyonlar @prop:stei-constant gereğince onun üzerinde sabittir. Demek ki noktaları ayırmazlar.
5. Evet. @ex:stei-manifolds içindeki haritayla $\mathbb{C}^2$'ye biholomorftur.
6. Hayır. O noktadan geçmeyen her $\mathbb{P}^1$ doğrusunu içerir ve fonksiyonlar bu doğru üzerinde sabittir.
:::

::: solution exr:stei-graph
$h(x, t) = t \, g(x) - 1$ olsun. $h$'nin bir sıfırında $g(x) \ne 0$'dır ve bu, $\partial h/\partial t$'dir. Demek ki haritalarda @prop:hsev-equations gereğince $Y = \{h = 0\}$ kapalı bir altmanifolddur. @prop:stei-examples gereğince $X \times \mathbb{C}$ çarpımı Stein'dır, $Y$ de öyledir. $(x, t) \mapsto x$ dönüşümü $Y$'yi $X \setminus \{g = 0\}$ üzerine götürür ve $x \mapsto (x, 1/g(x))$ tersi holomorftur. Stein manifoldu tanımı yalnızca karmaşık yapıyı kullanır, dolayısıyla $X \setminus \{g = 0\}$ Stein'dır.
:::

::: solution exr:stei-punctured-hull
Genişleme @cor:hart-isolated sonucudur. $0 < |x| \le 1$ ve $f \in \mathcal{O}(X)$, genişlemesi $\tilde f$ olsun. Yuvar üzerindeki maksimum ilkesi gereğince $|f(x)| \le \max_K|\tilde f| = \max_K|f|$'dir. Demek ki $x \in \hat K_X$'tir. $|x| > 1$ ise $f(y) = \sum_j \bar x_jy_j/|x|$ olsun. O zaman $f(x) = |x| > 1$'dir ve Cauchy-Schwarz eşitsizliği gereğince $K$ üzerinde $|f| \le 1$'dir. Demek ki $x \notin \hat K_X$'tir. Buna göre $\hat K_X = \{0 < |x| \le 1\}$'dir. Bu küme kompakt değildir, çünkü $\mathbb{C}^2$'de kapalı değildir. Demek ki 1. özellik geçerli değildir. 2\. ve 3. özellikler iki koordinat sayesinde geçerlidir.
:::

::: solution exr:stei-annulus-class
1. Açık $R \subseteq \mathbb{C}$ kümesi Stein'dır, dolayısıyla @thm:stei-b gereğince $H^1(R, \mathcal{O}) = 0$'dır. @cor:stei-topology gereğince $H^1(R, \mathbb{C})$, $f \in \mathcal{O}(R)$ olan bütün $f \, dz$ formlarının uzayının $dF$ formlarına göre bölüm uzayıdır. $f = \sum_k c_kz^k$ olsun. $c_{-1} = 0$ ise $F = \sum_{k \ne -1}c_kz^{k + 1}/(k + 1)$, $R$ üzerinde yakınsar ve $F' = f$'dir. $f \, dz$'nin $0$ çevresindeki bir çember üzerindeki integrali $2\pi ic_{-1}$'dir ve $f \, dz = dF$ için $0$'dır. Demek ki $f \, dz \mapsto c_{-1}$ bir $H^1(R, \mathbb{C}) \cong \mathbb{C}$ izomorfizması verir ve $dz/z$ bir taban verir.
2. $L_U$, $U$ üzerinde sanal kısmı $(-\pi, \pi)$'de olan logaritma, $L_V$ de $V$ üzerinde sanal kısmı $(0, 2\pi)$'de olan logaritma olsun. Üst yarıda $L_U = L_V$, alt yarıda $L_V = L_U + 2\pi i$'dir. Demek ki $a = -\frac{1}{2\pi i}L_U$ ve $b = -\frac{1}{2\pi i}L_V$, $a - b = \frac{1}{2\pi i}(L_V - L_U) = g$'yi verir. Sabit $a$ ve $b$ yoktur, çünkü $a - b$'nin iki yarıdaki değeri aynı olurdu. Demek ki $g$, $H^1(R, \mathbb{C})$'de $0$ olmayan bir sınıf verir.
:::

::: solution exr:stei-line-times
*Fonksiyonlar.* Bir $f \in \mathcal{O}(X)$ fonksiyonu, kompakt ve bağlantılı her $\{z\} \times \mathbb{P}^1$ manifoldu üzerinde sabittir. Demek ki $f(z, p) = f(z, 0)$'dır ve $\mathcal{O}(X)$, $z$'nin tam fonksiyonlarından oluşur. Bunlar $(0, 0)$ ve $(0, \infty)$ noktalarını ayırmaz, dolayısıyla $X$ Stein değildir.

*Kohomoloji.* $w$, $\mathbb{P}^1$'in koordinatı olsun. $X$'i, $\mathbb{C}^2$'nin iki kopyası olan $U' = \mathbb{C} \times \{w \ne \infty\}$ ve $V' = \mathbb{C} \times \{w \ne 0\}$ ile örtün. O zaman $U' \cap V' = \mathbb{C} \times (\mathbb{C} \setminus \{0\})$ sözde dışbükeydir, dolayısıyla @eq:stei-two-sets bu açık örtü için geçerlidir. @thm:hart-laurent gereğince $U' \cap V'$ üzerindeki bir fonksiyon bir $\sum_{j \ge 0, k \in \mathbb{Z}} c_{jk}z^jw^k$ serisidir. @ex:stei-punctured içindeki gibi, $k \ge 0$ olan terimlerin toplamı $\mathcal{O}(U')$'dedir, $k < 0$ olanlarınki $\mathcal{O}(V')$'dedir. Demek ki $H^1(X, \mathcal{O}) = 0$'dır ve $q \ge 2$ için $H^q(X, \mathcal{O}) = 0$'dır.

*Bir ideal.* $D = \{(0, 0), (0, \infty)\}$ ve $\mathcal{I} = \mathcal{I}_D$ olsun; bu, @thm:ochr-cartan gereğince koherent bir demettir.
$$ \mathcal{O}(X) \to (\mathcal{O}_X/\mathcal{I})(X) = \mathbb{C}^2 \to H^1(X, \mathcal{I}) $$
dizisi tamdır. İlk dönüşüm $f \mapsto (f(0, 0), f(0, \infty))$'dur ve görüntüsünde yalnızca $(c, c)$ ikilileri vardır. Demek ki $H^1(X, \mathcal{I}) \ne 0$'dır.
:::

::: solution exr:stei-hypersurface
$X = \mathbb{P}^n \setminus \{q = 0\}$ olsun. $d$ dereceli her $z^\alpha$ tek terimlisi için $S_\alpha = z^\alpha/q$ oranı $X$ üzerinde holomorf bir fonksiyondur.

*Noktalar ve koordinatlar.* $z_j \ne 0$ olan bir noktada $z_j^d/q$ fonksiyonu $0$ değildir. Onun yakınında
$$ \frac{z_k}{z_j} = \frac{z_kz_j^{d - 1}/q}{z_j^d/q} , \qquad k \ne j , $$
oranları bir haritadır. Demek ki bunların bağımsız $n$ diferansiyeli, $S_\alpha$'ların diferansiyellerinin bileşimleridir ve $S_\alpha$'ların $n$ tanesinin diferansiyelleri bağımsızdır. Bütün $S_\alpha$'lar iki noktada uyuşuyorsa birincisinde $z_j \ne 0$ olan bir $j$ seçin. O zaman ikincisinde de $z_j \ne 0$'dır, $z_k/z_j$ oranları uyuşur ve noktalar eşittir.

*Örtüler.* $K \ne \emptyset$ kompakt ve $c > 0$, bütün $j$'ler için $K$ üzerinde $|z_j^d/q| \le c$ olacak biçimde olsun. $\hat K_X$'in bir noktasının $|z| = 1$ olan bir temsilcisi vardır. Bir $j$ için $|z_j| \ge (n + 1)^{-1/2}$'dir. Demek ki $(n + 1)^{-d/2} \le |z_j|^d \le c|q(z)|$'dir. $|z| = 1$ ve $|q(z)| \ge (n + 1)^{-d/2}/c$ olan bütün $z$'lerin kümesi kompakttır, $X$'teki görüntüsü de kompakttır ve $\hat K_X$'i içerir. Örtü $X$'te kapalıdır, dolayısıyla kompakttır.
:::

::: solution exr:stei-taylor
$\mathcal{I}$, her $x \in D$'deki filizi $\mathfrak{m}_x^{m_x + 1}$'de olan fonksiyonların demeti olsun. $x \in D$ yakınında, haritada $D$'nin başka noktasını içermeyen bir yuvar alın. $x$ merkezli koordinatların $m_x + 1$ dereceli tek terimlileri orada $\mathcal{I}$'yı üretir: $x$'te bu tanımdır, öteki noktalarda ise en az bir koordinat tersinirdir. $D$'nin dışında $\mathcal{I} = \mathcal{O}_X$'tir. Demek ki $\mathcal{I} \subseteq \mathcal{O}_X$ sonlu tiplidir ve @cor:ochr-calculus gereğince koherenttir. $\mathcal{O}_X/\mathcal{I}$'nın kesitleri $\prod_{x \in D}\mathcal{O}_{X, x}/\mathfrak{m}_x^{m_x + 1}$'deki ailelerdir. @thm:stei-b gereğince $H^1(X, \mathcal{I}) = 0$ olduğundan $p_x$'lerin sınıflarının ailesi bir $f \in \mathcal{O}(X)$'ten gelir. O zaman $f - p_x \in \mathfrak{m}_x^{m_x + 1}$'dir, dolayısıyla $p_x$, $f$'nin $x$'teki $m_x$ dereceli Taylor polinomudur.
:::

::: solution exr:stei-hypersurfaces
1. $\mathbb{C}^n$ manifoldu Stein'dır ve @lem:stei-annuli gereğince $H^2(\mathbb{C}^n, \mathbb{Z}) = 0$'dır. Demek ki @thm:stei-picard gereğince $H^1(\mathbb{C}^n, \mathcal{O}^\ast) = 0$'dır.
2. $A = \mathbb{C}^n$ için $f = 0$ alın. $A \ne \mathbb{C}^n$ olsun. O zaman @lem:aset-identity gereğince $A$'nın iç noktası yoktur. Bir $(U_j)$ açık örtüsü için $f_j$, $U_j$ üzerinde $\mathcal{I}_A$'yı üretsin. $U_j \cap U_k$ üzerinde yerel olarak $f_j = uf_k$ ve $f_k = vf_j$'dir, dolayısıyla $f_j(1 - uv) = 0$'dır. $f_j$'nin sıfırları $A$'nın $U_j$'deki noktalarıdır. Demek ki yoğun bir küme üzerinde, dolayısıyla her yerde $uv = 1$'dir. Böylece $f_j/f_k$, $U_j \cap U_k$ üzerinde sıfırı olmayan holomorf bir fonksiyondur ve $f_j$'ler ikinci Cousin probleminin verileridir. @thm:stei-picard gereğince $h_j \in \mathcal{O}^\ast(U_j)$ ile bir $f = f_jh_j$ çözümü vardır. Bu, holomorftur ve $\mathcal{I}_A$'yı her noktada üretir.
3. Bu manifold, $r_1 = 0$ ve $r_2 = \infty$ olan iki dairesel halkanın çarpımıdır. @prop:stei-examples gereğince Stein'dır ve @lem:stei-annuli gereğince $H^2 \cong \mathbb{Z}$'dir. @thm:stei-picard gereğince doğru demetlerinin grubu buna izomorftur.
:::

::: solution exr:stei-line-bundle
Demet ancak ve ancak $U$ üzerinde $g_1$ ve $V$ üzerinde $g_2$ olan, sıfırı olmayan fonksiyonlarla $g = g_1g_2$ ise aşikârdır; bu fonksiyonlar 1. maddede sürekli, 2. maddede holomorftur. Bu, iki küme için $h_k/h_j = g_{jk}$ ölçütüdür.

1. @eq:stei-kernel gereğince, $U$ üzerinde sürekli $A = \frac{\bar w}{zN}$ ve $V$ üzerinde sürekli $B = \frac{\bar z}{wN}$ ile, $\frac{1}{zw} = A + B$'dir. Demek ki $g = e^A \cdot e^B$'dir.
2. Holomorf $g_1$ ve $g_2$ ile $g = g_1g_2$ olduğunu varsayalım. $|w| = 1$ olan sabit $w$ ile $|z| = 1$ çemberleri üzerindeki dolanım sayılarına bakın. $g = e^{1/(zw)}$ için bu sayı $0$'dır. $g_2$ için de $0$'dır, çünkü $g_2(\cdot, w)$'nin $|z| \le 1$ diskinde sıfırı yoktur. Demek ki $g_1$ için $0$'dır. $g_1$ için
$$ c(w) = \frac{1}{2\pi i}\int_{|z| = 1} \frac{\partial_zg_1}{g_1} \, dz $$
sayısı bir tam sayıdır ve $w \in \mathbb{C}$'ye göre süreklidir, dolayısıyla bütün $w$'ler için $c(w) = 0$'dır. Bu, $\partial_zg_1/g_1$'in $U$ üzerindeki Laurent serisinde $z^{-1}$'in katsayısıdır. Demek ki seriyi $z$'ye göre terim terim integralleyebilir ve $\partial_z\Phi = \partial_zg_1/g_1$ olan bir $\Phi \in \mathcal{O}(U)$ elde ederiz. O zaman $\partial_z(e^{-\Phi}g_1) = 0$'dır. Demek ki $e^{-\Phi}g_1$, $w$'nin sıfırı olmayan bir tam fonksiyonudur ve $e^{\psi(w)}$ biçimindedir. Buna göre $a = \Phi + \psi \in \mathcal{O}(U)$ ile $g_1 = e^a$'dır. Aynı şekilde $b \in \mathcal{O}(V)$ ile $g_2 = e^b$'dir. O zaman $\frac{1}{zw} - a - b$'nin bağlantılı $U \cap V$ kümesi üzerindeki değerleri $2\pi i\mathbb{Z}$'dedir, dolayısıyla sabittir. Buna göre $\frac{1}{zw} \in \mathcal{O}(U) + \mathcal{O}(V)$'dir. Bu, @ex:stei-punctured ile çelişir.
:::

::: solution exr:stei-intersection
$W = U \cap V$ olsun. $\mathcal{O}(U)$'daki fonksiyonların kısıtlamaları $W$'nin noktalarını ayırır ve haritalar verir. $K \subseteq W$ kompakt olsun. $\mathcal{O}(U)$'nun ve $\mathcal{O}(V)$'nin fonksiyonları $W$'ye kısıtlanır, dolayısıyla $\hat K_W \subseteq \hat K_U \cap \hat K_V$'dir. Sağdaki iki örtü kompakttır; biri $U$'da, öteki $V$'dedir. Demek ki kesişimleri $U \cap V = W$'nin kompakt bir alt kümesidir. $\hat K_W$ örtüsü $W$'de kapalıdır, dolayısıyla kompakttır.
:::

::: solution exr:stei-compact-set
$A \subseteq X$ kompakt bir analitik küme olsun. @prop:stei-polyhedra önermesindeki açık $P_\nu$ kümeleri büyür ve $X$'i örter, dolayısıyla bir $\nu$ için $A \subseteq P_\nu$'dür. Bu önermenin $F$ dönüşümü, $A$'nın bir $P'$ komşuluğunu biholomorf olarak bir $B \subseteq \mathbb{C}^N$ kutusunun kapalı bir $Y$ altmanifoldu üzerine götürür. Demek ki $F(A)$ kompakt bir kümedir. $B$'de analitiktir. $Y$'nin bir noktasının yakınında, $Y$'nin denklemleriyle ve $A$'nın denklemlerinin genişlemeleriyle verilir. $B$'nin öteki noktalarının, $F(A)$'nın noktasını içermeyen bir komşuluğu vardır. @prop:aset-compact gereğince $F(A)$ sonludur. $F$, $P'$ üzerinde birebir olduğundan $A$ sonludur.
:::

::: solution exr:stei-iteration
1. $|z| = 1$ için $M - I = \frac14 \begin{pmatrix} 0 & z \\ z & \bar z \end{pmatrix}$'dir. $T$, $\frac14$ çarpanı olmadan bu matris, $T^\ast$ da onun eşlenik devriği olsun. $T^\ast T$ matrisinin izi $3$, determinantı $|\det T|^2 = 1$'dir. Demek ki özdeğerleri $\frac{3 \pm \sqrt 5}{2}$'dir ve büyük olanı $\bigl(\frac{1 + \sqrt 5}{2}\bigr)^2$'dir. Buna göre bütün $z$'ler için $|M - I| = \frac{1 + \sqrt 5}{8} \approx 0.405$'tir. İki parça $a' = \frac z4 \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $a'' = \frac{1}{4z} \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$'dir ve her birinin normu $\frac14$'tür. $I + a'$ ve $I + a''$'nın terslerinin normları en çok $\frac43$'tür. @eq:stei-step gereğince şu geçerlidir:
$$ |M_1 - I| \le \frac43 \cdot \frac14 \cdot \frac14 \cdot \frac43 = \frac19 . $$
2. `Errors` fonksiyonu $0.405$, $0.0916$, $9.51 \cdot 10^{-5}$ ve $1.98 \cdot 10^{-10}$ verir. `TestExercise` testi bu matrisi içerir. $0.0916$ değeri $\frac19 \approx 0.111$'in altındadır.
3. Hayır. $M_4$'ün köşegenindeki elemanlar $1$'e yakındır ve orada $53$ bitlik komşu sayılar arasındaki uzaklık en az $2^{-53} \approx 1.1 \cdot 10^{-16}$'dır. Demek ki program, yuvarlamadan gelen, yaklaşık $10^{-16}$'lık bir hata gösterir.
:::

::: solution exr:stei-lean
`f` holomorf olsun. Mathlib'in ifadesi, `f`'nin kompakt ve bağlantılı bir manifoldun herhangi iki noktasında aynı değeri aldığını söyler. Bir `a` noktası alırız; sabit, `f a`'dır. İkinci kısım için $x \ne y$ olduğunu varsayalım. $x$ ile $y$'yi ayıran bir fonksiyon sabittir ve bu bir çelişkidir.

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℂ E]
  {H : Type*} [TopologicalSpace H] {I : ModelWithCorners ℂ E H} [I.Boundaryless]
  {M : Type*} [TopologicalSpace M] [ChartedSpace H M] [IsManifold I 1 M]
  [CompactSpace M] [ConnectedSpace M]

theorem constant_of_compact {f : M → ℂ} (hf : MDifferentiable I 𝓘(ℂ, ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  obtain ⟨a⟩ := (inferInstance : Nonempty M)
  exact ⟨f a, fun x => hf.apply_eq_of_compactSpace x a⟩

theorem subsingleton_of_separates
    (h : ∀ x y : M, x ≠ y → ∃ f : M → ℂ, MDifferentiable I 𝓘(ℂ, ℂ) f ∧ f x ≠ f y) :
    Subsingleton M := by
  refine ⟨fun x y => ?_⟩
  by_contra hxy
  obtain ⟨f, hf, hne⟩ := h x y hxy
  obtain ⟨c, hc⟩ := constant_of_compact hf
  exact hne ((hc x).trans (hc y).symm)
```
:::

::: solution exr:stei-quotient
$\mathcal{D} \subseteq \mathcal{O}_X$, $dh$'nin holomorf olduğu $d$ fonksiyonlarının demeti olsun. $h = f/g$ olan yerde bu, $df \in g\mathcal{O}$ demektir, dolayısıyla $\mathcal{D} = (g\mathcal{O} : f)$'dir. @cor:ochr-calculus gereğince bu demet koherenttir. $g$'yi içerir, dolayısıyla $\mathcal{D}$'nin hiçbir sapı $0$ değildir. Bir $x \in X$ noktası alın. A teoremi (@thm:stei-b) gereğince global kesitlerin filizleri $\mathcal{D}_x \ne 0$'ı üretir. Demek ki $x$'teki filizi $0$ olmayan bir $G \in \mathcal{D}(X) \subseteq \mathcal{O}(X)$ kesiti vardır. Yakınında $G$'nin $0$ olduğu noktalar bir açık küme oluşturur ve bu küme, haritalarda @thm:hsev-identity gereğince, kapalıdır da. $x$'i içermez ve $X$ bağlantılıdır, dolayısıyla boştur. Böylece $G$, boş olmayan hiçbir açık küme üzerinde $0$ değildir, $F = Gh$, $X$ üzerinde holomorftur ve $h = F/G$'dir.
:::

::: solution exr:stei-covering
1. Önce, her kompakt $L \subseteq X$ için $\pi^{-1}(L)$ kompakttır. Her $x \in L$'nin, örtü uzayının tanımındaki bir $V$ kümesinin içinde kompakt bir $C$ komşuluğu vardır ve $\pi^{-1}(C)$, $C$'nin $r$ kopyasının birleşimidir. Sonlu sayıda $C$, $L$'yi örter. Şimdi $K \subseteq Y$ kompakt ve $L$, $\pi(K)$'nin $X$'teki örtüsü olsun. $f \in \mathcal{O}(X)$ için $f \circ \pi$ fonksiyonu $\mathcal{O}(Y)$'dedir. Demek ki bir $y \in \hat K_Y$ noktası bütün $f$'ler için $|f(\pi(y))| \le \max_{\pi(K)}|f|$'yi sağlar, yani $\pi(y) \in L$'dir. Buna göre $\hat K_Y$, kompakt $\pi^{-1}(L)$ kümesinin kapalı bir alt kümesidir ve kompakttır.
2. Örtü uzayının tanımındaki bir $V$ kümesi üzerinde, $\pi^{-1}(V)$ üzerindeki bir fonksiyon, $V$ üzerindeki $r$ fonksiyonun bir ailesidir. Demek ki $V$ üzerinde $\mathcal{G} \cong \mathcal{O}_X^r$'dir ve $\mathcal{G}$, @thm:ochr-oka gereğince koherenttir.
3. $x \in X$ ve $\mathfrak{m} \subseteq \mathcal{O}_X$, $x$'te sıfır olan fonksiyonların demeti olsun. $\mathcal{G}$'nin $\mathfrak{m}^2\mathcal{G}$ alt demeti sonlu tiplidir, dolayısıyla koherenttir ve @thm:stei-b gereğince $H^1(X, \mathfrak{m}^2\mathcal{G}) = 0$'dır. $\mathcal{G}/\mathfrak{m}^2\mathcal{G}$ bölüm demeti $x$'in dışında $0$'dır. 2\. madde gereğince $x$'teki sapı, $\pi^{-1}(x)$'in $r$ tane $y$ noktası üzerinden $\mathcal{O}_{Y, y}/\mathfrak{m}_y^2$ halkalarının çarpımıdır. Demek ki
$$ \mathcal{O}(Y) = \mathcal{G}(X) \to \prod_{\pi(y) = x}\mathcal{O}_{Y, y}/\mathfrak{m}_y^2 $$
örtendir. Buna göre $Y$ üzerindeki fonksiyonlar $\pi^{-1}(x)$'in noktalarını ayırır ve bu noktaların her birinde birinci türevleri önceden verilmiş fonksiyonlar vardır. @thm:hsev-inverse gereğince bunlar haritalar verir. $\pi(y) \ne \pi(y')$ olan $y, y'$ noktalarını bir $f \circ \pi$ ayırır. 1\. maddeyle birlikte bu, $Y$'nin Stein olduğunu gösterir.
:::

::: solution exr:stei-top-degree
$\Omega$'yı $n$ tane $U_j = \{z_j \ne 0\}$ kümesiyle örtün. Bunların bazılarının her kesişimi, $\mathbb{C}$ ve $\mathbb{C} \setminus \{0\}$ kopyalarının bir çarpımıdır, dolayısıyla sözde dışbükeydir. @cor:stei-vanishing ve @cor:grss-leray-cover gereğince açık örtünün Čech kompleksi $H^q(\Omega, \mathcal{O})$'yu hesaplar. $q \ge n$ derecelerinde terimi yoktur, dolayısıyla $q \ge n$ için $H^q(\Omega, \mathcal{O}) = 0$'dır. $W = U_1 \cap \dots \cap U_n$ ve $W_k$, $j \ne k$ olan $U_j$'lerin kesişimi olsun. Kompleksin son iki terimi şunu verir:
$$ H^{n - 1}(\Omega, \mathcal{O}) \cong \mathcal{O}(W)/\bigl(\mathcal{O}(W_1) + \dots + \mathcal{O}(W_n)\bigr) , $$
burada kompleksteki işaretler toplamı değiştirmez. @thm:hart-laurent gereğince her $f \in \mathcal{O}(W)$, $W$'nin kompakt alt kümeleri üzerinde normal yakınsayan bir $\sum_{\nu \in \mathbb{Z}^n} c_\nu z^\nu$ serisidir. $\nu_k \ge 0$ ve $\nu_1, \dots, \nu_{k - 1} < 0$ olan terimleri alın. Bunlar $W_k$'nin kompakt alt kümeleri üzerinde normal yakınsar, çünkü $|z_k|^{\nu_k}$, $|z_k|$ ile büyür. Demek ki toplamları $\mathcal{O}(W_k)$'dedir. Bu, $k = 1, \dots, n$ için geçerlidir ve geriye yalnızca bütün $\nu_j \le -1$ olan terimler kalır. Tersine, @thm:hart-laurent teoreminin 2. maddesi gereğince $\mathcal{O}(W_k)$'deki bir fonksiyonun yalnızca $\nu_k \ge 0$ olan terimleri vardır. Katsayılar tek türlü belirlidir, dolayısıyla bütün $\nu_j \le -1$ olan bir seri, $\mathcal{O}(W_k)$'lerin toplamında ancak $0$ ise bulunur. Bu, ifadeyi ispatlar.
:::

::: solution exr:stei-surface-bundles
1. @thm:stei-surfaces gereğince $X$ Stein'dır. @thm:stei-bundles teoreminin 2. maddesi gereğince $X$ üzerindeki $r$ ranklı her sürekli $E$ vektör demetinin aşikâr olması yeterlidir. @sec:stei-further kısmına göre $X$, boyutu en çok $1$ olan bir $\Gamma$ CW kompleksinin homotopi tipindedir. Demek ki $k \circ h$ özdeşliğe homotop olacak biçimde sürekli $h : X \to \Gamma$ ve $k : \Gamma \to X$ dönüşümleri vardır. O zaman $E \cong (k \circ h)^\ast E = h^\ast(k^\ast E)$'dir ve $E' = k^\ast E$'nin $\Gamma$ üzerinde aşikâr olduğunu gösterelim. Her köşede lifin bir tabanını seçin. $[0, 1]$'e geri çekilen bir ayrıt üzerinde demet aşikârdır, çünkü $[0, 1]$ büzülebilirdir. Demek ki iki ucundaki tabanlar $GL_r(\mathbb{C})$'de iki matristir. @lem:stei-cartan lemmasının ispatında gördüğümüz gibi bu grup yol bağlantılıdır. İki matris arasındaki bir yol, ayrıt üzerindeki her lifin, uçlarda uyan bir tabanını verir. Bütün ayrıtlar birlikte $\Gamma$ üzerinde $r$ kesit verir. Bunlar süreklidir, çünkü bir CW kompleksi üzerindeki bir dönüşüm, her kapalı hücre üzerinde sürekliyse süreklidir. Demek ki $E'$ aşikârdır.
2. $x \in D$ noktalarının çevresindeki haritalarda, $x$'te $0$ olan bir $t_x$ koordinatıyla, ayrık $U_x$ diskleri seçin. $U_x$ üzerinde $f_x = t_x^{m_x}$ ve $U_0 = X \setminus D$ üzerinde $f_0 = 1$ olsun. $U_x \cap U_0 = U_x \setminus \{x\}$ üzerinde oranların sıfırı ve kutbu yoktur. Demek ki bunlar ikinci Cousin probleminin verileridir. Ancak ve ancak oranlarının doğru demeti aşikârsa bir çözümleri vardır ve bu, 1. madde gereğince geçerlidir. Çözüm, $f_x$ ya da $f_0$ ile sıfırı olmayan bir fonksiyonun çarpımıdır, dolayısıyla $x$'teki mertebesi $m_x$'tir ve $D$'nin dışında sıfırı ve kutbu yoktur.
:::

::: solution exr:stei-vanishing-converse
İfade, [@abe2007] içindeki Sonuç 4.6'nın bir durumudur; orada sonuç Laufer'e atfedilir ve Serre'e de gönderme yapılır. Onu $z_j - a_j$ fonksiyonlarının Koszul dizisiyle ispatlıyoruz.

1. $u_j = z_j - a_j$ olsun. $\Lambda_i$, $\mathcal{O}$ üzerinde, tabanı $i$ elemanlı $J \subseteq \{1, \dots, n\}$ kümeleri için $e_J$ sembolleri olan serbest demet olsun; demek ki $N_i = \binom ni$ ile $\Lambda_i \cong \mathcal{O}^{N_i}$'dir. $j_1 < \dots < j_i$ için $e_J = e_{j_1} \wedge \dots \wedge e_{j_i}$ yazarız ve $\partial : \Lambda_i \to \Lambda_{i - 1}$ şu olsun:
$$ \partial(e_{j_1} \wedge \dots \wedge e_{j_i}) = \sum_{k = 1}^i (-1)^{k - 1}u_{j_k} \, e_{j_1} \wedge \dots \widehat{e_{j_k}} \dots \wedge e_{j_i} . $$
O zaman $\alpha \in \Lambda_i$ için $\partial(\alpha \wedge \beta) = \partial\alpha \wedge \beta + (-1)^i\alpha \wedge \partial\beta$'dır. Demek ki $\partial\partial = 0$ ve $\partial(e_j \wedge \beta) = u_j\beta - e_j \wedge \partial\beta$'dır. $a \notin \Omega$ olduğundan $\Omega$'nın her noktasında en az bir $u_j$ tersinirdir. Orada $\partial\beta = 0$ ise $\beta = \partial(u_j^{-1}e_j \wedge \beta)$'dır. Demek ki $0 \to \Lambda_n \to \dots \to \Lambda_1 \to \Lambda_0 = \mathcal{O} \to 0$ dizisi $\Omega$ üzerinde tamdır. $\mathcal{K}_0 = \mathcal{O}$ ve $1 \le i \le n - 1$ için $\mathcal{K}_i$, $\partial : \Lambda_i \to \Lambda_{i - 1}$'in çekirdeği olsun. Bu dönüşümün görüntüsü bir sonrakinin çekirdeğidir, yani $\mathcal{K}_{i - 1}$'dir. Bu, tam dizileri verir ve $\mathcal{K}_{n - 1}$, birebir $\Lambda_n \to \Lambda_{n - 1}$ dönüşümünün görüntüsüdür, dolayısıyla $\mathcal{O}$'ya izomorftur.
2. $2 \le i \le n - 1$ için $i$ numaralı dizi şu tam diziyi verir:
$$ H^{i - 1}(\Omega, \mathcal{O})^{N_i} \to H^{i - 1}(\Omega, \mathcal{K}_{i - 1}) \to H^i(\Omega, \mathcal{K}_i) . $$
İlk grup $0$'dır. Demek ki $H^1(\Omega, \mathcal{K}_1)$, $H^2(\Omega, \mathcal{K}_2)$'nin bir alt grubuna izomorftur ve bu, $H^{n - 1}(\Omega, \mathcal{K}_{n - 1}) \cong H^{n - 1}(\Omega, \mathcal{O}) = 0$'a kadar böyle devam eder. Buna göre $H^1(\Omega, \mathcal{K}_1) = 0$'dır. $i = 1$ numaralı dizi gereğince $(f_j) \mapsto \sum_j u_jf_j$ olan $\mathcal{O}(\Omega)^n \to \mathcal{O}(\Omega)$ dönüşümü örtendir. $1$'in bir ters görüntüsü çözümdür.
3. $\Omega$'nın bir holomorfluk bölgesi olmadığını varsayalım. O zaman @def:dhol-domain tanımındaki gibi öyle $V$ ve $W$ vardır ki her $f \in \mathcal{O}(\Omega)$ için $W$ üzerinde $\tilde f = f$ olan bir $\tilde f \in \mathcal{O}(V)$ vardır. $V \not\subseteq \Omega$ olduğundan bir $a \in V \setminus \Omega$ noktası vardır. 2\. maddenin $f_j$ fonksiyonlarını bu $a$ için alın. $W$ üzerinde $\sum_j (z_j - a_j)\tilde f_j = 1$'dir. Özdeşlik teoremi (@thm:hsev-identity) gereğince bu, bağlantılı $V$ kümesi üzerinde geçerlidir. $a$ noktasında $0 = 1$ der; bu bir çelişkidir.
:::
