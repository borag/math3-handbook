---
title: Zeta fonksiyonu
source: content/N5-complex-analysis/12-gamma-zeta/06-gz-zeta.md
source_hash: "34063499"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler, $k \ge 2$ tam sayıları için $\sum n^{-k}$ toplamlarını inceledi ve bunların asallar üzerinden bir çarpım olarak yazıldığını buldu. Riemann karmaşık üsleri aldı ve toplamı karmaşık bir değişkenin fonksiyonu olarak inceledi. Onu izleyerek $s = \sigma + it$ yazarız; burada $\sigma, t$ gerçek sayılardır.

## Seri

$n \ge 1$ için $n^{-s} = e^{-s \ln n}$ olsun. O zaman $|n^{-s}| = n^{-\sigma}$ olur ve $n^{-s}$, $s$'nin tam fonksiyonudur.

::: definition def:gz-zeta (Riemann zeta fonksiyonu)
$\operatorname{Re} s > 1$ için **Riemann zeta fonksiyonu** (Riemann zeta function) şöyle tanımlanır:
$$ \zeta(s) = \sum_{n = 1}^{\infty} \frac{1}{n^s} . $$ {#eq:gz-zeta}
:::

::: lean def:gz-zeta
:::

$\sigma \ge \sigma_0 > 1$ olan her yarı düzlemde terimler $n^{-\sigma_0}$ ile sınırlıdır ve $\sum n^{-\sigma_0}$ yakınsar. M-testi (@prop:nsp-m-test) gereğince seri orada düzgün yakınsar. Bu nedenle @thm:cif-weierstrass gereğince $\zeta$, $\operatorname{Re} s > 1$ üzerinde holomorftur. Gerçek $s = \sigma$ için bu, N1'deki toplamdır ve [[harmonic-series]] ıraksadığından $\sigma \to 1^+$ iken $\zeta(\sigma) \to \infty$ olur. Bölüm 6'da $\zeta(2) = \frac{\pi^2}{6}$ hesaplandı (@prop:res-basel). Çift tam sayılardaki değerler @sec:gz-functional-equation kısmında hesaplanıyor.

## Euler çarpımı

::: theorem thm:gz-euler-product (Euler çarpımı)
$\operatorname{Re} s > 1$ için şu eşitlik geçerlidir:
$$ \zeta(s) = \prod_{p} \frac{1}{1 - p^{-s}} = \lim_{N \to \infty} \prod_{p \le N} \frac{1}{1 - p^{-s}} , $$ {#eq:gz-euler-product}
burada $p$, asalları artan sırayla dolaşır. Ayrıca $\operatorname{Re} s > 1$ için $\zeta(s) \ne 0$ olur.
:::

::: proof
Bir $p$ asalı için $|p^{-s}| < 1$ olur ve geometrik seri $\frac{1}{1 - p^{-s}} = \sum_{k \ge 0} p^{-ks}$ verir. $p \le N$ olan asallar için bu mutlak yakınsak serileri çarpın. Bir terim çarpımı $(p_1^{k_1} \cdots p_r^{k_r})^{-s}$ biçimindedir ve [[fundamental-theorem-of-arithmetic]] gereğince asal çarpanlarının hepsi en çok $N$ olan her tam sayı tam olarak bir kez ortaya çıkar. Böylece şu eşitlik elde edilir:
$$ \prod_{p \le N} \frac{1}{1 - p^{-s}} = \sum_{n \in S_N} \frac{1}{n^s} , $$
burada $S_N$, bütün asal çarpanları en çok $N$ olan $n \ge 1$ tam sayılarının kümesidir. Her $n \le N$ sayısı $S_N$ içindedir. Bu yüzden $\zeta(s)$ ile fark en çok $\sum_{n > N} n^{-\sigma}$ kadardır ve bu toplam $0$'a yakınsar.

İkinci iddia için $|1 - p^{-s}| \le 1 + p^{-\sigma}$ olur ve aynı açılımla, yeterince büyük bir $M$ için $\prod_{p \le N} (1 + p^{-\sigma}) \le \sum_{n \le M} n^{-\sigma} \le \zeta(\sigma)$ elde edilir. Böylece @eq:gz-euler-product içindeki her kısmi çarpımın modülü en az $\frac{1}{\zeta(\sigma)}$ olur ve limit için de aynısı geçerlidir.
:::

::: lean thm:gz-euler-product
:::

@eq:gz-euler-product formülü, $\zeta$'nın **Euler çarpımı**dır (Euler product). Bu, asal çarpanlara tek biçimde ayrılmanın fonksiyonlar arasında bir özdeşlik olarak yazılmış biçimidir. @fig:gz-euler-product içindeki resim, $s = 2$ için kısmi çarpımları gösteriyor.

::: figure fig:gz-euler-product {fig=n5-gz-euler-product width=0.52}
$1 \le x \le 60$ için kısmi Euler çarpımları $\prod_{p \le x} (1 - p^{-2})^{-1}$ (vurgulu) ve kısmi toplamlar $\sum_{n \le x} n^{-2}$ (kesikli), $\frac{\pi^2}{6} = 1.6449$ değeriyle birlikte. Çarpım yalnızca asallarda sıçrar ve toplamın üstünde kalır, çünkü $n \le x$ olan bütün $n^{-2}$ terimlerini ve daha fazlasını içerir. $x = 60$ için çarpım $1.6396$, toplam $1.6284$ olur.
:::

Teorem, sonsuz sayıda asal olduğunun Euler ispatını verir. Sonlu sayıda asal olsaydı, $s = \sigma > 1$ için çarpım $\sigma \to 1^+$ iken sınırlı kalırdı; oysa $\zeta(\sigma) \to \infty$ olur. Logaritma almak daha fazlasını verir. $\sigma > 1$ için şu eşitlik geçerlidir:
$$ \ln \zeta(\sigma) = \sum_p -\ln(1 - p^{-\sigma}) = \sum_p \frac{1}{p^\sigma} + O(1) , $$
çünkü logaritmaların $p^{-2\sigma}$ ve daha yüksek kuvvetleri içeren terimlerinin toplamı en çok $\sum_p \frac{1}{p(p - 1)} < 1$ olur. $\sigma \to 1^+$ iken sol taraf sonsuza ıraksar, dolayısıyla $\sum_p \frac1p$ ıraksar.

## Re s > 0 yarı düzlemine devam {#sec:gz-zeta-half-plane}

::: theorem thm:gz-zeta-continuation (Zeta fonksiyonunun Re s > 0 yarı düzlemine devamı)
$\zeta(s) - \frac{1}{s - 1}$ fonksiyonu, $\operatorname{Re} s > 0$ yarı düzleminde holomorf bir fonksiyona genişletilebilir. Böylece $\zeta$, $\operatorname{Re} s > 0$ üzerinde meromorf bir fonksiyona genişletilebilir ve bu fonksiyonun tek kutbu, $1$ noktasındaki rezidüsü $1$ olan basit kutuptur.
:::

::: proof
$\operatorname{Re} s > 1$ için $\frac{1}{s - 1} = \int_1^\infty x^{-s} \, dx$ olur ve dolayısıyla şu eşitlik geçerlidir:
$$ \zeta(s) - \frac{1}{s - 1} = \sum_{n = 1}^{\infty} \int_n^{n + 1} \big( n^{-s} - x^{-s} \big) \, dx . $$ {#eq:gz-zeta-minus-pole}
@prop:cif-integral-holomorphic gereğince her terim bir tam fonksiyondur. $n \le x \le n + 1$ için şu eşitsizlik geçerlidir:
$$ |n^{-s} - x^{-s}| = \Big| s \int_n^x u^{-s - 1} \, du \Big| \le \frac{|s|}{n^{\sigma + 1}} . $$
Böylece $\sigma \ge \sigma_0 > 0$, $|s| \le R$ kümesinde $n$ indisli terim en çok $R n^{-\sigma_0 - 1}$ kadardır. M-testi gereğince seri orada düzgün yakınsar ve toplamı $\operatorname{Re} s > 0$ üzerinde holomorftur. Bu, devamı verir. $\frac{1}{s - 1}$ fonksiyonunun $1$'de rezidüsü $1$ olan basit bir kutbu vardır.
:::

::: lean thm:gz-zeta-continuation
:::

Devam için ikinci bir formül, alterne seriyi kullanır. $\operatorname{Re} s > 1$ için şu eşitlik geçerlidir:
$$ \big( 1 - 2^{1 - s} \big) \zeta(s) = \sum_{n = 1}^{\infty} \frac{(-1)^{n + 1}}{n^s} , $$ {#eq:gz-eta}
çünkü $2^{1 - s} \zeta(s) = \sum 2 (2n)^{-s}$ çift terimleri iki kez çıkarır. Sağ taraf $\operatorname{Re} s > 0$ için yakınsar ve toplamı orada holomorftur (@exr:gz-eta). Böylece @eq:gz-eta, $\operatorname{Re} s > 0$ üzerinde geçerlidir. Gerçek $0 < \sigma < 1$ için alterne toplam pozitiftir ve $1 - 2^{1 - \sigma} < 0$ olur. Bu yüzden $(0, 1)$ üzerinde $\zeta(\sigma) < 0$ olur ve $\zeta$'nın orada gerçek sıfırı yoktur.

::: check chk:gz-zeta
1. $s = 2$ için @eq:gz-euler-product içindeki $p = 2$ ve $p = 3$ çarpanlarını ve bunların çarpımını bulun.
2. @eq:gz-euler-product, gerçek $\sigma > 1$ için $\zeta(\sigma) > 1$ olduğunu neden gösterir?
3. $s \to 1$ iken $\zeta(s) - \frac{1}{s - 1} \to \gamma$ olduğu verildiğine göre, $\zeta(s)^2$ fonksiyonunun $s = 1$'deki rezidüsünü hesaplayın.
:::
