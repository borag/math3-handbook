---
title: Simons konisinin alanı en küçüktür
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/06-scon-simons-cone.md
source_hash: "9588c553"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 2k + 2$ olsun ve

$$ E = \{ (x, y) \in \mathbb{R}^{k+1} \times \mathbb{R}^{k+1} : \lvert x \rvert < \lvert y \rvert \} . $$ {#eq:scon-simons-set}

olsun. $E$'nin sınırına, yani $S^k \times S^k$ üzerindeki $\{ \lvert x \rvert = \lvert y \rvert \}$ konisine **Simons konisi** (Simons cone) denir. Simons 1968'de bu koninin $k = 3$ için kararlı olduğunu gösterdi. Bombieri, De Giorgi ve Giusti bir yıl sonra onun en küçük alana sahip olduğunu ispatladı [@bombieri1969]. Biz De Philippis ile Paolini'nin ispatını veriyoruz [@dephilippispaolini2009]. Bu ispat açık olarak yazılan bir vektör alanı gerektirir.

## İşaretli bir alan

Alanları karşılaştırmak için diverjans teoremini kullanırız. $\xi$, sınır üzerinde $E$'nin dış normaline eşit olan bir birim vektör alanı olsun. $\operatorname{div} \xi = 0$ ise $\xi$'nin $E$'nin sınırından geçen akısı ile bir rakipten geçen akısı aynıdır. Birinci akı alandır, ikincisi ise en çok rakibin alanı kadardır. Böyle bir alana kalibrasyon denir. Diverjansın bir işareti olması yeterlidir ve bunu elde etmek daha kolaydır.

Bir $E$ açık kümesinin sınırı üzerinde dış normale eşit olan ve $E$ içinde $\operatorname{div} \xi \le 0$ sağlayan bir $\xi$ birim vektör alanına $E$'nin bir **alt kalibrasyon**u (sub-calibration) denir. @eq:scon-simons-set ile verilen küme için, koni üzerinde $0$ olan bir fonksiyonun gradyanını alırız:

$$ f(x, y) = \frac{\lvert x \rvert^4 - \lvert y \rvert^4}{4}, \qquad \nabla f = \bigl( \lvert x \rvert^2 x, \, - \lvert y \rvert^2 y \bigr), \qquad \xi = \frac{\nabla f}{\lvert \nabla f \rvert} . $$ {#eq:scon-field}

::: lemma lem:scon-subcalibration (Alanın diverjansı) {lean="none: no tie is planned for this computation"}
$k \ge 1$ olsun. $\xi$ alanı $\mathbb{R}^{2k+2} \setminus \{0\}$ üzerinde $C^\infty$ sınıfındandır. $u = \lvert x \rvert$, $v = \lvert y \rvert$, $s = u^2 + v^2$ ve $p = u^2 v^2$ ile

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = (u^2 - v^2) \, s \, \bigl( k s^2 - 3 (k+1) p \bigr) . $$ {#eq:scon-divergence-field}

$k \ge 3$ ise $E$ içinde $\operatorname{div} \xi \le 0$ ve $\lvert x \rvert > \lvert y \rvert$ olan yerde $\operatorname{div} \xi \ge 0$ olur. $0$ dışında koni üzerinde $\xi$ alanı $E$'nin dış normalidir.
:::

::: proof
$\lvert \nabla f \rvert^2 = u^6 + v^6$ olur ve bu yalnızca $0$ noktasında $0$'dır. Bölüm kuralı şunu verir:

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = \lvert \nabla f \rvert^2 \, \Delta f - \nabla f \cdot (D^2 f) \nabla f . $$

$\lvert x \rvert^2 x$ alanının $\mathbb{R}^{k+1}$ içindeki diverjansı $(k + 3) u^2$'dir, dolayısıyla $\Delta f = (k+3)(u^2 - v^2)$. $x$'in radyal yönünde $\frac{u^4}{4}$'ün ikinci türevi $3u^2$'dir ve $\nabla f$'nin $x$ kısmı radyaldir, uzunluğu $u^3$'tür. Bu yüzden bu kısmın katkısı $3 u^2 \cdot u^6 = 3 u^8$, $y$ kısmının katkısı $-3v^8$ olur. Buradan

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = (k+3)(u^2 - v^2)(u^6 + v^6) - 3 (u^8 - v^8) . $$

Şimdi $u^6 + v^6 = s(s^2 - 3p)$ ve $u^8 - v^8 = (u^2 - v^2) s (s^2 - 2p)$ olur. $(u^2 - v^2) s$ çarpanı ortaktır ve geriye kalan $(k+3)(s^2 - 3p) - 3(s^2 - 2p) = k s^2 - 3(k+1) p$ ifadesidir.

$4p \le s^2$ olur, çünkü $s^2 - 4p = (u^2 - v^2)^2$. Dolayısıyla

$$ k s^2 - 3(k+1) p \ge \frac{k - 3}{4} \, s^2 , $$ {#eq:scon-sign}

ve bu, $k \ge 3$ için en az $0$'dır. O hâlde $\operatorname{div} \xi$ ya $u^2 - v^2$ ile aynı işaretlidir ya da $0$'dır. Koni üzerinde $\xi = \frac{1}{\sqrt{2} \, u} (x, -y)$ koniye ortogonal bir birim vektördür ve $u > v$ tarafını, yani $E$'nin dışını gösterir.
:::

::: example ex:scon-field-point (Bir noktada alan)
$k = 3$, $\lvert x \rvert = 2$ ve $\lvert y \rvert = 1$ olsun. O zaman $s = 5$, $p = 4$ ve $\lvert \nabla f \rvert^2 = 65$ olur. @eq:scon-divergence-field eşitliğinin sağ tarafı $3 \cdot 5 \cdot (75 - 48) = 405$'tir. Dolayısıyla $\operatorname{div} \xi = 405 / 65^{3/2} = 0.7728$. $\lvert x \rvert = 1$ ve $\lvert y \rvert = 2$ olan bir noktada $-0.7728$'dir.
:::

@fig:scon-field alanı çeyrek düzlemde gösterir. $k = 3$ için @eq:scon-sign ile verilen sınır $0$'dır ve bu sınıra koni üzerinde ulaşılır. $k = 2$ için parantezin içi koninin yakınında negatiftir ve alan orada yanlış işaretlidir (@exr:scon-field-fails).

::: figure fig:scon-field {fig=n20-scon-field width=0.7}
Çeyrek düzlemde $k = 3$ için $\xi$ alanı. Alan köşegen üzerinde, köşegenin üstündeki bölge olan $E$'nin dış normalidir. Gölgelendirme diverjansın büyüklüğünü gösterir: köşegenin altında pozitif, üstünde negatiftir.
:::

## Karşılaştırma

::: theorem thm:scon-simons (Bombieri, De Giorgi, Giusti) {lean="none: Mathlib has no sets of finite perimeter"}
$k \ge 3$ olsun. $E = \{ \lvert x \rvert < \lvert y \rvert \}$ kümesi $\mathbb{R}^{2k+2}$ içinde çevreyi en küçükleyen bir kümedir ve $\operatorname{sing} E = \{0\}$ olur.
:::

::: proof
$W$ sınırlı bir açık küme olsun ve $F$, $E$'den yalnızca kompakt bir $K \subset W$ kümesi içinde farklı olan ölçülebilir bir küme olsun. $P(E; W) \le P(F; W)$ olduğunu gösteririz ve $P(F; W)$'nin sonlu olduğunu varsayabiliriz. O zaman $F$'nin çevresi yerel olarak sonludur.

*$E$'nin çevresi.* $0$'dan uzakta $E$'nin sınırı pürüzsüzdür ve @prop:scon-weight gereğince her yuvardaki alanı sonludur. $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ ve aşağıdaki $\zeta_\varepsilon$ fonksiyonu için @prop:fper-lipschitz önermesini $\zeta_\varepsilon X$'e uygularız ve $\varepsilon \to 0$ alırız. $\nabla \zeta_\varepsilon$ içeren terim en çok $C \varepsilon^{n-1}$'dir. Dolayısıyla $E$'nin çevresi yerel olarak sonludur, $\lvert D 1_E \rvert$ koninin alan ölçüsüdür ve $0$ noktasının ölçüsü $0$'dır.

*Akılar.* $\eta \in C_c^\infty(W)$, $0 \le \eta \le 1$ ve $K$'nin bir komşuluğunda $\eta = 1$ olsun. Küçük $\varepsilon > 0$ için $\zeta_\varepsilon$ pürüzsüz bir fonksiyon olsun; $0 \le \zeta_\varepsilon \le 1$, $B(0, \varepsilon)$ içinde $\zeta_\varepsilon = 0$, $B(0, 2\varepsilon)$ dışında $\zeta_\varepsilon = 1$ ve $\lvert \nabla \zeta_\varepsilon \rvert \le \frac{2}{\varepsilon}$ sağlansın. $X = \eta \zeta_\varepsilon \xi$ alanı $C_c^1$ sınıfındandır. @eq:fper-normal eşitliğini $E$ için ve $F$ için kullanırız. $K$ dışında kümeler aynıdır, $K$ içinde ise $\eta = 1$ olur. Dolayısıyla

$$ \int \eta \zeta_\varepsilon \, d \lvert D 1_E \rvert - \int X \cdot \nu_F \, d \lvert D 1_F \rvert = \int_{E \setminus F} \operatorname{div}(\zeta_\varepsilon \xi) - \int_{F \setminus E} \operatorname{div}(\zeta_\varepsilon \xi) . $$ {#eq:scon-flux}

Sol tarafta, $E$'nin $0$ dışındaki sınırı üzerinde $\xi = \nu_E$ olduğunu kullandık. Sağ tarafta $\operatorname{div}(\zeta_\varepsilon \xi) = \zeta_\varepsilon \operatorname{div} \xi + \xi \cdot \nabla \zeta_\varepsilon$ olur. $\lvert \nabla \zeta_\varepsilon \rvert$'nin integrali en çok $\frac{2}{\varepsilon} \, \omega_n (2 \varepsilon)^n = C \varepsilon^{n-1}$'dir.

@lem:scon-subcalibration gereğince $E \setminus F$ içinde $\operatorname{div} \xi \le 0$ ve $F \setminus E$ içinde hemen her yerde $\operatorname{div} \xi \ge 0$ olur. Dolayısıyla @eq:scon-flux eşitliğinin sağ tarafı en çok $C \varepsilon^{n-1}$'dir. $X \cdot \nu_F \le \eta$ olduğundan

$$ \int \eta \zeta_\varepsilon \, d \lvert D 1_E \rvert \le \int \eta \, d \lvert D 1_F \rvert + C \varepsilon^{n-1} . $$

*Limit.* $\varepsilon \to 0$ olsun. $\lvert D 1_E \rvert(\{0\}) = 0$ olduğundan $\int \eta \, d \lvert D 1_E \rvert \le \int \eta \, d \lvert D 1_F \rvert$ elde ederiz. $W \setminus K$ açık kümesinde iki ölçü eşittir ve $K$ üzerinde $\eta = 1$ olur. Her iki tarafa $\int_{W \setminus K} (1 - \eta) \, d \lvert D 1_E \rvert$ ekleriz ve $P(E; W) \le P(F; W)$ elde ederiz.

*Tekil küme.* $0$ dışında koni pürüzsüz bir hiperyüzeydir ve $E$ onun bir tarafında kalır. $0$'ın, teğet düzlemi $P$ olan regüler bir nokta olduğunu varsayalım. Koninin her ışını, sınırın içinde $0$'dan başlayan bir eğridir, dolayısıyla $P$'nin içindedir. Ama koni, bütün $e$ ve $e'$ birim vektörleri için $(e, e')$ ve $(e, -e')$ vektörlerini içerir ve bu vektörler $\mathbb{R}^{2k+2}$'yi gerer. Bu bir çelişkidir.
:::

İspat, $E$'nin içindeki, $E$'nin dışındaki ve karışık durumdaki $F$ kümelerini aynı anda ele alır, çünkü diverjans her iki tarafta da doğru işarete sahiptir. Yalnızca bir işaret varsa alan, $E$'yi bir taraftaki kümelerle karşılaştırır.

::: corollary cor:scon-sharp (Sekiz boyutu keskindir) {lean="none: Mathlib has no sets of finite perimeter"}
$\mathbb{R}^8$ içinde, tek bir tekil noktası olan ve çevreyi en küçükleyen bir küme vardır. Her $n \ge 9$ için $\mathbb{R}^n$ içinde, tekil kümesi $n - 8$ boyutlu bir doğrusal alt uzay olan ve çevreyi en küçükleyen bir küme vardır. $k = 1$ ve $k = 2$ için $E$ kümesi çevreyi en küçükleyen bir küme değildir.
:::

::: proof
Birinci iddia, $k = 3$ ile @thm:scon-simons teoremidir. $n \ge 9$ için bu $E$ ile $E \times \mathbb{R}^{n-8}$ kümesini alın. @lem:mnsr-product lemmasını $n - 8$ kez uygularız: bu küme bir en küçükleyendir ve tekil kümesi $\{0\} \times \mathbb{R}^{n-8}$'dir. $k = 1, 2$ için $n = 4, 6$ olur ve koni kararlı değildir (@ex:scon-test). @prop:scon-minimizer-stable gereğince $E$ bir en küçükleyen değildir.
:::

Demek ki @thm:scon-regularity teoreminin 2 ve 3 numaralı iddiaları iyileştirilemez. $n = 8$ için tekil küme boş olmayabilir ve $n \ge 9$ için boyutu $n - 8$ olabilir.

## Eğrilere dönüş

Alan, Kısım 12.1'deki tablonun düşündürdüğünü de ispatlar. Düzlemde doğrudan bir ispat yalnızca Gauss teoremini kullanır.

::: proposition prop:scon-curves (Hiçbir eğri köşegenden daha iyi değildir) {lean="none: Mathlib has no weighted length of curves"}
$k \ge 3$ olsun. Kapalı çeyrek düzlemde $(1, 1)$'den eksenlerden birinin bir noktasına giden her parçalı $C^1$ eğri için $\int_\gamma (uv)^k \, ds \ge \frac{\sqrt2}{2k+1}$ olur.
:::

::: proof
Maliyet, uzunlukları yakınsayan çokgen çizgilerle yaklaşım altında süreklidir. Bu yüzden $\gamma$ bir çokgen çizgi olsun. Maliyet $u$ ile $v$'ye göre simetriktir, dolayısıyla $\gamma$'nın köşegenin üstünde kalan parçalarını yansıtabiliriz. O zaman $\gamma$, $\{ 0 \le v \le u \}$ içinde kalır ve $a \ge 0$ olan bir $(a, 0)$ noktasında biter. Küçük bir değişiklik daha yapınca $a > 0$ olur ve $\gamma$, uç noktaları dışında $\{ 0 < v < u \}$ içinde kalır. İlmekleri kesip atabiliriz, bu da maliyeti küçültür; dolayısıyla $\gamma$ birebirdir.

Çokgen çizgi, $(a, 0)$'dan $0$'a giden doğru parçası ve köşegen bir $D$ bölgesini sınırlar. Düzlemde $Y = (uv)^k (\xi_u, \xi_v)$ olsun; burada $(\xi_u, \xi_v) = (u^3, -v^3) / \sqrt{u^6 + v^6}$. Her iki çarpanda kutupsal koordinatlarda diverjans formülü gereğince $\operatorname{div} Y = (uv)^k \operatorname{div} \xi$ olur. Bu, @lem:scon-subcalibration gereğince $D$ içinde en az $0$'dır. $Y$'nin dışa doğru akısı, $(uv)^k = 0$ olan eksenden geçerken $0$'dır. Köşegenden geçen akı $- \int (uv)^k \, ds = - \frac{\sqrt2}{2k+1}$'dir, çünkü $(\xi_u, \xi_v)$, $D$'nin içini gösteren bir birim vektördür. $\gamma$'dan geçen akı en çok $\gamma$'nın maliyeti kadardır. Toplam $\int_D \operatorname{div} Y \ge 0$'dır ve bu, iddianın kendisidir.
:::

## Her iki tarafta minimal yüzeyler

Bombieri, De Giorgi ve Giusti minimal yüzey denkleminin kesin çözümlerini kullandı. @eq:scon-profile gereğince, koninin simetrisine sahip bir minimal hiperyüzey $\theta' = k ( \frac{\cos \theta}{v} - \frac{\sin \theta}{u} )$ sağlayan bir eğriye karşılık gelir. Eksenin $(1, 0)$ noktasından $\theta = \frac{\pi}{2}$ yönünde başlarız ve çözümü ölçekleriz. @fig:scon-foliation sonucu $k = 3$ için gösterir. Hesaplamada eğriler köşegenle kesişmez, sonsuzda ona yaklaşır ve birbirini kesmeden iki tarafı doldurur. Bu, kesin eğriler için de geçerliyse, bütün bu yüzeylerin birim normalleri diverjansı $0$ olan bir alan, yani bir kalibrasyon oluşturur.

::: figure fig:scon-foliation {fig=n20-scon-foliation width=0.75}
$k = 3$ için $\mathbb{R}^8$ içinde Simons konisinin her iki tarafındaki minimal hiperyüzeylerin eğrileri. Bir taraftaki bütün eğriler aynı eğrinin ölçeklenmiş kopyalarıdır. @eq:scon-profile denkleminin sayısal bir çözümü.
:::

Hardt ve Simon, yalıtılmış bir tekil noktası olan her en küçükleyen koninin her iki tarafında böyle pürüzsüz yüzeylerin var olduğunu ispatladı [@hardtsimon1985]. Bu yüzeylerle, verilerdeki küçük bir değişikliğin $\mathbb{R}^8$ içindeki tekil noktaları ortadan kaldırdığını gösterdiler (Kısım 12.8). $k = 1$ ve $k = 2$ için aynı eğri bir hesaplamada köşegeni birkaç kez keser. Eğrinin ilk parçası, Kısım 12.1'deki tabloda yer alan daha ucuz eğrileri verir.

::: check chk:scon-simons-cone
1. @thm:scon-simons teoreminin ispatının hangi kısmı $k = 2$ için geçersiz olur?
2. $\xi$'nin $0$ noktasında limiti olmadığı hâlde bu nokta diverjans teoremi için neden sorun değildir?
3. $k = 3$ için, $\lvert x \rvert = 1$ ve $y = 0$ olan bir noktada $\operatorname{div} \xi$'yi bulun.
:::
