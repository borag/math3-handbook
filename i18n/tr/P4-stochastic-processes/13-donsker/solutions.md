---
title: "Çözümler"
source: content/P4-stochastic-processes/13-donsker/solutions.md
source_hash: "693dab94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dnsk-opening
1. Eğim $\sqrt n \, \xi_k / \sigma$'dır. Tipik bir eğim $\sqrt n$ gibi büyür.
2. @thm:brown-walk-reflection gereğince $\mathbb{P}(S_4 \ge 2) + \mathbb{P}(S_4 > 2) = \frac{5}{16} + \frac{1}{16} = 0.375$'tir. Bu, limitten büyüktür.
3. Güçlü yasa gereğince, hemen hemen kesin olarak, $m > 0$ için $+\infty$'a, $m < 0$ için $-\infty$'a, $m t \sqrt n$ gibi ıraksar.
:::

::: answer chk:dnsk-space
1. Evet: kapalı $\{x(t) \le 1\}$ kümelerinin bir kesişimidir. Demek ki bu $F$ kümesi için $\limsup_n \mathbb{P}(X_n \in F) \le \mathbb{P}(X \in F)$ olur.
2. Evet, @ex:dnsk-functionals örneğinin 1. maddesi gereğince.
3. Örneğin $x(t) = \sin(2 \pi t)$. Üç sıfırı vardır ve ona yakın yolların işareti, bu sıfırlardan uzakta onunkiyle aynıdır.
:::

::: answer chk:dnsk-tightness
1. Çadırlar için ikinci koşul sağlanmaz, çünkü $n \ge \frac1\delta$ için $\omega_{x_n}(\delta) = 1$'dir. Sabit yollar için birincisi sağlanmaz.
2. Hayır. $n \ge 5$ ve $n \delta \ge \pi$ için $[0, 1]$ aralığı, $\sin(nt)$'nin aralarındaki uzaklık en çok $\delta$ olan bir maksimumunu ve bir minimumunu içerir. Demek ki $\omega_{X_n}(\delta) = 2 \lvert Z \rvert$'dir ve $\mathbb{P}(2 \lvert Z \rvert \ge \varepsilon)$, $\delta$'ya bağlı değildir.
3. Evet. Yolların kompakt bir $K$ kümesi sınırlıdır, dolayısıyla bir $a$ için $K$ üzerinde $\max_t \lvert x(t) \rvert \le a$ olur.
:::

::: answer chk:dnsk-donsker
1. Son adım. $o(L^{-2})$ olan bir sınır yerine $L^{-2}$ sınırıyla sağ tarafta yalnızca $\frac{36}{\varepsilon^2}$ elde ederiz ve bu $0$'a yakınsamaz.
2. Limit $B_1 - 2 B_{1/2} = (B_1 - B_{1/2}) - B_{1/2}$'dir. Bu, dağılımı $N(0, \frac12)$ olan iki bağımsız değişkenin bir toplamıdır, dolayısıyla dağılım $N(0, 1)$'dir.
3. Bir Brown hareketine, çünkü $\xi_k - m$ adımlarının ortalaması $0$, varyansı $1$'dir.
:::

::: answer chk:dnsk-uses
1. Limit $\mathbb{P}(\max_{t \le 1} \lvert B_t \rvert \ge 1)$'dir. $\max_t \lvert x(t) \rvert$ fonksiyoneli süreklidir. $B$ altındaki dağılımının $1$'de atomu yoktur, çünkü $\max B$ ve $\min B$'nin yoğunlukları vardır.
2. $u_0 = 1$, $u_2 = \frac12$ ve $u_4 = \frac38$'dir. Olasılıklar $\frac38, \frac14, \frac38$'dir.
3. Arksinüs yasasının simetrisi gereğince limit, $\frac1{10}$'daki değerdir, yani $0.2048$'dir.
:::

::: answer chk:dnsk-skorokhod
1. $1$ olasılıkla $(U, V) = (-1, 3)$'tür.
2. $\mathbb{E}[\tau] = \frac12$'dir, yani varyanstır. $\frac12$ olasılıkla düzeyler $(0, 0)$'dır ve $\tau = 0$'dır. Değilse düzeyler $(-1, 1)$'dir ve ortalama çıkış zamanı $1$'dir.
3. $\tau_k$ toplamları için güçlü yasa ona ihtiyaç duyar. $\mathbb{E}[\tau] = \infty$ ise hemen hemen kesin olarak $\frac{\tau_k}{k} \to \infty$ olur ve yürüyüş $B_k$'nin yakınında değildir.
:::

::: answer chk:dnsk-lil
1. $1$ ve $\infty$'dur, çünkü $\psi(n) / \sqrt n \to \infty$ olur.
2. İddia, bütün büyük $n$'ler hakkında birdendir. Olasılıkta yakınsaklık, hemen hemen kesin olarak, sonsuz sayıda $n$ için $\tau_n$'nin $n$'den uzak olmasına izin verir.
3. Hayır. O, her bir $\widetilde{W}_n$'nin kendi başına dağılımı hakkında bir önermedir. Bu teoremin olayı ise bütün $n$'lere birlikte bağlıdır.
:::

## Alıştırmalar

::: solution exr:dnsk-separable
$x \in C[0, 1]$ ve $\varepsilon > 0$ olsun. $\omega_x(\frac1n) \le \varepsilon$ olan bir $n$ ve $\lvert q_k - x(\frac kn) \rvert \le \varepsilon$ olan rasyonel $q_k$'ler seçin. $p$, $p(\frac kn) = q_k$ olan çokgen olsun. $t \in [\frac{k-1}{n}, \frac kn]$ için hem $q_{k-1}$'in hem $q_k$'nin $x(t)$'den farkı en çok $2 \varepsilon$'dur ve $p(t)$ bunların arasındadır. Demek ki $\lVert p - x \rVert_\infty \le 2 \varepsilon$ olur. Böyle çokgenlerden sayılabilir çoklukta vardır.
:::

::: solution exr:dnsk-continuous
1. @ex:dnsk-functionals gereğince her yolda. Demek ki $B$ böyle bir yoldur.
2. Ancak ve ancak $\max x \ne 1$ ise $x$'te süreklidir. $\max x = 1$ ise $x - \frac1n$ için değer $0$, $x$ için $1$'dir. $\max B$'nin dağılımı $\lvert B_1 \rvert$'in dağılımı olduğundan $\mathbb{P}(\max B = 1) = 0$'dır.
3. $x$'in $[\frac12, 1]$'de sıfırı olmadığını ya da orada bir pozitif ve bir negatif değer aldığını varsayın. O zaman $x$'e yakın bütün yollar için de aynısı geçerlidir ve $h$, $x$'te süreklidir. Öteki durumda $x$'in bir sıfırı ve yalnız bir işareti vardır ve $x \pm \frac1n$ yollarından birinin sıfırı yoktur. Bu durum, $[\frac12, 1]$ üzerinde $\min x = 0$ ya da $\max x = 0$ olmasını gerektirir. $B$ için bunun olasılığı, @prop:dnsk-arcsine ispatındaki gibi, $0$'dır.
:::

::: solution exr:dnsk-minimum
Ortalama $0$, varyans $\frac{(2 \sqrt 3)^2}{12} = 1$'dir. $-S$ aynı türden bir yürüyüştür ve $\min S_k = -\max(-S_k)$'dir. @prop:dnsk-maximum gereğince limitler $2 \Phi(1) - 1 = 0.6827$ ve $2 (1 - \Phi(2)) = 0.0455$'tir.
:::

::: solution exr:dnsk-converse
1. $\mathbb{R}$ üzerinde $X_n(0) \Rightarrow X(0)$ olur, dolayısıyla başlangıç değerleri sıkıdır. Sabit tutulan $\delta$ için $x \mapsto \omega_x(\delta)$ dönüşümü süreklidir, dolayısıyla $\omega_{X_n}(\delta) \Rightarrow \omega_X(\delta)$ ve
$$ \limsup_{n \to \infty} \mathbb{P}(\omega_{X_n}(\delta) \ge \varepsilon) \le \mathbb{P}(\omega_X(\delta) \ge \varepsilon) . $$
$X$'in yolları sürekli olduğundan sağ taraf $\delta \to 0$ iken $0$'a yakınsar. @thm:dnsk-tightness teoremini kullanın.
2. Sabit tutulan anlar için $\mathbb{P}(X_n(t_i) \ne 0 \text{ şunlardan en az biri için: } i \le m) \le \frac{2m}{n} \to 0$ olur, dolayısıyla sonlu boyutlu dağılımlar $0$ yolununkilere yakınsar. $n \ge 2$ için $T \pm \frac1n$ anlarından biri $[0, 1]$'dedir ve orada $X_n$, $0$'dır, oysa $X_n(T) = 1$'dir. Demek ki $n \ge \max(2, \frac1\delta)$ için $\omega_{X_n}(\delta) = 1$'dir ve dizi sıkı değildir.
:::

::: solution exr:dnsk-half
1. Olay $\{\widetilde{W}_{2n}(\frac12) > 0, \, \widetilde{W}_{2n}(1) > 0\}$'dır. Limit dağılımın bir yoğunluğu vardır, dolayısıyla olasılık $\mathbb{P}(X > 0, \, X + Y > 0)$'a yakınsar; burada $X = B_{1/2}$ ve $Y = B_1 - B_{1/2}$ bağımsızdır ve dağılımları $N(0, \frac12)$'dir. $(X, Y)$'nin dağılımı dönmeler altında değişmezdir. İki koşul, açısı $135$ derece olan bir dilimi betimler, dolayısıyla olasılık $\frac{135}{360} = \frac38$'dir.
2. Sol taraf $\frac1n \sum_{k=1}^n \widetilde{W}_n(\frac kn)^2$'dir. $\eta_n = \max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n)$ ile, bunun $\int_0^1 \widetilde{W}_n(t)^2 \, dt$'den farkı en çok $2 \eta_n \max_t \lvert \widetilde{W}_n(t) \rvert$'dir. Bu, olasılıkta $0$'a yakınsar, çünkü $\eta_n$ olasılıkta $0$'a yakınsar ve maksimum dağılımda yakınsar. $\int_0^1 x(t)^2 \, dt$ fonksiyoneli süreklidir, dolayısıyla @cor:dnsk-functionals ve Slutsky lemması iddiayı verir. Limitin ortalaması $\int_0^1 t \, dt = \frac12$'dir.
:::

::: solution exr:dnsk-etemadi
1. $A_k$, $k$'nin $\lvert S_k \rvert \ge 3 \lambda$ olan ilk indis olması olayı olsun. $A_k \cap \{\lvert S_n \rvert < \lambda\}$ üzerinde $\lvert S_n - S_k \rvert > 2 \lambda$ olur ve bu olay $A_k$'den bağımsızdır. Demek ki
$$ \begin{aligned} \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 3 \lambda\big) &\le \mathbb{P}(\lvert S_n \rvert \ge \lambda) + \sum_{k=1}^n \mathbb{P}(A_k) \, \mathbb{P}(\lvert S_n - S_k \rvert > 2 \lambda) \\ &\le \mathbb{P}(\lvert S_n \rvert \ge \lambda) + \max_{k \le n} \mathbb{P}(\lvert S_n - S_k \rvert > 2 \lambda) . \end{aligned} $$
$\lvert S_n - S_k \rvert > 2 \lambda$ ise $\lvert S_n \rvert \ge \lambda$ ya da $\lvert S_k \rvert \ge \lambda$ olur. Demek ki son terim en çok $2 \max_k \mathbb{P}(\lvert S_k \rvert \ge \lambda)$'dır.
2. $\lambda = \frac13 L \sqrt n$ olsun. Merkezî limit teoremi gereğince, $k \ge k_0$ için $\mathbb{P}(\lvert S_k \rvert \ge \frac L3 \sqrt k) \le \mathbb{P}(\lvert Z \rvert \ge \frac L3) + L^{-3}$ olan, $L$'ye bağlı bir $k_0$ vardır. $k_0 \le k \le n$ için aynı sınır $\mathbb{P}(\lvert S_k \rvert \ge \lambda)$ için de geçerlidir. $k < k_0$ için Chebyshev eşitsizliği $\frac{9 k_0}{L^2 n}$ verir ve bu $n \to \infty$ iken $0$'a yakınsar. Demek ki $\mathbb{P}(\max_k \lvert S_k \rvert \ge L \sqrt n)$'nin üst limiti en çok $3 \, \mathbb{P}(\lvert Z \rvert \ge \frac L3) + 3 L^{-3}$'tür. $L^2$ ile çarpın ve $L \to \infty$ alın.
:::

::: solution exr:dnsk-joint
$C[0, 1]$'den $\mathbb{R}^2$'ye $x \mapsto (\max x, x(1))$ dönüşümü süreklidir. Demek ki $(M_n, S_n) / \sqrt n \Rightarrow (\max_{t \le 1} B_t, B_1)$ olur. Limitin @cor:ctm-maximum gereğince bir yoğunluğu vardır, dolayısıyla $\{m \ge 1, \, x \le 0\}$ kümesinin sınırının olasılığı $0$'dır. Bu sonucun 1. maddesi, $a = 1$ ve $x = 0$ ile, $\mathbb{P}(B_1 \ge 2) = 0.0228$ limitini verir.
:::

::: solution exr:dnsk-uniform-embedding
1. Burada $c = \int_0^1 \frac v2 \, dv = \frac14$'tür. Yoğunluk $[-1, 0] \times [0, 1]$ üzerinde $4 (v - u) \cdot \frac12 \cdot \frac12 = v - u$'dur. İntegrali $\int_0^1 v \, dv + \int_0^1 r \, dr = 1$'dir.
2. $V$'nin yoğunluğu $v + \frac12$'dir. Demek ki $\mathbb{P}(V > \frac12) = \frac14 + \frac38 = \frac58$'dir. Yol uzak bir düzeye yakın bir düzeyden daha seyrek ulaşır, dolayısıyla uzak düzeyler daha sık önerilmelidir.
3. $(U, V) \subseteq (-1, 1)$'dir, dolayısıyla yol ondan en geç $(-1, 1)$'den çıktığı anda çıkar. $\mathbb{E}[\tau]$, $\frac13$ olan varyanstır.
:::

::: solution exr:dnsk-last-zero
1. Ancak ve ancak $2m$ kenarın hepsi eksenin üstündeyse bütün $j \le 2m$ için $S_j \ge 0$ olur. $k = n = m$ ile @eq:dnsk-discrete-arcsine gereğince bunun olasılığı $u_{2m} u_0 = u_{2m}$'dir. Ancak ve ancak $S_1 = 1$ ise ve ilk adımdan sonraki yürüyüş $2m - 1$ adımda başlangıcının altına inmezse $S_1, \ldots, S_{2m}$'nin hepsi pozitiftir. $2m - 1$ adımdan sonra başlangıca uzaklığı tek sayıdır. Demek ki negatif değilse en az $1$'dir ve $2m$ numaralı adım onu negatif yapamaz. Buradan olasılık $\frac12 u_{2m}$'dir. Simetri gereğince hiç sıfır olmamasının olasılığı $u_{2m}$'dir.
2. $S_{2k} = 0$ ise ve $2k$'den sonraki yürüyüşün $2n - 2k$ adımda sıfırı yoksa son sıfır $2k$'dedir. İki olay bağımsızdır.
:::

::: solution exr:dnsk-bounded-steps
1. $r$ bir doğal sayı olmak üzere $\delta = \frac1r$ alın. Bu yeter, çünkü $\omega_x(\delta)$, $\delta$'ya göre artandır. @eq:dnsk-block-bound eşitsizliğini uzunluğu $\frac1r$ olan $r$ blokla kullanın:
$$ \mathbb{P}(\omega_{X_n}(\delta) \ge \varepsilon) \le \frac1\delta \sup_s \mathbb{P}\big(\max_{s \le t \le s + \delta} \lvert X_n(t) - X_n(s) \rvert \ge \tfrac\varepsilon3\big) . $$
Demek ki dağılımların düzgün küçük bir modülü vardır ve @thm:dnsk-tightness uygulanır.
2. *Sıkılık.* $n \ge \frac1\delta$ ve $i = \lfloor ns \rfloor$ olsun. $[s, s + \delta]$ bloğu, $i$'den sonraki $m = \lceil n \delta \rceil + 1 \le 3 n \delta$ adımın zamanı içindedir. Demek ki blok üzerindeki maksimum en çok $\frac{2}{\sqrt n} \max_{j \le m} \lvert S_{i+j} - S_i \rvert$'dir. @lem:dnsk-maximal lemmasının 1. maddesinin ispatı yalnızca bağımsızlığı ve varyansları kullanır. $\mathbb{E}[\xi_k^4] \le c^2$ olduğundan $\mathbb{E}[(S_{i+m} - S_i)^4] \le c^2 m + 3 m^2$ olur. $\lambda = \frac14 \varepsilon \sqrt n$ ve $96 \delta \le \varepsilon^2$ için $\lambda^2 \ge 2m$'dir, dolayısıyla 1. maddedeki olasılık, bütün $s$'ler için, en çok şudur:
$$ 2 \, \mathbb{P}(\lvert S_{i+m} - S_i \rvert \ge \lambda) \le \frac{2 \cdot 256 \, (3 c^2 n \delta + 27 n^2 \delta^2)}{\varepsilon^4 n^2} $$
Bunun $n$'ye göre üst limiti, bir sabit çarpı $\delta^2 / \varepsilon^4$'tür ve bu, $\delta$'ya göre küçüktür.

   *Sonlu sayıda an.* @lem:dnsk-fdd ispatında merkezî limit teoreminin yerine Lindeberg-Feller teoremini (@thm:lind-lindeberg-feller) koyun. Koşulu sağlanır, çünkü adımlar sınırlıdır ve bir bloğun varyansı sonsuza ıraksar. En büyük adımın $\sqrt n$'ye oranı en çok $c / \sqrt n$'dir. Şimdi @prop:dnsk-fdd-tight önermesini kullanın.
:::

::: solution exr:dnsk-exponential-ks
1. $(T_1, \ldots, T_{n+1})$'in yoğunluğu $0 < t_1 < \cdots < t_{n+1}$ için $e^{-t_{n+1}}$'dir. Verilen bir $T_{n+1} = s$ için öteki değişkenlere göre sabittir. Demek ki $T_{n+1} = s$ verildiğinde $(T_1, \ldots, T_n) / s$ vektörü $0 < u_1 < \cdots < u_n < 1$ üzerinde düzgün dağılımlıdır ve bu, sıra istatistiklerinin dağılımıdır. Bu dağılım $s$'ye bağlı değildir.
2. $D_n = \max_i \max\big(\frac in - U_{(i)}, \, U_{(i)} - \frac{i-1}{n}\big)$'dir. Ayrıca $0 \le \frac in - \frac{i}{n+1} = \frac{i}{n(n+1)} \le \frac{1}{n+1}$ ve $0 \le \frac{i}{n+1} - \frac{i-1}{n} = \frac{n+1-i}{n(n+1)} \le \frac{1}{n+1}$ olur. Demek ki içteki her maksimumun $\lvert U_{(i)} - \frac{i}{n+1} \rvert$'den farkı en çok $\frac{1}{n+1}$'dir.
3. $S_i = T_i - i$ olsun. Bu, adımları $E_i - 1$ olan bir yürüyüştür. $\widetilde{W}_{n+1}$ onun çokgeni olsun. O zaman
$$ \sqrt{n+1} \, \Big(\frac{T_i}{T_{n+1}} - \frac{i}{n+1}\Big) = \frac{n+1}{T_{n+1}} \Big( \widetilde{W}_{n+1}\big(\tfrac{i}{n+1}\big) - \tfrac{i}{n+1} \widetilde{W}_{n+1}(1) \Big) . $$
$x \mapsto \max_t \lvert x(t) - t x(1) \rvert$ fonksiyoneli süreklidir ve bir çokgen için maksimum bir köşededir. Çarpan hemen hemen kesin olarak $1$'e yakınsar. @thm:dnsk-donsker ve Slutsky lemması gereğince mutlak değerlerin $i$ üzerinden maksimumu dağılımda $\max_t \lvert B_t - t B_1 \rvert$'e yakınsar. 2. madde gereğince aynısı $\sqrt n \, D_n$ için de geçerlidir.
:::

::: solution exr:dnsk-embedding-rate
1. $u < 0 < v$ düzeylerini sabit tutalım. $B_t^4 - 6 t B_t^2 + 3 t^2$ süreci bir martingaldir (@exr:ctm-second-moment). Onu $\rho = \tau \wedge T$'de durdurun. $a = \mathbb{E}[\rho^2]$ ve $b = \mathbb{E}[B_\rho^4]$ ile $3a \le b + 3a = 6 \, \mathbb{E}[\rho B_\rho^2] \le 6 \sqrt{ab}$ elde ederiz, dolayısıyla $a \le 4b$ olur. $T \to \infty$ alın: $a$ artarak $\mathbb{E}[\tau^2]$'ye yakınsar ve $B_\rho$ sınırlı olduğundan $b \to \mathbb{E}[B_\tau^4]$ olur. $u = v = 0$ için iki taraf da $0$'dır. Düzeyler üzerinden ortalama iddiayı verir.
2. $D = 4 \, \mathbb{E}[\xi_1^4]$ olsun, böylece $\operatorname{Var}(\tau_n) \le nD$ ve $\mathbb{E}[\tau_n] = n$ olur. $\frac{D}{K^2} \le \frac\eta2$ olan bir $K$ seçin. O zaman, $\frac\eta2$ olasılık dışında, $\lvert \tau_n - n \rvert \le K \sqrt n$ olur. Bu durumda $\lvert B_{\tau_n} - B_n \rvert$ en çok, $\lvert B_r - B_n \rvert$'nin, $\lvert r - n \rvert \le K \sqrt n$ olan $r \ge 0$ anları üzerinden maksimumudur. $n$'den ileriye ve geriye doğru artımlar Brown hareketleri oluşturur. Demek ki maksimum $C n^{1/4}$'ü en çok $8 \, \mathbb{P}(B_1 \ge C / \sqrt K)$ olasılıkla aşar ve bu, büyük bir $C$ için en çok $\frac\eta2$'dir.
:::

::: solution exr:dnsk-limit-points
$a_n = S_n / (\sigma \psi(n))$ olsun. @thm:dnsk-hartman-wintner gereğince hemen hemen kesin olarak bütün limit noktaları $[-1, 1]$'dedir ve $\pm 1$ limit noktalarıdır. $\varepsilon > 0$ için $\sum_n \mathbb{P}(\lvert \xi_n \rvert > \varepsilon \sqrt n) \le \mathbb{E}[\xi_1^2] / \varepsilon^2 < \infty$ olur. Demek ki Borel-Cantelli lemması gereğince hemen hemen kesin olarak $\xi_n / \sqrt n \to 0$ olur. Buradan
$$ \lvert a_{n+1} - a_n \rvert \le \frac{\lvert \xi_{n+1} \rvert}{\sigma \psi(n+1)} + \lvert a_n \rvert \Big(1 - \frac{\psi(n)}{\psi(n+1)}\Big) \to 0 . $$
$-1 < c < 1$ olsun. Dizi sonsuz kez $c$'nin altında ve sonsuz kez $c$'nin üstündedir. Demek ki $c$'yi, $0$'a yakınsayan adımlarla, sonsuz kez geçer. Demek ki $c$ bir limit noktasıdır.
:::

::: solution exr:dnsk-donsker-paper
Bu bir okuma görevidir. Fonksiyonellerin sınıfına, varsaydığı momentlere ve sonlu sayıda andan yolun bütününe giden yola bakın. Bizim ispatımızda sonlu sayıda andaki merkezî limit teoremi ile bir bloğun maksimumu için olan sınır birbirinden ayrıdır. Makalede her birinin yerini bulmaya çalışın.
:::

::: solution exr:dnsk-strassen
1. $a_k = \lvert S_k - B_k \rvert$ olsun. @eq:dnsk-strong-approximation gereğince hemen hemen kesin olarak $a_k / \psi(k) \to 0$ olur. $\psi$ fonksiyonu artarak $\infty$'a ıraksar. $3 \le k_0 < n$ için
$$ \frac{1}{\psi(n)} \max_{k \le n} a_k \le \frac{1}{\psi(n)} \max_{k \le k_0} a_k + \sup_{k > k_0} \frac{a_k}{\psi(k)} . $$
$n \to \infty$, sonra $k_0 \to \infty$ alın.
2. Bu bir okuma görevidir. 1. madde, soruyu Brown hareketi için cevaplamanın yettiğini gösterir. Genellikle verilen cevap, $x(0) = 0$ ve $\int_0^1 x'(t)^2 \, dt \le 1$ olan mutlak sürekli $x$ yollarının kümesidir. Kontrol için $1$ anına bakın. Cauchy-Schwarz eşitsizliği gereğince bu yollar için $\lvert x(1) \rvert \le 1$'dir ve $\lvert c \rvert \le 1$ olan $x(t) = ct$ yolları $[-1, 1]$'in her değerine ulaşır.
:::

::: solution exr:dnsk-distance
Go testi $\pm 1$ adımları için maksimumun kesin dağılımını (@thm:brown-walk-reflection), $E - 1$ adımları için $4$ tohumuyla $20000$ çalıştırmayı kullanır.

| | $n = 10$ | $n = 100$ | $n = 1000$ |
| --- | --- | --- | --- |
| $\pm 1$ adımları | 0.2461 | 0.0796 | 0.0252 |
| $E - 1$ adımları | 0.247 | 0.081 | 0.024 |

Uzaklık $0.8 / \sqrt n$'ye yakındır. Ona $a = 0$'da ya da onun yakınında ulaşılır. Yürüyüşün maksimumu pozitif bir olasılıkla $0$'dır ve limit dağılımın atomu yoktur. $\pm 1$ adımları için bu olasılık $\mathbb{P}(S_n = 0) + \mathbb{P}(S_n = 1)$'dir ve bu, Stirling formülü gereğince asimptotik olarak $\sqrt{2 / (\pi n)}$'dir.
:::

::: solution exr:dnsk-lean
Mathlib iki yönü `isCompact_closure_of_isTightMeasureSet` ve `isTightMeasureSet_of_isCompact_closure` olarak ispatlar. İkincisi tam ve ayrılabilir bir metrik uzay gerektirir. Lean, $C[0, 1]$'in bu özelliklerini içe aktarılan modüllerden bulur.

```lean
import Mathlib.MeasureTheory.Measure.Prokhorov
import Mathlib.MeasureTheory.Constructions.BorelSpace.ContinuousMap
import Mathlib.Topology.ContinuousMap.Compact
open MeasureTheory

example [MeasurableSpace C(unitInterval, ℝ)] [BorelSpace C(unitInterval, ℝ)]
    (S : Set (ProbabilityMeasure C(unitInterval, ℝ))) :
    IsTightMeasureSet {((μ : ProbabilityMeasure C(unitInterval, ℝ)) :
      Measure C(unitInterval, ℝ)) | μ ∈ S} ↔ IsCompact (closure S) :=
  ⟨isCompact_closure_of_isTightMeasureSet, isTightMeasureSet_of_isCompact_closure⟩
```
:::

::: solution exr:dnsk-change-point
1. Her $x_i$'den ortalamayı çıkarırsak $S_k - \frac kn S_n$ değişmez. Demek ki ortalama $0$ olsun. $\hat\sigma$ yerine gerçek $\sigma$ ile istatistik, sürekli $h(x) = \max_t \lvert x(t) - t x(1) \rvert$ fonksiyoneli için $h(\widetilde{W}_n)$'dir, çünkü bir çokgenin maksimumu bir köşededir. Limiti @cor:dnsk-functionals verir. Güçlü yasa gereğince hemen hemen kesin olarak $\hat\sigma \to \sigma$ olur ve Slutsky lemması iddiayı verir.
2. Ortalama boşluk $213.4$ gün, standart sapma $312.7$ gündür. İstatistik, $k = 124$'te $R_{190} = 2.836$'dır. Bu boşluk, $10$ Mart $1890$ felaketiyle biter; bu, @ex:ppp-coal örneğindeki değişimin tarihidir. Limit dağılımı, @exr:dnsk-exponential-ks içindeki dağılımdır; dağılım fonksiyonu $K(a) = 1 - 2 \sum_{k \ge 1} (-1)^{k-1} e^{-2 k^2 a^2}$'dir. $2.1 \cdot 10^{-7}$ p-değerini verir. Demek ki boşlukların hepsinin dağılımı aynı değildir. Boşluklar $1890$'dan sonra uzar.
:::
