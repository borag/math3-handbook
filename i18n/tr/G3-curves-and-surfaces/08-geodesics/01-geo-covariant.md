---
title: Kovaryant türev
source: content/G3-curves-and-surfaces/08-geodesics/01-geo-covariant.md
source_hash: "f7cc2eab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde bir eğri boyunca bir vektör alanına, sabit olduğunda, yani türevi sıfır olduğunda paralel denir. Bir yüzeyde ise teğet alan, eğri boyunca teğet düzlemler birbirine uymadıkça uzayda sabit olamaz. Bir teğet alanın türevinin normal yönünde bir parçası ve bir teğet parçası vardır. Normal parça yüzeyin uzayda bükülmesinden gelir. Yüzeydeki bir böcek yalnızca teğet parçayı görür. Bu parçanın içsel olduğunu gösteriyoruz ve bir teğet alanın ne zaman dönmediğini söylemek için onu kullanıyoruz.

Bu bölümde $S$ bir regüler yüzeydir ve parçalı pürüzsüz olduğunu söylemedikçe bütün eğriler ve alanlar pürüzsüzdür. Bir $\boldsymbol{\alpha} \colon I \to S$ eğrisi için, $\boldsymbol{\alpha}$ boyunca bir teğet alan, her $t$ için $\mathbf{w}(t) \in T_{\boldsymbol{\alpha}(t)}S$ olan pürüzsüz bir $\mathbf{w} \colon I \to \mathbb{R}^3$ dönüşümüdür. $\boldsymbol{\alpha}'$ hız vektörü bir örnektir.

## Türevin teğet parçası

::: definition def:geo-covariant-derivative (Kovaryant türev)
$\mathbf{w}$, bir $\boldsymbol{\alpha} \colon I \to S$ eğrisi boyunca bir teğet alan olsun ve $\mathbf{N}$, $S$'nin $\boldsymbol{\alpha}$ üzerindeki noktalarında bir birim normali olsun. $\mathbf{w}'(t)$ vektörünün $T_{\boldsymbol{\alpha}(t)}S$ üzerine şu ortogonal izdüşümüne $\mathbf{w}$ alanının **kovaryant türev**i (covariant derivative) denir:
$$ \frac{D\mathbf{w}}{dt} = \mathbf{w}' - \langle \mathbf{w}', \mathbf{N} \rangle \, \mathbf{N} . $$ {#eq:geo-covariant}
:::

::: lean def:geo-covariant-derivative
:::

İzdüşüm $\mathbf{N}$'nin işaretine bağlı değildir, bu yüzden $S$'nin bir yönlendirmesine ihtiyacımız yoktur. Bir düzlemde normal sabittir ve $\langle \mathbf{w}, \mathbf{N} \rangle = 0$ olduğundan $\langle \mathbf{w}', \mathbf{N} \rangle = 0$ ve $D\mathbf{w}/dt = \mathbf{w}'$ olur. Eğri bir yüzeyde ikisi farklıdır. Birim kürenin $\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$ ekvatoru boyunca hız vektörünün türevi $\boldsymbol{\alpha}'' = -\boldsymbol{\alpha}$ olur. Bu normaldir, dolayısıyla $D\boldsymbol{\alpha}'/dt = \mathbf{0}$ çıkar. Ekvator, küreden bakıldığında dönmez, oysa uzayda döner.

Tanım, dışsal bir nesne olan normali kullanır. Sonraki teorem, sonucun yalnızca $E$, $F$, $G$'ye bağlı olduğunu gösterir.

::: theorem thm:geo-covariant-intrinsic (Bir haritada kovaryant türev)
$\mathbf{x}$ bir harita olsun, $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$ olsun ve $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$, $\boldsymbol{\alpha}$ boyunca bir teğet alan olsun; $a$, $b$ de $t$'nin pürüzsüz fonksiyonları olsun. O zaman
$$ \begin{aligned} \frac{D\mathbf{w}}{dt} &= \big( a' + \Gamma^1_{11}\,a u' + \Gamma^1_{12}\,(a v' + b u') + \Gamma^1_{22}\,b v' \big)\,\mathbf{x}_u \\ &\quad + \big( b' + \Gamma^2_{11}\,a u' + \Gamma^2_{12}\,(a v' + b u') + \Gamma^2_{22}\,b v' \big)\,\mathbf{x}_v , \end{aligned} $$ {#eq:geo-covariant-chart}
olur; Christoffel sembolleri $(u(t), v(t))$ noktasında alınır. Yani $D\mathbf{w}/dt$ yalnızca eğriye, $a$ ve $b$'ye, ayrıca $E$, $F$, $G$'ye ve bunların birinci türevlerine bağlıdır.
:::

::: proof
Zincir kuralına göre $(\mathbf{x}_u)' = u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv}$ ve $(\mathbf{x}_v)' = u'\,\mathbf{x}_{uv} + v'\,\mathbf{x}_{vv}$ olur. Buradan
$$ \mathbf{w}' = a'\,\mathbf{x}_u + b'\,\mathbf{x}_v + a u'\,\mathbf{x}_{uu} + (a v' + b u')\,\mathbf{x}_{uv} + b v'\,\mathbf{x}_{vv} . $$
İkinci türevleri @eq:egr-frame ile değiştirin. $\mathbf{N}$ içeren terimler $\mathbf{w}'$'nin normal parçasıdır ve izdüşüm onları siler. Geriye kalan terimler @eq:geo-covariant-chart olur. Semboller, @prop:egr-christoffel-formulas gereğince yalnızca $E$, $F$, $G$'ye ve bunların birinci türevlerine bağlıdır.
:::

::: lean thm:geo-covariant-intrinsic
:::

Bölüm 7'deki indis gösterimiyle $x^1 = u$, $x^2 = v$ ve $\mathbf{w} = w^1\mathbf{x}_u + w^2\mathbf{x}_v$ yazın. O zaman @eq:geo-covariant-chart şöyle okunur:
$$ \Big( \frac{D\mathbf{w}}{dt} \Big)^k = (w^k)' + \sum_{i, j = 1}^{2} \Gamma^k_{ij}\,(x^i)'\,w^j , \qquad k = 1, 2 . $$ {#eq:geo-covariant-index}
Soyut bir yüzeyde (@def:egr-abstract-metric) normal yoktur. Biz @eq:geo-covariant-index eşitliğini, $U$ içindeki bir $(u(t), v(t))$ eğrisi boyunca bir $(w^1, w^2)$ alanının kovaryant türevinin tanımı olarak alırız.

$\boldsymbol{\varphi}$ bir yerel izometri olsun ve $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ olsun. İki haritanın Christoffel sembolleri aynıdır. $\boldsymbol{\alpha}$ boyunca bir $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ alanı, aynı $a$ ve $b$ ile $\boldsymbol{\varphi} \circ \boldsymbol{\alpha}$ boyunca $d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$ alanına gider. Dolayısıyla @eq:geo-covariant-chart şunu verir:
$$ \frac{D}{dt}\, d\boldsymbol{\varphi}(\mathbf{w}) = d\boldsymbol{\varphi}\Big( \frac{D\mathbf{w}}{dt} \Big) . $$ {#eq:geo-covariant-isometry}
Yerel bir izometri, bütün içsel nicelikler gibi kovaryant türevleri de korur.

Kovaryant türev, olağan türevin kurallarına uyar.

::: proposition prop:geo-covariant-rules (Kovaryant türevin kuralları)
$\mathbf{v}$ ve $\mathbf{w}$, $\boldsymbol{\alpha}$ boyunca teğet alanlar olsun ve $f$, $I$ üzerinde pürüzsüz bir fonksiyon olsun. O zaman
$$ \frac{D(\mathbf{v} + \mathbf{w})}{dt} = \frac{D\mathbf{v}}{dt} + \frac{D\mathbf{w}}{dt} , \qquad \frac{D(f\mathbf{w})}{dt} = f'\,\mathbf{w} + f\,\frac{D\mathbf{w}}{dt} , \qquad \frac{d}{dt} \langle \mathbf{v}, \mathbf{w} \rangle = \Big\langle \frac{D\mathbf{v}}{dt}, \mathbf{w} \Big\rangle + \Big\langle \mathbf{v}, \frac{D\mathbf{w}}{dt} \Big\rangle . $$ {#eq:geo-covariant-rules}
:::

::: proof
$T_{\boldsymbol{\alpha}(t)}S$ üzerine izdüşüm doğrusaldır, bu yüzden ilk kural $(\mathbf{v} + \mathbf{w})' = \mathbf{v}' + \mathbf{w}'$ eşitliğinden çıkar. İkincisi $(f\mathbf{w})' = f'\mathbf{w} + f\mathbf{w}'$ eşitliğinden çıkar, çünkü $f'\mathbf{w}$ teğettir. Üçüncü için $\langle \mathbf{v}, \mathbf{w} \rangle' = \langle \mathbf{v}', \mathbf{w} \rangle + \langle \mathbf{v}, \mathbf{w}' \rangle$ olur. $\mathbf{w}$ vektörü teğettir, bu yüzden $\langle \mathbf{v}', \mathbf{w} \rangle = \langle D\mathbf{v}/dt, \mathbf{w} \rangle$ ve aynı biçimde $\langle \mathbf{v}, \mathbf{w}' \rangle = \langle \mathbf{v}, D\mathbf{w}/dt \rangle$ olur.
:::

::: lean prop:geo-covariant-rules
:::

## Paralel alanlar ve paralel taşıma

::: definition def:geo-parallel-field (Paralel alan)
$\boldsymbol{\alpha}$ boyunca bir $\mathbf{w}$ teğet alanı için her $t$'de $D\mathbf{w}/dt = \mathbf{0}$ ise $\mathbf{w}$'ye **paralel alan** (parallel field) denir; kısaca $\mathbf{w}$ paraleldir de deriz.
:::

::: lean def:geo-parallel-field
:::

Paralel bir alan yalnızca normal yönde değişir, bu yüzden yüzeydeki bir böcek onu sabit görür. Bir düzlemde paralel alanlar sabit alanlardır. Kürenin ekvatorunun hız vektörü ekvator boyunca paraleldir. @eq:geo-covariant-chart gereğince, $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ alanı ancak ve ancak şu eşitlikler sağlanıyorsa paraleldir:
$$ \begin{aligned} a' &= -\Gamma^1_{11}\,a u' - \Gamma^1_{12}\,(a v' + b u') - \Gamma^1_{22}\,b v' , \\ b' &= -\Gamma^2_{11}\,a u' - \Gamma^2_{12}\,(a v' + b u') - \Gamma^2_{22}\,b v' . \end{aligned} $$ {#eq:geo-transport-system}
Verilen bir eğri için bu, katsayıları $t$'nin pürüzsüz fonksiyonları olan, $(a, b)$ için bir doğrusal sistemdir.

::: proposition prop:geo-transport-exists (Paralel alanlar vardır)
$\boldsymbol{\alpha} \colon [t_0, t_1] \to S$ bir eğri olsun ve $\mathbf{w}_0 \in T_{\boldsymbol{\alpha}(t_0)}S$ olsun. $\boldsymbol{\alpha}$ boyunca $\mathbf{w}(t_0) = \mathbf{w}_0$ olan tek bir paralel $\mathbf{w}$ alanı vardır.
:::

::: proof
Önce $\boldsymbol{\alpha}$ tek bir haritanın görüntüsünde yatsın. O zaman @eq:geo-transport-system, $[t_0, t_1]$ üzerinde bir doğrusal sistemdir ve @thm:scv-linear-ode, $t_0$'da verilen değere sahip tek bir çözüm verir. Genel durumda $[t_0, t_1]$ kompakttır. Bu yüzden öyle $t_0 = s_0 < s_1 < \dots < s_m = t_1$ noktaları vardır ki her $\boldsymbol{\alpha}([s_{i-1}, s_i])$ tek bir haritanın görüntüsünde yatar. $[s_0, s_1]$ üzerinde çözün, sonra $s_1$'deki değerden başlayarak $[s_1, s_2]$ üzerinde çözün ve böyle sürdürün. $D\mathbf{w}/dt = \mathbf{0}$ koşulu haritaya bağlı değildir, bu yüzden iki haritanın örtüştüğü yerde çözümler uyuşur ve alan pürüzsüz ve tektir.
:::

::: definition def:geo-parallel-transport (Paralel taşıma)
$\boldsymbol{\alpha} \colon [t_0, t_1] \to S$, $\mathbf{p} = \boldsymbol{\alpha}(t_0)$ noktasından $\mathbf{q} = \boldsymbol{\alpha}(t_1)$ noktasına giden bir eğri olsun. $\boldsymbol{\alpha}$ boyunca **paralel taşıma** (parallel transport), $\mathbf{w}_0$'ı $\mathbf{w}(t_1)$'e gönderen $P_{\boldsymbol{\alpha}} \colon T_{\mathbf{p}}S \to T_{\mathbf{q}}S$ dönüşümüdür; burada $\mathbf{w}$, $\mathbf{w}(t_0) = \mathbf{w}_0$ olan paralel alandır. Parçalı pürüzsüz bir eğri için her pürüzsüz parça boyunca sırayla taşıyın.
:::

::: lean def:geo-parallel-transport
:::

::: theorem thm:geo-transport-isometry (Taşıma iç çarpımları korur)
$P_{\boldsymbol{\alpha}}$ paralel taşıması, $T_{\mathbf{p}}S$'den $T_{\mathbf{q}}S$ üzerine doğrusal bir izometridir.
:::

::: proof
$\mathbf{v}$ ve $\mathbf{w}$ paralelse, @eq:geo-covariant-rules gereğince her $c$ sayısı için $c\mathbf{v} + \mathbf{w}$ de paraleldir. Teklikten dolayı bu, başlangıç değeri $c\mathbf{v}_0 + \mathbf{w}_0$ olan paralel alandır, yani $P_{\boldsymbol{\alpha}}$ doğrusaldır. @eq:geo-covariant-rules içindeki üçüncü kurala göre $\langle \mathbf{v}, \mathbf{w} \rangle' = 0$ olur, bu yüzden $\langle \mathbf{v}(t_1), \mathbf{w}(t_1) \rangle = \langle \mathbf{v}_0, \mathbf{w}_0 \rangle$ çıkar. İç çarpımları koruyan doğrusal bir dönüşüm birebirdir ve $T_{\mathbf{p}}S$ ile $T_{\mathbf{q}}S$ aynı boyuta sahiptir, bu yüzden $P_{\boldsymbol{\alpha}}$ örtendir.
:::

::: lean thm:geo-transport-isometry
:::

Yani paralel bir alan uzunluğunu korur ve iki paralel alan arasındaki açı da korunur. Bir düzlemde $\mathbf{p}$'den $\mathbf{q}$'ya giden her eğri boyunca taşıma birim dönüşümdür. Eğri bir yüzeyde taşıma eğriye bağlıdır ve kapalı bir eğri boyunca taşıma bir vektörü döndürebilir.

## Bir enlem çemberi boyunca taşıma

::: example ex:geo-transport-latitude (Bir enlem çemberi boyunca)
Birim kürenin, $u$ boylamı ve $v$ enlemi olan $\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$ haritasını alın. Bu, $\varphi = \cos v$ olan bir dönel yüzeyin haritasıdır, bu yüzden @ex:egr-revolution gereğince sıfır olmayan semboller $\Gamma^1_{12} = -\tan v$ ve $\Gamma^2_{11} = \sin v\cos v$'dir. $0 < v_0 < \pi/2$ olsun ve $0 \le t \le 2\pi$ için $\boldsymbol{\alpha}(t) = \mathbf{x}(t, v_0)$ olsun. O zaman $u' = 1$ ve $v' = 0$ olur ve @eq:geo-transport-system şuna dönüşür:
$$ a' = \tan v_0 \, b , \qquad b' = -\sin v_0\cos v_0 \, a . $$
$\mathbf{e}_1 = \mathbf{x}_u/\cos v_0$ ve $\mathbf{e}_2 = \mathbf{x}_v$ vektörleri, $\boldsymbol{\alpha}$ boyunca teğet düzlemin bir ortonormal tabanıdır ve $\mathbf{w} = A\,\mathbf{e}_1 + B\,\mathbf{e}_2$, $A = a\cos v_0$ ve $B = b$ ile verilir. $s = \sin v_0$ ile sistem $A' = sB$, $B' = -sA$ olur, dolayısıyla
$$ \begin{pmatrix} A(t) \\ B(t) \end{pmatrix} = \begin{pmatrix} \cos st & \sin st \\ -\sin st & \cos st \end{pmatrix} \begin{pmatrix} A(0) \\ B(0) \end{pmatrix} . $$ {#eq:geo-latitude-rotation}
Alan, bir tur sonra kendi başlangıcına dönen $\mathbf{e}_1$, $\mathbf{e}_2$ tabanına göre $s$ sabit hızıyla döner. Bir tur sonra vektör $-2\pi\sin v_0$ açısı kadar dönmüş olur. Ekvatorda dönmez, kutba yakın yerlerde ise neredeyse tam bir tur döner.
:::

Açıyı bir koni açıklar. $C$, küreye çember boyunca değen koni olsun ve tepesi eksen üzerinde $1/\sin v_0$ yüksekliğinde olsun. Çember boyunca koni ile kürenin teğet düzlemleri aynıdır. Çember boyunca bir alanın kovaryant türevi yalnızca alanı ve bu teğet düzlemleri kullanır. Dolayısıyla çember boyunca bir alan, ancak ve ancak koni üzerinde paralelse küre üzerinde paraleldir. Koni üzerinde tepeden çembere olan uzaklık $\cos v_0/\sin v_0$'dır ve çemberin uzunluğu $2\pi\cos v_0$'dır. Yani koni, tepeden geçen bir doğru boyunca kesilip açılırsa, yarıçapı $\cot v_0$ ve açısı $2\pi\cos v_0/\cot v_0 = 2\pi\sin v_0$ olan bir düzlem dilimi olur (@exr:ffm-cone). Açma bir yerel izometridir, bu yüzden @eq:geo-covariant-isometry gereğince koni üzerindeki paralel alanları düzlemdeki paralel alanlara, yani sabit alanlara götürür. @fig:geo-transport-latitude içindeki resim, dilim üzerindeki sabit alanı gösterir. Dilimi geri sardığımızda iki kenar buluşur ve sondaki tepeye doğru yön, baştakinden dilimin açısı kadar farklıdır.

::: figure fig:geo-transport-latitude {fig=g3-geo-transport-latitude width=1.0}
Solda: birim kürenin bir vektörünün $v_0 = 0.6$ enlem çemberi boyunca paralel taşımayla taşınması, on iki noktada çizilmiş, ve küreye çember boyunca değen koni. Sondaki vektör baştakinden $2\pi\sin v_0$ açısı kadar farklıdır. Sağda: yarıçapı $\cot v_0$ ve açısı $2\pi\sin v_0$ olan bir dilim olarak düzleştirilmiş koni; paralel alan bunun üzerinde sabittir. Bilgisayar @eq:geo-transport-system sistemini @alg:geo-transport içindeki Runge-Kutta yöntemiyle çözdü ve @eq:geo-latitude-rotation eşitliğini $10^{-9}$ hassasiyetle kontrol etti.
:::

Çemberin üstündeki küre kalotunun alanı $2\pi(1 - \sin v_0)$'dır. $2\pi$'nin bir katı farkıyla, taşımanın $-2\pi\sin v_0$ açısı bu alana eşittir; bu alan, $K = 1$'in kalot üzerindeki integralidir. Bu bir rastlantı değildir. Bölüm 9, küçük bir bölgenin sınırı boyunca taşımanın bir vektörü döndürdüğü açının, $K$'nin bölge üzerindeki integrali olduğunu ispatlar.

::: check chk:geo-covariant
1. $\mathbf{w}$, $xy$ düzleminde bir eğri boyunca bir teğet alan olsun. $D\mathbf{w}/dt = \mathbf{w}'$ olduğunu gösterin.
2. @ex:geo-transport-latitude içindeki küre haritasında $\mathbf{x}_v$ alanı, $v = 0$ ekvatoru boyunca paralel midir? $v = \pi/4$ çemberi boyunca paralel midir?
3. Çemberin etrafında bir tur taşıma, hangi enlemde her vektörü kendisinin negatifine çevirir?
:::
