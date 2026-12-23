---
title: "Çözümler"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/solutions.md
source_hash: "d8083a7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:edg-opening
1. $\alpha = \sqrt{a_1 / a_0} \ge 1$. Bu bir çelişki değildir. Son cümle, büyük değeri ışınların yönünde olan, ispattaki matris üzerinedir. Sorudaki matris başka bir matristir ve çözümü daha pürüzsüzdür.
2. Meyers teoremi bir $p > 2$ verir ve bu $p$, $a_0$ ve $a_1$'e bağlıdır. Burada $|\nabla u|$, $r^{\alpha - 1}$'in bir katı ile bir başka katı arasındadır, dolayısıyla $\nabla u \in L^p(B_1)$ ancak ve ancak $(1 - \alpha) p < 2$ ise geçerlidir. $\frac{2}{1 - \alpha}$ sınırı $2$'den büyüktür. $a_1 = 4a_0$ için $4$'tür.
3. $G''(p) = (1 + p^2)^{-3/2}$. Sağdaki eşitsizlik $a_1 = 1$ ile geçerlidir. Soldaki her $a_0 > 0$ için bozulur, çünkü $|p| \to \infty$ için $G''(p) \to 0$'dır.
:::

::: answer chk:edg-bounded
1. İki taraf da $3$ ile çarpılır. $u(2x)$ için iki taraf da aynı kalır: yuvarlar da ölçeklenirse supremumlar ve ortalamalar değişmez.
2. Tek bir adım $L^2$'den $\frac{2n}{n - 2}$ kuvvetine, $n = 2$ için herhangi bir sonlu kuvvete gider. Supremuma ulaşmaz. Onu yinelemeliyiz ve bunun için yeni fonksiyonlar için Caccioppoli eşitsizliğine ihtiyacımız vardır: burada $(u - k_j)_+$ ya da @sec:edg-harnack kısmında $u$'nun kuvvetleri.
3. $m_2(u_+, B_R) \le \sqrt\varepsilon$'dur, dolayısıyla $B_{R/2}$'de $u \le C \sqrt\varepsilon$'dur. Büyük değerlerin küçük bir kümesi daha küçük yuvarda hayatta kalmaz. @lem:edg-oscillation bunu kullanır.
4. Bir $q > 3$ için $f \in L^{q/2}$ gerekir. Bu, bir $q > 3$ için $\frac{sq}{2} < 3$, dolayısıyla $s < 2$ demektir.
:::

::: answer chk:edg-oscillation
1. $|P| = |Q| = 1 - \frac\varepsilon2$'dir, dolayısıyla sol taraf $(l - k)(1 - \frac\varepsilon2)^2$'dir. $|u'|$'nün $M$ üzerindeki integrali $l - k$'dir. İki taraf $\varepsilon \to 0$ limitinde uyuşur.
2. $W^{1,2}(B_R)$'de değildir, dolayısıyla düzey eşitsizliklerini sağlamaz. Bir sıçramanın enerjisi sonsuzdur.
3. $\omega(4^{-j}) \le 2^{-j} \omega(1)$ ve $2^{-j} = (4^{-j})^{1/2}$'dir. Üs $\frac12$'dir.
4. İşaretin seçiminde. $\{ w \le 0 \}$ küçükse $-w$'yi kullanırız; onun da bir alt çözüm olması gerekir. Başlangıçtaki $|u - m|$ sınırı da iki işareti kullanır. Bir alt çözüm sürekli olmayabilir.
:::

::: answer chk:edg-harnack
1. 2\. ve 3. madde. 1. maddede $s = p = 1$ için $s - 1$ çarpanı $0$'dır. $p = 1$ için olan kestirim doğrudur, ama bir adım daha gerektirir.
2. $u$'nun $B_{R/2}$ üzerindeki ortalaması en az $\frac12$'dir. $p = 1$ ile @eq:edg-weak-harnack, $\inf_{B_{R/2}} u \ge \frac{1}{2C}$ verir.
3. $B_R$'de $u = 0$. Her $r < R$ için $K = \bar B_r$ ile @eq:edg-harnack eşitsizliğini kullanın.
4. $u$ doğrusaldır. Oran $u = 1 + x$ ve $u = 1 - x$ için en büyüktür ve orada $\frac{3/2}{1/2} = 3$'tür.
:::

::: answer chk:edg-boundary
1. İkisi de dışbükeydir. Teğet doğrunun ötesinde ya da kenarın doğrusunun ötesinde her $B_r(x)$ diskinin yarısı vardır. Demek ki $\theta = \frac\pi2$ ikisi için ve bütün $r$ için işe yarar.
2. Merkezde; orada $B_r(0) \setminus U$ tek bir noktadır. @exr:esb-point-capacity gereğince $H_0^1(U)$'daki fonksiyonlar bu noktayı hissetmez. $g(0) = 1$ ve küre üzerinde $g = 0$ ise çözüm $u = 0$'dır ve $0$'da $1$ değerini almaz.
3. $\eta w_j$'nin $U$'nun kompakt bir alt kümesinin dışında sıfır olduğu iddiasında. O olmadan $w$, $\partial U$'da sıçrayabilirdi ve o zaman $H^1(B_r)$'de olmazdı.
4. Sol taraf aynı kalır. $u(2x)$ fonksiyonu $4 V(2x)$ ile bir denklemi çözer, dolayısıyla $\Lambda^{n/4}$, $4^{n/4} = 2^{n/2}$ ile çarpılır. Norm $2^{-n/2}$ ile çarpılır. Sağ taraf da aynı kalır.
:::

::: answer chk:edg-hilbert
1. Baştan yalnızca $\nabla u \in L^2$ olduğunu biliyoruz. $\partial_k u$ fonksiyonunun türevleri olmayabilir ve o zaman @eq:edg-linearized denkleminin anlamı yoktur.
2. $v_h$'nin Hölder yarı normu için olan sınırda. $h$'ye göre düzgün olmazdı ve Arzelà ile Ascoli bir limit vermezdi.
3. Hayır. $H^1(B_1)$'dedir ve @thm:edg-smooth gereğince bütün çözümler pürüzsüzdür. Ama $|x|$, $0$'da türevlenebilir değildir.
4. $\nabla u$ Hölder süreklidir, her $V \Subset U$ için $u \in H^2(V)$'dir ve $\partial_k u$, sürekli bir matrisle @eq:edg-linearized denklemini çözer. $\partial_k u$ için $C^{1,\gamma}$'ya geçiş, $D^2 G$'nin Hölder sürekli olmasını gerektirir.
:::

::: answer chk:edg-green
1. $\sqrt{\det A} = 8$ ve $(A^{-1} x \cdot x)^{-1/2} = \frac{2}{|x|}$'dir. Demek ki $\Phi_A = \frac14 \Phi$'dir; bu, $-4 \Delta \Phi_A = -\Delta \Phi$'den doğrudan da görülür.
2. $x$ düzenli bir sınır noktasına giderse $G_A(x, y) \to 0$'dır ve $|x - y|^{2 - n}$, $0$'a gitmez. Koşul $x$'i sınırdan uzak tutar.
3. $(E^{-2/3})' = \frac23 c$'dir, dolayısıyla $E$, $t^{-3/2}$ gibi davranır.
4. Evet. @eq:edg-capacity gereğince, $\operatorname{cap}$ için olan Wiener serisi yakınsarsa $\operatorname{cap}_A$ için olan da yakınsar ve [@littman1963] gereğince Wiener ölçütü $A$ için geçerlidir.
:::

::: answer chk:edg-homogenization
1. $e = 1$ için $A(1 + \chi')$ bir $c$ sabitidir, dolayısıyla $\chi' = \frac cA - 1$'dir. $\chi'$'nün ortalaması $0$'dır, dolayısıyla $c = \big( \int_0^1 \frac{dy}{A} \big)^{-1}$ ve $\bar A = c$'dir.
2. $\sigma_\varepsilon$ akısı ve $\nabla w_\varepsilon$, ikinci denklemde $\tau_\varepsilon$ ve $\nabla u_\varepsilon$. İki çarpım aynı fonksiyondur ve denklemlerin farkı onu içermez.
3. $\bar A = 10 \, I$. Harmonik ortalama $\frac{200}{101} = 1.98$, aritmetik ortalama $50.5$'tir.
4. Genel olarak hayır. Geçerli olsaydı $A(\frac x\varepsilon) \nabla u_\varepsilon$, $A$'nın aritmetik ortalaması çarpı $\nabla u$'ya zayıf yakınsardı. Ama limit $\bar A \nabla u$'dur.
:::

::: answer chk:edg-computing
1. Küçük $s$ için $\arctan s \approx s$'dir, dolayısıyla $\alpha \approx \frac4\pi \sqrt{b/a}$'dır. Bu, $\sqrt{b/a}$'nın $1.27$ katıdır. İkisi de $0$'a gider.
2. Isı iki yarım hücreyi birbiri ardınca geçer ve @ex:ewk-wall harmonik ortalamayı verir. Tabakalar için bu kesindir. Aritmetik ortalama her ara yüzde fazla akı ve $h$ mertebesinde bir hata verir.
3. Bir yuvardaki hücrelerin merkezleri yuvarın kenarına ulaşmaz. Küçük bir yuvarda eksik parça orantılı olarak daha büyüktür. Bu yüzden ölçülen salınım fazla hızlı düşer.
4. $A = kI$ matrisi simetriktir, dolayısıyla $\bar A_{12} = \bar A_{21}$'dir. Bu, $e = e_1$ için ortalama düşey akıdır. $k_{ij} (\chi_j - \chi_i)$'yi bütün yatay yüzler üzerinden toplayın ve $h$ ile çarpın.
:::

## Alıştırmaların çözümleri

::: solution exr:edg-hundred
*Madde 1.* $\alpha = \sqrt{1/100} = 0.1$. $|u| \le r^{0.1} \le \frac12$ eşitsizliği $r \le 2^{-10} = 0.00098$ için geçerlidir. Demek ki bütün farkın yarısı, büyüklüğün binde biri olan bir disktedir.

*Madde 2.* $\frac4\pi \arctan \frac{1}{10} = 0.1269$.
:::

::: solution exr:edg-threshold
Burada $K = C$ ve $\beta = 1$'dir, dolayısıyla eşik $\frac{1}{Cb}$'dir. $y_k = \frac{1}{Cb} \, b^{-k} z_k$ koyun. O zaman $z_{k+1} = z_k^2$'dir. Eşikte $z_0 = 1$ ve $y_k = \frac{1}{Cb} \, b^{-k} \to 0$'dır. İki katı değer için $z_k = 2^{2^k}$ ve $y_k \to \infty$'dur.
:::

::: solution exr:edg-means
Tabakalara dik yönde harmonik ortalama $\frac{2}{1 + 1/9} = 1.8$, tabakalar boyunca aritmetik ortalama $5$'tir. @prop:edg-checkerboard gereğince dama tahtası için $\sqrt9 = 3$'tür. @eq:edg-means gereğince her desen için $1.8 \le \bar A e \cdot e \le 5$'tir ve tabakalar iki uca da ulaşır.
:::

::: solution exr:edg-liouville-bounded
*Madde 2.* 1. madde, $\beta = 0$ durumudur. $x$ ve $y$'yi sabit tutun ve büyük $R$ için $B_R(0)$'da $m = 0$ ile @eq:edg-holder kestirimini kullanın. Ortalama en çok $K (1 + R)^\beta$'dır, dolayısıyla $R \to \infty$ için $|u(x) - u(y)| \le C K |x - y|^\gamma R^{-\gamma} (1 + R)^\beta \to 0$'dır.

*Madde 3.* $\beta \in (0, 1)$ olsun. @prop:edg-sharp-exponent önermesinin $r^\beta \cos \theta$ fonksiyonu, $a_0 = \beta^2$ ve $a_1 = 1$ ile, $\mathbb{R}^n$ üzerinde bir çözümdür. Sabit değildir ve en çok $|x|^\beta$'dır.
:::

::: solution exr:edg-sequence-proof
Eşik $K y_0^\beta \le b^{-1/\beta}$ der. İddia $j = 0$ için geçerlidir. $j$ için geçerliyse
$$ y_{j+1} \le K b^j \, b^{-j(1 + \beta)/\beta} \, y_0^{1+\beta} = b^{-j/\beta} \, K y_0^\beta \, y_0 \le b^{-(j+1)/\beta} y_0 . $$
İndirgeme bağıntısı ve eşik $=$ ile geçerliyse iki eşitsizlik de eşitliktir.
:::

::: solution exr:edg-positive-subsolution
*Madde 1.* $\eta^2 u \ge 0$ fonksiyonu $H_0^1(B_R)$'dedir. $\int \eta^2 A \nabla u \cdot \nabla u \le -2 \int \eta u \, A \nabla u \cdot \nabla \eta$ verir. Demek ki $a_0 \int \eta^2 |\nabla u|^2 \le 2 a_1 \int \eta |\nabla u| \, u |\nabla \eta|$'dır ve Cauchy ve Schwarz eşitsizliği iddiayı verir.

*Madde 2.* $\rho^{2-n} = k$ olsun. $C_c^\infty(B_R)$'deki $\varphi \ge 0$ için $B_\rho$'nun dışında kısmi integrasyon $\int \nabla u_k \cdot \nabla \varphi = -(n - 2) \rho^{1-n} \int_{\partial B_\rho} \varphi \, dS \le 0$ verir. Demek ki $u_k$ bir alt çözümdür. $B_{R/2}$ üzerinde $\eta = 1$ olsun. Sağ taraf büyük $k$ için $k$'ye bağlı değildir. Sol taraf en az şudur:
$$ \int_{B_{R/2} \setminus B_\rho} |\nabla |x|^{2-n}|^2 \, dx = (n - 2) \, n \omega_n \big( k - (R/2)^{2-n} \big) \to \infty . $$
:::

::: solution exr:edg-positive-part
*Madde 1.* @lem:esb-truncation gereğince test fonksiyonu $H_0^1(U)$'dadır ve gradyanı $h_\varepsilon(u) \nabla \varphi + \frac{1}{\varepsilon} \varphi \, \mathbf{1}_{\{0 < u < \varepsilon\}} \nabla u$'dur. İkinci parça $\ge 0$ olan bir terim verir. Demek ki $\int h_\varepsilon(u) \, A \nabla u \cdot \nabla \varphi \, dx \le 0$'dır. $\varepsilon \to 0$ için $h_\varepsilon(u) \to \mathbf{1}_{\{u > 0\}}$'dır ve baskın yakınsaklık $\int A \nabla u_+ \cdot \nabla \varphi \, dx \le 0$ verir. $v \ge 0$, $H_0^1(U)$'da ise ve $\varphi_j \in C_c^\infty(U)$ ile $\varphi_j \to v$ ise @prop:esb-zero-rules gereğince $H^1(U)$'da $(\varphi_j)_+ \to v$'dir. Yumuşatmadan sonra bunlar $\ge 0$ olan test fonksiyonlarıdır, dolayısıyla eşitsizlik $v$ için de geçerlidir.

*Madde 2.* $|u| = u_+ + (-u)_+$'dır ve 1. madde gereğince iki parça da eşitsizliği sağlar.

*Madde 3.* $\min(u, v) = u - (u - v)_+$'dır ve $u - v$ bir çözümdür. Demek ki minimum bir üst çözümdür.
:::

::: solution exr:edg-harnack-line
$c = a u'$ akısı sabittir. $c \ge 0$ olsun, aksi hâlde yansıtın. O zaman $u$ artandır. Şunlar geçerlidir:
$$ u(-\tfrac12) \ge \int_{-1}^{-1/2} \frac{c}{a} \, dx \ge \frac{c}{2 a_1} , \qquad u(\tfrac12) - u(-\tfrac12) = \int_{-1/2}^{1/2} \frac ca \, dx \le \frac{c}{a_0} \le \frac{2 a_1}{a_0} \, u(-\tfrac12) . $$
$u(-1) = 0$, $(-1, -\frac12)$ üzerinde $a = a_1$ ve $(-\frac12, \frac12)$ üzerinde $a = a_0$ için eşitlik vardır. Demek ki burada sabit, $\frac{a_1}{a_0}$'ın birinci kuvveti gibi büyür.
:::

::: solution exr:edg-layers
$k_h$ harmonik ortalama olsun. $e = e_1$ için $\chi$, $\chi' = \frac{k_h}{k} - 1$ ile yalnızca $y_1$'e bağlı olsun. Bunun ortalaması $0$'dır, dolayısıyla $\chi$ periyodiktir. $k (e_1 + \nabla \chi) = k_h e_1$ akısı sabittir ve @eq:edg-cell geçerlidir. Demek ki $\bar A e_1 = k_h e_1$'dir. $j \ge 2$ için $\chi = 0$ olsun: $k(y_1) \, \partial_j \varphi$'nin $Y$ üzerindeki integrali $0$'dır, çünkü $\varphi$, $y_j$'ye göre periyodiktir. Demek ki $\bar A e_j = \big( \int_0^1 k \, dt \big) e_j$'dir.
:::

::: solution exr:edg-loglog
*Madde 1.* $r = |x|$ ile $u_r = -\frac{1}{rL}$ ve
$$ f = -u_{rr} - \frac{n - 1}{r} u_r = \frac{n - 2}{r^2 L} + \frac{1}{r^2 L^2} . $$
$L \ge 1$ olduğundan $0 \le f \le \frac{n - 1}{r^2 L}$'dir. $n \ge 3$ için $s = L$ yerine koyması şunu verir:
$$ \int_{B_1} \frac{dx}{r^n L^{n/2}} = n \omega_n \int_1^\infty s^{-n/2} \, ds < \infty . $$
$n = 2$ için $f = \frac{1}{r^2 L^2}$ ve $\int_{B_1} f \, dx = 2\pi$'dir. $s > \frac n2$ için $r^{n - 1 - 2s} L^{-2s}$'nin $(0, 1)$ üzerindeki integrali sonsuzdur.

*Madde 2.* Enerji $n \omega_n \int_0^1 r^{n-3} L^{-2} \, dr < \infty$'dur. $(u - \varepsilon)_+$ fonksiyonları $\partial B_1$'in yakınında sıfırdır ve $H^1(B_1)$'de $u$'ya gider, dolayısıyla $u \in H_0^1(B_1)$'dir. $\varphi \in C_c^\infty(B_1)$ olsun. $B_\varepsilon$'un dışında kısmi integrasyon uygularız. $\partial B_\varepsilon$ üzerindeki integral en çok $C \varepsilon^{n-1} \cdot \frac{1}{\varepsilon} \to 0$'dır. Demek ki $\int \nabla u \cdot \nabla \varphi \, dx = \int f \varphi \, dx$'tir. $n \ge 3$ için $\frac n2 \ge \frac{2n}{n+2}$'dir, dolayısıyla @thm:esm-sobolev gereğince $f \in H^{-1}(B_1)$'dir ve denklem bütün $\varphi \in H_0^1(B_1)$ için geçerlidir.

*Madde 3.* $q > n$ koşulu. $u$ fonksiyonu sınırsızdır, ama $q = n$ için $f \in L^{q/2}(B_1)$'dir. $q = n$ için $\beta = \frac2n - \frac2q$ üssü $0$'dır. O zaman $y_{j+1} \le C b^j y_j$'dir ve bu eşitsizlik $y_j \to 0$'ı zorlamaz.
:::

::: solution exr:edg-turn
*Madde 1.* $\psi \in H_{\mathrm{per}}^1$, bütün $\varphi \in H_{\mathrm{per}}^1$ için $\int_Y \nabla \psi \cdot \nabla \varphi = \int_Y J\sigma \cdot \nabla \varphi$'yi sağlasın ve $\rho = J\sigma - \nabla \psi$ olsun. O zaman $\int_Y \rho \cdot \nabla \varphi = 0$'dır. $\int_Y \rho \cdot J \nabla \varphi = 0$'dır da: $\int_Y J\sigma \cdot J \nabla \varphi = \int_Y \sigma \cdot \nabla \varphi = 0$'dır ve ikinci türevler değişmeli olduğundan $\int_Y \nabla \psi \cdot J \nabla \varphi = 0$'dır. Pürüzsüz $\varphi$ için $\nabla(\partial_1 \varphi) - J \nabla (\partial_2 \varphi)$ alanı $\Delta \varphi \, e_1$'dir, dolayısıyla $\int_Y \rho_1 \Delta \varphi = 0$'dır. $\varphi = e^{2\pi i m \cdot y}$ ile, $\rho_1$'in $m \ne 0$ olan bütün Fourier katsayılarının sıfır olduğunu görürüz. Demek ki $\rho_1$ sabittir, aynı yolla $\rho_2$ de. Sabit, $J\sigma$'nın ortalamasıdır, o da $J \bar A e$'dir.

*Madde 2.* 1. madde gereğince $\frac1k (J \bar A e + \nabla \psi) = \frac1k J\sigma = J(e + \nabla \chi_e)$ alanını elde ederiz. Onun $\nabla \varphi$ ile çarpımının integrali önceki gibi $0$'dır. Demek ki $\psi$, $\frac1k$ için hücre problemini $J \bar A e$ yönünde çözer ve ortalama akı $\bar B J \bar A e = J e$'dir. Bu, bütün $e$ için geçerlidir, dolayısıyla $\bar B = J \bar A^{-1} J^{-1}$'dir.

*Madde 3.* $\frac1k$, beyaz karelerde $\frac{b}{ab}$, siyah karelerde $\frac{a}{ab}$'dir. Bu, $\frac12 e_1$ ile ötelenmiş $\frac{1}{ab} k$'dir. Bir öteleme ortalama akıyı değiştirmez ve bir çarpan dışarı çıkar.

*Madde 4.* Bir karenin merkezi çevresinde $90$ derecelik bir dönme $k$'yi değiştirmez. Demek ki $J^{-1} \bar A J = \bar A$'dır. $J$ ile değişmeli matrisler $cI + dJ$'lerdir. $k I$ simetrik olduğundan $\bar A$ da simetriktir ve $d = 0$'dır. Şimdi 2. ve 3. madde $\frac1c = \frac{c}{ab}$ der ve $c = \sqrt{ab}$'dir.
:::

::: solution exr:edg-hole-filling
$x \in B_{R/2}$ ve $r \le \frac R2$ olsun. $B_{R/2}(x)$'te @exr:edq-hole gereğince, $E = \int_{B_R} |\nabla u|^2$ ile $\int_{B_r(x)} |\nabla u|^2 \le C (\frac rR)^{2\alpha} E$'dir. $B_r(x)$'e ölçeklenmiş @thm:esm-poincare-wirtinger gereğince
$$ J(u, B_r(x)) \le C r^2 \int_{B_r(x)} |\nabla u|^2 \, dx \le C E R^{-2\alpha} \, r^{2 + 2\alpha} . $$
$n = 2$ için bu, $\gamma = \alpha$ ile @eq:esc-campanato koşuludur. Demek ki $u$, $B_{R/2}$'de $\alpha$ üssüyle Hölder süreklidir.

$n \ge 3$ için $r^{2 + 2\alpha} \le C r^{n + 2\gamma}$, dolayısıyla $\alpha > \frac{n - 2}{2}$ gerekirdi. Delik doldurma yalnızca küçük bir $\alpha > 0$ verir. Düzlemin, Morrey için de, daha kolay olmasının nedeni budur.
:::

::: solution exr:edg-removable
$\xi_k$, @exr:esb-point-capacity alıştırmasının fonksiyonları olsun: $0 \le \xi_k \le 1$, $0$'ın yakınında $\xi_k = 1$, $L^2$'de $\nabla \xi_k \to 0$ ve $0$'a küçülen yuvarların dışında $\xi_k = 0$.

*Madde 1.* $B_{1/2}$ üzerinde $\eta = 1$ ile $\eta \in C_c^\infty(B_1)$ olsun ve $\zeta = \eta (1 - \xi_k)$ olsun. $0$'ın yakınında $0$ olan $\zeta^2 u$ ile test ederiz. @exr:edg-positive-subsolution alıştırmasındaki gibi
$$ \int \zeta^2 |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int u^2 |\nabla \zeta|^2 \, dx \le C \sup u^2 \Big( \int |\nabla \eta|^2 \, dx + \int |\nabla \xi_k|^2 \, dx \Big) . $$
$k \to \infty$ olsun. Fatou lemması gereğince $\nabla u \in L^2(B_{1/2})$'dir. $\varphi \in C_c^\infty(B_{1/2})$ için $\int u \, \partial_i ((1 - \xi_k) \varphi) = -\int \partial_i u \, (1 - \xi_k) \varphi$'dir. $u$ sınırlı ve $L^2$'de $\nabla \xi_k \to 0$ olduğundan limit, $\nabla u$'nun $B_{1/2}$'de zayıf gradyan olduğunu gösterir.

*Madde 2.* $\varphi \in C_c^\infty(B_1)$ olsun. $(1 - \xi_k) \varphi$ test fonksiyonu şunu verir:
$$ \int (1 - \xi_k) \, A \nabla u \cdot \nabla \varphi \, dx = \int \varphi \, A \nabla u \cdot \nabla \xi_k \, dx . $$
$S$, $\varphi$'nin desteği olmak üzere sağ taraf en çok $C \lVert \nabla u \rVert_{L^2(S)} \lVert \nabla \xi_k \rVert \to 0$'dır. Sol taraf $\int A \nabla u \cdot \nabla \varphi \, dx$'e gider.

*Madde 3.* $a_0 = 1$, $a_1 = 100$ ve @prop:edg-sharp-exponent önermesinin matrisini alın. $r^{-1/10} \cos \theta$ fonksiyonu $r > 0$ için denklemi çözer, çünkü yine $a_1 (-\alpha)^2 = a_0$'dır. $\Delta$ için düzlemdeki yalıtık bir tekilliğin büyüklüğü $\log r$ ya da en az $\frac1r$'dir ve arada hiçbir şey yoktur. Pürüzlü bir matrisle $r^{-1/10}$ gibi küçük bir kuvvet de olanaklıdır.
:::

::: solution exr:edg-half-space
*Madde 1.* $H$'de $w = u$, başka yerlerde $w = 0$ olsun. $k > 0$ ve $\zeta \in C_c^\infty(B_r)$ için $\zeta^2 (u - k)_+$ fonksiyonunun desteği $H \cap B_r$'de kompakttır, çünkü $u$ süreklidir ve $\partial H$ üzerinde $u = 0$'dır. Demek ki o bir test fonksiyonudur ve @lem:edg-caccioppoli lemmasının ispatı $N = 0$ ile @eq:edg-levels eşitsizliğini verir. $k = 0$ için $k \to 0$ alın. Bu, her $\rho < r$ için $w_+ \in H^1(B_\rho)$ olduğunu da gösterir. $M(r) > 0$ ise $\frac{w}{M(r)}$, $B_r$'de en çok $1$, $B_{r/2}$'nin yarısında $0$'dır. $\theta = \frac12$ ile @lem:edg-oscillation iddiayı verir.

*Madde 2.* $M(1) = 0$ ise @thm:edg-harnack gereğince $H$'de $u = 0$'dır. Aksi hâlde $(1 - \eta)^{-1} = 4^\gamma$ olsun. $4^j \le r < 4^{j+1}$ için $M(r) \ge M(4^j) \ge 4^{j\gamma} M(1) \ge 4^{-\gamma} M(1) \, r^\gamma$ elde ederiz. Demek ki $\partial H$ üzerinde $0$ olan pozitif bir çözüm sınırlı olamaz.

*Madde 3.* $a_0 = \alpha^2$ ve $a_1 = 1$ için @prop:edg-sharp-exponent önermesinin matrisiyle $r^\alpha \sin \theta$ fonksiyonu.
:::

::: solution exr:edg-degiorgi
*Madde 1.* $v = u - \eta w$ ve $S = \{ \eta > 0, \, u > k \}$ olsun. $S$'nin dışında $\nabla v = \nabla u$'dur ve enerjiler sonludur. Demek ki $a_0 \int_S |\nabla u|^2 \le a_1 \int_S |\nabla v|^2$'dir. $S$'de $\nabla u = \nabla w$ ve $\nabla v = (1 - \eta) \nabla w - w \nabla \eta$'dır. Dolayısıyla
$$ a_0 \int_S |\nabla w|^2 \, dx \le 2 a_1 \int_S (1 - \eta)^2 |\nabla w|^2 \, dx + 2 a_1 \int_S w^2 |\nabla \eta|^2 \, dx . $$
Sağdaki birinci integral $B_\rho$ üzerinde $0$'dır. $\eta$'yı $|\nabla \eta| \le \frac{C}{r - \rho}$ ile seçin.

*Madde 2.* $\Phi(\rho) = \int_{B_\rho} |\nabla w|^2$ ve $W = \int_{B_r} w^2$ olsun. Deliği doldururuz. $\vartheta = \frac{C}{C + 1} < 1$ ile, bütün $\rho \le \rho' < r' \le r$ için $\Phi(\rho') \le \vartheta \, \Phi(r') + \frac{C W}{(r' - \rho')^2}$ elde ederiz. $\vartheta < \tau^2 < 1$, $\rho_0 = \rho$ ve $\rho_{i+1} = \rho_i + (1 - \tau) \tau^i (r - \rho)$ olsun. Bu yarıçaplar $r$'ye gider. Eşitsizliği her $\rho_i$, $\rho_{i+1}$ çifti için, birbiri ardınca kullanırız:
$$ \Phi(\rho) \le \vartheta^m \Phi(r) + \frac{C W}{(1 - \tau)^2 (r - \rho)^2} \sum_{i=0}^{m-1} \Big( \frac{\vartheta}{\tau^2} \Big)^i . $$
$m \to \infty$ için bu, $\int_{B_\rho} |\nabla w|^2 \le \frac{C}{(r - \rho)^2} \int_{B_r} w^2$'dir.

*Madde 3.* $-u$ fonksiyonunun $g(x, -p)$ için aynı özelliği vardır. Demek ki 2. maddenin eşitsizliği $u$ ve $-u$ için bütün yüksekliklerde geçerlidir. @thm:edg-bounded ve @lem:edg-oscillation için olan ispatlar @eq:edg-levels eşitsizliğini yalnızca bir yuvar üzerinde $1$, daha büyük bir yuvarın dışında $0$ olan $\eta$ fonksiyonları için kullanır. Bunlar için o, arada bir yuvarla, 2. maddeden çıkar. Demek ki @thm:edg-holder teoreminin ispatı $N_R = 0$ ile $u$ için geçerlidir.

*Madde 4.* Teoremi, $u$ ve $-u$ için ve bütün yüksekliklerde 2. maddenin eşitsizliğini sağlayan bütün fonksiyonlar için ispatlar. Denklemlerin çözümleri onun uygulamasıdır. @lem:edg-isoperimetric lemmasının eşitsizliği de oradadır: $|\nabla u|$'nun iki yükseklik arasındaki integralini, iki kümenin büyüklükleriyle alttan sınırlar.
:::

::: solution exr:edg-nash
*Madde 1.* $|\hat v| \le \lVert v \rVert_{L^1}$'dir ve @thm:plch-plancherel gereğince $\int |2 \pi \xi|^2 |\hat v|^2 \, d\xi = \lVert \nabla v \rVert^2$'dir. Demek ki
$$ \lVert v \rVert^2 \le \omega_n \rho^n \lVert v \rVert_{L^1}^2 + \frac{1}{4 \pi^2 \rho^2} \lVert \nabla v \rVert^2 . $$
$\rho^{n+2} = \lVert \nabla v \rVert^2 / \lVert v \rVert_{L^1}^2$ seçin. O zaman $\lVert v \rVert^2 \le C \, \lVert \nabla v \rVert^{2n/(n+2)} \lVert v \rVert_{L^1}^{4/(n+2)}$'dir. Bunun $\frac{n+2}{n}$ kuvveti iddiadır.

*Madde 2.* $m = \int u \, dx$ kütlesi $t$'ye bağlı değildir. $E = \lVert u(\cdot, t) \rVert^2$ için $E' = -2 \int A \nabla u \cdot \nabla u \le -2 a_0 \lVert \nabla u \rVert^2 \le -c \, m^{-4/n} E^{1 + 2/n}$ elde ederiz. Demek ki $(E^{-2/n})' \ge \frac{2c}{n} m^{-4/n}$ ve $E \le C m^2 t^{-n/2}$'dir.

*Madde 3.* İki işareti de olan veriler için 2. maddeyi pozitif ve negatif parça için kullanın. Simetri gereğince
$$ \Big| \int (S_t g) \, h \, dx \Big| = \Big| \int g \, (S_t h) \, dx \Big| \le \lVert g \rVert \, \lVert S_t h \rVert \le C t^{-n/4} \lVert g \rVert \, \lVert h \rVert_{L^1} . $$
Demek ki $\sup |S_t g| \le C t^{-n/4} \lVert g \rVert$'dir. Şimdi $S_t = S_{t/2} S_{t/2}$'dir ve iki sınır birlikte $t^{-n/2}$ kuvvetini verir.

*Madde 4.* Birinci moment $\int |x| \, u \, dx$'i $\sqrt t$'nin bir katıyla sınırlar ve bunun için $-\int u \log u \, dx$ entropisini kullanır. Alt sınır için, $t = 1$'e ölçekledikten sonra, $\log(u + \delta)$'nın $e^{-|x|^2}$ ağırlıklı bir ortalamasını izler. Moser'in @sec:edg-harnack kısmındaki köprüsü de logaritmayı kullanır.
:::

::: solution exr:edg-random
Her büyüklükte $40$ desen için, her tanede $4 \times 4$ hücreyle program şunları verdi:

| $m$ | $16$ | $32$ | $64$ |
| --- | --- | --- | --- |
| ortalama | $1.959$ | $1.971$ | $1.969$ |
| yayılma | $0.099$ | $0.038$ | $0.019$ |

Başka yazı tura atışları başka basamaklar verir. $40$ desenle yayılmanın kendisinin yaklaşık $\%11$ hatası vardır. Ortalama $m$'ye hemen hemen hiç bağlı değildir ve yayılma aşağı yukarı $\frac1m$ gibi düşer. Nedeni şudur: $\bar A_{11}$, $m^2$ tane üzerinde bir ortalamadır ve birbirinden uzak taneler hemen hemen bağımsızdır. Böyle bir ortalamanın varyansı $m^{-2}$ mertebesindedir ve yayılma onun kareköküdür.

Limit $\sqrt{1 \cdot 4} = 2$'dir. İspat, dama tahtası için olandır. İki malzemeyi değiş tokuş edersek $k$ yerine $4 / k$ ve, para hilesiz olduğundan, aynı dağılımı olan bir desen elde ederiz. $90$ derecelik bir dönme de dağılımı değiştirmez. Demek ki limit, $\frac1c = \frac c4$ ile $c I$'dır. Hesaplanan ortalamalar $2$'nin biraz altındadır, çünkü yüzlerdeki harmonik ortalamalar ızgarayı köşelerin yakınında fazla kötü bir iletken yapar. @ex:edg-cell dama tahtası için aynı hatayı gösterir.
:::

::: solution exr:edg-lean-sequence
İspat bir tümevarımdır. Adım $2 \cdot 2^k \cdot (2^{-k} y_0)^2 = 2 y_0 \cdot 2^{-k} y_0 \le \frac12 \cdot 2^{-k} y_0$'ı gerektirir.

```lean
import Mathlib

/-- Fast convergence: the case K = b = 2 and beta = 1. -/
theorem fast_convergence (y : ℕ → ℝ) (h0 : ∀ k, 0 ≤ y k)
    (h : ∀ k, y (k + 1) ≤ 2 * 2 ^ k * y k ^ 2) (hy : y 0 ≤ 1 / 4) (k : ℕ) :
    y k ≤ (1 / 2) ^ k * y 0 := by
  induction k with
  | zero => simp
  | succ k ih =>
    have h1 : y k ^ 2 ≤ ((1 / 2) ^ k * y 0) ^ 2 := pow_le_pow_left₀ (h0 k) ih 2
    have h2 : (2 : ℝ) ^ k * (1 / 2) ^ k = 1 := by
      rw [← mul_pow]; norm_num
    have h3 : 0 ≤ (1 / 2 : ℝ) ^ k * y 0 := by
      have := h0 0
      positivity
    calc y (k + 1) ≤ 2 * 2 ^ k * y k ^ 2 := h k
      _ ≤ 2 * 2 ^ k * ((1 / 2) ^ k * y 0) ^ 2 := by gcongr
      _ = 2 * (2 ^ k * (1 / 2) ^ k) * y 0 * ((1 / 2) ^ k * y 0) := by ring
      _ = 2 * y 0 * ((1 / 2) ^ k * y 0) := by rw [h2]; ring
      _ ≤ 1 / 2 * ((1 / 2) ^ k * y 0) := by
        apply mul_le_mul_of_nonneg_right _ h3
        linarith
      _ = (1 / 2) ^ (k + 1) * y 0 := by ring
```
:::
