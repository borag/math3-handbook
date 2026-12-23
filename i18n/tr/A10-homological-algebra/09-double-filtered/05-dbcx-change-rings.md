---
title: "Halka değişimi"
source: content/A10-homological-algebra/09-double-filtered/05-dbcx-change-rings.md
source_hash: "ea0f85ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki halka

$f\colon R \to S$ bir halka homomorfizması olsun. Her $S$-modülü bir $R$-modülüdür. $\operatorname{Tor}^R$ ile $\operatorname{Tor}^S$'yi karşılaştırıyoruz. $S$ halkası iki yandan da bir $R$-modülüdür. Demek ki bir $A$ sağ $R$-modülü için $\operatorname{Tor}_q^R(A, S)$ grupları sağ $S$-modülüdür ve bir $B$ sol $R$-modülü için $\operatorname{Ext}_R^q(S, B)$ grupları sol $S$-modülüdür. $q = 0$ için bunlar $A \otimes_R S$ ve, $(sh)(t) = h(ts)$ ile, $\operatorname{Hom}_R(S, B)$'dir.

::: theorem thm:dbcx-change-rings (Halka değişimi) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$f\colon R \to S$ bir halka homomorfizması olsun. İki **halka değişimi spektral dizisi** (change of rings spectral sequence) vardır.

1. Bir $A$ sağ $R$-modülü ve bir $B$ sol $S$-modülü için
$$ E^2_{p,q} = \operatorname{Tor}_p^S\big(\operatorname{Tor}_q^R(A, S), B\big) \Rightarrow \operatorname{Tor}_{p+q}^R(A, B) . $$ {#eq:dbcx-change-tor}
2. Bir $A$ sol $S$-modülü ve bir $B$ sol $R$-modülü için
$$ E_2^{p,q} = \operatorname{Ext}_S^p\big(A, \operatorname{Ext}_R^q(S, B)\big) \Rightarrow \operatorname{Ext}_R^{p+q}(A, B) . $$ {#eq:dbcx-change-ext}
:::

::: proof
*Madde 1.* $P \to A$, $R$ üzerinde ve $Q \to B$, $S$ üzerinde bir projektif çözülüm olsun. Yatay yönde $1 \otimes d_Q$, düşey yönde $d_P \otimes 1$ ile şunu koyun:
$$ C_{p,q} = P_q \otimes_R Q_p = (P_q \otimes_R S) \otimes_S Q_p , $$
$p$ sütununda $P \otimes_R S$ kompleksi, düz $Q_p$ $S$-modülüyle tensör çarpımına girer. Demek ki homoloji $\operatorname{Tor}_q^R(A, S) \otimes_S Q_p$'dir ve onun yatay yöndeki homolojisi $\operatorname{Tor}_p^S(\operatorname{Tor}_q^R(A, S), B)$'dir. Bu, birinci dizinin $E^2$'sidir.

$q$ satırında $Q \to B$ kompleksi, $R$ üzerinde düz $P_q$ $R$-modülüyle tensör çarpımına girer. Demek ki homoloji $p = 0$ için $P_q \otimes_R B$, $p > 0$ için $0$'dır. İkinci dizinin tek bir satırı vardır ve $H_n(\operatorname{Tot}(C)) \cong H_n(P \otimes_R B) = \operatorname{Tor}_n^R(A, B)$'dir.

*Madde 2.* $P \to A$, $S$ üzerinde bir projektif çözülüm ve $B \to I$, $R$ üzerinde bir injektif çözülüm olsun. $d_P$ ve $d_I$'nin indüklediği dönüşümlerle şunu koyun:
$$ C^{p,q} = \operatorname{Hom}_R(P_p, I^q) = \operatorname{Hom}_S\big(P_p, \operatorname{Hom}_R(S, I^q)\big) , $$
$\operatorname{Hom}_S(P_p, -)$ funktörü iki yandan tamdır, dolayısıyla $p$ sütununun kohomolojisi $\operatorname{Hom}_S(P_p, \operatorname{Ext}_R^q(S, B))$'dir. Bu, @eq:dbcx-change-ext içindeki $E_2$'yi verir. $\operatorname{Hom}_R(-, I^q)$ funktörü iki yandan tamdır, dolayısıyla $q$ satırının yalnızca $p = 0$'da $\operatorname{Hom}_R(A, I^q)$ kohomolojisi vardır. Demek ki limit $H^n(\operatorname{Hom}_R(A, I)) = \operatorname{Ext}_R^n(A, B)$'dir.
:::

$S$, bir sol $R$-modülü olarak düzse yalnızca $q = 0$ satırı kalır ve $\operatorname{Tor}_n^R(A, B) \cong \operatorname{Tor}_n^S(A \otimes_R S, B)$'dir. Bu, yerelleştirmeleri, polinom halkalarını ve alt grupların grup halkalarını kapsar. $S$, bir sol $R$-modülü olarak projektifse $\operatorname{Ext}_R^n(A, B) \cong \operatorname{Ext}_S^n(A, \operatorname{Hom}_R(S, B))$'dir.

## Tek bir elemana göre bölüm halkası

$x \in R$, sıfır bölen olmayan merkezî bir eleman olsun ve $S = R/xR$ olsun. $0 \to R \xrightarrow{x} R \to S \to 0$ çözülümü gereğince
$$ \operatorname{Tor}_0^R(A, S) = A/Ax, \qquad \operatorname{Tor}_1^R(A, S) = \{a \in A : ax = 0\} , $$
ve $q \geq 2$ için $\operatorname{Tor}_q^R(A, S) = 0$'dır. $A$ bir $S$-modülü ise iki grup da $A$'dır.

::: corollary cor:dbcx-quotient (İki satır) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$x$, $R$'nin sıfır bölen olmayan merkezî bir elemanı olsun ve $S = R/xR$ olsun. $A$ ve $B$ $S$-modülleri için şu uzun tam diziler vardır:
$$ \cdots \to \operatorname{Tor}_{n-1}^S(A, B) \to \operatorname{Tor}_n^R(A, B) \to \operatorname{Tor}_n^S(A, B) \xrightarrow{d^2} \operatorname{Tor}_{n-2}^S(A, B) \to \operatorname{Tor}_{n-1}^R(A, B) \to \cdots , $$ {#eq:dbcx-quotient-tor}
$$ \cdots \to \operatorname{Ext}_S^n(A, B) \to \operatorname{Ext}_R^n(A, B) \to \operatorname{Ext}_S^{n-1}(A, B) \xrightarrow{d_2} \operatorname{Ext}_S^{n+1}(A, B) \to \operatorname{Ext}_R^{n+1}(A, B) \to \cdots . $$ {#eq:dbcx-quotient-ext}
:::

::: proof
@eq:dbcx-change-tor içinde yalnızca $q = 0$ ve $q = 1$ satırları sıfırdan farklıdır ve ikisi de $\operatorname{Tor}_p^S(A, B)$'dir. $(n, 0)$'daki her sınıfın $(n - 2, 1)$'e giden bir $d^2$'si vardır ve başka diferansiyel yoktur. Demek ki $H_n = \operatorname{Tor}_n^R(A, B)$'nin $\operatorname{coker}(d^2\colon E^2_{n+1,0} \to E^2_{n-1,1})$ alt modülü vardır ve buna göre bölüm modülü $\ker(d^2\colon E^2_{n,0} \to E^2_{n-2,1})$'dir. Bu, homoloji gösterimiyle @prop:spsq-two-rows önermesidir ve @eq:dbcx-quotient-tor dizisini verir. $\operatorname{Ext}$ için $S$'nin aynı çözülümü $\operatorname{Ext}_R^0(S, B) = B$ ve $\operatorname{Ext}_R^1(S, B) = B/xB = B$ verir. $d_2$ diferansiyeli $(n - 1, 1)$'den $(n + 1, 0)$'a gider.
:::

Her $n > m$ için $\operatorname{Tor}_n^R(A, B) = 0$ ise $n > m + 1$ için $d^2$ bir izomorfizmadır. Demek ki $S$'nin global boyutu sonsuz olsa da $\operatorname{Tor}_n^S(A, B)$ grupları yüksek derecelerde $2$ periyoduyla yinelenir.

::: example ex:dbcx-dual-numbers (Dual sayılar üzerinde cisim)
$x$'in derecesinin $1$ olduğu derecelendirmeyle $R = k[x]$, $f = x^2$ ve $S = k[x]/(x^2)$ olsun. $A = B = k$ olsun. Bütün çözülümler dereceli alınabilir ve o zaman bütün dönüşümler iç dereceyi korur. $0 \to R(-2) \xrightarrow{f} R \to S \to 0$'ın ilk dönüşümü, $\operatorname{Tor}_1^R(k, S)$'nin $2$ iç derecesinde $k$ olduğunu gösterir. Demek ki sayfanın $1$ satırı, iç derecesi $2$ artırılmış $0$ satırıdır.

$\operatorname{Tor}_0^R(k, k)$ ve $\operatorname{Tor}_1^R(k, k)$ grupları $0$ ve $1$ iç derecelerinde $k$'dir ve ötekilerin hepsi $0$'dır. @eq:dbcx-quotient-tor dizisinin sonu şudur:
$$ 0 \to \operatorname{Tor}_2^S(k, k) \xrightarrow{d^2} \operatorname{Tor}_0^S(k, k) \to \operatorname{Tor}_1^R(k, k) \to \operatorname{Tor}_1^S(k, k) \to 0 . $$
İkinci terim $2$ iç derecesinde, üçüncüsü $1$ iç derecesindedir, dolayısıyla aralarındaki dönüşüm $0$'dır. Buradan $\operatorname{Tor}_1^S(k, k)$'nin $1$ iç derecesinde $k$ ve $\operatorname{Tor}_2^S(k, k)$'nin $2$ iç derecesinde $k$ olduğu çıkar. $n \geq 3$ için $d^2\colon \operatorname{Tor}_n^S \to \operatorname{Tor}_{n-2}^S$ dönüşümü, iç dereceyi $2$ azaltan bir izomorfizmadır. Demek ki her $n \geq 0$ için $\operatorname{Tor}_n^S(k, k)$, $n$ iç derecesinde $k$'dir (@fig:dbcx-two-rows).
:::

::: figure fig:dbcx-two-rows {fig=a10-dbcx-two-rows width=0.95}
$k[x] \to k[x]/(x^2)$ ve $A = B = k$ için $E^2$ sayfası. Bir konumdaki sayı sınıfın iç derecesidir. Bütün $d^2$'ler izomorfizmadır. $(0, 0)$ ve $(1, 0)$'daki sınıflar kalır ve bunlar $k[x]$ üzerindeki $\operatorname{Tor}_0$ ve $\operatorname{Tor}_1$'dir.
:::

::: check chk:dbcx-change-rings
1. $R \to R[t]$ için @eq:dbcx-change-tor sayfasını yazın. Ne söyler?
2. @ex:dbcx-dual-numbers örneğinde $m \geq 2$ ile $f = x^m$ olsun. $\operatorname{Tor}_2^S(k, k)$ ve $\operatorname{Tor}_3^S(k, k)$ hangi iç derecelerdedir?
3. @eq:dbcx-change-ext dizisinin beş terimli dizisini yazın.
:::
