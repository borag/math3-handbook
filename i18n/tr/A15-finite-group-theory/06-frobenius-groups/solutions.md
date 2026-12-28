---
title: "Çözümler"
source: content/A15-finite-group-theory/06-frobenius-groups/solutions.md
source_hash: "4490d6ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:frbg-opening
1. $s + ti$'nin küpü $s - ti$'dir. $x = 1 - i$ için $x^3 = 1 + i$ ve $(1 + i)(1 + i) + 1 = 2i + 1 = 1 - i$ elde ederiz. Demek ki sabit nokta $1 - i$'dir.
2. Ortak elemanlar, $a \ne 0$ bir kare olmak üzere $x \mapsto ax + b$ dönüşümleridir. Bunlardan $4 \cdot 9 = 36$ tane vardır.
3. Tek sayı olan $n$ için. O zaman her yansıma bir köşeyi sabit bırakır ve yalnızca 1'den farklı dönmelerin sabit köşesi yoktur. Çift sayı olan $n$ için kenarların orta noktalarından geçen $n/2$ yansımanın da sabit köşesi yoktur. Bunlar $n$ dönmeyle birlikte $3n/2$ elemandır ve $3n/2$, $2n$'yi bölmez.
:::

::: answer chk:frbg-descriptions
1. Yalnızca ikincisi. $D_6$'da mertebesi 2 olan dönme bütün elemanlarla değişmelidir, çarpımda ise $\mathbb{Z}/3$'ün elemanları öyledir. @lem:frbg-centralizers gereğince böyle bir eleman $N \cap H = 1$'in içinde olurdu. $\mathbb{F}_7$'nin bütün $x \mapsto ax + b$ dönüşümlerinin grubu @ex:frbg-affine örneğinin bir durumudur.
2. $|N||H| = 56$'dır ve $|H|$, $|N| - 1$'i böler. $|H| = 2, 4, 8, 14, 28$ için bu geçerli değildir. Demek ki $|N| = 8$ ve $|H| = 7$'dir.
3. Aynı biçimde $|N| = 13$ ve $|H| = 3$'tür. Mertebesi 3 olan elemanlar $N$'nin dışındaki elemanlardır, dolayısıyla $39 - 13 = 26$ tane vardır.
:::

::: answer chk:frbg-theorem
1. $g \notin H$ için $H \cap gHg^{-1}$ kesişimi, birim elemandan ve iki ayrık transpozisyonun çarpımlarından oluşan $V_4$ grubudur. Demek ki koşul ancak ve ancak $M$ bu grubu içeriyorsa, yani $M = V_4$ ve $M = H$ için sağlanır.
2. $r^3$ elemanı merkezîdir. $H$'nin üç eşleniğinin her biri iki yansıma içerir ve bunlar farklıdır. Demek ki eşlenikler $M$'de kesişir ve teorem uygulanır. $N$ kümesi altı yansıma dışındaki bütün elemanlardan oluşur. Bu $\langle r \rangle$ grubudur ve $|N| = |G : H||M| = 3 \cdot 2$'dir.
3. Adım 1'de $h \in H$ için $hDh^{-1} = D$ olması gerekir. Adım 3'te $H/M$ bölüm grubunun karakterleri gerekir.
:::

::: answer chk:frbg-complements
1. Yalnızca $\mathbb{Z}/15$. $\mathbb{Z}/4 \times \mathbb{Z}/2$ ve $D_4$ grupları bir $V_4$ içerir; $S_3$ ise mertebesi $2 \cdot 3$ olan ve devirli olmayan bir gruptur. $\mathbb{Z}/15$ grubu $\mathbb{F}_{16}^\times$'e izomorftur, dolayısıyla @ex:frbg-affine gereğince bir tümleyendir.
2. Sylow 5-alt gruplarının sayısı 9'u böler ve 5 modülünde 1'dir, dolayısıyla 1'dir. Sylow 3-alt gruplarının sayısı 5'i böler ve 3 modülünde 1'dir, dolayısıyla 1'dir. Demek ki $H$, Sylow alt gruplarının direkt çarpımıdır. Bunlar @thm:frbg-complement-sylow gereğince devirlidir ve mertebeleri aralarında asaldır. Demek ki $H$ devirlidir.
3. Çift sayı olanları: 2, 4, 6 ve 8.
:::

::: answer chk:frbg-automorphisms
1. Tek sayı olan $n$'ler için. Bir otomorfizma, $a$ tersinir olmak üzere $x \mapsto ax$ biçimindedir ve $a - 1$ de tersinir ise sabit noktasızdır. Tek sayı olan $n$ için $a = -1$ alın. Çift sayı olan $n$ için $a$ tek sayıdır, dolayısıyla $a - 1$ çift sayıdır ve tersinir değildir.
2. Otomorfizmalar, 0'dan farklı üç elemanın altı permütasyonudur. Bunların üçü iki elemanın yerlerini değiştirir ve üçüncüyü sabit bırakır. Demek ki sabit noktasız iki otomorfizma vardır; bunlar mertebesi 3 olanlardır.
3. 5 asal olduğundan $\alpha$'nın 1'den farklı bütün kuvvetleri sabit noktasızdır. Demek ki $\langle \alpha \rangle$'nın $G \setminus \{1\}$ üzerindeki yörüngelerinin beş elemanı vardır ve $|G|$, 5 modülünde 1'dir.
:::

::: answer chk:frbg-nilpotent
1. Örneğin $(1, 1, -2)$ vektörü.
2. Evet, örneğin $x \mapsto -x$ ile $\mathbb{Z}/45 \rtimes \mathbb{Z}/2$. Genel olarak $|H|$, $9 - 1$'i ve $5 - 1$'i böler, dolayısıyla 2 ya da 4'tür. 4 mertebesi $N = \mathbb{F}_9 \times \mathbb{F}_5$ için ortaya çıkar; orada $H$'nin bir üreteci her çarpanda, mertebesi 4 olan bir elemanla çarpar.
3. $Q \rtimes \langle \alpha \rangle$'nın bir Frobenius grubu olmak zorunda olduğu Adım 2'de. Bunun için $\alpha$'nın 1'den farklı bütün kuvvetlerinin $Q$ üzerinde sabit noktasız olması gerekir. Adım 1'de ise $\alpha$'nın bir kısıtlamasının aşikâr olduğunu ya da mertebesinin yine aynı asal olduğunu gösterir.
:::

::: answer chk:frbg-near-fields
1. $1 + i$ de $1 - i$ de kare değildir. Demek ki $(1 + i) \circ (1 - i) = (1 + i)^3(1 - i) = (1 - i)^2 = -2i = i$'dir. Aynı biçimde $(1 - i) \circ (1 + i) = (1 + i)^2 = 2i = -i$'dir.
2. Hayır. Sonlu bir kesin 2 kat geçişli grubun nokta sayısı bir asalın kuvvetidir.
3. $-1 = 1$ ise gösterilecek bir şey yoktur. Değilse $\alpha(a) = a \circ (-1)$ dönüşümü $(K, +)$'nın bir otomorfizmasıdır. 4. kural $(-1) \circ (-1) = -(1 \circ (-1)) = 1$ verir, dolayısıyla $\alpha^2 = 1$'dir. $a \ne 0$ için $a \circ (-1) = a = a \circ 1$ denklemi yanlıştır, dolayısıyla $\alpha$ sabit noktasızdır. @prop:frbg-order-two gereğince $\alpha(a) = -a$'dır.
:::

::: answer chk:frbg-exceptional
1. İlk ikisi. $\langle (1\ 2\ 3) \rangle$ grubunun mertebesi asaldır, $V_4$ ise normaldir. Birbirinden farklı herhangi iki Sylow 2-alt grubu $V_4$'te kesişir ve böyle bir grup kendi normalleyenidir.
2. $1_G + \Theta_1 - \chi_4$'tür. $r$'nin sınıfında değeri $1 + \varphi + 1 = 2 + \varphi$'dir ve $1 + 1 - \chi_2(r) = 2 + \varphi$'dir. $r^2$'nin sınıfında iki değer de $3 - \varphi$'dir. Öteki bütün sınıflarda ikisi de 0'dır.
3. Derece $|G : L| = 6$'dır. 1, $r$, $r^2$, $(1\ 2)(3\ 4)$ ve $(1\ 2\ 3)$'ün sınıflarındaki değerler 6, 1, 1, 2 ve 0'dır. Demek ki norm $(36 + 12 + 12 + 15 \cdot 4)/60 = 2$'dir. $1_L$'nin normu 1'dir. $1_L$ fonksiyonu $A^\#$ dışında 0 değildir.
:::

::: answer chk:frbg-computing
1. Köşeleri $\mathbb{Z}/5$ ile numaralayın ve $r(x) = x + 1$, $s(x) = -x$ olsun. 0'ın sabitleyeni $H = \{1, s\}$'dir. Öteki yörüngeleri $\{1, 4\}$ ve $\{2, 3\}$'tür ve her birinin $|H|$ noktası vardır. $y = 1$ için $u_y = r$ alın. $rH$ yan kümesi $r$'yi ve $rs$'yi içerir; $rs(x) = 1 - x$, 3'ü sabit bırakır. Demek ki $m = r$'dir. $\langle r \rangle$ grubu geçişlidir, dolayısıyla $N = \langle r \rangle$'dir.
2. Yan küme $N$'nin tam olarak bir elemanını içerir ve bu eleman 1 değildir. $N \setminus \{1\}$'in elemanlarının sabit noktası yoktur, $N$'nin dışındaki bütün elemanların ise bir tane vardır.
3. Mertebe 42: $N = \mathbb{Z}/21$ ile $d = 2$ ve $N = \mathbb{Z}/7$ ile $d = 6$. Mertebe 54: mertebesi 27 olan üç değişmeli gruptan biri ile $d = 2$.
:::

## Alıştırmalar

::: solution exr:frbg-dihedral
Tek sayı olan $n$ için. $R$ dönmelerin grubu ve $s$ bir yansıma olsun. O zaman $x \in R$ için $sxs^{-1} = x^{-1}$'dir. Tek sayı olan $n$ için $R$'de hiçbir $x \ne 1$, $x = x^{-1}$ koşulunu sağlamaz. Demek ki @prop:frbg-descriptions gereğince $D_n$, çekirdeği $R$ olan bir Frobenius grubudur.

Başka tümleyenler var mıdır? @exr:frbg-fitting gereğince her çekirdek, değişmeli olan $R$ normal alt grubunu içerir. Bir çekirdek $D_n$'nin kendisi değildir ve $R$'nin indeksi 2'dir. Demek ki tek çekirdek $R$'dir ve her tümleyenin mertebesi 2'dir. Tümleyenler, $s$ bir yansıma olmak üzere $n$ tane $\langle s \rangle$ grubudur.

$n$ çift sayı ise $r^{n/2}$ dönmesi bütün elemanlarla değişmelidir. @lem:frbg-centralizers gereğince bir Frobenius grubunun bütün elemanlarıyla değişmeli olan bir eleman $N \cap H = 1$'in içindedir. Demek ki $D_n$ bir Frobenius grubu değildir.
:::

::: solution exr:frbg-small-orders
$n = |N|$ ve $d = |H| \ge 2$ olsun. O zaman $d$, $n - 1$'i böler ve $nd \le 21$'dir, dolayısıyla $d \le 4$'tür.

$d = 2$ için $n \le 10$'dur ve $N$, $H$'nin, elemanlarını terslerine götürdüğü, mertebesi tek sayı olan değişmeli bir gruptur. Bu $\mathbb{Z}/3$, $\mathbb{Z}/5$, $\mathbb{Z}/7$, $\mathbb{Z}/9$ ve $(\mathbb{Z}/3)^2$'yi verir.

$d = 3$ için $n \le 7$, dolayısıyla $n = 4$ ya da $n = 7$'dir. $\mathbb{Z}/4$ grubunun mertebesi 3 olan otomorfizması yoktur. $V_4$ ve $\mathbb{Z}/7$ için otomorfizma grubunda mertebesi 3 olan tam olarak bir alt grup vardır. $d = 4$ için $n = 5$'tir ve $\operatorname{Aut}(\mathbb{Z}/5)$ mertebesi 4 olan devirli bir gruptur.

| Mertebe | Grup | $N$ | $H$ |
| --- | --- | --- | --- |
| 6 | $S_3$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ |
| 10 | $D_5$ | $\mathbb{Z}/5$ | $\mathbb{Z}/2$ |
| 12 | $A_4$ | $(\mathbb{Z}/2)^2$ | $\mathbb{Z}/3$ |
| 14 | $D_7$ | $\mathbb{Z}/7$ | $\mathbb{Z}/2$ |
| 18 | $D_9$ | $\mathbb{Z}/9$ | $\mathbb{Z}/2$ |
| 18 | $(\mathbb{Z}/3)^2 \rtimes \mathbb{Z}/2$ | $(\mathbb{Z}/3)^2$ | $\mathbb{Z}/2$ |
| 20 | $\mathbb{F}_5$'in $x \mapsto ax + b$ dönüşümleri | $\mathbb{Z}/5$ | $\mathbb{Z}/4$ |
| 21 | @fig:frbg-partition içindeki grup | $\mathbb{Z}/7$ | $\mathbb{Z}/3$ |

Sekiz grup vardır.
:::

::: solution exr:frbg-count
*Madde 1.* Sabit noktası olmayan elemanlar $N \setminus \{1\}$'in elemanlarıdır, dolayısıyla $|N| - 1$ tane vardır. Birim eleman bütün noktaları sabit bırakır. Öteki $|G| - |N| = |N|(|H| - 1)$ elemanın tam olarak bir sabit noktası vardır.

*Madde 2.* $351 = 27 \cdot 13$'tür. $|H|$ sayısı $|N| - 1$'i böler, dolayısıyla $|H| < |N|$'dir ve $|H|$; 3, 9 ya da 13'tür. $|H| = 3$ için $|N| - 1 = 116$, $|H| = 9$ için $|N| - 1 = 38$'dir. İkisi de dışlanır. Demek ki $|N| = 27$ ve $|H| = 13$'tür. Sabit noktası olmayan 26 eleman ve tam olarak bir sabit noktası olan $27 \cdot 12 = 324$ eleman vardır.

*Madde 3.* $a$, 0'dan farklı 13 kareden biri olmak üzere $\mathbb{F}_{27}$'nin $x \mapsto ax + b$ dönüşümleri.
:::

::: solution exr:frbg-a4
*Alt grup.* $H = \langle (1\ 2\ 3) \rangle$ olsun. Sabit kalan her harf için bir tane olmak üzere dört eşleniği vardır. Farklı iki eşlenik 1'de kesişir.

*Etki.* $A_4$ dört harf üzerinde etki eder. 1'den farklı olan ve bir harfi sabit bırakan bir eleman bir 3-devirdir ve yalnızca bir harfi sabit bırakır.

*Yarı direkt çarpım.* $V_4$ normal alt grubu $H$'nin bir tümleyenidir. Bir 3-devir $V_4 \setminus \{1\}$'in üç elemanını döngüsel olarak permüte eder. Demek ki bunların hiçbiriyle değişmeli değildir.

*İzomorfizma.* $x \mapsto ax + b$ dönüşümleri $\mathbb{F}_4$'ün dört elemanının permütasyonlarıdır. $b \ne 0$ olan $x \mapsto x + b$ dönüşümleri iki ayrık transpozisyonun çarpımlarıdır. $a \ne 1$ olan dönüşümler bir elemanı sabit bırakır ve mertebeleri 3'tür, dolayısıyla 3-devirdirler. Demek ki on iki dönüşümün hepsi çift permütasyondur. $\mathbb{F}_4$'ün elemanlarını 1'den 4'e kadar numaralarsak $A_4$'e bir izomorfizma elde ederiz.
:::

::: solution exr:frbg-center
*Madde 1.* $z \in Z(G)$ olsun. $N$'de bir $n \ne 1$ ve $H$'de bir $h \ne 1$ seçin. @lem:frbg-centralizers gereğince $z$, $C_G(n) \cap C_G(h)$'nin içindedir, dolayısıyla $z \in N \cap H = 1$'dir.

*Madde 2.* $h \ne 1$, $H$'de olsun. $h$ ile eşleme $N$'nin sabit noktasız bir otomorfizmasıdır. @prop:frbg-automorphism önermesinin 1. maddesi gereğince her $x \in N$, $n^{-1}hnh^{-1}$ biçimindedir. Bu bir komütatördür. Demek ki $N \le G'$'dir. O zaman $G'/N$, $G/N$'nin komütatör alt grubudur ve $G/N \cong H$'dir. Böylece $G/G' \cong (G/N)/(G'/N) \cong H/H'$ olur.
:::

::: solution exr:frbg-fitting
$|H| = |G : N|$, $|N| - 1$'i böldüğünden iki sayı aralarında asaldır.

$F$, $G$'nin nilpotent bir normal alt grubu olsun ve $F$'nin $N$ tarafından içerilmediğini varsayın. $F/(F \cap N) \cong FN/N$ grubu aşikâr değildir ve mertebesi $|G : N|$'yi böler. Demek ki $|F|$'nin, $|G : N|$'yi bölen bir $r$ asal böleni vardır. $y \in F$'nin mertebesi $r$ olsun. O zaman $r$, $|N|$'yi bölmediğinden $y \notin N$'dir.

$F \cap N = 1$ ise $F$ ile $N$ birbiriyle değişmelidir, çünkü her $[f, n]$ komütatörü $F \cap N$'nin içindedir. Demek ki $y$, $N$'deki bir $n \ne 1$ ile değişmelidir; bu, @lem:frbg-centralizers lemmasının 1. maddesine aykırıdır. $F \cap N \ne 1$ ise mertebesi bir $s$ asalı olan bir $n \in F \cap N$ seçin. O zaman $s \ne r$'dir. Nilpotent bir grupta mertebeleri farklı asallar olan iki eleman birbiriyle değişmelidir, çünkü farklı Sylow alt gruplarının içindedirler (@thm:solv-finite-nilpotent). Demek ki $y$, $n$ ile değişmelidir ve yine bir çelişki elde ederiz.

Demek ki $F \le N$'dir. @cor:frbg-kernel gereğince $N$'nin kendisi nilpotenttir. Böylece en büyük nilpotent normal alt gruptur.
:::

::: solution exr:frbg-normal-subgroups
$M$'nin $N$ tarafından içerilmediğini varsayın. O zaman $M$, $N$'nin dışında bir eleman içerir ve bu, $H$ tümleyenindeki bir $h \ne 1$ ile eşleniktir. $M$ normal olduğundan $h \in M$'dir. $n \in N$ için $nhn^{-1}$ elemanı $M$'nin içindedir. @lem:frbg-centralizers lemmasının 3. maddesi gereğince bu elemanlar $Nh$ yan kümesini doldurur. Demek ki $Nh \subseteq M$ ve $N = Nh \cdot h^{-1} \subseteq M$'dir.

Örnekte $N \cong \mathbb{Z}/13$'ün yalnızca 1 ve $N$ alt grupları vardır. Demek ki normal alt gruplar 1 ve $N$'yi içeren alt gruplardır. Sonuncular, mertebesi 12 olan devirli $G/N \cong \mathbb{F}_{13}^\times$ grubunun alt gruplarına karşılık gelir. 12'nin her $d$ böleni için bir tane vardır; bu, $a^d = 1$ olan dönüşümlerin grubudur. Demek ki mertebeleri 1, 13, 26, 39, 52, 78 ve 156 olan $1 + 6 = 7$ normal alt grup vardır.
:::

::: solution exr:frbg-characters
*Madde 1.* $h$ ile eşlemenin $n \in N$'nin sınıfını kendisine götürdüğünü varsayın. O zaman bir $m \in N$ için $hnh^{-1} = mnm^{-1}$'dir. Demek ki $m^{-1}h$, $n$ ile değişmelidir ve $N$'nin içinde değildir. @lem:frbg-centralizers lemmasının 1. maddesi gereğince $n = 1$'dir. Demek ki yalnızca $\{1\}$ sınıfı sabit kalır.

$X$, kare bir matris olarak $N$'nin karakter tablosu olsun. Ortogonallik bağıntıları gereğince tersinirdir. $h$ ile eşleme $X$'in satırlarını ve sütunlarını permüte eder. Demek ki $PX = XQ$ olan $P$ ve $Q$ permütasyon matrisleri vardır. O zaman $P = XQX^{-1}$'dir ve $P$ ile $Q$'nun izi aynıdır. Bir permütasyon matrisinin izi, sabit noktalarının sayısıdır. Demek ki $h$'nin sabit bıraktığı indirgenemez karakterlerin sayısı 1'dir. $1_N$ karakteri sabit kalır.

*Madde 2.* Madde 1 gereğince $h \in H$ olan $\lambda^h$ karakterlerinin hepsi farklıdır: $\lambda^h = \lambda^k$ olmasından, $h' = hk^{-1}$ ya da $h' = k^{-1}h$ olmak üzere $\lambda^{h'} = \lambda$, dolayısıyla $h' = 1$ çıkar. @def:indr-induced-character gereğince $\operatorname{Ind}_N^G\lambda$'nın $N$'ye kısıtlaması, $h \in H$ olan bütün $\lambda^h$'lerin toplamıdır. @thm:indr-frobenius-reciprocity şunu verir:
$$
\langle \operatorname{Ind}_N^G\lambda, \operatorname{Ind}_N^G\lambda \rangle_G = \Bigl\langle \lambda, \sum_{h \in H} \lambda^h \Bigr\rangle_N = 1 .
$$
Demek ki karakter indirgenemezdir.

*Madde 3.* $\chi$, $G$'nin bir indirgenemez karakteri ve $\lambda$, onun $N$'ye kısıtlamasının bir indirgenemez bileşeni olsun. $\lambda \ne 1_N$ seçebiliyorsak $\langle \operatorname{Ind}_N^G\lambda, \chi \rangle = \langle \lambda, \operatorname{Res}_N^G\chi \rangle > 0$'dır. İki karakter de indirgenemezdir, dolayısıyla $\chi = \operatorname{Ind}_N^G\lambda$'dır. Değilse kısıtlama $\chi(1)1_N$'dir. O zaman $N$, $\chi$'nin çekirdeğinin içindedir ve $\chi$, $G/N$'nin bir karakteridir.

*Madde 4.* $G/N \cong \mathbb{Z}/3$ bölüm grubunun derecesi 1 olan üç karakteri vardır. $N \cong \mathbb{Z}/7$'nin $1_N$'den farklı altı karakteri, her birinde üç karakter olan iki yörünge oluşturur. Demek ki derecesi 3 olan iki karakter vardır. Karelerin toplamı $3 \cdot 1 + 2 \cdot 9 = 21$'dir.
:::

::: solution exr:frbg-complement-two
$G$, $|H| = 2$ ve $H = \langle t \rangle$ olan bir Frobenius grubu olsun. @prop:frbg-even gereğince $t$, $N$'nin her elemanını tersine götürür ve $N$ değişmelidir. $|H| = 2$ sayısı $|N| - 1$'i böler, dolayısıyla $|N|$ tek sayıdır.

Tersine, $A \ne 1$, mertebesi tek sayı olan değişmeli bir grup olsun. O zaman $a \mapsto a^{-1}$, $A$'nın mertebesi 2 olan bir otomorfizmasıdır. $a = a^{-1}$ ise $a^2 = 1$ ve $a = 1$'dir. Demek ki $A \rtimes \langle t \rangle$, @prop:frbg-descriptions gereğince bir Frobenius grubudur.

@exr:frbg-fitting gereğince $A$ grubunu $G$ belirler. Demek ki mertebesi $225 = 9 \cdot 25$ olan değişmeli grupları saymamız gerekir. Mertebesi 9 olan iki, mertebesi 25 olan iki tane vardır. Demek ki mertebesi 450 olan dört grup vardır.
:::

::: solution exr:frbg-order-three
*Madde 1.* @prop:frbg-automorphism önermesinin 4. maddesi gereğince $x\alpha(x)\alpha^2(x) = 1$'dir. Demek ki $\alpha^2(x) = \alpha(x)^{-1}x^{-1}$'dir. Aynı formül $x$ yerine $x^{-1}$ için $x^{-1}\alpha(x)^{-1}\alpha^2(x)^{-1} = 1$ verir. Demek ki $\alpha^2(x) = x^{-1}\alpha(x)^{-1}$'dir. İkisini karşılaştırınca $\alpha(x)^{-1}x^{-1} = x^{-1}\alpha(x)^{-1}$ elde ederiz. Demek ki $x^{-1}$ ile $\alpha(x)^{-1}$ birbiriyle değişmelidir, $x$ ile $\alpha(x)$ de öyledir.

*Madde 2, indirgeme.* $\gamma_3(G) \ne 1$ olduğunu varsayın. $G$ nilpotent olduğundan $\gamma_4(G) \ne \gamma_3(G)$'dir. $\gamma_4(G)$ grubu karakteristiktir, dolayısıyla @prop:frbg-automorphism önermesinin 3. maddesi gereğince $\alpha$, $G/\gamma_4(G)$'nin sabit noktasız bir otomorfizmasını indükler. Bu aşikâr değildir, dolayısıyla mertebesi 3'tür. $G$'nin yerine $G/\gamma_4(G)$'yi koyarız. Demek ki $\gamma_4(G) = 1$'dir ve $\gamma_3(G) \ne 1$ merkezîdir. @thm:pgrp-lower-central gereğince $[\gamma_2(G), \gamma_2(G)] \le \gamma_4(G) = 1$'dir.

@lem:pgrp-commutator-rules ve @thm:pgrp-lower-central gereğince $b$ ve $t$ dönüşümleri iyi tanımlı ve çift doğrusaldır. Ayrıca $\alpha$ bir otomorfizma olduğundan $b(ax, ay) = ab(x, y)$ ve $t(aw, az) = at(w, z)$'dir.

*Madde 2, $b$ dönüşümü.* Madde 1 gereğince bütün $x \in A_1$ için $b(x, ax) = 0$'dır. $x$ yerine $x + y$ koyun. O zaman $b(x, ay) + b(y, ax) = 0$, dolayısıyla $b(x, ay) = -b(y, ax) = b(ax, y)$'dir. Bu kuralı ve $a^3 = 1$'i kullanın:
$$
a^2b(x, y) = b(a^2x, a^2y) = b(a^4x, y) = b(ax, y) .
$$

*Madde 2, $t$ dönüşümü.* $w \in \gamma_2(G)$ ve $z \in G$ olsun ve $w' = \alpha(w)$, $z' = \alpha(z)$ yazın. Madde 1 gereğince $[wz, w'z'] = 1$'dir. Bunu @lem:pgrp-commutator-rules ile açarız. $\gamma_3(G)$'deki komütatörler merkezîdir, $[w, w'] = 1$ ve $[z, z'] = 1$'dir. Demek ki şu geçerlidir:
$$
1 = [wz, w'z'] = [z, w'z'] \cdot [w, w'z'] = [z, w'] \cdot [w, z'] .
$$
Toplamsal yazılışla $t(w, az) = t(aw, z)$'dir. $b$ için olduğu gibi, iki tarafın da $a^2t(w, z)$ olduğu çıkar.

*Madde 3.* $T(ax, y, z) = t(a^2b(x, y), z)$'dir. $t$ için olan kuralı iki kez kullanmak $a^4T(x, y, z) = aT(x, y, z)$ verir. Aynı biçimde $T(x, ay, z) = aT(x, y, z)$'dir. Ayrıca $T(x, y, az) = a^2T(x, y, z)$'dir.

Hall-Witt özdeşliğinde her çarpan $\gamma_3(G)$'nin bir elemanının bir eşleniğidir, dolayısıyla eşlemenin etkisi yoktur. Toplamsal yazılışla üç çarpan $-T(z, x, y)$, $-T(y, z, x)$ ve $-T(x, y, z)$'dir. Buradan şu çıkar:
$$
T(x, y, z) + T(y, z, x) + T(z, x, y) = 0 .
$$
$x$ yerine $ax$ koyun. $x$ değişkeni birinci, üçüncü ve ikinci yerdedir, dolayısıyla şu geçerlidir:
$$
aT(x, y, z) + a^2T(y, z, x) + aT(z, x, y) = 0 .
$$
Önceki denklemin $a$ katını çıkarın. Bu, $(a^2 - a)T(y, z, x) = 0$ verir, dolayısıyla $v = aT(y, z, x)$ elemanı $av = v$ koşulunu sağlar. $\alpha$, $\gamma_3(G) = A_3$ üzerinde sabit noktasız olduğundan $v = 0$ ve $T(y, z, x) = 0$ elde ederiz. Ama $\gamma_3(G)$'yi $T$'nin değerleri üretir. Demek ki $\gamma_3(G) = 1$'dir; bu bir çelişkidir.
:::

::: solution exr:frbg-sl23
*Madde 1.* $S^2 = U^2 = -1$ ve $SU = \begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix} = -US$'dir. Demek ki $\pm 1, \pm S, \pm U, \pm SU$ bir kuaterniyon grubu oluşturur. $T$'nin izi $4 = -1$, determinantı $3 - 2 = 1$'dir. Demek ki $T^2 + T + 1 = 0$ ve $T^3 = 1$'dir. Bir hesap $TST^{-1} = U$, $TUT^{-1} = SU$ ve $T(SU)T^{-1} = S$ verir. Demek ki $T$ ile eşleme $Q$'yu kendisine götürür.

*Madde 2.* $K = Q \rtimes \langle T \rangle$ grubunun mertebesi 24'tür. Mertebesi yine 24 olan $\mathrm{SL}_2(3)$'te $Q_1$ Sylow 2-alt grubu ve $t$ mertebesi 3 olan bir eleman olsun. Verilen olgu gereğince $Q_1$ normaldir ve bir kuaterniyon grubudur. $t$, $Q_1$'in elemanlarıyla değişmeli olsaydı $\mathrm{SL}_2(3)$'ün bir normal alt grubunu üretirdi. Ama $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ farklı Sylow 3-alt grupları üretir, dolayısıyla bunların hiçbiri normal değildir. Demek ki $t$, $Q_1$'in mertebesi 4 olan üç alt grubunu, hiçbiri sabit kalmayacak biçimde permüte eder: birini sabit bıraksaydı üçünü de sabit bırakır ve $Q_1$'in elemanlarıyla değişmeli olurdu.

$x \in Q_1$'in mertebesi 4 olsun ve $y = txt^{-1}$ alın. O zaman $tyt^{-1} = \pm xy$'dir. İşaret $-1$ ise $x$ yerine $-x$ alın; burada $-1$, mertebesi 2 olan elemandır. O zaman $y$, $-y$ olur ve $t(-y)t^{-1} = xy = (-x)(-y)$'dir. Demek ki $tyt^{-1} = xy$ olduğunu varsayabiliriz. Şimdi $S \mapsto x$, $U \mapsto y$ ve $T \mapsto t$ bir $K \cong \mathrm{SL}_2(3)$ izomorfizması tanımlar.

*Madde 3.* Üç determinant da 1 olduğundan $K \le \mathrm{SL}_2(5)$'tir. 24 mertebesi 5 ile aralarında asaldır. @ex:frbg-sl25 örneğinin birinci bölümü gereğince $\mathbb{F}_5^2 \rtimes K$, mertebesi $25 \cdot 24 = 600$ olan bir Frobenius grubudur. $K$'nin sıfırdan farklı 24 vektör üzerindeki yörüngelerinin 24 elemanı vardır, dolayısıyla bir tek yörünge vardır. Demek ki grup 25 vektör üzerinde 2 kat geçişlidir. Mertebesi $25 \cdot 24$'tür, dolayısıyla kesin 2 kat geçişlidir (@lem:prim-one-point-more).

Hayır. Bu yakın cismin çarpımsal grubu $K$'ye izomorftur. @ex:frbg-dickson örneğindeki, $q = 5$ olan yakın cisim başkadır. $\mathbb{F}_{25}$'teki sıfırdan farklı kareler $\circ$ altında mertebesi 12 olan devirli bir grup oluşturur ve $K$'nin mertebesi 12 olan hiçbir elemanı yoktur. Gerçekten de böyle bir elemanın karesinin mertebesi 6, dördüncü kuvvetinin mertebesi 3 olur ve bu kuvvet, mertebesi 4 olan bir elemanla değişmeli olurdu. Ama $K$'nin mertebesi 3 olan bir elemanı, mertebesi 4 olan alt grupları hiçbirini sabit bırakmadan permüte eder.
:::

::: solution exr:frbg-prime-near-field
$(K, +)$ grubunun mertebesi asaldır, dolayısıyla onu $1 \ne 0$ üretir. $c \in K$ için $x \mapsto x \circ c$ dönüşümü toplamsaldır. $x = 1 + \dots + 1$ toplamında $m$ terim olsun. O zaman $x \circ c = c + \dots + c$ toplamında $m$ terim vardır. $c$, $k$ tane 1 teriminin toplamı olsun. O zaman $x \circ c$, $mk$ tane 1 teriminin toplamıdır. Demek ki $m \mapsto 1 + \dots + 1$, iki işlem için de bir $\mathbb{F}_p \to K$ izomorfizması tanımlar.
:::

::: solution exr:frbg-sharply-three
*Madde 1.* $(y_1, y_2)$ ve $(z_1, z_2)$, $X \setminus \{x\}$'in farklı noktalarından oluşan ikililer olsun. $gx = x$, $gy_1 = z_1$ ve $gy_2 = z_2$ olan tam olarak bir $g \in G$ vardır. Bu eleman $x$'in sabitleyeninin içindedir.

*Madde 2.* Madde 1 ve @thm:frbg-sharply gereğince $|X| - 1$ bir asalın kuvvetidir. ($|X| = 3$ için 2'dir.) $|X| - 1 = q$ bir asalın kuvveti ise @prop:prim-pgl2 gereğince $\mathrm{PGL}_2(q)$, $q + 1$ nokta üzerinde kesin 3 kat geçişlidir. Demek ki büyüklükler $q \in \{2, 3, 4, 5, 7, 8, 9, 11\}$ olanlardır, yani 3, 4, 5, 6, 8, 9, 10 ve 12'dir.
:::

::: solution exr:frbg-conjugate-complements
$N_i$, $H_i$'ye ait çekirdek olsun. @exr:frbg-fitting gereğince $N_1$ de $N_2$ de $G$'nin en büyük nilpotent normal alt grubudur. Demek ki $N_1 = N_2 = N$'dir. $H_1$ de $H_2$ de $N$'nin $G$'deki tümleyenidir. $|N|$ ve $|G : N|$ mertebeleri aralarında asaldır. $N$ grubu @cor:frbg-kernel gereğince nilpotenttir, dolayısıyla çözülebilirdir. @thm:schz-conjugacy gereğince bir $n \in N$ için $H_2 = nH_1n^{-1}$'dir.
:::

::: solution exr:frbg-partitions
*Madde 1.* $G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun. $N$ ve $gHg^{-1}$ alt grupları 1 değildir. Çekirdeğin tanımı gereğince $N$'nin dışındaki her eleman $H$'nin bir eşleniğinin içindedir ve $N \cap gHg^{-1} = 1$'dir. $H$'nin farklı iki eşleniği 1'de kesişir.

*Madde 2.* Bir 4-devrin ürettiği üç devirli grubu, mertebesi 3 olan dört grubu ve bir transpozisyonun ürettiği altı grubu alın. İki ayrık transpozisyonun her çarpımı, örneğin $(1\ 3)(2\ 4) = (1\ 2\ 3\ 4)^2$, bir 4-devrin karesidir ve mertebesi 4 olan devirli grupların yalnızca birinin içindedir. Alt gruplar 1'den farklı $3 \cdot 3 + 4 \cdot 2 + 6 \cdot 1 = 23$ farklı eleman içerir. Demek ki mertebeleri 4, 3 ve 2 olan bir bölüntü oluştururlar.

*Madde 3.* $x$ ve $y$, bölüntünün farklı $U_1$ ve $U_2$ alt gruplarının içinde olan, 1'den farklı elemanlar olsun. $m$, $x$'in mertebesi olsun. O zaman $xy$, ne $U_1$'in ne de $U_2$'nin içindedir, dolayısıyla üçüncü bir $U_3$ alt grubunun içindedir. $U$ değişmeli olduğundan $(xy)^m = x^my^m = y^m$'dir. Bu eleman $U_3 \cap U_2 = 1$'in içindedir. Demek ki $y^m = 1$'dir ve $y$'nin mertebesi $x$'in mertebesini böler. Simetri gereği iki mertebe eşittir.

Aynı alt grubun $x, x' \ne 1$ elemanlarının mertebesi, bir başkasının bir $y \ne 1$ elemanınınkiyle aynıdır. Demek ki 1'den farklı bütün elemanların mertebesi aynıdır. 1'den farklı her elemanın mertebesi asal olan bir kuvveti vardır, dolayısıyla bu mertebe bir $p$ asalıdır.
:::

::: solution exr:frbg-self-centralizing
$L = N_G(A)$ olsun. $C_G(A) = A$ olduğundan $L/A$ grubu $A$ üzerinde sadık olarak etki eder. Mertebesi 2'dir ve $\operatorname{Aut}(A)$, mertebesi 4 olan devirli bir gruptur. Demek ki mertebesi 2 olan elemanı, $A$'nın elemanlarını terslerine götürür ve $L \cong D_5$'tir. $A$ grubunun mertebesi asaldır, dolayısıyla bir TI alt grubudur. $L$ üzerinde $\alpha = \chi_1 - \chi_2$ ve $\beta = 1_L + \lambda - \chi_1$'i kullanıyoruz. İkisi de $A^\#$ dışında 0'dır.

*Madde 1.* @prop:frbg-exceptional gereğince, dereceleri aynı $f$ sayısı olan farklı iki indirgenemez karakter için $\operatorname{Ind}\alpha = \Theta_1 - \Theta_2$'dir. Karşılıklılık gereğince $\langle \operatorname{Ind}\alpha, 1_G \rangle = \langle \alpha, 1_L \rangle = 0$'dır, dolayısıyla bunların hiçbiri $1_G$ değildir. $f$ derecesi 1 değildir, çünkü $G$ basittir ve değişmeli değildir, bu yüzden derecesi 1 olan tek karakteri $1_G$'dir.

@thm:frbg-isometry gereğince $\operatorname{Ind}\beta$'nın normu 3'tür ve $\langle \operatorname{Ind}\alpha, \operatorname{Ind}\beta \rangle = \langle \alpha, \beta \rangle = -1$'dir. Ayrıca $\langle \operatorname{Ind}\beta, 1_G \rangle = \langle \beta, 1_L \rangle = 1$'dir. Demek ki $\operatorname{Ind}\beta$, $1_G$ ile işaretli başka iki indirgenemez karakterin toplamıdır. $u$ ve $v$, $\Theta_1$'in ve $\Theta_2$'nin bundaki katsayıları olsun. Bunlar $0$, $1$ ya da $-1$'dir ve $u - v = -1$'dir. Demek ki $(u, v) = (0, 1)$ ya da $(u, v) = (-1, 0)$'dır. Buradan
$$
\operatorname{Ind}\beta = 1_G + \Theta_2 + \delta\Psi \quad \text{ya da} \quad \operatorname{Ind}\beta = 1_G - \Theta_1 + \delta\Psi
$$
çıkar; burada $\delta = \pm 1$'dir ve $\Psi$, $1_G$, $\Theta_1$ ve $\Theta_2$'den farklı bir indirgenemez karakterdir. 1'deki değer 0'dır. Birinci durumda $1 + f + \delta\Psi(1) = 0$, dolayısıyla $\delta = -1$ ve $\Psi(1) = f + 1$'dir. İkinci durumda $\delta\Psi(1) = f - 1 > 0$, dolayısıyla $\delta = 1$ ve $\Psi(1) = f - 1$'dir.

*Madde 2.* $\Phi$, $G$'nin bir indirgenemez karakteri olsun ve onun $L$'ye kısıtlamasını ele alın. $m_1$ ve $m_2$, $\chi_1$'in ve $\chi_2$'nin katlılıkları, $k$ de $1_L$'nin ve $\lambda$'nın katlılıklarının toplamı olsun. Karşılıklılık gereğince şu geçerlidir:
$$
\langle \Phi, \operatorname{Ind}\alpha \rangle = m_1 - m_2, \qquad \langle \Phi, \operatorname{Ind}\beta \rangle = k - m_1 .
$$
$\Phi$ dört karakterden biri değilse iki sayı da 0'dır. Demek ki $m_1 = m_2 = k$ ve $\Phi(1) = 2m_1 + 2m_2 + k = 5k$'dir.

*Madde 3.* $\Phi = \Psi$ için $m_1 = m_2$ ve $k = m_1 + \delta$'dır. Demek ki $\Psi(1) = 5m_1 + \delta$'dır. Birinci durumda $f = \Psi(1) - 1 = 5m_1 - 2$'dir ve bu, 5 modülünde 3'tür. İkinci durumda $f = \Psi(1) + 1 = 5m_1 + 2$'dir.

$A_5$ için $f = 3$ ve $\Psi(1) = 4$'tür, geriye kalan derece 5'tir.
:::

::: solution exr:frbg-dickson-tables
Program `examples/A15/frobenius` içindedir. `Dickson(p)` fonksiyonu tabloyu $p^2$ elemanlı cisimden kurar, `Check` ise bütün kuralları bütün üçlülerde test eder. Her mertebeden eleman sayısı şöyledir.

| Mertebe | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $q = 5$ | 1 | 1 | 2 | 2 | 2 | 12 | 4 | 0 |
| $q = 7$ | 1 | 1 | 2 | 10 | 2 | 4 | 20 | 8 |
| @exr:frbg-sl23 alıştırmasındaki $K$ | 1 | 1 | 8 | 6 | 8 | 0 | 0 | 0 |

Soldan dağılma özelliği, $q = 5$ ise 15625 üçlünün 8640'ında, $q = 7$ ise 117649 üçlünün 72576'sında geçerli değildir. 4'teki $c$ elemanları $\mathbb{F}_q$ asal cisminin elemanlarıdır. $c^q = c$ olduğundan onlar için bütün $x$'lerde $c \circ x = cx$'tir. Program başkalarının olmadığını gösterir.
:::

::: solution exr:frbg-lean-inverts
```lean
import Mathlib.GroupTheory.FixedPointFree

variable {G : Type*} [Group G] [Finite G] (φ : G →* G)

theorem inverts (h1 : ∀ g, φ g = g → g = 1) (h2 : ∀ g, φ (φ g) = g) (g : G) :
    φ g = g⁻¹ := by
  -- write g as x / φ x
  obtain ⟨x, hx⟩ := MonoidHom.FixedPointFree.commutatorMap_surjective (φ := φ) h1 g
  rw [MonoidHom.commutatorMap_apply] at hx
  rw [← hx, map_div, h2, inv_div]

theorem commutes (h1 : ∀ g, φ g = g → g = 1) (h2 : ∀ g, φ (φ g) = g) (a b : G) :
    a * b = b * a := by
  -- compare the images of a⁻¹ and b⁻¹
  have h := map_mul φ a⁻¹ b⁻¹
  rw [inverts φ h1 h2, inverts φ h1 h2, inverts φ h1 h2] at h
  rw [mul_inv_rev, inv_inv, inv_inv] at h
  exact h.symm
```

Birinci teorem $x \mapsto x\varphi(x)^{-1}$ birebir örten dönüşümünü kullanır. $g = x\varphi(x)^{-1}$ ise $\varphi(g) = \varphi(x)x^{-1} = g^{-1}$'dir.
:::
