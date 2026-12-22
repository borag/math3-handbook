---
title: "Notlar"
source: content/P4-stochastic-processes/02-countable-chains/notes.md
source_hash: "b40767cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Andrei Markov, büyük sayılar yasasının bağımsızlığa ihtiyaç duymadığını göstermek için 1906'da zincirleri ortaya koydu [@markov1906]. Paul ve Tatiana Ehrenfest, her duruma dönen bir sistemin yine de nasıl tersinmez görünebildiğini açıklamak için 1907'de torba modellerini önerdi [@ehrenfest1907]. George Pólya, 1921'de basit rastgele yürüyüşün bir ve iki boyutta başlangıcına döndüğünü, üç boyutta ise dönmediğini ispatladı [@polya1921]. Wolfgang Doeblin'in 1938 tarihli makalesi, ilk bağlaşım akıl yürütmesinin genellikle atfedildiği makaledir; bu akıl yürütme, sonlu zincirlerin yakınsamasını, iki kopyayı buluşana kadar çalıştırarak ispatlar [@doeblin1938]. Durağan bir dizinin bir kümeye ortalama dönüş zamanı için formül, yani kümenin olasılığının tersi, Mark Kac'a aittir [@kac1947]. K. R. Gabriel ve J. Neumann, 1962'de Tel Aviv'deki günlük yağmura iki durumlu bir zincir uydurdu [@gabrielneumann1962]. Bu bölüm onların modelini NOAA günlük ağının Los Angeles kaydıyla kullanır [@noaaghcnd2026; @menne2012].

## Buradan nereye

Bölüm 3, kalıcılığa ve pozitif kalıcılığa, gezinti ölçüsü olmadan, harmonik fonksiyonlar ve sürüklenme koşullarıyla karar verir. Bölüm 4, @thm:cmc-convergence teoremindeki yakınsamanın ne kadar hızlı olduğunu sorar ve bunu karışma zamanıyla ölçer. Bölüm 7, $P^n(x, x)$'in yakınsamasını yalnızca dönüş zamanının dağılımından veren yenileme teoremini ispatlar. N10, durağan zinciri bir dinamik sistem olarak ele alır ve bu bölümün sonundaki Bağlantı kısmı iki bakışı karşılaştırır.

## Başka kitaplar

James Norris (1997), bu bölümün sonuçlarını aynı gezinti akıl yürütmeleriyle, birçok örnekle ispatlar [@norris1997, Bölüm 1]. Rick Durrett (2016), zincirler üzerine birçok alıştırması olan kısa bir ders verir [@durrett2016]. Rick Durrett (2019), zincirleri Bölüm 5'te, genel durum uzaylarını Kısım 5.8'de ve ergodik teoremleri Bölüm 6'da ele alır [@durrett2019].

## Lean

Mathlib'de Markov çekirdekleri `ProbabilityTheory.IsMarkovKernel` olarak vardır ve sayılabilir bir küme üzerindeki bir zincir, ayrık bir uzay üzerindeki bir çekirdektir. Değişmezlik `ProbabilityTheory.Kernel.Invariant`, ayrıntılı denge ise, @prop:detailed-balance-stationary için `ProbabilityTheory.Kernel.IsReversible.invariant` ile birlikte, `ProbabilityTheory.Kernel.IsReversible`'dır. @exr:cmc-lean-reversible onları kullanır. Bir sürecin bir kümeye $n$ anında ya da ondan sonra girdiği ilk zaman `MeasureTheory.hittingAfter`'dır; süreç kümeye hiç girmediğinde, buradaki $\tau_A = \infty$ gibi, değeri $\top$'tur. Güçlü yasa `ProbabilityTheory.strong_law_ae_real`'dir. Mathlib'de zincirler için kalıcılık, gezintiler, pozitif kalıcılık ya da ergodik teorem yoktur [@mathlib2026].
