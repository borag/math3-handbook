---
title: Wiener ve Hopf'un tekniği
source: content/N24-integral-equations/09-wiener-hopf/06-whop-technique.md
source_hash: "6c7b3111"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki yarı düzleme ayırma, integral denklemlerinden fazlası için işe yarar. Koşulun türünün bir noktada değiştiği sınır değer problemlerini çözer. İşte bu türden bir problem (@fig:whop-mixed). $y > 0$ için şunu sağlayan $u(x, y)$'yi bulun:
$$ \Delta u = u , \qquad u(x, 0) = e^{-x} \ \text{ şu değerler için: } x > 0 , \qquad \partial_y u(x, 0) = 0 \ \text{ şu değerler için: } x < 0 . $$ {#eq:whop-mixed}
Örneğin $u$, yüzlerinden ısı kaybeden ince bir levhanın kararlı sıcaklığı olabilir. Kenarı $x > 0$ için $e^{-x}$ sıcaklığında tutulur, $x < 0$ için ise ısıya karşı yalıtılmıştır. 0 noktasının yakınında kenardan ne kadar ısı geçer?

::: figure fig:whop-mixed {fig=n24-whop-mixed width=0.85}
İki sınır koşuluyla yarı düzlem ve $u$ çözümünün düzey eğrileri. Eğriler kenarın yalıtılmış kısmını dik açıyla keser. $u = e^{-x}$ değerinin verildiği öteki kısımda biterler ve 0 noktasında sıkışırlar.
:::

## Fonksiyonların sınıfı

Hangi fonksiyonlara izin verdiğimizi ve sınır koşullarının ne anlama geldiğini söylemeliyiz. $u$, $y > 0$ için $C^2$ sınıfından ve şu özellikleri taşıyan bir fonksiyon olsun:
$$ \Delta u = u , \qquad \int_0^\infty \int_{-\infty}^\infty \big( |u|^2 + |\nabla u|^2 \big) \, dx \, dy < \infty . $$ {#eq:whop-energy-class}
$u$'nun *sonlu enerjisi* olduğunu söyleriz. $m(\omega) = \sqrt{\omega^2 + 1}$ koyalım.

::: lemma lem:whop-representation (Sonlu enerjili çözümler) {lean="none: Mathlib has no boundary values for functions with a finite Dirichlet integral"}
$u$, @eq:whop-energy-class içindeki gibiyse $\mathbb{R}$ üzerinde $\int m |A|^2 \, d\omega < \infty$ olan ve şunu sağlayan bir $A$ fonksiyonu vardır:
$$ u(x, y) = \frac{1}{2\pi} \int_{-\infty}^\infty A(\omega) \, e^{-m(\omega) y} \, e^{-i\omega x} \, d\omega \qquad (y > 0) . $$ {#eq:whop-representation}
Tersine, böyle her $A$ için bu formül @eq:whop-energy-class özelliklerini taşıyan bir fonksiyon verir. Her iki durumda
$$ \int_0^\infty \int_{-\infty}^\infty \big( |u|^2 + |\nabla u|^2 \big) \, dx \, dy = \frac{1}{2\pi} \int_{-\infty}^\infty m(\omega) \, |A(\omega)|^2 \, d\omega . $$ {#eq:whop-energy}
$y \to 0$ iken $u(\cdot, y)$ fonksiyonları $L^2(\mathbb{R})$'de $\hat f = A$ olan $f$ fonksiyonuna yakınsar.
:::

::: proof
Plan şudur: $u$'nun $\infty$'da 0'a yakınsadığını gösteririz ve sınır değer problemini $y \ge \delta$'da bir formülle çözeriz. Maksimum ilkesi gereğince formül $u$'yu verir. Sonra $\delta \to 0$ alırız.

*Adım 1: $u$, $\infty$'da küçüktür.* $u$'nun gerçek olduğunu varsayabiliriz. $\Delta(u^2) = 2|\nabla u|^2 + 2u^2 \ge 0$'dır. Bir diskte @prop:green-flux-form gereğince, $u^2$'nin bir nokta çevresinde $\varrho$ yarıçaplı çember üzerindeki ortalamasının $\varrho$'ya göre türevi, $\Delta(u^2)$'nin disk üzerindeki integralinin $2\pi\varrho$'ya bölümüdür. Demek ki bu ortalamalar $\varrho$ ile artar ve $u(P)^2$, $u^2$'nin yarı düzlemdeki $P$ merkezli her disk üzerindeki ortalamasından büyük değildir. Yarıçapı $\frac\delta2$ ve $y \ge \delta$ ile $P = (x, y)$ alın. $u^2$ integrallenebilir olduğundan, $|P| \to \infty$ iken bu diskler üzerindeki integrali 0'a yakınsar. Demek ki $y \ge \delta$'da $|(x, y)| \to \infty$ iken $u(x, y) \to 0$'dır.

*Adım 2: bir formül.* Tonelli teoremi gereğince $g(x) = u(x, \delta)$ ve $g'(x) = \partial_x u(x, \delta)$, hemen hemen her $\delta > 0$ için $L^2(\mathbb{R})$'dedir. Böyle bir $\delta$ için $m \hat g \in L^2$'dir (@prop:tdis-sobolev-integer). $\frac1m \in L^2$ olduğundan Cauchy-Schwarz eşitsizliği $\hat g \in L^1$ verir. Şöyle koyalım:
$$ w(x, y) = \frac{1}{2\pi} \int_{-\infty}^\infty \hat g(\omega) \, e^{-m(y - \delta)} \, e^{-i\omega x} \, d\omega \qquad (y \ge \delta) . $$
Bu fonksiyon $y \ge \delta$ için süreklidir ve $w(x, \delta) = g(x)$'tir. $y > \delta$ için integralin altında türev alabiliriz ve $\Delta w = (m^2 - \omega^2) w = w$ integralin altında geçerlidir.

Ayrıca $\infty$'da $w \to 0$'dır. Bunu görmek için $\varepsilon > 0$ olsun ve $\lVert \hat g - h \rVert_1 < \varepsilon$ olan kompakt destekli pürüzsüz bir $h$ fonksiyonu alın. Bu, $w$'yi her yerde en çok $\varepsilon$ kadar değiştirir. $h$ için integral en çok $\lVert h \rVert_1 e^{-(y - \delta)}$'dır ve bu, büyük $y$ için küçüktür. Sınırlı bir aralıktaki $y$'ler için $\omega$'ya göre bir kısmi integrasyon, integralin en çok $\frac{C}{|x|}$ olduğunu gösterir.

*Adım 3: $u = w$.* $D = u - w$ farkı $y \ge \delta$ için süreklidir, $y = \delta$ için 0'dır, $\infty$'da 0'a yakınsar ve $\Delta D = D$'yi sağlar. Gerçek kısmı bir yerde pozitif olsaydı $y > \delta$ olan bir noktada pozitif bir maksimumu olurdu. Orada $\Delta \operatorname{Re} D \le 0$'dır, ama aynı zamanda $\Delta \operatorname{Re} D = \operatorname{Re} D > 0$'dır. Bu olanaksızdır. $-\operatorname{Re} D$ ve sanal kısım için aynı biçimde akıl yürütürüz, dolayısıyla $D = 0$'dır.

*Adım 4: $\delta \to 0$.* $u(\cdot, \delta)$ için $g_\delta$ yazın. Adım 2'deki gibi iki $\delta < \delta'$ değeri için, $w$'nin formülü $y = \delta'$'de $\hat g_{\delta'} = \hat g_\delta e^{-m(\delta' - \delta)}$ verir. Demek ki $A = \hat g_\delta e^{m\delta}$, $\delta$'ya bağlı değildir ve @eq:whop-representation, istenen kadar küçük $\delta$'larla $y \ge \delta$ için geçerlidir. $x$'e göre Plancherel teoremi gereğince
$$ \int_\delta^\infty \int_{-\infty}^\infty \big( |u|^2 + |\nabla u|^2 \big) \, dx \, dy = \frac{1}{2\pi} \int_{-\infty}^\infty (1 + \omega^2 + m^2) \, |A|^2 \, \frac{e^{-2m\delta}}{2m} \, d\omega = \frac{1}{2\pi} \int_{-\infty}^\infty m \, |A|^2 e^{-2m\delta} \, d\omega . $$
$\delta \to 0$ için monoton yakınsaklık @eq:whop-energy eşitliğini verir ve sağ taraf sonludur.

*Karşıt.* $\int m|A|^2 \, d\omega < \infty$ ise $y > 0$ için $e^{-my}$ çarpanı integralin altında bütün türevlere izin verir ve $\Delta u = u$'dur. Son hesap @eq:whop-energy eşitliğini verir. Son olarak $\widehat{u(\cdot, y)} - A = (e^{-my} - 1)A$, baskın yakınsaklık gereğince $L^2$'de 0'a yakınsar.
:::

Demek ki $f(x) = u(x, 0)$, $L^2(\mathbb{R})$'de bir limit olarak vardır. $\partial_y u(\cdot, y)$ türevinin dönüşümü $-m A e^{-my}$'dir ve bunun $L^2$'de bir limiti olmayabilir. Ama kompakt destekli her pürüzsüz $\varphi$ için $\int \partial_y u(x, y) \varphi(x) \, dx$ sayılarının $y \to 0$ iken bir limiti vardır. Bu limit $-\frac{1}{2\pi} \int m(\omega) A(\omega) \hat\varphi(-\omega) \, d\omega$'dır. Demek ki bir çözümün ne olduğunu söyleyebiliriz.

::: definition def:whop-mixed (Karma problemin çözümü) {lean="none: rests on lem:whop-representation"}
@eq:whop-energy-class özelliklerini taşıyan bir $u$ fonksiyonu, şunlar sağlanıyorsa @eq:whop-mixed *karma problemini çözer*:

1. $f$ sınır fonksiyonu hemen hemen her $x > 0$ için $f(x) = e^{-x}$'i sağlar;
2. her $\varphi \in C_c^\infty(-\infty, 0)$ için, $y \to 0$ iken $\int \partial_y u(x, y) \, \varphi(x) \, dx \to 0$'dır.
:::

## Teknik

Sınır üzerinde iki fonksiyon bilinmiyor: $x > 0$ için $q(x) = -\partial_y u(x, 0)$ akısı ve $x < 0$ için $f(x)$ sınır değeri. Onları bulmak için şimdilik ikisinin de integrallenebilir olduğunu varsayıyoruz. Aşağıdaki teorem bu varsayımı gerektirmez. Şöyle koyalım:
$$ H(\omega) = \int_0^\infty q(x) \, e^{i\omega x} \, dx , \qquad F_-(\omega) = \int_{-\infty}^0 f(x) \, e^{i\omega x} \, dx . $$
O zaman $H$, $\operatorname{Im} \omega \ge 0$ için sınırlı ve sürekli, $\operatorname{Im} \omega > 0$ için holomorftur ve $F_-$ alt yarı düzlemde bu özellikleri taşır. $(0, \infty)$ üzerindeki $e^{-x}$ fonksiyonunun dönüşümü $\frac{i}{\omega + i}$'dir. @eq:whop-representation gereğince akının dönüşümü, sınır fonksiyonunun dönüşümünün $m$ katıdır:
$$ H(\omega) = \sqrt{\omega^2 + 1} \, \Big( \frac{i}{\omega + i} + F_-(\omega) \Big) , \qquad \omega \in \mathbb{R} . $$ {#eq:whop-technique}
Bu, @eq:whop-half-line-transform içindeki gibi, bilinmeyen iki fonksiyonu olan bir denklemdir. **Wiener-Hopf tekniği** (Wiener-Hopf technique) onu dört hamlede çözer.

*Çarpanlara ayırın.* Her karekökün esas dalını alırız. O zaman $\sqrt{\omega + i}$, $\operatorname{Im} \omega > -1$ için, $\sqrt{\omega - i}$ ise $\operatorname{Im} \omega < 1$ için holomorftur. Gerçek $\omega$ için $\omega + i$ ve $\omega - i$ sayılarının argümanları zıt işaretlidir, dolayısıyla $\sqrt{\omega^2 + 1} = \sqrt{\omega + i} \sqrt{\omega - i}$'dir. Üst yarı düzlemin çarpanına böleriz:
$$ \frac{H(\omega)}{\sqrt{\omega + i}} = \sqrt{\omega - i} \, F_-(\omega) + \frac{i \sqrt{\omega - i}}{\omega + i} . $$

*Ayırın.* Son terim, $-i$'deki bir kutup dışında alt yarı düzlemde holomorftur. Bu noktada $\sqrt{\omega - i} = \sqrt{-2i} = 1 - i$ ve $i(1 - i) = 1 + i$'dir. Demek ki kutbu sol tarafa taşırız:
$$ \frac{H(\omega)}{\sqrt{\omega + i}} - \frac{1 + i}{\omega + i} = \sqrt{\omega - i} \, F_-(\omega) + i \, \frac{\sqrt{\omega - i} - (1 - i)}{\omega + i} . $$ {#eq:whop-technique-split}

*Devam ettirin.* Sol taraf üst yarı düzlemde, sağ taraf alt yarı düzlemde holomorftur. Gerçek doğru üzerinde uyuşurlar. Demek ki, @prop:whop-unique-factors önermesinin ispatındaki akıl yürütme gereğince, birlikte bir $E$ tam fonksiyonu oluştururlar.

*Büyümeyi kullanın.* Sol taraf sınırlıdır, sağ taraf ise en çok $C(1 + |\omega|)^{1/2}$'dir. Demek ki $E$ bir polinomdur (@prop:cif-polynomial-growth) ve büyümesi $\omega$'nınkinden azdır. Buradan $E$ sabittir. Üst yarı düzlemde $|\omega| \to \infty$ iken sol taraf 0'a yakınsar, dolayısıyla $E = 0$'dır.

@eq:whop-technique-split eşitliğinin sol tarafı artık 0'dır ve bu, akıyı verir:
$$ H(\omega) = \frac{1 + i}{\sqrt{\omega + i}} . $$ {#eq:whop-flux-transform}
$(0, \infty)$ üzerindeki $x^{-1/2} e^{-x}$ için dönüşüm $\Gamma(\frac12) (1 - i\omega)^{-1/2} = \sqrt\pi \, e^{i\pi/4} / \sqrt{\omega + i}$'dir, çünkü $1 - i\omega = -i(\omega + i)$'dir. $1 + i = \sqrt2 \, e^{i\pi/4}$ olduğundan akı $q(x) = \sqrt{\frac2\pi} \, x^{-1/2} e^{-x}$'tir.

Çözümün kendisinin sınır üzerindeki dönüşümü $A = \frac Hm$'dir. Ters dönüşüm *tamamlayıcı hata fonksiyonu* $\operatorname{erfc}(s) = \frac{2}{\sqrt\pi} \int_s^\infty e^{-t^2} \, dt$'ye götürür. Onu hesaplamıyoruz, çünkü sonuç doğrudan kontrol edilebilir.

## Teorem

::: theorem thm:whop-mixed-problem (Karma problem) {lean="none: rests on lem:whop-representation"}
@eq:whop-mixed karma problemini çözen, sonlu enerjili tam olarak bir $u$ vardır. $r = \sqrt{x^2 + y^2}$ ile bu şudur:
$$ u(x, y) = e^{-x} \operatorname{erfc} \sqrt{r - x} . $$ {#eq:whop-mixed-solution}
$x < 0$ için sınır değeri $e^{|x|} \operatorname{erfc} \sqrt{2|x|}$'dir. $x > 0$ için $\partial_y u(x, 0)$ türevi vardır ve
$$ -\partial_y u(x, 0) = \sqrt{\frac{2}{\pi x}} \, e^{-x} . $$ {#eq:whop-flux}
:::

::: proof
Plan şudur: teklik için ikinci koşulu iki çözümün farkının kendisiyle test ederiz ve bu, enerjiyi verir. Varlık için formülü kontrol ederiz.

*Adım 1: teklik.* $u$, sınır fonksiyonu $f$ olan, iki çözümün farkı ve $A = \hat f$ olsun. O zaman $(0, \infty)$ üzerinde hemen hemen her yerde $f = 0$'dır ve
$$ \int_{-\infty}^\infty m(\omega) \, A(\omega) \, \hat\varphi(-\omega) \, d\omega = 0 \qquad \text{şu fonksiyonların her biri için: } \varphi \in C_c^\infty(-\infty, 0) . $$ {#eq:whop-test}
$\varphi$, $\psi$'nin karmaşık eşleniğiyse $\hat\varphi(-\omega)$, $\hat\psi(\omega)$'nın karmaşık eşleniğidir. $\int m |\hat\psi_j - A|^2 \, d\omega \to 0$ olan $\psi_j \in C_c^\infty(-\infty, 0)$ fonksiyonlarının var olduğunu iddia ediyoruz. @eq:whop-test ve Cauchy-Schwarz eşitsizliği gereğince bu, $\int m |A|^2 \, d\omega = 0$ verir, dolayısıyla $u = 0$'dır.

$\psi_j$'yi üç adımda kurarız ve her adım bu normda küçük bir hata yapar. Birincisi, $f$'yi sola kaydırırız: $f(x + \varepsilon)$'un dönüşümü $e^{-i\omega\varepsilon} A$'dır ve baskın yakınsaklık gereğince $\int m |e^{-i\omega\varepsilon} - 1|^2 |A|^2 \, d\omega \to 0$'dır. Bu fonksiyon $x > -\varepsilon$ için 0'dır. İkincisi, $\eta < \varepsilon$ ile, $(-\eta, \eta)$'nın dışında 0 ve $\int \varrho_\eta = 1$ olan pürüzsüz bir $\varrho_\eta \ge 0$ fonksiyonuyla evrişimi alırız. Dönüşüm, 1 ile sınırlı olan ve $\eta \to 0$ iken 1'e yakınsayan $\hat\varrho_\eta$ ile çarpılır. Elde edilen $\psi$ pürüzsüzdür, $x > -\varepsilon + \eta$ için 0'dır ve $\psi$ ile $\psi'$, $L^2$'dedir. Üçüncüsü, $\chi$, 0'ın yakınında $\chi = 1$ olan kompakt destekli pürüzsüz bir fonksiyon olsun. O zaman $R \to \infty$ iken $\chi(\frac xR) \psi$, $L^2$'de $\psi$'ye yakınsar ve türev için de aynısı geçerlidir. $m \le 1 + \omega^2$ olduğundan $m$'li integral, bu iki $L^2$ normunun karelerinin toplamının en çok $2\pi$ katıdır.

*Adım 2: denklem.* $s = \sqrt{r - x}$ olsun. Kutupsal koordinatlarda $r - x = 2r \sin^2 \frac\theta2$'dir, dolayısıyla $s = \sqrt{2r} \, \sin \frac\theta2$'dir. Bu, $z = x + iy$ ile, $\sqrt z$ holomorf fonksiyonunun sanal kısmının $\sqrt2$ katıdır. Buradan $\Delta s = 0$'dır. $\sqrt z$'nin türevi $\frac{1}{2\sqrt z}$'dir, dolayısıyla
$$ |\nabla s|^2 = \frac{2}{4|z|} = \frac{1}{2r} , \qquad \partial_x s = \sqrt2 \operatorname{Im} \frac{1}{2\sqrt z} = -\frac{\sin(\theta/2)}{\sqrt{2r}} = -\frac{s}{2r} . $$
$F(s) = \operatorname{erfc}(s)$ fonksiyonu $F'' = -2sF'$'yü sağlar. $u = e^{-x} F(s)$ için şunu elde ederiz:
$$ \Delta u = e^{-x} \big( F - 2F' \, \partial_x s + F'' \, |\nabla s|^2 + F' \, \Delta s \big) = e^{-x} \Big( F + \frac{sF'}{r} - \frac{2sF'}{2r} \Big) = u . $$

*Adım 3: sonlu enerji.* $s \ge 0$ için $\operatorname{erfc}(s) \le e^{-s^2}$'dir, çünkü $t \ge 0$ için $s^2 + t^2 \le (s + t)^2$'dir. Demek ki $0 < u \le e^{-x - (r - x)} = e^{-r}$'dir. Ayrıca $|F'(s)| = \frac{2}{\sqrt\pi} e^{-s^2}$'dir ve
$$ |\nabla u| \le u + e^{-x} |F'(s)| \, |\nabla s| \le e^{-r} \Big( 1 + \frac{2}{\sqrt\pi} \cdot \frac{1}{\sqrt{2r}} \Big) . $$
Bunun karesi yarı düzlem üzerinde integrallenebilirdir, çünkü $\frac1r$ düzlemde 0'ın yakınında integrallenebilirdir.

*Adım 4: sınır koşulları.* $y \to 0$ olsun. $x > 0$ için $s \to 0$ ve $u \to e^{-x}$'tir. $x < 0$ için $s \to \sqrt{2|x|}$'dir. $u \le e^{-|x|}$ olduğundan yakınsama $L^2(\mathbb{R})$'de de geçerlidir, dolayısıyla $x > 0$ için sınır fonksiyonu $f(x) = e^{-x}$'tir. Bu, birinci koşuldur. $x < 0$ olan bir $(x, 0)$ noktasının yakınında @eq:whop-mixed-solution formülü, $y$'ye göre çift olan pürüzsüz bir fonksiyon tanımlar. Demek ki $y \to 0$ iken, $(-\infty, 0)$'ın her kompakt alt kümesi üzerinde düzgün olarak, $\partial_y u(x, y) \to 0$'dır. Bu, ikinci koşuldur.

*Adım 5: akı.* $x > 0$ ve $y \to 0$ için $\theta \to 0$'dır ve
$$ \partial_y s = \sqrt2 \operatorname{Im} \frac{i}{2\sqrt z} = \frac{\cos(\theta/2)}{\sqrt{2r}} \to \frac{1}{\sqrt{2x}} , \qquad \partial_y u = e^{-x} F'(s) \, \partial_y s \to -\frac{2}{\sqrt\pi} \cdot \frac{e^{-x}}{\sqrt{2x}} . $$
Bu, @eq:whop-flux eşitliğidir.
:::

@fig:whop-flux çözümün iki sınır fonksiyonunu, akıyı ve değeri gösterir.

::: figure fig:whop-flux {fig=n24-whop-flux width=0.85}
Solda: $x > 0$ için kenardan geçen $\sqrt{2/(\pi x)} \, e^{-x}$ akısı. $x < 0$ için akı 0'dır. Sağda: $u$'nun sınır değeri; $x > 0$ için $e^{-x}$, $x < 0$ için $e^{|x|} \operatorname{erfc} \sqrt{2|x|}$'dir. 0'da 1 değeriyle süreklidir, ama soldaki eğimi sonsuzdur.
:::

0 noktasında akı $x^{-1/2}$ gibi sonsuza gider ve $u \approx 1 - \frac{2}{\sqrt\pi} \sqrt{2r} \sin \frac\theta2$'dir. @sec:siec-hypersingular kısmındaki çatlağın ucunda aynı karekök vardır. İki problemde de sınır üzerindeki koşulun türü bir noktada değişir ve $\frac12$ üssü bu değişmeden gelir.

::: pitfall pit:whop-energy (Enerji olmadan daha çok çözüm vardır)
$v = r^{-1/2} e^{-r} \sin \frac\theta2$ fonksiyonu $\Delta v = v$'yi sağlar. $x > 0$, $y = 0$ için 0'dır ve $x < 0$, $y = 0$ için $\partial_y v = 0$'dır. Demek ki $u + cv$, $y > 0$ ya da $x \ne 0$ olan her noktada @eq:whop-mixed içindeki üç koşulun hepsini sağlar. Ama $|\nabla v|$, 0'da $r^{-3/2}$ gibi büyür ve karesi orada integrallenebilir değildir. Teknikte $v$, bir $E \ne 0$ sabitine karşılık gelir. Akısı 0'da integrallenebilir değildir, dolayısıyla $q$ üzerindeki varsayımımız onu dışarıda bıraktı. Böyle problemlerde kenar noktasındaki koşul, problemin bir parçasıdır.
:::

::: example ex:whop-mixed-slow (Daha yavaş azalan bir sınır değeri)
$0 < c < 1$ olsun ve @eq:whop-mixed içinde $e^{-x}$ yerine $e^{-cx}$ koyun. Kutup $-i$'den $-ic$'ye kayar. Sol tarafa taşınacak sayı $i \sqrt{-ic - i} = \sqrt{1 + c} \, e^{i\pi/4}$'tür, dolayısıyla
$$ H(\omega) = \sqrt{1 + c} \, e^{i\pi/4} \, \frac{\sqrt{\omega + i}}{\omega + ic} = \sqrt{1 + c} \, \frac{e^{i\pi/4}}{\sqrt{\omega + i}} \Big( 1 + \frac{i(1 - c)}{\omega + ic} \Big) . $$
Dönüşümlerin bir çarpımı bir evrişimin dönüşümüdür. Demek ki tekniğin varsayımları altında akı şudur:
$$ q(x) = \sqrt{1 + c} \left( \frac{e^{-x}}{\sqrt{\pi x}} + \sqrt{1 - c} \; e^{-cx} \operatorname{erf} \sqrt{(1 - c)x} \right) , \qquad \operatorname{erf} = 1 - \operatorname{erfc} . $$ {#eq:whop-flux-slow}
$c \to 1$ için bu, @eq:whop-flux ifadesidir. Büyük $x$ için $\sqrt{1 - c^2} \, e^{-cx}$'e yakındır; bu, yalıtılmış kısımdan haberi olmayan $e^{-cx - \sqrt{1 - c^2} \, y}$ çözümünün akısıdır. $c = \frac12$ için ikisinin oranı $x = 0.1$'de 2.6482, $x = 1$'de 1.1666 ve $x = 4$'te 1.0085'tir.
:::

## Sommerfeld'in yarı düzlemi

Bu türün en iyi bilinen problemi optiktendir. Bir düzlem dalga, düzlemin bir yarı doğrusunu örten bir ekranla karşılaşır. Ekranın dışında $\Delta u + k^2 u = 0$ ve ekran üzerinde $u = 0$ olan bir $u$ aranır. Uzakta $u$, gelen dalganın, varsa yansıyan dalganın ve azalan bir dalganın toplamı olmalıdır. Sommerfeld bunu 1896'da çözdü [@sommerfeld1896]. Çözümü bir kontur integralidir ve onu, denklemin bir Riemann yüzeyi üzerindeki çözümleriyle buldu; formülü [@merzon2021] verir. Sonraki literatür onu bu kısmın tekniğiyle de çözer. O zaman çarpanlara ayrılacak fonksiyon, sıfırları gerçek doğru üzerinde olan $\sqrt{\omega^2 - k^2}$'dir. Bu, $k$'si karmaşık olan problemlerin bir limiti olarak ele alınır. Bunu burada yapmıyoruz.

::: check chk:whop-technique
1. $x > 0$ üzerindeki sınır değeri $e^{-x}$ yerine $2e^{-x}$ ve $x < 0$ için $\partial_y u = 0$ olsun. $u$'yu bulun. $\int_0^\infty q(x) \, dx$ toplam akısı nedir?
2. “Büyümeyi kullanın” adımında yalnızca $|H(\omega)| \le C(1 + |\omega|)$'yı bilseydik $E$ hakkında ne bilirdik?
3. @thm:whop-mixed-problem teoreminin çözümü için $\int \int (|u|^2 + |\nabla u|^2) \, dx \, dy = \int_0^\infty q(x) \, e^{-x} \, dx$ olduğunu @eq:whop-energy ile gösterin. Değeri hesaplayın.
:::
