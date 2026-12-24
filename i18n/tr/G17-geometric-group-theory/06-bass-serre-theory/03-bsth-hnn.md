---
title: "HNN genişlemeleri"
source: content/G17-geometric-group-theory/06-bass-serre-theory/03-bsth-hnn.md
source_hash: "89b1918b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $X$ uzayı alın ve bir silindirin uçlarını $X$ içindeki iki $\gamma$ ve $\delta$ eğrisine yapıştırın (@fig:bsth-hnn). Silindir boyunca giden yeni bir $t$ ilmeği vardır ve yeni uzayda $t\gamma t^{-1}$, $\delta$'ya homotoptur.

::: figure fig:bsth-hnn {fig=g17-bsth-hnn width=0.95}
Solda: bir $X$ uzayı ve $\gamma$ ile $\delta$ eğrilerini birleştiren bir silindir. Sağda: bir örtü uzayının, silindirlerin açılmış olduğu bir parçası. $X$'in her kopyası bir ağacın bir köşesini, her silindir de bir ayrıtını verir.
:::

::: definition def:bsth-hnn (HNN genişlemesi)
$A$ bir grup, $C, D \leq A$ alt gruplar ve $\varphi \colon C \to D$ bir izomorfizma olsun. $A$'nın $\varphi$ ile **HNN genişlemesi** (HNN extension) şudur:
$$ A *_\varphi = \langle A, t \mid t c t^{-1} = \varphi(c) \text{ şu elemanların hepsi için: } c \in C \rangle , $$
yani $A * \langle t \rangle$ grubunun, $tct^{-1}\varphi(c)^{-1}$ elemanlarının normal kapanışına bölümüdür. $A$'ya *taban grubu*, $t$'ye *kararlı harf* denir.
:::

$A = \langle a \rangle \cong \mathbb{Z}$, $C = \langle a^m \rangle$, $D = \langle a^n \rangle$ ve $\varphi(a^m) = a^n$ için @def:wmet-bs içindeki $BS(m, n)$ grubunu elde ederiz. $C = D = 1$ için $A * \mathbb{Z}$ elde ederiz. $C = D = A$ için $A$ ile $\mathbb{Z}$'nin bir yarı direkt çarpımını elde ederiz.

Daha genel olarak, $i \in I$ için $\varphi_i \colon C_i \to D_i$, $A$'nın alt grupları arasında izomorfizmalar olsun. Her $i$ için bir kararlı harf $t_i$ ekleriz; bağıntılar $t_ict_i^{-1} = \varphi_i(c)$ olur, burada $c \in C_i$. Kısım 6.4 buna ihtiyaç duyar.

## Britton lemması

Yeni $G$ grubunun bir elemanı şöyle bir kelimedir:
$$ w = g_0 \, t_{i_1}^{\varepsilon_1} \, g_1 \, t_{i_2}^{\varepsilon_2} \cdots t_{i_n}^{\varepsilon_n} \, g_n , \qquad g_k \in A, \quad \varepsilon_k = \pm 1 . $$ {#eq:bsth-word}
$w$ içindeki bir *kıstırma*, $c \in C_i$ olmak üzere bir $t_ict_i^{-1}$ parçası ya da $d \in D_i$ olmak üzere bir $t_i^{-1}dt_i$ parçasıdır. Onun yerine $\varphi_i(c)$ ya da $\varphi_i^{-1}(d)$ koyabiliriz. Kıstırma içermeyen bir kelimeye *indirgenmiş* denir.

::: theorem thm:bsth-britton (Britton lemması) {lean="none: Mathlib has HNNExtension.ReducedWord; the tie is not made yet"}
@eq:bsth-word biçiminde, $n \geq 1$ olan ve $G$ içinde $1$ olan bir kelime bir kıstırma içerir. İndirgenmiş bir kelime $G$ içinde başka bir indirgenmiş kelimeye eşitse, ikisinin kararlı harf sayısı aynıdır. $A \to G$ dönüşümü birebirdir.
:::

::: proof
$G$ yine normal biçimler üzerinde sağdan etki eder.

*Normal biçimler.* Her $i$ için $A$ içindeki $aC_i$ yan kümelerinin $R_{C_i}$ temsilcilerini ve $aD_i$ yan kümelerinin $R_{D_i}$ temsilcilerini, her iki kümede de $1$ bulunacak şekilde seçin. Bir normal biçim, şöyle bir kelimedir:
$$ x_1t_{i_1}^{\varepsilon_1}x_2t_{i_2}^{\varepsilon_2} \cdots x_nt_{i_n}^{\varepsilon_n} \alpha , \qquad \alpha \in A , $$
Bu kelime hiçbir $t_i1t_i^{-1}$ ya da $t_i^{-1}1t_i$ parçası içermez; ayrıca $t_{i_k}^{\varepsilon_k} = t_i$ ise $x_k \in R_{D_i}$, $t_{i_k}^{\varepsilon_k} = t_i^{-1}$ ise $x_k \in R_{C_i}$ olur. Bu kelimelerin kümesi $\Omega$ olsun.

*Etki.* Bir $a \in A$ elemanı $\alpha$'yı $\alpha a$'ya değiştirir. $t_i$ ile çarpmak için, $x \in R_{D_i}$ ve $d \in D_i$ olmak üzere $\alpha = xd$ yazın. $G$ içinde $xdt_i = xt_i\varphi_i^{-1}(d)$ olur. Bu yüzden $\alpha$'nın yerine $xt_i\varphi_i^{-1}(d)$ koyarız; $x = 1$ olması ve $\alpha$'dan önceki harfin $t_i^{-1}$ olması durumu bunun dışındadır. Bu durumda kelimenin sonu $x_nt_i^{-1}d$'dir ve onun yerine $x_n\varphi_i^{-1}(d)$ koyarız. $t_i^{-1}$ için aynısını $\alpha = xc$, $x \in R_{C_i}$, $c \in C_i$ ile ve $\varphi_i$'yi $\varphi_i^{-1}$ yerine kullanarak yaparız.

*Ters dönüşümler.* Önce $t_i$'yi, sonra $t_i^{-1}$'i uygularız. İlk durumda kelime artık $xt_i\varphi_i^{-1}(d)$ ile biter. Bu, $t_i^{-1}$ için istisnai durumdur ve $xd = \alpha$'yı geri elde ederiz. İstisnai durumda yeni son terim, $x_n \in R_{C_i}$ olmak üzere $x_n\varphi_i^{-1}(d)$'dir. $x_n = 1$ ise ondan önceki harf $t_i$ değildir, çünkü eski kelime bir normal biçimdi. Bu yüzden $t_i^{-1}$, eski kelime olan $x_nt_i^{-1}d$'yi verir. Öbür sıra benzerdir. Demek ki $t_i$ birebir örten bir dönüşüm olarak etki eder.

*Bağıntılar.* $c \in C_i$ olsun. Önce $\varphi_i(c)$ ile, sonra $t_i$ ile çarpın. $\alpha = xd$ terimi, aynı $x$ ile $xd\varphi_i(c)$ olur. Bu yüzden sonuç $t_i$ için olduğu gibidir, ama $\varphi_i^{-1}(d)c$, $\varphi_i^{-1}(d)$'nin yerini alır. Bu aynı zamanda önce $t_i$'nin, sonra $c$'nin sonucudur. Demek ki $G$, $\Omega$ üzerinde etki eder.

*Sonuç.* Boş kelime $1 \in \Omega$'ya uygulanan bir normal biçim kendisini verir. Bu yüzden farklı normal biçimler $G$'nin farklı elemanlarıdır ve $A \to G$ birebirdir. Şimdi $w$ indirgenmiş bir kelime olsun. Soldan başlayarak $g_0t_{i_1}^{\varepsilon_1} = x_1t_{i_1}^{\varepsilon_1}h$ yazar, $g_1$'in yerine $hg_1$ koyar ve böyle devam ederiz. Burada $t_{i_1}^{\varepsilon_1} = t_i$ ise $h \in C_i$, bu harf $t_i^{-1}$ ise $h \in D_i$ olur. Bu yüzden $hg_1$, ancak ve ancak $g_1$ bu grupta ise bu gruptadır ve hiçbir kıstırma ortaya çıkmaz. Demek ki $w$'nin normal biçiminde $n$ kararlı harf vardır. $n \geq 1$ için bu normal biçim $1$ değildir.
:::

İlk iddiaya **Britton lemması** (Britton's lemma) denir. Bir kelimenin $1$ olup olmadığına karar verir: kıstırma bulunduğu sürece kıstırmaları kaldırın. Bunun için $C_i$ ve $D_i$'ye ait olmayı belirleyen bir test gerekir.

::: example ex:bsth-not-one (BS(2, 3) içinde bir kelime)
$w = tat^{-1}\,a\,ta^{-1}t^{-1}\,a^{-1}$, $BS(2, 3)$ içinde bir kelime olsun; burada $C = \langle a^2 \rangle$ ve $D = \langle a^3 \rangle$. Bir kıstırma için $a^{\pm 1} \in C$ ya da $a \in D$ gerekirdi. Her ikisi de yanlıştır, bu yüzden $w$ indirgenmiştir ve $w \neq 1$ olur.
:::

Şimdi Bölüm 1'deki bir örneği tamamlayabiliriz.

::: proposition prop:bsth-not-hopfian (BS(2, 3) Hopf özellikli değildir) {lean="none: no Mathlib theorem about these groups"}
$a \mapsto a^2$, $t \mapsto t$ dönüşümü, $BS(2, 3)$'ten kendisine giden, örten ama birebir olmayan bir homomorfizma verir. Bu yüzden $BS(2, 3)$ Hopf özellikli değildir ve rezidüel sonlu değildir.
:::

::: proof
Bağıntı korunur, çünkü $ta^4t^{-1} = a^6$. Görüntü $t$'yi, $a^2$'yi ve $ta^2t^{-1} = a^3$'ü, dolayısıyla $a$'yı da içerir. @ex:bsth-not-one içindeki $w = [tat^{-1}, a]$ kelimesi $[ta^2t^{-1}, a^2] = [a^3, a^2] = 1$ elemanına gider, ama $w \neq 1$. Sonlu üreteçli rezidüel sonlu bir grup, @thm:wmet-malcev gereğince Hopf özelliklidir.
:::

::: example ex:bsth-lamplighter (Lambacı grubu sonlu sunumlu değildir)
$a_i = t^iat^{-i}$ olsun. $L_2$ grubunun üreteçleri $a, t$, bağıntı sözcükleri $a^2$ ve $[a_i, a_j]$'dir (@def:wmet-lamplighter). $L_2$'nin sonlu sunumlu olduğunu varsayalım. @prop:wmet-fp-generators gereğince bu bağıntı sözcüklerinin sonlu sayıda olanı yeterlidir. Demek ki öyle bir $N \geq 1$ vardır ki $L_2$, bağıntı sözcükleri $a^2$ ile $|i - j| \leq N$ koşulunu sağlayan $i, j$ için $[a_i, a_j]$ olan $G_N$ grubudur.

$B$, tabanı $a_0, \dots, a_N$ olan $(\mathbb{Z}/2)^{N+1}$ grubu olsun ve $i < N$ için $\varphi(a_i) = a_{i+1}$ olsun. Bu, $C = \langle a_0, \dots, a_{N-1} \rangle$ grubundan $D = \langle a_1, \dots, a_N \rangle$ grubuna bir izomorfizmadır. $B *_\varphi$ HNN genişlemesi $G_N$'dir, çünkü onun içinde $i \leq N$ için $a_i = t^ia_0t^{-i}$ olur. $L_2$ içinde $a_{N+1} = ta_Nt^{-1}$ elemanı $a_0$ ile değişmelidir. Ama $[a_{N+1}, a_0] = ta_Nt^{-1} \, a_0 \, ta_Nt^{-1} \, a_0$ kelimesi $B *_\varphi$ içinde indirgenmiştir, çünkü $a_N \notin C$ ve $a_0 \notin D$. Bu yüzden $1$ değildir; bu bir çelişkidir.
:::

## Ağaç

$T$, köşeleri $gA$ yan kümeleri, ayrıtları $gD$ yan kümeleri olan çizge olsun; burada $gD$, $gA$'da başlar ve $gtA$'da biter. $A *_\varphi$ grubu $T$ üzerinde soldan etki eder ve bölüm çizgesi bir ilmektir. $A$'da başlayan ayrıtlar, $a \in A$ olmak üzere $aD$ yan kümeleridir. $A$'da biten ayrıtlar $at^{-1}D$ yan kümeleridir ve yalnızca $aC$'ye bağlıdır. @eq:bsth-word biçiminde bir kelime, bu çizgede $A$'dan başlayan bir yoldur ve yol tam kıstırmalarda, yalnızca oralarda geri döner. Demek ki @thm:bsth-britton, $T$'nin bir ağaç olduğunu söyler. Aşağıdaki @thm:bsth-graph-tree, bütün gruplar çizgeleri için ayrıntıları verir.

::: example ex:bsth-bs-tree (Baumslag-Solitar gruplarının ağaçları)
$BS(m, n)$'nin ağacında her köşede başlayan $|n|$ ve biten $|m|$ ayrıt vardır. @ex:bsth-not-one içindeki kelime, $BS(2, 3)$'ün ağacının $4$ ayrıtından geçer ve hiç geri dönmez (@fig:bsth-britton).

$BS(1, 2)$ için köşe derecesi $3$'tür ve her köşede tek bir ayrıt biter. Bu yüzden indirgenmiş bir yol önce geriye, sonra ileriye gider ve herhangi iki köşeden çıkan geriye doğru ışınlar buluşur. Hepsi $T$'nin aynı ucuna aittir. Grup bu ucu sabit bırakır ve hiçbir köşeyi sabit bırakmaz.
:::

::: figure fig:bsth-britton {fig=g17-bsth-britton width=0.95}
$BS(2, 3)$'ün ağacının $A = \langle a \rangle$ köşesi yakınındaki kısmı. Her köşede üç ok başlar ve iki ok biter. Kalın yol $tat^{-1}ata^{-1}t^{-1}a^{-1}$ kelimesine aittir.
:::

::: example ex:bsth-surface-handle (Ayırmayan bir eğri)
$M_2$ yüzeyini @fig:bsth-surface içindeki $a$ eğrisi boyunca kesin. $[a, b][c, d] = 1$ bağıntısı $bab^{-1} = [c, d]a$ olduğunu söyler. Demek ki $\pi_1(M_2)$, $F(a, c, d)$ serbest grubunun, kararlı harfi $b$ olan ve $C = \langle a \rangle$ ile $D = \langle [c, d]a \rangle$ alınarak elde edilen HNN genişlemesidir. Kesilmiş yüzeyin sınır çemberleri $a$ ve $[c, d]a$'dır.
:::

::: check chk:bsth-hnn
1. $t^{-1}a^2ta^{-1}$, $BS(2, 3)$ içinde indirgenmiş midir? $1$ midir? Peki ya $ta^2t^{-1}a^{-3}$?
2. $C = D = \langle a \rangle$ olan $\mathbb{Z}^2 = \langle a \rangle *_{\mathrm{id}}$ HNN genişlemesinin ağacını betimleyin.
3. @ex:bsth-lamplighter içindeki $G_N$ grubunun ağacında köşe dereceleri nelerdir?
:::
