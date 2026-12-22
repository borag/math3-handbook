---
title: Çözümler
source: content/D12-algorithms/12-cook-levin/solutions.md
source_hash: "b7e4bcc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ckl-sat
1. Hayır. Dört tümcede $x_1$ ve $x_2$ için dört işaret örüntüsünün hepsi vardır ve iki değişkenin her atanışı bunlardan birini yanlış yapar.
2. $(\neg x_1 \vee \neg x_2) \wedge (\neg x_1 \vee \neg x_3) \wedge (\neg x_2 \vee \neg x_3)$: her tümce, doğru olan değişkenlerden bir çiftini yasaklar.
3. 1\. adım $(\neg x_1)$ birim tümcesini bulur ve $x_1 = 0$ yapar. Sonra $(x_1 \vee x_2)$ tümcesi $x_2 = 1$ olmasını, $(\neg x_2 \vee x_3)$ tümcesi $x_3 = 1$ olmasını zorunlu kılar. Bütün değişkenlerin değeri vardır ve hiçbir tümce yanlış değildir, bu yüzden çağrı seçim yapmadan doğru döndürür.
:::

::: answer chk:ckl-cook-levin
1. $T$, $q(10) = 100$ ile $10 + 1 + 10 = 21$ sayılarından büyük olanıdır, yani $T = 100$. Tablo 101 satırdan oluşur ve her satırda 101 hücre vardır, toplam 10 201 hücre.
2. Bu tümceler olmasaydı 0. satır, sertifikada bir boşluk bulunan $x\#0\sqcup 1$ gibi bir dizgi tutabilirdi. Bu, hiçbir $x\#y$ üzerindeki bir çalışmanın başlangıcı değildir ve $V$, $x \notin A$ olduğu hâlde onu kabul edebilirdi. Tümceler, serbest hücrelerin bir $y$ dizgisini ve ardından boşlukları tutmasını sağlar.
3. 1, 2 ve 3. grupları sağlayan her atama, $V$'nin bir $x\#y$ üzerindeki bir çalışmasını betimler ve bu çalışma kabul etmez. Bu yüzden $T$. satır kabul eden bir durum içermez ve 4. grubun tümcesi yanlıştır. Dolayısıyla $\varphi_x$ sağlanabilir değildir.
:::

::: answer chk:ckl-three-sat
1. $(x_1 \vee x_2 \vee y_1) \wedge (\neg y_1 \vee x_3 \vee y_2) \wedge (\neg y_2 \vee x_4 \vee x_5)$. $t = 4$ ile $i \le 2$ için $y_i$'yi doğru yapın, yani $y_1 = y_2 = 1$. İlk iki tümce $y_1$ ve $y_2$ ile, sonuncusu $x_4$ ile sağlanır.
2. Yeni değişkenlerin değerleri tümceye bağlıdır. $(x_1 \vee x_2 \vee x_3 \vee x_4)$ ve $(x_5 \vee x_6 \vee x_7 \vee x_8)$ tümceleri $y_1$'i paylaşsın. Yalnızca $x_1$ ve $x_8$ doğruysa ilk zincir $y_1 = 0$, ikincisi $y_1 = 1$ ister. Böylece sağlanabilir bir formül sağlanamaz hâle gelirdi.
3. Yaylar, ilk tümce için $\neg x_1 \to x_2$ ve $\neg x_2 \to x_1$, ikinci tümce için $x_1 \to x_2$ ve $\neg x_2 \to \neg x_1$, üçüncü tümce için $x_2 \to x_1$ ve $\neg x_1 \to \neg x_2$'dir. Güçlü bileşenler $\{x_1, x_2\}$ ve $\{\neg x_1, \neg x_2\}$'dir, yani hiçbir değişken kendi değillemesinin bileşeninde değildir. Formül $x_1 = x_2 = 1$ ile sağlanabilirdir.
:::

::: answer chk:ckl-independent-set
1. 9 köşe ve 15 ayrıt: 9'u üçgenlerde, 6'sı zıt literaller arasında. Bunlar $C_1$'deki $x_1$'i $C_2$ ve $C_3$'teki $\neg x_1$'e, $C_1$'deki $\neg x_2$'yi $C_2$'deki $x_2$'ye, $C_2$'deki $x_2$'yi $C_3$'teki $\neg x_2$'ye, $C_1$ ve $C_2$'deki $x_3$'ü $C_3$'teki $\neg x_3$'e bağlar.
2. $C_1$'deki $x_3$, $C_2$'deki $x_3$ ve $C_3$'teki $\neg x_2$. Bu, $x_2 = 0$ ve $x_3 = 1$ verir, $x_1$ herhangi bir değer alabilir.
3. Bir üçgenin üç köşesi ikişer ikişer komşudur, bu yüzden bir bağımsız küme onlardan en çok birini içerir. $m$ üçgen vardır, dolayısıyla her üçgenden en çok bir köşesi olan $m$ köşelik bir kümenin her üçgenden tek bir köşesi vardır.
:::

::: answer chk:ckl-colouring
1. $B$'ye giden ayrıt, $B$'nin rengini yasaklar, bu yüzden her literal köşesi $T$'nin ya da $F$'nin rengini taşır. Bu iki renk doğruluk değerleridir.
2. Herhangi bir renk. $p$ köşesi $B$'nin rengini, $q$ köşesi $F$'nin rengini alamaz. $(p, q) = (T, B)$, $(F, T)$ ve $(F, B)$ seçimleri $r$'ye sırasıyla $F$, $B$ ve $T$ renklerini verir.
3. $3 + 2 \cdot 3 + 6 \cdot 3 = 27$.
:::

::: answer chk:ckl-hamiltonian
1. $3 \cdot (3 \cdot 3 + 3) + 3 + 2 = 41$.
2. $C_1$'i sağlayan yedi atama, yani $x_1 = 0$, $x_2 = 1$, $x_3 = 0$ dışındakilerin hepsi. Her biri satırları kendi yönlerinde dolaşır ve literali doğru olan bir satırdan yaptığı bir sapmayla $c_1$'i ziyaret eder.
3. Her düğüm için $v_{\mathrm{in}}$ ve $v_{\mathrm{out}}$ olmak üzere iki köşe olsaydı, bir döngü $v_{\mathrm{in}}$'e $u_{\mathrm{out}}$'tan girip ondan bir $w_{\mathrm{out}}$'a çıkabilir, sonra $w_{\mathrm{in}}$'e geçebilirdi. Bu, $w$'yi yönüne ters geçerdi ve $D$'nin hiçbir yayını izlemezdi. $v_{\mathrm{mid}}$ köşesinin derecesi 2'dir, bu yüzden bir döngü $v$'nin üç köşesini tek parça hâlinde geçer.
:::

::: answer chk:ckl-subset-sum
1. @fig:ckl-subset-sum içindeki gibi $x_3, x_2, x_1, C_1$ sütunlarıyla: $y_1 = 0011$, $z_1 = 0010$, $y_2 = 0101$, $z_2 = 0100$, $y_3 = 1000$, $z_3 = 1001$, $g_1 = h_1 = 0001$ ve $t = 1113$.
2. 2 tabanında beş birli bir basamak bir sonraki basamağa elde verirdi ve bir toplam, her basamakta eşitlik sağlanmadan $t$'ye eşit olabilirdi. 10 tabanı, 5'in üzerindeki ilk uygun tabandır. 6 tabanı da işe yarardı.
3. $S = 15$ ve $t = 10 \le S$, bu yüzden $p = 20$ ve $q = 25$ ekleyin. $3, 5, 7, 20, 25$ örneğinin toplamı 60'tır ve $\{3, 7, 20\}$ ile $\{5, 25\}$ kümelerinin ikisinin de toplamı 30'dur. $p$'nin bulunduğu tarafta $3 + 7 = 10$ vardır.
:::

::: answer chk:ckl-karp
1. Örneğin küme örtüsü, tam örtü, Steiner ağacı, geri besleme düğüm kümesi ve 0-1 tam sayılı programlama.
2. İlki: kesindir ve üstel zaman alır.
3. Her değişken için on tümce olduğunda birkaç seçim birçok tümceyi birim tümce yapar ve birim yayılımı ağacın tepesine yakın bir yerde yanlış bir tümceye ulaşır. Ağaç kısadır. Büyüklüğü sabit bir oran için yine $n$ ile üstel olarak büyür, ama eşik yakınındakinden daha yavaş.
:::

## Alıştırmalar

::: solution exr:ckl-satisfy
Tümceler $x_1 \to x_3$, $x_2 \to x_3$ ve $x_1$ ile $x_2$'nin ikisinin birden doğru olmamasını söyler. $x_1 = 1$ ise $x_3 = 1$ ve $x_2 = 0$ olur. $x_1 = 0$ ve $x_2 = 1$ ise $x_3 = 1$ olur. $x_1 = x_2 = 0$ ise ilk tümce $x_3 = 0$ ister. Böylece $x_1 x_2 x_3$ için sağlayan atamalar $000$, $011$ ve $101$'dir. DPLL $x_1 = 1$ yapar. Birim yayılımı sonra ikinci tümceyle $x_3 = 1$, dördüncü tümceyle $x_2 = 0$ yapar. Hiçbir tümce yanlış değildir, bu yüzden bir seçimden sonra $101$ döndürür.
:::

::: solution exr:ckl-graph-hand
Çizgenin 9 köşesi ve 15 ayrıtı vardır: 9'u üçgenlerde, 6'sı zıt literaller arasında. Bir bağımsız küme, $C_1$'deki $x_1$, $C_2$'deki $\neg x_2$ ve $C_3$'teki $x_1$'dir. Bu, $x_1 = 1$ ve $x_2 = 0$ verir, $x_3$ herhangi bir değer alabilir. $C_1$'deki $x_2$, $C_2$'deki $\neg x_2$ ve $C_3$'teki $x_1$ köşeleri her üçgenden birer tanedir ama bağımsız değildir, çünkü ilk ikisi zıttır. Formülün beş sağlayan ataması vardır ve çizgenin üç köşeli on iki bağımsız kümesi vardır.
:::

::: solution exr:ckl-subset-sum-hand
$x_3, x_2, x_1, C_3, C_2, C_1$ sütunlarıyla sayılar $y_1 = 001001$, $z_1 = 001110$, $y_2 = 010010$, $z_2 = 010101$, $y_3 = 100011$, $z_3 = 100100$, $g_1 = h_1 = 000001$, $g_2 = h_2 = 000010$, $g_3 = h_3 = 000100$ ve $t = 111333$'tür. Atama $y_1$, $y_2$ ve $z_3$'ü seçer, toplam $111111$ olur. Her tümcenin bir doğru literali vardır, bu yüzden her tümcenin iki aylak sayısını da ekleyin: $111111 + 222 = 111333$.
:::

::: solution exr:ckl-two-occurrences
Şu adımları yineleyin. Boş bir tümce varsa hayır deyin. Hiç tümce kalmadıysa evet deyin. Bir $x$ değişkeni yalnızca tek işaretle geçiyorsa ona bu literalleri doğru yapan değeri verin ve onu içeren tümceleri silin. Bunlar sağlanmıştır ve $x$ başka hiçbir yerde geçmez. Aksi hâlde $x$ tam iki tümcede, $C = (x \vee C')$ ve $D = (\neg x \vee D')$ içinde geçer. Bunları $C' \vee D'$ tümcesiyle değiştirin.

Yeni formül, ancak ve ancak eskisi sağlanabilirse sağlanabilirdir. $C$ ve $D$'yi sağlayan bir atama, $x$ ve $\neg x$ birlikte doğru olmadığından $C'$'yü ya da $D'$'yü doğru yapar. Tersine, bir atama $C' \vee D'$'yü doğru yapıyorsa $C'$ doğru olduğunda $x = 0$ yapın, bu $D$'yi sağlar; değilse $x = 1$ yapın, bu $C$'yi sağlar. Yeni tümce $C'$ ve $D'$'nin geçişlerini devralır, bu yüzden her değişken hâlâ en çok iki tümcede geçer. Her adım bir değişkeni kaldırır, dolayısıyla en çok $n$ adım vardır ve her biri polinom zamandadır.
:::

::: solution exr:ckl-colour-search
$D(G)$ yanlışsa boyama yoktur. Değilse, komşu olmayan her $u, v$ köşe çifti için sırayla, $uv$ ayrıtı eklenmiş çizge hakkında $D$'ye sorun ve cevap evet ise ayrıtı tutun. Sonuçtaki $G^*$ çizgesinin üç renkli bir boyaması vardır ve $G^*$'a bu özellik kaybedilmeden hiçbir ayrıt eklenemez. $G^*$'ın bir $c$ boyamasını alın. $c(u) \ne c(v)$ ve $uv$ bir ayrıt değilse $c$, $G^* + uv$'yi de boyar, bu imkânsızdır. Dolayısıyla iki köşe $G^*$'da ancak ve ancak aynı renkteyse komşu değildir. Komşu olmama sınıfları en çok üçtür ve her sınıfı tek bir renkle boyamak $G^*$'ın, dolayısıyla $G$'nin bir boyamasını verir. Algoritma en çok $n(n - 1)/2 + 1$ çağrı yapar.
:::

::: solution exr:ckl-bin-packing
PARTITION için $S$ sayıların toplamı olsun. $S$ tek sayıysa örneği SUBSET-SUM'ın sabit bir hayır örneğine eşleyin. Değilse örneği aynı sayılara ve $S/2$ hedefine eşleyin: toplamı $S/2$ olan bir küme, bir parçalamanın bir tarafıdır. BIN-PACKING NP'dedir; sertifika, her öğenin hangi kutuda olduğudur. Zorluk için, toplamı çift bir $S$ sayısı olan bir PARTITION örneğini aynı boyutlara, $b = 2$ ve $C = S/2$'ye eşleyin. $S/2$ kapasiteli iki kutu, toplam boyutu $S$ olan öğeleri ancak ikisi de doluyken alır, bu yüzden bir yerleştirme bir parçalamadır. Tek sayı olan toplamlar sabit bir hayır örneğine gider.
:::

::: solution exr:ckl-ham-path
HAM-PATH NP'dedir; sertifika yolun kendisidir. $G$'nin $n \ge 3$ köşesi olsun ve bir $v$ köşesi seçin. $G'$'yü $G$'den şöyle kurun: $v$ ile aynı komşulara sahip bir $v'$ köşesi, yalnızca $v$'ye bağlı bir $s$ köşesi ve yalnızca $v'$'ne bağlı bir $t$ köşesi ekleyin. $v, u_1, \dots, u_{n-1}, v$, $G$'nin bir Hamilton döngüsüyse $s, v, u_1, \dots, u_{n-1}, v', t$, $G'$'nün bir Hamilton yoludur, çünkü $u_{n-1}$, $v$'nin, dolayısıyla $v'$'nün komşusudur. Tersine, $s$ ve $t$'nin derecesi 1'dir, bu yüzden $G'$'nün bir Hamilton yolunun uçları bunlardır. Yol $s, v, u_1, \dots, u_{n-1}, v', t$ biçimindedir ve $u_1, \dots, u_{n-1}$, $G$'nin öbür köşeleridir. O zaman $u_{n-1}$, $v'$'nün, dolayısıyla $v$'nin komşusudur ve $v, u_1, \dots, u_{n-1}, v$, $G$'nin bir Hamilton döngüsüdür.
:::

::: solution exr:ckl-start-clauses
$n = 1$ ile 0. hücre $(q_0, 1)$'i, 1. hücre $\#$'i tutar. 2 ve 3. hücreler serbesttir, 4 ve 5. hücreler boşluk tutar. Tümceler $(z_{0,0,(q_0,1)})$, $(z_{0,1,\#})$, $(z_{0,4,\sqcup})$ ve $(z_{0,5,\sqcup})$ birim tümceleri, $j = 2, 3$ için $(z_{0,j,0} \vee z_{0,j,1} \vee z_{0,j,\sqcup})$ tümceleri ve $(\neg z_{0,2,\sqcup} \vee z_{0,3,\sqcup})$ tümcesidir. Bunlar 7 tümcedir. 1. grupla birlikte serbest hücreler $\sqcup\sqcup$, $0\sqcup$, $1\sqcup$ ya da iki bitlik dört dizgiden birini tutar. Bu 7 doldurma, uzunluğu en çok 2 olan 7 sertifikayı gösterir: boş dizgi, 0, 1, 00, 01, 10 ve 11.
:::

::: solution exr:ckl-three-cells
$\delta(r, s) = (r', s', \mathrm{R})$ olsun. $j - 1$ hücresinde $(r, s)$, $j$ hücresinde $b$ simgesi, $j + 1$ hücresinde $c$ olan bir satır alın. İkinci bir satırda $j - 1$ hücresinde $s$, aynı $b$ ve $c$ olsun ve kafa $h \ge j + 2$ hücresinde bulunsun. Birinci satırın ardılında $j$ hücresi $(r', b)$'yi, ikincinin ardılında $b$'yi tutar. İki satır $j$ ve $j + 1$ hücrelerinde uyuşur, bu yüzden yalnızca bu hücreleri gören bir kural bir sonraki satırın $j$ hücresini belirleyemez. Sola hareketle kurulan ayna görüntüsü örnek, $j + 1$ hücresinin de gerektiğini gösterir.

$D = \mathrm{S}$ olan hareketler için kuralın 2. durumunu değiştirin: $D = \mathrm{S}$ olduğunda ya da kafa hareket edemediğinde $\nu = (r', s')$. 3. durum değişmez, çünkü yerinde kalan bir kafa komşuya girmez. İspatta $D = \mathrm{S}$ olan bir adım yalnızca $h$ hücresini değiştirir, bunu 2. durum verir ve bütün öbür hücreler simgelerini 3. durumun son kısmıyla korur.
:::

::: solution exr:ckl-set-cover
İki problem de NP'dedir; sertifika, seçilen kümeler ya da köşelerdir. Bir $G$ çizgesini ve $k$'yı SET-COVER'a şöyle eşleyin: $U$ ayrıtlar kümesi olsun, $G$'nin her $v$ köşesi için $v$'deki ayrıtlardan oluşan bir $S_v$ kümesi alın ve aynı $k$'yı kullanın. Bir $C$ köşe kümesi bütün ayrıtları ancak ve ancak $v \in C$ için $S_v$ kümelerinin birleşimi $U$ ise örter.

DOMINATING-SET için $G$'nin yalıtılmış köşelerini silin ve her $uv$ ayrıtı için $u$ ve $v$'ye bağlı yeni bir $w_{uv}$ köşesi ekleyin. Sonuca $G'$ deyin ve $k$'yı tutun. $G$'nin bir köşe örtüsü $C$, $G'$'yü domine eder: her eski köşe bir ayrıt üzerindedir, bu yüzden $C$ içindedir ya da $C$'de bir komşusu vardır ve her $w_{uv}$ için $u$ ya da $v$ $C$ içindedir. Tersine, $D$, $G'$'yü domine etsin. $D$ içindeki her $w_{uv}$'yi $u$ ile değiştirin. Yeni küme daha büyük değildir ve yine domine eder. O zaman her $w_{uv}$, kümede bulunan $u$ ya da $v$ tarafından domine edilir, bu yüzden küme $G$'nin en çok $k$ köşeli bir köşe örtüsüdür.
:::

::: solution exr:ckl-planar
Düzlemsel çizgelerin 3-COLOURING problemi NP'dedir. $G$'yi düzlemde, köşeleri genel konumda ve ayrıtları doğru parçası olarak çizin. O zaman iki ayrıt en çok bir noktada kesişir, hiçbir noktadan üç ayrıt geçmez ve en çok $m^2$ kesişme vardır. Bir $uv$ ayrıtı alın ve $u$'dan başlayarak sırayla $1, \dots, r$ noktalarında başka ayrıtları kessin. $i$ noktasına düzeneğin bir $H_i$ kopyasını, $W$ ve $E$ $uv$ boyunca olacak şekilde koyun. $H_1$'in $W$'sini $u$ ile, $H_i$'nin $E$'sini $H_{i+1}$'in $W$'siyle özdeşleştirin ve $H_r$'nin $E$'sini $v$'ye bir ayrıtla bağlayın. Her düzenek iki ayrıt üzerindedir ve kesen ayrıt ondan $N$'den $S$'ye aynı biçimde geçer. Sonuç olan $G'$ düzlemseldir ve polinom büyüklüktedir.

$G'$'nün bir boyamasında her düzeneğin $W$ ve $E$ köşeleri aynı renktedir. Bu yüzden $H_r$'nin $E$'si $u$'nun rengindedir ve son ayrıt $u$ ile $v$'ye farklı renkler verdirir. Dolayısıyla boyama $G$'nin bir boyamasına kısıtlanır. Tersine, $G$'nin bir $c$ boyaması, $uv$ ayrıtı üzerindeki $W$ ve $E$ köşelerine $c(u)$ rengini verir ve düzenek bu renkleri genişletir. $H_r$'nin $E$ köşesi $c(u) \ne c(v)$ rengindedir, bu yüzden son ayrıt uygundur.
:::

::: solution exr:ckl-four-occurrences
Problem NP'dedir. $\varphi$, 3-SAT'ın bir formülü olsun ve $x$, $k \ge 2$ tümcede geçsin. Geçişlerini, her tümce için bir tane olmak üzere yeni $x_1, \dots, x_k$ değişkenleriyle değiştirin. $i = 1, \dots, k$ için $(\neg x_i \vee x_{i+1} \vee f_i)$ tümcelerini, $x_{k+1} = x_1$ ve her biri için yeni bir $f_i$ değişkeniyle ekleyin ve ayrıca şu beş tümceyi
$$
(\neg f_i \vee p_i \vee q_i),\ (\neg f_i \vee \neg p_i \vee r_i),\ (\neg f_i \vee \neg q_i \vee \neg r_i),\ (p_i \vee \neg q_i \vee r_i),\ (\neg p_i \vee q_i \vee \neg r_i),
$$
üç yeni $p_i, q_i, r_i$ değişkeniyle ekleyin. $f_i = 1$ için beş tümce sağlanamaz: ilk üçü $p_i = q_i = 0$, $p_i = 1, r_i = 0$ ve $q_i = r_i = 1$ atamalarını, son ikisi $p_i q_i r_i$'nin kalan iki ataması $010$ ve $101$'i dışlar. $f_i = 0$ için $p_i = q_i = r_i = 0$ onları sağlar. Böylece beş tümce $f_i = 0$ olmasını zorunlu kılar ve tümce döngüsü $x_1 \to x_2 \to \dots \to x_k \to x_1$ der, yani bütün $x_i$ eşittir. Yeni formül ancak ve ancak $\varphi$ sağlanabilirse sağlanabilirdir.

Her $x_i$ 3 tümcede, her $f_i$ 4 tümcede, $p_i, q_i, r_i$ değişkenlerinin her biri 4 tümcede geçer. Her tümcenin üç farklı değişken üzerinde üç literali vardır ve büyüklük $O(|\varphi|)$'dir.
:::

::: solution exr:ckl-integer-programs
Problem NP'dedir; sertifika $x$'tir. 3-SAT'ın $x_1, \dots, x_n$ değişkenli bir formülü için her tümceye bir satır yazın: pozitif literalleri üzerinden $x_i$'lerin ve negatif literalleri üzerinden $1 - x_i$'lerin toplamı en az 1 olmalıdır. Sabitleri sağa taşımak, elemanları $1$, $-1$ ve $0$ olan bir $A$ satırı ve 1 eksi negatif literal sayısına eşit bir $b$ elemanı verir. $\{0, 1\}^n$ içindeki bir vektör, ancak ve ancak atama tümcenin bir literalini doğru yapıyorsa satırı sağlar.
:::

::: solution exr:ckl-cook-paper
Cook, bir sorgu makinesi $S$ kümesine $T$ için bir kâhinle polinom zamanda karar veriyorsa $S$'nin $T$'ye P-indirgenebilir olduğunu söyler. Bu, $T$'ye birçok soru sorulmasına ve cevapların herhangi biçimde kullanılmasına izin verir, oysa $\le_p$ tek soruya izin verir ve onun cevabını döndürür. $\le_p$ ile indirgenebilen her küme P-indirgenebilirdir ve P-indirgemeler bir kümeyi tümleyenine de indirger. Cook, deterministik olmayan bir makinenin polinom zamanda kabul ettiği her kümenin, disjonktif normal biçimdeki totolojilere P-indirgenebilir olduğunu ispatlar. DNF'deki bir formül ancak ve ancak değillemesi, yani CNF'deki bir formül, sağlanamazsa totolojidir. Bu yüzden onun kümesi, bu değilleme farkıyla, CNF-SAT'ın tümleyenidir ve ispatı, @thm:ckl-cook-levin içindeki gibi bir çalışma için bir formül yazar. Her teriminde en çok üç literal bulunan totolojilerin ve birincisi ikincisinin bir alt çizgesine izomorf olan çizge çiftlerinin de aynı derecede zor olduğunu ispatlar.
:::

::: solution exr:ckl-karp-paper
CLIQUE için Karp, bir literal ve onu içeren bir tümceden oluşan her çift için bir köşe alır ve $k$ tümce sayısıdır. İki köşe, tümceleri farklıysa ve literalleri zıt değilse bağlanır. Bu, @prop:ckl-independent-set içindeki $G_\varphi$'nin tümleyenidir, yani iki indirgeme @prop:npc-independent-clique farkıyla uyuşur. CHROMATIC NUMBER için, $n \ge 4$ değişkenle, her değişken için $v_i$, $x_i$ ve $\bar x_i$ köşelerini, her tümce için $c_j$ köşesini alır. $v_i$ köşeleri bir klik oluşturur. Her $v_i$, $j \ne i$ için $x_j$ ve $\bar x_j$'ye, her $x_i$, $\bar x_i$'ye, her $c_j$ de $C_j$ içinde olmayan literallere bağlanır. Soru, $n + 1$ renkli bir boyamadır. $x_i$ ya da $\bar x_i$ üzerindeki $i$ rengi doğru literali işaretler, öbürü fazladan rengi alır. $c_j$ köşesi $C_j$'nin doğru bir literalinin rengini ister. Böylece renk sayısı $n$ ile büyür, oysa @thm:ckl-colouring üç renk kullanır. 0-1 INTEGER PROGRAMMING için Karp her tümce için bir eşitsizlik yazar, bu @exr:ckl-integer-programs ile aynıdır.
:::

::: solution exr:ckl-levin-paper
Levin'in anlamında bir arama problemi, verilen bir $x$ için, uzunluğu $|x|$'in bir polinomuyla sınırlı ve polinom zamanda kontrol edilen bir $R(x, y)$ bağıntısını sağlayan bir $y$ ister. Bu türden her problem ona, örnekler için bir dönüşüm ve çözümleri geri götüren bir dönüşümle, ikisi de polinom zamanda olmak üzere indirgeniyorsa, o arama problemi evrenseldir. Notu, aralarında sonlu bir kümenin verilen alt kümelerle örtülmesinin de bulunduğu birkaç problemin evrensel olduğunu söyler. Evrensel bir arama problemi NP-tam bir karar problemi verir: bir $y$ var mı? Arama için bir yöntem ona da karar verir. Öbür yön için @thm:npc-search-decision, CLIQUE için bir karar yönteminin $n + 1$ çağrıyla bir çözüm bulduğunu gösterir. Aynısı her NP-tam problem için geçerlidir, çünkü “bu bitlerle başlayan bir çözüm var mı?” soruları NP'dedir ve ona indirgenir. Levin ayrıca bu türden bir arama probleminin, bir çözümü kontrol etme zamanı dışında, bir sabit çarpan farkıyla optimal bir algoritması olduğunu gösterir. Bütün programları paralel çalıştırır ve çıktılarını kontrol eder.
:::

::: solution exr:ckl-tovey-paper
Her tümcenin üç farklı değişken üzerinde üç literali olsun ve her değişken en çok üç tümcede geçsin. Bir yanda tümceler, öbür yanda değişkenler olan, değişken tümcede geçiyorsa ayrıtı bulunan iki parçalı çizgeyi kurun. $X$ tümce kümesinin $3|X|$ ayrıtı vardır ve komşularının her biri bunlardan en çok üçünü alır, bu yüzden $X$'in en az $|X|$ komşusu vardır. Hall teoremi (@thm:hall) gereğince çizgenin bütün tümceleri örten bir eşlemesi vardır. Eşlenen her değişkene, tümcesindeki literalini doğru yapan değeri verin, öbürlerine herhangi bir değer verin. O zaman her tümcenin doğru bir literali olur. İki parçalı bir çizgenin eşlemesi polinom zamanda bulunur, örneğin Bölüm 9'daki akışlarla, bu yüzden bu, sağlayan bir atamayı polinom zamanda verir.
:::

::: solution exr:ckl-threshold
`TestThreshold` testini Go 1.26'lı bir Linux sunucusunda `go test -run Threshold -v -threshold` ile, her oranda 400 formülle çalıştırdık. Tablo sağlanabilir formüllerin oranını ve parantez içinde formül başına üretim ile `DPLL` için ortalama süreyi verir.

| $r$ | $n = 10$ | $n = 20$ | $n = 40$ |
|---|---|---|---|
| 2.0 | 1.000 (0.03 ms) | 1.000 (0.4 ms) | 1.000 (0.6 ms) |
| 3.0 | 0.993 (0.12 ms) | 1.000 (0.4 ms) | 1.000 (1.7 ms) |
| 3.5 | 0.960 (0.06 ms) | 0.988 (0.4 ms) | 0.998 (2.8 ms) |
| 4.0 | 0.850 (0.08 ms) | 0.860 (0.8 ms) | 0.848 (6.8 ms) |
| 4.5 | 0.660 (0.10 ms) | 0.530 (0.8 ms) | 0.380 (9.6 ms) |
| 5.0 | 0.505 (0.33 ms) | 0.330 (0.8 ms) | 0.138 (5.8 ms) |
| 5.5 | 0.278 (0.33 ms) | 0.120 (1.2 ms) | 0.010 (5.8 ms) |
| 6.0 | 0.225 (0.96 ms) | 0.062 (1.1 ms) | 0.005 (4.2 ms) |
| 7.0 | 0.072 (0.19 ms) | 0.003 (0.6 ms) | 0.000 (3.9 ms) |

Oran, $r = 3.5$ ile $r = 6$ arasında 1'e yakın bir değerden 0'a yakın bir değere düşer. Eğriler $r = 4$ yakınında kesişir ve $n$ büyüdükçe düşüş dikleşir. $n = 40$ için düşüş $r = 4$ ile $r = 5$ arasındadır, bu $4.27$ yakınındaki eşikle uyumludur. Küçük çalışmaların süreleri gürültülüdür, ama $n = 40$ için en yavaş oran, düşüşe yakın olan $4.5$'tir.

Test önce @sec:ckl-karp içinde anılan $n = 20$ taramasını, sonra tabloyu çalıştırır, bu yüzden $n = 20$ sütunu her oranda 400 formüllük ikinci bir örneklemdir. Oranları, $r = 5$'te 0.067'ye varan farklarla, kısımdakilerden ayrılır. 400 formüllük iki örneklem sıklıkla bu kadar ayrılır.
:::
