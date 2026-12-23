---
title: "Kısalan lemmalar"
source: content/A10-homological-algebra/09-double-filtered/04-dbcx-uses.md
source_hash: "b4f3a206"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tam satırlar ve tam sütunlar

::: corollary cor:dbcx-exact (Bir yarı düzlemde tam sıralar) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$C$ bir çift kompleks olsun.

1. Her $q < q_0$ için $C^{p,q} = 0$ ise ve bütün sütunlar tamsa $\operatorname{Tot}^{\oplus}(C)$ asikliktir.
2. Her $p < p_0$ için $C^{p,q} = 0$ ise ve bütün satırlar tamsa $\operatorname{Tot}^{\oplus}(C)$ asikliktir.
3. Bütün köşegenler sonlu ise ve bütün satırlar ya da bütün sütunlar tamsa $\operatorname{Tot}(C)$ asikliktir.
:::

::: proof
Her durumda iki diziden biri yakınsar ve onda $E_1 = 0$'dır. Demek ki $E_\infty = 0$'dır ve limit $0$'dır.
:::

Bu, iki sınırı da gerektiren @thm:chcx-acyclic-rows teoremini içerir. Bir $C \to C'$ morfizması her sütunda bir kuazi izomorfizma ise ${}^{I}E_1$ üzerinde bir izomorfizmadır. Demek ki, iki kompleks de $q < q_0$ için $0$ ise, @prop:dbcx-comparison gereğince $\operatorname{Tot}^{\oplus}$ üzerinde bir kuazi izomorfizmadır.

*Beş lemması.* @thm:chcx-five teoreminin diyagramında $a_2$ ve $a_4$ izomorfizma, $a_1$ epi ve $a_5$ mono olsun. Diyagramı, $A_i$'ler $0$ satırında, $B_i$'ler $1$ satırında ve $i$ sütununda $d_{II} = a_i$ olmak üzere bir çift kompleks olarak okuyun. Satırlar $2$, $3$ ve $4$ sütunlarında tamdır. Demek ki ${}^{II}E_1$ yalnızca ızgaranın $1$ ve $5$ sütunlarında, $1$, $2$, $5$ ve $6$ toplam derecelerinde sıfırdan farklıdır. Buradan $H^3(\operatorname{Tot}) = H^4(\operatorname{Tot}) = 0$ çıkar.

Birinci dizide $(i, 0)$'da $\ker a_i$ ve $(i, 1)$'de $\operatorname{coker} a_i$ vardır ve yalnızca $\ker a_1$, $\ker a_3$, $\operatorname{coker} a_3$ ve $\operatorname{coker} a_5$ sıfırdan farklı olabilir (@fig:dbcx-five). $(3, 0)$'daki $\ker a_3$'e değen bir diferansiyel, $\operatorname{coker} a_1 = 0$ olan $(1, 1)$'den gelir. $(3, 1)$'deki $\operatorname{coker} a_3$'e değen bir diferansiyel, $\ker a_5 = 0$ olan $(5, 0)$'a gider. Demek ki ikisi de $E_\infty$'a kadar, $3$ ve $4$ toplam derecelerinde kalır. $0$'dırlar ve $a_3$ bir izomorfizmadır.

::: figure fig:dbcx-five {fig=a10-dbcx-five width=0.95}
İki satır üzerinde beş lemması. Çekirdekler $0$ satırında, koçekirdekler $1$ satırındadır. İçi dolu konumlar varsayım gereği $0$'dır. $3$ sütunundaki olanaklı iki $d_2$, $0$ olan bir konumda başlar ya da biter.
:::

*$\operatorname{Tor}$'un dengesi.* $P \to M$ ve $Q \to N$ düz çözülümler olsun ve $C_{p,q} = P_p \otimes_R Q_q$ olsun. $P_p$ düz olduğundan $p$ sütununun homolojisi $0$ satırında $P_p \otimes_R N$, başka yerlerde $0$'dır. Demek ki birinci dizinin tek bir satırı, $E^2_{p,0} = H_p(P \otimes_R N)$, vardır. Simetri gereğince ikincinin tek bir satırı, $H_p(M \otimes_R Q)$, vardır. İkisi de $H_p(\operatorname{Tot}(C))$'dir. Bu, @thm:exto-tor-balance teoremidir.

## Her derecede bir çözülüm

Çoğu zaman bir kompleksin her teriminin yerine bir çözülüm koyarız. Bu, kohomolojiyi değiştirmez.

::: proposition prop:dbcx-resolution-each (Her derecede çözülümler) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
$M$ bir kompleks, $C$ bir çift kompleks olsun ve $M$'yi, tek satırı $0$ olan bir çift kompleks olarak okuyun.

1. $q < 0$ için $C^{p,q} = 0$ olsun ve $\eta\colon M \to C$, her $p$ için $0 \to M^p \to C^{p,0} \to C^{p,1} \to \cdots$ tam olacak biçimde bir çift kompleks morfizması olsun. O zaman $\eta\colon M \to \operatorname{Tot}^{\oplus}(C)$ bir kuazi izomorfizmadır.
2. $q > 0$ için $C^{p,q} = 0$ olsun, $M$ ve $C$'nin satırları ortak bir $p_0$ ile üstten sınırlı olsun ve $\varepsilon\colon C \to M$, her $p$ için $\cdots \to C^{p,-1} \to C^{p,0} \to M^p \to 0$ tam olacak biçimde bir çift kompleks morfizması olsun. O zaman $\varepsilon\colon \operatorname{Tot}^{\oplus}(C) \to M$ bir kuazi izomorfizmadır.
:::

@exr:dbcx-resolution-each ispatı ister. İki durumda da ${}^{I}E_1$'in yalnızca $0$ satırı vardır ve bu satır $M$'dir. 1\. maddede $M$ kompleksi sınırsız olabilir. 2\. maddede sınır gereklidir (alıştırmanın b maddesi).

::: example ex:dbcx-res-each (Tam sayılar üzerinde bir kompleks)
$M$, $0$ ve $1$ derecelerinde $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$ olsun. Her terimin $-1$ ve $0$ satırlarında $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$ çözülümü vardır. İki satırda da $d_I = 2$ ile bir $C$ çift kompleksi elde ederiz ve $\operatorname{Tot}(C)$, $u \in C^{0,0}$ ve $v \in C^{1,-1}$ olmak üzere, $-1$, $0$ ve $1$ derecelerinde şudur:
$$ \mathbb{Z} \xrightarrow{\ (4,\, 2)\ } \mathbb{Z}^2 \xrightarrow{\ (u, v) \mapsto 2u - 4v\ } \mathbb{Z} $$
İkinci dönüşümün çekirdeğini $(2, 1)$ üretir. Demek ki $H^0 = \mathbb{Z}/2$ ve $H^1 = \mathbb{Z}/2$'dir ve bu, $M$'nin kohomolojisidir.
:::

::: check chk:dbcx-uses
1. Beş lemmasında $a_1$ artık epi olmasın. Hangi sonuç ayakta kalır?
2. @cor:dbcx-exact sonucunun hiçbir maddesi neden @exr:chcx-two-totals içindeki çift komplekse uygulanmaz?
3. Bir birinci bölge çift kompleksinin bütün satırları $p = 0$ dışında tam olsun. $H^n(\operatorname{Tot}(C))$ nedir?
:::
