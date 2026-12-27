---
title: "Herhangi bir ölçü"
source: content/N13-harmonic-analysis/01-maximal-function/05-hmx-besicovitch.md
source_hash: "a565f1a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $f \in L^1_{\mathrm{loc}}(\mu)$ olsun. $\mu$ için merkezli maksimal fonksiyon şudur:
$$ M_\mu f(x) = \sup_{r} \frac{1}{\mu(B_r(x))} \int_{B_r(x)} |f| \, d\mu , $$ {#eq:hmx-measure-maximal}
burada $r$, $\mu(B_r(x)) > 0$ olan yarıçapları dolaşır (böyle bir yuvar yoksa değer $0$'dır). Vitali lemması bir $B$ yuvarının yerine $3B$'yi koyar ve $\mu(3B)$, $\mu(B)$'den çok daha büyük olabilir. Yuvarların kendileriyle bir örtüye ihtiyacımız var. Örtülecek her nokta kendi yuvarının merkeziyse Besicovitch teoremi böyle bir örtü verir.

## Önce bir örnek

Merkezler üzerindeki koşul gereklidir. $\mu$, düzlem üzerinde, $0$'da ve birim çemberin eşit aralıklı $x_1, \dots, x_N$ noktalarının her birinde $1$ kütlesi olan ölçü olsun. $f = 1_{\{0\}}$ olsun, dolayısıyla $\lVert f \rVert_{L^1(\mu)} = 1$'dir.

*Merkezsiz diskler.* Çapı $0$'dan $x_j$'ye giden kapalı disk, öteki kütlelerin hiçbirini içermez. Aynı merkezli, biraz daha büyük bir açık disk $0$'ı ve $x_j$'yi içerir ve hâlâ başka hiçbir kütle içermez. $f$'nin onun üzerindeki ortalaması $\frac12$'dir. Demek ki merkezsiz maksimal fonksiyon $N + 1$ noktanın hepsinde en az $\frac12$'dir ve $C$ sabitli bir zayıf sınır, her $\alpha < \frac12$ için $N + 1 \le \frac{C}{\alpha}$ verir. Demek ki $C \ge \frac{N + 1}{2}$'dir ve hiçbir sabit bütün $N$'ler için işe yaramaz.

*Merkezli diskler.* Merkezi $x_j$ olan ve $0$'ı içeren bir diskin yarıçapı $1$'in üstündedir. Demek ki bu disk, $x_j$'den en çok $60°$ açıda olan her $x_i$'yi içerir ve bunlar, $q = \lfloor N/6 \rfloor$ ile, $1 + 2q$ noktadır. $0$'daki kütleyle birlikte $M_\mu f(x_j) = \frac{1}{2 + 2q}$ elde ederiz. $N + 1 \le 6q + 6$ olduğundan, $\alpha < M_\mu f(x_j)$ için $\alpha \, \mu\{M_\mu f > \alpha\} \le \frac{N + 1}{2 + 2q} \le 3$'tür. Daha büyük $\alpha$ için kümede en çok $0$ noktası vardır ve çarpım $1$'in altındadır. Bu sınır $N$'ye bağlı değildir.

## Örtü teoremi

::: theorem thm:hmx-besicovitch (Besicovitch örtü teoremi)
$N_n = 50^n$ olsun. $A \subseteq \mathbb{R}^n$ sınırlı olsun ve her $x \in A$ için $\bar{B}(x)$, merkezi $x$ ve yarıçapı $r(x) > 0$ olan bir kapalı yuvar olsun. O zaman bu yuvarların $N_n$ tane sayılabilir $\mathcal{G}_1, \dots, \mathcal{G}_{N_n}$ alt ailesi vardır; öyle ki her $\mathcal{G}_i$'nin yuvarları ayrıktır ve bütün $\mathcal{G}_i$'lerin yuvarları birlikte $A$'yı örter.
:::

::: lean thm:hmx-besicovitch
:::

Bu, **Besicovitch örtü teoremi**dir (Besicovitch covering theorem). Yuvarları birbiri ardına seçeriz; her seferinde, merkezi henüz örtülmemiş olanlar arasından hemen hemen en büyük olan birini alırız. Seçilen yuvarlar $A$'yı örter. Her biri, kendisinden önce seçilen yuvarların $N_n$'den azıyla kesişir, dolayısıyla yuvarları $N_n$ renkle, aynı renkten yuvarlar ayrık olacak biçimde boyayabiliriz. Bu sayım için, sonraki yuvarla yaklaşık aynı büyüklükte olan bir yuvar hacimle, çok daha büyük olan bir yuvar ise açılarla ele alınır.

::: proof
$A \ne \emptyset$ olduğunu varsayabiliriz. $R = \sup_A r(x)$ olsun. $R = \infty$ ise bir $\bar B(x)$ yuvarının yarıçapı $A$'nın çapının üstündedir ve bu yuvar $A$'yı örter. Bu yüzden $R < \infty$ olsun.

*Seçim.* $A_1 = A$ koyun. $A_k \ne \emptyset$ ise $r(x_k) > \frac34 \sup_{A_k} r$ olan bir $x_k \in A_k$ seçin. $r_k = r(x_k)$ ve $B_k = \bar{B}(x_k)$ yazın ve $A_{k+1} = A_k \setminus B_k$ olsun. $A_{k+1}$ boşsa durun. $i < k$ için $x_k$ noktası $A_{i+1} \subseteq A_i$'dedir, dolayısıyla $|x_i - x_k| > r_i$ ve $r_k < \frac43 r_i$'dir. Merkezleri $x_k$ ve yarıçapları $\frac13 r_k$ olan yuvarlar ayrıktır, çünkü $i < k$ için $|x_i - x_k| > r_i = \frac13 r_i + \frac23 r_i > \frac13 r_i + \frac12 r_k$'dir.

*Yuvarlar $A$'yı örter.* Seçim durursa bu açıktır. Durmazsa yarıçapları $\frac13 r_k$ olan ayrık yuvarlar aynı sınırlı kümenin içindedir, dolayısıyla $r_k^n$'lerin toplamı sonludur ve $r_k \to 0$'dır. Bir $x \in A$ noktası hiçbir $B_k$'de olmasaydı her $k$ için $x \in A_k$ ve $r(x) < \frac43 r_k \to 0$ olurdu. Bu olanaksızdır.

*Sayım.* $k$'yi sabit tutalım ve $I$, $B_i$'nin $B_k$ ile kesiştiği $i < k$'lerin kümesi olsun. $i \in I$ için $|x_i - x_k| \le r_i + r_k$'dir. $x_k = 0$ ve $r_k = 1$ olacak biçimde ölçekleyin ve kaydırın. O zaman $i \in I$ için $\frac34 < r_i < |x_i| \le r_i + 1$'dir.

*$r_i \le 9$ olan yuvarlar.* Merkezleri $x_i$ ve yarıçapları $\frac14 < \frac13 r_i$ olan yuvarlar ayrıktır. $|x_i| + \frac14 \le 10 + \frac14$ olduğundan bunlar, merkezi $0$ ve yarıçapı $11$ olan yuvarın içindedir. Hacimleri karşılaştırınca, böyle en çok $44^n$ tane $i$ vardır.

*$r_i > 9$ olan yuvarlar.* Bunlardan ikisini, $i < j$, alın ve $a = |x_i|$, $b = |x_j|$ koyun. İkisi de $9$'un üstündedir. $\theta$, $x_i$ ile $x_j$ arasında $0$'daki açı olsun. $|x_i - x_j| > r_i \ge a - 1$ ve $b \le r_j + 1 < \frac43 r_i + 1 < \frac43 a + 1$'dir. Kosinüs teoremi gereğince
$$ \cos\theta = \frac{a^2 + b^2 - |x_i - x_j|^2}{2ab} < \frac{a^2 + b^2 - (a - 1)^2}{2ab} = \frac{b^2 + 2a - 1}{2ab} < \frac{b}{2a} + \frac1b . $$
Burada $\frac{b}{2a} < \frac23 + \frac{1}{2a}$'dır, dolayısıyla $\cos\theta < \frac23 + \frac{1}{18} + \frac19 = \frac56$'dır. O zaman $u_i = x_i / |x_i|$ birim vektörleri $|u_i - u_j|^2 = 2 - 2\cos\theta > \frac13$'ü sağlar, dolayısıyla $|u_i - u_j| > \frac12$'dir. Merkezleri $u_i$ ve yarıçapları $\frac14$ olan yuvarlar ayrıktır ve merkezi $0$, yarıçapı $\frac54$ olan yuvarın içindedir. Demek ki böyle en çok $5^n$ tane $i$ vardır.

*Renkler.* $I$ kümesinin en çok $44^n + 5^n \le 50^n - 1$ elemanı vardır. $k = 1, 2, \dots$ boyunca ilerleyin ve $B_k$'ye, $1$'den $N_n$'ye kadar, $i \in I$ olan hiçbir $B_i$'nin taşımadığı bir renk verin. $I$'nın $N_n$'den az elemanı olduğundan böyle bir renk vardır. O zaman aynı renkten iki yuvar hiçbir zaman kesişmez. $\mathcal{G}_i$, rengi $i$ olan yuvarların ailesi olsun.
:::

$50^n$ sayısı en iyisinden çok uzaktır, ama yalnızca $n$'ye bağlıdır. Hiçbiri bir başkasının merkezini içermeyen kapalı diskler için, bir $p$ noktası en çok beşinin içindedir. Gerçekten, iki merkezin uzaklığı iki yarıçaptan da, dolayısıyla iki merkezin $p$'ye uzaklıklarından da büyüktür. Demek ki iki merkez arasında $p$'deki açı, üçgeninin en büyük açısıdır ve $60°$'nin üstündedir. @fig:hmx-besicovitch beş disk gösterir.

::: figure fig:hmx-besicovitch {fig=n13-hmx-besicovitch width=0.95}
Sol: ortak bir $p$ noktasının çevresinde, yarıçapları $1$'den $1.3$'e kadar olan beş disk. Hiçbir disk bir başkasının merkezini içermez ve iki merkez arasında $p$'deki en küçük açı $70°$'dir. Sağ: $40$ noktalı bir küme için, ispattaki gibi seçilmiş diskler. Bu $13$ disk kümeyi örter, düzlemin hiçbir noktası bunların $3$'ünden çoğunun içinde değildir ve $3$ renk yeter.
:::

## Zayıf sınır

::: theorem thm:hmx-radon (Bir Radon ölçüsü için maksimal teorem) {lean="none: Mathlib has no maximal function for a Radon measure"}
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $N_n$, @thm:hmx-besicovitch teoreminin sayısı olsun.

1. Her $f \in L^1_{\mathrm{loc}}(\mu)$ için $M_\mu f$ bir Borel fonksiyonudur.
2. $f \in L^1(\mu)$ ve $\alpha > 0$ için $\mu\{M_\mu f > \alpha\} \le \frac{N_n}{\alpha} \lVert f \rVert_{L^1(\mu)}$'dür.
3. $1 < p < \infty$ ve $f \in L^p(\mu)$ için $\lVert M_\mu f \rVert_{L^p(\mu)} \le 2 (N_n p')^{1/p} \lVert f \rVert_{L^p(\mu)}$'dür ve $p = \infty$ için $M_\mu f \le \lVert f \rVert_{L^\infty(\mu)}$'dür.
:::

::: proof
*Madde 1.* $\nu$, $\mu$ ölçüsü ya da $\mu$ için yoğunluğu $|f|$ olan ölçü olsun. $x_i \to x$ ise $B_r(x)$ açık yuvarının her noktası bütün büyük $i$'ler için $B_r(x_i)$'dedir. Demek ki Fatou lemması $\nu(B_r(x)) \le \liminf_i \nu(B_r(x_i))$ verir. Böylece $x \mapsto \nu(B_r(x))$ alttan yarı süreklidir ve bir Borel fonksiyonudur. O zaman @eq:hmx-measure-maximal içindeki oran, $\{x : \mu(B_r(x)) > 0\}$ Borel kümesi üzerinde bir Borel fonksiyonudur. Sabit tutulan bir $x$ için hem $\mu(B_r(x))$ hem de integral $r$'ye göre soldan süreklidir, dolayısıyla rasyonel yarıçaplar aynı supremumu verir. Sayılabilir çoklukta Borel fonksiyonunun supremumu bir Borel fonksiyonudur.

*Madde 2.* $\rho > 0$ ve $A = \{M_\mu f > \alpha\} \cap B_\rho(0)$ olsun. $x \in A$ için $\int_{B_r(x)} |f| \, d\mu > \alpha \, \mu(B_r(x)) > 0$ olan bir $r$ vardır. $s$, $r$'ye büyürken $s$ yarıçaplı kapalı yuvarlar $B_r(x)$ açık yuvarına büyür ve integraller ile ölçüler yakınsar. Demek ki merkezi $x$ olan bir $\bar{B}(x)$ kapalı yuvarı için $\alpha \, \mu(\bar{B}(x)) < \int_{\bar{B}(x)} |f| \, d\mu$'dür.

@thm:hmx-besicovitch teoremini $A$'ya ve bu yuvarlara uygulayın. Tek bir $\mathcal{G}_i$ ailesinin yuvarları ayrıktır, dolayısıyla integrallerinin toplamı en çok $\lVert f \rVert_1$'dir ve
$$ \mu(A) \le \sum_{i=1}^{N_n} \sum_{\bar{B} \in \mathcal{G}_i} \mu(\bar{B}) \le \frac1\alpha \sum_{i=1}^{N_n} \sum_{\bar{B} \in \mathcal{G}_i} \int_{\bar{B}} |f| \, d\mu \le \frac{N_n}{\alpha} \lVert f \rVert_1 . $$
Şimdi $\rho \to \infty$ olsun.

*Madde 3.* $p = \infty$ durumu açıktır, bu yüzden $p < \infty$ olsun. N6'daki gibi $f$'yi $\frac\alpha2$ yüksekliğinde keseriz. $|f| > \frac\alpha2$ olan yerde $f_1 = f$, başka yerlerde $f_1 = 0$ olsun. O zaman $f_1 \in L^1(\mu)$'dür, çünkü $|f_1| \le (\frac2\alpha)^{p-1} |f|^p$'dir. $|f|$'nin her ortalaması en çok $\frac\alpha2$ artı $|f_1|$'in ortalamasıdır, dolayısıyla
$$ \mu\{M_\mu f > \alpha\} \le \mu\Big\{ M_\mu f_1 > \frac\alpha2 \Big\} \le \frac{2N_n}{\alpha} \int_{\{|f| > \alpha/2\}} |f| \, d\mu . $$ {#eq:hmx-cut-bound}
Bunu @eq:hmx-layer-cake içine koyun ve Tonelli teoremini kullanın:
$$ \int (M_\mu f)^p \, d\mu \le 2N_n p \int |f| \int_0^{2|f|} \alpha^{p-2} \, d\alpha \, d\mu = 2^p N_n p' \int |f|^p \, d\mu . $$
Bunun $p$'inci kökü iddiadır.
:::

## Ölçülerin türevleri

::: corollary cor:hmx-differentiation (Radon ölçülerinin türevi)
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun.

1. $f \in L^1_{\mathrm{loc}}(\mu)$ ise $\mu$-hemen her $x$ için
$$ \lim_{r \to 0} \frac{1}{\mu(B_r(x))} \int_{B_r(x)} |f - f(x)| \, d\mu = 0 . $$ {#eq:hmx-measure-lebesgue}
2. $\nu$, Lebesgue ayrışımı $\nu = f\mu + \nu_s$, $\nu_s \perp \mu$ (@thm:radn-lebesgue-decomposition) olan bir Radon ölçüsü olsun; burada $f$, mutlak sürekli parçanın yoğunluğudur (@thm:radn-radon-nikodym). O zaman $\mu$-hemen her $x$ için
$$ \lim_{r \to 0} \frac{\nu(B_r(x))}{\mu(B_r(x))} = f(x) . $$ {#eq:hmx-measure-derivative}
:::

::: proof
Bir $r > 0$ için $\mu(B_r(x)) = 0$ olan $x$ noktaları, merkezi rasyonel, yarıçapı rasyonel ve ölçüsü $0$ olan bir yuvarın içindedir. Böyle yuvarlardan sayılabilir çoklukta vardır. Demek ki hemen her $x$ için bütün oranlar tanımlıdır.

*Madde 1.* $x \in B_\rho(0)$ için iddia yalnızca $f$'nin $B_{\rho+1}(0)$ içindeki değerlerine bağlıdır, dolayısıyla $f \in L^1(\mu)$ olduğunu varsayabiliriz. $\Lambda f(x)$, @eq:hmx-measure-lebesgue içindeki ortalamaların $r \to 0$ için üst limiti olsun. $g \in C_c(\mathbb{R}^n)$ için süreklilik gereğince $\Lambda g = 0$'dır. Demek ki $\Lambda f \le \Lambda(f - g) \le M_\mu(f - g) + |f - g|$'dir. $\{\Lambda f > 2\alpha\}$ kümesi $\{M_\mu(f - g) > \alpha\}$ ve $\{|f - g| > \alpha\}$ kümelerinin birleşiminin içindedir. @thm:hmx-radon ve Markov eşitsizliği gereğince bu birleşimin ölçüsü en çok $\frac{N_n + 1}{\alpha} \lVert f - g \rVert_1$'dir. Böyle $g$'ler $L^1(\mu)$'de yoğundur (@thm:rmk-cc-dense), dolayısıyla $\{\Lambda f > 2\alpha\}$ her $\alpha$ için ölçüsü $0$ olan bir kümenin içindedir. $\alpha = 1, \frac12, \frac13, \dots$ alın.

*Madde 2.* $f$ fonksiyonu $L^1_{\mathrm{loc}}(\mu)$'dedir, çünkü $\nu$ sınırlı kümeler üzerinde sonludur. 1. madde gereğince, $\mu$-hemen her $x$ için $\nu_s(B_r(x)) / \mu(B_r(x)) \to 0$ olduğunu göstermek yeter. $Z$, $\mu(Z) = 0$ ve $\nu_s(\mathbb{R}^n \setminus Z) = 0$ olan bir Borel kümesi olsun. $\alpha, \rho > 0$'ı sabit tutalım ve $D$, $x$ çevresindeki bütün yuvarların ölçüsünün pozitif olduğu ve oranın üst limitinin $\alpha$'nın üstünde olduğu $x \in B_\rho(0) \setminus Z$ noktalarının kümesi olsun.

$\varepsilon > 0$ olsun. $\nu_s$ ölçüsü kompakt kümeler üzerinde sonludur, dolayısıyla bir Radon ölçüsüdür (@thm:rmk-regular). $\nu_s(B_\rho(0) \setminus Z) = 0$ olduğundan, $\nu_s(U) < \varepsilon$ olan bir $U \supseteq B_\rho(0) \setminus Z$ açık kümesi vardır. Her $x \in D$ için $\nu_s(B_r(x)) > \alpha \, \mu(B_r(x))$ olan bir $B_r(x) \subseteq U$ yuvarı vardır. @thm:hmx-radon teoreminin ispatındaki gibi, o zaman $U$'da merkezi $x$ olan ve aynı özelliği taşıyan bir kapalı yuvar vardır. @thm:hmx-besicovitch, $D$'yi bu türden ayrık yuvarların $N_n$ ailesiyle örter. Demek ki $D$, $\mu$ ölçüsü en çok $\frac{N_n}{\alpha} \nu_s(U) < \frac{N_n \varepsilon}{\alpha}$ olan bir Borel kümesinin içindedir. Bu, her $\varepsilon$ için geçerlidir, dolayısıyla $D$, sıfır ölçülü bir kümenin alt kümesidir. Son olarak sayılabilir çoklukta $\alpha \to 0$ ve $\rho \to \infty$ alın.
:::

::: lean cor:hmx-differentiation
:::

::: check chk:hmx-besicovitch
1. Örnekte $N = 6$ alın. Merkezi $x_1$ ve yarıçapı $1$'in biraz üstünde olan bir diskteki kütleleri bulun.
2. @thm:hmx-besicovitch teoreminin ispatı neden en büyük bir yuvarı değil de $r(x_k) > \frac34 \sup_{A_k} r$ olan bir yuvarı seçer?
3. $\mu = \delta_0$, $0$'daki birim kütle ve $\nu$, $\mathbb{R}$ üzerinde Lebesgue ölçüsü olsun. @eq:hmx-measure-derivative ne söyler?
:::
