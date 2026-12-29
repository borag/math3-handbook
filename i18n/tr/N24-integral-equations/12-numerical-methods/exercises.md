---
title: Alıştırmalar
source: content/N24-integral-equations/12-numerical-methods/exercises.md
source_hash: "c3417d3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nyst-two-nodes {level=1}
@sec:nyst-opening kısmının denklemini tek adımlı yamuk kuralıyla çözün. Düğümler 0 ve 1'dir, iki ağırlık da $\frac12$'dir.

1. İki denklemli sistemi kesin sayılarla yazın ve çözün.
2. Çözümü 1 ve $e$ ile karşılaştırın ve @eq:nyst-interpolation ile $u_1(\frac12)$'yi hesaplayın.
:::

::: exercise exr:nyst-degenerate {level=1}
$a_i$ ve $b_i$ sürekli fonksiyonlar olmak üzere $k(x, y) = \sum_{i=1}^m a_i(x) b_i(y)$ olsun. Düğümleri $x_j$ ve ağırlıkları $w_j$ olan bir kural için $Q_n f = \sum_j w_j f(x_j)$ olsun.

1. $K_n u = \sum_i Q_n(b_i u) \, a_i$ olduğunu gösterin. $I - K_n$'nin ancak ve ancak $m \times m$ boyutlu $\big( \delta_{ij} - Q_n(b_i a_j) \big)$ matrisi tersinirse $C[a, b]$'nin bir birebir örten dönüşümü olduğunu gösterin.
2. $I - K$'nin birebir örten olduğunu ve kuralın bütün $b_i a_j$ ve $b_i g$ fonksiyonları için kesin olduğunu varsayın. $u_n = u$ olduğunu gösterin.
3. $[0, 1]$ üzerinde $k(x, y) = 1 + xy$ ve $g = 1$ olsun. $u$'yu bulun. Hangi Gauss kuralı kesin çözümü verir?
:::

::: exercise exr:nyst-three-charges {level=1}
2, $-1$ ve 3 yükleri $\frac12$, $\frac i2$ ve $-\frac12$ noktalarındadır.

1. @eq:nyst-multipole-coefficients içindeki $Q$, $a_1$, $a_2$ ve $a_3$'ü bulun.
2. $\sum_j q_j \log |4 - z_j|$ potansiyelini doğrudan ve $p = 3$ olan açılımla hesaplayın. Farkı @thm:nyst-multipole teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:nyst-cosines {level=1}
$T_N$, $N$ eşit adımlı @eq:nyst-equal kuralı olsun.

1. $T_N$'nin $0 \le k < N$ olan $\cos kt$ ve $\sin kt$ için kesin olduğunu, bir geometrik seriyle, doğrudan gösterin.
2. $T_N$, $\cos Nt$ ve $\sin Nt$ için ne verir?
3. $[0, 2\pi)$'de $N$ düğümü olan hiçbir kuralın, ağırlıkları ne olursa olsun, $N$. dereceden bütün trigonometrik polinomlar için kesin olmadığını gösterin. Bütün düğümlerde 0 olan bir polinom arayın.
:::

::: exercise exr:nyst-positive {level=2}
$k \ge 0$, $[a, b]^2$ üzerinde sürekli olsun ve kuralın ağırlıkları $w_j \ge 0$ olsun.

1. $\lVert K_n - K \rVert = \max_x \big( (K_n 1)(x) + (K1)(x) \big)$ olduğunu gösterin. Burada 1, sabit fonksiyondur.
2. Bu sayıyı $[0, 1]$ üzerinde $k(x, y) = \frac12 e^{xy}$ ve 2 adımlı yamuk kuralı için hesaplayın ve @ex:nyst-bound örneğinin tablosuyla karşılaştırın.
3. Ağırlıkları pozitif olan yakınsak bir kural dizisi için $\lVert K_n - K \rVert$'nin limiti nedir?
:::

::: exercise exr:nyst-weights-four {level=2}
1. $n = 2$ için @eq:nyst-log-weights içindeki dört $R_j(0)$ ağırlığını hesaplayın.
2. Onları $f(s) = \cos s$ için kullanın ve @eq:nyst-log-modes ile karşılaştırın.
3. Onları $f(s) = \cos 2s$ ve $f(s) = \cos 3s$ için kullanın. Hangi sonuç kesindir?
:::

::: exercise exr:nyst-simpson {level=2}
$T_n$ ve $T_{2n}$, $n$ ve $2n$ adımlı yamuk kuralı için Nyström yönteminin operatörleri, $S_{2n}$ ise $2n$ adımlı Simpson kuralı için operatör olsun. $u_n$, $u_{2n}$ ve $s_{2n}$, aynı sağ taraf için üç çözüm olsun.

1. $S_{2n} = \frac13 (4T_{2n} - T_n)$ olduğunu gösterin.
2. Bir öğrenci şöyle diyor: “Demek ki $s_{2n} = \frac13 (4u_{2n} - u_n)$'dir.” Bunu $[0, 1]$ üzerinde $k(x, y) = xy$ ve $g(x) = x$ ile, $n = 1$ için test edin.
3. $k$ ve $g$ pürüzsüzse iki fonksiyonun da hatası $h^4$ mertebesindedir. Bu neden madde 2 ile çelişmez?
:::

::: exercise exr:nyst-abs-sine {level=2}
$|\sin t|$ fonksiyonunun periyodu $2\pi$'dir ve bir periyot üzerindeki integrali 4'tür.

1. $N$ çift sayı ise $T_N |\sin t| = \frac{4\pi}{N} \cot \frac{\pi}{N}$, $N$ tek sayı ise bu değerin $\frac{2\pi}{N} \cot \frac{\pi}{2N}$ olduğunu gösterin.
2. Büyük $N$ için hatayı, çift sayı ve tek sayı olan $N$'ler için, $N^{-4}$ mertebesindeki terimler dışında bulun. Tek sayı olan bir $N$ neden $2N$ kadar iyidir?
3. Hata neden yalnızca $N^{-2}$ gibi azalır? Aynı sayıda düğümü olan ve hatası $N$'nin her kuvvetinden daha hızlı azalan bir kural betimleyin.
:::

::: exercise exr:nyst-shift {level=2}
$Q, a_1, a_2, \dots$, bir yük bulutunun $z_0$ merkezine göre katsayıları, $b_1, b_2, \dots$ ise 0'a göre katsayıları olsun.

1. $b_1$ ve $b_2$'yi tanımdan hesaplayın ve @eq:nyst-shift ile karşılaştırın.
2. $a_1$'in ancak ve ancak $Q = 0$ ise bütün merkezler için aynı olduğunu gösterin.
3. $Q \ne 0$ olsun. Hangi merkez için $a_1 = 0$'dır? Onu @exr:nyst-three-charges alıştırmasının yükleri için bulun ve $z = 4$'teki potansiyeli bu merkezden, yalnızca $Q \log$ terimiyle hesaplayın.
:::

::: exercise exr:nyst-far-lists {level=2}
Kareler ağacının, her kenarında $2^l$ kare olan $l \ge 2$ düzeyini düşünün. $m = 2^{l-1}$, her kenardaki ebeveynlerin sayısı olsun.

1. Bir karenin uzak listesindeki karelerin sayısını bulun. Cevap, ebeveynin yerine ve karenin ebeveyn içindeki yerine bağlıdır. Ne zaman 27'dir?
2. $l$ düzeyinin bütün uzak listelerinde birlikte $12 (m - 1)(9m - 5)$ eleman olduğunu gösterin.
3. $l = 2, \dots, L$ için sayıları toplayın ve @ex:nyst-fast örneğinin tablosuyla karşılaştırın.
:::

::: exercise exr:nyst-step-collocation {level=2}
$[0, 1]$ üzerinde $u(t) = 1 + \int_0^t u(s) \, ds$ için @ex:nyst-step örneğinin yöntemini alın. $h = \frac1m$ olsun, $c_i$, $u_m$'nin $i$ numaralı aralıktaki değeri olsun ve $\rho = \frac{1 + h/2}{1 - h/2}$ olsun.

1. $\hat u_m(ih) = \rho^i$ ve $c_i = \frac{\rho^{i-1}}{1 - h/2}$ olduğunu gösterin.
2. $h \le 1$ için $0 \le \log \rho - h \le \frac{h^3}{9}$ olduğunu gösterin. Buradan, $\hat u_m$'nin aralıkların uçlarındaki hatalarının ve $u_m$'nin orta noktalardaki hatalarının $O(h^2)$ olduğu sonucunu çıkarın.
3. İki hatanın $t = 1$'deki ve $t = 1$ yakınındaki baş terimlerini bulun ve @ex:nyst-step örneğinin tablosuyla karşılaştırın.
:::

::: exercise exr:nyst-subtract {level=2}
$u_N$, kapalı bir eğrinin içindeki bir noktada, $\varphi$'nin çift tabaka potansiyeli için $N$ eşit adımlı toplam olsun. $\hat u_N$, @eq:nyst-subtract içinde $\varphi(\zeta_0)$ sabiti çıkarıldıktan sonraki toplam olsun. $e_N$, düz toplamın 1 yoğunluğu için hatası olsun.

1. $\hat u_N = u_N - \varphi(\zeta_0) \, e_N$ olduğunu gösterin.
2. $\Gamma$ birim çember olsun. $e_N = -\operatorname{Re} \frac{z^N}{1 - z^N}$ olduğunu gösterin.
3. Birim çember üzerinde $\varphi(e^{it}) = \cos t$ olsun, $\zeta_0 = 1$ ve $z = x \in (0, 1)$ olsun. $u_N$ ve $\hat u_N$'nin hatalarını hesaplayın. Çıkarma hatayı hangi çarpanla küçültür? Çarpan $N$'ye nasıl bağlıdır?
:::

::: exercise exr:nyst-richardson {level=3}
$k$ ve $g$, @thm:nyst-rates teoreminin 2. maddesindeki gibi olsun ve $u_n$, $n$ adımlı yamuk kuralıyla bulunan çözüm olsun.

1. $r_n = \frac13 (4u_{2n} - u_n)$'nin, $h = \frac{b - a}{n}$ ile, $\lVert r_n - u \rVert \le Ch^4$ eşitsizliğini sağladığını gösterin.
2. $\frac13 (u_{2n} - u_n)$'nin, $O(h^4)$ dışında, $u - u_{2n}$ olduğunu gösterin. Demek ki bir program hatasını çözüm olmadan kestirebilir.
3. $k$ ve $g$'nin 6. mertebeye kadar sürekli türevleri olsun. $n$'ye bağlı olmayan $v_1$ ve $v_2$ fonksiyonlarıyla $u_n = u + h^2 v_1 + h^4 v_2 + O(h^6)$ olduğunu gösterin. Aşağıdaki Euler-Maclaurin formülünü verilmiş kabul edin. $r_n$ ve $r_{2n}$'nin hangi bileşiminin hatası $O(h^6)$'dır?
4. Üç maddeyi de @sec:nyst-opening kısmının denklemi için bir programla test edin.

Formül, $f \in C^6[a, b]$ için yamuk kuralı eksi integralin şu olduğunu söyler:
$$ \frac{h^2}{12} \big( f'(b) - f'(a) \big) - \frac{h^4}{720} \big( f'''(b) - f'''(a) \big) + O(h^6) . $$
C1 onu ispatlar (@thm:qdr-euler-maclaurin).
:::

::: exercise exr:nyst-graded {level=3}
$0 < \beta < 1$ olsun ve $u \in C[0, 1]$'in $(0, 1]$ üzerinde, $|u(t) - u(0)| \le C t^\beta$ ve $|u''(t)| \le C t^{\beta - 2}$ olacak biçimde, iki sürekli türevi olsun. $r \ge 1$ ile @eq:nyst-graded ağını, $t_i = \big( \frac im \big)^r$'yi, alın.

1. Birinci aralıkta $|\Pi_m u - u| \le 2C m^{-r\beta}$ olduğunu gösterin.
2. $i \ge 2$ numaralı aralıkta şunu gösterin:
$$ |\Pi_m u - u| \le C' m^{-2} \Big( \frac im \Big)^{r\beta - 2} , \qquad C' = \frac C8 \, r^2 \, 2^{r(2 - \beta)} . $$
3. $r \ge \frac2\beta$ için $\lVert \Pi_m u - u \rVert = O(m^{-2})$, $r < \frac2\beta$ için $O(m^{-r\beta})$ olduğu sonucunu çıkarın.
4. $u(t) = e^t \operatorname{erfc} \sqrt t$'nin varsayımları $\beta = \frac12$ ile sağladığını gösterin. Bundan @ex:nyst-graded örneği için ne çıkar?
:::

::: exercise exr:nyst-bounded-inverses {level=3}
$K_n$, bir Banach uzayı üzerinde, her $u$ için $K_n u \to Ku$ olan topluca kompakt operatörler olsun.

1. Sonsuz çoklukta $n$ için $I - K_n$ operatörünün birebir örten ve $\lVert (I - K_n)^{-1} \rVert \le C$ olduğu bir $C$ sayısının bulunduğunu varsayın. $I - K$'nin birebir örten olduğunu gösterin.
2. 1, $K$'nin bir özdeğeri olsun. $I - K_n$ birebir örten değilse $\lVert (I - K_n)^{-1} \rVert = \infty$ yazarız. Bu normların sonsuza gittiğini gösterin.
3. $[0, 1]$ üzerinde $k(x, y) = \frac{\pi^2}{4} \min(x, y)$ olsun. $\sin \frac{\pi x}{2}$'nin, $K$'nin 1 özdeğerine ait bir özfonksiyonu olduğunu gösterin. $h = \frac1n$ uzunluğunda $n$ adımlı yamuk kuralı için, bu fonksiyonun düğümlerdeki değerlerinin, $A$ matrisinin $\mu_n = \big( \frac{y}{\sin y} \big)^2$, $y = \frac{\pi h}{4}$, özdeğerine ait bir özvektörü olduğunu gösterin. Normlar en az ne kadar hızlı büyümelidir?
:::

::: exercise exr:nyst-eigenvalue {level=3}
$K_n$, karmaşık bir $X$ Banach uzayı üzerinde, her $v$ için $K_n v \to Kv$ olan topluca kompakt operatörler olsun. $\mu \ne 0$, $K$'nin, $\ker(\mu - K) = \operatorname{span}\{u\}$ ve $u \notin (\mu - K)X$ olan bir özdeğeri olsun. $\ell$, $\ell(u) = 1$ olan sınırlı bir doğrusal fonksiyonel olsun. $X \times \mathbb{C}$ üzerinde şöyle tanımlayın:
$$ \mathcal{A}(v, s) = \big( \mu v - Kv + su , \; \ell(v) \big) , \qquad \mathcal{A}_n(z)(v, s) = \big( zv - K_n v + su , \; \ell(v) \big) . $$

1. $\mathcal{A}$'nın birebir örten olduğunu gösterin.
2. Öyle $r > 0$, $n_0$ ve $C$ olduğunu gösterin ki her $n \ge n_0$ ve $|z - \mu| \le r$ olan her $z$ için $\mathcal{A}_n(z)$ birebir örten ve tersinin normu en çok $C$ olsun.
3. $\mathcal{A}_n(z)(v_n, s_n) = (0, 1)$ olsun. $z$'nin ancak ve ancak $s_n(z) = 0$ ise $K_n$'nin bir özdeğeri olduğunu gösterin. $|s_n(z) - (\mu - z)| \le C \, \lVert K_n u - Ku \rVert$ olduğunu gösterin.
4. Buradan, büyük $n$ için $K_n$ operatörünün $|\mu_n - \mu| < r$ olan tam olarak bir $\mu_n$ özdeğeri olduğu ve $|\mu_n - \mu| \le C \lVert K_n u - Ku \rVert$ olduğu sonucunu çıkarın.
5. $[0, 1]$ üzerindeki $\min(x, y)$ çekirdeği, onun $\frac{4}{\pi^2}$ özdeğeri ve yamuk kuralı ile karşılaştırın.
:::

::: exercise exr:nyst-two-discs {level=4}
Yarıçapı 1 olan iki diskin merkezleri $c_1 = (-1 - \frac\delta2, 0)$ ve $c_2 = (1 + \frac\delta2, 0)$'dır. Aralarındaki boşluğun genişliği, $0 < \delta \le 1$ olmak üzere, $\delta$'dır. $\Gamma_1$ ve $\Gamma_2$ onların çemberleri, $\Gamma = \Gamma_1 \cup \Gamma_2$ ve $\Omega'$, iki kapalı diskin de dışındaki noktaların kümesi olsun. $\Omega'$'da, $\Gamma$ üzerinde $u = f$ olan sınırlı harmonik $u$ fonksiyonunu şu biçimde arıyoruz:
$$ u = D\varphi + \int_\Gamma \varphi \, ds + \Big( \int_{\Gamma_1} \varphi \, ds - \int_{\Gamma_2} \varphi \, ds \Big) \log \frac{|x - c_1|}{|x - c_2|} . $$

1. $\Gamma$ üzerinde $\varphi$ için denklemi yazın ve her $f \in C(\Gamma)$ için tam olarak bir $\varphi \in C(\Gamma)$ çözümü olduğunu gösterin.
2. Her çember üzerinde parametre olarak açıyı kullanın. Çekirdekleri bulun ve açı için, içinde holomorf oldukları bir şerit bulun. Genişliği $\delta$'ya nasıl bağlıdır?
3. $f$'nin iki çember üzerinde de bu şeritte, sınırı $F$ olan holomorf bir fonksiyona genişlediğini varsayın. $\Lambda \ge 1$, denklemin ters operatörünün normu için bir sınır olsun. $\varphi$'de en çok $\varepsilon F$ hata için her çember üzerinde kaç düğüm yeterlidir?
4. Bir program yazın ve cevabınızı birkaç $\delta$ değeri için test edin. Boşluğa yakın olmayan $(0, 2)$ noktasında $u$'nun hatası ne kadardır? $\delta = 10^{-6}$ için yöntemde neyi değiştirirdiniz?

Madde 3 ve 4'ün birden çok iyi cevabı vardır.
:::

::: exercise exr:nyst-fast-ellipse {level=3 compute=true}
$\sum_j \frac{m_j}{z_i - z_j}$ toplamlarını hızlı çokkutup yöntemiyle istiyoruz.

1. @lem:nyst-translations lemmasının 2. maddesindeki durumda, $|z| \le R$ için $\sum_j q_j \log(z - z_j) - \sum_{l \le p} b_l z^l$'nin türevinin mutlak değerinin en çok $\frac{2A c^{-p}}{(c - 1)R}$ olduğunu gösterin. Buradan, $R$ en küçük karelerin yarıçapı ve $A = \sum_j |m_j|$ olmak üzere, yöntemin bu toplamlar için hatalarının en çok $\frac{2A c^{-p}}{(c - 1)R}$ olduğu sonucunu çıkarın.
2. @sec:layr-opening kısmının Dirichlet problemini elips üzerinde $N = 10\,000$ düğümle çözün. GMRES'i kullanın ve matrisle her çarpımı hızlı yöntemle hesaplayın. $(.5, .3)$ ve $(1.9, 0)$'daki hataları, adım sayısını ve birkaç $L$ değeri için süreyi bulun.
3. Program $p = 20$ ve $p = 30$ ile hangi hataya ulaşır? Madde 1'in sınırıyla karşılaştırın.
:::

::: exercise exr:nyst-lean-unit {level=2 lean=true}
$R$ tam bir normlu halka olsun ve $a, b \in R$, $\lVert ab - 1 \rVert < 1$ ve $\lVert ba - 1 \rVert < 1$ koşullarını sağlasın. Lean'de $a$'nın tersinir olduğunu ispatlayın. `isUnit_one_sub_of_norm_lt_one`'ı kullanın. Sonra @thm:nyst-anselone teoreminin ispatındaki gibi $a = I - K_n$ ve $b = I + LK_n$ alın ve $\lVert ab - I \rVert$ ile $\lVert ba - I \rVert$'nin 0'a yakınsadığını gösterin. O ispat, $ab$ çarpımının yerine Fredholm alternatifini kullanınca ne kazanır?
:::

## Konuşalım

1. Nyström operatörleri normda yakınsamaz, ama çözümler yine de yakınsar. Operatörlerin hangi özelliği normda yakınsamanın yerini alır? Aynı fikri, her noktada yakınsamanın kompakt bir küme üzerinde düzgün yakınsamaya dönüştüğü, analizin başka bir yerinde bulabilir misiniz?
2. Bir meslektaşınızdan Dirichlet problemi için bir program alıyorsunuz ve probleminizin kesin çözümünü bilmiyorsunuz. Çözümü bilinen hangi testler ve iki çalıştırmanın hangi karşılaştırmaları, sonuçların on doğru basamağı olduğuna sizi ikna ederdi?
3. Hızlı çokkutup yöntemi çekirdek için bir formül gerektirir, bir yok etme ise yalnızca değerlerini gerektirir. Ölçümlerden gelen bir matrisin formülü yoktur. Bu matrisin hızlı çarpılamayacağına karar vermeden önce onda ne arardınız?
