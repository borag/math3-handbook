---
title: Gohberg ve Krein teoremi
source: content/N24-integral-equations/11-index-theorems/04-gkrn-gohberg-krein.md
source_hash: "09f21f69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi her sürekli sembol için $T(a)$'nın indeksini buluyoruz. Cevap yalnızca $a(\mathbb{T})$ eğrisini kullanır. Eğri 0'dan geçmiyorsa operatör bir Fredholm operatörüdür ve indeksi 0'ın çevresindeki turları sayar.

## Teorem

::: theorem thm:gkrn-gohberg-krein (Gohberg ve Krein indeks teoremi) {lean="none: the library has no Toeplitz operators on the Hardy space"}
$a \in C(\mathbb{T})$ olsun ve $K$, $H^2$ üzerinde kompakt bir operatör olsun.

1. $T(a) + K$, ancak ve ancak $a$'nın $\mathbb{T}$ üzerinde sıfırı yoksa bir Fredholm operatörüdür.
2. $a$'nın $\mathbb{T}$ üzerinde sıfırı yoksa
$$ \operatorname{ind}(T(a) + K) = - \operatorname{wind} a . $$ {#eq:gkrn-gohberg-krein}
:::

İspatın planı dört satırdır.

- Kompakt operatörler ne Fredholm özelliğini ne de indeksi değiştirir, dolayısıyla $K = 0$ alabiliriz.
- $a$'nın sıfırı yoksa $T(\frac1a)$, kompakt operatörler farkıyla, $T(a)$'nın bir tersidir.
- $T(a)$ bir Fredholm operatörüyse @lem:gkrn-translates lemmasının kaydırılmış test fonksiyonları $|a|$ için pozitif bir alt sınır verir.
- $a = z^\kappa e^b$ sembolü $z^\kappa$'ya $z^\kappa e^{sb}$ yoluyla bağlanır. Demek ki operatörün indeksi, kaydırmanın bir kuvvetinin indeksidir.

::: proof
@thm:fred-index-stable gereğince $K = 0$ varsayabiliriz.

*Adım 1. Sıfırın olmaması bir Fredholm operatörü verir.* $a$'nın $\mathbb{T}$ üzerinde sıfırı olmasın. O zaman $c = \frac1a$ süreklidir. @prop:gkrn-semicommutator gereğince $I - T(c) T(a) = T(ca) - T(c) T(a)$ ve $I - T(a) T(c)$ operatörleri kompakttır. Demek ki @thm:gkrn-atkinson gereğince $T(a)$ bir Fredholm operatörüdür.

*Adım 2. Bir Fredholm operatörünün sembolünün sıfırı yoktur.* $T(a)$ bir Fredholm operatörü olsun. @thm:gkrn-atkinson gereğince $B T(a) = I + L$ olan bir $B \in B(H^2)$ ve kompakt bir $L$ operatörü vardır. $q$ trigonometrik bir polinom olsun. Büyük $n$ için $q_n = z^n q$ fonksiyonu $H^2$'dedir ve
$$ \lVert q \rVert_2 = \lVert q_n \rVert_2 \le \lVert B \rVert \, \lVert T(a) q_n \rVert_2 + \lVert L q_n \rVert_2 . $$ {#eq:gkrn-lower-bound}
$n \to \infty$ olsun. @lem:gkrn-translates gereğince sağ taraf $\lVert B \rVert \, \lVert aq \rVert_2$'ye yakınsar. Demek ki her $q$ için $\lVert aq \rVert_2 \ge \lVert B \rVert^{-1} \lVert q \rVert_2$'dir. @lem:tplz-multiplication lemmasının 2. maddesi gereğince hemen hemen her yerde $|a| \ge \lVert B \rVert^{-1}$'dir ve $a$ sürekli olduğundan bu her noktada geçerlidir.

*Adım 3. İndeks.* $a$'nın sıfırı olmasın ve $\kappa = \operatorname{wind} a$ olsun. $z^{-\kappa} a$ fonksiyonunun dolanım sayısı 0'dır (@prop:rhpr-index, 1. madde). Aynı önermenin 5. maddesi gereğince $\mathbb{T}$ üzerinde şunu sağlayan sürekli bir $b$ fonksiyonu vardır:
$$ a = z^\kappa e^b . $$ {#eq:gkrn-power-times-exponential}
$0 \le s \le 1$ için $a_s = z^\kappa e^{sb}$ olsun. $a_s$ fonksiyonlarının sıfırı yoktur, dolayısıyla Adım 1 gereğince her $T(a_s)$ bir Fredholm operatörüdür. Ayrıca
$$ \lVert T(a_s) - T(a_t) \rVert \le \lVert e^{sb} - e^{tb} \rVert_\infty \longrightarrow 0 \qquad (s \to t) . $$
Demek ki indeks yol boyunca değişmez (@cor:gkrn-calkin, 3. madde) ve $\operatorname{ind} T(a) = \operatorname{ind} T(z^\kappa)$'dır. $\kappa \ge 0$ için $T(z^\kappa) = T(z)^\kappa$'dır. Sağa kaydırmanın indeksi $-1$'dir (@prop:fred-shift-index), dolayısıyla bu kuvvetin indeksi $-\kappa$'dır (@prop:fred-index-product). $\kappa < 0$ için $T(z^\kappa) = T(z^{-1})^{|\kappa|}$'dır. Sola kaydırmanın indeksi 1'dir ve kuvvetin indeksi $|\kappa| = -\kappa$'dır.
:::

Bu, Toeplitz operatörleri için **Gohberg-Krein indeks teoremi**dir (Gohberg-Krein index theorem). @eq:gkrn-gohberg-krein eşitliğinin sol tarafı bir denklem hakkında bir önermedir: serbest sabitlerin sayısı eksi koşulların sayısı. Sağ taraf yalnızca eğrinin bir çizimini gerektirir. Formül, sembolün $a - \lambda$ olduğu @ex:gkrn-opening örneğindeki tabloyu da açıklar. O örneğin sembolü için @fig:gkrn-homotopy, ispattaki yolu gösterir.

::: figure fig:gkrn-homotopy {fig=n24-gkrn-homotopy width=0.62}
$a(z) = z^2 + \frac12 z = z^2 \big( 1 + \frac{1}{2z} \big)$ için Adım 3'ün yolu. Eğriler, $s = 1$, $s = \frac12$ ve $s = 0$ için $a_s(z) = z^2 \big( 1 + \frac{1}{2z} \big)^s$ sembollerine aittir. Sonuncusu, iki kez dolanılan çemberdir. Yolun hiçbir eğrisi 0'dan geçmez, dolayısıyla tur sayısı ve operatörün indeksi aynı kalır.
:::

::: example ex:gkrn-two-symbols (Bir sıfırı olan iki sembol)
$a(z) = z - \frac12$ fonksiyonunun sıfırı disktedir. Eğri, $-\frac12$ merkezli ve 1 yarıçaplı çemberdir ve 0'ın çevresini bir kez dolanır. Demek ki $\operatorname{ind} T(a) = -1$'dir. @eq:gkrn-opening-kernel gereğince $\sum_j 2^{-j} z^j$, eşlenik operatörün bir sıfır uzayı vektörüdür. Demek ki $T(a) f = g$'nin ancak ve ancak
$$ \sum_{j \ge 0} 2^{-j} g_j = 0 , $$
ise, yani $g(\frac12) = 0$ ise bir çözümü vardır. O zaman $f = \frac{g}{z - 1/2}$'dir.

$a(z) = 1 - \frac z2$ fonksiyonunun sıfırı 2'dedir. Eğri, 1 merkezli ve $\frac12$ yarıçaplı çemberdir ve 0'ın çevresini dolanmaz. Operatörün indeksi 0'dır. Burada $T(a)$ tersinirdir ve @prop:tplz-product gereğince tersi $T\big( \frac{1}{1 - z/2} \big)$'dir, çünkü iki sembol de $H^\infty$'dadır.
:::

## Sonuçlar

$T(a) + K$ için sıfır uzayının boyutu ve görüntünün koboyutu $K$'ye de bağlıdır. Eğri yalnızca bunların farkını belirler. @sec:gkrn-spectrum kısmının gösterdiği gibi, $K = 0$ için eğri iki sayıyı da verir. Üç sonuç sık sık kullanılır.

1. *Sembolün küçük bir değişikliği indeksi korur.* $b$ sürekliyse ve $\mathbb{T}$ üzerinde $|b - a| < |a|$ ise $\operatorname{wind} b = \operatorname{wind} a$'dır (@prop:rhpr-index, 2. madde).
2. *Çarpımlar.* Sürekli ve sıfırı olmayan $a$ ve $b$ için $T(a) T(b)$'nin indeksi $-\operatorname{wind} a - \operatorname{wind} b$'dir. Bu, @prop:gkrn-semicommutator ile uyumlu olarak, $T(ab)$'nin de indeksidir.
3. *Her tam sayı ortaya çıkar.* $T(z^\kappa)$, $\kappa \in \mathbb{Z}$, operatörlerinin indeksleri bütün tam sayılardır. $a$ ve $b$ sürekliyse, sıfırları yoksa ve $\operatorname{ind} T(a) = \operatorname{ind} T(b)$ ise sürekli bir $h$ ile $\frac ba = e^h$'dir ve $a e^{sh}$, $a$'yı $b$'ye bağlar. Demek ki indeks bize, $T(a)$ ile $T(b)$'nin sembolleri sürekli olan Fredholm operatörleriyle ne zaman bağlanabileceğini tam olarak söyler.

::: algorithm alg:gkrn-index (Bir Toeplitz operatörünün indeksi)
Girdi: $\mathbb{T}$ üzerinde sürekli bir $a$ fonksiyonu. Çıktı: $T(a)$'nın indeksi ya da $T(a)$'nın bir Fredholm operatörü olmadığı bilgisi.

1. $m = \min |a|$'yı hesaplayın. $m = 0$ ise durun: $T(a)$ bir Fredholm operatörü değildir.
2. Çember üzerinde, $z_{j-1}$'den $z_j$'ye giden yay üzerinde $|a(z) - a(z_{j-1})| < m$ olacak kadar yakın $z_0, z_1, \dots, z_N = z_0$ noktalarını seçin.
3. $\frac{a(z_j)}{a(z_{j-1})}$'in, her biri $-\frac\pi2$ ile $\frac\pi2$ arasında olan açılarını toplayın. Toplamı $2\pi$'ye bölün ve işaretini değiştirin.
:::

Adımlar, sonda bir eksi işaretiyle, @alg:rhpr-index algoritmasınınkilerdir. `examples/N24/index` paketinin `Toeplitz` fonksiyonu bunu yapar. Girdisi, bir program fonksiyonu olarak sembol ve noktaların sayısıdır.

::: pitfall pit:gkrn-direction (Eğrinin yönü)
Tur sayısının bir işareti vardır. $z$ ve $z^{-1}$ sembollerinin eğrisi aynıdır, yani birim çemberdir, ama zıt yönlerde dolanılır. $T(z)$ operatörü birebirdir ve bir koşulu vardır; $T(z^{-1})$ ise örtendir ve sıfır uzayı 1 boyutludur. Eğrinin oksuz bir resmi indeksin yalnızca mutlak değerini verir.
:::

::: check chk:gkrn-gohberg-krein
1. $a(z) = 3z + z^{-1}$ için ve $a(z) = z + 3z^{-1}$ için $T(a)$'nın indeksini bulun.
2. Hangi $\lambda$ sayıları için $T(z + z^{-1}) - \lambda$ bir Fredholm operatörüdür? İndeksi nedir?
3. İspatın 2. adımında yalnızca $B T(a) - I$'nın kompakt olmasını kullandık. $a$ sürekli olmak üzere, hangi $T(a)$ operatörleri için böyle bir $B$ vardır?
:::
