---
title: Tamlamaya genişletme
source: content/N3-real-analysis/03-complete-spaces/06-cmpl-extension.md
source_hash: "26ee8ea5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yoğun bir küme üzerinde tanımlı bir fonksiyonun, bütün uzaya çoğu zaman doğal bir genişlemesi vardır. Rasyonel sayılar üzerinde $q \mapsto 2^q$ fonksiyonu kökler ve kuvvetlerle tanımlanır ve $\sqrt 2$'ye yakın rasyonel sayılardaki değerleri $2^{\sqrt 2}$ için bir değer düşündürür. Bu kısım, böyle bir genişlemenin ne zaman var olduğunu ve tek olduğunu gösterir. Koşul düzgün sürekliliktir.

Her $\varepsilon > 0$ için, $d(a, a') < \delta$ olan bütün $a, a' \in A$ için $d_Y(f(a), f(a')) < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa, metrik uzaylar arasındaki bir $f \colon A \to Y$ dönüşümüne [düzgün sürekli]{.idx} denir. Gerçek fonksiyonlar için bu, @def:uniformly-continuous tanımıdır ve Bölüm 5 bu dönüşümleri genel olarak inceler. Her izometrik gömme, $\delta = \varepsilon$ ile düzgün süreklidir. Burada bu dönüşümlerin bir özelliğine ihtiyacımız var: düzgün sürekli bir dönüşüm Cauchy dizilerini Cauchy dizilerine gönderir. Gerçekten, $(a_n)$ bir Cauchy dizisiyse ve $\delta$, $\varepsilon$'a karşılık geliyorsa, büyük $m$ ve $n$ için $d(a_m, a_n) < \delta$ olur ve böylece $d_Y(f(a_m), f(a_n)) < \varepsilon$ olur.

::: theorem thm:cmpl-extension (Düzgün sürekli dönüşümlerin genişlemesi)
$A$, bir $X$ metrik uzayının yoğun bir alt kümesi olsun, $Y$ tam bir metrik uzay olsun ve $f \colon A \to Y$ düzgün sürekli olsun. O zaman öyle tek bir düzgün sürekli $g \colon X \to Y$ dönüşümü vardır ki her $a \in A$ için $g(a) = f(a)$ olur. Her $x \in X$ için ve $a_n \to x$ olan her $a_n \in A$ dizisi için şu eşitlik geçerlidir:
$$ g(x) = \lim_{n \to \infty} f(a_n) . $$
:::

::: proof
$x \in X$ olsun. $A$ yoğun olduğundan @thm:mtop-closure-limits, $a_n \to x$ olan bir $a_n \in A$ dizisi verir. Bu dizi, @prop:cmpl-cauchy-bounded gereğince bir Cauchy dizisidir. Bu yüzden $(f(a_n))$, $Y$'de bir Cauchy dizisidir ve $Y$ tam olduğundan bir limiti vardır. Limit diziye bağlı değildir. $b_n \in A$ olmak üzere $b_n \to x$ de geçerliyse $a_1, b_1, a_2, b_2, \dots$ karma dizisi $x$'e yakınsar. Dolayısıyla $f$ altındaki görüntüsü yakınsar ve onun iki alt dizisi $(f(a_n))$ ile $(f(b_n))$ dizilerinin limitleri aynıdır. $g(x)$'i bu limit olarak tanımlarız. $x \in A$ için sabit dizi $g(x) = f(x)$ verir.

$g$ dönüşümü düzgün süreklidir. $\varepsilon > 0$ olsun ve $\delta$, $f$ için $\varepsilon$'a karşılık gelsin. $d(x, x') < \delta$ olsun ve $A$'da $a_n \to x$ ile $a'_n \to x'$ seçin. O zaman $d(a_n, a'_n) \to d(x, x') < \delta$ olur, yani büyük $n$ için $d(a_n, a'_n) < \delta$ olur ve bu durumda $d_Y(f(a_n), f(a'_n)) < \varepsilon$ olur. Limitte $d_Y(g(x), g(x')) \le \varepsilon$ elde edilir. Böylece $\delta$, $g$ için $2\varepsilon$'a karşılık gelir.

Teklik için, $A$ üzerinde $h = f$ olan düzgün sürekli bir $h \colon X \to Y$ dönüşümü alalım. $a_n \in A$ için $a_n \to x$ ise, büyük $n$ için $d(a_n, x) < \delta$ olması $d_Y(h(a_n), h(x)) < \varepsilon$ verir, yani $h(a_n) \to h(x)$ olur. Ama $h(a_n) = f(a_n) \to g(x)$ olur. Böylece $h(x) = g(x)$ olur.
:::

::: lean thm:cmpl-extension
:::

Teklik ispatında yalnızca $h$'nin dizilerin limitlerini koruduğu kullanıldı. Bu yüzden genişleme, Bölüm 5'teki sürekli dönüşümler arasında bile tektir. Teorem, bir sonraki örneğin gösterdiği gibi, düzgün süreklilik olmadan bozulur.

::: example ex:cmpl-no-extension (Genişlemesi olmayan sürekli dönüşümler)
1. $\mathbb{R}$'nin yoğun bir alt kümesi olan $A = \mathbb{Q}$ üzerinde, $q < \sqrt 2$ için $f(q) = 0$ ve $q > \sqrt 2$ için $f(q) = 1$ olsun. Her rasyonel sayının çevresinde, üzerinde $f$'nin sabit olduğu bir aralık vardır. Bu yüzden $f$, $\mathbb{Q}$'daki dizilerin limitlerini korur. Ama $\sqrt 2$'ye aşağıdan ve yukarıdan yaklaşan dizilerin $f$ altındaki limitleri $0$ ve $1$'dir. Bu yüzden hiçbir genişleme $\sqrt 2$'de limitleri korumaz.
2. $[0, 1]$ içinde yoğun olan $A = (0, 1]$ üzerinde $f(x) = 1/x$ fonksiyonu süreklidir. Bu fonksiyonun $[0, 1]$ üzerine gerçek değerli ve limitleri koruyan bir genişlemesi yoktur, çünkü $f(1/n) = n$ dizisinin limiti yoktur.
:::

## 2'nin kuvvetleri

Genişleme teoremi, gerçek üslü kuvvetleri tanımlar. $m \ge 1$ olmak üzere $q = k/m$ rasyonel sayısı için $2^q$, $2^k$'nin pozitif $m$. dereceden kökü olsun (@thm:reals-nth-root). Bu değer, $q$'nun kesir olarak nasıl yazıldığına bağlı değildir ve $2^{q + r} = 2^q 2^r$ kuralı ile $q < r$ için $2^q < 2^r$ kuralı rasyonel üsler için geçerlidir.

::: example ex:cmpl-power-extension ($2^q$'nun gerçek üslere genişletilmesi)
$[0, 1]$'in yoğun alt kümesi $A = \mathbb{Q} \cap [0, 1]$ üzerinde $q \mapsto 2^q$ dönüşümü düzgün süreklidir. Önce, binom teoremi gereğince $(1 + \tfrac1n)^n \ge 1 + n \cdot \tfrac1n = 2$ olduğundan $2^{1/n} \le 1 + \tfrac1n$ olur. Şimdi $p < q$, $[0, 1]$ içinde $q - p < \tfrac1n$ olan iki rasyonel sayı olsun. O zaman
$$ 0 < 2^q - 2^p = 2^p (2^{q - p} - 1) < 2 \big(2^{1/n} - 1\big) \le \tfrac2n . $$
Böylece $\delta = \tfrac1n$, $\varepsilon = \tfrac2n$'e karşılık gelir. @thm:cmpl-extension gereğince, @fig:cmpl-extension içindeki resimde olduğu gibi, rasyonel noktalarda $2^q$ ile uyuşan ve $[0, 1]$ üzerinde düzgün sürekli olan tek bir fonksiyon vardır. Bu fonksiyonun $x$'teki değeri, $x$'e yakınsayan herhangi bir rasyonel $a_n$ dizisi için $2^{a_n}$'nin limitidir.
:::

::: figure fig:cmpl-extension {fig=n3-cmpl-extension width=0.45}
$[0, 1]$ aralığındaki paydası en çok $12$ olan $q$ rasyonel sayılarında $2^q$ değerleri, nokta olarak çizilmiştir. Noktalar tek bir eğri üzerinde durur. Bu eğri, aralarındaki boşlukları dolduran $2^x$ genişlemesinin grafiğidir.
:::

Aynı akıl yürütme her sınırlı aralıkta işler ve her gerçek $x$ için $2^x$ değerini verir. N1 ise bunun yerine $2^x = \exp(x \ln 2)$ tanımını yapar (@def:real-power). $\exp(x \ln 2)$ fonksiyonu rasyonel noktalarda $2^q$ ile uyuşur ve $[0, 1]$ üzerinde düzgün süreklidir. Bu yüzden teoremin teklik ifadesi gereğince iki tanım aynı fonksiyonu verir.

## Tamlamanın tekliği

Şimdi @thm:cmpl-completion-exists teoreminin 2. maddesini ispatlayalım. $(Y, j)$, $X$'in bir tamlaması olsun. $f = j \circ \iota^{-1}$ dönüşümü, $\widehat{X}$'in yoğun alt kümesi $\iota(X)$ üzerinde tanımlıdır ve değerlerini tam $Y$ uzayından alır. Bu dönüşüm bir izometrik gömmedir, dolayısıyla düzgün süreklidir. @thm:cmpl-extension gereğince $\varphi \circ \iota = j$ olan bir $\varphi \colon \widehat{X} \to Y$ dönüşümüne genişler ve $\varphi$ tektir. $\varphi$ dönüşümü bir izometrik gömmedir: $\xi, \eta \in \widehat{X}$ için $\iota(x_n) \to \xi$ ve $\iota(y_n) \to \eta$ seçin. O zaman
$$ d_Y(\varphi(\xi), \varphi(\eta)) = \lim d_Y(j(x_n), j(y_n)) = \lim d(x_n, y_n) = \lim \widehat{d}(\iota(x_n), \iota(y_n)) = \widehat{d}(\xi, \eta) . $$
Görüntüsü $\varphi(\widehat{X})$, $\widehat{X}$'e izometriktir, bu yüzden tamdır ve @thm:cmpl-closed-subspace gereğince $Y$'de kapalıdır. Yoğun $j(X)$ kümesini içerir, dolayısıyla $j(X)$'in kapanışını, yani $Y$'yi içerir. Böylece $\varphi$ örtendir ve bir izometridir.

::: check chk:cmpl-extension
1. $\mathbb{Q}$ üzerindeki $f(q) = q^2$ fonksiyonu $\mathbb{R}$ üzerinde düzgün sürekli bir fonksiyona genişler mi? $\mathbb{Q} \cap [0, 1]$ üzerinde genişler mi?
2. $(0, 1]$ üzerindeki $f(x) = \sin(1/x)$ fonksiyonunun $[0, 1]$ üzerine sürekli bir genişlemesi olmadığını gösterin.
3. $f \colon A \to Y$, $X$'in yoğun bir $A$ alt kümesinin tam bir $Y$ uzayına izometrik gömmesi olsun. Bu dönüşümün $g$ genişlemesinin, $X$'in bir izometrik gömmesi olduğunu gösterin.
:::
