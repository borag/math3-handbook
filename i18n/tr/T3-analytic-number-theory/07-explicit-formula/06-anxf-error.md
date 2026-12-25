---
title: "Hata terimiyle birlikte asal sayı teoremi"
source: content/T3-analytic-number-theory/07-explicit-formula/06-anxf-error.md
source_hash: "746b0b04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\frac{x^\rho}{\rho}$ dalgasının büyüklüğü $\frac{x^{\beta_\rho}}{|\rho|}$'dur. Demek ki bütün $\beta_\rho$'lar $1$'den uzaksa $\psi(x) - x$ hatası küçüktür. Teoremden önce birkaç büyüklüğe bakıyoruz.

| $x$ | $\lvert \psi(x) - x \rvert$ | $x e^{-\sqrt{\log x}}$ | $\sqrt x \log^2 x$ |
| --- | --- | --- | --- |
| $10^3$ | $3.3$ | $72.2$ | $1509$ |
| $10^4$ | $13.4$ | $480.8$ | $8483$ |
| $10^5$ | $51.6$ | $3360.5$ | $41915$ |
| $10^6$ | $413.4$ | $24308.7$ | $190868$ |

Üçüncü sütundaki fonksiyon her $A$ ve büyük $x$ için $\frac{x}{\log^A x}$'ten küçük, ama bir noktadan sonraki bütün $x$'ler için $x^{0.99}$'dan büyüktür. Bu biçimde bir hata ispatlayacağız. Son sütun Riemann hipotezine aittir. $x \le 10^6$ için en büyükleri odur ve ancak yaklaşık $2.3 \cdot 10^9$'dan itibaren kazanır (@fig:anxf-error). Gerçek hata ikisinin de çok altındadır.

::: figure fig:anxf-error {fig=t3-anxf-error width=0.85}
Logaritmik eksenlerde: $10 \le y \le x$ için $|\psi(y) - y|$'nin en büyük değeri (basamaklar), $x e^{-\sqrt{\log x}}$ (kesikli) ve $\sqrt x \log^2 x$ (noktalı). İki sınırın buradaki sabiti $1$'dir; bunu ispatlamıyoruz.
:::

## Bir bölgeden bir hataya

Sonraki önerme bir makinedir: içine sıfırsız bir bölge girer, dışına bir hata terimi çıkar.

::: proposition prop:anxf-region-to-error (Sıfırsız bir bölgeden bir hata terimine)
1. $x \ge 2$, $2 \le T \le x$ ve $\eta \ge 0$ olsun. $|\gamma_\rho| \le T$ olan aşikâr olmayan bütün sıfırlar için $\beta_\rho \le 1 - \eta$ ise, mutlak bir sabitle, şu geçerlidir:
$$ \psi(x) = x + O\Big( \Big( x^{1 - \eta} + \frac xT \Big) \log^2 x \Big) . $$ {#eq:anxf-region-to-error}
2. $c > 0$ ve $\alpha > 0$, aşikâr olmayan her sıfır $\beta_\rho \le 1 - \frac{c}{(\log |\gamma_\rho|)^\alpha}$ eşitsizliğini sağlayacak biçimde olsun. O zaman her pozitif $c' < c^{1/(1 + \alpha)}$ ve bütün $x \ge 2$ için, yalnızca $c$, $c'$ ve $\alpha$'ya bağlı bir sabitle,
$$ \psi(x) = x + O\big( x \exp( - c' (\log x)^{1/(1 + \alpha)} ) \big) , $$ {#eq:anxf-region-power}
olur.
:::

::: proof
*Madde 1.* @eq:anxf-short içindeki toplamı kestiriyoruz. Her terim en çok $\frac{x^{1 - \eta}}{|\gamma_\rho|}$'dur. @lem:anxf-unit-interval gereğince $n \le |\gamma_\rho| < n + 1$ olan $O(\log n)$ sıfır vardır, @prop:anzf-no-low-zero gereğince ise $|\gamma_\rho| \le 14$ olan sıfır yoktur. Buradan şu çıkar:
$$ \sum_{|\gamma_\rho| \le T} \frac{1}{|\gamma_\rho|} = O\Big( \sum_{2 \le n \le T} \frac{\log n}{n} \Big) = O(\log^2 T) . $$ {#eq:anxf-inverse-heights}

*Madde 2.* Yükseklikler için bir $T$ sınırıyla 1. madde $\eta = \frac{c}{(\log T)^\alpha}$ ile geçerlidir. Daha büyük bir $T$, $\frac xT$'yi küçültür, ama $x^{-\eta}$ büyür. En iyi seçim ikisini eşit yapar: $\log T = \eta \log x = \frac{c \log x}{(\log T)^\alpha}$, yani $\log T = (c \log x)^{1/(1 + \alpha)}$. $x_0$, $c$'ye ve $\alpha$'ya bağlı olmak üzere $x \ge x_0$ için bu, $2 \le T \le x$ ve şunu verir:
$$ \psi(x) = x + O\big( x \log^2 x \, \exp( - (c \log x)^{1/(1 + \alpha)} ) \big) . $$
$c' < c^{1/(1 + \alpha)}$ olduğundan $\log^2 x$ çarpanı üstel fonksiyonun içine girer. $2 \le x \le x_0$ için iki taraf da sınırlıdır ve daha büyük bir sabit yeter.
:::

::: theorem thm:anxf-prime-number-error (Hata terimiyle birlikte asal sayı teoremi)
Öyle bir $c > 0$ sabiti vardır ki $x \ge 2$ için şunlar geçerlidir:
$$ \psi(x) = x + O\big( x e^{-c \sqrt{\log x}} \big) , \qquad \pi(x) = \operatorname{li}(x) + O\big( x e^{-c \sqrt{\log x}} \big) , \qquad M(x) = O\big( x e^{-c \sqrt{\log x}} \big) , $$ {#eq:anxf-prime-number-error}
burada $M(x) = \sum_{n \le x} \mu(n)$'dir. $c$ sabiti ve hata terimlerindeki sabitler hesaplanabilir.
:::

::: proof
*$\psi$ fonksiyonu.* @thm:anzr-zeta gereğince, $\beta_\rho \le 1 - \frac{c_0}{\log(|\gamma_\rho| + 2)}$ olan hesaplanabilir bir $c_0 > 0$ vardır. Bütün sıfırlar için $|\gamma_\rho| > 14$'tür, dolayısıyla $\log(|\gamma_\rho| + 2) \le 2 \log|\gamma_\rho|$'dur. @prop:anxf-region-to-error önermesinin 2. maddesi, $\alpha = 1$ ve $\frac{c_0}{2}$ ile, her $c < \sqrt{c_0/2}$ için iddiayı verir. $c \le \frac12$ olan böyle bir $c$ seçeriz.

*$\pi$ fonksiyonu.* @prop:anpt-transfer önermesini $E(x) = x e^{-c \sqrt{\log x}}$ ile uygularız. $\sqrt t \, e^{-c \sqrt{\log t}}$ fonksiyonu $\log t \ge c^2$ için, dolayısıyla bütün $t \ge 2$ için artar. Demek ki $2 \le t \le x$ için $\frac{E(t)}{t} \le \sqrt{\frac xt} \, e^{-c \sqrt{\log x}}$'tir ve
$$ \int_2^x \frac{E(t)}{t \log^2 t} \, dt \le \frac{\sqrt x \, e^{-c \sqrt{\log x}}}{\log^2 2} \int_2^x \frac{dt}{\sqrt t} = O\big( x e^{-c \sqrt{\log x}} \big) . $$
$\frac{E(x) + \sqrt x}{\log x}$ terimi de $O(E(x))$'tir.

*$M$ fonksiyonu.* $\mu(n)$'nin Dirichlet serisi $\frac{1}{\zeta(s)}$'dir. Kutupları $\zeta(s)$'nin sıfırlarıdır, ama rezidüleri bilmiyoruz, çünkü $\zeta'(\rho)$ küçük olabilir. Bu yüzden sıfırları geçmeyiz. Perron formülünü kullanırız ve integrali yalnızca sıfırsız bölgenin sol kıyısına kadar kaydırırız; orada @prop:anzr-bounds, $\frac{1}{\zeta(s)}$ için bir sınır verir. $s = 1$'de kutup yoktur, dolayısıyla ana terim de yoktur. Ayrıntılar @exr:anxf-mobius-error alıştırmasındadır.
:::

Bölüm 6'daki $c_0 = \frac{1}{4100}$ ile $c$ sabiti yaklaşık $0.011$'dir. $x = 10^6$ için $e^{-c \sqrt{\log x}}$ çarpanı o zaman $0.96$'dır ve bu hiçbir şey söylemez. Teorem, $x \to \infty$ için hatanın biçimi üzerinedir. Sonunda hata her $A$ için $\frac{x}{\log^A x}$'ten küçüktür. Bölüm 3'teki ispat hiçbir hata terimi vermez.

Bölüm 6'nın ispatsız ifade ettiği, Vinogradov ve Korobov'un daha büyük bölgesinin genişliği $\frac{c}{(\log t)^{2/3} (\log\log t)^{1/3}}$'tür. Demek ki önermenin 2. maddesi her $\alpha > \frac23$ için uygulanır ve $\frac{1}{1 + \alpha}$ üssünü verir. Bu, $\frac35$'in altındaki her sayıdır. Bilinen sonuç $x \exp\big( -c (\log x)^{3/5} (\log\log x)^{-1/5} \big)$'tir.

::: check chk:anxf-error
1. @prop:anxf-region-to-error önermesinin 2. maddesi $\alpha = \frac12$ için hangi hata terimini verir?
2. Bütün sıfırların $\beta_\rho \le 0.9$ olduğunu varsayın. Madde 1'de hangi $T$'yi seçersiniz ve hangi hatayı elde edersiniz?
3. Yalnızca klasik sıfırsız bölgeyi biliyorsak $T = x$ neden kötü bir seçimdir?
:::
