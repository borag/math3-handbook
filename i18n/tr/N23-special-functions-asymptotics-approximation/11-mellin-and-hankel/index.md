---
title: Mellin ve Hankel dönüşümleri
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/index.md
source_hash: "b8f3b72b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$d(n)$, $n$'nin bölenlerinin sayısı olsun, dolayısıyla $d(6) = 4$'tür. $\sum_{n \ge 1} d(n) e^{-nx}$ toplamı her $x > 0$ için yakınsar. $x = 0.1$ için birkaç yüz terim gerekir ve toplam $29.0473131$'dir. Şimdi toplam gerektirmeyen üç sayı alın: $\frac{\gamma - \ln x}{x}$, $\frac14$ ve $-\frac{x}{144}$. Burada $\gamma = 0.5772\ldots$ Euler sabitidir. $x = 0.1$ için bunların toplamı da $29.0473131$'dir. @fig:melh-divisors toplamı ve üç yaklaşımı gösteriyor.

::: figure fig:melh-divisors {fig=n23-melh-divisors width=1}
\(a) $0.4 \le x \le 4$ için $\sum d(n) e^{-nx}$ toplamı (düz) ve bunun bir terimli $\frac{\gamma - \ln x}{x}$ (noktalı), iki terimli (kesikli) ve üç terimli (çizgi ve nokta) yaklaşımları. (b) $0.01 \le x \le 4$ için üç yaklaşımın mutlak hataları, iki eksende de logaritmik ölçekle. Bir çizginin yanındaki sayı, terim sayısıdır. Soldaki eğimler $0$, $1$ ve $3$'tür.
:::

Burada bir toplamla tanımlanan bir fonksiyonun 0 yakınında, içinde bir logaritma ve tuhaf sabitler bulunan bir açılımı vardır. Üç terim, tek bir fonksiyonun, $\Gamma(s) \zeta(s)^2 x^{-s}$'nin, $1$, $0$ ve $-1$ noktalarındaki rezidüleridir. Bu fonksiyonu üreten dönüşüm, bölümün konusudur. Mellin dönüşümü, bir fonksiyonun 0 yakınındaki ve $\infty$ yakınındaki davranışını kutuplara dönüştürür, $g(nx)$ genleşmeleri üzerindeki bir toplamı ise bir Dirichlet serisiyle bir çarpıma dönüştürür. Bölümün ilk yarısında açılımlardan kutuplara gider ve geri döneriz.

İkinci yarı, $e^{-2\pi i x\xi}$ dalgasının yerinde $J_\nu$ Bessel fonksiyonu bulunan bir dönüşüm hakkındadır. Bu, yalnızca bir noktaya olan uzaklığa bağlı fonksiyonlar için Fourier dönüşümüdür. Kendi tersidir ve yüklü bir diskin potansiyelini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Mellin dönüşümünün yakınsadığı şeridi bulmak ve dönüşümleri kurallarla hesaplamak;
- dönüşümü, düşey bir doğru üzerindeki bir integralle tersine çevirmek ve Parseval formülünü kullanmak;
- bir dönüşümün kutuplarını, fonksiyonun 0'daki ve $\infty$'daki açılımlarından okumak ve geri dönmek;
- bir $\sum_k \lambda_k g(\mu_k x)$ toplamının küçük ve büyük $x$ için davranışını, periyodik terimlerle birlikte, bulmak;
- Ramanujan ana teoremini koşuluyla birlikte ifade etmek ve onu integral hesaplamakta kullanmak;
- $L^2((0, \infty), x \, dx)$ üzerinde Hankel dönüşümüyle çalışmak ve neden üniter olduğunu söylemek;
- yüklü bir diskin potansiyelini bulmak;
- iki dönüşümü de $\ln x$'te bir ızgara üzerinde hesaplamak ve sonucun ne zaman yanlış olduğunu söylemek.

## Ön koşullar

N4'ten $J_\nu$'nün serisi (@def:frob-bessel), indirgeme bağıntıları (@prop:frob-bessel-recurrence) ve $\sqrt x \, J_\nu(x)$ için @eq:frob-bessel-normal denklemi gerekir. N5'ten [[identity-theorem]] (@thm:cif-identity) ve rezidü teoremi (@thm:res-residue-theorem) gerekir. Onun [[gamma-function]] ve [[riemann-zeta-function]] üzerine olan bölümünden $\Gamma$'nın rezidüleri (@prop:gz-gamma-residues), yansıma formülü (@thm:gz-reflection) ve $\zeta(-n)$ değerleri (@prop:gz-zeta-bernoulli) gerekir. N6'dan integral altında limit üzerine teoremler (@thm:mct-dominated), Tonelli ve Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini) ve $L^p$'deki yoğun sınıflar (@thm:lsp-dense) gerekir. N7'den ortonormal bir taban için Parseval formülü (@thm:hilb-parseval) gerekir. N8'den Fourier dönüşümünün tersine çevrilmesi (@thm:ftr-inversion), Plancherel teoremi (@thm:plch-plancherel) ve $\frac{\sin u}{u}$'nun integrali (@prop:ftr-dirichlet-integral) gerekir.

Bu ciltten holomorf integraller üzerine lemma (@lem:gmfn-parameter), $\zeta$ için Euler-Maclaurin formülü (@thm:eums-zeta), Stirling formülü (@thm:eums-stirling) ve $\Gamma$'nın düşey doğrular üzerindeki büyüklüğü (@cor:eums-vertical) gerekir. Yamuk kuralının hatası da (@thm:eums-trapezoid-line) gerekir. Hankel dönüşümü için tamlık teoremi (@thm:opol-complete), Laguerre polinomları (@def:opol-classical), Poisson integrali (@thm:bsfn-poisson-integral), radyal fonksiyonların Fourier dönüşümü (@thm:bsfn-radial-fourier) ve @ex:lopc-bessel içindeki $J_0$ dönüşümü gerekir. Metindeki hiçbir ispat Bölüm 3-7'yi kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır ve $s \in \mathbb{C}$ için $x^s = e^{s \ln x}$'tir. Gerçek $\sigma$ ve $t$ ile $s = \sigma + it$ yazarız. Fourier dönüşümü, N8'deki gibi, $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$'tir. $\operatorname{Re} s = c$ doğrusu üzerindeki bir integral yukarı doğru gider. İntegraller Lebesgue integralleridir ve mutlak yakınsarlar. $[0, R]$ üzerindeki integrallerin bir limitini kastettiğimizde “has olmayan integral” deriz.
