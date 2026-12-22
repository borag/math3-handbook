---
title: Notlar
source: content/N4-ordinary-differential-equations/07-boundary-value/notes.md
source_hash: "15381983"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Nottingham'da değirmencilik yapan ve az okul görmüş George Green, elektrik ve manyetizma üzerine yazdığı denemeyi 1828'de kendi parasıyla bastırdı [@green1828]. Bu yazı potansiyel sözcüğünü kullanıma soktu ve @eq:bvp-lagrange Lagrange özdeşliğinin üç boyutlu biçimini ispatladı. Green, denemenin Madde 5'inde toprağa bağlı kapalı bir iletken yüzeyi ve içindeki bir $p$ noktasında bir birim yükü ele alır. Yükün ve onun yüzeyde uyardığı elektriğin toplam potansiyeli $U$, yüzeyde sıfır olur ve $p$ yakınında $1/r$ gibi davranır. Green daha sonra özdeşliğini kullanarak, yüzeydeki verilen değerler için yüzeyin içindeki potansiyeli, bu değerlerin birim yükün uyardığı yoğunlukla çarpımının integrali olarak yazar. Bu $U$, Laplace denkleminin Green fonksiyonudur. @exr:bvp-green-paper bunun bir boyutlu durumunu çözer. Deneme, William Thomson 1845'te bulana kadar az okundu.

1836'da Liouville'in yeni dergisinin ilk cildi, ikinci mertebeden doğrusal denklemler için sınır değer problemlerini başlı başına bir konu hâline getiren iki makale yayımladı. Charles Sturm, çözümlerin sıfırlarını, işaret değişimlerini ve maksimumlarını denklemi çözmeden, doğrudan denklemden inceledi [@sturm1836]. Joseph Liouville, böyle bir denklemin, bir çubuğun her ucunda bir koşulu sağlayan çözümleriyle keyfî bir fonksiyonu seriye açtı [@liouville1836]. @sec:bvp-eigen kısmındaki sinüs serisi bunu en basit denklem için yapar. Bölüm 8 bu hikâyeyi anlatır ve onların teoremlerini ispatlar.

@thm:bvp-alternative teoremindeki alternatif, onu 1903'te sürekli çekirdekli integral denklemleri için ispatlayan Ivar Fredholm'un adını taşır. Sınır değer problemleri ile $G$ çekirdeğine sahip integral denklemleri arasındaki bağ bu teorinin başlıca gerekçelerinden biriydi ve Hilbert özfonksiyon açılımları teorisini bunun üzerine kurdu.

Doğrusal olmayan problemlerde Émile Picard, on dokuzuncu yüzyılın sonunda @thm:bvp-nonlinear teoremindeki gibi Green fonksiyonuyla ardışık yaklaşımları kullandı. G. Bratu 1914'te [@bratu1914], uç değerleri sıfır olan $y'' + \lambda e^y = 0$ denklemini bir ilk integralle çözdü. $\lambda$'nın bir kritik değerinin altında iki çözüm, o değerde bir çözüm ve üstünde hiç çözüm olmadığını buldu. Bu kritik değerle ilgili sayı, @exr:bvp-bratu-paper alıştırmasındaki $1.8745$'tir. Problem yanma teorisinde yeniden ortaya çıktı ve sayısal yöntemler için standart bir sınama problemidir.

Sınır değer problemleri için sonlu farklar, sayısal analizin ilk günlerine dayanır. @thm:bvp-finite-difference teoremindeki, kesikli maksimum ilkesine dayanan hata sınırı, sonraki birçok ispat için model oldu.

## Buradan nereye

Bölüm 8, ayrık koşullu $-(P y')' + Q y = \lambda w y$ özdeğer problemini inceler. @prop:bvp-green-symmetric önermesindeki Green fonksiyonu bu problemi, kompakt simetrik bir integral operatörünün özdeğer problemine çevirir. Bu, sonsuz sayıda özdeğer, ortogonal bir özfonksiyon sistemi ve her fonksiyonun bu özfonksiyonlarla açılımını verir. Sturm'un karşılaştırma teoremleri, @fig:bvp-eigenfunctions içindeki resimden sezilebileceği gibi, özfonksiyonların sıfırlarını sayar.

N7, kompakt öz-eşlenik operatörler için spektral teoremi ispatlar; Bölüm 8 bu teoremi somut bir biçimde kullanır. N8, @sec:bvp-eigen kısmındaki Fourier serilerini kendi başlarına ele alır ve burada yalnızca varsayılan yakınsaklığı da inceler. N9, ısı, dalga ve Laplace denklemlerini değişkenlerine ayırır ve bu bölümdeki sınır değer problemlerine ulaşır. Düzlemde ve uzayda Green fonksiyonları da kurar. C1, üç köşegenli ve bant sistemleri, ayrıca katı ve kararsız problemler için @pit:bvp-shooting-unstable uyarısının gerektirdiği yöntemleri ele alır.

## Başka kitaplar

[@teschl2012, Bölüm 5], sınır değer problemlerini kompakt simetrik operatörler çerçevesinde, Sturm-Liouville denklemleri, salınım teorisi ve periyodik problemlerle birlikte ele alır. [@ascherbook1995], sayısal çözüm için standart kitaptır. Kitabın Bölüm 3'ü sınır değer problemlerinin teorisini Green fonksiyonları ve koşullanma ile verir, Bölüm 4'ü atış ve çoklu atışı, Bölüm 8'i ise yöntemlerin ürettiği doğrusal olmayan sistemleri ele alır.

Mathlib'de sınır değer problemleri ve Green fonksiyonları yoktur. @exr:bvp-lean alıştırmasındaki integraller `intervalIntegral` ile `integral_id`, `intervalIntegral.integral_div`, `intervalIntegral.integral_sub` ve `intervalIntegral.integral_const` kullanır [@mathlib2026].
