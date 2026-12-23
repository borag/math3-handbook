---
title: "Pürüzsüz afin düzlem eğrileri"
source: content/G6-riemann-surfaces/01-riemann-surfaces/06-rsurf-affine-curves.md
source_hash: "87d518c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt{z}$'nin yüzeyi, $\mathbb{C}^2$ içindeki $w^2 = z$ kümesiydi. Daha birçok yüzey aynı yolla, iki değişkenli polinomların sıfır kümeleri olarak ortaya çıkar. Bu kısım, tekil nokta olmadığında böyle bir sıfır kümesinin her bağlantılı bileşeninin bir Riemann yüzeyi olduğunu gösterir ve $y^2 = h(x)$ eğrilerini inceler.

## Tekil noktası olmayan eğriler

::: definition def:rsurf-affine-curve (Pürüzsüz afin düzlem eğrisi)
$F \in \mathbb{C}[x, y]$ sabit olmayan bir polinom ve $C = \{ (x, y) \in \mathbb{C}^2 : F(x, y) = 0 \}$ olsun. $C$'nin bir noktasında $F_x$ ve $F_y$'nin ikisi de sıfır oluyorsa bu nokta tekildir. $C$ kümesinin tekil noktası yoksa, yani $F$, $F_x$ ve $F_y$'nin $\mathbb{C}^2$ içinde ortak sıfırı yoksa, $C$'ye **pürüzsüz afin düzlem eğrisi** (smooth affine plane curve) denir.
:::

::: lean def:rsurf-affine-curve
:::

$y = x^2$ parabolü ve $x^2 + y^2 = 1$ çemberi pürüzsüzdür. $y^2 = x^3$ eğrisinin $(0, 0)$'da bir tekil noktası, bir sivri noktası vardır; $y^2 = x^2 (x + 1)$'in ise $(0, 0)$'da bir tekil noktası, bir düğümü vardır. Bir eğri boş değildir: $F$'nin $y$'ye göre derecesi $m \ge 1$ ise $x$'in çoğu değeri için $F(x, y)$ polinomunun bir $y$ kökü vardır. $m = 0$ ise $x$ ile $y$'nin yerini değiştirin.

::: theorem thm:rsurf-affine-curve (Pürüzsüz afin eğrilerin bileşenleri Riemann yüzeyleridir) {lean="none: Mathlib has no complex manifold structure on a smooth affine plane curve, and its charts by the implicit function theorem are a long construction"}
$C$, $F$ ile verilen pürüzsüz bir afin düzlem eğrisi ve $(a, b) \in C$ olsun.

1. $F_y(a, b) \neq 0$ ise $a$'nın çevresinde bir $D$ diski, $\mathbb{C}^2$ içinde $(a, b)$'nin bir $W$ komşuluğu ve holomorf bir $g \colon D \to \mathbb{C}$ vardır ki $C \cap W$, $g$'nin grafiğidir ve grafik üzerinde $g' = -F_x / F_y$ olur. $(x, y) \mapsto x$ dönüşümü $C \cap W$ üzerinde bir karmaşık haritadır.
2. $F_x(a, b) \neq 0$ ise, $x$ ile $y$'nin yeri değiştirilerek, aynısı geçerlidir.
3. Madde 1 ve 2'nin haritaları $C$ üzerinde holomorf bir atlas oluşturur. Bu atlasla $C$'nin her bağlantılı bileşeni bir Riemann yüzeyidir ve $x$ ile $y$ onun üzerinde holomorf fonksiyonlardır.
:::

::: proof
Madde 1. $x = x_1 + i x_2$, $y = y_1 + i y_2$ ve $F = u + i v$ yazın; böylece $F$ pürüzsüz bir $\mathbb{R}^4 \to \mathbb{R}^2$ dönüşümü olur. Her değişkendeki Cauchy-Riemann denklemleri gereğince, $F$'nin $(y_1, y_2)$ değişkenlerine göre türevi, $F_y = \alpha + i \beta$ karmaşık sayısıyla çarpmanın matrisidir:
$$ B = \begin{pmatrix} \alpha & -\beta \\ \beta & \alpha \end{pmatrix} , \qquad \det B = \alpha^2 + \beta^2 = |F_y|^2 . $$
Aynı biçimde $(x_1, x_2)$'ye göre $A$ türevi $F_x$ ile çarpmadır. $(a, b)$'de $B$ matrisi tersinirdir. @thm:implicit-function gereğince, $C \cap W$, $g$'nin grafiği olacak biçimde $D \ni a$ ve $W \ni (a, b)$ açık kümeleri ve $D$ üzerinde pürüzsüz bir $g$ vardır ve $Dg = -B^{-1} A$ olur. Bu, $-F_x/F_y$ ile çarpma, yani karmaşık doğrusal bir dönüşümdür. Türevi her noktada karmaşık doğrusal olan pürüzsüz bir dönüşüm Cauchy-Riemann denklemlerini sağlar, bu yüzden $g$ holomorftur ve $g' = -F_x/F_y$ olur. $D$'yi bir diske, $W$'yi de bu diskin üzerindeki parçasına küçültün. $x$'e izdüşüm, $C \cap W$'yi homeomorfizmayla $D$ üzerine gönderir ve tersi $x \mapsto (x, g(x))$'tir.

Madde 2, değişkenlerin yeri değiştirilmiş olarak madde 1'dir. Madde 3. $C$'nin tekil noktası olmadığından haritalar $C$'yi örter. $x$ ile verilen iki harita kesişimlerinde uyuşur, bu yüzden geçiş dönüşümleri birim dönüşümdür. $x$ ile verilen bir harita ile $y$ ile verilen bir haritanın kesişiminde geçiş dönüşümü $x \mapsto g(x)$'tir ve holomorftur. $C$ kümesi $\mathbb{C}^2$'nin bir alt uzayıdır, bu yüzden sayılabilir bir tabanı olan bir Hausdorff uzayıdır. Yerel olarak disklere homeomorftur, bu yüzden bağlantılı bileşenleri $C$ içinde açıktır ve her biri bir Riemann yüzeyidir. $x$ ile verilen bir haritada $x$ fonksiyonu birim dönüşüm, $y$ ise $g$'dir, bu yüzden ikisi de holomorftur.
:::

Pürüzsüz bir afin düzlem eğrisinin bağlantılı olması gerekmez. Örneğin $x (x - 1) = 0$, ayrık iki doğrudan oluşur.

Hiçbir pürüzsüz afin düzlem eğrisi kompakt değildir. Gerçekten de kompakt bir $K$ bileşeni, @thm:rsurf-compact-constant gereğince ikisi de sabit olan $x$ ve $y$ holomorf fonksiyonlarını taşırdı. O zaman $K$ bir nokta olurdu, ama $K$, $C$ içinde açıktır ve her noktasının yakınında disklere homeomorftur. Kısım 1.7, eğriyi kompakt yapmak için sonsuzdaki noktaları ekler.

## y² = h(x) eğrileri

$h$, kökleri birbirinden farklı $a_1, \dots, a_n$ olan, derecesi $n \ge 1$ olan bir polinom ve $C$, $y^2 = h(x)$ eğrisi olsun. Kök olmayan bir $x$ noktasının üzerinde $C$'nin iki noktası, $(x, \pm y)$, yani $\sqrt{h(x)}$'in iki değeri vardır. Bir $a_j$ kökünün üzerinde yalnız bir noktası, $(a_j, 0)$ vardır.

::: proposition prop:rsurf-hyperelliptic-chart (y² = h(x)'in haritaları) {lean="none: the charts are those of a smooth affine plane curve, and Mathlib has no complex manifold structure on such a curve"}
$C$ eğrisi pürüzsüz bir afin düzlem eğrisidir ve bir Riemann yüzeyidir. $y \neq 0$ olan bir noktanın yakınında $x$ fonksiyonu bir haritadır. $(a_j, 0)$ yakınında $y$ fonksiyonu bir haritadır ve bu haritada
$$ x = a_j + \frac{y^2}{h'(a_j)} + O(y^4) . $$ {#eq:rsurf-branch-chart}
olur. Demek ki $(x, y) \mapsto x$ dönüşümünün katlılığı $(a_j, 0)$'da $2$, öteki yerlerde $1$'dir.
:::

::: proof
$F = y^2 - h(x)$ için $F_y = 2y$ ve $F_x = -h'(x)$'tir. $F$, $F_x$ ve $F_y$'nin ortak bir sıfırında $y = 0$, dolayısıyla $h(x) = 0$ ve $h'(x) = 0$ olur; kökleri birbirinden farklı olan bir polinomun bir kökü bunu sağlayamaz. Demek ki $C$ pürüzsüzdür. $y \neq 0$ olan bir noktada $F_y \neq 0$'dır ve @thm:rsurf-affine-curve, $x$'i bir harita yapar. $(a_j, 0)$'da $F_x = -h'(a_j) \neq 0$'dır, bu yüzden $y$ bir haritadır ve $x = g(y)$, $0$ yakınında holomorftur. $h(g(y)) = y^2$ denklemi $y$'ye göre çifttir ve $h$, $a_j$ yakınında birebirdir, bu yüzden $g$ çift fonksiyondur. Derecesi $2$ olan terimleri karşılaştırmak @eq:rsurf-branch-chart eşitliğini verir. $x$'in katlılığı, $g - a_j$'nin $0$'daki mertebesidir ve bu $2$'dir.

$C$'nin bağlantılı olduğunu göstermek kalır. $B = \{ a_1, \dots, a_n \}$ ve $C' = C \setminus \{ y = 0 \}$ olsun. @thm:rsurf-affine-curve teoreminin 1. maddesi gereğince her $x_0 \notin B$'nin, üzerinde $C'$'nin iki $\pm g$ grafiğinden oluştuğu bir diski vardır, bu yüzden $x \colon C' \to \mathbb{C} \setminus B$ iki yapraklı bir örtüdür. $C'$'nin her bileşeni $C'$ içinde hem açık hem kapalıdır, bu yüzden $\mathbb{C} \setminus B$'nin bir ya da iki yapraklı bir örtüsüdür. $(a_1, 0)$'daki $y$ haritasında $0 < |y| < r$ delinmiş diski bağlantılıdır ve $C'$ içindedir. $x$ değerleri aynı olan $y$ ve $-y$ noktalarının ikisini de içerir, bu yüzden $C'$'nin bir bileşeni bir lifin her iki noktasını da içerir. Bu bileşenin iki yaprağı vardır, bu yüzden $C'$'nin tamamıdır. Her $(a_j, 0)$ noktası $C'$'nin noktalarının bir limitidir, bu yüzden $C$, bağlantılı $C'$ kümesinin kapanışıdır ve bağlantılıdır.
:::

Ana örnek, kökleri beş tane beşinci dereceden birim kök olan $y^2 = x^5 - 1$'dir. @fig:rsurf-real-hyperelliptic, onun gerçek noktalarını ve $x$-düzleminde Kısım 1.1'in izlemeyi öğrettiği ilmekleri gösterir. Yalnızca bir kökün çevresinde dönen bir ilmek, @eq:rsurf-branch-chart gereğince $y$'nin işaretini değiştirir, çünkü orada $y$ bir haritadır ve $x - a_j$ yaklaşık $y^2/h'(a_j)$'dir. Büyük bir $|x| = R$ çemberi beş kökün hepsinin çevresinde döner. Onun üzerinde $y$ yaklaşık $\pm x^{5/2}$'dir ve bir turdan sonra işareti değişir. Demek ki iki yaprak sonsuzda da yer değiştirir ve Kısım 1.7 oraya tek bir nokta ekler.

::: figure fig:rsurf-real-hyperelliptic {fig=g6-rsurf-real-hyperelliptic width=0.95}
(a) $y^2 = x^5 - 1$'in $x \ge 1$ için, $y \mapsto -y$ altında simetrik olan gerçek noktaları. Eğri $x$-eksenini $(1, 0)$'da keser; orada teğeti düşeydir ve $y$ bir haritadır. (b) $x^5 = 1$'in beş köküyle $x$-düzlemi, $x = 1$'in çevresinde küçük bir ilmek ve beş kökün hepsinin çevresinde büyük bir ilmek. Her ilmek boyunca $y$'nin iki değeri yer değiştirir.
:::

## Kökleri bilgisayarla izlemek

$x$-düzlemindeki bir yolun üzerinde $y$'nin değerleri sayısal olarak izlenebilir. Fikir, $x$'i küçük adımlarla hareket ettirmek ve her adımda $y$'yi, $g' = -F_x/F_y$ türeviyle yapılan bir tahminden başlayarak, $y$'ye göre Newton yöntemiyle düzeltmektir. Adım, $y$'nin $F(x, \cdot)$'in öteki köklerine uzaklığına göre küçük olmalıdır. Bu yüzden yol, iki kökün buluştuğu noktalardan, yani $F_y$'nin $C$ üzerindeki sıfırlarından uzak durmalıdır.

::: algorithm alg:rsurf-continue (Bir kökün bir yol boyunca devamı) {lean="none: the proof that the method is correct needs error bounds for Newton steps along a path, which Mathlib does not have"}
1. girdi: bir $F(x, y)$ polinomu, $0 \le t \le 1$ için bir $x(t)$ yolu, $F(x(0), y)$'nin $F_y(x(0), y_0) \ne 0$ olan bir $y_0$ kökü, bir $h$ ilk adımı ve bir $\tau$ toleransı.
2. $t = 0$ ve $y = y_0$ alın.
3. $t < 1$ olduğu sürece $s = \min(t + h, 1)$ alın. $(t, y)$'den $s$'ye bir adım $Y = y - (F_x/F_y)(x(t), y) \, (x(s) - x(t))$ tahminini yapar, sonra $|F(x(s), Y)| < \tau$ olana kadar en çok $20$ kez $Y$'nin yerine $Y - F(x(s), Y)/F_y(x(s), Y)$ koyar.
4. $t$'den $s$'ye bir adımla $Y_1$'i ve $(t + s)/2$'den geçen iki adımla $Y_2$'yi hesaplayın.
5. Bir adım $F_y = 0$ ile karşılaştıysa ya da $|F| < \tau$'ya ulaşamadıysa ya da $|Y_1 - Y_2| > \sqrt{\tau}$ ise $h$'yi yarıya indirin. Sonra $h < 10^{-9}$ ise bir hatayla durun, çünkü yol $F_y = 0$ olan bir noktaya fazla yakındır; değilse adım 3'e dönün. Öteki durumda $t = s$ ve $y = Y_2$ alın ve $h$ ilk adımdan küçükse iki katına çıkarın.
6. $y$'yi, yani $y_0$'ın $x(t)$ boyunca devamının sonunu döndürün.
:::

Go paketi `continuation`, @alg:rsurf-continue algoritmasını uygular. $F = y^2 - x$ ve $x = 1$'den başlayan birim çember için, @ex:rsurf-sqrt-loop içindeki gibi, $y_0 = 1$'den $-1$ döndürür. $y^3 = x$ için bir turdan sonra $e^{2 \pi i/3}$, üç turdan sonra $1$ döndürür. $y^2 = x^5 - 1$ için, @fig:rsurf-real-hyperelliptic içindeki her iki ilmek boyunca da iki kökün yerini değiştirir.

::: check chk:rsurf-affine-curves
1. $xy = 1$ eğrisinin pürüzsüz olduğunu ve $x$'in onun tamamı üzerinde bir harita olduğunu gösterin. Bu hangi Riemann yüzeyidir?
2. $y^2 = x^3 - 3x + 2$'nin tekil noktalarını bulun.
3. $y^2 = x^5 - 1$ üzerinde $(2, \sqrt{31})$'deki $dy/dx$'i hesaplayın ve $(1, 0)$'daki $y$ haritasında $x$'in ilk terimlerini yazın.
:::
