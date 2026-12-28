---
title: "Çarpma kuralı"
source: content/S21-counting-and-probability/08-given-information/03-cnd-product.md
source_hash: "9b170fa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir desteden iki kart geri koymadan çekiliyor. İkisinin de as olma olasılığı nedir? İlk kartın as olma olasılığı $\frac{4}{52}$ olur. İlk kart as ise 51 kart kalır ve bunların 3'ü astır. Bu durumda ikinci kartın, ilk kartın as olduğu bilindiğinde, as olma olasılığı $\frac{3}{51}$ olur. Cevap $\frac{4}{52} \cdot \frac{3}{51} = \frac{1}{221}$ çarpımıdır. Bu kısım, böyle bir çarpımın neden doğru olduğunu gösterir.

## Kural

$P(B \mid A)$ tanımının iki tarafını $P(A)$ ile çarpın.

::: theorem thm:cnd-product (Çarpma kuralı)
$P(A) > 0$ olan $A$ ve $B$ olayları için şu eşitlik geçerlidir:
$$ P(A \cap B) = P(A) \cdot P(B \mid A). $$
:::

::: proof
Tanıma göre $P(B \mid A) = \frac{P(B \cap A)}{P(A)}$ ve $B \cap A = A \cap B$ olur. İki tarafı $P(A)$ ile çarpın.
:::

Bu, olasılığın **çarpma kuralı**dır. Deney aşamalar hâlinde gerçekleştiğinde işe yarar. O zaman $P(A)$ ilk aşamanın olasılığıdır, $P(B \mid A)$ ise ilk aşama bilindiğinde ikinci aşamanın olasılığıdır. Bu iki sayıyı görmek çoğu zaman kolaydır, “$A$ ve $B$” olasılığını görmek ise kolay değildir.

İki as örneğinde $A$ “ilk kart as”, $B$ ise “ikinci kart as” olayıdır. Cevabı, Bölüm 7'deki gibi sayarak kontrol edebiliriz. Eş olasılıklı $\binom{52}{2} = 1326$ kart ikilisi vardır ve bunların $\binom{4}{2} = 6$ tanesi iki astır. Böylece olasılık $\frac{6}{1326} = \frac{1}{221}$ olur, yani aynı sayı.

S13'teki @ex:tre-no-multiply örneğinde, 2 kırmızı ve 1 mavi pul olan bir torbadan geri koymadan iki pul çekilmişti. $\frac{2}{3} \cdot \frac{2}{3}$ çarpımı yanlıştı. Çarpma kuralı doğru çarpımı verir: bir kırmızı puldan sonra kalan 2 puldan 1'i kırmızıdır, bu yüzden $P(\text{iki kırmızı}) = \frac{2}{3} \cdot \frac{1}{2} = \frac{1}{3}$ olur.

## Ağaç şemaları

Ağaç şeması, çarpma kuralını çizer. İlk aşamanın her dalı kendi sonucunun olasılığını taşır. İkinci aşamanın her dalı bir koşullu olasılık taşır: sonucunun, ona götüren dal bilindiğinde olasılığı. Bir yolun olasılığı, dallarındaki sayıların çarpımıdır.

::: example ex:cnd-bag (Bir torbadan iki pul)
Bir torbada 5 kırmızı ve 3 mavi pul var. R kırmızı pulu, B mavi pulu gösterir. Geri koymadan ikisi çekiliyor. @fig:cnd-tree ağacı gösteriyor.

Bir kırmızı puldan sonra 4 kırmızı ve 3 mavi kalır, bu yüzden dallar $\frac{4}{7}$ ve $\frac{3}{7}$ taşır. Bir mavi puldan sonra 5 kırmızı ve 2 mavi kalır, bu yüzden dallar $\frac{5}{7}$ ve $\frac{2}{7}$ taşır. Dört yol şunu verir:
$$ P(\mathrm{RR}) = \frac{5}{8} \cdot \frac{4}{7} = \frac{20}{56}, \quad P(\mathrm{RB}) = \frac{5}{8} \cdot \frac{3}{7} = \frac{15}{56}, \quad P(\mathrm{BR}) = \frac{3}{8} \cdot \frac{5}{7} = \frac{15}{56}, \quad P(\mathrm{BB}) = \frac{3}{8} \cdot \frac{2}{7} = \frac{6}{56}. $$
Dört yol ayrıktır ve bütün durumları kapsar. Gerçekten de $20 + 15 + 15 + 6 = 56$ olur.
:::

::: figure fig:cnd-tree {fig=s21-cnd-tree width=0.75}
5 kırmızı ve 3 mavi puldan geri koymadan yapılan iki çekilişin ağacı. İkinci aşamanın dalları koşullu olasılıkları taşır: bir kırmızı puldan sonra kalan 7 pulun 4'ü kırmızıdır. Yaprakların çarpımları $\frac{20}{56}$, $\frac{15}{56}$, $\frac{15}{56}$ ve $\frac{6}{56}$'dır.
:::

Bazı sorular iki ya da daha fazla yol ister. “Her renkten bir pul” RB ya da BR olayıdır, bu yüzden olasılığı $\frac{15}{56} + \frac{15}{56} = \frac{30}{56} = \frac{15}{28}$ olur. “İkinci pul kırmızı” RR ya da BR olayıdır, bu yüzden olasılığı $\frac{20}{56} + \frac{15}{56} = \frac{35}{56} = \frac{5}{8}$ olur. Bu, ilk pulun kırmızı olma olasılığıyla aynıdır. @ex:eql-second-card, aynı sonucu bir destenin ikinci kartı için simetriyle bulmuştu.

## Üç ya da daha fazla olay

Kuralı iki kez kullanın. $P(A \cap B) > 0$ olan üç olay için şu eşitlik geçerlidir:
$$ P(A \cap B \cap C) = P(A \cap B) \cdot P(C \mid A \cap B) = P(A) \cdot P(B \mid A) \cdot P(C \mid A \cap B). $$
Her çarpanın koşulu, kendinden önceki bütün olaylardır. Aynısı her sayıda olay için geçerlidir ve @exr:cnd-chain bunu ispatlar.

::: example ex:cnd-hearts (Üç kupa)
Geri koymadan üç kart çekiliyor. Üçünün de kupa olma olasılığını bulun.

İlk kartın kupa olma olasılığı $\frac{13}{52}$ olur. Bu bilindiğinde kalan 51 kartın 12'si kupadır, iki kupa bilindiğinde ise kalan 50 kartın 11'i kupadır. Böylece şunu buluruz:
$$ P(\text{üç kupa}) = \frac{13}{52} \cdot \frac{12}{51} \cdot \frac{11}{50} = \frac{1716}{132\,600} = \frac{11}{850} \approx 0.013. $$
$\frac{\binom{13}{3}}{\binom{52}{3}} = \frac{286}{22\,100}$ sayımı da aynı sayıyı verir.
:::

@thm:eql-birthday ispatı da bu türden bir çarpımdır. İkinci kişinin doğum günü, birinciyle $\frac{364}{365}$ olasılıkla çakışmaz. Bu bilindiğinde üçüncü kişinin doğum günü ikisiyle de $\frac{363}{365}$ olasılıkla çakışmaz ve böyle devam eder. Bu koşullu olasılıkların çarpımı, bütün doğum günlerinin farklı olma olasılığıdır.

::: pitfall pit:cnd-same-factor (Her seferinde aynı çarpan)
Geri koymadan çekilişte çarpanlar aşamadan aşamaya değişir, çünkü torba ya da deste değişir. $\frac{13}{52} \cdot \frac{13}{52} \cdot \frac{13}{52}$ gibi bir çarpım, her kartın bir sonraki çekilişten önce geri konduğu geri koyarak çekilişin cevabıdır. Üç kupa için $0.013$ değil, $\frac{1}{64} \approx 0.016$ verir. Çarpmadan önce her aşamadan sonra neyin kaldığını sorun.
:::

::: check chk:cnd-product
1. Geri koymadan iki kart çekiliyor. İkisinin de kırmızı olma olasılığını bulun.
2. @ex:cnd-bag içinde iki pulun de aynı renkte olma olasılığını bulun.
3. Bir kutuda 10 ampul var ve bunların 2'si çalışmıyor. Geri koymadan üç ampul çıkarılıyor. Üçünün de çalışma olasılığını bulun.
4. $P(A) = 0.4$ ve $P(B \mid A) = 0.25$ olsun. $P(A \cap B)$ değerini bulun.
:::
