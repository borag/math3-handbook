---
title: İçsel ve dışsal
source: content/G3-curves-and-surfaces/07-theorema-egregium/06-egr-intrinsic.md
source_hash: "1c9f638d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Theorema Egregium, bir yüzeyin niceliklerini iki türe ayırır. Bazıları yüzeyin sakini tarafından ölçülebilir. Sakin, yüzey üzerindeki eğrilerin uzunluklarını bilir ve çevresindeki uzay hakkında hiçbir şey bilmez. Diğerleri ise uzaya ihtiyaç duyar. Bu kısım bu ayrımı kesin hâle getirir, onu Bölüm 3'ten Bölüm 6'ya kadar olan niceliklere uygular ve sonra uzayı tamamen bırakır: bir yüzey yalnızca birinci temel formuyla verilebilir.

## İki tür

::: definition def:egr-intrinsic (İçsel özellik)
Her regüler yüzey için bir nicelik verilmiş olsun; bu, yüzey üzerinde bir fonksiyon ya da her bölge için bir sayı olabilir. Her yerel izometri bu niceliği koruyorsa niceliğe **içsel özellik** (intrinsic property) denir. Yani $\boldsymbol{\varphi} \colon V \to \bar S$ bir yerel izometri ise, $\bar S$ yüzeyinin $\boldsymbol{\varphi}(\mathbf{p})$ noktasındaki niceliği, $S$ yüzeyinin $\mathbf{p}$ noktasındaki niceliğine eşittir. İçsel olmayan bir niceliğe [dışsal]{.idx} denir.
:::

::: lean def:egr-intrinsic
:::

@thm:ffm-isometry-criterion gereğince yerel izometri, karşılık gelen haritalarda $E$, $F$, $G$ değerlerini koruyan bir dönüşümdür. Dolayısıyla bir nicelik, her haritada $E$, $F$, $G$ ve bunların türevlerinden onu hesaplayan bir kural varsa ve bu kural bütün yüzeyler için aynıysa içseldir. Eğrilerin uzunlukları, eğriler arasındaki açılar ve bölgelerin alanları Bölüm 4 gereğince içseldir. Bir haritanın Christoffel sembolleri @prop:egr-christoffel-formulas gereğince, Gauss eğriliği ise @thm:egr-theorema-egregium gereğince içseldir. Bir niceliğin dışsal olduğunu göstermek için, o niceliğin farklı olduğu yerel izometrik tek bir yüzey çifti yeterlidir. Düzlem ve silindir, $\mathbf{N}$ normali, asli eğrilikler ve ortalama eğrilik için böyle bir çifttir.

::: example ex:egr-sorting (Bölüm 3'ten Bölüm 6'ya kadar olan nicelikler)
Tablo önceki bölümlerin niceliklerini ayırır, @fig:egr-intrinsic içindeki resim ise bunların birbirine nasıl bağlı olduğunu gösterir. Sağ sütundaki her nicelik ya düzlem ve silindir için ya da @fig:egr-helicoid-catenoid içindeki katenoit ve helikoit için korunmaz. Orada bir yüzeyin asimptotik eğrileri, diğerinin eğrilik çizgilerine gider.

| İçsel | Dışsal |
| --- | --- |
| bir eğrinin uzunluğu, yüzey boyunca uzaklık | birim normal $\mathbf{N}$ ve Gauss dönüşümü |
| iki eğri arasındaki açı | ikinci temel form $e$, $f$, $g$ |
| bir bölgenin alanı | asli eğrilikler $k_1$, $k_2$ ve doğrultular |
| karşılık gelen haritalarda $E$, $F$, $G$ | ortalama eğrilik $H$ |
| Christoffel sembolleri $\Gamma^k_{ij}$ | bir eğrinin normal eğriliği |
| Gauss eğriliği $K$ ve $\iint K\,dA$ | eğrilik çizgileri ve asimptotik eğriler |
| izotermal ve ortogonal koordinatlar | göbek noktaları ve $K = 0$ iken bir noktanın türü |

$K \ne 0$ iken bir noktanın türü içseldir, çünkü bu tür $K$'nin işaretidir. $K = 0$ iken düzlemin düzlemsel noktaları, silindirin parabolik noktaları vardır. Bu yüzden o kısım dışsaldır.
:::

::: figure fig:egr-intrinsic {fig=g3-egr-intrinsic width=1.0}
Bir yüzeyin nicelikleri ve geldikleri veriler. İçsel olanlar (solda) $E$, $F$, $G$ değerlerinden gelir. Oklar onları hesaplayan formülleri gösterir. Dışsal olanlar (sağda) ayrıca $e$, $f$, $g$ değerlerine ihtiyaç duyar. Gauss eğriliğinin iki oku vardır: biri Bölüm 6'daki gibi şekil operatöründen, diğeri Christoffel sembollerinden gelir; bu ikinci ok, bu bölümün Gauss denklemidir.
:::

## Metrikle verilen yüzeyler

İçsel nicelikler yalnızca $E$, $F$, $G$ değerlerine ihtiyaç duyar. Bu yüzden onları, uzaya hiçbir dönüşümden gelmeyen üç fonksiyon için de tanımlayabiliriz.

::: definition def:egr-abstract-metric (Soyut yüzey)
Bir metrikle verilen **soyut yüzey** (abstract surface), $U \subseteq \mathbb{R}^2$ açık kümesi ile $U$ üzerinde $E > 0$ ve $EG - F^2 > 0$ koşullarını sağlayan üç pürüzsüz $E$, $F$, $G$ fonksiyonundan oluşur. Metriği $ds^2 = E\,du^2 + 2F\,du\,dv + G\,dv^2$ olarak yazarız. $\mathbf{c}(t) = (u(t), v(t))$ eğrisinin uzunluğu, iki eğri arasındaki açı ve bir bölgenin alanı Bölüm 4'ün formülleriyle verilir. Christoffel sembolleri @eq:egr-christoffel-systems ile, Gauss eğriliği ise @eq:egr-brioschi ile verilir.
:::

::: lean def:egr-abstract-metric
:::

$\mathbf{x} \colon U \to S$ haritası olan bir regüler yüzey, $U$ üzerinde bir soyut yüzey verir ve ikisinin içsel nicelikleri aynıdır. Bir soyut yüzey, uzaydaki bir yüzeyden gelmek zorunda değildir. Geliyorsa, $\mathbf{x}_u \cdot \mathbf{x}_u = E$, $\mathbf{x}_u \cdot \mathbf{x}_v = F$, $\mathbf{x}_v \cdot \mathbf{x}_v = G$ olan $\mathbf{x}$ haritası, metriğin $\mathbb{R}^3$ içine izometrik bir dönüşümüdür. Verilen bir ikinci formla birlikte böyle bir dönüşümün ne zaman var olduğunu Bonnet teoremi söyler. İşte kitabın geri kalanında kullanılan üç soyut yüzey.

::: example ex:egr-half-plane (ds² = (du² + dv²)/v² olan yarı düzlem)
$U = \{ (u, v) : v > 0 \}$ olsun; $E = G = 1/v^2$ ve $F = 0$ alalım. Koordinatlar $\lambda = v^{-2}$ ile izotermaldir, dolayısıyla $\log\lambda = -2\log v$ ve $\Delta(\log\lambda) = 2/v^2$ olur. @eq:egr-isothermal gereğince her noktada şu bulunur:
$$ K = -\frac{2/v^2}{2/v^2} = -1 $$
Bölüm 12 bu soyut yüzeye hiperbolik düzlem der ve oradaki Hilbert teoremi, uzayda hiçbir regüler yüzeyin onun tamamına izometrik olmadığını gösterir.
:::

::: example ex:egr-flat-torus (Düz simit)
$U = \mathbb{R}^2$ alın, $E = G = 1$ ve $F = 0$ olsun. Koordinatları tam sayı koordinatlı bir vektörle farklı olan iki noktanın aynı nokta olduğunu kabul edin. Metrik bu kaydırmalar altında değişmez, bu yüzden uzunluklar, açılar, alanlar ve $K$ bölüm uzayında, yani karşılıklı kenarları yapıştırılmış birim karede anlamlıdır. $E$, $F$, $G$ sabit olduğundan bütün Christoffel sembolleri $0$ ve $K = 0$ olur. Bölüm uzayı kompakttır. @cor:gcv-no-compact-nonpositive gereğince, hiçbir kompakt regüler yüzeyin her noktasında $K \le 0$ olamaz. Yani metrik olabilecek en yalın metrik olduğu hâlde, uzayda hiçbir regüler yüzey düz simide izometrik değildir. @eq:gmap-torus içindeki dönel simit aynı uzaydır ama başka bir metrikle: dışta $K > 0$, içte $K < 0$ değerine sahiptir.
:::

::: example ex:egr-cone-metric (İki bakımdan düz olan bir metrik)
$u > 0$ üzerinde $ds^2 = du^2 + u^2\,dv^2$ metriğinde @eq:egr-orthogonal gereğince $K = 0$ olur, çünkü $E_v = 0$ ve $G_u/\sqrt{EG} = 2u/u = 2$ sabittir. Bu, düzlemin kutupsal koordinatlardaki metriğidir. $v$ uzunluğu $2\pi\sin\alpha$ olan bir aralıkta değişirse, aynı formül yarı açısı $\alpha$ olan, köşesinden çıkan bir doğru boyunca kesilip açılmış bir koniyi anlatır. @fig:egr-opening içindeki resmin gösterdiği gibi koni ve düzlem yerel olarak izometriktir. Köşenin çevresinde ise farklıdırlar: koninin köşesi etrafındaki küçük bir çemberin uzunluğu $2\pi u$ değil, $2\pi\sin\alpha \cdot u$ olur. Bölüm 9 bu eksikliği Gauss-Bonnet teoremi ile ölçer.
:::

İçsel bakış açısı, bir yüzey üzerinde uzayı hiç kullanmadan hesap yapmanın yolunu verir ve Bölüm 8'in jeodezikler için benimsediği bakış budur. Gauss onu 1827'de benimsedi, Riemann ise 1854'te onu herhangi bir boyuta taşıdı. G8'de bir Riemann manifoldu, izometrik koordinat değişimleriyle bu gibi soyut yüzeylerden ya da bunların yüksek boyutlu benzerlerinden yapıştırılmış bir uzaydır.

::: check chk:egr-intrinsic
1. Bir bölgenin sınırının uzunluğu içsel midir? Bir $R$ bölgesinin toplam eğriliği $\iint_R K\,dA$ içsel midir?
2. $ds^2 = du^2 + \cosh^2 u\,dv^2$ metriği için ve $0 < u < \pi$ olmak üzere $ds^2 = du^2 + \sin^2 u\,dv^2$ metriği için $K$ değerini bulun.
:::
