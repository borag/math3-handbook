---
title: "Gradyan Hölder süreklidir"
source: content/N11-elliptic-equations/11-quasilinear-equations/06-eql-gradient-holder.md
source_hash: "471cba53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir çözümün türevleri

$|\nabla u|$ için bir sınırımız var ve $[\nabla u]_\gamma$ için bir sınıra ihtiyacımız var. Buradan başlayarak denklem şu diverjans biçimindedir:
$$ \operatorname{div} \nabla G(\nabla u) = 0 , \qquad G \in C^\infty(\mathbb{R}^n) , \quad D^2 G(p) \ \text{pozitif tanımlı, şunların her biri için: } p . $$ {#eq:eql-divergence}
$u$, $|\nabla u| \le K$ olan bir çözüm olsun. O zaman $v = \partial_k u$ şunu çözer:
$$ \operatorname{div} \big( A(x) \nabla v \big) = 0 , \qquad A(x) = D^2 G(\nabla u(x)) . $$ {#eq:eql-derivative}
$A$'nın sürekliliği hakkında hiçbir şey bilmiyoruz, çünkü bu, $\nabla u$'nun bir sınırla birlikte sürekliliğini gerektirirdi ve ispatlamak istediğimiz budur. Ama eliptikliği biliyoruz. $|p| \le K$ için $D^2 G(p)$'nin özdeğerleri $a_0$ ve $a_1$ gibi iki pozitif sayı arasındadır. Bu, Bölüm 9'un durumudur ve De Giorgi ile Nash'in teoremlerini aramalarının nedenidir.

::: theorem thm:eql-gradient-holder (Gradyan için Hölder sınırı)
$U$ sınırlı ve pürüzsüz olsun, $G$, @eq:eql-divergence içindeki gibi olsun ve $K, L \ge 0$ olsun. Yalnızca $U$, $G$, $K$ ve $L$'ye bağlı, şu özelliği olan $\gamma \in (0, 1)$ ve $C$ vardır. $g \in C^\infty(\bar U)$, $\lVert g \rVert_{C^2(\bar U)} \le L$ ile verilsin ve $u \in C^2(\bar U)$ şunu sağlasın:
$$ \operatorname{div} \nabla G(\nabla u) = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U , \qquad |\nabla u| \le K . $$
O zaman $\lVert u \rVert_{C^{1,\gamma}(\bar U)} \le C$'dir.
:::

$U$'nun içinde bu, @eq:eql-derivative için De Giorgi, Nash ve Moser teoremidir. Sınırda $\partial U$'yu düzleştiririz. O zaman sınır boyunca türevlerin sınır değerleri bilinir ve tek fonksiyon olacak biçimde bir yansıtma bizi içeriye geri götürür. Sınıra dik türevin bilinen sınır değerleri yoktur. Onun için denklemi kullanırız ve değerler yerine enerjileri karşılaştırırız.

::: proof
$n = 1$ için çözüm her aralık üzerinde afindir, dolayısıyla $n \ge 2$ olsun. İspatta $C$, yalnızca $U$, $G$, $K$ ve $L$'ye bağlı bir sayıdır ve satırdan satıra değişebilir. $\gamma$ sayısı da değişir, ama sonlu kez.

*İçeride.* $B_R(x_0) \subset U$ ve $v = \partial_k u \in C^1(U)$ olsun. $\varphi \in C_c^\infty(U)$ için denklemi $\partial_k \varphi$ ile test eder ve kısmi integrasyon yaparız:
$$ 0 = \int_U \nabla G(\nabla u) \cdot \nabla \partial_k \varphi \, dx = - \int_U D^2 G(\nabla u) \, \nabla v \cdot \nabla \varphi \, dx . $$
Demek ki $v$, $|v| \le K$ ile @eq:eql-derivative denkleminin bir zayıf çözümüdür. @thm:edg-holder gereğince $x, y \in B_{R/2}(x_0)$ için $|v(x) - v(y)| \le C R^{-\gamma} |x - y|^\gamma$'dır.

*Düzleştirme.* $x_0 \in \partial U$ olsun. Katı bir hareketten ve bir ölçek değişikliğinden sonra @eq:edq-flatten içindeki $\Phi$ dönüşümü, $\Phi(0) = x_0$ ile $\bar B_1$ üzerinde tanımlıdır. $B_1^+$'yı $U$'nun içine, $\{ y \in B_1 : y_n = 0 \}$ düz parçasını $\partial U$'nun içine götürür ve $\det D\Phi$ sabittir. Şunlar olsun:
$$ \hat g = g \circ \Phi , \qquad w = (u - g) \circ \Phi , \qquad E(y) = (D\Phi(y))^{-1} . $$
O zaman $w \in C^2(\bar B_1^+)$'dır, düz parça üzerinde $w = 0$'dır ve $(\nabla u) \circ \Phi = E^{\mathsf T} (\nabla w + \nabla \hat g)$'dir. $\int \nabla G(\nabla u) \cdot \nabla \varphi \, dx$ integralinde değişken değiştirir ve $\psi = \varphi \circ \Phi$ koyarız. Bu, $\psi \in C_c^\infty(B_1^+)$ için şunu verir:
$$ \int_{B_1^+} P(y, \nabla w) \cdot \nabla \psi \, dy = 0 , \qquad P(y, q) = E \, \nabla G \big( E^{\mathsf T} (q + \nabla \hat g(y)) \big) , $$ {#eq:eql-flat}
$P$ fonksiyonu pürüzsüzdür. Şöyle tanımlayın:
$$ A(y) = D_q P(y, \nabla w(y)) = E \, D^2 G \big( (\nabla u) \circ \Phi \big) \, E^{\mathsf T} , \qquad F_k(y) = (\partial_{y_k} P)(y, \nabla w(y)) . $$
$|\nabla u| \le K$ olduğundan $A$ matrisi simetriktir ve özdeğerleri $C$ türünden iki pozitif sayı arasındadır. Ayrıca $|F_k| \le C$'dir, çünkü $F_k$ yalnızca $\nabla u$'yu ve $E$ ile $\hat g$'nin $2$. mertebeye kadar türevlerini içerir.

*Sınır boyunca türevler.* $k < n$ ve $v = \partial_k w \in C^1(\bar B_1^+)$ olsun. O zaman düz parça üzerinde $v = 0$'dır. @eq:eql-flat denklemini $\partial_k \psi$ ile test eder ve şunu elde ederiz:
$$ \int_{B_1^+} (A \nabla v + F_k) \cdot \nabla \psi \, dy = 0 . $$ {#eq:eql-tangential}
Bu, $\psi \in C_c^\infty(B_1^+)$ için, dolayısıyla $\psi \in H_0^1(B_1^+)$ için geçerlidir. $S(y', y_n) = (y', -y_n)$ olsun. $y_n < 0$ için
$$ v^*(y) = -v(Sy) , \qquad A^*(y) = S A(Sy) S , \qquad F^*(y) = - S F_k(Sy) , $$
koyarız ve $y_n \ge 0$ için $v$, $A$ ve $F_k$'yi değiştirmeyiz. $v^*$ fonksiyonu Lipschitz'dir, çünkü düz parça üzerinde $v = 0$'dır. $y_n < 0$ için $\nabla v^*(y) = -S (\nabla v)(Sy)$'dir, dolayısıyla $A^* \nabla v^* + F^* = -S (A \nabla v + F_k)(Sy)$'dir. $\varphi \in C_c^\infty(B_1)$ için alt yarıda $y \to Sy$ yerine koyması şunu verir:
$$ \int_{B_1} (A^* \nabla v^* + F^*) \cdot \nabla \varphi \, dy = \int_{B_1^+} (A \nabla v + F_k) \cdot \nabla (\varphi - \varphi \circ S) \, dy = 0 . $$
Burada $\varphi - \varphi \circ S$, düz parça üzerinde ve kürenin yakınında $0$'dır. @prop:esb-zero-boundary gereğince $H_0^1(B_1^+)$'dadır, dolayısıyla @eq:eql-tangential uygulanır. Demek ki $v^*$, $B_1$'de $-\operatorname{div}(A^* \nabla v^*) = \operatorname{div} F^*$'nin bir zayıf çözümüdür. $v^*$ ve $F^*$ fonksiyonlarını $C$ sınırlar. @thm:edg-holder teoremini $q = 2n$ ile kullanır ve $B_{1/2}$'de $|v^*(x) - v^*(y)| \le C |x - y|^\gamma$ elde ederiz.

*Enerjinin büyümesi.* $y_0 \in B_{1/4}^+$ ve $0 < r \le \frac18$ olsun. @lem:edg-caccioppoli lemmasını $B_{2r}(y_0) \subset B_{1/2}$'de, $v^* - v^*(y_0)$'a ve onun negatifine, $0$ düzeyiyle, $B_r(y_0)$ üzerinde $\eta = 1$ ve $|\nabla \eta| \le \frac Cr$ ile uygularız. $B_{2r}(y_0)$ üzerinde $|v^* - v^*(y_0)| \le C r^\gamma$'dır. Sağdaki birinci terim en çok $C r^{-2} \, r^{n + 2\gamma}$'dır. İkinci terimde $\delta = \frac12$ ve $N_{2r} \le C r^{1/2} \, r^{n/q}$'dur, dolayısıyla bu terim en çok $C r^{2n/q} \, r^{n - 2n/q} = C r^n$'dir. Birlikte
$$ \int_{B_r(y_0) \cap B_1^+} |\nabla \partial_k w|^2 \, dy \le C r^{n - 2 + 2\gamma} \qquad \text{şunun için: } k < n . $$ {#eq:eql-energy-growth}

*Sınıra dik türev.* $z = \partial_n w$ olsun. $\sum_i \partial_i \big( P_i(y, \nabla w) \big) = 0$ denklemi $B_1^+$'nın her noktasında sağlanır. Bu, $\sum_{i,j} A_{ij} \, \partial_{ij} w + \sum_i (\partial_{y_i} P_i)(y, \nabla w) = 0$ der. $A_{nn}$ sayısı en az $A$'nın en küçük özdeğeridir, dolayısıyla $\partial_{nn} w$ için çözebiliriz:
$$ |\partial_{nn} w| \le C \Big( 1 + \sum_{k < n} |\nabla \partial_k w| \Big) . $$
Demek ki $w$'nin her ikinci türevi için @eq:eql-energy-growth sınırı ve $\int_{B_r(y_0) \cap B_1^+} |\nabla z|^2 \le C r^{n - 2 + 2\gamma}$ geçerlidir. $y_n < 0$ için $z^*(y) = z(Sy)$ ve $y_n \ge 0$ için $z^* = z$ olsun. Bu fonksiyon Lipschitz'dir. $y_0 \in B_{1/4}^+$ için yansıtma, $B_r(y_0)$'ın alt parçasını üst parçasının içine götürür. Demek ki $z^*$'nin $B_r(y_0)$'daki enerjisi, $z$'nin üst parçadaki enerjisinin en çok iki katıdır. @cor:esm-sobolev-poincare sonucundaki Poincaré eşitsizliği şunu verir:
$$ J(z^*, B_r(y_0)) \le C r^2 \int_{B_r(y_0)} |\nabla z^*|^2 \, dy \le C r^{n + 2\gamma} \qquad \text{şunların hepsi için: } y_0 \in B_{1/4}^+ , \ r \le \tfrac18 . $$
Şimdi @thm:esc-campanato, açık $B_{1/2}$ kümesi, $V = B_{1/4}^+$ ve $R_0 = \frac18$ ile, $|x - y| \le \frac1{16}$ olan $x, y \in B_{1/4}^+$ için $|z(x) - z(y)| \le C |x - y|^\gamma$ der. Daha büyük uzaklıklar için bu, $|z| \le C$'den çıkar.

*Sonuç.* Demek ki $\nabla w$'nin tamamı $B_{1/4}^+$'da $C$ türünden bir sınırla Hölder süreklidir. Aynısı $\Phi(B_{1/4}^+)$'da $\nabla u = \big( E^{\mathsf T} (\nabla w + \nabla \hat g) \big) \circ \Phi^{-1}$ için de doğrudur. $\Phi(B_{1/4})$ kümelerinin sonlu sayıda olanı $\partial U$'yu örter. Bunlar, bir $d > 0$ için, $\partial U$'ya uzaklığı en çok $3d$ olan bütün noktaları da örter. $d$'yi, böyle her $x$ noktası için kümelerden biri $\bar U \cap B_d(x)$'i içerecek biçimde küçültürüz. $x, y \in U$ olsun. $|x - y| \ge d$ ise $|\nabla u(x) - \nabla u(y)| \le 2K d^{-\gamma} |x - y|^\gamma$'dır. $|x - y| < d$ ise ve $x$'in $\partial U$'ya uzaklığı en çok $3d$ ise kümelerden birindeki kestirimi kullanırız. Öteki durumda $B_{2d}(x) \subset U$'dur ve içerideki kestirimi kullanırız. $\gamma$ olarak sonlu sayıdaki üslerin en küçüğünü alırız. Son olarak @cor:eql-unique gereğince $|u| \le \max |g|$'dir.
:::

$g$ fonksiyonu iki türevin sınırları aracılığıyla işin içine girer ve $0 \le t \le 1$ ile $tg$ için bu sınırlar daha büyük değildir. Demek ki tek bir $\gamma$ ve tek bir $C$, @eq:eql-gradient-bound içindeki bütün problemlere aynı anda hizmet eder.

::: example ex:eql-film-constants (Sabitler bir zar için ne yapar?)
Minimal yüzey denklemi ve $|\nabla u| \le K$ için sayılar $a_0 = (1 + K^2)^{-3/2}$ ve $a_1 = 1$'dir (@ex:edg-area). $\frac{a_1}{a_0}$ oranı $K = 2$ için $11.2$, $K = 10$ için $1015$'tir. Oran büyüdükçe teoremdeki $\gamma$ üssü $0$'a yakınsar. Bunun zararı yoktur. Herhangi bir $\gamma > 0$ Schauder teorisini başlatır ve sonunda $u$ sınıra kadar pürüzsüzdür.
:::

::: pitfall
İnsan, eğri bir sınırda $\partial_k u$ türevini almaya heveslenir. Ama $\partial_k u$'nun, $g = 0$ için bile, bilinen sınır değerleri yoktur: orada $\nabla u$, bilinmeyen bir çarpanla, normal vektörün bir katıdır. Düzleştirmeden sonra sınır *boyunca* türevler $0$'dır. Bunun bedeli $F_k$ alanıdır ve Bölüm 9 ona izin verir.
:::

::: check chk:eql-gradient-holder
1. @eq:eql-derivative için Bölüm 6'nın Schauder kestirimlerini neden kullanamayız?
2. İspat $|\nabla u| \le K$'yi nerede kullanır?
3. $\partial_n w$'nin tek fonksiyon olacak biçimde yansıtılması neden işlemez?
4. $u$, bütün $\mathbb{R}^n$'de $|\nabla u| \le K$ ile @eq:eql-divergence denklemini çözsün. $u$'nun afin olduğunu gösterin.
:::
