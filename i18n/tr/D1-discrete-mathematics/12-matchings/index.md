---
title: Eşlemeler
source: content/D1-discrete-mathematics/12-matchings/index.md
source_hash: "310bf996"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şirketin beş işçisi ve beş işi var ve her işçi işlerin yalnızca bir kısmını yapabiliyor. Hiçbir iş iki kez verilmeden her işçiye bir iş verilebilir mi? Bir hastane programı her yıl benzer bir soru sorar: binlerce genç doktor hastaneleri sıralar, hastaneler doktorları sıralar ve her doktor bir hastaneye gitmelidir. Bunlar eşlemeler hakkında sorulardır: eşleme, bir çizgenin ortak ucu olmayan ayrıtlarından oluşan bir kümedir. @fig:matching içindeki resim, işçilerden ve işlerden oluşan bir çizgeyi ve en büyük bir çift kümesini gösteriyor.

::: figure fig:matching {fig=d1-matching width=0.45}
Tarafları $X = \{x_1, \dots, x_5\}$ ve $Y = \{y_1, \dots, y_5\}$ olan bir iki parçalı çizge. Renkli dört ayrıt en büyük bir eşleme oluşturur. İçi boş $x_5$ ve $y_5$ köşeleri örtülmemiştir ve hiçbir eşleme on köşenin hepsini örtmez.
:::

Bu bölüm önce bir iki parçalı çizgenin ne zaman bir tarafı örten bir eşlemesinin olduğunu sorar. Hall teoremi cevabı verir: hiçbir köşe kümesinin komşu sayısı eleman sayısından az olmamalıdır. Sonra Kőnig teoremi, en büyük eşlemenin büyüklüğünün, bütün ayrıtlara değen en küçük köşe kümesinin büyüklüğüne eşit olduğunu söyler. Ayrıtları sırayla eşlemenin içinden ve dışından gelen yollar, hızlı bir algoritma ve bir eşlemenin en büyük olduğunun bir ispatını verir. İki tarafın da tercihleri olduğunda, Gale ve Shapley algoritması hiçbir iki kişinin bozmak istemediği çiftler bulur. Son kısım, herhangi bir çizgenin ne zaman bütün köşeleri örten bir eşlemesinin olduğunu söyleyen Tutte teoremini ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir çizgenin en büyük eşlemesini ve en küçük köşe örtüsünü bulmak ve birini kullanarak ötekinin en iyi olduğunu ispatlamak;
- Hall teoremini ifade etmek ve ispatlamak ve onu düzenli iki parçalı çizgeler ile Latin kareler için kullanmak;
- Kőnig teoremini ispatlamak;
- artırıcı yolları bulmak, Berge teoremini ispatlamak ve artırıcı yol algoritmasını çalıştırmak;
- Gale ve Shapley algoritmasını çalıştırmak ve onun bir kararlı eşleme verdiğini ispatlamak;
- bir çizgenin mükemmel eşlemesi olmadığını göstermek için Tutte koşulunu kullanmak.

## Ön koşullar

Bölüm 9'a ihtiyacınız var: çizgeler, iki parçalı çizgeler (@def:bipartite-graph) ve düzenli çizgeler (@def:graph-regular). Bölüm 10'dan yollar, döngüler ve bileşenler ile bir çizgenin ancak ve ancak uzunluğu tek sayı olan döngüsü yoksa iki parçalı olduğu olgusu gerekir (@thm:bipartite-odd-cycle). İspatlar F1'deki [[strong-induction|güçlü tümevarımı]] ve iki yoldan saymayı kullanır.
