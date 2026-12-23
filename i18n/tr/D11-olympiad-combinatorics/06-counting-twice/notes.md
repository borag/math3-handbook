---
title: Notlar
source: content/D11-olympiad-combinatorics/06-counting-twice/notes.md
source_hash: "61ed95ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün üç olimpiyat problemi üç Uluslararası Matematik Olimpiyatı'ndan gelir. 1987'de Havana'da yapılan 28. olimpiyatın 1. problemi, @prop:dbc-fixed-points içindeki sabit noktalar üzerinden alınan toplamdır [@imo1987]. 1989'da Braunschweig'da yapılan 30. olimpiyatın 3. problemi, @exr:dbc-imo1989 içindeki eşit uzaklıklar problemidir [@imo1989]. 1998'de Taipei'de yapılan 39. olimpiyatın 2. problemi, jüri üyeleri problemidir [@imo1998]. Üçünün de iki yoldan sayma ile kısa çözümleri, onsuz ise daha uzun çözümleri vardır.

Fano düzlemi, 1892'de yedi noktalı bir geometriyi tanımlayan G. Fano'nun adını taşır. Hangi düzenli küme sistemlerinin var olduğu sorusu, @exr:dbc-steiner içindeki üçlü sistemleri için 1840'lı ve 1850'li yıllarda T. P. Kirkman ve J. Steiner'a kadar uzanır. Kirkman, o alıştırmadaki koşulların aynı zamanda yeterli olduğunu gösterdi.

W. Mantel 1907'de, üçgeni olmayan bir çizgenin en çok $n^2/4$ ayrıtı olduğunu ispatladı. P. Turán 1941'de bu sınırı, verilen bir büyüklükte tam alt çizge içermeyen çizgelere genişletti. 4-döngüler için soru K. Zarankiewicz'in problemidir: 0 ve 1'lerden oluşan bir tabloda, 1'lerden oluşan 2'ye 2'lik bir blok bulunmuyorsa tabloda en çok kaç tane 1 olabilir? I. Reiman 1958'de @exr:dbc-bipartite-c4 içindeki sınırı bu bölümün sayımıyla ispatladı [@reiman1958]. T. Kővári, V. T. Sós ve P. Turán daha 1954'te, 1'lerden oluşan $t$'ye $t$'lik bir blok içermeyen tabloları, $t$ ayrıtlı yıldızları sayarak sınırlamıştı. Bu, @exr:dbc-kst içindeki yöntemdir [@kovari1954].

E. Sperner antizincirler üzerindeki sınırını 1928'de ispatladı [@sperner1928]. Maksimal zincirlerle yapılan ispat, D. Lubell'e aittir ve 1966'da tek sayfalık bir makalede yayımlanmıştır [@lubell1966]. K. Yamamoto 1954'te, L. D. Meshalkin 1963'te @thm:dbc-lym içindeki eşitsizliği birbirinden bağımsız olarak buldu ve eşitsizliğin adı bu üç adı birleştirir. P. Erdős, Chao Ko ve R. Rado teoremlerini 1938'de ispatladı ama ancak 1961'de yayımladı [@ekr1961]. G. O. H. Katona çemberle yapılan ispatı 1972'de buldu ve bu da yine iki sayfadır [@katona1972].

## Buradan nereye

Bölüm 9, çizgelerdeki dereceleri, üçgenleri ve yolları sayar, Mantel'in sınırına ve turnuvalara geri döner. D3 Bölüm 8, Mantel sınırının genel biçimi olan Turán teoremini ispatlar; D7 Bölüm 3 ise Zarankiewicz'in problemini ve Kővári, Sós ve Turán sınırını inceler. Bu sınırdaki $2 - 1/t$ üssünün $t = 2$ ve $t = 3$ için keskin olduğu bilinir, $t = 4$ durumu ise hâlâ çözülmemiştir. D7 Bölüm 6, antizincirleri, LYM eşitsizliğini ve Erdős-Ko-Rado teoremini küme aileleri teorisinin bir parçası olarak ele alır.

İki yoldan bir sayımı beklenen değer olarak okumak, D1 Bölüm 15'teki [[probabilistic-method|olasılıksal yöntemin]] ilk adımıdır. Bir ailenin rastgele bir zincir ya da rastgele bir çember üzerinde yer alan kümelerinin sayımı bir ortalamadır ve bir ortalama, niceliğin en çok ortalama kadar olduğu bir küme verir. Kısım 1'deki düzenli küme sistemleri blok tasarımlarıdır. Bölünebilirlik sınamalarını geçen bütün büyük $n$ için bunların varlığını P. Keevash 2014'te ispatladı.

## Başka kitaplar

[@aigner2018], Sperner teoreminin zincirlerle ve Erdős-Ko-Rado teoreminin Katona'nın çemberiyle ispatlarını ve 4-döngüsü olmayan çizgeler için sınırın yer aldığı, iki yoldan saymaya ayrılmış bir bölümü verir. [@engel1998] ve [@zeitz2017], iki yoldan saymayı olimpiyat problemleri için bir taktik olarak ele alır ve bu bölümün düzeyinde birçok alıştırma içerir.
