---
title: Problemi okuyun
source: content/D11-olympiad-combinatorics/01-attack/01-atk-read.md
source_hash: "e850f3a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir problemdeki başarısız denemelerin birçoğu ilk beş dakikada başarısız olur. Çözen kişi problemi bir kez okur, hesaba başlar ve bir saat sonra yaptığı işin başka bir soruyu yanıtladığını görür. Çaresi yavaş okumaktır. G. Pólya bir problem üzerindeki işi dört aşamaya ayırır: problemi anlamak, bir plan yapmak, planı uygulamak ve geriye bakmak [@polya2014]. @fig:atk-polya-loop bunları bir döngü olarak çizer, çünkü başarısız olan bir plan sizi yeniden probleme gönderir.

::: figure fig:atk-polya-loop {fig=d11-atk-polya-loop}
Bir problem üzerindeki işin dört aşaması, Pólya'ya göre. İş döngüde dönüp durur. Kesik çizgili ok, başarısız olan ve yeniden yapılması gereken planı gösterir. Bu bölümün büyük kısmı ilk iki kutu hakkındadır.
:::

Bir problemi anlamak için üç soru sorun ve cevapları yazın.

1. Ne veriliyor? Nesneleri, sayıları ve koşulları listeleyin. Her nesneye bir harfle ad verin.
2. Ne isteniyor? Bir sayı mı, bir şeyin doğru olduğunun ispatı mı, bir özelliği sağlayan bütün nesneler mi, bir oyunda bir strateji mi?
3. Cevap hangi biçimi alıyor? Bir sayı mı, $n$ cinsinden bir formül mü, $n$'nin değerlerinden oluşan bir küme mi, gerekçeli bir evet ya da hayır mı?

Cevapları yazmak bir dakika sürer ve bu dakika fazlasıyla geri kazanılır. Bu kısımda bir problemi yavaş yavaş okuyup çözeceğiz ve yanlış başlangıçları da yerinde bırakacağız.

## Beş çiftin katıldığı bir parti

::: example ex:atk-handshake (El sıkışma bulmacası)
Bay ve Bayan Smith dört çifti bir partiye davet ediyor, yani on kişi var. Bazıları el sıkışıyor. Kimse kendi elini ya da eşinin elini sıkmıyor ve hiçbir iki kişi iki kez el sıkışmıyor. Sonunda Bay Smith, diğer dokuz kişinin her birine kaç el sıktığını soruyor ve dokuz farklı cevap alıyor. Bayan Smith kaç el sıkmıştır?
:::

Bu, birçok kitapta anlatılan eski bir bulmacadır. İlk tepki, problemin çok az bilgi verdiğidir: kimin kimin elini sıktığını bilmiyoruz. Bu tepki, yeniden okumanın işaretidir.

**Ne veriliyor.** On kişi var: beş çift ve bunların arasında Smith'ler. Bir el sıkışma, eş olmayan iki kişiyi birbirine bağlar. Bay Smith dışındaki dokuz kişi dokuz farklı sayı söyledi. Bay Smith kendisi cevap vermedi, bu yüzden onun kendi sayısı bilinmiyor.

**Ne isteniyor.** Tek bir sayı: Bayan Smith'in kaç el sıktığı. Soru, bu sayının koşullara uyan her partide aynı olduğunu varsayar. Yani cevap tek bir sayıdır ve ispat, olası her partinin bu sayıyı verdiğini göstermelidir.

**Cevap hangi biçimi alıyor.** Bir kişinin el sıkma sayısı. Her kişi en çok 8 kişinin elini sıkabilir: 10 kişiden kendisi ve eşi çıkarılır. Bu yüzden cevap $\{0, 1, \dots, 8\}$ kümesindedir.

Son not, ilk gerçek adımdır. Her biri dokuz sayılık bir kümeden gelen dokuz farklı cevap, her biri bir kez söylenmiş $0, 1, 2, \dots, 8$ sayıları olmalıdır. Bu, D1 Bölüm 4'teki güvercin yuvası ilkesinin tersine kullanılmış hâlidir: dokuz nesne dokuz kutuya hiçbir kutu iki kez kullanılmadan yerleşirse her kutu dolar.

## Yanlış başlangıçlar

**Bir tahmin.** Cevaplar $0$ ile $8$ arasında ve $4$ ortada, o hâlde belki Bayan Smith 4 el sıkmıştır. Bu doğru olabilir ama bir gerekçe değildir. Ortadaki bir değer birçok sorunun cevabıdır ve daha da çoğunun yanlış cevabıdır.

**Yanıtlayabildiğimiz soru.** 8 diyen kişi, kendisi ve eşi dışında herkesin elini sıkmıştır. Bu güçlü bir bilgidir. 0 diyen kişi hiç el sıkmamıştır. Bu iki olgu birleştirilebilir: 8 ile 0 eş olmasaydı, 8 diyen 0 diyenin elini sıkmış olurdu ve bu imkânsızdır. O hâlde **8 diyen kişi ile 0 diyen kişi eştir.**

Dönüm noktası budur. Uç cevaplar olan 8 ile 0 bize en çok şeyi söylüyor ve birbirlerine nasıl oturduklarını bulduk. Bölüm 4 bunu bir yönteme dönüştürür, yani ekstremal ilkeye: önce en büyük ya da en küçük nesneye bakın.

## Önce daha küçük bir partiyi çözün

On kişiyle devam etmeden önce aynı problemi daha küçük bir parti için çözelim. Bay ve Bayan Smith bir çifti, Ayşe ile Bob'u davet ediyor ve Bay Smith dışındaki üç kişi üç farklı cevap veriyor. Her kişi en çok $4 - 2 = 2$ el sıkabilir, yani cevaplar $0$, $1$ ve $2$'dir.

Yukarıdaki argümana göre 2 diyen kişi ile 0 diyen kişi eştir. Bayan Smith'in eşi cevap vermeyen Bay Smith'tir, bu yüzden Bayan Smith ne 2'dir ne de 0. O hâlde Ayşe ile Bob 2 ve 0 demiştir, Bayan Smith 1 demiştir. Böyle bir partinin var olduğunu kontrol edin: Ayşe, Bay ve Bayan Smith'in elini sıksın. O zaman Ayşe 2, Bob 0, Bayan Smith 1 ve Bay Smith 1 el sıkmış olur.

Davet edilen iki çiftle cevaplar $0, 1, 2, 3, 4$ olur. 4 ile 0 eştir ve ikisi de Bayan Smith değildir. Şimdi ikinci fikir geliyor. 4 diyen kişi, eşi olan 0 dışında herkesin elini sıkmıştır. Bu çifti eve gönderirsek kalan herkes tam olarak bir el sıkışma kaybeder: 4 diyenle olanı. Kalanlardan hiçbiri 0 ile el sıkışmamıştı. Kalan ve sorulan üç kişinin cevapları $1, 2, 3$ idi ve bunlar $0, 1, 2$ olur. Bu, tek bir çiftin davet edildiği ve çözdüğümüz partidir: Bayan Smith küçük partide 1 el sıkmıştı, o hâlde iki çiftli partide 2 el sıkmıştır.

## Çözüm

İki küçük durum bütün ispatı içerir. Bunu davet edilen herhangi bir çift sayısı için ifade ediyoruz.

::: proposition prop:atk-handshake (Bir partide çiftler)
Bay ve Bayan Smith $n \ge 0$ çifti davet ediyor. Kimse eşinin elini ya da kendi elini sıkmıyor ve hiçbir iki kişi iki kez el sıkışmıyor. Bay Smith dışındaki $2n + 1$ kişi kaç el sıktıkları sorulduğunda $2n + 1$ farklı sayı söylerse Bayan Smith tam olarak $n$ el sıkmıştır.
:::

::: proof
$n$ üzerinden [[proof-by-induction|tümevarım]] kullanırız. $n = 0$ için yalnızca Smith'ler vardır ve Bayan Smith eşinin elini sıkamaz, bu yüzden $0 = n$ el sıkmıştır.

$n \ge 1$ olsun ve önermenin $n - 1$ davetli çift için doğru olduğunu varsayalım. $2n + 2$ kişi vardır ve her biri en çok $2n$ el sıkabilir, çünkü kimse ne kendi elini ne de eşinin elini sıkar. Bu yüzden $2n + 1$ farklı cevap, her biri bir kez verilmiş $0, 1, \dots, 2n$ sayılarıdır. $2n$ diyen kişiye $P$, $0$ diyen kişiye $Q$ diyelim.

$P$ kişisi, kendisi ve eşi dışında herkesin elini sıkmıştır. $Q$, $P$'nin eşi olmasaydı $P$, $Q$'nun elini sıkmış olurdu ve $Q$ 0 demezdi. O hâlde $P$ ile $Q$ eştir. İkisi de Bayan Smith değildir, çünkü onun eşi sorulmamış olan Bay Smith'tir. Yani $P$ ile $Q$, davet edilen çiftlerden birini oluşturur.

$P$ ile $Q$'yu eve gönderin ve kalan $2n$ kişiye bakın. Bunların her biri $P$'nin elini sıkmıştır, çünkü yalnızca $Q$ sıkmamıştı ve hiçbiri $Q$'nun elini sıkmamıştır. Bu yüzden her sayı tam olarak 1 azalır. Kalanlardan Bay Smith dışındaki $2n - 1$ kişi daha önce $1, 2, \dots, 2n - 1$ demişti, şimdi $0, 1, \dots, 2n - 2$ derler ve bunlar farklıdır. Küçük partide $n - 1$ davetli çift vardır ve koşulları sağlar, bu yüzden tümevarım hipotezine göre Bayan Smith onda $n - 1$ el sıkmıştır. Tam partide bir tane daha sıkmıştır, $P$'nin elini. Yani $n$ el sıkmıştır.
:::

Bulmacanın partisi için $n = 4$ ve Bayan Smith 4 el sıkmıştır. Tahmin doğruydu ama nedenini yalnızca ispat söyler. İspat daha da fazlasını söyler: tümevarım önce $8$ ile $0$ çiftini, sonra $7$ ile $1$'i, sonra $6$ ile $2$'yi, sonra $5$ ile $3$'ü eve gönderir. Ayrıca @fig:atk-handshake içindeki resmin gösterdiği gibi kimin kimin elini sıktığını da belirler.

::: figure fig:atk-handshake {fig=d11-atk-handshake}
Bulmacaya uyan tek parti. Her kişi, sıktığı el sayısıyla, Bay Smith ise S ile işaretlenmiştir. Eşler yan yana oturur ve kesik çizgiyle birleştirilir. Çiftler $8$ ile $0$, $7$ ile $1$, $6$ ile $2$, $5$ ile $3$ ve 4 ile işaretli Bayan Smith ile Bay Smith'tir. İki kişi ancak ve ancak eş değillerse ve sayılarının toplamı en az 9 ise el sıkışmıştır; burada S, 4 sayılır.
:::

Geriye dönüp adımlara bakın. Her biri metne sorulan bir sorudan geldi. Cevabın biçimi $0, 1, \dots, 8$ listesini verdi ve uç cevaplar $8$ ile $0$ çiftini verdi. Bay Smith'in eksik cevabı, Bayan Smith'i bu çiftin dışında tuttu ve küçük durum tümevarımı verdi.

::: pitfall pit:atk-wrong-question
Bu bulmacada sık yapılan bir hata, Bay Smith'i sorulan kişilerin arasında saymaktır. O zaman $\{0, \dots, 8\}$ içinde on farklı cevap olurdu ve bu imkânsızdır, çözen kişi de problemin yanlış olduğu sonucuna varır. Problem doğrudur, yanlış olan okumaydı. Bir problemin çözümü olmadığına karar vermeden önce onu bir kez daha, kelime kelime okuyun.
:::

::: remark rem:atk-answer-exists
Bulmaca, sayının partiye bağlı olmadığını vaat eder. Eksiksiz bir çözüm, koşullara uyan bir partinin var olduğunu da göstermelidir. Aksi hâlde “Bayan Smith 4 el sıkmıştır” önermesi hiçbir parti için doğru değildir. @fig:atk-handshake böyle bir partidir. “Bulun” ya da “kaç” diye soran bir problem iki parçayı da bekler ve Kısım 6 buna geri döner.
:::

::: check chk:atk-read
1. Bulmacada neden hiç kimse 9 el sıkamaz?
2. Smith'lerin üç çifti davet ettiğini ve sorulan yedi kişinin yedi farklı cevap verdiğini varsayın. Bayan Smith kaç el sıkmıştır ve 6 ile 5 diyen kişilerin eşleri kimlerdir?
3. Bulmacanın, Bay Smith'in diğer dokuz kişinin hepsine sorduğunu ve $0, 1, \dots, 8$ cevaplarını aldığını, ama kimsenin eşinin elini sıkmadığını söylemediğini varsayın. Cevap yine belirli midir? Bir davetli çift durumunu deneyin.
:::
