---
title: Teoremin komşuları
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/08-isop-neighbors.md
source_hash: "e203326b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda yuvarın yerini başka bir şekil, neredeyse yuvar olan bir küme ve aynı anda birkaç bölge alır.

## Yöne bağlı bir çevre

Bir kristal düz yüzlerle büyür. Yüzeyinin, alan başına, yüzün yönüne bağlı olan bir enerjisi vardır. $f$, $S^{n-1}$ birim küresi üzerinde pozitif ve sürekli bir fonksiyon olsun. $P(E) < \infty$ olan bir küme için
$$ P_f(E) = \int_{\partial^*E} f(\nu_E) \, d\mathcal{H}^{n-1} , $$ {#eq:isop-weighted}
olsun; $P(E) = \infty$ ise $P_f(E) = \infty$ olsun. Şu kümeye $f$ fonksiyonunun **Wulff şekli** (Wulff shape) denir:
$$ W = \{ x \in \mathbb{R}^n : x \cdot \nu < f(\nu) \ \text{ şu yönlerin hepsi için: } \nu \in S^{n-1} \} . $$ {#eq:isop-wulff-shape}
Bu küme $0$'ı içerir, dışbükeydir ve sınırlıdır. Açıktır, çünkü $f(\nu) - x \cdot \nu$ ifadesinin küre üzerindeki minimumu $x \in W$ için pozitiftir. $f = 1$ için birim yuvarı ve çevreyi elde ederiz.

::: theorem thm:isop-wulff (Wulff eşitsizliği)
$E \subset \mathbb{R}^n$ ölçülebilir ve $|E| < \infty$ olsun. O zaman
$$ P_f(E) \ge n \, |W|^{1/n} \, |E|^{(n-1)/n} , $$ {#eq:isop-wulff}
ve $a \in \mathbb{R}^n$ ile $r > 0$ olmak üzere $E = a + rW$ için eşitlik vardır.
:::

::: proof
*Eşitsizlik.* $P(E) < \infty$ ve $h = h_W$ olsun. Bu, doğrusal fonksiyonların bir supremumudur, küre üzerinde $h \le f$ olur ve $0 \le h(y) \le C|y|$ sağlanır. $v = 1_E * \rho_\varepsilon$ olsun. @eq:fper-structure gereğince $-\nabla v(x) = \int_{\partial^*E} \rho_\varepsilon(x - y) \, \nu_E(y) \, d\mathcal{H}^{n-1}(y)$ olur. Doğrusal bir fonksiyon integralin içine girer, bu yüzden
$$ h(-\nabla v(x)) \le \int_{\partial^*E} \rho_\varepsilon(x - y) \, h(\nu_E(y)) \, d\mathcal{H}^{n-1}(y) , \qquad \int h(-\nabla v) \, dx \le \int_{\partial^*E} h(\nu_E) \, d\mathcal{H}^{n-1} \le P_f(E) . $$ {#eq:isop-wulff-mollified}
$\chi \in C_c^1(\mathbb{R}^n)$ fonksiyonu $0 \le \chi \le 1$, $B(0, R)$ üzerinde $\chi = 1$ ve $|\nabla \chi| \le \frac2R$ koşullarını sağlasın. O zaman $h(-\nabla (\chi v)) \le h(-\nabla v) + \frac{2C}{R} v$ olur. @prop:isop-functions içinde $u = \chi v$ ve $K = W$ koyarız ve şunu elde ederiz:
$$ n |W|^{1/n} \, \lVert \chi v \rVert_{n/(n-1)} \le P_f(E) + \tfrac{2C}{R} |E| . $$
Önce $R \to \infty$, sonra da Fatou lemması ile $\varepsilon \to 0$ alalım.

*Eşitlik.* Ötelemeler $P_f$'yi korur ve $P_f(rW) = r^{n-1} P_f(W)$ olur. Bu yüzden $E = W$ olsun. $W$'nin çevresi @exr:fper-convex gereğince sonludur. $x \in \partial^*W$ olsun. O zaman $x \in \partial W$ olur, dolayısıyla bütün $\nu$ için $x \cdot \nu \le f(\nu)$ sağlanır. $x \notin W$ olduğundan, $x \cdot \nu_0 = f(\nu_0)$ olan bir $\nu_0$ vardır. Demek ki $W$, $\{ y : y \cdot \nu_0 < x \cdot \nu_0 \}$ yarı uzayının içindedir. @thm:fper-degiorgi gereğince $W$'nin $x$ noktasındaki büyütmeleri, dış normali $\nu_W(x)$ olan bir yarı uzaya yakınsar. Bu yarı uzay $\{ y : y \cdot \nu_0 \le 0 \}$ içindedir, dolayısıyla $\nu_W(x) = \nu_0$ olur. Buna göre $\partial^*W$ üzerinde $x \cdot \nu_W(x) = f(\nu_W(x))$ sağlanır. $X(x) = x$ ile Gauss-Green formülü $n |W| = P_f(W)$ verir ve bu, eşitlik hâlindeki @eq:isop-wulff ifadesidir.
:::

::: example ex:isop-wulff (Kare bir kristal)
$n = 2$ ve $f(\nu) = |\nu_1| + |\nu_2|$ olsun. Bütün $\nu$ için $x \cdot \nu < |\nu_1| + |\nu_2|$ koşulu, $|x_1| < 1$ ve $|x_2| < 1$ demektir. Buna göre $W = (-1, 1)^2$ olur, dört kenarının her birinde $f = 1$ ve $P_f(W) = 8$ olur. Aynı $4$ alanına sahip diskin yarıçapı $r = \frac{2}{\sqrt\pi}$ olur ve
$$ P_f = r \int_0^{2\pi} \big( |\cos \theta| + |\sin \theta| \big) \, d\theta = 8r = \frac{16}{\sqrt\pi} = 9.027 . $$
Bu ağırlık için kare, diskten daha iyidir.
:::

@fig:isop-wulff bu ağırlığı ve başka iki ağırlığı şekilleriyle birlikte gösterir.

::: figure fig:isop-wulff {fig=n20-isop-wulff width=0.95}
Üç ağırlık ve Wulff şekilleri. Dış eğrinin $\nu$ yönünde merkeze uzaklığı $f(\nu)$ olur. (a) $f = |\nu_1| + |\nu_2|$. (b) $f = \max(|\nu_1|, |\nu_2|)$. (c) $f = 1 + 0.3 \cos 4\theta$.
:::

(c) resminde $W$'nin dört köşesi, $f$'nin büyük olduğu yönlerde dış eğriye değmez. Normali böyle olan bir yüz o kadar pahalıdır ki kristalde bu yüz bulunmaz.

## Neredeyse bir yuvar

$0 < |E| < \infty$ olsun. $P(E)$'nin, aynı hacimli bir $B$ yuvarının çevresinden yalnızca biraz büyük olduğunu varsayalım. $E$ bir yuvara yakın mıdır? Şunları ölçeriz:
$$ \delta(E) = \frac{P(E)}{P(B)} - 1 , \qquad \alpha(E) = \inf_{x \in \mathbb{R}^n} \frac{|E \Delta (x + B)|}{|B|} . $$ {#eq:isop-deficit}
Fusco, Maggi ve Pratelli, şunu sağlayan bir $C(n)$ sabitinin var olduğunu ispatladı:
$$ \alpha(E)^2 \le C(n) \, \delta(E) \qquad \text{şu ölçülebilir kümelerin hepsi için: } E \text{, burada } 0 < |E| < \infty $$ {#eq:isop-quantitative}
[@fuscomaggipratelli2008]. İkinci bir ispat, Knothe dönüşümünün yerine optimal taşımanın Brenier dönüşümünü koyar ve $P_f$ için de işler [@figallimaggipratelli2010]. $2$ üssü en iyi üstür. Yarı eksenleri $e^s$ ve $e^{-s}$ olan elipsler bunun nedenini gösterir: küçük $s$ için $\delta \approx \frac34 s^2$ olur ve birim diskle farkın alanı $\approx 4s$ olur. @exr:isop-fuglede, diske yakın düzlem kümeleri için bu biçimde bir kestirimi Fuglede'yi izleyerek ispatlar [@fuglede1989].

## Birkaç bölge

Birbirine değen iki sabun köpüğü bir duvarı paylaşır. Bu, iki ayrı küreden daha az alan gerektirir. *Standart çift köpük* üç küresel parçadan, düzlemde ise yaylardan oluşur. Bunlar $120°$'lik açılarla buluşur, bkz. @exr:isop-double-bubble. $r_1 \le r_2$ dış parçaların yarıçapları ve $r_3$ duvarın yarıçapı ise
$$ \frac{1}{r_1} = \frac{1}{r_2} + \frac{1}{r_3} , $$ {#eq:isop-bubble-radii}
olur; duvar düzse $r_3 = \infty$ alınır. @fig:isop-bubble bunlardan ikisini gösterir.

::: figure fig:isop-bubble {fig=n20-isop-bubble width=0.8}
Düzlemde standart çift köpükler. (a) Eşit alanlar: duvar bir doğru parçasıdır. (b) Soldaki bölgenin alanı sağdakinin alanının dört katıdır. Duvar, büyük bölgenin içine doğru bükülür. Her iki resimde de iki köşedeki bütün açılar $120°$'dir.
:::

- Hutchings, Morgan, Ritoré ve Ros, $\mathbb{R}^3$ içinde verilen iki hacmi çevrelemenin ve onları birbirinden ayrı tutmanın en az alanlı yolunun standart çift köpük olduğunu ispatladı [@hutchings2002].
- Milman ve Neeman, $\mathbb{R}^n$ için ve $S^n$ küresi için, standart köpüklerin $n \ge 2$ ise iki bölge için, $n \ge 3$ ise üç bölge için ve $n \ge 4$ ise dört bölge için en iyi olduğunu ispatladı [@milmanneeman2025]. Hacimler keyfîdir.
- Düzlemde eşit alanlı sonsuz sayıda bölge için düzgün altıgenler en iyisidir. Hales bu bal peteği sanısını ispatladı: düzlemin eşit alanlı bölgelere bir bölüntüsünün çevresi, ortalama olarak, en az altıgen bölüntününki kadardır [@hales2001].

::: check chk:isop-neighbors
1. Sabit $f = 2$ ağırlığının Wulff şekli nedir ve $n = 2$ için $P_f(W)$ kaçtır?
2. @thm:isop-wulff ispatında $W$'nin dışbükey olduğu nerede kullanılır?
3. Düzlemde eşit alanlı iki bölge bir standart çift köpük oluşturuyor. @eq:isop-bubble-radii duvar hakkında ne söyler?
:::
