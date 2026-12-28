---
title: "Daha fazla kanıttan öğrenmek"
source: content/S21-counting-and-probability/10-bayes-rule/04-bay-update.md
source_hash: "3cd00f30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Nadir görülen bir hastalık için pozitif sonuç gören bir doktor çoğu zaman ikinci bir test ister. İlk testten sonra hastalık olasılığı yaklaşık $\%15$ idi. İkinci bir pozitif sonuçtan sonra bu olasılık nedir? Bayes kuralı bu soruyu yeni bir başlangıç noktasıyla yeniden cevaplar.

## İkinci bir test

İlk testten önce hastalık olasılığı temel orandı. İlk testten sonra bu olasılık $P(I \mid T)$ olur. İkinci test için bu yeni sayı temel oranın yerini alır. Kanıttan önceki olasılığa önsel olasılık, kanıttan sonraki olasılığa sonsal olasılık denir. Bir adımın sonsal olasılığı, sonraki adımın önsel olasılığıdır.

Bu yöntem, iki sonuç hem hastalar arasında hem de sağlıklılar arasında bağımsızsa işler. Örneğin ikinci test farklı bir test olabilir ve farklı bir laboratuvarda yapılabilir. Bu kısımda bunu varsayarız.

::: example ex:bay-second (İki pozitif sonuç)
@ex:bay-table örneğindeki testi ele alın: duyarlılık $\%90$, özgüllük $\%95$. Bir pozitif sonuçtan sonra $P(I \mid T) = \frac{90}{585} = \frac{2}{13}$ olur. İkinci bir pozitif sonuçtan sonra olasılık şudur:
$$ P(I \mid T_1 \cap T_2) = \frac{0.9 \cdot \frac{2}{13}}{0.9 \cdot \frac{2}{13} + 0.05 \cdot \frac{11}{13}} = \frac{1.8}{1.8 + 0.55} = \frac{36}{47} \approx 0.77. $$
Bir sayım da aynı sonucu verir. 1 000 000 kişi alın. 10 000 hasta kişinin 9000'inin ilk sonucu pozitiftir ve bunların 8100'ünün ikinci sonucu da pozitiftir. 990 000 sağlıklı kişinin 49 500'ünün ilk sonucu pozitiftir ve bunların 2475'inin ikinci sonucu da pozitiftir. Böylece $\frac{8100}{8100 + 2475} = \frac{8100}{10\,575} = \frac{36}{47}$ bulunur.
:::

Bir pozitif sonuç olasılığı $\%1$'den yaklaşık $\%15$'e çıkardı. İkinci bir pozitif sonuç onu yaklaşık $\%77$'ye, üçüncüsü yaklaşık $\%98$'e çıkarır. @fig:bay-update adımları gösterir.

::: figure fig:bay-update {fig=s21-bay-update width=0.75}
Duyarlılığı $\%90$, özgüllüğü $\%95$ ve temel oranı $\%1$ olan test için, hiç test yapılmadan önceki ve bir, iki, üç pozitif sonuçtan sonraki hastalık olasılığı. Sütunlar 0.01, yaklaşık 0.15, yaklaşık 0.77 ve yaklaşık 0.98 değerlerindedir.
:::

::: pitfall pit:bay-same-cause (Bağımsız olmayan sonuçlar)
İkinci test, birinci testi aynı kan örneği üzerinde aynı laboratuvarda tekrarlıyorsa, hata hep aynı kalan bir nedenden gelebilir. Örnek olarak bu kişinin kanındaki bir madde verilebilir. O zaman bir kez yanlış pozitif çıkan sağlıklı bir kişide ikinci kez de yanlış pozitif çıkma olasılığı yüksektir. @ex:bay-second örneğindeki kural bu durumda gereğinden yüksek bir olasılık verir. Aynı nedene dayanan iki sonuç, neredeyse tek bir sonuç sayılır.
:::

## Bahis oranı

@ex:bay-second örneğindeki adımlar bahis oranıyla daha kolaydır.

::: definition def:bay-odds (Bahis oranı) {lean="none: the school name for the quotient P(A) / P(A^c)"}
$A$, $P(A) < 1$ olan bir olay olsun. $A$'nın **bahis oranı** şu sayıdır:
$$ \frac{P(A)}{P(A^{c})} = \frac{P(A)}{1 - P(A)}. $$
$\frac{a}{b}$ bahis oranını çoğu zaman “$a$'ya $b$” diye yazarız. Bu sayı, iddia sitelerinde yazan orandan farklıdır; orada oran, yatırılan 1 liraya karşılık ödenen paradır. Yanlış pozitif olasılığı $P(T \mid I^{c}) > 0$ olan bir test için, pozitif sonucun **olabilirlik oranı** $\frac{P(T \mid I)}{P(T \mid I^{c})}$ sayısıdır, yani duyarlılığın yanlış pozitif oranına bölümüdür.
:::

“$a$'ya $b$” bahis oranı, $\frac{a}{a + b}$ olasılığını verir. Örneğin $\frac{1}{4}$ olasılığı 1'e 3 bahis oranını verir, 2'ye 11 bahis oranı da $\frac{2}{13}$ olasılığını verir.

::: theorem thm:bay-odds (Bahis oranıyla Bayes kuralı) {lean="none: a quotient of two cases of Bayes' rule in a finite probability space"}
$0 < P(I) < 1$, $P(T) > 0$ ve $P(T \mid I^{c}) > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \frac{P(I \mid T)}{P(I^{c} \mid T)} = \frac{P(T \mid I)}{P(T \mid I^{c})} \cdot \frac{P(I)}{P(I^{c})}. $$
Sözle söylersek, sonuçtan sonraki bahis oranı, olabilirlik oranı çarpı sonuçtan önceki bahis oranıdır.
:::

::: proof
@thm:cnd-swap gereğince $P(I \mid T) \cdot P(T) = P(T \mid I) \cdot P(I)$ ve $P(I^{c} \mid T) \cdot P(T) = P(T \mid I^{c}) \cdot P(I^{c})$ olur. İkinci sayı pozitiftir. Birinci eşitliği ikinciye bölün. $P(T)$ çarpanı sadeleşir.
:::

::: example ex:bay-odds-steps (Bahis oranıyla adımlar)
Duyarlılığı $\%90$ ve özgüllüğü $\%95$ olan test için pozitif sonucun olabilirlik oranı $\frac{0.9}{0.05} = 18$ olur. $\%1$ temel oran, 1'e 99 bahis oranını verir.

- Bir pozitif sonuçtan sonra: $18 \cdot \frac{1}{99} = \frac{2}{11}$, yani 2'ye 11 bahis oranı, dolayısıyla olasılık $\frac{2}{13}$ olur.
- İki pozitif sonuçtan sonra: $18 \cdot \frac{2}{11} = \frac{36}{11}$, dolayısıyla olasılık $\frac{36}{47}$ olur.
- Üç pozitif sonuçtan sonra: $18 \cdot \frac{36}{11} = \frac{648}{11}$, dolayısıyla olasılık $\frac{648}{659} \approx 0.98$ olur.

Her pozitif sonuç bahis oranını 18 ile çarpar.
:::

Negatif sonucun olabilirlik oranı $\frac{P(T^{c} \mid I)}{P(T^{c} \mid I^{c})} = \frac{0.1}{0.95} = \frac{2}{19}$ olur ve bu 1'den küçüktür. Bahis oranını 9.5'e böler. Olabilirlik oranı 1 olan bir sonuç bahis oranını değiştirmez. Böyle bir sonuç hastalık hakkında bize bir şey söylemez.

::: check chk:bay-update
1. $\frac{1}{5}$ ve $\frac{9}{10}$ olasılıklarını bahis oranına, 3'e 7 bahis oranını da olasılığa çevirin.
2. Bir testin duyarlılığı $\%80$, özgüllüğü $\%90$'dır. Pozitif sonucun ve negatif sonucun olabilirlik oranını bulun.
3. 2\. sorudaki test ve $\%5$ temel oranla, iki pozitif sonuçtan sonraki hastalık olasılığını bahis oranıyla bulun.
:::
