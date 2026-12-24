---
title: Çözümler
source: content/P8-high-dimensional-probability/02-random-vectors/solutions.md
source_hash: "d2aca249"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rvd-opening
1. $1 - t$ yarıçaplı yuvarın payı $(1 - t)^{1000}$ olur ve bu, $t = 1 - 2^{-1/1000} = 0.00069$ için $\frac12$'dir.
2. $\lvert g \rvert$'nin $r e^{-r^2/2}$ yoğunluğu maksimumunu $r = 1$'de alır. Sabit bir küçük alan için $g$'nin en olası yeri orijinin çevresidir, orada $g$'nin yoğunluğu en büyüktür. $1$ yarıçapının çevresindeki bir halkanın olasılığı, yalnızca alanı daha büyük olduğu için daha fazladır.
:::

::: answer chk:rvd-norm
1. Uzunluk kesin olarak $\sqrt n$'dir, bu yüzden fark $0$'dır. Teorem doğrudur ama zayıftır: $K = 1/\sqrt{\log 2}$ ile $n$'ye bağlı olmayan bir sınır verir.
2. $Y_i$'lerin toplamı için Bernstein eşitsizliği. @ex:rvd-mixture içinde koordinatlar bağımsız değildir ve sonuç yanlıştır.
3. Teoremi, koordinatlarının normu en çok $K/\sigma$ olan $X/\sigma$'ya uygulayın. Sonuç şudur: $\big\lVert \lvert X \rvert - \sigma \sqrt n \big\rVert_{\psi_2} \le C \sigma (K/\sigma)^2 = C K^2 / \sigma$.
:::

::: answer chk:rvd-isotropic
1. Hayır. İki koordinatın çarpımı $\varepsilon^2 = 1$'dir, bu yüzden $\Sigma_{12}$ elemanı $1$'dir. $(1, -1)$ üzerindeki izdüşüm her zaman $0$'dır.
2. $\mathbb{E} \lvert AX \rvert^2 = \mathbb{E} \operatorname{tr}(A X X^{\mathsf T} A^{\mathsf T}) = \operatorname{tr}(A A^{\mathsf T}) = \sum_{i,j} a_{ij}^2$.
3. $(1, 0, \ldots, 0)$ ortalaması mümkündür: $X_1 = 1$ ve öbür koordinatlar için bağımsız rastgele işaretler. $(2, 0, \ldots, 0)$ ortalaması mümkün değildir, çünkü o zaman $\mathbb{E}[X_1^2] \ge (\mathbb{E} X_1)^2 = 4$ olur.
:::

::: answer chk:rvd-gallery
1. İşaretler küpü ve Gauss vektörü.
2. Evet. Toplam $2 e_1 e_1^{\mathsf T} + 2 e_2 e_2^{\mathsf T} = 2 I_2$'dir, bu yüzden $A = 2$ ve $N = 4$'tür ve $\sqrt2 \, u_J$ izotroptur.
3. $S^0$ küresi $\{-1, 1\}$'dir ve $\theta$ rastgele bir işarettir, yani $g_1$'in işaretidir.
:::

::: answer chk:rvd-sub-gaussian
1. $\langle X, x \rangle = X_1 \sum x_i$'dir ve $\lvert \sum x_i \rvert$ bir birim vektör için en çok $\sqrt n$'dir, eşitlik $x = (1, \ldots, 1)/\sqrt n$ için sağlanır. Bu yüzden norm $\sqrt n \, \lVert X_1 \rVert_{\psi_2} = \sqrt{n / \log 2}$'dir. @eq:rvd-crude içindeki $\sqrt n$ çarpanı ortaya çıkabilir.
2. $2 e^{-375 t^2} \le 10^{-6}$ eşitsizliği $t \ge \sqrt{\log(2 \cdot 10^6) / 375} = 0.197$ için sağlanır.
3. Evet. $\langle \xi g, x \rangle^2 \le 2 \langle g, x \rangle^2$'dir, bu yüzden norm en çok $\sqrt2 \cdot \sqrt{8/3} < 2.31$'dir. Demek ki normu sınırlı olan izotrop bir vektörün uzunluğunun $\sqrt n$'ye yakın olması gerekmez.
:::

::: answer chk:rvd-maxwell
1. Hayır. $\theta$ vektörü, $\mathbb{R}^n$'de ölçüsü $0$ olan küre üzerindedir. $k = n - 1$ için @eq:rvd-coordinates içindeki üs $-\frac12$'dir, bu yüzden yoğunluk $\lvert y \rvert = 1$ yakınında büyüktür.
2. Yoğunluk $[-1, 1]$ üzerinde $\frac34 (1 - x^2)$'dir ve $\mathbb{P}(\lvert \theta_1 \rvert \le \frac12) = 2 \cdot \frac34 \big( \frac12 - \frac1{24} \big) = \frac{11}{16} = 0.6875$.
3. $0.0316 = 1/\sqrt{1000}$'dir, bu yüzden pay $\mathbb{P}(\lvert \sqrt n \, \theta_1 \rvert \le 1)$'dir. Bu, standart normal bir $Z$ için $\mathbb{P}(\lvert Z \rvert \le 1) = 0.683$ değerine yakındır.
:::

::: answer chk:rvd-almost-orthogonal
1. $10^6 \le e^{n/400}$ koşulu $n \ge 400 \log(10^6)$, yani $n \ge 5527$ verir.
2. Birleşim sınırı bağımsızlık gerektirmez. Kötü olayların olasılıklarını toplar.
3. $\pm e_1, \ldots, \pm e_n$ vektörlerinin çarpımları $0$ ve $-1$'dir. $\langle x_i, x_j \rangle \le 0$ koşulu ters vektörlere izin verir ve bunlar ortogonal değildir.
:::

::: answer chk:rvd-grothendieck
1. $u = v$ için açı $0$'dır. İşaretler hiçbir zaman farklı olmaz ve ortalama $\frac2\pi \cdot \frac\pi2 = 1$'dir. $u = -v$ için açı $\pi$'dir. İşaretler hemen hemen kesin olarak farklıdır ve ortalama $-1$'dir.
2. Her ikisi de $n$'dir. Her $\langle u_i, v_i \rangle$ terimi en çok $1$'dir ve $s_i = t_i$ işaretleri bu değere ulaşır.
3. Adım 2'de. $\arcsin \sin y = y$ eşitliği yalnızca $\lvert y \rvert \le \frac\pi2$ için geçerlidir.
:::

::: answer chk:rvd-computing
1. Yönlerin küçük bir konisinin olasılığı, orijinden küpün sınırına o yöndeki uzaklığın $n$'inci kuvvetiyle orantılıdır. Bu uzaklık $e_1$ için $1$, bir köşe için $\sqrt n$'dir. Bu yüzden köşelerin yönleri fazla sık görülür.
2. $\theta$'yı küre üzerinde düzgün, $u$'yu $[0, 1]$ üzerinde düzgün ve ikisini bağımsız alın. $(1 + (2^n - 1) u)^{1/n} \, \theta$ döndürün, çünkü $r$ yarıçapının içindeki hacim $r^n - 1$ ile orantılıdır.
:::

## Alıştırmalar

::: solution exr:rvd-cube
1. $\mathbb{E}[U_i^2] = \int_0^1 x^2 \, dx = \frac13$'tür, bu yüzden $\mathbb{E} \lvert U \rvert^2 = \frac n3$. Koordinatlar bağımsızdır ve ortalamaları $0$'dır, bu yüzden $\mathbb{E}[U U^{\mathsf T}] = \frac13 I_n$ ve $s = \sqrt3$.
2. $sU$'nun koordinatları $\sqrt3$ ile sınırlıdır, bu yüzden @thm:rvd-norm uygulanır ve $\lvert sU \rvert - \sqrt n$'nin, $n$'ye bağlı olmayan bir sınırı olan bir alt Gauss normu vardır. Bir köşenin uzunluğu $\sqrt{3n}$'dir. Demek ki $[-\sqrt3, \sqrt3]^n$'nin hacminin hemen hemen tamamı, köşelerden uzakta ve merkezden uzakta, $\sqrt n$ yarıçaplı kürenin çevresindeki ince bir kabuktadır.
:::

::: solution exr:rvd-diagonal
1. $\cos \alpha = \langle d, e_1 \rangle / \lvert d \rvert = 1/\sqrt n = 0.01$'dir, bu yüzden $\alpha = 89.43$ derecedir.
2. Bir $x$ birim vektörü için kosinüsler $x_1, \ldots, x_n$'dir ve $\sum x_i^2 = 1$'dir. Bütün $\lvert x_i \rvert < 1/\sqrt n$ ise toplam $1$'den küçüktür. Demek ki köşegenler, kosinüslerin mutlak değerlerinin en büyüğünün olabildiğince küçük olduğu vektörlerdir.
:::

::: solution exr:rvd-three-points
1. $W$, sütunları $\frac{1}{\sqrt3} (a_i, 1)$ olan $3 \times 3$ matris olsun. Burada $a_i$ iki satırı doldurur. O zaman şu elde edilir:
$$ W W^{\mathsf T} = \frac13 \sum_i \begin{pmatrix} a_i a_i^{\mathsf T} & a_i \\ a_i^{\mathsf T} & 1 \end{pmatrix} = \begin{pmatrix} \Sigma & 0 \\ 0 & 1 \end{pmatrix} . $$
Demek ki $X$ ancak ve ancak $W$ ortogonal ise, yani $W^{\mathsf T} W = I$ ise izotroptur. $W^{\mathsf T} W$'nin elemanları $\frac13 (\langle a_i, a_j \rangle + 1)$'dir. Koşul, $\lvert a_i \rvert^2 = 2$ ve $i \ne j$ için $\langle a_i, a_j \rangle = -1$ olmasıdır: $\sqrt2$ yarıçaplı çember üzerinde, aralarındaki açıların kosinüsü $-\frac12$, yani açıları $120$ derece olan üç nokta.
2. Ortalama $0$ ise iki nokta ve orijin bir doğru üzerindedir. Ortogonal yöndeki izdüşüm $0$'dır, bu yüzden dağılım izotrop değildir. $\frac12$ olasılıklı $\sqrt2 e_1$ ve $\sqrt2 e_2$ noktaları, @prop:rvd-gallery içindeki dördüncü dağılımı verir ve ortalaması $\frac{1}{\sqrt2}(1, 1)$'dir.
:::

::: solution exr:rvd-sum-isotropic
1. Bağımsızlık gereğince $\mathbb{E}[X Y^{\mathsf T}] = \mu \nu^{\mathsf T}$. Matris $2 I_n + \mu \nu^{\mathsf T} + \nu \mu^{\mathsf T}$'dir.
2. $\mu = 0$ için matris $2 I_n$'dir, bu yüzden $s = 1/\sqrt2$.
3. $1$ boyutunda $2 + 2 \mu \nu = 1$ olması gerekir. $X$, $0$ ve $\sqrt2$ değerlerini $\frac12$ olasılıkla alsın ve $-Y$, $X$'in bağımsız bir kopyası olsun. O zaman $\mathbb{E}[X^2] = 1$, $\mu = \frac{1}{\sqrt2} = -\nu$ ve $\mu \nu = -\frac12$ olur. Gerçekten de $X + Y$, $\frac14$'er olasılıkla $\sqrt2$ ya da $-\sqrt2$, öbür durumlarda $0$'dır.
:::

::: solution exr:rvd-isotropic-proof
*Madde 1.* @eq:rvd-sigma gereğince koşul, bütün $x$ için $x^{\mathsf T} \Sigma x = \lvert x \rvert^2$ olmasıdır. Bu, $\Sigma = I_n$ için sağlanır. Tersine, alıştırmadaki formül bu koşulla birlikte bütün $x$ ve $y$ için $4 x^{\mathsf T} \Sigma y = \lvert x + y \rvert^2 - \lvert x - y \rvert^2 = 4 \langle x, y \rangle$ verir. $x = e_i$ ve $y = e_j$ ile bu, $\Sigma_{ij} = \langle e_i, e_j \rangle$ demektir.

*Madde 2.* $\lvert X \rvert^2 = \operatorname{tr}(X X^{\mathsf T})$'dir ve iz, elemanların sonlu bir toplamıdır. Bu yüzden $\mathbb{E} \lvert X \rvert^2 = \operatorname{tr} \Sigma = \operatorname{tr} I_n = n$.

*Madde 3.* $\langle X, Y \rangle^2$ değişkeni negatif değildir ve ortak dağılım bir çarpımdır, bu yüzden Tonelli teoremi (@thm:fub-tonelli) önce $Y$ üzerinden ortalama almaya izin verir. Sabit $x$ için Madde 1 gereğince $\mathbb{E} \langle x, Y \rangle^2 = \lvert x \rvert^2$. Bu yüzden Madde 2 gereğince $\mathbb{E} \langle X, Y \rangle^2 = \mathbb{E} \lvert X \rvert^2 = n$.
:::

::: solution exr:rvd-whitening
1. $\mathbb{E}[A X (AX)^{\mathsf T}] = A \Sigma A^{\mathsf T} = (A \Sigma^{1/2}) (A \Sigma^{1/2})^{\mathsf T}$. Bu matris ancak ve ancak $Q = A \Sigma^{1/2}$ ortogonal ise $I_n$'dir ve o zaman $A = Q \Sigma^{-1/2}$.
2. $B = \Sigma^{1/2}$ olsun. Bu matris pozitif tanımlıdır ve $\det B = \delta$'dır. $b_1, b_2$ özdeğerleri için $(b_1 + b_2)^2 = b_1^2 + b_2^2 + 2 b_1 b_2 = \operatorname{tr} \Sigma + 2 \delta$'dır, bu yüzden $\operatorname{tr} B = \tau$. Cayley-Hamilton teoremi $B^2 - \tau B + \delta I = 0$ olduğunu söyler ve $B^2 = \Sigma$'dır. Bu yüzden $B = (\Sigma + \delta I)/\tau$.
3. $\det \Sigma = 4 - 2.25 = 1.75$'tir, bu yüzden $\delta = 1.3229$ ve $\tau = \sqrt{5 + 2.6458} = 2.7651$. Satırları $(p, q)$ ve $(q, r)$ olan simetrik bir $2 \times 2$ matrisin tersinin satırları, determinanta bölünmüş olarak $(r, -q)$ ve $(-q, p)$'dir. Sonuç şudur:
$$ \Sigma^{1/2} = \begin{pmatrix} 1.925 & 0.542 \\ 0.542 & 0.840 \end{pmatrix} , \qquad \Sigma^{-1/2} = \begin{pmatrix} 0.635 & -0.410 \\ -0.410 & 1.455 \end{pmatrix} . $$
:::

::: solution exr:rvd-variance-half
1. Dışbükeylik $\Gamma(\frac n2)^2 \le \Gamma(\frac{n-1}2) \, \Gamma(\frac{n+1}2) = \frac{2}{n-1} \, \Gamma(\frac{n+1}{2})^2$ verir. @eq:rvd-mean-length gereğince $(\mathbb{E} \lvert g \rvert)^2 = 2 \, \Gamma(\frac{n+1}{2})^2 / \Gamma(\frac n2)^2 \ge n - 1$. Bu yüzden $\operatorname{Var} \lvert g \rvert \le 1$. $n = 1$ için varyans $1 - \frac2\pi$'dir.
2. $z = \sqrt a$ ve $a - 1 = (z-1)(z+1)$ ile sol taraf, şu ifadenin mutlak değeridir:
$$ (z - 1) \Big( 1 - \frac{z+1}{2} + \frac{(z-1)(z+1)^2}{8} \Big) = (z-1)^2 \, \frac{(z+1)^2 - 4}{8} = \frac{(z-1)^3 (z+3)}{8} . $$
Sağ taraf $\frac12 \lvert z - 1 \rvert^3 (z+1)^3$'tür ve $z + 3 \le 3(z+1) \le 4 (z+1)^3$.
3. $Y_i = g_i^2 - 1$ değişkenleri için $\mathbb{E}[Y_i^2] = 2$ ve $\mathbb{E}[Y_i^4] = 105 - 4 \cdot 15 + 6 \cdot 3 - 4 + 1 = 60$. $\mathbb{E}[(\sum Y_i)^4]$ içinde yalnızca eşit çiftli terimler kalır, bu yüzden değeri $60 n + 3 n(n-1) \cdot 4 = 12 n^2 + 48 n$'dir. $n^2$ ve $n^4$ ile bölmek iki formülü verir. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \mathbb{E} \lvert a - 1 \rvert^3 \le \Big( \frac2n \cdot \frac{12 n^2 + 48 n}{n^4} \Big)^{1/2} \le \frac{C}{n^{3/2}} . $$
Madde 2 ve $\mathbb{E}[a] = 1$, $\mathbb{E} \sqrt a = 1 - \frac{1}{4n} + \rho_n$ verir, burada $\lvert \rho_n \rvert \le C n^{-3/2}$. Bu yüzden $(\mathbb{E} \lvert g \rvert)^2 = n (\mathbb{E} \sqrt a)^2 = n - \frac12 + \rho_n'$, burada $\lvert \rho_n' \rvert \le C n^{-1/2}$, ve $\operatorname{Var} \lvert g \rvert = n - (\mathbb{E} \lvert g \rvert)^2 \to \frac12$.
:::

::: solution exr:rvd-archimedes
1. $n = 3$ ve $k = 1$ için @eq:rvd-coordinates içindeki üs $0$'dır, bu yüzden yoğunluk $[-1, 1]$ üzerinde sabittir. Yüksekliği $h$ olan bir kuşağın olasılığı $\frac h2$, alanı $\frac h2 \cdot 4\pi = 2 \pi h$'dir.
2. Düzlemler $\pm \sin 30^\circ = \pm \frac12$ yüksekliklerindedir, bu yüzden $h = 1$ ve pay $\frac12$'dir. Yüzeyin yarısı bu kuşaktadır.
3. $\frac{n-3}{2}$ üssü yalnızca $n = 2$ için negatiftir, orada $\theta_1$'in yoğunluğu $\frac{1}{\pi \sqrt{1 - x^2}}$'dir. $n = 1$ için bütün kütle uçlardadır.
:::

::: solution exr:rvd-two-random
1. $\sqrt n \, \theta$ ve $\sqrt n \, \theta'$ bağımsız ve izotroptur. @prop:rvd-isotropic içindeki Madde 3, $n^2 \, \mathbb{E} \langle \theta, \theta' \rangle^2 = n$ verir.
2. Kare için Markov eşitsizliği gereğince $\mathbb{P}(\lvert \langle \theta, \theta' \rangle \rvert \ge 2/\sqrt n) \le \frac14$. Sabit $\theta'$ için @eq:rvd-density-bound sonrasındaki sınır $\mathbb{P}(\lvert \langle \theta, \theta' \rangle \rvert \le \frac{1}{2 \sqrt n}) \le 0.4$ verir ve Tonelli teoremi rastgele $\theta'$ için aynısını verir. Geri kalanın olasılığı en az $1 - 0.25 - 0.4 = 0.35$'tir.
3. $n = 2$ için yoğunluğun üssü $-\frac12$'dir ve yoğunluk $0$'da en büyük değildir, bu yüzden $c_2$ ile sınırlı değildir. $\theta$ ile $\theta'$ arasındaki açı $[0, \pi]$ üzerinde düzgündür. Bu yüzden olasılık $\frac2\pi \arcsin \frac{1}{2 \sqrt2} = 0.230$'dur.
:::

::: solution exr:rvd-basis-norm
1. $s > 0$ olsun. $y_i = x_i^2$ olmak üzere bir $x$ birim vektörü için ortalama $F(y) = \frac1n \sum_i e^{n y_i / s^2}$'dir. Bu, $\{ y_i \ge 0, \sum y_i = 1 \}$ simpleksi üzerinde dışbükey bir fonksiyondur. Simpleksin bir noktası, köşelerin $y_i$ ağırlıklarıyla ortalamasıdır, bu yüzden $F$ en çok bir köşedeki en büyük değeri kadardır. Bütün köşeler $\frac1n (e^{n/s^2} + n - 1)$ verir. Bu değer ancak ve ancak $e^{n/s^2} \le n + 1$, yani $s \ge \sqrt{n/\log(n+1)}$ ise en çok $2$'dir.
2. $n \ge \frac12 e^{n/K^2}$'den $K \ge \sqrt{n / \log(2n)}$ elde ederiz. İki sayının oranı $1$'e yakınsar. Demek ki taban, $n$ nokta üzerindeki izotrop bir dağılım için mümkün olan en küçük norma hemen hemen sahiptir.
3. Eşit olasılıklı $\pm \sqrt n \, e_i$ noktaları. İşaret $\langle X, x \rangle^2$'yi değiştirmez, bu yüzden ikinci momentler matrisi ve norm aynıdır.
:::

::: solution exr:rvd-small-ball
1. $\mathbb{E} e^{-\lambda X_i^2} \le M \int_{\mathbb{R}} e^{-\lambda x^2} \, dx = M \sqrt{\pi/\lambda}$.
2. Olay $\sum X_i^2 \le t^2 n$'dir. $\exp(-\lambda \sum X_i^2)$ için Markov eşitsizliği ve bağımsızlık şunu verir:
$$ \mathbb{P}(\lvert X \rvert \le t \sqrt n) \le e^{\lambda t^2 n} \prod_{i=1}^n \mathbb{E} e^{-\lambda X_i^2} \le \big( e^{\lambda t^2} M \sqrt{\pi/\lambda} \big)^n . $$
$\lambda = \frac{1}{2 t^2}$ ile parantez $\sqrt e \, M \sqrt{2 \pi} \, t$ olur. Gauss vektörü için $M = 1/\sqrt{2\pi}$'dir ve $t = 0.1$, $(0.1 \sqrt e)^n = 0.165^n$ verir. @eq:rvd-norm-tail içinde sapma $0.9 \sqrt n$ ve $K^4 = \frac{64}{9}$'dur, bu yüzden sınır yalnızca $2 e^{-0.0046 n}$'dir. Küçük $t$ için yeni sınır $0$'a yakınsar, eskisi yakınsamaz.
3. @ex:rvd-sparse içinde $\mathbb{P}(\lvert X \rvert = 0) = (1 - p)^n > 0$. Bu yüzden her $M$ için, $t$ yeterince küçükse olasılık $(C M t)^n$'nin üzerindedir.
:::

::: solution exr:rvd-ball
1. @alg:rvd-sphere gereğince $U = u^{1/n} \theta$ ve $\mathbb{P}(\lvert U \rvert \le \rho) = \rho^n$'dir, bu yüzden $\mathbb{E} \lvert U \rvert^2 = \int_0^1 \rho^2 \, n \rho^{n-1} \, d\rho = \frac{n}{n+2}$. $u^{1/n}$ ve $\theta$ çarpanları bağımsızdır, bu yüzden $\mathbb{E}[U U^{\mathsf T}] = \frac{n}{n+2} \cdot \frac1n I_n$ ve $X$ izotroptur.
2. Bir $x$ birim vektörü için $\lvert \langle X, x \rangle \rvert \le \sqrt{n+2} \; \lvert \langle \theta, x \rangle \rvert = \sqrt{\frac{n+2}{n}} \; \lvert \langle \sqrt n \, \theta, x \rangle \rvert$. Norm mutlak değerle birlikte artar, bu yüzden @thm:rvd-sphere gereğince en çok $\sqrt{\frac{n+2}{n}} \sqrt{\frac83} \le \sqrt3 \sqrt{\frac83} = \sqrt8$'dir.
:::

::: solution exr:rvd-five-cycle
1. Komşular arasındaki açı $\frac{4\pi}{5}$, yani $144$ derecedir. Toplam $5 \cdot \frac{1 - \cos 144^\circ}{2} = 4.5225$'tir.
2. $G$ komşuluk matrisi olsun. Ayrıtlar üzerindeki toplam $\sum \langle u_i, u_j \rangle = \frac12 \sum_{i,j} G_{ij} \langle u_i, u_j \rangle$'dir. Vektörlerin her koordinatı için $G$'nin kuadratik formu, en az en küçük özdeğer çarpı kareler toplamı kadardır. Bu yüzden toplam en az $\frac12 \cdot 2 \cos \frac{4\pi}{5} \cdot 5 = 5 \cos \frac{4\pi}{5}$'tir ve $M_v \le \frac52 (1 - \cos \frac{4\pi}{5})$ olur, bu da madde 1'deki değerdir. $G$'nin özdeğerleri $2 \cos \frac{2 \pi k}{5}$, özvektörleri $(e^{2 \pi i k j / 5})_j$'dir ve en küçüğü $k = 2$ için olandır.
3. @lem:rvd-sign-identity gereğince her ayrıt $\frac{144}{180}$ olasılıkla kesilir, bu yüzden ortalama $5 \cdot \frac45 = 4$'tür. Bir döngünün bir kesiminde çift sayıda ayrıt vardır, çünkü tam bir turdan sonra ilk parçaya dönülür. Bu yüzden $M \le 4$'tür ve $4$ ayrıtlı bir kesim vardır. Her iki oran da $4/4.5225 = 0.8845$'tir. Yuvarlanmış kesimin değeri hiçbir zaman $4$'ün üzerinde değildir ve ortalaması $4$'tür, bu yüzden hemen hemen kesin olarak $4$'tür.
:::

::: solution exr:rvd-psd-grothendieck
1. $B$ pozitif yarı tanımlı olduğundan, $W = B^{1/2}$ matrisi ile $b_{ij} = \sum_k w_{ki} w_{kj}$ olur. Bu yüzden $\sum a_{ij} b_{ij} = \sum_k \big( \sum_{i,j} a_{ij} w_{ki} w_{kj} \big)$'dir ve her parantez $A$'nın kuadratik formunun bir değeridir.
2. $g$'yi $u_i$'lerin germesinde alın ve $s_i = \operatorname{sgn} \langle g, u_i \rangle$ olsun. @lem:rvd-sign-identity gereğince şu geçerlidir:
$$ 1 \ge \mathbb{E} \sum_{i,j} a_{ij} s_i s_j = \frac2\pi \sum_{i,j} a_{ij} \arcsin \langle u_i, u_j \rangle . $$
Arksinüs $\arcsin s = s + \sum_{q \ge 3, \text{ tek}} \gamma_q s^q$ biçimindedir, burada $\gamma_q > 0$'dır ve seri $\lvert s \rvert \le 1$ için yakınsar. @eq:rvd-tensor-power gereğince $(\langle u_i, u_j \rangle^q)_{i,j}$ matrisi bir iç çarpımlar matrisidir, bu yüzden pozitif yarı tanımlıdır. Madde 1, $q \ge 3$ olan her terimin negatif olmayan bir sayı eklediğini gösterir. Bu yüzden $\sum a_{ij} \arcsin \langle u_i, u_j \rangle \ge \sum a_{ij} \langle u_i, u_j \rangle$.
3. $N$ vektörlük aileler üzerinde $(u, v) \mapsto \sum a_{ij} \langle u_i, v_j \rangle$ simetrik bir çift doğrusal formdur ve pozitif yarı tanımlıdır: $A$'nın kuadratik formunu her koordinata uygulayın. Cauchy-Schwarz eşitsizliği, bu formun mutlak değerini $(u, u)$ ve $(v, v)$'deki değerlerin çarpımının köküyle sınırlar ve madde 2 gereğince bu değerlerin her biri en çok $\frac\pi2$'dir.
:::

::: solution exr:rvd-frame
1. @eq:rvd-frame gereğince $x = \frac1A \sum \langle x, u_i \rangle u_i$. Bu yüzden $u_i$'ler $\mathbb{R}^n$'yi gerer ve $N \ge n$.
2. Hata $\frac1A \sum z_i u_i$'dir. $z_i$'ler korelasyonsuzdur, bu yüzden karesinin ortalaması $\frac{\sigma^2}{A^2} \sum \lvert u_i \rvert^2 = \frac{\sigma^2}{A^2} \, nA = \frac{n \sigma^2}{A}$'dır. Birim vektörler için $A = \frac Nn$ ve ortalama $\frac{n^2 \sigma^2}{N}$'dir. Ortonormal bir taban için bu değer $n \sigma^2$'dir, bu yüzden vektör fazlalığı hatayı $\frac Nn$'ye böler.
3. $x = u_j$ için @eq:rvd-frame, $A \lvert u_j \rvert^2 = \sum_i \langle u_j, u_i \rangle^2 \ge \lvert u_j \rvert^4$ verir, bu yüzden $\lvert u_j \rvert^2 \le A$. Öbür sayılar şunu verir:
$$ \sum_{i \ne j} \langle x, u_i \rangle u_i = (A I_n - u_j u_j^{\mathsf T}) \, x . $$
Matrisin özdeğeri $u_j$ yönünde $A - \lvert u_j \rvert^2$, ortogonal yönlerde $A$'dır. $\lvert u_j \rvert^2 < A$ için matris tersinirdir ve $x$ bilinir. $\lvert u_j \rvert^2 = A$ için yukarıdaki eşitsizlik bir eşitliktir, bu yüzden bütün $i \ne j$ için $\langle u_j, u_i \rangle = 0$. O zaman öbür sayılar $x$ ve $x + u_j$ için aynıdır.
:::

::: solution exr:rvd-total-variation
*Madde 1.* $\lvert f_n - \varphi_k \rvert$'nin integrali en çok $2$'dir, bu yüzden sınır $n < 20k$ için geçerlidir. Her iki yoğunluğun integrali $1$'dir, bu yüzden şu geçerlidir:
$$ \int \lvert f_n - \varphi_k \rvert = 2 \int (f_n - \varphi_k)_+ = 2 \int \varphi_k \Big( \frac{f_n}{\varphi_k} - 1 \Big)_+ \le 2 \Big( \sup \frac{f_n}{\varphi_k} - 1 \Big) . $$

*Madde 2.* $n \ge 20k$ ve $m = \frac{n-k-2}{2} > 0$ olsun. O zaman $h'(s) = \frac12 - \frac{m}{n-s}$ türevi, $n - s = 2m$ için, yani $s = k + 2$ için $0$'dır. İkinci türev $h''(s) = - \frac{m}{(n-s)^2} < 0$'dır, bu yüzden $s_0$ maksimumdur. $s \le \frac n2$ için $\lvert h''(s) \rvert \le \frac n2 \cdot \frac{4}{n^2} = \frac2n$. Ayrıca $s_0 \le 3k \le \frac{3n}{20}$ sayısı $[0, \frac n2]$ içindedir. $s_0$'da Taylor formülü iddiayı verir.

*Madde 3.* @prop:rvd-coordinates gereğince bir $b$ sabiti ile $f_n(x) / \varphi_k(x) = b \, e^{h(\lvert x \rvert^2)}$ olur. $f_n$'nin integrali $1$'dir, bu yüzden $b \, \mathbb{E} e^{h(S)} = 1$ ve supremum $b \, e^{h(s_0)} = 1 / \mathbb{E} e^{h(S) - h(s_0)}$'dır. $e^y \ge 1 + y$ ve Madde 2 ile şu elde edilir:
$$ \mathbb{E} e^{h(S) - h(s_0)} \ge \mathbb{E} \Big[ \Big( 1 - \frac{(S - s_0)^2}{n} \Big) \mathbf{1}\{ S \le \tfrac n2 \} \Big] \ge 1 - \mathbb{P}\big( S > \tfrac n2 \big) - \frac{2k+4}{n} . $$
Burada $S$, $k$ tane normal değişkenin karelerinin toplamıdır, ortalaması $k$ ve varyansı $2k$'dir, bu yüzden $\mathbb{E}[(S - k - 2)^2] = 2k + 4 \le 6k$. $\frac n2 - k \ge \frac{9n}{20}$ ve $n \ge 20$ ile Chebyshev eşitsizliği şunu verir:
$$ \mathbb{P}\big( S > \tfrac n2 \big) \le \frac{2k \cdot 400}{81 n^2} \le \frac{k}{2n} . $$
Bu yüzden ortalama en az $1 - w$'dir, burada $w = 6.5 \, \frac kn \le 0.325$. İntegral en çok $2 \big( \frac{1}{1-w} - 1 \big) = \frac{2w}{1-w} \le \frac{13}{0.675} \cdot \frac kn \le 20 \, \frac kn$'dir.

*Madde 4.* $X_1, X_2, \ldots$ öyle bir dizi olsun ki $X^{(n)} = (X_1, \ldots, X_n)$'nin dağılımı her $n$ için dönmeler altında değişmez olsun. Bütün dizinin bir karışım olduğunu gösterelim: bir $\mu$ dağılımından $r \ge 0$ çekin, sonra $N(0, r^2)$ dağılımlı bağımsız değişkenler çekin.

*Uzunluk ve yön.* $\theta$, $S^{n-1}$ üzerinde düzgün ve $X = X^{(n)}$'den bağımsız olsun. Değişmezlik gereğince $\mathbb{E} \, e^{i \langle \xi, X \rangle}$ yalnızca $\lvert \xi \rvert$'ye bağlıdır, bu yüzden $\xi$ yerine $\lvert \xi \rvert \theta$ konabilir. Sabit $X$ için $\langle \theta, X \rangle$ değişkeninin dağılımı $\lvert X \rvert \, \theta_1$'inkidir ve sabit $\xi$ için $\langle \xi, \theta \rangle$ değişkeninin dağılımı $\lvert \xi \rvert \, \theta_1$'inkidir. Bu yüzden şu geçerlidir:
$$ \mathbb{E} \, e^{i \langle \xi, X \rangle} = \mathbb{E} \, e^{i \lvert \xi \rvert \langle \theta, X \rangle} = \mathbb{E} \, e^{i \lvert \xi \rvert \lvert X \rvert \theta_1} = \mathbb{E} \, e^{i \langle \xi , \lvert X \rvert \theta \rangle} . $$
@prop:chf-vector-uniqueness gereğince $X$'in dağılımı $\lvert X \rvert \, \theta$'nınkidir, burada $\theta$, $\lvert X \rvert$'den bağımsızdır. $0$ uzunluğuna izin verilir.

*Sonlu $n$ için karışım.* $\mu_n$, $r_n = \lvert X^{(n)} \rvert / \sqrt n$'nin dağılımı ve $Z$, $\mathbb{R}^k$'de standart bir Gauss vektörü olsun. $n > k$ olsun. $r_n$'nin sabit bir $r$ değeri için $(X_1, \ldots, X_k)$ vektörünün dağılımı, $r \sqrt n \, \theta$'nın ilk $k$ koordinatının dağılımıdır. Madde 3 ve Tonelli teoremi gereğince, $\mathbb{R}^k$ üzerinde $\lvert f \rvert \le 1$ olan her $f$ Borel fonksiyonu için şu geçerlidir:
$$ \Big\lvert \mathbb{E} f(X_1, \ldots, X_k) - \int \mathbb{E} f(rZ) \, d\mu_n(r) \Big\rvert \le \frac{40 k}{n} . $$

*Hiç kütle kaybolmaz.* $k = 1$ ve $a > 0$ alın. $r_n > a$ ve $\lvert Z \rvert > 1$ ise $r_n \lvert Z \rvert > a$'dır ve $\mathbb{P}(\lvert Z \rvert > 1) = 0.317 > \frac14$. Bu yüzden son sınır, $\lvert x \rvert > a$'nın $f$ göstergesi için şunu verir:
$$ \mathbb{P}(\lvert X_1 \rvert > a) \ge \tfrac14 \, \mathbb{P}(r_n > a) - \frac{40}{n} . $$
Burada $a \to \infty$ iken $\mathbb{P}(\lvert X_1 \rvert > a) \to 0$'dır ve bu olasılık $n$'ye bağlı değildir. Bu yüzden $\mu_n$ dağılımları sıkıdır. Prokhorov teoremi (@thm:wconv-prokhorov) gereğince bir alt dizi, $[0, \infty)$ üzerinde bir $\mu$ dağılımına zayıf yakınsar.

*Limit.* $f$ sürekli ve $\lvert f \rvert \le 1$ olsun. Baskın yakınsaklık gereğince $r \mapsto \mathbb{E} f(rZ)$ süreklidir ve sınırlıdır. Bu yüzden alt dizi boyunca yukarıdaki sınır $\mathbb{E} f(X_1, \ldots, X_k) = \int \mathbb{E} f(rZ) \, d\mu(r)$ verir. $\mu$ dağılımı $k$'ye bağlı değildir, bu yüzden bu eşitlik her $k$ için geçerlidir ve iddia budur.

*Makale.* Makalenin teoremi sonlu diziler hakkındadır: $n$ değişkenin dağılımı dönmeler altında değişmez ise ilk $k$ tanesinin dağılımı, $k/n$ mertebesinde bir hata farkıyla bir karışımdır. Yukarıdaki ikinci adım bunu $40$ sabitiyle ispatlar. Daha iyi olan @eq:rvd-diaconis-freedman sınırını ve $k/n$ mertebesinin doğru mertebe olduğunu ispatlamıyor, kaynak göstererek aktarıyoruz.
:::

::: solution exr:rvd-greedy
1. $1$ tohumuyla fonksiyon $108$, $161$ ve $214$ vektör tutar. Deneme sayısındaki her $10$ çarpanı yaklaşık $53$ vektör ekler, bu yüzden büyüme logaritmiktir: ne kadar çok vektör tutulursa yeni bir vektörün uyma olasılığı o kadar küçüktür.
2. Önerme $e^{50 \cdot 0.09 / 4} = 3.08$ verir, bu yüzden $N = 3$. Nedenlerden biri kuyruk sınırıdır: bir çift için $2 e^{-2.25} = 0.21$'dir, oysa gerçek olasılık $0.032$'dir. Gerçek sayıyla da birleşim sınırı yalnızca $N = 8$ verir. Asıl kayıp, ilk $N$ rastgele vektörde hiç kötü çift olmaması isteğidir. Açgözlü arama kötü vektörleri atar.
3. $1$ boyutunda bütün çarpımlar $\pm 1$'dir. $\varepsilon = 0.1$ ve $n = 50$ için tipik bir çarpım $1/\sqrt{50} = 0.14$'tür ve bu zaten fazla büyüktür, bu yüzden hemen hemen her yeni vektör reddedilir. $10\,000$ denemeyle yalnızca $12$ vektör tutulur, oysa ortonormal bir tabanda $50$ vektör vardır. @ex:rvd-rank gereğince hiçbir yöntem $\frac{50}{1 - 50 \cdot 0.01} = 100$'den fazlasını bulmaz.
:::

::: solution exr:rvd-lean-trace
Normun karesi $\sum_i X_i^2$'dir. Toplamın integrali integrallerin toplamıdır, çünkü her $X_i^2$ integrallenebilirdir. Sonuç, `hiso` içindeki matrisin izidir:

```lean
open MeasureTheory

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {P : Measure Ω} {n : ℕ}
    {X : Ω → EuclideanSpace ℝ (Fin n)}
    (hint : ∀ i, Integrable (fun ω ↦ X ω i * X ω i) P)
    (hiso : (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) = (1 : Matrix (Fin n) (Fin n) ℝ)) :
    ∫ ω, ‖X ω‖ ^ 2 ∂P = n := by
  have h : ∫ ω, ‖X ω‖ ^ 2 ∂P
      = Matrix.trace (Matrix.of fun i j ↦ ∫ ω, X ω i * X ω j ∂P) := by
    simp only [EuclideanSpace.real_norm_sq_eq, Matrix.trace, Matrix.diag, Matrix.of_apply]
    simp only [pow_two]
    exact integral_finsetSum _ fun i _ ↦ hint i
  rw [h, hiso, Matrix.trace_one, Fintype.card_fin]
```

`hint` varsayımı ispatı kısaltır, ama `hiso` varsayımından çıkar. Lean'de integrallenebilir olmayan bir fonksiyonun integralinin değeri $0$'dır ve köşegen üzerindeki elemanlar $1$'dir.
:::
