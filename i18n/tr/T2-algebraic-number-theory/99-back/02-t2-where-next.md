---
title: "Buradan nereye"
source: content/T2-algebraic-number-theory/99-back/02-t2-where-next.md
source_hash: "9b85c009"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir sayı cisminin tam sayılarını, diskriminantını ve bir asal sayının üstündeki asalları bulabilirsiniz. Denklemleri ideallerle çözebilir, bir sınıf grubunu ispatıyla birlikte hesaplayabilir ve temel birimleri bulabilirsiniz. Sınıf grubunun sonluluğunu, Dirichlet birim teoremini ve analitik sınıf sayısı formülünü ispatladınız. İdealler ile kuadratik formlar arasında geçiş yapabilir, düzenli asallar için Fermat'nın son teoreminin birinci durumunu ispatlayabilir ve $p$-adik sayılarla hesap yapabilirsiniz. Bu beceriler birkaç yolu açar ve aşağıdaki kitapların çoğu başka kitaplara da ihtiyaç duyar.

## T5 Yerel Cisimler

Bölüm 11, $\mathbb{Q}_p$ cismini kurdu ve $K$'nin bir asalının, onun üzerinde derecesi $ef$ olan bir tamlama verdiğini ispatladı. T5 bu tamlamaları ve genişlemelerini kendileri için inceler. Bir genişlemeyi dallanmamış bir parçaya ve tam dallanan bir parçaya ayırır ve Kısım 4.7'nin eylemsizlik grubunu inceltip bir dallanma grupları zincirine dönüştürür. Kısım 4.6'nın diferenti her defasında bir asal için geri gelir. Dönüm noktası, herhangi bir sayıda değişkenli kuadratik formlar için Hasse-Minkowski teoremidir; Kısım 11.6 bunun üç değişkenli durumunu ispatlamıştı. G1 Topoloji de gerekir.

## T6 Sınıf Cisimleri Teorisi

Kısım 8.7'de, hangi asalların $x^2 + 5y^2$ biçiminde olduğunu 20 modülündeki bir denklik belirledi; Kısım 8.8'de ise 56 modülündeki hiçbir denklik bunu $x^2 + 14y^2$ için yapamadı. T6 bu farkı açıklar. Galois grubu değişmeli olan bir genişleme için bir asalın parçalanması, onun, alttaki cisimden kurulan bir gruptaki sınıfına bağlıdır. Kısım 4.8'in Frobenius elemanları iki grup arasındaki dönüşümü verir. T6'nın dönüm noktası Artin karşılıklılık yasasıdır ve karesel karşılıklılık onun özel bir durumudur. T6, Chebotarev yoğunluk teoremini de ispatlar ve Hilbert sınıf cismini, yani dallanmamış en büyük değişmeli genişlemeyi kurar. T5 ve A10 Homolojik Cebir gerekir.

## T3 Analitik Sayı Teorisi

Bölüm 10, $\zeta_K(s)$'yi ve $L(s, \chi)$ fonksiyonlarını $s = 1$ noktasının yakınında kullandı. T3, Riemann zeta fonksiyonunu ve $L(s, \chi)$ fonksiyonlarını bütün düzlemde inceler; orada sıfırlarının yerleri asalları denetler. Asal sayı teoremini ve bunun aritmetik dizilerdeki asallar için olan biçimini, hata tahminleriyle birlikte ispatlar. Dönüm noktası Bombieri-Vinogradov teoremidir. Yalnızca T1 ve N5 gerekir, dolayısıyla onu bu kitapla aynı zamanda okuyabilirsiniz.

## T4 Eliptik Eğriler

Kısım 8.4'ün indirgenmiş formları, karmaşık çarpımı olan eliptik eğrileri de verir: her form için bir eğri. T4, kübik bir eğrinin rasyonel noktalarını inceler. Mordell teoreminin oradaki ispatı, Kısım 6.6 ve 7.7'nin her sayı cismi için ispatladığı türden sonluluk iddialarını kullanır. T4, sınıf sayısı formülüyle aynı biçimde olan Birch ve Swinnerton-Dyer sanısıyla kapanır. T4 için T1, A5 ve N5 gerekir ve onu bu kitaptan önce ya da sonra okuyabilirsiniz.

## T8 Diofant Yaklaşımı

İrrasyonel bir cebirsel sayı, çok sayıda kesre aşırı yakın olamaz. T8 bu fikri denklemler hakkındaki teoremlere dönüştürür. Dönüm noktası, cebirsel sayıların yaklaşımı hakkındaki Roth teoremidir. Kısım 11.2'nin mutlak değerlerini ve Kısım 11.7'nin yerlerini birlikte kullanır. T8'in Bölüm 10'u, Kısım 7.7'nin iki küçük asal kümesi için çözdüğü, S-birimlerdeki $x + y = 1$ denklemini ve Kısım 3.8'in $s^3 - 9st^2 - 2t^3 = 1$'i gibi Thue denklemlerini ele alır. T8 için yalnızca bu kitap gerekir.

## C9 Kriptografi

Bölüm 5'te bir kafesin boyutu küçüktü ve kısa bir vektör bulmak kolaydı. 500 boyutta, en kısa vektöre yakın bir vektör bulan hızlı bir yöntem bilinmemektedir ve C9 şifreleri bunun üzerine kurar. Dual kafesi, LLL algoritmasını ve hatalarla öğrenme problemini ele alır; bu problemin en hızlı biçimleri, Bölüm 9'un $\mathbb{Z}[\zeta_n]$ halkalarındaki idealleri kullanır. C9 için, bu kitabın dayandığı kitapların dışında kalan T4 ve P1 Olasılık gerekir.

## Başka kitaplar

Beş kitap, her biri kendi sırası ve zevkiyle, bu kitabın konularının büyük bir kısmını kapsar.

- D. A. Marcus, *Number Fields*, bu kitaba en yakın olanıdır. Fermat'nın son teoreminden başlar ve birçok alıştırması sizi küçük adımlarla bütün teorilerin içinden geçirir.
- I. Stewart ve D. Tall, *Algebraic Number Theory and Fermat's Last Theorem*, daha az cebir ister. Kummer teoremini ispatlar, sonra Wiles'ın ispatının hikâyesini anlatır.
- J. Neukirch, *Algebraic Number Theory*, bütün bu teoriyi değerlemelerle, daha yüksek bir noktadan yeniden ele alır ve sınıf cisimleri teorisine ve L-fonksiyonlarına geçer.
- D. A. Cox, *Primes of the Form* $x^2 + ny^2$, Bölüm 8'i önce daha fazla cins teorisiyle, sonra da sınıf cisimleri teorisi ve karmaşık çarpımla sürdürür.
- L. C. Washington, *Introduction to Cyclotomic Fields*, Bölüm 9'u Kummer ölçütü, $p$-adik L-fonksiyonları ve siklotomik cisimlerin sınıf gruplarıyla sürdürür.

Kendi notlarınızı, aklınızda bir soruyla yeniden okuyun. Her teorem $\mathbb{Z}$'nin hangi olgusunu genişletir ve olgu geçersiz olduğunda onun yerini ne alır? Sayılar artık tek bir biçimde asalların çarpımı değildir, ama idealler öyledir. Birimler artık yalnızca $1$ ve $-1$ değildir, ama logaritmaları bir kafes oluşturur.
