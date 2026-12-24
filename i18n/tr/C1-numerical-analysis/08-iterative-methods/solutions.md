---
title: Çözümler
source: content/C1-numerical-analysis/08-iterative-methods/solutions.md
source_hash: "f1219e10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:itm-model
1. $n = 100^{2} = 10^{4}$ bilinmeyen vardır. Komşu noktaların $2 \cdot 100 \cdot 99 = 19\,800$ çiftinin her biri iki tane $-1/h^{2}$ elemanı verir, bu yüzden $10^{4} + 39\,600 = 49\,600$ sıfırdan farklı eleman vardır. Bu sayı $5n$'nin biraz altındadır.
2. $h = \frac{1}{2}$ için $A_1 = (8)$ ve $A_2 = (16)$ olur, yani mertebesi 1 olan matrislerdir. Özdeğerleri 8 ve 16'dır. Bunlar $\frac{4}{h^{2}} \sin^{2} \frac{\pi}{4} = 8$ ve bunun iki katıyla uyuşur.
3. Yaklaşık $10^{2} = 100$ kat, çünkü $\kappa_2 \approx 4/(\pi^{2} h^{2})$.
:::

::: answer chk:itm-splitting
1. $M = \tau^{-1} I$, $N = \tau^{-1} I - A$ ve $G = I - \tau A$.
2. Yaklaşık $6 \ln 10 / (-\ln 0.9) \approx 13.8 / 0.105 \approx 131$ adım.
3. $G = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ için $\rho(G) = 0$ ve $G^{2} = 0$ olur. Dolayısıyla $e_2 = G^{2} e_0 = 0$: yineleme her başlangıç için iki adımda biter.
:::

::: answer chk:itm-jacobi-gs
1. Jacobi: $x_1 = (\frac{3}{2}, \frac{3}{2})$. Gauss-Seidel: $(x_1)_1 = \frac{3}{2}$ ve sonra $(x_1)_2 = (3 - \frac{3}{2})/2 = \frac{3}{4}$. Çözüm $(1, 1)$'dir.
2. Her Jacobi güncellemesi yalnızca eski vektörü okur, bu yüzden bütün güncellemeler birbirinden bağımsızdır. Gauss-Seidel'de bir noktanın güncellemesi sol komşusunun yeni değerini ister, o da kendi sol komşusunun yeni değerini ister ve böyle sürer: güncellemeler bir zincir oluşturur.
3. $1 - \cos^{2} \pi h \approx \pi^{2} h^{2}$ olduğundan sekiz basamak için yaklaşık $18.4 / (\pi^{2} h^{2}) = 18.4 \cdot 101^{2} / \pi^{2} \approx 19\,000$ adım gerekir.
:::

::: answer chk:itm-sor
1. $\det G_\omega = (1 - 1.5)^{4} = 0.0625$. Dört özdeğerin çarpımının büyüklüğü $0.5^{4}$'tür, bu yüzden en az birinin büyüklüğü en az $0.5$'tir ve $\rho(G_\omega) \ge 0.5$ olur.
2. $\sin(\pi/100) \approx 0.0314$, bu yüzden $\omega_{\mathrm{opt}} \approx 1.939$ ve $\rho \approx 0.939$. Sekiz basamak yaklaşık $18.4 / 0.063 \approx 293$ adım sürer.
3. O zaman $h \approx 10^{-4}$ ve $n = 10^{8}$ olur. SOR, her biri $8n$ flop olan yaklaşık $18.4 / (2\pi \cdot 10^{-4}) \approx 29\,000$ adım ister, yani yaklaşık $2 \cdot 10^{13}$ flop. Bu, adımları $m$ ile büyümeyen çok ızgaralı gibi bir yöntemden çok daha fazladır.
:::

::: answer chk:itm-descent
1. $f(x) = x_1^{2} + 2 x_2^{2} - 2 x_1 - 4 x_2$, $x^{*} = (1, 1)$ ve $f(x^{*}) = -3$.
2. $\alpha_k$ seçiminden dolayı $r_{k + 1}^{\mathsf T} r_k = r_k^{\mathsf T} r_k - \alpha_k r_k^{\mathsf T} A r_k = 0$.
3. Adım başına çarpan yaklaşık $1 - 2/\kappa = 1 - 2 \cdot 10^{-4}$'tür, bu yüzden yaklaşık $6 \ln 10 / (2 \cdot 10^{-4}) \approx 69\,000$ adım gerekir.
:::

::: answer chk:itm-cg
1. 1, 2 ve 5 olmak üzere üç farklı özdeğer vardır, bu yüzden en çok üç adım gerekir.
2. $\frac{10}{2} \ln(2 \cdot 10^{6}) \approx 5 \cdot 14.5 \approx 73$ adım.
3. Sınır yaklaşık $\frac{1}{2} 10^{6} \ln(2/\varepsilon)$ adım ister, oysa @cor:itm-cg-distinct cevabı üç adımda verir. Sınır spektrumun yalnızca uçlarını görür.
:::

::: answer chk:itm-preconditioning
1. O zaman $M^{-1} A = I$ tek bir özdeğere sahiptir, bu yüzden tek bir adım yeter. Ama bu adım $z_0 = A^{-1} b$ hesaplar, yani asıl problemin kendisidir.
2. $D^{-1} A = I$, bu yüzden $\hat{\kappa} = 1$ ve tek bir adım yeter.
3. Uzunluğu $10^{6}$ olan yaklaşık 51 vektör, yani $51 \cdot 8 \cdot 10^{6}$ bayt, yaklaşık 400 megabayt. Tek bir vektör için bu 8 megabayttır.
:::

## Alıştırmalar

::: solution exr:itm-jacobi-gs-steps
1. $4 - 2 = 2$, $-1 + 8 - 3 = 4$ ve $-2 + 12 = 10$.
2. Jacobi: $x_1 = (0.5, 1, 2.5)$ ve $x_2 = (0.75, 1.75, 2.75)$, hata $0.25$. Gauss-Seidel: $x_1 = (0.5, 1.125, 2.78125)$ ve $x_2 = (0.78125, 1.890625, 2.97265625)$, ilk elemanda hata $0.21875$.
3. $G_J = \frac{1}{4} \operatorname{tridiag}(1, 0, 1)$ matrisinin özdeğerleri $\frac{1}{2} \cos \frac{k\pi}{4}$'tür, bu yüzden $\rho(G_J) = \sqrt{2}/4 \approx 0.354$. Matris üç köşegenlidir, dolayısıyla tutarlı sıralıdır ve $\rho(G_{GS}) = \rho(G_J)^{2} = \frac{1}{8}$.
:::

::: solution exr:itm-laplacian-n3
1. $A_1 = 16 \operatorname{tridiag}(-1, 2, -1)$. Özdeğerleri $64 \sin^{2}(\pi/8) \approx 9.37$, $64 \sin^{2}(\pi/4) = 32$ ve $64 \sin^{2}(3\pi/8) \approx 54.6$'dır.
2. $v = (\frac{\sqrt{2}}{2}, 1, \frac{\sqrt{2}}{2})$ ile: birinci satır $32 \cdot \frac{\sqrt{2}}{2} - 16 = 16\sqrt{2} - 16 \approx 6.63$ verir, ikinci satır $-16\sqrt{2} + 32 \approx 9.37$ verir. İkisi de $v$'nin elemanının $9.37$ katıdır ve üçüncü satır yine birinci satırdır.
3. $\kappa_2 = 54.6 / 9.37 \approx 5.83$, bu da $\cot^{2}(\pi/8) = (1 + \sqrt{2})^{2} \approx 5.828$'dir. $4/(\pi^{2} h^{2}) = 64/\pi^{2} \approx 6.5$ kestirimi bu kaba $h$ için $\%11$ büyüktür.
:::

::: solution exr:itm-cg-step
1. $r_0 = p_0 = (1, 1)$ ve $\alpha_0 = 2/7$, bu yüzden $x_1 = (\frac{2}{7}, \frac{2}{7})$ ve $r_1 = (1, 1) - \frac{2}{7}(4, 3) = (-\frac{1}{7}, \frac{1}{7})$. Sonra $\beta_0 = \frac{2/49}{2} = \frac{1}{49}$ ve $p_1 = (-\frac{6}{49}, \frac{8}{49})$. Şimdi $A p_1 = (-\frac{10}{49}, \frac{10}{49})$, $p_1^{\mathsf T} A p_1 = \frac{140}{2401}$ ve $\alpha_1 = \frac{2/49}{140/2401} = \frac{7}{10}$. Böylece $x_2 = (\frac{2}{7} - \frac{6}{70}, \frac{2}{7} + \frac{8}{70}) = (\frac{1}{5}, \frac{2}{5})$.
2. $3 \cdot \frac{1}{5} + \frac{2}{5} = 1$ ve $\frac{1}{5} + 2 \cdot \frac{2}{5} = 1$. Matrisin iki farklı özdeğeri vardır, bu yüzden iki adım yeter.
3. $r_1^{\mathsf T} r_0 = -\frac{1}{7} + \frac{1}{7} = 0$ ve $p_1^{\mathsf T} A p_0 = -\frac{24}{49} + \frac{24}{49} = 0$.
:::

::: hint exr:itm-jacobi-spd-diverges
$A = (1 - a) I + a J$, burada $J$ birlerden oluşan matristir ve özdeğerleri 3, 0 ve 0'dır.
:::

::: solution exr:itm-jacobi-spd-diverges
1. Özdeğerler, özvektörü $(1, 1, 1)$ olan $1 + 2a$ ve iki kez $1 - a$'dır. Hepsi ancak ve ancak $-\frac{1}{2} < a < 1$ ise pozitiftir.
2. $G_J = I - A$ matrisinin özdeğerleri $-2a$, $a$ ve $a$'dır, bu yüzden $\rho(G_J) = 2\lvert a \rvert$. $\frac{1}{2} \le a < 1$ için $\rho(G_J) \ge 1$ olur ve @thm:itm-splitting-converges gereğince bazı başlangıçlarda hata 0'a gitmez. $e_0 = (1, 1, 1)$ için hata $(-2a)^{k} e_0$'dır.
3. Gauss-Seidel, $(-\frac{1}{2}, 1)$ aralığındaki her $a$ için yakınsar.
:::

::: solution exr:itm-gs-1d
1. $(D - L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 & 0 \\ \frac{1}{4} & \frac{1}{2} & 0 \\ \frac{1}{8} & \frac{1}{4} & \frac{1}{2} \end{pmatrix}$ ve $G_{GS} = \begin{pmatrix} 0 & \frac{1}{2} & 0 \\ 0 & \frac{1}{4} & \frac{1}{2} \\ 0 & \frac{1}{8} & \frac{1}{4} \end{pmatrix}$.
2. İlk sütun boyunca açarsak özdeğerler 0 ve $\begin{pmatrix} \frac{1}{4} & \frac{1}{2} \\ \frac{1}{8} & \frac{1}{4} \end{pmatrix}$ matrisinin özdeğerleridir. Bu matrisin izi $\frac{1}{2}$, determinantı 0'dır. Yani özdeğerler 0, 0 ve $\frac{1}{2}$'dir. $G_J$'nin özdeğerleri $\frac{\sqrt{2}}{2}$, 0 ve $-\frac{\sqrt{2}}{2}$'dir ve $(\pm\frac{\sqrt{2}}{2})^{2} = \frac{1}{2}$.
3. Bağıntı yalnızca sıfırdan farklı $\lambda$ için geçerlidir ve $\mu = 0$ olsaydı $\lambda = 0$ çıkardı. $G_{GS}$'nin 0 özdeğerinin cebirsel katlılığı, 2. madde gereğince 2'dir. Sıfırlardan biri, $x_1$'in eski değeri hiç kullanılmadığı için sıfır olan ilk sütundan, öbürü ise determinantı 0 olan $2 \times 2$ bloktan gelir. $G_{GS}$'nin rankı 2'dir, bu yüzden 0'ın özuzayının boyutu yalnızca 1'dir.
:::

::: solution exr:itm-sor-two
1. $(D - 2L)^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ \frac{1}{2} & \frac{1}{2} \end{pmatrix}$ ve bunun $\begin{pmatrix} -2 & 2 \\ 0 & -2 \end{pmatrix}$ ile çarpımı $\begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$ olur.
2. Karakteristik polinom $\lambda^{2} + \lambda + 1$'dir ve kökleri $e^{\pm 2\pi\mathrm{i}/3}$'tür. Kökler farklıdır ve $\lambda^{3} = 1$ sağlar, bu yüzden $G_2$ köşegenleştirilebilirdir ve $G_2^{3} = I$.
3. Hata 3 periyotla tekrar eder: $e_3 = e_0$. SOR ne yakınsar ne ıraksar. Burada $\rho(G_2) = 1 = \lvert \omega - 1 \rvert$, bu yüzden Kahan sınırı eşitlikle sağlanır.
:::

::: solution exr:itm-descent-identity
1. $e_1 = e_0 - \alpha_0 A e_0 = 0$ ise $A e_0 = \alpha_0^{-1} e_0$ olur. Tersine, $A e_0 = \lambda e_0$ ise $r_0 = \lambda e_0$ ve $\alpha_0 = \frac{\lambda^{2} e_0^{\mathsf T} e_0}{\lambda^{3} e_0^{\mathsf T} e_0} = \frac{1}{\lambda}$, dolayısıyla $e_1 = e_0 - e_0 = 0$.
2. $A = cI$ için her vektör bir özvektördür. $A$, $I$'nın katı değilse farklı özdeğerlere ait $q_1, q_2$ özvektörleri vardır ve $e_0 = q_1 + q_2$ bir özvektör değildir.
3. $x_0 = (1, 1)$ alın. $e_k = (u, v)$ ve $u, v \ne 0$ ise $\alpha_k = \frac{u^{2} + 16 v^{2}}{u^{2} + 64 v^{2}}$ kesinlikle $\frac{1}{4}$ ile 1 arasındadır, bu yüzden $e_{k + 1} = ((1 - \alpha_k) u, (1 - 4\alpha_k) v)$ yine sıfırdan farklı iki elemana sahiptir. Tümevarımla her $k$ için $e_k \ne 0$.
:::

::: solution exr:itm-jacobi-digits
1. Jacobi: $13.8 / (1 - \cos(\pi/100)) \approx 28\,000$ adım. Gauss-Seidel: yaklaşık $14\,000$. En iyi SOR: yaklaşık $220$.
2. $\kappa \approx 4052$, bu yüzden $\frac{1}{2} \sqrt{4052} \ln(2 \cdot 10^{6}) \approx 462$ adım. Gözlenen sayı bunun yaklaşık üçte biridir.
3. $n = 9801$ için: Jacobi yaklaşık $1.6 \cdot 10^{9}$ flop, Gauss-Seidel $8 \cdot 10^{8}$, SOR $1.7 \cdot 10^{7}$, eşlenik gradyan yöntemi sınıra göre $7 \cdot 10^{7}$, gözlenen sayıyla yaklaşık $2.5 \cdot 10^{7}$. SOR'un maliyeti Gauss-Seidel'inkinin yaklaşık ellide biridir, eşlenik gradyan yöntemininki ise gözlenen sayıyla yaklaşık otuzda biridir.
:::

::: solution exr:itm-cg-monotone
1. $x_{k + 1}$, $x_k$'yı içeren $\mathcal{K}_{k + 1}$ üzerinde A-normundaki hatayı en küçük yapar. Bu yüzden $\lVert e_{k + 1} \rVert_A \le \lVert e_k \rVert_A$.
2. $r_0 = p_0 = (1, 0.1)$, $r_0^{\mathsf T} r_0 = 1.01$ ve $p_0^{\mathsf T} A p_0 = 2$, bu yüzden $\alpha_0 = 0.505$ ve $r_1 = (0.495, -4.95)$. Sonra $\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2 \approx 4.975 / 1.005 \approx 4.95$. $e_0 = x^{*} = (1, 0.001)$ ve $e_1 = (0.495, -0.0495)$ ile $\lVert e_0 \rVert_A^{2} = 1.0001$ ve $\lVert e_1 \rVert_A^{2} = 0.49$, yani A-normundaki hata $0.70$ çarpanıyla düşer.
3. Hata düşerken artığın normu büyüyebilir. Artık üzerindeki bir test, yöntemin gerekenden uzun çalışmasına yol açabilir ve birkaç adım boyunca yükselen bir artık başarısızlık işareti değildir.
:::

::: hint exr:itm-gs-dominant
$\ell_i = \sum_{j < i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$ ve $u_i = \sum_{j > i} \lvert a_{ij} \rvert / \lvert a_{ii} \rvert$ olsun. O zaman $\ell_i + u_i \le \gamma$.
:::

::: solution exr:itm-gs-dominant
1. $(D - L) y = U x$ eşitliğinden $y_i = -\frac{1}{a_{ii}} \bigl( \sum_{j < i} a_{ij} y_j + \sum_{j > i} a_{ij} x_j \bigr)$ bulunur.
2. $j < i$ için $\lvert y_j \rvert \le \gamma$ olduğunu varsayın. O zaman $\gamma < 1$ olduğundan $\lvert y_i \rvert \le \ell_i \gamma + u_i \le \ell_i + u_i \le \gamma$. $\ell_1 = 0$ olan $i = 1$ durumu da buna dahildir.
3. Böylece $\lVert x \rVert_\infty = 1$ olan her $x$ için $\lVert G_{GS} x \rVert_\infty \le \gamma$, yani $\lVert G_{GS} \rVert_\infty \le \gamma < 1$ olur ve Gauss-Seidel, @thm:itm-jacobi-dominant içindeki gerekçeyle yakınsar.
:::

::: hint exr:itm-sor-2x2
$L = \begin{pmatrix} 0 & 0 \\ a & 0 \end{pmatrix}$ ve $U = \begin{pmatrix} 0 & a \\ 0 & 0 \end{pmatrix}$ ile $\det\bigl( \lambda (I - \omega L) - (1 - \omega) I - \omega U \bigr) = 0$.
:::

::: solution exr:itm-sor-2x2
1. Determinant $\det \begin{pmatrix} \lambda + \omega - 1 & -\omega a \\ -\lambda\omega a & \lambda + \omega - 1 \end{pmatrix} = (\lambda + \omega - 1)^{2} - \lambda\omega^{2} a^{2}$ olur.
2. Bu, $G_J$'nin tek negatif olmayan özdeğeri olan $\mu = a$ ile Young bağıntısıdır. @prop:itm-optimal-omega içindeki gibi $\omega_{\mathrm{opt}} = 2/(1 + \sqrt{1 - a^{2}})$ ve $\rho = \omega_{\mathrm{opt}} - 1 = (1 - \sqrt{1 - a^{2}})/(1 + \sqrt{1 - a^{2}})$.
3. $a = 0.99$ için: $\rho(G_J) = 0.99$, $\rho(G_{GS}) = 0.9801$, $\omega_{\mathrm{opt}} \approx 1.753$ ve $\rho \approx 0.753$. Sekiz basamak yaklaşık 1833, 916 ve 65 adım sürer.
:::

::: hint exr:itm-cg-cluster
Metindeki polinomu kullanın ve iki çarpanının her birini $[a, b]$ üzerinde ve aykırı değerlerde sınırlayın.
:::

::: solution exr:itm-cg-cluster
1. Metindeki $p$ polinomu $\mathcal{P}_k$ içindedir ve her $\mu_j$'de sıfır olur. $[a, b]$ üzerinde çarpımın büyüklüğü en çok 1'dir ve @thm:itm-cg-chebyshev ispatında $\kappa$ yerine $b/a$ alınırsa Chebyshev çarpanının büyüklüğü en çok $2 q^{k - r}$ olur, burada $q = (\sqrt{b/a} - 1)/(\sqrt{b/a} + 1)$. Sonra @eq:itm-cg-minmax kullanılır.
2. $b/a = 1.2$ ve $r = 10$ için $q \approx 0.0455$. Sınır, $k - 10 \ge \ln(2 \cdot 10^{8}) / \ln(1/q) \approx 6.2$ olduğunda, yani $k = 17$'de $10^{-8}$'e ulaşır. @fig:itm-clusters içindeki hesaplanmış hata $10^{-8}$'e yaklaşık aynı adımda ulaşır.
3. $\mu < a$ için $\lvert 1 - t/\mu \rvert$ çarpanı $[a, b]$ üzerinde $b/\mu - 1$ kadar büyür ve bu, 0'a yakın $\mu$ için çok büyüktür. Küçük aykırı değerler büyük olanlardan çok daha pahalıya mal olur.
:::

::: hint exr:itm-laplacian-kronecker
Satır satır sıralamada $I \otimes A_1$ her ızgara satırının içinde etki eder, $A_1 \otimes I$ ise komşu satırlardaki aynı konumları bağlar.
:::

::: solution exr:itm-laplacian-kronecker
1. $I \otimes A_1$, blokları $A_1$ olan blok köşegen bir matristir: her ızgara satırı boyunca farkları verir. $A_1 \otimes I$ matrisinin blokları $(A_1)_{ii'} I$'dır: $h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$ verir. Toplam @eq:itm-five-point olur.
2. $(B \otimes C)(v \otimes w)$ çarpımının $i$. bloğu $\sum_j b_{ij} C (v_j w) = (Bv)_i \, Cw$'dir. Böylece $A_2 (v_l \otimes v_k) = v_l \otimes \lambda_k v_k + \lambda_l v_l \otimes v_k = (\lambda_k + \lambda_l)(v_l \otimes v_k)$ ve $v_l \otimes v_k$, $(i, j)$ noktasında $\sin(il\pi h) \sin(jk\pi h)$ elemanına sahiptir.
3. $A_3 = I \otimes I \otimes A_1 + I \otimes A_1 \otimes I + A_1 \otimes I \otimes I$, mertebesi $m^{3}$. Özdeğerleri $\lambda_k + \lambda_l + \lambda_p$'dir ve $\kappa_2 = 3\lambda_m / 3\lambda_1 = \cot^{2}(\pi h/2)$, yani bir ve iki boyuttakiyle aynıdır.
:::

::: solution exr:itm-counts
1. Bir çalıştırmada $m = 16, 32, 64$ için adım sayıları şöyle çıktı, parantez içinde tahminle. Jacobi: 1064, 4020 ve 15 599 (1073, 4059 ve 15 765). Gauss-Seidel: 533, 2011 ve 7801 (536, 2029 ve 7882). SOR: 64, 124 ve 248 (50, 97 ve 190). Eşlenik gradyan: 28, 59 ve 119 (sınır 103, 200 ve 395). SOR, Jordan bloğu yüzünden tahminden yavaştır (@pit:itm-sor-count) ve eşlenik gradyan yöntemi sınırın verdiği adım sayısının yalnızca üçte biri ile dörtte biri arasında adım ister.
2. $m = 32$ için: $\omega_{\mathrm{opt}} - 0.05$ ile 219 adım, $\omega_{\mathrm{opt}} + 0.05$ ile 160 adım; $\omega_{\mathrm{opt}}$ ile 124 adım. $m = 64$ için: 545 ve 500 adım; $\omega_{\mathrm{opt}}$ ile 248 adım. Çok küçük bir değer daha pahalıdır, çünkü @fig:itm-sor-omega içindeki eğri solda daha diktir.
3. $m = 32$ ile $m = 64$ arasında: Jacobi ve Gauss-Seidel için $\alpha \approx 1.96$, SOR için $\alpha \approx 1.0$, eşlenik gradyan yöntemi için $\alpha \approx 1.01$.
:::
