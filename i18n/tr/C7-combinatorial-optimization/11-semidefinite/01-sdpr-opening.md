---
title: Beş kişi, iki grup
source: content/C7-combinatorial-optimization/11-semidefinite/01-sdpr-opening.md
source_hash: "9b78b36a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İşaretler ve çarpımlar

@fig:sdpr-opening içindeki beş kişiye, masanın çevresinde sırayla 1'den 5'e kadar numara verin. $i$ kişisi birinci odaya giderse $x_i = 1$, ikinci odaya giderse $x_i = -1$ olsun. O zaman $\frac12 (1 - x_i x_j)$ sayısı, $i$ ile $j$ farklı odalardaysa 1, aynı odadaysa 0'dır. Beş komşuluk için şunun en büyük değerini istiyoruz:
$$ \tfrac12 (1 - x_1 x_2) + \tfrac12 (1 - x_2 x_3) + \tfrac12 (1 - x_3 x_4) + \tfrac12 (1 - x_4 x_5) + \tfrac12 (1 - x_5 x_1) . $$ {#eq:sdpr-five}
Masanın çevresindeki bir yürüyüşte oda çift sayıda kez değişir, çünkü yürüyüş başladığı yerde biter. Demek ki değer en çok 4'tür ve $1, -1, 1, -1, 1$ işaretleri ona ulaşır.

Köşe kümesi $V$ olan ve ayrıtlarında $w_{ij} \ge 0$ ağırlıkları bulunan bir çizgede bir $U \subseteq V$ kümesi, tam olarak bir ucu $U$'da olan ayrıtların kümesi olan $\delta(U)$ *kesimini* verir. Kesimin ağırlığı bu ayrıtların ağırlıklarının toplamıdır. Bir kesimin en büyük ağırlığını $\operatorname{opt}$ ile gösteririz. Bir en büyük kesimi bulmak [[np-hard|NP-zordur]] [@karp1972]; bütün ağırlıklar 1 olduğunda da öyledir [@garey1979]. Bu yüzden iyi olduğunun ispatıyla birlikte iyi bir kesim ararız.

Para atmak ilk yöntemdir. Her köşeyi hilesiz bir parayla iki taraftan birine gönderin. O zaman her ayrıt $\frac12$ olasılıkla ayrılır, dolayısıyla kesimin beklenen ağırlığı şudur:
$$ \frac12 \sum_{ij} w_{ij} \ge \frac12 \operatorname{opt} . $$ {#eq:sdpr-coin}
Para çizgeye bakmaz ve kesimini toplam ağırlıkla karşılaştırır. Daha iyi bir oran için toplam ağırlıktan daha iyi bir üst sınır gerekir.

## Hiçbir şey görmeyen bir doğrusal program

Bölüm 10 bir doğrusal programla başlardı. $p_i$, birinci oda için 1, ikinci oda için 0 olsun ve ayrılmış bir çift için $z_{ij}$, 1 olsun. Bir çift ancak ikisinden biri birinci odada ve ikisinden biri ikinci odadaysa ayrılabilir. Bu, şu programı verir:
$$ \max \sum_{ij} w_{ij} z_{ij} \quad \text{kısıtlar:} \quad z_{ij} \le p_i + p_j , \quad z_{ij} \le 2 - p_i - p_j , \quad 0 \le p_i, z_{ij} \le 1 . $$ {#eq:sdpr-linear}
Her köşe için $p_i = \frac12$ koyun. O zaman iki üst sınır da 1'dir ve bütün $z_{ij} = 1$ değerlerine izin vardır. Demek ki *her* çizge için değer, toplam ağırlıktır. Beş kişi için 5'tir. Program hiçbir sorun görmez ve çözümü nasıl böleceğimiz hakkında hiçbir ipucu vermez.

Üçgenler için eşitsizlikler eklenebilir ve @exr:sdpr-triangles bunu yapar. Bu bölümde sayıların kendisini değiştiriyoruz.

## İşaretlerin yerine birim vektörler

Bir işaret, bir doğru üzerinde uzunluğu 1 olan bir vektördür. Daha çok yer açalım: her $i$ kişisi düzlemde bir $v_i$ birim vektörü alsın ve $x_i x_j$ çarpımının yerine $v_i \cdot v_j$ iç çarpımı geçsin. İşaretler, bütün vektörlerin $(1, 0)$ ya da $(-1, 0)$ olduğu özel durumdur. Demek ki vektörler üzerinden en iyi değer, işaretler üzerinden en iyi değerden küçük değildir. Bu bir gevşetmedir (@def:gopt-relaxation).

$\frac12 (1 - v_i \cdot v_j)$ terimi, iki vektör neredeyse karşıt yönleri gösteriyorsa büyüktür. Beş vektör bunu beş çiftin hepsi için yapamaz, ama kaybı paylaşabilirler. Her kişiden bir sonrakine 144 derece dönün. Beş adımdan sonra $720 = 2 \cdot 360$ derece dönmüş oluruz, dolayısıyla son kişi ilk kişiye uyar. Beş terimin her birinin değeri $\frac12 (1 - \cos 144^\circ) = 0.9045\ldots$'tir ve toplam $4.5225\ldots$'tir. Kısım 11.4, daha çok boyutta da hiçbir birim vektörün daha iyisini yapmadığını ispatlar. Bu, 5'ten küçük olan gerçek bir sınırdır. Ayrılmış çiftlerin sayısı bir tam sayı olduğundan, sınır en çok dört çiftin ayrılabileceğini ispatlar.

## İki odaya geri dönüş

Oklardan odaları nasıl elde ederiz? Merkezden, bütün yönlerin şansının aynı olduğu rastgele bir yönde bir doğru geçirin. Okları bir tarafta olan kişiler birinci odaya, öbürleri ikinci odaya gider.

Aralarındaki açı 144 derece olan iki oku doğru, $\frac{144}{180} = \frac45$ olasılıkla ayırır. Doğru ortalama olarak $5 \cdot \frac45 = 4$ çift ayırır. Hiçbir bölme dörtten çok çift ayırmaz, dolayısıyla beş okun hiçbirinin üzerinden geçmeyen her doğru tam olarak dört çift ayırmak zorundadır.

Genel olarak rastgele bir doğru kusursuz değildir. 4 ortalamasının 4.5225 sınırına oranı $0.8844\ldots$'tür. Kısım 11.3 ve 11.4, bu oranın bütün çizgeler ve bütün $w \ge 0$ ağırlıkları için hiçbir zaman 0.878'in altında olmadığını ispatlar.

::: check chk:sdpr-opening
1. Üç kişi birbirinden hoşlanmıyor. Onlara hangi okları verirdiniz? Oklarınız için vektörler üzerindeki programın değerini, rastgele bir doğrunun ayırdığı çiftlerin beklenen sayısını ve en büyük kesimi bulun.
2. Altı kişi bir masanın çevresinde oturuyor ve her biri iki komşusundan da hoşlanmıyor. En iyi oklar hangileridir? Rastgele bir doğru ne yapar?
3. Bir odada tam olarak üç kişi varsa ve bu üçü yan yana oturuyorsa @eq:sdpr-five içindeki 4 değerine ulaşılamayacağını gösterin.
:::
