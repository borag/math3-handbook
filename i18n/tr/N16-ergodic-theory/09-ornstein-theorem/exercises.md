---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/09-ornstein-theorem/exercises.md
source_hash: "17662d55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:orn-two-three {level=1}
$(\frac12, \frac12)$ ile $(\frac13, \frac13, \frac13)$'ün kaydırmalarını ayıran bir değişmez söyleyin. Ayırmayan bir değişmez söyleyin.
:::

::: exercise exr:orn-six {level=1}
Altı sembollü ve entropisi $2$ bit olan bir dağılım bulun.
:::

::: exercise exr:orn-spectral {level=1}
İzomorf sistemlerin spektral olarak izomorf olduğunu gösterin (@def:kpm-spectral-isomorphism).
:::

::: exercise exr:orn-six-brackets {level=1}
Meshalkin'in kodunu $(1 \; (0 \; )1 \; (0 \; )0 \; )1$ metnine uygulayın. Sonra geri dönün.
:::

::: exercise exr:orn-product {level=2}
$p$ ile $q$'nun kaydırmalarının çarpımının $p \times q$'nun kaydırmasına izomorf olduğunu gösterin. Hangi dağılım iki bağımsız hilesiz paraya aittir?
:::

::: exercise exr:orn-square {level=2}
Her $n \ge 1$ için $(A^{\mathbb{Z}}, p^{\mathbb{Z}}, \sigma^n)$ sisteminin bir Bernoulli kaydırmasına izomorf olduğunu gösterin. Entropisi nedir?
:::

::: exercise exr:orn-triangle {level=2}
$\bar d(\mu, \rho) \le \bar d(\mu, \nu) + \bar d(\nu, \rho)$ olduğunu ispatlayın. İpucu: en iyi iki birleştirmeyi, koşullu dağılımlarla, ortadaki süreç üzerinden bir araya getirin ve kaydırmalar üzerinden ortalama alın.
:::

::: exercise exr:orn-inverse {level=2}
Meshalkin'in kodu için $x$'i $y$'den, sonlu bir parça üzerinden bir tek geçişte hesaplayan bir kural verin. Hangi bitler bilinmeden kalır?
:::

::: exercise exr:orn-graph {level=2}
$\lambda$, standart uzaylar üzerindeki $(X, \mu, T)$ ve $(Y, \nu, S)$'nin bir birleştirmesi olsun ve $\varphi : X \to Y$, $\lambda$'ya göre hemen hemen her $(x, y)$ için $y = \varphi(x)$ olan ölçülebilir bir dönüşüm olsun. $\varphi$'nin bir çarpan dönüşümü ve $\lambda = \lambda_\varphi$ olduğunu ispatlayın. Ayrıca ölçülebilir bir $\psi$ için hemen hemen kesin olarak $x = \psi(y)$ ise $\varphi$'nin bir izomorfizma olduğunu ispatlayın.
:::

::: exercise exr:orn-one-sided {level=2}
$(\frac14, \frac14, \frac14, \frac14)$ ile $(\frac12, \frac18, \frac18, \frac18, \frac18)$'in tek yönlü kaydırmalarının izomorf olmadığını ispatlayın.
:::

::: exercise exr:orn-algebra {level=3}
@prop:orn-measure-algebra önermesinin 2. maddesini iki yönde de ispatlayın.
:::

::: exercise exr:orn-rotations {level=3}
$\gamma$ irrasyonel olsun. $2\gamma$ ve $3\gamma$ kadar dönmelerin; ergodik olan, çarpım olmayan ve hiçbir yönde bir dönüşümün grafiği üzerinde olmayan bir birleştirmesini bulun.
:::

::: exercise exr:orn-positive {level=3}
$H(\xi) > 0$ olan her sonlu $\xi$ bölüntüsü için $h_\mu(T, \xi) > 0$ olsun. $T$'nin zayıf karıştırıcı olduğunu, @thm:orn-rokhlin-sinai kullanmadan, ispatlayın. Her çarpanın da aynı özelliği taşıdığını ispatlayın.
:::

::: exercise exr:orn-two-coins {level=3}
$(\frac12, \frac12)$'nin kaydırmasının $(\frac14, \frac14, \frac14, \frac14)$'ün kaydırmasının bir çarpanı olduğunu, tersi yönde ise çarpan olmadığını gösterin. Bu türden öyle sonsuz çoklukta çarpan dönüşümü bulun ki hiçbir ikisi, sıfır ölçülü kümeler farkıyla, aynı $\varphi^{-1}\mathcal{C}$ σ-cebirini vermesin.
:::

::: exercise exr:orn-k-order {level=3}
Bir K-otomorfizmanın her $k \ge 2$ mertebesinden karıştırıcı olduğunu ispatlayın (@def:wmx-order-k).
:::

::: exercise exr:orn-roots {level=4 source=ornstein1970}
$p$, sonlu bir küme üzerinde bir dağılım ve $n \ge 1$ olsun. @thm:orn-ornstein ile $p$'nin kaydırmasının $n$. dereceden bir kökü olduğunu ispatlayın: ölçüsü $1$ olan bir küme üzerinde $p^{\mathbb{Z}}$'yi koruyan ve $R^n = \sigma$ olan tersinir bir $R$ dönüşümü vardır.
:::

::: exercise exr:orn-finitary {level=4 source=keanesmorodinsky1979}
$(A^{\mathbb{Z}}, \mu)$'den $(B^{\mathbb{Z}}, \nu)$'ye bir $\varphi$ çarpan dönüşümü, hemen hemen her $x$ için şu koşulu sağlayan bir $n$ varsa *finiterdir*: $\lvert i \rvert \le n$ için $x'_i = x_i$ olan hemen hemen her $x'$ için $\varphi(x')_0 = \varphi(x)_0$'dır. $W(x)$, böyle $n$'lerin en küçüğü olsun.

1. Meshalkin'in kodunun ve tersinin finiter olduğunu, $n \ge 1$ için $\mathbb{P}(W > n) = \frac12 u_n$ olduğunu gösterin. $W$'nin ortalaması nedir?
2. Finiter çarpan dönüşümlerinin bileşkelerinin ve çarpımlarının finiter olduğunu gösterin.
3. Kaydırması, $16$ sembol üzerindeki düzgün dağılımın kaydırmasına, tersi de finiter olan finiter bir dönüşümle izomorf olan, $25$ sembollü bir dağılım bulun.
:::

::: exercise exr:orn-million {level=2 compute=true}
@sec:orn-computing kısmının programıyla $10^6$ rastgele sembolü kodlayın. Görüntüdeki, uzunluğu $3$ olan $125$ kelimenin sıklıklarını çarpım dağılımıyla karşılaştırın.
:::

::: exercise exr:orn-trans {level=2 lean=true}
Lean'de, iki sistemin, hemen her yerde birbirinin tersi olan iki dönüşümle izomorf olmasını tanımlayın. Bu bağıntının geçişken olduğunu ispatlayın.
:::

## Konuşalım

İki arkadaş Meshalkin'in sözlüğünü paylaşıyor. Biri sonsuz bir metnin görüntüsünü gönderiyor. Okuyan, ilk bit için ne kadar beklemelidir?
