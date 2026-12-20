---
title: Notlar
source: content/A1-linear-algebra/06-linear-maps/notes.md
source_hash: "9f483705"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Matrisler matematiğe, doğrusal dönüşümleri yazmanın kısa bir yolu olarak girdi. 1858'de Arthur Cayley, $x' = ax + by$, $y' = cx + dy$ biçimindeki bir doğrusal yerine koymayı yalnızca katsayı tablosuyla yazdı. İki tablonun çarpımını, bir yerine koymayı ötekinin ardından yaparak buldu. Bu, standart tabanlar için @thm:composition-matrix teoremidir [@cayley1858]. Böylece matrislerin çarpımı, ilk günden beri dönüşümlerin bileşkesi olarak tanımlandı. Yalnız bu dönüşümler bir uzay üzerindeki fonksiyonlar olarak değil, formüller olarak yazılıyordu.

Giuseppe Peano 1888'de, gerçek bir vektör uzayı için ilk aksiyomları doğrusal sistem adıyla verdi [@peano2000]. Aynı kitapta bu sistemler arasındaki doğrusal dönüşümleri tanımladı ve onlara dağılımlı işlemler adını verdi. Bir sistemden ötekine giden dönüşümlerin yine bir doğrusal sistem oluşturduğunu, yani @sec:maps-and-examples kısmındaki $\mathcal{L}(V, W)$ uzayını belirtti. O dönemde az sayıda matematikçi kitabının bu bölümünü okudu. Doğrusal dönüşümlere soyut bakış, standart derse çok daha sonra, vektör uzayı aksiyomlarıyla birlikte eleman [@moore1995].

Homojen koordinatlar on dokuzuncu yüzyılın projektif geometrisinden gelir. Orada bir düzlemin sonsuzdaki noktalarını, @sec:graphics kısmındaki gibi, son elemanı 0 olan vektörler olarak verirler. Bilgisayar grafikleri bunları 1960'larda benimsedi, çünkü bir modelden ekrana giden her adımı bir matris çarpımına dönüştürürler. [@foley1990, Bölüm 5] dönüşümlerin tamamını bu biçimde verir.

## Buradan nereye

Bölüm 7, @thm:invertible-matrix teoremindeki listeye determinantı ekler ve benzer matrislerin aynı determinanta sahip olduğunu gösterir. Böylece sonlu boyutlu bir uzaydaki her operatörün, izi olduğu gibi bir determinantı da vardır. Bölüm 8, bir operatörün matrisinin köşegen olduğu bir taban arar. @fig:two-bases-one-map içindeki dönüşüm de böyledir. Bu tabanın vektörleri özvektörlerdir ve @eq:change-of-basis ilişkisi $A = PDP^{-1}$ olur. Bölüm 9, bunu yürüyüşler ve Markov zincirleri için $A^k$ kuvvetlerini hesaplamakta kullanır. Bölüm 10 uzunlukları ve açıları ekler. Taban değiştirme, $P^{-1} = P^{\mathsf T}$ olan ortonormal tabanlarda en sade hâlini alır. Bölüm 12, her simetrik matrisin böyle bir ortogonal $P$ ile bir köşegen matrise benzer olduğunu gösterir.

Rank-sıfırlık teoremi pek çok biçimde geri döner. Diferansiyel denklemler teorisinde bir doğrusal denklemin çözümlerini sayar. Kodlar teorisinde bir kodun uzunluğunu kontrollerinin sayısıyla ilişkilendirir. Topolojide aynı sayım, bir doğrusal dönüşüm zinciri boyunca yapıldığında bir yüzeyin Euler karakteristiğini verir.

@sec:graphics kısmındaki perspektif matrisi, her görüntü işleyicinin kullandığı izdüşümdür. Görüntü işleyicinin çizdiği en yakın ve en uzak derinlik için iki sayı daha vardır. Bilgisayarların ve telefonların grafik kartları, $4 \times 4$ matrisleri dört elemanlı vektörlerle saniyede milyarlarca kez çarpmak için yapılmıştır.

## Başka kitaplar

[@axler2024, Bölüm 3], soyut uzaylar arasındaki doğrusal dönüşümleri büyük bir özenle ele alır, rank-sıfırlık teoremini bizim gibi ispatlar ve bir dönüşümün matrisini iki tabanda tanımlar. Gösterimi $\mathcal{M}(T)$'dir. [@halmos1958, Bölüm 2], sonlu boyutlu uzayların doğrusal dönüşümlerinin klasik anlatımıdır. Taban değiştirmeyi ve benzerliği de içerir. [@treil2026, Bölüm 1 ve 2], bu kitap gibi bir dönüşümün matrisini $[T]_{\mathcal{C}\mathcal{B}}$ diye yazar ve koordinat değişimini aynı biçimde verir. [@strang2023, Bölüm 8], türevler ve integrallerle birlikte doğrusal dönüşümlerin ve matrislerinin birçok örneğini verir. Grafikler için [@foley1990, Bölüm 5 ve 6], üç boyutta görüntülemenin dönüşümlerini ve izdüşümlerini ele alır. [@hornjohnson2013, Kısım 0.4], @exr:sylvester-rank içindeki eşitsizlikle birlikte rank hakkındaki bilgileri toplar. Bu kitabın Lean kütüphanesi Mathlib [@mathlib2026] üzerine kuruludur. Mathlib'de doğrusal dönüşümler `V →ₗ[K] W` tipidir.
