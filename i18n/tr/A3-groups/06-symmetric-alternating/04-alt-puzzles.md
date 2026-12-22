---
title: Bulmacalar ve eşlik
source: content/A3-groups/06-symmetric-alternating/04-alt-puzzles.md
source_hash: "0bb518de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki bulmaca işareti iş başında gösterir. Her birinde bir hamle kümesi bir permütasyon grubu üretir. Hangi konumlara ulaşılabileceği sorusu, hangi permütasyonların grupta olduğu sorusudur. İşaret, bazı konumlara ulaşılamayacağının hızlı bir ispatını verir.

## On beş bulmacası

On beş bulmacasında 4'e 4'lük bir kutuda numaralı 15 taş ve bir boş hücre vardır. Bir hamle, boş hücrenin yanındaki bir taşı boş hücreye kaydırır. @fig:alt-opening boş hücresi sağ altta olan iki tahta gösteriyor. Soru, hamlelerin sıralı tahtadan başlayarak taşların hangi dizilişlerine ulaşabileceğidir.

Boş hücreyi on altıncı bir parça, yani boşluk olarak düşünün. Hücreleri satır satır 1'den 16'ya kadar numaralayın ve bir konumu, her parçayı başlangıç hücresinden şimdiki hücresine götüren 16 hücrenin permütasyonuyla kaydedin. Bir hamle boşluk ile komşu bir taşın yerini değiştirir, yani iki hücrenin bir transpozisyonudur. $m$ hamlelik bir yürüyüş $m$ transpozisyonun çarpımıdır ve işareti $(-1)^m$'dir (@prop:alt-sign-hom).

Şimdi hücreleri @fig:alt-fifteen-parity içindeki sol panelde olduğu gibi satranç tahtası gibi boyayın. Her hamle boşluğu öbür renkten bir hücreye götürür. Boşluk kendi hücresinde biterse rengi çift sayıda değiştirmiştir, yani $m$ çifttir.

::: figure fig:alt-fifteen-parity {fig=a3-alt-fifteen-parity width=0.85}
Solda: satranç tahtası gibi boyanmış hücreler ve boşluğun 8 hamlede başa dönen bir yürüyüşü. Her hamle boşluğun hücresinin rengini değiştirir. Sağda: boşluk, yukarı, sola, aşağı ve sağa hamleleriyle 2'ye 2'lik bir bloğun çevresinde bir kez döner. $a$, $b$, $c$ taşları $c$, $a$, $b$ olarak biter: döngü taşların bir 3-devri olur.
:::

::: proposition prop:alt-fifteen-puzzle (On beş bulmacasında eşlik)
Bir hamle dizisi boşluğu sağ alt hücreden yine sağ alt hücreye götürsün. O zaman bu dizinin 15 taş üzerinde yaptığı permütasyon çifttir. Daha genel olarak, 16 hücrenin permütasyonunun işareti $(-1)^d$'dir. Burada $d$, boşluğun başlangıç ve bitiş hücresi arasındaki satır sayısı ile sütun sayısının toplamıdır.
:::

::: proof
Yürüyüş $m$ hamle olsun. 16 hücrenin permütasyonunun işareti $(-1)^m$'dir. Her hamle boşluğun hücresinin rengini değiştirir ve iki hücre ancak ve ancak $d$ çiftse aynı renktedir. Bu yüzden $m$ ile $d$ aynı eşliğe sahiptir ve işaret $(-1)^d$'dir. Boşluk başa döndüğünde $d = 0$ olur. Permütasyon boşluğun başlangıç hücresini sabit tutar, yani diğer 15 hücrenin çift permütasyonudur.
:::

@fig:alt-opening içindeki sağ tahtada taşlar sıralıdır, yalnızca 14 ile 15 yer değiştirmiştir ve boşluk başlangıç hücresindedir. Permütasyonu $(14\ 15)$ transpozisyonudur, yani tek permütasyondur. Bu yüzden hiçbir hamle dizisi ona ulaşamaz. Bu konum 1880 civarında ünlendi ve bu bölümün notları onun hikâyesini anlatır.

Hamleler neler yapabilir? @fig:alt-fifteen-parity içindeki sağ panel boşluğu 2'ye 2'lik bir bloğun çevresinde bir kez döndürür ve bloğun üç taşı bir 3-devir hâlinde döner. Tahtanın herhangi bir yerindeki üç taşı döndürmek için boşluğu bir $w$ yolu boyunca bir bloğa götürün, blok çevresinde döndürün ve aynı yolu ters yönde geri yürüyün. Döngü $c$ ise sonuç, bileşke gösteriminde $w^{-1} c\, w$ eşleniğidir ve @eq:alt-relabel gereğince yine bir 3-devirdir. Sonraki kısım 3-devirlerin çift permütasyonları ürettiğini gösterir. @exr:alt-fifteen-story, taşların her 3-devrini bu yolla elde etmenizi ister. Bu, her çift dizilişe ulaşılabileceğini ispatlar. İspat Johnson ve Story'ye aittir [@johnson1879] ve @sec:alt-schreier-sims onu bilgisayarla kontrol eder.

## Rubik küpü

Rubik küpünün altı yüzü vardır ve her yüz 3'e 3'lük karelere bölünmüştür. Bir hamle bir yüzü çeyrek tur çevirir. Yüzlerin merkezleri yerinden oynamaz, bu yüzden hamleler diğer $6 \cdot 8 = 48$ renkli kareyi, yani yüzeycikleri permüte eder. Onları @fig:alt-rubik-net içindeki gibi, GAP sisteminin numaralandırmasıyla [@gap-rubik] numaralarız. Üst yüzün çeyrek turu şudur:
$$ U = (1\ 3\ 8\ 6)(2\ 5\ 7\ 4)(9\ 33\ 25\ 17)(10\ 34\ 26\ 18)(11\ 35\ 27\ 19) . $$
İlk iki devir üst yüzü çevirir. Son üçü dört yan yüzün üst sıralarını taşır: soldan arkaya, arkadan sağa, sağdan öne ve önden sola. Öbür beş yüz çevirmesi de aynı biçimdedir. Küpün $G$ grubu, altı yüz çevirmesinin ürettiği $S_{48}$ alt grubudur.

::: figure fig:alt-rubik-net {fig=a3-alt-rubik-net width=0.85}
Küpün açınımı ve oynayan 48 yüzeyciğin numaralandırması. Yüzler satır satır numaralanır: üst 1-8, sol 9-16, ön 17-24, sağ 25-32, arka 33-40 ve alt 41-48. Merkezler oynamaz.
:::

$U$ yüz çevirmesi beş 4-devrin çarpımıdır, bu yüzden yüzeycikler üzerinde bir permütasyon olarak tek permütasyondur. Dolayısıyla $S_{48}$'in işareti $G$'yi tek başına kısıtlamaz. Daha ince bir sayım küçük küplerle çalışır. Bir köşe küpü üç yüzeycik, bir kenar küpü iki yüzeycik taşır ve bir hamle köşe küplerini köşe küplerine, kenar küplerini kenar küplerine götürür. Böylece $G$, 8 köşe küpü ve 12 kenar küpü üzerinde etki eder. Bu iki permütasyonun işaretlerini $\operatorname{sgn}_c g$ ve $\operatorname{sgn}_e g$ ile gösterin. İkisi de $G$ üzerinde, homomorfizmaların bileşkesi olarak homomorfizmadır.

::: proposition prop:alt-rubik-parity (Köşe ve kenar eşliği)
Her $g \in G$ için $\operatorname{sgn}_c g = \operatorname{sgn}_e g$ olur. Dolayısıyla küpün, iki köşe küpünün yer değiştirdiği ve diğer her küpün yerinde olduğu bir konumu yoktur.
:::

::: proof
$g \mapsto \operatorname{sgn}_c g \operatorname{sgn}_e g$ dönüşümü $G$'den $\{1, -1\}$ kümesine bir homomorfizmadır. Bir yüzün çeyrek turu yüzün dört köşe küpünü bir 4-devir hâlinde, dört kenar küpünü de bir 4-devir hâlinde taşır. Bu yüzden iki işaret de $-1$'dir ve çarpım $1$'dir. Altı çevirme $G$'yi ürettiği için homomorfizma $G$'nin tamamında $1$'dir. Önermedeki konumda $\operatorname{sgn}_c g = -1$ ve $\operatorname{sgn}_e g = 1$ olurdu.
:::

İki değişmez daha, küplerin yerlerinde dönmesiyle ilgilidir. Her köşe küpüne, başlangıç konumuna göre ölçülen, $0$, $1$ ya da $2$ üçte bir tur kadar bir bükülme verin. Her kenar küpüne de $0$ ya da $1$ olan bir çevirme verin. Altı üreteçten, her hamlenin bükülmelerin toplamını 3 ile bölünebilir, çevirmelerin toplamını çift tuttuğu kontrol edilebilir. Bu iki olguyu ispatsız veriyoruz. Bu olgular, yerinde döndürülmüş tek bir köşeye, örneğin bir köşenin yüzeyciklerinin $(1\ 9\ 35)$ 3-devrine, ve çevrilmiş tek bir kenara, örneğin $(2\ 34)$ transpozisyonuna, ulaşılamayacağını gösterir.

Küplerin konumları $8! \cdot 12!$ dizilişi verir, bükülmeler ve çevirmeler de bu sayıyı $3^8 \cdot 2^{12}$ katına çıkarır. Üç değişmez bunu $2 \cdot 3 \cdot 2 = 12$ ile böler, dolayısıyla
$$ |G| \leq \frac{8! \cdot 3^8 \cdot 12! \cdot 2^{12}}{12} = 43\,252\,003\,274\,489\,856\,000 . $$
Aslında eşitlik geçerlidir: üç değişmezin izin verdiği her konuma ulaşılabilir. Bunu elle ispatlamıyoruz. @sec:alt-schreier-sims, $|G|$ sayısını altı üreteçten hesaplar ve bu sayıyı bulur.

::: check chk:alt-puzzles
1. On beş bulmacasında boşluk sağ alt hücreden sol üst hücreye gidiyor. 16 hücrenin permütasyonu çift mi, tek mi?
2. Bir çeyrek turun yüzeycik permütasyonunda beş 4-devir vardır. Bir yüzün yarım turu, 48 yüzeycik üzerinde bir permütasyon olarak çift mi, tek mi?
3. Küpün bir konumunda tam olarak üç köşe küpü bir 3-devir hâlinde yer değiştirmiş, diğer her küp kendi yerinde ve hiçbir bükülme yok olabilir mi?
:::
