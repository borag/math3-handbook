---
title: "Pürüzlü bir operatörün Green fonksiyonu"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/07-edg-green.md
source_hash: "d5357f7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pürüzlü bir ortamda bir nokta yükü

Hölder süreklilik bir çözümün iki değerini karşılaştırır. Burada, bir nokta kaynağı için aynı türden bir sonuç var. Bu kısımda $A$ matrisi simetriktir ve $n \ge 3$'tür. Sonuçları ifade ediyor, ispatlamıyoruz. Sonraki hiçbir bölüm onları kullanmaz.

::: example ex:edg-green-constant (Sabit bir matris)
$A$ sabit, simetrik ve pozitif tanımlı bir matris olsun. $x = A^{1/2} y$ yerine koyması $\operatorname{div}(A \nabla u)$'yu $y$'ye göre Laplasyene dönüştürür. Demek ki $\mathbb{R}^n$ üzerinde $-\operatorname{div}(A \nabla)$'nın temel çözümü şudur:
$$ \Phi_A(x) = \frac{1}{n (n - 2) \, \omega_n \sqrt{\det A}} \, \big( A^{-1} x \cdot x \big)^{\frac{2 - n}{2}} . $$ {#eq:edg-constant-green}
Düzey yüzeyleri elipsoitlerdir. $a_0 |\xi|^2 \le A \xi \cdot \xi \le a_1 |\xi|^2$ ise $\frac{|x|^2}{a_1} \le A^{-1} x \cdot x \le \frac{|x|^2}{a_0}$'dır. Demek ki $\Phi_A$, $|x|^{2-n}$'nin bir katı ile bir başka katı arasındadır ve çarpanlar yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır.
:::

Noktadan noktaya değişen bir matris için bir formül yoktur. Ama iki sınır ayakta kalır.

::: remark rem:edg-green (Green fonksiyonu için sınırlar)
$U$ sınırlı ve bağlantılı olsun. $U$'da $x \ne y$ için öyle tek bir $G_A(x, y) > 0$ fonksiyonu vardır ki her sınırlı $f$ için $-\operatorname{div}(A \nabla u) = f$'nin $u \in H_0^1(U)$ zayıf çözümü $u(x) = \int_U G_A(x, y) f(y) \, dy$'dir. Bu fonksiyon simetriktir ve $U$'da $x \ne y$ için
$$ c \, |x - y|^{2 - n} \le G_A(x, y) \le C \, |x - y|^{2 - n} , \qquad \text{soldaki eşitsizlik şu koşulla: } |x - y| \le \tfrac12 \operatorname{dist}(y, \partial U) . $$ {#eq:edg-green}
$c, C > 0$ sabitleri yalnızca $n$, $a_0$ ve $a_1$'e bağlıdır. Littman, Stampacchia ve Weinberger bu türden sınırları 1963'te ispatladılar [@littman1963]. @eq:edg-green biçiminde Grüter ve Widman'ın makalesindedirler [@gruterwidman1982].
:::

$u$'nun Hölder üssü $A$'ya bağlıdır ve çok küçük olabilir. Tekilliğin $2 - n$ üssü $A$'ya hiç bağlı değildir. Nedeni şudur. Bir birim yükün $y$ çevresindeki her küçük küreden geçen akısı $1$'dir ve Harnack eşitsizliği $G_A(\cdot, y)$'yi her $\{ |x - y| = r \}$ küresi üzerinde, sınırlı bir çarpan farkıyla, sabit yapar. Oradaki büyüklüğü $s(r)$ ise $r$ ve $2r$ yarıçapları arasındaki enerji yaklaşık $r^{n-2} s(r)^2$'dir. Aynı enerji, $G_A$'nın düşüşü çarpı akıdır, dolayısıyla yaklaşık $s(r)$'dir. $s(r)$ yaklaşık $r^{2-n}$ ise ikisi uyuşur.

## Aynı düzenli noktalar

Bir $x_0 \in \partial U$ sınır noktasına, çözüm her sürekli $g$ için $x_0$'da $g(x_0)$ değerini alıyorsa, $-\operatorname{div}(A \nabla)$ için *düzenli* denir. Wiener ölçütü (@rem:pgn-wiener) gereğince $\Delta$ için düzenli noktaları $E_j = \{ y \notin U : |y - x_0| \le 2^{-j} \}$ kümelerinin kapasiteleri belirler. Kompakt bir $E$ kümesi için
$$ \operatorname{cap}_A(E) = \inf \int_{\mathbb{R}^n} A \nabla v \cdot \nabla v \, dx , $$
olsun; burada $v$, $C_c^\infty(\mathbb{R}^n)$'de $E$ üzerinde $v \ge 1$ olan fonksiyonları dolaşır. $A = I$ için bu, N9'un kapasitesinin bir enerji biçimindeki hâlidir ve
$$ a_0 \operatorname{cap}(E) \le \operatorname{cap}_A(E) \le a_1 \operatorname{cap}(E) . $$ {#eq:edg-capacity}
Demek ki $\operatorname{cap}_A$ ve $\operatorname{cap}$ için Wiener serileri birlikte yakınsar ya da ıraksar. [@littman1963] içindeki bir başka teorem, Wiener ölçütünün $-\operatorname{div}(A \nabla)$ için de geçerli olduğunu söyler. Demek ki *bir nokta $-\operatorname{div}(A \nabla)$ için ancak ve ancak $\Delta$ için düzenliyse düzenlidir*. Belirli bir biçimdeki bir odanın tek bir malzemeyle soğuk noktası yoksa malzemelerin hiçbir karışımıyla da yoktur.

Kalın bir tümleyen, Wiener'in gerektirdiğinden çok daha fazlasıdır. $|E_j| \ge \theta \, 2^{-jn}$ ise $v$ fonksiyonları için @thm:esm-sobolev, $\operatorname{cap}(E_j) \ge c \, |E_j|^{(n-2)/n} \ge c' \, 2^{-j(n-2)}$ verir ve serinin her terimi en az $c'$'dür.

## Nash'in yolu

Nash, Hölder süreklilik üzerine teoremi farklı bir yoldan, $\partial_t u = \operatorname{div}(A \nabla u)$ ısı denklemi üzerinden buldu. $u$, onun $\mathbb{R}^n$ üzerinde, ısısı tek bir noktadan başlayan çözümü olsun: $u \ge 0$ ve bütün $t > 0$ için $\int u \, dx = 1$. $E(t) = \int u^2 \, dx$ olsun. O zaman
$$ E'(t) = -2 \int A \nabla u \cdot \nabla u \, dx \le -2 a_0 \lVert \nabla u \rVert^2 . $$
Nash eşitsizliği $\lVert v \rVert^{2 + 4/n} \le C \lVert \nabla v \rVert^2 \, \lVert v \rVert_{L^1}^{4/n}$ bunu $E' \le -c E^{1 + 2/n}$'ye dönüştürür. Demek ki $E(t) \le C t^{-n/2}$'dir. Bu, her ölçülebilir $A$ için, ısı çekirdeğinin azalmasıdır. @exr:edg-nash bu adımları ispatlar. Nash'in makalesinin zor parçası bir alt sınırdır: ısı ince bir kümede kalmaz. Bu sınırdan $u$'nun Hölder sürekli olduğunu çıkardı.

Aronson 1967'de resmi tamamladı [@aronson1967]. $p_t(x, y)$, $y$'de bir birim ısı başlarsa $x$'teki $t$ anındaki sıcaklık olsun. O zaman
$$ c \, t^{-n/2} e^{-|x - y|^2 / (ct)} \le p_t(x, y) \le C \, t^{-n/2} e^{-|x - y|^2 / (Ct)} . $$ {#eq:edg-aronson}
Demek ki ısı her pürüzlü ortamda, sabitler farkıyla, homojen bir ortamdaki gibi yayılır. Kalan bir yükün potansiyeli, bir nokta kaynağının verdiği ısının bütün anlar üzerinden toplamıdır. Her $b > 0$ için
$$ \int_0^\infty t^{-n/2} e^{-b r^2 / t} \, dt = b^{1 - n/2} \, \Gamma \big( \tfrac n2 - 1 \big) \, r^{2 - n} , $$ {#eq:edg-time-integral}
bu, $s = b r^2 / t$ ile görülür. Demek ki @eq:edg-aronson, bütün uzayda @eq:edg-green eşitsizliğinin iki $r^{2-n}$ sınırını verir.

::: check chk:edg-green
1. @eq:edg-constant-green içinde $A = 4I$ ve $n = 3$ olsun. $\Phi_A$'yı $\Phi$ ile karşılaştırın.
2. @eq:edg-green içindeki soldaki eşitsizlik neden $y$ üzerinde bir koşul gerektirir?
3. $E' = -c E^{1 + 2/n}$, $n = 3$ ise büyük $t$ için $t$'nin hangi kuvvetini verir?
4. @eq:edg-capacity, Lebesgue dikeninin ucunun her $A$ için düzensiz olduğunu gösterir mi?
:::
