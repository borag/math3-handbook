---
title: "Çözümler"
source: content/G6-riemann-surfaces/02-branched-coverings/solutions.md
source_hash: "6f5fbc35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:brc-examples
1. $-8$'in ters görüntüleri $-2$ ve $2 e^{\pm i \pi / 3}$'tür. $w = 8 e^{i \theta}$'nın $\theta = 0$'dan $\theta = \pi$'ye yarım dönüşü $2 e^{i \theta / 3}$ küpkökünü $\pi / 3$ açısı kadar taşır ve aynısı öteki iki kök için de geçerlidir.
2. $x^5 - 1 = 0$ olan, beşinci dereceden beş birim kökün üzerinde ve $\infty$'un üzerinde. $\infty_X$'te $y$ fonksiyonunun $5$ mertebeli bir kutbu vardır, bu yüzden orada bir harita değildir.
3. $(1 : 0)$'ın üzerinde $z = 0$ ve $y^3 = -x^3$'tür; bu, $\omega = e^{2 \pi i / 3}$ olmak üzere $(1 : -1 : 0)$, $(1 : -\omega : 0)$ ve $(1 : -\omega^2 : 0)$ noktalarını verir. Yalnız bir ters görüntüsü olan değerler, $x^3 = z^3$'ün $y = 0$ olmasını zorunlu kıldığı $(1 : 1)$, $(\omega : 1)$ ve $(\omega^2 : 1)$'dir.
:::

::: answer chk:brc-degree
1. Burada $f = (z^4 + 1) / z^2$'dir ve $f'(z) = 2z - 2/z^3$, $z^4 = 1$ olan yerde sıfır olur. Demek ki $\pm 1$ ve $\pm i$, $e = 2$ olan dallanma noktalarıdır ve değerleri $2$ ve $-2$'dir. $0$ ve $\infty$ noktaları $2$ mertebeli kutuplardır, dolayısıyla orada da $e = 2$'dir. $\infty$'un üzerindeki lif $\{ 0, \infty \}$'dur ve $2 + 2 = 4$ olur.
2. $e_0 = 2 \cdot 3 = 6$'dır; bu, $z \mapsto z^6$'nın $6$ derecesidir, dolayısıyla $0$'ın üzerindeki tek nokta $0$'dır.
3. Mertebeleriyle sayılan kutupların sayısı $\deg f$'dir. Bu $1$ olsaydı, @cor:brc-simple-pole gereğince simit $\mathbb{P}^1$'e biholomorf olurdu; oysa $\mathbb{P}^1$ basit bağlantılıdır, simit değildir.
:::

::: answer chk:brc-coverings
1. Dal noktaları $2$, $-2$ ve $\infty$'dur, bu yüzden $f$, $\mathbb{P}^1 \setminus \{ 2, -2, \infty \}$ üzerinde bir örtüdür. Bunların her birinin üzerinde $e = 2$ olan iki nokta vardır, bu yüzden her yerel monodromi, iki ayrık transpozisyonun çarpımıdır.
2. $\sigma_3 = ((1 \, 2)(2 \, 3))^{-1}$'dir. Önce $(1 \, 2)$ uygulanınca $(1 \, 2)(2 \, 3)$, $1 \mapsto 3$, $3 \mapsto 2$ ve $2 \mapsto 1$ gönderir, dolayısıyla $(1 \, 3 \, 2)$'dir ve $\sigma_3 = (1 \, 2 \, 3)$ olur. Üçüncü dal noktasının üzerinde $e = 3$ olan yalnız bir nokta vardır.
3. $m = 2$ ile $\pi_1(\mathbb{P}^1 \setminus B, y_0)$ grubu yalnız bir ilmek, $\gamma_1$ üzerinde serbesttir, dolayısıyla $\mathbb{Z}$'dir ve görüntüsü devirlidir.
:::

::: answer chk:brc-riemann-hurwitz
1. Altı noktada, $\pm 1$, $\pm i$, $0$, $\infty$'da $e = 2$'dir, dolayısıyla $-2 = 4 (-2) + 6$ olur.
2. $N = 7$'dir, dolayısıyla $m = 4$ ve $g = 3$'tür. $N$ tek sayı olduğundan $\infty$'un üzerinde yalnız bir nokta vardır.
3. Hayır. Formül $0 = 3 \cdot 2 + \sum_p (e_p - 1) \ge 6$ olarak okunurdu.
:::

::: answer chk:brc-algebraic-functions
1. Burada $a_0 = 1$'dir ve $F = F_y = 0$, $y = 0$ ve $x(x - 1) = 0$ verir, dolayısıyla $S = \{ 0, 1 \}$'dir. $\infty$ yakınında $y = \pm x \sqrt{1 - 1/x}$'in buluşmayan iki değeri vardır, bu yüzden $\infty$'un üzerinde, her birinde $e = 1$ olan iki nokta vardır.
2. $y^2 - x^2 = (y - x)(y + x)$ indirgenebilirdir. İnşa, iki bileşenli bir $X_0$ verir: $S = \{ 0 \}$'ın üzerindeki noktaları çıkarılmış $y = x$ ve $y = -x$ doğruları. Bunları doldurmak ayrık iki küre verir.
3. $y^2 = x^3$ için seriler, her biri yalnız bir terimli $y = \pm x^{3/2}$'dir. $x = 1$ yakınında $t = (x - 1)^{1/2}$ ile $x^5 - 1 = 5 t^2 + 10 t^4 + \dots$'dir, dolayısıyla $y = \sqrt{5} \, t \, (1 + 2 t^2 + \dots)^{1/2} = \sqrt{5} \, t + \sqrt{5} \, t^3 + \dots$ olur.
:::

::: answer chk:brc-existence
1. Hayır. Çarpım $1$'dir, ama $(1 \, 2)$ ve $(3 \, 4)$, $\{ 1, 2 \}$'yi koruyan bir grup üretir, bu yüzden geçişli değildir. Listeler, bağlantılı tek bir yüzey değil, derecesi $2$ olan iki örtü verir.
2. $(1 \, 2 \, 3 \, 4)^4$ çarpımı $1$'dir ve grup geçişlidir. Her dal noktasının üzerinde $e = 4$ olan yalnız bir nokta vardır, dolayısıyla $2g - 2 = 4 (-2) + 4 \cdot 3 = 4$ ve $g = 3$ olur. Bu, $x^4 + y^4 = 1$'in $x$ üzerindeki monodromisidir.
3. $2g - 2 = n (-2 + 2 (1 - 1/n)) = -2$'dir, dolayısıyla $g = 0$'dır. @thm:brc-existence içindeki biriciklik gereğince örtü, $\mathbb{P}^1$'in, dal noktaları $0$ ve $\infty$ olan $z \mapsto z^n$ örtüsüdür.
:::

::: answer chk:brc-quotients
1. $i (\mathbb{Z} + i \mathbb{Z}) = \mathbb{Z} + i \mathbb{Z}$ olduğundan dönüşüm $4$ mertebeli bir otomorfizmadır. $(1 - i) z \in \Lambda$ olduğunda $z$'yi sabit bırakır; bu, sabitleyeninin mertebesi $4$ olan $0$ ve $(1 + i)/2$'yi verir. Karesi olan $z \mapsto -z$, $z \mapsto iz$'nin yerlerini değiştirdiği $1/2$ ve $i/2$'yi de sabit bırakır; bunların sabitleyeninin mertebesi $2$'dir. İmza $(0; 4, 4, 2)$'dir ve gerçekten de $0 = 4 (-2 + \frac{3}{4} + \frac{3}{4} + \frac{1}{2})$ olur.
2. $\iota$ için $(0; 2, 2, 2, 2, 2, 2)$'dir. $(x, y) \mapsto (\zeta_5 x, y)$ dönüşümü, sabitleyenlerinin mertebesi $5$ olan $(0, i)$, $(0, -i)$ ve $\infty_X$'i sabit bırakır, bu yüzden $2 = 5 (2h - 2 + 3 \cdot \frac{4}{5})$, $h = 0$ ve $(0; 5, 5, 5)$ imzasını verir.
3. @thm:brc-hurwitz-bound ispatında $r = 4$ ve $h = 0$, $A \ge 1/6$ verir, dolayısıyla $|G| = (2g - 2)/A \le 12 (g - 1)$ olur.
:::

## Alıştırmalar

::: solution exr:brc-rational-degree
1. $z^2 + 1$'in $\pm i$ kökleri $z^3 - 1$'in kökleri değildir, bu yüzden kesir sadeleştirilmiş biçimdedir ve $\deg f = \max(3, 2) = 3$'tür.
2. Kutuplar, basit olan $\pm i$ ile, $f(z) = z (1 - z^{-3}) / (1 + z^{-2})$'nin basit bir kutbu olduğu $\infty$'dur. Demek ki $\infty$'un üzerindeki lif, her birinde $e = 1$ olan $\{ i, -i, \infty \}$'dur ve $1 + 1 + 1 = 3$ olur.
:::

::: solution exr:brc-joukowski
1. $f = (z^2 + 1)/z$'nin derecesi $2$'dir. $1 - 1/z^2$ türevi, $e = 2$ olan ve değerleri $\pm 2$ olan dallanma noktaları $z = \pm 1$'de sıfır olur. $0$ ve $\infty$ kutupları basittir. Demek ki dal noktaları $2$ ve $-2$'dir.
2. $-2 = 2 (-2) + 1 + 1$.
:::

::: solution exr:brc-sextic
Dal noktaları, her birinin üzerinde $e = 2$ olan yalnız bir nokta bulunan, altıncı dereceden altı birim köktür. $\deg h = 6$ çift sayı olduğundan $\infty$'un üzerinde iki nokta vardır ve orada dallanma yoktur. @prop:brc-hyperelliptic-genus gereğince $m = 3$ ve $g = 2$'dir; gerçekten de $2 = 2 (-2) + 6$ olur.
:::

::: solution exr:brc-degree-one
1. Her lifin katlılıklarının toplamı $1$'dir, bu yüzden her lif $e = 1$ olan tek bir noktadır. Demek ki $f$ birebir örtendir ve her noktanın yakınında uygun haritalarda $z \mapsto z$'dir, bu yüzden tersi holomorftur.
2. Derecesi $n$ olan böyle bir dönüşüm için @eq:brc-riemann-hurwitz, $-2 = n \cdot 0 + \sum_p (e_p - 1) \ge 0$ olarak okunurdu.
:::

::: solution exr:brc-fibre-count
1. @thm:brc-degree gereğince $\sum_{p \in f^{-1}(q)} e_p = n$'dir ve noktaların sayısı $\sum_{p} 1 = n - \sum_p (e_p - 1)$'dir.
2. $V$'yi ve $f^{-1}(q)$'nun noktalarının çevresindeki $U_1, \dots, U_r$ disklerini @thm:brc-degree ispatındaki gibi alın. $U_i$ üzerinde dönüşüm, $V$ üzerine giden $z_i \mapsto z_i^{k_i}$'dir, bu yüzden $V$'nin üzerindeki her lifin her $U_i$ içinde bir noktası vardır ve bu kümeler ayrıktır. Demek ki en az $r$ noktası vardır.
:::

::: solution exr:brc-trigonal
$x^4 = 1$'in bir $a$ kökünün üzerinde $x^4 - 1$'in basit bir sıfırı vardır, bu yüzden $(a, 0)$'da $F_x \ne 0$'dır, $y$ fonksiyonu orada bir haritadır ve $u(0) \ne 0$ olmak üzere $x - a = y^3 \cdot u(y)$'dir. Demek ki $e = 3$ olan yalnız bir nokta vardır. $\infty$ yakınında $u = 1/x$ alın. O zaman $y^3 = u^{-4} (1 - u^4)$'tür ve $u = 0$'ın çevresindeki bir ilmek $u^{-4/3}$'ü $e^{-8 \pi i / 3}$ ile çarpar; $\gcd(3, 4) = 1$ olduğundan bu, üçüncü dereceden ilkel bir birim köktür. Demek ki üç değer bir $3$-devirle permüte edilir ve $\infty$'un üzerinde $e = 3$ olan yalnız bir nokta vardır. Öteki yerlerde üç nokta vardır. Demek ki $2g - 2 = 3 (-2) + 4 \cdot 2 + 2 = 4$ ve $g = 3$ olur.
:::

::: solution exr:brc-fermat-quotient
1. $d^2$ tane $(a, b)$ ikilisi birbirinden farklı dönüşümler verir, çünkü $C_d$'nin bütün noktaları için $(a x : b y : z) = (x : y : z)$ olması $a = b = 1$ olmasını zorunlu kılar. $x^d + y^d = z^d$'yi korurlar ve $(a x)^d = x^d$'dir, bu yüzden $(x^d : z^d)$ yörüngeler üzerinde sabittir.
2. $xyz \ne 0$ olan bir noktanın sabitleyeni aşikârdır, çünkü $(a x : b y : z) = (x : y : z)$, $a = b = 1$ verir. $x = 0$ olan $d$ noktanın sabitleyeni $\{ (a, 1) \}$, $y = 0$ olan $d$ noktanınki $\{ (1, b) \}$, $\eta^d = -1$ olan $d$ tane $(1 : \eta : 0)$ noktasınınki $\{ (a, a) \}$'dır. Her küme tek bir yörüngedir. $(x^d : z^d)$'nin genel bir $(s : 1)$ değerinin üzerinde $x^d = s$, $y^d = 1 - s$ olan $d^2$ nokta, yani tek bir yörünge vardır. Demek ki $C_d / G \to \mathbb{P}^1$ dönüşümünün derecesi $1$'dir ve @exr:brc-degree-one gereğince $h = 0$'dır. İmza $(0; d, d, d)$'dir.
3. $2g - 2 = d^2 (-2 + 3 (1 - 1/d)) = d^2 - 3d$'dir, dolayısıyla $g = (d^2 - 3d + 2)/2 = (d - 1)(d - 2)/2$ olur.
:::

::: solution exr:brc-cubic-monodromy
1. $f'(z) = 3 z^2 - 3$, $\pm 1$'de sıfır olur; orada $e = 2$'dir ve $f(1) = -2$, $f(-1) = 2$'dir. $\infty$'da kutbun mertebesi $3$'tür. Dal noktaları $2$, $-2$ ve $\infty$'dur.
2. $0$'ın üzerindeki lifi $1 = -\sqrt{3}$, $2 = 0$, $3 = \sqrt{3}$ diye numaralayın. $\pm 2$'nin her birinin üzerinde $e = 2$ olan tek bir nokta ve $e = 1$ olan tek bir nokta vardır, bu yüzden yerel monodromi bir transpozisyondur. $w$, $[0, 2]$ boyunca ilerlerken $z^3 - 3z = w$'nin, $z = -1$ yerel maksimumunun iki yanındaki gerçek kökleri orada buluşur, bu yüzden $1$ ve $2$ köklerinin yeri değişir ve $\sigma_1 = (1 \, 2)$ olur. Aynı biçimde $-2$'nin çevresinde $\sigma_2 = (2 \, 3)$'tür. Saatin tersi yönündeki sırayla önce $2$'nin, sonra $-2$'nin çevresindeki ilmeklerle $\sigma_1 \sigma_2 = (1 \, 3 \, 2)$'dir, dolayısıyla $\sigma_\infty = (1 \, 2 \, 3)$ olur; bu, @prop:brc-monodromy-product önermesinin 1. maddesinin gerektirdiği gibi bir $3$-devirdir.
:::

::: solution exr:brc-wp-prime
1. $\wp'$'nün bir periyot paralelkenarında, $0$'da, mertebesi $3$ olan yalnız bir kutbu vardır, dolayısıyla $\deg \wp' = 3$ ve $e_0 = 3$'tür.
2. @eq:brc-riemann-hurwitz, $0 = 3 (-2) + 2 + R$ verir, dolayısıyla öteki noktaların katkısı $R = 4$'tür. Bir $p \ne 0$ noktasında, $z$ haritasında, $\wp'$'nün katlılığı, $\wp''$'nün $p$'deki sıfırının mertebesinden bir fazladır. $\wp''$ fonksiyonunun $4$ mertebeli yalnız bir kutbu vardır, bu yüzden, sayımın gerektirdiği gibi, mertebeleriyle sayıldığında $4$ sıfırı vardır (@thm:ell-zeros-poles).
:::

::: solution exr:brc-equal-genus
1. Formül $(1 - n)(2g - 2) = \sum_p (e_p - 1) \ge 0$ verir. $2g - 2 > 0$ ile bu, $n = 1$ olmasını zorunlu kılar, bu yüzden $f$, @exr:brc-degree-one gereğince biholomorftur.
2. $g = 1$ ile formül $0 = 0 + \sum_p (e_p - 1)$ olarak okunur, dolayısıyla her $e_p = 1$'dir.
3. $\mathbb{P}^1$ üzerinde $z \mapsto z^2$.
:::

::: solution exr:brc-cells
1. $Y'$, $Y \setminus B$ içindedir ve bir örtünün, bir alt uzayın ters görüntüsüne kısıtlaması bir örtüdür. @prop:brc-covering-off-branch gereğince $n$ yapraklıdır.
2. $Y$ üzerinde, $\partial D_b$ çemberleri alt kompleks olan ve her $D_b$ tek bir $2$-hücre olan bir CW yapısı alın. Açık diskleri çıkarmak $2$ boyutlu $|B|$ hücre çıkarır, dolayısıyla $\chi(Y') = \chi(Y) - |B| = 2 - 2h - |B|$ olur. @eq:brc-over-disc gereğince $f^{-1}(D_b)$, $b$'nin üzerindeki her nokta için yalnız bir tane olmak üzere, kapalı disklerin ayrık birleşimidir. Demek ki $X'$, $X$'ten $|f^{-1}(B)|$ açık diskin çıkarılmasıyla elde edilir ve $\chi(X') = 2 - 2g - |f^{-1}(B)|$ olur.
3. @prop:cell-covering-euler gereğince $\chi(X') = n \chi(Y')$'dür. @exr:brc-fibre-count gereğince $|f^{-1}(B)| = n |B| - \sum_p (e_p - 1)$'dir. Yerine koymak $2 - 2g - n |B| + \sum_p (e_p - 1) = n (2 - 2h) - n |B|$ verir; bu, @eq:brc-riemann-hurwitz eşitliğidir.
:::

::: solution exr:brc-plane-curve
1. $C$, $\mathbb{P}^2$'nin tamamı değildir, bu yüzden bir $O \notin C$ noktası vardır; onu $(0 : 1 : 0)$'a taşıyın. $\pi$ dönüşümünün sonlu sayıda dal noktası vardır, bu yüzden $(x, z)$'nin, $O$'yu sabit bırakan doğrusal bir değişimi, dal noktası olmayan bir değeri $(1 : 0)$'a taşır.
2. $F_y$ ve $z^{d-1}$, dereceleri aynı, $d - 1$ olan homojen polinomlardır, bu yüzden oranları $C$ üzerinde iyi tanımlı bir meromorf fonksiyondur. $C$'nin $z = 0$ olan bir noktası $O$ değildir, bu yüzden orada $x \ne 0$'dır ve nokta $(1 : 0)$'ın üzerindedir; $t$, $F(1, t, 0)$'ın basit bir kökü olmak üzere $(1 : t : 0)$'dır, dolayısıyla $F_y(1, t, 0) \ne 0$'dır. $\pi$ orada dallanmadığından $z / x$, basit bir sıfırı olan bir haritadır ve $G$'nin $d - 1$ mertebeli bir kutbu vardır.
3. $z \ne 0$ olan yerde $z = 1$ alın; o zaman $G = f_y$'dir ve @eq:brc-polar, $e_p - 1$ mertebesini verir.
4. $d = 1$ için $G$, sıfırı ve kutbu olmayan, sıfırdan farklı bir sabittir. $d \ge 2$ için $G \colon C \to \mathbb{P}^1$ sabit değildir, çünkü kutupları vardır. @thm:brc-degree gereğince $0$'ın üzerindeki ve $\infty$'un üzerindeki katlılıkların toplamlarının ikisi de $\deg G$'dir ve bu katlılıklar sıfırların ve kutupların mertebeleridir.
:::

::: solution exr:brc-genus-two
1. $\varphi$'nin mertebesi $p$ asalı olsun ve $r$ sabit noktası olsun. Her sabit noktanın sabitleyeni $\langle \varphi \rangle$'dir, bu yüzden @eq:brc-quotient-rh, $2 = 2p(h - 1) + r(p - 1)$ olarak okunur. $h \ge 0$ olduğundan $r(p - 1) \le 2 + 2p$ ve $r \le 2 + 4/(p - 1) \le 6$ olur.
2. $(e^{\pi i / 4} y)^2 = i y^2 = i x (x^4 - 1) = (i x)((i x)^4 - 1)$'dir, bu yüzden $\varphi$ afin eğriyi korur. Oradaki haritada @thm:laur-riemann-removable gereğince, sabit bıraktığı tek bir $\infty_X$ noktasına genişler. $\varphi^k (x, y) = (i^k x, e^{k \pi i / 4} y)$ olduğundan mertebe $8$'dir ve $\varphi^4 (x, y) = (x, -y) = \iota (x, y)$ olur.
3. $(0, 0)$ ve $\infty_X$ noktalarını $\varphi$ sabit bırakır; sabitleyenlerinin mertebesi $8$'dir. $a^4 = 1$ olan dört $(a, 0)$ noktası, sabitleyeni $2$ mertebeli $\langle \iota \rangle$ olan tek bir yörünge oluşturur. Başka hiçbir noktayı $\varphi^2 (x, y) = (-x, i y)$ ya da $\iota$ sabit bırakmaz. İmza $(0; 8, 8, 2)$'dir ve $2 = 8 (-2 + \frac{7}{8} + \frac{7}{8} + \frac{1}{2})$ olur.
:::

::: solution exr:brc-hurwitz-next
@thm:brc-hurwitz-bound ispatını izleyin. $h = 0$, $r = 3$, $m_1 = 2$, $m_2 = 3$ dışındaki her durum $A \ge 1/20$ vermişti. O durumda imza $(0; 2, 3, 7)$ olmadıkça $m_3 \ge 8$'dir ve o zaman $A = 1/6 - 1/m_3 \ge 1/24$ olur. Demek ki $|G| = (2g - 2)/A < 84 (g - 1)$, $|G| \le 48 (g - 1)$ olmasını gerektirir ve eşitlik yalnızca $(0; 2, 3, 8)$ için sağlanır. $A = 1/20$ değeri yalnızca $(0; 2, 4, 5)$'ten gelir, çünkü $1/6 - 1/m_3 = 1/20$'nin tam sayı çözümü yoktur; bu, $|G| = 40 (g - 1)$ verir.
:::

::: solution exr:brc-hurwitz1891
1. Bir dal noktasındaki yerel monodromi $1$ değildir, bu yüzden $S_2$ içinde $(1 \, 2)$'dir. $(1 \, 2)^{|B|}$ çarpımı ancak ve ancak $|B|$ çift sayı ise $1$'dir ve o zaman, $B$ boş olmadığında, liste geçişlidir. $S_2$'de eşleme aşikârdır, bu yüzden örtü biriciktir. Cinsi $|B|/2 - 1$'dir.
2. $\tau_1, \tau_2, \tau_3$'ü $3$ transpozisyon arasından $27$ yolla seçin. O zaman $\tau_4 = (\tau_1 \tau_2 \tau_3)^{-1}$ tek permütasyondur, bu yüzden bir transpozisyondur. Liste, dördü de eşit olmadıkça geçişlidir; dördünün eşit olması $3$ listede olur, bu yüzden $24$ liste geçişlidir. Bunlar, $S_3$ içindeki merkezleyeni aşikâr olan $S_3$'ü üretir, bu yüzden $S_3$ onların üzerinde eşlemeyle serbest etki eder ve $24 / 6 = 4$ sınıf, dolayısıyla $4$ örtü vardır.
3. $2g - 2 = 3 (-2) + 4 = -2$'dir, dolayısıyla $g = 0$'dır.
:::

::: solution exr:brc-macbeath1965
1. Değişmelileştirmede $a^2 = b^3 = 1$ ve $(ab)^7 = a^7 b^7 = ab = 1$ olur. Demek ki $b = a^{-1}$'in mertebesi hem $2$'yi hem $3$'ü böler, dolayısıyla $a = b = 1$ ve $G = [G, G]$ olur.
2. $a = 1$ ya da $b = 1$ ya da $ab = 1$ ise bağıntılar $G$'yi devirli yapar ve komütatör alt grubuna eşit olan devirli bir grup aşikârdır. Demek ki $a$, $b$ ve $(ab)^{-1}$'in mertebeleri $2$, $3$ ve $7$'dir, $G$'yi üretirler ve çarpımları $1$'dir. Kısım 2.6, $G$'nin üzerinde etki ettiği bir yüzey verir ve @eq:brc-regular-genus, $2g - 2 = |G| (-2 + \frac{1}{2} + \frac{2}{3} + \frac{6}{7}) = |G| / 42$ verir, dolayısıyla $g = 1 + |G|/84$ olur.
3. $g = 1 + 504/84 = 7$.
:::

::: solution exr:brc-compute
$y^2 = x^5 - 1$ için program, beşinci dereceden her birim kökte ve $\infty$'da $(1 \, 2)$ transpozisyonunu bulur. $(1 \, 2)^6$ çarpımı $1$'dir, $R = 6$ ve $g = 1 + 2(0 - 1) + 3 = 2$'dir. $x^4 + y^4 = 1$ için, $y = (1 - x^4)^{1/4}$ ile, $x^4 = 1$'in her kökünde bir $4$-devir olan $j \mapsto j + 1$'i, dört $y \approx e^{\pi i (2k + 1)/4} x$ değerinin buluşmadığı $\infty$'da ise birim permütasyonu bulur. Dört kaydırmanın çarpımı $j \mapsto j + 4$, yani birim permütasyondur. Demek ki $R = 4 \cdot 3 = 12$ ve $g = 1 + 4(0 - 1) + 6 = 3$ olur.
:::

::: solution exr:brc-lean-klein
İki taraf da $4$'tür ve `norm_num` onları değerlendirir.

```lean
import Mathlib.Tactic.NormNum

example : (2 * 3 - 2 : ℤ) = 168 * (-2) + 84 * 1 + 56 * 2 + 24 * 6 := by
  norm_num
```
:::
