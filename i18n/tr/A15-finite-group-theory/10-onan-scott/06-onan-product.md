---
title: Çarpım etkisi
source: content/A15-finite-group-theory/10-onan-scott/06-onan-product.md
source_hash: "e69323f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kare bir tahtanın hücreleri, bir doğru üzerindeki noktaların ikilileridir. Aynı biçimde, hücrelerden oluşan bir küpün noktaları üçlülerdir. Her koordinat üzerinde etki eden ve koordinatları permüte eden gruplar yeni ilkel gruplar verir.

## Bir küp üzerindeki etki

::: definition def:onan-product (Çarpım etkisi) {lean="none: not in Mathlib"}
$H$, $Y$ üzerinde etki etsin, $l \ge 1$ ve $K \le S_l$ olsun. $H \wr K$'nin $Y^l$ üzerindeki **çarpım etkisi** (product action) şudur:
$$
(h_1, \dots, h_l)\sigma \cdot (y_1, \dots, y_l) = (h_1y_{\sigma^{-1}(1)}, \dots, h_ly_{\sigma^{-1}(l)}) .
$$ {#eq:onan-product-action}
:::

Demek ki $\sigma$, @eq:sdp-shuffle içindeki gibi, $i$ yerindeki terimi $\sigma(i)$ yerine götürür, sonra $h_i$, $i$ yerinde etki eder. Bu bir etkidir, çünkü çelenk çarpım aynı kuralla tanımlandı. Derece $|Y|^l$'dir. $(y, \dots, y)$ noktasının sabitleyeni $H_y \wr K$'dir. Kısım 10.1'deki $G_1$ grubu, $|Y| = 5$ ve $l = 2$ ile çarpım etkisindeki $S_5 \wr S_2$'dir. $l = 3$ için $Y^3$ kümesi bir küptür, bkz. @fig:onan-product.

Aynı $H \wr K$ grubu, $l \cdot |Y|$ noktayla, $Y$'nin $l$ kopyası üzerinde de etki eder (@thm:prim-imprimitive). O etkide kopyalar her zaman bloktur. Çarpım etkisinin daha çok noktası vardır ve ilkel olma şansı vardır.

::: figure fig:onan-product {fig=a15-onan-product width=0.6}
Üç noktalı bir $Y$ kümesi için $Y^3$ kümesi, 27 noktalı bir küp olarak. $\sigma = (1\ 2\ 3)$ elemanı 1 yerindeki terimi 2 yerine, 2 yerindekini 3 yerine, 3 yerindekini 1 yerine götürür. Küpü, üç noktasını sabit bıraktığı kalın köşegen etrafında döndürür. Oklar bir noktanın daha yörüngesini gösterir.
:::

::: example ex:onan-wreath-cyclic (İlkel olmayan bir çelenk çarpım)
$Y = \mathbb{Z}/5$ olsun ve $H = \mathbb{Z}/5$ onun üzerinde $y \mapsto y + h$ ile etki etsin. Bu ilkel bir gruptur, çünkü 5 bir asaldır. $Y^2$'nin 25 noktası üzerinde $H \wr S_2$'ye bakalım. Grubu ötelemeler ve koordinatların yer değiştirmesi üretir. $y_1 - y_2$ farkı bize $(y_1, y_2)$ noktasını hangi köşegenin içerdiğini söyler. Bir öteleme bütün farklara aynı sayıyı ekler, yer değiştirme ise onların işaretini değiştirir. Demek ki beş köşegen bloktur ve grup ilkel değildir, bkz. @fig:onan-regular-top.

$H = \mathrm{AGL}_1(5)$ için $(y_1, y_2) \mapsto (2y_1, y_2)$ dönüşümü gruptadır. Bu, köşegenleri bozar. Şimdi çelenk çarpım ilkeldir. $\mathrm{AGL}_2(5)$'in içindedir ve afin tiplidir.
:::

::: figure fig:onan-regular-top {fig=a15-onan-regular-top width=0.9}
$Y = \mathbb{Z}/5$ için $Y^2$'nin 25 noktası, $y_1 - y_2$'nin her değeri için bir işaretle. Solda: birinci koordinatta bir öteleme her işareti bir adım sağa götürür, bu yüzden işaretleri aynı olan noktaların işaretleri yine aynıdır. Beş köşegen bloktur. Sağda: $(y_1, y_2) \mapsto (2y_1, y_2)$ dönüşümü işaretleri hareket ettirmiştir. İşareti aynı olan noktalar artık bir köşegen oluşturmaz.
:::

$\mathbb{Z}/5$'te sorun neydi? Düzenlidir, yani bir noktayı sabit bırakan ve başka bir noktayı yerinden oynatan hiçbir elemanı yoktur. Teorem tek engelin bu olduğunu söyler.

::: theorem thm:onan-product (Çarpım etkisinin ilkelliği) {lean="none: not in Mathlib"}
$|Y| \ge 2$ ile $H \le \operatorname{Sym}(Y)$, $l \ge 2$ ve $K \le S_l$ olsun. $H \wr K$'nin $Y^l$ üzerindeki çarpım etkisi ancak ve ancak şunlar sağlanıyorsa ilkeldir:

- $H$, $Y$ üzerinde ilkeldir ve düzenli değildir; ve
- $K$, $\{1, \dots, l\}$ üzerinde geçişlidir.
:::

Gereklilik için, her koşul için, koşul sağlanmadığında korunan bir bağıntı gösteririz. Öbür yön için sabitleyenin üzerinde bir $J$ grubu alırız. Bu, bir koordinatı hareket ettiren bir eleman içerir ve komütatörler öbür koordinatları ondan kaldırır.

::: proof
$G = H \wr K$, $B = H^l$, $y \in Y$ ve $x = (y, \dots, y)$ olsun. O zaman $L = H_y$ olmak üzere $G_x = L \wr K$'dir.

*Koşullar gereklidir.* $G$ ilkel olsun.

(a) $H = 1$ ise $G$, $x$'i sabit bırakır ve geçişli değildir. Demek ki $B \ne 1$'dir ve $G$'nin $B$ normal alt grubu $Y^l$ üzerinde geçişlidir (@thm:prim-normal-transitive). Dolayısıyla $H$, $Y$ üzerinde geçişlidir.

(b) $\sim$, $Y$ üzerinde $H$'nin koruduğu bir denklik bağıntısı olsun. $Y^l$'nin iki $u, v$ noktasına, bütün $i$'ler için $u_i \sim v_i$ ise denk diyelim. $G$ grubu bu bağıntıyı korur, dolayısıyla bağıntı aşikârdır. O zaman $\sim$ da aşikârdır. Demek ki $H$ ilkeldir.

(c) $O$, $K$'nin $\{1, \dots, l\}$ üzerindeki bir yörüngesi olsun. Bütün $i \in O$'lar için $u_i = v_i$ ise $u, v$'ye denk diyelim. $G$ grubu bu bağıntıyı korur. $|Y| \ge 2$ olduğundan bu, bütün noktaları bağıntılı kılan bağıntı değildir. Demek ki eşitliktir ve bu, $O$'nun bütün küme olduğu anlamına gelir.

(d) $H$'nin düzenli olduğunu varsayalım. Düzenli ilkel bir grubun mertebesi bir $p$ asalıdır (@cor:prim-regular-primitive). $Y$'yi, $H$ üzerinde $y \mapsto y + h$ dönüşümleriyle etki edecek biçimde $\mathbb{Z}/p$ ile özdeşleştiririz. $u_i - v_i$ farklarının hepsi eşitse $u$ ve $v$'ye denk diyelim. $B$'nin bir elemanı farkları değiştirmez, $K$'nin bir elemanı onları permüte eder. Demek ki $G$ bu bağıntıyı korur. Bir sınıfta $p$ nokta vardır ve $l \ge 2$ olduğundan $1 < p < p^l$'dir. Bu, $G$'nin ilkel olmasıyla çelişir.

*Koşullar yeterlidir.* $H$ geçişli olduğundan $B$ grubu geçişlidir, dolayısıyla $G$ geçişlidir. $L$ grubu $H$'nin maksimal bir alt grubudur. $H$ düzenli olmadığından $1$ değildir. $L$, $H$'de normal olsaydı $Y$'nin her noktasını sabit bırakırdı ve $1$ olurdu. Demek ki $L$'nin $H$ içindeki normalleyeni $H$ değildir ve maksimallik gereğince $L$'dir.

$G_x \le J \le G$ ve $J \ne G_x$ olsun. $B$ normal alt grubuna uygulanan @lem:onan-maximal-invariant gereğince $J \cap B \ne B_x = L^l$'dir. Demek ki en az bir $i$ için $h_i \notin L$ olan bir $(h_1, \dots, h_l) \in J$ elemanı vardır. $h_i$, $L$'yi normallemediğinden $h_iuh_i^{-1} \notin L$ olan bir $u \in L$ vardır. $u_{(i)}$, $L^l \le J$'nin, $i$ yerinde $u$ ve başka yerlerde $1$ olan elemanı olsun. $(h_1, \dots, h_l)$ ile $u_{(i)}$'nin komütatörü $J$'dedir. $i$ yerinde $h_iuh_i^{-1}u^{-1} \notin L$, öbür yerlerde $1$ vardır. Demek ki $h_{(i)} \in J$ olan bütün $h \in H$'lerin grubu $L$'yi içerir ve $L$'den büyüktür. Maksimallik gereğince $H$'dir. Demek ki $J$, $B$'nin $i$. çarpanını içerir. $K \le J$ yerler üzerinde geçişli olduğundan $J$ bütün çarpanları içerir. Dolayısıyla $B \le J$ ve $J \ge BG_x = G$'dir.
:::

Üç varsayımı nerede kullandık? Komütatör, $L$'de bir $u \ne 1$ elemanı gerektirir, bu yüzden $H$ düzenli olmamalıdır. Son adım $K$'nin geçişli olmasını gerektirir.

Küçük durumlara bakmaya değer. $l = 1$ için grup $H$'nin kendisidir ve düzenli olabilir. $|Y| = 2$ için $H$ grubu $1$ ya da $S_2$'dir. $S_2$ iki nokta üzerinde düzenli olduğundan ikisi de dışlanır. Demek ki $l$ boyutlu bir küpün köşeleri üzerindeki $S_2 \wr K$ grubu $l \ge 2$ için hiçbir zaman ilkel değildir. Bir köşe ile karşı köşe bir blok oluşturur.

## Tip

$H$'nin, kaidesi değişmeli olmayan ve düzenli olmayan ilkel bir grup olduğunu varsayalım. $H \wr K$'nin çarpım etkisinde $\operatorname{Soc}(H)^l$ normal alt grubu vardır ve bir noktanın onun içindeki sabitleyeni, $l$ eşit grubun bir çarpımıdır. $\operatorname{Soc}(H)^l$ ile $H \wr S_l$ arasındaki daha küçük birçok grup da ilkeldir. Bu yüzden tipi bir gömmeyle tanımlarız.

::: definition def:onan-product-type (Çarpım tipi) {lean="none: not in Mathlib"}
$l \ge 2$ olsun ve $H \le \operatorname{Sym}(Y)$, kaidesi $Y$ üzerinde düzenli olmayan, hemen hemen basit ya da köşegen tipli ilkel bir grup olsun. İlkel bir $G$ grubu, böyle bir $l$ ve $H$ için, $Y^l$ üzerindeki çarpım etkisinde şunu sağlayan bir $G'$ grubuna permütasyon izomorfsa *çarpım tiplidir*:
$$
\operatorname{Soc}(H)^l \le G' \le H \wr S_l
$$ {#eq:onan-product-type}
ve $\operatorname{Soc}(G') = \operatorname{Soc}(H)^l$'dir.
:::

Köşegen tipli bir grubun kaidesi hiçbir zaman düzenli değildir, çünkü onun içindeki nokta sabitleyeni $D \cong T$'dir. Hemen hemen basit $H$ için koşul, @thm:onan-almost-simple teoreminden sonra söylediğimiz gibi, burada açık bir noktadır. @thm:onan-product gereğince $K$ geçişli olduğunda $H \wr K$ grubunun kendisi çarpım tiplidir. Kaide için, @prop:onan-embedding gereğince $C_H(\operatorname{Soc}(H)) = 1$ olduğuna, dolayısıyla $\operatorname{Soc}(H)^l$'nin $H \wr K$ içindeki merkezleyeninin aşikâr olduğuna dikkat edin. $\operatorname{Soc}(H)^l$'nin içinde olmayan bir minimal normal alt grup onu merkezlerdi. Demek ki $H \wr K$'nin kaidesi, $\operatorname{Soc}(H)^l$'nin basit çarpanlarının bir çarpımıdır. Geriye kalan çarpanların çarpımı da normaldir, bu yüzden geriye hiçbir çarpan kalmaz.

::: example ex:onan-degree-3600 (Derecesi aynı olan iki tip)
$A_{3600}$ ve $S_{3600}$'ün yanında, derecesi $3600 = 60^2$ olan ilkel grupların iki türü daha şunlardır.

- @ex:onan-cube örneğindeki $A_5^3 \rtimes \mathbb{Z}/3$ grubu köşegen tiplidir. Noktaları, $A_5$'in elemanlarının $(x, y)$ ikilileridir. Kaide $A_5^3$'tür ve bir noktanın kaidedeki sabitleyeni $A_5$'e izomorftur.
- $H = A_5 \times A_5$, $A_5$'in 60 elemanı üzerinde alınsın. İlkeldir ve düzenli değildir, bu yüzden $H \wr S_2$ 3600 nokta üzerinde ilkeldir. Çarpım tiplidir. Kaide $A_5^4$'tür ve bir noktanın kaidedeki sabitleyeni $A_5 \times A_5$'e izomorftur.

İki kaide de aynı $(x, y)$ ikilileri kümesi üzerinde etki eder. İkincisinin dört çarpanı $x \mapsto ax$, $x \mapsto xb^{-1}$, $y \mapsto cy$ ve $y \mapsto yd^{-1}$ ile etki eder. Birinci grup, iki koordinatı aynı $s$ ile hareket ettiren $(x, y) \mapsto (xs^{-1}, ys^{-1})$ dönüşümlerini içerir. Birinci grup $H \wr S_2$'nin içinde değildir: üç çarpanın devri iki koordinatı korumaz.
:::

::: check chk:onan-product
1. Çarpım etkisinde $S_5 \wr S_3$'ün derecesi nedir ve bir nokta sabitleyeninin mertebesi nedir?
2. $D_5 \wr S_2$'nin 25 nokta üzerindeki çarpım etkisi neden ilkeldir? Tipi nedir?
3. $H$, afin tipli ve düzenli olmayan ilkel bir grup olsun. $H \wr S_2$'nin çarpım etkisindeki tipi nedir?
:::
