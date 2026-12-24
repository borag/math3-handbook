---
title: Köşeler
source: content/G9-differential-topology/05-tubular-neighbourhoods/07-tubn-corners.md
source_hash: "ec261188"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1] \times [0, 1]$ karesi sınırı olan iki manifoldun çarpımıdır, ama bizim anlamımızda sınırı olan bir manifold değildir. Dört köşesi vardır. Bir diskin hiç köşesi yoktur, yine de karenin bir disk “olduğunu” söylemek isteriz. Bu kısım bunun nasıl söyleneceğini anlatır.

## Köşeler nereden gelir

$n \geq 2$ için $\mathbb{R}^n_{++}$, $[0, \infty)^2 \times \mathbb{R}^{n-2}$ kümesi olsun. Bu kümenin açık bir alt kümesinden çıkan bir dönüşüm, her noktanın yakınında $\mathbb{R}^n$'nin açık bir alt kümesi üzerinde pürüzsüz bir dönüşüme genişliyorsa pürüzsüzdür.

::: definition def:tubn-corners (Köşeleri olan manifold) {lean="none: Mathlib has corners in the model EuclideanQuadrant, and no pair of sides"}
Bu bölümde *köşeleri olan manifold*, $\mathbb{R}^n_{++}$'nın açık alt kümeleri üzerine haritalardan oluşan ve harita değişimleri pürüzsüz olan bir atlasla birlikte verilen, ikinci sayılabilir bir $W$ Hausdorff uzayıdır. $\partial_0W$ ve $\partial_1W$ adlı iki kapalı alt kümesi vardır; bunlar *kenarlar*dır. Her noktanın yakınında öyle bir $(x_1, \dots, x_n)$ haritası vardır ki $\partial_0W$ boştur ya da $\{ x_1 = 0 \}$ kümesidir, $\partial_1W$ boştur ya da $\{ x_2 = 0 \}$ kümesidir ve başka hiçbir koordinatın sınırı yoktur. $C = \partial_0W \cap \partial_1W$ kümesi *köşe kümesi*dir.
:::

Bir harita değişimi köşe noktalarını köşe noktalarına gönderir. Bir noktada başlayan ve kümenin içinde kalan bütün eğrilerin o noktadaki hız vektörleri bir koni oluşturur. Bu koni bir iç noktada $\mathbb{R}^n$'nin tamamı, tek bir kenarın noktasında bir yarı uzay, bir köşede ise bir $\{ v_1 \geq 0, v_2 \geq 0 \}$ kümesidir. Hiçbir doğrusal izomorfizma bu konilerden birini bir başkasına götürmez. Dolayısıyla $C$ kapalı bir alt kümedir ve $n - 2$ boyutlu, sınırı olmayan bir manifolddur. Her kenar, sınırı $C$ olan bir manifolddur.

Ana örnek bir çarpımdır. $X$ ve $Y$ sınırı olan manifoldlar ise $W = X \times Y$'nin kenarları $\partial X \times Y$ ve $X \times \partial Y$, köşe kümesi $\partial X \times \partial Y$'dir. Burada bir köşede yalnızca iki kenar buluşur. Bir küpün üç kenarın buluştuğu noktaları vardır ve bunları ele almıyoruz. Tek köşeli damlayı da dışarıda bırakıyoruz. Bu damlanın sınırı, köşeden yine kendisine giden tek bir yaydır: iki kenarı yoktur.

## Bir köşeyi yuvarlama

Fikir düzlemdedir. Kutupsal koordinatlarda çeyrek düzlem, $0$ ile $\pi/2$ arasındaki $\alpha$ açılarıyla verilir. Açıyı iki katına çıkarın:
$$ q(\rho \cos \alpha, \rho \sin \alpha) = (\rho \cos 2\alpha, \rho \sin 2\alpha) , \qquad q(s, t) = \frac{1}{\sqrt{s^2 + t^2}} \, (s^2 - t^2, \ 2st) . $$ {#eq:tubn-doubling}
Bu, @fig:tubn-corner içindeki gibi, $[0, \infty)^2$ çeyrek düzleminden $\{ (a, b) : b \geq 0 \}$ yarı düzlemi üzerine bir homeomorfizmadır. Köşenin dışında bir difeomorfizmadır. Köşede pürüzsüz değildir: sınır, $q$'nun öncesinde bir dik açıyla döner, sonrasında ise dümdüz devam eder.

::: figure fig:tubn-corner {fig=g9-tubn-corner width=0.95}
@eq:tubn-doubling ile verilen $q$ dönüşümü. (a) Köşe çevresindeki çemberler ve ışınlarla çeyrek düzlem. (b) Bunların yarı düzlemdeki görüntüleri. Köşedeki bütün açılar iki katına çıkar ve köşeye olan uzaklıklar aynı kalır.
:::

Genel durum için köşe kümesinin bir yakasına ihtiyacımız var. Bu, $C \times [0, 1)^2$'den $C$'nin $W$ içindeki açık bir komşuluğu üzerine, $c(y, 0, 0) = y$ koşulunu sağlayan bir $c$ difeomorfizmasıdır. $c(y, 0, t)$ noktaları $\partial_0W$ içinde, $c(y, s, 0)$ noktaları $\partial_1W$ içindedir.

::: proposition prop:tubn-corners (Köşeleri pürüzsüzleştirme) {lean="none: Mathlib has no smoothing of corners"}
$W$, köşe kümesi $C$ olan, köşeleri olan bir manifold olsun.

1. Köşe kümesinin bir $c$ yakası vardır. $W$ uzayı üzerinde, şu iki özelliği taşıyan yalnız bir tane sınırı olan pürüzsüz manifold yapısı vardır. Bu yapı $W \setminus C$ üzerinde verilen yapıyla uyuşur ve $(\mathrm{id} \times q) \circ c^{-1}$, $c$'nin görüntüsünden $C \times \{ (a, b) : b \geq 0 \}$'ın açık bir alt kümesi üzerine bir difeomorfizmadır. Bu manifoldu $W_c$ ile gösteririz. Sınırı $\partial_0W \cup \partial_1W$'dir.
2. $C$ kompakt olsun, $c'$, $C$'nin başka bir yakası olsun ve $U$, $C$'nin bir komşuluğu olsun. $W_c$'den $W_{c'}$'ne bir difeomorfizma olan bir $\Theta \colon W \to W$ homeomorfizması vardır. Bu dönüşüm her kenarı kendisine götürür ve $C$ üzerinde ve $U$ dışında özdeşliktir.
:::

::: proof
*Madde 1, yaka.* @thm:tubn-collar içindeki madde 1'in ispatını tekrarlarız. Oradaki gibi, $C$'nin bir $\mathbb{R}^K$ içine kapsanması ve bir retraksiyon, $C$'nin bir komşuluğundan $C$'ye, $C$ üzerinde $r(y) = y$ olan pürüzsüz bir $r$ dönüşümü verir. Birimin ayrışımı burada, sınırı olan bir manifolddakiyle aynı nedenle vardır. Onunla $x_1$ yerel fonksiyonlarını, $\partial_0W$ ile kesişmeyen haritalarda ise $1$'i toplarız. Bu, $W$ üzerinde tam $\partial_0W$ üzerinde sıfır olan, başka yerde sıfır olmayan pürüzsüz bir $b_0 \geq 0$ fonksiyonu verir. Aynı yolla $\partial_1W$ için $b_1$'i elde ederiz. Bir köşe noktasının yakınında, pürüzsüz $g_0, g_1 > 0$ ile $b_0 = x_1 g_0$ ve $b_1 = x_2 g_1$ olur.

Dolayısıyla $G = (r, b_0, b_1)$'in $C$'nin bir noktasındaki diferansiyeli $TC$ üzerinde özdeşliktir ve $\partial/\partial x_1$ ile $\partial/\partial x_2$'yi, son bileşenleri $(g_0, 0)$ ve $(0, g_1)$ olan vektörlere gönderir. Bu diferansiyel bir izomorfizmadır. $g_0$, $g_1$ ve $r$'yi $\mathbb{R}^n$'nin açık bir alt kümesine genişletin. Genişletilmiş $b_0$ ve $b_1$'in işaretleri $x_1$ ve $x_2$'nin işaretleridir. Dolayısıyla ters fonksiyon teoremi gereğince $G$, noktanın $W$ içindeki bir komşuluğunu $C \times [0, \infty)^2$'nin açık bir alt kümesi üzerine difeomorf olarak götürür. İspatın geri kalanı aynıdır: $G$, $C$'nin bir komşuluğu üzerinde birebirdir, görüntüsü $s, t < \varepsilon(y)$ olan bütün $(y, s, t)$'leri içerir ve $c(y, s, t) = G^{-1}(y, \varepsilon(y)s, \varepsilon(y)t)$ olur.

*Madde 1, pürüzsüz yapı.* $W \setminus C$ ve $c(C \times [0, 1)^2)$ açık kümeleri $W$'yi örter. Birincisi sınırı olan bir manifolddur. İkincisine, $(\mathrm{id} \times q) \circ c^{-1}$'i bir difeomorfizma yapan yapıyı veririz. Kesişim üzerinde iki yapı uyuşur, çünkü $c$ bir difeomorfizmadır ve $q$ da köşenin dışında bir difeomorfizmadır.

*Madde 2.* @thm:tubn-collar içindeki madde 2'de olduğu gibi, $f = c'^{-1} \circ c = (p, u, v)$'ye $C \times \{(0, 0)\}$ yakınında mikroskop altında bakarız. Burada $p(y, 0, 0) = y$ olur; $u = 0$ ancak ve ancak $s = 0$ ise, $v = 0$ da ancak ve ancak $t = 0$ ise sağlanır. Dolayısıyla $(u, v)$'nin $(y, 0, 0)$'daki birinci türevleri, pozitif elemanları $u_s(y)$ ve $v_t(y)$ olan bir köşegen matris oluşturur. Şu dönüşümlere bakalım:
$$ f_\tau(y, s, t) = \bigl( p(y, \tau s, \tau t), \ \tfrac1\tau u(y, \tau s, \tau t), \ \tfrac1\tau v(y, \tau s, \tau t) \bigr) , \qquad f_0(y, s, t) = (y, \ u_s(y) s, \ v_t(y) t) $$ {#eq:tubn-corner-microscope}
Bunlar, $\tau \in [0, 1]$ ile birlikte bütün değişkenlerde pürüzsüzdür. $f_0$'dan sonra, iki pozitif çarpanın $1$ ile dışbükey bileşimlerini alarak özdeşliğe kadar devam ederiz. Bu yol üzerindeki bütün dönüşümler, $C \times \{(0,0)\}$'ın $C \times [0,1)^2$ içindeki aynı komşuluğundan açık kümeler üzerine difeomorfizmalardır ve $s = 0$ ile $t = 0$ kümelerinin her birini kendisine gönderirler. Bu komşuluğu, bütün görüntüler $C \times [0, 1)^2$ içinde kalacak kadar küçük alın.

$c'(f_\tau(y, s, t))$ noktalarının hızı, $C$ yakınında zamana bağlı bir alandır. Bu alan $C$ üzerinde sıfırdır ve her iki kenara teğettir. Onu, $U$ içinde kompakt destekli olan ve $C$ yakınında $1$ olan bir fonksiyonla çarpın. @lem:tubn-time-flow için verilen ispat, $W$ üzerinde böyle bir alan için de geçerlidir: bir kenarda başlayan bir eğri o kenarda kalır, çünkü alan kenar üzerinde bir alana kısıtlanır. Dolayısıyla alanın, köşeleri olan manifold olarak $W$'nin difeomorfizmalarından oluşan bir akışı vardır. @thm:tubn-collar içindeki gibi, akışın son dönüşümü $\Theta$, $C \times \{(0, 0)\}$ yakınında $\Theta \circ c = c'$ eşitliğini sağlar. Dolayısıyla $\Theta$, $C$ yakınındaki yeni haritalarda $C \times \{ b \geq 0 \}$'ın özdeşliğidir. $C$'nin dışında ise ortak yapı için bir difeomorfizmadır.
:::

$2\alpha$ fonksiyonu birçok seçimden biridir. $\lambda$, $[0, \pi/2]$'den $[0, \pi]$'ye $\lambda(0) = 0$ olan herhangi bir difeomorfizma olsun. Bu da difeomorf bir sonuç verir. Bunu görmek için çeyrek düzlemin $(\rho, \alpha)$ noktasını $(\rho, \mu_\rho(\alpha))$'ya götürün. Burada $\mu_\rho(\alpha)$, küçük $\rho$ için $\lambda^{-1}(2\alpha)$'dır, $\rho \geq 1/2$ için $\alpha$'dır ve bunların arasında bir dışbükey bileşimdir. Bu dönüşüm köşenin dışında bir difeomorfizmadır ve köşenin yakınında yeni haritalardan birini öbürüne taşır.

Geri dönüş yolu da vardır. $Y$ sınırı olan pürüzsüz bir manifold olsun ve $\partial Y$'nin koboyutu $1$ olan kapalı bir $C$ altmanifoldu $\partial Y$'yi iki kenara ayırsın. $\partial Y$'nin bir yakası ve $C$'nin $\partial Y$ içindeki bir tüpü, $C$ yakınında $(y, a, b)$ koordinatlarını verir ve $q^{-1}$, $C$ boyunca bir köşe oluşturur.

## İki diskin çarpımı

::: example ex:tubn-disc-product (İki diskin çarpımı bir disktir)
$k, l \geq 1$ ve $W = D^k \times D^l$ olsun. $b_0 = 1 - |x|^2$ ve $b_1 = 1 - |y|^2$ ile şu dönüşüme bakalım:
$$ c(u, w, s, t) = \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 - t} \, w \bigr) , \qquad u \in S^{k-1}, \ w \in S^{l-1}, \ s, t \in [0, 1) $$ {#eq:tubn-disc-corner}
Bu dönüşüm $S^{k-1} \times S^{l-1}$ köşe kümesinin bir yakasıdır. Bu yakada $b_0 = s$ ve $b_1 = t$ olur. $W_c$'nin $D^{k+l}$'ye difeomorf olduğunu gösteririz.

*Bir yükseklik fonksiyonu.* $b = 2b_0b_1 / \sqrt{b_0^2 + b_1^2}$ ve köşe kümesi üzerinde $b = 0$ olsun. @eq:tubn-doubling gereğince bu, $q$'nun ikinci koordinatıdır; dolayısıyla $b$, $W_c$ üzerinde pürüzsüzdür ve köşe kümesinde $db \neq 0$ olur. Öbür noktalarda $b$, $b_0$ ve $b_1$'in pürüzsüz bir fonksiyonudur ve türevleri şunlardır:
$$ \frac{\partial b}{\partial b_0} = \frac{2b_1^3}{(b_0^2 + b_1^2)^{3/2}} , \qquad \frac{\partial b}{\partial b_1} = \frac{2b_0^3}{(b_0^2 + b_1^2)^{3/2}} . $$ {#eq:tubn-height-derivatives}
$\sqrt{b_0^2 + b_1^2} \leq \sqrt2 \max(b_0, b_1)$ olduğundan $b \geq \sqrt2 \min(b_0, b_1)$ olur. Dolayısıyla $b \leq 1$ olan yerde $b_0$ ve $b_1$'den biri $1$'den küçüktür. $b_0 < 1$ ve $b_1 > 0$ ise $db_0 \neq 0$ ve $db \neq 0$ olur. $b_1 = 0 < b_0$ ise $db_1 \neq 0$ ve $db \neq 0$ olur. Öbür durumlar, $b_0$ ile $b_1$'in yerleri değiştirilerek aynı biçimde elde edilir. Demek ki $b \leq 1$ olan yerde $b$'nin kritik noktası yoktur.

*İçeri itme.* $W_c$ üzerinde bir metrik seçin. $\operatorname{grad} b / |\operatorname{grad} b|^2$ alanının bir kesme fonksiyonuyla çarpımının, $b \leq 3/4$ bölgesinde $b$'yi $1$ hızıyla artıran bir akışı vardır. Bu akış sınırda başlar ve $\partial W_c \times [0, 3/4]$'ten bu bölge üzerine bir difeomorfizma verir. Yüksekliği, $[0, 3/4]$'ten $[1/2, 3/4]$'e giden ve $3/4$ yakınında özdeşlik olan bir difeomorfizmayla değiştirin. Dolayısıyla $W_c$, $Y = \{ b \geq 1/2 \}$'ye difeomorftur ve $Y$, $W$'nin iç kısmında yer alır; orada pürüzsüz yapı $\mathbb{R}^{k+l}$'nin yapısıdır.

*Bölge yıldız biçimlidir.* Orijinden çıkan bir ışın üzerinde $b_0$ ve $b_1$ büyümez ve bunlardan birinin türevi negatiftir. @eq:tubn-height-derivatives gereğince $b$, sıfırdan farklı bir türevle azalır. Orijinde $b = \sqrt2$ olur. Dolayısıyla $e \in S^{k+l-1}$ yönündeki her ışın $b = 1/2$ ile tek bir $R(e)e$ noktasında kesişir ve kapalı fonksiyon teoremi gereğince $R$ pürüzsüz ve pozitiftir. Demek ki $Y = \{ \lambda e : 0 \leq \lambda \leq R(e) \}$ olur.

*Yıldızdan yuvara.* $0 < \delta < \min(1, \min R)$ olsun ve $\chi \colon [0, \infty) \to [0, 1]$, $0$ yakınında $\chi = 1$ ve $\lambda \geq \delta$ için $\chi = 0$ olan pürüzsüz bir fonksiyon olsun. $g(\cdot, e)$, $g(0, e) = 0$ olan ve türevi $\chi + a(e)(1 - \chi)$ olan fonksiyon olsun. Burada $a(e) > 0$, $g(R(e), e) = 1$ eşitliğini sağlayan sayıdır. $\lambda e \mapsto g(\lambda, e)e$ dönüşümü $Y$'den $D^{k+l}$ üzerine bir difeomorfizmadır ve orijinin yakınında özdeşliktir.
:::

$k = l = 1$ için bu, kare ve disk hakkındaki önermedir. Genel duruma sonraki bölümde ihtiyacımız olacak: orada $D^k \times D^l$, bir manifolda yapıştırılan parçadır.

Örneğin son adımı kendi başına da yararlıdır. $\mathbb{R}^n$ içinde yıldız biçimli olan ve yarıçap fonksiyonu $R$ pürüzsüz ve pozitif olan kompakt bir bölge $D^n$'ye difeomorftur.

::: check chk:tubn-corners
1. $[0, 1] \times [0, 1]$'in ve $D^2 \times [0, 1]$'in iki kenarını ve köşe kümesini söyleyin.
2. $q(1, 1)$ ve $q(3, 4)$ değerlerini hesaplayın. Bir $(s, t)$ vektörünün görüntüsünün uzunluğu nedir?
3. Çeyrek düzlemin sınırının $q$ altındaki görüntüsü yarı düzlemdeki hangi pürüzsüz eğridir? $q^{-1}$ bu eğri boyunca neden pürüzsüz değildir?
4. @prop:tubn-corners içindeki madde 2'de, $(u, v)$'nin birinci türevlerinin matrisi neden köşegendir?
:::
