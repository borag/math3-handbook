---
title: Çözümler
source: content/S21-counting-and-probability/09-independent-events/solutions.md
source_hash: "336d6998"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:idp-definition
1. “Çift” olayı $\{2, 4, 6\}$, “en az 5” olayı $\{5, 6\}$ kümesidir. Kesişim $\{6\}$ kümesinin olasılığı $\frac{1}{6} = \frac{1}{2} \cdot \frac{1}{3}$ olur. Olaylar bağımsızdır.
2. “Papaz” ve “siyah”: $\frac{2}{52} = \frac{1}{26} = \frac{1}{13} \cdot \frac{1}{2}$, olaylar bağımsızdır. “Papaz” ve “resimli kart”: her papaz bir resimli karttır, bu yüzden kesişimin olasılığı $\frac{4}{52} = \frac{1}{13}$ olur, ama $\frac{1}{13} \cdot \frac{12}{52} = \frac{3}{169}$ eder. Olaylar bağımlıdır.
3. $P(A \cap B) = 0.18$, $P(A \cup B) = 0.3 + 0.6 - 0.18 = 0.72$ ve $P(A \cap B^{c}) = 0.3 \cdot 0.4 = 0.12$.
4. $P(\text{ikisi de}) = \frac{2}{25} = 0.08$, ama $\frac{10}{25} \cdot \frac{10}{25} = 0.16$. Olaylar bağımlıdır.
:::

::: answer chk:idp-disjoint
1. Ayrık olaylar: $0.3 + 0.4 = 0.7$. Bağımsız olaylar: $0.3 + 0.4 - 0.12 = 0.58$.
2. Hayır. Olaylar ayrıktır ve her birinin olasılığı $\frac{1}{4}$ olur. Bu yüzden $P(\text{kupa} \cap \text{maça}) = 0$ olur, ama çarpım $\frac{1}{16}$ olur.
3. Hayır. Bağımsızlarsa $P(A \cap B) = 0.42 > 0$ olur, yani birlikte gerçekleşebilirler. Ayrıca ayrık olsalardı $P(A \cup B)$ değeri $0.6 + 0.7 = 1.3 > 1$ olurdu.
:::

::: answer chk:idp-repeat
1. $1 - \left(\frac{1}{2}\right)^6 = \frac{63}{64}$.
2. Hepsi çift: $\left(\frac{1}{2}\right)^3 = \frac{1}{8}$. Tam olarak bir altı: üç yol vardır, her birinin olasılığı $\frac{1}{6} \cdot \left(\frac{5}{6}\right)^2$ olur, yani $3 \cdot \frac{25}{216} = \frac{75}{216} = \frac{25}{72}$.
3. Hayır. @ex:idp-pairwise örneği, ikişer ikişer bağımsız olduğu hâlde karşılıklı bağımsız olmayan üç olay gösterir.
:::

::: answer chk:idp-systems
1. $0.95^4 \approx 0.815$.
2. $1 - 0.3 \cdot 0.4 = 0.88$.
3. $0.5^n \le 0.01$ olmalı. $0.5^6 = \frac{1}{64} \approx 0.016$ ve $0.5^7 = \frac{1}{128} \approx 0.0078$ olduğundan 7 parça gerekir.
:::

## Alıştırmalar

::: solution exr:idp-test-die
(a) “Çift” $\cap$ “asal” $= \{2\}$ kümesinin olasılığı $\frac{1}{6}$ olur, ama $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$ eder: bağımlı. (b) $\{1, 3, 5\} \cap \{3, 4, 5, 6\} = \{3, 5\}$ kümesinin olasılığı $\frac{1}{3} = \frac{1}{2} \cdot \frac{2}{3}$ olur: bağımsız. (c) $\{3, 6\} \cap \{1, 2, 3, 4\} = \{3\}$ kümesinin olasılığı $\frac{1}{6}$ olur, ama $\frac{1}{3} \cdot \frac{2}{3} = \frac{2}{9}$ eder: bağımlı.
:::

::: solution exr:idp-cards
(a) $\frac{1}{52} = \frac{1}{13} \cdot \frac{1}{4}$: bağımsız. (b) Kupalarda 3 resimli kart vardır: $\frac{3}{52} = \frac{12}{52} \cdot \frac{1}{4}$, bağımsız. (c) Her maça siyahtır, bu yüzden $P(\text{maça} \cap \text{siyah}) = \frac{1}{4}$ olur, ama $\frac{1}{4} \cdot \frac{1}{2} = \frac{1}{8}$ eder: bağımlı.
:::

::: solution exr:idp-numbers
$P(A \cap B) = 0.2$, $P(A \cup B) = 0.4 + 0.5 - 0.2 = 0.7$, @thm:idp-complement gereğince $P(A^{c} \cap B) = 0.6 \cdot 0.5 = 0.3$ ve @thm:idp-news gereğince $P(A \mid B) = P(A) = 0.4$.
:::

::: solution exr:idp-check-table
Gruplar şöyledir: ikisi de 12, yalnız çalgı 28, yalnız spor 18, hiçbiri 42. O hâlde $P(\text{ikisi de}) = 0.12 = 0.4 \cdot 0.3$ olur, yani olaylar bağımsızdır. Ayrıca $P(\text{spor} \mid \text{çalgı}) = \frac{12}{40} = 0.3$ ve $P(\text{spor} \mid \text{çalgı çalmıyor}) = \frac{18}{60} = 0.3$. İkisi de $P(\text{spor})$ değerine eşittir, @thm:idp-news de bunu söyler.
:::

::: solution exr:idp-three-coins
(a) $\left(\frac{1}{2}\right)^3 = \frac{1}{8}$. (b) $1 - \frac{1}{8} = \frac{7}{8}$. (c) TTY, TYT ve YTT çıktılarının her birinin olasılığı $\frac{1}{8}$'dir, bu yüzden cevap $\frac{3}{8}$ olur.
:::

::: solution exr:idp-exclusive-or
(a) $0.4 + 0.3 = 0.7$. (b) $0.4 + 0.3 - 0.12 = 0.58$. Birincisi daha büyüktür. Olasılıkları pozitif olan bağımsız olaylar kesişir ve kesişim iki kez değil, bir kez sayılır.
:::

::: solution exr:idp-series
$0.98^{20} \approx 0.668$, yani dizi yaklaşık üç seferde bir bozulur. Daha iyi lambalarla $0.999^{20} \approx 0.980$ olur.
:::

::: solution exr:idp-de-mere
(a) $\left(\frac{5}{6}\right)^n < \frac{1}{2}$ olmalı. $\left(\frac{5}{6}\right)^3 \approx 0.579$ ve $\left(\frac{5}{6}\right)^4 \approx 0.482$ olduğundan cevap 4'tür. (b) $\left(\frac{35}{36}\right)^n < \frac{1}{2}$ olmalı. $\left(\frac{35}{36}\right)^{24} \approx 0.509$ ve $\left(\frac{35}{36}\right)^{25} \approx 0.494$ olduğundan cevap 25'tir.
:::

::: solution exr:idp-complement-proof
$P(A^{c} \cap B^{c}) = 1 - P(A \cup B) = 1 - P(A) - P(B) + P(A) P(B) = (1 - P(A))(1 - P(B)) = P(A^{c}) \cdot P(B^{c})$.
:::

::: solution exr:idp-pairwise
Her olayın olasılığı $\frac{2}{4} = \frac{1}{2}$'dir. Her ikili yalnızca $\{1\}$ kümesinde kesişir, bu yüzden her ikili için $P = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2}$ olur. Ama $A \cap B \cap C = \{1\}$ kümesinin olasılığı $\frac{1}{8}$ değil, $\frac{1}{4}$ olur. Demek ki üç olay karşılıklı bağımsız değildir.
:::

::: solution exr:idp-trivial
$A \cap A = A$ olduğundan sınama $P(A) = P(A)^2$ eşitliğine döner, yani $P(A)(1 - P(A)) = 0$ olmalıdır. Bu eşitlik ancak ve ancak $P(A) = 0$ ya da $P(A) = 1$ ise sağlanır.
:::

::: solution exr:idp-exam
Her cevap $\frac{3}{4}$ olasılıkla yanlıştır. (a) $\left(\frac{3}{4}\right)^{10} \approx 0.056$. (b) $\left(\frac{1}{4}\right)^{10} = \frac{1}{1\,048\,576} \approx 0.000\,000\,95$. (c) @thm:idp-at-least-one gereğince $1 - 0.056 = 0.944$.
:::

::: solution exr:idp-parallel
$n$ sensörün hiçbiri yangını algılamazsa sistem de algılamaz; bunun olasılığı $0.2^n$'dir. $0.2^n \le 0.001$ olmalı. $0.2^4 = 0.0016$ ve $0.2^5 = 0.00032$ olduğundan 5 sensör gerekir.
:::

::: solution exr:idp-dice-sum
$N_s$, toplamı $s$ olan çıktıların sayısı olsun ve $A$ kırmızı zarın 6 gelmesi olsun, $P(A) = \frac{1}{6}$. $s \le 6$ ise $A$ ve “toplam $s$” birlikte gerçekleşemez ve $P(\text{toplam } s) > 0$ olur, bu yüzden @thm:idp-disjoint gereğince bağımlıdırlar. $7 \le s \le 12$ ise kesişim tek çıktıdır: $(6, s - 6)$. Bağımsızlık $\frac{1}{36} = \frac{1}{6} \cdot \frac{N_s}{36}$ demektir, yani $N_s = 6$. Yalnızca $s = 7$ için 6 çıktı vardır. Demek ki tek toplam 7'dir.
:::

::: hint exr:idp-system
Önce her bloğun olasılığını bulun: iki parçalı bir zincir ya da paralel bir parça çifti.
:::

::: solution exr:idp-system
Sistem 1: her zincir $0.9^2 = 0.81$ olasılıkla çalışır, bu yüzden sistem $1 - 0.19^2 = 1 - 0.0361 = 0.9639$ olasılıkla çalışır. Sistem 2: her çift $1 - 0.1^2 = 0.99$ olasılıkla çalışır, bu yüzden sistem $0.99^2 = 0.9801$ olasılıkla çalışır. Sistem 2 daha güvenilirdir: yedekleri tek tek parçalar düzeyindedir.
:::

::: hint exr:idp-first-six
Cevaba $a$ deyin. İlk turda iki oyuncu da altı atmazsa oyun yeniden başlar ve ilk atış yine Ayşe'dedir.
:::

::: solution exr:idp-first-six
Ayşe ilk atışta $\frac{1}{6}$ olasılıkla kazanır. İlk turda ikisi de $\frac{5}{6} \cdot \frac{5}{6} = \frac{25}{36}$ olasılıkla kaçırır ve bağımsızlık gereğince oyun başlangıçtaki gibi olur. Böylece şu denklem çıkar:
$$ a = \frac{1}{6} + \frac{25}{36} a, \quad \text{yani} \quad \frac{11}{36} a = \frac{6}{36}, \quad a = \frac{6}{11} \approx 0.545. $$
İlk atışı yaptığı için Ayşe'nin avantajı vardır.
:::

::: hint exr:idp-best-of-five
A takımının galibiyetlerini oyun sayısına göre ayırın. Maçın son oyununu her zaman A kazanır.
:::

::: solution exr:idp-best-of-five
$p = 0.6$ ve $q = 0.4$ olsun. 3 oyunda: $p^3 = 0.216$. 4 oyunda: A ilk üç oyunun ikisini, sonra dördüncüyü kazanır, 3 yol vardır, yani $3 p^3 q = 0.2592$. 5 oyunda: A ilk dört oyunun ikisini, sonra beşincisini kazanır. Dört oyun arasından iki galibiyeti seçmenin 6 yolu vardır, yani $6 p^3 q^2 = 0.20736$. Toplam $0.216 + 0.2592 + 0.20736 = 0.68256$ olur. Maç, daha iyi takımı tek bir oyundan daha çok kayırır.
:::

::: hint exr:idp-mutual-n
\(a) için, içinde $A_1^{c}$ bulunan bir olay grubu alın ve gruptaki diğerlerinin kesişimine $B$ deyin. Sonra $P(A_1^{c} \cap B) = P(B) - P(A_1 \cap B)$ eşitliğini kullanın. (b) için (a)'yı her seferinde bir olaya uygulayın.
:::

::: solution exr:idp-mutual-n
(a) $A_1^{c}$ içermeyen gruplar çarpım kuralını zaten sağlar. $k \ge 1$ olmak üzere bir $A_1^{c}, A_{i_1}, \ldots, A_{i_k}$ grubu alın ve $B = A_{i_1} \cap \cdots \cap A_{i_k}$ olsun. Karşılıklı bağımsızlık gereğince $P(B) = P(A_{i_1}) \cdots P(A_{i_k})$ ve $P(A_1 \cap B) = P(A_1) P(B)$. Böylece şu eşitlik çıkar:
$$ P(A_1^{c} \cap B) = P(B) - P(A_1) P(B) = P(A_1^{c}) \cdot P(A_{i_1}) \cdots P(A_{i_k}). $$
(b) Olayların sırası önemli değildir, bu yüzden (a) herhangi bir olayı tümleyeniyle değiştirmemizi sağlar. Bunları tek tek değiştirin. (c) Ancak ve ancak tümleyenlerin hepsi gerçekleşirse olayların hiçbiri gerçekleşmez. (b) gereğince bunun olasılığı $(1 - P(A_1)) \cdots (1 - P(A_n))$ olur. Tümleyenini alın.
:::
