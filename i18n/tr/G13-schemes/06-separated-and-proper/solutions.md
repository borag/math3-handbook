---
title: "Çözümler"
source: content/G13-schemes/06-separated-and-proper/solutions.md
source_hash: "a718f306"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vlc-opening
1. Birincinin limiti $1$'dir. İkincisi $1 + 1/t$'dir ve $k[t]_{(t)}$'de değildir, dolayısıyla limiti yoktur. Üçüncüsü $1/(1 + t)$'dir ve limiti $1$'dir.
2. Düzlemde birinci hareketin limiti $(0, 0)$'dır ve bu nokta $X$'te değildir. Demek ki $X$'te limit yoktur. İkincinin limiti $(0, 1)$'dir ve bu $X$'tedir.
3. Bu, projektif doğrudur. $t$ hareketinin birinci parçada limiti $0$'dır. İkinci parçada $u = 1/t$'dir ve orada limiti yoktur. İki orijinli doğru için hareketin koordinatı iki parçada da $t$'dir.
4. $2$ ve $3$ dışında bütün $p$'ler için. $5$ modülünde $7/12 = 2/2 = 1$'dir.
:::

::: answer chk:vlc-separated
1. $\operatorname{Spec} A \to \operatorname{Spec} R$ için köşegen $A \otimes_R A \to A$, $a \otimes a' \mapsto aa'$ ile verilir. Bu örtendir, dolayısıyla köşegen bir kapalı daldırmadır.
2. Kapanış, orijinlerin bütün $(o_i, o_j)$ ikililerini içerir. Bunların sayısı $9$'dur ve $3$'ü köşegenin üzerindedir. Demek ki $6$ nokta eksiktir.
3. Evet. Köşegenin görüntüsü kapalıdır ve @prop:vlc-diagonal gereğince bu yeter.
4. Birim dönüşümün köşegeni bir $S \to S \times_S S$ izomorfizmasıdır. Demek ki birim dönüşüm ayrılmıştır. İkinci morfizma, @ex:vlc-two-gluings gereğince, ayrılmış değildir.
:::

::: answer chk:vlc-consequences
1. $n \ge 1$ için evet. Tümevarımla bu, $U_1 \cap \dots \cap U_{n - 1}$ ve $U_n$ afin açık kümelerinin kesişimidir ve @prop:vlc-affine-intersection uygulanır.
2. Grafiğin ideali $(y - x^2)$'dir. Doğrunun $E$ alt şemasının ideali $(x^2 - x)$'tir. $0$ ve $1$ noktalarından oluşur.
3. $\operatorname{Spec}\mathbb{Z}$ şeması, jenerik noktasındaki kalan sınıfı cismi $\mathbb{Q}$ olan bir tamlık şemasıdır. Demek ki bu, @prop:vlc-agree önermesinin 2. maddesidir.
4. $E$'nin kapalı olduğunu kullanır. Ayrılmış olmayan bir şemada iki morfizmanın uyuştuğu küme, @ex:vlc-agree-fails içindeki gibi, yoğun ve $T$'den farklı olabilir.
:::

::: answer chk:vlc-specialization
1. Bütün $\mathfrak{p}$'ler için $(\mathfrak{p}, \mathfrak{p})$ ikilileri ve bütün $p$ asal sayıları için $((0), (p))$ ikilileri.
2. Görüntü $\{(0), (3)\}$'tür. $(5)$ noktası $(0)$'ın bir özelleşmesidir ve görüntüde değildir. Demek ki görüntü kararlı değildir ve kapalı değildir.
3. Görüntü $\{(0)\}$'dır ve kapanışı $\operatorname{Spec}\mathbb{Z}$'dir. Teoremin söylediği gibi, her nokta $(0)$'ın bir özelleşmesidir.
4. $R$ halkası $k[t]_{(t)}$'yi içerir ve ona baskındır. $k(t)$'nin sıfırdan farklı her elemanı bir tersinir eleman çarpı $t$'nin bir kuvveti olduğundan, $R$ başka bir eleman içerseydi bir $m \ge 1$ için $t^{-m}$'yi içerirdi. Ama $t$, $R$'nin maksimal idealindedir. Demek ki $R = k[t]_{(t)}$'dir.
:::

::: answer chk:vlc-valuative-separated
1. $X = \operatorname{Spec} B$ olsun. Bir kaldırma bir $B \to R$ homomorfizmasıdır ve $R \to K$ ile bileşkesi verilmiştir. $R \to K$ dönüşümü birebirdir, dolayısıyla en çok bir kaldırma vardır.
2. $z$'deki yerel halka, kesirler cismi doğru olan bir yerel tamlık bölgesidir, ama bir değerleme halkası olmak zorunda değildir. Varsayım yalnızca değerleme halkalarından söz eder. Demek ki ona baskın olan daha büyük bir halkaya ihtiyacımız vardır.
3. $U \to S$ için iki kaldırması olan bir diyagram, $X \to S$ için iki kaldırması olan bir diyagram verir. Bunlar farklıdır, çünkü $U \to X$ bir açık daldırmadır, dolayısıyla bir monomorfizmadır.
4. $\operatorname{Spec} A \times_k \operatorname{Spec} A$ çarpımında $X$'in köşegeni $(n, n)$ noktalarından oluşur. Kapanışı, yeni gelen yalnız bir $(\infty, \infty)$ noktasıyla birlikte, köşegenin tamamıdır.
:::

::: answer chk:vlc-proper
1. Birincisi sonludur, dolayısıyla hastır. İkincinin görüntüsü $D(2)$'dir ve bu kapalı değildir. Demek ki has değildir.
2. İki orijinli $X$ doğrusu $\mathbb{A}^1_k$'nin iki kopyasının birleşimidir, dolayısıyla $\mathbb{A}^1_k$ üzerinde sonlu tiplidir. $T$'ye bir taban değişiminden sonra $T$'nin $T_1$ ve $T_2$ kopyalarının birleşimidir. Bir $Z$ kapalı kümesinin $Z \cap T_i$ parçaları kapalıdır ve görüntüsü $T$'nin iki kapalı kümesinin birleşimidir. Morfizma ayrılmış değildir.
3. $X = \operatorname{Spec} A$ ise @exr:vlc-proper-affine gereğince $A$, $k$ üzerinde sonludur. Demek ki $X$ sonlu ve ayrıktır. Bağlantılıdır, dolayısıyla yalnız bir noktadır.
4. Sonlu afin örtü için, $X$'in kuazi kompakt olduğunu kullanırız. Birinci parça yalnızca $X$'in evrensel kapalı olduğunu kullanır.
:::

::: answer chk:vlc-valuative-proper
1. $a = \mathrm{id}$ ve $b = \mathrm{id}$ alın. Bir kaldırma, $R \to K$ ile bileşkesi $K$'nin birim dönüşümü olan bir $K \to R$ homomorfizması olurdu. O zaman $R = K$ olurdu, oysa durum bu değildir.
2. Farklı $a_n \in k$ elemanları seçin ve $\mathbb{A}^1_k$'nin $n$ numaralı kopyasında $a_n$ noktasını alın. Bu noktaların kümesi kapalıdır. Görüntüsü sonsuz bir kapalı noktalar kümesidir ve kapalı değildir.
3. Değerler $-1$, $0$ ve $-2$'dir. Demek ki $9$ ile çarparız ve limiti $(0 : 0 : 1)$ olan $(3 : 18 : 5)$'i elde ederiz.
4. $O = R$ iddiasında. Bir $R$ yerel tamlık bölgesi için bir $e \in O \setminus R$ elemanının tersi $\mathfrak{m}_R$'de olmak zorunda değildir.
:::

::: answer chk:vlc-curves
1. $(t^2 : t^3 : t) = (t : t^2 : 1)$'dir. $t = 0$'da bu $(0 : 0 : 1)$'i verir. $s = 1/t$ ile bu $(s : 1 : s^2)$'dir, dolayısıyla $\infty$, $(0 : 1 : 0)$'a gider.
2. Fonksiyon cisminin bir $f$ elemanı, boş olmayan bir $U$ açık kümesi üzerinde bir kesittir, dolayısıyla bir $U \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$ morfizmasıdır. @thm:vlc-extend gereğince genişler. Değeri $\infty$ olan sabit morfizma bir fonksiyondan gelmez. Başka her morfizma için $\mathbb{A}^1_k$'nin ters görüntüsü boş değildir, dolayısıyla morfizma bir fonksiyondan gelir.
3. Burada $h$, $\operatorname{Spec} k[t]_{(t)}$'nin birim dönüşümüdür. $0$'ın, $g(0) \ne 0$ olan bir $V \supseteq D(g)$ komşuluğu üzerinde bir $V \to X$ morfizması, $q(0) \ne 0$ olan her $q$ polinomunu $k[t]_g$'de tersinir yapardı. Orada yalnızca $g$'nin asal çarpanları tersinir olur ve sonsuz sayıda indirgenemez polinom vardır. $k[t]_{(t)}$ halkası $k$ üzerinde sonlu tipli değildir.
4. Hayır. $X(\mathbb{Z})$ kümesi boştur, $X(\mathbb{Q})$'nun ise yalnız bir noktası, $1/2$ vardır. Şema $\operatorname{Spec}\mathbb{Z}[1/2]$'dir ve $\mathbb{Z}$ üzerinde has değildir.
:::

::: answer chk:vlc-computing
1. $t = 0$'da en küçük üs $1$, limit ise $(1 : 3 : 0)$'dır. $t = \infty$'da en büyük üs önemlidir. Bu $4$'tür ve limit $(0 : 0 : 1)$'dir.
2. $2$'deki değerler $-1$, $0$ ve $-2$'dir, dolayısıyla indirgeme $(0 : 0 : 1)$'dir. $3$'teki değerler $0$, $-1$ ve $0$'dır, dolayısıyla indirgeme $(0 : 1 : 0)$'dır. Ortak vektör, aynı indirgemelerle, $(6 : 4 : 3)$'tür.
3. $M(t)$, elemanları $t$ ve $1$ olan köşegen matris ve $f = (1, t)$ olsun. $f$'nin limiti $(1 : 0)$'dır ve $M(0)$, $(1, 0)$'ı sıfır vektörüne gönderir. Bu bir nokta değildir. $M(t)f = (t, t)$'nin limiti $(1 : 1)$'dir.
4. $\lambda(2, 1 + \sqrt{-5})$, $\lambda \in K^\times$ ile unimodüler olsun. O zaman $I = (2, 1 + \sqrt{-5})$ ideali için $\lambda I = A$'dır, dolayısıyla $I = \lambda^{-1}A$ esastır. Bir üretecin normu $4$'ü ve $6$'yı bölerdi, dolayısıyla normu $1$ ya da $2$ olurdu. $a^2 + 5b^2 = 2$ denkleminin çözümü yoktur. $1$ normu $I = A$ verirdi. Ama $A/I = \mathbb{F}_2$'dir, dolayısıyla $I \ne A$'dır.
:::

## Alıştırmalar

::: solution exr:vlc-limits
$t = 0$'da birinci noktanın limiti $(0 : 0 : 1)$'dir. İkincisi, $t^2$ ile çarptıktan sonra, $(t : 1 : t^2)$'dir, dolayısıyla limiti $(0 : 1 : 0)$'dır. $t = \infty$'da birincisi, limiti $(1 : 0 : 0)$ olan $(1 : 1/t : 1/t^2)$'dir, ikincinin limiti ise $(0 : 0 : 1)$'dir.
:::

::: solution exr:vlc-reduction
Bileşenler ortak çarpanı olmayan tam sayılardır. Demek ki onları indirgeriz: $2$ modülünde $(0 : 0 : 1)$, $3$ modülünde $(0 : 1 : 0)$ ve $5$ modülünde $(1 : 0 : 0)$. İkinci soru için her bileşenin kongrüanslarını çözün. $(3, 1, 4)$ vektörü $2$ modülünde $(1, 1, 0)$ ve $3$ modülünde $(0, 1, 1)$'dir.
:::

::: solution exr:vlc-diagonal-line
1. Köşegen, $x, y \mapsto x$ olan $k[x, y] \to k[x]$ ile verilir. Çekirdek $(x - y)$'dir: $x - y$ modülünde her polinom $x$ cinsinden bir polinomdur.
2. @prop:fpr-points gereğince bu noktalar $\operatorname{Spec}(\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}) = \operatorname{Spec}(\mathbb{C} \times \mathbb{C})$'nin noktalarıdır. İki tane vardır: $(x^2 + 1, y - x)$ ve $(x^2 + 1, y + x)$. Yalnızca birincisi $x - y$'yi içerir. Demek ki $(P, P)$ ikilisi üzerindeki bir nokta köşegenin üzerinde olmak zorunda değildir.
:::

::: solution exr:vlc-closed-immersion
Bir $f$ kapalı daldırması afindir, dolayısıyla @prop:vlc-examples ve @prop:vlc-separated-rules gereğince ayrılmıştır. Afin parçalar üzerinde $\operatorname{Spec} A/I \to \operatorname{Spec} A$'dır, dolayısıyla sonlu tiplidir. Kapalı bir küme üzerine bir homeomorfizma olduğundan kapalıdır. Her taban değişimi bir kapalı daldırmadır (@prop:fpr-immersions), dolayısıyla o da kapalıdır.

Bir $U \to X$ açık daldırması, ancak ve ancak $U$, $X$'te kapalı ise hastır. Has ise görüntüsü kapalıdır. $U$ hem açık hem kapalı ise $U \to X$ aynı zamanda bir kapalı daldırmadır.
:::

::: solution exr:vlc-composition
$X$'in $Z$ üzerindeki köşegeni şu bileşkedir:
$$ X \xrightarrow{\ \Delta_{X/Y}\ } X \times_Y X \xrightarrow{\ i\ } X \times_Z X . $$
Değerleri $T$'de olan noktalar üzerinde $(X \times_Y X)(T)$ kümesi, $(X \times_Z X)(T)$'deki, $f(a) = f(a')$ olan $(a, a')$ ikililerinden oluşur. Demek ki $i$, $\Delta_{Y/Z} : Y \to Y \times_Z Y$'nin $X \times_Z X \to Y \times_Z Y$ boyunca taban değişimidir. $g$ ayrılmış olduğundan bir kapalı daldırmadır. Birinci morfizma, $f$ ayrılmış olduğundan, bir kapalı daldırmadır. Kapalı daldırmalar bileşke altında korunur (@prop:fpr-immersions).
:::

::: solution exr:vlc-two-planes
1. Kesişim, orijini çıkarılmış düzlemdir. Fonksiyonları, düzlemdeki gibi, $k[x, y]$'dir. Afin olsaydı, düzleme kapsama bir izomorfizma olurdu, ama orijin eksiktir. $k$ üzerinde ayrılmış bir şemada iki afin açık kümenin kesişimi afindir (@prop:vlc-affine-intersection). Demek ki $X$ ayrılmış değildir.
2. $R = k[t]_{(t)}$ ve $a$, $U_1 \cap U_2$'nin, değerleri $k(t)$'de olan $(t, t)$ noktası olsun. $U_1$'e bir, $U_2$'ye bir kaldırması vardır. Bunlar kapalı noktayı farklı orijinlere gönderir.
3. Evet. $X$ şeması bir Noether şemasıdır, dolayısıyla $X$'ten çıkan her morfizma kuazi ayrılmıştır.
:::

::: solution exr:vlc-open-point
$\pi$ bir yerel üreteç olsun. O zaman $K = R[1/\pi]$ tek bir elemanla üretilir. Liflerin birinin yalnız bir noktası vardır, ötekinin hiç noktası yoktur, dolayısıyla morfizma kuazi sonludur. Görüntü jenerik noktadır ve kapanışı $\operatorname{Spec} R$'dir. Demek ki morfizma kapalı değildir.

Genel $R$ için cevap hayırdır. $K$, $R$ üzerinde sonlu sayıda elemanla üretilsin. Bunların ortak bir $g \in R$ paydası vardır, dolayısıyla $K = R_g$'dir. O zaman $R$'nin sıfırdan farklı her asalı $g$'yi içerir. Demek ki sıfırdan farklı asallarının kesişimi $(0)$ olan bir değerleme halkası bulmak yeter.

$K = k(x_1, x_2, x_3, \dots)$, sonsuz sayıda değişkenle, olsun. Bir tek terimlinin üsleri, sıfırdan farklı sonlu sayıda bileşeni olan bir tam sayı dizisidir. Böyle iki diziyi farklı oldukları son yerde karşılaştırın. Bir $f \ne 0$ polinomu için $v(f)$, $f$'de geçen en küçük üs olsun ve $v(f/g) = v(f) - v(g)$ olsun. $f$ ve $g$'nin en küçük terimlerinin çarpımı $fg$'nin en küçük terimi olduğundan bu, @ex:dede-lex örneğindeki gibi, bir değerlemedir. $R$ bunun değerleme halkası olsun.

$\mathfrak{p}_n$, $0$'dan ve her $m$ tam sayısı için $v(f) > m\,v(x_n)$ olan bütün $f$'lerden oluşsun. Bu, $R$'nin bir asal idealidir ve $x_{n + 1}$'i içerir, dolayısıyla $0$ değildir. $f \in R$, $f \ne 0$ olsun ve $v(f)$'nin $n$'inci yerden sonraki bütün bileşenleri $0$ olsun. O zaman bir $m$ için $v(f) \le m\,v(x_n)$'dir, dolayısıyla $f \notin \mathfrak{p}_n$'dir. Demek ki bütün $\mathfrak{p}_n$'lerin kesişimi $(0)$'dır.
:::

::: solution exr:vlc-proper-affine
$\operatorname{Spec} A$ şeması $k$ üzerinde sonlu tiplidir, dolayısıyla $A = k[a_1, \dots, a_m]$'dir. $a$, $a_i$'lerden biri olsun. $x \mapsto a$ olan $k[x] \to A$ homomorfizması $\operatorname{Spec} A \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$'yi verir. @prop:vlc-image gereğince görüntü $\mathbb{P}^1_k$'de kapalıdır. $\infty$'u içermez, dolayısıyla $\mathbb{A}^1_k$'nin sonlu bir kapalı noktalar kümesidir. $g \in k[x]$, bunların monik polinomlarının çarpımı olsun. O zaman $g(a)$, $A$'nın her asalındadır, dolayısıyla bir $N$ için $g(a)^N = 0$'dır. Demek ki $a$, $k$ üzerinde tamdır. Sonlu sayıda tam elemanla üretilen bir cebir sonlu bir modüldür.
:::

::: solution exr:vlc-image
1. @eq:vlc-graph gereğince $u$, bir kapalı daldırma ile $X \to S$'nin bir taban değişiminin bileşkesidir, dolayısıyla kuazi kompakttır. @thm:vlc-closed-image gereğince $u(X)$'in özelleşme altında kararlı olması yeter. $x \in X$ ve $y'$, $u(x)$'in bir özelleşmesi olsun. @prop:vlc-valuation gereğince, $\kappa(x)$'in bir $R$ değerleme halkası ve $h \circ j = u \circ i_x$ olan ve kapalı noktayı $y'$'ye gönderen bir $h : \operatorname{Spec} R \to Y$ vardır. $b$, $h$'nin $Y \to S$ ile bileşkesi olsun. O zaman $(i_x, b)$, $X \to S$ için bir diyagramdır ve $X \to S$ has olduğundan bir $c$ kaldırması vardır. $u \circ c$ ve $h$ morfizmaları jenerik noktada uyuşur ve $Y$ ayrılmıştır. Demek ki @prop:vlc-agree gereğince $u \circ c = h$'dir. O zaman $y'$, $X$'in bir noktasının $u$ altındaki görüntüsüdür.
2. @prop:vlc-image gereğince $u(X)$, indirgenmiş yapısıyla, $k$ üzerinde hastır. $Y$'de kapalıdır, dolayısıyla afindir. @exr:vlc-proper-affine gereğince sonlu boyutlu bir cebirin spektrumudur ve bunun sonlu sayıda noktası vardır.
:::

::: solution exr:vlc-cancel
@eq:vlc-graph içindeki gibi $f$, $X \to X \times_Z Y$ grafiği ile $X \times_Z Y \to Y$ izdüşümünün bileşkesidir. $g$ ayrılmış olduğundan grafik bir kapalı daldırmadır. İzdüşüm $g \circ f$'nin bir taban değişimidir, dolayısıyla hastır. Demek ki @prop:vlc-proper-rules gereğince $f$ hastır.

Örnek için $Y$ iki orijinli doğru, $g : Y \to \mathbb{A}^1_k$, $t$ morfizması ve $f$, iki doğrudan birinin kapsaması olsun. O zaman $g \circ f$ birim dönüşümdür. $f$'nin görüntüsü açık ve yoğundur ve $Y$ değildir. Demek ki kapalı değildir ve $f$ has değildir.
:::

::: solution exr:vlc-g7
1. $Y$'yi $V_i = \operatorname{Spec} A_i$ afin açık kümeleriyle örtün. O zaman $Y \times_k Y$, $\operatorname{Spec}(A_i \otimes_k A_j)$'lerle örtülür. $A_j$ halkası $K_l$ cisimlerinin sonlu bir çarpımına gömülür. Demek ki $A_i \otimes_k A_j$, $A_i \otimes_k K_l$ halkalarının çarpımına gömülür. $k$ mükemmel olduğundan bunlar @prop:fpr-perfect gereğince indirgenmiştir. Kapalı noktalar, her birinde $\kappa = k$ olduğundan, kapalı noktaların ikilileridir. G7'de $Y_0 \times Y_0$ çarpımı, koordinat halkaları $A_i \otimes_k A_j$ olan $(V_i)_0 \times (V_j)_0$ afin varyeteleriyle örtülür. Demek ki parçalar ve yapıştırılmaları aynıdır ve @thm:schm-varieties gereğince, ön varyeteler olarak, $(Y \times_k Y)_0 = Y_0 \times Y_0$'dır. $Y_0 \times Y_0$'ın kapalı kümeleri, $Y \times_k Y$'nin kapalı kümelerinin kapalı noktalarının kümeleridir (@lem:schm-closed-points). $T$, $k$ üzerinde sonlu tipli ikinci bir indirgenmiş şema olmak üzere, aynı akıl yürütme $Y \times_k T$ için de geçerlidir.

$\Delta(Y)$ kümesi @prop:vlc-diagonal gereğince $Y \times_k Y$'de yerel kapalıdır ve kapalı noktaları $Y_0 \times Y_0$'ın köşegenidir. $\Delta(Y)$ kapalı ise $Y_0$'ın köşegeni kapalıdır. Tersine $Y_0$'ın köşegeni kapalı olsun. $W$, $\Delta(Y)$'nin kapanışı ve $F$, $Y \times_k Y$'nin, kapalı noktaları $Y_0$'ın köşegeni olan kapalı kümesi olsun. $\Delta(Y)$'nin kapalı noktaları onda yoğundur, dolayısıyla $W \subseteq F$'dir. $\Delta(Y)$ kapanışında açık olduğundan $W \setminus \Delta(Y)$ kümesi kapalıdır. $W$'nin bütün kapalı noktaları $F$'dedir, dolayısıyla köşegen ikililerdir ve $\Delta(Y)$'dedirler. Demek ki $W \setminus \Delta(Y)$ kapalı kümesinin kapalı noktası yoktur ve bu küme boştur.

2. 1\. madde gereğince $Y_0$ bir varyetedir. Tam varyetenin @sec:vspc-complete kısmındaki tanımını kullanırız. $T_0$, şeması $T$ olan bir varyete ve $C_0$, $Y_0 \times T_0$'ın kapalı bir kümesi olsun. $Y \times_k T$'nin bir $C$ kapalı kümesinin kapalı noktalarından oluşur. $C$'nin $T$'deki $D$ görüntüsü kapalıdır. $C$'nin bir kapalı noktası $T$'nin bir kapalı noktasına gider. $t$, $D$'nin bir kapalı noktası olsun. $C$'nin $t$ üzerindeki noktaları $Y \times_k T$'nin boş olmayan kapalı bir kümesini oluşturur, dolayısıyla bunun bir kapalı noktası vardır. Demek ki $C_0$'ın görüntüsü $D$'nin kapalı noktalarının kümesidir ve $T_0$'da kapalıdır.
:::

::: solution exr:vlc-dvr-not-enough
1. $V_n = k[x^{1/n}]_{(x^{1/n})}$ halkaları, yerel üreteci $x^{1/n}$ olan ayrık değerleme halkalarıdır. $n$, $m$'yi bölüyorsa $V_n \subseteq V_m$'dir ve $V_m$, $V_n$'ye baskındır. Her $f \in K^\times$ bir $k(x^{1/n})$'dedir ve $f$ ya da $f^{-1}$, $V_n$'dedir. Demek ki $V$, $K$'nin bir değerleme halkasıdır. $V_n$'deki mertebeyle, $v(f) = \operatorname{ord}(f)/n$ olsun. Bu, $n$'ye bağlı değildir ve değerleri bütün rasyonel sayılardır. $f \ne 0$ olan $f \in V$ için $v(x^N) = N \ge v(f)$ olan bir $N$ vardır. Demek ki $f$, $V$'de $x^N$'yi böler ve $V$'nin sıfırdan farklı her asalı $x$'i içerir. Ayrıca $1/f = (x^N/f)\,x^{-N}$, $V[1/x]$'tedir, dolayısıyla $K = V[1/x]$'tir. Demek ki $j$, $D(x)$'in açık daldırmasıdır ve sonlu tiplidir.
2. $D$, değerlemesi $w$ ve kesirler cismi $L$ olan bir ayrık değerleme halkası olsun. Bir diyagram, $\varphi(V) \subseteq D$ olan bir $\varphi : K \to L$ homomorfizmasıdır. Her $n$ için $w(\varphi(x)) = n \cdot w(\varphi(x^{1/n}))$'dir. Demek ki $w(\varphi(x))$ tam sayısı bütün $n$'lerle bölünür ve $0$'dır. O zaman $\varphi(x)$, $D$'nin bir tersinir elemanıdır ve $\varphi(K) = \varphi(V[1/x]) \subseteq D$'dir. Bu bir kaldırmadır ve $D \to L$ birebir olduğundan biricik kaldırmadır.
3. $j$'nin görüntüsü jenerik noktadır ve kapalı değildir. Ya da $V$ halkası ve iki birim dönüşümle verilen diyagramı alın: kaldırması yoktur. $v > 0$ olan elemanların ideali sonlu üreteçli olmadığından $V$ halkası Noether değildir. Demek ki taban yerel Noether değildir. Öteki bütün varsayımlar geçerlidir.
:::

::: solution exr:vlc-plane
$w$ bir genişleme olsun. $\mathbb{A}^1_k \to \mathbb{A}^2_k$, $s \mapsto (s, 0)$ doğrusu üzerinde morfizma $s \ne 0$ için $(1 : 0)$ değerinde sabittir. @prop:vlc-agree gereğince doğrunun tamamında sabittir, dolayısıyla $w(0) = (1 : 0)$'dır. $s \mapsto (0, s)$ doğrusu üzerinde $w(0) = (0 : 1)$ elde ederiz. Bu bir çelişkidir.

Teoremin ispatı “her eksik noktada bir kaldırma”da bozulur. Orijindeki yerel halkanın boyutu $2$'dir. Bir değerleme halkası değildir, çünkü ne $x/y$ ne de $y/x$ onun içindedir.
:::

::: solution exr:vlc-valuations
$K = k(t)$ olsun. Jenerik noktadaki yerel halka $K$'dir. Bir kapalı noktada yerel halka, $k[t]$'nin ya da $k[1/t]$'nin sıfırdan farklı bir asalda yerelleştirmesidir, dolayısıyla kesirler cismi $K$ olan bir ayrık değerleme halkasıdır.

$V$, $K$'nin $k \subseteq V$ olan bir değerleme halkası olsun. Jenerik nokta $a : \operatorname{Spec} K \to \mathbb{P}^1_k$'yi verir. $\mathbb{P}^1_k$, $k$ üzerinde has olduğundan tam olarak bir $c : \operatorname{Spec} V \to \mathbb{P}^1_k$ kaldırması vardır. $x$, kapalı noktanın görüntüsü olsun. O zaman $V$, $O = \mathcal{O}_{\mathbb{P}^1_k, x}$'e baskındır. $O$ halkası bir değerleme halkasıdır, dolayısıyla @eq:vlc-domination sonrasındaki akıl yürütme gereğince $V = O$'dur. $\mathcal{O}_{\mathbb{P}^1_k, x} = \mathcal{O}_{\mathbb{P}^1_k, y} = V$ ise $x$ ve $y$'nin kanonik morfizmaları $V$ için iki kaldırmadır. Bunlar eşittir, dolayısıyla $x = y$'dir.
:::

::: solution exr:vlc-curves-isomorphic
$K$ ortak fonksiyon cismi olsun. $C'$'nün jenerik noktası $k$ üzerinde bir $\operatorname{Spec} K \to C'$ morfizması verir. $C$'nin jenerik noktasındaki yerel halkası $K$'dir. Morfizma, @lem:vlc-spread gereğince $C$'nin boş olmayan bir $U$ açık kümesine, @thm:vlc-extend gereğince de bir $u : C \to C'$ morfizmasına genişler. Aynı yolla $u' : C' \to C$'yi elde ederiz. $u' \circ u$ bileşkesi jenerik noktada $C$'nin birim dönüşümüyle uyuşur, dolayısıyla @prop:vlc-agree gereğince birim dönüşümdür. Aynısı $u \circ u'$ için geçerlidir.
:::

::: solution exr:vlc-quasi-finite
Has bir morfizma ayrılmıştır, dolayısıyla @thm:mph-zariski, bir $j : X \to \overline{X}$ açık daldırması ve sonlu bir $g$ morfizmasıyla, $f = g \circ j$'yi verir. $g$ ayrılmış ve $f$ has olduğundan @exr:vlc-cancel gereğince $j$ hastır. Demek ki $j(X)$, $\overline{X}$'te hem açık hem kapalıdır ve $j$ bir kapalı daldırmadır (@exr:vlc-closed-immersion). Kapalı daldırmalar sonludur ve sonlu morfizmaların bir bileşkesi sonludur.

Örnek için $\mathbb{A}^1_k \setminus \{0\}$ ile $\mathbb{A}^1_k$'nin ayrık birleşimini, $\mathbb{A}^1_k$'ye giden morfizmasıyla, alın. Liflerin bir ya da iki noktası vardır. $\mathbb{A}^1_k \setminus \{0\}$ parçası kapalıdır ve görüntüsü kapalı değildir. Demek ki morfizma sonlu değildir.
:::

::: solution exr:vlc-random
Ortak bir paydayla çarpın ve en büyük ortak bölene bölün.

```go file=examples/G13/limits/limits.go region=primitive
// Primitive returns integers without a common factor that give the same point of projective space over Q as a.
func Primitive(a []*big.Rat) []*big.Int {
    d, g := big.NewInt(1), new(big.Int)
    for _, x := range a { // d becomes a common denominator
        d.Mul(d, new(big.Int).Div(x.Denom(), new(big.Int).GCD(nil, nil, d, x.Denom())))
    }
    z := make([]*big.Int, len(a))
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Div(d, x.Denom()))
        g.GCD(nil, nil, g, new(big.Int).Abs(z[i]))
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

Bu vektörün indirgemesi hiçbir asal modülünde $0$ değildir. `TestReduceCommonDenominator` testi $1000$ karşılaştırmayı yapar ve hiçbir fark bulmaz. İki vektör genelde $\mathbb{F}_p^\times$'te bir çarpanla ayrılır. Birincisi, ikincinin, $\mathbb{Z}_{(p)}$'de tersinir olan bir rasyonel sayıyla çarpılmışıdır. Demek ki test $a_ib_j$ ve $a_jb_i$ çarpımlarını $p$ modülünde karşılaştırır ve iki vektörün de $0$ olmadığını kontrol eder.
:::

::: solution exr:vlc-lean
Mathlib'de `IsProper`, `IsSeparated`, `UniversallyClosed` ve `LocallyOfFiniteType` sınıflarının üçünü genişletir. Eksik olan “kuazi kompakt” koşulu ikincinin bir sonucudur. Birinci parça için bir monomorfizmanın köşegeni, @prop:vlc-examples içindeki gibi, bir izomorfizmadır. İkinci parça için her `f'` taban değişimi bir kapalı daldırmadır, dolayısıyla kapalı bir dönüşümdür.

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Proper

open AlgebraicGeometry CategoryTheory Limits

theorem isProper_of_isClosedImmersion' {X Y : Scheme} (f : X ⟶ Y) [IsClosedImmersion f] :
    IsProper f := by
  have separated : IsSeparated f :=
    ⟨by
      -- a closed immersion is a monomorphism, so its diagonal is an isomorphism
      have : IsIso (pullback.diagonal f) := inferInstance
      infer_instance⟩
  have closed : UniversallyClosed f :=
    ⟨fun _ _ _ _ f' h ↦
      have : IsClosedImmersion f' := MorphismProperty.of_isPullback h.flip inferInstance
      f'.isClosedEmbedding.isClosedMap⟩
  have finiteType : LocallyOfFiniteType f := inferInstance
  exact { separated, closed, finiteType with }
```
:::
