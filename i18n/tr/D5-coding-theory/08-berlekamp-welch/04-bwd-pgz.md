---
title: "Peterson, Gorenstein ve Zierler"
source: content/D5-coding-theory/08-berlekamp-welch/04-bwd-pgz.md
source_hash: "807a9373"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 \le \nu \le t$ için $H_\nu$, $i$. satır ile $j$. sütundaki elemanı $S_{i+j-1}$ olan $\nu \times \nu$ matris olsun. Elemanları yalnızca $i + j$'ye bağlı olan bir matris bir Hankel matrisidir. @eq:bwd-recurrence indirgeme bağıntısı, $\Lambda_1, \dots, \Lambda_w$ bilinmeyenlerine göre doğrusaldır. İlk $w$ denklemi şöyledir:
$$ H_w \, (\Lambda_w, \dots, \Lambda_1)^{\mathsf T} = -(S_{w+1}, \dots, S_{2w})^{\mathsf T} . $$ {#eq:bwd-pgz}
$w$'yi bilmeyiz, ama matrisler onu bize söyler.

::: theorem thm:bwd-pgz (Hataların sayısı) {lean="none: needs the factorization of the Hankel matrix of the syndromes by Vandermonde matrices; the proof is long"}
$w \le t$ olsun. $w \ge 1$ ise $H_w$ tersinirdir. $w < \nu \le t$ için $H_\nu$ matrisi tekildir.
:::

::: proof
$V_\nu$, $i$. satır ile $l$. sütundaki elemanı $X_l^{i-1}$ olan $\nu \times w$ matris, $D$ de elemanları $Y_1 X_1, \dots, Y_w X_w$ olan köşegen matris olsun. O zaman
$$ H_\nu = V_\nu D V_\nu^{\mathsf T} , $$ {#eq:bwd-hankel}
çünkü sağda $i$. satır ile $j$. sütundaki eleman $\sum_l X_l^{i-1} \, Y_l X_l \, X_l^{j-1} = S_{i+j-1}$'dir. Bir çarpımın rankı en çok $D$'nin rankı kadardır, o da $w$'dir. Demek ki $\nu > w$ için $H_\nu$ tekildir. $\nu = w$ için $V_w$, birbirinden farklı $X_l$'lerle kare bir Vandermonde matrisidir, dolayısıyla tersinirdir (@prop:rsb-vandermonde). $D$'nin köşegen elemanları 0 değildir. Demek ki $H_w$ tersinir matrislerin bir çarpımıdır.
:::

$w = 0$ için bütün $H_\nu$'ler 0'dır. @fig:bwd-hankel çarpanlara ayrılışı gösterir.

::: figure fig:bwd-hankel {fig=d5-bwd-hankel width=1}
$t = 3$ olan $\operatorname{RS}_{16}[15, 9]$'un iki hatalı bir kelimesi için $H_3 = V_3 D V_3^{\mathsf T}$ çarpanlara ayrılışı. Bir $e$ sayısı $\alpha^e$ elemanını gösterir, boş bir hücre 0'dır. Ortadaki matrisin boyutu 2'dir, dolayısıyla $H_3$ tekildir. Gölgeli blok $H_2$'dir ve tersinirdir.
:::

::: algorithm alg:bwd-pgz (Peterson, Gorenstein ve Zierler ile yer polinomu)
1. girdi: $S_1, \dots, S_{2t}$ sendromları
2. $\nu = t, t - 1, \dots, 1$ için:
3. | $H_\nu$ tersinirse: @eq:bwd-pgz sistemini $w = \nu$ ile çözün ve $\Lambda = 1 + \Lambda_1 x + \dots + \Lambda_\nu x^\nu$ çıktısını verin
4. $\Lambda = 1$ çıktısını verin
:::

Teorem gereğince ilk tersinir $H_\nu$ için $\nu = w$'dir ve o zaman @eq:bwd-pgz sisteminin yalnızca bir çözümü vardır. Bir yok etme $O(t^3)$ işlem alır ve bunlardan en çok $t$ tane vardır.

@ex:bwd-key örneğinde $H_2 = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$'dir ve determinantı 1'dir. $\Lambda_2 + \Lambda_1 = -2$ ve $\Lambda_2 + 2\Lambda_1 = -2$ denklemleri, önceki gibi, $\Lambda_1 = 0$ ve $\Lambda_2 = 5$ verir.

## Yer polinomundan kelimeye

Kısım 8.4-8.6'nın çözücüleri aynı üç adımla biter. $\Lambda$'nın sıfırlarını Chien aramasıyla bulun (@alg:ffc-roots). $\Omega$'yı, $x^{2t}$ modülünde $\Lambda S$ olarak hesaplayın. Sonra hata değerlerini $\Lambda'$ [[formal-derivative|formal türevinden]] hesaplayın.

::: theorem thm:bwd-forney (Forney formülü)
$w \ge 1$ olsun. $1 \le l \le w$ için
$$ Y_l = - \frac{\Omega(X_l^{-1})}{\Lambda'(X_l^{-1})} . $$ {#eq:bwd-forney}
:::

::: proof
Çarpım kuralı (@prop:sepn-derivative-rules) $\Lambda' = -\sum_r X_r \prod_{m \ne r} (1 - X_m x)$ verir. $x = X_l^{-1}$'de yalnızca $r = l$ olan terim kalır, dolayısıyla $\Lambda'(X_l^{-1}) = -X_l \prod_{m \ne l} (1 - X_m X_l^{-1})$'dir. Bu 0 değildir ve @eq:bwd-omega-value değerinin ona oranı $-Y_l$'dir.
:::

::: lean thm:bwd-forney
:::

$\Lambda$ ile $\Omega$'nın ortak bir sabit çarpanı önemli değildir. @ex:bwd-key örneğinde $\Lambda' = 10x = 3x$'tir. $X_1 = 3$'ün tersi 5'tir ve $Y_1 = -\Omega(5)/\Lambda'(5) = -6/1 = 1$'dir. $X_2 = 4$'ün tersi 2'dir ve $Y_2 = -3/6 = 3$'tür.

::: algorithm alg:bwd-forney (Chien araması ve Forney formülüyle düzeltme)
1. girdi: $y$ ile, ortak bir sabit çarpan farkıyla doğru olan $\Lambda$, $\Omega$ polinomları
2. $\Lambda(0) = 0$ ya da $\deg \Lambda > t$ ise: başarısızlık bildirin
3. $i = 0, \dots, n - 1$ için: $\Lambda(\alpha^{-i}) = 0$ ise $y_i$'den $-\Omega(\alpha^{-i})/\Lambda'(\alpha^{-i})$'yi çıkarın
4. $\deg \Lambda$'dan az sıfır bulunduysa ya da bir $\Lambda'(\alpha^{-i})$ 0 olduysa: başarısızlık bildirin
5. yeni kelimenin $n - k$ sendromunu hesaplayın; en az biri 0 değilse başarısızlık bildirin
6. yeni kelime çıktısını verin
:::

::: lean alg:bwd-forney
:::

Yeni kelime $y$'den en çok $\deg \Lambda \le t$ konumda farklıdır. Demek ki 5. adımdan geçen bir kelime, uzaklığı en çok $t$ olan kod kelimesidir.

::: check chk:bwd-pgz
1. $w \le t$ olsun ve $H_t$ tersinir olsun. Kaç hata vardır?
2. $\mathbb{F}_7$ üzerinde $t = 2$ ile sendromlar $1, 2, 4, 1$'dir. $w \le 2$ olduğunu varsayın. $w$'yi, $\Lambda$'yı ve hatayı bulun.
3. Çok katlı kökler açısından, neden $\Lambda'(X_l^{-1}) \ne 0$'dır?
:::
