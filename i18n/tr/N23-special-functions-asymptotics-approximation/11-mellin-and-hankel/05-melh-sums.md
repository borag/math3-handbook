---
title: Harmonik toplamlar
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/05-melh-sums.md
source_hash: "c648399b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Genleşmelerin bir toplamı için bir çarpım

$g$, $(0, \infty)$ üzerinde bir fonksiyon olsun ve sonlu ya da sayılabilir bir kümedeki $k$'ler için $\lambda_k \in \mathbb{C}$ ve $\mu_k > 0$ olsun.
$$ G(x) = \sum_k \lambda_k \, g(\mu_k x) $$ {#eq:melh-harmonic-sum}
toplamına, *taban fonksiyonu* $g$, *genlikleri* $\lambda_k$ ve *frekansları* $\mu_k$ olan bir **harmonik toplam** (harmonic sum) denir. @sec:melh-opening kısmındaki $D(x)$ toplamında $g(x) = e^{-x}$, $\lambda_n = d(n)$ ve $\mu_n = n$'dir. Mellin dönüşümü $g$'yi $\lambda_k$ ve $\mu_k$ sayılarından ayırır. Sayılar bir Dirichlet serisine girer.

::: theorem thm:melh-harmonic (Bir harmonik toplamın dönüşümü) {lean="none: Mathlib has the transform of a sum of exponentials as hasSum_mellin; the general base function comes with the Lean file of the volume"}
$g$, $(0, \infty)$ üzerinde yerel integrallenebilir olsun ve $\sigma$ şu koşulları sağlayan bir gerçek sayı olsun:
$$ \int_0^\infty |g(x)| \, x^{\sigma - 1} \, dx < \infty , \qquad \sum_k |\lambda_k| \, \mu_k^{-\sigma} < \infty . $$ {#eq:melh-harmonic-condition}

1. @eq:melh-harmonic-sum serisi hemen her $x > 0$ için mutlak yakınsar ve $G^*(s)$, $\operatorname{Re} s = \sigma$ için mutlak yakınsar. Orada
$$ G^*(s) = \Lambda(s) \, g^*(s) , \qquad \Lambda(s) = \sum_k \lambda_k \, \mu_k^{-s} . $$ {#eq:melh-harmonic}
2. $g$ ayrıca sürekliyse ve bütün $x > 0$ için $|g(x)| \le C x^{-\sigma}$ ise, seri her $x > 0$ için mutlak yakınsar ve $G$ süreklidir.
:::

::: proof
*Madde 1.* $y = \mu_k x$ değişken değiştirmesi $\int_0^\infty |g(\mu_k x)| \, x^{\sigma - 1} \, dx = \mu_k^{-\sigma} \int_0^\infty |g(y)| \, y^{\sigma - 1} \, dy$ verir. Demek ki @thm:fub-tonelli gereğince
$$ \int_0^\infty \sum_k |\lambda_k \, g(\mu_k x)| \, x^{\sigma - 1} \, dx = \sum_k |\lambda_k| \, \mu_k^{-\sigma} \int_0^\infty |g(y)| \, y^{\sigma - 1} \, dy < \infty . $$
Dolayısıyla seri hemen her yerde mutlak yakınsar. @thm:fub-fubini gereğince terim terim integral alabiliriz ve $g(\mu_k x)$ için kural @eq:melh-harmonic eşitliğini verir.

*Madde 2.* $x \ge \alpha > 0$ için $|\lambda_k \, g(\mu_k x)| \le C \, |\lambda_k| \, \mu_k^{-\sigma} \max(\alpha^{-\sigma}, x^{-\sigma})$'dır. Demek ki her $[\alpha, \beta]$ aralığında serinin yakınsak bir majorantı vardır ve toplamı süreklidir.
:::

Koşullar bir $(a, b)$ aralığındaki bütün $\sigma$'lar için sağlanıyorsa, $a < \operatorname{Re} s < b$, $G$'nin temel şeridinin içindedir. O zaman $\Lambda(s) g^*(s)$ çarpımı düşey doğrular üzerinde yeterince küçükse @thm:melh-converse, $G$'ye uygulanabilir. $\mu_n = n$ ve $\lambda_n = 1$ için $\Lambda = \zeta$'dır ve N8'in @exr:psum-zeta-general alıştırması bu durumu çift Schwartz fonksiyonları için içerir.

$\zeta$ için sınır Bölüm 2'den gelir. Her $m \ge 1$ tam sayısı için şunu sağlayan bir $K_m$ sabiti vardır:
$$ |\zeta(s)| \le K_m \, |s|^{2m} \qquad \text{şunlar için: } \tfrac32 - 2m \le \operatorname{Re} s \le 2 , \; |\operatorname{Im} s| \ge 1 . $$ {#eq:melh-zeta-bound}
@thm:eums-zeta teoremini $N = 1$ ile alın. İlk toplam boştur. $\frac12$ ve $\frac{1}{s - 1}$ terimleri modülce en çok 1'dir. $(s)_{2j-1}$ ve $(s)_{2m}$ çarpımları $s$'nin en çok $2m$. dereceden polinomlarıdır ve $|s| \ge 1$'dir. İntegralde, @eq:eums-bernoulli-size gereğince, $|\tilde B_{2m}(x) \, x^{-s-2m}| \le |B_{2m}| \, x^{-3/2}$'dir. Demek ki her terim en çok bir sabit çarpı $|s|^{2m}$'dir.

## Bölenler üzerindeki toplamlar

::: proposition prop:melh-divisors (Bölenler üzerindeki toplam) {lean="none: Mathlib has no expansion of a Lambert series at 0"}
$x \to 0+$ iken
$$ \sum_{n=1}^\infty d(n) \, e^{-nx} = \frac{\gamma - \ln x}{x} + \frac14 - \frac{x}{144} + O(x^3) . $$ {#eq:melh-divisors}
:::

::: proof
$g(x) = e^{-x}$, $\lambda_n = d(n)$, $\mu_n = n$ olsun. Her $\sigma > 1$ için @thm:melh-harmonic teoreminin iki koşulu da sağlanır ve $e^{-x} \le C_\sigma x^{-\sigma}$'dır. Demek ki $D$ süreklidir ve @eq:melh-divisor-transform içindeki gibi, $\operatorname{Re} s > 1$ için $D^*(s) = \Gamma(s) \zeta(s)^2$'dir. $\Gamma(s) \zeta(s)^2$ fonksiyonu düzlemde meromorftur. @thm:melh-converse teoreminin koşullarını $M = \frac72$ ve $c = 2$ ile kontrol edelim.

*Kutuplar.* $-\frac72 \le \operatorname{Re} s \le 2$'de kutuplar yalnızca $1$, $0$, $-1$, $-2$ ve $-3$'te olabilir. Hiçbiri $\operatorname{Re} s = -\frac72$ doğrusu üzerinde değildir. $s = -2$'de kutup yoktur, çünkü $\zeta(s)^2$'nin orada bir sıfırı vardır.

*Büyüklük.* $t = \operatorname{Im} s$ olmak üzere, $m = 3$ ile @eq:melh-zeta-bound gereğince, $-\frac72 \le \operatorname{Re} s \le 2$ ve $|t| \ge 1$ için $|\zeta(s)|^2 \le K_3^2 \, |s|^{12}$'dir. @cor:eums-vertical gereğince aynı bölgede $|\Gamma(s)| \le K |t|^{3/2} e^{-\pi|t|/2}$'dir. Çarpım en çok bir sabit çarpı $|s|^{-2}$'dir.

Demek ki $D(x)$, $1$, $0$, $-1$ ve $-3$'teki rezidülerin toplamı artı $O(x^{7/2})$'dir. İlk üçü @sec:melh-opening kısmındadır. Sonuncusu $-\frac{x^3}{86400}$'dür ve hatayla birlikte $O(x^3)$'tür.
:::

Daha büyük $M$ ile daha çok terim elde ederiz. $j \ge 1$ için $1 - 2j$'deki kutup, $\zeta(1 - 2j) = -\frac{B_{2j}}{2j}$ ile, $-\frac{1}{(2j - 1)!} \big( \frac{B_{2j}}{2j} \big)^2 x^{2j-1}$ terimini verir. Her sabit $x$ için bu terimler modülce $\infty$'a ıraksar, çünkü $|B_{2j}|$, $\frac{2 \, (2j)!}{(2\pi)^{2j}}$ gibi büyür. Demek ki bütün rezidülerin toplamı ıraksar. Açılım, @def:asxp-expansion anlamında asimptotiktir ve @thm:melh-converse onu yalnızca her sonlu $M$ için verir.

::: example ex:melh-theta (İki terimli bir toplam)
$G(x) = \sum_{n \ge 1} e^{-n^2 x}$ olsun. Burada $g(x) = e^{-x}$, $\lambda_n = 1$ ve $\mu_n = n^2$'dir, dolayısıyla $\Lambda(s) = \zeta(2s)$ ve
$$ G^*(s) = \Gamma(s) \, \zeta(2s) \qquad (\operatorname{Re} s > \tfrac12) . $$
$\zeta(2s)$ çarpanının $\frac12$'de, rezidüsü $\frac12$ olan bir kutbu vardır. $\Gamma(s)$ çarpanının $0, -1, -2, \dots$'de kutupları vardır, ama $\zeta(-2) = \zeta(-4) = \dots = 0$'dır, dolayısıyla yalnızca $s = 0$ kalır. Sınırlar, her $M$ için, son ispattaki gibidir. $\Gamma(\frac12) = \sqrt\pi$ ve $\zeta(0) = -\frac12$ ile
$$ \sum_{n=1}^\infty e^{-n^2 x} = \frac12 \sqrt{\frac{\pi}{x}} - \frac12 + O(x^M) \qquad \text{şunların her biri için: } M > 0 . $$ {#eq:melh-theta}
Sonraki bütün terimler 0'dır. $x = \frac12$ için toplam $0.7533141440$'tır ve iki terim $0.7533141373$ verir. Neyin eksik olduğunu teta fonksiyonunun dönüşümü (@prop:gz-theta) söyler: $\theta(\frac x\pi) = 1 + 2 G(x)$ ile hata $\sqrt{\pi/x} \, \sum_{n \ge 1} e^{-\pi^2 n^2/x}$'tir. $x = \frac12$ için bu $6.7 \cdot 10^{-9}$'dur. $x$'in her kuvvetinden küçüktür ve hiçbir kutup onu gösteremez.
:::

*Pürüzsüz kesmeler.* @thm:smby-smooth-cutoff içindeki $-\frac{1}{12}$ sayısının kökeni aynıdır. $\eta$, $[0, \infty)$ üzerinde kompakt destekli ve $\eta(0) = 1$ olan pürüzsüz bir fonksiyon olsun ve $x = \frac1N$ olsun. $\sum n \, \eta(nx)$ toplamının dönüşümü $\operatorname{Re} s > 2$ için $\zeta(s - 1) \, \eta^*(s)$'dir. $\zeta(s - 1)$'in 2'deki kutbu $\eta^*(2) \, x^{-2} = N^2 \int_0^\infty y \, \eta(y) \, dy$ verir. @thm:melh-direct gereğince $\eta^*$'ın $s = -k$'de, rezidüsü $\frac{\eta^{(k)}(0)}{k!}$ olan basit bir kutbu vardır. Demek ki $0$'daki kutup $\zeta(-1) = -\frac{1}{12}$, $-1$'deki kutup $\zeta(-2) \, \eta'(0) \, x = 0$ ve $-2$'deki kutup $\zeta(-3) \, \frac{\eta''(0)}{2} \, x^2 = \frac{\eta''(0)}{240 N^2}$ verir. Bunlar Bölüm 3'teki teoremin terimleridir. Her terim bir kutba aittir.

## Salınan bir toplam

Düşey bir doğru üzerindeki kutuplar, azalmayan ve yakınsamayan bir terim verir.

::: example ex:melh-binary (İkili bir toplam)
$x > 0$ ve
$$ B(x) = \sum_{k=0}^\infty \big( 1 - e^{-x/2^k} \big) . $$ {#eq:melh-binary-sum}
olsun. Terimlerin yaklaşık $\log_2 x$ tanesi 1'e yakındır, dolayısıyla $B(x)$, $\log_2 x = \frac{\ln x}{\ln 2}$ gibi büyür. $x \to \infty$ iken geri kalanı arıyoruz.

*Dönüşüm.* $g(x) = 1 - e^{-x}$ olsun. $0 \le g(x) \le \min(1, x)$ olduğundan dönüşümü $-1 < \operatorname{Re} s < 0$ için yakınsar. $x g'(x) = x e^{-x}$ fonksiyonunun dönüşümü $\Gamma(s + 1)$'dir, dolayısıyla $g^*(s) = -\frac{\Gamma(s + 1)}{s} = -\Gamma(s)$'dir. $\mu_k = 2^{-k}$ ile, $\operatorname{Re} s < 0$ için $\Lambda(s) = \sum_{k \ge 0} 2^{ks} = \frac{1}{1 - 2^s}$'dir. @thm:melh-harmonic gereğince $B$ süreklidir ($\min(1, x) \le x^{1/2}$ olduğundan 2. maddede $\sigma = -\frac12$ alın) ve
$$ B^*(s) = -\frac{\Gamma(s)}{1 - 2^s} \qquad (-1 < \operatorname{Re} s < 0) . $$
$B$ sürekli olduğundan ve $B^*$, $\operatorname{Re} s = -\frac12$ üzerinde üstel olarak azaldığından, @thm:melh-inversion bu doğru üzerinde uygulanabilir.

*Kutuplar.* $x \to \infty$ için doğruyu sağa, $\operatorname{Re} s = 1$'e kaydırırız. Payda, $j \in \mathbb{Z}$ ile $\chi_j = \frac{2\pi i j}{\ln 2}$ noktalarında 0'dır. Bunlar sonsuz sayıdadır, dolayısıyla @thm:melh-converse bu hâliyle uygulanamaz. Ama dikdörtgenin yatay kenarlarını iki kutbun tam ortasında, $\operatorname{Im} s = \pm \frac{(2n + 1)\pi}{\ln 2}$'de seçebiliriz. Orada $2^s = -2^{\operatorname{Re} s}$'dir, dolayısıyla $|1 - 2^s| > 1$'dir ve $\Gamma(s)$ çarpanı kenarlar üzerindeki integralleri $n \to \infty$ iken 0'a yakınsatır. $|\Gamma(\chi_j)|$, $|j|$'ye göre üstel olarak azaldığından (@cor:eums-vertical), rezidüler mutlak yakınsar.

*Rezidüler.* $s = 0$'da $1 - 2^s = -s \ln 2 \, (1 + \frac{s \ln 2}{2} + O(s^2))$ ve $\Gamma(s) = \frac1s - \gamma + O(s)$'dir. Demek ki $B^*(s) x^{-s}$ şudur:
$$ \frac{1}{\ln 2} \cdot \frac{1}{s^2} \Big( 1 - \gamma s - \frac{s \ln 2}{2} - s \ln x + O(s^2) \Big) , $$
ve rezidüsü $-\log_2 x - \frac{\gamma}{\ln 2} - \frac12$'dir. $j \ne 0$ olan $\chi_j$'de paydanın türevi $-\ln 2$'dir ve rezidü, $x^{-\chi_j} = e^{-2\pi i j \log_2 x}$ ile, $\frac{1}{\ln 2} \Gamma(\chi_j) \, x^{-\chi_j}$'dir.

*Üzerinde integral alınan doğru:* $\operatorname{Re} s = 1$. Burada $-\frac{1}{1 - 2^s} = \sum_{k \ge 1} 2^{-ks}$'dir ve @eq:melh-exp-line integrali $\sum_{k \ge 1} e^{-2^k x}$'e dönüştürür. $\sum_k 2^{-k} \int |\Gamma(1 + it)| \, dt < \infty$ olduğundan toplam ile integralin sırasını değiştirebiliriz. Doğru sağa kaydığında rezidüler bir eksi işareti alır. Her $x > 0$ için
$$ B(x) = \log_2 x + \frac{\gamma}{\ln 2} + \frac12 + P(\log_2 x) + \sum_{k=1}^\infty e^{-2^k x} , \qquad P(v) = -\frac{1}{\ln 2} \sum_{j \ne 0} \Gamma(\chi_j) \, e^{-2\pi i j v} . $$ {#eq:melh-binary}
$P$ fonksiyonunun periyodu 1, ortalama değeri 0'dır. $\Gamma$'nın sıfırı olmadığından sabit değildir, ama küçüktür: $|P(v)| < 1.58 \cdot 10^{-6}$. @fig:melh-periodic onu gösteriyor.
:::

::: figure fig:melh-periodic {fig=n23-melh-periodic width=0.85}
$16 \le x \le 128$ için $B(x) - \log_2 x - \frac{\gamma}{\ln 2} - \frac12$ farkı, $\log_2 x$'e göre. Bir periyot, $x$'in 2 katına çıkmasına karşılık gelir. Genlik $1.57 \cdot 10^{-6}$'dır. Noktalar @eq:melh-binary-sum toplamından hesaplanmıştır, eğri ise $P$'nin $j = \pm 1$ olan terimidir.
:::

Toplamın olasılıkta bir anlamı vardır. Oyuncu sayısı, ortalaması $x$ olan bir Poisson değişkeni olsun ve her oyuncu hilesiz bir parayı ilk yazıya kadar atsın. $k$'den çok atış yapan oyuncuların sayısı, ortalaması $x/2^k$ olan Poisson dağılımlıdır. Demek ki en uzun oyunda $k$'den çok atış olmasının olasılığı $1 - e^{-x/2^k}$'dir ve $B(x)$ en uzun oyunun ortalama uzunluğudur.

::: pitfall pit:melh-limit (Bir limit gösteren bir tablo)
$x = 10$, $100$ ve $1000$ için $B(x) - \log_2 x$ farkı $1.332747$, $1.332745$ ve $1.332747$'dir. İnsan bunun $1.33275$'e yakınsadığını yazardı. Limiti yoktur. Tablo bunu gösteremez, çünkü salınan terimin büyüklüğü $10^{-6}$'dır. $B^*$'ın $\operatorname{Re} s = 0$ doğrusu üzerindeki kutupları bunu hemen gösterir.
:::

::: check chk:melh-sums
1. $G(x) = \sum_{n \ge 1} (-1)^{n-1} e^{-nx}$ için $G^*$'ı bulun. Hangi kutuplar kalır ve kapalı biçimde $G(x)$ nedir?
2. $\sigma(n)$, $n$'nin bölenlerinin toplamı olsun. Her $M$ için $\sum \sigma(n) e^{-nx} = \frac{\pi^2}{6x^2} - \frac{1}{2x} + \frac{1}{24} + O(x^M)$ olduğunu gösterin. $\sum \sigma(n) n^{-s} = \zeta(s) \zeta(s - 1)$ eşitliğini kullanın.
3. @eq:melh-binary-sum içinde 2'nin yerine 10 koyun. Salınan terim daha büyük mü, daha küçük mü olur?
:::
