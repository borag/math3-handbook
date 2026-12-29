---
title: "Bağlantı: diferansiyel denklemler"
source: content/N24-integral-equations/08-riemann-hilbert/10-rhpr-link-n25.md
source_hash: "d2710bde"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü konform dönüşümlere ve planlanan iki cilde bağlar. Sonrasında hiçbir şey ona dayanmaz. Diferansiyel denklemler üzerine önermeler sözle ve ispatsız verilir.

## Konform dönüşümler {#sec:rhpr-link-conformal link=N5}

N5'in [[riemann-mapping-theorem|Riemann dönüşüm teoremi]] (@thm:rmt-riemann-mapping), basit bağlantılı bir $U \ne \mathbb{C}$ bölgesinden birim diskin üzerine bir konform dönüşüm olduğunu söyler. $\Gamma$ eğrisinin $D$ iç bölgesi için bu dönüşüm, @sec:rhpr-hilbert kısmındaki türden bir problemin çözümüdür. $0 \in D$ olsun ve $f \colon D \to \mathbb{D}$, $f(0) = 0$ olan dönüşüm olsun. $\frac{f(z)}{z}$ fonksiyonunun $D$'de sıfırı yoktur, dolayısıyla $D$'de bir $w$ logaritması vardır. Sınırda $|f| \to 1$'dir. Demek ki
$$ \operatorname{Re} w(t) = -\log |t| \qquad (t \in \Gamma) . $$ {#eq:rhpr-map}
Bu, $D$ için, $\lambda = 1$ ile Hilbert problemidir. $w$'nin gerçek kısmı bir Dirichlet probleminin çözümüdür ve serbest sanal sabit diski döndürür. Tersine, $f$ dönüşümü Hilbert'in her problemini $D$'den diske taşır ve böylece @thm:rhpr-hilbert, $D$ için sayımı verir. Bu, $f$'nin ve tersinin sınıra kadar Hölder sürekli türevleri olduğunu kullanır. $C^2$ sınıfından bir eğri için bu, Kellogg'un, burada ispatlamadığımız bir teoremidir. $D$ bir diskten çok farklıysa Dirichlet problemi, Bölüm 5'teki gibi bir integral denklemiyle çözülür.

## Monodromisi verilmiş denklemler {#sec:rhpr-link-monodromy}

$A$'nın elemanları, kutupları $a_1, \ldots, a_p$ olan rasyonel fonksiyonlar olmak üzere, $N$ doğrusal diferansiyel denklemden oluşan bir $y'(z) = A(z) y(z)$ sistemine bakalım. Bir çözüm tabanını bir $a_j$ kutbunun çevresinde bir kez izlersek başka bir tabanla geri döneriz. Bu, birincisi çarpı sabit ve tersinir bir $M_j$ matrisidir. Bu matrisler sistemin *monodromisidir*. Riemann, üç kutuplu $N = 2$ durumunu inceledi ve Hilbert 1900'de karşıtını sordu [@hilbert1902b]: noktalar ve matrisler verilmişken sistemi bulun.

@sec:rhpr-matrix kısmına giden yol şudur. $a_1, \ldots, a_p$'den geçen kapalı bir $\Gamma$ eğrisi çizin. İçeride çözümlerden oluşan bir $Y$ matrisi, dışarıda bir başkasını ararız; öyle ki komşu iki nokta arasındaki yay üzerinde içerideki matris, dışarıdaki çarpı sabit bir $G$ matrisi olsun. @eq:rhpr-fik içindeki gibi bu sabit sağda durur. Bir noktanın çevresini dolaşınca iki yayı geçeriz ve iki sabit $M_j$'yi verir. Demek ki $Y$ bilinmeyeni, katsayısı her yay üzerinde sabit olan ve her $a_j$'de sıçrayan bir matris olan bir problemi çözer. Sıçramalar @sec:rhpr-arcs kısmındaki gibi ele alınır. $Y$ bulunduysa $Y' Y^{-1}$'in iki taraftan limitleri aynıdır, çünkü sabit matrisler birbirini götürür. Demek ki bu bir rasyonel fonksiyondur ve $A$ budur. Bu, Plemelj'in yoludur [@plemelj1908a]. Ayrıntılar, planlanan Karmaşık Bölgede Diferansiyel ve Fark Denklemleri cildindedir. $A$'nın ne tür kutupları olduğunu kısmi indeksler belirler.

## Büyük parametreler {#sec:rhpr-link-painleve}

@eq:rhpr-fik problemi ortogonal polinomları betimler. Benzer bir problem, bazı doğrusal olmayan dalga denklemlerinin çözümlerini betimler. Orada uzay değişkeni ve zaman, sıçramadaki parametrelerdir. İkinci mertebeden, doğrusal olmayan altı diferansiyel denklem olan Painlevé denklemlerinin de böyle problemleri vardır. Bunların hepsinde denklemin çözümü, $\Phi$'nin $\infty$'daki ilk katsayısından okunabilir.

Bu işe yarar, çünkü bir Riemann-Hilbert probleminin büyük parametreler için bir teorisi vardır. @thm:rhpr-small-norm ile biten yöntemde büyük $n$, $x$ ya da $t$ için, hatanın bir sınırıyla birlikte formüller elde ederiz. Jinho Baik, Percy Deift ve Kurt Johansson bu yöntemle, rastgele bir permütasyonun en uzun artan alt dizisinin dağılımını buldu [@baikdeiftjohansson1999]. Planlanan Painlevé Denklemleri ve Riemann-Hilbert Problemleri cildi Kısım 8.8 ve 8.9'dan başlar.
