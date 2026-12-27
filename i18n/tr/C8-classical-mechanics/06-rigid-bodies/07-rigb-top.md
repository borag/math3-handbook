---
title: "Ağır topaç"
source: content/C8-classical-mechanics/06-rigid-bodies/07-rigb-top.md
source_hash: "d9182989"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönen bir topaç, yer çekimi onu aşağı çektiği hâlde devrilmez. Ekseni düşeyin etrafında dolaşır. Bu kısım bunu hareketin üç sabitiyle açıklar.

## Cisim ve potansiyel enerjisi

::: definition def:rigb-heavy-top (Ağır topaç)
Uzayın sabit $-g\,\mathbf{e}_3$ yer çekiminde bulunan, sabit noktası $\mathbf{0}$ olan ve cisimdeki $\mathbf{c} \ne \mathbf{0}$ kütle merkezi sabit nokta olmayan bir katı cisme **ağır topaç** (heavy top) denir. Sabit nokta etrafındaki asal momentler için $I_1 = I_2$ ve $l > 0$ olmak üzere $\mathbf{c} = l\,\mathbf{e}_3$ ise ona **Lagrange topacı** (Lagrange top) denir.
:::

::: lean def:rigb-heavy-top
:::

Potansiyel enerji, kütle merkezinin yüksekliğinin $mg$ katıdır: $U(R) = mg\,(R\mathbf{c}) \cdot \mathbf{e}_3$. $\boldsymbol{\gamma} = R^{\mathsf T}\mathbf{e}_3$, cisim çatısındaki yukarı yön olsun. Yer çekiminin cisimdeki torku $\mathbf{N} = \mathbf{c} \times (-mg\boldsymbol{\gamma})$'dır. Uzayda sabit olan bir vektör cisimde döner, dolayısıyla @eq:rigb-torque ile
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + mg\,\boldsymbol{\gamma} \times \mathbf{c} , \qquad \boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega} . $$ {#eq:rigb-heavy}

::: pitfall pit:rigb-fixed-point (Sabit nokta etrafındaki momentler)
Bu kısımda $I_1$ ve $I_3$, kütle merkezine değil, destek noktasına aittir. Kütle merkezi etrafındaki momentleri $I_1^c, I_3^c$ olan bir topaç için @prop:rigb-parallel-axis, $I_1 = I_1^c + ml^2$ ve $I_3 = I_3^c$ verir.
:::

Bir Lagrange topacı için, eksenin $\theta$ Euler açısıyla, $U = mgl\cos\theta$'dır. @eq:rigb-euler-omega gereğince Lagranjiyen, $0 < \theta < \pi$ için, şudur:
$$ L = \tfrac12I_1\bigl(\theta'^2 + \varphi'^2\sin^2\theta\bigr) + \tfrac12I_3\bigl(\psi' + \varphi'\cos\theta\bigr)^2 - mgl\cos\theta . $$ {#eq:rigb-top-lagrangian}
$\varphi$ ve $\psi$ açıları geçmez. Bunlar döngüseldir (@def:symn-cyclic), dolayısıyla $\partial L/\partial\varphi'$ ve $\partial L/\partial\psi'$ sabittir (@prop:symn-cyclic).

::: proposition prop:rigb-top-integrals (Lagrange topacının üç integrali)
Bir Lagrange topacının her hareketi boyunca $E = T + U$ enerjisi, açısal momentumun cismin ekseni boyunca $M_3 = I_3\Omega_3$ bileşeni ve düşey boyunca $M_z = \mathbf{M}_s \cdot \mathbf{e}_3 = \mathbf{M} \cdot \boldsymbol{\gamma}$ bileşeni sabittir. $0 < \theta < \pi$ için
$$ M_3 = \frac{\partial L}{\partial\psi'} = I_3(\psi' + \varphi'\cos\theta) , \qquad M_z = \frac{\partial L}{\partial\varphi'} = I_1\varphi'\sin^2\theta + M_3\cos\theta . $$ {#eq:rigb-top-integrals}
:::

::: proof
Enerji @thm:lagm-energy gereğince sabittir. Öbürleri için, açıların işe yaramadığı $\theta = 0$ ve $\theta = \pi$'de de geçerli olan @eq:rigb-heavy denklemlerini kullanırız. $\mathbf{c} = l\mathbf{e}_3$ ile $\boldsymbol{\gamma} \times \mathbf{c}$'nin üçüncü bileşeni $0$'dır, $\mathbf{M} \times \boldsymbol{\Omega}$'nınki ise $(I_1 - I_2)\Omega_1\Omega_2 = 0$'dır. Demek ki $M_3' = 0$'dır. Uzayda $\mathbf{x} \times (-mg\,\mathbf{e}_3)$ torku $\mathbf{e}_3$'e diktir, dolayısıyla $M_z' = 0$'dır.

$M_3$'ün formülü @eq:rigb-euler-omega içindeki üçüncü satırdır. @eq:rigb-euler-angles gereğince $\boldsymbol{\gamma} = (\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$'dır, dolayısıyla $I_1(\Omega_1\gamma_1 + \Omega_2\gamma_2) = I_1\varphi'\sin^2\theta$'dır. İki ifade de @eq:rigb-top-lagrangian ile verilen Lagranjiyenin türevleridir.
:::

::: lean prop:rigb-top-integrals
:::

## Bir serbestlik derecesi

$\theta$ bilindiğinde iki sabit $\varphi$ ve $\psi$'nin hızlarını verir:
$$ \varphi' = \frac{M_z - M_3\cos\theta}{I_1\sin^2\theta} , \qquad \psi' = \frac{M_3}{I_3} - \varphi'\cos\theta . $$ {#eq:rigb-top-rates}
$\varphi'$'yü enerjide yerine koyun ve $M_3^2/(2I_3)$ sabitini atın:
$$ E_* = E - \frac{M_3^2}{2I_3} = \tfrac12I_1\theta'^2 + U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{(M_z - M_3\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta . $$ {#eq:rigb-top-energy}

::: proposition prop:rigb-top-reduction (Eksen iki çember arasında hareket eder)
Bir Lagrange topacının, $\lvert M_z\rvert \ne \lvert M_3\rvert$ olmak üzere verilen $M_z$ ve $M_3$ ile hareketlerini alın.

1. Eksen hiçbir zaman düşey değildir ve $I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$'dır.
2. $U_{\mathrm{eff}}$'in $(0, \pi)$'de tam olarak bir $\theta_0$ kritik noktası vardır. Bu nokta minimumdur ve $U_{\mathrm{eff}}''(\theta_0) > 0$'dır.
3. Ya $\theta = \theta_0$ sabittir ya da $\theta$, $U_{\mathrm{eff}}(\theta) = E_*$'nin çözümleri olan $\theta_1 < \theta_2$ açıları arasında periyodik olarak salınır.
:::

::: proof
Madde 1. Bir anda $\boldsymbol{\gamma} = \pm\mathbf{e}_3$ olsa $M_z = \mathbf{M} \cdot \boldsymbol{\gamma} = \pm M_3$ olurdu; bu ise dışlanmıştır. Demek ki Euler açıları her $t$ için geçerlidir. $\theta$ için Lagrange denklemi $I_1\theta'' = I_1\varphi'^2\sin\theta\cos\theta - M_3\varphi'\sin\theta + mgl\sin\theta$'dır ve @eq:rigb-top-rates ile sağ taraf $-U_{\mathrm{eff}}'(\theta)$'dır.

Madde 2. $u = \cos\theta \in (-1, 1)$ koyun. Bir $e$ sayısı için şu olsun:
$$ f_e(u) = \frac{2}{I_1}(1 - u^2)(e - mgl\,u) - \frac{(M_z - M_3u)^2}{I_1^2} = \frac{2\sin^2\theta}{I_1}\bigl(e - U_{\mathrm{eff}}(\theta)\bigr) . $$ {#eq:rigb-cubic}
Bu, $u$'ya göre başkatsayısı pozitif, derecesi $3$ olan bir polinomdur ve $f_e(1) < 0$ ile $f_e(-1) < 0$'dır. Demek ki bir $u_3 > 1$ sıfırı ve $(-1, 1)$'de, katlılıkla sayıldığında, en çok iki sıfırı vardır. İki uçta da $U_{\mathrm{eff}} \to \infty$ olduğundan $U_{\mathrm{eff}}$'in bir minimumu vardır. $\theta_0$ herhangi bir kritik nokta, $e = U_{\mathrm{eff}}(\theta_0)$ ve $u_0 = \cos\theta_0$ olsun. O zaman $f_e$ ve $f_e'$, $u_0$'da sıfırdır. Demek ki $c > 0$ ile $f_e(u) = c\,(u - u_0)^2(u - u_3)$'tür ve bu, öbür bütün $u \in (-1, 1)$'lerde negatiftir. Demek ki öbür bütün açılarda $U_{\mathrm{eff}} > e$'dir ve $\theta_0$ biricik minimum ve biricik kritik noktadır. $f_e''(u_0) = 2c(u_0 - u_3) < 0$'dan $U_{\mathrm{eff}}''(\theta_0) > 0$ elde ederiz.

Madde 3. $E_* = U_{\mathrm{eff}}(\theta_0)$ ise $\theta = \theta_0$'dır. Aksi hâlde $E_*$ daha büyüktür. 2\. madde gereğince $U_{\mathrm{eff}}$, $(0, \theta_0)$'da azalır, $(\theta_0, \pi)$'de artar, dolayısıyla $E_*$ değerini her iki yanda tam olarak birer noktada, $U_{\mathrm{eff}}' \ne 0$ ile alır. @prop:phpl-period gereğince $\theta$ bu ikisi arasında periyodiktir.
:::

::: lean prop:rigb-top-reduction
:::

$\theta$'nın hareketine nütasyon, $\varphi$'nin hareketine presesyon denir. @eq:rigb-top-rates gereğince presesyon, $\cos\theta = M_z/M_3$ olan yerde yön değiştirir. Bu açı kesin olarak $\theta_1$ ile $\theta_2$ arasındaysa eksenin yolunda ilmekler vardır. Dışarıdaysa yol bir dalgadır. $\theta_1$ ise yolun, @fig:rigb-top-nutation içindeki gibi, sivri uçları vardır. $\lvert M_z\rvert = \lvert M_3\rvert$ durumu özen gerektirir, çünkü o zaman eksen düşey olabilir.

::: example ex:rigb-top-release (Elinizden bıraktığınız bir topaç)
$I_1 = 1$, $I_3 = \frac12$, $mgl = 1$ ve $M_3 = 3$ olsun. Dönen topacı, ekseni $60°$'de durgun olacak biçimde tutup bırakıyorsunuz, dolayısıyla başlangıçta $\theta' = \varphi' = 0$'dır. O zaman $M_z = 3\cos60° = \frac32$ ve $E_* = \cos60° = \frac12$'dir. @eq:rigb-cubic kübiği şudur:
$$ f(u) = 2(1 - u^2)(\tfrac12 - u) - 9(\tfrac12 - u)^2 = (\tfrac12 - u)\bigl(2 - 2u^2 - \tfrac92 + 9u\bigr) . $$
İkinci çarpan $u = (9 - \sqrt{61})/4 = 0.2974$'te sıfırdır. Demek ki eksen $72.70°$'ye düşer, $60°$'ye yükselir ve böyle sürer. Bir nütasyon $2.28$ süre alır ve $\varphi$'yi $0.79$ ilerletir. Presesyonu düşme başlatır: $\theta > 60°$ için $M_z - M_3\cos\theta$ payı pozitiftir.
:::

::: figure fig:rigb-top-nutation {fig=c8-rigb-top-nutation width=1.0}
$I_1 = 1$, $I_3 = \frac12$, $mgl = 1$ ve $M_3 = 3$ için eksenin birim küre üzerindeki yolu. (a) Bir dalga, (b) @ex:rigb-top-release topacı için sivri uçlar, (c) ilmekler. İki çember $\theta = \theta_1$ ve $\theta = \theta_2$'dir.
:::

## Uyuyan topaç

Düşey bir eksenle hızlı dönen bir topaç hareketsiz duruyormuş gibi görünür ve ona uyuyan topaç denir. O zaman $\boldsymbol{\gamma} = \mathbf{e}_3$ ve $\boldsymbol{\Omega} = \Omega_3\mathbf{e}_3$ sabittir ve @eq:rigb-heavy geçerlidir. Euler açıları tam da burada başarısız olur, bu yüzden $\mathbf{M}$ ve $\boldsymbol{\gamma}$'yı kullanırız. $\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert$ ve $\lvert\boldsymbol{\Omega} - \Omega_3\mathbf{e}_3\rvert$, $t = 0$'da yeterince küçük olduklarında her $t \ge 0$ için istediğimiz kadar küçük kalıyorsa, dik dönmeye kararlı deriz.

::: proposition prop:rigb-sleeping-top (Bir topaç ne zaman uyuyabilir)
Bir Lagrange topacının $\Omega_3$ hızıyla dik dönmesi, $I_3^2\Omega_3^2 \ge 4I_1mgl$ ise kararlıdır, $I_3^2\Omega_3^2 < 4I_1mgl$ ise kararsızdır.
:::

::: proof
Kararlılığı burada gösteriyoruz; kararsızlık @exr:rigb-sleeping-top alıştırmasıdır. Herhangi bir hareket için $p = M_3$, $s = 1 - \gamma_3 \in [0, 2]$, $\mathbf{x} = (M_1, M_2)$ ve $\mathbf{y} = (\gamma_1, \gamma_2)$ olsun; o zaman $\lvert\mathbf{y}\rvert^2 = 1 - \gamma_3^2 = 2s - s^2$'dir. @prop:rigb-top-integrals gereğince şu sayı sabittir:
$$ V = \Bigl(E - \frac{p^2}{2I_3} - mgl\Bigr) - \frac{p}{2I_1}(M_z - p) = \frac{\lvert\mathbf{x}\rvert^2}{2I_1} - mgl\,s - \frac{p}{2I_1}(\mathbf{x} \cdot \mathbf{y} - ps) $$
Kareye tamamlayın ve $\lvert\mathbf{y}\rvert^2 = 2s - s^2$'yi kullanın:
$$ V = \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 + \Bigl(\frac{p^2}{4I_1} - mgl\Bigr)s + \frac{p^2}{8I_1}s^2 . $$ {#eq:rigb-sleeping-v}
$p_0^2 \ge 4I_1mgl$ olmak üzere $p_0 = I_3\Omega_3$ olsun ve bir hareket dik dönmenin yakınından başlasın. Hareketin $p$ sabiti $p_0$'a, $V$ ise $0$'a yakındır. $s$'nin katsayısı negatif olabilir, ama en az $-\eta$'dır; burada $\eta \ge 0$ istediğimiz kadar küçüktür. $s \le 2$ olduğundan @eq:rigb-sleeping-v, bütün anlarda, şunu verir:
$$ \frac{p^2}{8I_1}s^2 \le V + 2\eta , \qquad \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 \le V + 2\eta $$
$p_0$'a yakın $p$ için $p^2 \ge p_0^2/2 > 0$ olduğundan önce $s$, sonra $\mathbf{y}$, sonra da $\mathbf{x}$ küçük kalır. Demek ki $\boldsymbol{\gamma}$, $\mathbf{e}_3$'ün, $\boldsymbol{\Omega}$ ise $\Omega_3\mathbf{e}_3$'ün yakınında kalır.
:::

::: lean prop:rigb-sleeping-top
:::

Arnold kesin eşitsizliği ifade eder [@arnold1989, §31]. $s^2$'li terim sayesinde eşitlik durumu da kararlıdır.

::: example ex:rigb-sleeping-top (Eşiğin üstünde ve altında)
$I_1 = 1$, $I_3 = \frac12$ ve $mgl = 1$ olsun. Eşik $M_3^2 = 4$, yani $\Omega_3 = 4$'tür. $M_z = M_3$ alın. $w = \tan^2(\theta/2)$ ile etkin potansiyel şudur:
$$ U_{\mathrm{eff}} = mgl + \frac{M_3^2}{2I_1}\,w - 2mgl\,\frac{w}{1 + w} . $$ {#eq:rigb-sleeping-potential}
$M_3 = 2.5$ için $\theta$ ile birlikte büyür ve küçük bir hata küçük kalır. $M_3 = 1.6$ için önce azalır ve $1 + w = 4/1.6^2 = 1.5625$'te $mgl$ değerine geri gelir. Orada $\cos\theta = 2/(1 + w) - 1 = 0.28$ ve $\theta = 73.74°$'dir. Demek ki düşeyin yakınından başlayan bir topaç yaklaşık $74°$'ye kadar açılır ve geri döner. @fig:rigb-sleeping-top iki potansiyeli de gösteriyor.
:::

::: figure fig:rigb-sleeping-top {fig=c8-rigb-sleeping-top width=0.8}
$I_1 = mgl = 1$ için, $M_z = M_3$ olan dik bir topacın $U_{\mathrm{eff}}$ etkin potansiyeli. $\theta = 0$'da, $M_3 = 2.5$ için ve $M_3 = 2$ eşiğinde bir minimumu, $M_3 = 1.6$ için bir maksimumu vardır. Nokta, son eğrinin yeniden $mgl$ yüksekliğinde olduğu $73.74°$ açısını işaretler.
:::

::: check chk:rigb-top
1. @ex:rigb-top-release örneğindeki topaç, durgun eksenli aynı başlangıçla, öbür yöne dönüyor: $M_3 = -3$. Presesyonu hangi yöndedir?
2. Bir topaç için başlangıçta $\theta = \pi/2$, $M_3 \ne 0$ ile $M_z = 0$ ve $\theta' = 0$'dır. Eksen yatay kalır mı?
3. Topacın ağırlığı, biçimi aynı kalmak üzere, iki katına çıkarsa $\Omega_3$ eşik hızı hangi çarpanla değişmelidir?
:::
