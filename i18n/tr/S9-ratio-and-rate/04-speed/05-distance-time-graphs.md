---
title: Yol-zaman grafikleri
source: content/S9-ratio-and-rate/04-speed/05-distance-time-graphs.md
source_hash: "f93eb45d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo, bisikletiyle bir arkadaşının evine gidiyor. 30 dakikada 6 km gidiyor, bir dükkânda 15 dakika duruyor ve son 4 km'yi 20 dakikada gidiyor. Bir sayı listesi yolculuğu bir bakışta göstermez. Bir grafik gösterir: Leo'nun ne zaman gittiğini ve ne zaman durduğunu hemen görürsünüz.

## Bir yolculuğun grafiği

::: definition def:spd-distance-time-graph (Yol-zaman grafiği) {lean="none: school language for the graph of a position as a function of time; the hidden layer states the facts about the numbers"}
**Yol-zaman grafiği** bir yolculuğu iki eksen üzerinde gösterir. Zaman yatay eksen boyunca, sabit bir yerden olan uzaklık düşey eksen boyunca yukarı doğru gider. Grafikteki bir $(t, d)$ noktası, $t$ anında yolcunun o yerden $d$ uzaklıkta olduğunu söyler.
:::

Sabit yer çoğu zaman yolculuğun başlangıcıdır ve zaman, yolculuk başlayınca 0'dan başlar. @fig:spd-graph-steady, 2 saat boyunca sabit hızlarla yapılan üç yolculuğu gösteriyor: 4 km/sa hızla yürüyüş, 12 km/sa hızla bisiklet sürüşü ve 20 km/sa hızla scooter yolculuğu.

::: figure fig:spd-graph-steady {fig=s9-spd-graph-steady width=1}
Üç sabit hızın yol-zaman grafikleri. Her biri 0'dan geçen bir doğrudur ve hız ne kadar büyükse doğru o kadar diktir. Bisiklet doğrusunda yatayda 1 saatlik bir adım, düşeyde 12 km yukarı çıkar.
:::

Bisiklet doğrusunu okuyun. 1 saat sonra bisiklet başlangıçtan 12 km uzaktadır, bu yüzden $(1, 12)$ noktası doğru üzerindedir. 1.5 saat sonra başlangıçtan $12 \times 1.5 = 18$ km uzaktadır, bu yüzden $(1.5, 18)$ de doğru üzerindedir. Her nokta, @fig:spd-steady içindeki çift sayı doğrusunda olduğu gibi, bir zaman ve bir uzaklık ikilisidir.

::: proposition prop:spd-straight-line (Sabit hızın grafiği bir doğrudur)
Sabit bir hızda yol-zaman grafiği, $(0, 0)$ noktasından geçen bir doğrudur. Sağa doğru her bir zaman birimi için doğru, hız kadar yukarı çıkar. Bu yüzden daha büyük bir hız daha dik bir doğru verir.
:::

::: proof
0 anında yolcu başlangıçtadır, bu yüzden $(0, 0)$ grafiğin üzerindedir. Sağa doğru bir zaman birimi kadar bir adım atalım. Yolcu her zaman biriminde aynı uzaklığı, yani hız kadar yol alır. Bu yüzden yatayda bir birimlik her adım, adım grafiğin neresinden başlarsa başlasın, hız kadar yukarı çıkar. Aynı biçimde yarım birimlik bir adım hızın yarısı kadar yukarı çıkar. Yatayda aynı büyüklükteki her adım aynı miktarda yukarı çıkar, bu yüzden grafik hiç kıvrılmaz: bir doğrudur. Daha hızlı bir yolcu yatayda her birim için daha çok yukarı çıkar, bu yüzden doğru daha diktir.
:::

0'dan geçen bir doğru, doğru orantının grafiğidir. Bölüm 9 bu tür bütün doğrularla ilgilidir.

0'dan geçen bir doğrudan hızı okumak için doğru üzerinde iki sayıyı da iyi okuyabileceğiniz bir nokta seçin ve uzaklığı zamana bölün. @fig:spd-graph-steady içindeki scooter doğrusunda $(2, 40)$ noktası $40 \div 2 = 20$ km/sa verir. Doğru boyunca herhangi bir adımı da kullanabilirsiniz: bisiklet doğrusunda $(1, 12)$ noktasından $(2, 24)$ noktasına adım, yatayda 1 saat ve düşeyde 12 km'dir, bu yüzden hız 12 km/sa'tir.

::: example ex:spd-not-a-graph (Yolculuk olamayacak bir doğru)
Düşey bir doğru, bir yol-zaman grafiğinin parçası olamaz. $(1, 5)$ noktasından $(1, 8)$ noktasına giden düşey bir doğru, 1 saat anında yolcunun evden 5 km uzakta ve aynı zamanda 8 km uzakta olduğunu söylerdi. Hiç kimse aynı anda iki yerde bulunamaz. Sola giden bir doğru da zamanda geriye giderdi. Bir yol-zaman grafiği yukarı çıkabilir, aşağı inebilir ya da yatay kalabilir, ama hiçbir zaman dik yukarı gitmez ve hiçbir zaman sola gitmez.
:::

## Duraklar ve hız değişimleri

Hızı değişen bir yolculuğun grafiği, sabit hızla gidilen her bölüm için bir tane olmak üzere doğru parçalarından oluşur. @fig:spd-graph-stop Leo'nun sürüşünü gösteriyor.

::: figure fig:spd-graph-stop {fig=s9-spd-graph-stop width=1}
Leo'nun sürüşü bir yol-zaman grafiği olarak: 30 dakikada 6 km, 15 dakikalık bir mola ve 20 dakikada 4 km. Yatay parça moladır. İki hareketli parça da 12 km/sa hızdadır.
:::

30\. dakikadan 45. dakikaya kadar olan yatay parça moladır. Leo dururken zaman geçer ama evden uzaklık değişmez. Bu yüzden doğru yatayda ilerler ama yukarı çıkmaz ve hız 0'dır.

::: example ex:spd-read-graph (Leo'nun sürüşünü okumak)
@fig:spd-graph-stop içindeki her parça için Leo'nun hızını ve bütün sürüş için ortalama hızını bulun.

Adım 1. Grafiğin köşelerini bulun. Zaman dakika, uzaklık km cinsinden olmak üzere bunlar $(0, 0)$, $(30, 6)$, $(45, 6)$ ve $(65, 10)$ noktalarıdır.

Adım 2. Her parça için düşeyde ne kadar yukarı çıktığını, yatayda ne kadar gittiğine, saat cinsinden bölün. İlk parça 30 dakikada, yani 0.5 saatte 6 km gider ve $6 \div 0.5 = 12$ km/sa olur. İkinci parça yataydır: 0 km/sa, bir mola. Üçüncü parça 20 dakikada, yani $\tfrac{1}{3}$ saatte 4 km gider ve $4 \div \tfrac{1}{3} = 12$ km/sa olur.

Adım 3. Ortalama hız için bütün sürüşü kullanın. Leo 65 dakikada, yani $\tfrac{65}{60} = \tfrac{13}{12}$ saatte 10 km gider. Ortalama hızı $10 \div \tfrac{13}{12} = \tfrac{120}{13} \approx 9.2$ km/sa'tir. Bu, 12 km/sa'ten azdır, çünkü mola süreye ekler ama yola eklemez.
:::

## İki yolcunun buluştuğu yer

Bir grafik iki yolcuyu aynı anda gösterebilir. Mai, evinden 12 km uzaktaki bir köye giden bir yolda 5 km/sa hızla yürüyor. Aynı anda Leo, aynı yolda köyden Mai'nin evine doğru 15 km/sa hızla bisiklet sürüyor. Nerede buluşurlar? @fig:spd-meet içinde uzaklık Mai'nin evinden ölçülüyor. Mai'nin doğrusu 0'dan başlar ve yukarı çıkar. Leo, Mai'nin evine yaklaşır, bu yüzden onun doğrusu 12 km'den başlar ve aşağı iner.

::: figure fig:spd-meet {fig=s9-spd-meet width=1}
Mai evinden 5 km/sa hızla yürüyor. Aynı anda Leo 12 km uzaktan ona doğru 15 km/sa hızla bisiklet sürüyor. Uzaklık Mai'nin evinden ölçülüyor. Doğrular 36. dakikada ve 3 km'de kesişiyor: burada buluşuyorlar.
:::

Aynı yerde aynı anda bulundukları noktada, yani her iki doğru üzerindeki noktada, doğruların kesiştiği yerde buluşurlar. @fig:spd-meet içinde bu, 36 dakika sonra, Mai'nin evinden 3 km uzaktadır.

Bunu üç bağıntıyla kontrol edebilirsiniz. 36 dakikada, yani 0.6 saatte Mai $5 \times 0.6 = 3$ km yürür. Leo $15 \times 0.6 = 9$ km gider, bu yüzden Mai'nin evinden $12 - 9 = 3$ km uzaktadır. Grafiksiz bir yol da var. Her saat aralarındaki mesafe $5 + 15 = 20$ km kısalır. Mesafe 12 km'dir, bu yüzden $12 \div 20 = 0.6$ saat, yani 36 dakika sonra kapanır.

::: pitfall pit:spd-not-a-map (Grafik yolun resmi değildir)
Leo, @fig:spd-graph-stop içindeki doğruya bakıp şöyle diyor: “Önce bir tepeye çıktım, sonra düz zeminde gittim, sonra bir tepeye daha çıktım.” Ama grafik tepeleri göstermez. Yukarı çıkan bir doğru, evden uzaklığın arttığı anlamına gelir. Yatay bir parça düz zemin değil, bir mola demektir. @fig:spd-meet içindeki Leo'nun doğrusu gibi aşağı inen bir doğru, sabit yere yaklaşmak demektir, yokuş aşağı gitmek değil. Bir grafiği okumadan önce eksenlerinin adlarını okuyun.
:::

::: check chk:spd-graphs
1. Hızı sabit olan bir yolculuğun yol-zaman grafiği, zaman saat ve uzaklık km cinsinden olmak üzere $(0, 0)$ ve $(3, 45)$ noktalarından geçiyor. Hızı bulun.
2. 0'dan geçen iki doğru iki bisikletliyi gösteriyor. Bir doğru daha dik. Hangi bisikletli daha hızlıdır?
3. Bir grafikte 10. dakikadan 25. dakikaya kadar yatay bir parça var. Yolcu o sırada ne yapıyor?
4. Aralarında 10 km olan iki arkadaş birbirine doğru 4 km/sa ve 6 km/sa hızla yürüyor. Ne kadar sonra buluşurlar?
:::
