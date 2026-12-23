---
title: Parçalanışlar ve yakınsama
source: content/C1-numerical-analysis/08-iterative-methods/02-itm-splitting.md
source_hash: "76a6bda2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$Ax = b$ çözümü için bir tahminimiz $x$ olsun. Ayrıca $A$'ya yakın ama tersi kolay alınan bir $M$ matrisimiz olsun; örneğin $A$'nın köşegeni. $r = b - Ax$ artığı, tahminin sistemi çözmekten ne kadar uzak olduğunu ölçer. $e = x^{*} - x$ hatası $Ae = r$ sistemini çözer. Bunun yerine $M d = r$ sistemini çözer ve $x + d$'yi sonraki tahmin olarak alırız. $M = A$ ise bu, cevabı tek adımda verir. $M$ yalnızca $A$'ya yakınsa işlemi tekrarlarız.

## Parçalanışlar

::: definition def:itm-splitting (Parçalanış)
Bir kare $A$ matrisini, $M$ tersinir olmak üzere $A = M - N$ biçiminde yazmanın bir yoluna $A$'nın **matris parçalanışı** (splitting) denir. Parçalanışın yinelemesi şudur:
$$ M x_{k + 1} = N x_k + b , \qquad \text{yani} \qquad x_{k + 1} = x_k + M^{-1}(b - A x_k) , $$ {#eq:itm-splitting}
ve $G = M^{-1} N = I - M^{-1} A$ matrisine bu yinelemenin [yineleme matrisi]{.idx} denir.
:::

::: lean def:itm-splitting
:::

@eq:itm-splitting içindeki iki biçim, $N = M - A$ olduğu için aynıdır. $Ax^{*} = b$ ise $M x^{*} = N x^{*} + b$ olur, yani çözüm bir sabit noktadır. $e_k = x^{*} - x_k$ hatasını bulmak için iki denklemi birbirinden çıkarın:
$$ e_{k + 1} = G e_k , \qquad e_k = G^{k} e_0 . $$ {#eq:itm-error}
Her adım hatayı aynı matrisle çarpar. İki istek zıt yönlere çeker. $M$ matrisli bir sistemin çözümü ucuz olmalıdır, bu yüzden $M$ köşegen ya da üçgen olmalıdır. Ayrıca $G = I - M^{-1}A$ küçük olmalıdır, bu yüzden $M$, $A$'ya yakın olmalıdır.

Örnek: en basit seçim, bir $\tau > 0$ sayısı için $M = \tau^{-1} I$ almaktır. O zaman @eq:itm-splitting yinelemesi, $x_{k + 1} = x_k + \tau (b - A x_k)$ biçimindeki [Richardson yinelemesi]{.idx} olur. Richardson bunu 1910'da bir barajdaki gerilmeler için kullanmıştır [@richardson1911]. Yineleme matrisi $G = I - \tau A$'dır.

Karşı örnek: $M = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ ile $A = M - N$ yazımı, $N$ ne olursa olsun bir parçalanış değildir. Çünkü bu $M$ tekildir ve @eq:itm-splitting eşitliği $x_{k + 1}$'i tanımlamaz.

## Yineleme ne zaman yakınsar

::: theorem thm:itm-splitting-converges (Bir parçalanışın yakınsaması) {lean="none: Mathlib has Gelfand's formula in a Banach algebra, but not its form for the eigenvalues of a matrix and the bound with rho plus epsilon"}
$A = M - N$, tersinir bir matrisin parçalanışı ve $G = M^{-1} N$ olsun. @eq:itm-splitting yinelemesinin her $b$ ve her $x_0$ başlangıcı için $x^{*} = A^{-1} b$ çözümüne yakınsaması ancak ve ancak $\rho(G) < 1$ ise gerçekleşir. Bu durumda her $\varepsilon > 0$ için öyle bir $C$ sabiti vardır ki
$$ \lVert e_k \rVert \le C (\rho(G) + \varepsilon)^{k} \lVert e_0 \rVert \qquad \text{şu değerlerin her biri için: } k . $$
:::

::: proof
$\rho(G) < 1$ olsun ve $\rho(G) + \varepsilon < 1$ olacak şekilde $\varepsilon > 0$ alalım. Gelfand formülüne (@thm:man-gelfand) göre $\lVert G^{k} \rVert^{1/k} \to \rho(G)$ olur. Bu yüzden belli bir $k_0$'dan büyük her $k$ için $\lVert G^{k} \rVert \le (\rho(G) + \varepsilon)^{k}$ olur. $C$, 1 ile $k \le k_0$ için $\lVert G^{k} \rVert / (\rho(G) + \varepsilon)^{k}$ sayılarının en büyüğü olsun. O zaman @eq:itm-error sınırı verir ve $e_k \to 0$ olur.

Tersine, $\rho(G) \ge 1$ olsun. $\lambda$, $\lvert \lambda \rvert \ge 1$ olan bir özdeğer ve $v = a + \mathrm{i} c$ ($a, c$ gerçek) bir özvektör olsun. O zaman $G^{k} v = \lambda^{k} v$ ifadesi 0'a gitmez. $G^{k} v = G^{k} a + \mathrm{i}\, G^{k} c$ ve $G$ gerçek olduğundan, $G^{k} a$ ya da $G^{k} c$ 0'a gitmez. $x_0 = x^{*} - a$ ya da $x_0 = x^{*} - c$ alın. Böylece $e_k$'nin 0'a gitmediği gerçek bir başlangıç elde edersiniz.
:::

$\rho(G)$ sayısı yinelemenin [asimptotik hız]{.idx} ölçüsüdür: uzun vadede her adım hatayı yaklaşık $\rho(G)$ ile çarpar. Her adım yaklaşık $-\log_{10} \rho(G)$ ondalık basamak kazandırır ve $d$ basamak için gereken adım sayısı yaklaşık şudur:
$$ k \approx \frac{d \ln 10}{-\ln \rho(G)} $$ {#eq:itm-steps}
Küçük bir $\delta$ için $\rho(G) = 1 - \delta$ ise $-\ln \rho(G) \approx \delta$ olur ve adım sayısı yaklaşık $2.3 d / \delta$'dır. Sonraki kısımlarda ölçtüğümüz şey, $\delta = 1 - \rho(G)$ aralığıdır.

::: example ex:itm-richardson (En iyi Richardson adımı)
$A$, özdeğerleri $\lambda_1 \le \dots \le \lambda_n$ olan simetrik pozitif tanımlı bir matris olsun. $G = I - \tau A$ matrisinin özdeğerleri $1 - \tau\lambda_i$'dir, bu yüzden
$$ \rho(G) = \max(\lvert 1 - \tau\lambda_1 \rvert, \lvert 1 - \tau\lambda_n \rvert) . $$
$\tau$ sıfırdan büyüdükçe birinci terim azalır, ikinci terim artar. Yineleme $0 < \tau < 2/\lambda_n$ için yakınsar ve $\rho$, $1 - \tau\lambda_1 = \tau\lambda_n - 1$ olduğunda, yani $\tau = 2/(\lambda_1 + \lambda_n)$ iken en küçüktür. O zaman
$$ \rho(G) = \frac{\lambda_n - \lambda_1}{\lambda_n + \lambda_1} = \frac{\kappa - 1}{\kappa + 1} , \qquad \kappa = \frac{\lambda_n}{\lambda_1} . $$
Yani $1 - \rho \approx 2/\kappa$ olur. $\kappa \approx 1712$ olan $m = 64$'lük model problem için on basamak yaklaşık $2.3 \cdot 10 \cdot 1712 / 2 \approx 20\,000$ adım ister.
:::

Basit bir yineleme için $1 - \rho$ aralığı $1/\kappa$ mertebesindedir ve model problem için $\kappa \approx 0.4/h^{2}$'dir. $h$'yi yarıya indirmek bilinmeyen sayısını 4 ile, adım sayısını da 4 ile çarpar.

::: pitfall pit:itm-transient
Spektral yarıçap yalnızca uzun vadeyi anlatır. $\rho(G) < 1$ olan bir matris, hata küçülmeden önce onu birçok adım boyunca büyütebilir. Şu matris için
$$ G = \begin{pmatrix} 0.5 & 10 \\ 0 & 0.5 \end{pmatrix} , \qquad G^{k} = \begin{pmatrix} 0.5^{k} & 20 k \, 0.5^{k} \\ 0 & 0.5^{k} \end{pmatrix} , $$
$\rho(G) = 0.5$'tir, ama $\lVert G \rVert_\infty = 10.5$'tir ve $\lVert G^{k} \rVert_\infty$, $k \le 7$ için 1'in üstünde kalır. $e_0 = (0, 1)$ başlangıcı $e_1 = (10, 0.5)$ verir; hata on katına çıkar. Bu, $G$ normal olmaktan uzak olduğunda olur. $G$ simetrikse ya da iyi koşullu bir taban değişimiyle simetrik bir matrise benzerse, her $k$ için $\lVert G^{k} \rVert_2$, $\rho(G)^{k}$'ya yakındır.
:::

::: check chk:itm-splitting
1. Richardson yinelemesi için $M$, $N$ ve $G$ nedir?
2. Bir yinelemede $\rho(G) = 0.9$'dur. Altı basamak kazanmak için yaklaşık kaç adım gerekir?
3. $\rho(G) = 0$ ve $G \ne 0$ olan bir $2 \times 2$ matris $G$ bulun. Yinelemesi kaç adım ister?
:::
