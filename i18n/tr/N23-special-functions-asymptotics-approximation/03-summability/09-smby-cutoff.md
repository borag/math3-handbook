---
title: "-1/12 sayısı"
source: content/N23-special-functions-asymptotics-approximation/03-summability/09-smby-cutoff.md
source_hash: "a5ae371a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Iraksak bir toplama pürüzsüz bir son

Şimdiye kadar bu bölümün hiçbir yöntemi $1 + 2 + 3 + \cdots$ serisini toplamadı. Yine de $-\frac{1}{12}$ sayısı birçok yerde bu seriye iliştirilir. Bu kısımda neyin doğru olduğunu kesin olarak söylüyoruz.

$\sum_{n \le N} n = \frac{N^2}{2} + \frac N2$ kısmi toplamı $n = N$'de ansızın biter. Keskin sonun yerine pürüzsüz bir son koyarız. $\eta \colon [0, \infty) \to \mathbb{C}$, türevi sürekli (0'da tek yönlü), $\eta(0) = 1$ olan ve *kompakt destekli* bir fonksiyon olsun: $x \ge L$ için $\eta(x) = 0$ olan bir $L$ vardır. $N > 0$ için
$$ \sum_{n=1}^{\infty} a_n \, \eta \Big( \frac nN \Big) $$ {#eq:smby-smooth-sum}
sonlu toplamına serinin **pürüzsüz kesmeli toplam**ı (smooth cutoff sum) denir. Bu, $\varepsilon = \frac1N$ ile @sec:smby-kernel kısmındaki ortalamadır. Yakınsak bir seri için toplama yakınsar: @thm:smby-cutoff-regular teoremini gerçek $\operatorname{Re} \eta$ ve $\operatorname{Re} \eta + \operatorname{Im} \eta$ fonksiyonlarına uygularız. İkisinin de 0'daki değeri 1'dir ve $\eta'$ sınırlı, $\eta$ da kompakt destekli olduğundan ikisi de sınırlı değişimlidir. Iraksak bir seri için bir limiti olmayabilir, ama nasıl büyüdüğünü sorabiliriz.

::: theorem thm:smby-smooth-cutoff (Bütün n'lerin toplamının pürüzsüz kesilmesi) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$\eta \colon [0, \infty) \to \mathbb{C}$ kompakt destekli olsun, dört sürekli türevi (0'da tek yönlü) bulunsun ve $\eta(0) = 1$ olsun. O zaman şu geçerlidir:
$$ \sum_{n=1}^{\infty} n \, \eta \Big( \frac nN \Big) = N^2 \int_0^\infty x \, \eta(x) \, dx - \frac{1}{12} + O \Big( \frac{1}{N^2} \Big) , \qquad N \to \infty . $$ {#eq:smby-smooth-cutoff}
$N$ sayısının tam sayı olması gerekmez. $O$ içindeki sabit $\eta$'ya bağlıdır. $\rho_N$ hatası için şu geçerlidir:
$$ \Big| \rho_N - \frac{\eta''(0)}{240 \, N^2} \Big| \le \frac{1}{720 \, N^2} \int_0^\infty \big| 4 \eta'''(x) + x \, \eta^{(4)}(x) \big| \, dx . $$
:::

::: proof
$x \ge L$ için $\eta(x) = 0$ olsun ve $b \ge NL$ bir tam sayı olsun. Euler-Maclaurin formülünü @eq:eums-even-form biçiminde, $a = 0$, $m = 2$ ve $f(x) = x \, \eta(\frac xN)$ ile kullanırız. $u = \frac xN$ ile türevler şunlardır:
$$ f'(x) = \eta(u) + u \, \eta'(u) , \qquad f'''(x) = \frac{3 \eta''(u) + u \, \eta'''(u)}{N^2} , \qquad f^{(4)}(x) = \frac{4 \eta'''(u) + u \, \eta^{(4)}(u)}{N^3} . $$
$x = b$'de fonksiyon ve 4. mertebeye kadar türevleri 0'dır. $x = 0$'da $f(0) = 0$, $f'(0) = 1$ ve $f'''(0) = 3 \eta''(0) / N^2$'dir. İntegral de $\int_0^b f(x) \, dx = N^2 \int_0^\infty u \, \eta(u) \, du$'dur. İki düzeltme terimi şunlardır:
$$ T_1 = \frac{B_2}{2!} (0 - 1) = -\frac{1}{12} , \quad T_2 = \frac{B_4}{4!} \Big( 0 - \frac{3 \eta''(0)}{N^2} \Big) = \frac{\eta''(0)}{240 \, N^2} . $$
Burada $B_2 = \frac16$ ve $B_4 = -\frac1{30}$'dur.

Kalan $-\frac{1}{4!} \int_0^b \tilde B_4 f^{(4)} \, dx$'tir. @eq:eums-bernoulli-size gereğince $|\tilde B_4| \le |B_4| = \frac{1}{30}$'dur, dolayısıyla kalan en çok şudur:
$$ \frac{1}{720} \int_0^b |f^{(4)}(x)| \, dx = \frac{1}{720 \, N^2} \int_0^\infty |4 \eta'''(u) + u \, \eta^{(4)}(u)| \, du . $$
Son integral sonludur, çünkü $\eta$ kompakt desteklidir.
:::

@eq:smby-smooth-cutoff eşitliğinin üç parçasının farklı rolleri vardır. Birinci parça büyüktür ve $C_\eta = \int_0^\infty x \eta(x) \, dx$ çarpanı kesmeye bağlıdır. Son parça 0'a yakınsar. $-\frac{1}{12}$ sabiti bütün $\eta$'lar için aynıdır. @prop:gz-zeta-bernoulli gereğince $\zeta(-1)$'dir ve $B_2$'den gelir. Aynı biçimde $\sum n^3 \eta(\frac nN)$'nin sabiti $\zeta(-3) = \frac{1}{120}$'dir, bakınız @exr:smby-zeta-3.

::: example ex:smby-cutoffs (Üç kesme fonksiyonu)
$0 \le x < 1$ için $\eta_1(x) = (1 - x)^5$, $\eta_2(x) = (1 - x^2)^5$ ve $\eta_3(x) = \exp \big( 1 - \frac{1}{1 - x^2} \big)$ olsun ve üçü de $x \ge 1$ için 0 olsun. $[0, \infty)$ üzerinde dört sürekli türevleri vardır. Çarpanlar $C_1 = \frac{1}{42}$, $C_2 = \frac{1}{12}$ ve $C_3 = 0.2018263$'tür. Tablo toplamların $C_\eta N^2$ çıkarılmış değerlerini verir.

| $N$ | $\eta_1$ | $\eta_2$ | $\eta_3$ |
| --- | --- | --- | --- |
| 10 | $-0.0825024$ | $-0.0837660$ | $-0.0922356$ |
| 20 | $-0.0831251$ | $-0.0834385$ | $-0.0824962$ |
| 100 | $-0.0833250$ | $-0.0833375$ | $-0.0833342$ |

Bütün sütunlar $-\frac1{12} = -0.0833333$'e yakınsar. Toplamların kendileri birbirinden çok uzaktır: $N = 100$ için $238.01$, $833.25$ ve $2018.18$'dir. @fig:smby-parabola iki olguyu da gösterir.
:::

::: figure fig:smby-parabola {fig=n23-smby-parabola width=1}
\(a) @ex:smby-cutoffs içindeki, yukarıdan aşağıya $\eta_3$, $\eta_2$ ve $\eta_1$ fonksiyonları için $1 + 2 + 3 + \cdots$ serisinin pürüzsüz kesmeli toplamları, $N$'ye göre. Kesikli $C_\eta N^2 - \frac{1}{12}$ parabolleri farklıdır, ama düşey ekseni aynı $-\frac{1}{12}$ noktasında (nokta) keserler. (b) $2 \le N \le 12$ için toplamların $C_\eta N^2$ çıkarılmış değerleri. Üç eğri de $-\frac{1}{12}$ düzeyine (kesikli) yaklaşır; $\eta_3$'ün eğrisi yüksekliği azalan dalgalarla yaklaşır.
:::

$e^{-x}$ üstel fonksiyonu kompakt destekli değildir, ama burada doğrudan hesap yapabiliriz. $\sum_{n \ge 1} n x^n = \frac{x}{(1 - x)^2}$ olduğundan
$$ \sum_{n=1}^{\infty} n e^{-n/N} = \frac{1}{4 \sinh^2 \frac{1}{2N}} = N^2 - \frac{1}{12} + \frac{1}{240 \, N^2} - \cdots . $$ {#eq:smby-exponential-cutoff}
$N = 10$ ve $N = 100$ için toplam eksi $N^2$, $-0.0832917$ ve $-0.0833329$'dur. Demek ki @pit:smby-abel-positive ile uyumlu olarak, $x \to 1-$ iken $\sum n x^n$ sonsuza ıraksar ve $-\frac{1}{12}$, onun $N$'nin kuvvetlerine göre açılımının sabit terimidir.

::: pitfall pit:smby-shift (Sabit, 1, 2, 3, ... listesine değil n fonksiyonuna aittir)
$\eta$, @thm:smby-smooth-cutoff içindeki gibi olsun. Numaralamaya 0'dan başlayın ve aynı sayıları $\sum_{n \ge 0} (n + 1)$ olarak yazın. Kesme şimdi $n + 1$ sayısında $\eta(\frac nN)$'dir. Euler-Maclaurin formülü gereğince
$$ \sum_{n=0}^{\infty} (n + 1) \, \eta \Big( \frac nN \Big) = N^2 \int_0^\infty x \, \eta(x) \, dx + N \int_0^\infty \eta(x) \, dx + \frac{5}{12} + O \Big( \frac1N \Big) , $$
çünkü $\sum_{n \ge 0} \eta(\frac nN) = N \int_0^\infty \eta \, dx + \frac12 + O(\frac1N)$ ve $\frac12 - \frac1{12} = \frac{5}{12}$'dir. $\eta = e^{-x}$ ve $N = 100$ için toplam $10\,100.4175$'tir. Demek ki seriyi bir yer kaydırdığımızda sabit terim değişir. Yakınsak bir serinin toplamı bunu yapmaz.
:::

## Bu neden bir toplam değildir

Daha akıllıca bir yöntem $1 + 2 + 3 + \cdots$ serisine $-\frac{1}{12}$ toplamını verebilir mi? @sec:smby-opening kısmındaki isteklere dönüyoruz ve şimdi yöntemin tanım kümesini de hesaba katıyoruz.

Topladığı seriler bir vektör uzayı oluşturuyorsa ve toplamı bu uzay üzerinde doğrusal bir fonksiyonsa, bir $M$ toplanabilme yöntemine *doğrusal* denir. Her seri için şu geçerliyse $M$'ye *kararlı* denir: $M$, $a_0 + a_1 + a_2 + \cdots$ serisini ancak ve ancak $a_1 + a_2 + a_3 + \cdots$ serisini $s - a_0$'a topluyorsa $s$'ye toplar. Tanım gereğince bir yöntem bir seriye en çok bir toplam verir.

::: proposition prop:smby-no-sum (1 + 2 + 3 + ... için toplam yoktur) {lean="none: Mathlib has no summability methods for divergent series"}
$M$ doğrusal ve kararlı bir toplanabilme yöntemi olsun. O zaman $M$, $1 + 1 + 1 + \cdots$ serisine de $1 + 2 + 3 + \cdots$ serisine de bir toplam vermez.
:::

::: proof
$1 + 1 + 1 + \cdots$ serisinin toplamının $t$ olduğunu varsayın. İlk terimi atılınca seri aynı seridir ve kararlılık gereğince toplamı $t - 1$'dir. Demek ki $t = t - 1$'dir ve bu yanlıştır.

$1 + 2 + 3 + \cdots$ serisinin toplamının $s$ olduğunu varsayın. Kararlılık gereğince $2 + 3 + 4 + \cdots$ serisinin toplamı $s - 1$'dir. İki serinin terim terim farkı $1 + 1 + 1 + \cdots$'dır ve doğrusallık gereğince toplamı $-1$'dir. Ama toplamının olmadığını gördük.
:::

Önermenin $M$'nin düzenli olmasına ihtiyacı yoktur. Abel yöntemini, Cesàro ve Euler yöntemlerini ve bu iki özelliği olan başka her yöntemi kapsar. $(C, k)$ yöntemleri kararlıdır, çünkü $A_{n+1}^k / A_n^k \to 1$'dir. Demek ki “$1 + 2 + 3 + \cdots = -\frac{1}{12}$” eşitliği, böyle her toplam kavramı için yanlıştır. Doğru olan, başka iki ifadedir: biri $\zeta(-1) = -\frac{1}{12}$'dir, burada $\zeta$, $s = -1$'de $\sum n^{-s}$ ile verilmeyen holomorf bir fonksiyondur; öteki @eq:smby-smooth-cutoff eşitliğidir.

İyi bilinen bir hesap vardır: $S = 1 + 2 + 3 + \cdots$ olsun, $4S = 0 + 4 + 0 + 8 + \cdots$'i çıkarın ve $1 - 2 + 3 - 4 + \cdots = -3S$, dolayısıyla $S = -\frac13 \cdot \frac14 = -\frac{1}{12}$ bulun. @pit:smby-zeros içinde olduğu gibi, sıfırlarla yapılan adıma izin yoktur. Zeta fonksiyonu için bu adım doğrudur, çünkü $2 \cdot 2^{-s} \zeta(s) = 2 \sum (2n)^{-s}$ eşitliği $\operatorname{Re} s > 1$ için geçerlidir ve bütün düzleme devam eder. $s = -1$'de $(1 - 4) \, \zeta(-1) = \frac14$ der.

::: check chk:smby-cutoff
1. $\eta$, @thm:smby-smooth-cutoff içindeki gibiyken $\sum_{n \ge 1} \eta(\frac nN)$'nin sabiti nedir? $\zeta(0)$ ile karşılaştırın.
2. Abel yöntemi kararlı mıdır? İspatlayın.
3. @prop:smby-no-sum ispatı $1 - 2 + 3 - 4 + \cdots$ için nerede başarısız olur?
:::
