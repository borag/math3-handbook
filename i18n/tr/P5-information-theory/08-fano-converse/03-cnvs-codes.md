---
title: Kodlar ve hataları
source: content/P5-information-theory/08-fano-converse/03-cnvs-codes.md
source_hash: "a7f40aff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiçbir kodun bir şeyi yapamayacağını ispatlamak için bir kodun ne olduğunu söylemeliyiz. Tanım, akıllı bir mühendisin deneyebileceği hiçbir şeyi dışarıda bırakmamalıdır.

::: definition def:cnvs-code (Kanal kodu) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanal ve $n, M \ge 1$ olsun. Bir $(n, M)$ **kanal kodu** (channel code) iki parçadan oluşur.

1. *Kodlayıcı* her $m \in \{1, \ldots, M\}$ mesajına bir $x^n(m) \in \mathcal{X}^n$ kelimesi, yani onun *kod kelimesini* verir.
2. *Çözücü*, $\mathcal{Y}^n$'den $\{0, 1, \ldots, M\}$'ye bir $g$ fonksiyonudur. 0 değeri “karar veremiyorum” demektir.

Kodun *oranı* kullanım başına $R = \frac1n \log M$ bittir. $D_m$, $g(y^n) = m$ olan $y^n$ çıktı kelimelerinin kümesi olsun. $m$ mesajının *hatası* şudur:
$$ \lambda_m = 1 - W^n(D_m \mid x^n(m)) = \sum_{y^n \notin D_m} W^n(y^n \mid x^n(m)) . $$ {#eq:cnvs-lambda}
*Ortalama hata* $\frac1M \sum_m \lambda_m$, **kodun en büyük hatası** (maximal error of the code) ise $\max_m \lambda_m$'dir.
:::

600 bitlik bir mesaj, $M = 2^{600}$ mesajdan biridir; bu yüzden $n = 1000$ olan bir kodun oranı 0.6'dır. Ortalama hata, bütün mesajlar eşit olasılıklıysa bir bloğun yanlış olma olasılığıdır. En çok en büyük hata kadardır. Demek ki ortalama hata için bir alt sınır daha güçlü önermedir ve sınırlarımızı ortalama için ispatlarız.

$D_1, \ldots, D_M$ kümeleri ayrıktır, çünkü çözücü her kelime için tek bir cevap verir. Bu küçük olgu @sec:cnvs-strong-converse kısmının kalbidir. İki mesajın kod kelimesi aynı olabilir, ama o zaman bu iki mesajın hatalarının toplamı en az 1'dir.

::: example ex:cnvs-small-codes (Üç küçük kod)
Gürültüsü 0.1 olan ikili simetrik kanalı alın.

1. *Üç kopya.* $n = 3$, $M = 2$ ve kelimeler 000 ve 111 olsun; kararı çoğunluk versin. Oran $\frac13$'tür. İki hata da $3 \cdot 0.1^2 \cdot 0.9 + 0.1^3 = 0.028$'dir.
2. *Beş kopya.* Oran $\frac15$'tir ve iki hata da 0.00856'dır.
3. *İki denetim.* $n = 5$ ve $M = 8$ olsun. Mesaj, üç bitlik $(a, b, c)$'dir ve kod kelimesi, 2 modülünde, $(a, b, c, a + b, a + c)$'dir. Oran $\frac35$'tir. Çözücü iki denetime bakar. İkisi de sağlanıyorsa hiçbir şeyi değiştirmez. İkisi de bozulursa $a$'yı ters çevirir. Yalnızca birincisi bozulursa $b$'yi, yalnızca ikincisi bozulursa $c$'yi ters çevirir.

Üçüncü çözücü, hiçbir bit yanlış değilse ya da ilk üç bitten tam olarak biri yanlışsa ve başka hiçbiri yanlış değilse doğru cevap verir. Öteki her durumda yanlış bir mesaj verir. Demek ki her mesajın hatası şudur:
$$ 1 - \big( 0.9^5 + 3 \cdot 0.1 \cdot 0.9^4 \big) = 1 - 0.787 = 0.213 . $$
Hiç denetimsiz üç bitin hepsi $0.9^3 = 0.729$ olasılıkla doğrudur. Denetimler biraz yardımcı olur ve bedeli daha düşük bir orandır.
:::

## En iyi çözücü

Kodlayıcı sabittir ve bütün mesajlar eşit olasılıklıdır. Ortalama hatası en küçük olan çözücü hangisidir? Bir çıktı kelimesine bakın. Çözücü, bu kelimeye en büyük olasılığı veren bir mesajın adını vermelidir.

::: proposition prop:cnvs-ml (En iyi çözücü) {lean="none: not in Mathlib"}
$x^n(1), \ldots, x^n(M)$ kod kelimeleri sabit olsun. Her çözücünün ortalama başarı olasılığı en çok şudur:
$$ \frac1M \sum_{y^n \in \mathcal{Y}^n} \max_{1 \le m \le M} W^n(y^n \mid x^n(m)) . $$ {#eq:cnvs-ml}
Eşitlik ancak ve ancak bu en büyük değerin pozitif olduğu her $y^n$ kelimesi için $g(y^n)$, $W^n(y^n \mid x^n(m))$ değeri en büyük olan bir mesaj ise geçerlidir. Ek rastgelelik kullanan bir çözücü için de üst sınır aynıdır.
:::

::: proof
Çözücü $m$ cevabını $\rho(m \mid y^n)$ olasılıkla versin. Rastgelelik kullanmayan bir çözücü için bu, $m = g(y^n)$ ise 1, değilse 0'dır. Ortalama başarı olasılığı şudur:
$$ \frac1M \sum_{m=1}^M \sum_{y^n} W^n(y^n \mid x^n(m)) \, \rho(m \mid y^n) = \frac1M \sum_{y^n} \sum_{m=1}^M \rho(m \mid y^n) \, W^n(y^n \mid x^n(m)) . $$
Sabit $y^n$ için $\rho(m \mid y^n)$ ağırlıkları en az 0'dır ve toplamları en çok 1'dir. Demek ki iç toplam, $W^n(y^n \mid x^n(m))$'nin en büyük değerinden büyük değildir. Bu değer pozitifse eşitlik için, ona ulaşan mesajların üzerinde ağırlığın tamamı, yani 1 olmalıdır. Değer 0 ise cevap önemli değildir.
:::

Böyle bir çözücüye *en çok olabilirlik* çözücüsü denir. Gürültüsü $0 < \varepsilon < \frac12$ olan ikili simetrik kanal için $\varepsilon^t (1 - \varepsilon)^{n - t}$ olasılığı, değişen bitlerin $t$ sayısı arttıkça azalır. Demek ki en iyi çözücü, çıktıya [[hamming-distance|Hamming uzaklığı]] en küçük olan bir kod kelimesini alır. @ex:cnvs-small-codes içindeki üç çözücünün hepsi bunu yapar. İki denetimli kodda, 32 çıktı kelimesinin her biri bir kod kelimesidir ya da bir kod kelimesinden tek bir bitte farklıdır.

Büyük $n$ için önerme bir programı değil, bir hedefi betimler. $n = 1000$ ve oranı 0.5 olan bir kodun $2^{500}$ kod kelimesi vardır ve kimse hepsini karşılaştıramaz. Bu bölümün alt sınırları en iyi çözücü için geçerlidir, dolayısıyla yapılabilecek kadar hızlı olan her çözücü için de geçerlidir.

## Ulaşılabilir oranlar

Gürültülü bir kanalda uzunluğu sabit olan bir kodun genellikle bir hatası vardır. Bu yüzden, oranı yüksek kalırken hataları 0'a yakınsayan bir kod dizisi isteriz.

::: definition def:cnvs-achievable (Ulaşılabilir oran) {lean="none: not in Mathlib"}
Bir $R \ge 0$ sayısı için, her $n \ge 1$'de $M_n \ge 2^{nR}$ olan bir $(n, M_n)$ kodu varsa ve bu kodların en büyük hataları $n \to \infty$ iken 0'a yakınsıyorsa, $R$'ye $W$ kanalının bir **ulaşılabilir oran**ı (achievable rate) denir.
:::

Tanım en büyük hatayı kullanır, bu yüzden sonunda her mesaj güvendedir. @exr:cnvs-average-maximal, ortalama hatanın, sınırdaki oran dışında, aynı oranları vereceğini gösterir. $R$ ulaşılabilirse daha küçük her oran da aynı kodlarla ulaşılabilirdir.

0 oranı, tek bir mesajla, her zaman ulaşılabilirdir. Tekrarlamak daha fazlasını vermez: bir ikili simetrik kanal için $n$ kopyalı kodların hataları $\varepsilon < \frac12$ iken 0'a yakınsar, ama $\frac1n$ oranları da 0'a yakınsar. Tuşun harfini ya da bir sonrakini basan bir daktilonun $\log 13$ ulaşılabilir oranı vardır; bunun için 13 güvenli tuştan $n$ harf kullanılır ve hiç hata olmaz (@sec:cpty-opening).

Gürültüsü 0.1 olan kanal için hangi oranlar ulaşılabilirdir? Sonraki kısım, hiçbirinin 0.531'in üstünde olmadığını gösterir. Bölüm 9, 0.531'in altındaki bütün oranların ulaşılabilir olduğunu gösterir.

::: check chk:cnvs-codes
1. Bir kodun oranı $\frac12$, uzunluğu 20'dir. Kaç mesajı vardır?
2. İki denetimli kodda 11111 kelimesi ulaşıyor. Çözücü ne der?
3. Bir kodun ortalama hatası 0.01'dir ve $M = 100$ mesajı vardır. En büyük hata ne kadar büyük olabilir?
4. İki denetimli koddaki çözücü, bir denetim bozulursa 0 cevabını da verebilsin. Şimdi hata olasılığı nedir ve yanlış bir mesaj verme olasılığı nedir?
:::
