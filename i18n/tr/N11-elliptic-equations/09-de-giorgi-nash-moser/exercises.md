---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/exercises.md
source_hash: "5640becb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $A$ matrisi ölçülebilirdir ve @eq:ewk-elliptic koşulunu $a_0$ ve $a_1$ ile sağlar ve $n \ge 2$'dir. “Çözüm”, $\operatorname{div}(A \nabla u) = 0$'ın zayıf çözümü demektir.

::: exercise exr:edg-hundred {level=1}
$a_0 = 1$ ve $a_1 = 100$ olsun.

1. @prop:edg-sharp-exponent önermesinin çözümünün üssü nedir? $0$ çevresindeki hangi yuvarda $|u| \le \frac12$'dir?
2. @eq:edg-quadrant-exponent, iletkenlikleri $100$ ve $1$ olan dört çeyrek düzlem için hangi üssü verir?
:::

::: exercise exr:edg-threshold {level=1}
$C > 0$, $b > 1$ ve $k \ge 0$ için $y_{k+1} = C b^k y_k^2$ olsun. @lem:edg-fast-convergence lemmasının eşiğini bulun. $y_0$ ona eşitse dizi ne yapar, $y_0$ onun iki katıysa ne yapar?
:::

::: exercise exr:edg-means {level=1}
Bir levha, iletkenlikleri $1$ ve $9$ olan iki malzemeden, yarı yarıya oluşur. Karışımın iletkenliğini iki yönde de tabakalar için ve bir dama tahtası için bulun. Malzeme şimdi herhangi bir periyodik desende karıştırılıyor. $|e| = 1$ için $\bar A e \cdot e$ hangi sayılar arasındadır?
:::

::: exercise exr:edg-liouville-bounded {level=1}
$u$, $\mathbb{R}^n$'de bir çözüm olsun.

1. $u$ sınırlıysa sabit olduğunu @eq:edg-holder ile gösterin.
2. $\gamma$, @thm:edg-holder teoreminin üssü olsun. $\beta < \gamma$ ile $|u(x)| \le K (1 + |x|)^\beta$ olmasının yettiğini gösterin.
3. $\beta < 1$ olmasının yetmediğini gösterin.
:::

::: exercise exr:edg-sequence-proof {level=2}
@lem:edg-fast-convergence lemmasını ispatlayın. Sonra, $y_{j+1} = K b^j y_j^{1 + \beta}$ ise ve $y_0$ eşikse, bütün $j$'ler için $y_j \le b^{-j/\beta} y_0$'ın bir eşitlik olduğunu gösterin.
:::

::: exercise exr:edg-positive-subsolution {level=2}
$u \in H^1(B_R)$, $B_R$'de $u \ge 0$ ve $-\operatorname{div}(A \nabla u) \le 0$'ı sağlasın ve $\eta \in C_c^\infty(B_R)$ olsun.

1. $\int \eta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int u^2 |\nabla \eta|^2 \, dx$ olduğunu gösterin.
2. $u \ge 0$'ın gerekli olduğunu gösterin: $n \ge 3$, $A = I$ ve $u_k = -\min(|x|^{2-n}, k)$ alın ve $k \to \infty$ olsun.
:::

::: exercise exr:edg-positive-part {level=2}
$U$'da $-\operatorname{div}(A \nabla u) \le 0$ ile $u \in H^1(U)$ olsun.

1. $u_+$'nın aynı eşitsizliği sağladığını gösterin. $h_\varepsilon(s) = \min(\frac{s_+}{\varepsilon}, 1)$ ve $\varphi \in C_c^\infty(U)$, $\varphi \ge 0$ olmak üzere $\varphi \, h_\varepsilon(u)$ ile test edin.
2. $u$ bir çözümse $|u|$'nun onu sağladığını gösterin.
3. İki çözümün minimumu bir alt çözüm müdür, yoksa bir üst çözüm müdür?
:::

::: exercise exr:edg-harnack-line {level=2}
$a$, $(-1, 1)$ üzerinde $a_0 \le a \le a_1$ ile ölçülebilir olsun ve $u \ge 0$, $(-1, 1)$'de $(a u')' = 0$'ın bir zayıf çözümü olsun. Şunu gösterin:
$$ \max_{[-1/2, 1/2]} u \le \Big( 1 + \frac{2 a_1}{a_0} \Big) \min_{[-1/2, 1/2]} u . $$
Eşitliğin geçerli olduğu bir $a$ ve bir $u \ne 0$ bulun.
:::

::: exercise exr:edg-layers {level=2}
$k$'nin periyodu $1$ ve $a_0 \le k \le a_1$ olmak üzere $A(y) = k(y_1) I$ olsun. @eq:edg-cell denklemini $e = e_1$ için ve $e = e_2, \dots, e_n$ için çözün. $\bar A$'nın bir köşegen matris olduğunu ve elemanlarının $k$'nin harmonik ve aritmetik ortalaması olduğunu gösterin.
:::

::: exercise exr:edg-loglog {level=3}
$B_1$ üzerinde $L = 1 - \log |x|$ ile $u = \log L$ olsun.

1. $x \ne 0$ için $f = -\Delta u$'yu hesaplayın. $f \in L^{n/2}(B_1)$ olduğunu ve $s > \frac n2$ için $f \notin L^s(B_1)$ olduğunu gösterin.
2. $n \ge 3$ ise $u \in H_0^1(B_1)$'in, $B_1$'de $-\Delta u = f$'nin bir zayıf çözümü olduğunu gösterin.
3. Demek ki @thm:edg-bounded teoremindeki hangi koşul keskindir? $q = n$ için ispat hangi adımda bozulur?
:::

::: exercise exr:edg-turn {level=3}
@prop:edg-checkerboard önermesini ispatlayın. $J$, düzlemin $90$ derecelik dönmesi, $k$, dama tahtasının skaler iletkenliği ve $\sigma = k (e + \nabla \chi_e)$ olsun.

1. $\psi \in H_{\mathrm{per}}^1$ ile $J \sigma = J \bar A e + \nabla \psi$ olduğunu gösterin. Bunun için $H_{\mathrm{per}}^1$'de $\Delta \psi = \operatorname{div} J\sigma$'yı çözün ve kalanın sabit olduğunu gösterin.
2. $\bar B$, $\frac1k$ için homojenleştirilmiş katsayı olsun. $\bar B = J \bar A^{-1} J^{-1}$ olduğunu gösterin.
3. $\bar B = \frac{1}{ab} \bar A$ olduğunu gösterin.
4. Desenin bir simetrisi olduğundan, $c > 0$ ile $\bar A = cI$ olduğunu gösterin. $c$'yi bulun.
:::

::: exercise exr:edg-hole-filling {level=3}
$n = 2$ olsun ve $u$, $B_R$'de bir çözüm olsun. Yalnızca @exr:edq-hole alıştırmasını ve @thm:esc-campanato teoremini kullanarak $u$'nun $B_{R/2}$'de, yalnızca $a_0$ ve $a_1$'e bağlı bir üsle Hölder sürekli olduğunu gösterin. Bu ispat $n \ge 3$ için neden yürümez?
:::

::: exercise exr:edg-removable {level=3}
$u$, $B_1 \setminus \{0\}$'da sınırlı olsun, her $\varepsilon \in (0, 1)$ için $u \in H^1(B_1 \setminus \bar B_\varepsilon)$ olsun ve $u$, $B_1 \setminus \{0\}$'da bir çözüm olsun.

1. $u \in H^1(B_{1/2})$ olduğunu gösterin. $0$ noktasının yakınında $0$ olan ve enerjisi küçük olan bir fonksiyon kullanın (@exr:esb-point-capacity).
2. $u$'nun $B_1$'de bir çözüm olduğunu gösterin.
3. Düzlemde $B_1 \setminus \{0\}$'da, $|u| \le |x|^{-1/10}$ olan sınırsız bir $u$ çözümü ve bir $A$ matrisi bulun.
:::

::: exercise exr:edg-half-space {level=3}
$H = \{ x_n > 0 \}$ olsun. $u \ge 0$, $\bar H$ üzerinde sürekli, $\partial H$ üzerinde $u = 0$ ve her $R$ için $u \in H^1(H \cap B_R)$ olsun ve $u$, $H$'de bir çözüm olsun. $M(r) = \max_{\bar H \cap \bar B_r} u$ olsun.

1. Yalnızca $n$, $a_0$ ve $a_1$'e bağlı, $M(\frac r4) \le (1 - \eta) M(r)$ eşitsizliğini bütün $r > 0$ için sağlayan bir $\eta \in (0, 1)$ olduğunu gösterin.
2. $u = 0$ olduğu ya da $c, \gamma > 0$ ile $r \ge 1$ için $M(r) \ge c \, r^\gamma$ olduğu sonucuna varın.
3. Her $\alpha \in (0, 1)$ için düzlemde $M(r) = r^\alpha$ olan bir örnek bulun.
:::

::: exercise exr:edg-degiorgi {level=4 source=degiorgi1957}
$g \colon U \times \mathbb{R}^n \to \mathbb{R}$, $a_0 |p|^2 \le g(x, p) \le a_1 |p|^2$ ile, $x$'e göre ölçülebilir ve $p$'ye göre sürekli olsun. Dışbükey olması gerekmez. $u \in H^1(U)$, bütün $v \in u + H_0^1(U)$ için $\int_U g(x, \nabla u) \, dx \le \int_U g(x, \nabla v) \, dx$'i sağlasın.

1. $B_r \Subset U$, $\rho < r$ olsun ve $\eta \in C_c^\infty(B_r)$, $0 \le \eta \le 1$ ve $|\nabla \eta| \le \frac{C}{r - \rho}$ ile, $B_\rho$ üzerinde $1$ olsun. $u$'yu $u - \eta (u - k)_+$ ile karşılaştırın. $w = (u - k)_+$ için şunu gösterin:
$$ \int_{B_\rho} |\nabla w|^2 \, dx \le C \int_{B_r \setminus B_\rho} |\nabla w|^2 \, dx + \frac{C}{(r - \rho)^2} \int_{B_r} w^2 \, dx . $$
2. Sağ taraftaki birinci integrali $\rho < r$ yarıçapları için giderin.
3. $u$'nun $U$'da Hölder sürekli olduğu sonucuna varın.
4. De Giorgi'nin makalesini okuyun. Hölder sürekliliği hangi fonksiyon sınıfı için ispatlar? @lem:edg-isoperimetric lemmasının eşitsizliğini nerede kullanır?
:::

::: exercise exr:edg-nash {level=4 source=nash1958}
$A$, $\mathbb{R}^n$ üzerinde simetrik ve pürüzsüz, bir yuvarın dışında sabit olsun. $u(x, t) \ge 0$, $t > 0$ için $\partial_t u = \operatorname{div}(A \nabla u)$'nun, türevleriyle birlikte sonsuzda hızlı azalan bir çözümü olsun.

1. $v \in C_c^\infty(\mathbb{R}^n)$ için $\lVert v \rVert^{2 + 4/n} \le C \lVert \nabla v \rVert^2 \, \lVert v \rVert_{L^1}^{4/n}$ Nash eşitsizliğini ispatlayın. $\int |\hat v|^2 \, d\xi$'yi $|\xi| = \rho$'da bölün.
2. $C$ yalnızca $n$ ve $a_0$'a bağlı olmak üzere $\lVert u(\cdot, t) \rVert \le C t^{-n/4} \lVert u(\cdot, 0) \rVert_{L^1}$ olduğunu gösterin.
3. $\sup u(\cdot, t) \le C t^{-n/2} \lVert u(\cdot, 0) \rVert_{L^1}$ olduğunu gösterin. $S_t \colon u(\cdot, 0) \mapsto u(\cdot, t)$ dönüşümünün $L^2(\mathbb{R}^n)$'de simetrik olduğunu kullanın.
4. Nash'in makalesini okuyun. Isının $t$ süresinde ne kadar uzağa gittiğini göstermek için hangi nicelikleri, alt sınır için hangisini kullanır?
:::

::: exercise exr:edg-random {level=2 compute=true}
$m \times m$ taneli bir kareyi, her biri bir yazı tura atışıyla, $1$ ve $4$ iletkenlikleriyle doldurun ve kareyi periyodik bir desenin hücresi olarak kullanın. Birçok desen için ve $m = 16$, $32$ ve $64$ için $\bar A_{11}$'i @alg:edg-cell ile hesaplayın. Ortalama ve yayılma (standart sapma) $m$'ye nasıl bağlıdır? Yayılmadaki $m$ kuvvetini açıklayın. $m \to \infty$ için hangi değeri beklersiniz?
:::

::: exercise exr:edg-lean-sequence {level=2 lean=true}
@lem:edg-fast-convergence lemmasının $K = b = 2$ ve $\beta = 1$ durumunu Lean'de ispatlayın: $y_k \ge 0$, $y_{k+1} \le 2 \cdot 2^k y_k^2$ ve $y_0 \le \frac14$ ise bütün $k$'ler için $y_k \le 2^{-k} y_0$'dır.
:::

## Konuşalım

1. Moser'in ispatı kuvvetler alır, De Giorgi'nin ispatı yüksekliklerde keser. İkisinden hangisini akılda tutmayı daha kolay buluyorsunuz ve hiçbir denklemi çözmeyen bir fonksiyon için hangisini kullanırdınız?
2. Bu bölümün bütün ispatları malzemenin yalnızca iki sayısını kullanır. Bir mühendisin hangi sorularını cevaplarlar, hangilerini cevaplamazlar?
3. @thm:edg-holder teoreminin üssü ispattan yararlı bir biçimde hesaplanamaz. Teorem bu nedenle daha mı az değerlidir?

Proje: @sec:edg-computing kısmının programına, iki büyüklükte hücre alan, küçükleri tanelerin köşelerinin yakınında olan ikinci bir çözücü ekleyin. Aynı sayıda bilinmeyen için ölçülen üssün hatalarını karşılaştırın.
