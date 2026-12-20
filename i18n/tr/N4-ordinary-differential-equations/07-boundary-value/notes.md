---
title: Notlar
source: content/N4-ordinary-differential-equations/07-boundary-value/notes.md
source_hash: "55c52720"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Nottingham'da değirmencilik yapan ve az okul görmüş George Green, elektrik ve manyetizma üzerine yazdığı denemeyi 1828'de kendi parasıyla, yaklaşık elli abone için bastırdı [@green1828]. Bu yazı potansiyel sözcüğünü kullanıma soktu ve $u \Delta v - v \Delta u$ ifadesinin hacim integrali ile bir yüzey integrali arasındaki özdeşliği ispatladı. Bu özdeşlik, @eq:bvp-lagrange Lagrange özdeşliğinin üç boyutlu biçimidir. Green, denemenin Madde 5'inde toprağa bağlı kapalı bir iletken yüzeyi ve içindeki bir $p$ noktasında bir birim yükü ele alır. Yükün ve onun yüzeyde uyardığı elektriğin toplam potansiyeli $U$, yüzeyde sıfır olur ve $p$ yakınında $1/r$ gibi davranır. Green daha sonra özdeşliğini kullanarak, yüzeydeki verilen değerler için yüzeyin içindeki potansiyeli, bu değerlerin birim yükün uyardığı yoğunlukla çarpımının integrali olarak yazar. Bu $U$, Laplace denkleminin Green fonksiyonudur. @exr:bvp-green-paper bunun bir boyutlu durumunu çözer. Deneme, William Thomson 1845'te bulana kadar az okundu ve 1871'de Green'in öbür yazılarıyla birlikte toplandı.

1836'da Liouville'in yeni dergisinin ilk cildi, ikinci mertebeden doğrusal denklemler için sınır değer problemlerini başlı başına bir konu hâline getiren iki makale yayımladı. Charles Sturm, ısı ve küçük titreşimler problemlerinde çözümlerin sıfırlarını, işaret değişimlerini ve maksimumlarını denklemi çözmeden, doğrudan denklemden inceledi [@sturm1836]. Joseph Liouville, bir çubuğun her ucunda bir koşulu sağlayan böyle bir denklemin çözümleriyle keyfi bir fonksiyonu seriye açtı. @sec:bvp-eigen kısmındaki sinüs serisi bunu en basit denklem için yapar [@liouville1836]. Bölüm 8 bu hikâyeyi anlatır ve onların teoremlerini ispatlar.

@thm:bvp-alternative teoremindeki alternatif, 1903'te sürekli çekirdekli integral denklemleri için ispatlayan Ivar Fredholm'un adını taşır. Sınır değer problemleri ile $G$ çekirdeğine sahip integral denklemleri arasındaki bağ bu teorinin başlıca gerekçelerinden biriydi ve Hilbert özfonksiyon açılımları teorisini bunun üzerine kurdu.

Doğrusal olmayan problemlerde Émile Picard, on dokuzuncu yüzyılın sonunda @thm:bvp-nonlinear teoremindeki gibi Green fonksiyonuyla ardışık yaklaşımları kullandı. G. Bratu 1914'te simetrik çekirdekli doğrusal olmayan integral denklemlerini inceledi [@bratu1914]. Kısım 27 ile 31 arasında, uç değerleri sıfır olan $y'' + \lambda e^y = 0$ denklemini bir ilk integralle çözdü. $\lambda$'nın bir kritik değerinin altında iki çözüm, o değerde bir çözüm ve üstünde hiç çözüm olmadığını buldu. Bu kritik değerle ilgili sayı, @exr:bvp-bratu-paper alıştırmasındaki $1.8745$'tir. Problem yanma teorisinde yeniden ortaya çıktı ve sayısal yöntemler için standart bir sınama problemidir.

Sınır değer problemleri için sonlu farklar, sayısal analizin ilk günlerine dayanır. @thm:bvp-finite-difference teoremindeki, ayrık maksimum ilkesine dayanan hata sınırı, sonraki birçok ispat için model oldu. Atış, çoklu atış ve bütün ızgarayı aynı anda ele alan yöntemlerin kararlılıklarıyla birlikte incelenmesi [@ascherbook1995] kitabının konusudur.

## Buradan nereye

Bölüm 8, ayrık koşullu $-(P y')' + Q y = \lambda w y$ özdeğer problemini inceler. @prop:bvp-green-symmetric önermesindeki Green fonksiyonu bu problemi, kompakt simetrik bir integral operatörünün özdeğer problemine çevirir. Bu, sonsuz sayıda özdeğer, ortogonal bir özfonksiyon sistemi ve her fonksiyonun bu özfonksiyonlarla açılımını verir. Sturm'un karşılaştırma teoremleri, @fig:bvp-eigenfunctions içindeki resimden sezilebileceği gibi, özfonksiyonların sıfırlarını sayar.

N7, Bölüm 8'in somut bir biçimde kullandığı kompakt öz-eşlenik operatörler için spektral teoremi ispatlar. N8, @sec:bvp-eigen kısmındaki Fourier serilerini kendi başlarına ele alır ve burada yalnızca varsayılan yakınsaklığı da inceler. N9, ısı, dalga ve Laplace denklemlerini bir ve daha çok boyutta değişkenlerine ayırır ve bu bölümdeki sınır değer problemlerine ulaşır. Green'in yaptığı gibi düzlemde ve uzayda Green fonksiyonları kurar. C1, üç köşegenli ve bant sistemlerin çözümünü ve maliyetlerini, ayrıca @pit:bvp-shooting-unstable uyarısının gerektirdiği katı ve kararsız problemler için yöntemleri ele alır.

## Başka kitaplar

[@teschl2012, Bölüm 5], sınır değer problemlerini kompakt simetrik operatörler çerçevesinde ele alır. Bir girişten sonra Kısım 5.2'de kompakt simetrik operatörleri geliştirir. Sturm-Liouville denklemleri ve düzgün problemler Kısım 5.3 ve 5.4'te, salınım teorisi Kısım 5.5'te, periyodik problemler Kısım 5.6'da gelir. [@ascherbook1995], sayısal çözüm için standart kitaptır. Kitabın Bölüm 3'ü sınır değer problemlerinin teorisini Green fonksiyonları ve koşullanma ile verir, Bölüm 4'ü atış ve çoklu atışı, Bölüm 8'i ise yöntemlerin ürettiği doğrusal olmayan sistemleri ele alır.

Mathlib'de sınır değer problemleri ve Green fonksiyonları yoktur. @exr:bvp-lean alıştırmasındaki integraller `intervalIntegral` ile `integral_id`, `intervalIntegral.integral_div`, `intervalIntegral.integral_sub` ve `intervalIntegral.integral_const` kullanır [@mathlib2026].
