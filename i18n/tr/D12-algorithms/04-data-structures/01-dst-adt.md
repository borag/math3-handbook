---
title: Soyut veri tipleri
source: content/D12-algorithms/04-data-structures/01-dst-adt.md
source_hash: "297ab0b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir isim kümesini tutan program, bir ismi aramalı, bir isim eklemeli ve bir isim silmelidir. Kümenin nasıl saklandığını bilmesi gerekmez. Bu kısım iki soruyu birbirinden ayırır: işlemler ne yapar ve bellekteki bir yapı bunları verilen bir maliyetle nasıl yapar.

## Arayüzler ve maliyetleri

::: definition def:dst-dictionary (Soyut veri tipi ve sözlük)
Bir durum kümesi ile bir işlem listesinin oluşturduğu bütüne **soyut veri tipi** (abstract data type) denir. Her işlem, bir yöntemle değil, sonucu ve durum üzerindeki etkisiyle verilir. Bir **sözlük** (dictionary) için durumlar, bir anahtar ile bir değerden oluşan $(k, v)$ çiftlerinin sonlu $S$ kümeleridir ve her anahtar için en çok bir çift vardır. İşlemleri şunlardır:

- Search($k$): $(k, v) \in S$ ise $v$ değerini döndürün, $S$ içinde $k$ anahtarlı bir çift yoksa “yok” döndürün;
- Insert($k, v$): $k$ anahtarlı çift varsa onu kaldırın ve $(k, v)$ çiftini $S$ kümesine ekleyin;
- Delete($k$): $k$ anahtarlı çift varsa onu kaldırın.

Anahtarlar tam sıralı bir kümeden geliyorsa, sıralı bir sözlükte Min, Max, Successor($k$) ve Predecessor($k$) işlemleri de bulunur.
:::

::: lean def:dst-dictionary
:::

Bir veri yapısı bir soyut veri tipini gerçekler: durumu kelime RAM belleğinde (@def:amz-word-ram) saklar ve her işlem için bir yöntem verir. Aynı tip için iki yapının maliyetleri farklı olabilir. Saklanan anahtar sayısına $n$ deriz.

Önce üç basit tip gelir. [Yığıt]{.idx} için Push ve Pop işlemleri vardır ve Pop, en son eklenen öğeyi çıkarır. [Kuyruk]{.idx} için Enqueue ve Dequeue işlemleri vardır ve Dequeue, ilk eklenen öğeyi çıkarır. @alg:amz-dynamic-array içindeki dinamik dizi, her işlem için $O(1)$ amortize adımla bir yığıt verir ve iki yığıt bir kuyruk verir (@alg:amz-two-stack-queue). [Bağlı liste]{.idx} her öğeyi, bir sonraki öğenin adresiyle birlikte bir bellek bloğunda saklar. Bilinen bir öğenin yanına öğe ekler ya da oradan öğe çıkarır ve bunu $O(1)$ adımda yapar, ama $i$. öğeye ancak $i$ adım sonra ulaşır. Bir dizi $i$. öğeye tek adımda ulaşır, ama ortaya bir öğe eklemek en çok $n$ öğeyi kaydırır.

::: definition def:dst-priority-queue (Öncelik kuyruğu)
Sonlu bir öğe kümesi saklayan ve her $v$ öğesinin tam sıralı bir kümeden bir $\kappa(v)$ anahtarı olduğu soyut veri tipine **öncelik kuyruğu** (priority queue) denir. İşlemleri şunlardır:

- Insert($v, k$): $\kappa(v) = k$ olacak biçimde $v$ öğesini ekleyin;
- Min: en küçük anahtarlı bir öğeyi döndürün;
- ExtractMin: en küçük anahtarlı bir öğeyi kaldırın ve döndürün;
- DecreaseKey($v, k$): kuyruktaki bir $v$ öğesi ve $k \le \kappa(v)$ için $\kappa(v) = k$ yapın.

Birleştirilebilir bir öncelik kuyruğunda Union($Q_1, Q_2$) işlemi de bulunur. Bu işlem, iki kuyruğun öğelerini içeren tek bir kuyruk döndürür.
:::

::: lean def:dst-priority-queue
:::

DecreaseKey, öğenin anahtarını değil, $v$ öğesinin kendisini adlandırır. Bu yüzden yapı, her öğe için tuttuğu bir işaretçi ya da indis aracılığıyla $v$ öğesini anahtarla arama yapmadan bulabilmelidir. Bir sözlük de en küçük anahtarı bulabilir, ama bir öncelik kuyruğu bir sözlükten daha azına ihtiyaç duyar ve daha hızlı olabilir.

## Maliyet tablosu

Aşağıdaki tablo, bu bölümün yapıları için her işlemin en kötü durum maliyetini verir. Sıralı dizi ikili aramayla arar ve yığın, Bölüm 2'deki ikili yığındır. Özet tablosunun maliyetleri, özet fonksiyonunun rastgele seçimi üzerinden beklenen maliyetlerdir. Tablo ikiye katlanarak büyüdüğü için Insert maliyetleri ayrıca amortizedir.

| Yapı | Search | Insert | Delete | Min | Kısım |
| --- | --- | --- | --- | --- | --- |
| sırasız dizi | $O(n)$ | $O(1)$ | $O(n)$ | $O(n)$ | |
| sıralı dizi | $O(\log n)$ | $O(n)$ | $O(n)$ | $O(1)$ | |
| ikili yığın | $O(n)$ | $O(\log n)$ | $O(\log n)$ | $O(1)$ | @sec:dst-priority-queues |
| yüksekliği $h$ olan arama ağacı | $O(h)$ | $O(h)$ | $O(h)$ | $O(h)$ | @sec:dst-bst |
| AVL ya da kırmızı-siyah ağaç | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | @sec:dst-avl, @sec:dst-red-black |
| özet tablosu | $O(1)$ | $O(1)$ | $O(1)$ | $O(n)$ | @sec:dst-chaining, @sec:dst-open-addressing |

Hiçbir yapı her sütunda en iyisi değildir. Özet tablosu en hızlı sözlüktür, ama bir sıra tutmaz, bu yüzden Min ve Successor $O(n)$ adıma mal olur. Dengeli bir ağaç, sıralı sözlüğün bütün işlemlerini $O(\log n)$ adımda verir. Bir yığın en küçüğü tek adımda bulur ve DecreaseKey işlemini $O(\log n)$ adımda yapar, ama arama yapamaz. Hangi yapının seçileceğini programın kullandığı işlemler belirler.

::: pitfall pit:dst-change-key (Saklanan bir anahtar değişmemelidir)
Bu bölümdeki her yapı bir çifti anahtarına göre yerleştirir: arama ağacı anahtarların sırasına göre, özet tablosu özet değerine göre. Bir program saklanan bir çiftin anahtarını yerinde değiştirirse, çift artık yanlış yerdedir. Yeni anahtar için yapılan arama başarısız olur, eski anahtar için yapılan arama da başarısız olur. Bir anahtarı değiştirmek için çifti silin ve yeni anahtarla yeniden ekleyin. Öncelik kuyruğu farklıdır: DecreaseKey ayrı bir işlemdir ve öğeyi yerinden oynatır.
:::

::: check chk:dst-adt
1. Bir program $n$ anahtar ekliyor, sonra $n$ kez, henüz kaldırmadığı en küçük anahtarı soruyor. Tablonun hangi satırı en iyisidir ve toplam maliyet nedir?
2. Sırasız bir dizi neden $O(1)$ adımda ekleme yapar, ama Delete neden $O(n)$ adıma mal olur?
3. Bir sözlükte $\{(3, a), (5, b)\}$ var. Insert($3, c$), Delete($4$) ve Insert($4, d$) işlemlerinden sonraki durumu yazın.
:::
