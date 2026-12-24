---
title: Yay ve eğri çizgeleri
source: content/G17-geometric-group-theory/10-mapping-class-groups/08-mcgs-graphs.md
source_hash: "8ae6db92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönüşüm sınıfları grubu, eğrilerin ve yayların çizgeleri üzerinde etki eder. Yayların çizgesinin, bütün yüzeyler için aynı olan bir sabitle hiperbolik olduğunu ispatlıyoruz [@henselprzytyckiwebb2015].

$S$ kapalı olsun ve boş olmayan bir $P$ işaretli noktalar kümesi taşısın. Bir yayın uçları $P$'dedir, belki ikisi de aynı noktadadır ve yayın içi $S \setminus P$'ye gömülüdür. Yay, içinde işaretli nokta bulunmayan bir diski sınırlamıyorsa *özsel*dir. $F$, her işaretli noktasında küçük bir delik açılmış $S$ olsun. $F$'de bir yayın uçları $\partial F$ üzerindedir ve izotopiler uçları çemberler boyunca kaydırabilir.

::: definition def:mcgs-arc-graph (Yay çizgesi)
$\mathcal{A}(S)$ **yay çizgesi**nin (arc graph) köşeleri, özsel yayların izotopi sınıflarıdır. Farklı iki sınıf, $F$'de ayrık temsilcileri varsa uzunluğu $1$ olan bir ayrıtla birleştirilir. Uzaklık için $d$ yazarız.
:::

Bir işaretli noktalı kürenin özsel yayı yoktur, iki işaretli noktalı kürenin ise bir sınıfı vardır. Diğer bütün durumlarda $\chi(F) < 0$ olur. O zaman $\tilde F$ evrensel örtüsü, sınır çemberinin bir parçası çıkarılmış kapalı bir disktir ve sınırı doğrulardan oluşur.

Uçları farklı olan transversal iki yay, ikigenleri ve *yarım ikigen*leri yoksa sıkıdır. Yarım ikigen, $F$'de her yayın bir parçası ve $\partial F$'nin bir parçası ile sınırlanan bir disktir; burada iki parça yalnızca bir köşe noktasında kesişir.

::: lemma lem:mcgs-arcs-tight (Sıkı yaylar) {lean="none: not in Mathlib"}
1. Sonlu sayıda özsel yay, izotopilerle ikişer ikişer sıkı hâle getirilebilir.
2. $a, b$ sıkı özsel yaylar olsun. $a$'nın bir yükseltmesi ile $b$'nin bir yükseltmesi en çok bir kez kesişir. Kesişirlerse dört uçları $\partial \tilde F$'nin dört farklı doğrusu üzerindedir.
3. Ayrık yaylara izotop olan sıkı yaylar ayrıktır.
:::

::: proof
1. @lem:mcgs-tight-family için verilen ispat, ikigenler ve yarım ikigenlerle de yürür. Üçüncü bir yay, en küçük olanın içinden bir yay kenarından öbürüne geçer. Aksi hâlde daha küçük bir tanesini kesip ayırır ya da özsel değildir.
2. Bir yükseltmenin uçları iki farklı doğru üzerindedir, çünkü yay özseldir. İki yükseltmenin iki kez kesiştiğini ya da kesişip ortak bir doğru üzerinde uçları olduğunu varsayalım. O zaman $\tilde F$'de, $a$'nın bir yükseltmesinin bir $\alpha$ parçası, $b$'nin bir yükseltmesinin bir $\beta$ parçası ve belki $\partial \tilde F$'nin bir $\epsilon$ doğru parçası ile sınırlanan bir $D$ diski vardır. En küçük olan birini alalım. Önceki gibi, hiçbir yükseltme $D$'nin içiyle kesişmez ve her $g \neq 1$ güverte dönüşümü için $D$ ile $gD$'nin içleri ayrıktır. Böyle hiçbir $g$ bir yayın bir yükseltmesini korumaz, çünkü bir yay kompakttır. $\epsilon$ ile $g\epsilon$ örtüşürse, bir yayın bir ucu bunlardan birinin içinde bulunur ya da $a$'nın bir ucu $b$'nin bir ucudur; her ikisi de dışlanmıştır. O hâlde $D$, $F$'ye gömülüdür ve bir ikigen ya da yarım ikigendir; bu bir çelişkidir.
3. Sıkı yaylar kesişirse iki yükseltme kesişir ve madde 2 gereğince her biri öbürünün uçlarını ayırır. Bir izotopi yükseltilir ve uçların bulunduğu doğruları korur. O hâlde yaylar her izotopiden sonra kesişir.
:::

## Tekboynuz yayları

$a$ ve $b$ sıkı olsun; $a$'nın bir $\alpha$ ucunu ve $b$'nin bir $\beta$ ucunu seçelim. $a$'nın $x$ ile $y$ arasındaki parçası için $[x, y]_a$ yazarız. $\pi$ öyle bir kesişme noktası olsun ki $a' = [\alpha, \pi]_a$ ile $b' = [\pi, \beta]_b$ yalnızca $\pi$'de kesişsin. O zaman $a' \cup b'$ yayına, köşe noktası $\pi$ olan bir *tekboynuz yayı* denir. Bu yay gömülüdür ve lemmanın 2. maddesi gereğince bir yükseltmesinin uçları farklı doğrular üzerindedir. O hâlde özseldir.

Tekboynuz yaylarını $a$'dan aldıkları parçalara göre, en uzunu önce gelecek şekilde sıralarız. Birinin $a$'dan aldığı parça bir başkasınınkinden uzunsa, $b$'den aldığı parça daha kısadır. $\mathcal{P}(a, b)$ tekboynuz yolu $(c_0, c_1, \dots, c_n)$ dizisidir; burada $c_0 = a$, $c_n = b$ ve $c_1, \dots, c_{n-1}$ bu sıradaki tekboynuz yaylarıdır. Bu yol, yazmadığımız $\alpha, \beta$ uçlarına bağlıdır, ama bunun dışında yalnızca izotopi sınıflarına bağlıdır. Gerçekten de $b$'nin yükseltmelerinin $a$'nın bir yükseltmesini kesme sırası bir izotopide değişmez. $\mathcal{P}(b, a)$ ters çevrilmiş yoldur (@fig:mcgs-unicorn).

::: figure fig:mcgs-unicorn {fig=g17-mcgs-unicorn width=1.0}
Altı işaretli noktalı bir küre üzerinde $(a, c_1, c_2, c_3, b)$ tekboynuz yolu. (a) $a$ ve $b$ yayları. (b), (c) ve (d) Köşe noktaları $\pi_3$, $\pi_2$, $\pi_1$ olan tekboynuz yayları. Ardışık yaylar itilerek birbirinden ayrılabilir.
:::

::: lemma lem:mcgs-unicorn (Tekboynuz yolları) {lean="none: not in Mathlib"}
$a, b, d$ ikişer ikişer sıkı özsel yaylar, $\alpha, \beta, \delta$ da bunların seçilmiş uçları olsun. İki köşeye, eşit ya da komşu iseler yakın diyelim.

1. $\mathcal{P}(a, b)$'nin ardışık yayları yakındır.
2. $c \in \mathcal{P}(a, b)$ için $\mathcal{P}(a, d)$'de ya da $\mathcal{P}(d, b)$'de yakın bir köşe vardır.
3. İkişer ikişer yakın olan $c_{ab} \in \mathcal{P}(a, b)$, $c_{bd} \in \mathcal{P}(b, d)$, $c_{ad} \in \mathcal{P}(a, d)$ vardır.
4. $0 \leq i < j \leq n$ için, $c_i$'nin $\alpha$ ucu ve $c_j$'nin $\beta$ ucu ile alınan $\mathcal{P}(c_i, c_j)$ yolu $(c_i, c_{i+1}, \dots, c_j)$ yoludur ya da $j = i + 2$ olur ve $c_i, c_j$ yakındır.
:::

::: proof
1. $c = a' \cup b'$ yayının köşe noktası $\pi$ olsun ve $a$'yı $\alpha$'dan başlayıp $\pi$'nin ötesine doğru izleyelim. $b'$ ile bir daha hiç karşılaşmazsak $c$, $c_1$'dir ve onu iterek $a$'dan ayırabiliriz. Aksi hâlde $\pi'$, $b'$'nin karşılaştığımız ilk noktası olsun. O zaman $u = [\alpha, \pi']_a \cup [\pi', \beta]_b$ bir tekboynuz yayıdır ve $c$'den bir önceki yaydır. $c$ ve $u$ yaylarının her iki uçta birer ortak parçası vardır ve $\pi$ ile $\pi'$ arasında ayrıktırlar. O hâlde $u$ itilerek $c$'den ayrılabilir. Simetri gereği $c_{n-1}$ ile $b$ yakındır.

2. $c \cap d = \emptyset$ ise $d$'yi alalım. Aksi hâlde $\sigma$, $\delta$'dan bakıldığında $c$'nin $d$ üzerindeki ilk noktası olsun. $\sigma \in a$ ise $[\alpha, \sigma]_a \cup [\sigma, \delta]_d$, $a$ ve $d$ için bir tekboynuz yayıdır. Bu yay $c$'den $\sigma$'da ayrılır ve onunla bir daha karşılaşmaz, bu yüzden itilerek $c$'den ayrılabilir. $\sigma \in b$ ise $\mathcal{P}(d, b)$'de bir yay elde ederiz.

3. Yaylardan ikisi, örneğin $a$ ile $b$, ayrıksa $c_{ab}, c_{bd}, c_{ad}$ için $a, b, a$ alalım. Bir $c_i$, $d$ ile kesişmiyorsa $c_i, d, d$ alalım. Aksi hâlde $\sigma_i$, $\delta$'dan başlayarak $c_i$'nin $d$ üzerindeki ilk noktası olsun ve $c_i = a_i \cup b_i$ yazalım. $\sigma_0 \in a$ ve $\sigma_n \in b$ olduğundan, $\sigma_i \in a_i$ ve $\sigma_{i+1} \in b_{i+1}$ olacak şekilde bir $i$ vardır. $a$ ile $b$ arasındaki simetri sayesinde, $\delta$'dan gelirken $\sigma_i$'nin $\sigma_{i+1}$'den önce geldiğini kabul edelim. $s = [\delta, \sigma_{i+1}]_d$ olsun. Bu parça $c_{i+1}$ ile yalnızca $\sigma_{i+1}$'de kesişir. $a \cap s$'nin noktaları arasında $\pi'$, $a$ boyunca $\alpha$'ya en yakın olanı olsun. Bu nokta vardır ve $a_i$'dedir, çünkü $\sigma_i \in s$. Şimdi $c_{ab} = c_{i+1}$, $c_{bd} = [\beta, \sigma_{i+1}]_b \cup s$ ve $c_{ad} = [\alpha, \pi']_a \cup [\pi', \delta]_d$ alalım. Bu seçimler gereğince bunlar yolların köşeleridir ve $c_{ab}, c_{bd}$, madde 2'deki gibi yakındır. Madde 1 gereğince $a_i$ ve $b_{i+1}$ yayları yalnızca $c_i$ ile $c_{i+1}$'in köşe noktalarında kesişir ve bu köşe noktalarından hiçbiri $[\beta, \sigma_{i+1}]_b \cap [\alpha, \pi']_a$'da değildir. O hâlde $c_{ad}$ ile $c_{bd}$'nin $d$'den ortak bir parçası vardır ve bundan sonra ayrıktırlar. Ayrıca $c_{ad}$, $a_{i+1}$'i izler, $c_{i+1}$'den onun köşe noktasında ayrılır ve onunla bir daha karşılaşmaz. O hâlde üçü ikişer ikişer yakındır.

4. Tekrar tekrar kullanarak ve simetri gereği, $i = 0$ ve $j = n - 1 \geq 2$ durumunu ele almak yeter. $c = c_{n-1} = a' \cup b'$ yayının köşe noktası $\pi$ olsun. $c$ son tekboynuz yayı olduğundan $a'$, $b$ ile yalnızca $\pi$'de kesişir. $\tilde c$, $a'$ parçası $b'$'nin ayrıldığı tarafa doğru itilerek $a$'dan ayrılmış $c$ olsun. O zaman $\tilde c \cap a = (b' \cap a) \setminus \{ \pi \}$ olur. $\tilde c$ ile $a$ sıkıysa, $a$ ve $\tilde c$ için tekboynuz yaylarının köşe noktaları $c_1, \dots, c_{n-2}$ yaylarınınkilerle aynıdır ve ispat biter.

Aksi hâlde $\tilde c$ ile $a$'nın en küçük bir $D$ ikigeni ya da yarım ikigeni vardır. $D$'nin $\tilde c$ üzerindeki kenarı, $a'$'nın itilmiş kopyasını içerir, çünkü $a$ ile $b$ sıkıdır. Bu kopya $a$ ile kesişmez. O hâlde $D$, $\tilde c$ üzerindeki kenarı $a'$'nın kopyası boyunca $\pi$'ye, sonra $b$ boyunca $a$'nın bir sonraki $\pi'$ noktasına giden bir yarım ikigendir. $a''$, $D$'nin $a$ üzerindeki kenarı olsun. $b$'nin $D$'ye $a''$'dan giren bir kolu yalnızca $a''$'dan ya da $\partial F$'den çıkabilirdi, bu da sıkılıkla çelişir. O hâlde $a''$, $b$ ile yalnızca $\pi'$'de kesişir ve $\pi \notin a''$ olur. Dolayısıyla $a''$, $\pi'$'den $a$'nın öbür ucuna gider, $\alpha$'ya değil. $\tilde c$'yi $D$'nin üzerinden iterek bir $\bar c$ yayına götürelim. Bu yay, itilerek $a''$'dan ayrılmış $a'' \cup [\pi', \beta]_b$ yayıdır. $\bar c$ ile $a$'nın sıkı olmadığını varsayalım. Aynı akıl yürütme, $a'$ yerine $a''$ ile, $b$'nin $a$ üzerinde $\pi$'den farklı öyle bir noktasını verir ki oradan $\alpha$'ya giden parça $b$ ile yalnızca bu noktada kesişir. Bu olanaksızdır, çünkü $a'$, $\pi$'de biter. O hâlde $\bar c$ ile $a$ sıkıdır ve kesişme noktaları, $\pi$ ve $\pi'$ dışında $b'$ ile $a$'nın kesişme noktalarıdır.

$\pi'$, $a$ ve $b$ için bir tekboynuz yayının köşe noktası değilse, ispat önceki gibi biter. Köşe noktasıysa, bu $u$ tekboynuz yayı $a$'nın en uzun parçasını taşır, çünkü $\pi'$'nin ötesinde $b$'nin hiçbir noktası yoktur. O hâlde $u = c_1$ olur. $a$'nın $\pi$ ile $\pi'$ arasındaki parçası, içinde $b'$ ile kesişmez. O hâlde madde 1 gereğince $u$, yolda $c$'den bir önceki yaydır. Dolayısıyla $j = 2$ olur. Üstelik $\bar c \cap a = \emptyset$ olur, bu yüzden $a$ ile $c$ yakındır.
:::

## Yay çizgesi hiperboliktir

::: theorem thm:mcgs-arc-graph (Hensel, Przytycki, Webb) {lean="none: not in Mathlib"}
$S$ kapalı ve $n \geq 1$ işaretli noktalı olsun, ama bir işaretli noktalı küre olmasın. O zaman $\mathcal{A}(S)$ bağlantılıdır. Kenarları jeodezik olan ve köşe noktaları çizgenin köşelerinde bulunan her üçgen için, her kenara uzaklığı en çok $7$ olan bir köşe vardır. Çizge, @def:hypg-hyperbolic anlamında $100$-hiperboliktir.
:::

::: proof
İki işaretli noktalı küre bir köşe verir. Diğer bütün durumlarda tekboynuz yolları herhangi iki köşeyi birleştirir.

*Adım 1.* $x_0, \dots, x_m$, $m \leq 2^r$ olmak üzere ikişer ikişer sıkı yaylar olsun ve her $i$ için $x_i, x_{i+1}$ yakın olsun. O zaman her $c \in \mathcal{P}(x_0, x_m)$ için bir $x_i$, $d(c, x_i) \leq r$ koşulunu sağlar. Bu, @lem:mcgs-unicorn içindeki 2. maddenin, $d$ ortadaki bir yay olmak üzere, $r$ kez kullanılmasıyla çıkar.

*Adım 2: her $c \in \mathcal{P}(a, b)$'nin, $a$'dan $b$'ye giden her $\mathcal{G}$ jeodeziğine uzaklığı en çok $6$'dır.* $c$, uzaklığı en büyük olan köşe, bu uzaklık $k$ ve $k \geq 1$ olsun. Yol boyunca $c$'den $a$'ya doğru gidelim ve $a'$, $d(a', c) = 2k$ olan ilk köşe olsun; böyle bir köşe yoksa $a' = a$ olsun. $b'$'yi $b$'ye doğru aynı şekilde tanımlayalım. $\mathcal{P}(a', b')$ yolu $c$'yi içerir. Aksi hâlde lemmanın 4. maddesi gereğince $a', c, b'$ ardışıktır ve $a', b'$ yakındır. O zaman her ikisinin de $c$'ye uzaklığı en çok $1 < 2k$ olur, dolayısıyla $a' = a$ ve $b' = b$ olur. Ama yakın iki yayın yolunda üçüncü bir köşe yoktur.

$a'', b'' \in \mathcal{G}$, $a'$ ve $b'$'ye en yakın köşeler olsun; o hâlde $d(a', a'') \leq k$ ve $d(b', b'') \leq k$ olur. O zaman $d(a'', b'') \leq 6k$ olur. $a'$'dan $a''$'ya, $\mathcal{G}$ boyunca $b''$'ye ve $b'$'ye, hep jeodezikler üzerinde gideriz. Bu yolun en çok $8k$ ayrıtı vardır. Adım 1 gereğince köşelerinden biri olan bir $x$ için $d(c, x) \leq \lceil \log_2 8k \rceil$ olur. $x \in \mathcal{G}$ ise $k$'nin seçimi gereğince $d(c, x) \geq k$ olur. $x$, $a'$ ile $a'' \neq a'$ arasındaysa $a' \neq a$ ve $d(c, x) \geq 2k - k = k$ olur. $b'$ tarafında da aynısı geçerlidir. O hâlde $k \leq 3 + \lceil \log_2 k \rceil$ olur ve bu $k \leq 6$ verir.

*Adım 3.* $a, b, d$ bir üçgenin köşe noktaları olsun. Onları sıkı hâle getirelim ve uçlar seçelim. Lemmanın 3. maddesindeki $c_{ab}, c_{bd}, c_{ad}$ yaylarını alalım. Adım 2 gereğince her birinin kendi kenarına uzaklığı en çok $6$'dır. O hâlde $c_{ab}$'nin her kenara uzaklığı en çok $7$'dir.

*Adım 4.* $x$, $a$'dan $b$'ye giden $\mathcal{G}$ kenarı üzerinde bir köşe olsun. $\mathcal{P}(a, b)$'nin her köşesi için $\mathcal{G}$'nin en çok $6$ uzaklıktaki bir noktasını işaretleyelim. Komşuların işaretleri arasındaki fark en çok $13$'tür, bu yüzden $x$'in bir işarete uzaklığı en çok $6$, yolun bir $c$ köşesine uzaklığı en çok $12$'dir. Lemmanın 2. maddesi ve adım 2 gereğince $c$'nin diğer iki kenarın birleşimine uzaklığı en çok $7$, $x$'inki ise en çok $19$'dur. Ayrıtların içindeki noktalar için $20$ elde ederiz. Bir üçgenin köşe noktaları ayrıtların içindeyse, kenarlarının $1$'den kısa olan uç parçalarını keselim. Geriye kalan ve üç kısa kenar, köşe noktaları çizgenin köşelerinde olan bir altıgen oluşturur. Dört üçgen onu doldurur, bu yüzden her kenar diğerlerinin $80$-komşuluğunda bulunur. Üçgen için bu, $100$'den küçük bir değer verir.
:::

::: definition def:mcgs-curve-graph (Eğri çizgesi)
$S_g$, cinsi $g \geq 2$ olan kapalı yüzey olsun. $\mathcal{C}(S_g)$ **eğri çizgesi**nin (curve graph) köşeleri, özsel eğrilerin izotopi sınıflarıdır. Bir ayrıt, ayrık temsilcileri olan farklı iki sınıfı birleştirir.
:::

Bu çizgeyi Harvey tanıttı [@harvey1981]. Çizge bağlantılıdır: bir kez kesişen iki eğri, sınırı her ikisiyle de kesişmeyen bir delikli bir simitte bulunur, bu yüzden @lem:mcgs-connected yolları verir. Ayıran bir eğri, ayırmayan bir eğriyle kesişmez. Masur ve Minsky $\mathcal{C}(S_g)$'nin hiperbolik olduğunu ispatladı [@masurminsky1999]. Daha kesin olarak, bütün $g \geq 2$ değerleri ve her jeodezik üçgen için, çizgenin bir köşesinin üç kenarın hepsine uzaklığı en çok $17$'dir [@henselprzytyckiwebb2015]. İspatı vermiyoruz.

::: proposition prop:mcgs-not-hyperbolic (Grup hiperbolik değildir) {lean="none: not in Mathlib"}
$g \geq 2$ için $\operatorname{Mod}(S_g)$ grubu hiperbolik değildir.
:::

::: proof
Grup, @thm:mcgs-dehn-lickorish gereğince sonlu üreteçlidir. İzotop olmayan ayrık iki özsel eğri $a, b$ alalım. O zaman $T_a$ ile $T_b$ değişmelidir. $T_a^mT_b^n = 1$ olsun. @lem:mcgs-partner gereğince $i(a, c) \geq 1$ ve $i(b, c) = 0$ olacak şekilde bir $c$ vardır. O hâlde $c = T_a^mT_b^n(c) = T_a^m(c)$ olur ve @eq:mcgs-twist-formula eşitliği $m = 0$ verir. Aynı şekilde $n = 0$ olur. O hâlde $\langle T_a, T_b \rangle \cong \mathbb{Z}^2$ olur ve @cor:hypg-no-plane uygulanır.
:::

::: check chk:mcgs-graphs
1. Üç işaretli noktalı kürenin yay çizgesinin kaç köşesi vardır?
2. $a$ ile $b$ sıkı olsun ve bir kesişme noktaları bulunsun. Uçların dört seçimi hangi tekboynuz yollarını verir?
:::
