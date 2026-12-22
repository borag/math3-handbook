---
title: Çözümler
source: content/A2-advanced-linear-algebra/01-vector-spaces/solutions.md
source_hash: "5028f0a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fld-fields
1. $5 + 4 = 9 = 2$, $5 \cdot 4 = 20 = 6$, $-3 = 4$ ve $3^{-1} = 5$, çünkü $3 \cdot 5 = 15 = 1$.
2. @eq:fld-inverse-sqrt2 gereğince $1/(1 + \sqrt{2}) = -1 + \sqrt{2}$ ve $1/(3 - 2\sqrt{2}) = (3 + 2\sqrt{2})/(9 - 8) = 3 + 2\sqrt{2}$.
3. $\mathbb{Z}/6\mathbb{Z}$ içinde $2 \cdot 3 = 6 = 0$ olduğundan, @thm:fld-fp-field ispatına göre 2 elemanının tersi yoktur. Tersinir elemanlar 6 ile aralarında asal olanlardır, yani 1 ve 5; ayrıca $5 \cdot 5 = 25 = 1$.
:::

::: answer chk:fld-spaces
1. $t(1, 3)$ katları $(0, 0)$, $(1, 3)$, $(2, 1)$, $(3, 4)$, $(4, 2)$ noktalarıdır. $\mathbb{F}_5^2$ düzleminde orijinden geçen $5 + 1 = 6$ doğru vardır.
2. $x^3 - x$ ya da $x^3 + 2x$: 0, 1, 2 noktalarındaki değerleri $0$, $0$ ve $8 - 2 = 6 = 0$'dır.
3. Determinant $-2$'dir. Rank, $\mathbb{Q}$ üzerinde ve $-2 = 1 \neq 0$ olan $\mathbb{F}_3$ üzerinde 2'dir. $\mathbb{F}_2$ üzerinde matris $\begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}$ olur ve rankı 1'dir.
:::

::: answer chk:fld-families
1. Aile bağımlıdır, çünkü $v_1 - v_3 = 0$. $\{v_1, v_2, v_3\}$ kümesi $\{(1, 0), (0, 1)\}$ kümesidir ve bu küme bağımsızdır.
2. $p_k = 1 + x + \dots + x^k$ olsun. O zaman $1 = p_0$ ve $x^k = p_k - p_{k - 1}$ olur, yani $p_k$ polinomları $F[x]$'i gerer. Sonlu destekli bir $\sum c_k p_k$ bileşiminde $K$, $c_K \neq 0$ olan en büyük indis olsun. O zaman $x^K$'nin katsayısı $c_K$'dir, bu yüzden bileşim sıfır değildir.
3. Hayır. $e_k$'lerin sonlu bir bileşimi belli bir yerden sonra sıfırdır ve bu dizi öyle değildir.
:::

::: answer chk:fld-zorn
1. Birincisi bir zincirdir, çünkü $\{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$. İkincisi değildir, çünkü $\{1\}$ ve $\{2\}$ kümelerinden hiçbiri öbürünü içermez.
2. Örneğin $(1, 1, 0)$, $(0, 1, 0)$, $(0, 0, 1)$: bunlar gerer, çünkü $(1, 0, 0) = (1, 1, 0) - (0, 1, 0)$ ve $\mathbb{R}^3$'ü geren üç vektör bir taban oluşturur.
3. İspat, zincirin verilen sonlu bir kümeyi içeren bir üyesine ihtiyaç duyar. $\{(1, 0)\}$ ve $\{(2, 0)\}$ kümeleri bağımsızdır ama birleşimleri bağımlıdır.
:::

::: answer chk:fld-dimension
1. $\dim_{\mathbb{R}} \mathbb{C}^3 = 6$ ve @thm:fld-tower gereğince $\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2 = 2 \cdot 2 = 4$.
2. $(8 - 1)/(2 - 1) = 7$ doğru ve $\binom{3}{2}_2 = (7 \cdot 6)/(3 \cdot 2) = 7$ düzlem.
3. Evet. Bu küme, @prop:card-product-countable gereğince sayılabilir olan $\mathbb{Q} \times \mathbb{Q}$ kümesinin görüntüsüdür.
:::

::: answer chk:fld-hom
1. $3 \cdot 4 = 12$ ve $\dim \mathcal{P}_2 = 3$ olduğundan $3 \cdot 3 = 9$.
2. $E_{11} + 2E_{12} - E_{22} + 3E_{23}$.
3. Hayır. Doğrusal bir $T$ için $T(1, 1) = T(1, 0) + T(0, 1) = 7$ olur.
:::

::: answer chk:fld-change-of-field
1. Taban $(1, 0)$, $(i, 0)$, $(0, 1)$, $(0, i)$. $(1 + i, 2) = 1 \cdot (1, 0) + 1 \cdot (i, 0) + 2 \cdot (0, 1) + 0 \cdot (0, i)$ olduğundan koordinatlar $(1, 1, 2, 0)$'dır.
2. $a + bi$ ile çarpmanın matrisi $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$'dir, yani burada $\begin{bmatrix} 2 & 3 \\ -3 & 2 \end{bmatrix}$.
3. Hayır. 4 elemanlı $K$, 8 elemanlı $F$ içinde olsaydı, $F$ bir $d$ boyutu için $K$ üzerinde bir uzay olurdu ve $4^d = 8$ eleman içerirdi. Hiçbir $d$ tam sayısı bunu sağlamaz.
:::

## Alıştırmalar

::: solution exr:fld-arithmetic
1. $3 + 4 = 2$, $3 \cdot 4 = 2$, $3 - 4 = -1 = 4$ ve $2^{-1} = 3$. $3x + 4 = 1$ denkleminden $3x = -3 = 2$ bulunur, yani $x = 2 \cdot 3^{-1} = 2 \cdot 2 = 4$. Kontrol: $12 + 4 = 16 = 1$.
2. $1^{-1} = 1$, $2^{-1} = 4$, $3^{-1} = 5$, $4^{-1} = 2$, $5^{-1} = 3$, $6^{-1} = 6$.
3. $2^6 = 64 = 9 \cdot 7 + 1 = 1$ ve $3^6 = 729 = 104 \cdot 7 + 1 = 1$; Fermat'nın küçük teoremi (@thm:fermat-little) de bunu söyler.
:::

::: solution exr:fld-solve-f5
1. Satır 1'i satır 2 ve satır 3'ten çıkarın: $y + 2z = 1$ ve $2y + 3z = 2$. Birincinin 2 katını ikinciden çıkarın: $-z = 0$. Yani $z = 0$, $y = 1$ ve $x = -y - z = -1 = 4$. Çözüm $(4, 1, 0)$'dır.
2. İkinci denklem $x = -2y = y$ verir. Birinci denklem de $z = 1 - 2y = 1 + y$ verir. $y$ serbest olduğundan 3 çözüm vardır: $(0, 0, 1)$, $(1, 1, 2)$ ve $(2, 2, 0)$.
3. Birinci denklemin 2 katından ikinciyi çıkarınca $5y = -1$ bulunur. $\mathbb{Q}$ üzerinde $y = -\frac15$ ve $x = \frac45$. $\mathbb{F}_5$ üzerinde denklem $0 = -1$ olur, yani çözüm yoktur. $\mathbb{F}_7$ üzerinde $5^{-1} = 3$, dolayısıyla $y = -3 = 4$ ve $2x = 1 - 12 = 3$, yani $x = 3 \cdot 4 = 12 = 5$. $(5, 4)$ çözümü, $(\frac45, -\frac15)$ çözümünün 7 modülünde indirgenmiş hâlidir.
:::

::: solution exr:fld-plane-design
1. Bir doğru, $v \neq 0$ olmak üzere $p + \operatorname{span}(v)$ biçimindedir. $t \mapsto p + tv$ dönüşümü birebirdir, çünkü $tv = sv$ eşitliği $(t - s)v = 0$ ve $t = s$ verir. Yani doğrunun $q$ noktası vardır.
2. $P$ noktasından geçen bir doğru $P + \operatorname{span}(v)$ biçimindedir, çünkü $P$'yi içeren bir $p + \operatorname{span}(v)$ doğrusu $P + \operatorname{span}(v)$'ye eşittir. Yani $P$'den geçen doğrular, orijinden geçen $q + 1$ doğruyla eşleşir.
3. $q = 3$ için $\binom{9}{2} = 36$ nokta ikilisi vardır. Her biri $\binom{3}{2} = 3$ ikili içeren 12 doğru vardır, yani $12 \cdot 3 = 36$; her ikili tek bir doğru üzerinde olduğunda böyle olmalıdır.
:::

::: solution exr:fld-euclid-inverses
1. Kalanlar $101, 17, 16, 1, 0$ ve bölümler $5, 1, 16$'dır. Katsayılar $s = 0, 1, -5, 6$'dır, yani ters 6'dır. Kontrol: $17 \cdot 6 = 102 = 101 + 1$.
2. $7 \cdot 9 = 63 = 2 \cdot 31 + 1$ olduğundan $7^{-1} = 9$.
3. Başlangıçta $r_0 = n \equiv 0 \cdot a$ ve $r_1 = a = 1 \cdot a$. $r_0 \equiv s_0a$ ve $r_1 \equiv s_1a$ ise $r_0 - qr_1 \equiv (s_0 - qs_1)a$ olur; bu, yeni ikili için bağıntıdır.
:::

::: solution exr:fld-dim-hom
1. $\dim \mathcal{P}_3 = 4$, dolayısıyla $\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3) = 2 \cdot 4 = 8$. $\dim \mathbb{R}^{2 \times 2} = 4$, dolayısıyla $\dim \operatorname{End}(\mathbb{R}^{2 \times 2}) = 16$.
2. $\mathbb{F}_2$ üzerindeki her $3 \times 2$ matris için bir dönüşüm vardır: $2^6 = 64$.
3. İki sütunu bağımsız olduğunda operatör tersinirdir. İlk sütun, sıfırdan farklı 3 vektörden herhangi biridir, ikinci sütun ise ilk sütunun germesinin dışındaki herhangi bir vektördür, yani $4 - 2 = 2$ seçenek. Böylece 16 operatörden 6'sı tersinirdir. $\mathbb{F}_q$ üzerinde aynı sayım $(q^2 - 1)(q^2 - q)$ verir.
:::

::: solution exr:fld-q-sqrt2-field
1. $\dfrac{1}{3 + \sqrt{2}} = \dfrac{3 - \sqrt{2}}{9 - 2} = \dfrac37 - \dfrac17\sqrt{2}$.
2. İki sayı, tanım gereği $\mathbb{Q}(\sqrt{2})$'yi gerer. $b \neq 0$ iken $a + b\sqrt{2} = 0$ olsaydı $\sqrt{2} = -a/b$ rasyonel olurdu. Yani $b = 0$ ve sonra $a = 0$.
3. Rasyonel $a$, $b$ için $c^2 = a + bc$ olsun. $c$ ile çarpın: $2 = ac + bc^2 = ac + b(a + bc) = ab + (a + b^2)c$. $a + b^2 \neq 0$ ise $c = (2 - ab)/(a + b^2)$ rasyonel olurdu, bu yanlıştır. Yani $a = -b^2$ ve $ab = 2$; bunlar $b^3 = -2$ ve $b = -c$ verir, bu da yine irrasyoneldir. Dolayısıyla $c^2$, $a + bc$ biçiminde değildir ve $c$'nin ürettiği cisim $1$, $c$, $c^2$ tabanını gerektirir.
:::

::: solution exr:fld-rank-mod-p
1. $\det A = 1(50 - 48) - 2(40 - 42) + 3(32 - 35) = 2 + 4 - 9 = -3$, yani $\mathbb{Q}$ üzerinde rank 3'tür.
2. Rank yalnızca $p$, $\det A = -3$'ü böldüğünde düşer, yani yalnızca $p = 3$ için. 3 modülünde satırlar $(1, 2, 0)$, $(1, 2, 0)$ ve $(1, 2, 1)$'dir. İlk ikisi eşittir, birinci ve üçüncü bağımsızdır, yani rank 2'dir.
3. $\mathbb{F}_p$ üzerinde rank $s$ olsun. O zaman bazı $s$ satır $p$ modülünde $s$ bağımsız satıra indirgenir ve bunların $s \times n$ matrisinin, $p$ modülünde determinantı sıfırdan farklı bir $s \times s$ alt matrisi vardır. Bu determinant $p$'nin katı olmayan bir tam sayıdır, dolayısıyla sıfır değildir. Yani bu $s$ satır $\mathbb{Q}$ üzerinde de bağımsızdır ve $\mathbb{Q}$ üzerindeki rank en az $s$'dir.
:::

::: solution exr:fld-gaussian-binomial
1. $q^n - q^i = q^i(q^{n - i} - 1)$ ve $q^k - q^i = q^i(q^{k - i} - 1)$ yazın. $q^i$ kuvvetleri sadeleşir ve $[m]! = (q - 1)(q^2 - 1) \cdots (q^m - 1)$ ile,
$$ \binom{n}{k}_q = \frac{(q^n - 1) \cdots (q^{n - k + 1} - 1)}{(q^k - 1) \cdots (q - 1)} = \frac{[n]!}{[k]!\,[n - k]!} , $$
bu ifade $k$ ile $n - k$ yer değiştirdiğinde değişmez.
2. $\mathbb{F}_q^{n - 1}$'in bir kopyası olan $H$'nin içindeki alt uzayların sayısı $\binom{n - 1}{k}_q$'dur. $W \not\subseteq H$ ise $W$ üzerindeki $x \mapsto x_n$ dönüşümü $\mathbb{F}_q$ üzerine örtendir, dolayısıyla rank-sıfırlık teoremiyle $U = W \cap H$ alt uzayının boyutu $k - 1$'dir. $H$ içinde böyle bir $U$ seçin. $W \cap H = U$ olan $k$ boyutlu bir $W$, $H$'nin dışındaki bir $v$ için $U + \operatorname{span}(v)$ biçimindedir. Böyle $q^n - q^{n - 1}$ tane $v$ vardır ve her $W$ bunlardan $q^k - q^{k - 1}$ tanesini içerir; bunlar $W$'nin $U$ dışındaki vektörleridir. Yani her $U$, böyle $q^{n - 1}(q - 1)/(q^{k - 1}(q - 1)) = q^{n - k}$ tane $W$ içinde yer alır ve toplam $\binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$ olur.
3. $1 + 7 + 7 + 1 = 16$.
:::

::: solution exr:fld-r-over-q
1. @ex:fld-tower-sqrt2-sqrt3 gereğince $1$, $\sqrt{2}$, $\sqrt{3}$, $\sqrt{6}$, bir cismin $\mathbb{Q}$ üzerindeki tabanıdır. Bağımsız bir ailenin bir parçası bağımsızdır.
2. Rasyonel $a$, $b$ için $a\ln 2 + b\ln 3 = 0$ olsun. $a$, $b$ tam sayı olsun diye ortak bir paydayla çarpın. O zaman $2^a3^b = 1$ olur ve tek türlü çarpanlara ayırma $a = b = 0$ verir.
3. $c_p$ katsayıları tam sayı olmak üzere $\sum c_p \ln p = 0$ sonlu bileşimi $\prod p^{c_p} = 1$ verir, dolayısıyla tek türlü çarpanlara ayırmayla bütün $c_p = 0$ olur. Sonsuz sayıda asal vardır, yani $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde sonsuz bir bağımsız ailesi vardır. Değişim lemması gereğince hiçbir sonlu liste onu germez.
:::

::: solution exr:fld-four-elements
1. $b = a + 1$ yazın. Karakteristik 2'de $a \cdot a = a + 1 = b$, $a \cdot b = a^2 + a = 1$ ve $b \cdot b = a^2 + 2a + 1 = a^2 + 1 = a$. $1 \cdot x = x$ ve $0 \cdot x = 0$ ile birlikte tablonun tamamı budur ve tersler $1^{-1} = 1$, $a^{-1} = b$, $b^{-1} = a$'dır. Diğer kurallar geçerlidir, çünkü bu, $a^2$ yerine $a + 1$ konulmuş, $a$ değişkenli polinomların çarpımıdır (A4 Halkalar).
2. $\mathbb{Z}/4\mathbb{Z}$ içinde $2 \cdot 2 = 0$ olduğundan 2'nin tersi yoktur (@thm:fld-fp-field).
3. $2^m$ elemanlı bir cismin $\mathbb{F}_2$ üzerindeki derecesi, @prop:fld-finite-field-size ispatına göre $m$'dir. $[L : \mathbb{F}_2] = 3$ ve $[K : \mathbb{F}_2] = 2$ iken $K \subseteq L$ olsaydı, kule yasası $3 = [L : K] \cdot 2$ verirdi. Aynı biçimde $4 = [L : K] \cdot 3$ da olanaksızdır.
:::

::: solution exr:fld-complements
1. $(u_j)_{j \in J}$, $U$'nun bir tabanı olsun. @thm:fld-basis-exists gereğince bu taban, $V$'nin $(u_j)_{j \in J} \cup (w_k)_{k \in K}$ tabanına genişletilebilir. $W$, $w_k$'lerin germesi olsun. O zaman bütün taban $U + W$ içinde olduğundan $U + W = V$ olur. $v$, $U \cap W$ içindeyse $v = \sum a_ju_j = \sum b_kw_k$ olur ve bütün tabanın bağımsızlığı bütün $a_j = b_k = 0$ verir, yani $v = 0$.
2. $U$ dışında orijinden geçen her doğru $U$ ile yalnızca 0'da kesişir ve $U$ ile birlikte $\mathbb{R}^2$'yi gerer. Böyle sonsuz sayıda doğru vardır.
3. $\mathbb{F}_2^2$'nin 3 doğrusu vardır, yani bir doğrunun 2 tümleyeni vardır. $\mathbb{F}_q^2$'nin $q + 1$ doğrusu vardır, yani bir doğrunun $q$ tümleyeni vardır.
:::

::: solution exr:fld-hamel-cauchy
1. $f(0) = f(0 + 0) = 2f(0)$, dolayısıyla $f(0) = 0$ ve sonra $f(-x) = -f(x)$. Tümevarımla, $n \ge 0$ tam sayıları için $f(nx) = nf(x)$ olur ve negatiflerle birlikte bütün $n$ tam sayıları için de geçerlidir. $q = n/m$ için $mf(qx) = f(mqx) = f(nx) = nf(x)$, yani $f(qx) = qf(x)$.
2. Madde 1 gereğince rasyonel $q$ için $f(q) = qf(1) = cq$. Her gerçek $x$, rasyonellerin bir $q_k$ dizisinin limitidir ve süreklilik $f(x) = \lim f(q_k) = \lim cq_k = cx$ verir.
3. Bir $\mathbb{Q}$-doğrusal dönüşüm toplamsaldır. Değerleri rasyoneldir, çünkü $f(x)$, $x$'in $h_1$'e karşılık gelen koordinatıdır. $f$ sürekli olsaydı, madde 2 $f(x) = f(1)x = x$ verirdi ve $f(\sqrt{2}) = \sqrt{2}$ rasyonel olmazdı.
4. $f$, $x_0$'da sürekliyse, her $y$ için $f(x) - f(y) = f(x - y + x_0) - f(x_0)$ olur ve bu, $x \to y$ iken 0'a yakınsar. Yani $f$ her yerde süreklidir ve madde 3 bunu dışlar.
:::

::: solution exr:fld-dehn
1. Rasyonel $a$, $b$ için $a\pi + b\theta = 0$ ve $b \neq 0$ olsaydı, $\theta = -(a/b)\pi$, yani $\pi$'nin rasyonel bir katı olurdu, bu yanlıştır. Yani $b = 0$ ve sonra $a = 0$. @thm:fld-basis-exists gereğince $\{\pi, \theta\}$, $\mathbb{R}$'nin $\mathbb{Q}$ üzerindeki bir tabanına genişletilebilir. @thm:fld-free-on-basis gereğince, $f(\pi) = 0$, $f(\theta) = 1$ olan ve diğer taban vektörlerinde $f = 0$ olan bir $\mathbb{Q}$-doğrusal $f$ vardır. Değerleri rasyoneldir.
2. Bir küpün 12 iki yüzlü açısının hepsi $\pi/2$'dir ve $f(\pi/2) = \frac12 f(\pi) = 0$. Yani her küp için $D_f = 0$.
3. Düzgün dörtyüzlünün uzunluğu 1 olan 6 ayrıtı vardır ve hepsinin açısı $\theta$'dır, dolayısıyla $D_f = 6f(\theta) = 6$. $6 \neq 0$ olduğundan, dörtyüzlünün çokyüzlü parçalara kesilmesiyle bir küp oluşturulamaz.
:::

::: solution exr:fld-count-subspaces-f2
İki fonksiyon aynı sonucu verir. $k = 0, \dots, n$ boyutlu alt uzayların sayıları şöyledir:

| $n$ | boyuta göre | toplam |
| --- | --- | --- |
| 1 | 1, 1 | 2 |
| 2 | 1, 3, 1 | 5 |
| 3 | 1, 7, 7, 1 | 16 |
| 4 | 1, 15, 35, 15, 1 | 67 |
| 5 | 1, 31, 155, 155, 31, 1 | 374 |
| 6 | 1, 63, 651, 1395, 651, 63, 1 | 2825 |

Kaba kuvvet yöntemi $2^{nk}$ listeyi dolaşır, dolayısıyla $k = n/2$ için süresi $2^{n^2/2}$ gibi büyür. $n = 6$ ve $k = 3$ için bu $2^{18}$ listedir, birkaç saniye sürer. $n = 8$ ve $k = 4$ için $2^{32}$ olurdu, bu çok fazladır. Formül her $n$ için $k$ adım alır.
:::

::: solution exr:fld-lean-zmod5
Her önerme sonlu sayıda elemanla ilgilidir, bu yüzden `decide` onu hesaplayarak kontrol eder.

```lean
import Mathlib

example : (3 : ZMod 5) * 2 = 1 := by decide
example : (3 : ZMod 5) + 4 = 2 := by decide
example : ∀ a : ZMod 5, a ≠ 0 → ∃ b : ZMod 5, a * b = 1 := by decide
example : ¬ ∀ a : ZMod 4, a ≠ 0 → ∃ b : ZMod 4, a * b = 1 := by decide
example : ∀ a : ZMod 5, a ^ 5 = a := by decide
```

Üçüncü satır 4 elemanı ve her biri için $b$'nin 5 adayını kontrol eder. `ZMod 4` içinde 2'nin tersi yoktur, çünkü $2b$ ya 0 ya da 2'dir. Son satır, $p = 5$ için Fermat'nın küçük teoremidir.
:::
