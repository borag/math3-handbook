---
title: Alıştırmalar
source: content/A1-linear-algebra/09-markov-graphs-odes/exercises.md
source_hash: "45075422"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mk-steady-two {level=1}
Bu stokastik matrislerin özdeğerlerini ve durağan durumlarını bulun. Hangi zincirler her başlangıçtan durağan durumlarına yakınsar?

1. $\begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7 \end{bmatrix}$
2. $\begin{bmatrix} 0.5 & 0.25 \\ 0.5 & 0.75 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 0.4 \\ 0 & 0.6 \end{bmatrix}$
:::

::: exercise exr:mk-weather-days {level=1}
@ex:mk-weather içindeki hava zincirinde bugün yağmurlu. Yarın ve öbür gün güneşli, bulutlu ve yağmurlu olma olasılıklarını önce $P$ ile, sonra $P^k\mathbf{x} = \mathbf{q} + 0.4^k(\mathbf{x} - \mathbf{q})$ formülüyle bulun.
:::

::: exercise exr:dyn-solve-two {level=1}
Her sistemi matrisinin özvektörleriyle çözün ve cevabınızı $t = 0$ için ve denklemde kontrol edin.

1. $\mathbf{x}' = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (2, 0)$
2. $\mathbf{x}' = \begin{bmatrix} -4 & 2 \\ 1 & -3 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (0, 3)$
:::

::: exercise exr:lap-star {level=1}
Yıldız çizgesinde 1 köşesi, 2, 3 ve 4 köşelerinin her birine bağlıdır ve başka ayrıt yoktur. Her ayrıtı 1 köşesinden dışarı doğru yönlendirin. $B$ geliş matrisini ve $L$ Laplace matrisini yazın, $L = B^{\mathsf T}B$ olduğunu kontrol edin ve $N(L)$'yi bulun. $(0, 1, -1, 0)$ ve $(3, -1, -1, -1)$ vektörlerinin $L$'nin özvektörleri olduğunu gösterin ve dört özdeğerin hepsini bulun.
:::

::: exercise exr:dyn-exp-compute {level=1}
Her matris için $e^{tA}$'yı hesaplayın.

1. $\begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 2 \\ 0 & 0 \end{bmatrix}$
3. $\begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}$
4. $\begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}$
:::

::: exercise exr:mk-population {level=2}
Üç telefon şirketi bir pazarı paylaşıyor. Her yıl bir şirket, 1. ya da 2. şirketse müşterilerinin $\%80$'ini, 3. şirketse $\%50$'sini elinde tutuyor. 1. şirket müşterilerinin $\%10$'unu diğerlerinin her birine kaybediyor. 2. şirket de $\%10$'unu diğerlerinin her birine kaybediyor. 3. şirket $\%10$'unu 1. şirkete, $\%40$'ını 2. şirkete kaybediyor. Stokastik matrisi yazın, üç şirketin uzun vadeli paylarını bulun ve payların bugünkü paylara neden bağlı olmadığını açıklayın.
:::

::: exercise exr:lap-path-cycle {level=2}
1. $1 - 2 - 3 - 4$ yol çizgesinin Laplace matrisini yazın. $(1, -1, -1, 1)$ vektörünün 2 özdeğeri için bir özvektör olduğunu gösterin. $2 - \sqrt2$ sayısının da bir özdeğer olduğunu bilerek dört özdeğerin hepsini bulun.
2. $1 - 2 - 3 - 4 - 1$ döngü çizgesinin Laplace matrisini yazın, özdeğerlerini ve özvektörlerden oluşan bir taban bulun.
3. İki çizgeden hangisinin cebirsel bağlantılılığı daha büyüktür? Cevabı sözle açıklayın.
:::

::: exercise exr:dyn-classify {level=2}
İzden ve determinanttan, $\mathbf{x}' = A\mathbf{x}$ sisteminin nasıl bir faz portresi olduğuna ve kararlı olup olmadığına karar verin.

1. $\begin{bmatrix} 1 & 2 \\ 3 & 0 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 3 \\ -3 & -1 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
4. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
5. $\begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix}$
:::

::: exercise exr:mk-pagerank-three {level=2}
Bir webde üç sayfa var. 1. sayfa 2. sayfaya, 2. sayfa 1. ve 3. sayfalara, 3. sayfa 1. sayfaya bağlantı veriyor.

1. $M$ bağlantı matrisini yazın ve durağan durumunu bulun.
2. $\alpha = \tfrac12$ sönümleme çarpanı için PageRank, $\mathbf{r} = \alpha M\mathbf{r} + \frac{1 - \alpha}{3}\mathbf{1}$ denklemini sağlar. Bu sistemi kesin olarak çözün.
3. Sönümlemeden hangi sayfa kazanç sağlar ve neden?
:::

::: exercise exr:dyn-second-order {level=2}
$y'' - y' - 2y = 0$ denklemini $\mathbf{x} = (y, y')$ ile $\mathbf{x}' = A\mathbf{x}$ sistemi olarak yazın. $A$'nın özdeğerlerini ve $y(0) = 1$, $y'(0) = 0$ koşullarını sağlayan çözümü bulun. Sistem nasıl bir portreye sahiptir?
:::

::: exercise exr:dyn-euler-step {level=2}
$\mathbf{x}' = A\mathbf{x}$ sisteminde $A = \begin{bmatrix} -1 & 0 \\ 0 & -100 \end{bmatrix}$.

1. Sistemin kararlı olduğunu gösterin.
2. Euler yöntemi hangi $h > 0$ adımları için kararlıdır?
3. $\mathbf{x}_0 = (1, 1)$ başlangıcından $h = 0.03$ ile ne olur? Kesin örneklerle, yani $e^{khA}\mathbf{x}_0$ ile karşılaştırın.
:::

::: exercise exr:mk-stochastic-proof {level=3 lean=true}
@thm:stochastic-eigenvalue için devrik üzerinden ikinci bir ispat verin. $P^{\mathsf T}\mathbf{1} = \mathbf{1}$ olduğunu gösterin. Sonra $\mathbf{w} \ne \mathbf{0}$ için $P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$ olsun, $|w_i|$ en büyük olacak şekilde $i$ seçin ve eşitliğin iki tarafının $i$. elemanlarının büyüklüklerini karşılaştırın. $P$ ve $P^{\mathsf T}$ neden aynı özdeğerlere sahiptir?
:::

::: exercise exr:lap-cycle-fourier {level=3}
$L$, köşeleri $0, 1, \dots, n - 1$ ve ayrıtları $n$ modülünde sayılan $\{j, j + 1\}$ olan döngü çizgesinin Laplace matrisi olsun ($n \ge 3$). $k = 0, 1, \dots, n - 1$ için $\theta = 2\pi k/n$ alın ve $\mathbf{c}_k$ ile $\mathbf{s}_k$ vektörlerinin elemanları $\cos j\theta$ ve $\sin j\theta$ olsun.

1. $L\mathbf{c}_k = (2 - 2\cos\theta)\mathbf{c}_k$ ve $L\mathbf{s}_k = (2 - 2\cos\theta)\mathbf{s}_k$ olduğunu gösterin.
2. $n = 5$ ve $n = 6$ için $L$'nin özdeğerlerini katlılıklarıyla listeleyin.
3. Cebirsel bağlantılılık $2 - 2\cos(2\pi/n)$ değerinin $n$ büyürken 0'a gittiğini gösterin. Bu, uzun döngüler hakkında ne söyler?

Elemanları $\omega^{jk}$ olan karmaşık vektörler, $\omega = \cos(2\pi/n) + i\sin(2\pi/n)$ için, ayrık Fourier vektörleridir ve $\mathbf{c}_k$ ile $\mathbf{s}_k$ bunların gerçek ve sanal kısımlarıdır.
:::

::: exercise exr:dyn-exp-sum {level=3 lean=true}
$A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ve $B = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ olsun.

1. $e^A$, $e^B$ ve $e^Ae^B$'yi hesaplayın.
2. $(A + B)^2 = I$ olduğunu gösterin ve $e^{A+B}$'yi $\cosh 1 = (e + e^{-1})/2$ ve $\sinh 1 = (e - e^{-1})/2$ serileriyle hesaplayın.
3. $e^{A+B} \ne e^Ae^B$ sonucuna varın. Sonra $AB = BA$ olduğunda her $t$ için $e^{t(A+B)} = e^{tA}e^{tB}$ olduğunu ispatlayın.
:::

::: exercise exr:mk-mixing {level=3 compute=true}
`examples/A1/markov/markov.go` dosyasındaki `Iterate` fonksiyonunu $10^{-10}$ toleransıyla kullanın.

1. @ex:mk-city zincirinin $(1, 0)$ başlangıcından ve hava zincirinin $(0, 0, 1)$ başlangıcından adım sayılarını sayın.
2. Sayıları ikinci özdeğerden tahmin edin: iki adımın farkı $|\lambda_2|^k$ gibi azalır.
3. Düzenli olan $\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$ zincirini $(1, 0)$ başlangıcından çalıştırın ve adım sayısını özdeğerlerinden açıklayın.
:::

::: exercise exr:lap-matrix-tree {level=4 source=kirchhoff1847}
Bağlantılı bir çizgede bir [kapsayan ağaç]{.idx}, $n$ köşenin hepsini bağlayan $n - 1$ ayrıttan oluşan bir kümedir. Kirchhoff'un [matris-ağaç teoremi]{.idx}, kapsayan ağaç sayısının, $L$'den herhangi bir $i$ için $i$. satırı ve $i$. sütunu silerek elde edilen $L_0$ matrisinin determinantı olduğunu söyler.

1. Teoremi, kapsayan ağaçları listeleyerek üçgen, 4 köşeli döngü ve @ex:lap-square içindeki köşegenli kare için kontrol edin.
2. Teoremi ispatlayın. $B$'den $i$. sütunu silerek $B_0$'ı elde edin, böylece $L_0 = B_0^{\mathsf T}B_0$ olur. $S$, $B_0$'ın $n - 1$ satırlık kümeleri üzerinde değişmek üzere $\det(B_0^{\mathsf T}B_0) = \sum_S (\det B_S)^2$ Cauchy-Binet formülünü kullanın ve $S$'nin ayrıtları bir kapsayan ağaç oluşturuyorsa $\det B_S = \pm 1$, oluşturmuyorsa 0 olduğunu gösterin.
3. $n$ köşeli tam çizgenin $n^{n-2}$ kapsayan ağaca sahip olduğunu gösterin. Bu, Cayley'nin bir formülüdür.
:::

::: exercise exr:mk-random-surfer {level=4 source=brin1998 compute=true}
@sec:pagerank kısmındaki rastgele gezgini @fig:pagerank-web içindeki webde simüle edin. Her adımda $\alpha = 0.85$ olasılıkla bulunduğu sayfanın rastgele bir bağlantısını izleyin, aksi hâlde rastgele bir sayfaya atlayın.

1. $10^6$ adımda her sayfaya yapılan ziyaretleri sayın ve payları @alg:pagerank ile hesaplanan PageRank ile karşılaştırın. Hata adım sayısına nasıl bağlıdır?
2. $\alpha = 0.99$ ile tekrarlayın ve gördüğünüzü @fig:pagerank-convergence ile açıklayın.
3. Brin ve Page, PageRank'i rastgele bir gezginin bir sayfayı ziyaret etme olasılığı olarak anlatır [@brin1998, Kısım 2.1.2]. Uzun bir yürüyüşteki ziyaret paylarının neden $G$'nin durağan durumuna yaklaştığını açıklayın.
:::

## Konuşalım

- @ex:mk-weather içindeki uzun vadeli havanın bugünkü havaya neden bağlı olmadığını bir arkadaşınıza formülsüz açıklayın. Sonra kendi hayatınızdan bir Markov zincirinin modelleyebileceği bir süreç bulun ve durumlarının ve adımlarının ne olduğunu söyleyin.
- PageRank bir sayfayı, ona bağlantı veren sayfalara göre sıralar. Bir kişinin sahte sayfalarla bir sayfanın sırasını nasıl yükseltmeye çalışabileceğini ve sönümleme çarpanının etkiyi nasıl sınırladığını bir arkadaşınızla tartışın.
- Bir Laplace matrisinin ikinci en küçük özdeğeri, çizge neredeyse ikiye bölünmüşse küçüktür. Yollar, arkadaşlıklar ya da elektrik hatları gibi gündelik hayattan hangi çizgelerin küçük bir $\lambda_2$'ye sahip olacağını ve bunun neden önemli olduğunu tartışın.
- Küçük bir proje: bir dengenin yakınındaki iki rakip türün modelini $\mathbf{x}' = A\mathbf{x}$ olarak yazın. $A$ için sayılar seçin, faz portresini bu bölümün programlarıyla çizin ve dengenin kararlı olup olmadığına karar verin.
