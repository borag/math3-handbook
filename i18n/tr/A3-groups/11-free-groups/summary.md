---
title: Özet
source: content/A3-groups/11-free-groups/summary.md
source_hash: "c5d1d6c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kelime, $x \in S$ olmak üzere $x$ ve $x^{-1}$ harflerinden oluşan bir dizidir (@def:pres-word). Bir $x x^{-1}$ ya da $x^{-1} x$ çiftini silmek kelimeyi indirger ve her kelimenin tek bir indirgenmiş biçimi vardır (@def:pres-reduced, @thm:pres-reduced-unique). Bir yığın, onu tek geçişte bulur (@alg:pres-reduce).
- Serbest grup $F(S)$, indirgenmiş kelimelerin kümesidir ve işlemi art arda yazıp ardından indirgemektir (@def:pres-free-group, @prop:pres-free-is-group). Cayley çizgesi bir ağaçtır. $S$'den bir gruba giden her dönüşüm, $F(S)$ üzerinde tek bir homomorfizmaya genişler (@thm:pres-universal). Bu yüzden her grup bir serbest grubun bölüm grubudur (@prop:pres-every-group) ve bir serbest grubun rankı iyi tanımlıdır (@prop:pres-rank).
- Bir $\langle S \mid R \rangle$ sunumu, $F(S)$'nin $R$ bağıntı sözcüklerinin normal kapanışına göre bölüm grubudur (@def:pres-normal-closure, @def:pres-presentation, @def:pres-relator). Von Dyck teoremine göre, bir grubun bağıntıları sağlayan elemanları, sunumla verilen gruptan bir homomorfizma tanımlar (@thm:pres-dyck). Örnekler $D_n = \langle r, s \mid r^n, s^2, (sr)^2 \rangle$ (@prop:pres-dihedral), $\mathbb{Z}^2 = \langle a, b \mid a b a^{-1} b^{-1} \rangle$ (@prop:pres-z2) ve $Q_8$'dir. Aşikâr grubun bir sunumu aşikâr değilmiş gibi görünebilir.
- Todd-Coxeter yöntemi, bir yan küme tablosunu bağıntı sözcüklerinden doldurur (@def:pres-coset-table, @alg:pres-todd-coxeter). Tablo kapandığında satır sayısı alt grubun indeksidir (@prop:pres-todd-coxeter). Von Dyck teoremiyle birlikte, $A_4 = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ grubunun ve $A_5$ grubunun mertebelerini bulur.
- Bir serbest grubun her alt grubu serbesttir (@thm:pres-nielsen-schreier). Schreier çizgesinin bir kapsayan ağacının dışında kalan oklar bir taban verir ve $F_k$ içinde indeksi $n$ olan bir alt grubun rankı $n(k - 1) + 1$'dir (@prop:pres-schreier-index).
- Kelime problemi, bir kelimenin $e$'ye eşit olup olmadığını sorar (@def:pres-word-problem). Serbest gruplar, $\mathbb{Z}^2$, sonlu gruplar ve örgü grupları için çözülebilir; bazı sonlu sunumlar için ise bir algoritma yoktur (@thm:pres-novikov-boone). $B_3 = \langle \sigma_1, \sigma_2 \mid \sigma_1 \sigma_2 \sigma_1 = \sigma_2 \sigma_1 \sigma_2 \rangle$ örgü grubundan $S_3$'e ve $\mathbb{Z}$'ye örten homomorfizmalar vardır.
