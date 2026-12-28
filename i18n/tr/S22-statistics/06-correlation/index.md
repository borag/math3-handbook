---
title: "Korelasyon"
source: content/S22-statistics/06-correlation/index.md
source_hash: "3e613a54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân soğuk içecek satıyor. Sıcak günlerde daha çok içecek satıyor. Sıcaklık ile satışlar arasındaki bu bağ ne kadar güçlü? @fig:crr-opening örnek verilerle 12 günü gösteriyor. Her gün bir noktadır: yatay eksende en yüksek sıcaklık, düşey eksende satılan içecek sayısı.

::: figure fig:crr-opening {fig=s22-crr-opening width=0.6}
12 günün en yüksek sıcaklığı ve satılan soğuk içecek sayısı (örnek veri). Noktalar soldan sağa doğru yükselir ve bir doğrunun yakınında durur.
:::

Noktalar soldan sağa doğru yükselir ve bir doğrunun yakınında durur. İkinci bir dükkân da sıcak günlerde daha çok içecek satabilir, ama onun noktaları hiçbir doğruya yakın olmayabilir. Noktaların bir doğruya ne kadar yakın olduğunu ve doğrunun yukarı mı aşağı mı gittiğini söyleyen tek bir sayıya ihtiyacımız var. Bu bölüm o sayıyı, yani $r$ korelasyon katsayısını, Bölüm 5'teki z puanlarından kurar. Şekildeki 12 gün için $r = 0.97$'dir.

::: note {for=teachers}
Kısım 1, bir saçılım grafiğinin biçimini sözle anlatır: yön, biçim ve güç. Kısım 2, $r$'yi z puanlarının çarpımlarının ortalaması olarak tanımlar ve elle hesap için ikinci bir formül verir. Kısım 3, $-1 \le r \le 1$ olduğunu, ancak ve ancak noktalar bir doğru üzerindeyse $r = \pm 1$ olduğunu ve birim değişiminin $r$'yi değiştirmediğini ispatlar. Kısım 4, $r$'nin görmediği şeyleri gösterir: eğrileri, tek bir uzak noktayı ve grupların ortalamalarını. Kısım 5, bir korelasyonun neden-sonuç ilişkisini niçin ispatlamadığını tartışır. Öğrenciler çoğu zaman $r = 0.5$ değerini “noktaların yarısı doğru üzerinde” diye okur. Onlardan $r = 0.5$ olan bir nokta bulutu çizmelerini ve onu @fig:crr-strength ile karşılaştırmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir saçılım grafiğini yönü, biçimi ve gücüyle anlatmak;
2. kısa bir çift listesinin $r$ korelasyon katsayısını z puanlarıyla ya da ikinci formülle hesaplamak;
3. $r$'nin $-1$ ile 1 arasında olduğunu, ancak ve ancak noktalar bir doğru üzerindeyse $r = \pm 1$ olduğunu ve birim değişiminin $r$'yi değiştirmediğini ispatlamak;
4. $r$'nin yalnızca bir doğruya yakınlığı ölçtüğünü açıklamak ve tek bir uzak noktanın etkisini bulmak;
5. grup ortalamalarının korelasyonunu kişilerin korelasyonundan ayırt etmek;
6. gözlemsel bir çalışmadaki korelasyonun neden-sonuç ilişkisini niçin ispatlamadığını açıklamak ve olası karıştırıcı değişkenleri söylemek.

## Başlamadan önce

Bölüm 3'ten bir listenin $\bar{x}$ ortalaması ve $n$ bölenli $\sigma$ standart sapması gerekir. Bölüm 5'ten z puanı (@def:zsc-score), onun ortalaması ve standart sapması (@prop:zsc-mean-sd) ve birim değişiminin etkisi (@prop:zsc-change) gerekir. Bölüm 1'den [[observational-study|gözlemsel çalışmalar]], [[confounding-variable|karıştırıcı değişkenler]] ve [[randomized-controlled-experiment|rastgele kontrollü deneyler]] gerekir. S14'ten [[scatter-plot|saçılım grafikleri]] ve [[trend-line|eğilim doğruları]], S20'den de toplam kuralları (@prop:sig-constant, @prop:sig-factor, @prop:sig-add) gerekir.
