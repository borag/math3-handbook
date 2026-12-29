---
title: Bu kitabın soruları
source: content/F13-proof-theory/01-hilberts-program/08-hilp-questions.md
source_hash: "3b2fd7cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert programı bir $T$ teorisi hakkında tek bir soru sordu: Tutarlı mıdır? Gödel'den sonra cevap ikinci bir teoriye, tutarlılığı içinde ispatladığımız teoriye ihtiyaç duyar. Bu, bir soruyu birkaç soruya çevirir ve $T$'nin tutarlı olduğundan kimse kuşku duymasa bile bunların ilginç cevapları vardır.

- *$T$'nin tutarlı olduğunu hangi tümevarımla ispatlayabiliriz?* $\mathsf{PRA}$, kendisini içeren bir teori için $\mathrm{Con}_T$'yi ispatlamaz. İspatlayana kadar, daha uzun bir sıralama boyunca bir tümevarım ilkesi ekleriz. Sıralama ne kadar uzun olmalıdır?
- *$T$ hangi ordinallerin iyi sıralı olduğunu ispatlar?* $T$, birinci soru için yeterince uzun bir sıralama boyunca tümevarımı ispatlasaydı kendi tutarlılığını ispatlardı. Demek ki iki soru bağlantılıdır ve bir sınır vardır.
- *$T$ hangi fonksiyonların tam olduğunu ispatlar?* Bir teori bir programı bilebilir, yine de programın her girdide durduğunu ispatlamayabilir. $T$'nin başa çıkabildiği fonksiyonların büyümesi sınırlıdır.
- *$T$ hangi doğru kombinatorik önermeleri kaçırır?* $\mathrm{Con}_T$ cümlesi ispatlardan söz eder. $T$'nin ispatlamadığı, sayılar, ağaçlar ya da renkler hakkında önermeler de var mıdır?
- *$T$ hangi daha zayıf teori üzerinde ve hangi cümleler için korunumludur?* Bu, @eq:hilp-remaining-question sorusudur.

$\mathsf{PA}$ için bu kitap beşini de cevaplar. Tabloda cevaplar, onları ispatlayan kısımlarla birlikte verilmiştir ve @fig:hilp-questions yolu gösterir. Henüz bilmediğiniz sözcükler o kısımlarda açıklanır.

| Soru | $\mathsf{PA}$ için cevap | Kısım |
| --- | --- | --- |
| Tutarlı olduğunu hangi tümevarım ispatlar? | $\mathsf{PRA}$ ve $\varepsilon_0$'ın altındaki ordinallerin hiçbir ilkel özyinelemeli dizisinin sonsuza kadar inmediği ilkesi | 4.8 |
| Hangi ordinallerin iyi sıralı olduğunu ispatlar? | $\varepsilon_0$'ın altındakilerin, $\varepsilon_0$'ın kendisinin değil | 4.6, 4.7 |
| Hangi fonksiyonların tam olduğunu ispatlar? | $F_{\alpha}$ hızlı büyüyen hiyerarşi olmak üzere, bir $\alpha < \varepsilon_0$ için bir programın $F_{\alpha}(n + 1)$ zamanı içinde hesapladıklarının | 5.7 |
| Hangi doğru önermeleri kaçırır? | Goodstein teoremini, hidra oyununun sona ermesini, Paris-Harrington ilkesini | 6.3, 6.5, 6.7 |
| Hangi daha zayıf teori üzerinde korunumludur? | $\theta$ sınırlı olmak üzere $\forall x \, \exists y \, \theta$ cümleleri için, sezgici mantıklı aritmetik üzerinde | 7.4 |

::: figure fig:hilp-questions {fig=f13-hilp-questions width=1.0}
Bir teori hakkında beş soru ve bu kitabın onları Peano aritmetiği için cevaplayan bölümleri. Bölüm 4 ilk ikisini, Bölüm 5 üçüncüyü, Bölüm 6 dördüncüyü cevaplar. Bölüm 7 sonuncuyu cevaplar. Bölüm 8-12 aynı soruları daha zayıf ve daha güçlü teoriler için sorar.
:::

Bir ordinal, $\varepsilon_0$, ilk üç satırda durur ve dördüncünün de arkasındadır. Bu bir rastlantı değildir. Bütün cevaplar tek bir yöntemden gelir. $\mathsf{PA}$'da bir ispat alınır, dolambaçsız bir ispata dönüştürülür ve sonucun yüksekliği bir ordinalle ölçülür. Yöntem Bölüm 2'de yalnızca mantıkla başlar.

Tabloda olmayan bir soru da vardır: $\varepsilon_0$ ile yapılan bir tutarlılık ispatı hâlâ sonlucu mudur? Gentzen'in tümevarımı, hesap yapılabilen sıralamalardan söz eder ve her adımı sonlu bir kontroldür. Ama tümevarım bütün olarak $\mathsf{PRA}$'nın ötesine geçer. Ona sonlu denip denmeyeceği bir sözcük sorunudur. $\mathsf{PRA}$'nın ne kadar ötesine geçtiği ise bir matematik sorunudur ve incelediğimiz de budur.

::: check chk:hilp-questions

1. $T$'nin $\mathsf{PRA}$'yı içerdiğini ve birinci satırda $\mathrm{Con}_T$ için kullanılan tümevarım ilkesini ispatladığını varsayın. Bundan ne çıkar?
2. Tablonun hangi satırında, $\mathsf{PA}$ hakkında, Gödel'in teoremlerinin zaten bir örneğini verdiği bir önerme vardır?
:::
