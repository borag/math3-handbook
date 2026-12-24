---
title: Açı çizin ve tahmin edin
source: content/S7-shapes-area-and-volume/02-measuring-angles/03-prot-drawing.md
source_hash: "cc34dbaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açıölçerle istediğiniz büyüklükte bir açı da çizebilirsiniz. Ölçmeden ya da çizmeden önce yapılan iyi bir tahmin, hataları yakalamanıza yardım eder. Bu kısımda ikisini de yapacaksınız.

## Üç adımda bir açı çizin

Kim $65^\circ$ büyüklüğünde bir açı çizmek istiyor. @fig:prot-draw-steps onun adımlarını gösteriyor.

::: figure fig:prot-draw-steps {fig=s7-prot-draw-steps width=1}
$65^\circ$ büyüklüğünde bir açıyı çizmenin üç adımı. (1) Bir kolu çizin ve köşe V'yi işaretleyin. (2) Açıölçeri kolun üzerine, merkez işareti V'de olacak şekilde koyun ve 65'te bir nokta yapın. (3) V'yi noktayla birleştirin.
:::

1. Cetvelle bir kol çizin. Bir ucunu bir noktayla işaretleyin: bu uç köşe V'dir.
2. Merkez işaretini V'ye, taban çizgisini de kola koyun. Kolun üzerindeki 0'ı bulun ve onun halkasını 65'e kadar izleyin. Açıölçerin kenarında küçük bir nokta yapın.
3. Açıölçeri kaldırın. V'yi cetvelle noktayla birleştirin. Açıyı işaretleyin ve $65^\circ$ yazın.

Son olarak açınızı kontrol edin. Açı dar olmalı: dik açıdan biraz küçük, onun yarısından büyük. Geniş bir açı görüyorsanız yanlış halkayı izlemişsiniz demektir.

::: example ex:prot-draw-140 (Geniş bir açı çizin)
Eren $140^\circ$ büyüklüğünde bir açı çiziyor. Kolu V'nin soluna çiziyor, bu yüzden koldaki 0 dış halkaya aittir. Dış halkayı 140'a kadar izliyor, bir nokta yapıyor ve onu V ile birleştiriyor. Açı geniştir, dik açıdan büyüktür. $140^\circ$'lik bir açının olması gerektiği gibi geniş açıdır.
:::

## Önce tahmin edin

Bir inşaatçı, bir marangoz ve bir pilot bütün gün açı tahmin eder. İyi tahmin etmek için birkaç açıyı aklınızda tutun. @fig:prot-benchmarks bu açıları gösteriyor.

::: figure fig:prot-benchmarks {fig=s7-prot-benchmarks width=1}
Hatırlanacak açılar: $30^\circ$, $45^\circ$, $60^\circ$, $90^\circ$, $120^\circ$ ve $150^\circ$.
:::

- $90^\circ$, bir sayfanın köşesidir. Köşeyi ortadan katlarsanız $45^\circ$ elde edersiniz.
- $60^\circ$, @fig:prot-sixty içindeki gibi üç kenarı eşit olan bir üçgenin köşesidir. $30^\circ$ onun yarısıdır.
- $120^\circ$, $90^\circ$'den $30^\circ$ fazladır. $150^\circ$, doğru açıdan $30^\circ$ eksiktir.

Bir açıyı tahmin etmek için şunu sorun: dik açıdan küçük mü, büyük mü? $45^\circ$'ye mi yoksa $90^\circ$'ye mi daha yakın? Sonra bir sayı söyleyin ve ne kadar yaklaştığınızı görmek için ölçün.

## Doğru açıdan büyük açılar

Aynı noktadan çıkan iki kol iki açı oluşturur: içeride küçük bir açı, dışarıda büyük bir açı. @fig:prot-reflex içindeki (a) resminde iç açı $60^\circ$'dir. İki açı bir tam dönüş yapar, bu yüzden dış açı $360 - 60 = 300$ derecedir. $180^\circ$'den büyük ve $360^\circ$'den küçük açıya içbükey açı denir.

::: figure fig:prot-reflex {fig=s7-prot-reflex width=0.95}
(a) Kollar içeride $60^\circ$, dışarıda $300^\circ$ oluşturur. (b) $250^\circ$ çizmek için $110^\circ$ çizin ve açıyı dışarıda işaretleyin.
:::

Açıölçer yalnızca $180^\circ$'ye kadar gider. Bu yüzden içbükey bir açıyı ölçmek için iç açıyı ölçün ve onu $360^\circ$'den çıkarın. İçbükey bir açı çizmek için önce onu $360^\circ$'den çıkarın ve iç açıyı çizin.

::: example ex:prot-draw-250 (İçbükey bir açı çizin)
Canan $250^\circ$ büyüklüğünde bir açı istiyor. $360 - 250 = 110$ işlemini yapıyor. $110^\circ$ büyüklüğünde bir açı çiziyor ve dış açıyı, @fig:prot-reflex içindeki (b) resminde olduğu gibi büyük bir yayla işaretliyor. Büyük yay, $250^\circ$ büyüklüğündeki açıdır.
:::

::: pitfall pit:prot-which-arc (İki açıdan hangisi?)
İki kol her zaman iki açı oluşturur. Bir açının büyüklüğünü yazarken kolların arasına, kastettiğiniz tarafa küçük bir yay çizin. Yay olmazsa okuyan kişi öbür açıyı anlayabilir.
:::

## Oyun: En yakın tahmin

İki ya da üç oyuncu için bir oyun. Bir açıölçere, bir kurşun kaleme ve @fig:prot-game içindeki kartlara ihtiyacınız var. Daha fazla kart yapın: küçük bir karta herhangi bir açı çizin ve üzerine bir harf yazın, ama sayı yazmayın.

::: figure fig:prot-game {fig=s7-prot-game width=1}
Oyun için dört kart; her birinde bir açı ve bir harf var: P, Q, R ve S.
:::

1. Kartları karıştırın ve yüzü aşağı gelecek şekilde koyun.
2. Bir kartı çevirin. Her oyuncu, açıölçer kullanmadan, o kartın açısı için bir tahmin yazar.
3. Bir oyuncu açıyı ölçer. Diğerleri okunan değeri kontrol eder.
4. Tahmini en yakın olan oyuncu bir puan alır. Tahmin gerçek değerden en çok $5^\circ$ farklıysa o oyuncu iki puan alır.
5. 10 karttan sonra en çok puanı olan oyuncu kazanır.

Oyunu zorlaştırmak için içbükey açıları da kullanın ya da aşağıya bakan açılarla oynayın.

::: check chk:prot-drawing
1. $75^\circ$ büyüklüğünde bir açı çizin. Dar mı, geniş mi?
2. İki kol arasındaki iç açı $130^\circ$'dir. Dış açı kaç derecedir?
3. $300^\circ$ büyüklüğünde bir açı elde etmek için önce hangi açıyı çizersiniz?
:::
