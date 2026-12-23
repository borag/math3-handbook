---
title: Bir Markov zincirinin ne kadar hızlı karıştığı
source: content/A2-advanced-linear-algebra/13-matrix-analysis/07-man-markov.md
source_hash: "0e6868ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, $P$ köşegenleştirilebilir olduğunda düzenli bir zincir için $P^k x \to q$ olduğunu ispatladı. Şimdi spektral yarıçap, $P$ üzerinde hiçbir koşul olmadan her düzenli zincir için hızı verir. A1'deki gibi $P$ stokastiktir, sütunları olasılık vektörleridir ve $q$ durağan durumdur. $\mathbf{1} = (1, \dots, 1)$ yazarız, böylece $\mathbf{1}^{\mathsf T} P = \mathbf{1}^{\mathsf T}$ ve $\mathbf{1}^{\mathsf T} q = 1$ olur.

::: theorem thm:man-markov-rate (Bir Markov zincirinin hızı) {lean="none: the proof needs the Perron-Frobenius theorem for primitive matrices and Gelfand's formula for the matrix Q, and it is long"}
$P$, durağan durumu $q$ olan ilkel bir stokastik matris olsun. $\gamma$, $P$'nin $1$ özdeğeri dışındaki özdeğerlerinin en büyük büyüklüğü olsun ve $n = 1$ için $\gamma = 0$ olsun. O zaman $\gamma < 1$ olur ve $Q = P - q \mathbf{1}^{\mathsf T}$ için
$$ P^k x - q = Q^k x, \qquad \lim_{k \to \infty} \lVert Q^k \rVert^{1/k} = \gamma , $$
bağıntıları her olasılık vektörü $x$ için, her $k \ge 1$ için ve her operatör normu için geçerlidir. Yani her $\varepsilon > 0$ için bir $C_\varepsilon$ sabitiyle $\lVert P^k x - q \rVert \le C_\varepsilon (\gamma + \varepsilon)^k$ olur.
:::

::: proof
$P q \mathbf{1}^{\mathsf T} = q \mathbf{1}^{\mathsf T}$ ve $q \mathbf{1}^{\mathsf T} P = q \mathbf{1}^{\mathsf T}$ eşitlikleri vardır, ayrıca $(q \mathbf{1}^{\mathsf T})^2 = q \mathbf{1}^{\mathsf T}$ olur. Yani $Q q \mathbf{1}^{\mathsf T} = 0$ ve $q \mathbf{1}^{\mathsf T} Q = 0$ olur. $P^k = (Q + q \mathbf{1}^{\mathsf T})^k$ açılımında her karma çarpım $0$ olur, bu yüzden $P^k = Q^k + q \mathbf{1}^{\mathsf T}$ ve $P^k x = Q^k x + q$ olur. Sonra, $W$, $\mathbf{1}^{\mathsf T} v = 0$ olan $v$ vektörlerinin alt uzayı olsun. O zaman $\mathbb{C}^n$, $W$ ile $q$'nun doğrusunun direkt toplamıdır. $P$ ve $Q$ ikisi de $W$'yi $W$'ye gönderir ve $W$ üzerinde aynıdırlar, ayrıca $Pq = q$ ve $Qq = 0$ olur. Yani $Q$'nun özdeğerleri $0$ ile $P$'nin $W$ üzerindeki özdeğerleridir. Bunlar, $P$'nin özdeğerlerinden $1$'in bir kopyası çıkarılınca kalanlardır. @thm:man-perron-frobenius gereğince $\rho(P) = 1$ basit bir özdeğerdir ve diğer her özdeğerin büyüklüğü 1'den küçüktür. Yani $\rho(Q) = \gamma < 1$ olur ve @thm:man-gelfand limiti verir.
:::

$1 - \gamma$ sayısı zincirin spektral aralığıdır. $\gamma^k = e^{k \ln \gamma}$ ve $-\ln \gamma \ge 1 - \gamma$ olduğu için, adım sayısı çok olduğunda $q$'ya olan uzaklık yaklaşık $1 / (1 - \gamma)$ adımda $1/e$ katına iner. Küçük bir aralık yavaş karışma demektir.

Örnek olarak $n$ durumlu bir döngü üzerinde tembel rastgele yürüyüşü alın. Her adımda olasılık $1/2$ ile yerinde kalır ve her komşuya olasılık $1/4$ ile geçer. Yani $P = \frac12 I + \frac14 (C + C^{\mathsf T})$ olur, burada $C$, $n$. mertebeden devirli kaydırmadır. $C$'nin özdeğerleri $n$. dereceden birim kökler $\omega^j$ olduğu için $P$'nin özdeğerleri şunlardır:
$$ \frac{1 + \cos(2\pi j / n)}{2}, \qquad j = 0, 1, \dots, n - 1 . $$
Burada $\gamma = (1 + \cos(2\pi/n))/2$ ve aralık $\sin^2(\pi / n) \approx \pi^2 / n^2$ olur. @fig:man-mixing ile gösterildiği gibi, uzunluğu iki katı olan bir döngü yaklaşık dört katı kadar adım ister.

::: figure fig:man-mixing {fig=a2-man-mixing width=0.95}
8 ve 16 durumlu döngülerde tembel yürüyüş için $\lVert P^k e_1 - q \rVert_1$ uzaklığı. Yürüyüş 1. durumdan başlar ve uzaklık her beşinci adımda logaritmik ölçekte çizilir. Kesikli çizgiler $1.2 \gamma^k$ eğrileridir: 8 durum için $\gamma = 0.854$, 16 durum için $0.962$. 16 durumlu yürüyüş aynı uzaklık için yaklaşık dört katı kadar adım ister.
:::

Tembellik olmadan, durum sayısı çift olan bir döngü üzerindeki yürüyüş hiç karışmaz. Sade yürüyüşün $n$ çiftken $\cos \pi = -1$ özdeğeri vardır, matrisi indirgenemezdir ama ilkel değildir ve $P^k e_1$ çift numaralı ve tek numaralı durumlar arasında gidip gelir. Frobenius bu tür bütün matrislerin biçimini buldu: büyüklüğü $r$ olan özdeğerler, bir $h$ mertebesinin birim köklerinin $r$ katıdır; $h$ çizgenin periyodudur [@frobenius1912; @seneta2006, Bölüm 1]. @exr:man-periodic bunun bir kısmını ispatlar. @exr:man-steady-exists alıştırmasında görüldüğü gibi, indirgenemez bir zincirin yine de tek bir durağan durumu vardır, ama $P^k x$ ona yakınsamak zorunda değildir. P1 Markov zincirlerini olasılık açısından ele alır ve D. Levin ile Y. Peres'in kitabı [@levin2017] karışma sürelerini derinlemesine inceler.

::: check chk:man-markov
1. $P = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix}$ zinciri $x$'ten başlıyor. Kaç adım sonra $\lVert P^k x - q \rVert$ değeri, $\lVert x - q \rVert$ değerinin en çok $10^{-6}$ katı olur?
2. 4 durumlu bir döngü üzerindeki tembel yürüyüş için $\gamma$ değerini bulun.
3. 4 durumlu bir döngü üzerindeki sade yürüyüş neden yakınsamaz?
:::
