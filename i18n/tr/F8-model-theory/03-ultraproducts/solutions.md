---
title: Çözümler
source: content/F8-model-theory/03-ultraproducts/solutions.md
source_hash: "9a48f393"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ulpr-opening
1. $[a] = 0$, çünkü sonlu sayıda $p$ dışında bütün $p$ için $a(p) = 0$'dır.
2. Hiç ya da iki. Bir cisimde $s^2 = -1$ ise $x^2 + 1 = (x - s)(x + s)$ olur, dolayısıyla çözümler yalnızca $s$ ve $-s$'dir. Karakteristik 2 olmadığından bunlar farklıdır. Hangi durumun ortaya çıktığı $U$'ya bağlıdır.
3. Cisim $\mathbb{F}_5$'e izomorftur. Evet, orada $-1 = 4 = 2^2$'dir.
:::

::: answer chk:ulpr-los
1. Evet. $c$, $i \mapsto i$ fonksiyonunun sınıfı olsun. @prop:ulpr-definable-sets gereğince $D$, $x > c$ olan $x$'lerin kümesidir.
2. $i \mapsto i$'nin $c$ sınıfı her $m \in \mathbb{N}$'nin üstündedir, çünkü sonlu sayıda $i$ dışında bütün $i$ için $i > m$'dir. En büyük eleman yoktur, çünkü her $m \in \mathbb{N}$ için $m + 1 \in \mathbb{N}$'dir. $\mathbb{N} = \prod_i D_i / U$ olduğunu varsayalım. Bu küme boş değildir ve $c$ onun bir üst sınırıdır. $D_i$ için bir sembolle Łoś teoremi gereğince, $U$'ya göre hemen hemen bütün $i$ için $D_i$ kümesi boş değildir ve $i$ onun bir üst sınırıdır. Dolayısıyla bu $i$'ler için $D_i$'nin en büyük elemanı vardır ve $\mathbb{N}$ ultraçarpımının da vardır. Bu yanlıştır.
3. Hiçbiri için. $p$ tek sayıysa $1$ ile $-1$'in kareleri aynıdır, dolayısıyla $f_p$ birebir değildir ve $\mathbb{F}_p$ sonlu olduğundan örten değildir. Demek ki $f_p$ yalnızca $p = 2$ için örtendir ve $\{2\} \notin U$'dur. Łoś teoremi gereğince ultraçarpım örten değildir.
:::

::: answer chk:ulpr-size
1. @thm:ulpr-size-countable gereğince $2^{\aleph_0}$ elemanı vardır. Değişiklikten sonra, çift sayıların kümesi $U$ içindeyse 3 eleman vardır. Değilse tek sayıların kümesi $U$ içindedir ve $2^{\aleph_0}$ eleman vardır.
2. $U$'ya göre hemen hemen bütün $i$ için $k(i) \geq m$ olduğu iddiasında. Bu iddia, $U$'ya göre hemen hemen bütün $i$ için $i \geq m$ olmasını gerektirir.
3. $2^{\aleph_0}$. Ultrafiltre düzenlidir, dolayısıyla @thm:ulpr-size-regular $\lvert \mathbb{R} \rvert^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$ verir.
:::

::: answer chk:ulpr-saturation
1. Evet. $m \in \mathbb{N}$ için $x > m$ ve $n \in \mathbb{N}$ için $x < d_n$ koşullarını alın. Bunların sonlu sayıda tanesi için $m$, geçen en büyük sayı, $d_n$ de geçen en küçük eleman olsun. O zaman $m + 1$ bir çözümdür, çünkü $d_n$, $\mathbb{N}$'nin tamamının üstündedir. @thm:ulpr-countable-saturation gereğince ortak bir çözüm vardır.
2. Kesişimin boş olması. Bu, hiçbir $i$'nin bütün $Y_n$'lerin içinde olmadığını söyler, dolayısıyla $i \in Y_n$ olan en büyük bir $n$ vardır.
3. Hayır. O zaman $\Sigma$ kendisinin sonlu bir parçasıdır ve hipotez iddianın kendisidir.
:::

::: answer chk:ulpr-classes
1. Elemanter denklik altında kapalıdır, çünkü sonlu bir yapıya elemanter denk olan bir yapı ona izomorftur (@cor:mstr-common-extension). @ex:ulpr-no-axioms örneğindeki $\mathbb{Z}/n$ grupları nedeniyle ultraçarpımlar altında kapalı değildir.
2. $\sigma$'nın cisim aksiyomlarıyla birlikte sınıfı betimlediğini varsayalım. O zaman $\sigma$, $\mathbb{K}$ içinde doğrudur, dolayısıyla en az bir $p$ için $\mathbb{F}_p$ içinde doğrudur. O zaman $\mathbb{F}_p$'nin karakteristiği 0'dır ve bu yanlıştır.
3. $\sigma$ cümlesi $\mathfrak{N}$ içinde $X_\sigma \in U$ olduğu için doğrudur. Bir $\Delta$'nın esas ultrafiltresi için ultraçarpım $\mathfrak{N}_\Delta$'ya izomorftur ve bu yapının yalnızca $\Delta$'nın cümlelerini sağlaması gerekir.
:::

::: answer chk:ulpr-isomorphic
1. Hayır. $\mathbb{Q}$'nun ve $\mathbb{Q}(t)$'nin cebirsel kapanışları sayılabilirdir ve elemanter denktir (@prop:mstr-spectra). Aşkınlık dereceleri 0 ve 1'dir, dolayısıyla izomorf değildirler. Teorem yalnızca ultrakuvvetlerin bir izomorfizmasını verir.
2. Her ardıl adım en çok iki eleman ekler. Bir $\alpha < \omega_1$ limitinde tanım kümesi sayılabilir sayıda sayılabilir kümenin birleşimidir, çünkü $\alpha$ sayılabilirdir.
3. $f$ birleşiminin örten olması için. Bu olmadan $f$, $\mathfrak{M}^*$'ın $\mathfrak{N}^*$ içine bir elemanter gömmesidir.
:::

::: answer chk:ulpr-pseudofinite
1. $(\mathbb{N}, <)$ sözde sonlu değildir. “$<$ son elemanı olmayan bir doğrusal sıralamadır” cümlesi onda doğrudur ve cümlenin sonlu modeli yoktur. Üzerinde hiçbir yapı bulunmayan sonsuz bir küme sözde sonludur. $\{1, \dots, n\}$ kümelerinin esas olmayan bir ultrafiltre üzerindeki bir ultraçarpımına elemanter denktir, çünkü bütün sonsuz kümeler aynı cümleleri sağlar (@prop:mstr-spectra).
2. Evet. Asallar üzerinde esas olmayan bir $U$ ile $H = \prod_p (\mathbb{Z}/p) / U$ olsun. $k \geq 1$ için $x \mapsto kx$ dönüşümü, her $p > k$ için $\mathbb{Z}/p$'nin bir birebir örten dönüşümüdür, dolayısıyla $H$'nin de bir birebir örten dönüşümüdür. Demek ki $H$, $\mathbb{Q}$ üzerinde bir vektör uzayıdır ve $H \neq 0$'dır. $\mathbb{Q}$ üzerindeki sıfırdan farklı vektör uzaylarının teorisi tamdır (@prop:mstr-spectra), dolayısıyla $(H, +) \equiv (\mathbb{Q}, +)$ olur. Özel olarak $x \mapsto 2x$ dönüşümü bir çelişki vermez, çünkü örtendir.
3. Hayır. $\mathbb{Q}(\sqrt{2})$ ve $\mathbb{Q}(\sqrt{3})$ cisimleri 2. dereceden, izomorf olmayan genişlemelerdir; bu, @prop:ulpr-field-extensions ile çelişir.
:::

::: answer chk:ulpr-ax-kochen
1. $\mathbb{Q}_p$ içinde toplam $p$'dir; $p^0$'daki basamağı $0$, $p^1$'deki basamağı $1$'dir. $\mathbb{F}_p((t))$ içinde toplam $0$'dır.
2. İstisnaların sonlu kümesi cümleye bağlıdır, dolayısıyla bir $p$ için farklı değer alan cümleler olabilir. Her zaman bir tane vardır: $\chi_p$, $\mathbb{F}_p((t))$ içinde doğru, $\mathbb{Q}_p$ içinde yanlıştır.
3. Bu $\mathbb{Q}_p$ üzerinde $d^2$'den çok değişkenli $d$. dereceden her formun aşikâr olmayan bir sıfırı vardır. $d^2 + 1$'den çok değişken için öbürlerinin yerine $0$ koyun. Yeni form sıfır polinomuysa her nokta onun bir sıfırıdır.
:::

::: answer chk:ulpr-hyperreals
1. Standart kısımlar $9$ ve $2$'dir. İkincisi için $\frac{2 + \varepsilon}{1 - \varepsilon} - 2 = \frac{3 \varepsilon}{1 - \varepsilon}$ sonsuz küçüktür.
2. İkisi de yoktur. $\delta$ pozitif ve sonsuz küçükse $\delta / 2$ ve $2 \delta$ da öyledir.
3. İkincisi yanlıştır. Sonsuz küçük sayıların kümesi boş değildir ve $1$ onun bir üst sınırıdır. Bir en küçük üst sınır $s$ pozitiftir. $s$ sonsuz küçükse $2s$ sonsuz küçüktür ve $s$'den büyüktür. Değilse $s / 2$ daha küçük bir üst sınırdır. Birinci önerme elemanlar hakkında bir cümledir, dolayısıyla aktarılır. İkincisi bütün alt kümelerden söz eder ve ${}^*\mathbb{R}$ içinde aktarım onu yalnızca içsel kümeler için verir.
:::

## Alıştırmalar

::: solution exr:ulpr-principal
Tanım gereğince $S \in U$ ancak ve ancak $i_0 \in S$ ise geçerlidir. Dolayısıyla $[a] = [b]$ ancak ve ancak $a(i_0) = b(i_0)$ ise geçerlidir. Bu, dönüşümün iyi tanımlı ve birebir olduğunu gösterir. Örtendir: $m \in M_{i_0}$ için $a(i_0) = m$ olan ve başka yerlerde herhangi değerler alan bir $a$ fonksiyonu alın; çarpanlar boş olmadığından böyle değerler vardır.

Bir $R$ bağıntı sembolü ve fonksiyonlardan oluşan bir $a$ sıralısı için $R([a])$, ultraçarpımda ancak ve ancak $\{i : R(a(i)) \text{ şunun içinde doğrudur: } \mathfrak{M}_i\}$ kümesi $i_0$'ı içeriyorsa doğrudur. Bu, $R(a(i_0))$'ın $\mathfrak{M}_{i_0}$ içinde doğru olması demektir. Bir $F$ fonksiyon sembolü $F([a]) = [i \mapsto F(a(i))]$ verir ve bu $F(a(i_0))$'a gider. Bir $c$ sabiti, $i$'deki değeri $c$'nin $\mathfrak{M}_i$ içindeki anlamı olan fonksiyonun sınıfıdır ve bu, $\mathfrak{M}_{i_0}$ içindeki anlama gider.
:::

::: solution exr:ulpr-characteristic
1. $U$, $q$ asalının esas ultrafiltresiyse ultraçarpım $\mathbb{F}_q$'ya izomorftur ve karakteristiği $q$'dur. $U$ esas değilse @ex:ulpr-characteristic gereğince karakteristik 0'dır.
2. $p \neq 2, 5$ için $a(p)$, $10$'un $\mathbb{F}_p$ içindeki tersi olsun ve $a(2) = a(5) = 0$ olsun. O zaman ikisi dışında bütün $p$ için $10 \cdot a(p) = 1$ olur, dolayısıyla $10 \cdot [a] = 1$. $2, 3, 5, 7, 11, 13$'teki değerler $0, 1, 0, 5, 10, 4$'tür, çünkü $10 \cdot 1 = 9 + 1$, $10 \cdot 5 = 49 + 1$, $10 \cdot 10 = 99 + 1$ ve $10 \cdot 4 = 39 + 1$'dir. $2$ ve $5$'teki değerler önemli değildir.
:::

::: solution exr:ulpr-groups
Grup aksiyomları cümlelerdir ve “tam olarak $n$ eleman vardır” da bir cümledir. Bunlar her $G_i$ içinde doğrudur, dolayısıyla Łoś teoremi gereğince ultraçarpımda doğrudur.

$n$ elemanlı bir grup, ancak ve ancak
$$ \exists x \, \forall y \, (y = x \vee y = x x \vee \dots \vee y = x x \cdots x) $$
cümlesi onda doğruysa devirlidir; burada son çarpımın $n$ çarpanı vardır. Dolayısıyla ultraçarpım, ancak ve ancak $U$'ya göre hemen hemen bütün $i$ için $G_i$ devirliyse devirlidir.
:::

::: solution exr:ulpr-infinitely-small
1. Bir eleman, ancak ve ancak sonluysa ve standart kısmı 0 ise sonsuz küçüktür. @prop:ulpr-standard-part gereğince $\operatorname{st}(\delta + \delta') = 0 + 0$, $\operatorname{st}(\delta \delta') = 0 \cdot 0$ ve $\operatorname{st}(x \delta) = \operatorname{st}(x) \cdot 0$ olur. Üçü de 0'dır.
2. $x$ sonsuz küçük değilse $\lvert x \rvert \geq r$ olan bir $r > 0$ gerçek sayısı vardır. Dolayısıyla $x \neq 0$ ve $\lvert 1/x \rvert \leq 1/r$ olur.
3. Kısım 3.9'daki $\varepsilon$ ile önce $\varepsilon^2 / \varepsilon = \varepsilon$, sonra $2 \varepsilon / \varepsilon = 2$ ve $\varepsilon / \varepsilon^2 = 1 / \varepsilon$ alın.
:::

::: solution exr:ulpr-few-factors
1. $S_j$, $\mathfrak{M}_i \cong \mathfrak{N}_j$ olan $i$'lerin kümesi olsun. O zaman $S_1 \cup \dots \cup S_k = I$ olur. Hiçbir $S_j$, $U$ içinde olmasaydı bütün $I \setminus S_j$ tümleyenleri $U$ içinde olurdu, kesişimleri de $U$ içinde olurdu; ama kesişim boştur. Öyleyse $S_j \in U$ olsun. $i \in S_j$ için $h_i \colon \mathfrak{M}_i \to \mathfrak{N}_j$ bir izomorfizma, $i \notin S_j$ için $h_i \colon M_i \to N_j$ herhangi bir fonksiyon olsun. $a \in \prod_i M_i$ için $h(a)(i) = h_i(a(i))$ olsun. Her $\varphi$ formülü, her $a$ sıralısı ve her $i \in S_j$ için $\varphi(a(i))$, $\mathfrak{M}_i$ içinde ancak ve ancak $\varphi(h(a)(i))$, $\mathfrak{N}_j$ içinde doğruysa doğrudur. İki kez kullanılan Łoś teoremi gereğince
$$ \prod_{i \in I} \mathfrak{M}_i / U \models \varphi([a]) \iff \mathfrak{N}_j^I / U \models \varphi([h(a)]) . $$
$x = y$ formülü için bu, $[a] \mapsto [h(a)]$ dönüşümünün iyi tanımlı ve birebir olduğunu söyler. Öbür formüller onun bütün sembolleri koruduğunu gösterir. Örtendir: $b \colon I \to N_j$ için, $i \in S_j$ ise $a(i) = h_i^{-1}(b(i))$, $i \notin S_j$ ise herhangi bir değer alın.

2. Sonlu bir dilde, evreni $\{1, \dots, m\}$ olan yalnızca sonlu sayıda yapı vardır. Dolayısıyla izomorfizma farkıyla en çok $n$ elemanlı sonlu sayıda yapı vardır. $\mathfrak{N}_1, \dots, \mathfrak{N}_k$, ortaya çıkan her izomorfizma tipi için bir tane olmak üzere, çarpanlar olsun. 1. madde gereğince ultraçarpım bir $\mathfrak{N}_j$'nin bir ultrakuvvetine izomorftur. $\mathfrak{N}_j$ sonlu olduğundan bu ultrakuvvet $\mathfrak{N}_j$'ye izomorftur (@exr:lsk-finite-ultrapower).
:::

::: solution exr:ulpr-torsion
1. $\exists x \, (x \neq 0 \wedge x + x = 0)$ cümlesi $\mathbb{Z}/n$ içinde ancak ve ancak $n$ çift sayıysa doğrudur. Dolayısıyla $H$'nin mertebesi 2 olan bir elemanı, ancak ve ancak çift sayıların kümesi $U$ içindeyse vardır.
2. $k \geq 1$ için $D_k$, $k$'nin en az 1 olan katlarının kümesi olsun. Bütün $D_k$'lerden ve tümleyeni sonlu olan bütün kümelerden oluşan aileyi alın. Ailenin sonlu sayıda elemanının bir kesişimi, geçen $k$ sayılarının çarpımının büyük olan bütün katlarını içerir, dolayısıyla boş değildir. @lem:lsk-fip gereğince aileyi içeren bir $U$ ultrafiltresi vardır ve bu ultrafiltre esas değildir. $n \in D_k$ için $\mathbb{Z}/n$'nin $n/k$ elemanının mertebesi $k$'dir. Bir cümle, mertebesi $k$ olan bir eleman bulunduğunu söyler ve $D_k \in U$'dur, dolayısıyla $H$'nin böyle bir elemanı vardır.

İkinci $U$ için, asalların $P$ kümesini ve tümleyeni sonlu olan bütün kümeleri içeren aileyi alın. $P$ sonsuz olduğundan $P \in U$ olan, esas olmayan bir $U$ elde ederiz. $k \geq 1$ olsun. Her $p > k$ asalı için $k$ sayısı $p$ modülünde tersinirdir, dolayısıyla $\mathbb{Z}/p$ içinde $kx = 0$ ise $x = 0$ olur. Bu, $U$'ya göre hemen hemen bütün $n$ için geçerlidir, dolayısıyla $H$ içinde geçerlidir. Bu her $k$ için doğrudur, dolayısıyla sonlu mertebeli tek eleman $0$'dır.
:::

::: solution exr:ulpr-natural-numbers
1. $[a] \in M \setminus \mathbb{N}$ ve $m \in \mathbb{N}$ olsun. Her $j \leq m$ için $[a] \neq j$, dolayısıyla $\{i : a(i) = j\} \notin U$ olur. Bu $m + 1$ kümenin birleşimi $U$ içinde değildir, dolayısıyla $\{i : a(i) > m\} \in U$ ve $[a] > m$ olur.

“En küçük eleman olmayan her elemanın bir önceki elemanı vardır” cümlesi $(\mathbb{N}, <)$ içinde, dolayısıyla $\mathfrak{M}$ içinde doğrudur. $x \in M \setminus \mathbb{N}$ olsun ve $y$ onun bir önceki elemanı olsun. $y \in \mathbb{N}$ ise $y$'nin bir sonraki elemanı $y + 1 \in \mathbb{N}$'dir, dolayısıyla $x \in \mathbb{N}$ olur ve bu yanlıştır. Demek ki $y \in M \setminus \mathbb{N}$ ve $y < x$ olur. Dolayısıyla $M \setminus \mathbb{N}$'nin en küçük elemanı yoktur. Bu küme boş değildir, çünkü $i \mapsto i$'nin sınıfını içerir.

2. Łoś teoremi birinci mertebeden cümleler hakkındadır ve bunlar elemanlardan söz eder. Boş olmayan bütün alt kümeler hakkındaki önerme böyle bir cümle değildir. Parametrelerle tanımlanabilir kümeler ve içsel kümeler için bu önerme taşınır. Demek ki $M \setminus \mathbb{N}$ içsel değildir.
:::

::: solution exr:ulpr-connected
1. $x = [n \mapsto 0]$ ve $y = [n \mapsto n]$ olsun. $k \geq 1$ için bir $\delta_k(x, y)$ formülü, $x$'ten $y$'ye uzunluğu en çok $k$ olan bir yol bulunduğunu söyler. $P_n$ içinde bu, $0$ ve $n$ köşeleri için yalnızca $n \leq k$ ise, yani yalnızca sonlu sayıda $n$ için doğrudur. Dolayısıyla $\delta_k(x, y)$ her $k$ için ultraçarpımda yanlıştır ve hiçbir yol $x$ ile $y$'yi birleştirmez.
2. Her $i \in I$ için $G_i$ bağlantılı olmayan bir çizge olsun. $A_i$, bir bağlantılı bileşenin köşelerinin kümesi ve $B_i$, öbür köşelerin kümesi olsun. İkisi de boş değildir ve hiçbir ayrıt onları birleştirmez. $A_i$ ve $B_i$ için iki tekli sembol ekleyin. Cümleler, iki kümenin de boş olmadığını, her köşenin bunlardan tam olarak birinin içinde olduğunu ve hiçbir ayrıtın onları birleştirmediğini söyler. Łoś teoremi gereğince bu, ultraçarpımda doğrudur. Bir yol tek yanda kalır, dolayısıyla ultraçarpım bağlantılı değildir.

$Z$, köşe kümesi $\mathbb{Z}$ olan ve $x$ ile $x + 1$'in birleştirildiği çizge olsun. Bu çizge bağlantılıdır. $Z'$ onun $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltreye göre ultrakuvveti olsun. 1. maddedeki gibi, hiçbir yol $i \mapsto 0$ ve $i \mapsto i$'nin sınıflarını birleştirmez. Dolayısıyla $Z'$ bağlantılı değildir ve $Z \equiv Z'$ olur. Sınıf elemanter denklik altında kapalı değildir, dolayısıyla aksiyomları yoktur.
:::

::: solution exr:ulpr-squares
$p$ tek sayı olsun ve $g$, devirli $\mathbb{F}_p^\times$ grubunun bir üreteci olsun (@prop:ffld-generators). Grubun $p - 1$ mertebesi çift sayıdır, dolayısıyla $g^j$, ancak ve ancak $j$ çift sayıysa bir karedir. Demek ki şu cümle $c = g$ ile $\mathbb{F}_p$ içinde doğrudur: kare olmayan bir $c \neq 0$ vardır ve her $x \neq 0$ için $x$ bir karedir ya da $cx$ bir karedir. Bu cümle, biri dışında bütün asallar için doğrudur, dolayısıyla $\mathbb{K}$ içinde doğrudur.

Bir cismin sıfırdan farklı kareleri, çarpımsal grubun bir $Q$ alt grubunu oluşturur. $\mathbb{K}$ içinde $c \notin Q$'dur ve her $x \in \mathbb{K}^\times$, $Q$ ya da $c^{-1} Q$ içindedir. Demek ki $Q$'nun indeksi 2'dir.

$\mathbb{K}^\times / Q$ bölüm grubunun iki elemanı vardır. $(-1) \cdot 2 \cdot (-2) = 4$ çarpımı $Q$ içindedir, dolayısıyla üç çarpanın $Q$ dışında kalanlarının sayısı çift sayıdır. Bu sayı 0 ya da 2'dir, dolayısıyla çarpanlardan üçü ya da biri karedir.
:::

::: solution exr:ulpr-cubes
1. $\exists x \, (x \cdot x \cdot x = 1 + 1)$ cümlesi $\mathbb{F}_p$ içinde ancak ve ancak $p \in S$ ise doğrudur. Łoś teoremi gereğince $\mathbb{K}$ içinde ancak ve ancak $S \in U$ ise doğrudur. $\mathbb{F}_3$ içinde $2^3 = 8 = 2$'dir. $\mathbb{F}_5$ içinde $3^3 = 27 = 2$'dir. $\mathbb{F}_7$ içinde küpler $0$, $1$ ve $6$'dır. $\mathbb{F}_{31}$ içinde $4^3 = 64 = 2$'dir. Demek ki 3, 5 ve 31, $S$ içindedir; 7 değildir.
2. $T$, $3k + 2$ biçimindeki asalların kümesi olsun. $p \in T$ ise 3, $\mathbb{F}_p^\times$'in $p - 1$ mertebesini bölmez. Dolayısıyla mertebesi 3 olan bir eleman yoktur, $\mathbb{F}_p^\times$'in $x \mapsto x^3$ homomorfizması birebirdir ve grup sonlu olduğundan örtendir. Demek ki $\mathbb{F}_p$'nin her elemanı bir küptür.

$T$ kümesi sonsuzdur. $n \geq 2$ olsun. $3 \cdot n! - 1$ sayısı $3k + 2$ biçimindedir ve 3'e bölünmez. Bütün asal çarpanları $3k + 1$ biçiminde olsaydı o da bu biçimde olurdu. Demek ki bir $p \in T$ asal çarpanı vardır ve $p > n$ olur.

@prop:ulpr-minus-one önermesinin ispatındaki gibi, $T \in U$ olan, esas olmayan bir $U$ vardır. $\forall y \, \exists x \, (x \cdot x \cdot x = y)$ cümlesi, $U$'ya göre hemen hemen bütün $p$ için $\mathbb{F}_p$ içinde doğrudur, dolayısıyla $\mathbb{K}$ içinde doğrudur.
:::

::: solution exr:ulpr-limits
1. $a_n \to L$ olsun, $N$ sonsuz olsun ve $e > 0$ bir gerçek sayı olsun. “$n \in \mathbb{N}$ ve $n \geq m$ ise $\lvert a_n - L \rvert < e$” cümlesinin doğru olduğu bir $m \in \mathbb{N}$ vardır. Aktarım gereğince bu, bütün $n \in {}^*\mathbb{N}$ ve ${}^*a$ için doğrudur. @exr:ulpr-natural-numbers alıştırmasının 1. maddesi gereğince $N > m$ olur. Dolayısıyla $\lvert {}^*a(N) - L \rvert < e$. Bu her $e$ için geçerlidir, dolayısıyla ${}^*a(N) \approx L$ olur.

Şimdi $a_n$'nin $L$'ye yakınsamadığını varsayalım. O zaman bir $e > 0$ gerçek sayısı ve her $i \in \mathbb{N}$ için $\lvert a_{n(i)} - L \rvert \geq e$ olan bir $n(i) \geq i$ vardır. $N = [n]$ olsun. Her $m$ için, bütün $i > m$ için $n(i) > m$ olur, dolayısıyla $N > m$'dir. Demek ki $N$ sonsuzdur ve Łoś teoremi gereğince $\lvert {}^*a(N) - L \rvert \geq e$ olur.

2. $c_n = a_n b_n$ olsun ve $N$ sonsuz olsun. Aktarım gereğince ${}^*c(N) = {}^*a(N) \cdot {}^*b(N)$ olur. 1. madde gereğince $\operatorname{st}({}^*a(N)) = L$ ve $\operatorname{st}({}^*b(N)) = M$'dir. Dolayısıyla @prop:ulpr-standard-part gereğince $\operatorname{st}({}^*c(N)) = LM$ olur. Bu her sonsuz $N$ için geçerlidir, dolayısıyla 1. madde gereğince $c_n \to LM$ olur.
:::

::: solution exr:ulpr-countably-incomplete
1. Sonlu bir küme üzerinde her ultrafiltre esastır, dolayısıyla küme sonsuzdur; tekrarsız olarak $I = \{i_0, i_1, i_2, \dots\}$ diyelim. $X_n = I \setminus \{i_0, \dots, i_n\}$ olsun. Esas olmayan bir ultrafiltre hiçbir sonlu küme içermez, dolayısıyla $X_n \in U$ olur. Bütün $X_n$'lerin kesişimi boştur.
2. $X_0, X_1, \dots$, $U$ içinde kesişimi boş olan kümeler olsun. $i \in I$ için $h(i)$, $i \notin X_n$ olan en küçük $n$ olsun. O zaman $h^{-1}(n)$, $X_n \in U$ kümesinden ayrıktır, dolayısıyla $U$ içinde değildir. Tersine, $h$ alıştırmadaki gibi bir dönüşüm olsun ve $X_n = \{i : h(i) > n\}$ olsun. $X_n$'nin tümleyeni, $U$ içinde olmayan $n + 1$ tane $h^{-1}(0), \dots, h^{-1}(n)$ kümesinin birleşimidir. Dolayısıyla $U$ içinde değildir ve $X_n \in U$ olur. Hiçbir $i$ bütün $X_n$'lerin içinde değildir.

2\. maddedeki gibi bir $h$ dönüşümü, $U$'nun sayılabilir kesişimler altında kapalı olmadığını söyler. Kısım 3.4, böyle bir dönüşümü olmayan ve esas olmayan ultrafiltrelerin var olup olmadığı sorusunu anar.
:::

::: solution exr:ulpr-finite-order
1. $A$'nın ve $L_m$'nin ilk ve son elemanlarını, oyundan önce seçilmiş nokta ikilileri olarak görün. Kopyalayan, geriye $r$ tur kaldığında şu koşulu korur. Seçilen noktalar iki yanda da aynı sıradadır. Seçilen komşu iki nokta için, kesin olarak aralarında kalan elemanların sayıları iki yanda eşittir ya da iki sayı da en az $2^r - 1$'dir. Burada sonsuz bir sayı en az $2^r - 1$ sayılır.

Başlangıçta $r = n$'dir. $A$'da iki nokta arasında sonsuz sayıda eleman, $L_m$'de $m - 2 \geq 2^n - 1$ eleman vardır.

Koşul, geriye $r \geq 1$ tur kalmışken sağlansın ve Bozan bir nokta seçsin. Nokta daha önce seçilmişse Kopyalayan onun karşılığını alır. Değilse nokta, seçilen komşu iki $x < x'$ noktasının arasındadır; $x$ ile yeni nokta arasında $d_1$, yeni nokta ile $x'$ arasında $d_2$ eleman vardır. $y < y'$ öbür yandaki karşılıkları olsun. $x, x'$ arasındaki sayı ile $y, y'$ arasındaki sayı eşit ve sonluysa Kopyalayan aynı yerdeki noktayı alır. Değilse iki sayı da en az $2^r - 1$'dir ve üç durum vardır.

$d_1 < 2^{r - 1} - 1$ ise Kopyalayan $y$'den $d_1 + 1$ adım yukarı gider. O zaman iki aralıkta da yeni noktanın altında $d_1$ eleman vardır. Üstünde iki yanda da en az $2^r - 1 - 1 - d_1 \geq 2^{r - 1}$ eleman vardır. $d_2 < 2^{r - 1} - 1$ ise Kopyalayan $y'$'den $d_2 + 1$ adım aşağı gider; sayım aynıdır. $d_1$ ve $d_2$'nin ikisi de en az $2^{r - 1} - 1$ ise Kopyalayan $y$'den $2^{r - 1}$ adım yukarı gider. Bu, noktanın altında $2^{r - 1} - 1$ eleman, üstünde en az $2^r - 1 - 2^{r - 1} = 2^{r - 1} - 1$ eleman bırakır. Son eleman dışındaki her elemanın bir sonraki elemanı, ilk eleman dışındaki her elemanın bir önceki elemanı olduğundan bu adımlar mümkündür. Demek ki koşul, geriye $r - 1$ tur kalmışken sağlanır.

Sonunda seçilen noktalar iki yanda da aynı sıradadır, dolayısıyla Kopyalayan kazanır.

2. $\sigma$, $A$ içinde doğru olan bir cümle, $n$ onun niceleyici derecesi ve $m = 2^n + 1$ olsun. @thm:dfn-ef gereğince $\sigma$, $L_m$ içinde doğrudur ve bu yapı sonludur. Demek ki $A$ sözde sonludur. $(\mathbb{N}, <)$ ve $(\mathbb{Q}, <)$ sıralamaları “$<$ son elemanı olmayan bir doğrusal sıralamadır” cümlesini sağlar. Boş olmayan sonlu bir doğrusal sıralamanın son elemanı vardır, dolayısıyla bu cümlenin sonlu modeli yoktur.
:::

::: solution exr:ulpr-no-countable-ultrapower
$U$, $i_0$'ın esas ultrafiltresiyse $[a]$, değeri $a(i_0)$ olan sabit fonksiyonun sınıfına eşittir, dolayısıyla köşegen dönüşümü örtendir. $U$ esas değilse @thm:ulpr-size-countable gereğince $\mathfrak{M}^{\mathbb{N}} / U$'nun $2^{\aleph_0}$ elemanı vardır, dolayısıyla sayılamazdır.

İkinci parça için $U$ esas olmasın, $\mathfrak{M}^* = \mathfrak{M}^{\mathbb{N}} / U$ olsun ve $\mathfrak{M}$'yi $\mathfrak{M}^*$'ın bir elemanter alt yapısı olarak görelim. Bir $b \in M^* \setminus M$ seçin. $X = M \cup \{b\}$ ve $\kappa = \aleph_0$ ile @thm:mstr-downward gereğince $M \cup \{b\} \subseteq N$ olan sayılabilir bir $\mathfrak{N} \preccurlyeq \mathfrak{M}^*$ vardır. Bir $\varphi$ formülü ve $M$ içindeki bir $a$ sıralısı için $\varphi(a)$'nın doğruluk değeri $\mathfrak{M}$ ve $\mathfrak{M}^*$ içinde aynıdır; $\mathfrak{N}$ ve $\mathfrak{M}^*$ içinde de aynıdır. Demek ki $\mathfrak{M} \preccurlyeq \mathfrak{N}$ ve $b \in N \setminus M$ olur.
:::

::: solution exr:ulpr-not-aleph-zero
İzomorfizmalar altında kapalılık sağlanır, çünkü izomorf kümelerin büyüklükleri aynıdır. Elemanter denklik için, bütün sonsuz kümelerin aynı cümleleri sağladığını hatırlayın (@prop:mstr-spectra). Demek ki $\mathbb{R} \in \mathcal{C}$ ve $\mathbb{N} \notin \mathcal{C}$ elemanter denktir.

Şimdi her $i \in I$ için $M_i \in \mathcal{C}$ olsun, $U$, $I$ üzerinde bir ultrafiltre ve $M = \prod_{i \in I} M_i / U$ olsun. $M$'nin sonsuz olduğunu varsayalım. $M$'nin sayılamaz olduğunu gösteriyoruz. $[a_0], [a_1], [a_2], \dots$, $M$'nin elemanları olsun. $M$'nin bu listede olmayan bir elemanına ihtiyacımız var. Her $M_i$ ya sonlu ya da sayılamazdır, dolayısıyla şu iki durumdan biri geçerlidir.

*$M_i$'nin sayılamaz olduğu $i$'lerin kümesi $U$ içindedir.* Bu $i$'ler için, $n \in \mathbb{N}$ olan bütün $a_n(i)$'lerden farklı bir $b(i) \in M_i$ seçin. Öbür $i$'ler için herhangi bir $b(i)$ seçin. O zaman $U$'ya göre hemen hemen bütün $i$ için $b(i) \neq a_n(i)$ olur, dolayısıyla her $n$ için $[b] \neq [a_n]$ olur. Bu argümanın $U$'nun hiçbir özelliğine ihtiyacı yoktur.

*$M_i$'nin sonlu olduğu $i$'lerin $S$ kümesi $U$ içindedir.* $n \in \mathbb{N}$ için $X_n = \{i \in S : \lvert M_i \rvert \geq n\}$ olsun. $M$ sonsuz olduğundan “en az $n$ eleman vardır” cümlesi $M$ içinde doğrudur, dolayısıyla $X_n \in U$ olur. Hiçbir $i$ bütün $X_n$'lerin içinde değildir, dolayısıyla $U$ sayılabilir tam değildir. $n \in \mathbb{N}$ için $x \neq [a_n]$ koşullarının her sonlu parçasının ortak bir çözümü vardır, çünkü $M$ sonsuzdur. Dil sayılabilirdir, dolayısıyla @thm:ulpr-countable-saturation gereğince $M$'nin bunların hepsini sağlayan bir elemanı vardır.

Demek ki $\lvert M \rvert \neq \aleph_0$ ve $M \in \mathcal{C}$ olur. @thm:ulpr-elementary-class gereğince $\mathcal{C}$ sınıfının aksiyomları yoktur. O teoremde elemanter denklik altında kapalılık yerine izomorfizmalar altında kapalılık konamaz.
:::

::: solution exr:ulpr-frobenius
1. $p$ karakteristiğinde $(x + y)^p = x^p + y^p$ olur. Dolayısıyla $\overline{\mathbb{F}_p}$ üzerindeki $x \mapsto x^p$ dönüşümü bir cisim homomorfizmasıdır ve birebirdir. Örtendir, çünkü her $x^p - a$ polinomunun bir kökü vardır. Demek ki bir otomorfizmadır ve @prop:ulpr-definable-sets önermesinden sonraki açıklama gereğince bu dönüşümler $L$'nin bir $\Phi$ otomorfizmasını verir. $x^p - x$ polinomunun en çok $p$ kökü vardır ve $\overline{\mathbb{F}_p}$ sonsuzdur. Dolayısıyla her çarpanda yerinden oynatılan bir eleman vardır. Dönüşüm için bir sembolle bu bir cümledir, dolayısıyla $\Phi$, $L$'nin bir elemanını yerinden oynatır.
2. @ex:ulpr-complex gereğince $L$ cebirsel kapalıdır, karakteristiği 0'dır ve $2^{\aleph_0}$ elemanı vardır. $k$ ipucundaki gibi olsun. $k$ sayılabilir ve cebirsel kapalıdır ve her $t \in L \setminus k$, $k$ üzerinde aşkındır.

*Adım 1. $L$'nin sayılabilir alt cisimleri arasındaki her $\rho \colon F \to F'$ izomorfizması $L$'nin bir otomorfizmasına genişler.* $B$ ve $B'$, $L / F$ ve $L / F'$ genişlemelerinin aşkınlık tabanları olsun (@thm:aclo-degree-invariant). $L$, $F(B)$ üzerinde cebirsel olduğundan $\lvert L \rvert \leq \lvert B \rvert + \aleph_0$, dolayısıyla $\lvert B \rvert = 2^{\aleph_0}$ olur. Aynısı $B'$ için de geçerlidir. $B$'den $B'$'ye bir birebir örten dönüşüm $\rho$'yu bir $F(B) \to F'(B')$ izomorfizmasına genişletir. $L$ cismi ikisinin de bir cebirsel kapanışıdır, dolayısıyla @thm:aclo-uniqueness gereğince izomorfizma $L$'ye genişler.

*Adım 2. $F \subseteq L$ sayılabilir bir alt cisim ve $s \in L \setminus F$ olsun. O zaman $L$'nin bir otomorfizması $s$'yi yerinden oynatır ve $F$'nin her elemanını sabit bırakır.*

$s$, $F$ üzerinde cebirselse minimal polinomunun derecesi en az 2'dir ve karakteristik 0 olduğundan bu polinom ayrılabilirdir. Dolayısıyla $L$ içinde bir $s' \neq s$ kökü vardır ve $s$'yi $s'$'ye gönderen, $F$ üzerinde bir $F(s) \to F(s')$ izomorfizması vardır. $s$, $F$ üzerinde aşkınsa $F(s)$'nin $F$ üzerinde, $s$'yi $s + 1$'e gönderen bir otomorfizması vardır. Şimdi Adım 1'i kullanın.

*Adım 3. $\sigma(t) = r(t)$.* $t \in L \setminus k$ olsun. $\sigma$'nın parametreleri $k$ içindedir. Dolayısıyla $L$'nin, $k(t)$'nin her elemanını sabit bırakan bir $\tau$ otomorfizması $\sigma$'nın grafiğini kendi üzerine götürür. $(t, \sigma(t))$ ikilisi $(t, \tau(\sigma(t)))$'ye gider, dolayısıyla $\tau(\sigma(t)) = \sigma(t)$ olur. $F = k(t)$ ile Adım 2 gereğince $\sigma(t) \in k(t)$ elde ederiz, dolayısıyla bir $r \in k(X)$ rasyonel fonksiyonu için $\sigma(t) = r(t)$ olur.

*Adım 4. Aynı $r$ bütün $t$ için işe yarar.* $t' \in L \setminus k$ olsun. $t$'yi $t'$'ye gönderen, $k$ üzerinde bir $k(t) \to k(t')$ izomorfizması vardır. Adım 1 gereğince bu, $L$'nin bir $\tau$ otomorfizmasına genişler. $\tau$, $\sigma$'nın grafiğini kendi üzerine götürür ve $(t, r(t))$'yi $(t', r(t'))$'ye gönderir. Demek ki $\sigma(t') = r(t')$ olur.

*Adım 5. $r(X) = X$.* Bir $t \in L \setminus k$ ve sayılabilir $k(t)$ cismi üzerinde aşkın olan bir $u \in L$ seçin. O zaman $t$ ve $u$, $k$ üzerinde cebirsel bağımsızdır ve $u$, $t + u$ ve $tu$, $k$ içinde değildir. $\sigma$ bir homomorfizma olduğundan $r(t + u) = r(t) + r(u)$ ve $r(tu) = r(t) r(u)$ olur. Bağımsızlık gereğince bunlar $k(X, Y)$ içinde özdeşliklerdir:
$$ r(X + Y) = r(X) + r(Y) , \qquad r(XY) = r(X) r(Y) . $$
Aralarında asal $g, h \in k[X]$ ile $r = g / h$ yazın. O zaman $g(X + Y)$ ve $h(X + Y)$, $k[X, Y]$ içinde aralarında asaldır, çünkü $X \mapsto X + Y$ bir değişken değiştirmesidir. Birinci özdeşliğin sağ yanının paydası $h(X) h(Y)$'dir, dolayısıyla $h(X + Y)$, $h(X) h(Y)$'yi böler. $h$'nin bir $z \in k$ kökü olsaydı $X + Y - z$, $h(X) h(Y)$'yi bölerdi. Bu, bir sabit ile $X - z'$ ve $Y - z'$ biçimindeki çarpanların çarpımıdır ve $k[X, Y]$ içinde çarpanlara ayrılışın tekliğiyle çelişir. Demek ki $h$ sabittir ve $r$ bir polinomdur; derecesine $d$, baş katsayısına $c$ diyelim. $\sigma$ birebir olduğundan $r$ sabit değildir. $d \geq 2$ ise $r(X + Y)$ içinde $X^{d - 1} Y$'nin katsayısı $dc \neq 0$, $r(X) + r(Y)$ içinde ise 0'dır. Demek ki $r = cX + e$ olur. Birinci özdeşlik $e = 2e$ verir, dolayısıyla $e = 0$ olur. İkincisi $c = c^2$ verir, dolayısıyla $c = 1$ olur.

*Adım 6.* Demek ki her $t \in L \setminus k$ için $\sigma(t) = t$ olur. $v \in k$ için bir $t \in L \setminus k$ alın. O zaman $t + v \notin k$, dolayısıyla $\sigma(v) = \sigma(t + v) - \sigma(t) = v$ olur. Demek ki $\sigma$ birim dönüşümdür.

1\. madde gereğince $\Phi$ birim dönüşüm değildir, dolayısıyla grafiği tanımlanabilir değildir. $\overline{\mathbb{F}_p}$ çarpanında dönüşümü, $p$ çarpanlı $y = x \cdot x \cdots x$ formülü tanımlar. Bu formül $p$ ile değişir ve hiçbir formül bunu $U$'ya göre hemen hemen bütün $p$ için yapmaz.
:::

::: solution exr:ulpr-ax-isomorphic
1. Bir izomorfizma cebirsel elemanları cebirsel elemanların üzerine götürür, dolayısıyla $\mathbb{K}_U \cong \mathbb{K}_V$ ise $\operatorname{Abs}(\mathbb{K}_U) \cong \operatorname{Abs}(\mathbb{K}_V)$ olur.

Tersine, bu iki cisim izomorf olsun. $\mathbb{K}_U$ ve $\mathbb{K}_V$'nin ikisi de sonlu cisimlerin sonsuz ultraçarpımlarıdır, dolayısıyla sözde sonludurlar ve karakteristikleri 0'dır. Ax teoremi gereğince elemanter denktirler. @thm:ulpr-isomorphic-ch teoreminin ispatı, $\mathfrak{M}^*$ ve $\mathfrak{N}^*$ yapıları hakkında dört olgu kullanır. Dil sayılabilirdir, yapılar elemanter denktir ve $\aleph_1$ elemanları vardır. Her birinde, sayılabilir sayıda parametreli sayılabilir sayıda koşulun, her sonlu parçasının bir çözümü varsa, ortak bir çözümü vardır. İspatın ultrakuvvetlere yalnızca bu olguları elde etmek için ihtiyacı vardır. Burada halkaların dili sayılabilirdir. @thm:ulpr-size-countable gereğince iki cismin de $2^{\aleph_0} = \aleph_1$ elemanı vardır. $P$ kümesi sayılabilirdir, dolayısıyla $U$ ve $V$ sayılabilir tam değildir ve @thm:ulpr-countable-saturation her ultraçarpım için geçerlidir. Demek ki $\omega_1$ uzunluğundaki aynı kuruluş bir $\mathbb{K}_U \cong \mathbb{K}_V$ izomorfizması verir.

2. Łoś teoremi gereğince $f$'nin $\mathbb{K}_U$ içinde ancak ve ancak $S_f \in U$ ise bir kökü vardır ve aynısı $V$ için de geçerlidir. Dolayısıyla bir izomorfizma varsa her $f$ için $S_f \in U \iff S_f \in V$ olur.

Tersine, her $f$ için bu denkliği varsayalım. $A = \operatorname{Abs}(\mathbb{K}_U)$ ve $B = \operatorname{Abs}(\mathbb{K}_V)$ olsun. $f \neq 0$'ın $\mathbb{K}_U$ içindeki bir kökü cebirseldir, dolayısıyla $A$ içindedir. Demek ki $\mathbb{Z}[x]$ içindeki aynı $f \neq 0$ polinomlarının $A$'da ve $B$'de kökleri vardır ve bir ortak paydayla çarpabildiğimiz için aynısı $\mathbb{Q}[x]$ için de doğrudur.

$F \subseteq A$, $\mathbb{Q}$'nun sonlu bir genişlemesi olsun. @thm:sepn-primitive-element gereğince $F = \mathbb{Q}(\theta)$ olur. $\theta$'nın minimal polinomunun $A$ içinde bir kökü vardır, dolayısıyla $B$ içinde de bir kökü vardır. Bu, bir $F \to B$ gömmesi verir. Gömmelerin sayısı en çok minimal polinomun köklerinin sayısı kadardır, dolayısıyla sonludur.

$A$ cismi sayılabilirdir, dolayısıyla $\mathbb{Q}$'nun $F_0 \subseteq F_1 \subseteq F_2 \subseteq \cdots$ sonlu genişlemelerinin birleşimidir. Bir $F_n \to B$ gömmesine, her $m \geq n$ için bir $F_m \to B$ gömmesine genişliyorsa *iyi* deyin. Her $m$ için $F_m$'nin bir gömmesi, onun $F_0$'a kısıtlanışını genişletir. $F_0$'ın sonlu sayıda gömmesi vardır, dolayısıyla bunlardan biri sonsuz sayıda $m$ için, dolayısıyla bütün $m$ için $F_m$'ye genişler. Bu gömme iyidir. $F_n$'nin bir gömmesi iyi olsun. Bunun $F_{n + 1}$'e sonlu sayıda genişlemesi vardır ve her $m > n$ için bunlardan biri $F_m$'ye genişler. Dolayısıyla aynı nedenle bunlardan biri iyidir. Bu, König lemmasının argümanıdır (@thm:psc-konig). Her biri bir öncekini genişleten bir iyi gömmeler dizisi elde ederiz ve bunların birleşimi bir $\alpha \colon A \to B$ gömmesidir. Simetri gereğince bir $\beta \colon B \to A$ gömmesi vardır.

$j = \beta \circ \alpha \colon A \to A$ olsun ve $\theta \in A$'nın minimal polinomu $g$ olsun. $j$ gömmesi, $g$'nin $A$ içindeki köklerinin sonlu kümesini kendi içine götürür ve birebirdir, dolayısıyla bu küme üzerinde örtendir. Demek ki $\theta$, $j$'nin görüntüsündedir. Dolayısıyla $j$ örtendir, $\beta$ da öyle. Demek ki $\beta$ bir izomorfizmadır, $A \cong B$ olur ve 1. madde $\mathbb{K}_U \cong \mathbb{K}_V$ verir.
:::

::: solution exr:ulpr-lean-infinite
```lean
import Mathlib.ModelTheory.Ultraproducts
import Mathlib.SetTheory.Cardinal.Finite

open FirstOrder Language

theorem ultraproduct_infinite {ι : Type*} (U : Ultrafilter ι) (M : ι → Type*)
    [∀ i, Finite (M i)] [∀ i, Nonempty (M i)]
    (h : ∀ n : ℕ, ∀ᶠ i in (U : Filter ι), n ≤ Nat.card (M i)) :
    Infinite ((U : Filter ι).Product M) := by
  let S (i : ι) : Language.empty.Structure (M i) := emptyStructure
  let := Ultraproduct.structure (L := Language.empty) (M := M) (u := U)
  rw [← model_infiniteTheory_iff Language.empty, Theory.model_iff]
  rintro _ ⟨n, rfl⟩
  rw [Ultraproduct.sentence_realize]
  filter_upwards [h n] with i hi
  rw [Sentence.realize_cardGe, ← Nat.cast_card]
  exact_mod_cast hi
```

`let` içeren iki satır, her $M_i$'ye ve ultraçarpıma sembolsüz dil için yapıyı verir. Bir küme, ancak ve ancak her $n$ için “en az $n$ eleman vardır” cümlesini sağlıyorsa sonsuzdur; `rw` ve `rintro` satırları bir $n$'yi sabitler. Sonra `Ultraproduct.sentence_realize`, ultraçarpımdaki doğruluğun yerine $U$'ya göre hemen hemen bütün $i$ için doğruluğu koyar. Bu $i$'ler için `h n` hipotezi, kardinallerden sayılara bir geçişten sonra cümleyi verir.
:::
