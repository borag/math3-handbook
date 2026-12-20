---
title: Hiperbolik sabit noktaların kalıcılığı
source: content/N10-dynamical-systems/04-structural-stability/02-sst-persistence.md
source_hash: "7a039f05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ fonksiyonunun bir sabit noktası, $f(x) - x$ fonksiyonunun bir sıfırıdır. Bu fonksiyonun türevi $Df(p) - I$, $p$ sıfırında tersinir ise fonksiyondaki küçük bir değişiklik sıfırı biraz kaydırır ama yok etmez. Bu, kapalı fonksiyon teoreminin içeriğidir ve $Df(p) - I$ matrisinin tersinir olması, $1$'in $Df(p)$ matrisinin bir özdeğeri olmaması demektir. Hiperbolik bir sabit nokta bunu sağlar ve hiperbolik kalır. Bu kısım her iki olguyu da bir büzülme ile ispatlar, sonra hiperbolik sabit noktaları olan bir aralık difeomorfizmasının yapısal kararlı olduğunu ispatlar.

## Sabit noktalar sürekli kayar

$A$, birim çember üzerinde özdeğeri olmayan bir $n \times n$ matris olsun. $|z| = 1$ için $A - zI$ matrisi tersinirdir ve $z \mapsto \lVert (A - zI)^{-1} \rVert$ çember üzerinde süreklidir, bu yüzden
$$ m(A) = \min_{|z| = 1} \frac{1}{\lVert (A - zI)^{-1} \rVert} > 0 . $$ {#eq:sst-margin}
$\lVert B - A \rVert < m(A)$ ve $|z| = 1$ ise $B - zI = (A - zI)\big( I + (A - zI)^{-1}(B - A) \big)$ olur. $\lVert (A - zI)^{-1}(B - A) \rVert < 1$ olduğundan ikinci çarpan Neumann serisi ile tersinirdir. Yani $B$ matrisinin de birim çember üzerinde özdeğeri yoktur. $A + t(B - A)$, $0 \le t \le 1$, doğru parçası üzerinde hiçbir özdeğer çemberi geçmez ve özdeğerler $t$ ile sürekli hareket eder. Bu yüzden $B$ matrisinin çemberin içinde, $A$ matrisiyle aynı sayıda özdeğeri vardır.

::: theorem thm:sst-persistence (Hiperbolik bir sabit noktanın kalıcılığı)
$f$, $U \subseteq \mathbb{R}^n$ açık kümesinden $\mathbb{R}^n$'ye giden ve hiperbolik bir $p$ sabit noktası olan bir $C^1$ dönüşüm olsun. $A = Df(p)$ ve $L = (A - I)^{-1}$ olsun. Aşağıdaki özelliği sağlayan $r > 0$ ve $\varepsilon > 0$ vardır. $B$, $p$ merkezli ve yarıçapı $r$ olan kapalı yuvar olsun. $B$ üzerinde $d_1(f, g) \le \varepsilon$ koşulunu sağlayan her $g \colon U \to \mathbb{R}^n$ $C^1$ dönüşümünün $B$ içinde tek bir $p_g$ sabit noktası vardır. Bu nokta hiperboliktir, $Dg(p_g)$ matrisinin birim çemberin içinde $A$ ile aynı sayıda özdeğeri vardır ve
$$ \lVert p_g - p \rVert \le 2 \lVert L \rVert \, d_1(f, g) . $$ {#eq:sst-move}
:::

::: proof
$1$, $A$ matrisinin bir özdeğeri olmadığı için $A - I$ tersinirdir. $\eta = \min\big( 1/(4\lVert L \rVert), \, m(A)/3 \big)$ olsun. $Df$ sürekli olduğundan, $B \subseteq U$ ve $x \in B$ için $\lVert Df(x) - A \rVert \le \eta$ olacak biçimde $r$ seçebiliriz. $\varepsilon = \min\big( \eta, \, r/(2\lVert L \rVert) \big)$ ve $\delta = d_1(f, g) \le \varepsilon$ olsun. $L$ tersinir olduğundan, $g$'nin bir sabit noktası şu dönüşümün de bir sabit noktasıdır:
$$ \Phi(x) = x - L\big( g(x) - x \big) , $$
Türevi $D\Phi(x) = I - L(Dg(x) - I) = L\big( (A - I) - (Dg(x) - I) \big) = L(A - Dg(x))$ olur. $x \in B$ için şu eşitsizlik geçerlidir:
$$ \lVert A - Dg(x) \rVert \le \lVert A - Df(x) \rVert + \lVert Df(x) - Dg(x) \rVert \le \eta + \delta \le \frac{1}{2\lVert L \rVert} , $$
dolayısıyla $\lVert D\Phi(x) \rVert \le \frac12$ olur. Yuvar dışbükey olduğundan $\Phi$, $B$ üzerinde $\frac12$ Lipschitz sabitine sahiptir. $f(p) = p$ olduğundan $\Phi(p) - p = -L(g(p) - f(p))$ olur ve bunun normu en çok $\lVert L \rVert \delta$ kadardır. Böylece $x \in B$ için şu eşitsizlik geçerlidir:
$$ \lVert \Phi(x) - p \rVert \le \lVert \Phi(x) - \Phi(p) \rVert + \lVert \Phi(p) - p \rVert \le \frac r2 + \lVert L \rVert \varepsilon \le r , $$
yani $\Phi$, tam olan $B$ kümesini kendi içine gönderir. @thm:cmap-banach gereğince $\Phi$'nin $B$ içinde tek bir $p_g$ sabit noktası vardır. Aynı tahmin $x = p_g$ için $\lVert p_g - p \rVert \le \frac12 \lVert p_g - p \rVert + \lVert L \rVert \delta$ verir ve bu @eq:sst-move eşitsizliğidir. Son olarak $\lVert Dg(p_g) - A \rVert \le \eta + \delta \le 2m(A)/3 < m(A)$ olduğundan, teoremden önceki açıklama gereğince $Dg(p_g)$ hiperboliktir ve çemberin içinde $A$ ile aynı sayıda özdeğeri vardır.
:::

Özellikle bir çukur çukur olarak, bir eyer de aynı boyutlarla eyer olarak kalır ve sabit nokta $g$'ye sürekli bağlıdır. İspat bir algoritma da verir: $\Phi$'yi $p$'den başlayarak yineleyin. Bu, türevi $p$'de sabitlenmiş Newton yöntemidir ve $\frac12$ ya da daha iyi bir hızla yakınsar.

Bir dönüşüm ailesi için kapalı fonksiyon teoremi daha fazlasını söyler. $f_\mu(x)$, $(\mu, x) \in \mathbb{R} \times U$ için $C^1$ olsun ve $p_0$, $f_{\mu_0}$ dönüşümünün, $D_x f_{\mu_0}(p_0)$ matrisinin özdeğeri $1$ olmayan bir sabit noktası olsun. @thm:bder-implicit-function teoremini, $x$'e göre türevi $(\mu_0, p_0)$ noktasında tersinir olan $F(\mu, x) = f_\mu(x) - x$ fonksiyonuna uygulayın. $\mu_0$ yakınında, $f_\mu$ dönüşümünün $p_0$ yakınındaki sabit noktaları bir $C^1$ eğrisi $p(\mu)$ oluşturur ve $f_\mu(p(\mu)) = p(\mu)$ eşitliğinin türevi alınarak şu bulunur:
$$ p'(\mu) = -\big( D_x f_\mu(p(\mu)) - I \big)^{-1} \, \partial_\mu f_\mu(p(\mu)) . $$ {#eq:sst-branch}
Formül, $D_x f_\mu - I$ matrisinin tekil olduğu yerde geçersizdir. Orada, sonraki örnekteki gibi, sabit noktalar çarpışıp yok olabilir.

::: example ex:sst-fold-family (İki katlanması olan bir aile)
$\mathbb{R}$ üzerinde $f_\mu(x) = x + 0.2(\mu + x - x^3)$ olsun. Sabit noktaları $\mu = x^3 - x$ denkleminin çözümleridir ve $f_\mu'(x) = 1 + 0.2(1 - 3x^2)$ olur. $|x| < \sqrt{11/3}$ olan, yani $|\mu| < 5.1$ olan bir sabit nokta, $\mu = \mp 2/(3\sqrt3) = \mp 0.385$ olduğu $x = \pm 1/\sqrt3$ dışında hiperboliktir. $x = \pm\sqrt{11/3}$ noktasında türev $-1$'dir. $|\mu| < 0.385$ için üç sabit nokta vardır: dıştaki ikisi çeker, ortadaki iter. $|\mu| > 0.385$ için bir tane vardır. Her dal boyunca @eq:sst-branch, $p'(\mu) = 1/(3p^2 - 1)$ verir ve bu, katlanmalarda sonsuza gider (@exr:sst-persistence-family).
:::

@fig:sst-persistence içindeki resim, sabit noktaları $(\mu, x)$-düzleminde gösterir. İki katlanmadan uzakta her sabit nokta hiperboliktir ve @thm:sst-persistence teoreminin söylediği gibi $\mu$ ile düzgün biçimde kayar. Bir katlanmada çeken bir sabit nokta ile iten bir sabit nokta buluşur ve katlanmanın ötesindeki $\mu$ değerleri için ikisi de yoktur. Bunlar Bölüm 5'teki eyer-düğüm çatallanmalarıdır.

::: figure fig:sst-persistence {fig=n10-sst-persistence width=0.65}
$f_\mu(x) = x + 0.2(\mu + x - x^3)$ dönüşümünün sabit noktalarının $\mu$'ye göre çizimi, yani $\mu = x^3 - x$ kübiği: çeken (vurgulu) ve iten (kesik çizgili). Program dalları $\mu$ boyunca @thm:sst-persistence büzülmesiyle izler ve kübik üzerinde olduklarını kontrol eder. Hiperbolik oldukları sürece sürekli kayarlar ve $f_\mu'(x) = 1$ olan $\mu = \pm 0.385$ katlanmalarında (kesik dikeylerle açık noktalar) çarpışırlar.
:::

Teorem, asal periyodu $k$ olan hiperbolik bir $p$ periyodik noktasına da uygulanır. Bu nokta $f^k$ dönüşümünün hiperbolik bir sabit noktasıdır (@def:hgr-hyperbolic-fixed-point). $g$, $p$'nin yörüngesinin bir komşuluğunda $f$'ye $C^1$ anlamında yakınsa, $g^k$ de $p$ yakınında $f^k$'ye $C^1$ anlamında yakındır (@exr:sst-periodic-persistence). Böylece $g$'nin $p$ yakınında, periyodu $k$'yi bölen hiperbolik bir periyodik noktası vardır. $g$ yeterince yakınsa asal periyodu $k$'dir, çünkü yörüngesinin noktaları $p$'nin yörüngesindeki $k$ farklı noktanın yakınındadır.

## Bir aralığın difeomorfizmaları

Bir aralıkta, artan bir dönüşümün dinamiğini sabit noktaları belirler. İki komşu sabit nokta arasında her yörünge tek yönde, bunlardan birine doğru hareket eder. Sabit noktaları aynı örüntüde olan iki böyle dönüşüm eşleniktir.

::: lemma lem:sst-fundamental-domain (İçinde sabit nokta yok)
$f$, $[a, b]$ aralığının artan bir homeomorfizması, $g$ de $[c, d]$ aralığının artan bir homeomorfizması olsun. $a < x < b$ için $f(x) > x$ ve $c < y < d$ için $g(y) > y$ olsun. O zaman $[a, b]$ aralığını $[c, d]$ aralığı üzerine gönderen ve $h \circ f = g \circ h$ eşitliğini sağlayan artan bir $h$ homeomorfizması vardır. Aralıkların içinde $f(x) < x$ ve $g(y) < y$ ise de aynısı geçerlidir.
:::

::: proof
$(a, b)$ içinden bir $x_0$ seçin ve $k \in \mathbb{Z}$ için $x_k = f^k(x_0)$ olsun. Dizi artandır. $k \to \infty$ iken limiti $f$'nin $(x_0, b]$ içindeki bir sabit noktasıdır, yani $b$'dir. Benzer biçimde $k \to -\infty$ iken $x_k \to a$ olur. Böylece $I_k = [x_k, x_{k+1})$ aralıkları $(a, b)$ aralığını çakışmadan örter. Aynısını $g$ için, $(c, d)$ içindeki bir $y_0$ için $y_k = g^k(y_0)$ noktalarıyla yapın. Bu noktalar $d$'ye ve $c$'ye yaklaşır. $h_0$, $[x_0, x_1]$ aralığını $[y_0, y_1]$ aralığı üzerine gönderen herhangi bir artan homeomorfizma olsun, örneğin doğrusal olan. Şunu tanımlayın:
$$ h(x) = g^k\big( h_0( f^{-k}(x) ) \big) \quad \text{şu değerler için: } x \in I_k , \qquad h(a) = c , \quad h(b) = d . $$
$I_k$ üzerinde $h$, $[y_k, y_{k+1})$ üzerine artan bir homeomorfizmadır ve parçalar birbirine uyar: $I_k$ içinde $x$, $x_{k+1}$'e doğru artarken $h(x) \to g^k(h_0(x_1)) = y_{k+1} = h(x_{k+1})$ olur. Böylece $h$, $[a, b]$ aralığını $[c, d]$ aralığı üzerine gönderen artan bir birebir örten dönüşümdür, dolayısıyla bir homeomorfizmadır. $x \in I_k$ için $f(x) \in I_{k+1}$ olur ve şu eşitlik elde edilir:
$$ h(f(x)) = g^{k+1}\big( h_0( f^{-k-1}(f(x)) ) \big) = g\big( g^k( h_0( f^{-k}(x) ) ) \big) = g(h(x)) . $$
İkinci durum, $f^{-1}$ ve $g^{-1}$ için birinci durumdur.
:::

İspat, bir eşlenikliğin ne kadar serbest olduğunu gösterir: $[x_0, f(x_0)]$ temel bölgesi üzerindeki $h_0$ keyfidir. Özellikle $f$ ve $g$ pürüzsüz olsa bile eşlenikliğin pürüzsüz olması gerekmez, çünkü $h$'nin $a$ ve $b$ noktalarında türevlenebilir olması için bir neden yoktur.

::: theorem thm:sst-interval (Bir aralığın kararlı difeomorfizmaları)
$f$, $[0, 1]$ aralığının, bütün sabit noktaları hiperbolik olan artan bir $C^1$ difeomorfizması olsun, yani her $p$ sabit noktasında $f'(p) \ne 1$ olsun. O zaman $f$ yapısal kararlıdır.
:::

::: proof
$0$ ve $1$ uç noktaları sabittir. Hiperbolik bir sabit nokta yalıtılmış olduğundan, kompaktlık gereğince sonlu sayıda sabit nokta vardır: $0 = p_0 < p_1 < \cdots < p_m = 1$. Her $(p_{i-1}, p_i)$ üzerinde $f(x) - x$ fonksiyonunun sıfırı yoktur, bu yüzden sabit bir $s_i$ işareti vardır. $f'(p_i) \ne 1$ olduğundan $f(x) - x$ fonksiyonu her iç $p_i$ noktasında işaret değiştirir, yani işaretler sırayla değişir.

$r > 0$ sayısını $p_i$ noktaları arasındaki aralıkların yarısından küçük olacak ve her $J_i = [p_i - r, p_i + r] \cap [0, 1]$ üzerinde $|f'(x) - 1| \ge c_1 > 0$ olacak biçimde seçin. $J_i$ kümelerinin birleşiminin dışında, kompaktlık gereğince $|f(x) - x| \ge c_2 > 0$ olur. $g$, $d_1(f, g) < \varepsilon = \min(c_1, c_2, c_1 r)$ olan, $[0, 1]$ aralığının artan bir difeomorfizması olsun. $d_1(f, g) < \min_{[0, 1]} f'$ olan her $C^1$ dönüşüm $g$ için $g' > 0$ olur, dolayısıyla $f$ yakınında $g$'nin artan olma koşulu kendiliğinden sağlanır. O zaman $g(x) - x$ fonksiyonunun $J_i$ kümelerinin dışında sıfırı yoktur ve işareti $f(x) - x$ ile aynıdır. $J_i$ üzerinde türevi $g' - 1$, $f' - 1$ ile aynı işaretlidir ve sıfırı yoktur, bu yüzden $g(x) - x$ kesin monotondur ve orada en çok bir sıfırı vardır. $J_i$ aralığının $(0, 1)$ içindeki uç noktalarında $|f(x) - x| \ge c_1 r \ge \varepsilon > |g(x) - f(x)|$ olduğundan, $g(x) - x$ orada $f(x) - x$ ile aynı işaretlidir ve bu işaret $J_i$ boyunca değişir. Böylece $g$'nin her $J_i$ içinde tek bir $q_i$ sabit noktası vardır, $q_0 = 0$ ve $q_m = 1$ olur ve $g(x) - x$ fonksiyonu $(q_{i-1}, q_i)$ üzerinde $s_i$ işaretini taşır.

@lem:sst-fundamental-domain, $[p_{i-1}, p_i]$ üzerinde $f$'ye ve $[q_{i-1}, q_i]$ üzerinde $g$'ye uygulandığında, $[p_{i-1}, p_i]$ aralığını $[q_{i-1}, q_i]$ aralığı üzerine gönderen ve $h_i \circ f = g \circ h_i$ eşitliğini sağlayan artan bir $h_i$ homeomorfizması verir. $h_i$ dönüşümleri ortak uç noktalarda uyuşur, çünkü her biri $p_i$'yi $q_i$'ye gönderir. Birlikte, $h \circ f = g \circ h$ eşitliğini sağlayan $[0, 1]$ aralığının bir $h$ homeomorfizmasını oluştururlar.
:::

Koşul çıkarılamaz. $f'(p) = 1$ olan bir sabit nokta yakınında, $f$'de yapılan küçük bir değişiklik sabit noktalar yaratabilir ya da yok edebilir (@exr:sst-cubic, @exr:sst-linear-line). Bu, @sec:sst-morse-smale kısmındaki Morse-Smale sistemlerinin bir boyutlu durumudur.

::: check chk:sst-persistence
1. $f(x) = 2x$ ve $g(x) = 2x + \delta \cos x$ için, $g$'nin $0$ yakınındaki sabit noktasını @eq:sst-move ile tahmin edin ve bunu $\Phi$'nin $0$'dan başlayan yinelemesinin bir adımıyla karşılaştırın.
2. @ex:sst-fold-family örneğinde $f_{0.2}$ dönüşümünün kaç sabit noktası vardır ve bunlardan hangileri çeker?
3. @thm:sst-interval teoreminin ispatı neden yalnızca $\varepsilon \le c_1$ değil, $\varepsilon \le c_1 r$ koşuluna da ihtiyaç duyar?
:::
