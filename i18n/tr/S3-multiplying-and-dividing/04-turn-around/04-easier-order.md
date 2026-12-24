---
title: Kolay olan sırayı seçin
source: content/S3-multiplying-and-dividing/04-turn-around/04-easier-order.md
source_hash: "0068e3d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in 10'luk 5 madenî parası var. Eren'in 5'lik 10 madenî parası var. @fig:trn-coins ikisini de gösteriyor. Hangisinin parası daha fazla? Kim'in madenî paraları 5 onluktur, bu da 50 lira eder. Eren'in madenî paraları 10 beşliktir, bu da 50 lira eder. İkisinin parası eşittir: $5 \times 10 = 10 \times 5$.

::: figure fig:trn-coins {fig=s3-trn-coins width=1}
(a) Kim'in 10'luk 5 madenî parası. (b) Eren'in 5'lik 10 madenî parası. İkisi de 50 lira eder.
:::

Bir çarpımı bulurken sizin için daha kolay olan sırayı seçebilirsiniz. Onar onar saymak, beşer beşer saymaktan kolaydır. 2 adım saymak da 9 adım saymaktan kolaydır.

::: proposition prop:trn-easier (Kolay olan sırayı kullanın)
Bir çarpımı bulmak için adım büyüklüğü olarak çarpanlardan herhangi birini alıp sayabilirsiniz. İyi bildiğiniz adımlarla ilerleyen ya da daha az adımı olan sırayı seçin.
:::

::: proof (Neden işe yarar)
@prop:trn-any-order gereğince iki sıra da aynı çarpımı verir. Bu yüzden sonuç, hangi sırayla saydığınıza bağlı değildir.
:::

::: remark rem:trn-two-ways (Yazmanın iki yolu)
Bu kitap önce grup sayısını yazar: 4 kekli 3 tabak $3 \times 4$ olur. Bazı kitaplar önce her grubun büyüklüğünü yazar. Örneğin Japonya'da ve Vietnam'da 4 kekli 3 tabak $4 \times 3$ olarak yazılır. Dörderli 3 satırdan oluşan dizilimi çevirirseniz aynı keklerle üçerli 4 satır elde edersiniz. Yani çarpım her iki durumda da 12'dir (@prop:trn-any-order) ve her iki okuldan bir çocuk da aynı cevabı bulur.
:::

::: example ex:trn-ten-sevens (Yedi onluk)
Bir pakette 7 kurşun kalem var ve sınıfta 10 paket var. Bu $10 \times 7$ eder. 10 kez yedişer mi sayacaksınız? Çevirin: $7 \times 10 = 70$. 70 kurşun kalem vardır.
:::

::: pitfall pit:trn-story-order (Önce hikâyeyi yazın)
Bir hikâyede çarpmayı hikâyenin söylediği gibi yazın: yedişerli 10 paket $10 \times 7$ olur. Sonra saymak için çevirebilirsiniz. Eren hikâye için $7 \times 10$ yazdı ve sonra 7 paket olduğunu söyledi. Hikâyeyi doğru tutun, yalnızca saymak için çevirin.
:::

## Oyun: İkiz kartlar

İki oyuncu için bir oyun. 2, 3, 4 ve 5'in çarpım tablolarındaki işlemleri kartlara yazın, her karta bir işlem gelsin: $3 \times 4$ ve $4 \times 3$ gibi. İki çarpanı eşit olan işlemleri yazmayın. Kartları karıştırın ve yüzü aşağı bakacak biçimde dizin. Sırayla iki kart açın. Kartlar ikizse çarpımı söyleyin ve çifti alın. Değilse kartları geri çevirin. Daha çok çifti olan oyuncu kazanır. @fig:trn-game bir ikiz çifti ve ikiz olmayan iki kart gösteriyor.

::: figure fig:trn-game {fig=s3-trn-game width=0.9}
İkiz kartlar: (a) bir ikiz çifti, $3 \times 4$ ve $4 \times 3$; (b) ikiz olmayan iki kart, $2 \times 5$ ve $5 \times 3$.
:::

::: check chk:trn-easier
1. Hangisini saymak daha kolaydır: $9 \times 2$ işlemini ikişer ikişer mi, $2 \times 9$ işlemini dokuzar dokuzar mı? Çarpım kaçtır?
2. 10'luk 4 madenî para mı, 4'lük 10 madenî para mı: hangisi daha çok eder?
3. “Beşer yumurtalı 6 kutu” hikâyesini bir çarpma olarak yazın, sonra kolay olan sırayla çarpımı bulun.
:::
