---
title: Bir şerit için hikâye uydurun
source: content/S2-adding-and-subtracting/08-bar-model/05-make-a-story.md
source_hash: "f5501530"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şerit modelini okuyabilirsiniz, ayrıca işi tersinden de yapabilirsiniz: bir şeritle başlayıp ona bir hikâye uydurabilirsiniz. @fig:bar-game (a) içindeki şeride bakın. Bütün 90, parçalardan biri 35 ve bir parça eksik. İşte buna uyan bir hikâye. “Bir sınıfta 90 balon var. 35 balon kırmızı, geri kalanı mavi. Kaç balon mavi?” Cevap $90 - 35 = 55$'tir.

Aynı şeride birçok hikâye uyar. “Canan 90 sayfalık bir kitap okumak istiyor. 35 sayfa okudu. Kaç sayfa kaldı?” Cevap yine 55'tir. Bir şerit, bir hikâyedeki sayıların birbirine nasıl uyduğunu gösterir. Hikâyedeki şeyler balon, sayfa ya da insan olabilir.

Bir şerit ayrıca dört işlem verir. Parçaları 35 ve 55, bütünü 90 olan şerit, üç sayının işlem ailesini (@prop:fact-family) gösterir: $35 + 55 = 90$, $55 + 35 = 90$, $90 - 35 = 55$ ve $90 - 55 = 35$. Yani toplama yaptığınız bir hikâyenin ve çıkarma yaptığınız bir hikâyenin şeridi aynı olabilir.

::: proposition prop:bar-four-facts (Bir şerit, dört işlem)
$a$ ve $b$ parçaları ile $c$ bütünü olan bir şerit dört işlemi gösterir: $a + b = c$, $b + a = c$, $c - a = b$ ve $c - b = a$. Eksik bir parça ya da eksik bir bütün bu işlemlerden biriyle bulunabilir.
:::

::: proof (Neden işe yarar)
İki parça birleşince hangi sırayla olursa olsun bütünü oluşturur, bu yüzden $a + b = c$ ve $b + a = c$. Bütünden bir parçayı çıkarırsanız öbür parça kalır, bu yüzden $c - a = b$ ve $c - b = a$.
:::

::: example ex:bar-two-stories (Aynı şerit, farklı sözcükler)
İşte bütünü 60, parçaları ? ve 25 olan @fig:bar-game (c) şeridi için iki hikâye. “Havuzda birkaç çocuk var. 25 çocuk daha geliyor. Şimdi 60 çocuk var. Başta kaç çocuk vardı?” Ve: “Kim'in 60 madenî parası var. 25 tanesini Eren'e veriyor. Kim'in kaç madenî parası kalır?” İlk hikâye “geliyor”, ikincisi “veriyor” dese de iki hikâyede de cevap $60 - 25 = 35$'tir.
:::

::: pitfall pit:bar-story-must-fit (Hikâye şeride uymalı)
Eren, @fig:bar-game (a) şeridi için bir hikâye yazıyor: “Canan'ın 90 tükenmez kalemi ve 35 kurşun kalemi var. Canan'ın kaç kalemi var?” Ama Eren'in hikâyesinde 90 bir parçadır, bütün değil. Hikâyesinin şeridi, parçaları 90 ve 35 olan şerittir. Hikâyenizi anlatmadan önce şeridin bütününün hikâyenin bütünü olduğunu kontrol edin.
:::

## Oyun: Hikâye ustası

Bu oyun iki ya da daha fazla oyuncu içindir. Her birinde @fig:bar-game içindeki gibi bir şerit modeli olan birkaç kart yapın. Kartları yüzü aşağı gelecek şekilde koyun. Bir oyuncu bir kart açar ve şeride uyan bir hikâye anlatır. Diğer oyuncular hikâyenin uyup uymadığını kontrol eder. Uyuyorsa oyuncu eksik sayıyı bulur ve bir puan kazanır. Cevap doğruysa oyuncu bir puan daha kazanır. Sonra sıradaki oyuncu bir kart açar.

::: figure fig:bar-game {fig=s2-bar-game width=1}
Hikâye ustası oyununun üç kartı. (a) Bir bütün ve bir parça. (b) Karşılaştırılacak iki şerit. (c) Bir parça ve bir bütün.
:::

@fig:bar-game içindeki (b) kartı için Canan şöyle diyor: “Eren'in 70, Kim'in 45 çıkartması var. Eren'in çıkartması Kim'inkinden kaç fazla?” Canan'ın hikâyesi uyuyor ve cevap $70 - 45 = 25$'tir. Canan iki puan kazanıyor.

::: check chk:bar-story
1. Parçaları 120 ve 80 olan bir şerit için bir hikâye uydurun. Bütün kaçtır?
2. Parçaları 47 ve 53, bütünü 100 olan şeridin dört işlemini yazın.
3. Bu hikâye bütünü 75, parçası 30 olan bir şeride uyar mı? “Eren'in 75 bilyesi var. 30 bilye daha kazanıyor. Şimdi kaç bilyesi var?”
:::
