---
title: "Çözümler"
source: content/G13-schemes/12-functor-of-points/solutions.md
source_hash: "e0b4ae93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fop-opening
1. $\mathbb{F}_3$'te kareler $0$ ve $1$'dir, dolayısıyla $C(\mathbb{F}_3) = \{ (\pm 1, 0), (0, \pm 1) \}$'dir. $(0, 1)^2 = (-1, 0)$ ve $(0, 1)^3 = (0, -1)$'dir. Demek ki grubu $(0, 1)$ üretir.
2. $\mathbb{F}_5$'te kareler $0, 1, 4$'tür. $1$'e eşit olan toplamlar yalnızca $1 + 0$ ve $0 + 1$'dir. Demek ki $4$ eleman vardır.
3. Elemanlar $(1, 0), (5, 0), (1, 4), (5, 4)$'tür. Bunlar $C(\mathbb{Z}/8) \to C(\mathbb{Z}/4)$ homomorfizmasının çekirdeğidir, dolayısıyla bir alt grup oluştururlar. Örneğin $(1, 4)^2 = (1 - 16, 8) = (1, 0)$ ve $(5, 0)(1, 4) = (5, 20) = (5, 4)$'tür.
4. $(x, y) \mapsto (x, y) \cdot (x, y)$ dönüşümüdür; bu, açıyı iki katına çıkarır.
:::

::: answer chk:fop-yoneda
1. Böyle bir kural, $\mathbb{A}^1$'in funktöründen kendisine giden bir doğal dönüşümdür. Demek ki bir $f \in \mathbb{Z}[t]$ polinomuyla verilir ve $a$'yı $f(a)$'ya gönderir. Örnekler $a \mapsto a^2$ ve $a \mapsto 3a^5 - 1$'dir. $0$'ı $0$'a ve öteki bütün elemanları $1$'e gönderen kural $\mathbb{Z} \to \mathbb{Z}/2$ ile uyumlu değildir, çünkü $2$, $0$'a gider.
2. Bunlar, $2$ modülünde $0$ olmayan ve $3$ modülünde $0$ olmayan ikililerdir. Demek ki $3 \cdot 8 = 24$ tane vardır.
3. $ab = 0$ denklemi, ancak ve ancak $2$ modülünde ve $3$ modülünde geçerliyse $6$ modülünde geçerlidir. $3 \cdot 5 = 15$ çözüm vardır. İki eksende $11$ ikili bulunur. Öteki dört çözüm $(2, 3)$, $(4, 3)$, $(3, 2)$ ve $(3, 4)$'tür.
4. Bunu, $X$'in afin açık alt kümeleri üzerindeki morfizmaların tek bir $X \to Y$ morfizmasına yapıştırıldığı yerde kullanıyoruz.
:::

::: answer chk:fop-zariski
1. $T$, boş olmayan iki $T_1$ ve $T_2$ açık kümesinin ayrık birleşimi olsun. $T_1$ üzerindeki sabit $0$ dönüşümü ile $T_2$ üzerindeki sabit $1$ dönüşümü boş kesişim üzerinde uyuşur. Ama $T$ üzerindeki hiçbir sabit dönüşümün kısıtlamaları bu ikisi değildir.
2. $\xi$'nin değerinin $0$ olmadığı noktaların $D(\xi)$ açık kümesidir. $\xi$'nin $g$ boyunca geri çekmesi, ancak ve ancak $g$'nin görüntüsü $D(\xi)$'de ise tersinirdir.
3. Bir cisimde her eleman ya $0$'dır ya da tersinirdir. Ama $F''$ bir açık alt funktör değildir. $T = \mathbb{A}^1$ ve $\xi = x$ koordinatı için $g^\ast x$ geri çekmesi, ancak ve ancak $g$, $V(x)$ kapalı alt şeması üzerinden çarpanlanıyorsa $0$'dır ve bu bir açık alt şema değildir.
:::

::: answer chk:fop-grassmannian
1. $\binom{5}{2} = 10$ haritası vardır ve göreli boyutu $6$'dır. Aynısı $\operatorname{Gr}(3, 5)$ için de doğrudur.
2. Birincisi bir noktadır: $(2, 3)$ ve $(1, 1)$, $\mathbb{Z}^2$'nin bir tabanıdır. İkincisi bir nokta değildir. $\mathbb{Z}^2/\mathbb{Z}(4, 6)$'da $(2, 3)$'ün sınıfı $0$ değildir ve mertebesi $2$'dir, dolayısıyla bu bölüm modülü serbest değildir.
3. İspat gereğince $\mathbb{Z}_{(2)}$-noktası $W_K \cap \mathbb{Z}_{(2)}^2$'dir. Onu $(2, 3)$ gerer ve $2$ modülünde $(0, 1)$'in gerdiği doğruyu elde ederiz.
4. O zaman $g^\ast\mathcal{W} \to \mathcal{O}_{T'}^n$ dönüşümü birebir olmayabilir. Demek ki $g^\ast\mathcal{W}$ bir alt modül değildir ve ortada bir funktör yoktur. @pit:fop-submodule içinde $2\mathbb{Z}$'nin $\mathbb{F}_2$'ye geri çekmesinin rankı $1$'dir ve $\mathbb{F}_2$'ye dönüşümü $0$'dır.
:::

::: answer chk:fop-tangent
1. $(a, b)$ noktasında $(v_1, v_2)$ üzerindeki koşul $2bv_2 = 3a^2v_1$'dir. $(0, 0)$'da bu koşul boştur ve teğet uzay düzlemdir. $(1, 1)$'de $2v_2 = 3v_1$'dir. $2$ ve $3$ sayılarının en az biri bir cisimde $0$'dan farklıdır, dolayısıyla teğet uzay bir doğrudur.
2. $e_1 + 2\varepsilon e_2 - \varepsilon e_3$'ün gerdiği doğrudur.
3. $c \in k$ olmak üzere $c\varepsilon$ elemanlarının hepsinin karesi $0$'dır, dolayısıyla $T_0F$'nin boyutu $1$'dir. $F(k)$ kümesinin tek bir elemanı vardır: $0$.
:::

::: answer chk:fop-groups
1. $d = x_{11}x_{22} - x_{12}x_{21}$ olsun. Homomorfizma şudur: $x_{11} \mapsto x_{22}/d$, $x_{22} \mapsto x_{11}/d$, $x_{12} \mapsto -x_{12}/d$, $x_{21} \mapsto -x_{21}/d$.
2. Hayır. $(1 + s)(1 + t) = 1 + s + t + st$'dir ve $A$'da $st \ne 0$'dır. Demek ki $s + t$'nin görüntüsü, görüntülerin çarpımı değildir.
3. Lif $\operatorname{Spec}\mathbb{F}_p[x]/(x^6 - 1)$'dir. $p \ge 5$ için $6x^5$ türevinin $x^6 - 1$ ile ortak kökü yoktur, dolayısıyla lif indirgenmiştir. $p = 2$ ve $p = 3$ için polinom sırasıyla $(x^3 - 1)^2$ ve $(x^2 - 1)^3$'tür ve lif indirgenmiş değildir.
4. $(1 + c\varepsilon)^n = 1 + nc\varepsilon$'dur. Demek ki $T_1\mu_n$, $k$'de $n \ne 0$ ise $0$'dır ve $k$'nin karakteristiği $n$'yi bölüyorsa $k$'dir.
:::

::: answer chk:fop-moduli
1. $Z = \operatorname{Spec} k[t, x]/(x^2 - t)$'dir. $t = 0$ için lif, $x^2 = 0$ çift katlı noktasıdır. $t = 1$ için $x^2 = 1$ ile verilir. Bunlar iki nokta, yani $\pm 1$ noktalarıdır ya da $\operatorname{char} k = 2$ ise bir çift katlı noktadır.
2. Halkası $k[t, t^{-1}]$'dir ve bu, $k[t]$ üzerinde sonlu üreteçli bir modül değildir. Demek ki $Z \to T$ sonlu değildir.
3. Evet, $\operatorname{Spec} k$ boş olmayan bir $k$-şemasıdır ve ispat $T = \mathbb{P}^1_k$'yi kullanır. Bölüm grubu her $T$ için $0$'dır ve onu $\operatorname{Spec} k$ temsil eder.
4. $T = \mathbb{P}^1_k$ olsun. $\mathcal{O}(1) \oplus \mathcal{O}$ demeti ile rankı $2$ olan serbest demet $U_0$ üzerinde ve $U_1$ üzerinde izomorftur. $T$ üzerinde izomorf değildirler, çünkü ikinci dış kuvvetleri $\mathcal{O}(1)$ ve $\mathcal{O}$'dur. Demek ki funktör bir Zariski demeti değildir ve onu hiçbir şema temsil etmez.
:::

::: answer chk:fop-computing
1. Pivot $1$. sütunda iken $a, b \in \{ 0, 1 \}$ olmak üzere $(1, a, b)$'ler, pivot $2$. sütunda iken $(0, 1, a)$'lar, $3$. sütunda iken $(0, 0, 1)$ vardır. Bunlar $4 + 2 + 1 = 7$ tanedir.
2. $\mathbb{F}_3$ üzerinde $4$ nokta vardır ve her birinin $3$ kaldırması vardır. Demek ki $12$ nokta vardır.
3. Formül $8^4 \cdot \frac{1}{2} \cdot \frac{3}{4} = 1536 = 16 \cdot 96$ verir. $\mathbb{Z}/4$ üzerindeki her matrisin $\mathbb{Z}/8$'e $2^4 = 16$ kaldırması vardır ve tersinir bir matrisin bir kaldırması tersinirdir.
:::

::: answer chk:fop-next
1. @prop:fop-sheaf, madde 1.
2. $A^n/W$'dir; bu, rankı $n - r$ olan yerel serbest bir modüldür.
3. Dönüşüm sürekli olmak zorundadır. Kompakt ve sonsuz bir $T$ kümesinin açık olmayan bir $t$ noktası vardır ve $t$'nin yakınında değerler $t$'deki değere yakın olmalıdır. Demek ki $T$'nin topolojisi ailenin sayılarını birbirine bağlar.
:::

::: solution exr:fop-integer-circle
$x$ ve $y$ tam sayı olmak üzere $x^2 + y^2 = 1$ olsun. O zaman $x^2 \le 1$ ve $y^2 \le 1$'dir ve iki kareden yalnız biri $1$'dir. Noktalar $(\pm 1, 0)$ ve $(0, \pm 1)$'dir. $(0, 1)$ noktasının karesi $(-1, 0)$, küpü $(0, -1)$'dir. Demek ki grup, mertebesi $4$ olan devirli gruptur.
:::

::: solution exr:fop-gl2-six
Çin kalan teoremi gereğince $\mathbb{Z}/6 = \mathbb{Z}/2 \times \mathbb{Z}/3$'tür. Halkaların bir çarpımı üzerindeki bir matris bir matris ikilisidir ve ancak ve ancak ikisi de tersinir ise tersinirdir. Demek ki sayı $6 \cdot 48 = 288$'dir.
:::

::: solution exr:fop-mu4
1. $\mathbb{F}_5$ üzerinde $x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$'tür. Derecesi $1$ olan dört nokta vardır. Grup, mertebesi $4$ olan devirli $\mathbb{F}_5^\times$ grubudur.
2. $\mathbb{F}_7$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$'dir ve $-1$, $7$ modülünde bir kare değildir. Derecesi $1$ olan iki nokta ve derecesi $2$ olan tek bir nokta vardır. Grup $\{ \pm 1 \}$'dir.
3. $\mathbb{F}_2$ üzerinde $x^4 - 1 = (x - 1)^4$'tür. Derecesi $1$ ve katlılığı $4$ olan tek bir nokta vardır. $\mu_4(\mathbb{F}_2)$ grubu aşikârdır.
:::

::: solution exr:fop-cross
$0$ üzerindeki bir nokta, $a, b \in k$ olmak üzere $(a\varepsilon, b\varepsilon)$'dur ve $a\varepsilon \cdot b\varepsilon = 0$ her zaman geçerlidir. Demek ki teğet uzay, boyutu $2$ olan bütün düzlemdir. $(1, 0)$ üzerindeki bir nokta $(1 + a\varepsilon, b\varepsilon)$'dur ve çarpım $b\varepsilon$'dur. Demek ki $b = 0$'dır ve teğet uzay, $(a, 0)$ vektörlerinin doğrusudur.
:::

::: solution exr:fop-idempotents
Bir $\mathbb{Z}[x]/(x^2 - x) \to A$ homomorfizması $x$'in $e$ görüntüsüyle verilir ve koşul $e^2 = e$'dir. Demek ki $E = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - x)$ funktörü halkalar üzerinde temsil eder ve $F(T) = E(T)$'dir.

Çin kalan teoremi gereğince $\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$'dir. Demek ki $E$, $\operatorname{Spec}\mathbb{Z}$'nin iki kopyasının ayrık birleşimidir. Bir $T \to E$ morfizması, $x = 1$ kopyasının ters görüntüsüyle verilir, çünkü her şemanın $\operatorname{Spec}\mathbb{Z}$'ye yalnız bir morfizması vardır. Dolayısıyla $F(T)$, $T$'nin hem açık hem kapalı olan alt kümelerinin kümesidir.
:::

::: hint exr:fop-squares
$K = \mathbb{Q}(\sqrt{2})$ ve $\sigma$ onun eşlenik alması olsun. $X(K)$'nin, noktalar ve $\kappa(x) \to K$ homomorfizmalarıyla betimlenmesini kullanın.
:::

::: solution exr:fop-squares
$K = \mathbb{Q}(\sqrt{2})$ ve $\sigma$, onun $\sigma(\sqrt{2}) = -\sqrt{2}$ olan otomorfizması olsun. $F$'yi bir $X$ şemasının temsil ettiğini varsayalım. @prop:schm-points gereğince $X(K)$'nin bir elemanı, $\tau : \kappa(x) \to K$ olmak üzere bir $(x, \tau)$ ikilisidir. $\sigma$ onu sabit bırakıyorsa $\sigma\tau = \tau$'dur. Demek ki $\tau$'nun değerleri, $\sigma$'nın sabit bıraktığı $\mathbb{Q}$ cismindedir ve eleman $X(\mathbb{Q})$'dan gelir. Dolayısıyla $F(K)$'nin, $\sigma$'nın sabit bıraktığı her elemanı $F(\mathbb{Q})$'dan gelir. Ama $2 = (\sqrt{2})^2$, $F(K)$'dedir ve $\sigma$ onu sabit bırakır; $2$ ise $\mathbb{Q}$'da bir kare değildir. Demek ki $F$'yi hiçbir şema temsil etmez.
:::

::: solution exr:fop-circle-gm
Bir $A$ $R$-cebiri ve $(x, y) \in C(A)$ için $u = x + iy$ olsun. $(x + iy)(x - iy) = x^2 + y^2 = 1$ olduğundan bu, tersinirdir. $i^2 = -1$ gereğince $(x + iy)(x' + iy') = (xx' - yy') + i(xy' + yx')$'dür. Demek ki $(x, y) \mapsto u$ bir $C(A) \to A^\times$ homomorfizmasıdır. $A$'da doğaldır.

Ters dönüşüm şudur:
$$ u \mapsto \Bigl(\frac{u + u^{-1}}{2},\ \frac{u - u^{-1}}{2i}\Bigr) . $$
Bu nokta çember üzerindedir, çünkü $\frac{1}{4}\bigl((u + u^{-1})^2 - (u - u^{-1})^2\bigr) = 1$'dir. İki dönüşüm birbirinin tersidir: $x - iy = u^{-1}$, $x$ ve $y$'yi geri verir, tersine $\frac{1}{2}(u + u^{-1}) + \frac{1}{2}(u - u^{-1}) = u$'dur. Her $R$ halkası üzerinde geçerli olan @thm:fop-rings gereğince şemalar izomorftur ve izomorfizma çarpımlara uyar.

$R = \mathbb{F}_{13}$ için $i = 5$ alın. Nokta sayısı $|\mathbb{F}_{13}^\times| = 12$'dir.
:::

::: solution exr:fop-characters
Bir $\mathbb{G}_m \to \mathbb{G}_m$ morfizması, $k[x, x^{-1}]$'in bir $f$ tersinir elemanıdır. Tersinir elemanlar, $c \in k^\times$ ve $n \in \mathbb{Z}$ olmak üzere $cx^n$'lerdir. Dönüşüm noktalar üzerinde $a \mapsto ca^n$'dir. Bu, ancak ve ancak $k[x^{\pm 1}, y^{\pm 1}]$'de $cx^ny^n = cx^n \cdot cy^n$ ise, yani $c = c^2$ ise bir homomorfizmadır. Demek ki $c = 1$'dir ve homomorfizmalar, $n \in \mathbb{Z}$ olmak üzere $a \mapsto a^n$ dönüşümleridir. Farklı $n$'ler için bunlar farklıdır.
:::

::: solution exr:fop-count-subspaces
$\mathbb{F}_q^n$'deki bağımsız vektörlerin $(v_1, \dots, v_r)$ listelerini sayıyoruz. $v_{i + 1}$ vektörü, $v_1, \dots, v_i$'nin $q^i$ elemanlı germesinin dışındaki her vektör olabilir. Demek ki $\prod_{i = 0}^{r - 1}(q^n - q^i)$ liste vardır. $n = r$ ile aynı akıl yürütme gereğince, $r$ boyutlu her alt uzayın $\prod_{i = 0}^{r - 1}(q^r - q^i)$ tabanı vardır. İkisinin oranı alt uzayların sayısıdır.

$r = 2$, $n = 4$ için, $q = 2$ iken $15 \cdot 14/(3 \cdot 2) = 35$ ve $q = 3$ iken $80 \cdot 78/(8 \cdot 6) = 130$ elde ederiz.
:::

::: hint exr:fop-sequences
Sonsuz bir $I$ tabanı olan bir vektör uzayının duali, $I$ üzerindeki bütün fonksiyonların uzayıdır. Sayılabilir midir?
:::

::: solution exr:fop-sequences
1. $a_1, \dots, a_r$, $A$'nın birim idealini üretsin ve $\xi_i \in F(A_{a_i})$'ler $A_{a_ia_j}$ halkaları üzerinde uyuşsun. Her $m$ için $m$'inci terimler $A$'nın yalnız bir elemanına yapışır, çünkü $A \mapsto A$, $\mathbb{A}^1$'in funktörüdür. Bu elemanların yalnızca sonlu sayıda olanı $0$ değildir, çünkü sonlu sayıda $\xi_i$ vardır ve her birinin $0$ olmayan sonlu sayıda terimi vardır. Demek ki $F$ bir Zariski demetidir.

   $T_0F$'nin elemanları, $c_m \in k$ ve yalnızca sonlu sayıda $m$ için $c_m \ne 0$ olmak üzere $(c_1\varepsilon, c_2\varepsilon, \dots)$ dizileridir. Toplama ve skalerlerle çarpma her terim üzerinde ayrı ayrı etki eder. Demek ki $T_0F$, $\mathbb{F}_2$ üzerinde sayılabilir sonsuz bir tabanı olan bir vektör uzayıdır. Sayılabilir sonsuz bir kümedir.
2. $F$'yi bir $X$'in temsil ettiğini varsayalım ve $x \in X(k)$, $0$ dizisinin noktası olsun. Bir teğet uzayın işlemlerini funktör tanımlar. Demek ki @prop:fop-tangent gereğince, $E = \mathfrak{m}/\mathfrak{m}^2$ ile $T_0F \cong \operatorname{Hom}_k(E, k)$'dir. $E$'nin boyutu sonlu ise bu dual sonlu bir kümedir. $E$'nin sonsuz bir $I$ tabanı varsa dual, bütün $I \to \mathbb{F}_2$ fonksiyonlarının, yani $I$'nın bütün alt kümelerinin kümesidir. Bu küme sayılabilir değildir. İki durumda da dual, sayılabilir sonsuz bir küme değildir; çelişki.
:::

::: solution exr:fop-separated
1. $x$ görüntü noktası olsun. $k \to \kappa(x) \to k$ bileşkesi birim dönüşümdür, dolayısıyla $\kappa(x) = k$'dir. Morfizmayı $X$'in $U = \operatorname{Spec} B$ afin açık kümeleri üzerinde test ediyoruz. $x \in U$ ise morfizma, $k$-cebirlerinin bir $B \to k$ homomorfizmasıyla verilir. Bu homomorfizma örtendir, dolayısıyla $\operatorname{Spec} k \to U$ bir kapalı daldırmadır. $x \notin U$ ise $U$'nun ters görüntüsü boştur ve boş şema $U$'nun bir kapalı alt şemasıdır. Kapalı daldırma olmak $X$ üzerinde yereldir, dolayısıyla iddia çıkar.
2. $d : G \times_k G \to G$, noktalar üzerinde $(g, h) \mapsto gh^{-1}$ olan morfizma olsun. Bir $(g, h) \in G(T) \times G(T)$ ikilisi, ancak ve ancak $d(g, h)$, $G(T)$'nin etkisiz elemanı ise $g = h$ eşitliğini sağlar. Demek ki $G \to G \times_k G$ köşegeni, $d$ morfizması, $G \to \operatorname{Spec} k$ yapı morfizması ve $e : \operatorname{Spec} k \to G$ ile oluşan kare bir lif çarpımıdır. 1\. madde gereğince $e$ morfizması bir kapalı daldırmadır. Bir kapalı daldırmanın bir taban değişimi bir kapalı daldırmadır (@prop:fpr-immersions). Demek ki köşegen bir kapalı daldırmadır ve $G$ ayrılmıştır.
:::

::: solution exr:fop-orthogonal
$1$ üzerindeki bir nokta, $k$ üzerindeki bir $N$ matrisi ile $1 + \varepsilon N$'dir. Şu eşitlik vardır:
$$ (1 + \varepsilon N)^{\mathsf{T}}(1 + \varepsilon N) = 1 + \varepsilon(N + N^{\mathsf{T}}) . $$
Demek ki teğet uzay, $N^{\mathsf{T}} = -N$ olan matrislerin uzayıdır.

$\operatorname{char} k \ne 2$ ise $N$'nin köşegeni $0$'dır ve köşegenin üstündeki elemanlar serbesttir. Boyut $n(n - 1)/2$'dir. $\operatorname{char} k = 2$ ise koşul $N^{\mathsf{T}} = N$'dir. Köşegen de serbesttir ve boyut $n(n + 1)/2$'dir.

$\operatorname{O}_1$ şeması $x^2 = 1$ ile verilir, dolayısıyla $\mu_2$'dir. $\operatorname{char} k \ne 2$ için iki $\operatorname{Spec} k$ noktasından oluşur ve pürüzsüzdür. $\operatorname{char} k = 2$ için $\operatorname{Spec} k[x]/((x - 1)^2)$'dir. Bu, indirgenmiş değildir, dolayısıyla pürüzsüz değildir.
:::

::: hint exr:fop-alpha-mu
2\. madde için homomorfizmayı, $x^p$ ve $y^p$ modülünde $f(x + y) = f(x)f(y)$ olan, derecesi $p$'den küçük bir $f$ polinomu olarak yazın. $y$'ye göre doğrusal olan terimleri karşılaştırın.
:::

::: solution exr:fop-alpha-mu
1. $p$ karakteristiğinde $x^p - 1 = (x - 1)^p$'dir. Demek ki $x \mapsto x - 1$ bir $\mathbb{F}_p[x]/(x^p) \to \mathbb{F}_p[x]/(x^p - 1)$ izomorfizması verir.
2. Bir $\alpha_p \to \mathbb{G}_m$ morfizması, $\mathbb{F}_p[x]/(x^p)$'nin, $f = f_0 + f_1x + \dots + f_{p - 1}x^{p - 1}$ polinomu olarak yazılan bir tersinir elemanıdır. Ancak ve ancak şu eşitlik geçerliyse bir homomorfizmadır:
$$ f(x + y) = f(x)f(y) \quad\text{şu halkada: } \mathbb{F}_p[x, y]/(x^p, y^p) . $$
   Etkisiz eleman etkisiz elemana gider, dolayısıyla $f_0 = 1$'dir. $y$'nin katsayılarını karşılaştırıyoruz. Bunlar $x$'in, derecesi $p$'den küçük polinomlarıdır ve $f'(x) = f_1f(x)$ elde ederiz. $f'$'de $x^{p - 1}$'in katsayısı $0$'dır, dolayısıyla $f_1f_{p - 1} = 0$'dır. $x^{m - 1}$'in katsayısı $1 \le m \le p - 1$ için $mf_m = f_1f_{m - 1}$, dolayısıyla $m!f_m = f_1^m$ verir. $m = p - 1$ için $f_1^p = 0$ buluruz. Demek ki $f_1 = 0$'dır, $m \ge 1$ olan bütün $f_m$'ler $0$'dır ve $f = 1$'dir.

   Bir $\alpha_p \to \mu_p$ izomorfizmasının $\mu_p \to \mathbb{G}_m$ içermesiyle bileşkesi, noktalar üzerinde birebir olan bir homomorfizma olurdu. Aşikâr homomorfizma, $p$ elemanı olan $\alpha_p(\mathbb{F}_p[\varepsilon])$ üzerinde birebir değildir. Demek ki böyle bir izomorfizma yoktur.
:::

::: solution exr:fop-distinct-points
$Z \to T$ morfizması düz ve sonlu sunumludur, çünkü $T$ üzerinde yerel olarak $A[x]/(f)$ serbest cebiriyle verilir. Bir morfizma, göreli boyutu $0$ olan pürüzsüz bir morfizma olduğunda étaledir (@def:smo-etale). $T$ yerel Noether olduğundan @thm:flm-smooth bunu lifler üzerinde test etmemize izin verir. $t \in T$ üzerindeki lif, $\kappa = \kappa(t)$ ve $f$'nin görüntüsü $f_t$ ile $\operatorname{Spec}\kappa[x]/(f_t)$'dir.

Tek değişkenli tek bir denklem için Jacobi ölçütü gereğince bu lif, ancak ve ancak $f_t$ ve $f_t'$ türevi $\kappa[x]$'in birim idealini üretiyorsa $\kappa$ üzerinde étaledir. Bu, $f_t$'nin, $\kappa$'nın bir cebirsel kapanışında çok katlı kökü olmadığı anlamına gelir. Diskriminantın özelliği gereğince bu, ancak ve ancak $\kappa$'da $\Delta(t) = \Delta(c_1(t), \dots, c_n(t)) \ne 0$ ise geçerlidir.

Demek ki $Z \to T$, ancak ve ancak bütün $t \in T$'ler için $\Delta(t) \ne 0$ ise étaledir. Bu, $T \to \mathbb{A}^n$'nin görüntüsünün $D(\Delta)$'da olduğunu söyler.
:::

::: solution exr:fop-frobenius
1. Çekirdek, $\mathbb{G}_a$ için $K(A) = \{ a : a^p = 0 \}$ ve $\mathbb{G}_m$ için $\{ a : a^p = 1 \}$'dir. Demek ki $K$, sırasıyla $\alpha_p$ ve $\mu_p$'dir.

   $\mathbb{G}_a$ için $\varphi$ morfizması, $k$-cebirlerinin $x \mapsto x^p$ olan $k[x] \to k[x]$ homomorfizmasına aittir. Bu homomorfizma birebirdir, görüntüsü $R = k[x^p]$'dir ve $k[x]$, $R$ üzerinde tamdır. Demek ki $R$'nin her asalı, $k[x]$'in bir $\mathfrak{q}$ asalı için $\mathfrak{q} \cap R$'dir. $g \in k[x]$ için $g^p \in R$'dir, çünkü bir toplamın $p$'inci kuvveti $p$'inci kuvvetlerin toplamıdır. Şimdi $g \in \mathfrak{q}$, ancak ve ancak $g^p \in \mathfrak{q} \cap R$ ise geçerlidir. Demek ki $\mathfrak{q} \cap R$, $\mathfrak{q}$'yu belirler ve $\varphi$ noktalar üzerinde birebir örtendir. $\mathbb{G}_m$ uzayı $D(x)$ açık alt kümesidir ve kendisinin ters görüntüsüdür. Demek ki $\varphi$ orada da birebir örtendir.
2. $\varepsilon \in \alpha_p(k[\varepsilon])$ ve $1 + \varepsilon \in \mu_p(k[\varepsilon])$ elemanları etkisiz eleman değildir. Demek ki $K$ aşikâr değildir. Cebirsel kapalı bir cisimde her $a$ elemanının bir $p$'inci kökü vardır, çünkü $x^p - a$'nın bir sıfırı vardır ve $a \ne 0$'ın kökü $0$ değildir. Ama $A = k[x, x^{-1}]$ için $x$ tersinir elemanı bir $p$'inci kuvvet değildir. Demek ki $G(A) \to G(A)$ iki durumda da örten değildir.
:::

::: hint exr:fop-hilbert-tangent
1\. madde için @thm:flt-ideal-criterion teoremini kullanın. $k[\varepsilon]$ halkasının yalnızca üç ideali vardır. 2\. madde için @prop:fop-tangent-grassmannian önermesine bakın.
:::

::: solution exr:fop-hilbert-tangent
1. $k[\varepsilon]$'un idealleri $0$, $(\varepsilon)$ ve $(1)$'dir. @thm:flt-ideal-criterion gereğince $M$ modülü, ancak ve ancak $(\varepsilon) \otimes M \to M$ birebir ise düzdür. $(\varepsilon)$ ideali, $\varepsilon \mapsto 1$ ile $k[\varepsilon]/(\varepsilon)$'a izomorftur. Demek ki $(\varepsilon) \otimes M \cong M/\varepsilon M$'dir ve dönüşüm $m + \varepsilon M \mapsto \varepsilon m$ olur. Bu, ancak ve ancak $\varepsilon m = 0$ olması $m \in \varepsilon M$ olmasını gerektiriyorsa birebirdir.
2. $\varphi \in \operatorname{Hom}_B(I, B/I)$ için şu küme verilsin:
$$ J_\varphi = \{ a + \varepsilon b : a \in I,\ b + I = \varphi(a) \} . $$
   Bu küme toplama altında kapalıdır. $c + \varepsilon d \in B[\varepsilon]$ için $(c + \varepsilon d)(a + \varepsilon b) = ca + \varepsilon(cb + da)$ ve $cb + da + I = c\varphi(a) = \varphi(ca)$'dır. Demek ki $J_\varphi$ bir idealdir ve $B$'deki görüntüsü $I$'dır. $M = B[\varepsilon]/J_\varphi$ ve $m$, $c + \varepsilon d$'nin, $\varepsilon m = 0$ olan sınıfı olsun. O zaman $\varepsilon c \in J_\varphi$'dir, dolayısıyla $c + I = \varphi(0) = 0$ ve $c \in I$'dır. $b + I = \varphi(c)$ olan bir $b$ seçin. O zaman $c + \varepsilon b \in J_\varphi$'dir ve $m$, $\varepsilon(d - b)$'nin sınıfıdır. 1\. madde gereğince $M$ modülü düzdür.

   Tersine, $J$ bir deformasyon olsun. İddiamız, $\varepsilon c \in J$'nin ancak ve ancak $c \in I$ ise geçerli olduğudur. $c \in I$ ise bir $c + \varepsilon b \in J$ vardır ve $\varepsilon c = \varepsilon(c + \varepsilon b) \in J$'dir. $\varepsilon c \in J$ ise, 1. madde gereğince $c$'nin sınıfı $\varepsilon M$'dedir. Demek ki bir $e \in B$ için $c - \varepsilon e \in J$'dir ve $c \in I$'dır. $a \in I$ için bir $a + \varepsilon b \in J$ seçin. İddia gereğince $b$, $I$ modülünde biriciktir. $\varphi(a) = b + I$ koyuyoruz. $J$ bir ideal olduğundan bu dönüşüm $B$-doğrusaldır ve $J = J_\varphi$'dir. İki kuruluş birbirinin tersidir.
3. $B = k[x, y]$ olsun. $B/I$ halkasının tabanı $1, x, y$'dir. Bir $J$ deformasyonu için $B[\varepsilon]/J$ halkası $k[\varepsilon]$ üzerinde sonludur, çünkü onu $1, x, y$'nin kaldırmaları gerer. Demek ki her deformasyon, $\mathbb{A}^2_k$'nin Hilbert funktörünün bir noktasıdır ve teğet uzay $\operatorname{Hom}_B(I, B/I)$'dır.

   $I$ idealini $x^2, xy, y^2$ üretir ve bunlar arasındaki bütün bağıntılar $y \cdot x^2 = x \cdot xy$ ve $y \cdot xy = x \cdot y^2$'den çıkar. Demek ki bir homomorfizma, $B/I$'da $ya = xb$ ve $yb = xc$ olan bir $(a, b, c)$ üçlüsüdür. $a_0, b_0, c_0$ sabit terimler olsun. $x$ ve $y$'nin $x$ ve $y$ ile çarpımları $B/I$'da $0$'dır. Demek ki koşullar $a_0y = b_0x$ ve $b_0y = c_0x$, yani $a_0 = b_0 = c_0 = 0$'dır. Doğrusal terimler serbesttir ve bunlardan $3 \cdot 2 = 6$ tane vardır. Boyut $6$'dır.
:::

::: solution exr:fop-count-mod-m
1. $(\mathbb{Z}/m)^n$'nin, rankı $r$ olan her $W$ direkt toplam terimi serbesttir, çünkü $\mathbb{Z}/m$ yerel halkaların sonlu bir çarpımıdır. Bir $r \times n$ matrisin satırları, ancak ve ancak $r$ büyüklüğündeki minörleri birim ideali üretiyorsa bir direkt toplam teriminin bir tabanıdır. Bu, satırların, $m$'yi bölen her $p$ asalı modülünde bağımsız olduğu anlamına gelir. Her $W$'nin $|\operatorname{GL}_r(\mathbb{Z}/m)|$ tabanı vardır. Demek ki minörlerinin ve $m$'nin en büyük ortak böleni $1$ olan matrisleri sayar ve böleriz. `examples/G13/functors/` içindeki `Summands` fonksiyonu bunu yapar. $\operatorname{Gr}(2, 4)$ ve $m = 2, 3, 4$ için $35, 130, 560$ bulur.
2. $m = \prod p^e$ için sayı şudur:
$$ \prod_{p \mid m} p^{(e - 1)r(n - r)} \prod_{i = 0}^{r - 1}\frac{p^n - p^i}{p^r - p^i} . $$
   Halkaların bir çarpımı üzerindeki noktalar, nokta listeleridir ve haritalar gereğince $\mathbb{F}_p$ üzerindeki bir noktanın $\mathbb{Z}/p^e$'ye $p^{(e - 1)r(n - r)}$ kaldırması vardır. $r = 1$, $n = 2$ için bu, $\prod_{p \mid m}(p^e + p^{e - 1}) = m\prod_{p \mid m}(1 + 1/p)$'dir. Bir $m$ asalı için $m + 1$'dir. $e \ge 2$ olmak üzere $m = p^e$ ise $m + p^{e - 1} > m + 1$'dir. İki farklı $p$ ve $q$ asalı $m$'yi bölüyorsa sayı, $m + m/p > m + 1$ olmak üzere, $m + m/p$'den büyüktür. Demek ki sayılar, ancak ve ancak $m$ asal ise aynıdır. Program formülü $m \le 12$ için doğrular.
:::

::: solution exr:fop-lean
```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  refine ⟨eval₂ (Int.castRingHom A) u, by simp, fun g hg => ?_⟩
  refine IsLocalization.ringHom_ext (Submonoid.powers (Polynomial.X : Polynomial ℤ)) ?_
  refine Polynomial.ringHom_ext' (RingHom.ext_int _ _) ?_
  simp [hg]
```

Kâğıt üzerinde: $\mathbb{Z}[T, T^{-1}]$ halkası, $\mathbb{Z}[T]$'nin $T$'nin kuvvetlerindeki yerelleştirmesidir. $\mathbb{Z}[T]$'den çıkan bir homomorfizma $T$'nin $u$ görüntüsüyle verilir ve ancak ve ancak $u$ tersinir ise yerelleştirmeye, yalnız bir biçimde, genişler. Demek ki $\operatorname{Spec}\mathbb{Z}[T, T^{-1}] = \mathbb{G}_m$, $A \mapsto A^\times$'i temsil eder. Lean ispatı varlık için `LaurentPolynomial.eval₂`'yi, biriciklik için `IsLocalization.ringHom_ext`'i kullanır.
:::
