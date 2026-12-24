---
title: "Algoritma"
source: content/C5-data-analysis/09-spectral-clustering/05-spc-algorithm.md
source_hash: "c3df5600"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:spc-cuts kısmı normalleştirilmiş kesimi $L_{\mathrm{sym}}$'nin $k$ özvektörüne gevşetti ve bir yuvarlama adımını açık bıraktı. Ng, Jordan ve Weiss, her satırı uzunluğu 1 olacak biçimde ölçekledikten sonra, özvektörlerin satırları üzerinde k-ortalamalarla yuvarlar [@ngjordanweiss2002]. Bu kısım onların yöntemini ifade eder, hiçbir ayrıt grupları birleştirmediğinde yöntemin grupları bulduğunu ispatlar ve onu halkalar ve rakamlar üzerinde çalıştırır.

## Yeni noktalar olarak satırlar

::: definition def:spc-embedding (Spektral gömme)
$W$, bütün dereceleri pozitif olan bir benzerlik çizgesi olsun ve $L_{\mathrm{sym}}$ için $\lambda_k < \lambda_{k + 1}$ olsun. $U$, ortonormal sütunları $L_{\mathrm{sym}}$'nin $\lambda_1, \dots, \lambda_k$ için özvektörleri olan $n \times k$ boyutlu bir matris ve $u_i^{\mathsf T}$, $U$'nun $i$. satırı olsun. $i$ köşesini $t_i = u_i / \lVert u_i \rVert$'ye, $u_i = 0$ olduğunda ise $t_i = 0$'a götüren dönüşüme **spektral gömme** (spectral embedding) denir.
:::

::: lean def:spc-embedding
:::

$U$ matrisi tek değildir. Sütunları $\lambda_1, \dots, \lambda_k$'nin özuzaylarının toplamını gerer; $\lambda_k < \lambda_{k + 1}$ olduğundan bu toplam tektir. Öteki her seçim, $Q$ ortogonal olmak üzere $U Q$'dur ve $i$ köşesini $Q^{\mathsf T} t_i$'ye götürür. Ortogonal bir dönüşüm bütün uzaklıkları korur, dolayısıyla k-ortalamalar ikisi için aynı kümeleri verir. Yöntem, bir çözücünün rastlantıyla döndürdüğü özvektörlere bağlı değildir.

Bir benzerlik çizgesinin köşelerini bir spektral gömme üzerinde k-ortalamalarla kümelemeye **spektral kümeleme** (spectral clustering) denir. @alg:spc-njw bunu Ng, Jordan ve Weiss'ın biçiminde ifade eder.

::: algorithm alg:spc-njw (Ng, Jordan ve Weiss'ın spektral kümelemesi)
1. veri üzerinde bir $W$ benzerlik çizgesi kurun (@alg:spc-graph)
2. $U \leftarrow$ $L_{\mathrm{sym}}$'nin en küçük $k$ özdeğeri için ortonormal özvektörleri, $n \times k$ boyutlu bir matrisin sütunları olarak
3. $i = 1, \dots, n$ için: $t_i \leftarrow u_i / \lVert u_i \rVert$
4. $t_1, \dots, t_n$'yi, k-ortalamalar++ tohumlamasıyla ve birkaç kez çalıştırılan k-ortalamalarla kümeleyin (@alg:kmc-plusplus, @alg:kmc-lloyd)
5. noktaların etiketlerini döndürün
:::

`spectral` paketinin `NJW` fonksiyonu 2-5. satırları yapar. Özvektörleri çağırandan, çizge küçük olduğunda ise yoğun bir çözücüden alır.

```go file=examples/C5/spectral/njw.go region=spc-njw
if U == nil {
    _, U = Smallest(SymLaplacian(g)) // eigenvectors of L_sym, smallest eigenvalue first
}
T := Embed(U, k)                                 // the first k entries of each row, scaled to length 1
lab, _, _ := cluster.KMeans(r, T, k, runs, true) // k-means++ seeding, best of the runs
```

Başka biçimler başka özvektörleri yuvarlar. Shi ve Malik, satırları $D^{-1/2} u_i$ olan $L_{\mathrm{rw}}$ özvektörlerini, uzunluğu 1'e ölçeklemeden kullanır [@shimalik2000]. Normalleştirilmemiş biçim $L$'nin özvektörlerini alır ve oran kesimini gevşetir. Von Luxburg normalleştirilmiş biçimleri yeğler, çünkü kesimi hacimle yalnızca bunlar dengeler ve örneklem büyüdükçe bunların gevşetmesi yakınsar [@vonluxburg2007].

## İdeal durum

::: theorem thm:spc-ideal (İdeal durumda spektral kümeleme)
Benzerlik çizgesinin bağlantılı bileşenleri $A_1, \dots, A_k$ ve bütün dereceleri pozitif olsun. $U$, ortonormal sütunları $L_{\mathrm{sym}}$'nin sıfır uzayını geren $n \times k$ boyutlu bir matris ve $Z$, sütunları $z_j = D^{1/2} \mathbf{1}_{A_j} / \sqrt{\operatorname{vol} A_j}$ olan matris olsun.

1. $k \times k$ boyutlu ortogonal bir $Q$ matrisi için $U = Z Q$'dur.
2. $q_j^{\mathsf T}$, $Q$'nun $j$. satırı olsun. $i \in A_j$ için $u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$ ve $t_i = q_j$'dir. Demek ki gömme her bileşeni tek bir noktaya götürür ve bu $k$ nokta ortonormaldir.
3. $t_1, \dots, t_n$ üzerinde k-ortalamalar++ tohumlamasıyla başlayan k-ortalamaların her çalıştırması, kümeleri olarak bileşenleri döndürür.
:::

::: proof
@thm:spc-laplacians teoreminin 4. maddesi gereğince $L_{\mathrm{sym}}$'nin sıfır uzayının boyutu $k$'dir ve onu $D^{1/2} \mathbf{1}_{A_j}$'ler gerer. Bu vektörlerin destekleri ayrıktır ve $\lVert D^{1/2} \mathbf{1}_{A_j} \rVert^2 = \sum_{i \in A_j} d_i = \operatorname{vol} A_j$'dir, dolayısıyla $z_j$'ler sıfır uzayının ortonormal bir tabanını oluşturur. $U$'nun sütunları başka bir ortonormal taban oluşturur. Demek ki $Q = Z^{\mathsf T} U$ ile $U = Z Q$'dur ve $Z Z^{\mathsf T}$, $U$'nun sütun uzayı üzerine ortogonal izdüşüm olduğundan $Q^{\mathsf T} Q = U^{\mathsf T} Z Z^{\mathsf T} U = U^{\mathsf T} U = I_k$'dir. Bu, madde 1'i ispatlar.

$i \in A_j$ için $Z$'nin $i$. satırının sıfırdan farklı tek elemanı $\sqrt{d_i / \operatorname{vol} A_j}$'dir ve $j$ sütunundadır. Demek ki $U = Z Q$'nun $i$. satırı, bu sayı ile $Q$'nun $j$. satırının çarpımıdır. Ortogonal bir matrisin satırları ortonormaldir, dolayısıyla $\lVert u_i \rVert = \sqrt{d_i / \operatorname{vol} A_j} > 0$ ve $t_i = q_j$ olur. Bu, madde 2'yi ispatlar.

Madde 3 için, gömülmüş veride birbirinden $\sqrt 2$ uzaklıkta $k$ farklı $q_1, \dots, q_k$ noktası vardır. k-ortalamalar++ ilk merkezini verinin içinden seçer. Sonraki her merkez, o ana kadarki en yakın merkeze uzaklığın karesiyle orantılı olasılıkla seçilir (@alg:kmc-plusplus). Bir merkeze eşit olan bir noktanın olasılığı 0'dır, dolayısıyla her seçim yeni bir $q_j$'dir ve $k$ merkez $q_1, \dots, q_k$'dir. İlk atama adımı her $t_i = q_j$'yi 0 uzaklıktaki merkezle birlikte koyar, dolayısıyla kümeler bileşenlerdir. Ortalamalar aynı merkezlerdir ve sonraki adım hiçbir etiketi değiştirmez. Amaç fonksiyonu, en küçük değeri olan 0'dır, dolayısıyla birkaç çalıştırmanın en iyisi yine bileşenlerdir.
:::

::: lean thm:spc-ideal
:::

Uzunluğu 1'e ölçeklemek önemlidir. O olmadan bir bileşenin satırları, orijinden $\sqrt{d_i / \operatorname{vol} A_j}$ uzaklıklarında, $q_j$'den geçen ışının üzerindedir. O zaman derecesi küçük bir köşe orijinin yakınında, bütün bileşenlerin ışınlarının yakınında durur. Az sayıda ayrıt bileşenleri birleştirdiğinde böyle bir köşeyi yanlış yerleştirmek kolaydır.

@fig:spc-rings Bölüm 7'nin halkalarına geri döner. $k = 2$ ile k-ortalamalar (20 çalıştırma, tohum 2) düzlemi iki yarıya böler; düzeltilmiş Rand indeksi $-0.0012$'dir (@def:kmc-ari). @sec:spc-graphs kısmındaki 10-en yakın komşu çizgesinin bileşenleri halkalardır ve @thm:spc-ideal uygulanır: spektral kümeleme halkaları bulur.

::: figure fig:spc-rings {fig=c5-spc-rings width=0.95}
Bölüm 7'nin iki simüle halkası, 1 ve 3 yarıçaplarının her birinde 150 nokta (tohum 20261223). Solda: $k = 2$ ile k-ortalamalar düzlemi yarılara böler; düzeltilmiş Rand indeksi $-0.0012$'dir ve 143 nokta yanlış yerleştirilir. Sağda: 10-en yakın komşu çizgesi üzerinde @alg:spc-njw iki halkayı bulur; düzeltilmiş Rand indeksi 1'dir.
:::

Halkaların Gauss çizgesi bağlantılıdır, dolayısıyla ideal durum değildir. $\sigma = 0.5$ ile özdeğerleri $0$, $0.0013$ ve sonra $0.0131$'dir ve gömme ideal olana yakındır (@fig:spc-embedding). Bunun nedenini @sec:spc-perturbation kısmı açıklar.

::: figure fig:spc-embedding {fig=c5-spc-embedding width=0.95}
İki halka üzerinde $\sigma = 0.5$ olan Gauss çizgesi için, halkanın rengiyle, $U$'nun satırları (solda) ve gömülmüş $t_i$ noktaları (sağda). Her halkanın satırları, dereceyle değişen uzaklıklarda, bir ışının yakınındadır. Ölçeklemeden sonra her halkanın 150 noktası $0.61$ derecelik bir yayın içindedir ve iki yay arasında en az $89.17$ derece vardır. Spektral kümeleme halkaları bulur; düzeltilmiş Rand indeksi 1'dir.
:::

@sec:spc-graphs kısmının hilalleri çizgenin rolünü gösterir. Aynı 0.08 gürültüsüyle (tohum 20261901) her hilal üzerinde 100 simüle nokta alın. $k = 2$ ile k-ortalamaların düzeltilmiş Rand indeksi 0.2564'tür ve 49 noktayı yanlış yerleştirir. $\sigma = 0.1$ olan Gauss çizgesi üzerinde spektral kümeleme hilalleri 1 indeksiyle bulur. $\sigma = 0.15$ ile 3 noktayı, 5-en yakın komşu çizgesi üzerinde ise 0.6223 indeksiyle 21 noktayı yanlış yerleştirir. Yöntemin neyi görebileceğine çizge karar verir.

## Özvektörleri hesaplamak

C3'ün yoğun özdeğer çözücülerinin maliyeti $O(n^3)$ işlemdir. Spektral kümelemenin çizgeleri seyrektir ve bize yalnızca birkaç özvektör gerekir. Lanczos yöntemi (@alg:arn-lanczos) yalnızca $v \mapsto L_{\mathrm{sym}} v = v - D^{-1/2} W D^{-1/2} v$ çarpımını gerektirir. Bir $k$-en yakın komşu çizgesi için bu çarpımın maliyeti $O(nk)$ işlemdir. $L_{\mathrm{sym}}$'nin en küçük özdeğerleri spektrumunun ucundadır, dolayısıyla Ritz değerleri ilk olarak onlara yakınsar (@thm:arn-kaniel-paige).

Kayan nokta aritmetiğinde Ritz değerleri yakınsadıkça Lanczos vektörleri ortogonalliklerini yitirir ve yakınsamış özdeğerlerin kopyaları ortaya çıkar (@thm:arn-paige). `spectral` paketinin `Lanczos` fonksiyonu her yeni vektörü önceki vektörlerin hepsine karşı iki kez ortogonalleştirir. Bunun maliyeti $m$ adım için $O(nm^2)$ işlemdir; $m$ yüzlerle ölçüldüğünde bu küçüktür. Her Ritz çiftinin $\lVert L_{\mathrm{sym}} y - \theta y \rVert$ artığı üç köşegenli matristen hesaplanır (@eq:arn-residual).

Karate kulübünde, tohumu 1 olan normal bir başlangıç vektöründen, $\lambda_2(L_{\mathrm{sym}})$'nin hatası 15 adımdan sonra $1.1 \cdot 10^{-8}$, 18 adımdan sonra $1.8 \cdot 10^{-12}$'dir. 25 adımdan sonra Krylov uzayı değişmezdir ve yöntem durur. Bunun nedeni, kulübün $L_{\mathrm{sym}}$'sinin 25 farklı özdeğeri olmasıdır; bunlardan biri, katlılığı 10 olan 1 özdeğeridir.

## Rakamlar

@sec:spc-graphs kısmındaki rakamlar çizgesinin 1797 köşesi vardır. İki yüz Lanczos adımı, $L_{\mathrm{sym}}$'nin en küçük on özdeğerini $10^{-12}$'nin altında artıklarla verir. Bunlar 0, $0.0028$, $0.0061$, $0.0080$, $0.0092$, $0.0121$, $0.0127$, $0.0184$, $0.0208$ ve $0.0337$'dir; on birincisi $0.0373$'tür (@fig:spc-digits, solda). Onuncudan sonraki sıçrama $0.0035$'tir; bu, ondan önceki $0.0130$ sıçramasından küçüktür. Demek ki özdeğer boşluğu kuralı 10 grup önermez ve $k = 10$'u on rakamdan alırız.

::: figure fig:spc-digits {fig=c5-spc-digits width=0.95}
Solda: 1797 rakamın [@alpaydin1998] 10-en yakın komşu çizgesi için $L_{\mathrm{sym}}$'nin en küçük on iki özdeğeri; onuncudan sonra açık bir sıçrama yoktur. Aralarındaki en büyük sıçrama on birinciden sonra, $0.0548$'edir. Sağda: @alg:spc-njw algoritmasının on kümesinin her birinde (satırlar) her rakamın (sütunlar) sayımları. Düzeltilmiş Rand indeksi 0.8192'dir ve 202 görüntü yanlış yerleştirilir. 1 rakamlarının görüntüleri, 98, 57 ve 27 tane olmak üzere, 8, 9 ve 3 rakamlarıyla paylaşılan üç kümeye düşer.
:::

k-ortalamaların 20 çalıştırmasıyla (tohum 1) spektral kümeleme, 0.8192 düzeltilmiş Rand indeksiyle 1797 görüntünün 202'sini yanlış yerleştirir. Ham gri düzeyleri üzerinde yalın k-ortalamalar, aynı tohum ve aynı sayıda çalıştırmayla, 0.6717 indeksiyle 367'sini yanlış yerleştirir. Yedi küme hemen hemen saf rakamlardır. En zoru 1'lerdir: görüntüleri eğiklik ve kalınlık bakımından değişir ve çizge bunların birçoğunu 8'lerle, 9'larla ve 3'lerle birleştirir.

::: check chk:spc-algorithm
1. Aynı özuzayların başka bir ortonormal tabanı neden aynı kümeleri verir?
2. @thm:spc-ideal içinde, ölçeklemeden önce $U$'nun satırları nedir ve derecesi küçük bir köşe neden orijinin yakınındadır?
3. Lanczos yöntemi bir $k$-en yakın komşu çizgesine neden yoğun bir çözücüden daha uygundur?
:::
