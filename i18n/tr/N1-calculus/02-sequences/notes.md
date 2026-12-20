---
title: Notlar
source: content/N1-calculus/02-sequences/notes.md
source_hash: "b92b1b9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Matematikçiler limitleri tanımlamadan önce iki bin yıl boyunca kullandılar. Arşimet bir parabol parçasının alanını, $\tfrac14$ çarpanıyla küçülen alanların toplamıyla buldu. Sonucu iki yönlü bir olmayana ergiyle ispatladı: alan, üçgenin alanının $\tfrac43$ katından ne büyük ne de küçük olabilir. Bu akıl yürütme bir limitin mantığını taşır, ama bunun için bir sözcük kullanmaz. Newton son oranlardan, Leibniz sonsuz küçük niceliklerden söz etti; 1734'te Berkeley gibi eleştirmenler de bu niceliklerin ne olduğunu sordu.

Augustin-Louis Cauchy, 1821 tarihli *Cours d'analyse* adlı kitabında ilk kullanılabilir cevabı verdi [@cauchy1821]. Bir limiti sözcüklerle tanımladı: bir değişkenin ardışık değerleri, istenildiği kadar yakın olacak biçimde sabit bir değere yaklaşır. İspatlarında $\varepsilon$ ve $\delta$ küçük nicelikleriyle eşitsizlikler kullandı; on sekizinci yüzyılın yaklaşım teorisi da hataları sınırlamak için aynı araçları kullanmıştı. Grabiner bu çizgiyi [@grabiner1983] içinde izler. Cauchy niceleyicilerin sırasına her zaman dikkat etmedi ve bazı teoremleri onun ifade ettiği biçimiyle yanlıştır.

Karl Weierstrass ve Berlin'deki öğrencileri, 1850'lerden başlayarak tanımı niceleyicilerle, @def:sequence-limit içindeki biçimde yazdılar; bu tanımda ne hareket ne de “yaklaşan” bir değişken vardır. Eduard Heine, Weierstrass biçimini 1872'de yayımladı. Altında $n \to \infty$ oku bulunan $\lim$ gösterimi yirminci yüzyılın başlarında kullanılmaya başladı.

## Buradan nereye

Bölüm 3, bir dizinin limitini bilmeden yakınsak olduğunu ispatlamayı gösterir: sınırlı monoton bir dizi yakınsaktır, bir Cauchy dizisi de öyle. Ayrıca $e$ sayısını $(1 + 1/n)^n$ ifadesinin limiti olarak tanımlar. Bölüm 4, bir seriyi kısmi toplamlarının dizisi olarak ele alır ve @prop:geometric-sequence-limit geometrik seriyi hemen verir. Bölüm 5 bir fonksiyonun limitini tanımlar ve onu dizilerin limitlerine bağlar; sürekliliğin $\varepsilon$ ve $\delta$ biçimi de @sec:seq-limit-definition kısmındaki oyunu izler. Sonraki ciltlerde $\lvert a_n - L \rvert < \varepsilon$ bandı bir metrik uzayda bir yuvara, sonra bir topolojik uzayda bir komşuluğa dönüşür; bu bölümün ispatları neredeyse kelimesi kelimesine aktarılır.

## Başka kitaplar

[@abbott2015, Bölüm 2] aynı konuları pek çok iyi alıştırmayla işler ve sırası değiştirilmiş serilerle ilgili bir bilmeceyle başlar. [@spivak2008, Bölüm 22], fonksiyonların limitlerinden sonra dizileri ele alır ve uzun bir problem takımı verir. [@rudin1976, Bölüm 3], sonuçları metrik uzaylar için kısa ve eksiksiz biçimde verir. [@polya1972, Birinci Kısım], diziler üzerine daha zor problemlerden oluşan bir derlemedir ve @exr:seq-sine-iteration bunlardan biridir.
