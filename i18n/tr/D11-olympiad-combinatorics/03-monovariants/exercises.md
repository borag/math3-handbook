---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/03-monovariants/exercises.md
source_hash: "8b433a7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mono-ht {level=1}
Bir satırdaki madenî paralar H ve T gösteriyor. Bir hamlede soldan sağa doğru H sonra T gösteren iki komşu para seçilir ve ikisi de çevrilir, böylece HT, TH olur. Sürecin durduğunu ve hamle sayısının seçimlere bağlı olmadığını gösterin.
:::

::: exercise exr:mono-signs-run {level=1}
Kısım 1'deki işaret sürecini, satırları $2, -3, 1$ ve $-1, -1, 1$ olan tabloda çalıştırın. Toplamı negatif olan bir satır varsa onu, yoksa bir sütun seçin. Her hamleden sonraki toplamı yazın ve hamle sayısını @prop:mono-signs sınırıyla karşılaştırın.
:::

::: exercise exr:mono-pentagon-run {level=1}
Beşgen sürecini $-1, 0, 0, 2, 0$ başlangıcından, her zaman ilk negatif sayıda çalıştırın. Her adımdan sonra $f$ değerini yazın ve her adımın onu $2 \lvert y \rvert S$ kadar azalttığını kontrol edin.
:::

::: exercise exr:mono-bag-which {level=1}
Kısım 4'teki torbada şunlardan hangileri hiçbir zaman artmaz: top sayısı, etiketlerin toplamı, etiketi 3 olan topların sayısı, sözlük sırasına göre $(c_3, c_2, c_1)$ listesi? Bunlardan hangileri her hamlede azalır?
:::

::: exercise exr:mono-conway-rows {level=1}
Hedef 4. satırdayken, 3. satırdayken, 2. satırdayken ve 1. satırdayken doğrunun altındaki yarı düzlemin ağırlığını hesaplayın. @prop:mono-conway ispatının bu satırlar hakkında neden hiçbir şey söylemediğini açıklayın.
:::

::: exercise exr:mono-parliament {level=2}
Bir mecliste her üyenin en çok üç düşmanı var ve düşmanlık karşılıklıdır. Üyelerin iki kamaraya öyle bölünebileceğini gösterin ki her üyenin kendi kamarasında en çok bir düşmanı olsun. (Aynı kamaradaki düşman çiftlerini sayın.)
:::

::: exercise exr:mono-sort-any {level=2}
Bir satırda $1, \dots, n$ sayıları bir düzende duruyor. Bir hamlede, büyük sayı $i$ yerinde olmak üzere, yalnızca komşular değil, herhangi iki $i < j$ yeri seçilir ve iki sayının yeri değiştirilir. Her hamlenin inversiyon sayısını azalttığını ve bu yüzden sürecin durduğunu gösterin.
:::

::: exercise exr:mono-gcd-lcm {level=2}
Bir tahtada sonlu sayıda pozitif tam sayı var. Bir hamlede tahtadan, hiçbiri ötekini bölmeyen iki sayı $a$ ve $b$ seçilir, bunlar silinir ve $\gcd(a, b)$ ile $\operatorname{lcm}(a, b)$ yazılır. Sürecin durduğunu gösterin. (Sayıların toplamına ve başlangıçtaki sayıların en küçük ortak katına bakın.)
:::

::: exercise exr:mono-lex-words {level=2}
a ve b harflerinden oluşan kelimeleri önce uzunluklarına göre, aynı uzunluktaki kelimeleri sözlük sırasına göre karşılaştırın. Bu sırada sonsuz azalan bir kelime zinciri olmadığını gösterin. Sonra “bir ba yerine ab yaz” sürecinin her kelimeden başlayarak durduğunu gösterin.
:::

::: exercise exr:mono-oslo-small {level=2}
Oslo Bankası probleminde $n = 2$ alın. Altı başlangıç satırını yazın ve 1'den 4'e kadar her $k$ için, her satırın solda aynı türden iki madenî paraya ulaşıp ulaşmadığına karar verin. @prop:mono-oslo ile karşılaştırın.
:::

::: exercise exr:mono-process-code {level=2 compute=true}
examples/D11/process programını, 12'ye kadar her $n$ için $L$'nin en büyük değerini ve ona ulaşan bütün başlangıçları bulacak şekilde değiştirin. Sonra beşgen sürecini, bileşenleri $-4$'ten $4$'e kadar olan ve toplamı pozitif olan her başlangıçtan çalıştırın; en uzun koşuyu ve onu veren başlangıçları bulun.
:::

::: exercise exr:mono-lean {level=2 lean=true}
Mathlib'li Lean 4'te, bir durum tipi üzerinde bir `step` bağıntısı ve `step s t` olduğunda `f t < f s` sağlayan, doğal sayılara giden bir `f` fonksiyonu için @thm:mono-stops teoremini ifade edin. Her `n` için `step (s n) (s (n + 1))` sağlayan bir `s : ℕ → σ` fonksiyonunun olmadığını ispatlayın. Sonra doğal sayı ikilileri üzerindeki sözlük sırasının iyi temelli olduğunu söyleyen Mathlib ifadesini bulun.
:::

::: exercise exr:mono-ngon {level=3}
$m \ge 3$ köşeli bir çokgenin köşelerine toplamı pozitif bir $S$ olan tam sayılar yerleştirin ve beşgen probleminin adımlarını kullanın. Bir yay, sayısı $1$'den $m - 1$'e kadar olan komşu köşelerin oluşturduğu bir dizidir. $g$, bütün yaylar üzerinden, yay üzerindeki sayıların toplamının mutlak değerlerinin toplamı olsun. $y < 0$ sayısında yapılan bir adımın $g$'yi $(S - y) - \lvert S + y \rvert \ge 2$ kadar azalttığını gösterin ve sürecin her $m$ için durduğu sonucuna varın.
:::

::: exercise exr:mono-ducci {level=3}
Dört tam sayı $a, b, c, d$ bir çember üzerinde duruyor. Bir adım onları $\lvert a - b \rvert$, $\lvert b - c \rvert$, $\lvert c - d \rvert$, $\lvert d - a \rvert$ ile değiştirir. Sonlu sayıda adımdan sonra dört sayının da 0 olduğunu gösterin. (En büyük sayının hiçbir zaman artmadığını ve dört adımdan sonra dört sayının da çift olduğunu gösterin.)
:::

::: exercise exr:mono-bath-max {level=3}
IMO 2019 madenî para probleminde, $n$ paralı başlangıçlar arasında $L(C)$'nin en büyük değerinin $n(n + 1)/2$ olduğunu ve ona yalnızca bir başlangıcın ulaştığını gösterin. Bu başlangıcı $n = 5$ ve $n = 6$ için bulun.
:::

::: exercise exr:mono-signs-real {level=3}
Kısım 1'deki işaret sürecinin gerçek sayılardan oluşan her tablo için durduğunu gösterin. Gerçek sayılardan oluşan her tablo için bazı satırların ve bazı sütunların işaretlerini, her satır toplamı ve her sütun toplamı en az 0 olacak şekilde değiştirebileceğimiz sonucuna varın.
:::

::: exercise exr:mono-bulgarian {level=4 source=brandt1982}
$n = 1 + 2 + \dots + k$ kartlık bir deste yığınlara bölünür. Bir hamlede her yığından bir kart alınır ve bu kartlar yeni bir yığın olarak bir araya konur. Durum, yığın boyutlarının verdiği $n$ sayısının [[integer-partition|bölüntüsüdür]]. Sürecin her başlangıçtan $k, k - 1, \dots, 1$ bölüntüsüne ulaştığını ve orada kaldığını ispatlayın.
:::

## Konuşalım

- Bir değişmez “asla” der, bir monovaryant ise “sonsuza dek değil” der. Bu bölümden ve Bölüm 2'den üç süreç seçin ve her birinin hangi tür niceliğe ihtiyaç duyduğunu ve nedenini bir arkadaşınızla tartışın.
- Conway'in askerlerinin ağırlığı, tek bir hamlenin ağırlığı sabit tutmasını istemekten çıkmıştı. Doğru niceliğin, tek bir hamlenin onu sabit tutmasını istemekten çıktığı başka problemler üzerine konuşun.
- Beşgeni, onu görmemiş bir arkadaşınıza öğretin. Önce süreci birkaç başlangıçtan çalıştırsın ve azalan bir nicelik tahmin etmeye çalışsın. Sonra farkların karelerinin toplamının birkaç tahmin denenerek nasıl ortaya çıktığını gösterin.
- Küçük proje: Bulgar solitere oyunu için bir program yazın. 30'a kadar her $n$ için sürecin ulaştığı devirleri ve uzunluklarını bulun, $n$ sayısı $1 + 2 + \dots + k$ biçiminde olmadığında ne olduğuna bakın.
