---
title: "Global olgular"
source: content/N15-several-complex-variables/08-analytic-sets/07-aset-global.md
source_hash: "886234c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar bir noktaya baktık. Şimdi $A$, açık bir $\Omega \subseteq \mathbb{C}^n$ kümesinde bir analitik küme olsun. Boş değilse ve $\Omega$'daki, ikisi de $A$'dan farklı iki analitik kümenin birleşimi değilse $A$ *indirgenemezdir*.

::: example ex:aset-ball (Küçük bir yuvarda iki bileşen, büyük bir yuvarda bir bileşen)
$A$, $\mathbb{C}^2$'deki $w^2 = z^2 + z^3$ eğrisi olsun. Noktaları $t \in \mathbb{C}$ ile $z = t^2 - 1$, $w = t(t^2 - 1)$'dir. $t = 1$ ve $t = -1$ parametreleri $0$'ı verir, öteki bütün noktaların bir $t = w/z$ parametresi vardır. $B_R$, $|z|^2 + |w|^2 < R^2$ yuvarı olsun. $t$ parametreli nokta ancak ve ancak şu geçerliyse $B_R$'dedir:
$$ \varphi(t) = |t^2 - 1|^2 (1 + |t|^2) < R^2 . $$ {#eq:aset-ball}

*$R \le 1$ için $A \cap B_R$ kümesi indirgenebilirdir.* $t = is$ sanal ekseni üzerinde $\varphi = (1 + s^2)^3 \ge 1$'dir. Demek ki eksen, $\varphi < R^2$ kümesini, biri $1$'in, öteki $-1$'in çevresinde olan iki açık parçaya ayırır (@fig:aset-components). Her parça $A \cap B_R$'nin bir parçasını verir. İki parça yalnızca $0$'da buluşur ve $0$ yakınında @ex:wprp-split içindeki iki daldır.

*$R > 1$ için indirgenemezdir.* $-1$'den $1$'e giden doğru parçası üzerinde $\varphi(t) = (1 - t^2)(1 - t^4) \le 1$'dir. Demek ki $1$ ve $-1$, $\{\varphi < R^2\}$'nin aynı bağlantılı bileşenindedir. Başka bileşen yoktur: $t \to \infty$ için $\varphi \to \infty$ olduğundan $\varphi$'nin her bileşende bir minimumu vardır. Bu noktada $\partial \log \varphi/\partial t = 0$ ya da $\varphi = 0$'dır. $\varphi \ne 0$ için birinci denklem şudur:
$$ \frac{2t}{t^2 - 1} + \frac{\bar t}{1 + |t|^2} = 0 , \qquad \text{yani} \qquad t \, (2 + 3|t|^2) = \bar t . $$
Mutlak değerler $t = 0$ verir. Ama $0$, $1$ ve $-1$'in bileşenindedir. $0$ noktası olmadan $A \cap B_R$ kümesi, bağlantılı $\{\varphi < R^2\} \setminus \{1, -1\}$ kümesinin görüntüsüdür. Demek ki bağlantılı bir altmanifolddur ve sonraki teorem $A \cap B_R$'nin indirgenemez olduğunu gösterir.
:::

::: figure fig:aset-components {fig=n15-aset-components width=1.0 panels=2}
Solda: @ex:aset-ball içindeki eğrinin gerçek noktaları ve $R = 0.8$ (düz çizgi) ile $R = 1.2$ (kesikli çizgi) olan küreler. Sağda: aynı iki yarıçap için $t$-düzlemindeki $\varphi < R^2$ kümeleri. Küçük olanın iki parçası, büyük olanın bir parçası vardır.
:::

Örnek kuralı gösterir: bileşenler, $\operatorname{Reg} A$'nın bağlantılı parçalarının kapanışlarıdır.

::: theorem thm:aset-global-components (İndirgenemez bileşenler) {lean="none: rests on thm:aset-parametrization"}
$A$, $\Omega$'da bir analitik küme olsun. $l \in \Lambda$ için $M_l$, $\operatorname{Reg} A$'nın bağlantılı bileşenleri ve $A_l$, $M_l$'nin $\Omega$'daki kapanışı olsun.

1. Her $A_l$, $\Omega$'da, saf boyutu $\dim M_l$ olan indirgenemez bir analitik kümedir. $\Omega$'nın her kompakt alt kümesi yalnızca sonlu sayıda $A_l$ ile kesişir ve $A = \bigcup_l A_l$'dir.
2. Hiçbir $A_l$ ötekilerin birleşiminin içinde değildir. $\Omega$'daki her indirgenemez $B \subseteq A$ analitik kümesi bir $A_l$'nin içindedir.
:::

$A_l$'ler $A$'nın *indirgenemez bileşenleridir*. İndirgenemez analitik kümelerin başka hiçbir $\mathcal{F}$ ailesinin birleşimi, ailedeki hiçbir küme bir başkasını içermiyorsa ve kompakt kümeler bunların yalnızca sonlu sayıdasıyla kesişiyorsa, $A$ değildir. 2. madde gereğince $\mathcal{F}$'nin her kümesi bir $A_l$'dedir. 2. maddenin ispatının sonu, her $A_l$'nin $\mathcal{F}$'nin bir kümesinde olduğunu da gösterir. Demek ki iki aile aynıdır.

::: proof
*Bir noktanın yakınındaki kümeler.* $x \in A$ olsun ve $A^1, \dots, A^s$, $A_x$ filizinin bileşenleri, $U_0$, $P_i$ ve $S_i$ ise @thm:aset-dimension teoreminin ispatındaki gibi olsun. $S_i$ kümesi $\operatorname{Reg} A$'nın bağlantılı bir alt kümesidir, dolayısıyla tam olarak bir $l(i)$ indisi için $M_{l(i)}$'dedir. $V = P_1 \cap \dots \cap P_s$ olsun. Şunu gösteririz:
$$ A_l \cap V = \bigcup_{i : \, l(i) = l} A^i \cap V \text{, bütün şunlar için: } l \in \Lambda . $$ {#eq:aset-local-global}
$S_i$ kümesi $A^i \cap P_i$'de yoğundur ve $M_{l(i)}$'dedir. Bu, $\supseteq$ kapsamasını verir. Tersine, $y \in M_l \cap V$ olsun. $y \in A^i$ olan bir $i$ seçin. $y$ yakınında $A$ kümesi bağlantılı bir $N \subseteq M_l$ altmanifoldudur. $y$ böyle noktaların bir limiti olduğundan $N$, $S_i$'nin noktalarını içerir. Demek ki $M_l$, $M_{l(i)}$ ile kesişir ve $l = l(i)$'dir. O hâlde $M_l \cap V$, @eq:aset-local-global eşitliğinin sağ tarafındadır. Bu taraf $V$ içinde kapalıdır, dolayısıyla $A_l \cap V$ de onun içindedir.

*Madde 1.* @eq:aset-local-global gereğince $A_l$, $x$ yakınında analitiktir, $A_l$ kümelerinden en çok $s$ tanesi $V$ ile kesişir ve @cor:aset-dimension gereğince saf boyut $\dim M_l$'dir. Bir $x \in \Omega \setminus A$ noktasının, $A$'nın noktası bulunmayan bir komşuluğu vardır. Kompakt bir küme böyle sonlu sayıda komşulukla örtülür. $\operatorname{Reg} A$, $A$'da yoğun olduğundan birleşim $A$'dır. Şimdi $B$ ve $C$ analitik kümeleriyle $A_l = B \cup C$ olsun. O zaman $M_l$, kapalı $M_l \cap B$ ve $M_l \cap C$ alt kümelerinin birleşimidir, dolayısıyla bunlardan biri, diyelim ki $M_l \cap B$, $M_l$'nin boş olmayan açık bir alt kümesini içerir. @lem:aset-identity gereğince $M_l \subseteq B$'dir, dolayısıyla $A_l = B$'dir.

*Madde 2.* Kompakt kümeler yalnızca sonlu sayıda $A_l$ ile kesiştiğinden, $A_l$'lerden herhangilerinin birleşimi kapalıdır. $M_l$ kümeleri $A$ içinde açık ve ayrıktır. Demek ki $l' \ne l$ için $M_l$, $A_{l'}$ ile kesişmez ve $A_l$ ötekilerin birleşiminin içinde değildir. $B \subseteq A$ indirgenemez olsun. 1. maddeyi $B$'ye uygularız. $\operatorname{Reg} B$'nin birden çok bileşeni olsaydı $B$, bir bileşenin kapanışı ile bütün ötekilerin kapanışlarının birleşiminin birleşimi olurdu. İkisi de analitiktir ve $B$'den farklıdır. Demek ki $\operatorname{Reg} B$ bağlantılıdır. Noktalarından birinin yakınında sonlu sayıda kapalı $A_l$ kümesiyle örtülür, dolayısıyla bunlardan en az biri $\operatorname{Reg} B$'nin boş olmayan açık bir alt kümesini içerir. @lem:aset-identity gereğince $\operatorname{Reg} B$'yi, ayrıca onun $B$ kapanışını içerir.
:::

## Kompakt analitik kümeler

::: proposition prop:aset-maximum (Analitik kümeler üzerinde maksimum ilkesi) {lean="none: rests on thm:aset-parametrization"}
$A$ bir analitik küme ve $x \in A$ olsun. $f$, $x$'in $\mathbb{C}^n$'deki bir komşuluğunda holomorf olsun ve $x$ yakınındaki bütün $y \in A$ için $|f(y)| \le |f(x)|$ olsun. O zaman $f$, $x$ yakınında $A$ üzerinde sabittir.
:::

::: proof
Bunu filizin her $A^i$ bileşeni için göstermek yeter. $A^i = \{x\}$ ise gösterilecek bir şey yoktur. Öteki bütün durumlarda onun için, $x = 0$ ve küçük bir $P$ ile @thm:aset-parametrization teoremini kullanırız. $z' \in P'_\delta$ için $g(z')$, $f$'nin, $A^i$'nin $z'$ üzerindeki noktalarında aldığı $k$ değerin ortalaması olsun. Teoremin ispatındaki gibi, $g$, @thm:hart-riemann gereğince $P'$ üzerinde holomorf bir fonksiyona genişler. $z' \to 0$ için $z'$ üzerindeki bütün noktalar $0$'a gider, dolayısıyla $g(0) = f(0)$'dır. Ayrıca $|g| \le |f(0)|$'dır. @thm:hsev-maximum gereğince $g$, $f(0)$ sabitidir. Demek ki her $z' \in P'_\delta$ üzerinde, mutlak değeri en çok $|f(0)|$ olan $k$ sayının ortalaması $f(0)$'dır. O zaman bunların hepsi $f(0)$'dır. O hâlde $A^i \cap P$'de yoğun olan $A^i_\delta$ üzerinde $f = f(0)$'dır.
:::

::: proposition prop:aset-compact (Kompakt analitik kümeler sonludur) {lean="none: rests on prop:aset-maximum"}
$A$, açık bir $\Omega \subseteq \mathbb{C}^n$ kümesinde bir analitik küme olsun. $A$ kompaktsa $A$ sonludur.
:::

::: proof
$A_l$ indirgenemez bir bileşen olsun. Kompakttır, dolayısıyla $|z_j|$'nin $A_l$ üzerinde bir $x$ noktasında bir maksimumu vardır. @prop:aset-maximum gereğince $z_j$ fonksiyonu $x$ yakınında $A_l$ üzerinde bir $c$ sabitidir. $\{z_j = c\}$ kümesi analitiktir ve $M_l$'nin açık bir parçasını içerir. @lem:aset-identity gereğince $M_l$'yi, dolayısıyla $A_l$'yi içerir. Bu, $j = 1, \dots, n$ için geçerlidir. Demek ki $A_l$ bir noktadır. Kompakt $A$ kümesi yalnızca sonlu sayıda bileşenle kesişir ve onların birleşimidir.
:::

Bu, $x_1^2 + \dots + x_n^2 = 1$ küresinin kompakt olduğu gerçek geometriden bir farktır. $n \ge 2$ için bu denklemi sağlayan karmaşık küme sınırlı değildir.

## Analitik kümelerin üzerine genişletme

@thm:hart-riemann bir fonksiyonun sıfırları üzerinedir. Şimdi onu bütün analitik kümeler için söyleyebiliriz. Kümenin boyutu en çok $n - 2$ ise hiçbir üst sınır gerekmez.

::: theorem thm:aset-riemann (İki genişletme teoremi) {lean="none: rests on thm:hart-riemann"}
$A$, $\Omega \subseteq \mathbb{C}^n$'de bir analitik küme ve $f \in \mathcal{O}(\Omega \setminus A)$ olsun.

1. $\dim A \le n - 1$ olsun ve $A$'nın her noktasının, $f$'nin $U \setminus A$ üzerinde sınırlı olduğu bir $U$ komşuluğu olsun. O zaman $f$'nin $\mathcal{O}(\Omega)$'da tam olarak bir genişlemesi vardır.
2. $\dim A \le n - 2$ ise $f$'nin, hiçbir üst sınır olmadan, $\mathcal{O}(\Omega)$'da tam olarak bir genişlemesi vardır.
:::

::: proof
$\Omega \setminus A$ kümesi @cor:aset-dimension gereğince $\Omega$'da yoğundur. Demek ki en çok bir sürekli genişleme vardır ve $A$'nın noktalarının yakınındaki genişlemeler birbirine uyar. $f$'yi bir $x \in A$ noktasının bir komşuluğuna genişletmek yeter ve $x = 0$ alırız.

1. $g \ne 0$ olan bir $g \in \mathcal{I}(A_0)$ vardır. Küçük bir polidisk üzerinde $A$, $\{g = 0\}$'dadır ve @thm:hart-riemann genişlemeyi verir.

2. $d = \dim_0 A \le n - 2$ olsun. @thm:wprp-noether gereğince, doğrusal bir koordinat değişiminden sonra $\mathcal{I}(A_0)$, katsayıları yalnızca $z_1, \dots, z_d$'ye bağlı olan, $z_{n - 1}$'e göre bir $W_{n - 1}$ ve $z_n$'ye göre bir $W_n$ Weierstrass polinomu içerir. Bir $\rho > 0$, sonra $z_1, \dots, z_d$ değişkenlerinde küçük bir $Q'$ polidiski seçin; öyle ki $(z_1, \dots, z_d) \in Q'$ için iki polinomun bütün sıfırlarının mutlak değeri $\frac{\rho}{2}$'den küçük olsun. $Q$, $(z_1, \dots, z_d) \in Q'$ ve $j > d$ için $|z_j| < \rho$ olan bütün $z$'lerin polidiski olsun. $\rho$ ve $Q'$ küçükken $f$, $Q \setminus A$ üzerinde tanımlıdır ve $W_{n - 1}$ ile $W_n$, $A \cap Q$ üzerinde sıfırdır. $\frac{\rho}{2} < r < \rho$ olan bir $r$'yi sabitleyin. $|z_n| < r$ olan $z \in Q$ için şunu koyun:
$$ \tilde f(z) = \frac{1}{2\pi i} \int_{|\zeta| = r} \frac{f(z_1, \dots, z_{n - 1}, \zeta)}{\zeta - z_n} \, d\zeta . $$ {#eq:aset-extension}
$|z_n| = r$ olan noktalar $A$'da değildir. Demek ki integrali alınan fonksiyon $z$'ye göre holomorftur ve $z$ ile $\zeta$'ya göre birlikte süreklidir. O hâlde $\tilde f$ süreklidir ve @prop:cif-integral-holomorphic gereğince her değişkene göre holomorftur. @thm:hsev-equivalent gereğince holomorftur. $|z_{n - 1}| > \frac{\rho}{2}$ ise $|\zeta| < \rho$ olan hiçbir $(z_1, \dots, z_{n - 1}, \zeta)$ noktası $A$'da değildir. Bu $z$'ler için Cauchy formülü $\tilde f(z) = f(z)$ verir. $Q_r = \{z \in Q : |z_n| < r\}$ olsun. @cor:hart-connected gereğince $Q_r \setminus \{W_n = 0\}$ kümesi bağlantılıdır. $Q_r \setminus A$'da yoğundur, dolayısıyla $Q_r \setminus A$ da bağlantılıdır. @thm:hsev-identity gereğince $Q_r \setminus A$ üzerinde $\tilde f = f$'dir.
:::

$n = 2$ ve $A = \{0\}$ için 2. madde Hartogs teoreminin özel bir durumudur: holomorf bir fonksiyonun $\mathbb{C}^2$'de yalıtılmış tekil noktası yoktur. Boyut üzerindeki üst sınır keskindir. $\mathbb{C}^2$ üzerindeki $1/z$ fonksiyonunun $z = 0$ doğrusunun üzerine genişlemesi yoktur.

Bölüm 10 bu olguları karmaşık manifoldlar üzerinde gerektirir. Bir karmaşık manifold, $\mathbb{C}^n$'nin açık kümelerine haritaları ve biholomorf harita değişimleri olan bir Hausdorff uzayıdır. Kesin tanımı Bölüm 10 verir. Bir karmaşık manifoldun bir alt kümesi, her haritadaki parçası analitikse *analitiktir*. Düzenli noktalar ve boyut bir noktanın yakınında tanımlanır ve biholomorf dönüşümler altında değişmez. Demek ki @thm:aset-global-components ve @thm:aset-riemann, aynı ispatlarla, $n$ boyutlu karmaşık manifoldlar üzerinde de geçerlidir. Ama @prop:aset-compact geçerli değildir. $\mathbb{P}^1$ uzayı kompakt ve sonsuzdur ve kendi içinde bir analitik kümedir.

::: check chk:aset-global
1. $\{z^3 = zw^2\}$'nin $\mathbb{C}^2$'deki ve $\{(z, w) : z \ne 0\}$'daki indirgenemez bileşenlerini bulun.
2. $K$, $\mathbb{C}$'deki $|z| = 1$ çemberi olsun. $K$'nin bir analitik küme olmadığını iki yoldan gösterin.
:::
