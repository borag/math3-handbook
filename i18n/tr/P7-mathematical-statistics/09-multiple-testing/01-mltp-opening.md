---
title: On beş p-değeri
source: content/P7-mathematical-statistics/09-multiple-testing/01-mltp-opening.md
source_hash: "42e4defd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kalp krizi geçirmiş $421$ hastayla yapılan bir deneme, rt-PA ilacını vermenin yeni bir yolunu standart bir tedavi olan APSAC ile karşılaştırdı. Çözümlemenin bir parçasında, tedavinin başlamasından sonraki olayların on beş karşılaştırması vardır. On beş p-değeri artan sırayla şöyledir [@benjaminihochberg1995]:
$$ \begin{aligned} &0.0001, \ 0.0004, \ 0.0019, \ 0.0095, \ 0.0201, \\ &0.0278, \ 0.0298, \ 0.0344, \ 0.0459, \ 0.3240, \\ &0.4262, \ 0.5719, \ 0.6528, \ 0.7590, \ 1.0000 . \end{aligned} $$ {#eq:mltp-fifteen}
Bunların dokuzu $0.05$'in altındadır. $0.0095$ değeri en ciddi olaya, bir hastanın ölümüne aittir. Rapor bu dokuz farktan hangilerini duyurabilir?

## Çok test çok hata verir

Doğru hipotezlerin, her birinde hata olasılığı $0.05$ olan yirmi bağımsız testi, $1 - 0.95^{20} = 0.6415$ olasılıkla en az bir yanlış sonuç verir. Bonferroni düzeltmesi buna karşı korur: her p-değerini $\frac{0.05}{15} = 0.0033$ ile karşılaştırın. O zaman tek bir yanlış sonucun bile çıkma olasılığı en çok $0.05$'tir. On beş sonuçtan yalnızca ilk üçü kalır ve ölüm oranlarındaki fark bunların arasında değildir.

::: example ex:mltp-ten-thousand (On bin test)
Bir çalışmada $0.05$ düzeyinde $10\,000$ tek yönlü test var. Hipotezlerin $9500$'ü doğru olsun. Öteki $500$ durumda istatistiğin dağılımı $N(0, 1)$ yerine $N(3, 1)$ olsun. Kesim noktası $z_{0.05} = 1.645$'tir ve bir test bir etkiyi $1 - \Phi(1.645 - 3) = 0.912$ olasılıkla bulur. Demek ki ortalama olarak $475$ sonuç yanlış, $456$ sonuç doğrudur: yarıdan çoğu yanlıştır. Bonferroni kuralı $4.417$ kesim noktasını kullanır. Neredeyse hiç yanlış sonuç vermez, ama $500$ etkiden ortalama olarak yalnızca $39$ tanesini bulur.
:::

## İki tür hata

Tek bir yanlış sonuç büyük zarar veriyorsa olasılığı küçük olmalıdır. Ama ikinci bir çalışma bütün sonuçları kontrol edecekse, birçok doğru sonucun arasındaki birkaç yanlış sonuç kabul edilebilir. O zaman yanlış sonuçların *payının* küçük olmasını isteriz.

Yoav Benjamini ve Yosef Hochberg 1995'te bu payın ortalamasını denetlemeyi önerdi [@benjaminihochberg1995]. Kuralları, $m$ p-değerinin $k$'ninci en küçüğünü $0.05 k / m$ ile karşılaştırır. Deneme için dört sonuç bırakır ve dördüncüsü ölüm oranlarındaki farktır (@fig:mltp-fifteen). Böyle bir kural ne zaman geçerlidir ve neyi vaat etmez?

::: check chk:mltp-opening
1. Doğru hipotezlerin, her birinde hata olasılığı $0.05$ olan en az kaç bağımsız testi için yanlış bir sonucun çıkması, çıkmamasından daha olasıdır?
2. @ex:mltp-ten-thousand içinde bütün hipotezler doğru olsun. Sonuçların ne kadarlık payı yanlıştır?
3. $1000$ test ve $0.05$ düzeyi için Bonferroni kuralı hangi p-değerlerini elde tutar?
:::
