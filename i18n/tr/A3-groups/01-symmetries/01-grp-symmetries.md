---
title: Bir şeklin simetrileri
source: content/A3-groups/01-symmetries/01-grp-symmetries.md
source_hash: "09508416"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kare çeyrek dönüşten sonra aynı görünür, bir köşegen boyunca çevrildikten sonra da aynı görünür. Bu kısım böyle hareketleri bir kare, bir üçgen ve bir kar tanesi için sayar. Sonra üçgenin hareketlerini bir tabloya koyar. Tablo, bir sonraki kısmın bir grubun aksiyomlarına dönüştürdüğü kuralları gösterir.

## Bir şekli yerinde tutan hareketler

Kâğıttan bir kare kesin ve aynı boyutta kare bir deliğe yerleştirin. Onu kaldırıp delik yeniden dolacak biçimde geri koymanın kaç yolu vardır? Onu $0$, $90$, $180$ ya da $270$ derece döndürebilirsiniz. Onu ters de çevirebilirsiniz ve bu durumda dört konum daha ortaya çıkar. Konumları ayırt etmek için köşelere 1'den 4'e kadar sayılar yazın. Deliğin dört sabit yeri vardır ve bir hareket, her yerdeki köşeyi başka bir yere gönderir.

::: definition def:grp-symmetry (Bir şeklin simetrisi)
$F$, düzlemde bir nokta kümesi olsun. Düzlemin kendi üzerine birebir örten bir $g$ fonksiyonu bütün uzaklıkları koruyorsa, yani bütün $P$ ve $Q$ noktaları için $|g(P) - g(Q)| = |P - Q|$ ise, ve $F$'yi $F$ üzerine gönderiyorsa, $g$'ye $F$'nin bir **simetri**si (symmetry) denir.
:::

::: lean def:grp-symmetry
:::

Düzlemin birebir örten fonksiyonları, F1 anlamında tersi olan fonksiyonlardır (@thm:bijective-iff-inverse). Bir simetri yalnızca şekli değil, bütün düzlemi hareket ettirir. Karenin merkezi etrafında $90$ derecelik bir dönme bir simetridir, köşegenlerinden birine göre yansıma da öyledir. Düzlemin bir ötelemesi kareyi kendi üzerinden çıkarır, bu yüzden karenin simetrisi değildir.

Bölümün başındaki resim (@fig:grp-opening), karenin sekiz simetrisini çizer. Saat yönünün tersine $90$ derecelik dönmeye $r$, 1 numaralı yerden geçen köşegene göre yansımaya $s$ diyoruz. Karelerin altındaki adları birer talimat olarak okuyun: $rs$, önce $s$, sonra $r$ demektir. Bu sıra, F1'deki $f \circ g$ fonksiyon bileşkesinin sırasıdır (@def:composition); orada $g$ önce etki eder.

Neden tam sekiz tane vardır? Bir simetri uzaklıkları korur, dolayısıyla düzlemin doğru parçalarını da korur. Gerçekten de bir $M$ noktası ancak ve ancak $|A - M| + |M - B| = |A - B|$ ise $A$'dan $B$'ye giden doğru parçası üzerindedir ve bu denklem yalnızca uzaklıkları kullanır. Karenin bir köşesi, karenin hiçbir doğru parçasının iç noktası olmayan bir noktasıdır. Yani bir simetri köşeleri köşelere gönderir. İki köşenin uzaklığı kenar uzunluğuna eşitse ve köşegen uzunluğuna eşit değilse bu köşeler komşudur, dolayısıyla bir simetri komşuları da komşulara gönderir.

Şimdi sayalım. 1 numaralı köşe dört yerin herhangi birine gidebilir. Onun komşusu 2 numaralı köşe de, o yerin iki komşusundan birine gitmek zorundadır. Bu iki seçimden sonra 3 numaralı köşenin görüntüsü de belli olur: 2'nin görüntüsünün öbür komşusudur. @sec:grp-dihedral, bir doğru üzerinde olmayan üç köşenin bütün simetriyi belirlediğini gösterir. Böylece en çok $4 \cdot 2 = 8$ simetri vardır ve @fig:grp-opening içindeki resim bunlardan sekizini gösterir.

## İki simetriyi bileştirmek

$g$ ve $h$, $F$'nin simetrileriyse bileşkeleri $gh = g \circ h$ de bir simetridir. F1'e göre birebir örtendir (@cor:fun-comp-bijective), $g$ ve $h$ uzaklıkları koruduğu için uzaklıkları korur ve $F$'yi $F$'nin üzerine gönderir. Bir simetrinin $g^{-1}$ tersi de bir simetridir. Düzlemin $e$ birim fonksiyonu her şeklin simetrisidir.

Bir eşkenar üçgenin iki simetrisini bileştirin. Yerlerini tepeden başlayarak saat yönünün tersine 1, 2, 3 diye numaralandırın. $r$, saat yönünün tersine $120$ derecelik dönme, $s$ de 1 numaralı yerden geçen düşey eksene göre yansıma olsun. @fig:grp-compose-symmetries içindeki resim önce $r$'yi, sonra $s$'yi uygular. Sonuç, 2 numaralı yerdeki köşeyi yerinde bırakır ve öbür ikisinin yerini değiştirir. Yani $sr$, 2 numaralı yerden geçen eksene göre yansımadır.

::: figure fig:grp-compose-symmetries {fig=a3-grp-compose-symmetries width=0.95}
Bir dönmeyi izleyen yansıma bir yansımadır. Üst satır: $120$ derecelik $r$ dönmesi, sonra sabit düşey eksene göre $s$ yansıması. Alt satır: 2 numaralı yerden geçen eksene göre yansıma aynı üçgeni tek adımda verir, yani $sr$ bu yansımadır. $r^2 s$'ye eşittir.
:::

Öbür sıra farklı bir simetri verir. Önce $s$, 2 ve 3 numaralı yerlerdeki köşelerin yerini değiştirir; sonra $r$ döndürür. 3'ten başlayan köşe $s$'den sonra 2 numaralı yerdedir ve $r$ onu 3 numaralı yere taşır. 1 numaralı köşe 2 numaralı yere, 2 numaralı köşe 1 numaralı yere gider. Yani $rs$, 3 numaralı köşeyi sabit bırakır ve 3 numaralı yerden geçen eksene göre yansımadır. Böylece $rs \neq sr$: hareketlerin sırası önemlidir.

::: example ex:grp-triangle-six (Bir üçgenin altı simetrisi)
Kare için yapılan akıl yürütme üçgen için de geçerlidir. Her köşe öbür her köşenin komşusudur, bu yüzden 1 numaralı köşenin gidebileceği üç yer vardır, sonra 2 numaralı köşenin iki yeri vardır. Bu, en çok $3 \cdot 2 = 6$ simetri verir. Altısı da ortaya çıkar: $0$, $120$ ve $240$ derecelik $e$, $r$, $r^2$ dönmeleri ve her köşeden geçen eksene göre üç yansıma olan $s$, $rs$, $r^2 s$.
:::

## Üçgenin tablosu

Altı simetriden herhangi ikisinin çarpımı yine bu altısından biridir. Bir tablo 36 çarpımın hepsini bir arada listeler. @fig:grp-triangle-table içindeki tablo, $ab$ çarpımını $a$'nın satırına ve $b$'nin sütununa koyar; önce $b$ yapılır.

::: figure fig:grp-triangle-table {fig=a3-grp-triangle-table width=0.6}
Bir eşkenar üçgenin altı simetrisinin tablosu. $a$ satırı ve $b$ sütunu $ab$'yi içerir, önce $b$, sonra $a$. Dönmeler mavi, yansımalar turuncudur. Her satır ve her sütun her simetriyi bir kez içerir ve tablo köşegenine göre simetrik değildir. $s$ satırı ile $r$ sütunu $r^2 s$'yi, $r$ satırı ile $s$ sütunu $rs$'yi içerir.
:::

Tablo dört kural gösterir ve her biri her şeklin simetrileri için geçerlidir.

1. İki simetrinin her çarpımı bir simetridir.
2. Art arda üç hareketi yapma sırası, onları nasıl gruplandırdığımıza bağlı değildir: $(ab)c = a(bc)$. İki taraf da üç fonksiyonun bileşkesidir ve fonksiyonların bileşkesi birleşmelidir (@prop:fun-comp-assoc).
3. $e$ birimi hiçbir şeyi değiştirmez: satırı ve sütunu başlıkları tekrar eder.
4. Her simetrinin bir geri alma hareketi vardır: her satır $e$'yi bir kez içerir ve o $e$'nin sütunu tersi verir.

Tablo, kural olmayanı da gösterir. $ab$ çarpımının $ba$'ya eşit olması gerekmez; $rs$ ve $sr$ bunu gösterdi. Bir dönmeyi izleyen dönme bir dönmedir, bir yansımayı izleyen yansıma bir dönmedir, bir dönme ile bir yansıma ise bir yansıma verir. @fig:grp-triangle-table içindeki blok deseni budur.

## Bir kar tanesi

Bir kar tanesi altı eşit kolla büyür. @fig:grp-snowflake içindeki resim ideal bir kar tanesi çizer. Simetrileri $0, 60, 120, 180, 240$ ve $300$ derecelik altı dönme ile şeklin kesikli çizgilerle gösterdiği eksenlere göre altı yansımadır: üçü kolların boyunca, üçü kolların tam arasındadır. Bu, on iki eder. Sayım daha önceki gibi işler: bir kolun ucu altı yere gidebilir, sonra kar tanesi yüzü yukarı ya da yüzü aşağı durabilir.

::: figure fig:grp-snowflake {fig=a3-grp-snowflake width=0.45}
İdeal bir kar tanesi ve altı yansıma ekseni: üçü kolların boyunca (mavi), üçü kolların arasında (turuncu). $60$ derecelik dönme kar tanesini kendi üzerine gönderir, bu yüzden altı dönmesi ve altı yansıması on iki simetri verir.
:::

Kare, üçgen ve kar tanesi, aynı dört kurala sahip üç hareket kümesi verir. @sec:grp-dihedral bütün düzgün çokgenleri bir arada ele alır. Bir sonraki kısım bu dört kuralı bir grubun tanımı olarak alır.

::: check chk:grp-symmetries
1. Kare olmayan bir dikdörtgenin kaç simetrisi vardır? Onları anlatın.
2. @fig:grp-opening içindeki gösterimde $s r$ hangi simetridir? Resmi kullanın ve $s$'nin $r$'den sonra etki ettiğini unutmayın.
3. Düzlemde çizilen Z harfinin $e$ dışında bir simetrisi var mıdır?
:::
