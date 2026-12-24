---
title: Çözümler
source: content/P8-high-dimensional-probability/10-chaining/solutions.md
source_hash: "0dc638cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chn-opening
1. $\frac58 = 5 \cdot 2^{-3}$ sayısının payı tektir, bu yüzden $t_2 = \frac48 = \frac12$ olur. Bu nokta $D_1$ içindedir, bu yüzden $t_1 = \frac12$ olur. Onun ebeveyni $t_0 = 0$'dır.
2. $2 m \log 2 > 4.90^2$, yani $m \ge 18$ gerekir. $D_{18}$ ızgarasının $262\,145$ noktası vardır.
3. Hayır. $k$ adımı için sınır $\frac1k \sqrt{2 \log(2^{k-1} + 1)}$ olur ve bunun mertebesi $1/\sqrt k$'dir. $k$ üzerinden toplam sonsuzdur.
:::

::: answer chk:chn-increments
1. $X_s - X_t = (s - t) g$ değişkeninin varyansı $(s - t)^2$'dir. Buna göre uzaklık $\lvert s - t \rvert$ olur.
2. $X_{f+1} - X_f = 0$ olur, çünkü $P_N$ ile $P$ sabitler üzerinde aynı değeri verir. $\lVert f - h \rVert_\infty$ uzaklığı doğru bir sınır verir, ama gerekenden çok daha büyük olabilir. $\inf_c \lVert f - h - c \rVert_\infty$ sayısı da işe yarar.
3. $\sup_{t \in D} Y_t$, $U \in D$ ise $1$, değilse $0$'dır. $D$ sayılabilir olduğundan $\mathbb{P}(U \in D) = 0$ olur ve beklenen değer $0$'dır.
:::

::: answer chk:chn-dudley
1. $\varepsilon \le 1$ için $\varepsilon$ yarıçaplı bir açık yuvar yalnızca kendi merkezini içerir, bu yüzden $N = M$ olur. $\varepsilon > 1$ için bir yuvar yeter. İntegral $\sqrt{\log M}$'dir.
2. $X_t - X_{t_0}$'dan $X_t$'ye geçiş adımı $\mathbb{E} X_{t_0} = 0$ eşitliğini kullanır. Ayrıca @eq:chn-links için beklenen değeri $0$ olan artışlar gerekir.
3. Farklı noktalar arasındaki bütün uzaklıklar $1$'dir. Buna göre $\varepsilon \le 1$ için $N(\varepsilon) = \infty$ olur ve integral $\infty$'dur. Supremum da hemen hemen kesin olarak $\infty$'dur, çünkü $g_t$ değişkenleri bağımsızdır ve sınırlı değildir.
:::

::: answer chk:chn-tails
1. $u \ge \sqrt{\log 2000} = 2.757$ için $2 e^{-u^2} \le 0.001$ olur.
2. O zaman her düzeyin olasılığı $2 e^{-u^2}$ olan bir istisnası olur ve bütün düzeyler üzerinden toplam sonsuzdur.
3. Burada $I = \Delta \sqrt{\log 2}$ olur, bu yüzden sınır $19 K \Delta ( u + 0.833 )$'tür. (1) önermesi $t = K \Delta u$ ile aynı istisna için $K \Delta u$ verir. Teorem sabit bir çarpan ve sabit bir terim kaybeder.
:::

::: answer chk:chn-continuity
1. Sürekli bir versiyon, bütün rasyonel noktalarda hemen hemen kesin olarak $Y$ ile aynıdır ve orada hemen hemen kesin olarak $Y_t = 0$ olur. Buna göre bu versiyon, olasılığı $0$ olan bir olay farkıyla, $X_t = 0$ sürecidir.
2. Evet. $\varepsilon$ yarıçaplı bir yuvar, uzunluğu $2 \varepsilon^{10}$ olan bir aralıktır. Buna göre $\log N$'nin mertebesi $10 \log(1/\varepsilon)$ olur ve karekökünün integrali sonludur. $d$ için sürekli olan bir yol, $\lvert s - t \rvert$ için de süreklidir.
3. $\delta$ azalırken $\omega(\delta)$ sayısı artmaz. Buna göre her yol için limit vardır ve her $\delta$ için en çok $\omega(\delta)$'dır. Limitin beklenen değeri en çok $\mathbb{E} \omega(\delta) \to 0$'dır ve en az $0$ olan, beklenen değeri $0$ olan bir değişken hemen hemen kesin olarak $0$'dır.
:::

::: answer chk:chn-smooth
1. $0 \le t < 1$ için $F(t) = \frac12$ ve $F_N(t) = N_0/N$ olur; burada $N_0$, $0$'daki noktaların sayısıdır. Buna göre değer $\lvert \frac{N_0}{N} - \frac12 \rvert$ olur.
2. $a < 2$ için, çünkü o zaman $\varepsilon^{-a/2}$'nin $0$'daki integrali sonludur.
3. $N^{-1/10} = 0.1$ için $N = 10^{10}$ nokta gerekir.
:::

::: answer chk:chn-vc
1. $4$ çarpanı kadar.
2. Supremum normunda iki farklı kümenin uzaklığı $1$'dir. Buna göre $\varepsilon \le 1$ için örtme sayısı, $\mathcal{A}$ içindeki bütün kümelerin sayısıdır ve bu sayı sonsuz olabilir.
3. Beklenen değerin en çok $\frac\eta2$ olması ve $e^{-N(\eta/2)^2/2} \le \rho$ olması yeter. Bu, $N \ge 9216 \, d/\eta^2$ ve $N \ge 8 \log(1/\rho)/\eta^2$ için geçerlidir.
:::

::: answer chk:chn-gap
1. Uzaklık $\sqrt{1 + 1/(1 + \log 2)} = 1.261$'dir. @sec:chn-dudley için verilen ilk cevaba göre integral $1.261 \sqrt{\log 2} = 1.050$ olur.
2. Hayır. $x_k = \sqrt{2 \log k}$ için $\mathbb{P}(\lvert g_k \rvert \ge x_k)$ toplamının terimleri $1/(k \sqrt{\log k})$ mertebesindedir ve toplam sonsuzdur. Değişkenler bağımsızdır, bu yüzden sonsuz çoklukta $k$ için $\lvert g_k \rvert \ge x_k$ olur. Bu $k$'ler için $\lvert X_k \rvert$ sayısı $\sqrt2$'ye yakın ya da ondan büyüktür.
3. Madde 1-4'teki kümeler için. Yuvar ve küp için, $\Delta(T)$'nin küçük bir sabit katı olan bir yarıçap, hacim yoluyla $\log N \ge cn$ verir. $\ell^1$ yuvarının tepe noktaları arasındaki uzaklıklar en az $\sqrt2$'dir, bu yüzden $\frac{1}{\sqrt2}$ yarıçaplı bir açık yuvar bunların en çok birini içerir ve $S \ge \sqrt{\frac12 \log(2n)}$ olur. Madde 4'te, az sayıda ortak elemanı olan birçok $s$ koordinatlı küme vardır ve bunlar doğru mertebeyi verir. Bunu ispatlamıyoruz. Madde 5'te yalnızca bir üst sınır vardır.
:::

::: answer chk:chn-computing
1. Merkezler $0$, $3$ ve $1$'dir; $\rho_1 = 3$, $\rho_2 = 1$ ve $\rho_3 = 0$ olur. Buna göre $Q = 2 \sqrt{\log 2} + \sqrt{\log 3} = 2.713$.
2. Bütün $\rho_j$'ler iki katına çıkar, bu yüzden $Q$ iki katına çıkar. Genişlik de iki katına çıkar.
:::

## Alıştırmalar

::: solution exr:chn-two-points
$X_s - X_t \sim N(0, a^2)$ olduğundan $\mathbb{E} \max(X_s, X_t) = \frac12 \mathbb{E} \lvert X_s - X_t \rvert = a/\sqrt{2 \pi} = 0.399 a$ olur. $\varepsilon \le a$ için $N(\varepsilon) = 2$ ve $\varepsilon > a$ için $N(\varepsilon) = 1$'dir. $\Delta/2$'ye kadar integralli sınır $4 \sqrt2 \cdot \frac a2 \sqrt{\log 2} = 2.355 a$, öbür sınır ise $4.71 a$'dır. Birincisi, olması gerekenin $5.9$ katıdır.
:::

::: solution exr:chn-line
1. $N = \lfloor 2 \rfloor + 1 = 3$. $\frac12$ yarıçaplı bir yuvar, uzunluğu $\frac12$ olan bir açık aralıktır ve bunlardan ikisi bir noktayı dışarıda bırakır. $\frac16, \frac12, \frac56$ merkezleri işe yarar, çünkü her noktanın bunlardan birine uzaklığı en çok $\frac16 < \frac14$'tür.
2. $\varepsilon$ yarıçaplı bir yuvar, $r = \varepsilon^{1/b}$ olmak üzere, uzunluğu $2r$ olan bir açık aralıktır. Önceki gibi, $N$ yuvar ancak ve ancak $2 N r > A$ ise yeter. Buna göre $N([0, A], d, \varepsilon) = \lfloor \frac{A}{2 \varepsilon^{1/b}} \rfloor + 1$ olur. $\varepsilon \le 1$ için bu en çok $(1 + \frac A2) \varepsilon^{-1/b}$'dir ve şu geçerlidir:
$$ \sqrt{\log N} \le \sqrt{\log(1 + \tfrac A2)} + \sqrt{\tfrac1b \log \tfrac1\varepsilon} . $$
Sağ tarafın $(0, 1)$ üzerindeki integrali sonludur. $\varepsilon \ge 1$ için integrali alınan fonksiyon sınırlıdır ve $\varepsilon > A^b$ için $0$'dır.
:::

::: solution exr:chn-zero
1. $\lVert X_s - X_t \rVert_{\psi_2} \le K \cdot 0 = 0$ olduğundan bütün $\kappa > 0$ ve $u > 0$ için $\mathbb{P}(\lvert X_s - X_t \rvert \ge u) \le 2 e^{-u^2/\kappa^2}$ olur. $\kappa \to 0$ alın. O zaman hemen hemen kesin olarak $X_s = X_t$ olur.
2. Genel olarak yalnızca sayılabilir $T$ için. @ex:chn-bad-version içindeki $(Y_t)$ süreci, $d = 0$ için alt Gauss artışlıdır. Ama her sonuç için $Y_U = 1$ olur ve diğer bütün $t$'ler için $Y_t = 0$ olur.
:::

::: solution exr:chn-diameter
$\Delta = \Delta(T)$ koyun. $\varepsilon > \Delta$ için bir yuvar yeter, bu yüzden integrali alınan fonksiyon $0$'dır. $N(T, d, \varepsilon)$ fonksiyonu $\varepsilon$'a göre artmaz, bu yüzden $(\Delta/2, \Delta)$ üzerindeki integral en çok $(0, \Delta/2)$ üzerindeki integral kadardır. Uzaklığı $\Delta$ olan iki nokta için integrali alınan fonksiyon $(0, \Delta]$'nın tamamında $\sqrt{\log 2}$'dir ve iki integral eşittir.
:::

::: solution exr:chn-sum-integral
$N_k = N(T, d, \varepsilon_k)$ olsun.

1. $S \le 2J$ sınırı @thm:chn-dudley ispatında yer alır. $\varepsilon > \varepsilon_{k+1}$ için $N(T, d, \varepsilon) \le N_{k+1}$ olur. Buna göre
$$ J \le \sum_{k=1}^\infty ( \varepsilon_k - \varepsilon_{k+1} ) \sqrt{\log N_{k+1}} = \sum_{k=1}^\infty \varepsilon_{k+1} \sqrt{\log N_{k+1}} \le S . $$
2. Şimdi $\varepsilon_{k-1} = \varepsilon_k/q$ ve $\varepsilon_k = (\varepsilon_k - \varepsilon_{k+1})/(1 - q)$ olur. İspatın iki adımı, $(0, q \Delta)$ üzerindeki integralin önünde $\frac{\sqrt2}{q (1 - q)}$ çarpanını verir. $q(1 - q)$ çarpımı en büyük değerini $q = \frac12$'de alır ve çarpan o zaman $4 \sqrt2$'dir.
:::

::: solution exr:chn-separable
1. $V_m$, $s \in D$ ve $d(s, t) < \frac1m$ olan $X_s(\omega)$ değerlerinin $[-\infty, \infty]$ içindeki kapanışı olsun. Bu küme boş değildir, çünkü $D$ yoğundur; ayrıca kompakttır. $V_m$ kümeleri azalır ve $C_t(\omega) = \bigcap_m V_m$ olur: kesişimin bir noktasından, her $m$ için bir $s_m$ içeren bir dizi elde ederiz. Buna göre $C_t(\omega)$ kapalıdır ve boş değildir. $s_k \in D$ ve $s_k \to t$ olsun. O zaman olasılıkta $X_{s_k} \to X_t$ olur ve bir alt dizi hemen hemen kesin yakınsar (@prop:lsp-riesz-subsequence). Buna göre hemen hemen kesin olarak $X_t \in C_t$ olur.
2. $X_t \in C_t$ olayı şu demektir: bütün $m$ ve $j$ için $d(s, t) < \frac1m$ ve $\lvert X_s - X_t \rvert < \frac1j$ olan bir $s \in D$ vardır. Bu olay sayılabilir çoklukta olaydan kurulur. $C_t$'nin en büyük elemanı $\inf_m \sup \{ X_s : s \in D, \, d(s, t) < \frac1m \}$'dir. Buna göre $\tilde X_t$ bir rastgele değişkendir ve madde 1 gereğince hemen hemen kesin olarak $\tilde X_t = X_t$ olur. $t \in D$ için sabit dizi $X_t \in C_t$ olduğunu gösterir, bu yüzden her sonuç için $\tilde X_t = X_t$ olur. Dolayısıyla $\tilde X_t \in C_t(\omega)$ her zaman, $s_k \in D$ ve $s_k \to t$ olmak üzere, $\tilde X_{s_k}(\omega)$ değerlerinin bir limitidir.
3. $F_1 \subseteq F_2 \subseteq \cdots$ kümeleri sonlu olsun, boş olmasın ve birleşimleri $D$ olsun. $F_n$ üzerindeki maksimumlar $\sup_D X_t = \sup_T \tilde X_t$ değerine artarak gider ve en az, integrallenebilir olan $\max_{F_1} X_t$ kadardır. Monoton yakınsaklık gereğince $\mathbb{E} \sup_T \tilde X_t = \lim_n \mathbb{E} \max_{F_n} X_t$ olur ve bu en çok @eq:chn-sup-finite içindeki sayı kadardır. Tersine, sonlu bir $F \subseteq T$ için $\mathbb{E} \max_F X_t = \mathbb{E} \max_F \tilde X_t \le \mathbb{E} \sup_T \tilde X_t$ olur.
:::

::: solution exr:chn-lipschitz-lower
Yükseklik $\frac{1}{2m} \le \frac12$ ve eğimler $\pm 1$'dir. Buna göre $2^m$ çadır toplamının her biri $\mathcal{F}$'ye aittir. Bunlardan farklı iki tanesi, bir çadırın tepesinde $\frac{1}{2m} \ge 2 \varepsilon$ kadar farklıdır. $\varepsilon$ yarıçaplı bir açık yuvar bunların en çok birini içerir, bu yüzden $N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \ge 2^m$ olur. $x \ge 1$ için $\lfloor x \rfloor \ge x/2$ olur ve bu nedenle $m \ge \frac{1}{8 \varepsilon}$'dur.
:::

::: solution exr:chn-cross
$K$ kümesi, $2n$ tane $\pm e_i$ noktasının dışbükey örtüsüdür ve çapı $2$'dir. @lem:gcp-maurey lemmasını $\frac12 K$'ye $\frac\varepsilon2$ yarıçapıyla uygularız. $\varepsilon \le 1$ için
$$ \log N(K, \varepsilon) \le \Big\lceil \frac{4}{\varepsilon^2} \Big\rceil \log(2n) \le \frac{5 \log(2n)}{\varepsilon^2} . $$
$\varepsilon > 1$ için bir yuvar yeter. Buna göre $\varepsilon \ge \frac1n$ üzerindeki integral en çok $\sqrt{5 \log(2n)} \int_{1/n}^1 \frac{d\varepsilon}{\varepsilon} = \sqrt{5 \log(2n)} \, \log n$ olur. $\varepsilon \le \frac1n$ için $N(K, \varepsilon) \le (1 + \frac2\varepsilon)^n \le (\frac3\varepsilon)^n$ sınırını kullanırız ve $\varepsilon = \frac vn$ koyarız. Karekök içbükeydir ve $\int_0^1 \log \frac1v \, dv = 1$'dir, bu yüzden
$$ \int_0^{1/n} \sqrt{n \log(3/\varepsilon)} \, d\varepsilon = \frac{1}{\sqrt n} \int_0^1 \sqrt{\log(3n) + \log(1/v)} \, dv \le \sqrt{\frac{\log(3n) + 1}{n}} \le 1.2 . $$
$\log(2n) \le 2 \log n$ olduğundan toplam en çok $C (\log n)^{3/2}$'dir. Genişlik en çok $\sqrt{2 \log(2n)}$'dir (@prop:gcp-width-table). Buna göre bu sınır, $\log n$ mertebesinde bir çarpan kadar daha büyüktür.
:::

::: solution exr:chn-monotone
1. $a \in (0, 1]$ için $\mathbf{1}\{x \ge a\}$ fonksiyonu $\mathcal{M}$ içindedir ve bunlardan ikisinin uzaklığı $1$'dir. $\varepsilon \le \frac12$ yarıçaplı bir açık yuvar, sonsuz çokluktaki bu fonksiyonların en çok birini içerir.
2. $u$'yu sabit tutalım. $\{ f > u \}$ kümesi ya boştur ya da bir $c$ için $[c, 1]$ veya $(c, 1]$'dir. $F$ ve $F_N$, $P$ ve $P_N$'nin dağılım fonksiyonları olsun. Bu kümelerin hataları $F(c^-) - F_N(c^-)$ ve $F(c) - F_N(c)$'dir. Buna göre her mutlak değer en çok $Z = \sup_x \lvert F_N(x) - F(x) \rvert$'dir. $P_N - P$ ile $du$'nun çarpımı için Fubini teoremi gereğince
$$ \lvert P_N f - Pf \rvert = \Big\lvert \int_0^1 ( P_N(f > u) - P(f > u) ) \, du \Big\rvert \le Z . $$
$\mathbf{1}_{(c, 1]}$ fonksiyonları $\mathcal{M}$ içindedir, bu yüzden $\mathcal{M}$ üzerindeki supremum $Z$'ye eşittir. En iyi sabitiyle Dvoretzky, Kiefer ve Wolfowitz eşitsizliğine dayanan @eq:vcu-dkw-mean gereğince $\mathbb{E} Z \le \sqrt{\pi/(2N)} \le 1.26/\sqrt N$ olur.
:::

::: solution exr:chn-two-sided
$\Delta = 0$ ise her iki taraf $0$'dır.

1. $\varepsilon < \Delta/2$ için $\varepsilon$ yarıçaplı bir açık yuvarın noktaları arasındaki uzaklıklar $2 \varepsilon < \Delta$'dan küçüktür, bu yüzden bir yuvar yetmez. O zaman bütün $\varepsilon < \Delta/2$ için $S \ge \varepsilon \sqrt{\log 2}$ olur.
2. $T$, noktalarından birinin çevresindeki $\Delta$ yarıçaplı bir kapalı yuvarın içindedir. @prop:rmn-volume gereğince, bir öteleme ve bir ölçek değişikliğinden sonra, $\varepsilon \le \Delta$ için $N(T, \varepsilon) \le (1 + 2\Delta/\varepsilon)^n \le (3 \Delta/\varepsilon)^n$ olur. @exr:chn-cross alıştırmasındaki gibi,
$$ \int_0^{\Delta/n} \sqrt{\log N(T, \varepsilon)} \, d\varepsilon \le \Delta \sqrt{\frac{\log(3n) + 1}{n}} \le 1.2 \, \Delta \le 3 S , $$
çünkü karekök en büyük değerini $n = 2$ için alır ve madde 1 $\Delta \le 2.41 \, S$ verir. Diğer ölçekler için $\sqrt{\log N(T, \varepsilon)} \le S/\varepsilon$ ve $\int_{\Delta/n}^{\Delta/2} \frac{d\varepsilon}{\varepsilon} = \log \frac n2 \le \log n$ olur.

@thm:chn-dudley gereğince $w(T) \le 4 \sqrt2 \, S (3 + \log n)$ olur ve $n \ge 2$ için $3 \le 5 \log n$'dir.
:::

::: solution exr:chn-cube
1. $m = \lceil 3/\varepsilon \rceil$ ve $h = \frac1m$ olsun. Küpün, kenarı $h$ ve merkezleri $x_c$ olan $m^3$ hücresi vardır. $f \in \mathcal{F}_3$ için $v_c = h \lfloor f(x_c)/h \rfloor$ koyun. Bütün hücreleri, bu sırada komşu olan iki hücre bir yüzü paylaşacak şekilde dolaşın. O zaman $f(x_c)$ bir adımda en çok $h$ kadar değişir ve $v_c$'deki değişim $-h$, $0$ ya da $h$ olur. $0$ köşesindeki ilk hücrede $\lvert f(x_c) \rvert \le \frac{\sqrt3}{2} h < h$ olur, bu yüzden $v_c$ ya $-h$ ya da $0$'dır. Bu, en çok $3^{m^3}$ tane $(v_c)$ ailesi verir. $f$ ve $\tilde f$ aynı aileye sahipse, $c$ hücresindeki $x$ için
$$ \lvert f(x) - \tilde f(x) \rvert \le 2 \cdot \tfrac{\sqrt3}{2} h + \lvert f(x_c) - \tilde f(x_c) \rvert < (\sqrt3 + 1) h < 3h \le \varepsilon . $$
Her aile için bir fonksiyon almak bir ağ verir. $m \le (3 + \sqrt3)/\varepsilon < 5/\varepsilon$ olduğundan $\log N \le 125 \log 3 \cdot \varepsilon^{-3}$ elde ederiz.
2. $\Delta$, $\mathcal{F}_n$'nin çapı olsun. $\lvert f(x) \rvert \le \lvert x \rvert$ olduğundan çap en çok $2 \sqrt n$'dir. $\varepsilon_k = 2^{-k} \Delta$ olsun ve $\varepsilon_m \le a < \varepsilon_{m-1}$ olacak şekilde $m \ge 1$ seçin. $a \ge \Delta$ ise her $f$'yi, seçilip sabit tutulan bir fonksiyonla karşılaştırın. Değilse $f$'nin zinciri, $\lVert f - f_m \rVert_\infty < \varepsilon_m$ olan $f_m$'de biter ve $f$ ile $f_m$'nin hataları arasındaki fark $2a$'dan küçüktür. $k \le m$ için halkaların maliyeti, @thm:chn-dudley ispatındaki gibi, en çok $\frac{4 \sqrt2}{\sqrt N}$ çarpı $(\varepsilon_{m+1}, \Delta/2)$ üzerindeki integraldir. Burada $\varepsilon_{m+1} = \frac14 \varepsilon_{m-1} > \frac a4$'tür. Bu, @eq:chn-truncated sınırıdır. $n = 3$ için integral en çok $\sqrt C \int_{a/4}^\infty \varepsilon^{-3/2} \, d\varepsilon = 4 \sqrt{C/a}$'dır. $a = N^{-1/3}$ ile her iki terimin mertebesi $N^{-1/3}$ olur. $E_N$ için $f(0)$'ı çıkarırız ve $f \in \mathcal{F}_3$ için $-f \in \mathcal{F}_3$ olduğunu kullanırız.
3. $f(x) = \min_i \lvert x - \xi_i \rvert$ fonksiyonu $1$-Lipschitz'dir ve $P_N f = 0$'dır. $\{ f < r \}$ kümesi $N$ yuvarın içindedir, bu yüzden olasılığı en çok $\frac{4 \pi}{3} N r^3$'tür. Bu, $r = ( \frac{3}{8 \pi N} )^{1/3} = 0.492 \, N^{-1/3}$ için $\frac12$'dir. Buna göre her örneklem için $Pf \ge \frac r2 \ge 0.24 \, N^{-1/3}$ olur.
:::

::: solution exr:chn-psi1
1. $\lVert \cdot \rVert_{\psi_1}$ normu, $\psi(x) = e^x - 1$ için Orlicz normudur ve $\psi^{-1}(N) = \log(1 + N)$'dir. Buna göre @prop:sgv-orlicz-maximum, @eq:chn-links yerine $K r \log(1 + M)$ sınırını koyar. @thm:chn-dudley ispatında ilk terim $m \to \infty$ için yine $0$'a gider. Buna göre
$$ \mathbb{E} \sup_t X_t \le \sum_{k=1}^\infty K \varepsilon_{k-1} \log(1 + N_k) = 2K \sum_{k=1}^\infty \varepsilon_k \log(1 + N_k) \le 4 K \int_0^{\Delta(T)/2} \log ( 1 + N(T, d, \varepsilon) ) \, d\varepsilon . $$
2. $a < 1$ için, çünkü integrali alınan fonksiyonun mertebesi en çok $\varepsilon^{-a}$'dır. Dudley integrali $a < 2$ için sonludur. Artışların daha ağır kuyrukları daha küçük bir küme gerektirir.
3. $\xi_1, \ldots, \xi_M$ bağımsız olsun, $\mathbb{P}(\xi_i > x) = e^{-x}$ ve $X_i = \xi_i - 1$ olsun. $i \ne j$ için bütün $\lVert X_i - X_j \rVert_{\psi_1}$ normları aynı sayıya eşittir, bu yüzden $K = 1$ ile bütün uzaklıklar eşittir. $\max_i \xi_i$'nin beklenen değeri $1 + \frac12 + \cdots + \frac1M \ge \log M$'dir. Buna göre maksimumun beklenen değeri $\log M$ gibi büyür, $\sqrt{\log M}$ ise daha küçük mertebedendir.
:::

::: solution exr:chn-moments
1. Jensen eşitsizliği gereğince $( \mathbb{E} \max_i \lvert Z_i \rvert )^p \le \mathbb{E} \max_i \lvert Z_i \rvert^p \le \sum_i \mathbb{E} \lvert Z_i \rvert^p \le M r^p$ olur.
2. @thm:chn-continuity ispatından, yarıçapları $r_k = 2^{-k} \delta$ olan $U_k$ ağlarını ve $t \in F$'den $t_0 \in U_0$'a giden zincirleri alın. $R$, $1, \ldots, m$ adımlarındaki halkaların ve $t_m$'den $t$'ye giden son adımın halkalarının en büyük mutlak değerlerinin toplamı olsun. O zaman bütün $t \in F$ için $\lvert X_t - X_{t_0} \rvert \le R$ olur. Madde 1 gereğince
$$ \mathbb{E} R \le \lvert F \rvert^{1/p} r_m + \sum_{k=1}^m ( A r_k^{-a} )^{1/p} r_{k-1} , \qquad \sum_{k=1}^\infty 2 A^{1/p} r_k^{1 - a/p} = C_1 \delta^{1 - a/p} . $$
İlk terim $m \to \infty$ için $0$'a gider. $s, t \in F$ ve $d(s, t) < \eta$ olmak üzere $(s_0, t_0)$ biçimindeki her $(u, v) \in U_0^2$ ikilisi için böyle bir $(s^{uv}, t^{uv})$ ikilisi seçin. O zaman $\lvert X_u - X_v \rvert \le 2R + \lvert X_{s^{uv}} - X_{t^{uv}} \rvert$ olur. Buna göre $d(s, t) < \eta$ olan bütün $s, t \in F$ için
$$ \lvert X_s - X_t \rvert \le 4R + \max_{u, v} \lvert X_{s^{uv}} - X_{t^{uv}} \rvert . $$
En çok $( A \delta^{-a} )^2$ ikili vardır. Madde 1 gereğince son maksimumun beklenen değeri en çok $A^{2/p} \delta^{-2a/p} \eta$'dır.
3. Sınır $F$'ye bağlı değildir, bu yüzden $F$ yerine sayılabilir yoğun bir $D$ kümesi için de geçerlidir. Önce $\delta$'yı ilk terim küçük olacak şekilde, sonra $\eta$'yı ikinci terim küçük olacak şekilde seçin. Buna göre, @thm:chn-continuity ispatındaki $\omega$ ile, $\eta \to 0$ için $\mathbb{E} \omega(\eta) \to 0$ olur. O ispatın geri kalanı yalnızca bunu ve olasılıkta yakınsamayı kullanır.
:::

::: solution exr:chn-cosines
1. $k \ge h^{-1/2}$ ise $\log(k + 1) \ge \frac12 \log(1/h)$ olur ve iddia $C_\delta = 4 \cdot 2^{1 + \delta}$ ile geçerlidir. $k < h^{-1/2}$ ise $k^2 h^2 \le h$ ve $\log(k + 1) \ge \log 2$ olur. Burada iddia geçerlidir, çünkü $h (\log(1/h))^{1 + \delta}$, $0 < h \le \frac12$ için sınırlıdır.
2. $\lvert \cos ks - \cos kt \rvert \le \min(2, k \lvert s - t \rvert)$ ve $k \ge 2$ için $\log(k + 1) \le 2 \log k$ olduğundan madde 1, $k = 1$ terimi sabitin içine alınarak, $h = \lvert s - t \rvert \le \frac12$ için şunu verir:
$$ d(s, t)^2 \le \sum_{k=1}^\infty a_k^2 \min(4, k^2 h^2) \le B^2 (\log(1/h))^{-(1 + \delta)} $$
Burada $B > 0$ sonludur. Buna göre $h \le \frac12$ ve $\log(1/h) > (B/\varepsilon)^{2/(1 + \delta)}$ ise $d(s, t) < \varepsilon$ olur. Bu uzunluktaki aralıklar, bir $C$ sabiti için $\log N([0, 2\pi], d, \varepsilon) \le C + (B/\varepsilon)^{2/(1 + \delta)}$ verir. Karekök en çok $\sqrt C + (B/\varepsilon)^{1/(1 + \delta)}$'dır. Bunun $0$'daki integrali sonludur, çünkü $\frac{1}{1 + \delta} < 1$'dir. @thm:chn-continuity gereğince, yolları $d$ için düzgün sürekli olan bir versiyon vardır. $\lvert s - t \rvert \to 0$ için $d(s, t) \to 0$ olduğundan bu yollar $[0, 2\pi]$ üzerinde süreklidir.
3. $\frac1k (\log k)^{1 + \delta - 2b}$ toplamı ancak ve ancak $2b - 1 - \delta > 1$ ise sonludur. Böyle bir $\delta > 0$ ancak ve ancak $b > 1$ ise vardır.
:::

::: solution exr:chn-ellipsoid
1. İlk $m$ koordinata $\pi$ izdüşümü uzaklıkları artırmaz. Buna göre $\mathcal{E}$'nin bir ağı, $\pi(\mathcal{E})$'nin aynı yarıçaplı ve daha fazla noktası olmayan bir ağını verir. $\pi(\mathcal{E})$ kümesi, $\mathbb{R}^m$ içinde yarı eksenleri $1/\sqrt k$, $k \le m$ olan elipsoittir. Hacmi, birim yuvarın hacminin $(m!)^{-1/2}$ katıdır. $\varepsilon$ yarıçaplı bir yuvarın hacmi ise bu hacmin $\varepsilon^m$ katıdır.
2. $m! \le m^m$ olduğundan madde 1, $\varepsilon = \frac{1}{2 \sqrt m}$ ile $N \ge ( 2 \sqrt m )^m m^{-m/2} = 2^m$ verir. $\frac{1}{2 \sqrt n} \le \varepsilon \le \frac12$ için $m = \lfloor \frac{1}{4 \varepsilon^2} \rfloor$ olsun. O zaman $1 \le m \le n$, $\varepsilon \le \frac{1}{2 \sqrt m}$ ve $m \ge \frac{1}{8 \varepsilon^2}$ olur. Buna göre
$$ \int_0^\infty \sqrt{\log N(\mathcal{E}, \varepsilon)} \, d\varepsilon \ge \sqrt{\frac{\log 2}{8}} \int_{1/(2 \sqrt n)}^{1/2} \frac{d\varepsilon}{\varepsilon} = \sqrt{\frac{\log 2}{8}} \cdot \frac{\log n}{2} \ge 0.147 \log n . $$
:::

::: solution exr:chn-stationary
Bütün kümeler sonludur, bu yüzden bütün sayılar sonludur. $F$ azalmaz ve $F \ge 0$'dır.

1. $M = 1$ için iddia $F(r) \ge F(\sigma a)$'dır. $M \ge 2$ olsun ve $Y_i$, $t \in t_i + B(\sigma a)$ üzerinde $X_t - X_{t_i}$'nin maksimumu olsun. $t_i + B(\sigma a)$ ve $B(\sigma a)$ üzerindeki süreçlerin uzaklıkları aynıdır. Buna göre her iki yönde @thm:gcp-sudakov-fernique gereğince $\mathbb{E} Y_i = F(\sigma a)$ olur. Bir standart Gauss vektörünün fonksiyonu olarak $Y_i$, $\sigma a$ sabitiyle Lipschitz'dir. @thm:lsi-herbst ve @prop:sgv-maximum gereğince
$$ \mathbb{E} \max_i \lvert Y_i - F(\sigma a) \rvert \le \sigma a \sqrt{2 \log(2M)} \le 2 \sigma a \sqrt{\log M} . $$
$\frac r2 + \sigma a \le r$ olduğundan bütün $t_i + B(\sigma a)$ kümeleri $B(r)$ içindedir. Buna göre $F(r)$ en az $\max_i (X_{t_i} + Y_i) \ge \max_i X_{t_i} + F(\sigma a) - \max_i \lvert Y_i - F(\sigma a) \rvert$ değişkeninin beklenen değeri kadardır. $t_i$ noktaları ve $a$ yarıçapı için @thm:gcp-sudakov gereğince $\mathbb{E} \max_i X_{t_i} \ge c \, a \sqrt{\log M}$ olur.
2. $T$'yi $\frac r2$ yarıçaplı $e^{L(r/2)}$ yuvarla, bunların her birini de $B(r/2)$'nin $a$ yarıçaplı bir ağının ötelemeleriyle örtün. Buna göre $e^{L(a)} \le e^{L(r/2)} N(B(r/2), d, a)$ olur. @prop:rmn-packing gereğince $B(r/2)$'nin, aralarındaki uzaklıklar en az $a$ olan en az $N(B(r/2), d, a)$ noktası vardır. Madde 1'de $\sigma = \min(\frac14, \frac c4)$ alın, böylece $c' = \frac c2$ olur.
3. $q = \frac\sigma4$ koyun. O zaman $\sigma a = 4 q^2 r$ olur. $r_0 > 2 \Delta(T)$ ve $r_j = (4q^2)^j r_0$ olsun, ikinci tur için de $r_j' = 2 q r_j$ olsun. Bütün $j$'ler için madde 2 ve $F \ge 0$ şunu verir:
$$ c' q \sum_j r_j \sqrt{A_j} \le F(r_0) , \quad c' q \sum_j r_j' \sqrt{A_j'} \le F(r_0') , \quad A_j = L(q r_j) - L(\tfrac{r_j}{2}) , \; A_j' = L(q r_j') - L(\tfrac{r_j'}{2}) . $$
Şimdi $q r_j = \frac12 r_j'$ ve $q r_j' = 2 q^2 r_j = \frac12 r_{j+1}$ olur, bu yüzden boşluk yoktur: $L(\frac12 r_{j+1}) = \sum_{i \le j} ( A_i + A_i' )$, çünkü $L(\frac12 r_0) = 0$'dır. Dolayısıyla
$$ \int_0^\infty \sqrt{L(\varepsilon)} \, d\varepsilon \le \sum_{j=0}^\infty \frac{r_j}{2} \sqrt{L(\tfrac12 r_{j+1})} \le \sum_{j=0}^\infty \frac{r_j}{2} \sum_{i \le j} \big( \sqrt{A_i} + \sqrt{A_i'} \big) \le \sum_{i=0}^\infty r_i \big( \sqrt{A_i} + \sqrt{A_i'} \big) , $$
çünkü $\sum_{j \ge i} r_j \le 2 r_i$'dir. Son toplam en çok $\frac{1}{c' q} ( 1 + \frac{1}{2q} ) \, \mathbb{E} \sup_t X_t$'dir.
4. Burada $d(s, t)^2 = \sum_k 2 a_k^2 (1 - \cos k(s - t))$ yalnızca $s - t$'ye bağlıdır ve süreklidir. $G_n$, $\frac{2 \pi}{n}$'nin $2 \pi$ modülüne göre $n$ tane katının oluşturduğu grup olsun. Büyük $n$ için her $t$'nin, $\varepsilon$'dan küçük uzaklıkta bir $G_n$ noktası vardır ve o zaman $N(T, d, 2 \varepsilon) \le N(G_n, d, \varepsilon)$ olur. Fatou lemması (@thm:mct-fatou) ve madde 3 gereğince
$$ \frac12 \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon = \int_0^\infty \sqrt{\log N(T, d, 2 \varepsilon)} \, d\varepsilon \le C \, \mathbb{E} \sup_{t \in T} X_t . $$
:::

::: solution exr:chn-compute
1. $j \ne k$ için, $j, k < n$ ise $d(j, k)^2 = a_j^2 + a_k^2 \ge a_k^2 + a_n^2$ olur. Buna göre $a_k^2 + a_n^2 \ge \varepsilon^2$ ise $k$, başka bir nokta çevresindeki hiçbir yuvarın içinde değildir ve bir merkez olmak zorundadır. $n$ noktası bu merkezler çevresindeki yuvarların hiçbirinde değildir, bu yüzden bir yuvar daha gerekir. $n$ çevresindeki yuvar, diğer bütün $k < n$ noktalarını da içerir. $k < n$ için $b_k = \sqrt{a_k^2 + a_n^2}$ ve $b_n = 0$ ile integral $\sum_{k=1}^{n-1} ( b_k - b_{k+1} ) \sqrt{\log(k + 1)}$ olur.
2. $\mathbb{E} \max_{k \le n} X_k = \int_0^\infty ( 1 - \prod_k \Phi(u/a_k) ) \, du - \int_0^\infty \prod_k ( 1 - \Phi(u/a_k) ) \, du$.
3. Çarpanların logaritmalarını toplayın ve $a_k$ yavaş değiştiği için komşu $k$'lerden oluşan bir blok için bir değer kullanın. `examples/P8/chaining/` içindeki `GapMean` ve `GapIntegral` fonksiyonları bunu yapar:

| $n$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|---|
| Beklenen değer | $1.043$ | $1.287$ | $1.376$ | $1.419$ | $1.444$ | $1.460$ |
| İntegral | $1.547$ | $1.852$ | $2.037$ | $2.169$ | $2.274$ | $2.360$ |
:::

::: solution exr:chn-lean-link
Her $s \in B$ için $d(s, p(s)) < \varepsilon$ olan bir $p(s) \in A$ noktası seçin. O zaman $x(s) = x(p(s)) + ( x(s) - x(p(s)) )$ olur ve her terim en çok kendi maksimumu kadardır.

```lean
example {α : Type*} [MetricSpace α] (x : α → ℝ) (A B : Finset α)
    (hA : A.Nonempty) (hB : B.Nonempty) (ε : ℝ)
    (h : ∀ s ∈ B, ∃ t ∈ A, dist s t < ε) :
    ∃ p : α → α, (∀ s ∈ B, p s ∈ A ∧ dist s (p s) < ε) ∧
      B.sup' hB x ≤ A.sup' hA x + B.sup' hB (fun s => x s - x (p s)) := by
  classical
  have h' : ∀ s, ∃ t, s ∈ B → t ∈ A ∧ dist s t < ε := fun s => by
    by_cases hs : s ∈ B
    · obtain ⟨t, ht⟩ := h s hs
      exact ⟨t, fun _ => ht⟩
    · exact ⟨s, fun hs' => absurd hs' hs⟩
  choose p hp using h'
  refine ⟨p, hp, Finset.sup'_le hB x fun s hs => ?_⟩
  have h1 := Finset.le_sup' x (hp s hs).1
  have h2 := Finset.le_sup' (fun s => x s - x (p s)) hs
  linarith
```
:::
