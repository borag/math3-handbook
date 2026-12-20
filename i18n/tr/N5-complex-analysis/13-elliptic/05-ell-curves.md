---
title: Eliptik eğriler ve toplama yasası
source: content/N5-complex-analysis/13-elliptic/05-ell-curves.md
source_hash: "35935eae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:ell-differential-equation diferansiyel denklemi, $(\wp(z), \wp'(z))$ noktasının $y^2 = 4x^3 - g_2 x - g_3$ eğrisi üzerinde olduğunu söyler. Bu kısım, $z \mapsto (\wp(z), \wp'(z))$ dönüşümünün $\mathbb{C}/\Lambda$ torunu bu eğriyle özdeşleştirdiğini gösterir. Tor üzerindeki noktaların toplamı da doğrularla yapılan geometrik bir çizime dönüşür.

## Bir kafesin eğrisi

::: definition def:ell-elliptic-curve (Eliptik eğri)
$g_2, g_3 \in \mathbb{C}$ ve $g_2^3 - 27 g_3^2 \ne 0$ olsun. Bu değişmezlere sahip **eliptik eğri** (elliptic curve) şu kümedir:
$$ E = \{ (x, y) \in \mathbb{C}^2 : y^2 = 4x^3 - g_2 x - g_3 \} \cup \{ O \} , $$
burada $O$ fazladan bir noktadır: *sonsuzdaki nokta*.
:::

$g_2$ ve $g_3$ üzerindeki koşul, $4x^3 - g_2 x - g_3$ üçüncü dereceden polinomunun üç farklı kökü olduğunu söyler. O zaman eğrinin tekil noktası yoktur: $y^2 - 4x^3 + g_2 x + g_3$ ifadesinin iki kısmi türevi $2y$ ve $-(12 x^2 - g_2)$'dir. Bu ikisi yalnızca polinomun katlı bir kökünde birlikte sıfır olur. @exr:ell-real-cubics alıştırması bu koşulun sağlanmadığı bir eğriyi inceliyor.

Gerçek $g_2$ ve $g_3$ için gerçek noktaları çizebiliriz. @fig:ell-cubic içindeki resim iki durumu gösteriyor. Polinomun $e_1 > e_2 > e_3$ biçiminde üç gerçek kökü varsa gerçek noktalar, $[e_3, e_2]$ üzerinde bir oval ve $[e_1, \infty)$ üzerinde sınırsız bir dal oluşturur. Tek gerçek kökü varsa tek parça oluştururlar.

::: figure fig:ell-cubic {fig=n5-ell-cubic width=1}
İki eliptik eğrinin gerçek noktaları. Solda: $y^2 = 4x^3 - 4x$ eğrisinin kökleri $-1, 0, 1$'dir ve gerçek noktaları bir oval ile bir dal oluşturur. Sağda: $y^2 = 4x^3 + 4x$ eğrisinin tek gerçek kökü vardır ve gerçek noktaları tek parça oluşturur. İki durumda da eğri $y \mapsto -y$ dönüşümüne göre simetriktir.
:::

::: proposition prop:ell-torus-curve (Tor bir eğridir)
$E$, $\Lambda$ kafesinin $g_2, g_3$ değişmezlerine sahip eliptik eğrisi olsun. Şu dönüşüm $\mathbb{C}/\Lambda$ üzerinde iyi tanımlıdır ve $\mathbb{C}/\Lambda$ kümesinden $E$ üzerine bire bir örten bir dönüşümdür:
$$ \Phi(z) = (\wp(z), \wp'(z)) \quad (z \notin \Lambda), \qquad \Phi(0) = O $$ {#eq:ell-phi}
:::

::: proof
Dönüşüm iyi tanımlıdır, çünkü $\wp$ ve $\wp'$ eliptiktir. Değerleri @thm:ell-differential-equation gereğince $E$ üzerindedir. Diskriminant, @prop:ell-distinct-roots gereğince $0$ değildir.

Örten: $(x, y) \in E$ olsun. $\wp - x$ fonksiyonunun mertebesi $2$'dir, bu yüzden @thm:ell-zeros-poles gereğince bir $z$ sıfırı vardır. $\wp$ çift olduğundan $-z$ de bir sıfırdır. Şimdi $\wp'(z)^2 = 4x^3 - g_2 x - g_3 = y^2$, dolayısıyla $y = \wp'(z)$ ya da $y = -\wp'(z) = \wp'(-z)$ olur. Yani $(x, y) = \Phi(z)$ ya da $(x, y) = \Phi(-z)$.

Bire bir: $O$'ya yalnızca kafes noktaları gider. $z, w \notin \Lambda$ için $\Phi(z) = \Phi(w)$ olsun. O zaman $z$ ve $w$, $\wp - \wp(z)$ fonksiyonunun sıfırlarıdır. Bu fonksiyonun mertebesi $2$'dir ve sıfırları $z$ ile $-z$'dir, dolayısıyla $w \equiv z$ ya da $w \equiv -z$ olur. İkinci durumda $\wp'(z) = \wp'(w) = \wp'(-z) = -\wp'(z)$ olur, yani $\wp'(z) = 0$ ve @prop:ell-distinct-roots gereğince $z$ bir yarım periyottur. O zaman $-z \equiv z$ olur ve yine $w \equiv z$ bulunur.
:::

$\omega_1 > 0$ ve $\omega_2 \in i\mathbb{R}$ olan dikdörtgen bir kafes için @fig:ell-wp-real içindeki resim, gerçek noktaların nereden geldiğini gösteriyor. Gerçek eksende $\wp$, $[e_1, \infty)$ içindeki değerleri alır ve $\Phi$, $\mathbb{R}/\mathbb{Z}\omega_1$ çemberini dal üzerine götürür. $\frac{\omega_2}{2} + \mathbb{R}$ doğrusu üzerinde $\wp$, $[e_3, e_2]$ içindeki değerleri alır ve $\Phi$ bu ikinci çemberi oval üzerine götürür. Böylece eğrinin iki gerçek parçası, @fig:ell-torus içindeki resimde görülen çemberlerden ikisidir.

## Toplama teoremi

$\mathbb{C}/\Lambda$ toru toplama altında bir gruptur. $\Phi$ dönüşümü bu toplamı eğriye taşır. Sonraki teorem, $\Phi(z + w)$ noktasının koordinatlarını $\Phi(z)$ ve $\Phi(w)$ noktalarının koordinatları cinsinden verir.

::: theorem thm:ell-addition (Toplama teoremi)
$z, w, z + w \notin \Lambda$ ve $\wp(z) \ne \wp(w)$ olan $z, w \in \mathbb{C}$ için şu eşitlik geçerlidir:
$$ \wp(z + w) = -\wp(z) - \wp(w) + \frac14 \left( \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)} \right)^2 . $$ {#eq:ell-addition}
:::

::: proof
$m = \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)}$ ve $b = \wp'(z) - m \wp(z)$ olsun. $y = m x + b$ doğrusu $\Phi(z)$ ve $\Phi(w)$ noktalarından geçer. Şu fonksiyonu ele alın:
$$ f(u) = \wp'(u) - m \wp(u) - b $$
Bu fonksiyon, mertebesi $3$ olan eliptik bir fonksiyondur. Her kafes noktasında üç katlı bir kutbu vardır ve başka kutbu yoktur. $z$ ve $w$ noktalarında sıfır olur. @thm:ell-zeros-poles gereğince, katlılıklarıyla sayıldığında bir temel paralelkenarda üçüncü bir $u$ sıfırı vardır. @thm:ell-abel gereğince üç sıfırın toplamı, üç kutbun toplamına denktir ve bu toplam $0$'dır. Yani $u \equiv -(z + w)$ olur ve $\Phi(-(z + w))$ noktası da doğru üzerindedir.

Şimdi $f$ fonksiyonunun bir $u$ sıfırı için $x = \wp(u)$ alın. O zaman $(m x + b)^2 = \wp'(u)^2 = 4x^3 - g_2 x - g_3$ olur, dolayısıyla $x$ şu polinomun bir köküdür:
$$ q(x) = 4x^3 - g_2 x - g_3 - (m x + b)^2 = 4x^3 - m^2 x^2 - (g_2 + 2mb) x - g_3 - b^2 . $$
Yani $\wp(z)$, $\wp(w)$ ve $\wp(z + w)$, $q$'nun kökleridir. Önce bu üç sayının farklı olduğunu varsayalım. O zaman bunlar $q$'nun bütün kökleridir ve toplamları $\frac{m^2}{4}$'tür. Bu da @eq:ell-addition eşitliğidir.

Bu varsayımı kaldırmak için $z$'yi sabitleyin ve $w$ değişsin. @eq:ell-addition eşitliğinin iki tarafı da $w$'nun $\mathbb{C}$ üzerinde meromorf fonksiyonlarıdır. $\wp(a) = \wp(c)$ yalnızca $a \equiv \pm c$ için doğru olduğundan, $w \equiv \pm z$, $w \equiv -2z$, $2w \equiv -z$ ya da $w \equiv 0$ olmadıkça üç sayı birbirinden farklıdır. Bu $w$ değerleri ayrık bir küme oluşturur. Böylece iki taraf ayrık bir kümenin dışında eşit olur ve özdeşlik teoremi (@thm:cif-identity) gereğince ikisinin de tanımlı olduğu her yerde eşit olur.
:::

@eq:ell-addition içinde $w \to z$ limiti *ikileme formülünü* verir. Formüldeki oran $\wp''(z)/\wp'(z)$'ye yakınsar, dolayısıyla şu eşitlik elde edilir:
$$ \wp(2z) = -2 \wp(z) + \frac14 \left( \frac{\wp''(z)}{\wp'(z)} \right)^2 , $$ {#eq:ell-duplication}
ve @eq:ell-wp-second ile birlikte bu, $\wp(z)$'nin rasyonel bir fonksiyonudur. Bu fonksiyon @exr:ell-duplication alıştırmasında açıkça yazılıyor.

## Eğri üzerindeki grup yasası

@thm:ell-addition ispatı geometrik bir kural içerir. Bir doğru üzerindeki $\Phi(z_1)$, $\Phi(z_2)$, $\Phi(z_3)$ üç noktası için $z_1 + z_2 + z_3 \equiv 0$ olur. $\wp$ çift, $\wp'$ tek olduğundan $\Phi(-z)$ noktası, $\Phi(z)$ noktasının $x$-eksenine göre yansımasıdır. Bu yüzden $E$ üzerinde *kiriş çizimiyle* bir toplam tanımlarız: $P$ ve $Q$'yu toplamak için bunlardan geçen doğruyu çizin, doğrunun eğri üzerindeki üçüncü $R$ noktasını alın ve $P + Q$ noktasını elde etmek için $R$'yi yansıtın. @fig:ell-addition içindeki resim bu çizimi gösteriyor.

::: figure fig:ell-addition {fig=n5-ell-addition width=0.6}
$y^2 = 4x^3 - 4x + 4$ üzerinde kiriş çizimi. $P$ ve $Q$'dan geçen doğru eğriyi üçüncü bir $R$ noktasında keser. $R$'nin $x$-eksenine göre yansıması $P + Q$'dur.
:::

Bazı durumlar dikkat ister. $P = Q$ ise doğru $P$ noktasındaki teğettir. $Q$, $P$'nin yansıması ise doğru dikeydir ve üçüncü noktası $O$'dur, dolayısıyla $P + Q = O$ olur. $O$ noktası etkisiz elemandır ve $(x, y)$ noktasının tersi $(x, -y)$ noktasıdır.

@prop:ell-torus-curve ve @thm:ell-addition ispatı gereğince kiriş çizimi şunu sağlar:
$$ \Phi(z + w) = \Phi(z) + \Phi(w) . $$ {#eq:ell-group-law}
Yani kiriş çizimi $E$'yi bir değişmeli grup yapar ve $\Phi$ bir grup izomorfizmasıdır. Birleşme özelliği, doğrudan cebirsel bir ispatın zor kısmıdır. Burada bu özellik, $\mathbb{C}$ içindeki birleşme özelliğinden gelir. @exr:ell-group-law alıştırması bir durum için cebirsel ispatı istiyor.

Kiriş çiziminin formülleri yalnızca cisim işlemlerini kullanır. Bu yüzden bir $K$ cisminde $g_2$ ve $g_3$ için, koordinatları $K$ içinde olan $E$ noktaları bir alt grup oluşturur. $K = \mathbb{Q}$ için bu grup, sayılar kuramının büyük bir bölümünün konusudur. $y = 0$ olan noktalar $\Phi(\frac{\omega_1}{2})$, $\Phi(\frac{\omega_1 + \omega_2}{2})$, $\Phi(\frac{\omega_2}{2})$ olan üç noktadır ve grupta mertebeleri $2$'dir.

::: check chk:ell-curves
@fig:ell-addition içindeki $y^2 = 4x^3 - 4x + 4$ eğrisi üzerinde: (a) $g_2^3 - 27 g_3^2 \ne 0$ olduğunu kontrol edin; (b) $P = (0, 2)$ ve $Q = (1, 2)$ noktalarını toplamak için kiriş çizimini kullanın; (c) koordinatları gerçek olan ve $P + P = O$ sağlayan $P \ne O$ noktalarını bulun.
:::
