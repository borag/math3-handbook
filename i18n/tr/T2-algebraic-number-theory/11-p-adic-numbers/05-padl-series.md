---
title: "Kuvvet serileri ve bir denklem"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/05-padl-series.md
source_hash: "5b50f0f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Serilerin yakınsaklığı

::: lemma lem:padl-terms (0'a yakınsayan terimler)
$\mathbb{Q}_p$'deki bir $a_0 + a_1 + a_2 + \cdots$ serisi ancak ve ancak $a_n \to 0$ ise yakınsar. O zaman $\bigl\lvert \sum a_n \bigr\rvert_p \leq \max_n \lvert a_n \rvert_p$ olur. $k, j \geq 0$ için $b_{kj}$ sayıları, $\varepsilon_n \to 0$ ile $\lvert b_{kj} \rvert_p \leq \varepsilon_{\max(k, j)}$ koşulunu sağlıyorsa $\sum_k\sum_j b_{kj} = \sum_j\sum_k b_{kj}$ olur.
:::

::: proof
Seri yakınsarsa kısmi toplamların $a_n$ farkları $0$'a yakınsar. Tersine, $\lvert a_m + \dots + a_n \rvert \leq \max(\lvert a_m \rvert, \dots, \lvert a_n \rvert)$'dir, dolayısıyla kısmi toplamlar bir Cauchy dizisidir. Toplam için sınır aynı biçimde çıkar. Son iddia için: iki çift katlı toplamın da $k, j < n$ üzerinden sonlu toplamdan farkı en çok $\max_{m \geq n}\varepsilon_m$'dir ve bu, $0$'a yakınsar.
:::

::: lean lem:padl-terms
:::

Harmonik seri, bunun gerçek sayılar üzerinde yanlış olduğunu gösterir. Demek ki $a_n \to 0$ olan bir $a_0 + a_1x + a_2x^2 + \cdots$ kuvvet serisi her $x \in \mathbb{Z}_p$ için yakınsar. Düzgün yakınsar, dolayısıyla $\mathbb{Z}_p$ üzerinde sürekli bir fonksiyondur. Kaç sıfırı olabilir? Derecesi $N$ olan bir polinomun en çok $N$ sıfırı vardır. Bir kuvvet serisi için derecenin yerini en büyük katsayılar alır.

::: theorem thm:padl-strassmann (Strassmann) {lean="none: Mathlib does not have the theorem of Strassmann, whose proof needs Weierstrass preparation for power series"}
$a_n \in \mathbb{Q}_p$, $a_n \to 0$ ve $a_n$'lerin hepsi birden $0$ olmamak üzere $f(x) = a_0 + a_1x + a_2x^2 + \cdots$ olsun. $N$, $\lvert a_N \rvert_p = \max_n \lvert a_n \rvert_p$ olan son indis olsun. O zaman $f(x)$'in $\mathbb{Z}_p$'de en çok $N$ sıfırı vardır.
:::

Buna **Strassmann teoremi** (Strassmann's theorem) denir. $a_n \to 0$ olduğundan maksimum vardır ve $N$ sonludur. İspat, polinomlar için olduğu gibi, her $c$ sıfırı için $x - c$'ye böler.

::: proof
$N$ üzerinde tümevarım kullanıyoruz. $N = 0$ ise bütün $n \geq 1$ ve $x \in \mathbb{Z}_p$ için $\lvert a_0 \rvert > \lvert a_nx^n \rvert$'dir. @eq:padl-isosceles gereğince $\lvert f(x) \rvert = \lvert a_0 \rvert \neq 0$ olur, dolayısıyla hiçbir sıfır yoktur.

$N \geq 1$ ve $c \in \mathbb{Z}_p$ bir sıfır olsun. O zaman şu geçerlidir:
$$ f(x) = f(x) - f(c) = \sum_{n \geq 1} a_n(x^n - c^n) = (x - c)\sum_{n \geq 1}\sum_{j = 0}^{n - 1} a_nc^{n - 1 - j}x^j . $$
@lem:padl-terms gereğince önce $n$ üzerinden toplayabiliriz. Demek ki $g(x) = b_0 + b_1x + \cdots$ ile $f(x) = (x - c)g(x)$ olur ve şu geçerlidir:
$$ b_j = a_{j + 1} + a_{j + 2}c + a_{j + 3}c^2 + \cdots . $$ {#eq:padl-quotient}
Dolayısıyla $\lvert b_j \rvert \leq \max_{n > j}\lvert a_n \rvert$ ve $b_j \to 0$'dır. $j = N - 1$ için @eq:padl-quotient eşitliğindeki ilk terim ötekilerin hepsinden büyüktür, dolayısıyla $\lvert b_{N - 1} \rvert = \lvert a_N \rvert$ olur. $j \geq N$ için $\lvert b_j \rvert < \lvert a_N \rvert$ ve $j < N$ için $\lvert b_j \rvert \leq \lvert a_N \rvert$'dir. Demek ki $N - 1$, $g(x)$'in en büyük katsayısının bulunduğu son indistir. Tümevarımla $g(x)$'in en çok $N - 1$ sıfırı vardır ve $f(x)$'in her sıfırı $c$'dir ya da $g(x)$'in bir sıfırıdır.
:::

Demek ki $\mathbb{Z}_p$'de sonsuz sayıda sıfırı olan bir kuvvet serisi $0$'dır.

::: pitfall pit:padl-last-index
“Son” sözcüğü gereklidir. $x - x^2$ için $x$ ve $x^2$'nin katsayılarının mutlak değerleri aynıdır: $1$. Demek ki $N = 2$'dir ve sıfırlar $0$ ve $1$'dir.
:::

## $x^2 + 7 = 2^n$ denklemi

$1, 9, 25, 121$ ve $32\,761 = 181^2$ sayıları karedir ve her biri $2$'nin bir kuvvetinden $7$ eksiktir. Başkaları var mıdır?

::: theorem thm:padl-nagell (Ramanujan ve Nagell) {lean="none: the proof uses the theorem of Strassmann, which Mathlib does not have"}
$x^2 + 7 = 2^n$ denkleminin tam olarak $n = 3, 4, 5, 7, 15$ için, $x$ ve $n$ tam sayı olmak üzere, bir çözümü vardır. Çözümler için $\lvert x \rvert = 1, 3, 5, 11, 181$'dir.
:::

$\mathbb{Q}(\sqrt{-7})$'deki aritmetik, denklemi bir dizi hakkında bir soruya dönüştürür. Sonra $\mathbb{Q}_{11}$ üzerinde bir kuvvet serisi çözümleri sayar.

::: proof
*Parça 1: bir dizi.* $2^n \geq 7$ gerekir, dolayısıyla $n \geq 3$'tür ve $x$ tek sayıdır. $m = n - 2 \geq 1$ ve şunlar olsun:
$$ \alpha = \frac{1 + \sqrt{-7}}{2} , \quad \beta = \frac{1 - \sqrt{-7}}{2} , \quad \alpha + \beta = 1 , \quad \alpha\beta = 2 , \quad \alpha - \beta = \sqrt{-7} . $$ {#eq:padl-alpha}
$z = (x + \sqrt{-7})/2$ ve eşleniği $z'$ olsun. Bunlar $\mathbb{Q}(\sqrt{-7})$'nin $zz' = 2^m = \alpha^m\beta^m$ ve $z - z' = \alpha - \beta$ olan tam sayılarıdır. $z$ ve $z'$'yü bölen bir asal ideal $\sqrt{-7}$'yi ve $2^m$'yi içerir; bunların $7$ ve $2^{2m}$ normları ise aralarında asaldır. Demek ki $z$ ve $z'$ aralarında asaldır. $\alpha$ ve $\beta$ sayılarının normu $2$'dir ve $\alpha + \beta = 1$ olduğundan aralarında asaldırlar. Demek ki $(z)$ ideali $(\alpha)^m$ ya da $(\beta)^m$'dir. Birimler $\pm1$'dir (@sec:qfld-norm-euclidean) ve $z = \pm\alpha^m$ ya da $z = \pm\beta^m$ olur. O zaman $z' = \pm\beta^m$ ya da $\pm\alpha^m$'dir. Her durumda $\alpha^m - \beta^m = \pm(\alpha - \beta)$'dır. Demek ki şu geçerlidir:
$$ u_m = \pm1 , \qquad \text{burada } u_m = \frac{\alpha^m - \beta^m}{\alpha - \beta} . $$ {#eq:padl-um}
$\alpha$ ve $\beta$, $x^2 - x + 2$'nin kökleri olduğundan $u_m$ sayıları $u_0 = 0$, $u_1 = 1$ ve $u_{m + 2} = u_{m + 1} - 2u_m$ eşitliklerini sağlar. Dizi şöyle başlar:
$$ 0, 1, 1, -1, -3, -1, 5, 7, -3, -17, -11, 23, 45, -1, -91, \dots . $$ {#eq:padl-u-list}
$\pm1$'i $m = 1, 2, 3, 5, 13$ için, yani $n = 3, 4, 5, 7, 15$ için görürüz. Başka hiç olmadığını gösteriyoruz.

*Parça 2: $11$ modülünde kalanlar.* $x^2 - x + 2$ polinomunun $11$ modülündeki kökleri $7$ ve $5$'tir ve bunlar farklıdır. @thm:padl-hensel gereğince $\mathbb{Z}_{11}$'de iki kökü vardır. $\alpha \equiv 7$ ve $\beta \equiv 5 \pmod{11}$ ile onlara yine $\alpha$ ve $\beta$ diyoruz. $u_m$'nin formülü onlar için de geçerlidir. Fermat'nın küçük teoremi gereğince, $11$'e bölünen $A$ ve $B$ ile $\alpha^{10} = 1 + A$ ve $\beta^{10} = 1 + B$ olur. Demek ki $11$ modülünde $u_m$ yalnızca $10$ modülünde $m$'ye bağlıdır. $m = 0, \dots, 9$ için $0, 1, 1, -1, -3, -1, 5, 7, -3, 5$'tir. Dolayısıyla $u_m = 1$ için $m \equiv 1, 2 \pmod{10}$, $u_m = -1$ için ise $m \equiv 3, 5 \pmod{10}$ gerekir.

*Parça 3: bir kuvvet serisi.* $r \in \{1, 2, 3, 5\}$ olsun, dolayısıyla $u_r = \pm1$'dir. $m = r + 10s$ için $u_m = u_r$ denklemi, şununla birlikte $f(s) = 0$'dır:
$$ f(s) = \alpha^r(1 + A)^s - \beta^r(1 + B)^s - (\alpha^r - \beta^r) = \sum_{k \geq 1} \binom sk\bigl(\alpha^rA^k - \beta^rB^k\bigr) . $$ {#eq:padl-fs}
Burada $\binom sk = s(s - 1)\cdots(s - k + 1)/k!$, $s$'nin bir polinomudur. T1'deki @thm:cheb-legendre-formula gereğince $k \geq 1$ için $v_{11}(k!) \leq (k - 1)/10$'dur. Demek ki @eq:padl-fs içindeki $k$-inci terimin bütün katsayıları $11^{k - \lfloor (k - 1)/10 \rfloor}$'e bölünür. @lem:padl-terms gereğince toplamı $s$'nin kuvvetlerine göre sıralayabiliriz. Demek ki $f(s) = c_1s + c_2s^2 + \cdots$, $c_n \to 0$ olan bir kuvvet serisidir. $k \geq 2$ olan terimler $11^2$'ye ve $k \geq 3$ olan terimler $11^3$'e bölünür. $A = 11a$ ve $B = 11b$ yazıyor ve şunu elde ediyoruz:
$$ c_1 \equiv 11(\alpha^ra - \beta^rb) \pmod{11^2} , \qquad c_2 \equiv \tfrac{11^2}{2}(\alpha^ra^2 - \beta^rb^2) \pmod{11^3} . $$ {#eq:padl-c}

*Parça 4: sayılar.* $121$ modülünde kökler $\alpha \equiv 106$ ve $\beta \equiv 16$'dır. Bu $\alpha^{10} \equiv 78$ ve $\beta^{10} \equiv 100$ verir, dolayısıyla $a \equiv 7$ ve $b \equiv 9 \pmod{11}$ olur. $r = 1, 2, 3, 5$ için $\alpha^ra - \beta^rb \equiv 7 \cdot 7^r - 9 \cdot 5^r$ sayısı $11$ modülünde $4, 8, 0, 6$'dır.

$r = 1, 2, 5$ için $c_1$ katsayısı $11^2$'ye bölünmez, sonrakilerin hepsi bölünür. Demek ki @thm:padl-strassmann teoreminde $N = 1$'dir ve $s = 0$ biricik sıfırdır. $r = 3$ için $c_1 \equiv 0 \pmod{11^2}$ ve $\alpha^3a^2 - \beta^3b^2 \equiv 2 \cdot 5 - 4 \cdot 4 \equiv 5 \not\equiv 0 \pmod{11}$'dir. Demek ki $c_2$, $11^3$'e bölünmez, sonraki katsayıların hepsi bölünür. Dolayısıyla $N = 2$'dir ve $f(s)$'nin en çok iki sıfırı vardır. Bunlar, $m = 3$ ve $m = 13$ için, $s = 0$ ve $s = 1$'dir.
:::

$u_m$ gibi bir dizi, her kalan sınıfı üzerinde, bir $\mathbb{Q}_p$ üzerinde bir kuvvet serisidir ve Strassmann teoremi onun sıfırlarını sınırlar. @exr:padl-skolem bunu bütün doğrusal indirgeme bağıntılarına taşır.

::: check chk:padl-series
1. $\sum n!$ serisi $\mathbb{Q}_p$'de yakınsar mı? $\mathbb{R}$'de yakınsar mı?
2. @thm:padl-strassmann, $f(x) = 3 + x + 3x^2 + 9x^3 + 27x^4 + \cdots$ için $\mathbb{Z}_3$'te kaç sıfıra izin verir? Bir sıfır var mıdır?
3. $n = 15$ için $x$'i, $z = \pm\alpha^{13}$ ya da $\pm\beta^{13}$'ten @eq:padl-u-list ile bulun. İpucu: $z + z' = x$.
:::
