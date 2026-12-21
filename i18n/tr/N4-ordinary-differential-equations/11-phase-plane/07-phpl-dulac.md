---
title: Periyodik yörüngeleri dışlamak
source: content/N4-ordinary-differential-equations/11-phase-plane/07-phpl-dulac.md
source_hash: "46c14191"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İndis ilk bir test verdi: kapalı bir yörünge, indisleri toplamı $1$ olan denge noktalarını çevrelemelidir. İndisler uyduğunda test hiçbir şey söylemez. Sönümlü Duffing sistemi @eq:phpl-duffing için $(1, 0)$ noktasında indisi $1$ olan bir odak vardır, bu yüzden indis onun çevresinde bir kapalı yörüngeye ve üç denge noktasının hepsini çevreleyen bir kapalı yörüngeye izin verir. Yine de @fig:phpl-duffing içindeki portre hiçbirini göstermez ve sürtünme nedenini düşündürür: enerji her turda kaybolur, bu yüzden bir çözüm başladığı yere geri dönemez. Bu kısım o fikri iki teste dönüştürür. Birincisi, çözümler boyunca azalan bir fonksiyon kullanır. İkincisi Green teoremini kullanır: kapalı bir yörünge boyunca alan yörüngeye teğettir, bu yüzden alanın yörüngeden geçen akısı $0$'dır ve içerideki diverjansın iki işareti de alması gerekir.

## Gradyan sistemleri

$V \colon W \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun. $\mathbf{x}' = -\nabla V(\mathbf{x})$ sistemine gradyan sistemi denir. Çözümleri $V$'nin grafiği üzerinde aşağı doğru, düzey eğrilerini keserek ve $V$'nin en hızlı düştüğü yönde akar.

::: proposition prop:phpl-gradient-no-cycle (Gradyan sistemlerinin kapalı yörüngesi yoktur)
$V \colon W \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun. $\mathbf{x}' = -\nabla V(\mathbf{x})$ sisteminin denge noktası olmayan her çözümü boyunca $V$ kesin olarak azalır. Bu yüzden sistemin kapalı yörüngesi yoktur.
:::

::: proof
$\mathbf{x}$ bir çözüm olsun. Zincir kuralı gereğince şu eşitlik geçerlidir:
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = - \lVert \mathbf{x}'(t) \rVert^2 . $$
Bir $t_0$ için $\mathbf{x}'(t_0) = \mathbf{0}$ ise $\mathbf{x}(t_0)$ bir denge noktasıdır ve teklikten dolayı $\mathbf{x}$ sabittir. Yani denge noktası olmayan bir çözüm için türev her anda negatiftir ve $V(\mathbf{x}(t))$ kesin olarak azalır. Böyle bir çözümün bir $T > 0$ periyodu olsaydı $V(\mathbf{x}(T)) = V(\mathbf{x}(0))$ olurdu ve bu kesin azalmayla çelişirdi.
:::

::: lean prop:phpl-gradient-no-cycle
:::

İspat düzlemi kullanmaz ve sonuç $\mathbb{R}^n$ içinde de geçerlidir. Bir gradyan sistemini tanımak için N2'den şunu hatırlayın: yıldız biçimli bir açık küme üzerinde $C^1$ sınıfından bir alan, ancak ve ancak skaler rotasyoneli $0$ ise bir gradyandır (@prop:li-conservative-closed, @thm:poincare-lemma). Yani $W$ yıldız biçimliyse @eq:phpl-system sistemi, ancak ve ancak $W$ üzerinde $\partial f / \partial y = \partial g / \partial x$ ise bir gradyan sistemidir.

::: example ex:phpl-gradient (Bir gradyan sistemi ve bir korunumlu sistem)
$\mathbb{R}^2$ üzerindeki $x' = -2x - 2xy$, $y' = -x^2 - 2y$ sistemi için $\partial f / \partial y = -2x = \partial g / \partial x$ olur. Gerçekten de bu sistem, $V(x, y) = x^2 y + x^2 + y^2$ için $-\nabla V$'dir ve @prop:phpl-gradient-no-cycle gereğince kapalı yörüngesi yoktur. Denge noktaları, $V$'nin minimumu olan kararlı düğüm $(0, 0)$ ve eyerler $(\pm \sqrt2, -1)$'dir. $x' = y$, $y' = -\sin x$ sarkacı bir gradyan sistemi değildir: burada $\partial f / \partial y = 1$ ve $\partial g / \partial x = -\cos x$'tir. Alanı enerjinin düzey eğrilerine teğettir, oysa bir gradyan alanı onları dik açıyla keserdi; ayrıca sarkacın çok sayıda kapalı yörüngesi vardır.
:::

## Bendixson ve Dulac ölçütü

$\Gamma$ kapalı bir yörünge olsun ve $R$, $\Gamma$ ile iç bölgesinin birleşimi olsun. $\Gamma$'nın her noktasında $\mathbf{f}$ alanı bir çözümün hızıdır, bu yüzden $\Gamma$'ya teğettir ve dış normal $\mathbf{n}$ yönündeki bileşeni $0$'dır. Akı biçimindeki Green teoremi (@prop:green-flux-form) gereğince şu eşitlik geçerlidir:
$$ \iint_R \operatorname{div} \mathbf{f} \, dA = \int_\Gamma \mathbf{f} \cdot \mathbf{n} \, ds = 0 . $$ {#eq:phpl-flux-zero}
Yani $\operatorname{div} \mathbf{f} = \partial f / \partial x + \partial g / \partial y$, $R$'nin tamamında ne pozitif ne de negatif olabilir. Bendixson bu testi 1901'de ortaya koydu. Dulac, alan pozitif bir fonksiyonla çarpıldığında yörüngelerin değişmediğini, diverjansın ise değiştiğini fark etti. Bu serbestlik testi çok daha güçlü kılar.

::: definition def:phpl-dulac (Dulac fonksiyonu)
$D \subseteq W$ açık bir küme olsun ve $B \colon D \to \mathbb{R}$ fonksiyonu $C^1$ sınıfından olsun. Şu ifadeyi ele alın:
$$ \operatorname{div} (B \mathbf{f}) = \frac{\partial (B f)}{\partial x} + \frac{\partial (B g)}{\partial y} $$
Bu ifade $D$'nin her noktasında $\ge 0$ ya da her noktasında $\le 0$ ise ve $D$'nin boş olmayan hiçbir açık alt kümesinde özdeş olarak $0$ değilse $B$'ye $D$ üzerinde $\mathbf{f}$ için bir **Dulac fonksiyonu** (Dulac function) denir.
:::

::: lean def:phpl-dulac
:::

$B = 1$ sabiti, $\operatorname{div} \mathbf{f}$ burada tek işaretliyse $D$ üzerinde bir Dulac fonksiyonudur. Açık alt kümeler üzerindeki koşul, $\operatorname{div}(B \mathbf{f})$ ifadesinin bir eğri üzerinde ya da birkaç noktada sıfır olmasına izin verir.

::: theorem thm:phpl-dulac (Bendixson ve Dulac ölçütü)
$D \subseteq W$, $D$ içindeki her basit kapalı eğrinin iç bölgesi $D$ içinde kalacak biçimde açık bir küme olsun ve $B$, $\mathbf{f}$ için $D$ üzerinde bir Dulac fonksiyonu olsun. O zaman @eq:phpl-system sisteminin hiçbir kapalı yörüngesi $D$ içinde yer almaz.
:::

::: proof
$D$ içinde bir $\Gamma$ kapalı yörüngesi olduğunu varsayalım ve $\mathbf{x}$, bu yörünge üzerinde en küçük periyodu $T > 0$ olan bir çözüm olsun. $[0, T]$ üzerinde çözüm, $C^1$ sınıfından basit bir kapalı eğridir ve $\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t))$ teğeti hiçbir zaman $\mathbf{0}$ değildir. $U$, $\Gamma$'nın iç bölgesi ve $R = \Gamma \cup U$ olsun. $D$ üzerindeki varsayım gereğince $R \subseteq D$ olur. $\mathbf{F} = B \mathbf{f}$ alanı açık $D$ kümesi üzerinde $C^1$ sınıfındandır, bu yüzden @prop:green-flux-form ona $R$ üzerinde uygulanır. $\Gamma$'nın her noktasında $\mathbf{F}$, teğetin bir katıdır, yani $\mathbf{F} \cdot \mathbf{n} = 0$ olur ve şu eşitlik geçerlidir:
$$ \iint_R \operatorname{div} (B \mathbf{f}) \, dA = 0 . $$
$D$ üzerinde $\operatorname{div}(B \mathbf{f}) \ge 0$ olsun; diğer durum işaretler ters çevrilerek aynı biçimde yapılır. $U$ açık ve boş olmayan bir kümedir, bu yüzden tanıma göre $\delta = \operatorname{div}(B \mathbf{f})(\mathbf{p}) > 0$ olacak biçimde bir $\mathbf{p} \in U$ noktası vardır. Diverjans sürekli olduğundan, $\mathbf{p}$ çevresinde $U$ içinde kalan bir $K$ dairesinde $\delta / 2$'den büyüktür. O zaman $R$ üzerindeki integral en az $\frac{\delta}{2} \operatorname{area}(K) > 0$ olur ve bu bir çelişkidir.
:::

$D$ üzerindeki varsayım her yıldız biçimli açık küme için, yani daireler, yarı düzlemler, şeritler ve kadranlar için geçerlidir. Gerçekten, $D$ kümesi $\mathbf{c}$ noktasına göre yıldız biçimli olsun ve $\mathbf{q} \notin D$ olsun. $s \ge 0$ için $\mathbf{q} + s(\mathbf{q} - \mathbf{c})$ noktası $D$ içinde olsaydı, ondan $\mathbf{c}$'ye giden doğru parçası $D$ içinde olurdu ve $\mathbf{q}$'dan geçerdi. Yani $\mathbf{q}$'dan $\mathbf{c}$'den uzağa giden yarı doğru $D$'yi kesmez ve $D$ içindeki her eğriyi de kesmez. Basit bir kapalı eğriyi kesmeyen sınırsız bağlantılı bir küme eğrinin dışında yer alır, bu yüzden $\mathbf{q}$, $D$ içindeki her basit kapalı eğrinin dışındadır.

::: example ex:phpl-dulac-duffing (Sürtünme çevrimleri dışlar)
Sönümlü Duffing sistemi @eq:phpl-duffing için $\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}\big( x - x^3 - \tfrac14 y \big) = -\tfrac14$ olur. Yani $B = 1$, $\mathbb{R}^2$ üzerinde bir Dulac fonksiyonudur ve sistemin hiçbir kapalı yörüngesi yoktur. Aynısı, her $c \ne 0$ ve $C^2$ sınıfından her $U$ için $x'' + c x' + U'(x) = 0$ denklemi için de geçerlidir, çünkü diverjans $-c$'dir.
:::

::: example ex:phpl-dulac-lv (Lotka ve Volterra'nın kırılgan çevrimleri)
$a, b, c, d, e > 0$ olsun ve av kendisiyle rekabet etsin:
$$ x' = x (a - e x - b y) , \qquad y' = y (-c + d x) . $$ {#eq:phpl-lv-logistic}
Burada $\operatorname{div} \mathbf{f} = a - 2 e x - b y - c + d x$ ifadesi $Q$ içinde iki işareti de alır ve $B = 1$ işe yaramaz. Açık $Q$ kadranı üzerinde $B(x, y) = 1 / (x y)$ alın. O zaman $B \mathbf{f} = \big( (a - e x - b y) / y , \, (-c + d x) / x \big)$ olur ve şu eşitsizlik geçerlidir:
$$ \operatorname{div} (B \mathbf{f}) = -\frac{e}{y} + 0 < 0 \quad \text{şu küme üzerinde: } Q . $$
Kadran dışbükeydir, bu yüzden @thm:phpl-dulac gereğince hiçbir kapalı yörünge $Q$ içinde yer almaz. Bu, @pit:phpl-lv-fragile içindeki iddiadır.
:::

Aynı $B = 1 / (x y)$ fonksiyonu, $e = 0$ durumu olan Lotka-Volterra sisteminin @eq:phpl-lotka-volterra kendisi için bir bilgi vermez: o zaman $Q$'nun tamamında $\operatorname{div}(B \mathbf{f}) = 0$ olur ve sistemin $\mathbf{p}$ dışında $Q$'nun her noktasından geçen bir kapalı yörüngesi vardır. Diverjansın sıfır olması bir rastlantı değildir. Yıldız biçimli bir küme üzerinde $\operatorname{div}(B \mathbf{f}) = 0$ ise $(-B g, B f)$ alanının skaler rotasyoneli $0$'dır, bu yüzden @thm:poincare-lemma gereğince bir $H$ fonksiyonunun gradyanıdır ve $H$ bir ilk integraldir: $\frac{d}{dt} H(\mathbf{x}) = -B g f + B f g = 0$. $B = 1/(xy)$ için bu $H$, işaret farkıyla @eq:phpl-lv-integral fonksiyonudur.

@eq:phpl-competition ile verilen rekabet eden türler için aynı $B = 1/(xy)$, $Q$ üzerinde $\operatorname{div}(B \mathbf{f}) = -1/y - 1/x < 0$ verir ve yine hiçbir kapalı yörünge $Q$ içinde yer almaz. @ex:phpl-competition-no-cycle bunu indisle bulmuştu. Dulac testinin denge noktalarını bilmesi gerekmez ve test, $b_1, c_2 > 0$ olan her $x' = x(a_1 - b_1 x - c_1 y)$, $y' = y(a_2 - b_2 x - c_2 y)$ için, $Q$ içindeki denge noktası indisi $1$ olan bir düğüm olduğunda da çalışır.

Genel olarak bir Dulac fonksiyonu bulan bir kural yoktur. Eksenlerin değişmez olduğu nüfus modellerinde $B = x^p y^q$ deneyin ve diverjansı sade yapacak üsleri seçin. $x'' + h(x, x') = 0$ denklemi için önce $B = 1$, sonra $B = e^{k x}$ ya da $B = e^{k y}$ deneyin.

## Testin durduğu yer

@thm:phpl-dulac testi yalnızca $D$ bölgesinde geçerlidir ve birçok sistemin diverjansı işaret değiştirir. O zaman test yine de bir kapalı yörüngenin nerede bulunamayacağını söyler ve bu çoğu zaman işe yarar. @fig:phpl-dulac iki durumu gösteriyor.

::: example ex:phpl-van-der-pol-strip (van der Pol şeridi)
$\mu > 0$ için $x'' - \mu (1 - x^2) x' + x = 0$ van der Pol denklemi şu sistemdir:
$$ x' = y , \qquad y' = \mu (1 - x^2) y - x . $$ {#eq:phpl-van-der-pol}
Diverjansı $\mu (1 - x^2)$'dir ve $|x| < 1$ şeridinde pozitiftir. Şerit dışbükeydir, bu yüzden hiçbir kapalı yörünge onun içinde yer almaz. Tek denge noktası $(0, 0)$'dır; izi $\mu > 0$, determinantı $1$'dir ve indisi $1$ olan kararsız bir düğüm ya da odaktır. Bölüm 12 sistemin bir kapalı yörüngesi olduğunu ispatlar ve yalnızca bir tane olduğunu belirtir. Bu örneğe göre yörünge, @fig:phpl-dulac (a) içindeki vurgu renkli eğrinin yaptığı gibi şeridi terk etmelidir.
:::

::: figure fig:phpl-dulac {fig=n4-phpl-dulac panels=2 width=1.0}
Diverjansın tek işaretli olduğu yerler. (a) $\mu = 1$ için van der Pol sistemi @eq:phpl-van-der-pol: diverjans gölgeli $|x| < 1$ şeridinde pozitiftir ve kapalı yörünge (vurgu renginde) şeridi terk eder. (b) @eq:phpl-ring sistemi: diverjans $2 - 4 r^2$, gölgeli $r > 1/\sqrt2$ halkasında negatiftir ve yine de birim çember (vurgu renginde) bu halkada bir kapalı yörüngedir, çünkü halkanın bir deliği vardır.
:::

::: pitfall pit:phpl-dulac-holes (Bölgenin deliği olmamalıdır)
$D$ üzerindeki varsayım atlanamaz. Şu sistemi ele alın:
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x $$ {#eq:phpl-ring}
Bu sistem kutupsal koordinatlarda $r' = r(1 - r^2)$, $\theta' = 1$ biçimini alır, bu yüzden birim çember, saat yönünün tersine dolanılan bir kapalı yörüngedir. Diverjans $2 (1 - r^2) - 2 x^2 - 2 y^2 = 2 - 4 r^2$ olur; bu, $D = \{ r > 1/\sqrt2 \}$ halkasında negatiftir ve birim çember $D$ içindedir. İspat çöker, çünkü çemberin iç bölgesi $D$'ye ait olmayan $r \le 1/\sqrt2$ dairesini içerir ve orada diverjans pozitiftir. Bir halka üzerinde Green teoreminin verebildiği, delik çevresinde en çok bir kapalı yörünge olduğudur (@exr:phpl-dulac-annulus).
:::

Böylece kapalı yörüngeleri dışlamak için üç yolumuz var: içerideki denge noktalarının indisi, çözümler boyunca azalan bir fonksiyon ve Dulac testi. Hiçbiri bir kapalı yörüngenin var olduğunu ispatlamaz. Bu, Bölüm 12'nin konusudur ve @eq:phpl-ring sistemi, denge noktası dışındaki her yörüngeyi çeken çemberiyle orada ilk örnektir.

::: check chk:phpl-dulac
1. $x' = y + x^3$, $y' = -x + y^3$ sisteminin kapalı yörüngesi var mı?
2. $x' = y$, $y' = x$ bir gradyan sistemi midir? $x' = y$, $y' = -x$ bir gradyan sistemi midir?
3. $B = 1/(xy)$ ile @thm:phpl-dulac, @eq:phpl-lotka-volterra sisteminin kapalı yörüngelerini neden dışlamaz?
:::
