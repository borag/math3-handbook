---
title: 25 ayrıta yakın
source: content/D7-extremal-combinatorics/01-turan-stability/01-tstb-opening.md
source_hash: "e6c1e66c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, 10 köşeli ve üçgen içermeyen bir çizge olsun. @thm:tur-mantel gereğince en çok 25 ayrıtı vardır ve 25 ayrıtı varsa $K_{5,5}$'tir. Birinin ayrıtları saydığını ve 24, 21 ya da 18 bulduğunu varsayalım. $G$, $K_{5,5}$'ten ne kadar uzak olabilir?

Önce örneklere ihtiyacımız var. $K_{5,5}$'in $k$ ayrıtını silersek $25 - k$ ayrıtlı iki parçalı bir çizge elde ederiz. $K_{4,6}$ çizgesinin 24 ayrıtı vardır ve o da iki parçalıdır, ama $K_{5,5}$'in bir alt çizgesi değildir. @fig:tstb-opening içindeki ikinci çizgenin 20 ayrıtı vardır ve bu çizge iki parçalı değildir.

## Beşgenin şişirilmesi

$a \ge 1$ olsun. Bir 5-döngü alın ve her köşenin yerine $a$ köşeli bir bağımsız küme koyun. Bir kümenin her köşesini, döngü boyunca bir sonraki kümenin bütün köşeleriyle birleştirin. Bu, beşgenin $a$ büyüklüğünde parçalarla şişirilmesidir. @prop:tur-blowup gereğince $n = 5a$ köşesi vardır ve üçgen içermez; bütün dereceleri de $2a$'dır. Dolayısıyla $5a^2 = n^2/5$ ayrıtı vardır.

::: example ex:tstb-pentagon (Kaç silme gerekir?)
$a = 2$ olsun; o hâlde $G$'nin 10 köşesi ve 20 ayrıtı vardır. Ardışık iki küme arasındaki dört ayrıt @fig:tstb-opening içinde kalın çizilmiştir. Bunlar olmadan çizgede tek uzunluklu döngü yoktur, dolayısıyla 4 silme yeterlidir. 3 silme yeterli olabilir mi?

Kümeler $V_1, \dots, V_5$ olsun ve $V_i$'nin köşelerini $(i, 0)$ ve $(i, 1)$ diye yazalım. $x, y \in \{0, 1\}$ için $C_{x,y}$, şu köşelerden geçen 5-döngü olsun:
$$ (1, x), \quad (2, y), \quad (3, x), \quad (4, y), \quad (5, x + y) , $$
burada $x + y$, 2 modülüne göre alınır. Ardışık iki küme arasındaki bir ayrıt, iki ucunun ikinci koordinatlarını belirler. Böyle her koordinat ikilisi, $(x, y)$ ya da $(y, x)$ ya da $(y, x + y)$ ya da $(x + y, x)$ olarak, $x$ ile $y$'yi belirler. Dolayısıyla dört $C_{x,y}$ döngüsünün ortak ayrıtı yoktur ve $4 \cdot 5 = 20$ eşitliği, bunların $G$'nin her ayrıtını kullandığını gösterir. İki parçalı bir çizgede 5-döngü yoktur, bu yüzden her $C_{x,y}$ döngüsünün en az bir ayrıtını silmemiz gerekir. En az 4 silme gereklidir.
:::

Aynı argüman, $x, y$ değerleri $a$ modülüne göre alındığında, $a$ büyüklüğünde parçalarla yapılan şişirmenin tam $a^2 = n^2/25$ silme gerektirdiğini gösterir.

## 21 ayrıtlı bir çizge

$K_{4,5}$'i bir $xy$ ayrıtıyla birlikte alın. Bu ayrıtı silin, yeni bir $w$ köşesi ekleyin ve $w$'yi $x$ ile ve $y$ ile birleştirin. Yeni çizgenin 10 köşesi ve $20 - 1 + 2 = 21$ ayrıtı vardır. Üçgen içermez, çünkü $w$'nin iki komşusu birbirine komşu değildir. İki parçalı değildir: $K_{4,5}$'in $x' \neq x$ ve $y' \neq y$ koşullarını sağlayan bir $x'y'$ ayrıtıyla birlikte $w\,x\,y'\,x'\,y$ 5-döngüsünü elde ederiz. Bir silme onu iki parçalı yapar; örneğin $wx$ ayrıtını silmek yeter.

@prop:tstb-nonbipartite burada en büyük ayrıt sayısının 21 olduğunu gösterecek. 10 köşeli, üçgen içermeyen ve 22 ya da daha fazla ayrıtı olan bir çizge iki parçalıdır.

::: example ex:tstb-24 (24, 21 ve 18 ayrıt)
24 ayrıtla $G$ iki parçalıdır. Taraflarının $k$ ve $10 - k$ köşesi varsa $k(10 - k) \ge 24$ eşitsizliği $4 \le k \le 6$ verir. Dolayısıyla $G$, ya bir ayrıtı eksik $K_{5,5}$'tir ya da $K_{4,6}$'dır.

21 ayrıtla $G$ iki parçalı olabilir ya da silme gerektirebilir. @thm:tstb-furedi bunların sayısı için $25 - 21 = 4$ sınırını verecek. @thm:tstb-efps ile elde edilen sınır $21 - \frac{4 \cdot 21^2}{100} = 3.36$'dır, dolayısıyla 3 silme her zaman yeterlidir. 21 ayrıtlı bütün çizgeler üzerinde yapılan bir bilgisayar araması, 1 silmenin yeterli olduğunu bulur.

18 ayrıtla birinci sınır 7, ikinci sınır $18 - 12.96 = 5.04$'tür. Arama, 3 silme gerektiren bir çizge bulur ve daha fazlasını gerektiren hiçbir çizge bulmaz.
:::

## Bütün durumların haritası

@fig:tstb-landscape içinde her ayrıt sayısı için bir nokta vardır. Şekil, 10 köşeli, $m$ ayrıtlı ve üçgen içermeyen bir çizgenin gerektirebileceği en büyük silme sayısını, bu bölümün iki sınırıyla birlikte gösterir. Birinci sınır, Turán sayısında 0'a inen bir doğrudur. *Maksimumun yakınında* az sayıda silme gerektiğini söyler. İkincisi maksimumdan uzakta da kullanışlıdır.

::: figure fig:tstb-landscape {fig=d7-tstb-landscape width=0.95}
10 köşeli, $m$ ayrıtlı ve üçgen içermeyen çizgeler. Noktalar, böyle bir çizgenin iki parçalı olması için gereken en büyük silme sayısı $D$'yi gösterir; bu sayı, üçgen içermeyen ve izomorfizma farkıyla sayılan 12 172 çizgenin tümü üzerinde yapılan bir aramayla bulunmuştur. Doğru, @thm:tstb-furedi ile verilen $25 - m$ sınırıdır; eğri ise @thm:tstb-efps ile verilen $\min(m/2,\, m - m^2/25)$ sınırıdır. Üç çizge işaretlenmiştir: (A) $m = 20$ ve $D = 4$ ile beşgenin şişirilmesi, (B) yukarıda kurulan, $m = 21$ ve $D = 1$ olan çizge ve (C) $m = 25$ ve $D = 0$ ile $K_{5,5}$.
:::

İspatlar başlamadan önce bir olgu daha açık olmalıdır. Mantel teoremi az ayrıtlı çizgeleri hiçbir biçimde denetlemez: üçgen içermeyen ve $m$ sayısı $n^2$'den çok daha küçük olan bir çizgenin kromatik sayısı büyük olabilir (@cor:vcol-triangle-free). Dolayısıyla böyle bir çizgeyi iki parçalı ya da neredeyse iki parçalı yapan bir teorem yoğun bir çizge gerektirir: ya ayrıt sayısı ya da en küçük derece büyük olmalıdır.

::: check chk:tstb-opening
1. 6 köşeli ve üçgen içermeyen çizgelerden hangilerinin 9 ayrıtı, hangilerinin 8 ayrıtı vardır?
2. Beşgenin 3 büyüklüğünde parçalarla şişirilmesini kaç silme iki parçalı yapar? Bu çizgenin kaç ayrıtı vardır ve $\lfloor n^2/4 \rfloor$ kaçtır?
3. 7 köşeli, üçgen içermeyen, 10 ayrıtlı ve iki parçalı olmayan bir çizge kurun.
:::
