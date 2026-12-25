---
title: "Teta fonksiyonu için Poisson formülü"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/02-anzf-poisson.md
source_hash: "3ff9f166"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\theta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$ toplamı büyük $t$ için kolaydır. $t = 4$'te üç terim $1.0000070$ verir. $t = \frac14$'te dokuz terim gerekir ve $\theta(\frac14) = 1 + 2 (0.4559381 + 0.0432139 + 0.0008514 + 0.0000035) = 2.000014$ buluruz. Bu, $\theta(4)$'ün iki katıdır. N5, fonksiyonel denklemin ispatında $\theta(\frac1t) = \sqrt t \, \theta(t)$ bağıntısını kullandı (@prop:gz-theta) ve ispatını Fourier analizine bıraktı. Burada bağıntı Poisson'un genel bir formülünden çıkar; Bölüm 4 bu formülü yeniden kullanır.

## Ötelemelerin toplamı

$f$, $\mathbb{R}$ üzerinde, $0$'dan uzakta küçük olan bir fonksiyon olsun. Onun tam sayılarla bütün ötelemelerini toplayın: $F(x) = \sum_{n \in \mathbb{Z}} f(n + x)$. Bu toplamın periyodu $1$'dir, dolayısıyla onu $e(nx)$ dalgalarıyla yazmayı deneyebiliriz. Dalgaların önünde hangi sayılar durur? @fig:anzf-poisson, $f(x) = e^{-4\pi x^2}$ ile bir örnek gösterir. Sabit terim ile $n = \pm 1$ ve $n = \pm 2$ dalgaları toplamı daha şimdiden $0.001$'den küçük bir hatayla verir.

::: figure fig:anzf-poisson {fig=t3-anzf-poisson width=0.95}
Solda: $f(x) = e^{-4\pi x^2}$'nin $f(n + x)$ ötelemeleri (ince) ve toplamları $F(x)$ (kalın). Sağda: $F(x)$ (kalın) ile $1$ terimli (noktalı), $2$ terimli (kesik çizgili) ve $3$ terimli (ince) Fourier toplamı. Burada $n$ ve $-n$ dalgaları bir terim sayılır. En büyük farklar $0.5000$, $0.0441$ ve $0.0009$'dur.
:::

İntegrallenebilir bir $f$ fonksiyonu için $\hat f(\xi) = \int_{-\infty}^{\infty} f(x) \, e(-\xi x) \, dx$ yazın. Periyodu $1$ olan sürekli bir $G$ fonksiyonu için $c_k = \int_0^1 G(x) \, e(-kx) \, dx$ sayıları onun Fourier katsayılarıdır. Bunlar küçükse $G$'yi belirler.

::: lemma lem:anzf-fourier-sum (Katsayıları toplanabilir olan bir fonksiyon)
$G$, $\mathbb{R}$ üzerinde sürekli ve $1$ periyotlu olsun ve Fourier katsayıları $\sum_k |c_k| < \infty$ koşulunu sağlasın. O zaman her gerçek $x$ için $G(x) = \sum_{k \in \mathbb{Z}} c_k \, e(kx)$'tir.
:::

::: proof
@prop:nsp-m-test, yani M-testi gereğince seri düzgün yakınsar ve toplamı $1$ periyotlu sürekli bir fonksiyondur. @prop:nsp-integral-limit gereğince onu $e(-kx)$ ile çarpıp terim terim integralleyebiliriz, dolayısıyla Fourier katsayıları $c_k$'lerdir. $H$, $G$ eksi bu toplam olsun. O zaman $H$'nin bütün Fourier katsayıları $0$'dır ve her $P(x) = \sum a_k e(kx)$ sonlu toplamı için $\int_0^1 H \overline{P} = 0$'dır.

$\varepsilon > 0$ olsun. @cor:sw-trigonometric gereğince, $\theta = 2\pi x$ ile, her yerde $|H - P| < \varepsilon$ olan böyle bir $P$ vardır. Demek ki her $\varepsilon$ için $\int_0^1 |H|^2 = \int_0^1 H (\overline{H} - \overline{P}) \le \varepsilon \max |H|$'dir ve $\int_0^1 |H|^2 = 0$'dır. $H$ sürekli olduğundan $H = 0$'dır.
:::

## Formül

::: theorem thm:anzf-poisson (Poisson formülü)
$f \colon \mathbb{R} \to \mathbb{C}$, $C^2$ sınıfından olsun ve $C$, bütün $x$'ler için $|f(x)|$, $|f'(x)|$ ve $|f''(x)|$ en çok $\frac{C}{1 + x^2}$ olacak biçimde bir sabit olsun. O zaman her gerçek $x$ için
$$ \sum_{n \in \mathbb{Z}} f(n + x) = \sum_{n \in \mathbb{Z}} \hat f(n) \, e(nx) , $$ {#eq:anzf-poisson}
ve iki seri de mutlak yakınsar. Özel olarak $\sum_n f(n) = \sum_n \hat f(n)$'dir.
:::

::: proof
*Adım 1: ötelemelerin toplamı.* $F(x) = \sum_n f(n + x)$ olsun. $A \ge 1$ ve $|x| \le A$ olsun. $|n| \ge 2A$ için $|n + x| \ge \frac{|n|}{2}$'dir, dolayısıyla $f(n + x)$, $f'(n + x)$ ve $f''(n + x)$ mutlak değerce en çok $\frac{4C}{4 + n^2}$'dir. M-testi gereğince $\sum f(n + x)$, $\sum f'(n + x)$ ve $\sum f''(n + x)$ serilerinin üçü de $[-A, A]$ üzerinde mutlak ve düzgün yakınsar. Demek ki ilk ikisinin kısmi toplamları $C^1[-A, A]$ içinde Cauchy dizileri oluşturur. İki kez kullanılan @prop:nsp-derivative-limit gereğince $F$, $C^2$ sınıfındandır ve türevleri öteki iki toplamdır. Burada $A$ keyfîdir ve $F$'nin periyodu $1$'dir.

*Adım 2: katsayıları.* $F$'nin serisi $[0, 1]$ üzerinde düzgün yakınsar, dolayısıyla @prop:nsp-integral-limit gereğince
$$ \int_0^1 F(x) \, e(-kx) \, dx = \sum_{n \in \mathbb{Z}} \int_0^1 f(n + x) \, e(-kx) \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n + 1} f(u) \, e(-ku) \, du = \hat f(k) . $$
Burada $u = n + x$'tir.

*Adım 3: katsayılar küçüktür.* $k \neq 0$ olsun. $[0, 1]$ üzerinde iki kez kısmi integrasyon yapın. Sınır terimleri birbirini götürür, çünkü $F$, $F'$ ve $e(-kx)$'in periyodu $1$'dir. Demek ki $(2\pi i k)^2 \hat f(k) = \int_0^1 F''(x) \, e(-kx) \, dx$ ve $|\hat f(k)| \le \frac{\max |F''|}{4\pi^2 k^2}$'dir. Bu sayıların toplamı sonludur ve @lem:anzf-fourier-sum formülü verir.
:::

::: example ex:anzf-poisson-coth (Hızlandırılan yavaş bir toplam)
$f(x) = \frac{1}{1 + x^2}$ alın. Burada $|f'(x)| = \frac{2|x|}{(1 + x^2)^2} \le \frac{1}{1 + x^2}$ ve $|f''(x)| = \frac{|6x^2 - 2|}{(1 + x^2)^3} \le \frac{6}{1 + x^2}$'dir, dolayısıyla teorem uygulanabilir. N5, Kısım 6.5, $\int_{-\infty}^\infty \frac{e^{iax}}{1 + x^2} \, dx = \pi e^{-|a|}$ eşitliğini bulur. Demek ki $\hat f(n) = \pi e^{-2\pi|n|}$'dir ve
$$ \sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2} = \pi \sum_{n \in \mathbb{Z}} e^{-2\pi|n|} = \pi \, \frac{1 + e^{-2\pi}}{1 - e^{-2\pi}} = 3.1533480\ldots $$
Solda $|n| > 1000$ olan terimler hâlâ $0.002$ ekler. Sağda $|n| \le 2$ olan terimler yazılan bütün basamakları verir.
:::

## Teta fonksiyonu

::: corollary cor:anzf-theta-shift (Ötelemeli teta)
Her $t > 0$ ve her gerçek $a$ için,
$$ \sum_{n \in \mathbb{Z}} e^{-\pi (n + a)^2 t} = \frac{1}{\sqrt t} \sum_{n \in \mathbb{Z}} e^{-\pi n^2/t} \, e(na) , $$ {#eq:anzf-theta-shift}
$$ \sum_{n \in \mathbb{Z}} (n + a) \, e^{-\pi (n + a)^2 t} = \frac{-i}{t \sqrt t} \sum_{n \in \mathbb{Z}} n \, e^{-\pi n^2/t} \, e(na) . $$ {#eq:anzf-theta-shift-odd}
$a = 0$ için birinci formül $\theta(\frac1t) = \sqrt t \, \theta(t)$'dir.
:::

::: proof
$f(x) = e^{-\pi t x^2}$ olsun. Fonksiyon ve ilk iki türevi, bir polinom çarpı $e^{-\pi t x^2}$'dir, dolayısıyla teorem uygulanabilir. $u = \sqrt{\pi t} \, x$ koyun. O zaman $\frac{2\pi\xi}{\sqrt{\pi t}}$ noktasında @prop:res-gaussian-fourier, $\hat f(\xi) = \frac{1}{\sqrt{\pi t}} \cdot \sqrt\pi \, e^{-\pi \xi^2/t} = \frac{1}{\sqrt t} \, e^{-\pi \xi^2/t}$ verir. Bu, $x = a$ ile birinci formüldür. Yukarıdaki ispatın 1. adımı gereğince sol tarafının $a$'ya göre terim terim türevi alınabilir. Sağ tarafta terimlerin türevleri $O_t(|n| \, e^{-\pi n^2/t})$'dir, dolayısıyla bu tarafın da türevi alınabilir. Soldaki bir terimin türevi $-2\pi t (n + a) \, e^{-\pi (n + a)^2 t}$'dir, sağda ise türev $2\pi i n$ çarpanını getirir. $-2\pi t$'ye bölmek ikinci formülü verir.
:::

::: example ex:anzf-theta-small (0 yakınında teta)
$t = 0.01$'de $\theta(t)$'nin $|n| \le 26$ olan terimleri hâlâ $10^{-10}$'un üstünde bir hata bırakır. Sonuç gereğince $\theta(0.01) = 10 \, (1 + 2e^{-100\pi} + \cdots)$'dır. İkinci terim $20 e^{-100\pi} < 10^{-135}$'tir. Demek ki $\theta(0.01)$, $10^{-134}$'ün altında bir hatayla $10$'dur.
:::

::: pitfall pit:anzf-poisson-hypotheses (Formül pürüzsüz fonksiyonlar ister)
$f$ sıçrarsa formül geçersiz olabilir. $f(x) = e^{-\pi x^2}$'nin $x = 0$'daki değerini $1$'den $5$'e değiştirin. $\hat f(n)$ integralleri aynı kalır, ama @eq:anzf-poisson formülünün $x = 0$'daki sol tarafı $4$ artar.
:::

::: check chk:anzf-poisson
1. Sonucu kullanarak $\theta(\frac19)$'u dört ondalık basamakla bulun.
2. $f$ teoremin varsayımlarını sağlasın ve $c > 0$ olsun. Formül $\sum_n f(cn)$ için ne söyler?
3. $a = 0$ için @eq:anzf-theta-shift-odd formülünün sol tarafı nedir ve sağ taraf neden aynı sayıdır?
:::
