---
title: "Yakın cisimler"
source: content/A15-finite-group-theory/06-frobenius-groups/07-frbg-near-fields.md
source_hash: "9fc6366a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.1'in iki grubunun her birinde, farklı noktalardan oluşan verilmiş bir sıralı ikiliyi verilmiş başka bir ikiliye tam olarak bir eleman götürür. $G_1$ için bunlar bir cismin $x \mapsto xa + b$ dönüşümleridir. $G_2$ durumunda cismin yerini ne alır?

## Neredeyse bir cisim

::: definition def:frbg-near-field (Yakın cisim) {lean="none: Mathlib has no near-fields"}
Bir $K$ kümesi, bir toplama ve bir $\circ$ çarpması ile birlikte şu koşulları sağlıyorsa bir **yakın cisim** (near-field) olur:

1. $(K, +)$, sıfır elemanı 0 olan değişmeli bir gruptur,
2. $(K \setminus \{0\}, \circ)$, birim elemanına 1 dediğimiz bir gruptur,
3. bütün $a \in K$ için $a \circ 0 = 0$'dır,
4. bütün $a, b, c \in K$ için $(a + b) \circ c = a \circ c + b \circ c$'dir.
:::

Yalnızca sağdan dağılma özelliği istenir. Bazı kitaplar bunun yerine soldan olanını ister ve o zaman bütün çarpımlar öteki sırayla yazılır. 4. kuraldan $0 \circ c = 0$ ve $(-a) \circ c = -(a \circ c)$ elde ederiz. Demek ki birleşme özelliği 0 da içinde olmak üzere $K$'nin bütün elemanları için geçerlidir. Her cisim bir yakın cisimdir. Çarpması değişmeli olan bir yakın cisim iki dağılma özelliğini de sağlar ve bir cisimdir.

::: example ex:frbg-dickson (Bir küme üzerinde iki çarpma)
$q$, tek sayı olan bir asalın kuvveti olsun. $\mathbb{F}_{q^2}$ cismi üzerinde şunu tanımlayın:
$$
a \circ b = \begin{cases} ab & \text{şu durumda: } b \text{ bir kare,} \\ a^q b & \text{şu durumda: } b \text{ kare değil.} \end{cases}
$$
$a \mapsto a^q$ dönüşümü cismin bir otomorfizmasıdır ve karesi birim dönüşümdür. Demek ki $\sigma_b$ birim dönüşüm ya da bu otomorfizma olmak üzere $a \circ b = \sigma_b(a)b$'dir. Sağdan dağılma özelliği açıktır ve 0 bir karedir, dolayısıyla $a \circ 0 = 0$'dır.

Çarpmanın birleşme özelliği vardır. $b, c \ne 0$ için $\sigma_c(b)$ elemanı, ancak ve ancak $b$ bir kare ise bir karedir. Demek ki $b \circ c = \sigma_c(b)c$, ancak ve ancak $b$ ile $c$'nin ikisi de kare ise ya da ikisi de değilse bir karedir. Buradan $\sigma_{b \circ c} = \sigma_c\sigma_b$ ve
$$
(a \circ b) \circ c = \sigma_c(\sigma_b(a)b)c = \sigma_c\sigma_b(a) \cdot \sigma_c(b)c = a \circ (b \circ c) .
$$
çıkar. Birim eleman 1'dir. $a \ne 0$ için $x \circ a = 1$ denkleminin çözümü $x = \sigma_a(a^{-1})$'dir. Demek ki sıfırdan farklı elemanlar bir grup oluşturur ve $q^2$ elemanlı bir yakın cismimiz olur.

Bu bir cisim değildir. 0'dan farklı kareler mertebesi $(q^2 - 1)/2$ olan bir grup oluşturur ve bu sayı $q - 1$'den büyüktür. Demek ki $\mathbb{F}_q$'nun içinde olmayan bir $a$ karesi vardır ve $a^q \ne a$'dır. $b$ kare olmayan bir eleman olsun. O zaman $a \circ b = a^qb \ne ab = ba = b \circ a$'dır.
:::

::: example ex:frbg-near-field-nine (Dokuz elemanlı yakın cisim)
$q = 3$ için kural, $\mathbb{F}_9 = \mathbb{F}_3(i)$ üzerinde $a \circ b = ab$ ya da $a \circ b = a^3b$'dir. @fig:frbg-near-field içindeki tablo bütün çarpımları gösterir. Örneğin $i \circ (1 + i) = i^3(1 + i) = 1 - i$ ve $(1 + i) \circ i = i + i^2 = -1 + i$'dir. Demek ki iki çarpım birbirinin ters işaretlisidir. $-1$, mertebesi 2 olan tek elemandır. $b$ kare değilse $b \circ b = b^4 = -1$'dir. Ayrıca $i \circ i = (-i) \circ (-i) = -1$'dir. Demek ki $(K \setminus \{0\}, \circ)$ grubunun mertebesi 4 olan altı elemanı vardır. Bu, $Q_8$ kuaterniyon grubudur.

Soldan dağılma özelliği geçerli değildir. $(1 + i) \circ (1 + i) = -1$'dir. Ama $(1 + i) \circ 1 + (1 + i) \circ i = 1 + i + (-1 + i) = 2i$'dir.
:::

::: figure fig:frbg-near-field {fig=a15-frbg-near-field width=0.8}
Dokuz elemanlı yakın cisimde $a, b \ne 0$ için $a \circ b$ çarpımları. Satır $a$'yı, sütun $b$'yi verir. İlk dört sütun karelere aittir. Boyalı 24 hücrede çarpım, $\mathbb{F}_9$ cismindeki $ab$ çarpımından farklıdır.
:::

## Kesin 2 kat geçişli gruplar

En az iki elemanlı bir $X$ kümesi üzerinde etki eden bir $G$ grubunun şu özelliği varsa ona kesin 2 kat geçişli denir: $X$'teki bütün $x_1 \ne x_2$ ve $y_1 \ne y_2$ için $gx_1 = y_1$ ve $gx_2 = y_2$ olan tam olarak bir $g \in G$ vardır (@def:prim-multiply-transitive). $X$ sonlu ve $n$ elemanlı ise $|G| = n(n - 1)$'dir.

::: theorem thm:frbg-sharply (Yakın cisimler ve kesin 2 kat geçişli gruplar) {lean="none: Mathlib has neither near-fields nor Frobenius groups"}

1. $K$, sonlu ya da sonsuz bir yakın cisim olsun. $a, b \in K$ ve $a \ne 0$ olan $x \mapsto x \circ a + b$ dönüşümleri bir grup oluşturur. Bu grup $K$ üzerinde kesin 2 kat geçişlidir.
2. $G$, bir $X$ kümesi üzerinde kesin 2 kat geçişli olan sonlu bir grup olsun. O zaman bir $K$ yakın cismi ve $X$'ten $K$'ye, $G$'yi 1'deki gruba dönüştüren bir birebir örten dönüşüm vardır.
:::

*2'nin ispatının planı.* Bir noktanın $H$ sabitleyeni bir Frobenius tümleyenidir ve $N$ çekirdeği noktaları bir toplama gibi hareket ettirir. $H$ öteki noktalar üzerinde geçişli olduğundan $N \setminus \{1\}$'in bütün elemanları eşleniktir ve buradan $N$'nin değişmeli olduğu çıkar. Böylece $X$ değişmeli bir grup olur. Çarpma $H$'den gelir: $H$'nin her elemanını, sabit bir $e$ noktasını gönderdiği noktayla adlandırırız.

::: proof
*Madde 1.* $a \ne 0$ için $x \mapsto x \circ a$ dönüşümü birebir örtendir, çünkü $K \setminus \{0\}$ grubunda bir sağdan çarpmadır ve 0'ı 0'a gönderir. Demek ki söz konusu bütün dönüşümler $K$'nin permütasyonlarıdır. Dağılma özelliği gereğince
$$
(x \circ a + b) \circ c + d = x \circ (a \circ c) + (b \circ c + d) .
$$
olur. Demek ki dönüşümlerin kümesi bileşke altında kapalıdır. $x \circ 1 + 0$ birim dönüşümünü içerir. $x \mapsto x \circ a + b$'nin tersini $a \circ c = 1$ ve $d = -(b \circ c)$ verir. Böylece dönüşümler bir grup oluşturur.

$x_1 \ne x_2$ ve $y_1 \ne y_2$ olsun. $x_i \circ a + b = y_i$ denklemlerinin ikisi $(x_1 - x_2) \circ a = y_1 - y_2$ verir. Bunun $K \setminus \{0\}$ grubunda tam olarak bir $a$ çözümü vardır. O zaman $b = y_1 - x_1 \circ a$'dır ve iki denklem de bu ikili için sağlanır.

*Madde 2, iki nokta.* $|X| = 2$ ise $|G| = 2$'dir ve $G$, $X$'in iki permütasyonundan oluşur. Bunlar $\mathbb{F}_2$'nin $x \mapsto x$ ve $x \mapsto x + 1$ dönüşümleridir.

*Madde 2, çekirdek.* Şimdi $n = |X| \ge 3$ olsun. $X$'in bir noktasını seçin ve ona 0 deyin. $H$ onun sabitleyeni olsun. $G$ grubu geçişlidir, $|H| = n - 1 > 1$ ve $|G : H| = n > 1$'dir. İki noktayı yalnızca birim eleman sabit bırakır. @prop:frbg-descriptions gereğince $G$, tümleyeni $H$ olan bir Frobenius grubudur. Bu adım Frobenius teoremini, dolayısıyla $G$'nin sonlu olmasını kullanır. $N$ çekirdek olsun. $N$'nin 1'den farklı hiçbir elemanının sabit noktası yoktur ve $|N| = |G : H| = n$'dir. Demek ki her $x \in X$ için $n_x0 = x$ olan tam olarak bir $n_x \in N$ vardır.

$h \in H$ için $hn_xh^{-1}0 = hn_x0 = hx$, dolayısıyla şu geçerlidir:
$$
hn_xh^{-1} = n_{hx} .
$$ {#eq:frbg-kernel-action}
$H$ grubu $X \setminus \{0\}$ üzerinde geçişlidir, çünkü $G$ 2 kat geçişlidir. Demek ki $N \setminus \{1\}$'in bütün elemanları $H$ altında eşleniktir ve mertebeleri aynıdır. 1'den farklı her elemanın mertebesi asal olan bir kuvveti olduğundan bu mertebe bir $p$ asalıdır. Demek ki $N$ bir $p$-grubudur ve @prop:act-p-group-center gereğince $Z(N) \ne 1$'dir. $H$ merkezi kendisine götürür, dolayısıyla merkez $N$'nin bütün elemanlarını içerir. Böylece $N$ değişmelidir ve $n$, $p$'nin bir kuvvetidir.

*Madde 2, toplama.* $x, y \in X$ için $x + y$'yi $n_{x+y} = n_xn_y$ ile tanımlayın. O zaman $(X, +)$, $N$'ye izomorf bir gruptur, sıfır elemanı 0'dır ve $n_b(x) = n_bn_x0 = x + b$'dir. @eq:frbg-kernel-action gereğince her $h \in H$, $h(x + y) = hx + hy$ koşulunu sağlar.

*Madde 2, çarpma.* Bir $e \ne 0$ noktası seçin. Her $a \ne 0$ için $h_a(e) = a$ olan tam olarak bir $h_a \in H$ vardır. Şunu tanımlayın:
$$
x \circ a = h_a(x) \quad \text{şu durumda: } a \ne 0, \qquad x \circ 0 = 0 .
$$
$h_a$ toplamsal olduğundan sağdan dağılma özelliği geçerlidir. $a, b \ne 0$ olsun. O zaman $h_bh_a(e) = h_b(a) = a \circ b$'dir ve bu nokta 0 değildir. Demek ki $h_bh_a = h_{a \circ b}$'dir. Bu yüzden $a \mapsto h_a$, $X \setminus \{0\}$'dan $H$'ye, çarpımların sırasını tersine çeviren birebir örten bir dönüşümdür. Demek ki $X \setminus \{0\}$, $\circ$ altında, birim elemanı $e$ olan bir gruptur. $X$'in bir $K$ yakın cismi olduğunu göstermiş olduk.

*Madde 2, grup.* $G = NH$ olduğundan her $g \in G$, $b \in X$ ve $a \ne 0$ ile $g = n_bh_a$ biçimindedir. Bu, $x \mapsto h_a(x) + b = x \circ a + b$ dönüşümüdür. Demek ki $G$, Madde 1'deki gruptur.
:::

İspat daha fazlasını gösterir. Sonlu bir yakın cismin eleman sayısı bir asalın kuvvetidir. $K \setminus \{0\}$ grubu, $a \mapsto h_a^{-1}$ dönüşümüyle $H$'ye izomorftur. @thm:frbg-complement-sylow gereğince Sylow alt grupları devirlidir ya da genelleştirilmiş kuaterniyon grubudur.

$G_1$ için $\mathbb{F}_9$ cismini, $G_2$ için @ex:frbg-near-field-nine örneğindeki yakın cismi elde ederiz. Dokuz nokta üzerinde başkaları da var mıdır? Teorem gereğince $H$, $\mathbb{F}_3$ üzerinde tersinir $2 \times 2$ matrislerden oluşan sekiz elemanlı bir gruptur ve devirli ya da bir kuaterniyon grubudur. $\mathrm{GL}_2(3)$ grubunun mertebesi 48, Sylow 2-alt gruplarınınki 16'dır. Bunlardan biri, $\mathbb{F}_9$'un $b \ne 0$ olan 16 $a \mapsto ba$ ve $a \mapsto ba^3$ dönüşümünden oluşur. $a \mapsto ba^3$ dönüşümünün mertebesi, $b$ bir kare ise 2, değilse 4'tür. Demek ki yalnızca $a \mapsto ba$ dönüşümlerinin mertebesi 8 olabilir ve mertebesi 8 olan bir tek devirli alt grup vardır. Bir kuaterniyon grubunun mertebesi 2 olan yalnızca bir elemanı vardır, mertebesi 8 olan elemanı ise yoktur. Demek ki $b$ kare olmak üzere $a \mapsto ba$ ve $b$ kare olmamak üzere $a \mapsto ba^3$ dönüşümlerinden oluşur. Sylow alt grupları eşlenik olduğundan, noktaların yeniden adlandırılması farkıyla, dokuz nokta üzerinde tam olarak iki kesin 2 kat geçişli grup vardır.

## Bütün sonlu yakın cisimler

Dickson 1905'te genel bir kuruluş buldu [@dickson1905]. Bu, @ex:frbg-dickson örneğini genelleştirir. $q$ bir asalın kuvveti ve $n \ge 1$ olsun ve şunları varsayın:

1. $n$'nin her asal böleni $q - 1$'i böler,
2. 4, $n$'yi bölüyorsa 4, $q - 1$'i böler.

O zaman $\mathbb{F}_{q^n}$'nin çarpması, $a \mapsto a^q$ otomorfizmasının kuvvetleriyle, sonuç bir yakın cisim olacak biçimde değiştirilebilir. $n = 1$ için hiçbir şey değişmez. $n = 2$ için koşullar $q$'nun tek sayı olduğunu söyler ve @ex:frbg-dickson örneğindeki yakın cisimler elde edilir.

Zassenhaus bunun neredeyse hepsi olduğunu ispatladı [@zassenhaus1935]. Teoremini ispatsız ifade ediyoruz. Tam olarak yedi istisna dışında, her sonlu yakın cisim Dickson'ın kuruluşundan gelir. İstisnaların mertebeleri şunlardır:
$$
5^2, \quad 7^2, \quad 11^2, \quad 11^2, \quad 23^2, \quad 29^2, \quad 59^2 .
$$

Bir istisnayla daha önce karşılaştık. @ex:frbg-sl25 gereğince $\mathbb{F}_{11}^2 \rtimes \mathrm{SL}_2(5)$ grubu 121 nokta üzerinde kesin 2 kat geçişlidir ve ona ait yakın cismin çarpımsal grubu çözülebilir değildir. 25 elemanlı istisna $\mathrm{SL}_2(3)$ grubuna aittir (@exr:frbg-sl23).

## Sonsuz gruplar

Teoremin 1. maddesi sonsuz yakın cisimler için de geçerlidir. 2. madde sonlu durumu gerektirir, çünkü çekirdeği kullanır. Her sonsuz kesin 2 kat geçişli grup da bir yakın cismin grubu mudur? Böyle bir grubun 1'den farklı değişmeli bir normal alt grubu olurdu: $x \mapsto x + b$ dönüşümlerinin grubu. Rips, Segev ve Tent, 1'den farklı hiçbir değişmeli normal alt grubu olmayan kesin 2 kat geçişli bir grup kurdu [@rips2017]. Demek ki cevap hayırdır.

::: check chk:frbg-near-fields
1. Dokuz elemanlı yakın cisimde $(1 + i) \circ (1 - i)$ ve $(1 - i) \circ (1 + i)$'yi hesaplayın.
2. 15 noktalı bir küme üzerinde kesin 2 kat geçişli bir grup var mıdır?
3. Her sonlu yakın cisimde $a \circ (-1) = -a$ olduğunu gösterin.
:::
