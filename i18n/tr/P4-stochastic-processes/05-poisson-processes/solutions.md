---
title: "Çözümler"
source: content/P4-stochastic-processes/05-poisson-processes/solutions.md
source_hash: "6254f3ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ppp-opening
1. $U_i = \mathbf{1}\{X_i \in A\}$ ve $V_i = \mathbf{1}\{X_i \in B\}$ olsun. $i \ne j$ için $U_i$ ve $V_j$ bağımsızdır. $i = j$ için $U_i V_i = 0$'dır, dolayısıyla $\operatorname{Cov}(U_i, V_i) = -pq$'dur. Toplamların kovaryansı $-npq$'dur.
2. Ortalama $m = 1.2694$'tür. Olasılık $1 - e^{-m}(1 + m) = 1 - 0.2810 \cdot 2.2694 = 0.362$'dir.
3. Bir kilometrekare dört kare içerir, dolayısıyla ortalama $4 \cdot 0.9323 = 3.73$'tür.
:::

::: answer chk:ppp-point-processes
1. $L_N(t \mathbf{1}_A) = \mathbb{E}[e^{-t N(A)}]$'dır. $t \to \infty$ iken $e^{-tN(A)}$, $\mathbf{1}\{N(A) = 0\}$'a yakınsar ve en çok $1$'dir. Baskın yakınsaklık iddiayı verir.
2. Noktalar bağımsızdır, dolayısıyla $L_N(f) = \prod_{i=1}^{n} \mathbb{E}[e^{-f(X_i)}] = \big(\int e^{-f} \, d\mu\big)^n$'dir.
3. Bir $A$ Borel kümesi için $\Lambda(A) = \sum_n \mathbb{P}(U + n \in A) = \sum_n \int_n^{n+1} \mathbf{1}_A(x) \, dx$'tir ve bu, $A$'nın Lebesgue ölçüsüdür. İki sayının ikisi de $\mathbf{1}\{U < \frac12\}$'dir, dolayısıyla eşittirler ve bağımsız değildirler.
:::

::: answer chk:ppp-poisson
1. İki küme ayrıktır: kare $x = 2$'de başlar. Ortalamalar $2\pi$ ve $2$'dir, dolayısıyla olasılık $e^{-2\pi} \cdot 2 e^{-2} = 0.00051$'dir.
2. @prop:ppp-conditional gereğince üç nokta bağımsızdır ve kare üzerinde düzgün dağılımlıdır, dolayısıyla olasılık $(\frac12)^3 = \frac18$'dir.
3. Bütün noktalar $0$'dadır ve sayılarının dağılımı $\operatorname{Poisson}(3)$'tür. 3. madde başarısız olur, çünkü $\Lambda(\{0\}) = 3 > 0$'dır. En az iki nokta olduğunda noktalar çakışır.
:::

::: answer chk:ppp-mapping
1. Yarıçapı $r$ olan yuvarın kütlesi $\frac43 \pi \lambda r^3$'tür, dolayısıyla yoğunluk fonksiyonu $4 \pi \lambda r^2$'dir.
2. Tutulan noktaların yoğunluğu $e^{-x} \, dx$'tir ve toplam kütlesi $1$'dir. Demek ki sayının dağılımı $\operatorname{Poisson}(1)$'dir.
3. Evet. Görüntü ölçüsü her tam sayıya $\lambda$ kütlesini verir ve σ-sonludur, dolayısıyla @thm:ppp-mapping uygulanır. Atomları vardır ve noktalar birbirinden farklı değildir: bir tam sayıdaki noktaların sayısı $\operatorname{Poisson}(\lambda)$ dağılımlıdır.
:::

::: answer chk:ppp-campbell
1. $(X_i, Y_i)$ ikilileri, yoğunluğu $\lambda \, dx \otimes \nu$ olan bir Poisson nokta süreci oluşturur. Bu integraller mutlak yakınsadığında, $f(x, y) = y h(t - x)$ ile ortalama $\lambda \int y \, \nu(dy) \int h$ ve varyans $\lambda \int y^2 \, \nu(dy) \int h^2$'dir.
2. $a > 0$ ve $x \ge 1$ için $x^{-a} \le 1$'dir, dolayısıyla $\min(x^{-a}, 1) = x^{-a}$'dır ve $\int_1^\infty x^{-a} \, dx$ ancak ve ancak $a > 1$ ise sonludur. $a > 1$ için toplam hemen hemen kesin olarak sonludur ve ortalaması $1/(a - 1)$'dir. $a \le 1$ için, 3. madde gereğince, hemen hemen kesin olarak sonsuzdur.
3. Hayır. Toplamın $n$ bağımsız terimi vardır, dolayısıyla varyansı $n \big(\int f^2 \, d\mu - (\int f \, d\mu)^2\big)$'dir. $\Lambda = n\mu$ ile 2. madde $n \int f^2 \, d\mu$ verirdi.
:::

::: answer chk:ppp-nonhomogeneous
1. $m(t) = 3t^2$'dir, dolayısıyla $m(\frac12) = \frac34$ ve olasılık $e^{-3/4} = 0.472$'dir. Yalnız bir müşteri verildiğinde varış zamanının $[0, 1]$ üzerindeki yoğunluk fonksiyonu $\lambda(t)/m(1) = 2t$'dir.
2. $Y_1 < Y_2 < \cdots$ bağımsız $\operatorname{Exp}(1)$ boşluklarının toplamları olsun. $T_i \le 1$ olduğu sürece, $m(T_i) = Y_i$'nin çözümü olan $T_i = \sqrt{Y_i / 3}$'ü alın.
3. İlk $x_1$ felaketinden önceki $c$ için $n_1 = 0$'dır ve @eq:ppp-profile ifadesinin ilk terimi $0$'dır. İlk felaketi değişimden önce saymak için $c$ en az $x_1$ olmalıdır ve $x_1 - a = 0.20$ yıl küçük değildir, çünkü ilk felaket $1851$ Mart'ının ortasındaydı.
:::

::: answer chk:ppp-levy
1. @prop:ppp-compound önermesinin 2. maddesindeki fonksiyonların çarpımı şudur:
$$ \exp\big(t(\lambda_1 \varphi_1(u) + \lambda_2 \varphi_2(u) - \lambda_1 - \lambda_2)\big) = \exp\big(t \lambda (\varphi(u) - 1)\big) , $$
burada $\lambda = \lambda_1 + \lambda_2$ ve $\varphi = (\lambda_1 \varphi_1 + \lambda_2 \varphi_2)/\lambda$'dır. Demek ki hız $\lambda$, sıçrama dağılımı $(\lambda_1 \rho_1 + \lambda_2 \rho_2)/\lambda$ karışımıdır.
2. $\mathbb{E}[e^{iuX_t}] = e^{3iut} e^{-4u^2 t/2}$'dir, dolayısıyla üçlü $(3, 4, 0)$'dır.
3. $1$'dir. $c < \lambda\mu$ için hemen hemen kesin olarak $S_n/n \to \mu - c/\lambda > 0$'dır, dolayısıyla $S_n \to \infty$'dur ve $u$'yu geçer. $c = \lambda\mu$ ve üstel hasarlar için bir $c' > c$ prim hızıyla karşılaştırın: $c'$ ile rezerv daha büyüktür, dolayısıyla $c$ ile iflas olasılığı, $R' = \frac1\mu - \frac{\lambda}{c'}$ olmak üzere, en az $\frac{\lambda\mu}{c'} e^{-R'u}$'dur. $c' \downarrow c$ iken bu $1$'e yakınsar.
:::

::: answer chk:ppp-link-p2
1. Hiçbir parametre kestirilmez, dolayısıyla $6 - 1 = 5$ tane vardır.
2. $\chi^2(29)$'un ortalaması $29$'dur ve $5$ ya da daha küçük bir değerin olasılığı $0.001$'in çok altındadır. Yıllık sayılar bağımsız noktalar için fazla düzenli olurdu. Büyük değerler için reddeden alışılmış test bunu görmez.
3. Her yılın ortalaması aynıdır ve farklı yılların sayıları yine bağımsız Poisson değişkenleridir. Demek ki yılların sayıları sabit bir hız için olanla aynı dağılımlıdır.
:::

::: solution exr:ppp-clarke-three
Bir kare $p = e^{-0.9323} \, 0.9323^3 / 6 = 0.05316$ olasılıkla $3$ isabet alır. Beklenen sayı $576p = 30.62$'dir. Sayı $\operatorname{Bin}(576, p)$'dir, dolayısıyla standart sapması $\sqrt{576 \, p(1 - p)} = 5.38$'dir. Gözlenen sayı ortalamanın $4.38/5.38 = 0.81$ standart sapma üstündedir.
:::

::: solution exr:ppp-quake-month
Bir ay için ortalama $15.2/12 = 1.267$'dir, dolayısıyla olasılık $e^{-1.267} = 0.282$'dir. $90$ gün için ortalama $15.2 \cdot 90/365.25 = 3.745$ ve olasılık $e^{-3.745} = 0.0236$'dır. Boşluklar üsteldir ve ortalamaları $365.25/15.2 = 24.0$ gündür.
:::

::: solution exr:ppp-sum
Toplam $0$'da başlar ve yolları artan ve sağdan süreklidir. $t_0 < t_1 < \cdots < t_k$ için iki sürecin $2k$ artımı bağımsızdır, dolayısıyla ikililerin toplamları bağımsızdır. $(s, t]$ üzerindeki toplamın dağılımı @lem:ppp-poisson-sum gereğince $\operatorname{Poisson}((\lambda + \lambda')(t - s))$'dir. Bu, $\lambda + \lambda'$ hızıyla tanımdır. $0 \le k \le n$ için
$$ \mathbb{P}(N_1 = k \mid N_1 + N'_1 = n) = \frac{e^{-\lambda} \lambda^k / k! \cdot e^{-\lambda'} \lambda'^{\,n-k} / (n - k)!}{e^{-\lambda - \lambda'} (\lambda + \lambda')^n / n!} = \binom{n}{k} \Big(\frac{\lambda}{\lambda + \lambda'}\Big)^k \Big(\frac{\lambda'}{\lambda + \lambda'}\Big)^{n-k} . $$
Demek ki dağılım $\operatorname{Bin}(n, \lambda/(\lambda + \lambda'))$'dür.
:::

::: solution exr:ppp-conditional
1. $\kappa$ verildiğinde her nokta, bağımsız olarak, $p$ olasılıkla $1 - x$ çarpanını, $q$ olasılıkla $1 - y$ çarpanını verir. Tek bir çarpanın ortalaması $1 - px - qy$'dir. Demek ki çarpımın koşullu ortalaması $(1 - px - qy)^\kappa$'dır.
2. $y = 0$ ile ve $x = 0$ ile 1. madde $\mathbb{E}[(1-x)^{N(A)}] = H(px)$ ve $\mathbb{E}[(1-y)^{N(A^c)}] = H(qy)$ verir. Bağımsızlık gereğince $x, y \in [0, 1]$ için $H(px + qy) = H(px) H(qy)$'dir. $u = px$ ve $v = qy$ koyun.

   $H$, $[0, 1)$ üzerinde azalan ve pozitiftir; $\kappa$ sonlu olduğundan $[0, 1]$ üzerinde süreklidir ve $H(0) = 1$'dir. $s = \min(p, q)$ olsun. $u, v \in [0, s]$ için $H(u + v) = H(u)H(v)$'dir. Demek ki $jx \le s$ için $H(jx) = H(x)^j$'dir ve rasyonel $r \in [0, 1]$ için, önce $r = 1/n$, sonra $r = j/n$ için, $H(rs) = H(s)^r$'dir. Süreklilik gereğince, $c = -\ln H(s)/s \ge 0$ ile, $[0, s]$ üzerinde $H(u) = e^{-cu}$'dur. $v \le s$ olan denklem bunu adım adım genişletir: $[0, w]$ üzerinde $H(u) = e^{-cu}$ ve $x \in [w, w + s]$, $x \le 1$ ise, $u \le p$, $v \le q$ ve $u, v \le w$ olmak üzere $x = u + v$ yazın. Bu, $x \le \min(p, w) + \min(q, w)$ olduğu sürece olanaklıdır. $w = s$'de sağ taraf $2s$'dir. $s < w$ ise, $w \le \max(p, q)$ olduğunda $w + s$, ondan sonra $1$'dir. Demek ki $[0, 1]$ üzerinde $H(x) = e^{-cx}$'tir.

   Dolayısıyla $z \in [0, 1]$ için $\mathbb{E}[z^\kappa] = H(1 - z) = e^{-c(1 - z)} = \sum_k e^{-c} \frac{c^k}{k!} z^k$'dir. Bir kuvvet serisinin katsayıları biriciktir, dolayısıyla $\kappa \sim \operatorname{Poisson}(c)$'dir.
:::

::: solution exr:ppp-thinning
Önce $0 < m = \Lambda(S) < \infty$ ve $\mu = \Lambda/m$ olsun. Sürecin, $\mu$ dağılımlı, bağımsız ve $\kappa$'dan bağımsız $\kappa \sim \operatorname{Poisson}(m)$ tane $X_i$ noktası vardır. Noktalar verildiğinde madenî paralar bağımsızdır ve $\mathbb{P}(\varepsilon_i = 1 \mid X_i) = p(X_i)$'dir. Demek ki $(X_i, \varepsilon_i)$ ikilileri bağımsızdır, $\kappa$'ya bağlı değildir ve
$$ \mathbb{P}(X_i \in A, \varepsilon_i = 1) = \int_A p \, d\mu = \frac{\Lambda_1(A)}{m} , \qquad \mathbb{P}(X_i \in A, \varepsilon_i = 0) = \frac{\Lambda_0(A)}{m} . $$
$S \times \{0, 1\}$ üzerinde, sayıları $\operatorname{Poisson}(m)$ dağılımlı olan ve ortak bir $\hat\mu$ dağılımlı bağımsız noktalar, @thm:ppp-existence ispatının Adım 1'i gereğince, yoğunluğu $m \hat\mu$ olan bir Poisson nokta sürecidir. Burada $m\hat\mu$, $S \times \{1\}$ üzerinde $\Lambda_1$, $S \times \{0\}$ üzerinde $\Lambda_0$'dır. Tutulan noktalar onun $S \times \{1\}$'deki noktaları, ötekiler $S \times \{0\}$'daki noktalarıdır. @prop:ppp-restriction önermesinin 1. maddesi gereğince iki süreç bağımsız ve Poisson'dur ve yoğunlukları $\Lambda_1$ ve $\Lambda_0$'dır.

σ-sonlu bir $\Lambda$ için süreç, kütlesi sonlu olan $B_1, B_2, \ldots$ parçaları üzerindeki bağımsız süreçlerin bir toplamıdır. İlk kısım, parçalar için bağımsız süreç ikilileri verir. Bütün bu süreçler birlikte bağımsızdır. Tutulan noktalar için ve ötekiler için kullanılan @prop:ppp-restriction önermesinin 2. maddesi $\sum_j \Lambda_1(\cdot \cap B_j) = \Lambda_1$ ve $\Lambda_0$ yoğunluklarını verir. İki toplam, bağımsız süreçlerin ayrık gruplarını kullanır, dolayısıyla bağımsızdır.
:::

::: solution exr:ppp-polar
1. $x \mapsto (\lvert x \rvert, \text{açı: } x)$ dönüşümü, kutupsal koordinatlar gereğince, başlangıç noktası çıkarılmış Lebesgue ölçüsünü $(0, \infty) \times [0, 2\pi)$ üzerinde $r \, dr \, d\theta$'ya gönderir. @thm:ppp-mapping gereğince $(R_i, \Theta_i)$ ikilileri, yoğunluğu şu olan bir Poisson nokta süreci oluşturur:
$$ \lambda r \, dr \, d\theta = (2\pi\lambda r \, dr) \otimes \frac{d\theta}{2\pi} . $$
Bu aynı zamanda, @thm:ppp-marking gereğince, uzaklıklarının yoğunluğu $2\pi\lambda r \, dr$ ve işaretleri bağımsız ve düzgün dağılımlı olan bir Poisson sürecinin yoğunluğudur. @thm:ppp-existence teoreminin 2. maddesi gereğince iki süreç aynı dağılımlıdır.
2. $\lambda\pi R_k^2$ değerleri hızı $1$ olan bir Poisson sürecinin varış zamanlarıdır (@ex:ppp-distances). Demek ki $Y_1 < Y_2 < \cdots$'yi elde etmek için bağımsız $\operatorname{Exp}(1)$ boşluklarını toplayın. $R_k = \sqrt{Y_k/(\lambda\pi)}$ koyun, her noktaya bağımsız düzgün bir açı verin ve $R_k$ dairenin yarıçapını geçtiğinde durun.
3. $a = \frac43\pi\lambda$ ile $\mathbb{P}(R > r) = e^{-ar^3}$'tür. Ortalama şudur:
$$ \int_0^\infty e^{-ar^3} \, dr = \frac{1}{3} a^{-1/3} \int_0^\infty s^{-2/3} e^{-s} \, ds = \frac13 \Gamma\big(\tfrac13\big) a^{-1/3} = \Gamma\big(\tfrac43\big) \Big(\frac{3}{4\pi\lambda}\Big)^{1/3} \approx 0.554 \, \lambda^{-1/3} . $$
:::

::: solution exr:ppp-time-change
$m$ fonksiyonu sürekli ve artandır ve $m(0) = 0$'dır. $0 < y < m(\infty)$ için $\{t : m(t) \ge y\}$ kümesi kapalıdır ve boş değildir, dolayısıyla $g(y)$ minimumu vardır. Üstelik $g(y) \le t$ ancak ve ancak $y \le m(t)$ ise sağlanır.

$Y_1 < Y_2 < \cdots$, $(M_t)$'nin varış zamanları olsun. @ex:ppp-line ve @prop:ppp-restriction gereğince bunların $(0, m(\infty))$'daki kısmı, yoğunluğu Lebesgue ölçüsü olan bir Poisson nokta süreci oluşturur. Bu ölçünün $g$ altındaki görüntüsü $[0, t]$'ye $\{y < m(\infty) : y \le m(t)\}$'nin kütlesini, yani $m(t)$'yi verir. $[0, t]$ kümeleri bir π-sistemi oluşturur ve kütleleri sonludur, dolayısıyla görüntü @prop:salg-sigma-finite-uniqueness gereğince $\lambda(s) \, ds$'dir. @thm:ppp-mapping gereğince $g(Y_i)$ noktaları, yoğunluğu $\lambda(s) \, ds$ olan bir Poisson nokta süreci oluşturur.

$Y_i < m(\infty)$ ve $g(Y_i) \le t$ olan $i$'lerin sayısı, $Y_i \le m(t)$ ve $Y_i < m(\infty)$ olan $i$'lerin sayısıdır. Bir $Y_i$'nin $m(\infty)$'a eşit olması olayının olasılığı $0$'dır. Bu olayın dışında sayı, bütün $t$'ler için birden, $M_{m(t)}$'dir.

İlk nokta için $\mathbb{P}(T_1 > t) = \mathbb{P}(N_t = 0) = e^{-m(t)}$'dir. $m(\infty) < \infty$ ise $e^{-m(\infty)}$ olasılıkla hiç nokta yoktur. $\lambda$'nın sürekli olduğu yerde $T_1$'in yoğunluk fonksiyonu $\lambda(t) e^{-m(t)}$'dir.
:::

::: solution exr:ppp-compound-sum
1. $(T_i, \xi_i)$ ikilileri, yoğunluğu $\lambda \, dx \otimes \rho$ olan bir Poisson nokta süreci oluşturur ve $f_s(x, y) = y \mathbf{1}\{x \le s\}$ ile $X_s = \sum_i f_s(T_i, \xi_i)$'dir. Bu fonksiyonlar integrallenebilir ve karesi integrallenebilirdir. @thm:ppp-campbell teoreminin 2. maddesi şunu verir:
$$ \operatorname{Cov}(X_s, X_t) = \int_0^\infty \int y^2 \, \mathbf{1}\{x \le s\} \mathbf{1}\{x \le t\} \, \rho(dy) \, \lambda \, dx = \lambda \min(s, t) \, \mathbb{E}[\xi_1^2] . $$
2. $\mu$ ve $v$, $\xi_1$'in ortalaması ve varyansı olsun. $N_t = n$ verildiğinde toplamın ortalaması $n\mu$, varyansı $nv$'dir. Demek ki $\mathbb{E}[X_t] = \mu \, \mathbb{E}[N_t] = \lambda t \mu$'dür ve
$$ \operatorname{Var}(X_t) = \mathbb{E}[N_t v] + \operatorname{Var}(N_t \mu) = \lambda t v + \lambda t \mu^2 = \lambda t \, \mathbb{E}[\xi_1^2] . $$
3. Ayda $\lambda = 1$ ve $\mathbb{E}[\xi_1^2] = 2$ ile, $12$ ayın toplamının ortalaması $12$, varyansı $24$'tür, dolayısıyla standart sapma $4.90$'dır. Korelasyon $6 \cdot 2 / \sqrt{12 \cdot 24} = \sqrt{1/2} = 0.707$'dir.
:::

::: solution exr:ppp-largest
$(T_i, \xi_i)$ ikilileri, yoğunluğu $\lambda \, dx \otimes \rho$ olan bir Poisson nokta süreci oluşturur. $[0, t] \times (y, \infty)$ içinde hiçbir ikili olmadığında en büyük hasar en çok $y$'dir. Bu kümenin kütlesi $\lambda t(1 - F(y))$'dir ve bir $\operatorname{Poisson}(a)$ değişkeni $e^{-a}$ olasılıkla $0$'dır. (Hasar yoksa en büyük hasar $0$ sayılır.)

$\lambda = 1$, $t = 12$ ve $1 - F(y) = e^{-y}$ için medyan $12 e^{-y} = \ln 2$'yi çözer. Demek ki $y = \ln(12/\ln 2) = 2.85$'tir. $5$'ten büyük bir hasar bir yılda $1 - \exp(-12e^{-5}) = 0.078$ olasılıkla gelir.
:::

::: solution exr:ppp-gamma
1. @eq:ppp-campbell-chf gereğince, $\psi(u) = \int_0^\infty (e^{iuy} - 1) y^{-1} e^{-y} \, dy$ ile $\varphi_t(u) = e^{t\psi(u)}$'dur. İntegrandın $u$'ya göre türevi $i e^{iuy} e^{-y}$'dir ve mutlak değeri, integrallenebilir olan $e^{-y}$'dir. Demek ki integral işareti altında türev alabiliriz ve
$$ \psi'(u) = \int_0^\infty i e^{-(1 - iu)y} \, dy = \frac{i}{1 - iu} . $$
Dolayısıyla $\varphi_t' = t\psi'\varphi_t = \frac{it}{1 - iu} \varphi_t$ ve $\varphi_t(0) = 1$'dir.
2. $\chi(u) = \frac{1}{\Gamma(t)} \int_0^\infty e^{iux} x^{t-1} e^{-x} \, dx$ olsun. Yine integral işareti altında türev alabiliriz. Kısmi integrasyon şunu verir:
$$ \chi'(u) = \frac{i}{\Gamma(t)} \int_0^\infty x^t e^{-(1 - iu)x} \, dx = \frac{i}{\Gamma(t)} \cdot \frac{t}{1 - iu} \int_0^\infty x^{t-1} e^{-(1 - iu)x} \, dx = \frac{it}{1 - iu} \chi(u) , $$
çünkü $x^t e^{-(1 - iu)x}$, $0$'da $0$'dır ve $\infty$'da $0$'a yakınsar. Ayrıca $\chi(0) = 1$'dir. $\varphi_t = e^{t\psi}$ fonksiyonunun sıfırı yoktur ve
$$ \Big(\frac{\chi}{\varphi_t}\Big)' = \frac{\chi'\varphi_t - \chi\varphi_t'}{\varphi_t^2} = 0 . $$
Demek ki $\chi = \varphi_t$'dir ve @thm:chf-uniqueness gereğince $X_t \sim \operatorname{Gamma}(t, 1)$'dir. $t = 1$ için bu $\operatorname{Exp}(1)$'dir.
:::

::: solution exr:ppp-coal-year
Her $y$ yılından önceki felaketleri sayın ve $a = 1851$ ve $b = 1963$ ile @eq:ppp-profile formülünden $\ell(y)$'yi hesaplayın. Sabit hızın log-olabilirliğinde aynı $-n$ terimi vardır, dolayısıyla kazanç $\ell(y) - 191 \ln(191/112) + 191$'dir. En iyi yıl, ondan önce $127$ ve ondan itibaren $64$ felaketle, $1892$'dir. Hızlar yılda $127/41 = 3.098$ ve $64/71 = 0.901$'dir ve kazanç $34.99$'dur. Değişim anı serbest olan uydurma, $1890$ Mart'ındaki değişim ve $36.56$ kazancıyla, biraz daha iyidir. Serbest an, birbirine yakın felaketlerden oluşan bir serinin sonunu kullanabilir.

$1887$'den $1894$'e kadar olan yılların her biri için kazanç, en iyi kazançtan en çok $2$ farklıdır. Demek ki veri, değişimin yerini ancak birkaç yıllık bir doğrulukla belirler. Bu, @ex:ppp-coal örneğindeki $2.0$ yıllık standart sapmayla uyuşur.
:::

::: solution exr:ppp-existence
$B_1, B_2, \ldots$, birleşimleri $\mathbb{R}$ ve kütleleri $m_j = \Lambda(B_j) < \infty$ olan ayrık Borel kümeleri olsun. $m_j = 0$ olanları dışarıda bırakın ve $M_0 = 0$ ile $M_j = m_1 + \cdots + m_j$ koyun. $[M_{j-1}, M_j)$ aralıkları $[0, \Lambda(\mathbb{R}))$'yi parçalara böler. $F_j$, $\mu_j = \Lambda(\cdot \cap B_j)/m_j$ olasılığının dağılım fonksiyonu, $F_j^{-1}$ de onun $(0, 1)$ üzerindeki kuantil fonksiyonu olsun. Şunu koyun:
$$ g(x) = F_j^{-1}\Big(\frac{x - M_{j-1}}{m_j}\Big) , \qquad M_{j-1} < x < M_j , $$
ve $M_{j-1}$ noktalarında $g = 0$ olsun. Fonksiyon ölçülebilirdir. $x$, $(M_{j-1}, M_j)$ üzerinde düzgün dağılımlı ise $(x - M_{j-1})/m_j$, $(0, 1)$ üzerinde düzgün dağılımlıdır ve kuantil dönüşümü gereğince $g(x)$'in dağılımı $\mu_j$'dir. Demek ki $(M_{j-1}, M_j)$ üzerindeki Lebesgue ölçüsünün görüntüsü $m_j \mu_j = \Lambda(\cdot \cap B_j)$'dir. $M_{j-1}$ noktalarının Lebesgue ölçüsü $0$'dır. $j$ üzerinden toplayın: $[0, \Lambda(\mathbb{R}))$ üzerindeki Lebesgue ölçüsünün $g$ altındaki görüntüsü $\Lambda$'dır.

$N$, $[0, \infty)$ üzerinde hızı $1$ olan, P3'ün üstel boşluklardan kurduğu (@ex:ppp-line) homojen bir Poisson süreci olsun. $[0, \Lambda(\mathbb{R}))$'ye kısıtlaması @prop:ppp-restriction gereğince Poisson'dur. $\Lambda$ σ-sonlu olduğundan, @thm:ppp-mapping $g(T_i)$ noktalarının $\mathbb{R}$ üzerinde, yoğunluğu $\Lambda$ olan bir Poisson nokta süreci oluşturduğunu söyler.
:::

::: solution exr:ppp-lines
1. $\ell(p, \theta)$'nın başlangıç noktasına uzaklığı $\lvert p \rvert$'dir. Doğru kapalı daireyle $\lvert p \rvert \le r$ olduğunda kesişir. Bu ikililer kümesinin kütlesi $\lambda \cdot 2r \cdot \pi$'dir, dolayısıyla sayının dağılımı $\operatorname{Poisson}(2\pi\lambda r)$'dir.
2. $e_\theta = (\cos\theta, \sin\theta)$ olsun. $w \in \mathbb{R}^2$ kadar öteleme, $\{x \cdot e_\theta = p\}$'yi $\{x \cdot e_\theta = p + w \cdot e_\theta\}$'ya gönderir. Demek ki ikililer üzerinde $(p, \theta) \mapsto (p + w \cdot e_\theta, \theta)$ dönüşümüdür. Sabit tutulan $\theta$ için bu $p$'yi kaydırır ve bu, Lebesgue ölçüsünü korur. Tonelli teoremi gereğince dönüşüm $\lambda \, dp \, d\theta$'yı korur. Demek ki @thm:ppp-mapping gereğince yeni doğrular aynı yoğunluklu bir Poisson nokta süreci oluşturur ve @thm:ppp-existence teoreminin 2. maddesi gereğince aynı dağılımlıdır.
3. 2\. madde gereğince doğru parçasının uçları $0$ ve $L e_\alpha$ olsun. $\ell(p, \theta)$ doğrusu onu, $p$, $0$ ile $L \cos(\theta - \alpha)$ arasında olduğunda keser. Bu ikililerin kütlesi şudur:
$$ \lambda \int_0^\pi L \, \lvert \cos(\theta - \alpha) \rvert \, d\theta = 2 \lambda L , $$
çünkü $\lvert \cos \rvert$'un periyodu $\pi$ ve bir periyot üzerindeki integrali $2$'dir. Demek ki sayı $\operatorname{Poisson}(2\lambda L)$'dir.
:::

::: solution exr:ppp-size-bias
1. İki taraf da $g$'ye göre doğrusaldır ve artan limitlere uyar. $A \times \{n\}$ dikdörtgenleri $\emptyset$ ile birlikte bir π-sistemi oluşturur, dolayısıyla monoton sınıf akıl yürütmesi gereğince $g(x, k) = \mathbf{1}_A(x) \mathbf{1}\{k = n\}$ almak yeter. $A$'yı $A \setminus B$ ve $A \cap B$ olarak ikiye bölün.

   $A \cap B = \emptyset$ olsun. O zaman $N(A)$ ve $N(B)$ bağımsızdır, dolayısıyla $\mathbb{E}[N(A) \mathbf{1}\{N(B) = n\}] = \Lambda(A) \, \mathbb{P}(N(B) = n)$'dir. $A$ üzerinde $\mathbf{1}_B(x) = 0$ olduğundan bu, sağ taraftır.

   $A \subseteq B$ olsun. $\Lambda(B) = 0$ için iki taraf da $0$'dır. Aksi hâlde $N(B) = n$ verildiğinde $N(A)$'nın ortalaması @prop:ppp-conditional gereğince $n \Lambda(A)/\Lambda(B)$'dir. $n \ge 1$ için sol taraf şudur:
$$ n \, \frac{\Lambda(A)}{\Lambda(B)} \, e^{-\Lambda(B)} \frac{\Lambda(B)^n}{n!} = \Lambda(A) \, e^{-\Lambda(B)} \frac{\Lambda(B)^{n-1}}{(n-1)!} = \Lambda(A) \, \mathbb{P}(N(B) + 1 = n) , $$
   bu da sağ taraftır. $n = 0$ için iki taraf da $0$'dır.
2. $S = B$ ve $g(x, n) = n$ alın. 1. madde $\mathbb{E}[N(B)^2] = \Lambda(B)(\Lambda(B) + 1)$ verir. $\Lambda(B) = \lambda$ ile $\mathbb{E}[N(B)^2]/\mathbb{E}[N(B)]$ oranı $1 + \lambda = 1.932$'dir. Noktanın kendisi, karesinin sayısına $1$ ekler.

   Tabloda $1$'den $4$'e kadar olan sınıflarda $211 + 186 + 105 + 28 = 530$ isabet vardır, dolayısıyla son karede $537 - 530 = 7$ isabet vardır. Sayının isabetler üzerinden ortalaması $(211 + 4 \cdot 93 + 9 \cdot 35 + 16 \cdot 7 + 49)/537 = 1059/537 = 1.972$'dir ve $1.932$'ye yakındır. Kareler üzerinden ortalama $0.932$'dir.
:::

::: solution exr:ppp-lundberg
1. $h(r) = \lambda(\mathbb{E}[e^{r\xi_1}] - 1) - cr$, bunun sonlu olduğu $r \ge 0$ değerlerinin aralığı üzerinde olsun. $\xi_1 > 0$ olduğundan $r \mapsto e^{r\xi_1}$ kesin konvekstir, dolayısıyla $h$ de öyledir. $h(0) = 0$'dır. $r \downarrow 0$ iken $(e^{r\xi_1} - 1)/r$ oranları $\xi_1$'e azalır, dolayısıyla baskın yakınsaklık gereğince $h(r)/r \to \lambda\mu - c < 0$'dır ve $0$ yakınında $h < 0$'dır. $h(0) = 0$ olan kesin konveks bir fonksiyonun en çok bir başka sıfırı vardır.
2. @prop:ppp-ruin önermesindeki gibi $S_n = \sum_{i \le n} (\xi_i - cG_i)$ olsun. O zaman $R$'nin denklemi gereğince
$$ \mathbb{E}\big[e^{R(\xi_1 - cG_1)}\big] = \mathbb{E}[e^{R\xi_1}] \, \frac{\lambda}{\lambda + cR} = 1 , $$
elde edilir. Demek ki $e^{RS_n}$, ortalaması $1$ olan bir martingaldir. $\tau$, $S_n > u$ olan ilk $n$ olsun. @prop:mart-stopped gereğince
$$ 1 = \mathbb{E}[e^{RS_{\tau \wedge n}}] \ge \mathbb{E}[e^{RS_\tau} \mathbf{1}\{\tau \le n\}] \ge e^{Ru} \, \mathbb{P}(\tau \le n) . $$
$n \to \infty$ alın: $\mathbb{P}(\tau < \infty) \le e^{-Ru}$.
3. Denklem $e^R - 1 = 1.25R$'dir ve çözümü $R = 0.4308$'dir. $u = 5$ için sınır $e^{-2.154} = 0.116$'dır. Aynı ortalamalı üstel hasarlar için iflas olasılığı $0.294$'tür. Demek ki burada, aynı ortalamayla, miktarı değişen hasarlar daha büyük riski taşır.
:::

::: solution exr:ppp-kingman
1. Adım 1, dağılımları verilen bağımsız değişkenlere ihtiyaç duyar. Olasılık uzaylarının çarpımları bunları her ölçülebilir uzay üzerinde, sayılabilir çoklukta çarpan için verir, dolayısıyla topoloji gerekmez. Hesabı yalnızca sayıları kullanır. Adım 2, @lem:ppp-poisson-sum lemmasını ve sayılabilir toplamları kullanır ve o da geçerlidir. Adım 3 için “dağılım” sayıların ortak dağılımları anlamına gelmelidir ve o zaman @prop:ppp-law önermesindeki 2'den 1'e adımı yeter. Adım 4 yuvarları ve ayrılabilirliği kullanır ve buraya taşınmaz.
2. Farklı $B_j$ parçalarındaki iki nokta farklıdır. Tek bir parçada noktalar bağımsız ve $\mu$ dağılımlıdır ve $\mu(\{x\}) = 0$'dır. $D$ köşegeni çarpım σ-cebirindedir, dolayısıyla Tonelli teoremi gereğince $i \ne k$ için
$$ \mathbb{P}(X_i = X_k) = (\mu \otimes \mu)(D) = \int \mu(\{x\}) \, \mu(dx) = 0 . $$
Sayılabilir çoklukta ikili vardır, dolayısıyla noktalar hemen hemen kesin olarak birbirinden farklıdır.
3. $D \in \mathcal{S} \otimes \mathcal{S}$ olduğunu varsayın. Üretilmiş bir σ-cebirinin bir kümesi, üreteçlerin sayılabilir çoklukta bir kısmı tarafından üretilen σ-cebirindedir. Demek ki $D$, sayılabilir çoklukta $A_1, A_2, \ldots \in \mathcal{S}$ kümesi için $A_i \times A_k$ dikdörtgenleri tarafından üretilen σ-cebirine aittir. Her $i$ için $A_i$ ve $A_i^c$ kümelerinden biri sayılabilirdir. Bu sayılabilir kümelerin birleşimi sayılabilirdir, dolayısıyla onun dışında $x \ne y$ olan iki nokta vardır. O zaman her $i$ için $x$ ve $y$ noktalarının ikisi de $A_i$'dedir ya da ikisi de $A_i^c$'dedir. $(x, x) \in C \iff (x, y) \in C$ olan $C$ kümeleri, bütün bu dikdörtgenleri içeren bir σ-cebiri oluşturur. Demek ki $D$'yi içerir. Ama $(x, x) \in D$ ve $(x, y) \notin D$'dir; bu bir çelişkidir.
:::

::: solution exr:ppp-horse-kicks
1. Toplam $65 + 44 + 9 + 4 = 122$ ölümdür, dolayısıyla ortalama $0.61$'dir. Beklenen $200 \, e^{-0.61} \, 0.61^k/k!$ sayıları $k = 0, \ldots, 3$ için $108.67$, $66.29$, $20.22$ ve $4.11$, $4$ ya da daha çok için $0.71$'dir. Veriye yakındırlar, ama ortalama aynı veriye uyduruldu.
2. $J$ rastgele kolordu ve $Z$, $J$ verildiğinde $\operatorname{Poisson}(r_J)$ dağılımlı olan sayı olsun. O zaman $\mathbb{E}[Z^2 \mid J] = r_J + r_J^2$'dir. Demek ki
$$ \operatorname{Var}(Z) = \mathbb{E}[r_J] + \mathbb{E}[r_J^2] - \mathbb{E}[r_J]^2 = \mathbb{E}[Z] + \operatorname{Var}(r_J) . $$
3. Karelerin toplamı $65 + 88 + 27 + 16 = 196$'dır, dolayısıyla örneklem varyansı $(196 - 200 \cdot 0.61^2)/199 = 0.611$'dir. $\operatorname{Var}(r_J)$'nin kestirimi $0.611 - 0.61 = 0.001$'dir. Bu, hızların eşit olduğunu göstermez. $n$ bağımsız $\operatorname{Poisson}(m)$ sayısı için örneklem varyansı ile örneklem ortalamasının farkının standart hatası yaklaşık $m\sqrt{2/n}$'dir ve burada $0.061$'dir. Demek ki veri, hızların $0.12$'lik bir varyansını, yani ortalama hızın yarısından fazla olan yılda $0.35$'lik bir standart sapmayı, dışlamaz.
4. @prop:ppp-restriction ya da @lem:ppp-poisson-sum gereğince $j$ kolordusunun $20$ yıldaki toplamının dağılımı, yılları bağımsızsa, $\operatorname{Poisson}(20 r_j)$'dir. Toplamlar, birleştirilmiş tablonun karıştırdığı, kolordular arasındaki farkları korur. Bütün hızlar eşitse, genel toplam verildiğinde kolorduların toplamları @prop:ppp-conditional gereğince eşit olasılıklı multinom dağılımlıdır. Demek ki bu sayıların büyük bir yayılımı, eşit olmayan hızlar için kanıttır. Bir toplamın ortalaması yaklaşık $12$'dir, dolayısıyla tek bir toplamın göreli hatası yaklaşık $1/\sqrt{12} \approx 0.29$'dur ve tek bir yılınkinden küçüktür.
:::

::: solution exr:ppp-lean-sum
Bağımsız değişkenler için toplamın dağılımı, dağılımların evrişimidir; bu `ProbabilityTheory.IndepFun.map_add_eq_map_conv_map₀`'dır. Sonra iki dağılımı yerine yazın ve evrişim için sonucu kullanın.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} [IsProbabilityMeasure P]
    {X Y : Ω → ℕ} (a b : NNReal) (hX : Measurable X) (hY : Measurable Y)
    (hXY : IndepFun X Y P) (ha : P.map X = poissonMeasure a)
    (hb : P.map Y = poissonMeasure b) :
    P.map (X + Y) = poissonMeasure (a + b) := by
  rw [hXY.map_add_eq_map_conv_map₀ hX.aemeasurable hY.aemeasurable, ha, hb,
    poissonMeasure_conv_poissonMeasure]
```

Mathlib'de `HasLaw` ile ifade de `ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure` olarak vardır.
:::
