---
title: Kuazi izometriler
source: content/G17-geometric-group-theory/02-quasi-isometries/02-qiso-definition.md
source_hash: "85b738ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:qiso-embedding (Kuazi izometrik gömme)
$L \geq 1$ ve $C \geq 0$ olsun. Metrik uzaylar arasındaki bir $f \colon X \to Y$ dönüşümüne $(L, C)$ sabitleriyle bir **kuazi izometrik gömme** (quasi-isometric embedding) denir, eğer bütün $x, x' \in X$ için şu sağlanıyorsa:
$$ \frac1L d(x, x') - C \leq d(f(x), f(x')) \leq L \, d(x, x') + C . $$ {#eq:qiso-embedding}
:::

::: definition def:qiso-quasi-isometry (Kuazi izometri)
$(L, C)$ sabitleriyle bir **kuazi izometri** (quasi-isometry), bu sabitlerle bir $f \colon X \to Y$ kuazi izometrik gömmesidir, öyle ki $Y$'nin her noktasının $f(X)$'in bir noktasına uzaklığı en çok $C$'dir. İki metrik uzayın birinden ötekine bir kuazi izometri varsa bu uzaylara kuazi izometrik denir.
:::

::: example ex:qiso-rounding (Aşağı yuvarlama)
$f \colon \mathbb{R} \to \mathbb{Z}$, $f(x) = \lfloor x \rfloor$ dönüşümü $|x - y| - 1 < |f(x) - f(y)| < |x - y| + 1$ eşitsizliğini sağlar ve örtendir. Bu dönüşüm $L = 1$ ve $C = 1$ ile bir kuazi izometridir. $\mathbb{Z} \to \mathbb{R}$ içermesinin sabitleri $L = 1$ ve $C = \frac12$'dir. Aynı şekilde, $G$'nin $\mathrm{Cay}(G, S)$ içine içermesinin sabitleri $(1, \frac12)$'dir. Demek ki bir grubun yerine onun Cayley çizgesini koyabiliriz.
:::

::: example ex:qiso-plane (Grup ve düzlem)
$\mathbb{Z}^2$ üzerinde $(1, 0)$ ve $(0, 1)$ için kelime metriğini alalım. Cauchy ile Schwarz'ın eşitsizliği gereğince şu sağlanır:
$$ \frac{1}{\sqrt2} \big( |x| + |y| \big) \leq \sqrt{x^2 + y^2} \leq |x| + |y| . $$
Demek ki $\mathbb{Z}^2 \to \mathbb{R}^2$ içermesi @eq:qiso-embedding eşitsizliğini $L = \sqrt2$ ve $C = 0$ ile sağlar ve $(n, n)$ noktaları $L$'nin daha küçük olamayacağını gösterir. Düzlemin her noktasının $\mathbb{Z}^2$'ye uzaklığı en çok $\frac{\sqrt2}{2}$'dir, bu yüzden içerme $(\sqrt2, \frac{\sqrt2}{2})$ sabitleriyle bir kuazi izometridir.
:::

## Dönüş yolu

Bir kuazi izometrinin genel olarak tersi yoktur, ama geriye doğru, neredeyse ters olan bir dönüşümü vardır.

::: proposition prop:qiso-inverse (Kuazi ters)
$f \colon X \to Y$, $(L, C)$ sabitleriyle bir kuazi izometri olsun. O zaman öyle bir $g \colon Y \to X$ dönüşümü vardır ki $d(f(g(y)), y) \leq C$ eşitsizliği bütün $y \in Y$ için sağlanır. Böyle her $g$, $(L, 3LC)$ sabitleriyle bir kuazi izometridir ve $d(g(f(x)), x) \leq 2LC$ eşitsizliği bütün $x \in X$ için sağlanır.
:::

::: proof
$y \in Y$ için $g(y)$, $d(f(x), y) \leq C$ koşulunu sağlayan bir $x$ noktası olsun. $y, y' \in Y$ alalım. Üçgen eşitsizliği gereğince $d(f(g(y)), f(g(y')))$ ile $d(y, y')$ arasındaki fark en çok $2C$'dir. @eq:qiso-embedding içindeki alt sınır şunu verir:
$$ d(g(y), g(y')) \leq L \big( d(y, y') + 2C + C \big) = L \, d(y, y') + 3LC . $$
Üst sınır $d(y, y') \leq L \, d(g(y), g(y')) + C + 2C$ verir, dolayısıyla $d(g(y), g(y')) \geq \frac1L d(y, y') - 3C$ olur. $x \in X$ için $f(g(f(x)))$ ve $f(x)$ noktaları arasındaki uzaklık en çok $C$'dir, dolayısıyla $d(g(f(x)), x) \leq L(C + C) = 2LC$ olur. Demek ki $X$'in her noktasının, en çok $2LC$ uzaklıkta, $g(Y)$ içinde bir noktası vardır.
:::

Bir $g \colon Y \to X$ dönüşümüne $f$'nin bir **kuazi ters**i (quasi-inverse) denir, eğer öyle bir $K$ sabiti varsa ki $d(g(f(x)), x) \leq K$ ve $d(f(g(y)), y) \leq K$ eşitsizlikleri bütün $x$ ve $y$ için sağlansın.

$f_1$ ve $f_2$, $(L_1, C_1)$ ve $(L_2, C_2)$ sabitleriyle kuazi izometrik gömmeler ise $f_2 \circ f_1$ de şu sabitlerle bir kuazi izometrik gömmedir:
$$ (L_1 L_2, \; L_2 C_1 + C_2) . $$ {#eq:qiso-composite}
Her ikisi de kuazi izometri ise $f_2 \circ f_1$ de öyledir. Bu, @exr:qiso-composite alıştırmasıdır. @prop:qiso-inverse ile birlikte bundan, kuazi izometrik olmanın bir denklik bağıntısı olduğu çıkar.

## Gruplar

::: proposition prop:qiso-first (Üreteçler, sonlu indeks, sonlu çekirdekler)
$G$ sonlu üreteçli bir grup olsun.

1. $S$ ve $S'$, $G$'nin sonlu üreteç kümeleri ise $S$ metriğiyle alınan $G$'den $S'$ metriğiyle alınan $G$'ye özdeşlik dönüşümü bir kuazi izometridir.
2. $H$ sonlu indeksli bir alt grup ise $H$ sonlu üreteçlidir ve $H \to G$ içermesi bir kuazi izometridir.
3. $N$ sonlu bir normal alt grup ise $p \colon G \to G/N$ izdüşümü bir kuazi izometridir.
:::

::: proof
1. Bu, $C = 0$ ile @prop:wmet-change-generators önermesidir.

2. $Ht$ yan kümelerinin $t_1, \dots, t_k$ temsilcilerini seçelim ve $D$, $|t_i|$ sayılarının en büyüğü olsun. $g = h t_i$ ise $d(g, h) = |t_i^{-1}| \leq D$ olur, dolayısıyla $G$'nin her noktasının $H$'ye uzaklığı en çok $D$'dir. $S_H$, $H$ içinde $|h| \leq 2D + 1$ olan bütün $h \neq 1$ elemanlarının sonlu kümesi olsun. $h \in H$ ve $n = |h|$ olsun ve $1 = g_0, g_1, \dots, g_n = h$ en kısa bir yolun köşeleri olsun. $d(g_i, h_i) \leq D$ olacak şekilde $h_i \in H$ seçelim; burada $h_0 = 1$ ve $h_n = h$ olsun. O zaman $|h_{i-1}^{-1} h_i| = d(h_{i-1}, h_i) \leq 2D + 1$ olur. Demek ki $h$, $S_H \cup \{ 1 \}$ kümesinin $n$ elemanının çarpımıdır. Dolayısıyla $S_H$, $H$'yi üretir ve $|h|_{S_H} \leq |h| \leq (2D + 1) |h|_{S_H}$ olur. İçermenin sabitleri $(2D + 1, D)$'dir. Madde 1 gereğince $H$'nin üreteç kümesinin seçimi önemli değildir.

3. $S$, $G$'yi üretsin ve $G/N$ için $p(S)$ üreteç kümesini alalım. $M$, $n \in N$ için $|n|$ sayılarının en büyüğü olsun. O zaman $|p(g)| \leq |g|$ olur. $p(g)$ için $|p(g)|$ uzunluğundaki bir kelime, $n \in N$ olmak üzere bir $g' = gn$ elemanı için $S$ üzerindeki bir kelimenin görüntüsüdür, dolayısıyla $|g| \leq |g'| + |n^{-1}| \leq |p(g)| + M$ olur. $p$ örten olduğu için $(1, M)$ sabitleriyle bir kuazi izometridir.
:::

Madde 2 gereğince ortak ölçülebilir gruplar kuazi izometriktir (@def:wmet-commensurable). Sonlu bir grup bir noktaya kuazi izometriktir.

## Farklı dereceli ağaçlar

Bir çizgenin mükemmel eşlemesi, her köşe bu ayrıtların tek bir tanesinin ucu olacak şekilde bir ayrıt kümesidir (@fig:qiso-trees).

::: figure fig:qiso-trees {fig=g17-qiso-trees width=1.0}
(a) Merkezdeki ayrıtın orta noktasından $5$ uzaklığına kadar $T_3$ ağacı; mükemmel bir eşleme kalın çizgilerle gösterilmiştir. (b) Her kalın ayrıt bir nokta olmuştur. Sonuç, $T_4$'ün bir parçasıdır. (a) içindeki iki büyük köşe, (b) içindeki büyük köşeye gider.
:::

::: proposition prop:qiso-trees (Derecesi 3 ve 4 olan ağaçlar)
$T_3$'ün mükemmel bir eşlemesi vardır. Eşlemenin her ayrıtı bir noktaya büzülürse $T_3$, $T_4$ olur. Köşeler üzerinde bu dönüşüm, $L = 2$ ve $C = 1$ sabitleriyle bir kuazi izometridir.
:::

::: proof
Bir $o$ köşesini sabit tutalım. $n = 0, 1, 2, \dots$ adımlarında, seçilen ayrıtların ortak ucu olmayacak şekilde ayrıtlar seçeriz. Adım $n$'den sonra, $o$'ya uzaklığı en çok $n$ olan her köşe seçilmiş bir ayrıtın ucudur ve seçilmiş her ayrıtın böyle bir köşesi vardır. Adım $0$'da $o$'daki bir ayrıtı seçelim. Adım $n \geq 1$'de, $n$ uzaklığında olup henüz seçilmiş ayrıtı olmayan her $v$ köşesini alalım ve $v$'den, $n + 1$ uzaklığındaki iki komşusundan birine giden bir ayrıt seçelim. Farklı $v$ köşelerinin orada farklı komşuları vardır. Seçilen bütün ayrıtlar birlikte mükemmel bir eşlemedir.

$Q$, eşleme ayrıtları büzülünce geriye kalan çizge olsun. Köşeleri eşleme ayrıtları, ayrıtları ise $T_3$'ün öteki ayrıtlarıdır. Bir eşleme ayrıtının her ucunda iki ayrıt daha vardır, dolayısıyla $Q$'da derece $3 + 3 - 2 = 4$ olur. $T_3$ bağlantılı olduğu için $Q$ bağlantılıdır.

$Q$'da geri dönüşü olmayan bir yol, $T_3$'teki böyle bir yoldan gelir: iki adım bir eşleme ayrıtının iki farklı ucuna değiyorsa, bu adımların arasına o ayrıtı koyalım. $Q$'da uzunluğu en az $1$ olan kapalı bir yolun geri dönüşü olmadığını varsayalım. Bu yolun $T_3$'teki yolu aynı eşleme ayrıtında başlar ve biterdi. Bir ağaçta geri dönüşü olmayan bir yol, uçları arasındaki böyle biricik yoldur, dolayısıyla bu yol bir nokta ya da bu eşleme ayrıtı olurdu. Ama yol başka ayrıtlar içerir. Demek ki $Q$ bir ağaçtır ve $Q = T_4$ olur.

$T_3$'ün iki $u, v$ köşesi arasındaki yolun uzunluğu $n$ olsun ve bu yol $m$ eşleme ayrıtı içersin. Bunların herhangi ikisi yolda komşu değildir, dolayısıyla $m \leq \frac{n+1}{2}$ olur. Görüntünün geri dönüşü yoktur ve uzunluğu $n - m$'dir. Demek ki $\bar{u}, \bar{v}$ görüntüleri $\frac{n}{2} - \frac12 \leq d(\bar{u}, \bar{v}) \leq n$ eşitsizliğini sağlar ve $T_4$'ün her köşesi bir görüntüdür.
:::

::: example ex:qiso-free-product (Gruplarla ikinci bir ispat)
$G = \langle a, b, c \mid a^2, b^2, c^2 \rangle$, yani mertebesi $2$ olan üç grubun serbest çarpımı olsun. Her eleman, hiçbir harfin kendisiyle yan yana durmadığı tek bir kelimedir. $g$ ile $gs$ arasında $s = s^{-1}$ üreteci için bir ayrıt alınırsa Cayley çizgesi $T_3$ olur. Çift uzunluktaki kelimeler, indeksi $2$ olan bir $K$ alt grubudur. $bc = x^{-1}y$ olduğu için bu alt grubu $x = ab$ ve $y = ac$ üretir.

$K$, $x$ ve $y$ üzerinde serbesttir. $x = ab$, $y = ac$, $x^{-1} = ba$ ve $y^{-1} = ca$ ile yazılan indirgenmiş bir kelimede yalnızca $aa$ çiftleri sadeleşebilir ve böyle bir çiftin yanındaki harfler $b$ ve $c$'dir. Demek ki bütün $b$ ve $c$ harfleri kalır ve kelime $1$ değildir. $K$'nin $x, y$ için Cayley çizgesi $T_4$'tür. @prop:qiso-first önermesinin 2 numaralı maddesi gereğince $T_3$ ve $T_4$ kuazi izometriktir. $a$ harfini taşıyan ayrıtlar mükemmel bir eşlemedir.
:::

$F_2$'de indeksi $k$ olan bir alt grup, rankı $k + 1$ olan serbest bir gruptur (@prop:pres-schreier-index). Demek ki sonlu rankı en az $2$ olan bütün serbest gruplar kuazi izometriktir.

::: pitfall
$L$ ve $C$ sabitleri bütün nokta çiftleri için aynı anda geçerli olmalıdır. $\mathbb{R}$ üzerindeki $f(x) = x^2$ dönüşümünün her sınırlı aralıkta bir $L$ sınırı vardır, ama $\mathbb{R}$'nin tamamı için bir sınırı yoktur (@exr:qiso-square).
:::

::: check chk:qiso-definition
1. $\mathbb{Z}^2 \to \mathbb{R}^2$ içermesinin bir kuazi tersini verin. Bu dönüşüm $\mathbb{R}^2$'nin bir noktasını en çok ne kadar uzağa taşır?
2. @prop:qiso-first önermesinin ispatı, üreteci $1$ olan $G = \mathbb{Z}$ içindeki $H = 2\mathbb{Z}$ için hangi $L$ ve $C$ değerlerini verir? $H$'nin üreteci $2$ ise $C = 0$ ile en iyi $L$ hangisidir?
3. @prop:qiso-trees önermesinde, uzunluğu $5$ olan hangi yolların görüntüsü en kısadır?
:::
