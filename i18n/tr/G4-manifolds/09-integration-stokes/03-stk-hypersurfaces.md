---
title: Yönlendirilebilir hiperyüzeyler
source: content/G4-manifolds/09-integration-stokes/03-stk-hypersurfaces.md
source_hash: "cbe748e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içindeki küre ve simidin bir dış birim normali vardır ve uzayda kurabildiğimiz her kapalı yüzeyin bir normali varmış gibi görünür. N2'deki Möbius şeridinin sürekli bir normali yoktur ama bir kenarı vardır. Bu kısım, $\mathbb{R}^n$ içindeki sınırı olmayan her kompakt hiperyüzeyin yönlendirilebilir olduğunu ve $\mathbb{R}^n$'yi bir içe ve bir dışa ayırdığını ispatlar. Araç, Bölüm 4'teki mod $2$ sayımdır.

## Normal alanlar

$\mathbb{R}^n$ içindeki bir hiperyüzey, boyutu $n - 1$ olan gömülü bir $M$ altmanifoldudur (@def:sie-embedded-submanifold). Her $p \in M$ noktasında normal doğrunun $(T_pM)^\perp$ iki birim vektörü vardır. $T_pM$'ye normal bir $\nu$ birim vektörü $T_pM$'yi yönlendirir: $(\nu, v_1, \dots, v_{n-1})$, $\mathbb{R}^n$'nin pozitif bir tabanı ise $(v_1, \dots, v_{n-1})$ tabanı pozitiftir. İki birim normal, $T_pM$'nin iki yönlendirmesini verir.

::: proposition prop:stk-level-set-orientable (Normal alanlar ve seviye kümeleri) {lean="none: this library has orientations and volume forms, but not this result"}
1. Sürekli bir $N$ birim normal alanı olan bir $M \subseteq \mathbb{R}^n$ hiperyüzeyi yönlendirilebilirdir. $N$ pürüzsüz ise $\mu = (i_N \, dx^1 \wedge \dots \wedge dx^n)|_M$ pozitif bir hacim formudur.
2. $c$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde pürüzsüz bir $f \colon U \to \mathbb{R}$ fonksiyonunun regüler değeri ise $f^{-1}(c)$ seviye kümesi yönlendirilebilirdir ve normali $N = \nabla f / |\nabla f|$'dir.
:::

::: proof
1. Her noktanın yakınında bir dilim haritası (@thm:sie-slice-chart), tanım kümesi bağlantılı olan bir $M$ haritası verir. Bu harita üzerinde $\det(N, \partial_1, \dots, \partial_{n-1})$ süreklidir ve hiçbir yerde $0$ değildir, yani tek bir işareti vardır ve harita pozitif ya da negatiftir. Böylece $N$'nin noktasal yönlendirmesi süreklidir. $\mu$ formu, $T_pM$'nin bir tabanı üzerinde $\det(N, v_1, \dots, v_{n-1})$ değerini alır ve bu değer pozitif tabanlarda pozitiftir.
2. Seviye kümesi, teğet uzayları $\ker df_p = (\nabla f(p))^\perp$ olan bir hiperyüzeydir (@thm:sie-regular-level-set). Dolayısıyla $N$ pürüzsüz bir birim normal alandır ve 1. madde uygulanır.
:::

$f(x) = |x|^2$ için $S^{n-1} = f^{-1}(1)$ küresi $N(p) = p$ normalini, yani dış yönlendirmeyi alır. Dönel simit, $(\sqrt{x^2 + y^2} - R)^2 + z^2 = r^2$ seviye kümesidir. $z$ ekseni dışında kalan açık küme üzerinde $0 < r < R$ için regüler bir seviye kümesidir, dolayısıyla yönlendirilebilirdir.

## Mod 2 sayım

Kompakt bir $M \subseteq \mathbb{R}^n$ hiperyüzeyi, $n \ge 2$ ve $x \notin M$ noktası için şunu tanımlayalım:
$$ u_x \colon M \to S^{n-1}, \qquad u_x(q) = \frac{q - x}{|q - x|} , \qquad W(x) = \deg_2 u_x \in \{0, 1\} . $$ {#eq:stk-winding}
$W(x)$ değeri, @def:pou-mod2-degree içindeki mod $2$ derecedir. $M$ kompakt ve $S^{n-1}$ bağlantılı, aynı boyutlu olduğu için tanımlıdır. $q$ noktası, $x$'ten $y$ yönünde çıkan ışın üzerindeyse $u_x^{-1}(y)$ içindedir. $du_x$ dönüşümü $q$ noktasında ancak ve ancak $y \notin T_qM$ ise, yani ışın $M$'yi $q$'da transversal olarak kesiyorsa örtendir. Dolayısıyla regüler bir $y$ değeri için $W(x)$, $x$'ten $y$ yönünde çıkan ışının $M$ ile kesiştiği noktaların sayısının paritesidir. @fig:stk-hypersurface, bir yüzeyi üç kez kesen bir ışını gösteriyor.

::: figure fig:stk-hypersurface {fig=g4-stk-hypersurface width=1.0}
Mod $2$ sayım. (a) $\mathbb{R}^3$ içinde fasulye biçiminde kompakt bir yüzey, içinde bir $x$ noktası ve $x$'ten çıkan, yüzeyi üç kez kesen bir ışın; yani $W(x) = 1$. (b) Bir düzlem kesiti: dıştaki bir noktadan çıkan ışın eğriyi iki kez, içteki bir noktadan çıkan ışın bir ya da üç kez keser.
:::

::: lemma lem:stk-crossing (Sayım $M$'yi geçerken değişir) {lean="none: the proof is long and is left to a later pass"}
$M \subseteq \mathbb{R}^n$ kompakt bir hiperyüzey olsun, $n \ge 2$.

1. $W$, $\mathbb{R}^n \setminus M$'nin her bileşeni üzerinde sabittir ve $|x|$ büyükken $W(x) = 0$'dır.
2. Öyle bir $s_0 > 0$ vardır ki her $p \in M$, $p$'deki her $\nu$ birim normali ve $0 < |t| \le s_0$ için $p + t\nu$ noktası $M$ üzerinde değildir.
3. Her $p \in M$ ve $p$'deki her $\nu$ birim normali için, $0 < s \le s_0$ iken $W(p + s\nu) \ne W(p - s\nu)$'dir.
:::

::: proof
1. $x$ ve $x'$, $M$ ile kesişmeyen bir yuvarın içindeyse $H(q, t) = u_{(1 - t)x + tx'}(q)$, $u_x$'ten $u_{x'}$'ye pürüzsüz bir homotopidir; dolayısıyla @thm:pou-mod2-degree gereğince $W(x) = W(x')$. Yani $W$ yerel olarak sabittir ve bileşenler üzerinde sabittir. $M$, $R$ yarıçaplı yuvarın içindeyse ve $|x| > R$ ise $u_x$, $x/|x|$ değerini almaz, çünkü $x$'ten bu yönde çıkan ışın yuvarın dışında kalır. Bu değer, ters görüntüsü olmayan regüler bir değerdir; dolayısıyla $W(x) = 0$.

Bir $p \in M$ noktasının yakınında, $p = 0$ ve $T_pM = \mathbb{R}^{n-1} \times \{0\}$ olacak biçimde döndürüp öteleyelim. @thm:sie-slice-chart ve [[implicit-function|kapalı fonksiyon teoremi]] (@thm:implicit-function) gereğince öyle bir $\delta > 0$ vardır ki $C = \{|x'| < \delta, |x_n| < \delta\}$ silindirinde $M$, $h(0) = 0$, $|h| < \delta/4$ ve $|\nabla h| < 1/4$ olan pürüzsüz bir $h$ fonksiyonunun grafiğidir.

2. Öyle olmadığını varsayalım. O zaman $M$'nin $q_k \ne q_k'$ noktaları vardır ve $q_k' - q_k = t_k \nu_k$ olur; burada $\nu_k$, $q_k$'deki bir birim normaldir ve $t_k \to 0$. Kompaktlık gereğince $q_k \to p$ ve $\nu_k \to \nu$ olduğunu varsayabiliriz; $\nu$, $p$'deki bir birim normaldir. $p$'deki silindirde, grafiğin iki noktası arasındaki bir kiriş $|\Delta x_n| \le |\Delta x'|/4$ koşulunu sağlar, yani yönü $\pm\nu = \pm e_n$'den uzak kalır. Bu, $(q_k' - q_k)/|t_k| = \pm\nu_k \to \pm\nu$ ile çelişir.

3. $\nu = e_n$ olan $p$'deki silindiri ve $x_\pm = \pm(\delta/2) e_n$ noktalarını alalım. @thm:pou-sard gereğince $u_{x_+}$'nın, $|y - e_n| < 1/8$ olan regüler bir $y$ değeri vardır. $x_-' = x_+ - \delta y$ ve $0 \le t \le \delta$ için $\sigma(t) = x_-' + ty$ olsun. $\sigma(t)$ ve $y$'nin ilk $n - 1$ koordinatını $\sigma_{x'}(t)$ ve $y'$ ile yazalım. $g(t) = \sigma_n(t) - h(\sigma_{x'}(t))$ fonksiyonu için $g(0) < 0 < g(\delta)$ ve $g' = y_n - \nabla h \cdot y' > 0$ olur. Dolayısıyla $\sigma$, $M$ ile tek bir $q$ noktasında ve transversal olarak kesişir. $x_-'$ noktasından $y$ yönünde çıkan ışın, bu doğru parçası ve onu izleyen $x_+$'dan çıkan ışındır. Böylece $u_{x_-'}^{-1}(y) = u_{x_+}^{-1}(y) \cup \{q\}$ olur, $y$, $u_{x_-'}$'nün regüler bir değeridir ve $W(x_-') \ne W(x_+)$. $x_+$'dan $s e_n$'ye ve $x_-'$'den $x_-$ üzerinden $-s e_n$'ye giden doğru parçaları, $s \le \min(s_0, \delta/2)$ için $C$ içinde grafiğin üstünde ve altında kalır. Böylece 1. madde gereğince $W(se_n) \ne W(-se_n)$ olur. $s_0$'a kadar daha büyük $s$ için $p \pm s\nu$ noktaları, 2. madde gereğince $M$'ye değmeyen doğru parçalarıyla bunlara bağlanır.
:::

## Kompakt hiperyüzeyler yönlendirilebilirdir

::: theorem thm:stk-compact-hypersurface (Kompakt hiperyüzeyler yönlendirilebilirdir) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{R}^n$ içindeki sınırı olmayan her kompakt $M$ hiperyüzeyi yönlendirilebilirdir.
:::

::: proof
Her bileşeni yönlendirmek yeterlidir; öyleyse $M$ bağlantılı olsun ve yönlendirilebilir olmadığını varsayalım. Bir $p \in M$ ve $p$'de bir $\nu_0$ birim normali seçelim. $p$'den çıkan bir $c \colon [0, 1] \to M$ yolu boyunca bir birim normal tek bir biçimde sürdürülebilir. $[0, 1]$'i, görüntüleri sürekli bir birim normal alanı olan bağlantılı kümelerde kalan kısa parçalara bölelim. Her parçada, ortak uçta bir önceki parçayla uyuşan alanı seçelim. $c(1)$'de sürdürülen normal yola bağlı olmasaydı, $M$ üzerinde sürekli bir birim normal alan olurdu ve @prop:stk-level-set-orientable gereğince $M$ yönlendirilebilir olurdu. Dolayısıyla $p$'de, $\nu_0$'ı $\nu(1) = -\nu_0$'a taşıyan bir $c$ döngüsü vardır.

@lem:stk-crossing içindeki $s_0$ ile $\sigma(t) = c(t) + s_0 \nu(t)$ olsun. Bu, $p + s_0 \nu_0$'dan $p - s_0 \nu_0$'a giden bir yoldur ve lemmanın 2. maddesi gereğince $M$'ye değmez. Dolayısıyla 1. madde gereğince $W(p + s_0 \nu_0) = W(p - s_0 \nu_0)$ olur. Bu, 3. maddeyle çelişir.
:::

İspatın fikri, hiperyüzeyden bir yanda ayrılıp öbür yandan geri dönen bir yol, Samelson'a aittir [@samelson1969]. Samelson bunu $\mathbb{R}^n$'nin kapalı alt kümesi olan her hiperyüzey için ispatladı; bu bölüm kompakt durumu onun fikriyle ispatlar. İspat integral kullanmaz ve mod $2$ dereceden öte bir topoloji gerektirmez. $\mathbb{R}P^2$ kompakt ve yönlendirilemez olduğundan (@prop:stk-projective), Bölüm 4'ün Whitney gömme teoreminden sonra duyurduğu gibi $\mathbb{R}^3$ içinde bir hiperyüzey değildir. Düzlemin $(t, v) \mapsto (t + 2\pi, -v)$ ve $(t, v) \mapsto (t, v + 2\pi)$ dönüşümleriyle bölümü olan Klein şişesi, $|v| < \pi/2$ şeridinin görüntüsünü, yani açık bir Möbius şeridini içerir. Dolayısıyla yönlendirilemez ve o da $\mathbb{R}^3$ içinde bir hiperyüzey değildir. N2'deki açık Möbius şeridi $\mathbb{R}^3$ içinde bir hiperyüzeydir ama kompakt değildir.

## Jordan-Brouwer ayırma teoremi

$W$ sayımı ayrıca $M$'nin içini dışından ayırır. Bu, **Jordan-Brouwer ayırma teoremi**dir (Jordan-Brouwer separation theorem).

::: theorem thm:stk-jordan-brouwer (Jordan-Brouwer ayırma teoremi) {lean="none: Mathlib has no Jordan-Brouwer separation theorem"}
$M$, $\mathbb{R}^n$ içinde sınırı olmayan, kompakt ve bağlantılı bir hiperyüzey olsun, $n \ge 2$. O zaman $\mathbb{R}^n \setminus M$'nin tam iki bileşeni vardır: $W = 1$ olan sınırlı bileşen, yani iç, ve $W = 0$ olan sınırsız bileşen, yani dış. $M$ kümesi her ikisinin de sınırıdır.
:::

::: proof
@thm:stk-compact-hypersurface gereğince $M$'nin sürekli bir $N$ birim normal alanı vardır. $M_\pm = \{p \pm tN(p) : p \in M, \ 0 < t \le s_0\}$ kümelerinin her biri $M \times (0, s_0]$'nin görüntüsü olarak bağlantılıdır ve $M$'ye değmez. Dolayısıyla her biri tek bir bileşende yer alır. @lem:stk-crossing gereğince $W$ bunlarda farklı olduğundan iki bileşen birbirinden farklıdır.

$U$ herhangi bir bileşen olsun. Sınırı $M$ içindedir ve $U \ne \mathbb{R}^n$ olduğundan boş değildir. $p$, $U$'nun bir sınır noktası olsun. @lem:stk-crossing ispatındaki $p$ noktasındaki $C$ silindirinde grafiğin üstündeki ve altındaki noktalar, $M_+$ ve $M_-$ noktalarını içeren iki bağlantılı küme oluşturur. Bunlardan biri $U$ ile kesişir, dolayısıyla $U$, $M_+$'yı ya da $M_-$'yi içerir. Böylece tam iki bileşen vardır. $M$'nin her noktası hem $M_+$ hem $M_-$ noktalarının limitidir, dolayısıyla $M$ ikisinin de sınırıdır. Büyük bir yuvarın dışında, $\mathbb{R}^n$ eksi yuvar bağlantılıdır ve $W = 0$'dır; bu yüzden $W = 0$ olan bileşende yer alır ve bu bileşen sınırsızdır. Öbür bileşen yuvarın içinde kalır.
:::

Jordan $n = 2$ durumunu 1887'de ifade edip ispatladı [@jordan1887]. Brouwer 1911'de $\mathbb{R}^n$ içindeki topolojik küreler için ispatladı [@brouwer1911c]. Pürüzsüz hiperyüzeyler için yukarıdaki ispat yeterlidir. $W(x)$ değeri, bir noktanın kapalı bir çokgenin içinde olup olmadığına karar veren bir bilgisayar programının testinde olduğu gibi, bir kesişim sayısının paritesidir.

::: check chk:stk-hypersurfaces
1. $x^2 + y^2 - z^2 = 1$ hiperboloidin bir birim normal alanını bulun.
2. $M$, $\mathbb{R}^2$ içindeki birim çember ve $x = (0.5, 0)$ olsun. $x$'ten $(0, 1)$ yönünde çıkan ışının $M$ ile kesiştiği noktaları sayın ve $W(x)$'i bulun.
3. @thm:stk-compact-hypersurface ispatı, $\mathbb{R}^3$ içindeki kapalı Möbius şeridi için neden başarısız olur?
:::
