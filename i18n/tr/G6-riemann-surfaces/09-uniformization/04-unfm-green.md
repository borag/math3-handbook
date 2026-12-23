---
title: "Green fonksiyonu"
source: content/G6-riemann-surfaces/09-uniformization/04-unfm-green.md
source_hash: "8a299b3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir nokta yükün potansiyelinin hangi yüzeylerde var olduğuna karar verir. Yanıt yüzeyin sonsuzdaki hâline bağlıdır, yükün yerine bağlı değildir. Böyle bir potansiyel yoksa sınırlı holomorf fonksiyonlar sabittir.

## Green fonksiyonu ve disk

$X$ bir Riemann yüzeyi, $p \in X$ ve $z$, $z(p) = 0$ olan bir harita olsun. $X \setminus \{ p \}$ üzerindeki bir $h$ harmonik fonksiyonu için $h + \log |z|$, $p$ yakınında harmonik bir fonksiyona genişliyorsa $h$'nin $p$'de bir *logaritmik kutbu* vardır. $z'(p) = 0$ olan başka bir $z'$ haritası için $z'/z$ oranı $p$ yakınında holomorftur ve $0$ değildir, dolayısıyla $\log |z'| - \log |z|$ orada harmoniktir. Bu özellik haritaya bağlı değildir.

::: definition def:unfm-green (Green fonksiyonu)
Bir $X$ **Riemann yüzeyinin Green fonksiyonu** (Green's function of a Riemann surface), $p$ kutbuyla, $X \setminus \{ p \}$ üzerinde $p$'de logaritmik kutbu olan en küçük pozitif harmonik fonksiyondur ve $G_p$ ile gösterilir. Yani $G_p > 0$'dır ve $X \setminus \{ p \}$ üzerinde $p$'de logaritmik kutbu olan her pozitif $h$ harmonik fonksiyonu için $G_p \leq h$'dir.
:::

::: lean def:unfm-green
:::

Böyle en çok bir fonksiyon vardır ve hiç olmayabilir. Tanım gereğince biholomorf bir $F \colon X \to Y$ dönüşümü bir Green fonksiyonunu ötekine taşır: $G_{F(p)} \circ F = G_p$.

::: proposition prop:unfm-green-disc (Diskin Green fonksiyonu) {lean="none: Mathlib has no Green function of a domain or of a Riemann surface"}
$a \in \mathbb{D}$ olsun. $\mathbb{D}$'nin $a$ kutuplu Green fonksiyonu şudur:
$$ G_a(z) = - \log \left| \frac{z - a}{1 - \bar{a} z} \right| . $$ {#eq:unfm-green-disc}
:::

::: proof
$\varphi(z) = \frac{z - a}{1 - \bar{a} z}$ dönüşümü, $\mathbb{D}$'nin $\varphi(a) = 0$ olan bir otomorfizmasıdır (@thm:conf-disc-automorphisms). Demek ki $G_a$, $a$'nın dışında pozitif ve harmoniktir ve $a$'da logaritmik bir kutbu vardır. $h$ böyle başka bir fonksiyon ve $\varepsilon > 0$ olsun. $G_a - (1 + \varepsilon) h$ fonksiyonu $a$'da $- \infty$'a ıraksar. $|z| \to 1$ iken $G_a(z) \to 0$ ve $h > 0$ olduğundan, birim çemberin her noktasındaki $\limsup$'u en çok $0$'dır. $\mathbb{D} \setminus \{ a \} \subset \mathbb{C}$ üzerindeki karşılaştırma ilkesi gereğince $G_a \leq (1 + \varepsilon) h$'dir. $\varepsilon \to 0$ olsun.
:::

@fig:unfm-green-disc, disk ve bir dairesel halka için seviye eğrilerini gösterir. Dairesel halka üzerinde basit bir formül yoktur, ama bu kısmın teoremi fonksiyonun var olduğunu gösterir.

::: figure fig:unfm-green-disc {fig=g6-unfm-green-disc width=0.95}
Green fonksiyonlarının $0.1$, $0.25$, $0.5$, $1$ ve $2$ değerleri için seviye eğrileri. (a) $0$ kutbuyla birim disk. Eğriler çemberdir. (b) $0.6$ kutbuyla $\frac{1}{4} < |z| < 1$ dairesel halkası. Bu eğrilerin her biri deliğin değil, kutbun çevresinde dolanır.
:::

## Küçük kesme fonksiyonları

$G_p$'nin var olup olmadığını görmek için bir fonksiyonu düşük bir maliyetle söndürmeyi deneriz. Kompakt destekli pürüzsüz bir gerçek $\chi$ fonksiyonu için $\| d\chi \|^2 = \int_X d\chi \wedge \star d\chi$, onun Dirichlet integralidir (@def:sdf-inner-product). Her $K \subset X$ kompakt kümesi ve her $\varepsilon > 0$ için kompakt destekli, $K$ üzerinde $\chi = 1$ ve $\| d\chi \| < \varepsilon$ olan pürüzsüz bir $\chi \colon X \to [0, 1]$ varsa *$X$'in küçük kesme fonksiyonları vardır* deriz. Kompakt bir yüzeyin küçük kesme fonksiyonları vardır, çünkü $\chi = 1$'e izin verilir.

$t \leq \frac{1}{8}$ için $\beta(t) = 0$ ve $t \geq \frac{1}{2}$ için $\beta(t) = 1$ olan pürüzsüz ve artan bir $\beta \colon \mathbb{R} \to [0, 1]$ fonksiyonunu sabit tutalım (@lem:pou-step) ve $c$, $\beta'$'nün maksimumu olsun.

::: proposition prop:unfm-compact-no-green (Sonlu sayıda noktası çıkarılmış kompakt yüzeyler) {lean="none: the proof needs cutoff functions with small Dirichlet energy around each removed point, and Mathlib has no Dirichlet energy on a surface"}
$Y$ kompakt bir Riemann yüzeyi ve $E \subset Y$, boş da olabilen sonlu bir küme olsun. O zaman $Y \setminus E$'nin küçük kesme fonksiyonları vardır.
:::

::: proof
$e \in E$ noktalarında merkezli, görüntüleri kapalı birim diski içeren $z_e$ haritalarını, $\{ |z_e| \leq 1 \}$ kümeleri ikişer ikişer ayrık olacak biçimde seçin. $0 < \delta < 1$ için şöyle olsun:
$$ \chi_\delta = 1 - \beta \Big( \frac{\log |z_e|}{\log \delta} \Big) \ \text{ şu değerler için: } 0 < |z_e| \leq 1 , \qquad \chi_\delta = 1 \ \text{ başka yerde} . $$ {#eq:unfm-log-cutoff}
$|z_e| \geq \delta^{1/8}$ için $1$, $|z_e| \leq \delta^{1/2}$ için $0$'dır. Demek ki pürüzsüzdür, desteği kompakttır ve $\delta$ küçükse $Y \setminus E$'nin verilen bir kompakt alt kümesi üzerinde $1$'dir. Kutupsal koordinatlarla
$$ \| d\chi_\delta \|^2 \leq \sum_{e \in E} \int_{\delta}^{1} \frac{c^2}{(\log \delta)^2} \cdot \frac{1}{\rho^2} \, 2 \pi \rho \, d\rho = \frac{2 \pi c^2 \, |E|}{|\log \delta|} , $$
olur ve bu, $\delta \to 0$ iken $0$'a yakınsar.
:::

Demek ki $\mathbb{P}^1$'in, $\mathbb{C}$'nin, $\mathbb{C} \setminus \{ 0, 1 \}$'in ve her simidin küçük kesme fonksiyonları vardır.

::: lemma lem:unfm-liouville (Sınırlı fonksiyonlar sabittir) {lean="none: the proof integrates by parts with cutoff functions on the surface, and Mathlib has no integration by parts on a manifold"}
$X$'in küçük kesme fonksiyonları olsun. $S$, $X$ üzerinde, her haritada $\Delta S \geq 0$ olan sınırlı ve pürüzsüz bir gerçek fonksiyon olsun. O zaman $S$ sabittir. Özel olarak, $X$ üzerindeki her sınırlı holomorf fonksiyon sabittir.
:::

::: proof
Bir haritada $d \star dS = \Delta S \, dx \wedge dy$'dir. $|S| \leq M$ olsun ve $\chi$, kompakt destekli, değerleri $[0, 1]$'de olan pürüzsüz bir fonksiyon olsun. $\chi^2 (S + M) \star dS$ formunun desteği kompakttır, dolayısıyla Stokes teoremi (@thm:stk-stokes) gereğince
$$ 0 = \int_X \chi^2 \, dS \wedge \star dS + \int_X 2 \chi (S + M) \, d\chi \wedge \star dS + \int_X \chi^2 (S + M) \, d \star dS . $$
Son integral negatif değildir. Demek ki Cauchy-Schwarz eşitsizliği gereğince
$$ \| \chi \, dS \|^2 \leq 4 M \, \| d\chi \| \, \| \chi \, dS \| , \qquad \text{yani} \quad \| \chi \, dS \| \leq 4 M \| d\chi \| . $$
$K$ kompakt olsun. $K$ üzerinde $\chi = 1$ ve $\| d\chi \| < \varepsilon$ ile, her $\varepsilon > 0$ için $\int_K dS \wedge \star dS \leq (4 M \varepsilon)^2$ elde ederiz. Demek ki her $K$ üzerinde $dS = 0$'dır. Holomorf bir fonksiyon için bunu, harmonik olan gerçek ve sanal kısımlarına uygulayın.
:::

## Teorem

::: theorem thm:unfm-green (Green fonksiyonunun varlığı) {lean="none: the proof uses the method of Perron, the potentials of discs and the lemma that bounded harmonic functions are constant, which Mathlib does not have"}
$X$ bir Riemann yüzeyi ve $p \in X$ olsun. O zaman $X$'in $p$ kutuplu bir Green fonksiyonu ancak ve ancak $X$'in küçük kesme fonksiyonları yoksa vardır. Demek ki Green fonksiyonu bir kutup için varsa her kutup için vardır. $\mathcal{F}_p$, $X \setminus \{ p \}$ üzerinde, $X$'in kompakt bir alt kümesinin dışında $0$ olan ve $p$ yakınında $v + \log |z|$'si üstten sınırlı olan bütün $v \geq 0$ alt harmonik fonksiyonlarının kümesi olsun. Bu bir Perron ailesidir ve $G_p$ varsa $\mathcal{F}_p$'nin zarfıdır.
:::

$v$ üzerindeki ikinci koşul aileyi sınırdan uzak tutar, üçüncüsü ise $p$'deki yükü sınırlar.

::: proof
*Küçük kesme fonksiyonları Green fonksiyonunu dışlar.* $X$'in küçük kesme fonksiyonları olduğunu varsayalım ve $h$, $X \setminus \{ p \}$ üzerinde $p$'de logaritmik kutbu olan pozitif bir harmonik fonksiyon olsun. O zaman $S(p) = 0$ ile $S = e^{- 2h}$, $X$ üzerinde pürüzsüz bir fonksiyondur, çünkü $p$ yakınında harmonik bir $k$ fonksiyonuyla $|z|^2 e^{-2k}$'dir. Ayrıca $0 \leq S \leq 1$'dir. $dS = - 2 e^{-2h} \, dh$ ve $d \star dh = 0$'dan, $p$'nin dışında şunu elde ederiz:
$$ d \star dS = 4 e^{- 2h} \, dh \wedge \star dh $$
Demek ki $\Delta S \geq 0$'dır; süreklilik gereğince $p$'de de öyledir. @lem:unfm-liouville gereğince $S = S(p) = 0$'dır, bu ise olanaksızdır.

*Karşıt iddia için kurulum.* $X$'in küçük kesme fonksiyonları olmadığını varsayalım. O zaman $X$ kompakt değildir. $z$ haritasının görüntüsü $\{ |z| \leq R \}$'yi içersin. $r < r' < R$'yi sabit tutalım, $D = \{ |z| \leq r \}$ olsun ve @eq:unfm-omega içindeki gibi bir $(\Omega_n)$ tüketimi ile $\omega = \lim \omega_{\Omega_n}$ alalım.

*İddia: $X \setminus D$ üzerinde $\omega < 1$'dir.* $X \setminus D$ kümesi, @lem:unfm-potential lemmasının ispatındaki gibi, bağlantılıdır. Demek ki @prop:unfm-maximum gereğince iddia, her yerde $\omega = 1$ olması durumu dışında doğrudur. $\omega = 1$ olduğunu varsayalım. Küçük kesme fonksiyonları kuruyoruz. $r < r_1 < r_2 < R$, bir $K$ kompakt kümesi ve $0 < \varepsilon < \frac{1}{2}$ seçin. Yakınsama, $X \setminus \operatorname{int} D$'nin kompakt alt kümeleri üzerinde düzgündür. Demek ki $K$'yi içeren öyle bir $\Omega = \Omega_n$ vardır ki $w = \omega_\Omega$, $K \setminus D$ üzerinde ve $r \leq |z| \leq r_2$ için $w \geq 1 - \varepsilon$'u sağlar. Şunu koyun:
$$ \chi = 1 \text{ şurada: } D , \qquad \chi = \beta(w) \text{ şurada: } \Omega \setminus D , \qquad \chi = 0 \text{ şurada: } X \setminus \Omega . $$
O zaman $K$ üzerinde ve $|z| \leq r_2$ için $\chi = 1$'dir; $w$'nin $0$'a yakınsadığı $\partial \Omega$'nın yakınında ise $\chi = 0$'dır. Demek ki $\chi$ pürüzsüz ve kompakt desteklidir.

$\varphi \colon X \to [0, 1]$ pürüzsüz, $|z| \leq r_1$ için $0$ ve $\{ |z| < r_2 \}$'nin dışında $1$ olsun; $\mathrm{B}(t) = \int_0^t \beta'(s)^2 \, ds$ olsun. O zaman $t \leq \frac{1}{8}$ için $\mathrm{B}(t) = 0$ ve $t \geq \frac{1}{2}$ için $\mathrm{B}(t) = \mathrm{B}(1) \leq c^2$'dir. $\Omega \setminus D$ üzerinde $\varphi \neq 1$ olan yerde $\beta'(w) = 0$'dır. $\varphi \, \mathrm{B}(w) \star dw$ formunun $\Omega \setminus D$'de kompakt desteği vardır ve $d \star dw = 0$'dır. Stokes teoremi gereğince
$$ \| d\chi \|^2 = \int \varphi \, \beta'(w)^2 \, dw \wedge \star dw = - \int \mathrm{B}(w) \, d\varphi \wedge \star dw = - \mathrm{B}(1) \int d\varphi \wedge \star dw , $$
olur, çünkü $d\varphi$'nin desteği üzerinde $w \geq \frac{1}{2}$'dir. Şimdi $d\varphi \wedge \star dw = d(w - 1) \wedge \star d\varphi$'dir ve yine Stokes teoremi gereğince
$$ \| d\chi \|^2 = \mathrm{B}(1) \int (w - 1) \, d \star d\varphi \leq c^2 \varepsilon \int_{r_1 \leq |z| \leq r_2} |\Delta \varphi| \, dx \, dy . $$ {#eq:unfm-cutoff-energy}
$\varphi$'nin seçimi yalnızca $r_1$'e ve $r_2$'ye bağlıdır, $K$'ye ve $\varepsilon$'a bağlı değildir. Demek ki $\| d\chi \|$ istediğimiz kadar küçüktür ve $X$'in küçük kesme fonksiyonları vardır; bu bir çelişkidir.

*Aile için bir sınır.* $q$, $\omega$'nın $|z| = r'$ çemberi üzerindeki maksimumu olsun. İddia gereğince $q < 1$'dir. $v \in \mathcal{F}_p$ olsun, $M$ onun $|z| = r$ çemberi üzerindeki maksimumu olsun ve $\Omega = \Omega_n$, dışında $v = 0$ olan bir kompakt kümeyi içersin. $\Omega \setminus D$ üzerindeki karşılaştırma ilkesi gereğince orada $v \leq M \omega_\Omega \leq M \omega$'dır. Demek ki $|z| = r'$ için $v \leq M q$'dur. Her $\eta > 0$ için $v + \log |z| + \eta \log(|z|/r')$ fonksiyonu $0 < |z| < r'$ için alt harmoniktir. $p$'de $- \infty$'a ıraksar ve $|z| = r'$ için en çok $M q + \log r'$'dür. Karşılaştırma ilkesi gereğince, $\eta \to 0$ ile,
$$ v + \log |z| \leq M q + \log r' \qquad (0 < |z| \leq r') . $$ {#eq:unfm-green-bound}
$|z| = r$ ve $v = M$ olan bir noktada bu, $M + \log r \leq M q + \log r'$ verir, dolayısıyla
$$ M \leq M_0 = \frac{\log(r'/r)}{1 - q} . $$

*Zarf.* $\mathcal{F}_p$ kümesi, bağlantılı $X \setminus \{ p \}$ kümesi üzerinde bir Perron ailesidir. Son sınır gereğince $G$ zarfı $|z| = r$ üzerinde sonludur, dolayısıyla @thm:unfm-perron gereğince harmoniktir. $0$ ile sürdürülen $\max(0, \log(R/|z|))$ fonksiyonu $\mathcal{F}_p$'dedir. @eq:unfm-green-bound ile $p$ yakınında $\log R \leq G + \log |z| \leq M_0 q + \log r'$ elde ederiz. Demek ki $k = G + \log |z|$, $0 < |z| < r$ için sınırlı ve harmoniktir. $k_1$, $|z| < r$ üzerinde, çemberdeki değerleri aynı olan harmonik fonksiyon olsun. $\eta > 0$ için karşılaştırma ilkesi $|k - k_1| \leq - \eta \log(|z|/r)$ verir, dolayısıyla $k = k_1$'dir ve $G$'nin $p$'de logaritmik bir kutbu vardır. $G \geq 0$'dır ve $G$ sabit değildir, dolayısıyla @prop:unfm-maximum gereğince $G > 0$'dır.

*En küçük fonksiyon.* $h$, $X \setminus \{ p \}$ üzerinde $p$'de logaritmik kutbu olan pozitif bir harmonik fonksiyon, $v \in \mathcal{F}_p$ ve $\eta > 0$ olsun. $v - (1 + \eta) h$ fonksiyonu $p$'de $- \infty$'a ıraksar ve bir kompakt kümenin dışında negatiftir. Büyük bir $n$ için $\Omega_n \setminus \{ p \}$ üzerindeki karşılaştırma ilkesi gereğince en çok $0$'dır. $\eta \to 0$ ile $v \leq h$ elde ederiz. Demek ki $G \leq h$ ve $G = G_p$'dir.
:::

@prop:unfm-compact-no-green gereğince kompakt bir yüzeyin Green fonksiyonu yoktur; $\mathbb{C}$'nin ve $\mathbb{C} \setminus \{ 0, 1 \}$'in de yoktur. Birçok kitap $X$'e, bir Green fonksiyonu varsa hiperbolik, kompakt değilse ve Green fonksiyonu yoksa parabolik der. Bu sözcükleri burada kullanmıyoruz. Bu ciltte *hiperbolik*, $X$'in disk tarafından örtüldüğü anlamına gelir ve Kısım 9.6, $\mathbb{C} \setminus \{ 0, 1 \}$'in bu anlamda hiperbolik olduğunu gösterir.

::: check chk:unfm-green
1. $H$'nin $i$ kutuplu Green fonksiyonunu bulun.
2. @eq:unfm-green-disc eşitliğinden $G_a(b) = G_b(a)$ olduğunu gösterin.
3. $X \subset \mathbb{C}$ sınırlı bir bölge olsun. $X$'in bir Green fonksiyonu olduğunu, onu hesaplamadan gösterin.
:::
