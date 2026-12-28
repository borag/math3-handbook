---
title: "Gözlemsel çalışmalar ve karıştırıcı değişkenler"
source: content/S22-statistics/01-studies-experiments/04-sty-observational.md
source_hash: "3fafade4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çalışma 1000 yetişkini on yıl boyunca izliyor. Her gün kahve içenler, içmeyenlere göre belirli bir kalp hastalığına daha sık yakalanıyor. Kahve bu hastalığa neden oluyor mu? Çalışma bunu söyleyemez. Kimin kahve içeceğini çalışma seçmedi, insanlar kendileri seçti. Çok kahve içen insanlar başka bakımlardan da ötekilerden farklı olabilir, örneğin ne kadar sigara içtikleri bakımından.

## İzlemek ve yapmak

::: definition def:sty-observational (Gözlemsel çalışma)
Bir çalışma, bir uygulama gören denekleri (**deney grubu**) uygulama görmeyen deneklerle (**kontrol grubu**) karşılaştırır. Kimin hangi grupta olacağına araştırmacılar değil, deneklerin kendisi ya da başka bir etken karar veriyorsa bu çalışma bir **gözlemsel çalışma**dır. Araştırmacılar yalnızca gözlemler.
:::

Burada “uygulama”, etkisini bilmek istediğimiz herhangi bir durumdur: bir ilaç, bir beslenme düzeni ya da bir alışkanlık gibi. Bazı sorular yalnızca gözlemle incelenebilir: kimse insanları yirmi yıl sigara içmeye zorlayamaz. Gözlemsel çalışmalar, sigara içenlerin akciğer kanserinden içmeyenlere göre çok daha sık öldüğünü gösterdi [@freedman2007, Bölüm 2]. Bu çalışmalar güçlü bir ilişkiyi gösterebilir. Ama bir ilişki tek başına, hangisinin hangisine neden olduğunu ya da üçüncü bir şeyin ikisine birden neden olup olmadığını göstermez.

## Karıştırıcı değişkenler

::: definition def:sty-confounding (Karıştırıcı değişken)
Deney grubu ile kontrol grubu arasında farklı olan ve aynı zamanda yanıtla ilişkili olan bir değişkene, bu karşılaştırmanın **karıştırıcı değişken**i denir. Bu durumda onun etkisi, uygulamanın etkisiyle karışır.
:::

Sıradaki önerme, bir karıştırıcı değişkenin yoktan nasıl bir fark çıkarabileceğini gösteriyor. Her grubu iki düzeyli bir değişkene göre bölün, örneğin sigara içenler ve içmeyenler.

::: proposition prop:sty-rate-mix (Bir grubun oranı ağırlıklı bir ortalamadır)
Bir grupta üyelerin $a$ kesri bir değişkenin 1. düzeyinde, $1 - a$ kesri 2. düzeyinde olsun. Bir hastalığın oranı 1. düzeydeki üyeler arasında $q_1$, 2. düzeydekiler arasında $q_2$ ise bütün gruptaki oran şudur:
$$ a\, q_1 + (1 - a)\, q_2 . $$
İki grubun düzeyler içindeki oranları aynı $q_1$ ve $q_2$ ise ama 1. düzeydeki kesirleri $a$ ve $b$ ise genel oranları arasındaki fark $(a - b)(q_1 - q_2)$ olur.
:::

::: proof
Grubun $m$ üyesi olsun. 1. düzeyde $am$ üye vardır ve bunların $q_1 am$ tanesi hastadır. 2. düzeyde $(1 - a)m$ üye vardır ve bunların $q_2 (1 - a) m$ tanesi hastadır. Böylece grubun oranı $\frac{q_1 a m + q_2 (1 - a) m}{m} = a q_1 + (1 - a) q_2$ olur. İki grup için oranların farkı şudur:
$$ \big(a q_1 + (1 - a) q_2\big) - \big(b q_1 + (1 - b) q_2\big) = (a - b) q_1 - (a - b) q_2 = (a - b)(q_1 - q_2) . $$
:::

Fark, $a = b$ olduğunda ya da $q_1 = q_2$ olduğunda 0'dır. Yani iki düzeyli bir değişken, karşılaştırmayı ancak iki grupta eşit değilse ve aynı zamanda oranı değiştiriyorsa karıştırır. Bunlar @def:sty-confounding tanımının iki koşuludur.

::: example ex:sty-coffee (Kahve ve sigara)
Bu örnekteki sayılar gerçek veri değildir. Kahve içen 500 kişinin %60'ı sigara içiyor; diğer 500 kişinin %20'si sigara içiyor. Her iki grupta da sigara içenlerin %12'si, içmeyenlerin %4'ü hastalığa yakalanıyor. Yani her düzeyin içinde kahvenin hiçbir farkı yok. @prop:sty-rate-mix önermesine göre grupların oranları şunlardır:
$$ 0.6 \cdot \%12 + 0.4 \cdot \%4 = \%8.8 \quad\text{ve}\quad 0.2 \cdot \%12 + 0.8 \cdot \%4 = \%5.6 . $$
Bu, kahve içenlerden 44 hasta, ötekilerden 28 hasta demektir. Fark $(0.6 - 0.2)(\%12 - \%4) = 3.2$ yüzde puandır ve yalnızca sigaradan gelir. @fig:sty-confound iki grubu gösteriyor.
:::

::: figure fig:sty-confound {fig=s22-sty-confound width=1}
Hastalığın yüzde olarak oranları, örnek verilerle. Her sütunun genişliği, gruptaki sigara içenlerin ya da içmeyenlerin payıdır. Yüksekliği ise o kısımdaki orandır. Kesikli çizgi bütün grubun oranıdır.
:::

Bu örnekte karıştırıcı değişken bilindiği için sigara içenleri sigara içenlerle, içmeyenleri içmeyenlerle karşılaştırabiliriz. İyi gözlemsel çalışmalar, akıllarına gelen her karıştırıcı değişken için bunu yapar. Ama bir çalışma, hepsini düşündüğünden asla emin olamaz. Bilinmeyen bir değişken yine de gruplar arasında farklı olabilir.

::: pitfall pit:sty-association (İlişki, nedensellik değildir)
“X yapan insanlar daha sık Y oluyor” ifadesi “X, Y'ye neden olur” demek değildir. Üç soru sorun. Y, X'e neden olabilir mi? Üçüncü bir değişken ikisine birden neden olabilir mi? Gruplar, verilerinin toplanma biçimi bakımından farklı olabilir mi? Bölüm 6 bu konuya korelasyon katsayısıyla döner. Bölüm 11 ise düzeyler içindeki karşılaştırmanın ve genel karşılaştırmanın ters yönleri gösterdiği bir örnek sunar.
:::

::: example ex:sty-reverse (Etki hangi yönde?)
Bir anket, az uyuyan insanların daha fazla stres bildirdiğini buluyor. Stres kötü uykuya neden olabilir, kötü uyku strese neden olabilir ve uzun çalışma saatleri gibi üçüncü bir değişken ikisine birden neden olabilir. Bunları yalnızca bir değişkeni bilerek değiştiren bir çalışma birbirinden ayırabilir.
:::

::: check chk:sty-observational
1. @prop:sty-rate-mix önermesinde $a = 0.5$, $b = 0.1$, $q_1 = 0.2$ ve $q_2 = 0.05$ alın. İki genel oranı ve aralarındaki farkı bulun.
2. Bir çalışma, kahvaltı yapan çocukların daha iyi not aldığını buluyor. Olası bir karıştırıcı değişken söyleyin ve bunun @def:sty-confounding tanımının her iki koşuluna neden uyduğunu açıklayın.
3. 5000 kişinin beslenmesi ve sağlığı hakkındaki bir anket gözlemsel bir çalışma mıdır, yoksa bir deney midir? Neden?
:::
