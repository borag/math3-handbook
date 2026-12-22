---
title: Gerçek sayılar
source: content/N1-calculus/01-real-numbers/index.md
source_hash: "cff8e455"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda sayı doğrusu dolu bir çizgidir. Çizginin her noktası bir sayıdır ve her sayı bir noktadır. Rasyonel sayılar, yani $p/q$ biçimindeki kesirler, doğruyu doldurur gibi görünür: herhangi ikisinin arasında bir üçüncüsü vardır ve @fig:reals-number-line içindeki resim, bunların doğrunun her parçasına yığıldığını gösteriyor. Ama boşluklar bırakırlar. Birim karenin köşegeninin uzunluğu $\sqrt{2}$'dir ve karesi 2 olan bir kesir yoktur. 1.414 civarını büyütün: $\sqrt{2}$'nin iki yanında ona istediğiniz kadar yakın kesirler bulursunuz, ama tam $\sqrt{2}$'de hiçbiri yoktur.

::: figure fig:reals-number-line {fig=n1-number-line width=1}
Doğal sayılar, tam sayılar ve rasyonel sayılar aynı doğru üzerinde. Paydası 8'e kadar olan rasyonel sayılar şimdiden dolu bir çizgi gibi görünür. $[1.40, 1.43]$ aralığının büyütülmüş görüntüsü, paydası 60'a kadar olan rasyonel sayıları gösterir: bunlar $\sqrt{2}$'ye iki yandan yaklaşır ve hiçbiri $\sqrt{2}$ değildir.
:::

Analiz boşluksuz bir doğruya ihtiyaç duyar. Bir limit, bir denklemin kökü, bir eğrinin altındaki alan: her biri bir sürecin yaklaştığı bir sayıdır. Bu sayı eksik olabiliyorsa süreç işe yaramaz. Bu bölüm gerçek sayıları bütün kitap için bir kez belirler. Kurallarını aksiyomlar olarak sıralarız: aritmetik kuralları, sıralama kuralları ve tamlık aksiyomu. Son kural doğrunun boşluğu olmadığını söyler. Okulda kullandığınız, gerçek sayı doğrusuyla ilgili her olgu bu kurallardan çıkar. Analizin en çok kullandığı olguları ispatlarız: üçgen eşitsizliği, Arşimet özelliği, rasyonel sayıların yoğunluğu, $\sqrt{2}$'nin ve her $n$. dereceden kökün varlığı. Sonra gerçek sayıların bir dizi olarak sıralanamayacağını gösteririz ve gerçek sayıların rasyonel sayılardan nasıl kurulabileceğini özetleriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tam ve sıralı bir cismin aksiyomlarını ifade etmek ve eşitsizliklerin ve mutlak değerlerin kurallarını bunlardan ispatlamak;
- bir sayı kümesinin supremumunu ve infimumunu bulmak ve cevabınızı yaklaşım özelliğiyle ispatlamak;
- $1/n < \varepsilon$ olan bir $n$ tam sayısını ve iki gerçek sayı arasında bir rasyonel sayıyı bulmak için Arşimet özelliğini kullanmak;
- $\sqrt{2}$'nin ve pozitif bir sayının her $n$. dereceden kökünün var olduğunu ispatlamak ve bunları ikiye bölme yöntemiyle hesaplamak;
- bir sayının yerini belirlemek için iç içe aralıkları kullanmak ve bunlarla gerçek sayıların sayılamaz olduğunu ispatlamak;
- gerçek sayıların rasyonel sayılardan nasıl kurulduğunu ana hatlarıyla açıklamak.

## Ön koşullar

Bu bölüm, ispatlar üzerine olan yardımcı cilt F1'in dilini kullanır. [[set>|küme]]leri ve [[function>|fonksiyon]]ları, niceleyicileri ve değillemelerini (F1, Bölüm 2) ve çelişkiyle ispatı (F1, Bölüm 3) bilmeniz gerekir. Ayrıca bir sıralamada üst sınırları ve en küçük üst sınırları (F1, Bölüm 6), tümevarımı ve doğal sayıların iyi sıralanmasını (F1, Bölüm 7) ve sayılabilir kümeleri (F1, Bölüm 10) bilmeniz gerekir. F1, Bölüm 11 rasyonel sayıları tam sayılardan kurar ve bunlardaki, @sec:rationals-not-enough kısmında hatırlatılan boşluğu bulur. Okuldan kesirleri, kuvvetleri ve sayıları bir doğru üzerinde çizme alışkanlığını bilmeniz gerekir. Bu kitabın tamamında olduğu gibi, doğal sayılar $\mathbb{N} = \{0, 1, 2, \dots\}$ 0'dan başlar.
