---
title: Arnoldi süreci
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/02-arn-arnoldi.md
source_hash: "d1672dce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$v, Av, A^{2} v, \dots$ vektörleri, kuvvet yönteminde olduğu gibi baskın özvektöre doğru döner. Bu yüzden $\mathcal{K}_k(A, v)$ için kötü bir tabandır. A2 bunun yerine Gram-Schmidt ile ortonormal bir taban kurdu (@prop:nla-arnoldi). Yöntemi hatırlıyoruz ve tabanına $v_1, \dots, v_k$ adını veriyoruz, çünkü $Q$ harfi QR adımlarının çarpanları için kullanılacak.

## Süreç ve bağıntısı

$A$ gerçek bir $n \times n$ matris ve $v \ne 0$ olsun. Her adım en yeni taban vektörünü $A$ ile çarpar ve çarpımı önceki bütün vektörlere ortogonal hâle getirir. Değiştirilmiş Gram-Schmidt ile, yani A1'in her izdüşümü hemen çıkaran sürümüyle, bu işleme **Arnoldi süreci** (Arnoldi process) denir.

::: algorithm alg:arn-arnoldi (Değiştirilmiş Gram-Schmidt ile Arnoldi süreci)
1. $v_1 \leftarrow v / \lVert v \rVert$
2. $j = 1, 2, \dots, k$ için:
3. | $w \leftarrow A v_j$
4. | $i = 1, \dots, j$ için:
5. | | $h_{ij} \leftarrow v_i^{\mathsf T} w$, $\ w \leftarrow w - h_{ij} v_i$
6. | $h_{j + 1, j} \leftarrow \lVert w \rVert$
7. | $h_{j + 1, j} = 0$ ise durun
8. | $v_{j + 1} \leftarrow w / h_{j + 1, j}$
:::

`examples/C3/krylov` içindeki `Arnoldi` Go fonksiyonu, $h_{j + 1, j} \le 10^{-12} \lVert A v_j \rVert$ olduğunda $h_{j + 1, j}$ değerini sıfır sayar. $i \le j + 1$ için $h_{ij}$ sayıları $(k + 1) \times k$ boyutlu bir üst Hessenberg matrisi $\tilde{H}_k$ oluşturur. $H_k$ bunun kare kısmıdır, yani ilk $k$ satırıdır. Sonraki teorem, $Q_k$ yerine $V_k$ yazılmış hâliyle @prop:nla-arnoldi ile aynıdır. Bağıntının $\tilde{H}_k$ kullanan biçimini de içerir.

::: theorem thm:arn-arnoldi-relation (Arnoldi bağıntısı) {lean="none: the statement is about the whole run of the Arnoldi process with its stopping test, and Mathlib has no Arnoldi process"}
Arnoldi süreci durmadan $k$ adım çalışsın. O zaman $v_1, \dots, v_k$, $\mathcal{K}_k(A, v)$ uzayının ortonormal tabanıdır ve $V_k = [v_1 \cdots v_k]$ için
$$ A V_k = V_{k + 1} \tilde{H}_k = V_k H_k + h_{k + 1, k} \, v_{k + 1} e_k^{\mathsf T} , \qquad H_k = V_k^{\mathsf T} A V_k . $$ {#eq:arn-arnoldi}
:::

::: proof
Önce değiştirilmiş Gram-Schmidt'in, klasik Gram-Schmidt'in sayıları olan $h_{ij} = v_i^{\mathsf T} A v_j$ değerlerini hesapladığını gösteririz. 5. satır $h_{ij}$ değerini hesapladığında vektör $w = A v_j - \sum_{l < i} h_{lj} v_l$ olur. $v_1, \dots, v_j$ ortonormal ise $l < i$ için $v_i^{\mathsf T} v_l = 0$ olur, dolayısıyla $v_i^{\mathsf T} w = v_i^{\mathsf T} A v_j$ bulunur.

$v_1, \dots, v_j$ vektörlerinin $\mathcal{K}_j(A, v)$ uzayının ortonormal tabanı olduğunu $j$ üzerinden tümevarımla ispatlarız. $j = 1$ için bu doğrudur. $j$ için doğru olsun. 5. satırdan sonra
$$ w = A v_j - \sum_{l = 1}^{j} h_{lj} v_l , \qquad v_i^{\mathsf T} w = h_{ij} - h_{ij} = 0 \quad (i \le j) . $$
Böylece $v_{j + 1} = w / h_{j + 1, j}$, $v_1, \dots, v_j$ vektörlerine ortogonal bir birim vektördür. Her $v_l$ vektörü $\mathcal{K}_j$ içinde olduğundan $A v_j \in A \mathcal{K}_j \subseteq \mathcal{K}_{j + 1}$ ve $v_{j + 1} \in \mathcal{K}_{j + 1}$ olur. $\mathcal{K}_{j + 1}$ uzayının boyutu en çok $j + 1$'dir ve uzay $j + 1$ ortonormal vektör içerir, dolayısıyla bu vektörler bir tabandır.

$v_{j + 1}$ tanımından $A v_j = \sum_{i = 1}^{j + 1} h_{ij} v_i$ elde edilir. Bu, $V_{k + 1} \tilde{H}_k$ çarpımının $j$. sütunudur ve birinci eşitliği ispatlar. İkinci eşitlik, $\tilde{H}_k$ matrisinin son satırını ayırır. Bunu soldan $V_k^{\mathsf T}$ ile çarpıp $V_k^{\mathsf T} V_k = I$ ve $V_k^{\mathsf T} v_{k + 1} = 0$ eşitliklerini kullanırsak $H_k = V_k^{\mathsf T} A V_k$ bulunur.
:::

@fig:arn-arnoldi-shape, @eq:arn-arnoldi içindeki şekilleri gösteriyor. Büyük $A$ matrisi yalnızca uzun ve ince $V_k$ ile çarpımda görünür. Küçük Hessenberg matrisi $H_k$, $v_1, \dots, v_k$ tabanında, $A$ operatörünün $\mathcal{K}_k$ ile sınırlandırılıp ardından $\mathcal{K}_k$ üzerine ortogonal izdüşüm alınmasıyla elde edilen operatörün matrisidir.

::: figure fig:arn-arnoldi-shape {fig=c3-arn-arnoldi-shape width=0.85}
$k = 4$ için $A V_k = V_{k + 1} \tilde{H}_k$ Arnoldi bağıntısındaki şekiller. $n \times n$ boyutlu $A$ matrisi ile $n \times k$ boyutlu $V_k$ matrisinin çarpımı, $n \times (k + 1)$ boyutlu $V_{k + 1}$ matrisi ile $(k + 1) \times k$ boyutlu üst Hessenberg matrisi $\tilde{H}_k$ çarpımına eşittir. $\tilde{H}_4$ matrisinin gölgeli elemanları sıfır değildir ve son satırında tek eleman $h_{5, 4}$ vardır.
:::

Kesin aritmetikte klasik ve değiştirilmiş Gram-Schmidt, ispatın gösterdiği gibi aynı $h_{ij}$ değerlerini verir. Kayan noktada değiştirilmiş Gram-Schmidt tabanı ortogonale daha yakın tutar. Yine de Krylov matrisinin sütunları bağımlıya yakın olduğunda ortogonalliği kaybeder. Householder yansımalı bir biçim yaklaşık iki katına mal olur ve $V_k$ matrisini çalışma duyarlığında ortogonal tutar. Birçok program bunun yerine her adımda Gram-Schmidt'i iki kez çalıştırır (@sec:arn-finite).

## Çöküş

Süreç $h_{j + 1, j} = 0$ olduğunda 7. satırda durur. Bu şanslı bir durumdur.

::: proposition prop:arn-breakdown (Çöküş, değişmez bir alt uzay demektir) {lean="none: the statement is about the run of the Arnoldi process and the minimal polynomial of a vector, and Mathlib has no Arnoldi process"}
Arnoldi süreci durmadan $j - 1$ adım çalışmış olsun. O zaman ancak ve ancak $\mathcal{K}_j(A, v)$ uzayı $A$ altında değişmez ise $h_{j + 1, j} = 0$ olur. Bu durum, ancak ve ancak $j$ sayısı $v$'nin minimal polinomunun, yani $p(A) v = 0$ koşulunu sağlayan en küçük dereceli monik $p$ polinomunun derecesi ise gerçekleşir. Bu durumda $A V_j = V_j H_j$ olur, $H_j$ matrisinin her özdeğeri $A$'nın bir özdeğeridir ve $H_j$'nin her $s$ özvektörü için $V_j s$, $A$'nın bir özvektörüdür.
:::

İspat @exr:arn-breakdown alıştırmasındadır.

## Maliyet

$j$. adım, $A$ ile bir çarpım, her biri $2n$ flop olan $j$ iç çarpım ve $j$ güncelleme $w - h_{ij} v_i$ maliyetine, norm ve ölçekleme için de $3n$ flop daha ekler. Böylece $k$ adım $k$ çarpıma ve
$$ \sum_{j = 1}^{k} (4 n j + 3 n) = 2 n k (k + 1) + 3 n k \approx 2 n k^{2} $$
flop'a mal olur. Bellek gereksinimi, $V_{k + 1}$ içindeki $k + 1$ vektör ile küçük $\tilde{H}_k$ matrisidir. Ortogonalleştirmenin maliyeti $k^{2}$ gibi büyür ve kısa sürede çarpımların maliyetini aşar. @exr:arn-arnoldi-cost, $n = 10^{6}$ için sayıları hesaplar. Bu büyüme, @sec:arn-restart içindeki yeniden başlatmaların ve $A$ simetrik olduğunda @sec:arn-lanczos içindeki kısa indirgeme bağıntısının nedenidir.

::: check chk:arn-arnoldi
1. $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $v = e_1$ için bir Arnoldi adımı çalıştırın. $h_{11}$, $h_{21}$ ve $v_2$ nedir?
2. $i > j + 1$ için $h_{ij}$ elemanı neden sıfırdır?
3. $n = 10^{6}$ için 50 Arnoldi adımı kaç megabayt bellek ister?
:::
