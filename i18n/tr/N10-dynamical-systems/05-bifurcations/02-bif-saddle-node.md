---
title: Eyer-düğüm teoremi
source: content/N10-dynamical-systems/05-bifurcations/02-bif-saddle-node.md
source_hash: "00c8c392"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N4'teki eyer-düğüm çatallanması, denge noktalarının ortaya çıkmasının ve yok olmasının tipik yoludur: ikisi birbirine yaklaşır, buluşur ve kaybolur. Dönüşümlerde aynı olaya **katlanma çatallanması** (fold bifurcation) denir: $f_\mu$ grafiği köşegene teğet olur, ona değer ve ondan ayrılır (@fig:bif-fold-map). Bu kısım dönüşümler için testi ispatlar, iki sabit noktanın çarpanlarını hesaplar ve testin daha yüksek boyutta nasıl uygulandığını açıklar.

## Dönüşümler için test

::: theorem thm:bif-saddle-node (Dönüşümler için eyer-düğüm teoremi)
$f(x, \mu)$, bir aralığın dönüşümlerinden oluşan $C^2$ bir aile olsun ve şu koşullar sağlansın:
$$ f(0, 0) = 0 , \qquad f_x(0, 0) = 1 , \qquad f_{xx}(0, 0) \ne 0 , \qquad f_\mu(0, 0) \ne 0 . $$ {#eq:bif-fold-test}
O zaman öyle $\varepsilon, \delta > 0$ sayıları ve $(-\delta, \delta)$ üzerinde şu koşulları sağlayan bir $C^2$ $\rho$ fonksiyonu vardır:
$$ \rho(0) = 0 , \qquad \rho'(0) = 0 , \qquad \rho''(0) = -\frac{f_{xx}(0, 0)}{f_\mu(0, 0)} , $$ {#eq:bif-fold-curve}
ve $|x| < \delta$, $|\mu| < \varepsilon$ için $x$ noktası ancak ve ancak $\mu = \rho(x)$ ise $f_\mu$ dönüşümünün bir sabit noktasıdır. Yani $\mu = 0$ değerinin bir yanında $f_\mu$ dönüşümünün $0$ yakınında iki sabit noktası vardır, öbür yanında hiç yoktur. $x$ sabit noktasının çarpanı şudur:
$$ f_x(x, \rho(x)) = 1 + f_{xx}(0, 0) \, x + o(x) , $$ {#eq:bif-fold-multipliers}
bu yüzden küçük $x \ne 0$ için iki sabit noktadan biri çeker, öbürü iter.
:::

::: proof
$f_\mu$ dönüşümünün sabit noktaları, $G(x, \mu) = f(x, \mu) - x$ fonksiyonunun sıfırlarıdır. Burada $G(0, 0) = 0$, $G_x(0, 0) = 0$, $G_{xx}(0, 0) = f_{xx}(0, 0) \ne 0$ ve $G_\mu(0, 0) = f_\mu(0, 0) \ne 0$ olur. Bunlar, $f(r, y) = G(y, r)$, $r = \mu$ ve $y = x$ alınarak yazılan $y' = f(r, y)$ denklemi için @prop:foe-saddle-node içindeki koşullardır. O önermenin ispatı, $G = 0$ denklemini $\mu = \rho(x)$ için çözmek üzere @thm:bder-implicit-function teoremini uygular. $G$ fonksiyonu $C^2$ olduğundan $\rho$ da $C^2$ olur. Sonra $G(x, \rho(x)) = 0$ eşitliğinin iki kez türevini alarak @eq:bif-fold-curve sonucuna varır. $\rho''(0) \ne 0$ olduğundan $\rho$ fonksiyonunun $0$ noktasında kesin bir ekstremumu vardır. Bu minimumsa $\rho(x) = \mu$ denkleminin küçük $\mu > 0$ için $0$ yakınında iki çözümü vardır, $\mu < 0$ için hiç çözümü yoktur. Maksimum ise tersi olur.

Çarpanlar için: $f_x$ fonksiyonu $C^1$ olduğundan $f_x(x, \mu) = 1 + f_{xx}(0, 0)x + f_{x\mu}(0, 0)\mu + o(|x| + |\mu|)$ yazılır. $\mu = \rho(x) = O(x^2)$ eğrisi üzerinde bu, @eq:bif-fold-multipliers sonucunu verir. Küçük $x \ne 0$ için çarpan, $0$ noktasının bir yanında $(0, 1)$ aralığındadır, öbür yanında $1$'i aşar. @thm:orb-attracting ve @prop:orb-repelling gereğince birinci sabit nokta çeker, ikincisi iter.
:::

Akış sürümü, $f_x(0, 0) = 1$ yerine $f_x(0, 0) = 0$ alınmış hâliyle @prop:foe-saddle-node önermesinin kendisidir: yine $\rho''(0) = -f_{xx}/f_\mu$ olur ve iki denge noktasının özdeğerleri, zıt işaretli $f_{xx}(0, 0) \, x + o(x)$ değerleridir. @fig:bif-opening (a) içindeki $x' = \mu - x^2$ modelinde eğri tam olarak $\rho(x) = x^2$ olur.

::: example ex:bif-exp-fold ($x \mapsto \mu e^x$ dönüşümünün bir katlanması)
$\mu > 0$ için $f(x, \mu) = \mu e^x$ olsun. Bir sabit nokta $\mu e^x = x$ denklemini, yani $\mu = x e^{-x}$ denklemini sağlar. Bu yüzden sabit noktalar eğrisi, yalnızca katlanma yakınında değil bütün doğru üzerinde $\rho(x) = x e^{-x}$ fonksiyonunun grafiğidir. Türevi $(1 - x)e^{-x}$, $\mu = 1/e$ olan $x = 1$ noktasında sıfır olur. $(1, 1/e)$ noktasında $f = 1$, $f_x = \mu e^x = 1$, $f_{xx} = 1$ ve $f_\mu = e^x = e$ olur. Yani nokta $(1, 1/e)$ noktasına taşındığında @eq:bif-fold-test sağlanır ve @eq:bif-fold-curve, $\rho''(1) = -1/e$ olduğunu öngörür. Gerçekten de $\rho''(x) = (x - 2)e^{-x}$ ifadesi $x = 1$ için $-1/e$ verir.

$0 < \mu < 1/e$ için $x_- < 1 < x_+$ olan iki sabit nokta vardır, $\mu > 1/e$ için hiç yoktur. Bir sabit noktada çarpan $\mu e^x = x$ olur, yani burada @eq:bif-fold-multipliers kesindir: $0 < x_- < 1$ olduğundan $x_-$ çeker, $x_+$ iter. $\mu = 0.3$ için sabit noktalar $x_- = 0.4894$ ve $x_+ = 1.7813$ olur. $\mu > 1/e$ için grafik köşegenin üstünde kalır ve her yörünge artarak sonsuza ıraksar (@fig:bif-fold-map).
:::

::: figure fig:bif-fold-map {fig=n10-bif-fold-map width=0.62}
$x \mapsto \mu e^x$ dönüşümünün ve köşegenin grafikleri: $\mu = 0.3$ (iki sabit nokta, çeken olan dolu, iten olan içi boş), $\mu = 1/e$ ($x = 1$ noktasında teğet) ve $\mu = 0.39$ (sabit nokta yok). $\mu = 0.39$ için $0$ noktasının yörüngesinin örümcek ağı, $x = 1$ yakınındaki boşluktan yavaşça geçer ve $[0.5, 1.5]$ aralığında $11$ adım atar.
:::

Katlanmayı biraz geçmiş bir $\mu$ için bir yörünge, grafikle köşegen arasındaki dar boşluktan yine yavaşça geçer. $(1, 1/e)$ yakınında $x = 1 + u$ ve $\mu = 1/e + \nu$ alın. O zaman $f(x) - x = e\nu + \frac12 u^2 + O(|\nu u| + |u|^3)$ olur, yani her adım $u$ değerini yaklaşık $e\nu + \frac12 u^2$ kadar kaydırır. $u' = e\nu + \frac12 u^2$ akışı bütün doğruyu şu sürede geçer:
$$ \int_{-\infty}^{\infty} \frac{du}{e\nu + \frac12 u^2} = \pi \sqrt{\frac{2}{e\nu}} , $$
bu süre $\nu \to 0$ iken $\nu^{-1/2}$ gibi büyür. $\mu = 0.39$ için $0$ noktasının yörüngesi $[0.5, 1.5]$ aralığında $11$ adım harcar ve akış $[-\frac12, \frac12]$ aralığını geçmek için $11.1$ süreye ihtiyaç duyar. Aynı karekök, @prop:bif-snic-period içindeki periyotta yeniden karşımıza çıkar.

## Daha yüksek boyut

$f(x, \mu)$, $\mathbb{R}^n$ uzayının dönüşümlerinden oluşan bir aile olsun. $f_0$ dönüşümünün bir $0$ sabit noktası olsun ve burada $D_x f_0(0)$ matrisinin basit bir $1$ özdeğeri olsun, birim çember üzerinde başka özdeğeri olmasın. O zaman katlanma özvektör doğrultusunda gerçekleşir ve öbür doğrultular yalnızca çeker ya da iter. Bunu kesinleştirmek için parametreyi bir değişken olarak ekleyin. $\mathbb{R}^{n + 1}$ uzayının $F(x, \mu) = (f(x, \mu), \mu)$ dönüşümünün $(0, 0)$ sabit noktası vardır ve buradaki türevinin $1$ özdeğeri iki kez bulunur: bir kez özvektör boyunca, bir kez $\mu$ doğrultusunda. Merkez manifoldu teoremine göre (@thm:stm-center-manifold ve onu izleyen, teoremin dönüşümler için de geçerli olduğunu belirten not) $(0, 0)$ noktasından geçen, bu doğrultulara teğet, $2$ boyutlu ve yerel olarak değişmez bir yüzey vardır. Bu yüzey üzerinde $\mu$ yörüngeler boyunca sabittir, yani yüzey her $\mu$ için bir eğriden oluşan bir ailedir ve $F$ dönüşümü bu eğriler üzerinde tek boyutlu bir $x_c \mapsto g(x_c, \mu)$ ailesine kısıtlanır. $0$ yakınındaki bütün sabit noktalar merkez manifoldu üzerindedir, çünkü $0$ yakınındaki her sınırlı yörünge oradadır [@kuznetsov2004, Kısım 5.1]. Bu yüzden $g$ dönüşümüne uygulanan @thm:bif-saddle-node teoremi, $f_\mu$ dönüşümünün $0$ yakınındaki bütün sabit noktalarını betimler. $g$ fonksiyonunun türevleri, dönüşümün değişmezlik denklemine uygulanan @eq:stm-center-equation kuvvet serisi yöntemiyle $f$ fonksiyonunun türevlerinden elde edilir.

::: example ex:bif-henon-fold (Hénon dönüşümünün katlanması)
$0 < b < 1$ olmak üzere $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ Hénon dönüşümünde bir sabit noktada $y = bx$ ve $ax^2 + (1 - b)x - 1 = 0$ olur. $a \ne 0$ için kökler $(1 - b)^2 + 4a \ge 0$ iken gerçektir. Bu yüzden $a_0 = -(1 - b)^2/4$ olmak üzere $a > a_0$ ve $a \ne 0$ için iki sabit nokta vardır, $a < a_0$ için hiç yoktur. $a = a_0$ iken çift kök $x_0 = 2/(1 - b)$ olur ve
$$ \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix} $$
Jacobi matrisinin karakteristik polinomu $\lambda^2 + 2ax\lambda - b$ olur. $(x_0, a_0)$ noktasında bu polinom $\lambda^2 - (1 - b)\lambda - b = (\lambda - 1)(\lambda + b)$ olur. Demek ki çarpanlar $1$ ve $-b$ değerleridir. Katlanma $1$ özdeğerinin özvektörü boyunca gerçekleşir, $-b$ doğrultusu ise büzülür. $b = 0.3$ için katlanma $a_0 = -0.1225$ değerindedir.
:::

::: check chk:bif-saddle-node
1. $x \mapsto x + \mu - x^2$ dönüşümünün $(0, 0)$ noktasında @eq:bif-fold-test koşullarını sağladığını gösterin ve $\rho$ fonksiyonunu tam olarak bulun.
2. $\mu = 0.2$ için $x \mapsto \mu e^x$ dönüşümünde hangi sabit nokta çeker ve çarpanı kaçtır?
3. @thm:bif-saddle-node teoremi, $x \mapsto \mu x(1 - x)$ dönüşümü için $(0, 1)$ noktasında neden uygulanamaz?
:::
