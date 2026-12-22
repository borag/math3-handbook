---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/exercises.md
source_hash: "d491faf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:psv-rod-two {level=1}
Isı denklemini, uçları $0$'da olan $0 < x < \pi$ çubuğu üzerinde ve $\sin x + 3 \sin 2x$ başlangıcıyla çözün. İkinci dalganın büyüklüğü hangi anda birincininkinin $\%1$'idir?
:::

::: exercise exr:psv-square-five {level=1}
Birim karenin ilk beş farklı özdeğerini ve her birinin katlılığını bulun. @eq:psv-box eşitliğini kullanın.
:::

::: exercise exr:psv-disc-data {level=1}
Birim diskte sınır değerleri $\cos^2\theta$ olan harmonik fonksiyonu, $x$ ve $y$'nin bir polinomu olarak bulun. Sonra sürekli bir $g(\theta)$ için çözümü $r^m \cos m\theta$ ve $r^m \sin m\theta$ fonksiyonlarının bir serisi olarak yazın. Seri $r < 1$ için neden yakınsar?
:::

::: exercise exr:psv-p2 {level=1}
$z = r\cos\theta$ olmak üzere $r^2 P_2(\cos\theta)$ ve $r^3 P_3(\cos\theta)$'yı $x$, $y$, $z$'nin polinomları olarak yazın. Birincisinin harmonik olduğunu kontrol edin. Birim yuvarda sınır değerleri $z^2$ olan harmonik fonksiyon hangisidir?
:::

::: exercise exr:psv-insulated {level=2}
Bir $0 < x < L$ çubuğunun uçları yalıtılmıştır, $u_x = 0$. $g$, $[0, L]$ üzerinde sürekli olsun. Isı denklemini bir kosinüs serisiyle çözün ve $u$'nun $t = 0$'a kadar sürekli olduğunu ispatlayın. Maksimum ilkesi yerine, $K_t$, @eq:pht-kernel ısı çekirdeği olmak üzere, $K_t * G$'nin $\max |G|$ ile sınırlı olduğunu kullanın. $u$'nun $g$'nin ortalamasına yakınsadığını gösterin ve hızı verin.
:::

::: exercise exr:psv-rectangle-ab {level=2}
$a \ge b$ olsun. $(0, a) \times (0, b)$ dikdörtgeninin özdeğerlerini bulun. Alanı $1$ olan hangi dikdörtgenin $\lambda_1$'i en küçüktür? Hangi $a$ ve $b$ için $\lambda_2$ çift katlıdır? $a > b$ ise $\lambda_3$'e hangi çarpım karşılık gelir?
:::

::: exercise exr:psv-ball {level=2}
$0$'daki değeri $\pi$ olmak üzere $\frac{\sin \pi r}{r}$'nin, $\mathbb{R}^3$'ün birim yuvarının $\pi^2$ özdeğerine ait bir özfonksiyonu olduğunu gösterin. Neden $\lambda_1 = \pi^2$'dir?
:::

::: exercise exr:psv-plucked {level=2}
$L$ uzunluğundaki bir tel, ortasından $h$ yüksekliğine çekilip bırakılıyor. Demek ki $g(x) = \frac{2h}{L} \min(x, L - x)$'tir ve başlangıçtaki hız $0$'dır. Seriyi bulun. Düzgün yakınsadığını ve @eq:psv-dalembert eşitliğinin geçerli olduğunu gösterin. $u$ nerede türevlenebilir değildir? $u$ dalga denklemini hangi anlamda çözer?
:::

::: exercise exr:psv-trial-square {level=2}
Birim kare üzerinde $x(1 - x)y(1 - y)$'yi deneme fonksiyonu olarak kullanın. Sınırı $\lambda_1$ ile karşılaştırın. $\pi$ için hangi sınır çıkar?
:::

::: exercise exr:psv-poincare {level=3}
@prop:psv-poincare önermesini ispatlayın. Düzlemler arasındaki bölgeyi boydan boya geçen bir doğru üzerinde bir test fonksiyonuyla başlayın ve onun sinüs serisini kullanın. Son iddia için $(u_j)$, $D(u, u)^{1/2}$ normu için bir Cauchy dizisi olsun.
:::

::: exercise exr:psv-dimension {level=3}
@prop:psv-dimension önermesini ispatlayın. Gerçek katsayılı $p$ ve $q$ polinomları için $p(\partial)$, $x_i$ yerine $\partial_i$ konarak elde edilen diferansiyel operatör ve $[p, q] = (p(\partial) q)(0)$ olsun. Bunun $\mathcal{P}_l$ üzerinde bir iç çarpım olduğunu ve $[r^2 s, q] = [s, \Delta q]$ olduğunu gösterin. 3\. madde için birim yuvarda Green'in ikinci özdeşliğini kullanın.
:::

::: exercise exr:psv-addition {level=3}
$Y_1, \dots, Y_{2l+1}$, $l$ dereceli küresel harmoniklerin bir ortonormal tabanı olsun. Toplama teoremi, $\omega, y \in S$ için şunu söyler:
$$ \sum_{j=1}^{2l+1} Y_j(\omega) Y_j(y) = \frac{2l+1}{4\pi} P_l(\omega \cdot y) . $$
Bunu $l = 1$ için doğrudan bir hesapla kontrol edin. Sonra bütün $l$'ler için ispatlayın.
:::

::: exercise exr:psv-monotone {level=3}
@cor:psv-monotone sonucunu ispatlayın. Yalıtılmış kenarlar için bir dikdörtgenin özdeğerleri, @prop:psv-rectangle önermesindeki kosinüs çarpımlarına karşılık gelir ve en düşüğü $0$'dır. Birim karenin içinde, yalıtılmış kenarlarla ikinci özdeğeri kareninkinden küçük olan bir dikdörtgen bulun.
:::

::: exercise exr:psv-neumann-cube {level=3}
@lem:psv-cube lemmasındaki $N_1$ fonksiyonu, yan yüzleri yalıtılmış bir küpün özdeğerlerini sayar.

1. $N_0$ ve $N_1$'in aynı @eq:psv-weyl yasasına uyduğunu gösterin.
2. $n = 2$ olsun. $N_1 - N_0 = 2\lfloor R \rfloor + 1$ olduğunu gösterin ve $|m| \le R$ olan bütün $m \in \mathbb{Z}^2$'lerin $L(R)$ sayısını $N_0$ ve $\lfloor R \rfloor$ ile ifade edin.
3. $L(R) = \pi R^2 + o(R)$ olduğu bilinmektedir. Bir kare için $N_0$'ın ve $N_1$'in ikinci terimini bulun ve işaretlerini karşılaştırın.
:::

::: exercise exr:psv-weyl-courant {level=4 source=weyl1912}
Weyl integral operatörleriyle, Courant ise min-max formülüyle [@courant1920] çalıştı. Kompakt öz-eşlenik bir $T$ operatörü için $\mu_1(T) \ge \mu_2(T) \ge \cdots$, onun yinelenerek yazılan pozitif özdeğerleri, yalnızca sonlu çoklukta varsa ardından gelen sıfırlarla birlikte, olsun.

1. $i, j \ge 1$ için $\mu_{i+j-1}(T_1 + T_2) \le \mu_i(T_1) + \mu_j(T_2)$ Weyl eşitsizliğini ispatlayın.
2. $k \to \infty$ iken $k \mu_k(T_1) \to A$, $k \mu_k(T_2) \to 0$ ve $k \mu_k(-T_2) \to 0$ olsun. $k \mu_k(T_1 + T_2) \to A$ olduğunu gösterin. Demek ki operatördeki küçük bir değişiklik yasayı değiştirmez.
3. $U \subset \mathbb{R}^2$ sınırlı ve açık olsun. $0 < \rho \le 1$ için, $\partial U$'ya uzaklığı en çok $\rho$ olan noktaların kümesinin alanı en çok $C_0 \rho$ olsun. Courant'ın bulduğu türden şu hata sınırını ispatlayın:
$$ \Big| N(\lambda) - \frac{|U| \lambda}{4\pi} \Big| \le C \sqrt\lambda \log \lambda \qquad (\lambda \ge 2) . $$
$\partial U$'dan uzakta büyük, onun yakınında küçük kareler kullanın; kenarları $1, \frac12, \frac14, \dots$ olsun ve yaklaşık $\frac{1}{\sqrt\lambda}$'ya kadar insin.
:::

::: exercise exr:psv-isospectral {level=4 source=gordonwebbwolpert1992}
Gordon, Webb ve Wolpert, eş olmayan ve özdeğerleri aynı olan iki düzlem bölgesi buldu. Bu, Buser, Conway, Doyle ve Semmler'in bu türden bir çift için verdiği bir ispattır [@buserconwaydoylesemmler1994].

$T$, eşkenar bir üçgene yakın, $a$, $b$, $c$ kenarlarının uzunlukları birbirinden farklı bir üçgen olsun. Bir üçgene kenarlarından biri üzerinde yapıştırılan bir kopya, onun bu kenara göre ayna görüntüsüdür. $U$ bölgesi, yedi üçgenin bir birleşiminin içidir. $1$, $2$, $4$'ü $0$ üçgenine $a$, $b$, $c$ kenarları üzerinde yapıştırın. Sonra $6$'yı $1$'e $c$ üzerinde, $5$'i $2$'ye $a$ üzerinde ve $3$'ü $4$'e $b$ üzerinde yapıştırın. $U'$ bölgesi $0'$'den aynı yolla kurulur, ama ikinci adımda $6'$'yı $1'$'e $b$ üzerinde, $5'$'yi $2'$'ye $c$ üzerinde ve $3'$'ü $4'$'e $a$ üzerinde yapıştırın.

1. Özdeğerleri aynı olan iki sınırlı açık kümenin, sınırları sıfır ölçülü kümelerse, hacimlerinin aynı olduğunu gösterin.
2. $U$ üzerindeki bir $f$ fonksiyonunu $T$ üzerindeki yedi $f_0, \dots, f_6$ fonksiyonuna katlayın. $V(U)$'dan $V(U')$'ye, $f_0' = f_1 + f_2 + f_4$ ve $f_1' = f_0 + f_5 - f_4$ ile başlayan bir $f \mapsto f'$ dönüşümü arayın. Bunun özfonksiyonları özfonksiyonlara götürdüğünü ve $U$ ile $U'$'nün özdeğerlerinin, aynı katlılıklarla, aynı olduğunu ispatlayın.
3. $U$ ve $U'$'nün eş olmadığını gösterin.
:::

::: exercise exr:psv-count-disc {level=2 compute=true}
Birim diskin $N(\lambda)$'sını, $\lambda = 100$, $400$, $1000$, $2500$ ve $10\,000$ için Bessel fonksiyonlarının sıfırlarından hesaplayın. $\frac\lambda4$ ile ve $\frac\lambda4 - \frac{\sqrt\lambda}{2}$ ile karşılaştırın. $j_{m,k} \le \sqrt\lambda$ olan hiçbir sıfırı bulunmayan ilk $m$'de neden durabilirsiniz?
:::

::: exercise exr:psv-lean {level=1 lean=true}
Lean'de Mathlib ile, her $n$ doğal sayısı için $e^{-n^2 t} \sin nx$ fonksiyonunun $u_t = u_{xx}$ denklemini çözdüğünü ve $x = 0$ ile $x = \pi$ için $0$ olduğunu ispatlayın.
:::

## Konuşalım

- Bernoulli bir telin aynı anda birkaç ton verdiğini duydu ve her hareketin sinüs dalgalarının bir toplamı olduğu sonucuna vardı. Kulakları neyi ispatladı, neyi ispatlamadı?
- Bir davulun neden belirgin bir perdesi olmadığını, bir telin ise neden olduğunu bir arkadaşınıza açıklayın. Ona bir perde vermek için bir davulda neyi değiştirirdiniz?
- Weyl yasası bir davulun alanını duyar. Tonların bir listesi başka hangi olguları içerebilir?
- Proje: yuvarlak bir kâsenin üzerine ince bir örtü gerin, üzerine tuz serpin ve ona doğru şarkı söyleyin ya da yakınına bir hoparlör koyun. Farklı tonlarda tuzun üzerinde durduğu çizgileri çizin ve her resim için $m$ ve $k$'yi bulun.
