---
title: "Teorem"
source: content/G6-riemann-surfaces/09-uniformization/05-unfm-theorem.md
source_hash: "d8f6f75b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:unfm-uniformization (Uniformizasyon teoremi) {lean="none: Mathlib has no uniformization theorem and does not make the Riemann sphere a complex manifold"}
Basit bağlantılı her $X$ Riemann yüzeyi $\mathbb{P}^1$, $\mathbb{C}$ ve $\mathbb{D}$'den tam olarak birine biholomorftur. $\mathbb{P}^1$'e ancak ve ancak kompakt ise, $\mathbb{D}$'ye ancak ve ancak bir Green fonksiyonu varsa biholomorftur.
:::

@thm:unfm-uniformization teoremine **uniformizasyon teoremi** (uniformization theorem) deriz. İspat bu kısmın geri kalanını doldurur. @thm:unfm-green gereğince iki durum vardır: $X$'in Green fonksiyonları vardır ya da $X$'in küçük kesme fonksiyonları vardır.

## Green fonksiyonu olan yüzeyler

$X$ basit bağlantılı olsun ve her $p \in X$ için $G_p$ Green fonksiyonları bulunsun. Bu durumun ispatı Adım 1-3'tür.

*Adım 1: Potansiyelden bir dönüşüm.* Şu koşulları sağlayan bir $f_p \colon X \to \mathbb{D}$ holomorf fonksiyonu arıyoruz:
$$ |f_p| = e^{- G_p} \ \text{ şurada: } X \setminus \{ p \} , \qquad f_p(p) = 0 . $$ {#eq:unfm-green-map}
Doğal formül, bir $G_p^*$ eşlenik harmonik fonksiyonuyla $e^{- (G_p + i G_p^*)}$'dır. Ama $X \setminus \{ p \}$ basit bağlantılı değildir ve $G_p^*$ yalnızca $2 \pi$'nin katları farkıyla vardır. Bu yüzden problemi küçük disklerde çözer, sonra çözümleri birleştiririz.

$U \subset X$ bir koordinat diski olsun. $p \notin U$ ise $G_p$'nin $U$ üzerinde bir $G_p^*$ eşleniği vardır (@thm:harm-conjugate-exists) ve $F = e^{- (G_p + i G_p^*)}$, $U$ üzerinde holomorftur ve $|F| = e^{- G_p}$'dir. $p$, $z$ haritasında $U$'nun merkezi ise $k = G_p + \log |z|$, $U$ üzerinde harmoniktir ve bir $k^*$ eşleniği vardır; $F = z \, e^{- (k + i k^*)}$'nın modülü $|z| e^{-k} = e^{- G_p}$'dir ve $p$'de basit bir sıfırı vardır. Bağlantılı bir açık küme üzerindeki iki $F_1$ ve $F_2$ çözümünün oranının modülü $1$'dir ve bu oran, açık dönüşüm teoremi gereğince sabittir. Demek ki $U$ üzerindeki bütün çözümler, $|c| = 1$ olan $c F$ fonksiyonlarıdır.

$E$, $x \in X$ olmak üzere ve $[F]$, $x$ yakınındaki bir $F$ çözümünün $x$'teki filizi olmak üzere, bütün $(x, [F])$ ikililerinin kümesi olsun. Bir $V$ açık kümesi üzerindeki bir $F$ çözümü için, $x \in V$ olan $(x, [F])$ ikililerinin kümesi $E$'nin bir açık kümesi olarak alınır. Yukarıdaki gibi bir $U$ koordinat diskinin üzerinde $E$, $|c| = 1$ olan $c F$ fonksiyonlarının verdiği yaprakların ayrık birleşimidir. Demek ki $E \to X$ bir örtü dönüşümüdür (@def:covr-covering). $X$ basit bağlantılı olduğundan $X \to X$ birim dönüşümünün bir $X \to E$ yükseltmesi vardır (@cor:covr-simply-connected-lift). Yükseltme her $x$'te bir filiz seçer ve her noktanın yakınında bu filizler aynı çözüme aittir. $f_p(x)$, filizin $x$'teki değeri olsun. O zaman $f_p$ holomorftur ve @eq:unfm-green-map eşitliklerini sağlar. $G_p > 0$ olduğundan değerleri $\mathbb{D}$'dedir. Biricik sıfırı $p$'dir ve bu sıfır basittir.

@fig:unfm-green-map, dönüşümü bir düzlem bölgesi için gösterir.

::: figure fig:unfm-green-map {fig=g6-unfm-green-map width=0.95}
$f_p = e^{- (G_p + i G_p^*)}$ dönüşümü. (a) $p = 0$ kutbuyla basit bağlantılı bir bölge. Düz çizgili kapalı eğriler $G_p$'nin, kesikli eğriler $G_p^*$'ın seviye eğrileridir. (b) Bunların $\mathbb{D}$'deki görüntüleri, $0$'ın çevresindeki çemberler ve yarıçaplardır.
:::

*Adım 2: Dönüşüm birebirdir.* $q \neq p$ ve $a = f_p(q)$ olsun. O zaman $a \neq 0$'dır. Şunu koyun:
$$ \varphi(w) = \frac{w - a}{1 - \bar{a} w} , \qquad F = \varphi \circ f_p \colon X \to \mathbb{D} , \qquad h = - \log |F| . $$
$Z$, $F$'nin sıfırlarının kümesi olsun. $q$'yu içerir, noktaları yalıtılmıştır ve $h$, $X \setminus Z$ üzerinde pozitif ve harmoniktir. $Z = \{ q \}$ olduğunu göstermeliyiz. Bunu henüz bilmiyoruz; $q$'daki sıfırın basit olduğunu da bilmiyoruz.

Önce $G_q \leq h$ olduğunu gösterelim. @thm:unfm-green teoreminin gösterimiyle $v \in \mathcal{F}_q$ ve $\varepsilon > 0$ olsun. $F$'nin $q$'da mertebesi $m \geq 1$ olan bir sıfırı varsa ve $z$, $z(q) = 0$ olan bir haritaysa, $q$ yakınında $h = - m \log |z| + O(1)$ ve $v \leq - \log |z| + O(1)$'dir. Demek ki $q$'da $v - (1 + \varepsilon) h \to - \infty$ olur. $Z$'nin öteki noktalarında $v$ fonksiyonu süreklidir ve $h \to \infty$ olur. Bir kompakt kümenin dışında $v = 0$ ve $h > 0$'dır. Demek ki bir tüketimin büyük bir $\Omega$ kümesi için $\Omega \setminus Z$ üzerindeki karşılaştırma ilkesi gereğince $v \leq (1 + \varepsilon) h$'dir. $\varepsilon \to 0$ olsun ve $v$ üzerinden supremum alın. Bu, $X \setminus Z$ üzerinde $G_q \leq h$ verir.

$p$'de $F(p) = \varphi(0) = - a$'dır. Demek ki $p \notin Z$'dir ve
$$ G_q(p) \leq h(p) = - \log |a| = - \log |f_p(q)| = G_p(q) . $$ {#eq:unfm-green-symmetry}
Burada $p$ ve $q$ herhangi iki noktaydı. Yerlerini değiştirin: $G_p(q) \leq G_q(p)$. Demek ki @eq:unfm-green-symmetry içinde eşitlik vardır. $h - G_q \geq 0$ fonksiyonu bağlantılı $X \setminus Z$ kümesi üzerinde harmoniktir ve $p$'deki değeri $0$'dır. @prop:unfm-maximum gereğince $0$'dır, dolayısıyla $X \setminus Z$ üzerinde $h = G_q$'dur. Ama $h$, $Z$'nin her noktasında $\infty$'a ıraksar, $G_q$ ise $X \setminus \{ q \}$ üzerinde sonlu ve süreklidir. Demek ki $Z = \{ q \}$'dur.

Yani $f_p(x) = f_p(q)$ yalnızca $x = q$ için sağlanır. Bu, her $q \neq p$ için geçerlidir ve $f_p(x) = 0$ yalnızca $x = p$ için sağlanır. Demek ki $f_p$ birebirdir.

*Adım 3: Görüntü.* $f_p$ dönüşümü açıktır (@thm:rsurf-open-mapping) ve birebirdir. @thm:rsurf-local-normal-form gereğince tersi holomorftur, dolayısıyla $X$, $f_p(X) \subseteq \mathbb{D}$ bölgesine biholomorftur. Bu bölge basit bağlantılıdır ve $\mathbb{C}$ değildir. @thm:rmt-riemann-mapping gereğince $\mathbb{D}$'ye biholomorftur.

## Green fonksiyonu olmayan yüzeyler

Şimdi nokta yükün yerini dipol alır.

::: proposition prop:unfm-dipole (Dipol fonksiyonu) {lean="none: the proof uses the method of Perron and differentials with given singularities, which Mathlib does not have"}
$X$ basit bağlantılı bir Riemann yüzeyi, $p \in X$ ve $z$, $z(p) = 0$ olan bir harita olsun.

1. $X$ üzerinde, biricik kutbu $p$ olan öyle bir $f_p$ meromorf fonksiyonu vardır ki $f_p - \frac{1}{z}$, $p$ yakınında holomorftur ve $df_p$'nin normu $p$'nin her komşuluğunun dışında sonludur.
2. $X$'in küçük kesme fonksiyonları varsa $f_p$, $p$'nin her komşuluğunun dışında sınırlıdır.
:::

::: proof
1. $n = 1$ ile @thm:hodg-singularities gereğince $X \setminus \{ p \}$ üzerinde, $p$ yakınında $\sigma - d(\frac{1}{z})$'si holomorf olan bir $\sigma$ holomorf diferansiyeli vardır. Bu, $\sigma = \frac{1}{2} (\tau + i \star \tau)$'dur; burada $\tau$'nun normu $p$'nin her komşuluğunun dışında sonludur ve $\star$ normu korur. Demek ki $\sigma$'nın da orada normu sonludur. $\chi$, desteği haritada kompakt olan ve $p$ yakınında $\chi = 1$ olan pürüzsüz bir fonksiyon olsun. O zaman $\sigma - d(\frac{\chi}{z})$, $X$ üzerinde pürüzsüz ve kapalı bir forma genişler. $X$ basit bağlantılı olduğundan bu form, pürüzsüz bir $S$ fonksiyonu için $dS$'dir (@thm:sdf-period-map). $f_p = S + \frac{\chi}{z}$ olsun. O zaman $df_p = \sigma$'dır, dolayısıyla $f_p$, $p$'nin dışında holomorftur. $p$ yakınında $f_p - \frac{1}{z} = S$ fonksiyonunun $dS$ diferansiyeli holomorftur, dolayısıyla bu fonksiyon holomorftur.
2. $D = \{ |z| \leq r \}$ kapalı bir koordinat diski olsun ve $u$, $\pm \operatorname{Re} f_p$, $\pm \operatorname{Im} f_p$'den biri olsun. $M$, $u$'nun $\partial D$ üzerindeki maksimumu ve $\delta > 0$ olsun. $X \setminus D$ üzerinde $u \leq M + \delta$ olduğunu gösterelim. $t \leq M + \delta$ için $\gamma(t) = 0$ ve $t > M + \delta$ için $\gamma'(t) > 0$ olan sınırlı ve pürüzsüz bir $\gamma \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu alın. $K$ kompakt ve $\varepsilon > 0$ olsun; $\chi$ küçük bir kesme fonksiyonu olsun: kompakt desteklidir, değerleri $[0, 1]$'dedir, $K \cup D$ üzerinde $1$'dir ve $\| d\chi \| < \varepsilon$'dur. $\partial D$ yakınında $\gamma(u) = 0$'dır. Demek ki $X \setminus D$ üzerindeki $\chi \, \gamma(u) \star du$ formu, $0$ ile sürdürülünce, $X$ üzerinde pürüzsüz ve kompakt desteklidir. Stokes teoremi ve $d \star du = 0$ gereğince
$$ \int_{X \setminus D} \chi \, \gamma'(u) \, du \wedge \star du = - \int_{X \setminus D} \gamma(u) \, d\chi \wedge \star du \leq \varepsilon \, \sup \gamma \cdot \| du \|_{X \setminus D} . $$ {#eq:unfm-dipole-bound}
Madde 1 gereğince son norm sonludur. $\varepsilon \to 0$ olsun. Her $K$ kompakt kümesi için $\gamma'(u) \, du \wedge \star du$'nun $K \setminus D$ üzerindeki integrali $0$'dır. Demek ki $\{ u > M + \delta \} \setminus D$ açık kümesi üzerinde $du = 0$'dır. Bu küme boş olmasaydı $f_p$, onun bir noktasının yakınında sabit olurdu ve @prop:rsurf-identity gereğince sabit olurdu. Ama $f_p$'nin bir kutbu vardır. Demek ki her $\delta > 0$ için $X \setminus D$ üzerinde $u \leq M + \delta$'dır. $u$'nun dört seçimi iddiayı verir.
:::

Sınırlı bir enerji ve küçük kesme fonksiyonları, $f_p$'nin büyük olabileceği sınırın yerini tutar. Şimdi $X$ basit bağlantılı olsun ve küçük kesme fonksiyonları bulunsun. Adım 4 ve 5 bu durumu ele alır, Adım 6 ise teoremin ispatını bitirir.

*Adım 4: Dipol fonksiyonu birebirdir.* $p \neq q$, $X$'in noktaları olsun ve @prop:unfm-dipole içindeki gibi $f_p$ ve $f_q$ fonksiyonlarını alın. $a = f_p(q)$, $b = f_q(p)$ ve şunu koyun:
$$ P = (f_p - a)(f_q - b) . $$ {#eq:unfm-dipole-product}
$p$'de birinci çarpanın basit bir kutbu, ikincinin bir sıfırı vardır. $q$'da bunun tersi olur. Demek ki $P$, $X$ üzerinde holomorftur. $\{ p, q \}$'nun bir komşuluğunun dışında iki çarpan da sınırlıdır ve $\{ p, q \}$'nun kompakt bir komşuluğu üzerinde sürekli $P$ fonksiyonu sınırlıdır. Demek ki $P$ sınırlı bir holomorf fonksiyondur ve @lem:unfm-liouville gereğince bir $C$ sabitidir. Çarpanların hiçbiri özdeş olarak $0$ değildir, dolayısıyla $C \neq 0$'dır. $x \neq p, q$ için $f_q(x) - b$ sayısı sonludur, dolayısıyla $f_p(x) - a$, $0$ değildir. Ayrıca $f_p(p) = \infty$'dur. Demek ki $f_p$, $f_p(q)$ değerini yalnızca $q$'da alır. Bu, her $q \neq p$ için geçerlidir, dolayısıyla $f_p \colon X \to \mathbb{P}^1$ birebirdir.

*Adım 5: Görüntü.* Adım 3'teki gibi $X$, basit bağlantılı olan $U = f_p(X) \subseteq \mathbb{P}^1$ bağlantılı açık kümesine biholomorftur. $\mathbb{P}^1 \setminus U$'nun en az iki noktası olduğunu varsayalım. $\mathbb{P}^1$'in bir otomorfizması bunlardan birini $\infty$'a taşır ve o zaman $U$, $\mathbb{C}$'de basit bağlantılı olan ve $\mathbb{C}$ olmayan bir bölgedir. @thm:rmt-riemann-mapping gereğince biholomorf bir $U \to \mathbb{D}$ dönüşümü vardır. Bu, $X$ üzerinde sabit olmayan sınırlı bir holomorf fonksiyon verir; bu, @lem:unfm-liouville ile çelişir. Demek ki $\mathbb{P}^1 \setminus U$'nun en çok bir noktası vardır. Boş ise $X \cong \mathbb{P}^1$'dir. Yalnız bir noktası varsa onu $\infty$'a taşıyın; $X \cong \mathbb{C}$'dir.

*Adım 6: Tam olarak bir model.* @prop:unfm-models gereğince hiçbir iki model biholomorf değildir ve yalnızca $\mathbb{P}^1$ kompakttır. @prop:unfm-green-disc gereğince diskin bir Green fonksiyonu vardır, @prop:unfm-compact-no-green gereğince $\mathbb{P}^1$'in ve $\mathbb{C}$'nin yoktur. Bu, @thm:unfm-uniformization teoremini ispatlar.

::: example ex:unfm-dipole-plane (Düzlemin dipolleri)
$\mathbb{C}$ üzerinde $f_p(x) = \frac{1}{x - p}$ olsun. O zaman $a = \frac{1}{q - p}$ ve $b = \frac{1}{p - q}$'dur ve
$$ f_p(x) - a = \frac{q - x}{(x - p)(q - p)} , \qquad f_q(x) - b = \frac{p - x}{(x - q)(p - q)} , \qquad P = - \frac{1}{(p - q)^2} . $$
Demek ki @eq:unfm-dipole-product, Adım 4'ün söylediği gibi sabittir.
:::

İspat, $X$'in basit bağlantılı olmasını Adım 1'de ve @prop:unfm-dipole önermesinde, yerel çözümleri birleştirmek için kullanır. Bir simidin küçük kesme fonksiyonları vardır, ama tek bir basit kutbu olan bir fonksiyonu yoktur. Orada $\sigma$'nın $0$ olmayan periyotları vardır. Kompakt bir $X$ için teorem, küreye homeomorf bir yüzeyin $\mathbb{P}^1$'e biholomorf olduğunu söyler. Riemann-Roch teoremi bu durumun ikinci bir ispatını verir (@thm:rroc-genus-zero).

::: check chk:unfm-theorem
1. Adım 2'nin ispatı neden $F$'nin $q$'da basit bir sıfırı olduğunu varsaymaz?
2. $X \subset \mathbb{C}$ basit bağlantılı olsun ve $f \colon X \to \mathbb{D}$, $f(p) = 0$ olan bir Riemann dönüşümü olsun. $G_p$ nedir?
3. $\mathbb{C}/\Lambda$ simidi üzerinde, küçük kesme fonksiyonları olan yüzeyler için ispatın hangi adımı ilk olarak bozulur?
:::
