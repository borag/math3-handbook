---
title: Önce ve sonra
source: content/S5-fractions/11-fraction-stories/04-before-and-after.md
source_hash: "b2f9aa57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı hikâyelerde bir miktar değişir. Biri bir kısmını harcar, verir ya da kullanır, sonra kalanın da bir kısmını harcar, verir ya da kullanır. Miktarı değişimden önce çizeriz, sonra şeridi yeniden böleriz.

## Kalanın bir parçası

Kim'in 48 pulu vardı. Bunların $\frac{1}{3}$'ini Eren'e verdi. Sonra kalanın $\frac{1}{4}$'ini Canan'a verdi. Kim'in şimdi kaç pulu var?

Önce 48 pul için 3 birimlik bir şerit çizin ve Eren için 1 birimi boyayın. Kalan 2 birimdir. Şimdi kalanı 4 eşit parçaya bölmemiz gerekir. 2 birimi olduğu gibi 4 eşit parçaya ayıramayız, bu yüzden şeridin her birimini 2'ye böleriz. Şeritte artık 6 küçük birim var ve kalan bunların 4'üdür. @fig:fst-before-after içindeki resme bakın.

::: figure fig:fst-before-after {fig=s5-story-before-after width=0.9}
Üstte: Kim'in 3 birimdeki 48 pulu ve Eren için 1 birim. Altta: aynı şerit 6 birimde. Canan kalanın 4 biriminden 1'ini alır ve 3 birim kalır.
:::

6 küçük birim 48 pul eder, bu yüzden 1 küçük birim 8 pul eder. Eren 2 küçük birim aldı, Canan 1 küçük birim aldı ve 3 küçük birim kaldı. Kim'in şimdi $3 \times 8 = 24$ pulu var.

Kontrol edin: 48'in $\frac{1}{3}$'i 16 eder, bu Eren'in payıdır ve kalan 32'dir. 32'nin $\frac{1}{4}$'i 8 eder, bu Canan'ın payıdır ve $32 - 8 = 24$ olur. Kim'in şimdi 24 pulu var.

Canan kalanın $\frac{1}{4}$'ini aldı ama bu, pulların yalnızca $\frac{1}{6}$'idir. Kalanın bir parçası, Bölüm 9'daki gibi, bir parçanın parçasıdır.

::: proposition prop:fst-part-of-rest (Kalanın bir parçası)
Bir bütünün $\frac{a}{b}$ kadarını alın. Kalan, bütünün $1 - \frac{a}{b}$ kadarıdır. O zaman kalanın $\frac{c}{d}$ kadarı, bütünün $\frac{c}{d} \times \left(1 - \frac{a}{b}\right)$ kadarıdır.
:::

::: proof (Neden işe yarar)
Kalan, bütünün $1 - \frac{a}{b}$ kadarıdır. İkinci parça kalanın $\frac{c}{d}$ kadarıdır, yani bütünün $1 - \frac{a}{b}$ kadarının $\frac{c}{d}$ kadarıdır. Bir kesrin kesir kadarı bir çarpımdır (Bölüm 9). Kim'in pulları için $\frac{1}{4} \times \left(1 - \frac{1}{3}\right) = \frac{1}{4} \times \frac{2}{3} = \frac{2}{12} = \frac{1}{6}$ olur. @fig:fst-before-after içindeki şerit de bunu gösterir.
:::

::: pitfall pit:fst-rest-not-whole (Kalan bütün değildir)
“Kalanın $\frac{1}{4}$'i”, “pulların $\frac{1}{4}$'i” demek değildir. 48'in $\frac{1}{4}$'ini bulursanız 12 elde edersiniz ve bu yanlıştır. Canan'ın payı, 48 pulun bir kısmı değil, geriye kalan 32 pulun bir kısmıdır.
:::

## Sondan geriye doğru çalışın

Eren pazartesi günü bir kitabın $\frac{2}{5}$'sini okudu. Salı günü kalanın $\frac{1}{3}$'ini okudu. Sonra 40 sayfa kaldı. Kitapta kaç sayfa var?

Kitap için 5 birimlik bir şerit çizin ve pazartesi için 2 birimi boyayın. Kalan 3 birimdir, bu yüzden kalanın $\frac{1}{3}$'i 1 birimdir. Salı için onu tarayın. İki birim kalır ve bunlar 40 sayfadır. @fig:fst-reverse içindeki resme bakın.

::: figure fig:fst-reverse {fig=s5-story-reverse width=0.9}
Eren'in 5 birimlik kitabı: pazartesi 2 birim (boyalı), salı 1 birim (taralı) ve 40 sayfa olan 2 birim kalan.
:::

İki birim 40 sayfa eder, bu yüzden 1 birim 20 sayfa eder. Kitapta $5 \times 20 = 100$ sayfa var. Kontrol edin: pazartesi günü Eren 40 sayfa okudu ve 60 sayfa kaldı. Salı günü 60'ın $\frac{1}{3}$'ini, yani 20 sayfa okudu. Sonra $60 - 20 = 40$ sayfa kaldı. Kitapta 100 sayfa var.

::: example ex:fst-water (Bir su deposu)
Bir depo suyla doluydu. Birinci gün suyun $\frac{1}{2}$'i kullanıldı. İkinci gün kalanın $\frac{1}{2}$'i kullanıldı. Sonra 15 L kaldı. Dolu depo kaç litre su alır?

2 birimlik bir şerit çizin ve birinci gün 1 birimi kullanın. Her birimi 2'ye bölün, böylece şeritte 4 küçük birim olur. İkinci gün kalanın 2 küçük biriminden 1'i kullanıldı. Bir küçük birim kalır ve bu 15 L'dir. Dolu depo $4 \times 15 = 60$ L alır. Kontrol edin: 60, sonra 30, sonra 15.
:::

::: check chk:fst-before-after
1. Canan'ın 30 çıkartması vardı. Bunların $\frac{1}{5}$'ini Kim'e verdi, sonra kalanın $\frac{1}{2}$'ini Eren'e verdi. Canan'ın şimdi kaç çıkartması var?
2. Kim madenî paralarının $\frac{1}{4}$'ini bir kitaba, kalanın $\frac{1}{3}$'ini bir kaleme harcadı. Geriye 18 madenî parası kaldı. Başlangıçta kaç madenî parası vardı?
3. 2\. soruda Kim madenî paralarının kaçta kaçını kaleme harcadı?
:::
