---
title: "Siegel teoremi"
source: content/T3-analytic-number-theory/08-siegel-walfisz/03-ansg-siegel.md
source_hash: "45390690"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L(s, \chi)$'nin $1$'e yakın bir sıfırı, küçük bir $L(1, \chi)$ değeriyle birlikte gider. Bu yüzden bu değer için bir alt sınır arıyoruz. Bu sınır $q$'nun, üssü ne kadar küçük olursa olsun, her kuvvetinden daha iyi olmalıdır.

## Dört serinin bir çarpımı

Kısım 6.6'da iki gerçek karakter, sıfırların birbirini itmesini verdi. Aynı dört fonksiyonu yeniden alıyoruz, ama bu kez logaritmik türevlerini değil, fonksiyonların kendilerini. $D = -3$ ve $D = -4$ için çarpım şöyle başlar:
$$ \zeta(s) \, L(s, \chi_{-3}) \, L(s, \chi_{-4}) \, L(s, \chi_{-3} \chi_{-4}) = 1 + \frac{1}{4^s} + \frac{1}{9^s} + \frac{4}{13^s} + \frac{1}{16^s} + \frac{2}{25^s} + \cdots $$
$p \equiv 1 \pmod{12}$ olan bir asalın katsayısı $4$, öteki her asalın katsayısı ise $0$'dır (@fig:ansg-four-factors).

::: figure fig:ansg-four-factors {fig=t3-ansg-four-factors width=0.9}
$D = -3$ ve $D = -4$ ve $n \le 200$ için $b(n)$ katsayıları. Bir çember, $b(n) > 0$ olan her $n$'yi işaretler. Hiçbir katsayı negatif değildir ve $13, 37, 61, 73, \dots$ asallarındaki değer $4$'tür.
:::

::: lemma lem:ansg-four-factors (Dört çarpan)
$q_1$ modülüne göre $\chi_1$ ve $q_2$ modülüne göre $\chi_2$ gerçek karakterler olsun ve $\chi_1 \chi_2$, bunların $q_1 q_2$ modülüne göre bir karakter olan çarpımı olsun. $\sigma > 1$ için şunu tanımlayalım:
$$ F(s) = \zeta(s) \, L(s, \chi_1) \, L(s, \chi_2) \, L(s, \chi_1 \chi_2) = \sum_{n = 1}^\infty \frac{b(n)}{n^s} . $$ {#eq:ansg-four-factors}

1. Bütün $b(n)$'ler gerçektir, $b(n) \ge 0$'dır ve $b(1) = 1$'dir.
2. $\chi_1$, $\chi_2$ esas karakter değilse ve onları birbirinden farklı ilkel karakterler indüklüyorsa $F$, $s = 1$'deki basit bir kutup dışında $\sigma > 0$'da holomorftur. Oradaki rezidüsü $\lambda = L(1, \chi_1) L(1, \chi_2) L(1, \chi_1 \chi_2) > 0$'dır.
:::

::: proof
*Madde 1.* @lem:anpr-log-l lemmasının dört serisini toplarız. $\sigma > 1$ için bu, $F(s)$'nin bir logaritması için bir seri verir:
$$ \sum_p \sum_{k = 1}^\infty \frac{1 + \chi_1(p^k) + \chi_2(p^k) + \chi_1 \chi_2 (p^k)}{k \, p^{ks}} = \sum_p \sum_{k = 1}^\infty \frac{(1 + \chi_1(p^k))(1 + \chi_2(p^k))}{k \, p^{ks}} . $$
Her $1 + \chi_i(p^k)$ çarpanı $0$, $1$ ya da $2$'dir. Demek ki bu, $g(n) \ge 0$ olan bir $G(s) = \sum_{n \ge 2} \frac{g(n)}{n^s}$ Dirichlet serisidir. O zaman $F = e^G = \sum_m \frac{G^m}{m!}$'dir. Bütün seriler mutlak yakınsar, dolayısıyla onları çarpıp açabilir ve aynı $n$'li terimleri toplayabiliriz. Bu, $b(n) \ge 0$ verir. $1$ sayısı yalnızca $m = 0$'dan gelir, dolayısıyla $b(1) = 1$'dir.

*Madde 2.* @lem:anzr-two-characters gereğince $\chi_1 \chi_2$ karakteri esas karakter değildir. Demek ki son üç çarpan $\sigma > 0$'da holomorftur ve $\zeta(s)$'nin, rezidüsü $1$ olan basit kutbu vardır. $1$'deki üç değer @thm:anpr-lower-bound gereğince pozitiftir.
:::

Burada hiçbir şey $\chi_1 \chi_2$'nin ilkel olmasını gerektirmez. Örneğin $\chi_{-3} \chi_{-15}$, $45$ modülüne göre bir karakterdir. $3$'ün katlarında $0$'dır, başka yerlerde ise $\chi_5$'tir. @exr:ansg-local-factors, $b(p^k)$ sayılarını Euler çarpımından bulur.

## 1'in solundaki değerler

Sonraki lemma böyle bir çarpımı alttan sınırlar. Katsayıların işaretlerini gösterdiği $2$ noktasının çevresinde açılım yaparız.

::: lemma lem:ansg-disc (1'in solunda bir alt sınır)
$b_n \ge 0$ ve $b_1 \ge 1$ olsun, $f(s) = \sum b_n n^{-s}$, $\sigma > 1$ için yakınsasın ve $\lambda \ge 0$ olsun. $f(s) - \frac{\lambda}{s - 1}$'in, $|s - 2| \le \frac43$ diskini içeren bir bölgeye holomorf bir devamı olduğunu varsayın. $B \ge 1$, bunun $|s - 2| = \frac43$ çemberi üzerindeki mutlak değeri için bir sınır olsun. O zaman $\frac78 \le s < 1$ için şu geçerlidir:
$$ f(s) \ge \frac12 - \frac{\lambda}{1 - s} \, (16 B)^{6(1 - s)} . $$ {#eq:ansg-disc}
:::

::: proof
$|s - 2| < 1$ için $f(s) = \sum_{m \ge 0} a_m (2 - s)^m$ yazarız. $n^{-s}$'nin $m$. türevi $(-\log n)^m n^{-s}$'dir. Buradan şu çıkar:
$$ a_m = \frac{(-1)^m}{m!} f^{(m)}(2) = \frac{1}{m!} \sum_{n = 1}^\infty \frac{b_n \log^m n}{n^2} \ge 0 , \qquad a_0 = f(2) \ge 1 . $$
Üstelik $\frac{\lambda}{s - 1} = \frac{\lambda}{1 - (2 - s)} = \sum_m \lambda (2 - s)^m$'dir. Demek ki $f(s) - \frac{\lambda}{s - 1}$ fonksiyonunun katsayıları $a_m - \lambda$'dır. Serisi $\frac43$ yarıçaplı diskte yakınsar ve Cauchy sınırı gereğince $|a_m - \lambda| \le B \big( \frac34 \big)^m$'dir.

$\frac78 \le s < 1$ olsun, dolayısıyla $1 < 2 - s \le \frac98$'dir. $\frac34 \cdot \frac98 = \frac{27}{32}$ olduğundan $m \ge M$ olan terimler en çok $\frac{32}{5} B \big( \frac{27}{32} \big)^M$ ekler. $m < M$ olan terimlerde $a_0 \ge 1$ dışında bütün $a_m$'leri atarız:
$$ \sum_{m < M} (a_m - \lambda)(2 - s)^m \ge 1 - \lambda \sum_{m < M} (2 - s)^m = 1 - \lambda \, \frac{(2 - s)^M - 1}{1 - s} . $$
Şimdi $\frac{\lambda}{s - 1} = -\frac{\lambda}{1 - s}$'yi ekleriz. Paydaki $-1$ götürülür ve şu elde edilir:
$$ f(s) \ge 1 - \frac{\lambda (2 - s)^M}{1 - s} - \frac{32}{5} B \Big( \frac{27}{32} \Big)^M . $$
$M$, son terimi en çok $\frac12$ yapan en küçük tam sayı olsun. $\frac{1}{\log(32/27)} < 5.9$ olduğundan $M \le 5.9 \log(12.8 B) + 1 < 6 \log(16 B)$'dir. Son olarak $2 - s = 1 + (1 - s) \le e^{1 - s}$'dir, dolayısıyla $(2 - s)^M \le (16 B)^{6(1 - s)}$'dir.
:::

İki fonksiyon için $B$ gerekir. $|s - 2| = \frac43$ çemberi üzerinde $|s - 1| \ge \frac13$ ve $\frac{|s|}{\sigma} \le \frac{3}{\sqrt 5} < 1.342$'dir; bu, orijinden çizilen teğetteki değerdir. Demek ki @eq:anch-l-tail, $\chi \neq \chi_0$ için $|L(s, \chi)| \le 1.342 \, q$ ve $|L(1, \chi)| \le q$ verir. Aynı yolla $|\zeta(s)| \le \frac{1}{|s - 1|} + 1 + \frac{|s|}{\sigma} \le 5.342$'dir. Bu yüzden, $N$ modüllerin çarpımı olmak üzere, $\big| \frac{\lambda}{s - 1} \big| \le 3 N$'dir.

- $q$ modülüne göre gerçek bir $\chi \neq \chi_0$ ile $f(s) = \zeta(s) L(s, \chi)$ için katsayılar @lem:anpr-positive lemmasının $r(n) \ge 0$ sayılarıdır ve $\lambda = L(1, \chi)$'dir. Burada $N = q$'dur ve $B = 16 q$ yeter:
$$ \zeta(s) L(s, \chi) \ge \frac12 - \frac{L(1, \chi)}{1 - s} \, (256 \, q)^{6(1 - s)} . $$ {#eq:ansg-two-below}
- @lem:ansg-four-factors lemmasının 2. maddesindeki dört çarpan için $N = (q_1 q_2)^2$'dir, çünkü çarpımın modülü $q_1 q_2$'dir. Burada $5.342 \cdot 1.342^3 + 3 < 16$'dır. Demek ki $B = 16 N$ yeter:
$$ F(s) \ge \frac12 - \frac{\lambda}{1 - s} \, \big( 256 \, (q_1 q_2)^2 \big)^{6(1 - s)} . $$ {#eq:ansg-four-below}

Sol tarafın $\le 0$ olduğu bir $s \in [\frac78, 1)$ noktasında $\lambda$ rezidüsü küçük olamaz.

## Teorem

::: theorem thm:ansg-siegel (Siegel teoremi)
Her $\varepsilon > 0$ için öyle bir $C(\varepsilon) > 0$ sayısı vardır ki her $q > 1$ ve $q$ modülüne göre her gerçek ilkel $\chi$ karakteri için şu geçerlidir:
$$ L(1, \chi) \ge C(\varepsilon) \, q^{-\varepsilon} . $$ {#eq:ansg-siegel}
:::

::: proof
$\delta = \min\big( \frac{\varepsilon}{24}, \frac18 \big)$ olsun. Tek bir soru soruyoruz: L-fonksiyonunun $[1 - \delta, 1)$ aralığında bir sıfırı olan, modülü $1$'den büyük gerçek ilkel bir karakter var mıdır?

*Durum 1: yoktur.* $\chi$, $q > 1$ modülüne göre gerçek ilkel bir karakter olsun. $L(s, \chi)$ fonksiyonu $[1 - \delta, \infty)$ üzerinde gerçek ve süreklidir, $s > 1$ için pozitiftir ve $1 - \delta \le s \le 1$ için sıfırı yoktur. Demek ki $L(1 - \delta, \chi) > 0$'dır. @eq:anzf-negative gereğince $\zeta(1 - \delta) < 0$'dır. Demek ki @eq:ansg-two-below eşitsizliğinin sol tarafı $s = 1 - \delta$'da negatiftir ve şu elde edilir:
$$ L(1, \chi) \ge \frac{\delta}{2} \, (256 \, q)^{-6 \delta} \ge \frac{\delta}{2} \cdot 256^{-6\delta} \, q^{-\varepsilon} . $$ {#eq:ansg-case-one}

*Durum 2: vardır.* $\chi$ verilmeden önce böyle bir $\chi_1$ karakterini, olabilecek en küçük $q_1$ modülüyle, ve $L(s, \chi_1)$'in bir $\beta_1 \in [1 - \delta, 1)$ sıfırını seçeriz. Bu üç şey yalnızca $\varepsilon$'a bağlıdır.

$\chi \neq \chi_1$, $q > 1$ modülüne göre gerçek ilkel bir karakter olsun. @eq:ansg-four-below eşitsizliğini $\chi_1$ ve $\chi$ için $s = \beta_1$ noktasında kullanırız. Orada $F(\beta_1) = 0$'dır, çünkü $L(\beta_1, \chi_1) = 0$'dır ve öteki çarpanlar sonludur. $1 - \beta_1 \le \delta$ olduğundan şunu elde ederiz:
$$ L(1, \chi_1) \, L(1, \chi) \, L(1, \chi_1 \chi) = \lambda \ge \frac{1 - \beta_1}{2} \, \big( 256 \, (q_1 q)^2 \big)^{-6\delta} . $$
Üstten, $Q$ modülüne göre her $\psi \neq \chi_0$ karakteri için $|L(1, \psi)| \le \log Q + 2$ sınırını kullanırız (@exr:ansg-upper-l-one). Buradan şu çıkar:
$$ L(1, \chi) \ge \frac{1 - \beta_1}{2 \, (\log q_1 + 2)(\log(q_1 q) + 2)} \, (256 \, q_1^2)^{-6\delta} \, q^{-12\delta} . $$ {#eq:ansg-case-two}
Burada $q^{-12\delta} \ge q^{-\varepsilon/2}$'dir. Logaritma az şeye mal olur: $\log(q_1 q) + 2 \le \big( \log q_1 + 2 + \frac2\varepsilon \big) q^{\varepsilon/2}$'dir, çünkü $y = q^{\varepsilon/2}$ için $\log y \le y$'dir. Demek ki $\varepsilon$'a, $q_1$'e ve $\beta_1$'e bağlı, ama $\chi$'ye bağlı olmayan bir $C > 0$ sayısıyla $L(1, \chi) \ge C q^{-\varepsilon}$'dir.

*$\chi_1$ karakterinin kendisi.* $L(1, \chi_1)$ sayısı pozitiftir. $C$ yerine, $C$ ile $L(1, \chi_1) \, q_1^\varepsilon$'un küçük olanını koyarsak @eq:ansg-siegel, $\chi = \chi_1$ için de geçerli olur.
:::

Bu, [[siegel-theorem-l-functions|**L-fonksiyonları üzerine Siegel teoremi**]]dir (Siegel's theorem on L-functions).

::: example ex:ansg-quarter (Dörtte bir için iki durum)
$\varepsilon = \frac14$ olsun, dolayısıyla $\delta = \frac{1}{96}$'dır. Soru, bir $L(s, \chi)$'nin $1 - \frac{1}{96} \le s < 1$ olan bir sıfırı olup olmadığıdır.

Durum 1'de @eq:ansg-case-one eşitsizliği $L(1, \chi) \ge \frac{1}{192} (256 q)^{-1/16} = \frac{1}{192 \sqrt 2} \, q^{-1/16}$'dır. $q = 163$ için bu $0.00268$'dir, gerçek değer ise $0.2461$'dir. Demek ki burada $C\big( \frac14 \big) = \frac{1}{272}$ işe yarardı.

Durum 2'de bir $q_1$ modülü ve bir $\beta_1 \ge 1 - \frac{1}{96}$ sıfırı vardır ve @eq:ansg-case-two şunu söyler:
$$ L(1, \chi) \ge \frac{1 - \beta_1}{2 \sqrt 2 \, (\log q_1 + 2)(\log(q_1 q) + 2)} \cdot \frac{1}{(q_1 q)^{1/8}} . $$
Bu, büyük $q$ için iyi bir sınırdır. Ama $q_1$ ve $\beta_1$ için elimizde sayı yoktur, çünkü böyle hiçbir sıfır bilinmiyor.
:::

::: check chk:ansg-siegel
1. Durum 2'de, dört fonksiyonun çarpımında neden $\chi = \chi_1$ alamayız?
2. İspat en küçük $q_1$ modülünü seçer. Bu gerekli midir?
3. $F(s)$ çarpımında $\zeta(s)$ dışarıda bırakılırsa hangi adım bozulur?
:::
