---
title: Alıştırmalar
source: content/P1-probability/02-conditional-probability/exercises.md
source_hash: "2eedf42c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cp-urn-draws {level=1}
Bir torbada 4 kırmızı ve 6 mavi top var. Geri koymadan, birbiri ardına iki top çekiyorsunuz.

1. İlk top kırmızı iken ikinci topun kırmızı olma olasılığını bulun.
2. İki topun da kırmızı olma olasılığını bulun.
3. İkinci topun kırmızı olma olasılığını bulun. İlk topun rengiyle toplam olasılık kuralını kullanın.
4. İkinci top kırmızı iken ilk topun kırmızı olma olasılığını bulun. Bunu 1. maddedeki cevabınızla karşılaştırın.
:::

::: exercise exr:cp-cards-given {level=1}
4 as içeren, karıştırılmış 52 kartlık bir desteden iki kart çekiyorsunuz.

1. En az biri as olduğuna göre, iki kartın da as olma olasılığını bulun.
2. İlk kart maça ası olduğuna göre, iki kartın da as olma olasılığını bulun.

İki cevabın neden eşit olmadığını sözle açıklayın. @ex:cp-two-children ile karşılaştırın.
:::

::: exercise exr:cp-dice-sum {level=1}
İki hilesiz zar atıyorsunuz. Toplam 8 iken en az bir zarın 6 gelme olasılığını bulun. Sonra en az bir zar 6 iken toplamın 8 olma olasılığını bulun.
:::

::: exercise exr:cp-independent-check {level=1}
$A$ ve $B$ olaylarının $\mathbb{P}(A) = 0.3$, $\mathbb{P}(B) = 0.5$ ve $\mathbb{P}(A \cup B) = 0.65$ olasılıkları var. $A$ ve $B$ bağımsız mıdır? $\mathbb{P}(A \mid B^c)$ değerini bulun.
:::

::: exercise exr:cp-disjoint-not-independent {level=1}
1. $A$ ve $B$, $\mathbb{P}(A) > 0$ ve $\mathbb{P}(B) > 0$ olan ayrık olaylar olsun. $A$ ve $B$'nin bağımsız olmadığını ispatlayın.
2. $A$, $\mathbb{P}(A) = 0$ ya da $\mathbb{P}(A) = 1$ olan bir olay olsun. $A$'nın her $B$ olayından bağımsız olduğunu ispatlayın.
:::

::: exercise exr:cp-test-bayes {level=2}
Nadir görülen bir hastalık 1000 kişiden 5'ini etkiliyor. Bir test, hastalığı olan kişilerin $\%98$'inde hastalığı buluyor ve hastalığı olmayan kişilerin $\%3$'ü için yanlış alarm veriyor.

1. Testi pozitif çıkan bir kişinin hastalığa sahip olma olasılığını bulun. Bu sayılar için @fig:cp-bayes-tree içindeki ağacı çizin.
2. Kişi aynı türden ikinci bir test yaptırıyor ve o da pozitif çıkıyor. Kişinin sağlık durumu verildiğinde iki sonucun bağımsız olduğunu varsayın. Kişinin şimdi hastalığa sahip olma olasılığını bulun.
3. İkinci cevabın, birinci cevabın yeni önsel olarak kullanıldığı 1. maddenin cevabı olmasının nedenini açıklayın.
:::

::: exercise exr:cp-gambler {level=2}
Bir kumarbaz hilesiz bir madenî paraya bakıyor. Para art arda dört kez tura geliyor ve kumarbaz şöyle diyor: “Art arda beş turanın olasılığı $1/32$'dir, bu yüzden bir sonraki atış $31/32$ olasılıkla yazı gelir.”

1. @sec:cp-coin-model içindeki modelde, ilk dört atış tura iken beşinci atışın yazı olma olasılığını bulun.
2. İlk beş atıştan en az birinin yazı olma olasılığını bulun.
3. Kumarbazın hangi soruyu cevapladığını ve hangi soruyu sorduğunu açıklayın.
:::

::: exercise exr:cp-alternate {level=2}
Ayşe ile Eren sırayla hilesiz bir zar atıyor. Ayşe 6 atarsa, Eren 5 ya da 6 atarsa kazanıyor. Kazanan ilk oyuncu oyunu bitiriyor. Atışlar bağımsızdır.

1. Önce Ayşe atıyor. Ayşe'nin kazanma olasılığını bulun. @ex:cp-taking-turns içindeki yöntemi kullanın.
2. Önce Eren atıyor. Ayşe'nin kazanma olasılığını bulun.
3. Oyunun 1 olasılıkla bittiğini ispatlayın.
:::

::: exercise exr:cp-three-cards {level=2}
Bir şapkada üç kart var. Bir kart iki yüzü de kırmızı, bir kart iki yüzü de beyaz, bir kart da bir yüzü kırmızı, öbür yüzü beyaz. Rastgele bir kart alıyor ve rastgele seçilen bir yüzüne bakıyorsunuz. Yüz kırmızı. Öbür yüzün de kırmızı olma olasılığını bulun. Çoğu kişi $1/2$ cevabını verir. Hatayı açıklayın.
:::

::: exercise exr:cp-birthdays {level=2}
Bir odada $n$ kişi var. Doğum günleri bağımsızdır ve her doğum günü 365 günden biridir, her biri $1/365$ olasılıkla.

1. @prop:cp-multiplication-rule önermesini kullanarak $n$ doğum gününün hepsinin farklı olma olasılığının şu çarpım olduğunu gösterin:
$$\prod_{k=1}^{n-1} \left(1 - \frac{k}{365}\right).$$
2. Aynı doğum gününe sahip iki kişinin bulunma olasılığının $1/2$'den büyük olduğu en küçük $n$ değerini bulun.
3. $1 - x \le e^{-x}$ eşitsizliğini kullanarak 1. maddedeki çarpımın en çok $e^{-n(n-1)/730}$ olduğunu gösterin.
:::

::: exercise exr:cp-bayes-lean {level=2 lean=true}
Mathlib'de `ProbabilityTheory.cond μ s`, $\mu$ ölçüsünün $s$ kümesine göre koşullanmış hâlidir ve `μ[t | s]` gösterimi, $s$ verildiğinde $t$'nin koşullu olasılığıdır. Bayes kuralını aşağıdaki biçimde ispatlayın. Asıl işi `ProbabilityTheory.cond_eq_inv_mul_cond_mul` teoremi yapar; önce ifadesini okuyun ve hangi kümenin hangisi olduğuna karar verin.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  sorry
```

İfadeyi, $A, A^c$ bölüntüsü için @thm:bayes ile karşılaştırın. Lean ifadesi @thm:bayes teoreminin hangi kısmını içermiyor?
:::

::: lean exr:cp-bayes-lean
:::

::: exercise exr:cp-secretary-sim {level=2 compute=true}
Bir yönetici, bir iş için $n$ adayla rastgele bir sırayla görüşüyor ve $n!$ sıranın hepsi eşit olasılıklı. Her görüşmeden sonra adayı hemen kabul etmeli ya da reddetmeli ve yalnızca adayın o ana kadar görülenler arasındaki sırasını görüyor. Şu kuralı uyguluyor: ilk $r$ adayı reddetmek, sonra kendinden önceki her adaydan daha iyi olan ilk adayı kabul etmek.

1. $n = 100$ ve verilen bir $r$ için kuralı simüle eden ve yöneticinin en iyi adayı kabul etme olasılığını kestiren bir program yazın. En az $10^5$ rastgele sıra kullanın.
2. Programı $r = 10, 20, \dots, 90$ için çalıştırın. Hangi $r$ en yüksek kestirimi veriyor?
3. Kestirimlerinizi @exr:cp-secretary içindeki kesin formülle karşılaştırın.
:::

::: exercise exr:cp-blocks {level=3}
$E_1, E_2, \dots$ karşılıklı bağımsız olaylar olsun. $I_1, I_2, \dots$ ikişerli ayrık, sonlu indis kümeleri olsun ve $F_k = \bigcap_{i \in I_k} E_i$ alın.

1. $F_1, F_2, \dots$ olaylarının karşılıklı bağımsız olduğunu ispatlayın.
2. Madde 1'i kullanarak @ex:cp-monkey içindeki akıl yürütmeyi tamamlayın. $E_i$ olarak “$i$ numaralı tuş vuruşu, MATH sözcüğünün kendi bloğundaki yerinde gereken harftir” olayını alın. $i$ numaralı tuş vuruşu, $k$ numaralı bloğun $i - 4(k - 1)$ numaralı yerindedir.
3. $I_k$ kümelerinden ikisi kesiştiğinde 1. maddenin geçersiz olabileceğini gösterin.
:::

::: exercise exr:cp-runs {level=3}
@sec:cp-coin-model içindeki gibi, hilesiz bir madenî parayı sonsuza kadar atın.

1. 1 olasılıkla art arda 10 turalık bir serinin sonsuz kez ortaya çıktığını ispatlayın. @exr:cp-blocks alıştırmasını ve Borel ile Cantelli'nin ikinci lemmasını kullanın.
2. $B_n$, $2^n + 1$ ile $2^n + n$ arasındaki atışların hepsinin tura olması olayı olsun. 1 olasılıkla $B_n$ olaylarından yalnızca sonlu sayıda olayın gerçekleştiğini ispatlayın.
3. $n \ge 2$ için $C_n$, $n^2 + 1$ ile $n^2 + \lfloor \log_2 n \rfloor$ arasındaki atışların hepsinin tura olması olayı olsun. $C_n$ olaylarından sonsuz sayıda olay 1 olasılıkla gerçekleşir mi?
:::

::: exercise exr:cp-triple-product {level=3}
$A, B, C$ olaylarının karşılıklı bağımsız olması dört çarpım kuralı ister. Bu alıştırma, üç olayın hepsi için çarpım kuralının ikili kuralları gerektirmediğini gösteriyor.

1. $\Omega = \{1, 2, \dots, 8\}$ kümesini düzgün olasılıkla alın. Her birinin olasılığı $1/2$ olan, $\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$ eşitliğini sağlayan ama $A$ ve $B$'nin bağımsız olmadığı $A, B, C$ olayları bulun.
2. $A_1, \dots, A_n$ olaylarının ancak ve ancak her $B_i$'nin $A_i$ ya da $A_i^c$ olduğu her $B_1, \dots, B_n$ ailesi için çarpım kuralı geçerliyse karşılıklı bağımsız olduğunu ispatlayın.
:::

::: exercise exr:cp-conditional-independence {level=3}
Bir torbada iki madenî para var. Birinci para $p$ olasılıkla, ikinci para $q$ olasılıkla tura geliyor. Rastgele bir para alıyor ve iki kez atıyorsunuz. Para verildiğinde iki atış bağımsızdır. $H_1$ ve $H_2$, “birinci atış tura” ve “ikinci atış tura” olayları olsun.

1. $\mathbb{P}(H_1)$, $\mathbb{P}(H_2)$ ve $\mathbb{P}(H_1 \cap H_2)$ değerlerini bulun.
2. $\mathbb{P}(H_1 \cap H_2) \ge \mathbb{P}(H_1) \, \mathbb{P}(H_2)$ olduğunu ve eşitliğin yalnızca $p = q$ iken geçerli olduğunu ispatlayın.
3. $p = 1/2$ ve $q = 9/10$ için $\mathbb{P}(H_2 \mid H_1)$ değerini bulun. İlk atışta tura gelmesinin ikinci atışta tura gelmesini neden daha olası yaptığını sözle açıklayın.
:::

::: exercise exr:cp-limsup-bounds {level=3}
$A_1, A_2, \dots$ olay dizisi için alt limit şu olaydır:
$$\liminf_{n \to \infty} A_n = \bigcup_{n=1}^{\infty} \bigcap_{k=n}^{\infty} A_k.$$

1. $\liminf A_n$ olayının “$A_n$ olaylarından sonlu sayıda olay dışında hepsi gerçekleşir” olayı olduğunu ve tümleyeninin $\limsup A_n^c$ olduğunu gösterin.
2. Şunu ispatlayın:
$$\mathbb{P}\Big(\liminf_{n \to \infty} A_n\Big) \le \liminf_{n \to \infty} \mathbb{P}(A_n) \le \limsup_{n \to \infty} \mathbb{P}(A_n) \le \mathbb{P}\Big(\limsup_{n \to \infty} A_n\Big).$$
3. Üç eşitsizliğin hepsinin kesin olduğu bir örnek verin.
:::

::: exercise exr:cp-secretary {level=4 source=ferguson1989}
Bu, @exr:cp-secretary-sim içindeki sekreter problemidir ve kesin olarak çözülür. Adayları görüşme sırasına göre $1, \dots, n$ diye numaralandırın ve $r$, yöneticinin başta reddettiği aday sayısı olsun.

1. $1 \le r < n$ için kuralın, ancak ve ancak en iyi aday bir $i > r$ için $i$ numaralı aday ise ve $1, \dots, i - 1$ numaralı adayların en iyisi ilk $r$ aday arasındaysa en iyi adayı kabul ettiğini gösterin.
2. Kuralın şu olasılıkla kazandığını çıkarın:
$$P_n(r) = \frac{r}{n} \sum_{i=r+1}^{n} \frac{1}{i - 1}.$$
3. $n = 4$ için en iyi $r$ değerinin $r = 1$ olduğunu ve $P_4(1) = 11/24$ olduğunu gösterin.
4. $0 < x < 1$ olmak üzere $n \to \infty$ iken $r/n \to x$ olsun. $P_n(r) \to -x \ln x$ olduğunu gösterin. Bu limiti en büyük yapan $x$ değerini bulun ve en büyük değerin $1/e$ olduğunu gösterin.
5. Başka hiçbir kuralın bu biçimdeki en iyi kuraldan daha iyi olmadığını ispatlayın. Bu madde daha zordur. $i$ numaralı yerdeki, o ana kadarki en iyi adayın genel olarak en iyi aday olma olasılığının $i/n$ olduğunu gösterin. Sonra bunu beklemekle kazanma şansıyla karşılaştırın.
:::

## Konuşalım

- Bir doktor hastasına şöyle diyor: “Test $\%95$ doğrudur, bu yüzden $\%95$ olasılıkla hastalığınız var.” Hastaya, @fig:cp-natural-frequencies içindeki gibi sayımlarla, doktorun neyi karıştırdığını açıklayın.
- Bağımsızlık dünya hakkında bir olgu mudur, yoksa bir modelin özelliği midir? İnsanların sık sık bağımsız saydığı, günlük hayattan iki olayı tartışın ve gerçekten bağımsız olup olmadıklarını söyleyin.
- @sec:cp-two-children içinde cevap, olguyu nasıl öğrendiğinize bağlıdır. Bilgiyi edinme biçiminin cevabı değiştirdiği başka bir bilmece bulun.
- Borel ile Cantelli'nin ikinci lemması, bir maymunun 1 olasılıkla her kitabı yazacağını söyler. Bu sonuç gerçek maymunlar ya da gerçek kitaplar hakkında neden yararlı bir şey söylemez?
- Bir mahkeme, bir DNA uyuşmasının masum bir kişi için milyonda bir olasılığı olduğunu duyuyor. Mahkemenin başka hangi sayıya ihtiyacı vardır ve neden?
