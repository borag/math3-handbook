---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/solutions.md
source_hash: "3405dbd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:shfc-opening

1. Form $y$'dir ve soldaki demet $\mathcal{O}(-1)$'dir. Global kesitlerin $k \to k$ dönüşümü birim dönüşümdür, dolayısıyla hiçbir şey eksik değildir: bir noktadaki her değer bir sabitin değeridir.
2. $\mathcal{O}$ ve $\mathcal{O}(-1)$ için, kesişim üzerindeki her $x^ay^b$ tek terimlisinde $a \geq 0$ ya da $b \geq 0$'dır, çünkü iki negatif üssün toplamı en çok $-2$'dir. Demek ki bölüm uzayı $0$'dır. $\mathcal{O}(-5)$ için, $a, b \leq -1$ ve $a + b = -5$ olan tek terimlilerde $a = -1, -2, -3, -4$'tür. Boyut $4$'tür.
3. $x \neq 0$ üzerinde $y^2$ formu $t^2$'dir ve $Z$ bu açık kümenin içindedir. Demek ki $\Gamma(Z, \mathcal{O}_Z) = k[t]/(t^2)$'dir ve boyutu $2$'dir. $X$ üzerindeki fonksiyonlar sabitlerdir, dolayısıyla $b = 0$ olan $a + bt$ kesitleri fonksiyonlardan gelir.
:::

::: answer chk:shfc-modules

1. $\mathcal{O}_X$, $R \to K$'dir; $j_!\mathcal{O}_U$, $0 \to K$'dir; $j_\ast\mathcal{O}_U$ ise birim dönüşüm olan $K \to K$'dir. Yalnızca sonuncusu gevşektir.
2. @prop:shfc-extension-zero önermesinin 3. maddesi gereğince grup $(i_!\mathcal{O}_V)(U)$'dur. $U$ üzerindeki bir kesit, $\mathcal{O}_V$'nin $U \cap V = \varnothing$ üzerindeki bir kesitidir. Demek ki grup $0$'dır.
3. Birinci yol: $\mathcal{F}$ üzerinde $n$ ile çarpma $0$'dır ve $H^i(X, \mathcal{F})$ üzerinde $n$ ile çarpmayı indükler. İkinci yol: $\mathcal{F}$, $\underline{\mathbb{Z}/n}$ sabit halka demeti üzerinde bir modüldür. Demek ki @thm:shfc-compare gereğince $H^i(X, \mathcal{F})$, bu demetin global kesitleri üzerinde bir modüldür ve bunlar $\mathbb{Z}/n$'yi içerir.
4. İspat, $\mathcal{O}_X$'in $j_!\mathcal{O}_U$ alt modülünden bir morfizmayı $\mathcal{O}_X$'e genişletir. Bu, $\mathcal{I}$'nin bütün $\mathcal{O}_X$-modülleri için injektif olduğunu kullanır. $\mathcal{I}$ yalnızca kuazi koherent demetler arasında injektif ise ispat uygulanmaz, çünkü $j_!\mathcal{O}_U$ kuazi koherent olmak zorunda değildir (@exr:shfc-stalks).
:::

::: answer chk:shfc-sequences

1. $i > 0$ için dönüşüm bir izomorfizmadır, çünkü yanındaki $H^i(X, \mathcal{F})$ ve $H^{i+1}(X, \mathcal{F})$ grupları $0$'dır. $i = 0$ için $H^1(X, \mathcal{F}) = 0$ olduğundan örtendir ve çekirdeği $H^0(X, \mathcal{F})$'dir.
2. Değerler $(\alpha, \alpha + \beta, \alpha - \beta, \beta)$'dır. $(0, 0, 0, 1)$ için $\alpha = 0$, $\beta = 1$ ve $\alpha + \beta = 0$ gerekirdi. Demek ki bu vektör bir değer vektörü değildir.
3. Filtrasyon $0 \subset (t^2) \subset (t) \subset \mathcal{O}_X$'tir. Her katman $k$ üzerinde bir boyutludur; tabanlar $t^2$, $t$ ve $1$'dir. $X_0 = \operatorname{Spec} k$ üzerinde her katman $\mathcal{O}_{X_0}$ demetidir.
:::

::: answer chk:shfc-noetherian

1. $r : A_s \to A_\eta$ kısıtlama olsun. $\mathcal{C}^0(\mathcal{F})$, $A_s \times A_\eta \to A_\eta$ izdüşümüdür. $\mathcal{F} \to \mathcal{C}^0(\mathcal{F})$'nin koçekirdeği $\eta$'da $0$'dır. $s$'de ise $(a, b) \mapsto b - r(a)$ ile $(A_s \times A_\eta)/\{(a, r(a))\} \cong A_\eta$'dır. Demek ki $\mathcal{Z}^1 = (A_\eta \to 0)$'dır, $\mathcal{C}^1(\mathcal{F}) = (A_\eta \to 0)$'dır ve sonraki bütün terimler $0$'dır. Çözülüm, ancak ve ancak $A_\eta = 0$ ise $\mathcal{C}^0(\mathcal{F})$ ile durur.
2. $\mathbb{N}$'nin noktalarından oluşan açık örtüsünün sonlu bir alt örtüsü yoktur. Bütün açık örtüler için olan ispat sonlu bir $A_0$ kümesiyle başlar ve burada böyle bir küme yoktur. Sonsuz sayıda küme üzerinden çarpım kolimitle değişmeli değildir.
3. Sonlu sayıda kesitin ürettiği alt demetler, kolimiti $\mathcal{F}$ olan filtreli bir sistem oluşturur. @thm:shfc-colimit gereğince $H^i(X, \mathcal{F})$ grubu, $H^i(X, \mathcal{F}') = 0$ gruplarının kolimitidir.
:::

::: answer chk:shfc-vanishing

1. $Z$ bir indirgenemez bileşen olsun. $Z$'nin $\varnothing$ ve $Z$'den başka bir kapalı alt kümesi olsaydı bu alt kümenin bir bileşeni uzunluğu $1$ olan bir zincir verirdi. Demek ki $Z$'nin kapalı alt kümeleri yalnızca $\varnothing$ ve $Z$'dir. Kesişimleri ikisinde de kapalı olduğundan iki farklı bileşen ayrıktır. Demek ki $X$, $Z$ açık kümelerinin sonlu bir ayrık birleşimidir ve her $Z$'de her noktanın $Z$ içindeki komşuluğu yalnızca $Z$'dir. Bunların her biri üzerinde $\Gamma$ bir saptır ve iki yandan tamdır (@ex:drvf-one-point). İki yandan tam funktörlerin sonlu bir toplamı iki yandan tamdır.
2. Jenerik noktadaki sap $\mathbb{Z}$'dir, dolayısıyla $d = 1$'dir. $1 \in \mathcal{R}(V)$ olan en büyük $V$, $X \setminus \{0, 1\}$'dir ve $Y = \{0, 1\}$'dir. $0$ ve $1$'deki saplar $2\mathbb{Z}$ ve $3\mathbb{Z}$ olduğundan $V$ daha büyük olamaz. İspat daha küçük bir $V$ ile de çalışır.
3. $\mathcal{R}$ çekirdeği dizinin solunda durur, dolayısıyla $H^i(X, \mathcal{F})$'den sonra $H^{i+1}(X, \mathcal{R})$ gelir. İddia $n$'nin üstündeki bütün dereceler içindir ve $i > n$ ise $i + 1 > n$'dir.
4. Çözülümün global kesitleri $\mathbb{Z} \to \mathbb{Z}^r$, $n \mapsto (n, \dots, n)$'dir. Demek ki $H^1 = \mathbb{Z}^r/\mathbb{Z} \cong \mathbb{Z}^{r-1}$'dir.
:::

::: answer chk:shfc-torsors

1. Aynı $\mathcal{T}$ demetini, yeni $t * f = t - f$ etkisiyle alın. O zaman $t_j = t_i * (-c_{ij})$'dir.
2. Boş olmayan her açık küme üzerinde $\underline{A}$'nın kesitleri $A$'dır. $U_i$'ler, açık örtünün, $t_i \in \mathcal{T}(U_i)$ olan boş olmayan kümeleri olsun ve bir $0$ indisini sabitleyin. $U_0 \cap U_i \neq \varnothing$ üzerinde $t_i - t_0 = a_i \in A$'dır. $t_i$ yerine $t_i - a_i$ koyun. Şimdi $U_0 \cap U_i$ üzerinde $t_i = t_0$'dır. $U_i \cap U_j$ üzerinde $t_j - t_i$ farkı bir sabittir ve boş olmayan $U_0 \cap U_i \cap U_j$ üzerinde $0$'dır. Demek ki $t_i$'ler bir global kesite yapışır.
3. $X = \operatorname{Spec} A$ olsun. $A/I$'nın bir tersinir elemanının ve onun tersinin $u$ ve $v$ kaldırmaları $uv \in 1 + I$'yı sağlar ve bunlar tersinir elemanlardır. Demek ki her tersinir eleman kaldırılır ve $H^1(X, \mathcal{I}) \to \operatorname{Pic} X$ birebirdir.
4. Diziyi $\mathcal{O} \to \mathcal{O}_Z$, $1 \mapsto (1, 0)$ boyunca geri çekin. $\mathcal{E}$ demetinin kesitleri, $0 \in V$ ise $g(0) = a(0)$ ve $\infty \in V$ ise $g(\infty) = 0$ olan $(g, a) \in \mathcal{O}(V)^2$'lerdir. $\mathcal{O}$'ya dönüşüm $(g, a) \mapsto a$'dır ve $h \in \mathcal{O}(-2)(V)$, $(xyh, 0)$'a gider. @eq:shfc-two-points dizisinin ortasına giden $(g, a) \mapsto g$ morfizması $1 \mapsto (1, 0)$'ın üzerindedir. Demek ki sınıf $\delta((1, 0))$'dır.
:::

::: answer chk:shfc-direct-images

1. $\mathcal{F}$ demeti bir $A$ grubudur. O zaman $j_\ast\mathcal{F}$, $A \to A$ birim dönüşümüdür. $R^ij_\ast\mathcal{F}$'nin $s$'deki sapı $i > 0$ için $H^i(\{\eta\}, A) = 0$'dır ve $\eta$'daki sapı aynı gruptur. Demek ki $i > 0$ için $R^ij_\ast\mathcal{F} = 0$'dır.
2. $\mathcal{F} \to \mathcal{G}^\bullet$ gevşek modüllerle bir çözülüm olsun. Öteki kohomoloji demetleri $R^if_\ast\mathcal{F} = 0$ olduğundan $f_\ast\mathcal{G}^\bullet$ kompleksi $f_\ast\mathcal{F}$'nin bir çözülümüdür. Terimleri gevşektir. Demek ki $R^ig_\ast(f_\ast\mathcal{F})$, $g_\ast f_\ast\mathcal{G}^\bullet = (gf)_\ast\mathcal{G}^\bullet$'nin kohomolojisidir ve bu, $R^i(gf)_\ast\mathcal{F}$'dir.
3. $X$'in boş olmayan bir $W$ açık kümesi, $U$'da olmayan en çok bir nokta içerir. Demek ki $H^1(W, j_!\underline{\mathbb{Z}}_U)$, $\mathbb{Z} \to \mathbb{Z}$'nin ya da $\mathbb{Z} \to 0$'ın koçekirdeğidir ve $0$'dır. Buradan iki grubun da $0$ olduğu çıkar.
:::

## Alıştırmalar

::: solution exr:shfc-double-points
$x \neq 0$ üzerinde $t = y/x$ ile denklem $t^2 = 0$, $y \neq 0$ üzerinde $u = x/y$ ile $u^2 = 0$'dır. Demek ki $\Gamma(Z, \mathcal{O}_Z) = k[t]/(t^2) \times k[u]/(u^2)$'nin boyutu $4$'tür. Derecesi $d < 4$ olan ve $Z$ üzerinde $0$ olan bir form $x^2y^2$ ile bölünür, dolayısıyla $0$'dır. Derecesi $d$ olan formların boyutu $d + 1$'dir ve bunlarda $3 - d$ boyut eksiktir: $3$, $2$, $1$ ve $0$.

Bir kesiti $(a + bt, a' + b'u)$ olarak yazın. Bir $c$ sabiti $(c, c)$'yi verir, dolayısıyla $d = 0$ için koşullar $b = 0$, $b' = 0$ ve $a = a'$'dür. $d = 1$ için tabanlar $x$ ve $y$'dir. Bir $\alpha x + \beta y$ formu, birinci açık küme üzerinde $x$ tabanında $\alpha + \beta t$, ikinci açık küme üzerinde $y$ tabanında $\alpha u + \beta$'dır. Demek ki $d = 1$ için koşullar $a = b'$ ve $b = a'$'dür. Sayımın söylediği gibi, $3$ ve $2$ koşul vardır.
:::

::: solution exr:shfc-stalks
Orijindeki saplar $0$, $k[t]_{(t)}$ ve $K = k(t)$'dir. Sonuncusu için $V$, orijini içeren bir açık küme olsun. O zaman $(j_\ast\mathcal{O}_U)(V) = \mathcal{O}(V \setminus \{0\})$'dır ve her rasyonel fonksiyon, küçük bir $V$ için $V \setminus \{0\}$ üzerinde düzenlidir.

Global kesitler $0$, $k[t]$ ve $k[t, t^{-1}]$'dir. Birincisi için: bir kesit, $U$'daki desteği $X$'te kapalı olan bir $f \in k[t, t^{-1}]$ fonksiyonudur. $f \neq 0$ ise, $U$ bir tamlık şeması olduğundan, filizi $U$'nun her noktasında sıfırdan farklıdır. Demek ki desteği $U$'dur ve bu, $X$'te kapalı değildir.

$\mathcal{O}_X$ kuazi koherenttir; $U$ ve $X$ afin olduğundan @thm:qcoh-direct-image gereğince $j_\ast\mathcal{O}_U$ da öyledir. $j_!\mathcal{O}_U$ demeti $0$ değildir, ama $0$ dışında global kesiti yoktur. Bir afin şema üzerinde bu özelliği taşıyan bir kuazi koherent demet $0$'dır (@thm:qcoh-affine). Demek ki kuazi koherent değildir.
:::

::: solution exr:shfc-flasque
$\underline{\mathbb{Z}}$ ve $\underline{K}$, bir indirgenemez uzay üzerinde sabit demetlerdir, dolayısıyla gevşektirler. $\mathcal{O}_X$ gevşek değildir, çünkü $t^{-1} \in \mathcal{O}_X(U)$ bir polinomun kısıtlaması değildir. $j_!\underline{\mathbb{Z}}_U$ demeti de gevşek değildir. $U$ üzerindeki kesitleri $\mathbb{Z}$'dir ve global kesitleri, orijindeki değeri $0$ olan $n$ tam sayılarıdır, dolayısıyla $0$'dır.

$0 \to j_!\underline{\mathbb{Z}}_U \to \underline{\mathbb{Z}} \to i_\ast\underline{\mathbb{Z}}_{\{0\}} \to 0$ dizisi bir gevşek çözülümdür. Global kesitleri $\mathbb{Z} \to \mathbb{Z}$ birim dönüşümüdür. Demek ki her $i \geq 0$ için $H^i(X, j_!\underline{\mathbb{Z}}_U) = 0$'dır.
:::

::: solution exr:shfc-skyscraper
$x_\ast A$'nın $V$ üzerindeki kesitleri $A$ ya da $0$'dır. $X$'ten $V$'ye kısıtlama, $A$'nın birim dönüşümü ya da $A \to 0$ dönüşümüdür. Demek ki $x_\ast A$ gevşektir, $H^0(X, x_\ast A) = A$'dır ve $i > 0$ için $H^i(X, x_\ast A) = 0$'dır. Jenerik nokta $\mathbb{P}^1_k$'nin boş olmayan her açık kümesindedir. Demek ki $x_\ast A$'nın bunların her biri üzerindeki kesitleri $A$'dır ve $x_\ast A$, $\underline{A}$ sabit demetidir.
:::

::: solution exr:shfc-restriction
@exr:shfc-adjoint alıştırmasının 2. maddesi gereğince $\mathcal{F} \mapsto \operatorname{Hom}_{\mathcal{O}_U}(\mathcal{F}, \mathcal{I}|_U)$ funktörü, $\mathcal{F} \mapsto \operatorname{Hom}_{\mathcal{O}_X}(j_!\mathcal{F}, \mathcal{I})$ funktörüne izomorftur. Bu, iki yandan tam $j_!$ funktörü ile iki yandan tam $\operatorname{Hom}_{\mathcal{O}_X}(-, \mathcal{I})$ funktörünün bileşkesidir. Demek ki iki yandan tamdır ve $\mathcal{I}|_U$ injektiftir.
:::

::: solution exr:shfc-connecting
$\mathcal{L}_1 = j_!(\mathbb{F}_2)_U$ ve $\mathcal{L}_2 = i_\ast(\mathbb{F}_2)_Y$ olsun. @ex:shfc-sharp örneğindeki gibi, $\mathbb{Z}$ yerine $\mathbb{F}_2$ ile, $H^0$ ve $H^1$'in boyutları $\mathcal{L}_1$ için $0$ ve $1$'dir. $\mathcal{L}_2$ için $2$ ve $0$'dır. Lemmanın üst sınırı $H^0$ için $2$, $H^1$ için $1$'dir.

$\mathcal{L}_1 \oplus \mathcal{L}_2$ toplamının bağlantı dönüşümü $0$'dır ve boyutları olan $2$ ve $1$ üst sınıra ulaşır. $\underline{\mathbb{F}_2}$ sabit demetinin katmanları aynıdır. Bağlantı dönüşümü olan $\mathbb{F}_2^2 \to H^1(X, \mathcal{L}_1) = \mathbb{F}_2^2/\mathbb{F}_2$ bölüm dönüşümüdür ve $0$ değildir. $\underline{\mathbb{F}_2}$'nin boyutları $1$ ve $0$'dır. Rankı $1$ olan bağlantı dönüşümü iki derecenin her birinde bir boyutu götürmüştür.
:::

::: solution exr:shfc-adjoint

1. $j_!\mathcal{F}$'nin sapları $U$ üzerinde $\mathcal{F}$'ninkiler, $U$'nun dışında $0$'dır. Demetlerin bir dizisi, sapları tam olduğunda tamdır. Demek ki $j_!$ iki yandan tamdır.
2. $P$'ye eşlik eden demetten $\mathcal{G}$ demetine bir morfizma, ön demetlerin bir $P \to \mathcal{G}$ morfizmasıdır. $V \not\subseteq U$ için $0 \to \mathcal{G}(V)$'dir; seçim de koşul da yoktur. $V \subseteq U$ için, kısıtlamalarla değişmeli olan doğrusal $\mathcal{F}(V) \to \mathcal{G}(V)$ dönüşümlerinin bir ailesidir. Bu, bir $\mathcal{F} \to \mathcal{G}|_U$ morfizmasıdır. Birebir örten dönüşüm, morfizmaların $U$'ya kısıtlanmasıdır, dolayısıyla doğaldır.
3. $\operatorname{Ext}^i_{\mathcal{O}_X}(j_!\mathcal{O}_U, -)$ grupları, $\mathcal{G} \mapsto \operatorname{Hom}(j_!\mathcal{O}_U, \mathcal{G}) = \Gamma(U, \mathcal{G}|_U)$'nun türetilmiş funktörleridir. $U$'ya kısıtlama iki yandan tamdır ve injektif modülleri injektif modüllere gönderir (@exr:shfc-restriction). @prop:drvf-exact-composite gereğince türetilmiş funktörler $H^i(U, \mathcal{G}|_U)$'dur.
:::

::: solution exr:shfc-disjoint
$\mathcal{F} \to \mathcal{G}^\bullet$ bir gevşek çözülüm olsun. $\mathcal{G}^n|_{X_a}$ kısıtlamaları gevşektir ve $\mathcal{F}|_{X_a}$'nın bir çözülümünü oluştururlar. Ayrık $X_a$ kümelerinden oluşan açık örtü için demet koşulu $\mathcal{G}^n(X) = \prod_a \mathcal{G}^n(X_a)$ verir. Grupların tam dizilerinin bir çarpımı tamdır, dolayısıyla kohomoloji almak çarpımla değişmelidir. Buradan $H^i(X, \mathcal{F}) = \prod_a H^i(\mathcal{G}^\bullet(X_a)) = \prod_a H^i(X_a, \mathcal{F})$ çıkar.
:::

::: solution exr:shfc-direct-sum
$X$, $n \in \mathbb{N}$ için, dört noktalı uzayın $X_n$ kopyalarının ayrık birleşimi olsun. Her $X_n$ açık ve kapalıdır. $\mathcal{F}_n$, $X_n$ üzerinde $\underline{\mathbb{Z}}$, öteki kopyalar üzerinde $0$ olsun. @exr:shfc-disjoint gereğince $H^1(X, \mathcal{F}_n) = H^1(X_n, \mathbb{Z}) = \mathbb{Z}$'dir.

$\bigoplus_n \mathcal{F}_n$ demeti her $X_n$ üzerinde $\underline{\mathbb{Z}}$'dir. Demek ki $X$ üzerinde sabit demettir ve $H^1(X, \bigoplus_n \mathcal{F}_n) = \prod_n \mathbb{Z}$'dir. Dönüşüm, $\bigoplus_n \mathbb{Z}$'nin $\prod_n \mathbb{Z}$ içindeki içermesidir. $(1, 1, 1, \dots)$ ailesi görüntüsünde değildir. $X$ uzayı kuazi kompakt değildir, dolayısıyla Noether değildir ve @thm:shfc-colimit uygulanmaz.
:::

::: solution exr:shfc-constant

1. $Z_1, \dots, Z_r$ bileşenleri ikişer ikişer ayrık olsun. Sonlu sayıda oldukları için her $Z_a$ açıktır. $U \subseteq X$ açık kümesi için $\underline{\mathbb{Z}}(U)$, $\mathbb{Z}$ ya da $0$ olan $\underline{\mathbb{Z}}(U \cap Z_a)$ gruplarının çarpımıdır. $X$'ten kısıtlama her çarpanda örtendir, dolayısıyla $\underline{\mathbb{Z}}$ gevşektir.

   Şimdi $P \in Z_1 \cap Z_2$ olsun. $U_1 = X \setminus \bigcup_{a \neq 1} Z_a$ ve $U_2 = X \setminus \bigcup_{a \neq 2} Z_a$ kümeleri açıktır ve boş değildir. $Z_1$'in ve $Z_2$'nin içindedirler ve $U_1 \cap U_2 = \varnothing$'dir. $s$, $U_1$ üzerinde $0$, $U_2$ üzerinde $1$ olsun. $s$'nin $X$'e bir genişlemesi, bağlantılı $Z_1$ ve $Z_2$ kümeleri üzerinde, $0$ ve $1$ değerleriyle, sabit olurdu. $P$'de bu olanaksızdır. Demek ki $\underline{\mathbb{Z}}$ gevşek değildir.
2. $X = Z_1 \cup Z_2$ ve $Z_1 \cap Z_2 = \{P\}$ olsun. $Z_1$, $Z_2$ ve $\{P\}$'nin $H^i$ grupları $i > 0$ için $0$'dır. @prop:drvf-mayer-vietoris-closed önermesinin dizisi $i \geq 2$ için $H^i(X, \mathbb{Z}) = 0$ verir ve $H^1(X, \mathbb{Z})$, $\mathbb{Z}^2 \to \mathbb{Z}$, $(a, b) \mapsto a - b$'nin koçekirdeğidir. Bu dönüşüm örtendir, dolayısıyla $H^1(X, \mathbb{Z}) = 0$'dır. $Z_1$ ve $Z_2$ farklı bileşenler ise 1. madde gereğince demet gevşek değildir.
:::

::: solution exr:shfc-baer

1. Bir ikilinin sınıfı için $[t, t']$ yazın ve $[t, t'] + f = [t + f, t'] = [t, t' + f]$ olsun. $V$, üzerinde $\mathcal{T}$ ve $\mathcal{T}'$'nün $t$ ve $t'$ kesitleri olan bir açık küme olsun. $V$ üzerindeki her kesit yerel olarak $[t + g, t' + g'] = [t, t'] + (g + g')$'dür. $[t, t'] + f = [t, t']$ ise bir $h$ için $(t + f, t') = (t + h, t' - h)$'dir. Demek ki $h = 0$ ve $f = 0$'dır. Buradan, iki kesitin farkının yerel olarak var ve biricik olduğu çıkar ve yapıştırmayla bu, her açık küme üzerinde geçerlidir. 2\. koşul, ortak bir açık örtü üzerinde geçerlidir.

   $t_i$ ve $t'_i$, ortak bir $(U_i)$ açık örtüsü üzerinde, koçevrimleri $c$ ve $c'$ olan kesitler olsun. O zaman $[t_j, t'_j] = [t_i + c_{ij}, t'_i + c'_{ij}] = [t_i, t'_i] + c_{ij} + c'_{ij}$'dir. @thm:shfc-torsors teoreminin 2. maddesi gereğince sınıf, toplamdır.
2. $\mathcal{E}$ ve $\mathcal{E}'$ ortadaki terimler, $\mathcal{T}$ ve $\mathcal{T}'$ bunların $1$ üzerindeki kesitlerinin torsorları olsun. Baer toplamında $1$ üzerindeki kesitler yerel olarak, $(e, e') \sim (e + f, e' - f)$ bağıntısına göre $(e, e') \in \mathcal{T} \times \mathcal{T}'$ ikililerinin sınıflarıdır. Bu, $\mathcal{T} + \mathcal{T}'$'dür. Bir $\xi$ genişlemesinin $1$ üzerindeki kesitlerinin demeti, $1$'in kaldırmalarının torsorudur, dolayısıyla @thm:shfc-torsors gereğince sınıfı $\delta_\xi(1)$'dir. Şimdi 1. madde formülü verir.
:::

::: solution exr:shfc-two-components

1. @exr:shfc-disjoint gereğince $H^i(C, \mathbb{Z}) = H^i(C_1, \mathbb{Z}) \oplus H^i(C_2, \mathbb{Z})$'dir. $C_1$ ve $C_2$ indirgenemez olduğundan bu, $i = 0$ için $\mathbb{Z}^2$, $i > 0$ için $0$'dır. Tek bir noktaya bir dönüşüm için $R^q$, $H^q(C, -)$'dir ve bir noktanın yüksek kohomolojisi yoktur. Demek ki alt köşenin beş grubunun hepsi $0$'dır.
2. $f$ dönüşümü her $C_a$ üzerinde uzayların bir kapalı daldırmasıdır. Bir $f^{-1}(V)$ kümesi $C_a \cap V$'lerin ayrık birleşimidir, dolayısıyla $R^qf_\ast$, iki içermenin yüksek direkt görüntülerinin toplamıdır. @prop:shfc-direct-image gereğince bunlar $q > 0$ için $0$'dır. @cor:shfc-leray gereğince $H^1(X, f_\ast\underline{\mathbb{Z}}) = H^1(C, \mathbb{Z}) = 0$'dır ve beş grubun hepsi yine $0$'dır.

   $f_\ast\underline{\mathbb{Z}}$'nin sapı $P$ ve $Q$'da $\mathbb{Z}^2$, öteki noktalarda $\mathbb{Z}$'dir. Demek ki $\mathcal{Q}$, $P$ ve $Q$'daki iki $\mathbb{Z}$ gökdelen demetinin toplamıdır; burada iki değerin $b - a$ farkını kullanırız. Global kesitler ve birinci gruplar şunlardır:
$$ 0 \to \mathbb{Z} \to \mathbb{Z}^2 \xrightarrow{\ (a, b) \mapsto (b - a,\ b - a)\ } \mathbb{Z}^2 \to H^1(X, \mathbb{Z}) \to 0 . $$
   Demek ki $H^1(X, \mathbb{Z}) = \mathbb{Z}$'dir.
:::

::: solution exr:shfc-affine-picard

1. Bir afin şema üzerinde bir tersinir demet, bir $P$ tersinir modülü, yani rankı $1$ olan yerel serbest bir modül için $\widetilde{P}$'dir (@thm:qcoh-affine, @prop:lbd-inverse).

   *Birebir.* $P/IP \cong A/I$ olsun ve $e \in P$ bir üretecin kaldırması olsun. O zaman $P = Ae + IP$'dir. Bunu bir kez daha yerine koyarız ve $I^2 = 0$ olduğundan $P = Ae + I(Ae + IP) = Ae$ elde ederiz. Demek ki $A \to P$, $a \mapsto ae$ örtendir. Bir asal idealdeki yerelleştirmede $P$, rankı $1$ olan bir serbest modüldür ve dönüşüm, $A_{\mathfrak{p}}$'yi üreten bir elemanla, dolayısıyla bir tersinir elemanla çarpmadır. Buradan $A \cong P$ çıkar. Picard gruplarının dönüşümü bir homomorfizmadır, dolayısıyla birebirdir.

   *Örten.* $\bar{P}$, $\bar{A} = A/I$ üzerinde bir tersinir modül olsun. Sonlu sunumlu ve yerel serbesttir, dolayısıyla projektiftir (@prop:flt-projective). @thm:proj-idempotent gereğince, idempotent bir $\bar{e} \in M_n(\bar{A})$ matrisinin $\bar{A}^n\bar{e}$ görüntüsüdür. Elemanları $I$'da olan matrisler, $M_n(A)$'nın, karesi $0$ olan bir idealini oluşturur. @thm:jrad-lifting-idempotents gereğince $\bar{e}$'nin üzerinde idempotent bir $e \in M_n(A)$ vardır. $P = A^ne$ olsun. $P$ sonlu üretilmiş ve projektiftir ve $P/IP = \bar{P}$'dir. $A$'nın her $\mathfrak{p}$ asal ideali $I$'yı içerir. $P_{\mathfrak{p}}$ modülü bir $r$ rankıyla serbesttir (@prop:jrad-local-free) ve $I$ modülünde, sıfır olmayan bir halka üzerinde rankı $1$'dir. Demek ki $r = 1$'dir. @prop:flt-projective gereğince $P$ yerel serbesttir ve rankı her yerde $1$'dir. Demek ki $\widetilde{P}$ tersinirdir ve verilen demete kısıtlanır.
2. $(r, m)(r', m') = (rr', rm' + r'm)$ çarpımıyla $B = R \oplus M$ ve $I = M$ olsun. O zaman $I^2 = 0$ ve $B/I = R$'dir. $X = \operatorname{Spec} B$ için @eq:shfc-thickening-picard dizisinde $\mathcal{I}$ ideal demeti, $\operatorname{Spec} R$ uzayı üzerinde $\widetilde{M}$'dir. $R$'nin bir $r$ tersinir elemanı $(r, 0)$ tersinir elemanına kaldırılır, dolayısıyla $H^1(X, \mathcal{I}) \to \operatorname{Pic} B$ birebirdir. Görüntüsü $\operatorname{Pic} B \to \operatorname{Pic} R$'nin çekirdeğidir ve bu, 1. madde gereğince $0$'dır. Demek ki $H^1(\operatorname{Spec} R, \widetilde{M}) = 0$'dır.
:::

::: solution exr:shfc-four-points

1. Bir $x$ noktasındaki sap, $x$'i içeren en küçük açık küme üzerindeki kesitlerin grubudur. $a$ ve $b$'nin açık kümeleri tek noktalardır; $c$ ve $d$'ninkiler $a$ ve $b$'yi içerir. Demek ki kısıtlamalar bu dört matristir ve hiçbir üç nokta bir zincir oluşturmadığından bunlar üzerinde koşul yoktur. $U_c$ ve $U_d$ kümeleri $X$'i örter, pozitif derecelerde kohomolojileri yoktur ve $U_c \cap U_d = \{a, b\}$ ayrıktır. @thm:drvf-mayer-vietoris gereğince $H^0$ ve $H^1$, şu dönüşümün çekirdeği ve koçekirdeğidir:
$$ F_c \oplus F_d \to F_a \oplus F_b , \qquad (u, v) \mapsto (r_{ca}u - r_{da}v,\ r_{cb}u - r_{db}v) , $$
   ve $i \geq 2$ için $H^i = 0$'dır. Bir matrisin çekirdeğinin ve koçekirdeğinin boyutlarının farkı ifadedeki gibidir.
2. $F_c$, $F_d$ uzaylarının $m$ tanesi ve $F_a$, $F_b$ uzaylarının $l$ tanesi $\mathbb{F}_2$ olsun. $\binom{2}{m}\binom{2}{l}$ seçim ve $2^{ml}$ dönüşüm ailesi vardır. Toplam, $m = 0$, $1$, $2$ için $4 + 18 + 25 = 47$'dir. Program Mayer-Vietoris dizisini kullanmaz. Godement çözülümünün ilk adımı olan $0 \to \mathcal{F} \to \mathcal{C}^0(\mathcal{F}) \to \mathcal{Z}^1 \to 0$'ı alır. O zaman $i \geq 2$ için $H^i(X, \mathcal{F}) = H^{i-1}(X, \mathcal{Z}^1)$'dir ve $H^1(X, \mathcal{F})$ global kesitlerin dönüşümünün koçekirdeğidir.

```go file=examples/G14/finitespace/finitespace.go region=cohomology
h := make([]int, top+1)
h[0] = s.Sections()
if top == 0 {
    return h
}
next := s.Next()
stalks := 0 // the dimension of the sections of C^0(F), the product of all stalks
for _, d := range s.Dim {
    stalks += d
}
shifted := next.Cohomology(top - 1)
h[1] = h[0] - stalks + shifted[0]
copy(h[2:], shifted[1:])
return h
```

   $\mathcal{Z}^1$'in $x$'teki sapı, $(v_y) \mapsto (v_y - r_{xy}v_x)$ ile, $U_x$'teki $y \neq x$'ler üzerinden $F_y$'lerin çarpımıdır. Sayılar şunlardır:

| $\dim H^0$ | $\dim H^1 = 0$ | $\dim H^1 = 1$ | $\dim H^1 = 2$ |
| --- | --- | --- | --- |
| $0$ | $11$ | $8$ | $1$ |
| $1$ | $8$ | $13$ | $2$ |
| $2$ | $1$ | $2$ | $1$ |

   Tablodaki sayıların toplamı $47$'dir. Elle: $\dim H^1 = 2$ için $F_a = F_b = \mathbb{F}_2$ ve bütün dönüşümlerin $0$ olması gerekir. O zaman $F_c$ ve $F_d$ uzayları serbestçe seçilir ve bu, $\dim H^0 = 0$, $1$ ve $2$ olan $1$, $2$ ve $1$ demet verir. Bu, son sütundur.
:::

::: solution exr:shfc-products

1. $\prod_a \mathcal{F}_a(X) \to \prod_a \mathcal{F}_a(U)$ kısıtlaması örten dönüşümlerin bir çarpımıdır, dolayısıyla örtendir.
2. Her $\mathcal{F}_a$'yı, bölüm demeti $\mathcal{Q}_a$ olan bir $\mathcal{I}_a$ gevşek demetine gömün. 1\. madde gereğince $\mathcal{I} = \prod_a \mathcal{I}_a$ gevşektir. $\mathcal{Q} = \mathcal{I}/\mathcal{F}$ olsun. $\mathcal{T} = \mathcal{T}_q$, bir $(U_i)$ açık örtüsü üzerinde $q \in \mathcal{Q}(X)$'in $g_i = (g_{i,a})_a$ kaldırmaları olan bir $\mathcal{F}$-torsoru ve $q_a$, $q$'nun $\mathcal{Q}_a(X)$'teki görüntüsü olsun. Doğallık gereğince $c(\mathcal{T})$'nin $H^1(X, \mathcal{F}_a)$'daki görüntüsü $\delta(q_a)$'dır. Bu, koçevrimi $(g_{j,a} - g_{i,a})$ olan $\mathcal{T}_{q_a}$ torsorunun sınıfıdır. Demek ki dönüşüm bir koçevrimi, bileşenlerinin ailesine gönderir.

   *Birebir.* Bütün $\mathcal{T}_{q_a}$'ların, $q_a$'nın üzerinde $y_a \in \mathcal{I}_a(X)$ global kesitleri olsun. O zaman $g_i - (y_a)_a$, $\mathcal{I}$'nin $U_i$ üzerindeki, bütün bileşenleri $\mathcal{F}_a$'da olan bir kesitidir, dolayısıyla $\mathcal{F}(U_i)$'dedir. Buradan $(y_a)_a$'nın $q$'nun bir kaldırması ve $\mathcal{T}$'nin aşikâr olduğu çıkar.

   *Görüntü.* Bağlantı dönüşümleri bir $U$ açık kümesine kısıtlamayla değişmelidir, dolayısıyla $c(\mathcal{T}|_U) = c(\mathcal{T})|_U$'dur. Sınıflar $\mathcal{T}$'den geliyorsa $\mathcal{T}$ için bir açık örtünün her $U_i$'si üzerinde $0$'dırlar. Tersine $\alpha_a$ sınıfları, bir ve aynı açık örtünün her kümesi üzerinde $0$ olsun. @thm:shfc-torsors gereğince bunlar, bu açık örtü üzerindeki $c_a$ koçevrimlerinin sınıflarıdır. $(c_a)_a$ ailesi $\mathcal{F}$'nin bir koçevrimidir ve torsorunun görüntüsü $(\alpha_a)_a$'dır.
3. $X$, bir $\infty$ noktası ile $n \in \mathbb{N}$ için dört noktalı uzayın $X_n$ kopyalarının birleşimi olsun. Bir $U$ alt kümesi, bütün $U \cap X_n$'ler açık ise ve, $\infty \in U$ durumunda, bütün büyük $n$'ler için $X_n$'yi içeriyorsa açıktır. Her $X_n$ açık ve kapalıdır. $\mathcal{F}_n$, $X_n$ üzerinde $\underline{\mathbb{Z}}$, başka yerlerde $0$ olsun ve $\alpha_n$, $H^1(X, \mathcal{F}_n) = H^1(X_n, \mathbb{Z}) = \mathbb{Z}$'nin bir üreteci olsun. $\infty$'u içeren bir açık küme en az bir $X_n$'yi içerir ve orada $\alpha_n$, $0$ değildir. Demek ki hiçbir açık örtü bütün $\alpha_n$'leri sıfırlamaz ve $(\alpha_n)$ görüntüde değildir.

   $\mathcal{I}_n = \mathcal{C}^0(\mathcal{F}_n)$ ve $\mathcal{Q}_n = \mathcal{I}_n/\mathcal{F}_n$ olsun. $\prod_n \mathcal{I}_n$ çarpımı 1. madde gereğince gevşektir. $0 \to \mathcal{F}_n \to \mathcal{I}_n \to \mathcal{Q}_n \to 0$ dizilerinin çarpımı tam olsaydı $H^1(X, \prod_n \mathcal{F}_n)$'yi $H^1(X, \mathcal{F}_n)$ gruplarının çarpımı olarak verirdi ve dönüşüm örten olurdu. Demek ki dizilerin bu çarpımı tam değildir. Her $X_m$ üzerinde yalnızca bir çarpan sıfırdan farklıdır, dolayısıyla kusur $\infty$'un sapındadır; orada $\prod_n \mathcal{I}_n \to \prod_n \mathcal{Q}_n$ örten değildir.
:::

::: solution exr:shfc-chain
*Boyut.* Sonlu bir uzayda kapalı bir küme, noktalarının kapanışlarının sonlu birleşimidir. Demek ki indirgenemez kapalı bir küme bir noktanın kapanışıdır. Bir $y$ noktası, $x$, $y$'yi içeren en küçük açık kümede olduğunda $x$'in kapanışındadır. Demek ki $a_m$'nin kapanışı, $a_m$ ile birlikte $l > m$ olan bütün $a_l$, $b_l$'lerdir ve aynısı $b_m$ için geçerlidir. Kapanışların kesin artan bir zincirinde $m$ indisi her adımda değişir. Demek ki bir zincirin en çok $n + 1$ üyesi vardır ve $a_n, a_{n-1}, \dots, a_0$'ın kapanışları böyle bir zincirdir. Boyut $n$'dir.

*Kohomoloji.* $a_n$'nin $U$ ve $b_n$'nin $V$ açık kümesi $S_n$'yi örter ve $U \cap V = S_{n-1}$'dir. $U$'da $a_n$ noktasının komşuluğu yalnızca $U$'dur, dolayısıyla $U$ ve $V$'nin pozitif derecelerde kohomolojisi yoktur ve $H^0 = \mathbb{Z}$'dir. $S_1$ uzayı, @ex:drvf-finite-circle örneğinin dört noktalı çemberidir; orada $H^0$ ve $H^1$, $\mathbb{Z}$, ötekiler $0$'dır. $n \geq 2$ olsun ve iddiayı $S_{n-1}$ için varsayın. Mayer-Vietoris dizisi şöyle başlar:
$$ 0 \to H^0(S_n, \mathbb{Z}) \to \mathbb{Z}^2 \xrightarrow{\ (a, b) \mapsto a - b\ } \mathbb{Z} \to H^1(S_n, \mathbb{Z}) \to 0 . $$
Demek ki $H^0(S_n, \mathbb{Z}) = \mathbb{Z}$ ve $H^1(S_n, \mathbb{Z}) = 0$'dır. $i \geq 2$ için dizi $H^i(S_n, \mathbb{Z}) \cong H^{i-1}(S_{n-1}, \mathbb{Z})$ verir. Bu, $i = n$ için $\mathbb{Z}$, öteki $i \geq 2$'ler için $0$'dır. Demek ki her $n \geq 1$ için @thm:shfc-vanishing teoreminin sınırına, $2n + 2$ noktalı bir uzay üzerindeki bir sabit demet ulaşır.
:::

::: solution exr:shfc-injective-dimension
Bu alıştırma bize aittir. $X$'in bir kapalı alt kümesi, $X$ ya da kapalı noktaların sonlu bir kümesidir. Demek ki boş olmayan bir $W$ açık kümesi, bir $x$ kapalı noktasıyla birlikte yine açıktır. Şu yapıştırmayı kullanırız: bir $\mu \in \mathcal{M}_x$ filizi ve $x \notin W$ olmak üzere, $\eta$'daki filizi onunkiyle aynı olan bir $m \in \mathcal{M}(W)$ kesiti, $W \cup \{x\}$ üzerinde bir kesit verir. Gerçekten de $x$'in yakınındaki bir $\tilde{\mu}$ kesiti $\mu$'yü temsil eder ve boş olmayan bir $W'' \subseteq W$ açık kümesi üzerinde $m$ ile uyuşur. O zaman $W'' \cup \{x\}$ üzerindeki $\tilde{\mu}$ ile $W$ üzerindeki $m$, $W''$ kesişimi üzerinde uyuşur.

1. *Bir üreteç.* $V$ açık ve boş olmayan bir küme, $\mathcal{J} \subseteq j_!\mathcal{O}_V$ bir alt modül ve $\varphi : \mathcal{J} \to \mathcal{M}$ olsun. Buradaki bütün demetlerin $V$'nin dışındaki sapı $0$'dır ya da bunlara yalnızca $V$ üzerinde ihtiyaç vardır (@exr:shfc-adjoint). Demek ki $V = X$ ve $\mathcal{J} \subseteq \mathcal{O}_X$ alabiliriz. Burada yeni $X$'te $\eta$ ve eski kapalı noktaların bir bölüğü vardır. Hiç kapalı noktası olmayabilir; o zaman aşağıda $W = X$'tir. $\mathcal{J}$'nin bütün $a$ kesitleri için $\varphi(a) = a\mu$ olan bir $\mu \in \mathcal{M}(X)$ arıyoruz.

   $\mathcal{J}_\eta$ sapı $K$'nin bir alt uzayıdır. $0$ ise, $\mathcal{O}_x \to K$ birebir olduğundan $\mathcal{J} = 0$'dır. O zaman $\mu = 0$ işe yarar. $\mathcal{J}_\eta = K$ olsun. O zaman $\mathcal{J}$'nin bir açık küme üzerinde sıfırdan farklı bir kesiti vardır ve bu kesit, daha küçük, boş olmayan bir $W$ açık kümesi üzerinde bir tersinir elemandır. Demek ki $\mathcal{J}|_W = \mathcal{O}_W$'dir ve $m = \varphi(1) \in \mathcal{M}(W)$ koyarız. $x$, $W$'nin dışındaki sonlu sayıda noktadan biri olsun. $\mathcal{J}_x$ sapı $0$'dır ya da bir $n \geq 0$ için $(t_x^n)$'dir. $\mathcal{M}_\eta$'daki görüntüsü $m_\eta$ olan bir $\mu' \in \mathcal{M}_x$ seçin. $\mathcal{J}_x = 0$ ise $\mu_x = \mu'$ koyun. $\mathcal{J}_x = (t_x^n)$ ise $t_x^n\mu' - \varphi_x(t_x^n)$'nin görüntüsü $t_x^nm_\eta - \varphi_\eta(t_x^n) = 0$'dır. Demek ki bölünebilir çekirdektedir ve $\nu$ çekirdekte olmak üzere $t_x^n\nu$'dür. $\mu_x = \mu' - \nu$ koyun. O zaman $t_x^n\mu_x = \varphi_x(t_x^n)$'dir. Yukarıdaki yapıştırmayla $m$ ve $\mu_x$'ler bir $\mu \in \mathcal{M}(X)$ kesiti verir ve $a\mu = \varphi(a)$ bütün saplarda geçerlidir.

   *Bütün modüller.* $\mathcal{A} \subseteq \mathcal{B}$ ve $\psi : \mathcal{A} \to \mathcal{M}$ olsun. Zorn lemması gereğince $\mathcal{A} \subseteq \mathcal{A}' \subseteq \mathcal{B}$ olan maksimal bir $\psi' : \mathcal{A}' \to \mathcal{M}$ genişlemesi vardır. $\mathcal{A}' \neq \mathcal{B}$ ise $\mathcal{A}'(V)$'de olmayan bir $s \in \mathcal{B}(V)$ kesiti vardır. Bu, $\sigma : j_!\mathcal{O}_V \to \mathcal{B}$'yi verir. $\mathcal{J} = \sigma^{-1}(\mathcal{A}')$ olsun. $\psi'\sigma : \mathcal{J} \to \mathcal{M}$'yi, $j_!\mathcal{O}_V$ üzerinde $\rho$'ya genişletin. O zaman $\sigma(v) + a \mapsto \rho(v) + \psi'(a)$, $\sigma(j_!\mathcal{O}_V) + \mathcal{A}'$ üzerinde iyi tanımlıdır ve $\psi'$'yü genişletir. Bu, $\psi'$'nün seçimiyle çelişir. Demek ki $\mathcal{M}$ injektiftir.
2. $\mathcal{M}$ injektif olsun. Gevşektir (@lem:shfc-injective-flasque). $\eta$'daki bir filiz, bir açık küme üzerindeki bir kesitten gelir, bu kesit $X$'e genişler ve böylece filiz $\mathcal{M}_x$'ten gelir. Şimdi $U = X \setminus \{x\}$ ve içermesi $j$ olsun. @eq:shfc-open-closed gereğince $\mathcal{O}_X/j_!\mathcal{O}_U$ bölüm demeti $x_\ast\mathcal{O}_x$ gökdelen demetidir. Ondan $\mathcal{M}$'ye bir morfizma, $\mu|_U = 0$ olan bir $\mu \in \mathcal{M}(X)$ kesitidir. $m = 0$ ile yapıştırma gereğince bu kesitler, $\mathcal{M}_x \to \mathcal{M}_\eta$'nın $\mathcal{N}_x$ çekirdeğindeki $\mu_x$ filizlerine karşılık gelir. $t_x$ ile çarpma bir $x_\ast\mathcal{O}_x \to x_\ast\mathcal{O}_x$ monomorfizmasıdır. $\mathcal{M}$ injektif olduğundan $\mathcal{N}_x$ üzerinde $t_x$ ile çarpma örtendir. $\mathcal{O}_x$'in sıfırdan farklı her elemanı, bir tersinir eleman ile $t_x$'in bir kuvvetinin çarpımıdır. Demek ki $\mathcal{N}_x$ bölünebilirdir.
3. $\mathcal{M}$ injektif, $\mathcal{M}' \subseteq \mathcal{M}$ ve $\mathcal{Q} = \mathcal{M}/\mathcal{M}'$ olsun. $\mathcal{M}_x \to \mathcal{M}_\eta \to \mathcal{Q}_\eta$ örten olduğundan $\mathcal{Q}_x \to \mathcal{Q}_\eta$ dönüşümü örtendir. Çekirdeği, $m_\eta \in \mathcal{M}'_\eta$ olan $m \in \mathcal{M}_x$'lerin sınıflarından oluşur.

   Önce, $\mathcal{M}_x$ bölünebilirdir. $m \in \mathcal{M}_x$ için, $\mathcal{M}_\eta$ $K$-vektör uzayındaki görüntüsü $m_\eta/t_x$ olan bir $m'' \in \mathcal{M}_x$ seçin. O zaman $t_xm'' - m$, $\mathcal{N}_x$ çekirdeğindedir ve $\nu \in \mathcal{N}_x$ olmak üzere $t_x\nu$'dür. Demek ki $m = t_x(m'' - \nu)$'dür. Şimdi $m_\eta \in \mathcal{M}'_\eta$ ve $m = t_xm'$ olsun. O zaman $m'_\eta = m_\eta/t_x$, $\mathcal{M}'_\eta$'dadır, çünkü bu bir $K$-vektör uzayıdır. Demek ki $m'$'nün sınıfı $\mathcal{Q}_x \to \mathcal{Q}_\eta$'nın çekirdeğindedir ve çekirdek bölünebilirdir. 1\. madde gereğince $\mathcal{Q}$ injektiftir. Bir $\mathcal{F}$ modülü için $\mathcal{F}$'yi bir $\mathcal{M}$ injektif modülüne gömün. $0 \to \mathcal{F} \to \mathcal{M} \to \mathcal{M}/\mathcal{F} \to 0$ çözülümünün uzunluğu $1$'dir.
4. $R_o$, $o$'daki yerel halka ve $\mathcal{G}$, $R/xR$'nin demeti olsun. $\operatorname{Ext}^i_{\mathcal{O}_X}(\mathcal{G}, o_\ast k)$'yi hesaplıyoruz. $k \to E^\bullet$, $R_o$-modüllerinin bir injektif çözülümü olsun. $o_\ast$ funktörü, $o$ kapalı bir nokta olduğundan, iki yandan tamdır ve injektif modülleri injektif $\mathcal{O}_X$-modüllerine gönderir (@thm:shfc-injectives teoreminin ispatına bakın). Demek ki $o_\ast E^\bullet$, $o_\ast k$'nin bir injektif çözülümüdür. @eq:shfc-skyscraper-adjoint gereğince $\operatorname{Hom}_{\mathcal{O}_X}(\mathcal{G}, o_\ast E^n) = \operatorname{Hom}_{R_o}(\mathcal{G}_o, E^n)$'dir. Buradan şu çıkar:
$$ \operatorname{Ext}^i_{\mathcal{O}_X}(\mathcal{G}, o_\ast k) = \operatorname{Ext}^i_{R_o}(R_o/xR_o, k) . $$
   $R = k[x, y]/(xy)$'de $x$'in sıfırladığı elemanlar $y$'nin katları, $y$'nin sıfırladığı elemanlar $x$'in katlarıdır. Demek ki $\cdots \xrightarrow{x} R_o \xrightarrow{y} R_o \xrightarrow{x} R_o$, $R_o/xR_o$'nun bir serbest çözülümüdür. $\operatorname{Hom}(R_o, k) = k$ üzerinde hem $x$ hem $y$, $0$ olarak etki eder. Demek ki her $i \geq 0$ için bütün bu gruplar $k$'dir. $o_\ast k$'nin, uzunluğu $n$ olan bir injektif çözülümüyle gruplar $i > n$ için $0$ olurdu. Demek ki böyle bir çözülüm yoktur.
:::

::: solution exr:shfc-lean
```lean
import Mathlib.Algebra.Group.Hom.Basic
import Mathlib.Algebra.Group.PUnit
import Mathlib.Logic.Equiv.Defs

/-- A sheaf of abelian groups on the space with the points `η` and `s`. -/
structure TwoSheaf where
  S : Type
  E : Type
  [groupS : AddCommGroup S]
  [groupE : AddCommGroup E]
  res : S →+ E

attribute [instance] TwoSheaf.groupS TwoSheaf.groupE

/-- A morphism: two homomorphisms that commute with the restriction. -/
structure TwoSheaf.Hom (F G : TwoSheaf) where
  onS : F.S →+ G.S
  onE : F.E →+ G.E
  comm : ∀ x, onE (F.res x) = G.res (onS x)

/-- The extension by zero of a group `A` at the open point. -/
def extendByZero (A : Type) [AddCommGroup A] : TwoSheaf where
  S := PUnit
  E := A
  res := 0

theorem extendByZero_sections (A : Type) [AddCommGroup A] (x : (extendByZero A).S) :
    x = 0 := rfl

/-- Morphisms from the extension by zero are homomorphisms at the open point. -/
def extendByZeroEquiv (A : Type) [AddCommGroup A] (G : TwoSheaf) :
    TwoSheaf.Hom (extendByZero A) G ≃ (A →+ G.E) where
  toFun φ := φ.onE
  invFun u := ⟨0, u, fun _ => by
    change u 0 = G.res 0
    rw [map_zero, map_zero]⟩
  left_inv φ := by
    obtain ⟨a, b, h⟩ := φ
    have ha : a = 0 := by
      ext x
      exact map_zero a
    subst ha
    rfl
  right_inv _ := rfl
```

Kâğıt üzerinde: $s$'yi içeren açık küme yalnızca bütün uzaydır, dolayısıyla sıfırla genişletmenin bütün uzay üzerindeki kesitleri $0$, $\{\eta\}$ üzerindeki kesitleri $A$'dır. $\mathcal{G}$'ye giden bir $\varphi$ morfizması, bir $0 \to \mathcal{G}(X)$ ve $u : A \to \mathcal{G}(\{\eta\})$ homomorfizma ikilisidir. Birincisi sıfırdır. İki yol da $0$'ı $0$'a gönderdiğinden, kısıtlamalarla oluşan kare her $u$ için değişmelidir. Demek ki $\varphi \mapsto u$ birebir örtendir. Programda `left_inv`, $\varphi$'nin $u$ ile belirlendiğini söyler; tersin `comm` alanı ise değişmeli karedir.
:::
