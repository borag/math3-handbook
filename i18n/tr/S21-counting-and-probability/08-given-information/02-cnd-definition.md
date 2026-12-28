---
title: "Koşullu olasılığın tanımı"
source: content/S21-counting-and-probability/08-given-information/02-cnd-definition.md
source_hash: "d61dd20c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{|A \cap B|}{|B|}$ kuralı, eş olasılıklı çıktılar ister. Payı ve paydayı $|\Omega|$ ile bölün:
$$ \frac{|A \cap B|}{|B|} = \frac{|A \cap B| / |\Omega|}{|B| / |\Omega|} = \frac{P(A \cap B)}{P(B)}. $$
Sağ taraf yalnızca olasılıkları kullanır. Bu yüzden çıktılar eş olasılıklı olmadığında bile her modelde anlam taşır. Bunu tanım olarak alırız.

## Tanım

::: definition def:cnd-conditional (Koşullu olasılık) {lean="none: the school form of ProbabilityTheory.cond, the measure restricted to B and scaled by the inverse of P(B)"}
$A$ ve $B$ olaylar olsun ve $P(B) > 0$ olsun. $B$ verildiğinde $A$ için **koşullu olasılık** şudur:
$$ P(A \mid B) = \frac{P(A \cap B)}{P(B)}. $$
$P(A \mid B)$ ifadesini “$B$ verildiğinde $A$'nın olasılığı” diye okuruz. $B$ olayı koşuldur.
:::

Düşey çizgi bir bölme işareti değildir. Soldaki sorduğumuz olayı, sağdaki bildiğimiz olaydan ayırır. Tanım $P(B) > 0$ ister. İmkânsız bir olayın gerçekleştiğini öğrenemeyiz.

Çıktılar eş olasılıklı olduğunda tanım, @sec:cnd-restrict içindeki sayımı geri verir: $P(A \mid B) = \frac{|A \cap B|}{|B|}$. Bir sıklık tablosunda bu, hücredeki sayının, koşulun satırındaki ya da sütunundaki sayıya bölünmesidir.

::: example ex:cnd-numbers (Üç olasılıktan)
İki olay için $P(A) = 0.5$, $P(B) = 0.4$ ve $P(A \cap B) = 0.1$ olsun. O zaman şunları buluruz:
$$ P(A \mid B) = \frac{0.1}{0.4} = 0.25, \qquad P(B \mid A) = \frac{0.1}{0.5} = 0.2. $$
“$B$ gerçekleşti” haberi, $A$'nın olasılığını 0.5'ten 0.25'e düşürür.
:::

::: example ex:cnd-loaded (Hileli bir zar)
@ex:eql-loaded içinde hileli bir zar, altıyı 0.25 olasılıkla, diğer her sayıyı 0.15 olasılıkla gösteriyordu. Sayının çift olduğunu öğreniyoruz. “Çift” olayının olasılığı $0.15 + 0.15 + 0.25 = 0.55$ olur, bu yüzden şunu buluruz:
$$ P(\text{altı} \mid \text{çift}) = \frac{P(\text{altı})}{P(\text{çift})} = \frac{0.25}{0.55} = \frac{5}{11} \approx 0.45. $$
Burada çıktıları sayamayız, çünkü eş olasılıklı değildir. Tanım yine de işe yarar. Hilesiz bir zar için cevap $\frac{1}{3}$ olurdu.
:::

## Koşullu olasılıklar kurallara uyar

$P(B) > 0$ olan bir $B$ olayını sabitleyin. Her $A$ olayı için artık bir $P(A \mid B)$ sayımız var. Bu sayılar, $\Omega$ yerine $B$ alınarak, Bölüm 7'nin kurallarına uyar.

::: theorem thm:cnd-rules ($B$ verildiğinde kurallar)
$P(B) > 0$ olsun. O zaman:

1. Her $A$ olayı için $0 \le P(A \mid B) \le 1$ ve $P(B \mid B) = 1$;
2. $A_1$ ve $A_2$ ayrık ise $P(A_1 \cup A_2 \mid B) = P(A_1 \mid B) + P(A_2 \mid B)$;
3. $P(A^{c} \mid B) = 1 - P(A \mid B)$.
:::

::: proof
(1) $A \cap B$ olayı $B$'nin bir alt kümesidir, bu yüzden $0 \le P(A \cap B) \le P(B)$ olur. $P(B)$'ye bölün. Ayrıca $P(B \mid B) = \frac{P(B)}{P(B)} = 1$.

(2) $A_1 \cap B$ ve $A_2 \cap B$ olayları ayrıktır ve birleşimleri $(A_1 \cup A_2) \cap B$'dir. Toplama kuralına göre şu eşitlik geçerlidir:
$$ P((A_1 \cup A_2) \cap B) = P(A_1 \cap B) + P(A_2 \cap B). $$
$P(B)$'ye bölün.

(3) $A$ ve $A^{c}$ olayları ayrıktır ve birleşimleri $\Omega$'dır. (2) gereğince $P(A \mid B) + P(A^{c} \mid B) = P(\Omega \mid B) = \frac{P(B)}{P(B)} = 1$.
:::

Demek ki haberden sonra olasılığın bütün kuralları geçerlidir, yeter ki her olasılığın koşulu aynı olsun. Örneğin @ex:cnd-revision içinde kursa katılan bir öğrencinin kalma olasılığı $1 - 0.9 = 0.1$ olur ve gerçekten de $\frac{8}{80} = 0.1$ olur.

::: example ex:cnd-two-sixes (Sayıların farklı olduğu bilindiğinde en az bir altı)
İki zar atılıyor ve zarların farklı sayılar gösterdiğini öğreniyoruz. En az bir altı gelme olasılığını bulun.

$B$ koşulunun $36 - 6 = 30$ çıktısı vardır. “Hiç altı yok” olayının $5 \cdot 5 = 25$ çıktısı vardır ve bunların 5'inde iki zar aynıdır, bu yüzden $|\text{hiç altı yok} \cap B| = 20$ olur. $B$ verildiğinde tümleyen kuralına göre şunu buluruz:
$$ P(\text{en az bir altı} \mid B) = 1 - \frac{20}{30} = \frac{1}{3}. $$
Haber olmadan olasılık $\frac{11}{36} \approx 0.31$'dir, yani $\frac{1}{3}$ değerinden biraz azdır.
:::

## Sözle ifade etmek

Koşullu olasılıktaki hataların çoğu dil hatasıdır. Aşağıdaki söz öbeklerinin her biri, çizgiden sonra gelen olayı, yani koşulu belirtir:

- “$B$ verildiğinde $A$'nın olasılığı”, “$B$ ise $A$'nın olasılığı”;
- “$B$ olanlar içinde aynı zamanda $A$ olanların oranı”;
- “$B$ yapanlardan kaçı $A$ yaptı?”.

@ex:cnd-revision içinde “kursa katılan öğrenciler içinde geçenlerin oranı” $P(\text{geçti} \mid \text{kurs}) = 0.9$'dur. “Kursa katılıp geçen öğrencilerin oranı” ise $P(\text{geçti} \cap \text{kurs}) = \frac{72}{200} = 0.36$'dır. Birincinin bütünü kursun 80 öğrencisidir. İkincinin bütünü 200 öğrencinin hepsidir.

::: pitfall pit:cnd-and-given (“$B$ bilindiğinde $A$” ile “$A$ ve $B$” aynı şey değildir)
$P(A \mid B)$ ve $P(A \cap B)$ farklı sayılardır. Birincisi $P(B)$'ye böler, bu yüzden ikincisinden az değildir: $P(A \cap B) = P(B) \cdot P(A \mid B) \le P(A \mid B)$. Hesaplamadan önce sorun: bütün nedir? Bütün $B$ grubuysa olasılık koşulludur. Bütün herkesse bu, kesişimin olasılığıdır.
:::

::: check chk:cnd-definition
1. İki olay için $P(A) = 0.6$, $P(B) = 0.5$ ve $P(A \cap B) = 0.2$ olsun. $P(A \mid B)$ ve $P(B \mid A)$ değerlerini bulun.
2. @ex:cnd-revision örneğini kullanarak $P(\text{kaldı} \mid \text{kursa gitmedi})$ ve $P(\text{kursa gitmedi} \mid \text{kaldı})$ değerlerini bulun.
3. Bir çark 1'i 0.5, 2'yi 0.2, 3'ü 0.2 ve 4'ü 0.1 olasılıkla gösteriyor. $P(1 \mid \text{tek})$ değerini bulun.
4. $P(B) = 0$ olduğunda $P(A \mid B)$ neden anlamsızdır?
:::
