---
title: "Bir karakter için formül"
source: content/T3-analytic-number-theory/07-explicit-formula/07-anxf-characters.md
source_hash: "fb359706"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir aritmetik dizideki asallar için $\psi(x, \chi) = \sum_{n \le x} \chi(n) \Lambda(n)$ toplamları gerekir. Yol $\psi(x)$ için olanla aynıdır; $-\frac{\zeta'}{\zeta}(s)$'nin yerinde $-\frac{L'}{L}(s, \chi)$ vardır. $\chi \neq \chi_0$ için $1$'de kutup yoktur, dolayısıyla $x$ ana terimi de yoktur. Ama üç ayrıntı özen ister, çünkü sabitler $q$'ya bağlı olmamalıdır.

- *Karakter ilkel değildir.* O zaman onu ilkel bir $\chi^*$ karakteri indükler ve $\psi(x, \chi)$ ile $\psi(x, \chi^*)$ yalnızca, $q$'yu bölen $p$ asallarının kuvvetlerinde farklıdır. Bir $p$ asalının $x$'e kadar, her birinin ağırlığı $\log p$ olan en çok $\frac{\log x}{\log p}$ kuvveti vardır. Böyle $O(\log q)$ asal vardır, dolayısıyla
$$ |\psi(x, \chi) - \psi(x, \chi^*)| \le \sum_{p \mid q} \log x = O(\log q \log x) . $$ {#eq:anxf-imprimitive}
- *$0$ noktası.* Çift olan ilkel bir karakter için $L(0, \chi) = 0$'dır. Demek ki $\frac{L'}{L}(s, \chi) \frac{x^s}{s}$ fonksiyonunun $0$'da çift katlı bir kutbu vardır.
- *$0$ yakınında bir sıfır.* $\beta_1$ bir istisnai sıfırsa (@def:anzr-exceptional), $1 - \beta_1$ de $0$'a yakın bir sıfırdır. O zaman $\frac{x^\rho}{\rho}$ terimi büyüktür ve bir şey onu götürmelidir.

Bu kısımda $L(s, \chi)$'nin aşikâr olmayan sıfırları, ilkel $\chi^*$ karakterininkilerdir. Bunlar için @thm:anzr-characters, @thm:anpr-nonvanishing ve simetri gereğince $0 < \beta_\rho < 1$'dir.

::: theorem thm:anxf-explicit-l (Bir karakter için açık formül)
$q \ge 1$ olsun, $\chi$, $q$ modülüne göre bir karakter olsun ve $2 \le T \le x$ olsun. Toplamlar $L(s, \chi)$'nin aşikâr olmayan sıfırlarını mertebeleriyle dolaşır. Bütün sabitler mutlaktır.

1. $\chi \neq \chi_0$ için şu geçerlidir:
$$ \psi(x, \chi) = - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} + \sum_{|\gamma_\rho| \le 1} \frac1\rho + O\Big( \frac{x \log^2(qx)}{T} \Big) . $$ {#eq:anxf-explicit-l}
2. $\chi \neq \chi_0$ için $\sum'$, hem $|\gamma_\rho| \le 1$ hem de $\beta_\rho < \frac12$ olan sıfırlar dışarıda bırakılarak $|\gamma_\rho| \le T$ üzerinden alınan toplam olsun. O zaman şu geçerlidir:
$$ \psi(x, \chi) = - {\sum_{|\gamma_\rho| \le T}}' \frac{x^\rho}{\rho} + O\Big( \frac{x \log^2(qx)}{T} + \sqrt x \log q \Big) . $$ {#eq:anxf-explicit-l-short}
3. Esas karakter için $\psi(x, \chi_0) = \psi(x) + O(\log q \log x)$'tir.
:::

::: proof
Madde 3, $\chi^*$ rolündeki sabit $1$ fonksiyonuyla @eq:anxf-imprimitive eşitsizliğinden çıkar. Madde 1 için plan @thm:anxf-explicit ispatıdır, ama sol kenar $\sigma = -\frac12$'dedir. $T \le x$ için @eq:anxf-imprimitive içindeki hata $O\big( \frac{x \log^2(qx)}{T} \big)$'dir. Bu yüzden $\chi$'nin $q > 1$ modülüne göre ilkel olduğunu varsayabiliriz.

*Perron.* $|\chi(n) \Lambda(n)| \le \Lambda(n)$ olduğundan, $b = 1 + \frac{1}{\log x}$ ile Perron formülündeki hata @ex:anxf-psi-perron içindekinden daha büyük değildir. $T \le x$ için bu $O\big( \frac{x \log^2 x}{T} \big)$'dir. $\psi_0(x, \chi)$'den $\psi(x, \chi)$'ye geçiş $O(\log x)$'e mal olur ve bu daha küçüktür.

*Yükseklik.* @eq:anxf-unit-interval-l gereğince $T - 1 \le |\gamma_\rho| \le T + 2$ olan $O(\log qT)$ sıfır vardır. @lem:anxf-good-heights lemmasındaki gibi, bütün $|\gamma_\rho|$ sayılarına uzaklığı en az $\frac{c}{\log qT}$ olan bir $T_1 \in [T, T + 1]$ buluruz. O zaman @eq:anxf-local-sum-l gereğince $t = \pm T_1$ ve $\sigma \ge -\frac12$ için $\frac{L'}{L}(s, \chi) = O(\log^2 qT)$'dir ($\sigma \ge 2$ için sınırlıdır). İki yatay kenar $O\big( \frac{x \log^2(qT)}{T \log x} \big)$ verir.

*Sol kenar.* Her sıfırın $\sigma = -\frac12$ doğrusuna uzaklığı en az $\frac12$'dir. Demek ki orada $\frac{L'}{L} = O(\log(q(|t| + 2)))$'dir ve integral $O\big( x^{-1/2} \log(qT) \log T \big)$'dir.

*Rezidüler.* Bir $\rho$ sıfırı $-\frac{x^\rho}{\rho}$ verir. $T_1$'den $T$'ye geçiş için, büyüklüğü en çok $\frac xT$ olan $O(\log qT)$ terimi dışarıda bırakırız. Şimdi @eq:anxf-local-sum-l içinde $s \to 0$ olsun:
$$ \frac{L'}{L}(s, \chi) = \frac{1 - a}{s} + b_0 + O_\chi(|s|) , \qquad b_0 = - \sum_{|\gamma_\rho| \le 1} \frac1\rho + O(\log q) . $$ {#eq:anxf-b-zero}
$\frac{x^s}{s} = \frac1s + \log x + \dots$ olduğundan $-\frac{L'}{L}(s, \chi) \frac{x^s}{s}$'nin $0$'daki rezidüsü $-b_0 - (1 - a) \log x$'tir. Bu, 1. maddedeki ikinci toplamı verir. Geri kalanı $O(\log qx)$'tir ve bu $O\big( \frac{x \log^2(qx)}{T} \big)$'dir.

*Madde 2.* Önce $|\gamma_\rho| \le 1$ ve $\beta_\rho < \frac12$ olan bir sıfır alın. Onun iki terimini bir araya getiririz:
$$ \Big| \frac{x^\rho - 1}{\rho} \Big| = \Big| \int_1^x u^{\rho - 1} \, du \Big| \le \int_1^x \frac{du}{\sqrt u} \le 2 \sqrt x . $$
Böyle $O(\log q)$ sıfır vardır. $|\gamma_\rho| \le 1$ olan öteki sıfırlar için $\frac{1}{|\rho|} \le 2$'dir, dolayısıyla bu $\frac1\rho$'ların toplamı da $O(\log q)$'dur.
:::

Demek ki $0$ yakınındaki $\rho = 1 - \beta_1$ sıfırı için $-\frac{x^\rho}{\rho}$ ve $\frac1\rho$ büyük terimleri, $2 \sqrt x$'e varan bir fark dışında birbirini götürür. Ama $\beta_1$ istisnai sıfırının kendisi toplamda kalır. Onun $-\frac{x^{\beta_1}}{\beta_1}$ terimi hemen hemen $x$ büyüklüğündedir. Bölüm 8 bu terimle yaşamak zorundadır.

İlkel bir karakter için kesin bir formül de vardır. $\chi_{-4}$ tek karakterdir ve onun için aşikâr sıfırlar $-1, -3, -5, \dots$'tir ve
$$ \psi_0(x, \chi_{-4}) = - \sum_\rho \frac{x^\rho}{\rho} - \frac{L'}{L}(0, \chi_{-4}) + \tfrac12 \log \frac{x + 1}{x - 1} , \qquad \frac{L'}{L}(0, \chi_{-4}) = 0.7832\ldots $$ {#eq:anxf-minus-four}

| $x$ | $\psi(x, \chi_{-4})$ | $0$ çift | $10$ çift | $50$ çift |
| --- | --- | --- | --- | --- |
| $20.5$ | $-0.2806$ | $-0.7344$ | $-0.4165$ | $-0.2640$ |
| $50.5$ | $-1.3130$ | $-0.7634$ | $-1.1205$ | $-0.9282$ |
| $1000.5$ | $-8.7134$ | $-0.7822$ | $-5.4711$ | $-7.3523$ |

::: check chk:anxf-characters
1. $q = 6$ ve $x = 10$ için $\psi(x, \chi_0) - \psi(x)$ nedir?
2. Tek olan bir karakter için @eq:anxf-explicit-l formülünün hangi terimi $0$ noktasından gelir?
3. $|\gamma_\rho| \le 1$ olan sıfırlar üzerinden toplamın tamamı için neden $O(\sqrt x \log q)$ yazmıyoruz?
:::
