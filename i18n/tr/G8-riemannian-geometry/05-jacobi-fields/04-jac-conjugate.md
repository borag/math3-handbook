---
title: "Eşlenik noktalar"
source: content/G8-riemannian-geometry/05-jacobi-fields/04-jac-conjugate.md
source_hash: "a7ebf635"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:jac-conjugate (Eşlenik nokta)
$\gamma \colon [0, b] \to M$ sabit olmayan bir jeodezik olsun ve $p = \gamma(0)$ ve $0 < t_0 \le b$ olsun. $\gamma$ boyunca $J(0) = 0$ ve $J(t_0) = 0$ olan bir $J \ne 0$ Jacobi alanı varsa $\gamma(t_0)$ noktasına **jeodezik boyunca eşlenik nokta** (conjugate point along a geodesic), $\gamma$ boyunca $p$'ye eşlenik, denir. Bu alanların uzayının boyutu, noktanın katlılığıdır. $p$'nin **eşlenik noktalar kümesi** (conjugate locus), $p$'den çıkan bütün jeodezikler üzerindeki ilk eşlenik noktaların kümesidir.
:::

*Katlılık en çok $n - 1$'dir.* $J(0) = 0$ olan Jacobi alanları, $J'(0)$'ın seçimi gereğince, boyutu $n$ olan bir uzay oluşturur. $t\gamma'(t)$ alanı bu uzaydadır ve yalnızca $0$'da sıfır olur. Dolayısıyla $t_0$'da da sıfır olan alanlar bir öz alt uzay oluşturur. @exr:jac-two-zeros gereğince bunlar $\gamma'$'ye ortogonaldir.

::: example ex:jac-sphere (Küreler ve öbür model uzaylar)
$n \ge 2$ olan $S^n$ üzerinde, $J(0) = 0$ ve $J \perp \gamma'$ olan alanlar, $E$ paralel olmak üzere, $\sin t \, E(t)$'dir. Bunların hepsi $t = \pi$'de sıfır olur, daha önce ise hiçbiri olmaz. Demek ki ilk eşlenik nokta $-p$'dir ve katlılığı, olabilecek en büyük değer olan $n - 1$'dir. $p$'nin eşlenik noktalar kümesi tek bir noktadır. $\mathbb{R}^n$'de ve $\mathbb{H}^n$'de $t$ ve $\sinh t$ fonksiyonlarının $0$'dan sonra sıfırı yoktur ve eşlenik nokta yoktur.
:::

## Üstel dönüşümün kritik değerleri

::: theorem thm:jac-conjugate-critical (Eşlenik noktalar)
1. $v \ne 0$ olan $v \in \mathcal{E}_p$ ve $\gamma(t) = \exp_p(tv)$ olsun. $\gamma(1)$ noktası $\gamma$ boyunca $p$'ye ancak ve ancak $d(\exp_p)_v$ tersinir değilse eşleniktir. Katlılığı $\dim \ker d(\exp_p)_v$'dir. Demek ki $p$'den çıkan bütün jeodezikler boyunca $p$'ye eşlenik olan noktalar, $\exp_p$'nin kritik değerleridir.
2. Bir $\gamma \colon [0, b] \to M$ jeodeziği boyunca $\gamma(0)$'ın yalnızca sonlu sayıda eşlenik noktası vardır.
:::

::: proof
1\. @prop:jac-dexp gereğince $w \in \ker d(\exp_p)_v$ ancak ve ancak $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı için $J(1) = 0$ ise geçerlidir. Dolayısıyla $w \mapsto J$, çekirdekten @def:jac-conjugate içindeki uzaya bir izomorfizmadır. $v = 0$'da türev birim dönüşümdür, dolayısıyla $0$ bir kritik nokta değildir.

2\. $|\gamma'| = 1$ varsayabiliriz. $E_1, \dots, E_{n-1}$, $\gamma$ boyunca, her $t$'de $\gamma'^\perp$'in ortonormal bir tabanını oluşturan paralel alanlar olsun. $J_c$, $J_c(0) = 0$ ve $J_c'(0) = E_c(0)$ olan Jacobi alanı olsun ve şöyle yazın:
$$ J_c(t) = \sum_a A_{ac}(t) \, E_a(t) . $$ {#eq:jac-matrix}
$(n-1) \times (n-1)$ boyutlu $A$ matrisi, simetrik $r = (\langle R_\gamma E_b, E_a \rangle)$ matrisiyle, $A'' + rA = 0$, $A(0) = 0$ ve $A'(0) = 1$ eşitliklerini sağlar. $w \in \mathbb{R}^{n-1}$ için $A(t)w$ vektörü, $J'(0) = \sum_c w_c E_c(0)$ olan alanın bileşenlerini tutar. Demek ki $\gamma(t_0)$ ancak ve ancak $\det A(t_0) = 0$ ise $p$'ye eşleniktir ve katlılık $m = \dim \ker A(t_0)$'dır.

*Bir özdeşlik.* @lem:jac-wronskian gereğince $A'^{\mathsf{T}} A - A^{\mathsf{T}} A'$'nün elemanları sabittir ve $t = 0$'da sıfırdır. Dolayısıyla
$$ A'^{\mathsf{T}} A = A^{\mathsf{T}} A' . $$ {#eq:jac-lagrange}

*Bir eşlenik noktanın yakınında.* $N = \ker A(t_0)$ ve $w \in N$ olsun. Her $u$ için @eq:jac-lagrange, $\langle A'(t_0) w, A(t_0) u \rangle = \langle A(t_0) w, A'(t_0) u \rangle = 0$ verir. Dolayısıyla $A'(t_0)$, $N$'yi $A(t_0)$'ın görüntüsünün ortogonal tümleyeninin içine götürür. $N$ üzerinde birebirdir, çünkü $A(t_0)w = 0$ ve $A'(t_0)w = 0$ olması alanı sıfır yapar. İki uzayın da boyutu $m$'dir, dolayısıyla $A'(t_0)$, $N$'yi tümleyenin üzerine götürür.

$\mathbb{R}^{n-1}$'in, $w_1, \dots, w_m \in N$ olan bir $w_1, \dots, w_{n-1}$ tabanını alın. $t \to t_0$ iken, $i \le m$ olan $\frac{1}{t - t_0} A(t) w_i$ vektörlerinin limitleri $A'(t_0) w_i$, $i > m$ olan $A(t) w_i$ vektörlerinin limitleri $A(t_0) w_i$'dir. Limitler doğrusal bağımsızdır. Buradan
$$ \det A(t) = (t - t_0)^m h(t) , \qquad \lim_{t \to t_0} h(t) \ne 0 , $$ {#eq:jac-order}
elde edilir ve $\det A$'nın $t_0$ yakınında başka sıfırı yoktur. $0$ yakınında $A(t) = t(1 + O(t))$'dir, dolayısıyla küçük $t > 0$ için sıfır yoktur. $\det A$'nın kompakt $[0, b]$ aralığındaki sıfırlarının yığılma noktası yoktur, dolayısıyla sonlu sayıdadırlar.
:::

## Eşlenik noktalar ve en kısa eğriler

Bölüm 3, kısa jeodeziklerin en kısa olduğunu gösterdi. Bölüm 7, bir jeodeziğin ilk eşlenik noktasından sonra en kısa olmadığını ispatlayacak. Ama bir jeodezik, hiçbir eşlenik noktanın bulunmadığı bir yerde de en kısa olmaktan çıkabilir.

::: example ex:jac-cylinder (Silindir)
$S^1 \times \mathbb{R}$ silindiri düzdür. Dolayısıyla Jacobi alanları paralel bir çatıda doğrusaldır ve eşlenik nokta yoktur. $\gamma$, $|\alpha| < \frac{\pi}{2}$ olmak üzere, çemberlerle $\alpha$ açısını yaparak silindirin çevresini dolaşsın. Yarım turdan sonra, $\pi/\cos\alpha$ uzunluğunda, $\alpha$ açısıyla öbür yönde dolaşan jeodezikle karşılaşır (@fig:jac-cylinder). İkisinin uzunluğu aynıdır. Bu noktadan sonra $\gamma$ en kısa değildir: buluşma noktasına kadar öbür jeodeziği, sonra $\gamma$'yı izleyin. Bu yolun bir köşesi vardır, dolayısıyla @cor:rgeo-shortest-is-geodesic sonucunun 2\. maddesi gereğince daha kısa bir yol vardır.
:::

::: figure fig:jac-cylinder {fig=g8-jac-cylinder width=0.8}
Yarıçapı $1$ olan silindir üzerinde $p$'den $q$'ya en kısa iki eğri. $q$ noktası karşıt doğru üzerinde, $1.6$ daha yüksektedir. Her eğrinin uzunluğu $\sqrt{\pi^2 + 1.6^2} = 3.526$'dır. Bunlardan birine yakın olan jeodezikler $q$'da bir araya gelmez, dolayısıyla $q$, $p$'ye eşlenik değildir.
:::

::: example ex:jac-spheroid (Bir sferoidin ekvatoru)
Yarı eksenleri $1, 1, c$ olan sferoit üzerinde ekvator, uzunluğu $2\pi$ olan bir jeodeziktir ve onun boyunca $K = 1/c^2$'dir (@ex:rcur-spheroid). $f'' + f/c^2 = 0$ denkleminin çözümü $c \sin(t/c)$'dir. Demek ki ilk eşlenik nokta $c\pi$ uzunluğundadır. $c = \frac{1}{2}$ için bu, ekvatorun dörtte biridir. $c = 2$ için tam bir turdur, ama yarım turdan sonra ekvatorun öbür yarısı da aynı kısalıktadır.
:::

## 2 boyutta zarf

$n = 2$ olsun ve $\gamma_\alpha$, $p$'den çıkan ve sabit bir yönle $\alpha$ açısını yapan birim hızlı jeodezik olsun. O zaman $J_\alpha = \partial_\alpha \gamma_\alpha(t)$, $J_\alpha(0) = 0$ ve $|J_\alpha'(0)| = 1$ olan bir Jacobi alanıdır. İlk sıfırı $\rho(\alpha) > 0$'ın her $\alpha$ için var olduğunu varsayın. Bir sıfırda $J_\alpha' \ne 0$'dır, dolayısıyla kapalı fonksiyon teoremi gereğince $\rho$ pürüzsüzdür. Eşlenik noktalar kümesi $c(\alpha) = \gamma_\alpha(\rho(\alpha))$ eğrisidir ve
$$ c'(\alpha) = J_\alpha(\rho(\alpha)) + \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) = \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) . $$ {#eq:jac-envelope}
Demek ki eşlenik noktalar kümesi her $\gamma_\alpha$ jeodeziğine değer: $p$'den çıkan jeodeziklerin zarfıdır (@fig:jac-conjugate). $\rho'$'nün işaret değiştirdiği yerde $c$ geri döner ve bir sivri noktası olur. Dolayısıyla sivri noktalar, $\rho$'nun kesin bir maksimum ya da minimum olduğu yönlere aittir.

::: figure fig:jac-conjugate {fig=g8-jac-conjugate width=1.0}
Yarı eksenleri $1$, $1.2$ ve $1.5$ olan elipsoidin bir noktasından çıkan jeodezikler, karşı taraftan bakıldığında. (a) Her jeodezik ilk eşlenik noktasına kadar çizilmiştir. Kalın eğri, dört sivri noktasıyla eşlenik noktalar kümesidir. (b) Eşlenik noktaya kadar olan $\rho(\alpha)$ uzunluğu. İki maksimumu ve iki minimumu vardır.
:::

Üç ekseni farklı olan bir elipsoit üzerinde, göbek noktası olmayan her noktanın eşlenik noktalar kümesinin tam olarak dört sivri noktası vardır. Bunu Itoh ve Kiyohara ispatladı [@itohkiyohara2004]. @exr:jac-four-cusps bunu test eder.

::: check chk:jac-conjugate
1. $S^n$'nin uzunluğu $5\pi$ olan bir büyük çemberi boyunca $p$'nin eşlenik noktalarını katlılıklarıyla bulun.
2. $\exp_p$, $B_\rho(0)$'dan görüntüsüne bir difeomorfizma olsun. Bu yuvarın bir noktası, yuvarın içindeki bir ışın boyunca $p$'ye eşlenik olabilir mi?
3. $2$ boyutta, $\rho(\alpha)$ sabitse eşlenik noktalar kümesi nedir?
:::
