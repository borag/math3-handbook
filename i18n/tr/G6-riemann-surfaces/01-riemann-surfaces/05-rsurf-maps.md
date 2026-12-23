---
title: "Holomorf dönüşümler"
source: content/G6-riemann-surfaces/01-riemann-surfaces/05-rsurf-maps.md
source_hash: "dd8fb6a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki Riemann yüzeyi arasındaki bir dönüşüm, haritalarda holomorf ise holomorftur. Bu kısım böyle bir dönüşümün her noktanın yakınında $z \mapsto z^k$'ye benzediğini ispatlar, kompakt yüzeyler için sonuçlarını çıkarır ve $\mathbb{P}^1$'in ve $\mathbb{C}$'nin otomorfizmalarını bulur.

## Holomorf dönüşümler ve yerel normal biçim

::: definition def:rsurf-holomorphic-map (Holomorf dönüşüm)
$X$ ve $Y$ Riemann yüzeyleri olsun. $X$'in her $\varphi \colon U \to V$ haritası ve $Y$'nin her $\psi \colon U' \to V'$ haritası için $\psi \circ F \circ \varphi^{-1}$, $\varphi(U \cap F^{-1}(U'))$ üzerinde holomorf ise, sürekli bir $F \colon X \to Y$ dönüşümüne **holomorf dönüşüm** (holomorphic map) denir. Tersi holomorf olan birebir örten bir holomorf dönüşüme **biholomorf dönüşüm** (biholomorphic map) denir. $X$'in bir otomorfizması, $X$'ten kendisi üzerine giden biholomorf bir dönüşümdür ve otomorfizmalar bileşke altında bir $\operatorname{Aut}(X)$ grubu oluşturur.
:::

::: lean def:rsurf-holomorphic-map
:::

Fonksiyonlarda olduğu gibi, $X$'in bir atlasını ve $Y$'nin bir atlasını kontrol etmek yeter. $X$ üzerindeki holomorf bir fonksiyon $\mathbb{C}$'ye giden holomorf bir dönüşümdür ve holomorf dönüşümlerin bileşkesi holomorftur. $X$'in haritaları, $\mathbb{C}$'nin açık kümeleri üzerine giden biholomorf dönüşümlerdir. $\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$ bölüm dönüşümü holomorftur; @ex:rsurf-cylinder içindeki $E$ dönüşümü de holomorftur, üstelik biholomorftur.

$X$'in boş olmayan bir açık kümesi üzerinde sabit olan bir $F$ holomorf dönüşümü sabittir. Gerçekten de $q$ bu değer olsun ve $A$, $F^{-1}(q)$'nun içi olsun. $x$, $A$'nın kapanışındaysa süreklilik gereğince $F(x) = q$ olur. $x$'teki ve $q$'daki haritalarda $\psi \circ F \circ \varphi^{-1}$ fonksiyonu bir diskin açık bir parçası üzerinde, dolayısıyla @thm:cif-identity gereğince bütün disk üzerinde sabittir. Demek ki $A$ hem açık hem kapalıdır ve $X$ bağlantılı olduğundan $X$'e eşittir.

::: theorem thm:rsurf-local-normal-form (Yerel normal biçim)
$F \colon X \to Y$ sabit olmayan bir holomorf dönüşüm ve $p \in X$ olsun. O zaman biricik bir $k \ge 1$ tam sayısı, $p$ merkezli bir $z$ haritası ve $F(p)$ merkezli bir $w$ haritası vardır ki $F$ bu haritalarda
$$ w = z^k $$ {#eq:rsurf-normal-form}
olarak okunur. $F(p)$ yakınındaki, $F(p)$'den farklı her noktanın $p$ yakınında tam $k$ tane ters görüntüsü vardır.
:::

::: proof
$p$ merkezli bir $\varphi$ haritası ve $F(p)$ merkezli bir $w$ haritası alın ve $0$ yakınında $g = w \circ F \circ \varphi^{-1}$ olsun. O zaman $g(0) = 0$'dır ve yukarıdaki paragraf gereğince $g$, $0$ yakınında sabit değildir. Demek ki $g$'nin $0$'da, bir $k \ge 1$ mertebeli bir sıfırı vardır. @thm:argp-local-form gereğince $0$ çevresindeki bir disk üzerinde $h(0) = 0$ ve $h'(0) \ne 0$ olmak üzere $g = h^k$ olur. Demek ki $h$ daha küçük bir disk üzerinde yalınkattır, tersi @thm:argp-inverse gereğince holomorftur ve $z = h \circ \varphi$, $p$ merkezli bir haritadır. $u = \varphi(x)$ ve $z = h(u)$ ise $w(F(x)) = g(u) = h(u)^k = z^k$ olur; bu, @eq:rsurf-normal-form eşitliğidir. $0$ yakınındaki bir $w_0 \neq 0$ noktasının ters görüntüleri tam olarak $z^k = w_0$ olan $k$ tane $z$'dir ve hepsi $0$ yakınındadır. Bu sayı bütün haritalar için aynıdır, bu yüzden $k$ biriciktir.
:::

::: lean thm:rsurf-local-normal-form
:::

@fig:rsurf-local-form, $k = 3$ durumunu gösterir.

::: figure fig:rsurf-local-form {fig=g6-rsurf-local-form width=0.9}
$w = z^3$ yerel normal biçimi. (a) $z$-diskinde, her biri bir ışın çıkarılmış $w$-diskinin tamamı üzerine gönderilen, açısı $2 \pi / 3$ olan üç dilim ve $w_0 = 0.5 i$ noktasının üç ters görüntüsü. (b) $w_0$ ile birlikte $w$-diski. $z$-diskinde $0$'ın çevresindeki küçük bir çember, $0$'ın çevresinde üç kez dolanan bir çembere gider.
:::

@eq:rsurf-normal-form biçimine $F$'nin $p$'deki **yerel normal biçim**i (local normal form), $k$ tam sayısına da $F$'nin $p$'deki *katlılığı* denir. Katlılık haritalarda $g$'nin $0$'daki sıfırının mertebesidir, bu yüzden ancak ve ancak $g'(0) \neq 0$ ise $1$'dir. Bölüm 2, $k > 1$ olan noktaları sayar. Birebir olan bir holomorf dönüşüm için her noktada $k = 1$'dir, bu yüzden yerel bir biholomorfizmadır ve tersi @thm:argp-inverse gereğince haritalarda holomorftur. Demek ki birebir örten bir holomorf dönüşüm biholomorftur.

## Sonuçlar

::: theorem thm:rsurf-open-mapping (Açık dönüşüm teoremi)
Sabit olmayan bir $F \colon X \to Y$ holomorf dönüşümü açıktır.
:::

::: proof
$W \subseteq X$ açık ve $p \in W$ olsun. @thm:rsurf-local-normal-form teoreminin haritalarında, $|z| < r$ diski $W$ içinde olmak üzere, bu diskin görüntüsü $|w| < r^k$ diskidir. Demek ki $F(W)$, $F(p)$'nin bir komşuluğunu içerir.
:::

::: lean thm:rsurf-open-mapping
:::

::: proposition prop:rsurf-onto (Kompakt bir yüzeyden giden dönüşümler)
$X$ kompakt olsun ve $F \colon X \to Y$ holomorf olsun, sabit olmasın. O zaman $F$ örtendir ve $Y$ kompakttır.
:::

::: proof
$F(X)$ görüntüsü @thm:rsurf-open-mapping gereğince açıktır. Kompakttır, bu yüzden $Y$ Hausdorff uzayında kapalıdır. Boş değildir ve $Y$ bağlantılıdır, dolayısıyla $F(X) = Y$ olur ve $Y$, $X$'in sürekli bir görüntüsü olarak kompakttır.
:::

::: lean prop:rsurf-onto
:::

$\mathbb{C}$ kompakt olmadığından bu önerme @thm:rsurf-compact-constant teoremini yeniden verir. $\mathbb{P}^1$'den ya da bir simitten giden sabit olmayan bir holomorf dönüşümün yalnızca kompakt bir yüzeye gidebileceğini de gösterir.

::: proposition prop:rsurf-meromorphic-maps (Meromorf fonksiyonlar küreye giden dönüşümlerdir) {lean="none: the statement is about maps to the Riemann sphere, which Mathlib does not make a complex manifold"}
$X$ bir Riemann yüzeyi olsun. $f$'nin kutuplarında $F(p) = \infty$ almak, $X$ üzerindeki $f$ meromorf fonksiyonlarından, $\infty$ sabiti olmayan $F \colon X \to \mathbb{P}^1$ holomorf dönüşümlerine birebir örten bir eşleme verir.
:::

::: proof
$f$, kutupları $P$ olan bir meromorf fonksiyon olsun. $F$ dönüşümü süreklidir, çünkü her kutupta $|f(x)| \to \infty$ olur. $P$ dışında, @eq:rsurf-sphere-charts içindeki $\varphi_0$ haritasında $F$, $f$'dir. Bir $p$ kutbunun yakınında, $\varphi_1$ haritasında $1/f$'dir; bu, $p$ yakınında holomorftur ve $p$'deki değeri $0$'dır. Demek ki $F$ holomorftur. Tersine, $F$ holomorf olsun ve $\infty$ sabiti olmasın. @thm:rsurf-local-normal-form teoreminden önceki paragraf gereğince $F$ hiçbir açık küme üzerinde $\infty$ değildir ve yerel normal biçim gereğince $P = F^{-1}(\infty)$ kümesinin yığılma noktası yoktur. $X \setminus P$ üzerindeki $f = F$ fonksiyonu holomorftur ve $p \in P$ yakınında $1/f = \varphi_1 \circ F$ fonksiyonu holomorftur, $p$'de de bir sıfırı vardır. Demek ki $f$'nin $p$'de bir kutbu vardır.
:::

Demek ki @prop:rsurf-onto gereğince, kompakt bir $X$ yüzeyi üzerindeki meromorf bir fonksiyon, sabit olmadıkça $\mathbb{P}^1$'deki her değeri alır. @prop:rsurf-sphere-functions gereğince bir $p/q$ rasyonel fonksiyonu $\mathbb{P}^1 \to \mathbb{P}^1$ holomorf dönüşümüdür.

## Otomorfizmalar

::: theorem thm:rsurf-automorphisms (En basit yüzeylerin otomorfizmaları) {lean="none: part 1 needs the Riemann sphere as a complex manifold, which Mathlib does not have, and Mathlib does not describe all the automorphisms of the plane and of the disc"}
1. $\mathbb{P}^1$'in otomorfizmaları, $ad - bc \neq 0$ olmak üzere $z \mapsto (az + b)/(cz + d)$ [[mobius-transformation|Möbius dönüşümleridir]].
2. $\mathbb{C}$'nin otomorfizmaları, $a \neq 0$ olmak üzere $z \mapsto az + b$ dönüşümleridir.
3. $\mathbb{D}$'nin otomorfizmaları, $a \in \mathbb{D}$ ve $\theta \in \mathbb{R}$ olmak üzere $e^{i \theta} (z - a)/(1 - \bar{a} z)$ dönüşümleridir; $H$'ninkiler ise $a, b, c, d$ gerçek ve $ad - bc = 1$ olmak üzere $(az + b)/(cz + d)$ dönüşümleridir.
:::

::: proof
Madde 2. $F$, $\mathbb{C}$'nin bir otomorfizması, yani birebir bir tam fonksiyon olsun. $\infty$'un $F$'nin esaslı bir tekil noktası olduğunu varsayın. $F(\{ |z| < 1 \})$ kümesi @thm:rsurf-open-mapping gereğince açıktır ve boş değildir. $F(1/w)$'ye uygulanan @thm:laur-casorati-weierstrass gereğince $F(\{ |z| > 1 \})$ kümesi yoğundur, bu yüzden $F(\{ |z| < 1 \})$ ile kesişir. Bu, birebirlikle çelişir. Demek ki $F$ sabit olmadığından $\infty$ bir kutuptur ve @thm:laur-entire-polynomial gereğince $F$, bir $m \ge 1$ dereceli bir polinomdur. $m \ge 2$ ise $F'$'nin bir $z_0$ sıfırı vardır ve $F$'nin $z_0$'daki katlılığı en az $2$'dir. O zaman @thm:rsurf-local-normal-form gereğince $F$, $z_0$ yakınında birebir değildir. Demek ki $m = 1$'dir. Tersine, $a \ne 0$ olan her $az + b$ dönüşümünün tersi $(w - b)/a$'dır.

Madde 1. Bir $T$ Möbius dönüşümü rasyonel bir fonksiyondur, bu yüzden $\mathbb{P}^1 \to \mathbb{P}^1$ holomorf dönüşümüdür. Tersi @thm:conf-mobius-group gereğince bir Möbius dönüşümüdür, bu yüzden $T$ bir otomorfizmadır. $F$, $\mathbb{P}^1$'in bir otomorfizması olsun ve $T(F(\infty)) = \infty$ olan bir $T$ Möbius dönüşümü seçin; $F(\infty) \neq \infty$ ise örneğin $T(z) = 1/(z - F(\infty))$. O zaman $T \circ F$, $\infty$'u sabit bırakır, bu yüzden $\mathbb{C}$'yi biholomorf olarak $\mathbb{C}$ üzerine gönderir. Madde 2 gereğince $T \circ F(z) = az + b$'dir ve $F = T^{-1} \circ (az + b)$ bir Möbius dönüşümüdür.

Madde 3. $\mathbb{D}$ ve $H$ yüzeylerinin her birinin tek bir haritası vardır, bu yüzden otomorfizmaları N5'in biholomorf dönüşümleridir. Bunlar @thm:conf-disc-automorphisms teoreminde ve @prop:conf-half-plane-automorphisms önermesinde bulunmuştu.
:::

Demek ki @thm:conf-mobius-group gereğince $\operatorname{Aut}(\mathbb{P}^1)$, tersinir $2 \times 2$ karmaşık matrislerin skalerler modülündeki grubudur. Birbirinden farklı noktalardan oluşan üçlüler üzerinde geçişli etki eder. $\operatorname{Aut}(\mathbb{D})$ ve $\operatorname{Aut}(H)$ grupları, $H$'yi biholomorf olarak $\mathbb{D}$ üzerine gönderen $z \mapsto (z - i)/(z + i)$ Cayley dönüşümüyle eşleniktir. G2'yi okuyanlar bunları, hiperbolik düzlemin yönlendirmeyi koruyan izometrilerinin grupları olarak tanımıştı. Bölüm 9, basit bağlantılı her Riemann yüzeyinin $\mathbb{P}^1$, $\mathbb{C}$ ya da $\mathbb{D}$ olduğunu gösterir ve Bölüm 10, $\mathbb{D}$'nin bu otomorfizmalardan oluşan gruplara göre bölüm uzaylarını inceler.

::: check chk:rsurf-maps
1. $F(z) = z^2 + z$'nin $p = -\frac{1}{2}$ yakınında $w = z^2$ olarak okunduğu haritalar bulun ve $\mathbb{C}$'nin her noktasındaki $k$'yi bulun.
2. $0, 1, \infty$'u $1, \infty, 0$'a gönderen Möbius dönüşümünü bulun ve $\operatorname{Aut}(\mathbb{P}^1)$ içinde mertebesinin $3$ olduğunu kontrol edin.
3. $z \mapsto e^z$'nin, her noktada $k = 1$ olan ve birebir olmayan bir $\mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ holomorf dönüşümü olduğunu gösterin.
:::
