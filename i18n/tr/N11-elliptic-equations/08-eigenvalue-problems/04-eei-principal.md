---
title: "Esas özdeğer"
source: content/N11-elliptic-equations/08-eigenvalue-problems/04-eei-principal.md
source_hash: "555dbe6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sürüklenme

Bir kanalda bir mürekkep damlası durur ve su $b$ hızıyla sağa akar. Uçlardaki duvarlar mürekkebi yutar. Uzun bir süre sonra mürekkep miktarı $e^{-\lambda t}$ gibi azalır. Ne hızla?

::: example ex:eei-drift (Bir aralık üzerinde sürüklenme)
$b$ sabit olmak üzere $(0, 1)$ üzerinde $Lu = -u'' + bu'$ olsun. $u = e^{bx/2} v$ koyun. O zaman $Lu = e^{bx/2} \big( -v'' + \frac{b^2}{4} v \big)$'dir. Demek ki $u(0) = u(1) = 0$ ile $Lu = \lambda u$, $-v'' = \big( \lambda - \frac{b^2}4 \big) v$ demektir ve
$$ \lambda_k = k^2 \pi^2 + \frac{b^2}{4} , \qquad u_k = e^{bx/2} \sin k \pi x . $$ {#eq:eei-drift}
$b = 4$ için birincisi, $u_1 = e^{2x} \sin \pi x > 0$ ile $\pi^2 + 4 = 13.8696$'dır. Sürüklenme mürekkebi bir duvara iter, dolayısıyla mürekkep daha hızlı yok olur (@fig:eei-principal).
:::

::: figure fig:eei-principal {fig=n11-eei-principal width=0.8}
$(0, 1)$ üzerinde $-u'' + bu'$'nün $b = 0$, $4$ ve $12$ için pozitif özfonksiyonları, en büyük değerleri $1$ olmak üzere. Özdeğerler $9.870$, $13.87$ ve $45.87$'dir.
:::

Bir boyutta bilinmeyen fonksiyonun değiştirilmesi sürüklenmeyi yok eder. Düzlemde bu yalnızca $b$ bir gradyansa işe yarar (@exr:eei-gradient-drift). Dönen bir sürüklenmenin başka bir etkisi vardır.

::: example ex:eei-rotation (Karıştırmak)
$U$ birim disk ve $Lu = -\Delta u + \beta \, \partial_\theta u$ olsun; burada $\partial_\theta = x \partial_y - y \partial_x$ çemberler boyunca türevdir. @thm:psv-disc teoreminin $u = J_m(j_{m,k} r) \, e^{\pm i m \theta}$ fonksiyonları $-\Delta u = j_{m,k}^2 u$ ve $\partial_\theta u = \pm i m u$'yu sağlar. Demek ki özdeğerler şunlardır:
$$ \lambda = j_{m,k}^2 \pm i \beta m , \qquad m \ge 0 , \ k \ge 1 . $$ {#eq:eei-rotation}
$\beta \ne 0$ için yalnızca $m = 0$ olanlar gerçektir. En küçük gerçek kısım $j_{0,1}^2 = 5.783$'e aittir. Bu sayı gerçektir, $J_0(j_{0,1} r)$ özfonksiyonu pozitiftir ve sayı $\beta$'ya bağlı değildir (@fig:eei-complex).
:::

::: figure fig:eei-complex {fig=n11-eei-complex width=0.95}
Karmaşık düzlemde özdeğerler. (a) $\beta = 6$ için birim diskte $-\Delta + \beta \partial_\theta$, @eq:eei-rotation ile. (b) $b = 60 \, (\frac12 - y, x - \frac14)$ için birim karede $-\Delta + b \cdot \nabla$, her yönde $40$ adımlı bir ızgara üzerinde hesaplanmış. Büyük noktalar $5.783$ ve $34.95$ esas özdeğerleridir. Ötekilerin hepsi kesikli doğruların sağındadır.
:::

Bu bir rastlantı değildir. İki örnekte de bir özdeğer gerçektir, pozitif bir özfonksiyonu vardır ve bütün ötekilerin solundadır.

## Pozitif fonksiyonlar

Bu kısımda $U$ sınırlı ve bağlantılı, sınırı $C^\infty$ sınıfından olsun ve
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + cu $$ {#eq:eei-operator}
düzgün eliptik olsun; burada $a_{ij} = a_{ji}$'dir ve $a_{ij}$, $b_i$ ve $c$, $0 < \gamma < 1$ ile $C^{0,\gamma}(\bar U)$'dadır. $c$'nin işareti serbesttir. $U$'da $Lu = \lambda u$ ve $\partial U$ üzerinde $u = 0$ olan, $\bar U$ üzerinde $C^2$ sınıfından bir $u \ne 0$ karmaşık fonksiyonu varsa $\lambda$ karmaşık sayısı $L$'nin bir *özdeğer*idir. $\nu$ alanı dışa doğru normaldir.

$\bar U$ üzerinde $C^1$ sınıfından bir $g$ fonksiyonuna, $U$'da $g > 0$ ve $\partial U$ üzerinde $g = 0$ ve $\partial_\nu g < 0$ ise *kesin pozitif* deriz. @cor:emx-positive gereğince, $\bar U$ üzerinde $C^2$ sınıfından, $U$'da $u \ge 0$ ve $Lu \ge 0$, $\partial U$ üzerinde $u = 0$ olan bir $u$ fonksiyonu $0$'dır ya da kesin pozitiftir. Bu, $c$'nin her işareti için geçerlidir. Hopf lemması burada ve bir kez daha aşağıdaki 3. maddenin ispatında işe karışır.

::: lemma lem:eei-order (Kesin pozitif fonksiyonlar baskındır)
$g$ kesin pozitif olsun ve $h$, $\bar U$ üzerinde $C^1$ sınıfından ve $\partial U$ üzerinde $h = 0$ olsun. $U$'da $|h| \le M g$ olan bir $M$ sayısı vardır.
:::

::: proof
$m > 0$, $-\partial_\nu g$'nin $\partial U$ üzerindeki minimumu olsun. Sınır pürüzsüzdür ve $\nabla g$ düzgün süreklidir. Demek ki öyle bir $t_0 > 0$ vardır ki $\partial U$'ya uzaklığı $t < t_0$ olan her $x \in U$, $y \in \partial U$ ile $x = y - t \nu(y)$ biçimindedir, $y$'den $x$'e giden doğru parçası $\bar U$'dadır ve onun üzerinde $-\nabla g \cdot \nu(y) \ge \frac m2$'dir. O zaman $g(x) \ge \frac m2 t$ ve $|h(x)| \le t \max |\nabla h|$'dir. Demek ki sınırın yakınında $|h| \le \frac2m \max |\nabla h| \, g$'dir. $U$'nun öteki noktaları, üzerinde $g$'nin pozitif bir minimumu olan kompakt bir küme oluşturur.
:::

Aşağıdaki ispatlarda $h$'nin üstünde duran bir $tg$ katını alırız ve onu daha aşağı inemeyene kadar indiririz. Lemma bunun olanaklı olduğunu söyler. $tg - h$ hâlâ kesin pozitifse $tg$ daha aşağı inebilir.

::: theorem thm:eei-principal (Esas özdeğer)
$U$ ve $L$ yukarıdaki gibi olsun.

1. $L$'nin gerçek bir $\lambda_1$ özdeğeri ve onun için kesin pozitif bir $\varphi_1 \in C^{2,\gamma}(\bar U)$ özfonksiyonu vardır.
2. $\lambda_1$ basittir: $\lambda_1$ için her özfonksiyon $\varphi_1$'in bir katıdır ve $(L - \lambda_1) u = \varphi_1$'in, $\bar U$ üzerinde $C^2$ sınıfından ve $\partial U$ üzerinde $u = 0$ olan hiçbir $u$ çözümü yoktur.
3. $L$'nin her $\lambda \ne \lambda_1$ özdeğeri $\operatorname{Re} \lambda > \lambda_1$'i sağlar.
4. Başka bir özdeğer için hiçbir özfonksiyon $U$'da $\ge 0$ değildir.
:::

$\lambda_1 = \lambda_1(L)$ sayısı $L$'nin **esas özdeğer**idir (principal eigenvalue) ve $\varphi_1$ bir *esas özfonksiyon*dur. İspatın planı: $L$'nin tersi, bir kaydırmadan sonra, pozitif fonksiyonları kesin pozitif fonksiyonlara götürür. Pozitif fonksiyonlar kümesinde tersin bir sabit noktasını ararız ve onu Schauder teoremi verir. Öteki maddeler fonksiyonları $\varphi_1$ ile karşılaştırır.

::: proof
*Madde 1.* $c + K \ge 0$ olan bir $K \ge 0$ alın. $L$ yerine $L + K$ konursa özfonksiyonlar değişmez ve $\lambda$, $\lambda + K$ olur. Demek ki $c \ge 0$ olsun.

$X$, $\bar U$ üzerinde $C^1$ sınıfından ve $\partial U$ üzerinde $0$ olan fonksiyonların, $C^1(\bar U)$ normlu uzayı olsun. $X$'in sınırlı bir kümesi $C^{0,\gamma}(\bar U)$'da sınırlıdır. $f \in X$ için $Gf \in C^{2,\gamma}(\bar U)$, $U$'da $L(Gf) = f$'nin, $\partial U$ üzerinde $Gf = 0$ olan çözümü olsun (@thm:esc-solvability). @eq:esc-solvability gereğince $G$, $X$'in sınırlı kümelerini $C^{2,\gamma}(\bar U)$'nun sınırlı kümelerine götürür. @prop:esc-compact gereğince bunların $X$'teki kapanışı kompakttır. Demek ki $G \colon X \to X$ doğrusal ve kompakttır. $f \ge 0$ ve $f \ne 0$ ise $Gf$ kesin pozitiftir: $-Gf$'ye uygulanan @prop:emx-bound, $Gf \ge 0$ verir ve $Gf$, $0$ değildir. Demek ki $f \le g$, $Gf \le Gg$ verir.

$P = \{ u \in X : u \ge 0 \}$ olsun ve $w$, $U$'da $Lw = 1$'in, $\partial U$ üzerinde $w = 0$ olan çözümü olsun. $P$'dedir ve $0$ değildir. @lem:eei-order gereğince $w \le M \, Gw$ olan bir $M > 0$ vardır.

*Fazla büyük bir çarpan.* $\mu > M$ olsun. Hiçbir $u \in P$'nin $u = \mu \, G(u + w)$'yu sağlamadığını iddia ediyoruz. Böyle bir $u$ için $u \ge \mu \, Gw \ge \frac\mu M w$ olurdu. Bir $s > 0$ için $u \ge s w$ ise $u \ge \mu \, Gu \ge \mu s \, Gw \ge \frac{\mu}{M} s \, w$'dir. Demek ki bütün $k$'ler için $u \ge \big( \frac\mu M \big)^k w$'dir ve bu olanaksızdır.

*Büyük küreler üzerinde sabit noktalar.* $\mu = 2M$'yi sabit tutun ve $u \in P$ için $S(u) = \mu \, G(u + w)$ olsun. $R > 0$ için, $X$'in normuyla, $P_R = \{ u \in P : \lVert u \rVert \le R \}$ olsun. Bu küme kapalı, sınırlı ve dışbükeydir. Şu dönüşüm $P_R$'yi kendi içine götürür:
$$ S_R(u) = \begin{cases} S(u) , & \lVert S(u) \rVert \le R , \\ R \, S(u) / \lVert S(u) \rVert , & \lVert S(u) \rVert > R , \end{cases} $$
Süreklidir ve görüntüsünün kapanışı kompakttır, çünkü $S(P_R)$'ninki öyledir. @thm:fred-schauder-fixed-point gereğince $S_R(u_R) = u_R$ olan bir $u_R \in P_R$ vardır. Birinci durumu iddia dışlar. Demek ki $0 < t_R < 1$ ile $u_R = t_R S(u_R)$ ve $\lVert u_R \rVert = R$'dir.

*Limit.* $v_R = u_R / R$ ve $\mu_R = 2M t_R$ olsun. O zaman $\lVert v_R \rVert = 1$, $v_R \ge 0$ ve
$$ v_R = \mu_R \, G\Big( v_R + \frac wR \Big) , \qquad 0 < \mu_R < 2M . $$ {#eq:eei-fixed}
$R \to \infty$ alın. $R$ değerlerinin bir dizisi için $\mu_R$ sayıları bir $\mu_0$'a yakınsar ve $G$ kompakt olduğundan $G(v_R + \frac wR)$ fonksiyonları $X$'te yakınsar. Demek ki $v_R$, $X$'te, $\lVert v \rVert = 1$ ve $v = \mu_0 Gv$ olan bir $v \ge 0$ fonksiyonuna yakınsar. $v \ne 0$ olduğundan $\mu_0 > 0$'dır. Demek ki $Lv = \mu_0 v$'dir ve $v$ kesin pozitiftir. $\varphi_1 = v$ ve $\lambda_1 = \mu_0$ alın. Kaydırmadan önceki operatör için özdeğer $\mu_0 - K$'dir.

*Madde 2.* $u$, $\lambda_1$ için gerçek değerli bir özfonksiyon olsun. İşaret değiştirildikten sonra bir noktada $u > 0$'dır. $t$, $t \varphi_1 \ge u$ olan en küçük sayı olsun. @lem:eei-order gereğince vardır ve $t > 0$'dır. $z = t \varphi_1 - u \ge 0$ fonksiyonu $(L - \lambda_1) z = 0$'ı sağlar. $z \ne 0$ ise kesin pozitiftir, dolayısıyla lemma gereğince bir $\delta > 0$ için $z \ge \delta \varphi_1$'dir ve $t$ daha küçük olabilirdi. Demek ki $u = t \varphi_1$'dir. Karmaşık $u$ için gerçek ve sanal kısmı alın.

$\partial U$ üzerinde $u = 0$ ile $(L - \lambda_1) u = \varphi_1$ olduğunu varsayın. $u$'yu gerçek değerli alabiliriz. $u + s \varphi_1$ fonksiyonları aynı denklemi sağlar. $s$, $z = u + s \varphi_1 \ge 0$ olan en küçük sayı olsun. O zaman $(L - \lambda_1) z = \varphi_1 \ge 0$ ve $z \ne 0$'dır. Demek ki $z$ kesin pozitiftir ve $s$ daha küçük olabilirdi.

*Madde 3.* Karmaşık bir $u \ne 0$ ve $\operatorname{Re} \lambda \le \lambda_1$ ile $Lu = \lambda u$ olsun. $\lambda = \lambda_1$ olduğunu gösteriyoruz. $u \ne 0$ olan bir noktanın yakınında, $C^2$ sınıfından $r > 0$ ve $\vartheta$ gerçek fonksiyonlarıyla $u = r e^{i \vartheta}$ yazın. Çarpım ve zincir kuralı, gerçek bir $q$ fonksiyonuyla şunu verir:
$$ e^{-i\vartheta} L(r e^{i\vartheta}) = Lr + r \, A \nabla \vartheta \cdot \nabla \vartheta + i q $$
Sol taraf $\lambda r$'dir. Demek ki gerçek kısımlar şunu verir:
$$ (L - \lambda_1) r = (\operatorname{Re} \lambda - \lambda_1) \, r - r \, A \nabla \vartheta \cdot \nabla \vartheta \le 0 \qquad \text{şu koşulla: } u \ne 0 . $$ {#eq:eei-modulus}
$u$'nun gerçek ve sanal kısmı için @lem:eei-order gereğince $|u| / \varphi_1$ oranı $U$'da sınırlıdır. $t > 0$ onun supremumu ve $z = t \varphi_1 - |u| \ge 0$ olsun.

Önce $U$'nun bir noktasında $z = 0$ olduğunu varsayın. Böyle bir noktada $u \ne 0$'dır ve onun çevresindeki bir yuvarda $(L - \lambda_1) z \ge 0$'dır. @cor:emx-positive gereğince bu yuvarda $z = 0$'dır. Demek ki $\{ z = 0 \}$ kümesi $U$'da açık ve kapalıdır ve $U$'ya eşittir. Şimdi $U$'da $r = |u| = t \varphi_1$'dir ve @eq:eei-modulus eşitsizliğinin sol tarafı $0$'dır. Sağ tarafındaki iki terim de $\le 0$'dır, dolayısıyla ikisi de $0$'dır. İkincisi $\nabla \vartheta = 0$ verir. Bu yüzden $u$, bir sabit çarpı $\varphi_1$'dir ve $\lambda = \lambda_1$'dir.

Şimdi $U$'da $z > 0$ olduğunu varsayın. O zaman $|u(x_j)| / \varphi_1(x_j) \to t$ olan $x_j \in U$'lar vardır ve bir alt diziye geçtikten sonra $x_j \to x_0 \in \partial U$'dur. $\partial U$ üzerinde $\varphi_1$'in ve $u$'nun iki kısmının gradyanları $\nu$ doğrultusundadır. Lemmanın ispatındaki gibi, oranlar $|\partial_\nu u(x_0)| / |\partial_\nu \varphi_1(x_0)|$'a yakınsar. Demek ki $|\partial_\nu u(x_0)| = t \, |\partial_\nu \varphi_1(x_0)| > 0$'dır. Bu yüzden bir $\delta > 0$ için $B_\delta(x_0) \cap U$'da $u \ne 0$'dır ve orada, $z(x_0) = 0$ olmak üzere, $(L - \lambda_1) z \ge 0$ ve $z > 0$'dır. $\partial U$'ya $x_0$'da değen bir $B \subset B_\delta(x_0) \cap U$ yuvarı seçin. $-z$ için @lem:emx-hopf lemmasının 3. durumu gereğince
$$ \liminf_{\tau \to 0^+} \frac{z(x_0 - \tau \nu)}{\tau} > 0 . $$
Ama bu limit $t \, |\partial_\nu \varphi_1(x_0)| - |\partial_\nu u(x_0)| = 0$'dır. Demek ki bu durum ortaya çıkmaz.

*Madde 4.* $u \ge 0$, $u \ne 0$ ile $Lu = \lambda u$ olsun. O zaman $\lambda$ gerçektir ve 3. madde gereğince $\lambda \ge \lambda_1$'dir. $(L - \lambda) u = 0$ olduğundan $u$ kesin pozitiftir. $s$, $z = u - s \varphi_1 \ge 0$ olan en büyük sayı olsun. Lemma gereğince vardır ve $s > 0$'dır. $(L - \lambda_1) z = (\lambda - \lambda_1) u \ge 0$'dır. $z$ kesin pozitif olsaydı $s$ daha büyük olabilirdi. Demek ki $z = 0$ ve $\lambda = \lambda_1$'dir.
:::

Pozitif elemanlı matrisler için 1. ve 2. madde Perron'un bir teoremidir ve pozitif fonksiyonları kesin pozitif fonksiyonlara götüren kompakt operatörler için Krein ve Rutman'ın bir teoremidir (@exr:eei-perron). $L$ simetrikse ve $\rho = 1$ ile @sec:eei-symmetric kısmındaki biçimdeyse $\lambda_1$ oradaki birinci özdeğerdir. $\varphi_1$ fonksiyonu @eq:eei-weak anlamında da bir özfonksiyondur. Oradaki birinci özfonksiyon tek işaretlidir (@exr:eei-simple), dolayısıyla ikisi dik değildir ve aynı özdeğere aittirler.

## Esas özdeğerin işareti

Bölüm 5, $c < 0$ olan hangi operatörler için maksimum ilkesinin geçerli olduğunu sordu. Cevap budur.

::: theorem thm:eei-maximum (Maksimum ilkesi ve esas özdeğer)
$U$ ve $L$, @thm:eei-principal teoremindeki gibi olsun. Şunlar denktir.

1. $\lambda_1(L) > 0$.
2. $\bar U$ üzerinde $C^2$ sınıfından, $\bar U$ üzerinde $w > 0$ ve $U$'da $Lw \ge 0$ olan bir $w$ fonksiyonu vardır.
3. *Maksimum ilkesi geçerlidir:* $u$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun, $U$'da $Lu \le 0$ ve $\partial U$ üzerinde $u \le 0$ olsun. O zaman $U$'da $u \le 0$'dır.
:::

::: proof
*1'den 2'ye.* @thm:eei-principal teoreminin 3. maddesi gereğince $0$ bir özdeğer değildir. @cor:esc-fredholm gereğince $U$'da $Lw = 0$ ve $\partial U$ üzerinde $w = 1$ olan bir $w \in C^{2,\gamma}(\bar U)$ vardır. $s \ge 0$, $U$'da $z = w + s \varphi_1 \ge 0$ olan en küçük sayı olsun. Vardır, çünkü $\partial U$'nun yakınında $w > 0$'dır ve $\varphi_1$'in $U$'nun kompakt alt kümeleri üzerinde pozitif bir minimumu vardır. $Lz = s \lambda_1 \varphi_1 \ge 0$'dır ve $\partial U$ üzerinde $z = 1$'dir. @cor:emx-positive gereğince $U$'da $z > 0$'dır, dolayısıyla $z$'nin $\bar U$ üzerinde pozitif bir minimumu vardır. $s > 0$ ise $s$ daha küçük olabilirdi. Demek ki $s = 0$'dır ve $\bar U$ üzerinde $w = z > 0$'dır.

*2'den 3'e.* Bu @prop:emx-supersolution önermesidir.

*3'ten 1'e.* $\lambda_1 \le 0$ ise $U$'da $L \varphi_1 = \lambda_1 \varphi_1 \le 0$ ve $\partial U$ üzerinde $\varphi_1 = 0$'dır. Ama $\varphi_1 > 0$'dır, dolayısıyla maksimum ilkesi bozulur.
:::

$c \ge 0$ için $w = 1$ fonksiyonu $\lambda_1 > 0$ olduğunu gösterir. $(0, 1)$ üzerinde $-u'' - \mu u$ için $\lambda_1 = \pi^2 - \mu$'dür ve teorem @ex:emx-threshold örneğinin $\mu < \pi^2$ sınırını verir. Bir sürüklenme yardım eder: $-u'' + 4u' - \mu u$ için maksimum ilkesi $\mu < 13.8696$ olduğu sürece geçerlidir.

$\lambda_1$'i bir denklem çözmeden nasıl bulabiliriz? Simetrik operatörler için her deneme fonksiyonu, Rayleigh bölümüyle bir üst sınır verir. Sonraki formül simetri gerektirmez ve alt sınırlar verir.

::: corollary cor:eei-min-max (Pozitif fonksiyonlarla bir formül)
$U$ ve $L$, @thm:eei-principal teoremindeki gibi olsun. O zaman
$$ \lambda_1(L) = \max_{w} \ \inf_{x \in U} \frac{Lw(x)}{w(x)} , $$ {#eq:eei-min-max}
burada $w$, $U$ üzerinde $C^2$ sınıfından ve $U$'da $w > 0$ olan fonksiyonları dolaşır. Demek ki böyle her $w$, $\lambda_1$ için bir alt sınır verir.
:::

::: proof
$w = \varphi_1$ için infimum $\lambda_1$'dir. $w > 0$, $U$ üzerinde $C^2$ sınıfından olsun ve $\lambda = \inf_U \frac{Lw}{w} > \lambda_1$ olduğunu varsayın. O zaman $(L - \lambda_1) w \ge (\lambda - \lambda_1) w > 0$'dır.

*Bir şerit.* $L - \lambda_1$ için sınırın yakınında maksimum ilkesine ihtiyacımız vardır; orada $w$, negatif olmak dışında her şeyi yapabilir. $N = \{ x \in U : \operatorname{dist}(x, \partial U) < \delta \}$ üzerinde $1 \le g \le 2$ ve $(L - \lambda_1) g \ge 0$ olan bir $\delta > 0$ ve $C^2$ sınıfından bir $g$ fonksiyonu vardır. $d$, $\partial U$'ya uzaklık olsun; $\partial U$'nun yakınında $|\nabla d| = 1$ ile $C^2$ sınıfındandır. $g = 2 - (1 - d/\delta)^2$ alın. O zaman $A \nabla d \cdot \nabla d \ge a_0$'dır ve küçük $\delta$ için
$$ (L - \lambda_1) g \ge \frac{2 a_0}{\delta^2} - \frac{C}{\delta} - C \ge 0 $$
burada $C$; $U$, $\lambda_1$ ve katsayıların sınırlarına bağlıdır.

*İddia.* $s > 0$ ve $U \setminus N$ üzerinde $sw \ge \varphi_1$ ise $U$'da $sw \ge \varphi_1$'dir. $\varepsilon > 0$ için $N$'de $u = \varphi_1 - sw - \varepsilon g$ olsun. O zaman $(L - \lambda_1) u \le 0$'dır. $N$'nin iç sınırında $u \le 0$'dır. $w > 0$ ve $\partial U$ üzerinde $\varphi_1 = 0$ olduğundan, $\eta$ küçükse, $d(x) \le \eta$ olan bütün noktalarda $u < 0$'dır. Demek ki $\{ \eta < d < \delta \}$'nın sınırında, $g$ fonksiyonuyla @prop:emx-supersolution gereğince içeride de, $u \le 0$'dır. $\eta \to 0$, sonra $\varepsilon \to 0$ alın.

*Son.* $U \setminus N$ kompakttır ve üzerinde $w > 0$'dır. İddia gereğince $U$'da $sw \ge \varphi_1$ olan bir en küçük $s$ vardır ve $s > 0$'dır. $z = sw - \varphi_1 \ge 0$ olsun. O zaman $(L - \lambda_1) z > 0$'dır. Demek ki $z \ne 0$'dır ve @cor:emx-positive gereğince $U$'da $z > 0$'dır. $U \setminus N$ kompakt kümesi üzerinde $s$'yi biraz düşürüp yine $sw \ge \varphi_1$ elde edebiliriz. İddia gereğince bu $U$'da geçerlidir ve bu, $s$'nin seçimiyle çelişir.
:::

::: example ex:eei-barta (Tek satırda bir alt sınır)
Birim diskte $-\Delta$ için $w = 1 - r^4$ olsun. O zaman $-\Delta w = 16 r^2$'dir ve infimum $0$'dır, bu da işe yaramaz. $w = 1 - r^2$ için $\inf \frac{4}{1 - r^2} = 4$'tür. Bir karışım daha iyidir: $w = (1 - r^2)(3 - r^2) = 3 - 4r^2 + r^4$ için $-\Delta w = 16 (1 - r^2)$'dir, dolayısıyla
$$ \frac{-\Delta w}{w} = \frac{16}{3 - r^2} \ge \frac{16}3 = 5.333 . $$
Gerçek değer $5.783$'tür. Fonksiyon bir tahmin değildi: $-\Delta w$, ilk deneme fonksiyonu $1 - r^2$'nin $16$ katıdır. $L$'nin tersiyle bir adım sınırı iyileştirdi ve @sec:eei-computing bunu bir algoritmaya dönüştürür.
:::

::: check chk:eei-principal
1. @ex:eei-drift örneğinde $b = -4$ için $\lambda_1$'i bulun. Neden $b = 4$ için olanla aynıdır?
2. 1\. maddenin ispatı $M$'nin sonlu olduğunu nerede kullanır?
3. $L$'ye bir $\beta$ sabiti ekliyoruz. $\lambda_1$ ve $\varphi_1$ nasıl değişir?
4. $\lambda_1(L) > 0$ olsun. Her $f \in C^{0,\gamma}(\bar U)$ için $\partial U$ üzerinde $u = 0$ ile $Lu = f$'nin tek bir çözümü olduğunu ve $f \ge 0$'ın $u \ge 0$ verdiğini gösterin.
5. $w$ işaret değiştirebilirse ve infimum $w \ne 0$ olan noktaları dolaşırsa @cor:eei-min-max doğru kalır mı?
:::
