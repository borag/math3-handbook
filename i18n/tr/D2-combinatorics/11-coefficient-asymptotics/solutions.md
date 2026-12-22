---
title: Çözümler
source: content/D2-combinatorics/11-coefficient-asymptotics/solutions.md
source_hash: "7858bd57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:acf-exponential-growth
1. Büyüme hızları 3, $27/4$ ve 5'tir. $\binom{3n}{n}$ için oranlar $\frac{(3n + 3)(3n + 2)(3n + 1)}{(n + 1)(2n + 2)(2n + 1)} \to 27/4$ olur. Üçüncü dizi için @def:acf-growth-rate tanımının 2. koşulu yalnızca sonsuz sayıda $n$ ister.
2. $3 - 15/(2n) = 3\bigl(1 - \frac{5}{2n}\bigr)$ olduğundan $K = 3$ ve $\beta = -5/2$ bulunur.
3. $1 - x - 2x^2 = (1 - 2x)(1 + x)$ ifadesinin kökleri $1/2$ ve $-1$'dir, bu yüzden büyüme hızı 2'dir. $4 + x^2$ ifadesinin kökleri $\pm 2i$'dir, bu yüzden büyüme hızı $1/2$'dir.
:::

::: answer chk:acf-radius-link
1. Büyüme hızları 4 ve 0'dır, bu yüzden yarıçaplar $1/4$ ve $\infty$'dur.
2. $1 - z - z^2$ ifadesinin $(-1 \pm \sqrt5)/2$ köklerinde. Yakın olan kök $1/\varphi \approx 0.618$'dir, bu yüzden $R = 1/\varphi$ ve büyüme hızı $\varphi$'dir.
3. Katsayılar negatif değildir, fonksiyon $0 \le r < 1$ için sonludur ve $r \to 1$ iken sonsuza ıraksar. Bu yüzden $R = 1$'dir.
:::

::: answer chk:acf-poles
1. İlk fonksiyon için $\rho = 1/2$ basit köktür ve $Q_1(1/2) = (1 - 1/2)^2 = 1/4$ olur, bu yüzden $a_n \sim 4 \cdot 2^n$. Kesin değer $2^{n+2} - n - 3$'tür. İkincisi için $m = 2$ ve $Q_1 = 1$ olur, bu yüzden $a_n \sim n 2^n$; kesin değer $(n + 1) 2^n$'dir.
2. Seri $1/(1 - 2x) - 2/(1 - x)$ biçimindedir. $1/2$ basit kökü $2^n$ verir, mutlak değeri daha büyük olan 1 kökü ise $-2$ terimini verir.
3. $1/(1 - x^3)$ için 1'in üç küpkökünün üçü de baskındır. İkinci fonksiyon için yalnızca $1/2$ baskındır.
:::

::: answer chk:acf-saddle-bound
1. $a(r) = 2nr/(1 + r) = n$ denkleminden $r = 1$ bulunur ve sınır $4^n$'dir. $n = 5$ için bu 1024'tür, oysa $\binom{10}{5} = 252$'dir.
2. $a(r) = r/(1 - r)$ ve eyer noktası $r = n/(n + 1)$'dir. Sınır $(n + 1)(1 + 1/n)^n < e(n + 1)$ olur, gerçek değer ise 1'dir.
3. $r_3 \approx 1.05$ ve sınır $6 \, e^{3/r_3 - 1}/r_3^3 \approx 33.2$'dir, oysa $B_3 = 5$'tir.
:::

::: answer chk:acf-saddle-point-link
1. $a(r) = b(r) = 2r$ olduğundan $r_n = n/2$ ve $b(r_n) = n$ bulunur. Tahmin $e^n/\bigl((n/2)^n \sqrt{2\pi n}\bigr) = 2^n \big/ \bigl(\sqrt{2\pi n}(n/e)^n\bigr)$ olur ve Stirling formülüne göre bu, $2^n/n!$'dir.
2. $b(r_5) = 5(1 + r_5) \approx 11.63$ ve tahmin $120 \, e^{e^{r_5} - 1}/\bigl(r_5^5 \sqrt{2\pi \cdot 11.63}\bigr) \approx 54.4$'tür, oysa gerçek değer 52'dir.
3. Burada $r_n = n/(n + 1)$ ve $b(r_n) = n(n + 1)$ olur, tahmin yaklaşık $e/\sqrt{2\pi} \approx 1.08$'dir, oysa $a_n = 1$'dir. 2. koşul bozulur: $r^k(1 - r)$ ağırlıkları geometrik bir dağılım oluşturur ve bu dağılım normal dağılıma yakın değildir.
:::

::: answer chk:acf-singularity-link
1. $\binom{2n}{n} = 4^n [z^n](1 - z)^{-1/2} \sim 4^n/\sqrt{\pi n}$ ve $[z^n](1 - z)^{-3/2} \sim n^{1/2}/\Gamma(\tfrac32) = 2\sqrt{n/\pi}$'dir.
2. Tekillikler $1/2$ ve $1$'dir ve $1/2$ baskındır. $1/2$ yakınında $1/(1 - z)$ çarpanı 2'ye yakınsar, bu yüzden katsayılar $2 \cdot 2^n \cdot \bigl(-1/(2\sqrt\pi n^{3/2})\bigr) = -2^n/(\sqrt\pi \, n^{3/2})$ ifadesine asimptotiktir.
3. $\Gamma(\tfrac12) = -\tfrac12 \Gamma(-\tfrac12)$ eşitliğinden $\Gamma(-\tfrac12) = -2\sqrt\pi$ bulunur. Sonra $\Gamma(-\tfrac32) = \Gamma(-\tfrac12)/(-\tfrac32) = \tfrac43\sqrt\pi$ olur ve $[z^n](1 - z)^{3/2} \sim \frac{3}{4\sqrt\pi} n^{-5/2}$ elde edilir.
:::

::: answer chk:acf-partitions
1. Üst sınır $e^{\pi\sqrt{20/3}} \approx 3333$'tür ve $e^{2\sqrt{10} - 2\log 10 - 6} \approx 0.014$ alt sınırı aşikârdır. İkisi de $p(10) = 42$ için geçerlidir.
2. Formül $e^{\pi\sqrt{10/3}}/(20\sqrt3) \approx 8.94$ verir, bu yüzden oran yaklaşık $1.28$'dir.
3. Formül yaklaşık $2.44 \cdot 10^{31}$ verir, bu yüzden $p(1000)$ 32 basamaklıdır.
:::

## Alıştırmalar

::: solution exr:acf-growth-small
1. 3, çünkü $3^n/n$ daha büyük terimdir ve $n^5 2^n = O(2.5^n)$'dir.
2. Oranlar $\frac{4^4}{3^3} = \frac{256}{27}$ değerine yakınsar.
3. 2: $\lvert a_n \rvert \le 2^n$ ve 3'e bölünen $n$ için $\lvert a_n \rvert = 2^n$'dir.
4. $n!/(2n)! \le 1/n!$ ifadesinin büyüme hızı 0'dır. $(n!)^2/(2n)! = 1/\binom{2n}{n}$ ifadesi $4^{-n}$ ile $(2n + 1)4^{-n}$ arasında kalır, bu yüzden büyüme hızı $1/4$'tür.
:::

::: solution exr:acf-dominant-pole
1. $1 - 3x + 2x^2 = (1 - x)(1 - 2x)$ olur, baskın kök $1/2$'dir ve $Q_1(1/2) = 1/2$'dir, bu yüzden $a_n \sim 2^{n+1}$ bulunur. Gerçekten de $a_n = 2^{n+1} - 1$'dir.
2. Kökler, katlılığı 3 olan $1/2$ ve $-1/3$'tür ve $-1/3$ sıfıra daha yakındır. Bu kök basittir, $P(-1/3) = 2/3$ ve $Q_1(-1/3) = (5/3)^3$ olur, bu yüzden $a_n \sim \frac{18}{125} (-3)^n$ bulunur. Üç katlı kök, daha yakın olan basit köke yenilir.
3. 1 kökünün katlılığı 2, $-1$ kökünün katlılığı 1'dir, bu yüzden $Q_1(x) = 1 + x$ ile $a_n \sim n/Q_1(1) = n/2$ olur. Kesin sayı olan $\lfloor n/2 \rfloor + 1$ bununla uyuşur.
:::

::: solution exr:acf-factorial-bound
1. $n = 10$ için üç sınır $e^5/5^{10} \approx 1.5 \cdot 10^{-5}$, $e^{10}/10^{10} \approx 2.2 \cdot 10^{-6}$ ve $e^{20}/20^{10} \approx 4.7 \cdot 10^{-5}$'tir, oysa $1/10! \approx 2.8 \cdot 10^{-7}$'dir. $r = n$ eyer noktası en iyisidir.
2. $2^n/n! \le e^{2r}/r^n$ olur ve $a(r) = 2r = n$ denkleminden $r = n/2$ ve $(2e/n)^n$ sınırı bulunur.
3. $\binom{m}{n} \le (1 + r)^m / r^n \le e^{mr}/r^n$ olur ve $r = n/m$ için $e^n (m/n)^n$ elde edilir.
:::

::: solution exr:acf-fibonacci-error
1. $\psi = -1/\varphi$ ile $\frac{1}{1 - x - x^2} = \frac{1}{\sqrt5}\Bigl(\frac{\varphi}{1 - \varphi x} - \frac{\psi}{1 - \psi x}\Bigr)$ olur, bu yüzden $F_{n+1} = (\varphi^{n+1} - \psi^{n+1})/\sqrt5$ ve hata $-\psi^{n+1}/\sqrt5 = \pm\varphi^{-n-1}/\sqrt5$'tir.
2. $x = 0.5$'ten başlayan Newton yöntemi $\rho \approx 0.543689$ verir, bu yüzden büyüme hızı $1/\rho \approx 1.839287$'dir. Sabit $-\rho/\bigl(\rho Q'(\rho)\bigr) = 1/(1 + 2\rho + 3\rho^2) \approx 0.336228$'dir.
3. $0.336228 \cdot 1.839287^n$ değerine en yakın tam sayı, $n \le 30$ olan her $n$ için tribonacci sayısıdır. $1 - x - x^2 - x^3$ ifadesinin diğer iki kökü karmaşık eşleniktir ve üç kökün çarpımı 1 olduğundan mutlak değerleri $1/\sqrt\rho \approx 1.3562$'dir. Bunların terimleri $0.7374^n$ gibi azalır ve $\tfrac12$'nin altında kalır.
:::

::: solution exr:acf-surjections
1. $k! \, S(n, k) = \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n$ olur ve $j = 0$ terimi $k^n$'dir. Diğerleri $O\bigl((k - 1)^n\bigr)$'dir.
2. $2 + z - e^z$ fonksiyonu $\rho$'da 0'dır ve orada türevi $1 - e^\rho = -(1 + \rho)$'dur, bu da 0 değildir. Diğer sıfırlar, $-1.84$ yakınında gerçek bir sıfır ve mutlak değeri en az $7.64$ olan karmaşık sıfırlardır; bunları Newton yöntemi bulur. Böylece $\rho$'daki kutup basit ve baskındır, $(1 - z/\rho)A(z) \to 1/\bigl(\rho(1 + \rho)\bigr)$ olur ve @thm:acf-meromorphic ile $a_n/n! \sim 1/\bigl((1 + \rho)\rho^{n+1}\bigr)$ bulunur.
3. Formülün sayıma oranı $n = 5$ için $1.174$, $n = 10$ için $0.986$ ve $n = 20$ için $0.99988$'dir.
:::

::: solution exr:acf-no-short-cycles
1. Bölüm 8'deki üstel formüle göre bir permütasyon devirlerin bir kümesidir ve uzunluğu $k \ge 3$ olan devirlerin serisi $\sum_{k \ge 3} z^k/k = -\log(1 - z) - z - z^2/2$'dir. Bunun üstelini almak $e^{-z - z^2/2}/(1 - z)$ verir.
2. Fonksiyon $z = 1$ dışında analitiktir ve orada $(1 - z)A(z) \to e^{-3/2}$ olur. Bu yüzden @thm:acf-meromorphic her $r > 1$ için $a_n/n! = e^{-3/2} + O(r^{-n})$ verir ve $a_n \sim n! \, e^{-3/2}$ olur. Sorunun cevabı hayırdır. $a_n$'deki hata yalnızca $O(n!/r^n)$'dir ve bu sınır $0$'a yakınsamaz, çünkü $n!$, $r^n$'den hızlı büyür. Sayılar $1, 0, 0, 2, 6, 24, 160, 1140, \dots$'tir. $n = 5$ için $a_5 = 24$'tür, ama $5! \, e^{-3/2} \approx 26.8$'dir. $n = 10$ için $a_{10} = 809856$'dır, ama $10! \, e^{-3/2} \approx 809694.7$'dir. Yalnızca oran yakındır: $a_{10}/10! \approx 0.223175$'tir, $e^{-3/2} \approx 0.223130$'dur. Düzensiz permütasyonlarda $e^{-z}$'nin katsayıları $\pm 1/k!$'dir ve hatayı küçük yapan budur. $e^{-z - z^2/2}$'nin katsayıları bu kadar hızlı azalmaz.
3. Seri, $H_m(z) = \sum_{k \le m} z^k/k$ ile $e^{-H_m(z)}/(1 - z)$'dir ve $H_m = 1 + \frac12 + \dots + \frac1m$ ile $a_n/n! \to e^{-H_m}$ olur.
:::

::: solution exr:acf-bell-bound
1. $r = \log n$ ile $e^{e^r - 1} = e^{n - 1}$ ve $r^n = (\log n)^n$ olur.
2. $n! \le e \, n^{n+1} e^{-n}$ olduğundan $B_n \le e \, n^{n+1} e^{-n} e^{n - 1}/(\log n)^n = n(n/\log n)^n$ bulunur.
3. $n = 10$ için sınır yaklaşık $2.4 \cdot 10^7$'dir, oysa değer $115\,975$'tir ve eyer noktasındaki sınır yaklaşık $1.6 \cdot 10^6$'dir.
:::

::: solution exr:acf-motzkin-growth
1. $U$, $F$ ve $D$ harflerinden oluşan, uzunluğu $n$ olan kelimelerin sayısı $3^n$'dir.
2. @ex:acf-catalan-growth ile $2k \le n$ için $C_k \ge 4^k/\bigl((k + 1)(2k + 1)\bigr) \ge 4^k/(n + 1)^2$ olur. Bu yüzden $M_n \ge \sum_k \binom{n}{2k} 4^k/(n + 1)^2 = \bigl(3^n + (-1)^n\bigr)/\bigl(2(n + 1)^2\bigr)$ bulunur. Özdeşlik $\bigl((1 + 2)^n + (1 - 2)^n\bigr)/2$'dir.
3. Her iki sınırın da $n$. dereceden kökü 3'e yakınsar. @ex:acf-motzkin, sınırların açık bıraktığı $n^{-3/2}$ çarpanını bulur.
:::

::: hint exr:acf-saddle-variance
1. $a(r) = \sum k a_k r^k / A(r)$ ifadesinin türevini alın ve $r$ ile çarpın.
2. Bir $m > N$ için $a_m > 0$ ise $a(r) \ge m \, a_m r^m / A(r)$ olur ve ağırlıklar büyük $k$ değerlerine kayar. $\{k \le N\}$ kümesinin ağırlığının 0'a yakınsadığını gösterin.
3. @eq:acf-cauchy integralinin integrandını en büyük değeriyle sınırlayın.
:::

::: hint exr:acf-central-binomial
1. $a(r) = 2nr/(1 + r)$ ve $b(r) = 2nr/(1 + r)^2$'dir.
2. $\cos^{2n}(\theta/2) = e^{2n \log\cos(\theta/2)}$ olur ve $\log\cos(\theta/2) = -\theta^2/8 + O(\theta^4)$'tür. $\lvert\theta\rvert = n^{-2/5}$ noktasında bölün. İntegrandın tek fonksiyon olan kısmının integrali 0'dır.
3. Eyer noktası $b = 2n/3$ ile $r = 1/2$'dir ve tahmin $\frac{27^n}{4^n}\sqrt{\frac{3}{4\pi n}}$'dir.
:::

::: hint exr:acf-involutions
1. $r = \bigl(\sqrt{1 + 4n} - 1\bigr)/2$.
2. $r = \sqrt n - \tfrac12 + \varepsilon$ yazın ve $r + r^2/2 - n \log r$ ifadesini 0'a yakınsayan terimlere kadar açın. $\sqrt n$ mertebesindeki terimler $e^{\sqrt n}$ verir, sabitler $e^{-1/4}$ verir.
3. Kapalı biçim $0.923$, $0.973$ ve $0.991$ verir; @eq:acf-saddle-estimate tahmini $1.014$, $1.0016$ ve $1.00017$ verir.
:::

::: hint exr:acf-schroeder
1. Çarpım $1 - x(\rho + 1/\rho) + x^2$'dir ve $\rho + 1/\rho = 6$'dır.
2. $\rho$ yakınında $R(x) = c_0 - \frac{\sqrt{1 - \rho^2}}{2\rho}\sqrt{1 - x/\rho} + O(1 - x/\rho)$ olur.
3. $\frac{c}{2}(3 + 2\sqrt2)^n n^{-3/2}$.
:::

::: hint exr:acf-fubini-poles
1. $2 - e^z$ ifadesinin $z_k$ noktasındaki türevi $-2$'dir.
2. $k = \pm 1$ için $1/(2 z_k^{n+1})$ terimleri eşleniktir. $n = 5$ için katkı $-1.239 \cdot 10^{-5}$'tir, oysa hata $-1.265 \cdot 10^{-5}$'tir.
3. $z_1^{-n-1}$ her adımda $-1.461$ kadar döner, bu da çeyrek turdan biraz azdır.
:::

::: hint exr:acf-distinct-parts
1. $\log Q(e^{-t}) = \sum_{m \ge 1} \log(1 + e^{-mt})$ olur ve her terim $[m - 1, m]$ üzerindeki integralden büyük değildir. $u = xt$ değişken değiştirmesini yapın ve $\log(1 + e^{-u})$ ifadesini $e^{-u}$ kuvvetlerine açın.
2. $\pi^2/(12t) + nt$ ifadesini en küçük yapın.
3. Asimptotik biçim yaklaşık $4.53 \cdot 10^5$ verir, bu yüzden oran yaklaşık $1.018$'dir.
:::

::: hint exr:acf-flajolet-odlyzko
1. Yarıçapı $1 + 1/n$ olan bir çember üzerindeki Cauchy integrali tekillikle karşılaşır. Onların konturu 1 yakınında çemberden ayrılır ve dilimi izler.
2. Katsayılar $\frac{1}{\sqrt{\pi n}}\bigl(\log n + \gamma + 2\log 2 + o(1)\bigr)$'dir; burada $\gamma$ Euler sabitidir.
3. Onların teoremleri $(1 - z)$ ve $\log\frac{1}{1 - z}$ kuvvetlerinin çarpımlarını kapsar.
:::

::: hint exr:acf-hayman
1. $a(r) = r + r^2$ ve $b(r) = r + 2r^2$'dir. Açılımın kübik terimi $r^2 \delta^3$ mertebesindedir ve 0'a yakınsar, $b(r)\delta^2 \to \infty$ ise 3. koşulun sağlanmasını garanti eder.
2. Koşul 2 bozulur: $\log\bigl(1/(1 - re^{i\theta})\bigr)$, $1/\sqrt{b(r)}$ ölçeğinde $\theta$'nın bir ikinci dereceden fonksiyonuna yakın değildir.
3. Hayman teoremi, $k$ üzerinden düzgün olarak $a_k r^k/A(r) = \frac{1}{\sqrt{2\pi b(r)}}\Bigl(e^{-(k - a(r))^2/(2b(r))} + o(1)\Bigr)$ der.
:::

::: hint exr:acf-erdos
1. $x P'(x)/P(x) = \sum_m m x^m/(1 - x^m) = \sum_k \sigma(k) x^k$.
2. Erdős, $m < n$ için $p(m) \le e^{c\sqrt m}$ (ya da $\ge$) olduğunu varsayar ve bunu özdeşliğe koyar; $k$ üzerindeki toplam bir integralle karşılaştırılır.
3. $a = 1/(4\sqrt3)$.
:::

::: hint exr:acf-hardy-ramanujan
1. İlk terim, $C = \pi\sqrt{2/3}$ ile $\frac{1}{2\pi\sqrt2}\frac{d}{dn}\frac{e^{C\lambda_n}}{\lambda_n}$'dir. Türevi alın ve en büyük terimi tutun.
2. İlk terim, $p(100)$ değerinden yüzde birden daha az farklıdır.
3. Sekiz terim, yaklaşık $0.004$ hatayla.
:::
