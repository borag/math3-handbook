---
title: Sonlu uzaylar
source: content/G5-algebraic-topology/01-homotopy/07-htpy-finite.md
source_hash: "3778221d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu sayıda noktası olan bir uzay, homotopi teorisi için fazla küçük görünür. Ayrık topolojili sonlu bir küme sonlu bir nokta kümesidir ve $I$'dan bu kümeye giden her dönüşüm sabittir. Ama sonlu bir küme üzerindeki başka topolojiler, çemberle ve her sonlu çokyüzlüyle aynı homotopi gruplarına ve homolojiye sahip uzaylar verir. Burada homotopi tipi sonlu bir hesapla belirlenebilir.

## Sıralama olarak sonlu uzaylar

::: definition def:htpy-finite-space (Sonlu uzay)
Noktaları sonlu bir küme olan topolojik uzaya **sonlu topolojik uzay** (finite topological space) denir. Sonlu bir $X$ uzayının bir $x$ noktası için $U_x$, $x$'i içeren bütün açık kümelerin kesişimi olsun. $x \in U_y$ olduğunda $x \le y$ yazın.
:::

::: lean def:htpy-finite-space
:::

Sonlu sayıda açık küme vardır, bu yüzden $U_x$ açıktır ve $x$'i içeren en küçük açık kümedir. $\le$ bağıntısı yansıyandır, çünkü $x \in U_x$. Geçişkendir: $x \in U_y$ ve $y \in U_z$ ise $U_z$, $y$'yi içeren bir açık küme olduğundan $U_y \subseteq U_z$ olur, dolayısıyla $x \in U_z$. Yansıyan ve geçişken bir bağıntıya *ön sıralama* denir. Demek ki ancak ve ancak $U_x \subseteq U_y$ ise $x \le y$ olur.

$y \in U$ ve $x \le y$ olduğunda $x \in U$ oluyorsa, $U \subseteq X$ kümesine *aşağı küme* denir. $X$'in açık kümeleri, aşağı kümelerin ta kendileridir. $y$'yi içeren bir $U$ açık kümesi $U_y$'yi de içerir, bu yüzden aşağı kümedir. Bir $U$ aşağı kümesi, $y \in U$ için $U_y$ açık kümelerinin birleşimidir, bu yüzden açıktır. Böylece topoloji ön sıralamayı verir, ön sıralama da topolojiyi geri verir. Tersine, sonlu bir küme üzerindeki her ön sıralama için aşağı kümeler, sıralaması bu ön sıralama olan bir topoloji oluşturur. Yani sonlu uzaylarla sonlu ön sıralamalar aynı şeydir. $X$'in bir $A$ alt uzayının en küçük açık kümeleri $z \in A$ için $U_z \cap A$ kümeleridir, bu yüzden $A$ kısıtlanmış sıralamayı taşır.

$X$ uzayı, ancak ve ancak ön sıralama ters simetrik, yani bir [[partial-order|kısmi sıralama]] ise $T_0$ (@def:sax-t0) olur. $x \le y$ ve $y \le x$ olan iki $x$ ve $y$ noktası için $U_x = U_y$ olur, bu yüzden her açık küme ikisini de içerir ya da ikisini de içermez. Demek ki sonlu bir $T_0$ uzayı sonlu bir kısmi sıralamadır ve onu küçük noktalar daha aşağıda olacak biçimde [[hasse-diagram|Hasse diyagramı]] ile çizeriz. Açık noktalar minimal noktalardır, kapalı noktalar maksimal noktalardır. Örneğin $a$ ve $b$ noktalarından oluşan ve $a < b$ olan iki noktalı küme, açık kümeleri $\varnothing$, $\{ a \}$ ve $\{ a, b \}$ olan uzaydır.

::: proposition prop:htpy-finite-continuous (Sürekli dönüşümler sıralamayı korur)
Sonlu uzaylar arasındaki bir $f \colon X \to Y$ dönüşümü, ancak ve ancak $x \le y$ olduğunda $f(x) \le f(y)$ oluyorsa süreklidir.
:::

::: proof
$f$ sürekli olsun ve $x \le y$ olsun. $f^{-1}(U_{f(y)})$ kümesi açıktır ve $y$'yi içerir, bu yüzden $U_y$'yi ve $x$'i içerir. Böylece $f(x) \in U_{f(y)}$, yani $f(x) \le f(y)$. Tersine, $f$ sıralamayı korusun ve $V$, $Y$'nin açık bir kümesi olsun. $y \in f^{-1}(V)$ ve $x \le y$ ise $f(x) \le f(y)$ olur ve $V$ bir aşağı küme olduğundan $f(x) \in V$ olur. Demek ki $f^{-1}(V)$ bir aşağı kümedir, dolayısıyla açıktır.
:::

::: lean prop:htpy-finite-continuous
:::

Sonlu bir uzaya giden $f, g \colon X \to Y$ dönüşümleri için her $x$'te $f(x) \le g(x)$ olduğunda $f \le g$ yazın.

::: lemma lem:htpy-finite-order-homotopy (Karşılaştırılabilir dönüşümler homotoptur) {lean="none: this library has not stated it yet"}
$X$ bir uzay, $Y$ sonlu bir uzay ve $f, g \colon X \to Y$, $f \le g$ olan dönüşümler olsun. O zaman $f$ ile $g$, $f$ ile $g$'nin çakıştığı noktalar kümesine göre homotoptur.
:::

::: proof
$t < 1$ için $H(x, t) = f(x)$ ve $H(x, 1) = g(x)$ olsun. $V$, $Y$'de açık olsun. $g(x) \in V$ ise $f(x) \le g(x)$ ve $V$ bir aşağı küme olduğundan $f(x) \in V$ olur. Demek ki $g^{-1}(V) \subseteq f^{-1}(V)$ olur ve şu küme açıktır:
$$ H^{-1}(V) = \bigl( f^{-1}(V) \times [0, 1) \bigr) \cup \bigl( g^{-1}(V) \times I \bigr) , $$
Böylece $H$, $f$'den $g$'ye bir homotopidir. $f(x) = g(x)$ olan bir $x$ noktası için her $t$'de $H(x, t) = f(x)$ olur.
:::

::: lemma lem:htpy-finite-fence (Sonlu uzayların homotopileri çitlerdir) {lean="none: this library has not stated it yet"}
$X$ ve $Y$ sonlu uzaylar olsun. $f, g \colon X \to Y$ dönüşümleri, ancak ve ancak her $i$ için $f_{i-1} \le f_i$ ya da $f_{i-1} \ge f_i$ olacak biçimde $f = f_0, f_1, \dots, f_n = g$ dönüşümleri varsa homotoptur.
:::

::: proof
Böyle bir dizi, @lem:htpy-finite-order-homotopy ve @thm:htpy-equivalence-relation gereğince $f \simeq g$ verir. Tersine, $H$, $f$'den $g$'ye bir homotopi olsun ve $t \in I$ olsun. Her $x$ için $H^{-1}(U_{H(x, t)})$ kümesi $X \times I$'da açıktır ve $(x, t)$'yi içerir. $U_x$, $x$'i içeren en küçük açık küme olduğundan, bu küme $t$'yi içeren bir açık $J$ aralığı için $U_x \times J$ kümesini içerir. Sonlu sayıda $x$ noktası vardır, bu yüzden $t$'yi içeren tek bir açık $J_t$ aralığı hepsine yeter. $s \in J_t$ için $H(x, s) \in U_{H(x, t)}$ olur, yani $H_s \le H_t$. $J_t$ kümeleri $I$'yı örter, bu yüzden @thm:cpt-lebesgue-number gereğince her $[s_{i-1}, s_i]$ bir $J_{t_i}$ aralığında kalacak biçimde $0 = s_0 < s_1 < \dots < s_m = 1$ noktaları vardır. O zaman her $i$ için $H_{s_{i-1}} \le H_{t_i} \ge H_{s_i}$ olur ve $H_{s_0}, H_{t_1}, H_{s_1}, \dots, H_{s_m}$ dizisi $f$'den $g$'ye gider.
:::

## Vuruş noktaları

Bundan sonra bütün sonlu uzaylar $T_0$ olacaktır, yani kısmi sıralamalardır. $\hat{U}_x = \{ y : y < x \}$ ve $\hat{F}_x = \{ y : y > x \}$ olsun.

::: definition def:htpy-beat-point (Vuruş noktası)
Sonlu bir $T_0$ uzayının bir $x$ noktası, $\hat{U}_x$ kümesinin bir [[greatest-element|en büyük elemanı]] varsa **aşağı vuruş noktası**, $\hat{F}_x$ kümesinin bir en küçük elemanı varsa **yukarı vuruş noktası** adını alır. Aşağı ya da yukarı vuruş noktası olan noktaya **vuruş noktası** (beat point) denir.
:::

::: lean def:htpy-beat-point
:::

Hasse diyagramında, $x$'ten aşağı tek bir ayrıt iniyorsa $x$ aşağı vuruş noktasıdır. $x$'ten yukarı tek bir ayrıt çıkıyorsa $x$ yukarı vuruş noktasıdır.

::: proposition prop:htpy-beat-point-removal (Bir vuruş noktasını çıkarmak) {lean="none: the proof needs that comparable maps into a finite space are homotopic, which this library has not stated yet"}
$x$, sonlu bir $T_0$ uzayı olan $X$'in bir vuruş noktası olsun. O zaman $X \setminus \{ x \}$, $X$'in bir deformasyon retraktıdır.
:::

::: proof
$x$ bir aşağı vuruş noktası olsun ve $y$, $\hat{U}_x$'in en büyük elemanı olsun. $r \colon X \to X \setminus \{ x \}$ dönüşümünü $r(x) = y$ ve $z \ne x$ için $r(z) = z$ ile tanımlayın. $r$ sıralamayı korur. $z < x$ ise $z \le y = r(x)$ olur. $x < z$ ise $r(x) = y < x < z$ olur. Öteki çiftlerde $x$ yoktur. Böylece @prop:htpy-finite-continuous gereğince $r$ bir retraksiyondur. $i$ içerme dönüşümü olsun. O zaman $i r \le \mathrm{id}_X$ ve iki dönüşüm $X \setminus \{ x \}$ üzerinde çakışır. Bu yüzden @lem:htpy-finite-order-homotopy, $X \setminus \{ x \}$'e göre $i r$'den $\mathrm{id}_X$'e bir homotopi verir ve bu homotopinin tersi bir deformasyon retraksiyonudur. Bir yukarı vuruş noktası için $r(x)$, $\hat{F}_x$'in en küçük elemanıdır ve $i r \ge \mathrm{id}_X$ olur.
:::

::: definition def:htpy-minimal-space (Minimal sonlu uzay)
Vuruş noktası olmayan sonlu bir $T_0$ uzayına **minimal sonlu uzay** (minimal finite space) denir. $X$ sonlu bir $T_0$ uzayı olsun. $X$'ten vuruş noktalarını birer birer çıkararak elde ettiğimiz her minimal sonlu uzaya $X$'in bir *çekirdeği* denir.
:::

::: lean def:htpy-minimal-space
:::

Her sonlu $T_0$ uzayının bir çekirdeği vardır: bir vuruş noktası bulunduğu sürece onu çıkarın. İşlem durur, çünkü her adım bir nokta çıkarır. @prop:htpy-beat-point-removal ve @lem:htpy-deformation-equivalence gereğince $X$, çekirdeklerinin her biriyle aynı homotopi tipindedir.

## Stong teoremi

::: lemma lem:htpy-minimal-identity (Birim dönüşüme yakın dönüşümler) {lean="none: this library has not stated it yet"}
$X$ bir minimal sonlu uzay olsun ve $f \colon X \to X$, $f \le \mathrm{id}_X$ ya da $f \ge \mathrm{id}_X$ olan bir dönüşüm olsun. O zaman $f = \mathrm{id}_X$.
:::

::: proof
$f \le \mathrm{id}_X$ olsun. $f(x) = x$ olduğunu $U_x$'in nokta sayısı üzerinden tümevarımla gösteririz. Her $z < x$ için $f(z) = z$ olduğunu varsayın. $f(x) \ne x$ ise $f(x) < x$ olur, yani $f(x) \in \hat{U}_x$. Her $z \in \hat{U}_x$ için $z = f(z) \le f(x)$ olur. Demek ki $f(x)$, $\hat{U}_x$'in en büyük elemanıdır ve $x$ bir aşağı vuruş noktasıdır. Bu mümkün değildir, dolayısıyla $f(x) = x$. $f \ge \mathrm{id}_X$ durumu, sıralama ters çevrilerek aynı biçimde gösterilir.
:::

::: theorem thm:htpy-stong (Stong) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
İki minimal sonlu uzay, ancak ve ancak homeomorfsa aynı homotopi tipindedir. Dolayısıyla iki sonlu $T_0$ uzayı, ancak ve ancak çekirdekleri homeomorfsa aynı homotopi tipindedir.
:::

İspatın üç adımı vardır.

1. Bir homotopi denkliğinin iki homotopisini @lem:htpy-finite-fence ile çitler olarak yazın.
2. Her çit boyunca birim dönüşüm ucundan başlayarak yürüyün ve her adımda @lem:htpy-minimal-identity kullanın.
3. @prop:htpy-beat-point-removal ile minimal uzaylardan çekirdeklere geçin.

::: proof
Adım 1. $X$ ve $Y$ minimal olsun ve $f \colon X \to Y$ ile $g \colon Y \to X$, $g f \simeq \mathrm{id}_X$ ve $f g \simeq \mathrm{id}_Y$ olan dönüşümler olsun. @lem:htpy-finite-fence gereğince her $i$ için $h_{i-1}$ ve $h_i$ karşılaştırılabilir olacak biçimde $g f = h_0, h_1, \dots, h_n = \mathrm{id}_X$ dönüşümleri vardır.

Adım 2. $h_{n-1}$ dönüşümü $\mathrm{id}_X$ ile karşılaştırılabilirdir, bu yüzden @lem:htpy-minimal-identity gereğince $h_{n-1} = \mathrm{id}_X$. Sonra $h_{n-2}$, $\mathrm{id}_X$ ile karşılaştırılabilirdir, yani $h_{n-2} = \mathrm{id}_X$. Çit boyunca aşağı inerek $g f = h_0 = \mathrm{id}_X$ buluruz. Aynı biçimde $f g = \mathrm{id}_Y$. Demek ki $f$, sürekli tersi $g$ olan sürekli bir birebir örten dönüşümdür, yani bir homeomorfizmadır.

Adım 3. $X_c$ ve $Y_c$, sonlu $T_0$ uzayları $X$ ve $Y$'nin çekirdekleri olsun. O zaman $X \simeq X_c$ ve $Y \simeq Y_c$. $X \simeq Y$ ise $X_c \simeq Y_c$ olur ve çekirdekler 2. adım gereğince homeomorftur. Tersine, $X_c \cong Y_c$ ise $X \simeq X_c \simeq Y_c \simeq Y$.
:::

::: corollary cor:htpy-core-unique (Çekirdek tektir) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
Sonlu bir $T_0$ uzayının bütün çekirdekleri homeomorftur. Sonlu bir $T_0$ uzayı, ancak ve ancak çekirdeği tek bir noktaysa büzülebilirdir.
:::

::: proof
$X$'in iki çekirdeği $X$ ile aynı homotopi tipindedir, bu yüzden @thm:htpy-stong gereğince homeomorftur. Tek nokta bir minimal sonlu uzaydır. $X$ büzülebilirse çekirdeği bir noktanın homotopi tipindedir, dolayısıyla @thm:htpy-stong gereğince bir noktadır. Tersine, çekirdek tek bir noktaysa $X$ bir noktanın homotopi tipindedir, yani $X$ büzülebilirdir.
:::

## Dört noktalı çember

$S$, $a$, $b$, $c$ ve $d$ noktalarından oluşan ve $a < c$, $a < d$, $b < c$ ve $b < d$ olan dört noktalı uzay olsun. Açık kümeleri aşağı kümelerdir, bu yüzden $a$ ve $b$ açık noktalar, $c$ ve $d$ kapalı noktalardır (@fig:htpy-finite). $\hat{U}_c = \{ a, b \}$ kümesinin en büyük elemanı yoktur ve $\hat{F}_a = \{ c, d \}$ kümesinin en küçük elemanı yoktur. Aynısı $d$ ve $b$ için de geçerlidir. Böylece $S$'nin vuruş noktası yoktur ve dört noktalı bir minimal sonlu uzaydır. @cor:htpy-core-unique gereğince $S$ büzülebilir değildir.

$S$ uzayı, iki açık yay $a$ ve $b$ ile iki kapalı nokta $c$ ve $d$'den oluşan bir çembere benzer; her kapalı nokta iki yayın da ucundadır. Kısım 7.5 onun homolojisini hesaplar ve bu, $S^1$'in homolojisidir. McCord teoremi (@exr:htpy-mccord) nedenini verir: temel grupta ve homolojide izomorfizma doğuran bir $S^1 \to S$ dönüşümü vardır. Ama $S^1$ ile $S$ aynı homotopi tipinde değildir. $S$ bağlantılıdır, bu yüzden bir $S \to S^1$ dönüşümünün görüntüsü, bir Hausdorff uzayının sonlu bağlantılı bir alt kümesidir ve bu tek bir noktadır. Demek ki her $S \to S^1$ dönüşümü sabittir ve bir homotopi denkliği $\mathrm{id}_{S^1}$'i sıfıra homotop yapardı. Bölüm 2 bunun doğru olmadığını gösterir.

::: figure fig:htpy-finite {fig=g5-htpy-finite width=0.9}
Hasse diyagramı olarak sonlu uzaylar. (a) Beş noktalı bir uzay: dört noktalı çembere $c$'nin üstünde bir $e$ noktası eklenmiştir. $e$'den aşağı tek bir ayrıt iner, yani $e$ aşağı vuruş noktasıdır. $c$'den yukarı tek bir ayrıt çıkar, yani $c$ yukarı vuruş noktasıdır. (b) $e$'nin çıkarılması, dört noktaya deformasyon retraksiyonu. (c) Vuruş noktası olmayan dört noktalı çember $S$, çember olarak çizilmiştir: açık noktalar $a$ ve $b$ iki açık yaydır, kapalı noktalar $c$ ve $d$ onların uçlarını birleştirir.
:::

@fig:htpy-finite (a) içinde hem $e$ hem $c$ vuruş noktasıdır. $e$'yi çıkarmak $S$'yi verir. $c$'yi çıkarmak $a$, $b$, $d$ ve $e$ noktalarını verir; $X$'te $a < c < e$ olduğundan $a, b < d$ ve $a, b < e$ olur. Bu yine $S$'nin bir kopyasıdır, tıpkı @cor:htpy-core-unique sonucunun söylediği gibi.

## Çekirdekleri hesaplamak

::: algorithm alg:htpy-core (Sonlu bir uzayın çekirdeği)
1. girdi: $\{ 0, 1, \dots, n - 1 \}$ üzerinde bir kısmi sıralama olarak verilen sonlu bir $T_0$ uzayı $X$
2. $\hat{U}_x$'in en büyük elemanı ya da $\hat{F}_x$'in en küçük elemanı olacak biçimde bir $x$ noktası bulun
3. böyle bir nokta yoksa $X$'i döndürün
4. $x$'i $X$'ten çıkarın ve 2. adıma gidin
:::

`examples/G5/finitespace/finitespace.go` dosyasındaki `Core` fonksiyonu bu algoritmayı izler. İndisi en küçük vuruş noktasını, istenirse indisi en büyük olanı alır; böylece sonucun seçime bağlı olmadığı test edilebilir.

Her turda en çok $n$ nokta test edilir ve bir nokta çıkarılır, her test de yalnızca bir noktanın altındaki ve üstündeki noktalara bakar. Bu yüzden süre $n$'nin bir polinomuyla sınırlıdır.

Sonlu uzaylar, Bölüm 6'da ele alınan simpleksel komplekslerden gelir. $0, 1, \dots, m$ köşeleri üzerindeki bir simpleksel kompleks, bir yüzün boş olmayan her alt kümesi yine bir yüz olacak biçimde, boş olmayan alt kümelerden, yani yüzlerden oluşan bir $K$ kümesidir. Onun *yüz uzayı* $\mathcal{X}(K)$, içerme ile sıralanmış yüzler kümesidir.

::: algorithm alg:htpy-face-poset (Bir simpleksel kompleksin yüz uzayı)
1. girdi: bir simpleksel kompleks $K$'nin maksimal yüzleri $\sigma_1, \dots, \sigma_k$
2. her $\sigma_j$ için boş olmayan alt kümeleri listeleyin ve her alt kümeyi bir kez tutun
3. yüzleri önce büyüklüğe, sonra ada göre sıralayın
4. $\tau \subseteq \sigma$ olduğunda $\tau \le \sigma$ olacak biçimde yüzleri döndürün
:::

Aynı dosyadaki `FacePoset` fonksiyonu, $0$'dan $9$'a kadar köşeler için bu algoritmayı izler; $\sigma_j$'nin alt kümeleri bit maskeleriyle listelenir.

::: example ex:htpy-triangle-core (Üçgen)
$0$, $1$ ve $2$ köşeli üçgenin $7$ yüzü vardır: üç köşe, üç ayrıt ve $012$ yüzü. Yüz uzayının en büyük elemanı $012$'dir, bu yüzden her ayrıt bir yukarı vuruş noktasıdır. Program yüzleri $01$, $0$, $1$, $02$, $2$, $12$ sırasıyla çıkarır ve $\{ 012 \}$ çekirdeğini bırakır. $01$ çıkarıldıktan sonra $0$ köşesi yalnızca $02$ ve $012$'nin altındadır ve $02 < 012$ olduğundan $0$ bir yukarı vuruş noktasıdır. Demek ki üçgenin yüz uzayı büzülebilirdir.
:::

Üçgenin sınırının $012$ dışında $6$ yüzü vardır. Yüz uzayının vuruş noktası yoktur, bu yüzden kendi çekirdeğidir (@exr:htpy-triangle-boundary-core). $6$ noktası vardır, $S$'nin ise $4$ noktası vardır; bu yüzden @thm:htpy-stong gereğince iki uzay, ikisi de çemberin modeli olsa da aynı homotopi tipinde değildir.

::: check chk:htpy-finite
1. Dört noktalı $S$ çemberinin açık kümelerini listeleyin.
2. En büyük elemanı olan sonlu bir uzay büzülebilir midir? Nedenini yazın.
3. Üçgenin yüz uzayında, herhangi bir çıkarma yapılmadan önce hangi noktalar vuruş noktasıdır?
:::
