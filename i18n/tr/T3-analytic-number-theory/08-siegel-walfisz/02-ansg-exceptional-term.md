---
title: "Tek bir kötü terimle aritmetik diziler"
source: content/T3-analytic-number-theory/08-siegel-walfisz/02-ansg-exceptional-term.md
source_hash: "91ebe3f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## 0.99'da bir sıfırı olan bir dünya

Bir an için, $q$ modülüne göre gerçek bir $\chi_1$ karakteri için $L(s, \chi_1)$'in $\beta_1 = 0.99$ sıfırı olduğunu varsayın. Böyle bir sıfır bilinmiyor ve hiç kimse böyle bir sıfır beklemiyor. $\psi(x, \chi_1)$ için açık formülde bu, $-\frac{x^{0.99}}{0.99}$ terimini verir. $q$ modülüne göre bütün karakterlerin öteki bütün sıfırları $1$'den daha uzaktır ve onları burada dışarıda bırakıyoruz. O zaman diklik gereğince $a$ sınıfı şunu alır:
$$ \frac{x}{\varphi(q)} \Big( 1 - \chi_1(a) \, \frac{x^{-0.01}}{0.99} \Big) . $$
$x = 10^{10}$ için $\frac{x^{-0.01}}{0.99} = 0.8024$'tür. $\chi_1(a) = 1$ olan sınıflar paylarının $0.198$ katını, $\chi_1(a) = -1$ olan sınıflar ise $1.802$ katını alır. $x = 10^{100}$'de sayılar $0.899$ ve $1.101$'dir. @fig:ansg-bad-term iki yarının birbirine ne kadar yavaş yaklaştığını gösterir.

::: figure fig:ansg-bad-term {fig=t3-ansg-bad-term width=0.85}
Varsayılan bir $\beta_1 = 0.99$ sıfırının yapacağı şey. Eğriler, bir sınıfın ana teriminin $\frac{x}{\varphi(q)}$ payına bölümünü gösterir: $\chi_1(a) = -1$ için (kesikli) ve $\chi_1(a) = 1$ için (düz). Sıfır olmasaydı ikisi de noktalı doğru olurdu. Bu türden hiçbir sıfır bilinmiyor.
:::

## Teorem

Teorem, bu türden en çok bir terim olduğunu ve geri kalan her şeyin küçük bir hata olduğunu söyler. Hata terimindeki $\kappa$ sabitini bütün bölüm için bir kez seçiyoruz.

::: theorem thm:ansg-exceptional (İstisnai bir sıfırla aritmetik dizilerdeki asallar)
Şu özelliği taşıyan bir $\kappa > 0$ sabiti vardır. $x \ge 2$, $1 \le q \le e^{\sqrt{\log x}}$ ve $\gcd(a, q) = 1$ olsun.

1. $q$ modülüne göre istisnai sıfır yoksa şu geçerlidir:
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-no-exception}
2. $\beta_1$, $q$ modülüne göre istisnai sıfır ve $\chi_1$ onun karakteriyse şu geçerlidir:
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} - \frac{\chi_1(a)}{\varphi(q)} \cdot \frac{x^{\beta_1}}{\beta_1} + O\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-exceptional}

$\kappa$ sabiti ve hata terimlerindeki sabitler mutlaktır ve hesaplanabilir.
:::

::: proof
*Seçimlerin sırası.* Önce @def:anzr-exceptional tanımının $c$ sabiti gelir. Hangi sıfırların istisnai olduğuna o karar verir. Sonra $\kappa_0 \le \frac12$, @thm:anxf-prime-number-error teoreminin üssündeki sabittir. Şöyle koyarız:
$$ \kappa = \min\Big( \frac c8 , \frac{\kappa_0}{2} \Big) . $$ {#eq:ansg-kappa}
En sonunda $x$ ve $q$ verilir ve sıfırların yüksekliği, $L = \log x$ olmak üzere, $T = e^{\sqrt L}$'dir. $L \ge 1$ olduğunu varsayabiliriz, çünkü $x < e$ için bütün terimler sınırlıdır. O zaman $2 \le T \le x$'tir.

*Karakterler.* @eq:anch-orthogonality-chi gereğince şu geçerlidir:
$$ \psi(x; q, a) = \frac{1}{\varphi(q)} \sum_{\chi} \overline{\chi(a)} \, \psi(x, \chi) , $$ {#eq:ansg-average}
burada $\chi$, $q$ modülüne göre $\varphi(q)$ karakteri dolaşır. Bu, mutlak değeri $1$ olan çarpanlarla bir ortalamadır. Her $\psi(x, \chi)$'nin hatası en çok $E$ ise ortalamanınki de öyledir.

*Esas karakter.* @thm:anxf-explicit-l teoreminin 3. maddesi ve @thm:anxf-prime-number-error gereğince $\psi(x, \chi_0) = \psi(x) + O(\log q \log x) = x + O\big( x e^{-\kappa_0 \sqrt L} + L^{3/2} \big)$'dir.

*Öteki karakterler.* $\chi \neq \chi_0$ olsun. @eq:anxf-explicit-l-short formülünü kullanırız. $\log(qx) \le 2L$ olduğundan hatası $O\big( L^2 \, x e^{-\sqrt L} + \sqrt{x L} \big) = O\big( x e^{-\kappa \sqrt L} \big)$'dir. Bu, $\chi$ ilkel değilse de geçerlidir: @eq:anxf-imprimitive içindeki ek $O(\log q \log x)$ terimi hatanın bir parçasıdır.

Oradaki toplam $|\gamma_\rho| \le T$ olan sıfırları dolaşır, ama $|\gamma_\rho| \le 1$ ve $\beta_\rho < \frac12$ olanlar dışarıdadır. Bir istisnai sıfırın $1 - \beta_1$ ayna görüntüsü, dışarıda bırakılan sıfırlardan biridir. @thm:anxf-explicit-l ispatı onun bedelini $2 \sqrt x$ ile zaten ödemiştir.

*İstisnai olmayan sıfırlar.* $L(s, \chi)$'nin aşikâr olmayan sıfırları, $\chi$ ilkel olsun olmasın, $L(s, \chi)$'nin kendisinin sıfırlarıdır. Demek ki $q$ modülü için @thm:anzr-characters onlara uygulanır. $q (T + 2) \le 2q T \le 2 e^{2 \sqrt L}$ olduğundan $\log(q (|\gamma_\rho| + 2)) \le 3 \sqrt L$'dir. Bu yüzden $\beta_\rho \le 1 - \frac{c}{3 \sqrt L}$ ve $|x^\rho| \le x e^{-\frac c3 \sqrt L}$'dir. @eq:anxf-unit-interval-l gereğince $n \le |\gamma_\rho| < n + 1$ olan $O(\log q (n + 2))$ sıfır vardır. Toplamın $|\gamma_\rho| \le 1$ olan sıfırları için $\frac{1}{|\rho|} \le 2$'dir. Demek ki toplamın sıfırları üzerinden şu geçerlidir:
$$ \sum \frac{1}{|\rho|} = O\Big( \log 2q + \sum_{1 \le n \le T} \frac{\log q (n + 2)}{n} \Big) = O(L) . $$
Bu sıfırlar birlikte $O\big( L x e^{-\frac c3 \sqrt L} \big) = O\big( x e^{-\kappa \sqrt L} \big)$ ekler, çünkü $\kappa < \frac c3$'tür.

*İstisnai sıfır.* @thm:anzr-characters gereğince $q$ modülüne göre karakterlerin en çok birinin istisnai bir sıfırı vardır ve bu sıfır basittir. $\frac12$'den büyüktür, dolayısıyla $\chi_1$ karakterine ait toplamın içindedir. Orada $-\frac{x^{\beta_1}}{\beta_1}$ ekler. @eq:ansg-average içinde bu terim $\frac{\overline{\chi_1(a)}}{\varphi(q)} = \frac{\chi_1(a)}{\varphi(q)}$ çarpanını alır, çünkü $\chi_1$ gerçektir.
:::

Hata bir $\frac{1}{\varphi(q)}$ çarpanı içermez. Demek ki teoremin ancak $\varphi(q)$, $e^{\kappa \sqrt{\log x}}$'ten küçükse bir içeriği vardır. $\kappa \le \frac{c}{8} < \frac{1}{32000}$ ile bu, yaşamınızda yazacağınız bütün $x$'ler için küçük bir aralıktır.

## Modüllerin yalnızca bir ailesi kötüdür

Page teoremi daha fazlasını söyler. $Q = e^{\sqrt{\log x}} \ge 3$ olsun. @thm:anzr-page gereğince, modülü $q_1 \le Q$ olan ve gerçek bir $\beta > 1 - \frac{c}{2 \log Q}$ sıfırı olan en çok bir ilkel karakter vardır. $q \le Q$ bu $q_1$'in bir katı değilse $q$ modülüne göre bir istisnai sıfır başka bir ilkel karaktere aittir. Bu sıfır $\beta_1 \le 1 - \frac{c}{2 \sqrt{\log x}}$'i sağlar ve @eq:ansg-exceptional formülünün ikinci terimi en çok $2 x^{\beta_1} \le 2 x e^{- \frac c2 \sqrt{\log x}}$'tir, yani hata teriminin bir parçasıdır. Demek ki her $x$ için @eq:ansg-no-exception formülü, belki tek bir $q_1$ sayısının katları dışında, bütün $q \le e^{\sqrt{\log x}}$ modülleri için geçerlidir. Buradaki bütün sabitler hesaplanabilir. Bu çoğu zaman yeter, örneğin hatalar birçok modül üzerinden toplanıyorsa. Ama tek tek her modül üzerine bir teorem $q_1$ için bir şey yapmalıdır.

::: check chk:ansg-exceptional-term
1. @eq:ansg-exceptional formülünün ana terimlerini $\gcd(a, q) = 1$ olan bütün $a$'lar üzerinden toplayın. Kötü terime ne olur?
2. $\chi$ ilkel değilse, $L(s, \chi)$'nin $\sigma = 0$ doğrusu üzerindeki sıfırları ispatın neresinde ortaya çıkar?
3. $\beta_1$, $q$ modülüne göre istisnai olsun. Hangi $x$ için $x^{\beta_1 - 1} = \frac{1}{10}$'dur?
:::
