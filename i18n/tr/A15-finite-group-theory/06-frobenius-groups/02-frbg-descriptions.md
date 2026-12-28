---
title: "Bir Frobenius grubunun üç betimlemesi"
source: content/A15-finite-group-theory/06-frobenius-groups/02-frbg-descriptions.md
source_hash: "da545813"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A8 bir [[frobenius-group|Frobenius grubunu]] alt gruplarıyla tanımlar (@def:bpq-frobenius-group). Bu, $1 \ne H \ne G$ ve bütün $g \in G \setminus H$ için $H \cap gHg^{-1} = 1$ olan bir $H$ alt grubu bulunan sonlu bir $G$ grubudur. Böyle bir $H$ bir [[frobenius-complement|Frobenius tümleyenidir]]. $N$ [[frobenius-kernel|Frobenius çekirdeği]], 1'den ve $G$'nin, $H$'nin hiçbir eşleniğinin içinde olmayan elemanlarından oluşur. Bu bölümde çekirdeğin adı her zaman $N$'dir.

Aynı gruplar iki başka yolla daha görülebilir: permütasyon grupları olarak ve yarı direkt çarpımlar olarak.

## Önerme

::: proposition prop:frbg-descriptions (Alt grup, etki, yarı direkt çarpım) {lean="none: Frobenius groups are not in Mathlib"}
$H$, sonlu bir $G$ grubunun $1 \ne H \ne G$ olan bir alt grubu olsun. Aşağıdakiler denktir.

1. $G$, tümleyeni $H$ olan bir Frobenius grubudur.
2. $G$ bir $X$ kümesi üzerinde, $H$ bir noktanın sabitleyeni olacak biçimde geçişli olarak etki eder ve iki ya da daha fazla noktayı yalnızca birim eleman sabit bırakır.
3. $G$'nin, $G = NH$ ve $N \cap H = 1$ olan ve $h \ne 1$ ile $n \ne 1$ olan bütün $h \in H$ ve $n \in N$ için $hnh^{-1} \ne n$ koşulunu sağlayan bir $N$ normal alt grubu vardır.

3'teki $N$ alt grubu Frobenius çekirdeğidir. 2'de çekirdek, 1'den ve sabit noktası olmayan elemanlardan oluşur.
:::

::: proof
*1'den 2'ye.* $X = G/H$ yan kümelerin kümesi olsun; $H$, $H$ noktasının sabitleyenidir. $xH$'nin sabitleyeni $xHx^{-1}$'dir. Farklı iki $xH$ ve $yH$ noktası için $g = x^{-1}y$ elemanı $H$'nin içinde değildir. Demek ki iki noktayı da sabit bırakan elemanlar $xHx^{-1} \cap yHy^{-1} = x(H \cap gHg^{-1})x^{-1} = 1$ grubunu oluşturur.

*2'den 1'e.* $H$, $x$'in sabitleyeni ve $g \notin H$ olsun. O zaman $gx \ne x$'tir ve $gHg^{-1}$, $gx$'in sabitleyenidir. $H \cap gHg^{-1}$'in bir elemanı $x$ ve $gx$ noktalarının ikisini de sabit bırakır, dolayısıyla 1'dir.

*1'den 3'e.* $N$ Frobenius çekirdeği olsun. @thm:bpq-frobenius-kernel gereğince $G = NH$ ve $N \cap H = 1$ olan bir normal alt gruptur. $n \in N$ ve $n \ne 1$ olmak üzere $hnh^{-1} = n$ olsun. O zaman $h = nhn^{-1}$, $H \cap nHn^{-1}$'in içindedir. $n \notin H$ olduğundan bu grup aşikârdır ve $h = 1$'dir.

*3'ten 1'e.* $g \in G \setminus H$ olsun. $n \in N$ ve $h \in H$ ile $g = nh$ yazın. O zaman $n \ne 1$ ve $gHg^{-1} = nHn^{-1}$'dir. $k$, $H \cap nHn^{-1}$'in bir elemanı olsun, diyelim $k' \in H$ ile $k = nk'n^{-1}$. $N$ modülünde $k = k'$'dür ve $N \cap H = 1$'dir. Demek ki $k = k'$'dür ve $k$, $n$ ile değişmelidir. 3 gereğince bu, $k = 1$ verir.

*Çekirdek.* $N$, 3'teki gibi olsun. $g \in G$ için $N \cap gHg^{-1} = g(N \cap H)g^{-1} = 1$'dir. Demek ki $N$, Frobenius çekirdeğinin içindedir. $G = NH$ ve A8, Kısım 7.6'daki sayım gereğince iki kümenin de $|G : H|$ elemanı vardır. Demek ki eşittirler. 2'de $H$'nin eşlenikleri nokta sabitleyenleridir (@lem:prim-transitive). Bir eleman, ancak ve ancak sabit noktası yoksa hiçbir nokta sabitleyeninin içinde değildir.
:::

Yalnızca 1'den 3'e geçen adım zordur ve karakterleri kullanır. Bir grup yarı direkt çarpım olarak verilmişse çekirdeği görürüz ve hiçbir teorem gerekmez. Üçüncü betimleme Frobenius gruplarının nasıl kurulacağını da söyler. Bir $N$ grubu ve $N$'nin otomorfizmalarından oluşan, $H$'deki her $h \ne 1$, $N$'nin yalnızca 1 elemanını sabit bırakacak biçimde bir $H \ne 1$ grubu alın. O zaman $N \ne 1$ ise $N \rtimes H$ bir Frobenius grubudur (@def:sdp-semidirect).

@fig:frbg-partition birinci betimlemeyi gösterir. Grup; $\{1\}$, $N \setminus \{1\}$ kümesi ve $gHg^{-1} \setminus \{1\}$ kümelerinin ayrık birleşimidir.

::: figure fig:frbg-partition {fig=a15-frbg-partition width=0.9}
$\mathbb{F}_7$'nin, $a \in \{1, 2, 4\}$ olan 21 $x \mapsto ax + b$ dönüşümünün grubu. En üst satırdaki yedi öteleme $N$ çekirdeğini oluşturur. Aşağıdaki her sütun, $x$ noktasını sabit bırakan, 1'den farklı iki dönüşümü içerir. Bunlar birim elemanla birlikte $H$'nin bir eşleniğini oluşturur.
:::

::: example ex:frbg-affine (Mertebe 20 ve 21)
$q$ bir asalın kuvveti ve $A \ne 1$, $\mathbb{F}_q^\times$'in bir alt grubu olsun. $a \in A$ olan $x \mapsto ax + b$ dönüşümleri, mertebesi $q|A|$ olan bir Frobenius grubu oluşturur. Çekirdeği ötelemelerin grubudur ve $H = \{x \mapsto ax\}$ devirlidir (@prop:fab-field-cyclic). Gerçekten de $a \ne 1$ iken $ax = x$, $x = 0$ verir.

1. $q = 5$ ve $|A| = 4$ için mertebe 20'dir. 1'den farklı 4 öteleme ve bir sabit noktası olan $5 \cdot 3 = 15$ dönüşüm vardır.
2. $q = 7$ ve $A = \{1, 2, 4\}$ için mertebe 21'dir. 1'den farklı 6 öteleme ve bir sabit noktası olan $7 \cdot 2 = 14$ dönüşüm vardır.
3. $q = 9$ ve $|A| = 8$ için Kısım 6.1'in $G_1$ grubunu elde ederiz.
:::

::: example ex:frbg-plane (Bir grup iki yolla etki eder)
$V = \mathbb{F}_7^2$ olsun ve $h$, mertebesi 3 olan bir köşegen matris olsun. 2 sayısının 7 modülünde mertebesi 3'tür.

1. $h = \operatorname{diag}(2, 4)$ olsun. $h$'nin ve $h^2$'nin özdeğerleri 1'den farklıdır. Demek ki $V \rtimes \langle h \rangle$, mertebesi $49 \cdot 3 = 147$ olan bir Frobenius grubudur.
2. $h = \operatorname{diag}(2, 1)$ olsun. O zaman $h$ yedi $(0, t)$ vektörünü sabit bırakır. $V \rtimes \langle h \rangle$ grubunun mertebesi yine 147'dir, ama bu bir Frobenius grubu değildir. Mertebesi 21 olan bir grup ile mertebesi 7 olan bir grubun çarpımıdır. Demek ki mertebesi 7 olan bir merkezi vardır. Aşağıdaki @lem:frbg-centralizers gereğince bir Frobenius grubunun merkezi 1'dir.

$H$'nin $N$ üzerinde sadık olarak etki etmesi yetmez. Her bir $h \ne 1$ elemanının sabit noktasız etki etmesi gerekir.
:::

## Mertebeler ve merkezleyenler

A8'de $|H|$'nin $|N| - 1$'i böldüğünü gördük (@exr:bpq-frobenius-count). Bunun nedeni, $H$'nin $N \setminus \{1\}$ üzerinde eşlemeyle, sabitleyenleri aşikâr olarak etki etmesidir; dolayısıyla bütün yörüngelerin $|H|$ elemanı vardır. Özel olarak $|H|$ ile $|N|$ aralarında asaldır.

::: lemma lem:frbg-centralizers (Merkezleyenler ve yan kümeler) {lean="none: Frobenius groups are not in Mathlib"}
$G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun.

1. $n \ne 1$ olan her $n \in N$ için $C_G(n) \le N$'dir.
2. $h \ne 1$ olan her $h \in H$ için $C_G(h) \le H$'dir.
3. $h \in H$ ve $h \ne 1$ ise $Nh$ yan kümesi, $n \in N$ olmak üzere $nhn^{-1}$ elemanlarından oluşur ve bu elemanların hepsi farklıdır.
:::

::: proof
*Madde 1.* $g$, $n$ ile değişmeli olsun ve $g \notin N$ olduğunu varsayın. O zaman $x \in G$, $h \in H$ ve $h \ne 1$ ile $g = xhx^{-1}$'dir. Demek ki $h$, $N$'nin 1'den farklı bir elemanı olan $x^{-1}nx$ ile değişmelidir. Bu, @prop:frbg-descriptions önermesinin 3. maddesiyle çelişir.

*Madde 2.* $g$, $h$ ile değişmeli olsun. O zaman $h = ghg^{-1}$, $H \cap gHg^{-1}$'in içindedir. Bu grup aşikâr değildir, dolayısıyla $g \in H$'dir.

*Madde 3.* $nhn^{-1} = n(hn^{-1}h^{-1})h$ elemanı $Nh$'nin içindedir. $m, n \in N$ için $nhn^{-1} = mhm^{-1}$ ise $m^{-1}n$, $h$ ile değişmelidir. Demek ki $m^{-1}n = 1$'dir. Böylece $|N|$ elemanlı bir yan kümede $|N|$ farklı eleman buluruz.
:::

## Alt gruplar ve bölüm grupları

Bir Frobenius grubunun, çekirdeğinin bir parçasına göre bölüm grubu yine bir Frobenius grubudur. Bir alt grup için yalnızca üç olanak vardır.

::: proposition prop:frbg-sections (Alt gruplar ve bölüm grupları) {lean="none: Frobenius groups are not in Mathlib"}
$G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun.

1. $M \ne N$, $G$'nin $N$'nin içinde olan bir normal alt grubu olsun. O zaman $G/M$, çekirdeği $N/M$ ve tümleyeni $HM/M \cong H$ olan bir Frobenius grubudur.
2. $U \le G$ ve $M = U \cap N$ olsun. O zaman $U \le N$'dir ya da $U$, $H$'nin bir eşleniğinin içindedir ya da $U$, çekirdeği $M$ ve tümleyeni, bir $g \in G$ için, $U \cap gHg^{-1}$ olan bir Frobenius grubudur.
:::

::: proof
*Madde 1.* $G/M$ için üçüncü betimlemeyi doğrulayalım. $G/M = (N/M)(HM/M)$'dir. $N \cap HM$'nin bir elemanı $h \in N \cap H = 1$ ile $hm$ biçimindedir, dolayısıyla $M$'nin içindedir. Demek ki iki alt grup 1'de kesişir ve $H \cap M = 1$ olduğundan $HM/M \cong H$'dir.

$H$'deki bir $h \ne 1$'in, $N/M$'deki bir $nM \ne M$ ile değişmeli olduğunu varsayın. O zaman $h$'nin bütün kuvvetleri de öyledir. Demek ki $h$'nin mertebesinin bir $r$ asalı olduğunu varsayabiliriz. $h$ ile eşleme $nM$ yan kümesini kendisine götürür. $nM$'nin hiçbir elemanını sabit bırakmaz, çünkü 1, $nM$'nin içinde değildir. Demek ki $\langle h \rangle$'nin $nM$ üzerindeki yörüngelerinin hepsinin $r$ elemanı vardır ve $r$, $|nM| = |M|$'yi böler. Ama $r$, $|H|$'yi, $|M|$ de $|N|$'yi böler. Bu, $|H|$ ile $|N|$'nin aralarında asal olmasıyla çelişir.

*Madde 2.* $U$'nun $N$ tarafından içerilmediğini varsayın ve $X = G/H$ olsun. $U \setminus M$'nin elemanlarını sayalım. Bunların her birinin $X$ üzerinde tam olarak bir sabit noktası vardır, $M \setminus \{1\}$'in elemanlarının ise hiç yoktur. Demek ki $|U| - |M|$, $|U_x| - 1$'in bütün $x \in X$ üzerinden toplamıdır. $O$, $U$'nun $X$ üzerindeki bir yörüngesi ve $e_O$, $x \in O$ noktaları için $U_x$'in mertebesi olsun. O zaman @thm:act-orbit-stabilizer gereğince $|O| = |U|/e_O$'dur. $e = |U : M|$ alın ve $|U|$'ya bölün. Bu şunu verir:
$$
1 - \frac{1}{e} = \sum_{O} \Bigl(1 - \frac{1}{e_O}\Bigr) .
$$ {#eq:frbg-orbit-count}
$e_O = 1$ olan yörüngelerin katkısı 0'dır, öteki yörüngelerin her birinin katkısı en az $\frac12$'dir. Sol taraf 1'den küçüktür ve $U \ne M$ olduğundan 0 değildir. Demek ki tam olarak bir yörünge için $e_O > 1$'dir ve bu yörünge için $e_O = e$'dir.

Bu yörüngede bir $x$ noktası alın. O zaman $U_x \cap M = 1$ ve $|U_x||M| = e|M| = |U|$'dur, dolayısıyla $U = MU_x$'tir. $U_x$ grubu $U \cap gHg^{-1}$'dir; burada $gHg^{-1}$, $x$'in sabitleyenidir. $M = 1$ ise $U = U_x$, $gHg^{-1}$'in içindedir. $M \ne 1$ ise $M$ ve $U_x$ üçüncü betimlemeyi sağlar, çünkü $gHg^{-1}$'in 1'den farklı bir elemanı $N$'nin 1'den farklı hiçbir elemanıyla değişmeli değildir.
:::

::: check chk:frbg-descriptions
1. Şu gruplardan hangileri Frobenius grubudur: $D_6$; $\mathbb{F}_7$'nin bütün $x \mapsto ax + b$ dönüşümlerinin grubu; $\mathbb{Z}/3$ ile mertebesi 20 olan bir Frobenius grubunun çarpımı?
2. Bir Frobenius grubunun mertebesi 56'dır. $|N|$'yi ve $|H|$'yi bulun.
3. Mertebesi 39 olan bir Frobenius grubunun mertebesi 3 olan kaç elemanı vardır?
:::
