---
title: Yanlı örneklemler
source: content/S13-data-and-chance/06-samples/02-smp-bias.md
source_hash: "f948d255"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo, 7. sınıf öğrencilerinin ne kadar kitap okuduğunu da öğrenmek istiyor. Öğle arasında kütüphaneye gidiyor, orada bulduğu 7. sınıftan 10 öğrenciye soruyor ve haftada 134.5 dakikalık bir aritmetik ortalama buluyor. Mai daha sonra 7. sınıfın 60 öğrencisinin hepsine soruyor ve onların aritmetik ortalaması 70 dakika çıkıyor. @fig:smp-bias neyin yanlış gittiğini gösteriyor.

::: figure fig:smp-bias {fig=s13-smp-bias width=1}
7\. sınıfın 60 öğrencisinin okuma süreleri. Dolu noktalar kütüphanedeki 10 öğrencidir. Onların aritmetik ortalaması olan 134.5 dakika, 60 öğrencinin tamamının aritmetik ortalaması olan 70 dakikanın çok üstündedir.
:::

Öğle arasını kütüphanede geçiren öğrenciler çoğu öğrenciden daha fazla okur. Leo'nun seçme yolu çoğunlukla meraklı okurları buldu, bu yüzden cevabı olması gerekenden yüksek çıktı.

## Bazı üyeleri kayıran bir seçme yolu

::: definition def:smp-biased (Yanlı örneklem) {lean="none: the school word for a sample whose way of choosing favours some members of the population, so that its results tend to be too high or too low"}
Seçilme yolu evrenin bazı üyelerini öbürlerine göre kayırıyorsa ve bu yüzden sonuçları çoğunlukla olması gerekenden yüksek ya da düşük çıkıyorsa bu örnekleme **yanlı örneklem** denir.
:::

Yanlılık, seçme yolunun bir özelliğidir. Çoğu zaman yanlı örneklem veren bazı yollar şunlardır:

- ulaşması kolay kişilere sormak, örneğin arkadaşlara ya da tek bir yerdeki öğrencilere;
- kişilerin cevap vermeyi kendilerinin seçmesine izin vermek, örneğin bir internet sitesindeki oylamada olduğu gibi, çünkü en çok ilgilenenler en çok cevap verir;
- soruyla bağlantılı bir yerde ya da zamanda sormak, örneğin bisiklet hakkında bisiklet parkında sormak.

Evrenin tek bir bölümünden alınan örneklem neden bu kadar yanıltıcıdır? Sıradaki önerme, bir evrenin aritmetik ortalamasının parçalarının aritmetik ortalamalarından nasıl oluştuğunu gösterir.

::: proposition prop:smp-parts (İki parçadan oluşan bir evrenin aritmetik ortalaması)
Bir evren, $N_1$ ve $N_2$ üyeli iki parçadan oluşuyor. Bazı verilerin aritmetik ortalaması birinci parçada $m_1$, ikinci parçada $m_2$'dir. O zaman bütün evrenin aritmetik ortalaması
$$
m = \frac{N_1 \times m_1 + N_2 \times m_2}{N_1 + N_2},
$$
olur ve $m$, $m_1$ ile $m_2$'nin küçüğünden büyüğüne kadar olan aralıktadır.
:::

::: proof
Birinci parçanın değerlerinin toplamı $N_1 \times m_1$, ikinci parçanın değerlerinin toplamı $N_2 \times m_2$'dir. Bütün evrenin $N_1 + N_2$ üyesi vardır, bu yüzden aritmetik ortalaması, bütün değerlerin toplamının $N_1 + N_2$'ye bölümüdür. Bu da formülü verir. $m_1 \leq m_2$ olsun. O zaman $N_1 \times m_1 + N_2 \times m_2$ en az $N_1 \times m_1 + N_2 \times m_1 = (N_1 + N_2) \times m_1$ kadardır ve en çok $(N_1 + N_2) \times m_2$ kadardır. $N_1 + N_2$'ye bölmek $m_1 \leq m \leq m_2$ sonucunu verir.
:::

Demek ki bir parçadan alınan örneklem yalnızca o parçanın aritmetik ortalamasını tahmin edebilir. 7. sınıfta kütüphanedeki 10 öğrencinin aritmetik ortalaması 134.5 dakikadır. Diğer 50 öğrencinin aritmetik ortalaması 57.1 dakikadır, çünkü $(10 \times 134.5 + 50 \times 57.1) \div 60 = 4200 \div 60 = 70$. Leo'nun örneklemi yalnızca birinci parçadan geldi ve evrenin aritmetik ortalaması onun çok altındadır.

::: example ex:smp-find-bias (Yanlılığı bulmak)
Her anket için örneklemin yanlı olup olmadığını ve cevabın olması gerekenden yüksek mi düşük mü çıkacağını söyleyin.

Adım 1. Sam, kaç öğrencinin bisikletle geldiğini öğrenmek istiyor ve bisiklet parkındaki öğrencilere soruyor. Örneklem yanlıdır: orada herkesin bisikleti var. Cevap olması gerekenden yüksektir.

Adım 2. Koşucular için bir dergi, okurlarına haftada kaç saat spor yaptıklarını soruyor. Örneklem yanlıdır: okurlar koşucudur. Cevap, bütün kasaba için olması gerekenden yüksektir.

Adım 3. Minh, sınıfındaki öğrencilerin ne kadar harçlık aldığını öğrenmek istiyor ve en iyi dört arkadaşına soruyor. Arkadaşları sınıfa benzemiyorsa örneklem yanlıdır. Hangi yönde olduğunu söyleyemeyiz ama cevaba da güvenemeyiz.
:::

::: example ex:smp-not-biased (Örnek olmayan bir durum: küçük ama yanlı değil)
Kim, 7. sınıfın 60 öğrencisinin adlarını eşit kartlara yazıyor, bir kutuda karıştırıyor ve bakmadan 5 kart çekiyor. Örneklemi küçüktür ve aritmetik ortalaması 70'ten çok uzak olabilir. Ama yanlı değildir: bu seçme yolunda her öğrencinin seçilme olabilirliği aynıdır. Küçük olmak ile yanlı olmak farklı kusurlardır. Küçük bir örneklem tesadüfen, herhangi bir yönde yanılabilir. Yanlı bir örneklem ise tekrar tekrar aynı yönde yanılır.
:::

::: pitfall pit:smp-bigger-biased (Daha büyük yanlı örneklem de yanlıdır)
Leo, 10 öğrencinin çok az olduğunu düşünüyor ve gelecek hafta kütüphanede 25 öğrenciye soruyor. Yeni aritmetik ortalaması yine çok yüksek çıkıyor. Aynı yolla daha fazla kişiye sormak, aynı kişilerden daha fazlasını verir. Daha büyük bir örneklem, yanlı bir seçme yolunu düzeltemez.
:::

::: check chk:smp-bias
1. Eren, okula nasıl gidildiğini öğrenmek için otobüs durağında bekleyen öğrencilere soruyor. Örneklem yanlı mı? Hangi yönde?
2. Bir internet sitesi okurlarına soruyor: “Bu siteyi beğeniyor musunuz?” Cevapların örneklemi neden yanlıdır?
3. Bir okulda satranç kulübünde 20 öğrenci var ve bunlar geceleri ortalama 8 saat uyuyor. Diğer 30 öğrenci ortalama 9 saat uyuyor. 50 öğrencinin tamamının aritmetik ortalamasını bulun.
4. Leo'nun kütüphanede daha fazla öğrenciye sorması neden işe yaramaz?
:::
