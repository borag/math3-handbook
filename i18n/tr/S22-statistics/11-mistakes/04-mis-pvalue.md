---
title: "p-değerlerini okumak"
source: content/S22-statistics/11-mistakes/04-mis-pvalue.md
source_hash: "b7362cc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çalışma, p-değeri 0.03 olan [[statistically-significant|anlamlı]] bir sonuç bildiriyor. Sıfır hipotezinin doğru olma olasılığı nedir? Akla gelen cevap, yani 0.03 ya da en çok 0.05, yanlıştır. Bu kısım bunun nedenini S21'deki saymayla gösterir.

## p-değeri, sıfır hipotezinin doğru olma olasılığı değildir

[[p-value-school|p-değeri]], $H_0$'ın doğru olduğu varsayımı altında hesaplanan bir olasılıktır (@def:tst-pvalue). Sonucumuz verildiğinde $H_0$'ın doğru olma olasılığı ise başka bir koşullu olasılıktır. S21, $P(A \mid B)$ ile $P(B \mid A)$ değerlerinin birbirinden çok farklı olabileceğini göstermişti. Hastalık nadir olduğunda, bir tıbbi testin pozitif çıkması büyük olasılıkla [[false-positive|yanlış pozitif]] olabilir (@ex:bay-table). Anlamlılık testlerinde de aynı şey olur.

::: example ex:mis-thousand (Bin test)
Bu örnekteki sayılar gerçek veri değildir. Bir bilim alanı bir yıl içinde 1000 sıfır hipotezini test ediyor. Bunların 100'ünde gerçek bir etki var, öbür 900'ünde $H_0$ doğru. Her test $\alpha = 0.05$ düzeyini kullanıyor. Her testin gerçek etkiye karşı [[power-of-a-test|gücü]] 0.8'dir. O zaman 100 gerçek etkinin 80'i anlamlı sonuç verir. Doğru olan 900 sıfır hipotezinin yaklaşık %5'i de anlamlı sonuç verir, yani 45 test. Böylece $80 + 45 = 125$ anlamlı sonuç vardır ve bunların 45'i doğru bir $H_0$'dan gelir (@fig:mis-pvalue). Bu oran $\frac{45}{125} = \%36$ eder, %5 değil.
:::

::: figure fig:mis-pvalue {fig=s22-mis-pvalue width=1}
@ex:mis-thousand örneğindeki 1000 test, her test için bir kare. 125 anlamlı sonucun 80'i gerçek etkilerden, 45'i doğru sıfır hipotezlerinden gelir.
:::

Bütün hipotezler içindeki gerçek etkilerin payı, S21'deki [[base-rate|temel oranın]] işlevini görür.

::: proposition prop:mis-false-share (Doğru sıfır hipotezlerinden gelen anlamlı sonuçlar)
Test edilen çok sayıda hipotez arasında, $0 < f < 1$ olmak üzere $f$ oranındaki hipotezin gerçek bir etkisi olsun, yani $H_0$ yanlış olsun. Her test $\alpha$ düzeyini kullansın ve gerçek etkilere karşı $w$ gücüne sahip olsun. O zaman anlamlı sonuçların doğru bir $H_0$'dan gelen oranı şudur:
$$ \frac{(1 - f)\,\alpha}{(1 - f)\,\alpha + f\,w} . $$
:::

::: proof
$N$ hipotez olsun. Ortalama olarak, $(1 - f)N$ doğru sıfır hipotezinin $(1 - f)N\alpha$ tanesi ve $fN$ gerçek etkinin $fNw$ tanesi anlamlı sonuç verir. Anlamlı sonuçların doğru bir $H_0$'dan gelen oranı $\frac{(1 - f)N\alpha}{(1 - f)N\alpha + fNw}$ olur. $N$'yi sadeleştirin.
:::

$f = 0.1$, $\alpha = 0.05$ ve $w = 0.8$ ile formül, örnekteki gibi $\frac{0.045}{0.045 + 0.08} = 0.36$ verir. @fig:mis-prior içindeki resim, 0.01 ile 0.5 arasındaki $f$ değerleri için bu oranı gösteriyor. Gerçek etkiler nadir olduğunda, anlamlı sonuçların çoğu doğru sıfır hipotezlerinden gelir. Gücü küçük olan küçük çalışmalar durumu daha da kötüleştirir. $w = 0.2$ ve $f = 0.1$ ile oran $\frac{0.045}{0.045 + 0.02} \approx 0.69$ olur.

::: figure fig:mis-prior {fig=s22-mis-prior width=0.8}
@prop:mis-false-share önermesiyle bulunan, doğru sıfır hipotezlerinden gelen anlamlı sonuçların oranı; gerçek etkisi olan hipotezlerin $f$ oranına göre, $\alpha = 0.05$ ve güç 0.8 ya da 0.2 için.
:::

2005 yılında John Ioannidis bu hesabı, bir çalışmanın yanlılığı gibi daha çok etkenle birlikte, “Why most published research findings are false” başlıklı bir makalede kullandı [@ioannidis2005].

## Çok sayıda test ve Bonferroni düzeltmesi

Bölüm 10 ikinci bir tehlikeyi gösterdi. Hepsinde $H_0$ doğru olan, $\alpha$ düzeyinde $k$ bağımsız testte en az bir anlamlı sonuç çıkma olasılığı $1 - (1 - \alpha)^k$ olur (@prop:tst-many). 0.05 düzeyinde 20 test için bu yaklaşık 0.64'tür. 20 yiyeceği bir hastalıkla ilişki açısından test eden ve yalnızca anlamlı çıkan tek yiyeceği bildiren bir çalışma pek bir şey bulmuş sayılmaz.

En basit düzeltme, her test için daha küçük bir düzey kullanır.

::: definition def:mis-bonferroni (Bonferroni düzeltmesi)
Genel düzeyi $\alpha$ olan $k$ test yapmak için **Bonferroni düzeltmesi**, her test için $\frac{\alpha}{k}$ düzeyini kullanır. Bir sonuç, ancak p-değeri $\frac{\alpha}{k}$'dan küçükse anlamlı sayılır.
:::

Düzeltme, testler bağımsız olmasa bile işe yarar. Dayanağı, bir birleşimin olasılığı için verilen sınırdır.

::: proposition prop:mis-union (Birleşim sınırı)
Herhangi $A_1, \ldots, A_k$ olayları için şu eşitsizlik geçerlidir:
$$ P(A_1 \cup \cdots \cup A_k) \leq P(A_1) + \cdots + P(A_k) . $$
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $k = 1$ için iki taraf eşittir. İddianın $k - 1$ olay için geçerli olduğunu varsayalım ve $B = A_1 \cup \cdots \cup A_{k-1}$ olsun. İki olay için @prop:eql-at-most önermesinden şunu buluruz:
$$ P(B \cup A_k) \leq P(B) + P(A_k) \leq P(A_1) + \cdots + P(A_{k-1}) + P(A_k) , $$
Burada ikinci adım, $k - 1$ olay için iddiayı kullanır. Böylece iddia $k$ olay için de geçerlidir.
:::

::: proposition prop:mis-bonferroni (Bonferroni düzeltmesi düzeyi korur)
$k$ test yapın. Her birinin $H_0$'ı doğru olduğunda anlamlı sonuç verme olasılığı en çok $\frac{\alpha}{k}$ olsun. $k$ sıfır hipotezinin hepsi doğruysa, en az bir anlamlı sonuç çıkma olasılığı en çok $\alpha$'dır.
:::

::: proof
$A_i$, $i$ numaralı testin anlamlı sonuç vermesi olayı olsun. O zaman her $i$ için $P(A_i) \leq \frac{\alpha}{k}$ olur. “En az bir anlamlı sonuç”, $A_i$ olaylarının birleşimidir. @prop:mis-union gereğince bunun olasılığı en çok $k \cdot \frac{\alpha}{k} = \alpha$ olur.
:::

İspat bağımsızlığı kullanmaz. Bedeli güç kaybıdır: her test daha güçlü kanıt ister. 20 test ve $\alpha = 0.05$ ile her test 0.0025 düzeyini kullanır. Adı, 1936'da olayların birleşiminin olasılığı için eşitsizlikler ispatlayan Carlo Emilio Bonferroni'den gelir [@bonferroni1936].

::: pitfall pit:mis-hidden-tests (Kimsenin bildirmediği testler)
Düzeltme, testlerin gerçek sayısını ister. Bir sonucu ölçmek için 20 yol deneyip yalnızca işe yarayanı bildiren bir ekip, makalesinde tek test görünse bile 20 test yapmıştır. Yalnızca anlamlı sonuçları basan bir dergi de, hiçbir şey bulmayan çalışmaları aynı şekilde gizler.
:::

2016 yılında Amerikan İstatistik Derneği p-değerleri hakkında bir bildiri yayımladı [@wasserstein2016]. Bildiriye göre p-değeri, bu kısmın açıkladığı gibi hipotezin doğru olma olasılığını da, bir etkinin büyüklüğünü de ölçmez (@sec:tst-important).

::: check chk:mis-pvalue
1. @ex:mis-thousand örneğinde gerçek etki sayısını 1000 içinde 500 yapın. Anlamlı sonuçların doğru bir $H_0$'dan gelen oranını bulun.
2. Bir çalışma, Bonferroni düzeltmesiyle ve genel düzey 0.05 ile 50 test yapıyor. Her test hangi düzeyi kullanır?
3. Bir gazete şöyle yazıyor: “p-değeri 0.01 çıktı, yani ilacın işe yaraması olasılığı %99.” Hatayı açıklayın.
:::
