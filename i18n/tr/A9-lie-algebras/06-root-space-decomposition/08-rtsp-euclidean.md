---
title: "Köklerin Öklid uzayı"
source: content/A9-lie-algebras/06-root-space-decomposition/08-rtsp-euclidean.md
source_hash: "e3c483a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kökler karmaşık bir uzay üzerindeki doğrusal fonksiyonlardır. Şekillerde onları gerçek bir düzlemde, uzunlukları ve açıları olan vektörler olarak çizeriz. Bu kısım bu çizimleri haklı çıkarır.

## Dual uzay üzerinde bir form

@cor:rtsp-form-on-h sonucundaki $\lambda \mapsto t_\lambda$ izomorfizması $\kappa$'yı $H$'den $H^*$'a taşır. $\lambda, \mu \in H^*$ için şöyle koyarız:
$$ (\lambda, \mu) = \kappa(t_\lambda, t_\mu) = \lambda(t_\mu) = \mu(t_\lambda) . $$ {#eq:rtsp-form-dual}
Bu, $H^*$ üzerinde dejenere olmayan simetrik bir çift doğrusal formdur. $\alpha, \beta$ kökleri için @eq:rtsp-coroot şunu verir:
$$ \beta(h_\alpha) = \frac{2(\beta, \alpha)}{(\alpha, \alpha)} = \langle \beta, \alpha \rangle, $$ {#eq:rtsp-cartan-integer}
burada son sembol bu tam sayının kısa bir adıdır. $\beta$'ya göre doğrusaldır, $\alpha$'ya göre değildir. @prop:rtsp-form-sum ve $\dim L_\gamma = 1$ gereğince her $\lambda, \mu \in H^*$ için
$$ (\lambda, \mu) = \sum_{\gamma \in \Phi} \gamma(t_\lambda)\gamma(t_\mu) = \sum_{\gamma \in \Phi} (\gamma, \lambda)(\gamma, \mu) . $$ {#eq:rtsp-form-as-sum}

$\mathbb{C}$ üzerinde bir formun işareti yoktur: $(\lambda, \lambda)$ herhangi bir karmaşık sayı olabilir. Gerçek sayıları işin içine sokan adım, @eq:rtsp-cartan-integer ile verilen sayının tam sayı olmasıdır.

::: lemma lem:rtsp-rational (Rasyonel değerler) {lean="none: needs the rational form of the Killing form on the roots, which Mathlib does not state"}
$\alpha, \beta \in \Phi$ için $(\alpha, \beta)$ sayısı rasyoneldir ve
$$ \frac{1}{(\alpha, \alpha)} = \frac14\sum_{\gamma \in \Phi} \langle \gamma, \alpha \rangle^2 > 0 . $$ {#eq:rtsp-length}
:::

::: proof
$h_\alpha = 2t_\alpha/(\alpha, \alpha)$ olduğundan $\kappa(h_\alpha, h_\alpha) = 4/(\alpha, \alpha)$'dır. @prop:rtsp-form-sum gereğince $\kappa(h_\alpha, h_\alpha) = \sum_\gamma \gamma(h_\alpha)^2$'dir. $\gamma(h_\alpha) = \langle\gamma, \alpha\rangle$ sayıları tam sayıdır ve $\gamma = \pm\alpha$ için $\pm2$'dir. Demek ki toplam pozitif bir tam sayıdır ve bu, formülü ispatlar. Demek ki $(\alpha, \alpha)$ rasyoneldir ve $(\beta, \alpha) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$ da rasyoneldir.
:::

## Gerçek germe

::: theorem thm:rtsp-euclidean (Köklerin Öklid uzayı) {lean="none: Mathlib gives a root system of the roots but not the Euclidean space over ℝ in the book form"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri, $H$ onun maksimal bir toral alt cebiri ve $\Phi$ köklerin kümesi olsun. $E \subseteq H^*$, köklerin gerçek katsayılı bütün bileşimlerinin kümesi olsun.

1. $E$, $\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$ olan gerçek bir vektör uzayıdır. Her kök, $H^*$'ın $\Phi$'den seçilen bir tabanındaki köklerin rasyonel katsayılı bir bileşimidir.
2. $(\,\cdot\,, \cdot\,)$ formu $E$ üzerinde gerçek değerler alır ve $E$ üzerinde bir iç çarpımdır.
3. $\alpha, \beta \in \Phi$ için $\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$ sayısı bir tam sayıdır ve $\beta - \langle\beta, \alpha\rangle\alpha \in \Phi$'dir.
:::

::: proof
1. @lem:rtsp-root-facts gereğince $\Phi$, $H^*$'ı $\mathbb{C}$ üzerinde gerer. Demek ki $n = \dim_{\mathbb{C}} H$ olmak üzere, $H^*$'ın bir tabanını oluşturan $\alpha_1, \dots, \alpha_n$ kökleri seçebiliriz. $\beta \in \Phi$ olsun. O zaman $c_i \in \mathbb{C}$ olmak üzere $\beta = \sum_i c_i\alpha_i$'dir. İki tarafı $h_{\alpha_j}$'ye uygulayın:
$$ \sum_{i=1}^n \langle\alpha_i, \alpha_j\rangle c_i = \langle\beta, \alpha_j\rangle \qquad (j = 1, \dots, n) . $$ {#eq:rtsp-rational-system}
Bu, $c_i$'ler için katsayıları ve sağ tarafları tam sayı olan bir doğrusal sistemdir. $h_{\alpha_j}$ eş kökleri, $H$'nin bir tabanını oluşturan $t_{\alpha_j}$'lerin sıfırdan farklı katlarıdır. Demek ki, $H^*$ ve $H$'nin iki tabanı için $\alpha_i(h_{\alpha_j})$ sayılarının matrisi tersinirdir. $\mathbb{Q}$ üzerinde tersinir bir sistemin biricik çözümü rasyoneldir, dolayısıyla $c_i \in \mathbb{Q}$'dur.

Demek ki $E$, $\alpha_1, \dots, \alpha_n$'nin gerçek katsayılı bileşimlerinin kümesidir. Bu kökler $\mathbb{C}$ üzerinde bağımsızdır, dolayısıyla $\mathbb{R}$ üzerinde de bağımsızdır ve $\dim_{\mathbb{R}} E = n$'dir.

2. Kökler için formun değerleri rasyoneldir (@lem:rtsp-rational), dolayısıyla gerçek katsayılı bileşimler için gerçektir. Form simetrik ve çift doğrusaldır. $\lambda \in E$ olsun. @eq:rtsp-form-as-sum eşitliğinden $(\lambda, \lambda) = \sum_{\gamma \in \Phi} (\gamma, \lambda)^2$'dir; bu, gerçek sayıların karelerinin bir toplamıdır. Demek ki $(\lambda, \lambda) \geq 0$'dır. $0$ ise her $\gamma \in \Phi$ için $\gamma(t_\lambda) = (\gamma, \lambda) = 0$'dır. Kökler $H^*$'ı gerer, dolayısıyla $t_\lambda = 0$ ve $\lambda = 0$'dır.

3. Bu, @eq:rtsp-cartan-integer ile @cor:rtsp-reflection-closed sonucudur.
:::

Demek ki $E$ bir Öklid uzayıdır, köklerin $\sqrt{(\alpha, \alpha)}$ uzunlukları ve $\cos\theta = (\alpha, \beta)/\sqrt{(\alpha, \alpha)(\beta, \beta)}$ olan $\theta$ açıları vardır. Formun $E$ üzerinde $\alpha_1, \dots, \alpha_n$ tabanındaki matrisi, elemanları rasyonel olan pozitif tanımlı bir matristir (@def:positive-definite).

$\beta \mapsto \beta - \langle\beta, \alpha\rangle\alpha$ dönüşümü bu uzayda ne yapar? $\alpha$'ya ortogonal vektörleri sabit bırakır ve $\alpha$'yı $-\alpha$'ya gönderir. Demek ki $\alpha$'ya ortogonal hiperdüzleme göre yansımadır. 3. madde, altıgende olduğu gibi, bu yansımanın köklerin kümesini kendisine götürdüğünü söyler. Bölüm 7, bu özelliği olan bütün sonlu vektör kümelerini inceler.

::: example ex:rtsp-hexagon ($\mathfrak{sl}_3$'ün altıgeni düzgündür)
$\mathfrak{sl}_n$'de $\kappa(x, y) = 2n\operatorname{tr}(xy)$'dir (@prop:kill-sl-n). $\alpha = \varepsilon_i - \varepsilon_j$ için bu, $t_\alpha = \tfrac{1}{2n}(E_{ii} - E_{jj})$ ve $(\alpha, \alpha) = \alpha(t_\alpha) = \tfrac1n$ verir. $n = 3$ için $\alpha = \varepsilon_1 - \varepsilon_2$ ve $\beta = \varepsilon_2 - \varepsilon_3$ olsun. O zaman
$$ (\alpha, \alpha) = (\beta, \beta) = \tfrac13, \qquad (\alpha, \beta) = \beta(t_\alpha) = \tfrac16 \cdot (-1) = -\tfrac16, \qquad \cos\theta = \frac{-1/6}{1/3} = -\tfrac12 . $$
Açı $120$ derecedir. $\alpha + \beta$ için uzunluğun karesi $\tfrac13 + \tfrac13 - 2 \cdot \tfrac16 = \tfrac13$'tür ve bu vektör ikisinin tam ortasındadır. Demek ki altı kökün uzunlukları eşittir ve komşular $60$ derecelik bir açı oluşturur. Bu, @fig:rtsp-opening içindeki düzgün altıgendir.

@eq:rtsp-length formülünü kontrol ederiz. Köklerin $h_\alpha = \operatorname{diag}(1, -1, 0)$'daki değerleri $\pm2, \pm1, \pm1$'dir ve $\tfrac14 \cdot 12 = 3 = 1/(\alpha, \alpha)$'dır.
:::

::: check chk:rtsp-euclidean
1. $\mathfrak{sl}_3$'te $\alpha = \varepsilon_1 - \varepsilon_2$ ve $\beta = \varepsilon_1 - \varepsilon_3$ için $\langle\alpha, \beta\rangle$'yı, $\langle\beta, \alpha\rangle$'yı ve açıyı hesaplayın.
2. $\Phi$, $\mathfrak{sl}_2$'nin kökleri, $\alpha$ da bunlardan biri olsun. $(\alpha, \alpha)$'yı @eq:rtsp-length formülünden bulun.
3. $\alpha, \beta \in \Phi$ olsun. Ancak ve ancak $\langle\beta, \alpha\rangle = 0$ ise $\langle\alpha, \beta\rangle = 0$ olduğunu gösterin.
:::
