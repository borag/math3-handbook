---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/10-krylov-safonov/exercises.md
source_hash: "67b3df74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmezse $U$ sınırlı ve açıktır. $A$ simetrik ve ölçülebilirdir, sınırları $a_0$ ve $a_1$'dir. $C_n$, @thm:eks-abp teoremindeki sabittir.

::: exercise exr:eks-four-dimensions {level=1}
@prop:eks-nonuniqueness önermesinde $n = 4$ ve $b = 5$ olsun. $\gamma$'yı ve $u \in W^{2,p}(B_1)$ olan bütün $p$'leri bulun. $W^{2,3}(B_1)$'de ikinci bir çözüm için $b$ ne kadar büyük olmalıdır?
:::

::: exercise exr:eks-cosine {level=1}
$(-3, 3)$ üzerinde $u = \cos x$ olsun. Üst temas kümesinin $[-y_*, y_*]$ olduğunu gösterin ve $y_*$'ı, grafiğin bir uç noktasından geçen teğetten, iki ondalık basamağa kadar bulun. Değme noktalarındaki eğimleri @eq:eks-slopes ile karşılaştırın.
:::

::: exercise exr:eks-means {level=1}
$M$, $M \ge 0$ olan simetrik bir $n \times n$ matris olsun.

1. $n (\det M)^{1/n} \le \operatorname{tr} M$ olduğunu gösterin. İki taraf ne zaman eşittir?
2. $M > 0$ olsun. $\det A = 1$ ve $\operatorname{tr}(AM) = n (\det M)^{1/n}$ olan simetrik bir $A > 0$ matrisi bulun. Bu, @eq:eks-det-trace hakkında ne söyler?
:::

::: exercise exr:eks-classify {level=1}
$\mathbb{R}^2$'nin açık bir kümesi üzerindeki $u$ için şu denklemlerin hangileri tam doğrusal olmayan eliptik denklemdir? Bunların hangileri için @eq:eks-f-elliptic ya da @ex:eks-operators örneğinde onun yerini alan, farklar için eşitsizlik geçerlidir?

1. $\Delta u = |\nabla u|^2$.
2. $\max (\Delta u, \ 2 \, \partial_{11} u + \partial_{22} u) = 0$.
3. $\partial_{11} u \, \partial_{22} u - (\partial_{12} u)^2 = 1$.
4. $(1 + (\partial_2 u)^2) \, \partial_{11} u - 2 \, \partial_1 u \, \partial_2 u \, \partial_{12} u + (1 + (\partial_1 u)^2) \, \partial_{22} u = 0$.
:::

::: exercise exr:eks-nonuniqueness {level=2}
@prop:eks-nonuniqueness önermesini ispatlayın.

1. $0 < \gamma < 1$'in $b > n - 2$ ile aynı şey olduğunu gösterin ve $A(x)$'in özdeğerlerini bulun.
2. $|x|^\gamma$'nın ikinci türevleri için önermenin altındaki iki formülü türetin.
3. $|x|^\gamma \in W^{2,p}(B_1)$'in ancak ve ancak $(2 - \gamma) \, p < n$ ise doğru olduğunu gösterin.
:::

::: exercise exr:eks-one-dimension {level=2}
$U = (0, d)$ olsun, $a \ge a_0 > 0$ ölçülebilir olsun ve $u \in C([0, d])$'nin, kompakt alt aralıklar üzerinde mutlak sürekli olan bir $u'$ türevi olsun; hemen her yerde $-a u'' \le f$ olsun. $m = \max(u(0), u(d), 0)$ olsun.

1. Temas kümesi olmadan şunu ispatlayın:
$$ \max u \le m + \frac{d}{4 a_0} \int_{\{ u > m \}} f_+ \, dx . $$
2. $\frac{d}{4 a_0}$'ın yerine daha küçük bir sayı konamayacağını gösterin.
3. @thm:eks-abp hangi sabiti verir?
:::

::: exercise exr:eks-small-volume {level=2}
@prop:eks-small-volume önermesini ispatlayın. $c = c_+ - c_-$ yazın ve $c_-$'li terimi sağ tarafa geçirin.
:::

::: exercise exr:eks-approximation {level=2}
$n \ge 2$ ve $b > n - 2$ olsun ve $A$, @eq:eks-radial-matrix matrisi olsun. $\psi \in C^\infty(\mathbb{R})$, $0 \le \psi \le 1$, $s \le \frac12$ için $\psi(s) = 0$ ve $s \ge 1$ için $\psi(s) = 1$ ile verilsin ve $A_k(x) = I + b \, \psi(k |x|) \, \frac{x \otimes x}{|x|^2}$ olsun.

1. $B_1 \setminus \{ 0 \}$'da $-A : D^2 v = 1$ olan bir $v = \kappa (1 - |x|^2)$ fonksiyonu bulun.
2. $u_k$, $\partial B_1$ üzerinde $u_k = 0$ ile $B_1$'de $-A_k : D^2 u_k = 1$'in çözümü olsun. $\bar B_1$ üzerinde düzgün olarak $u_k \to v$ olduğunu gösterin ve bir hız bulun.
3. Küçük $p$ için, $t \in \mathbb{R}$ ile $v + t (|x|^\gamma - 1)$ fonksiyonları da $A$ için güçlü çözümlerdir. Yaklaşım bunların hangisini seçer ve neden?
:::

::: exercise exr:eks-line {level=2}
@lem:eks-covering lemmasını, $Q_1$'in yerine $[0, 1]$ koyarak, boyut $1$'de alın ve $\delta = \frac12$ olsun.

1. $E = [0, \frac14] \cup [\frac12, \frac58]$ olsun. $|E \cap Q| > \frac12 |Q|$ olan en büyük dyadik $Q$ aralıklarını, öncüllerini ve izin verilen en küçük $G$ kümesini bulun. Lemmayı kontrol edin.
2. Lemmanın $|E| \le \delta$ varsayımı olmadan yanlış olduğunu gösterin.
:::

::: exercise exr:eks-liouville {level=2}
$u \in W^{2,n}_{\mathrm{loc}}(\mathbb{R}^n)$, $\mathbb{R}^n$'de hemen her yerde $A : D^2 u = 0$'ı sağlasın. $\gamma$, @thm:eks-holder teoremindeki üs olsun.

1. Şunu gösterin: $0 \le \beta < \gamma$ olan bir $\beta$ için $|u(x)| \le K (1 + |x|)^\beta$ ise $u$ sabittir.
2. Şunu gösterin: $u$ alttan sınırlıysa $u$ sabittir.
:::

::: exercise exr:eks-flat-boundary {level=2}
$B_r^+ = \{ x \in B_r : x_n > 0 \}$ olsun ve $u \in W^{2,n}(B_2^+)$, $B_2^+$'da hemen her yerde $-A : D^2 u = f$'yi ve $x_n = 0$ için $u = 0$'ı sağlasın. $Sx = (x_1, \dots, x_{n-1}, -x_n)$ olsun ve $x_n \ge 0$ için $\tilde u = u$, $x_n < 0$ için $\tilde u(x) = -u(Sx)$ olsun.

1. $\tilde u \in W^{2,n}(B_2)$ olduğunu gösterin.
2. $\tilde u$ için $B_2$'deki denklemi bulun ve matrisinin sınırlarının $a_0$ ve $a_1$ olduğunu gösterin.
3. @eq:eks-holder eşitsizliğinin $B_1^+$'da düz yüze kadar geçerli olduğu sonucunu çıkarın.
4. Pürüzsüz $A$ için yeni matris sürekli midir? Bu, Bölüm 6'da neden bir güçlüktü ve burada neden değildir?
:::

::: exercise exr:eks-drift {level=3}
@prop:eks-abp-drift önermesini ispatlayın. Önce $u$, $U$'da $C^2$ sınıfından olsun ve $M = \max_{\bar U} u - m > 0$ ile, $\mu \ge \lVert f_+ \rVert_{L^n(U)}$ olan bir $\mu > 0$ alın.

1. $u > m$ olan değme noktalarında şunu gösterin:
$$ (-A : D^2 u)^n \le 2^{n-1} \Big( \frac{f_+^n}{\mu^n} + |b|^n \Big) \big( |\nabla u|^n + \mu^n \big) . $$
2. @eq:eks-area eşitsizliğini $g(p) = (|p|^n + \mu^n)^{-1}$ ile kullanın ve $g$'nin $B_{M/d}$ üzerindeki integralini hesaplayın. Şu sonucu çıkarın:
$$ M \le d \mu \, \big( e^{K / \omega_n} - 1 \big)^{1/n} , \qquad K = \frac{2^{n-1} \big( 1 + \lVert b \rVert_{L^n(U)}^n \big)}{(n a_0)^n} . $$
3. Bunu $u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$'ya genişletin. $b$'nin sınırlı olmasına nerede ihtiyaç duyarsınız?
:::

::: exercise exr:eks-c1-proof {level=3}
@prop:eks-c1-estimate önermesini ispatlayın. $\gamma$, @thm:eks-holder teoremindeki üs olsun, $[v]_s$, $B_s$'deki bütün $x \ne y$'ler üzerinden $\frac{|v(x) - v(y)|}{|x - y|^\gamma}$'nın supremumu olsun ve $S = \sup_{B_1} |u|$ olsun. $\frac12 \le s < t \le \frac34$ ve $t' = \frac{s + t}{2}$ olsun.

1. @thm:eks-holder teoremini, $|e| = 1$ ile $w_h(x) = \frac1h (u(x + he) - u(x))$ için küçük yuvarlarda kullanın ve $h \to 0$ alın. $[\nabla u]_s \le C (t - s)^{-\gamma} \sup_{B_{t'}} |\nabla u|$ olduğunu gösterin.
2. $y \in B_{t'}$ ve $0 < \rho \le \frac{t - s}{4}$ için $|\nabla u(y)| \le \rho^\gamma [\nabla u]_t + \frac2\rho S$ olduğunu gösterin.
3. Küçük bir evrensel $\eta$ ile $\rho = \eta (t - s)$ seçin ve @lem:esc-absorb lemmasını kullanın.
4. $\sup_{B_{1/2}} |\nabla u|$'yu sınırlayın.
:::

::: exercise exr:eks-plane {level=3}
$U \subset \mathbb{R}^2$ sınırlı, açık ve dışbükey olsun. $|A|^2 = \sum a_{ij}^2$ ve $\theta = \frac{\operatorname{tr} A}{|A|^2}$ olsun. Adı yazılmamış normlar $L^2(U)$'nunkilerdir.

1. $w \in H^2(U)$ için, $q = \frac{a_1 - a_0}{\sqrt{a_0^2 + a_1^2}} < 1$ ile, hemen her yerde $|\Delta w - \theta A : D^2 w| \le q \, |D^2 w|$ olduğunu gösterin.
2. @thm:edq-convex ile, $w \in H^2(U) \cap H_0^1(U)$ için $\lVert D^2 w \rVert \le \frac{1}{1 - q} \lVert \theta A : D^2 w \rVert$ olduğunu gösterin.
3. Her $f \in L^2(U)$ için hemen her yerde $-A : D^2 u = f$ olan yalnız bir $u \in H^2(U) \cap H_0^1(U)$ bulunduğunu gösterin. Önce, verilen $w$ için $-\Delta u = \theta f + \theta A : D^2 w - \Delta w$'yi çözün.
4. Boyut $n$'de aynı uslamlama $\sup \big( n - \frac{(\operatorname{tr} A)^2}{|A|^2} \big) < 1$ ise işler. Bu, Cordes koşuludur [@cordes1956]. @eq:eks-radial-matrix matrisi bunu $n = 3$ için hangi $b > 0$'larda sağlar? $|x|^\gamma \in W^{2,2}(B_1)$ olan $b$'lerle karşılaştırın.
:::

::: exercise exr:eks-hitting {level=4 source=krylovsafonov1979}
$B = B_{2 \sqrt n}$ olsun, $F \subset Q_1$ kompakt ve $|F| > 0$ olsun ve $w \in W^{2,n}_{\mathrm{loc}}(B \setminus F) \cap C(\bar B)$, $0 \le w \le 1$, $F$ üzerinde $w = 1$, $\partial B$ üzerinde $w = 0$ ve $B \setminus F$'de hemen her yerde $A : D^2 w = 0$ ile verilsin. Rastgele yollar diliyle $w(x)$, $x$'ten başlayan yolun $B$'den çıkmadan önce $F$'ye uğrama olasılığıdır. $M$ ve $\mu$, @lem:eks-measure lemmasındaki sabitler olsun.

1. $|F| > 1 - \mu$ olsun. $Q_3$ üzerinde $w \ge \frac1M$ olduğunu gösterin.
2. $0 < \eta \le 1$ olsun. $w$'nin $B$ yerine $B_{2n}$ yuvarında aynı biçimde tanımlandığını varsayın. Şunu gösterin: $|F| \ge \eta$ ise $Q_3$ üzerinde $w \ge c$'dir; burada $c > 0$ yalnızca $n$, $a_0$, $a_1$ ve $\eta$'ya bağlıdır. $M^k < \lambda$ yükseklikleri için, $\lambda = (\min_{Q_3} w)^{-1}$ ile $\lambda w$ fonksiyonu için @eq:eks-induction eşitsizliğinin ispatını izleyin.
3. $u \in W^{2,n}_{\mathrm{loc}}(\mathbb{R}^n)$, $Q_{4 \sqrt n}$'de $A : D^2 u = 0$ ve $0 \le u \le 1$ ile verilsin. @thm:eks-weak-harnack ile, $u$'nun $Q_3$ üzerindeki salınımının, evrensel bir $c > 0$ ile, en çok $1 - c$ olduğunu gösterin. Demek ki, makalenin başlığındaki gibi, ölçüsü pozitif olan kümeler için bir sınır Hölder sürekliliği için yeterlidir.
:::

::: exercise exr:eks-two-limits {level=4 source=nadirashvili1997}
$\partial U$, $C^\infty$ sınıfından olsun, $f$ sınırlı olsun ve $g \in C^2(\bar U)$ olsun. $A_1, A_2, \dots$, $\bar U$ üzerinde sürekli, sınırları $a_0$ ve $a_1$ ve hemen her yerde $A_k \to A$ olsun. $u_k$, $\partial U$ üzerinde $u_k = g$ ile $U$'da $-A_k : D^2 u_k = f$'nin çözümü olsun.

1. Bir alt dizinin $U$'nun kompakt alt kümeleri üzerinde düzgün yakınsadığını gösterin.
2. Hemen her yerde $-A : D^2 u = f$ ve $\partial U$ üzerinde $u = g$ olan bir $u \in W^{2,n}(U)$ bulunduğunu varsayın. Bütün dizi için ve $A_k$'lerin her seçimi için $\bar U$ üzerinde düzgün olarak $u_k \to u$ olduğunu gösterin.
3. Nadirashvili $n \ge 3$ için bir $A$ matrisi ve bu türden, farklı limitleri olan iki dizi buldu. 2. maddeden bu $A$ için ne çıkar? Düzlemde dışbükey $U$ için neden böyle bir örnek yoktur?
:::

::: exercise exr:eks-compute {level=2 compute=true}
Birim kare üzerinde $N = 64$ olan ızgarayı alın. Her iç noktada $A$'nın özdeğerleri $1$ ve $5$ olsun ve ekseninin açısı, öteki noktalardan bağımsız olarak, rastgele olsun. $x_1 > \frac12$ olan sınır noktalarında $u = 1$, ötekilerde $u = 0$ ile $L_h u = 0$'ı @alg:eks-scheme ile çözün. $u$'nun, karenin merkezi çevresinde yarıçapı $2h$, $4h$, $8h$ ve $16h$ olan disklerdeki salınımını hesaplayın. Hangi Hölder üssünü okursunuz? @thm:eks-holder ile karşılaştırın.
:::

::: exercise exr:eks-lean-means {level=1 lean=true}
Lean'de ifade edin ve ispatlayın: her $x$ ve $y$ için $a x^2 + 2bxy + cy^2 \ge 0$ olan gerçek $a$, $b$ ve $c$ için $ac - b^2 \ge 0$ ve $2 \sqrt{ac - b^2} \le a + c$'dir. Bu, $n = 2$ ve $A = I$ için @eq:eks-det-trace eşitsizliğidir.
:::

## Konuşalım

- Bir arkadaşınıza, bir kâğıt ve bir kâseyle, yüksek bir tepeye neden birçok düzlemin değmek zorunda olduğunu açıklayın.
- $\operatorname{div}(A \nabla u)$'da bir türev neden taşınabilir, $A : D^2 u$'da ise taşınamaz? Bu bölümde test fonksiyonunun yerini ne alır?
- Bir ispat $\varepsilon = 3.6 \cdot 10^{-12}$ veriyor. Bu yararlı bir teorem midir? Bu bölümün yalnızca $\varepsilon > 0$ gerektiren iki sonucunu söyleyin.
- Proje: bölümün başındaki oyunu bir zarla, $9 \times 9$ karelik bir tahtada oynayın. Her karede bir kişi “satır” ya da “sütun” der. “Satır” için taş, zar $1$ ile $5$ arasında gelirse satırında, $6$ gelirse sütununda hareket eder. “Sütun” için tersi olur. İki yön arasında bir yazı tura karar verir. Bu kişi doğu kenarından çıkma şansını ne kadar değiştirebilir?
