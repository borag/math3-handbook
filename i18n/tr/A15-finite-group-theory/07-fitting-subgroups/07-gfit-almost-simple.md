---
title: "Hemen hemen basit gruplar"
source: content/A15-finite-group-theory/07-fitting-subgroups/07-gfit-almost-simple.md
source_hash: "5ad56555"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_5$ grubu $\operatorname{Aut}(A_5)$'e gömülür, çünkü genelleştirilmiş Fitting alt grubu $A_5$'tir. Birçok grup aynı biçimde bir basit grup ile onun otomorfizma grubu arasında yer alır. Bu kısımda orada ne kadar yer olduğunu buluyoruz. En iyi örnek, beklenenden fazla otomorfizması olan $S_6$'dır.

## Basit bir grup ile otomorfizmaları arasında

$T$ bir grup ve $c_t$, $T$'nin $x \mapsto txt^{-1}$ eşlemesi olsun. $c_t$ iç otomorfizmaları $\operatorname{Inn}(T)$ grubunu oluşturur. $\alpha \in \operatorname{Aut}(T)$ için şu geçerlidir:
$$
\alpha \, c_t \, \alpha^{-1} = c_{\alpha(t)} ,
$$ {#eq:gfit-inner-conjugate}
dolayısıyla $\operatorname{Inn}(T)$, $\operatorname{Aut}(T)$'de normaldir. $\operatorname{Out}(T) = \operatorname{Aut}(T)/\operatorname{Inn}(T)$ bölüm grubuna $T$'nin **dış otomorfizma grubu** (outer automorphism group) denir. İç olmayan bir otomorfizmaya dış denir. $Z(T) = 1$ ise $t \mapsto c_t$, $T$'den $\operatorname{Inn}(T)$'ye bir izomorfizmadır.

::: definition def:gfit-almost-simple (Hemen hemen basit grup) {lean="none: not in Mathlib"}
$G$ sonlu bir grup olsun. $G$, $\operatorname{Inn}(T) \le H \le \operatorname{Aut}(T)$ olan bir $H$ grubuna izomorf olacak biçimde, değişmeli olmayan basit bir $T$ grubu varsa $G$'ye **hemen hemen basit grup** (almost simple group) denir.
:::

Buna $\operatorname{Aut}(T)$'ye bakmadan, $G$'nin içinde karar verilebilir.

::: proposition prop:gfit-almost-simple (Hemen hemen basit gruplar için test) {lean="none: Mathlib has no generalized Fitting subgroup"}
Sonlu bir $G$ grubu, ancak ve ancak $F^*(G)$ değişmeli olmayan basit bir grup ise hemen hemen basittir. Bu durumda tanımdaki $T$ grubu $F^*(G)$'ye izomorftur.
:::

::: proof
$S = F^*(G)$ basit olsun ve değişmeli olmasın. @thm:gfit-bender gereğince $C_G(S)$ merkezleyeni $S$'nin içindedir, dolayısıyla $Z(S) = 1$'dir. @eq:gfit-action gereğince eşleme, $G$'yi $\operatorname{Aut}(S)$'ye gömer ve $S$'yi $\operatorname{Inn}(S)$ üzerine gönderir. Demek ki $G$, $T = S$ ile hemen hemen basittir.

Tersine, $I = \operatorname{Inn}(T) \cong T$ olmak üzere $I \le G \le \operatorname{Aut}(T)$ olsun. $\alpha$ bütün $c_t$'lerle değişmeliyse @eq:gfit-inner-conjugate gereğince $c_{\alpha(t)} = c_t$ olur. $Z(T) = 1$ olduğundan bu, her $t$ için $\alpha(t) = t$ demektir. Demek ki $C_G(I) = 1$'dir. $I$ grubu normal ve basittir, dolayısıyla $G$'nin bir bileşenidir. Öteki bileşenler ve $F(G)$, @thm:gfit-layer ve @eq:gfit-ef gereğince $I$ ile değişmelidir. Demek ki bunlar $1$'dir ve $F^*(G) = I$ olur.
:::

$n \ge 5$ için $A_n$ ve $S_n$ grupları hemen hemen basittir. $A_5 \times \mathbb{Z}/2$ grubu değildir, çünkü kendi genelleştirilmiş Fitting alt grubudur. $\operatorname{Out}(T)$ ne kadar büyüktür? Schreier 1926'da, her sonlu basit $T$ grubu için $\operatorname{Out}(T)$ grubunun çözülebilir olduğu sanısını ortaya attı. Buna **Schreier sanısı** denir. Doğrudur, ama bilinen ispat sonlu basit grupların sınıflandırılmasından geçer. Liste alınır ve üzerindeki her $T$ grubu için $\operatorname{Out}(T)$ hesaplanır [@smith2018]. Bunu ispatlamıyoruz. Kısım 7.8'de kullandığımızda bir varsayım olacaktır.

## Basit bir grubun kuvvetleri

@cor:gfit-socle gereğince $F(G) = 1$ olan bir grubun kaidesi basit grupların bir çarpımıdır. Bu yüzden $T^k = T \times \dots \times T$'nin otomorfizmalarını da istiyoruz. Bazıları açıktır: her koordinata $T$'nin bir otomorfizmasını uygulayabilir ve koordinatları permüte edebiliriz.

::: theorem thm:gfit-power (Bir kuvvetin otomorfizmaları) {lean="none: not in Mathlib"}
$T$, değişmeli olmayan sonlu bir basit grup ve $k \ge 1$ olsun. O zaman
$$
\operatorname{Aut}(T^k) \cong \operatorname{Aut}(T) \wr S_k \quad \text{ve} \quad \operatorname{Out}(T^k) \cong \operatorname{Out}(T) \wr S_k .
$$ {#eq:gfit-power}
:::

::: proof
$T_i \le T^k$, $i$ numaralı koordinat dışında $1$ olan elemanların grubu olsun. $T^k$'nin $T_i$ içindeki bir normal alt grubu $T_i \cong T$'de normaldir. Demek ki $T_i$, $T^k$'nin bir minimal normal alt grubudur.

Başka yoktur. $M$ bir minimal normal alt grup olsun ve $m \in M$'nin bir $m_i \ne 1$ koordinatı olsun. $Z(T) = 1$ olduğundan $m_i$ ile değişmeli olmayan bir $t \in T_i$ vardır. $[m, t]$'nin yalnızca $i$ numaralı koordinatı $1$ değildir, dolayısıyla $1 \ne [m, t] \in M \cap T_i$ olur. $M$ ve $T_i$'nin ikisi de minimaldir, dolayısıyla $M = T_i$'dir.

Şimdi $\alpha \in \operatorname{Aut}(T^k)$ olsun. $\alpha$ minimal normal alt grupları permüte eder, dolayısıyla bir $\sigma \in S_k$ için $\alpha(T_i) = T_{\sigma(i)}$ olur. $\pi_\sigma$, @eq:sdp-shuffle içindeki gibi, $i$ numaralı yerdeki elemanı $\sigma(i)$ numaralı yere taşıyan otomorfizma olsun. O zaman $\pi_\sigma^{-1}\alpha$ her $T_i$'yi kendisine gönderir. Demek ki $i$ numaralı koordinatta bir $\alpha_i \in \operatorname{Aut}(T)$ ile etki eder. $\operatorname{Aut}(T^k)$'nin $\operatorname{Aut}(T)^k$ alt grubundadır.

Böylece $\operatorname{Aut}(T^k)$, $\operatorname{Aut}(T)^k$ ile bütün $\pi_\sigma$'ların grubunun çarpımıdır. Bu iki grup $1$'de kesişir. $\pi_\sigma$ ile eşleme $(\alpha_1, \dots, \alpha_k)$'nin elemanlarını $\sigma$'ya göre taşır. Demek ki grup, @def:sdp-wreath tanımındaki çelenk çarpımdır.

$T^k$'nin iç otomorfizmaları $\operatorname{Aut}(T)^k$'nin $\operatorname{Inn}(T)^k$ normal alt grubunu oluşturur. Buna göre bölüm grubunu alırız ve koordinatlar üzerinde $S_k$ ile birlikte $\operatorname{Out}(T)^k$'yi elde ederiz.
:::

İspat $T$'nin değişmeli olmadığını yalnızca bir kez, $Z(T) = 1$ olarak kullanır. $T = \mathbb{Z}/2$ ve $k = 2$ için teorem yanlıştır: $\operatorname{Aut}(V_4)$'ün mertebesi 6'dır, ama $\operatorname{Aut}(\mathbb{Z}/2) \wr S_2$'nin mertebesi 2'dir.

## Simetrik grupların otomorfizmaları

$S_n$'nin her otomorfizması iç midir? Bir iç otomorfizma transpozisyonları transpozisyonlara gönderir. Sıradaki lemma bu özelliğin yettiğini söyler. İkinci kısmı, $A_n$ ve 3-devirler için aynı ifadedir.

::: lemma lem:gfit-transpositions (Transpozisyonlar ve 3-devirler) {lean="none: not in Mathlib"}

1. $n \ge 3$ olsun ve $\alpha$, $S_n$'nin, transpozisyonları transpozisyonlara gönderen bir otomorfizması olsun. O zaman $\alpha$ içtir.
2. $n \ge 4$ olsun ve $\alpha$, $A_n$'nin, 3-devirleri 3-devirlere gönderen bir otomorfizması olsun. O zaman bütün $x \in A_n$ için $\alpha(x) = gxg^{-1}$ olan bir $g \in S_n$ vardır.
:::

::: proof
*Madde 1.* $2 \le i \le n$ için $t_i = \alpha((1\ i))$ olsun. $i \ne j$ için $(1\ i)$ ve $(1\ j)$ transpozisyonları birbiriyle değişmeli değildir, dolayısıyla $t_i$ ile $t_j$'nin tam olarak bir ortak noktası vardır. $t_2 = (a\ b_2)$ ve $t_3 = (a\ b_3)$ olsun. Bütün $t_i$'lerin $a$'yı içerdiğini öne sürüyoruz. $t_i$ içermiyorsa $(b_2\ b_3) = t_2t_3t_2$ olmak zorundadır. Ama bu $\alpha((1\ 2)(1\ 3)(1\ 2)) = \alpha((2\ 3))$'tür ve $(1\ i) \ne (2\ 3)$'tür. Demek ki her $i$ için $t_i = (a\ b_i)$'dir ve $a, b_2, \dots, b_n$ noktaları birbirinden farklıdır. $g(1) = a$ ve $g(i) = b_i$ olsun. O zaman $\alpha$ ile $g$'yle eşleme bütün $(1\ i)$'lerde aynıdır. Bunlar $S_n$'yi üretir, çünkü $(i\ j) = (1\ i)(1\ j)(1\ i)$'dir ve @prop:alt-transpositions-generate geçerlidir.

*Madde 2.* $3 \le i \le n$ için $x_i = (1\ 2\ i)$ ve $y_i = \alpha(x_i)$ olsun. $i \ne j$ için $x_ix_j = (1\ i)(2\ j)$'dir, dolayısıyla $y_iy_j$'nin mertebesi 2'dir. İki $y, z$ 3-devrinin çarpımının mertebesi ne zaman 2'dir? Ortak noktaları yoksa çarpımın mertebesi 3'tür. Bir ortak noktaları varsa çarpım bir 5-devirdir. Üç noktaları da aynıysa çarpım $1$ ya da bir 3-devirdir. Demek ki iki ortak noktaları vardır. Şimdi $(a\ b\ c)(a\ b\ d) = (a\ c)(b\ d)$'nin mertebesi 2'dir, $(a\ b\ c)(b\ a\ d) = (a\ d\ c)$'ninki ise değildir. Demek ki hem $y$'nin hem $z$'nin $a$'yı $b$'ye gönderdiği $a, b$ noktaları vardır.

$y_3 = (a\ b\ c_3)$ ve $y_4 = (a\ b\ c_4)$ olsun. Her $i$ için $y_i$'nin $a$'yı $b$'ye gönderdiğini öne sürüyoruz. Bir $i \ge 5$ için $y_i$'nin bunu yapmadığını varsayalım. $y_3$ ile karşılaştırın: $y_i$, $b$'yi $c_3$'e ya da $c_3$'ü $a$'ya gönderir. $y_4$ ile karşılaştırın: $y_i$, $b$'yi $c_4$'e ya da $c_4$'ü $a$'ya gönderir. $c_3 \ne c_4$ olduğundan ne $b$'yi iki noktaya birden ne de iki noktayı birden $a$'ya gönderebilir. Demek ki $c_3, c_4$'ten biri $b$'nin görüntüsüdür ve öteki $a$'ya gider. O zaman $y_i$, $a, b, c_3, c_4$ dört noktasını yerinden oynatır ve bu bir 3-devir için olanaksızdır.

Demek ki her $i$ için $y_i = (a\ b\ c_i)$'dir. $g(1) = a$, $g(2) = b$ ve $g(i) = c_i$ olsun. O zaman $\alpha$ ile $g$'yle eşleme bütün $x_i$'lerde aynıdır. $x_i$'ler $A_n$'yi üretir. Gerçekten de her çift permütasyon, $(1\ i)$ transpozisyonlarından çift sayıda olanın bir çarpımıdır, dolayısıyla $(1\ i)(1\ j)$ elemanlarının bir çarpımıdır. $i \ge 3$ için $(1\ i)(1\ 2) = x_i$ ve $i, j \ge 3$ için $(1\ i)(1\ j) = (1\ i)(1\ 2) \cdot (1\ 2)(1\ j) = x_ix_j^{-1}$'dir. Son olarak $(1\ 2)(1\ j) = x_j^{-1}$'dir.
:::

Demek ki hangi otomorfizmaların transpozisyonlar sınıfını yerinden oynattığını soruyoruz. Bir otomorfizma, mertebesi 2 olan elemanların bir sınıfını, mertebesi 2 olan elemanların aynı büyüklükteki bir sınıfına gönderir.

::: theorem thm:gfit-aut-symmetric ($S_n$'nin otomorfizmaları) {lean="none: not in Mathlib"}
$n \ne 2$ ve $n \ne 6$ olsun. O zaman $g \mapsto c_g$, $S_n$'den $\operatorname{Aut}(S_n)$'ye bir izomorfizmadır.
:::

::: proof
$n = 1$ için iki grup da $1$'dir. $n \ge 3$ olsun. $(i\ j)$ ile değişmeli olan bir eleman $\{i, j\}$ kümesini kendisine gönderir. Bu bütün ikililer için geçerliyse eleman her $i$ için $\{i, j\} \cap \{i, k\} = \{i\}$'yi sabit bırakır. Demek ki $Z(S_n) = 1$'dir ve $g \mapsto c_g$ dönüşümü birebirdir.

$\alpha$, $S_n$'nin bir otomorfizması olsun. Transpozisyonları, mertebesi 2 olan elemanların bir sınıfı üzerine, yani $2m \le n$ olan bir $m \ge 1$ için $m$ ayrık transpozisyonun çarpımları üzerine gönderir. Büyüklükleri @prop:alt-class-size ile karşılaştırıyoruz:
$$
\frac{n(n-1)}{2} = \frac{n!}{2^m \, m! \, (n-2m)!} , \quad \text{yani} \quad (n-2)(n-3) \cdots (n-2m+1) = 2^{m-1} \, m! .
$$ {#eq:gfit-class-sizes}
$m \ge 2$ olduğunu varsayalım. Sol yan ardışık $2m - 2$ tam sayının çarpımıdır ve sonuncusu $n - 2m + 1 \ge 1$'dir. Demek ki en az $(2m-2)!$'dir.

- $m = 2$ için $(n-2)(n-3) = 4$ gerekir. Ardışık iki pozitif tam sayının çarpımları $2, 6, 12, \dots$'dir, dolayısıyla bu olanaksızdır.
- $m = 3$ için $(n-2)(n-3)(n-4)(n-5) = 24$ gerekir. Bu $n = 6$ için geçerlidir ve daha büyük $n$ için sol yan daha büyüktür. $n = 6$'yı dışlamıştık.
- $m \ge 4$ için $(2m-2)! > 2^{m-1}m!$'dir. $m = 4$ için bu $720 > 192$'dir. $m$'den $m + 1$'e geçerken sol yan $2m(2m-1)$ ile, sağ yan ise yalnızca $2(m+1)$ ile çarpılır. Demek ki çözüm yoktur.

Böylece $m = 1$'dir ve @lem:gfit-transpositions gereğince $\alpha$ içtir.
:::

$n = 2$ durumu küçük bir istisnadır, çünkü $S_2$ değişmelidir ve yalnızca aşikâr otomorfizması vardır. $n = 6$ durumu ise gerçek bir istisnadır. 15 transpozisyonun sınıfı ile üç transpozisyonun 15 çarpımının sınıfı aynı büyüklüktedir ve bir otomorfizma onların yerlerini değiştirir.

## $S_6$'nın dış otomorfizması

$S_6$'nın altı şey üzerinde etki etmesinin ikinci bir yoluna gerek duyuyoruz. Burada Sylvester'ın adları işe yarar. *Duad*, altı noktanın bir ikilisidir ve 15 duad vardır. *Sintem*, üç ayrık duaddan oluşan bir kümedir, dolayısıyla noktaların bir eşleştirilmesidir. $12|34|56$ yazarız. $5 \cdot 3 = 15$ sintem vardır. Her duadı tam olarak bir kez içeren beş sintemden oluşan bir kümeye **sintematik total** (synthematic total) denir. Beş turda birbiriyle birer kez oynayan altı takım düşünün. $1, \dots, 6$ noktaları için bir total şudur:
$$
12|34|56, \quad 13|25|46, \quad 14|26|35, \quad 15|24|36, \quad 16|23|45 .
$$ {#eq:gfit-total}

::: theorem thm:gfit-s6 ($S_6$'nın dış otomorfizması) {lean="none: not in Mathlib"}
Tam olarak altı total vardır. $S_6$'nın onlar üzerindeki etkisi, $S_6$'dan altı totalin bütün permütasyonlarının grubuna bir izomorfizma verir. Totalleri numaralandırır ve $S_6$'nın bir $\varphi$ otomorfizmasını elde ederiz. Bu otomorfizma transpozisyonları üç ayrık transpozisyonun çarpımlarına gönderir, dolayısıyla iç değildir. Üstelik
$$
|\operatorname{Aut}(S_6) : \operatorname{Inn}(S_6)| = 2 \quad \text{ve} \quad |\operatorname{Aut}(S_6)| = 1440 .
$$ {#eq:gfit-aut-s6}
:::

Önce totalleri sayıyoruz: iki ayrık sintem bir total belirler. Sonra bir transpozisyonun totallere ne yaptığına bakıyoruz. Gerisi $S_6$'nın normal alt gruplarından ve sınıflarının büyüklüklerinden çıkar.

::: proof
*Adım 1: ayrık sintemler.* Ortak duadı olmayan iki sinteme ayrık diyelim. Bir duad üç sintemin içindedir. İki sintemin iki ortak duadı varsa bunlar eşittir. Demek ki bir $s$ sinteminin $3 \cdot 2 = 6$ başka sintemle tam olarak bir ortak duadı vardır ve $15 - 1 - 6 = 8$ sintemden ayrıktır.

*Adım 2: iki ayrık $s$, $s'$ sintemi tam olarak bir totalin içindedir.* Noktaları $s$ ve $s'$'nün altı duadıyla birleştirin. Her noktada her türden bir duad vardır, dolayısıyla uzunluğu çift sayı olan kapalı yollar elde ederiz. Uzunluğun 2 olması ortak bir duad demek olurdu. Demek ki uzunluklar en az 4'tür ve tek olanak bir altıgendir. Noktaları onun çevresinde, $s = 12|34|56$ ve $s' = 23|45|16$ olacak biçimde numaralandırıyoruz.

Geriye dokuz duad kalır: $14$, $25$, $36$ uzun köşegenleri ve $13$, $35$, $15$, $24$, $46$, $26$ kısa köşegenleri. $s$ ve $s'$'yü içeren bir total, bu dokuz duadın her birini bir kez kullanan üç sintem daha içerir. Bu üç sintemden birinin iki uzun köşegen içerdiğini varsayalım. O zaman bu sintem $14|25|36$'dır ve öteki ikisini kısa köşegenler vermek zorundadır. Bu olanaksızdır, çünkü her kısa köşegen numarası tek sayı olan iki noktayı ya da numarası çift sayı olan iki noktayı birleştirir ve numarası tek sayı olan üç nokta vardır. Demek ki üç sintemin her biri bir uzun, iki kısa köşegen içerir. Bu, geriye yalnızca şunları bırakır:
$$
14|26|35, \quad 25|13|46, \quad 36|15|24 ,
$$ {#eq:gfit-three-synthemes}
çünkü $14$ için öteki olanaklı eşler, uzun köşegenli $25|36$ ile $s'$'nün ve $s$'nin duadlarını içeren $23|56$'dır. $25$ ve $36$'nın eşlerini de aynı biçimde buluruz. @eq:gfit-three-synthemes içindeki üç sintem dokuz duadın her birini bir kez kullanır. Demek ki $s$ ve $s'$ ile birlikte bir total oluştururlar ve bu tek totaldir.

*Adım 3: altı total.* Bunları @fig:gfit-totals gösterir. Ayrık sintemlerden oluşan $15 \cdot 8 = 120$ sıralı ikili vardır. Her total bunların $5 \cdot 4 = 20$ tanesini içerir ve her ikili tam olarak bir totalin içindedir. Demek ki totallerin sayısı $120/20 = 6$'dır.

*Adım 4: $\tau = (1\ 2)$'nin etkisi.* $X$ bir total olsun. $X$, $1$ ile $2$'nin eşleşmediği bir $s'$ sintemi içerir, dolayısıyla $s' = 1a|2b|cd$'dir. O zaman $\tau$, $s'$'yü $1b|2a|cd$'ye gönderir. Bu başka bir sintemdir ve $s'$ ile $cd$ duadı ortaktır. Bir totalin iki farklı sintemi ayrıktır, dolayısıyla $\tau(s') \notin X$ ve $\tau(X) \ne X$ olur. Demek ki $\tau$ hiçbir totali sabit bırakmaz. $\tau^2 = 1$ olduğundan altı total üzerinde üç ayrık transpozisyonun bir çarpımı olarak etki eder.

*Adım 5: etki sadıktır.* Çekirdek, $S_6$'nın $\tau$'yu içermeyen bir normal alt grubudur. @cor:alt-normal-sn gereğince $1$ ya da $A_6$'dır. $\rho = (1\ 2)(3\ 4) \in A_6$'yı ve $15|26|34$'ü içeren bir $X$ totalini alın. O zaman $\rho$ bu sintemi $25|16|34$'e gönderir; bu ondan farklıdır ve onunla $34$ duadı ortaktır. Adım 4'teki gibi $\rho(X) \ne X$ elde ederiz. Demek ki çekirdek $A_6$ değildir, dolayısıyla $1$'dir. Altı totalin bütün permütasyonlarının grubunun mertebesi $720 = |S_6|$'dır. Demek ki etki bir izomorfizmadır. Totallerin bir numaralandırması bu grubu $S_6$ ile özdeşleştirir ve $\varphi$'yi elde ederiz. Bir iç otomorfizma $\tau$'yu bir transpozisyona gönderir, dolayısıyla Adım 4 gereğince $\varphi$ iç değildir.

*Adım 6: indeks 2'dir.* $S_6$'da mertebesi 2 olan elemanlar üç sınıf oluşturur: 15 transpozisyon, iki ayrık transpozisyonun 45 çarpımı ve üç ayrık transpozisyonun 15 çarpımı. Bir otomorfizma bu sınıfları permüte eder ve büyüklüğü 45 olan sınıfı korur. Adım 4 gereğince $\varphi$ öteki ikisinin yerlerini değiştirir. $\alpha$ herhangi bir otomorfizma olsun. Transpozisyonları transpozisyonlara gönderiyorsa @lem:gfit-transpositions gereğince içtir. Göndermiyorsa $\varphi\alpha$ transpozisyonları transpozisyonlara gönderir. Demek ki $\varphi\alpha$ içtir ve $\alpha \in \varphi^{-1}\operatorname{Inn}(S_6)$'dır. Böylece $\operatorname{Inn}(S_6) \cong S_6$'nın tam olarak iki yan kümesi vardır ve $|\operatorname{Aut}(S_6)| = 2 \cdot 720$'dir.
:::

::: figure fig:gfit-totals {fig=a15-gfit-totals width=1.0}
$1, \dots, 6$ noktalarının altı totali. Her panelde beş sintem beş farklı çizgi biçimindedir. Kalın çizgiler, $12$ duadını içeren sintemdir. Bu sintem her sütunun iki panelinde aynıdır ve $(1\ 2)$ bu iki totalin yerlerini değiştirir.
:::

::: example ex:gfit-totals (Üç görüntü)
@fig:gfit-totals birinci sütunda $X_1, X_2$, ikincide $X_3, X_4$ ve üçüncüde $X_5, X_6$ totallerini gösterir. $(1\ 2)$ transpozisyonu her sütundaki iki totalin yerlerini değiştirir, dolayısıyla $\varphi((1\ 2)) = (1\ 2)(3\ 4)(5\ 6)$'dır. Aynı numaralarla $\varphi((1\ 2)(3\ 4)(5\ 6)) = (1\ 2)$'dir. $(1\ 2\ 3)$ 3-devri $(1\ 4\ 5)(2\ 6\ 3)$ olur, dolayısıyla $\varphi$, uzunluğu 3 olan 40 devir ile iki ayrık 3-devrin 40 çarpımının da yerlerini değiştirir. Program 720 elemanın hepsinin görüntülerini hesaplar. Ayrıca $\varphi$'nin, uzunluğu 6 olan 120 devir ile, bir 3-devir ve ondan ayrık bir transpozisyonun 120 çarpımının yerlerini değiştirdiğini ve öteki sınıfların her birini koruduğunu bulur.
:::

$H$ bir totalin sabitleyeni olsun. $S_6$'daki indeksi 6'dır ve $S_5$'e izomorftur. Adım 4 gereğince hiçbir transpozisyon içermez. Demek ki bir noktanın sabitleyeni değildir; üstelik altı nokta üzerinde geçişlidir. Gerçekten de $j < 6$ noktalı bir yörüngesi olan bir alt grubun en çok $j! \, (6-j)!$ elemanı vardır. Bu, $j = 1$ ve $j = 5$ dışında 120'den küçüktür ve o iki durumda alt grup bir noktanın sabitleyeni olurdu.

## $A_6$'nın üzerindeki gruplar

::: example ex:gfit-a6 ($A_6$ ile otomorfizma grubu arasındaki gruplar)
$A = \operatorname{Aut}(A_6)$ olsun. $S_6$ grubu $A_6$ üzerinde eşlemeyle etki eder ve $1$ dışında hiçbir eleman birim dönüşüm olarak etki etmez. $S_6$'nın $\varphi$ otomorfizması $A_6$'yı kendisine gönderir, çünkü $A_6$, indeksi 2 olan tek alt gruptur (@cor:alt-normal-sn).

$A_6$'da mertebesi 3 olan elemanlar, 40'ar elemanlı iki sınıf oluşturur: 3-devirler ve iki ayrık 3-devrin çarpımları. Demek ki $A_6$'nın bir otomorfizması iki sınıfı korur ya da yerlerini değiştirir. Koruyorsa $S_6$'nın bir elemanıyla eşlemedir (@lem:gfit-transpositions). $\varphi$ onların yerlerini değiştirdiğinden (@ex:gfit-totals) $S_6$'nın $A$'daki indeksi 2'dir ve $|A| = 1440$'tır.

Uzunluğu 5 olan 144 devir de $A_6$'da 72'şer elemanlı iki sınıf oluşturur (@prop:alt-class-split). Bir transpozisyonla eşleme bunların yerlerini değiştirir. Demek ki $A$, iki sınıf çifti üzerinde etki eder ve bir $A \to \mathbb{Z}/2 \times \mathbb{Z}/2$ homomorfizması elde ederiz. Bu homomorfizma örtendir, çünkü transpozisyon yalnızca ikinci çifti, $\varphi$ ise birincisini yerinden oynatır. Çekirdeğin indeksi 4'tür ve çekirdek, indeksi yine 4 olan $\operatorname{Inn}(A_6)$'yı içerir. Demek ki $\operatorname{Out}(A_6) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$'dir.

Böylece $A_6$ ile $A$ arasında mertebesi 720 olan tam olarak üç grup vardır. $S_6$ grubu, mertebesi 3 olan elemanların iki sınıfını korur. İkinci grup 5-devirlerin iki sınıfını korur, üçüncüsü ise iki çiftin ikisinde de sınıfların yerlerini değiştirir. Bunlar $\mathrm{PGL}_2(9)$ ve $M_{10}$ olarak bilinir; bunu burada ispatlamıyoruz. Program $A_6$ dışındaki elemanların mertebelerini listeler, bkz. @fig:gfit-almost-simple. $M_{10}$'da $A_6$ dışındaki hiçbir elemanın mertebesi 2 değildir. Demek ki $M_{10}$, $A_6$'nın mertebesi 2 olan bir grupla yarı direkt çarpımı değildir.
:::

::: figure fig:gfit-almost-simple {fig=a15-gfit-almost-simple width=0.8}
$A_6$ ile otomorfizma grubu arasındaki beş grup. Her çizgi indeksin 2 olduğunu gösterir. Ortadaki üç grubun her birinin altında, $A_6$ dışındaki elemanlarının mertebeleri vardır.
:::

Resimdeki beş grubun hepsi, $F^* \cong A_6$ ile hemen hemen basittir. $\operatorname{Out}(A_6)$ grubu, Schreier sanısının söylediği gibi çözülebilirdir. $n \ge 5$ olan öteki $A_n$ alterne grupları için mertebesi 2'dir. Bu, @lem:gfit-transpositions lemmasının ikinci kısmından ve mertebesi 3 olan elemanların bir sayımından çıkar. @exr:gfit-aut-a5 alıştırmasında $n = 5$ durumunu siz yapacaksınız.

::: check chk:gfit-almost-simple
1. $S_5$, $S_5 \times \mathbb{Z}/2$, $A_5 \wr \mathbb{Z}/2$ ve $S_6$ gruplarından hangileri hemen hemen basittir?
2. $\operatorname{Aut}(A_5)$ grubunun mertebesi 120'dir. $\operatorname{Aut}(A_5 \times A_5)$'in mertebesini bulun.
3. $12|34|56$ sintemi iki totalin içindedir. Biri @eq:gfit-total içindekidir. Ötekini bulun.
:::
