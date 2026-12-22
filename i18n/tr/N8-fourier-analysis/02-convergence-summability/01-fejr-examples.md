---
title: "İki dalga ve bir uyarı"
source: content/N8-fourier-analysis/02-convergence-summability/01-fejr-examples.md
source_hash: "932636b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'den, çember üzerinde integrallenebilir bir $f$ fonksiyonunun Fourier katsayılarını ve kısmi toplamlarını hatırlayın:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta , \qquad S_N f(\theta) = \sum_{n=-N}^{N} \hat f(n) e^{in\theta} . $$
Bu bölüm, $N \to \infty$ iken $S_N f(\theta)$'nın ne zaman bir limiti olduğunu ve bu limitin ne zaman $f(\theta)$ olduğunu sorar. Sıçramaları olan iki dalga, ne beklemek gerektiğini gösterir.

$w$ kare dalgası $(-\pi, \pi)$ üzerinde $\operatorname{sign}\theta$'dır, dolayısıyla $(0, \pi)$ üzerinde $w = 1$ ve $(-\pi, 0)$ üzerinde $w = -1$'dir. $0$ ve $\pi$'deki değeri katsayıları değiştirmez. $n \ne 0$ için şu geçerlidir:
$$ \hat w(n) = \frac{1}{2\pi} \Big( \int_0^\pi e^{-in\theta} \, d\theta - \int_{-\pi}^0 e^{-in\theta} \, d\theta \Big) = \frac{1 - (-1)^n}{\pi i n} , $$
bu, tek sayı olan $n$ için $\frac{2}{\pi i n}$, çift sayı olan $n$ için $0$'dır; ayrıca $\hat w(0) = 0$'dır. $e^{in\theta} - e^{-in\theta} = 2i \sin n\theta$ olduğundan $n$ ve $-n$ terimleri birleşip bir sinüs verir. Demek ki şu elde edilir:
$$ S_N w(\theta) = \frac{4}{\pi} \sum_{\substack{k \le N \\ k \text{ tek}}} \frac{\sin k\theta}{k} . $$ {#eq:fejr-square-sum}
$\theta = 0$ ve $\theta = \pi$'de bütün terimler sıfırdır, dolayısıyla orada $S_N w = 0$'dır. $0$ değeri, $w$'nin iki yandan $1$ ve $-1$ limitlerinin ortalamasıdır.

$v$ testere dişi, $(-\pi, \pi)$ üzerinde $v(\theta) = \theta$'dır ve $2\pi$ periyoduyla genişletilmiştir. $\theta = \pi$'de $\pi$'den $-\pi$'ye sıçrar. Bir kısmi integrasyon $\hat v(0) = 0$ ve $n \ne 0$ için $\hat v(n) = (-1)^n i / n$ verir, dolayısıyla şu elde edilir:
$$ S_N v(\theta) = 2 \sum_{k=1}^{N} (-1)^{k+1} \frac{\sin k\theta}{k} = 2 \Big( \sin\theta - \frac{\sin 2\theta}{2} + \frac{\sin 3\theta}{3} - \cdots \Big) . $$ {#eq:fejr-sawtooth-sum}
$\theta = \pi$ sıçramasında toplam yine $0$'dır; bu, $\pi$ ile $-\pi$'nin ortalamasıdır.

İki dalga da bir kural akla getirir: seri, $f$'nin sürekli olduğu yerde $f(\theta)$'ya, bir sıçramada ise iki yanın ortalamasına yakınsar. Kısım 2.3 bu kuralı sınırlı değişimli bütün fonksiyonlar için ispatlar.

## Süreklilik yetmez

Her sürekli fonksiyonun Fourier serisinin yakınsak olup olmadığı onlarca yıl açık kaldı. N3, bunun bazı sürekli fonksiyonlar için doğru olmadığını gösterdi. @cor:baire-fourier-divergence gereğince, $0$'daki kısmi toplamları sınırsız olan sürekli fonksiyonlar $C(\mathbb{T})$'nin bir rezidüel kümesini oluşturur. Baire teoremiyle yapılan ispat böyle fonksiyonların var olduğunu, hatta tipik olduklarını gösterir, ama hiçbirinin adını vermez. İlk örneği 1876'da du Bois-Reymond buldu [@duboisreymond1876]. Kısım 2.8, Fejér'in daha basit bir kuruluşunu izleyerek bir örneği elle kurar.

Demek ki yakınsaklık, süreklilikten fazlasından gelmelidir. Burada iki çıkış yolu incelenir.

1. Noktanın yakınında $f$'den daha fazlasını isteyin: bir Hölder koşulu (Kısım 2.3'teki Dini testi) ya da sınırlı değişim (Dirichlet-Jordan testi).
2. Seriden daha azını isteyin: $S_N f$'nin yerine $S_0 f, \dots, S_N f$'nin bir ortalamasını (Kısım 2.5) ya da $r \to 1$ olmak üzere $\sum_n r^{|n|} \hat f(n) e^{in\theta}$ toplamını (Kısım 2.6) koyun. Bu ortalamalar her sürekli $f$ için yakınsar.

::: check chk:fejr-examples
1. @eq:fejr-square-sum içinde $\theta = \frac{\pi}{2}$ alın. Hangi seriyi elde edersiniz ve yukarıdaki kural geçerliyse toplamı ne olmalıdır?
2. @eq:fejr-sawtooth-sum içinde $\theta = \frac{\pi}{2}$ alın. Hangi seriyi elde edersiniz?
3. $f = w + v$ olsun. Kurala göre $S_N f(\pi)$ hangi değere yakınsamalıdır?
:::
