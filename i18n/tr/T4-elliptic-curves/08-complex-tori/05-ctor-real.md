---
title: Gerçek noktalar bir alt grup olarak
source: content/T4-elliptic-curves/08-complex-tori/05-ctor-real.md
source_hash: "5145ec47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simit üzerinde Bölüm 2'deki bir ya da iki gerçek parça karmaşık eşlenik alma işleminden gelir.

## Eşlenik alma ile sabit kalan kafesler

::: lemma lem:ctor-real-lattice (Gerçek kafesler)
$\bar\Lambda = \Lambda$ olsun. O zaman bir $\omega_1 > 0$ için $\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$ olur ve $\Lambda$'nın bir $\omega_1, \omega_2$ tabanı vardır. Bu taban ya $\omega_2 \in i\mathbb{R}$ olan *dikdörtgensel* bir taban ya da $v > 0$ olmak üzere $\omega_2 = \omega_1/2 + iv$ olan *eşkenar dörtgensel* bir tabandır.
:::

::: proof
$\lambda \in \Lambda$ için hem $\lambda + \bar\lambda = 2\operatorname{Re}\lambda$ hem de $\lambda - \bar\lambda = 2i\operatorname{Im}\lambda$ değeri $\Lambda$ içindedir. Böylece $\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$ ve $\Lambda \cap i\mathbb{R} = \mathbb{Z}iu$ olur, burada $\omega_1, u > 0$ ve $\Lambda_0 = \mathbb{Z}\omega_1 + \mathbb{Z}iu$ için $\Lambda_0 \subseteq \Lambda \subseteq \tfrac12\Lambda_0$ sağlanır. $\tfrac12\Lambda_0/\Lambda_0$ içindeki $\omega_1/2$, $iu/2$ ve $(\omega_1 + iu)/2$ sınıflarından ilk ikisi $\Lambda$ içinde değildir. Dolayısıyla $\Lambda = \Lambda_0$ olur ya da $\Lambda$'nın tabanı $\omega_1$, $(\omega_1 + iu)/2$ olur.
:::

$E$, $\mathbb{R}$ üzerinde bir eğri olsun. $g_2$ ve $g_3$ için toplamların eşleniğini almak, $\bar\Lambda$'nın $\Lambda$ ile aynı gerçek değişmezlere sahip olduğunu gösterir. Böylece @thm:ctor-j-agree içindeki teklik gereğince $\bar\Lambda = \Lambda$ olur. @eq:ell-wp eşitliğinin eşleniğini almak $\wp(\bar z) = \overline{\wp(z)}$ verir, dolayısıyla $\psi(\bar z) = \overline{\psi(z)}$ olur.

## Bir ya da iki çember

::: theorem thm:ctor-real-components (Gerçek noktalar)
$E$, kafesi $\Lambda$ olan ve $\mathbb{R}$ üzerinde tanımlı bir eliptik eğri olsun ve $\Lambda \cap \mathbb{R} = \mathbb{Z}\omega_1$ olsun.

1. $\Delta > 0$ ise $\Lambda$ dikdörtgensel olur, $E(\mathbb{R}) = \psi(\mathbb{R}) \cup \psi(\omega_2/2 + \mathbb{R})$ iki çemberdir ve $E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ olur.
2. $\Delta < 0$ ise $\Lambda$ eşkenar dörtgensel olur ve $E(\mathbb{R}) = \psi(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z}$ olur.

Her iki durumda da $t \mapsto \psi(t\omega_1)$, $\mathbb{R}/\mathbb{Z}$ grubundan $O$ noktasından geçen $E^0(\mathbb{R})$ parçası üzerine bir izomorfizmadır.
:::

::: proof
$\psi(z)$ noktası, ancak ve ancak $z - \bar z = 2i\operatorname{Im}z \in \Lambda \cap i\mathbb{R}$ ise gerçektir. Dikdörtgensel bir kafeste $\Lambda \cap i\mathbb{R} = \mathbb{Z}\omega_2$ olur, dolayısıyla $z \in \mathbb{R} + \mathbb{Z}\omega_2/2$ elde edilir. Bu da $\mathbb{R}/\mathbb{Z}\omega_1$ grubunun iki yan kümesini verir. Eşkenar dörtgensel bir kafeste $m\omega_1 + n\omega_2$ yalnızca $n = 2k$, $m = -k$ için sanaldır, yani $\Lambda \cap i\mathbb{R} = \mathbb{Z}\,2iv$ olur. O zaman $iv = \omega_2 - \omega_1/2$ olduğundan $z \in \mathbb{R} + \mathbb{Z}iv = \mathbb{R} + \Lambda$ olur. Her iki durumda da $t \mapsto \psi(t\omega_1)$, çekirdeği $\mathbb{Z}$ olan sürekli bir homomorfizmadır.

@eq:ell-roots gereğince $\Delta = g_2^3 - 27g_3^2 = 16\big((e_1 - e_2)(e_1 - e_3)(e_2 - e_3)\big)^2$ olur. Dikdörtgensel bir kafeste her $h$ yarım periyodu için $\bar h \equiv h$ sağlanır, bu yüzden $e_i$ değerleri gerçektir ve $\Delta > 0$ olur. Eşkenar dörtgensel bir kafeste $\bar\omega_2 = \omega_1 - \omega_2$ olur, bu yüzden $e_1$ gerçektir ve $e_3 = \bar e_2$ olur. O zaman $(e_1 - e_2)(e_1 - e_3) = |e_1 - e_2|^2 > 0$ ve $(e_2 - e_3)^2 < 0$ olur, dolayısıyla $\Delta < 0$ çıkar.
:::

Bu, @prop:glaw-real-components ile uyumludur ve oval, $\psi(\omega_2/2) + E^0(\mathbb{R})$ yan kümesidir (@fig:ctor-real).

::: figure fig:ctor-real {fig=t4-ctor-real width=0.95}
Üstte: $\Delta = 37$ olan $y^2 + y = x^3 - x$ eğrisinin dikdörtgensel kafesi. $\operatorname{Im}z = 0$ ve $\operatorname{Im}z = \operatorname{Im}\omega_2/2$ doğruları sağdaki dalı ve ovali verir. Altta: $\Delta = -1728$ olan $y^2 = x^3 - 2$ eğrisinin eşkenar dörtgensel kafesi. Yalnızca gerçek eksen gerçek noktalar verir, yani sağdaki tek parçayı.
:::

## Gerçek bir eğrinin periyotları

@alg:ctor-periods içindeki formülleri ispatlıyoruz. Dikdörtgensel bir kafeste $\wp$, $\mathbb{R}$ üzerinde, $i\mathbb{R}$ üzerinde ve yarım periyotlardan geçen, bunlara paralel doğrular üzerinde gerçektir. $Q$, köşeleri $0$, $\omega_1/2$, $(\omega_1 + \omega_2)/2$ ve $\omega_2/2$ olan kapalı dikdörtgen olsun. $Q$'nun birbirinden farklı hiçbir iki noktası $\Lambda$ modülünde işaret farkıyla denk değildir ve $\wp(z) = \wp(w)$ yalnızca $z \equiv \pm w$ için sağlanır. $Q$'nun sınırı boyunca $0$'dan $\omega_1/2$, $(\omega_1 + \omega_2)/2$ ve $\omega_2/2$ üzerinden yeniden $0$'a yürüyün. Bu açık yol üzerinde $\wp$ gerçek, sürekli ve birebirdir, dolayısıyla kesin monotondur. $\wp(t) \approx t^{-2}$ olduğundan $+\infty$'dan başlar, dolayısıyla azalır ve $\wp(it) \approx -t^{-2}$ olduğundan $-\infty$'a iner. Böylece $\wp(\omega_1/2) > \wp((\omega_1 + \omega_2)/2) > \wp(\omega_2/2)$ olur. $\wp$ çift ve periyodik bir fonksiyon olduğundan gerçek ekseni $[e_1, \infty)$ üzerine ve $\omega_2/2 + \mathbb{R}$ doğrusunu $[e_3, e_2]$ üzerine gönderir. Yani buradaki $e_i$ değerleri @sec:ctor-periods içindeki $e_1 > e_2 > e_3$ kökleridir. $\omega = dz$ olduğundan $E(\mathbb{R})$'nin her çemberi için $\int|\omega| = \omega_1$ olur, dolayısıyla $\Delta > 0$ için $\Omega_E = 2\omega_1$, $\Delta < 0$ için $\Omega_E = \omega_1$ olur.

$\omega_2 = iu$ için aynı yürüyüş, $s$ değeri $[0, u/2]$ üzerinde dolaşırken $\wp(\omega_1/2 + is)$ değerinin $e_1$'den $e_2$'ye birebir olarak azaldığını gösterir. Böylece $u/2 = \int_{e_2}^{e_1} dX/\sqrt{-f(X)}$ olur. $X = e_2 + (e_1 - e_2)\sin^2\theta$ dönüşümü ve @eq:ell-agm-period ile $u = \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$ bulunur. Eşkenar dörtgensel bir kafeste $\wp$, $i(0, v]$ üzerinde $-\infty$'dan $\wp(iv) = e_1$ değerine yükselir. Böylece $v = \int_{-\infty}^{e_1} dX/\sqrt{-f(X)}$ olur ve $X = e_1 - s$ bunu @prop:ctor-agm-period ispatındaki $\tfrac12I(-3e_1)$ ifadesine çevirir.

## Eliptik logaritma

$\psi(z)$ değerini hesaplamak için $\wp(z)$ ve $\wp'(z)$ değerlerine ihtiyacımız var. @prop:ell-wp-laurent içindeki Laurent serisini $\wp(z) = z^{-2} + \sum_{k \geq 2} c_kz^{2k-2}$ biçiminde yazın, burada $c_2 = g_2/20$ ve $c_3 = g_3/28$ olur. @eq:ell-differential-equation eşitliğinin türevi olan $\wp'' = 6\wp^2 - g_2/2$ içinde katsayıları karşılaştırmak, $k \geq 4$ için şunu verir:
$$ (2k + 1)(k - 3)\,c_k = 3\sum_{m = 2}^{k - 2} c_mc_{k - m} . $$ {#eq:ctor-laurent}
$0$'dan uzakta @eq:ell-duplication eşitliğini kullanırız. $X = \wp(z)$, $Y = \wp'(z)$ ve teğet eğimi $m = (12X^2 - g_2)/(2Y)$ ile $\Phi(2z)$ noktası şudur:
$$ X' = \frac{m^2}{4} - 2X , \qquad Y' = -Y - m(X' - X) . $$ {#eq:ctor-double}

Geri dönüş yolu, $E(\mathbb{R})$ üzerindeki Abel-Jacobi dönüşümüdür. $\wp$, $(0, \omega_1/2]$ üzerinde ve $\omega_2/2 + [0, \omega_1/2]$ üzerinde monoton olduğundan, ikiye bölme $X$ değerinden $t$ değerini bulur ve $Y$'nin işareti $t$ ile $\omega_1 - t$ arasında seçim yapar.

::: algorithm alg:ctor-wp-map (Eğriye ve geri dönen dönüşüm)
Girdi: bir kafes ve $z \in \mathbb{C}$; ya da gerçek bir eğri ve $E(\mathbb{R})$ içinden bir nokta.
1. Eğriye: $z$ değerini $\Lambda$ modülünde indirgeyin ve en kısa periyodu 1 olacak şekilde ölçekleyin
2. | $|z| \leq 1/3$ olana kadar $z$ değerini $k$ kez yarıya bölün ve serinin 40 terimini @eq:ctor-laurent ile toplayın
3. | @eq:ctor-double ile $k$ kez iki katına çıkarın ve ölçeklemeyi geri alın
4. Geriye: $(X, Y)$ değerini @eq:ctor-to-lattice ile bulun; $X \geq e_1$ ise $\wp(t) = X$ olan $t \in (0, \omega_1/2]$ değerini ikiye bölme yöntemiyle bulun
5. | $Y \leq 0$ ise $t$ değerini, değilse $\omega_1 - t$ değerini döndürün
6. Değilse $\wp(\omega_2/2 + t) = X$ olan $t \in [0, \omega_1/2]$ değerini ikiye bölme yöntemiyle bulun
7. | $Y \geq 0$ ise $\omega_2/2 + t$ değerini, değilse $\omega_2/2 + \omega_1 - t$ değerini döndürün
:::

Ölçeklemeden sonra $|z| \leq 1/3$ iken her terim bir öncekinin yaklaşık dokuzda birine iner. `examples/T4/torus/wp.go` içindeki `Wp` ve `Log` fonksiyonları iki yarıyı gerçekleştirir. $y^2 + y = x^3 - x$ üzerindeki $P = (0, 0)$ için @eq:ctor-37a, $e_3 \leq 0 \leq e_2$ iken $(X, Y) = (0, 1)$ verir, yani $P$ ovaldedir. `Log` şunu verir:
$$ z(P) = \frac{\omega_2}{2} + 0.9295927152853957\ldots , \qquad z(2P) = 1.8591854305707913\ldots , $$
burada $2P = (1, 0)$ daldadır ve `TestLog` testi $2z(P) \equiv z(2P)$ olduğunu kontrol eder. Cremona, $P$ noktasını $E(\mathbb{Q}) \cong \mathbb{Z}$ grubunun bir üreteci olarak listeler [@cremona1997]. $nP$ katları tek sayı olan $n$ için ovalde, çift sayı olan $n$ için daldadır.

::: check chk:ctor-real
1. $y^2 = x^3 - x$, $y^2 = x^3 - 2$ ve $y^2 + y = x^3 - x$ eğrilerinden hangilerinin kafesi dikdörtgenseldir?
2. Dikdörtgensel bir kafes için, mertebesi 2 olan üç gerçek noktanın $z$ değerlerini ve her birinin üzerinde bulunduğu $E(\mathbb{R})$ parçasını söyleyin.
3. $\Delta < 0$ olan, $\mathbb{R}$ üzerindeki bir eğrinin neden mertebesi 2 olan tek bir gerçek noktası vardır?
:::
