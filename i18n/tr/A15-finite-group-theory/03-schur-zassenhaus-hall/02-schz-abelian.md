---
title: Değişmeli bir normal alt grup üzerinde ortalama
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/02-schz-abelian.md
source_hash: "89ac4bcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$, $G$'nin normal bir alt grubu olsun ve $N$'nin her yan kümesinden bir eleman seçin. Seçilen iki elemanın çarpımı doğru yan kümededir, ama genellikle oradaki seçilmiş eleman değildir. Seçim, seçilen elemanlar bir alt grup oluşturacak biçimde yapılabilir mi? Bu, $N$'nin bir tümleyeni olup olmadığı sorusudur. $N$ değişmeliyse kötü bir seçimin hataları $N$'nin bir elemanında toplanabilir. Yan kümelerin sayısına bölebiliyorsak hataları düzeltebiliriz.

## İki transversalin farkı

$N$, $G$'nin değişmeli bir normal alt grubu ve $m = |G : N|$ olsun. $N$'nin bir *transversal*i, $G$'nin, $N$'nin her yan kümesinde tam olarak bir elemanı bulunan bir alt kümesidir. $N$ normal olduğundan sol yan kümelerle sağ yan kümeler aynıdır. $S$ ve $T$ transversalleri için şöyle tanımlayın:
$$
d(S, T) = \prod st^{-1} ,
$$ {#eq:schz-difference}
burada çarpım, $sN = tN$ olan $m$ tane $s \in S$, $t \in T$ ikilisi üzerinden alınır. Her çarpan $N$'dedir. $N$ değişmeli olduğundan çarpanların sırası önemli değildir.

$T$ bir transversal ve $g \in G$ ise $gT$ ve $Tg$ de birer transversaldir. $d$ fonksiyonu, $S$, $T$, $U$ transversalleri, $g \in G$ ve $n \in N$ için üç kurala uyar:
$$
d(S, T)\,d(T, U) = d(S, U), \qquad d(gS, gT) = g\,d(S, T)\,g^{-1}, \qquad d(nS, T) = n^m\,d(S, T) .
$$ {#eq:schz-difference-rules}
Birincisi, $(st^{-1})(tu^{-1}) = su^{-1}$ olduğundan geçerlidir. İkincisi için: $gS$ ile $gT$'nin ikilileri $(gs, gt)$ ikilileridir ve $gs(gt)^{-1} = g(st^{-1})g^{-1}$ olur. Üçüncüsü için: $m$ tane $st^{-1}$ çarpanının her biri $nst^{-1}$ olur.

::: theorem thm:schz-abelian (Mertebesi indeksiyle aralarında asal olan değişmeli bir normal alt grup) {lean="none: Mathlib has the first statement as Subgroup.exists_right_complement'_of_coprime, for every normal subgroup, and not the second one"}
$N$, sonlu bir $G$ grubunun değişmeli bir normal alt grubu olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. O zaman $N$'nin $G$'de bir tümleyeni vardır. $H$ ve $K$, $N$'nin tümleyenleri ise bir $n \in N$ için $K = nHn^{-1}$ olur.
:::

::: proof
Plan, bir $T$ transversali sabitlemek ve onu 1 farkıyla taşıyan $g$ elemanlarını almaktır.

$m = |G : N|$ ile $|N|$ aralarında asal olduğundan $n \mapsto n^m$ dönüşümü, değişmeli $N$ grubundan kendisine birebir örten bir dönüşümdür. Çünkü $n^m = 1$ ise $n$'nin mertebesi $m$'yi ve $|N|$'yi böler, dolayısıyla $n = 1$ olur; dönüşüm de bir homomorfizmadır.

*Varlık.* $T$ bir transversal ve şöyle olsun:
$$
H = \{g \in G : d(gT, T) = 1\} .
$$ {#eq:schz-stabilizer}
$g, h \in H$ için kurallar $d(ghT, T) = d(ghT, gT)\,d(gT, T) = g\,d(hT, T)\,g^{-1} \cdot 1 = 1$ verir. Demek ki $H$ çarpma altında kapalıdır ve $G$ sonlu olduğundan bir alt gruptur. $n \in N \cap H$ için $1 = d(nT, T) = n^m$, dolayısıyla $n = 1$ olur. Şimdi $g \in G$ olsun. $n^m = d(gT, T)^{-1}$ olan bir $n \in N$ seçin. O zaman $d(ngT, T) = n^m\,d(gT, T) = 1$ olur. Demek ki $ng \in H$ ve $g \in NH$ olur. Böylece $H$ bir tümleyendir.

*Eşleniklik.* $H$ ve $K$ tümleyenlerinin ikisi de $N$'nin transversalidir. $n^m = d(H, K)^{-1}$ olan bir $n \in N$ seçin; böylece $d(nH, K) = 1$ olur. $k \in K$ olsun. $kK = K$ olduğundan ikinci kural şunu verir:
$$
d(knH, K) = d(knH, kK) = k\,d(nH, K)\,k^{-1} = 1 .
$$
$x \in N$ ve $h \in H$ olmak üzere $n^{-1}kn = xh$ yazın. $N$ değişmeli olduğundan $knH = nxhH = xnH$ olur. Demek ki $1 = d(xnH, K) = x^m\,d(nH, K) = x^m$ ve $x = 1$ olur. Böylece her $k \in K$ için $n^{-1}kn \in H$ olur. Bu, $n^{-1}Kn \le H$ demektir ve iki grubun da mertebesi $m$'dir. Demek ki $K = nHn^{-1}$ olur.
:::

Maschke teoreminin ispatı bir cisimde bir grubun mertebesine nasıl bölüyorsa, bu ispat da $N$ grubunda $m$'ye öyle böler. A10'da başka bir ispat vardır; orada $d$, bir koçevrim üzerinden alınan bir toplam olur (@thm:grco-schur-zassenhaus).

::: example ex:schz-averaging (Mertebesi 21 olan bir grupta kötü bir seçim)
$G$, $a \in \{1, 2, 4\}$ ve $b \in \mathbb{Z}/7$ olmak üzere $\mathbb{Z}/7$'nin $x \mapsto ax + b$ dönüşümlerinin grubu olsun. Ötelemeler, indeksi $m = 3$ olan $N \cong \mathbb{Z}/7$ normal alt grubunu oluşturur. Bir yan küme, $a$ değeri aynı olan yedi dönüşümden oluşur. Kötü bir seçim yapalım:
$$
t_1(x) = x, \qquad t_2(x) = 2x + 1, \qquad t_4(x) = 4x + 5 .
$$
Bu bir alt grup değildir, çünkü $t_2t_2(x) = 4x + 3$ olur.

$N$'yi toplamsal yazın ve $g(x) = ax + b$ olsun. $gt_c$ dönüşümü 0'ı $a\,t_c(0) + b$'ye gönderir. $t_{ac}$'nin yan kümesindedir. Demek ki
$$
d(gT, T) = \sum_c \bigl(a\,t_c(0) + b - t_{ac}(0)\bigr) = 3b + (a - 1)(0 + 1 + 5) = 3\bigl(g(2) - 2\bigr) .
$$
Burada $2 = (0 + 1 + 5)/3$, 0'ın üç görüntüsünün ortalamasıdır. Demek ki @eq:schz-stabilizer grubu ortalamanın sabitleyenidir. Bu grup $x$, $2x + 5$ ve $4x + 1$ dönüşümlerinden oluşur, bkz. @fig:schz-averaging.
:::

::: figure fig:schz-averaging {fig=a15-schz-averaging width=0.9}
Bir tablo olarak mertebesi 21 olan grup. Sütun $a$ çarpanını, satır ise 0'ın görüntüsünü verir. Çemberler: seçilen ve bir alt grup oluşturmayan üç dönüşüm. Kesikli doğru, bunların satırlarının ortalaması olan 2'dir. Dolu noktalar: 2 noktasını sabit bırakan dönüşümler. Bunlar $N$'nin bir tümleyenini oluşturur.
:::

## Gaschütz teoremi

Ortalama alma daha fazlasını yapabilir. $P$, $N$ ile $G$ arasında olsun ve $N$'nin $P$'deki bir tümleyenini bildiğimizi varsayalım. O zaman yalnızca $|G : P|$ indeksinin $|N|$ ile aralarında asal olması gerekir. Bir $N$ $p$-grubu için bu, soruyu $G$'den $G$'nin bir Sylow alt grubuna taşır.

::: theorem thm:schz-gaschutz (Gaschütz) {lean="none: not in Mathlib"}
$N$, sonlu bir $G$ grubunun değişmeli bir normal $p$-alt grubu ve $P$, $G$'nin bir Sylow $p$-alt grubu olsun. $N$'nin $G$'de bir tümleyeni ancak ve ancak $P$'de bir tümleyeni varsa vardır.
:::

::: proof
$N$ grubu $P$'nin içindedir, çünkü normaldir ve @thm:syl-second gereğince bir Sylow $p$-alt grubunun içindedir.

$H$, $N$'nin $G$'de bir tümleyeni olsun. @lem:schz-dedekind gereğince $P = NH \cap P = N(H \cap P)$ olur. Demek ki $H \cap P$, $N$'nin $P$'de bir tümleyenidir.

Tersine $B$, $N$'nin $P$'de bir tümleyeni olsun; yani $P = NB$ ve $N \cap B = 1$ olsun. Plan, önceki ispatı $B$'ye uyan transversallerle tekrarlamaktır; böylece $|G : N|$ tane çarpanın yerini $m = |G : P|$ tane çarpan alır. $N$'nin $G$'deki bir $S$ transversaline, $SB = S$ ise *iyi* diyelim.

*İyi bir transversal vardır.* $r_1, \dots, r_m$, $P$'nin sol yan kümelerinin temsilcileri ve $S = r_1B \cup \dots \cup r_mB$ olsun. O zaman $SB = S$ olur. $N$'nin $r_iP$ içindeki yan kümeleri, $b \in B$ olmak üzere $r_ibN$ kümeleridir ve bunlar farklı $b$'ler için farklıdır. Demek ki $S$'nin bunların her birinde tam olarak bir elemanı vardır. $S$ iyiyse her $g \in G$ için $gS$ de iyidir.

*Fark.* $S$ ve $T$ iyi olsun, $s \in S$, $t \in T$ ve $sN = tN$ olsun. $b \in B$ için de $sb \in S$, $tb \in T$ ve $sbN = tbN$ olur. $sb(tb)^{-1} = st^{-1}$ eşitliği geçerlidir. $b$, $B$'nin elemanlarını dolaşırken $sbN$ yan kümeleri, $N$'nin $sP$ içindeki bütün yan kümelerini dolaşır. Demek ki $N$'nin $st^{-1}$ elemanı yalnızca $sP$ yan kümesine bağlıdır. $d(S, T)$, $P$'nin her sol yan kümesi için bir tane olmak üzere bu $m$ elemanın çarpımı olsun. @eq:schz-difference-rules kuralları iyi transversaller için aynı ispatla geçerlidir; şimdi $m = |G : P|$'dir.

*Tümleyen.* $T$ iyi olsun ve $H = \{g \in G : d(gT, T) = 1\}$ olsun. $m$ sayısı $p$ ile, dolayısıyla $|N|$ ile aralarında asaldır. Önceki ispatın varlık kısmı yalnızca üç kuralı ve bu olguyu kullandı. Demek ki $H$, $N$'nin $G$'de bir tümleyenidir.
:::

$|N|$ ile $|G : N|$ aralarında asalsa $N = P$ ve $B = 1$ olur; böylece bir $N$ $p$-grubu için @thm:schz-abelian teoreminin ilk kısmını yeniden buluruz.

::: example ex:schz-gaschutz (Parçalanan ve parçalanmayan birer örnek)
$S_4$ içinde $N = V_4$, normal Klein dörtlü grubu olsun. $D_4$ Sylow 2-alt grubu $V_4 \rtimes \langle (1\ 2) \rangle$'dir. Demek ki 2 hem 4'ü hem de 6 indeksini böldüğü hâlde $V_4$'ün $S_4$'te bir tümleyeni vardır. Bir noktanın $S_3$ sabitleyeni böyle bir tümleyendir.

$\mathrm{SL}_2(3)$ grubunun mertebesi 24'tür. Merkezi $Z = \{1, -1\}$'dir. Bu grup, mertebesi 12 olan bir $H$ alt grubuyla bir $Z \times H$ çarpımı mıdır? Sylow 2-alt grubu $Q_8$'dir ve orada mertebesi 2 olan tek eleman $-1$'dir. Demek ki $Q_8$'in 1'den farklı her alt grubu $Z$'yi içerir ve $Z$'nin $Q_8$'de tümleyeni yoktur. @thm:schz-gaschutz gereğince $\mathrm{SL}_2(3)$'te de tümleyeni yoktur ve cevap hayırdır.
:::

::: example ex:schz-complements ($V_4$'ün $A_4$'teki tümleyenleri)
$V_4$'ün $A_4$'teki indeksi 3'tür, dolayısıyla tümleyenler mertebesi 3 olan alt gruplardır. Bunlardan dört tane vardır. $H_i$ grubu, $i$ noktasını sabit bırakan çift permütasyonlardan oluşur. @thm:schz-abelian gereğince $V_4$ grubu bunları eşlemeyle geçişli olarak permüte eder. @fig:schz-complements bunları gösterir. $(1\ 2)(3\ 4)$ elemanı $H_1$ ile $H_2$'nin ve $H_3$ ile $H_4$'ün yerlerini değiştirir.
:::

::: figure fig:schz-complements {fig=a15-schz-complements width=0.9}
$A_4$'ün on iki elemanı bir tabloda. Her sütun $V_4$'ün bir yan kümesidir. Dört sembolün her biri, bir $H_i$ tümleyeninin birinci sütunun dışındaki elemanlarını işaretler. Birim eleman dört tümleyenin hepsinde ortaktır. Oklar, $(1\ 2)(3\ 4)$ ile eşlemenin orta sütunu nasıl hareket ettirdiğini gösterir.
:::

::: check chk:schz-abelian
1. @ex:schz-averaging içinde $x$, $2x$, $4x + 3$ seçimine ait tümleyeni bulun.
2. $G = \mathbb{Z}/4$ içinde $N = \{0, 2\}$ olsun. @thm:schz-abelian teoreminin varlık ispatı nerede durur?
3. $G = \mathbb{Z}/2 \times \mathbb{Z}/2$ ve $N = \mathbb{Z}/2 \times 0$ olsun. $N$'nin kaç tümleyeni vardır ve bunlar kaç eşlenik sınıfına ayrılır?
:::
