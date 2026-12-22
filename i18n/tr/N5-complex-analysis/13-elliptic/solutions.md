---
title: Çözümler
source: content/N5-complex-analysis/13-elliptic/solutions.md
source_hash: "c8a28521"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ell-lattices
(a) Hayır. $a(1 + i) + b(1 - i) = 1$ denklemi $a + b = 1$ ve $a - b = 0$ ister, yani $a = b = \frac12$ olur ve $1$ birinci kümede değildir. Birinci küme, $m + n$ çift olan $m + ni$ sayılarının kafesidir ve $\mathbb{Z} + \mathbb{Z} i$ içinde indeksi $2$'dir. (b) $A = |\operatorname{Im}(2 (1 + 3i))| = 6$ ve $h = 6/\sqrt{10} \approx 1.897$. (c) $2 - 3i$ çıkarın: nokta $\frac12 + \frac23 i$ olur.
:::

::: answer chk:ell-liouville
(a) $f - 5$ fonksiyonuna uygulanan @thm:ell-zeros-poles gereğince katlılıkla sayılan üç çözüm vardır. (b) @thm:ell-abel gereğince sıfırların toplamı $3b$ ile denktir. (c) Hayır. $P_a$ içindeki rezidülerin toplamı $1 \ne 0$ olurdu ve bu @thm:ell-residue-sum ile çelişir.
:::

::: answer chk:ell-wp
(a) $\wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5)$. (b) $\omega$, $\Lambda$ üzerinde dolaşırken $i\omega$ da dolaşır. $(iz - i\omega)^{-2} = -(z - \omega)^{-2}$ ve $(i\omega)^{-2} = -\omega^{-2}$ olduğundan @eq:ell-wp içindeki her terimin işareti değişir, yani $\wp(iz) = -\wp(z)$. Ayrıca $G_6(\Lambda) = G_6(i\Lambda) = i^{-6} G_6(\Lambda) = -G_6(\Lambda)$ olur, yani $G_6 = 0$. Son olarak $i \cdot \frac{1 + i}{2} = \frac{1 + i}{2} - 1$ olduğundan $e_2 = \wp(\frac{1 + i}{2}) = -e_2$ ve $e_2 = 0$.
:::

::: answer chk:ell-differential-equation
(a) $4(x - e_1) x (x + e_1) = 4x^3 - 4 e_1^2 x$ açılımı $g_2 = 4 e_1^2$ ve $g_3 = 0$ verir. (b) $g_2 \approx 4 \cdot 6.8752^2 \approx 189.07$. (c) @eq:ell-wp-second gereğince $\wp''(\frac12) = 6 e_1^2 - \frac{g_2}{2} = 4 e_1^2 \approx 189.07$.
:::

::: answer chk:ell-curves
(a) Burada $g_2 = 4$ ve $g_3 = -4$, yani $g_2^3 - 27 g_3^2 = 64 - 432 = -368 \ne 0$. (b) $P$ ve $Q$ noktalarından geçen doğru $y = 2$'dir, yani $m = 0$ ve üçüncü noktanın $x$ değeri $0 - 0 - 1 = -1$ olur. Böylece $R = (-1, 2)$ eğri üzerindedir ve $P + Q = (-1, -2)$. (c) $P + P = O$ demek $P = -P$ demektir, yani $y = 0$ ve $x^3 - x + 1 = 0$. Bu üçüncü dereceden denklemin tek bir gerçek kökü vardır, bu yüzden cevap tek bir $(x_0, 0)$ noktasıdır ve $x_0 \approx -1.3247$.
:::

::: answer chk:ell-integrals
(a) $a_1 = 1.5$, $b_1 = \sqrt2 \approx 1.414214$, $a_2 \approx 1.457107$, $b_2 \approx 1.456475$, yani $M(2, 1) \approx 1.457$. (b) $k = \sin 30^\circ = \frac12$ ve $T/T_0 = \frac{2}{\pi} K(\frac12) \approx 1.0732$. (c) $t = cs$ yerine koymak $J(ca, cb) = J(a, b)/c$ verir, yani $\frac{\pi}{2 M(ca, cb)} = \frac{\pi}{2c M(a, b)}$. @eq:ell-agm özyinelemesi de her adımda $c$ ile ölçeklenir.
:::

::: answer chk:ell-modular
(a) $|\tau|^2 = \frac12 < 1$, bu yüzden $S$ uygulayın: $-1/\tau = -\frac{2}{1 + i} = -1 + i$. Sonra $T$ uygulayınca $i \in F$ elde edilir ve $j(\frac{1 + i}{2}) = j(i) = 1728$. (b) $\tau = (\tau + 1) - 1$ ve $\tau + 1$, $1$ ile $\tau$'nun tam sayı katsayılı bileşimleridir ve karşıtı da geçerlidir. (c) $T^{-5}$ uygulayınca $3i \in F$ elde edilir.
:::

## Alıştırmalar

::: solution exr:ell-periods-orders
(a) $\wp^2$ fonksiyonunun $0$'da dördüncü mertebeden bir kutbu vardır ve başka kutbu yoktur, yani mertebesi $4$'tür. (b) $\wp'^2$ fonksiyonunun mertebesi $6$'dır ve $0$'da altıncı mertebeden bir kutbu vardır. (c) $\wp(2z)$ fonksiyonunun kutupları $2z \in \Lambda$ olan yerlerdedir: $0$, $\frac{\omega_1}{2}$, $\frac{\omega_2}{2}$ ve $\frac{\omega_1 + \omega_2}{2}$. Her birinin yakınında fonksiyon $\frac{1}{4(z - u)^2}$ ile bir holomorf fonksiyonun toplamıdır, yani mertebe $4 \cdot 2 = 8$'dir. (d) $\wp - e_1$ fonksiyonunun $\frac{\omega_1}{2}$'de çift katlı bir sıfırı vardır (@prop:ell-distinct-roots) ve başka sıfırı yoktur. Bu yüzden $\frac{1}{\wp - e_1}$ fonksiyonunun $\frac{\omega_1}{2}$'de tek bir çift katlı kutbu vardır ve mertebesi $2$'dir. (e) $0$ ve $\frac{\omega_1}{2}$ noktalarında çift katlı kutuplar vardır, yani mertebe $4$'tür.
:::

::: solution exr:ell-laurent
$3 G_4 = g_2/20 \approx 9.4536$ ve $5 G_6 = 0$ ile @eq:ell-wp-laurent gereğince şu açılım elde edilir:
$$ \wp(z) = z^{-2} + 9.4536 \, z^2 + 0 \cdot z^4 + O(z^6) . $$
Böylece $\wp(0.1) \approx 100 + 0.094536 = 100.094536$. Sonraki terim $7 G_8 z^6 = 3 G_4^2 z^6 \approx 3 \cdot 3.1512^2 \cdot 10^{-6} \approx 3.0 \cdot 10^{-5}$ olur ve $100.094566$ verir. @alg:ell-wp programı $n = 400$ ile $100.0945661$ verir ve hata sınırı $1.5 \cdot 10^{-6}$'dır.
:::

::: solution exr:ell-real-cubics
(a) $g_2 = 4$, $g_3 = 0$ ve $g_2^3 - 27 g_3^2 = 64$. Kökleri $-1, 0, 1$ olan bir eliptik eğridir: gerçek noktaları, @fig:ell-cubic içindeki gibi, $[-1, 0]$ üzerinde bir oval ve $[1, \infty)$ üzerinde bir daldır. (b) $g_2 = 0$, $g_3 = 4$ ve diskriminant $-432 \ne 0$. Tek gerçek kökü $x = 1$ olan bir eliptik eğridir ve gerçek noktaları $[1, \infty)$ üzerinde tek bir dal oluşturur. (c) Diskriminant $0$'dır, bu yüzden bir eliptik eğri değildir. $(0, 0)$ noktasında $2y$ ve $-12 x^2$ kısmi türevlerinin ikisi de sıfırdır. Bu tekil noktadır, bir sivri uçtur. $t \ne 0$ için $4 t^{-6} = (-2 t^{-3})^2$ olduğundan nokta eğri üzerindedir. Tersine, eğrinin $(x, y) \ne (0, 0)$ noktasında $x \ne 0$ ve $y \ne 0$ olur. O zaman $t = -2x/y$ için $t^{-2} = \frac{y^2}{4x^2} = x$ ve $-2 t^{-3} = \frac{y^3}{4x^3} = y$ elde edilir ve bu $t$ tek seçenektir.
:::

::: solution exr:ell-half-period-shift
Sol taraf, mertebesi $2$ olan eliptik bir fonksiyondur ve $-\frac{\omega_1}{2} \equiv \frac{\omega_1}{2}$ noktasında çift katlı bir kutbu vardır. $z = 0$'da türeviyle birlikte sıfır olur, çünkü $\wp'(\frac{\omega_1}{2}) = 0$. Yani $0$'da çift katlı bir sıfırı vardır ve başka sıfırı yoktur. Sağ tarafın, $\wp$'nin kutbu olan $0$'da çift katlı bir sıfırı ve $\wp - e_1$ fonksiyonunun çift katlı sıfırı olan $\frac{\omega_1}{2}$'de çift katlı bir kutbu vardır. Bu yüzden iki tarafın bölümü sıfırsız ve kutupsuz eliptik bir fonksiyondur ve @thm:ell-liouville-constant gereğince sabittir. $z = \frac{\omega_2}{2}$'de sol taraf $e_2 - e_1$, sağ taraf $\frac{(e_1 - e_2)(e_1 - e_3)}{e_3 - e_1} = e_2 - e_1$ olur. Yani sabit $1$'dir.
:::

::: solution exr:ell-duplication
$D = \wp'^2 = 4\wp^3 - g_2 \wp - g_3$ ve $\wp'' = 6\wp^2 - \frac{g_2}{2}$ yazın. O zaman @eq:ell-duplication şunu verir:
$$ \wp(2z) = \frac{\frac14 (6\wp^2 - \frac12 g_2)^2 - 2\wp D}{D} = \frac{9\wp^4 - \frac32 g_2 \wp^2 + \frac{1}{16} g_2^2 - 8\wp^4 + 2 g_2 \wp^2 + 2 g_3 \wp}{D} , $$
bu da verilen formüldür. Sağ tarafın $0$'da çift katlı bir kutbu vardır ve orada $\wp/4$ gibi davranır. Ayrıca her yarım periyotta çift katlı bir kutbu vardır, çünkü orada $D$'nin çift katlı bir sıfırı vardır. Dolayısıyla mertebesi $2 + 3 \cdot 2 = 8$'dir, @exr:ell-periods-orders ile aynı.
:::

::: solution exr:ell-agm-quadratic
@eq:ell-agm-quadratic içindeki ilk eşitlik $\frac{a + b}{2} - \sqrt{ab} = \frac12 (\sqrt a - \sqrt b)^2$ eşitliğidir. İkincisi $(\sqrt a - \sqrt b)(\sqrt a + \sqrt b) = a - b$ eşitliğidir. $b_n \ge b$ olduğundan $(\sqrt{a_n} + \sqrt{b_n})^2 \ge 4b$ olur ve bu sınırı verir. $b = 1$ ve $d_n = a_n - b_n$ için $\epsilon_n = d_n/8$ sayıları $\epsilon_{n+1} \le \epsilon_n^2$ koşulunu sağlar. Dolayısıyla $\epsilon_n \le \epsilon_0^{2^n}$ ve $\epsilon_0 = \frac{\sqrt2 - 1}{8} \approx 0.0518 \approx 10^{-1.286}$ olur. $M$, $[b_n, a_n]$ aralığında olduğundan $a_n$'nin hatası en çok $d_n \le 8 \cdot 10^{-1.286 \cdot 2^n}$'dir. $n = 7$ için bu $10^{-160}$'ın altındadır. Yani hesap yeterince basamak tutuyorsa $7$ adım $100$ basamak verir.
:::

::: solution exr:ell-pendulum-90
$a_0 = 1$, $b_0 = 0.7071068$ ile: $a_1 = 0.8535534$, $b_1 = 0.8408964$; $a_2 = 0.8472249$, $b_2 = 0.8472013$; $a_3 = 0.8472131$, $b_3 = 0.8472131$. Yani $M(1, \frac{1}{\sqrt2}) = 0.847213$ ve @eq:ell-k-agm gereğince $K(\frac{1}{\sqrt 2}) = \frac{\pi}{2 \cdot 0.847213} = 1.854075$. Oran $T/T_0 = \frac{2}{\pi} K = \frac{1}{M} = 1.180341$ olur, @fig:ell-pendulum içindeki gibi. $L = 1$ m için $\sqrt{L/g} = 0.319275$ s, yani $T_0 = 2.0061$ s ve $T = 4 \cdot 0.319275 \cdot 1.854075 = 2.3678$ s.
:::

::: solution exr:ell-g8
$\wp = z^{-2} + \sum_{n \ge 1} c_n z^{2n}$ yazın, $c_n = (2n + 1) G_{2n+2}$. $z^4$ terimine kadar şu açılımlar geçerlidir:
$$ \wp'' = 6 z^{-4} + 2 c_1 + 12 c_2 z^2 + 30 c_3 z^4 , \qquad \wp^2 = z^{-4} + 2 c_1 + 2 c_2 z^2 + (2 c_3 + c_1^2) z^4 . $$
@eq:ell-wp-second içindeki $z^4$ katsayıları $30 c_3 = 12 c_3 + 6 c_1^2$ verir, yani $c_3 = \frac13 c_1^2$. Bu $7 G_8 = 3 G_4^2$, yani $G_8 = \frac37 G_4^2$ demektir. Genel olarak $n \ge 3$ için $z^{2n - 2}$ katsayıları şu eşitliği verir:
$$ (2n(2n - 1) - 12) \, c_n = 6 \sum_{i + j = n - 1, \ i, j \ge 1} c_i c_j . $$
Soldaki çarpan pozitiftir ve sağ taraf yalnızca $i \le n - 2$ olan $c_i$ terimlerini içerir. Tümevarımla her $c_n$, rasyonel katsayılarla $c_1 = 3G_4$ ve $c_2 = 5G_6$ cinsinden bir polinomdur.
:::

::: solution exr:ell-j-real
(a) $G_k(\bar\Lambda) = \sum \bar\omega^{-k} = \overline{G_k(\Lambda)}$ ve $g_2$, $g_3$ sayıları $G_4$, $G_6$'nın gerçek katlarıdır. (b) $\tau = iy$ için $\bar\tau = -\tau$. $\tau = \pm \frac12 + iy$ için $\bar\tau = \pm 1 - \tau$. Her iki durumda $\bar\tau \in \Lambda_\tau$ olur, yani $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\bar\tau = \Lambda_\tau$. $|\tau| = 1$ için $\bar\tau = \tau^{-1}$ ve $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau^{-1} = \tau^{-1}(\mathbb{Z}\tau + \mathbb{Z}) = \tau^{-1} \Lambda_\tau$. (c) (a) gereğince $j(\bar\Lambda) = \overline{j(\Lambda)}$. (b) ve $j$'nin ölçeklemeyle değişmezliği gereğince bu durumların hepsinde $j(\bar\Lambda_\tau) = j(\Lambda_\tau)$. Yani $j(\tau)$ gerçektir.
:::

::: solution exr:ell-legendre
(a) Terim $\frac{z^2}{\omega^2 (z - \omega)}$ biçimindedir ve $|\omega| \ge 2|z|$ için modülü en çok $\frac{2|z|^2}{|\omega|^3}$'tür. @prop:ell-lattice-sum, $s = 3$ ile, serinin $\mathbb{C} \setminus \Lambda$ üzerinde yerel düzgün yakınsadığını verir ve @thm:cif-weierstrass gereğince terim terim türev alabiliriz: $\zeta'(z) = -z^{-2} - \sum (\frac{1}{(z - \omega)^2} - \frac{1}{\omega^2}) = -\wp(z)$. (b) $\zeta(z + \omega_k) - \zeta(z)$ fonksiyonunun türevi $-\wp(z + \omega_k) + \wp(z) = 0$'dır ve $\mathbb{C} \setminus \Lambda$ bağlantılıdır. (c) Köşeleri $a$, $a + \omega_1$, $a + \omega_1 + \omega_2$, $a + \omega_2$ olan, içinde bir kafes noktası bulunan ve sınırında hiç kafes noktası olmayan paralelkenarı alın. $\zeta$ fonksiyonunun her kafes noktasında rezidüsü $1$ olan basit bir kutbu vardır, yani integral $2\pi i$'dir. Karşılıklı kenarları @lem:ell-opposite-sides içindeki gibi eşleştirmek şu eşitliği verir:
$$ \int_a^{a + \omega_1} (\zeta(z) - \zeta(z + \omega_2)) \, dz + \int_a^{a + \omega_2} (\zeta(z + \omega_1) - \zeta(z)) \, dz = -\eta_2 \omega_1 + \eta_1 \omega_2 . $$
(d) $F' = \wp$ olan eliptik bir $F$ olsaydı $\zeta + F$ sabit olurdu. O zaman $\zeta$ eliptik olurdu ve $\eta_1 = \eta_2 = 0$ çıkardı, bu da (c) ile çelişir.
:::

::: solution exr:ell-period-group
Sınırlı bir küme, $G$'nin yalnızca sonlu sayıda noktasını içerir. Aksi hâlde bu noktaların bir yığılma noktası olurdu ve yakın noktaların farkları, $0$'a istenildiği kadar yakın $G \setminus \{ 0 \}$ elemanları olurdu, yani $G$ $0$'da ayrık olmazdı. Bu yüzden ipucundaki en küçük modüller vardır. $t \notin \mathbb{Z}$ iken $t\omega_1 \in G$ olsaydı $(t - \lfloor t \rfloor)\omega_1$ daha küçük modüllü bir eleman olurdu. Yani $G \cap \mathbb{R}\omega_1 = \mathbb{Z}\omega_1$ ve $G \subseteq \mathbb{R}\omega_1$ ise iş bitmiştir.

Aksi hâlde $\omega_2$'yi ipucundaki gibi ve $g \in G$ alın. $g = x\omega_1 + y\omega_2$ yazın, $x, y$ gerçek olsun ve $g' = s\omega_1 + t\omega_2$ olsun, $s = x - \lfloor x \rfloor$ ve $t = y - \lfloor y \rfloor$. O zaman $g' \in G$. $t > 0$ olsun. $s + t \le 1$ ise $|g'| < s|\omega_1| + t|\omega_2| \le (s + t)|\omega_2| \le |\omega_2|$. İlk eşitsizlik kesindir, çünkü $\omega_1$ ve $\omega_2$ farklı yönlere bakar ve $s > 0$; $s = 0$ ise $|g'| = t|\omega_2| < |\omega_2|$. $g' \notin \mathbb{R}\omega_1$ olduğundan bu, $\omega_2$'nin seçimiyle çelişir. $s + t > 1$ ise aynı akıl yürütme $\omega_1 + \omega_2 - g'$ için uygulanır. Yani $t = 0$, sonra $g' \in \mathbb{Z}\omega_1$ ve $s = 0$, ve $g \in \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$.
:::

::: solution exr:ell-rectangle
$\bar\Lambda = \Lambda$ olduğundan $\wp(\bar z) = \overline{\wp(z)}$. $\wp$ periyodik bir çift fonksiyon olduğundan, $\operatorname{Re} z \in \frac{\omega_1}{2}\mathbb{Z}$ ve $\operatorname{Im} z \in \frac{|\omega_2|}{2}\mathbb{Z}$ doğruları üzerinde gerçektir. Örneğin $\overline{\wp(\frac{\omega_1}{2} + it)} = \wp(\frac{\omega_1}{2} - it) = \wp(-\frac{\omega_1}{2} + it) = \wp(\frac{\omega_1}{2} + it)$. $R$, $-R$, $\bar R$, $-\bar R$ açık dikdörtgenlerinin dördü de, köşeleri $\pm\frac{\omega_1}{2} \pm \frac{\omega_2}{2}$ olan açık paralelkenarın içindedir ve orada hiçbir iki nokta denk değildir.

$R$ içindeki bir $z$ için $\wp(z) = x$ gerçek olsaydı, $z, -z, \bar z, -\bar z$ noktaları mertebesi $2$ olan $\wp - x$ fonksiyonunun dört sıfırı olurdu ve bu imkânsızdır. Yani $\wp(R)$ gerçek nokta içermeyen bağlantılı bir kümedir ve tek bir yarı düzlemde bulunur. $0 < \theta < \frac{\pi}{2}$ ve küçük $\epsilon$ için $z = \epsilon e^{i\theta}$ alırsak $\wp(z) = \epsilon^{-2} e^{-2i\theta} + O(\epsilon^2)$ negatif sanal kısma sahiptir. Yani $\wp(R)$ alt yarı düzlemdedir, $\wp(\bar R)$ ve $\wp(-\bar R)$ ise üst yarı düzlemdedir.

$\operatorname{Im} w < 0$ olsun. O zaman $\wp - w$ fonksiyonunun bir temel paralelkenarda tam iki sıfırı vardır, $z_0$ ve $-z_0$, ve bunlar $\wp$'nin gerçek olduğu doğrular üzerinde değildir. Yani $R \cup (-R)$ içindedirler ve bunlardan tam olarak biri $R$ içindedir. Dolayısıyla $\wp$, $R$'yi alt yarı düzlemin üzerine birebir ve örten biçimde gönderir. Ters dönüşüm yarı düzlemi bir dikdörtgene taşır, @alg:conf-schwarz-christoffel içindeki Schwarz-Christoffel dönüşümünün yaptığı gibi, ve dört köşe $\infty, e_1, e_2, e_3$ noktalarına gider.
:::

::: solution exr:ell-group-law
(a) $z$ yarım periyot olmayan bir nokta ve $w \equiv z$ olsun, yani $\wp'(z) \ne 0$. $\Phi(z)$ noktasındaki teğetin eğimi $m = \frac{12 \wp(z)^2 - g_2}{2\wp'(z)} = \frac{\wp''(z)}{\wp'(z)}$'dir. O zaman $f(u) = \wp'(u) - m\wp(u) - b$ için $f(z) = 0$ ve $f'(z) = \wp''(z) - m\wp'(z) = 0$, yani $z$'de çift katlı bir sıfır vardır. @thm:ell-abel gereğince üçüncü sıfırı $-2z$'dir. Böylece teğet eğriyi $\Phi(-2z)$ noktasında yeniden keser ve $\Phi(z) + \Phi(z) = \Phi(2z)$. $z$ bir yarım periyotsa teğet düşeydir ve $\Phi(z) + \Phi(z) = O = \Phi(2z)$. $w \equiv -z$ ise $\Phi(w)$, $\Phi(z)$'nin yansımasıdır ve toplam $O = \Phi(0)$'dır. $w \equiv 0$ ise $\Phi(z) + O = \Phi(z)$, çünkü $\Phi(z)$'den geçen düşey doğru eğriyi yeniden onun yansımasında keser.

(b) (a) ve @thm:ell-addition gereğince, @prop:ell-torus-curve içindeki $\Phi$ birebir örten dönüşümüyle, tüm $P, Q \in E$ için $P + Q = \Phi(\Phi^{-1}(P) + \Phi^{-1}(Q))$. Yani $E$ üzerindeki toplam, $\mathbb{C}/\Lambda$ grubunun $\Phi$ ile taşınmış hâlidir. Birleşmeli ve değişmelidir, $O$ etkisiz elemandır ve $(x, -y)$, $(x, y)$'nin tersidir.

(c) $x_3 = \frac{m^2}{4} - x_1 - x_2$ ve $y$ için doğruyu kullanın. $P + P$ için: $m = \frac{12 \cdot 0 - 4}{2 \cdot 2} = -1$, yani $x = \frac14$ ve $y = 2 - x$ doğrusu $y = \frac74$ verir. Böylece $P + P = (\frac14, -\frac74)$. $Q$ eklenince: $m = \frac{2 + 7/4}{1 - 1/4} = 5$, $x = \frac{25}{4} - \frac14 - 1 = 5$ ve doğru $y = 22$ verir, yani $(P + P) + Q = (5, -22)$. Diğer tarafta @chk:ell-curves gereğince $P + Q = (-1, -2)$. $P$ eklenince: $m = \frac{2 + 2}{0 + 1} = 4$, $x = 4 - 0 + 1 = 5$, $y = 4x + 2$ doğrusu $y = 22$ verir ve $P + (P + Q) = (5, -22)$. Gerçekten $4 \cdot 125 - 20 + 4 = 484 = 22^2$.
:::

::: solution exr:ell-lemniscate
(a) ve (b). Kare kafes $\Lambda_i$ ile başlayın. @chk:ell-differential-equation ve @eq:ell-half-period gereğince değişmezleri $g_2 = 4 e_1^2$, $g_3 = 0$ ve $e_1 = \varpi^2$'dir, burada, @sec:ell-integrals kısmındaki gibi, $\varpi = \pi/M(\sqrt2, 1)$'dir. @eq:ell-scaling gereğince $\Lambda = \varpi \Lambda_i = \mathbb{Z}\varpi + \mathbb{Z} i\varpi$ kafesinde $g_2 = 4$, $g_3 = 0$ ve $e_1 = 1$, $e_2 = 0$, $e_3 = -1$ olur. Bu kafes dikdörtgendir ve $\omega_1 = \varpi$. Şimdi yay uzunluğunda $t = s^{-1/2}$ yazın:
$$ \int_0^r \frac{dt}{\sqrt{1 - t^4}} = \int_{1/r^2}^{\infty} \frac{ds}{2\sqrt{s^3 - s}} = \int_{1/r^2}^{\infty} \frac{ds}{\sqrt{4 s^3 - 4 s}} . $$
@eq:ell-inversion gereğince sağ taraf, $0 < u \le \frac{\varpi}{2}$ için, ancak ve ancak $\wp(u) = 1/r^2$ ise $u$'ya eşittir. Yani $\operatorname{sl}(u)^2 = 1/\wp(u)$. $r = 1$ için bu ayrıca yarım periyot olan $\frac{\varpi}{2} = \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$ eşitliğini verir.

(c) $q = \wp(\frac{\varpi}{4})$ olsun. $g_2 = 4$ ve $g_3 = 0$ ile @exr:ell-duplication gereğince $1 = e_1 = \wp(\frac{\varpi}{2}) = \frac{(q^2 + 1)^2}{4q(q^2 - 1)}$. Yani $q^4 - 4q^3 + 2q^2 + 4q + 1 = (q^2 - 2q - 1)^2 = 0$ ve $q = 1 \pm \sqrt2$. $(0, \frac{\varpi}{2})$ üzerinde $\wp > e_1 = 1$ olduğundan $q = 1 + \sqrt 2$ olur ve $\operatorname{sl}(\frac{\varpi}{4})^2 = \frac{1}{1 + \sqrt2} = \sqrt2 - 1$. $\sqrt{\sqrt2 - 1}$ sayısı $1$'den karekökler yardımıyla kurulur, bu yüzden cetvel ve pergelle çizilebilir. Abel, lemniskatın cetvel ve pergelle $n$ eşit yaya bölünebilmesinin, çemberle aynı $n$ değerleri için mümkün olduğunu ispatladı [@abel1827b].
:::

::: solution exr:ell-wp-compute
Program, $z = 0.3 + 0.2i$ ve $n = 200$ için şunları verir: $\wp(z) \approx 2.962327 - 6.241745 i$ ve hata sınırı $9.6 \cdot 10^{-5}$, $\wp'(z) \approx 10.58319 + 47.06282 i$ ve hata sınırı $7.1 \cdot 10^{-4}$, $g_2 \approx 104.8414 + 17.9890 i$ ve $g_3 \approx 399.1063 - 79.6318 i$. Kalan $|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$, $n = 25, 50, 100, 200$ için $0.024$, $0.0061$, $0.0015$ ve $0.00039$'dur. $n$ iki katına çıkınca dörtte birine iner, yani $n^{-2}$ gibi davranır ve bu hata sınırlarının hızıdır. $\frac12$, $\frac{1.4 + 1.1i}{2}$ ve $\frac{0.4 + 1.1i}{2}$ yarım periyotlarında $n = 200$ için $|\wp'|$ değerleri $2.0 \cdot 10^{-5}$, $3.6 \cdot 10^{-5}$ ve $2.3 \cdot 10^{-5}$'tir ve $1.0 \cdot 10^{-3}$, $1.8 \cdot 10^{-3}$ ve $1.2 \cdot 10^{-3}$ sınırlarının oldukça içindedir.
:::

::: solution exr:ell-lean
$\wp$ fonksiyonunun çift olduğunu `PeriodPair.weierstrassP_neg` verir. Yarım periyot için $\wp'$ bir tek fonksiyondur ve $\omega_1$ periyoduna sahiptir, yani $\wp'(\frac{\omega_1}{2}) = \wp'(-\frac{\omega_1}{2} + \omega_1) = \wp'(-\frac{\omega_1}{2}) = -\wp'(\frac{\omega_1}{2})$. Aşağıdaki ispat Mathlib ile kontrol edildi.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

open PeriodPair

example (L : PeriodPair) (z : ℂ) : L.weierstrassP (-z) = L.weierstrassP z :=
  L.weierstrassP_neg z

example (L : PeriodPair) : L.derivWeierstrassP (L.ω₁ / 2) = 0 := by
  have h1 := L.derivWeierstrassP_neg (L.ω₁ / 2)
  have h2 := L.derivWeierstrassP_add_coe (-(L.ω₁ / 2)) ⟨L.ω₁, L.ω₁_mem_lattice⟩
  have h3 : -(L.ω₁ / 2) + ((⟨L.ω₁, L.ω₁_mem_lattice⟩ : L.lattice) : ℂ) = L.ω₁ / 2 := by
    show -(L.ω₁ / 2) + L.ω₁ = L.ω₁ / 2
    ring
  rw [h3, h1] at h2
  linear_combination h2 / 2
```
:::
