---
title: "Yolların uzayında sıkılık"
source: content/P4-stochastic-processes/13-donsker/03-dnsk-tightness.md
source_hash: "51342371"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:dnsk-tent örneğindeki çadır her anda yakınsar, yine de dağılımının $C[0, 1]$ üzerinde limiti yoktur. Bunun nedeni, gittikçe daha kısa bir sürede gerçekleşen, yüksekliği $1$ olan bir artıştır. Bu kısımda tek engelin böyle bir artış olduğunu gösteririz.

## Yolların kompakt kümeleri

Bir $x \in C[0, 1]$ yolunun süreklilik modülü şudur:
$$ \omega_x(\delta) = \max\{\lvert x(s) - x(t) \rvert : s, t \in [0, 1], \ \lvert s - t \rvert \le \delta\} , \qquad \delta > 0 . $$ {#eq:dnsk-modulus}
$[0, 1]$ üzerinde sürekli bir fonksiyon düzgün süreklidir, dolayısıyla her bir $x$ yolu için $\delta \to 0$ iken $\omega_x(\delta) \to 0$ olur. Üçgen eşitsizliği gereğince $\lvert \omega_x(\delta) - \omega_y(\delta) \rvert \le 2 \lVert x - y \rVert_\infty$ olur, dolayısıyla sabit tutulan $\delta$ için $x \mapsto \omega_x(\delta)$ süreklidir.

Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince bir $F \subseteq C[0, 1]$ kümesinin kapanışı ancak ve ancak $F$ sınırlı ve eş sürekliyse kompakttır. Eş sürekli olmak, $\delta \to 0$ iken $\sup_{x \in F} \omega_x(\delta) \to 0$ olması demektir: aynı modül $F$'nin bütün yolları için yeter (@fig:dnsk-compact).

::: figure fig:dnsk-compact {fig=p4-dnsk-compact width=1.0 panels=2}
(a) $0$'dan başlayan ve her $\delta$ için $\omega_x(\delta) \le \sqrt\delta$ olan dört yol. $\lvert x(t) \rvert \le \sqrt t$ gri bölgesinde kalırlar ve $0$'dan başlayan, bu ortak modülü olan bütün yollar kompakt bir küme oluşturur. (b) $n = 2, 4, 8, 16$ için @ex:dnsk-tent örneğindeki çadırlar. Sınırlıdırlar, ama hiçbir modül hepsi için yetmez.
:::

::: definition def:dnsk-modulus-tight (Düzgün küçük modül)
$\mu_1, \mu_2, \ldots$, $C[0, 1]$ üzerinde dağılımlar olsun. Her $\varepsilon > 0$ için aşağıdaki eşitlik geçerliyse bu dağılımların düzgün küçük bir modülü vardır:
$$ \lim_{\delta \to 0} \limsup_{n \to \infty} \mu_n\{x : \omega_x(\delta) \ge \varepsilon\} = 0 . $$ {#eq:dnsk-small-modulus}
:::

::: lean def:dnsk-modulus-tight
:::

::: theorem thm:dnsk-tightness ($C[0, 1]$'de sıkılık) {lean="none: the proof joins the Arzelà-Ascoli theorem with a long estimate on the modulus of continuity, which is not in Lean yet"}
$C[0, 1]$ üzerindeki dağılımların bir $(\mu_n)$ dizisi, ancak ve ancak şu iki koşul sağlanıyorsa [[tight-family|sıkıdır]]:

1. her $\eta > 0$ için, $\mu_n\{x : \lvert x(0) \rvert > a\} \le \eta$ eşitsizliğini bütün $n$'ler için sağlayan bir $a$ vardır ve
2. dağılımların düzgün küçük bir modülü vardır.
:::

::: proof
*Koşullar gereklidir.* $\eta > 0$ olsun ve $K$, her $n$ için $\mu_n(K) \ge 1 - \eta$ olan kompakt bir küme olsun. O zaman $K$ sınırlı ve eş süreklidir. Demek ki $K$ üzerinde $\lvert x(0) \rvert \le a$ olan bir $a$ ve her $\varepsilon > 0$ için $K$ üzerinde $\omega_x(\delta_0) < \varepsilon$ olan bir $\delta_0$ vardır. Buradan $\mu_n\{\lvert x(0) \rvert > a\} \le \eta$ ve bütün $n$'ler ve bütün $\delta \le \delta_0$ için $\mu_n\{\omega_x(\delta) \ge \varepsilon\} \le \eta$ çıkar.

*Büyük $n$'lerden bütün $n$'lere.* 1. ve 2. koşulları varsayın. Önce $\varepsilon, \eta > 0$ için, şunu sağlayan ortak bir $\delta$ olduğunu gösteririz:
$$ \mu_n\{x : \omega_x(\delta) \ge \varepsilon\} \le \eta \qquad \text{şu değerlerin her biri için: } n . $$ {#eq:dnsk-all-n}
2\. koşul gereğince, bunun $\delta = \delta_0$ ve bütün $n \ge n_0$ için geçerli olduğu $\delta_0$ ve $n_0$ vardır. Tek bir $n < n_0$ için $\{\omega_x(\delta) \ge \varepsilon\}$ olayları $\delta \downarrow 0$ iken azalarak boş kümeye yakınsar, çünkü her $x$ için $\omega_x(\delta) \to 0$ olur. Demek ki olasılıkları $0$'a yakınsar. Sonlu sayıdaki $n < n_0$ yalnızca daha küçük bir $\delta$ gerektirir ve daha küçük bir $\delta$, $n \ge n_0$ için sınırı korur.

*Koşullar yeterlidir.* $\eta > 0$ olsun. $\mu_n\{\lvert x(0) \rvert > a\} \le \frac\eta2$ eşitsizliğini her $n$ için sağlayan bir $a$ seçin. @eq:dnsk-all-n gereğince $k \ge 1$ için, $\mu_n\{\omega_x(\delta_k) \ge \frac1k\} \le 2^{-k-1} \eta$ eşitsizliğini bütün $n$'ler için sağlayan bir $\delta_k > 0$ seçin. Şu kümeyi alın:
$$ K = \big\{x : \lvert x(0) \rvert \le a , \ \omega_x(\delta_k) \le \tfrac1k \text{ şu değerlerin her biri için: } k \ge 1\big\} . $$
O zaman her $n$ için $\mu_n(K) \ge 1 - \frac\eta2 - \sum_k 2^{-k-1} \eta = 1 - \eta$ olur. $K$ kümesi kapalıdır, çünkü $x(0)$ ve $\omega_x(\delta_k)$, $x$'e göre süreklidir. Eş süreklidir. Sınırlıdır: her $t$'ye $0$'dan, uzunluğu en çok $\delta_1$ olan en çok $\frac{1}{\delta_1} + 1$ adımda ulaşılır, dolayısıyla $\lvert x(t) \rvert \le a + \frac{1}{\delta_1} + 1$ olur. Arzelà-Ascoli teoremi gereğince $K$ kompakttır.
:::

Tek bir dağılım için iki koşul da hiçbir iş gerektirmeden geçerlidir. @eq:dnsk-small-modulus içinde $n$ üzerinden üst limitin yetmesinin nedeni budur.

## Modülü bloklar üzerinde kontrol etmek

Modül bütün an çiftlerini karşılaştırır. Rastgele bir yol için, her birinin kendi başlangıcı olan zaman bloklarına bakmak daha kolaydır.

::: lemma lem:dnsk-blocks (Çiftler ve bloklar)
$0 = t_0 < t_1 < \cdots < t_r = 1$ olsun ve her $j < r$ için $t_j - t_{j-1} \ge \delta$ olsun. O zaman her $x \in C[0, 1]$ için şu geçerlidir:
$$ \omega_x(\delta) \le 3 \max_{1 \le j \le r} \ \max_{t_{j-1} \le s \le t_j} \lvert x(s) - x(t_{j-1}) \rvert . $$
:::

::: proof
$m$ bu iç içe iki maksimumun değeri olsun ve $s < t \le s + \delta$ olsun. $s$ ve $t$ aynı bloktaysa $\lvert x(s) - x(t) \rvert \le 2m$ olur. Değilse komşu bloklardadırlar, $t_{j-1} \le s \le t_j \le t$, çünkü kesin olarak aralarında kalan bütün bir bloğun uzunluğu en az $\delta$ olurdu. O zaman
$$ \lvert x(s) - x(t) \rvert \le \lvert x(s) - x(t_{j-1}) \rvert + \lvert x(t_{j-1}) - x(t_j) \rvert + \lvert x(t_j) - x(t) \rvert \le 3m . $$
:::

::: lean lem:dnsk-blocks
:::

Son blok $\delta$'dan kısa olabilir. Dağılımlar için lemma ve birleşim sınırı şunu verir:
$$ \mu\{\omega_x(\delta) \ge \varepsilon\} \le \sum_{j=1}^r \mu\Big\{ \max_{t_{j-1} \le s \le t_j} \lvert x(s) - x(t_{j-1}) \rvert \ge \tfrac\varepsilon3 \Big\} . $$ {#eq:dnsk-block-bound}
Yaklaşık $\frac1\delta$ blok vardır. Demek ki uzunluğu $\delta$ olan bir bloktaki salınım $\frac\varepsilon3$'ü, $\delta$'ya göre küçük bir olasılıkla aşıyorsa 2. koşul geçerlidir. Ölçeklenmiş yürüyüşler için modül, $n$ büyüdükçe dengelenir (@fig:dnsk-modulus).

::: figure fig:dnsk-modulus {fig=p4-dnsk-modulus width=0.72}
$5$ numpy tohumuyla simüle edilmiş $400$ yol üzerinden $\omega_x(\delta)$'nın ortancası, logaritmik ölçeklerde. $n = 100$ ve $n = 1600$ adımlı, adımları $\pm 1$ olan ölçeklenmiş yürüyüşler için $\delta \ge 0.08$'deki noktalar arasındaki fark $\%15$'ten azdır. $40$ yerine $10$'a bölünen $1600$ adımlı yürüyüşün yüksekliği $4$ katıdır.
:::

## Noktalardan yollara

::: proposition prop:dnsk-fdd-tight (Sonlu boyutlu dağılımlar ve sıkılık) {lean="none: the proof needs Prokhorov's theorem through isCompact_closure_of_isTightMeasureSet and the fact that the finite-dimensional laws fix a law on the continuous functions on the unit interval, which is not in Lean yet"}
$(\mu_n)$, $C[0, 1]$ üzerindeki dağılımların sıkı bir dizisi olsun. Bütün $t_1, \ldots, t_m \in [0, 1]$ için, $\mu_n$'nin $x \mapsto (x(t_1), \ldots, x(t_m))$ altındaki görüntülerinin $\mathbb{R}^m$ üzerindeki bir dağılıma zayıf yakınsadığını varsayın. O zaman $C[0, 1]$ üzerinde, sonlu boyutlu dağılımları bu limitler olan bir $\mu$ dağılımı vardır ve $\mu_n \Rightarrow \mu$ olur.
:::

::: proof
Prokhorov teoremi (@thm:wconv-prokhorov) gereğince $(\mu_n)$'nin her alt dizisinin, $C[0, 1]$ üzerindeki bir dağılıma zayıf yakınsayan bir alt dizisi vardır. $x \mapsto (x(t_1), \ldots, x(t_m))$ dönüşümü süreklidir. Demek ki dönüşüm teoremi gereğince böyle her limit dağılımın sonlu boyutlu dağılımları verilenlerdir. @sec:dnsk-space gereğince bunlar dağılımı belirler, dolayısıyla bütün bu limitler aynı $\mu$ dağılımıdır.

Sınırlı ve sürekli bir $f$ için $\int f \, d\mu_n \not\to \int f \, d\mu$ olduğunu varsayın. O zaman bir $\varepsilon > 0$ ve öyle bir alt dizi vardır ki bu alt dizi boyunca iki integral arasındaki fark en az $\varepsilon$'dur. Bu alt dizinin bir alt dizisi $\mu$'ye zayıf yakınsar ve bu bir çelişkidir.
:::

Önerme $\mu$'nün varlığını da verir. Brown hareketi için buna ihtiyacımız yoktur, çünkü Bölüm 10'da başka ispatlar vardır (@thm:bmc-existence).

::: check chk:dnsk-tightness
1. @ex:dnsk-tent örneğindeki çadırlar için @thm:dnsk-tightness teoreminin hangi koşulu sağlanmaz, sabit $x_n = n$ yolları için hangisi sağlanmaz?
2. $Z \sim N(0, 1)$ ve $X_n(t) = Z \sin(nt)$ olsun. $X_n$'nin dağılımlarının düzgün küçük bir modülü var mıdır?
3. $\mu_n$'ler sıkı olsun. $\max_t \lvert x(t) \rvert$'nin $\mu_n$ altındaki dağılımları $\mathbb{R}$ üzerinde sıkı mıdır?
:::
