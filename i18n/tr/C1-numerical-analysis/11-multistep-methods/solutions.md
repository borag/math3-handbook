---
title: Çözümler
source: content/C1-numerical-analysis/11-multistep-methods/solutions.md
source_hash: "7bc129e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lmm-adams
1. Lagrange taban fonksiyonlarının toplamı 1'dir, çünkü 1 sabitini hatasız interpole ederler. $\sum_j \ell_j = 1$ ifadesinin son adım üzerindeki integralini alın: $h$ biriminde ağırlıkların toplamı, adımın uzunluğu olan 1'dir.
2. $y_2 = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.819112$ bulunur; $e^{-0.2} = 0.818731$ ile karşılaştırın. Hata $-3.8 \cdot 10^{-4}$'tür.
3. $-\frac{1}{6}$ çarpanıyla @eq:lmm-milne gereğince: $-\frac{1}{6} (1.2316 - 1.2340) = 4 \cdot 10^{-4}$.
:::

::: answer chk:lmm-general
1. AB3: $\rho(\zeta) = \zeta^{3} - \zeta^{2}$, $\sigma(\zeta) = \frac{1}{12} (23 \zeta^{2} - 16 \zeta + 5)$. BDF2: $\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$, $\sigma(\zeta) = \frac{2}{3} \zeta^{2}$.
2. $\alpha = (0, -1, 1)$ ve $\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$ ile: $C_0 = 0$, $C_1 = 1 - 1 = 0$, $C_2 = \frac{3}{2} - \frac{3}{2} = 0$ ve $C_3 = \frac{7}{6} - \frac{3}{4} = \frac{5}{12}$. $\sigma(1) = 1$ olduğundan hata sabiti $\frac{5}{12}$'dir.
3. Her $a$ için $C_0 = a - (1 + a) + 1 = 0$ ve $C_1 = a + 2 - 2 = a$. Dolayısıyla $a = 0$.
:::

::: answer chk:lmm-consistency
1. AB3: $\rho'(1) = 3 - 2 = 1 = \sigma(1)$. BDF2: $\rho'(1) = 2 - \frac{4}{3} = \frac{2}{3} = \sigma(1)$. Milne-Simpson: $\rho'(1) = 2$ ve $\sigma(1) = \frac{1}{3} (1 + 4 + 1) = 2$. Üçünde de $\rho(1) = 0$.
2. Evet: $\rho(1) = 0$ ve $\rho'(1) = 1 = \sigma(1)$. Ama $C_2 = \frac{3}{2} - 2 = -\frac{1}{2}$, bu yüzden mertebe 1'dir.
3. $\rho'(1) = 2$ ve $\sigma(1) = 1 + \beta_0$, dolayısıyla $\beta_0 = 1$. Bu, iki adım üzerinden yamuk kuralıdır.
:::

::: answer chk:lmm-zero-stability
1. $\zeta^{2} - \zeta - 1$ polinomunun kökleri $\phi = \frac{1}{2} (1 + \sqrt{5})$ ve $\psi = \frac{1}{2} (1 - \sqrt{5})$'tir ve $x_n = (\phi^{n} - \psi^{n})/\sqrt{5}$ Fibonacci sayılarıdır.
2. $\zeta^{3} - \zeta = \zeta (\zeta - 1)(\zeta + 1)$ polinomunun $0, \pm 1$ basit kökleri vardır, dolayısıyla evet. $\zeta^{3} - \zeta^{2} - \zeta + 1 = (\zeta - 1)^{2} (\zeta + 1)$ polinomunun çember üzerinde 1 çift katlı kökü vardır, dolayısıyla hayır.
3. $A = \begin{bmatrix} 0 & 1 \\ -\frac{1}{3} & \frac{4}{3} \end{bmatrix}$ matrisinin özdeğerleri 1 ve $\frac{1}{3}$'tür, yani $\rho$'nun kökleridir.
:::

::: answer chk:lmm-equivalence
1. Yakınsama tanımı yalnızca $h \to 0$ iken kesin değerlere yakınsayan başlangıç değerleriyle ilgilidir. $x_n$ değerleri 0'a yakınsamaz, ama $\sqrt{h} \, x_n$ değerleri yakınsar. $x_n$'nin $n = (T - t_0)/h$ cinsinden büyümesi yine de $1/\sqrt{h}$'den hızlıdır, bu yüzden hata 0'a yakınsamaz.
2. Sıfır kararlılık, $\lVert A \rVert \le 1$ olan normu verir, böylece eski hataların yayılması sınırlı kalır. Tutarlılık, @eq:lmm-tau-small gereğince $\tau_{n + k} = o(h)$ olan yerel hataları verir, bu yüzden bunların bütün adımlar üzerindeki toplamı 0'a yakınsar.
3. Hata $O(h^{3})$'tür, dolayısıyla 8'e bölünür ve yaklaşık $10^{-6}$ olur.
:::

::: answer chk:lmm-first-barrier
1. Açık yöntemin mertebesi en çok 3, kapalı yöntemin mertebesi en çok 4'tür, çünkü 3 tek sayıdır.
2. 2 adımlı Adams-Moulton yönteminde $\rho(\zeta) = \zeta^{2} - \zeta$ olduğundan $a = 0$. O zaman $\beta = (-\frac{1}{12}, \frac{2}{3}, \frac{5}{12})$ bulunur, bunlar AM3'ün katsayılarıdır.
3. Hayır. $k = 3$ için engel $k + 1 = 4$'tür.
:::

::: answer chk:lmm-practice
1. AB4 her adımda bir değerlendirme yapar: 4000, artı başlangıç değerleri için birkaç tane. PECE çifti adım başına iki değerlendirme yapar: 8000.
2. Tek adımlı bir yöntem yalnızca $y_n$'yi kullanır, bu yüzden sonraki adım için her $h$ işe yarar. Çok adımlı bir yöntem geçmiş değerleri $h$ adımlı bir ızgarada kullanır ve yeni bir adım yeni geçmiş değerler ister.
3. @thm:lmm-order-convergence gereğince başlangıç hataları $O(h^{6})$ olmalıdır. Aksi hâlde global hatayı sınırlarlar ve yöntem daha düşük mertebeli bir yöntem gibi davranır.
:::

## Alıştırmalar

::: solution exr:lmm-ab2
$t = t_n + sh$ ile, $s = 0, 1$ düğümlerinin tabanı $\ell_0(s) = 1 - s$ ve $\ell_1(s) = s$'tir. $s = 1$'den $s = 2$'ye kadar olan adım üzerinde,
$$ \int_1^2 (1 - s) \, ds = -\tfrac{1}{2} , \qquad \int_1^2 s \, ds = \tfrac{3}{2} , $$
bu yüzden $y_{n + 2} = y_{n + 1} + h (\frac{3}{2} f_{n + 1} - \frac{1}{2} f_n)$. @prop:lmm-adams-coefficients gereğince, $\gamma_2 = \frac{1}{2} \int_1^2 s (s - 1) \, ds = \frac{1}{2} \big( \frac{7}{3} - \frac{3}{2} \big) = \frac{5}{12}$.
:::

::: solution exr:lmm-am-polys
AM2 yamuk yöntemidir: $\rho(\zeta) = \zeta - 1$ ve $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$, $\rho'(1) = 1 = \sigma(1)$. AM3'te $\rho(\zeta) = \zeta^{2} - \zeta$ ve $\sigma(\zeta) = \frac{1}{12} (5 \zeta^{2} + 8 \zeta - 1)$, $\rho'(1) = 1$ ve $\sigma(1) = \frac{12}{12} = 1$. İkisinde de $\rho(1) = 0$.
:::

::: solution exr:lmm-consistency-three
1. $\rho(\zeta) = \zeta^{2} - 1$ ve $\sigma(\zeta) = 2 \zeta^{2}$: $\rho(1) = 0$ ve $\rho'(1) = 2 = \sigma(1)$, yani tutarlıdır. $\pm 1$ kökleri basittir, dolayısıyla sıfır kararlıdır.
2. $\rho(\zeta) = \zeta^{3} - 1$ ve $\sigma(\zeta) = 3 \zeta$: $\rho'(1) = 3 = \sigma(1)$ olduğundan tutarlıdır. Kökler 1'in üç küp köküdür, hepsi basit ve çember üzerindedir, dolayısıyla sıfır kararlıdır. $C_2 = \frac{9}{2} - 3 \ne 0$ olduğundan mertebesi 1'dir.
3. $\rho(\zeta) = (\zeta - 1)^{2}$ ve $\sigma(\zeta) = \zeta - 1$: $\rho(1) = 0$ ve $\rho'(1) = 0 = \sigma(1)$, yani tutarlıdır. 1 çift katlı kökü kök koşulunu bozar, dolayısıyla sıfır kararlı değildir ve @thm:lmm-equivalence gereğince yakınsamaz.
:::

::: solution exr:lmm-bdf2-roots
$\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3} = (\zeta - 1)(\zeta - \frac{1}{3})$. $y' = 0$ üzerinde $y_n = c_1 + c_2 3^{-n}$ ve $c_1 + c_2 = 1$, $c_1 + \frac{1}{3} c_2 = 1 + \varepsilon$ denklemleri $c_2 = -\frac{3}{2} \varepsilon$ ve $c_1 = 1 + \frac{3}{2} \varepsilon$ verir. Böylece $y_n \to 1 + \frac{3}{2} \varepsilon$. Başlangıç hatası sınırlı kalır ve $\varepsilon \to 0$ iken 0'a yakınsar.
:::

::: solution exr:lmm-leapfrog-order
Burada $\alpha = (-1, 0, 1)$ ve $\beta = (0, 2, 0)$. O zaman $C_0 = 0$, $C_1 = 2 - 2 = 0$, $C_2 = \frac{4}{2} - 2 = 0$ ve $C_3 = \frac{8}{6} - \frac{2}{2} = \frac{1}{3}$. Dolayısıyla mertebe 2'dir ve $\sigma(1) = 2$ ile hata sabiti $\frac{1}{6}$'dır. $\rho(\zeta) = \zeta^{2} - 1$ polinomunun $\pm 1$ kökleri basittir, dolayısıyla yöntem sıfır kararlıdır.
:::

::: solution exr:lmm-error-constants
AB2'de $C_3 = \frac{5}{12}$ (@chk:lmm-general) ve $\sigma(1) = 1$. AM2'de $\alpha = (-1, 1)$ ve $\beta = (\frac{1}{2}, \frac{1}{2})$, dolayısıyla $C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$ ve $\sigma(1) = 1$. Yerel hataların baş terimleri $\frac{5}{12} h^{3} y'''$ ve $-\frac{1}{12} h^{3} y'''$'tür. Aynı problemde global hata, baş terim düzeyinde, yerel hatanın baş teriminin doğrusal bir fonksiyonudur. Bu yüzden AB2'nin global hatası AM2'ninkinin yaklaşık $-5$ katıdır ve logaritmik ölçekte mertebe 2 doğruları, aralarında 5 çarpanı olacak biçimde paraleldir.
:::

::: solution exr:lmm-double-root
$\rho(\zeta) = (\zeta - 1)^{2}$ polinomunun 1 çift katlı kökü vardır, dolayısıyla @thm:lmm-difference-equation gereğince $x_n = a + bn$. $x_0 = 1$ ve $x_1 = 1.1$ değerlerinden $x_n = 1 + 0.1 n$. Yöntemi $y' = 0$ üzerinde ele alın ve $y_0 = 0$, $y_1 = h$ alın. Başlangıç değerleri kesin değer olan 0'a yakınsar, ama $y_n = nh$ olduğundan $t = T$ anında değer her $h$ için $T - t_0$'dır. Hata 0'a yakınsamaz.
:::

::: solution exr:lmm-milne-stable
$\rho(\zeta) = \zeta^{2} - 1$ polinomunun $\pm 1$ basit kökleri vardır, dolayısıyla yöntem sıfır kararlıdır. $\sigma(\zeta) = \frac{1}{3} (\zeta^{2} + 4 \zeta + 1)$ ile $\rho - h \lambda \sigma$ polinomunun $\pm 1$ yakınındaki köklerini arayın. $\zeta = 1 + \delta$ koyun: birinci mertebeye kadar $2 \delta = h \lambda \sigma(1) = 2 h \lambda$, yani $\zeta_1 \approx 1 + h \lambda$. $\zeta = -1 + \delta$ koyun: $-2 \delta = h \lambda \sigma(-1) = -\frac{2}{3} h \lambda$, yani $\zeta_2 \approx -1 + \frac{1}{3} h \lambda$. Birinci kök $e^{h \lambda}$'yı izler, ikincisi ise @sec:lmm-first-barrier kısmındaki parazit köktür.
:::

::: solution exr:lmm-pece2
P: $y^{P} = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.8191118$. E: $f^{P} = -0.8191118$. C: $y^{C} = e^{-0.1} + 0.05 \, (f^{P} - e^{-0.1}) = 0.8186400$. Kesin değer $e^{-0.2} = 0.8187308$'dir, dolayısıyla gerçek hata $9.08 \cdot 10^{-5}$'tir. Milne'in kestirimi $-\frac{1}{6} (y^{C} - y^{P}) = -\frac{1}{6} \cdot (-4.72 \cdot 10^{-4}) = 7.86 \cdot 10^{-5}$'tir ve bu, gerçek hatanın 0.87 katıdır.
:::

::: solution exr:lmm-bdf3
$0, 1, 2, 3$ düğümlerinde, tabanın $s = 3$ noktasındaki türevleri $\ell_0'(3) = -\frac{1}{3}$, $\ell_1'(3) = \frac{3}{2}$, $\ell_2'(3) = -3$ ve $\ell_3'(3) = \frac{11}{6}$'dır. $\frac{11}{6}$'ya bölün:
$$ y_{n + 3} - \tfrac{18}{11} y_{n + 2} + \tfrac{9}{11} y_{n + 1} - \tfrac{2}{11} y_n = \tfrac{6}{11} h f_{n + 3} . $$
@eq:lmm-constants yardımıyla $C_0 = C_1 = C_2 = C_3 = 0$ ve $C_4 = \frac{1}{24} \cdot \frac{612}{11} - \frac{1}{6} \cdot 27 \cdot \frac{6}{11} = \frac{51}{22} - \frac{54}{22} = -\frac{3}{22}$. $\sigma(1) = \frac{6}{11}$ ile hata sabiti $-\frac{3}{22} \cdot \frac{11}{6} = -\frac{1}{4}$'tür.
:::

::: solution exr:lmm-barrier-compute
1. `New("3/8", []string{"-1", "0", "0", "1"}, []string{"3/8", "9/8", "9/8", "3/8"})` mertebe 4'ü, $C_5 = -\frac{3}{80}$ değerini ve $-\frac{1}{80}$ hata sabitini verir. $\zeta^{3} - 1$ polinomunun çember üzerindeki kökleri basittir, dolayısıyla yöntem sıfır kararlıdır ve $k + 1 = 4$ engeline ulaşır.
2. $\alpha_k = 1$ iken $C_0 = \dots = C_p = 0$ koşulları, her iki durumda da kare bir doğrusal sistemdir. Onu `big.Rat` ile çözün. Mertebesi 6 olan kapalı 3 adımlı yöntem şudur:
$$ \alpha = (-1, -\tfrac{27}{11}, \tfrac{27}{11}, 1) , \qquad \beta = \tfrac{1}{11} (3, 27, 27, 3) , $$
bunun için $C_7 = -\frac{3}{1540}$'tür; $\rho$'nun kökleri $1$, $-0.319$ ve $-3.136$'dır. Mertebesi 7 olan açık 4 adımlı yöntem $\alpha = (-\frac{47}{3}, -64, 36, \frac{128}{3}, 1)$, $\beta = (4, 48, 72, 16, 0)$ yöntemidir ve $C_8 = \frac{1}{70}$'tir; $\rho$'nun kökleri $1$, $-0.224$, $-1.674$ ve $-41.77$'dir. `RootCondition` ikisi için de, engelin gerektirdiği gibi, false döndürür.
3. `AdamsMoulton(5)` 4 adımlıdır, mertebesi 5'tir ve hata sabiti $-\frac{3}{160}$'tır; $k = 4$ için engel 6'dır. `BDF(4)` mertebe 4'e ve $-\frac{1}{5}$ hata sabitine sahiptir, $\rho$'nun kökleri $1$, $0.381$ ve büyüklüğü $0.561$ olan $0.269 \pm 0.492 i$'dir. İkisi de sıfır kararlıdır ve engelin altındadır.
:::

::: hint exr:lmm-repeated-root
$\zeta$, $m$ katlı bir kökse $\rho(\zeta) = \rho'(\zeta) = \dots = \rho^{(m - 1)}(\zeta) = 0$ olur. $(\zeta \frac{d}{d\zeta})^{l}$ operatörünü $\zeta^{n} \rho(\zeta) = \sum_j \alpha_j \zeta^{n + j}$ ifadesine uygulayın. Bağımsızlık için, $q_i$ polinomlarıyla kurulan $\sum_i q_i(n) \zeta_i^{n}$ bileşiminin bütün $n$ değerleri için sıfır olmasının yalnızca bütün $q_i = 0$ iken mümkün olduğunu gösterin.
:::

::: hint exr:lmm-explicit-two
@sec:lmm-first-barrier kısmındaki aileyi $\rho(\zeta) = (\zeta - 1)(\zeta - a)$ ile kullanın. Mertebe 3 için $\beta_2 = \frac{5 + a}{12} = 0$ gerekir, dolayısıyla $a = -5$ olur ve sonra $\beta_1 = 4$, $\beta_0 = 2$ bulunur. Her $a$ için $\beta_2 = 0$ iken $C_1 = C_2 = 0$ koşulları $\beta_0$ ve $\beta_1$'i belirler, yani mertebesi en az 2 olan tek bir açık yöntem vardır. Mertebesi yalnızca $a = -5$ için 3'tür ve kök koşulu $-1 \le a < 1$ ister.
:::

::: hint exr:lmm-wrong-equation
$\sigma(\zeta) = K \tilde{\sigma}(\zeta)$ yazın, $K = \sigma(1)/\rho'(1)$. $(\rho, \tilde{\sigma})$ yöntemi tutarlı ve sıfır kararlıdır. $y' = K f$ üzerine uygulandığında, $(\rho, \sigma)$ yönteminin $y' = f$ üzerine uygulanmasıyla aynı değerleri verir. Sonra @thm:lmm-equivalence teoremini kullanın. Örnek için $K = \frac{1}{2}$.
:::

::: hint exr:lmm-leapfrog
$y' = -y$ üzerinde yöntem $y_{n + 2} + 2h y_{n + 1} - y_n = 0$ olur, dolayısıyla $\zeta_{1, 2} = -h \pm \sqrt{1 + h^{2}}$ ile $y_n = c_1 \zeta_1^{n} + c_2 \zeta_2^{n}$. Açın: $\zeta_1 = 1 - h + \frac{1}{2} h^{2} + O(h^{3}) = e^{-h} + O(h^{3})$ ve $\zeta_2 = -(1 + h + \frac{1}{2} h^{2}) + O(h^{3})$. Başlangıç değerleri $c_2$'yi küçük yapar ama 0 yapmaz. $h = 0.01$ ve $y_1 = e^{-h}$ ile $t = 20$ anında hesaplanan değer yaklaşık 40'tır, oysa $e^{-20} \approx 2 \cdot 10^{-9}$.
:::

::: hint exr:lmm-dahlquist
Dahlquist'in makalesi uzundur. [@hairer1993, Kısım III.3] içindeki sürümü izleyin. Önce $r$'nin katsayılarının aynı işaretli olduğunu gösterin. Sonra $\log \frac{1 + z}{1 - z} = 2 (z + z^{3}/3 + z^{5}/5 + \dots)$ ifadesinden $z / \log \frac{1 + z}{1 - z}$ serisini hesaplayın ve katsayılarının işaretlerini bunlar için bir integral formülüyle ispatlayın.
:::

::: hint exr:lmm-adams-history
[@bashforth1883] içindeki fark tablolarına bakın: Adams formüllerini $f_{n + j}$ değerleriyle değil, $\nabla^{j} f_n$ geri farklarıyla yazmıştı. Karşılaştırmak için $\nabla^{j} f_n$'yi değerler cinsinden açın ve ağırlıkları @sec:lmm-adams kısmındaki tabloyla karşılaştırın.
:::
