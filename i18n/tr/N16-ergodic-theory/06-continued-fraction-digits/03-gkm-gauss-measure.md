---
title: "Gauss ölçüsü"
source: content/N16-ergodic-theory/06-continued-fraction-digits/03-gkm-gauss-measure.md
source_hash: "10f23d83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü değişmez değildir: $\{ x : a_1(x) = 1 \}$ kümesinin uzunluğu $\frac12$'dir, ama ters görüntüsünün uzunluğu $\sum_k m(I(k, 1)) = \sum_k \frac{1}{(k + 1)(2k + 1)} = 0.386$'dır.

::: definition def:gkm-gauss-measure (Gauss ölçüsü)
$[0, 1)$ üzerinde aşağıdaki eşitlikle verilen $\mu$ olasılık ölçüsüne **Gauss ölçüsü** (Gauss measure) denir:
$$ \mu(E) = \frac{1}{\log 2} \int_E \frac{dx}{1 + x} . $$ {#eq:gkm-gauss-measure}
:::

Bir $(a, b)$ aralığı için $\mu((a, b)) = \log_2 \frac{1 + b}{1 + a}$'dır. Yoğunluk $\frac{1}{2 \log 2} = 0.7213$ ile $\frac{1}{\log 2} = 1.4427$ arasındadır, dolayısıyla her $E$ Borel kümesi için
$$ \frac{1}{2 \log 2} \, m(E) \le \mu(E) \le \frac{1}{\log 2} \, m(E) $$ {#eq:gkm-compare}
olur. Demek ki $m$ ile $\mu$'nün sıfır ölçülü kümeleri aynıdır.

::: theorem thm:gkm-gauss-measure (Gauss ölçüsünün değişmezliği)
$G$ dönüşümü Gauss ölçüsünü korur, dolayısıyla $([0, 1), \mu, G)$ bir sistemdir.
:::

::: proof
@ex:mps-gauss, $\mu$'nün $\rho$ yoğunluğu için $\mathcal{L}\rho = \rho$ olduğunu kontrol eder. Burada aralıklarla bir ispat veriyoruz. $0 < t \le 1$ olan $[0, t)$ kümeleri, Borel kümelerini üreten bir π-sistemi oluşturur, dolayısıyla @prop:mps-pi-system gereğince bunları test etmek yeter. Rasyonel sayılar dışında, $G^{-1}[0, t)$ kümesi, $k \ge 1$ için $(\frac{1}{k + t}, \frac1k)$ aralıklarının birleşimidir. Demek ki
$$ \mu(G^{-1}[0, t)) = \sum_{k \ge 1} \log_2 \frac{1 + \frac1k}{1 + \frac{1}{k + t}} = \sum_{k \ge 1} \Big( \log_2 \frac{k + 1}{k + 1 + t} - \log_2 \frac{k}{k + t} \Big) . $$
$\log_2 \frac{K + 1}{K + 1 + t} \to 0$ olduğundan toplam teleskopik olarak $\log_2(1 + t) = \mu([0, t))$'ye iner.
:::

@fig:gkm-map içinde, $E$'nin ters görüntülerinin Gauss ölçülerinin toplamı $E$'nin ölçüsünü verir.

::: figure fig:gkm-map {fig=n16-gkm-map width=0.75}
Düşey eksende $E = [0.4, 0.7]$ ve yatay eksende ters görüntüleriyle, $G$'nin ilk kolları. $\mu(E) = 0.2801$'dir ve ilk üç ters görüntünün ölçüleri $0.1102$, $0.0479$ ve $0.0268$'dir.
:::

## Yoğunluk nereden gelir

İspat yoğunluğu kontrol eder, ama nasıl bulunacağını söylemez. $G$ dönüşümü ilk basamağı unutur. Unuttuğu basamakları ikinci bir $y$ koordinatında saklayalım: $x$, $Gx$ olduğunda $y$ yeni ilk basamak olarak $a_1(x)$'i alsın.

::: proposition prop:gkm-extension (Gauss dönüşümünün doğal genişlemesi)
$X \times X$ üzerinde şunlar tanımlansın:
$$ \widehat{G}(x, y) = \Big( Gx, \ \frac{1}{a_1(x) + y} \Big) , \qquad \widehat\mu(E) = \frac{1}{\log 2} \iint_E \frac{dx \, dy}{(1 + xy)^2} . $$ {#eq:gkm-extension}

1. $\widehat{G}$ dönüşümü $X \times X$'ten kendisine birebir örtendir ve $\widehat\mu$ olasılık ölçüsünü korur.
2. Birinci koordinat $\widehat\mu$'yü $\mu$'ye gönderir.
3. $(X \times X, \widehat\mu, \widehat{G})$ sistemi, $(X, \mu, G)$'nin doğal genişlemesine izomorftur.
:::

::: proof
1. Bir $(u, v) \in X \times X$ noktasının tek bir ters görüntüsü vardır: $a_1(x)$, $k = a_1(v)$ olmak zorundadır ve o zaman $y = \frac1v - k$ ve $x = \frac{1}{k + u}$'dur. $a_1(x) = k$ şeridi üzerinde $u = \frac1x - k$ ve $v = \frac{1}{k + y}$'dir. Demek ki Jacobi determinantının mutlak değeri $x^{-2} (k + y)^{-2}$'dir ve $1 + uv = \frac{1/x + y}{k + y} = \frac{1 + xy}{x (k + y)}$'dir. Demek ki $(1 + uv)^{-2} \, du \, dv = (1 + xy)^{-2} \, dx \, dy$'dir. Değişken değiştirme (@thm:cvar-change-of-variables) gereğince $\widehat{G}$, her şerit üzerinde $\widehat\mu$'yü korur. Şeritlerin görüntüleri ayrıktır ve $X \times X$'i doldurur.
2. $0 < x < 1$ için $\int_0^1 \frac{dy}{(1 + xy)^2} = \frac1x \big( 1 - \frac{1}{1 + x} \big) = \frac{1}{1 + x}$'tir. Demek ki görüntünün yoğunluğu $\mu$'nünküdür ve $\widehat\mu$ bir olasılık ölçüsüdür.
3. @thm:mps-natural-extension içindeki doğal genişlemenin bir noktası, $X$'te $G x_{i+1} = x_i$ olan bir $(x_0, x_1, \dots)$ geçmişidir. $(x, y)$'yi, $\widehat{G}^{-i}(x, y)$'nin birinci koordinatlarının geçmişine gönderin. $y = [0; b_1, b_2, \dots]$ ile bu, $x_0 = x$ ve $x_i = [0; b_i, \dots, b_1, a_1, a_2, \dots]$'dir. Demek ki dönüşüm birebirdir ve $b_i = a_1(x_i)$ geçmişten okunabildiği için örtendir. Dönüşüm ölçülebilirdir ve $y$, $[0; a_1(x_1), \dots, a_1(x_n)]$ sayılarının limiti olduğundan tersi de ölçülebilirdir. $\widehat{G}$'yi doğal genişlemenin dönüşümüne taşır. 1 ve 2 gereğince her $n$ için $x_n$ koordinatının dağılımı $\mu$'dür. @thm:mps-natural-extension teoreminin 1. maddesi gereğince böyle yalnız bir olasılık ölçüsü vardır.
:::

$(1 + xy)^{-2}$ yoğunluğu $x$ ve $y$'ye göre simetriktir. Demek ki basamakları sağdan sola okuduğumuzda dağılımları aynıdır.

@fig:gkm-extension içinde görüldüğü gibi $\widehat{G}$, @prop:mps-baker içindeki fırıncı dönüşümü gibi, ama sonsuz çoklukta şeritle işler.

::: figure fig:gkm-extension {fig=n16-gkm-extension width=0.95}
Sol: üzerlerinde $\widehat\mu$'nün yoğunluğunun sabit olduğu çizgilerle ve $a_1(x) = 1, 2, 3$ şeritleriyle kare. Sağ: bunların $\widehat{G}$ altındaki görüntüleri; bunlar $a_1(y) = 1, 2, 3$ şeritleridir. Bir şerit ile görüntüsünün ölçüsü aynıdır.
:::

@eq:gkm-matrix içindeki çarpanlar simetriktir. Demek ki satırları $(p_{n-1}, q_{n-1})$ ve $(p_n, q_n)$ olan devrik çarpım, ters sırada alınan basamaklara ait çarpımdır. İkinci sütunu şunu verir:
$$ \frac{q_{n-1}}{q_n} = [0; a_n, a_{n-1}, \dots, a_1] . $$ {#eq:gkm-reverse}
$\widehat{G}$'nin formülünü $y = 0$ için de kullanırsak $\widehat{G}^n(x, 0) = \big( G^n x, \frac{q_{n-1}(x)}{q_n(x)} \big)$ olur (bkz. @exr:gkm-pair-law).

::: check chk:gkm-gauss-measure
1. Mertebesi $1$ olan $I(k)$ aralığı için $\mu(I(k))$'yi hesaplayın.
2. $\mu(I(1, 2))$'yi hesaplayın ve $\frac{1}{12}$ uzunluğuyla karşılaştırın.
3. $\widehat{G}$, $a_1(x) = 1$ şeridinde $X \times X$'in hangi noktasını sabit bırakır?
:::
