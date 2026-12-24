---
title: Üreteçler
source: content/G17-geometric-group-theory/10-mapping-class-groups/05-mcgs-generators.md
source_hash: "776c1b7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T_a$ ve $T_b$ matrisleri $\mathrm{SL}(2, \mathbb{Z})$ grubunu üretir. Gerçekten de $S = (T_aT_bT_a)^{-1}$ ve $U = ST_a$, @thm:bsth-sl2 içindeki iki üreteçtir. Her cins için sonlu sayıda burgu $\operatorname{Mod}(S_g)$ grubunu üretir. İspat, eğrilerden oluşan bağlantılı bir çizge kullanır.

::: lemma lem:mcgs-connected (Bir kez kesişen eğriler) {lean="none: not in Mathlib"}
$S$'nin cinsi $g \geq 1$ olsun. Ayırmayan eğrilerin izotopi sınıflarını köşe olarak alın ve $i(a, b) = 1$ ise $a$ ile $b$'yi bir ayrıtla birleştirin. Bu çizge bağlantılıdır.
:::

::: proof
$a$ ve $b$ sıkı olsun ve $n = i(a, b)$ noktada kesişsin. $n$ üzerinde tümevarım kullanırız. $n = 1$ için bir ayrıt vardır.

*$n = 0$.* $a$'yı bir kez ve $b$'yi bir kez kesen bir $c$ eğrisi ararız. $a$ ve $b$ izotopsa @lem:mcgs-partner kullanın. Değilse $S$'yi $a$ ve $b$ boyunca kesin. Sonuç bağlantılıysa, $a$'nın sağ tarafından $b$'nin sol tarafına ve $b$'nin sağ tarafından $a$'nın sol tarafına giden ayrık yaylar vardır. Sonucun iki parçası varsa, her parça $a$'nın bir tarafını ve $b$'nin bir tarafını içerir, çünkü eğrilerin hiçbiri ayırmaz. Her parçada bir yay alın. Her iki durumda da yaylar $c$'yi oluşturur.

*$n \geq 2$.* $x$ ve $y$, $b$ boyunca ardışık kesişme noktaları olsun ve $\beta$, $b$'nin bunlar arasındaki yayı olsun. $a$ ve $b$'ye yön verin.

$x$ ve $y$'deki işaretler eşitse, $c$ eğrisi $\beta$'dan ve $a$'nın $y$'den $x$'e giden bir yayından oluşsun; bu eğri $a$ ve $b$'den biraz uzağa itilmiş olsun. O zaman $c$, $a$'yı bir kez keser, dolayısıyla $c$ ayırmaz ve $i(a, c) = 1$ olur. $b$'yi ise en çok $n - 1$ kez keser. Tümevarımla $c$, $b$'ye bağlıdır.

İşaretler zıtsa, $\beta$ yayı $a$'dan ayrılır ve aynı tarafta geri gelir. $x, y$ noktaları $a$'yı iki yaya, $\alpha_1, \alpha_2$ yaylarına böler. $c_j$ eğrisi $\beta$ ve $\alpha_j$'den oluşsun ve $a$'nın bu tarafına itilmiş olsun. O zaman $c_j$, $a$'dan ayrıktır ve $b$'yi en çok $n - 2$ kez keser. Uygun yönlerle, $c_1$ ve $c_2$'nin kapalı $S_g$ yüzeyinin homolojisindeki sınıflarının toplamı $a \neq 0$ olur. Demek ki bunlardan biri $0$ değildir ve bu $c_j$ ayırmaz. $n = 0$ durumu gereğince $a$'ya, tümevarımla da $b$'ye bağlıdır.
:::

Bir yüzeyden diğerine geçmek için ispatlamadığımız bir teoreme ihtiyacımız var [@farbmargalit2012]. Madde 1 Birman'a aittir [@birman1969].

::: theorem thm:mcgs-birman (Birman tam dizileri, ispatsız) {lean="none: not in Mathlib"}
1. $S \setminus P$'nin Euler karakteristiği negatif olsun ve $x \in S \setminus (\partial S \cup P)$ olsun. $S^x$, ek işaretli nokta $x$ ile birlikte $S$ olsun. O zaman $x$'i unutan $\operatorname{PMod}(S^x) \to \operatorname{PMod}(S)$ dönüşümü örtendir ve çekirdeği $\pi_1(S \setminus P, x)$ grubuna izomorftur. Basit bir $\gamma$ ilmeği $T_{\gamma_1}T_{\gamma_2}^{-1}$ elemanına ya da onun tersine gider; burada $\gamma_1, \gamma_2$, $\gamma$ çevresindeki ince bir dairesel halkanın iki sınır eğrisidir.
2. $d$, $\partial S$'nin bir çemberi olsun ve $S^\circ$, $d$'ye bir işaretli noktalı bir disk yapıştırılmış $S$ olsun. O zaman $\operatorname{PMod}(S) \to \operatorname{PMod}(S^\circ)$ örtendir ve çekirdeği, $d$'ye paralel bir eğri etrafındaki burgu tarafından üretilir.
:::

Formülü gözünüzde canlandırabilirsiniz: $x$'i $\gamma$ boyunca bir tur itin ve itme, dairesel halkanın kenarlarına doğru sönsün. O zaman halkanın iki yarısı zıt yönlerde burulur.

::: theorem thm:mcgs-dehn-lickorish (Dehn, Lickorish) {lean="none: not in Mathlib"}
$g \geq 1$ ve $n \geq 0$ için $\operatorname{PMod}(S_{g,n})$ grubu, ayırmayan eğriler etrafındaki sonlu sayıda Dehn burgusu tarafından üretilir. Özel olarak $\operatorname{Mod}(S_g)$ sonlu üreteçlidir.
:::

::: proof
*Başlangıç.* $(g, n) = (1, 0)$ ve $(1, 1)$ için grup, @thm:mcgs-torus gereğince $\mathrm{SL}(2, \mathbb{Z})$ grubudur ve $T_a, T_b$ onu üretir.

*$n$'den $n + 1$'e.* İddia $(g, n) \neq (1, 0)$ için geçerli olsun; böylece $2 - 2g - n$ Euler karakteristiği negatiftir. Üreteçlerin eğrilerini yeni $x$ noktasından uzakta seçebiliriz, dolayısıyla burguları $S_{g,n+1}$'e yükselir. Geriye $\pi_1(S_g \setminus P, x)$ çekirdeğini üretmek kalır. Bu grup, $S_g$'yi ayırmayan basit $\alpha_1, \beta_1, \dots, \alpha_g, \beta_g$ ilmekleri ve işaretli noktaların çevresindeki basit $\delta_j$ ilmekleri tarafından üretilir. $\delta_j$'nin yerine $\alpha_1\delta_j$ için basit bir ilmek koyarız. Bu ilmek $S_g$'de $\alpha_1$'in sınıfındadır, dolayısıyla o da ayırmaz. Bu ilmeklerin her biri, @thm:mcgs-birman gereğince, aynı sınıftan eğriler etrafındaki iki burgunun bir çarpımına gider.

*$g - 1$'den $g$'ye, $n = 0$ ve $g \geq 2$ ile.* $a, b$ eğrileri $S_g$'de bir kez kesişsin. $a$ boyunca kesin ve $S'$ sonuç olsun; cinsi $g - 1$'dir ve iki sınır çemberi vardır. Bunlara işaretli noktalı diskler yapıştırırsak $S_{g-1,2}$ elde ederiz. Tümevarım ve iki kez kullanılan @thm:mcgs-birman Madde 2 gereğince, sonlu sayıda burgu $\operatorname{PMod}(S')$ grubunu üretir: $S'$'yü ayırmayan eğriler etrafındaki burgular ve iki çember etrafındaki burgular. Çemberleri yeniden yapıştırırsak son ikisi $T_a$ olur. $G_0 \subseteq \operatorname{Mod}(S_g)$, bütün bu burguların görüntüleri ve $T_b$ tarafından üretilsin.

$f(a) = a$ olan ve $a$'nın yönünü koruyan bir $f$ sınıfı, $a$'yı noktasal olarak sabit bırakacak biçimde kaydırılabilir. O zaman $a$'nın taraflarını korur ve $\operatorname{PMod}(S')$ grubundan gelir, dolayısıyla $f \in G_0$ olur. $(T_aT_bT_a)^2 \in G_0$ elemanı $a$'nın yönünü ters çevirir. Demek ki $G_0$, $f(a) = a$ olan her $f$'yi içerir.

Şimdi $f \in \operatorname{Mod}(S_g)$ olsun. @lem:mcgs-connected gereğince $a = v_0, v_1, \dots, v_m = f(a)$ eğrileri vardır ve $i(v_{j}, v_{j+1}) = 1$ olur. Bir $h_j \in G_0$ için $v_j = h_j(a)$ olduğunu tümevarımla gösterelim. $h_j^{-1}(v_{j+1})$ eğrisi $a$'yı bir kez keser. @prop:mcgs-change gereğince $\varphi(a) = a$ ve $\varphi(b) = h_j^{-1}(v_{j+1})$ olan bir $\varphi$ vardır ve $\varphi \in G_0$ olur. @prop:mcgs-braid-relation gereğince $v_{j+1} = h_j\varphi(b) = h_j\varphi T_aT_b(a)$ olur, bu yüzden $h_{j+1} = h_j\varphi T_aT_b$ alın. Sonunda $h_m^{-1}f$, $a$'yı korur, dolayısıyla $G_0$'dadır ve $f$ de öyledir.
:::

Dehn, grubu üreten sonlu bir burgu kümesi buldu [@dehn1938], Lickorish ise $3g - 1$ elemanlı bir küme buldu [@lickorish1964]. Humphries, @fig:mcgs-chain içindeki $2g + 1$ burgunun yeterli olduğunu ve $g \geq 2$ için daha az sayıda burgunun $\operatorname{Mod}(S_g)$ grubunu üretmediğini gösterdi [@humphries1979]. @exr:mcgs-humphries alıştırmasında Lickorish'in üreteçlerinden Humphries'in üreteçlerine geçersiniz.

::: figure fig:mcgs-chain {fig=g17-mcgs-chain width=1.0}
Humphries'in $2g + 1$ eğrisi, burada $g = 4$ için. $b_1, a_1, c_1, a_2, c_2, a_3, c_3, a_4$ zincirindeki komşular bir kez kesişir ve $b_2$, $a_2$'yi bir kez keser. Diğer bütün çiftler ayrıktır.
:::

::: check chk:mcgs-generators
1. $n$'den $n + 1$'e geçiş adımı neden $(1, 0)$'dan başlamaz ve bu neden bir kayıp değildir?
2. @lem:mcgs-connected ispatında, simit üzerinde $\frac10$ ve $\frac12$ eğimleri için hangi $c$ eğrisini elde edersiniz?
:::
