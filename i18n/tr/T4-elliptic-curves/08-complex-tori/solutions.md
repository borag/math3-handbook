---
title: Çözümler
source: content/T4-elliptic-curves/08-complex-tori/solutions.md
source_hash: "af4ba27b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ctor-recall
1. $\Phi(z)$ için $Y = \wp'(z) = 0$ koşulu, @prop:ell-distinct-roots gereğince tam olarak üç yarım periyotta sağlanır: $\omega_1/2$, $\omega_2/2$ ve $(\omega_1 + \omega_2)/2$. 2. $z_1 + z_2 + z_3$ toplamı $\Lambda$ içindedir, bu yüzden $z_3 = -2z$ olur. Doğru eğriyi $\Phi(z)$ noktasında iki kez keser, yani orada teğettir. 3. Burada $a = -1$ ve $b = 0$ olduğundan $\Delta = -16(4a^3 + 27b^2) = -16 \cdot (-4) = 64$ bulunur. $X = x$ ve $Y = 2y$ ile $Y^2 = 4X^3 - 4X$ elde ederiz, yani $g_2 = 4$, $g_3 = 0$ ve $g_2^3 - 27g_3^2 = 64$.
:::

::: answer chk:ctor-uniformization
1. $a_6 = -2$ ve diğer bütün $a_i = 0$ için $b_2 = b_4 = 0$ ve $b_6 = -8$ bulunur. Böylece $c_4 = 0$ ve $c_6 = -216b_6 = 1728$ olur. Sonra $g_2 = 0$, $g_3 = 1728/216 = 8$, $\Delta = -27 \cdot 64 = -1728$ ve $j = 0$ elde edilir. 2. İki eğrinin de $j = 0$ olduğundan kafesleri @prop:ctor-homothetic-iso gereğince homotetiktir. $x = u^2x'$, $y = u^3y'$ değişimi $y^2 = x^3 + 1$ eğrisini $y'^2 = x'^3 + u^{-6}$ eğrisine götürür. Bu yüzden $u^6 = -\tfrac12$ olmalıdır, örneğin $u = i \cdot 2^{-1/6}$. Eğriler $\mathbb{Q}(i, 2^{1/6})$ üzerinde izomorftur. $\mathbb{R}$ üzerinde izomorf değildir, çünkü orada $u^6 < 0$ denkleminin çözümü yoktur. 3. @eq:ell-scaling gereğince $g_2(\Lambda') = (2i)^{-4}g_2(\Lambda) = g_2(\Lambda)/16$ ve $g_3(\Lambda') = (2i)^{-6}g_3(\Lambda) = -g_3(\Lambda)/64$ olur.
:::

::: answer chk:ctor-torsion
1. $E[5]$ kümesinin $25$ noktası vardır ve $O$ dışındaki hepsinin mertebesi tam olarak 5'tir. Yani $24$ nokta vardır. 2. Mertebesi 2 olan bir rasyonel $T$ noktasını her $\sigma$ sabit bırakır, bu yüzden her $\rho_2(\sigma)$, $T$ noktasının sıfırdan farklı vektörünü sabit bırakır. $\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z})$ içindeki mertebesi 3 olan bir eleman, sıfırdan farklı üç vektörü devirli olarak permüte eder ve hiçbirini sabit bırakmaz. Bu yüzden görüntüde değildir. 3. $(e_i, -\tfrac12)$ noktalarının üçü de gerçektir. Bu yüzden eşlenik alma her birini sabit bırakır ve $\rho_2$ altındaki görüntüsü birim matristir.
:::

::: answer chk:ctor-periods
1. Burada $a_1 = 0$ ve $a_3 = 1$ olduğundan $\omega = dx/(2y + 1)$ bulunur. $b_2 = 0$ olduğu için @eq:ctor-37a içindeki koordinatlar $X = x$ ve $Y = 2y + 1$ olur ve $\omega = dX/Y$ elde edilir. 2. İki parça da $\omega_1$ verir, yani oval de $3.1$ katkı yapar ve $\Omega_E = 6.2$ olur. 3. Kökler $1, 0, -1$ olduğundan $\sqrt{e_1 - e_3} = \sqrt2$ ve $\sqrt{e_1 - e_2} = 1$ bulunur. Üç AGM adımı $M = 1.19814023\ldots$ verir. Böylece $\omega_1 = \pi/M = 2.62205755\ldots$ ve $\Delta = 64 > 0$ olduğundan $\Omega_E = 2\omega_1 = 5.24411510\ldots$ olur.
:::

::: answer chk:ctor-real
1. $y^2 = x^3 - x$ için $\Delta = 64$ ve $y^2 + y = x^3 - x$ için $\Delta = 37$ olduğundan ikisi de dikdörtgensel kafese sahiptir. $y^2 = x^3 - 2$ için $\Delta = -1728$ olduğundan eşkenar dörtgensel kafese sahiptir. 2. Bunlar $\omega_1/2$ (dal $E^0(\mathbb{R})$ üzerinde, $X = e_1$), ile $\omega_2/2$ ve $(\omega_1 + \omega_2)/2$ (oval üzerinde, sırasıyla $X = e_3$ ve $X = e_2$) noktalarıdır. 3. @thm:ctor-real-components gereğince $E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z}$ olur ve bunun mertebesi 2 olan tek elemanı $\tfrac12$'dir. Kübik açısından bakılırsa, kübiğin bir gerçek kökü ve iki karmaşık eşlenik kökü vardır.
:::

::: answer chk:ctor-maps
1. @thm:ctor-maps gereğince bir izomorfizma için $\alpha\Lambda = \Lambda$ gerekir ve o zaman $|\alpha|^2 = [\Lambda : \alpha\Lambda] = 1$ olur. $\Lambda$ içinde mutlak değeri 1 olan $\alpha$ sayıları $\pm1$ ve $\pm i$'dir ve her biri $\alpha\Lambda = \Lambda$ koşulunu sağlar. 2. $R_2$ fonksiyonunun derecesi 4'tür ve $\phi_2 = x^4 - 2ax^2 - 8bx + a^2$ ile $\psi_2^2 = 4y^2$ olduğundan $R_2 = (x^4 - 2ax^2 - 8bx + a^2)/\big(4(x^3 + ax + b)\big)$ yazılır. 3. $\alpha\Lambda \subseteq \Lambda$ ise $\alpha = \alpha \cdot 1 \in \Lambda$ olur, yani $a, b \in \mathbb{Z}$ için $\alpha = a + b\sqrt2\,i$ biçimindedir. Tersine böyle bir $\alpha$ için $\alpha \cdot \sqrt2\,i = -2b + a\sqrt2\,i \in \Lambda$ olur. Cevap, $\mathbb{Z} + \mathbb{Z}\sqrt2\,i$ içindeki her $\alpha$'dır.
:::

::: answer chk:ctor-link-g3
1. $\mathbb{C}/\Lambda$ cinsi 1 olan bir yüzeydir, bu yüzden @prop:ggb-genus-chi gereğince $\chi = 2 - 2 \cdot 1 = 0$ olur. 2. Evet. $(3x^2, 3y^2, -3z^2)$ gradyanı yalnızca $0$ noktasında sıfır olur, yani kübik tekil değildir. $[1 : 0 : 1]$ noktasında teğet $x = z$ doğrusudur ve eğriyi $y^3 = 0$ olduğu yerde keser. Bu yüzden nokta rasyonel bir bükümdür. Sonra @thm:glaw-cubic-to-weierstrass, $\mathbb{Q}$ üzerinde bir Weierstrass denklemi verir.
:::

## Alıştırmalar

::: solution exr:ctor-square-two-torsion
Noktalar $0$, $\tfrac12$, $\tfrac i2$ ve $\tfrac{1 + i}2$ noktalarıdır. $i$ ile çarpma, $\tfrac12$ noktasını $\tfrac i2$ noktasına, $\tfrac i2$ noktasını da $-\tfrac12 \equiv \tfrac12$ noktasına götürür. $\tfrac{1 + i}2$ noktasını $\tfrac{i - 1}2 \equiv \tfrac{1 + i}2$ noktasına götürür. Yani $0$ ve $\tfrac{1 + i}2$ sabit kalır, diğer ikisi yer değiştirir.
:::

::: solution exr:ctor-j-1728
$a = -1$, $b = 0$ için $c_4 = -48a = 48$, $c_6 = -864b = 0$ ve $\Delta = 64$ bulunur. Böylece $j = 48^3/64 = 110592/64 = 1728$ olur. $\Lambda = \mathbb{Z} + \mathbb{Z}i$ için @eq:ell-scaling, $g_3(i\Lambda) = i^{-6}g_3(\Lambda) = -g_3(\Lambda)$ verir. $i\Lambda = \Lambda$ olduğundan bu, $g_3 = -g_3$ demektir, yani $g_3 = 0$. Sonra $g_2^3 - 27g_3^2 \neq 0$ olduğundan $g_2 \neq 0$ olur ve $j = 1728g_2^3/g_2^3 = 1728$ bulunur.
:::

::: solution exr:ctor-order-four
$E[4]$ kümesinin $16$ noktası, $E[2]$ kümesinin $4$ noktası vardır. Bu yüzden $12$ noktanın mertebesi tam olarak 4'tür. $y^2 = x^3 - x$ için $\Delta = 64 > 0$ olduğundan @thm:ctor-real-components gereğince $E(\mathbb{R})[4] \cong \mathbb{Z}/4\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ olur. Bu grubun 8 elemanı vardır ve bunların 4'ünün mertebesi 2'yi böler. Yani 4 gerçek noktanın mertebesi 4'tür. Bunlar $x = 1 \pm \sqrt2$ olan noktalardır. Bu noktalar @exr:ctor-r2 içindeki $R_2(x) = 1$ denklemini sağlar, yani $2P = (1, 0)$ olur.
:::

::: solution exr:ctor-rhombic-example
$m + n(\tfrac12 + i) = (m + \tfrac n2) + ni$ elemanı, $n = 0$ olduğunda gerçektir. Yani $\Lambda \cap \mathbb{R} = \mathbb{Z}$. $m = -n/2$ olduğunda sanaldır, bu yüzden $n = 2k$ olur ve $\Lambda \cap i\mathbb{R} = \mathbb{Z}\,2i$ bulunur. $1, \tfrac12 + i$ tabanı, @lem:ctor-real-lattice içinde $v = 1$ alınarak eşkenar dörtgenseldir. @thm:ctor-real-components gereğince $\Delta < 0$ olur.
:::

::: solution exr:ctor-lean-1728
$g_3 = 0$ iken $27 \cdot 0^2$ terimi kaybolur ve $g_2^3 \neq 0$ sadeleşir.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.Tactic.NormNum

example (g₂ : ℂ) (h : g₂ ≠ 0) :
    1728 * g₂ ^ 3 / (g₂ ^ 3 - 27 * 0 ^ 2) = 1728 := by
  have h3 : g₂ ^ 3 ≠ 0 := pow_ne_zero 3 h
  norm_num [h3]
```
:::

::: solution exr:ctor-square-lattice
Burada $g_2 = 4$ ve $g_3 = 0$ olur ve @thm:ctor-j-agree gereğince bu değişmezlere sahip tek bir kafes vardır. $\Lambda_0 = \mathbb{Z} + \mathbb{Z}i$ olsun. @exr:ctor-j-1728 gereğince $g_3(\Lambda_0) = 0$ olur. $c > 0$ için @eq:ell-scaling, $g_2(c\Lambda_0) = c^{-4}g_2(\Lambda_0)$ ve $g_3(c\Lambda_0) = 0$ verir. Bu yüzden $c\Lambda_0$ kafesi, $c^4 = g_2(\Lambda_0)/4 \approx 47.2682$ olduğunda, yani $c = \varpi \approx 2.6221$ için aradığımız kafestir.
:::

::: solution exr:ctor-agm-x3-x
Kafes biçimi $Y^2 = 4X^3 - 4X$ olup kökleri $1, 0, -1$ ve $\Delta = 64 > 0$ değerindedir. $a_0 = \sqrt2 = 1.41421356$ ve $b_0 = 1$ ile başlayın.

| $n$ | $a_n$ | $b_n$ | $a_n - b_n$ |
| --- | --- | --- | --- |
| 1 | 1.2071067812 | 1.1892071150 | 0.018 |
| 2 | 1.1981569481 | 1.1981235215 | 3.3e-5 |
| 3 | 1.1981402348 | 1.1981402347 | 1.2e-10 |

Ortalama $b_n$ ile $a_n$ arasındadır. Bu yüzden üç adımdan sonra sırasıyla yaklaşık 2, 5 ve 10 basamak doğrudur. Sonra $\omega_1 = \pi/M = 2.6220575543$ ve $\Omega_E = 2\omega_1 = 5.2441151086$ bulunur.
:::

::: solution exr:ctor-three-torsion-grid
Izgara $\{(a + bi)/3 : 0 \leq a, b \leq 2\}$ kümesidir ve $0$ dışındaki 8 noktanın mertebesi 3'tür. Mertebesi 3 olan her alt grup $\{0, P, -P\}$ biçimindedir ve bu noktalardan 2 tanesini içerir. Bu yüzden $8/2 = 4$ alt grup vardır. Bunlar $\tfrac13$, $\tfrac i3$, $\tfrac{1 + i}3$ ve $\tfrac{1 + 2i}3$ ile üretilir. Dikdörtgensel gerçek bir kafes için @thm:ctor-real-components gereğince $E(\mathbb{R})[3] \cong \mathbb{Z}/3\mathbb{Z}$ olur. Yani mertebesi 3 olan 2 nokta gerçektir: $\psi(\omega_1/3)$ ve $\psi(2\omega_1/3)$.
:::

::: solution exr:ctor-x3-minus-2
Burada $\Delta = -16 \cdot 27 \cdot 4 = -1728 < 0$ olur. @thm:ctor-real-components gereğince $E(\mathbb{R})$ tek parçadır ve kafes eşkenar dörtgenseldir. Mertebesi 2 olan gerçek nokta $\psi(\omega_1/2)$ noktasıdır. Bunun $x$-koordinatı $x^3 - 2$ polinomunun gerçek köküdür, yani nokta $(2^{1/3}, 0)$ noktasıdır.
:::

::: solution exr:ctor-r2
$a = -1$ ve $b = 0$ için @prop:ctor-multiplication-n şunu verir:
$$ R_2(x) = \frac{x^4 + 2x^2 + 1}{4(x^3 - x)} = \frac{(x^2 + 1)^2}{4x(x^2 - 1)} . $$
Pay ve payda aralarında asaldır ve dereceleri 4 ile 3'tür, bu yüzden derece 4 olur. $2P = (0, 0)$ olan noktalar için $R_2(x) = 0$ olur, yani $x = \pm i$. $x = i$ için $y^2 = -2i$ bulunur, yani $y = \pm(1 - i)$. $x = -i$ için $y^2 = 2i$ bulunur, yani $y = \pm(1 + i)$. Bu dört noktanın mertebesi 4'tür.
:::

::: solution exr:ctor-37a-compute
`PeriodsBig` şunu verir:
$$ \begin{gathered} \omega_1 = 2.9934586462319596298\ldots , \quad \omega_2 = 2.4513893819867900609\ldots\,i , \\ \Omega_E = 2\omega_1 = 5.9869172924639192597\ldots . \end{gathered} $$
@eq:ctor-37a gereğince kafes biçimi $Y^2 = 4X^3 - 4X + 1$ olup $g_2 = 4$ ve $g_3 = -1$ değerlerine sahiptir. @eq:ell-roots gereğince kökleri, $\wp$ fonksiyonunun yarım periyotlardaki değerleridir. $e_1 = 0.837565435283323035444$ noktasında $4x^3 - 4x + 1$ kübiğinin büyüklüğü $10^{-20}$'nin altındadır ve hesap bunu doğrular. `Wp(w1/2, w1, w2, 4, -1)` çağrısı $0.8375654352833276$ döndürür ve bu değer $e_1$ ile $10^{-14}$ hassasiyetle örtüşür (`TestWp`).
:::

::: solution exr:ctor-torsion-galois
$\mathbb{Z}^2$ kümesinden $E[n]$ kümesine giden $(a, b) \mapsto \psi((a\omega_1 + b\omega_2)/n)$ dönüşümü, $\psi$ bir homomorfizma olduğundan homomorfizmadır. Örtendir, çünkü $\tfrac1n\Lambda$ içindeki her nokta bu biçimdedir. Çekirdeği $n\mathbb{Z}^2$ kümesidir, çünkü $(a\omega_1 + b\omega_2)/n \in \Lambda$ ancak ve ancak $n \mid a$ ve $n \mid b$ ise sağlanır. Böylece $(a, b) \mapsto aP_1 + bP_2$, $(\mathbb{Z}/n\mathbb{Z})^2$ grubundan bir izomorfizmadır. Bu grupta $(a, b)$ elemanının mertebesi $n/\gcd(a, b, n)$ olur. Bu mertebe ancak ve ancak $\gcd(a, b, n) = 1$ ise tam olarak $n$'dir. $n = p$ için böyle $p^2 - 1$ nokta vardır. $n = p^2$ için mertebesi tam olarak $p^2$ olan noktalar $E[p]$ dışındakilerdir, yani $p^4 - p^2$ nokta vardır.
:::

::: solution exr:ctor-automorphisms
0'ı sabit bırakan holomorf bir birebir örten dönüşüm, @thm:ctor-maps gereğince $\alpha\Lambda \subseteq \Lambda$ olan ve çekirdeği aşikâr olan bir $z \mapsto \alpha z$ dönüşümüdür. Yani $[\Lambda : \alpha\Lambda] = 1$ olur, yani $\alpha\Lambda = \Lambda$ ve $|\alpha|^2 = 1$. Tersine böyle bir $\alpha$ için ters dönüşüm $z \mapsto \alpha^{-1}z$ olur. @sec:ctor-maps gereğince $\alpha$, $t = \alpha + \bar\alpha \in \mathbb{Z}$ ve $|t| \leq 2$ olmak üzere $T^2 - tT + \alpha\bar\alpha = T^2 - tT + 1$ polinomunun köküdür. $t = \pm2$ için $\pm1$, $t = 0$ için $\pm i$, $t = \pm1$ için ise ilkel üçüncü ve altıncı dereceden birim kökler bulunur. Grup, birim çemberin sonlu bir alt grubudur, dolayısıyla devirlidir. $i$ elemanını ve üçüncü dereceden bir $\rho$ birim kökünü aynı anda içeremez, çünkü $i\rho$ elemanının mertebesi 12'dir. $-\Lambda = \Lambda$ olduğundan her zaman $-1$ elemanını içerir, bu yüzden mertebesi çift sayıdır: 2, 4 ya da 6. $i\Lambda = \Lambda$ ise @exr:ctor-j-1728 alıştırmasındaki gibi $g_3(\Lambda) = 0$ olur. $\rho\Lambda = \Lambda$ ise $g_2(\rho\Lambda) = \rho^{-4}g_2(\Lambda)$ eşitliğinden $g_2 = 0$ çıkar. $\mathbb{Z} + \mathbb{Z}i$ ya da $\mathbb{Z} + \mathbb{Z}\rho$ kafesini sıfırdan farklı aynı değişmeze ölçeklendirin ve @thm:ctor-j-agree içindeki teklik sonucunu kullanın. O zaman mertebe, ancak ve ancak kafes $\mathbb{Z} + \mathbb{Z}i$ ile homotetik ise 4, ancak ve ancak kafes $\mathbb{Z} + \mathbb{Z}\rho$ ile homotetik ise 6 olur.
:::

::: solution exr:ctor-j-short-form
@alg:glaw-short-form, $a = -c_4/48$ ve $b = -c_6/864$ olmak üzere $y^2 = x^3 + ax + b$ denklemine giden izin verilebilir bir $[1, r, s, t]$ değişimi verir. @prop:glaw-delta-scale ile $u = 1$ için bu değişim $c_4$, $c_6$ ve $\Delta$ değerlerini korur, yani $j$ değerini de korur. $X = x$ ve $Y = 2y$ ile kısa biçim $Y^2 = 4X^3 + 4aX + 4b$ olur. Böylece $g_2 = -4a = c_4/12$ ve $g_3 = -4b = c_6/216$ bulunur ve şu eşitlik elde edilir:
$$ j(\Lambda) = \frac{1728g_2^3}{g_2^3 - 27g_3^2} = \frac{1728 \cdot (-64a^3)}{-64a^3 - 432b^2} = 1728\,\frac{4a^3}{4a^3 + 27b^2} , $$
@eq:glaw-j-short gereğince bu, $j(E)$ değeridir.
:::

::: solution exr:ctor-real-count
Mertebesi 2 olan bir noktada $Y = 0$ olur, yani nokta ancak ve ancak $X$ değeri $f(X) = 4X^3 - g_2X - g_3$ polinomunun gerçek bir kökü ise gerçektir. Bu kübiğin katsayıları gerçektir ve kökleri farklıdır. Diskriminantı $\Delta/16$ pozitifse üç gerçek kökü vardır. Negatifse bir gerçek kökü ve bir eşlenik çifti vardır. @thm:ctor-real-components ispatının simit üzerindeki ilk kısmı $\Delta$ değerini kullanmaz. Dikdörtgensel bir kafes için mertebesi 2 olan üç gerçek noktalı $E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubunu, eşkenar dörtgensel bir kafes için ise mertebesi 2 olan tek bir gerçek noktalı $\mathbb{R}/\mathbb{Z}$ grubunu verir. Sayımları karşılaştırırsak, kafes ancak ve ancak $\Delta > 0$ ise dikdörtgenseldir.
:::

::: solution exr:ctor-halving
$\Delta < 0$ ise $E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} = E^0(\mathbb{R})$ olur ve her $t$ için $t = 2 \cdot (t/2)$ yazılır. $\Delta > 0$ ise $E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ olur ve iki katını alma $(t, \varepsilon)$ elemanını $(2t, 0)$ elemanına götürür. Görüntüsü $\mathbb{R}/\mathbb{Z} \times \{0\} = E^0(\mathbb{R})$ olur. $y^2 + y = x^3 - x$ için $(0, 0)$ noktasında $X = 0 \in [e_3, e_2]$ olduğundan nokta ovaldedir. $(0, 0) = 2Q$ olacak biçimde rasyonel bir $Q$ olsaydı, $Q$ gerçek olurdu ve $2Q \in E^0(\mathbb{R})$ olurdu, bu ise yanlıştır.
:::

::: solution exr:ctor-abel1827b
(a) $du/ds = (1 - s^4)^{-1/2}$ olduğundan ters fonksiyon için $s'(u) = \sqrt{1 - s^4}$ olur, yani $s'^2 = 1 - s^4$. (b) $X = t^{-2}$ ile $dX = -2t^{-3}\,dt$ ve $\sqrt{4X^3 - 4X} = 2t^{-3}\sqrt{1 - t^4}$ olur. $t$, $0$'dan $s$'ye giderken $X$, $\infty$'dan $s^{-2}$'ye iner. Bu yüzden $u(s) = \int_{1/s^2}^\infty dX/\sqrt{4X^3 - 4X}$ olur. (c) $Y^2 = 4X^3 - 4X$ kafesi için kökler $1, 0, -1$'dir ve $\wp$ fonksiyonu $(0, \omega_1/2]$ üzerinde $\infty$'dan $e_1 = 1$'e azalır, orada $\wp' = -\sqrt{f(\wp)}$ olur. $du = -d\wp/\sqrt{f(\wp)}$ ifadesini integre etmek orada $u = \int_{\wp(u)}^\infty dX/\sqrt{f(X)}$ verir. $\wp(u)$ ve $1/s(u)^2$ aynı azalan fonksiyonun tersini aldığından eşittir. $s = 1$ için $u(1) = \int_1^\infty dX/\sqrt f = \omega_1/2$ bulunur ve @exr:ctor-square-lattice gereğince $\omega_1 = \varpi$ olur. (d) $1/\wp$ fonksiyonu, $\varpi(\mathbb{Z} + \mathbb{Z}i)$ için meromorf ve eliptiktir ve $(0, \varpi/2]$ üzerinde $s^2$ fonksiyonuna eşittir. Yani $s^2$ fonksiyonunun genişletilmesidir.
:::

::: solution exr:ctor-eisenstein1847
(a) @prop:ell-lattice-sum gereğince $\sum'|\omega|^{-k}$ toplamı $k \geq 3$ için yakınsar. Kompakt bir kümede sonlu sayıda $\omega$ dışında hepsi için $|z - \omega| \geq |\omega|/2$ olur. Bu yüzden sonlu sayıda terim çıkarılınca seri orada düzgün yakınsar ve $E_k$ meromorftur. $z$ yerine $z + \omega_0$ yazmak terimleri permüte eder, yani $E_k$ eliptiktir. @eq:ell-wp serisinin terim terim türevi, @eq:ell-wp-prime eşitliğindeki gibi $\wp' = -2E_3$ verir. (b) $\omega \mapsto -\omega$ dönüşümü $\Lambda \setminus \{0\}$ kümesini permüte eder, bu yüzden $G_k = (-1)^kG_k$ olur ve tek sayı olan $k$ için $G_k = 0$ bulunur. (c) $G_4(\Lambda_\tau) = \sum'(m\tau + n)^{-4}$ toplamını $m$'ye göre ayırın. $m = 0$ olan terimler $2\zeta(4) = \pi^4/45$ verir. Üs çift sayı olduğundan $m$ ve $-m$ olan terimler eşittir. Lipschitz formülü, $\tau$ yerine $m\tau$ alınarak şunu verir:
$$ G_4 = \frac{\pi^4}{45} + 2 \cdot \frac{16\pi^4}{6}\sum_{m, r \geq 1} r^3q^{mr} = \frac{\pi^4}{45}\Big(1 + 240\sum_{N \geq 1}\sigma_3(N)q^N\Big) , $$
çünkü $\tfrac{16}{3} \cdot 45 = 240$. Sonra $g_2(\Lambda_\tau) = 60G_4 = \tfrac{4\pi^4}{3}(1 + 240\sum\sigma_3(N)q^N)$ olur. @eq:ell-scaling gereğince $g_2(\omega_1\Lambda_\tau) = \omega_1^{-4}g_2(\Lambda_\tau)$ ve $\tfrac{4\pi^4}{3} = (2\pi)^4/12$ olur. Bu, @eq:ctor-q-series eşitliğidir.
:::
