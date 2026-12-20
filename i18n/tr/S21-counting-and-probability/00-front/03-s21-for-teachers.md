---
title: Aileler ve öğretmenler için bir not
source: content/S21-counting-and-probability/00-front/03-s21-for-teachers.md
source_hash: "c5bc1623"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap, okulun on birinci ve on ikinci yıllarındaki, yaklaşık 16 ile 18 yaşındaki öğrenciler içindir. S20'nin devamıdır. Öğrenciler kesirlerle ve yüzdelerle çalışabilir, polinomları açıp çarpanlarına ayırabilir, sonlu bir toplamı toplam sembolüyle toplayabilir ve bir ifadeyi tümevarımla ispatlayabilir. S13'ten, eş olasılıklı az sayıda çıktısı olan olasılığı, iki aşamalı ağaç şemalarını ve tabloları, bir oyunun beklenen değerini bilirler.

## Kitap ne öğretiyor

Kitap iki yarıdan oluşur. Bölüm 1 ile 6 arası sayar. Bu bölümler çarpma yoluyla sayma ilkesinden ve toplama yoluyla sayma ilkesinden yola çıkar, permütasyonları, kombinasyonları, Pascal üçgenini, binom teoremini ve içerme-dışlama ilkesini kurar. Bölüm 7 ile 12 arası bu sayımları olasılık için kullanır. Bu bölümler koşullu olasılığı ve bağımsızlığı tanımlar, Bayes kuralını ispatlar ve rastgele değişkenler, beklenen değer, varyans ve binom dağılımıyla biter.

Kitap saymayı iyi bir eşleme bulma sanatı olarak kurar. Bir kümeyi saymak için, aynı büyüklükte ve sayması daha kolay başka bir küme bulun ve iki kümeyi bire bir eşleştirin. 10 kişiden 3 kişilik bir seçim, üç E ve yedi H içeren 10 harfli bir dizgiyle eşleşir. Bir kafes üzerindeki bir yol, sağa ve yukarı adımlardan oluşan bir dizgiyle eşleşir. Kitap olasılığı, ana aracı koşullu olasılık olacak biçimde kurar. Çarpma kuralı, toplam olasılık kuralı, bağımsızlık ve Bayes kuralı, tek bir tanımdan, yani $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ tanımından çıkar.

Kitabın sonunda öğrenci, nesnelerin sıralamalarını ve seçimlerini sayabilir, $(a + b)^n$ ifadesini binom teoremiyle açabilir ve olasılıkları koşullu olasılıkla, Bayes kuralıyla ve binom dağılımıyla hesaplayabilir.

## Bu düzeyde ispatlar

Kitaptaki her önermenin eksiksiz bir ispatı vardır. Bölüm 1 ile 6 arasındaki ispatların çoğu bir kümeyi iki yolla sayar ya da iki kümeyi bire bir eşleştirir. Örneğin Pascal kuralı, $n + 1$ nesneden $k$ nesnelik seçimleri, sabit bir nesneyi içerip içermemesine göre ayırdığımızda ortaya çıkar. Kitap cebirle yapılan ispatları da verir, böylece öğrenciler iki ispatın aynı sonucu verdiğini görür. S20'deki tümevarım, binom teoremini ve Pascal üçgeninin bazı örüntülerini ispatlar.

Kitaptaki olasılık sonludur. Örnek uzay sonlu bir çıktılar kümesidir ve olay onun bir alt kümesidir. Bir olayın olasılığı, çıktılarının olasılıklarının toplamıdır. Bu çerçevede olasılığın her kuralının kısa bir ispatı vardır ve limit ya da integral gerekmez. Sonsuz örnek uzaylar ve sürekli dağılımlar P1'i bekler.

## Dört sık güçlük

### Sıra önemli mi?

Bir sayma probleminde en zor adım, herhangi bir formülden önce gelir: öğrenci, aynı nesneleri farklı sırayla içeren iki listenin ayrı cevaplar olup olmadığına karar vermelidir. Üç kişilik bir kurul bir seçimdir, bir başkan, bir sekreter ve bir sayman ise bir sıralamadır. Öğrencilerden saydıkları nesnelerden ikisini, aynı üyelerle ama farklı sırayla yazmalarını ve bunların aynı nesne mi yoksa iki ayrı nesne mi olduğunu söylemelerini isteyin. Bölüm 3 bu testle başlar.

### Aynı durumu iki kez saymak

En az bir as içeren 5 kartlık elleri “bir as seçin, sonra 4 kart daha seçin” diye sayan bir öğrenci, iki as içeren bir eli iki kez sayar. Cevap makul görünür ama fazladır. Bölüm 6 iki çare gösterir: tümleyeni sayın ya da durumları, her durum tek bir gruba girecek biçimde ayırın. Öğrencilerden, yöntemlerinin iki farklı yolla ürettiği bir nesneyi yazmalarını isteyin. Böyle bir nesne bulurlarsa yöntem fazla sayıyordur.

### $P(A \mid B)$ ve $P(B \mid A)$

Hasta bir kişinin testinin pozitif çıkma olasılığı, testi pozitif çıkan bir kişinin hasta olma olasılığı değildir. Birçok yetişkin ikisini karıştırır. Bölüm 10, formülü kullanmadan önce, her hücresinde doğal sayılar bulunan 10 000 kişilik bir tablo kullanır. Öğrencilerden hesaplamadan önce her koşullu olasılığı “... olanların arasında ... olanların oranı” diyerek sözle söylemelerini isteyin.

### Bağımsız olaylar ve ayrık olaylar

Öğrenciler çoğu zaman ortak çıktısı olmayan iki olayın bağımsız olduğunu sanır. Oysa olasılıkları pozitif olan iki ayrık olay hiçbir zaman bağımsız değildir: biri olursa öbürü olamaz, bu yüzden birinci olay ikinci olay hakkında çok şey söyler. Bölüm 9 bunu ispatlar ve iki türden örnekler verir. Öğrencilerden bağımsızlığı $P(A \cap B) = P(A) P(B)$ çarpım kuralıyla test etmelerini, asla bir resimle test etmemelerini isteyin.

## Kitabı sınıfta nasıl kullanmalı

Her bölümde dört ya da beş kısım vardır ve her kısım iki ya da üç derse uygundur. Her kısmın sonundaki “Kendinizi sınayın” soruları, bir sonraki ders için kısa bir başlangıç oluşturur. Bir ve iki yıldızlı alıştırmalar herkes için pekiştirmedir. Üç yıldızlı olanlar birlikte çalışan bir gruba uygundur. Her bölümün sonundaki “Konuşalım” soruları ikili ya da sınıf tartışması içindir. Her bölüm, öğrencilerin başkalarına gösterebileceği küçük bir projeyle biter.

Olasılıkta deneyler yardımcı olur. İki zarı 100 kez atıp toplamları kaydeden öğrenciler 7'nin 2'den daha sık geldiğini görür ve nedenini merak eder. Cevap bir sayımdır. Sonuçlarını birleştiren bir sınıf, kitabın hesapladığı olasılıklara yaklaşır.
