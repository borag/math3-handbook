---
title: "Mutlak değer ve parçalı fonksiyonlar"
source: content/S17-functions-and-graphs/04-absolute-value-functions/index.md
source_hash: "6d966454"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1-3'teki grafiklerin çoğu köşesiz ve kopuksuz, düzgün eğrilerdir. Günlük hayattaki birçok kural başka türden grafikler verir. Sayı doğrusunda $x$ noktasının 3 noktasına uzaklığı $|x - 3|$'tür. Grafiğinin $x = 3$ noktasında keskin bir köşesi vardır. @ex:dom-fare içindeki taksi ücreti sıçramalarla artar: başlanan her kilometre ücrete 2 lira ekler. @fig:abs-opening iki grafiği de gösteriyor.

::: figure fig:abs-opening {fig=s17-abs-opening width=1}
(a) $x$'in 3'e uzaklığı $y = |x - 3|$; $(3, 0)$ noktasında bir köşe vardır. (b) $d$ km'lik bir yolculuğun taksi ücreti; her tam kilometrede bir sıçrama vardır.
:::

İki fonksiyon da parçalar hâlinde verilmiştir: tanım kümesinin bir bölümünde bir formül, başka bir bölümünde başka bir formül geçerlidir. Bu bölümde bu tür fonksiyonları okumayı, yazmayı ve çizmeyi öğreneceğiz. İlk örnek mutlak değerdir, çünkü $|x|$ ifadesi 0'ın bir yanında $x$'e, öbür yanında $-x$'e eşittir.

Mutlak değeri bir uzaklık olarak ele alarak başlıyor ve üçgen eşitsizliği de içinde olmak üzere kurallarını ispatlıyoruz. Sonra $|x|$ fonksiyonunun ve ötelenmiş kopyalarının grafiklerini çiziyor, mutlak değerli denklemleri ve eşitsizlikleri çözüyoruz. Sonunda parçalı fonksiyonları genel olarak ve taksi ücretini tek bir formülle yazan tam değer fonksiyonunu inceliyoruz.

::: note {for=teachers}
Kısım 1, S10'daki mutlak değeri bir uzaklık olarak hatırlatır, $|ab| = |a||b|$ eşitliğini S15'teki bir karenin karekökü ile ispatlar ve üçgen eşitsizliğini karelerle ispatlar. Kısım 2, $a|x - h| + k$ fonksiyonunu Bölüm 2'deki hareketlerle, $|f(x)|$ ve $f(|x|)$ fonksiyonlarını katlamalarla çizer. Kısım 3 denklemleri ve eşitsizlikleri durumlara ayırır ve her durumun kontrolünde ısrar eder. Kısım 4 parçalı fonksiyonları tanımlar, mutlak değerlerin toplamını parçalı biçimde yazar ve en büyük ile en küçük değer için formülleri verir. Kısım 5 tam değer fonksiyonunu tanımlar ve iki temel kuralını ispatlar. İspatlar kısadır; asıl tehlike durumlardadır, bu yüzden her seferinde her durumun aralığını sorun.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $|a - b|$ ifadesini $a$ ile $b$ arasındaki uzaklık olarak okumak ve $|ab| = |a||b|$ ile $|a + b| \le |a| + |b|$ kurallarını kullanmak;
2. $y = a|x - h| + k$, $y = |f(x)|$ ve $y = f(|x|)$ fonksiyonlarının grafiğini çizmek;
3. mutlak değerli denklemleri ve eşitsizlikleri durumlara ayırarak ve uzaklıklarla çözmek, her durumu kontrol etmek;
4. bir parçalı fonksiyonu okumak, değerini hesaplamak ve çizmek, mutlak değerlerin toplamını parçalı biçimde yazmak;
5. tam değer fonksiyonuyla hesap yapmak ve basamak fonksiyonlarını çizmek.

## Başlamadan önce

S10'dan mutlak değeri bir uzaklık olarak (@def:opp-absolute-value) ve kurallarını (@prop:opp-abs-rules) bilmeniz gerekir. S15'ten $\sqrt{a^2} = |a|$ eşitliğini (@prop:surd-sqrt-square) bilmeniz gerekir. S11'den bir eşitsizlik üzerindeki işlemleri (@prop:ine-moves) bilmeniz gerekir. Bölüm 2'den birleşik hareketi (@thm:tr-combined), Bölüm 3'ten çift fonksiyonları (@def:eo-even) bilmeniz gerekir.
