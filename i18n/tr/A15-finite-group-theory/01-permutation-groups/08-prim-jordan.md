---
title: Jordan'ın teoremleri
source: content/A15-finite-group-theory/01-permutation-groups/08-prim-jordan.md
source_hash: "cbc3f8d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlkel bir grubun bir elemanını bildiğinizi ve bu elemanın az sayıda noktayı yerinden oynattığını varsayın. Jordan 1870'lerde, bunun grup hakkında neredeyse her şeyi söylediğini ispatladı. İlkel olmayan bir grup için buna benzer hiçbir şey doğru değildir: $D_4$'ün bir karenin köşeleri üzerindeki grubu, karşılıklı iki köşenin transpozisyonunu içerir ve 8 elemanı vardır.

## Küçük bir kümeden çok sayıda noktaya

Fikir, büyük bir $Y$ nokta kümesinin her noktasını sabit bırakan bir elemana bakmaktır. Bu elemanın kuvvetleri, $G_{(Y)}$ noktasal sabitleyeninin bir alt grubunu oluşturur. $G_{(Y)}$ öbür noktalar üzerinde iyi etki ediyorsa $Y$'yi biraz kaydırabilir ve grubu denetlediğimiz kümeyi büyütebiliriz.

::: lemma lem:prim-jordan-set (Geri kalan üzerinde ilkel) {lean="none: Mathlib has a close theorem in its file on Jordan, and the tie is not made yet"}
$G$, $|X| = n$ olan $X$ üzerinde ilkel bir permütasyon grubu olsun. $Y \subset X$, $1 \le m \le n - 2$ olmak üzere $m$ noktalı bir küme olsun. $G_{(Y)}$, $X \setminus Y$ üzerinde geçişli ve ilkelse $G$, $X$ üzerinde $(m + 1)$ kat geçişlidir.
:::

::: proof
$m$ üzerine tümevarım kullanalım. $Z = X \setminus Y$ ve $H = G_{(Y)}$ olsun. Demek ki $H$, $Y$'nin her noktasını sabit bırakır ve $Z$ üzerinde ilkeldir; ayrıca $2 \le |Z| < n$'dir.

$m = 1$ ise $H$ bir noktanın sabitleyenidir ve geri kalan üzerinde geçişlidir. $G$ geçişli olduğundan @lem:prim-one-point-more, $G$'nin 2 kat geçişli olduğunu gösterir.

$m \ge 2$ olsun. Plan, $gZ$'nin yalnızca bir yeni $w$ noktası olacak biçimde $Z$'yi bir $g$ elemanıyla kaydırmaktır. O zaman $H$ ve $gHg^{-1}$ birlikte $Z \cup \{w\}$ üzerinde 2 kat geçişli olarak etki eder ve $w$'yi $Y$'den çıkarabiliriz.

*$g$'yi bulmak.* $Z$ kümesinin en az iki noktası vardır ve $Z$, $X$ değildir. $G$ ilkel olduğundan $Z$ bir blok değildir. Demek ki $gZ \ne Z$ ve $gZ \cap Z \ne \varnothing$ olan $g$ elemanları vardır. $gZ \ne Z$ olan bütün $g$'ler arasından $|gZ \cap Z|$'si olabildiğince büyük olan birini seçin ve $E = Z \setminus gZ$ olsun. $|gZ| = |Z|$ olduğundan $gZ \setminus Z$ kümesinin de $|E|$ noktası vardır. $|E| = 1$ olduğunu ileri sürüyoruz.

$|E| \ge 2$ olduğunu varsayalım. $E \ne Z$'dir ve $H$, $Z$ üzerinde ilkeldir. Demek ki $E$, $H$ için bir blok değildir ve $hE \ne E$ ve $hE \cap E \ne \varnothing$ olan bir $h \in H$ vardır. $h$ elemanı $Z$'yi kendisine götürür ve $Z$'nin dışındaki her noktayı sabit bırakır. Demek ki $hgZ$ kümesi $gZ \setminus Z$'nin bütün noktalarını içerir ve $Z$ içindeki parçası $Z \setminus hE$'dir. Şimdi $hgZ$'yi $gZ$ ile karşılaştırın. $gZ \setminus Z$'nin $|E|$ noktası ortaktır ve $Z$ içinde $E \cup hE$'nin dışındaki noktalar ortaktır. Dolayısıyla
$$
|hgZ \cap gZ| = |E| + |Z| - |E \cup hE| = |Z| - |hE \setminus E| > |Z| - |E| = |gZ \cap Z| .
$$
Eşitsizlik, $hE$ ile $E$ kesiştiği için geçerlidir. $g' = g^{-1}hg$ olsun. O zaman $|g'Z \cap Z| = |hgZ \cap gZ| > |gZ \cap Z|$ olur ve $hE \ne E$ olduğundan $g'Z \ne Z$'dir. Bu, $g$'nin seçimiyle çelişir. Demek ki $|E| = 1$'dir.

*Kümeyi büyütmek.* $w$, $gZ \setminus Z$'nin noktası olsun ve $L = \langle H, gHg^{-1} \rangle$ olsun. $gHg^{-1}$ grubu $gZ$ üzerinde geçişlidir ve $gZ$'nin dışındaki her noktayı sabit bırakır. Demek ki $L$, $Y \setminus \{w\}$'nin her noktasını sabit bırakır. $Z$ ve $gZ$ kümelerinin ortak bir noktası vardır ve birleşimleri $Z \cup \{w\}$'dir. Demek ki $L$, $Z \cup \{w\}$ üzerinde geçişlidir. $w$'nin $L$ içindeki sabitleyeni, $Z$ üzerinde geçişli olan $H$'yi içerir. Dolayısıyla $L$, $Z \cup \{w\}$ üzerinde 2 kat geçişlidir ve @prop:prim-two-transitive gereğince orada ilkeldir. O zaman daha büyük olan $G_{(Y \setminus \{w\})}$ grubu da $Z \cup \{w\}$ üzerinde geçişli ve ilkeldir.

*Sonuç.* $Y \setminus \{w\}$ kümesinin $m - 1 \ge 1$ noktası vardır. Tümevarımla $G$, $m$ kat geçişlidir. $Y$'nin $m$ noktası için $G_{(Y)}$ grubu geri kalan üzerinde geçişlidir. @lem:prim-one-point-more gereğince $G$, $(m + 1)$ kat geçişlidir.
:::

$G_{(Y)}$'nin geri kalan üzerindeki ilkelliği $|E| = 1$ iddiası için kullanıldı. $G_{(Y)}$, $X \setminus Y$ üzerinde yalnızca geçişliyse sonuç daha zayıftır. Örnek: $\mathbb{F}_2^3$'ün afin grubu 8 nokta üzerinde 3 kat geçişlidir. 4 noktalı bir düzlemin noktasal sabitleyeni öbür 4 nokta üzerinde geçişlidir. Ama grup 5 kat geçişli değildir, çünkü bir düzlemin üç noktasını sabit bırakan bir dönüşüm dördüncüsünü de sabit bırakır.

## Kısa devirler

::: theorem thm:prim-jordan-three (Transpozisyonlar ve 3-devirler) {lean="none: Mathlib has this theorem, and the tie is not made yet"}
$G$, derecesi $n$ olan ilkel bir permütasyon grubu olsun. $G$ bir transpozisyon içeriyorsa $G = S_n$ olur. $G$ bir 3-devir içeriyorsa $G \ge A_n$ olur.
:::

::: proof
$c \in G$, $p = 2$ ya da $p = 3$ olmak üzere uzunluğu $p$ olan bir devir olsun, $Z$ onun yerinden oynattığı $p$ noktanın kümesi olsun ve $Y = X \setminus Z$ olsun. $n = p$ ise $G$, $S_2$ ya da $A_3$ olan $\langle c \rangle$'yi içerir. $n > p$ olsun. $G_{(Y)}$ grubu $c$'yi içerir. Demek ki $Z$ üzerinde geçişlidir ve $p$ asal olduğundan orada ilkeldir (@prop:prim-two-transitive). $m = n - p$ ile @lem:prim-jordan-set gereğince $G$ grubu $(n - p + 1)$ kat geçişlidir.

$p = 2$ ise $G$, $(n - 1)$ kat geçişlidir ve @lem:prim-one-point-more $|G| \ge n(n - 1) \cdots 2 = n!$ verir. $p = 3$ ise $G$, $(n - 2)$ kat geçişlidir ve $|G| \ge n!/2$ olur. Demek ki $G$'nin $S_n$ içindeki indeksi 1 ya da 2'dir ve $G$ normaldir. Mertebesi en çok 2 olan $S_n/G$ grubunda her $a = (a^{2})^{2}$ 3-devri bir kare olur, dolayısıyla 1 olur. Demek ki $G$ bütün 3-devirleri içerir ve bunlar @prop:alt-three-cycles-generate gereğince $A_n$'yi üretir.
:::

Teoreme göre $A_n$'yi içermeyen ilkel bir grupta 1'den farklı her eleman en az 4 noktayı yerinden oynatır. Sık sık daha fazlasını oynatır. Mertebesi 95 040 olan karıştırma grubunda 1'den farklı her eleman 12 yerin en az 8'ini yerinden oynatır. $\mathrm{PGL}_2(5)$'te 1'den farklı her eleman 6 noktanın en az 4'ünü yerinden oynatır.

## Asal uzunluklu devirler

::: theorem thm:prim-jordan-prime (Asal uzunluklu devirler) {lean="none: Mathlib has this theorem, and the tie is not made yet"}
$G$, derecesi $n$ olan ilkel bir permütasyon grubu olsun ve $p \le n - 3$ olan bir $p$ asalı için uzunluğu $p$ olan bir devir içersin. O zaman $G \ge A_n$ olur.
:::

Bu, en çok kullanılan **ilkel gruplar üzerine Jordan teoremi**dir (theorem of Jordan on primitive groups).

::: proof
$c \in G$ bu devir, $Z$ onun yerinden oynattığı $p$ noktanın kümesi, $Y = X \setminus Z$ ve $m = |Y| = n - p \ge 3$ olsun. Plan, $G$'nin, $c$'yi merkezleyen ve $Y$'yi bir 3-devir olarak permüte eden bir elemanını bulmaktır. Bunun bir kuvveti $G$'de bir 3-devirdir ve @thm:prim-jordan-three ispatı bitirir.

*Grubun geçişliliği yüksektir.* Önceki gibi $H = G_{(Y)}$, $c$'yi içerir, bu yüzden $Z$'nin $p$ noktası üzerinde geçişli ve ilkeldir. @lem:prim-jordan-set gereğince $G$, $(m + 1)$ kat geçişlidir. Özellikle $K = G_{\{Y\}}$ kümesel sabitleyeni $Y$'nin her permütasyonunu indükler. $H$ grubu, $K$'nin $Y$ üzerindeki etkisinin çekirdeğidir, bu yüzden $H \trianglelefteq K$'dir.

*Bir Sylow alt grubu.* $P = \langle c \rangle$ olsun. $H$ grubu $Z$ üzerinde sadık olarak etki eder, bu yüzden $|H|$, $p!$'i böler ve $p^2$, $p!$'i bölmez. Dolayısıyla $P$, $H$'nin bir Sylow $p$-alt grubudur. Frattini argümanı (@prop:syl-frattini), $N = N_K(P)$ olmak üzere $K = HN$ verir. $H$, $Y$'nin her noktasını sabit bıraktığından $N$ grubu da $Y$'nin her permütasyonunu indükler.

*Bir komütatör.* $N$ grubu $P$ üzerinde eşlemeyle etki eder ve çekirdek $C = C_K(P)$'dir. Demek ki $N/C$, @prop:hom-aut-cyclic gereğince değişmeli olan $\operatorname{Aut}(P)$'nin bir alt grubuna izomorftur. Dolayısıyla $N$'nin elemanlarının her komütatörü $C$'dedir. $Y$'nin üç $y_1, y_2, y_3$ noktasını alın ve $Y$ üzerinde $(y_1\ y_2)$ ve $(y_1\ y_3)$ transpozisyonlarını indükleyen $a, b \in N$ elemanlarını alın. $d = aba^{-1}b^{-1}$ komütatörü $C$'dedir. $Y$ üzerinde $(y_1\ y_2)(y_1\ y_3)$'ün karesini indükler ve bu bir 3-devirdir.

*Bir kuvvet.* $Z$ üzerinde $d$ elemanı $c$ devriyle değişmelidir. $\langle c \rangle$ grubu $Z$ üzerinde geçişli ve değişmelidir ve @thm:prim-centralizer gereğince $\operatorname{Sym}(Z)$ içindeki merkezleyeninin $p$ elemanı vardır. Demek ki $d$, $Z$ üzerinde $c$'nin bir kuvveti olarak etki eder ve $d^p$, $Z$'nin her noktasını sabit bırakır. $p \ne 3$ ise $d^p$, $Y$ üzerinde bir 3-devirdir ve $G$'nin yalnızca üç noktayı yerinden oynatan bir elemanıdır. $p = 3$ ise $c$'nin kendisi bir 3-devirdir. İki durumda da @thm:prim-jordan-three gereğince $G \ge A_n$ olur.
:::

::: pitfall pit:prim-jordan-limits (Bütün koşullar gereklidir)
$p \le n - 3$ sınırı iyileştirilemez. Derecesi 6 olan $\mathrm{PGL}_2(5)$ grubu, uzunluğu $5 = n - 1$ olan bir devir içerir. Derecesi 9 olan $\mathrm{PGL}_2(8)$ grubunun mertebesi 504'tür ve bu grup, $a$'nın mertebesi 7 olmak üzere $x \mapsto ax$ dönüşümünü içerir. Bu, uzunluğu $7 = n - 2$ olan bir devirdir. Uzunluğu $p = n$ olan bir devir, ürettiği devirli grubun içindedir.

Grup ilkel olmalıdır. $(1\ 2\ 3)$ ve $(1\ 4)(2\ 5)(3\ 6)$ permütasyonları 6 nokta üzerinde, bir 3-devir içeren geçişli bir grup üretir. Bu grubun yalnızca 18 elemanı vardır ve blokları $\{1, 2, 3\}$ ve $\{4, 5, 6\}$'dır.
:::

Ya uzunluğu asal olmayan devirler? Sonlu basit grupların sınıflandırılmasıyla, en az üç noktayı sabit bırakan bir devir içeren ilkel bir grubun $A_n$'yi içerdiği ispatlanabilir [@jones2014]. Sıradaki kısımdaki test için asallar yeter.

::: check chk:prim-jordan
1. Derecesi 10 olan ilkel bir grup, devir tipi $5 \cdot 2 \cdot 2 \cdot 1$ olan bir permütasyon içeriyor. Grubun $A_{10}$'u içerdiğini gösterin.
2. @thm:prim-jordan-prime ispatının hangi parçası $m = 2$ için geçersizdir?
3. Derecesi 7 olan geçişli bir grup bir transpozisyon içeriyor. Bu hangi gruptur?
:::
