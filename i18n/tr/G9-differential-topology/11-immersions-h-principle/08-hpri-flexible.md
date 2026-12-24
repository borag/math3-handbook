---
title: Başka neler esnektir
source: content/G9-differential-topology/11-immersions-h-principle/08-hpri-flexible.md
source_hash: "b5a68963"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dışbükey integrasyon bol bir bağıntı gerektirir. Bu kısım aynı türden başka teoremleri tanıtır. Büyük teoremler, kaynaklarıyla birlikte, yalnızca ifade edilir, ama ne söylediklerini örneklerle gösteririz.

## Açık manifoldlar

Sınırı ve kompakt bileşeni olmayan bir manifolda *açık* denir. Açık bir manifoldda bir zorluğu sonsuza itecek yer vardır ve bu, bolluğun yerini tutar.

Bir $\mathcal{R} \subseteq J^1(M, N)$ bağıntısı $M$'nin koordinatlarına bağlı değilse ona *değişmez* deyin: $M$'nin açık alt kümeleri arasındaki her $\varphi$ difeomorfizması ve $x$'i $\varphi$'nin tanım kümesinde olan her $(x, y, L) \in \mathcal{R}$ için $(\varphi(x), y, L \circ d\varphi_x^{-1}) \in \mathcal{R}$ olur. $L$'nin rankı üzerine bir koşul değişmezdir.

::: theorem thm:hpri-open-manifolds (Gromov, ispatsız) {lean="none: Mathlib has no relations as sets of jets and no spaces of formal solutions"}
$M$ açık bir manifold, $N$ sınırı olmayan bir manifold ve $\mathcal{R} \subseteq J^1(M, N)$ açık ve değişmez bir bağıntı olsun. O zaman $\mathcal{R}$'nin her biçimsel çözümü, biçimsel çözümler içinden geçerek holonom bir çözüme homotoptur. Ayrıca çözümler uzayından biçimsel çözümler uzayına giden dönüşüm bir zayıf homotopi denkliğidir.
:::

Bunu ispatlamıyoruz [@gromov1986; @eliashberg2002]. İki durum daha eskidir. Hirsch ve Poénaru, teğet demeti aşikâr olan $n$ boyutlu açık bir manifoldun $\mathbb{R}^n$ içine bir daldırması olduğunu ispatladı [@hirsch1961; @poenaru1962]. “$L$ örtendir” bağıntısı için, $m \geq n$ olmak üzere, bu, Phillips'in teoremidir: açık bir manifold üzerinde her örten $TM \to TN$ demet homomorfizması bir [[submersion|batırma]]nın diferansiyeline homotoptur [@phillips1967]. Kapalı bir manifold, açıklığın gerekli olduğunu gösterir. $T^2$ simidi paralelleştirilebilirdir, dolayısıyla $\mathbb{R}$, $T^2$'nin bir biçimsel batırmasının hedefidir. Ama $T^2$ üzerindeki bir fonksiyonun bir maksimumu vardır ve fonksiyon orada bir batırma değildir.

$m = n$ durumu @thm:hpri-ample kapsamına giren bir durum değildir. $L$, $\mathbb{R}^n$ üzerinde tersinirse, onu tersinir tutan $L'(v)$ değerleri iki açık yarım uzayı doldurur ve her yarım uzay dışbükeydir. Bu, @fig:hpri-ample içindeki üçüncü dilimdir.

::: example ex:hpri-torus-point (Bir noktası çıkarılmış simit düzlemde)
$T = \mathbb{R}^2 / \mathbb{Z}^2$ olsun ve $q$, $(\frac{1}{2}, \frac{1}{2})$ noktasının sınıfı olsun. $T$'nin teğet demeti aşikârdır, dolayısıyla $T \setminus \{q\}$ manifoldunun $\mathbb{R}^2$ içine bir biçimsel daldırması vardır. @thm:hpri-open-manifolds gereğince bir daldırması vardır. Bir tanesini elle bulabiliriz.

*Deliği büyütün.* $\overline{D}$, $q$ çevresindeki $0.4$ yarıçaplı kapalı disk olsun. $0.5$ yakınında özdeşlik olan bir $(0, 0.5) \to (0.4, 0.5)$ difeomorfizması, $q$'ya olan uzaklığa uygulanınca, $T \setminus \{q\}$ manifoldundan $T \setminus \overline{D}$ manifolduna bir difeomorfizma verir. $x, y \in [-\frac{1}{2}, \frac{1}{2}]$ koordinatlarını alın. $|x| \geq \frac{1}{4}$ ve $|y| \geq \frac{1}{4}$ olan noktaların $q$'ya uzaklığı en çok $\sqrt{2}/4 < 0.4$ olur. Dolayısıyla $T \setminus \overline{D}$, $|y| < \frac{1}{4}$ ve $|x| < \frac{1}{4}$ bantlarının $W$ birleşiminin içindedir.

*Bantları düzleme yatırın.* $c_1 \colon \mathbb{R}/\mathbb{Z} \to \mathbb{R}^2$, $|x| \leq \frac{1}{4}$ için $c_1(x) = (x, 0)$ olan ve eğriliğinin mutlak değeri $4$'ten küçük olan regüler bir kapalı eğri olsun: köşeleri yuvarlatılmış büyük bir dikdörtgen. $c_2$ de $|y| \leq \frac{1}{4}$ için $c_2(y) = (0, y)$ olan böyle bir eğri olsun. Sol taraftaki $n_1$ ve $n_2$ birim normal vektörleriyle şunu tanımlayın:
$$ g(x, y) = c_1(x) + y \, n_1(x) \ \text{şu bantta: } |y| < \tfrac{1}{4}, \qquad g(x, y) = c_2(y) - x \, n_2(y) \ \text{şu bantta: } |x| < \tfrac{1}{4} . $$
Bantların kesiştiği karede her iki formül de $g(x, y) = (x, y)$ verir. $c_1(x) + y n_1(x)$ ifadesinin $x$'e göre türevi $(1 - y \kappa_1(x)) c_1'(x)$ olur; burada $\kappa_1$ eğriliktir. Bu türev $c_1'(x)$'in pozitif bir katıdır ve $y$'ye göre türev ona ortogonaldir. Dolayısıyla $g$, $W$'nin bir daldırmasıdır ve $T \setminus \overline{D}$ üzerine kısıtlanır.

İki bant düzlemin başka bir yerinde de kesişir. Orada $g$ birebir değildir, ama bir daldırmadır. Kapalı simidin düzleme bir daldırması yoktur, çünkü görüntüsü açık ve kompakt olurdu.
:::

## Uzunlukları koruyan dönüşümler

$M$, bir [[riemannian-metric|Riemann metriği]] olan bir manifold olsun. Bütün $v$ teğet vektörleri için $|df_x(v)| = |v|$ ise, bir $C^1$ dönüşüm $f \colon M \to \mathbb{R}^q$ *izometriktir*. Bütün $v \neq 0$ için $|df_x(v)| < |v|$ ise *kesin kısadır*.

::: theorem thm:hpri-nash-kuiper (Nash ve Kuiper, ispatsız) {lean="none: Mathlib does not have the theorem of Nash and Kuiper"}
$M$ sınırı olmayan kompakt bir Riemann manifoldu ve $f \colon M \to \mathbb{R}^q$, $q \geq m + 1$ olmak üzere, kesin kısa bir pürüzsüz gömme olsun. O zaman her $\varepsilon > 0$ için, bütün $x$'ler için $|g(x) - f(x)| < \varepsilon$ olacak biçimde, $C^1$ sınıfından izometrik bir $g \colon M \to \mathbb{R}^q$ gömmesi vardır.
:::

Nash bunu $q \geq m + 2$ için [@nash1954], Kuiper ise $q = m + 1$ için [@kuiper1955] ispatladı. Dolayısıyla $1$ yarıçaplı yuvarlak bir kürenin istenildiği kadar küçük bir yuvarın içine $C^1$ izometrik bir gömmesi vardır: $f(x) = \varepsilon x$ ile başlayın. $C^2$ sınıfından dönüşümler için bu yanlıştır. $\mathbb{R}^3$ içinde $C^2$ sınıfından kompakt bir yüzey, kendisini çevreleyen en küçük küreye, yarıçapı $r$ olsun, içeriden değer. Bu noktada eğriliği en az $1/r^2$ olur ve $C^2$ sınıfından izometrik bir dönüşüm eğriliği korur. Pürüzsüz dönüşümler için bu, Gauss'un bir teoremidir ve $C^2$ sınıfı için de doğru kalır.

İzometrik dönüşümlerin bağıntısı açık değildir. Dilimler küreler ya da çemberlerdir ve dışbükey örtüleri bütün uzay değil, yuvarlardır. Dolayısıyla @thm:hpri-ample uygulanamaz, ama oluklamalar uygulanır. $f$ kısaysa $\partial_jf$ vektörü, izin verilen değerlerin küresinin *içindedir*, dolayısıyla bu küre üzerindeki bir ilmeğin ortalamasıdır. Bir oluklama, bir yöndeki uzunlukları neredeyse doğru yapar. Hata $0$ değildir, bu yüzden biraz fazla küçük uzunluklarla başlanır ve süreç yinelenir. Dönüşümler $C^1$ içinde yakınsar ve ikinci türevler sınırlı kalmaz.

::: example ex:hpri-flat-torus (Uzayda bir düz simit)
$T = \mathbb{R}^2 / \mathbb{Z}^2$ simidinin, eğriliği $0$ olan $dx^2 + dy^2$ metriği vardır. Yukarıdaki akıl yürütme gereğince onun $\mathbb{R}^3$ içine $C^2$ sınıfından izometrik bir gömmesi yoktur. Dönel simit şudur:
$$ f(x, y) = \bigl( (R + r \cos 2\pi y) \cos 2\pi x, \ (R + r \cos 2\pi y) \sin 2\pi x, \ r \sin 2\pi y \bigr) $$
Bu simit $R = 0.1$ ve $r = 0.045$ ile kesin kısadır: $|\partial_yf| = 2\pi r \approx 0.283$ ve $|\partial_xf| \leq 2\pi (R + r) \approx 0.911$ olur ve iki vektör ortogonaldir.

Birinci adım $f$'yi $y$ yönünde @eq:hpri-bessel-loop ile verilen ilmeklerle oluklandırır; burada $\ell = 1$, $T$, $\partial_yf$'nin yönü ve $n$, yüzeyin birim normal vektörüdür. Sonuç olan $f_1$, meridyenleri dalgalar olan bir dönel yüzeydir. $20$ dalgayla $|\partial_xf_1| < 0.98$ olur, dolayısıyla $f_1$, $x$ yönünde hâlâ kısadır. İkinci adım $f_1$'i bu yönde oluklandırır ve $f_2$'yi verir. @fig:hpri-torus her iki yüzeyi de gösterir. Bir program, ikinci adımda $2000$ dalga için $f_2$'nin türevlerini hesaplar. $|\partial_xf_2|$ değerini $0.999$ ile $1.001$ arasında, $|\partial_yf_2|$ değerini $0.91$ ile $1.09$ arasında bulur. İki vektör arasındaki açının kosinüsü $0.0003$'ten küçüktür. Dolayısıyla $f_2$ neredeyse izometriktir.

2012'de Borrelli, Jabrane, Lazarus ve Thibert, üç yönde bir oluklamalar dizisiyle, bu yoldan bir düz simit hesapladı [@borrelli2012]. Limit, bir fraktala benzeyen $C^1$ sınıfından bir yüzeydir, ama her noktasında bir teğet düzlemi vardır.
:::

::: figure fig:hpri-torus {fig=g9-hpri-torus width=1.0}
(a) Bir adımdan sonra dönel simit: meridyen yönünde dalgalar. (b) İki adımdan sonra simidin bir parçası: öbür yöndeki daha küçük dalgalar ilk dalgaların üzerinden geçer. Görünür olmaları için burada ikinci adımda yalnızca $120$ dalga vardır.
:::

## Başka boyutlardaki küreler

Hangi $n$ için $S^n \subset \mathbb{R}^{n+1}$ küresinin içi dışına çevrilebilir? @pit:hpri-antipodal gereğince soru, $\iota$ ile $r \circ \iota$'nın düzenli homotop olup olmadığıdır; burada $r$ bir hiperdüzleme göre yansımadır.

::: theorem thm:hpri-which-spheres (Hangi kürelerin içi dışına çevrilebilir) {lean="none: Mathlib has no regular homotopies and no theorem on parallelizable spheres"}
$\iota \colon S^n \to \mathbb{R}^{n + 1}$ içermesi, ancak ve ancak $n = 0$, $n = 2$ ya da $n = 6$ ise $r \circ \iota$'ya düzenli homotoptur.
:::

::: proof
*Plan.* $n \geq 1$ için $S^n$ küresinin içinin, ancak ve ancak $S^{n+1}$ paralelleştirilebilir ise dışına çevrilebildiğini gösteririz. Sonra ispatlamadığımız bir teoremi kullanırız: Bott ve Milnor [@bottmilnor1958] ile Kervaire [@kervaire1958], pozitif boyutlu paralelleştirilebilir kürelerin yalnızca $S^1$, $S^3$ ve $S^7$ olduğunu gösterdi.

*$n = 0$ durumu.* $S^0$ küresi, doğrunun $1$ ve $-1$ noktalarından oluşur. $0$ boyutunda her dönüşüm bir daldırmadır, dolayısıyla noktalar birbirinin içinden geçebilir.

*Daldırmalardan matrislere.* $n \geq 1$ olsun. $x \in S^n$ için $r_x$, $\mathbb{R}^{n+1}$ uzayının, $r_x(x) = -x$ ve $x$'e ortogonal $v$ için $r_x(v) = v$ olan yansıması olsun. @cor:hpri-smale-sphere için verilen ispattaki gibi, her $A$ biçimsel daldırmasını bir normal vektörle bir $B \colon S^n \to GL_{n+1}^+$ dönüşümüne genişletiriz ve homotopiler homotopilere karşılık gelir. $d\iota$ için $B_x = I$ elde ederiz. $d(r \circ \iota)$ için normal vektör $-r(x)$ olmalıdır, çünkü $r$'nin determinantı $-1$'dir. Dolayısıyla $B'_x = r \circ r_x$ olur. @thm:hpri-smale-hirsch gereğince kürenin içi, ancak ve ancak $x \mapsto r \circ r_x$, $GL_{n+1}^+$ içinde $I$ sabit dönüşümüne homotop ise dışına çevrilebilir. Bu, ancak ve ancak $x \mapsto r_x$, $GL_{n+1}(\mathbb{R})$ içinde bir sabit dönüşüme homotop ise geçerlidir.

*Matrislerden teğet demete.* $\mathbb{R}^{n+2} = \mathbb{R} e_0 \oplus \mathbb{R}^{n+1}$ yazın. $S^{n+1}$'in bir $y \neq -e_0$ noktası için $P_y$, $e_0$'dan $y$'ye büyük çember boyunca dönme olsun; bu dönme $e_0$'a ve $y$'ye ortogonal vektörler üzerinde özdeşliktir. $\mathbb{R}^{n+1} = T_{e_0}S^{n+1}$ uzayını $T_yS^{n+1}$ uzayına götürür. $y \neq e_0$ için $Q_y$'yi, başlangıç $-e_0$ olmak üzere, aynı biçimde tanımlayın. Ekvatorun bir $x \in S^n$ noktasında $P_x(x) = -e_0$ ve $Q_x(x) = e_0$ olur ve her ikisi de $\mathbb{R}^{n+1}$'in $x$'e ortogonal vektörleri üzerinde özdeşliktir. Dolayısıyla $Q_x^{-1} P_x = r_x$ olur.

$TS^{n+1}$'in bir aşikârlaştırması, iki kapalı yarım küreden $GL_{n+1}(\mathbb{R})$'ye giden ve ekvator üzerinde $P_x a(x) = Q_x b(x)$, yani $r_x = b(x) a(x)^{-1}$ olan sürekli $a, b$ dönüşümlerinden oluşur. Yarım küreler büzülebilir, dolayısıyla bu durumda $x \mapsto r_x$ bir sabit dönüşüme homotoptur. Tersine, bir sabit dönüşümden $x \mapsto r_x$ dönüşümüne bir homotopi, alt yarım küre üzerine bir $b$ genişlemesidir ve $a = I$ ile bir aşikârlaştırma elde ederiz. Bu aşikârlaştırma süreklidir. Onun $n + 1$ alanına yakın pürüzsüz vektör alanları her noktada hâlâ doğrusal bağımsızdır, dolayısıyla pürüzsüz bir aşikârlaştırma da vardır.

Dolayısıyla $n \geq 1$ için $S^n$ küresinin içi, ancak ve ancak $n + 1$, $3$ ya da $7$ ise, ya da burada dışlanan $n + 1 = 1$ ise, dışına çevrilebilir.
:::

$n = 1$ için bu, çemberin içinin dışına çevrilemeyeceğini bir kez daha verir ve neden bu kez $S^2$'nin paralelleştirilebilir olmamasıdır (@thm:vbd-ts2-nontrivial).

::: check chk:hpri-flexible
1. $f \colon M \to N$, $M$ kompakt, boş olmayan ve sınırı olmayan bir manifold olmak üzere, bir batırma olsun ve $N$ bağlantılı olsun. $f$'nin örten ve $N$'nin kompakt olduğunu gösterin. Bu neden holonom bir biçimsel batırmaya homotop olmayan birçok biçimsel batırma verir?
2. $\varepsilon < 1$ olmak üzere $S^2$ üzerinde $f(x) = \varepsilon x$ neden kesin kısadır da $f(x) = -x$ değildir?
3. @ex:hpri-torus-point içinde $c_1$'in eğriliğinin $4$'ten küçük olduğunu nerede kullanırız?
:::
