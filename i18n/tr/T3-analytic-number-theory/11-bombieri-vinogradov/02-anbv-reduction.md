---
title: "Dizilerden ilkel karakterlere"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/02-anbv-reduction.md
source_hash: "040b4686"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$q$ modülündeki $a$ sınıfı, karakterler üzerinden bir ortalamadır. Bu karakterlerin çoğu daha küçük modüllere aittir.

## 12 modülünde dört karakter

$\psi(y, \chi) = \sum_{n \le y} \Lambda(n) \chi(n)$ olsun. 12 modülünde dört karakter vardır ve bunlardan yalnızca biri ilkeldir (@ex:anch-conductors). Öbürleri, @fig:anbv-reduction içindeki resmin gösterdiği gibi, 1, 3 ve 4 modüllerindeki ilkel karakterlerden gelir. $\chi$'nin yerine, arkasındaki $\chi^*$ ilkel karakterini koyarsak ne kadar değişir?

::: figure fig:anbv-reduction {fig=t3-anbv-reduction width=0.9}
12 modülündeki dört karakter, $1 \le n \le 12$ için değerlerin satırları olarak; yanlarında, her birini indükleyen ilkel karakter ve onun kondüktörü. Dolu nokta 1 değeri, boş nokta $-1$ değeri, küçük çarpı işareti 0 değeridir. Gölgeli sütunlar, iki satırın farklı olabildiği $n$'lerdir.
:::

| $\chi$'nin kondüktörü | $\psi(10^6, \chi)$ | $\psi(10^6, \chi^*)$ | Farkın büyüklüğü |
| --- | --- | --- | --- |
| 1 | 999 560.244 | 999 586.597 | 26.353 |
| 3 | 715.697 | 715.004 | 0.693 |
| 4 | -835.822 | -835.822 | 0 |
| 12 | 386.774 | 386.774 | 0 |

$\chi$ ile $\chi^*$'ın satırları yalnızca $\gcd(n, 12) > 1$ olan $n$'lerde farklıdır. Bu $n$'ler arasında yalnızca 2'nin ve 3'ün kuvvetleri için $\Lambda(n) \ne 0$'dır. $10^6$'ya kadar 2'nin 19, 3'ün 12 kuvveti vardır ve $19 \log 2 + 12 \log 3 = 26.353$'tür. 3 kondüktörü için yalnızca 2'nin kuvvetleri önemlidir; bunların işaretleri $-1, 1, -1, \dots$'dir ve geriye bir tane $\log 2$ terimi kalır.

::: lemma lem:anbv-reduction (İlkel karakterlere indirgeme)
$q \ge 1$ ve $y \ge 1$ olsun.

1. $\chi$, $q$ modülünde bir karakter, $\chi^*$ ise onu indükleyen ilkel karakter olsun. O zaman şu geçerlidir:
$$ |\psi(y, \chi) - \psi(y, \chi^*)| \le \sum_{p \mid q} \Big\lfloor \frac{\log y}{\log p} \Big\rfloor \log p \le \omega(q) \log y = O(\log^2 qy) . $$ {#eq:anbv-change}
2. $\gcd(a, q) = 1$ olsun. O zaman şu geçerlidir:
$$ |E(y; q, a)| \le \frac{1}{\varphi(q)} \Big( |\psi(y) - y| + \sum_{\chi \ne \chi_0} |\psi(y, \chi^*)| \Big) + \omega(q) \log y . $$ {#eq:anbv-class-bound}
Toplam, $q$ modülündeki esas olmayan karakterler üzerinden alınır.
:::

::: proof
1. $r$, $\chi$'nin kondüktörü olsun. $\gcd(n, q) = 1$ için $\chi(n) = \chi^*(n)$'dir. $\gcd(n, q) > 1$ için $\chi(n) = 0$ ve $|\chi^*(n)| \le 1$'dir. Ayrıca $\Lambda(n) \ne 0$ ise $n$, bir $p \mid q$ asalının kuvvetidir. $y$'ye kadar böyle $\lfloor \frac{\log y}{\log p} \rfloor$ kuvvet vardır ve her birinde $\Lambda(n) = \log p$'dir. Bu, ilk iki sınırı verir. $2^{\omega(q)} \le q$ olduğundan sonuncusu en çok $\frac{\log q \, \log y}{\log 2}$'dir.

2. @eq:anch-class-sum gereğince, $n \le y$ için $c_n = \Lambda(n)$ ve $n > y$ için $c_n = 0$ alınınca şu bulunur:
$$ E(y; q, a) = \frac{1}{\varphi(q)} \Big( \psi(y, \chi_0) - y + \sum_{\chi \ne \chi_0} \overline{\chi(a)} \, \psi(y, \chi) \Big) . $$ {#eq:anbv-class-formula}
$y$ ana terimi esas karaktere aittir. $\chi_0$'ın arkasındaki ilkel karakter, 1 modülündeki 1 karakteridir ve $\psi(y, 1) = \psi(y)$'dir. $\varphi(q)$ toplamın her birinin yerine, ilkel karakterin toplamını koyarız. Birinci maddeye göre her adımın maliyeti en çok $\omega(q) \log y$'dir ve $\frac{1}{\varphi(q)}$ çarpanı toplam maliyeti böyle tek bir terime çevirir. Son olarak $|\overline{\chi(a)}| = 1$'dir.
:::

@eq:anbv-class-bound eşitsizliğinin sağ tarafında artık $a$ yoktur. Demek ki buradan sonra $a$ üzerinden bir maksimumun hiçbir maliyeti yoktur.

## Kondüktöre göre toplamak

Şimdi $q \le Q$ üzerinden toplarız. $r$ modülündeki bir $\chi$ ilkel karakteri, $r$'nin her $q$ katı için $q$ modülünde tam olarak bir karakter indükler ve $q$ modülündeki her karakter tam olarak bir ilkel karakterden gelir (@thm:anch-primitive). Demek ki $\chi$, $r \mid q$ olan her $q \le Q$ için bir kez ortaya çıkar ve orada çarpanı $\frac{1}{\varphi(q)}$'dur. $1 \le Q \le x$ ve $x \ge 2$ için $\omega(q) \log y \le \frac{\log^2 x}{\log 2} \le 2 \log^2 x$'tir ve şunu elde ederiz:
$$ \sum_{q \le Q} E^*(x, q) \le \max_{y \le x} |\psi(y) - y| \sum_{q \le Q} \frac{1}{\varphi(q)} + \sum_{1 < r \le Q} \Big( \sum_{\substack{q \le Q \\ r \mid q}} \frac{1}{\varphi(q)} \Big) {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| + 2 Q \log^2 x . $$ {#eq:anbv-collected}
Birinci terim esas kısımdır; orada $r = 1$'dir.

$r$'nin katları üzerinden toplam ne kadar büyüktür? $r = 1$ ve $Q = 10, 100, 1000$ için 4.583, 8.908 ve 13.367'dir. $Q$ her seferinde 10 katına çıkarken toplam önce 4.3, sonra 4.5 artar; demek ki $c$ yaklaşık 1.94 olmak üzere $c \log Q$ gibi görünür.

::: lemma lem:anbv-phi-sum (Euler fonksiyonuyla toplamlar)
Şu tanımı yapalım:
$$ C = \sum_{d = 1}^\infty \frac{\mu(d)^2}{d \, \varphi(d)} = \prod_p \Big( 1 + \frac{1}{p(p - 1)} \Big) = \frac{\zeta(2) \zeta(3)}{\zeta(6)} = 1.9436\ldots $$ {#eq:anbv-constant}
Bütün $K \ge 1$ ve $Q \ge 1$ gerçek sayıları ve bütün $r \ge 1$ tam sayıları için şunlar geçerlidir:

1. $\displaystyle \sum_{k \le K} \frac{k}{\varphi(k)} \le CK$;
2. $\displaystyle \sum_{k \le K} \frac{1}{\varphi(k)} = C \log K + O(1)$ ve toplam en çok $C(1 + \log K)$'dir;
3. $r \le Q$ ise $\displaystyle \sum_{q \le Q, \, r \mid q} \frac{1}{\varphi(q)} \le \frac{C}{\varphi(r)} \Big( 1 + \log \frac Qr \Big)$'dir; $r > Q$ ise toplam boştur.
:::

::: proof
*Sabit.* $\varphi(d)^2 \ge \frac d2$'dir. İki taraf da $\frac12$ çarpanı farkıyla çarpımsaldır ve $\frac{\varphi(p^j)^2}{p^j} = p^{j - 2}(p - 1)^2$'dir. Bu, değerinin $\frac12$ olduğu $p^j = 2$ dışında, en az 1'dir. Demek ki $\frac{1}{d \, \varphi(d)} \le \sqrt2 \, d^{-3/2}$'dir ve seri yakınsar. Çarpım onun Euler çarpımıdır (@thm:ands-euler-product); $\zeta$ fonksiyonuyla verilen değer @exr:anbv-zeta-product alıştırmasıdır.

*1. ve 2. madde.* $\frac{k}{\varphi(k)} = \prod_{p \mid k} \big( 1 + \frac{1}{p - 1} \big)$ eşitliğinden $\frac{k}{\varphi(k)} = \sum_{d \mid k} \frac{\mu(d)^2}{\varphi(d)}$ elde ederiz. $K$'ye kadar $d$'nin en çok $\frac Kd$ katı vardır, dolayısıyla birinci toplam en çok $\sum_d \frac{\mu(d)^2}{\varphi(d)} \cdot \frac Kd = CK$'dir. İkincisi için $k = dm$ yazın:
$$ \sum_{k \le K} \frac{1}{\varphi(k)} = \sum_{k \le K} \frac1k \sum_{d \mid k} \frac{\mu(d)^2}{\varphi(d)} = \sum_{d \le K} \frac{\mu(d)^2}{d \, \varphi(d)} \sum_{m \le K/d} \frac1m . $$
İçteki toplam en çok $1 + \log K$'dir ve bu, sınırı ispatlar. İçteki toplam, @prop:ands-basic-sums gereğince, aynı zamanda $\log K - \log d + O(1)$'dir. $\log d$'li ve $O(1)$'li terimlerin toplamı $O(1)$'dir, çünkü $\sum d^{-3/2} \log d$ yakınsar. $\log K$'nin çarpanı, $C$'den $O(K^{-1/2})$ olan bir kuyruğun çıkarılmasıyla elde edilir ve $K^{-1/2} \log K$ sınırlıdır.

*3. madde.* $k \le \frac Qr$ olmak üzere $q = rk$ yazın. $\varphi(rk) = rk \prod_{p \mid rk} (1 - \frac1p)$ içinde, $rk$'yi bölen her asal $r$'yi ya da $k$'yi böler, dolayısıyla $\varphi(rk) \ge \varphi(r) \varphi(k)$'dir. Gerisi, 2. maddedeki sınırın $K = \frac Qr$ için hâlidir.
:::

Demek ki $r$ modülündeki bir ilkel karakter, bir logaritma çarpanı farkıyla, $\frac{1}{\varphi(r)}$ ağırlığıyla sayılır ve bunlardan en çok $\varphi(r)$ tane vardır.

## Küçük kondüktörler

$r \le (\log x)^D$ için Siegel-Walfisz teoremini kullanırız ve buna bütün $y \le x$ için gereksinimimiz vardır. Küçük $y$ için $r \le (\log y)^D$ koşulu bozulabilir, ama o zaman aşikâr sınır yeter.

::: lemma lem:anbv-small-conductors (Küçük kondüktörler)
$D > 0$ olsun ve $\kappa$, @eq:ansg-kappa içindeki sabit olsun. $x \ge 3$, $1 < r \le (\log x)^D$ ve $r$ modülündeki her $\chi$ ilkel karakteri için şunlar geçerlidir:
$$ \max_{1 \le y \le x} |\psi(y, \chi)| = O_D\big( x \, e^{-\frac\kappa2 \sqrt{\log x}} \big) , \qquad \max_{1 \le y \le x} |\psi(y) - y| = O_D\big( x \, e^{-\frac\kappa2 \sqrt{\log x}} \big) . $$ {#eq:anbv-small-conductors}
Bu ispat, büyük $D$ için sabiti hesaplamanın bir yolunu vermez.
:::

::: proof
$L = \log x$ olsun. $L < 2^{D + 1} + 3$ için $x$ sayıları $D$'ye bağlı bir sabitle sınırlıdır ve iddia aşikârdır. Öyleyse $L \ge 2^{D + 1} + 3$ olsun.

*Küçük $y$.* $y < \sqrt x$ için $\sum_{n \le y} \Lambda(n) \le 4y$ eşitsizliğini (@thm:cheb-bounds) kullanırız. İki sol taraf da en çok $5 \sqrt x$'tir. $\kappa \le \frac12$ ve $L > 1$ olduğundan $\frac\kappa2 \sqrt L \le \frac L2$ ve $\sqrt x \le x e^{-\frac\kappa2 \sqrt L}$'dir.

*Büyük $y$.* $\sqrt x \le y \le x$ için $\log y \ge \frac L2 \ge 2^D$'dir. Demek ki $r \le L^D \le 2^D (\log y)^D \le (\log y)^{D + 1}$'dir ve @thm:ansg-siegel-walfisz, $A = D + 1$ ile, $\psi(y; r, a) = \frac{y}{\varphi(r)} + O_D(y e^{-\kappa \sqrt{\log y}})$ verir. $r = 1$ için bu, ikinci iddiadır. $r > 1$ için $\chi(a)$ değerlerinin $r$ modülündeki sınıflar üzerinden toplamı 0'dır, dolayısıyla şu bulunur:
$$ \psi(y, \chi) = \sum_{\substack{a \bmod r \\ \gcd(a, r) = 1}} \chi(a) \Big( \psi(y; r, a) - \frac{y}{\varphi(r)} \Big) = O_D\big( \varphi(r) \, y \, e^{-\kappa \sqrt{\log y}} \big) . $$
Burada $y \le x$ ve $\sqrt{\log y} \ge \sqrt{L/2} \ge 0.7 \sqrt L$'dir. $\varphi(r) \le L^D$ çarpanı $O_D(e^{0.2 \kappa \sqrt L})$'dir. Hepsi birlikte $-0.5 \kappa \sqrt L$ üssünü verir.
:::

Geriye, $\log x$'in bir kuvvetinden büyük kondüktörler kalır.

::: check chk:anbv-reduction
1. 8 modülündeki hangi karakterler ilkel değildir ve bunların kondüktörleri nedir?
2. @eq:anbv-change, esas karakter için neden bir eşitliktir?
3. $\sum_{q \le 12, \, 3 \mid q} \frac{1}{\varphi(q)}$ toplamını hesaplayın ve $\frac{1}{\varphi(3)} \sum_{k \le 4} \frac{1}{\varphi(k)}$ ile karşılaştırın.
:::
