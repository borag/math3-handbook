---
title: Kuvvet yinelemesinden QR'ye
source: content/C3-numerical-linear-algebra/07-qr-algorithm/01-qra-subspace.md
source_hash: "4ee255f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yoğun bir matrisin bütün özdeğerlerini hesaplayan algoritmaya **QR algoritması** (QR algorithm) denir. Genel bir matrisin özdeğerleri istendiğinde her kütüphane onu çağırır. Bu kısım algoritmayı, A1'deki kuvvet yönteminden ve onun C1'deki analizinden kurar.

## Kuvvet ve ters yineleme

A1'deki [[power-method|kuvvet yöntemi]] (@alg:power-method) bir vektörü defalarca $A$ ile çarpar ve ölçekler. $\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$ ise baskın özvektöre olan açı, C1'de ispatlandığı gibi (@thm:evc-power-rate), her adımda $\lvert \lambda_2 / \lambda_1 \rvert$ çarpanıyla küçülür.

[[inverse-iteration|Ters yineleme]], kuvvet yöntemini $(A - \sigma I)^{-1}$ üzerinde çalıştırır. Hızı $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$ oranıdır. Burada $\lambda_j$, $\sigma$'ya en yakın özdeğer, $\lambda_k$ ise ondan sonra gelen en yakın özdeğerdir (@prop:evc-inverse-rate). Bir özdeğere yakın seçilen kaydırma bu oranı küçültür. Her adımda iyileşen bir kaydırma ise oranı sıfıra götürür.

## Eş zamanlı yineleme

[[simultaneous-iteration|Eş zamanlı yineleme]], kuvvet yöntemini aynı anda $p$ vektör üzerinde çalıştırır (@def:evc-simultaneous). Sütunları ortonormal olan $n \times p$ boyutlu $\hat Q_{k - 1}$ matrisini $A$ ile çarpar ve çarpımı ayrıştırır:
$$ Z_k = A \hat Q_{k - 1} , \qquad Z_k = \hat Q_k \hat R_k . $$ {#eq:qra-simultaneous}
$\hat R_k$ üst üçgensel olduğundan, $\hat Q_k$'nın ilk $j$ sütunu, $\hat Q_0$'ın ilk $j$ sütununun gerdiği uzaya $A^{k}$ uygulanarak elde edilen uzayı gerer. QR ayrışımı tabanı değiştirir ama bu alt uzayı değiştirmez. Böylece sütunların her baştaki bloğu, bir alt uzay üzerinde kuvvet yöntemini çalıştırır.

Özdeğerleri büyüklüğe göre sıralayın: $\lvert \lambda_1 \rvert \ge \lvert \lambda_2 \rvert \ge \dots \ge \lvert \lambda_n \rvert$. $\lvert \lambda_j \rvert > \lvert \lambda_{j + 1} \rvert$ ise ilk $j$ sütunun gerdiği uzay, $\lambda_1, \dots, \lambda_j$ özdeğerlerinin değişmez alt uzayına yakınsar. Açısı her adımda $\lvert \lambda_{j + 1} / \lambda_j \rvert$ çarpanıyla küçülür [@golubvanloan2013, Kısım 7.3]. Hız tek bir vektöre değil, alt uzaya aittir.

@fig:qra-subspace içindeki resim iki hızı gösterir. $q_1$ ve $q_2$'nin düzlemi, $e_1$ ve $e_2$'nin düzlemine $\lambda_3 / \lambda_2 = 0.25$ hızıyla ulaşır. Bu düzlemin içinde $q_1$, kuvvet yönteminde olduğu gibi $\lambda_2 / \lambda_1 = 2/3$ hızıyla $e_1$'e doğru döner.

::: figure fig:qra-subspace {fig=c3-qra-subspace width=0.9}
$A = \operatorname{diag}(3, 2, 0.5)$ ve iki başlangıç vektörüyle (gri) eş zamanlı yineleme. Noktalı yollar uçları $k = 1, 2, 3$ için izler. Bu vektörlerin düzlemi, $e_1$ ve $e_2$'nin düzlemine (gri kare) yaklaşır. Düzlemler arasındaki açının sinüsü 0.817, 0.329, 0.086 ve 0.022'dir ve $0.5 / 2 = 0.25$ çarpanıyla küçülür. İlk vektör $e_1$'e daha yavaş olan $2 / 3$ hızıyla döner.
:::

## QR algoritması

$p = n$ ve $\hat Q_0 = I$ alın. QR algoritması $A_0 = A$ alır ve $k = 1, 2, \dots$ için şunu uygular:
$$ A_{k - 1} = Q_k R_k , \qquad A_k = R_k Q_k . $$ {#eq:qra-unshifted}
$R_k = Q_k^{\mathsf T} A_{k - 1}$ olduğundan, her $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ matrisi $A$'ya ortogonal olarak benzerdir. Tersinir $A$ için, her $R_k$ pozitif köşegenli alındığında C1'de $A^{k} = \bar Q_k \bar R_k$ ve $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$ olduğu ispatlandı. Burada $\bar Q_k = Q_1 \cdots Q_k$ (@thm:evc-qr-simultaneous). Yani $\bar Q_k$, eş zamanlı yinelemenin $\hat Q_k$ matrisidir ve $A_k$, $A$'nın bu sütunlarda yazılmış hâlidir.

$\bar Q_k$'nın ilk $j$ sütunu bir değişmez alt uzaya yakın olsun. O zaman $A$ bunları neredeyse kendi gerdikleri uzaya götürür ve $A_k$'nın $j + 1, \dots, n$ satırları ile $1, \dots, j$ sütunlarındaki bloğu küçüktür. Özdeğerlerin modülleri birbirinden farklıysa böyle her blok sıfıra yakınsar. O zaman $A_k$, köşegeninde özdeğerler bulunan bir üst üçgensel matrise, yani $A$'nın bir Schur biçimine yakınsar.

Aynı ayrışım ters yinelemeyi de çalıştırır. $A^{k} = \bar Q_k \bar R_k$ eşitliğinden $(A^{\mathsf T})^{-k} = \bar Q_k \bar R_k^{-\mathsf T}$ elde ederiz. $\bar R_k^{-\mathsf T}$ alt üçgenseldir, bu yüzden $\bar Q_k$'nın son sütunu $(A^{\mathsf T})^{-k} e_n$ vektörünün bir katıdır. Böylece $A_k$'nın son satırı, $A^{\mathsf T}$ ile yapılan ters yinelemeden gelir ve köşegenden önceki elemanları $\lvert \lambda_n / \lambda_{n - 1} \rvert$ hızıyla küçülür.

## Kaydırmalar

$\lvert \lambda_{j + 1} / \lambda_j \rvert$ hızları 1'e yakın olabilir. $s_k$ kaydırmalı bir adım, $A_{k - 1} - s_k I = Q_k R_k$ ayrışımını yapar ve şunu tanımlar:
$$ A_k = R_k Q_k + s_k I = Q_k^{\mathsf T} A_{k - 1} Q_k . $$ {#eq:qra-shifted}
Yukarıdaki argüman $A - s I$'ya uygulanınca son satır, $s$ kaydırmasıyla ters yinelemeyi çalıştırır. O zaman $a_{n, n - 1}$ elemanı $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ çarpanıyla küçülür. Burada $\lambda_n$ artık $s$'ye en yakın özdeğerdir.

@fig:qra-opening içindeki resim, etkiyi 6 mertebeli ayrık Laplasyen üzerinde gösterir. Köşegeninde 2, yanında $-1$ vardır ve özdeğerleri $2 - 2 \cos(j \pi / 7)$'dir. Kaydırma olmadan $\lvert a_{65} \rvert$, en küçük iki özdeğerin oranı olan $0.198 / 0.753 = 0.263$ çarpanıyla küçülür. 12 adımdan sonra $1.1 \cdot 10^{-7}$'ye ulaşır.

$s = a_{66}$ Rayleigh kaydırması, $e_6$'nın Rayleigh bölümüdür. Burada işe yaramaz: kaydırma spektrumun merkezi olan 2'de kalır ve $\lvert a_{65} \rvert$ 0.45'te takılır. Wilkinson kaydırması dört adımda 0.50, $2.6 \cdot 10^{-2}$, $3.7 \cdot 10^{-6}$ ve $4.6 \cdot 10^{-17}$ verir. İyi seçilmiş bir kaydırmayla dört adım, kaydırmasız on iki adımdan üstündür.

Bölümün üç fikri bunlardır. Adım, bir Hessenberg matrisinde ucuzdur (@sec:qra-hessenberg, @sec:qra-step). Kaydırma, yakınsamayı hızlandırır (@sec:qra-shifts). Aynı anda iki kaydırma, gerçek bir matrisi gerçek tutar (@sec:qra-francis). Son iki kısım özdeğerleri ve özvektörleri sonuçtan okur ve simetrik durumu ele alır.

::: check chk:qra-subspace
1. QR algoritmasını kaydırmasız olarak, küçük köşegen dışı elemanlar eklenmiş $\operatorname{diag}(3, 2, 0.5)$ üzerinde çalıştırın. $(3, 2)$ elemanı her adımda hangi çarpanla küçülür? $(2, 1)$ elemanı hangi çarpanla küçülür?
2. @eq:qra-shifted içindeki $A_k$ neden $A$'ya benzerdir ve $A_k$'yı $A$'ya bağlayan ortogonal matris hangisidir?
3. $(2 - 2 \cos(\pi / 7)) / (2 - 2 \cos(2 \pi / 7)) = 0.263$ olduğunu kontrol edin.
:::
