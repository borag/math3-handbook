---
title: "Yeniden üreten çekirdekli Hilbert uzayları"
source: content/C5-data-analysis/11-kernel-methods/03-krn-rkhs.md
source_hash: "f3573273"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çekirdek yöntemi, bir sınıflandırıcının karar fonksiyonu gibi bir fonksiyon uydurur. Bu kısım, çekirdekten, böyle fonksiyonların iç çarpımlı tam bir uzayını kurar. Kuruluş, pozitif tanımlı her çekirdeğin özniteliklerin bir iç çarpımı olduğunu ispatlar.

## Tanım

$\mathcal{X} \to \mathbb{R}$ fonksiyonlarının bir vektör uzayında toplam ve kat noktasaldır: $(f + g)(x) = f(x) + g(x)$ ve $(a f)(x) = a f(x)$. Tam bir iç çarpım uzayı, bir metrik uzay olarak $\lVert f - g \rVert$ uzaklığına göre tam olan bir iç çarpım uzayıdır (@def:inner-product-space).

::: definition def:krn-rkhs (Yeniden üreten çekirdekli Hilbert uzayı)
$\mathcal{H}$, $\mathcal{X} \to \mathbb{R}$ fonksiyonlarının, bir $\langle \cdot, \cdot \rangle_{\mathcal{H}}$ iç çarpımına göre tam olan bir vektör uzayı olsun. Bir $k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ fonksiyonu şu iki kuralı sağlıyorsa $\mathcal{H}$'nin bir yeniden üreten çekirdeğidir:

1. her $x \in \mathcal{X}$ için $k(\cdot, x) \in \mathcal{H}$ ve
2. her $f \in \mathcal{H}$ ve her $x \in \mathcal{X}$ için $f(x) = \langle f, k(\cdot, x) \rangle_{\mathcal{H}}$.

Yeniden üreten çekirdeği olan bir uzaya **yeniden üreten çekirdekli Hilbert uzayı** (reproducing kernel Hilbert space) ya da RKHS denir. Kural 2'ye **yeniden üretme özelliği** (reproducing property) denir.
:::

::: lean def:krn-rkhs
:::

Kural 2, $f = k(\cdot, y)$'ye uygulanınca $k(x, y) = \langle k(\cdot, y), k(\cdot, x) \rangle_{\mathcal{H}}$ verir. Demek ki $k$, $\mathcal{H}$'ye giden $\varphi(x) = k(\cdot, x)$ öznitelik dönüşümüyle, @prop:krn-closure önermesinin 1. maddesi gereğince pozitif tanımlı bir çekirdektir.

$\mathbb{R}^p$ üzerindeki $\langle x, y \rangle$ doğrusal çekirdeği için uzay, $\langle f_w, f_v \rangle_{\mathcal{H}} = \langle w, v \rangle$ olmak üzere $f_w(x) = \langle w, x \rangle$ doğrusal fonksiyonlarının kümesidir. $\mathbb{R}^p$ tam olduğu için bu uzay da tamdır, $k(\cdot, x) = f_x$'i içerir ve $\langle f_w, f_x \rangle_{\mathcal{H}} = \langle w, x \rangle = f_w(x)$ olur. Demek ki doğrusal bir fonksiyonun normu ağırlık vektörünün uzunluğudur; C4'ün destek vektör makinesinin minimize ettiği nicelik budur.

## Değerlendirme süreklidir

::: proposition prop:krn-evaluation (Değerlendirme normla sınırlıdır)
$\mathcal{H}$, çekirdeği $k$ olan bir RKHS olsun. Bütün $f \in \mathcal{H}$ ve $x, y \in \mathcal{X}$ için şunlar geçerlidir:
$$ |f(x)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x)} , \qquad |f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{k(x, x) + k(y, y) - 2 k(x, y)} . $$
Dolayısıyla $\lVert f_m - f \rVert_{\mathcal{H}} \to 0$ ise her $x$'te $f_m(x) \to f(x)$ olur; bu yakınsama, $k(x, x)$'in sınırlı olduğu her küme üzerinde düzgündür.
:::

::: proof
Yeniden üretme özelliği ve Cauchy-Schwarz eşitsizliği (@thm:orth-cauchy-schwarz) gereğince $|f(x)| = |\langle f, k(\cdot, x) \rangle_{\mathcal{H}}| \le \lVert f \rVert_{\mathcal{H}} \lVert k(\cdot, x) \rVert_{\mathcal{H}}$ ve $\lVert k(\cdot, x) \rVert_{\mathcal{H}}^2 = k(x, x)$ olur. Aynı yolla $f(x) - f(y) = \langle f, k(\cdot, x) - k(\cdot, y) \rangle_{\mathcal{H}}$'dir ve $k(\cdot, x) - k(\cdot, y)$'nin normunun karesi $k(x, x) + k(y, y) - 2 k(x, y)$'dir. Son iddia, $f_m - f$'ye uygulanan birinci sınırdır.
:::

::: lean prop:krn-evaluation
:::

Gauss çekirdeği için ikinci sınır $|f(x) - f(y)| \le \lVert f \rVert_{\mathcal{H}} \sqrt{2 - 2 k(x, y)}$ biçimindedir. Normu küçük olan bir fonksiyon, uzaklığı $\sigma$'nın çok altında olan noktalar arasında az değişir. Bu yüzden norm üzerindeki bir ceza, $\sigma$ ölçeğindeki pürüzlülük üzerinde bir cezadır ve @sec:krn-representer onu böyle kullanır.

## Her çekirdeğin bir uzayı vardır

::: theorem thm:krn-moore-aronszajn (Moore ve Aronszajn)
$k$, $\mathcal{X}$ üzerinde pozitif tanımlı bir çekirdek olsun. $\mathcal{X}$ üzerindeki fonksiyonların, yeniden üreten çekirdeği $k$ olan tek bir $\mathcal{H}_k$ RKHS'si vardır. $x \in \mathcal{X}$ olmak üzere $k(\cdot, x)$ fonksiyonlarının gerdiği $\mathcal{H}_0$ uzayı $\mathcal{H}_k$ içinde yoğundur.
:::

::: proof
*Gerilen uzay üzerinde bir iç çarpım.* $\mathcal{H}_0$ içindeki $f = \sum_i a_i k(\cdot, x_i)$ ve $g = \sum_j b_j k(\cdot, y_j)$ için şöyle tanımlayın:
$$ \langle f, g \rangle_0 = \sum_i \sum_j a_i b_j \, k(x_i, y_j) = \sum_j b_j f(y_j) = \sum_i a_i g(x_i) . $$
Ortadaki ifade $f$'ye, sağdaki ifade ise $g$'ye yalnızca değerleri aracılığıyla bağlıdır. Dolayısıyla sayı, $f$ ve $g$'nin toplam olarak nasıl yazıldığına bağlı değildir. Bilineer ve simetriktir, @eq:krn-psd gereğince $\langle f, f \rangle_0 = a^{\mathsf T} K a \ge 0$ ve $\langle f, k(\cdot, x) \rangle_0 = f(x)$ olur. Her gerçek $t$ için $0 \le \langle f + t g, f + t g \rangle_0$'dır; bu, $t$'ye göre kuadratiktir, dolayısıyla diskriminantı $\langle f, g \rangle_0^2 \le \langle f, f \rangle_0 \langle g, g \rangle_0$ verir. $g = k(\cdot, x)$ ile bu, $f(x)^2 \le \langle f, f \rangle_0 \, k(x, x)$ verir. Demek ki $\langle f, f \rangle_0 = 0$, $f = 0$ olmasını zorunlu kılar ve $\mathcal{H}_0$ bir iç çarpım uzayıdır. @prop:krn-evaluation önermesinin sınırları $\mathcal{H}_0$ içinde geçerlidir.

*Cauchy dizileri noktasal olarak yakınsar.* $(f_m)$, $\mathcal{H}_0$ içinde bir Cauchy dizisi olsun. Sınır gereğince $|f_m(x) - f_l(x)| \le \lVert f_m - f_l \rVert_0 \sqrt{k(x, x)}$ olur, dolayısıyla $(f_m(x))$, limiti $f(x)$ olan bir gerçek sayı Cauchy dizisidir. Noktasal limit $0$ ise $\lVert f_m \rVert_0 \to 0$ olduğunu iddia ediyoruz. Normlar sınırlıdır; $B$ bir sınır olsun. $\varepsilon > 0$ verilsin; $m, l \ge N$ için $\lVert f_m - f_l \rVert_0 < \varepsilon$ olan bir $N$ alın. Bir $m \ge N$ sabitleyin ve $f_m = \sum_i a_i k(\cdot, x_i)$ yazın. O zaman
$$ \lVert f_m \rVert_0^2 = \langle f_m, f_m - f_l \rangle_0 + \sum_i a_i f_l(x_i) \le B \varepsilon + \sum_i a_i f_l(x_i) , $$
olur ve son toplam $l \to \infty$ iken 0'a yakınsar. Demek ki her $m \ge N$ için $\lVert f_m \rVert_0^2 \le B \varepsilon$'dur.

*Fonksiyonlar olarak tamlama.* $\widehat{\mathcal{H}}$, $\mathcal{H}_0$ metrik uzayının tamlaması, yani Cauchy dizilerinin sınıfları olsun (@thm:cmpl-completion-exists). $(f_m)$'nin sınıfını $f$ noktasal limitine gönderin. Aynı sınıftaki iki dizinin farkı, normları 0'a yakınsayan bir dizidir, dolayısıyla sınır gereğince limitleri aynıdır. Limitleri aynı olan iki dizinin farkı, limiti 0 olan bir Cauchy dizisidir, dolayısıyla iddia gereğince bu diziler aynı sınıftadır. Demek ki dönüşüm iyi tanımlı ve birebirdir; ayrıca doğrusaldır. $\mathcal{H}_k$, $\langle f, g \rangle = \lim_m \langle f_m, g_m \rangle_0$ ile, bu dönüşümün görüntüsü olsun. Limit vardır, çünkü Cauchy-Schwarz eşitsizliğinden şu geçerlidir:
$$ |\langle f_m, g_m \rangle_0 - \langle f_l, g_l \rangle_0| \le \lVert f_m - f_l \rVert_0 \lVert g_m \rVert_0 + \lVert f_l \rVert_0 \lVert g_m - g_l \rVert_0 . $$
Limit temsilcilere bağlı değildir: $(f'_m)$, $(f_m)$'nin sınıfındaysa $|\langle f_m - f'_m, g_m \rangle_0| \le \lVert f_m - f'_m \rVert_0 \lVert g_m \rVert_0 \to 0$ olur; $g$ için de aynısı geçerlidir. Limit bilineer, simetrik ve $\ge 0$'dır; $\lVert f \rVert = \lim_m \lVert f_m \rVert_0$ ise tamlamanın uzaklığıdır. $\lVert f \rVert = 0$ ise $(f_m)$'nin sınıfı 0'ın sınıfıdır, dolayısıyla fonksiyonlara giden dönüşüm birebir olduğundan $f = 0$'dır. Demek ki bu bir iç çarpımdır, $\mathcal{H}_k$ tamdır ve sabit dizilerin görüntüsü olan $\mathcal{H}_0$ onun içinde yoğundur. $(f_m)$'nin limiti olan $f$ için $\langle f, k(\cdot, x) \rangle = \lim_m \langle f_m, k(\cdot, x) \rangle_0 = \lim_m f_m(x) = f(x)$ olur. Demek ki $\mathcal{H}_k$, çekirdeği $k$ olan bir RKHS'dir.

*Teklik.* $\mathcal{G}$, çekirdeği $k$ olan bir RKHS olsun. $\mathcal{H}_0$'ı, $\langle k(\cdot, x), k(\cdot, y) \rangle_{\mathcal{G}} = k(x, y)$ ile, dolayısıyla $\langle \cdot, \cdot \rangle_0$ iç çarpımıyla içerir. $\mathcal{H}_0$'ın bir Cauchy dizisi $\mathcal{G}$ içinde yakınsar ve @prop:krn-evaluation gereğince $\mathcal{G}$ içindeki limiti noktasal limitidir. Demek ki $\mathcal{G}$, $\mathcal{H}_k$'yi aynı iç çarpımla içerir ve $\mathcal{H}_k$ tam olduğundan $\mathcal{G}$ içinde kapalıdır. $g \in \mathcal{G}$ olsun, $d$ onun $\mathcal{H}_k$'ye uzaklığı olsun ve $\lVert g - h_m \rVert_{\mathcal{G}} \to d$ olan $h_m \in \mathcal{H}_k$ alın. Paralelkenar yasası
$$ \tfrac14 \lVert h_m - h_l \rVert^2 = \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - \big\lVert g - \tfrac12 (h_m + h_l) \big\rVert^2 \le \tfrac12 \lVert g - h_m \rVert^2 + \tfrac12 \lVert g - h_l \rVert^2 - d^2 , $$
verir ve bu, 0'a yakınsar. Demek ki $h_m$, $\lVert g - h \rVert = d$ olan bir $h \in \mathcal{H}_k$'ye yakınsar. $u \in \mathcal{H}_k$ ve gerçek $t$ için $\lVert g - h - t u \rVert^2 \ge d^2$'dir, dolayısıyla $\langle g - h, u \rangle_{\mathcal{G}} = 0$ olur. $u = k(\cdot, x)$ ile bu, her $x$ için $(g - h)(x) = 0$ verir. Demek ki $g = h \in \mathcal{H}_k$ ve $\mathcal{G} = \mathcal{H}_k$'dir.
:::

::: lean thm:krn-moore-aronszajn
:::

Teorem @sec:krn-opening kısmının sorusunu cevaplar. Bir $k$ fonksiyonu, ancak ve ancak pozitif tanımlı bir çekirdekse bir öznitelik dönüşümünün iç çarpımıdır ve $\varphi(x) = k(\cdot, x) \in \mathcal{H}_k$ onun bir öznitelik dönüşümüdür.

## Mercer teoremi

Kompakt bir aralıkta sürekli bir çekirdeğin, özfonksiyonlardan yapılmış bir öznitelik dönüşümü vardır; tıpkı bir Gram matrisinin, spektral teorem gereğince, özvektörlerden yapılmış bir öznitelik dönüşümü olması gibi.

::: theorem thm:krn-mercer (Mercer) {lean="none: Mathlib has no spectral theorem for a compact self-adjoint integral operator on L^2 with continuous eigenfunctions, on which the series of Mercer rests"}
$k$, $[a, b]$ üzerinde sürekli ve pozitif tanımlı bir çekirdek olsun; sürekli $f$ için $T f(x) = \int_a^b k(x, y) f(y) \, dy$ olsun. $T e_j = \mu_j e_j$ olan ve $j = l$ ise $\int_a^b e_j e_l = 1$, değilse bu integrali $0$ olan $\mu_1 \ge \mu_2 \ge \dots \ge 0$ sayıları ve sürekli $e_1, e_2, \dots$ fonksiyonları vardır; öyle ki
$$ k(x, y) = \sum_j \mu_j \, e_j(x) \, e_j(y) , $$
olur ve seri $[a, b] \times [a, b]$ üzerinde mutlak ve düzgün yakınsar.
:::

Mercer bu teoremi 1909'da ispatladı [@mercer1909]. Teorem, kareleri toplanabilir dizilere giden $\varphi(x) = (\sqrt{\mu_j} \, e_j(x))_j$ öznitelik dönüşümünü verir. Onu daha sonra kullanmayız.

## Bağlantı: Hilbert uzayları {#sec:krn-link-n6 link=N6}

N6, tam bir iç çarpım uzayına Hilbert uzayı der ve onun hakkında, bu kısmın özel durumlarda kullandığı iki olguyu ispatlar. Her kapalı alt uzayın bir ortogonal izdüşümü vardır; bu, yukarıdaki teklik ispatında paralelkenar yasasıyla yapılan akıl yürütmedir. Ve her sürekli doğrusal $\ell$ fonksiyoneli, Riesz temsil teoremi gereğince, tek bir $g$ için $\ell(f) = \langle f, g \rangle$ biçimindedir.

Bu olgularla daha kısa bir tanım vardır. Bir RKHS, $\mathcal{X}$ üzerindeki fonksiyonların, her $f \mapsto f(x)$ değerlendirmesinin sürekli olduğu bir Hilbert uzayıdır. O zaman Riesz, $x$'teki değerlendirmeyi temsil eden $k(\cdot, x)$ fonksiyonunu verir ve yeniden üretme özelliği onun tanımlayıcı denklemidir. @prop:krn-evaluation bunun karşıtıdır.

::: check chk:krn-rkhs
1. Doğrusal çekirdeğin doğrusal fonksiyonlar uzayında, $\mathbb{R}^2$ üzerindeki $f(x) = 3 x_1 - 4 x_2$ için $\lVert f \rVert_{\mathcal{H}}$'yi bulun ve @prop:krn-evaluation önermesini $x = (1, 1)$'de kontrol edin.
2. $f = k(\cdot, x_1) - k(\cdot, x_2)$ olsun; burada $k$, 1 genişlikli Gauss çekirdeğidir ve doğru üzerinde $x_1 = 0$, $x_2 = 1$'dir. $\lVert f \rVert_{\mathcal{H}}^2$'yi bulun.
3. Gauss çekirdeğinin RKHS'sindeki her fonksiyon neden sınırlı olmalıdır?
:::
