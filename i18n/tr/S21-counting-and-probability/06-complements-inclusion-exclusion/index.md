---
title: "İstemediğinizi sayın: tümleyen ve içerme-dışlama"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/index.md
source_hash: "f1cd9f5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş arkadaş, Ayşe, Eren, Chi, Dan ve Eva, bir yılbaşı çekilişi yapıyor. Her arkadaş bir karta bir isim yazar, beş kart bir şapkaya girer ve her arkadaş bir kart çeker. Sonra her arkadaş kartında adı yazan kişiye küçük bir hediye alır. Bir arkadaş kendi adını çekerse çekiliş başarısız olur. Kartları çekmenin $5! = 120$ yolu vardır. Bunlardan kaçı başarısız olmaz?

::: figure fig:inx-opening {fig=s21-inx-opening width=0.9}
Bir yılbaşı çekilişi. Her arkadaştan çektiği karttaki isme bir ok gider. Bu çekilişte hiçbir arkadaş kendi adını çekmedi, bu yüzden çekiliş başarısız olmaz.
:::

Doğrudan saymak zordur. Ayşe'nin Ayşe'yi çekmediği, Eren'in Eren'i çekmediği ve beş arkadaşın hepsi için böyle sürdüğü çekilişleri istiyoruz. Her “değil” bazı çekilişleri eler ama elenen çekilişler birbiriyle çakışır. Bir çekiliş aynı anda hem Ayşe hem Eren için başarısız olabilir. Bu bölüm, böyle sayımlar için iki araç verir. Birinci araç, istemediğimiz durumları sayar ve bunları bütün durumlardan çıkarır. İkinci araç olan içerme-dışlama ilkesi, çakışan kümelerin birleşimini hiçbir durumu iki kez saymadan sayar. Bölümün sonunda iki araç birlikte cevabı verir: 120 çekilişin 44'ü başarısız olmaz.

::: note {for=teachers}
@sec:inx-complement bir kümenin tümleyenini sayar ve bunu bütünden çıkarır. Ayrıca iskambil elleriyle sık yapılan iki kez sayma hatasını ve bunun iki çaresini gösterir. @sec:inx-two Venn şemaları çizer ve iki kümenin birleşimi için kuralı ispatlar. @sec:inx-three üç küme için kuralı, her elemanın kaç kez sayıldığını sayarak ispatlar, sonra herhangi sayıda küme için içerme-dışlama ilkesini ifade eder ve ispatlar. @sec:inx-derange ilkeyi düzensiz sıralamaları, yani başarısız olmayan yılbaşı çekilişlerini saymak için kullanır. Bu bölümde sık yapılan hata, bir durumu iki kez saymaktır. Öğrencilerden, yöntemlerinin iki yolla verdiği bir nesneyi göstermelerini isteyin. Bulurlarsa yöntem fazla sayıyordur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. istediğiniz nesneleri, bütün nesneler eksi istemediğiniz nesneler olarak saymak;
2. bir yöntemin iki kez saydığı bir nesneyi bulmak ve yöntemi düzeltmek;
3. iki ya da üç kümenin Venn şemasını çizmek ve her bölgenin eleman sayısını yazmak;
4. iki ya da üç kümenin birleşimini içerme-dışlama ilkesiyle saymak;
5. $n$ nesnenin düzensiz sıralamalarını ve belirli sayıda nesnenin kendi yerinde olduğu sıralamaları saymak.

## Başlamadan önce

Bölüm 1'den [[multiplication-principle]], [[addition-principle]] ve bir kümenin [[school-subset|alt kümeleri]] gerekir. Bölüm 2'den [[n-factorial|faktöriyel]] $n!$, Bölüm 3'ten de [[binomial-coefficient-school|binom katsayıları]] $\binom{n}{k}$ gerekir. @sec:inx-three içindeki bir ispat, Bölüm 5'teki [[binomial-theorem-school|binom teoremini]] kullanır. S13, Bölüm 7'den bir olayın [[complementary-event|tümleyeni]], yani “A değil” olayı ve onun olasılığı $1 - P(A)$ gerekir. Bu bölüm aynı fikri sayımlar için kullanır.
