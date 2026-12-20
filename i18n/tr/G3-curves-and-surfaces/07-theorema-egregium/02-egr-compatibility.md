---
title: Gauss ve Codazzi-Mainardi denklemleri
source: content/G3-curves-and-surfaces/07-theorema-egregium/02-egr-compatibility.md
source_hash: "5f2bcd8a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğrinin Frenet denklemleri her eğrilik ve burulma için geçerlidir ve @thm:scv-fundamental teoremi, böyle herhangi iki fonksiyondan bir eğri kurar. Yüzeyler için bu geçerli değildir. $E$, $F$, $G$, $e$, $f$, $g$ olmak üzere altı fonksiyon serbestçe seçilemez, çünkü $\mathbf{x}$'in üçüncü türevleri türev alma sırasına bağlı olmamalıdır. Bu kısım bu koşulu üç denkleme dönüştürür.

## Çatının karışık türevleri

$\mathbf{x}_u$ ve $\mathbf{x}_v$'nin her koordinatına uygulanan @thm:schwarz teoremi gereğince,
$$ (\mathbf{x}_{uu})_v = (\mathbf{x}_{uv})_u , \qquad (\mathbf{x}_{uv})_v = (\mathbf{x}_{vv})_u . $$ {#eq:egr-mixed}
Her iki tarafı @eq:egr-frame ve @eq:gmap-weingarten ile açarız. Birinci denklem için çarpım kuralı şunu verir:
$$ (\mathbf{x}_{uu})_v = (\Gamma^1_{11})_v\,\mathbf{x}_u + \Gamma^1_{11}\,\mathbf{x}_{uv} + (\Gamma^2_{11})_v\,\mathbf{x}_v + \Gamma^2_{11}\,\mathbf{x}_{vv} + e_v\,\mathbf{N} + e\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{uv})_u = (\Gamma^1_{12})_u\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uu} + (\Gamma^2_{12})_u\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{uv} + f_u\,\mathbf{N} + f\,\mathbf{N}_u . $$
Şimdi $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$, $\mathbf{x}_{vv}$ vektörlerini @eq:egr-frame ile, $\mathbf{N}_u = a_{11}\mathbf{x}_u + a_{21}\mathbf{x}_v$ ve $\mathbf{N}_v = a_{12}\mathbf{x}_u + a_{22}\mathbf{x}_v$ vektörlerini de bu ifadelerle yazarız. O zaman her iki taraf $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ vektörlerinin doğrusal bileşimidir. Bu üç vektör bir tabandır, bu yüzden iki taraftaki katsayılar eşittir. $\mathbf{x}_v$ ve $\mathbf{N}$ katsayıları bu kısmın iki teoremini verir.

## Gauss denklemi

::: theorem thm:egr-gauss-equation (Gauss denklemi)
Bir haritanın Christoffel sembolleri ve Gauss eğriliği şunu sağlar:
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = -E\,K . $$ {#eq:egr-gauss}
:::

::: proof
$(\mathbf{x}_{uu})_v$ ifadesinde $\mathbf{x}_v$ vektörü dört terimden gelir: $(\Gamma^2_{11})_v\,\mathbf{x}_v$, $\Gamma^1_{11}\mathbf{x}_{uv}$ teriminin $\Gamma^1_{11}\Gamma^2_{12}\,\mathbf{x}_v$ kısmı, $\Gamma^2_{11}\mathbf{x}_{vv}$ teriminin $\Gamma^2_{11}\Gamma^2_{22}\,\mathbf{x}_v$ kısmı ve $e\,a_{22}\,\mathbf{x}_v$. $(\mathbf{x}_{uv})_u$ ifadesinde ise $(\Gamma^2_{12})_u$, $\Gamma^1_{12}\Gamma^2_{11}$, $\Gamma^2_{12}\Gamma^2_{12}$ ve $f a_{21}$ terimlerinden gelir. Böylece @eq:egr-mixed şunu verir:
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = e\,a_{22} - f\,a_{21} . $$
@thm:gmap-weingarten gereğince, $D = EG - F^2$ ile,
$$ e\,a_{22} - f\,a_{21} = \frac{e(fF - gE) - f(eF - fE)}{D} = -E\,\frac{eg - f^2}{D} = -E\,K , $$
Son eşitlik @eq:gcv-formulas gereğincedir.
:::

@eq:egr-gauss denklemine haritanın **Gauss denklemi** (Gauss equation) diyoruz. Sol tarafı yalnızca Christoffel sembollerini ve onların birinci türevlerini içerir, ayrıca $E > 0$'dır. Bu yüzden $K$'yi $E$, $F$, $G$ ve bunların ikinci mertebeye kadar türevleri cinsinden verir. Bu, Theorema Egregium'dur ve @sec:egr-theorem onun sonuçlarını çıkarır. Aynı denklemde $\mathbf{x}_u$ katsayısı, aynı yolla
$$ (\Gamma^1_{12})_u - (\Gamma^1_{11})_v + \Gamma^2_{12}\Gamma^1_{12} - \Gamma^2_{11}\Gamma^1_{22} = F\,K , $$ {#eq:egr-gauss-f}
verir, çünkü $e\,a_{12} - f\,a_{11} = FK$'dir. @eq:egr-mixed denkleminin ikincisi, biri $GK$ için, biri yine $FK$ için olmak üzere iki formül daha verir. Bunlar her harita için geçerlidir ve biz yalnızca @eq:egr-gauss denklemini kullanırız.

::: example ex:egr-gauss-revolution (Bir dönel yüzey için Gauss denklemi)
@ex:egr-revolution gereğince, @prop:gcv-revolution haritasında $\Gamma^1_{12} = \varphi'/\varphi$, $\Gamma^2_{11} = -\varphi\varphi'$ ve diğer bütün semboller sıfırdır. @eq:egr-gauss denkleminin sol tarafı şudur:
$$ 0 + (\varphi\varphi')' - \frac{\varphi'}{\varphi}\,\varphi\varphi' = \varphi'^2 + \varphi\varphi'' - \varphi'^2 = \varphi\varphi'' . $$
$E = \varphi^2$ ile denklem $\varphi\varphi'' = -\varphi^2 K$ biçimini alır, yani $K = -\varphi''/\varphi$. Bu yine @eq:gcv-revolution sonucudur, ama şimdi normal vektör kullanılmadan bulundu.
:::

## Codazzi-Mainardi denklemleri

::: theorem thm:egr-codazzi (Codazzi-Mainardi denklemleri)
Bir haritanın ikinci temel formunun katsayıları şunu sağlar:
$$ \begin{aligned} e_v - f_u &= e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} , \\ f_v - g_u &= e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . \end{aligned} $$ {#eq:egr-codazzi}
:::

::: proof
$\mathbf{N}$ vektörü yalnızca @eq:egr-frame terimlerinde ve $e_v\mathbf{N}$, $f_u\mathbf{N}$ terimlerinde görünür, çünkü $\mathbf{N}_u$ ve $\mathbf{N}_v$ teğettir. $(\mathbf{x}_{uu})_v$ ifadesinde katsayısı $\Gamma^1_{11} f + \Gamma^2_{11} g + e_v$, $(\mathbf{x}_{uv})_u$ ifadesinde ise $\Gamma^1_{12} e + \Gamma^2_{12} f + f_u$ olur. Bunlar eşittir ve bu, @eq:egr-codazzi denkleminin birinci satırı şudur:dır. @eq:egr-mixed denkleminin ikincisinde
$$ (\mathbf{x}_{uv})_v = (\Gamma^1_{12})_v\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uv} + (\Gamma^2_{12})_v\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{vv} + f_v\,\mathbf{N} + f\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{vv})_u = (\Gamma^1_{22})_u\,\mathbf{x}_u + \Gamma^1_{22}\,\mathbf{x}_{uu} + (\Gamma^2_{22})_u\,\mathbf{x}_v + \Gamma^2_{22}\,\mathbf{x}_{uv} + g_u\,\mathbf{N} + g\,\mathbf{N}_u . $$
$\mathbf{N}$ katsayıları $\Gamma^1_{12} f + \Gamma^2_{12} g + f_v$ ve $\Gamma^1_{22} e + \Gamma^2_{22} f + g_u$ olur ve bunlar eşittir. Bu, ikinci satırdır.
:::

@eq:egr-codazzi denklemlerine **Codazzi-Mainardi denklemleri** (Codazzi-Mainardi equations) denir. Bunlar $e$, $f$, $g$ bakımından doğrusaldır ve katsayıları birinci temel form tarafından belirlenir. $\mathbf{N}$'nin karışık türevlerinin denklemi yeni bir şey vermez: yukarıdaki üç denklemden çıkar. @eq:egr-gauss ve @eq:egr-codazzi birlikte yüzeyin [uyumluluk denklemleri]{.idx} olur. @sec:egr-bonnet, koşulların bunlardan ibaret olduğunu gösterir.

::: example ex:egr-codazzi-lines (Eğrilik çizgileri boyunca Codazzi)
Koordinat eğrilerinin eğrilik çizgileri olduğunu, yani $F = f = 0$ olduğunu varsayalım ve bunlar boyunca asli eğrilikler $k_1 = e/E$ ile $k_2 = g/G$ olsun. @eq:egr-christoffel-orthogonal ile @eq:egr-codazzi denkleminin birinci satırı şudur:
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) = \frac{E_v}{2}\,(k_1 + k_2) . $$
$e_v = (k_1E)_v = (k_1)_v E + k_1E_v$ olduğundan bu, $(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$ demektir. Aynı yolla $(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$ bulunur. Yani bir asli eğrilik, diğer eğrilik çizgileri ailesi boyunca ancak metriğin de değiştiği yerde değişebilir.
:::

## Eğriler ile yüzeyler arasındaki fark

Bir eğri için her pürüzsüz $\kappa > 0$ ve $\tau$ gerçekleşir. Bir yüzey için altı katsayı ikinci mertebeden üç denklemi sağlamalıdır ve seçimlerin çoğu başarısız olur.

::: example ex:egr-not-compatible (Hiçbir yüzeye ait olmayan formlar)
Bir disk üzerinde $E = G = 1$, $F = 0$ ve $e = 1$, $f = 0$, $g = 0$ alın. Bütün Christoffel sembolleri sıfırdır, bu yüzden @eq:egr-gauss denklemi $K = 0$ ister ve gerçekten $eg - f^2 = 0$'dır. Codazzi denklemleri $e_v = f_u$ ve $f_v = g_u$ ister ve bunlar da sağlanır. Bunlar, iç normalli, yarıçapı $1$ olan bir silindirin formlarıdır. Şimdi $g$'yi $1$ yapın. O zaman $eg - f^2 = 1$ olur, ama @eq:egr-gauss yine $K = 0$ der. Demek ki hiçbir yüzeyin bu iki formu yoktur.
:::

::: check chk:egr-compatibility
1. @ex:egr-polar içindeki kutupsal düzlem için @eq:egr-gauss denklemini $K = 0$ ile kontrol edin.
2. Bir haritada $E = G = 1$ ve $F = 0$ olsun. Codazzi-Mainardi denklemleri $e$, $f$, $g$ hakkında ne söyler?
:::
