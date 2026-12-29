---
title: Denge yoğunluğu
source: content/N24-integral-equations/05-boundary-integral-equations/07-layr-capacity.md
source_hash: "201ee4bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesiti $\Gamma$ olan uzun bir metal silindir alın ve uzunluğunun her birimine bir birim yük koyun. Yükler, metal boyunca üzerlerine hiçbir kuvvet etki etmeyinceye kadar hareket eder. O zaman potansiyel $\Gamma$ üzerinde sabittir, dolayısıyla $\Omega$'da da sabittir. Bu yükün yoğunluğu, @thm:layr-neumann içindeki $\psi_0$ fonksiyonudur. İç Neumann probleminin denkleminin iki çözümünün farkı onun bir katıdır ve dış Dirichlet probleminde sonsuzdaki değeri o vermişti.

::: theorem thm:layr-equilibrium (Denge yoğunluğu) {lean="none: the library has no layer potentials and no logarithmic capacity"}
1. $K'\psi_0 = - \frac12 \psi_0$ ve $\int_\Gamma \psi_0 \, ds = 1$ olan tam olarak bir $\psi_0 \in C(\Gamma)$ vardır.
2. $S_0\psi_0$ potansiyelinin $\Omega \cup \Gamma$ üzerinde sabit bir $V$ değeri vardır. $\psi \in C(\Gamma)$'nın $S_0\psi$ potansiyeli $\Gamma$ üzerinde sabitse $\psi$, $\psi_0$'ın bir katıdır.
3. $\psi_0$ gerçektir ve bütün $y \in \Gamma$ için $\psi_0(y) > 0$'dır.
4. $\Gamma$ üzerinde $S_0\psi = 0$ denkleminin $C(\Gamma)$'da yalnızca $\psi = 0$ çözümü olması için ancak ve ancak $V \ne 0$ olmalıdır.
:::

::: proof
*Madde 1*, @thm:layr-neumann içindedir.

*Madde 2.* $v = S_0\psi_0$ olsun. O zaman $\partial_n^{\mathrm{in}} v = K'\psi_0 + \frac12 \psi_0 = 0$'dır, dolayısıyla $v$, @lem:layr-parallel gereğince $\Omega$'da, süreklilik gereğince $\Gamma$ üzerinde sabittir. Şimdi $S_0\psi$, $\Gamma$ üzerinde sabit olsun. @cor:harm-uniqueness gereğince $\Omega$'da sabittir, dolayısıyla $K'\psi + \frac12 \psi = \partial_n^{\mathrm{in}} S_0\psi = 0$'dır. @thm:layr-neumann içindeki madde 1 gereğince $\psi$, $\psi_0$'ın bir katıdır.

*Madde 3.* $K'$'nin çekirdeği gerçektir, dolayısıyla $\psi_0$'ın karmaşık eşleniği, $\psi_0$ ile aynı iki özelliği taşır. Buradan $\psi_0$ gerçektir. Dışarıda $v$'yi $V$ sabitiyle karşılaştırırız. @eq:layr-single-infinity gereğince $|x| \to \infty$ iken $v(x) \to -\infty$'dur ve $\Gamma$ üzerinde $v = V$'dir. Demek ki her büyük çember üzerinde $v \le V$'dir ve @thm:harm-maximum gereğince $\Omega'$'nın çemberin içindeki parçasında da öyledir. Buradan $\Omega'$'da $v \le V$'dir. $v$, $\Omega'$'nın bir noktasında $V$ değerini alsaydı, orada bir maksimumu olurdu ve bağlantılı $\Omega'$ kümesinde sabit olurdu. Demek ki $\Omega'$'da $v < V$'dir.

$y \in \Gamma$, $0 < \varepsilon < \varepsilon_0$ ve $z = y + \varepsilon \, n(y)$ olsun. @lem:layr-tube içindeki madde 4 gereğince $z$ çevresindeki $\varepsilon$ yarıçaplı kapalı disk, $\Gamma$ ile yalnızca $y$'de kesişir ve kalanı $\Omega'$'nın içindedir. $|x - z| = \frac\varepsilon2$ çemberi üzerinde sürekli $V - v$ fonksiyonunun pozitif bir $\eta$ minimumu vardır. Şu fonksiyon,
$$ h(x) = V - \frac{\eta}{\log 2} \, \log \frac{\varepsilon}{|x - z|} $$
$x \ne z$ için harmoniktir ve değeri $|x - z| = \varepsilon$ çemberi üzerinde $V$, $|x - z| = \frac\varepsilon2$ çemberi üzerinde $V - \eta$'dır. Demek ki iki çember üzerinde de $v \le h$'dir ve @thm:harm-maximum gereğince çemberlerin arasında da öyledir. $0 < s < \frac\varepsilon2$ ile $x = y + s \, n(y)$ için $|x - z| = \varepsilon - s$'dir ve
$$ \frac{V - v(x)}{s} \ge \frac{\eta}{s \log 2} \, \log \frac{\varepsilon}{\varepsilon - s} \ge \frac{\eta}{\varepsilon \log 2} . $$
$s \to 0$ iken sol taraf, normal üzerinde ortalama değer teoremi gereğince $- \partial_n^{\mathrm{ex}} v(y)$'ye yakınsar. $\partial_n^{\mathrm{ex}} v = K'\psi_0 - \frac12 \psi_0 = - \psi_0$'dır. Demek ki $\psi_0(y) \ge \frac{\eta}{\varepsilon \log 2} > 0$'dır.

*Madde 4.* $V = 0$ ise $\Gamma$ üzerinde $S_0\psi_0 = 0$'dır. $V \ne 0$ ise ve $\Gamma$ üzerinde $S_0\psi = 0$ ise madde 2 gereğince $\psi = a \psi_0$'dır. Demek ki $a V = 0$ ve $a = 0$'dır.
:::

$\psi_0$ fonksiyonuna $\Gamma$'nın **denge yoğunluğu** (equilibrium density) denir. $V$ sayısı uzunluk birimine bağlıdır, çünkü $\log$ bağlıdır. Onu bir diskin potansiyeli gibi yazmak yaygındır: $\Gamma$'nın **logaritmik kapasite**si (logarithmic capacity), şunu sağlayan pozitif $c(\Gamma)$ sayısıdır:
$$ V = \frac{1}{2\pi} \log \frac{1}{c(\Gamma)} , \qquad c(\Gamma) = e^{-2\pi V} . $$ {#eq:layr-capacity}

@eq:layr-single-infinity gereğince $\psi_0$'ın potansiyeli uzakta $\frac{1}{2\pi} \log \frac{1}{|x|}$'e yakındır. Demek ki $\frac{1}{2\pi} \log \frac{|x|}{c(\Gamma)}$, küçük bir hata farkıyla, $\Gamma$ ile uzak bir $x$ noktası arasındaki potansiyel farkıdır. İki örnek hesaplıyoruz.

::: example ex:layr-capacity-disc (Bir disk)
$r$ yarıçaplı bir çember üzerinde $K$'nin çekirdeği sabittir, dolayısıyla $K' = K$ ve $K'1 = -\frac12$'dir. Demek ki $\psi_0 = \frac{1}{2\pi r}$'dir ve $S_0\psi_0$'ın merkezdeki değeri $V = \frac{1}{2\pi} \log \frac1r$'dir. Bir çemberin kapasitesi yarıçapıdır.
:::

::: example ex:layr-capacity-ellipse (Bir elips üzerindeki yük)
$a \ge b > 0$ olmak üzere $\gamma(t) = (a \cos t, b \sin t)$ olsun. @ex:layr-opening gereğince $k(\gamma(t), \gamma(\tau)) \, |\gamma'(\tau)|$ fonksiyonu yalnızca $t + \tau$'ya bağlıdır. Ona $p(t + \tau)$ deriz. Bir periyot üzerindeki integrali $K1 = - \frac12$'dir. $\psi(\gamma(t)) = \frac{1}{2\pi |\gamma'(t)|}$ olsun; bu, $\psi \, ds = \frac{dt}{2\pi}$ demektir. O zaman
$$ (K'\psi)(\gamma(t)) = \int_0^{2\pi} \frac{p(t + \tau)}{|\gamma'(t)|} \, \frac{d\tau}{2\pi} = - \frac12 \cdot \frac{1}{2\pi |\gamma'(t)|} . $$
Demek ki $\psi$ denge yoğunluğudur:
$$ \psi_0(\gamma(t)) = \frac{1}{2\pi \sqrt{a^2 \sin^2 t + b^2 \cos^2 t}} . $$ {#eq:layr-ellipse-equilibrium}
En büyük değeri, uzun eksenin uçlarında $\frac{1}{2\pi b}$; en küçük değeri, kısa eksenin uçlarında $\frac{1}{2\pi a}$'dır. $a = 2$ ve $b = 1$ için bunlar .1592 ve .0796'dır (@fig:layr-equilibrium).

Kapasite için potansiyeli 0'da hesaplarız. Karmaşık sayı olarak, $q = \frac{a - b}{a + b}$ ile $\gamma(t) = a \cos t + i b \sin t = \frac{a + b}{2} \, e^{it} \, (1 + q e^{-2it})$'dir. Demek ki
$$ V = - \frac{1}{2\pi} \int_0^{2\pi} \log|\gamma(t)| \, \frac{dt}{2\pi} = - \frac{1}{2\pi} \log \frac{a + b}{2} - \frac{1}{2\pi} \int_0^{2\pi} \log|1 + q e^{-2it}| \, \frac{dt}{2\pi} . $$
$\log|1 + qz|$ fonksiyonu $|z| < \frac1q$ için harmoniktir. Son integral, onun birim çember üzerindeki ortalamasıdır, dolayısıyla @thm:harm-mean-value gereğince $\log 1 = 0$'dır. Elipsin kapasitesi şudur:
$$ c(\Gamma) = \frac{a + b}{2} . $$ {#eq:layr-ellipse-capacity}
$b \to 0$ iken elips, uzunluğu $2a$ olan bir doğru parçasına dönüşür ve kapasite $\frac a2$'ye, yani uzunluğun dörtte birine yakınsar.
:::

::: figure fig:layr-equilibrium {fig=n24-layr-equilibrium width=0.98}
Eğrinin çevresinde bir şeridin genişliği olarak denge yoğunluğu. Solda: yarı eksenleri 2 ve 1 olan elips. Sağda: köşeleri yuvarlatılmış bir kare, $\gamma(t) = e^{it} - \frac19 e^{-3it}$. Yoğunluk köşelerde .239, kenarların ortasında .119'dur.
:::

Yükler birbirini iter, bu yüzden eğrinin, yükün kalanından uzak olduğu yerlerde toplanırlar. Yuvarlatılmış karede $\psi_0$'ın köşelerdeki değeri, kenarların ortasındaki değerinin iki katıdır. @exr:layr-dilation, kapasitenin ölçekle nasıl değiştiğini gösterir.

::: pitfall pit:layr-capacity-one (Kapasite 1)
Dirichlet problemi bir tek tabakayla da çözülebilir: $\Gamma$ üzerinde $S_0\psi = f$. @thm:layr-equilibrium içindeki madde 4 gereğince $c(\Gamma) \ne 1$ ise bu denklemin en çok bir çözümü vardır. $c(\Gamma) = 1$ ise $\Gamma$ üzerinde $S_0\psi_0 = 0$'dır ve denklem bozulur: $\psi$ ile birlikte $\psi + a\psi_0$ da bir çözümdür ve $f = 1$ için hiçbir çözüm yoktur. Birim çember böyle bir eğridir; yarı eksenleri 1.5 ve .5 olan elips ve @fig:layr-equilibrium içindeki yuvarlatılmış kare de öyledir. O hâlde metreyle ölçülen bir eğri için çalışan bir program, aynı eğri için başka bir birimle çalışmayabilir. $c(\Gamma) \ne 1$ ve pürüzsüz $f$ için bir çözüm vardır. Bu, birinci tür bir denklemdir ve teorisi Kısım 7.6'dadır.
:::

Bu kutudaki, $f = 1$ ve $V = 0$ için olan iddianın ispatı kısadır. $\Gamma$ üzerinde $S_0\psi = 1$ ise teoremin 2. maddesi gereğince $\psi = a\psi_0$ ve $S_0\psi = aV = 0$'dır.

::: check chk:layr-capacity
1. Bir eğri için $V = .1$'dir. Logaritmik kapasitesi nedir? $\Gamma$ üzerinde $S_0\psi = 0$ olan bir $\psi \ne 0$ yoğunluğu var mıdır?
2. $f$ sınır değerleri $1 \le f \le 3$'ü sağlıyor. $\Gamma$'nın dışındaki sınırlı çözümün sonsuzdaki limiti hangi değerleri alabilir?
3. $c(\Gamma) \ne 1$ ise $\Gamma$ üzerinde $S_0\psi = 1$ olan bir $\psi$ yoğunluğunun var olduğunu gösterin ve toplam yükünü bulun.
:::
