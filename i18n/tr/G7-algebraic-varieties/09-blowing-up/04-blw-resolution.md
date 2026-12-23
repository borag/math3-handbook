---
title: "Düzlem eğrilerinin çözülmesi"
source: content/G7-algebraic-varieties/09-blowing-up/04-blw-resolution.md
source_hash: "81c61414"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir patlatma yerel halkaya ne yapar

$y^2 = x^4$ değme düğümü bir düğüm olur ve düğüm iki pürüzsüz nokta olur. Böyle bir sürecin her zaman durduğunu göstermek için her adımda azalan bir sayıya ihtiyacımız vardır. Katlılık azalmaz: değme düğümü için de düğüm için de $2$'dir. Sayıyı yerel halkada buluruz.

$f \in k[x, y]$'nin orijindeki katlılığı $m \ge 1$ olsun ve $x = 0$, $f$'nin oradaki bir teğet doğrusu olmasın. Bunu doğrusal bir koordinat değişikliğiyle sağlayabiliriz ve patlatma koordinatlara bağlı değildir (@prop:blw-local). Şöyle olsun:
$$ R = k[x, y]_{(x, y)} , \qquad \mathcal{O} = R/(f) , \qquad \mathcal{O}_1 = \mathcal{O}[y_1] \subseteq \mathcal{O}[1/x] , \quad y_1 = y/x . $$
Burada $x$, $f$'yi bölmez, dolayısıyla $x$, $\mathcal{O}$'da bir sıfır bölen değildir ve $\mathcal{O} \subseteq \mathcal{O}[1/x]$'tir. $\mathfrak{m}$, $\mathcal{O}$'nun maksimal ideali olsun. Birinci haritada koordinatları $(0, c)$ olan bir $q$ noktası için
$$ \mathcal{O}_q = k[x, y_1]_{(x, y_1 - c)}/(f_1) $$
$f_1$ öz dönüşüğünün $q$'daki yerel halkası olsun.

::: lemma lem:blw-ring (Öz dönüşüğün halkası) {lean="none: Mathlib has no local ring of a plane curve at a point with the ring of its strict transform, so these dimensions have no statement there"}
1. $\mathcal{O}$ üzerindeki $\mathcal{O}_1$ modülünü $1, y_1, \dots, y_1^{m - 1}$ üretir.
2. Öz dönüşüğün orijinin üzerindeki bütün noktaları birinci haritadadır. $\mathcal{O}_1$'in maksimal ideallerindeki yerelleştirmeleri, bu $q$ noktalarının $\mathcal{O}_q$ halkalarıdır.
3. $\dim_k \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$ ve $\dim_k \mathcal{O}_1/x\mathcal{O}_1 = m$'dir.
4. $t \in \mathcal{O}$ bir sıfır bölen olmasın. O zaman $\dim_k \mathcal{O}/t\mathcal{O} = \dim_k \mathcal{O}_1/t\mathcal{O}_1 = \sum_q \dim_k \mathcal{O}_q/t\mathcal{O}_q$'dur.
:::

::: proof
*Madde 1.* $f$'nin bütün terimlerinin derecesi en az $m$'dir. Demek ki $a_j \in k[x, y]$ ile $f = \sum_{j = 0}^m a_jx^{m - j}y^j$'dir ve $a_m(0, 0)$, $f_m$'deki $y^m$'nin katsayısıdır. $x$, $f_m$'yi bölmediğinden bu $0$ değildir. Demek ki $a_m$, $R$'nin bir tersinir elemanıdır. $x^m$'ye böler ve $\mathcal{O}[1/x]$'te $\sum_j a_jy_1^j = 0$ elde ederiz. O hâlde $y_1^m$, $y_1$'in daha küçük kuvvetlerinin bir doğrusal bileşimidir ve tümevarımla daha büyük bütün kuvvetler de öyledir.

*Madde 2.* $E$'nin birinci haritanın dışındaki noktası, bir teğet doğru olmayan $x = 0$'a aittir. $A = k[x, y_1]/(f_1)$ olsun. $x$ asal elemanı $f_1$'i bölmez, dolayısıyla $A \subseteq A[1/x]$ ve $A[1/x] = (k[x, y]/(f))[1/x]$'tir. $S \subseteq k[x, y]$, $s(0, 0) \ne 0$ olan polinomların kümesi olsun. Buradan $\mathcal{O}_1 = S^{-1}A$ çıkar. Madde 1 gereğince $\mathcal{O}_1$ halkası $\mathcal{O}$ üzerinde sonludur, dolayısıyla $\mathcal{O}_1$'in her $M$ maksimal ideali $\mathfrak{m}$'yi içerir. O hâlde $M \cap A$ asal ideali $x$'i ve ayrıca $f_1(0, y_1) = f_m(1, y_1)$'i içerir. Demek ki öz dönüşüğün bir $q = (0, c)$ noktasının maksimal idealidir. Tersine, $S$'nin elemanları böyle $q$ noktalarında sıfır olmaz. Demek ki her $q$, $\mathcal{O}_1$'in bir maksimal idealini verir ve oradaki yerelleştirme $\mathcal{O}_q$'dur.

*Madde 3.* $\mathfrak{m}^{m - 1}$ idealini, $j \le m - 1$ olan $x^{m - 1 - j}y^j = x^{m - 1}y_1^j$ elemanları üretir. Madde 1 gereğince
$$ \mathfrak{m}^{m - 1} = x^{m - 1}\mathcal{O}_1 . $$ {#eq:blw-conductor}
$f$'nin, derecesi $m$'den küçük terimi olmadığından $\mathcal{O}/\mathfrak{m}^{m - 1}$ halkasının tabanı, derecesi en çok $m - 2$ olan tek terimlilerdir, dolayısıyla boyutu $m(m - 1)/2$'dir. $\mathcal{O}_1/x\mathcal{O}_1 = k[y_1]/(f_m(1, y_1))$ bölüm halkasının boyutu $m$'dir. $x$ ile çarpma $\mathcal{O}_1$ üzerinde birebirdir, dolayısıyla $\dim \mathcal{O}_1/x^{m - 1}\mathcal{O}_1 = m(m - 1)$'dir. İki boyutu birbirinden çıkarır ve $\dim \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$ elde ederiz.

*Madde 4.* Hem $t\mathcal{O}_1 \subseteq \mathcal{O}_1$ hem de $\mathcal{O} \subseteq \mathcal{O}_1$, $t\mathcal{O}$'yu içerir. $t$ ile çarpma $\mathcal{O}_1/\mathcal{O} \cong t\mathcal{O}_1/t\mathcal{O}$ verir. Demek ki bu iki bölüm uzayının boyutu aynıdır ve sonludur. $\mathcal{O}/t\mathcal{O}$ halkasının boyutu sonludur (@prop:bzt-finite) ve $\dim \mathcal{O}_1/t\mathcal{O}$'yu iki yolla hesaplarız:
$$ \dim \mathcal{O}_1/t\mathcal{O}_1 + \dim t\mathcal{O}_1/t\mathcal{O} = \dim \mathcal{O}_1/\mathcal{O} + \dim \mathcal{O}/t\mathcal{O} . $$
Bu, birinci eşitliği verir. İkincisi, sonlu bir cebirin yerel halkalarına ayrışmasıdır (A7, @thm:nart-structure).
:::

## Azalan sayı

Şimdi $f$'nin katlı çarpanı olmasın. $g_1, \dots, g_s$, $f$'nin orijinde sıfır olan indirgenemez çarpanları, $C_1, \dots, C_s$ de denklemleri bunlar olan eğriler olsun. $\mathcal{O}$'nun tam kesirler halkası $Q = k(C_1) \times \cdots \times k(C_s)$'dir. $\mathcal{O}'$, $\mathcal{O}$'nun $Q$ içindeki [[integral-closure|tam kapanışı]] olsun.

::: definition def:blw-delta ($\delta$ sayısı)
$\mathcal{O}$, katlı çarpanı olmayan bir düzlem eğrisinin $p$'deki yerel halkası olsun. $\delta(p) = \dim_k \mathcal{O}'/\mathcal{O}$ koyarız.
:::

::: lean def:blw-delta
:::

Sayı yalnızca $\mathcal{O}$ halkasına bağlıdır. $p$ pürüzsüz bir nokta ise $\mathcal{O}$ bir ayrık değerleme halkasıdır (@thm:pcrv-dvr) ve $\delta(p) = 0$'dır.

::: lemma lem:blw-delta-finite (Sayı sonludur) {lean="none: Mathlib has the finiteness of the integral closure only for some classes of rings, not for the local ring of a plane curve at a point"}
$\mathcal{O}$ üzerindeki $\mathcal{O}'$ modülü sonlu üreteçlidir ve $\delta(p)$ sonludur.
:::

::: proof
$\mathcal{O}'$ halkası, $R/(g_i)$ halkalarının $k(C_i)$ cisimleri içindeki tam kapanışlarının çarpımıdır. Demek ki birinci iddia için $f$'yi indirgenemez alabiliriz. $f_x$ ve $f_y$ türevlerinin ikisi birden $0$ değildir, çünkü aksi hâlde $f$, $\ell = \operatorname{char} k > 0$ ile $x^\ell$ ve $y^\ell$'nin bir polinomudur ve o zaman bir $\ell$. kuvvettir. $t \in k$ ile $x' = x + ty$ koyun. Sonlu sayıda $t$ dışında hepsi için $g(x', y) = f(x' - ty, y)$ polinomunun $y$'ye göre başkatsayısı sabittir ve $y$'ye göre türevi $f_y - tf_x$, $0$ değildir. Böyle bir $t$ için $y$ elemanı $k[x']$ üzerinde tamdır ve $k(C)$, $k(x')$'nün sonlu ve ayrılabilir bir genişlemesidir. Demek ki $k[x']$'nün $k(C)$ içindeki $B$ tam kapanışı sonlu bir $k[x']$-modülüdür (A7, @thm:intx-finite-closure). $k[C]$'yi içerir ve onun tam kapanışıdır. Yerelleştirme iddiayı verir (A7, @prop:intx-normal-local).

Şimdi $f$'nin yine $s$ çarpanı olsun. $\mathcal{O}'$'nu sonlu sayıda eleman üretir, dolayısıyla bunların ortak bir paydası vardır: $h\mathcal{O}' \subseteq \mathcal{O}$ olan ve sıfır bölen olmayan bir $h \in \mathcal{O}$ vardır. O zaman $\mathcal{O}' \cong h\mathcal{O}'$'dur ve
$$ \dim \mathcal{O}'/\mathcal{O} = \dim h\mathcal{O}'/h\mathcal{O} \le \dim \mathcal{O}/h\mathcal{O} < \infty . $$
:::

::: proposition prop:blw-delta (Bir patlatma $\delta$'yı azaltır) {lean="none: Mathlib has no strict transform of a plane curve with the delta invariants of its points, so this formula has no statement there"}
$p$, katlı çarpanı olmayan bir düzlem eğrisi üzerinde katlılığı $m$ olan bir nokta olsun. O zaman
$$ \delta(p) = \frac{m(m - 1)}{2} + \sum_q \delta(q) , $$ {#eq:blw-delta}
olur; burada $q$, öz dönüşüğün $p$'nin üzerindeki noktalarını dolaşır. Özel olarak $\delta(p) = 0$ ancak ve ancak $p$ pürüzsüz bir nokta ise geçerlidir.
:::

::: proof
@lem:blw-ring lemmasının koordinatlarını kullanırız. $Q$'nun $y_1$ elemanı $\mathcal{O}$ üzerinde tamdır, dolayısıyla $\mathcal{O} \subseteq \mathcal{O}_1 \subseteq \mathcal{O}'$'dur. Birinci adımın boyutu $m(m - 1)/2$'dir. $\mathcal{O}'/\mathcal{O}_1$ bölüm uzayı sonlu boyutlu bir $\mathcal{O}_1$-modülüdür, dolayısıyla $\mathcal{O}_1$'in maksimal ideallerindeki yerelleştirmelerinin doğrudan toplamıdır. $q$ bu noktalardan biri olsun. $Q$'nun $q$'daki yerelleştirmesi, öz dönüşükleri $q$'yu içeren eğrilerin $k(C_i)$ çarpanlarını korur ve öteki çarpanlar $0$ olur. Demek ki $\mathcal{O}_q$'nun tam kesirler halkasıdır. $\mathcal{O}'$'nun yerelleştirmesi, $\mathcal{O}_q$'nun onun içindeki tam kapanışıdır (A7, @prop:intx-normal-local). O hâlde $q$'daki toplananın boyutu $\delta(q)$'dur. $m \ge 2$ ise $\delta(p) \ge 1$'dir.
:::

## Süreç durur

::: definition def:blw-resolution (Çözülme) {lean="none: Mathlib has no finite morphisms of projective curves and no smooth points of curves as varieties, so resolutions have no statement there"}
$C$ ve $C'$, saf boyutu $1$ olan projektif varyeteler ve $C'$ pürüzsüz olsun. Sonlu bir $\nu : C' \to C$ morfizması, $C$'nin pürüzsüz noktalarının kümesi üzerinde bir izomorfizmaysa ona $C$ **eğrinin tekilliklerinin çözülmesi** (resolution of singularities of a curve) denir.
:::

$F$, $\mathbb{P}^2$ içinde katlı çarpanı olmayan bir eğri olsun. $S_0 = \mathbb{P}^2$ ve $C^{(0)} = V(F)$ koyun. $C^{(i)} \subseteq S_i$'nin bir $p_i$ tekil noktası olduğu sürece, $S_{i + 1}$, $S_i$'nin $p_i$'deki patlatması ve $C^{(i + 1)}$, $C^{(i)}$'nin öz dönüşüğü olsun. @cor:blw-smooth-surface gereğince $S_i$'nin her noktasının, bir düzlemin açık bir alt kümesi olan bir komşuluğu vardır. Demek ki $C^{(i)}$'nin bir noktasının katlılığı ve $\delta$'sı anlamlıdır. İkisi de yalnızca $C^{(i)}$'nin o noktadaki yerel halkasına bağlıdır (@prop:pcrv-local-ring).

::: theorem thm:blw-resolution (Düzlem eğrilerinin çözülmesi) {lean="none: Mathlib has no blow-ups of plane curves and no delta invariant of their points, so the resolution of plane curves has no statement there"}
$F$, herhangi bir karakteristikteki cebirsel kapalı bir cisim üzerinde, $\mathbb{P}^2$ içinde katlı çarpanı olmayan bir eğri olsun.

1. Süreç durur: bir $N$ için $C^{(N)}$ eğrisi pürüzsüzdür.
2. $C^{(N)} \to V(F)$ dönüşümü tekilliklerin bir çözülmesidir.
3. $F$'nin her $p$ tekil noktası için $\delta(p) = \sum_q m_q(m_q - 1)/2$'dir. Burada $q$, $p$'yi ve $p$'nin üzerindeki patlatılan noktaları dolaşır ve $m_q$, eğrinin o adımda $q$'daki katlılığıdır.
:::

::: proof
*Madde 1.* $V(F)$ eğrisinin yalnızca sonlu sayıda tekil noktası vardır (@prop:pcrv-finite-singular). Bir patlatma eğriyi yalnızca $p_i$'nin üzerinde değiştirir ve yeni eğrinin orada sonlu sayıda noktası vardır. Demek ki her $C^{(i)}$'nin sonlu sayıda tekil noktası vardır. $\delta(C^{(i)})$, $\delta$'nın bunlar üzerinden toplamı olsun. @prop:blw-delta gereğince
$$ \delta(C^{(i + 1)}) = \delta(C^{(i)}) - \frac{m(m - 1)}{2} , \qquad m = m_{p_i}(C^{(i)}) \ge 2 . $$
Demek ki toplam en az $1$ azalır ve süreç en çok $\delta(V(F))$ adımdan sonra durur.

*Madde 2.* $C^{(N)}$ varyetesi $S_N$ projektif varyetesi içinde kapalıdır, pürüzsüzdür ve saf boyutu $1$'dir. Her adımın eğri üzerindeki lifleri sonludur, dolayısıyla $V(F)$'ye giden dönüşümün lifleri sonludur. O hâlde sonlu bir morfizmadır (@prop:vdim-finite-fibres). Yalnızca $F$'nin tekil noktalarının üzerindeki noktaları patlatırız ve geri kalanı @eq:blw-outside'dır.

*Madde 3.* @eq:blw-delta eşitliğini tekrar tekrar uygulayın. Sonunda bütün $\delta(q)$'lar $0$'dır.
:::

$F$ indirgenemezse $C^{(N)}$, fonksiyon cismi $V(F)$'ninkiyle aynı olan, indirgenemez ve pürüzsüz bir projektif eğridir. Demek ki @thm:cdiv-model teoremindeki pürüzsüz projektif modeldir ve onu geometriyle bulmuş olduk. Birkaç bileşeni olan bir eğri için çözülme, bileşenlerin modellerinden oluşur. Bunlar kesişmez, çünkü ortak bir nokta tekildir.

## Çift katlı noktalar

::: proposition prop:blw-double ($A_n$ tipi $A_{n - 2}$ olur) {lean="none: Mathlib has no strict transforms of plane curves and no types A_n of double points, so this statement is not there"}
$\operatorname{char} k \ne 2$ olsun ve $p$, bir düzlem eğrisinin $A_n$ tipinde bir noktası olsun. $p$'nin üzerinde öz dönüşüğün, $n = 1$ ise iki noktası, $n \ge 2$ ise tek bir noktası vardır. $n \le 2$ ise bu noktalar pürüzsüzdür. $n \ge 3$ ise noktanın tipi $A_{n - 2}$'dir. $\delta(p)$ sayısı $(n + 1)/2$'nin tam kısmıdır ve bu, $p$'nin üzerindeki patlatmaların sayısıdır da.
:::

::: proof
$p$ orijin olsun. Doğrusal bir değişiklikten sonra $f$'nin $c \ne 0$ olan bir $cy^2$ terimi vardır. @lem:pcrv-square gereğince $a(0) = 0$ ve $f_y(x, a) = 0$ olan bir $a$ kuvvet serisi vardır ve bir $e$ tersinir elemanıyla
$$ f(x, a + u) = g(x) + e(x, u)u^2 , \qquad \operatorname{ord} g = n + 1 , $$
olur. $a = xa_1$ ve $u = xu_1$ yazın ve $x^2$'ye bölün:
$$ f_1(x, a_1 + u_1) = \frac{g(x)}{x^2} + e(x, xu_1)u_1^2 . $$ {#eq:blw-double}
$x = 0$ için sağ taraf $g_2 + e(0, 0)u_1^2$'dir; burada $g_2$, $g$'deki $x^2$'nin katsayısıdır. $n = 1$ ise $g_2 \ne 0$'dır. İki farklı sıfır vardır ve @prop:blw-strict gereğince bunlar iki pürüzsüz nokta verir. $n \ge 2$ ise yalnızca $u_1 = 0$ olan $q$ noktası vardır. $n = 2$ ise $g/x^2$'nin mertebesi $1$'dir ve $q$ pürüzsüzdür. $n \ge 3$ ise $q$'nun katlılığı $2$'dir. $x^2f_1(x, y_1) = f(x, xy_1)$'in türevini alır ve $a_1$'in, $f_1$'in $y_1$'e göre türevinin bir sıfırı olduğunu görürüz. Demek ki @eq:blw-double, $f_1$'in $q$'da tam kareye tamamlanmış biçimidir ve $g/x^2$ serisinin mertebesi $n - 1$'dir. Çift katlı bir noktanın tipi bu mertebe eksi $1$'dir, dolayısıyla $A_{n - 2}$'dir. Patlattığımız bütün noktaların katlılığı $2$'dir ve bu, $\delta(p)$'yi verir.
:::

Demek ki $y^2 = x^{2r}$, @fig:blw-a-series içindeki gibi, $r$ patlatma gerektirir.

::: figure fig:blw-a-series {fig=g7-blw-a-series width=0.95}
$A_5$ tipinde bir noktası olan $y^2 = x^6$ eğrisi, $A_3$ tipindeki $y_1^2 = x^4$ öz dönüşüğü, bir sonraki, $A_1$ tipindeki $y_2^2 = x^2$ ve iki pürüzsüz noktası olan sonuncusu. Her adımda iki dal, değme mertebesinde bir birlik ayrılır.
:::

::: example ex:blw-e8 (Üç katlı bir nokta)
$y^3 = x^5$ eğrisinin orijinde, biricik teğet doğrusu $y = 0$ olan üç katlı bir noktası vardır. $f_1 = y_1^3 - x^2$ elde ederiz; bu, sivri noktalı bir eğridir ve $x = 0$ teğet doğrusu $E$'dir. Yine, şimdi $x = x_1y_1$ ile, patlatırız. Sonuç, pürüzsüz olan $y_1 = x_1^2$'dir. Demek ki $\delta = 3 + 1 = 4$'tür. Tam kapanış aynı sayıyı verir. $x = t^3$ ve $y = t^5$ ile halkayı $t^3$ ve $t^5$ üretir. Ortaya çıkmayan üsler $1, 2, 4, 7$'dir, yani dört tanedir.
:::

::: check chk:blw-resolution
1. $y^2 = x^3$'ün orijini için $\delta$'yı @eq:blw-delta eşitliğinden bulun ve $k[t^2, t^3]$ halkasıyla karşılaştırın.
2. Adi bir $m$ katlı nokta için $\delta$ nedir?
3. @lem:blw-ring lemmasında $x = 0$ neden bir teğet doğru olmamalıdır? $f = x$'e bakın.
:::
