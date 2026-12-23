---
title: "Çözümler"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/solutions.md
source_hash: "e5b201c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hos-opening
1. $|x^2 - 1| \le \frac1\lambda$ için, yani $x = \pm 1$'de uzunluğu yaklaşık $\frac1\lambda$ olan iki aralıkta. Bu, $\lambda^{-1/2}$'den çok daha kısadır, çünkü orada fazın türevi $\pm 2$'dir.
2. $x^2 + 2x = (x + 1)^2 - 1$ olduğundan integral $e^{-i\lambda} \sqrt{\pi/\lambda} \, e^{i\pi/4}$'tür.
3. $\lambda < 1$ için $\frac2\lambda$ sınırı $2$'den büyüktür ve $|I(\lambda)| \le 2$ her zaman geçerlidir.
:::

::: answer chk:hos-nonstationary
1. Burada $v = 1$ ve $Da = i a'$'dür. Kısmi integrasyon $\int e^{i\lambda x} a \, dx = -\frac{1}{i\lambda} \int e^{i\lambda x} a' \, dx = \frac1\lambda \int e^{i\lambda x} \, i a' \, dx$ verir.
2. Bütün $a \in C_c^\infty(\mathbb{R})$ için, çünkü her yerde $\varphi' \ge 1$'dir.
3. İntegral $2 \int_0^1 (1 - x) \cos(\lambda x) \, dx = \frac2\lambda \int_0^1 \sin(\lambda x) \, dx = 2\lambda^{-2} (1 - \cos\lambda)$'dır. Birinci kısmi integrasyonun sınır terimi yoktur, çünkü genlik süreklidir. İkincisinde genliğin türevinin sıçramaları kalır. Demek ki $k$ mertebeli türevdeki bir sıçrama yalnızca $\lambda^{-k-1}$ azalmasına izin verir.
4. Sabit tutulan $\lambda$ için integral, $s \to 0$ iken $\int a \, dx \ne 0$'a yakınsar. Tek bir sabitle bu, bütün $\lambda$'lar için $|\int a \, dx| \le \frac{C_1}{\lambda}$ verirdi ve bu yanlıştır. $|\varphi_s'| = s$ gradyanının ortak bir alt sınırı yoktur.
:::

::: answer chk:hos-van-der-corput
1. $g$ fonksiyonunun tek bir işareti vardır, dolayısıyla $|g(b) - g(a)|$, $|g(a)|$ ile $|g(b)|$'nin büyük olanından küçük olanı çıkarılınca kalan sayıdır. Bu, $c_1 = 2$ verir ve $c_{k+1} = 2c_k + 2$ ile $c_k = 2^{k+1} - 2$ elde ederiz.
2. Burada $\varphi''' = 6$'dır, dolayısıyla sınır $18 \, (6\lambda)^{-1/3} < 10 \lambda^{-1/3}$'tür.
3. Lemma uygulanamaz, çünkü $|x|$'in $0$'da ikinci türevi yoktur. İntegral yine de küçüktür. İntegral $2 \int_0^1 e^{i\lambda x} \, dx$'tir ve bu en çok $\frac4\lambda$'dır.
:::

::: answer chk:hos-stationary-phase
1. Kritik nokta $0$'dır; $\varphi(0) = 1$ ve $\varphi''(0) = -1$'dir. Ana terim $e^{i\lambda} \, e^{-i\pi/4} \, (\frac{2\pi}{\lambda})^{1/2} \, a(0)$'dır.
2. Tek bir adım $\frac{1}{2\lambda} \lVert g' \rVert_1$ verir ve bu yalnızca $O(\lambda^{-1})$'dir. Yeni integralin kritik noktası aynıdır ve bu integralin $O(\lambda^{-1/2})$ olduğunu kullanmalıyız.
3. $\mathbb{R}$ üzerindeki integral, $\lambda$ sabit tutulurken $v \to \infty$ için limit olarak tanımlıdır. Sabit tutulan $v$ için sınır terimleri $0$ değildir. Mertebeleri $\frac1\lambda$'dır ve bu, istediğimiz hatadan büyüktür.
:::

::: answer chk:hos-several-variables
1. Bunlar $(\frac\pi\lambda)^{n/2} \, e^{i\pi n/4} \, a(0)$ ve $(\frac\pi\lambda)^{n/2} \, e^{-i\pi n/4} \, a(0)$'dır.
2. $B_0 (B_0^{-1} B - 1)^k = (B B_0^{-1} - 1)^k B_0$'dır ve $B B_0^{-1}$, $B_0^{-1} B$'nin devriğidir. $k$ üzerinden toplam $B_0 R = R^{\mathsf T} B_0$ verir. Demek ki $R^{\mathsf T} B_0 R = B_0 R^2 = B$'dir.
3. Değişken değiştirme, her $z$ için kritik noktayı $y = 0$'a taşır. O zaman bütün $z$'ler için faz $Q$'dur ve yalnızca $b_z$ genliği $z$'ye bağlıdır. $b_z$ fonksiyonlarının ortak sınırları vardır.
:::

::: answer chk:hos-surfaces
1. $(y, |y|^2)$'deki normal $(-2y, 1)$'in bir katıdır. Demek ki $\omega_n \ne 0$ olan bütün yönler yalnız bir noktada normaldir. $\omega_n = 0$ için ve bunlara yakın bütün yönler için $\hat\mu$ her kuvvetten daha hızlı azalır, çünkü $\operatorname{supp} \psi$ üzerindeki normaller $\omega_n = 0$'dan uzak kalır.
2. Ölçekleme gereğince dönüşüm $r^{n-1} \hat\sigma(r\xi)$'dir. Demek ki en çok $C r^{n-1} (1 + r|\xi|)^{-(n-1)/2}$'dir.
3. $E$, $A \subseteq V$ üzerindeki $X(y) = (y, h(y))$ grafiği olsun. Koni, $A \times (0, 1]$'in $(y, t) \mapsto t X(y)$ altındaki görüntüsüdür. Bu dönüşümün Jacobi determinantı $t^{n-1} |{\det(DX, X)}|$'tir. $X$, $DX$'in sütunlarına dik bir birim vektör olduğundan bu, $t^{n-1} (\det DX^{\mathsf T} DX)^{1/2} = t^{n-1} (1 + |\nabla h|^2)^{1/2}$'dir. $t$ üzerinden integral $\frac1n$ çarpanını verir.
:::

::: answer chk:hos-lattice
1. $|\hat\rho(\xi)| \le C(1 + |\xi|)^{-2}$ ile $N_\delta$'nın hatası $C r \delta^{-1}$'dir. Bu, $\delta = 1$ için $R\delta$'ya eşittir. Bu, yalnızca @eq:hos-gauss-bound içindeki $O(R)$ sınırını verir.
2. $\chi_R$ fonksiyonu sürekli değildir ve $\sum |k|^{-3/2}$ serisi düzlemde ıraksar. Demek ki @thm:psum-lattice uygulanamaz.
3. Sayı $(2R + 1)^2 = 4R^2 + 4R + 1$, alan $4R^2$'dir. Hata $R$ mertebesindedir, çünkü her düz kenar $2R + 1$ tam sayı noktası içerir.
:::

::: answer chk:hos-operators
1. $(x - y)^2$ için $-2$'dir ve teorem bütün $a$'lar için uygulanır. $(x + y)^3$ için $6(x + y)$'dir ve teorem, $\operatorname{supp} a$ üzerinde $x + y \ne 0$ ise uygulanır.
2. Bölmeden sonra gradyan en az $c$'dir ve $y'$, $y$'ye yakınken de türevlerin ortak sınırları vardır. Demek ki tek bir sabit bütün $y, y'$ çiftleri için geçerlidir.
3. $|x - x_0| \le \varepsilon$ ise $\varphi(x, y) - \varphi(x_0, y)$, $|y - y_0| \le \frac\varepsilon\lambda$ yuvarı üzerinde en çok $C\varepsilon \cdot \frac\varepsilon\lambda$ değişir. Demek ki küçük $\varepsilon$ ve büyük $\lambda$ için hiçbir şey birbirini götürmez ve $|T_\lambda f(x)| \ge c \, (\frac\varepsilon\lambda)^n$'dir. $\lVert f \rVert_2 = C (\frac\varepsilon\lambda)^{n/2}$ olduğundan $T_\lambda$'nın normu en az $c_\varepsilon \lambda^{-n/2}$'dir.
:::

::: answer chk:hos-spherical
1. $p = 2$ için $\kappa = \frac32 - 2 = -\frac12$, $p = \frac32$ için $\kappa = 0$ elde ederiz. Demek ki $p = \frac32$ uç noktadır.
2. $2^{-j(n-2)/2}$ olan $L^2$ sınırlarının toplamında. $n = 2$ için bunlar küçülmez.
3. $L^2$ sınırları teoremi yalnızca $p \ge 2$ için verir. $p < 2$ için $p$'nin altındaki bir üs için bir sınır gerekir ve bunun için elimizde yalnızca $M$ maksimal fonksiyonu vardır.
:::

## Alıştırmalar

::: solution exr:hos-quartic
$x = \lambda^{-1/4} y$ değişken değiştirmesi bunu $\lambda = 1$'e indirger. $\operatorname{Re} z > 0$ için
$$ \int_0^\infty e^{-zx^4} \, dx = \Gamma(\tfrac54) \, z^{-1/4} . $$
$z > 0$ için bu bir değişken değiştirmedir ve iki taraf da $z$'ye göre holomorftur. $z = \varepsilon - i$ olsun ve $\varepsilon \to 0$ yapalım. $e^{-zx^4} = -\frac{1}{4zx^3} \frac{d}{dx} e^{-zx^4}$ ile kısmi integrasyon, $[u, v]$ üzerindeki integralin en çok $Cu^{-3}$ olduğunu, $C$ bütün $0 \le \varepsilon \le 1$ için aynı olmak üzere, gösterir. Demek ki $\varepsilon \to 0$ limiti ile has olmayan integral yer değiştirebilir ve değer $\Gamma(\frac54) (-i)^{-1/4} = \Gamma(\frac54) \, e^{i\pi/8}$'dir.
:::

::: solution exr:hos-critical-points
Kritik noktalar $\pm 1$'dir; $\varphi''(\pm 1) = \pm 2$ ve $\varphi(\pm 1) = \mp \frac23$'tür. $J = (-1, 1)$ için $a$'nın desteğinde kritik nokta yoktur, dolayısıyla integral her kuvvetten daha hızlı azalır. $J = (0, 2)$ için mertebe $\lambda^{-1/2}$'dir ve ana terim $e^{-2i\lambda/3} \, e^{i\pi/4} \, (\frac\pi\lambda)^{1/2} \, a(1)$'dir. $a(1) = 0$ ise ana terim $0$'dır.
:::

::: solution exr:hos-two-bounds
$2x + 1$ türevi monotondur ve en az $1$'dir, dolayısıyla $k = 1$, $\frac3\lambda$ verir. $\varphi'' = 2$ ile $k = 2$ durumu $\frac{8}{\sqrt{2\lambda}}$ verir. Birinci sınır $\lambda > \frac{9}{32}$ için daha iyidir.
:::

::: solution exr:hos-saddle
Hesse matrisinin özdeğerleri $2$ ve $-2$'dir, dolayısıyla imza $0$ ve $|{\det H}| = 4$'tür. Ana terim $\frac{2\pi}{\lambda} \cdot \frac{a(0)}{2} = \frac{\pi}{\lambda} a(0)$'dır.
:::

::: solution exr:hos-monotone
$0 \le s \le 2\pi\lambda$ için $x(s) = \frac{1}{3\lambda} (2s + \sin s)$ olsun. Bu fonksiyon pürüzsüz ve artandır, $x(2\pi\lambda) = \frac{4\pi}{3}$'tür. $s(x)$ onun tersi ve $\varphi_\lambda(x) = \frac{s(x)}{\lambda}$ olsun. O zaman $\varphi_\lambda' = \frac{3}{2 + \cos s} \ge 1$'dir ve
$$ \int_0^{4\pi/3} e^{i\lambda\varphi_\lambda(x)} \, dx = \int_0^{2\pi\lambda} e^{is} \, \frac{2 + \cos s}{3\lambda} \, ds = \frac{\pi\lambda}{3\lambda} = \frac\pi3 . $$
Tek bir $C$ sabitiyle bir $\frac C\lambda$ sınırı büyük $\lambda$ için yanlıştır. $\varphi_\lambda'$ fonksiyonu yaklaşık $\lambda$ kez çıkıp iner.
:::

::: solution exr:hos-amplitude
$E(x) = \int_a^x e^{i\lambda\varphi(t)} \, dt$ olsun. $[a, x]$ üzerinde @thm:hos-van-der-corput gereğince $|E(x)| \le B = c_k \lambda^{-1/k}$'dir. $E$'nin $e^{i\lambda\varphi}$ sürekli türevi olduğundan ve $E(a) = 0$ olduğundan, gerçek ve sanal kısımlar için @thm:bv-parts şunu verir:
$$ \int_a^b e^{i\lambda\varphi} \, g \, dx = E(b) \, g(b) - \int_a^b E \, dg . $$
Birinci terim en çok $B |g(b)|$'dir. Son integrale yakınsayan $\sum_j E(x_j) (g(x_j) - g(x_{j-1}))$ toplamları en çok $B \, V(g)$'dir. $g$'nin sürekli bir türevi varsa $dg = g' \, dx$ ve $V(g) = \int |g'| \, dx$'tir.
:::

::: solution exr:hos-bessel
$\sin\theta$ fazının kritik noktaları, $\varphi = 1$, $\varphi'' = -1$ olan $\frac\pi2$ ve $\varphi = -1$, $\varphi'' = 1$ olan $\frac{3\pi}{2}$'dir. $\eta \in C_c^\infty((0, 2\pi))$ iki noktanın da yakınında $1$ olsun. @thm:hos-one-variable ve bir ayrışım gereğince, genliği $\eta$ olan integralin ana terimi, $O(r^{-3/2})$ hatasıyla,
$$ \Big( \frac{2\pi}{r} \Big)^{1/2} \big( e^{ir - i\pi/4} + e^{-ir + i\pi/4} \big) = 2 \Big( \frac{2\pi}{r} \Big)^{1/2} \cos\big( r - \tfrac\pi4 \big) $$
sayısıdır. $1 - \eta$ fonksiyonu, periyodu $2\pi$ olan ve kritik noktaların yakınında $0$ olan pürüzsüz bir fonksiyona genişler. Demek ki @thm:hos-nonstationary içindeki gibi bir periyot üzerinde iki kez kısmi integrasyon yapabiliriz. Sınır terimleri birbirini götürür ve bu parça $O(r^{-2})$'dir. $2\pi$ ile bölme @eq:hos-bessel eşitliğini verir.
:::

::: solution exr:hos-dirichlet
$|\frac{\sin x}{x}| \le 1$ olduğundan $|x| \le 1$ olan parça en çok $2$'dir. $1 \le u < v$ olsun. $[u, v]$ üzerinde $x$ fazı ve $g(x) = \frac1x$ genliği için $|g(v)| + V(g) = \frac1v + \frac1u - \frac1v = \frac1u \le 1$'dir. Demek ki $k = 1$ ve $\lambda = 1$ ile @prop:hos-amplitude bu parça için $3$ sınırını verir. Fonksiyon çift fonksiyondur, dolayısıyla $x \le -1$ olan parça da en çok $3$'tür. Toplam $8$'dir.
:::

::: solution exr:hos-segment
$\hat\mu(\xi) = \int e^{-2\pi i t\xi_1} \, \psi(t) \, dt = \hat\psi(\xi_1)$'dir. Bu $\xi_2$'ye bağlı değildir, dolayısıyla $\hat\mu(0, \xi_2) = \int \psi \, dt$'nin $(0, \pm 1)$ olan iki yönde azalması yoktur. $\hat\psi$ fonksiyonu $\frac{1}{|\xi_1|}$'in her kuvvetinden daha hızlı azalır ve verilen kümede $|\xi| \le (1 + \frac1c) |\xi_1|$'dir.
:::

::: solution exr:hos-morse
*Kritik nokta.* $\nabla_x \varphi$ dönüşümü $(x_0, z_0)$'da $0$'dır ve oradaki $x$'e göre türevi $H$'dir. @thm:implicit-function gereğince açık $V_1 \ni x_0$ ve $Z_1 \ni z_0$ yuvarları ve pürüzsüz bir $x_c \colon Z_1 \to V_1$ dönüşümü vardır; öyle ki $z \in Z_1$ için $x_c(z)$, $\varphi(\cdot, z)$'nin $V_1$'deki biricik kritik noktasıdır.

*Taylor formülü.* $x \in V_1$ ve $z \in Z_1$ için $x_c = x_c(z)$'den $x$'e giden doğru parçası $V_1$'dedir. Birinci türevler $x_c$'de $0$ olduğundan
$$ \varphi(x, z) = \varphi(x_c, z) + (x - x_c) \cdot B(x, z) (x - x_c) , \quad B(x, z) = \int_0^1 (1 - t) \, D_x^2 \varphi(x_c + t(x - x_c), z) \, dt . $$
$B$ matrisi simetriktir ve $(x, z)$'ye göre pürüzsüzdür. $x = x_c(z)$'de $\frac12 D_x^2 \varphi(x_c(z), z)$'dir. Özel olarak $B_0 = B(x_0, z_0) = \frac12 H$'dir.

*Kök.* Yuvarları, $\lVert B_0^{-1} B - 1 \rVert \le \frac12$ olacak biçimde küçültürüz. $\sum_k \binom{1/2}{k} A^k$ serisi ve $A$'nın elemanlarına göre bütün türevleri $\lVert A \rVert \le \frac12$ için düzgün yakınsar. Demek ki @eq:hos-root içindeki $R(x, z)$ pürüzsüzdür. $(1 + s)^{1/2}$'nin serisinin kendisiyle Cauchy çarpımı $1 + s$'dir ve tek bir matrisin kuvvetleri değişmelidir. Demek ki $R^2 = B_0^{-1} B$'dir. @chk:hos-several-variables içindeki ikinci soru gereğince $R^{\mathsf T} B_0 R = B_0 R^2 = B$'dir.

*Model.* @thm:spectral-real gereğince $B_0 = O^{\mathsf T} \Lambda O$ olan bir ortogonal $O$ matrisi ve bir köşegen $\Lambda$ matrisi vardır; pozitif özdeğerleri başa koyarız. $J$, bunların işaretlerinin köşegen matrisi ve $P = |\Lambda|^{1/2} O$ olsun. O zaman $B_0 = P^{\mathsf T} J P$'dir ve $w \cdot J w = Q(w)$, @eq:hos-model içindeki, $H$'nin işaretleriyle alınan formdur. Şunu tanımlarız:
$$ y(x, z) = P \, R(x, z) \, (x - x_c(z)) . $$
O zaman $Q(y(x, z)) = (x - x_c) \cdot R^{\mathsf T} P^{\mathsf T} J P R (x - x_c) = (x - x_c) \cdot B (x - x_c)$'dir. Bu, 3. özelliktir.

*Ters.* $x = x_c(z)$'de $PR$ çarpanının türevi $x - x_c = 0$ ile çarpılır. Demek ki
$$ D_x y(x_c(z), z) = P \, R(x_c(z), z) , \qquad D_x y(x_0, z_0) = P . $$
$\Psi(x, z) = (y(x, z), z)$ dönüşümünün $(x_0, z_0)$'daki türevi, tersinir köşegen blokları $P$ ve $1$ olan bir blok matristir. @thm:inverse-function gereğince bu dönüşüm $(x_0, z_0)$'ın bir komşuluğunda birebirdir ve oradaki görüntüsü açıktır. Tersi pürüzsüzdür (@rem:inv-ck). $V \times Z$ bu komşuluğun içinde ve $x_c(Z) \subseteq V$ olacak biçimde bir $V \subseteq V_1$ yuvarı ve sonra bir $Z \subseteq Z_1$ yuvarı seçeriz. $x_c$ sürekli ve $x_c(z_0) = x_0$ olduğundan bu mümkündür. Şimdi 1. ve 2. özellikler geçerlidir.

*Determinant.* $x = x_c(z)$'de $(D_x y)^{\mathsf T} J \, D_x y = R^{\mathsf T} B_0 R = B = \frac12 D_x^2 \varphi$'dir. $|{\det J}| = 1$ olduğundan bu, $|{\det D_x y}|^2 = 2^{-n} \, |{\det D_x^2 \varphi}|$ verir ve bu 4. özelliktir.
:::

::: solution exr:hos-cubic
$\varphi(t) = -2\pi (\xi_1 t + \xi_2 t^3)$ ile $\hat\mu(\xi) = \int e^{i\varphi(t)} \, \psi(t) \, dt$'dir. $|\hat\mu| \le \lVert \psi \rVert_1$ olduğundan $|\xi| \ge 1$ olduğunu varsayabiliriz.

*$|\xi_2| \ge \frac16 |\xi_1|$ durumu.* O zaman $|\xi| \le 7 |\xi_2|$'dir. $|\varphi'''| = 12\pi |\xi_2|$ olduğundan $k = 3$ ile @prop:hos-amplitude, $|\hat\mu(\xi)| \le C |\xi_2|^{-1/3} \le C |\xi|^{-1/3}$ verir.

*$|\xi_2| < \frac16 |\xi_1|$ durumu.* O zaman $|\xi| \le 2 |\xi_1|$'dir ve $[-1, 1]$ üzerinde $|\varphi'| \ge 2\pi (|\xi_1| - 3 |\xi_2|) \ge \pi |\xi_1|$'dir. $[-1, 0]$ üzerinde ve $[0, 1]$ üzerinde $\varphi'$ fonksiyonu monotondur. Demek ki $k = 1$ durumu $|\hat\mu(\xi)| \le \frac{C}{|\xi_1|} \le C |\xi|^{-1/3}$ verir.

*Üs.* $\frac13 < \beta < 1$ olmak üzere bütün $s \ne 0$ için $|\hat\mu(0, s)| \le C |s|^{-\beta}$ olduğunu varsayalım. $\hat\mu$ sınırlı olduğundan, daha büyük bir $\beta$ daha küçük olanların her birini de verir. $\kappa(s) = e^{-\pi s^2}$ olsun; demek ki $\hat\kappa = \kappa$'dır. Fubini teoremi gereğince
$$ \int \hat\mu(0, s) \, \delta\kappa(\delta s) \, ds = \int \psi(t) \, \kappa(t^3/\delta) \, dt = \delta^{1/3} \int \psi(\delta^{1/3} u) \, \kappa(u^3) \, du . $$
Sol taraf en çok $C\delta^\beta \int |s|^{-\beta} \kappa(s) \, ds$'dir. $\delta^{1/3}$ ile bölündükten sonra $\delta \to 0$ için $0$'a yakınsar. Ama sağ tarafın $\delta^{1/3}$'e oranı $\psi(0) \int \kappa(u^3) \, du \ne 0$'a yakınsar.
:::

::: solution exr:hos-ball
@thm:hos-lattice teoreminin ispatını izleriz. $\mathbb{R}^3$'te @thm:gauss-general ve @thm:hos-surface-decay, $|\hat\chi_1(\xi)| \le C |\xi|^{-1} |\xi|^{-1}$ verir. $|\hat\rho(\xi)| \le C (1 + |\xi|)^{-2}$ eşitsizliğini kullanırız. Demek ki
$$ \big| N_\delta(r) - \tfrac{4\pi}{3} r^3 \big| \le C r^3 \sum_{k \ne 0} (r|k|)^{-2} (1 + \delta|k|)^{-2} . $$
$2^j \le |k| < 2^{j+1}$ olan en çok $C 8^j$ nokta vardır. Bunların katkısı hem en çok $C r 2^j$ hem de en çok $C r 2^{-j} \delta^{-2}$'dir. $j$ üzerinden toplam en çok $C r \delta^{-1}$'dir. @eq:hos-sandwich ile hata en çok $C (R^2 \delta + R \delta^{-1})$'dir ve $\delta = R^{-1/2}$, $O(R^{3/2})$ verir.
:::

::: solution exr:hos-schrodinger
$\bar u(x, -t)$ fonksiyonu denklemi $\bar f$ için çözer, dolayısıyla $t \ge 0$ olsun. $\chi \in C_c^\infty(\mathbb{R}^n)$, $|\xi| \le 1$ için $1$ ve $|\xi| \ge 2$ için $0$ olsun. $\hat u(\xi, t) = e^{-4\pi^2 it|\xi|^2} \hat f(\xi)$ olduğundan $u(\cdot, t) = K_t * f$'dir; burada
$$ K_t(x) = \int e^{2\pi i x \cdot \xi - 4\pi^2 it|\xi|^2} \, \chi(\xi) \, d\xi = \int e^{i\lambda\varphi(\xi, v)} \, \chi(\xi) \, d\xi , \quad \lambda = 4\pi^2 t , \quad v = \frac{x}{2\pi t} , \quad \varphi(\xi, v) = v \cdot \xi - |\xi|^2 . $$
Bütün $x$'ler için $|K_t(x)| \le C (1 + t)^{-n/2}$ olduğunu göstermeliyiz. $t \le 1$ için $|K_t| \le \lVert \chi \rVert_1$ eşitsizliğini kullanırız. $t \ge 1$ olsun.

*Büyük $v$.* $|v| \ge 8$ ve $|\xi| \le 2$ için $|\nabla_\xi \varphi| = |v - 2\xi| \ge \frac{|v|}{2}$'dir. $\frac{\varphi}{|v|}$ fazının gradyanı en az $\frac12$'dir ve türevlerinin ortak sınırları vardır. Demek ki $\lambda |v| \ge \lambda$ parametresiyle @thm:hos-nonstationary bütün bu $v$'ler için $C_N \lambda^{-N}$ verir.

*Sınırlı $v$.* $|\xi| \le 2$ ve $|v| \le 8$ olan bütün $(\xi, v)$'lerin kümesi kompakttır. $v \ne 2\xi$ olan bir noktanın yakınında @thm:hos-nonstationary teoremini kullanırız. $v = 2\xi$ olan bir noktanın yakınında Hesse matrisi $-2$'dir ve @thm:hos-stationary-phase teoreminin 2. maddesi, bu noktaya yakın bütün $v$'ler için tek bir sabitle $C\lambda^{-n/2}$ verir. @thm:hos-surface-decay teoreminin ispatındaki iki sonlu örtü, $|v| \le 8$ için tek bir sabit verir.
:::

::: solution exr:hos-spherical-needed
$|x| \ge 2$ olsun. Merkezi $x$ ve yarıçapı $|x|$ olan küre $0$'dan geçer. Birim yuvarın içindeki parçasının alanı en az $c > 0$'dır. Demek ki $M_S f(x) \ge c |x|^{1-n}$'dir. $(n - 1)p = n$ olduğundan $|x|^{-(n-1)p} = |x|^{-n}$'nin $|x| \ge 2$ üzerindeki integrali sonsuzdur.

Zayıf bir sınır da yanlıştır. @ex:hos-spherical örneğinin $f$ fonksiyonu $p = \frac{n}{n-1}$ için $L^p$'dedir ve her yerde $M_S f = \infty$'dur. Demek ki her $\alpha$ için $|\{M_S f > \alpha\}| = \infty$'dur.
:::

::: solution exr:hos-huxley
$k$ üzerinden toplamda, @thm:hos-lattice teoreminin ispatının göz ardı ettiği, terimlerin birbirini götürmesini kullanırız. @eq:hos-sphere için olduğu gibi, @thm:hos-stationary-phase, bir $c$ sayısıyla $\hat\chi_1(\xi) = |\xi|^{-3/2} \operatorname{Re}(c \, e^{2\pi i|\xi|}) + O(|\xi|^{-5/2})$ verir. Hata teriminin $N_\delta(r)$'ye katkısı en çok $C r^{-1/2} \sum |k|^{-5/2}$'dir ve bu sınırlıdır. Demek ki $M \le m < 2M$ ve $|t| \le m$ olan $k = (t, m)$'ler üzerinden $e^{2\pi i r|k|}$'nin toplamları için bir sınıra ihtiyacımız vardır. Öteki parçalar simetriden çıkar.

*Kaynak göstererek aldığımız.* $g$, uzunluğu $L \ge 1$ olan bir aralıkta $\Lambda \le |g^{(5)}| \le h\Lambda$ olan gerçek bir fonksiyon olsun. O zaman $|\sum_t e^{2\pi i g(t)}| \le C (h^{1/8} \Lambda^{1/30} L + \Lambda^{-1/30} L^{7/8})$'dir. Bu, van der Corput'un toplamlar için yönteminin beş türevli biçimidir [@titchmarsh1986, Teorem 5.13].

*Tek bir kabuk.* $g(t) = r \sqrt{t^2 + m^2}$ olsun. Beşinci türevi, $q(s) = 15 s (3 - 4s^2) (1 + s^2)^{-9/2}$ ile $r m^{-4} q(\frac tm)$'dir. $|q(\frac tm)| \le R^{-\varepsilon}$ olan $t$'leri dışarıda bırakırız. Bunlar her $m$ için en çok $C(M R^{-\varepsilon} + 1)$ tanedir. Ötekiler için $\Lambda = c R^{1-\varepsilon} M^{-4}$ ve $h = CR^\varepsilon$ alırız. $R^{1/3 - \varepsilon} \le M \le R^{1/3 + \varepsilon}$ ise ve $\varepsilon$ küçükse $\Lambda$, $R^{-1/3}$'e yakındır. Birinci terimin $M$'ye göre kazancı neredeyse $R^{-1/90}$, ikincisininki neredeyse $R^{-1/24 + 1/90}$'dır. Demek ki öyle bir $\tau > 0$ vardır ki bütün bu $M$'ler için kabuk üzerindeki toplam en çok $C M^2 R^{-\tau}$'dur. $t$'ye göre kısmi toplama, pürüzsüz $|k|^{-3/2} \hat\rho(\delta k)$ çarpanlı toplamlar için bu sınırı korur; o zaman toplam en çok $C M^{1/2} R^{-\tau} (1 + \delta M)^{-2}$'dir.

*Kabuklar üzerinden toplam.* $0 < \nu < \min(\varepsilon, \tau)$ ile $\delta = R^{-1/3 - \nu}$ ve $r = R \pm \delta$ olsun. $M \le R^{1/3 - \varepsilon}$ olan kabuklar en çok $C R^{1/2} R^{1/6 - \varepsilon/2}$ verir. $M$'si $R^{1/3 + \varepsilon}$'a kadar olanlar en çok $C R^{1/2 - \tau} \delta^{-1/2} = C R^{2/3 + \nu/2 - \tau}$ verir. Daha büyük $M$ için, büyük bir $N$ ile $(1 + \delta M)^{-N}$ çarpanı geri kalanı her kuvvetten küçük yapar. $R\delta$ hatası $R^{2/3 - \nu}$'dür. Bütün üsler $\frac23$'ten küçüktür. Huxley'nin üssü çok daha fazlasını gerektirir.
:::

::: solution exr:hos-stein-wainger
*Madde 1.* Sanal kısım $\frac{\sin P(x)}{x}$'in integralini verir. $d$ üzerinde tümevarım yaparız. $d = 0$ için integral $0$'dır, çünkü $\frac1x$ tek fonksiyondur. $d \ge 1$ olsun ve $P$'nin $x^d$'deki başkatsayısı $\gamma \ne 0$ olsun. $x = |\gamma|^{-1/d} y$ değişken değiştirmesi $\frac{dx}{x}$'i değiştirmez, dolayısıyla $|\gamma| = 1$ olduğunu varsayabiliriz. $u \ge 1$ olan bir $[u, v]$ aralığında $|P^{(d)}| = d! \ge 1$'dir ve $d = 1$ için $P'$ türevi sabittir. $\frac1x$ genliği için $\frac1v + V(\frac1x) = \frac1u \le 1$'dir. Demek ki $\lambda = 1$ ile @prop:hos-amplitude, $[u, v]$ üzerindeki integrali $c_d$ ile sınırlar ve aynısı $[-v, -u]$ üzerinde de geçerlidir. $|x| \le 1$ için $P$'yi $P_1 = P - \gamma x^d$ ile karşılaştırırız. $|e^{iP} - e^{iP_1}| \le |x|^d$ olduğundan bu değişiklik en çok $2 \int_0^1 x^{d-1} \, dx = \frac2d$'ye mal olur. $P_1$ ile olan integral en çok $C_{d-1}$'dir. Demek ki $C_d \le 2c_d + \frac2d + C_{d-1}$'dir.

*Madde 2.* Fubini teoremi gereğince $\widehat{H_{a,b} f}(\xi) = m(\xi) \hat f(\xi)$'dir; burada
$$ m(\xi) = \int_{a < |t| < b} e^{-2\pi i(\xi_1 t + \xi_2 t^2)} \, \frac{dt}{t} . $$
Derecesi en çok $2$ olan polinomlar için 1. madde, bütün $\xi$, $a$ ve $b$ için $|m(\xi)| \le C_2$ verir. Plancherel teoremi sınırı verir. Kaynak bütün $1 < p < \infty$'u ele alır.
:::

::: solution exr:hos-best-constant
$\gamma \ge \frac12$ ile $\varphi'' = \pm 2\gamma$ olsun. Kareye tamamlarız ve $t = \sqrt{\lambda\gamma} \, (x - x_0)$ koyarız. Modülü $1$ olan bir çarpan ve bir karmaşık eşlenik alma farkıyla integral $(\lambda\gamma)^{-1/2} (F(v) - F(u))$'dur; burada $u < v$ keyfîdir. En kötü durum $\gamma = \frac12$'dir ve $C = \sqrt2 \sup |F(v) - F(u)|$'dur.

Buradaki supremum, @fig:hos-opening içindeki spiralin iki noktası arasındaki en büyük uzaklıktır. $F$'yi bir ızgara üzerinde, kuvvet serisinden ve büyük $u$ için sonsuzdaki açılımından hesaplarız. Bu arama bir ispat değildir. Izgara üzerindeki en büyük uzaklık $2.379$'dur ve $v = -u = 1.516$ içindir. Bu, $c_2 = 8$'in yarısından küçük olan $C = 3.364$'ü verir. `examples/N13/oscillatory` paketinin testi bu aramayı içerir.
:::

::: solution exr:hos-lean
Diskin bütün noktaları $|x|, |y| \le 10$ karesindedir. Demek ki küme, Lean'in sayabileceği sonlu bir kümedir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Data.Set.Card
import Mathlib.Data.Int.Interval
import Mathlib.Tactic.Linarith

/-- The number of integer points in the closed disc of radius 10 is 317. -/
theorem disc_ten : {p : ℤ × ℤ | p.1 ^ 2 + p.2 ^ 2 ≤ 100}.ncard = 317 := by
  have h : {p : ℤ × ℤ | p.1 ^ 2 + p.2 ^ 2 ≤ 100} =
      ↑((Finset.Icc (-10 : ℤ) 10 ×ˢ Finset.Icc (-10 : ℤ) 10).filter
        (fun p => p.1 ^ 2 + p.2 ^ 2 ≤ 100)) := by
    ext ⟨x, y⟩
    simp only [Set.mem_ofPred_eq, Finset.coe_filter, Finset.mem_product, Finset.mem_Icc]
    constructor
    · intro hxy
      refine ⟨⟨⟨?_, ?_⟩, ?_, ?_⟩, hxy⟩ <;> nlinarith [sq_nonneg x, sq_nonneg y]
    · exact fun hxy => hxy.2
  rw [h, Set.ncard_coe_finset]
  decide +kernel
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
