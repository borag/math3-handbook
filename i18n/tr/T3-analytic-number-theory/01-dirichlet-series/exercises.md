---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/01-dirichlet-series/exercises.md
source_hash: "94b6fa56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ands-abscissas {level=1}
$a_n = (-1)^n$, $a_n = \log n$ ve $a_n = 2^{-n}$ olan serilerin her biri için $\sigma_c$ ve $\sigma_a$'yı bulun.
:::

::: exercise exr:ands-squarefree-series {level=1}
$\Omega(n)$ asal çarpanları katlılıklarıyla saymak üzere $\lambda(n) = (-1)^{\Omega(n)}$ olsun. $\mu(n)^2$ ve $\lambda(n)$'nin serilerini Euler çarpımlarından bulun. İki serinin çarpımı nedir ve bu, $\mu^2 * \lambda$ hakkında ne söyler?
:::

::: exercise exr:ands-sqrt-sum {level=1}
$x \ge 1$ için $\sum_{n \le x} \sqrt n = \frac23 x^{3/2} + O(\sqrt x)$ olduğunu gösterin. İki tarafı $x = 100$ için karşılaştırın.
:::

::: exercise exr:ands-loglog {level=1}
Bir $c$ sabitiyle, $x \ge 2$ için $\sum_{2 \le n \le x} \frac{1}{n \log n} = \log \log x + c + O\big( \frac{1}{x \log x} \big)$ olduğunu gösterin. @eq:ands-harmonic formülünü ve $f(t) = \frac{1}{\log t}$'yi kullanın.
:::

::: exercise exr:ands-gap {level=2}
$0 \le \delta \le 1$ olan her $\delta$ için $\sigma_a - \sigma_c = \delta$ olan bir Dirichlet serisi bulun. İpucu: bildiğiniz iki seriyi toplayın.
:::

::: exercise exr:ands-growth {level=2}
$\sum a_n$'nin ıraksadığını, dolayısıyla $\sigma_c \ge 0$ olduğunu varsayın. $A(x) = \sum_{n \le x} a_n$ olsun. $\log 0 = -\infty$ olmak üzere, $\sigma_c = \limsup_{x \to \infty} \frac{\log \lvert A(x) \rvert}{\log x}$ olduğunu gösterin. Formül $a_n = 2^{-n}$ için neden yanlıştır?
:::

::: exercise exr:ands-phi-mean {level=2}
1. $\frac{\varphi(n)}{n}$'nin ortalama değerinin $\frac{6}{\pi^2}$ olduğunu, $x \ge 2$'ye kadar olan ortalama için bir $O(\frac{\log x}{x})$ hatasıyla gösterin.
2. $\sum_{n \le x} \varphi(n)$'yi bir $O(x \log x)$ hatasıyla bulmak için kısmi toplamayı kullanın.
:::

::: exercise exr:ands-two-omega-sum {level=2}
1. $2^{\omega(n)} = \sum_{d^2 \mid n} \mu(d)\, \tau(\frac{n}{d^2})$ olduğunu gösterin.
2. $x \ge 2$ için $\sum_{n \le x} 2^{\omega(n)} = \frac{6}{\pi^2}\, x \log x + O(x)$ olduğunu gösterin.
3. Sonraki terimi, bir $O(\sqrt x \log x)$ hatasıyla bulun.
:::

::: exercise exr:ands-circle {level=2}
@prop:ands-circle önermesini @fig:ands-circle içindeki karelerle ispatlayın. Hata için bir sabit verin.
:::

::: exercise exr:ands-omega-mean {level=2}
$x \ge 2$ için $\omega(n)$'nin $n \le x$ üzerinden ortalamasının $\log \log x + B + O(\frac{1}{\log x})$ olduğunu gösterin.
:::

::: exercise exr:ands-turan {level=3}
Turán teoremini ispatlayın: hemen hemen bütün $n \le x$ için $\omega(n)$ sayısı $L = \log \log x$'ten en çok $L^{3/4}$ kadar farklıdır. İstisnaların sayısının $x$'e oranı 0'a yakınsar.

1. $P = \sum_{p \le x} \frac1p$ ile $\sum_{n \le x} \omega(n)^2 \le x (P^2 + P)$ olduğunu gösterin.
2. $x \ge 16$ için $\sum_{n \le x} (\omega(n) - L)^2 = O(xL)$ olduğunu gösterin.
3. $\lvert \omega(n) - L \rvert > L^{3/4}$ olan $n \le x$ sayılarını sayın.
:::

::: exercise exr:ands-lcm {level=3}
T1 gereğince (@exr:cheb-lcm) $\log \operatorname{lcm}(1, 2, \dots, n) = \psi(n)$'dir. Yalnızca @eq:ands-mertens-first içindeki birinci formülü kullanarak, büyük bütün $n$'ler için $cn \le \psi(n) \le Cn$ olan $0 < c < C$ sabitleri bulun. İpucu: $\frac nK$ ile $n$ arasındaki tam sayılara bakın.
:::

::: exercise exr:ands-tau-size {level=3}
1. $0 < \delta < 1$ olsun. $\tau(n) \le n^\delta \big( 1 + \frac{1}{\delta \log 2} \big)^{2^{1/\delta}}$ olduğunu gösterin. İpucu: $\frac{\tau(n)}{n^\delta}$ asallar üzerinden bir çarpımdır ve $p^\delta \ge 2$ olan çarpanlar en çok 1'dir.
2. $n \to \infty$ iken $\log \tau(n) \le (1 + o(1))\, \log 2 \cdot \frac{\log n}{\log \log n}$ olduğunu gösterin.
3. İlk asalların çarpımlarının bu büyüklüğe ulaştığını gösterin.
:::

::: exercise exr:ands-zeros {level=3}
1. $F(s) = \sum a_n n^{-s}$ bir yerde yakınsasın. Gerçek kısımları $\sigma_k > \sigma_a + 1$ olan ve $\sigma_k \to \infty$ olan sonsuz sayıda $s_k$ için $F(s_k) = 0$ olduğunu varsayın. Bütün $a_n$'lerin 0 olduğunu gösterin.
2. $1 - 2^{-s}$ ile, bir yarı düzlemde sonsuz sayıda sıfırın yetmediğini gösterin.
:::

::: exercise exr:ands-dirichlet-paper {level=4 source=dirichlet1849}
Kaynağın $\tau(n)$'nin ve $\varphi(n)$'nin ortalama değerini nasıl bulduğunu okuyun. Şu bölümleri olan bir rapor yazın.

1. $\tau$ için ispatını bizimkiyle karşılaştırın. @lem:ands-hyperbola lemmasının her adımı nerede ortaya çıkar?
2. $n$'yi $1, 2, \dots, n$'ye bölün. Bu $d$'lerin hangi kesri için kalan $\frac d2$'den küçüktür? $D(2n)$ ve $D(n)$ ile bunun $2 - 2 \log 2 = 0.6137$'ye yakınsadığını gösterin ve bir hata terimi verin.
:::

::: exercise exr:ands-mertens-paper {level=4 source=mertens1874}
Mertens bizim iki ağırlıklı ortalamamızı kullanmadı. Onun yolu $\sum_p p^{-1-\delta}$ serisiyle ve bunun $p > x$ olan parçasıyla başlar.

1. @eq:ands-mertens-first ile, sabit tutulan $x \ge 2$ ve $\delta \to 0$ için $\sum_{p > x} \frac{1}{p^{1 + \delta}} = \int_x^\infty \frac{dt}{t^{1 + \delta} \log t} + O(\frac{1}{\log x})$ olduğunu gösterin.
2. İntegralin $-\log \delta - \log \log x - \gamma + o(1)$ olduğunu gösterin. @eq:ands-mean-h eşitliğini kullanın.
3. @lem:ands-mertens-constant lemmasını çıkarın.
4. Kaynağı okuyun ve Euler sabitini nasıl bulduğunu, hata için hangi sınırı verdiğini söyleyin.
:::

::: exercise exr:ands-circle-error {level=2 compute=true}
$E(x)$, $a^2 + b^2 \le x$ olan kafes noktalarının sayısı eksi $\pi x$ olsun. Bütün $x \le 10^6$ tam sayıları için $E(x)$'i hesaplayın. $\lvert E(x) \rvert\, x^{-1/2}$ ve $\lvert E(x) \rvert\, x^{-1/4}$'ün en büyük değerlerini ve $E^2$'nin $10^k$'ye kadar olan ortalamasının karekökünü yazdırın. $x$'in hangi kuvvetini görüyorsunuz?
:::

::: exercise exr:ands-lean {level=2 lean=true}
$n \ge 1$ için $\sum_{d \mid n} \Lambda(d) = \log n$ olduğunu Lean'de ispatlayın (bunu Mathlib'de arayın). Sonra Mertens'in birinci teoreminin ilk adımını ispatlayın: $\sum_{n \le N} \log n = \sum_{d \le N} \Lambda(d) \lfloor \frac Nd \rfloor$.
:::

## Konuşalım

- Sonsuz sayıda $n$'nin yalnızca iki böleni olduğu hâlde $\tau(n)$'nin ortalamasının neden büyüdüğünü bir arkadaşınıza açıklayın.
- Kısmi toplamayı, kısmi integrasyonu bilen bir sınıfa öğretiyorsunuz. Hangi resmi çizer ve önce hangi toplamı hesaplarsınız?
- Proje: tablomuzda olmayan bir aritmetik fonksiyon seçin, örneğin $n$'yi üç çarpanın çarpımı olarak yazmanın yollarının sayısını. Serisini bulun, ortalamasını tahmin edin ve tahmini bir programla test edin.
