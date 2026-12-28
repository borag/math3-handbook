---
title: Yalnızca tek yöne giden bir nicelik
source: content/D11-olympiad-combinatorics/03-monovariants/01-mono-one-way.md
source_hash: "e6022556"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayıları satır ve sütunlardan oluşan bir tabloya yazın. Bir hamle, toplamı negatif olan bir satırı ya da toplamı negatif olan bir sütunu seçer ve içindeki her elemanın işaretini değiştirir. Toplamı negatif olan hiçbir satır ve sütun yoksa hamle yapılamaz ve süreç durur. Süreç her zaman durur mu?

@fig:mono-signs, 3 satırlı ve 4 sütunlu bir tabloyu gösteriyor. İlk satırın toplamı $-2$'dir. İşaretleri değiştirmek toplamı $2$ olan bir satır verir ve sonra ilk sütunun toplamı negatif olur. Bir hamle başka bir yerde yeni bir negatif toplam yaratabilir, bu yüzden hamlelerin bir gün biteceği açık değildir. Bu tabloda hamleler dört hamleden sonra biter.

::: figure fig:mono-signs {fig=d11-mono-signs}
Satır toplamları sağda, sütun toplamları altta olan bir tabloda işaret süreci. Solda: toplamı $-2$ olan başlangıç. Sağda: 1 ve 3 numaralı satırların ve 1 ve 3 numaralı sütunların işaretleri değiştirildikten sonraki son durum. Toplam 16'ya yükselmiştir ve hiçbir satırın ya da sütunun toplamı negatif değildir.
:::

## Toplamı izlemek

Bütün elemanların $T$ toplamına bakın. Bir hamle, toplamı $r < 0$ olan bir satırın işaretlerini değiştirir. O satırın elemanları hamleden önce $T$'ye $r$, hamleden sonra $-r$ ekler ve diğer elemanlar değişmez. Yani $T$, $-2r = 2 \lvert r \rvert$ kadar artar. Aynısı bir sütun için de geçerlidir. Her hamle $T$'yi yükseltir.

Toplam sonsuza kadar yükselemez. Bir hamle yalnızca işaretleri değiştirir, bu yüzden her elemanın mutlak değeri hiç değişmez. $A$, bütün elemanların mutlak değerlerinin toplamı olsun. O zaman $A$ bir değişmezdir ve her anda $T \le A$ olur. @fig:mono-signs içindeki tabloda $A = 22$'dir.

::: proposition prop:mono-signs (Bir tabloda işaretleri değiştirmek)
Tam sayılardan oluşan bir tabloyla başlayın ve bir hamle, toplamı negatif olan bir satırın ya da sütunun işaretlerini değiştirsin. O zaman her hamle dizisi en çok $(A - T_0)/2$ hamleden sonra durur. Burada $T_0$ başlangıçtaki toplam, $A$ ise elemanların mutlak değerlerinin toplamıdır. Süreç durduğunda her satırın ve her sütunun toplamı en az 0'dır.
:::

::: proof
Elemanlar tam sayıdır, bu yüzden negatif bir satır ya da sütun toplamı en çok $-1$'dir ve her hamle $T$'yi en az 2 yükseltir. $m$ hamleden sonra $T \ge T_0 + 2m$ olur. $T \le A$ olduğundan $T_0 + 2m \le A$ buluruz, yani $m \le (A - T_0)/2$. Süreç, hamle yapılamadığında, yani toplamı negatif olan hiçbir satır ya da sütun kalmadığında durur.
:::

::: lean prop:mono-signs
:::

@fig:mono-signs içindeki tablo için sınır $(22 + 2)/2 = 12$ hamledir ve süreç 4 hamle sürer. Bir monovaryanttan gelen sınır çoğu zaman gerçeğin çok uzağındadır ama yine de bir sınırdır.

Önerme “süreç durur” demekten fazlasını söyler. Tablolar hakkında bir olguyu ispatlar: tam sayılardan oluşan herhangi bir tablonun işaretleri, satır satır ve sütun sütun, bütün satır toplamları ve bütün sütun toplamları en az 0 olacak biçimde değiştirilebilir. Böyle bir durumun var olduğunu, bir sürecin ona ulaştığını göstererek ispatladık. @exr:mono-signs-real aynısını gerçek sayılardan oluşan bir tablo için yapar.

## Tanım

$T$ toplamı bir değişmez değildi, çünkü her hamle onu değiştiriyordu. Ama yalnızca tek yönde değişiyordu. Bu tür niceliklere bir ad veriyoruz.

::: definition def:mono-monovariant (Monovaryant)
$f$, bir sürecin durumlarından gerçek sayılara giden bir fonksiyon olsun. Her hamle $f$'yi aynı yönde değiştiriyorsa, yani ya bir $s$ durumundan bir $t$ durumuna giden her hamle için $f(t) \le f(s)$ ya da her hamle için $f(t) \ge f(s)$ oluyorsa, $f$'ye bir **monovaryant** (monovariant) denir. Eşitsizlik her hamle için kesinse monovaryanta kesin denir.
:::

::: lean def:mono-monovariant
:::

@def:ivt-state-graph dilinde, kesin bir monovaryant [[state-graph|durum çizgesinin]] her ayrıtı boyunca düşer ya da yükselir. Düşüyorsa, yükselmesi için $f$ yerine $-f$ alın; bu yüzden hangi yönü seçtiğimiz önemli değildir. Her hamle için $f(t) \le f(s)$ ise $f$ düşer, $f(t) < f(s)$ ise kesin olarak düşer deriz.

Bir [[process-invariant|değişmez]], aynı anda iki türden de bir monovaryanttır. Tabloda $A$ bir değişmezdi ve $T$ kesin bir monovaryanttı, ispat da ikisine birden ihtiyaç duydu: $T$ her hamlede yükselir ve $A$ onun sonsuza kadar yükselmesini engeller. Bu örüntü tekrar tekrar karşımıza çıkar. Bir monovaryant tek yönde ilerler ve başka bir şey ona bir taban ya da tavan sağlar.

## Bir monovaryant neler yapabilir

Kesin bir monovaryantın taban gerektirmeyen ilk bir kullanımı vardır: kesin monovaryantı olan bir süreç, terk ettiği bir duruma asla geri dönmez. $s_0, s_1, \dots, s_m$ durumları birbirini izliyorsa ve $f$ kesin olarak düşüyorsa, $f(s_0) > f(s_1) > \dots > f(s_m)$ olur, yani durumların hepsi farklıdır. Durum çizgesinin yönlü bir döngüsü yoktur.

Sürecin sonlu sayıda durumu varsa bu, onun durması için yeter: sonlu bir kümeden alınmış farklı durumların dizisi sonludur. @fig:mono-signs içindeki tablonun sonlu sayıda durumu vardır, çünkü 12 elemanının her biri mutlak değerini korur ve yalnızca işaretini değiştirebilir. Bu yüzden $T$ hakkında başka hiçbir şey bilmesek de süreç $2^{12}$'den az hamlede durur. @prop:mono-signs içindeki sınır çok daha iyidir ama bu argüman gerçek sayılardan oluşan bir tablo için de işler.

Bölüm 2 zaten bir monovaryant kullanmıştı. USAMO 2015 taş problemi olan @ex:ivt-stones içinde, her taş hamlesinde $\lvert D \rvert$ toplamı en az 2 düştü ve bu, hamlelerin hedef yığına ulaştığını ispatladı.

Bölümün geri kalanı monovaryantları dört biçimde kullanır. Kısım 2, sonsuz sayıda durumu olan bir sürecin durmasını sağlar. Kısım 3, monovaryantın orada yanlış değeri olduğu için bir duruma ulaşılamayacağını gösterir. Kısım 5 adımları sınırlar ve sayar, Kısım 6 ise sürecin nerede bittiğini bulur.

::: check chk:mono-one-way
1. İşaret sürecini satırları $-1, 2$ ve $3, -5$ olan tabloda çalıştırın. Toplamı negatif olan bir satır varsa onu, yoksa bir sütunu seçin. Her hamleden sonra toplamı yazın.
2. Pozitif tam sayılardan oluşan bir tahtada bir hamle $a$ ve $b$ sayılarını siler ve $a + b$ yazar. Bir değişmez ve bir kesin monovaryant söyleyin.
3. Kesin bir monovaryantın, en az bir hamlesi olan bir sürecin değişmezi olamayacağını açıklayın.
:::
