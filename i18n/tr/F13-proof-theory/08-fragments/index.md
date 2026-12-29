---
title: Aritmetiğin parçaları
source: content/F13-proof-theory/08-fragments/index.md
source_hash: "f1492f85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir arkadaşınıza tümevarımın ne olduğunu sorun, çok geçmeden domino taşlarını duyarsınız. Birincisi düşer, her biri bir sonrakini devirir, böylece hepsi düşer. Bu benzetme iyidir, ama bir şeyi gizler: her taş bir ifade taşır ve benzetme, taşın üzerinde ne yazdığını söylemez.

İfade bazen $0 + 7 = 7$ gibi küçük bir hesaptır. Onu bir saniyede kontrol edebilirsiniz. Bazen bir sayının var olduğunu, örneğin $y = 2^{70}$ olan bir $y$ sayısı olduğunu söyler. Bunu kontrol etmek için bir arama gerekir. Bazen de aynı anda sonsuz sayıda sayıdan söz eder. O zaman hiçbir sonlu kontrol yetmez. Peano aritmetiği taşlarının üzerinde bütün bu ifadelere izin verir. Bu bölümde, yalnızca daha basit olanlara izin verilince geriye ne kaldığını soruyoruz.

@fig:frag-opening dört teoremi, tümevarımla bir ispatın $x$ ya da $y$ numaralı taşın üzerine koyduğu ifadeyle birlikte gösterir. Niceleyiciler işaretlidir, çünkü saydığımız onlardır.

::: figure fig:frag-opening {fig=f13-frag-opening width=1.0}
Dört teorem ve tümevarım formülleri. İşaretli semboller niceleyicilerdir. Yukarıdan aşağıya doğru hiç niceleyici yoktur, sınırlı iki tane vardır, sınırsız bir tane vardır ve “vardır”dan önce “her” vardır. İkinci satırda $y$, 0 değildir.
:::

Cevap, teorilerden oluşan bir merdivendir. $n$ numaralı basamakta, $n$ tane sırayla değişen niceleyicisi olan formüller için tümevarıma izin verilir. Merdivenin kesin bir biçimi vardır. @sec:frag-principles basamakları kurar ve üç ilkeyi karşılaştırır: tümevarım, en küçük sayı ilkesi ve koleksiyon. @sec:frag-isigma-one, birinci basamağın ilkel özyinelemeli aritmetiğin tamamını zaten içerdiğini gösterir. @sec:frag-free-cut, tümevarımın bir kural olduğu ispatlar için bir normal biçim bulur ve @sec:frag-parsons ondan programlar okur. Demek ki birinci basamağın tam olduğunu ispatladığı fonksiyonlar tam olarak ilkel özyinelemeli fonksiyonlardır.

Sonra yukarı çıkarız. @sec:frag-consistency kısmında her basamak, altındaki basamağın tutarlı olduğunu ispatlar. @sec:frag-functions kısmında her basamağın fonksiyonlarının ne kadar hızlı büyüyebileceğini hesaplarız. @sec:frag-outlook, merdivenin Hilbert programı için ne anlama geldiğini sorar ve @sec:frag-computing programları içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formülün aritmetik hiyerarşideki sınıfını bulmak ve sınırlı bir niceleyicinin bedelini söylemek;
- bir tümevarımı, daha yüksek bir sınıftan formül olmadan, en küçük sayı ilkesinin bir kullanımına çevirmek ve geri çevirmek;
- yalnızca $+$ ve $\cdot$ bulunan bir teoride özyinelemeyle bir fonksiyon tanımlamak;
- tümevarım bir kural olduğunda hangi kesmelerin kaldırılabildiğini, hangilerinin kalmak zorunda olduğunu söylemek;
- $\Sigma_1$ tümevarımıyla bir ispattan ilkel özyinelemeli bir fonksiyon okumak;
- her parçanın, altındaki parçanın tutarlılığını ispatladığını ve $\mathsf{PA}$'nın sonlu bir aksiyom listesi olmadığını ispatlamak;
- verilen hızlı büyüyen bir fonksiyonun tam olduğunu ispatlayan ilk parçayı bulmak.

## Ön koşullar

F2'den Peano aritmetiğini ve sınırlı formülleri (@def:pa-peano-arithmetic, @def:pa-delta-zero), $\beta$ fonksiyonunu (@thm:inc-beta) ve ikinci eksiklik teoremini bilmeniz gerekir. F5'ten ilkel özyinelemeli fonksiyonları ve Ackermann fonksiyonunu (@def:prec-ackermann) bilmeniz gerekir. Bu ciltten $\mathsf{PRA}$'yı ve ispatlar hakkında bildiklerini (@def:hilp-pra, @def:hilp-contains-pra), ayrıca kesme elemesiyle birlikte sekuent hesabını (@def:focl-calculus, @thm:focl-cut-elimination) bilmeniz gerekir. Kısım 8.5 ispatlanabilir biçimde tam fonksiyonun tanımını da (@def:ptot-provably-total) kullanır. Yalnızca @sec:frag-functions kısmı Bölüm 4'ün sonsuz dallı hesabını ve Bölüm 5'in sınırlarını gerektirir.

Parsons-Mints-Takeuti teoremine olabildiğince çabuk ulaşmak istiyorsanız Kısım 8.1-8.5'i okuyun. @thm:frag-pra-in-isigma ispatını ilk okuyuşta atlayabilirsiniz.
