---
title: "Çözümler"
source: content/N11-elliptic-equations/11-quasilinear-equations/solutions.md
source_hash: "2ede0944"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:eql-opening
1. Bütün uzunlukları $2$ cm'ye böleriz. O zaman yarıçaplar $1$ ve $3$'tür ve en büyük yükseklik $2 \operatorname{arcosh} 3 = 3.525$ cm'dir.
2. $c < 0$ olan bir zar aşağıya sarkar: $c > 0$ olan bir $u$ zarı için $-u$'dur. Biz $h > 0$ istedik.
3. $|u'(1)| = \frac{c}{\sqrt{1 - c^2}} = 1$, $c = \frac{1}{\sqrt2}$ verir.
4. $u = xy$ için sol taraf $-2xy$'dir, dolayısıyla çözüm değildir. $u = \arctan \frac yx$ ve $r^2 = x^2 + y^2$ için $u_x = - \frac{y}{r^2}$, $u_y = \frac{x}{r^2}$, $u_{xx} = -u_{yy} = \frac{2xy}{r^4}$ ve $u_{xy} = \frac{y^2 - x^2}{r^4}$'tür. Sol taraf $\frac{2xy}{r^8} \big( x^2 - y^2 + y^2 - x^2 \big) = 0$'dır. Bu bir çözümdür. Grafiği döner bir merdivendir, bir *helikoidin* bir parçasıdır.
:::

::: answer chk:eql-comparison
1. Denklemi $|\nabla u|^2 \Delta u - \sum \partial_i u \, \partial_j u \, \partial_{ij} u = - \Delta u$ olarak yazarız. O zaman $tu$ için, $W^2$ ile çarpılmış zar denkleminin sol tarafı $t \, (1 - t^2) \, \Delta u$'dur. Demek ki $t = 0$ ve $t = \pm 1$'e her zaman, öteki $t$'lere ise yalnızca $u$ harmonik de ise izin vardır. $\arctan \frac yx$ fonksiyonu ve afin fonksiyonlar böyle durumlardır.
2. $L = - \Delta$, çünkü $a_{ij}$'lerin türevleri $0$'dır.
3. $b_k$ sayıları $v$'nin ikinci türevlerini içerir ve bunlar $\partial U$'nun yakınında sınırsız olabilir. Gradyanlar orada sınırsızsa $L$, $U$'da düzgün eliptik de değildir.
4. Hayır, @thm:eql-comparison teoreminin 2. maddesi gereğince.
:::

::: answer chk:eql-leray-schauder
1. Sınır. $x = t(x + 1)$ denkleminin, $t \to 1$ için sınırsız olan $\frac{t}{1 - t}$ çözümü vardır. Dönüşüm süreklidir ve doğru üzerinde sınırlı kümeler göreli kompakttır.
2. $x = tT(x)$ ise $\lVert x \rVert \le \sup \lVert T \rVert$'dir. Sınır budur.
3. İkinci durumda ispat, $\lVert x \rVert = R$ olan bir çözüm bulur. $R = M$ için bu bir çelişki değildir.
4. Doğrusal problem için olan teoremlerde, @thm:esc-solvability ve @thm:esc-higher teoremlerinde, ve gömme teoreminde.
:::

::: answer chk:eql-boundary-gradient
1. $l^+ = l^- = g$ ile $K = |\nabla g|$.
2. Hayır. Düz bir kenarın orta noktasında, kümeyi içeren ve sınırında bu nokta bulunan bir yuvar kenara teğet olmak zorunda kalırdı. Ama o zaman kenarın geri kalanını içermez. Yarım disk için bu, çapta olur.
3. Birinci kısım, herhangi bir $x_0$ noktasında tanımın kendisidir. $\nu$, $R$ yarıçaplı yuvarın $x_0$'daki dış normali olsun. $R' > R$ için merkezi $x_0 - R' \nu$ ve yarıçapı $R'$ olan yuvar onu içerir ve sınırında $x_0$ bulunur.
4. Hayır. $x_0 = (0, 1)$'de fonksiyonun bir köşesi vardır ve $x_0$'daki değeri aynı olan hiçbir afin fonksiyon çember üzerinde onun üstünde kalmaz (@exr:eql-slope-circle).
:::

::: answer chk:eql-interior-gradient
1. $x \in V$'dir, çünkü $x + \tau = y \in U$'dur.
2. $u_\tau$ ötelemesi, katsayıları $a_{ij}(z + \tau, \nabla u_\tau)$ olan bir denklemi çözer, dolayısıyla $u$ ile karşılaştırılamaz.
3. $\nabla g = x + e_1$ ve $D^2 g = I$'dır, dolayısıyla $K = 2 + 1 = 3$'tür. Küre üzerinde $g = \frac12 + x_1$'dir. Bu afin fonksiyon çözümdür ve eğimi $1$'dir. $K$ için $g$ fonksiyonunun $U$ içindeki değerleri önemlidir ve onları seçebiliriz.
4. Evet. Bir çözümün ötelemeleri çözümdür. $m \ge 0$ için $u + m$ fonksiyonu $Q(u + m) + (u + m) = m \ge 0$'ı sağlar ve @eq:eql-linearized içindeki doğrusal operatör ek $w$ terimini alır; onun için de maksimum ilkesi geçerlidir. Demek ki $\partial V$ üzerinde $u_\tau \le u + K |\tau|$ olması yine $V$'de aynısını gerektirir.
:::

::: answer chk:eql-gradient-holder
1. Onlar $D^2 G(\nabla u)$ katsayılarının Hölder normunu gerektirir. Bu, $\nabla u$'nun Hölder normu için bir sınırdır ve aradığımız odur.
2. $a_0$ ve $a_1$ sayıları için, @thm:edg-holder teoremindeki $v$'nin sınırı için, $P$, $F_k$ ve $z$'nin sınırları için ve uzaklığı büyük olan noktalar için.
3. $\partial_n w$ düz parça üzerinde $0$ değildir. Tek fonksiyon olacak biçimde yansıtılmış fonksiyonun orada bir sıçraması olurdu.
4. $v = \partial_k u$ olsun. Her $B_R$ yuvarında @eq:eql-derivative denklemini çözer ve $|v| \le K$'dir. @eq:edg-holder gereğince, $R$'ye bağlı olmayan $C$ ve $\gamma$ ile $|v(x) - v(y)| \le CK \big( \frac{|x - y|}{R} \big)^\gamma$'dır. $R \to \infty$ için $v(x) = v(y)$ elde ederiz. Demek ki $\nabla u$ sabittir.
:::

::: answer chk:eql-existence
1. Adım 2, yani iç çemberde eğim için sınır.
2. Genel olarak hayır. Yalnızca $x_1$'e bağlı bir çözüm afindir, dolayısıyla bu ancak $g$ çember üzerinde afinse olur.
3. Vektör alanının uzunluğu $1$'dir ve @eq:eql-minimal-surface gereğince diverjansı $0$'dır. $u$'nun grafiği üzerinde birim normal vektördür, dolayısıyla grafikten geçen akısı $\mathcal{A}(u)$'dur. Diverjans teoremi gereğince $U \times \mathbb{R}$'de sınır eğrisi aynı olan başka bir yüzeyden geçen akı aynı sayıdır ve en çok o yüzeyin alanıdır. Yüzey $U \times \mathbb{R}$'den çıkıyorsa onu dışbükey $\bar U \times \mathbb{R}$ kümesinin en yakın noktalarına izdüşürün. Bu, hiçbir alanı büyütmez.
4. Hayır. $x = \frac\pi2$ kenarının yakınında $\tan^2 x \approx (\frac\pi2 - x)^{-2}$'dir ve bu fonksiyonun integrali sonsuzdur.
:::

::: answer chk:eql-nonconvex
1. Hayır. $1.8$ yüksekliği ortaya çıkar ve bu, $\operatorname{arcosh} 3 = 1.763$'ten büyüktür.
2. $x_1$ noktasında $u$'nun türevine ihtiyacımız vardır. Demek ki $x_1$, $U$'nun içinde olmalıdır ve $|x| = 1$ için $u$'nun türevi olmayabilir.
3. $u = \frac{1}{|x|} - \frac1R$.
4. Bu noktalarda asli eğrilikler $\frac1{\varrho_2}$ ve eksenin çevresindeki çember için $- \frac{1}{\varrho_1 - \varrho_2}$'dir. Toplam, tam olarak $\varrho_1 - \varrho_2 \ge \varrho_2$ için $\ge 0$'dır. Öteki noktalarda ikinci eğrilik daha büyüktür.
:::

::: answer chk:eql-computing
1. Afin fonksiyon $V_g$'dedir ve ayrık harmoniktir. Demek ki $u_0$ çözümdür, ilk değişim $0$'dır ve iki algoritma da durur.
2. Çarpan en çok $\frac{100}{101}$'dir ve $k = 231.4$ için $\big( \frac{100}{101} \big)^k = \frac1{10}$'dur. Demek ki en çok $232$ adım.
3. @eq:eql-area-falls gereğince, her ağ üzerinde ve bütün sınır değerleri için, hiçbir zaman artamaz. Matristeki ya da sağ taraftaki bir hata genellikle bunu bozar. Yanlış sınır değerleri bozmaz, dolayısıyla onlar başka bir test gerektirir.
4. $h \le \operatorname{arcosh} 2 = 1.317$ için. Zar vardır ve kritik yükseklikte de $\bar U$ üzerinde süreklidir.
:::

## Alıştırmaların çözümleri

::: solution exr:eql-constants
$r = |p|$ olsun. $D^2 G(p)$ matrisinin özdeğerleri $(1 + r^2)^{-3/2}$ ve $(1 + r^2)^{-1/2}$'dir (@ex:edg-area). $r \le M$ için en iyi sabitler $a_0 = (1 + M^2)^{-3/2}$ ve $a_1 = 1$'dir. @eq:eql-minimal-surface-open içindeki matrisin özdeğerleri $\frac{1}{1 + r^2}$ ve $1$'dir, dolayısıyla $a_0 = \frac{1}{1 + M^2}$ ve $a_1 = 1$'dir. Oranlar $M = 1$ için $2.83$ ve $2$, $M = 3$ için $31.6$ ve $10$'dur.

İkinci matris $W \, D^2 G(\nabla u)$'dur. $W$ çarpanı farklı noktalarda farklıdır. Diverjans dışı bir denklemde böyle bir çarpanla çarpabiliriz, ama $\operatorname{div}(A \nabla v) = 0$'da çarpamayız.
:::

::: solution exr:eql-linear
1. Afin bir fonksiyonun ikinci türevleri $0$'dır.
2. $\sum a_{ij} \, \partial_{ij} u = 0$ her pozitif tanımlı $(a_{ij})$ matrisi için geçerlidir. Simetrik bir $B$ matrisi ve küçük bir $s$ ile $I + s B$ alır ve $I$ için olan denklemi çıkarırız. Demek ki her simetrik $B$ için $\sum b_{ij} \, \partial_{ij} u = 0$ ve $D^2 u = 0$'dır. $U$ bağlantılı olduğundan $u$ afindir.
3. Denklem, $a > 0$ ile $-a(u') \, u'' = 0$'dır. Demek ki $u'' = 0$'dır ve $u$ her aralık üzerinde afindir.
:::

::: solution exr:eql-height
1. $10 \operatorname{arcosh} 1.5 = 9.62$ cm.
2. $\operatorname{arcosh} R \ge 2$, $R \ge \cosh 2 = 3.762$ demektir. Halkanın yarıçapı en az $37.63$ cm olmalıdır.
3. $h = \frac12 (\operatorname{arcosh} 4 - \operatorname{arcosh} 2) = 0.373$.
:::

::: solution exr:eql-shift
1. Sınır yoktur, çünkü $x = \frac{t}{1 - t}$ sınırsızdır. Sabit nokta yoktur.
2. $x = t (1 - x^3)$ olsun. $x < 0$ ise sağ taraf $\ge 0$'dır; bu bir çelişkidir. Demek ki $x \ge 0$ ve $x \le t \le 1$'dir. Bir sınır vardır ve sabit nokta, $x + x^3 = 1$'in $0.682$ köküdür.
3. $0 < t \le \frac12$ için $tx^2 - x + t = 0$'ın çözümleri $\frac{1 \pm \sqrt{1 - 4t^2}}{2t}$'dir. Bunlardan biri $t \to 0$ için sonsuza ıraksar. Sınır yoktur. $x^2 - x + 1 > 0$ olduğundan sabit nokta da yoktur.
4. $t = \frac12$ için her $x$ bir çözümdür. Sınır yoktur, ama $x = 0$ bir sabit noktadır. Demek ki sınır yeterlidir, ama gerekli değildir.
:::

::: solution exr:eql-annulus
$0 < h \le \operatorname{arcosh} R$ için @eq:eql-height içinde $h(c) = h$ olan $c$ sayısını alın. O zaman @eq:eql-catenoid bir zardır. $U$'da pürüzsüz ve, $c = 1$ için de, $\bar U$ üzerinde süreklidir. $h < 0$ için $-u$'yu, $h = 0$ için $u = 0$'ı alın.

$h > \operatorname{arcosh} R$ olsun ve $u$ bir zar olsun. @prop:eql-annulus gereğince $U$'da $u(x) \le \operatorname{arcosh} R - \operatorname{arcosh} |x|$'dir. $|x| \to 1$ için bu, $h \le \operatorname{arcosh} R$ verir; bu bir çelişkidir. $h < - \operatorname{arcosh} R$ için $-u$'yu kullanırız.

@cor:eql-unique gereğince yalnız bir zar vardır, dolayısıyla o, radyal olandır. Dış telin yüksekliği $h$, iç telinki $0$ ise $u - h$, yükseklikleri $0$ ve $-h$ olan bir zardır. Koşul aynıdır.
:::

::: solution exr:eql-no-comparison
1. $\Delta u = - \frac n2$ ve $|\nabla u|^2 = \frac{|x|^2}{4}$'tür, dolayısıyla $u + |\nabla u|^2 = \frac n2 = - \Delta u$'dur. Sınırda $|x|^2 = 2n$ ve $u = 0$'dır. Başka bir çözüm $u = 0$'dır.
2. İki çözüm için $w = u - v$, $-\Delta w - (\nabla u + \nabla v) \cdot \nabla w - w = 0$'ı sağlar. $w$'nin katsayısı $-1$'dir ve negatif bir katsayı için maksimum ilkesi bozulabilir. @def:eql-quasilinear tanımındaki $Q$ operatörü $u$'nun kendisini içermez.
3. Şimdi $w$'nin katsayısı $+1$'dir. $-\Delta u + u - |\nabla u|^2 \le -\Delta v + v - |\nabla v|^2$ ve $\partial U$ üzerinde $u \le v$ olsun. $w$'nin pozitif bir maksimumu olsaydı bu, içeride, $\nabla w(x_1) = 0$ ve $\Delta w(x_1) \le 0$ olan bir $x_1$ noktasında olurdu. Ama orada $\Delta w \ge w > 0$'dır.
:::

::: solution exr:eql-slope-circle
1. $x, y \in \partial U$ olsun. $y$ noktası için $l^+$ fonksiyonu $g(x) - g(y) \le l^+(x) - l^+(y) \le K |x - y|$ verir. $x$ ile $y$'nin yerlerini değiştiririz.
2. $\big| |x_1| - |y_1| \big| \le |x - y|$'dir. $x_0 = (0, 1)$ ve $l^+(x) = \beta_1 x_1 + \beta_2 (x_2 - 1)$ olsun. $x = (\sin s, \cos s)$ noktasında koşul $|\sin s| \le \beta_1 \sin s - \beta_2 (1 - \cos s)$ der. $|s|$'ye böler ve iki yandan $s \to 0$ alırız. Bu, $1 \le \beta_1$ ve $1 \le - \beta_1$ verir ki bu olanaksızdır.
3. $x_0$, parçanın içinde bir nokta olsun. Parça üzerinde $l^+ - l^-$ afindir, $\ge 0$'dır ve $x_0$'da $0$'dır. Demek ki parça üzerinde $0$'dır ve orada $g = l^+$'dır. Bir kare üzerinde koşul yalnızca her kenar üzerinde afin olan fonksiyonlar için sağlanır. Demek ki @prop:eql-boundary-gradient, bir kare üzerindeki pürüzsüz verilerin çoğu için işe yaramaz.
:::

::: solution exr:eql-scherk
Burada $u_{xy} = 0$'dır ve denklem $\frac{f''}{1 + (f')^2} = - \frac{g''}{1 + (g')^2}$'dir. Sol taraf $x$'e, sağ taraf $y$'ye bağlıdır, dolayısıyla ikisi de bir $a$ sabitine eşittir. $a = 0$ için $u$ fonksiyonu afindir. $a \ne 0$ için $(\arctan f')' = a$'dır, dolayısıyla $f' = \tan(ax + b)$ ve $g' = - \tan(ay + b')$'dür. Buradan şu çıkar:
$$ u(x, y) = \frac1a \log \frac{\cos(ay + b')}{\cos(ax + b)} + b'' . $$
Bu, iki kosinüsün de pozitif olduğu, kenarı $\frac{\pi}{|a|}$ olan açık kare üzerinde vardır.

Merkezi $0$ ve yarıçapı $\varrho$ olan disk için $b = b' = b'' = 0$ ve $a = \frac1\varrho \arctan s$ olsun. O zaman $a \varrho < \frac\pi2$'dir ve disk karenin içindedir. $k(\tau) = \tan^2 (a \sqrt\tau)$ fonksiyonu, katsayıları $\ge 0$ ve $k(0) = 0$ olan, $\tau$'ya göre bir kuvvet serisidir. Demek ki dışbükeydir ve $|\nabla u|^2 = k(x^2) + k(y^2) \le k(x^2 + y^2) \le k(\varrho^2) = s^2$'dir. Eşitlik $(\varrho, 0)$'da geçerlidir. Başka bir disk için merkezi $b$ ve $b'$ sabitleriyle $0$'a kaydırırız.
:::

::: solution exr:eql-first-variation
$p = \nabla u + s \nabla \varphi$ ve $W = \sqrt{1 + |p|^2}$ olsun. İntegrant $s$'ye göre pürüzsüzdür ve türevleri sınırlı aralıklar üzerinde sınırlıdır. Demek ki integral altında türev alabiliriz.

1. $a'(s) = \int_U \frac{p \cdot \nabla \varphi}{W} \, dx$'tir, dolayısıyla $a'(0) = \int_U \frac{\nabla u \cdot \nabla \varphi}{\sqrt{1 + |\nabla u|^2}} \, dx$'tir. $u \in C^2(U)$ için bu, $- \int_U \varphi \, \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} \, dx$'tir. Bu, her $\varphi$ için $0$ ise @eq:eql-minimal-surface sağlanır.
2. $a''(s) = \int_U \frac{W^2 |\nabla \varphi|^2 - (p \cdot \nabla \varphi)^2}{W^3} \, dx$'tir. $(p \cdot \nabla \varphi)^2 \le |p|^2 |\nabla \varphi|^2$ ve $W^2 - |p|^2 = 1$ olduğundan bu en az $\int_U \frac{|\nabla \varphi|^2}{W^3} \, dx$'tir.
3. Taylor formülü gereğince bir $s \in (0, 1)$ için $a(1) - a(0) = a'(0) + \frac12 a''(s)$'dir ve $a'(0) = 0$'dır. Orada $|p| \le M + 1$'dir, dolayısıyla $W^{-3} \ge (1 + (M + 1)^2)^{-3/2}$'dir.
:::

::: solution exr:eql-bounded-right
$\gamma \in (0, 1)$'i sabit tutun ve $X = C^{1,\gamma}(\bar U)$ olsun. $v \in X$ için $Tv = u$, $\partial U$ üzerinde $u = 0$ ile $-\Delta u = f(\nabla v)$'nin çözümü olsun. $f$ pürüzsüz olduğundan $f(\nabla v) \in C^{0,\gamma}(\bar U)$'dur ve normunun $X$'in sınırlı kümeleri üzerinde bir sınırı vardır. @thm:esc-solvability gereğince $u$ vardır ve $T$, $X$'in sınırlı kümelerini $C^{2,\gamma}(\bar U)$'nun sınırlı kümelerine gönderir. @thm:eql-reduction teoreminin ispatındaki gibi $T$ süreklidir ve sınırlı kümeleri göreli kompakt kümelere götürür.

1. $t \in [0, 1]$ ile $u = tTu$ olsun. O zaman $-\Delta u = t f(\nabla u)$ ve $|t f(\nabla u)| \le 1$'dir. $p = \frac{n}{1 - \gamma}$ olsun. @thm:ecz-solvability $\lVert u \rVert_{W^{2,p}(U)} \le C$ verir ve @thm:esm-embedding $\lVert u \rVert_X \le M$ verir. Demek ki $T$'nin bir sabit noktası vardır.
2. $u$ ve $v$ çözüm olsun ve $w = u - v$ olsun. O zaman $b = \int_0^1 \nabla f(\nabla v + s \nabla w) \, ds$ ile $-\Delta w = f(\nabla u) - f(\nabla v) = b \cdot \nabla w$'dir. $b$ fonksiyonu sınırlıdır. $w$ ve $-w$ için @thm:emx-weak ile $w = 0$ elde ederiz.
3. $u = tTu$ ve $m = \max |\nabla u|$ olsun. O zaman $|t f(\nabla u)| \le C_0 (1 + m)^\beta$'dır. 1\. maddedeki gibi $m \le \lVert u \rVert_X \le C (1 + m)^\beta$'dır. $\beta < 1$ için bu, $m$'yi, sonra da $\lVert u \rVert_X$'i sınırlar.

$\beta = 1$ için uslamlama $C < 1$ gerektirir. @ex:eql-one-dimension örneğindeki $|p|^2$ büyümesi bunun erişiminin çok dışındadır.
:::

::: solution exr:eql-one-plus
1. $\Delta w = e^u (\Delta u + |\nabla u|^2) = - w$'dir. Demek ki, $w > 0$ ile, $U$'da $-\Delta w = w$ ve $\partial U$ üzerinde $w = 1$'dir.
2. $u \in C^2(\bar U)$ bir çözüm olsun ve $\varphi_1 > 0$ esas özfonksiyon olsun. Green formülü gereğince
$$ \int_U w \varphi_1 \, dx = - \int_U \varphi_1 \Delta w \, dx = \lambda_1 \int_U w \varphi_1 \, dx + \int_{\partial U} \partial_\nu \varphi_1 \, dS . $$
@lem:emx-hopf gereğince $\partial_\nu \varphi_1 < 0$'dır, dolayısıyla $(\lambda_1 - 1) \int w \varphi_1 \, dx > 0$ ve $\lambda_1 > 1$'dir. Şimdi $\lambda_1 > 1$ olsun. $w = 1 + z$ arıyoruz, yani $U$'da $-\Delta z - z = 1$ ve $\partial U$ üzerinde $z = 0$'dır. $1$ bütün özdeğerlerden küçük olduğundan @thm:ewk-fredholm bir $z \in H_0^1(U)$ çözümü verir ve bu çözüm @cor:edq-smooth gereğince $\bar U$ üzerinde pürüzsüzdür. $z_- = \max(-z, 0)$ ile test eder ve $-\int |\nabla z_-|^2 + \int z_-^2 = \int z_- \ge 0$ elde ederiz. Ama $\int |\nabla z_-|^2 \ge \lambda_1 \int z_-^2$'dir. Demek ki $z_- = 0$ ve $w \ge 1$'dir. $u = \log w$ fonksiyonu bir çözümdür.
3. $\mathbb{R}^3$'te $\lambda_1 = \frac{\pi^2}{R^2}$'dir, dolayısıyla koşul $R < \pi$'dir. $\frac{\sin r}{r}$ fonksiyonu $-\Delta w = w$'yi sağlar. Buradan $u = \log \frac{R \sin r}{r \sin R}$ çıkar.
4. Disk için $j_{0,1} = 2.405$ ile $\lambda_1 = \frac{j_{0,1}^2}{R^2}$'dir, dolayısıyla $R < 2.405$'tir. Uzunluğu $\ell$ olan bir aralık için, örnekteki gibi, $\lambda_1 = \frac{\pi^2}{\ell^2}$ ve $\ell < \pi$'dir.
:::

::: solution exr:eql-curvature
1. $\tau(s) = (- \sin s, \cos s)$ olsun. O zaman $x(\theta) - x(0) = \int_0^\theta \varrho(s) \, \tau(s) \, ds$ ve $\tau(s) \cdot e(\theta) = \sin(\theta - s)$'dir. Demek ki $(x(\theta) - x(0)) \cdot e(\theta) = \int_0^\theta \varrho(s) \sin(\theta - s) \, ds$'dir.
2. Düzlemi, verilen sınır noktası $\nu = e(0)$ ile $x(0)$ olacak biçimde döndürürüz. $z = x(0) - R e(0)$ olsun. $x \in U$ için $|x - z| \le R$ olduğunu gösteririz. Bu, her $\theta \in [-\pi, \pi]$ için $(x - z) \cdot e(\theta) \le R$ demektir. Sabit tutulan $\theta$ için $x \cdot e(\theta)$, dışbükey $\bar U$ kümesi üzerindeki en büyük değerini $x(\theta)$'da alır. $0 \le \theta \le \pi$ için $\sin(\theta - s) \ge 0$ ve $\varrho \le R$'dir, dolayısıyla
$$ (x(\theta) - z) \cdot e(\theta) = R \cos \theta + \int_0^\theta \varrho(s) \sin(\theta - s) \, ds \le R \cos \theta + R (1 - \cos \theta) = R . $$
$\theta < 0$ için $\theta \to -\theta$ yansıtması aynısını verir.
3. $K = \sup |\nabla g| + \frac{1}{\kappa_{\min}} \sup |D^2 g|$.
4. Elipsin eğriliği $(0, \pm b)$'de, $\frac{b}{a^2}$ değeriyle, en küçüktür. Demek ki $R = \frac{a^2}{b}$'dir. Bu en küçük yarıçaptır, çünkü $U$'yu içeren ve ona $(0, b)$'de değen bir yuvarın eğriliği orada daha büyük olamaz. $a = 2$ ve $b = 1$ için $R = 4$, $\sup |\nabla g| = 4$ ve $|D^2 g| = 2$'dir. Demek ki $K = 12$'dir. Birim disk için sınır $4$'tür.
:::

::: solution exr:eql-interior-bound
Türevler için $u_i$, $u_{ij}$ yazar ve iki kez geçen bütün indisler üzerinden toplarız.

1. $a_{ij} u_{ij} = 0$'ın $\partial_k$ türevini alır, $u_k$ ile çarpar ve toplarız: $a_{ij} u_k u_{ijk} = - u_k (\partial_k a_{ij}) u_{ij}$. $W W_i = u_k u_{ki}$ ve $a_{ij} = \delta_{ij} - u_i u_j W^{-2}$'den şunu hesaplarız:
$$ u_k (\partial_k a_{ij}) u_{ij} = - 2 |\nabla W|^2 + 2 W^{-2} (\nabla u \cdot \nabla W)^2 = - 2 a_{ij} W_i W_j . $$
$W W_i = u_k u_{ki}$'nin türevi $W W_{ij} + W_i W_j = u_{kj} u_{ki} + u_k u_{kij}$'dir. Demek ki
$$ W a_{ij} W_{ij} = a_{ij} u_{ki} u_{kj} - a_{ij} W_i W_j + 2 a_{ij} W_i W_j = a_{ij} u_{ki} u_{kj} + a_{ij} W_i W_j . $$
$\nu_k = \frac{u_k}{W}$ olsun. O zaman $W_i = \nu_k u_{ki}$ ve $|\nu| \le 1$'dir. $a_{ij} \xi_i \zeta_j$ iç çarpımı için Cauchy-Schwarz eşitsizliği $a_{ij} W_i W_j \le a_{ij} u_{ki} u_{kj}$ verir. Bu, 1. maddeyi ispatlar.
2. $\eta W$'nin pozitif bir maksimumunda $\eta W_i = - W \eta_i$'dir ve
$$ 0 \ge a_{ij} (\eta W)_{ij} = W a_{ij} \eta_{ij} + 2 a_{ij} \eta_i W_j + \eta \, a_{ij} W_{ij} \ge W a_{ij} \eta_{ij} - \frac{2 \eta}{W} a_{ij} W_i W_j + \frac{2 \eta}{W} a_{ij} W_i W_j . $$
Demek ki $a_{ij} \eta_{ij} \le 0$'dır.
3. $\eta > 0$ olduğundan bu noktanın yakınında $\varphi > 0$ da olur ve $\eta_{ij} = \kappa e^{\kappa \varphi} (\varphi_{ij} + \kappa \varphi_i \varphi_j)$'dir. 2\. madde gereğince $a_{ij} \varphi_{ij} + \kappa \, a_{ij} \varphi_i \varphi_j \le 0$'dır. $a_{ij} u_{ij} = 0$ olduğu için $a_{ij} \varphi_{ij} = - \frac{2}{R^2} \sum a_{ii} \ge - \frac{2n}{R^2}$'dir. Ayrıca $\varphi_i = - \frac{2 x_i}{R^2} - \frac{u_i}{2 u_0}$ ve $a_{ij} u_j = \frac{u_i}{W^2}$'dir. Birinci terimin karesini atar ve şunu elde ederiz:
$$ a_{ij} \varphi_i \varphi_j \ge \frac{1}{4 u_0^2} \Big( 1 - \frac{1}{W^2} \Big) - \frac{2 |x| \, |\nabla u|}{u_0 R^2 W^2} \ge \frac{1}{4 u_0^2} \Big( 1 - \frac{1}{W^2} \Big) - \frac{2}{u_0 R W} . $$
$W > W^*$ olduğunu varsayın. O zaman birinci terim en az $\frac{1}{8 u_0^2}$, ikincisi en çok $\frac{1}{16 u_0^2}$'dir. Demek ki $\frac{\kappa}{16 u_0^2} \le \frac{2n}{R^2}$, yani $\kappa \le \frac{32 n u_0^2}{R^2}$'dir. Bu, $\kappa$'nın seçimiyle çelişir.
4. Önce $u$, $\bar B_R$ üzerinde $C^3$ sınıfından olsun. O zaman $\eta W$, $\bar B_R$ üzerinde sürekli ve sınırda $0$'dır ve $\varphi(0) = \frac12$ olduğundan pozitif bir maksimumu vardır. $u > 0$ olduğu için $\varphi \le 1$'dir. Demek ki
$$ (e^{\kappa/2} - 1) \, W(0) \le \max \eta W \le (e^\kappa - 1) \, W^* , $$
ve $e^{\kappa/2} - 1$'e böleriz. Genel durumda $R' < R$ ile $B_{R'}$ yuvarlarını kullanır ve $R' \to R$ alırız. $s = \frac{u_0}{R}$ ile sınır en çok $2 e^{1/2} e^{16 n s^2} (\sqrt2 + 32 s)$'dir ve $32 s \le 32 e^{s^2}$'dir. Bu, $C_2 = 16n + 1$ ile @eq:eql-interior-bound eşitsizliğidir.
:::

::: solution exr:eql-far-change
1. $\beta \in C^\infty(\mathbb{R})$, $r \le K + 1$ için $\beta(r) = 0$, $K + 1 < r < K + 2$ için $\beta'' > 0$ ve $r \ge K + 2$ için $\beta'' = 1$ ile verilsin. $H(p) = \beta(|p|)$ olsun. $D^2 H$'nin özdeğerleri $\beta''(|p|)$ ve $\frac{\beta'(|p|)}{|p|}$'dir. $|p| \ge K + 2$ için bunlar iki pozitif sayı arasındadır ve her yerde $\ge 0$'dır. $\chi \in C_c^\infty(\mathbb{R}^n)$, $|p| \le K + 2$ için $\chi = 1$ ve $|p| \ge K + 3$ için $\chi = 0$ ile verilsin ve $c > 0$ ile $\tilde G = \chi G + c H$ olsun. $|p| \le K + 2$ için $D^2 \tilde G \ge D^2 G$'dir ve bunun orada pozitif bir alt sınırı vardır. $K + 2 \le |p| \le K + 3$ için $D^2(\chi G)$ matrisi sınırlıdır ve büyük $c$ için $c D^2 H$ terimi daha büyüktür. $|p| \ge K + 3$ için $\tilde G = cH$'dir. Demek ki $\tilde G$, @eq:edg-convex koşulunu sağlar ve $|p| \le K + 1$ için $\tilde G = G$'dir.
2. $I(v) = \int_U \tilde G(\nabla v) \, dx$ ve $m$ infimum olsun. @eq:edg-convex ve Taylor formülü gereğince $I$ alttan sınırlıdır ve
$$ I \big( \tfrac{v + w}{2} \big) \le \tfrac12 I(v) + \tfrac12 I(w) - \frac{a_0}{8} \int_U |\nabla (v - w)|^2 \, dx . $$
Sol taraf en az $m$'dir. Demek ki $I(v_j) \to m$ olan bir dizi için gradyanlar $L^2(U)$'da bir Cauchy dizisi oluşturur. Poincaré eşitsizliği gereğince $v_j - g$, $H_0^1(U)$'da yakınsar. $u$ limiti bir minimumdur, çünkü $\tilde G$ en çok $|p|^2$ gibi büyür ve $I$, $H^1(U)$ üzerinde süreklidir. $\operatorname{div} \nabla \tilde G(\nabla u) = 0$'ın bir zayıf çözümüdür. @thm:edg-smooth gereğince $u \in C^\infty(U)$'dur.
3. $l^+$, $x_0$'a ait olsun. $0 \le (u - l^+)_+ \le (u - g)_+ + (g - l^+)_+$'dır. Sağdaki birinci terim @prop:esb-zero-rules gereğince $H_0^1(U)$'dadır. İkincisi Lipschitz'dir ve $\partial U$ üzerinde $0$'dır, dolayısıyla @prop:esb-zero-boundary gereğince $H_0^1(U)$'dadır. Buradan $\varphi = (u - l^+)_+ \in H_0^1(U)$ çıkar. $u$ ve $l^+$'nın ikisi de zayıf çözümdür. Denklemlerin farkını $\varphi$ ile test ederiz:
$$ 0 = \int_U \big( \nabla \tilde G(\nabla u) - \nabla \tilde G(\nabla l^+) \big) \cdot \nabla \varphi \, dx \ge a_0 \int_U |\nabla \varphi|^2 \, dx . $$
Demek ki $\varphi = 0$ ve $u \le l^+$'dır. Aynı biçimde $u \ge l^-$'dir. İddia budur.
4. 3\. madde gereğince $u$, $\partial U$ üzerinde $u = g$ ile $\bar U$ üzerinde süreklidir. $\tau \ne 0$, $V = \{ z \in U : z + \tau \in U \}$ ve $u_\tau(z) = u(z + \tau)$ olsun. @prop:eql-gradient-maximum önermesinin ispatındaki gibi $\partial V$ üzerinde $u_\tau \le u + K |\tau|$'dur. İki fonksiyon da $V$'de pürüzsüz çözümlerdir ve $\bar V$ üzerinde süreklidir. Demek ki $\tilde G$ için @thm:eql-comparison eşitsizliği $V$'de verir ve $u$, $K$ sabitiyle Lipschitz'dir. Buradan $|\nabla u| \le K$ çıkar. Orada $\nabla \tilde G = \nabla G$'dir ve $u$ ilk denklemi çözer.
:::

::: solution exr:eql-leray-schauder
1. $(t_j, x_j) \in \Sigma$ olsun. @eq:eql-a-priori gereğince $x_j$'ler sınırlıdır, dolayısıyla $T(x_j)$'nin bir alt dizisi yakınsar. $t_j \to t$ olduğunu varsayabiliriz. O zaman $x_j = t_j T(x_j)$ bir $x$'e yakınsar ve $T$ sürekli olduğundan $x = tT(x)$'tir.
2. Kompakt bir metrik uzayda bir noktanın bileşeni, noktayı içeren ve hem açık hem kapalı olan bütün kümelerin kesişimidir. $S_0 = \{ (0, 0) \}$, $t = 0$ olan biricik nokta olsun ve $S_1$, $t = 1$ olan noktaların kümesi olsun. $(0, 0)$'ın bileşeni $S_1$ ile buluşmaz. Kompaktlık gereğince $(0, 0)$'ı içeren ve $S_1$ ile buluşmayan, hem açık hem kapalı bir $\Sigma_0$ kümesi vardır. $\Sigma_1$, onun $\Sigma$'daki tümleyeni olsun.
3. $S_1$ boşsa @thm:eql-leray-schauder ile bir çelişki elde ederiz. Dönüşüm, $D$, $M + 1$ yarıçaplı yuvar olmak üzere, kapalı, sınırlı ve dışbükey $[0, 1] \times D$ kümesini kendi içine götürür. Süreklidir ve görüntüsü göreli kompakttır. Demek ki bir sabit noktası vardır: $t = \chi(t, x)$ ve $x = \rho(tT(x))$. $\lVert tT(x) \rVert > M + 1$ ise $s < 1$ ile $x = s \, t \, T(x)$ ve $\lVert x \rVert = M + 1$'dir ki bu, @eq:eql-a-priori ile çelişir. Demek ki $x = tT(x)$ ve $(t, x) \in \Sigma$'dır. $(t, x) \in \Sigma_0$ ise $t = \chi = 1$'dir. Ama $\Sigma_0$'ın $t = 1$ olan bir noktası yoktur. $(t, x) \in \Sigma_1$ ise $t = \chi = 0$ ve $x = 0$'dır. Ama $(0, 0) \in \Sigma_0$'dır.
4. *$\Sigma$ kümesinin, $(0, 0)$'ı ve $t = 1$ olan bir noktayı içeren bağlantılı bir bileşeni vardır.* @fig:eql-homotopy (a) içinde bu, $(0, 0)$'dan geçen eğridir. $t = 1$'deki öteki çözümler, varsa, başka bileşenler üzerinde olabilir. Makale, bir dönüşümün derecesiyle daha fazlasını ispatlar: derece çözümleri işaretleriyle sayar ve bu sayı $t$ ile değişmez.
:::

::: solution exr:eql-serrin
1. $\kappa_i \ge 0$ için de $\kappa_i < 0$ için de $\frac{\kappa_i}{1 - \kappa_i d} \ge \kappa_i$'dir. Demek ki $\Delta d \le - \sum \kappa_i \le 0$'dır, çünkü toplam, ortalama eğriliğin $n - 1$ katıdır.
2. $q = \psi'(d) \ge 1$ olsun. O zaman $\nabla v = \nabla g + q \nabla d$ ve $D^2 v = D^2 g + q D^2 d + \psi'' \, \nabla d \, (\nabla d)^{\mathsf T}$'dir. $|\nabla d| = 1$'den $D^2 d \, \nabla d = 0$ elde ederiz. $D^2 v$'nin üç parçasına bakarız.
   - $\psi''$'lü parça, $\psi'' \le 0$ olduğundan, $\psi'' \big( 1 + |\nabla v|^2 - (\nabla v \cdot \nabla d)^2 \big) \le \psi''$ verir.
   - $q D^2 d$ parçası $q (1 + |\nabla v|^2) \, \Delta d - q \, D^2 d \, \nabla v \cdot \nabla v$ verir. Birinci terim 1. madde gereğince $\le 0$'dır. İkincisinde $D^2 d \, \nabla v \cdot \nabla v = D^2 d \, \nabla g \cdot \nabla g$ sınırlıdır. Demek ki toplam en çok $Cq$'dur.
   - $D^2 g$ parçası en çok $C (1 + |\nabla v|^2) \le C (1 + q)^2$ verir.

   $q \ge 1$ olduğundan toplam en çok $\psi'' + C_1 q^2$'dir.
3. $\psi(d) = \frac{1}{C_1} \log(1 + md)$ olsun; burada $C_1 \ge 1$ olduğunu varsayabiliriz. O zaman $\psi'' = - C_1 (\psi')^2$'dir. $\log(1 + \mu) \ge 2 C_1 \max |g|$ olan bir $\mu$ seçin ve $\delta = \frac \mu m$ olsun. O zaman $\psi(\delta) \ge 2 \max |g|$'dir. $[0, \delta]$ üzerinde $\psi' \ge \frac{m}{C_1 (1 + \mu)}$'dür. $m$ büyükse bu $\ge 1$'dir ve $\delta \le \delta_0$'dır.
4. $u \in C^2(\bar U)$, $\partial U$ üzerinde $u = tg$ olan bir çözüm olsun ve yukarıda $g$ yerine $tg$ alın. Aynı $\psi$ bütün $t \in [0, 1]$'lere hizmet eder. $\{ d < \delta \}$ üzerinde 2. madde $Qv \ge 0 = Qu$ der. $d = 0$ için $v = u$, $d = \delta$ için $v \ge tg + 2 \max |g| \ge \max |g| \ge u$'dur. @thm:eql-comparison gereğince $d \le \delta$ için $u \le v$'dir. Buradan, $x_0 \in \partial U$ ve $d(x) \le \delta$ için, $\frac{m}{C_1}$'e ve $g$'nin Lipschitz sabitine bağlı bir $K$ sayısıyla, $u(x) - u(x_0) \le K |x - x_0|$ çıkar. $d(x) > \delta$ için sol taraf en çok $2 \max |g|$'dir ve $|x - x_0| > \delta$'dır. $-u$ için aynısını yaparız. @prop:eql-gradient-maximum, $U$'nun dışbükey olmasını kullanmadı. $U$'da $|\nabla u| \le K$ verir. O zaman @thm:eql-gradient-holder ve @thm:eql-reduction çözümü, @thm:eql-minimal-surface teoreminin ispatındaki gibi, verir.
:::

::: solution exr:eql-critical
Ağların merkezin çevresinde $32$ adımı vardır. Tablo, iç halkanın, yüksekliği $h_0$ olan en yüksek noktasında en içteki üçgenlerdeki eğimleri gösterir. Eğik halka için $h_0 = \frac32 h$'dir.

| $h_0$ | yatay: $16$, $32$, $64$ | oran | eğik: $16$, $32$, $64$ | oran |
|--:|:--|--:|:--|--:|
| $1.2$ | $1.46$, $1.61$, $1.70$ | $1.06$ | $1.70$, $1.96$, $2.14$ | $1.09$ |
| $1.5$ | $2.34$, $2.85$, $3.29$ | $1.15$ | $2.73$, $3.55$, $4.44$ | $1.25$ |
| $1.7$ | $3.24$, $4.45$, $6.00$ | $1.35$ | $3.69$, $5.35$, $7.78$ | $1.45$ |
| $1.8$ | $3.80$, $5.56$, $8.23$ | $1.48$ | $4.25$, $6.48$, $10.07$ | $1.55$ |
| $2.0$ | $5.08$, $8.24$, $13.84$ | $1.68$ | $5.50$, $9.05$, $15.41$ | $1.70$ |
| $2.4$ | $8.01$, $14.32$, $26.30$ | $1.84$ | $8.31$, $14.85$, $27.27$ | $1.84$ |

Oran, $64$ adım için eğimin $32$ adım için eğime bölünmüşüdür.

1. Kritik yüksekliğin altında eğimin bir limiti vardır ve oran $1$'e yakınsar. Üstünde bir sıçrama kalır ve oran $2$'ye yakınsar. Kritik yükseklikte $u$, halkanın yakınında $\sqrt{2(r - 1)}$ gibi düşer, dolayısıyla uzunluğu $\delta$ olan bir adım üzerindeki eğim $\delta^{-1/2}$ büyüklüğündedir ve oran $\sqrt2 = 1.414$'tür. Sayılar $1.414$'ü $h = 1.75$'te geçer. Kesin değer $\operatorname{arcosh} 3 = 1.763$'tür.
2. @prop:eql-annulus gereğince $\frac32 h > \operatorname{arcosh} 3$, yani $h > 1.175$ için bir zar yoktur. Oran $1.414$'ü zaten $h_0 = 1.66$'da, yani $h = 1.11$'de geçer. Demek ki önerme güvenli bir sınırdır, ama eğik bir halka için keskin değil gibi görünmektedir. Üç ağ üzerinde bir hesap bunu ispatlamaz.
:::

::: solution exr:eql-lean-catenary
Türev $r'(s) = \sinh \frac sc$'dir ve $1 + \sinh^2 = \cosh^2$'dir. $\cosh > 0$ olduğundan kök $\cosh \frac sc$'dir.

```lean
import Mathlib

open Real

/-- The derivative of the catenary `s ↦ c * cosh (s / c)` is `sinh (s / c)`. -/
theorem catenary_hasDerivAt {c : ℝ} (hc : 0 < c) (s : ℝ) :
    HasDerivAt (fun s => c * cosh (s / c)) (sinh (s / c)) s := by
  have h := (((hasDerivAt_id' s).div_const c).cosh).const_mul c
  have e : c * (sinh (s / c) * (1 / c)) = sinh (s / c) := by
    have := hc.ne'
    field_simp
  rw [e] at h
  exact h

/-- The first integral of the catenary. -/
theorem catenary_first_integral {c : ℝ} (hc : 0 < c) (s : ℝ) :
    c * cosh (s / c) / √(1 + deriv (fun s => c * cosh (s / c)) s ^ 2) = c := by
  rw [(catenary_hasDerivAt hc s).deriv]
  have h : 1 + sinh (s / c) ^ 2 = cosh (s / c) ^ 2 := by
    rw [cosh_sq]; ring
  rw [h, sqrt_sq (cosh_pos _).le]
  have := (cosh_pos (s / c)).ne'
  field_simp
```
:::
