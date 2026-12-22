---
title: Uygulamada durma
source: content/F5-computability/06-halting-problem/07-halt-practice.md
source_hash: "ffb4915c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Programcılar durma problemiyle her gün, daha zayıf bir biçimde karşılaşır. Bir derleyici hiç bitmeyen bir döngü için uyarı vermek ister, bir ispat asistanı da özyinelemeli bir tanımın tam bir fonksiyon tanımladığını bilmek zorundadır. @thm:halt-halting, bunların hiçbirinin bütün programlar için kesin olarak yapılamayacağını söyler. Araçlar bunun yerine bazı programlar için cevap verir, diğerlerini reddeder ya da açık bırakır.

## Biçim kuralları

İlk yol, kodun biçimiyle ilgili bir kuraldır. Araç bu kuralı kodu çalıştırmadan kontrol eder. Go, sonuç döndüren bir fonksiyonun gövdesi `return` olmadan sonuna ulaşabiliyorsa onu reddeder. Dil belirtimi bunu deyimlerin biçimine göre belirler: koşulu ve `break` deyimi olmayan bir `for` döngüsü bir son sayılır, iki dalında da döndüren bir `if` de öyle. Kural güvenlidir ama eksiktir: bir gövdenin sonundaki `for i := 0; i < 1; i++ { return i }` döngüsü her zaman döndürdüğü hâlde kural onu reddeder. Hiçbir kural hem güvenli hem tam olamaz, çünkü böyle bir kural, önüne konan herhangi bir programdan sonra gövdenin sonuna ulaşılıp ulaşılmadığına karar verirdi.

## Sonlanma denetleyicileri

İkinci yol bir ispattır. Lean, özyineleme yapısal olduğunda, yani her çağrı argümanın bir parçası üzerinde yapıldığında, ya da tanım `termination_by` ile her çağrıda azalan bir ölçü belirttiğinde özyinelemeli bir tanımı kabul eder. Azalmanın ispatlanması gerekir: Lean'in otomasyonu ya da kullanıcı `decreasing_by` ile bunu yapar. İspatı verilmeyen bir tanım, sonuç tipinin bir elemanı varsa `partial def` olarak işaretlenebilir. Lean bu durumda tanımı derler ve çalıştırır, ama fonksiyonu opak bir sabit olarak ele alır: hiçbir teorem onu açamaz, çünkü hiç durmayan bir fonksiyonun $f(n) = f(n) + 1$ denklemi $0 = 1$ eşitliğini ispatlardı.

AProVE gibi sonlanma ispatlayıcıları böyle ölçüleri kendileri arar [@giesl2017]. Cevap ispatla birlikte “evet”, bitmeyen bir çalışmayla birlikte “hayır” ya da “belki” olur. @thm:halt-halting gereğince üçüncü cevap ortadan kaldırılamaz. Daha iyi bir ispatlayıcı, bu cevabı daha az veren ispatlayıcıdır.

## Tek bir program, açık bir problem

Durma problemi bütün programlarla ilgilidir. Tek bir program da aynı ölçüde zor olabilir. Bir $n$ çift sayısını $n / 2$'ye, bir $n$ tek sayısını $3n + 1$'e gönderen Collatz dönüşümünü ve onu $n$'den başlayarak $1$'e ulaşana kadar yineleyen programı düşünün. Bu programın her $n \ge 1$ için durup durmadığı Collatz problemidir ve 1930'lardan beri açıktır [@lagarias1985]. Bu tek programın durma kümesi ya $\{ n : n \ge 1 \}$ kümesidir ya da değildir. Hangisi olduğunu kimse bilmiyor.

@fig:halt-collatz, $n \le 1000$ için çalışmaları gösteriyor. Hepsi duruyor ve bilgisayarlar çok daha büyük $n$ değerlerini kontrol etti. Ama sonlu sayıda girdinin kontrolü geri kalanlar hakkında hiçbir şey ispatlamaz. Meşgul kunduz bunu gösterir: bazı programlar ancak boyutlarının herhangi bir hesaplanabilir fonksiyonundan daha fazla adımdan sonra durur. Conway, $n$ sayısının belirli bir sayıya göre modülüne bağlı bir kuralla dönüştürüldüğü aynı türden problemlerin bir sınıf olarak karar verilemez olduğunu gösterdi [@lagarias1985]. Yani genel bir yöntem yoktur ve her dönüşüm kendi başına bir problemdir.

::: figure fig:halt-collatz {fig=f5-halt-collatz width=0.9}
$n = 1, \dots, 1000$ için Collatz dönüşümünün $n$'den $1$'e kaç adım sürdüğü. Her nokta, duran bir çalışmadır. En büyük adım sayısı $n = 871$ için $178$'dir. $27$'den başlayan çalışma $111$ adım sürer ve yolda $9232$'ye kadar çıkar.
:::

::: check chk:halt-practice
1. Collatz dönüşümünü $n = 6$'dan $1$'e kadar izleyin. Kaç adım sürer?
2. Go'da yazılmış bir `f(n)` fonksiyonu, `n > 0` olduğu sürece döngüde kalıyor, gövdede `n = n - 1` yapıyor, sonra `0` döndürüyor. Her girdide duruyor mu? Bir sonlanma denetleyicisinin kullanabileceği bir ölçü söyleyin.
3. Bir ispat asistanı, kullanıcının sonlandığını iddia ettiği her tanımı ispat olmadan neden kabul edemez?
:::
