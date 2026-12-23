---
title: "Çözümler"
source: content/G13-schemes/03-schemes-and-gluing/solutions.md
source_hash: "545fa842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:schm-opening
1. Kesit $(9 : 4)$'tür. $2$ üzerinde $(1 : 0)$, yani $0$ noktasıdır. $3$ üzerinde $(0 : 1) = \infty$'dur. $5$ üzerinde $(4 : 4)$, yani $1$ noktasıdır. $7$ üzerinde $(2 : 4)$, yani $2$ noktasıdır.
2. Vektörler, determinantı $2 \cdot 5 - 1 \cdot 3 = 7$ olan $(2, 1)$ ve $(3, 5)$'tir. Yalnızca $7$ üzerinde kesişirler.
3. Bir global fonksiyon $f(t) = g(-t^{-1})$ olan bir ikilidir, dolayısıyla yine bir tam sayıdır. İkinci doğrunun $u$ koordinatının yerine $-u$ koyun. Bu, $\mathbb{Z}[u]$'nun bir otomorfizmasıdır ve kuralı $u = 1/t$'ye dönüştürür. Demek ki sonuç $\mathbb{P}^1_{\mathbb{Z}}$'ye izomorftur.
4. $D(t)$ ve $D(u)$ boyunca hayır. $\mathbb{Z}[u]$'dan $\mathbb{Z}[t, t^{-1}]$'e giden $u \mapsto 2/t$ homomorfizması $u$'yu bir tersinir elemana göndermez. $\mathbb{Z}[1/2]$ üzerinde olur. $\mathbb{Z}$ üzerinde daha küçük $D(2t)$ ve $D(2u)$ kümelerini kullanabiliriz ve o zaman $2$ üzerindeki lif iki ayrık doğrudur.
:::

::: answer chk:schm-schemes
1. $D(6)$'dır, dolayısıyla halkası $\mathbb{Z}[1/6]$ olan bir afin kümedir.
2. Noktanın bir afin açık komşuluğu vardır ve bu $X$'tir. Halkalar, cisimler ve $\mathbb{Z}/p^e$ gibi, yalnız bir asal ideali olanlardır.
3. @thm:aff-adjunction gereğince bunlar $\Gamma(X, \mathcal{O}_X)$'in elemanları ve $\Gamma(X, \mathcal{O}_X)$'in tersinir elemanlarıdır.
4. $U$'nun, $f|_U$'nun $0$ olmadığı noktalarının kümesidir. Demek ki $f|_U$'nun $U$'daki temel açık kümesidir.
:::

::: answer chk:schm-points
1. Kalan sınıfı cismi $\mathbb{F}_3(t)$, kapanış ise $\mathbb{F}_3$ üzerindeki doğru olan $V(3)$'tür. $y$ noktaları $(3, t)$'nin içindeki asal ideallerdir: $(3, t)$ noktası, $(3)$ ve $(0)$ noktaları ve $f(0)$'ı $3$ ile bölünen, pozitif dereceli, indirgenemez $f \in \mathbb{Z}[t]$ için $(f)$ noktaları.
2. İki $\mathbb{F}_4$ değerli nokta vardır, çünkü $t^2 + t + 1$'in $\mathbb{F}_4$'te iki sıfırı vardır. Şemanın, kalan sınıfı cismi $\mathbb{F}_4$ olan yalnız bir noktası vardır.
3. Görüntü $x = h(s)$ ve $y = h(\eta)$'dan oluşur. $s \in \overline{\{\eta\}}$ ve $h$ sürekli olduğundan $x \in \overline{\{y\}}$'dir. İki nokta eşit olabilir.
4. Bu topolojide her noktanın kapanışı bütün uzaydır. @prop:schm-generic gereğince bir şemanın iki farklı noktasının kapanışları farklıdır.
:::

::: answer chk:schm-gluing
1. İki doğrunun ayrık birleşimi. Halkası $k[t] \times k[t]$ olan bir afin şemadır (@exr:aff-product).
2. $A_{12}$ halkası, toplam derecesi $0$ olan ve $e_0 \ge 0$'ı ve $1$ ile $2$ dışındaki öteki indisler için de aynısını sağlayan $x^e$ tek terimlileriyle gerilir. Demek ki $x_1/x_0$ onun içinde değildir. $x_0/x_1$ oranı onun içindedir ve tersinir değildir. $x_2/x_1$ oranı tersinirdir.
3. $\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$'tür. $0$ ve $1$'den başka bir idempotenti vardır, dolayısıyla uzay bağlantılı değildir (@prop:lrs-idempotents).
4. $\varphi_{13} = \varphi_{23} \circ \varphi_{12}$, $t \mapsto (t^{-1})^{-1} = t$ ile verilir. Demek ki birim dönüşümdür.
:::

::: answer chk:schm-projective-points
1. $\mathbb{F}_3$ üzerindeki her nokta için bir tane olmak üzere dört tanedir: $(0 : 1)$, $(4 : 3)$, $(4 : 1)$ ve $(4 : 5)$. Bunlar $2$ modülünde $(0 : 1)$, $3$ modülünde ise $(0 : 1)$, $(1 : 0)$, $(1 : 1)$ ve $(1 : 2)$'dir.
2. $(6, 10, 15)$ ve $(0, -1)$ unimodülerdir. $(2, 4)$, $(2)$ idealini üretir.
3. Görüntü, $t = 3/5$ ile $U_0$'dadır. $t \mapsto 3/5$ olan $\mathbb{Z}[t] \to \mathbb{Q}$'nun çekirdeğidir, bu da $(5t - 3)$'tür. Nokta kapalı değildir. Kapanışı $3/5$'in kesitidir ve onun her asal sayı üzerinde bir noktası vardır.
4. @eq:schm-count gereğince $4 \cdot 7 = 28$ nokta vardır ve $\mathbb{F}_2$ üzerindeki $7$ noktanın her birine bunların $4$'ü indirgenir. Bunu görmek için bir vektörü, bir bileşeni $1$ olacak biçimde ölçekleyin. Öteki iki bileşenin ikişer kaldırması vardır.
:::

::: answer chk:schm-local-properties
1. İkisi de. $0$ elemanındaki $A_0 = 0$ yerelleştirmesi bir tamlık bölgesi değildir. $A = k \times k$ için $(1, 0)$ ve $(0, 1)$ elemanları $A$'yı üretir ve iki kez $k$ tamlık bölgesini verir, ama $A$ bir tamlık bölgesi değildir.
2. Aşağı koşulu sağlanır, çünkü $A_f$'nin asalları $A$'nın asallarının bazılarıdır. Yukarı koşulu $A = k^{11}$ ve $11$ birim vektör için geçersizdir.
3. Evet. İndirgenmiştir ve boş olmayan her açık küme jenerik noktayı içerdiğinden indirgenemezdir. Fonksiyon cismi $k(t)$'dir.
4. $\operatorname{Spec}\mathbb{Z}/12$, $6^2 = 0$ olduğundan indirgenmiş değildir ve ikisi de açık olan iki noktası vardır, dolayısıyla indirgenemez değildir. $\operatorname{Spec}\mathbb{Z}/8$'in yalnız bir noktası vardır, dolayısıyla indirgenemezdir ve indirgenmiş değildir. İkisi de bir tamlık şeması değildir.
:::

::: answer chk:schm-qcqs
1. Burada $f = a \in A$'dır ve $X_a$, $D(a) \subseteq \operatorname{Spec} A$'nın ters görüntüsüdür. $A_a$ üzerindeki doğrulardan yapıştırılır, dolayısıyla $\mathbb{P}^1_{A_a}$'dır.
2. Sol taraf $k[t]_t = k[t, t^{-1}]$'dir. $X_t$ kümesi, iki orijini de çıkarılmış $X$'tir; bu, her doğruda $D(t)$'dir ve halkası da $k[t, t^{-1}]$'dir.
3. Madde 1'i $U_i \cap U_j$ şemasına uygular ve 1. madde kuazi kompakt bir şema gerektirir.
4. Birleşim, $(0, 1)$ noktası çıkarılmış düzlemdir. $y \mapsto y + 1$ ötelemesi onu delinmiş düzleme dönüştürür, dolayısıyla afin değildir (@prop:aff-punctured).
:::

::: answer chk:schm-varieties
1. Kapalı olmayan noktalar: $(0)$ jenerik noktası ve sabit bir çarpan farkıyla her indirgenemez $f$ polinomu için bir $(f)$ noktası.
2. Kapalı noktalar $\infty$ ve $c \in k$ noktalarıdır. Bir nokta daha vardır: kalan sınıfı cismi $k(t)$ olan jenerik nokta.
3. Nilpotent bir fonksiyonun $0$ olduğunu kullandık. $Y = \operatorname{Spec} k[x]/(x^2)$'de $x$ fonksiyonunun biricik noktadaki değeri $0$'dır, ama $x \ne 0$'dır.
4. $\mathbb{A}^2$'deki iki eksenin birleşimi. Şeması indirgenmiştir ve indirgenebilirdir, dolayısıyla bir tamlık şeması değildir.
:::

::: answer chk:schm-computing
1. $(0, 1)$, $(1, 0)$, $(1, 1)$ ve $(1, 2)$. $(0, 2)$ vektörü $(0, 1)$ ile, $2$ ile başlayan vektörler ise son üçüyle işaretlenir.
2. $v \ne 0$.
3. Vektörler $(3, 1)$ ve $(1, 3)$, $\delta = 8$'dir. $2$ üzerinde $3$ mertebesiyle kesişirler.
4. $8$ ve $9$, $\delta$'yı böler, dolayısıyla $72$, $\delta$'yı böler. Kesitlerin eşit olduğu $\delta = 0$ durumu da buna dahildir.
:::

## Alıştırmalar

::: solution exr:schm-closed-points-p1
Kapalı noktalar $\infty$ ve $\operatorname{Spec}\mathbb{F}_2[t]$'nin kapalı noktalarıdır; bunlar indirgenemez polinomlardır. Derece, polinomun derecesidir. Derece $1$: $t$, $t + 1$ ve $\infty$ noktaları. Derece $2$: $t^2 + t + 1$. Derece $3$: $t^3 + t + 1$ ve $t^3 + t^2 + 1$. Bunlar $6$ noktadır.

@prop:schm-points gereğince $\operatorname{Spec}\mathbb{F}_8$'den çıkan bir morfizma, bir $\kappa(x) \to \mathbb{F}_8$ homomorfizmasıyla birlikte bir $x$ noktasıdır. Böyle bir homomorfizma yalnızca $x$'in derecesi $3$'ü bölüyorsa vardır. Derecesi $1$ olan $3$ noktanın her birinin bir, derecesi $3$ olan $2$ noktanın her birinin üç homomorfizması vardır. Demek ki $3 + 6 = 9$ morfizma vardır. Bu, $\mathbb{P}^1$'in $\mathbb{F}_8$ cismi üzerindeki noktalarının sayısıdır.
:::

::: solution exr:schm-z9
$(a : b)$'de $a$ tersinir ise onu $1$ yaparız. Bu, $9$ tane $b$ elemanı için $(1 : b)$'yi verir. $a$ tersinir değilse $b$ tersinirdir ve $(0 : 1)$, $(3 : 1)$ ve $(6 : 1)$'i elde ederiz. Demek ki @eq:schm-count içindeki gibi $12$ nokta vardır.

$\mathbb{F}_3$ üzerindeki $4$ noktanın her birine üç nokta indirgenir: $b = 0, 1, 2$ için $(1 : b)$, $(1 : b + 3)$ ve $(1 : b + 6)$, $(1 : b)$'ye indirgenir, son üç nokta ise $(0 : 1)$'e indirgenir.
:::

::: solution exr:schm-disjoint
1. Bu, ortak kısmı boş olan @thm:schm-glue teoremidir. Aileler üzerinde koşul yoktur, dolayısıyla $\Gamma(X \sqcup Y, \mathcal{O}) = \Gamma(X, \mathcal{O}_X) \times \Gamma(Y, \mathcal{O}_Y)$'dir.
2. $X = \operatorname{Spec} A$ ve $Y = \operatorname{Spec} B$ ise $X \sqcup Y \cong \operatorname{Spec}(A \times B)$'dir (@exr:aff-product). Tersine, $Z = X \sqcup Y$ afin olsun. $e = (1, 0)$ fonksiyonunun değeri $X$ üzerinde $1$, $Y$ üzerinde $0$'dır. Demek ki $X = Z_e$, bir afin şemanın bir temel açık kümesidir ve afindir. Aynısı $Y = Z_{1 - e}$ için de geçerlidir.
:::

::: solution exr:schm-axes
$A = k[x, y]/(xy)$'nin minimal asalları $(x)$ ve $(y)$'dir, çünkü bir asal $xy = 0$'ı, dolayısıyla $x$'i ya da $y$'yi içerir ve $A/(x) = k[y]$ ile $A/(y) = k[x]$ tamlık bölgeleridir. Bunlar $x = 0$ ve $y = 0$ eksenlerinin jenerik noktalarıdır (@cor:prsp-minimal-components). $(x)$'teki yerel halkada $y$ elemanı tersinirdir, dolayısıyla orada $x = 0$'dır ve halka $k[y]_{(0)} = k(y)$'dir. $(y)$'de halka $k(x)$'tir.

$B = \mathbb{Z}[x]/(6x)$ için bir asal $2$'yi, $3$'ü ya da $x$'i içerir. Bölüm halkaları tamlık bölgeleri olan $\mathbb{F}_2[x]$, $\mathbb{F}_3[x]$ ve $\mathbb{Z}$'dir ve üç idealin hiçbiri bir başkasını içermez. Demek ki üç bileşen vardır: $2$ üzerindeki ve $3$ üzerindeki doğrular ve $x = 0$ kesiti. $(2)$'de $3$ ve $x$ elemanları tersinirdir, dolayısıyla $2 = 0$'dır ve yerel halka $\mathbb{F}_2(x)$'tir. Aynı yolla $(3)$'te $\mathbb{F}_3(x)$'tir. $(x)$'te $6$ sayısı tersinirdir, dolayısıyla $x = 0$'dır ve yerel halka $\mathbb{Q}$'dur.
:::

::: solution exr:schm-sections-meet
1. Vektörler, determinantı $6$ olan $(1, 1)$ ve $(1, 7)$'dir. $2$ üzerinde ve $3$ üzerinde, iki lifte de $1$ noktasında kesişirler.
2. @ex:schm-integer-points gereğince bir kesit, aralarında asal tam sayılarla $(a : b)$'dir. $2$ üzerinde, $\mathbb{P}^1$'in $\mathbb{F}_2$ üzerindeki üç noktasından birinden geçer. Bunlar $0$, $1$ ve $\infty$'dur. Demek ki üç kesitten biriyle $2$ üzerinde kesişir ya da ona eşittir.
3. Aralarında asal tam sayılarla $t = b/a$ olsun. $(a, b)$'nin $(1, 0)$, $(1, 1)$ ve $(0, 1)$ ile determinantları $-b$, $a - b$ ve $a$'dır. Bunlardan biri $0$ ise $t$ üç kesitten biridir ve her asal üzerinde kendisiyle kesişir. Demek ki $a$, $b$ ve $a - b$, işaret farkıyla, $2$'nin kuvvetleri olmalıdır. $a$ ve $b$'nin ikisi de tek sayı ise $a \ne b$ olmak üzere $\pm 1$'dirler, dolayısıyla $t = -1$'dir. $a$ tek sayı ve $b$ çift sayı ise $a$ ve $a - b$ tek sayıdır, dolayısıyla ikisi de $\pm 1$'dir ve $b \ne 0$, $a - b = -a$ ve $t = 2$ verir. $b$ tek sayı ve $a$ çift sayı ise aynı yolla $t = 1/2$'dir. $-1$, $2$ ve $1/2$ sayılarının üçü de bu özelliği taşır.
:::

::: solution exr:schm-open-noetherian
$X = U_1 \cup \dots \cup U_r$, afin açık kümelerle ve Noether halkalarıyla olsun ve $U \subseteq X$ açık olsun. Her $U_i$ bir Noether uzayıdır (@prop:prsp-noetherian-space). Demek ki $U \cap U_i$ açık kümesi kuazi kompakttır ve $U_i$'nin sonlu sayıda temel açık kümesinin bir birleşimidir. Bunların halkaları bir Noether halkasının yerelleştirmeleridir, dolayısıyla Noether halkalarıdır. Buradan $U$'nun, halkaları Noether olan afin açık kümelerin sonlu bir birleşimi olduğu çıkar.

$S = k[x_1, x_2, \dots]$ ve $(x_1, x_2, \dots)$ idealinin $o$ noktası için $U = \operatorname{Spec} S \setminus \{o\}$ olsun. $D(x_i)$ kümeleri $U$'yu örter. Bunların sonlu sayıda olanı, $D(x_1), \dots, D(x_N)$, $(x_1, \dots, x_N)$ asal idealinin $U$'da olan noktasını içermez. Demek ki $U$ kuazi kompakt değildir, $\operatorname{Spec} S$ ise kuazi kompakttır.
:::

::: solution exr:schm-quasi-compact
$X$ kuazi kompakt olsun. Afin açık kümeler $X$'i örter, dolayısıyla bunların sonlu sayıda olanı da örter. Tersine, $X = U_1 \cup \dots \cup U_r$ afin açık kümelerle olsun ve $X$'in bir açık örtüsü verilsin. Her $U_i$ kuazi kompakttır (@prop:prsp-quasi-compact), dolayısıyla örtünün sonlu sayıda kümesinin birleşimi $U_i$'yi içerir. Bunlar hep birlikte $X$'i örten sonlu sayıda kümedir.

$f \in \Gamma(X, \mathcal{O}_X)$ için $X_f \cap U_i$ kümesi $f|_{U_i}$'nin temel açık kümesidir, dolayısıyla afindir. Demek ki $X_f$, $r$ afin açık kümenin bir birleşimidir.
:::

::: solution exr:schm-local-maps
1. Bir $(x, \varphi)$ ikilisi için, $\varphi$'nin morfizması ile @prop:schm-points önermesinin $j_x$ morfizmasının $\operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{X,x} \to X$ bileşkesini alın. $\varphi$ yerel olduğundan kapalı nokta $\operatorname{Spec}\mathcal{O}_{X,x}$'in kapalı noktasına, bu da $x$'e gider.

   Tersine, $h : \operatorname{Spec} R \to X$, $s$ kapalı noktası için $h(s) = x$ olan bir morfizma olsun. $h$'nin $s$'deki saplar üzerindeki homomorfizması bir $\varphi : \mathcal{O}_{X,x} \to R$ yerel homomorfizmasıdır. $x \in U$ olan bir $U = \operatorname{Spec} A$ afin açık kümesi alın. @eq:schm-local-in-affine gereğince $h$, $U$'ya giden bir morfizmadır ve bir $\alpha : A \to R$ homomorfizmasıyla verilir. $s$'deki saplar üzerinde bu, $\alpha$'nın $A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$ ile $\varphi$'nin bileşkesi olduğunu verir. Demek ki $h$, $(x, \varphi)$ ikilisinin morfizmasıdır. Bir ikiliyle başlarsak, onun morfizmasının saplar üzerindeki homomorfizması $\varphi$'dir, çünkü $j_x$ saplar üzerinde bir izomorfizmadır. Demek ki iki dönüşüm birbirinin tersidir.
2. $\operatorname{Spec}(k \times k)$, kalan sınıfı cismi $k$ olan iki noktanın ayrık birleşimidir. Her orijine birini göndeririz. İki orijinin de bir $U$ afin açık kümesinde olduğunu varsayalım. $U$ üzerindeki bir fonksiyon, $k(t)$'de eşit olan $a(t)$ ve $b(t)$ rasyonel fonksiyonlarının bir ikilisidir. Demek ki iki orijindeki değeri aynıdır. Ama bir afin şemanın iki kapalı noktası iki $\mathfrak{m} \ne \mathfrak{m}'$ maksimal idealidir ve $\mathfrak{m}$'nin $\mathfrak{m}'$'nün dışındaki bir elemanının değeri bunların yalnız birinde $0$'dır.
:::

::: solution exr:schm-noetherian-qs
$U$ ve $V$, yerel Noether bir şemanın kuazi kompakt açık alt kümeleri olsun. O zaman $U$, afin açık kümelerin sonlu bir birleşimidir ve bunların halkaları Noether halkalarıdır. Demek ki $U$ bir Noether şemasıdır. Onun $U \cap V$ açık alt kümesi @exr:schm-open-noetherian gereğince bir Noether şemasıdır, dolayısıyla kuazi kompakttır.

Hayır. İki orijinli düzlem (@ex:schm-two-origins) iki afin düzlemin birleşimidir, dolayısıyla bir Noether şemasıdır. İki düzlem, afin olmayan delinmiş düzlemde kesişir.
:::

::: solution exr:schm-two-origins-plane
$P = \operatorname{Spec} S$ ve $W = P \setminus \{o\}$ olsun. $P$'nin iki kopyası $P_1$ ve $P_2$, $X$'in afin açık kümeleridir ve $P_1 \cap P_2 = W$'dir.

1. $S$ halkası bir Noether halkasıdır, dolayısıyla $X$ bir Noether şemasıdır. @exr:schm-noetherian-qs alıştırmasını kullanın.
2. @exr:schm-open-noetherian çözümü gereğince $P_1$ ve $P_2$ kuazi kompakttır, $W$ ise değildir.
3. Önce her $f \in S$ için $\mathcal{O}(W_f) = S_f$ olduğunu gösteriyoruz. $W' = D(x_1) \cup D(x_2) \subseteq W$ olsun. Öteki değişkenleri içeren katsayılar halkası için @exr:aff-punctured-ring gereğince $S \to \mathcal{O}(W')$ kısıtlaması bir izomorfizmadır. $W'$ kümesi, bir afin açık kümede kesişen iki afin açık kümenin birleşimidir. Demek ki @lem:schm-qcqs, $\mathcal{O}(W'_f) = S_f$ verir. $S$ halkası bir tamlık bölgesidir, dolayısıyla $W_f$'den $W'_f$'ye kısıtlama birebirdir. $S_f \to \mathcal{O}(W_f) \to \mathcal{O}(W'_f) = S_f$ bileşkesi birim dönüşümdür, dolayısıyla $\mathcal{O}(W_f) = S_f$'dir.

   $X$ üzerindeki bir fonksiyon, $P_1$ ve $P_2$ üzerinde, $W$ üzerinde uyuşan $a, b \in S$ fonksiyonlarının bir ikilisidir, dolayısıyla $a = b$ ve $\Gamma(X, \mathcal{O}_X) = S$'dir. $X_f$ kümesi, $P_1$'deki ve $P_2$'deki $D(f)$'lerin birleşimidir ve bu kümeler $W_f$'de kesişir. Demek ki $X_f$ üzerindeki bir fonksiyon, $S_f$'nin $\mathcal{O}(W_f) = S_f$'de uyuşan elemanlarının bir ikilisidir. Buradan $\mathcal{O}_X(X_f) = S_f = \Gamma(X, \mathcal{O}_X)_f$ çıkar. Değişkenlerin sayısının sonlu olduğunu kullanmadık.
:::

::: solution exr:schm-stalks
1. İndirgenmiş bir halkanın bir yerelleştirmesi indirgenmiştir. İspat @lem:schm-examples ispatıyla aynıdır. Demek ki indirgenmiş bir şemanın sapları indirgenmiştir. Tersine, bütün saplar indirgenmiş ve $a \in \mathcal{O}_X(U)$ nilpotent olsun. Her noktadaki filizi $0$'dır, dolayısıyla $a = 0$'dır.
2. $\operatorname{Spec}(k \times k)$'nin, sapı $k$ olan iki noktası vardır ve $k \times k$ bir tamlık bölgesi değildir.
3. Madde 1 gereğince $X$ indirgenmiştir. Uzayı bir Noether uzayıdır ve boş değildir, dolayısıyla $r \ge 1$ olmak üzere sonlu sayıda $Z_1, \dots, Z_r$ indirgenemez bileşeni vardır. $\eta_i$, $Z_i$'nin jenerik noktası olsun. $x \in Z_1 \cap Z_2$ olduğunu varsayalım. O zaman $\eta_1$ ve $\eta_2$, $\operatorname{Spec}\mathcal{O}_{X,x}$'in noktalarıdır (@prop:schm-points) ve bir bileşen indirgenemez kümeler arasında maksimal olduğundan her biri orada bir minimal asaldır. Bir tamlık bölgesinin yalnız bir minimal asalı vardır, dolayısıyla $\eta_1 = \eta_2$ ve $Z_1 = Z_2$'dir. Demek ki bileşenler ikişer ikişer ayrıktır. Her biri kapalıdır ve tümleyeni kapalı kümelerin sonlu bir birleşimidir, dolayısıyla her biri açıktır da. $X$ bağlantılı olduğundan $r = 1$'dir. Demek ki $X$ indirgenemez ve indirgenmiştir ve @prop:schm-integral gereğince bir tamlık şemasıdır.
:::

::: solution exr:schm-no-qc
1. $k[t]/(t^n)$'de $t$ elemanı nilpotenttir. Demek ki $X_f = \varnothing$'dir ve $a = 1$'in $X_f$'ye kısıtlaması $0$'dır. Ama $f^m \cdot 1 = f^m$, $0$ değildir, çünkü $n = m + 1$ olan bileşende $t^m \ne 0$'dır.
2. $X_f$ kümesi, $D(t)$ kümelerinin ayrık birleşimidir. $b = (1/t^n)_n$ alın. $f^mb$, bir $c \in \Gamma(X, \mathcal{O}_X)$'e genişlerse bütün $n$'ler için $t^m/t^n \in k[t]$'dir. Bu, $n = m + 1$ için yanlıştır. 1\. madde için $a = (a_n)$, $a|_{X_f} = 0$ olan bir eleman olsun. O zaman $k[t, t^{-1}]$'de $a_n = 0$'dır, dolayısıyla bütün $n$'ler için $a_n = 0$ ve $a = 0$'dır.
:::

::: solution exr:schm-class-group
1. $3 - 2 = 1$ olduğundan $D(2)$ ve $D(3)$ kümeleri $\operatorname{Spec} B$'yi örter. $2$ tersinir olduğundan $(2, w)$ vektörü $B_2$ üzerinde unimodülerdir. $(\bar{w}, 3)$ vektörü $B_3$ üzerinde unimodülerdir. $w\bar{w} = 6$ olduğundan $\bar{w}$ elemanı $B_6$'da tersinirdir. Demek ki $v = \bar{w}/2$, $B_6$'nın bir tersinir elemanıdır ve $v \cdot (2, w) = (\bar{w}, w\bar{w}/2) = (\bar{w}, 3)$'tür. @lem:schm-vector-map gereğince iki morfizma $D(6)$ üzerinde uyuşur ve $h$'ye yapışırlar.
2. $h = [(a, b)]$ olan bir $(a, b) \in B^2$ unimodüler vektörünün var olduğunu varsayalım. $B_2$ üzerinde $(a, b)$ ve $(2, w)$ vektörleri bir tersinir eleman çarpanı farkıyla aynıdır. Demek ki $B_2$'de $aw = 2b$'dir ve bu, $B$ tamlık bölgesinde de geçerlidir. $I = (2, w)$ ideali için şunu elde ederiz:
$$ aI = (2a, aw) = (2a, 2b) = 2 \, (a, b) = 2B . $$
   Demek ki $a \ne 0$'dır ve bir $c \in I$ için $2 = ac$'dir. O zaman $aI = acB$'dir ve $I = cB$ bir esas idealdir. Bu, $I$'nın sınıfının aşikâr olmadığını söyleyen @prop:dede-class-z-sqrt-5 ile çelişir.
:::

::: solution exr:schm-finite-not-affine
$s_1$ ve $s_2$ kapalı noktalar, $\eta$ açık nokta, $v_1$, $v_2$ de $R_1$, $R_2$'nin $K$ üzerindeki değerlemeleri olsun. @thm:schm-glue gereğince, $K$'nin bir alt halkası olarak $\Gamma(X, \mathcal{O}_X) = R_1 \cap R_2$'dir.

$R_1 = R_2$ ise bir fonksiyon bir $a \in R_1$ elemanıdır ve $s_1$'deki değeri, ancak ve ancak $s_2$'deki değeri $0$ ise $0$'dır. Demek ki $u_X$, $s_1$ ve $s_2$'yi aynı noktaya gönderir ve $X$ afin değildir.

$R_1 \ne R_2$ olsun. Önce, $R_1 \not\subseteq R_2$'dir. $R_1 \subseteq R_2$ olduğunu varsayalım ve $c \in R_2 \setminus R_1$ alın. O zaman $v_1(c) < 0$'dır. $K$'nin her elemanı, $d \in R_1$ ve büyük bir $m$ ile $dc^m$'dir. Demek ki $K \subseteq R_2$'dir; çelişki. Aynı yolla $R_2 \not\subseteq R_1$'dir.

$a \in R_1 \setminus R_2$ ve $b \in R_2 \setminus R_1$ alın ve $c = b/a$ koyun. O zaman $v_1(c) < 0$ ve $v_2(c) > 0$'dır. Şunlar olsun:
$$ e = \frac{1}{1 + c} , \qquad 1 - e = \frac{c}{1 + c} . $$
$v_1(1 + c) = v_1(c)$ ve $v_2(1 + c) = 0$'dır. Demek ki $v_1(e) > 0$, $v_2(e) = 0$, $v_1(1 - e) = 0$ ve $v_2(1 - e) > 0$'dır. Buradan $e \in R_1 \cap R_2$ çıkar. $e$ fonksiyonu $s_1$'de $0$'dır, $s_2$'de değildir; $1 - e$ ise $s_2$'de $0$'dır, $s_1$'de değildir. İkisi de $K$'de sıfırdan farklıdır. Demek ki $X_e = \{s_2, \eta\} = \operatorname{Spec} R_2$ ve $X_{1 - e} = \operatorname{Spec} R_1$'dir. Bunlar afindir ve $e + (1 - e) = 1$'dir. @thm:schm-affine-criterion gereğince $X$ afindir.
:::

::: solution exr:schm-origins-automorphisms
$X_1$ ve $X_2$, $X$'teki iki doğru ve $u = u_X : X \to \operatorname{Spec} k[t]$ olsun. $a \in k^\times$ için iki doğrunun $t \mapsto at$ otomorfizması yapıştırmanın $u = t$ kuralına uyar. Demek ki $X$'in, iki orijini de sabit bırakan bir $\sigma_a$ otomorfizmasını verir. İki doğrunun yer değiştirmesi, mertebesi $2$ olan bir $\tau$ otomorfizmasıdır. $\sigma_a\tau = \tau\sigma_a$'dır ve $\tau$ hiçbir $\sigma_a$ değildir. Demek ki bu otomorfizmalar $k^\times \times \mathbb{Z}/2$'ye izomorf bir grup oluşturur.

$\sigma$, $k$-doğrusal herhangi bir otomorfizma olsun. $\Gamma(X, \mathcal{O}_X) = k[t]$'nin $k$-doğrusal bir otomorfizmasını verir, dolayısıyla bu, $a \in k^\times$ ve $b \in k$ ile $t \mapsto at + b$'dir. Doğrunun bu otomorfizması, üzerinde $u$'nun birebir olmadığı noktaların kümesini korur. Böyle biricik nokta $t = 0$'dır, dolayısıyla $b = 0$'dır. $\sigma$'nın yerine $\sigma_a^{-1}$ ile bileşkesini koyarız ve $u \circ \sigma = u$ elde ederiz. O zaman $\sigma$ iki orijini permüte eder. Gerekiyorsa $\tau$ ile bileşke aldıktan sonra ikisini de sabit bırakır. Orijinlerin dışında $u$ birebirdir, dolayısıyla $\sigma$ bütün noktaları sabit bırakır ve $X_1$ ile $X_2$'yi kendilerine götürür. $u$'nun $X_i$'ye kısıtlaması bir izomorfizmadır, dolayısıyla $u \circ \sigma = u$, $\sigma|_{X_i} = \mathrm{id}$ verir. Buradan $\sigma = \mathrm{id}$ çıkar.
:::

::: solution exr:schm-no-closed-point
1. $X \ne \varnothing$ kuazi kompakt olsun. $X = U_1 \cup \dots \cup U_r$'yi afin açık kümelerle yazın ve $r$'yi olabildiğince küçük seçin. O zaman $r \ge 1$'dir ve $Z = X \setminus (U_2 \cup \dots \cup U_r)$ kapalı kümesi boş değildir. $U_1$'in içindedir ve $U_1$ afin şemasının boş olmayan bir kapalı kümesidir. Demek ki bir $J \ne \mathcal{O}_X(U_1)$ ideali için $V(J)$'dir ve bir maksimal ideali, yani $U_1$'de kapalı olan bir $x$ noktasını içerir. O zaman $x$, $Z$'de, $Z$ de $X$'te kapalıdır. Demek ki $x$, $X$'te kapalıdır.
2. $G$ üzerindeki sıralama, toplamaya uyan bir tam sıralamadır. $x_i$'lerdeki her $x^\alpha$ tek terimlisinin bir $\alpha \in G$ üssü vardır. Bir $f \ne 0$ polinomu için $v(f)$, $f$'de bulunan tek terimlilerin üslerinin en küçüğü olsun. $x^\alpha$ ve $x^\beta$, $f$ ve $g$'deki en küçük tek terimliler olsun. $f$ ve $g$'deki bütün öteki $x^{\alpha'}$, $x^{\beta'}$ tek terimli ikilileri için $\alpha' + \beta' > \alpha + \beta$'dır. Demek ki $x^{\alpha + \beta}$, $fg$'de bulunur ve en küçüğüdür. Bu, $v(fg) = v(f) + v(g)$ verir. $f + g$'nin bir tek terimlisi $f$'de ya da $g$'de bulunur, dolayısıyla $v(f + g) \ge \min(v(f), v(g))$'dir. Şimdi $v(f/g) = v(f) - v(g)$ koyun. Birinci kural gereğince iyi tanımlıdır. Kesirler için ikinci kural, ortak bir payda aldığımızda çıkar. Demek ki $v$ bir değerlemedir ve $v(x_i)$, $i$'inci birim vektördür.
3. $V$, $0$'dan ve $v \ge 0$ olan elemanlardan oluşur. Bir değerleme halkasıdır ve $\mathfrak{m}$, $0$'dan ve $v > 0$ olan elemanlardan oluşur. $n \ge 0$ için $\tau_n : G \to \mathbb{Z}^n$ ilk $n$ terimi alsın ve $\mathbb{Z}^n$'yi sözlük sırasıyla sıralayın. $\alpha \ge 0$ ise $\tau_n(\alpha) \ge 0$'dır. Şunu koyun:
$$ \mathfrak{p}_n = \{0\} \cup \{ c \in V : c \ne 0, \ \tau_n(v(c)) > 0 \} . $$
   Bu bir idealdir: $c, d \in \mathfrak{p}_n$ ve $e \in V$ için $v(ce)$'nin ve $v(c + d)$'nin ilk $n$ terimi $\mathbb{Z}^n$'de pozitiftir ya da eleman $0$'dır. Bir asal idealdir: $c$ ve $d$ onun içinde değilse $\tau_n(v(c)) = \tau_n(v(d)) = 0$'dır, dolayısıyla $\tau_n(v(cd)) = 0$'dır; $1$ de onun içinde değildir. $x_{n+1}$ elemanı $\mathfrak{p}_{n+1}$'dedir ve $\mathfrak{p}_n$'de değildir. Demek ki
$$ 0 = \mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 \subsetneq \cdots , \qquad \bigcup_n \mathfrak{p}_n = \mathfrak{m} . $$
   Son eşitlik şu nedenle geçerlidir: pozitif bir $\alpha \in G$'nin sıfırdan farklı ilk terimi bir $n$ yerindedir ve o zaman $\tau_n(\alpha) > 0$'dır. Zincir durmadığından hiçbir $\mathfrak{p}_n$, $\mathfrak{m}$ değildir.

   $U = \operatorname{Spec} V \setminus \{\mathfrak{m}\}$ olsun. $\mathfrak{m}$ bir kapalı nokta olduğundan $U$ açıktır, dolayısıyla bir şemadır ve $(0)$ noktasını içerir. $\mathfrak{q}$, $U$'nun bir noktası olsun. O zaman $\mathfrak{q} \subsetneq \mathfrak{m}$'dir, dolayısıyla bir $c \in \mathfrak{m} \setminus \mathfrak{q}$ elemanı vardır ve bir $n$ için $c \in \mathfrak{p}_n$'dir. Demek ki $\mathfrak{p}_n \not\subseteq \mathfrak{q}$'dur. Bir değerleme halkasının idealleri bir zincir oluşturur (@prop:dede-valuation-local), dolayısıyla $\mathfrak{q} \subsetneq \mathfrak{p}_n$'dir. $\mathfrak{p}_n$ noktası $U$'dadır ve $\mathfrak{q}$'nun kapanışındadır ve $\mathfrak{q}$ değildir. Demek ki $\mathfrak{q}$, $U$'da kapalı değildir. 1\. madde gereğince $U$ kuazi kompakt değildir.
:::

::: solution exr:schm-count
1. `examples/G13/gluing/gluing.go` içindeki `Points` fonksiyonu @alg:schm-points algoritmasıdır. Testi, bütün $m \le 100$ ve $n = 1, 2$ için vektörlerin sayısını çarpım formülüyle karşılaştırır ve hepsi eşittir. Bütün $m \le 100$ üzerinden toplam, $\mathbb{P}^1$ için $7664$, $\mathbb{P}^2$ için $592\,151$'dir.
2. $m = 90 = 2 \cdot 9 \cdot 5$ için $3 \cdot 12 \cdot 6 = 216$ nokta vardır ve bu en büyük sayıdır. Sayı $m \prod_{p \mid m}(1 + 1/p)$'dir, dolayısıyla $m$ büyük olduğunda ve birçok küçük asal çarpanı olduğunda büyüktür.
3. $m \ge 2$ için $(1, b)$ ve $(0, 1)$ vektörleri $m + 1$ farklı nokta verir. Demek ki $12$ nokta $m \le 11$ gerektirir. Program $m = 6, 8, 9, 11$'i bulur. Formül $3 \cdot 4$, $4 \cdot 3$, $3 \cdot 4$ ve $12$ verir.
:::

::: solution exr:schm-lean
Mathlib'de bir afin açık kümenin tipi `IsAffineOpen U`'dur; bu, `U` şemasının afin olduğunu söyler. $U$ bütün uzay ise bu şema `Scheme.topIso` gereğince $X$'e izomorftur ve bir afin şemaya izomorf olan bir şema afindir.

```lean
import Mathlib.AlgebraicGeometry.AffineScheme

open AlgebraicGeometry in
example (X : Scheme) (U : X.Opens) (hU : IsAffineOpen U) (h : U = ⊤) :
    IsAffine X := by
  subst h
  have : IsAffine (⊤ : X.Opens) := hU
  exact .of_isIso X.topIso.inv
```
:::
