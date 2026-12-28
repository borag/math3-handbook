---
title: "Esas alt gruplar"
source: content/A15-finite-group-theory/05-fusion/05-fusn-essential.md
source_hash: "bf38a921"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:fusn-s4-alperin örneğinde $P$'nin bütün alt gruplarını kontrol ettik ve yalnızca $V$ ile $P$ gerekti. $V$'yi gerekli kılan özellik hangisidir? $N_G(V)/C_G(V) \cong S_3$ bölüm grubunun birkaç Sylow 2-alt grubu vardır ve bunların herhangi ikisi yalnızca 1'de kesişir. Böyle bir özelliğin gerekli olduğunu göstereceğiz.

## Güçlü gömülü alt gruplar

::: definition def:fusn-strongly-embedded (Güçlü p-gömülü alt grup) {lean="none: not in Mathlib"}
$H$ sonlu bir grup olsun. $p$, $|M|$'yi bölüyorsa ve her $h \in H \setminus M$ için $p$, $|M \cap hMh^{-1}|$'i bölmüyorsa $M < H$ alt grubuna $H$'nin bir **güçlü p-gömülü alt grup**u (strongly p-embedded subgroup) denir.
:::

::: example ex:fusn-embedded-small (Küçük durumlar)
$S_3$ içinde $M = \{1, (1\ 2)\}$ alt grubu güçlü 2-gömülüdür, çünkü eşlenikleri yalnızca 1'de kesişir. $A_5$ içinde $A_4$ alt grubu güçlü 2-gömülüdür: $A_5$'teki birbirinden farklı herhangi iki nokta sabitleyeni, mertebesi 3 olan bir grupta kesişir. $S_4$ grubunun güçlü 2-gömülü hiçbir alt grubu yoktur. Bunun nedeninin $V$ normal alt grubu olduğunu göreceğiz.
:::

Tanım bir $M$ alt grubu ister. Sonraki lemma onun nerede aranacağını söyler. Bir çizge çizeriz: noktaları $H$'nin Sylow $p$-alt gruplarıdır ve bunların ikisi, 1'den fazlasında kesişiyorsa birleştirilir. Çizgenin bir *parçası*, noktalarından birinden ulaşılabilen bütün noktalardan oluşur.

::: lemma lem:fusn-embedded (Sylow alt gruplarının çizgesi) {lean="none: not in Mathlib"}
$p$, $|H|$'yi bölsün, $S$, $H$'nin bir Sylow $p$-alt grubu olsun ve şunu alın:
$$
K = \langle h \in H : S \cap hSh^{-1} \ne 1 \rangle .
$$ {#eq:fusn-generated}
O zaman $S$'nin çizgedeki parçası $\{kSk^{-1} : k \in K\}$'dir. Aşağıdakiler denktir.

1. $H$'nin güçlü $p$-gömülü bir alt grubu vardır.
2. $K \ne H$'dir.
3. Çizgenin birden çok parçası vardır.

Bunlar geçerliyse $K$ güçlü $p$-gömülüdür.
:::

::: proof
$D$, $S \cap hSh^{-1} \ne 1$ olan $h \in H$'lerin kümesi olsun. Bu küme $N_H(S)$'yi içerir ve ters alma altında kapalıdır. İki $aSa^{-1}$ ve $bSb^{-1}$ Sylow alt grubu, ancak ve ancak $a^{-1}b \in D$ ise çizgede birleştirilmiştir ya da eşittir. Demek ki $S$'den çıkan yolların ulaştığı alt gruplar tam olarak, $k$, $D$'nin elemanlarının bir çarpımı olmak üzere, $kSk^{-1}$ alt gruplarıdır. $S$'nin parçası hakkındaki iddia budur. Bütün Sylow alt grupları eşleniktir ve $N_H(S) \le K$'dir. Demek ki $S$, ancak ve ancak $K = H$ ise yollarla ötekilerin hepsine bağlıdır. Bu yüzden 2 ile 3 denktir.

*2, 1'i gerektirir.* $K$'nin güçlü $p$-gömülü olduğunu gösterelim. $S$'yi içerir, dolayısıyla $p$, $|K|$'yi böler. $h \in H$ olsun ve $x \ne 1$, $K \cap hKh^{-1}$'in mertebesi $p$ olan bir elemanı olsun. $S$, $K$'nin bir Sylow alt grubu olduğundan $x \in aSa^{-1}$ ve $x \in hbSb^{-1}h^{-1}$ olan $a, b \in K$ vardır. $H$'nin bu iki Sylow alt grubu 1'den fazlasında kesişir, dolayısıyla $a^{-1}hb \in D \subseteq K$'dir. Demek ki $h \in K$'dir.

*1, 2'yi gerektirir.* $M$ güçlü $p$-gömülü olsun ve $T$, $M$'nin bir Sylow $p$-alt grubu olsun. $n \in N_H(T)$ için $T \ne 1$ grubu $M \cap nMn^{-1}$'in içindedir, dolayısıyla $n \in M$'dir. Demek ki $N_H(T) \le M$'dir. $T$, $H$'nin bir Sylow alt grubu olmasaydı $H$'nin daha büyük bir $T_1$ $p$-alt grubunun içinde olurdu. Normalleyenler büyür, dolayısıyla $N_{T_1}(T)$, $M$'nin daha büyük bir $p$-alt grubu olurdu. Bu olanaksızdır. Demek ki $T$, $H$'nin bir Sylow alt grubudur ve $M$'nin yerine $S \le M$ olan bir eşleniğini koyabiliriz. $h \in D$ ise $S \cap hSh^{-1} \ne 1$, $M \cap hMh^{-1}$'in içindedir, dolayısıyla $h \in M$'dir. Demek ki $K \le M \ne H$'dir.
:::

@fig:fusn-embedded üç örnek gösterir.

::: figure fig:fusn-embedded {fig=a15-fusn-embedded width=0.95}
Üç grubun Sylow 2-alt gruplarının çizgesi. $S_3$'te üç alt grubun hiçbir ikisi kesişmez. @ex:fusn-embedded-graph örneğindeki, mertebesi 60 olan grubun beş parçada 15 Sylow alt grubu vardır. $S_4$'te üçü de $V$'yi içerir.
:::

::: example ex:fusn-embedded-graph (Birkaç noktalı parçalar)
$\mathbb{Z}/4 = \langle a \rangle$, $\mathbb{Z}/5 \times \mathbb{Z}/3$ üzerinde $a \cdot (u, v) = (2u, -v)$ ile etki etsin ve $H$, mertebesi 60 olan yarı direkt çarpım olsun. Bir Sylow 2-alt grubu, mertebesi 4 olan devirli bir gruptur. $a^2$ karesi $(u, v)$'yi $(-u, v)$'ye gönderir, dolayısıyla $\mathbb{Z}/3$ ile değişmelidir. 15 Sylow 2-alt grubu ve mertebesi 2 olan yalnızca beş eleman, her $u$ için bir tane, vardır. Bunların her biri üç Sylow alt grubunun içindedir. Demek ki çizgenin üç noktalı beş parçası vardır, bkz. @fig:fusn-embedded. Mertebesi 12 olan $K = C_H(a^2)$ alt grubu güçlü 2-gömülüdür.
:::

Bundan üç sonuç çıkar.

- $H$'nin normal bir $N \ne 1$ $p$-alt grubu varsa $H$'nin güçlü $p$-gömülü hiçbir alt grubu yoktur, çünkü $N$ bütün Sylow $p$-alt gruplarının içindedir. Bu, $S_4$ ve her $p$-grubu için geçerlidir.
- $p$, $|H|$'yi tam olarak bir kez bölüyorsa farklı Sylow alt grupları 1'de kesişir, dolayısıyla $K = N_H(S)$'dir. Demek ki $H$'nin, ancak ve ancak $S$ normal değilse güçlü $p$-gömülü bir alt grubu vardır.
- $p$, $|H|$'yi bölmüyorsa tanım gereği böyle bir alt grup yoktur.

## Esas alt gruplar

$Q \le P$ için $N_G(Q)$ grubu $Q$ üzerinde eşlemeyle etki eder. $QC_G(Q)$'nun elemanları $Q$'nun elemanları gibi etki eder ve bunlar $P$'ye aittir. Demek ki yeni bilgi $N_G(Q)/QC_G(Q)$ bölüm grubundadır.

::: definition def:fusn-essential (Esas alt grup) {lean="none: not in Mathlib"}
Şu üç özelliği olan bir $Q \le P$ alt grubuna $P$'nin ($G$'ye göre) bir **esas alt grup**u (essential subgroup) denir:

1. $Q$ tam normallenmiştir,
2. $C_P(Q) \le Q$'dur ve
3. $N_G(Q)/QC_G(Q)$ grubunun güçlü $p$-gömülü bir alt grubu vardır.
:::

Madde 3 gereğince $p$ asalı $|N_G(Q)/QC_G(Q)|$'yu böler. $Q = P$ için bu sayı $p$ ile aralarında asaldır, dolayısıyla $P$ hiçbir zaman esas değildir. $P \ne 1$ ise $Q = 1$, 2'yi sağlamaz. Demek ki esas bir alt grup 1'den ve $P$'den farklıdır. $P$ değişmeli ise 2, $Q = P$ verir ve hiçbir esas alt grup yoktur.

::: theorem thm:fusn-essential (Esas alt gruplar yeter) {lean="none: not in Mathlib"}
@thm:fusn-alperin teoreminde $Q_1, \dots, Q_m$ alt grupları, her biri $P$'ye eşit ya da $P$'de esas olacak biçimde seçilebilir.
:::

Plan şudur: bir zincirin bir $c_g : Q \to Q$ adımını alırız; burada $Q$ ne $P$'dir ne de esastır. Onu, $P$'nin daha büyük alt gruplarına genişleyen dönüşümlerin çarpımı olarak yazarız. Sonra bir tümevarım $Q$'yu zincirden çıkarır. 2 bozulursa dönüşümün kendisi genişler. 3 bozulursa $N_G(Q)$ grubunu, dönüşümleri genişleyen elemanlar üretir.

::: proof
Bir $c_g : A \to P$ dönüşümünün, bütün $Q_i$'leri $P$'ye eşit ya da esas olan bir zinciri varsa ona *uysal* diyelim. @thm:fusn-alperin teoreminin ispatındaki olgu 1, 2 ve 3 uysal dönüşümler için de geçerlidir. $|P : A|$ üzerinden tümevarımla bütün $c_g : A \to P$ dönüşümlerinin uysal olduğunu gösterelim. $A = P$ için $Q_1 = P$ alırız.

$A < P$ olsun. @thm:fusn-alperin ve olgu 2 gereğince tek bir adımı, yani $Q$ tam normallenmiş, $|Q| \ge |A|$ ve $g \in N_G(Q)$ olmak üzere bir $c_g : Q \to Q$ dönüşümünü ele almak yeter. $|Q| > |A|$ ise ya da $Q$ esas ise iş biter. Bu yüzden $|Q| = |A|$ olsun ve $Q$ esas olmasın. O zaman $Q \ne P$'dir ve 2 ya da 3 bozulur. Şunları alın:
$$
N = N_G(Q), \qquad C = QC_G(Q) \trianglelefteq N, \qquad S = N_P(Q) .
$$
Burada $S$, $N$'nin bir Sylow $p$-alt grubudur ve normalleyenler büyüdüğü için $S > Q$'dur.

*Durum 1: $C_P(Q) \not\le Q$.* $R = S \cap C$ grubu $C$'nin bir Sylow $p$-alt grubudur ve $Q$'yu ve $C_P(Q)$'yu içerir. Demek ki $R > Q$'dur. Frattini argümanı (@prop:syl-frattini) $N = C\,N_N(R)$ verir. $Q \le R \le N_N(R)$ olduğundan $c \in C_G(Q)$ ve $h \in N_N(R)$ ile $g = ch$ yazabiliriz. $Q$ üzerinde $c_g$ ve $c_h$ dönüşümleri eşittir, çünkü $c$, $hQh^{-1} = Q$'yu merkezler. $c_h : R \to R \le P$ dönüşümünün tanım kümesi $A$'dan büyüktür, dolayısıyla tümevarım gereğince uysaldır. Olgu 1 gereğince $Q$'ya kısıtlaması uysaldır.

*Durum 2: $C_P(Q) \le Q$ ve $N/C$'nin güçlü $p$-gömülü hiçbir alt grubu yok.* Bu durumda $S \cap C = Q$'dur. Bunu görmek için $q \in Q$ ve $c \in C_G(Q)$ ile $s = qc \in S$ olsun. O zaman $c = q^{-1}s$, $P$'nin içindedir, dolayısıyla $c \in C_P(Q) \le Q$'dur. Demek ki $\bar S = SC/C \cong S/Q$, 1 değildir ve $\bar N = N/C$'nin bir Sylow $p$-alt grubudur. @lem:fusn-embedded gereğince $\bar N$ grubunu, $\bar S \cap \bar h\bar S\bar h^{-1} \ne 1$ olan $\bar h$ elemanları üretir.

$\bar h$ böyle bir eleman olsun ve $h \in N$ onun bir ters görüntüsü olsun. $ch$'nin $Q$ üzerindeki dönüşümü uysal olacak biçimde bir $c \in C$ olduğunu iddia ediyoruz. $Y$, $\bar S \cap \bar h\bar S\bar h^{-1}$'in $N$'deki ters görüntüsü olsun. O zaman $C < Y$, $Y \le SC$ ve $Y \le hSh^{-1}C$'dir. $y = sc$, $s \in S$ ve $c \in C$ olmak üzere $Y$'nin bir elemanı olsun. O zaman $C < Y$ olduğundan $s = yc^{-1}$, $Y$'nin içindedir. Aynısı $hSh^{-1}$ için de geçerlidir, dolayısıyla
$$
Y = (Y \cap S)C = (Y \cap hSh^{-1})C .
$$ {#eq:fusn-two-sylows}
olur. $Y \cap S$ de $Y \cap hSh^{-1}$ de $Y$'nin Sylow $p$-alt gruplarıdır. Her birinin $Y$ içindeki indeksi $|C : Q|$'dur. $Q = S \cap C$, $C$'nin bir Sylow alt grubu olduğundan bu sayı $p$ ile aralarında asaldır. Demek ki bunlar $Y$ içinde eşleniktir. @eq:fusn-two-sylows gereğince $Y$'nin bir elemanı, $Y \cap S$'nin bir elemanı ile $C$'nin bir elemanının çarpımıdır. Birinci çarpan $Y \cap S$'yi normaller, dolayısıyla $Y \cap S = c(Y \cap hSh^{-1})c^{-1}$ olan bir $c \in C$ buluruz. $k = ch$ ve $R = k^{-1}(Y \cap S)k$ alın. O zaman $R \le S \le P$ ve $kRk^{-1} = Y \cap S \le P$ olur. $R$'nin mertebesi $|Y \cap S|$'dir ve $Y > C$ olduğundan bu, $|Q|$'dan büyüktür. Ayrıca $k$, $Q$'yu normallediği için $Q \le R$'dir. Demek ki $c_k : R \to P$ dönüşümü tümevarım gereğince uysaldır ve $Q$'ya kısıtlaması uysaldır.

Buradan, $\bar k_i = \bar h_i$ elemanları $\bar N$'yi ürettiği için, $d \in C$ ve böyle $k_i$ elemanlarıyla $g = d\,k_1^{\pm 1} \cdots k_n^{\pm 1}$ olduğu çıkar. $q \in Q \le P$ ve $e \in C_G(Q)$ ile $d = qe$ yazın. $e$'nin $Q$ üzerindeki dönüşümü birim dönüşümdür, $q$'nunki ise $Q_1 = P$ olan bir adımdır. Olgu 2 ve 3 gereğince $c_g : Q \to Q$ dönüşümü uysaldır.
:::

Teoremin pratik bir yanı vardır. $P$'deki bütün füzyonu bilmek için $N_G(P)$'yi ve esas alt grupların normalleyenlerini bilmek yeter.

## $\mathrm{GL}_3(2)$'nin iki parabolik alt grubu

::: example ex:fusn-gl3 ($\mathrm{GL}_3(2)$'nin esas alt grupları)
$V_1$ ve $V_2$, $P$'nin @eq:fusn-v1-v2 içindeki alt grupları olsun. $G = \mathrm{GL}_3(2)$'nin bir $g$ elemanı, ancak ve ancak $e_1$ vektörünü sabit bırakıyorsa $V_1$'i normaller. Bunun nedeni, $V_1$'in, $ve_1 = e_1$ olan ve $v - I$'nın görüntüsü $\{0, e_1\}$'in içinde olan bütün $v$'lerden oluşmasıdır. Aynı biçimde $N_G(V_2)$, $\langle e_1, e_2 \rangle$ düzleminin sabitleyenidir, çünkü $V_2$ bu düzlemin her vektörünü sabit bırakan bütün elemanlardan oluşur. Demek ki
$$
N_G(V_1) = \left\{ \begin{pmatrix} 1 & * \\ 0 & B \end{pmatrix} \right\}, \qquad N_G(V_2) = \left\{ \begin{pmatrix} B & * \\ 0 & 1 \end{pmatrix} \right\}, \qquad B \in \mathrm{GL}_2(2) .
$$ {#eq:fusn-parabolics}
İkisinin de mertebesi $4 \cdot 6 = 24$'tür. Her $V_i$ kendi merkezleyenidir. $N_G(V_i)/V_i \cong \mathrm{GL}_2(2) \cong S_3$ bölüm grubunun güçlü 2-gömülü bir alt grubu vardır. Demek ki $V_1$ ve $V_2$ esastır. @eq:fusn-parabolics içinde yıldızların yerinde sıfırlar olan matrisler, $V_i$'nin $S_3$'e izomorf bir tümleyenini oluşturur. Bu tümleyen, $V_i$'nin mertebesi 2 olan üç elemanını olanaklı altı biçimin hepsiyle permüte eder. Demek ki $N_G(V_i) \cong S_4$'tür.

Başka esas alt grup yoktur. Mertebesi 2 olan bir $Q$ alt grubu için $C_P(Q) \not\le Q$'dur; mertebesi 4 olan devirli alt grubun otomorfizma grubunun mertebesi ise 2'dir. Demek ki esas alt gruplar $V_1$ ve $V_2$'dir. Fano düzleminde $N_G(V_1)$ bir noktanın, $N_G(V_2)$ ise o noktadan geçen bir doğrunun sabitleyenidir, bkz. @fig:fusn-gl3. Bunlar, @ex:schz-two-classes örneğindeki, mertebesi 24 olan alt grupların iki sınıfıdır.

$P$'de füzyonu denetleyen bir $H$ alt grubu $P$'yi ve iki normalleyeni de içerir, çünkü $C_G(V_i) = V_i$'dir. Demek ki $24$, $|H|$'yi böler ve $H$, $N_G(V_1)$'den büyüktür. $H$'nin indeksi 7'yi böler, dolayısıyla $H = G$'dir.
:::

::: figure fig:fusn-gl3 {fig=a15-fusn-gl3 width=0.95}
Solda: Fano düzlemi; $e_1$ noktası ve $\{e_1, e_2, e_1 + e_2\}$ doğrusu işaretlenmiştir. Sağda: noktanın $N_G(V_1)$ sabitleyeninin ve doğrunun $N_G(V_2)$ sabitleyeninin mertebesi 24'tür. Bunlar, ikisinin birden sabitleyeninde, mertebesi 8 olan $P$ Sylow 2-alt grubunda kesişir.
:::

Teorem gereğince $\mathrm{GL}_3(2)$'nin füzyonundaki her dönüşüm, bu iki sabitleyenden gelen dönüşümlerin bir çarpımıdır.

::: corollary cor:fusn-dihedral (Üç örüntü) {lean="none: checked by the Go tests"}
$P = D_4$, $G$'nin bir Sylow 2-alt grubu, $V$ ve $U$ da @eq:fusn-two-four-groups içindeki alt grupları olsun. $G$'nin $P$'deki füzyonunu $|N_G(V)/C_G(V)|$ ve $|N_G(U)/C_G(U)|$ sayıları belirler ve bunların her biri 2 ya da 6'dır. Mertebesi 2 olan beş eleman, sayıların hiçbiri, biri ya da ikisi 6 ise sırasıyla üç, iki ya da bir füzyon sınıfı oluşturur.
:::

::: proof
$V$ ve $U$ alt grupları $P$'de normaldir, dolayısıyla tam normallenmiştir. $N_G(P)$ grubu $P$ üzerinde $P$'nin etki ettiği gibi etki eder. Gerçekten de $P$'nin bir otomorfizması $r$'yi $r^{\pm 1}$'e, $s$'yi ise dört $r^is$ elemanından birine gönderir. Demek ki $|\operatorname{Aut}(P)| \le 8$'dir ve mertebesi tek sayı olan $N_G(P)/PC_G(P)$ bölüm grubu 1'dir. $P$'nin öteki alt grupları, @ex:fusn-gl3 örneğindeki gibi, esas değildir. $|N_G(V)/C_G(V)| = 2$ ise bu grup bir 2-grubudur ve $V$ esas değildir. Mertebe 6 ise $V$ esastır ve $r^2, rs, r^3s$'nin altı permütasyonunun hepsi ortaya çıkar. Aynısı $U$ için de geçerlidir. @thm:fusn-essential gereğince füzyonu bu dönüşümler ve $P$'ninkiler üretir. Sınıflar buradan çıkar: $P$'nin dönüşümleri $\{r^2\}, \{s, r^2s\}, \{rs, r^3s\}$ sınıflarını verir. $V$'nin altı permütasyonu birinci sınıfı üçüncüyle, $U$'nunkiler ise birinciyi ikinciyle birleştirir.
:::

::: check chk:fusn-essential
1. $S_3$, $A_4$, $A_5$ ve $S_4$ gruplarından hangilerinin güçlü 3-gömülü bir alt grubu vardır?
2. $P$, $|P| = p^2$ olan bir Sylow $p$-alt grubu olsun. Kaç esas alt grubu vardır?
3. $Q < P$ devirli bir alt grup ve $p = 2$ olsun. $Q$ neden esas değildir?
:::
