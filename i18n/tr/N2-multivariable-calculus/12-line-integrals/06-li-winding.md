---
title: Açı alanı ve dolanım sayısı
source: content/N2-multivariable-calculus/12-line-integrals/06-li-winding.md
source_hash: "394829db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, orijin çıkarılmış düzlemde tanımlı tek bir alanı inceler. Bu alan kapalıdır ama korunumlu değildir. Böylece @thm:poincare-lemma teoreminin küme üzerinde bir koşula ihtiyaç duyduğunu gösterir. Alanın kapalı bir eğri boyunca eğrisel integrali, eğrinin orijin etrafında kaç kez döndüğünü sayar. Bu sayı, yani dolanım sayısı, bir tam sayıdır ve topolojinin ilk araçlarından biridir.

## Açı alanı

::: definition def:angle-field (Açı alanı)
$\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde tanımlı şu vektör alanına **açı alanı** (angle field) denir:
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) . $$ {#eq:li-angle-field}
:::

::: lean def:angle-field
:::

Alanın okları orijin etrafında saat yönünün tersine döner ve uzunlukları $1/\lVert (x, y) \rVert$ olur. Bu yüzden oklar orijin yakınında uzun, uzakta kısadır (@fig:li-angle-field). Alan $C^1$ sınıfındandır ve kapalıdır:
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} . $$
Orijin merkezli $\rho$ yarıçaplı çember üzerinde, $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (\rho\cos t, \rho\sin t)$ alalım. Bu durumda $\mathbf{A}(\boldsymbol{\gamma}(t)) = \frac{1}{\rho}(-\sin t, \cos t)$ ve $\boldsymbol{\gamma}'(t) = \rho(-\sin t, \cos t)$ olur. İç çarpım 1'dir, dolayısıyla şu bulunur:
$$ \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r} = 2\pi , $$ {#eq:li-angle-circle}
bu, her $\rho$ yarıçapı için geçerlidir.

::: figure fig:li-angle-field {fig=n2-angle-field width=0.6}
Orijin çıkarılmış düzlemde $\mathbf{A}$ açı alanı. Oklar orijin yakınında gerçek uzunluklarından kısa çizilmiştir. $C$ çemberi orijin etrafında saat yönünün tersine bir kez döner ve $\oint_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$ olur. Kesikli küçük $L$ ilmeği orijin etrafında dönmez ve $\oint_L \mathbf{A} \cdot d\mathbf{r} = 0$ olur.
:::

::: proposition prop:angle-form-not-exact (Açı alanı kapalıdır ama korunumlu değildir)
$\mathbf{A}$ açı alanı $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde kapalı bir alandır, ama orada korunumlu değildir.
:::

::: proof
$\mathbf{A}$'nın kapalı olduğunu yukarıda gösterdik. $\mathbf{A}$ korunumlu olsaydı, @thm:gradient-theorem gereğince her kapalı eğri boyunca eğrisel integrali 0 olurdu. @eq:li-angle-circle gereğince birim çember boyunca eğrisel integrali $2\pi$'dir.
:::

Demek ki @thm:poincare-lemma, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde geçerli değildir ve nedeni orijindeki deliktir. Deliği olmayan bir kümede alanın bir potansiyeli vardır ve bu potansiyel kutupsal koordinatların açısıdır. Alanın adı da buradan gelir.

::: proposition prop:li-angle-potential (Açı bir potansiyeldir)
$U = \mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$, negatif $x$ ekseni ve orijin çıkarılmış düzlem olsun. $U$'nun her noktası, $r > 0$ ve $\theta \in (-\pi, \pi)$ olmak üzere $(r\cos\theta, r\sin\theta)$ biçimindedir ve bu $\theta$ tektir. $\theta \colon U \to (-\pi, \pi)$ fonksiyonu $C^1$ sınıfındandır ve $U$ üzerinde $\nabla \theta = \mathbf{A}$ olur.
:::

::: proof
$U$ kümesi açıktır ve $(1, 0)$ noktasına göre yıldız biçimlidir: $(1, 0)$ noktasından $U$'nun bir noktasına giden doğru parçası $x$ ekseniyle yalnızca başlangıç noktasında kesişebilir ya da pozitif $x$ ekseni üzerinde yatar. @thm:poincare-lemma gereğince $\mathbf{A}$'nın $U$ üzerinde bir $f$ potansiyeli vardır ve $f(1, 0) = 0$ seçebiliriz. @thm:conservative-iff-path-independent gereğince $f(r\cos\theta, r\sin\theta)$ değerini, $U$ içinde $(1, 0)$ noktasından başlayan herhangi bir eğri boyunca hesaplayabiliriz. $(1, 0)$ noktasından $(r, 0)$ noktasına $x$ ekseni boyunca gidelim. Orada $\mathbf{A} = (0, 1/x)$ yola ortogonaldir, dolayısıyla integral 0'dır. Sonra $(r\cos s, r\sin s)$ yayı boyunca $s = 0$ değerinden $s = \theta$ değerine gidelim. $|\theta| < \pi$ olduğu için bu yay $U$ içinde kalır. Yay üzerinde integrand, @eq:li-angle-circle içindeki gibi 1'dir, bu yüzden bu integral $\theta$ olur. Böylece $f = \theta$ bulunur ve $\theta$, $C^1$ sınıfındandır ve $\nabla \theta = \mathbf{A}$ olur.
:::

Aynı yöntem, orijinden çıkan herhangi bir kapalı yarı doğrunun çıkarıldığı düzlemde de çalışır. Bu durumda açı, uzunluğu $2\pi$ olan uygun bir aralıkta ölçülür. Yani $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ kümesinin her noktasının yakınında açı alanı, bir açı fonksiyonunun gradyanıdır. Ama $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ kümesinin tamamında bir açı fonksiyonu yoktur: açı, orijin etrafındaki bir çember boyunca $2\pi$ artar ve ilk değerine dönemez. $\mathbf{A}$'nın bir eğri boyunca eğrisel integrali, hareket eden noktanın açısındaki toplam değişimdir ve bu değişim işaretiyle sayılır. Sonraki teoremin içeriği budur.

## Dolanım sayısı

$\mathbf{p} \in \mathbb{R}^2$ noktası için, $\mathbf{A}_{\mathbf{p}}(\mathbf{x}) = \mathbf{A}(\mathbf{x} - \mathbf{p})$ olsun. Bu, merkezi $\mathbf{p}$ noktasına taşınmış açı alanıdır.

::: definition def:winding-number (Dolanım sayısı)
$\boldsymbol{\gamma}$, $\mathbb{R}^2$ içinde kapalı ve parçalı pürüzsüz bir eğri olsun, $\mathbf{p}$ de izi üzerinde olmayan bir nokta olsun. $\boldsymbol{\gamma}$ eğrisinin $\mathbf{p}$ etrafındaki **dolanım sayısı** (winding number) şudur:
$$ w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r} = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \frac{-(y - p_2) \, dx + (x - p_1) \, dy}{(x - p_1)^2 + (y - p_2)^2} . $$ {#eq:li-winding}
:::

@eq:li-angle-circle gereğince, $\mathbf{p}$ merkezli bir çember saat yönünün tersine bir kez dolaşıldığında $\mathbf{p}$ etrafında dolanım sayısı 1 olur. $n$ kez dolaşılırsa dolanım sayısı $n$ olur. Saat yönünde dolaşılırsa, @thm:line-integral-reparametrization gereğince $-1$ olur. @fig:li-winding-number, üç farklı dolanım sayısı olan bir eğriyi gösteriyor.

::: figure fig:li-winding-number {fig=n2-winding-number width=0.7}
$0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$ ve $r = \frac12 + \cos t$ ile verilen limaçon. Eğri, küçük iç ilmeğinde $\mathbf{p}_1$ noktası etrafında iki kez, ilmeklerin arasındaki $\mathbf{p}_2$ noktası etrafında bir kez döner ve dışarıdaki $\mathbf{p}_3$ noktası etrafında dönmez. Noktaların yanındaki sayılar $w(\boldsymbol{\gamma}, \mathbf{p}_i)$ dolanım sayılarıdır.
:::

::: theorem thm:winding-integer (Dolanım sayısı bir tam sayıdır)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ kapalı ve parçalı pürüzsüz bir eğri olsun, $\mathbf{p}$ de izi üzerinde olmayan bir nokta olsun. O zaman $w(\boldsymbol{\gamma}, \mathbf{p})$ bir tam sayıdır.
:::

::: proof
Bir öteleme yaparak $\mathbf{p} = \mathbf{0}$ alabiliriz. $r(t) = \lVert \boldsymbol{\gamma}(t) \rVert$ olsun, bu pozitiftir. Başlangıç noktasının bir $\theta_0$ açısını, $\boldsymbol{\gamma}(a) = r(a)(\cos\theta_0, \sin\theta_0)$ olacak biçimde seçelim ve $\theta$ fonksiyonunu şöyle tanımlayalım:
$$ \theta(t) = \theta_0 + \int_a^t \mathbf{A}(\boldsymbol{\gamma}(s)) \cdot \boldsymbol{\gamma}'(s) \, ds . $$
O zaman $\theta$ süreklidir ve her pürüzsüz parçada $\theta' = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}'$ olur. Her $t$ için $\theta(t)$ değerinin $\boldsymbol{\gamma}(t)$ noktasının bir açısı olduğunu göstereceğiz.

$J(x, y) = (-y, x)$ dik açıyla dönme olsun ve $R(\varphi)$, $\varphi$ açısıyla dönme olsun. O zaman $\frac{d}{d\varphi} R(\varphi) = R(\varphi) J$ olur ve $R(\varphi)$, $J$ ile değişmelidir. $\boldsymbol{\gamma} = (x, y)$ yazalım. $\boldsymbol{\gamma}$ ve $J\boldsymbol{\gamma}$ vektörleri ortogonaldir ve uzunlukları $r$'dir, bu yüzden her pürüzsüz parçada şu olur:
$$ \boldsymbol{\gamma}' = \frac{\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma}}{r^2} \, \boldsymbol{\gamma} + \frac{\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma}}{r^2} \, J\boldsymbol{\gamma} = \frac{r'}{r} \, \boldsymbol{\gamma} + \theta' \, J\boldsymbol{\gamma} . $$
Burada $r^2 = \boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$ olduğu için $\boldsymbol{\gamma}' \cdot \boldsymbol{\gamma} = r r'$ olur ve $\boldsymbol{\gamma}' \cdot J\boldsymbol{\gamma} / r^2 = (-y x' + x y') / r^2 = \mathbf{A}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = \theta'$ olur.

Şimdi $\mathbf{q}(t) = R(-\theta(t)) \, \boldsymbol{\gamma}(t) / r(t)$ olsun. Bu, $\boldsymbol{\gamma}(t)$ noktasının $\theta(t)$ açısı kadar geri çevrilmiş ve uzunluğu 1'e ölçeklenmiş hâlidir. Her pürüzsüz parçada, çarpım kuralı ve zincir kuralı gereğince şu bulunur:
$$ \mathbf{q}' = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{\boldsymbol{\gamma}'}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = R(-\theta) \Big( -\theta' \, \frac{J\boldsymbol{\gamma}}{r} + \frac{r'}{r^2} \, \boldsymbol{\gamma} + \theta' \, \frac{J\boldsymbol{\gamma}}{r} - \frac{r'}{r^2} \, \boldsymbol{\gamma} \Big) = \mathbf{0} . $$
Demek ki $\mathbf{q}$ her parçada sabittir ve sürekli olduğu için $[a, b]$ üzerinde sabittir. $a$ noktasındaki değeri $R(-\theta_0)(\cos\theta_0, \sin\theta_0) = (1, 0)$'dır. Böylece her $t$ için $\boldsymbol{\gamma}(t) = r(t)(\cos\theta(t), \sin\theta(t))$ olur.

Eğri kapalıdır, yani $\boldsymbol{\gamma}(b) = \boldsymbol{\gamma}(a)$ ve $(\cos\theta(b), \sin\theta(b)) = (\cos\theta_0, \sin\theta_0)$ olur. Kosinüsü ve sinüsü aynı olan iki açı, $2\pi$'nin bir tam sayı katı kadar farklıdır. Bu yüzden $k \in \mathbb{Z}$ için $\theta(b) - \theta_0 = 2\pi k$ olur. Ama $\theta(b) - \theta_0 = \oint_{\boldsymbol{\gamma}} \mathbf{A} \cdot d\mathbf{r}$ olduğundan $w(\boldsymbol{\gamma}, \mathbf{0}) = k$ bulunur.
:::

İspattaki $\theta$ fonksiyonu, eğri boyunca sürekli bir açıdır. Dolanım sayısı, bu açının toplam değişiminin $2\pi$'ye bölümüdür. @fig:li-winding-number içindeki limaçon için, $\mathbf{p}_1$ noktasından bakıldığında hareket eden nokta geri gelmeden önce $\mathbf{p}_1$ etrafında iki kez döner.

::: proposition prop:li-winding-rules (Dolanım sayısı için kurallar)
$\boldsymbol{\gamma}$, $\mathbb{R}^2$ içinde kapalı ve parçalı pürüzsüz bir eğri olsun, $\mathbf{p}$ de izi üzerinde olmayan bir nokta olsun.

1. $w(-\boldsymbol{\gamma}, \mathbf{p}) = -w(\boldsymbol{\gamma}, \mathbf{p})$.
2. $\boldsymbol{\gamma}$ eğrisinin izi, $\mathbf{p}$ noktasını içermeyen bir açık yarı düzlemde yatıyorsa $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$ olur.
3. $\boldsymbol{\gamma}$ eğrisinin izi bir $B(\mathbf{c}, \rho)$ dairesi içinde yatıyorsa ve $\lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$ ise $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$ olur.
:::

::: proof
Birinci madde, @thm:line-integral-reparametrization sonucudur. 2. madde için: $\mathbf{p} \notin H$ olduğundan $\mathbf{A}_{\mathbf{p}}$ alanı $H$ yarı düzlemi üzerinde kapalıdır ve $H$ dışbükeydir. @thm:poincare-lemma gereğince alan $H$ üzerinde korunumludur ve @thm:gradient-theorem gereğince $\boldsymbol{\gamma}$ kapalı eğrisi boyunca eğrisel integrali 0'dır. 3. madde için $\mathbf{u} = (\mathbf{p} - \mathbf{c}) / \lVert \mathbf{p} - \mathbf{c} \rVert$ olsun. $\{\mathbf{x} : (\mathbf{x} - \mathbf{c}) \cdot \mathbf{u} < \rho\}$ yarı düzlemi, Cauchy-Schwarz eşitsizliği gereğince daireyi içerir. $(\mathbf{p} - \mathbf{c}) \cdot \mathbf{u} = \lVert \mathbf{p} - \mathbf{c} \rVert \ge \rho$ olduğu için $\mathbf{p}$'yi içermez. Şimdi 2. maddeyi kullanın.
:::

@exr:li-winding-constant alıştırmasında, $\mathbf{p}$ noktası izi kesmeden hareket ettiğinde $w(\boldsymbol{\gamma}, \mathbf{p})$ değerinin değişmediğini göstereceksiniz. 3. maddeyle birlikte bu, eğriden uzak bütün noktalar için dolanım sayısının 0 olduğunu ispatlar. @exr:li-fta alıştırmasında dolanım sayısı, cebirin temel teoreminin bir ispatını verir. Bölüm 13 dolanım sayılarını Green teoremiyle hesaplar.

Bilgisayar, eğri üzerindeki bir nokta listesinden dolanım sayılarını bulur. Bunun için @sec:li-integrals içindeki @eq:li-polyline kuralını $\mathbf{A}_{\mathbf{p}}$ alanına uygular. Tahmin tam olarak bir tam sayı değildir ama hata küçüktür ve yuvarlama dolanım sayısını verir. 2000 noktalı limaçon için $\mathbf{p}_1$, $\mathbf{p}_2$ ve $\mathbf{p}_3$ noktalarında tahminler $2.000007$, $1.000002$ ve $0.000000$ olur (@exr:li-compute).

::: remark rem:li-wire (Uzayda deliği olan bir kümede bir alan)
$z$ ekseni çıkarılmış $\mathbb{R}^3$ üzerinde $\mathbf{B}(x, y, z) = \frac{1}{x^2 + y^2}(-y, x, 0)$ alanı kapalıdır. Bunu $\mathbf{A}$ için yaptığımız hesap ve bileşenlerinin $z$'ye bağlı olmaması gösterir. $z$ ekseni etrafındaki bir çember boyunca eğrisel integrali $2\pi$'dir, dolayısıyla korunumlu değildir. Sabit bir çarpan farkıyla bu alan, elektrik akımı taşıyan uzun ve düz bir telin çevresindeki manyetik alandır. Ampère yasası, manyetik alanın kapalı bir eğri boyunca eğrisel integralinin, eğrinin içinden geçen akımla orantılı olduğunu söyler.
:::

::: pitfall pit:li-winding-on-curve
$w(\boldsymbol{\gamma}, \mathbf{p})$ dolanım sayısı yalnızca izin üzerinde olmayan $\mathbf{p}$ noktaları için tanımlıdır. İz üzerindeki bir nokta için @eq:li-winding içindeki integrandın paydası sıfır olur ve integral var olmayabilir. Nokta listesi veren bir bilgisayar yine de bir sayı döndürür ve bu sayının hiçbir anlamı yoktur.
:::

::: check chk:li-winding
1. $0 \le t \le 2\pi$ için $(\cos 3t, -\sin 3t)$ eğrisinin orijin etrafındaki dolanım sayısı kaçtır?
2. $\boldsymbol{\gamma}$, $[1, 2] \times [1, 2]$ karesinin sınırı olsun. $w(\boldsymbol{\gamma}, \mathbf{0})$ kaçtır ve bunu @prop:li-winding-rules önermesinin hangi maddesi verir?
3. $\mathbf{A}$, $\{x > 0\}$ sağ yarı düzleminde korunumlu mudur? Evetse bir potansiyel verin.
:::
