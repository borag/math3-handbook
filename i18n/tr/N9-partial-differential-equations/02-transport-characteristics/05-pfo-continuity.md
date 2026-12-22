---
title: "Korunan nicelikler"
source: content/N9-partial-differential-equations/02-transport-characteristics/05-pfo-continuity.md
source_hash: "3decfefd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Taşıma denklemi değerleri taşır: $u$ sayısı bir parçacığın yolu üzerinde aynı kalır. Bir yoğunluk ise farklı davranır. Parçacıklar sıkışırsa, hiç parçacık eklenmediği hâlde yoğunluk artar. Sabit kalan nicelik toplam kütledir.

$\rho(x, t)$, $b(x)$ hız vektörüyle hareket eden bir maddenin yoğunluğu olsun. N2'nin denge yasası [[continuity-equation]]ni verir:
$$ \rho_t + \operatorname{div}(\rho b) = 0 . $$ {#eq:pfo-continuity}
Çarpım kuralı gereğince bu, $\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$'dur. Demek ki kaynağı olan bir taşıma denklemidir ve iki denklem ancak ve ancak $(\operatorname{div} b) \rho = 0$ ise çakışır. Bir parçacığın yolu boyunca $z(t) = \rho(\varphi_t(\xi), t)$ şunu sağlar:
$$ z' = -(\operatorname{div} b)(\varphi_t(\xi)) \, z . $$ {#eq:pfo-density-ode}
Yayılan bir akış yoğunluğu küçültür.

[[liouville-formula|Liouville formülü]] çözüme geometrik bir biçim verir. $J_t(\xi) = \det D\varphi_t(\xi)$, akışın Jacobi determinantı olsun. $\xi$'deki küçük bir hacmin $t$ anında ne kadar büyümüş olduğunu söyler ve şu geçerlidir:
$$ J_t(\xi) = \exp \int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds > 0 . $$ {#eq:pfo-jacobian}

::: proposition prop:pfo-continuity (Bir akışın taşıdığı yoğunluk) {lean="none: needs the Liouville formula for the Jacobian of a flow, which Mathlib does not have"}
$b \colon \mathbb{R}^n \to \mathbb{R}^n$, $C^2$ sınıfından olsun, $x' = b(x)$'in her maksimal çözümü her zaman için var olsun ve $\rho_0 \in C^1(\mathbb{R}^n)$ olsun. O zaman @eq:pfo-continuity denkleminin, $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından ve $\rho(x, 0) = \rho_0(x)$ olan tek bir $\rho$ çözümü vardır; bu çözüm şudur:
$$ \rho(x, t) = \rho_0\big( \varphi_{-t}(x) \big) \, J_{-t}(x) , \qquad J_{-t}(x) = \det D\varphi_{-t}(x) . $$ {#eq:pfo-density}
$A \subseteq \mathbb{R}^n$ ölçülebilirse ve $\rho_0$, $A$ üzerinde integrallenebilirse şu geçerlidir:
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho_0(\xi) \, d\xi \qquad (t \ge 0) . $$ {#eq:pfo-mass}
:::

::: proof
Teklik. $\rho$ bir çözüm olsun. @eq:pfo-density-ode ve @eq:pfo-jacobian gereğince şu elde edilir:
$$ \rho(\varphi_t(\xi), t) = \rho_0(\xi) \exp \Big( -\int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds \Big) = \frac{\rho_0(\xi)}{J_t(\xi)} . $$ {#eq:pfo-density-along}
$\varphi_{-t} \circ \varphi_t$ birim dönüşüm olduğundan zincir kuralı $J_{-t}(\varphi_t(\xi)) J_t(\xi) = 1$ verir. $x = \varphi_t(\xi)$ ile bu, @eq:pfo-density eşitliğidir.

Varlık. $k = 2$ ile @cor:dep-ck gereğince $(t, \xi) \mapsto \varphi_t(\xi)$ dönüşümü $C^2$ sınıfındandır. Demek ki birinci türevlerin bir polinomu olan $J_{-t}(x)$, $(x, t)$'ye göre $C^1$ sınıfındandır ve @eq:pfo-density fonksiyonu $C^1$ sınıfındandır. $t = 0$'daki değeri $\rho_0$'dır ve @eq:pfo-density-along eşitliğini sağlar. @eq:pfo-density-along eşitliğinin $t$'ye göre türevini alın: $(\varphi_t(\xi), t)$ noktasında $\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$ elde ederiz. $t \ge 0$ olan her nokta bu biçimdedir.

Kütle. $\varphi_t$ dönüşümü, $\mathbb{R}^n$'nin $J_t > 0$ olan bir $C^1$ difeomorfizmidir. @thm:cvar-change-of-variables ve @eq:pfo-density-along gereğince şu elde edilir:
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho(\varphi_t(\xi), t) \, J_t(\xi) \, d\xi = \int_A \rho_0(\xi) \, d\xi . $$
:::

Burada $b$ neden $C^2$ sınıfındandır da @thm:pfo-transport teoreminde yalnızca $C^1$ sınıfındandır? Çözüm, akışın bir türevini içerir. $b$ yalnızca $C^1$ sınıfındansa, $J_t$ süreklidir ama $x$'e göre türevi olmayabilir; o zaman $\rho$, $C^1$ sınıfından olmayabilir. @eq:pfo-mass formülü, @eq:pfo-density eşitliğindeki $\rho$ için yine geçerlidir.

$A$ kümesi parçacıklarla birlikte hareket eder. Demek ki @eq:pfo-mass, bir bulutun biçimi değişirken kütlesinin değişmediğini söyler.

::: example ex:pfo-compress (Sıkıştıran bir akış)
$n = 1$ ve $b(x) = -x$ olsun. Her parçacık, $\varphi_t(\xi) = e^{-t}\xi$ ve $J_t = e^{-t}$ ile, $0$'a doğru hareket eder. Demek ki şu elde edilir:
$$ \rho(x, t) = e^{t} \rho_0(e^{t} x) . $$
Aynı $b$ ile taşıma denkleminin çözümü, çarpan olmadan, $u(x, t) = g(e^t x)$'tir. @fig:pfo-density içindeki resimde yoğunluk $\rho_0(x) = e^{-x^2}$ olarak başlar. $-1$ ile $1$ arasındaki bulut, $-e^{-t}$'den $e^{-t}$'ye uzanan aralığa küçülür ve kütlesi $\int_{-1}^{1} e^{-x^2} dx = 1.4936$ kalır.
:::

::: figure fig:pfo-density {fig=n9-pfo-density width=0.9}
@ex:pfo-compress örneğinin $\rho = e^t \rho_0(e^t x)$ yoğunluğu, $t = 0$, $0.5$ ve $1$'de. Boyalı bölgeler, $[-1, 1]$ içinde başlayan parçacıkların kütlesidir. Her bölgenin alanı $1.4936$'dır.
:::

$\operatorname{div} b = 0$ ise $J_t = 1$'dir: akış hacimleri korur (@prop:dep-volume) ve yoğunluk ile $u$ değeri aynı denkleme uyar. Böyle bir akışa sıkıştırılamaz denir. @ex:pfo-shear örneğinin kaymalı dönmesi bunlardan biridir. Orada $\mathbb{R}^n$ üzerindeki her $\int h(u(x, t)) \, dx$ integrali, var olduğunda, zamanda sabittir (@exr:pfo-square-integral).

::: check chk:pfo-continuity
1. $\mathbb{R}^3$ üzerinde $b(x) = x$ olsun. $J_t$'yi hesaplayın ve @eq:pfo-continuity denklemini çözün.
2. $n = 1$ olsun ve $\rho$, $\rho_0 > 0$ olan bir çözüm olsun. $\int_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} \rho \, dx$'in sabit olduğunu, @eq:pfo-continuity denkleminden ve uçları hareket eden bir integralin türevinden yola çıkarak gösterin.
3. $\mathbb{R}^2$ üzerindeki $b(x) = (x_2, -\sin x_1)$ alanı sıkıştırılamaz mıdır?
:::
