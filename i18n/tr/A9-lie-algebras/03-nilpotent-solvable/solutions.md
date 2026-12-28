---
title: "Çözümler"
source: content/A9-lie-algebras/03-nilpotent-solvable/solutions.md
source_hash: "7271af72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nsol-opening
1. $a = E_{11} + E_{23}$ ve $b = E_{12} + E_{33}$ için $ab = E_{12} + E_{23}$ ve $ba = E_{13}$'tür. Demek ki $[a, b] = E_{12} - E_{13} + E_{23}$'tür ve köşegeni $0$'dır.
2. $[N_1, N_2] \subseteq N_3 = kE_{14}$ ve $[E_{12}, E_{24}] = E_{14}$'tür. Demek ki $[N_1, N_2] = kE_{14}$'tür, tabanı $E_{14}$'tür.
3. Evet. $b \in \mathfrak{b}_3$ için $bE_{13} = b_{11}E_{13}$ ve $E_{13}b = b_{33}E_{13}$'tür, dolayısıyla $[b, E_{13}] = (b_{11} - b_{33})E_{13}$ olur.
:::

::: answer chk:nsol-solvable
1. $kx$ doğrusu bir ideal değildir, çünkü $[y, x] = -y \notin kx$'tir. $ky$ doğrusu bir idealdir, çünkü $[x, y] = y$ ve $[y, y] = 0$'dır.
2. 1\. madde, çünkü bir ideal bir alt cebirdir.
3. İki cebir de çözülebilirdir, dolayısıyla $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$ ve $\operatorname{Rad} \mathfrak{n}_3 = \mathfrak{n}_3$'tür.
:::

::: answer chk:nsol-nilpotent
1. $L^1 = ky$'dir ve $[x, y] = y$ olduğundan $L^2 = [L, ky] = ky$'dir. Seri $ky$'de kalır, dolayısıyla $L$ nilpotent değildir.
2. Karakteristik $2$ değilken hayır. O zaman $[E_{11} - E_{22}, E_{12}] = 2E_{12}$'dir, dolayısıyla bütün $j$'ler için $(\operatorname{ad}(E_{11} - E_{22}))^j E_{12} = 2^j E_{12} \ne 0$ olur. Karakteristik $2$'de $E_{11} - E_{22} = E_{11} + E_{22}$ birim matristir, dolayısıyla $\operatorname{ad}(E_{11} - E_{22}) = 0$'dır ve eleman ad-nilpotenttir.
3. $I$ birim matrisi ya da sıfırdan farklı herhangi bir skaler matris: $\operatorname{ad} I = 0$'dır, ama $I^j = I \ne 0$'dır.
:::

::: answer chk:nsol-engel
1. Hayır. $[E_{12}, E_{23}] = E_{13}$, gerilen uzayın içinde değildir.
2. @cor:nsol-strict-triangular gereğince uygun bir tabanda $L \subseteq \mathfrak{n}_2$'dir ve $\dim \mathfrak{n}_2 = 1$'dir.
3. Evet. $\mathfrak{n}_3^2 = [\mathfrak{n}_3, [\mathfrak{n}_3, \mathfrak{n}_3]] = 0$'dır, dolayısıyla bütün $x$ ve $y$'ler için $(\operatorname{ad} x)^2 y = [x, [x, y]] = 0$ olur.
:::

::: answer chk:nsol-lie
1. $e_1$'in sıfırdan farklı katları. $v = (v_1, v_2)$, $E_{12}$'nin bir özvektörü ise $E_{12}v = v_2 e_1$, $v$'nin bir katıdır ve bu $v_2 = 0$ olmasını zorunlu kılar. $\mathfrak{b}_2$'nin her elemanı $e_1$'i $e_1$'in bir katına götürür.
2. $U$, $a$ altında ve $x$ altında değişmezdir, dolayısıyla $[a, x]|_U$, $a|_U$ ile $x|_U$'nun komütatörüdür. Bir komütatörün izi $0$'dır.
3. Hayır. $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$'dir; bu çözülebilir değildir, dolayısıyla nilpotent de değildir. Sonuç, $L$'nin çözülebilir olmasını gerektirir ve $\mathfrak{gl}_2$ çözülebilir değildir.
:::

::: answer chk:nsol-limits
1. $x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $y = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$'dir. O zaman $yx = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ ve $xy = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olur, dolayısıyla $[y, x] = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dir; bu, $2$ modülünde $x$'tir.
2. Hayır. Bir ortak özvektör $J$'nin bir özvektörü olurdu ve $J$'nin $\mathbb{R}^2$'de hiçbir özvektörü yoktur.
3. $(e + f)^2 = I$'dır, dolayısıyla $e + f$ nilpotent değildir. Özdeğerleri $1$ ve $-1$'dir, dolayısıyla $h$ ile eşleniktir ve $\operatorname{ad}(e + f)$'nin özdeğerleri $2, 0, -2$'dir. Demek ki ad-nilpotent değildir.
:::

::: answer chk:nsol-low-dimension
1. $\mu = 1$ ile madde 4'tedir. Orada $\operatorname{ad} x$, $D$ üzerinde birim dönüşümdür.
2. $Z(L_\mu) = 0$'dır. $u = ax + by + cz$ merkezî ise $[x, u] = by + \mu cz = 0$ eşitliği $b = c = 0$ verir ve $[u, y] = ay = 0$ eşitliği $a = 0$ verir.
3. Değişmeli cebir ve Heisenberg cebiri. Ötekilerin, $[L, L] \ne 0$'da duran bir alt merkezî serisi vardır.
:::

::: answer chk:nsol-semisimple
1. Hayır. $[L_\mu, L_\mu]$ değişmeli olduğundan $L_\mu$ çözülebilirdir. Demek ki $\operatorname{Rad} L_\mu = L_\mu$'dür.
2. $\operatorname{Rad} L = \mathbb{C}z$'dir. $\mathbb{C}z$ doğrusu değişmeli bir idealdir ve $\operatorname{Rad} L$'nin $L/\mathbb{C}z \cong \mathfrak{sl}_2$ içindeki görüntüsü çözülebilir bir idealdir, dolayısıyla $0$'dır.
3. $Z(L)$, $L$'nin değişmeli bir idealidir, dolayısıyla @prop:nsol-no-abelian gereğince $0$'dır.
:::

::: solution exr:nsol-derived-b3
$\mathfrak{b}_3$ cebirinin tabanı $E_{11}, E_{22}, E_{33}, E_{12}, E_{13}, E_{23}$'tür. Her parantezin köşegeni $0$'dır, dolayısıyla $\mathfrak{b}_3^{(1)} \subseteq \mathfrak{n}_3$'tür. Ayrıca $[E_{11}, E_{12}] = E_{12}$, $[E_{11}, E_{13}] = E_{13}$ ve $[E_{22}, E_{23}] = E_{23}$'tür, dolayısıyla $\mathfrak{b}_3^{(1)} = \mathfrak{n}_3$'tür ve tabanı $E_{12}, E_{13}, E_{23}$'tür. $\mathfrak{n}_3$'te taban vektörlerinin sıfırdan farklı olan yalnız bir parantezi, $[E_{12}, E_{23}] = E_{13}$ vardır, dolayısıyla $\mathfrak{b}_3^{(2)} = kE_{13}$'tür. O zaman $\mathfrak{b}_3^{(3)} = [kE_{13}, kE_{13}] = 0$ olur. Boyutlar $6, 3, 1, 0$'dır. $kE_{13}$ ve $0$ terimleri değişmelidir. $\mathfrak{b}_3$ ve $\mathfrak{n}_3$ terimleri değişmeli değildir.
:::

::: solution exr:nsol-lower-central-n4
Düzey kuralı gereğince $\mathfrak{n}_4^i \subseteq N_{i+1}$'dir. $\mathfrak{n}_4^0 = N_1$ teriminin tabanı $E_{12}, E_{13}, E_{14}, E_{23}, E_{24}, E_{34}$'tür. $E_{13} = [E_{12}, E_{23}]$, $E_{24} = [E_{23}, E_{34}]$ ve $E_{14} = [E_{12}, E_{24}]$ olduğundan $\mathfrak{n}_4^1 = N_2$ elde ederiz, tabanı $E_{13}, E_{14}, E_{24}$'tür. Sonra $E_{14} = [E_{12}, E_{24}]$, $[N_1, N_2]$'nin içindedir, dolayısıyla $\mathfrak{n}_4^2 = N_3 = kE_{14}$'tür. Son olarak $\mathfrak{n}_4^3 \subseteq N_4 = 0$'dır. Boyutlar $6, 3, 1, 0$'dır.

Türetilmiş seri aynı biçimde, $\mathfrak{n}_4^{(1)} = N_2$ ile başlar. Ama $\mathfrak{n}_4^{(2)} = [N_2, N_2] \subseteq N_4 = 0$'dır. Demek ki türetilmiş serinin boyutları $6, 3, 0$'dır ve seri daha kısadır.
:::

::: solution exr:nsol-b2
1. Her parantezin köşegeni $0$ olduğundan ve $[E_{11}, E_{12}] = E_{12}$ olduğundan $[\mathfrak{b}_2, \mathfrak{b}_2] = kE_{12}$'dir. O zaman $L^{(2)} = 0$'dır, dolayısıyla türetilmiş serinin boyutları $3, 1, 0$'dır ve $L$ çözülebilirdir. Alt merkezî seri için $L^1 = kE_{12}$'dir ve $L^2 = [L, kE_{12}]$, $[E_{11}, E_{12}] = E_{12}$'yi içerir. Demek ki bütün $i \ge 1$ için $L^i = kE_{12}$'dir, boyutlar $3, 1, 1, \dots$'dir ve $L$ nilpotent değildir.
2. $\operatorname{ad} E_{11}$ için $E_{11} \mapsto 0$, $E_{12} \mapsto E_{12}$ ve $E_{22} \mapsto 0$'dır. Matrisi, $1$ özdeğeri olan $\operatorname{diag}(0, 1, 0)$'dır. Demek ki $E_{11}$ ad-nilpotent değildir. Bu, @thm:nsol-engel ile uyuşur: $L$ nilpotent olmadığından bir elemanı ad-nilpotent değildir ve $E_{11}$ böyle bir elemandır.
:::

::: solution exr:nsol-ad-h
$[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$'den, $e, h, f$ tabanındaki matrisler şunlardır:

$$
\operatorname{ad} e = \begin{pmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}, \quad \operatorname{ad} h = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}, \quad \operatorname{ad} f = \begin{pmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}.
$$

$\operatorname{ad} e$ ve $\operatorname{ad} f$ dönüşümleri kesin üçgendir, dolayısıyla nilpotenttir ve $(\operatorname{ad} e)^3 = (\operatorname{ad} f)^3 = 0$'dır. Örneğin $f \mapsto h \mapsto -2e \mapsto 0$'dır. $\operatorname{ad} h$ dönüşümünün $2 \ne 0$ özdeğeri vardır, dolayısıyla $h$ ad-nilpotent değildir. @thm:nsol-engel gereğince $\mathfrak{sl}_2$ nilpotent değildir.
:::

::: solution exr:nsol-solvable-closed
1. $K^0 = K \subseteq L = L^0$'dır ve $K^i \subseteq L^i$ ise $K^{i+1} = [K, K^i] \subseteq [L, L^i] = L^{i+1}$ olur. Bir $\pi$ homomorfizması ve $A$ ile $B$ alt uzayları için $\pi([A, B]) = [\pi A, \pi B]$'dir, dolayısıyla tümevarımla $\pi(L^{i+1}) = [\pi L, \pi(L^i)] = [\pi L, (\pi L)^i] = (\pi L)^{i+1}$ olur. $L^n = 0$ ise $K^n = 0$ ve $(\pi L)^n = 0$'dır. Bir $L/I$ bölüm cebiri, $L \to L/I$ dönüşümünün görüntüsüdür.
2. $J = kE_{12}$ değişmelidir, dolayısıyla nilpotenttir. $\mathfrak{b}_2/J$ için her parantez $J$'nin içindedir, dolayısıyla bölüm cebiri $2$ boyutlu ve değişmelidir, nilpotenttir. Ama @exr:nsol-b2 gereğince $\mathfrak{b}_2$ nilpotent değildir.
3. @exr:nsol-center gereğince $Z(\mathfrak{b}_2) = kI$'dır. $Z(L)$'nin her alt uzayı bir idealdir, dolayısıyla idealler $0$ ve $kI$'dır. $L/0 = \mathfrak{b}_2$ bölüm cebiri nilpotent değildir. $L/kI$'da $\bar{E}_{11}$ ve $\bar{E}_{12}$ sınıfları bir taban oluşturur ve $[\bar{E}_{11}, \bar{E}_{12}] = \bar{E}_{12} \ne 0$'dır. Demek ki $L/kI$, $[x, y] = y$ olan cebirdir ve bu cebir nilpotent değildir. Bu, @prop:nsol-center önermesinin 2. maddesiyle uyuşur: $L/kI$ nilpotent olsaydı $L/Z(L)$ nilpotent olurdu, $L$ de öyle olurdu.
:::

::: solution exr:nsol-center
1. $z \in Z(\mathfrak{n}_n)$ olsun. $zE_{i,i+1}$ matrisinin $i + 1$. sütununda $z$'nin $i$. sütunu, başka her yerinde $0$ vardır. $E_{i,i+1}z$ matrisinin $i$. satırında $z$'nin $i + 1$. satırı, başka her yerinde $0$ vardır. $r \ne i$ olan $(r, i+1)$ elemanlarını karşılaştırın: $z_{ri} = 0$. $(i, i+1)$ elemanı $z_{ii} = z_{i+1,i+1}$ verir ve ikisi de $0$'dır. Demek ki $z$'nin $1$'den $n - 1$'e kadar olan sütunları $0$'dır. Aynı biçimde, $i$. satırı karşılaştırmak $2$'den $n$'ye kadar olan satırların $0$ olduğunu verir. Demek ki $z \in kE_{1n}$'dir. Tersine, $i < j$ için $j \ne 1$ ve $i \ne n$ olduğundan $E_{ij}E_{1n} = 0$ ve $E_{1n}E_{ij} = 0$'dır.
2. $z \in Z(\mathfrak{b}_n)$ olsun. $j \ne i$ için $[E_{ii}, z]$'nin $(i, j)$ elemanı $z_{ij}$'dir, dolayısıyla $z$ köşegendir. O zaman $[z, E_{i,i+1}] = (z_{ii} - z_{i+1,i+1})E_{i,i+1} = 0$'dır, dolayısıyla bütün köşegen elemanları eşittir ve $z \in kI$'dır. Skaler matrisler merkezîdir.
3. $\mathfrak{b}_2$ için $Z(\mathfrak{b}_2) = kI \ne 0$'dır ve $\mathfrak{b}_2$ nilpotent değildir.
4. Düzey kuralı ve @ex:nsol-nilpotent-examples gereğince $\mathfrak{n}_n^i \subseteq N_{i+1}$'dir. Karşıtı için $\mathfrak{n}_n^0 = N_1$'den başlayarak $i$ üzerinden tümevarım yapın. $\mathfrak{n}_n^i = N_{i+1}$ ise, düzeyi en az $i + 2$ olan bir $E_{ab}$ matris birimi, $E_{a+1,b} \in N_{i+1}$ olmak üzere $[E_{a,a+1}, E_{a+1,b}]$'dir. Demek ki $N_{i+2} \subseteq \mathfrak{n}_n^{i+1}$'dir ve bütün $i$'ler için $\mathfrak{n}_n^i = N_{i+1}$ olur. Sıfırdan farklı son terim $N_{n-1} = kE_{1n} = Z(\mathfrak{n}_n)$'dir. $c$ merkezî olmak üzere $L = \mathfrak{n}_3 \oplus kc$'de $L^1 = kE_{13}$ ve $L^2 = 0$'dır. Sıfırdan farklı son terim $kE_{13}$'tür, ama $Z(L)$, $E_{13}$ ve $c$'nin gerdiği uzaydır.
:::

::: solution exr:nsol-ad-of-nilpotent
1. @lem:nsol-ad-of-nilpotent lemmasının ispatı şunu verir:

$$
(\operatorname{ad} x)^j y = \sum_{i=0}^{j} (-1)^{j-i} \binom{j}{i} x^i y x^{j-i}.
$$

Burada $x^2 = E_{13}$ ve $x^3 = 0$'dır. $j = 4$ için $i \le 2$ ve $4 - i \le 2$ olan yalnız bir terim vardır, o da $i = 2$ terimidir. Bu terim $\binom{4}{2} x^2 E_{31} x^2 = 6E_{13}E_{31}E_{13} = 6E_{13}$ verir. Demek ki $(\operatorname{ad} x)^4 \ne 0$'dır, $n = 3$ ile lemma gereğince ise $(\operatorname{ad} x)^5 = 0$'dır.

2. Şimdi $x^{n-1} = E_{1n}$ ve $x^n = 0$'dır. $j = 2n - 2$ için $i \le n - 1$ ve $j - i \le n - 1$ olan yalnız bir terim vardır; bu, işareti $(-1)^{n-1}$ olan $i = n - 1$ terimidir. Bu terim $(-1)^{n-1}\binom{2n-2}{n-1} E_{1n}E_{n1}E_{1n} = (-1)^{n-1}\binom{2n-2}{n-1} E_{1n}$ verir. $n = 2, 3, 4, 5$ için katsayılar $-2, 6, -20, 70$'tir. Demek ki $\mathbb{Q}$ üzerinde $(\operatorname{ad} x)^{2n-2} \ne 0$'dır.
:::

::: solution exr:nsol-sl2-nilpotent-basis
1. $i \ne j$ olan $n(n-1)$ tane $E_{ij}$ matrisi ve $n - 1$ tane $u_i = h_i + E_{i,i+1} - E_{i+1,i}$ matrisi vardır, dolayısıyla toplam $n^2 - 1 = \dim \mathfrak{sl}_n$ matris vardır. Bunlar bağımsızdır. Bir bağıntıda köşegen kısım, bağımsız $h_i$'lerin bir bileşimidir, dolayısıyla $u_i$'lerin katsayıları $0$'dır. O zaman $E_{ij}$'lerinkiler de $0$'dır. $i \ne j$ olan her $E_{ij}$'nin karesi $0$'dır. $u_i$ matrisi, $i$ ve $i + 1$ numaralı satır ve sütunlardaki $\begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}$ bloğudur ve bu bloğun karesi $0$'dır.
2. $E_{12}$, $E_{21}$ ve $h_1$'in gerdiği uzay, $\mathfrak{sl}_2$'nin bir kopyasıdır; bu kopya çözülebilir değildir. @prop:nsol-solvable-closed gereğince $\mathfrak{sl}_n$ çözülebilir değildir, dolayısıyla @prop:nsol-nilpotent-solvable gereğince nilpotent değildir. $h_1$ elemanı için $[h_1, E_{12}] = 2E_{12}$'dir, dolayısıyla $h_1$ ad-nilpotent değildir.
3. Nilpotent bir matrisin karakteristik polinomu $t^n$'dir, dolayısıyla izi $0$'dır. Demek ki bütün nilpotent matrisler $\mathfrak{sl}_n \ne \mathfrak{gl}_n$'nin içindedir ve $\mathfrak{gl}_n$'yi germezler.
:::

::: solution exr:nsol-irreducible-one
1. $1$ boyutlu bir modül bir $\rho \colon L \to \mathfrak{gl}_1 = \mathbb{C}$ homomorfizmasıdır ve $\mathfrak{gl}_1$ değişmelidir. Demek ki $\rho(E_{12}) = \rho([E_{11}, E_{12}]) = [\rho(E_{11}), \rho(E_{12})] = 0$'dır. Tersine, $(a, b)$ verildiğinde $\rho(E_{11}) = a$, $\rho(E_{22}) = b$ ve $\rho(E_{12}) = 0$ olsun. $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ ve $[E_{11}, E_{22}] = 0$ parantezlerinin hepsi $0 = 0$'a gider, dolayısıyla $\rho$ bir homomorfizmadır.
2. $\mathfrak{b}_2$ çözülebilirdir, dolayısıyla @cor:nsol-irreducible-one gereğince sonlu boyutlu her indirgenemez modülün boyutu $1$'dir ve 1. madde onu betimler.
3. $\mathbb{C}e_1$ doğrusu bir alt modüldür, dolayısıyla $\mathbb{C}^2$ indirgenemez değildir. $1$ boyutlu bir alt modül, ortak özvektörlerden oluşan bir doğrudur ve @chk:nsol-lie gereğince böyle yalnız bir doğru vardır, o da $\mathbb{C}e_1$'dir. Demek ki $\mathbb{C}^2$ böyle iki doğrunun toplamı değildir.
:::

::: solution exr:nsol-dim-three-series
$\mu \ne 0$ olmak üzere, @prop:nsol-dim-three önermesinin sırasıyla:

| Cebir | Türetilmiş seri | Alt merkezî seri | $\dim Z(L)$ |
| --- | --- | --- | --- |
| değişmeli | 3, 0 | 3, 0 | 3 |
| Heisenberg | 3, 1, 0 | 3, 1, 0 | 1 |
| $[x, y] = y$ ve bir doğru | 3, 1, 0 | 3, 1, 1 | 1 |
| $L_\mu$ | 3, 2, 0 | 3, 2, 2 | 0 |
| Jordan bloğu | 3, 2, 0 | 3, 2, 2 | 0 |
| $\mathfrak{sl}_2$ | 3, 3 | 3, 3 | 0 |

$L_\mu$ ve Jordan bloklu cebir için, $\operatorname{ad} x|_D$ tersinir olduğundan $L^2 = [L, D] = \operatorname{ad} x(D) = D$'dir. $\mathfrak{sl}_2$ dışında hepsi çözülebilirdir. Yalnızca değişmeli cebir ve Heisenberg cebiri nilpotenttir. `TestDimThree` testi bu sayıları $\mu = 3$ ile kontrol eder.
:::

::: solution exr:nsol-compute-series
Fonksiyonlar aşağıdaki listeleri verir.

| $n$ | $\mathfrak{b}_n$'nin türetilmiş serisi | $\mathfrak{n}_n$'nin alt merkezî serisi | $\mathfrak{n}_n$'nin türetilmiş serisi |
| --- | --- | --- | --- |
| 3 | 6, 3, 1, 0 | 3, 1, 0 | 3, 1, 0 |
| 4 | 10, 6, 3, 0 | 6, 3, 1, 0 | 6, 3, 0 |
| 5 | 15, 10, 6, 1, 0 | 10, 6, 3, 1, 0 | 10, 6, 1, 0 |
| 6 | 21, 15, 10, 3, 0 | 15, 10, 6, 3, 1, 0 | 15, 10, 3, 0 |

$\mathfrak{b}_n$'nin alt merkezî serisi $\mathfrak{n}_n$'de durur; boyutları $6, 3, 3$, sonra $10, 6, 6$, sonra $15, 10, 10$, sonra $21, 15, 15$'tir. $n = 4, 5, 6$ için $\mathfrak{n}_n$'nin türetilmiş uzunluğu alt merkezî uzunluğundan küçüktür. $n = 3$ için ikisi de $2$'dir.
:::

::: solution exr:nsol-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  exact (LieAlgebra.isNilpotent_iff_forall (R := K)).mpr h
```

`LieAlgebra.isNilpotent_iff_forall` adı, Mathlib'deki @thm:nsol-engel teoremidir. `(R := K)` argümanı cismi belirtir; Lean onu hedeften bulamaz.
:::

::: solution exr:nsol-engel-common
1. $a \in K$ için $\operatorname{ad} a$, $L$'yi $L$'nin içine ve $K$'yi $K$'nin içine götürür, dolayısıyla $L/K \ne 0$ üzerinde etki eder. @lem:nsol-ad-of-nilpotent gereğince $\operatorname{ad} a$, $\mathfrak{gl}(V)$ üzerinde nilpotenttir, dolayısıyla $L/K$ üzerinde de nilpotenttir. $K$'nin $\mathfrak{gl}(L/K)$'deki görüntüsü, boyutu en çok $\dim K < \dim L$ olan, nilpotent dönüşümlerden oluşan bir Lie cebiridir. Tümevarımla, sıfırdan farklı bir $y + K$ sınıfını sıfırlar. Demek ki $y \notin K$'dir ve bütün $a \in K$ için $[a, y] \in K$'dir.
2. $L \ne 0$ ise bir $x \ne 0$ için $K_1 = kx$ alın. $K_i \ne L$ ise 1. madde, $[y, K_i] \subseteq K_i$ olan bir $y \notin K_i$ verir. O zaman $K_{i+1} = K_i + ky$ parantez altında kapalıdır ve $K_i$ onun bir idealidir. Boyut her adımda $1$ artar, dolayısıyla zincir $L$'ye ulaşır.
3. $L = 0$ ise sıfırdan farklı her vektör işe yarar. Değilse $W_0 = V \ne 0$'dır. $W_i \ne 0$ ve $K_{i+1} = K_i + ky$ olsun. $w \in W_i$ ve $a \in K_i$ için, $[y, a] \in K_i$ olduğundan $a(yw) = y(aw) - [y, a]w = 0$ olur. Demek ki $y$, $W_i$'yi $W_i$'nin içine götürür. Orada nilpotenttir, dolayısıyla $W_i$'de bir $w \ne 0$ vektörünü sıfırlar. Bu $w$'yi hem $K_i$ hem $y$ sıfırlar, dolayısıyla $w \in W_{i+1}$'dir. Sonunda $W_m \ne 0$ olur ve $W_m$'nin sıfırdan farklı her vektörünü $L$ sıfırlar.
:::

::: solution exr:nsol-invariance
1. @lem:nsol-invariance lemmasının ispatı karakteristiği yalnızca son satırında kullanır. Orada $m = \dim U \le n < p$ ve $m \ge 1$'dir, dolayısıyla $k$'de $m \ne 0$'dır ve $m\lambda([a, x]) = 0$ yine $\lambda([a, x]) = 0$ verir.
2. @thm:nsol-lie teoreminin ispatı üç olgu kullanır. Çözülebilir bir $L \ne 0$'ın, koboyutu $1$ olan bir $K$ ideali vardır; bu her cisim üzerinde geçerlidir. Her alt cebir aynı $V$ üzerinde etki ettiğinden lemma, 1. madde gereğince geçerlidir. $k$ cebirsel kapalı olduğundan da bir $W \ne 0$ uzayının her dönüşümünün bir özvektörü vardır. Demek ki aynı tümevarım işler.
3. $\mathbb{F}_p$'nin cebirsel kapanışı üzerinde @prop:nsol-char-p, $\dim V = p$ olmak üzere $\mathfrak{gl}(V)$'nin, ortak özvektörü olmayan çözülebilir bir alt cebirini verir.
:::

::: solution exr:nsol-char-p
1. Burada indisler $5$ modülünde olmak üzere $x e_i = e_{i+1}$'dir, dolayısıyla $x^5 = 1$'dir. $x$'in bir $c$ özdeğeri için $c^5 = 1$'dir ve $\mathbb{F}_5$'te $c^5 - 1 = (c - 1)^5$'tir, dolayısıyla $c = 1$'dir. $v = \sum v_i e_i$ vektörü için $xv = \sum v_{i-1} e_i$'dir. Demek ki $xv = v$, $v_0 = v_1 = \dots = v_4$ demektir ve $x$'in özvektörleri $u = e_0 + e_1 + e_2 + e_3 + e_4$'ün sıfırdan farklı katlarıdır. $y$'nin $0, 1, 2, 3, 4$ özdeğerleri birbirinden farklıdır, dolayısıyla $y$'nin özvektörleri beş $e_i$ vektörünün sıfırdan farklı katlarıdır. $u$ vektörünün sıfırdan farklı beş koordinatı vardır, dolayısıyla hiçbir $e_i$'nin katı değildir ve hiçbir özvektör ortak değildir. `CommonEigenvectorsMod` Go fonksiyonu aynı doğruları bulur.
2. $W \ne 0$ bir alt modül olsun. $W$, $y$ altında değişmezdir ve $y$, birbirinden farklı özdeğerleri olan köşegen bir dönüşümdür, dolayısıyla $W$'yi, içerdiği $e_i$'ler gerer. Demek ki bir $e_i \in W$ vardır. O zaman $x$, bütün indisler $p$ modülünde alınmak üzere $e_{i+1}, e_{i+2}, \dots$'yi verir, dolayısıyla $W = k^p$'dir. $L$ çözülebilir olduğu halde modül indirgenemezdir ve boyutu $p > 1$'dir.
3. $\operatorname{ad} y$ bir türetme olduğundan, tümevarımla $[y, x^j] = [y, x]x^{j-1} + x[y, x^{j-1}] = x^j + (j - 1)x^j = jx^j$ olur. Bir komütatörün izi $0$'dır, dolayısıyla $j \ge 1$ için $j\operatorname{tr}(x^j) = 0$ ve $\operatorname{tr}(x^j) = 0$'dır. Demek ki $x$'in özdeğerlerinin kuvvet toplamları $0$'dır. Newton özdeşlikleri gereğince karakteristik polinomun, baş katsayı dışındaki bütün katsayıları $0$'dır, dolayısıyla polinom $t^n$'dir ve $x$ nilpotenttir. Karakteristik $p$'de akıl yürütme iki yerde bozulur: $j\operatorname{tr}(x^j) = 0$, $j = p$ için hiçbir şey söylemez ve Newton özdeşlikleri $n$'ye kadar olan tam sayılara böler. Gerçekten de $k^p$'nin kaydırmasında her $j \ge 1$ için $\operatorname{tr}(x^j) = 0$'dır, çünkü $p$, $j$'yi bölmediğinde $x^j$ her $e_i$'yi yerinden oynatır, öteki durumda ise $x^j = 1$'dir ve izi $p = 0$'dır. Ama kaydırma nilpotent değildir.
:::

::: solution exr:nsol-no-abelian
1. Nilpotent bir ideal çözülebilirdir, dolayısıyla $\operatorname{Rad} L$'nin içindedir. Demek ki $L$ yarı basitse nilpotent olan yalnız bir ideali vardır, o da $0$'dır. Tersine, değişmeli bir ideal nilpotenttir. Sıfırdan farklı hiçbir nilpotent ideal yoksa sıfırdan farklı hiçbir değişmeli ideal yoktur ve @prop:nsol-no-abelian gereğince $L$ yarı basittir.
2. $b \in \mathfrak{b}_2$ için $[b, E_{12}] \in kE_{12}$ ve $[b, I] = 0$'dır, dolayısıyla $N$ bir idealdir; değişmelidir, dolayısıyla nilpotenttir. $J$ nilpotent bir ideal olsun. $E_{12} \notin J$ ise $[\mathfrak{b}_2, J] \subseteq J \cap kE_{12} = 0$'dır, dolayısıyla $J \subseteq Z(\mathfrak{b}_2) = kI \subseteq N$ olur. $E_{12} \in J$ ve $J \ne kE_{12}$ ise, $\mathfrak{b}_2$ nilpotent olmadığından $J \ne \mathfrak{b}_2$'dir. Demek ki $J$'yi $E_{12}$ ve bir $v = aE_{11} + bE_{22}$ gerer. O zaman $[v, E_{12}] = (a - b)E_{12}$'dir. $a \ne b$ ise $J$, $[x, y] = y$ olan cebirdir ve bu cebir nilpotent değildir. Demek ki $a = b$ ve $J = N$'dir. Burada $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$, $N$'den büyüktür.
:::

::: solution exr:nsol-weakly-closed
Bir $S \subseteq W$ alt kümesi için $S^*$ birimsiz bir birleşmeli cebirdir. $a \in W$ için $\{a\}^*$, $a$'nın kuvvetlerinin gerdiği uzaydır ve nilpotenttir. $W$'nin, $S^*$'ı nilpotent olan $S$ alt kümeleri arasından $A = S^*$'ın boyutu en büyük olan birini seçin. $A^N = 0$ olsun. $W \subseteq A$ ise $W^* = A$'dır ve işimiz biter. Onun için bir $b_0 \in W$'nin $A$'da olmadığını varsayın ve $S_0 = W \cap A$ olsun. O zaman $S_0^* = A$'dır.

Adım 1. $\gamma = \gamma(b, a)$ olmak üzere her $a \in S_0$ için $ba + \gamma ab \in A$ olan ve $b \notin A$ olan bir $b \in W$ buluruz. $b_0$ işe yaramazsa $b_1 = b_0 a_1 + \gamma_1 a_1 b_0 \notin A$ olan bir $a_1 \in S_0$ seçin. $W$ zayıf kapalı olduğundan $b_1 \in W$'dir. $b_1$ ile yineleyin. Tümevarımla $b_j$, $A^i b_0 A^{j - i}$ uzaylarının toplamının içindedir; burada $A^0 b_0 A^j$, $b_0 A^j$ demektir. $j \ge 2N - 1$ için her terimde $i \ge N$ ya da $j - i \ge N$'dir, dolayısıyla $b_j = 0 \in A$ olur. Demek ki işlem, bu özelliği taşıyan bir $b = b_j \notin A$'da durur.

Adım 2. O zaman $bA \subseteq Ab + A$'dır. Gerçekten de $A$'yı $a_i \in S_0$ olan $a_1 \cdots a_r$ çarpımları gerer ve $c \in A$ olmak üzere $ba_1 = -\gamma a_1 b + c$'dir. $r$ üzerinden tümevarımla $ba_1 \cdots a_r = -\gamma a_1 (b a_2 \cdots a_r) + c a_2 \cdots a_r \in Ab + A$ olur. Bundan bütün $i \ge 1$ için $bA^i \subseteq A^i b + A^i$ çıkar.

Adım 3. $V_0 = V$ olmak üzere $V_i = A^i V$ olsun. O zaman $V = V_0 \supseteq V_1 \supseteq \dots \supseteq V_N = 0$'dır, $A$, $V_i$'yi $V_{i+1}$'in içine götürür ve adım 2 gereğince $bV_i \subseteq A^i bV + A^i V \subseteq V_i$'dir. $V_{i+1}$ ile $V_i$ arasına $j = 0, 1, 2, \dots$ için $V_{i+1} + b^j V_i$ uzaylarını koyun. $b$ nilpotent olduğundan bunlar $V_i$'den $V_{i+1}$'e iner. $V$'den $0$'a bir alt uzaylar zinciri elde ederiz ve $S_0 \cup \{b\}$'nin her elemanı zincirin her uzayını bir sonrakinin içine götürür. Zincirin $M$ adımı varsa böyle $M$ elemanın her çarpımı $0$'dır. Demek ki $(S_0 \cup \{b\})^*$ nilpotenttir. $A$'yı ve $b \notin A$'yı içerir, dolayısıyla $A$'dan büyüktür. Bu, $A$'nın seçimiyle çelişir. Demek ki $W \subseteq A$'dır ve $W^*$ nilpotenttir.

@thm:nsol-engel-common için $W = L \subseteq \mathfrak{gl}(V)$ olsun; bu, $ab - ba \in L$ olan bir nilpotent dönüşümler kümesidir, dolayısıyla $\gamma = -1$ işe yarar. $A = W^*$ olsun ve $i$, $A^i V \ne 0$ olan en büyük sayı olsun. O zaman $A$, $A^i V$'yi sıfırlar. @thm:nsol-engel için $W = \operatorname{ad} L$ alın. O zaman $(W^*)^N = 0$, bütün $x_i \in L$ için $\operatorname{ad} x_1 \cdots \operatorname{ad} x_N = 0$ verir, dolayısıyla $L^N = 0$ olur.
:::

::: solution exr:nsol-vector-fields
1. $D_p$, $\mathbb{C}[x]$'in $u \mapsto pu'$ dönüşümü olsun. O zaman $D_p D_q u - D_q D_p u = p(qu')' - q(pu')' = (pq' - p'q)u'$ olur, dolayısıyla $[D_p, D_q] = D_{pq' - p'q}$'dur. $p\,\partial \mapsto D_p$ dönüşümü doğrusaldır ve $D_p(x) = p$ olduğundan birebirdir. Demek ki parantez, dönüşümlerin komütatörüne karşılık gelir ve Jacobi özdeşliği geçerlidir. $x^j\,\partial$ alanları bağımsızdır, dolayısıyla boyut sonsuzdur.
2. $[e, h] = [\partial, -2x\,\partial] = -2\,\partial = -2e$, $[e, f] = [\partial, -x^2\,\partial] = -2x\,\partial = h$ ve $[h, f] = [-2x\,\partial, -x^2\,\partial] = 2(2x^2 - x^2)\,\partial = 2x^2\,\partial = -2f$'dir. Bunlar $\mathfrak{sl}_2$'nin parantezleridir ve $e, h, f$ bağımsızdır.
3. $L$, $n$ boyutlu bir alt cebir olsun ve $D$, $p\,\partial \in L$ ve $p \ne 0$ olan $p$ polinomlarının derecelerinin kümesi olsun. Baş terimlere göre satır indirgeme, dereceleri birbirinden farklı olan bir taban verir, dolayısıyla $D$'nin $n$ elemanı vardır. $p = x^a + \dots$ ve $q = x^b + \dots$ ise $pq' - p'q = (b - a)x^{a+b-1} + \dots$ olur. Demek ki $a, b \in D$ ve $a \ne b$ ise $a + b - 1 \in D$'dir. $m$, $D$'nin en büyük elemanı olsun. Bir $a \in D$ için $2 \le a < m$ ise $a + m - 1 > m$, $D$'nin içindedir; bu olanaksızdır. Demek ki $D \subseteq \{0, 1, m\}$ ve $n \le 3$'tür.
:::
