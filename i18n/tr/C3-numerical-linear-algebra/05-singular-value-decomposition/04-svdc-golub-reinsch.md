---
title: Golub-Reinsch algoritması
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/04-svdc-golub-reinsch.md
source_hash: "e9ee6f03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@alg:svdc-bidiagonalize sonrasında $A$'nın tekil değerleri, $B$ iki köşegenli matrisinin tekil değerleridir. Golub ve Reinsch bunları, $T = B^{\mathsf T} B$ üzerindeki kaydırmalı QR algoritmasıyla buldu. Algoritmayı doğrudan $B$ üzerinde yürüttüler [@golub1970]. Bu kısımdaki iyileştirmelerle birlikte, onların yöntemi LAPACK'taki yoğun tekil değer ayrışımının QR yoludur.

## Kapalı adım

$T$ üzerinde $\mu$ kaydırmalı bir QR adımı $T - \mu I = Q R$ ayrışımını bulur ve $T$'yi $R Q + \mu I = Q^{\mathsf T} T Q$ ile değiştirir. Golub-Reinsch adımı $T$'yi hiç oluşturmaz. $B$'ye iki yandan dönmeler uygular ve $B$'yi, tek bir ek eleman olan tümsek dışında, iki köşegenli tutar. İlk dönme $G_1$, 1. ve 2. sütunlara etki eder. $T$ üzerindeki QR adımının ilk kullanacağı dönme budur. Bu yüzden $T - \mu I$'nın ilk sütunundan seçilir. Bu sütun $(d_1^{2} - \mu, \; d_1 f_1, \; 0, \dots, 0)^{\mathsf T}$'dir. $G_1$, $b_{21}$ tümseğini oluşturur. 1. ve 2. satırların bir dönmesi tümseği siler ve $b_{13}$'ü oluşturur. 2. ve 3. sütunların bir dönmesi onu siler ve $b_{32}$'yi oluşturur. Bu böyle sürer ve tümsek aşağıdan çıkıp gider (@fig:svdc-bulge).

::: figure fig:svdc-bulge {fig=c3-svdc-bulge width=0.95}
$d = (5, 4, 3, 2, 1)$ ve bütün $f_i = 1$ olan $5 \times 5$ matris üzerinde bir kapalı adım. Her çerçeve, iki sütunun ya da iki satırın bir dönmesinden sonraki matrisi gösterir. Köşegen ve üst köşegen gridir, tümsek ise $+$ ile işaretli renkli hücredir. Sekiz dönmeden sonra $B$ yeniden iki köşegenlidir ve $f_4$, 1'den 0.089'a düşmüştür.
:::

::: proposition prop:svdc-implicit-shift (Kapalı adım bir QR adımıdır) {lean="none: the proof rests on the implicit Q theorem, thm:qra-implicit-q, which is also not stated, and on the uniqueness of the QR factorization, which Mathlib does not have"}
$B$, bütün $d_i$ ve $f_i$ elemanları sıfırdan farklı, $n$ mertebesinde üst iki köşegenli bir matris olsun. $T = B^{\mathsf T} B$ olsun ve $\mu$, $T$'nin bir özdeğeri olmasın. $T - \mu I = Q R$ bir QR ayrışımı olsun. $\bar B = \bar U^{\mathsf T} B \bar V$ üst iki köşegenli olsun. Burada $\bar U$ ve $\bar V$ ortogonal olsun ve $\bar V e_1 = \pm Q e_1$ sağlansın. O zaman, elemanları $\pm 1$ olan bir köşegen $D$ matrisi için
$$ \bar B^{\mathsf T} \bar B = D Q^{\mathsf T} T Q D $$ {#eq:svdc-implicit}
olur.
:::

İspat @exr:svdc-implicit-shift alıştırmasıdır. İki taraf da üç köşegenlidir, $T$'ye ortogonal olarak benzerdir ve aynı ilk vektörden üretilmiştir. Bu yüzden Bölüm 10'daki Lanczos indirgeme bağıntısı (@eq:arn-lanczos) ikisinin eşit olmasını sağlar. $G_1$'den sonraki dönmeler $2, \dots, n$ sütunlarına etki eder. Dolayısıyla $\bar V e_1 = G_1 e_1$ olur ve $G_1$'in seçimi gereği bu $\pm Q e_1$'dir.

## Kaydırma, deflasyon ve algoritmanın tamamı

Kaydırma, $T$'nin [[wilkinson-shift|Wilkinson kaydırması]]dır (@def:evc-wilkinson-shift): $T$'nin sağ alttaki $2 \times 2$ bloğunun, son köşegen elemanı $t_{nn}$'e daha yakın olan özdeğeridir. Bu blok yalnızca $d_{n - 1}$, $d_n$, $f_{n - 2}$ ve $f_{n - 1}$'i içerir. Simetrik QR algoritmasındaki gibi, $f_{n - 1}$ hızla 0'a gider ve deflasyon uygularız. Şu koşulu sağlayan bir üst köşegen elemanı
$$ \lvert f_i \rvert \le \varepsilon_{\mathrm{mach}} \bigl( \lvert d_i \rvert + \lvert d_{i + 1} \rvert \bigr) $$ {#eq:svdc-deflate}
0 yapılır ve bu, $B$'yi iki bloğa ayırır. Burada $\varepsilon_{\mathrm{mach}} = 2^{-52} = 2u$ makine epsilonudur. Test, $\lVert B \rVert_2$'ye göre değil, komşu elemanlara göredir. Her tekil değeri yaklaşık $\varepsilon_{\mathrm{mach}} \lVert B \rVert_2$ mutlak doğrulukla korur. Demmel ve Kahan, küçük değerleri de yüksek bağıl doğrulukla koruyan daha keskin bir test verir [@demmel1990]. Her adım, son indirgenmemiş blok üzerinde çalışır.

Köşegen elemanlardan birinin sıfır olması dikkat ister, çünkü kaydırmalı adım $B$'nin indirgenmemiş, $T$'nin de tekil olmadığını varsayar. $d_i = 0$ ise, $j = i + 1, i + 2, \dots$ için $i$ ve $j$ satırlarının dönmeleri $f_i$'yi sağa taşır ve bloğun dışına çıkarır. $i$ bloğun son indisiyse, bunun yerine sütun dönmeleri $f_{i - 1}$'i yukarı taşır ve dışarı çıkarır. $i$. satır ya da $i$. sütun sıfır olur ve blok, bir sıfır tekil değerle ayrılır.

::: algorithm alg:svdc-golub-reinsch (Golub-Reinsch algoritması)
1. en çok $30n$ kez yineleyin, sonra hata ile durun:
2. | @eq:svdc-deflate koşulunu sağlayan her $i$ için $f_i \leftarrow 0$ yapın
3. | son indirgenmemiş $lo, \dots, hi$ bloğunu bulun; yoksa $\lvert d_i \rvert$ değerlerini döndürün
4. | blokta bir $\lvert d_i \rvert \le \varepsilon_{\mathrm{mach}} \lVert B \rVert$ varsa: $d_i \leftarrow 0$ yapın, $f_i$'yi dışarı döndürün ($i = hi$ ise $f_{i - 1}$'i) ve 2. satıra gidin
5. | $\mu \leftarrow$ bloğun Wilkinson kaydırması
6. | $\mu \le \varepsilon_{\mathrm{mach}} d_{lo}^{2}$ ise: blok üzerinde bir sıfır kaydırmalı adım uygulayın ve 2. satıra gidin
7. | $(y, z) \leftarrow (d_{lo}^{2} - \mu, \; d_{lo} f_{lo})$
8. | $k = lo, \dots, hi - 1$ için:
9. | | $(y, z)$, $(r, 0)$ olacak biçimde $B$ ve $V$'nin $k$, $k + 1$ sütunlarını döndürün
10. | | $b_{k + 1, k}$ sıfır olacak biçimde $B$'nin $k$, $k + 1$ satırlarını ve $U$'nun sütunlarını döndürün
11. | | $k < hi - 1$ ise: $(y, z) \leftarrow (b_{k, k + 1}, \; b_{k, k + 2})$
:::

Her adım $B$ üzerinde $O(n)$ flop, $U$ ya da $V$'ye uygulanan her dönme için de $6m$ ya da $6n$ flop tutar. @fig:svdc-convergence içindeki resim, `GolubReinsch` fonksiyonunu $10 \times 8$ boyutlu bir matris üzerinde gösterir: 16 adım 8 tekil değeri bulur. İlk blokta $\lvert f_7 \rvert$, $2 \cdot 10^{-3}$'ten $2 \cdot 10^{-8}$'e, sonra $10^{-22}$'nin altına düşer. Bu, simetrik bir matriste Wilkinson kaydırmasının kübik yakınsama hızıdır. Tekil değerler LAPACK'takilerle $10^{-14}$ farkla uyuşur ve `TestAgainstJacobi`, onları A1'deki tek taraflı Jacobi tekil değer ayrışımıyla karşılaştırır.

::: figure fig:svdc-convergence {fig=c3-svdc-convergence width=0.9}
$10 \times 8$ boyutlu bir matris üzerinde Golub-Reinsch algoritması. Noktalar, her adımdan sonra etkin bloğun son üst köşegen elemanı olan $\lvert f_{\mathrm{son}} \rvert$ değerini gösterir. Her seri bu elemanla adlandırılmıştır ve $f_7$'den $f_1$'e iner. Bir seri, eleman @eq:svdc-deflate deflasyon testini geçtiğinde biter. Kesikli çizgi $\varepsilon_{\mathrm{mach}}$'i gösterir.
:::

@thm:svdc-perturbation ve dönmelerin kararlılığı gereğince, algoritmanın tamamı $A + E$'nin tekil değerlerini hesaplar. Burada $\lVert E \rVert_2$, $u \lVert A \rVert_2$'nin ılımlı bir katıdır. Her $\sigma_i$'nin mutlak hatası yaklaşık $u \sigma_1$'dir.

## Yüksek bağıl doğrulukla küçük tekil değerler

İki köşegenli bir matris için daha fazlası doğrudur. Tekil değerleri, küçükler dahil, elemanları tarafından yüksek bağıl doğrulukla belirlenir.

::: theorem thm:svdc-demmel-kahan (Demmel ve Kahan) {lean="none: the proof uses the minimax characterization of the ordered singular values and a scaling of the entries one at a time, and Mathlib has no ordered singular values"}
$B$, tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n$ olan üst iki köşegenli bir matris olsun. $\tilde B$'nin elemanları $\alpha_{ij} \ne 0$ için $\alpha_{ij} b_{ij}$ olsun ve $\alpha = \prod \max(\lvert \alpha_{ij} \rvert, 1/\lvert \alpha_{ij} \rvert)$, $2n - 1$ elemanın hepsi üzerinden alınsın. O zaman $\tilde B$'nin $\tilde \sigma_i$ tekil değerleri $\sigma_i / \alpha \le \tilde \sigma_i \le \alpha \sigma_i$ koşulunu sağlar.
:::

Her elemanın bağıl hatası en çok $\eta$ ise $\alpha \le (1 - \eta)^{1 - 2n}$ olur, bu da yaklaşık $1 + 2 n \eta$'dir. Bundan yararlanmak için algoritma her elemanı yalnızca küçük bağıl miktarlarla değiştirmelidir. Kaydırmalı bir adım $\mu$'yü çıkarır ve küçük değerleri kaybedebilir. $\mu = 0$ olan sıfır kaydırmalı adım, her yeni eleman çarpımlarla, oranlarla ve kareler toplamlarının karekökleriyle hesaplanacak, hiç çıkarma yapılmayacak biçimde yazılabilir. Demmel ve Kahan, bu adımın bütün tekil değerleri, $n$'nin ılımlı bir fonksiyonu çarpı $u$ ile sınırlı bir bağıl hatayla hesapladığını gösterdi [@demmel1990]. `ZeroShiftStep` bu adımdır ve 6. satır kaydırma ihmal edilebilir olduğunda onu kullanır. $d_i = 10^{-2(i - 1)}$ ve $f_i = 10^{1 - 2i}$, $n = 8$ olan kademeli matris için tekil değerler yaklaşık 1'den yaklaşık $10^{-14}$'e kadar iner. `TestZeroShift` testi, hesaplanan değerlerin çarpımının $\lvert \det B \rvert = \prod \lvert d_i \rvert$'ye $10^{-13}$ farkla eşit olduğunu kontrol eder.

A1 başka bir yöntem verdi: tek taraflı Jacobi tekil değer ayrışımı (@alg:svd-jacobi). Bu yöntem, $A$'nın sütun çiftlerini ortogonal olana kadar döndürür ve sütun normları tekil değerler olur. Golub-Reinsch'ten daha basit ve daha yavaştır, kötü ölçeklenmiş bazı matrisler için bağıl anlamda da doğru sonuç verir.

::: check chk:svdc-golub-reinsch
1. Bir kapalı adımın ilk dönmesi, $B$'nin hangi elemanlarına bağlıdır?
2. Deflasyon testi neden $f_i$'yi $\lVert B \rVert$ ile değil, komşuları $d_i$ ve $d_{i + 1}$ ile karşılaştırır?
3. Sıfır kaydırmalı adım neden yüksek bağıl doğruluğu korur, kaydırmalı adım ise neden korumayabilir?
:::
