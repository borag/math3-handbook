---
title: "Kısa aralıklarda asallar"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/05-anrh-short.md
source_hash: "ae735f8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'ten sonraki bir aralığın asallarını sayabilmemiz için aralık ne kadar uzun olmalıdır? Hatası $O(x e^{-c\sqrt{\log x}})$ olan asal sayı teoremi, neredeyse $x$ kadar bir uzunluk gerektirir (@cor:anpt-short-intervals). Riemann hipotezi altında $\sqrt x$'in biraz üstünde bir uzunluk yeter: @thm:anxf-rh-error gereğince $\frac{h}{\sqrt x \log^2 x} \to \infty$ ise $\psi(x + h) - \psi(x) \sim h$'dir.

Hoheisel 1930'da, $x$'in 1'den küçük üslü bir kuvvetinin ispatlanabileceğini buldu [@hoheisel1930]. Doğrunun dışında sıfırlar bulunabilir, ama yalnızca az sayıda, ve hiçbiri $\sigma = 1$'e yakın değildir.

::: theorem thm:anrh-hoheisel (Hoheisel)
$c$, @eq:anex-littlewood ile verilen Littlewood bölgesindeki sabit olsun ve $\theta < 1$ şu koşulu sağlayan bir sayı olsun:
$$ \theta > 1 - \frac{c}{6 + 4c} . $$ {#eq:anrh-hoheisel-exponent}
$x \to \infty$ iken, $x^\theta \le h \le x$ için düzgün olarak şunlar geçerlidir:
$$ \psi(x + h) - \psi(x) \sim h , \qquad \pi(x + h) - \pi(x) \sim \frac{h}{\log x} . $$ {#eq:anrh-hoheisel}
:::

::: proof
*Adım 1: açık formül.* $1 - \theta < a < \frac{c}{6 + 4c}$ olan bir $a$ seçin ve $T = x^a$ olsun. $a < \frac14$ olduğuna dikkat edin. $x + h$ ve $x$ için @eq:anxf-short formülü şunu verir:
$$ \psi(x + h) - \psi(x) = h - \sum_{|\gamma_\rho| \le T} \frac{(x + h)^\rho - x^\rho}{\rho} + O\Big( \frac{x \log^2 x}{T} \Big) . $$
$1 - a < \theta$ olduğundan hata $O(x^{1 - a} \log^2 x) = o(h)$'dir. Toplamdaki her oran $\int_x^{x+h} u^{\rho - 1} \, du$'dur, dolayısıyla mutlak değeri en çok $h x^{\beta_\rho - 1}$'dir. Geriye $\sum_{|\gamma_\rho| \le T} x^{\beta_\rho - 1} \to 0$ olduğunu göstermek kalır.

*Adım 2: sıfırların yoğunluğu.* $\beta_\rho \le \frac12$ olan sıfırların katkısı $O(T \log T \cdot x^{-1/2}) = o(1)$'dir. Öbürleri için $x^{\beta - 1} = x^{-1/2} + \log x \int_{1/2}^\beta x^{u - 1} \, du$ yazın. @eq:anex-littlewood gereğince $\eta = c \, \frac{\log\log T}{\log T}$ ile bütün $\beta_\rho$'lar $1 - \eta$'dan küçüktür. Dolayısıyla şu bulunur:
$$ \sum_{|\gamma_\rho| \le T, \ \beta_\rho > 1/2} x^{\beta_\rho - 1} \le 2 N(\tfrac12, T) \, x^{-1/2} + 2 \log x \int_{1/2}^{1 - \eta} N(u, T) \, x^{u - 1} \, du . $$
Birinci terim $o(1)$'dir. İntegralde @thm:anrh-density teoremini $4u(1 - u) \le 4(1 - u)$ ile kullanın: $N(u, T) \, x^{u - 1} = O( x^{-(1 - 4a)(1 - u)} \log^6 T )$ elde ederiz.

*Adım 3: sıfırsız bölge.* Bu yüzden ikinci terim şudur:
$$ O\Big( \frac{\log^6 T}{1 - 4a} \, x^{-(1 - 4a)\eta} \Big) = O_a\big( (\log T)^{6 - (1 - 4a) c/a} \big) , $$ {#eq:anrh-hoheisel-balance}
çünkü $x^{\eta} = T^{\eta/a} = (\log T)^{c/a}$'dır. Üs negatiftir: $6a + 4ac < c$, $a$'yı seçme koşulumuzdur. Bu, @eq:anrh-hoheisel içindeki birinci iddiayı ispatlar.

*Adım 4: $\psi$'den $\pi$'ye.* $k \ge 2$ olan $p^k$ asal kuvvetlerinin $\psi(x + h) - \psi(x)$'e katkısı $O(\sqrt x) = o(h)$'dir. Aralıktaki asallar için $\log p = \log x + O(1)$'dir. $\log x$'e bölmek ikinci iddiayı verir.
:::

Littlewood bölgesindeki $\log\log T$ çarpanı burada gereklidir: $\eta = \frac{c}{\log T}$ ile, @eq:anrh-hoheisel-balance içindeki $x$ kuvveti yalnızca bir sabittir. İspatlarımız $c$ için bir sayı vermez, ama izin verilen her $c$, @eq:anrh-hoheisel-exponent ile bir $\theta$ verir. Hoheisel'de $\theta > 1 - \frac{1}{33\,000}$ idi.

::: corollary cor:anrh-three-quarters (3/4 üssü)
Bu cildin ispatsız ifade ettiği, @eq:anzr-vinogradov-korobov ile verilen Vinogradov-Korobov sıfırsız bölgesini varsayın. O zaman @eq:anrh-hoheisel, sabit tutulan ve $\frac34 < \theta < 1$ olan her $\theta$ için geçerlidir. Özellikle, ardışık $p_n < p_{n+1}$ asalları için $p_{n+1} - p_n = O_\theta(p_n^\theta)$'dır.
:::

::: proof
$1 - \theta < a < \frac14$ olan bir $a$ seçin. Adım 1 ve 2 değişmez. Şimdi, bir $c' > 0$ sabitiyle $\eta \ge c' (\log T)^{-2/3} (\log\log T)^{-1/3}$'tür, dolayısıyla $x^{-(1 - 4a)\eta}$, $c'' > 0$ olmak üzere en çok $\exp(-c'' (\log T)^{1/3} (\log\log T)^{-1/3})$'tür. Bu, $\frac{1}{\log T}$'nin her kuvvetinden küçüktür. Boşluklar için $x = p_n$ ve $h = p_n^\theta$ alın: $n$ büyükse aralık bir asal içerir.
:::

$\frac34$ sayısı, Carlson'ın üssünden gelen $A = 4$ ile $1 - \frac1A$'dır. Aynı bölgeyle, $N(\sigma, T) = O(T^{A(1 - \sigma)} \log^B T)$ sınırı her $\theta > 1 - \frac1A$'yı verir (@exr:anrh-density-exponent). Yoğunluk hipotezi, Riemann hipotezi gibi, $\theta > \frac12$ verirdi.

| Yıl | $\theta$ şundan büyük | Kaynak | $h = \lfloor x^\theta \rfloor$ | Asallar | Oran |
| --- | --- | --- | --- | --- | --- |
| 1936 | $\frac34$ | Tchudakoff [@tchudakoff1936] | 1 000 000 | 54 208 | 0.9985 |
| 1937 | $\frac58$ | Ingham [@ingham1937] | 100 000 | 5411 | 0.9967 |
| 1972 | $\frac{7}{12}$ | Huxley [@huxley1972] | 46 415 | 2531 | 1.0045 |
| 2026 | $\frac{17}{30}$ | Guth ve Maynard [@guthmaynard2026] | 34 145 | 1854 | 1.0002 |
|  | $\frac12$ | Riemann hipotezinden | 10 000 | 551 | 1.0150 |

Son üç sütun $x = 10^8$ ve tam üssün kendisindeki $h$ içindir: $(x, x + h]$ içindeki asalların sayısı ve bu sayının $\frac{\log x}{h}$ ile çarpımı. @fig:anrh-short üsleri gösteriyor.

::: figure fig:anrh-short {fig=t3-anrh-short width=0.9}
Tablodaki $\theta$ üsleri ve yılları. $\frac12$'deki kesikli doğru, Riemann hipotezinin verdiğidir.
:::

Yalnızca bir asal istersek elek yöntemleri yardımcı olur. Baker, Harman ve Pintz 2001'de, yeterince büyük bütün $x$'ler için $[x - x^{0.525}, x]$ içinde asallar bulunduğunu ispatladı [@bakerharmanpintz2001].

::: check chk:anrh-short
1. İspat bir sıfırsız bölgeyi nerede kullanır ve yoğunluk kestirimi neden yeterli değildir?
2. $A = \frac{12}{5}$ ve $A = \frac{30}{13}$ ile hangi $\theta$'yı elde ederiz?
3. $c = \frac1{10}$'un @eq:anex-littlewood içinde izin verilen bir değer olduğunu varsayın. @thm:anrh-hoheisel hangi $\theta$'yı verir?
:::
