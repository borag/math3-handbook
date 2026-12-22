---
title: Tuzak bölgeleri
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/05-pbt-trapping.md
source_hash: "434ff5a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:pbt-poincare-bendixson teoremini kullanmak için, bir kompakt kümede kalan bir çözüme ve onun limit kümesinin neden hiçbir denge noktası içermediğine dair bir gerekçeye ihtiyacımız var. İkisi de akışın girip çıkamadığı bir bölgeden gelir.

::: definition def:pbt-trapping (Tuzak bölgesi)
@eq:pbt-system için bir **tuzak bölgesi** (trapping region), pozitif değişmez olan bir $K \subseteq W$ kompakt kümesidir: her $\boldsymbol{\xi} \in K$ ve $t \ge 0$ için $\varphi_t(\boldsymbol{\xi})$ vardır ve $K$ içinde kalır.
:::

::: lean def:pbt-trapping
:::

Sınırı kontrol etmek yeterlidir.

::: lemma lem:pbt-boundary (Sınırı kontrol etmek)
$K \subseteq W$ kompakt olsun ve $K$'nin sınırındaki her $\mathbf{q}$ noktası için, $0 \le t < \delta$ iken $\varphi_t(\mathbf{q}) \in K$ olacak şekilde bir $\delta > 0$ bulunsun. O zaman $K$ bir tuzak bölgesidir.
:::

::: proof
$\boldsymbol{\xi} \in K$ olsun ve $t^*$, varlık aralığındaki $s$ zamanlarının, $0 \le t \le s$ için $\varphi_t(\boldsymbol{\xi}) \in K$ olacak şekildeki en küçük üst sınırı olsun. Çözüm $K$ kompakt kümesinde kaldığı sürece @thm:exu-blowup gereğince sona eremez. Bu yüzden $t^* < \infty$ ise çözüm $t^*$ anında vardır ve $K$ kapalı olduğundan $\mathbf{q} = \varphi_{t^*}(\boldsymbol{\xi}) \in K$ olur. $\mathbf{q}$, $K$'nin bir iç noktası ise çözüm süreklilik gereğince $K$ içinde biraz daha kalır. $\mathbf{q}$ sınırda ise varsayım gereğince $t^* \le t < t^* + \delta$ için $K$ içinde kalır. İkisi de $t^*$ seçimiyle çelişir, dolayısıyla $t^* = \infty$ olur.
:::

Varsayım, sınırın pürüzsüz bir parçasındaki ve $\mathbf{f}(\mathbf{q})$ vektörünün kesin olarak $K$'nin içine baktığı bir $\mathbf{q}$ noktasında sağlanır. Sınırın kendisinin bir yörünge parçası olduğu noktalarda da sağlanır. Köşelerde ve $\mathbf{f}$'nin sınıra teğet olduğu noktalarda ayrıca bakmak gerekir.

## Bir dairesel halka

::: example ex:pbt-annulus (Dairesel halkada bir çevrim)
Şu sistemi ele alın:
$$ x' = x - y - x^3 , \qquad y' = x + y - y^3 . $$ {#eq:pbt-annulus}
@eq:pbt-polar-rules gereğince
$$ r r' = x^2 - x^4 + y^2 - y^4 = r^2 - r^4 c(\theta) , \qquad c(\theta) = \cos^4 \theta + \sin^4 \theta , $$
ve $c(\theta) = 1 - \frac12 \sin^2 2\theta$, $[\frac12, 1]$ aralığında kalır. Ayrıca $r^2 \theta' = x y' - y x' = r^2 + x y (x^2 - y^2)$ olduğundan şu eşitsizlik elde edilir:
$$ \theta' = 1 + \tfrac14 r^2 \sin 4\theta \ge 1 - \tfrac14 r^2 . $$
$r = \frac12$ çemberinde $r' = \frac12 (1 - \frac14 c) > 0$ bulunur. $r = \frac32$ çemberinde ise $\frac94 c \ge \frac98$ olduğundan $r' = \frac32 (1 - \frac94 c) < 0$ bulunur. Yani alan, her iki çemberde de $K = \{ \frac12 \le r \le \frac32 \}$ kapalı halkasının içine kesin olarak bakar ve @lem:pbt-boundary gereğince $K$ bir tuzak bölgesidir. $K$ içinde $\theta' \ge 1 - \frac{9}{16} > 0$ olduğundan $K$ hiçbir denge noktası içermez. Her $\boldsymbol{\xi} \in K$ için $\omega(\boldsymbol{\xi})$ limit kümesi $K$ içindedir ve @thm:pbt-poincare-bendixson bunun bir periyodik yörünge olduğunu gösterir.

Yalnızca bir tane vardır. Bir periyodik yörüngenin yarıçapının en küçük olduğu noktada $r' = 0$ olur, dolayısıyla $r^2 c(\theta) = 1$ ve $r \ge 1$ bulunur. En büyük olduğu noktada da $r^2 c(\theta) = 1$ olur ve $r \le \sqrt 2$ bulunur. Böylece $K$ içindeki her periyodik yörünge, $2 - 3r^2$ diverjansının negatif olduğu $D = \{ 0.9 < r < 1.5 \}$ halkasında yer alır. $B = 1$ Dulac fonksiyonuyla @exr:phpl-dulac-annulus gereğince $D$ halkası en çok bir kapalı yörünge içerir. Hesaplanan çevrimin periyodu $6.8513$'tür ve $|x| = 1.1470$ değerine ulaşır.
:::

## İten denge noktaları

Hiçbir limit kümesi onları içeremediği sürece, bir tuzak bölgesi denge noktaları içerebilir.

::: theorem thm:pbt-trapping (Bir tuzak bölgesinde çevrim)
$K$, denge noktası olmayan bir nokta içeren bir tuzak bölgesi olsun ve $K$ içindeki her denge noktası itici olsun: Jacobi matrisinin iki özdeğerinin de gerçek kısmı pozitif olsun. O zaman $K$ bir periyodik yörünge içerir.
:::

::: proof
$\boldsymbol{\xi} \in K$, denge noktası olmayan bir nokta olsun. Çözümü $t \ge 0$ için $K$ içinde kalır. $\omega(\boldsymbol{\xi})$ kümesinin bir $\mathbf{p}$ denge noktası içerdiğini varsayalım ve $\delta$, $C$ ile $\mu$, @prop:lzn-repelling içindeki gibi olsun. $|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{p}| < \delta$ olacak şekilde $t_k \to \infty$ zamanları vardır ve o zaman
$$ |\boldsymbol{\xi} - \mathbf{p}| = |\varphi_{-t_k}(\varphi_{t_k}(\boldsymbol{\xi})) - \mathbf{p}| \le C e^{-\mu t_k} \delta \to 0 . $$
Bu durumda $\boldsymbol{\xi} = \mathbf{p}$ olur, bu bir çelişkidir. Dolayısıyla $\omega(\boldsymbol{\xi})$ hiçbir denge noktası içermez ve @thm:pbt-poincare-bendixson gereğince $K$ içinde bir periyodik yörüngedir.
:::

Düzlemde, $2 \times 2$ bir matrisin iki özdeğerinin de gerçek kısmı, ancak ve ancak izi ve determinantı pozitif olduğunda pozitiftir (@sec:lsys-planar). Teorem, kaç periyodik yörünge olduğu hakkında bir şey söylemez. @thm:phpl-orbit-encloses gereğince her biri bir denge noktasını çevreler.

::: example ex:pbt-glycolysis (Glikolizde salınımlar)
Sel'kov'un, bir hücrede şekerin parçalanması olan glikolizin bir adımı için modeli şudur:
$$ x' = -x + a y + x^2 y , \qquad y' = b - a y - x^2 y , $$ {#eq:pbt-glycolysis}
Burada $x$ ve $y$, ADP ve F6P adlı iki kimyasalın derişimleridir ve $a, b > 0$'dır. İki sıfır eğimli eğri, $x' = 0$ olduğu $y = x / (a + x^2)$ ve $y' = 0$ olduğu $y = b / (a + x^2)$ eğrileridir. Denklemleri toplamak $(x + y)' = b - x$ verir, dolayısıyla tek denge noktası $\mathbf{p} = (b, b / (a + b^2))$ noktasıdır. Jacobi matrisi şudur:
$$ \begin{pmatrix} -1 + 2xy & a + x^2 \\ -2xy & -(a + x^2) \end{pmatrix} , $$
Bu matrisin $\mathbf{p}$ noktasındaki determinantı $a + b^2 > 0$, izi ise şudur:
$$ \tau = -\frac{b^4 + (2a - 1) b^2 + a + a^2}{a + b^2} . $$
$a = 0.08$ ve $b = 0.6$ için pay $0.1296 - 0.3024 + 0.0864 = -0.0864$ eder, dolayısıyla $\tau > 0$ ve $\mathbf{p}$ iticidir.

@fig:pbt-glycolysis içindeki resimde görülen, beş doğru parçasıyla sınırlı $K$ beşgeni bir tuzak bölgesidir.

- $x = 0$, $0 \le y \le b/a$ kenarında $x' = a y \ge 0$ olur.
- $y = 0$ kenarında $y' = b > 0$ olur.
- $y = b/a$, $0 \le x \le b$ kenarında $y' = -x^2 b / a \le 0$ olur.
- $(b, b/a)$ köşesinden eğimi $-1$ olan bir kenar, $y = x/(a + x^2)$ sıfır eğimli eğrisine kadar iner. Bu kenarda $x \ge b$ olduğundan $(x + y)' = b - x \le 0$ olur.
- Oradan düşey bir kenar $x$ eksenine kadar iner. Bu kenarda $y \le x / (a + x^2)$ olduğundan $x' \le 0$ olur.

Böylece alan her noktada $K$'nin içine ya da sınırı boyunca bakar. Teğet olduğu noktalar @lem:pbt-boundary için gereken ayrı incelemeyi ister ve @exr:pbt-glycolysis-corners alıştırması bunu yapar. @thm:pbt-trapping gereğince $K$ bir periyodik yörünge içerir. Hesaplanan çevrimin periyodu $9.6226$'dır ve $x$, $0.245$ ile $1.518$ arasındadır. Derişimler, maya hücrelerinde olduğu gibi salınır.
:::

::: figure fig:pbt-glycolysis {fig=n4-pbt-glycolysis width=0.7}
$a = 0.08$ ve $b = 0.6$ için @eq:pbt-glycolysis glikoliz modeli. $K$ beşgeni (gri) bir tuzak bölgesidir, sıfır eğimli eğriler kesikli çizilmiştir ve $\mathbf{p}$ denge noktası iticidir. İçeriden ve dışarıdan başlayan çözümler çevrime (vurgu renginde) yakınsar.
:::

## Van der Pol çevrimi

Van der Pol sistemi için hiçbir çember ya da çokgen tuzak bölgesi olarak işe yaramaz, çünkü akış orijin etrafında döner ve sürtünme işaret değiştirir. Denklem, $x'' + g(x) x' + h(x) = 0$ **Liénard denklemi** (Liénard equation) için $g(x) = \mu (x^2 - 1)$, $h(x) = x$ durumudur ve Liénard'ın değişken değiştirmesi daha iyi bir düzlem verir. Şöyle tanımlayın:
$$ F(x) = \mu \Big( \frac{x^3}{3} - x \Big) , \qquad y = x' + F(x) . $$
O zaman $x'' - \mu (1 - x^2) x' + x = 0$ denkleminin her çözümü için $y' = x'' + \mu (x^2 - 1) x' = -x$ olur, dolayısıyla şu sistem elde edilir:
$$ x' = y - F(x) , \qquad y' = -x . $$ {#eq:pbt-lienard-plane}
$(x, x') \mapsto (x, x' + F(x))$ dönüşümü, @eq:pbt-van-der-pol yörüngelerini @eq:pbt-lienard-plane yörüngelerine götüren bir düzlem difeomorfizmasıdır, bu yüzden periyodik yörüngeler birbirine karşılık gelir. Sistem simetriktir: $F$ tek fonksiyon olduğundan, $(x(t), y(t))$ ancak ve ancak $(-x(t), -y(t))$ bir çözüm ise bir çözümdür.

::: proposition prop:pbt-van-der-pol (Van der Pol denkleminin bir çevrimi vardır)
Her $\mu > 0$ için @eq:pbt-van-der-pol van der Pol sistemi bir periyodik yörüngeye sahiptir.
:::

::: proof
@eq:pbt-lienard-plane düzleminde çalışırız ve $E = \frac12 (x^2 + y^2)$ alırız. Böylece şu eşitlikler geçerlidir:
$$ \frac{dE}{dt} = x (y - F(x)) - y x = -x F(x) , \qquad dE = F(x) \, dy . $$ {#eq:pbt-lienard-energy}
İkinci biçim, $x > 0$ bölgesindeki çözümler boyunca geçerlidir; orada $y' = -x < 0$ olduğundan $y$ parametre olarak kullanılabilir.

*Yarım yörünge.* $\alpha > 0$ olsun. $(0, \alpha)$ noktasından başlayan çözüm, $x' = \alpha > 0$ ile sağa doğru ilerler. $y = F(x)$ eğrisinin üstünde kaldığı sürece sağa ve aşağı gider. Orada $y \le \alpha$ olduğundan $x$, $F(x) = \alpha$ denkleminin kökünün altında kalır ve $y' = -x$ ifadesi $0$'dan uzak kalır, bu yüzden çözüm eğriye ulaşır. Eğriyi düşey olarak keser, sonra altında sola ve aşağı giderek $y$ eksenine, $\beta > 0$ olmak üzere $(0, -\beta)$ noktasında ulaşır. Bu yarım yörüngeye $\Gamma_\alpha^+$ diyelim. Bu yörüngede $x$ en büyük değerine kadar artar, sonra azalır ve $y$ azalır.

*Enerji dengesi.* $\Gamma_\alpha^+$ boyunca şu eşitlik geçerlidir:
$$ \tfrac12 (\beta^2 - \alpha^2) = \Delta E . $$
$b = 2\sqrt3$ olsun; $F(b) = 6 \sqrt3 \mu$ ve $b^2/2 = 6$ olur. $\alpha \ge 7 + 6\sqrt3 \mu$ alalım. $[0, b]$ üzerinde $F \le F(b)$ olur. $\Gamma_\alpha^+$ yörüngesinin $0 \le x \le b$ olan üst parçasında $y \ge \alpha - 6$ olduğu sürece $y - F(x) \ge 1$ ve $|dy/dx| = x / (y - F(x)) \le x$ olur, dolayısıyla $y \ge \alpha - x^2/2 \ge \alpha - 6$ bulunur. Böylece yarım yörünge $x = b$ doğrusuna $y_1 \ge \alpha - 6$ olan bir $(b, y_1)$ noktasında ulaşır ve $x = b$ doğrusuna $y_2 < F(b)$ olan bir $(b, y_2)$ noktasında geri döner. $\Gamma_\alpha^+$ yörüngesini bu iki noktada üç parçaya bölün.

1. İlk parçada $dt = dx / (y - F)$ ve $y - F \ge 1$ olur; $-x F(x) = \mu x^2 (1 - x^2/3)$ ise yalnızca $0 < x < \sqrt 3$ için pozitiftir. Dolayısıyla şu eşitsizlik elde edilir:
$$ \Delta E_1 \le \int_0^{\sqrt3} \mu x^2 \Big( 1 - \frac{x^2}{3} \Big) dx = \frac{2\sqrt3}{5} \mu . $$
2. İkinci parçada $x \ge b$ olduğundan $F(x) \ge F(b)$ olur ve $y$, $y_1$ değerinden $y_2$ değerine düşer. @eq:pbt-lienard-energy gereğince şu eşitsizlik elde edilir:
$$ \Delta E_2 = -\int_{y_2}^{y_1} F \, dy \le -6\sqrt3 \mu \, (y_1 - y_2) \le -6\sqrt3 \mu \, (\alpha - 6 - 6\sqrt3 \mu) . $$
3. Üçüncü parçada $0 \le x \le b$ olur ve $-F(x) \le -F(1) = \frac23 \mu$ iken $y$, $y_2 < 6\sqrt3\mu$ değerinden $-\beta$ değerine düşer. Dolayısıyla şu eşitsizlik elde edilir:
$$ \Delta E_3 = \int_{-\beta}^{y_2} (-F) \, dy \le \tfrac23 \mu \, (6\sqrt3 \mu + \beta) . $$

Toplayıp $\frac23 \mu \beta = \frac23 \mu (\beta - \alpha) + \frac23 \mu \alpha$ yazarsak şu eşitsizlik elde edilir:
$$ (\beta - \alpha) \Big( \frac{\beta + \alpha}{2} - \frac{2\mu}{3} \Big) \le c - \Big( 6\sqrt3 - \frac23 \Big) \mu \alpha , $$ {#eq:pbt-lienard-balance}
Burada $c = \frac{2\sqrt3}{5} \mu + 36\sqrt3 \mu + (108 + 4\sqrt3) \mu^2$ sayısı $\alpha$'ya bağlı değildir. $\alpha$'yı, sağ taraf negatif olacak ve $\alpha > \frac23 \mu$ olacak kadar büyük seçin. $\beta \ge \alpha$ olsaydı sol taraf en az $0$ olurdu. Demek ki $\beta < \alpha$.

*Tuzak bölgesi.* Simetri gereğince $(0, -\alpha)$ noktasından başlayan çözüm, $\Gamma_\alpha^- = -\Gamma_\alpha^+$ ayna görüntüsü boyunca $(0, \beta)$ noktasına gider. $y$ her yarım yörüngede monoton olduğundan $\Gamma_\alpha^+$, $x = X(y) > 0$, $-\beta < y < \alpha$ grafiğidir ve $\Gamma_\alpha^-$, $x = -X(-y)$, $-\alpha < y < \beta$ grafiğidir. $(-\beta, \alpha)$ üzerinde $X_+ = X$, başka yerde $X_+ = 0$ olsun ve $X_-(y) = X_+(-y)$ alalım. O zaman
$$ K = \{ (x, y) : -\alpha \le y \le \alpha , \ -X_-(y) \le x \le X_+(y) \} $$
kümesi kompakttır. Sınırı, @fig:pbt-trapping içindeki resimde görüldüğü gibi iki yarım yörüngeden ve $\{0\} \times [\beta, \alpha]$ ile $\{0\} \times [-\alpha, -\beta]$ doğru parçalarından oluşur. Bir yarım yörüngedeki çözüm, $y$ eksenine ulaşana kadar o yörüngede kalır. Üst doğru parçasında alan $y > 0$ olmak üzere $(y, 0)$'dır, alt doğru parçasında ise $y < 0$ olmak üzere $(y, 0)$'dır ve her iki durumda da $K$'nin içine bakar. @lem:pbt-boundary gereğince $K$ bir tuzak bölgesidir.

*Denge noktası.* @eq:pbt-lienard-plane sisteminin tek denge noktası $\mathbf{0}$'dır; Jacobi matrisi $\begin{pmatrix} \mu & 1 \\ -1 & 0 \end{pmatrix}$ olup izi $\mu$ ve determinantı $1$, ikisi de pozitiftir. Dolayısıyla itici bir denge noktasıdır ve @thm:pbt-trapping, $K$ içinde bir periyodik yörünge verir.
:::

::: figure fig:pbt-trapping {fig=n4-pbt-trapping width=0.7}
Liénard düzleminde $\mu = 1$ ve $\alpha = 4$ için @prop:pbt-van-der-pol ispatındaki $K$ tuzak bölgesi (gri). $(0, 4)$ noktasından başlayan yarım yörünge, $y = F(x)$ kübik eğrisini (kesikli) keser ve $y$ eksenine $\beta < 4$ olmak üzere $(0, -\beta)$ noktasında ulaşır. Ayna görüntüsü bölgeyi kapatır. Çevrim (vurgu renginde) içeridedir. İspatın kaba sınırları burada $\alpha > 18.3$ ister.
:::

$\alpha \mapsto \beta$ dönüşümü, ispata ikinci bir bakış sağlar. Küçük $\alpha$ için yarım yörünge, $dE/dt = -x F(x) > 0$ olan $|x| < \sqrt 3$ şeridinde kalır, dolayısıyla $\beta > \alpha$ olur. Büyük $\alpha$ için ispat $\beta < \alpha$ verir. Dönüşüm süreklidir, bu yüzden bir $\alpha^*$ sabit noktası vardır ve $(0, \alpha^*)$ noktasından başlayan yarım yörünge, ayna görüntüsüyle birlikte kapalı bir yörüngedir. İspat yalnızca varlığı verir. Teklik, bu dönüşümün daha ince bir incelemesini ister ve @sec:pbt-poincare-map sonucu belirtir.

::: check chk:pbt-trapping
1. $r \le 2$ kapalı diski @eq:pbt-polar için bir tuzak bölgesi midir? @thm:pbt-trapping teoreminin varsayımlarını sağlar mı?
2. @ex:pbt-annulus örneğindeki halka için, @thm:pbt-trapping kullanılmadan @thm:pbt-poincare-bendixson neden doğrudan uygulanır?
3. $\mu = 1$ için Liénard düzleminde $(2, 0)$ noktasında $dE/dt$ değerini hesaplayın. Enerji artıyor mu?
:::
