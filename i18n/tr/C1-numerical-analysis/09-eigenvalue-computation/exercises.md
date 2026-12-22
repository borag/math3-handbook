---
title: Alıştırmalar
source: content/C1-numerical-analysis/09-eigenvalue-computation/exercises.md
source_hash: "b957c6d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:evc-power-steps {level=1}
$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ olsun; özdeğerleri 3 ve 1'dir. $x_0 = (1, 0)^{\mathsf T}$ alın.

1. Kuvvet yönteminin üç adımını yapın. Her vektörü ilk elemanı 1 olacak şekilde ölçekleyin ve her vektörün Rayleigh bölümünü verin.
2. $v_1 = (1, 1)^{\mathsf T}$ için $k = 0, 1, 2, 3$ değerlerinde $\tan \angle(x_k, v_1)$ değerini hesaplayın ve oranları @thm:evc-power-rate ile karşılaştırın.
3. Rayleigh bölümlerinin hatalarını @eq:evc-rayleigh-error ile karşılaştırın.
:::

::: exercise exr:evc-rayleigh-vector {level=1}
$A$, köşegeninde 2 ve köşegenin yanında 1 olan $3 \times 3$ üç köşegenli matris olsun ve $x = (1, 1, 1)^{\mathsf T}$ alın. Özdeğerler $2 - \sqrt{2}$, $2$ ve $2 + \sqrt{2}$'dir ve $v = (1, \sqrt{2}, 1)^{\mathsf T}$ vektörü $2 + \sqrt{2}$ özdeğeri için bir özvektördür.

1. $R(x)$ değerini ve $2 + \sqrt{2}$ için bir kestirim olarak hatasını hesaplayın.
2. $\sin^{2} \angle(x, v)$ değerini ve @thm:evc-rayleigh-symmetric ile verilen sınırı hesaplayın.
3. Sınır burada eşitlikle sağlanır. Nedenini açıklayın.
:::

::: exercise exr:evc-sturm-3x3 {level=1}
$T$, @exr:evc-rayleigh-vector alıştırmasındaki matris olsun.

1. $x = 0, 1.5, 2.5$ ve $4$ için $d_1, d_2, d_3$ pivotlarını ve Sturm sayımını hesaplayın.
2. Her özdeğer için onu içeren ve uzunluğu en çok 2 olan bir aralık çıkarın ve bunu özdeğerlerle kontrol edin.
3. $x = 1$ bu matris için neden kötü bir seçimdir?
:::

::: exercise exr:evc-companion-cubic {level=1}
$p(x) = x^{3} - 2x - 5$, Newton'un çözdüğü kübik polinom olsun.

1. Bu polinomun $C$ eşlik matrisini yazın.
2. $\det(xI - C)$ ifadesini açın ve $p$ olduğunu kontrol edin.
3. Newton yöntemi $r \approx 2.0946$ gerçek kökünü verir. $(1, r, r^{2}) C = r \, (1, r, r^{2})$ eşitliğini dört basamağa kadar kontrol edin.
:::

::: exercise exr:evc-condition-triangular {level=2}
$\delta = 10^{-3}$ olmak üzere $A_\varepsilon = \begin{pmatrix} 1 & 1 \\ \varepsilon & 1 + \delta \end{pmatrix}$ olsun.

1. $\varepsilon = 0$ için 1 özdeğerinin sağ ve sol özvektörlerini ve bu özdeğerin koşul sayısını bulun.
2. $A_\varepsilon$ matrisinin kesin özdeğerlerini ve 1 özdeğerinin @prop:evc-condition-first-order ile verilen birinci mertebeden değişimini bulun.
3. İkisini $\varepsilon = 10^{-8}$ ve $\varepsilon = 10^{-5}$ için karşılaştırın. Birinci mertebeden kestirim ne zaman ve neden geçersiz olur?
:::

::: exercise exr:evc-inverse-exact {level=2}
$A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ olsun; özdeğerleri 2 ve 4'tür. Kesin kaydırma olarak $\sigma = 2$ alın.

1. $A - \sigma I$ üzerinde yok etmenin $U = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ verdiğini gösterin.
2. Bir kod sıfır pivotu küçük bir $\eta$ ile değiştiriyor. Bu çarpanlarla $(A - \sigma I) y = (1, 0)^{\mathsf T}$ denklemini çözün ve $y$ ile $(1, -1)^{\mathsf T}$ özvektörü arasındaki açıyı bulun.
3. $\eta$ ne kadar küçük olursa olsun neden tek adımın yeterli olduğunu Kısım 3 yardımıyla açıklayın.
:::

::: exercise exr:evc-power-opposite {level=2}
$A = \operatorname{diag}(1, -1, \frac{1}{2})$ ve $x_0 = (1, 1, 1)^{\mathsf T}$ olsun.

1. Kuvvet yöntemi için $x_k$ vektörünü ve çift ile tek yinelemelerin limitlerini bulun. Bunlardan biri özvektör müdür?
2. $R(x_k) \to 0$ olduğunu gösterin. Bu sayı bir özdeğer değildir.
3. Kuvvet yöntemini bunun yerine $A + I$ üzerinde çalıştırın. Ne bulur ve hangi hızla?
:::

::: exercise exr:evc-jacobi-rotation {level=2}
$A$, @exr:evc-rayleigh-vector alıştırmasındaki matris olsun.

1. $(1, 2)$ düzleminde @eq:jacobi-angle ile Jacobi dönmesini yapın ve $A' = J^{\mathsf T} A J$ yazın.
2. $\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{12}^{2}$ olduğunu kontrol edin.
3. $(1, 3)$ düzlemindeki bir sonraki dönmenin $(1, 2)$ elemanını neden yeniden sıfırdan farklı yaptığını açıklayın.
:::

::: exercise exr:evc-qr-by-hand {level=2}
$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ olsun.

1. $Q = \frac{1}{\sqrt{5}} \begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$ ile kaydırmasız bir QR adımını elle yapın ve $A_1$ matrisini verin.
2. $A$ için Rayleigh kaydırmasını ve Wilkinson kaydırmasını bulun. Her biriyle yapılan bir QR adımı ne verir?
3. $s = 1.1$ kaydırmasıyla bir adım yapın. $(2, 1)$ elemanı hangi çarpanla küçülür ve bu çarpan @prop:evc-inverse-rate önermesindekiyle nasıl karşılaştırılır?
:::

::: exercise exr:evc-jordan-3 {level=2}
Köşegenin üstünde birler bulunan $J = J_3(0)$ olsun.

1. $(3, 1)$ elemanının yerine $\varepsilon$ koyun. Karakteristik polinomu ve özdeğerleri bulun.
2. $\varepsilon = 10^{-9}$ için büyüklüklerini @prop:evc-jordan-perturbation ile verilen sınırla karşılaştırın.
3. Bunun yerine $\varepsilon$ değerini $(2, 1)$ elemanının yerine koyun. Özdeğerler şimdi ne kadar kayar?
:::

::: exercise exr:evc-rqi-quadratic {level=3}
$A$, basit gerçek bir $\lambda$ özdeğeri, birim sağ özvektörü $v$ ve sol özvektörü $w$ olan gerçek bir $n \times n$ matris olsun.

1. $R(v + e) - \lambda = O(\lVert e \rVert)$ olduğunu gösterin ve hatanın $O(\lVert e \rVert^{2})$ olmadığı bir $2 \times 2$ örnek verin.
2. $(w + f)^{\mathsf T} A (v + e) / (w + f)^{\mathsf T} (v + e)$ iki taraflı bölümünün hatasının $O(\lVert e \rVert \lVert f \rVert)$ olduğunu gösterin.
3. 1\. maddeden ve @thm:evc-rqi-cubic ispatından, $A$ köşegenleştirilebilir olduğunda Rayleigh bölümü yinelemesinin $v$ yakınında en az karesel yakınsadığını çıkarın.
:::

::: exercise exr:evc-qr-two {level=3}
$A$, özdeğerleri $\lambda_1 > \lambda_2 > 0$ olan gerçek simetrik $2 \times 2$ bir matris olsun ve her $R_k$ matrisinin köşegeni pozitif olacak biçimde kaydırmasız QR algoritmasını çalıştırın.

1. $\theta_k$, $\bar Q_k$ matrisinin ilk sütunu ile $v_1$ birim özvektörü arasındaki açı olsun. $A_k$ matrisinin $(2, 1)$ elemanının mutlak değerinin $(\lambda_1 - \lambda_2) \sin \theta_k \cos \theta_k$ olduğunu gösterin.
2. Bunun limitte her adımda $\lambda_2 / \lambda_1$ çarpanıyla küçüldüğünü çıkarın.
3. Formülü @exr:evc-qr-by-hand alıştırması üzerinde $k = 1$ ve $2$ için kontrol edin.
:::

::: exercise exr:evc-sturm-interlacing {level=3}
$T$, her $b_i \ne 0$ olan simetrik üç köşegenli bir matris olsun.

1. @eq:evc-sturm içindeki $q_{i - 1}$ ve $q_i$ polinomlarının ortak sıfırı olmadığını gösterin.
2. $q_{i - 1}$ polinomunun sıfırlarının, $q_i$ polinomunun sıfırları arasında kesin olarak yer aldığını çıkarın.
3. $T$ matrisinin özdeğerlerinin birbirinden farklı olduğunu çıkarın.
:::

::: exercise exr:evc-gershgorin-sturm {level=3}
$T$, köşegeni $(2, -1, 3, 0, 1, 4)$ ve köşegen dışı elemanları 1 olan, @fig:evc-sturm içindeki matris olsun.

1. Gershgorin aralıklarını ve birleşimlerini bulun.
2. Pivotlarla $\nu(0)$ ve $\nu(2.1)$ değerlerini hesaplayın ve $[0, 2.1]$ içinde kaç özdeğer bulunduğunu çıkarın.
3. Birleşimden başlayarak altı özdeğerin hepsini $10^{-12}$ duyarlıkla vermek için en çok kaç ikiye bölme adımı gerekir? İlk adımların özdeğerler arasında nasıl paylaşılabileceğini açıklayın.
:::

::: exercise exr:evc-francis {level=4 source=francis1961}
Francis'in QR dönüşümü üzerine makalelerini okuyun. İki $s$ ve $\bar s$ kaydırmasını $H - sI$ matrisini oluşturmadan gerçek aritmetikle nasıl uyguladığını anlatın ve bu örtük adımı açık adıma eşit yapan sonucu yazın. Matrisi neden önce Hessenberg biçimine indirgediğini açıklayın ve yakınsama testini `Eig` içindeki testle karşılaştırın.
:::

::: exercise exr:evc-mises {level=4 source=misespollaczek1929}
von Mises ve Pollaczek-Geiringer'in makalesini okuyun. Onları kuvvet yöntemine hangi problemler götürdü, matris hakkında neyi varsaydılar ve yakınsaması hakkında neyi ispatladılar? İfadelerini @thm:evc-power-rate ile karşılaştırın.
:::

::: exercise exr:evc-roots-compute {level=2 compute=true}
Bu bölümün Go paketindeki `Roots` fonksiyonunu kullanın.

1. $x^{20} - 1$ polinomunun köklerini ve birim çembere uzaklıklarını hesaplayın.
2. @eq:flp-wilkinson ile verilen Wilkinson polinomunun köklerini katsayılarından kayan noktada hesaplayın ve en büyük hatayı verin.
3. İki sonuç arasındaki farkı Bölüm 1'deki kök koşul sayılarıyla açıklayın ve suçun `Roots` fonksiyonunda olup olmadığını söyleyin.
:::

## Konuşalım

- QR algoritması bütün özdeğerleri $O(n^{3})$ flopta bulur ve her kütüphanede vardır. Yine de kuvvet yöntemini ya da ters yinelemeyi ne zaman kullanırsınız?
- Bir meslektaşınız $1000 \times 1000$ simetrik olmayan bir matrisin özdeğerlerini hesaplıyor ve beklenen çember yerine bir nokta bulutu buluyor. Program yanlış mı? Neyi kontrol edersiniz?
- Jacobi yöntemi 1960'larda QR algoritmasına yenildi ve paralel makinelerde geri döndü. Donanımla birlikte sırası değişen başka hangi sayısal yöntemler var?
- Küçük proje: simetrik üç köşegenli bir matrisin bütün özdeğerlerini ikiye bölmeyle, sonra özvektörlerini ters yinelemeyle bulan bir Go programı yazın. Süresini ve doğruluğunu $n = 100, 200, 400$ için `Eig` ile karşılaştırın.
