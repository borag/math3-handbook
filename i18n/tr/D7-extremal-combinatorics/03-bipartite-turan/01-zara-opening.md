---
title: Dikdörtgen oluşturmayan birler
source: content/D7-extremal-combinatorics/03-bipartite-turan/01-zara-opening.md
source_hash: "9a9ccfb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:zara-opening içindeki tabloyla başlıyoruz. $m$ satırlı ve $n$ sütunlu bir *sıfırlar ve birler matrisi*, genel olarak böyle bir tablodur. İki satır ile iki sütunun kesiştiği dört yerin hepsinde bir varsa, bu satırlar ve sütunlar bir dikdörtgen oluşturur.

## 7 satırlı tablo

22 tane bir neden fazladır? $j$ sütunundaki birlerin sayısı $c_j$ olsun. $j$ sütunu $\binom{c_j}{2}$ tane bir ikilisi içerir ve her ikili bir satır ikilisinde yer alır. Bir satır ikilisi iki kez ortaya çıkarsa, iki sütunun aynı iki satırda birleri vardır ve bu bir dikdörtgendir. Demek ki dikdörtgen yoksa şu geçerlidir:
$$ \sum_{j=1}^{7} \binom{c_j}{2} \le \binom{7}{2} = 21 . $$ {#eq:zara-seven}
Şimdi $\sum_j c_j = 22$ olsun. Soldaki toplam, $c_j$ sayıları birbirine olabildiğince eşit olduğunda en küçüktür. Bunlardan ikisinin farkı 2 ya da daha fazlaysa, büyük olan sütundan küçük olana bir tane bir taşıyın; toplam küçülür. Demek ki en küçük değer, 3 tane bir içeren altı sütuna ve 4 tane bir içeren bir sütuna aittir ve $6 \cdot 3 + 6 = 24$ olur. Bu, 21'den fazladır. 22'den fazla bir içeren bir tablo, 22 tane bir içeren bir tablo içerir, bu yüzden en büyük sayı 21'dir.

21 tane bir içeren tablo, @fig:zara-opening içindeki yedi nokta ve yedi doğrudan gelir. Her doğruda 3 nokta vardır, her nokta 3 doğru üzerindedir ve her iki nokta tek bir doğru üzerindedir. Bu sisteme [Fano düzlemi]{.idx} denir. 21 tane bir ile @eq:zara-seven sınırına eşitlikle ulaşılır: her satır ikilisinin tek bir ortak sütunu vardır.

## Zarankiewicz'in fonksiyonu

1951'de K. Zarankiewicz böyle bir soruyu 3 satırlı ve 3 sütunlu bloklar için sordu. Biz her büyüklükte bloğa izin veriyoruz.

::: definition def:zara-function (Zarankiewicz fonksiyonu)
$m, n, s, t \ge 1$ doğal sayılar olsun. $m$ satırlı ve $n$ sütunlu bir sıfırlar ve birler matrisi alın. Kesiştikleri $st$ yerin hepsinde bir bulunan $s$ farklı satır ve $t$ farklı sütun olduğunu varsayalım. O zaman matris $s$'ye $t$'lik bir *birler bloğu* içerir. Satırların ve sütunların yan yana olması gerekmez. $z(m, n; s, t)$ ile gösterilen **Zarankiewicz fonksiyonu** (Zarankiewicz function), $m$ satırlı ve $n$ sütunlu olan ve $s$'ye $t$'lik hiçbir birler bloğu içermeyen bir matristeki birlerin en büyük sayısıdır.
:::

Buna göre $z(7, 7; 2, 2) = 21$ olur. Bazı yazarlar, bir bloğu zorunlu kılan en küçük sayıyı kullanır; bu sayı, $s \le m$ ve $t \le n$ ise bir fazladır. $s > m$ ya da $t > n$ ise hiçbir blok mümkün değildir ve $z(m, n; s, t) = mn$ olur. Satırlarla sütunların yerini değiştirirsek $z(m, n; s, t) = z(n, m; t, s)$ elde ederiz.

$m$ satırlı ve $n$ sütunlu bir matris, sınıfları satırlar kümesi ve sütunlar kümesi olan bir [[bipartite-graph|iki parçalı çizge]] ile aynı şeydir. Birler, ayrıtlardır. $s$'ye $t$'lik bir blok, $s$ büyüklüğündeki sınıfı satırlar arasında olan bir $K_{s,t}$ [[complete-bipartite-graph|tam iki parçalı çizge]]sidir. Demek ki $z(m, n; t, t)$, sınıflarının büyüklükleri $m$ ve $n$ olan, $K_{t,t}$ içermeyen iki parçalı bir çizgenin en büyük ayrıt sayısıdır.

::: pitfall pit:zara-order (s ile t'nin sırası önemlidir)
1'e 2'lik blok içermeyen bir matrisin her satırında en çok bir tane bir vardır, bu yüzden $z(2, 3; 1, 2) = 2$ olur. 2'ye 1'lik blok içermeyen bir matrisin her sütununda en çok bir tane bir vardır, bu yüzden $z(2, 3; 2, 1) = 3$ olur. Çizgede her iki blok da iki ayrıtlı bir yoldur. Demek ki $s \ne t$ için $z(m, n; s, t)$ fonksiyonu $K_{s,t}$'nin bütün kopyalarını yasaklamaz, yalnızca $s$ köşesi satırlar arasında olan kopyaları yasaklar.
:::

::: example ex:zara-small (Yedi değer)
$n = 1, \dots, 7$ için $z(n, n; 2, 2)$ değerleri şunlardır:
$$ 1, \quad 3, \quad 6, \quad 9, \quad 12, \quad 16, \quad 21 . $$
$n = 1$ için yalnızca bir tane bir, $n = 2$ için üç tane bir alın. Öbür alt sınırların hepsi 21 tane bir içeren matristen gelir. $j$ satırı ve $j$ sütunu silin. Her satırda ve her sütunda 3 tane bir vardır, bu yüzden $6j$ tane bir gider, ama hem silinen bir satırda hem de silinen bir sütunda olan birler iki kez sayılır. Böyle $r$ tane bir varsa, geriye $21 - 6j + r$ tane bir kalır. Geriye çok sayıda bir kalması için silinen kısımda bunlardan çok olmasını isteriz ve bu kısımda da dikdörtgen yoktur.

- $j = 2$ için 1 ve 2 noktalarını, 123 ve 145 doğrularını alın. Bunlarda $r = 3$ tane bir vardır ve 5 satır ile 5 sütunda $21 - 12 + 3 = 12$ tane bir kalır.
- $j = 3$ için 1, 2, 4 noktalarını ve 123, 145, 246 doğrularını alın. Bunlarda $r = 6$ tane bir vardır ve 4 satır ile 4 sütunda $21 - 18 + 6 = 9$ tane bir kalır.
- $j = 4$ için silinen kısım olarak, $j = 3$ durumundan gelen 4 noktalı, 4 doğrulu ve 9 tane bir içeren bir kısım alın. O zaman 3 satır ile 3 sütunda $21 - 24 + 9 = 6$ tane bir kalır.

$n = 6$ durumu @exr:zara-six alıştırmasıdır. Üst sınırlar için yukarıdaki argümanı kullanın. $n = 5$ için, 5 sütundaki on üç tane bir en az $3 \cdot 3 + 2 \cdot 1 = 11$ ikili verir ve yalnızca $\binom{5}{2} = 10$ ikiliye izin vardır. $n = 4$ için on tane bir en az $1 + 1 + 3 + 3 = 8 > 6$ ikili verir. $n = 3$ için yedi tane bir en az $1 + 1 + 3 = 5 > 3$ ikili verir. $n = 2$ için dört tane bir, bir dikdörtgendir.
:::

Genişliği yüksekliğinden çok daha büyük olan matrisler için bir sayım kesindir.

::: proposition prop:zara-wide (Geniş matrisler)
$m \ge 2$ ve $n \ge \binom{m}{2}$ ise $z(m, n; 2, 2) = n + \binom{m}{2}$ olur.
:::

::: proof
Dikdörtgen içermeyen bir matrisin $j$ sütununda $c_j$ tane bir olsun. Her $c \ge 0$ doğal sayısı için $c - 1 \le \binom{c}{2}$ olur. Bütün sütunlar üzerinden toplam $\sum_j c_j \le n + \sum_j \binom{c_j}{2} \le n + \binom{m}{2}$ verir, çünkü her satır ikilisi en çok bir sütunda ortaya çıkar. Eşitlik için her satır ikilisine, birleri yalnızca bu iki satırda olan kendi sütununu verin ve öbür $n - \binom{m}{2}$ sütunun her birine yalnızca bir tane bir koyun.
:::

::: check chk:zara-opening
1. 7 satırlı ve 7 sütunlu bir matriste 21 tane bir var ve dikdörtgen yok. Her sütunda tam 3 tane bir olduğunu gösterin.
2. $z(3, 10; 2, 2)$ kaçtır?
3. $z(5, 5; 3, 3)$ hangi çizge sorusuna cevap verir?
:::
