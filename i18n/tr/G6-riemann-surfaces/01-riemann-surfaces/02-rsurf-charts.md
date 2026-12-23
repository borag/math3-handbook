---
title: "Haritalar ve karmaşık yapılar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/02-rsurf-charts.md
source_hash: "e0cf4318"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann yüzeyi, her noktasının yakınında $\mathbb{C}$'nin bir açık kümesine benzeyen bir uzaydır; bu benzerlik öyledir ki “holomorf” sözcüğü uzay üzerinde anlam kazanır. G4, pürüzsüz manifoldları geçiş dönüşümleri pürüzsüz olan haritalardan kurdu. Burada geçiş dönüşümleri holomorftur ve aynı akıl yürütmeler işler.

## Haritalar ve atlaslar

::: definition def:rsurf-complex-chart (Karmaşık harita)
$X$ bir topolojik uzay olsun. Bir $U \subseteq X$ açık kümesinden bir $V \subseteq \mathbb{C}$ açık kümesi üzerine giden bir $\varphi \colon U \to V$ homeomorfizmasına $X$ üzerinde bir **karmaşık harita** (complex chart) denir. $\varphi_1 \colon U_1 \to V_1$ ve $\varphi_2 \colon U_2 \to V_2$ iki karmaşık harita olsun ve [[transition-map|geçiş dönüşümleri]] şöyle yazılsın:
$$ \varphi_{2} \circ \varphi_1^{-1} \colon \varphi_1(U_1 \cap U_2) \to \varphi_2(U_1 \cap U_2) $$ {#eq:rsurf-transition}
$U_1 \cap U_2$ boş ise ya da bu dönüşüm holomorf ise iki haritaya uyumlu denir.
:::

::: lean def:rsurf-complex-chart
:::

Geçiş dönüşümü, $\mathbb{C}$'nin açık kümeleri arasında birebir örten bir dönüşümdür. Holomorfsa yalınkattır, bu yüzden $\varphi_1 \circ \varphi_2^{-1}$ tersi de @thm:argp-inverse gereğince holomorftur. Demek ki uyumluluk simetriktir ve uyumlu haritaların geçiş dönüşümleri, türevi sıfırdan farklı olan biholomorf dönüşümlerdir. @fig:rsurf-charts uyumlu iki haritayı gösterir.

::: figure fig:rsurf-charts {fig=g6-rsurf-charts width=0.85}
Bir $X$ yüzeyi üzerinde, $U_1$ ve $U_2$ tanım kümeleri kesişen $\varphi_1$ ve $\varphi_2$ haritaları. Kesişim, $\mathbb{C}$'nin iki kopyasındaki boyalı $\varphi_1(U_1 \cap U_2)$ ve $\varphi_2(U_1 \cap U_2)$ kümelerine gider ve $\varphi_2 \circ \varphi_1^{-1}$ geçiş dönüşümü bunları birbirine bağlar.
:::

::: definition def:rsurf-holomorphic-atlas (Holomorf atlas ve karmaşık yapı)
$X$ üzerindeki karmaşık haritalardan oluşan bir aileye, haritaların tanım kümeleri $X$'i örtüyorsa ve haritalar ikişer ikişer uyumluysa $X$ üzerinde bir **holomorf atlas** (holomorphic atlas) denir. Bir holomorf atlas, daha büyük bir holomorf atlasın içinde yer almıyorsa maksimaldir. $X$ üzerindeki maksimal bir holomorf atlasa $X$ üzerinde bir **karmaşık yapı** (complex structure) denir.
:::

::: lean def:rsurf-holomorphic-atlas
:::

Her $\mathcal{A}$ holomorf atlası yalnız bir maksimal atlasın içindedir. Bu maksimal atlas, $\mathcal{A}$'nın her haritasıyla uyumlu olan bütün karmaşık haritalardan oluşur. İki atlas, ancak ve ancak birleşimleri holomorf bir atlas ise aynı karmaşık yapıyı verir. Bunlar @thm:smf-maximal-atlas teoreminin ifadeleridir ve ispatı, “pürüzsüz” yerine “holomorf” konarak buraya taşınır. Kontrol edilmesi gereken tek nokta, yeni haritaların birbiriyle uyumlu olduğudur. $\psi_1$ ve $\psi_2$, $\mathcal{A}$'nın bütün haritalarıyla uyumlu olsun ve $x$ iki tanım kümesinde de bulunsun. $\mathcal{A}$'nın $x$'teki bir $\varphi$ haritasını alın. $\psi_1(x)$ yakınında $\psi_2 \circ \psi_1^{-1} = (\psi_2 \circ \varphi^{-1}) \circ (\varphi \circ \psi_1^{-1})$ olur; bu, holomorf dönüşümlerin bir bileşkesidir. Holomorfluk yerel bir özelliktir, bu yüzden $\psi_2 \circ \psi_1^{-1}$ holomorftur.

Demek ki uygulamada bir karmaşık yapı tek bir atlasla verilir, bu atlasın çoğu zaman iki ya da üç haritası vardır ve yapıyı bu atlasla adlandırırız. Yapının bir haritası bir yerel koordinattır. $\varphi(p) = 0$ olan bir $\varphi$ haritası $p$ merkezlidir ve çoğu zaman hem $\varphi$ için hem de onun değerleri için $z$ yazarız.

## Riemann yüzeyleri

::: definition def:rsurf-riemann-surface (Riemann yüzeyi)
Sayılabilir bir tabanı olan bağlantılı bir $X$ [[hausdorff-space|Hausdorff uzayına]], $X$ üzerindeki bir karmaşık yapıyla birlikte, bir **Riemann yüzeyi** (Riemann surface) denir.
:::

::: lean def:rsurf-riemann-surface
:::

$\{ \mathrm{id} \}$ atlasıyla $\mathbb{C}$ düzlemi bir Riemann yüzeyidir. İçermenin verdiği tek haritayla $\mathbb{C}$'nin bağlantılı her açık kümesi de öyledir. $\mathbb{C}$ kümesi üzerindeki $\{ \bar{z} \}$ atlası ikinci bir karmaşık yapı verir, çünkü $\bar{z}$, $z$'nin holomorf bir fonksiyonu değildir. Ama $z \mapsto \bar z$ eşlenik alma dönüşümü bir yapıyı ötekine taşır, bu yüzden iki yüzey, noktaların yeniden adlandırılması farkıyla aynıdır. Kısım 1.5 bunu kesinleştirir.

Hausdorff koşulu kendiliğinden sağlanmaz. $\mathbb{C}$'nin iki kopyasını alın ve onları $\mathbb{C} \setminus \{ 0 \}$ üzerinde birim dönüşümle yapıştırın. Bölüm uzayının, ayrık komşulukları olmayan iki orijini vardır ve $\mathbb{C}$'nin iki kopyası holomorf bir atlas verir. Bağlantılılık bir uzlaşım konusudur. Karmaşık yapısı olan bir uzay, açık bağlantılı bileşenlerin bir birleşimidir ve bunların her biri, sayılabilir bir tabanı olan bir Hausdorff uzayıysa bir Riemann yüzeyidir.

::: proposition prop:rsurf-orientable (Riemann yüzeyleri yönlendirilebilir yüzeylerdir) {lean="none: Mathlib has orientations of vector spaces only, not of manifolds"}
$X$ bir Riemann yüzeyi olsun. Her karmaşık haritayı $\mathbb{R}^2$'ye giden bir dönüşüm olarak okuyun. O zaman $X$'in haritaları pürüzsüz bir atlas oluşturur, dolayısıyla $X$ pürüzsüz bir $2$-manifolddur. Her geçiş dönüşümünün Jacobi determinantı pozitiftir, dolayısıyla atlas bir [[oriented-atlas|yönlendirilmiş atlastır]] ve $X$ yönlendirilebilirdir.
:::

::: proof
Tanım gereğince $X$ topolojik bir $2$-manifolddur. Holomorf bir fonksiyon, $\mathbb{R}^2$'nin açık kümeleri arasında bir dönüşüm olarak pürüzsüzdür, bu yüzden haritalar pürüzsüz uyumludur ve pürüzsüz bir atlas oluşturur (@def:smf-atlas). $f = u + i v$ bir geçiş dönüşümü olsun. $u_x = v_y$ ve $u_y = -v_x$ Cauchy-Riemann denklemleri gereğince Jacobi determinantı şudur:
$$ \det \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} = u_x v_y - u_y v_x = u_x^2 + v_x^2 = |f'|^2 . $$ {#eq:rsurf-jacobian}
Geçiş dönüşümleri için $f' \neq 0$'dır, bu yüzden bu sayı pozitiftir. Demek ki atlas yönlendirilmiştir (@def:stk-oriented-atlas) ve @def:stk-orientation anlamında bir yönlendirme tanımlar.
:::

Bir Riemann yüzeyine her zaman, her karmaşık haritanın pozitif olduğu @prop:rsurf-orientable yönlendirmesini veririz. Möbius şeridi ya da $\mathbb{R}P^2$ gibi yönlendirilemeyen pürüzsüz bir yüzeyin karmaşık yapısı yoktur.

## Sayılabilir taban

@def:rsurf-riemann-surface içindeki sayılabilir taban, Kesim II'deki birimin ayrışımları için gereklidir. Riemann yüzeyleri için bu fazladan bir koşul değildir. Radó 1925'te, karmaşık yapısı olan her bağlantılı Hausdorff uzayının sayılabilir bir tabanı olduğunu ispatladı [@rado1925]. Bunu burada ispatlamıyoruz; @exr:rsurf-rado bir ispatın ana hatlarını verir. Karmaşık yapı önemlidir. Prüfer yüzeyi, sayılabilir tabanı olmayan, bağlantılı ve pürüzsüz bir Hausdorff yüzeyidir, bu yüzden Radó teoremi gereğince karmaşık yapısı yoktur.

::: check chk:rsurf-charts
1. $\mathbb{C}$ üzerindeki $z$ ve $2z + 1$ haritalarının uyumlu olduğunu, $z$ ile $z|z|$'nin ise uyumlu olmadığını gösterin.
2. $f(z) = z^2$ olmak üzere $f = u + iv$ olsun. $(u, v)$'nin $z = 1 + i$ noktasındaki Jacobi determinantını hesaplayın ve $|f'(z)|^2$ ile karşılaştırın.
3. $\mathcal{A}$'nın her haritasıyla uyumlu olan bir harita, neden $\mathcal{A}$'nın maksimal atlasının her haritasıyla da uyumludur?
:::
