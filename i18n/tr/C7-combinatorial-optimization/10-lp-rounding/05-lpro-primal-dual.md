---
title: "Primal-dual yöntemi"
source: content/C7-combinatorial-optimization/10-lp-rounding/05-lpro-primal-dual.md
source_hash: "d00c1e4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.2'deki yuvarlama bir doğrusal programın optimal bir çözümünü gerektirir. Bir milyon ayrıtlı bir çizge için bu uzun sürer. Bu kısımda aynı oranı, her ayrıta bir kez bakarak elde ederiz.

## Ödeyen ayrıtlar

a, b, c, d adlı dört kasaba, ab, bc, cd ve ad yollarından oluşan bir çevre yolu üzerindedir. Bir nöbetçinin maliyeti a'da 3, b'de 4, c'de 2 ve d'de 5'tir. Her yolun uçlarından birinde bir nöbetçi gerekir. Nöbetçilerin bedelini yolların kendileri ödesin. Kural adildir: bir kasabadaki yollar, oradaki nöbetçinin maliyetinden fazlasını ödeyemez. Bu, @eq:lpro-cover-program programının dual programıdır:
$$ \max \sum_{e \in E} y_e \quad \text{kısıtlar:} \quad \sum_{e \in \delta(v)} y_e \le w_v \ \text{ her köşe için: } v, \qquad y \ge 0 , $$ {#eq:lpro-cover-dual}
burada $\delta(v)$, $v$'deki ayrıtların kümesidir.

Yolların üzerinden bir kez geçeriz. ab yolu ödeyebildiği kadar öder. a kasabası 3, b kasabası 4 alabilir, dolayısıyla ab 3 öder. Şimdi a'nın bedeli ödenmiştir ve oraya bir nöbetçi göndeririz. b'de 1 açık kalır. bc yolu $\min\{1, 2\} = 1$ ödeyebilir ve b'nin de bedeli ödenmiş olur. cd yolu $\min\{1, 5\} = 1$ öder ve c'nin bedeli ödenmiş olur. ad yolunun a'da zaten bir nöbetçisi vardır, dolayısıyla hiçbir şey ödemez. Toplam $3 + 4 + 2 = 9$ maliyetle a, b, c nöbetçilerimiz vardır ve yollar $3 + 1 + 1 + 0 = 5$ öder. @fig:lpro-price her kasabanın hesabını gösterir.

::: figure fig:lpro-price {fig=c7-lpro-price width=0.95}
(a) Her yolun ödediği miktarla birlikte çevre yolu. (b) Her sütunun yüksekliği kasabanın ağırlığıdır ve dolu parçalar yollarının ödemeleridir. a, b ve c'nin sütunları doludur ve bu kasabalar bir nöbetçi alır.
:::

Bu neden iyi bir plandır? Her nöbetçinin bedelini kasabadaki yollar bütünüyle öder. Her yol da en çok iki kez, her ucunda bir kez, öder. Demek ki maliyet en çok $2 \cdot 5 = 10$'dur. Öte yandan hiçbir plan 5'ten ucuz değildir, çünkü ödemeler @eq:lpro-cover-dual programının olurlu bir çözümüdür. Programın ana parçası şudur.

```go file=examples/C7/approx/cover.go region=price
open := append([]int(nil), w...) // what is still to be paid for each vertex
for i, e := range g.Edges {
    if in[e.U] || in[e.V] {
        continue
    }
    y[i] = min(open[e.U], open[e.V])
    for _, v := range []int{e.U, e.V} {
        open[v] -= y[i]
        if open[v] == 0 {
            in[v] = true
            cover = append(cover, v)
        }
    }
}
```

::: theorem thm:lpro-vertex-cover (Ağırlıklı köşe örtüsü) {lean="none: the statement is about an algorithm; the exercise exr:lpro-lean-cover proves the ratio in Lean"}
$G$, $n$ köşeli, $m$ ayrıtlı ve $w_v \ge 0$ ağırlıklı ilmeksiz bir çizge olsun. Yukarıdaki yöntem bir $C$ köşe örtüsü ve @eq:lpro-cover-dual programının olurlu bir $y$ çözümünü döndürür; bunlar şunu sağlar:
$$ w(C) \le 2 \sum_{e \in E} y_e \le 2L . $$
Burada $L$, @eq:lpro-cover-program programının değeridir. Yöntem sayılarla $O(n + m)$ toplama, çıkarma ve karşılaştırma gerektirir ve oranı 2'dir.
:::

::: proof
Listedeki kodda `open[v]` sayısı her zaman $w_v - \sum_{e \in \delta(v)} y_e$'dir. Hiçbir adım onu negatif yapmaz, dolayısıyla $y$ olurludur. Bir $uv$ ayrıtının adımından sonra iki uçtan biri $C$'dedir: ya önceden oradaydı ya da iki sayının küçüğü 0 oldu. Köşeler $C$'den hiçbir zaman çıkmaz, dolayısıyla $C$ bir örtüdür. Bir $v$ köşesi, sayısı 0 olduğunda $C$'ye girer ve sayı sonra 0 kalır. Demek ki $v \in C$ için $w_v = \sum_{e \in \delta(v)} y_e$'dir ve
$$ w(C) = \sum_{v \in C} \ \sum_{e \in \delta(v)} y_e = \sum_{e \in E} \lvert e \cap C \rvert \, y_e \le 2 \sum_{e \in E} y_e , $$
burada $\lvert e \cap C \rvert$, $e$'nin $C$'deki uçlarının sayısıdır. Geri kalanı zayıf dualite (@prop:pldy-duality) ve $L \le \operatorname{opt}$'tur. Her köşe ve her ayrıt sabit sayıda işleme mal olur.
:::

Bütün ağırlıklar 1 ise $y_e = 1$ olan ayrıtlar, hiçbir ayrıt eklenemeyen bir eşleme oluşturur ve yine Kısım 1.6'nın yöntemini elde ederiz. Ağırlığı 0 olan bir kasabanın bedeli baştan ödenmiştir. Nöbetçisini, onun nöbetçisiz ilk yoluna baktığımızda alır.

## Gerekmeyen çıkar

Örnekte a, b, c nöbetçileri vardır. b gerekli midir? ab ve bc yollarının a ve c'de nöbetçileri vardır, dolayısıyla b gidebilir. O zaman maliyet 5'tir ve bu, dual çözümün değeridir. Demek ki $\{a, c\}$ bir en ucuz örtüdür ve bunun ispatı da vardır. Son bir adım olarak, seçilen köşelerin üzerinden ters sırada geçin ve gerekli olmayan her birini çıkarın. Bunun hiçbir zaman zararı olmaz ve onu @exr:lpro-minimal-cover alıştırmasında incelersiniz. Köşe örtülerinde en kötü durumdaki oranı iyileştirmez. Ağlarda iyileştirir.

Bu kısmın kalıbı birçok problem için işe yarar. Bu, **primal-dual yöntemi**dir (primal-dual method):

1. $y = 0$ ile ve olurlu olmayan boş $F$ kümesiyle başlayın.
2. $F$ olurlu olmadığı sürece primal programın ihlal edilen bir ya da birkaç koşulunu seçin. Bir dual eşitsizlik eşitliğe dönüşene kadar bunların dual değişkenlerini aynı hızla yükseltin. Bu eşitsizliğin elemanını $F$'ye koyun.
3. $F$'nin üzerinden geçin ve gerekli olmayanı çıkarın.

Bu, tamamlayıcı gevşeklikle (@prop:pldy-slackness) nasıl bağdaşır? İki grup koşul geçerliyse iki çözüm optimaldir. Birinci grup, satın aldığımız şeyin bedelinin bütünüyle ödendiğini söyler ve yöntem bunu korur. İkinci grup, dual değişkeni pozitif olan bir koşulun eşitlikle geçerli olduğunu söyler ve yöntem bundan vazgeçer. Ama dual değişkeni pozitif olan her koşul en çok $\rho$ kez sağlanıyorsa, yukarıdaki ispatın hesabıyla, maliyet en çok $\rho \sum y$'dir. Demek ki bir ispat bir sayım gerektirir: *ödeyen koşulları kaç kez sağlıyoruz?*

## Dijkstra algoritması bir hendek büyütür

Klasik bir problem için bu sayı 1'dir ve yöntem optimal bir çözüm bulur. Maliyetleri $c_e \ge 0$ olan yönsüz bir çizgede iki farklı $s$ ve $t$ köşesi arasında bir en ucuz yol arıyoruz. $U \subseteq V$ için $\delta(U)$, tam olarak bir ucu $U$'da olan ayrıtların kümesi olsun. $s \in U$ ve $t \notin U$ ise $s$'den $t$'ye her yolun $\delta(U)$'da bir ayrıtı vardır. Bu, şu programı verir:
$$ \min \sum_e c_e x_e \quad \text{kısıtlar:} \quad x(\delta(U)) \ge 1 \ \text{ her küme için: } U \text{, burada } s \in U, \ t \notin U, \qquad x \ge 0 . $$ {#eq:lpro-path-program}
Dual programda böyle her küme için bir $y_U \ge 0$ sayısı vardır ve her $e$ ayrıtı için, $e \in \delta(U)$ olan $y_U$'ların toplamı en çok $c_e$'dir. $y_U$'yu $U$'nun çevresindeki bir hendeğin genişliği olarak düşünün. $s$'den $t$'ye bir yol bütün hendekleri geçmek zorundadır, dolayısıyla en az genişliklerin toplamı kadar uzundur. Kısım 3.3'te bu resim yönlü çizgeler için vardır (@thm:spst-cut-packing).

Yöntemi çalıştırın. Seçtiğimiz ihlal edilen koşul, $s$'nin $(V, F)$'deki $U$ bileşenine aittir. $\delta(U)$'nun bir ayrıtının bedeli ödenene kadar $y_U$'yu yükseltir ve bu ayrıtı $F$'ye koyarız. $t$ bileşene girdiğinde dururuz. Son adımda $F$'nin yalnızca $s$'den $t$'ye $P$ yolunu tutarız.

::: proposition prop:lpro-dijkstra (Tek hendekle en kısa yollar) {lean="none: the statement is about an algorithm; checked by the Go tests"}
$t$'ye $s$'den ulaşılabilsin ve $c \ge 0$ olsun. $P$ yolunun maliyeti $c(P) = \sum_U y_U$'dur. Demek ki $P$, $s$'den $t$'ye bir en ucuz yoldur ve $y$, dual programın bir optimal çözümüdür. Bileşene katılan her $v$ köşesi bunu $d(s, v)$ anında yapar ve köşeler, Dijkstra algoritmasının onları ziyaret edebileceği bir sırada katılır.
:::

::: proof
Her yeni ayrıt $s$'nin bileşeninden çıkar. Demek ki $F$ her zaman $U$ üzerinde bir ağaçtır; $P$ vardır ve tektir. $F$'nin bütün ayrıtlarının bedeli ödenmiştir, dolayısıyla
$$ c(P) = \sum_{e \in P} \ \sum_{U \, : \, e \in \delta(U)} y_U = \sum_U \lvert P \cap \delta(U) \rvert \, y_U . $$
$y_U > 0$ olsun. O zaman $U$ bir anda bileşendi ve $F$'nin $U$ içindeki ayrıtları $U$ üzerinde bir ağaç oluşturur. $P$'nin $\delta(U)$'da iki ya da daha çok ayrıtı olsaydı $U$'dan çıkar ve geri gelirdi. $P$'nin bu parçası ile $U$ üzerindeki ağaç, $F$'de bir döngü verirdi. Demek ki $\lvert P \cap \delta(U) \rvert = 1$ ve $c(P) = \sum_U y_U$'dur. Zayıf dualite gereğince $P$ ve $y$'nin ikisi de optimaldir.

$v$'nin katıldığı ana kadar çalışma, $t$'nin yerinde $v$ olsaydı da aynı olurdu. Demek ki bu anda bütün $y_U$'ların toplamı, yani zaman, $d(s, v)$'dir. $u$'su içeride, $v$'si dışarıda olan bir $uv$ ayrıtı $d(s, u)$ anından beri para alır, dolayısıyla bedeli $d(s, u) + c_{uv}$ anında ödenmiş olur. Yöntem, bu sayısı en küçük olan bir ayrıt alır. Bu, @alg:dijkstra algoritmasının kuralıdır.
:::

Haritamızda A'dan büyüyen bir hendek G'ye 15 anında ulaşır. Yöntem o zaman yedi yol satın almıştır ve son adım bunların üçünü, AC, CD ve DG'yi 15 maliyetiyle tutar. Son adım olmadan hiçbir oran yoktur. $s$'de birçok kısa çıkmaz sokak olduğunu düşünün: hepsini satın alırdık.

::: check chk:lpro-primal-dual
1. Yöntemi çevre yolu üzerinde cd, ad, ab, bc sırasıyla çalıştırın. Son adımdan önce ve sonra ne elde edersiniz?
2. Bir yıldızın ağırlığı 5 olan bir merkezi ve ağırlıkları 1, 1, 2 olan yaprakları vardır. Yöntemi çalıştırın. 2 oranıyla karşılaştırın.
3. Bir en kısa yol için çalışmada iki ayrıtın bedeli aynı anda ödensin. İki ayrıt da aynı yeni köşeye gidiyorsa ne olur?
:::
