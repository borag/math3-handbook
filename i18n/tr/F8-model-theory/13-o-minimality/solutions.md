---
title: "Çözümler"
source: content/F8-model-theory/13-o-minimality/solutions.md
source_hash: "d371c10f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:omin-opening
1. $x^4 - 5x^2 + 4 = (x^2 - 1)(x^2 - 4)$'tür. Bu, ancak ve ancak $1 \leq x^2 \leq 4$ ise $\leq 0$'dır. Küme $[-2, -1] \cup [1, 2]$'dir; yani $-2, -1, 1, 2$ noktalarının ve $(-2, -1)$ ile $(1, 2)$ aralıklarının birleşimidir.
2. İki yay arasındaki bölge dışındaki bütün parçalar. Bunlar $12$ parçadır.
3. Hayır. $\sin(1/x)$'in işareti, $k = 1, 2, 3, \dots$ olmak üzere $1/(k\pi)$ noktalarının her birinde değişir. Demek ki $0$ yakınında kümenin ve tümleyeninin parçaları sonsuz kez birbirini izler. Noktaların ve aralıkların sonlu bir birleşimi yalnızca sonlu sayıda yerde değişir.
:::

::: answer chk:omin-definition
1. $c \in M$ için $\{c\}$ kümesi $x = c$ ile tanımlanır. Aralıkların bir birleşimi değildir, çünkü bir aralık sonsuzdur.
2. $\{x : f(x) = 0\}$ kümesi tanımlanabilirdir, dolayısıyla noktaların ve aralıkların sonlu bir birleşimidir. Sıfırlardan oluşan bir aralığın içinde bulunmayan bir sıfır, sonlu sayıdaki noktalardan biridir.
3. Hayır. $\sqrt{2}$ elemanı bu cisimde pozitiftir. $a$, $b$ rasyonel olmak üzere bir $a + b \sqrt{2}$ karekökü olduğunu varsayalım. O zaman $a^2 + 2b^2 = 0$, dolayısıyla $a = b = 0$ olur; bu bir çelişkidir. Demek ki cisim gerçek kapalı değildir (@thm:rcfm-equivalents) ve @thm:omin-groups-fields gereğince o-minimal değildir.
:::

::: answer chk:omin-choice
1. Birinci koordinata izdüşüm $(-1, 1)$'dir. En küçük elemanı yoktur, dolayısıyla kural $0$ orta noktasını alır. $0$ üzerindeki lif $(-1, 1)$'dir ve orta nokta yine $0$'dır. Nokta $(0, 0)$'dır.
2. $D$'nin bir $a$ en küçük elemanı varsa hiçbir $(a, q)$ aralığı $D$ içinde olmayabilir. $a = 0$ ile $D = \{0\} \cup (1, 2)$ bir örnektir. O zaman $(a, q) \subseteq D$ olan bir $q > a$ yoktur ve $b$ tanımlı değildir.
3. Hayır. $X$ kümesi $xy = 1$ ve $x \geq 0$ ile verilir, çünkü $xy = 1$, $x = 0$'ı dışlar. İki koşul da kapalı küme tanımlar, dolayısıyla $X$ kapalıdır. Eğri $x = 0$ doğrusuna yaklaşır, ama ikinci koordinatı orada $\infty$'a gider.
:::

::: answer chk:omin-monotonicity
1. Kesim noktaları $-1$, $0$ ve $1$'dir. Fonksiyon $(-\infty, -1)$ üzerinde azalır, $(-1, 0)$ üzerinde artar, $(0, 1)$ üzerinde azalır ve $(1, \infty)$ üzerinde artar.
2. Başta: $y \neq x$ için birebirlik $f(y) = f(x)$'i dışlar, dolayısıyla yalnızca dört durum vardır. Durum 3'te, $f(d) \neq f(x)$ ve $f(\beta(x)) \neq f(x)$ için yeniden kullanılır.
3. @cor:omin-limits gereğince $s$ limiti $M_\infty$ içinde vardır. $s > 1$ ise $0$ yakınındaki bütün $x$'ler için $f(x) > 1$ olur; bu yanlıştır. $s < 0$ ise $0$ yakınında $f(x) < 0$ olur; bu da yanlıştır. Demek ki $0 \leq s \leq 1$ ve $s \in M$'dir.
:::

::: answer chk:omin-cells
1. $(0, 1)$ aralığı üzerindeki $(0, 1 - x)$ bandıdır; yani $0 < x < 1$ ve $0 < y < 1 - x$ olan bütün $(x, y)$'lerin kümesidir.
2. $5$ hücresi vardır. $a$ noktası $M^1$'in bir hücresi olmalıdır ve onun üzerinde $(a, b)$ bir hücre olmalıdır. Demek ki $(-\infty, a)$, $\{a\}$ ve $(a, \infty)$ üzerindeki sütunların $1$, $3$ ve $1$ hücresi vardır.
3. Lemma $\lvert Y_x \rvert$ için bir sınır verir, dolayısıyla yalnızca sonlu sayıda $E_k$ kümesi vardır. Bir sınır olmadan sonsuz sayıda $E_k$ kümesi boş olmayabilirdi ve sonsuz sayıda hücre elde ederdik.
:::

::: answer chk:omin-consequences
1. İki: açık disk ve $x^2 + y^2 > 1$ kümesi.
2. $y^4 - 2y^2 = (y^2 - 1)^2 - 1$'dir. Demek ki $Z_c$, $c < -1$ için boştur; $c = -1$ için $2$, $-1 < c < 0$ için $4$, $c = 0$ için $3$ ve $c > 0$ için $2$ noktası vardır. En büyük sayı $4$'tür ve $0, 2, 3, 4$ sayıları ortaya çıkar.
3. İspat, $z_1, \dots, z_{2K}$ değişkenleriyle bir cümle yazar. Bir cümlenin sabit sayıda değişkeni vardır, dolayısıyla aynı $K$ bütün $a$'lar için birden yeterli olmalıdır.
:::

::: answer chk:omin-dimension
1. $X$ kümesi $(0, 0)$ noktasından ve dört açık yarı doğrudan oluşur. Demek ki $\dim X = 1$ ve $E(X) = 1 - 4 = -3$'tür.
2. İki kümenin de boyutu $1$ ve Euler karakteristiği $0$'dır, dolayısıyla bu sayıların hiçbiri onu olanaksız kılmaz. Tanımlanabilir birebir örten bir dönüşüm vardır (@exr:omin-circle-bijection).
3. $X$ kümesi $X \setminus \{a\}$ ile $\{a\}$'nın ayrık birleşimidir ve $E(\{a\}) = 1$'dir. Demek ki @thm:omin-euler teoreminin 2. maddesi $E(X) = E(X \setminus \{a\}) + 1$ verir. Düzlem için $E = 1$'dir, dolayısıyla iki noktası çıkarılınca $-1$ olur.
:::

::: answer chk:omin-exponential
1. $\mathbb{R}_{\mathrm{an}}$ içinde tanımlanabilirdir. $u \in [-1, 1]$ için $\sin(100u)$, başka yerde $0$ olan fonksiyon kısıtlanmış analitik bir fonksiyondur ve $x = 100u$ koyarız. Sıralı $\mathbb{R}$ cisminde tanımlanabilir değildir. Olduğunu varsayalım. @prop:rcfm-growth ispatındaki gibi, grafiği sıfırdan farklı sonlu sayıda polinomun sıfır kümelerinin birleşiminin içindedir. Demek ki bir $P \neq 0$ polinomu sonsuz sayıda $x \in [0, 100]$ için $P(x, \sin x) = 0$ koşulunu sağlar. $x$'in bu fonksiyonu $\mathbb{R}$ üzerinde analitiktir, dolayısıyla her yerde $0$'dır. $y$, $P$'yi bölüyorsa ona böleriz: denklem $\sin x \neq 0$ olan yerlerde, süreklilik gereğince de her yerde hâlâ geçerlidir. O hâlde $y$, $P$'yi bölmesin. $x = k\pi$'de bütün $k$ tam sayıları için $P(k\pi, 0) = 0$ elde ederiz. O hâlde $P(x, 0)$ polinomu $0$'dır ve $y$, $P$'yi böler; bu bir çelişkidir.
2. Noktalar, $n \in \mathbb{Z}$ olmak üzere $(n, 2^n)$'dir. Yükseklik $\max(\lvert n \rvert, 2^{\lvert n \rvert}) = 2^{\lvert n \rvert}$'dir. Bu, ancak ve ancak $\lvert n \rvert \leq \log_2 T$ ise en çok $T$'dir. Demek ki bunlardan $2 \lfloor \log_2 T \rfloor + 1$ tane vardır; bu, büyük $T$ için her $T^{\varepsilon}$ kuvvetinden küçüktür.
3. $2$'dir. İki nokta parçalanır: dört alt küme, noktaların hiçbirini, birini ya da ikisini içeren aralıklarla kesilir. $k = 1$ ile @prop:omin-vc-dimension gereğince üç noktalı hiçbir küme parçalanmaz.
:::

::: answer chk:omin-computing
1. Burada $P = xy - 1$, $\ell = x$ ve $\rho = 1$'dir, $c_1$ çarpanı da $1$'dir. Demek ki $s = x$'tir ve tek kesim noktası $0$'dır. Bu, $\ell$ baş katsayısından gelir: $1/x$ kökü orada sonsuza gider. Sütunlarda sırasıyla $3$, $1$ ve $3$ hücre, toplam $7$ hücre vardır.
2. $p_1 = x(y - 1)$ için $c_1 = x$ ve $P = y - 1$'dir; $\ell = \rho = 1$'dir. $c_1$ olmadan hiç kesim noktası olmazdı. Ama $p_1$, $x = 0$ doğrusunun tamamında $0$'dır ve $y > 1$ bandında $x < 0$ ve $x > 0$ için farklı işaretleri vardır.
3. Algoritmayı $p_1, \dots, p_m$ için çalıştırır. Her hücrede her $p_i$'nin tek bir işareti vardır, dolayısıyla hücre iki kümenin her birinin ya içindedir ya da onunla kesişmez. Kümeler ancak ve ancak hiçbir hücre iki koşulu birden sağlamıyorsa ayrıktır.
:::

## Alıştırmalar

::: solution exr:omin-square
Birinci eksenin $0$ ve $1$ noktaları üzerinde karenin lifi $[0, 1]$'dir, $[0, 1]$ dışında ise boştur. Demek ki $0$ ve $1$ kesim noktası olmalıdır. $\{0\}$, $(0, 1)$ ve $\{1\}$ üzerindeki her sütunda $0$ ve $1$ sabitlerinin grafiklerini alın. Sütunlarda sırasıyla $1, 5, 5, 5, 1$ hücre, toplam $17$ hücre vardır. Daha azı mümkün değildir, çünkü bir lifteki $[0, 1]$ kümesi, iki ucunun ayrışımın noktaları olmasını gerektirir.

Karenin içinde, ortadaki üç sütunun her birinin üç hücresi, yani $9$ hücre vardır: $4$ nokta, uçları olmayan $4$ kenar ve açık kare. Demek ki $E([0, 1]^2) = 4 - 4 + 1 = 1$'dir.
:::

::: solution exr:omin-which
$(\mathbb{Q}, <)$ yapısı @ex:omin-examples gereğince o-minimaldir. $(\mathbb{Z}, <)$ yapısı değildir, çünkü sıralaması yoğun değildir ve tanım yoğun bir sıralama ister. $(\mathbb{R}, <, \mathbb{Q})$ yapısı değildir: tanımlanabilir $\mathbb{Q}$ kümesi sonsuzdur ve hiçbir aralık içermez; bu, @lem:omin-germs ile çelişir.
:::

::: solution exr:omin-segment
$S$ kümesi $(0, 0)$ noktasından ve $x \mapsto x$'in $(0, 1)$ üzerindeki grafiğinden oluşur. Demek ki $\dim S = 1$ ve $E(S) = 1 - 1 = 0$'dır. $S \cup \{(1, 1)\}$ kümesinin bir noktası daha vardır, dolayısıyla Euler karakteristiği $1$'dir. @thm:omin-euler teoreminin 4. maddesi gereğince tanımlanabilir birebir örten bir dönüşüm yoktur.
:::

::: solution exr:omin-two-cuts
$x \leq 0$ için $f(x) = 0$, $0 < x < 1$ için $f(x) = x$ ve $x \geq 1$ için $f(x) = 1$ olsun. Fonksiyon süreklidir. Grafiği bu üç durumla, $0$ ve $1$ parametreleri ve sıralamayla tanımlanır. $0$ ve $1$ kesim noktalarıyla sırasıyla sabit, kesin artan ve sabittir. İki kesim noktası da gereklidir, çünkü $0$'ın ya da $1$'in çevresindeki hiçbir aralıkta $f$ sabit ya da kesin monoton değildir.
:::

::: solution exr:omin-subgroup
1. $H$, bir $h \neq 0$ elemanı olan tanımlanabilir bir alt grup olsun. $n \in \mathbb{Z}$ olan bütün $nh$'leri içerir, dolayısıyla sonsuzdur ve @lem:omin-germs gereğince bir $(u, v)$ aralığı içerir. $u, v \in \mathbb{R}$ alabiliriz. $\varepsilon = v - u$ olsun. $\lvert z \rvert < \varepsilon$ ise $z$, $(u, v)$'nin iki elemanının farkıdır, dolayısıyla $z \in H$'dir. $r \in \mathbb{R}$ için $\lvert r / n \rvert < \varepsilon$ olan bir $n \geq 1$ tam sayısı vardır. Demek ki $r / n \in H$ ve $r = n \cdot (r / n) \in H$'dir.
2. $H = \{x \in \mathbb{R} : f(x) = f(1) x\}$ olsun. Tanımlanabilirdir, çünkü $f$ ve çarpma tanımlanabilirdir. Bir alt gruptur, çünkü iki taraf da $x$'e göre toplamsaldır. $1$'i içerir. 1 gereğince $\mathbb{R}$'dir.
:::

::: solution exr:omin-circle-bijection
$0 \leq t < \frac{1}{2}$ için $x = 1 - 4t$ ve $h(t) = (x, \sqrt{1 - x^2})$ olsun. $\frac{1}{2} \leq t < 1$ için $x = 4t - 3$ ve $h(t) = (x, -\sqrt{1 - x^2})$ olsun. Birinci durumda $x$, $(-1, 1]$'i bir kez dolaşır ve çemberin, $(1, 0)$'ı içeren ve $(-1, 0)$'ı içermeyen üst yarısını elde ederiz. İkinci durumda $x$, $[-1, 1)$'i bir kez dolaşır ve $(-1, 0)$'ı içeren ve $(1, 0)$'ı içermeyen alt yarıyı elde ederiz. Demek ki $h$, çember üzerine birebir örten bir dönüşümdür. Sıralı cisimde tanımlanabilirdir.

Süreklidir. $t = \frac{1}{2}$'de iki formülün de limiti $(-1, 0)$'dır. Ters dönüşüm $(1, 0)$'da sürekli değildir: $t \to 1$ için $h(t)$ noktası $(1, 0) = h(0)$'a yakınsar, ama $t$, $0$'a yakınsamaz. Başka hiçbir birebir örten dönüşüm de tersiyle birlikte sürekli değildir. $\frac{1}{2}$ noktası olmadan $[0, 1)$ kümesi bağlantılı değildir, bir noktası çıkarılmış çember ise bağlantılıdır.
:::

::: solution exr:omin-inverse
1. $f^{-1}$'in grafiği $\{(y, x) : (x, y) \in \Gamma(f)\}$'dir, dolayısıyla tanımlanabilirdir. $f(x) < f(x')$ olsun. O zaman $x < x'$'dür, çünkü $x \geq x'$, $f(x) \geq f(x')$ verirdi. Demek ki $f^{-1}$ kesin artandır.
2. $Y = f((a, b))$ olsun. $Y$ bir aralıksa $f$, iki aralık arasında, sırayı iki yönde de koruyan birebir örten bir dönüşümdür. $(a, b)$ içindeki aralıkları $Y$ içindeki aralıkların üzerine götürür. Demek ki $f$ süreklidir.

Şimdi $f$ sürekli olsun. @prop:omin-supremum ve @lem:omin-connected gereğince $Y$ kümesi tanımlanabilir anlamda bağlantılıdır. $u, v \in Y$ ve $d \notin Y$ olmak üzere $u < d < v$ olsaydı $\{y \in Y : y < d\}$ ve $\{y \in Y : y > d\}$, $Y$'yi boş olmayan iki açık tanımlanabilir kümeye ayırırdı. Demek ki $Y$, iki noktasının arasındaki bütün noktaları içerir. En büyük elemanı yoktur, çünkü $x \in (a, b)$ için bir $x' \in (x, b)$ vardır ve $f(x') > f(x)$'tir. Aynı şekilde en küçük elemanı da yoktur. $u$, $Y$'nin en büyük alt sınırı ya da $-\infty$, $v$ de $Y$'nin en küçük üst sınırı ya da $\infty$ olsun. O zaman $Y = (u, v)$'dir.
:::

::: solution exr:omin-isolated
$A_0$, $A$'nın yalıtılmış noktalarının kümesi olsun. Tanımlanabilirdir: $a \in A_0$, $a \in A$ olması ve $y \neq a$ olan hiçbir $y \in A$'nın $u < y < v$ koşulunu sağlamadığı $u < a < v$ bulunması demektir. $A_0$'ın sonsuz olduğunu varsayalım. @lem:omin-germs gereğince bir $J$ aralığı içerir. $a \in J$ olsun ve $K$, $K \cap A = \{a\}$ olan bir aralık olsun. O zaman $K \cap J$, $a$'nın çevresinde bir aralıktır. Sıralama yoğun olduğundan sonsuzdur ve $K \cap A$'nın içindedir. Bu bir çelişkidir.
:::

::: solution exr:omin-closure
Bir $x \in M^n$ noktası, ancak ve ancak $x$'in çevresindeki her kutu $X$ ile kesişiyorsa $X$'in kapanışındadır. Uçları $M$ içinde olan kutuları kullanabiliriz, çünkü $x$'in çevresindeki her kutu, $x$'in çevresinde böyle bir kutu içerir. Demek ki kapanış şu koşulla tanımlanır: her $i$ için $a_i < x_i < b_i$ olan bütün $a_1, b_1, \dots, a_n, b_n$ için, her $i$ için $a_i < y_i < b_i$ olan bir $y \in X$ vardır. Bu bir formüldür.

Bir hücrenin kapanışı genel olarak bir hücre değildir. $\mathbb{R}$ içindeki $(0, 1)$ hücresinin kapanışı $[0, 1]$'dir ve $\mathbb{R}$ içindeki hücreler noktalar ve aralıklardır.
:::

::: solution exr:omin-boundary
1. $F$ sınırı, @exr:omin-closure alıştırmasındaki gibi bir formülle tanımlanabilirdir. $\dim F = 2$ olduğunu varsayalım. @thm:omin-dimension gereğince $F$ kümesi bir $B$ kutusu içerir. $B$, $B \cap X$ ile $B \setminus X$'in birleşimidir, dolayısıyla @lem:omin-boxes gereğince bunlardan en az biri bir $B_1$ kutusu içerir. $x \in B_1$ olsun. $x$'in çevresindeki $B_1$ kutusu $M^2 \setminus X$ ile kesişmez ya da $X$ ile kesişmez. Demek ki $x \notin F$'dir; bu bir çelişkidir.
2. $\mathbb{R}^2 \setminus \{(0, 0)\}$ kümesi açıktır. Sınırı $\{(0, 0)\}$'dır ve bu kümenin boyutu $0$'dır.
:::

::: solution exr:omin-two-lines
Düşey olmayan bir doğrunun denklemi $y = ax + b$, düşey bir doğrunun denklemi $x = c$'dir.

*Düşey olmayan ve kesişen iki doğru.* O zaman sabit bir çarpan farkıyla $P = (y - ax - b)(y - a'x - b')$'dür ve $\rho$ yalnızca ortak noktanın birinci koordinatında $0$'dır. Sütunlarda sırasıyla $5$, $3$ ve $5$ hücre, toplam $13$ hücre vardır.

*Düşey olmayan paralel iki doğru.* Burada $\rho$ bir $\neq 0$ sabitidir. Kesim noktası yoktur ve tek sütunun $5$ hücresi vardır.

*Bir düşey doğru.* Düşey doğru, $s$'nin $c_1 = x - c$ çarpanını verir ve $P$'nin hiçbir çarpanını vermez. Kesim noktası $c$'dir ve sütunların $3$, $3$ ve $3$ hücresi, toplam $9$ hücre vardır.

*İki düşey doğru.* O zaman $P = 1$'dir ve iki kesim noktası vardır. $5$ sütunun her birinin bir hücresi vardır; toplam $5$.
:::

::: solution exr:omin-rational-plane
Düzlemi $x = 0$, $y = 0$ ve $y = x$ doğrularıyla ayırın. $x < 0$ için şu beş parçayı elde ederiz: $y < x$, $y = x$, $x < y < 0$, $y = 0$ ve $y > 0$. $x = 0$ için $y < 0$, $y = 0$ ve $y > 0$ elde ederiz. $x > 0$ için $y < 0$, $y = 0$, $0 < y < x$, $y = x$ ve $y > x$ elde ederiz. Bunlar $5 + 3 + 5 = 13$ parçadır. Her biri $0$ parametresiyle tanımlanabilirdir, dolayısıyla $2^{13} = 8192$ birleşimlerinin her biri de tanımlanabilirdir. Farklı parça seçimleri farklı birleşimler verir, çünkü parçalar ayrıktır ve boş değildir.

$(x, y)$ ve $(x', y')$ aynı parçada olsun. O zaman $0, x, y$ sayılarının sırası, aynı eşitliklerle, $0, x', y'$'nün sırasıyla aynıdır. Demek ki $0 \mapsto 0$, $x \mapsto x'$, $y \mapsto y'$ dönüşümü sırayı korur. Onu artan, birebir örten bir $\mathbb{Q} \to \mathbb{Q}$ dönüşümüne genişletin: komşu iki nokta arasında katsayıları rasyonel olan doğrusal bir dönüşüm, en küçük noktanın solunda ve en büyük noktanın sağında bir öteleme. Bu, $(\mathbb{Q}, <)$'nun, $0$'ı sabit bırakan ve $(x, y)$'yi $(x', y')$'ye gönderen bir otomorfizmasıdır. @thm:dfn-automorphism gereğince $0$ parametresiyle tanımlanabilir bir küme iki noktanın ya ikisini de içerir ya da hiçbirini içermez. Demek ki parçaların bir birleşimidir.
:::

::: solution exr:omin-sine-integers
$\pi$ sayısı sinüsün en küçük pozitif sıfırıdır. Demek ki $\{\pi\}$, “$x > 0$, $\sin x = 0$ ve $0 < y < x$ olan bütün $y$'ler için $\sin y \neq 0$” ile tanımlanır. Sinüsün sıfırları, $n \in \mathbb{Z}$ olan $n \pi$ sayılarıdır. O hâlde $\mathbb{Z} = \{x : \sin(\pi x) = 0\}$ tanımlanabilirdir. Bir $x$ gerçek sayısı, ancak ve ancak $n \neq 0$ ve $nx = m$ olan $m, n \in \mathbb{Z}$ varsa rasyoneldir. Demek ki $\mathbb{Q}$ tanımlanabilirdir.
:::

::: solution exr:omin-same-numbers
*Aralıklar.* $M$'nin her aralığı ile $(0, 1)$ arasında tanımlanabilir birebir örten bir dönüşüm vardır. $a, b \in M$ için $x \mapsto \frac{x - a}{b - a}$ dönüşümü $(a, b)$'yi $(0, 1)$ üzerine götürür. $x \mapsto \frac{x - a}{1 + x - a}$ dönüşümü $(a, \infty)$'u $(0, 1)$ üzerine götürür; tersi $u \mapsto a + \frac{u}{1 - u}$'dur. $x \mapsto -x$ dönüşümü $(-\infty, b)$'yi bu duruma indirger. $x \mapsto \frac{x}{1 + \lvert x \rvert}$ dönüşümü $M$'yi $(-1, 1)$ üzerine götürür.

*Normal biçim.* $X$'i hücrelere ayırın. $\dim X = 1$ olduğundan $p$ nokta ve boyutu $1$ olan $q \geq 1$ hücre vardır ve $E(X) = p - q$'dur. @lem:omin-open-cell gereğince boyutu $1$ olan bir $C$ hücresini $p_C$, birebir örten biçimde bir aralığa götürür. Demek ki $X$, $p$ noktanın ve her biriyle $(0, 1)$ arasında tanımlanabilir birebir örten bir dönüşüm bulunan $q$ tanımlanabilir kümenin ayrık birleşimidir. $p'$ ve $q'$, $Y$ için böyle sayılar olsun.

*Aynı sayılar.* $(0, 1)$ aralığı $(0, \frac{1}{2})$, $\{\frac{1}{2}\}$ ve $(\frac{1}{2}, 1)$'in ayrık birleşimidir. Demek ki $X$'te boyutu $1$ olan bir kümenin yerine böyle iki küme ve bir nokta koyabiliriz. Bu, $p$'yi ve $q$'yu $1$ artırır. Bunu $X$'te ya da $Y$'de $q = q'$ olana kadar yaparız. $p - q = E(X) = E(Y) = p' - q'$ olduğundan artık $p = p'$'dür de.

*Birebir örten dönüşüm.* $X$'in $p$ noktasını herhangi bir sırayla $Y$'nin $p$ noktasına, $X$'in öteki $q$ parçasının her birini de $(0, 1)$ üzerinden $Y$'nin bir parçasının üzerine götürün. Dönüşümün tamamının grafiği tanımlanabilir kümelerin sonlu bir birleşimidir. Demek ki dönüşüm tanımlanabilir, birebir örten bir dönüşümdür.
:::

::: solution exr:omin-real-power
1. Logaritma, $\exp$'nin ters fonksiyonu olarak $\mathbb{R}_{\mathrm{exp}}$ içinde tanımlanabilirdir. Demek ki $g(x) = \exp(\sqrt{2} \, \log x)$ tanımlanabilirdir. $+$, $\cdot$, $<$ ve $g$'li yapıda tanımlanabilir her küme $\mathbb{R}_{\mathrm{exp}}$ içinde tanımlanabilirdir. @thm:omin-wilkie gereğince yapı o-minimaldir.
2. $g$'nin sıralı cisimde tanımlanabilir olduğunu varsayalım. @prop:rcfm-growth ispatı gereğince grafiğinin her noktası, sıfırdan farklı sonlu sayıda polinomdan birinin sıfırıdır. Bunların $P = \sum_{i, j} a_{ij} x^i y^j$ çarpımı $0$ değildir ve bütün $x > 0$ için $P(x, g(x)) = 0$'dır. Demek ki bütün $x > 0$ için $\sum_{i, j} a_{ij} x^{i + j \sqrt{2}} = 0$'dır. Farklı $(i, j)$ ikilileri için $i + j \sqrt{2}$ üsleri farklıdır, çünkü $\sqrt{2}$ irrasyoneldir. $e = i_0 + j_0 \sqrt{2}$, $a_{i_0 j_0} \neq 0$ olan en büyük üs olsun. $x^e$'ye bölün ve $x \to \infty$ alın. Öteki bütün terimler $0$'a gider ve $a_{i_0 j_0} = 0$ elde ederiz; bu bir çelişkidir.
3. Yapı, sıralı $\mathbb{R}$ cisminin o-minimal bir zenginleştirmesidir. Demek ki teorem gereğince tanımlanabilir fonksiyonlarının her biri büyük $x$ için bir kuvvetle sınırlıdır ya da $\exp$ onun içinde tanımlanabilirdir. $g$ fonksiyonu bunu belirlemez, çünkü $x \geq 1$ için $g(x) \leq x^2$'dir. Böyle bir fonksiyon iki durumda da tanımlanabilir olabilir. $g$'den tanımlanabilen bütün fonksiyonlar hakkında bir ifade gerekirdi.
:::

::: solution exr:omin-circle-group
1. $x, y \in G$ için $x \oplus y$ elemanı, $G$'nin $x + y$'den farkı tam sayı olan tek elemanıdır. Demek ki $(x \oplus y) \oplus z$ ve $x \oplus (y \oplus z)$'nin ikisinin de $x + y + z$'den farkı tam sayıdır ve bunlar eşittir. Birim eleman $0$'dır. $x \neq 0$'ın tersi $1 - x$'tir. Tanımın iki durumu $+$, $<$ ve $1$ parametresiyle yazılan formüllerdir.
2. Küçük $t > 0$ için $(\frac{1}{2} - t) \oplus \frac{1}{2} = 1 - t$'dir. Bu, $t \to 0$ için $\frac{1}{2} \oplus \frac{1}{2} = 0$'a yakınsamaz.
3. $*$'ın $G$ üzerinde sürekli bir grup işlemi olduğunu varsayalım. $c \in G$ için $x \mapsto c * x$ dönüşümü süreklidir ve tersi olan $x \mapsto c^{-1} * x$ de süreklidir. $0^{-1}$, $0$ elemanının $*$ için tersi olmak üzere $c = \frac{1}{2} * 0^{-1}$ seçin. O zaman dönüşüm $0$'ı $\frac{1}{2}$'ye götürür. Demek ki $G \setminus \{0\} = (0, 1)$'den $G \setminus \{\frac{1}{2}\}$ üzerine bir homeomorfizmadır. Birinci küme bağlantılıdır, ikincisi değildir; bu bir çelişkidir.
4. $h(t) = (\cos 2\pi t, \sin 2\pi t)$ olsun. Bu, $[0, 1)$'den çembere birebir örten bir dönüşümdür. $h$'nin periyodu $1$ olduğundan $h(x \oplus y)$ noktası $2\pi x + 2\pi y$ açısının noktasıdır. Toplam formülleri gereğince çember üzerindeki işlem $(u, v)$ ve $(u', v')$'yü $(uu' - vv', uv' + vu')$'ye götürür. Bu süreklidir.
:::

::: solution exr:omin-patterns
*Madde 1.* @cor:omin-uniform gereğince öyle bir $k$ vardır ki her $Z_x$, noktalardan ve aralıklardan oluşan en çok $k$ kümenin birleşimidir. Bir nokta ya da bir aralık $p_i < p_j$ ile birlikte aralarındaki bütün $p_l$'leri de içerir. Demek ki $F$ ile kesişimi bir bloktur ya da boş kümedir.

*Madde 2.* $F' \subseteq F$ olsun. Onun maksimal blokları, birleşimi $F'$ olan en az sayıda bloktur, çünkü $F'$ içindeki bir blok maksimal bir bloğun içindedir. $n + 1$ boşluk vardır: $p_1$'den önce, komşular arasında ve $p_n$'den sonra. Her maksimal blok bir boşlukta başlar ve başka bir boşlukta biter. İki maksimal blok arasında $F \setminus F'$'nün bir elemanı vardır, dolayısıyla $j$ blok $2j$ farklı boşluk kullanır. Öbür yönde, $2j$ boşluk verilsin. Birinci ile ikinci boşluk arasındaki, üçüncü ile dördüncü arasındaki ve böylece devam eden elemanları alın. Bu, $j$ maksimal bloğu olan bir küme verir. Demek ki $\binom{n+1}{2j}$ küme vardır.

*Madde 3.* Her örüntünün en çok $k$ maksimal bloğu vardır. Demek ki örüntülerin sayısı en çok şudur:
$$ \sum_{j=0}^{k} \binom{n+1}{2j} \leq \sum_{j=0}^{k} \frac{(n+1)^{2j}}{(2j)!} \leq (n+1)^{2k} \sum_{j=0}^{k} \frac{1}{(2j)!} \leq 2 (n+1)^{2k} . $$
Son adım $(2j)! \geq 2^j$'yi kullanır, dolayısıyla toplam en çok $1 + \frac{1}{2} + \frac{1}{4} + \dots = 2$'dir.

*Madde 4.* $\varepsilon_1, \dots, \varepsilon_n \in \{0, 1\}$ ve $a = \pi (1 + \sum_i \varepsilon_i 10^i)$ olsun. $x = 10^{-j}$ için şunu elde ederiz:
$$ \frac{ax}{\pi} = \sum_{i > j} \varepsilon_i 10^{i - j} + \varepsilon_j + r , \qquad r = 10^{-j} + \sum_{i < j} \varepsilon_i 10^{i - j} . $$
Birinci toplam çift bir tam sayıdır. $r$ sayısı $0 < r \leq 10^{-1} + \dots + 10^{-j} < 1$ koşulunu sağlar. Demek ki $\sin(ax) = \sin(\pi (\varepsilon_j + r))$, $\varepsilon_j = 0$ için pozitif, $\varepsilon_j = 1$ için negatiftir. O hâlde $S_a$, $10^{-j}$'yi ancak ve ancak $\varepsilon_j = 0$ ise içerir. $\varepsilon_i$'lerin $2^n$ seçiminin hepsi farklı örüntüler verir.

*Madde 5.* Her $k$ için, büyük $n$'lerde $2^n > 2 (n+1)^{2k}$'dir. Demek ki 3 ve 4 gereğince $\mathbb{R}$ üzerinde $S_a$ kümelerinin ailesinin tanımlanabilir olduğu hiçbir yapı o-minimal değildir. Sinüsle birlikte $\mathbb{R}$ cismi bir örnektir.
:::

::: solution exr:omin-two-circles
Test dosyasındaki `circle(a)` fonksiyonu $(x - a)^2 + y^2 - 1$ polinomunu verir. `TestTwoCircles` testinde sütunlar için şu sayılar vardır:

```go file=examples/F8/cad/omin_cad_test.go region=circles
for d, want := range map[int64][]int{
    1: {1, 3, 5, 7, 9, 5, 9, 7, 5, 3, 1},
    2: {1, 3, 5, 3, 5, 3, 1},
    3: {1, 3, 5, 3, 1, 1, 1, 3, 5, 3, 1},
} {
    got := Counts(Decompose([]Poly2{circle(0), circle(d)}))
    if !slices.Equal(got, want) {
        t.Errorf("d = %d: %v, want %v", d, got, want)
    }
}
```

Test başarılıdır. Toplamlar $d = 1$ için $55$, $d = 2$ için $21$ ve $d = 3$ için $27$ hücredir.

Elle: $P = (y^2 + x^2 - 1)(y^2 + (x - d)^2 - 1)$ için $y$'ye göre köklerin kareleri $1 - x^2$ ve $1 - (x - d)^2$'dir. İki kök, bunlardan biri $0$ ise, yani $\pm 1$ ve $d \pm 1$'de, ya da ikisi eşitse, yani $\frac{d}{2}$'de buluşur. Bunlar kesim noktalarıdır.

*$0 < d < 2$ olsun.* Kesim noktaları $-1 < d - 1 < \frac{d}{2} < 1 < d + 1$'dir. $\frac{d}{2}$'de çemberler iki noktada kesişir. Sütunlarda sırasıyla $1, 3, 5, 7, 9, 5, 9, 7, 5, 3, 1$ hücre, $d = 1$ için olduğu gibi toplam $55$ hücre vardır.

*$d = 2$ olsun.* $d - 1$, $\frac{d}{2}$ ve $1$ sayıları eşittir ve çemberler $(1, 0)$'da birbirine değer. Sütunlarda sırasıyla $1, 3, 5, 3, 5, 3, 1$ hücre, toplam $21$ hücre vardır.

*$d > 2$ olsun.* Kesim noktaları $-1 < 1 < \frac{d}{2} < d - 1 < d + 1$'dir. $\frac{d}{2}$'de buluşan kökler gerçek değildir, dolayısıyla orada hiçbir gerçek kök değişmez. Sütunlarda sırasıyla $1, 3, 5, 3, 1, 1, 1, 3, 5, 3, 1$ hücre, toplam $27$ hücre vardır. $\frac{d}{2}$ kesim noktası olmadan $25$ hücreli bir ayrışım vardır.
:::
