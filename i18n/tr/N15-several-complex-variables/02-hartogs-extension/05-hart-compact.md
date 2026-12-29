---
title: "İki ya da daha çok değişkende kompakt destek"
source: content/N15-several-complex-variables/02-hartogs-extension/05-hart-compact.md
source_hash: "8a526964"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde $\bar\partial u = f$'nin kompakt destekli bir çözümünün olması için sonsuz çoklukta sayı 0 olmalıdır. İki değişkende bir fonksiyon için iki denklem vardır ve daha da çok koşul bekleyebilirsiniz. Bunun tersi doğrudur.

## İki değişken

$f = f_1 \, d\bar z + f_2 \, d\bar w$, $\mathbb{C}^2$ üzerinde kompakt destekli ve $\bar\partial f = 0$ olan bir $(0, 1)$-formu olsun. Koordinatlarla bu koşul $\frac{\partial f_2}{\partial \bar z} = \frac{\partial f_1}{\partial \bar w}$'dir. Sabit $z$ için yalnızca ikinci denklemi, $\frac{\partial u}{\partial \bar w} = f_2$'yi, kullanır ve Cauchy dönüşümünü alırız:
$$ u(z, w) = \frac1\pi \int_{\mathbb{C}} \frac{f_2(z, \zeta)}{w - \zeta} \, d\lambda(\zeta) . $$ {#eq:hart-two}
Uzaktaki bir $z = \text{sabit}$ doğrusuna bakın. Bu doğru $f$'nin desteğiyle karşılaşmaz, dolayısıyla bu doğrunun tamamında $f_2(z, \cdot) = 0$ ve $u(z, \cdot) = 0$'dır. $u$ ayrıca desteğin dışında holomorftur. Demek ki $u$ bir açık küme üzerinde 0'dır, dolayısıyla desteğin dışında onunla bağlantılı olan her şeyin üzerinde de 0'dır. @fig:hart-support bunu gösterir.

::: figure fig:hart-support {fig=n15-hart-support width=0.65}
$f$'nin $\mathbb{C}^2$ içindeki desteği; $z$ için bir, $w$ için bir gerçek yönle çizilmiştir. Sağdaki düşey doğrular desteğe değmez, dolayısıyla onların üzerinde $u = 0$'dır. Desteğin dışında $u$ holomorftur ve 0 değeri bütün açık renkli bölgeye yayılır. Küçük delikte $u$, 0'dan farklı olabilir.
:::

Bu akıl yürütme momentler hakkında da bir şey söyler. Her sabit $z$ için $u(z, \cdot)$ fonksiyonu kompakt desteklidir. Demek ki her $z$ ve her $j$ için bütün $\int \zeta^j f_2(z, \zeta) \, d\lambda(\zeta)$ momentleri 0'dır. Bunu doğrudan da görebilirsiniz. $\frac{\partial f_2}{\partial \bar z} = \frac{\partial f_1}{\partial \bar w}$ gereğince moment, $z$'nin bir tam fonksiyonudur ve büyük $\lvert z \rvert$ için 0'dır. $\bar\partial f = 0$ koşulu bütün moment koşullarını içerir.

## Teorem

::: theorem thm:hart-compact (Kompakt destekli denklem) {lean="none: not in Mathlib"}
$n \ge 2$ ve $1 \le k \le \infty$ olsun. $f = \sum_j f_j \, d\bar z_j$, $\mathbb{C}^n$ üzerinde $f_j \in C^k_c(\mathbb{C}^n)$ ve $\bar\partial f = 0$ olan, $(0, 1)$ tipinde bir form olsun. O zaman $\bar\partial u = f$ olan tam olarak bir $u \in C^1_c(\mathbb{C}^n)$ fonksiyonu vardır. $u$, $C^k$ sınıfındandır ve $\mathbb{C}^n \setminus \operatorname{supp} f$'nin sınırsız bileşeni üzerinde 0'dır.
:::

Burada $\operatorname{supp} f$, $f_j$'lerin desteklerinin birleşimidir.

::: proof
Noktaları, $w = z_n$ olmak üzere, $(z', w)$ olarak yazın ve şunu koyun:
$$ u(z', w) = \frac1\pi \int_{\mathbb{C}} \frac{f_n(z', \zeta)}{w - \zeta} \, d\lambda(\zeta) . $$ {#eq:hart-compact}

*Denklemler.* Parametreleri $z' \in \mathbb{C}^{n-1}$ olan @prop:hart-transform gereğince $u$, $C^k$ sınıfındandır ve $\bar\partial_n u = f_n$'dir. $j < n$ olsun. $\bar\partial_j$ türevi $f_n$'ye gider ve @eq:hsev-compatible gereğince $\bar\partial_j f_n = \bar\partial_n f_j$'dir. Demek ki
$$ \bar\partial_j u(z', w) = \frac1\pi \int_{\mathbb{C}} \frac{\partial f_j}{\partial \bar\zeta}(z', \zeta) \, \frac{1}{w - \zeta} \, d\lambda(\zeta) = f_j(z', w) $$
Son eşitlik, kompakt destekli ve $C^1$ sınıfından $f_j(z', \cdot)$ fonksiyonu için @eq:hart-pompeiu-compact gereğincedir.

*Destek.* $\operatorname{supp} f \subseteq \overline{B}(0, R)$ olan bir $R$ seçin. $\{ \lvert z \rvert > R \}$ kümesi bağlantılıdır ve $\operatorname{supp} f$'nin tümleyeni içindedir. Demek ki bir $U$ bileşeninin içindedir. Öteki her bileşen $\overline{B}(0, R)$'nin bir alt kümesidir, dolayısıyla $U$ dışında sınırsız bileşen yoktur. $\operatorname{supp} f$ dışında $\bar\partial u = 0$ olduğundan $u$, $U$ bölgesi üzerinde holomorftur. $\lvert z' \rvert > R$ olan noktalar, $n \ge 2$ olduğundan boş olmayan bir açık küme oluşturur ve $U$ içindedir. Orada $f_n(z', \cdot) = 0$'dır, dolayısıyla $u = 0$'dır. @thm:hsev-identity gereğince $U$ üzerinde $u = 0$'dır. $U$'nun tümleyeni kapalıdır ve $\overline{B}(0, R)$ içindedir, dolayısıyla $u$ kompakt desteklidir.

*Tam olarak bir çözüm vardır.* Kompakt destekli ve $C^1$ sınıfından iki çözümün farkı $\mathbb{C}^n$ üzerinde holomorftur ve büyük $\lvert z \rvert$ için 0'dır. @thm:hsev-identity gereğince 0'dır.
:::

$n \ge 2$ koşulu yalnızca bir yerde, $z'$'nün yuvarı terk ettiği yerde, kullanılır. $n = 1$ için $z'$ yoktur ve $m_0 \ne 0$ olan bir fonksiyonun Cauchy dönüşümü sonsuzun yakınında 0 değildir.

$u$ biliniyorsa $f_j = \bar\partial_j u$'dur ve her Cauchy dönüşümü $u$'yu geri verir. Demek ki son değişkenin özel rolü yalnızca ispattadır: $f_1$'in $z_1$'e göre Cauchy dönüşümü aynı $u$ fonksiyonudur.

::: example ex:hart-shell-form (Desteğinde bir delik olan bir form)
$\chi \in C^\infty_c(\mathbb{C}^2)$, $\lvert (z, w) \rvert \le 1$ için 1 ve $\lvert (z, w) \rvert \ge 2$ için 0 olsun ve $f = \bar\partial \chi$ olsun. $f$'nin desteği $1 \le \lvert (z, w) \rvert \le 2$ kabuğu içindedir. Kompakt destekli çözüm $\chi$'dir ve delikte 1'dir. Teorem $u = 0$ olduğunu yalnızca sınırsız bileşen üzerinde söyler.
:::

::: check chk:hart-compact
1. $\varphi \in C^\infty_c(\mathbb{C})$ ve $\mathbb{C}^2$ üzerinde $f = \varphi(w) \, d\bar w$ olsun. $\bar\partial f = 0$ mıdır? @thm:hart-compact neden kompakt destekli bir çözüm vermez?
2. İspatta hangi adım $\bar\partial f = 0$'ı kullanır ve bu koşul olmadan $u$ için hangi sonuçlar hâlâ doğrudur?
3. $u$'nun desteği $f$'nin desteğinden büyük olabilir mi?
:::
