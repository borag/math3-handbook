---
title: "Kareler ortalaması"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/06-anbv-mean-square.md
source_hash: "e02d6edc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınıflar üzerinden maksimum yalnızca en kötü sınıfa bakar. Karelerin bütün sınıflar üzerinden ortalaması nedir?

## Önce bir tablo

$x = 10^6$ için $\pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)}$ hatalarının karelerini alır, $q$ ile aralarında asal bütün sınıflar ve bütün $q \le Q$'lar üzerinden toplarız. Bir sınıf asallarını rastgele düşen toplar gibi alıyorsa, karenin ortalaması yaklaşık olarak beklenen sayı, yani $\frac{\pi(x)}{\varphi(q)}$'dur. O zaman $q$ modülündeki sınıflar birlikte $\pi(x)$, bütün modüller ise $Q \pi(x)$ verir.

| $Q$ | Karelerin toplamı bölü $Q \pi(x)$ | $\psi$ için aynısı, bölü $Q x \log x$ |
| --- | --- | --- |
| 10 | 0.135 | 0.020 |
| 32 | 0.099 | 0.036 |
| 100 | 0.106 | 0.074 |
| 316 | 0.155 | 0.136 |
| 1000 | 0.224 | 0.208 |

Asallar rastgele toplardan daha dengeli dağılmıştır. Tabloda iki oran da $Q = 32$'den itibaren büyür ve 1'in altında kalır. Sıradaki teorem, $Q$, $x$'ten çok küçük olmadığında, $Q x \log x$ büyüklüğünde bir sınır verir.

::: theorem thm:anbv-bdh (Barban, Davenport ve Halberstam)
$A > 0$ olsun. Bütün $x \ge 3$ ve $1 \le Q \le x$ için şu geçerlidir:
$$ \sum_{q \le Q} \ \sum_{\substack{a \bmod q \\ \gcd(a, q) = 1}} \Big| \psi(x; q, a) - \frac{x}{\varphi(q)} \Big|^2 = O(Q x \log x) + O_A\Big( \frac{x^2}{(\log x)^A} \Big) . $$ {#eq:anbv-bdh}
Birinci sabit mutlaktır. İkincisi için bu ispat bir hesaplama yolu vermez. Demek ki $x (\log x)^{-A} \le Q \le x$ için toplam $O_A(Q x \log x)$'tir.
:::

Bu teoreme [[barban-davenport-halberstam-theorem|**Barban-Davenport-Halberstam teoremi**]] (Barban-Davenport-Halberstam theorem) denir.

::: proof
$L = \log x$ ve $V$ sol taraf olsun. $\chi \ne \chi_0$ için $\psi'(x, \chi) = \psi(x, \chi)$ ve $\psi'(x, \chi_0) = \psi(x, \chi_0) - x$ koyarız.

*Adım 1: ortogonallik.* @eq:anbv-class-formula gereğince $a$ sınıfındaki hata $\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \psi'(x, \chi)$'dir. Kareyi açar ve $a$ üzerinden toplarız. @thm:anch-orthogonality gereğince yalnızca eşit karakter ikilileri kalır:
$$ \sum_{\substack{a \bmod q \\ \gcd(a, q) = 1}} |E(x; q, a)|^2 = \frac{1}{\varphi(q)} \sum_{\chi \bmod q} |\psi'(x, \chi)|^2 . $$ {#eq:anbv-parseval}

*Adım 2: ilkel karakterler.* 1 modülündeki karakter için $\psi'(x, 1) = \psi(x) - x$ koyun. @lem:anbv-reduction ve $(u + v)^2 \le 2u^2 + 2v^2$ gereğince $|\psi'(x, \chi)|^2 \le 2 |\psi'(x, \chi^*)|^2 + 2 (\omega(q) L)^2$'dir. Son terimlerin $V$'deki maliyeti en çok $2L^2 \sum_{q \le Q} \omega(q)^2 = O(Q L^4)$'tür ve bu $O(QxL)$'dir. Öbürlerini, @eq:anbv-collected içindeki gibi, kondüktöre göre toplarız. @lem:anbv-phi-sum ile şu bulunur:
$$ V \le 2C \sum_{r \le Q} \frac{1 + \log(Q/r)}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |\psi'(x, \chi)|^2 + O(QxL) . $$ {#eq:anbv-square-collected}

*Adım 3: küçük kondüktörler.* $R_1 = L^{A + 2}$ olsun. $r \le R_1$ için en çok $\varphi(r)$ karakter vardır ve $D = A + 2$ ile alınan @lem:anbv-small-conductors, her $|\psi'(x, \chi)|^2$'yi $O_A(x^2 e^{-\kappa \sqrt L})$ ile sınırlar. Bu $r$'lerin maliyeti $O(R_1 (1 + L)) \cdot O_A(x^2 e^{-\kappa \sqrt L}) = O_A(x^2 L^{-A})$'dır.

*Adım 4: büyük kondüktörler.* $R = 2^i R_1 < Q$ olmak üzere bir $R < r \le 2R$ bloğu alın. Yine $\frac{1}{\varphi(r)} \le \frac1R \cdot \frac{r}{\varphi(r)}$'dir. Karakterler için büyük elek (@thm:anls-multiplicative), $a_n = \Lambda(n)$ ve $\sum_{n \le x} \Lambda(n)^2 \le 4xL$ ile, şunu verir:
$$ \sum_{R < r \le 2R} \frac{1}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |\psi(x, \chi)|^2 \le \frac1R (x + 4R^2) \cdot 4xL = 4xL \Big( \frac xR + 4R \Big) . $$
Bloğun @eq:anbv-square-collected içindeki çarpanı $1 + \log \frac QR$'dir. $\frac xR$'li terimlerin toplamı en çok $(1 + L) \cdot 4xL \cdot \frac{2x}{R_1} = O(x^2 L^{-A})$'dır. $R$'li terimler için blokları sonuncudan başlayarak numaralarız; öyleyse $j = 0, 1, \dots$ için $R \le 2^{-j} Q$ ve $\frac QR \le 2^{j + 1}$'dir. O zaman $R \big( 1 + \log \frac QR \big)$'nin toplamı en çok $Q \sum_{j \ge 0} \frac{j + 2}{2^j} = 6Q$'dur. Bu terimlerin maliyeti $O(QxL)$'dir.

*Son iddia.* $Q \ge x L^{-A}$ için $QxL \ge x^2 L^{1 - A} \ge x^2 L^{-A}$'dır. Demek ki ikinci terim $O_A(QxL)$'dir.
:::

@fig:anbv-bdh, toplamın $Qx \log x$ doğrusuna alttan yaklaştığını gösteriyor. $Q = x$ için oran 1'e yakınsar (@exr:anbv-bdh-asymptotic).

::: figure fig:anbv-bdh {fig=t3-anbv-bdh width=0.85}
Bütün $Q \le 1000$ için, $\psi$ ile alınan kareler toplamı; iki eksen de logaritmiktir. Düz: $x = 10^6$. Kesikli: $x = 10^5$. Noktalı: $x = 10^4$. İnce düz doğrular, aynı $x$'ler için $Q x \log x$'tir.
:::

## Daha büyük modüller neden olanaklı

$Q > \sqrt x$ için @thm:anbv-bombieri-vinogradov hiçbir şey söylemez; burada ise $Q$ neredeyse $x$ kadar büyük olabilir. Bunun nedeni sınıfların sayısıdır. $Q$'ya kadar $\sum_{q \le Q} \varphi(q) \approx 0.304 \, Q^2$ sınıf vardır. $Q \ge x (\log x)^{-A}$ için teorem, bir sınıfa düşen kareler ortalamasının en çok $\frac{x \log x}{Q}$'nun sabit bir katı olduğunu söyler; bu, rastgele hataların büyüklüğüdür. Demek ki hemen hemen bütün $q$ ve $a$ ikilileri için hata küçüktür.

En kötü sınıfa geri dönebilir miyiz? En büyük kare en çok bütün karelerin toplamıdır. @eq:anbv-bdh içindeki toplamın, tablonun düşündürdüğü gibi, her $Q$ için $O(Qx \log x)$ olduğunu varsayalım. O zaman Cauchy eşitsizliği gereğince $q \le Q$ için en büyük hataların toplamı $O(Q \sqrt{x \log x})$'tir ve bu, yalnızca $Q < \sqrt x$ için $x$'ten küçüktür. Aynı engelle karşılaşırız. $a = 1$ gibi sabit tutulan tek bir sınıf için ise kareler ortalaması hiçbir şey söylemez.

::: check chk:anbv-mean-square
1. $q = 5$ ve $x = 100$ için $\pi(100; 5, a)$ sayılarının hatalarının kareleri toplamını @sec:anbv-opening kısmındaki tablodan hesaplayın.
2. $\psi(x; q, a)$'nın değeri bütün $a$'lar için aynıysa, @eq:anbv-parseval toplamına ana katkıyı hangi $\chi$ yapar?
:::
