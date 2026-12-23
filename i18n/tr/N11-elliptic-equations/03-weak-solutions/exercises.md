---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/03-weak-solutions/exercises.md
source_hash: "c57c6e85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $U$, $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir ve $L$, sınırlı katsayılı ve düzgün eliptiktir.

::: exercise exr:ewk-form {level=1}
$B_1 \subset \mathbb{R}^n$ yuvarında $-\Delta u + x \cdot \nabla u + 2u = f$ için Dirichlet problemini zayıf biçimde yazın. $a(u, u)$'yu hesaplayın ve $n \le 4$ için formun $H_0^1(B_1)$ üzerinde koersif olduğunu gösterin.
:::

::: exercise exr:ewk-matrix {level=1}
$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ için en iyi $a_0$ ve $a_1$'i bulun. $A \xi \cdot \xi = 1$ elipsini çizin. Verilen bir $|\nabla u|$ eğimi hangi yönde en büyük akıyı oluşturur?
:::

::: exercise exr:ewk-three-layers {level=1}
Bir duvar $0.1$ m tuğla, $0.2$ m köpük ve $0.1$ m tuğladan oluşur. İletkenlikler $0.5$ ve $0.04$ W/(m K)'dir. Yüzlerin sıcaklıkları $20$ ve $0$ derecedir. Akıyı ve ek yerlerindeki sıcaklıkları bulun. Akısı aynı olan, yalnızca tuğladan bir duvarın kalınlığı nedir?
:::

::: exercise exr:ewk-neumann-line {level=1}
$(0, 1)$ üzerinde $-u'' = x^2 + k$'nin hangi $k$ için $u'(0) = 0$ ve $u'(1) = 1$ olan bir çözümü vardır? @eq:ewk-compatibility koşulunu kullanın, sonra bütün çözümleri bulun.
:::

::: exercise exr:ewk-classical {level=2}
@prop:ewk-classical önermesinin karşıtını ispatlayın. $A$, $C^1$ sınıfından olsun, $b$, $c$ ve $f$ sürekli olsun ve $u \in H^1(U)$, $C^2$ sınıfından olsun. $u$, $Lu = f$'nin bir zayıf çözümüyse denklem $U$'nun her noktasında sağlanır.
:::

::: exercise exr:ewk-drift {level=2}
$U$ sınırlı olsun ve $b$, $\bar U$ üzerinde $C^1$ sınıfından ve $U$'da $\operatorname{div} b \le 2c$ olsun. $b$ ne kadar büyük olursa olsun, her $\ell \in H^{-1}(U)$ için $Lu = \ell$'nin $H_0^1(U)$'da yalnız bir zayıf çözümü olduğunu gösterin. $\operatorname{div} b = 0$ olan bir alan enerjide neden zararsızdır?
:::

::: exercise exr:ewk-dual {level=2}
$U$ sınırlı ve $\ell \in H^{-1}(U)$ olsun.

1. @prop:ewk-dual önermesinin 3. maddesini ispatlayın: öyle bir $F \in L^2(U; \mathbb{R}^n)$ vardır ki her $v \in H_0^1(U)$ için $\ell(v) = \int_U F \cdot \nabla v \, dx$ olur.
2. Böyle bütün $F$'ler arasında $L^2$'deki normu en küçük olanın $\nabla w$ alanı olduğunu gösterin; burada $-\Delta w = \ell$ ve $w \in H_0^1(U)$'dur.
:::

::: exercise exr:ewk-disc {level=2}
$k > 0$ olmak üzere birim diskte $A = k I$, düzlemin geri kalanında $A = I$ olsun. $\operatorname{div}(A \nabla u) = 0$'ın, diskte $u = \gamma x_1$ ve dışarıda $u = x_1 + \beta \frac{x_1}{|x|^2}$ biçiminde bir zayıf çözümünü bulun. Diskteki akı uzaktaki akının kaç katıdır? $k \to \infty$ için ne olur?
:::

::: exercise exr:ewk-compact-solution {level=2}
$U$ sınırlı ve $N = \{0\}$ olsun. $L^2(U)$'da zayıf olarak $f_k \rightharpoonup f$ olsun ve $u_k, u \in H_0^1(U)$, $Lu_k = f_k$ ve $Lu = f$'nin zayıf çözümleri olsun. $H^1(U)$ normunda $u_k \to u$ olduğunu gösterin.
:::

::: exercise exr:ewk-mixed {level=2}
$U$ bağlantılı bir Lipschitz bölgesi, $A$, @eq:ewk-elliptic içindeki gibi ve $\Gamma_0 \subset \partial U$'nun yüzey ölçüsü pozitif olsun. $V = \{ v \in H^1(U) : Tv = 0 \text{ hemen her yerde, şunun üzerinde: } \Gamma_0 \}$ olsun.

1. $\lVert v \rVert \le C \lVert \nabla v \rVert$ eşitsizliğini her $v \in V$ için sağlayan bir $C$ sabitinin var olduğunu gösterin. Tersini varsayın ve kompaktlığı kullanın.
2. $f \in L^2(U)$ ve $h \in L^2(\partial U)$ için, $\int_U A \nabla u \cdot \nabla v \, dx = \int_U f v \, dx + \int_{\partial U} h v \, dS$ eşitliğini her $v \in V$ için sağlayan yalnız bir $u \in V$ olduğunu gösterin. $u$ pürüzsüzse hangi sınır koşullarını sağlar?
:::

::: exercise exr:ewk-robin {level=3}
$U$ bağlantılı bir Lipschitz bölgesi, $f \in L^2(U)$ ve @eq:ewk-robin içinde $h = 0$ olsun.

1. @prop:ewk-robin önermesinin, hemen her yerde $\kappa = 0$ olması durumu dışında, $\kappa \ge 0$ olan her $\kappa \in L^\infty(\partial U)$ için geçerli olduğunu gösterin.
2. Sabit bir $\kappa > 0$ için $u_\kappa$ çözüm olsun. $\kappa \to \infty$ iken bunun $H^1(U)$'da Dirichlet probleminin çözümüne yakınsadığını gösterin.
:::

::: exercise exr:ewk-weak-coefficients {level=3}
$(0, 1)$ üzerinde $A_k(x) = 1 + \frac12 \sin(2\pi k x)$ olsun ve $u_k \in H_0^1(0, 1)$, $f \in L^2(0, 1)$ ile $-(A_k u_k')' = f$'nin çözümü olsun.

1. $L^2(0, 1)$'de zayıf olarak $A_k \rightharpoonup 1$ olduğunu, ama $u_k$'nin $-\frac{\sqrt 3}{2} u'' = f$'nin çözümüne düzgün yakınsadığını gösterin.
2. $f = 0$ olmadıkça $u_k$'nin $H^1(0, 1)$ normunda yakınsamadığını gösterin.
:::

::: exercise exr:ewk-critical-potential {level=3}
$n \ge 3$ olsun, $U$ sınırlı, $b = 0$ ve $c \in L^{n/2}(U)$ olsun; $c$ sınırlı olmak zorunda değildir.

1. $u, v \in H_0^1(U)$ için $\int_U |c u v| \, dx \le C \lVert c \rVert_{L^{n/2}(U)} \lVert \nabla u \rVert \, \lVert \nabla v \rVert$ olduğunu gösterin.
2. Her $\varepsilon > 0$ için, $\int_U |c| u^2 \, dx \le \varepsilon \lVert \nabla u \rVert^2 + C_\varepsilon \lVert u \rVert^2$ eşitsizliğini bütün $u \in H_0^1(U)$ için sağlayan bir $C_\varepsilon$'un var olduğunu gösterin. @thm:ewk-fredholm teoreminin $L$ için geçerli olduğu sonucunu çıkarın.
3. $B_1$ üzerinde hangi $c(x) = -|x|^{-s}$ kuvvetlerine izin vardır?
:::

::: exercise exr:ewk-poisson-ratio {level=3}
$U \subset \mathbb{R}^2$ sınırlı, $0 \le \sigma < 1$ ve $D^2 u : D^2 v = \sum_{i,j} \partial_{ij} u \, \partial_{ij} v$ olsun. Mesnetli levha, şunu sağlayan bir $u \in V = H^2(U) \cap H_0^1(U)$ bulma problemidir:
$$ \int_U \big( \sigma \, \Delta u \, \Delta v + (1 - \sigma) \, D^2 u : D^2 v \big) \, dx = \int_U f v \, dx \qquad \text{şu fonksiyonların her biri için: } v \in V . $$

1. Her $f \in L^2(U)$ için yalnız bir çözümü olduğunu gösterin.
2. $U$ birim disk ve $f = 1$ olsun. $u$'nun $\bar U$ üzerinde pürüzsüz olduğunu ve yalnızca $r$'ye bağlı olduğunu varsayın. Doğal sınır koşulunun $u_{rr} + \sigma u_r = 0$ olduğunu gösterin ve $u$'yu bulun.
3. $\sigma = 0.3$ için merkezdeki çökmeyi ankastre levhanınkiyle karşılaştırın.
:::

::: exercise exr:ewk-lax-milgram {level=4 source=laxmilgram1954}
Lax ve Milgram teoremlerini parabolik denklemler için kullandılar. $L$, @thm:ewk-existence teoremindeki gibi, $\beta$ da @lem:ewk-energy içindeki sayı olsun.

1. $h > 0$ ve $h \beta < 1$ olsun. Her $f \in L^2(U)$ için $u + h L u = f$ olan yalnız bir $u \in H_0^1(U)$ olduğunu ve $\lVert u \rVert \le \frac{1}{1 - h\beta} \lVert f \rVert$ olduğunu gösterin. $u = (1 + hL)^{-1} f$ yazarız.
2. $u_t + L u = 0$ için kapalı Euler yöntemi, büyüklüğü $\frac tm$ olan $m$ adım atar. $m > \beta t$ için $u_m = (1 + \frac tm L)^{-m} u_0$ sonucunun $\lVert u_m \rVert \le (1 - \frac{\beta t}{m})^{-m} \lVert u_0 \rVert$'yi sağladığını gösterin. $m \to \infty$ iken bu sınırın limiti nedir?
3. $U$ sınırlı ve $L = -\Delta$ olsun. Her $m \ge 1$, $t > 0$ ve $u_0 \in L^2(U)$ için $\lVert u_m - e^{t\Delta} u_0 \rVert \le \frac 4m \lVert u_0 \rVert$ olduğunu göstermek için @thm:psv-eigenfunctions teoreminin özfonksiyonlarını kullanın. Burada $w_k$ özfonksiyonlarından oluşan bir ortonormal taban için $e^{t \Delta} u_0 = \sum_k e^{-t\lambda_k} (u_0, w_k) \, w_k$'dir.
:::

::: exercise exr:ewk-garding {level=4 source=garding1953}
Gårding eşitsizliği, @lem:ewk-energy lemmasının herhangi bir mertebeden denklemler için olanıdır. $U$ sınırlı ve $m \ge 1$ olsun ve mertebesi $m$ olan bütün $\alpha, \gamma$ çoklu indisleri için $a_{\alpha\gamma}$, $\bar U$ üzerinde sürekli olsun. $a_0 > 0$ ile, her $x \in \bar U$ ve $\xi \in \mathbb{R}^n$ için $\sum_{\alpha, \gamma} a_{\alpha\gamma}(x) \, \xi^{\alpha + \gamma} \ge a_0 |\xi|^{2m}$ olduğunu varsayın. Şunlar olsun:
$$ a(u, v) = \sum_{\alpha, \gamma} \int_U a_{\alpha\gamma} \, \partial^\alpha u \, \partial^\gamma v \, dx , \qquad |u|_m^2 = \sum_{|\alpha| = m} \lVert \partial^\alpha u \rVert^2 . $$

1. $a_{\alpha\gamma}$'lar sabit olsun. $u \in C_c^\infty(U)$ için $a(u, u) \ge a_0 |u|_m^2$ olduğunu Fourier dönüşümüyle gösterin.
2. $a(u, u) \ge \frac{a_0}{2} |u|_m^2$ eşitsizliğini, desteği $r$ yarıçaplı bir yuvarın içinde olan her $u \in C_c^\infty(U)$ için sağlayan bir $r > 0$ olduğunu gösterin.
3. Her $\varepsilon > 0$ için, $u \in C_c^\infty(U)$ için $\lVert u \rVert_{H^{m-1}(U)}^2 \le \varepsilon |u|_m^2 + C_\varepsilon \lVert u \rVert^2$ olan bir $C_\varepsilon$ olduğunu gösterin.
4. Her $u \in H_0^m(U)$ için $a(u, u) \ge \frac{a_0}{4} |u|_m^2 - C \lVert u \rVert^2$ olan bir $C$ sabiti olduğunu ispatlayın. Destekleri küçük olan ve $\bar U$ üzerinde $\sum_j \eta_j^2 = 1$ olan pürüzsüz $\eta_j$'ler alın.
:::

::: exercise exr:ewk-fem-order {level=2 compute=true}
$-\Delta u = 1$'in, $m = 4, 8, 16, 32, 64$ için adımı $\frac1m$ olan ağlardaki sonlu eleman çözümlerinin $E_m = \lVert \nabla u_\mathcal{T} \rVert^2$ enerjilerini, önce birim karede, sonra L biçimli $(-1, 1)^2 \setminus \big( [0, 1) \times (-1, 0] \big)$ bölgesinde hesaplayın. $E_m$'nin ardışık artışlarının oranlarına bakın. Hatanın mertebesi tam olarak $h$ ise @thm:ewk-fem teoreminin 2. maddesinden hangi oranı beklersiniz? L biçimli bölge için hangi sonucu çıkarırsınız?
:::

::: exercise exr:ewk-lean-energy {level=2 lean=true}
@eq:ewk-young eşitsizliğini ve ondan @lem:ewk-energy lemmasına giden adımı Lean'de ispatlayın: gerçek sayılar için $a_0 > 0$ ve $a_0 G^2 - B G m \le a$ ise $\frac{a_0}{2} G^2 \le a + \frac{B^2}{2 a_0} m^2$'dir.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Bir zayıf çözüm yalnızca yaklaşık bir çözümdür.” Ne yanıt verirsiniz?
- Hangi sınır koşulları uzayın içine konur, hangileri denklemden çıkar? Kuralı kirişle ve duvarla bulun.
- Tekliğin varlık için yetmesi neden iyi bir haberdir? Bu, sonsuz sayıda bilinmeyenli olup “birim artı kompakt” biçiminde olmayan denklemler için nerede bozulur?
- Proje: iki malzemenin, örneğin ahşabın ve köpüğün, levhalarından bir duvar yapın. Ek yerlerindeki sıcaklığı ucuz bir algılayıcıyla ölçün ve iletkenliklerin oranını bulun.
