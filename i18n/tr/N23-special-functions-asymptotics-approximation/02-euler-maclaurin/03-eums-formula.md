---
title: Formül
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/03-eums-formula.md
source_hash: "f78260db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

Bir $[k - 1, k]$ aralığı üzerinde, $x = k$ dışında $\tilde B_1(x)$ olan $x - k + \frac12$ fonksiyonuyla kısmi integrasyon yaparız. Sınır terimleri, $f$'nin iki uçtaki değerleridir ve her birinin ağırlığı $\frac12$'dir. Sonraki bütün adımlar $\tilde B_2, \tilde B_3, \dots$ ile kısmi integrasyonlardır.

::: theorem thm:eums-euler-maclaurin (Euler-Maclaurin toplama formülü) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$a < b$ tam sayılar ve $m \ge 1$ olsun; $f \colon [a, b] \to \mathbb{C}$'nin $m$ sürekli türevi olsun. O zaman
$$ \sum_{k=a+1}^{b} f(k) = \int_a^b f(x) \, dx + \sum_{j=1}^{m} \frac{(-1)^j B_j}{j!} \Big( f^{(j-1)}(b) - f^{(j-1)}(a) \Big) + \frac{(-1)^{m+1}}{m!} \int_a^b \tilde B_m(x) f^{(m)}(x) \, dx . $$ {#eq:eums-euler-maclaurin}
:::

::: proof
$m = 1$ durumunu iki tam sayı arasındaki her aralık üzerinde ispatlarız. Sonra $[a, b]$ üzerinde bir kısmi integrasyonla $m$'den $m + 1$'e geçeriz.

*$m = 1$ durumu.* $a < k \le b$ olsun. Kısmi integrasyon şunu verir:
$$ \int_{k-1}^{k} \Big( x - k + \frac12 \Big) f'(x) \, dx = \frac{f(k) + f(k - 1)}{2} - \int_{k-1}^{k} f(x) \, dx . $$
Parantez içindeki çarpan $k - 1 \le x < k$ için $\tilde B_1(x)$'tir ve yalnızca bir $x = k$ noktası integrali değiştirmez. $\frac{f(k) + f(k-1)}{2} = f(k) - \frac{f(k) - f(k-1)}{2}$ yardımıyla $f(k)$'yi çeker ve $k = a + 1, \dots, b$ üzerinden toplarız:
$$ \sum_{k=a+1}^{b} f(k) = \int_a^b f(x) \, dx + \frac{f(b) - f(a)}{2} + \int_a^b \tilde B_1(x) f'(x) \, dx . $$
$(-1)^1 B_1 = \frac12$ olduğundan bu, $m = 1$ için formüldür.

*$m$'den $m + 1$'e.* $f$'nin $m + 1$ sürekli türevi olsun ve formül $m$ için geçerli olsun. $m + 1 \ge 2$ olduğundan $\frac{1}{m+1} \tilde B_{m+1}$ fonksiyonu süreklidir. @eq:eums-periodic-derivative gereğince türevi, tam sayılar dışında, $\tilde B_m$'dir. Demek ki her $[k - 1, k]$ üzerinde kısmi integrasyon yapabiliriz ve $(a, b)$ içindeki tam sayılardaki sınır terimleri birbirini götürür:
$$ \int_a^b \tilde B_m f^{(m)} \, dx = \frac{B_{m+1}}{m + 1} \Big( f^{(m)}(b) - f^{(m)}(a) \Big) - \frac{1}{m + 1} \int_a^b \tilde B_{m+1} f^{(m+1)} \, dx . $$
Her tam sayıda $\tilde B_{m+1}$'in değerinin $B_{m+1}$ olduğunu kullandık. $\frac{(-1)^{m+1}}{m!}$ ile çarptıktan sonra birinci parça $j = m + 1$ terimidir, ikinci parça yeni kalandır.
:::

Bir toplamın yerine @eq:eums-euler-maclaurin eşitliğinin sağ tarafını koyan yönteme **Euler-Maclaurin toplama formülü** (Euler-Maclaurin summation) denir. $(-1)^j$ çarpanı yalnızca $j = 1$ için önemlidir, çünkü $j$'nin tek olduğu öteki $B_j$'ler 0'dır. İki tarafa $f(a)$ ekler ve çift bir $2m$ mertebesi alırsak formül en sık kullandığımız biçimi alır:
$$ \sum_{k=a}^{b} f(k) = \int_a^b f(x) \, dx + \frac{f(a) + f(b)}{2} + \sum_{j=1}^{m} T_j - \frac{1}{(2m)!} \int_a^b \tilde B_{2m}(x) f^{(2m)}(x) \, dx , $$ {#eq:eums-even-form}
burada *düzeltmeler* şunlardır:
$$ T_j = \frac{B_{2j}}{(2j)!} \Big( f^{(2j-1)}(b) - f^{(2j-1)}(a) \Big) . $$ {#eq:eums-correction}

::: example ex:eums-exponential (Düzeltmelerin yakınsadığı bir durum)
$0 < |c| < 2\pi$ ile $f(x) = e^{cx}$ ve $a = 0$ olsun. $f^{(j-1)}$ türevi $c^{j-1} e^{cx}$'tir. Demek ki @eq:eums-euler-maclaurin içindeki integralin ve bütün düzeltmelerin toplamı şudur:
$$ (e^{cb} - 1) \Big( \frac1c + \sum_{j=1}^{\infty} \frac{(-1)^j B_j}{j!} c^{j-1} \Big) = \frac{e^{cb} - 1}{c} \cdot \frac{-c}{e^{-c} - 1} = \frac{e^c (e^{cb} - 1)}{e^c - 1} , $$
Burada @eq:laur-bernoulli eşitliğini $t = -c$'de kullandık. Sonuç, $e^c + e^{2c} + \dots + e^{bc}$, yani geometrik serinin toplamıdır. Kalan, $m \to \infty$ iken 0'a yakınsar. Gerçek $c > 2\pi$ için düzeltmeler 0'a yakınsamaz ve serinin toplamı yoktur.

Bu örnek, sayıların neden $\frac{t}{e^t - 1}$ serisinin sayıları olmak zorunda olduğunu gösterir. Bu biçimde olan ve $e^{cx}$ fonksiyonları için doğru olan bir formülün başka seçeneği yoktur.
:::

Çoğu zaman düğümler tam sayı değildir. $[a, b]$ herhangi bir aralık, $n \ge 1$ ve $h = \frac{b - a}{n}$ olsun. $f$'nin yamuk toplamı şudur:
$$ Q_n(f) = h \Big( \frac{f(a)}{2} + f(a + h) + \dots + f(b - h) + \frac{f(b)}{2} \Big) . $$
@eq:eums-even-form eşitliğini $[0, n]$ üzerinde $g(u) = f(a + hu)$'ya uygular ve $h$ ile çarparız. $g^{(j)} = h^j f^{(j)}$ olduğundan, $a$ ve $b$ uçları için @eq:eums-correction içindeki $T_j$ ile şunu elde ederiz:
$$ Q_n(f) = \int_a^b f \, dx + \sum_{j=1}^{m} h^{2j} \, T_j - \frac{h^{2m}}{(2m)!} \int_a^b \tilde B_{2m} \Big( \frac{x - a}{h} \Big) f^{(2m)}(x) \, dx . $$ {#eq:eums-step}
Demek ki [[trapezoidal-rule]] için hatanın, $h$ adımının çift kuvvetleriyle bir açılımı vardır. N1'deki ekstrapolasyonun her turda iki mertebe kazanmasının nedeni budur.

## Hatanın büyüklüğü ve işareti

$2m + 2$ türevi olan $f$ için $T_m$ düzeltmesinden sonraki hata gerekir. $m = 0$ için hiçbir düzeltme yoktur, yalnızca integral ve uç değerlerin yarısı kullanılır. Şu olsun:
$$ E_m = \sum_{k=a}^{b} f(k) - \int_a^b f(x) \, dx - \frac{f(a) + f(b)}{2} - \sum_{j=1}^{m} T_j , \qquad m \ge 0 . $$ {#eq:eums-error}
*Dışarıda bırakılan ilk terim* $T_{m+1}$'dir.

::: corollary cor:eums-remainder (Kalan) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$a < b$ tam sayılar ve $m \ge 0$ olsun; $f \colon [a, b] \to \mathbb{C}$'nin $2m + 2$ sürekli türevi olsun. O zaman
$$ E_m = \frac{1}{(2m + 2)!} \int_a^b \big( B_{2m+2} - \tilde B_{2m+2}(x) \big) f^{(2m+2)}(x) \, dx , $$ {#eq:eums-remainder}
ve
$$ |E_m| \le \frac{2 |B_{2m+2}|}{(2m + 2)!} \int_a^b |f^{(2m+2)}(x)| \, dx \le \frac{8}{(2\pi)^{2m+2}} \int_a^b |f^{(2m+2)}(x)| \, dx . $$ {#eq:eums-remainder-bound}
:::

::: proof
@eq:eums-even-form eşitliğini $m$ yerine $m + 1$ ile kullanın. Eşitlik, $E_m$'nin $T_{m+1}$ eksi $\tilde B_{2m+2} f^{(2m+2)} / (2m + 2)!$'in integrali olduğunu söyler. $f^{(2m+1)}$'in $b$ ile $a$'daki farkı $f^{(2m+2)}$'nin integralidir, dolayısıyla $T_{m+1} = \frac{B_{2m+2}}{(2m + 2)!} \int_a^b f^{(2m+2)} \, dx$'tir. Bu, @eq:eums-remainder eşitliğini ispatlar. Sınır, $\zeta(2m + 2) < 2$ olmak üzere, @eq:eums-bernoulli-size içinden çıkar.
:::

$m = 1$ ve $h$ adımı için kalan $\frac{h^4}{24} \int_a^b (B_4 - \tilde B_4) f^{(4)} \, dx$'tir. @exr:eums-b4 alıştırmasına göre $B_4 - B_4(x) = -x^2 (1 - x)^2$'dir ve bu, $[0, 1]$ üzerinde mutlak değerce en çok $\frac1{16}$'dır. Demek ki hata en çok $\frac{(b - a) h^4}{384} \max |f^{(4)}|$'tür. Bu, @prop:num-trapezoid-expansion önermesindeki $\frac{1}{288}$'li sınırdan biraz daha iyidir. Ama N1'de $f^{(4)}$'ün sürekli olması gerekmiyordu.

$B_{2m+2} - \tilde B_{2m+2}$ fonksiyonu, @lem:eums-sign gereğince, işaret değiştirmez. $f^{(2m+2)}$ de işaret değiştirmezse @eq:eums-remainder içinde sadeleşme olmaz ve hatanın işareti hakkında bir sonuç elde ederiz.

::: theorem thm:eums-sign-of-error (Hatanın işareti) {lean="none: Mathlib has no Euler-Maclaurin formula with a remainder of order m"}
$a < b$ tam sayılar, $m \ge 0$ ve $f \colon [a, b] \to \mathbb{R}$ olsun.

1. $f$'nin $2m + 2$ sürekli türevi olsun ve $[a, b]$ üzerinde $f^{(2m+2)} \ge 0$ veya $[a, b]$ üzerinde $f^{(2m+2)} \le 0$ olsun. O zaman $E_m T_{m+1} \ge 0$ ve $|E_m| \le 2 |T_{m+1}|$'dir. Demek ki hata 0'dır veya dışarıda bırakılan ilk terimin işaretini taşır.
2. $f$'nin $2m + 4$ sürekli türevi olsun. $f^{(2m+2)}$ ve $f^{(2m+4)}$'ün ikisi de $[a, b]$ üzerinde $\ge 0$ veya ikisi de $[a, b]$ üzerinde $\le 0$ olsun. O zaman bir $0 \le \theta \le 1$ sayısıyla $E_m = \theta \, T_{m+1}$'dir. Demek ki hata, iki uç da içeride olmak üzere, 0 ile dışarıda bırakılan ilk terim arasındadır.
:::

::: proof
*Madde 1.* $f^{(2m+2)} \ge 0$ olsun. Öteki durum $-f$ ile çıkar. $m + 1$ için @lem:eums-sign, $(-1)^m (B_{2m+2} - \tilde B_{2m+2}) \ge 0$ ve $(-1)^m B_{2m+2} > 0$ olduğunu söyler. Demek ki $(-1)^m E_m$ ile
$$ (-1)^m T_{m+1} = \frac{(-1)^m B_{2m+2}}{(2m + 2)!} \int_a^b f^{(2m+2)}(x) \, dx $$
sayılarının ikisi de $\ge 0$'dır. @eq:eums-bernoulli-size gereğince $|B_{2m+2} - \tilde B_{2m+2}| \le 2 |B_{2m+2}|$'dir. Bu, $|E_m| \le 2 |T_{m+1}|$ verir.

*Madde 2.* Birinci maddeyi $m$ ve $m + 1$ için kullanırız. İlk adım gereğince $(-1)^m T_{m+1}$ ve $(-1)^{m+1} T_{m+2}$'nin işaretleri aynıdır veya bunlardan biri 0'dır. Demek ki $T_{m+1} T_{m+2} \le 0$'dır. @eq:eums-error tanımı $E_m = T_{m+1} + E_{m+1}$ verir. $E_{m+1}$ sayısı 0'dır veya $T_{m+2}$'nin işaretini taşır; $T_{m+2} = 0$ ise 0'dır. Bu yüzden $E_{m+1} T_{m+1} \le 0$'dır ve
$$ 0 \le E_m T_{m+1} = T_{m+1}^2 + E_{m+1} T_{m+1} \le T_{m+1}^2 . $$
$T_{m+1} \ne 0$ ise $T_{m+1}^2$'ye böler ve $\theta = E_m / T_{m+1} \in [0, 1]$ elde ederiz. $T_{m+1} = 0$ ise 1. madde gereğince $E_m = 0$'dır ve her $\theta$ uygundur.
:::

İkinci madde birçok fonksiyona uygulanır. $s > 0$ ile $f(x) = x^{-s}$ için ve $f(x) = e^{-x}$ için çift mertebeli bütün türevler $(0, \infty)$ üzerinde pozitiftir. $f(x) = \ln x$ için bunların hepsi negatiftir. Böyle fonksiyonlar için düzeltmelerin kısmi toplamları sırayla alt ve üst sınırlardır. Bu, @ex:eums-basel tablosundaki işaretleri açıklar.

::: pitfall pit:eums-sign (Bırakılan terim her zaman bir sınır değildir)
İşaret üzerindeki koşul olmadan dışarıda bırakılan ilk terim bir şey söylemez. $f(x) = \cos 2\pi x$ ve $a = 0$ alın. Tek mertebeli bütün türevler tam sayılarda 0'dır, dolayısıyla her düzeltme 0'dır. İntegral de 0'dır. Ama $f(0) + \dots + f(b)$ toplamı $b + 1$, uç değerlerin yarısı 1'dir ve hata her $m$ için $b$'dir. Bu fonksiyonun çift mertebeli türevleri işaret değiştirir.
:::

::: check chk:eums-formula
1. $f(x) = x$ ve $m = 2$ için @eq:eums-euler-maclaurin eşitliğini yazın. $a = 0$ ve $b = 3$ için kontrol edin.
2. $f(x) = 1/x$, $a = 1$ ve $b = 2$ olsun. $E_0$ ve $T_1$'i hesaplayın ve $\theta$'yı bulun.
3. $f(x) = x^4$ için hatanın bütün $a < b$'ler için 0 olması kaç düzeltme gerektirir?
:::
