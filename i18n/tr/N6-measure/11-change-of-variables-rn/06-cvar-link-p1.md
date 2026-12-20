---
title: "Bağlantı: dönüştürülmüş değişkenlerin yoğunlukları"
source: content/N6-measure/11-change-of-variables-rn/06-cvar-link-p1.md
source_hash: "1ea10253"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, düzlemde bir değişken değiştirme için $T(X, Y)$'nin yoğunluğunu (@thm:jd-change-of-variables), bir toplamın yoğunluğunu bir evrişim olarak (@thm:convolution-density) ve Box-Muller yöntemini (@thm:box-muller) bulmuştu. Bu kısım üçünü de @thm:cvar-change-of-variables ile her boyutta ispatlar.

## $\varphi(X)$'in yoğunluğu {#sec:cvar-probability link=P1}

$\mathbb{R}^n$ içindeki bir [[random-vector|rastgele vektör]] $X$'in [[joint-density|yoğunluğu]], her $B$ Borel kümesi için $\mathbb{P}(X \in B) = \int_B f \, dm$ ise $f$'dir. Kutular, Borel kümelerini üreten bir π-sistemi oluşturur. Bu yüzden @prop:salg-sigma-finite-uniqueness gereğince, @def:joint-density içindeki gibi, bu eşitliğin kutular için doğru olması yeterlidir.

::: proposition prop:cvar-density (Dönüştürülmüş bir vektörün yoğunluğu)
$U, V \subseteq \mathbb{R}^n$ açık olsun, $\varphi : U \to V$ bir $C^1$ difeomorfizma olsun ve $X$, $U$ dışında $0$ olan bir $f$ yoğunluğuna sahip olsun. O zaman $Y = \varphi(X)$ şu yoğunluğa sahiptir:
$$ g(y) = f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)| \quad (y \in V) , \qquad g = 0 \text{, şu kümenin dışında: } V . $$
:::

::: proof
$U$ dışında $f = 0$ olduğundan $\mathbb{P}(X \notin U) = 0$ olur. Yani hemen hemen kesin olarak $X \in U$ ve $Y = \varphi(X)$ hemen hemen kesin olarak tanımlıdır. $\psi = \varphi^{-1}$ olsun ve $B$ bir Borel kümesi olsun. O zaman $\mathbb{P}(Y \in B) = \mathbb{P}(X \in \psi(B \cap V)) = \int_U f \, \mathbf{1}_{\psi(B \cap V)} \, dm$ olur. @eq:cvar-cov eşitliğini $\psi : V \to U$ difeomorfizmasına uygulayın. $\mathbf{1}_{\psi(B \cap V)} \circ \psi = \mathbf{1}_{B \cap V}$ olduğundan integral $\int_{B \cap V} (f \circ \psi) |\det D\psi| \, dm = \int_B g \, dm$ olur.
:::

$X$ ve $Y$, yoğunlukları $f_X$ ve $f_Y$ olan [[independent-random-variables|bağımsız]] değişkenler olsun. @thm:independence-product-density gereğince $(X, Y)$ vektörünün yoğunluğu $f_X(x) f_Y(y)$'dir. $\varphi(x, y) = (x + y, y)$ doğrusal dönüşümü için $\det D\varphi = 1$ ve ters dönüşüm $(s, y) \mapsto (s - y, y)$'dir. Böylece $(X + Y, Y)$ vektörünün yoğunluğu $f_X(s - y) f_Y(y)$ olur ve Tonelli teoremi gereğince $X + Y$ şu yoğunluğa sahiptir:
$$ f_{X+Y}(s) = \int_{\mathbb{R}} f_X(s - y) f_Y(y) \, dy = (f_X * f_Y)(s) , $$
yani @def:fub-convolution içindeki [[convolution|evrişim]] elde edilir. Bu, @thm:convolution-density teoremini bütün yoğunluklar için ispatlar.

::: proposition prop:cvar-box-muller (Box-Muller yöntemi)
$U_1$ ve $U_2$, $(0, 1)$ üzerinde bağımsız ve düzgün dağılımlı olsun ve şunları tanımlayın:
$$ X = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Y = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
O zaman $X$ ve $Y$ bağımsızdır ve [[standard-normal-distribution|standart normal dağılımlıdır]].
:::

::: proof
$\varphi(u_1, u_2) = \sqrt{-2 \ln u_1} \, (\cos 2\pi u_2, \sin 2\pi u_2)$ dönüşümü, $(u_1, u_2) \mapsto (\sqrt{-2 \ln u_1}, 2\pi u_2)$ dönüşümünden sonra kutupsal $P$ dönüşümünün uygulanmasıdır. Bu yüzden $(0, 1)^2$ kümesini, $\{ (x, 0) : x \ge 0 \}$ yarı doğrusu çıkarılmış düzleme gönderen bir $C^1$ difeomorfizmadır ve tersi $u_1 = e^{-(x^2 + y^2)/2}$ ile verilir. $\rho = \sqrt{-2 \ln u_1}$ için $\frac{d\rho}{du_1} = -\frac{1}{\rho u_1}$ olduğundan şunu buluruz:
$$ \det D\varphi(u_1, u_2) = \rho \cdot \Big( -\frac{1}{\rho u_1} \Big) \cdot 2\pi = -\frac{2\pi}{u_1} . $$
$(U_1, U_2)$ vektörünün yoğunluğu $(0, 1)^2$ üzerinde $1$'dir. @prop:cvar-density gereğince $(X, Y)$ vektörünün yoğunluğu, sıfır ölçülü bir yarı doğru dışında, $\frac{u_1}{2\pi} = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$'dir. Bu, iki standart normal yoğunluğun çarpımıdır. Dolayısıyla @thm:independence-product-density gereğince $X$ ve $Y$ bağımsızdır ve standart normal dağılımlıdır.
:::

@fig:cvar-box-muller içindeki resim, dönüşümü $300$ nokta üzerinde gösterir.

::: figure fig:cvar-box-muller {fig=n6-cvar-box-muller width=0.9}
Solda: birim karede düzgün dağılmış $300$ nokta $(u_1, u_2)$ ve $u_1 = \frac12$ ile $u_2 = \frac18$ doğruları. Sağda: bu noktaların Box-Muller dönüşümü altındaki görüntüleri. $u_1 = \frac12$ doğrusu yarıçapı $\sqrt{2 \ln 2} \approx 1.18$ olan çembere, $u_2 = \frac18$ doğrusu ise $y = x > 0$ yarı doğrusuna gider. $u_1 > \frac12$ olan noktalar çemberin içine düşer.
:::

::: check chk:cvar-link-p1
1. $X$, $(0, 1)$ üzerinde düzgün dağılımlı olsun. $Y = e^X$ değişkeninin yoğunluğunu bulun.
2. $X$ ve $Y$, $(0, 1)$ üzerinde bağımsız ve düzgün dağılımlı olsun. $X + Y$ değişkeninin yoğunluğunu bulun.
3. Box-Muller yönteminde $\mathbb{P}(X^2 + Y^2 \le 2 \ln 2)$ değerini bulun.
:::
