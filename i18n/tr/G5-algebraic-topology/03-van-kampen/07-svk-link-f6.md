---
title: "Bir ileri itme olarak teorem"
source: content/G5-algebraic-topology/03-van-kampen/07-svk-link-f6.md
source_hash: "e4ab066a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F6, temel grubun açık kümelerin bir birleşimini grupların bir ileri itmesine dönüştürdüğünün gösterileceğini vaat etmişti. Bu kısım teoremi o dille ifade eder ve nerede durduğunu gösterir. Cildin geri kalanı bu kısma bağlı değildir.

## Bir ileri itmenin temel grupları {#sec:svk-pushout-link link=F6}

F6 bu sözü @ex:lim-pushouts örneğinde verdi. $U$ ve $V$ açık olmak üzere $X = U \cup V$ olsun ve $x_0 \in U \cap V$ olsun. Bir köşesinde $U \cap V$, karşı köşesinde $X$ olan içerme dönüşümleri karesi, uzaylar kategorisinde @def:lim-pullback anlamında bir ileri itme karesidir. $U \cap V$ üzerinde aynı değeri alan bir $U \to Z$ ve $V \to Z$ dönüşümleri çifti, açık kümeler için yapıştırma lemması (@thm:tmap-pasting) gereğince tek bir $X \to Z$ dönüşümüne yapışır ve kısıtlamaları bunlar olan tek dönüşüm yapıştırılmış dönüşümdür. $\pi_1$ funktörü kareyi grupların bir karesine gönderir; $\pi_1$ bileşkeye uyduğundan bu kare değişmelidir. @thm:svk-van-kampen teoreminin 2. maddesi, $\pi_1(X, x_0)$'ın $\pi_1(U) \ast_{\pi_1(U \cap V)} \pi_1(V)$ birleştirilmiş çarpımı olduğunu söyler. @def:svk-amalgam tanımından sonraki evrensel özellik gereğince bu birleştirilmiş çarpım, @ex:lim-pushouts örneğindeki grupların ileri itmesidir. Demek ki teorem, $U$, $V$ ve $U \cap V$ yol bağlantılı olduğunda $\pi_1$'in bu ileri itmeleri koruduğunu söyler.

## Grupoitler {#sec:svk-groupoid-link link=F6}

İki açık yayla örtülen çember için grupların ileri itmesi aşikârdır, dolayısıyla $\pi_1$ uzayların bütün ileri itmelerini korumaz (@exr:svk-arcs-circle). Brown'ın yanıtı [@brown1967], birden çok taban noktası tutmaktır. $A$, $X$'in noktalarının bir kümesi olsun. $\pi_1(X, A)$ temel grupoidi, nesneleri $A$'nın noktaları olan kategoridir. $a$'dan $b$'ye morfizmaları, $a$'dan $b$'ye giden yolların uçları sabit homotopi farkıyla sınıflarıdır ve yollar uç uca eklenerek bileşke alınır. Her morfizmanın bir tersi, yani ters yolu vardır, dolayısıyla bu, @def:cat-groupoid anlamında bir grupoittir. $a$'dan kendisine giden morfizmaların grubu $\pi_1(X, a)$'dır.

Brown'ın, ifade edip ispatlamadığımız teoremi şöyledir. $U$ ve $V$ açık olmak üzere $X = U \cup V$ olsun ve $A$; $U$, $V$ ve $U \cap V$'nin her yol bileşeniyle kesişsin. O zaman $\pi_1(U \cap V, A)$, $\pi_1(U, A)$, $\pi_1(V, A)$ ve $\pi_1(X, A)$ grupoitlerinin karesi, grupoitler kategorisinde bir ileri itmedir. $U \cap V$ yol bağlantılı ve $A = \{ x_0 \}$ olduğunda bu, @thm:svk-van-kampen teoremidir.

Çember için, $U \cap V$'nin her bileşeninde bir nokta olmak üzere $A = \{ p, q \}$ olsun. $U$ büzülebilir olduğundan $\pi_1(U, A)$'da $p$'den $q$'ya tek bir $a$ morfizması vardır: $U$'dan geçen yolun sınıfı. Aynı biçimde $\pi_1(V, A)$'da $p$'den $q$'ya tek bir $b$ morfizması vardır. $p$ ve $q$ farklı bileşenlerde olduğundan $\pi_1(U \cap V, A)$ grupoidinde yalnızca birim morfizmalar vardır. İleri itme, $p$'den $q$'ya giden iki $a$ ve $b$ oku üzerindeki serbest grupoittir. $p$'deki grubu, yolların sırasıyla yazılmış $(a b^{-1})^n$ kelimelerinden oluşur ve $a b^{-1}$'in, yani $U$'dan gidip $V$'den dönen ilmeğin ürettiği sonsuz devirli gruptur. Demek ki Brown'ın teoremi iki yaydan $\pi_1(S^1) \cong \mathbb{Z}$ verir; bu, @thm:svk-van-kampen teoreminin ele alamadığı durumdur.
