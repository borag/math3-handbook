---
title: Yakınsamadan sonra
source: content/C3-numerical-linear-algebra/07-qr-algorithm/06-qra-schur.md
source_hash: "c3f5e71f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@alg:qra-francis durduğunda $H$, köşegeninde 1 ve 2 mertebeli bloklar bulunan bir blok üst üçgen matris $T$ olmuştur. Bu kısım, böyle bir biçimin her zaman var olduğunu gösterir ve özdeğerleri ile özvektörleri bu biçimden okur.

## Gerçek Schur biçimi

::: definition def:qra-real-schur (Gerçek Schur biçimi)
Gerçek bir $n \times n$ $A$ matrisinin **gerçek Schur biçimi** (real Schur form), $Z$ gerçek ortogonal ve $T$ gerçek blok üst üçgen olmak üzere $A = Z T Z^{\mathsf T}$ ayrışımıdır. $T$'nin her köşegen bloğu ya 1 mertebelidir ya da 2 mertebelidir ve bir çift karmaşık eşlenik özdeğer taşır.
:::

::: lean def:qra-real-schur
:::

A2'deki karmaşık [[schur-form|Schur biçimi]] (@thm:spec-schur), $T$'yi üçgen yapar ama elemanları karmaşıktır. [[real-schur-form|Gerçek Schur biçimi]] bütün aritmetiği gerçek tutar. Her karmaşık çift bir $2 \times 2$ blok kadar yer tutar.

::: theorem thm:qra-real-schur (Gerçek Schur biçimi) {lean="none: the proof needs a real invariant subspace of dimension 1 or 2 for every real matrix and an induction on the order, and Mathlib has no real Schur form"}
Her gerçek kare matrisin bir gerçek Schur biçimi vardır.
:::

::: proof
$n$ üzerinden tümevarım yaparız. $n = 1$ ve $n = 2$ durumları $Z = I$ ile sağlanır. Bir $2 \times 2$ matrisin özdeğerleri gerçekse önce bir dönme uygulanır. $n \ge 3$ olsun ve $\lambda$, $A$'nın bir özdeğeri olsun.

$\lambda$ gerçekse gerçek bir birim özvektör $q$ ve ortogonal bir $Q = [q, Q_2]$ alın. O zaman $Q^{\mathsf T} A Q$ matrisinin ilk sütunu $\lambda e_1$ olur ve $n - 1$ mertebeli $B = Q_2^{\mathsf T} A Q_2$ bloğu geriye kalır.

$\lambda = \alpha + i \beta$ ve $\beta \ne 0$ ise gerçek $y$ ve $z$ ile bir $y + i z$ özvektörü alın. $A (y + i z) = \lambda (y + i z)$ eşitliğinin gerçek ve sanal kısımları şunu verir:
$$ A y = \alpha y - \beta z , \qquad A z = \beta y + \alpha z . $$ {#eq:qra-real-pair}
$y$ ve $z$ bağımlı olsaydı özvektör, gerçek bir vektörün karmaşık bir katı olurdu ve $\lambda$ gerçek olurdu. Demek ki bunlar, $A$'nın kendi içine gönderdiği gerçek bir düzlemi gerer. Sütunları ortonormal olan ve bu düzlemi geren bir $W$ alın. O zaman gerçek bir $2 \times 2$ matris $S$ ile $A W = W S$ olur ve @eq:qra-real-pair gereğince $S$'nin özdeğerleri $\lambda$ ve $\bar\lambda$'dır. Ortogonal $Q = [W, Q_2]$ ile
$$ Q^{\mathsf T} A Q = \begin{pmatrix} S & W^{\mathsf T} A Q_2 \\ 0 & Q_2^{\mathsf T} A Q_2 \end{pmatrix} . $$
Her iki durumda da tümevarım varsayımını sondaki bloğa uygulayın ve ortogonal matrisleri birleştirin.
:::

Satırları $(a, b)$ ve $(c, d)$ olan bir $2 \times 2$ bloğun özdeğerleri şunlardır:
$$ \frac{a + d}{2} \pm \sqrt{\Bigl( \frac{a - d}{2} \Bigr)^{2} + b c} . $$ {#eq:qra-block-eig}
Kök gerçek olduğunda `Francis`, bir özvektörü $e_1$'e çeviren bir dönmeyle bloğu böler. Böylece çıktıda 2 mertebeli bir blok, @fig:qra-schur içindeki gibi her zaman bir karmaşık çift taşır.

::: figure fig:qra-schur {fig=c3-qra-schur width=0.8}
Rastgele bir $8 \times 8$ boyutlu matrisin gerçek Schur biçimi. 1 ile 2, 4 ile 5 ve 6 ile 7. satırlardaki renkli $2 \times 2$ bloklar $0.0084 \pm 0.805 i$, $0.445 \pm 0.290 i$ ve $-0.350 \pm 0.273 i$ çiftlerini taşır. 3. ve 8. sıradaki koyu köşegen hücreler, 0.714 ve $-0.098$ gerçek özdeğerleridir.
:::

## Özvektörler

$T$'nin özvektörleri geriye doğru yerine koymayla bulunur, $A$'nın özvektörleri de $Z x$ olarak çıkar. Gerçek bir $\lambda = t_{kk}$ özdeğeri için $x_k = 1$ ve $j > k$ için $x_j = 0$ alın, sonra $(T - \lambda I) x = 0$ sisteminin $k - 1, \dots, 1$ satırlarını yukarı doğru çözün. $k$. satırın üstündeki bir $2 \times 2$ blok, bir $2 \times 2$ sistem verir.

$k$ ve $k + 1$. satırların bloğundaki bir karmaşık çift için bloğun satırları $(a, b)$ ve $(c, d)$ olsun; sanal kısmı pozitif olan $\lambda$ özdeğerini alın. $(a - \lambda) b + b (\lambda - a) = 0$ olduğundan $(b, \lambda - a)$ vektörü bloğun bir özvektörüdür. Geriye doğru yerine koyma bundan sonra karmaşık aritmetikle yürür.

::: algorithm alg:qra-schur-vectors (Gerçek Schur biçiminden özvektörler)
1. $T$'nin her köşegen bloğu için, sondan başa doğru:
2. $\quad$ blok $t_{kk}$ ise: $\lambda \leftarrow t_{kk}$, $x_k \leftarrow 1$
3. $\quad$ blok $k, k + 1$ satırlarındaki blok ise: $\lambda \leftarrow$ @eq:qra-block-eig özdeğerlerinden sanal kısmı pozitif olan, $(x_k, x_{k + 1}) \leftarrow (t_{k, k + 1}, \lambda - t_{kk})$
4. $\quad$ $x$'in bloğun altındaki elemanlarını 0 yapın
5. $\quad$ üstteki her blok için, alttan yukarı doğru $(T_{jj} - \lambda I) x_j = - \sum_{i > j} T_{ji} x_i$ sistemini çözün; büyüklüğü $2^{-52} \max(\max_{ij} \lvert t_{ij} \rvert, 1)$ değerinin altında kalan bir böleni bu sayıyla değiştirin
6. $\quad$ $Z x / \lVert Z x \rVert$ vektörünü döndürün, $\bar\lambda$ için de onun eşleniğini döndürün
:::

Değiştirilen bölen, birbirine yakın özdeğerlerle başa çıkar: vektör o zaman büyür ama yönü, yakın bir matrisin hâlâ iyi bir özvektörüdür. `examples/C3/hqr/` içindeki `Vectors` algoritmayı izler. Bütün özvektörler için maliyet $n^{3}$ mertebesinde floptur.

## Dengeleme

@alg:qra-francis algoritmasının geri hatası, $u \lVert A \rVert$ değerinin bir katıdır. Satırları ve sütunları çok farklı büyüklüklerde olan bir matrisin normu, özdeğerlerine göre büyüktür. Dengeleme, $A$ yerine $D^{-1} A D$ matrisini alır; burada $D$ köşegendir ve her satırın ve karşılık gelen sütunun normu yaklaşık aynı olacak biçimde seçilir. Parlett ve Reinsch yöntemi $D$'nin elemanları için 2'nin kuvvetlerini kullanır, böylece ölçekleme kesindir [@golubvanloan2013, Kısım 7.5]. `examples/C3/hqr/` içindeki `Balance`, 2 çarpanının artık yardım etmediği ana kadar satırlar üzerinde döner.

## Polinomların kökleri

$p(x) = x^{n} + c_{n - 1} x^{n - 1} + \dots + c_0$ polinomunun eşlik matrisi $C$'nin köşegeninin altında birler, son sütununda $-c_0, \dots, -c_{n - 1}$ bulunur. Karakteristik polinomu $p$'dir (@prop:evc-companion). Demek ki $p$'nin kökleri $C$'nin özdeğerleridir ve `Roots` onları dengeleme ve @alg:qra-francis ile hesaplar. [[companion-matrix|Eşlik matrisi]] zaten Hessenberg biçimindedir, bu yüzden indirgemeye gerek yoktur. MATLAB'ın `roots` komutu böyle çalışır.

Edelman ve Murakami, hesaplanan köklerin katsayıları yakın bir polinomun kesin kökleri olduğunu gösterdi [@edelmanmurakami1995]. Köklerin ne kadar kaydığı bu durumda onların koşuluna bağlıdır. $\kappa_k = \sum_j \lvert c_j \rvert k^{j} / (k \lvert p'(k) \rvert)$, $k$ kökünün katsayılardaki küçük bağıl değişimler altındaki bağıl koşul sayısı olsun.

@fig:qra-roots içindeki resimde `Roots`, 20. dereceden Wilkinson polinomuna uygulanır. 1. kök $10^{-11}$'in altında bir hatayla, 1'den 4'e kadar olan kökler $10^{-6}$ içinde doğrudur. Hata en büyük değerini 15. kökün yakınında alır; bu değer 0.2 ile yaklaşık 1 arasındadır. 20. kökte hata 0.02'nin altına düşer. Gerisi makinenin yuvarlamasına bağlıdır. Bir makinede hesaplanan bütün kökler gerçektir; bir başkasında 15 ve 16 gibi bazı komşu kökler bir karmaşık çift olarak çıkar. $\kappa_{15}$ koşul sayısı yaklaşık $5.0 \cdot 10^{13}$'tür ve her hata, $\kappa_k u k$ kestiriminin en çok 50 katıdır. Algoritma, yaklaşık olarak problemin izin verdiği kadar doğrudur.

::: figure fig:qra-roots {fig=c3-qra-roots width=0.9}
Wilkinson polinomunun $(x - 1)(x - 2) \cdots (x - 20)$ kökleri; yuvarlanmış katsayılarından, dengelenmiş eşlik matrisinin özdeğerleri olarak. Noktalar: $k$ ile, gerçek kısımlara göre sıralamada $k$. hesaplanan kök arasındaki uzaklık. Kesikli çizgi: $\kappa_k u k$ kestirimi.
:::

::: check chk:qra-schur
1. Satırları $(1, -2)$ ve $(1, 1)$ olan bloğun özdeğerlerini @eq:qra-block-eig ile bulun.
2. @thm:qra-real-schur ispatındaki düzlem neden $A$ altında değişmez olmak zorundadır?
3. $x^{3} - 6 x^{2} + 11 x - 6$ polinomunun eşlik matrisini yazın ve özdeğerlerinin 1, 2 ve 3 olduğunu kontrol edin.
:::
