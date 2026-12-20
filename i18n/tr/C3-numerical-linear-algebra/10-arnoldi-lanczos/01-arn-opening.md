---
title: Büyük bir matrisin birkaç özdeğeri
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/01-arn-opening.md
source_hash: "5bfe15ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, @sec:spm-opening içindeki $100 \times 100$ ızgaranın 5 noktalı matrisi olsun ve $n = 10\,000$ alalım. @prop:itm-laplacian-eigen gereğince özdeğerleri şunlardır:
$$ \lambda_{ij} = 4 - 2 \cos i \pi h - 2 \cos j \pi h , \qquad 1 \le i, j \le 100 , \quad h = 1/101 . $$
Bu özdeğerler $[4 - 4 \cos \pi h, \, 4 + 4 \cos \pi h] = [0.0019, 7.9981]$ aralığını doldurur. 10 000 özdeğerin hepsini değil, uçlardaki birkaçını istiyoruz.

Bölüm 7'deki QR algoritması hepsini bulur. $A$'yı 800 megabaytlık yoğun bir dizi olarak saklar ve ilk aşaması olan üç köşegenli biçime indirgeme yaklaşık $\frac{4}{3} n^{3} \approx 1.3 \cdot 10^{12}$ flop tutar. Büyük bir seyrek matris için kullanılan yöntem $A$'yı yalnızca $x \mapsto Ax$ çarpımları aracılığıyla kullanmalıdır. Bu matris için bir çarpım $2 \cdot 49\,600$ flop tutar.

C1'deki kuvvet yöntemi yalnızca çarpımları kullanır. Bir $x_0$ başlangıç vektöründen $x_k = A x_{k - 1} / \lVert A x_{k - 1} \rVert$ vektörünü ve $x_k^{\mathsf T} A x_k$ Rayleigh bölümünü oluşturur. Yakınsama hızı $\lambda_2 / \lambda_1$ oranına bağlıdır (@thm:evc-power-rate). Burada en büyük iki özdeğer $\lambda_1 = 7.998065$ ve $\lambda_2 = 7.995164$ olduğundan $\lambda_2 / \lambda_1 = 0.99964$ olur. 30 çarpımdan sonra Rayleigh bölümü hâlâ $\lambda_1$'in 0.142 altındadır.

Kuvvet yöntemi yalnızca son vektör $x_{30}$'u saklar, oysa 30 çarpım bütün bir uzayı gerer. Şu Krylov alt uzayına bakalım:
$$ \mathcal{K}_k(A, v) = \operatorname{span} \{ v, A v, \dots, A^{k - 1} v \} $$
@def:nla-krylov-subspace içinde tanımlanan bu uzay, $x_{k - 1}$'i ve bu vektörlerin her doğrusal bileşimini içerir. Bu uzaydaki en iyi yaklaşım çok daha iyidir. @fig:arn-opening, @sec:arn-lanczos içinde türetilen Lanczos sürecinin sonucunu gösteriyor. 30 çarpımdan sonra en büyük kestirim 7.9855'tir ve hata 0.0126'dır. Bu, kuvvet yönteminin hatasından on bir kat küçüktür. En küçük kestirim $\lambda_{\min}$'in 0.0111 üzerindedir. Kuvvet yöntemi ise kaydırma olmadan bunu hiç bulamaz.

$k$. adımda yöntem $k$ kestirim verir. Bunlara Ritz değerleri denir. En büyük ve en küçük olanlar spektrumun uçlarına hızla yaklaşır, içerdekiler ise yavaş yaklaşır. Maliyet küçüktür: 30 çarpım ve indirgeme bağıntısı için adım başına yaklaşık $9n$ flop, toplamda $10^{7}$ flop'tan az. Yalnızca özdeğerleri istiyorsak üç vektörlük bellek yeter.

::: check chk:arn-opening
1. @fig:arn-opening içindeki matrisin 49 600 sıfırdan farklı elemanı var. Resimdeki 30 çarpım kaç flop tutar ve bu, üç köşegenli biçime indirgemenin $1.3 \cdot 10^{12}$ flop'u ile nasıl karşılaştırılır?
2. Simetrik bir matris için kuvvet yönteminin Rayleigh bölümü neden hiçbir zaman $\lambda_{\max}$'ın üstüne çıkamaz?
3. Kuvvet yönteminin $x_{29}$ vektörü $\mathcal{K}_{30}(A, x_0)$ içinde yer alır. Bu, $\mathcal{K}_{30}$ üzerindeki en iyi Rayleigh bölümünün, kuvvet yönteminin 29 adım sonraki Rayleigh bölümünden en az onun kadar iyi olduğunu neden gösterir?
:::
