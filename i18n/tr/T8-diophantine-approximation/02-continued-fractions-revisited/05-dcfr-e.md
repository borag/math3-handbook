---
title: e'nin kesri
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/05-dcfr-e.md
source_hash: "65738f41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T1, **$e$'nin sürekli kesri**ni (continued fraction of e) ispatsız vermişti (@sec:cfr-famous). Bu kısımdaki ispat, bütün cilt boyunca süren bir yöntemi açar: küçük olan ve $1$ ile $e$'nin tam sayı katsayılı bileşimleri olan integraller.

::: theorem thm:dcfr-e ($e$'nin sürekli kesri) {lean="none: Mathlib has no continued fraction of e"}
$e = [2; 1, 2, 1, 1, 4, 1, 1, 6, 1, \dots]$ olur. Bu, $a_0 = 2$ ve $n \geq 1$ için $a_{3n-2} = a_{3n} = 1$, $a_{3n-1} = 2n$ demektir.
:::

## Üç integral ailesi

$p_j/q_j$ teoremdeki kesrin yakınsayanları, $\xi$ de bu kesrin değeri olsun. $\xi = e$ olduğunu henüz bilmiyoruz. $d_j = q_je - p_j$ koyalım. Yakınsayanların yineleme bağıntısı $d_j$ için de geçerlidir. Bu yüzden $j \geq 1$ için $d_j = a_jd_{j-1} + d_{j-2}$ olur; burada $d_{-1} = -1$ ve $d_0 = e - 2$'dir. $n \geq 0$ için şu integralleri ele alalım:
$$ \begin{aligned} A_n &= \int_0^1 \frac{x^n(x-1)^n}{n!}\,e^x\,dx, \\ B_n &= \int_0^1 \frac{x^{n+1}(x-1)^n}{n!}\,e^x\,dx, \\ C_n &= \int_0^1 \frac{x^n(x-1)^{n+1}}{n!}\,e^x\,dx . \end{aligned} $$ {#eq:dcfr-integrals}

İspatın planı dört satırdır.

1. Yardımcı fonksiyonlar, integrali alınan üç fonksiyondur (@fig:dcfr-e-integrals).
2. Kısmi integrasyon yineleme bağıntıları verir ve bunlar $d_j$'lerin yineleme bağıntılarıdır. Bu yüzden her $\pm d_j$ bu integrallerden biridir.
3. İntegraller küçüktür, çünkü $\lvert x(x-1)\rvert \leq \frac14$ eşitsizliği $[0, 1]$ üzerinde geçerlidir ve $n!$ büyüktür.
4. Böylece $q_je - p_j \to 0$ olur ve $e$, yakınsayanlarının limitidir.

::: figure fig:dcfr-e-integrals {fig=t8-dcfr-e-integrals width=0.95}
@eq:dcfr-integrals içindeki, integrali alınan üç fonksiyon, $n = 1$ ve $n = 2$ için. Kesikli çizgiler bunların büyüklüğü için $e/(n!\,4^n)$ sınırını gösterir. İki düşey ölçek birbirinden farklıdır.
:::

::: proof
*Yineleme bağıntıları.* $n \geq 1$ için şunu gösteriyoruz:
$$ A_n = -B_{n-1} - C_{n-1}, \qquad B_n = -2nA_n + C_{n-1}, \qquad C_n = B_n - A_n . $$ {#eq:dcfr-e-recurrences}
Üçüncüsü integrali alınan fonksiyonlar için doğrudur, çünkü $x^n(x-1)^{n+1} = x^{n+1}(x-1)^n - x^n(x-1)^n$ olur. Birincisi için, $\frac{1}{n!}x^n(x-1)^ne^x$ fonksiyonu $0$'da ve $1$'de $0$ değerini alır, bu yüzden türevinin integrali $0$'dır. Türev şudur:
$$ \frac{x^{n-1}(x-1)^n}{(n-1)!}e^x + \frac{x^n(x-1)^{n-1}}{(n-1)!}e^x + \frac{x^n(x-1)^n}{n!}e^x , $$
ve üç parçanın integralleri $C_{n-1}$, $B_{n-1}$ ve $A_n$'dir. İkincisi için aynısını $\frac{1}{n!}x^n(x-1)^{n+1}e^x$ ile yaparız. $x^{n-1}(x-1)^{n+1}/(n-1)!$ içeren birinci parçada $(x-1)^{n+1} = x(x-1)^n - (x-1)^n$ yazalım. Bu parçanın integrali $nA_n - C_{n-1}$ olur. Öbür iki parça $(n+1)A_n$ ve $C_n = B_n - A_n$ verir. Toplam $2nA_n - C_{n-1} + B_n = 0$ olur.

*Karşılaştırma.* İddiamız şudur:
$$ d_{3n-2} = A_n \ (n \geq 1), \qquad d_{3n-1} = -B_n, \qquad d_{3n} = -C_n \ (n \geq 0) . $$ {#eq:dcfr-e-errors}
$n = 0$ için bu geçerlidir, çünkü $B_0 = \int_0^1xe^x\,dx = 1 = -d_{-1}$ ve $C_0 = \int_0^1(x-1)e^x\,dx = 2 - e = -d_0$ olur. $n \geq 1$ olsun ve iddianın $n - 1$ için doğru olduğunu varsayalım. @eq:dcfr-e-recurrences ve teoremdeki kısmi bölümlerle sırasıyla şunları elde ederiz:
$$ \begin{aligned} d_{3n-2} &= d_{3n-3} + d_{3n-4} = -C_{n-1} - B_{n-1} = A_n, \\ d_{3n-1} &= 2n\,d_{3n-2} + d_{3n-3} = 2nA_n - C_{n-1} = -B_n, \\ d_{3n} &= d_{3n-1} + d_{3n-2} = -B_n + A_n = -C_n . \end{aligned} $$

*Limit.* $[0, 1]$ üzerinde $\lvert x(x-1)\rvert \leq \frac14$ ve $e^x \leq e$ olur. Bu yüzden üç integralin her biri mutlak değerce en çok $\frac{e}{n!\,4^n}$ olur ve $d_j \to 0$ elde edilir. $q_j \geq 1$ olduğundan $\lvert e - p_j/q_j\rvert = \lvert d_j\rvert/q_j \to 0$ olur. Demek ki $e = \lim p_j/q_j = \xi$.
:::

$A_1 = e - 3$, $-B_1 = 3e - 8$ ve $-C_1 = 4e - 11$ integralleri $3$, $\frac83$ ve $\frac{11}{4}$ yakınsayanlarına aittir. Büyük bir kısmi bölümden önceki yakınsayanlar en iyileridir. Bunlar $A_n$'ye aittir: $\frac{19}{7}$, $\frac{193}{71}$, $\frac{2721}{1001}$, sırasıyla $n = 2, 3, 4$ için.

## Kesirler e'ye ne kadar yaklaşır

::: corollary cor:dcfr-e-error (Hatanın kesin mertebesi) {lean="none: Mathlib has no continued fraction of e"}
$\ell(q) = \log\log q/\log q$ olsun, burada $q \geq 3$'tür. Öyle bir $c > 0$ sayısı vardır ki $\lvert e - p/q\rvert > c\,\ell(q)/q^2$ eşitsizliği bütün $p$ ve $q \geq 3$ tam sayıları için geçerlidir. $\lvert e - p/q\rvert < c'\ell(q)/q^2$ eşitsizliğinin $c' > \frac12$ ise sonsuz sayıda, $c' < \frac12$ ise sonlu sayıda çözümü vardır.
:::

::: proof
$3m - 2 \leq j \leq 3m$ olsun. Kısmi bölümü $1$ olan bir adım paydayı $1$ ile $2$ arasında bir çarpanla, kısmi bölümü $2i$ olan adım ise $2i$ ile $2i + 1$ arasında bir çarpanla çarpar. Bu yüzden $\log q_j = \log m! + O(m) = m\log m + O(m)$ ve $\log\log q_j = \log m + O(\log\log m)$ olur. Buradan $m\,\ell(q_j) \to 1$ elde edilir.

$j = 3m - 2$ için bir sonraki kısmi bölüm $2m$'dir. @thm:cfr-error gereğince $q_j^2\lvert e - p_j/q_j\rvert$ sayısı $\frac{1}{2m+2}$ ile $\frac{1}{2m}$ arasındadır. Bu yüzden bu sayının $\ell(q_j)$'ye oranı $\frac12$'ye yakınsar. Bu, her $c' > \frac12$ için sonsuz sayıda kesir verir. Öbür $j$'ler için bir sonraki kısmi bölüm $1$'dir ve $q_j^2\lvert e - p_j/q_j\rvert > \frac13$ olur, oysa $\ell(q_j) \to 0$.

Şimdi $c' < \frac12$ ve $\lvert e - p/q\rvert < c'\ell(q)/q^2$ olsun, $p/q$ de en sade biçimde olsun. $\ell(q) \leq e^{-1} < 1$ olduğundan hata $\frac{1}{2q^2}$'den küçüktür. @thm:cfr-legendre-criterion gereğince $p/q$ bir yakınsayandır ve bir önceki paragrafa göre böyle yakınsayanların sayısı sonludur. $s \geq 2$ olmak üzere $p/q = (sp_j)/(sq_j)$ ise $q^2\lvert e - p/q\rvert = s^2q_j^2\lvert e - p_j/q_j\rvert$ olur. $\ell$ fonksiyonu $q \geq 16$ için azalır, bu yüzden büyük $q_j$ için $\ell(sq_j) \leq \ell(q_j)$ olur. Demek ki yine yalnızca sonlu sayıda $j$ mümkündür. Bunların her biri için $s^2q_j^2\lvert e - p_j/q_j\rvert < 1$ koşulu geriye sonlu sayıda $s$ bırakır.

Böylece birinci eşitsizlik, sonlu sayıda istisna dışında, $c = \frac14$ ile geçerlidir. İstisnaların hataları pozitiftir, çünkü $e$ irrasyoneldir. Bu yüzden daha küçük bir $c > 0$ hepsi için işe yarar.
:::

Limit yavaştır. İyi yakınsayanlar için $q^2\lvert e - p/q\rvert/\ell(q)$ değeri $q = 7$ için $0.572$, $q = 71$ için $0.415$ ve $q = 1001$ için $0.395$'tir.

## Padé yaklaşımları

İntegrallerde $e^x$ yerine $e^{zx}$ koyarsak $e^z$'ye yakın rasyonel fonksiyonlar buluruz.

::: definition def:dcfr-pade (Padé yaklaşımı)
$f(z) = \sum_{k \geq 0} c_kz^k$ bir kuvvet serisi ve $m, n \geq 0$ olsun. $f$'nin $(m, n)$ tipinde bir **Padé yaklaşımı** (Padé approximant), polinomların öyle bir $P/Q$ bölümüdür ki $\deg P \leq m$, $\deg Q \leq n$, $Q \neq 0$ olur ve $Q(z)f(z) - P(z)$ kuvvet serisinde $k \leq m + n$ olan hiçbir $z^k$ terimi bulunmaz.
:::

Böyle bir yaklaşım vardır: $k > m$ için koşullar, $Q$'nun $n + 1$ katsayısı için $n$ doğrusal denklemdir. Bunların bir $Q \neq 0$ çözümü vardır ve $P$, $Qf$'nin $z^m$'ye kadar olan parçasıdır. Yaklaşım biriciktir: $P_1/Q_1$ bir başkasıysa $QP_1 - Q_1P = Q_1(Qf - P) - Q(Q_1f - P_1)$ yalnızca $z^{m+n}$'nin üstünde terimler içerir. Ama derecesi en çok $m + n$'dir, bu yüzden $0$'dır.

::: proposition prop:dcfr-pade-exp (Üstel fonksiyonun Padé yaklaşımları) {lean="none: Mathlib has no approximants of Padé"}
$m, n \geq 0$ ve $g(x) = x^n(x-1)^m$ olsun. $N = m + n$ ve şunları koyalım:
$$ Q(z) = \sum_{k=0}^{N}(-1)^kg^{(k)}(1)\,z^{N-k}, \qquad P(z) = \sum_{k=0}^{N}(-1)^kg^{(k)}(0)\,z^{N-k} . $$
O zaman $P/Q$, $e^z$'nin $(m, n)$ tipindeki yaklaşımıdır ve şu geçerlidir:
$$ Q(z)e^z - P(z) = z^{N+1}\int_0^1 g(x)\,e^{zx}\,dx . $$
:::

::: proof
$N + 1$ kez kısmi integrasyon yapalım. $z \neq 0$ için bu, $\int_0^1ge^{zx}\,dx = \sum_{k=0}^{N}(-1)^kz^{-k-1}\bigl(g^{(k)}(1)e^z - g^{(k)}(0)\bigr)$ verir, çünkü $g^{(N+1)} = 0$ olur. $z^{N+1}$ ile çarpalım. $g$ fonksiyonunun $1$'de mertebesi $m$ olan bir sıfırı vardır, bu yüzden $Q$'da yalnızca $k \geq m$ görülür ve $\deg Q \leq N - m = n$ olur. Aynı şekilde $\deg P \leq m$ olur. $k = N$ olan terim $Q(0) = (-1)^NN! \neq 0$'dır. İntegral $z$'nin bir kuvvet serisidir, bu yüzden sağ taraf $z^{N+1}$ ile ya da daha sonra başlar.
:::

$z = 1$ için $A_n$, $B_n$ ve $C_n$ integralleri $(n, n)$, $(n, n+1)$ ve $(n+1, n)$ tiplerine aittir. Demek ki $e$'nin yakınsayanları, $e^z$'nin köşegene yakın yaklaşımlarının $1$'deki değerleridir. Bölüm 10, $\sqrt[3]{2}$ üzerine bir sınır için $(1 - z)^{1/3}$ fonksiyonunun yaklaşımlarını kullanır.

::: check chk:dcfr-e
1. Teoremden yararlanarak $e$'nin $\frac{19}{7}$'ye kadar olan yakınsayanlarını hesaplayın.
2. $e^z$'nin $(1, 1)$ tipindeki Padé yaklaşımını hesaplayın ve $z = 1$ koyun.
3. @thm:dcfr-e için verilen ispat neden $e$'nin irrasyonel olduğunu kullanmaz? Teorem bu konuda ne söyler?
:::
