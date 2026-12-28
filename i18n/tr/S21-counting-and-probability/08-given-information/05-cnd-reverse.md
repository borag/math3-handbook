---
title: "Koşulu ters çevirmek"
source: content/S21-counting-and-probability/08-given-information/05-cnd-reverse.md
source_hash: "11dd161c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir haberde şöyle denildiğini düşünün: trafik kazalarının çoğu evin yakınında olur. Bu, evin yakınındaki yolların en tehlikeli yollar olduğu anlamına mı gelir? Hiç de değil. Sürüşlerin çoğu evin yakınında yapılır, bu yüzden kazaların çoğu da orada olur. Haber $P(\text{evin yakını} \mid \text{kaza})$ değerini verir. Bir yolun riskini bilmek isteyen bir sürücünün ise $P(\text{kaza} \mid \text{evin yakını})$ değerine ihtiyacı vardır. Bunlar farklı sayılardır. Bu kısım, ikisinin birbirinden ne kadar uzak olabileceğini ve birinden ötekinin nasıl bulunacağını gösteriyor.

## İki farklı soru

Bu türden birkaç çiftle daha önce karşılaştık:

- İki zar için $P(\text{iki zar aynı} \mid \text{toplam } 8) = \frac{1}{5}$ ama $P(\text{toplam } 8 \mid \text{iki zar aynı}) = \frac{1}{6}$, çünkü iki zarın aynı geldiği 6 çıktıdan yalnızca birinin toplamı 8'dir.
- Tek bir kart için $P(\text{papaz} \mid \text{resimli kart}) = \frac{1}{3}$ ama $P(\text{resimli kart} \mid \text{papaz}) = 1$.
- @ex:cnd-revision içinde $P(\text{geçti} \mid \text{kurs}) = 0.9$ ama $P(\text{kurs} \mid \text{geçti}) = \frac{72}{120} = 0.6$.

İki koşullu olasılığın da payı aynıdır: $P(A \cap B)$. Paydaları farklıdır: $P(A \mid B)$ için $P(B)$, $P(B \mid A)$ için $P(A)$. @fig:cnd-reverse nedenini gösteriyor. Kesişim, küçük bir olayın büyük bölümü ama büyük bir olayın küçük bir parçası olabilir.

::: figure fig:cnd-reverse {fig=s21-cnd-reverse width=0.6}
Küçük bir $A$ olayı ve büyük bir $B$ olayı. $A$'nın çoğu $B$'nin içindedir, bu yüzden $P(B \mid A)$ büyüktür. Aynı kesişim $B$'nin yalnızca küçük bir parçasıdır, bu yüzden $P(A \mid B)$ küçüktür.
:::

::: theorem thm:cnd-swap (Koşulu ters çevirmek)
$P(A) > 0$ ve $P(B) > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A). $$
Buna göre ancak ve ancak $P(A) = P(B)$ ya da $P(A \cap B) = 0$ ise $P(A \mid B) = P(B \mid A)$ olur.
:::

::: proof
Çarpma kuralına göre iki taraf da $P(A \cap B)$ değerine eşittir. Şimdi $P(A \mid B) = P(B \mid A) = c$ olsun. $c > 0$ ise $c \cdot P(B) = c \cdot P(A)$ denklemi $P(B) = P(A)$ verir. $c = 0$ ise $P(A \cap B) = c \cdot P(B) = 0$ olur. Tersine, $P(A) = P(B)$ ise $\frac{P(A \cap B)}{P(B)}$ ve $\frac{P(A \cap B)}{P(A)}$ bölümleri eşittir; $P(A \cap B) = 0$ ise ikisi de 0'dır.
:::

Teorem, ikinci koşullu olasılığı birincisinden verir:
$$ P(B \mid A) = \frac{P(A \mid B) \cdot P(B)}{P(A)}. $$
$P(A)$ ve $P(B)$ olasılıklarına da ihtiyacımız var. Onlar olmadan ters çevirme mümkün değildir.

::: example ex:cnd-which-bag (Hangi torba?)
@ex:cnd-two-bags içinde kırmızı bir pul çekildi. Pulun birinci torbadan gelmiş olma olasılığı kaçtır?

$P(\text{kırmızı} \mid \text{torba } 1) = \frac{3}{4}$, $P(\text{torba } 1) = \frac{1}{3}$ değerlerini biliyoruz ve toplam olasılık kuralı $P(\text{kırmızı}) = \frac{17}{36}$ vermişti. Buna göre şunu buluruz:
$$ P(\text{torba } 1 \mid \text{kırmızı}) = \frac{\frac{3}{4} \cdot \frac{1}{3}}{\frac{17}{36}} = \frac{\frac{1}{4}}{\frac{17}{36}} = \frac{9}{17} \approx 0.53. $$
Birinci torba yalnızca $\frac{1}{3}$ olasılıkla seçilir ama kırmızı bir pul bu olasılığı $\frac{9}{17}$ değerine yükseltir, çünkü birinci torbada daha çok kırmızı pul vardır.
:::

Aynı adımlar cıvatalar için de soruyu cevaplar: bir cıvata kusurluysa 3. makineden gelmiş olma olasılığı nedir? 3. makineden geçen yolun olasılığı, “kusurlu” ile biten 0.029'un 0.010'udur, bu yüzden cevap $\frac{0.010}{0.029} \approx 0.34$ olur. 3. makine cıvataların yalnızca $\%20$'sini üretir ama kusurluların yaklaşık $\%34$'ünü üretir.

Bu sorular bir sonuçtan nedenine doğru gider: kırmızı bir puldan torbaya, kusurlu bir cıvatadan makineye. Bölüm 10 bu adımları tek bir formül olarak, yani Bayes kuralı olarak yazar ve onu en önemli durum için kullanır: bir tıbbi test.

::: pitfall pit:cnd-prosecutor (Nadir kan grubu)
Bir suç mahallinde bulunan kanın grubu, 1000 kişiden 1'inde vardır. Bir adamda bu grup vardır. Bir avukat şöyle diyor: “Masum bir adamda bu grubun bulunma olasılığı $\frac{1}{1000}$'dir. Öyleyse bu adamın masum olma olasılığı $\frac{1}{1000}$'dir.” İlk sayı $P(\text{bu grup} \mid \text{masum})$ değeridir. İkinci iddia ise $P(\text{masum} \mid \text{bu grup})$ hakkındadır. 200 000 kişilik bir şehirde yaklaşık 200 kişide bu grup vardır ve bunların en çok biri kanı bırakmıştır. Yani kan grubu tek başına zayıf bir kanıttır.
:::

::: check chk:cnd-reverse
1. Bir sınıfta 30 öğrencinin 12'si futbol oynuyor ve bu 12 öğrencinin 8'i erkek. Sınıfta 15 erkek var. $P(\text{erkek} \mid \text{futbol})$ ve $P(\text{futbol} \mid \text{erkek})$ değerlerini bulun.
2. $P(A) = 0.2$, $P(B) = 0.5$ ve $P(A \mid B) = 0.3$ olsun. $P(B \mid A)$ değerini bulun.
3. @ex:cnd-bolts içinde kusurlu bir cıvatanın 1. makineden gelme olasılığını bulun.
4. $P(\text{dört bacağı var} \mid \text{köpek})$ ile $P(\text{köpek} \mid \text{dört bacağı var})$ değerlerinin neden birbirinden çok uzak olduğunu sözle açıklayın.
:::
