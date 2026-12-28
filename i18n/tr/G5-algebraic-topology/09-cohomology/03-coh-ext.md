---
title: "Serbest çözülümler, Ext ve Tor"
source: content/G5-algebraic-topology/09-cohomology/03-coh-ext.md
source_hash: "58390bda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım $\operatorname{Ext}(A, G)$ ve $\operatorname{Tor}(A, G)$ gruplarını, $A$'nın serbest gruplarla bir sunumundan kurar. Bunlar Kısım 9.2'deki $\sigma + \tau$ sınıfı gibi etkileri ölçer.

## Serbest çözülümler

::: definition def:coh-resolution (Serbest çözülüm)
$A$ bir değişmeli grup olsun. $F_0$ ve $F_1$ serbest Abel grupları olmak üzere, bir
$$ 0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0 $$ {#eq:coh-resolution}
tam dizisine $A$ için bir **değişmeli grubun serbest çözülümü** (free resolution of an abelian group) denir.
:::

::: lean def:coh-resolution
:::

$n \ge 1$ olan $\mathbb{Z}/n$ devirli grubu için $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisi bir serbest çözülümdür; @fig:coh-resolution onu $n = 3$ için gösterir.

Her değişmeli grubun bir serbest çözülümü vardır. $F_0$, $A$'nın elemanları üzerinde serbest olsun ve $q$ her taban elemanını adını taşıdığı elemana göndersin (@prop:modh-quotient-of-free). Çekirdeği $F_1$, @thm:fab-subgroup-free teoremini herhangi ranklı serbest Abel gruplarına genişleten sıradaki önerme gereğince serbesttir.

::: proposition prop:coh-subgroup-free (Serbest Abel gruplarının alt grupları serbesttir) {lean="none: Mathlib has this result only for free abelian groups of finite rank"}
Serbest bir Abel grubunun her alt grubu serbesttir.
:::

::: proof
$F$, bir $(e_i)_{i \in I}$ tabanıyla serbest olsun ve $H \subseteq F$ bir alt grup olsun. $J \subseteq I$ için $F_J$, $i \in J$ olan $e_i$'lerin gerdiği alt grup ve $H_J = H \cap F_J$ olsun. $P$, $J \subseteq I$ ve $B$, $H_J$'nin bir tabanı olmak üzere $(J, B)$ ikililerinin kümesi olsun. $P$'yi, $J \subseteq J'$ ve $B \subseteq B'$ olduğunda $(J, B) \le (J', B')$ olacak biçimde sıralayın. $(\emptyset, \emptyset)$ ikilisi $P$'dedir.

$(J_k, B_k)$, $P$'de bir zincir olsun ve $J$ ve $B$ birleşimler olsun. $B$'nin sonlu bir alt kümesi bir $B_k$'nin içindedir, dolayısıyla $B$ bağımsızdır. $H_J$'nin bir elemanı $e_i$ taban vektörlerinin sonlu bir toplamıdır, dolayısıyla bir $F_{J_k}$'nin içindedir ve $B_k$'nin elemanlarının bir toplamıdır. Demek ki $(J, B)$, $P$'dedir ve zincirin bir üst sınırıdır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin maksimal bir $(J, B)$ elemanı vardır.

$J \ne I$ olduğunu varsayın ve bir $i \notin J$ seçin. $J' = J \cup \{ i \}$ olsun ve $c \colon F_{J'} \to \mathbb{Z}$, $e_i$'nin katsayısını versin. $c(H_{J'})$ görüntüsü $\mathbb{Z}$'nin bir alt grubudur, dolayısıyla bir $d \ge 0$ için $d \mathbb{Z}$'dir. $d = 0$ ise $H_{J'} = H_J$'dir ve $(J', B)$, $P$'de $(J, B)$'nin üstündedir. $d > 0$ ise $c(h) = d$ olan bir $h \in H_{J'}$ seçin. $x \in H_{J'}$ için, bir $m$ tam sayısıyla $c(x) = m d$'dir ve $x - m h$, $H_J$'dedir. Demek ki $B \cup \{ h \}$, $H_{J'}$'yü gerer. $c$, $B$'yi $0$'a gönderdiğinden ve $c(h) \ne 0$ olduğundan bağımsızdır. O zaman $(J', B \cup \{ h \})$, $P$'de $(J, B)$'nin üstündedir. İki durumda da $(J, B)$ maksimal değildir; bu bir çelişkidir. Demek ki $J = I$'dır ve $B$, $H_I = H$'nin bir tabanıdır.
:::

::: figure fig:coh-resolution {fig=g5-coh-resolution width=0.85}
$0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ serbest çözülümü. Birinci dönüşüm, üst doğru üzerindeki her tam sayıyı orta doğru üzerinde onun üç katına gönderir. İkinci dönüşüm $3$'ün katlarını $\mathbb{Z}/3$'ün $\bar{0}$ sınıfına gönderir ve öteki tam sayıları $\bar{1}$ ve $\bar{2}$ sınıflarına göre renklendirir.
:::

## Ext ve Tor

$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ bir serbest çözülüm ve $G$ değişmeli bir grup olsun. Bir $f \colon F_1 \to F_0$ dönüşümü, $G$'ye giden homomorfizmaların $\operatorname{Hom}(\cdot, G)$ grupları üzerinde $f^*(\varphi) = \varphi \circ f$'yi verir.

::: definition def:coh-ext (Ext grubu)
$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ bir serbest çözülüm ve $G$ değişmeli bir grup olsun.
$$ \operatorname{Ext}(A, G) = \operatorname{coker} \big( r^* \colon \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G) \big) $$ {#eq:coh-ext}
grubuna $A$ ve $G$'nin **Ext grubu** (Ext group) denir.
:::

::: lean def:coh-ext
:::

::: definition def:coh-tor (Tor grubu)
$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ bir serbest çözülüm ve $G$ değişmeli bir grup olsun.
$$ \operatorname{Tor}(A, G) = \ker \big( r \otimes 1 \colon F_1 \otimes G \to F_0 \otimes G \big) $$ {#eq:coh-tor}
grubuna $A$ ve $G$'nin **Tor grubu** (Tor group) denir.
:::

::: lean def:coh-tor
:::

$0 \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$ dizisi tamdır: $F_0$ üzerinde, $r(F_1)$'i $0$'a gönderen bir dönüşüm, $A$ üzerinde bir dönüşümdür. $r^*$ dönüşümünün örten olması gerekmez ve $\operatorname{Ext}$, onun örten olmaktan ne kadar uzak olduğunu ölçer. Aynı biçimde $F_1 \otimes G \to F_0 \otimes G \to A \otimes G \to 0$, @lem:coh-right-exact gereğince tamdır ve $\operatorname{Tor}$, $r \otimes 1$'in birebir olmaktan ne kadar uzak olduğunu ölçer.

::: theorem thm:coh-ext-well-defined (Ext ve Tor çözülüme bağlı değildir) {lean="none: this library has not stated it yet"}
$0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$ ve $0 \to F'_1 \xrightarrow{r'} F'_0 \xrightarrow{q'} A' \to 0$ serbest çözülümler olsun ve $\alpha \colon A \to A'$ bir homomorfizma olsun.

1. $q' f_0 = \alpha q$ ve $r' f_1 = f_0 r$ olan $f_0 \colon F_0 \to F'_0$ ve $f_1 \colon F_1 \to F'_1$ dönüşümleri vardır.
2. $f_1$'in $\operatorname{Ext}(\cdot, G)$ ve $\operatorname{Tor}(\cdot, G)$ üzerinde indüklediği dönüşümler $f_0$ ve $f_1$'in seçimine bağlı değildir.
3. $A = A'$ ve $\alpha = 1$ için bu dönüşümler izomorfizmadır. Demek ki $\operatorname{Ext}(A, G)$ ve $\operatorname{Tor}(A, G)$, tek bir izomorfizma farkıyla iyi tanımlıdır ve $\alpha$, $\alpha^* \colon \operatorname{Ext}(A', G) \to \operatorname{Ext}(A, G)$ ve $\alpha_* \colon \operatorname{Tor}(A, G) \to \operatorname{Tor}(A', G)$ dönüşümlerini indükler.
:::

::: proof
1. $(e_i)$, $F_0$'ın bir tabanı olsun. $q'$ örten olduğundan $q'(x_i) = \alpha q(e_i)$ olan $x_i \in F'_0$ elemanlarını seçin ve $f_0(e_i) = x_i$ olsun (@thm:modh-free-universal). O zaman taban üzerinde, dolayısıyla $F_0$ üzerinde $q' f_0 = \alpha q$'dur. $y \in F_1$ için $q' f_0 r(y) = \alpha q r(y) = 0$'dır. Demek ki $f_0 r(y)$, $q'$'nün çekirdeğindedir ve bu çekirdek birebir $r'$ dönüşümünün görüntüsüdür. $f_1(y)$, $r' f_1(y) = f_0 r(y)$ olan tek eleman olsun. Bu $f_1$ bir homomorfizmadır.
2. $(g_0, g_1)$ başka bir seçim olsun. O zaman $q'(f_0 - g_0) = 0$'dır, dolayısıyla $f_0 - g_0$ değerlerini $r'(F'_1)$'de alır. $r'$ birebir olduğundan $r' s = f_0 - g_0$ olan tek bir $s \colon F_0 \to F'_1$ dönüşümü vardır. O zaman $r' s r = (f_0 - g_0) r = r' (f_1 - g_1)$'dir, dolayısıyla $s r = f_1 - g_1$'dir. $\varphi \in \operatorname{Hom}(F'_1, G)$ için bu, $f_1^* \varphi - g_1^* \varphi = \varphi s r = r^* (\varphi s)$, yani $r^*$'ın görüntüsünün bir elemanını verir. Demek ki $f_1^*$ ve $g_1^*$, $\operatorname{Ext}$ üzerinde aynıdır. $x \in \operatorname{Tor}(A, G)$, yani $(r \otimes 1)(x) = 0$ olan $x \in F_1 \otimes G$ için $(f_1 \otimes 1)(x) - (g_1 \otimes 1)(x) = (s \otimes 1)(r \otimes 1)(x) = 0$ elde ederiz. Ayrıca $r' f_1 = f_0 r$ olduğundan $f_1^*$, $r'^*$'ın görüntüsünü $r^*$'ın görüntüsünün içine, $f_1 \otimes 1$ ise $r \otimes 1$'in çekirdeğini $r' \otimes 1$'in çekirdeğinin içine gönderir. Demek ki indüklenen dönüşümler vardır.
3. $1_A$ üzerinde birinci çözülümden ikinciye $(f_0, f_1)$ dönüşümlerini ve geriye $(g_0, g_1)$ dönüşümlerini alın. $(g_0 f_0, g_1 f_1)$ bileşkesi, birinci çözülümün birim dönüşümü gibi, $1_A$ üzerindedir. Madde 2 gereğince ikisi aynı dönüşümü, yani birim dönüşümü indükler. Aynısı öteki sırada da geçerlidir. Demek ki indüklenen dönüşümler birbirinin tersi olan izomorfizmalardır. Madde 2 gereğince seçimlere bağlı değildirler.
:::

::: proposition prop:coh-ext-cyclic (Devirli grupların Ext grupları) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
$A$, $A'$ ve $G$ değişmeli gruplar ve $n \ge 1$ olsun.

1. $A$ serbest ise $\operatorname{Ext}(A, G) = 0$'dır.
2. $\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$'dir. Özellikle $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}) \cong \mathbb{Z}/n$ ve $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$'dir.
3. $\operatorname{Ext}(A \oplus A', G) \cong \operatorname{Ext}(A, G) \oplus \operatorname{Ext}(A', G)$'dir.
:::

::: proof
1. $0 \to 0 \to A \to A \to 0$ çözülümünü kullanın. O zaman $\operatorname{Hom}(F_1, G) = 0$'dır.
2. $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ çözülümünü kullanın. Bir $\varphi \colon \mathbb{Z} \to G$ dönüşümü $g = \varphi(1)$ ile verilir, dolayısıyla $\operatorname{Hom}(\mathbb{Z}, G) \cong G$'dir. Bu özdeşleştirme altında, $(\varphi \circ n)(1) = n g$ olduğundan, $r^*$, $G$ üzerinde $n$ ile çarpmadır. Koçekirdeği $G / n G$'dir. $G = \mathbb{Z}/m$ için $G / n G$ grubu, @lem:coh-tensor-rules gereğince $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$'dir.
3. İki serbest çözülümün direkt toplamı, $A \oplus A'$'nün bir serbest çözülümüdür. Toplamın $r^*$ dönüşümü iki $r^*$ dönüşümünün direkt toplamıdır, koçekirdeği de öyledir.
:::

::: proposition prop:coh-tor-cyclic (Devirli grupların Tor grupları) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
$A$, $A'$ ve $G$ değişmeli gruplar ve $n \ge 1$ olsun.

1. $A$ serbest ise $\operatorname{Tor}(A, G) = 0$'dır.
2. $\operatorname{Tor}(\mathbb{Z}/n, G) \cong \{ g \in G : n g = 0 \}$'dır. Özellikle $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}) = 0$ ve $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$'dir.
3. $\operatorname{Tor}(A \oplus A', G) \cong \operatorname{Tor}(A, G) \oplus \operatorname{Tor}(A', G)$'dir.
:::

::: proof
1. $F_1 = 0$ olan çözülümü kullanın.
2. $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ çözülümünü kullanın. @lem:coh-tensor-rules lemmasının 1. kuralı gereğince $r \otimes 1$, $G$ üzerinde $n$ ile çarpmadır. Çekirdeği, $n g = 0$ olan $g$'lerin kümesidir. $\mathbb{Z}$'de bu küme $0$'dır. $d = \gcd(m, n)$ olmak üzere $\mathbb{Z}/m$'de $[k]$ sınıfı, ancak ve ancak $(m/d) \mid k$ ise $n k \equiv 0 \pmod m$'yi sağlar. Bu sınıflar, $[m/d]$'nin ürettiği, mertebesi $d$ olan devirli alt grubu oluşturur.
3. Koçekirdekler yerine çekirdeklerle, $\operatorname{Ext}$ için olduğu gibidir.
:::

Sonlu üreteçli bir $A$ grubu $\mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k$'dir (@thm:fab-structure). Demek ki iki önerme şunu verir:
$$ \operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k , \qquad \operatorname{Tor}(A, \mathbb{Z}) = 0 . $$ {#eq:coh-ext-z}
İki devirli grup için $\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n)$ (@prop:modh-hom-cyclic), $\mathbb{Z}/m \otimes \mathbb{Z}/n$, $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ ve $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ gruplarının hepsi, mertebesi $\gcd(m, n)$ olan devirli gruplardır (@fig:coh-ext-table).

::: figure fig:coh-ext-table {fig=g5-coh-ext-table width=0.85}
$1 \le m, n \le 6$ için (a)'da $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ ve (b)'de $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ grupları. Her tablo hücresi grubun mertebesini verir ve daha koyu bir hücrenin mertebesi daha büyüktür. İki ızgara da $\gcd(m, n)$ tablosudur.
:::

$\operatorname{Ext}$ adı, $\operatorname{Ext}(A, G)$'nin sınıflandırdığı $0 \to G \to E \to A \to 0$ genişlemelerinden gelir (@exr:coh-group-extensions). $\operatorname{Tor}$ adı burulmadan gelir: sonlu üreteçli bir $A$ grubu için $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$, $A$'nın burulma alt grubudur (@exr:coh-ext-tor-cyclic).

Sütunları bağımsız olan bir $P$ tam sayı matrisi için $A = \mathbb{Z}^m / P \mathbb{Z}^k$ olsun (@def:modh-presentation). O zaman $0 \to \mathbb{Z}^k \xrightarrow{P} \mathbb{Z}^m \to A \to 0$ bir serbest çözülümdür ve $r^*$, $P^T$ devriğidir. Demek ki $\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^k / P^T \mathbb{Z}^m$'dir ve $P^T$'nin değişmez çarpanları $P$'ninkilerdir.

::: check chk:coh-ext
1. $\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$ ve $\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$'ü hesaplayın.
2. $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q})$ ve $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$'yu hesaplayın.
3. $\mathbb{Z}/2 \oplus \mathbb{Z}/3$'ün $F_0 = F_1 = \mathbb{Z}$ olan bir serbest çözülümünü verin.
:::
