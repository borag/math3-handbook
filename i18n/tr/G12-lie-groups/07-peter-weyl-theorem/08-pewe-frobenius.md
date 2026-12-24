---
title: "$G/H$ üzerindeki fonksiyonlar"
source: content/G12-lie-groups/07-peter-weyl-theorem/08-pewe-frobenius.md
source_hash: "0a53843b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, kompakt $G$ grubunun kapalı bir alt grubu olsun. $G/H$ üzerindeki bir fonksiyon, $G$ üzerinde, bütün $h \in H$ için $f(gh) = f(g)$ olan bir $f$ fonksiyonuyla aynı şeydir. Bu yüzden $L^2(G/H)$, bütün $h \in H$ için $R_hf = f$ olan bütün $f \in L^2(G)$'lerin kapalı alt uzayı olsun. Bir Lie grubu için bu, $G/H$ üzerindeki toplam kütlesi $1$ olan değişmez ölçünün $L^2$ uzayıdır (@eq:lhaa-weil). $L_a$ dönüşümleri bu alt uzayı korur.

Küre bir örnektir: $SO(2)$ $z$ ekseni çevresindeki dönmelerin grubu olmak üzere $S^2 = SO(3)/SO(2)$'dir (@prop:lgp-sphere-quotient). $L^2(S^2)$'de $SO(3)$'ün hangi indirgenemez temsilleri bulunur? Yanıt için yalnızca $V_{2l}$'lerin küçük $SO(2)$ grubuna kısıtlaması gerekir.

## İndüklenmiş temsiller

::: definition def:pewe-induced (İndüklenmiş temsil) {lean="none: Mathlib has the L2 space of vector-valued functions, but not the induced representation"}
$E$, $H$'nin sonlu boyutlu ve değişmez iç çarpımlı bir uzay üzerindeki bir temsili olsun. $E$'den elde edilen **kompakt grubun indüklenmiş temsili** (induced representation of a compact group), buradaki grup $G$ olmak üzere, şu uzaydır:
$$ \operatorname{Ind}_H^G E = \{ F \in L^2(G; E) : F(gh) = h^{-1}F(g) \text{, şunlar için: her } h \in H \text{ ve hemen hemen her } g \} $$ {#eq:pewe-induced}
Etki $(L_aF)(g) = F(a^{-1}g)$'dir. Aşikâr $E = \mathbb{C}$ temsili için bu, $L^2(G/H)$'dir.
:::

Bu, ayrılabilir bir Hilbert uzayı üzerinde üniter bir temsildir, dolayısıyla @thm:pewe-unitary ona uygulanır.

Bir $G$ Lie grubu için $\operatorname{Ind}_H^G E$'deki fonksiyonlar bir [[vector-bundle|vektör demetinin]] kesitleridir. $G \times E$'de, bütün $h \in H$ için $(gh, w)$'yi $(g, hw)$ ile özdeşleştirin ve $[g, w]$ sınıf olsun. $gH$ yan kümesinin üzerindeki sınıflar $E$'nin bir kopyasıdır, çünkü her birinin ilk bileşeni $g$ olan tam olarak bir temsilcisi vardır. @thm:gsub-bundle gereğince $G \to G/H$ bir asli demettir, dolayısıyla bu kopyalar $G/H$ üzerinde bir vektör demeti oluşturur. $F$ fonksiyonu $gH \mapsto [g, F(g)]$ kesitini verir. Bu kesit iyi tanımlıdır: $[gh, F(gh)] = [gh, h^{-1}F(g)] = [g, F(g)]$.

::: theorem thm:pewe-frobenius (Frobenius karşılıklılığı) {lean="none: the statement uses induced representations of compact groups, which this library has not defined yet"}
$H$ kompakt bir $G$ grubunun kapalı bir alt grubu, $V$ $G$'nin indirgenemez bir temsili ve $E$ $H$'nin sonlu boyutlu bir temsili olsun. Bir $\ell \colon V \to E$ $H$-dönüşümü için şunu koyun:
$$ (S_\ell v)(g) = \ell(g^{-1}v) . $$ {#eq:pewe-frobenius}
O zaman $\ell \mapsto S_\ell$, $\operatorname{Hom}_H(V, E)$'den $\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$'ye doğrusal, birebir örten bir dönüşümdür. Demek ki $V$'nin $\operatorname{Ind}_H^G E$'deki katlılığı $\dim\operatorname{Hom}_H(V, E)$'dir. Özel olarak $V$, $V^H$ $H$'nin sabit bıraktığı vektörlerin uzayı olmak üzere, $L^2(G/H)$'de tam olarak $\dim V^H$ kez bulunur.
:::

::: proof
*$S_\ell$ dönüşümü.* $F = S_\ell v$ fonksiyonu süreklidir ve $F(gh) = \ell(h^{-1}g^{-1}v) = h^{-1}F(g)$'dir. Ayrıca $(S_\ell(av))(g) = \ell(g^{-1}av) = (S_\ell v)(a^{-1}g)$'dir. Demek ki $S_\ell$, $\operatorname{Ind}_H^G E$'ye giden bir $G$-dönüşümüdür. $\ell(v) = (S_\ell v)(e)$ olduğundan $\ell \mapsto S_\ell$ dönüşümü birebirdir.

*Her $G$-dönüşümünün değerleri süreklidir.* $S \colon V \to \operatorname{Ind}_H^G E$ bir $G$-dönüşümü olsun. $\int \overline{\chi_V(a)}\,av \, da$ ortalaması $v/d_V$'dir, çünkü Schur lemması gereğince $c \, d_V = \int |\chi_V|^2 dg = 1$ olmak üzere $cv$'dir. $S$'yi uygulayın: $Sv$'nin $E$'deki her koordinatı için $Sv = d_V\int \overline{\chi_V(a)}\,L_a(Sv) \, da = d_V \, \overline{\chi_V} * Sv$ olduğu çıkar. Fubini teoremi gereğince integral, hemen hemen her yerde evrişime eşittir. @prop:pewe-convolution gereğince evrişim sürekli bir fonksiyondur. Demek ki bundan böyle $Sv$ bu sürekli fonksiyondur. $(Sv)(gh) = h^{-1}(Sv)(g)$ bağıntısı hemen hemen her $g$ için ve süreklilik gereğince bütün $g$'ler için geçerlidir.

*Her $G$-dönüşümü bir $S_\ell$'dir.* $\ell(v) = (Sv)(e)$ olsun. O zaman $\ell(hv) = (L_hSv)(e) = (Sv)(h^{-1}) = h\,\ell(v)$'dir, dolayısıyla $\ell$ bir $H$-dönüşümüdür. Ayrıca $(Sv)(g) = (L_{g^{-1}}Sv)(e) = (S(g^{-1}v))(e) = \ell(g^{-1}v)$'dir.

*Katlılık.* @thm:pewe-unitary gereğince $\dim\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$'dir. $E = \mathbb{C}$ için $\operatorname{Hom}_H(V, \mathbb{C})$ uzayı, $w \in V^H$ olan $v \mapsto \langle w, v \rangle$ formlarından oluşur.
:::

## Küreler ve projektif uzaylar

::: example ex:pewe-sphere ($S^2$ küresi)
@eq:pewe-chi gereğince $z$ ekseni çevresinde $\theta$ kadar dönmeler $V_{2l}$ üzerinde $j = -l, \dots, l$ için, her biri bir kez olmak üzere, $e^{ij\theta}$ özdeğerleriyle etki eder. Demek ki $V_{2l}^{SO(2)}$'nin boyutu $1$'dir (@fig:pewe-frobenius) ve
$$ L^2(S^2) = \bigoplus_{l=0}^\infty \mathcal{H}_l , \qquad \mathcal{H}_l \cong V_{2l} , \quad \dim\mathcal{H}_l = 2l + 1 . $$ {#eq:pewe-sphere}
Tek sayı olan her boyut tam olarak bir kez bulunur. @thm:sutw-harmonics gereğince bunlar, derecesi $l$ olan harmonik polinomlardır.

$s \in \mathbb{Z}$ için $E_s = \mathbb{C}$, üzerinde $SO(2)$'nin $e^{is\theta}$ ile etki ettiği uzay olsun. O zaman $V_{2l}$, $l \ge |s|$ ise bir kez, $l < |s|$ ise hiç bulunmaz. $E = E_1 \oplus E_{-1}$ için kesitler, $S^2$'nin karmaşık katsayılı teğet vektör alanlarıdır, çünkü bir dönme $T_{\mathbf{e}_3}S^2$ üzerinde bu dönmeyle etki eder. Demek ki alanlarda $l \ge 1$ olan her $V_{2l}$ iki kez bulunur, $V_0$ ise bulunmaz: bütün dönmeler altında değişmez olan, $0$'dan başka bir alan yoktur.
:::

::: figure fig:pewe-frobenius {fig=g12-pewe-frobenius width=1.0}
$S^2$ için Frobenius karşılıklılığı. Solda: $z$ ekseni çevresindeki dönmeler için $V_4$'ün ağırlıkları; burada yalnızca $0$ ağırlığı, sabit kalan bir $v_0$ vektörüne aittir. Sağda: $v_0$'ın küre üzerinde verdiği fonksiyon. Bu, $P_2(z)$'dir ve gölgeli parçada pozitiftir.
:::

::: example ex:pewe-projective (Projektif uzaylar)
$\mathbb{RP}^2$ projektif düzlemi, $O(2)$ $z$ eksenini bir doğru olarak koruyan dönmelerin grubu olmak üzere, $SO(3)/O(2)$'dir. $\mathbb{RP}^2$ üzerindeki fonksiyonlar $S^2$ üzerindeki çift fonksiyonlardır. $\mathcal{H}_l$'deki polinomlar, $l$'nin çift ya da tek sayı olmasına göre çift ya da tek fonksiyondur. Demek ki $L^2(\mathbb{RP}^2)$'nin parçalarının boyutları $1, 5, 9, 13, \dots$'tür.

$\mathbb{CP}^2 = SU(3)/U(2)$ için parçaların boyutları $1, 8, 27, 64, 125, \dots$'tir; bunlar $(k + 1)^3$ sayılarıdır (@fig:pewe-projective). @exr:pewe-cp2 bunu ispatlar.
:::

::: figure fig:pewe-projective {fig=g12-pewe-projective width=0.85}
$SU(3)$ altında $L^2(\mathbb{CP}^2)$'nin indirgenemez parçalarının boyutları. $k = 0, 1, 2, 3$ için $k$ numaralı parça, $(k + 1)^3$ küçük küpten oluşan bir küp olarak çizilmiştir.
:::

## Parçaları hesaplama

$f \in L^2(S^2)$ için @thm:pewe-plancherel teoreminin izdüşümü, küre üzerinde bir integral olur. $v_0 \in V_{2l}$, $SO(2)$'nin sabit bıraktığı bir birim vektör olsun. $f(gh) = f(g)$ olduğundan, $f * \chi_{2l}$'deki $\chi_{2l}(x^{-1}g)$'nin yerine onun $x \to xh$ üzerinden ortalamasını koyabiliriz. $h^{-1}$'in $V_{2l}$ üzerindeki ortalaması $\mathbb{C}v_0$ üzerine izdüşümdür, dolayısıyla bu ortalama $\langle v_0, x^{-1}gv_0 \rangle$'dır. $x^{-1}g$'yi, $z$ ekseni çevresinde bir dönme, $y$ ekseni çevresinde $\beta$ kadar bir dönme ve $z$ ekseni çevresinde bir dönme olarak yazın (@sec:sutw-wigner). Dıştaki dönmeler $v_0$'ı sabit bırakır. Demek ki @prop:sutw-middle gereğince ortalama, $\beta$ $x\mathbf{e}_3$ ile $g\mathbf{e}_3$ arasındaki açı ve $P_l$ Legendre polinomu olmak üzere $P_l(\cos\beta)$'dır. Demek ki $f$'nin $f_l \in \mathcal{H}_l$ parçası şudur:
$$ f_l(p) = (2l + 1)\int_{S^2} f(q)\,P_l(\langle p, q \rangle) \, d\sigma(q) , $$ {#eq:pewe-sphere-part}
burada $\sigma$, $4\pi$'ye bölünmüş alandır.

::: algorithm alg:pewe-fourier ($SO(3)$ ve $S^2$ için Fourier katsayıları)
**Girdi:** $SO(3)$ üzerinde, açının bir $f$ fonksiyonu olarak bir sınıf fonksiyonu ya da $S^2$ üzerinde bir $f$ fonksiyonu; bir derece. **Çıktı:** $c_l = \langle \chi_{2l}, f \rangle$ katsayıları ya da bir $p$ noktasındaki $f_l(p)$ değeri.

1. Bir sınıf fonksiyonu için, @ex:pewe-angle örneğindeki gibi, $c_l = \frac1\pi\int_0^\pi f(\theta)\,(\cos l\theta - \cos(l + 1)\theta) \, d\theta$ formülünü Simpson kuralıyla kullanın. Bu, paketin `ClassCoefficients` fonksiyonudur.
2. $S^2$ üzerindeki bir fonksiyon için, $f(q)\,P_l(\langle p, q \rangle)$'nin, $z$ yüksekliğindeki her çember üzerinde $64$ nokta üzerinden ortalamasını hesaplayın.
3. Bu ortalamanın $z \in [-1, 1]$ üzerinden integralini Simpson kuralıyla alın ve $\frac12(2l + 1)$ ile çarpın. Arşimet gereğince $z$, $\sigma$ için düzgün dağılımlıdır.
:::

```go file=examples/G12/peterweyl/fourier.go region=sphere
func SpherePart(f func([3]float64) float64, l int, x [3]float64) float64 {
    const m = 64
    circle := func(z float64) float64 { // the mean at the height z
        r, s := math.Sqrt(math.Max(0, 1-z*z)), 0.0
        for j := range m {
            phi := 2 * math.Pi * float64(j) / m
            y := [3]float64{r * math.Cos(phi), r * math.Sin(phi), z}
            s += f(y) * Legendre(l, x[0]*y[0]+x[1]*y[1]+x[2]*y[2])
        }
        return s / m
    }
    return float64(2*l+1) / 2 * simpson(circle, -1, 1, 400)
}
```

::: example ex:pewe-lamp (Lamba altında beyaz bir top)
Beyaz bir topun üstündeki uzak bir lamba $f = \max(0, z)$ parlaklığını verir. Program $f_0 = \frac14$, $f_1 = \frac12z$, $f_2 = \frac5{16}P_2(z)$, $f_3 = 0$ ve $f_4 = -\frac3{32}P_4(z)$ parçalarını bulur. $P_l(z)$'nin karesinin ortalaması $1/(2l + 1)$'dir. Demek ki $f_0 + f_1 + f_2$'nin normunun karesi $\frac1{16} + \frac1{12} + \frac5{256} = \frac{127}{768}$'dir. $f$ için bu $\frac16$'dır. Demek ki dokuz koordinat, normun karesinin $\frac{127}{128}$'ini, yani $\%99.2$'sini taşır.
:::

::: check chk:pewe-frobenius
1. $T$ köşegen alt grubu için $L^2(SU(2)/T)$'de hangi $V_m$'ler ve kaç kez bulunur?
2. $H = \{e\}$ olsun. Teorem $L^2(G)$ hakkında ne söyler?
3. $D$'nin dört elemanı, yani birim dönüşüm ve üç eksen çevresindeki yarım dönmeler olmak üzere, $V_{2l}$, $L^2(SO(3)/D)$'de kaç kez bulunur?
:::
