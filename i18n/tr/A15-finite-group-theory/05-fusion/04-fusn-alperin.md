---
title: "Alperin teoremi"
source: content/A15-finite-group-theory/05-fusion/04-fusn-alperin.md
source_hash: "cb21b8e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.2 ve 5.3'te füzyonu denetleyen bir alt grup verilmişti. Değişmeli olmayan bir $P$ için işe yarar böyle bir alt grup olmayabilir. 1967 tarihli **Alperin füzyon teoremi** (Alperin's fusion theorem) $P$ üzerinde hiçbir varsayım gerektirmez: tek bir normalleyenin yerine birkaç [[normalizer|normalleyen]] alır.

## $\mathrm{GL}_3(2)$'de iki adım

@eq:fusn-matrices içindeki $x, y, z$ matrislerini ve ürettikleri $P$ Sylow alt grubunu alın. Bunun $V_4$'e izomorf iki alt grubu vardır:
$$
V_1 = \langle x, z \rangle = \left\{ \begin{pmatrix} 1 & a & b \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} \right\}, \qquad V_2 = \langle y, z \rangle = \left\{ \begin{pmatrix} 1 & 0 & b \\ 0 & 1 & a \\ 0 & 0 & 1 \end{pmatrix} \right\} .
$$ {#eq:fusn-v1-v2}

::: example ex:fusn-two-steps (İki dönüşümün çarpımı)
$g_1$, $e_2$ ve $e_3$ taban vektörlerinin yerlerini değiştiren permütasyon matrisi olsun; $g_2$ de $e_1$ ile $e_2$'nin yerlerini değiştirsin. $g_1$ ile eşleme, $E_{ij}$ matrislerinin 2 ve 3 indislerinin yerlerini değiştirir. Demek ki $x = I + E_{12}$ ile $z = I + E_{13}$'ün yerlerini değiştirir ve $g_1 \in N_G(V_1)$'dir. Aynı biçimde $g_2$, $z = I + E_{13}$ ile $y = I + E_{23}$'ün yerlerini değiştirir ve $g_2 \in N_G(V_2)$'dir. Birlikte şunu verirler:
$$
x \xmapsto{\ c_{g_1}\ } z \xmapsto{\ c_{g_2}\ } y .
$$
Birinci dönüşüm, $P$'nin merkezî $z$ elemanını merkezî olmayan bir elemanla kaynaştırır. $g = g_2g_1$ çarpımı $x$'i $y$'ye gönderir.

Bir adım yetebilir mi? Normalleyeni böyle bir $g$ içeren ve $x \in Q$ olan bir $Q \le P$ alt grubu $y$'yi de içerir. Ama $x$ ve $y$, $P$'yi üretir, dolayısıyla $Q = P$'dir. $P$'nin normalleyeni $P$'nin kendisidir ve $x$ ile $y$, $P$ içinde eşlenik değildir. Demek ki en az iki adım gerekir.
:::

$g_2g_1$ elemanı ne $V_1$'i ne de $V_2$'yi normaller. Yine de $\langle x \rangle$ üzerindeki etkisi iki dönüşümün çarpımıdır ve bunların her biri $P$'nin bir alt grubunun normalleyeninde görünür.

## Yerel alt gruplar

::: definition def:fusn-local (Yerel alt grup) {lean="none: not in Mathlib"}
$G$'nin bir $Q \ne 1$ $p$-alt grubunun $N_G(Q)$ normalleyenine $G$'nin bir **p-yerel alt grup**u (p-local subgroup) denir.
:::

$Q \le P$ için $N_G(Q)$'yu $N_P(Q) = P \cap N_G(Q)$ ile karşılaştırırız. Bu, $N_G(Q)$'nun bir $p$-alt grubudur, ama gereğinden küçük olabilir. $S_4$ içinde $rs = (1\ 4)(2\ 3)$ ile $Q = \langle rs \rangle$ olsun. O zaman $N_G(Q) = C_G(rs)$'nin mertebesi 8'dir ve bu, başka bir Sylow 2-alt grubudur; $N_P(Q) = V$'nin mertebesi ise 4'tür. $Q$'nun $\langle r^2 \rangle$ eşleniği daha iyidir, çünkü onun $S_4$ içindeki normalleyeni $P$'dir.

::: definition def:fusn-fully-normalized (Tam normallenmiş alt grup) {lean="none: not in Mathlib"}
$N_P(Q)$, $N_G(Q)$'nun bir Sylow $p$-alt grubu ise $Q \le P$ alt grubu ($G$'ye göre) $P$'de *tam normallenmiştir*.
:::

$P$ grubu tam normallenmiştir; $P$'nin her $Q$ normal alt grubu da öyledir, çünkü o zaman $N_P(Q) = P$'dir.

::: lemma lem:fusn-fully-normalized (Tam normallenmiş eşlenikler) {lean="none: not in Mathlib"}
$A \le P$ olsun.

1. $G$ içinde $A$ ile eşlenik olan, tam normallenmiş bir $C \le P$ alt grubu vardır.
2. $C$, 1'deki gibi ise ve $A_1 \le P$, $A$'nın herhangi bir eşleniği ise $uA_1u^{-1} = C$ ve $uN_P(A_1)u^{-1} \le N_P(C)$ olan bir $u \in G$ vardır.
:::

::: proof
1. $S$, $N_G(A)$'nın bir Sylow $p$-alt grubu olsun. $A$, $N_G(A)$'nın normal bir $p$-alt grubu olduğundan $AS$ çarpımı bir $p$-grubudur, dolayısıyla $A \le S$'dir. $S \le kPk^{-1}$ olan bir $k \in G$ seçin ve $C = k^{-1}Ak$ alın. O zaman $C \le k^{-1}Sk \le P$ olur. $k^{-1}Sk$ grubu $N_G(C)$'nin bir Sylow $p$-alt grubudur ve $N_P(C)$'nin içindedir. Demek ki $N_P(C)$'ye eşittir.

2. $tA_1t^{-1} = C$ olan bir $t \in G$ seçin. $tN_P(A_1)t^{-1}$ $p$-grubu $C$'yi normaller. $N_P(C)$, $N_G(C)$'nin bir Sylow alt grubu olduğundan $n\,tN_P(A_1)t^{-1}n^{-1} \le N_P(C)$ olan bir $n \in N_G(C)$ vardır. $u = nt$ alın.
:::

## Teorem

::: theorem thm:fusn-alperin (Alperin füzyon teoremi) {lean="none: not in Mathlib"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu olsun. $A \le P$ olsun ve $g \in G$, $gAg^{-1} \le P$ koşulunu sağlasın. O zaman $P$'nin tam normallenmiş $Q_1, \dots, Q_m$ alt grupları ve aşağıdaki özellikleri olan $g_i \in N_G(Q_i)$ elemanları vardır. $A_0 = A$ ve $A_i = g_iA_{i-1}g_i^{-1}$ alın. O zaman:

1. $i = 1, \dots, m$ için $A_{i-1} \le Q_i$'dir;
2. bütün $a \in A$ için $gag^{-1} = (g_m \cdots g_1)\,a\,(g_m \cdots g_1)^{-1}$ olur.
:::

Madde 1 ve $g_iQ_ig_i^{-1} = Q_i$ gereğince bütün $A_i$ grupları $P$'nin içindedir, madde 2 ise $A_m = gAg^{-1}$ verir. Teorem $g$'den değil, $A$ üzerindeki dönüşümlerden söz eder. Elemanlar cinsinden madde 2, bir $c \in C_G(A)$ için $g = g_m \cdots g_1c$ olduğunu söyler. @fig:fusn-chain bir zincir gösterir.

::: figure fig:fusn-chain {fig=a15-fusn-chain width=0.95}
Üç adımlı bir zincir. $A_0, A_1, A_2, A_3$ grupları $P$'nin içindedir. $A_{i-1}$'den $A_i$'ye giden adım $Q_i$ içinde gerçekleşir ve $Q_i$'yi normalleyen bir $g_i$ elemanıyla eşlemedir.
:::

İspatın planı, $|P : A|$ indeksi üzerinden bir tümevarımdır. $A = P$ için bir adım yeter. $A$ daha küçükse $A$'yı ve $B = gAg^{-1}$ görüntüsünü, tam normallenmiş aynı $C$ eşleniğine taşırız. Bu iki taşıma $N_P(A)$'ya ve $N_P(B)$'ye genişler. Normalleyenler $A$'dan ve $B$'den büyüktür, dolayısıyla tümevarım taşımalara uygulanır. Geriye $C$'den kendisine giden bir dönüşüm kalır ve bu tek bir adımdır.

::: proof
Teorem $A$ ve $g$ için geçerliyse $c_g : A \to P$ dönüşümüne *iyi* diyelim. Üç olgu kullanırız.

1. $c_g : A \to P$ iyi ise $A$'nın her alt grubuna kısıtlaması iyidir. Aynı $Q_i$'ler ve $g_i$'ler iş görür.
2. $c_g : A \to P$ ve $c_h : gAg^{-1} \to P$ iyi ise $c_{hg} : A \to P$ iyidir. İkinci zinciri birincinin ardına ekleriz.
3. $c_g : A \to P$ iyi ise $c_{g^{-1}} : gAg^{-1} \to P$ ters dönüşümü iyidir. Zincirden $g_i^{-1}$ elemanlarıyla geriye doğru geçeriz. Bu olanaklıdır, çünkü $A_i = g_iA_{i-1}g_i^{-1} \le Q_i$'dir.

$|P : A|$ üzerinden tümevarımla bütün $c_g : A \to P$ dönüşümlerinin iyi olduğunu gösterelim. $A = P$ ise $g \in N_G(P)$'dir ve $m = 1$, $Q_1 = P$, $g_1 = g$ bir zincirdir.

$A < P$ olsun ve iddianın $P$'nin daha büyük mertebeli bütün alt grupları için geçerli olduğunu varsayın. $B = gAg^{-1}$ alın. @lem:fusn-fully-normalized gereğince tam normallenmiş bir $C \le P$ alt grubu ve şu koşulları sağlayan $u, v \in G$ elemanları vardır:
$$
uAu^{-1} = C, \quad uN_P(A)u^{-1} \le P, \qquad vBv^{-1} = C, \quad vN_P(B)v^{-1} \le P .
$$ {#eq:fusn-two-moves}
$A < P$ olduğundan normalleyenler büyür (@prop:solv-normalizers-grow), dolayısıyla $N_P(A)$, $A$'dan büyüktür. Tümevarım gereğince $c_u : N_P(A) \to P$ dönüşümü iyidir ve olgu 1 gereğince $A$'ya kısıtlaması iyidir. $B$ grubunun mertebesi $A$'nınkiyle aynıdır. Demek ki $c_v$, $N_P(B)$ üzerinde ve $B$ üzerinde iyidir.

$w = vgu^{-1}$ alın. O zaman
$$
wCw^{-1} = vgAg^{-1}v^{-1} = vBv^{-1} = C ,
$$
olur, dolayısıyla $w \in N_G(C)$'dir. $C$ tam normallenmiş olduğundan $c_w : C \to P$, $Q_1 = C$ ve $g_1 = w$ ile tek adımda iyidir. Şimdi $g = v^{-1}wu$'dur ve $c_g : A \to P$; $c_u : A \to C$, $c_w : C \to C$ ve $c_v : B \to C$'nin tersinin bileşkesidir. Olgu 2 ve 3 gereğince iyidir.
:::

## Teorem ne söyler?

$A \ne 1$ ise bütün $Q_i$'ler $A$'nın bir eşleniğini içerir, dolayısıyla bunlar 1 değildir. $N_G(Q_i)$ grupları $p$-yerel alt gruplardır. Demek ki $p$-yerel alt gruplar, 1'den farklı bütün alt grupların füzyonunu belirler. *Yerel* sözcüğünün nedeni budur: $P$'nin hangi elemanlarının büyük bir grup içinde eşlenik olduğunu bilmek için yalnızca $p$-alt grupların normalleyenleri gerekir.

::: example ex:fusn-s4-alperin ($S_4$'ün füzyonu)
$G = S_4$ ve $P = D_4$ olsun. Tam normallenmiş hangi $Q$ alt grupları, $P$'nin vermediği dönüşümler verir? $Q = P$ ve $Q = U$ için $S_4$ içindeki normalleyen $P$'dir. $\langle r \rangle$ alt grubunun normalleyeni $P$'dir, $\langle r^2 \rangle$'ninki de öyledir. $s = (1\ 3)$ ile $Q = \langle s \rangle$ için normalleyen $U$'dur. Aynısı, $\langle s \rangle$'nin $P$ içindeki bir eşleniği olan $\langle r^2s \rangle$ için de geçerlidir. $\langle r^2 \rangle$'nin $\langle rs \rangle$ ve $\langle r^3s \rangle$ eşlenikleri tam normallenmiş değildir. $Q = 1$ için tek dönüşüm birim dönüşümdür. Geriye yalnızca $N_G(V) = S_4$ olan $Q = V$ kalır. Demek ki $S_4$'ün her $c_g : A \to P$ dönüşümü, $P$'den gelen dönüşümlerin ve $V$ üzerindeki dönüşümlerin bir çarpımıdır.

Bu, Kısım 5.1'deki 3 ve 2 parçalarını açıklar. 3 parçası, $r^2, rs, r^3s$'nin $N_G(V)/C_G(V)$'deki altı permütasyonundan, 2 parçası ise $P$'deki eşlemeden gelir.
:::

Teorem $m$ uzunluğuna bir sınır vermez ve hangi $Q_i$'lerin gerektiğini söylemez. İspat ifadeden fazlasını gösterir: listeyi, $P$ ile birlikte her eşlenik sınıfından bir $C$ alt grubuna kısıtlayabiliriz. Sonraki kısım listeyi kısaltır.

::: check chk:fusn-alperin
1. $P$'nin mertebesi $p$ ise hangi $Q_i$ alt grupları gerekir?
2. @ex:fusn-two-steps örneğinde $xz$'yi $yz$'ye gönderen bir zincir bulun.
3. @thm:fusn-alperin teoreminin ispatı $C$'nin tam normallenmiş olduğunu nerede kullanır?
:::
