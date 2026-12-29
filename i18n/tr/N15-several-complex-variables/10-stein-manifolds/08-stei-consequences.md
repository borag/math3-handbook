---
title: "Sonuçlar"
source: content/N15-several-complex-variables/10-stein-manifolds/08-stei-consequences.md
source_hash: "e1294885"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

B teoremi bir $H^1$'i $0$'a eşitler ve böylece yerel bir problemin global bir çözümü olur. @sec:stei-opening kısmındaki problemleri tek tek ele alır, sonra demet koherent olmadığında geriye ne kaldığını sorarız.

## Genişleme ve bölme

$A$, bir $X$ karmaşık manifoldunda kapalı analitik bir küme olsun. *$A$ üzerinde holomorf bir fonksiyon*, $A$'nın her noktasının yakınında, $X$'in bir açık kümesi üzerindeki holomorf bir fonksiyonun kısıtlaması olan bir $g : A \to \mathbb{C}$ fonksiyonudur. Bu fonksiyonlar $\mathcal{O}_X/\mathcal{I}_A$'nın kesitleridir.

::: corollary cor:stei-extension (Genişleme) {lean="none: rests on thm:stei-b"}
$A$, bir $X$ Stein manifoldunda kapalı analitik bir küme olsun.

1. $A$ üzerindeki her holomorf fonksiyon bir $f \in \mathcal{O}(X)$'in kısıtlamasıdır.
2. Her $x \in X \setminus A$ için, $A$ üzerinde $f = 0$ ve $f(x) = 1$ olan bir $f \in \mathcal{O}(X)$ vardır. Demek ki $A$, $\mathcal{O}(X)$'teki fonksiyonların ortak sıfırlarının kümesidir. Her kompakt kümenin yakınında bunların sonlu sayıdası yeterlidir.
:::

::: proof
$\mathcal{I}_A$ demeti @thm:ochr-cartan gereğince koherenttir. Demek ki $\mathcal{O}(X) \to (\mathcal{O}_X/\mathcal{I}_A)(X) \to H^1(X, \mathcal{I}_A) = 0$ tamdır ve bu 1. maddedir. 2\. madde için: $\mathcal{I}_A$'nın $x \notin A$'daki sapı $\mathcal{O}_{X, x}$'tir. A teoremi gereğince bu sap, $\mathcal{I}_A$'nın global kesitlerinin filizleriyle üretilir. Bunların en az biri $x$'te sıfır değildir. Demek ki $x$'teki değeri $1$ olan bir kesit vardır. Kompakt bir $K$ için, $\mathcal{I}_A$'yı $K$'nin her noktasında üreten sonlu sayıda global kesit seçeriz (@lem:ochr-near). O zaman bunlar $K$ yakınında da üretir ve orada $A$, bunların ortak sıfırlarının kümesidir.
:::

Analitik bir küme her noktanın yakınında denklemlerle tanımlanır (@def:aset-analytic). Bir Stein manifoldunda, dolayısıyla $\mathbb{C}^n$'deki her holomorfluk bölgesinde, global denklemler yeterlidir.

::: example ex:stei-hyperbola (Bir hiperbolden genişletme)
$A = \{zw = 1\} \subseteq \mathbb{C}^2$ olsun. $z \mapsto (z, 1/z)$ ile $\mathbb{C} \setminus \{0\}$'ın bir kopyasıdır. Demek ki $A$ üzerindeki holomorf bir fonksiyon, bütün $z \ne 0$'lar için yakınsayan bir $g = \sum_{k \in \mathbb{Z}} c_kz^k$ Laurent serisidir. $A$ üzerinde $z^{-k} = w^k$'dir. Demek ki
$$ f(z, w) = \sum_{k \ge 0} c_kz^k + \sum_{k \ge 1} c_{-k}w^k $$
$\mathbb{C}^2$'ye bir genişlemedir. $g = e^{z + 1/z}$ için $f = e^{z + w}$ de alabiliriz. İki genişlemenin farkı $zw - 1$'in bir katıdır.

Stein olmayan $\mathbb{C}^2 \setminus \{0\}$'da $A = \{w = 0\}$ ve $g = 1/z$ olsun. Bir $f$ genişlemesi @cor:hart-isolated gereğince bütün $\mathbb{C}^2$ üzerinde holomorf olurdu. O zaman $f(z, 0) = 1/z$, $z = 0$ yakınında sınırlı olurdu. Demek ki genişleme yoktur.
:::

::: corollary cor:stei-division (Bölme) {lean="none: rests on thm:stei-b"}
$X$ bir Stein manifoldu ve $f_1, \dots, f_m \in \mathcal{O}(X)$ olsun. $g \in \mathcal{O}(X)$'in her $x \in X$'teki filizi, $\mathcal{O}_{X, x}$'in $f_1, \dots, f_m$ ile üretilen idealinde olsun. O zaman $a_j \in \mathcal{O}(X)$ ile $g = \sum_j a_jf_j$'dir. Özel olarak $f_1, \dots, f_m$'nin ortak sıfırı yoksa bazı $a_j \in \mathcal{O}(X)$'ler için $\sum_j a_jf_j = 1$'dir.
:::

::: proof
$\mathcal{J}$, $f_j$'lerin ürettiği ideal demeti, $\mathcal{R}$ de $\mathcal{O}_X^m \to \mathcal{J}$'nin çekirdeği olsun. İkisi de @cor:ochr-calculus gereğince koherenttir, dolayısıyla $H^1(X, \mathcal{R}) = 0$'dır ve $\mathcal{O}(X)^m \to \mathcal{J}(X)$ örtendir. Varsayım $g \in \mathcal{J}(X)$ olduğunu söyler. $f_j$'lerin ortak sıfırı yoksa $\mathcal{J} = \mathcal{O}_X$'tir ve $g = 1$ alabiliriz.
:::

@lem:stei-polyhedron lemmasının 3. maddesi daha genel kompakt kümeler için de geçerlidir.

::: corollary cor:stei-compact (Kompakt bir kümenin yakınında katsayılar) {lean="none: rests on thm:stei-b"}
$K$, bir karmaşık manifoldda, her komşuluğu $K$'nin açık bir Stein komşuluğunu içeren kompakt bir küme olsun. $\mathcal{F}$, $K$ yakınında koherent bir demet olsun ve $s_1, \dots, s_p$, $K$ yakınında, her $x \in K$ için $\mathcal{F}_x$ sapını üreten kesitler olsun. O zaman $\mathcal{F}$'nin $K$ yakınındaki her $s$ kesiti, $K$ yakınında holomorf $c_i$ fonksiyonlarıyla, $K$ yakınında $\sum_i c_is_i$'dir.
:::

::: proof
@lem:ochr-near gereğince $s_i$'ler $\mathcal{F}$'yi $K$'nin bir komşuluğu üzerinde üretir. Bu komşuluk, üzerinde $s$'nin tanımlı olduğu açık bir $U \supseteq K$ Stein kümesi içerir. $U$ üzerinde $\mathcal{O}^p \to \mathcal{F}$'nin $\mathcal{R}$ çekirdeği koherenttir. Demek ki $H^1(U, \mathcal{R}) = 0$'dır ve $\mathcal{O}(U)^p \to \mathcal{F}(U)$ örtendir.
:::

Kapalı bir $\{|z_j| \le r_j\}$ polidiski böyle bir $K$ kümesidir, çünkü yarıçapları biraz daha büyük olan açık polidiskler Stein'dır.

## Sıfırlar, doğru demetleri ve topoloji

$\mathcal{O}^\ast$, çarpmayla birlikte, sıfırı olmayan holomorf fonksiyonların demeti olsun. $\mathcal{O}$ üzerinde bir modül değildir ve B teoremi onun hakkında bir şey söylemez. $f \mapsto e^{2\pi if}$ dönüşümü *üstel diziyi* verir:
$$ 0 \to \mathbb{Z} \to \mathcal{O} \to \mathcal{O}^\ast \to 1 . $$ {#eq:stei-exponential}
Dizi tamdır: bir $a$ noktasının yakınında sıfırı olmayan bir $g$ fonksiyonu $e^{2\pi if}$'dir, çünkü $g/g(a)$, $1$'e yakındır ve bir logaritması vardır. Çekirdek, değerleri $\mathbb{Z}$'de olan yerel sabit fonksiyonlardan oluşur. Sürekli karmaşık fonksiyonların $\mathcal{C}$ demeti için aynı $0 \to \mathbb{Z} \to \mathcal{C} \to \mathcal{C}^\ast \to 1$ dizisi vardır.

*İkinci Cousin probleminin verileri*, $X$'in bir $(U_j)$ açık örtüsü ve $U_j$ üzerinde, $U_j$'nin hiçbir bileşeni üzerinde $0$ olmayan ve $g_{jk} = f_j/f_k$, $\mathcal{O}^\ast(U_j \cap U_k)$'de olacak biçimde meromorf $f_j$ fonksiyonlarıdır. @sec:lvpb-cousin-two kısmında $f_j$'ler holomorftu. $h_j \in \mathcal{O}^\ast(U_j)$ ile $U_j$ üzerinde $f = f_jh_j$ isteriz; böylece $f$'nin sıfırları ve kutupları her $f_j$'ninkilerle aynı olur. $h_j$'ler $h_k/h_j = g_{jk}$'yi sağlamalıdır. Demek ki ancak ve ancak $(g_{jk})$'nin sınıfı $\check H^1((U_j), \mathcal{O}^\ast)$'da $1$ ise bir çözüm vardır ve bu grup @prop:grss-cech-h1 gereğince $H^1(X, \mathcal{O}^\ast)$'ın bir alt grubudur. Aynı $g_{jk}$ fonksiyonları $U_j \times \mathbb{C}$ çarpımlarını bir *holomorf doğru demetine* yapıştırır ve $H^1(X, \mathcal{O}^\ast)$, izomorfizma farkıyla doğru demetlerinin grubudur.

::: theorem thm:stei-picard (Bir Stein manifoldu üzerinde doğru demetleri) {lean="none: rests on thm:stei-b"}
$X$ bir Stein manifoldu olsun.

1. Üstel diziler $H^1(X, \mathcal{O}^\ast) \cong H^2(X, \mathbb{Z}) \cong H^1(X, \mathcal{C}^\ast)$ izomorfizmalarını verir.
2. İkinci Cousin probleminin $(f_j)$ verilerinin ancak ve ancak $U_j \cap U_k$ üzerinde $h_k/h_j = f_j/f_k$ olan sürekli $h_j : U_j \to \mathbb{C} \setminus \{0\}$ fonksiyonları varsa bir çözümü vardır. $H^2(X, \mathbb{Z}) = 0$ ise bütün verilerin bir çözümü vardır.
:::

::: proof
@eq:stei-exponential dizisinin uzun tam dizisi şunu içerir:
$$ H^1(X, \mathcal{O}) \to H^1(X, \mathcal{O}^\ast) \to H^2(X, \mathbb{Z}) \to H^2(X, \mathcal{O}) . $$ {#eq:stei-chern}
Dıştaki gruplar B teoremi gereğince $0$'dır. $\mathcal{C}$ demeti pürüzsüz fonksiyonlar üzerinde bir modüldür, dolayısıyla @lem:stei-fine gereğince $q \ge 1$ için $H^q(X, \mathcal{C}) = 0$'dır. Bu, ikinci izomorfizmayı verir. $\mathcal{O} \to \mathcal{C}$ içermesi bir diziyi ötekine götürür. Demek ki $H^1(X, \mathcal{O}^\ast) \to H^1(X, \mathcal{C}^\ast)$ dönüşümü de bir izomorfizmadır. $(g_{jk})$'nin sınıfı bir grupta ancak ve ancak ötekinde $1$ ise $1$'dir ve bu 2. maddedir.
:::

Demek ki holomorf fonksiyonlar üzerine bir problemin, sürekli fonksiyonlar için engel yoksa bir çözümü vardır. Bunu kullanmak için bazı $H^2(X, \mathbb{Z})$ gruplarını hesaplarız.

::: lemma lem:stei-annuli (Basit kümeler üzerinde sabit demetler) {lean="none: rests on lem:stei-slices and thm:drvf-mayer-vietoris"}
$M$ bir değişmeli grup olsun. $B$, bir $\mathbb{R}^{2m}$'de açık bir kutu olsun; sonsuz uzunlukta kenarlara izin verilir. $R$ ve $R'$, $0 \le r_1 < r_2 \le \infty$ olan $\{r_1 < |z| < r_2\}$ açık dairesel halkaları olsun.

1. $q \ge 1$ için $H^q(B, M) = 0$'dır.
2. $H^1(B \times R, M) \cong M$'dir ve $q \ge 2$ için $H^q(B \times R, M) = 0$'dır.
3. $H^2(R \times R', M) \cong M$'dir ve $q \ge 3$ için $H^q(R \times R', M) = 0$'dır.
:::

::: proof
*Madde 1.* $B$, aralarında $B_\nu \subseteq K_\nu \subseteq B_{\nu + 1}$ olan kapalı $K_\nu$ kutuları bulunan açık $B_1 \subseteq B_2 \subseteq \dots$ kutularının birleşimidir. @lem:stei-slices gereğince $H^q(B_{\nu + 1}, M) \to H^q(B_\nu, M)$ dönüşümleri $q \ge 1$ için $0$'dır. $q = 0$ için bunlar $M$'nin özdeşliğidir. @thm:stei-b teoreminin ispatının 1. ve 2. adımlarındaki gibi $q \ge 1$ için $H^q(B, M) = 0$ elde ederiz. $q = 1$ için, örten dönüşümlerden oluşan bir kulenin türetilmiş limitinin $0$ olduğunu kullanırız.

*Bir kutuyla çarpımlar.* $Z$, $B$ ya da $R'$ ve $J$, $\mathbb{R}^2$'de açık bir kutu olsun. $Z \times J \to Z$ izdüşümü $H^q(Z, M) \to H^q(Z \times J, M)$ izomorfizmalarını indükler. $Z = B$ için bu 1. maddedir. $Z = R'$ için, $|z|$ yerine $\log|z|$ ile, kutupsal koordinatları kullanırız. Demek ki $R'$, bir aralık ile bir çemberin çarpımıdır. Çemberi, kesişimleri iki yaydan oluşan iki açık yayla örteriz. O zaman $R' = V_1 \cup V_2$'dir ve $V_1$, $V_2$ ve $V_1 \cap V_2$'nin iki parçası kutulara homeomorftur. İzdüşüm, @thm:drvf-mayer-vietoris teoreminin $V_1$ ve $V_2$ için olan dizisini $V_1 \times J$ ve $V_2 \times J$ için olanına götürür. Kutu durumu ve beş lemması (@thm:chcx-five) gereğince $R'$ için izomorfizmalar elde ederiz.

*2\. ve 3. maddeler.* $h^q = H^q(Z, M)$ yazalım. Aynı şekilde $R = V_1 \cup V_2$'dir ve $Z \times V_1$, $Z \times V_2$ ve $Z \times (V_1 \cap V_2)$'nin iki parçasının kohomolojisi, $Z$'ye izdüşümle, $h^q$'dur. Bu özdeşleştirmeyle Mayer-Vietoris dizisindeki $H^q(Z \times V_1) \oplus H^q(Z \times V_2) \to H^q(Z \times (V_1 \cap V_2))$ dönüşümü şudur:
$$ h^q \oplus h^q \to h^q \oplus h^q , \qquad (a, b) \mapsto (a - b, a - b) . $$
Çekirdeği ve koçekirdeği $h^q$'ya izomorftur. Buna göre bir $0 \to h^{q - 1} \to H^q(Z \times R, M) \to h^q \to 0$ tam dizisi vardır. $Z = B$ için $h^0 = M$ ve $q \ge 1$ için $h^q = 0$'dır, dolayısıyla 2. madde çıkar. $Z = R'$ için 2. madde $h^0 = h^1 = M$'yi ve $q \ge 2$ için $h^q = 0$'ı verir, dolayısıyla 3. madde çıkar.
:::

Özel olarak $H^2(\mathbb{C}^n, \mathbb{Z}) = 0$'dır. Demek ki $\mathbb{C}^n$ üzerindeki her ikinci Cousin probleminin bir çözümü vardır. İki dairesel halkanın çarpımı üzerinde bu geçerli değildir.

::: example ex:stei-oka (Bir sınıf olarak Oka'nın örneği)
$X = \{(z, w) : \frac34 < |z| < \frac54, \, \frac34 < |w| < \frac54\}$ olsun. İki dairesel halkanın çarpımıdır, dolayısıyla bir holomorfluk bölgesidir ve $H^2(X, \mathbb{Z}) \cong \mathbb{Z}$'dir. $\{w = z + 1\}$ eğrisi $X$ ile $\frac34 < |z|, |z + 1| < \frac54$ olan yerde kesişir. Hiçbir gerçek $z$ bunu sağlamaz. $z > \frac34$ için $z + 1 > \frac54$'tür. $-1 \le z < 0$ için $|z|$ ile $|z + 1|$ sayılarının toplamı $1$'dir, $z < -1$ için farkları $1$'dir. Demek ki eğrinin $X$'te iki parçası vardır; birinde $\operatorname{Im} z > 0$, ötekinde $\operatorname{Im} z < 0$'dır. İkisi de $X$'te kapalıdır. $D$ birinci parça olsun. $p = (e^{2\pi i/3}, e^{\pi i/3})$ noktasını içerir.

$D$ üzerinde $1$. mertebeden sıfırları olan ve başka sıfırı olmayan bir fonksiyon arıyoruz. Veriler, $U_1 = X \setminus \{w = z + 1, \operatorname{Im} z < 0\}$ üzerinde $f_1 = w - z - 1$ ve $U_2 = X \setminus D$ üzerinde $f_2 = 1$'dir. Sürekli anlamda bir çözüm olduğunu varsayalım: $X$ üzerinde sürekli bir $f$; bu, sıfırı olmayan sürekli $h_j$'lerle, $U_1$ üzerinde $f_1h_1$ ve $U_2$ üzerinde $h_2$ olsun. $|z| = |w| = 1$ simidi üzerinde $f$'ye bakın. $|z| = |z + 1| = 1$, $z = e^{\pm 2\pi i/3}$ verdiğinden simit $D$ ile yalnızca $p$'de kesişir. Simidi, $p$ içeride kalacak biçimde bir kareye açın. $f$ fonksiyonunun karenin kenarı üzerinde sıfırı yoktur. Karşılıklı kenarlar aynı değerleri taşır ve zıt yönlerde geçilir. Demek ki $f$'nin kenar boyunca dolanım sayısı $0$'dır. $p$'siz karede kenar, $p$ çevresinde küçük bir çembere deforme edilebilir. Orada $h_1$'in dolanım sayısı $0$'dır. $p$'de $z = e^{2\pi i/3 + i\alpha}$ ve $w = e^{\pi i/3 + i\beta}$ koyun. O zaman şu geçerlidir:
$$ w - z - 1 = i\bigl(e^{\pi i/3}\beta - e^{2\pi i/3}\alpha\bigr) + \text{daha yüksek mertebeden terimler} , $$ {#eq:stei-oka-local}
ve doğrusal kısım bir $\mathbb{R}^2 \to \mathbb{C}$ izomorfizmasıdır. Demek ki $f_1$'in küçük çember boyunca dolanım sayısı $1$ ya da $-1$'dir. Bu, $f$'nin kenar boyunca dolanım sayısının $0$ olmasıyla çelişir.

Demek ki $D$'nin $H^2(X, \mathbb{Z}) \cong \mathbb{Z}$'deki sınıfı $0$ değildir ve holomorf bir çözüm de yoktur. $D$ üzerinde mertebesi $k \ge 1$ olan sıfırlar için dolanım sayıları $\pm k$ ve $0$'dır. Demek ki $D$'nin hiçbir katının çözümü yoktur.
:::

## Karmaşık katsayılar

::: corollary cor:stei-topology (Bir Stein manifoldunun topolojisi) {lean="none: rests on thm:stei-b"}
$X$, $n$ boyutlu bir Stein manifoldu olsun. O zaman $H^q(X, \mathbb{C})$, $X$ üzerindeki kapalı holomorf $q$-formların grubunun, holomorf bir $\eta$ ile $d\eta$ olan tam formlara göre bölüm grubudur. Özel olarak $q > n$ için $H^q(X, \mathbb{C}) = 0$'dır.
:::

::: proof
Şu demet dizisine bakalım:
$$ 0 \to \mathbb{C} \to \mathcal{O} \xrightarrow{d} \Omega^1 \xrightarrow{d} \Omega^2 \to \dots \to \Omega^n \to 0 . $$ {#eq:stei-de-rham}
Tam olduğunu gösterelim. $df = 0$ olan bir fonksiyon yerel sabittir. $\omega$, bir haritada $0$ çevresindeki bir yuvar üzerinde $q \ge 1$ dereceli kapalı holomorf bir form ve $H(z, t) = tz$ olsun. O zaman $H^\ast dz_j = t \, dz_j + z_j \, dt$'dir, dolayısıyla $H^\ast\omega = \alpha_t + dt \wedge \beta_t$'dir; burada $\alpha_t$ ve $\beta_t$, katsayıları $z$'ye göre holomorf olan, $dz_j$'lere göre formlardır. Homotopi formülü (@lem:drc-homotopy-formula) $\omega = d\int_0^1\beta_t \, dt$'yi verir ve $\int_0^1\beta_t \, dt$ holomorf bir formdur. Demek ki dizi tamdır. Bir haritada $\Omega^q$, $N = \binom{n}{q}$ ile $\mathcal{O}^N$'dir, dolayısıyla koherenttir ve $i \ge 1$ için $H^i(X, \Omega^q) = 0$'dır. @thm:drvf-acyclic gereğince dizinin global kesitleri $H^q(X, \mathbb{C})$'yi hesaplar.
:::

Pürüzsüz bir manifold olarak $X$'in boyutu $2n$'dir ve derecelerin yalnızca yarısı ortaya çıkabilir. $X = (\mathbb{C} \setminus \{0\})^2$ için $2$ derecesi, @lem:stei-annuli gereğince, gerçekten ortaya çıkar. $\frac{dz}{z} \wedge \frac{dw}{w}$ formu $0$ olmayan bir sınıf verir.

## Karşıtı

::: theorem thm:stei-serre (Serre) {lean="none: Mathlib has neither Stein manifolds nor coherent analytic sheaves"}
$X$, koherent her $\mathcal{I} \subseteq \mathcal{O}_X$ ideal demeti için $H^1(X, \mathcal{I}) = 0$ olan bir karmaşık manifold olsun. O zaman $X$ bir Stein manifoldudur.
:::

::: proof
$D \subseteq X$ kapalı ayrık bir küme olsun. $x \in D$ için $\mathfrak{m}_x \subseteq \mathcal{O}_{X, x}$ maksimal ideal olsun. $\mathcal{I}$, her $x \in D$'deki filizleri $\mathfrak{m}_x^2$'de olan fonksiyonların demeti olsun. $x \in D$ çevresindeki bir haritada iki koordinatın çarpımlarıyla üretilir, $D$'nin dışında ise $\mathcal{O}_X$'tir. Demek ki koherenttir. $\mathcal{O}_X/\mathcal{I}$'nın kesitleri $\prod_{x \in D}\mathcal{O}_{X, x}/\mathfrak{m}_x^2$'deki ailelerdir. Varsayım gereğince
$$ \mathcal{O}(X) \to \prod_{x \in D}\mathcal{O}_{X, x}/\mathfrak{m}_x^2 $$ {#eq:stei-jets}
örtendir. Demek ki $D$'nin bütün noktalarında değeri ve birinci türevleri önceden verilmiş bir $f \in \mathcal{O}(X)$ vardır.

*Noktalar ve koordinatlar.* $D = \{x, y\}$ ile $f(x) = 0$ ve $f(y) = 1$ olan bir $f$ elde ederiz. $D = \{x\}$ ile, $x$'teki diferansiyelleri bir haritadaki koordinatlarınkiler olan $f_1, \dots, f_n$'yi elde ederiz. @thm:hsev-inverse gereğince bunlar $x$ yakınında bir harita oluşturur.

*Örtüler.* $K \subseteq X$ kompakt olsun. $\hat K_X$ örtüsü kapalıdır, çünkü $f \in \mathcal{O}(X)$ için $|f| \le \max_K|f|$ koşullarıyla verilir. Kompakt olmadığını varsayalım. $L_1 \subseteq L_2 \subseteq \dots$, birleşimi $X$ olan ve her biri sonrakinin iç noktaları kümesinin içinde bulunan kompakt kümeler olsun (@lem:pou-compact-exhaustion). Hiçbir $L_k$, $\hat K_X$'i içermez. Demek ki birbirinden farklı $x_k \in \hat K_X \setminus L_k$ noktaları seçebiliriz. Her $L_k$ bunların yalnızca sonlu sayıdasını içerir, dolayısıyla $D = \{x_1, x_2, \dots\}$ kapalı ve ayrıktır. Demek ki bütün $k$'ler için $f(x_k) = k$ olan bir $f \in \mathcal{O}(X)$ vardır. Ama $x_k \in \hat K_X$ olduğundan $|f(x_k)| \le \max_K|f|$'dir. Bu bir çelişkidir.
:::

Demek ki Stein manifoldları tam olarak, üzerinde B teoreminin geçerli olduğu karmaşık manifoldlardır. Açık bir $\Omega \subseteq \mathbb{C}^n$ kümesi için bu, @thm:dhol-cartan-thullen teoremindekilere denk olan bir özellik daha demektir.

::: check chk:stei-consequences
1. $z^2 + z^{-3}$ fonksiyonunu $\{zw = 1\}$'den $\mathbb{C}^2$'ye iki yoldan genişletin ve farkı $zw - 1$'in bir katı olarak yazın.
2. $X = \mathbb{C}^2$, $f_1 = z$ ve $f_2 = 1 - zw$ olsun. $a_1f_1 + a_2f_2 = 1$ olan $a_1$ ve $a_2$'yi bulun.
3. $\mathbb{C}^2 \setminus \{0\}$, @cor:stei-topology gereğince Stein olabilir mi? $S^3$ küresine homotopi denktir. $H^3(S^3, \mathbb{C}) \cong \mathbb{C}$ olduğunu kullanın.
:::
