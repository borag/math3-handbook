---
title: "10 000 kişilik bir tablo"
source: content/S21-counting-and-probability/10-bayes-rule/01-bay-test.md
source_hash: "720b8e5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Herhangi bir formül yazmadan önce insanları sayarız. Bu kısım üç sayıyla tanımlanan bir tıbbi testi anlatır ve pozitif bir sonucun ne anlama geldiğini bulur.

## Üç sayı

Her tıbbi test iki tür hata yapar. Hastalığı olan bir kişide hastalığı kaçırabilir, hastalığı olmayan bir kişi için de alarm verebilir.

::: definition def:bay-test-words (Bir test için sözcükler) {lean="none: school names for P(T | I), P(T^c | I^c) and P(I) in a finite probability space"}
$I$ olayı “kişide hastalık var”, $T$ olayı “test pozitif” olsun.

1. $P(I)$ değerine, yani grubun hastalığı olan kısmının payına hastalığın **temel oran**ı denir. Tıpta buna yaygınlık da denir.
2. $P(T \mid I)$ değerine, yani hastalığı olan bir kişide testin pozitif çıkma olasılığına **duyarlılık** denir.
3. $P(T^{c} \mid I^{c})$ değerine, yani hastalığı olmayan bir kişide testin negatif çıkma olasılığına **özgüllük** denir.
4. Hastalığı olmayan bir kişi için çıkan pozitif sonuca **yanlış pozitif** denir. Hastalığı olan bir kişi için çıkan negatif sonuca ise yanlış negatif denir.
:::

İyi bir testin duyarlılığı ve özgüllüğü 1'e yakındır. Yanlış pozitif oranı $P(T \mid I^{c})$, 1 eksi özgüllüktür. Temel oran testin bir özelliği değildir. Test ettiğimiz insan grubunun bir özelliğidir.

## Tablo

Bölümün başındaki testi ele alın: temel oran $\%1$, duyarlılık $\%90$, özgüllük $\%95$. Testi yaptıran 10 000 kişi düşünün ve bir tabloyu dört adımda doldurun.

1. 10 000 kişinin $\%1$'inde hastalık var: 100 kişi. Diğer 9900 kişi sağlıklıdır.
2. Test, 100 hasta kişinin $\%90$'ını bulur: 90 pozitif sonuç ve 10 negatif sonuç.
3. Test, 9900 sağlıklı kişinin $\%95$'i için negatiftir: 9405 negatif sonuç. Kalan 495 sonuç yanlış pozitiftir.
4. Sütunları toplayın: $90 + 495 = 585$ pozitif sonuç ve $10 + 9405 = 9415$ negatif sonuç.

::: example ex:bay-table (10 000 kişilik tablo)
Dört adım bu tabloyu verir.

| | Pozitif | Negatif | Toplam |
|---|---|---|---|
| Hasta | 90 | 10 | 100 |
| Sağlıklı | 495 | 9405 | 9900 |
| Toplam | 585 | 9415 | 10 000 |

Sonucu pozitif çıkan bir kişi, birinci sütundaki 585 kişiden biridir. Bunların 90'ı hastadır. Yani şu sonuç çıkar:
$$ P(I \mid T) = \frac{90}{585} \approx 0.154. $$
Pozitif sonuç, hastalık olasılığını $\%1$'den yaklaşık $\%15$'e çıkarır. Ama sonucu pozitif çıkan bir kişinin sağlıklı olma olasılığı yine de daha yüksektir.
:::

Tablo, @fig:bay-tree içindeki sıklık ağacının başka bir biçimidir. Her hücre ağacın bir yoludur.

::: figure fig:bay-tree {fig=s21-bay-tree width=0.85}
10 000 kişi için bir sıklık ağacı. İlk ayrım hastalığa göredir ve temel oran $\%1$'dir. İkinci ayrım test sonucuna göredir: hasta kişiler için duyarlılık $\%90$, sağlıklı kişiler için özgüllük $\%95$'tir. Pozitif sonuçlu iki yaprakta 90 ve 495 kişi vardır.
:::

## Negatif bir sonuç

Aynı tablo, sonuç negatif olduğunda da soruyu cevaplar. Sonucu negatif çıkan bir kişi, ikinci sütundaki 9415 kişiden biridir ve bunların 10'u hastadır:
$$ P(I \mid T^{c}) = \frac{10}{9415} \approx 0.0011. $$
Nadir bir hastalıkta negatif sonuç güçlü bir kanıttır. Pozitif sonuç ise çoğu insanın sandığından daha zayıf bir kanıttır, çünkü sağlıklı grup çok büyüktür. Büyük bir grubun küçük bir kısmı, küçük bir grubun büyük bir kısmından daha fazla olabilir.

::: pitfall pit:bay-base-rate (Temel oranı unutmak)
$\%90$ duyarlılık $P(T \mid I)$ değeridir. Soru ise $P(I \mid T)$ hakkındadır. Bu ikisini karıştırmak @pit:cnd-prosecutor kutusundaki hatadır ve temel oranı yok sayar. “Test $\%90$ doğru” cümlesini okuduğunuzda şunu sorun: gruptaki kaç kişide hastalık var ve sağlıklı kişilerden kaç yanlış pozitif çıkıyor?
:::

::: check chk:bay-test
1. Bir testin duyarlılığı $\%80$, özgüllüğü $\%90$'dır. Sağlıklı bir kişi için yanlış pozitif çıkma olasılığı kaçtır?
2. Temel oranı $\%5$, duyarlılığı $\%80$ ve özgüllüğü $\%90$ olan test için 10 000 kişilik tabloyu yapın.
3. Tablonuzdan $P(I \mid T)$ ve $P(I \mid T^{c})$ değerlerini bulun.
:::
