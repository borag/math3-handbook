---
title: Yakınsak diziler
source: content/N3-real-analysis/02-open-closed/02-mtop-convergence.md
source_hash: "bdd2d6dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ içindeki bir dizi, $X$'in noktalarından oluşan $x_1, x_2, x_3, \dots$ listesidir ve $(x_n)$ ile yazılır. N1, sayı dizisinin limitini $|a_n - L|$ uzaklığıyla tanımladı (@def:sequence-limit). Aynı tanım $X$'in uzaklığıyla da işler.

::: definition def:mtop-limit (Dizinin limiti)
$d(x_n, x) \to 0$ ise, yani her $\varepsilon > 0$ için bütün $n \ge N$ değerlerinde $d(x_n, x) < \varepsilon$ olacak biçimde bir $N$ varsa, $X$ içindeki $(x_n)$ dizisi $x \in X$ noktasına yakınsar denir. O zaman $x$ noktası dizinin **limit**idir ve $x_n \to x$ ya da $\lim_{n \to \infty} x_n = x$ yazarız.
:::

::: lean def:mtop-limit
:::

Sözle söylersek, her $B(x, \varepsilon)$ yuvarı, bir indeksten itibaren bütün $x_n$ terimlerini içerir. $x$'i içeren her açık küme $x$ çevresinde bir yuvar içerdiği için denk bir biçim şudur: $x$'i içeren her açık küme, yeterince büyük bütün $n$ için $x_n$'yi içerir. Bu biçim yalnızca açık kümeleri kullanır, sayı kullanmaz. Bölüm 5 ve G1 bunun üzerine kurulur.

::: proposition prop:mtop-limit-unique (Limitler tektir)
Bir metrik uzaydaki bir dizinin en çok bir limiti vardır. Yakınsak bir dizi sınırlıdır.
:::

::: proof
$x_n \to x$ ve $x_n \to y$ olsun. Her $n$ için $d(x, y) \le d(x, x_n) + d(x_n, y)$ olur ve sağ taraf 0'a yakınsar. Böylece her $\varepsilon > 0$ için $d(x, y) \le \varepsilon$ olur. Bu da $d(x, y) = 0$, yani $x = y$ sonucunu verir. $x_n \to x$ ise $n \ge N$ için $d(x_n, x) < 1$ olacak biçimde bir $N$ vardır. $x_N$'den önceki sonlu sayıda terim $x$'e sonlu uzaklıktadır. Bu yüzden bütün terimler, $R = 1 + \max_{n < N} d(x_n, x)$ olmak üzere $B(x, R)$ yuvarında yer alır.
:::

::: lean prop:mtop-limit-unique
:::

Teklik ispatı pozitifliği kullanır: $d(x, y) = 0$ yalnızca $x = y$ için geçerlidir. Diğer iki kurala uyan ama bazı $x \ne y$ için $d(x, y) = 0$ olan bir fonksiyon, bir dizinin iki limiti olmasına izin verir.

## Örneklerde yakınsaklık

::: example ex:mtop-convergence (Bölüm 1'deki uzaylarda yakınsaklık)
1. $d_\infty$ ile $\mathbb{R}^m$ içinde bir dizi, ancak ve ancak her koordinat yakınsıyorsa yakınsar. Çünkü her $k$ koordinatı için $|x_{n,k} - x_k| \le d_\infty(x_n, x)$ olur ve $d_\infty(x_n, x)$ bu türden $m$ sayının en büyüğüdür. @eq:ms-plane-comparison ve onun $\mathbb{R}^m$ için biçimine göre $d_1$ ve $d_2$ metrikleri aynı yakınsak dizileri verir.
2. Ayrık metrikte ancak ve ancak yeterince büyük bütün $n$ için $x_n = x$ ise $x_n \to x$ olur: $B(x, \tfrac12)$ yuvarı $\{x\}$ kümesidir.
3. 2-adik uzaklıkla $\mathbb{Q}$ içinde $2^n \to 0$ olur, çünkü $|2^n|_2 = 2^{-n}$. Doğru üzerinde aynı dizinin limiti yoktur.
4. Düzgün uzaklıkla $B(X)$ içinde $f_n \to f$, $X$ üzerinde düzgün yakınsaklık demektir. $d_\infty(x^n, 0) = 2^{-n}$ olduğundan $x^n$ fonksiyonları $B([0, \tfrac12])$ içinde $0$'a yakınsar.
:::

$\ell^\infty$ içinde de, $\mathbb{R}^m$ içindeki gibi, yakınsak bir dizi her koordinatta yakınsar. $\ell^\infty$ içindeki bir dizinin terimlerini $x_n = (x_{n,1}, x_{n,2}, \dots)$ diye yazın. $x_n \to x$ ise her $k$ için $|x_{n,k} - x_k| \le d_\infty(x_n, x)$ olur, bu yüzden her $k$ için $x_{n,k} \to x_k$ olur. Karşıtı geçersizdir. @ex:ms-sequence-spaces içindeki gibi, $e^{(n)}$ dizisi $n$. yerde 1, başka her yerde 0 olan dizi olsun. $e^{(n)}$ dizisinin her koordinatı, $n$ o koordinatın yerinden büyük olduğunda 0'dır. Bu yüzden koordinatlar $0$'ın koordinatlarına yakınsar. Ama her $n$ için $d_\infty(e^{(n)}, 0) = 1$ olur ve $e^{(n)}$ dizisi $0$'a yakınsamaz. Hiçbir limiti yoktur: bir limit $0$'ın koordinatlarına sahip olurdu, yani $0$ olurdu. Aynı dizi $\ell^1$ ve $\ell^2$ içinde de aynı şeyi gösterir. Sonsuz sayıda koordinatta, her koordinatta yakınsaklık, metrikte yakınsaklıktan daha zayıf bir koşuldur.

## Alt diziler

$(x_n)$ dizisinin alt dizisi, $n_1 < n_2 < n_3 < \cdots$ olmak üzere bir $(x_{n_k})$ dizisidir (@def:subsequence). N1'deki gibi, $x_n \to x$ ise $n_k \ge k$ olduğundan her alt dizi $x$'e yakınsar. Farklı noktalara yakınsayan iki alt dizisi olan bir dizinin limiti yoktur. $\mathbb{R}$ içinde Bolzano-Weierstrass teoremi her sınırlı diziye yakınsak bir alt dizi verir (@thm:bolzano-weierstrass). Bir metrik uzayda bu bozulabilir: $e^{(n)}$ dizisi $\ell^\infty$ içinde sınırlıdır ve $m \ne n$ için $d_\infty(e^{(m)}, e^{(n)}) = 1$ olduğundan hiçbir alt dizisi yakınsamaz. Bölüm 4, her dizisinin yakınsak bir alt dizisi olduğu uzayları inceler.

::: check chk:mtop-convergence
1. $d_1$ ile düzlemde $x_n = (1/n, \, 2 - 1/n^2)$ dizisinin limitini ve $n \ge N$ için $d_1(x_n, (0, 2)) < 0.01$ olacak biçimde bir $N$ bulun.
2. $\ell^\infty$ içinde $x_n = (1/n, 1/n, 1/n, \dots)$ dizisi yakınsar mı? $y_n = (1/n, 1/(2n), 1/(3n), \dots)$ dizisi yakınsar mı?
3. 3-adik uzaklıkla $\mathbb{Q}$ içinde $1 + 3 + 9 + \dots + 3^{n-1}$ dizisinin limitini bulun.
:::
