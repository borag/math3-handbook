---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/08-entropy/exercises.md
source_hash: "34a20d8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kse-dyadic {level=1}
$H(\frac12, \frac14, \frac18, \frac18)$'i bit cinsinden hesaplayın. Bir noktanın hücresini bulmak için cevabı evet ya da hayır olan sorular sorun. İyi sorarsanız ortalama kaç soruya ihtiyacınız olur?
:::

::: exercise exr:kse-permutation {level=1}
$X$ sonlu bir küme ve $T$, $X$'in $\mu$ olasılığını koruyan bir permütasyonu olsun. $h_\mu(T) = 0$ olduğunu gösterin.
:::

::: exercise exr:kse-die {level=1}
Hilesiz bir zarın kaydırmasının entropisi, nat ve bit cinsinden nedir? Hilesiz bir paranın kaç atışı, zarın $1000$ atışının bilgisini taşır?
:::

::: exercise exr:kse-largest {level=1}
$k$ hücreli bölüntülerden hangilerinin entropisi en büyüktür? Bir hücrenin ölçüsü $\frac12$ olmak zorundaysa, üç hücreli bölüntülerden hangilerinin entropisi en büyüktür?
:::

::: exercise exr:kse-refines {level=2}
$\xi$ ve $\eta$ sonlu bölüntüler olsun. @eq:kse-conditional-sum eşitliğinden, ancak ve ancak $\eta$, $\xi$'yi sıfır ölçülü kümeler farkıyla inceltiyorsa $H(\xi \mid \eta) = 0$ olduğunu ispatlayın.
:::

::: exercise exr:kse-metric {level=2}
Sıfır ölçülü kümeler farkıyla aynı olan bölüntüleri özdeş sayarsak, $d(\xi, \eta) = H(\xi \mid \eta) + H(\eta \mid \xi)$'nin sonlu bölüntüler üzerinde bir metrik olduğunu ispatlayın. $\lvert h_\mu(T, \xi) - h_\mu(T, \eta) \rvert \le d(\xi, \eta)$ olduğunu ispatlayın.
:::

::: exercise exr:kse-small-generator {level=2}
$\xi$, $k$ hücreli bir üreteç olsun. $h_\mu(T) \le \log k$ olduğunu ispatlayın. Eşitliğin, ancak ve ancak her $n$ için $\xi_0^{n-1}$'in her hücresinin ölçüsü $k^{-n}$ ise geçerli olduğunu ispatlayın.
:::

::: exercise exr:kse-diagonal {level=2}
$\mathbb{T}^2$ üzerinde $T(x, y) = (2x, 3y)$ olsun. $h_m(T)$'yi hesaplayın.
:::

::: exercise exr:kse-markov-zero {level=2}
İki durumlu, durağan vektörü pozitif ve entropisi $0$ olan bütün Markov kaydırmalarını bulun.
:::

::: exercise exr:kse-affine {level=3}
$\mu$ ve $\nu$, $T$'nin koruduğu olasılıklar, $0 < a < 1$ ve $\lambda = a\mu + (1 - a)\nu$ olsun. $h_\lambda(T) = a \, h_\mu(T) + (1 - a) \, h_\nu(T)$ olduğunu ispatlayın. İpucu: $H_\lambda(\xi)$'yi iki yandan $a H_\mu(\xi) + (1 - a) H_\nu(\xi)$ ile karşılaştırın.
:::

::: exercise exr:kse-zero {level=3}
$H(\xi) < \infty$ olsun. Ancak ve ancak $\xi$'nin her hücresi sıfır ölçülü bir küme farkıyla $\xi_1^\infty$'a aitse $h_\mu(T, \xi) = 0$ olduğunu ispatlayın. Şu sonucu çıkarın: $h_\mu(T) = 0$ ise her $B \in \mathcal{B}$, sıfır ölçülü bir küme farkıyla, $C \in \mathcal{B}$ olan bir $T^{-1}C$ kümesiyle aynıdır.
:::

::: exercise exr:kse-not-continuous {level=3}
$\sigma$, $\Sigma_2$ üzerindeki kaydırma olsun. Bir $\mu$ ölçüsüne zayıf yakınsayan ve $h_{\mu_j}(\sigma)$'nın $h_\mu(\sigma)$'ya yakınsamadığı $\mu_j \in M(\Sigma_2, \sigma)$ ölçüleri bulun. $\limsup_j h_{\mu_j}(\sigma) \le h_\mu(\sigma)$'nın bütün durumlarda geçerli olduğunu ispatlayın.
:::

::: exercise exr:kse-skew {level=3}
$\mathbb{T}^2$ üzerinde $T(x, y) = (x + \alpha, y + x)$ olsun. $h_m(T) = 0$ olduğunu ispatlayın. İpucu: $\xi$ karelere bir bölüntü olmak üzere $\xi_0^{n-1}$'in hücrelerini sayın.
:::

::: exercise exr:kse-typical {level=3}
@cor:kse-typical sonucunu ispatlayın.
:::

::: exercise exr:kse-abramov {level=4 source=abramov1959}
Standart bir uzay üzerindeki ergodik tersinir bir sistem ve $\mu(A) > 0$ için @eq:kse-abramov Abramov formülünü ispatlayın. İpucu: $A$'nın, dönüş zamanını bilen bir bölüntüsünü alın ve $T_A$'nın kelimelerini $T$'nin kelimeleriyle karşılaştırın.
:::

::: exercise exr:kse-krieger {level=4 source=krieger1970}
Sistem ergodik, tersinir ve atomsuz olsun. $\eta$, $h_\mu(T, \eta) < \log k$ olan sonlu bir bölüntü ve $\varepsilon > 0$ olsun. $k$ hücreli bir $\xi$ bölüntüsü ve bir $N$ kurun; öyle ki $\lvert j \rvert \le N$ olan $T^{-j}\xi$'lerin ortak incelmesi verildiğinde $\eta$'nın koşullu entropisi $\varepsilon$'dan küçük olsun. $h_\mu(T, \xi) > h_\mu(T, \eta) - \varepsilon$ sonucunu çıkarın. İpucu: @thm:prc-rokhlin teoremini kullanın ve $\eta$'nın tipik kelimelerini $k$ sembolle ve bir işaretçiyle kodlayın.
:::

::: exercise exr:kse-text {level=2 compute=true}
İngilizce bir metnin harf başına entropisini @alg:kse-block-entropy ile ve dönüş zamanlarıyla kestirin. $26$ harf ve boşluktan oluşan, yaklaşık $30000$ sembollük bir metin kullanın. İki kestirim neden farklıdır ve $n = 8$ için hangisine güvenirsiniz?
:::

::: exercise exr:kse-lean {level=2 lean=true}
$k$ bileşenli bir $p$ olasılık vektörünün $H(p) \le \log k$ eşitsizliğini sağladığını Lean'de Mathlib ile ispatlayın. $\phi$ fonksiyonu `Real.negMulLog`'dur.
:::

## Konuşalım

Bir program $10^6$ baytlık bir dosyayı $4 \cdot 10^5$ bayta sıkıştırıyor. Bir arkadaşınız şöyle diyor: “Demek ki bu dosyanın entropisi bayt başına $3.2$ bittir.” Tek bir dosyanın entropisi var mıdır? Sıkıştırma neyi gösterir, neyi göstermez?
