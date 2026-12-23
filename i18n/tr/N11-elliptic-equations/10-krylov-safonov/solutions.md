---
title: "Çözümler"
source: content/N11-elliptic-equations/10-krylov-safonov/solutions.md
source_hash: "7bf7839d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:eks-opening
1. Her $b > 0$ için. $b = 1$ için $\gamma = 1 - \frac12 = \frac12$ ve $p < \frac{2}{3/2} = \frac43$ elde ederiz.
2. Karşılaştırma ilkesi $U$'da $C^2$ sınıfından fonksiyonlar hakkındadır ve denklem her noktada sağlanmalıdır. $0$'da $|x|^\gamma$ fonksiyonu türevlenebilir değildir. $B_1 \setminus \{ 0 \}$'da ilke uygulanır, ama orada sınırın ek bir noktası, $u = -1$ olan $0$ noktası vardır.
3. Yalnızca $b = 0$ için. $b \ne 0$ için $A(x)$'in iki eksen boyunca limitleri farklıdır.
:::

::: answer chk:eks-abp
1. $|x|^2$ için küme boştur: bir değme noktasında Hesse matrisi $\le 0$ olurdu, oysa $2I$'dır. $x_1$ için $B_1$'dir, çünkü grafiğin kendisi bir düzlemdir.
2. Başta: $u > m \ge 0$ olan yerde $cu$ terimi $\ge 0$'dır ve onu atabiliriz.
3. $-u$ fonksiyonu $-A : D^2 (-u) + c(-u) \le -f \le f_-$'yi sağlar. Demek ki
$$ \min_{\bar U} u \ge - \max_{\partial U} u_- - C_n \, \frac{d}{a_0} \, \lVert f_- \rVert_{L^n(U)} . $$
4. $\max u \le C_n \, \frac{d}{a_0} \, |E|^{1/n}$.
:::

::: answer chk:eks-strong
1. Her $p \ge 2$ için. $p = 1.5$ için @eq:eks-uniform-sup sınırı işlemez, çünkü maksimum ilkesi $U$ içinde $u \in W^{2,2}$ olmasını gerektirir. @eq:eks-uniform-global kestirimi yine de doğrudur.
2. @prop:eks-abp-drift önermesini $f = 0$ ile $u$'ya ve $-u$'ya uygulayın. Bu, $\max u \le \max_{\partial U} g_+$ ve $\max (-u) \le \max_{\partial U} g_-$ verir.
3. $u \in W^{2,p}(U)$ ve yalnızca sürekli olan bir $A$ için $\operatorname{div}(A \nabla u)$ bir fonksiyon olmayabilir. Demek ki bu operatör $X$'i $L^p(U)$'ya göndermez.
:::

::: answer chk:eks-measure
1. $x_0 \le y$ olsun; öteki durum simetriktir. $[-2, y]$ üzerinde grafik, $(-2, 0)$'dan $(y, u(y))$'ye giden doğru parçasının üstünde kalır. Demek ki $1 \ge u(x_0) \ge \frac{x_0 + 2}{y + 2} \, u(y)$ ve $u(y) \le \frac{y + 2}{x_0 + 2} \le \frac{3.5}{0.5} = 7$'dir.
2. $\varphi$ sınırlı değildir ve $0$'da $C^2$ sınıfından değildir. Bir $M$ yoktur ve $w = \varphi - u$'nun maksimumu olan $\infty$'a $0$'da ulaşıldığı halde $0$'da $-A : D^2 \varphi \to -\infty$ olur. Demek ki maksimum ilkesi $w$'ye uygulanmaz.
3. Evet. İspat, yeni $C_*$ sabitiyle $\frac12 \le C_* C_\varphi \, |\{ u < M \} \cap Q_1|^{1/p}$ verir. Demek ki $\varepsilon_0$ ve $\mu$ başka pozitif sayılardır ve $f_-$'nin normu $L^p$'ninkidir. Önemli olan yalnızca, sınırdaki integralin $w > 0$ olan küme üzerinden alınmasıdır.
:::

::: answer chk:eks-covering
1. $|E \cap Q| > \frac12 |Q|$ olan dyadik aralıklar $[0, \frac14]$ ve onun içindekilerin hepsidir. $[0, \frac12]$ aralığında oran tam yarımdır. Öncüller $[0, \frac12]$ ve daha küçükleridir, dolayısıyla $G = [0, \frac12]$'dir. Burada $|E| = \frac12 |G|$'dir.
2. Ölçeklenmiş $v$ fonksiyonu, matrisi $A(y_0 + 2^{-i} y)$ olan bir denklemi çözer. Bu, her küp için başka bir matristir.
3. $N = 0$'dır, dolayısıyla her $t > 0$ için $|\{ u > t \} \cap Q_1| = 0$'dır. $u$ sürekli olduğundan $Q_1$'de $u = 0$'dır.
:::

::: answer chk:eks-harnack
1. Azalma, bir ölçek değişikliğinden sonra $\nu h - u$'nun bir katı olan $v$ için kullanılır. Bu fonksiyon @thm:eks-weak-harnack teoreminin varsayımını ancak $-A : D^2 u \le f$ olduğunu da biliyorsak sağlar.
2. $\theta = \max(\frac{8}{10}, \frac34) = 0.8$ ve $\gamma = \log_2 1.25 = 0.322$.
3. Her $R$ için $\sup_{B_R} u \le C \inf_{B_R} u \le C u(0) = 0$'dır.
:::

::: answer chk:eks-nonlinear
1. Birincisi $a_0 = a_1 = 1$ ile. İkincisi $a_0 = \frac12$ ve $a_1 = \frac32$ ile, çünkü $F_{ij}(N) = (1 + \frac12 \cos(\operatorname{tr} N)) \, \delta_{ij}$'dir. Üçüncüsü değildir: $n \ge 2$ için $N = 0$'da bütün $F_{ij}$'ler $0$'dır.
2. $5 \cdot 3 + 1 \cdot (-1) = 14$.
3. @eq:eks-difference gereğince $w = u - v$, $U$'da, sınırları $a_0$ ve $a_1$ olan ölçülebilir bir $A$ ile $A : D^2 w = 0$'ı sağlar ve $\partial U$ üzerinde $w = 0$'dır. @cor:eks-uniqueness gereğince $w = 0$'dır.
:::

::: answer chk:eks-computing
1. $a_{12} = -1$'dir, dolayısıyla ağırlıklar $1$, $2$, $0$ ve $1$'dir.
2. Her $\kappa \ge 1$ için: $a_{11} = a_{22} = \frac{\kappa + 1}{2}$, $a_{12} = \frac{\kappa - 1}{2}$'den büyüktür.
3. $0$'dır, çünkü bütün dördüncü türevler $0$'dır.
4. $E$, $\beta(0) = \max u$ sabitidir; burada maksimum verilen bütün noktalar üzerindendir. Sayı, iç noktalar üzerindeki maksimum sınır noktaları üzerindeki maksimumdan büyükse $1$, değilse $0$'dır.
:::

## Alıştırmaların çözümleri

::: solution exr:eks-four-dimensions
$\gamma = 1 - \frac36 = \frac12$ ve $p < \frac{4}{3/2} = \frac83$'tür. Genel olarak sınır $\frac{4(1 + b)}{4 + b}$'dir. Ancak ve ancak $4 + 4b > 12 + 3b$, yani $b > 8$ ise $3$'ten büyüktür.
:::

::: solution exr:eks-cosine
$u$ çift fonksiyondur, dolayısıyla $y \ge 0$'a bakın. $y > \frac\pi2$ için $u'' > 0$'dır ve $y$ bir değme noktası değildir. $0 \le y \le \frac\pi2$ için $l$, $y$'deki teğet olsun. $[-\frac\pi2, \frac\pi2]$ üzerinde fonksiyon içbükeydir, dolayısıyla $u \le l$'dir. $[\frac\pi2, 3]$ üzerinde dışbükeydir, dolayısıyla $u - l$ bir uçta en büyüktür. Demek ki sağ yanda her şey $3$ ucuna bağlıdır. Koşul şudur:
$$ q(y) = \cos y - (3 - y) \sin y - \cos 3 \ge 0 . $$
Sol yanda $x \le -\frac\pi2$ için $l \ge u(y) \ge 0 \ge u$ geçerlidir, çünkü $l$ azalır. $y < \frac\pi2$ için $q'(y) = -(3 - y) \cos y < 0$, $q(0) > 0$ ve $q(\frac\pi2) < 0$'dır. Demek ki yalnız bir $y_*$ sıfırı vardır ve bir hesap makinesi $q(0.87) = 0.007$ ve $q(0.875) = -0.00004$ verir. Temas kümesi, $y_* = 0.87$ ile $[-y_*, y_*]$'dır.

Değme noktalarındaki $-\sin y$ eğimleri $[-0.77, 0.77]$'yi doldurur. Burada $m = 0$, $M = 1$ ve $d = 6$'dır, dolayısıyla @eq:eks-slopes yalnızca $(-\frac16, \frac16)$'yı vadeder.
:::

::: solution exr:eks-means
1. $M$'nin $\lambda_i \ge 0$ özdeğerlerinin çarpımı $\det M$, toplamı $\operatorname{tr} M$'dir. Demek ki bu, ortalamalar eşitsizliğidir. Taraflar ancak ve ancak bütün $\lambda_i$'ler eşitse, yani $M = \lambda I$ ise eşittir.
2. $A = (\det M)^{1/n} M^{-1}$ için $\det A = 1$ ve $\operatorname{tr}(AM) = n (\det M)^{1/n}$'dir. Her $M > 0$ için @eq:eks-det-trace içinde eşitlik veren bir $A$ vardır. Demek ki $M > 0$ için $n (\det M)^{1/n} = \min \{ \operatorname{tr}(AM) : A > 0, \ \det A = 1 \}$'dir.
:::

::: solution exr:eks-classify
1 ve 4 denklemleri ikinci türevlerde doğrusaldır. Bunlar tam doğrusal olmayan denklem değildir.

Denklem 2 tam doğrusal olmayandır. $I$ ve $\operatorname{diag}(2, 1)$ matrisleriyle Bellman operatörüdür. $C^1$ sınıfından değildir, ama farklar için eşitsizlik $a_0 = 1$ ve $a_1 = 2$ ile geçerlidir.

Denklem 3, $\det D^2 u = 1$'dir. Tam doğrusal olmayandır ve dışbükey $u$ için eliptiktir. Düzgün bir sınır yoktur: $N = \operatorname{diag}(s, \frac1s)$'de $F_{ij}$'lerin matrisi $\operatorname{diag}(\frac1s, s)$'dir.
:::

::: solution exr:eks-nonuniqueness
1. $1 + b > 0$ olduğundan $\gamma < 1$'dir ve $\gamma > 0$ ancak ve ancak $1 + b > n - 1$ ise doğrudur. $e = \frac{x}{|x|}$ ile $A e = (1 + b) e$ ve $\xi \perp e$ için $A \xi = \xi$ elde ederiz.
2. $\nabla |x|^\gamma = \gamma |x|^{\gamma - 2} x$'tir ve ikinci türevler $\gamma |x|^{\gamma - 2} \big( I + (\gamma - 2) \, e \otimes e \big)$ matrisini oluşturur. Bunun $e$ için $\gamma (\gamma - 1) |x|^{\gamma - 2}$ özdeğeri, $\xi \perp e$ için $\gamma |x|^{\gamma - 2}$ özdeğeri vardır. $A$ ile iz, $(1 + b)$ çarpı birincisi artı $n - 1$ çarpı ikincisidir.
3. $(2 - \gamma) p < n$ olsun. O zaman $(1 - \gamma) p < n$ de olur ve $a = -\gamma$ ile @prop:esb-powers, yukarıdaki gradyanla $|x|^\gamma \in W^{1,p}(B_1)$ verir. $v = \gamma |x|^{\gamma - 2} x_i$ olsun. $0$'dan uzakta pürüzsüzdür, $|v| \le |x|^{\gamma - 1}$ ve $|\nabla v| \le C |x|^{\gamma - 2}$'dir ve son fonksiyon $L^p(B_1)$'dedir. $\chi \in C_c^\infty(B_1)$ için $B_1 \setminus B_r$'de kısmi integrasyon yapın. Sınır terimi en çok $C r^{n-1} r^{\gamma - 1}$'dir ve $n - 2 + \gamma > 0$ olduğundan $0$'a yakınsar. Demek ki $0$'dan uzaktaki türevler, $v$'nin $B_1$'deki zayıf türevleridir. Tersine, zayıf bir ikinci türev $0$'dan uzakta klasik olanla uyuşur. Matrisin normu, $c = \gamma (1 - \gamma) > 0$ ile $\ge c \, |x|^{\gamma - 2}$'dir ve bu, $(2 - \gamma) p \ge n$ için $L^p(B_1)$'de değildir.
:::

::: solution exr:eks-one-dimension
1. $M = \max u - m > 0$ ve $u(x_0) = m + M$ olsun. $(\alpha, \beta)$, $x_0$'ın çevresinde $u > m$ olan en büyük aralık olsun. O zaman $u(\alpha) = u(\beta) = m$'dir. Ortalama değer teoremi gereğince $u'(\xi_1) = \frac{M}{x_0 - \alpha}$ ve $u'(\xi_2) = -\frac{M}{\beta - x_0}$ olan $\xi_1 \in (\alpha, x_0)$ ve $\xi_2 \in (x_0, \beta)$ vardır. Demek ki
$$ \frac{4M}{d} \le \frac{M}{x_0 - \alpha} + \frac{M}{\beta - x_0} = \int_{\xi_1}^{\xi_2} (-u'') \, dx \le \frac{1}{a_0} \int_{\{ u > m \}} f_+ \, dx . $$
Birinci eşitsizlik, $\frac1s + \frac1t \ge \frac{4}{s + t}$ ve $\beta - \alpha \le d$ olduğu için geçerlidir. Sonuncusunda $-u'' \le \frac{f}{a} \le \frac{f_+}{a_0}$ olduğunu kullandık.
2. $a = a_0$ olsun. $\frac d2$ üzerinde yüksekliği $1$ ve eğimleri $\pm \frac2d$ olan bir şapka alın ve tepeyi, uzunluğu $\varepsilon$ olan bir aralıkta, $u'$ sürekli ve parçalı doğrusal olacak biçimde yuvarlatın. O zaman $\int (-a_0 u'') \, dx = \frac{4 a_0}{d}$ ve $\max u \ge 1 - \frac{\varepsilon}{d}$'dir. $\varepsilon \to 0$ ile daha küçük hiçbir sabit olanaklı değildir.
3. $C_1 \frac{d}{a_0} = \frac{d}{2 a_0}$, yani iki katı.
:::

::: solution exr:eks-small-volume
Denklem hemen her yerde şunu verir:
$$ -A : D^2 u + b \cdot \nabla u + c_+ u = Lu + c_- u \le c_- u_+ . $$
Soldaki operatörün sıfırıncı katsayısı $\ge 0$'dır. $m = 0$ ile @prop:eks-abp-drift şunu verir:
$$ \max_{\bar U} u_+ \le C d \, \lVert c_- u_+ \rVert_{L^n(U)} \le \Big( C d \, |U|^{1/n} \sup_U c_- \Big) \max_{\bar U} u_+ . $$
Parantezdeki sayı $1$'den küçüktür. Demek ki $\max u_+ = 0$'dır.
:::

::: solution exr:eks-approximation
1. $D^2 v = -2 \kappa I$ ve $\operatorname{tr} A = n + b$'dir. Demek ki $\kappa = \frac{1}{2(n + b)}$'dir.
2. $A_k$ pürüzsüzdür ve özdeğerleri $1$ ile $1 + b$ arasındadır. Demek ki $u_k$, @thm:eks-solvability gereğince, örneğin $W^{2,2n}(B_1)$'de, vardır. $w = u_k - v$ farkı şunu sağlar:
$$ -A_k : D^2 w = 1 - \frac{\operatorname{tr} A_k}{n + b} = \frac{b \, (1 - \psi(k |x|))}{n + b} . $$
Bu, $0$ ile $1$ arasındadır ve $|x| \ge \frac1k$ için $0$'dır. $w$ ve $-w$ için, $d = 2$ ve $a_0 = 1$ ile, @thm:eks-abp gereğince
$$ \max |u_k - v| \le 2 \, C_n \, |B_{1/k}|^{1/n} = 2 \, C_n \, \omega_n^{1/n} \, \frac1k = \frac{2}{nk} . $$
3. $W^{2,n}(B_1)$'de olan biricik seçimi, $t = 0$'ı seçer. Denklemdeki hatanın büyüklüğü, ölçüsü küçük olan bir küme üzerinde $1$ mertebesindedir. $L^n$'de küçüktür ve bu norm çözümü, bütün $k$'ler için aynı olan bir sabitle denetler. $|x|^\gamma$ için denklemdeki hata, @ex:eks-power-holder örneğinin gösterdiği gibi, $L^n$'de küçük değildir.
:::

::: solution exr:eks-line
1. $|E| = \frac38 \le \frac12$'dir. $E$, $[0, \frac12]$ aralığının $\frac12$'sini, $[\frac12, 1]$'in $\frac14$'ünü ve $[\frac12, \frac34]$'ün $\frac12$'sini doldurur. Bunların hiçbiri yarıdan çok dolu değildir. Dolu olanların en büyükleri $[0, \frac14]$ ve $[\frac12, \frac58]$'dir; öncülleri $[0, \frac12]$ ve $[\frac12, \frac34]$'tür. $E$'deki daha küçük dyadik aralıkların öncülleri bu kümelerin içindedir. Demek ki $G = [0, \frac34]$ ve $|E| = \frac38 = \frac12 |G|$'dir. Eşitlik vardır.
2. $E = G = [0, 1]$ olsun. $G$ her şey olduğundan öncüller üzerindeki koşul sağlanır, ama $|E| = 1 > \frac12 |G|$'dir.
:::

::: solution exr:eks-liouville
1. $x$ ve $y$'yi sabit tutun ve $R > |x| + |y|$ olsun. $x_0 = 0$ ve $f = 0$ ile @thm:eks-holder gereğince
$$ |u(x) - u(y)| \le C \, \Big( \frac{|x - y|}{R} \Big)^\gamma K \, (1 + 2R)^\beta \to 0 \qquad (R \to \infty) . $$
2. $m = \inf u$ olsun. $u - m$ fonksiyonu $\ge 0$ olan bir çözümdür. @thm:eks-harnack gereğince
$$ \sup_{B_R} (u - m) \le C \inf_{B_R} (u - m) . $$
Sağ taraf $R \to \infty$ iken $0$'a yakınsar ve sol taraf $R$ ile artar. Demek ki $u = m$'dir.
:::

::: solution exr:eks-flat-boundary
1. $v \in W^{1,n}(B_2^+)$ olsun. $\chi \in C_c^\infty(B_2)$ için $B_2^+$'da $\chi_\pm = \chi \pm \chi \circ S$ olsun. İki olguya ihtiyacımız vardır.

   *Çift fonksiyon olarak genişletme.* Düzlemin altında $\tilde v = v \circ S$ için $\int_{B_2} \tilde v \, \partial_n \chi \, dx = \int_{B_2^+} v \, \partial_n \chi_- \, dx$'tir. Düz yüz üzerinde $\chi_- = 0$ olduğundan bir sınır terimi olmadan kısmi integrasyon yapabiliriz. $i < n$ için $\int_{B_2} \tilde v \, \partial_i \chi \, dx = \int_{B_2^+} v \, \partial_i \chi_+ \, dx$'tir ve $\partial_i$ teğetseldir, dolayısıyla sınır terimi yoktur. Demek ki $\tilde v \in W^{1,n}(B_2)$'dir.

   *Tek fonksiyon olarak genişletme.* $v$'nin düz yüz üzerindeki izi $0$ ise aynısı, düzlemin altında $\tilde v = -v \circ S$ için de işler, çünkü sınır terimleri $v$'yi içerir.

   Şimdi $u$'nun izi $0$'dır. Demek ki $\tilde u \in W^{1,n}(B_2)$'dir; burada $i < n$ için $\partial_i \tilde u$, $\partial_i u$'nun tek fonksiyon olarak genişletilmişi, $\partial_n \tilde u$ ise $\partial_n u$'nun çift fonksiyon olarak genişletilmişidir. $i < n$ için $\partial_i u$'nun da izi $0$'dır. Gerçekten de $\chi \in C_c^\infty(B_2)$ için
$$ \int_{B_2^+} \partial_i u \, \partial_n \chi \, dx = -\int_{B_2^+} u \, \partial_{in} \chi \, dx = \int_{B_2^+} \partial_n u \, \partial_i \chi \, dx = -\int_{B_2^+} \partial_{in} u \, \chi \, dx , $$
ve @cor:esb-green gereğince birinci ve sonuncu integralin farkı, $\partial_i u \, \chi$'nin düz yüz üzerindeki integralidir. Demek ki $\tilde u$'nun bütün birinci türevleri $W^{1,n}(B_2)$'dedir.
2. Düzlemin altında $D^2 \tilde u(x) = -S \, D^2 u(Sx) \, S$'dir. Demek ki $x_n < 0$ için $\tilde A(x) = S A(Sx) S$ ve $\tilde f(x) = -f(Sx)$ ile $-\tilde A : D^2 \tilde u = \tilde f$'dir. $S$ ortogonaldir, dolayısıyla $\tilde A(x)$'in özdeğerleri $A(Sx)$'inkilerdir.
3. @thm:eks-holder, $B_2$'de $\tilde u$ için geçerlidir. $\sup_{B_2} |\tilde u| = \sup_{B_2^+} |u|$ ve $\lVert \tilde f \rVert_{L^n(B_2)} \le 2 \lVert f \rVert_{L^n(B_2^+)}$'dir.
4. Genel olarak hayır. $i < n$ olan $a_{in}$ elemanları düzlemde işaret değiştirir. Orada yalnızca düzlem üzerinde $0$ iseler süreklidirler. Schauder kestirimleri Hölder sürekli katsayılar gerektirir, dolayısıyla orada yansıtma yalnızca $I$ gibi özel matrisler için iyidir. Bu bölümde katsayıların bir sıçraması zarar vermez.
:::

::: solution exr:eks-drift
1. Bir değme noktasında $-D^2 u \ge 0$'dır, dolayısıyla $-A : D^2 u \ge 0$'dır. $u > m$ olan yerde $cu \ge 0$ olduğundan $-A : D^2 u \le f_+ + |b| \, |\nabla u|$'dur. $(s + t)^n \le 2^{n-1} (s^n + t^n)$ ile
$$ (-A : D^2 u)^n \le 2^{n-1} \Big( \frac{f_+^n}{\mu^n} \, \mu^n + |b|^n \, |\nabla u|^n \Big) , $$
olur ve $\mu^n$ ile $|\nabla u|^n$'nin yerine bunların toplamını koyarız.
2. $E$ bu noktaların kümesi olsun. @eq:eks-slopes, @eq:eks-area, @eq:eks-det-trace ve 1. madde gereğince
$$ \int_{B_{M/d}} g(p) \, dp \le \int_E g(\nabla u) \, \Big( \frac{-A : D^2 u}{n a_0} \Big)^n dx \le \frac{2^{n-1}}{(n a_0)^n} \int_U \Big( \frac{f_+^n}{\mu^n} + |b|^n \Big) dx \le K . $$
Kutupsal koordinatlarda, $R = \frac Md$ ile, sol taraf şudur:
$$ n \omega_n \int_0^R \frac{r^{n-1}}{r^n + \mu^n} \, dr = \omega_n \log \Big( 1 + \frac{R^n}{\mu^n} \Big) . $$
$M$ için çözün. $f_+ \ne 0$ ise $\mu = \lVert f_+ \rVert_{L^n(U)}$ alın. $f_+ = 0$ ise $\mu \to 0$ alın.
3. $\delta$, $V$ ve $u_\varepsilon$'u @thm:eks-abp teoreminin ispatından alın. $E_\varepsilon$ kümesi üzerinde
$$ -A : D^2 u_\varepsilon + b \cdot \nabla u_\varepsilon \le f_+ + h_\varepsilon , \qquad h_\varepsilon = \sqrt n \, a_1 \, |D^2 u - D^2 u_\varepsilon| + |b| \, |\nabla u - \nabla u_\varepsilon| . $$
Madde 1 ve 2, $f_+$'nın yerine $f_+ + h_\varepsilon$ konarak, $V$'de $u_\varepsilon$ için geçerlidir. Demek ki, yalnızca $n$, $a_0$ ve $\lVert b \rVert_{L^n(U)}$'ya bağlı bir $C$ ile,
$$ M - 3 \delta \le C d \, \big( \lVert f_+ \rVert_{L^n(U)} + \lVert h_\varepsilon \rVert_{L^n(V)} \big) , $$
$b$ sınırlı olduğundan ve $W^{2,n}(V)$'de $u_\varepsilon \to u$ olduğundan son norm $0$'a yakınsar. Bu adım için $b$'nin sınırına ihtiyacımız vardır. Sabit onu içermez.
:::

::: solution exr:eks-c1-proof
1. $\rho_0 = \frac{t - s}{4}$ olsun; o zaman $z \in B_s$ için $B_{2 \rho_0}(z) \subset B_{t'}$'dür. Küçük $|h|$ için $w_h$ fonksiyonu $\bar B_{t'}$ üzerinde $C^2$ sınıfındandır. @eq:eks-difference gereğince, $a_0$ ve $a_1$ sınırlarıyla $A_h : D^2 w_h = 0$'ı çözer. $B_{2 \rho_0}(z)$'de @thm:eks-holder şunu verir:
$$ |w_h(z) - w_h(y)| \le C \, \Big( \frac{|z - y|}{\rho_0} \Big)^\gamma \sup_{B_{t'}} |w_h| \qquad \text{şunun için: } y \in B_{\rho_0}(z) . $$
$|y - z| \ge \rho_0$ olan $y, z \in B_s$ için aynısı $C = 2$ ile doğrudur. $h \to 0$ alın. O zaman $\bar B_{t'}$ üzerinde düzgün olarak $w_h \to \nabla u \cdot e$'dir, çünkü $u \in C^2(B_1)$'dir. Verilen $y$ ve $z$ için $e$ olarak $\nabla u(z) - \nabla u(y)$'nin yönünü alın.
2. $e$, $\nabla u(y)$'nin yönü olsun. Ortalama değer teoremi gereğince $y$'den $y + \rho e$'ye giden doğru parçası üzerinde $\nabla u(\xi) \cdot e = \frac1\rho (u(y + \rho e) - u(y)) \le \frac2\rho S$ olan bir $\xi$ noktası vardır. İki nokta da $B_t$'dedir. Demek ki $|\nabla u(y)| = \nabla u(y) \cdot e \le \nabla u(\xi) \cdot e + \rho^\gamma [\nabla u]_t$'dir.
3. Bunlar birlikte, $\rho = \eta (t - s)$ ve $\eta \le \frac14$ ile, şunu verir:
$$ [\nabla u]_s \le C \eta^\gamma \, [\nabla u]_t + \frac{2C}{\eta} \, (t - s)^{-1-\gamma} \, S . $$
$\eta$'yı $C \eta^\gamma \le \frac12$ olacak biçimde seçin. $s \mapsto [\nabla u]_s$ fonksiyonu $[\frac12, \frac34]$ üzerinde sınırlıdır, çünkü $\nabla u$, $\bar B_{3/4}$ üzerinde Lipschitz süreklidir. $1 + \gamma$ üssüyle @lem:esc-absorb $[\nabla u]_{1/2} \le C S$ verir.
4. $y \in B_{1/2}$ olsun ve $e$, 2. maddedeki gibi olsun. $0$'dan $\frac14 e$'ye giden doğru parçası üzerinde $\nabla u(\xi) \cdot e = 4 \, (u(\frac14 e) - u(0)) \le 8S$ olan bir $\xi$ vardır. $|y - \xi| < 1$ olduğundan $|\nabla u(y)| \le 8S + [\nabla u]_{1/2}$'dir.
:::

::: solution exr:eks-plane
1. $\Delta w - \theta A : D^2 w = (I - \theta A) : D^2 w$'dir ve Cauchy-Schwarz gereğince en çok $|I - \theta A| \, |D^2 w|$'dir. $A$'nın $\lambda$ ve $\kappa$ özdeğerleriyle
$$ |I - \theta A|^2 = 2 - 2 \theta \operatorname{tr} A + \theta^2 |A|^2 = 2 - \frac{(\operatorname{tr} A)^2}{|A|^2} = \frac{(\lambda - \kappa)^2}{\lambda^2 + \kappa^2} = 1 - \frac{2}{\frac\lambda\kappa + \frac\kappa\lambda} . $$
Bu, en büyük oran olan $\frac{a_1}{a_0}$ için en büyüktür ve orada $q^2$'dir.
2. $f = -\Delta w$ ile $w$ fonksiyonu için @eq:edq-convex gereğince
$$ \lVert D^2 w \rVert \le \lVert \Delta w \rVert \le \lVert \theta A : D^2 w \rVert + q \, \lVert D^2 w \rVert . $$
3. $X = H^2(U) \cap H_0^1(U)$ olsun. Aynı teorem ve Poincaré eşitsizliği gereğince $\lVert D^2 w \rVert$, $X$ üzerinde $H^2(U)$'nun normuna denk bir normdur, dolayısıyla $X$ onunla tamdır. $w \in X$ için $Tw = u \in X$, $-\Delta u = \theta f + \theta A : D^2 w - \Delta w$'nin çözümü olsun. $\theta$ sınırlı olduğundan sağ taraf $L^2(U)$'dadır. $w_1, w_2 \in X$ için
$$ \lVert D^2 (Tw_1 - Tw_2) \rVert \le \lVert (\theta A - I) : D^2 (w_1 - w_2) \rVert \le q \, \lVert D^2 (w_1 - w_2) \rVert . $$
Demek ki $T$ bir büzülme dönüşümüdür ve yalnız bir sabit noktası vardır. $Tu = u$ denklemi $\theta f + \theta A : D^2 u = 0$ der ve $\theta > 0$'dır.
4. Burada $\operatorname{tr} A = 3 + b$ ve $|A|^2 = 2 + (1 + b)^2$'dir. Koşul $(3 + b)^2 > 2 \, \big( 2 + (1 + b)^2 \big)$, yani $b^2 - 2b - 3 < 0$ ya da $b < 3$'tür. Fonksiyon $2 < \frac{3(1 + b)}{3 + b}$, yani $b > 3$ ise $W^{2,2}(B_1)$'dedir. Demek ki bu ailede Cordes koşulu keskindir: $b = 3$'ün altında $H^2 \cap H_0^1$'de teklik vardır, üstünde ise yoktur.
:::

::: solution exr:eks-hitting
1. Bir $x_0 \in Q_3$ için $w(x_0) < \frac1M$ olduğunu varsayın. O zaman $x_0 \notin F$'dir. @lem:eks-barrier lemmasındaki $\varphi$ ile, açık $B \setminus F$ kümesinde $W = \varphi - M w$ olsun. $\partial B$ üzerinde $W = \varphi \le 0$ ve $F$ üzerinde $W = \varphi - M \le 0$'dır. Ama $W(x_0) > 2 - 1 = 1$'dir. @lem:eks-measure lemmasının ispatındaki gibi @thm:eks-abp şunu verir:
$$ 1 \le C_* C_\varphi \, |Q_1 \setminus F|^{1/n} . $$
Demek ki $|Q_1 \setminus F| \ge (C_* C_\varphi)^{-n} \ge \mu$ ve $|F| \le 1 - \mu$'dür.
2. Madde 1'in daha genel bir biçimi vardır. $v \ge 0$, $Q_{4 \sqrt n}$ üzerinde sürekli olsun, $F'$ kapalı olsun, $F'$ üzerinde $v \ge M$ olsun ve $v$, $F'$'nün dışında $a_0$ ve $a_1$ sınırlarıyla bir $A' : D^2 v = 0$ denklemini çözsün. $\min_{Q_3} v \le 1$ ise $|\{ v < M \} \cap Q_1| \ge \mu$'dür. İspat, $B \setminus F'$'de $W = \varphi - v$ için lemmanınkidir: $W > 0$ olan yerde $v < \varphi \le M$'dir.

   $Q_{4 \sqrt n}$ küpü $\bar B_{2n}$'nin içindedir. $\lambda \ge 1$, $\lambda \min_{Q_3} w \le 1$ ile verilsin. $M^k \le \lambda$ olan her $k \ge 1$ için $|\{ \lambda w > M^k \} \cap Q_1| \le (1 - \mu)^k$ olduğunu gösteririz. @eq:eks-induction eşitsizliğinin ispatı değişmeden işler: $v(y) = M^{-(k-1)} \lambda w(y_0 + 2^{-i} y)$ fonksiyonu $F$'ye ait olan noktalarda $M^{-(k-1)} \lambda \ge M$'ye eşittir. $M^k < \lambda$ ise $F$, $\{ \lambda w > M^k \}$'nin bir parçasıdır, dolayısıyla $\eta \le (1 - \mu)^k$'dir.

   Bu, $k$'yi sınırlar, dolayısıyla $\lambda$'yı sınırlar. Özel olarak $\min_{Q_3} w > 0$'dır, çünkü $w(x) = 0$ olsaydı her $\lambda$'ya izin verilirdi. $\min_{Q_3} w = 1$ ise gösterilecek bir şey yoktur. Değilse $\lambda = (\min_{Q_3} w)^{-1}$'i ve $M^k < \lambda$ olan en büyük $k \ge 0$'ı alın. O zaman $\lambda \le M^{k+1}$ ve $k \le \frac{\log \eta}{\log(1 - \mu)}$'dür. @thm:eks-weak-harnack teoreminin ispatındaki $\varepsilon$ ile
$$ \min_{Q_3} w \ge \frac{1}{M^{k+1}} \ge \frac{1}{M} \, \eta^{1/\varepsilon} = c . $$
3. $\{ u \ge \frac12 \}$ ve $\{ u \le \frac12 \}$ kümelerinden birinin $Q_1$'deki ölçüsü en az $\frac12$'dir. Birinci durumda $R = 1$, $f = 0$ ve her $t < \frac12$ için @eq:eks-decay, $N = \min_{Q_3} u$ ile $\frac12 \le C \, (N / t)^\varepsilon$ verir. $t \to \frac12$ için bu, $Q_3$ üzerinde $u \ge c = \frac12 (2C)^{-1/\varepsilon}$'dur. İkinci durumda $1 - u$'yu kullanın ve $Q_3$ üzerinde $u \le 1 - c$ elde edin. Demek ki iki durumda da $Q_3$ üzerindeki salınım en çok $1 - c$'dir. Bu, Harnack eşitsizliği olmadan @eq:eks-osc eşitsizliğidir ve yalnızca ölçüsü pozitif olan kümeler için bir alt sınır gerektirir. Yollar diliyle: $Q_3$'ün her noktasından, $Q_1$'in yarısını dolduran bir kümeye, küçük olmayan bir olasılıkla uğranır.
:::

::: solution exr:eks-two-limits
1. @thm:eks-abp gereğince her $k$ için $|u_k| \le \max_{\partial U} |g| + C_n \frac{d}{a_0} \lVert f \rVert_{L^n(U)}$'dur. @thm:eks-holder gereğince $u_k$'lerin her kompakt alt küme üzerinde ortak bir Hölder sınırı vardır. Arzelà ve Ascoli teoremi ve bir köşegen dizisi iddiayı verir.
2. Hemen her yerde $-A_k : D^2 (u - u_k) = (A - A_k) : D^2 u$'dur. Sağ taraf hemen her yerde $0$'a yakınsar ve en çok $2 \sqrt n \, a_1 |D^2 u| \in L^n(U)$'dur. Baskın yakınsaklık gereğince $L^n(U)$'da $0$'a yakınsar. $u - u_k$ fonksiyonu $\bar U$ üzerinde süreklidir ve $\partial U$ üzerinde $0$'dır. Demek ki @thm:eks-abp şunu verir:
$$ \max_{\bar U} |u - u_k| \le C_n \, \frac{d}{a_0} \, \lVert (A - A_k) : D^2 u \rVert_{L^n(U)} \to 0 . $$
3. Bu $A$ ve bu veriler için $W^{2,n}(U)$'da bir çözüm yoktur. Olsaydı iki limit de ona eşit olurdu. Demek ki teklik üzerine teoreme dokunulmaz, ama $W^{2,n}(U)$'da varlık bozulur. Düzlemdeki dışbükey bir $U$ için @exr:eks-plane alıştırmasının 3. maddesi, her $A$ için $-A : D^2 v = f + A : D^2 g$'nin bir $v \in W^{2,2}(U) \cap H_0^1(U)$ çözümünü verir ve $u = v + g$'dir. 2. madde gereğince bütün limitler uyuşur.
:::

::: solution exr:eks-compute
Matrisler `Field` fonksiyonundan gelir ve `Oscillation` bir diskteki en büyük ve en küçük değeri alır:

```go file=examples/N11/nondivergence/nondivergence.go region=field
// Field returns a matrix for each point: the eigenvalues are lo and hi, and the
// direction of hi is random.
func Field(n int, lo, hi float64, seed int64) func(i, j int) Matrix {
    r := rand.New(rand.NewSource(seed))
    m := make([]Matrix, (n+1)*(n+1))
    for k := range m {
        s, c := math.Sincos(math.Pi * r.Float64())
        m[k] = Matrix{hi*c*c + lo*s*s, (hi - lo) * s * c, hi*s*s + lo*c*c}
    }
    return func(i, j int) Matrix { return m[i*(n+1)+j] }
}

// Oscillation returns the largest minus the smallest value of u at the points
// at distance at most r from the point (i0, j0), in units of the grid.
func Oscillation(u [][]float64, i0, j0, r int) float64 {
    low, high := math.Inf(1), math.Inf(-1)
    for i := i0 - r; i <= i0+r; i++ {
        for j := j0 - r; j <= j0+r; j++ {
            if (i-i0)*(i-i0)+(j-j0)*(j-j0) <= r*r {
                low, high = math.Min(low, u[i][j]), math.Max(high, u[i][j])
            }
        }
    }
    return high - low
}
```

$10^{-8}$ toleransı ve dört rastgele alanla dört diskteki salınımlar şunlardır:

| Alan | $2h$ | $4h$ | $8h$ | $16h$ |
| --- | --- | --- | --- | --- |
| 1 | $0.0741$ | $0.1477$ | $0.2914$ | $0.5585$ |
| 2 | $0.0738$ | $0.1471$ | $0.2903$ | $0.5544$ |
| 3 | $0.0736$ | $0.1468$ | $0.2896$ | $0.5538$ |
| 4 | $0.0733$ | $0.1462$ | $0.2888$ | $0.5545$ |

Oranların $2$ tabanında logaritmaları yaklaşık $1.00$, $0.98$ ve $0.94$'tür ve ortalamaları $0.97$'dir. Demek ki $1$'e yakın bir üs okunur; bu, @thm:eks-holder teoremindeki küçük $\gamma$'dan çok daha iyidir. Bunun iki nedeni vardır. Düzlemde çözümlerin birinci türevleri bütün $A$'lar için Hölder süreklidir [@nirenberg1953b]. Ayrıca her noktada rastgele ve bağımsız olan bir alan ortalamada dengelenir: büyük bir ölçekte, bu ağırlıklarla rastgele yürüyüş, sabit bir matrisle olan gibi görünür. Teorem en kötü alan hakkındadır ve rastgele bir alan en kötüsünden uzaktır.
:::

::: solution exr:eks-lean-means
$a, c \ge 0$ elde etmek için kuadratik forma $(1, 0)$ ve $(0, 1)$'i koyun. $(-b, a)$ ve $(c, -b)$ ile $a (ac - b^2) \ge 0$ ve $c (ac - b^2) \ge 0$ elde ederiz. $a + c > 0$ ise bu, $ac - b^2 \ge 0$ verir. $a = c = 0$ ise $(1, -b)$ vektörü $-2b^2 \ge 0$ verir. İkinci iddia $(a + c)^2 - 4 (ac - b^2) = (a - c)^2 + 4b^2$'den çıkar.

```lean
import Mathlib

/-- A symmetric 2 x 2 matrix with a quadratic form that is nowhere negative has a determinant
`≥ 0`, and twice the square root of the determinant is at most the trace. -/
theorem det_trace_two (a b c : ℝ) (h : ∀ x y : ℝ, 0 ≤ a * x ^ 2 + 2 * b * x * y + c * y ^ 2) :
    0 ≤ a * c - b ^ 2 ∧ 2 * Real.sqrt (a * c - b ^ 2) ≤ a + c := by
  have ha : 0 ≤ a := by linarith [h 1 0]
  have hc : 0 ≤ c := by linarith [h 0 1]
  have h1 : 0 ≤ (a + c) * (a * c - b ^ 2) := by linarith [h (-b) a, h c (-b)]
  have hd : 0 ≤ a * c - b ^ 2 := by
    rcases (add_nonneg ha hc).eq_or_lt with h0 | h0
    · have ha0 : a = 0 := by linarith
      have hc0 : c = 0 := by linarith
      subst ha0
      subst hc0
      linarith [h 1 (-b)]
    · exact nonneg_of_mul_nonneg_right h1 h0
  refine ⟨hd, ?_⟩
  have h2 : Real.sqrt (a * c - b ^ 2) ≤ (a + c) / 2 :=
    Real.sqrt_le_iff.mpr ⟨by linarith, by linarith [sq_nonneg (a - c), sq_nonneg b]⟩
  linarith
```
:::
