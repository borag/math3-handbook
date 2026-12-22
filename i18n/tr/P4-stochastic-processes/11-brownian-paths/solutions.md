---
title: "Çözümler"
source: content/P4-stochastic-processes/11-brownian-paths/solutions.md
source_hash: "25918806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bpth-opening
1. $Z \sim N(0, 1)$ ile $\lvert Z \rvert$'nin dağılımıdır, çünkü $M(1) = \lvert B_1 - B_0 \rvert$'dir.
2. $c = T$ ile, $[0, T]$'de $h$ süresi boyunca en büyük artımın dağılımı $\sqrt T \, M(h/T)$'ninkidir.
3. Daha büyük bir an kümesi üzerinden alınır.
:::

::: answer chk:bpth-blumenthal
1. $\{B_1 > 0\}$'ın olasılığı $\frac12$'dir, dolayısıyla @thm:bpth-blumenthal gereğince $\mathcal{F}_{0+}$'da değildir. Sürekli yollar için ikinci olay $\mathcal{F}_{0+}$'dadır, çünkü herhangi bir $\delta > 0$'a kadarki yol ona karar verir. $-B$ için olan olay ondan ayrıktır ve olasılığı aynıdır. Dolayısıyla olasılık en çok $\frac12$'dir ve teorem gereğince $0$'dır.
2. Sıfırlar arasındaki değerler $t \downarrow 0$ iken $0$'a yakınsar. $0$ yakınında çok sayıda sıfır ile küçük bir yol birbiriyle bağdaşır.
3. Bu olay üzerinde sürekli bir yol için $B_1 = 0$'dır, dolayısıyla olasılık $0$'dır. $B$'nin $1$ anından sonraki, $B_1$'den bakılan geleceği $B_1$'in kendisini içermez. Dolayısıyla $\mathcal{F}_{1+}$ kendisinden bağımsız değildir; örneğin $\{B_1 > 0\} \in \mathcal{F}_{1+}$ olayının olasılığı $\frac12$'dir.
:::

::: answer chk:bpth-modulus
1. $g(10^{-6}) = \sqrt{2 \cdot 10^{-6} \cdot 13.816} \approx 0.00526$'dır; bu, $10^{-3}$'ün yaklaşık $5.3$ katıdır.
2. Böyle bir yol için $M(h) / \sqrt h = (M(h)/g(h)) \sqrt{2 \log(1/h)} \to \infty$'dur, dolayısıyla $\lvert B_t - B_s \rvert \le C \lvert t - s \rvert^{1/2}$ hiçbir $C$ için geçerli değildir.
3. Adım 3 bağımsızlığı kullanır. Adım 1 olasılıkları toplar ve yalnızca her artımın dağılımını gerektirir. Adım 2, ızgaradan bütün anlara geçmek için sürekliliği kullanır ve Adım 4, Adım 2'yi kullanır.
:::

::: answer chk:bpth-lil
1. $\psi(10^6) \approx 2292$'dir ve standart sapma $1000$'dir.
2. $B_{q^{n-1}}$'i, $-B$ için üst sınır yoluyla, alttan sınırlar.
3. Birincisi $0$'dır, çünkü $\psi(t) / \sqrt{t \log t} \to 0$'dır. İkincisi $\infty$'dur, çünkü $\psi(t) / \sqrt t \to \infty$'dur.
:::

::: answer chk:bpth-nowhere
1. Evet, hemen hemen kesin olarak. @prop:bpth-local-maxima ispatının birinci kısmı gereğince maksimuma $0$'da ya da $1$'de ulaşılmaz. İçeride $s < t$ anlarında ulaşılıyorsa $[0, 1]$'de rasyonel $a < s < b < c < t < d$ seçin. O zaman $M_{a,b} = M_{c,d}$'dir, oysa bu hemen hemen kesin olarak gerçekleşmez.
2. $X \sim N(0, \sigma^2)$ ve $Y$ bağımsız olsun. O zaman $\mathbb{P}(X + Y = x)$, $\mathbb{P}(X = x - y)$'nin $Y$'nin dağılımı üzerinden ortalamasıdır ve bunların her biri $0$'dır.
3. $-B$ için birinci cevap gereğince $B$'nin minimumuna bir kez ulaşılır. $\lvert B \rvert$'nin minimumu $0$'dır ve @cor:bpth-zeros-near-zero gereğince ona sonsuz kez ulaşılır.
:::

::: answer chk:bpth-increase
1. Hayır: kesin bir yerel minimumdan hemen önce değerler daha büyüktür. $f(t) = (t - 1)^3$ için $1$ anı bir artış noktasıdır, çünkü $f$ artar.
2. Yine $1$'dir, çünkü $-S$'nin dağılımı $S$'ninkidir.
3. $S_1 > 0$ ise hem $k = 0$ hem $k = 1$ artış noktasıdır. $S_1 < 0$ ise ikisi de değildir. Her bir durumun olasılığı $\frac12$'dir, dolayısıyla ortalama $1$'dir.
:::

::: answer chk:bpth-zeros
1. Evet. @thm:bpth-lil gereğince yol, istenildiği kadar büyük anlarda $1$'in üstünde ve altında değerler alır ve her $t$ için $\mathbb{P}(B_t = 1) = 0$'dır.
2. $\frac1\pi \arctan 1 = \frac14$ ve $\frac1\pi \arctan \sqrt 3 = \frac13$'tür.
3. Evet, yolun iki uçta da işareti aynıysa ve arada $0$'a değiyor ya da onu geçiyorsa. Dolayısıyla her sayı, en çok, sıfırı olan ızgara aralıklarının sayısı kadardır.
:::

::: answer chk:bpth-variation
1. $\sqrt{2/\pi} \cdot 2 \approx 1.596$'dır.
2. Karelerin toplamı, en çok, en büyük mutlak artım kere mutlak artımların toplamıdır. Birinci çarpan süreklilik gereğince $0$'a yakınsar. Değişim sonlu olsaydı karelerin toplamı $t$'ye değil, $0$'a yakınsardı.
3. $\mathbb{E}[L_n] = 0$'dır, çünkü $\Delta_k$'nin ortalaması $0$'dır ve $B_{t_{k-1}}$'den bağımsızdır. $\mathbb{E}[R_n] = \mathbb{E}[L_n] + \sum_k \mathbb{E}[\Delta_k^2] = t$'dir.
:::

## Alıştırmalar

::: solution exr:bpth-time-change
1. $0 < s \le t$ için kovaryans $st \min(\frac1s, \frac1t) = s = \min(s, t)$'dir. $W$'nin $[0, 1]$ üzerindeki yolu yalnızca $u \ge 1$ olan $B_u$ değerlerine bağlıdır.
2. $s \le t$ olsun. $t / (1 - t)$ fonksiyonu artar, dolayısıyla kovaryans $(1 - s)(1 - t) \frac{s}{1 - s} = s (1 - t) = \min(s, t) - st$'dir. $u = t/(1 - t)$ ile $1 - t = 1/(1 + u)$'dur, dolayısıyla $X_t = B_u / (1 + u)$'dur. $t \uparrow 1$ iken $u \to \infty$'dur ve @prop:brown-lln gereğince hemen hemen kesin olarak $B_u / u \to 0$'dır.
3. $s \le t$ için $e^{-(s + t)/2} e^s = e^{-(t - s)/2}$'dir.
:::

::: solution exr:bpth-level-sets
1. @prop:bpth-zero-set ispatındaki gibi $(t, \omega) \mapsto B_t(\omega)$ dönüşümü ölçülebilirdir. Tonelli teoremi gereğince beklenen ölçü $\int_0^\infty \mathbb{P}(B_t = a) \, dt = 0$'dır, çünkü integrali alınan fonksiyon $t > 0$ için $0$'dır.
2. $B_t$'nin yoğunluğu en çok $1/\sqrt{2 \pi t}$'dir, dolayısıyla $\mathbb{P}(\lvert B_t \rvert \le \varepsilon) \le 2\varepsilon / \sqrt{2 \pi t}$'dir. Tonelli teoremi gereğince beklenen ölçü en çok $\frac{2 \varepsilon}{\sqrt{2\pi}} \int_0^1 t^{-1/2} \, dt = \frac{4 \varepsilon}{\sqrt{2\pi}}$'dir.
:::

::: solution exr:bpth-absolute-increments
1. Artımlar, bağımsız $Z_k \sim N(0, 1)$ ile $\sqrt{h_k} \, Z_k$'dir. Şimdi $\mathbb{E} \lvert Z_k \rvert = \sqrt{2/\pi}$ ve $\operatorname{Var} \lvert Z_k \rvert = 1 - \frac2\pi$'dir. Dolayısıyla ortalamaların toplamı $\sqrt{2/\pi} \sum_k \sqrt{h_k}$, varyansların toplamı $(1 - \frac2\pi) \sum_k h_k = (1 - \frac2\pi) t$'dir.
2. Cauchy-Schwarz eşitsizliği gereğince $\sum_k \sqrt{h_k} \le \sqrt{n \sum_k h_k} = \sqrt{nt}$'dir ve eşitlik yalnızca eşit uzunluklar için geçerlidir.
3. Ortalama $\sqrt{2/\pi} \cdot 2^{10} \approx 817.0$ ve standart sapma $\sqrt{1 - 2/\pi} \approx 0.603$'tür.
:::

::: solution exr:bpth-germ-past
$W_t = B_{s+t} - B_s$ ve $D = \mathbf{1}_A - \mathbb{P}(A \mid \mathcal{F}_s)$ olsun. $C \in \mathcal{F}_s$ ve $C' \in \sigma(W)$ olsun. $A \cap C$ olayı $\mathcal{F}_{s+}$'dadır ve @prop:bpth-markov gereğince $C'$'den bağımsızdır. Dolayısıyla
$$ \mathbb{P}(A \cap C \cap C') = \mathbb{P}(A \cap C) \, \mathbb{P}(C') = \mathbb{E}\big[\mathbb{P}(A \mid \mathcal{F}_s) \mathbf{1}_C\big] \, \mathbb{P}(C') = \mathbb{E}\big[\mathbb{P}(A \mid \mathcal{F}_s) \mathbf{1}_C \mathbf{1}_{C'}\big] , $$
ve $\mathbb{E}[D \, \mathbf{1}_{C \cap C'}] = 0$'dır. $C \cap C'$ olayları, $\Omega$'yı içeren ve $\sigma(B_t : t \ge 0)$'ı üreten bir π-sistemi oluşturur. $\mathbb{E}[D \, \mathbf{1}_G] = 0$ olan $G$ olayları bir λ-sistemi oluşturur, dolayısıyla $\sigma(B_t : t \ge 0)$'ın tamamını içerir. $D$ değişkeni bu σ-cebiri için ölçülebilirdir, dolayısıyla hemen hemen kesin olarak $D = 0$'dır. $A' = \{\mathbb{P}(A \mid \mathcal{F}_s) = 1\} \in \mathcal{F}_s$ koyun. Hemen hemen kesin olarak $\mathbf{1}_A = \mathbb{P}(A \mid \mathcal{F}_s) = \mathbf{1}_{A'}$'dür.

@ex:bpth-instant örneğindeki olayın olasılığı, $W$ için @cor:bpth-zeros-near-zero gereğince, $1$'dir. Dolayısıyla $A' = \Omega$ işe yarar.
:::

::: solution exr:bpth-sqrt-crossings
1. $B$ ve $-B$ için @ex:bpth-sqrt gereğince, hemen hemen kesin olarak $t \downarrow 0$ iken $B_t / \sqrt t$'nin üst limiti $\infty$ ve alt limiti $-\infty$'dur. Böyle sürekli bir yolu sabitleyin. $(0, \varepsilon)$ üzerinde $B_t / \sqrt t$ fonksiyonu süreklidir, üstten sınırlı değildir ve alttan sınırlı değildir. Ara değer teoremi gereğince her gerçek $c$ değerini alır.
2. $\alpha \ge \frac12$ ise $B_t / t^\alpha = t^{1/2 - \alpha} B_t / \sqrt t$'dir ve çarpan $t \le 1$ için en az $1$'dir. Dolayısıyla limitler yine $\pm \infty$'dur ve cevap aynıdır. $\alpha < \frac12$ ise @cor:bpth-local-lil gereğince hemen hemen kesin olarak $B_t / t^\alpha \to 0$'dır. Dolayısıyla hemen hemen kesin olarak denklemin her $(0, \varepsilon)$'da çözümleri yalnızca $c = 0$ için vardır.
:::

::: solution exr:bpth-add-function
1. $B + f$, $a < b$ olan bir $I = [a, b]$ aralığı üzerinde monoton olsun. $I$ üzerinde yol $B = (B + f) - f$'dir, yani monoton bir fonksiyon eksi iki artan fonksiyonun farkıdır. Bunların her birinin hemen hemen her anda türevi vardır (@thm:ldiff-monotone), dolayısıyla yolun en az bir anda türevi vardır. @thm:brown-nowhere-differentiable gereğince bunun olasılığı $0$'dır.
2. Uzunluğu pozitif olan bir aralık, uçları rasyonel olan bir aralık içerir, dolayısıyla sabit tutulan bir $I = [a, b]$'ye bakmak yeter. $A$, $B_u + f(u)$'nun rasyonel $u \in I$ üzerinde artan olması olayı ve $A'$, bağımsız $B'$ kopyası için aynı olay olsun. $A \cap A'$ üzerinde $B - B'$ farkı, $I$'nın rasyonel anları üzerinde iki artan fonksiyonun farkıdır. Dolayısıyla anları rasyonel olan bölüntüler üzerinden mutlak artım toplamları sınırlıdır ve süreklilik gereğince $I$ üzerindeki değişimi sonludur. Ama $(B - B') / \sqrt 2$ bir Brown hareketidir ve hemen hemen kesin olarak $I$ üzerindeki değişimi sonsuzdur. Demek ki $0 = \mathbb{P}(A \cap A') = \mathbb{P}(A)^2$'dir. Azalan durum, $-B$ ve $-f$ için artan durumdur.
:::

::: solution exr:bpth-exceptional-set
1. $L_s(\omega)$, $s$'deki üst limit olsun. Süreklilik gereğince bu, rasyonel $h \in (0, \frac1n)$ üzerinden supremumların $n$ üzerinden limitidir. @prop:bpth-zero-set ispatı gereğince her oran $(s, \omega)$'ya göre ölçülebilirdir ve $L$ de öyledir. Tonelli teoremi gereğince $E$'nin beklenen ölçüsü $\int_0^\infty \mathbb{P}(L_s \ne 1) \, ds = 0$'dır. Her $s$ yerel maksimumunda $L_s \le 0$'dır, dolayısıyla $E$, yerel maksimumların anlarını içerir ve bunlar @prop:bpth-local-maxima gereğince hemen hemen kesin olarak yoğundur.
2. Hemen hemen kesin olarak $1$'dir. $u \le s$ için $R_u = B_s - B_{s - u}$ ve $u > s$ için $R_u = B_u$ olsun. İki parça $u = s$'de, $B_0 = 0$ gereğince, uyuşur, dolayısıyla $R$ süreklidir. $u \le s < v$ için kovaryans $s - (s - u) = u$'dur ve $u, v \le s$ için, @prop:bpth-local-maxima ispatındaki gibi, $\min(u, v)$'dir. Dolayısıyla $R$ bir Brown hareketidir ve @cor:bpth-local-lil ona $0$ anında uygulanır.
:::

::: solution exr:bpth-p-variation
$t$, $2^{-m}$'nin bir katı ve $n \ge m$ iken, normalleştirilmiş toplamın $2^n t$ bağımsız $2^{-n} \lvert Z \rvert^p$ terimi vardır. Ortalaması $t \, \mathbb{E} \lvert Z \rvert^p$ ve varyansı $2^{-n} t \operatorname{Var} \lvert Z \rvert^p$'dir. Chebyshev eşitsizliği ve birinci Borel-Cantelli lemması gereğince hemen hemen kesin olarak, bütün dyadik $t$'ler için birden, ortalamasına yakınsar. $V^p_n(t)$, $t$'ye göre arttığından, bütün $t$'ler için limit @prop:bpth-infinite-variation içindeki gibi çıkar.

Dolayısıyla $V^p_n(1)$, $2^{n(1 - p/2)} \, \mathbb{E} \lvert Z \rvert^p$ gibi davranır. Hemen hemen kesin olarak $p < 2$ için $\infty$'a ıraksar, $p = 2$ için $1$'e ve $p > 2$ için $0$'a yakınsar.
:::

::: solution exr:bpth-tail
1. $W_0 = 0$ ve $t > 0$ için $W_t = t B_{1/t}$ olsun. Bu bir Brown hareketidir ve hemen hemen kesin olarak $t \downarrow 0$ iken $W_t \to 0$'dır. Bunun geçerli olmadığı sıfır olasılıklı olayı $\Omega$'dan çıkarın. $t > 0$ için $B_u$, $u \ge t$, değişkenleri ile $W_v$, $0 < v \le \frac1t$, değişkenleri birbirini belirler. Dolayısıyla $\mathcal{T}$, $W$'nin $\mathcal{F}_{0+}$ filiz σ-cebiridir ve @thm:bpth-blumenthal uygulanır.
2. $c > 0$ olsun. $\{B_n > c \sqrt n \text{, sonsuz sayıda } n \text{ için}\}$ olayı $\mathcal{T}$'dedir. Olasılığı en az $\limsup_n \mathbb{P}(B_n > c \sqrt n) = \mathbb{P}(Z > c) > 0$'dır, dolayısıyla $1$'dir. $c = 1, 2, \ldots$ alın. $-B$ için aynısı, istenildiği kadar büyük anlarda negatif değerler verir ve işaretlerin arasında sıfırlar bulunur.
3. Evet: her $t$ için $n < t$ sayılarının önemi yoktur. $c = 0$ ile 2. maddenin gerekçesi gereğince olasılık $1$'dir.
:::

::: solution exr:bpth-modulus-intervals
1. $l = b - a$ olsun. $W_u = l^{-1/2} (B_{a + lu} - B_a)$ süreci bir Brown hareketidir ve $\omega^W$, $[0, 1]$ üzerinde $W$'ye ait olmak üzere, $\omega_{a,b}(h) = \sqrt l \, \omega^W(h/l)$'dir. @thm:bpth-levy-modulus gereğince hemen hemen kesin olarak $\omega^W(h/l) / g(h/l) \to 1$'dir. Ayrıca $\sqrt l \, g(h/l) / g(h) = \sqrt{\log(l/h) / \log(1/h)} \to 1$'dir.
2. Hemen hemen kesin olarak madde 1 bütün rasyonel $0 \le a < b$ için geçerlidir. $0 \le a < b$ gerçek olsun. $[a, b]$'de rasyonel $a' < b'$ ve $0 \le a'' \le a$, $b'' \ge b$ olan rasyonel $a'' < b''$ seçin. O zaman $\omega_{a',b'} \le \omega_{a,b} \le \omega_{a'',b''}$'dür ve iki sınır da $g$'ye bölündüğünde $1$'e yakınsar.
3. Hayır. Sabit tutulan bir $h$ için, $k = 0, 1, \ldots$ olmak üzere $[kh, (k+1)h]$ üzerindeki artımlar bağımsızdır ve hepsinin normal dağılımı aynıdır, dolayısıyla hemen hemen kesin olarak sınırsızdır. Hemen hemen kesin olarak supremum her $h = \frac1n$ için sonsuzdur.
:::

::: solution exr:bpth-lil-plane
1. Bir $v$ birim vektörü için $\langle v, B \rangle$ süreci, kovaryansı $\min(s, t)$ ve yolları sürekli olan bir Gauss sürecidir, dolayısıyla bir Brown hareketidir. $v = (1, 0, \ldots, 0)$ ile @thm:bpth-lil alt sınırı verir, çünkü $\lvert B_t \rvert \ge B^1_t$'dir. Üst sınır için $0 < \eta < 1$ olsun. Birim küre kompakttır, dolayısıyla birim vektörlerin öyle bir sonlu $F$ kümesi vardır ki her $x$ birim vektörü için $\lvert x - v \rvert \le \eta$ olan bir $v \in F$ bulunur. O zaman $\langle v, x \rangle = 1 - \frac12 \lvert x - v \rvert^2 \ge 1 - \frac12 \eta^2$'dir. Dolayısıyla $\lvert B_t \rvert \le (1 - \frac12 \eta^2)^{-1} \max_{v \in F} \langle v, B_t \rangle$'dir. Hemen hemen kesin olarak yasa sonlu sayıdaki $v \in F$ için geçerlidir, dolayısıyla üst limit en çok $(1 - \frac12 \eta^2)^{-1}$'dir. $\eta = \frac1k$, $k = 2, 3, \ldots$ alın.
2. Hemen hemen kesin olarak madde 1 geçerlidir ve iddia, birim vektörlerin sayılabilir yoğun bir kümesindeki bütün $v$'ler için geçerlidir. $u$ bir birim vektör ve $v$ bu kümede $\lvert u - v \rvert \le \eta$ olan bir vektör olsun. O zaman $\lvert \langle u, B_t \rangle - \langle v, B_t \rangle \rvert \le \eta \lvert B_t \rvert$'dir, dolayısıyla iki üst limit en çok $\eta$ farklıdır. $\eta \to 0$ alın.
:::

::: solution exr:bpth-distinct-maxima
1. @prop:bpth-local-maxima ispatı gereğince hemen hemen kesin olarak bütün rasyonel $a < b < c < d$ için $M_{a,b} \ne M_{c,d}$'dir. $s < t$ yerel maksimumlar olsun. $[a, b]$ üzerinde $B \le B_s$ ve $[c, d]$ üzerinde $B \le B_t$ olacak biçimde rasyonel $a < s < b < c < t < d$ seçin. O zaman $B_s = M_{a,b} \ne M_{c,d} = B_t$'dir.
2. Rasyonel $0 < a < b$ için $M_{a,b} = B_a + (M_{a,b} - B_a)$'dır ve bu, iki bağımsız değişkenin toplamıdır. Birincisinin dağılımı normaldir, dolayısıyla $\mathbb{P}(M_{a,b} = 0) = 0$'dır. Hemen hemen kesin olarak bu, bütün rasyonel $0 < a < b$ için geçerlidir ve her yerel maksimum böyle bir $M_{a,b}$'dir. Minimumlar için $-B$'yi alın.
3. Yol bir $t > 0$ sıfırının bir komşuluğunda en az $0$ olsaydı $t$, değeri $0$ olan bir yerel minimum olurdu. Orada en çok $0$ olsaydı $t$, değeri $0$ olan bir yerel maksimum olurdu. İkisi de 2. maddeyle çelişir.
:::

::: solution exr:bpth-dvoretzky1961
1. Simetri gereğince $u_n$, $S_0, \ldots, S_n$'nin maksimumunun $0$ olması olasılığıdır. @thm:brown-walk-reflection gereğince bu, $\mathbb{P}(S_n = 0) + \mathbb{P}(S_n = 1)$'dir. $n = 2m$ için bu $\binom{2m}{m} 4^{-m}$'dir. $n = 2m - 1$ için $\binom{2m-1}{m} 2^{-(2m-1)} = \binom{2m}{m} 4^{-m}$'dir, dolayısıyla $u_{2m-1} = u_{2m}$'dir. @lem:markov-central-binomial gereğince $\frac{1}{2 \sqrt m} \le u_{2m} \le \frac{1}{\sqrt{2m + 1}}$'dir. İki durum da sınırları sağlar ve $u_0 = 1$ de sağlar.
2. $n = 1$ için iki tarafın farkı $\frac14 (f(1) - f(-1)) (g(1) - g(-1)) \ge 0$'dır. $n > 1$ için son işareti sabitleyin. Tümevarımla $\mathbb{E}[fg \mid x_n] \ge \mathbb{E}[f \mid x_n] \, \mathbb{E}[g \mid x_n]$'dir. İki çarpan $x_n$'nin artan fonksiyonlarıdır ve $n = 1$ durumu adımı bitirir. $\{S_j \ge 0 \text{, } j \le l \text{ için}\}$ ve $\{S_l - S_j \ge 0 \text{, } j \le l \text{ için}\}$ olayları adımlara göre artandır. İkisinin de olasılığı $u_l$'dir; ikincisi için adımları geriye doğru okuyun. Kesişimleri söz konusu olaydır.
3. $K$, $S_0, \ldots, S_{2n}$'nin artış noktalarının sayısı olsun. @lem:bpth-one-on-average içindeki gibi $k$, $u_k u_{2n-k}$ olasılıkla bir artış noktasıdır. Dolayısıyla
$$ \mathbb{E}[K] \le \sum_{k=0}^{2n} \frac{1}{\sqrt{(k+1)(2n-k+1)}} \le \frac{2}{\sqrt{n+1}} \sum_{k=0}^{n} \frac{1}{\sqrt{k+1}} \le 4 . $$
$F$ ilk artış noktası ve $k \le n$ olsun. $\{F = k\}$ olayı, $i \le k$ için $S_i \le S_k$ olduğunu, hiçbir $i < k$'nin $S_0, \ldots, S_k$'nin bir artış noktası olmadığını ve $j \ge k$ için $S_j \ge S_k$ olduğunu söyler. İlk iki koşul, ilk $k$ adımın bir $D_k$ olayını tanımlar ve sonuncunun olasılığı $u_{2n-k}$'dir. $0 \le m \le n$ olsun. $D_k$ gerçekleşirse, yürüyüş $k$'den $k + m$'ye kadar $S_k$ ile $S_{k+m}$ arasında kalırsa ve sonra $S_{k+m}$'de ya da onun üstünde kalırsa $F = k$'dir ve $k + m$ bir artış noktasıdır. 2. madde gereğince bunun olasılığı en az şudur:
$$ \mathbb{P}(D_k) \, u_m^2 \, u_{2n-k-m} \ge \mathbb{P}(D_k) \, u_m^2 \, u_{2n-k} = \mathbb{P}(F = k) \, u_m^2 . $$
$k \le n$ ve $m \le n$ üzerinden toplayın. Bu, $\mathbb{E}[K] \ge p_n \sum_{m=0}^{n} u_m^2 \ge \frac{p_n}{2} \sum_{m=0}^{n} \frac{1}{m+1} \ge \frac{p_n}{2} \log n$ verir. Dolayısıyla $p_n \le 8 / \log n$'dir.
4. $H$, en az bir $t \in (0, \frac13]$ için, $u \in [0, t]$ olduğunda $B_u \le B_t$ ve $v \in [t, 1]$ olduğunda $B_v \ge B_t$ olması olayı olsun. $H$'nin sıfır olasılıklı bir olayın içinde olduğunu gösteriyoruz. $n \ge 2$ ve $r = \sqrt{5/(12 n)}$ olsun ve $S_m = B_{T_m}/r$ olsun. Ölçekleme gereğince $T_m$'nin dağılımı, $r^2$ kere $(-1, 1)$'den çıkış zamanının $m$ bağımsız kopyasının toplamınınkidir; bu çıkış zamanının ortalaması @prop:brown-exit gereğince $1$'dir. Büyük sayılar yasası gereğince $n \to \infty$ iken olasılıkta $T_n \to \frac{5}{12}$ ve $T_{2n} \to \frac56$'dır. Dolayısıyla $T_n > \frac13$ ve $T_{2n} < 1$, $1$'e yakınsayan bir olasılıkla geçerlidir.

Bu iki eşitsizlik ve $H$ geçerli olsun ve $x = B_t / r$ koyun. $m$, $T_m \le t$ olan son indis olsun, dolayısıyla $m < n$'dir. O zaman $j \le m$ için $S_j \le x$ ve $m < j \le 2n$ için $S_j \ge x$'tir. Özel olarak $S_m \le x \le S_{m+1} = S_m + 1$'dir. $x < S_m + 1$ ise $j \le m$ olan $S_j$ tam sayıları en çok $S_m$'dir ve sonrakiler en az $x \ge S_m$'dir. Dolayısıyla $m$, $S_0, \ldots, S_{2n}$'nin bir artış noktasıdır. $x = S_m + 1$ ise $m + 1$ bir artış noktasıdır. İki durumda da en çok $n$ olan bir indiste bir artış noktası vardır. Dolayısıyla $H$, olasılığı en çok $p_n + \mathbb{P}(T_n \le \frac13) + \mathbb{P}(T_{2n} \ge 1)$ olan bir olayın içindedir ve bu $0$'a yakınsar.

Rasyonel $0 \le q < q'$ için kaydırma ve ölçekleme bunu $[q, q']$'ye taşır: hemen hemen kesin olarak, $[q, t]$ üzerinde $B_u \le B_t$ ve $[t, q']$ üzerinde $B_v \ge B_t$ olan hiçbir $t \in (q, q + \frac13 (q' - q)]$ yoktur. $t$, yolun $\varepsilon$ ile bir artış noktasıysa rasyonel bir $q' \in (t, t + \varepsilon)$ ve sonra rasyonel bir $q \in (t - \varepsilon, t)$'yi $t$'ye, $t - q \le \frac13 (q' - q)$ olacak kadar yakın seçin. Bu $t$ böyle bir andır. Sayılabilir sayıda $(q, q')$ ikilisi vardır, dolayısıyla hemen hemen kesin olarak yolun hiçbir artış noktası yoktur.
:::

::: solution exr:bpth-levy1948
1. $x_n = \lambda \sqrt{2 n \log 2}$ ve $q_n = 2 \, \mathbb{P}(Z \ge x_n)$ olsun. Büyük $n$ için $N_n$, ortalaması $q_n$ olan $\lvert J \rvert 2^n$ bağımsız göstergenin toplamıdır. @lem:bpth-tails gereğince $2^{-n \lambda^2} / (\sqrt{2\pi} \, x_n) \le q_n \le 2^{-n \lambda^2}$'dir. Dolayısıyla $\frac1n \log_2 \mathbb{E}[N_n] \to 1 - \lambda^2 > 0$'dır. $N_n$'nin varyansı en çok $\mathbb{E}[N_n]$'dir ve Chebyshev eşitsizliği $\mathbb{P}(\lvert N_n - \mathbb{E} N_n \rvert > \frac12 \mathbb{E} N_n) \le 4 / \mathbb{E}[N_n]$ verir. Bunun toplamı sonludur. Dolayısıyla hemen hemen kesin olarak bütün büyük $n$'ler için $\frac12 \mathbb{E} N_n \le N_n \le \frac32 \mathbb{E} N_n$'dir ve bu, limiti verir.
2. Hemen hemen kesin olarak, bütün dyadik $J$'ler ve bütün $\lambda = 1 - \frac1i$, $i = 2, 3, \ldots$ için $N_n \to \infty$'dur. @thm:bpth-levy-modulus teoreminin de geçerli olduğu böyle sürekli bir yolu ve bir $I \subseteq [0, 1]$ açık aralığını sabitleyin. $J_1 \subseteq I$, üzerinde $g(t'' - t')$'nün $t'' - t'$ ile arttığı kapalı bir dyadik aralık olsun. $J_i$ verildiğinde, düzeyi en az $i$ olan ve $\lvert B_{b_i} - B_{a_i} \rvert \ge (1 - \frac{1}{i+1}) g(b_i - a_i)$ koşulunu sağlayan bir $[a_i, b_i] \subseteq J_i$ adımı vardır. Süreklilik gereğince, bütün $s \in J_{i+1}$ için $\lvert B_{b_i} - B_s \rvert \ge (1 - \frac2{i+1}) g(b_i - a_i)$ olan kapalı bir dyadik $J_{i+1} \subseteq [a_i, b_i)$ aralığı vardır. $t$ bütün $J_i$'lerde olsun ve $h_i = b_i - t$ olsun. O zaman $0 < h_i \le b_i - a_i \to 0$ ve $\lvert B_{t + h_i} - B_t \rvert \ge (1 - \frac{2}{i+1}) g(h_i)$'dir. Dolayısıyla $t$'deki üst limit en az $1$'dir ve @thm:bpth-levy-modulus gereğince en çok $1$'dir. Her açık aralık böyle bir $t$ içerir, dolayısıyla bu anlar yoğundur.
3. Burada $g(h) / \sqrt{2 h \log \log(1/h)} = \sqrt{\log(1/h) / \log \log (1/h)} \to \infty$'dur. Dolayısıyla bu anlarda $\lvert B_{t+h} - B_t \rvert / \sqrt{2 h \log \log(1/h)}$ sınırsızdır ve @cor:bpth-local-lil içindeki yasa orada geçerli değildir. Bu anların kümesi, iki limit için @exr:bpth-exceptional-set alıştırmasının gerekçesi gereğince, hemen hemen kesin olarak sıfır ölçülü bir kümedir.
:::

::: solution exr:bpth-compute
1. @fig:bpth-modulus içindeki, $1$'den $5$'e kadar olan numpy tohumlarıyla elde edilen beş yol için oranların bazıları şunlardır:

| tohum | $k = 4$ | $k = 8$ | $k = 12$ | $k = 16$ | $k = 20$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $1.041$ | $1.166$ | $1.047$ | $1.064$ | $0.957$ |
| $2$ | $1.248$ | $1.048$ | $1.019$ | $0.981$ | $1.063$ |
| $3$ | $0.950$ | $1.144$ | $1.187$ | $0.994$ | $1.066$ |
| $4$ | $1.424$ | $1.138$ | $1.115$ | $1.010$ | $0.876$ |
| $5$ | $1.324$ | $1.021$ | $0.968$ | $1.016$ | $0.915$ |

2. $k = 20$ için maksimum $2^{20}$ bağımsız adım üzerindendir ve $g(h)/\sqrt h = \sqrt{40 \log 2} = 5.2655$'tir. Olasılık $1 - (1 - \mathbb{P}(\lvert Z \rvert > 5.2655))^{2^{20}} = 0.136$'dır. Tabloda beş yoldan ikisi $1$'i aşar.
:::

::: solution exr:bpth-lean
Birinci ifade Mathlib'in lemmasıdır. İkincisi, $c^{-1/2} = 3$ olan $c = \frac19$ durumudur.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) (c : ℝ≥0) (hc : c ≠ 0) :
    IsBrownianReal (fun t ω ↦ (√c)⁻¹ * B (c * t) ω) P :=
  hB.smul hc

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (fun t ω ↦ 3 * B (t / 9) ω) P := by
  have h := hB.smul (c := 1 / 9) (by norm_num)
  have h3 : √((1 / 9 : ℝ≥0) : ℝ) = 3⁻¹ := by
    rw [Real.sqrt_eq_iff_mul_self_eq] <;> norm_num
  convert h using 4 with t ω
  · rw [h3, inv_inv]
  · rw [one_div, div_eq_inv_mul]
```
:::

::: solution exr:bpth-median
1. $q_n = \mathbb{P}(\lvert Z_1 \rvert > m_n)$ olsun. O zaman $(1 - q_n)^n = \frac12$'dir, dolayısıyla $q_n = 1 - 2^{-1/n}$ ve $n q_n \to \log 2$'dir.
2. $m_n \to \infty$'dur ve @lem:bpth-tails gereğince $q_n = \sqrt{2/\pi} \; m_n^{-1} e^{-m_n^2/2} (1 + o(1))$'dir. Madde 1'de logaritma alın: $\frac12 m_n^2 + \log m_n = \log n + O(1)$. Dolayısıyla $m_n^2 \sim 2 \log n$ ve $\log m_n = \frac12 \log \log n + O(1)$'dir. Bunu yerine koyarak $m_n^2 = 2 \log n - \log \log n + O(1)$ elde edin. $2 \log n$'ye bölün ve karekök alın.
3. $n = 2^{20}$ için $\log n = 13.863$ ve $\log \log n = 2.629$'dur, dolayısıyla son terimi olmadan formül $0.953$ verir. Kesin oran $0.944$'tür. $0.009$ farkı $1 / \log n = 0.072$'den küçüktür.
:::

::: solution exr:bpth-sparse-lil
1. $\varepsilon > 0$ olsun. @lem:bpth-tails gereğince büyük $n$ için $\mathbb{P}(B_{t_n} > (1 + \varepsilon) \sqrt{2 t_n \log n}) \le n^{-(1 + \varepsilon)^2}$'dir. Birinci Borel-Cantelli lemması üst limitin hemen hemen kesin olarak en çok $1$ olduğunu gösterir ve aynısı $-B$ için de geçerlidir. Alt sınır için $D_n = B_{t_n} - B_{t_{n-1}}$ olsun. Bunlar bağımsızdır ve varyansları $t_n (1 - \theta_n)$'dir; burada $\theta_n = t_{n-1}/t_n = 2^{-2^{n-1}} \to 0$'dır. @lem:bpth-tails gereğince bir $c > 0$ sabiti ve büyük $n$ için $\mathbb{P}(D_n \ge \sqrt{2 (1 - \theta_n) t_n \log n}) \ge c / (n \sqrt{\log n})$'dir. Bunun toplamı sonsuzdur, dolayısıyla hemen hemen kesin olarak olay sonsuz kez gerçekleşir. $-B$ için sınır gereğince hemen hemen kesin olarak büyük $n$ için $B_{t_{n-1}} \ge -2 \sqrt{2 t_{n-1} \log n} = -2 \sqrt{\theta_n} \sqrt{2 t_n \log n}$'dir. İkisini toplayın.
2. $\log \log t_n = n \log 2 + \log \log 2$'dir, dolayısıyla $\sqrt{\log n / \log \log t_n} \to 0$'dır. $B$ ve $-B$ için madde 1 gereğince oran hemen hemen kesin olarak $0$'a yakınsar. Teorem bütün büyük zamanlar hakkındadır. Yol, $t_n$'lerin arasındaki rastgele anlarda $\psi(t)$'nin yakınına gelir ve seyrek dizi, hemen hemen kesin olarak, bir $n$'den itibaren bu anları kaçırır.
:::
