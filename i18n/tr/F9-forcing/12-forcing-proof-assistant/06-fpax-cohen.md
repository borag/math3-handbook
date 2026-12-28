---
title: Cohen teoreminin bu biçimi
source: content/F9-forcing/12-forcing-proof-assistant/06-fpax-cohen.md
source_hash: "861cbffb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{\omega_2 \times \omega}$ uzayının bir $x$ noktasını alın. Bu nokta, $\omega_2$ satırı ve $\omega$ sütunu olan, sıfırlar ve birlerle doldurulmuş bir tablodur. $U_{\alpha, n}$, $\alpha$ satırında ve $n$ sütununda $1$ bulunan bütün tabloların kümesi olsun. Şimdi bir tablo kümesini bir doğruluk değeri olarak okuyun. “$n$ sayısı $\alpha$ gerçek sayısının içindedir” önermesinin değeri $U_{\alpha, n}$ kümesidir. $\alpha$ ve $\beta$ gerçek sayıları ne zaman eşittir? Bunun değeri, iki satırın her yerde aynı olduğu tablolardan oluşan bir açık kümedir. Boş olmayan bir açık küme, sonlu bir girdi listesiyle belirlenen bütün tabloları kapsar, bu yüzden bunu yapamaz. Değer $0$'dır. Elimizde $\omega_2$ tane gerçek sayı adı vardır ve bunların herhangi ikisi $1$ değeriyle farklıdır.

Bu, Cohen'in ispatının ilk yarısıdır. İkinci yarıda, Kısım 6.3'te olduğu gibi, kardinaller kardinal olarak kalmalıdır.

## Cebir ve antizincirleri

$X = 2^{\omega_2 \times \omega}$, çarpım topolojisiyle birlikte (@def:tych-cantor-cube) verilsin ve $\mathbb{B} = \operatorname{RO}(X)$ olsun. Bir $p \in \operatorname{Fn}(\omega_2 \times \omega, 2)$ koşulu için $[p] = \{x \in X : p \subseteq x\}$ olsun. Bu kümeler açık ve kapalıdır, boş değildir ve topolojinin bir tabanını oluşturur. $\mathbf{V}$ içinde çalışıyoruz; $\omega_1$ ve $\omega_2$, $\mathbf{V}$'nin kardinalleridir.

İkişer ikişer infimumu $0$ olan sıfırdan farklı elemanlardan oluşan her küme sayılabilirse, bir tam Boole cebiri ccc özelliğini taşır. Bu, $\mathbb{B}^+$ kısmi sıralı kümesinin ccc özelliğidir (@def:cnch-ccc).

::: lemma lem:fpax-ccc (Cebir ccc özelliğini taşır)
$\mathbb{B} = \operatorname{RO}(2^{\omega_2 \times \omega})$ cebiri ccc özelliğini taşır.
:::

::: proof
$A \subseteq \mathbb{B}$, ikişer ikişer kesişimleri boş olan, boş olmayan düzenli açık kümelerden oluşan bir küme olsun. Her $U \in A$ için $[p_U] \subseteq U$ olan bir $p_U$ koşulu seçin. $U \ne V$ için $[p_U] \cap [p_V] = \emptyset$ olur. O hâlde hiçbir fonksiyon iki koşulu birden genişletmez ve $p_U \perp p_V$ olur. Dolayısıyla $U \mapsto p_U$ birebirdir ve görüntüsü $\operatorname{Fn}(\omega_2 \times \omega, 2)$'nin bir antizinciridir. Bu antizincir, Δ-sistemi lemmasının sonucu olan @prop:cnch-ccc gereğince sayılabilirdir.
:::

## Kardinaller 1 değerini korur

Sonraki lemma, @lem:cnch-approximation ile verilen lemmanın $\mathbb{B}$ içinde değer alan biçimidir. İspatı daha kısadır, çünkü ortada bir filtre yoktur.

::: lemma lem:fpax-ccc-values (Az sayıda olası değer)
$\mathbb{B}$, ccc özelliğini taşıyan bir tam Boole cebiri olsun. $A$ ve $B$ kümeler, $f$ bir $\mathbb{B}$-adı ve $c \le \lVert f \text{ bir fonksiyondur, tanım kümesi } \check{A} \text{, değer kümesi } \check{B} \rVert$ olsun. O zaman her $a \in A$ için $F(a) = \{b \in B : c \wedge \lVert f(\check{a}) = \check{b} \rVert \ne 0\}$ kümesi sayılabilirdir.
:::

::: proof
$b \in F(a)$ için $u_b = c \wedge \lVert f(\check{a}) = \check{b} \rVert$ olsun. $b \ne b'$ olsun. Bir fonksiyonun bir yerde yalnız bir değeri vardır, bu yüzden @thm:fpax-boolean-soundness ve @lem:fpax-check gereğince $u_b \wedge u_{b'} \le \lVert \check{b} = \check{b}' \rVert = 0$ olur. O hâlde $u_b$'ler sıfırdan farklıdır ve ikişer ikişer ayrıktır. ccc gereğince bunlardan yalnızca sayılabilir sayıda vardır.
:::

::: proposition prop:fpax-cardinals (1 değeriyle kardinaller)
$\mathbb{B}$, ccc özelliğini taşıyan bir tam Boole cebiri ve $\kappa$ sonsuz bir kardinal olsun. O zaman $\lVert \check{\kappa} \text{ bir kardinaldir} \rVert = 1$ olur. “$\check{\omega}_1$ ilk sayılamaz kardinaldir” ve “$\check{\omega}_2$ ikinci sayılamaz kardinaldir” cümlelerinin değeri $1$'dir.
:::

::: proof
*Birinci iddia.* “$x$ bir ordinaldir” ve “$x = \omega$” formülleri $\Delta_0$'dır. O hâlde @lem:fpax-check gereğince iddia $\kappa = \omega$ için doğrudur ve $\kappa > \omega$ için $\check{\kappa}$ adı $1$ değeriyle bir ordinaldir. Bu adın bir kardinal olmasının değerinin $1$'den küçük olduğunu varsayalım. O zaman “bir fonksiyon, bir $\delta \in \check{\kappa}$ ordinalini $\check{\kappa}$ üzerine örten olarak götürür” cümlesinin değeri $0$'dan farklıdır. Bu değer, $\delta < \kappa$ olan $\check{\delta}$'lar ve bütün $g$ adları üzerinden alınan bir supremumdur. O hâlde öyle bir $\delta < \kappa$ ve öyle bir $g$ adı vardır ki $c = \lVert g \text{ bir fonksiyondur, tanım kümesi } \check{\delta} \text{, görüntü kümesi } \check{\kappa} \rVert$ değeri $0$ değildir. $a \in \delta$ için @lem:fpax-ccc-values ile verilen sayılabilir $F(a) \subseteq \kappa$ kümelerini alın. Bunların birleşiminin en çok $|\delta| \cdot \aleph_0 < \kappa$ elemanı vardır (@thm:crd-union-bound). O hâlde bunların hiçbirinde bulunmayan bir $\gamma < \kappa$ vardır. $g$ örten olduğundan $c \le \lVert \exists x \in \check{\delta}\ g(x) = \check{\gamma} \rVert = \bigvee_{a \in \delta} \lVert g(\check{a}) = \check{\gamma} \rVert$ olur. Ama $\gamma \notin F(a)$ olduğundan her $a$ için $c \wedge \lVert g(\check{a}) = \check{\gamma} \rVert = 0$ olur. Supremumlar için olan yasa gereğince $c = 0$ olur. Bu bir çelişkidir.

*İkinci iddia.* $0 < \alpha < \omega_1$ olsun. $\mathbf{V}$ içinde $\omega$'dan $\alpha$ üzerine örten bir $h$ fonksiyonu vardır. “$h$, $\omega$'dan $\alpha$ üzerine örten bir fonksiyondur” formülü $\Delta_0$'dır, bu yüzden $\check{h}$, $1$ değeriyle $\check{\omega}$'dan $\check{\alpha}$ üzerine örten bir fonksiyondur. Dolayısıyla $1$ değeriyle, $\check{\omega}_1$'in altındaki her ordinal sayılabilirdir ve $\check{\omega}_1$ sayılamaz bir kardinaldir. Aynı şekilde $0 < \alpha < \omega_2$ olan her $\alpha$ ordinali $\omega_1$'in görüntüsüdür, bu yüzden $\check{\omega}_1$ ile $\check{\omega}_2$ arasında hiçbir kardinal yoktur.
:::

Kısım 6.3'te $F$ fonksiyonu $M$ içinde bulunmuş ve birleşimler orada sayılmıştı. Burada her şey $\mathbf{V}$ içindedir ve “$M[G]$ içinde” sözü “$c$ değeriyle” sözüne dönüşmüştür.

## CH'nin değeri 0'dır

::: theorem thm:fpax-cohen (Boole değerleriyle Cohen teoremi)
$\mathbb{B} = \operatorname{RO}(2^{\omega_2 \times \omega})$ olsun. $\mathbf{V}^{\mathbb{B}}$ içinde $2^{\aleph_0} \ge \aleph_2$ cümlesinin değeri $1$, CH'nin değeri $0$'dır.
:::

::: proof
*Gerçek sayılar için adlar.* $U_{\alpha, n}$ kümeleri açık ve kapalıdır, bu yüzden $\mathbb{B}$'nin içindedir. $\alpha < \omega_2$ için $c_\alpha = \{(\check{n}, U_{\alpha, n}) : n < \omega\}$ olsun. @lem:fpax-check gereğince $\lVert \check{n} \in c_\alpha \rVert = \bigvee_m U_{\alpha, m} \wedge \lVert \check{n} = \check{m} \rVert = U_{\alpha, n}$ olur. Ayrıca $\lVert c_\alpha \subseteq \check{\omega} \rVert = 1$ olur.

*Farklı satırlar.* $\alpha \ne \beta$ ve $u = \lVert c_\alpha = c_\beta \rVert$ olsun. Her $n$ için @prop:fpax-bvm-equality içindeki madde 5, $u \wedge U_{\alpha, n} \le U_{\beta, n}$ ve $u \wedge U_{\beta, n} \le U_{\alpha, n}$ verir. O hâlde her $x \in u$ tablosu, bütün $n$'ler için $x(\alpha, n) = x(\beta, n)$ eşitliğini sağlar. $u \ne \emptyset$ olduğunu varsayalım. O zaman bir $p$ koşulu için $[p] \subseteq u$ olur. $p$ sonlu olduğundan, öyle bir $n$ vardır ki $(\alpha, n)$ ve $(\beta, n)$, $\operatorname{dom}(p)$ içinde değildir. O hâlde bir $x \in [p]$ için $x(\alpha, n) = 0$ ve $x(\beta, n) = 1$ olur, bu bir çelişkidir. Dolayısıyla $u = 0$ olur.

*Tek bir fonksiyon.* $C = \{(\operatorname{op}(\check{\alpha}, c_\alpha), 1) : \alpha < \omega_2\}$ olsun. Seçim aksiyomunun ispatında olduğu gibi $C$, $1$ değeriyle $\check{\omega}_2$ üzerinde bir fonksiyondur. Değerleri $\check{\omega}$'nın alt kümeleridir. Bu fonksiyon $1$ değeriyle birebirdir, çünkü $\alpha \ne \beta$ için $\lVert c_\alpha = c_\beta \rVert = 0$ olur.

*Son.* @prop:fpax-cardinals gereğince $\check{\omega}_2$, $1$ değeriyle ikinci sayılamaz kardinaldir. O hâlde “ikinci sayılamaz kardinalden $\mathcal{P}(\omega)$ içine birebir bir fonksiyon vardır” cümlesinin değeri $1$'dir. Bu cümle $2^{\aleph_0} \ge \aleph_2$ cümlesidir ve ZFC aksiyomlarıyla birlikte $\neg$CH'yi gerektirir. @thm:fpax-bvm-zfc ve @thm:fpax-boolean-soundness gereğince $\lVert \neg \mathrm{CH} \rVert = 1$ olur. O hâlde $\lVert \mathrm{CH} \rVert = 0$ olur.
:::

::: corollary cor:fpax-cohen (CH ispatlanabilir değildir)
ZFC tutarlıysa ZFC, CH'yi ispatlamaz.
:::

::: proof
@thm:fpax-cohen için verilen ispat ZFC içinde bir ispattır ve $\mathbb{B}$ içinde $0 \ne 1$ olur. @cor:fpax-independence sonucunu kullanın.
:::

Bu, @thm:cnch-independence teoreminin bir yarısıdır. Üç şey ortadan kalkmıştır: $M$, $G$ ve zorlamanın $M$ içinde tanımlanabilirliği. Üç şey kalmıştır: Δ-sistemi lemması, olası değerlerin sayılması ve yalnızca sonlu sayıda yeri gören koşullar. Cohen teoreminin matematiği bunlardır ve @fig:fpax-cohen-map bunların birbirine nasıl bağlandığını gösterir.

::: figure fig:fpax-cohen-map {fig=f9-fpax-cohen-map width=0.95}
İspatın lemmaları ve bulundukları kısımlar. Sol sütun, Δ-sistemi lemmasından başlayarak kardinaller için olan zincirdir. “aksiyomlar” ve “sağlamlık” kutuları mantıktır ve bu mantık diğer her cümle için aynıdır.
:::

## Lean 3'teki projenin bir haritası

Han ve van Doorn [@han2020] bu ispatı Lean 3'te biçimselleştirdi. Flypitch adlı projelerinin herkese açık deposunu [@flypitch2024] 25 Aralık 2026'da okuduk. Deponun `src` klasöründe 22 499 satırlık 31 dosya vardır. Tablo, bu bölümün adımlarına ait dosyaların adlarını verir.

| dosyalar | satır | içerik | bu ciltteki yeri |
|---|---|---|---|
| `fol`, `zfc`, `zfc_expanded` | 3779 | formüller, türetimler, aksiyomlar | Kısım 12.3 |
| `pSet_ordinal` | 1391 | ağaç olarak ordinaller | Kısım 12.2 |
| `bfol` | 1238 | değerlerle sağlamlık | @thm:fpax-boolean-soundness |
| `bvm`, `bvm_extras`, `bvm_extras2` | 6015 | adlar, değerleri, aksiyomlar | Kısım 12.4 ve 12.5 |
| `regular_open_algebra`, `cantor_space` | 1168 | cebir ve ccc özelliği | @lem:fpax-ccc |
| `set_theory` | 713 | Δ-sistemi lemması | @lem:cnch-delta-system |
| `forcing` | 567 | $\omega_2$ farklı gerçek sayı, $\neg$CH | @thm:fpax-cohen |
| `collapse`, `forcing_CH` | 1561 | CH için ikinci bir cebir | Kısım 6.6 |
| `summary` | 96 | son önerme | @def:fpax-independence-statement |

Teoremi içeren dosya, küçük dosyalardan biridir. İşin büyük kısmı adların modelindedir: “$x$ bir fonksiyondur” gibi önermelerin değerleri için 6000'den fazla satır vardır.

Öbür yarı, yani “ZFC, $\neg$CH'yi ispatlamaz” için proje $\mathbf{L}$'yi kullanmaz. $\omega_1$'den $\mathcal{P}(\omega)$'ya giden sayılabilir kısmi fonksiyonlar için ikinci bir cebir alır ve CH'nin değerinin $1$ olduğunu gösterir. Kısım 6.6 aynı şeyi bir $M[G]$ modeliyle yapar.

::: check chk:fpax-cohen
1. @thm:fpax-cohen için verilen ispatta, beş sütunlu $2^{\omega_2 \times 5}$ uzayı alınsaydı akıl yürütme nerede dururdu?
2. “$\check{0} \in c_\alpha$ veya $\check{0} \in c_\beta$” cümlesinin değeri nedir? Bu değerin içinde $x(\alpha, 0) = 0$ olan bir tablo var mıdır?
3. $\mathbf{V}$ içinde $2^{\aleph_0} = \aleph_5$ olduğunu varsayın. $\mathbf{V}^{\mathbb{B}}$ içindeki $2^{\aleph_0}$ hakkında ne biliyoruz?
4. Bu kısmın hangi lemması $\operatorname{Fn}(\omega, \omega_1)$ kısmi sıralı kümesi için geçerli değildir ve bu kümenin tamlaması için “$\check{\omega}_1$ sayılabilirdir” cümlesinin değeri nedir?
:::
