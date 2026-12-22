---
title: Sonlu kesişim özelliği ve çarpımlar
source: content/N3-real-analysis/04-compactness/06-cpt-products.md
source_hash: "b3328193"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $K$ uzayının açık örtüsü, birleşimi $K$ olan açık kümelerin bir ailesidir. Bu kümelerin tümleyenleri, kesişimi boş olan kapalı kümelerdir. Yani açık kümeler ve birleşimler hakkında bir ifade olan kompaktlık, kapalı kümeler ve kesişimlerle yeniden ifade edilebilir. Bu yeniden ifade, iç içe aralıkların, Bölüm 3'ün söz verdiği kompakt biçimini verir.

::: definition def:cpt-fip (Sonlu kesişim özelliği)
Bir $(F_i)_{i \in I}$ kümeler ailesinin her sonlu alt ailesinin kesişimi boş değilse, bu aile **sonlu kesişim özelliği**ni (finite intersection property) taşır: tüm $i_1, \dots, i_n \in I$ için $F_{i_1} \cap \dots \cap F_{i_n} \ne \emptyset$.
:::

::: lean def:cpt-fip
:::

$n \ge 1$ olmak üzere $\mathbb{R}$ içindeki $[n, \infty)$ kapalı kümeleri sonlu kesişim özelliğini taşır, çünkü bunların sonlu bir kesişimi, $n$'si en büyük olan kümedir. Bunların kesişimi boştur. $(0, 1]$ içinde $(0, 1/n]$ kapalı kümeleri de aynı biçimde davranır. İki uzay da kompakt değildir ve sonraki önerme bunun nedeninin bu olduğunu söyler.

::: proposition prop:cpt-fip (Kapalı kümelerle kompaktlık)
Bir $K$ metrik uzayı, ancak ve ancak $K$'nin sonlu kesişim özelliğini taşıyan her kapalı kümeler ailesinin kesişimi boş değilse kompakttır.
:::

::: proof
$K$ kompakt olsun ve $(F_i)$, $K$'nin kapalı kümelerinden oluşan ve sonlu kesişim özelliğini taşıyan bir aile olsun. $\bigcap_i F_i$ kümesinin boş olduğunu varsayın. $U_i = K \setminus F_i$ kümeleri açıktır ve birleşimleri $K \setminus \bigcap_i F_i = K$'dir. Sonlu bir alt örtü olan $U_{i_1}, \dots, U_{i_n}$ için $F_{i_1} \cap \dots \cap F_{i_n} = K \setminus (U_{i_1} \cup \dots \cup U_{i_n}) = \emptyset$ olur. Bu, sonlu kesişim özelliğiyle çelişir.

Tersine, $(U_i)$, $K$'nin sonlu alt örtüsü olmayan bir açık örtüsü olsun. $F_i = K \setminus U_i$ kümeleri kapalıdır. Sonlu bir kesişim $F_{i_1} \cap \dots \cap F_{i_n}$, $U_{i_1} \cup \dots \cup U_{i_n}$ kümesinin tümleyenidir. Bu birleşim $K$'nin tamamı olmadığından kesişim boş değildir. Ama $\bigcap_i F_i = K \setminus \bigcup_i U_i$ boştur. Demek ki koşul sağlanmaz.
:::

::: lean prop:cpt-fip
:::

Boş olmayan kümelerin iç içe bir dizisi sonlu kesişim özelliğini taşır, çünkü bunların sonlu bir kesişimi aralarındaki en küçük kümedir. Bu, iç içe aralıkların kompakt biçimini verir.

::: corollary cor:cpt-nested-compact (İç içe kompakt kümeler)
$K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$, bir $X$ metrik uzayının boş olmayan kompakt kümeleri olsun. O zaman $\bigcap_n K_n$ boş değildir ve kompakttır.
:::

::: proof
Her $K_n$, @prop:cpt-closed-bounded gereğince $X$ içinde kapalıdır, dolayısıyla kompakt $K_1$ uzayının bir kapalı kümesidir. Kümeler iç içedir ve hiçbiri boş değildir, bu yüzden sonlu kesişim özelliğini taşırlar. @prop:cpt-fip önermesi $K_1$ uzayına uygulanınca kesişimlerinin boş olmadığı görülür. Kesişim kapalıdır ve $K_1$ içinde yer alır, bu yüzden @prop:cpt-closed-subset gereğince kompakttır.
:::

::: lean cor:cpt-nested-compact
:::

Bunu Cantor kesişim teoremiyle (@thm:cmpl-cantor-intersection) karşılaştırın. O teorem tam bir uzay ve $0$'a yakınsayan çaplar ister ve tek bir ortak nokta verir. Burada kümelerin kompaktlığı iki koşulun yerini alır ve kesişim, @fig:cpt-fip içinde olduğu gibi büyük olabilir. $K_n = [a_n, b_n]$ kapalı sınırlı aralıkları için sonuç, N1'in iç içe aralık özelliğini (@prop:reals-nested-intervals) uzunluklara bir koşul koymadan eksiksiz olarak verir.

::: figure fig:cpt-fip {fig=n3-cpt-fip width=1}
Düzlemde iç içe kompakt kümeler $K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$. Her biri kapalı bir elips bölgesidir ve $n$ büyüdükçe daha koyu gölgelenmiştir. Çapları $0$'a yakınsamaz. Renkli çizilen kesişim tek bir nokta değil, bütün bir elips bölgesidir.
:::

## İki uzayın çarpımı

$X$ ve $Y$ metrik uzaylar olsun ve $X \times Y$ kümesine @def:ms-product-metric tanımındaki $d_1$, $d_2$ ya da $d_\infty$ çarpım metriklerinden birini verelim. @eq:ms-product-comparison gereğince üç metriğin yakınsak dizileri aynıdır. $d_\infty$ iki uzaklıktan büyüğü olduğundan, bu metrik için $(x_n, y_n)$ dizisi ancak ve ancak $X$ içinde $x_n \to x$ ve $Y$ içinde $y_n \to y$ ise $(x, y)$'ye yakınsar.

::: proposition prop:cpt-product-two (İki kompakt uzayın çarpımı)
$X$ ve $Y$ kompakt metrik uzaylar ise $X \times Y$, üç çarpım metriğinin her biri için kompakttır.
:::

::: proof
$X \times Y$ uzayının dizisel kompakt olduğunu gösterir ve @thm:cpt-sequential-equivalence teoremini kullanırız. $(x_n, y_n)$, $X \times Y$ içinde bir dizi olsun. $X$ dizisel kompakt olduğundan bir $(x_{n_k})$ alt dizisi $X$ içinde yakınsar. $Y$ dizisel kompakt olduğundan $(y_{n_k})$ dizisinin $Y$ içinde yakınsayan bir $(y_{n_{k_j}})$ alt dizisi vardır. $(x_{n_{k_j}})$ dizisi yakınsak bir dizinin alt dizisidir, bu yüzden yine yakınsar. Böylece $(x_{n_{k_j}}, y_{n_{k_j}})$ dizisi $X \times Y$ içinde yakınsar.
:::

::: lean prop:cpt-product-two
:::

Tümevarımla, sonlu sayıda kompakt uzayın çarpımı kompakttır. Bu, $\mathbb{R}^m$ içindeki $[-R, R]^m$ küplerinin, $m$ kompakt aralığın çarpımı olarak kompakt olduğunun üçüncü bir ispatını verir.

## Sayılabilir çarpımlar

Sonsuz sayıda çarpan için $d_1$, $d_2$ ve $d_\infty$ çarpım metrikleri sonsuz değerler alabilir. Hızla azalan ağırlıklı bir toplam bunu önler.

::: theorem thm:cpt-countable-product (Kompakt uzayların sayılabilir çarpımları)
Her $n \ge 1$ için $(X_n, d_n)$ bir metrik uzay olsun ve $X$, her $n$ için $x_n \in X_n$ olan $x = (x_1, x_2, \dots)$ dizilerinin kümesi olsun. Şunu tanımlayalım:
$$ d(x, y) = \sum_{n=1}^{\infty} 2^{-n} \min\big(d_n(x_n, y_n), 1\big) . $$ {#eq:cpt-product-metric}

1. $d$ fonksiyonu $X$ üzerinde bir metriktir. $X$'in bir $(x^{(k)})$ dizisi, ancak ve ancak her $n$ için $X_n$ içinde $x^{(k)}_n \to x_n$ ise $d$ için $x$'e yakınsar.
2. Her $X_n$ kompakt ise $X$ kompakttır.
:::

::: proof
*1. madde.* Serinin terimleri en çok $2^{-n}$'dir, bu yüzden seri yakınsar ve $d(x, y) \le 1$ olur. Her $\min(d_n, 1)$ fonksiyonu, @exr:ms-truncated-metric gereğince $X_n$ üzerinde bir metriktir. Bu yüzden serinin terimleri simetriktir ve üçgen eşitsizliğini sağlar, toplam da öyledir. Toplam yalnızca her terim $0$ olduğunda, yani $x = y$ iken $0$ olur.

$d(x^{(k)}, x) \to 0$ ise $\min(d_n(x^{(k)}_n, x_n), 1) \le 2^n d(x^{(k)}, x) \to 0$ olur, dolayısıyla her $n$ için $x^{(k)}_n \to x_n$ olur. Tersine, her terimin yakınsadığını varsayın ve $\varepsilon > 0$ olsun. $2^{-N} < \varepsilon/2$ olacak biçimde $N$ seçin, böylece $n > N$ olan terimlerin toplamı $\varepsilon/2$'den küçük olur. Her $n \le N$ için, $k \ge k_n$ iken $d_n(x^{(k)}_n, x_n) < \varepsilon/2$ olacak bir $k_n$ vardır. $k \ge \max(k_1, \dots, k_N)$ için ilk $N$ terimin toplamı $\tfrac{\varepsilon}{2} \sum_{n \le N} 2^{-n} < \varepsilon/2$ sınırından küçüktür. Böylece $d(x^{(k)}, x) < \varepsilon$ olur.

*2. madde.* $(x^{(k)})$, $X$ içinde bir dizi olsun. Her koordinatın yakınsadığı bir alt dizi bulacağız. $X_1$ dizisel kompakt olduğundan, boyunca $x^{(k)}_1$ birinci koordinatlarının yakınsadığı sonsuz bir $N_1$ indis kümesi vardır. $X_2$ dizisel kompakt olduğundan, boyunca ikinci koordinatların da yakınsadığı sonsuz bir $N_2 \subseteq N_1$ kümesi vardır. Böyle sürdürerek $N_1 \supseteq N_2 \supseteq \cdots$ sonsuz kümelerini elde ederiz. Burada $N_n$ boyunca $1, \dots, n$ koordinatları yakınsar.

Şimdi köşegeni alalım. $k_1 \in N_1$ seçin ve $k_{j+1} > k_j$ olacak biçimde $k_{j+1} \in N_{j+1}$ seçin. Sabit bir $n$ için $j \ge n$ olan $k_j$ indisleri $N_n$ içinde yer alır ve artar. Bu yüzden $(x^{(k_j)}_n)_{j \ge n}$ dizisi, $N_n$ boyunca $n$'inci koordinatların yakınsak dizisinin bir alt dizisidir ve yakınsar. 1. madde gereğince $(x^{(k_j)})$ dizisi $X$ içinde yakınsar. Böylece $X$ dizisel kompakttır ve @thm:cpt-sequential-equivalence gereğince kompakttır.
:::

2\. maddenin ispatı, Cantor'un köşegen yönteminin yeni bir kullanımıdır. F1'de bu yöntem, bir listedeki her diziden farklı olan bir basamak dizisi kurmuştu (@thm:cantor-diagonal). Burada tüm koordinatlara aynı anda hizmet eden tek bir alt dizi kurar. @prop:cpt-rm-sequential önermesinin sonlu boyutlu ispatı her koordinat için yeni bir alt diziye geçiyor ve $m$ adımdan sonra duruyordu. Köşegen, sonsuz sayıdaki adımların hepsini tek bir dizide yapar.

::: example ex:cpt-products (Kompakt çarpımlar)
1. $d(\sigma, \tau) = \sum_n 2^{-n} |\sigma_n - \tau_n|$ ile, 0 ve 1'lerden oluşan sonsuz dizilerin $\{0, 1\}^{\mathbb{N}}$ kümesi kompakttır. Her çarpan $\{0, 1\}$ sonludur, dolayısıyla kompakttır. İlk $n$ terimi aynı olan iki dizi arasındaki uzaklık en çok $2^{-n}$'dir. @sec:cpt-cantor-set, bu uzayın bir kopyasını $[0, 1]$ içinde bulur.
2. Terimleri $[0, 1]$ içinde olan tüm dizilerin $[0, 1]^{\mathbb{N}}$ kümesi, @eq:cpt-product-metric metriği için kompakttır. Bu küme $\ell^2$ içinde yer almaz ve içinde $e^{(n)}$ birim vektörleri $0$'a yakınsar, çünkü her koordinat yakınsar.
3. Hilbert küpü, $[0, 1/n]$ aralıklarının çarpımıdır. Bunun üzerinde @eq:cpt-product-metric metriğinin ve $\ell^2$'nin $d_2$ metriğinin yakınsak dizileri aynıdır (@exr:cpt-hilbert-diagonal). Bu, @prop:cpt-hilbert-cube için ikinci bir ispat verir.
:::

G1'deki Tychonoff teoremi, çarpım üzerinde uygun bir açık küme kavramı için, kompakt uzayların her çarpımının kompakt olduğunu söyler. Sayılamaz sayıda çarpanla bir metrik yoktur ve ispat, köşegenin yerine seçim aksiyomunu gerektirir.

::: check chk:cpt-products
1. $F_n = \{ x \in \ell^2 : d_2(x, 0) \le 1, \ x_1 = \dots = x_n = 0 \}$ kapalı kümelerinin iç içe olduğunu ve boş olmadığını gösterin. Kesişimleri nedir?
2. $\ell^2$ içinde $G_n = \{ e^{(k)} : k \ge n \}$ olsun. $G_n$ kümelerinin kapalı, sınırlı ve iç içe olduğunu, boş olmadığını, kesişimlerinin ise boş olduğunu gösterin. Bu neden @cor:cpt-nested-compact ile çelişmez?
3. $\{0, 1\}^{\mathbb{N}}$ içinde $0, 0, 0, \dots$ dizisi ile $1, 1, 1, \dots$ dizisi arasındaki uzaklık nedir? $\sigma$ ile yalnızca $n$'inci yerde $\sigma$'dan farklı olan dizi arasındaki uzaklık nedir?
:::
