---
title: Francis çift kaydırması
source: content/C3-numerical-linear-algebra/07-qr-algorithm/05-qra-francis.md
source_hash: "f28feb2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek bir matrisin karmaşık özdeğerleri olabilir. Bu durumda gerçek bir $2 \times 2$ bloğun Wilkinson kaydırması karmaşıktır ve tek bir kaydırmalı adım karmaşık aritmetik gerektirir. Francis, iki eşlenik kaydırmayı gerçek aritmetikle tek seferde uygulamanın bir yolunu buldu [@francis1962].

## Tek adımda iki kaydırma

$\sigma_1$ ve $\sigma_2$, $H$ matrisinin sağ alttaki $2 \times 2$ bloğunun özdeğerleri olsun ve $s$ ile $t$ şöyle tanımlansın:
$$ s = \sigma_1 + \sigma_2 = h_{n - 1, n - 1} + h_{nn} , \qquad t = \sigma_1 \sigma_2 = h_{n - 1, n - 1} h_{nn} - h_{n - 1, n} h_{n, n - 1} . $$ {#eq:qra-double-shift}
Kaydırmalar gerçek de olsa, eşlenik bir çift de olsa, ikisi de gerçektir.

::: proposition prop:qra-double-shift-real (Gerçek aritmetikte iki kaydırma)
$H$ gerçek üst Hessenberg matrisi olsun ve $s$ ile $t$ gerçek olsun. $M = H^{2} - s H + t I = (H - \sigma_1 I)(H - \sigma_2 I)$ matrisi gerçektir ve ilk sütunu şudur:
$$ M e_1 = \bigl( h_{11}^{2} + h_{12} h_{21} - s h_{11} + t , \; h_{21} (h_{11} + h_{22} - s) , \; h_{21} h_{32} , \; 0 , \dots , 0 \bigr)^{\mathsf T} . $$ {#eq:qra-first-column}
Kaydırmalardan hiçbiri $H$'nin özdeğeri değilse, $\sigma_1$ ve $\sigma_2$ kaydırmalarıyla yapılan iki QR adımı $Q^{\mathsf T} H Q$ matrisini verir. Burada $M = Q R$, gerçek bir QR ayrışımıdır.
:::

::: proof
$s$ ve $t$ gerçek olduğundan $M$ gerçektir. İlk sütunu $H (H e_1) - s H e_1 + t e_1$ ifadesidir ve $H e_1 = (h_{11}, h_{21}, 0, \dots, 0)^{\mathsf T}$ olur. O zaman $H (H e_1)$ vektörünün elemanları $h_{11}^{2} + h_{12} h_{21}$, $h_{21} h_{11} + h_{22} h_{21}$ ve $h_{32} h_{21}$ olur, altındakiler sıfırdır. Bu, @eq:qra-first-column eşitliğini verir.

$H - \sigma_1 I = Q_1 R_1$, $H_1 = R_1 Q_1 + \sigma_1 I = Q_1^{*} H Q_1$ ve $H_1 - \sigma_2 I = Q_2 R_2$ olsun. O zaman
$$ Q_1 Q_2 R_2 R_1 = Q_1 (H_1 - \sigma_2 I) R_1 = (H - \sigma_2 I) Q_1 R_1 = (H - \sigma_2 I)(H - \sigma_1 I) = M . $$
Demek ki $Q_1 Q_2$ ile $R_2 R_1$ çarpımı, tersinir olan $M$'nin bir QR ayrışımıdır. Tersinir bir matrisin QR ayrışımı, üniter bir köşegen çarpan farkıyla tektir. Dolayısıyla $Q = Q_1 Q_2$, $M$'nin gerçek $Q$ çarpanına üniter bir köşegen çarpan farkıyla eşittir; $R_1$, $R_2$ ve $R$'nin köşegenleri pozitifse tam olarak eşittir. İkinci adım $Q^{*} H Q$ matrisini verir.
:::

::: lean prop:qra-double-shift-real
:::

$M$'yi oluşturmak $n^{3}$ mertebesinde flop ister. Kapalı Q teoremi bunu önler: yalnızca $M e_1$'in bir katı olan $Q e_1$ gerekir.

::: definition def:qra-francis-step (Francis çift kaydırma adımı) {lean="none: a definition of an algorithm by reflections in pseudocode, and Mathlib has no Householder reflections in given coordinates"}
$H$ gerçek, indirgenmemiş üst Hessenberg matrisi olsun; $s$ ve $t$ gerçek olsun. Bir **Francis çift kaydırma adımı**, @eq:qra-first-column içindeki $M e_1$ vektörünü $e_1$'in bir katına götüren, $1, 2, 3$ koordinatlarında bir $P_1$ yansıması bulur ve $P_1 H P_1$ matrisini oluşturur. Sonra $P_2, \dots, P_{n - 2}$ yansımalarını uygular. Burada $P_k$, $k, k + 1, k + 2$ koordinatlarındadır. Ardından $n - 1, n$ koordinatlarında bir $P_{n - 1}$ yansıması uygular. Her $P_k$, $k - 1$ sütununun alt köşegenin altındaki elemanlarını sıfırlar. Sonuç, $Z = P_1 \cdots P_{n - 1}$ olmak üzere $H'' = Z^{\mathsf T} H Z$ matrisidir.
:::

[[francis-double-shift|Francis çift kaydırması]] adımında $Z e_1 = P_1 e_1$ olur ve bu, $M e_1$'in bir katıdır, çünkü $P_2, \dots, P_{n - 1}$ ilk koordinata dokunmaz. @thm:qra-implicit-q gereğince, sonuç indirgenmemiş kaldığı sürece bu adım, @prop:qra-double-shift-real içindeki iki kaydırmalı adıma işaretler farkıyla eşittir.

## Tümsek

$P_1$ ile yapılan benzerlik dönüşümü, alt köşegenin altındaki $(3, 1)$, $(4, 1)$ ve $(4, 2)$ elemanlarını doldurur. Bu üçgene **tümsek** (bulge) denir. $P_2$ yansıması soldan $(3, 1)$ ve $(4, 1)$ elemanlarını sıfırlar. Sağdan ise $(5, 2)$ ve $(5, 3)$ elemanlarını doldurur, böylece tümsek bir yer aşağı ve sağa kaymış olur.

@fig:qra-bulge içindeki resim kovalamayı gösterir. Bu [[bulge-chasing|tümsek kovalama]], adımın tamamıdır: kaydırmalar yalnızca ilk sütun yoluyla işe girer. 3 mertebeli bir yansıma üç satırı ve üç sütunu değiştirir, bu yüzden adım yaklaşık $10 n^{2}$ flop tutar; $Z$'yi güncellemek için $10 n^{2}$ flop daha gerekir.

::: figure fig:qra-bulge {fig=c3-qra-bulge width=1.0}
$6 \times 6$ boyutlu bir Hessenberg matrisi üzerinde bir Francis adımı. 3 mertebeli her $P_1, \dots, P_4$ yansımasından sonra tümsek (vurgulu) bir yer aşağıdadır. $P_4$'ten sonra yalnızca $(6, 4)$ elemanı kalır ve 2 mertebeli $P_5$ onu yok eder.
:::

## Deflasyon

Yineleme ilerledikçe alt köşegen elemanları, önce en altta olmak üzere, ihmal edilebilir hâle gelir. Onları sıfır yapıp matrisi böleriz.

::: proposition prop:qra-deflation (Deflasyon) {lean="none: the bound needs the 2-norm of a matrix with one nonzero entry and the bound of each entry by the 2-norm, and Mathlib has the matrix 2-norm only as a scoped instance without these facts"}
$H$ üst Hessenberg matrisi olsun ve şu koşul sağlansın:
$$ \lvert h_{k + 1, k} \rvert \le u \bigl( \lvert h_{kk} \rvert + \lvert h_{k + 1, k + 1} \rvert \bigr) . $$ {#eq:qra-deflation-test}
$\hat H$, $H$'de $h_{k + 1, k}$ yerine sıfır konularak elde edilen matris olsun. O zaman $\hat H = H + E$ olur ve $\lVert E \rVert_2 \le 2 u \lVert H \rVert_2$ sağlanır. $\hat H$'nin özdeğerleri, mertebeleri $k$ ve $n - k$ olan köşegen bloklarının özdeğerleridir.
:::

::: proof
$E = -h_{k + 1, k} e_{k + 1} e_k^{\mathsf T}$ matrisinin normu $\lvert h_{k + 1, k} \rvert$ değeridir ve her köşegen elemanın büyüklüğü en çok $\lVert H \rVert_2$'dir. $\hat H$ blok üst üçgen olduğundan karakteristik polinomu, iki bloğun karakteristik polinomlarının çarpımıdır.
:::

[[matrix-deflation|Deflasyon]], bir yuvarlama büyüklüğünde bir geri hataya mal olur. $\lVert H \rVert$ ile değil de komşu elemanlarla karşılaştırmak, kademeli matrislerin küçük özdeğerlerini doğru tutar. `examples/C3/hqr/` içindeki programlar bu testte $u$ yerine $2^{-52} = 2 u$ kullanır, bu da $E$ üzerindeki sınırı iki katına çıkarır. @fig:qra-deflation içindeki resim bir bölünmeyi gösterir.

::: figure fig:qra-deflation {fig=c3-qra-deflation width=0.8}
$h_{54} = 10^{-17}$ elemanı @eq:qra-deflation-test testini geçen, mertebesi 8 olan bir Hessenberg matrisi. Elemanı sıfır yapmak, mertebesi 4 olan iki köşegen blok bırakır (açık renkli). Bunların özdeğerleri, $H$'nin özdeğerleriyle $10^{-15}$ farkla uyuşur.
:::

Bölünmeden sonra algoritma, henüz üçgen olmayan en alttaki blok üzerinde çalışır. Mertebesi 1 olan bir blok bir özdeğerdir. Mertebesi 2 olan bir blok gerçek bir çifti ya da karmaşık bir çifti içerir (@sec:qra-schur).

## İstisnai kaydırmalar

Kaydırmalar döngüye girebilir. Alt köşegeninde ve $(1, n)$ köşesinde birler bulunan devirli öteleme matrisinde, sağ alttaki bloğun satırları $(0, 0)$ ve $(1, 0)$'dır. Böylece $s = t = 0$ olur ve $M = H^{2}$ ortogonaldir. Adım $H$'nin kendisini geri verir.

Mevcut blokta 10 ya da 20 adımdan sonra hiçbir eleman deflasyona uğramadıysa, **istisnai kaydırma** (exceptional shift) döngüyü kırar. $w = \lvert h_{m, m - 1} \rvert + \lvert h_{m - 1, m - 2} \rvert$ ve $h = h_{mm} + 0.75 w$ olmak üzere
$$ s = 2 h , \qquad t = h^{2} + 0.4375 \, w^{2} , $$ {#eq:qra-exceptional}
değerleri alınır; bunlar, satırları $(h, -0.4375 w)$ ve $(w, h)$ olan matrisin izi ve determinantıdır. Sabitler EISPACK'ten gelir ve deneyime dayanır. Bunlarla bile yakınsamanın bir ispatı bilinmiyor, ama başarısızlıklar nadirdir.

## Algoritma

`examples/C3/hqr/` içindeki `Francis`, $l, \dots, m$ satır ve sütun penceresinde @alg:qra-francis algoritmasını izler.

::: algorithm alg:qra-francis (Francis çift kaydırmalı QR)
1. @alg:qra-hessenberg ile $A$'yı $H = Z^{\mathsf T} A Z$ biçimine indirgeyin; $m \leftarrow n$
2. $m \ge 1$ iken:
3. $\quad$ $l = 1$ olan ya da $h_{l, l - 1}$ elemanı @eq:qra-deflation-test ile ihmal edilebilir olan en büyük $l \le m$ değerini bulun ve $h_{l, l - 1} \leftarrow 0$ yapın
4. $\quad$ $l = m$ ise: $h_{mm}$ elemanını kabul edin, $m \leftarrow m - 1$ yapın ve 2. adıma gidin
5. $\quad$ $l = m - 1$ ise: $2 \times 2$ bloğu kabul edin, $m \leftarrow m - 2$ yapın ve 2. adıma gidin
6. $\quad$ bu blokta 10. ve 20. adımda $s$ ile $t$ değerlerini @eq:qra-exceptional ile, diğer adımlarda @eq:qra-double-shift ile alın
7. $\quad$ $l, \dots, m$ satır ve sütunlarında bir Francis adımı yapın; her $P_k$'yi $H$'nin tamamına ve $Z$'ye uygulayın
8. $\quad$ $30 n$ adımdan sonra başarısızlıkla durun
9. $T = H$ ve $Z$ değerlerini döndürün
:::

Algoritmanın tamamı özdeğerler için yaklaşık $10 n^{3}$ flop, $Z$ ile birlikte yaklaşık $25 n^{3}$ flop tutar [@golubvanloan2013, Kısım 7.5]. Mertebesi 100 olan Laplace matrisinde program 137 adım atar; bu, her özdeğer için 1.4'ten azdır.

Büyük matrislerde LAPACK aynı anda birçok küçük tümseği kovalar. Ayrıca agresif erken deflasyon kullanır [@bramanbyersmathias2002]. Bu yöntem, sağ alttaki bir pencerenin Schur biçimini hesaplar ve herhangi bir alt köşegen elemanı küçülmeden ayrılabilecek özdeğerleri bulur. Bu, büyük $n$ için adımların çoğunu kazandırır.

::: check chk:qra-francis
1. Satırları $(1, 2, 0)$, $(3, 4, 5)$ ve $(0, 6, 7)$ olan matris için $s = t = 0$ alarak $M e_1$ vektörünü bulun.
2. $8 \times 8$ boyutlu bir matriste bir Francis adımında $P_3$'ten sonra tümsek nerededir?
3. @eq:qra-deflation-test neden $h_{k + 1, k}$ elemanını $\lVert H \rVert$ ile değil de komşularıyla karşılaştırır?
:::
