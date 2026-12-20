---
title: Paralellik aksiyomu
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/03-pll-postulate.md
source_hash: "0bd6d9c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@cor:pll-parallel-exists gereğince, $\ell$ doğrusu üzerinde olmayan bir $P$ noktasından $\ell$ doğrusuna en az bir paralel geçer. Peki yalnızca bir tane mi geçer? Paraleli çizin; cevap açık görünür: $P$ noktasından geçen her başka doğru eğiktir ve $\ell$ doğrusunu bir yerde keser, belki çok uzakta (@fig:pll-playfair). Ama “çok uzak” her çizimin dışında kalır. On dokuzuncu yüzyılda matematikçiler, ilk beş aksiyomun bu soruyu karara bağlayamayacağını ispatladılar. İlk beş aksiyomun hepsinin doğru olduğu ve $P$ noktasından geçen birçok doğrunun $\ell$ doğrusunu kesmediği bir geometri vardır. Bölümün notları bu hikâyeyi anlatır. Bu yüzden soruyu yeni bir aksiyomla karara bağlamamız gerekir.

::: figure fig:pll-playfair {fig=s16-pll-playfair width=0.6}
Bir $\ell$ doğrusu ve üzerinde olmayan bir $P$ noktası. $P$ noktasından geçen $m$ doğrusu $\ell$ doğrusuna paraleldir. Aksiyom 6, $P$ noktasından geçen her başka doğrunun (örneğin iki gri doğrunun) $\ell$ doğrusunu kestiğini söyler.
:::

::: definition def:pll-axiom-parallel (Aksiyom 6: paralellik aksiyomu)
$\ell$ bir doğru ve $P$, $\ell$ üzerinde olmayan bir nokta olsun. $P$ noktasından geçen ve $\ell$ doğrusuna paralel olan en fazla bir doğru vardır.
:::

Aksiyom 6, John Playfair'in 1795'te verdiği biçimiyle **paralellik aksiyomu**dur. Öklid bunu başka bir biçimde ifade etti; o biçimi aşağıda @thm:pll-euclid-fifth olarak ispatlıyoruz. Aksiyom 6, @cor:pll-parallel-exists ile birlikte, $P$ noktasından $\ell$ doğrusuna tek bir paralel geçtiğini söyler.

Bundan sonra Aksiyom 6'yı kullanan bir teorem bunu ispatında belirtir. İlki, @thm:pll-alternate-parallel teoreminin karşıtıdır.

::: theorem thm:pll-parallel-alternate (Paralel doğrular eşit iç ters açılar oluşturur)
Bir kesen iki paralel doğruyu keserse, her iç ters açı çifti eşittir, her yöndeş açı çifti eşittir ve her karşı durumlu açı çiftinin toplamı $180^\circ$ olur.
:::

::: proof
$\ell$ ve $m$ paralel olsun, $t$ de $\ell$ doğrusunu $P$ noktasında, $m$ doğrusunu $Q$ noktasında kessin. $\alpha$, $P$ noktasındaki iç ters açılardan biri olsun; bu açı $\ell$ ile $m$ arasındadır. @lem:pll-angle-pairs gereği, $\alpha$ açısının $Q$ noktasındaki iç ters eşinin $\alpha$'ya eşit olduğunu göstermek yeter.

| İfade | Gerekçe |
| --- | --- |
| 1. $Q$ noktasından geçen ve $\alpha$ ile oluşturduğu iç ters açı $\alpha$'ya eşit olan bir $m'$ doğrusu vardır | $\alpha$ açısını $t$'nin öbür tarafında $Q$ noktasına kopyalayın, @def:prf-axiom-protractor |
| 2. $m'$, $\ell$ doğrusuna paraleldir | 1 ve @thm:pll-alternate-parallel |
| 3. $m$, $\ell$ doğrusuna paraleldir ve $Q$ noktası hem $m$ hem $m'$ üzerindedir | varsayım ve 1 |
| 4. $m' = m$ | 2, 3 ve Aksiyom 6, @def:pll-axiom-parallel |
| 5. $\alpha$'nın $Q$ noktasındaki iç ters eşi $\alpha$'ya eşittir | 1 ve 4 |

Böylece iç ters açılar eşittir ve gerisini @lem:pll-angle-pairs verir.
:::

İspat kısadır, çünkü asıl iş @thm:pll-alternate-parallel teoreminde ve aksiyomda yapılmıştır. Bu, sık karşılaşacağımız bir yöntemdir: bir karşıtı ispatlamak için o özelliğe sahip bir nesne kurun, sonra bu nesnenin başta aldığımız nesne olduğunu gösterin.

::: corollary cor:pll-transitive (Bir doğruya iki paralel)
$\ell$ ve $m$, ikisi de bir $n$ doğrusuna paralel olan iki farklı doğru olsun. O zaman $\ell$ ve $m$ paraleldir.
:::

::: proof
$\ell$ ve $m$ doğrularının bir $P$ noktasında kesiştiğini varsayalım. $\ell$, $n$ doğrusunu kesmediği için $P$ noktası $n$ üzerinde değildir. O zaman $\ell$ ve $m$, $P$ noktasından geçen ve ikisi de $n$ doğrusuna paralel olan iki farklı doğrudur. Bu, Aksiyom 6 ile çelişir. Demek ki $\ell$ ve $m$ kesişmez.
:::

::: corollary cor:pll-perp-to-parallel (Birine dik olan, ikisine de diktir)
$\ell$ ve $m$ paralel doğrular, $t$ de $\ell$ doğrusuna dik bir doğru olsun. O zaman $t$ doğrusu $m$ doğrusunu keser ve $m$ doğrusuna diktir.
:::

::: proof
$t$ doğrusu $\ell$ doğrusunu $P$ noktasında kessin. $t$ doğrusu $m$ doğrusunu kesmeseydi, $t$ ve $\ell$, $P$ noktasından geçen ve ikisi de $m$ doğrusuna paralel olan iki doğru olurdu. Aksiyom 6 gereği bunlar aynı doğru olurdu. Ama $t$, $\ell$ doğrusuna dik olduğundan bu yanlıştır. Demek ki $t$ doğrusu $m$ doğrusunu bir $Q$ noktasında keser ve $t$, $\ell$ ile $m$'nin bir kesenidir. @thm:pll-parallel-alternate gereği $P$ ve $Q$ noktalarındaki yöndeş açılar eşittir ve $P$ noktasındaki açı $90^\circ$'dir.
:::

Öklid, Aksiyom 6'yı bu biçimde ifade etmedi. Onun beşinci postülatı, iki doğrunun ne zaman ve hangi tarafta kesiştiğini söyler [@heath1908]. Bizim kitabımızda bu bir teoremdir.

::: theorem thm:pll-euclid-fifth (Öklid'in beşinci postülatı)
İki doğrunun bir keseni, bir tarafta toplamı $180^\circ$'den küçük olan iki karşı durumlu açı oluşturuyorsa bu iki doğru kesenin o tarafında kesişir.
:::

::: proof
$t$ doğrusu $\ell$ doğrusunu $P$ noktasında, $m$ doğrusunu $Q$ noktasında kessin. $t$'nin bir tarafında, $P$ noktasındaki $\angle 1$ ve $Q$ noktasındaki $\angle 2$ karşı durumlu açıları için $\angle 1 + \angle 2 < 180^\circ$ olsun. $\ell$ ve $m$ paralel olsaydı @thm:pll-parallel-alternate gereği $\angle 1 + \angle 2 = 180^\circ$ olurdu. Demek ki bir $R$ noktasında kesişirler. $R$'nin $t$'nin öbür tarafında olduğunu varsayalım. O taraftaki karşı durumlu açılar $180^\circ - \angle 1$ ve $180^\circ - \angle 2$'dir ve bunlar $PQR$ üçgeninin iki açısıdır. Toplamları $360^\circ - (\angle 1 + \angle 2) > 180^\circ$ olur ve bu @cor:pll-two-angles ile çelişir. Demek ki $R$ verilen taraftadır.
:::

İki yönü yan yana görmek yardımcı olur.

| İfade | Karşıtı | Aksiyom 6 gerekir mi? |
| --- | --- | --- |
| İç ters açılar eşit, öyleyse doğrular paralel (@thm:pll-alternate-parallel) | Doğrular paralel, öyleyse iç ters açılar eşit (@thm:pll-parallel-alternate) | ifade için hayır; karşıtı için evet |
| Bir doğruya dik olan iki doğru paraleldir (@cor:pll-corresponding-parallel) | İki paralelden birine dik olan doğru ötekine de diktir (@cor:pll-perp-to-parallel) | ifade için hayır; karşıtı için evet |

::: example ex:pll-find-angles
$\ell$ ve $m$ doğruları paraleldir ve bir $t$ keseni, $\ell$ doğrusunu $P$ noktasında $58^\circ$'lik bir açıyla keser. $t$'nin $m$ doğrusunu kestiği $Q$ noktasındaki dört açıyı bulalım. @thm:pll-parallel-alternate gereği $m$ doğrusundaki yöndeş açı $58^\circ$'dir. $m$ üzerinde onun yanındaki açı, komşu bütünler açılar olduklarından $180^\circ - 58^\circ = 122^\circ$'dir ve ters açılar öbür ikisini verir: $58^\circ$ ve $122^\circ$. Her adımın bir gerekçesi vardır ve yalnızca ilki $\ell$ ile $m$'nin paralel olmasını gerektirir.
:::

::: pitfall pit:pll-not-parallel (Eşit açılar yalnızca paralel doğrularda)
Çok doğrunun bulunduğu bir şekilde, yalnızca paralel görünen iki doğru için “iç ters açılar, öyleyse eşit” yazmak kolaydır. @thm:pll-parallel-alternate, doğruların paralel olmasını, verilmiş ya da ispatlanmış bir olgu olarak ister. Doğruların paralel olduğu bilinmiyorsa iç ters açılar, @fig:pll-angle-names içindeki gibi farklı olabilir. Teoremi kullanmadan önce iki paralel doğruyu ve keseni adlarıyla söyleyin.
:::

::: check chk:pll-postulate
1. Aksiyom 6'yı kendi sözlerinizle ifade edin. @cor:pll-parallel-exists buna ne ekler?
2. $\ell$ ve $m$ doğruları paraleldir ve bir kesen $\ell$ ile $73^\circ$'lik bir açı yapar. $m$ üzerinde aynı yandaki karşı durumlu açıyı bulun.
3. Bir kesenin oluşturduğu iki karşı durumlu açı $85^\circ$ ve $92^\circ$'dir. Doğrular kesişir mi? Hangi tarafta?
:::
