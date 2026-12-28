---
title: "Çözümler"
source: content/C5-data-analysis/02-linear-models/solutions.md
source_hash: "bbe69e32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:linm-opening
1. Galon başına $46.217 - 7.647 \cdot 4 = 15.63$ mil.
2. Artık vektörü sütun uzayına ortogonaldir ve birlerden oluşan sütun bu uzaydadır. Bu yüzden $\mathbf{1}^{\mathsf T} e = \sum_i e_i = 0$ olur.
3. Ağırlığın katsayısı, ağırlık artıp öteki öngörücüler sabit kaldığında uyumun değişimini ölçer. Ağırlık ile beygir gücünün korelasyonu 0.865'tir, bu yüzden beygir gücü modeldeyken ağırlığın etkisinin bir bölümü beygir gücüne geçer.
:::

::: answer chk:linm-computing
1. $X = U \Sigma V^{\mathsf T}$ ise $X^{\mathsf T} X = V \Sigma^2 V^{\mathsf T}$ olur ve bunun tekil değerleri $\sigma_i^2$'lerdir. Bu yüzden koşul sayısı $\sigma_1^2/\sigma_p^2 = \kappa_2(X)^2$'dir.
2. Burada $m = 1$ ve $v = 1$'dir, dolayısıyla $\kappa + 1/\kappa = 3$ ve $\kappa = (3 + \sqrt 5)/2 \approx 2.618$ olur.
3. Sabit terim değişir, çünkü ortalama ağırlıktaki uyuma dönüşür. Eğim ve artıklar değişmez, çünkü sütun uzayı aynıdır.
:::

::: answer chk:linm-basis
1. $3 + 1 + 4 = 8$.
2. Sabit taban fonksiyonlarının bir doğrusal bileşimidir, dolayısıyla uyum katsayılara doğrusal olarak bağlıdır. En küçük kareler için yalnızca $\beta$'ya göre doğrusallık önemlidir.
3. $B_{j,3}$ yalnızca $(t_j, t_{j+4})$ üzerinde sıfırdan farklıdır, yani $j = 2, 3, 4, 5$ olan B-spline'lar.
:::

::: answer chk:linm-categorical
1. Altı: sabit terim, $d_{\mathrm E}$, $d_{\mathrm J}$, $x$, $x d_{\mathrm E}$ ve $x d_{\mathrm J}$. Yedinci bir $d_{\mathrm{USA}}$ göstergesi ve çarpımı sütunları bağımlı yapardı, çünkü $d_{\mathrm{USA}} + d_{\mathrm E} + d_{\mathrm J} = \mathbf{1}$'dir ve $x$ ile çarptıktan sonra da aynısı geçerlidir.
2. Aynı ağırlıktaki bir Japon otomobili ile bir Amerikan otomobilini: Japon otomobilinin uyum değeri galon başına 2.327 mil daha yüksektir.
3. Birinci maddede kaydırma $x d_g$'yi $d_g$'nin bir katı kadar değiştirir ve $d_g$ sütun uzayındadır, dolayısıyla sütun uzayı ve uyum değişmez. İkinci maddede göstergeler yoktur, dolayısıyla $x d_g - c\, d_g$ eski sütun uzayının dışına çıkar.
:::

::: answer chk:linm-diagnostics
1. Bir eğri, artıkların uyum değerlerine karşı, aynı işaretin art arda geldiği sistemli bir bükülmesi olarak görünür. Eşit olmayan bir varyans, genişleyen ya da daralan bir artık şeridi, bir huni olarak görünür.
2. Cook uzaklığı artıkla ve şapka değeriyle birlikte büyür (@eq:ols-cook-formula). Öngörücülerin ortalamasına yakın bir otomobilin şapka değeri küçüktür, bu yüzden büyük bir artık bile uyumu az oynatır.
3. $e^{-0.35} - 1 = -0.295$'tir, dolayısıyla $y$ yaklaşık $\%29.5$ düşer.
:::

::: answer chk:linm-robust
1. $\rho_2(1) = 0.5$, $\rho_2(5) = 2 \cdot 5 - 2 = 8$ ve $\psi_2(5) = 2$.
2. Artıkların standart sapmasının kendisi aykırı değerler tarafından yukarı çekilir ve aykırı değerler o zaman kaybın kuadratik parçasının içine düşer. MAD'nin çöküş noktası $1/2$'ye yakındır, bu yüzden birkaç aykırı değer onu çok değiştirmez.
3. $\lvert r_i \rvert \le c$ olan noktalar, yani kaybın kuadratik parçasındakiler.
:::

::: answer chk:linm-quantile
1. $\rho_{0.9}(2) = 1.8$ ve $\rho_{0.9}(-2) = 0.2$.
2. $n\tau = 1.5$ tam sayı değildir, dolayısıyla tek minimum noktası $y_{(2)} = 2$'dir.
3. @eq:linm-quantile-count gereğince, alttaki $b$ sayısı için $b \le 25 \le b + 3$ olur. Demek ki $b$; 22, 23, 24 ya da 25'tir.
:::

## Çözümler

::: solution exr:linm-spline-dim
$K$ düğümlü $k$. dereceden bir spline'ın $k + 1 + K$ katsayısı vardır (@prop:linm-spline-dimension), dolayısıyla $3 + 1 + 5 = 9$. Taban $1, x, x^2, x^3, (x - \xi_1)_+^3, \ldots, (x - \xi_5)_+^3$'tür. Doğrusal bir spline'ın $1 + 1 + 5 = 7$ katsayısı vardır.
:::

::: solution exr:linm-huber-value
$\lvert r \rvert > 1.5$ için $\rho_c(r) = 1.5 \lvert r \rvert - 1.125$'tir. Bu yüzden değerler $4.875$, $0.5$, $0.125$ ve $3.375$'tir, toplamları $8.875$'tir. $\psi_c$'nin değerleri $-1.5$, $-1$, $0.5$ ve $1.5$, ağırlıklar $0.375$, $1$, $1$ ve $0.5$'tir. $w_i r_i = \psi_c(r_i)$ olduğuna dikkat edin.
:::

::: solution exr:linm-median-compute
Sıralı değerlerde $y_{(196)} = 22.5$ ve $y_{(197)} = 23.0$'dır. $n/2 = 196$ bir tam sayı olduğundan $[22.5, 23.0]$ içindeki her $q$, $\sum_i \lvert y_i - q \rvert$ toplamını minimize eder ve minimum 2557.4'tür. Olağan ortanca 22.75 bunlardan biridir. 23.45 ortalaması 2565.9 verir. $\tau = 0.1$ için $n\tau = 39.2$'dir, dolayısıyla minimum noktası $y_{(40)} = 14.0$'dır. 14.0'ın altında 33 değer, en çok 14.0 olan 52 değer vardır ve $33 \le 39.2 \le 52$'dir. 14'teki birçok eşit değer bu aralığı genişletir.
:::

::: solution exr:linm-centring
$T = n(1 + v + m^2)$ ve $D = n^2 v$ ile özdeğerler $\lambda_{1,2} = \frac12 \bigl( T \pm \sqrt{T^2 - 4D} \bigr)$'dir. Dolayısıyla
$$ \kappa_2(X) = \sqrt{\frac{\lambda_1}{\lambda_2}} = \frac{1 + v + m^2 + \sqrt{(1 + v + m^2)^2 - 4v}}{2\sqrt v} , $$
olur; bu, @eq:linm-centring ile aynı olan $\kappa^2 - \frac{1 + v + m^2}{\sqrt v} \kappa + 1 = 0$ denkleminin büyük köküdür. $\kappa \mapsto \kappa + 1/\kappa$ fonksiyonu $\kappa \ge 1$ için artar, bu yüzden $\kappa_2$, $(1 + v + m^2)/\sqrt v$ en küçük olduğunda, yani $m = 0$'da en küçüktür. $s$ ile ölçeklenmiş merkezlenmiş bir $x$ için varyans $s^2 v$'dir, dolayısıyla $\kappa + 1/\kappa = (1 + s^2 v)/(s\sqrt v) = s\sqrt v + 1/(s\sqrt v)$ olur; bu, ancak ve ancak $s\sqrt v = 1$ ise 2'dir. O zaman $\kappa = 1$'dir. Libre cinsinden ağırlık için $\sqrt v = 848.3$'tür, dolayısıyla merkezlemeden sonra $\kappa_2 = 848.3$ olur. 1000 libre biriminde $\sqrt v = 0.8483$ ve $\kappa_2 = 1/0.8483 = 1.179$'dur.
:::

::: solution exr:linm-huber-convex
$\lvert r \rvert < c$ üzerinde $\rho_c'(r) = r$, $\lvert r \rvert > c$ üzerinde $\rho_c'(r) = c \operatorname{sign}(r)$'dir. $r = \pm c$'de iki parçanın da değeri $c^2/2$, eğimi $\pm c$'dir, dolayısıyla $\rho_c$ orada da türevlenebilirdir ve $\rho_c' = \psi_c$ olur. $\psi_c$ fonksiyonu süreklidir, azalmaz ve $c$ ile sınırlıdır. Türevi azalmayan, tek değişkenli türevlenebilir bir fonksiyon dışbükeydir. Her $\beta \mapsto \rho_c(y_i - x_i^{\mathsf T}\beta)$, bir afin dönüşümün dışbükey bir fonksiyonudur, dolayısıyla dışbükeydir ve $F$ toplamı da dışbükeydir. Gradyanı $-\sum_i \psi_c(y_i - x_i^{\mathsf T}\beta)\, x_i$'dir. Türevlenebilir dışbükey bir fonksiyon teğet düzlemlerinin üstündedir: $F(\beta') \ge F(\beta) + \nabla F(\beta)^{\mathsf T} (\beta' - \beta)$. Bu yüzden $\nabla F(\beta) = 0$ ise her $\beta'$ için $F(\beta') \ge F(\beta)$ olur. Tersine, türevlenebilir bir fonksiyonun bir minimum noktasında gradyan 0'dır. Bu, @eq:linm-huber-equations eşitliğidir.
:::

::: solution exr:linm-breakdown-median
$k = \lceil n/2 \rceil$ olsun ve sayılardan $m < k$ tanesini değiştirin. O zaman eski sayılardan $n - m > n/2$ tanesi kalır ve hepsi eski verinin aralığı olan $[a, b]$ içindedir. Yeni verinin ortadaki bir değerinin kesin olarak her bir yanında en çok $\lfloor n/2 \rfloor$ değer vardır. Bu değer $b$'nin üstünde olsaydı $n - m > n/2$ eski değerin hepsi onun altında olur ve ortanca verinin yarısından fazlasının üstünde kalırdı. Demek ki ortadaki değerler ve onların ortalaması $[a, b]$ içindedir. Değiştirilen değerler ne olursa olsun ortanca sınırlı kalır.

Şimdi $k$ sayının yerine büyük bir $t$ koyun. $n = 2k - 1$ tek sayıysa, $t$ eski veriyi aştığında $y_{(k)}$ orta değeri $k$ tane $t$ değerinden biridir, dolayısıyla ortanca $t$'dir. $n = 2k$ çift sayıysa $t$ değerleri $k + 1, \ldots, 2k$ sıralarını doldurur, dolayısıyla ortadaki iki değer eski bir değer ile $t$'dir ve ortanca en az $t/2 + a/2$'dir. Her iki durumda da ortanca $t$ ile birlikte $\infty$'a ıraksar. Demek ki $\varepsilon^* = k/n$'dir.
:::

::: solution exr:linm-quantile-lp-write
Değişkenler $(\beta_0^+, \beta_1^+, \beta_0^-, \beta_1^-, u_1, u_2, u_3, v_1, v_2, v_3) \ge 0$'dır. $X = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}$ ile kısıtlar $[X \ {-X} \ I \ {-I}]\, z = (1, 0, 4)$, maliyet $(0, 0, 0, 0, \frac12, \frac12, \frac12, \frac12, \frac12, \frac12)$'dir. @thm:linm-quantile-lp gereğince optimal bir doğru noktaların ikisinden geçer. $(0, 1)$ ve $(1, 0)$'dan geçen doğru $1 - x$'tir ve üçüncü noktadaki artığı 5'tir. $(1, 0)$ ve $(2, 4)$'ten geçen doğru $-4 + 4x$'tir ve $x = 0$'daki artığı 5'tir. $(0, 1)$ ve $(2, 4)$'ten geçen doğru $1 + 1.5x$'tir ve $x = 1$'deki artığı $-2.5$'tir. Demek ki ortanca doğrusu $1 + 1.5x$'tir; mutlak artıkları toplamı 2.5, amaç fonksiyonu $1.25$'tir. En küçük kareler doğrusu $\frac16 + 1.5x$'tir; artıkları $\frac56$, $-\frac53$ ve $\frac56$, mutlak değerlerinin toplamı $\frac{10}{3} \approx 3.33$'tür.
:::

::: solution exr:linm-irls-general
@thm:linm-irls-descent ispatı yalnızca $g$'nin içbükey ve $(0, \infty)$ üzerinde $g'(r^2) = \rho'(r)/(2r) = \frac12 w(r)$ ile türevlenebilir olduğunu kullanır. İçbükey $g$ için teğet doğrusu eşitsizliği $\rho(r) \le \rho(r_0) + \frac12 w(r_0)(r^2 - r_0^2)$ verir. $i$ üzerinden toplamak, $G(\beta^t) = F(\beta^t)$ olan ve adımın minimize ettiği ağırlıklı bir kuadratik $G \ge F$ fonksiyonu verir ve $F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t)$ olur. Sonlu $w(0)$ limiti, 0 olan her artığa bir ağırlık verir; bütün ağırlıklar pozitif ve $X$'in rankı $p$ olduğundan $X^{\mathsf T} W X$ matrisi pozitif tanımlıdır, dolayısıyla adım tektir.

Huber kaybı için teoremin ispatı, $w = \min(1, c/\lvert r \rvert)$ ile $g$'nin içbükey olduğunu gösterir. $\rho(r) = \sqrt{1 + r^2} - 1$ için $g(u) = \sqrt{1 + u} - 1$ fonksiyonunda $g''(u) = -\frac14 (1 + u)^{-3/2} < 0$ ve $w(r) = 1/\sqrt{1 + r^2}$'dir. $\rho(r) = \log(1 + r^2)$ için $g(u) = \log(1 + u)$ fonksiyonunda $g'' = -(1 + u)^{-2} < 0$ ve $w(r) = 2/(1 + r^2)$'dir. Son kayıp dışbükey değildir, bu yüzden IRLS yine aşağı doğru gider ama bir yerel minimumda durabilir.
:::

::: solution exr:linm-quantile-subgradient
$\rho_\tau$ fonksiyonu dışbükeydir; türevi $u > 0$ için $\tau$, $u < 0$ için $\tau - 1$'dir ve 0'daki alt diferansiyeli $[\tau - 1, \tau]$'dur. C4 Bölüm 2'nin kuralları gereğince $F_\tau$'nun $\beta$'daki alt diferansiyeli, $r_i > 0$ ise $d_i = \tau$, $r_i < 0$ ise $d_i = \tau - 1$ ve $r_i = 0$ ise $d_i \in [\tau - 1, \tau]$ olmak üzere, $-\sum_i d_i x_i$'lerin kümesidir. Dışbükey bir fonksiyonun $\beta$'da ancak ve ancak 0 orada bir alt gradyansa, yani ancak ve ancak böyle bir $d$ için $X^{\mathsf T} d = 0$ ise bir minimumu vardır. $a = d + (1 - \tau)\mathbf{1}$ alın. O zaman $r_i > 0$ için $a_i = 1$, $r_i < 0$ için $a_i = 0$, $r_i = 0$ için $a_i \in [0, 1]$ olur ve $X^{\mathsf T} d = 0$, $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$ olarak okunur.

$X$'in birlerden oluşan bir sütunu varsa denklemin o satırı $\sum_i a_i = (1 - \tau) n$'dir. Bu toplam en az, üstteki noktaların $A$ sayısı kadar, en çok, üstteki ya da uyumun üzerindeki noktaların sayısı kadardır. Demek ki $B$ alttaki noktaların sayısı olmak üzere $A \le (1 - \tau)n \le n - B$ olur; bu $B \le n\tau$ verir. $Z$ uyumun üzerindeki noktaların sayısı olmak üzere $(1 - \tau)n \ge A = n - B - Z$ eşitsizliği de $n\tau \le B + Z$ verir. Bu, @eq:linm-quantile-count eşitsizliğidir.
:::

::: solution exr:linm-quantile-dual
Standart biçimde @eq:linm-quantile-lp için $A = [X \ {-X} \ I \ {-I}]$, $b = y$ ve $c = (0, 0, \tau\mathbf{1}, (1 - \tau)\mathbf{1})$'dir. @def:lpsx-dual tanımının duali, $A^{\mathsf T} d \le c$ kısıtıyla $y^{\mathsf T} d$'yi maksimize etmektir. Dört blok $X^{\mathsf T} d \le 0$, $-X^{\mathsf T} d \le 0$, $d \le \tau\mathbf{1}$ ve $-d \le (1 - \tau)\mathbf{1}$ verir. İlk ikisi $X^{\mathsf T} d = 0$, son ikisi $\tau - 1 \le d_i \le \tau$ der. Demek ki $a = d + (1 - \tau)\mathbf{1}$ için $0 \le a_i \le 1$ ve $X^{\mathsf T} a = X^{\mathsf T} d + (1 - \tau) X^{\mathsf T}\mathbf{1} = (1 - \tau)X^{\mathsf T}\mathbf{1}$ olur.

$X = \mathbf{1}$ için kısıt $\sum_i a_i = (1 - \tau)n$'dir ve $y^{\mathsf T} a$ eksi bir sabit olan amaç fonksiyonu, ağırlık en büyük $y_i$'lere gittiğinde en büyüktür. Bu yüzden optimal bir $a$, $(1 - \tau)n$ toplamı tükenene kadar en büyük değerlerde $a_i = 1$ alır. $\tau \le (R_i - 1)/n$ ise $(1 - \tau)n \ge n - R_i + 1$'dir, dolayısıyla en üstteki $n - R_i + 1$ değerin hepsine 1 ağırlığı gider ve $y_i$ bunlardan biridir. Demek ki $a_i = 1$'dir. $\tau \ge R_i/n$ ise daha büyük olan $n - R_i$ değer toplamı tüketir, dolayısıyla $a_i = 0$'dır. Bu ikisinin arasında daha büyük olan $n - R_i$ değerin ağırlığı 1'dir ve $a_i = (1 - \tau)n - (n - R_i) = R_i - n\tau$ olur. Dolayısıyla
$$ \int_0^1 a_i(\tau)\, d\tau = \frac{R_i - 1}{n} + \int_{(R_i - 1)/n}^{R_i/n} (R_i - n\tau)\, d\tau = \frac{R_i - 1}{n} + \frac{1}{2n} = \frac{R_i - 1/2}{n} . $$
:::

::: solution exr:linm-bases-same
$(x - y)^k = \sum_{r=0}^{k} \binom{k}{r} x^r (-y)^{k-r}$ açılımını yapın. Marsden özdeşliğinin iki tarafı da $y$'ye göre polinomdur, dolayısıyla $y^{k-r}$ katsayıları aynıdır. Sağdaki katsayı $\sum_j c_{j,r} B_{j,k}(x)$'tir; burada $c_{j,r}$, $\psi_j(y)$'deki $y^{k-r}$'nin katsayısıdır. Demek ki $\binom{k}{r} (-1)^{k-r} x^r$, B-spline'ların bir doğrusal bileşimidir, dolayısıyla $x^r$ de öyledir.

Şimdi $y = \xi_m = t_q$ basit bir iç düğüm olsun. O zaman $q$, $j + 1, \ldots, j + k$ sayılarından biri olduğunda, yani $q - k \le j \le q - 1$ için $\psi_j(t_q) = 0$ olur. Geri kalan terimler $j \le q - k - 1$ ve $j \ge q$ olarak ikiye ayrılır. $j \le q - k - 1$ olan bir B-spline $[t_q, b]$ üzerinde 0'dır, çünkü $[t_j, t_{j+k+1}]$ desteği $t_q$'da ya da ondan önce biter. $j \ge q$ olan bir B-spline $[a, t_q]$ üzerinde 0'dır. $s(x) = \sum_{j \ge q} \psi_j(t_q) B_{j,k}(x)$ olsun. $x \le t_q$ için $s(x) = 0$'dır. $x \ge t_q$ için $j \le q - k - 1$ olan terimler sıfır olur, dolayısıyla $s(x) = (x - t_q)^k$'dir. Demek ki $s = (x - \xi_m)_+^k$'dir.

Böylece $K + k + 1$ B-spline, @eq:linm-truncated-power içindeki bütün fonksiyonları gerer; bunlar, boyutu $K + k + 1$ olan spline uzayının bir tabanıdır. B-spline'lar da bu uzaydadır. Boyutu $K + k + 1$ olan bir uzayda $K + k + 1$ vektörlük geren bir küme bir tabandır, dolayısıyla B-spline'lar doğrusal bağımsızdır.
:::

::: solution exr:linm-koenker
Her önerme, $F_\tau$'da bir değişken değiştirmeden çıkar.

1. $\lambda > 0$ için $\rho_\tau(\lambda u) = \lambda \rho_\tau(u)$'dur, dolayısıyla $F_\tau(\lambda b; \lambda y) = \lambda F_\tau(b; y)$ olur ve $b$ ancak ve ancak $\lambda b$, $\lambda y$ için bir minimum noktasıysa $y$ için bir minimum noktasıdır.
2. $\rho_\tau(-u) = \rho_{1-\tau}(u)$'dur, çünkü $u \ne 0$ için $-u(\tau - \mathbf{1}[-u < 0]) = u(1 - \tau - \mathbf{1}[u < 0])$ olur. Dolayısıyla $F_\tau(-b; -y) = F_{1-\tau}(b; y)$.
3. $(y + X\gamma) - X(b + \gamma) = y - Xb$ olduğundan $F_\tau(b + \gamma; y + X\gamma) = F_\tau(b; y)$ olur.
4. $XA(A^{-1}b) = Xb$ olduğundan $F_\tau(A^{-1}b; y, XA) = F_\tau(b; y, X)$ olur.

Her durumda minimum noktalarının iki kümesi arasındaki dönüşüm birebir örtendir, dolayısıyla bir problemin bir minimum noktası ötekinin bir minimum noktasını verir. Hatalar $x_i$'den bağımsız ve dağılım fonksiyonları $G$ olmak üzere $y_i = x_i^{\mathsf T}\beta + e_i$ ise $y$'nin $x$'teki koşullu $\tau$-kantili $x^{\mathsf T}\beta + G^{-1}(\tau)$'dur. Sabit terim varsa bütün kantil doğrularının eğimi aynıdır ve sabit terimleri $G^{-1}(\tau)$ kadar farklıdır. Paraleldirler. @fig:linm-quantile içindeki doğruların eğimleri $-5.83$, $-7.10$ ve $-8.86$'dır; demek ki otomobiller için hataların yayılımı ağırlıkla değişir ve hataları bağımsız olan model geçerli değildir.
:::

::: solution exr:linm-huber
$\lvert x \rvert > c$ için $e^{-\rho_c(x)}/\sqrt{2\pi} = \varphi(c)\, e^{-c(\lvert x \rvert - c)}$ ve $\int_c^\infty \varphi(c) e^{-c(x - c)}\, dx = \varphi(c)/c$'dir. Dolayısıyla
$$ \int f_0 = (1 - \varepsilon) \Bigl( 2\Phi(c) - 1 + \frac{2\varphi(c)}{c} \Bigr) = (1 - \varepsilon) \Bigl( 1 + \frac{2\varphi(c)}{c} - 2\Phi(-c) \Bigr) , $$
olur; bu, ancak ve ancak $\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$ ise 1'dir. $\rho_c(x) \le x^2/2$ olduğundan $f_0 \ge (1 - \varepsilon)\varphi$ olur. Demek ki $h = (f_0 - (1 - \varepsilon)\varphi)/\varepsilon$ negatif değildir ve integrali $(1 - (1 - \varepsilon))/\varepsilon = 1$'dir, yani bir yoğunluktur. $\mu$'nün log-olabilirliği $n \log(1 - \varepsilon) - \frac{n}{2}\log(2\pi) - \sum_i \rho_c(x_i - \mu)$'dür, dolayısıyla en çok olabilirlik kestiricisi $\sum_i \rho_c(x_i - \mu)$ toplamını minimize eder. Bu, Huber kestiricisidir. $c = 1.345$ için $2\varphi(c)/c - 2\Phi(-c) = 0.0615$, dolayısıyla $\varepsilon = 0.0615/1.0615 = 0.058$ olur. Demek ki olağan eşik, yaklaşık $\%6$'lık bir kirlenmeye karşı en iyi savunmadır.
:::

::: solution exr:linm-poly-table
Artık kareler toplamları ve taşınmış koşul sayıları @sec:linm-basis kısmındaki tabloyla uyuşur. Çift duyarlıkta ham koşul sayıları, tablodaki gibi, $d = 1$'den 6'ya kadar $322$, $1.29 \cdot 10^5$, $5.53 \cdot 10^7$, $2.73 \cdot 10^{10}$, $1.32 \cdot 10^{13}$ ve $6.86 \cdot 10^{15}$ çıkar. $d = 7$'den 10'a kadar $4.51 \cdot 10^{18}$, $9.71 \cdot 10^{20}$, $5.2 \cdot 10^{23}$ ve $1.58 \cdot 10^{27}$ verirler; doğru değerler ise $3.88 \cdot 10^{18}$, $2.30 \cdot 10^{21}$, $1.26 \cdot 10^{24}$ ve $7.01 \cdot 10^{26}$'dır. $d = 7$'den itibaren $\kappa_2$, $1/u \approx 9.0 \cdot 10^{15}$'i aşar. Hesaplanan en küçük tekil değer o zaman $u\, \sigma_1$ büyüklüğündedir ve hiçbir doğru basamak taşımaz, bu yüzden hesaplanan oranın yalnızca büyüklüğü doğrudur.
:::

::: solution exr:linm-lean
Lemma `Submodule.sub_starProjection_mem_orthogonal`'dır. `Kᗮ` içinde olmak, tanım gereği, her `w ∈ K`'ya ortogonal olmaktır, dolayısıyla ikinci önerme birincinin `w`'ye uygulanmasıdır.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Basic

open scoped InnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y : E) :
    y - K.starProjection y ∈ Kᗮ :=
  K.sub_starProjection_mem_orthogonal y

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (K : Submodule ℝ E) [K.HasOrthogonalProjection] (y w : E) (hw : w ∈ K) :
    ⟪w, y - K.starProjection y⟫_ℝ = 0 :=
  K.sub_starProjection_mem_orthogonal y w hw
```

Rankı $p$ olan bir $X$ tasarımı için `K` olarak `EuclideanSpace ℝ (Fin n)` içindeki sütun uzayını alın. O zaman `K.starProjection y`, $Hy = \hat y$'dir ve $y - \hat y$ artığı her sütuna ortogonaldir.
:::

::: solution exr:linm-log-log
İki öngörücüyle $\log y = 10.110 - 0.6735 \log w - 0.3598 \log \text{hp}$ ve $R^2 = 0.796$'dır. Yalnızca $\log w$ ile $\log y = 11.515 - 1.0575 \log w$ ve $R^2 = 0.765$'tir. İkinci uyumda ağırlıktaki $\%1$'lik bir artış $y$'yi $1.01^{-1.0575}$ ile çarpar; bu, yaklaşık $\%1.05$'lik bir düşüştür. Birinci uyumda, sabit bir beygir gücünde, düşüş yaklaşık $\%0.67$'dir. Esneklik ağırlığa bağlı değildir; logaritmayı burada doğal ölçek yapan özellik budur.
:::

::: solution exr:linm-model-year
Yılla birlikte $\hat y = -13.719 - 6.4477\, x - 0.0050\, \text{hp} + 0.7487\, \text{yıl}$, $\mathrm{RSS} = 4565.65$ ve $R^2 = 0.808$'dir; yıl olmadan bu değer 0.706'ydı. Beygir gücü artık neredeyse hiçbir şey eklemez. O olmadan $\hat y = -14.347 - 6.6321\, x + 0.7573\, \text{yıl}$, $\mathrm{RSS} = 4568.95$ ve yine $R^2 = 0.808$'dir. Demek ki sabit bir ağırlıkta yakıt ekonomisi yılda galon başına yaklaşık 0.76 mil yükseldi. Ortalama yakıt ekonomisi, 1970'in 29 otomobili için 17.69'dan 1982'nin 30 otomobili için 32.0'a, yani yılda yaklaşık 1.19 yükseldi. Aradaki fark ağırlıktır: ortalama ağırlık bu yıllarda 3373 libreden 2434 libreye düştü; model buna galon başına $6.63 \cdot 0.939 = 6.2$ mil, yılların kendisine ise $12 \cdot 0.757 = 9.1$ mil yazar. Model bu iki gruba tam olarak uymaz, bu yüzden 15.3 toplamı gözlenen 14.3'e yakındır ama eşit değildir.
:::

::: solution exr:linm-quantile-fuel-use
Doğrular, 100 mil başına galon cinsinden, $-0.6359 + 1.5333\, x$, $-0.2709 + 1.6894\, x$ ve $0.0004 + 1.9288\, x$'tir. Altlarında 38, 194 ve 352 otomobil vardır. Ortanca doğrusunun üzerinde 3 otomobil vardır ve $194 \le 196 \le 197$'dir. 0.9 doğrusu ile 0.1 doğrusu arasındaki fark 2000 librede 1.43, 5000 librede 2.61'dir. Galon başına mil cinsinden doğrular ağır otomobillerde birbirine yaklaşıyordu, yakıt tüketiminde ise birbirinden ayrılır. @sec:linm-diagnostics kısmındaki yayılımlar aynı tersine dönüşü gösterir: $100/y$ ölçeğinde en çok, yakıt tüketimi yüksek olan ağır otomobiller yayılır. En dik doğru artık 0.9 doğrusudur, yani ağırlıklarına göre en çok yakıt kullanan otomobillerin doğrusudur.
:::
