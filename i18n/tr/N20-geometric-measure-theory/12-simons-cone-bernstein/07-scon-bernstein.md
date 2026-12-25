---
title: Bütün uzayda tanımlı minimal grafikler
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/07-scon-bernstein.md
source_hash: "02866cd2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^m$ üzerindeki bir afin fonksiyon, minimal yüzey denklemini (@def:eql-minimal-surface) sağlar:

$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + \lvert \nabla u \rvert^2}} = 0 . $$ {#eq:scon-mse}

$\mathbb{R}^m$'nin *tamamında* başka çözümler var mıdır? Bir $u \in C^2(\mathbb{R}^m)$ çözümünün grafiğine **bütün uzayda tanımlı minimal grafik** (entire minimal graph) denir. Harmonik fonksiyonlar için cevap farklıdır: $x_1 x_2$, $\mathbb{R}^2$ üzerinde harmoniktir ve afin değildir. 1915'te Bernstein, $m = 2$ için @eq:scon-mse denkleminin bütün düzlemdeki her çözümünün afin olduğunu ispatladı [@bernstein1915]. Bunun hangi $m$ için doğru olduğu sorusuna **Bernstein problemi** (Bernstein problem) denir. Cevap, son kısımlardaki $8$ sayısını kullanır.

## Çok uzaktan

$u$, $\mathbb{R}^m$ üzerinde bir çözüm olsun, $n = m + 1$ olsun ve

$$ E = \{ (x', x_n) \in \mathbb{R}^m \times \mathbb{R} : x_n < u(x') \} $$

grafiğinin altındaki bölge olsun. @thm:mnsr-graph-minimizes gereğince, $G = \mathbb{R}^m$ alınırsa, $E$ kümesi $\mathbb{R}^n$'de çevreyi en küçükleyen bir kümedir. Ona gittikçe daha uzaktan bakarız: $\frac1r E$, $\frac1r u(r x')$ fonksiyonunun grafiğinin altındaki bölgedir, bkz. @fig:scon-blowdown. Uygun bir $r_j \to \infty$ dizisi için bir limit vardır ve bu limit bir $C$ konisidir (@thm:mnsr-cones). Koni bir grafikten daha dik olabilir, ama bir özelliği korur. $e = e_n$ düşey yön olsun. $E$'yi aşağı kaydırırsak $E$'nin içinde kalır, dolayısıyla $t > 0$ için $C - te \subset C$ olur.

::: figure fig:scon-blowdown {fig=n20-scon-blowdown width=0.95}
Gittikçe daha uzaktan görülen iki grafik: $r = 1, 3, 10$ için $\frac1r u(r x)$. (a) $u = \frac{x}{2} + \sin x$ bir doğruya yaklaşır. (b) $u = \sqrt{1 + x^2}$ köşesi olan bir koniye yaklaşır. Fonksiyonlar yalnızca ölçeklemeyi gösterir ve @eq:scon-mse denklemini sağlamaz.
:::

::: lemma lem:scon-degiorgi-step (Aşağı kaydırılabilen koniler) {lean="none: Mathlib has no sets of finite perimeter"}
$n \ge 3$ olsun ve $C$, $\mathbb{R}^n$'de çevreyi en küçükleyen, tepe noktası $0$ olan bir koni olan ve sınırında $0$ bulunan bir küme olsun. $\operatorname{sing} C \subset \{0\}$ olduğunu ve öyle bir $e$ birim vektörü bulunduğunu varsayalım ki bütün $t > 0$ için $C - te$, sıfır ölçülü bir küme farkıyla $C$'nin içinde olsun. O zaman $C$, sıfır ölçülü bir küme farkıyla, bir yarı uzaydır.
:::

::: proof
$M$, $C$'nin $0$ çıkarılmış sınırı olsun ve $\nu$ dış normali olsun. $M$ bir minimal hiperyüzeydir; @prop:scon-no-cone ispatındaki gibi, $S^{n-1}$'in boş olmayan kompakt bir $\Sigma$ hiperyüzeyi üzerindeki konidir. $w = \nu \cdot e$ olsun. Bir noktada $w(x) < 0$ olsaydı, $-e$ vektörü $x$'te $C$'nin dışını gösterirdi ve küçük $t$ için $C$'nin $x$ yakınındaki noktaları $-te$ ile öteleme altında $C$'den çıkardı. Dolayısıyla $w \ge 0$ olur.

*$w$ fonksiyonu yerel olarak sabittir.* @eq:scon-translation gereğince $\Delta w + \lvert A \rvert^2 w = 0$ olur. $w$ fonksiyonu her ışın üzerinde sabittir, dolayısıyla $\nabla w$ radyal yöne ortogonaldir. $\psi \in C_c^1((0, \infty))$ ve $\psi \ge 0$ olsun. $\psi(r)$ ile çarpar ve kısmi integrasyon yaparız. $\psi(r)$'nin gradyanı radyaldir, dolayısıyla şunu buluruz:

$$ \int_M \psi(r) \, \lvert A \rvert^2 w = - \int_M \psi(r) \, \Delta w = \int_M \nabla \psi(r) \cdot \nabla w = 0 . $$

Her iki çarpan da negatif değildir ve $\psi$ keyfîdir, dolayısıyla $\lvert A \rvert^2 w = 0$ ve $\Delta w = 0$ olur. Aynı şekilde $\int_M \psi(r) \lvert \nabla w \rvert^2 = - \int_M \psi(r) \, w \, \Delta w - \int_M w \, \nabla \psi(r) \cdot \nabla w = 0$ olur. Dolayısıyla $w$, $M$'nin her bileşeni üzerinde sabittir.

*Durum 1: bir $M'$ bileşeni üzerinde $w > 0$.* O zaman $M'$ üzerinde $A = 0$ olur. @thm:scon-stable-cones ispatındaki gibi, bir $P = \{ x \cdot a = 0 \}$ hiperdüzlemi ile $M' = P \setminus \{0\}$ olur. Başka bir $M''$ bileşeninin bulunduğunu varsayalım. Bu bileşen $P$ ile kesişmez, dolayısıyla $x \cdot a$ onun üzerinde sabit işaretlidir ve hiçbir zaman $0$ olmaz. Bir minimal hiperyüzey üzerinde $\Delta (x \cdot a) = \operatorname{div}_M (a - (a \cdot \nu) \nu) = - (a \cdot \nu) H = 0$ olur. $x \cdot a$'nın radyal türevi $\frac{x \cdot a}{r}$'dir. $\psi(r)$ ile çarpar ve $\Sigma$'nın bir $\Sigma''$ bileşeni üzerindeki koni olan $M''$ üzerinde kısmi integrasyon yaparız:

$$ 0 = \int_{M''} \psi'(r) \, \frac{x \cdot a}{r} = \int_0^\infty \psi'(r) \, r^{n-2} \, dr \cdot \int_{\Sigma''} \sigma \cdot a \, d\sigma . $$

Birinci çarpan $-(n-2) \int \psi(r) \, r^{n-3} \, dr$'dir ve $\psi \ne 0$ için $0$ değildir. İkincisi, işaret sabit olduğu için $0$ değildir. Bu bir çelişkidir. Dolayısıyla $M = P \setminus \{0\}$ olur ve $C$ bir yarı uzaydır.

*Durum 2: $M$ üzerinde $w = 0$.* O zaman $e$, her noktada $M$'nin bir teğet vektörüdür. Dolayısıyla bir $x \in M$ noktasından geçen $t \mapsto x + te$ doğrusu, $0$ ile karşılaşmadığı sürece $M$'de kalır, çünkü $M$, $\mathbb{R}^n \setminus \{0\}$ içinde kapalıdır. $\dim M = n - 1 \ge 2$ olduğundan, $\mathbb{R} e$ doğrusu üzerinde bulunmayan $x \in M$ noktaları vardır. Böyle bir $x$ ve $t > 0$ için $\frac1t x + e = \frac1t (x + te)$ noktası $M$'dedir. $t \to \infty$ için bu nokta $e$'ye yakınsar, dolayısıyla $e \in M$ olur ve $e$ bir regüler noktadır. $x$ vektörü, bu nokta ile $e$'nin farkının $t$ katıdır. Dolayısıyla $x$, $M$'nin $e$'deki $T$ teğet uzayına aittir. $M$'nin $\mathbb{R} e$ doğrusu üzerindeki noktaları da $T$'dedir, çünkü $e \in T$ olur. Dolayısıyla $M \subset T \setminus \{0\}$ olur. $M$ kümesi $T$ içinde açık, $\mathbb{R}^n \setminus \{0\}$ içinde kapalıdır; buradan $M = T \setminus \{0\}$ çıkar ve $C$ bir yarı uzaydır.
:::

::: theorem thm:scon-bernstein (Yedinci boyuta kadar Bernstein teoremi) {lean="none: Mathlib has no sets of finite perimeter"}
$1 \le m \le 7$ olsun ve $u \in C^2(\mathbb{R}^m)$, @eq:scon-mse denklemini $\mathbb{R}^m$ üzerinde sağlasın. O zaman $u$ afindir.
:::

::: proof
$m = 1$ için denklem, $u' / \sqrt{1 + u'^2}$ ifadesinin sabit olduğunu söyler. Dolayısıyla $u'$ sabittir.

$2 \le m \le 7$ ve $n = m + 1$ olsun; böylece $3 \le n \le 8$ olur. Bir sabit çıkarıp $u(0) = 0$ alabiliriz. $E$ grafiğin altındaki bölge olsun ve $C$, bir $r_j \to \infty$ dizisi için $\frac{1}{r_j} E$ kümelerinin $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ içindeki bir limiti olsun. @thm:mnsr-cones gereğince böyle bir limit vardır, $C$ çevreyi en küçükleyen bir küme ve tepe noktası $0$ olan bir konidir ve $0$ onun sınırındadır. $E - te \subset E$ kapsaması bütün $t > 0$ için geçerlidir, dolayısıyla $\frac{1}{r_j} E$ için ve, sıfır ölçülü bir küme farkıyla, $C$ için de geçerlidir.

@thm:scon-regularity gereğince $\operatorname{sing} C$, $n \le 7$ için boştur. $n = 8$ için yığılma noktası yoktur ve bir konidir, dolayısıyla $\{0\}$ içindedir. Şimdi @lem:scon-degiorgi-step, $C$'nin bir yarı uzay olduğunu söyler. @cor:mnsr-regular-cone gereğince $E$ de bir yarı uzaydır. $E$, sonlu değerli bir fonksiyonun grafiğinin altındaki bölgedir, dolayısıyla sınırı olan hiperdüzlem düşey değildir. Buradan $u$'nun afin olduğu çıkar.
:::

İspat hiç boyut kaybetmez: $\mathbb{R}^7$ üzerindeki bir grafik $\mathbb{R}^8$'de yaşar ve orada tekil bir koni vardır, ama bir tane tekil noktası olan hiçbir koni aşağı kaydırılamaz. Lemma, De Giorgi'nin bir adımının bir biçimidir. De Giorgi 1965'te, $\mathbb{R}^m$ üzerinde afin olmayan bir çözümün $\mathbb{R}^m$'de, yani grafiğin uzayından bir eksik boyutta, tekil bir en küçükleyen koni verdiğini gösterdi [@degiorgi1965]. Lemmaya yalnızca yalıtılmış bir tekil noktası olan koniler için ihtiyacımız var.

Moser, bir varsayım daha ekleyerek bütün boyutlar için bir ispat buldu.

::: theorem thm:scon-moser (Moser) {lean="none: needs the Harnack inequality for bounded measurable coefficients"}
$m \ge 1$ olsun ve $u \in C^2(\mathbb{R}^m)$, @eq:scon-mse denklemini $\mathbb{R}^m$ üzerinde sağlasın. $\lvert \nabla u \rvert$ sınırlıysa $u$ afindir.
:::

::: proof
$m = 1$ durumu tamamlandı. $m \ge 2$ ve $\lvert \nabla u \rvert \le K$ olsun. $g(p) = p / \sqrt{1 + \lvert p \rvert^2}$ olsun, burada $p \in \mathbb{R}^m$. Türevi şu simetrik matristir:

$$ Dg(p) = \frac{1}{\sqrt{1 + \lvert p \rvert^2}} \Bigl( I - \frac{p \, p^{\mathsf T}}{1 + \lvert p \rvert^2} \Bigr) , $$

Özdeğerleri $(1 + \lvert p \rvert^2)^{-3/2}$ ($p$ yönünde) ve $(1 + \lvert p \rvert^2)^{-1/2}$ ($p$'ye ortogonal yönlerde) olur. $\lvert p \rvert \le K$ için bunlar $(1 + K^2)^{-3/2}$ ile $1$ arasındadır.

$h \in \mathbb{R}^m$'yi sabit tutalım ve $v(x) = u(x + h) - u(x)$ olsun. Hem $u$ hem de $u(\cdot + h)$, $\operatorname{div} g(\nabla u) = 0$ denklemini sağlar. Denklemlerin farkı şudur:

$$ \operatorname{div} (B \nabla v) = 0, \qquad B(x) = \int_0^1 Dg \bigl( \nabla u(x) + \tau \nabla v(x) \bigr) \, d\tau . $$

$\nabla u(x) + \tau \nabla v(x)$ vektörleri $\nabla u(x)$'ten $\nabla u(x + h)$'ye giden doğru parçası üzerindedir, dolayısıyla uzunlukları en çok $K$'dir. Buradan $B$, bütün özdeğerleri $(1 + K^2)^{-3/2}$ ile $1$ arasında olan sürekli bir simetrik matristir ve @eq:ewk-elliptic koşulunu sağlar. $v$ fonksiyonu $C^2$ sınıfındandır ve $\lvert v \rvert \le K \lvert h \rvert$ olur. Bu tür denklemler için Liouville teoremi (@cor:edg-liouville) gereğince $v$ sabittir. Dolayısıyla bütün $x$ ve $h$ için $\nabla u(x + h) = \nabla u(x)$ olur ve $\nabla u$ sabittir.
:::

Bu, Moser'in kendi Harnack eşitsizliği için verdiği uygulamalardan biriydi [@moser1961]. İspatın elindeki tek şey katsayılar üzerindeki sınırdır, çünkü katsayıların sonsuzdaki sürekliliği hakkında hiçbir şey bilinmez.

## Cevap

::: remark rem:scon-nonaffine (Sekiz ve daha yüksek boyutlar)
$m = 8$ için teorem yanlıştır. Bombieri, De Giorgi ve Giusti, @eq:scon-mse denkleminin $\mathbb{R}^8$ üzerinde afin olmayan bir çözümünü inşa etti [@bombieri1969]. Bunu ispatlamıyoruz. İnşaları $S^3 \times S^3$ üzerindeki koniden başlar. $m > 8$ için aynı fonksiyon, öbür değişkenlere göre sabit alınarak, $\mathbb{R}^m$ üzerinde bir çözümdür. Dolayısıyla $\mathbb{R}^m$ üzerinde bütün uzayda tanımlı her minimal grafik ancak ve ancak $m \le 7$ ise bir hiperdüzlemdir. @thm:scon-moser gereğince $\mathbb{R}^8$ üzerindeki çözümün gradyanı sınırlı değildir.
:::

::: check chk:scon-bernstein
1. Bir grafiğin altındaki bölgenin gittikçe daha uzaktan bakılarak elde edilen limiti, neden kendisinin aşağı doğru ötelemelerini içerir?
2. $C$, $\mathbb{R}^3$'teki $\{ x_1 < 0 \}$ yarı uzayı ve $e = e_3$ olsun. Bu, @lem:scon-degiorgi-step ispatındaki hangi durumdur?
3. @thm:scon-moser ispatının hangi adımı, $\nabla u$ için bir sınır olmadan geçersiz kalır?
:::
