---
title: Karmaşık fonksiyonların serileri
source: content/N5-complex-analysis/02-complex-power-series/01-cps-series.md
source_hash: "33164024"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karmaşık sayılardan oluşan bir $\sum_{n \ge 0} a_n$ [[series|serisi]], $s_n = a_0 + \dots + a_n$ kısmi toplamları $\mathbb{C}$ içinde yakınsıyorsa yakınsar. $|\operatorname{Re} w|, |\operatorname{Im} w| \le |w| \le |\operatorname{Re} w| + |\operatorname{Im} w|$ olduğundan, $\sum a_n$ serisi ancak ve ancak $\sum \operatorname{Re} a_n$ ve $\sum \operatorname{Im} a_n$ serileri yakınsıyorsa yakınsar ve bu durumda
$$ \sum_{n=0}^\infty a_n = \sum_{n=0}^\infty \operatorname{Re} a_n + i \sum_{n=0}^\infty \operatorname{Im} a_n . $$
Yakınsak bir serinin terimleri $0$'a yakınsar, çünkü $a_n = s_n - s_{n-1}$.

## Mutlak yakınsaklık

$\sum |a_n|$ serisi yakınsıyorsa $\sum a_n$ serisi mutlak yakınsaktır. Bu tanım N1'deki gibidir ([[absolute-convergence]]). $\mathbb{C}$ düzlemi tamdır, bu yüzden mutlak yakınsak bir seri yakınsar. Bu, N3'teki gibidir (@thm:nsp-absolute-series).

N1'in mutlak yakınsak seriler üzerine iki teoremi aynı ispatlarla buraya taşınır. Mutlak yakınsak bir serinin her [[rearrangement|yeniden düzenlenişi]] aynı toplama mutlak yakınsar (@prop:ser-rearrange-absolute). İki mutlak yakınsak serinin [[cauchy-product|Cauchy çarpımı]], yani $c_n = \sum_{k=0}^{n} a_k b_{n-k}$ olan $\sum c_n$ serisi, toplamlarının çarpımına mutlak yakınsar (@thm:cauchy-product).

## Düzlemin kümelerinde düzgün yakınsaklık

$E$ bir karmaşık sayı kümesi olsun ve $f_n \colon E \to \mathbb{C}$ fonksiyonlar olsun. $f_n$ dizisinin $E$ üzerinde $f$'ye düzgün yakınsaması şu demektir:
$$ \sup_{z \in E} |f_n(z) - f(z)| \to 0 . $$
Bu, $\mathbb{C}$ metrik uzayına giden dönüşümler için [[uniform-convergence-metric]] kavramıdır ve N3, Bölüm 7'deki gibidir. Kısmi toplamları $E$ üzerinde düzgün yakınsıyorsa $\sum f_n$ serisi $E$ üzerinde düzgün yakınsar. Sürekli fonksiyonların düzgün limiti süreklidir (@thm:nsp-uniform-limit), bu yüzden sürekli fonksiyonlardan oluşan düzgün yakınsak bir serinin toplamı süreklidir.

N1 ve N3 bir sonraki testi gerçek fonksiyonlar için ispatlar (@thm:weierstrass-m-test, @prop:nsp-m-test). Karmaşık fonksiyonlar için ispat aynıdır.

::: proposition prop:cps-m-test (Weierstrass M-testi)
$E \subseteq \mathbb{C}$ kümesi üzerinde $f_n \colon E \to \mathbb{C}$ fonksiyonları verilsin ve $M_n$ sayıları, her $z \in E$ için $|f_n(z)| \le M_n$ ve $\sum M_n < \infty$ olacak şekilde olsun. O zaman $\sum f_n$ serisi $E$'nin her noktasında mutlak yakınsar ve $E$ üzerinde düzgün yakınsar. Toplamı $f$ için
$$ \Big| f(z) - \sum_{k=0}^{n} f_k(z) \Big| \le \sum_{k=n+1}^{\infty} M_k \qquad \text{şu değerlerin her biri için: } z \in E . $$ {#eq:cps-m-test}
Her $f_n$ fonksiyonu $E$ üzerinde sürekliyse $f$ de $E$ üzerinde süreklidir.
:::

::: proof
Her $z$ için seri, $\sum M_n$ ile karşılaştırılarak mutlak yakınsar. $\sum f_k(z)$ serisinin $n$ terimden sonraki kuyruğunun modülü en çok $\sum_{k > n} M_k$ olur. Bu, @eq:cps-m-test eşitsizliğini verir. Sağ taraf $z$'ye bağlı değildir ve $0$'a yakınsar, bu yüzden yakınsaklık düzgündür. Son iddia @thm:nsp-uniform-limit sonucundan çıkar.
:::

::: lean prop:cps-m-test
:::

M-testi mutlak sınırlar ister. Yalnızca terimleri birbirini götürdüğü için düzgün yakınsayan bir seriyi göremez. @exr:cps-fejer böyle bir seri verir. Ancak kuvvet serileri için M-testi ana araçtır.

::: pitfall pit:cps-uniform-open
Bir seri, bir açık kümenin her noktasında yakınsayabilir ama o küme üzerinde düzgün yakınsamayabilir. Geometrik seri bunu $|z| < 1$ üzerinde gösterir: kalanı $z^{n+1}/(1 - z)$ orada sınırlı değildir. $M_n = r^n$ alındığında M-testi, $r < 1$ olan her kapalı $|z| \le r$ diskinde düzgün yakınsaklık verir. Süreklilik için bu önemli değildir. Açık diskin her noktası böyle bir kapalı diskin içindedir ve bir noktadaki süreklilik yalnızca o noktanın yakınındaki değerlere bağlıdır.
:::

Bir açık kümenin her kompakt alt kümesi üzerinde düzgün olan yakınsaklık, kitabın geri kalanı için doğru kavramdır. Birim diskin her kompakt alt kümesi, $r < 1$ olan bir kapalı $|z| \le r$ diskinin içindedir, bu yüzden geometrik seri birim disk üzerinde bu anlamda yakınsar.

::: check chk:cps-series
1. $\sum_{n \ge 0} \left( \frac{1 + i}{2} \right)^n$ serisi yakınsar mı? Toplamını bulun.
2. $\sum_{n \ge 1} \frac{z^n}{n^3 + |z|}$ serisinin $|z| \le 1$ üzerinde düzgün yakınsadığını gösterin.
3. $\sum_{n \ge 0} 2^n z^n$ serisi için M-testi hangi kapalı $|z| \le r$ disklerinde düzgün yakınsaklık verir?
:::
