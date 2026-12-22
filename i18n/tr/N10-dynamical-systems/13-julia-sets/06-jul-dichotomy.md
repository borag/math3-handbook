---
title: Bağlantılı ya da toz
source: content/N10-dynamical-systems/13-julia-sets/06-jul-dichotomy.md
source_hash: "81f5bf22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mandelbrot kümesi ilk olarak parametrelerin bir haritası olarak çizildi, ama aynı zamanda şekillerin bir kataloğudur. $c$'nin $M$ içinde olup olmaması $K_c$'nin şeklini belirler ve yalnızca iki tür şekil vardır.

::: theorem thm:jul-dichotomy (İkilik)
$c \in M$ ise $K_c$ ve $J_c$ bağlantılıdır. $c \notin M$ ise $K_c = J_c$ olur ve bu küme Cantor kümesine homeomorftur.
:::

Fatou ve Julia'ya ait bu teoremi tam bir ispat vermeden ifade ediyoruz [@carleson1993; @milnor2006]. Fikir şudur. $R$ kaçış yarıçapı olsun ve $W_n = f^{-n}(D_R)$ yazalım. Böylece $K_c = \bigcap_n W_n$ ve $W_0 \supseteq W_1 \supseteq \cdots$ olur. Tek bir kapalı eğriyle sınırlanmış bir bölgenin $z \mapsto z^2 + c$ altındaki ters görüntüsü, bölge kritik değer $c$'yi içeriyorsa yine böyle tek bir bölgedir. İçermiyorsa birbirinden ayrık iki bölgedir. $0 \in K_c$ ise $c = f(0)$ her $W_n$ içindedir. Bu yüzden her $W_{n+1} = f^{-1}(W_n)$ bağlantılıdır ve iç içe kompakt bağlantılı kümelerin kesişimi bağlantılıdır. $0 \notin K_c$ ise bir $W_n$ kümesi $c$'yi içermez ve bu adımdan sonra her parça ikiye ayrılır. @fig:jul-escape içindeki $c$ için bu, $33$. adımdan itibaren olur (@pit:jul-grid). $c = i$ için $0$'ın yörüngesi iten bir çevrime düşer (@exr:jul-misiurewicz). O zaman $K_i$ bağlantılıdır ve iç noktası yoktur, yani $K_i = J_i$ olur. Bu, @fig:jul-opening içindeki ağaçtır [@carleson1993]. İkinci iddianın ispatı bu bölümün kapsamından fazlasını ister. Bu kısmın geri kalanında, $|c|$ parçaların sabit bir hızla küçülmesine yetecek kadar büyük olduğunda ikinci yarıyı gerçekleştiririz.

::: theorem thm:jul-cantor (Cantor Julia kümeleri)
$|c| \ge (3 + \sqrt6)/2 = 2.724745$ olsun. O zaman $K_c = J_c$ olur ve $h \circ \sigma = f_c \circ h$ eşitliğini sağlayan bir $h \colon \Sigma_2 \to K_c$ homeomorfizması vardır. Burada $\Sigma_2$, @def:symb-sequence-space içindeki dizi uzayı, $\sigma$ ise kaydırmadır (@def:symb-shift). Özellikle $K_c$ Cantor kümesine homeomorftur.
:::

Aynı sonuç her $|c| > 2$ için de geçerlidir [@carleson1993; @milnor2006]. @exr:jul-cantor-extend aynı ispatla sınırı $(5 + 2\sqrt5)/4 = 2.368034$ değerine indirir. Tüm aralık için @thm:jul-dichotomy arkasındaki fikirler gerekir.

::: proof
$r = |c| - \frac12$ olsun. $|c|$ üzerindeki sınır nedeniyle $r^2 - r \ge |c|$ ve $r > 1$ olur. $D$, $|z| \le r$ kapalı diski olsun.

1. Kaçış. $|z| > r$ için, $-|c| - r \ge -r^2$ olduğundan,
$$ |f(z)| - r \ge |z|^2 - |c| - r \ge |z|^2 - r^2 \ge 2r(|z| - r) . $$
Yani $r$'nin ötesindeki uzaklık her adımda en az $2r > 1$ katına çıkar ve $D$'den çıkan her yörünge kaçar. Dolayısıyla $K_c \subseteq D$ ve $f^{-1}(D) \subseteq D$ olur.
2. İki dal. $z \in D$ ise $u = z - c$, merkezi $-c$ ve yarıçapı $r$ olan $D'$ diskindedir ve $|u| \ge |c| - r = \frac12$ olur. $r < |c|$ olduğundan $D'$, $\{ tc : t \ge 0 \}$ ışınını kesmez. $-c = |c| e^{i\theta}$ yazalım ve ışının dışındaki $u$ için $g(u) = \sqrt{|u|}\, e^{i\varphi/2}$ tanımlayalım. Burada $\varphi$, $u$'nun $(\theta - \pi, \theta + \pi)$ aralığındaki argümanıdır. O zaman $g$ süreklidir, $g(u)^2 = u$ olur ve değerleri $0$'dan geçen bir açık yarı düzlem $H$ içindedir. $(g(u) - g(v))(g(u) + g(v)) = u - v$ ve $g(u) + g(v) \ne 0$ bağıntılarından $g'(v) = 1/(2g(v))$ bulunur.
3. İki parça. $z \in D$ için ters görüntüler $G_0(z) = g(z - c)$ ve $G_1(z) = -g(z - c)$ olur. Dolayısıyla $f^{-1}(D) = V_0 \cup V_1$ olur, burada $V_i = G_i(D)$ ve $V_0 \subseteq H$, $V_1 \subseteq -H$ ayrıktır. 1. adıma göre ikisi de $D$ içindedir.
4. Büzülme. $D$ üzerinde $|G_i'(z)| = 1/(2\sqrt{|z - c|}) \le \kappa = 1/(2\sqrt{|c| - r}) = 1/\sqrt2$ olur. $G_i$'nin düzlem dönüşümü olarak türevi, normu $|G_i'(z)|$ olan $G_i'(z)$ ile çarpmadır. $D$ dışbükey olduğundan ortalama değer eşitsizliği (@thm:bder-mean-value) $D$ üzerinde $|G_i(z) - G_i(w)| \le \kappa |z - w|$ verir.
5. Kodlama. $w = w_0 \cdots w_{n-1}$ kelimesi için $V_w = G_{w_0} \circ \cdots \circ G_{w_{n-1}}(D)$ olsun. Bu, $j < n$ için $f^j(z) \in V_{w_j}$ olan $z \in D$ kümesidir. Küme kompakttır, boş değildir ve çapı en çok $2r\kappa^n$'dir. $s \in \Sigma_2$ için $V_{s_0 \cdots s_{n-1}}$ kümeleri iç içedir. Bu yüzden @cor:cpt-nested-compact gereğince tek bir $h(s)$ noktasında kesişirler ve bu noktanın yörüngesi $D$ içinde kalır, yani $h(s) \in K_c$ olur.
6. Eşleniklik. $z \in K_c$ ise her $f^j(z)$, $K_c \subseteq f^{-1}(D) = V_0 \cup V_1$ içindedir ve ikisinden yalnızca birindedir. Güzergâhı $s$ için $h(s) = z$ olur ve başka hiçbir dizi bunu sağlamaz, yani $h$ birebir örtendir. $s$ ve $t$ ilk $n$ teriminde aynıysa $|h(s) - h(t)| \le 2r\kappa^n$ olur, yani $h$ süreklidir. $\Sigma_2$ kompakt olduğundan $h$ bir homeomorfizmadır. $f \circ G_{s_0}$ birim dönüşüm olduğundan $f(V_{s_0 \cdots s_n}) = V_{s_1 \cdots s_n}$ olur ve bu $f(h(s)) = h(\sigma(s))$ verir.
7. İç nokta yok. @prop:symb-cantor gereğince $\Sigma_2$ ve dolayısıyla $K_c$ Cantor kümesine homeomorftur. Bir disk bağlantılıdır, bu yüzden $K_c$ içinde yer almaz. Yani $K_c$'nin iç noktası yoktur ve $J_c = K_c$ olur.
:::

Bu ispat, @thm:symb-logistic içindeki $4$'ün ötesindeki lojistik dönüşüm ispatının karmaşık biçimidir. Orada iki parça aralıktı ve büzülme $|f'| > 1$ eşitsizliğinden geliyordu. Burada iki parça $f^{-1}(D)$'nin iki kısmıdır ve büzülme $|G_i'| = 1/(2|G_i|)$ eşitliğinden gelir. $V_0$ ve $V_1$, $0$'dan uzak olduğu için bu değer küçüktür. Gerçek $c \le -(3 + \sqrt6)/2$ için Cantor kümesi doğru üzerindedir. $\beta = \frac12 + \sqrt{\frac14 - c}$ olsun, yani $\beta^2 = \beta - c$ olur. $|c|$ üzerindeki sınır $\beta \le r$ ile aynıdır, bu yüzden $I = [-\beta, \beta]$ aralığı $D$ içindedir. $x \in I$ için $0 < x - c \le \beta^2$ olur, dolayısıyla $G_0(x) = \sqrt{x - c}$ ve $G_1(x) = -\sqrt{x - c}$ değerleri $I$ içindedir. Bu yüzden her $s \in \Sigma_2$ için $V_{s_0 \cdots s_{n-1}} \cap I$ kümeleri kompakttır, iç içedir ve boş değildir. Ortak noktaları $h(s)$, $I$ içindedir. Yani $K_c \subseteq I$ olur. @eq:jul-logistic-parameter gereğince $c < -2$, $\mu > 4$ değerine karşılık gelir ve $K_c$, @thm:symb-logistic içindeki $\Lambda$ Cantor kümesidir, yalnızca başka koordinatlarda. Aynısı her gerçek $c < -2$ için de geçerlidir [@milnor2006].

@fig:jul-cantor içindeki resim, $|c| = 2.5$ olan $c = -1.5 + 2i$ için yapının ilk üç düzeyini gösterir. Bu $c$, @exr:jul-cantor-extend aralığındadır ve orada $r = 2.2$, $\kappa = 0.9129$ olur.

::: figure fig:jul-cantor {fig=n10-jul-cantor panels=1 width=0.8}
$c = -1.5 + 2i$ için $K_c$. Çember, $r = 2.2$ olan $D_r$ diskini sınırlar. İçinde $f^{-1}(D_r)$'nin iki parçası $V_0$ ve $V_1$, $f^{-2}(D_r)$'nin $4$ parçası ve $f^{-3}(D_r)$'nin $8$ parçası yer alır. Düzey arttıkça renkler koyulaşır. Noktalar: $K_c$'nin ters yinelemeyle elde edilen $300$ noktası.
:::

@fig:jul-opening içindeki dördüncü küme, $c = -0.8 + 0.4i$ için, aralığın öbür ucunda yer alır. Burada $|c| = 0.8944$ olup yukarıdaki ispatın sınırlarının çok altındadır. Bu yüzden $K_c$'nin bir Cantor kümesi olduğunu yalnızca @thm:jul-dichotomy söyler. $0$'ın yörüngesi $D_2$'yi ilk kez $7$. adımda terk eder. Böylece $c = f(0)$, $W_5$ içindedir ama $W_6$ içinde değildir ve $W_7$, iki parçaya ayrılan ilk bölgedir. @fig:jul-escape içindeki $c$ için ilk ayrılma ancak $33$. adımda gelir ve parçalar o zaman bir ızgarada ayırt edilemeyecek kadar yakındır.

## M hakkında bilinenler

İkilik, $M$'yi $J_c$'nin bağlantılı olduğu $c$ değerlerinin kümesi yapar. Mandelbrot onu 1980'de bilgisayarla, $z \mapsto \lambda z(1 - z)$ dönüşümü için $\lambda$ değerlerinin kümesi olarak çizdi [@mandelbrot1980]. Brooks ve Matelski onu 1978'de, Möbius dönüşümleri gruplarını inceleyen bir çalışmada çizmişti. Bu çalışma 1981'de yayımlandı [@brooks1981]. O zamanın çıktılarında ana gövdeden ayrı görünen lekeler vardı. Douady ve Hubbard $M$'nin bağlantılı olduğunu ispatladı. Demek ki adalar gövdeye çizilemeyecek kadar ince iplerle bağlıdır [@douady1982; @douady1984]. Shishikura, $\partial M$'nin Hausdorff boyutunun $2$ olduğunu, yani düzlemin bir alt kümesinin alabileceği en büyük değer olduğunu ispatladı [@shishikura1998]. $M$'nin yerel bağlantılı olup olmadığı hâlâ açıktır. Olumlu bir cevap, $M$'yi parçalarının kombinatoriğiyle tamamen tanımlardı.

::: check chk:jul-dichotomy
1. $c = i$ için $K_c$ bağlantılı mıdır? $c = 3i$ için?
2. İspatta $V_0 \cap V_1$ neden boştur?
3. $K_c$'nin hangi noktası $(0, 0, \ldots)$ sabit dizisine karşılık gelir?
:::
