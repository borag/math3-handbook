---
title: Bir ilişkiye dört bakış
source: content/S9-ratio-and-rate/09-proportional/05-four-tools.md
source_hash: "f1760475"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğru orantı sözle anlatılabilir, bir tabloya konabilir, grafik olarak çizilebilir ya da denklem olarak yazılabilir. Her bakış aynı ikilileri gösterir. Bir problemde, ihtiyacınız olan adımı en kısa yapan bakışı seçersiniz.

## Bir ilişki, dört bakış

Bir bisikletli saatte sabit 15 km gidiyor. @fig:prp-four içindeki resim bu ilişkiyi dört bakışla gösteriyor.

::: figure fig:prp-four {fig=s9-prp-four width=1}
Bir ilişki dört bakışla. Sözle: her saat için 15 km. Tabloyla: $(1, 15)$, $(2, 30)$, $(3, 45)$ ve $(4, 60)$ ikilileri. Denklemle: $d = 15 \times t$. Grafikle: orijinden ve $(1, 15)$ noktasından geçen bir doğru.
:::

$k = 15$ sabiti her bakışta vardır. Sözel anlatımda, bir birim için olan miktardır. Tabloda, her sütunun $y \div x$ değeridir. Denklemde, $x$ ile çarpılan sayıdır. Grafikte, doğrunun $x = 1$ üzerindeki yüksekliğidir.

| bakış | $k$'yi bulmak için | ne görürsünüz |
| --- | --- | --- |
| sözel | bir birim için miktar | “her saat için 15 km” |
| tablo | herhangi bir sütunda $y \div x$ | $30 \div 2 = 15$ |
| denklem | $x$'in önündeki sayı | $d = 15 \times t$ |
| grafik | $x = 1$ üzerindeki yükseklik ya da herhangi bir noktada $y \div x$ | $(1, 15)$ |

## Aynı ikililer, farklı resimler

Bir çift sayı doğrusu ile bir grafik aynı ikilileri gösterir. Çift sayı doğrusunda her ikili, üst doğrudaki bir çentiğin alt doğrudaki bir çentiğin üstünde durmasıdır. Grafikte her ikili bir noktadır. @fig:prp-same-pairs içindeki resim bisikletlinin ikililerini iki biçimde gösteriyor.

::: figure fig:prp-same-pairs {fig=s9-prp-same-pairs width=1}
Bisikletlinin ikilileri iki resimde. (a) 0, 1, 2 ve 4 saatin 0, 15, 30 ve 60 km üzerinde durduğu bir çift sayı doğrusu. (b) Aynı ikililer bir ızgara üzerinde noktalar olarak. Üst doğrudaki eşit adımlar alt doğruda da eşit adımlardır, grafikte sağa doğru eşit adımlar eşit miktarda yükselir.
:::

Böylece bu cildin bütün araçları doğru orantı için işe yarar: oran tablosu, çift sayı doğrusu, birim oran, denklem ve grafik. @prop:dnl-same-ratio kuralı, $y = k \times x$ kuralıyla aynıdır.

## Dört bakışla çözmek

::: example ex:prp-fuel (Yolculuk için yakıt)
Bir araba sabit bir oranla her 100 km için 6 L yakıt harcıyor. 350 km için ne kadar yakıt harcar? 45 L ile ne kadar yol gider?

Yakıt, yolla doğru orantılıdır. Denklem bakışıyla: her km için $k = 6 \div 100 = 0.06$ L olur, yani yakıt $f = 0.06 \times d$ ile bulunur. 350 km için $f = 0.06 \times 350 = 21$ L olur. 45 L için $d = 45 \div 0.06 = 750$ km olur.

Tablo bakışıyla: 100 km ve 6 L. İkisini de 3.5 ile çarpın: 350 km ve 21 L. 45 L bulmak için 6 L'yi 7.5 ile çarpın, böylece yol $7.5 \times 100 = 750$ km olur.
:::

::: example ex:prp-table-gaps (Bir tabloyu doldurun)
$y$, $x$ ile doğru orantılıdır. Tabloyu doldurun: $x$ değerleri 2, 5, ?, 12 ve $y$ değerleri 7, ?, 28, ?.

$k = 7 \div 2 = 3.5$. $x = 5$ için $y = 3.5 \times 5 = 17.5$. $y = 28$ için $x = 28 \div 3.5 = 8$. $x = 12$ için $y = 3.5 \times 12 = 42$.
:::

::: example ex:prp-story (Bir hikâye yazın)
$y = 2.5 \times x$ denklemi için bir hikâye yazın.

Bir hikâye: bir şişede 2.5 L meyve suyu var, $x$ şişe sayısı ve $y$ litre cinsinden meyve suyu. 4 şişede $2.5 \times 4 = 10$ L olur. Başka bir hikâye: bir araba her dakika 2.5 km gidiyor.
:::

::: pitfall pit:prp-graph-scale (Grafiğin ölçeklerini okuyun)
Leo bir grafikte $(2, 30)$ noktasını okuyor ve $k = 2 \div 30$ diyor. $x$'i $y$'ye bölmüş. $y$'nin $x$'e göre sabiti $y \div x = 30 \div 2 = 15$'tir. Büyüklüğü kontrol edin: doğru, sağa doğru her 1 birimlik adımda 15 yükselir, bu yüzden $k$ küçük bir sayı değil, 15'tir.
:::

::: check chk:prp-four
1. Bir dükkân kumaşın metresini 8 liraya satıyor. Denklemi yazın, 1, 2, 5 ve 10 m için bir tablo yapın ve grafiğin doğrusunun 1 m üzerinde nereden geçtiğini söyleyin.
2. $y$, $x$ ile doğru orantılıdır ve $x = 16$ iken $y = 12$'dir. $x = 4$, 8, 20 ve 40 için bir tablo doldurun.
3. $y = 0.5 \times x$ için bir hikâye yazın.
:::
