---
title: Huffman kodu
source: content/P5-information-theory/05-source-coding/05-srcd-huffman.md
source_hash: "b93a926f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Shannon kodu her uzunluğu yukarı yuvarlar ve Kraft toplamının bir parçasını boşa harcar. Şimdi ortalama uzunluğu mümkün olan en küçük değer olan bir kod kuruyoruz. Shannon'ın fikri olası harflerden başlar. David Huffman öteki uçtan, en az olası harflerden başladı.

İki basamak için kural kısadır. En az olası iki harfi, olasılığı ikisinin toplamı olan yeni bir harfte birleştirin. Geriye bir harf kalana kadar bunu tekrarlayın. Birleştirmeler bir ağaç oluşturur ve basamakları ağacın ayrıtları taşır. D12 algoritmaya adını verir ve onun iki basamak ve pozitif ağırlıklar için en iyi olduğunu ispatlar (@alg:grd-huffman, @thm:grd-huffman). Süreyi de bulur: bir yığınla, $m$ harf için $O(m \log m)$ işlem. Burada 0 olasılıklarına ve ikiden çok basamağa da ihtiyacımız vardır.

::: example ex:srcd-huffman (Beş harf)
Olasılıklar 0.4, 0.2, 0.2, 0.1, 0.1'dir. Önce $d$ ile $e$'yi, olasılığı 0.2 olan $de$'de birleştirin. Şimdi olasılığı 0.2 olan üç harf vardır: $b$, $c$ ve $de$. Bunların herhangi ikisi birleştirilebilir.

- $c$ ile $de$'yi 0.4 olasılıklı $cde$'de birleştirin. O zaman geriye 0.4, 0.4 ve 0.2 kalır. $a$ ile $b$'yi, sonra da son ikisini birleştirin. Bu, uzunlukları 2, 2, 2, 3, 3 olan A kodunu verir.
- Aynı biçimde başlayın, ama sonra $b$ ile $cde$'yi, en sonda da $a$'yı birleştirin. Bu, uzunlukları 1, 2, 3, 4, 4 olan B kodunu verir.

@fig:srcd-huffman iki yolu da gösteriyor. Yeni harflerin olasılıklarının toplamı iki durumda da $0.2 + 0.4 + 0.6 + 1 = 2.2$'dir ve bu, ortalama uzunluktur. A kodunun uzunlukları birbirinden daha az farklıdır; bir kod kelimesinin küçük bir yazmaca sığması gerekiyorsa bu işe yarar.
:::

::: figure fig:srcd-huffman {fig=p5-srcd-huffman panels=2 width=1.0}
Beş harf için birleştirmeler. Her sütun, bir birleştirme daha yapıldıktan sonraki olasılıkları gösterir ve yeni bir harfteki iki çizgi onun hangi harfleri birleştirdiğini gösterir. Sol: A kodu. Sağ: B kodu. Yeni harflerin olasılıkları iki panelde de 0.2, 0.4, 0.6 ve 1'dir.
:::

## İkiden çok basamak

$D$ basamakla, en az olası $D$ harfi birleştiririz. Her birleştirme harflerin sayısını $D - 1$ azaltır. Son birleştirmede tam olarak $D$ harf olması için harflerin $m$ sayısı $m \equiv 1 \pmod{D - 1}$ koşulunu sağlamalıdır. Sağlamıyorsa önce alfabeyi olasılığı 0 olan harflerle doldururuz. Bunlardan en çok $D - 2$ tane gerekir. $D = 2$ için hiç gerekmez.

Neden sonda değil de başta? $D$'den az harfli bir birleştirme ağaçta boş yerler bırakır. Köke yakın boş bir yer, başka harflerin kelimeleri uzunken hiçbir harfin kullanmadığı kısa bir kelimedir. Eklenen harflerin olasılığı en küçüktür, bu yüzden hepsini ilk birleştirmeye alabiliriz. Orada boş yerler en büyük derinliktedir ve zarar vermez.

::: example ex:srcd-ternary (Altı harf ve üç basamak)
Olasılıklar 0.25, 0.25, 0.2, 0.15, 0.1, 0.05'tir. 6 çift sayı ve $D - 1 = 2$ olduğundan olasılığı 0 olan bir harf ekleriz. İlk birleştirme 0, 0.05 ve 0.1'i alır ve 0.15 verir. İkincisi 0.15, 0.15 ve 0.2'yi alır ve 0.5 verir. Üçüncüsü 0.25, 0.25 ve 0.5'i alır. Uzunluklar 1, 1, 2, 2, 3, 3 ve $L = 0.15 + 0.5 + 1 = 1.65$'tir. 3 tabanındaki entropi $H_3 = 1.529$'dur.

Eklenen harf olmasaydı birleştirmeler $0.05 + 0.1 + 0.15 = 0.3$, sonra $0.2 + 0.25 + 0.25 = 0.7$ olurdu ve sonra kök için yalnızca iki harf kalırdı. Bu kodun ortalaması $L = 0.3 + 0.7 + 1 = 2$'dir ve uzunluğu 1 olan bir kelime kullanılmaz.
:::

## İspat

$\mathcal{X}$ için tek türlü çözülebilen hiçbir kodun ortalama uzunluğu daha küçük değilse bir kod $p$ için en iyidir. @thm:srcd-mcmillan ve @thm:srcd-kraft gereğince yalnızca önek kodlarını karşılaştırmak yeter. Bir en iyi kod vardır. Yalnızca $p(x) > 0$ olan harflerin uzunlukları önemlidir ve bunlar $\ell_x \le L/p(x)$ eşitsizliğini sağlar, bu yüzden verilen bir kodla bu uzunlukların yalnızca sonlu sayıda seçimi yarışır.

Bir önek kodunu, kod kelimeleri yapraklar olan bir ağaç olarak çizeriz. Bir iç düğüm, bir kod kelimesinin kendisinden farklı bir önekidir. Altında $D$ yer vardır ve bir yerde ne bir yaprak ne de bir iç düğüm varsa bu yer boştur.

::: lemma lem:srcd-brothers (En az olası harfler kardeştir) {lean="none: not in Mathlib"}
$m \ge D$ harfin dağılımı $p$ olsun; burada 0 olasılıklarına izin vardır. $m \equiv 1 \pmod{D-1}$ olsun. $D$ harfi, başka hiçbir harf seçilen bir harften daha az olası olmayacak biçimde seçin. O zaman bir en iyi önek kodu, seçilen harflere yalnızca son basamakta farklı olan kelimeler verir.
:::

::: proof
En iyi kodlar arasından, bütün harfler üzerinden $\sum_x \ell_x$ toplamı en küçük olan birini alın. $l$ en büyük uzunluk olsun. *Ağacında boş yer olmadığını gösteriyoruz.*

Derinliği $l$'den küçük olan boş bir yer, $l$ derinliğinden bir yaprağı alabilirdi. Bu, $L$'yi artırmaz ve uzunlukların toplamını azaltır, ki bu olanaksızdır. Demek ki bütün boş yerlerin derinliği $l$'dir ve bunlar $l - 1$ derinliğindeki iç düğümlerin altındadır. Bu düğümlerin bütün çocukları yapraktır. Böyle bir düğümün yalnızca bir çocuğu olsaydı bu yaprağı yukarıya, düğüme taşıyabilirdik ve bu yine toplamı azaltırdı. (Düğüm kök değildir, çünkü en az iki harf vardır.) Demek ki bu düğümlerin her birinin en az iki çocuğu vardır.

$i$ iç düğüm ve $M$ boş yer olsun. O zaman $iD$ yer vardır ve bunlarda $m$ yaprak, $i - 1$ iç düğüm ve $M$ boşluk bulunur. Demek ki
$$ m = 1 + i(D - 1) - M . $$ {#eq:srcd-places}
olur. Buradan $M$, $D - 1$'in bir katıdır. $M \ge D - 1$ olduğunu varsayalım. $l - 1$ derinliğindeki bir $v$ düğümünün $e \ge 1$ boş yeri olsun. $v$'nin $D - e \ge 2$ çocuğu vardır ve öteki düğümlerin, hepsi $l$ derinliğinde olmak üzere, en az $D - 1 - e$ boş yeri vardır. $v$'nin çocuklarından $D - 1 - e$ tanesini, hiçbir uzunluğu değiştirmeden oraya taşıyın. O zaman $v$'nin bir çocuğu kalır ve onu yukarıya, $v$'ye taşırız. Uzunlukların toplamı düşer, ki bu olanaksızdır. Demek ki $M = 0$'dır.

Şimdi en büyük derinlikte bir yaprak alın. Üstündeki düğümün $D$ çocuğu vardır ve hepsi $l$ derinliğinde yapraktır. $Z$ bunların harflerinin kümesi, $Y$ seçilen harflerin kümesi olsun. $Y$'nin $Z$'de olmayan harflerini, $Z$'nin $Y$'de olmayan harfleriyle birebir eşleyin ve her çiftte kod kelimelerinin yerini değiştirin. $y$ ile $z$ böyle bir çiftse $p(y) \le p(z)$ ve $\ell_y \le \ell_z = l$ olur. Yer değiştirme $L$'yi şu kadar değiştirir:
$$ p(y) \ell_z + p(z) \ell_y - p(y) \ell_y - p(z) \ell_z = -\big(p(z) - p(y)\big)(\ell_z - \ell_y) \le 0 . $$
Demek ki yeni kod da en iyidir ve seçilen harflerin kelimeleri tek bir düğümün kelimeleridir.
:::

::: theorem thm:srcd-huffman (Huffman kodu en iyidir) {lean="none: not in Mathlib"}
$p$, $m \ge 2$ harfli sonlu bir alfabe üzerinde bir dağılım olsun. Alfabeyi, harflerin sayısı $\equiv 1 \pmod{D-1}$ olana kadar olasılığı 0 olan harflerle doldurun. En az olası $D$ harfi, geriye bir harf kalana kadar tekrar tekrar birleştirin. Birleştirmelerin ağacı, tek türlü çözülebilen bütün kodlar arasında $L$'si en küçük olan bir önek kodu verir. $m = 1$ için tek basamaklı bir kelime en iyidir.
:::

::: proof
*Doldurma gerekmiyor.* $m \equiv 1 \pmod{D-1}$ olsun ve birleştirmelerin sayısı üzerinde tümevarım kullanın. Bir birleştirme için $m = D$'dir, bütün kelimeler tek basamaklıdır ve $L = 1$ mümkün olan en küçük değerdir. Şimdi daha çok birleştirme olsun, yani $m > D$ olsun. $Y$, ilk birleştirmenin harflerinin kümesi olsun. $p'$, bunların yerini $p'(y') = \sum_{y \in Y} p(y)$ olan yeni bir $y'$ harfinin aldığı dağılım olsun.

$p'$ için ortalaması $L'$ olan bir önek kodu alın. $D$ basamağın her birini $y'$'nin kelimesinin sonuna yazın ve yeni kelimeleri $Y$'deki harflere verin. Bu, $p$ için bir önek kodudur ve ortalaması şudur:
$$ L = L' + p'(y') . $$ {#eq:srcd-join}
Tersine, @lem:srcd-brothers lemmasındaki, seçilen harfleri $Y$ olan, $p$ için en iyi kodu alın. Bu harflerin kelimeleri aynı $w$ ile $w0, w1, \ldots$ olsun. Bu $w$ boş değildir, çünkü başka harfler vardır. $w$'yi $y'$'ne verin. $D$ kelime $w$'den sonraki bütün basamakları kullanır, bu yüzden başka hiçbir kelime $w$ ile başlamaz. Başka hiçbir kelime $w$'nin öneki değildir, çünkü o zaman $w0$'ın da öneki olurdu. Demek ki sonuç $p'$ için bir önek kodudur ve @eq:srcd-join yine geçerlidir. Demek ki $p$ için en küçük ortalama, $p'$ için en küçük ortalama ile $p'(y')$'nin toplamıdır. Tümevarımla, sonraki birleştirmeler $p'$ için bir en iyi kod verir. Demek ki bütün birleştirmeler birlikte $p$ için bir en iyi kod verir.

*Doldurma ile.* Olasılığı 0 olan $f \ge 1$ harf eklenmiş olsun. Daha büyük alfabe için bir kod, $\mathcal{X}$ için aynı ortalamalı bir kod verir. Demek ki $\mathcal{X}$ için en iyi ortalama $L_0$, en çok daha büyük alfabe için en iyi ortalama kadardır. Daha küçük olmadığını göstermeliyiz. $\mathcal{X}$ için en büyük uzunluğu $l$ olan bir en iyi önek kodu alın. Kraft toplamı 1 olsaydı $\sum_x D^{l - \ell_x} = D^l$ olurdu. $D$'nin bütün kuvvetleri $\equiv 1 \pmod{D - 1}$'dir, bu yüzden $m \equiv 1$ olur ve hiçbir harf eklenmezdi. Demek ki toplam 1'den küçüktür ve o zaman en çok $1 - D^{-l}$'dir. Eklenen her harfe $l + f$ uzunluğunu verin. Bu, $f D^{-l-f} \le D^{-l}$ kadar ekler, çünkü $f \le D^f$'dir. @thm:srcd-kraft gereğince bütün bu uzunluklara sahip bir önek kodu vardır ve ortalaması $L_0$'dır.
:::

@eq:srcd-join eşitliğini bütün birleştirmeler üzerinden toplarsak $L$'nin bütün yeni harflerin olasılıklarının toplamı olduğunu buluruz. @thm:srcd-entropy-bound ile birlikte, en az iki harf varsa ve bütün olasılıklar pozitifse en iyi ortalama $H_D(X) \le L < H_D(X) + 1$ eşitsizliklerini sağlar.

## Kayıp ne kadar büyüktür?

$L - H < 1$ sınırı çoğu dağılım için fazlasıyla temkinlidir. En büyük olasılık küçükse kayıp küçüktür. Robert Gallager iki basamak için, $p_1$ en olası harfin olasılığı olmak üzere,
$$ L - H \le p_1 + \log \frac{2 \log e}{e} , \qquad \log \frac{2 \log e}{e} = 0.0861 , $$ {#eq:srcd-gallager}
eşitsizliğini ispatladı [@gallager1978]. Bunu burada ispatlamıyoruz. @ex:srcd-ten içindeki on harf için sınır 0.326, gerçek kayıp $3.05 - 3.015 = 0.035$'tir.

Sınır, Huffman kodunun nerede zayıf olduğunu gösterir: bir harfin olasılığı 1'e yakınken. Beyaz ve siyah noktalı bir resim ya da uzun tekrarları olan bir dosya bu türdendir. O zaman kod, neredeyse hiç bilgi taşımayan bir harfe koca bir bit harcar. @ex:srcd-blocks içindeki gibi bloklar yardımcı olur, ama blokların alfabesi hızlı büyür. Zayıf bir nokta daha, dağılımın değişmesidir. Olasılıklar önceki harflere bağlıysa her geçmiş için yeni bir ağaca ihtiyacımız vardır. Aritmetik kodlarda bu iki sorun da yoktur.

::: check chk:srcd-huffman
1. 0.5, 0.2, 0.2, 0.1 olasılıkları için Huffman kodunu bulun ve $L$'yi iki yolla hesaplayın.
2. $m = 10$ ve $D = 4$ için olasılığı 0 olan kaç harf eklenmelidir? Kaç birleştirme vardır?
3. $D = 2$ ile Huffman algoritmasından gelen bir kodun Kraft toplamı 1'in altında olabilir mi?
:::
