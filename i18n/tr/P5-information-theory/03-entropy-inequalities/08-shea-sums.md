---
title: Toplamların entropisi
source: content/P5-information-theory/03-entropy-inequalities/08-shea-sums.md
source_hash: "7789fb9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altmodülerliğin üçüncü kullanımı toplama hakkındadır. $X$ ve $Y$, değerleri değişmeli bir grupta olan bağımsız değişkenler olsun; grup örneğin tam sayılar ya da her yerde 2 modülüne göre toplama ile bit kelimeleri olabilir. $H(X + Y)$ ne kadar büyüktür ve $H(X - Y)$ ne kadar büyüktür?

İki sınır hemen görülür. Fark, çiftin bir fonksiyonudur, bu yüzden $H(X - Y) \le H(X) + H(Y)$ olur. Ayrıca $Y = y$ biliniyorsa $X - Y$'nin entropisi $X$'inkiyle aynıdır, çünkü $X$, $Y$'den bağımsızdır. Dolayısıyla
$$ H(X - Y) \ge H(X - Y \mid Y) = H(X) , $$ {#eq:shea-sum-below}
ve aynı biçimde $H(X - Y) \ge H(Y)$ olur. Burada $H(X \pm Y)$ ancak değerler toplamanın saygı gösterdiği bir yapıya sahipse, örneğin bir alt grup ya da eşit adımlı bir liste oluşturuyorsa, alt sınıra yakındır.

::: example ex:shea-intervals (Aralıklar)
$X$ ve $Y$, $\{0, 1, 2, 3\}$ üzerinde düzgün dağılımlı ve bağımsız olsun. Fark, $-3, \ldots, 3$ değerlerini $\frac1{16}, \frac2{16}, \frac3{16}, \frac4{16}, \frac3{16}, \frac2{16}, \frac1{16}$ olasılıklarıyla alır. Dolayısıyla $H(X - Y) = 2.656$ olur ve bu, 2 ile 4 sınırları arasındadır. $X$ ve $Y$, $\{0, 1, 10, 100\}$ üzerinde düzgün dağılımlıysa, iki farklı değerin bütün farkları birbirinden farklıdır ve $H(X - Y) = 3.5$ olur.
:::

Üç değişken için, @fig:shea-ruzsa içindeki gibi, üçgen biçiminde bir eşitsizlik vardır.

::: theorem thm:shea-ruzsa (Farkların entropisi) {lean="none: not in Mathlib"}
$X$, $Y$ ve $Z$, değerleri değişmeli bir grupta olan, her biri sonlu sayıda değer alan bağımsız değişkenler olsun. O zaman
$$ H(X - Z) + H(Y) \le H(X - Y) + H(Y - Z) . $$ {#eq:shea-ruzsa}
:::

::: figure fig:shea-ruzsa {fig=p5-shea-ruzsa width=0.8}
Üç bağımsız değişken ve farkları; dağılımlar $\{0, 1, 2, 3\}$, $\{0, \ldots, 7\}$ ve $\{0, 1, 2, 3\}$ üzerinde düzgündür. Üstteki iki farkın toplamı $X - Z$'dir. $X - Z$'nin entropisi ile $Y$'nin entropisinin toplamı, üstteki iki entropinin toplamından büyük değildir: $2.656 + 3 \le 3.328 + 3.328$.
:::

İspat altmodülerliği şu biçimde kullanır. Bir $W$ değişkeni hem $U$'nun bir fonksiyonu hem de $V$'nin bir fonksiyonu ise
$$ H(U) + H(V) \ge H(U, V) + H(W) . $$ {#eq:shea-common-part}
Bunu görmek için @thm:shea-submodular içindeki madde 2'yi $U, V, W$ değişkenlerine ve $(U, W)$ ile $(V, W)$'ye karşılık gelen kümelere uygulayın. Birleşim $(U, V, W)$, kesişim $W$ olur. $W$ hem $U$ ile hem $V$ ile belirlendiğinden onu $(U, W)$, $(V, W)$ ve $(U, V, W)$'nin dışında bırakabiliriz.

::: proof
$U = (X - Y, \, Y - Z)$, $V = (X, Z)$ ve $W = X - Z$ olsun. $W$ değişkeni $U$'nun iki bileşeninin toplamıdır ve $V$'nin iki bileşeninin farkıdır. Bu yüzden @eq:shea-common-part uygulanabilir. Terimlerini hesaplayalım.

- Alt toplamsallık $H(U) \le H(X - Y) + H(Y - Z)$ verir.
- $X$ ve $Z$ bağımsızdır, bu yüzden $H(V) = H(X) + H(Z)$ olur.
- $(U, V)$ çifti ile $(X, Y, Z)$ üçlüsü birbirini belirler, çünkü $Y = X - (X - Y)$. Üç değişken bağımsızdır, bu yüzden $H(U, V) = H(X) + H(Y) + H(Z)$ olur.

O zaman @eq:shea-common-part bize $H(X - Y) + H(Y - Z) + H(X) + H(Z) \ge H(X) + H(Y) + H(Z) + H(X - Z)$ der. Sonlu $H(X) + H(Z)$ sayısını çıkarın.
:::

## Dağılımlar için bir uzaklık

::: definition def:shea-ruzsa-distance (Entropik Ruzsa uzaklığı) {lean="none: not in Mathlib"}
$X$ ve $Y$, değişmeli bir grupta sonlu sayıda değer alan değişkenler olsun. $X'$, $X$'in dağılımına ve $Y'$, $Y$'nin dağılımına sahip olacak biçimde bağımsız $X'$ ve $Y'$ değişkenlerini alın. $X$ ile $Y$'nin **entropik Ruzsa uzaklığı** (entropic Ruzsa distance) şudur:
$$ d(X, Y) = H(X' - Y') - \tfrac12 H(X) - \tfrac12 H(Y) . $$ {#eq:shea-ruzsa-distance}
:::

Bu sayı yalnızca iki dağılıma bağlıdır, $X$ ile $Y$'nin bir ortak dağılımına bağlı değildir. $\{0, 1, 2, 3\}$ üzerindeki iki düzgün dağılım için $2.656 - 2 = 0.656$'dır. Demek ki bir dağılımın kendisine uzaklığı pozitif olabilir. Ayrıca iki farklı dağılımın, örneğin iki sabitin, uzaklığı $0$ olabilir. Demek ki $d$ bir metrik değildir. Ama simetriktir, hiçbir zaman negatif değildir ve üçgen eşitsizliğini sağlar.

::: proposition prop:shea-ruzsa-distance (Uzaklığın kuralları) {lean="none: not in Mathlib"}
$X, Y, Z$ değişmeli bir grupta sonlu sayıda değer alsın.

1. $d(X, Y) = d(Y, X) \ge \frac12 |H(X) - H(Y)| \ge 0$.
2. $d(X, Z) \le d(X, Y) + d(Y, Z)$.
3. $d(X, X) = 0$ ancak ve ancak $X$, sonlu bir alt grubun bir yan kümesi üzerinde düzgün dağılımlı ise geçerlidir.
:::

::: proof
$X, Y, Z$'nin bağımsız olduğunu varsayabiliriz, çünkü $d$ yalnızca tek tek dağılımlara bağlıdır.

*Madde 1.* $Y - X = -(X - Y)$'dir ve işaret değişikliği entropiyi korur. @eq:shea-sum-below ile ardından gelen sınırlar, $H(X - Y)$'nin en az $H(X)$ ile $H(Y)$'nin büyüğü kadar olduğunu söyler. Toplamlarının yarısını çıkarın: geriye $|H(X) - H(Y)|$'nin yarısı kalır.

*Madde 2.* @eq:shea-ruzsa eşitsizliğinin iki tarafından $\frac12 H(X) + H(Y) + \frac12 H(Z)$ çıkarın.

*Madde 3.* $X'$ ve $X''$ bağımsız olsun ve dağılımları $X$'in $p$ dağılımı olsun. $p$, sonlu bir $K$ alt grubu için $g + K$ üzerinde düzgünse, $X''$'nün her değeri için $X' - X''$ farkı $K$ üzerinde düzgün dağılır. Dolayısıyla $H(X' - X'') = \log |K| = H(X)$ ve $d(X, X) = 0$ olur.

Tersine, $d(X, X) = 0$ olsun. O zaman @eq:shea-sum-below içinde eşitlik geçerlidir: $H(X' - X'') = H(X' - X'' \mid X'')$. @thm:entr-conditioning içindeki madde 1 gereğince $X' - X''$, $X''$'den bağımsızdır. $X'' = y$ ise fark, $s$ değerini $p(s + y)$ olasılıkla alır. Dolayısıyla bütün $s$'ler ve $p$'nin $S$ desteğindeki bütün $y, y'$ için $p(s + y) = p(s + y')$ olur. $K$, gruptaki her $x$ için $p(x + k) = p(x)$ olan bütün $k$'lerin kümesi olsun. $K$ bir alt gruptur: 0'ı içerir ve $k$ ile $l$'yi içeriyorsa $k + l$ ile $-k$'yi de içerir. Bütün $y, y' \in S$ için $y - y' \in K$ olduğunu göstermiş olduk. Bir $y \in S$ sabitleyin. O zaman $S \subseteq y + K$ olur. $K$'nin tanımı gereğince $p$ dağılımı $y + K$ üzerinde sabit $p(y) > 0$ değerini alır. Toplam 1'dir, bu yüzden $y + K$ sonludur ve $p$ onun üzerindeki düzgün dağılımdır.
:::

Kümeler için Ruzsa'nın daha eski eşitsizliği vardır. $A$, $B$ ve $C$, değişmeli bir grupta boş olmayan sonlu kümeler ve $A - B$, bütün $a - b$ farklarının kümesi olsun. O zaman
$$ |A - C| \, |B| \le |A - B| \, |B - C| . $$ {#eq:shea-ruzsa-sets}
Bir entropinin yerine $\log |A|$ konunca bu, @eq:shea-ruzsa gibi görünür, ama hiçbiri ötekinin özel durumu değildir. $X$ ve $Z$, $A$ ve $C$ üzerinde düzgün dağılımlıysa $X - Z$ genel olarak $A - C$ üzerinde düzgün dağılımlı değildir. Kümeler için ispat da kısadır. Her $s \in A - C$ için $a_s - c_s = s$ olan bir $a_s \in A$, $c_s \in C$ çifti seçin. $(s, b)$'yi $(a_s - b, \, b - c_s)$'ye gönderin. İki bileşenin toplamı $s$'dir. Demek ki görüntü önce $s$'yi, sonra $a_s$'yi, sonra da $b$'yi belirler. $(A - C) \times B$'den $(A - B) \times (B - C)$'ye giden dönüşüm birebirdir.

## Marton sanısı

Yukarıdaki madde 3 gereğince $d(X, X)$ yalnızca yan kümeler için 0'dır. Ya $d(X, X)$ küçükse? $\mathbb{F}_2^n$'nin, yani 2 modülüne göre toplama ile $n$ bitlik kelimelerin alt kümeleri için bir sanı, kümenin yan kümelere yakın olması gerektiğini ve kaybın yalnızca bir kuvvet olduğunu söyler. Bunu Katalin Marton önerdi. Timothy Gowers, Ben Green, Freddie Manners ve Terence Tao entropiyle ispatladı.

::: theorem thm:shea-marton (İki eleman üzerinde Marton sanısı, yalnızca ifade) {lean="none: not in Mathlib"}
$A \subseteq \mathbb{F}_2^n$ boş olmasın, $K \ge 1$ bir gerçek sayı ve $|A + A| \le K |A|$ olsun. O zaman $\mathbb{F}_2^n$'nin en çok $|A|$ elemanlı bir alt grubu vardır ki bu alt grubun en çok $2 K^{12}$ yan kümesi $A$'yı örter.
:::

Teorem [@gowers2025, Teorem 1.2] içindedir. İspat kümelerle değil, rastgele değişkenlerle çalışır. $\mathbb{F}_2^n$'de değer alan bütün $X$ ve $Y$ için, $H$ üzerindeki düzgün dağılım $U_H$ olmak üzere, $d(X, U_H) + d(Y, U_H) \le 11 \, d(X, Y)$ koşulunu sağlayan bir $H$ alt grubunun var olduğunu gösterir. Argüman, toplamsal kombinatorik cildi olan D8'e aittir. Araçları arasında @thm:shea-ruzsa ve altmodülerlikten çıkan başka eşitsizlikler vardır.

::: check chk:shea-sums
1. $X$, 8 modülüne göre sayılar grubunda $\{0, 4\}$ üzerinde düzgün dağılımlı olsun. $d(X, X)$'i bulun. Tam sayılar grubunda bu nedir?
2. $Y$ sabitse $d(X, Y)$'yi bulun.
3. @thm:shea-ruzsa teoreminin ispatında hangi adım, $Y$'nin $(X, Z)$ çiftinden bağımsız olduğunu kullanır?
:::
