---
title: Büyük kardinallerden belirlenmişlik
source: content/F9-forcing/11-descriptive-determinacy/09-dsdt-large-cardinals.md
source_hash: "c8f1ca2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açık oyunlar ZF'de belirlenmiştir. Analitik oyunlar için, ZFC tutarlıysa, ZFC yeterli değildir. Burada ölçülebilir bir kardinal yardımcı olur. Bu kısım, Bölüm 10'dan yalnızca Kısım 10.1-10.3'ü kullanır. ZFC içinde çalışır.

## Yardımcı oyun

$A \subseteq \mathcal{N}$ analitik olsun. @lem:dsdt-tree-form ve @lem:dsdt-kb gereğince öyle bir $T$ ağacı vardır ki şu geçerlidir:

$$ x \notin A \iff T_x \text{ iyi temellidir} \iff {<_{\mathrm{KB}}} \text{ şu kümenin bir iyi sıralamasıdır: } T_x . $$ {#eq:dsdt-ad-tree}

$G(A)$ oyununda oyuncu II son önermeyi ister. Bu kapalı bir koşul değildir: hiçbir sonlu anda onun hâlâ geçerli olduğunu göremeyiz. Bu yüzden II'den daha fazlasını isteriz. İyi sıralamayı *ispatlayan* ordinalleri de yazmalıdır.

$\kappa$ ölçülebilir bir kardinal olsun. $t_0, t_1, \dots$, $\omega^{<\omega}$ kümesinin tekrarsız ve $\operatorname{len}(t_i) \le i$ olan bir listesi olsun. *Yardımcı oyun* $G^*$ içindeki hamleler şunlardır:

$$ \begin{array}{lccccc} \text{I:} & x_0 & & x_2 & & \cdots \\ \text{II:} & & (x_1, \xi_0) & & (x_3, \xi_1) & \cdots \end{array} $$ {#eq:dsdt-auxiliary}

Burada $x_i \in \omega$ ve $\xi_i < \kappa$ olur. $\xi_i$ ordinali $t_i$ düğümüne aittir. II, $\xi_i$'yi oynadığında $x$'in en az $i$ terimi bilinir, bu yüzden her iki oyuncu da $t_i \in T_x$ olup olmadığını bilir. II için kurallar şunlardır:

- $t_i \notin T_x$ ise $\xi_i = 0$ olur;
- $t_i, t_j \in T_x$ ise, $\xi_i < \xi_j$ ancak ve ancak $t_i <_{\mathrm{KB}} t_j$ ise geçerlidir.

II bir kuralı bozarsa oyuncu I kazanır. II hiçbir zaman bir kuralı bozmazsa II kazanır.

Bozulan bir kural sonlu sayıda hamleden sonra görülür. Bu yüzden $G^*$, I için açık bir oyundur. Hamleler, sayılardan ve $\omega \times \kappa$ içindeki ikililerden oluşan iyi sıralı kümededir. @thm:dsdt-gale-stewart gereğince $G^*$ belirlenmiştir.

## Analitik belirlenmişlik

::: theorem thm:dsdt-analytic-determinacy (Martin)
Ölçülebilir bir kardinal varsa, her $A \subseteq \mathcal{N}$ analitik kümesi için $G(A)$ belirlenmiştir.
:::

::: proof
Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz. Şunu gösteririz: $G^*$ oyununu kazanan oyuncu $G(A)$ oyununu da kazanır.

*Durum 1: II, $G^*$ oyununu bir $\rho$ stratejisiyle kazanır.* O zaman II, $G(A)$ oyununu şöyle oynar: $G^*$ oyununu $\rho$ ile kafasında oynar ve yalnızca $x_1, x_3, \dots$ sayılarını yüksek sesle söyler. Ordinaller kafasında kalır. Sonunda hiçbir kural bozulmamıştır. Bu yüzden $t_i \mapsto \xi_i$, $T_x$'ten $\kappa$'ya giden ve $<_{\mathrm{KB}}$ sıralamasını koruyan bir dönüşümdür. Dolayısıyla $<_{\mathrm{KB}}$, $T_x$'in bir iyi sıralamasıdır ve $x \notin A$ olur. Böylece II, $G(A)$ oyununu kazanır.

*Durum 2: I, $G^*$ oyununu bir $\tau$ stratejisiyle kazanır.* $G(A)$ oyununda oyuncu I'in bir sorunu vardır. $\tau$ stratejisi ordinaller görmek ister, $G(A)$ oyununda ise oyuncu II hiçbir ordinal söylemez. Bu yüzden I, onun yerine ordinaller hayal etmelidir. $\tau$'nun cevaplarının, *hangi* ordinalleri hayal ettiğine bağlı olmaması gerekir.

$q = (x_0, \dots, x_{2k - 1})$, $G(A)$ oyununda hamle sırasının I'de olduğu bir konum olsun. O zaman II, $G^*$ oyununda $t_0, \dots, t_{k - 1}$ düğümleri için $k$ ordinal oynamıştır. Bunlardan hangilerinin ağaçta olduğunu $q$ konumu belirler. $d_q$ bu düğümlerin sayısı olsun. $u$, $0 < \xi < \kappa$ olan $d_q$ tane $\xi$ ordinalinin bir kümesi olsun. II'nin $u$'nun elemanlarını bu düğümlere kuralların istediği sırayla vermesinin tek bir yolu vardır. Öbür düğümlere $0$ verir. $p_q(u)$, $G^*$ oyununun bu ordinallerle ve $q$'nun sayılarıyla oluşan konumu olsun. Şöyle tanımlayalım:

$$ F_q(u) = \tau(p_q(u)) \in \omega . $$ {#eq:dsdt-coloring}

Böylece $F_q$, $d_q$ elemanlı kümelerin bir boyamasıdır. Diğer bütün sonlu $u \subseteq \kappa$ kümeleri için $F_q(u) = 0$ olsun. Bütün $F_q$'ları bir araya getiririz: $F(u)$, $q \mapsto F_q(u)$ fonksiyonu olsun. Yalnızca sayılabilir sayıda $q$ vardır, bu yüzden $F$'nin en çok $2^{\aleph_0}$ rengi vardır. Ölçülebilir bir kardinal erişilemezdir (@thm:msbl-inaccessible), dolayısıyla $2^{\aleph_0} < \kappa$ olur. @thm:msbl-normal ve @thm:msbl-rowbottom gereğince, büyüklüğü $\kappa$ olan öyle bir $H \subseteq \kappa$ kümesi vardır ki $F(u)$ bu küme üzerinde yalnızca $u$'nun eleman sayısına bağlıdır. $0 \notin H$ olduğunu varsayabiliriz.

Şimdi I, $G(A)$ oyununu şu $\tau'$ stratejisiyle oynar: $\tau'(q)$, $d_q$ elemanlı bütün $u \subseteq H$ kümeleri için $F_q(u)$'nun ortak değeridir.

*Bu strateji kazanır.* $x$, $\tau'$ stratejisini izleyen bir oynanış olsun ve $x \notin A$ olduğunu varsayalım. @eq:dsdt-ad-tree gereğince $<_{\mathrm{KB}}$ sıralaması $T_x$'in bir iyi sıralamasıdır ve $T_x$ sayılabilirdir. $H$ kümesi sayılamazdır, bu yüzden sıra tipi en az $\omega_1$'dir. Dolayısıyla sıralamayı koruyan bir $e : T_x \to H$ dönüşümü vardır. $t_i \in T_x$ ise $\xi_i = e(t_i)$, değilse $\xi_i = 0$ olsun. $G^*$ oyununun $x$ sayılarıyla ve bu ordinallerle oluşan oynanışını ele alalım. Oyuncu II hiçbir kuralı bozmaz. Oyuncu I bu oynanışta $\tau$'yu izler: $q = x \restriction 2k$ sonrasındaki konumda ordinaller, bir $u \subseteq H$ kümesi için $p_q(u)$ konumundakilerdir ve bu yüzden $\tau$, $F_q(u) = \tau'(q) = x_{2k}$ verir. Demek ki I kazanma stratejisiyle oynar ve kaybeder. Bu bir çelişkidir.
:::

Büyük kardinalin nasıl kullanıldığına bakın. Oyuncu II ordinallerini ancak $x$'in bütün geleceğini öğrendikten sonra seçebilir, çünkü sayılabilir bir iyi sıralamanın tipi $\omega_1$'in altındaki herhangi bir tip olabilir. Oyuncu I bundan önce cevap vermelidir. Homojen $H$ kümesi, cevapları bu ordinallerden bağımsız kılar.

::: corollary cor:dsdt-coanalytic-perfect (Koanalitik kümeler)
Ölçülebilir bir kardinal varsa, gerçek sayıların her koanalitik kümesi mükemmel küme özelliğine sahiptir.
:::

::: proof
$B$ koanalitik olsun. $G(B)$'nin belirlenmiş olduğunu gösteririz. O zaman @cor:dsdt-regularity-from-games iddiayı verir. $A$, $(x_1, x_2, x_3, \dots) \notin B$ olan $x$'lerin kümesi olsun. Bu küme analitiktir, bu yüzden $G(A)$ belirlenmiştir. $G(A)$ oyununda I'in ilk hamlesinin bir anlamı yoktur. Ondan sonra II, $G(B)$ oyununun birinci oyuncusunun rolünü üstlenir ve ancak ve ancak $x_1$'den başlayan dizi $B$'de ise kazanır. Bu yüzden II'nin $G(A)$ oyunundaki bir kazanma stratejisi, I'in $G(B)$ oyunundaki bir kazanma stratejisidir. I'in $G(A)$ oyunundaki bir $\tau$ kazanma stratejisi, ilk hamlesinden sonra, II'nin $G(B)$ oyunundaki bir kazanma stratejisidir.
:::

$\mathbf{V} = \mathbf{L}$ ise bu sonuç yanlıştır (@prop:dsdt-l-thin-set). Demek ki bütün analitik oyunların belirlenmiş olduğu $\mathbf{L}$'de yanlıştır. ZFC tutarlıysa, ZFC analitik belirlenmişliği ispatlamaz.

## Harita

Diğer sonuçları ispatsız olarak ifade ediyoruz. @fig:dsdt-map bunları bir araya getirir.

- *Borel oyunları.* ZFC, her $A$ Borel kümesi için $G(A)$'nın belirlenmiş olduğunu ispatlar [@martin1975]. Büyük kardinal gerekmez. Ama ispat, $\omega$'nın kuvvet kümesinin kuvvet kümesini kullanır ve bütün sayılabilir düzeyler boyunca böyle devam eder. Friedman bundan kaçınılamayacağını gösterdi: yerine koyma aksiyomları olmayan Zermelo kümeler teorisi, tutarlıysa, bunu ispatlamaz [@friedman1971].
- *Analitik oyunlar.* Ölçülebilir bir kardinal fazlasıyla yeterlidir. Kesin güç bilinmektedir: parametresiz bütün $\Sigma^1_1$ oyunları ancak ve ancak $0^\#$ varsa belirlenmiştir. Yönlerden biri Martin'e, öbürü Harrington'a aittir [@harrington1978].
- *Projektif oyunlar.* $n \ge 1$ olsun. $n$ tane Woodin kardinali ve bunların üstünde ölçülebilir bir kardinal varsa, bütün $\boldsymbol{\Pi}^1_{n + 1}$ oyunları belirlenmiştir [@martinsteel1989]. Dolayısıyla sonsuz sayıda Woodin kardinali varsa, bütün projektif oyunlar belirlenmiştir.
- *$\mathbf{L}(\mathbb{R})$ içindeki oyunlar.* Sonsuz sayıda Woodin kardinali ve bunların hepsinin üstünde ölçülebilir bir kardinal varsa, $\mathsf{AD}$, $\mathbf{L}(\mathbb{R})$ içinde doğrudur. Bu, Woodin'in bir teoremidir [@kanamori2003, Bölüm 6; @moschovakis2009, Kısım 6H]. Süperkompakt bir kardinal bu varsayımı verir ve daha önceki bir teorem, böyle bir kardinalden $\mathbf{L}(\mathbb{R})$ içindeki bütün gerçek sayı kümelerinin ölçülebilir olduğunu elde etmişti [@shelahwoodin1990].

::: figure fig:dsdt-map {fig=f9-dsdt-map width=0.98}
Tanımlanabilir kümelerin düzenliliğinin ispatlandığı ve çürütüldüğü yerler. Bir satır gerçek sayı kümelerinin bir sınıfı, bir sütun ise bir özelliktir. “ZFC”, ZFC'nin özelliği bütün sınıf için ispatladığı anlamına gelir. “MC”, $\mathbf{V} = \mathbf{L}$'nin özelliği çürüttüğü ve ölçülebilir bir kardinalin onu ispatladığı anlamına gelir. “WC”, $\mathbf{V} = \mathbf{L}$'nin özelliği çürüttüğü ve Woodin kardinallerinin onu ispatladığı anlamına gelir.
:::

Koanalitik kümeler ZFC'de ölçülebilirdir. Ama sayılamaz olan her birinin mükemmel bir alt kümesi olduğu, ZFC tutarlıysa, ZFC'nin bir teoremi değildir. $\boldsymbol{\Sigma}^1_2$ kümeleri için ölçülebilir bir kardinal, Solovay'ın bir teoremi gereğince, üç düzenlilik özelliğinin hepsini verir [@moschovakis2009, Kısım 6G]. Ama ZFC ile ölçülebilir bir kardinalin varlığından oluşan teori tutarlıysa, bu teori bütün $\boldsymbol{\Sigma}^1_2$ oyunlarının belirlenmiş olduğunu ispatlamaz.

$\mathbf{V} = \mathbf{L}$ altında iyi davranış, ZFC'nin izin verdiği kadar erken sona erer ve büyük kardinaller sınırı yukarı taşır. Kısım 10.8'de bu kardinallerin CH'ye karar vermediğini gördük. CH, gerçek sayıların *bütün* kümelerinden söz eder ve orada seçim aksiyomu hiçbir düzenliliği olmayan kümeler oluşturur.

::: check chk:dsdt-large-cardinals
1. İspatın hangi adımı $\kappa = \omega_1$ için başarısız olur?
2. Durum 1'de $\kappa$'nın ölçülebilir olduğunu kullanmadık. Bu durumdaki akıl yürütme hangi $\kappa$ ordinalleri için doğrudur?
3. @fig:dsdt-map içindeki hangi girişler bir Borel kümesinin mükemmel küme özelliğine sahip olduğunu söyler ve bunu bu bölümün hangi teoremi ispatlar?
4. $M$, ZFC'nin sayılabilir geçişken bir modeli olsun ve $A$, ağacı $M$'de olan kapalı bir küme olsun. “I'in $G(A)$ oyununda bir kazanma stratejisi vardır” önermesini gerçek sayılar üzerinde niceleyicilerle yazın. $M$ ve $M[G]$ bu konuda uyuşur mu?
:::
