---
title: "Donsker değişmezlik ilkesi"
source: content/P4-stochastic-processes/13-donsker/index.md
source_hash: "8ed98fc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzun, adil bir oyunun hangi özellikleri oyunun kurallarına bağlıdır, hangileri bağlı değildir? Merkezî limit teoremi bunu toplam kazanç için cevaplar. Bu bölüm bunu oyunun bütün geçmişi için cevaplar: en yüksek kazanç, önde geçirilen süre, oyuncuların eşit olduğu son an. Varyansı sonlu olan her rastgele yürüyüşün ölçeklenmiş yolunun dağılımda aynı limiti vardır ve bu limit [[brownian-motion|Brown hareketidir]]. @fig:dnsk-opening içinde iki oyun on turdan sonra farklı, $10^4$ turdan sonra benzer görünür.

::: figure fig:dnsk-opening {fig=p4-dnsk-opening width=1.0 panels=3}
$n = 10$, $100$ ve $10^4$ adımlı yürüyüşler, $[0, 1]$ zaman aralığında, yükseklikleri $\sqrt n$'ye bölünerek çizilmiştir. Her panelde bir yolun adımları $\pm 1$'dir, ötekinin adımları ise, $E$ ortalaması $1$ olan üstel bir değişken olmak üzere, $E - 1$'dir. Hepsi $13$ numpy tohumuyla simüle edilmiştir. $n = 10$ için birinci yolun kenarlarının yalnızca iki eğimi vardır. Son panelde resmin her dar sütunu yalnızca içindeki en küçük ve en büyük değeri gösterir.
:::

Kitabın bu dönüm noktasını iki yolla ispatlarız. Birinci ispat, sürekli yolların uzayında kompaktlığı kullanır. İkincisi yürüyüşü bir Brown yolunun içinde bulur. Sonra teoremi limit dağılımları bulmak için, gömmeyi de yinelenmiş logaritma yasasını ispatlamak için kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $C[0, 1]$ üzerindeki bir dağılım dizisinin sıkı olup olmadığına süreklilik modülünden karar vermek;
- Donsker teoremini merkezî limit teoreminden ve tek bir maksimal eşitsizlikten ispatlamak;
- yolların bir limitinden bir fonksiyonelin limit dağılımına geçmek ve fonksiyonelin hemen hemen her Brown yolunda sürekli olduğunu kontrol etmek;
- bir yürüyüşün maksimumunun, sıfırın üstünde geçirdiği zamanın ve son sıfırının limit dağılımlarını bulmak;
- ortalaması $0$ ve varyansı sonlu olan bir dağılımı bir Brown yoluna gömmek;
- yürüyüşler için yinelenmiş logaritma yasasını Brown hareketi için olanından ispatlamak;
- Kolmogorov-Smirnov istatistiğinin limit dağılımının nereden geldiğini söylemek.

## Ön koşullar

P3'ten, dönüşüm teoremi, Slutsky lemması ve Prokhorov teoremi ile birlikte zayıf yakınsaklığa (Bölüm 5) ve Cramér-Wold teoremiyle birlikte merkezî limit teoremine (Bölüm 6) ihtiyacınız var. Ayrıca Lindeberg teoremine (Bölüm 7), maksimal eşitsizliğiyle birlikte güçlü yasaya (Bölüm 4), Doob eşitsizliğine (Bölüm 10) ve [[brownian-motion|Brown hareketine]] (Bölüm 13) ihtiyacınız var.

Bu kitaptan sürekli yolların uzayına ve Brown hareketinin varlığına (Bölüm 10), onun sıfırlarına ve yinelenmiş logaritma yasasına (Bölüm 11) ihtiyacınız var. Güçlü Markov özelliği ve maksimumun dağılımı Bölüm 12'den gelir.

N3'ten $C[0, 1]$'in tamlığına (Bölüm 3), Arzelà-Ascoli teoremine (Bölüm 10) ve $C[0, 1]$'in ayrılabilirliğine (Bölüm 14) ihtiyacınız var. İspatlar ayrıca Stirling formülünü (N1, Bölüm 12) ve birinci Borel-Cantelli lemmasını (P1, Bölüm 2) kullanır. Yalnızca son kısım Kolmogorov-Smirnov testine (P2, Bölüm 8), Brown köprüsüne (Bölüm 9) ve Poisson sürecine (Bölüm 5) ihtiyaç duyar.
