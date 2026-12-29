---
title: Sözde sonlu yapılar
source: content/F8-model-theory/03-ultraproducts/07-ulpr-pseudofinite.md
source_hash: "63246a74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{K}$ cismi sonsuzdur ve bütün sonlu cisimlerin sağladığı her cümleyi sağlar. Bu kısım bu özelliği olan yapıları inceler.

## Sonsuz, ama her cümle için sonlu

::: definition def:ulpr-pseudofinite (Sözde sonlu yapı)
Bir **sözde sonlu yapı** (pseudofinite structure), $\mathfrak{M}$ içinde doğru olan her $\mathcal{L}$-cümlesinin sonlu bir modeli olacak biçimde sonsuz bir $\mathfrak{M}$ $\mathcal{L}$-yapısıdır. Bir **sözde sonlu cisim** (pseudofinite field), halkaların dilinde sözde sonlu bir yapı olan bir cisimdir.
:::

Değillemelere geçin: sonsuz bir $\mathfrak{M}$, ancak ve ancak bütün sonlu $\mathcal{L}$-yapılarında doğru olan her cümle $\mathfrak{M}$ içinde doğruysa sözde sonludur. Sözde sonlu bir cisim için sonlu modeller cisim olarak alınabilir, çünkü cümleye sonlu sayıdaki cisim aksiyomunu ekleyebiliriz.

::: proposition prop:ulpr-pseudofinite-ultraproduct (Sözde sonlu, bir ultraçarpıma yakın demektir)
Sonsuz bir $\mathcal{L}$-yapısı, ancak ve ancak sonlu $\mathcal{L}$-yapılarının bir ultraçarpımına elemanter denkse sözde sonludur.
:::

::: proof
Sonlu $\mathfrak{M}_i$'lerle $\mathfrak{M} \equiv \prod_{i \in I} \mathfrak{M}_i / U$ olsun ve $\sigma$, $\mathfrak{M}$ içinde doğru olsun. O zaman $\{i : \mathfrak{M}_i \models \sigma\}$ kümesi $U$ içindedir, dolayısıyla boş değildir ve $\sigma$'nın sonlu bir modeli vardır.

Tersine, $\mathfrak{M}$ sözde sonlu olsun. Her sonlu $\Delta \subseteq \operatorname{Th}(\mathfrak{M})$ için $\Delta$'nın tümel evetlemesi $\mathfrak{M}$ içinde doğrudur, dolayısıyla $\Delta$'nın sonlu bir modeli vardır. @thm:ulpr-elementary-class teoreminin ispatındaki gibi, bu modellerin bir $\mathfrak{N}$ ultraçarpımı $\mathfrak{N} \equiv \mathfrak{M}$ koşulunu sağlar. İndis kümesi $\operatorname{Th}(\mathfrak{M})$'nin sonlu alt kümelerinin kümesidir ve dil herhangi bir büyüklükte olabilir.
:::

Demek ki $\mathbb{K}$ sözde sonlu bir cisimdir ve @ex:ulpr-cycles örneğindeki $G$ çizgesi sözde sonlu bir yapıdır. Sonlu bir $F$ cismi üzerindeki sonsuz bir vektör uzayı sözde sonludur. Gerçekten de $n \geq 1$ için $F^n$ uzaylarının esas olmayan bir ultrafiltreyle bir ultraçarpımı $F$ üzerinde sonsuz bir vektör uzayıdır ve $F$ üzerindeki sonsuz vektör uzaylarının teorisi tamdır (@prop:mstr-spectra). $\operatorname{DLO}$ modelleri sözde sonlu değildir, çünkü boş olmayan sonlu bir doğrusal sıralamanın en büyük elemanı vardır.

::: example ex:ulpr-finite-orders (Sonlu sıralamaların bir ultraçarpımı)
$L_n = \{0 < 1 < \dots < n - 1\}$ ve esas olmayan bir $U$ ile $L = \prod_{n \geq 1} L_n / U$ olsun. @prop:fol-at-least-n gereğince $L$ sıralaması sonsuzdur, dolayısıyla sözde sonludur. İlk ve son elemanı vardır. Son eleman dışındaki her elemanın bir sonraki elemanı, ilk eleman dışındaki her elemanın bir önceki elemanı vardır.

$L$'nin iki elemanının arasında yalnızca sonlu sayıda eleman varsa bu iki elemana *yakın* deyin. İlk elemana yakın elemanlar $\mathbb{N}$'nin bir kopyasını oluşturur. Son elemana yakın elemanlar ters sıralamayla $\mathbb{N}$'nin bir kopyasını oluşturur. Yakın elemanların öbür her sınıfı $\mathbb{Z}$'nin bir kopyasıdır. Şimdi $[a] < [b]$ yakın olmasın ve $c(n) = \lfloor (a(n) + b(n)) / 2 \rfloor$ olsun. Her $k$ için, $U$'ya göre hemen hemen bütün $n$ için $b(n) - a(n) \geq 2k + 2$ olur, dolayısıyla $a(n)$ ile $c(n)$ arasında ve $c(n)$ ile $b(n)$ arasında en az $k$ eleman vardır. Demek ki $[c]$, $[a]$ ile $[b]$ arasındadır ve ikisine de yakın değildir. Dolayısıyla farklı iki sınıf arasında her zaman üçüncü bir sınıf vardır. $\mathbb{Z}$'nin kopyaları yoğun sıralanmıştır ve ilk ya da son kopya yoktur.
:::

## Birebir dönüşümler örtendir

Sonlu bir kümeden kendisine bir dönüşüm, ancak ve ancak örtense birebirdir.

::: proposition prop:ulpr-pigeonhole (Sözde sonlu bir yapının tanımlanabilir dönüşümleri)
$\mathfrak{M}$ sözde sonlu bir yapı, $D \subseteq M^k$ parametrelerle tanımlanabilir bir küme ve $f \colon D \to D$, grafiği parametrelerle tanımlanabilir bir dönüşüm olsun. O zaman $f$, ancak ve ancak örtense birebirdir.
:::

::: proof
Bütün parametreler için ortak bir $a$ sıralısıyla, $D = \varphi(\mathfrak{M}, a)$ olsun ve $\psi(x, y, a)$, $f$'nin grafiğini tanımlasın. $\alpha(z)$ şunu söyleyen formül olsun: $\psi(x, y, z)$, $\varphi(x, z)$ kümesinden kendisine bir dönüşümün grafiğidir ve bu dönüşüm birebirdir. $\beta(z)$ bu dönüşümün örten olduğunu söylesin. $\forall z \, (\alpha(z) \to \beta(z))$ cümlesi her sonlu yapıda doğrudur, dolayısıyla $\mathfrak{M}$ içinde doğrudur. Demek ki $f$ birebirse örtendir. Öbür yön için “birebir” ile “örten” sözlerinin yerlerini değiştirin.
:::

::: example ex:ulpr-not-pseudofinite (Tam sayılar ve gerçek sayılar)
$(\mathbb{Z}, +)$ içinde $x \mapsto x + x$ dönüşümü tanımlanabilirdir. Birebirdir ve görüntüsü çift tam sayıların kümesidir. Dolayısıyla $(\mathbb{Z}, +)$ sözde sonlu değildir. Özel olarak $\mathbb{Z}/n$ gruplarının hiçbir ultraçarpımı $\mathbb{Z}$ ile aynı cümleleri sağlamaz.

Karakteristiği 2'den farklı olan bir cisimde, sıfırdan farklı elemanlar üzerindeki $x \mapsto x^2$ dönüşümü birebir değildir, çünkü $1$ ile $-1$'in kareleri aynıdır. Dolayısıyla karakteristiği böyle olan sözde sonlu bir cisimde bu dönüşüm örten değildir. Demek ki $\mathbb{C}$ sözde sonlu değildir. Gerçek sayılar cismi de sözde sonlu değildir: $(0, 1)$ aralığı üzerindeki $x \mapsto x / 2$ dönüşümü birebirdir ve örten değildir.
:::

## Sözde sonlu cisimler

::: proposition prop:ulpr-field-extensions (Sözde sonlu bir cismin genişlemeleri)
$K$ sözde sonlu bir cisim olsun. O zaman $K$ mükemmeldir. Her $n \geq 1$ için $K$'nin $n$. dereceden bir genişlemesi vardır ve $n$. dereceden herhangi iki genişleme $K$ üzerinde izomorftur.
:::

::: proof
*Mükemmellik.* Karakteristiği 0 olan cisimler mükemmeldir. Bir $p$ asalı için “$p$ tane $1$ teriminin toplamı $0$ ise her eleman bir $p$. kuvvettir” cümlesini ele alın. Bu cümle her sonlu cisimde doğrudur (@thm:sepn-perfect-fields), dolayısıyla $K$ içinde doğrudur. $K$'nin karakteristiği $p$ ise aynı teorem gereğince $K$ mükemmeldir.

*Cümleler.* Bir $u = (u_0, \dots, u_{n - 1})$ sıralısı $f_u = x^n + u_{n - 1} x^{n - 1} + \dots + u_0$ monik polinomunu temsil eder. $1 \leq k < n$ için bir formül, katsayıları karşılaştırarak, bir $v$ sıralı $k$-lisi ve bir $w$ sıralı $(n - k)$-lisi için $f_u = f_v f_w$ olduğunu söyler. Dolayısıyla $f_u$'nun indirgenemez olduğunu söyleyen bir $\iota_n(u)$ formülü vardır. $K[x] / (f_u)$'nun bir elemanını, bir $t$ sıralısıyla, $t_0 + t_1 x + \dots + t_{n - 1} x^{n - 1}$ olarak yazın. Monik $f_u$ polinomuna bölme yalnızca katsayıların toplanmasını ve çarpılmasını kullanır. Dolayısıyla bir $\rho_n(u, w, t)$ formülü bu elemanın $K[x] / (f_u)$ içinde $f_w$'nin bir kökü olduğunu söyler. $\alpha_n$, $\exists u \, \iota_n(u)$ cümlesi olsun ve $\beta_n$ şu cümle olsun:
$$ \forall u \, \forall w \, \bigl( \iota_n(u) \wedge \iota_n(w) \to \exists t \, \rho_n(u, w, t) \bigr) . $$

*Sonlu cisimler.* $F$'nin $q$ elemanı olsun. $F$'yi içeren $q^n$ elemanlı bir cisim vardır (@thm:ffld-existence, @thm:ffld-subfields, @thm:ffld-uniqueness). Bu cismin $F$ üzerindeki derecesi $n$'dir ve çarpımsal grubunun bir üretecinin $F$ üzerindeki minimal polinomu $n$. derecedendir. Dolayısıyla $\alpha_n$, $F$ içinde doğrudur. $\beta_n$ için $f_u$ ve $f_w$, $n$. dereceden indirgenemez polinomlar olsun. $E = F[x] / (f_u)$ ve $F[x] / (f_w)$ cisimlerinin $q^n$ elemanı vardır. İkincisi $f_w$'nin bir kökünü içerir ve bu kök $x^{q^n} = x$ denklemini sağlar (@prop:ffld-roots-xq). Dolayısıyla $f_w$, $F[x]$ içinde $x^{q^n} - x$'i böler. $E[x]$ içinde $x^{q^n} - x$ polinomu doğrusal çarpanların bir çarpımıdır, dolayısıyla $f_w$'nin $E$ içinde bir kökü vardır. Bu $\beta_n$'dir.

*Sonuç.* $\alpha_n$ ve $\beta_n$ cümleleri $K$ içinde doğrudur. $\alpha_n$ gereğince $n$. dereceden indirgenemez bir $f_u$ vardır ve $K[x] / (f_u)$, $n$. dereceden bir genişlemedir. $E$ ve $E'$, $n$. dereceden genişlemeler olsun. $K$ mükemmel olduğundan ikisi de ayrılabilirdir, dolayısıyla $n$. dereceden indirgenemez $f_u$ ve $f_w$ polinomları için $K$ üzerinde $E \cong K[x] / (f_u)$ ve $E' \cong K[x] / (f_w)$ olur (@thm:sepn-primitive-element). $\beta_n$ gereğince $f_w$ polinomunun $E$ içinde bir kökü vardır. Bu, $K$ üzerinde bir $E' \to E$ homomorfizması verir. Homomorfizma birebirdir ve iki cismin de $K$ üzerindeki derecesi $n$'dir, dolayısıyla bir izomorfizmadır.
:::

Demek ki $\mathbb{K}$'nin her dereceden tam olarak bir genişlemesi vardır.

James Ax betimlemeyi tamamlayan üçüncü bir özellik buldu. Çok değişkenli bir polinomun, sonlu cisim büyükse ve polinom, daha büyük cisimler üzerinde bile, çarpanlara ayrılmıyorsa bu cisimde bir sıfırı vardır. Serge Lang ve André Weil'in sınırları bunu kesinleştirir [@langweil1954]. Aynı cümleleri sağlayan sonsuz bir cisimde geriye hiçbir sınır kalmaz.

::: theorem thm:ulpr-ax-pseudofinite (Ax) {lean="none: the theorem is stated without proof, and Mathlib does not have it"}
Bir $K$ cismi, ancak ve ancak şu üç özelliği varsa sözde sonludur.

1. $K$ mükemmeldir.
2. Her $n \geq 1$ için $K$'nin, $K$ üzerinde izomorfizma farkıyla, $n$. dereceden tam olarak bir genişlemesi vardır.
3. $f_1, \dots, f_m \in K[x_1, \dots, x_r]$ polinomları $\overline{K}[x_1, \dots, x_r]$'nin bir asal idealini üretiyorsa $K^r$ içinde ortak bir sıfırları vardır.
:::

Bunu ispatsız ifade ediyoruz. Teorem Ax'a aittir [@ax1968]. [@chatzidakis2009, Kısım 3 ve 4] onu Lang ve Weil'in sınırlarından ve alıntılanan başka sonuçlardan çıkarır. $m = 1$ ve $r = 2$ için üçüncü özellik, $K[x, y]$ içindeki bir polinomun, $\overline{K}[x, y]$ içinde indirgenemezse $K^2$ içinde bir sıfırı olduğunu söyler. $q$ elemanlı sonlu bir $F$ cisminin bu özelliği yoktur: $(x^q - x) y - 1$ polinomu $\overline{F}$ üzerinde indirgenemezdir ve $F^2$ içinde sıfırı yoktur. Bu, sınırlarla çelişmez, çünkü polinomun derecesi $q$'dan büyüktür.

::: check chk:ulpr-pseudofinite
1. $(\mathbb{N}, <)$ sözde sonlu mudur? Üzerinde hiçbir yapı bulunmayan sonsuz bir küme sözde sonlu mudur?
2. $(\mathbb{Q}, +)$ sözde sonlu mudur? $p$ asalları için $\mathbb{Z}/p$ gruplarına bakın.
3. $\mathbb{Q}$ sözde sonlu bir cisim midir?
:::
