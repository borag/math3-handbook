---
title: Hopf çatallanması
source: content/N10-dynamical-systems/05-bifurcations/04-bif-hopf.md
source_hash: "38a83942"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N4, Hopf çatallanması teoremini (@thm:lzn-hopf) ifade etti ve ispatını ile $a$ sayısını kaynaklara bıraktı. @eq:bif-hopf-polar normal biçimiyle ikisi de artık yapılabilir. Bu kısım, $a$ için Taylor katsayıları cinsinden bir formül verir, teoremi bir ışın üzerindeki Poincaré dönüşümüyle ispatlar ve $a > 0$ olduğunda ne olduğunu anlatır.

## Birinci Lyapunov katsayısı

$x' = F(x, y)$, $y' = G(x, y)$, $0$ noktasında bir denge noktası olan ve özdeğerleri $\pm i\omega$, $\omega > 0$ olan bir düzlemsel vektör alanı olsun. Doğrusal bir koordinat değişimi doğrusal kısmı $x' = -\omega y$, $y' = \omega x$ biçimine getirir. Bu, pozitif yönde bir dönmedir. @alg:bif-lyapunov-coefficient bunun bir yolunu gösterir. O zaman sistem şu biçimi alır:
$$ x' = -\omega y + f(x, y) , \qquad y' = \omega x + g(x, y) , $$ {#eq:bif-hopf-coordinates}
burada $f$ ve $g$ ile bunların birinci türevleri $0$'da sıfırdır.

::: definition def:bif-lyapunov-coefficient (Birinci Lyapunov katsayısı)
@eq:bif-hopf-coordinates sistemi için, bütün türevler $0$'da alınmak üzere, şu sayıya **birinci Lyapunov katsayısı** (first Lyapunov coefficient) denir:
$$ a = \tfrac{1}{16} \big( f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy} \big) + \tfrac{1}{16\omega} \big( f_{xy}(f_{xx} + f_{yy}) - g_{xy}(g_{xx} + g_{yy}) - f_{xx} g_{xx} + f_{yy} g_{yy} \big) . $$ {#eq:bif-lyapunov-coefficient}
:::

Bu, @eq:bif-hopf-normal normal biçiminin kritik parametredeki $a = \operatorname{Re} c_1$ sayısıdır. İkinci dereceden terimleri yok eden değişken değişimini ve ardından geriye kalan üçüncü dereceden katsayıyı bulmak uzundur ama doğrudandır. Sonuç @eq:bif-lyapunov-coefficient formülüdür [@guckenheimer1983, Kısım 3.4]. $f$ ve $g$ ikinci dereceden terim içermiyorsa ikinci parantez sıfırdır ve @exr:bif-hopf-average, birinciyi $r'$ değerinin bir tur boyunca ortalamasını alarak türetir.

$a$ değeri koordinatlara bağlıdır. @eq:bif-hopf-coordinates biçimini koruyan doğrusal bir değişim, bir dönme ve ardından bir $x \mapsto kx$ ölçeklemesidir ve ölçekleme $a$ değerini $k^{-2}$ ile çarpar. Bu yüzden sistemin bir özelliği yalnızca $a$ sayısının işaretidir. $a$'yı içeren periyodik yörüngenin yarıçapı aynı koordinatlarda ölçülür.

::: example ex:bif-van-der-pol (van der Pol denklemi)
$x'' - (\mu - x^2) x' + x = 0$ denklemi, $x' = y$, $y' = -x + (\mu - x^2) y$ sistemidir. $0$'da $\left(\begin{smallmatrix} 0 & 1 \\ -1 & \mu \end{smallmatrix}\right)$ Jacobi matrisinin özdeğerleri $\frac{\mu}{2} \pm i\sqrt{1 - \mu^2/4}$ olur, yani $\alpha(\mu) = \mu/2$ ve $\omega(0) = 1$. $\mu = 0$ için dönme ters yöndedir ve $v = -y$ sistemi @eq:bif-hopf-coordinates biçimine getirir: $x' = -v$, $v' = x - x^2 v$. Yani $f = 0$ ve $g = -x^2 v$ olur. $g_{xxv} = -2$ ve @eq:bif-lyapunov-coefficient içindeki diğer bütün türevler sıfırdır. Dolayısıyla $a = -\frac18$ bulunur. Aşağıdaki @thm:bif-hopf gereğince $\mu$, $0$'ı geçerken kararlı bir periyodik yörünge doğar; baş mertebede yarıçapı şudur:
$$ \sqrt{\frac{\alpha'(0) \mu}{|a|}} = \sqrt{\tfrac12 \cdot 8 \mu} = 2\sqrt\mu $$
@fig:bif-hopf-super içindeki resim bunu sayısal olarak hesaplanan yörüngelerle karşılaştırır.
:::

::: figure fig:bif-hopf-super {fig=n10-bif-hopf-super panels=3 width=1.0}
van der Pol denklemi $x' = y$, $y' = -x + (\mu - x^2)y$. (a) $\mu = -0.1$ için $(1, 0)$'dan başlayan çözüm kararlı odağa doğru spiral çizer. (b) $\mu = 0.2$ için $(0.1, 0)$ ve $(1.6, 0)$'dan başlayan çözümler periyodik yörüngeye (vurgu rengi) yaklaşır. Yörünge pozitif $x$ eksenini $0.8946$'da keser. Bu, $2\sqrt{0.2} = 0.8944$ tahminine yakındır. (c) Genlik, yani periyodik yörüngedeki en büyük $x$, $\mu$'ye göre (noktalar) ve $2\sqrt\mu$ eğrisi.
:::

::: example ex:bif-brusselator (Brusselator)
Prigogine ve Lefever'in salınan bir kimyasal tepkime modeli [@prigogine1968] şu sistemdir:
$$ x' = A - (B + 1)x + x^2 y , \qquad y' = Bx - x^2 y , $$
burada $A, B > 0$ sabitlerdir. Tek denge noktası $(A, B/A)$'dır ve Jacobi matrisi şudur:
$$ J = \begin{pmatrix} B - 1 & A^2 \\ -B & -A^2 \end{pmatrix} , \qquad \operatorname{tr} J = B - 1 - A^2 , \quad \det J = A^2 . $$
$B$ parametre alındığında, $B_c = 1 + A^2$ yakınında özdeğerler karmaşıktır ve $\alpha(B) = \frac12 (B - B_c)$, $\omega(B_c) = A$ olur. $X = x - A$ ve $Y = -A\big( (x - A) + (y - B/A) \big)$ koordinatlarında sistem $B = B_c$ için @eq:bif-hopf-coordinates biçimini alır; burada $\omega = A$, $g = 0$ ve $f$ şudur:
$$ f = \Big( \frac1A - A \Big) X^2 - 2XY - X^3 - \frac1A X^2 Y . $$
O zaman $f_{xx} = 2/A - 2A$, $f_{xy} = -2$, $f_{yy} = 0$, $f_{xxx} = -6$, $f_{xyy} = 0$ olur ve şu bulunur:
$$ a = \frac{-6}{16} + \frac{-2(2/A - 2A)}{16A} = -\frac{A^2 + 2}{8A^2} . $$
Yani her $A$ için $a < 0$ olur: $B$ değeri $1 + A^2$'yi geçerken denge noktası kararlılığını kaybeder ve kararlı bir salınım ortaya çıkar (@exr:bif-brusselator).
:::

::: algorithm alg:bif-lyapunov-coefficient (Birinci Lyapunov katsayısı)
1. girdi: bir düzlemsel $V$ vektör alanı ve Jacobi matrisi $J$'nin izi $0$, determinantı $\omega^2 > 0$ olan bir $p$ denge noktası
2. $v + iw$, $J$'nin $i\omega$ için bir özvektörü olsun; sütunları $w$ ve $v$ olan matris $P$ ise $x = p + Pu$ ile verilen $u$ koordinatlarında doğrusal kısım $u' = (-\omega u_2, \omega u_1)$ olur
3. alanı $u$ koordinatlarında $(-\omega u_2 + f, \; \omega u_1 + g)$ biçiminde yazın
4. $f$ ve $g$ fonksiyonlarının $2$. ve $3$. mertebeden türevlerini $0$'da, $h$ adımlı merkezî farklarla hesaplayın
5. @eq:bif-lyapunov-coefficient formülünden $\omega$ ve $a$ değerlerini döndürün
:::

```go file=examples/N10/continuation/continuation.go region=lyapunov
f := func(x, y float64) float64 { r, _ := U(x, y); return r + omega*y }
g := func(x, y float64) float64 { _, r := U(x, y); return r - omega*x }
a = Taylor(f, g).Coefficient(omega)
```

Algoritmanın 2. adımı şu nedenle işe yarar: $J(v + iw) = i\omega(v + iw)$ eşitliği $Jv = -\omega w$ ve $Jw = \omega v$ verir, dolayısıyla $J P = P \left(\begin{smallmatrix} 0 & -\omega \\ \omega & 0 \end{smallmatrix}\right)$ olur. Özvektör yalnızca karmaşık bir çarpan farkıyla belirlidir ve program onu $|v|^2 + |w|^2 = 2$ olacak biçimde ölçekler. Programın koordinatlarında $A = 1$ için Brusselator'ın $a$ değeri $-\frac38$ yerine $-\frac14$ olur, işaret aynıdır. Programın testi ayrıca alanı $r_0 = 0.01$ ile $(r_0, 0)$ noktasından bir tur izler ve yer değiştirmenin, aşağıdaki @eq:bif-hopf-displacement formülünün öngördüğü gibi, $2\pi a r_0^3/\omega$ değerine yakın olduğunu kontrol eder.

## Teorem

::: theorem thm:bif-hopf (Hopf çatallanması)
$V(x, \mu)$, $\mathbb{R}^2$ üzerinde $V(0, \mu) = 0$ olan $C^\infty$ bir vektör alanları ailesi olsun. $D_x V(0, \mu)$ matrisinin özdeğerleri $\alpha(\mu) \pm i\omega(\mu)$ olsun ve $\alpha(0) = 0$, $\omega(0) > 0$, $\alpha'(0) \ne 0$ olsun. Ayrıca $\mu = 0$'daki birinci Lyapunov katsayısı $a$ sıfırdan farklı olsun. O zaman $0$'ın bir $U$ komşuluğu ve bir $\mu_0 > 0$ vardır öyle ki $0 < |\mu| < \mu_0$ için:

1. $\alpha'(0)\mu / a < 0$ ise $V_\mu$ alanının $U$ içinde tek bir periyodik yörüngesi vardır. @eq:bif-hopf-polar koordinatlarında yarıçapı $\sqrt{-\alpha'(0)\mu/a} \, (1 + o(1))$, periyodu $2\pi/\omega(0) + o(1)$ olur. $a < 0$ ise yakındaki çözümleri çeker, $a > 0$ ise iter;
2. $\alpha'(0)\mu / a > 0$ ise $V_\mu$ alanının $U$ içinde periyodik yörüngesi yoktur.
:::

::: proof
$\mu$'ye pürüzsüz biçimde bağlı doğrusal bir koordinat değişimi, $D_x V(0, \mu)$ matrisini $\left(\begin{smallmatrix} \alpha & -\omega \\ \omega & \alpha \end{smallmatrix}\right)$ biçimine getirir. @thm:bif-normal-form gereğince, $\mu$'ye pürüzsüz biçimde bağlı bir $x = y + h_2(y) + h_3(y) + h_4(y)$ değişimi daha, @eq:bif-hopf-polar kutupsal biçimini verir ve $a(0)$ birinci Lyapunov katsayısıdır. Kutupsal koordinatlar $0$'da tekildir, ama $x'$ ve $y'$ $0$'da sıfır olduğundan $r' = \cos\theta \, x' + \sin\theta \, y'$ ve $\theta' = (\cos\theta \, y' - \sin\theta \, x')/r$, $r \le 0$ için de $(r, \theta, \mu)$ değişkenlerinin pürüzsüz fonksiyonlarıdır. $r = 0$ yakınında $\theta' > \omega(0)/2 > 0$ olur, bu yüzden $\theta$'yı zaman olarak kullanabiliriz:
$$ \frac{dr}{d\theta} = R(r, \theta, \mu) = \frac{\alpha(\mu) r + a(\mu) r^3 + O(r^4)}{\omega(\mu) + O(r)} . $$
$r(\theta; r_0, \mu)$, $r(0) = r_0$ olan çözüm ve $P(r_0, \mu) = r(2\pi; r_0, \mu)$ olsun. Bu, pozitif $x$ ekseninin Poincaré dönüşümüdür (@thm:orb-poincare-map). Pürüzsüzdür ve $R(0, \theta, \mu) = 0$ olduğundan $P(0, \mu) = 0$ olur. Bu yüzden şu **yer değiştirme** (displacement) fonksiyonu da, $r_0 = 0$'da bile, pürüzsüzdür:
$$ D(r_0, \mu) = \frac{P(r_0, \mu) - r_0}{r_0} = \int_0^1 P_r(s r_0, \mu) \, ds - 1 $$
de, $r_0 = 0$'da da, düzgündür.

$0$ etrafında küçük bir dairedeki periyodik yörünge, $\theta$ arttığı için $0$ etrafında bir kez dolanır ve pozitif ekseni $P$'nin bir sabit noktasında keser. Tersine, $P$'nin bir $r_0 > 0$ sabit noktası bir periyodik yörünge verir. Eksenin birkaç turdan sonra geri dönen bir noktası zaten $P$'nin sabit noktasıdır, çünkü $P$, $r_0$'a göre artandır. Gerçekten de $r$ için skaler denklemin farklı çözümleri kesişemez. Böylece $0$ yakınındaki periyodik yörüngeler, $D$'nin $r_0 > 0$ olan sıfırlarına karşılık gelir.

$D$'nin üç değerine ihtiyaç vardır. $r = 0$ üzerinde $dr/d\theta = (\alpha/\omega) r$ doğrusal denklemi $P_r(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)}$ verir, yani şunlar geçerlidir:
$$ D(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)} - 1 , \qquad D_\mu(0, 0) = \frac{2\pi\alpha'(0)}{\omega(0)} \ne 0 . $$
$\mu = 0$ için $dr/d\theta = (a/\omega) r^3 + O(r^4)$ olur, dolayısıyla $r(\theta) = r_0 + O(r_0^3)$ olur ve şu bulunur:
$$ P(r_0, 0) = r_0 + \frac{2\pi a}{\omega} r_0^3 + O(r_0^4) , \qquad D(r_0, 0) = \frac{2\pi a}{\omega} r_0^2 + O(r_0^3) , $$ {#eq:bif-hopf-displacement}
burada $a = a(0)$ ve $\omega = \omega(0)$'dır. Özellikle $D(0, 0) = D_r(0, 0) = 0$ ve $D_{rr}(0, 0) = 4\pi a/\omega$ olur.

@thm:bder-implicit-function gereğince, $(0, 0)$ yakınında $D$'nin sıfırları $m(0) = 0$ olan pürüzsüz bir $\mu = m(r_0)$ eğrisi oluşturur. $D(r_0, m(r_0)) = 0$ denkleminin $r_0 = 0$'da iki kez türevini almak $m'(0) = -D_r/D_\mu = 0$ ve şu eşitliği verir:
$$ m''(0) = -\frac{D_{rr}(0, 0)}{D_\mu(0, 0)} = -\frac{2a}{\alpha'(0)} . $$
Böylece $k = -a/\alpha'(0) \ne 0$ olmak üzere $m(r_0) = k r_0^2 + O(r_0^3)$ olur ve $m'(r_0) = 2k r_0 + O(r_0^2)$, küçük $r_0 > 0$ için $k$'nin işaretini taşır. Dolayısıyla $m$, $(0, \delta)$ üzerinde kesin monotondur ve değerleri $k$'nin işaretindedir. $k$ ile aynı işaretli küçük $\mu$ için, yani $\alpha'(0)\mu/a < 0$ için, $m(r^*) = \mu$ olan tek bir $r^* \in (0, \delta)$ vardır ve $r^{*2} = (\mu/k)(1 + o(1))$ olur; bu, belirtilen yarıçaptır. Diğer işaretli $\mu$ için böyle bir nokta yoktur. Bu, 1. ve 2. maddelerin varlıkla ilgili kısımlarını ispatlar.

Kararlılık için $P_r = 1 + D + r_0 D_r$ ve $D(r^*, \mu) = 0$ olur. $D(r_0, m(r_0)) = 0$ denkleminin bir kez türevini almak $D_r = -D_\mu \, m'$ verir ve $D_\mu(r^*, \mu) = D_\mu(0, 0) + o(1)$ olur. Böylece şu bulunur:
$$ P_r(r^*, \mu) = 1 - r^* D_\mu \, m'(r^*) = 1 + \frac{4\pi a}{\omega} r^{*2} (1 + o(1)) . $$
$a < 0$ ise bu değer $(0, 1)$ aralığındadır ve $r^*$, $P$'nin çeken bir sabit noktasıdır (@thm:orb-attracting): periyodik yörüngenin yakınından başlayan çözümler ona yaklaşır. $a > 0$ ise değer $1$'i aşar ve çözümler uzaklaşır. Periyot yörünge boyunca $\int_0^{2\pi} d\theta/\theta'$ değeridir ve $\theta' = \omega(\mu) + O(r^*)$ olur.
:::

Özgün koordinatlarda periyodik yörünge, $r^*$ yarıçaplı çemberin, $2$. mertebeye kadar özdeşlik olan bir değişken değişimi altındaki görüntüsüdür. Yani bir elipse $O(r^{*2})$ kadar yakın kapalı bir eğridir.

## Süperkritik ve subkritik

$a$'nın iki işareti farklı resimler verir. $\alpha'(0) > 0$ alın. Böylece denge noktası $\mu < 0$ için çeken, $\mu > 0$ için itendir.

- $a < 0$ ise çatallanma **süperkritik** (supercritical) bir çatallanmadır. Kararlı periyodik yörünge $\mu > 0$ için, yani denge noktasının kararlılığını kaybettiği tarafta vardır ve yarıçapı $\sqrt\mu$ gibi büyür. $\mu = 0$'ı geçen bir sistem durgunluktan küçük bir salınıma geçer ve $\mu$ yeniden azaldığında geri döner.
- $a > 0$ ise çatallanma **subkritik** (subcritical) bir çatallanmadır. İten bir periyodik yörünge $\mu < 0$ için vardır ve kararlı denge noktasını çevreler. $\mu \to 0$ iken denge noktasına doğru küçülür.

::: proposition prop:bif-subcritical (Subkritik Hopf çatallanması)
@thm:bif-hopf koşullarında $\alpha'(0) > 0$ ve $a > 0$ olsun ve @eq:bif-hopf-polar koordinatlarında çalışın. Öyle bir $\delta > 0$ vardır ki küçük $\mu > 0$ için $0 < r \le \delta$ dairesinde başlayan her çözüm daireyi terk eder. Küçük $\mu < 0$ için, @thm:bif-hopf içindeki periyodik yörüngenin içinde başlayan çözümler $0$'a yakınsar, yörünge ile $r = \delta$ çemberi arasında başlayanlar ise daireyi terk eder.
:::

::: proof
$\delta$'yı, @eq:bif-hopf-polar içinde $0 < r \le \delta$ ve bütün küçük $\mu$ için $a(\mu) r^3 + O(r^4) \ge \frac{a}{2} r^3$ olacak biçimde seçin; burada $a = a(0) > 0$'dır. $\mu > 0$ için $\alpha(\mu) > 0$ olur, dolayısıyla $0 < r \le \delta$ için $r' \ge \alpha r + \frac{a}{2} r^3 \ge \frac a2 r^3 > 0$ olur. O zaman $r$ artar ve sonsuza kadar en çok $\delta$ kalsaydı, $r' \ge \frac a2 r(0)^3$ onu her sınırın ötesine büyütürdü. $\mu < 0$ için ispattaki $P$ dönüşümünün $(0, \delta)$ içinde tek bir $r^*$ sabit noktası vardır ve $r_0 \to 0$ iken $D(r_0, \mu) \to e^{2\pi\alpha/\omega} - 1 < 0$ olduğundan $r_0 < r^*$ için $P(r_0) < r_0$ olur. Böylece eksenin yörüngenin içindeki noktaları, $r^*$'nin altında bir sabit noktaya doğru monoton olarak gider ve bu nokta yalnızca $0$ olabilir. Dışarıda $P(r_0) > r_0$ olur ve aynı argüman yörüngenin dairede kalamayacağını gösterir.
:::

Yani subkritik bir çatallanmada, $\mu < 0$ için kararlı olan denge noktasının çekim havzasının büyüklüğü $\mu \to 0$ iken $0$'a küçülür. $\mu$, $0$'ı geçtiğinde çözümler uzakta onları çeken şey neyse ona sıçrar. Şu modelde $a = 1$'dir:
$$ r' = \mu r + r^3 - r^5 , \qquad \theta' = 1 $$ {#eq:bif-subcritical-model}
Bu modelde $-r^5$ terimi uzak bir çekici sağlar. Periyodik yörüngeleri, $\mu + r^2 - r^4 = 0$ olan çemberlerdir, yani $r^2 = \frac12 \big( 1 \pm \sqrt{1 + 4\mu} \big)$. $-\frac14 < \mu < 0$ için iki tane vardır: @thm:bif-hopf içindeki küçük iten yörünge ve büyük bir çeken yörünge. Bunlar $\mu = -\frac14$, $r = 1/\sqrt2$ noktasında, periyodik yörüngelerin bir katlanmasında buluşur ve $\mu < -\frac14$ için ikisi de yoktur. $\mu < 0$ iken durgunlukta başlayıp $\mu$ değerini $0$'ın ötesine artırırsanız sistem yarıçapı yaklaşık $1$ olan büyük yörüngeye sıçrar. $\mu$ yeniden azaltıldığında sistem, $\mu = -\frac14$ olana kadar büyük yörüngede kalır ve ancak o zaman durgunluğa düşer. Buna **histerezis** (hysteresis) denir: $(-\frac14, 0)$ üzerinde durum geçmişe bağlıdır (@fig:bif-hopf-sub).

::: figure fig:bif-hopf-sub {fig=n10-bif-hopf-sub panels=2 width=1.0}
@eq:bif-subcritical-model modeli. (a) $\mu = -0.15$ için kararlı denge noktası, yarıçapı $0.4287$ olan iten periyodik yörünge (kesik çizgili) ve yarıçapı $0.9035$ olan çeken yörünge (vurgu rengi). İki çözüm kesikli çemberin yakınından başlar ve onu iki yanda terk eder. (b) Periyodik yörüngelerin yarıçapları $\mu$'ye göre: çeken dal (vurgu rengi), $\mu = 0$'da $r = 0$'dan ayrılan iten dal (kesik çizgili), $\mu = -\frac14$'teki katlanma ve histerezis döngüsü (oklar).
:::

::: check chk:bif-hopf
1. $x' = -y - x^3$, $y' = x - y^3$ sisteminin birinci Lyapunov katsayısını hesaplayın.
2. @eq:lzn-hopf-example için $\alpha(\mu) = \mu$ ve $a = -1$'dir. @thm:bif-hopf yarıçap için ne verir ve bu, kesin yarıçapla nasıl karşılaştırılır?
3. $\mu = -0.1$ olan @eq:bif-subcritical-model içinde iki periyodik yörüngenin yarıçapları nedir ve $r = 0.5$'ten başlayan bir çözüm hangisine yaklaşır?
:::
