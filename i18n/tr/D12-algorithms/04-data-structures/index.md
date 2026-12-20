---
title: 'Veri yapıları: yığınlar, dengeli arama ağaçları ve özetleme'
source: content/D12-algorithms/04-data-structures/index.md
source_hash: "fdebf1d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1, 2, \dots, 1000$ anahtarlarını bir ikili arama ağacına bir kez artan sırayla, bir kez de rastgele bir sırayla ekleyin. @fig:dst-tree-heights her eklemeden sonra ağacın yüksekliğini gösteriyor. Artan sırada her yeni anahtar, sonuncunun sağ çocuğu olur ve ağaç, yüksekliği 999 olan bir yol olur. O zaman 1000 anahtarı için yapılan bir arama 1000 düğümü ziyaret eder. Rastgele bir sırada yükseklik küçük kalır: bu denemenin sonunda 19'dur. Her eklemeden sonra biçimini onaran bir AVL ağacı, sıralı anahtarlarda bile 9 yüksekliğine sahiptir.

::: figure fig:dst-tree-heights {fig=d12-dst-opening width=0.85}
$1, \dots, 1000$ anahtarlarının 1000 eklemesinin her birinden sonra bir arama ağacının yüksekliği, logaritmik ölçekte. Sıralı eklemeler sade bir arama ağacında bir yol verir ve $i$ anahtardan sonra yükseklik $i - 1$ olur. Rastgele eklemeler 19 yüksekliğinde biter. AVL ağacına sıralı eklemeler ise 9'da biten $\lfloor \log_2 i \rfloor$ yüksekliğini verir.
:::

Bir veri yapısı, bir programın gereksindiği işlemler hızlı olsun diye bir anahtar kümesini saklar. Bu bölüm önce işlemleri belirler: sözlük anahtar arar, ekler ve siler; öncelik kuyruğu en küçük anahtarı bulur ve çıkarır. Sonra üç yapı ailesi verir. Yığınlar her işlemi $O(\log n)$ adımda yapan bir öncelik kuyruğu oluşturur ve Dijkstra algoritmasını hızlandırır. Arama ağaçları anahtarları sıralı tutar. Rastgele girdilerde hızlıdır; dengeli arama ağaçları, yani AVL ağaçları ve kırmızı-siyah ağaçlar, bütün girdilerde hızlıdır. Özet tablosu anahtarların sırasından vazgeçer. Karşılığında bir arama beklenen değerde $O(1)$ adıma mal olur ve rastgele bir özet fonksiyonuyla bu, her anahtar kümesi için geçerlidir.

Bölüm, Bölüm 1'deki her maliyet türünü kullanır. Yığınlar ve dengeli ağaçlar en kötü durumda, rastgele arama ağacı ortalamada, özetleme ise rastgele bir özet fonksiyonu üzerinden beklenen değerde çözümlenir. İkiye katlanarak büyüyen tabloların amortize sınırları vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- soyut bir veri tipini bir veri yapısından ayırt etmek ve bölümdeki her yapı için sözlüğün ve öncelik kuyruğunun maliyetlerini vermek;
- bir ikili yığında bir anahtarı $O(\log n)$ adımda düşürmek, Dijkstra algoritmasını $O(m \log n)$ adımda çalıştırmak ve iki binom yığınını birleştirmek;
- bir ikili arama ağacında arama, ekleme ve silme yapmak ve rastgele bir arama ağacının ortalama derinliğini hesaplamak;
- bir arama ağacını döndürmek, $n$ düğümlü bir AVL ağacının yüksekliğinin $1.45 \log_2(n + 2)$'den küçük olduğunu ispatlamak ve ona en çok iki döndürmeyle ekleme yapmak;
- bir kırmızı-siyah ağacın kurallarını kontrol etmek, yükseklik sınırını ispatlamak ve onu bir 2-3-4 ağacı olarak okumak;
- zincirleme ya da doğrusal yoklamayla bir özet tablosu kurmak, bir özet fonksiyonu ailesinin evrensel olduğunu ispatlamak ve bir aramanın beklenen maliyetini sınırlamak.

## Ön koşullar

Bölüm 1'den kelime RAM'i (@def:amz-word-ram), en kötü durum ve amortize maliyeti (@def:amz-worst-case, @def:amz-amortized-cost), dinamik diziyi (@thm:amz-dynamic-array) ve beklenen maliyeti (@sec:amz-expected) bilmeniz gerekir. Bölüm 2'den ikili yığını (@def:srt-heap, @alg:srt-sift-down) ve hızlı sıralamanın beklenen maliyetini (@thm:srt-quicksort-expected) bilmeniz gerekir. D1'den [[rooted-tree|köklü ağaçlar]] ve ikili ağaçlar (@prop:tree-binary-count, @prop:tree-binary-height), Dijkstra algoritması (@alg:dijkstra), Binet formülüyle [[fibonacci-number|Fibonacci sayıları]] (@thm:binet), [[indicator-variable|gösterge değişkenleri]] ve beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gerekir. Bir $p$ asalı modülünde aritmetik @sec:dst-chaining içinde kullanılır: $a \not\equiv 0$ olan her $a$'nın $p$ modülünde bir tersi vardır.
