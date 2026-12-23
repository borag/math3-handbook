---
title: "Çözümler"
source: content/G13-schemes/01-locally-ringed-spaces/solutions.md
source_hash: "6ca6352e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lrs-opening
1. Halka, $1, x, x^2$ tabanıyla $k[x]/(x^3)$'tür, dolayısıyla boyut $3$'tür. $p$'deki $1$, $x$ ve $x^2$ katsayılarını hatırlar. İlk ikisi $p(0)$ ve $p'(0)$'dır, üçüncüsü ise $1 + 1 \ne 0$ ise $p''(0)/2$'dir.
2. $(1 + x)/2$'nin sınıfı.
3. Halka $\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt{2})$'dir. $\mathbb{Q}$'ya giden bir homomorfizma $x$'i karesi $2$ olan bir rasyonel sayıya gönderirdi. Demek ki hiç yoktur.
:::

::: answer chk:lrs-basis
1. Demet koşulunun ispatında $t_V$ ve $t_{V'}$, $\mathcal{B}$'de olması gereken $V \cap V'$ üzerinde karşılaştırılır. $\varphi_W$'nin kuruluşunda $\alpha_U(s_U)$ kesitleri, $\mathcal{B}$'nin üyelerinin kesişimleri üzerinde karşılaştırılır. Bir taban üzerinde demet tanımı da $s_i|_{U_i \cap U_j}$'den söz ettiğinde bunu kullanır.
2. $W$, $n \in \mathbb{Z}$ için ayrık $(n, n + 1)$ aralıklarının birleşimidir. Demek ki $\mathcal{F}(W)$, sonsuz sayıda bileşeni $0$ olmayanlar da içinde olmak üzere, bütün tam sayı ailelerinin $\prod_{n \in \mathbb{Z}} \mathbb{Z}$ grubudur.
3. İzomorfizmalar için. $X$ ve $\{\eta\}$ kümeleri bağlantılıdır, dolayısıyla $\underline{A}$'nın ikisi üzerindeki değeri $A$, kısıtlaması birim dönüşümdür. $R \to K$ bir izomorfizma ise demet $\underline{R}$'ye izomorftur.
4. Evet. $\mathcal{F}(X)$'te $1 = 0$ ise, kısıtlama $1$'i $1$'e ve $0$'ı $0$'a gönderdiğinden, bütün $U$'lar için $\mathcal{F}(U)$'da $1 = 0$'dır. Demek ki $\mathcal{F}$ sıfır demetidir ve bütün saplar $0$'dır.
:::

::: answer chk:lrs-gluing
1. Hiç koşul vermez, çünkü üçlü ortak kısım boştur. İşaretler $\varepsilon_{12}$, $\varepsilon_{23}$ ve $\varepsilon_{31}$ olsun. Bir global kesit, $m_2 = \varepsilon_{12} m_1$, $m_3 = \varepsilon_{23} m_2$ ve $m_1 = \varepsilon_{31} m_3$ olan bir tam sayı üçlüsüdür. İşaretlerin çarpımı $-1$ ise $m_1 = -m_1$'dir ve yalnızca $0$ bir global kesittir. Çarpım $1$ ise bileşenleri $\pm 1$ olan bir global kesit vardır ve onunla çarpma, $\underline{\mathbb{Z}}$'den bir izomorfizmadır. Demek ki demet, ancak ve ancak işaretlerin çarpımı $1$ ise $\underline{\mathbb{Z}}$'ye izomorftur.
2. $n = m$ ve $n = -m$ olan $(m, n) \in k^2$ ikilileri, dolayısıyla $2m = 0$'dır. $1 + 1 \ne 0$ olduğundan geriye yalnızca $0$ kalır.
3. $\{0\}$. $s$'nin $0$'daki filizi $1$'dir ve öteki noktalardaki saplar $0$'dır.
:::

::: answer chk:lrs-images
1. $j^{-1}\mathcal{F}$'nin $x \in U$'daki sapı $\mathcal{F}_x$'tir. $0$ çevresindeki küçük $V$ aralıkları için $V \setminus \{0\}$ kümesinin iki bileşeni vardır, dolayısıyla $j_\ast\underline{\mathbb{Z}}$'nin $0$'daki sapı $\mathbb{Z}^2$'dir.
2. $f_\ast\mathcal{F}(V)$, $y \in V$ ise $\Gamma(X, \mathcal{F})$'dir, aksi hâlde $\mathcal{F}(\varnothing) = 0$'dır. Demek ki $f_\ast\mathcal{F}$, $y$'deki, grubu $\Gamma(X, \mathcal{F})$ olan gökdelen demetidir.
3. $\{\eta\}$'nın $j$ içermesi için, $s$ görüntüde olmadığı hâlde, $j_\ast A$'nın $s$'deki sapı $A$'dır. İspat, görüntünün tümleyeninin açık olduğunu kullandı. $\mathbb{C} \setminus \{0\}$'ın $\mathbb{C}$ içine içermesi için tamlık da geçersizdir: $0$ çevresindeki hiçbir açık $V$ için $z$ fonksiyonunun $V \setminus \{0\}$ üzerinde bir logaritması yoktur.
:::

::: answer chk:lrs-ringed
1. $(\{\ast\}, \mathbb{Z}) \to (\{\ast\}, \mathbb{Q})$ morfizmaları $\mathbb{Q} \to \mathbb{Z}$ halka homomorfizmalarıdır. Hiç yoktur, çünkü $2$, $\mathbb{Q}$'da tersinirdir, $\mathbb{Z}$'de ise değildir. Öteki yönde tam olarak bir tane vardır: $\mathbb{Z} \to \mathbb{Q}$ içermesi.
2. $\{x\}$ kümesi $x$ çevresindeki en küçük açık kümedir, dolayısıyla sap $\mathcal{O}_X(\{x\}) = k$'dir.
3. @rem:lrs-linear içindeki gibi, $(\{\ast\}, \mathbb{C})$ üzerindeki birim dönüşüm ve karmaşık eşlenik alma.
:::

::: answer chk:lrs-local
1. Maksimal idealleri $(2)$ ve $(\varepsilon)$ olan $\mathbb{Z}/8$ ve $k[\varepsilon]$'lu olanlar. $\mathbb{Z}$ halkasının sonsuz sayıda, $\mathbb{Z}/6$'nın iki maksimal ideali vardır, sıfır halkasının ise hiç yoktur.
2. İkisi de yereldir. $k$'nin tersinir olmayan biricik elemanı $0$'dır ve $0$'a gider. $k[\varepsilon]$'un tersinir olmayan $b\varepsilon$ elemanları $k$'de $0$'a gider.
3. Evet. $R \to R/\mathfrak{m}_R$ homomorfizması $\mathfrak{m}_R$'yi, cismin maksimal ideali olan $0$'a gönderir.
:::

::: answer chk:lrs-open
1. Topoloji hakkındaki adımda. $\varphi_{ij}(V \cap U_{ij})$ kümesi $U_{ji}$'de açıktır ve $X_j$'de açık olmasına ihtiyacımız vardır. Bu olmadan $\psi_i(X_i)$, $X$'te açık olmak zorunda değildir.
2. $\Gamma(X_1, \mathcal{O}_{X_1}) \times \Gamma(X_2, \mathcal{O}_{X_2}) \to \Gamma(U_{12}, \mathcal{O}_{X_1})$, $(a, b) \mapsto a|_{U_{12}} - \varphi_{12}^\flat(b|_{U_{21}})$ homomorfizmasının çekirdeğidir.
3. $\varphi_{13} = \varphi_{23} \circ \varphi_{12}$'den $\varphi_{13}^\flat = \varphi_{12}^\flat \circ \varphi_{23}^\flat$ elde ederiz. Bu, iki kez uygulanan eşlenik almadır, dolayısıyla birim dönüşümdür.
:::

::: answer chk:lrs-values
1. $\eta$'daki değerler $\mathbb{Q}$'da $7/4$ ve $10$'dur. $s$'de, $4 \cdot 4 = 16 = 1$ olan $\mathbb{F}_5$'te hesap yaparız. Demek ki $f(s) = 7 \cdot 4 = 28 = 3$ ve $g(s) = 0$'dır. Bu yüzden $X_f = X$ ve $X_g = \{\eta\}$'dır.
2. Uzayın yalnız bir $A$ yerel halkası vardır. $f$, $A$'nın bir tersinir elemanı ise $X_f = X$'tir. $f \in \mathfrak{m}_A$ ise $X_f = \varnothing$'dir.
3. Uzayın üç bileşeni vardır ve hem açık hem kapalı her alt küme bunların bazılarının birleşimidir. Demek ki $2^3 = 8$ idempotent vardır.
4. Her $e_x$ filizi $0$ ya da $1$'dir ve sapta $0 \ne 1$'dir. Demek ki $e_x \ne 0$ olması, ancak ve ancak $e_x = 1$ ise, yani $x \in X_e$ ise doğrudur.
:::

::: answer chk:lrs-computing
1. $U_a$ için $a$, $c$ ve $d$'ye ait $3$ sütun ve $2$ satır vardır. $\{c, d\}$ için $2$ sütun vardır ve hiç satır yoktur, dolayısıyla çekirdek uzayın tamamıdır ve boyutu $2$'dir.
2. Noktalar $x$, $y$ ve $z$ olsun ve $U_x = \{x, y, z\}$, $U_y = \{y, z\}$, $U_z = \{z\}$ olsun. Bütün $V$'ler $\mathbb{F}_p$ olsun ve $r_{xy} = r_{yz} = 1$, $r_{xz} = 0$ olsun. $U_x$ için denklemler $s_y = s_x$, $s_z = s_y$ ve $s_z = 0$'dır, dolayısıyla çekirdek $0$'dır ve $V_x$ değildir. Hiçbir demetin bu $V_x$ değerleri ve bu kısıtlama dönüşümleri yoktur.
3. $V_s = \mathbb{F}_3$ ve $V_\eta = 0$ olsun. $1$ kesitinin $s$'deki filizi $1$, $\eta$'daki filizi $0$'dır. Bir destek kapalıdır (@prop:lrs-support) ve $\{\eta\}$ kapalı değildir. Demek ki son sorunun cevabı hayırdır.
:::

## Alıştırmalar

::: solution exr:lrs-skyscraper
@ex:lrs-two-point gereğince böyle bir demet, $X$ üzerindeki kesitlerden $\{\eta\}$ üzerindeki kesitlere giden tek bir homomorfizmadır ve bu iki grup $s$'deki ve $\eta$'daki saplardır. $\varnothing$ üzerindeki bütün kesitler $0$'dır.

$X$ kümesi $s$'yi içerir, $\{\eta\}$ içermez. Demek ki $s_\ast A$, $A \to 0$ homomorfizmasıdır. Kümelerin ikisi de $\eta$'yı içerir, dolayısıyla $\eta_\ast A$, $A \to A$ birim dönüşümüdür.

$\underline{A}$ sabit demetinin kesitleri yerel sabit fonksiyonlardır. $X$ ve $\{\eta\}$'nın ikisi de bağlantılıdır, dolayısıyla değerleri, birim dönüşümle birlikte, $A$ ve $A$'dır. Bu $\eta_\ast A$'dır. $s_\ast A$ demeti sabit değildir, çünkü $A$ ve $0$ sapları izomorf değildir.
:::

::: solution exr:lrs-double-point
$B = k[x]/(x^n)$ olsun ve $x$'in sınıfı için $x$ yazalım. $B$'nin bir asal ideali $0 = x^n$'yi, dolayısıyla $x$'i içerir. $B/(x) \cong k$ olduğundan $(x)$ ideali maksimaldir. Demek ki bir asal ideal $(x)$'i içerir ve ona eşittir. Tersine $(x)$ maksimaldir, dolayısıyla asaldır.

*Tersinir elemanlar.* $c \in k$ olmak üzere $g = c + xh$ olsun. $c = 0$ ise $g \in (x)$ tersinir değildir. $c \ne 0$ ise $u = -c^{-1}xh$ ve $u^n = 0$ olmak üzere $g = c(1 - u)$'dur. Demek ki $1 - u$'nun $1 + u + \dots + u^{n - 1}$ tersi vardır ve $g$ tersinirdir. Tersinir elemanlar, sabit terimi $0$'dan farklı olan elemanlardır.

*İdealler.* Her $g \ne 0$, $0 \le m < n$ ve tersinir bir $u$ ile $x^m u$'dur: $x$'in en düşük kuvvetini dışarı alın. Demek ki sıfırdan farklı bir ideal, elemanlarında geçen en küçük $m$ için $x^m$'yi içerir ve $(x^m)$'dir. $0 = (x^n)$ ile birlikte $0 \le m \le n$ için $(x^m)$ ideallerini elde ederiz. Bunlar farklıdır, çünkü $B/(x^m) = k[x]/(x^m)$'nin $k$ üzerindeki boyutu $m$'dir.
:::

::: solution exr:lrs-support
1. Bir global kesit, $a_1, a_2 \in k$ olan bir $(a_1, a_2, 0)$ ailesidir ve $\{\eta\}$'ya kısıtlamalar üzerindeki koşul $0 = 0$ der. Demek ki $\Gamma(X, \mathcal{F}) = k^2$'dir. $(1, 0)$ kesitinin filizleri $s_1$'de $1$, $s_2$'de $0$ ve $\eta$'da $0$'dır. Desteği $\{s_1\}$'dir; bu bir kapalı kümedir.
2. $X$ uzayı bağlantılıdır, çünkü boş olmayan her açık küme $\eta$'yı içerir, dolayısıyla boş olmayan iki açık küme hiçbir zaman ayrık değildir. Demek ki bir global kesit tek bir $a \in k$ sabitidir. $a = 0$ için destek $\varnothing$, $a \ne 0$ için $X$'tir. $\{s_1\}$ kapalı olduğu hâlde başka hiçbir küme ortaya çıkmaz.
:::

::: solution exr:lrs-one-point
@ex:lrs-ringed ve @ex:lrs-map-from-point gereğince, yalnız bir noktası olan halkalı uzaylar, $A$ bir halka olmak üzere $(\{\ast\}, A)$ ikilileridir ve $(\{\ast\}, A) \to (\{\ast\}, B)$ morfizmaları $B \to A$ halka homomorfizmalarıdır.

Sap $A$'dır. Demek ki uzay, ancak ve ancak $A$ bir yerel halka ise yerel halkalıdır ve böyle iki uzay arasındaki bir morfizma, ancak ve ancak $B \to A$ yerel bir homomorfizma ise yerel halkalı uzayların bir morfizmasıdır.

Bir $p$ asal sayısı için $A = \mathbb{Q}$ ve $B = \mathbb{Z}_{(p)}$ olsun. İki halka da yereldir. $\mathbb{Z}_{(p)} \to \mathbb{Q}$ içermesi, tersinir olmayan $p$'yi bir tersinir elemana gönderir. Demek ki yerel halkalı uzayların bir morfizması olmayan bir $(\{\ast\}, \mathbb{Q}) \to (\{\ast\}, \mathbb{Z}_{(p)})$ halkalı uzay morfizması verir.
:::

::: solution exr:lrs-basis-morphisms
1. $W$ açık ve $s \in \mathcal{F}(W)$ olsun. $U \subseteq W$ olan $U \in \mathcal{B}$ için $t_U = \varphi_U(s|_U) \in \mathcal{G}(U)$ koyun. $U' \subseteq U$, $\mathcal{B}$'nin başka bir üyesi ise $t_U|_{U'} = t_{U'}$'dür. Herhangi iki $U_1, U_2 \subseteq W$ üyesi için $U_1 \cap U_2$ kümesi, $\mathcal{B}$'nin $U'$ üyeleriyle örtülür ve orada $t_{U_1}|_{U'} = t_{U'} = t_{U_2}|_{U'}$'dür. $\mathcal{G}$ bir demet olduğundan $t_{U_1}$ ve $t_{U_2}$, $U_1 \cap U_2$ üzerinde uyuşur. Demek ki $t_U$'lar yalnız bir $\varphi_W(s) \in \mathcal{G}(W)$ kesitine yapışır. $W \in \mathcal{B}$ için bu kesit eski $\varphi_W(s)$'dir, çünkü o da bütün $t_U$'lara kısıtlanır. $\mathcal{B}$ üzerinde verilen dönüşümlere sahip bir morfizma $s$'yi, kısıtlamaları $t_U$ olan bir kesite göndermelidir, dolayısıyla $\varphi$ biriciktir. $\varphi_W$ dönüşümleri homomorfizmadır ve kısıtlamalarla değişmelidir, çünkü bu eşitlikler $\mathcal{B}$'nin üyeleri üzerinde test edilebilir.
2. $\varphi_U^{-1}$ ters dönüşümleri kısıtlamalarla değişmelidir. Birinci madde gereğince bir $\psi : \mathcal{G} \to \mathcal{F}$ morfizması verirler. $\psi \circ \varphi$ ve $\varphi \circ \psi$ bileşkeleri $\mathcal{B}$'nin her üyesi üzerinde birim dönüşümdür, dolayısıyla birinci maddedeki biriciklik gereğince birim dönüşümlerdir.
3. $\varphi$, $U_{s_1}$ üzerinde ve $U_{s_2}$ üzerinde $\mathbb{Z}$'nin birim dönüşümü, $\{\eta\}$ üzerinde ise $(m, n) \mapsto m + n$ olsun. Kısıtlamalarla değişmelidir, çünkü $(m, 0)$ ve $(0, m)$'nin ikisi de $m$'ye gider ve $\underline{\mathbb{Z}}$'nin kısıtlama dönüşümleri birim dönüşümlerdir. Üç dönüşüm de örtendir. $\mathcal{F}$'nin bir global kesiti, $(m_1, 0) = (0, m_2)$ olan bir $(m_1, m_2)$ ikilisidir, dolayısıyla $\Gamma(X, \mathcal{F}) = 0$'dır. Ama $\Gamma(X, \mathcal{G}) = \mathbb{Z}$'dir, dolayısıyla $\varphi_X$ örten değildir.
:::

::: solution exr:lrs-basis-stalks
1. @thm:lrs-basis içindeki kuruluş gereğince $\mathcal{F}'(W)$'nin bir elemanı, $W$'nin içindeki $U \in \mathcal{B}$'ler için $s_U \in P(U)$ olan ve birbirine uyan bir $(s_U)$ ailesidir. $s \in P(W)$ için $\theta_W(s) = (s|_U)_U$ koyun. Bu, kısıtlamalarla değişmelidir. $W \in \mathcal{B}$ için $\iota_W$ birebir eşlemesidir. $P$'nin $x$'teki sapı, $P(W)$'nin $x$ çevresindeki bütün açık $W$'ler üzerinden kolimitidir. Her $W$, $\mathcal{B}$'nin $x$ çevresindeki bir üyesini içerir, dolayısıyla bu üyelerin kolimiti aynıdır. Aynısı $\mathcal{F}'$ için de geçerlidir. $\theta$, $\mathcal{B}$'nin üyeleri üzerinde birebir örten olduğundan saplar üzerinde de birebir örtendir.
2. $\varphi : P \to \mathcal{G}$, bir demete giden bir morfizma olsun. $\mathcal{B}$'nin üyeleri üzerindeki dönüşümleri kısıtlamalarla değişmelidir. @thm:lrs-basis teoreminin 3. maddesi gereğince, bütün $U \in \mathcal{B}$'ler için $\psi_U \circ \theta_U = \varphi_U$ olan yalnız bir $\psi : \mathcal{F}' \to \mathcal{G}$ vardır. Keyfî bir açık $W$ ve $s \in P(W)$ için $\mathcal{G}$'nin $\psi_W(\theta_W(s))$ ve $\varphi_W(s)$ kesitlerinin, $W$'nin içindeki bütün $U \in \mathcal{B}$'lere kısıtlamaları aynıdır. Demek ki eşittirler ve $\psi \circ \theta = \varphi$'dir. Bu $\psi$ biriciktir, çünkü $\mathcal{B}$'nin üyeleri üzerindeki eşitlik onu belirler. Bu, @def:shv-sheafification tanımındaki özelliktir.
3. Sınırlı açık aralıklar ve $\varnothing$ tabanı üzerinde $P$ ön demeti, @ex:lrs-interval-basis örneğinin demetidir. Aralıklar bağlantılı olduğundan $\underline{A}$ sabit demetinin bu taban üzerindeki değerleri aynıdır. Demek ki @thm:lrs-basis içindeki biriciklik gereğince $P$'nin demetleştirmesi $\underline{A}$'dır.
:::

::: solution exr:lrs-direct-products
1. $U = \bigcup_a U_a$ olsun ve $U_a$ üzerindeki $s^a = (s^a_i)_i$ kesitleri ortak kısımlarda uyuşsun. O zaman her $i$ için $s^a_i$ bileşenleri ortak kısımlarda uyuşur ve yalnız bir $s_i \in \mathcal{F}_i(U)$'ya yapışır. Demek ki $s^a$'lar yalnız bir $(s_i)_i$ kesitine yapışır. Direkt görüntü için iki tarafın da $V$ üzerindeki kesitleri, aynı kısıtlama dönüşümleriyle, $\prod_i \mathcal{F}_i(f^{-1}(V))$'dir.
2. $\bigl( \prod_{i = 1}^{n} \mathcal{F}_i \bigr)_x \to \prod_{i = 1}^{n} (\mathcal{F}_i)_x$ homomorfizması, $(s_i)$'nin filizini $s_i$'lerin filizlerinin ailesine gönderir. Örtendir: $W_i$ kümeleri üzerindeki $s_i$ kesitlerinin filizleri verildiğinde, hepsini $W = W_1 \cap \dots \cap W_n$'ye kısıtlayın. Birebirdir: her $i$ için $s_i$'nin filizi $0$ ise $x$ çevresindeki bir $W_i$ açık kümesi üzerinde $s_i = 0$'dır ve $W_1 \cap \dots \cap W_n$ açık kümesi üzerinde bütün $s_i$'ler $0$'dır.
3. $s_i(x) = \max(0, \lvert x \rvert - 1/i)$ olsun. O zaman $(-1/i, 1/i)$ üzerinde $s_i = 0$'dır, dolayısıyla $0$'daki filizi $0$'dır. $(s_i)_i$'nin filizi $0$ olsaydı, bütün $s_i$'ler ortak bir $(-r, r)$ aralığı üzerinde $0$ olurdu. Ama $1/i < r/2$ olduğunda $s_i(r/2) \ne 0$'dır.
:::

::: solution exr:lrs-smooth
1. $C^\infty$ bir halka demetidir, çünkü her mertebeden türevi olmak yerel bir özelliktir. $h$'nin her mertebeden türevi varsa ve $a$'nın yakınında sıfırı yoksa, $1/h$ için de böyledir. Demek ki @ex:lrs-continuous örneğinin akıl yürütmesi değişmeden geçerlidir: $a$'daki sapın tersinir olmayan elemanları $h_a \mapsto h(a)$'nın çekirdeğidir, sap bir yerel halkadır ve kalan sınıfı cismi $\mathbb{R}$'dir.
2. İçermeler halka homomorfizmalarıdır ve kısıtlamalarla değişmelidir. $h$'nin geri çekmesinin $x$'teki değeri $h(x)$'tir. Demek ki değeri $0$ olan bir fonksiyon, değeri $0$ olan bir fonksiyona geri çekilir ve @prop:lrs-vanish gereğince morfizma, yerel halkalı uzayların bir morfizmasıdır.
3. Bir izomorfizma, iki yönden hangisinde olursa olsun, bir $\mathcal{C}_{\mathbb{R}, x}$ sapı ile bir $C^\infty_a$ sapı arasında bir halka izomorfizması verirdi. $\mathcal{C}_{\mathbb{R}, x}$'te her filiz bir küptür, çünkü sürekli bir fonksiyonun gerçek küpkökü süreklidir. $C^\infty_a$'da $t - a$'nın filizi bir küp değildir. Gerçekten, $a$'nın yakınında $t - a = g(t)^3$ olsun; burada $g$'nin türevi vardır. O zaman $g(a) = 0$'dır ve $g^3$'ün $a$'daki türevi $3 g(a)^2 g'(a) = 0$'dır. Ama $t - a$'nın türevi $1$'dir. Demek ki iki halka izomorf değildir.
:::

::: solution exr:lrs-local-compose
1. $\psi(\varphi(\mathfrak{m}_A)) \subseteq \psi(\mathfrak{m}_B) \subseteq \mathfrak{m}_C$'dir.
2. $a \in A$, $\varphi(a)$ tersinir olacak biçimde olsun. O zaman $\psi(\varphi(a))$ tersinirdir ve $\psi \circ \varphi$ yerel olduğundan $a$ tersinirdir (@lem:lrs-local-hom). Demek ki $\varphi$ yereldir. Örnek için $k \to k[t]_{(t)} \to k(t)$ içermelerini alın. Bileşke cisimlerin bir homomorfizmasıdır, dolayısıyla yereldir. İkincisi yerel değildir, çünkü $t$, $k[t]_{(t)}$'de tersinir değildir ve $k(t)$'de tersinirdir.
3. $\varphi$ örten ve $\varphi(a)$ tersinir olsun. $\varphi(a)\varphi(c) = 1$ olan bir $c \in A$ vardır, dolayısıyla $1 - ac \in \ker \varphi$'dir. $B \ne 0$ olduğundan çekirdek $A$ değildir, dolayısıyla $\mathfrak{m}_A$'nın içindedir. $a \in \mathfrak{m}_A$ ise $ac \in \mathfrak{m}_A$ ve $1 \in \mathfrak{m}_A$ de olur; bu bir çelişkidir. Demek ki $a$ tersinirdir.
:::

::: solution exr:lrs-functions
*Birinci madde.* Kısıtlama dönüşümleri fonksiyonların kısıtlamalarıdır. $U = \bigcup_i U_i$ olsun ve $h_i \in \mathcal{O}_X(U_i)$'ler ortak kısımlarda uyuşsun. $h|_{U_i} = h_i$ olan yalnız bir $h : U \to k$ fonksiyonu vardır ve @def:vspc-space tanımının ikinci koşulu gereğince regülerdir. $\varnothing$ üzerinde yalnız bir fonksiyon vardır. Demek ki $\mathcal{O}_X$ bir halka demetidir.

*Kural tanımlıdır.* $\varphi : X \to Y$ fonksiyonlu uzayların bir morfizması olsun. $h \in \mathcal{O}_Y(V)$ için $h \circ \varphi$ fonksiyonu $\varphi^{-1}(V)$ üzerinde regülerdir. $h \mapsto h \circ \varphi$ dönüşümü halkaların $k$-doğrusal bir homomorfizmasıdır ve kısıtlamalarla değişmelidir. Demek ki $(\varphi, \varphi^*)$, halkalı uzayların istenen türden bir morfizmasıdır. Kural birebirdir, çünkü ikili $\varphi$'yi içerir.

*Kural örtendir.* $(f, f^\flat)$, homomorfizmaları $k$-doğrusal olan bir halkalı uzay morfizması olsun. $h \in \mathcal{O}_Y(V)$ ve $x \in f^{-1}(V)$ olsun ve $c = f^\flat(h)(x) \in k$ koyun. $g = h - c$ fonksiyonu $\mathcal{O}_Y(V)$'dedir. Doğrusallık gereğince $f^\flat(c) = c \, f^\flat(1) = c$'dir, dolayısıyla $f^\flat(g) = f^\flat(h) - c$'nin $x$'teki değeri $0$'dır.

$g(f(x)) \ne 0$ olduğunu varsayalım. @def:vspc-space tanımının üçüncü koşulu gereğince $V' = D(g)$ kümesi açıktır, $f(x)$'i içerir ve $1/g \in \mathcal{O}_Y(V')$'dür. $f^{-1}(V')$ üzerinde $f^\flat(g) \cdot f^\flat(1/g) = f^\flat(1) = 1$'dir. $x$ noktasında bu, $k$'de $0 = 1$ der; bu bir çelişkidir. Demek ki $g(f(x)) = 0$ ve $h(f(x)) = c = f^\flat(h)(x)$'tir.

Bu, bütün $x \in f^{-1}(V)$'ler için geçerlidir, dolayısıyla $f^\flat(h) = h \circ f$'dir. Özel olarak her regüler $h$ için $h \circ f$ regülerdir, dolayısıyla $f$ fonksiyonlu uzayların bir morfizmasıdır ve $f^\flat = f^*$'dır. Doğrusallık $c$ sabiti için, üçüncü koşul ise tersinir $g$ için kullanıldı.
:::

::: solution exr:lrs-monodromy
*Sabit demetler üzerine bir açıklama.* $I$ bağlantılı bir uzay, $V$ ve $V'$ vektör uzayları olsun. $I$ üzerindeki bir $\underline{V} \to \underline{V'}$ morfizması tek bir $V \to V'$ doğrusal dönüşümüyle verilir. Gerçekten, $\Gamma(I, \underline{V}) = V$ üzerindeki dönüşümüyle belirlenir, çünkü her kesit yerel olarak bir sabitin kısıtlamasıdır.

1. *İki parça.* Bir $I$ aralığı, $I$'da açık olan ve kesişimi boş olmayan bir aralık olan $I_1$ ve $I_2$ aralıklarının birleşimi olsun. $\mathcal{G}$, $\psi_i : \underline{V_i} \to \mathcal{G}|_{I_i}$ izomorfizmalarıyla, ikisi üzerinde de sabit olsun. $I_1 \cap I_2$ üzerinde $\psi_2^{-1} \circ \psi_1$ izomorfizması birebir örten tek bir $A : V_1 \to V_2$ doğrusal dönüşümüyle verilir. $\psi_2$'nin yerine $\psi_2 \circ A$ koyun. O zaman $\psi_1$ ve $\psi_2$, $I_1 \cap I_2$ üzerinde uyuşur ve @lem:lrs-glue-maps gereğince bir $\underline{V_1} \to \mathcal{G}$ izomorfizmasına yapışır. Demek ki $\mathcal{G}$, $I$ üzerinde sabittir.

   Şimdi $S$, $\mathcal{G}$'nin $[0, t)$ üzerinde sabit olduğu $t \in (0, 1]$'lerin kümesi olsun. Boş değildir, çünkü $\mathcal{G}$, $0$'ın yakınında sabittir. $t_0 = \sup S$ olsun. $t_0$ çevresinde, $[0, 1]$'de açık olan ve üzerinde $\mathcal{G}$'nin sabit olduğu bir $J$ aralığı vardır. $J$'nin sol ucundan büyük olan ve $J$'de olan bir $t \in S$ vardır. Birinci adım gereğince $\mathcal{G}$, $[0, t) \cup J$ üzerinde sabittir. $t_0 < 1$ ise bu küme, $t_0$'ın seçimine aykırı olarak, bir $t' > t_0$ için $[0, t')$'nü içerir. Demek ki $t_0 = 1$ ve $[0, t) \cup J = [0, 1]$'dir. Bağlantılı bir uzay üzerindeki bir sabit demet için bir global kesit tek bir vektördür ve $t$'deki filizi aynı vektördür.
2. Birinci madde gereğince $\Gamma([0, 1], \mathcal{G})$'den her sapa giden dönüşüm birebir örtendir, dolayısıyla $T$ tanımlıdır ve birebir örtendir. $\theta : \underline{V} \to \mathcal{G}$, $v \in V$'yi $0$'daki filizi $v$ olan global kesite gönderen izomorfizma olsun. $0$'daki ve $1$'deki saplar üzerinde $\theta_0 = \mathrm{id}$ ve $\theta_1 = T$'dir.

   Bir $s \in \mathcal{F}(W)$ kesiti, $\mathcal{G}$'nin $p^{-1}(W)$ üzerinde, $t$'deki filizi $s_{p(t)}$ olan bir kesitini verir. $v : p^{-1}(W) \to V$, $\theta$ altında ona karşılık gelen yerel sabit dönüşüm olsun. $o \in W$ ise $s_o = \theta_0(v(0)) = v(0)$ ve $s_o = \theta_1(v(1)) = T v(1)$'dir. Demek ki $v \in \mathcal{F}_T(W)$'dir ve bir $\mathcal{F} \to \mathcal{F}_T$ morfizmamız vardır. $\mathcal{F}_T$ kuralı bir demettir, çünkü $v$ üzerindeki iki koşul da $W$'nin bir açık örtüsü üzerinde test edilebilir.

   Sapları karşılaştırırız. $x = p(t) \ne o$ için $p$ dönüşümü $t$'nin yakınında bir homeomorfizmadır, dolayısıyla $\mathcal{F}_T$'nin sapı $V$'dir ve saplar üzerindeki dönüşüm, birebir örten olan $\theta_t^{-1}$'dir. $o$'da $\mathcal{F}_T$'nin bir filizi, $v(0) = T v(1)$ olan bir $(v(0), v(1))$ ikilisidir. Demek ki $v \mapsto v(0)$, saptan $V$'ye bir birebir eşlemedir ve $\mathcal{F}_o \to V$ bileşkesi $s_o \mapsto v(0) = s_o$, yani birim dönüşümdür. @thm:shv-stalks-iso gereğince morfizma bir izomorfizmadır.
3. $\varphi : \mathcal{F}_T \to \mathcal{F}_{T'}$ bir izomorfizma olsun. $p$'nin $(0, 1)$ ile özdeşleştirdiği $S^1 \setminus \{o\}$ üzerinde iki demet de sabittir, dolayısıyla $\varphi$ orada tersinir tek bir $A$ matrisiyle verilir. $w \in V$ olsun. $(Tw, w)$ ikilisi, $o$ çevresindeki küçük bir $W$ kümesi üzerindeki bir $v$ kesitinin $o$'daki filizidir. Görüntüsü $v'$, $W \setminus \{o\}$ üzerinde $A v$'dir. İki dönüşüm de $p^{-1}(W)$ üzerinde yerel sabittir, dolayısıyla $0$'da ve $1$'de de $v' = Av$'dir. $v'(0) = T' v'(1)$ koşulu $A T w = T' A w$ der. Bu, bütün $w$'ler için geçerlidir, dolayısıyla $T' = A T A^{-1}$'dir. Tersine, böyle bir $A$ için $v \mapsto A v$ kuralı $\mathcal{F}_T(W)$'yi $\mathcal{F}_{T'}(W)$'ye gönderir ve tersi $v' \mapsto A^{-1}v'$'dür.
4. $[0, 1]$ üzerinde yerel sabit bir dönüşüm sabittir. Demek ki $\Gamma(S^1, \mathcal{F}_T)$, $v = T v$ olan $v \in V$'lerin uzayıdır, yani $T - 1$'in çekirdeğidir. $V = k$ ve $T = 1$ için sabit demeti ve $k$ global kesitlerini elde ederiz. $T = -1$ için katsayıları $k$'de olan burulmuş demeti elde ederiz. $1 + 1 \ne 0$ ise, @ex:lrs-twisted örneğindeki gibi, biricik global kesiti $0$'dır.
:::

::: solution exr:lrs-germs-square
1. $f$, $0$'ın yakınında sürekli ve $f(0) = 0$ olsun. $g = \sqrt[3]{f}$ fonksiyonu süreklidir ve $g(0) = 0$'dır. Demek ki $g$ ve $g^2$'nin filizleri $\mathfrak{m}$'dedir ve $f = g \cdot g^2 \in \mathfrak{m}^2$'dir. $\mathfrak{m}$ bir ideal olduğundan öteki kapsama da geçerlidir.
2. $\mathfrak{m}$'nin sonlu üreteçli olduğunu varsayalım. $\mathcal{C}_{\mathbb{R}, 0}$ yerel halkasının Jacobson radikali $\mathfrak{m}$'dir ve birinci madde gereğince $\mathfrak{m} \cdot \mathfrak{m} = \mathfrak{m}$'dir. Nakayama lemması (@thm:jrad-nakayama) gereğince $\mathfrak{m} = 0$'dır. Ama $x$ fonksiyonunun filizi $\mathfrak{m}$'dedir ve $0$ değildir.
3. $f(0) = 0$ olsun. $0$'ın yakınındaki $x$ için
$$ f(x) = \int_0^1 \frac{d}{dt} f(tx) \, dt = x \int_0^1 f'(tx) \, dt . $$
Son integralin $x$'e göre her mertebeden türevi vardır, çünkü integral işaretinin altında türev alabiliriz. Demek ki $f \in (x)$ ve $\mathfrak{n} = (x)$'tir. O zaman $\mathfrak{n}^2 = (x^2)$'dir. $0$'ın yakınında $x = x^2 h$ ise bütün küçük $x \ne 0$'lar için $1 = xh(x)$'tir ve $x \to 0$ için sağ taraf $0$'a gider. Demek ki $x \notin \mathfrak{n}^2$'dir. $\mathfrak{n}/\mathfrak{n}^2$ uzayı $\mathbb{R}$ üzerinde $x$'in sınıfıyla üretilir, çünkü $xh - x h(0) = x (h - h(0)) \in \mathfrak{n}^2$'dir. Sınıf $0$ değildir, dolayısıyla boyut $1$'dir.
:::

::: solution exr:lrs-flasque
1. $V' \subseteq V \subseteq Y$ için $f_\ast\mathcal{F}(V) \to f_\ast\mathcal{F}(V')$ dönüşümü $\mathcal{F}(f^{-1}(V)) \to \mathcal{F}(f^{-1}(V'))$ kısıtlama dönüşümüdür, dolayısıyla örtendir.
2. @prop:lrs-exact gereğince yalnızca $\mathcal{F}(X) \to \mathcal{F}''(X)$'in örten olduğunu göstermeliyiz. $t \in \mathcal{F}''(X)$ olsun. $U$ açık ve $s \in \mathcal{F}(U)$'nun görüntüsü $t|_U$ olan $(U, s)$ ikililerini ele alın. $U \subseteq U'$ ve $s'|_U = s$ ise $(U, s) \le (U', s')$ koyun. $(\varnothing, 0)$ ikilisi vardır. $(U_a, s_a)$ ikililerinin bir zinciri için kesitler ortak kısımlarda uyuşur, dolayısıyla $\bigcup_a U_a$ üzerinde, görüntüsü $t|_{\bigcup U_a}$ olan bir kesite yapışırlar. Demek ki zincirin bir üst sınırı vardır ve Zorn lemması (@thm:cho-zorn) gereğince bir maksimal $(U, s)$ ikilisi vardır.

   $x \in X \setminus U$ olduğunu varsayalım. $\mathcal{F} \to \mathcal{F}''$, $x$'teki saplar üzerinde örten olduğundan, $x$ çevresinde bir $W$ açık kümesi ve görüntüsü $t|_W$ olan bir $r \in \mathcal{F}(W)$ vardır. $U \cap W$ üzerinde $s - r$ kesiti $\mathcal{F}''$'de $0$'a gider, dolayısıyla $\mathcal{F}'$'nün $U \cap W$ üzerindeki bir kesitidir. $\mathcal{F}'$ gevşek olduğundan bu, bir $q \in \mathcal{F}'(W)$'nin kısıtlamasıdır. $W$ üzerindeki $r + q$ kesitinin görüntüsü $t|_W$'dir ve $U \cap W$ üzerinde $r + (s - r) = s$'dir. Demek ki $s$ ve $r + q$, $U \cup W$ üzerinde, görüntüsü $t|_{U \cup W}$ olan bir kesite yapışır ve $(U, s)$ maksimal değildir. Bu çelişki $U = X$ olduğunu gösterir.
3. $V \subseteq U$ açık ve $t \in \mathcal{F}''(V)$ olsun. Dizinin $V$'ye kısıtlaması tamdır ve $\mathcal{F}'|_V$ gevşektir. $V$ uzayı için ikinci madde gereğince görüntüsü $t$ olan bir $s \in \mathcal{F}(V)$ vardır. $\mathcal{F}$ gevşek olduğundan $s$, bir $s' \in \mathcal{F}(U)$'nun kısıtlamasıdır. $s'$'nün $\mathcal{F}''(U)$'daki görüntüsü $t$'ye kısıtlanır.
4. $X = \mathbb{C} \setminus \{0\}$ için $C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$ dönüşümü örten değildir. Demek ki ikinci madde gereğince $X$ üzerindeki $\underline{2 \pi i \mathbb{Z}}$ demeti gevşek değildir. Doğrudan: $V$, $X$'te ayrık iki diskin birleşimi olsun. $V$ üzerinde, bir disk üzerinde $0$, öteki üzerinde $2 \pi i$ olan kesit $X$'e genişlemez, çünkü $X$ bağlantılıdır ve üzerinde yerel sabit bir fonksiyon sabittir.
:::

::: solution exr:lrs-inverse-presheaf
1. Boş olmayan her $U \subseteq X$ için $f(U)$ görüntüsü $Y$'dir, dolayısıyla $P(U) = \mathcal{G}(Y) = \mathbb{Z}$'dir. $X$'in iki noktası, $X$'i örten ayrık açık kümelerdir. Bir demet için $P(X)$, iki kısıtlama izdüşümler olmak üzere, noktalar üzerindeki değerlerin $\mathbb{Z} \times \mathbb{Z}$ çarpımı olurdu. Ama $P(X) = \mathbb{Z}$'dir ve iki noktaya da kısıtlama birim dönüşümdür. Demek ki $(0, 1)$ ikilisi $P(X)$'ten gelmez.
2. $X = Y \setminus \{\eta\}$ kümesi kapalıdır. Açık kümeleri $\varnothing$, $\{a\}$, $\{b\}$ ve $X$'tir, çünkü $\{a\} = \{a, \eta\} \cap X$'tir. $Y$'nin $\{a\}$, $\{b\}$ ve $X$'i içeren en küçük açık kümeleri $\{a, \eta\}$, $\{b, \eta\}$ ve $Y$'dir. Üçü de bağlantılıdır, çünkü $Y$'nin boş olmayan iki açık kümesi $\eta$'da kesişir. Demek ki $P(\{a\}) = P(\{b\}) = P(X) = \mathbb{Z}$'dir ve birinci maddedeki gibi bu bir demet değildir. $a$ ve $b$ noktalarının $Y$'de ayrık açık komşulukları yoktur; $P$ bunu fark eder, ama $X$ üzerindeki $f^{-1}\mathcal{G} = \underline{\mathbb{Z}}$ demeti fark etmez.
3. Şimdi $f(U)$, $f(U)$'yu içeren en küçük açık kümedir, dolayısıyla $P(U) = \mathcal{G}(f(U))$'dur. $U = \bigcup_i U_i$ olsun. O zaman $f(U) = \bigcup_i f(U_i)$'dir ve $f$ birebir olduğundan $f(U_i \cap U_j) = f(U_i) \cap f(U_j)$'dir. Demek ki $P$'nin bu örtü için demet koşulu, $\mathcal{G}$'nin $f(U)$'nun $f(U_i)$'lerle örtüsü için demet koşuludur.
4. $P$'nin ve $f^{-1}\mathcal{G}$'nin sapları aynıdır ve $x$'teki sap $\mathcal{G}_{f(x)}$'tir. $P(U)$'nun bir elemanı $f^{-1}\mathcal{G}(U)$'da $0$'a gitsin. Bu eleman, $V \supseteq f(U)$ olan bir $t \in \mathcal{G}(V)$'den gelir ve filizleri bütün $x \in U$'lar için $t_{f(x)} = 0$'dır. Demek ki $V' = V \setminus \operatorname{supp} t$ açık kümesi $f(U)$'yu içerir ve @prop:lrs-support gereğince $t|_{V'} = 0$'dır. Bu yüzden $t$, $P(U)$ kolimitinde $0$ verir.
:::

::: solution exr:lrs-tensor
1. Bir ön demetin ve demetleştirmesinin sapları aynıdır (@thm:shv-sheafification). Demek ki sol taraf, $\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$ halkalarının $y$ çevresindeki açık $V$'ler üzerinden kolimitidir. $D$ bir halka olsun. @thm:tnsm-algebra gereğince bir $\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V) \to D$ homomorfizması, $\mathcal{A}(V)$ üzerinde uyuşan $\mathcal{B}(V) \to D$ ve $\mathcal{C}(V) \to D$ homomorfizmalarının bir ikilisiyle aynı şeydir. Kolimitten $D$'ye giden bir homomorfizma, bütün $V$'ler için böyle ikililerin, kısıtlamalarla uyumlu bir ailesidir. Bu, $\mathcal{A}_y$ üzerinde uyuşan $\mathcal{B}_y \to D$ ve $\mathcal{C}_y \to D$ homomorfizmalarının bir ikilisi, dolayısıyla bir $\mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y \to D$ homomorfizmasıdır. Demek ki iki halkanın her $D$ halkasına giden homomorfizmaları, doğal bir yolla, aynıdır ve bu halkalar izomorftur. İzomorfizma $b \otimes c$'nin filizini $b_y \otimes c_y$'ye gönderir.
2. $\mathcal{E} = \mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$ yazın. $b \mapsto b \otimes 1$ ve $c \mapsto 1 \otimes c$ kuralları, $\mathcal{A}$ üzerinde uyuşan $\mathcal{B} \to \mathcal{E}$ ve $\mathcal{C} \to \mathcal{E}$ halka demeti morfizmalarını verir. $f^{-1}$'i uygulayın. $f^{-1}\mathcal{A}$ üzerinde uyuşan $f^{-1}\mathcal{B} \to f^{-1}\mathcal{E}$ ve $f^{-1}\mathcal{C} \to f^{-1}\mathcal{E}$ morfizmalarını elde ederiz. @thm:tnsm-algebra gereğince bunlar her açık $U \subseteq X$ için şu halka homomorfizmasını verir:
$$ f^{-1}\mathcal{B}(U) \otimes_{f^{-1}\mathcal{A}(U)} f^{-1}\mathcal{C}(U) \to f^{-1}\mathcal{E}(U) , $$
ve bunlar kısıtlamalarla değişmelidir. Bu, bir ön demetten bir demete giden bir morfizmadır, dolayısıyla $f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$ demetleştirmesinden $f^{-1}\mathcal{E}$'ye bir morfizma verir. $X$ üzerinde birinci madde ve @eq:lrs-pullback-stalk gereğince $x$'teki saplar üzerindeki dönüşümü şudur:
$$ \mathcal{B}_{f(x)} \otimes_{\mathcal{A}_{f(x)}} \mathcal{C}_{f(x)} \to \mathcal{E}_{f(x)} , \qquad b_{f(x)} \otimes c_{f(x)} \mapsto (b \otimes c)_{f(x)} . $$
Bu, birinci maddenin $Y$ üzerinde $f(x)$ noktasında verdiği izomorfizmanın tersidir. Demek ki @thm:shv-stalks-iso gereğince morfizma bir izomorfizmadır.
:::

::: solution exr:lrs-gelfand
1. $h \mapsto h(x)$ dönüşümü, $C(X)$'ten $\mathbb{R}$ cisminin üzerine, çekirdeği $\mathfrak{n}_x$ olan bir homomorfizmadır. Demek ki $\mathfrak{n}_x$ bir maksimal idealdir (@thm:rquo-prime-maximal). Kompakt bir Hausdorff uzayı normaldir (@thm:sax-compact-normal). Demek ki $x \ne y$ için $h(x) = 0$ ve $h(y) = 1$ olan sürekli bir $h$ vardır (@thm:ury-urysohn) ve $\mathfrak{n}_x \ne \mathfrak{n}_y$'dir.

   $I$, hiçbir $\mathfrak{n}_x$'in içinde olmayan bir ideal olsun. Her $x \in X$ için $h_x(x) \ne 0$ olan bir $h_x \in I$ vardır ve $h_x$'in $x$ çevresindeki bir $W_x$ açık kümesi üzerinde sıfırı yoktur. Sonlu sayıda $W_{x_1}, \dots, W_{x_n}$ kümesi $X$'i örter. $h = h_{x_1}^2 + \dots + h_{x_n}^2$ fonksiyonu $I$'dadır ve her noktada pozitiftir. Demek ki $1/h$ süreklidir, $h$ tersinirdir ve $I = C(X)$'tir. Bu yüzden her $M$ maksimal ideali bir $\mathfrak{n}_x$'in içindedir ve o zaman $M = \mathfrak{n}_x$'tir.
2. $X_h$ kümeleri açıktır. $W$ açık ve $x \in W$ olsun. $X \setminus W$ ve $\{x\}$ kapalı kümeleri için Urysohn lemması gereğince, $X \setminus W$ üzerinde $h = 0$ ve $h(x) = 1$ olan sürekli bir $h$ vardır. Demek ki $x \in X_h \subseteq W$'dir. Bu yüzden $X_h$'ler bir tabandır. Halkanın diliyle, noktalar $M$ maksimal idealleridir ve $X_h$, $h \notin M$ olan $M$'lerin kümesidir. Demek ki halka kümeyi ve topolojisini belirler.
3. *Gerçek sayılar cismi.* Biricik $\sigma : \mathbb{R} \to \mathbb{R}$ halka homomorfizması birim dönüşümdür. $\mathbb{Q}$ üzerinde birim dönüşümdür. Bir $a > 0$ sayısı bir karedir ve $\sigma$ birebir olduğundan $\sigma(a) = \sigma(\sqrt{a})^2 > 0$'dır. Demek ki $\sigma$ sıralamayı korur. $\sigma(a) \ne a$ ise aralarındaki bir rasyonel sayı bir çelişki verir.

   $\varphi : C(Y) \to C(X)$ bir halka homomorfizması ve $x \in X$ olsun. O zaman $\chi(h) = \varphi(h)(x)$ bir $C(Y) \to \mathbb{R}$ halka homomorfizmasıdır. Sabitler üzerinde bir $\mathbb{R} \to \mathbb{R}$ halka homomorfizmasıdır, dolayısıyla orada birim dönüşümdür ve $\chi$ örtendir. Çekirdeği bir maksimal idealdir, dolayısıyla birinci madde gereğince yalnız bir $y \in Y$ için $\mathfrak{n}_y$'dir. $f(x) = y$ koyun. $h \in C(Y)$ için $h - h(y)$ fonksiyonu $\mathfrak{n}_y$'dedir, dolayısıyla $0 = \chi(h - h(y)) = \chi(h) - h(y)$'dir. Bu, $\varphi(h)(x) = h(f(x))$ der, dolayısıyla $\varphi(h) = h \circ f$'dir.

   $f$ dönüşümü süreklidir: $h \in C(Y)$ için $f^{-1}(Y_h)$ kümesi, $\varphi(h)(x) \ne 0$ olan $x$'lerin kümesidir; bu açıktır ve ikinci madde gereğince $Y_h$'ler bir tabandır. Dönüşüm biriciktir, çünkü $C(Y)$'deki fonksiyonlar $Y$'nin noktalarını ayırır. $\varphi$ bir izomorfizma ise $\varphi^{-1}$ sürekli bir $g : Y \to X$ dönüşümünden gelir. $g \circ f$ ve $f \circ g$ bileşkeleri $C(X)$ ve $C(Y)$'nin birim dönüşümlerini verir, dolayısıyla biriciklik gereğince birim dönüşümlerdir ve $f$ bir homeomorfizmadır.
4. $I \subseteq C(\mathbb{R})$, sınırlı bir aralığın dışında $0$ olan fonksiyonların kümesi olsun. Bu bir idealdir ve $1 \notin I$'dır. Zorn lemması gereğince bir $M$ maksimal idealinin içindedir. Her $x$ için $I$'da $h(x) = 1$ olan bir fonksiyon vardır, örneğin $h(t) = \max(0, 1 - \lvert t - x \rvert)$. Demek ki bütün $x$'ler için $M \ne \mathfrak{n}_x$'tir.
:::

::: solution exr:lrs-five-points
$11$ açık küme vardır. Program şu boyutları bulur:

| $W$ | $\mathcal{F}(W)$'nin boyutu |
| --- | --- |
| $\varnothing$ | $0$ |
| $\{d\}$, $\{e\}$ | $1$ |
| $\{d, e\}$ | $2$ |
| $U_{a_1}$, $U_{a_2}$, $U_{a_3}$ | $1$ |
| $U_{a_1} \cup U_{a_2}$, $U_{a_1} \cup U_{a_3}$ | $0$ |
| $U_{a_2} \cup U_{a_3}$ | $1$ |
| $X$ | $0$ |

*Elle.* $a_i$ noktalarını içermeyen bir $W$ kümesi hiçbir denklem vermez, dolayısıyla boyutu nokta sayısıdır. $W$, $a_i$'lerin bazılarını içersin. O zaman $d, e \in W$'dir. $a_i \in W$ için denklemler $s_d = s_{a_i}$ ve $s_e = q_i s_{a_i}$'dir. Demek ki bütün $s_{a_i}$'ler $z = s_d$'ye eşittir ve $a_i \in W$ olan her $i$ için $s_e = q_i z$'dir. Bu $q_i$'lerin hepsi eşitse $z$ serbesttir ve boyut $1$'dir. Bunların ikisi farklıysa $(q_i - q_j) z = 0$, $z = 0$ verir ve boyut $0$'dır. $1, 2, 2$ çarpanları için bu, tablodur.

$q_1 = q_2 = q_3 = q$ ise $e$'de $q^{-1}$ ile ve öteki noktalarda $1$ ile çarpma, $\mathcal{F}$'den $\underline{\mathbb{F}_5}$'e bir izomorfizmadır. Çarpanların en az ikisi farklıysa $\Gamma(X, \mathcal{F}) = 0$'dır. Bağlantılı $X$ uzayı üzerinde, sapları $1$ boyutlu olan bir sabit demetin global kesitlerinin boyutu $1$'dir. Demek ki $\mathcal{F}$, ancak ve ancak üç çarpan eşitse bir sabit demete izomorftur.
:::

::: solution exr:lrs-lean-field
$f : K \to R$, bir cisimden bir yerel halkaya giden bir halka homomorfizması ve $f(a)$ tersinir olsun. $R \ne 0$ olduğundan $0$ elemanı tersinir değildir, dolayısıyla $f(a) \ne 0$ ve $a \ne 0$'dır. Bu yüzden $a$, $K$ cisminin bir tersinir elemanıdır. @lem:lrs-local-hom gereğince $f$ yereldir.

$X$ bir yerel halkalı uzay ve $X \to (\{\ast\}, K)$ halkalı uzayların bir morfizması olsun. Her $x \in X$'teki sap üzerinde, bir cisimden bir yerel halkaya giden bir $K \to \mathcal{O}_{X,x}$ homomorfizması verir. Demek ki her zaman yerel halkalı uzayların bir morfizmasıdır.

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

theorem field_to_local {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f where
  map_nonunit a ha := by
    rcases eq_or_ne a 0 with rfl | h
    · rw [map_zero] at ha
      exact absurd ha not_isUnit_zero
    · exact h.isUnit
```
:::
