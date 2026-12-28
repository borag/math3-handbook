---
title: Otuz sekiz kilometre
source: content/C7-combinatorial-optimization/12-travelling-salesman/01-trsp-opening.md
source_hash: "4f3b1d98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:trsp-opening içindeki haritayı alın ve okumaya devam etmeden önce sekiz kasabanın hepsinden geçen bir tur çizin. Bir tur her kasabayı ziyaret eder ve başladığı yerde biter. Sizinkinin uzunluğu ne kadar?

Alfabe, 56 km'lik A, B, C, D, E, F, G, H, A turunu verir. Çoğu kişi bir dakika sonra 40 km'ye yakın bir şey bulur. Bütün kasaba çiftleri arasındaki uzaklıklara ihtiyacımız var. İşte bunlar; her biri, yollar üzerinde en kısa bir gidişin uzunluğudur.

| | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 5 | 6 | 11 | 9 | 11 | 15 | 5 |
| B | | 5 | 8 | 4 | 10 | 12 | 4 |
| C | | | 5 | 9 | 5 | 9 | 9 |
| D | | | | 4 | 10 | 4 | 8 |
| E | | | | | 14 | 8 | 4 |
| F | | | | | | 6 | 14 |
| G | | | | | | | 12 |

Yönü ve başlangıcı saymazsak sekiz kasabadan geçen $7!/2 = 2520$ tur vardır. Bir bilgisayar hepsini deneyebilir; en kısası 38 km'dir. Üç turun uzunluğu budur: ABCFGDEH, ABHEDGFC ve ACFGDEBH.

## İspat olarak bir sayı

Bu üç turdan birini elle bulduğunuzu varsayın. Bir arkadaşınızı, 2520 turun listesi olmadan, hiçbir turun daha kısa olmadığına nasıl ikna edebilirsiniz? Bir sayıya ve bir gerekçeye ihtiyacınız var: *her tur en az 38 km'dir, çünkü ...*

İşte ilk gerekçe. @ex:gopt-relaxations içinde her turun en az 35 km olduğunu gördük, çünkü parçalarından biri çıkarılmış bir tur kasabaları hâlâ bağlar. Daha iyi bir gerekçe diskler kullanır. Her kasabanın çevresine bir disk çizin; yarıçap A'da ve F'de 3, öbür altı kasabada 2 olsun. İki kasabanın uzaklığı hiçbir zaman iki yarıçaplarının toplamından küçük değildir. Örneğin $AB = 5 = 3 + 2$, $EH = 4 = 2 + 2$ ve $FG = 6 > 3 + 2$'dir. Demek ki bir kasabadan sonrakine giderken tur bir diskten çıkar ve başka bir diske girer; bu en az iki yarıçap kadara mal olur. Bütün tur boyunca her diskten bir kez çıkılır ve her diske bir kez girilir. Yarıçapı iki kez sayılır:
$$ \text{uzunluk} \ \ge \ 2 \cdot (3 + 3 + 2 + 2 + 2 + 2 + 2 + 2) = 36 . $$

İki kilometreye daha ihtiyacımız var. C ve F kasabalarına birlikte bakın. Bu çiftten çıkan gidişlerde biraz boş yer kalmıştır. CD yolunun uzunluğu 5'tir, C ve D'nin diskleri ise yalnızca 4 kullanır. FG yolunun uzunluğu 6'dır ve diskler 5 kullanır. AC gidişi için de durum aynıdır: 5'e karşı 6. Bu yüzden C ile F'nin iki diskinin çevresine genişliği 1 olan bir halka, bir hendek koyarız. Tur, $\{C, F\}$ kümesine girmek ve ondan çıkmak zorundadır, dolayısıyla hendeği en az iki kez geçer. Bu $36 + 2 = 38$ verir.

Bu ispatı tabloyla birkaç dakikada kontrol edebilirsiniz. Bir kasaba çifti için iki yarıçapı toplayın ve ikisinin tam olarak biri C ya da F ise 1 ekleyin. Toplam en çok uzaklık kadar olmalıdır.

::: example ex:trsp-check-disks (28 çiftten dördü)
BC için $2 + 2 + 1 = 5$'tir ve uzaklık 5'tir. AF için $3 + 3 + 1 = 7 \le 11$'dir. CF için hendek sayılmaz, çünkü iki kasaba da içeridedir: $3 + 2 = 5$'tir ve uzaklık 5'tir. EG için $2 + 2 = 4 \le 8$'dir. Tam olarak 12 çift için toplam uzaklığa eşittir ve bunlar haritanın 12 yoludur. Demek ki 38 km'lik bir tur yalnızca yolları kullanabilir ve hendeği yalnızca iki kez geçebilir.
:::

İstediğimiz türden ispat budur: herkesin toplayabileceği birkaç sayı. Sayılar @ex:spst-map-relaxation içindekilerdir, şimdi bir resim olarak. Nereden gelirler? Kısım 12.4'te onları bir doğrusal program bulur.

## Turların bir listesi nereye kadar yeter?

$n$ kasaba için $(n-1)!/2$ tur vardır. 40 kasaba için bu, $10^{46}$'dan büyüktür. Bir tablo listeden çok daha iyisini yapar. Her kasaba kümesi ve kümedeki her son kasaba için, 1 numaralı kasabadan bu kümenin içinden geçen en kısa bir yolun uzunluğunu saklar. Bu, Bellman, Held ve Karp'ın algoritmasıdır (@thm:dyp-held-karp) ve yaklaşık $n^2 2^n$ adım gerektirir. $n = 20$ için bunlar $4 \cdot 10^8$ adımdır, en çok birkaç saniye. $n = 40$ için $1.8 \cdot 10^{15}$ adımdır ve tabloda $2^{39}$ küme vardır. $n = 100$ için hiçbir bilgisayar hiçbir zaman bitiremez.

Ama 2006'da dört yazar, 85 900 yerden geçen en kısa bir turu bildirdi [@applegate2006]. Yerler bir bilgisayar çipi üzerindeki noktalardır ve turun uzunluğu 142 382 641'dir. Daha sonraki bir makale, daha kısa bir tur olmadığını belgeleyen bir program ve veriler verir [@applegate2009]. Böyle bir ispatın biçimi, bizim disklerimizin ve hendeğimizin biçimiyle aynıdır, yalnızca daha büyüktür. $2^{85900}$ sayısının 25 000'den çok basamağı vardır, dolayısıyla ne bir tablo ne de bir liste kullanıldı.

İki olgu birbiriyle çelişmez. Problem NP-zordur (@cor:ckl-tsp) ve bu, bütün örnekler ve uzun girdiler hakkında bir ifadedir. Belirli bir büyük örneğin kısa bir ispatı olmasını yasaklamaz. Bütün örnekler için hızlı olan ve yalnızca biraz fazla uzun bir tur döndüren bir algoritmayı da yasaklamaz. İkinci türden başlıyoruz.

::: check chk:trsp-opening
1. A, H, E, B, D, G, F, C, A turunun uzunluğunu bulun.
2. Disklerle ispatta bütün yarıçapların yerine 2 koyun. Hendek olmadan hangi sınırı elde edersiniz?
3. Öbür bütün yarıçaplar aynı kalırken A'nın yarıçapı neden 4 olamaz?
4. Bir arkadaşınız başka bir haritada 41 sınırı için diskler ve hendeklerle bir ispat buluyor ve sizin orada 43 km'lik bir turunuz var. Bütün uzaklıklar tam sayı. En kısa tur hakkında ne bilirsiniz?
:::
