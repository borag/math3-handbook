---
title: "Kaç uç vardır?"
source: content/G17-geometric-group-theory/05-ends-of-groups/03-gend-number.md
source_hash: "661fc219"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grubun hiç ucu yoktur, $\mathbb{Z}^2$'nin bir, $\mathbb{Z}$'nin iki, $F_2$'nin ise sonsuz sayıda ucu vardır. Bu liste tamdır. Bunun nedeni, bir grubun sonlu bir kümeyi Cayley çizgesinin herhangi bir yerine taşıyabilmesidir.

::: lemma lem:gend-translates (Uzaktaki ötelemeler)
$X$, sonsuz bir $G$ grubunun sonlu bir üreteç kümesine göre Cayley çizgesi olsun. $A \subseteq G$, kendisini tümleyenine yalnızca sonlu sayıda ayrıtın bağladığı bir küme olsun. $K$, $1 \in K$ olan sonlu ve bağlantılı bir köşe kümesi olsun. O zaman $gK \subseteq A$ kapsaması, sonlu sayıda istisna dışında bütün $g \in A$ için doğrudur.
:::

::: proof
$g \in A$ ve $gK \not\subseteq A$ olsun. $gK$ kümesi bağlantılıdır; hem $g \in A$ noktasını hem de $A$'nın dışında bir nokta içerir. Bu yüzden $A$'dan çıkan sonlu sayıdaki ayrıttan birinin bir $x$ uç noktasını içerir. O zaman $k \in K$ olmak üzere $g = xk^{-1}$ olur. Böyle çarpımlardan yalnızca sonlu sayıda vardır.
:::

::: theorem thm:gend-number (Uçların sayısı)
Sonlu üreteçli bir grubun $0$, $1$, $2$ ya da sonsuz sayıda ucu vardır. Sonsuz sayıda ucu varsa uçlar uzayı Cantor kümesine homeomorftur.
:::

::: proof
$G$'nin en az üç ucu olsun ve $X$, $G$'nin bir Cayley çizgesi olsun. Önce hiçbir ucun yalıtılmış olmadığını gösteririz. Yani bir $\varepsilon$ ucunu içeren her $U(K_0, C_0)$ kümesi ikinci bir uç daha içerir.

*$\varepsilon$ yakınında iki uç.* $X \setminus B(n)$'nin sonsuz bileşenlerinin sayısı $n$ ile azalmaz ve büyük $n$ için en az $3$'tür. Bu yüzden $n$'yi, $K = B(n)$ kümesi $K_0$'ı içerecek ve $X \setminus K$'nin en az üç sonsuz bileşeni olacak şekilde seçebiliriz. $C = \varepsilon(K)$ olsun. O zaman $C \subseteq C_0$ olur. @lem:gend-translates gereğince $gK \subseteq C$ olan bir $g \in C$ vardır (@fig:gend-three). $K$ kümesi bağlantılıdır ve $gK$'den ayrıktır, bu yüzden $X \setminus gK$'nin bir bileşeninin içinde kalır. $D_1$ ve $D_2$, $X \setminus gK$'nin diğer sonsuz bileşenlerinden ikisi olsun. Bunlar vardır, çünkü $X \setminus gK$, $X \setminus K$'nin $g$ altındaki görüntüsüdür. $D_i \cup gK$ kümesi bağlantılıdır, çünkü $D_i$, $gK$'nin bir komşusunu içerir. Bu küme $K$'den ayrıktır ve $gK \subseteq C$ kümesini içerir. Dolayısıyla $D_i \subseteq C$ olur. @prop:gend-topology gereğince $\eta_i(gK) = D_i$ olan bir $\eta_i$ ucu vardır. $\eta_i(K \cup gK)$ bileşeni hem $D_i \subseteq C$ içinde hem de $\eta_i(K)$ içindedir, dolayısıyla $\eta_i(K) = C$ olur. Demek ki $\eta_1$ ve $\eta_2$, $U(K, C) \subseteq U(K_0, C_0)$ içinde iki uçtur.

Sonlu bir metrik uzayın yalnızca yalıtılmış noktaları vardır. Dolayısıyla $\operatorname{Ends}(G)$ sonsuzdur.

*Cantor kümesi.* $C$, $X \setminus B(n)$'nin bir sonsuz bileşeni olmak üzere $U(B(n), C)$ kümeleri sayılabilir sayıdadır. Bunları $U_1, U_2, \dots$ listesi olarak yazarız. Her biri hem açık hem kapalıdır ve farklı iki uç için bu kümelerden biri ikisinden yalnız birini içerir. $0$ ve $1$ harfleriyle yazılan her sonlu $w$ kelimesi için, uçlardan oluşan, hem açık hem kapalı bir $E_w \neq \emptyset$ kümesi kurarız. $E_\emptyset = \operatorname{Ends}(G)$ olsun. Uzunluğu $n - 1$ olan bir $w$ kelimesi için $E_w$'nin verildiğini varsayalım. $E_w \cap U_n$ ve $E_w \setminus U_n$ boş değilse, $E_{w0}$ ve $E_{w1}$ bunlar olsun. Biri boşsa, başka bir $U_j$'yi aynı biçimde kullanın. Böyle bir küme vardır, çünkü açık $E_w$ kümesi farklı iki uç içerir.

$\sigma = \sigma_1\sigma_2\dots$, $0$ ve $1$ rakamlarından oluşan sonsuz bir dizi olsun. $E_{\sigma_1 \dots \sigma_n}$ kümeleri azalır, kapalıdır ve boş değildir. Kompaktlık gereğince ortak bir uçları vardır. Yalnız bir ortak uç vardır, çünkü her $n$ için $E_{\sigma_1 \dots \sigma_n}$ kümesi ya $U_n$'nin içindedir ya da ondan ayrıktır. Her $n$ için, $w$'nin uzunluğu $n$ olmak üzere $E_w$ kümeleri $\operatorname{Ends}(G)$'nin bir bölüntüsüdür. Böylece $\operatorname{Ends}(G)$'den dizilere birebir örten bir fonksiyon elde ederiz. Aynı $E_w$ içindeki iki ucun dizileri, $w$'nin uzunluğuna kadar aynıdır. Dolayısıyla @eq:cpt-cantor-map ile, kompakt $\operatorname{Ends}(G)$ uzayından Cantor kümesine sürekli ve birebir örten bir fonksiyon elde ederiz ve bu bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

Bir noktadan çıkan üç ışından oluşan çizgenin üç ucu vardır. Teorem gereğince bu çizge bir gruba kuazi izometrik değildir. @exr:gend-comb alıştırmasındaki tarağın sonsuz sayıda ucu vardır, ama bunların büyük bölümü yalıtılmıştır. Dolayısıyla o da bir gruba kuazi izometrik değildir.

Bir çarpımda, bir yuvarın çevresinden dolaşan yol her seferinde bir çarpan boyunca ilerler.

::: proposition prop:gend-product (Çarpımlar)
$G$ ve $H$ sonsuz ve sonlu üreteçli gruplar olsun. O zaman $G \times H$'nin tek bir ucu vardır.
:::

::: proof
$S$ ve $T$, $G$ ve $H$'nin sonlu üreteç kümeleri olsun. O zaman $S \times \{ 1 \}$ ve $\{ 1 \} \times T$ birlikte $G \times H$'yi üretir. Sonlu bir $K$ kümesi, bir $n$ için $Q = B_G(n) \times B_H(n)$ içindedir. Uzunlukları $n$'den büyük olan $g_1 \in G$ ve $h_1 \in H$ seçin. $Q$'nun dışındaki her $(g, h)$ noktasını, $Q$'dan kaçınan bir yolla $(g_1, h_1)$ noktasına bağlarız.

$|g| > n$ ise ikinci koordinatı $H$'nin üreteçleriyle $h$'den $h_1$'e değiştiririz. Birinci koordinat $g$ olarak kalır, bu yüzden yol $Q$'dan kaçınır. Artık ikinci koordinat, $|h_1| > n$ olan $h_1$'dir ve birinci koordinatı $g$'den $g_1$'e değiştiririz. $|h| > n$ ise birinci koordinatla başlarız. Dolayısıyla $Q$'nun dışı bağlantılıdır. $K$ çıkarılmış çizgenin her sonsuz bileşeni $Q$'nun dışında noktalar içerir. Dolayısıyla yalnız bir sonsuz bileşen vardır.
:::

Lambacı grubunda büyük koordinatın rolünü uzaktaki bir lamba oynar.

::: example ex:gend-lamplighter (Lambacı grubunun tek bir ucu vardır)
$L_2$'nin bir elemanı bir $(A, p)$ ikilisidir: $A$, yanan lambaların sonlu kümesi, $p$ ise adamın bulunduğu yerdir (@def:wmet-lamplighter). $a$ üreteci $p$'deki lambayı değiştirir, $t^{\pm1}$ ise $p \pm 1$'e atılan bir adımdır. $K_n$, $A \subseteq [-n, n]$ ve $|p| \leq n$ olan ikililerin kümesi olsun. Bu küme sonludur ve her sonlu küme bir $K_n$'nin içindedir. $q = n + 1$ olsun. $K_n$'nin dışındaki her $(A, p)$'yi $(\{ q \}, q)$'ya bağlarız ve bunu yaparken $K_n$'nin dışında kalırız.

Önce $|m| > n$ olan bir $m \in A$ lambasının yandığını varsayalım. Bu lamba yandığı sürece her durum $K_n$'nin dışındadır. Bu yüzden adam $q$'ya yürür ve oradaki lamba sönükse onu yakar. Artık $q$ lambası yanıyordur ve yolu o korur. Adam diğer bütün lambaları söndürür ve $q$'ya döner. $A \subseteq [-n, n]$ ise $|p| > n$ olur. Bu yüzden $p$'deki lamba sönüktür ve adam işe onu yakarak başlar. Dolayısıyla $L_2$'nin tek bir ucu vardır.
:::

$H(\mathbb{Z})$ Heisenberg grubunun da tek bir ucu vardır. Bu grubun, indeksi sonsuz olan sonsuz devirli $\langle z \rangle$ normal alt grubu vardır ve @exr:gend-normal uygulanabilir. $BS(1, 2)$ için @exr:gend-bs alıştırmasına bakın. Sonlu üreteçli iki grubun serbest çarpımının, çarpanlar aşikâr değilse ve her ikisinin mertebesi birden $2$ değilse, sonsuz sayıda ucu vardır (@exr:gend-free-product).

::: check chk:gend-number
1. $F_2 \times \mathbb{Z}$'nin kaç ucu vardır? $F_2 \times \mathbb{Z}/2$'nin kaç ucu vardır?
2. @thm:gend-number ispatı, iki değil de en az üç sonsuz bileşen olduğunu nerede kullanır?
3. $L_2$'de $(\emptyset, 5)$'ten $(\{ 3 \}, 3)$'e yürüyün ve $K_2$'nin dışında kalın. Kaç adıma ihtiyacınız var?
4. $T_3$ ve $T_4$ çizgelerinin uçlar uzayları hangileridir? Bunlar homeomorf mudur?
:::
