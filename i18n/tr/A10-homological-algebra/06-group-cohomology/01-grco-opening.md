---
title: "Tek bir çekirdek üzerinde kaç grup oturur?"
source: content/A10-homological-algebra/06-group-cohomology/01-grco-opening.md
source_hash: "5599162d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir kare belirler

$E$, değişmeli bir $A$ normal alt grubu ve mertebesi $2$ olan bir $G = E/A$ bölüm grubu bulunan bir grup olsun. $A$'yı toplamsal yazarız, ama $E$'nin iki elemanının çarpımını $xy$ olarak yazarız. $A$'nın dışında bir $u \in E$ elemanı seçin. O zaman $E$'nin her elemanı, $a \in A$ olmak üzere, yalnız bir biçimde $a$ ya da $au$'dur. Çarpımları iki veri belirler.

1. *Etki.* $a \mapsto uau^{-1}$ eşlemesi $A$'nın bir $s$ otomorfizmasıdır. $u$'ya bağlı değildir, çünkü başka her seçim $b \in A$ olmak üzere $bu$'dur ve $A$ değişmelidir. $u^2 \in A$ olduğundan $s^2 = 1$'dir. Demek ki $A$, $\mathbb{Z}[C_2]$ üzerinde bir modüldür.
2. *Kare.* $a = u^2$ elemanı $A$'dadır ve $sa = u u^2 u^{-1} = a$'dır. Demek ki $a \in A^{C_2}$'dir.

İkinci bir grubun, seçilen elemanı $v$ olmak üzere, $A$'sı, $s$'si ve $a$'sı aynı olsun. O zaman $x \in A$ ve $i \in \{0, 1\}$ için $xu^i \mapsto xv^i$ bir izomorfizmadır, çünkü iki grubun da kuralları aynıdır: $ux = s(x)u$ ve $u^2 = a$. Ama $u$ bir seçimdi. $u' = bu$ için
$$ u'^2 = b \cdot ubu^{-1} \cdot u^2 = (b + sb) + a . $$ {#eq:grco-square}
Demek ki $E$, şu grupta bir sınıf tanımlar:
$$ T^2(A) = \{ a \in A : sa = a \} \,/\, \{ b + sb : b \in A \} , $$
bu sınıf, etkiyle birlikte, $E$'yi belirler. Bu grubu tanıyoruz. O, $1$ derecesindeki kohomolojisi yitirilen elemanların yeri olan @eq:drvf-c2-complex kompleksinin $2$ derecesindeki kohomolojisidir.

::: example ex:grco-opening (Dört grup)
$A = \mathbb{Z}/4$ olsun. Otomorfizmaları $1$ ve $-1$'dir, dolayısıyla iki etki vardır.

*Aşikâr etki.* Bütün $a$'lar sabit kalır ve $b + sb = 2b$'dir. Demek ki $T^2(A) = \mathbb{Z}/2$'dir. $a = 0$'ın sınıfında $u^2 = 1$'dir ve $u$, $A$ ile değişmelidir: grup $C_4 \times C_2$'dir. $a = 1$'in sınıfında, karesi $A$'yı üreten bir $u$ elemanı vardır: grup $C_8$'dir.

*Tersini alma.* Sabit kalan elemanlar $0$ ve $2$'dir ve $b + sb = 0$'dır. Demek ki yine $T^2(A) = \mathbb{Z}/2$'dir. $a = 0$'ın sınıfında $u^2 = 1$ ve $uxu^{-1} = x^{-1}$'dir: bu $D_4$'tür. $a = 2$'nin sınıfında $u^2 = x^2$ ve $uxu^{-1} = x^{-1}$'dir: bu $Q_8$'dir.
:::

Demek ki liste tamamdır. Etki çiftleri ayırır, mertebesi $2$ olan bir gruptaki bir sınıf da bir çiftin iki grubunu ayırır. @eq:grco-square eşitliğini okumanın ikinci bir yolu vardır. $u^2 = 1$ olan bir $u$ elemanı ancak ve ancak sınıf $0$ ise vardır. O zaman $\{1, u\}$, $A$'nın bir tümleyenidir ve $E$ bir yarı direkt çarpımdır.

## Her grup ve her modül

Hesap, $C_2$'nin tek bir bağıntısı olan tek bir üreteci bulunduğunu kullandı. Başka bir $G$ grubu için her $g \in G$'ye bir $u_g$ temsilcisi seçmemiz ve $u_gu_h$'yi $u_{gh}$ ile karşılaştırmamız gerekir. $A^G$ değişmezleri yine $A$'nın soldan tam bir funktörünü oluşturur, dolayısıyla türetilmiş funktörleri vardır. Bu bölüm onlar hakkında dört soruyu yanıtlar.

1. Bu gruplar her $G$ için nasıl hesaplanır? @sec:grco-definition kısmında her zaman işleyen tek bir kompleks, @sec:grco-cyclic kısmında devirli gruplar ve serbest gruplar için kısa kompleksler vardır.
2. Neyi sayarlar? $1$ derecesinde tümleyenleri (@sec:grco-h1), $2$ derecesinde genişlemeleri (@sec:grco-h2).
3. $G$'nin grupları ile alt gruplarının ve bölüm gruplarının grupları nasıl karşılaştırılır? @sec:grco-subgroups ve @sec:grco-cup.
4. $G$ bir Galois grubu olduğunda ne söylerler? @sec:grco-galois ve @sec:grco-brauer.

::: check chk:grco-opening
1. Mertebesi $3$ olan bir normal alt grubu ve mertebesi $2$ olan bir bölüm grubu bulunan bütün grupları bu yöntemle bulun.
2. $A = \mathbb{Z}$ olsun. $C_2$'nin $\mathbb{Z}$ üzerindeki iki etkisi için de $E$ gruplarını bulun.
3. $Q_8$'de $A = \langle i \rangle$'nin dışındaki her elemanın karesi $-1$'dir. Bunu @eq:grco-square eşitliğinin hangi parçası açıklar?
:::
