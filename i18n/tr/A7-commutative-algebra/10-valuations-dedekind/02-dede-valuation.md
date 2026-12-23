---
title: "Değerleme halkaları"
source: content/A7-commutative-algebra/10-valuations-dedekind/02-dede-valuation.md
source_hash: "a86cf602"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ içinde bir $p$ asalını sabit tutalım. Sıfırdan farklı her kesir, $p \nmid a$ ve $p \nmid b$ olmak üzere $p^n a/b$ olarak yazılabilir. $n \ge 0$ için kesir $\mathbb{Z}_{(p)}$ içindedir, $n \le 0$ için ise tersi oradadır. Bu özellik bir halka sınıfı tanımlar.

::: definition def:dede-valuation-ring (Değerleme halkası)
$K$ bir cisim olsun. $K$'nin bir $V$ alt halkasına, sıfırdan farklı her $\alpha \in K$ için $\alpha$ ve $\alpha^{-1}$'den en az biri $V$ içinde olduğunda, $K$'nin bir **değerleme halkası** (valuation ring) denir.
:::

::: lean def:dede-valuation-ring
:::

O zaman $K$, $V$'nin kesirler cismidir, çünkü $\alpha = \alpha/1$ ya da $\alpha = 1/\alpha^{-1}$ olur. Bu yüzden bir tamlık bölgesine, kesirler cisminin bir değerleme halkası olduğunda değerleme halkası deriz. $K$ cismi kendisinin bir değerleme halkasıdır. $\mathbb{Z}$ halkası değerleme halkası değildir, çünkü ne $2/3$'ü ne de $3/2$'yi içerir.

::: proposition prop:dede-valuation-local (İlk özellikler)
$V$, $K$'nin bir değerleme halkası olsun.

1. $V$'nin $I$ ve $J$ idealleri için $I \subseteq J$ ya da $J \subseteq I$ olur.
2. $V$ bir yerel halkadır.
3. $V$'nin sonlu üreteçli her ideali esastır.
4. $V$ tam kapalıdır.
:::

::: proof
1. $I \not\subseteq J$ olduğunu varsayalım ve $a \notin J$ olan bir $a \in I$ alalım. $b \in J$ sıfırdan farklı olsun. $a/b \in V$ ise $a = (a/b)b \in J$ olur; bu yanlıştır. Demek ki $b/a \in V$ ve $b = (b/a)a \in I$ olur. O hâlde $J \subseteq I$ olur.
2. $V$ halkası sıfır değildir, dolayısıyla bir maksimal ideali vardır. İki maksimal idealden biri 1. madde gereğince ötekini içerir, dolayısıyla bunlar eşittir.
3. 1\. madde gereğince, verilen üreteçlerden biriyle üretilen ideallerin en büyüğü vardır. Bu, bütün üreteçleri içerir.
4. $\alpha \in K$, $c_i \in V$ ve $n \ge 1$ ile $\alpha^n + c_1\alpha^{n-1} + \dots + c_n = 0$ eşitliğini sağlasın. $\alpha \notin V$ ise $\alpha^{-1} \in V$ olur. Denklemi $\alpha^{-(n-1)}$ ile çarpmak $\alpha = -(c_1 + c_2\alpha^{-1} + \dots + c_n\alpha^{-(n-1)}) \in V$ verir; bu bir çelişkidir.
:::

::: lean prop:dede-valuation-local
:::

## Değerlemeler

$p^n a/b$'nin $n$ üssü, genelde bir sıralı grubun bir elemanı olur. Bir *sıralı değişmeli grup*, $\gamma \le \delta$ iken $\gamma + \varepsilon \le \delta + \varepsilon$ olmasını sağlayan bir tam sıralaması olan bir $\Gamma$ değişmeli grubudur. $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{R}$ ile sözlük sırasıyla $\mathbb{Z}^2$ örneklerdir: $i < i'$ olduğunda ya da $i = i'$ ve $j < j'$ olduğunda $(i, j) < (i', j')$ olur. Böyle bir grupta $n \ge 1$ ile $n\gamma = 0$, $\gamma = 0$ olmasını zorunlu kılar, çünkü $\gamma > 0$ iken $n\gamma > 0$ olur.

::: definition def:dede-valuation (Değerleme, değer grubu)
$K$ bir cisim ve $\Gamma$ bir sıralı değişmeli grup olsun. $K$ üzerinde, değerleri $\Gamma$ içinde olan bir değerleme, her $\alpha, \beta \in K^\times$ için şu koşulları sağlayan bir $v \colon K^\times \to \Gamma$ dönüşümüdür:

1. $v(\alpha\beta) = v(\alpha) + v(\beta)$;
2. $\alpha + \beta \ne 0$ ise $v(\alpha + \beta) \ge \min(v(\alpha), v(\beta))$.

$\Gamma$'nın $v(K^\times)$ alt grubuna $v$'nin **değer grubu** (value group) denir. Değer grubu $\mathbb{Z}$ olan bir değerlemeye **ayrık değerleme** (discrete valuation) denir. $v(0) = \infty$ koyarız; bu, $\Gamma$'nın her elemanından büyüktür.
:::

::: lean def:dede-valuation
:::

$v(1) = 0$ ve $2v(-1) = v(1) = 0$, dolayısıyla $v(-1) = 0$ ve $v(-\alpha) = v(\alpha)$ olur. İki değer farklı olduğunda 2. kuralda eşitlik vardır:
$$ v(\alpha) < v(\beta) \implies v(\alpha + \beta) = v(\alpha) . $$ {#eq:dede-min}
Gerçekten $\alpha = (\alpha + \beta) - \beta$ eşitliği $v(\alpha) \ge \min(v(\alpha + \beta), v(\beta))$ verir. $v(\beta) > v(\alpha)$ olduğundan en küçük değer $v(\alpha + \beta)$'dır, dolayısıyla $v(\alpha) \ge v(\alpha + \beta) \ge v(\alpha)$ olur.

Üç örnek. $\mathbb{Q}$ üzerindeki $p$-adik değerleme, $v_p(p^n a/b) = n$, ayrıktır. $k(x)$ üzerinde $0$'daki sıfır olma mertebesi ayrıktır; $f(0) \ne 0$ ve $g(0) \ne 0$ için $v(x^n f/g) = n$'dir. Her cisim üzerinde *aşikâr değerleme* vardır: her $\alpha \ne 0$ için $v(\alpha) = 0$'dır ve değer grubu $0$'dır.

Sıradaki önerme, değerleme halkaları ile değerlemelerin aynı şey olduğunu söyler. @fig:dede-valuation bunu $\mathbb{Z}_{(p)}$ için gösterir.

::: figure fig:dede-valuation {fig=a7-dede-valuation width=0.85}
$\mathbb{Q}$ üzerindeki $2$-adik değerleme. Her sayı, $\mathbb{Z}$ değer grubundaki değerinin üzerinde durur. Değeri en az $0$ olan içi dolu noktalar $\mathbb{Z}_{(2)}$ değerleme halkasına aittir. Çember içine alınmış $0$ noktası tersinir elemanları taşır, içi boş noktalar ise halkanın dışındaki sayılara aittir.
:::

::: proposition prop:dede-value-group (Değerleme halkaları değerlemelerden gelir)
1. $v$, $K$ üzerinde bir değerleme olsun. O zaman $V = \{\alpha \in K : v(\alpha) \ge 0\}$, $K$'nin bir değerleme halkasıdır. Tersinir elemanları $v(\alpha) = 0$ olan $\alpha$'lardır, maksimal ideali ise $\{\alpha : v(\alpha) > 0\}$'dır.
2. $V$, $K$'nin bir değerleme halkası olsun. $K^\times/V^\times$ grubunu, $\beta/\alpha \in V$ olduğunda $\alpha V^\times \le \beta V^\times$ olacak biçimde sıralayın. Bu bir sıralı değişmeli gruptur ve $K^\times \to K^\times/V^\times$, değerleme halkası $V$ olan bir değerlemedir.
3. $v$ ve $v'$, $K$ üzerinde aynı değerleme halkasına sahip değerlemeler olsun. O zaman $K^\times$ üzerinde $v' = \varphi \circ v$ olan bir $\varphi \colon v(K^\times) \to v'(K^\times)$ sıralı grup izomorfizması vardır.
:::

::: proof
1. İki kural ve $v(-1) = 0$, $V$'nin bir alt halka olduğunu gösterir. $v(\alpha^{-1}) = -v(\alpha)$ olduğundan $\alpha$, $\alpha^{-1}$'den biri $V$ içindedir ve ancak ve ancak $v(\alpha) = 0$ ise her ikisi de $V$ içindedir. Bir yerel halkanın maksimal ideali, tersinir olmayan elemanlarının kümesidir.
2. Bağıntı temsilcilere bağlı değildir. $V$ çarpma altında kapalı olduğundan geçişkendir, $V$ içindeki $\beta/\alpha$ ve $\alpha/\beta$ tersinir olduğundan ters simetriktir. $V$ bir değerleme halkası olduğundan tam sıralamadır ve çarpmayla uyumludur. 2. kural için $v(\alpha) \le v(\beta)$ olsun. O zaman $(\alpha + \beta)/\alpha = 1 + \beta/\alpha \in V$, dolayısıyla $v(\alpha + \beta) \ge v(\alpha)$ olur. Değeri en az $v(1)$ olan elemanlar $V$'nin elemanlarıdır.
3. 1\. madde gereğince iki dönüşümün de çekirdeği $V^\times$'dir, dolayısıyla iki değer grubu da grup olarak $K^\times/V^\times$'dir. İkisinde de $v(\alpha) \le v(\beta)$, $\beta/\alpha \in V$ demektir.
:::

::: lean prop:dede-value-group
:::

Demek ki $V$'nin değer grubundan söz edebiliriz. Bu grup ancak ve ancak $V = K$ ise $0$'dır. Sıradaki örneğin, $\mathbb{R}$'nin bir alt grubu olmayan bir değer grubu vardır.

::: example ex:dede-lex (Değer grubu $\mathbb{Z}^2$ olan bir değerleme)
$K = k(x, y)$ olsun. Sıfırdan farklı bir $f = \sum c_{ij}x^iy^j$ polinomu için $v(f)$, $\mathbb{Z}^2$ üzerindeki sözlük sırasında $c_{ij} \ne 0$ olan en küçük $(i, j)$ çifti olsun. $f$ ve $g$'nin en küçük terimlerinin çarpımı $fg$'nin en küçük terimidir, dolayısıyla $v(fg) = v(f) + v(g)$ olur. $f + g$'nin bir terimi $f$'nin ya da $g$'nin bir terimidir, dolayısıyla 2. kural geçerlidir. $v(f/g) = v(f) - v(g)$ koyun. Bu, kesre bağlı değildir ve iki kesri ortak bir paydaya getirdikten sonra 2. kural polinom durumundan çıkar. $v(x) = (1, 0)$ ve $v(y) = (0, 1)$'dir, dolayısıyla değer grubu $\mathbb{Z}^2$'dir.

$V$ değerleme halkası olsun. Her pozitif değer en az $(0, 1)$'dir, dolayısıyla maksimal ideal $(y)$'dir. Ama her $n$ için $v(x) > nv(y)$'dir, dolayısıyla $x$, $y$'nin her kuvvetiyle bölünür (@fig:dede-lex).
$$ (x) \subset (x/y) \subset (x/y^2) \subset \cdots $$
zincirinde her adım kesindir, dolayısıyla $V$ Noether halkası değildir. $0$ ile birlikte, değerinin birinci koordinatı pozitif olan elemanlar, bu zincirin birleşimi olan bir $\mathfrak{p}$ asalı oluşturur ve $0 \subset \mathfrak{p} \subset (y)$ olur. Demek ki $\dim V \ge 2$'dir. @exr:dede-lex, $V$'yi yerine koymayla betimler.
:::

::: figure fig:dede-lex {fig=a7-dede-lex width=0.6}
Sözlük sırasıyla $\mathbb{Z}^2$ değer grubu; $x$'in değeri $(1, 0)$, $y$'nin değeri $(0, 1)$'dir. Boyalı bölgedeki içi dolu noktalar, en az $0$ olan değerlerdir: orijin, onun yukarısındaki noktalar ve sağındaki her şey. İçi boş noktalar negatiftir. $x$'in değeri $y, y^2, y^3$ ve ötekilerin değerlerinin hepsinden büyüktür.
:::

## Her yerel halka bir değerleme halkasının altındadır

$B \subseteq C$, maksimal idealleri $\mathfrak{m}_B$ ve $\mathfrak{m}_C$ olan yerel halkalar olsun. $\mathfrak{m}_C \cap B = \mathfrak{m}_B$ olduğunda $C$, $B$'ye *baskındır* deriz. Bunun için $\mathfrak{m}_B \subseteq \mathfrak{m}_C$ olması yeter, çünkü o zaman $\mathfrak{m}_C \cap B$, $B$'nin $\mathfrak{m}_B$'yi içeren bir has idealidir. Örneğin $\mathbb{Z}_{(p)}$'ye $\mathbb{Z}_{(p)}$ baskındır, $\mathbb{Q}$ ise baskın değildir.

::: theorem thm:dede-existence (Değerleme halkalarının varlığı)
$K$ bir cisim ve $A$, $K$'nin yerel halka olan bir alt halkası olsun. O zaman $K$'nin, $A$'yı içeren ve $A$'ya baskın olan bir $V$ değerleme halkası vardır.
:::

::: proof
Plan, baskınlık sıralamasında olabildiğince büyük bir yerel alt halka almak ve onun bir değerleme halkası olduğunu göstermektir.

*Maksimal bir halka vardır.* $S$, $K$'nin $A$'ya baskın olan yerel alt halkalarının, baskınlıkla sıralanmış kümesi olsun. $A$'yı içerir. $(B_i)$, $S$ içinde maksimal idealleri $\mathfrak{m}_i$ olan boş olmayan bir zincir olsun ve $C = \bigcup B_i$ ile $\mathfrak{n} = \bigcup \mathfrak{m}_i$ koyun. O zaman $C$ bir alt halka ve $\mathfrak{n}$, $C$'nin bir idealidir, çünkü sonlu sayıda eleman ortak bir $B_i$ içindedir. $c \in B_i$, $\mathfrak{n}$ içinde değilse $c \notin \mathfrak{m}_i$ olur, dolayısıyla $c$, $B_i$'nin ve $C$'nin tersinir bir elemanıdır. Ayrıca $1 \notin \mathfrak{n}$'dir. Demek ki $C$, maksimal ideali $\mathfrak{n}$ olan bir yerel halkadır ve $\mathfrak{m}_i \subseteq \mathfrak{n}$ olduğundan her $B_i$'ye baskındır. [[zorns-lemma|Zorn lemması]] gereğince $S$'nin, maksimal ideali $\mathfrak{m}$ olan bir $V$ maksimal elemanı vardır.

*İki idealden biri has idealdir.* $\alpha \in K$ sıfırdan farklı olsun. $\mathfrak{m}V[\alpha] \ne V[\alpha]$ ya da $\mathfrak{m}V[\alpha^{-1}] \ne V[\alpha^{-1}]$ olduğunu ileri sürüyoruz. Öyle olmadığını varsayalım. O zaman, bütün $a_i, b_j \in \mathfrak{m}$ olmak üzere şu denklemler vardır:
$$ 1 = a_0 + a_1\alpha + \dots + a_r\alpha^r, \qquad 1 = b_0 + b_1\alpha^{-1} + \dots + b_s\alpha^{-s} $$ {#eq:dede-two-equations}
$r$ ve $s$'yi olabildiğince küçük alın. $1 \notin \mathfrak{m}$ olduğundan her ikisi de en az $1$'dir. Gerekirse $\alpha$ ile $\alpha^{-1}$'in yerini değiştirerek $r \ge s$ olduğunu varsayabiliriz. $1 - b_0$ elemanı $V$'nin tersinir bir elemanıdır. Demek ki ikinci denklem, $\alpha^r(1 - b_0)^{-1}$ ile çarpılınca şunu verir:
$$ \alpha^r = c_1\alpha^{r-1} + \dots + c_s\alpha^{r-s}, \qquad c_j = (1 - b_0)^{-1}b_j \in \mathfrak{m} . $$
Bunu birinci denklemin $a_r\alpha^r$ teriminde yerine koyun. Sonuç, aynı biçimde ama daha küçük bir $r$ ile bir denklemdir; bu bir çelişkidir.

*Maksimal halka bir değerleme halkasıdır.* Gerekirse $\alpha$ ile $\alpha^{-1}$'in yerini değiştirerek $\mathfrak{m}V[\alpha] \ne V[\alpha]$ olsun. $V[\alpha]$'nın, $\mathfrak{m}V[\alpha]$'yı içeren bir $\mathfrak{n}$ maksimal idealini seçin. O zaman $V[\alpha]_{\mathfrak{n}} \subseteq K$ yerelleştirmesi, maksimal ideali $\mathfrak{m}$'yi içeren bir yerel halkadır, dolayısıyla $V$'ye baskındır. Maksimallik gereğince $V$'ye eşittir. Demek ki $\alpha \in V$ olur.
:::

::: lean thm:dede-existence
:::

$\mathfrak{p}$, $K$'nin herhangi bir $A$ alt halkasının bir asalı ise $A_{\mathfrak{p}}$ için teorem, $K$'nin, maksimal idealinin $A$ ile kesişimi $\mathfrak{p}$ olan bir $V \supseteq A$ değerleme halkasını verir.

::: corollary cor:dede-intersection (Bir kesişim olarak tam kapanış)
$A$, bir $K$ cisminin bir alt halkası olsun. $A$'nın $K$ içindeki tam kapanışı, $K$'nin $A$'yı içeren bütün değerleme halkalarının kesişimidir.
:::

::: proof
$\alpha \in K$, $A$ üzerinde tam ve $V \supseteq A$, $K$'nin bir değerleme halkası ise $\alpha$, $V$ üzerinde tamdır, dolayısıyla @prop:dede-valuation-local gereğince $\alpha \in V$ olur. Karşıtı için $\alpha$, $A$ üzerinde tam olmasın. @exr:dede-intersection, $K$'nin, $A[\alpha^{-1}]$'i içeren ve maksimal idealinde $\alpha^{-1}$ bulunan bir değerleme halkasını bulur. Bu halka $\alpha$'yı içermez.
:::

::: lean cor:dede-intersection
:::

$A = \mathbb{Z}$ ve $K = \mathbb{Q}$ için değerleme halkaları $\mathbb{Q}$ ve $\mathbb{Z}_{(p)}$ halkalarıdır. Bunu görmek için $V \ne \mathbb{Q}$'nun maksimal ideali $\mathfrak{m}$ olsun. $V$, $\mathbb{Z}$'yi içerir ve $\mathfrak{m} \cap \mathbb{Z}$ bir asal idealdir. Bu ideal $0$ değildir, çünkü öyle olsaydı sıfırdan farklı bütün tam sayılar $V$'nin tersinir elemanları olurdu. Demek ki bir $p$ asalı için $(p)$'dir ve $\mathbb{Z}_{(p)} \subseteq V$ olur. $V$ daha büyük olsaydı, $n \ge 1$ ve $u$, $\mathbb{Z}_{(p)}$'nin tersinir bir elemanı olmak üzere bir $p^{-n}u$ içerirdi, dolayısıyla $p^{-1} \in V$ olurdu; bu, $p \in \mathfrak{m}$ ile çelişir. O zaman sonuç, paydasını hiçbir asalın bölmediği bir kesrin tam sayı olduğunu söyler.

::: check chk:dede-valuation
1. @ex:dede-lex örneğindeki değerleme halkasında $y/x$, $x/y$ ve $(x + y)/y$'den hangileri eleman, hangileri tersinir elemandır?
2. $v_2(12/5 + 3/4)$'ü @eq:dede-min ile bulun.
3. $\mathbb{Z}_{(2)} \cap \mathbb{Z}_{(3)}$, $\mathbb{Q}$'nun bir değerleme halkası mıdır?
:::
