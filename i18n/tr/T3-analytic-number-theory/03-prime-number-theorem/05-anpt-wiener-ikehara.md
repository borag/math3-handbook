---
title: "A(x) = O(x) sınırı olmadan"
source: content/T3-analytic-number-theory/03-prime-number-theorem/05-anpt-wiener-ikehara.md
source_hash: "75705b3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asallar için Chebyshev'in sınırı, $A(x) = O(x)$'i ispat başlamadan önce verir. İşte böyle bir sınırın elde hazır olmadığı bir dizi.

$n$'yi, çarpanları $\ge 2$ olan ve çarpanların sırasının önemli olduğu bir çarpım olarak yazın. $n = 6$ için üç çarpım vardır: $6$, $2 \cdot 3$ ve $3 \cdot 2$. $h(n)$ bu çarpımların sayısı olsun; hiç çarpanı olmayan çarpım için $h(1) = 1$'dir. $k$ çarpanlı çarpımların Dirichlet serisi $(\zeta(s) - 1)^k$'dir, dolayısıyla
$$ \sum_{n = 1}^\infty \frac{h(n)}{n^s} = \sum_{k = 0}^\infty (\zeta(s) - 1)^k = \frac{1}{2 - \zeta(s)} , $$ {#eq:anpt-ordered-series}
bu, $\lvert \zeta(s) - 1 \rvert < 1$ olduğu sürece geçerlidir. Gerçek eksen üzerinde sağdan ilk kutup, $\zeta(\rho) = 2$ olan $\rho = 1.728647\ldots$ noktasındadır. Demek ki $x^\rho$ büyüklüğünde toplamlar bekleriz. Ama $\sum_{n \le x} h(n) = O(x^\rho)$ olduğunu önceden nasıl görürsünüz?

Wiener ve Ikehara'nın teoremi $A(x)$ için bir sınır gerektirmez ve doğru üzerinde fonksiyondan daha azını ister.

::: theorem thm:anpt-wiener-ikehara (Wiener-Ikehara teoremi)
$A \colon [1, \infty) \to [0, \infty)$ azalmayan bir fonksiyon olsun. $F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$ integralinin $\sigma > 1$ için yakınsadığını ve $F(s) - \frac{c}{s - 1}$, $\sigma \ge 1$ olan bütün $s$'lerin kümesi üzerinde sürekli bir fonksiyona genişleyecek biçimde bir $c$ sabitinin var olduğunu varsayın. O zaman $x \to \infty$ iken $\frac{A(x)}{x} \to c$ olur.
:::

Bu teorem **Wiener-Ikehara teoremi**dir (Wiener-Ikehara theorem) [@ikehara1931; @wiener1932]. $a_n \ge 0$ ile $A(x) = \sum_{n \le x} a_n$ ise @prop:ands-integral-formula gereğince $F(s) = \sum a_n n^{-s}$'dir. Teoremi bir olgu olarak ifade ediyoruz; bir ispatı [@montgomeryvaughan2007, Kısım 8.3] içindedir. Biz, devamın daha pürüzsüz olduğu durumu ispatlıyoruz. Bu durum, bu kitaptaki bütün kullanımlar için yeterlidir.

::: proposition prop:anpt-ikehara-smooth (Pürüzsüz durum)
$A$, $F$ ve $c$, @thm:anpt-wiener-ikehara içindeki gibi olsun ve $\sigma > 1$ için $G(s) = F(s) - \frac{c}{s - 1}$ olsun. $G$'nin doğruya kadar, doğru da dâhil, $C^1$ olduğunu varsayın. Bu, kapalı $\sigma \ge 1$ yarı düzleminde iki sürekli fonksiyonun var olduğu, bunlardan birinin $\sigma > 1$ için $G$'ye, birinin de $G'$'ye eşit olduğu anlamına gelir. O zaman $x \to \infty$ iken $\frac{A(x)}{x} \to c$ olur.
:::

$G$, kapalı yarı düzlemi içeren bir açık küme üzerinde holomorf bir fonksiyona genişliyorsa, doğruya kadar, doğru da dâhil, $C^1$'dir.

İspat, $B(u) = A(e^u)\, e^{-u}$'nun bir $y$ noktasının yakınında ağırlıklı bir ortalamasını alır. Ağırlık, Fourier integrali yalnızca $\lvert t \rvert \le 2\lambda$ değerlerini kullanan dar bir tepedir. Demek ki doğrunun sınırlı bir parçası ortalamanın limitini verir. Sonda, $A$ azalmaz, dolayısıyla $B$ ortalamalarından çok farklı olamaz.

::: proof
*Tepe.* $\lambda > 0$ ve gerçek $y$ için şu olsun:
$$ K_\lambda(y) = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, dt = \frac{\sin^2(\lambda y)}{\lambda y^2} , \qquad K_\lambda(0) = \lambda . $$ {#eq:anpt-peak}
İkinci biçim bir kez kısmi integrasyonla çıkar ve $K_\lambda(y) \ge 0$ olduğunu gösterir. $w(v) = \frac{\sin^2 v}{v^2}$ ile $v = \lambda y$ değişken değişimi $\int_{-\infty}^\infty K_\lambda(y)\, dy = \int_{-\infty}^\infty w(v)\, dv = I$ verir; burada $0 < I < \infty$'dur. $I$'nın değerinin önemi olmayacak.

*Adım 1. $\delta > 0$ için bir formül.* $B(u) = A(e^u)\, e^{-u}$ olsun. Önce $A$ için zayıf bir sınıra ihtiyacımız var. $\eta > 0$ ve $x \ge 1$ için $F(1 + \eta) \ge (1 + \eta) \int_x^\infty A(v)\, v^{-2 - \eta}\, dv \ge A(x)\, x^{-1 - \eta}$ olur, çünkü $v \ge x$ için $A(v) \ge A(x)$'tir. Demek ki $A(x) = O_\eta(x^{1 + \eta})$ ve $u \ge 0$ için $B(u) = O_\eta(e^{\eta u})$ olur. $\delta > 0$, $t$ gerçek ve $s = 1 + \delta + it$ olsun. $x = e^u$ değişken değişimi şunu verir:
$$ g_\delta(t) = \int_0^\infty (B(u) - c)\, e^{-\delta u - itu}\, du = \frac{F(s)}{s} - \frac{c}{s - 1} = \frac{G(s) - c}{s} . $$ {#eq:anpt-g-delta}
Gerçek bir $y$'yi sabit tutun. $\frac12 \big( 1 - \frac{\lvert t \rvert}{2\lambda} \big)\, e^{ity}$ ile çarpın ve $\lvert t \rvert \le 2\lambda$ üzerinden integral alın. İntegralin $u \le U$ olan parçası için iki integralin sırasını değiştirebiliriz (@thm:fubini-box). $u > U$ olan parça, $\eta = \frac\delta2$ ile zayıf sınır gereğince, bütün $t$'ler için $O_\delta(e^{-\delta U/2})$'dir. Demek ki $U \to \infty$ yapabiliriz ve
$$ \int_0^\infty (B(u) - c)\, e^{-\delta u}\, K_\lambda(y - u)\, du = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, g_\delta(t)\, dt . $$ {#eq:anpt-smooth-delta}

*Adım 2. $\delta \to 0$ limiti.* $G$'nin sürekli genişlemesi için $G(1 + it)$ ve $g_0(t) = \frac{G(1 + it) - c}{1 + it}$ yazıyoruz. Kompakt bir dikdörtgen üzerinde sürekli bir fonksiyon düzgün süreklidir. Demek ki $\lvert t \rvert \le 2\lambda$ için düzgün olarak $g_\delta \to g_0$ olur ve @eq:anpt-smooth-delta eşitliğinin sağ tarafı, $g_0$'lı aynı integrale yakınsar. Solda $c \int_0^\infty e^{-\delta u} K_\lambda(y - u)\, du \to c \int_0^\infty K_\lambda(y - u)\, du$ olur, çünkü $K_\lambda$'nın integrali sonludur. Demek ki $\int_0^\infty B(u)\, e^{-\delta u} K_\lambda(y - u)\, du$'nun sonlu bir $\ell$ limiti vardır. İntegrali alınan fonksiyon $\ge 0$'dır ve $\delta$ azaldıkça büyür. Demek ki her $U$ için $B(u) K_\lambda(y - u)$'nun $[0, U]$ üzerindeki integrali en çok $\ell$'dir ve $[0, \infty)$ üzerindeki integral yakınsar ve $\ell$'ye eşittir. Şunu göstermiş olduk:
$$ \int_0^\infty (B(u) - c)\, K_\lambda(y - u)\, du = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, g_0(t)\, dt . $$ {#eq:anpt-smooth-zero}

*Adım 3. $y \to \infty$ limiti.* $k(t) = \big( 1 - \frac{\lvert t \rvert}{2\lambda} \big)\, g_0(t)$ olsun. Bu fonksiyon süreklidir ve $\pm 2\lambda$'da 0'dır. Varsayım gereğince $g_0$'ın sürekli bir türevi vardır, çünkü $g_\delta'$ de düzgün yakınsar. Demek ki $k$'nin $[-2\lambda, 0]$ üzerinde ve $[0, 2\lambda]$ üzerinde sürekli bir türevi vardır. İki aralıkta da kısmi integrasyon yaparız. 0'daki terimler birbirini götürür ve
$$ \Big\lvert \int_{-2\lambda}^{2\lambda} k(t)\, e^{ity}\, dt \Big\rvert = \Big\lvert \frac{1}{iy} \int_{-2\lambda}^{2\lambda} k'(t)\, e^{ity}\, dt \Big\rvert \le \frac1y \int_{-2\lambda}^{2\lambda} \lvert k'(t) \rvert\, dt \to 0 . $$
Demek ki @eq:anpt-smooth-zero eşitliğinin sol tarafı 0'a yakınsar. $\int_0^\infty K_\lambda(y - u)\, du \to I$ olduğundan, $v = \lambda(y - u)$ ile her $\lambda > 0$ için şunu elde ederiz:
$$ \int_{-\infty}^{\lambda y} B\Big( y - \frac v\lambda \Big)\, w(v)\, dv \to cI \qquad (y \to \infty) . $$ {#eq:anpt-mean-limit}

*Adım 4. Ortalamadan $B$'ye, üst sınır.* $V > 0$ ve $\lvert v \rvert \le V$, $y$ de büyük olsun. $A$ azalmadığından
$$ B\Big( y - \frac v\lambda \Big) \ge A(e^{y - V/\lambda})\, e^{-y - V/\lambda} = B\Big( y - \frac V\lambda \Big)\, e^{-2V/\lambda} . $$
@eq:anpt-mean-limit içindeki $\lvert v \rvert > V$ parçasını atarız; bu parça $\ge 0$'dır. Bu, $\limsup B(y) \cdot e^{-2V/\lambda} \int_{-V}^V w(v)\, dv \le cI$ verir. Önce $\lambda \to \infty$, sonra $V \to \infty$ yapın. Sonuç $\limsup B(y) \le c$'dir. Özel olarak, öyle bir $b$ sayısı vardır ki bütün $u \ge 0$ için $B(u) \le b$'dir.

*Adım 5. Alt sınır.* Aynı yolla $\lvert v \rvert \le V$ için $B(y - \frac v\lambda) \le B(y + \frac V\lambda)\, e^{2V/\lambda}$ olur. $\lvert v \rvert > V$ için $B \le b$'yi kullanırız. Demek ki
$$ cI \le \liminf_{y \to \infty} B(y) \cdot e^{2V/\lambda} \int_{-V}^V w(v)\, dv + b \int_{\lvert v \rvert > V} w(v)\, dv . $$
Önce $\lambda \to \infty$, sonra $V \to \infty$ yapın. Son terim 0'a yakınsar ve $\liminf B(y) \ge c$ olur. Demek ki $B(y) \to c$'dir ve iddia budur.
:::

::: corollary cor:anpt-ikehara-power (Başka üsler)
$\rho > 0$ olsun. $A \colon [1, \infty) \to [0, \infty)$ azalmayan bir fonksiyon olsun, $F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$ integrali $\sigma > \rho$ için yakınsasın ve $F(s) - \frac{c}{s - \rho}$'nun $\sigma = \rho$ doğrusuna kadar, doğru da dâhil, $C^1$ olduğunu varsayın. O zaman $x \to \infty$ iken $\frac{A(x)}{x^\rho} \to \frac c\rho$ olur.
:::

::: proof
$A_1(x) = A(x^{1/\rho})$ olsun. $x = v^\rho$ ile $s \int_1^\infty A_1(x)\, x^{-s - 1}\, dx = \rho s \int_1^\infty A(v)\, v^{-\rho s - 1}\, dv = F(\rho s)$ elde ederiz. $s = 1$ yakınında $F(\rho s)$'nin kutbu $\frac{c}{\rho s - \rho} = \frac{c/\rho}{s - 1}$'dir. @prop:anpt-ikehara-smooth gereğince $\frac{A_1(x)}{x} \to \frac c\rho$ olur. $x$'in yerine $x^\rho$ koyun.
:::

Sıralı çarpımlar için $\frac{1}{2 - \zeta(s)}$'nin $\rho$'daki rezidüsü $-\frac{1}{\zeta'(\rho)}$'dur. Demek ki $C = -\frac{1}{\rho\, \zeta'(\rho)} = 0.318174$ ile $\sum_{n \le x} h(n) \sim C x^\rho$ olur. $x = 10^6$ için toplam $7\,509\,428\,756$'dır ve $Cx^\rho$'ya oranı $1.0024$'tür. @exr:anpt-ordered-products alıştırmasında $\sigma = \rho$ doğrusu üzerindeki varsayımı kontrol edersiniz.

## İşaret nerede devreye girer

@thm:anpt-tauberian teoreminin (b) maddesi ve @thm:anpt-wiener-ikehara, $A$'nın azalmamasını gerektirir. Bu olmadan yapılabilir mi?

::: example ex:anpt-signs (İşaretli bir seri)
$a_n = (-1)^{n + 1} n$ olsun. Toplamlar $1, -1, 2, -2, 3, -3, \dots$'tür. Genel olarak, tek sayı olan $N$ için $A(N) = \frac{N + 1}{2}$, çift sayı olan $N$ için $A(N) = -\frac N2$'dir. Demek ki $A(x) = O(x)$'tir, ama $\frac{A(x)}{x}$ sonsuza dek $\frac12$'nin yakınına ve $-\frac12$'nin yakınına geri gelir.

Fonksiyon $\sigma > 1$ için $F(s) = \sum \frac{(-1)^{n + 1}}{n^{s - 1}} = (1 - 2^{2 - s})\, \zeta(s - 1)$'dir. Bütün düzlemde holomorftur: $s = 2$'de birinci çarpan kutbu götürür. Demek ki @thm:anpt-tauberian teoreminin işaret dışındaki her varsayımı $c = 0$ ile sağlanır ve (b)'nin sonucu yanlıştır.

(a) maddesi yine de doğrudur. @eq:anpt-shift gereğince $\int_1^\infty \frac{A(x)}{x^2}\, dx$ integrali $F(1) = -\zeta(0) = \frac12$'dir. $N$'den $N + 1$'e aralıklar aynısını verir: $\frac12 \big( 1 - \frac13 + \frac13 - \frac15 + \cdots \big) = \frac12$.
:::

Demek ki $\frac{A(x)}{x}$'in bir limiti olması için, hızlı salınımları yasaklayan bir olgu daha gerekir. Bir taraftan bir sınır yeter, örneğin $a_n \ge -1$ (@exr:anpt-one-sided).

::: check chk:anpt-wiener-ikehara
1. $h(8)$'i tanımından hesaplayın. Onu $h(n) = \sum_{d \mid n,\ d < n} h(d)$ kuralıyla kontrol edin.
2. İspatın hangi adımlarında $A$'nın azalmadığını kullanıyoruz?
3. $F(s) - \frac{1}{(s - 1)^2}$'nin bütün düzlemde holomorf olduğunu varsayın. Teorem $F$'ye herhangi bir $c$ ile uygulanabilir mi?
:::
