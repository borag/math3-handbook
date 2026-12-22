---
title: Koşullu olasılık
source: content/P1-probability/02-conditional-probability/01-cp-conditioning.md
source_hash: "dbc0139b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki hilesiz zar atın: biri kırmızı, biri mavi. Örnek uzay, $r, b \in \{1, \dots, 6\}$ olmak üzere $(r, b)$ ikililerinin oluşturduğu 36 elemanlı kümedir ve her ikilinin olasılığı $1/36$'dır. $A$ olayı “kırmızı zar 6 gösteriyor” olsun. O zaman $\mathbb{P}(A) = 6/36 = 1/6$ olur.

Şimdi bir arkadaşınız zarlara bakıyor ve size tek bir bilgi veriyor: toplam en az 10. Bu olaya $B$ deyin. Altı sonucu vardır: $(4, 6)$, $(5, 5)$, $(6, 4)$, $(5, 6)$, $(6, 5)$ ve $(6, 6)$. $B$'nin dışındaki sonuçlar artık mümkün değildir ve $B$ içindeki altı sonuç hâlâ eş olasılıklıdır. Bunların üçünde kırmızı zar 6'dır. Yani yeni bilgiyle birlikte kırmızı 6 gelme olasılığı $3/6 = 1/2$ olur, eskisinin üç katı.

@fig:cp-conditioning-zoom ne olduğunu gösteriyor. $B$'nin dışındaki sonuçları attık ve $B$ içindeki olasılıkları yeniden toplamları 1 olacak biçimde büyüttük. Yeni resimde $A$'nın olasılığı, $A$'nın $B$'nin ne kadarını kapladığıdır: $\mathbb{P}(A \cap B)/\mathbb{P}(B) = (3/36)/(6/36) = 1/2$.

::: figure fig:cp-conditioning-zoom {fig=p1-conditioning-zoom width=1}
Yakınlaştırma olarak koşullama. (a) İki zarın 36 sonucu; $B$ olayı (toplam en az 10) boyalı, $A$ olayı (kırmızı zar 6) çerçeveli. (b) Yalnızca $B$ kaldı ve altı sonucunun her birinin olasılığı $1/6$. $A \cap B$'nin üç sonucunun olasılığı $1/2$.
:::

::: definition def:conditional-probability (Koşullu olasılık)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı ve $B$, $\mathbb{P}(B) > 0$ olan bir olay olsun. Her $A$ olayı için aşağıdaki sayıya, $B$ verilmişken $A$'nın **koşullu olasılık** (conditional probability) değeri denir:
$$\mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)}.$$
:::

::: lean def:conditional-probability
:::

$\mathbb{P}(A \mid B)$ ifadesini “$B$ verilmişken $A$'nın olasılığı” diye okuyun. $B$ olayı bildiğimiz şeydir. Tanım, $B$'nin zaman bakımından $A$'dan önce geldiğini söylemez; yalnızca hesabı $B$ içinde yaptığımızı söyler.

::: example ex:cp-cards (Bir desteden çekilen kart)
İyice karıştırılmış 52 kartlık bir desteden bir kart çekin. $K$ “kart papaz”, $F$ “kart resimli kart” (vale, kız ya da papaz) olsun. 12 resimli kart ve 4 papaz vardır ve her papaz bir resimli karttır. Yani $\mathbb{P}(K \cap F) = 4/52$, $\mathbb{P}(F) = 12/52$ ve
$$\mathbb{P}(K \mid F) = \frac{4/52}{12/52} = \frac{1}{3}.$$
Ters sırada, $\mathbb{P}(F \mid K) = (4/52)/(4/52) = 1$: her papaz bir resimli karttır.
:::

Tanım $\mathbb{P}(B) > 0$ ister. $\mathbb{P}(B) = 0$ olduğunda kesir $0/0$ olur ve tanım hiçbir şey vermez.

::: example ex:cp-zero-condition (Olasılığı sıfır olan bir koşul)
Bölüm 1'deki gibi $[0, 1]$ aralığında düzgün bir $U$ noktası seçin. $B = \{U = 1/2\}$ olayının olasılığı $0$'dır, bu yüzden $\mathbb{P}(U \le 1/4 \mid U = 1/2)$ değeri @def:conditional-probability ile tanımlı değildir. Soru yine de anlamlıdır: $U = 1/2$ olduğunu biliyorsak $U \le 1/4$ yanlıştır. Bölüm 8, böyle koşullara koşullu dağılımlar yoluyla bir anlam verir. Bu bölümde her koşulun olasılığı pozitiftir.
:::

Koşullu olasılığın en önemli özelliği, yine bir olasılık ölçüsü olmasıdır. Bu yüzden Bölüm 1'de $\mathbb{P}$ için ispatlanan her şey $\mathbb{P}(\,\cdot \mid B)$ için de geçerlidir.

::: theorem thm:conditional-is-probability (Koşullama bir olasılık ölçüsü verir)
$B$, $\mathbb{P}(B) > 0$ olan bir olay olsun. $\mathcal{F}$ üzerinde $Q(A) = \mathbb{P}(A \mid B)$ ile verilen $Q$ fonksiyonu $(\Omega, \mathcal{F})$ üzerinde bir olasılık ölçüsüdür ve $Q(B) = 1$'dir.
:::

::: proof
Bölüm 1'in aksiyomlarını kontrol ederiz. Her $A$ olayı için $\mathbb{P}(A \cap B) \ge 0$ olduğundan $Q(A) \ge 0$ olur. Sonra $Q(\Omega) = \mathbb{P}(\Omega \cap B)/\mathbb{P}(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$.

Sayılabilir toplamsallık için $A_1, A_2, \dots$ ikişerli ayrık olaylar olsun. O zaman $A_1 \cap B, A_2 \cap B, \dots$ olayları da ikişerli ayrıktır ve birleşimleri $\left(\bigcup_i A_i\right) \cap B$'dir. $\mathbb{P}$'nin sayılabilir toplamsallığından,
$$Q\Big(\bigcup_{i=1}^{\infty} A_i\Big) = \frac{\mathbb{P}\big(\bigcup_i (A_i \cap B)\big)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} \frac{\mathbb{P}(A_i \cap B)}{\mathbb{P}(B)} = \sum_{i=1}^{\infty} Q(A_i).$$
Yani $Q$ bir olasılık ölçüsüdür. Son olarak $Q(B) = \mathbb{P}(B)/\mathbb{P}(B) = 1$.
:::

::: lean thm:conditional-is-probability
:::

Demek ki Bölüm 1'in kuralları $B$ verilmişken de geçerlidir. Örneğin $\mathbb{P}(A^c \mid B) = 1 - \mathbb{P}(A \mid B)$ ve $\mathbb{P}(A_1 \cup A_2 \mid B) \le \mathbb{P}(A_1 \mid B) + \mathbb{P}(A_2 \mid B)$. İkinci kez de koşullayabiliriz. $C$, $\mathbb{P}(B \cap C) > 0$ olan bir olay ise $Q$'yu $C$'ye göre koşullamak şunu verir:
$$Q(A \mid C) = \frac{Q(A \cap C)}{Q(C)} = \frac{\mathbb{P}(A \cap C \cap B)/\mathbb{P}(B)}{\mathbb{P}(C \cap B)/\mathbb{P}(B)} = \mathbb{P}(A \mid B \cap C).$$
Önce $B$'yi, sonra $C$'yi öğrenmek, $B \cap C$'yi bir anda öğrenmekle aynıdır.

::: example ex:cp-urn (Bir torbadan iki çekiliş)
Bir torbada 3 kırmızı ve 2 mavi top var. İlk topu geri koymadan, arka arkaya iki top çekiyoruz. İlk top kırmızı olduğuna göre ikinci topun kırmızı olma olasılığı nedir?

Topları 1'den 5'e kadar numaralayın; 1, 2 ve 3 numaralı toplar kırmızı olsun. Bir sonuç, iki farklı topun sıralı ikilisidir; yani $5 \cdot 4 = 20$ sonuç vardır ve hepsi eş olasılıklıdır. $R_1$ “ilk top kırmızı”, $R_2$ “ikinci top kırmızı” olsun. $R_1$ olayının $3 \cdot 4 = 12$ sonucu vardır, $R_1 \cap R_2$ olayının ise $3 \cdot 2 = 6$. Yani
$$\mathbb{P}(R_2 \mid R_1) = \frac{6/20}{12/20} = \frac{1}{2}.$$
Bu, doğrudan bakışla uyuşur: bir kırmızı top çıktıktan sonra torbada 2 kırmızı ve 2 mavi top kalır ve yarısı kırmızıdır. Uygulamada böyle bir koşullu olasılığı çoğu zaman deneyin tanımından biliriz ve onu başka olasılıkları hesaplamak için kullanırız. Bir sonraki kısım bunu yapar.
:::

::: pitfall
$\mathbb{P}(A \mid B)$ ve $\mathbb{P}(B \mid A)$ farklı sayılardır. @ex:cp-cards içinde $\mathbb{P}(K \mid F) = 1/3$ ve $\mathbb{P}(F \mid K) = 1$'dir. Girişteki tarama testinde, hastalık verilmişken testin pozitif çıkma olasılığı $0.95$'tir, testin pozitif çıktığı verilmişken hastalık olasılığı ise yaklaşık $0.28$'dir. İkisini karıştırmak koşullu olasılıkta en sık yapılan hatadır ve bunun bir mahkemede neye mal olduğunu @sec:cp-puzzles gösterir.
:::

::: check chk:cp-conditioning
1. İki hilesiz zar atılıyor. Toplamın 8 olduğu verilmişken iki zarın aynı sayıyı göstermesinin olasılığını bulun.
2. Bir ailenin iki çocuğu var. Erkek (boy) için B, kız (girl) için G yazın; büyük çocuk önce gelsin. $\mathrm{BB}, \mathrm{BG}, \mathrm{GB}, \mathrm{GG}$ sıralarının her birinin olasılığı $1/4$'tür. İlk çocuğun kız olduğu verilmişken ikisinin de kız olma olasılığını bulun.
3. Her $A$ olayı için $\mathbb{P}(A \mid B) \le 1$ eşitsizliğinin neden geçerli olduğunu @thm:conditional-is-probability ile açıklayın.
:::
