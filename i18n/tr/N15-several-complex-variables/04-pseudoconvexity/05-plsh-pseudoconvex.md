---
title: "Sözde dışbükey bölgeler"
source: content/N15-several-complex-variables/04-pseudoconvexity/05-plsh-pseudoconvex.md
source_hash: "f68811aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Bölüm 3'ün düşüncelerini, $f$ holomorf olmak üzere $\log \lvert f \rvert$'nin yerine çoklu alt harmonik fonksiyonlarla yineler.

Bir $\Omega \ne \mathbb{C}^n$ açık kümesi için
$$ d_\Omega(z) = \min \{ \lvert z - p \rvert : p \in \mathbb{C}^n \setminus \Omega \} , \qquad z \in \Omega , $$ {#eq:plsh-distance}
tümleyene Öklid uzaklığı olsun. $\lvert d_\Omega(z) - d_\Omega(z') \rvert \le \lvert z - z' \rvert$'dir, dolayısıyla $-\log d_\Omega$ süreklidir. Her sınır noktasında $\infty$'a yaklaşır. Her $c \in \mathbb{R}$ için $\{ z \in \Omega : p(z) \le c \}$ kompaktsa, sürekli bir $p \colon \Omega \to \mathbb{R}$ fonksiyonu bir *tüketme fonksiyonudur*.

::: definition def:plsh-pseudoconvex (Sözde dışbükey bölge) {lean="none: not in Mathlib"}
Üzerinde sürekli bir çoklu alt harmonik tüketme fonksiyonu varsa bir $\Omega \subseteq \mathbb{C}^n$ açık kümesine **sözde dışbükey bölge** (pseudoconvex domain) denir. @def:dhol-domain tanımındaki gibi, $\Omega$'nın bağlantılı olması gerekmez.
:::

$\mathbb{C}^n$ kümesi $p(z) = \lvert z \rvert^2$ ile, boş küme boş fonksiyonla sözde dışbükeydir. @eq:plsh-ball gereğince $B_n$ yuvarı $p(z) = -\log(1 - \lvert z \rvert^2)$ ile sözde dışbükeydir.

::: definition def:plsh-hull (Çoklu alt harmonik örtü) {lean="none: not in Mathlib"}
$K$, bir $\Omega \subseteq \mathbb{C}^n$ açık kümesinin kompakt bir altkümesi olsun. $K$'nin $\Omega$ içindeki **çoklu alt harmonik örtü**sü (plurisubharmonic hull)
$$ \hat K_\Omega^{\mathrm{psh}} = \Bigl\{ z \in \Omega : v(z) \le \max_K v \text{ şunların hepsi için: } v \in \operatorname{PSH}(\Omega) \Bigr\} , $$ {#eq:plsh-hull}
kümesidir ve $K = \emptyset$ için $\hat K_\Omega^{\mathrm{psh}} = \emptyset$'dir.
:::

Maksimum vardır, çünkü $v$ üstten yarı süreklidir ve $K$ kompakttır. $f \in \mathcal{O}(\Omega)$ olan $\log \lvert f \rvert$ fonksiyonları $v$'lerin arasındadır ve @def:dhol-hull tanımının koşullarını verirler. Demek ki şu geçerlidir:
$$ K \subseteq \hat K_\Omega^{\mathrm{psh}} \subseteq \hat K_\Omega . $$ {#eq:plsh-two-hulls}

Bir *holomorf disk*, $\Delta$'da holomorf olan sürekli bir $\varphi \colon \overline\Delta \to \mathbb{C}^n$ dönüşümüdür. Bir *sürekli disk ailesi*, her $\varphi_t$ bir holomorf disk olacak biçimde, $[0, 1] \times \overline\Delta$'dan $\mathbb{C}^n$'ye sürekli bir $(t, \zeta) \mapsto \varphi_t(\zeta)$ dönüşümüdür.

::: theorem thm:plsh-pseudoconvex (Sözde dışbükeyliğin dört biçimi) {lean="none: not in Mathlib"}
Bir $\Omega \subsetneq \mathbb{C}^n$ açık kümesi için şu ifadeler denktir.

1. $-\log d_\Omega$ fonksiyonu $\Omega$ üzerinde çoklu alt harmoniktir.
2. $\Omega$ sözde dışbükeydir.
3. Her $K \subset \Omega$ kompakt kümesi için $\hat K_\Omega^{\mathrm{psh}}$ örtüsü $\Omega$'nın kompakt bir altkümesinin içindedir.
4. $(\varphi_t)$, $\varphi_0(\overline\Delta) \subset \Omega$ olan ve her $t \in [0, 1]$ için $\varphi_t(\partial\Delta) \subset \Omega$ olan bir sürekli disk ailesi olsun. O zaman her $t \in [0, 1]$ için $\varphi_t(\overline\Delta) \subset \Omega$'dır.

$\Omega = \mathbb{C}^n$ için (2), (3) ve (4) ifadeleri doğrudur.
:::

(4) ifadesi **diskler için süreklilik ilkesi**dir (continuity principle for discs). Sözle: sınırı $\Omega$'nın içinde kalarak hareket eden bir disk $\Omega$'dan çıkamaz. İspat bir döngü izler. (4)'ten (1)'e olan adımda, bir $a$ noktasının çevresine bir disk koyar ve her noktasında ona, tümleyene uzaklıktan daha kısa bir vektör ekleriz. O zaman merkez bize $d_\Omega(a)$'nın ne kadar büyük olduğunu söyler.

::: proof
**(1), (2)'yi gerektirir.** $p(z) = \lvert z \rvert^2 - \log d_\Omega(z)$ olsun. Bu fonksiyon sürekli ve çoklu alt harmoniktir. Bir $q \notin \Omega$ noktası sabitleyin. O zaman $d_\Omega(z) \le \lvert z \rvert + \lvert q \rvert$'dur, dolayısıyla şu geçerlidir:
$$ p(z) \ge \lvert z \rvert^2 - \log(\lvert z \rvert + \lvert q \rvert) . $$ {#eq:plsh-exhaustion-bound}
$c \in \mathbb{R}$ olsun. Bu sınır gereğince $\{ p \le c \}$ kümesi sınırlıdır. Üzerinde $-\log d_\Omega \le c$'dir, dolayısıyla $d_\Omega \ge e^{-c}$'dir. Kümenin bir limit noktasının $\Omega$'nın tümleyenine uzaklığı en az $e^{-c}$'dir, dolayısıyla bu nokta $\Omega$'dadır. $p$ sürekli olduğundan küme $\mathbb{C}^n$ içinde kapalıdır ve bu yüzden kompakttır.

**(2), (3)'ü gerektirir.** $p$, @def:plsh-pseudoconvex tanımındaki gibi bir tüketme fonksiyonu olsun. $K \ne \emptyset$ için $c = \max_K p$ olsun. $v = p$ ile örtünün tanımı $\hat K_\Omega^{\mathrm{psh}} \subseteq \{ p \le c \}$ verir.

**(3), (4)'ü gerektirir.** $K = \{ \varphi_t(\zeta) : t \in [0, 1], \lvert \zeta \rvert = 1 \}$ kümesi $\Omega$'nın kompakt bir altkümesidir. $L \subset \Omega$ onun örtüsünü içeren kompakt bir küme olsun ve $T$, $\varphi_t(\overline\Delta) \subset \Omega$ olan bütün $t$'lerin kümesi olsun. $0 \in T$'dir.

*$T$ açıktır.* $\varphi_t(\zeta) \in \Omega$ olan bütün $(t, \zeta)$'ların kümesi $[0, 1] \times \overline\Delta$ içinde açıktır. $\{ t \} \times \overline\Delta$'yı içeriyorsa, $\overline\Delta$ kompakt olduğundan, $t$ yakınındaki her $t'$ için $\{ t' \} \times \overline\Delta$'yı da içerir.

*$T$ kapalıdır.* $t \in T$ ve $v \in \operatorname{PSH}(\Omega)$ olsun. O zaman $v \circ \varphi_t$, $\overline\Delta$ üzerinde üstten yarı süreklidir ve $\Delta$'da alt harmoniktir. $\partial\Delta$ üzerinde en çok $\max_K v$'dir. Maksimum ilkesi gereğince her $\zeta \in \overline\Delta$ için $v(\varphi_t(\zeta)) \le \max_K v$'dir. Bu her $v$ için doğrudur, dolayısıyla $\varphi_t(\overline\Delta) \subseteq \hat K_\Omega^{\mathrm{psh}} \subseteq L$'dir. Şimdi $t_k \in T$ ve $t_k \to t$ ise her $\zeta$ için $\varphi_t(\zeta) = \lim \varphi_{t_k}(\zeta) \in L$'dir ve bu yüzden $t \in T$'dir.

$[0, 1]$ aralığı bağlantılıdır, dolayısıyla $T = [0, 1]$'dir.

**(4), (1)'i gerektirir.** $a \in \Omega$ ve $w \in \mathbb{C}^n$, $\lvert \zeta \rvert \le 1$ için $a + \zeta w \in \Omega$ olacak biçimde verilsin. $v = -\log d_\Omega$ için @eq:plsh-psh-mean eşitsizliğini gösteririz. $\varepsilon > 0$ olsun. @cor:sw-trigonometric gereğince şunu sağlayan gerçek bir $g$ trigonometrik polinomu vardır:
$$ -\log d_\Omega(a + e^{i\theta} w) < g(\theta) < -\log d_\Omega(a + e^{i\theta} w) + \varepsilon \qquad \text{her değer için: } \theta . $$ {#eq:plsh-trig}
$g(\theta) = c_0 + \sum_{k=1}^m (\alpha_k \cos k\theta + \beta_k \sin k\theta)$ yazın. O zaman $f(\zeta) = c_0 + \sum_{k=1}^m (\alpha_k - i \beta_k) \zeta^k$ polinomu için $g(\theta) = \operatorname{Re} f(e^{i\theta})$'dır. $\lvert b \rvert \le 1$ olan bir $b \in \mathbb{C}^n$ alın ve şunu tanımlayın:
$$ \varphi_t(\zeta) = a + \zeta w + t \, e^{-f(\zeta)} \, b , \qquad 0 \le t \le 1 , \ \lvert \zeta \rvert \le 1 . $$ {#eq:plsh-moving}
Bu bir sürekli disk ailesidir ve $\varphi_0(\overline\Delta) \subset \Omega$'dır. $\zeta = e^{i\theta}$ için eklenen vektörün uzunluğu en çok $e^{-g(\theta)} < d_\Omega(a + \zeta w)$'dir. Demek ki her $t$ için $\varphi_t(\partial\Delta) \subset \Omega$'dır. (4) gereğince $\varphi_1(0) = a + e^{-c_0} b$ noktası $\Omega$'dadır. $b$, $\lvert b \rvert \le 1$ olan herhangi bir vektör olduğundan $d_\Omega(a) \ge e^{-c_0}$'dır. Bu yüzden şu geçerlidir:
$$ -\log d_\Omega(a) \le c_0 = \frac{1}{2\pi} \int_0^{2\pi} g(\theta) \, d\theta \le \frac{1}{2\pi} \int_0^{2\pi} -\log d_\Omega(a + e^{i\theta} w) \, d\theta + \varepsilon . $$
Şimdi $\varepsilon \to 0$ alın.

**$\Omega = \mathbb{C}^n$ durumu.** (2) ifadesi $\lvert z \rvert^2$ ile doğrudur, (2)'den (3)'ün ispatı $\Omega \ne \mathbb{C}^n$'yi kullanmamıştır ve (4) aşikârdır.
:::

::: example ex:plsh-discs (Bir Hartogs şeklinden çıkan bir disk)
$H$, @eq:dhol-figure Hartogs şekli, yani $\Delta^2$'nin $\lvert z \rvert < a$ ya da $\lvert w \rvert > b$ olan noktaları olsun. $a \le \lvert z_0 \rvert < 1$ olan $z_0$'ı, $b < c < 1$ olan $c$'yi ve $0 \le t \le 1$ için $\varphi_t(\zeta) = (t z_0, c \zeta)$ disklerini alın. $\varphi_0$ diski $H$'nin içindedir ve $c > b$ olduğundan bütün sınır çemberleri $H$'nin içindedir. Ama $\varphi_1(0) = (z_0, 0)$, $H$'de değildir. Demek ki (4) yanlıştır ve $H$ sözde dışbükey değildir. Kısım 4.1'in $(x, \frac12 \zeta)$ diskleri $S$ kabuğu için aynısını yapar. @fig:plsh-discs iki aileyi de gösterir.
:::

::: figure fig:plsh-discs {fig=n15-plsh-discs width=0.95 panels=2}
$\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde disk aileleri. $z$'si sabit olan bir disk düşey bir doğru parçasıdır ve sınır çemberi üst uçtur. Solda: $a = 0.4$ ve $b = 0.6$ olan bir Hartogs şekli. Doğru parçaları sağa hareket eder ve bölgeden çıkar. Sağda: $S$ kabuğunun bir parçası. Doğru parçaları sola hareket eder ve sonuncusu iç küreye $(\frac12, 0)$'da değer.
:::

## Yerel bir özellik

(1) ifadesi tümleyenin tamamına uzaklıktan söz eder. Bir sınır noktasının yakınında tümleyenin yalnızca yakın parçası hesaba katılır.

::: corollary cor:plsh-local (Sözde dışbükeylik sınırın bir özelliğidir) {lean="none: not in Mathlib"}
$\Omega \subsetneq \mathbb{C}^n$ açık olsun.

1. $-\log d_\Omega$, $\Omega \cap W$ üzerinde çoklu alt harmonik olacak biçimde bir $W \supseteq \partial\Omega$ açık kümesi varsa $\Omega$ sözde dışbükeydir.
2. Her $p \in \partial\Omega$'nın, $\Omega \cap U$ sözde dışbükey olacak biçimde bir $U$ açık komşuluğu varsa $\Omega$ sözde dışbükeydir.
:::

::: proof
*Madde 1.* $A = \Omega \setminus W = \overline\Omega \setminus W$ kümesi $\mathbb{C}^n$ içinde kapalıdır. $k = 0, 1, 2, \ldots$ için $-\log d_\Omega$ fonksiyonunun, $\lvert z \rvert^2 \le k + 1$ olan bütün $z \in A$'ların kompakt kümesi üzerinde bir maksimumu vardır. Demek ki şunu sağlayan $1 \le M_0 \le M_1 \le \cdots$ sayıları vardır:
$$ -\log d_\Omega(z) < M_k \qquad \text{şunlar için: } z \in A , \ \lvert z \rvert^2 \le k + 1 . $$
Şimdi
$$ \chi(s) = M_0 + \sum_{j=0}^\infty M_{j+2} \max(0, s - j) , \qquad s \in \mathbb{R} , $$ {#eq:plsh-convex-bound}
fonksiyonuna bakalım. Sınırlı bir aralık üzerinde 0 olmayan yalnızca sonlu sayıda terimi vardır. Demek ki sürekli, dışbükey ve artandır. $k \le s \le k + 1$ için $\chi(s) \ge M_k$'dir: $k = 0$ için ilk terim gereğince, $k \ge 1$ için ise $j = k - 1$ olan, en az $M_{k+1}$ olan terim gereğince. Bu yüzden her $z \in A$ için $\chi(\lvert z \rvert^2) > -\log d_\Omega(z)$'dir.

$p_0(z) = \max \bigl( -\log d_\Omega(z), \chi(\lvert z \rvert^2) \bigr)$ olsun. $\Omega \cap W$ üzerinde bir maksimum olarak çoklu alt harmoniktir. $A$'nın her noktasının yakınında $\chi(\lvert z \rvert^2)$'ye eşittir, çünkü iki fonksiyon da süreklidir. Demek ki $p_0 \in \operatorname{PSH}(\Omega)$'dır. $p(z) = \lvert z \rvert^2 + p_0(z)$ olsun. O zaman $p(z) \ge \lvert z \rvert^2 - \log d_\Omega(z)$'dir ve $\{ p \le c \}$ kümeleri, (1)'in (2)'yi gerektirdiğinin ispatındaki gibi, kompakttır.

*Madde 2.* $p \in \partial\Omega$ olsun, $U$ iddiadaki gibi olsun ve $B(p, 2r) \subseteq U$ olan bir $r > 0$ alın. $z \in \Omega \cap B(p, r)$ için $d_\Omega(z) \le \lvert z - p \rvert < r$'dir ve $U$'nun dışındaki her noktanın $z$'ye uzaklığı en az $r$'dir. Demek ki şu geçerlidir:
$$ d_{\Omega \cap U}(z) = d_\Omega(z) \qquad \text{şunlar için: } z \in \Omega \cap B(p, r) . $$ {#eq:plsh-same-distance}
@thm:plsh-pseudoconvex gereğince $-\log d_{\Omega \cap U}$ çoklu alt harmoniktir. Demek ki $-\log d_\Omega$, $\Omega \cap B(p, r)$ üzerinde çoklu alt harmoniktir. $W$, bütün $p \in \partial\Omega$'lar için bu yuvarların birleşimi olsun ve 1. maddeyi kullanın.
:::

Holomorfluk bölgeleri için görünürde böyle bir sonuç yoktur: tanım $\Omega$'nın tamamındaki fonksiyonları kullanır ve holomorf fonksiyonları maksimumlarla yapıştıramayız.

::: proposition prop:plsh-operations (Sözde dışbükey bölgelerle işlemler) {lean="none: not in Mathlib"}
1. *Bileşenler.* $\mathbb{C}^n$'deki bir açık küme, ancak ve ancak bileşenlerinin her biri sözde dışbükeyse sözde dışbükeydir.
2. *Kesişimler.* Boş olmayan bir indis kümesindeki her $\alpha$ için $\Omega_\alpha \subseteq \mathbb{C}^n$ sözde dışbükeyse $\bigcap_\alpha \Omega_\alpha$'nın içi sözde dışbükeydir.
3. *Artan birleşimler.* $\Omega_1 \subseteq \Omega_2 \subseteq \cdots$ sözde dışbükeyse $\bigcup_k \Omega_k$ sözde dışbükeydir.
4. *Ters görüntüler.* $\Omega \subseteq \mathbb{C}^n$ ve $D \subseteq \mathbb{C}^m$ sözde dışbükey ve $F \colon \Omega \to \mathbb{C}^m$ holomorf olsun. O zaman $F^{-1}(D)$ sözde dışbükeydir. Sözde dışbükey bir bölgeye biholomorf olan bir açık küme sözde dışbükeydir.
5. *Alt düzey kümeleri.* $\Omega \subseteq \mathbb{C}^n$ sözde dışbükey, $v \in \operatorname{PSH}(\Omega)$ ve $c \in \mathbb{R}$ olsun. O zaman $\{ z \in \Omega : v(z) < c \}$ sözde dışbükeydir.
:::

::: proof
1-3. maddelerde $\Omega$ iddiadaki küme (açık küme, iç ya da birleşim) olsun. $\Omega \ne \mathbb{C}^n$ olduğunu varsayabilir ve $-\log d_\Omega$'nın çoklu alt harmonik olduğunu gösteririz.

*Madde 1.* $\Omega$'daki bir yuvar bağlantılıdır, dolayısıyla bir bileşenin içindedir. Bu yüzden $\Omega$'nın her $C$ bileşeni üzerinde $d_\Omega = d_C$'dir.

*Madde 2.* $\Omega_\alpha = \mathbb{C}^n$ olan kümeleri atarız. Bir yuvar, ancak ve ancak bütün $\Omega_\alpha$'ların içindeyse $\Omega$'nın içindedir. Demek ki $\Omega$ üzerinde $d_\Omega = \inf_\alpha d_{\Omega_\alpha}$ ve $-\log d_\Omega = \sup_\alpha (-\log d_{\Omega_\alpha})$'dır. Sol taraf süreklidir, dolayısıyla @prop:plsh-calculus önermesinin 2. maddesi uygulanır.

*Madde 3.* $z \in \Omega_m$ ve $0 < \rho < d_\Omega(z)$ olsun. $z$'nin çevresindeki, yarıçapı $\rho$ olan kapalı yuvar kompakttır, dolayısıyla her büyük $k$ için $\Omega_k$'nin içindedir. Bu yüzden $k \ge m$ olan $-\log d_{\Omega_k}$ fonksiyonları $\Omega_m$ üzerinde azalarak $-\log d_\Omega$'ya gider.

*Madde 4.* $p$ ve $q$, $\Omega$'nın ve $D$'nin sürekli çoklu alt harmonik tüketme fonksiyonları olsun. Alt sınırları vardır, bu yüzden $p \ge -M$ ve $q \ge -M$ olsun. $p + q \circ F$ fonksiyonu $F^{-1}(D)$ üzerinde sürekli ve çoklu alt harmoniktir. $c$ için alt düzey kümesi, $p(z) \le c + M$ ve $q(F(z)) \le c + M$ olan bütün $z$'lerin kompakt kümesinin içindedir ve orada kapalıdır. $G \colon \Omega' \to \Omega$ biholomorfsa $p \circ G$, $\Omega'$'nın bir tüketme fonksiyonudur.

*Madde 5.* $v$'nin yerine $v - c$ koyun; böylece $c = 0$ olur. 1\. madde gereğince $\Omega$'nın bağlantılı olduğunu varsayabiliriz. $v = -\infty$ için küme $\Omega$'dır. Öteki durumda $p$, $\Omega$'nın sürekli bir çoklu alt harmonik tüketme fonksiyonu olsun. $\{ p \le j \} \subset \Omega_{\varepsilon_j}$ olacak biçimde $\varepsilon_1 > \varepsilon_2 > \cdots \to 0$ seçin ve $v_{\varepsilon_j}$, @eq:plsh-psh-mollified içindeki yumuşatılmış fonksiyonlar olsun. $p(z) < j$ ve $v_{\varepsilon_j}(z) < 0$ olan bütün $z \in \Omega$'ların $\Omega_j$ kümeleri artarak $\{ v < 0 \}$'a gider, çünkü $v_{\varepsilon_j}(z)$ değerleri azalarak $v(z)$'ye gider. $\Omega_j$ üzerinde
$$ p_j = \frac{1}{j - p} + \frac{1}{-v_{\varepsilon_j}} $$
fonksiyonu @prop:plsh-calculus önermesinin 3. maddesi gereğince çoklu alt harmoniktir. İki terim de pozitiftir. Demek ki $c > 0$ ile $p_j \le c$, $p \le j - \frac1c$ ve $v_{\varepsilon_j} \le -\frac1c$ verir ve $\{ p_j \le c \}$ kompakttır. Şimdi 3. maddeyi kullanın.
:::

$n = 1$ için her $\Omega \ne \mathbb{C}$ açık kümesi sözde dışbükeydir, çünkü $-\log d_\Omega(z)$, $p \notin \Omega$ olan $-\log \lvert z - p \rvert$ harmonik fonksiyonlarının supremumudur.

## Holomorfluk bölgeleri

::: theorem thm:plsh-holomorphy (Holomorfluk bölgeleri sözde dışbükeydir) {lean="none: not in Mathlib"}
$\mathbb{C}^n$'deki her holomorfluk bölgesi sözde dışbükeydir.
:::

::: proof
$\Omega \ne \mathbb{C}^n$ bir holomorfluk bölgesi ve $K \subset \Omega$ kompakt olsun. @thm:dhol-cartan-thullen gereğince $\hat K_\Omega$ örtüsü kompakttır. @eq:plsh-two-hulls gereğince $\hat K_\Omega^{\mathrm{psh}}$'yi içerir. Demek ki @thm:plsh-pseudoconvex teoreminin (3) ifadesi doğrudur.
:::

Demek ki her $\Omega \ne \mathbb{C}^n$ holomorfluk bölgesi için $-\log d_\Omega$ çoklu alt harmoniktir. Karşıtına ilişkin soru *Levi problemidir*: her sözde dışbükey bölge bir holomorfluk bölgesi midir? $\mathbb{R}^n$'de bunun benzeri kolaydır, çünkü dışbükeyliği test eden fonksiyonlar doğrusaldır ve onları yazabiliriz. Burada ise elimizde bir çoklu alt harmonik fonksiyon vardır ve holomorf fonksiyonlara ihtiyacımız vardır. Bölüm 6 onları $\bar\partial u = f$ denklemiyle kurar.

::: check chk:plsh-pseudoconvex
1. @thm:plsh-pseudoconvex neden (1) ifadesinde $\mathbb{C}^n$'yi dışlar?
2. (4) ifadesinde $\varphi_0(\overline\Delta) \subset \Omega$ koşulunu atın. Yeni ifadenin sözde dışbükey bölgeler için yanlış olduğunu gösteren, $\mathbb{C}$'de bir açık küme ve bir tek disk verin.
3. $f_1, \ldots, f_m \in \mathcal{O}(\mathbb{C}^n)$ olsun. $\lvert f_1(z) \rvert^2 + \cdots + \lvert f_m(z) \rvert^2 < 1$ olan bütün $z$'lerin kümesi neden sözde dışbükeydir?
:::
