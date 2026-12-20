---
title: Sıçramalar ve Cantor fonksiyonu
source: content/N3-real-analysis/12-bounded-variation/03-bv-jumps.md
source_hash: "72875dd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artan bir fonksiyon iki biçimde artabilir: tek tek noktalardaki sıçramalarla ve sürekli olarak. Bu kısım iki parçayı birbirinden ayırır. Sonra Cantor fonksiyonunu kurar: bu fonksiyon hiç sıçramadan $0$'dan $1$'e artar, ama yalnızca Cantor kümesi üzerinde artar.

## Artan bir fonksiyonun sıçramaları

$f$, $[a, b]$ üzerinde artan olsun. @prop:cont-monotone-one-sided gereğince $f$'nin her $c$ noktasında $f(c^-)$ ve $f(c^+)$ tek yönlü limitleri vardır ve $f(c^-) \le f(c) \le f(c^+)$ olur. $f(a^-) = f(a)$ ve $f(b^+) = f(b)$ olarak tanımlarız. $f$'nin $c$ noktasındaki sıçraması şudur:
$$ \sigma(c) = f(c^+) - f(c^-) \ge 0 , $$
ve $f$, $c$ noktasında ancak ve ancak $\sigma(c) = 0$ olduğunda süreklidir. Farklı noktalardaki sıçramalar üst üste binemez: toplam artışın içine sığarlar.

::: lemma lem:bv-jump-sum (Sıçramalar artışın içine sığar)
$f$, $[a, b]$ üzerinde artan olsun, $a \le x < y \le b$ olsun ve $x < c_1 < \dots < c_k < y$ olsun. O zaman
$$ \big( f(x^+) - f(x) \big) + \sum_{j = 1}^{k} \sigma(c_j) + \big( f(y) - f(y^-) \big) \le f(y) - f(x) . $$
:::

::: proof
$x < w_0 < u_1 < c_1 < w_1 < u_2 < c_2 < \dots < c_k < w_k < u_{k+1} < y$ olacak biçimde noktalar seçelim. $f$ artan olduğu için $f(x^+) - f(x) \le f(w_0) - f(x)$, $\sigma(c_j) \le f(w_j) - f(u_j)$ ve $f(y) - f(y^-) \le f(y) - f(u_{k+1})$ olur. $[x, w_0]$, $[u_j, w_j]$ ve $[u_{k+1}, y]$ aralıkları üst üste binmez, bu yüzden $f$'nin bu aralıklardaki artışlarının toplamı en çok $f(y) - f(x)$ olur.
:::

$x = a$ ve $y = b$ ile lemma, her $m$ için $\sigma(c) \ge 1/m$ olan en çok $m (f(b) - f(a))$ nokta bulunduğunu gösterir. Yani süreksizlik noktaları sayılabilirdir; N1 bunu @prop:monotone-discontinuities-countable ile ispatlamıştı. Bütün sıçramaların toplamı da en çok $f(b) - f(a)$ olur.

::: definition def:bv-jump-function (Sıçrama fonksiyonu)
$f$, $[a, b]$ üzerinde artan olsun. $f$'nin **sıçrama fonksiyonu** (jump function) şudur:
$$ J(x) = \sum_{a \le c < x} \sigma(c) + \big( f(x) - f(x^-) \big) \qquad (a \le x \le b) , $$ {#eq:bv-jump-function}
burada toplam, $\sigma(c) > 0$ olan sayılabilir çoklukta $c < x$ üzerinden alınır.
:::

Toplamın terimleri negatif değildir ve lemma gereğince kısmi toplamları en çok $f(b) - f(a)$ olduğundan toplam yakınsar. $J$ fonksiyonu, $f$'nin $x$'in solundaki sıçramalarını ve $x$ noktasındaki sıçramanın $f$'nin şimdiye kadar yapmış olduğu kısmını toplar.

::: theorem thm:bv-jumps (Sıçramalar ve sürekli kısım)
$f$, $[a, b]$ üzerinde artan olsun ve sıçrama fonksiyonu $J$ olsun. O zaman $J$ artandır; $g = f - J$ fonksiyonu da artan ve süreklidir. Yani her artan fonksiyon, sıçrama fonksiyonu ile sürekli artan bir fonksiyonun toplamıdır.
:::

::: proof
$a \le x < y \le b$ olsun. @eq:bv-jump-function gereğince şu eşitlik geçerlidir:
$$ J(y) - J(x) = \big( f(x^+) - f(x) \big) + \sum_{x < c < y} \sigma(c) + \big( f(y) - f(y^-) \big) . $$
Böylece $J(y) \ge J(x)$ olur ve @lem:bv-jump-sum toplamın sonlu kısımlarına uygulanınca $J(y) - J(x) \le f(y) - f(x)$ çıkar. Bu, $g(y) \ge g(x)$ verir. Aynı formül şu üst sınırı da verir:
$$ 0 \le g(y) - g(x) \le f(y) - f(x) - \big( f(x^+) - f(x) \big) - \big( f(y) - f(y^-) \big) = f(y^-) - f(x^+) . $$
$y$, $x$'e azalarak yaklaşırken sağ taraf $f(x^+) - f(x^+) = 0$ değerine yakınsar, bu yüzden $g$, $x$ noktasında sağdan süreklidir. $x$, $y$'ye artarak yaklaşırken sağ taraf $f(y^-) - f(y^-) = 0$ değerine yakınsar, bu yüzden $g$, $y$ noktasında soldan süreklidir.
:::

@thm:bv-jordan sayesinde aynı sonuç her $f \in BV[a, b]$ için de geçerlidir: $f$, iki sıçrama fonksiyonunun farkı ile sınırlı değişimli sürekli bir fonksiyonun toplamıdır.

::: example ex:bv-jumps (Biriken sıçramalar)
$[0, 1]$ üzerinde $f(x) = x/2 + \sum 2^{-n}$ olsun. Toplam, $1/n \le x$ olan $n \ge 2$ değerleri üzerinden alınır. $f$, her $1/n$ noktasında $2^{-n}$ kadar sıçrar ve başka her yerde süreklidir; $0$ noktasında da süreklidir, çünkü $0$'ın sağındaki sıçramalar küçülür. Sıçramaların toplamı $\frac12$ eder, yani $f(1) = 1$ olur. Sıçrama fonksiyonu bu toplamdır, sürekli kısmı ise $g(x) = x/2$'dir (@fig:bv-jumps).
:::

::: figure fig:bv-jumps {fig=n3-bv-jumps width=0.8}
@ex:bv-jumps içindeki artan $f$ fonksiyonu, $[0, 1]$ üzerinde $\frac1n$ noktalarında $2^{-n}$ büyüklüğünde sıçramalarla ve sürekli kısmı $g(x) = x/2$ (kesikli çizgi). Dolu nokta sıçramadaki değeri, boş nokta sol limiti gösterir. Sıçramalar $0$'a doğru sıkışır ve $f$ orada süreklidir.
:::

## Cantor fonksiyonu

@def:cpt-cantor-set içindeki Cantor kümesi, @eq:cpt-cantor-step içindeki $C_n$ kümelerinin kesişimidir. Yapım sırasında çıkarılan her aralıkta sabit olan ve $0$'dan $1$'e artan bir $c$ fonksiyonu arıyoruz. Orta üçte birlik aralıkta $\frac12$ değerini almalı, dıştaki üçte birlik parçaların her birinde ise kendini yarı yükseklikte kopyalamalıdır. Bu bir sabit nokta denklemidir. Şu küme üzerinde
$$ F = \{ g \in C[0, 1] : g(0) = 0, \ g(1) = 1 \} $$
şu dönüşümü tanımlayın:
$$ (Tg)(x) = \begin{cases} \frac12 g(3x) & 0 \le x \le \frac13 , \\ \frac12 & \frac13 \le x \le \frac23 , \\ \frac12 + \frac12 g(3x - 2) & \frac23 \le x \le 1 . \end{cases} $$ {#eq:bv-cantor-equation}
$x = \frac13$ ve $x = \frac23$ noktalarında durumlar uyuşur, çünkü $g(1) = 1$ ve $g(0) = 0$'dır. Böylece $Tg$ süreklidir ve $T$, $F$'yi $F$'ye götürür.

::: proposition prop:bv-cantor-function (Cantor fonksiyonu)
$Tc = c$ olan tek bir $c \in F$ vardır. Bu fonksiyonun özellikleri şunlardır.

1. $c$ fonksiyonu artan ve süreklidir; $c(0) = 0$ ve $c(1) = 1$'dir.
2. Her $n$ için $[0, 1] \setminus C_n$ kümesinin her aralığında sabittir.
3. $a_k \in \{0, 2\}$ basamaklarıyla $x = \sum_{k \ge 1} a_k 3^{-k}$ için $c(x) = \sum_{k \ge 1} (a_k / 2) \, 2^{-k}$ olur. Yani $c$, Cantor kümesini $[0, 1]$ üzerine götürür.
:::

::: proof
$g, h \in F$ için @eq:bv-cantor-equation içindeki her durum $|Tg(x) - Th(x)| \le \frac12 \lVert g - h \rVert_\infty$ verir, bu yüzden $T$, $\frac12$ sabitli bir büzülme dönüşümüdür. $F$ kümesi, tam $C[0, 1]$ uzayında kapalıdır (@cor:cmpl-continuous-functions), bu yüzden @thm:cmap-banach tek bir $c$ sabit noktası verir. $F$ içindeki artan fonksiyonlar kapalı bir küme oluşturur ve $T$ bu kümeyi kendi içine götürür. Gerçekten de $Tg$, ilk üçte birlik aralıkta $0$'dan $\frac12$'ye artar, $\frac12$'de sabit kalır ve son üçte birlik aralıkta $\frac12$'den $1$'e artar. $g_0(x) = x$ fonksiyonunun $T^k g_0$ yinelemeleri bu kümede kalır ve $c$'ye yakınsar, bu yüzden $c$ artandır. Bu, 1. maddeyi ispatlar.

Madde 2 için $[0, 1] \setminus C_1 = (\frac13, \frac23)$ olur ve orada $c = \frac12$'dir. @eq:cpt-cantor-step gereğince $[0, 1] \setminus C_{n+1}$ kümesinin $(\frac13, \frac23)$ dışındaki her aralığı, $[0, 1] \setminus C_n$ kümesinin bir $I$ aralığı için $\frac13 I$ ya da $\frac23 + \frac13 I$ biçimindedir. $\frac13 I$ üzerinde $c(x) = \frac12 c(3x)$ ve $3x \in I$ olur; bu, tümevarım varsayımı gereğince sabittir. Aynısı $\frac23 + \frac13 I$ üzerinde de geçerlidir.

Madde 3 için $x = \sum a_k 3^{-k}$ olsun, basamaklar $\{0, 2\}$ içinde olsun ve $x_m = \sum_{k \ge 1} a_{m+k} 3^{-k}$, basamakları $m$ basamak kaydırılmış sayı olsun. $a_1 = 0$ ise $x \le \frac13$ ve $c(x) = \frac12 c(x_1)$ olur. $a_1 = 2$ ise $x \ge \frac23$ ve $c(x) = \frac12 + \frac12 c(x_1)$ olur. Her iki durumda da $c(x) = \frac{a_1}{2} \cdot \frac12 + \frac12 c(x_1)$ olur ve $m$ adım sonunda şu eşitlik çıkar:
$$ c(x) = \sum_{k = 1}^{m} \frac{a_k}{2} \, 2^{-k} + 2^{-m} c(x_m) . $$
$0 \le c(x_m) \le 1$ olduğundan son terim $0$'a yakınsar. $[0, 1]$ içindeki her sayının $\sum b_k 2^{-k}$ biçiminde bir ikilik yazılışı vardır ve $a_k = 2 b_k$ basamakları, $c(x) = \sum b_k 2^{-k}$ olan bir Cantor kümesi noktası verir.
:::

$c$ fonksiyonuna **Cantor fonksiyonu** (Cantor function) denir (@fig:bv-cantor-function). $0$'dan $1$'e artar, bu yüzden $V_0^1(c) = 1$ olur; hiç sıçraması yoktur, bu yüzden sıçrama fonksiyonu $0$'dır. Türevi çıkarılan her aralıkta $0$'dır ve çıkarılan aralıkların toplam uzunluğu $\sum_{n \ge 0} 2^n / 3^{n+1} = 1$ eder. Yani hiçbir aralık içermeyen ve uzunluğu $0$ olan bir kümenin dışında $c' = 0$ olur, ama $c$ sabit değildir. Analizin temel teoremindeki $c(x) = \int_0^x c'(t) \, dt$ formülü $c$ için bozulur. Bölüm 13, “uzunluğu $0$” sözlerini kesin hâle getirir.

::: figure fig:bv-cantor-function {fig=n3-bv-cantor-function width=0.75}
$[0, 1]$ üzerinde Cantor fonksiyonu $c$: $[\frac13, \frac23]$ üzerinde değeri $\frac12$, sonraki iki çıkarılan aralıkta değerleri $\frac14$ ve $\frac34$ ve böyle sürer. Dördüncü aşamanın Cantor kümesi $C_4$ eksenin altında çizilmiştir. Fonksiyon yalnızca Cantor kümesi üzerinde yükselir.
:::

::: check chk:bv-jumps
1. $[0, 3]$ üzerinde $f(x) = \lfloor x \rfloor + x$ fonksiyonunun sıçramalarını ve sıçrama fonksiyonunu bulun.
2. Cantor fonksiyonu için $c(\frac14)$ değerini hesaplayın. İpucu: $\frac14 = \sum_{k \ge 1} 2 \cdot 3^{-2k}$.
3. $x \in [0, 1]$ için $c(1 - x) = 1 - c(x)$ olduğunu gösterin.
:::
