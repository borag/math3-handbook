---
title: Eğrilik çizgileri ve asimptotik eğriler
source: content/G3-curves-and-surfaces/05-gauss-map/05-gmap-lines.md
source_hash: "1f42ac58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şekil operatörü her noktada asli doğrultularını belirler. Normal eğriliğin işaret değiştirdiği yerlerde ise $k_n = 0$ olan doğrultuları belirler. Bu doğrultuları noktadan noktaya izleyen eğriler yüzey üzerinde ağlar oluşturur. $W_{\mathbf{p}}$'nin determinantı noktaları dört türe ayırır ve Dupin'in koniği her türü teğet düzlemde bir resim olarak gösterir.

## Eğrilik çizgileri

::: definition def:gmap-line-of-curvature (Eğrilik çizgisi)
$S$ üzerinde, her noktadaki teğeti bir asli doğrultu olan regüler bağlantılı eğriye **eğrilik çizgisi** (line of curvature) denir.
:::

::: lean def:gmap-line-of-curvature
:::

Düzlemde ve kürede her doğrultu asli olduğu için her eğri bir eğrilik çizgisidir. Silindirde eğrilik çizgileri, silindirin ana doğruları ve enlem çemberleridir. @exr:gmap-revolution-lines alıştırmasında her dönel yüzeyin meridyenlerinin ve paralellerinin eğrilik çizgisi olduğu gösterilir. Rodrigues, asli doğrultulardan söz etmeyen bir test buldu.

::: theorem thm:gmap-rodrigues (Rodrigues)
$S$ üzerindeki bir $\boldsymbol{\alpha}$ regüler eğrisi, ancak ve ancak bir $\lambda$ fonksiyonu için
$$ (\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \lambda(t)\, \boldsymbol{\alpha}'(t) $$
ise bir eğrilik çizgisidir. O zaman $-\lambda(t)$, $\boldsymbol{\alpha}'(t)$ doğrultusundaki asli eğriliktir.
:::

::: lean thm:gmap-rodrigues
:::

İspat @exr:gmap-rodrigues-proof ile verilir. Bir eğrilik çizgisi boyunca, yüzeyin yakın noktalardaki normal doğruları birinci mertebeden kesişir (@exr:gmap-rodrigues-proof). Göbek noktası olmayan bir noktanın yakınında iki asli doğrultu, birbirine ortogonal iki pürüzsüz doğru alanı oluşturur. Bu yüzden yüzey, @fig:gmap-lines-curvature içindeki elipsoitte olduğu gibi, dik açıyla kesişen iki eğrilik çizgisi ailesi taşır. Göbek noktasında aileler tekil bir örüntüyle buluşur.

::: figure fig:gmap-lines-curvature {fig=g3-gmap-lines-curvature width=0.62}
Yarı eksenleri $1.5$, $1.1$ ve $0.7$ olan elipsoidin eğrilik çizgileri. Bunlar, bir elipsoidal koordinatın sabit olduğu eğrilerdir. İki aile dik açıyla kesişir ve en uzun ile en kısa eksenin düzlemindeki dört göbek noktasının (noktalarla gösterilmiştir) çevresinde döner.
:::

## Asimptotik doğrultular ve eğriler

::: definition def:gmap-asymptotic (Asimptotik doğrultular ve eğriler)
$\mathbf{T} \in T_{\mathbf{p}}S$ birim vektörü, $II_{\mathbf{p}}(\mathbf{T}) = 0$ ise $S$'nin $\mathbf{p}$ noktasındaki bir **asimptotik doğrultu**dur (asymptotic direction). $S$ üzerinde, her noktadaki teğeti bir asimptotik doğrultu olan regüler bağlantılı eğriye **asimptotik eğri** (asymptotic curve) denir.
:::

::: lean def:gmap-asymptotic
:::

::: proposition prop:gmap-asymptotic (Asimptotik doğrultular)
$k_1 \ge k_2$, $\mathbf{p}$ noktasındaki asli eğrilikler ve $\mathbf{e}_1$, $\mathbf{e}_2$ asli doğrultular olsun.

1. $k_1 k_2 > 0$ ise $\mathbf{p}$ noktasında asimptotik doğrultu yoktur. $k_1 k_2 < 0$ ise iki asimptotik doğru vardır; bunlar $\mathbf{e}_1$ ile $\pm\theta_0$ açısı yapar, burada $\tan^2\theta_0 = -k_1/k_2$'dir. Asli doğrultular aralarındaki açıları ikiye böler. $k_1$, $k_2$'den tam olarak biri $0$ ise onun asli doğrultusu tek asimptotik doğrudur. $k_1 = k_2 = 0$ ise bütün doğrultular asimptotiktir.
2. $S$ üzerindeki bir regüler eğri, ancak ve ancak her noktada $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = 0$ ise bir asimptotik eğridir. Eğriliğin $0$ olmadığı yerlerde bu, eğrinin oskülatör düzleminin $S$'nin teğet düzlemi olduğunu söyler. $S$ üzerindeki her doğru parçası bir asimptotik eğridir.
:::

::: proof
Madde 1, @eq:gmap-euler eşitliğinden gelir: $k_1$ ve $k_2$ aynı işaretliyse $k_1\cos^2\theta + k_2\sin^2\theta = 0$ denkleminin çözümü yoktur, aksi hâlde denklem $\tan^2\theta = -k_1/k_2$ demektir. Madde 2 için: eğrinin normal eğriliği @eq:gmap-kn-second gereğince $II(\mathbf{T})$'dir ve yay uzunluğu parametresinde bu değer $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = \kappa\cos\theta$ olur. $\kappa \ne 0$ olan yerlerde bu değer ancak ve ancak asal normal $\mathbf{n}$, $T_{\mathbf{p}}S$ içindeyse, yani $\mathbf{T}$ ile $\mathbf{n}$'nin düzlemi $T_{\mathbf{p}}S$ ise sıfırdır. Bir doğru parçasında $\boldsymbol{\alpha}'' = \mathbf{0}$ olur.
:::

::: lean prop:gmap-asymptotic
:::

Dolayısıyla $z = xy$ eyerinin, hiperbolik paraboloidin ve tek kanatlı hiperboloidin (@prop:rsf-hyperboloid-ruled) ana doğruları asimptotik eğrilerdir. $z = xy$ için $(x, y, xy)$ haritasında $\mathbf{x}_{xx} = \mathbf{x}_{yy} = \mathbf{0}$ olur, yani her noktada $e = g = 0$'dır ve asimptotik eğriler tam da bu iki ana doğru ailesidir. @fig:gmap-asymptotic içindeki resim bunları ve yanında simidin iç yarısının asimptotik eğrilerini gösterir; bunlar düz doğrular değildir.

::: figure fig:gmap-asymptotic {fig=g3-gmap-asymptotic width=1.0}
Solda: $z = xy$ eyeri ve asimptotik eğrileri, yani $x = \text{sabit}$ ve $y = \text{sabit}$ doğruları. Sağda: $A = 2$ ve $R = 0.8$ olan simit ve iç yarısının asimptotik eğrileri. Bunlar $du/dv = \pm\sqrt{R/(-\cos v\,(A + R\cos v))}$ denklemini sağlar. Üst ve alt çember arasında uzanırlar ve bu çemberlere teğet olarak değerler. Dış yarıda asimptotik doğrultu yoktur.
:::

## Dört tür nokta

$W_{\mathbf{p}}$'nin determinantı $k_1 k_2$'dir. Yönlendirme değişince $W_{\mathbf{p}}$ işaret değiştirir, ama $2 \times 2$ bir matrisin determinantı değiştirmez. Bu yüzden $k_1 k_2$'nin işareti yüzeye aittir.

::: definition def:gmap-point-types (Eliptik, hiperbolik, parabolik ve düzlemsel noktalar)
$S$'nin bir $\mathbf{p}$ noktası, $\det W_{\mathbf{p}} > 0$ ise **eliptik nokta** (elliptic point), $\det W_{\mathbf{p}} < 0$ ise **hiperbolik nokta** (hyperbolic point), $\det W_{\mathbf{p}} = 0$ ve $W_{\mathbf{p}} \ne 0$ ise **parabolik nokta** (parabolic point), $W_{\mathbf{p}} = 0$ ise **düzlemsel nokta** (planar point) olarak adlandırılır.
:::

::: lean def:gmap-point-types
:::

Kürenin bütün noktaları eliptiktir, paraboloidin tepe noktası da öyle. $z = xy$ eyerinin orijini hiperboliktir. Silindirin bütün noktaları parabolik, düzlemin bütün noktaları düzlemseldir. @prop:gmap-height gereğince düzlemsel nokta, yüzeyin teğet düzlemiyle ikinci mertebeden çakıştığı noktadır. Düzlemsel bir nokta bir düzlem üzerinde olmak zorunda değildir: @fig:gmap-monkey içindeki $z = x^3 - 3xy^2$ maymun eyerinin orijinde bütün ikinci türevleri $0$'dır. $(r\cos\phi, r\sin\phi)$ noktasındaki Hesse matrisinin determinantı $-36 r^2$'dir, yani diğer bütün noktaları hiperboliktir.

::: figure fig:gmap-monkey {fig=g3-gmap-monkey width=0.9}
Orijinde düzlemsel noktası olan $z = x^3 - 3xy^2 = r^3\cos 3\phi$ maymun eyeri. Solda: yüzey ve orijinden geçen, üzerinde $z = 0$ olan üç doğru. Sağda: $z = \pm 0.1, \pm 0.3, \pm 0.6$ seviye eğrileri ($z > 0$ için düz, $z < 0$ için kesikli), işaretleri sırayla değişen altı sektörde.
:::

Dört tür noktaya ikinci temel formun dört resmi eşlik eder.

## Dupin göstergesi

::: definition def:gmap-dupin (Dupin göstergesi)
$S$'nin $\mathbf{p}$ noktasındaki **Dupin göstergesi** (Dupin indicatrix), $II_{\mathbf{p}}(\mathbf{w}) = \pm 1$ koşulunu sağlayan $\mathbf{w} \in T_{\mathbf{p}}S$ vektörlerinin kümesidir.
:::

::: lean def:gmap-dupin
:::

::: proposition prop:gmap-dupin (Göstergenin biçimi) {lean="none: this library has only the planar point and the distances on the rays, not the shapes of parts 1 to 3"}
$\mathbf{w}$ vektörünü asli doğrultularda $\mathbf{w} = \xi\,\mathbf{e}_1 + \eta\,\mathbf{e}_2$ diye yazın. O zaman gösterge $k_1\xi^2 + k_2\eta^2 = \pm 1$ kümesidir ve:

1. eliptik bir noktada, asli doğrultular boyunca yarı eksenleri $1/\sqrt{\lvert k_1 \rvert}$ ve $1/\sqrt{\lvert k_2 \rvert}$ olan bir elipstir;
2. hiperbolik bir noktada, ortak asimptotları asimptotik doğrultular olan bir eşlenik hiperbol çiftidir;
3. parabolik bir noktada, asimptotik doğrultuya paralel bir paralel doğru çiftidir;
4. düzlemsel bir noktada boştur.

$k_n(\mathbf{T}) \ne 0$ olan bir $\mathbf{T}$ birim vektörü için gösterge, $\mathbf{T}$'nin ışınını $\mathbf{0}$'dan $1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$ uzaklıkta keser. $k_n(\mathbf{T}) = 0$ ise ışın göstergeyi kesmez.
:::

::: proof
@thm:gmap-euler ile $II(\xi\mathbf{e}_1 + \eta\mathbf{e}_2) = k_1\xi^2 + k_2\eta^2$ olur. Eliptik bir noktada $k_1$ ve $k_2$ aynı işaretlidir, bu yüzden iki denklemden birinin çözümü yoktur, diğeri bir elipstir. Hiperbolik bir noktada iki denklem, asimptotları $k_1\xi^2 + k_2\eta^2 = 0$ olan hiperboller verir. Bunlar @prop:gmap-asymptotic içindeki asimptotik doğrultulardır. Parabolik bir noktada, diyelim $k_2 = 0 \ne k_1$, küme $\xi = \pm 1/\sqrt{\lvert k_1 \rvert}$ olur. Düzlemsel bir noktada $II = 0$'dır. Son olarak $II(r\mathbf{T}) = r^2 k_n(\mathbf{T})$ ve bu, $r = 1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$ için $\pm 1$'dir.
:::

Göstergenin doğrudan bir anlamı vardır. @eq:gmap-height gereğince, $T_{\mathbf{p}}S$'ye paralel ve küçük bir $\varepsilon$ yüksekliğindeki düzlem, $S$'yi $\mathbf{p}$ yakınında $\frac12 II_{\mathbf{p}}(\mathbf{w}) = \varepsilon$ kümesine yakın bir eğri boyunca keser. Bu, göstergenin $\sqrt{2\lvert\varepsilon\rvert}$ ile ölçeklenmiş hâlidir: $\varepsilon > 0$ iken $+1$'li kısım, $\varepsilon < 0$ iken $-1$'li kısımdır. Yani gösterge, @fig:gmap-dupin içindeki resimde olduğu gibi, yüzeyin teğet düzlemine paralel ince dilimlerinin biçimidir.

::: figure fig:gmap-dupin {fig=g3-gmap-dupin width=1.0}
Asli koordinatlarda Dupin göstergesi $k_1\xi^2 + k_2\eta^2 = \pm 1$. (a) $k_1 = 2$, $k_2 = 1$ olan eliptik bir nokta. (b) $k_1 = 1$, $k_2 = -2$ olan hiperbolik bir nokta, asimptotik doğrultular kesikli. (c) $k_1 = 1$, $k_2 = 0$ olan parabolik bir nokta. (d) Maymun eyerinin düzlemsel noktası: gösterge boştur ve dilimleri bunun yerine $x^3 - 3xy^2 = \pm 1$ kübik eğrileri betimler.
:::

::: check chk:gmap-lines
1. $k_1 = 3$ ve $k_2 = -1$ olan bir noktadaki asimptotik doğrultuları bulun.
2. $z = x^2 + y^3$ grafiğinin noktalarını sınıflandırın.
:::
