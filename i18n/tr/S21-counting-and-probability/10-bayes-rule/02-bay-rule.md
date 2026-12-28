---
title: "Bayes kuralı"
source: content/S21-counting-and-probability/10-bayes-rule/02-bay-rule.md
source_hash: "aeb15d39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:bay-table örneğindeki tablo üç şey yaptı. Her yoldaki kişi sayısını buldu, sonucu pozitif olan yolları topladı ve böldü. Bu kısım aynı üç adımı tek bir formül olarak yazar.

## Kural

::: theorem thm:bay-rule (Bayes kuralı)
$A$ ve $B$, $0 < P(A) < 1$ ve $P(B) > 0$ olan iki olay olsun. O zaman şu eşitlik geçerlidir:
$$ P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B \mid A) \cdot P(A) + P(B \mid A^{c}) \cdot P(A^{c})}. $$
:::

::: proof
@thm:cnd-swap gereğince $P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A)$ olur, yani $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$ bulunur. $A$ ve $A^{c}$ olayları bir parçalanış verir, bu yüzden toplam olasılık kuralı (@thm:cnd-total) $P(B) = P(B \mid A) \cdot P(A) + P(B \mid A^{c}) \cdot P(A^{c})$ sonucunu verir. Bunu paydaya yazın.
:::

Bu formüle **Bayes kuralı** denir. Kural, $P(A \mid B)$ değerini $P(A)$, $P(B \mid A)$ ve $P(B \mid A^{c})$ sayılarından bulur. Formülün her parçasının tabloda ya da ağaçta bir yeri vardır.

- $P(B \mid A) \cdot P(A)$ payı, $A$ üzerinden $B$'ye giden yolun olasılığıdır: testi pozitif çıkan hasta kişiler.
- Payda, $B$'de biten iki yolun toplamıdır: testi pozitif çıkan bütün kişiler.

::: example ex:bay-rule-test (Test yeniden)
$A = I$ ve $B = T$ için temel oran $P(I) = 0.01$, duyarlılık $P(T \mid I) = 0.9$, yanlış pozitif oranı ise $P(T \mid I^{c}) = 1 - 0.95 = 0.05$ olur. O zaman
$$ P(I \mid T) = \frac{0.9 \cdot 0.01}{0.9 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.009}{0.009 + 0.0495} = \frac{0.009}{0.0585} \approx 0.154. $$
Pay ile paydayı 10 000 ile çarparsanız tablodaki sayım olan $\frac{90}{585}$ bulunur.
:::

## Cevap temel orana bağlıdır

Duyarlılık ve özgüllük testi anlatır. Temel oran ise grubu anlatır. Bayes kuralı üçünü de ister ve temel oran cevabı testten daha çok değiştirebilir.

::: example ex:bay-groups (Bir test, üç grup)
Duyarlılığı $\%90$, özgüllüğü $\%95$ olan aynı testi üç grupta kullanın.

| Temel oran | $P(I \mid T)$ |
|---|---|
| $\%0.1$ | yaklaşık 0.018 |
| $\%1$ | yaklaşık 0.154 |
| $\%10$ | $\frac{0.09}{0.09 + 0.045} = \frac{2}{3}$ |

Sağlıklı yetişkinlerin genel taramasında temel oran düşüktür ve pozitif sonuçların çoğu yanlış pozitiftir. Bir klinikte hastalar hastalık belirtileriyle gelir, temel oran daha yüksektir ve pozitif bir sonuç çok daha fazla şey söyler.
:::

@fig:bay-rate eğrinin tamamını gösterir. Eğri küçük temel oranlarda dik yükselir, sonra daha yavaş yükselir.

::: figure fig:bay-rate {fig=s21-bay-rate width=0.85}
Duyarlılığı $\%90$ ve özgüllüğü $\%95$ olan test için, pozitif sonuçtan sonra hastalık olasılığı $P(I \mid T)$, temel oranın 0 ile 0.5 arasındaki değerlerine göre. Temel oran $\%1$ iken yaklaşık 0.154, $\%10$ iken $\frac{2}{3}$ olur.
:::

::: example ex:bay-casscells (Doktorlara bir soru)
1978'de Harvard Tıp Fakültesi'nde doktorlara ve tıp öğrencilerine şu soru soruldu: bir hastalığın temel oranı $\frac{1}{1000}$ ve hastalık için yapılan testin yanlış pozitif oranı $\%5$. Testi pozitif çıkan bir kişinin hasta olma olasılığı nedir? Duyarlılığı 1 alın. O zaman
$$ P(I \mid T) = \frac{1 \cdot 0.001}{1 \cdot 0.001 + 0.05 \cdot 0.999} = \frac{0.001}{0.05095} \approx 0.020. $$
100 000 kişide 100 kişi hastadır ve testi pozitif çıkar, yaklaşık 4995 sağlıklı kişinin de testi pozitif çıkar. En yaygın cevap $\%95$ oldu [@casscells1978; @manrai2014]. Notlar hikâyeyi anlatır.
:::

::: pitfall pit:bay-swap (İki farklı soru)
“Test, hastaların $\%90$'ında pozitif çıkar” ile “testi pozitif çıkanların $\%90$'ı hastadır” birbirine benzer görünür. Birincisi $P(T \mid I)$ değeridir ve testin bir özelliğidir. İkincisi $P(I \mid T)$ değeridir ve temel orana bağlıdır. Bayes kuralı birinciden ikinciye giden köprüdür ve bu köprü için $P(I)$ gerekir.
:::

::: check chk:bay-rule
1. $P(A) = 0.2$, $P(B \mid A) = 0.7$ ve $P(B \mid A^{c}) = 0.1$ olsun. $P(B)$ ve $P(A \mid B)$ değerlerini bulun.
2. Bir testin duyarlılığı $\%99$, özgüllüğü $\%99$ ve temel oran $\%1$. $P(I \mid T)$ değerini bulun.
3. @ex:bay-rule-test örneğindeki formülde, hangi sayı tablodaki 495'in 10 000'e bölümüdür?
:::
