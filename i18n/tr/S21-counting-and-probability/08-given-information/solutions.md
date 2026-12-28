---
title: Çözümler
source: content/S21-counting-and-probability/08-given-information/solutions.md
source_hash: "3daa0452"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnd-restrict
1. Yeni örnek uzay $\{3, 4, 5, 6\}$ kümesidir ve 4 ile 6 çifttir: $\frac{2}{4} = \frac{1}{2}$.
2. Haber TT, TY ve YT çıktılarını bırakır, bu yüzden olasılık $\frac{1}{3}$ olur.
3. Geçen 120 öğrenciden 72'si kursa gitti: $\frac{72}{120} = 0.6$.
4. Mavi zar 4, 5 ya da 6 göstermelidir: $\frac{3}{6} = \frac{1}{2}$.
:::

::: answer chk:cnd-definition
1. $P(A \mid B) = \frac{0.2}{0.5} = 0.4$ ve $P(B \mid A) = \frac{0.2}{0.6} = \frac{1}{3}$.
2. $P(\text{kaldı} \mid \text{kursa gitmedi}) = \frac{72}{120} = 0.6$ ve $P(\text{kursa gitmedi} \mid \text{kaldı}) = \frac{72}{80} = 0.9$.
3. $P(\text{tek}) = 0.5 + 0.2 = 0.7$, bu yüzden $P(1 \mid \text{tek}) = \frac{0.5}{0.7} = \frac{5}{7}$.
4. Tanım $P(B)$'ye böler ve 0'a bölemeyiz. Ayrıca olasılığı 0 olan bir olayın gerçekleştiği haberini de alamayız.
:::

::: answer chk:cnd-product
1. $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102} \approx 0.25$.
2. $P(\mathrm{RR}) + P(\mathrm{BB}) = \frac{20}{56} + \frac{6}{56} = \frac{13}{28}$.
3. $\frac{8}{10} \cdot \frac{7}{9} \cdot \frac{6}{8} = \frac{7}{15}$.
4. $0.4 \cdot 0.25 = 0.1$.
:::

::: answer chk:cnd-total
1. $0.6 \cdot 0.1 + 0.4 \cdot 0.3 = 0.06 + 0.12 = 0.18$.
2. $\frac{1}{2} \cdot \frac{1}{6} + \frac{1}{2} \cdot \frac{11}{36} = \frac{6 + 11}{72} = \frac{17}{72}$.
3. Birinci torbanın olasılığı şimdi $\frac{1}{2}$ olur: $\frac{1}{2} \cdot \frac{3}{4} + \frac{1}{2} \cdot \frac{1}{3} = \frac{13}{24}$.
4. $0.4 \cdot 0.75 + 0.6 \cdot 0.5 = 0.6$, yani sınıfın $\%60$'ı.
:::

::: answer chk:cnd-reverse
1. $P(\text{erkek} \mid \text{futbol}) = \frac{8}{12} = \frac{2}{3}$ ve $P(\text{futbol} \mid \text{erkek}) = \frac{8}{15}$.
2. $P(B \mid A) = \frac{0.3 \cdot 0.5}{0.2} = 0.75$.
3. $\frac{0.010}{0.029} \approx 0.34$.
4. Hemen her köpeğin dört bacağı vardır, bu yüzden birincisi 1'e yakındır. Dört bacaklı hayvanların çoğu köpek değildir, bu yüzden ikincisi küçüktür. İki kesrin payı aynıdır; paydaları köpeklerin sayısı ve dört bacaklı hayvanların sayısıdır.
:::

## Alıştırmalar

::: solution exr:cnd-die
Yeni örnek uzay $\{4, 5, 6\}$ kümesidir. (a) $\frac{2}{3}$. (b) $\frac{1}{3}$. Çift sayılar 2, 4 ve 6'dır ve bunlardan ikisi 3'ten büyüktür, bu yüzden son cevap da $\frac{2}{3}$ olur.
:::

::: solution exr:cnd-cards
(a) $\frac{13}{26} = \frac{1}{2}$. (b) 1. (c) Resimli kart olmayan 40 kart vardır ve bunlardan 4'ü astır: $\frac{1}{10}$. (d) As olmayan 48 kart vardır ve bunlardan 12'si resimli karttır: $\frac{1}{4}$.
:::

::: solution exr:cnd-numbers
$P(A \mid B) = \frac{0.3}{0.5} = 0.6$, $P(B \mid A) = \frac{0.3}{0.6} = 0.5$ ve $P(A^{c} \mid B) = 1 - 0.6 = 0.4$. Ayrıca $P(A \cap B^{c}) = 0.6 - 0.3 = 0.3$ ve $P(B^{c}) = 0.5$, bu yüzden $P(A \mid B^{c}) = 0.6$. $B$ hakkındaki haber $A$'nın olasılığını değiştirmez. Bölüm 9 böyle olaylara bağımsız der.
:::

::: solution exr:cnd-pets
| | Kız | Erkek | Toplam |
|---|---:|---:|---:|
| Evcil hayvan var | 8 | 4 | 12 |
| Evcil hayvan yok | 7 | 11 | 18 |
| Toplam | 15 | 15 | 30 |

$P(\text{evcil hayvan} \mid \text{kız}) = \frac{8}{15}$, $P(\text{kız} \mid \text{evcil hayvan}) = \frac{8}{12} = \frac{2}{3}$ ve $P(\text{evcil hayvan} \mid \text{erkek}) = \frac{4}{15}$.
:::

::: solution exr:cnd-two-cards
(a) $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102}$. (b) $\frac{13}{52} \cdot \frac{12}{51} = \frac{1}{17}$. (c) $\frac{26}{52} \cdot \frac{26}{51} = \frac{13}{51}$.
:::

::: solution exr:cnd-sum-ten
Kırmızı zar 6 gösterdiğine göre mavi zar 4 göstermelidir: $\frac{1}{6}$. Toplamı 10 olan sonuçlar $(4, 6)$, $(5, 5)$ ve $(6, 4)$ sonuçlarıdır ve bunlardan birinde kırmızı zar 6'dır: $\frac{1}{3}$.
:::

::: solution exr:cnd-firms
Ağacın dalları 0.7 ve 0.3'tür, sonra da 0.01 ve 0.04 olasılıklı “kusurlu” dalları gelir. Böylece $P(\text{kusurlu}) = 0.7 \cdot 0.01 + 0.3 \cdot 0.04 = 0.007 + 0.012 = 0.019$.
:::

::: solution exr:cnd-boys
(a) Haber EE, EK ve KE çıktılarını bırakır: $\frac{1}{3}$. (b) Önce büyük çocuk yazılırsa haber EE ve KE çıktılarını bırakır: $\frac{1}{2}$. (c) Haber EK, KE ve KK çıktılarını bırakır ve bunlardan ikisinde bir erkek, bir kız vardır: $\frac{2}{3}$.
:::

::: solution exr:cnd-hearts-again
Geri koyarak, $\left(\frac{1}{4}\right)^3 = \frac{1}{64}$. Geri koymadan, hiç kupa gelmeme olasılığı $\frac{39}{52} \cdot \frac{38}{51} \cdot \frac{37}{50} = \frac{703}{1700}$ olur, bu yüzden en az bir kupa gelme olasılığı $\frac{997}{1700} \approx 0.59$'dur.
:::

::: solution exr:cnd-blue
Hepsi mavi: $\frac{6}{10} \cdot \frac{5}{9} \cdot \frac{4}{8} = \frac{1}{6}$. Sayarak, $\frac{\binom{6}{3}}{\binom{10}{3}} = \frac{20}{120} = \frac{1}{6}$. Tam bir kırmızı, RBB, BRB ya da BBR yollarından biridir. Her yolun olasılığı $\frac{4 \cdot 6 \cdot 5}{10 \cdot 9 \cdot 8} = \frac{1}{6}$ olur, bu yüzden cevap $\frac{1}{2}$ olur. Sayarak, $\frac{4 \cdot \binom{6}{2}}{120} = \frac{60}{120}$.
:::

::: solution exr:cnd-firm-back
$P(\text{firma } 2 \mid \text{kusurlu}) = \frac{0.012}{0.019} = \frac{12}{19} \approx 0.63$. 2. firma ampullerin $\%30$'unu satar ama kusurluların yaklaşık $\%63$'ünü üretir, çünkü onun ampulleri arasında kusurlu oranı, 1. firmanınkinin 4 katıdır.
:::

::: solution exr:cnd-raise
$P(A \mid B) > P(A)$ demek $\frac{P(A \cap B)}{P(B)} > P(A)$ demektir, yani $P(A \cap B) > P(A) \cdot P(B)$. $P(A)$'ya bölün: $\frac{P(A \cap B)}{P(A)} > P(B)$, yani $P(B \mid A) > P(B)$. Sözle: $B$ haberi $A$'yı daha olası yapıyorsa, $A$ haberi de $B$'yi daha olası yapar.
:::

::: solution exr:cnd-subset
$A \subseteq B$ ise $A \cap B = A$ olur, bu yüzden $P(A \mid B) = \frac{P(A)}{P(B)}$ ve $P(B \mid A) = \frac{P(A)}{P(A)} = 1$. Zar için, $P(6 \mid \text{en az } 5) = \frac{1/6}{2/6} = \frac{1}{2}$.
:::

::: solution exr:cnd-product-even
Çarpım yalnızca iki tek sayı için tek sayıdır, bu 9 sonuçtur, yani çarpım 27 sonuçta çifttir. İki sayının da çift olduğu $3 \cdot 3 = 9$ sonuç vardır ve bunların hepsinin çarpımı çifttir. Cevap $\frac{9}{27} = \frac{1}{3}$ olur.
:::

::: hint exr:cnd-simpson
Her okulun genel geçme oranını, iki dersin oranlarının ağırlıklı ortalaması olarak yazın. Ağırlıklara bakın.
:::

::: solution exr:cnd-simpson
A okulunda geçme oranları $\%80$ ve $\%50$, B okulunda $\%85$ ve $\%60$ olur, bu yüzden B her derste daha iyidir. Genel olarak A $\frac{90}{120} = \%75$, B ise $\frac{77}{120} \approx \%64$ ile geçer. Bir okuldan rastgele bir öğrenci seçin. Toplam olasılık kuralına göre geçme oranı şudur:
$$ P(\text{temel}) \cdot P(\text{geçti} \mid \text{temel}) + P(\text{ileri}) \cdot P(\text{geçti} \mid \text{ileri}). $$
A okulunda ağırlıklar $\frac{100}{120}$ ve $\frac{20}{120}$'dir, bu yüzden öğrencilerinin çoğu kolay derstedir. B okulunda ağırlıklar $\frac{20}{120}$ ve $\frac{100}{120}$ olur, bu yüzden çoğu zor derstedir. B'nin genel oranı ileri ders oranına, yani $\%60$'a yakındır; A'nınki ise temel ders oranına, yani $\%80$'e yakındır. Genel oranların karşılaştırılması derslerin farklı karışımını gizler.
:::

::: hint exr:cnd-three-cards
Kartları saymayın. Altı yüzü sayın: üstteki yüz olma olasılığı her yüz için eşittir.
:::

::: solution exr:cnd-three-cards
Üç kartın altı yüzü vardır ve her yüzün üstte olma olasılığı eşittir. Üç yüz kırmızıdır: kırmızı kartın iki yüzü ve karışık kartın kırmızı yüzü. Üstte kırmızı yüz olduğuna göre bu üçü eş olasılıklıdır. Bunlardan ikisinde alttaki yüz de kırmızıdır. Bu yüzden olasılık $\frac{1}{2}$ değil, $\frac{2}{3}$ olur. Kırmızı kart 1 olasılıkla kırmızı gösterir, karışık kart ise yalnızca $\frac{1}{2}$ olasılıkla, bu yüzden kırmızı bir yüz kırmızı kartı daha olası yapar.
:::

::: hint exr:cnd-urn
İlk pulun rengine göre ayırın ve toplam olasılık kuralını kullanın. İlk çekiliş kırmızı olduktan sonra torbada $r + b + c$ puldan $r + c$ tanesi kırmızıdır.
:::

::: solution exr:cnd-urn
Toplam olasılık kuralına göre şunu buluruz:
$$ P(\text{ikinci kırmızı}) = \frac{r}{r + b} \cdot \frac{r + c}{r + b + c} + \frac{b}{r + b} \cdot \frac{r}{r + b + c} = \frac{r(r + c + b)}{(r + b)(r + b + c)} = \frac{r}{r + b}. $$
$c = 0$ için pul yalnızca geri konur, $c = -1$ için dışarıda kalır; bu da geri koymadan çekiliştir. Bu yüzden sonuç @ex:cnd-bag örneğini de kapsar.
:::

::: hint exr:cnd-chain
$n$'den $n + 1$'e geçiş için çarpma kuralını $A_1 \cap \dots \cap A_n$ ve $A_{n + 1}$ olaylarına uygulayın.
:::

::: solution exr:cnd-chain
$n = 1$ için kural $P(A_1) = P(A_1)$ der. Kuralın $n$ olay için geçerli olduğunu varsayın ve $P(C) > 0$ olan $C = A_1 \cap \dots \cap A_n$ olsun. Daha kısa her $A_1 \cap \dots \cap A_k$ kesişimi $C$'yi içerir, bu yüzden olasılığı da pozitiftir ve bütün koşullu olasılıklar tanımlıdır. Çarpma kuralına göre $P(C \cap A_{n+1}) = P(C) \cdot P(A_{n+1} \mid C)$ olur. $n$ olay için kurala göre $P(C)$ ilk $n$ çarpanın çarpımıdır. Böylece kural $n + 1$ olay için de geçerlidir.

$A_i$ “$i$ numaralı kart as değil” olayı olsun. O zaman şunu buluruz:
$$ P(\text{ilk beşte as yok}) = \frac{48}{52} \cdot \frac{47}{51} \cdot \frac{46}{50} \cdot \frac{45}{49} \cdot \frac{44}{48} = \frac{35\,673}{54\,145} \approx 0.659. $$
Sayarak, $\frac{\binom{48}{5}}{\binom{52}{5}} = \frac{1\,712\,304}{2\,598\,960}$, aynı sayıdır. Bölüm 7 tümleyeni, yani en az bir as gelmesini yaklaşık 0.341 bulmuştu.
:::
