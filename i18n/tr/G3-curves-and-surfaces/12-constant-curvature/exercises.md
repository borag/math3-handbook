---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/12-constant-curvature/exercises.md
source_hash: "fce532a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ccs-pseudosphere-curvature {level=1}
$\pi/2 < v < \pi$ için $\mathbf{x}(v, \lambda) = \big( \sin v\cos\lambda, \ \sin v\sin\lambda, \ \cos v + \log\tan\frac{v}{2} \big)$ olsun. Bu, @def:ccs-pseudosphere ile tanımlanan psödoküredir ve parametre olarak traktrisin parametresi kullanılmıştır.

1. $E = \cot^2 v$, $F = 0$ ve $G = \sin^2 v$ olduğunu gösterin.
2. $\mathbf{N} = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ -\sin v)$ vektörünün bir birim normal olduğunu ve $e = \cot v$, $f = 0$, $g = -\sin v\cos v$ olduğunu gösterin.
3. @prop:ccs-pseudosphere önermesindeki yay uzunluğunu kullanmadan $K$ değerini bulun.
:::

::: exercise exr:ccs-tractrix-length {level=1}
1. @eq:ccs-tractrix traktrisinin sivri uçtan $\boldsymbol{\beta}(v)$ noktasına kadar olan yayının uzunluğunun $\lvert \log\sin v \rvert$ olduğunu gösterin.
2. Sivri uçtan, üst yarıda $x = \frac12$ olan noktaya kadar olan yayın uzunluğunu ve $z$ yüksekliğini bulun.
3. Üst yarıda $s$ sivri uçtan itibaren uzunluk, $z$ da yükseklik olsun. $v \to \pi$ iken $s - z \to 1 - \log 2$ olduğunu gösterin.
:::

::: exercise exr:ccs-pseudosphere-area {level=1}
1. Psödokürenin alanının $2\pi$ olduğunu gösterin.
2. Psödoküre ve eksen bir dönel cisim sınırlar. Bu cismin hacminin $\pi/3$ olduğunu gösterin.
3. Her iki sayıyı yarıçapı $1$ olan bir yarım kürenin sayılarıyla karşılaştırın.
:::

::: exercise exr:ccs-half-circles {level=2}
Bu alıştırma, @thm:ccs-hyperbolic-geodesics teoreminin ispatını kullanmadan $\mathbb{H}$'nin jeodeziklerini izometrilerinden bulur.

1. $u = 0$, $v = e^t$ çiftinin @eq:ccs-hyperbolic-geodesics denklemini sağladığını gösterin.
2. $z \mapsto z/\lvert z \rvert^2$ evirmesinin $u = 1$ yarı doğrusunu $\lvert z - \frac12 \rvert = \frac12$, $v > 0$ yarım çemberi üzerine gönderdiğini gösterin.
3. Bir izometri jeodezikleri jeodeziklere gönderir. Bunu ve @thm:ccs-hyperbolic-curvature teoremindeki izometrileri kullanarak $(u - a)^2 + v^2 = r^2$, $v > 0$ biçimindeki her yarım çemberin bir jeodezik taşıdığını gösterin.
:::

::: exercise exr:ccs-distance {level=2}
1. $\boldsymbol{\alpha}$, $\mathbb{H}$ içinde $(0, 1)$ noktasından $(0, 2)$ noktasına giden parçalı pürüzsüz bir eğri olsun. Uzunluğunun en az $\log 2$ olduğunu ve düşey doğru parçası için eşitliğin sağlandığını gösterin. Yani iki noktanın uzaklığı $\log 2$'dir.
2. $(0, 1)$ noktasından $(2, 1)$ noktasına giden jeodezik yayın uzunluğunu bulun ve onu noktalar arasındaki yatay doğru parçasının uzunluğuyla karşılaştırın.
:::

::: exercise exr:ccs-spindle-axis {level=2}
$S$, $z$ ekseninin bir $\mathbf{p}$ noktasını içeren regüler bir yüzey olsun. $\mathbf{p}$ civarında, $S$ yüzeyinden $\mathbf{p}$ çıkarılınca $z$ eksenine göre $K = 1$ olan bir dönel yüzey elde edildiğini varsayın.

1. $S$ yüzeyinin $\mathbf{p}$ noktasındaki teğet düzlemin yatay olduğunu gösterin. $S$ yüzeyini kendisine gönderen eksen etrafındaki dönmeleri kullanın.
2. @thm:ccs-revolution teoremindeki $\varphi = C\cos s$ profilinin $\mathbf{p}$ noktasında $\lvert \varphi' \rvert \to 1$ sağladığını gösterin ve $C = 1$ olduğu sonucuna varın.
3. Demek ki eksenle regüler noktalarda kesişen ve $K = 1$ olan tek dönel yüzeyler, yarıçapı $1$ olan kürelerin parçalarıdır. Bir iğin köşesi neden regüler bir nokta değildir? @prop:rsf-cone ile karşılaştırın.
:::

::: exercise exr:ccs-angle-sum {level=2}
$T$, köşeleri $A = (0, 1)$, $B = (0, 2)$ ve $C = (1, 1)$ olan, $\mathbb{H}$ içindeki jeodezik üçgen olsun.

1. Köşelerin her çiftinden geçen jeodeziği bulun.
2. $A$ ve $B$ köşelerindeki açıların $\arctan 2$, $C$ köşesindeki açının $\arccos\frac45$ olduğunu gösterin.
3. @prop:ccs-hyperbolic-area gereğince $T$ üçgeninin alanını bulun ve bunun $\arctan\frac{7}{24}$ olduğunu gösterin.
:::

::: exercise exr:ccs-minding-explicit {level=3}
Bu alıştırma, @thm:ccs-revolution teoremindeki $K = -1$ olan yüzeyleri, @thm:ccs-minding teoreminin gerektirdiği gibi $\mathbb{H}$ parçaları olarak yazar.

1. Hiperboloit türünün metriği $ds^2 + C^2\cosh^2 s\,d\theta^2$ biçimindedir. $t = C\theta$ ve $z = e^t(\tanh s + i\operatorname{sech} s)$ olsun. $\lvert dz \rvert^2/v^2 = ds^2 + \cosh^2 s\,dt^2$ olduğunu gösterin. Yani $(s, \theta) \mapsto z$ dönüşümü, $\mathbb{H}$ içine bir yerel izometridir.
2. Meridyenlerin ve paralellerin görüntülerini betimleyin. Dönüşümün $0 \le \theta < 2\pi$ üzerinde birebir olduğunu ve $z \mapsto e^{2\pi C}z$ homotetisinin $\theta = 0$ ve $\theta = 2\pi$ görüntülerini özdeşleştirdiğini gösterin.
3. Koni türünün metriği $ds^2 + C^2\sinh^2 s\,d\theta^2$ biçimindedir. $(0, 1)$ noktası etrafında jeodezik kutupsal koordinatlarla $\mathbb{H}$ içine bir yerel izometri bulun. Hangi $C$ için bu dönüşüm $0 \le \theta < 2\pi$ üzerinde birebir olur?
:::

::: exercise exr:ccs-codazzi-lines {level=3}
1. @eq:ccs-codazzi-lines denklemini, @thm:egr-codazzi teoremindeki Codazzi-Mainardi denklemlerinden $F = f = 0$ alarak türetin, sonra @eq:ccs-ev-gu denklemini türetin.
2. @eq:ccs-ev-gu denklemini, @fig:ccs-hilbert-lemma içindeki resimdeki simit üzerinde, $\mathbf{x}_{\bar u}$ vektörünün $k_1 = 1$ doğrultusunda olduğu $(\bar u, \bar v) = (v, u)$ eğrilik çizgileri haritasıyla kontrol edin.
3. Birim küre üzerinde her noktada $k_1$ maksimum, $k_2$ minimum değerini alır ve $K = 1$'dir. @thm:ccs-hilbert-lemma teoreminin hangi hipotezi sağlanmaz?
:::

::: exercise exr:ccs-net-angles {level=3}
$\mathbf{x}$, @thm:ccs-chebyshev teoremindeki gibi bir harita olsun ve $R = [u_1, u_2] \times [v_1, v_2]$ onun tanım kümesinde bulunsun. $\theta_{ij} = \theta(u_i, v_j)$ yazın ve $A$, $\mathbf{x}(R)$ kümesinin alanı olsun.

1. $\mathbf{x}(R)$ dörtgeninin $\mathbf{x}(u_1, v_1)$, $\mathbf{x}(u_2, v_1)$, $\mathbf{x}(u_2, v_2)$ ve $\mathbf{x}(u_1, v_2)$ köşelerindeki iç açılarının $\theta_{11}$, $\pi - \theta_{21}$, $\theta_{22}$ ve $\pi - \theta_{12}$ olduğunu gösterin.
2. @prop:ccs-net-area ile dört açının toplamının $2\pi + A$ olduğunu gösterin. Bunu düzlemdeki bir dörtgenin açılar toplamıyla karşılaştırın.
3. Yerel Gauss-Bonnet teoremi olan @thm:lgb-gauss-bonnet ile $\mathbf{x}(R)$ sınırı boyunca jeodezik eğriliğin integralini bulun.
:::

::: exercise exr:ccs-sine-gordon-gauss {level=3}
Bu alıştırma, @thm:ccs-sine-gordon teoremini Brioschi formülü olmadan çatı denklemlerinden ispatlar. $\mathbf{x}$, @eq:ccs-chebyshev-metric katsayılarına sahip, $e = g = 0$ ve $f = \sin\theta$ olan bir harita olsun.

1. $\mathbf{x}_{uu} \cdot \mathbf{x}_u = 0$ ve $\mathbf{x}_{uu} \cdot \mathbf{x}_v = -\theta_u\sin\theta$ olduğunu gösterin ve @eq:ccs-frame eşitliğindeki $\mathbf{x}_{uu}$ formülünü türetin. $\mathbf{N}_u$ formülünü de aynı biçimde türetin.
2. $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ çatısında $(\mathbf{x}_{uu})_v$ ve $(\mathbf{x}_{uv})_u$ ifadelerini hesaplayın. $\mathbf{x}_v$ yönündeki bileşenlerini karşılaştırın ve $\theta_{uv} = \sin\theta$ olduğunu gösterin.
:::

::: exercise exr:ccs-pseudosphere-net {level=3}
$\mathbf{x}(s, \lambda)$, psödokürenin @eq:ccs-chart haritası olsun; $\varphi = e^{-s}$ ve $V = e^s$ alın.

1. Paraleller $k_p = \psi'/\varphi$ normal eğriliğine, meridyenler $k_m = -1/k_p$ normal eğriliğine sahiptir. Asimptotik eğrilerin $d\lambda/ds = \pm 1/\sqrt{1 - e^{-2s}}$ sağladığını ve bunların $\lambda = c \pm \operatorname{arcosh} V$ eğrileri olduğunu gösterin.
2. Bir asimptotik eğrinin kenardan $V$ paraleline kadar olan yayının uzunluğunun $\operatorname{arcosh} V$ olduğunu ve meridyeni $\sin\alpha = 1/V$ olan $\alpha$ açısıyla kestiğini gösterin.
3. $u = -\frac12(\operatorname{arcosh} V + \lambda)$ ve $v = -\frac12(\operatorname{arcosh} V - \lambda)$ olsun. $u$ ve $v$ değerlerinin iki ailedeki yay uzunlukları olduğunu, $u + v = -\operatorname{arcosh} V < 0$ olduğunu ve ağın $\theta = 2\alpha$ açısının @ex:ccs-kink örneğindeki $4\arctan e^{u + v}$ kink'i olduğunu gösterin.
4. @thm:egr-bonnet-unique ile kink'in yüzeyinin, bir rijit hareket farkıyla, psödoküre olduğunu gösterin.
:::

::: exercise exr:ccs-compute-net {level=3 compute=true}
$u = 0$ ve $v = 0$ doğrularının ikisinde de $\theta = \pi/2$ olsun.

1. $\theta = g(uv)$ biçimindeki bir çözümün, $z g''(z) + g'(z) = \sin g(z)$ olduğunda @eq:ccs-sine-gordon denklemini sağladığını ve $g(0) = \pi/2$ koşulunun $g'(0) = 1$ olmasını gerektirdiğini gösterin.
2. `Goursat` programını $a_i = b_j = \pi/2$, $h = 0.01$ ve $n = 150$ ile çalıştırın. $\theta(1, 1)$ değerini ve $u = v$ köşegeninde $\theta$ değerinin $\pi$ olduğu noktayı bulun.
3. `Surface` programını $[0, 1.2]^2$ karesi üzerinde çalıştırın. Eksenler üzerindeki iki kenarın görüntülerinin dik açıyla kesişen doğrular olduğunu gösterin ve bunu @eq:ccs-frame ile açıklayın. `Curvature` ile $K$ değerinin $-1$'e yakın olduğunu kontrol edin.
:::

::: exercise exr:ccs-lean {level=2 lean=true}
@prop:ccs-net-area önermesinin ispatı, $(0, \pi)$ aralığındaki dört açı için bir eşitsizlikle biter ve @ex:ccs-kink, yarım açılarla $\sin\theta$ formülünü kullanır. Her iki olgunun ispatını tamamlayın. `Real.sin_two_mul` lemması $\sin(2x) = 2\sin x\cos x$ olduğunu söyler.

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  sorry
```

Üst sınır hangi hipotezleri kullanır, alt sınır hangilerini?
:::

::: lean exr:ccs-lean
:::

::: exercise exr:ccs-minding-source {level=4 source=minding1839}
Minding'in 1839 tarihli makalesini [@minding1839] ve sabit eğrilikli yüzeyler üzerine notlarını okuyun. Sorusu, iki yüzeyin ne zaman birbirine açılabileceğidir, yani aralarında ne zaman bir izometri olduğudur. Aynı sabit eğriliğe sahip iki yüzeyin birbirine sonsuz çok biçimde açılabileceğini söyler. Bu iddiayı @thm:ccs-minding ile açıklayın: $\bar p$ ve $L$ seçimi kaç serbest parametre verir? Minding ayrıca sabit negatif eğrilikli dönel yüzeyler de verir. Bunları @thm:ccs-revolution teoremindeki üç türle eşleştirin.
:::

::: exercise exr:ccs-beltrami-source {level=4 source=beltrami1868}
Beltrami'nin 1868 tarihli denemesini [@beltrami1868] okuyun. Her jeodeziğin bir kiriş olduğu $u^2 + v^2 < a^2$ diskinde koordinatlar kullanır ve bir jeodezikten $\delta$ uzaklıktaki bir nokta için Lobaçevski'nin paralellik açısı $\Delta$ değerini $\tan\frac{\Delta}{2} = e^{-\delta/R}$ olarak bulur.

1. $R = 1$ alın. $\mathbb{H}$ içinde $\gamma$, $u^2 + v^2 = 1$ yarım çemberi olsun ve $P = (0, e^\delta)$, $\delta > 0$ olsun. $P$ noktasının $\gamma$ jeodeziğine düşey doğru boyunca uzaklığının $\delta$ olduğunu gösterin.
2. $P$ noktasından geçen ve $\gamma$ jeodeziğinin $(1, 0)$ ucuna giden jeodeziği bulun ve bunun düşey doğruyla $\tan\Delta\sinh\delta = 1$ olan $\Delta$ açısını yaptığını gösterin. Bunun Beltrami'nin formülü olduğunu gösterin.
3. Beltrami, traktrisin dönel yüzeyinin diskinin yalnızca bir parçasına karşılık geldiğini ve yüzeyin her noktasının bu parçanın sonsuz sayıda noktasına karşılık geldiğini söyler. Her iki iddiayı @ex:ccs-pseudosphere-map ile açıklayın.
:::

::: exercise exr:ccs-liebmann-source {level=4 source=liebmann1899}
Liebmann kendi teoremine kürenin yeni bir özelliği dedi [@liebmann1899]. Minding, bir kürenin bükülüp bükülemeyeceğini, yani herhangi ikisi birbirine izometrik olan bir yüzeyler ailesi boyunca deforme edilip edilemeyeceğini sormuştu.

1. @thm:ccs-liebmann ile yarıçapı $1$ olan bir kürenin bükülemeyeceğini gösterin. İspat Bölüm 7'nin hangi teoremini kullanır?
2. Bir küre parçasının, @ex:ccs-spindle örneğindeki iğler ve şişkinliklerle bükülebileceğini gösterin.
3. @thm:gcv-compact-elliptic ile hiçbir kompakt yüzeyin $K \le 0$ sabit eğriliğine sahip olamayacağını gösterin. Yani küreler, sabit eğrilikli tek kompakt yüzeylerdir.
:::

::: exercise exr:ccs-hilbert-source {level=4 source=hilbert1901}
Hilbert'in 1901 tarihli makalesini [@hilbert1901] okuyun. Uzayda sabit negatif eğrilikli ve tekil noktası olmayan analitik bir yüzey bulunmadığını ispatlar ve Liebmann teoremi için yeni bir ispat verir.

1. @thm:ccs-hilbert teoreminin ispatının hangi adımları birinci temel formdan fazlasını kullanır? Teoremin $\mathbb{H}$ gibi soyut yüzeyler için geçersiz olmasının nedeni hangisidir?
2. @thm:ccs-hilbert teoreminin ispatı kuvvet serisi kullanmaz. Analitiklik yerine yüzey üzerinde hangi hipoteze ihtiyaç duyar?
3. Psödokürenin bir kenarı vardır. Bir meridyenin kenara sonlu bir uzunlukta ulaştığını gösterin ve @thm:ccs-hopf-rinow ile psödokürenin tam olmadığı sonucuna varın. @exr:ccs-pseudosphere-net alıştırmasındaki asli eğrilikleri kullanarak, $K = -1$ olan hiçbir regüler yüzeyin psödokürenin kendisini ve kenarındaki bir noktayı içeremeyeceğini gösterin.
:::

::: exercise exr:ccs-flat-torus-source {level=4 source=borrelli2012}
Borrelli, Jabrane, Lazarus ve Thibert'in makalesini [@borrelli2012] okuyun. Düz kare simit, $ds^2 = du^2 + dv^2$ olan $\mathbb{R}^2/\mathbb{Z}^2$ soyut yüzeyidir.

1. $\mathbb{R}^3$ içindeki hiçbir kompakt regüler yüzeyin düz simide izometrik olmadığını gösterin. Makaledeki gömme bununla neden çelişmez?
2. Yapı bir kısa dönüşümle başlar ve her oluk metriğe $c\,\ell^2$ terimini ekler. Burada $\ell$, $du$ ve $dv$ cinsinden doğrusal bir formdur ve $c > 0$'dır. Tek bir oluk $\varepsilon(du^2 + dv^2)$ biçimindeki bir kusuru neden düzeltemez ve yazarlar neden birkaç doğrultuda oluklandırır?
3. Makalenin özeti gömmeyi aynı anda hem $C^1$ hem de fraktal bir yapı olarak adlandırır. Bu iki sözcük limit yüzeyin hangi özelliklerini anlatır?
:::
