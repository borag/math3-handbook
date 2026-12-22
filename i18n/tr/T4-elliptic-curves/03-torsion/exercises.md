---
title: Alıştırmalar
source: content/T4-elliptic-curves/03-torsion/exercises.md
source_hash: "61ebf1e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tors-order-two-x3-4x {level=1}
$\mathbb{Q}$ üzerinde $y^2 = x^3 - 4x$ eğrisinin mertebesi 2 olan noktalarını bulun. $E(\mathbb{Q})[2]$, $E[2]$'nin tamamı mıdır?
:::

::: exercise exr:tors-two-three-finite {level=1}
$(2, 3)$, $y^2 = x^3 + 1$ eğrisinin sonlu mertebeli bir noktası mıdır? $P = (2, 3)$ için $2P$ ve $3P$'yi hesaplayın ve noktanın mertebesini verin.
:::

::: exercise exr:tors-delta-x3-8 {level=1}
$y^2 = x^3 + 8$ için $\Delta$'yı hesaplayın. Bu denklemin kötü indirgemesi hangi asallarda vardır? Denklem 2'de ve 3'te minimal midir ve eğrinin orada kötü indirgemesi var mıdır?
:::

::: exercise exr:tors-lean-bound {level=1 lean=true}
$y^2 = x^3 + 1$ için @thm:tors-nagell-lutz sınırı $y^2 \mid 4 \cdot 0^3 + 27 \cdot 1^2$ biçimindedir. Lean'de $3^2 \mid 4 \cdot 0^3 + 27 \cdot 1^2$ önermesini $\mathbb{N}$ üzerinde ve $\mathbb{Z}$ üzerinde `decide` ile ispatlayın. Sonra yine `decide` ile $0 < y \leq 27$ ve $y^2 \mid 27$ koşullarını sağlayan $y$ değerlerinin 1 ve 3'ten ibaret olduğunu ispatlayın.
:::

::: exercise exr:tors-x3-minus-2 {level=2}
@thm:tors-nagell-lutz ile $y^2 = x^3 - 2$ eğrisinin burulma alt grubunun aşikâr olduğunu gösterin. Buradan $(3, 5)$ noktasının sonsuz mertebeli olduğunu çıkarın. Sonucu @thm:tors-reduction-injective ile $p = 5$ ve $p = 7$ için kontrol edin.
:::

::: exercise exr:tors-x3-plus-4 {level=2}
$y^2 = x^3 + 4$ eğrisinin burulma alt grubunu $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde nokta sayarak bulun. $p = 3$ neden kullanılamaz? $\#\tilde{E}(\mathbb{F}_3)$ yanlış olarak neyi düşündürürdü?
:::

::: exercise exr:tors-psi3-general {level=2}
$K$, içinde $2 \neq 0$ ve $3 \neq 0$ olan bir cisim olsun ve $E : y^2 = f(x) = x^3 + ax + b$, $K$ üzerinde bir eliptik eğri olsun. (a) $\psi_3' = 12f$ olduğunu gösterin. (b) Buradan $\psi_3$'ün $\overline{K}$ içinde dört farklı kökü olduğunu çıkarın. (c) Buradan $E$'nin $\overline{K}$ üzerinde mertebesi 3 olan tam sekiz noktası olduğunu çıkarın.
:::

::: exercise exr:tors-37a {level=2}
37a, yani $y^2 + y = x^3 - x$ eğrisinin burulma alt grubunu bulun. (a) Kısa biçimi $Y^2 = X^3 - 16X + 16$'yı ve @thm:tors-reduction-injective teoremini $p = 3, 5, 7$ için kullanın. (b) 37a'nın 2'de iyi indirgemesi olduğu hâlde (a) neden $p = 2$'yi kullanamaz? (c) Sınırı, teoremin uzun denklemler için alıntılanan biçimiyle $p = 2$ ve $p = 3$ için yeniden hesaplayın.
:::

::: exercise exr:tors-x3-plus-4x {level=2}
$y^2 = x^3 + 4x$ eğrisinin bütün burulma noktalarını @alg:tors-nagell-lutz ile bulun ve burulma grubunun mertebesi 4 olan devirli bir grup olduğunu gösterin.
:::

::: exercise exr:tors-order-five {level=2}
Tate normal biçimi $E(1, 1)$, $y^2 - y = x^3 - x^2$ eğrisidir. Diskriminantını ve $P = (0, 0)$ noktasının katlarını hesaplayın ve @prop:tors-tate-normal-form önermesinin öngördüğü gibi $P$'nin mertebesinin 5 olduğunu kontrol edin.
:::

::: exercise exr:tors-mordell-table {level=2 compute=true}
$1 \leq |k| \leq 100$ için $y^2 = x^3 + k$ eğrisinin $E(\mathbb{Q})_{\mathrm{tors}}$ grubunu @alg:tors-nagell-lutz ile hesaplayın. Hangi $k$ değerleri için mertebesi 3 olan bir nokta vardır? Cevabı @prop:tors-order-three-flex ile açıklayın.
:::

::: exercise exr:tors-levels {level=3}
$p$ bir asal olsun ve @thm:tors-filtration teoremindeki gibi bir eğri için $P \in E(p)$ noktasının seviyesi $k \geq 1$ olsun. (a) Teoremin 2. maddesini kullanarak her $n \geq 1$ için $nP \neq O$ olduğunu ve $nP$'nin seviyesinin $k + v_p(n)$ olduğunu gösterin. (b) Buradan teoremin 3. maddesini yeniden çıkarın. (c) (a)'yı @fig:tors-filtration ile karşılaştırarak kontrol edin.
:::

::: exercise exr:tors-filtration-proof {level=3}
@thm:tors-filtration teoreminin ispatındaki iki adımı doldurun. (a) $(t_1, s_1)$ noktasındaki teğet eğimini @eq:tors-ts-curve eşitliğinden türetin ve $t_1 = t_2$ ve $s_1 = s_2$ iken bunun $V/U$'ya eşit olduğunu kontrol edin. (b) $\mathbb{Z}_{(p)}$, $v_p(r) \geq 0$ olan $r$ rasyonel sayılarının halkası olsun. $P \mapsto t(P)$ dönüşümünün birebir bir $E(p^k)/E(p^{5k}) \to p^k\mathbb{Z}_{(p)}/p^{5k}\mathbb{Z}_{(p)}$ homomorfizması doğurduğunu gösterin. (c) Buradan $E(p^k)/E(p^{k+1})$ grubunun $\mathbb{Z}/p\mathbb{Z}$'nin bir alt grubuna izomorf olduğunu çıkarın.
:::

::: exercise exr:tors-reduction-proof {level=3}
$E : y^2 = x^3 + ax + b$ olsun; burada $a, b \in \mathbb{Z}$ ve $p \nmid 2(4a^3 + 27b^2)$. (a) $\tilde{P}$ noktasının $(X, Y, Z)$ üçlüsünün seçimine bağlı olmadığını ve $\tilde{E}$ üzerinde bulunduğunu gösterin. (b) $E$'nin $\overline{\mathbb{Q}}$ üzerindeki mertebesi 2 olan üç noktası rasyonel ise, @thm:tors-filtration teoremini kullanmadan, bunların indirgemelerinin mertebesi 2 olan farklı noktalar olduğunu gösterin.
:::

::: exercise exr:tors-order-nonzero-y {level=3}
(a) $y^2 = x^3 + ax + b$ kısa biçiminde, mertebesi $n \geq 3$ olan bir noktanın $y \neq 0$ koşulunu sağladığını gösterin. (b) $y^2 - xy - 4y = x^3 - 4x^2$ eğrisinde $(4, 0)$ noktasının mertebesinin 7 olduğunu gösterin; böylece (a) uzun biçimlerde geçersizdir. Orada $y \neq 0$ yerine hangi koordinat koşulu geçer? (c) $a, b \in \mathbb{Z}$ ve $4a^3 + 27b^2$ karesiz olsun. $O$'dan başka her burulma noktası için $y \in \{0, 1, -1\}$ olduğunu gösterin ve $y^2 = x^3 + x + 1$ eğrisinin burulma alt grubunu bulun.
:::

::: exercise exr:tors-psi-degree {level=3}
@prop:tors-division-recursion önermesinin 1. maddesini ispatlayın. Tek sayı olan $n$ için $\psi_n = q_n$, çift $n$ için $\psi_n = y\,q_n$ yazın ve @alg:tors-division algoritmasındaki özyinelemeyle $n$ üzerine tümevarım kullanın. Her adımda iki çarpımın derecelerinin aynı olduğunu ve baş katsayılarının tek sayı olan $n$ için $n$ kadar, çift $n$ için 4 kadar farklı olduğunu kontrol edin.
:::

::: exercise exr:tors-lutz {level=4 source=lutz1937}
Lutz teoremi, $v_p$'nin aynı kurallara uyan bir değerlemeye genişlediği $p$-adik sayılar cismi $\mathbb{Q}_p$ üzerinde ispatladı. (a) @lem:tors-denominators ve @thm:tors-filtration ispatlarını adım adım inceleyin ve her adımın $a, b \in \mathbb{Z}_p$ ve $E(\mathbb{Q}_p)$ noktaları için geçerli olduğunu kontrol edin. (b) Buradan $E(\mathbb{Q}_p)$ içindeki sonlu mertebeli bir noktanın $v_p(x) \geq 0$ ve $v_p(y) \geq 0$ koşullarını sağladığını çıkarın. (c) Bu sonuç, @thm:tors-nagell-lutz teoremindeki tam sayı olma sonucunu neden her seferinde bir asal için verir?
:::

::: exercise exr:tors-mazur-list {level=4 source=mazur1977}
@thm:tors-mazur teoremini kabul edin. (a) Mertebesi 4 ve 3 olan rasyonel noktaları bulunan bir eğrinin burulma alt grubunun $\mathbb{Z}/12\mathbb{Z}$ olduğunu gösterin. (b) $E[2]$'nin tamamı rasyonel olan ve mertebesi 3 olan bir noktası bulunan bir eğrinin burulma alt grubunun $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$ olduğunu gösterin. (c) Burulma alt grubunun en çok 16 noktası olduğunu ve mertebesinin, 4, 8 ve 12 mertebeleri dışında, grubu belirlediğini gösterin.
:::
