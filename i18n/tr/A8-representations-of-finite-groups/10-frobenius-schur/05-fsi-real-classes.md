---
title: "Gerçek sınıflar ve gerçek karakterler"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/05-fsi-real-classes.md
source_hash: "8647a3a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gerçek sınıflar

@prop:chor-basic gereğince $\chi(g^{-1}) = \overline{\chi(g)}$'dir, dolayısıyla $g$, $g^{-1}$'e eşlenik olduğunda bir karakterin $g$'deki değeri gerçektir.

::: definition def:fsi-real-class (Gerçek sınıf)
$g$, $g^{-1}$'e eşlenikse $g \in G$ elemanına **gerçek eleman** (real element) denir. Elemanlarının terslerini içeren bir eşlenik sınıfına **gerçek sınıf** (real class) denir.
:::

::: lean def:fsi-real-class
:::

@sec:ctab-columns kısmına göre $g^{-1}$'in sütunu $g$'nin sütununun eşleniğidir, dolayısıyla bir sınıf ancak ve ancak sütunu gerçekse gerçektir. $\sigma$ ve $\sigma^{-1}$'in devir tipleri aynı olduğundan $S_n$'de her sınıf gerçektir. $A_4$'te $1$ ve $(1\ 2)(3\ 4)$'ün sınıfları gerçektir, $(1\ 2\ 3)$ ve $(1\ 3\ 2)$'nin sınıfları ise birbirinin tersidir. $C_7$'de yalnızca $1$'in sınıfı gerçektir (@fig:fsi-real-classes).

::: figure fig:fsi-real-classes {fig=a8-fsi-real-classes width=0.95}
Sınıflar üzerindeki $C \mapsto C^{-1}$ dönüşümü. Sol: $A_4$; dönüşüm burada $1$ ve $(1\ 2)(3\ 4)$'ün sınıflarını sabit bırakır ve $3$-devirlerin iki sınıfının yerlerini değiştirir. Sağ: $C_7$; dönüşüm burada yalnızca $1$'i sabit bırakır ve $g^k$ ile $g^{7 - k}$'nin yerlerini değiştirir.
:::

$A_4$'te iki gerçek sınıf ve iki gerçek değerli karakter, $1$ ve $\psi$ vardır. $C_7$'de tek bir gerçek sınıf ve tek bir gerçek değerli karakter vardır. Bu bir rastlantı değildir.

::: proposition prop:fsi-real-count (Gerçek karakterler ve gerçek sınıflar) {lean="none: the proof needs Brauer's permutation lemma on the character table, which is left to a later pass"}
$G$'nin gerçek değerli indirgenemez karakterlerinin sayısı, $G$'nin gerçek sınıflarının sayısıdır.
:::

::: proof
$\chi_1, \dots, \chi_r$ indirgenemez karakterler ve $g_1, \dots, g_r$ sınıfların temsilcileri olsun; $X$ de $X_{st} = \chi_s(g_t)$ olan tablo olsun. Karmaşık eşlenik alma satırları permüte eder: $\overline{\chi_s}$ bir indirgenemez karakterdir, dolayısıyla bir $\alpha$ permütasyonu için $\overline{\chi_s} = \chi_{\alpha(s)}$ olur. Sütunları da permüte eder: $\overline{\chi(g_t)} = \chi(g_t^{-1}) = \chi(g_{\beta(t)})$'dir; burada $g_{\beta(t)}$, $g_t^{-1}$'in sınıfının temsilcisidir. $P$ ve $Q$, $\alpha$ ve $\beta$'nın permütasyon matrisleri olsun; öyle ki $PX$'in $s$ satırı $X$'in $\alpha(s)$ satırı, $XQ$'nun $t$ sütunu $X$'in $\beta(t)$ sütunudur. O zaman
$$ \overline{X} = PX = XQ . $$
@thm:chor-orthogonality gereğince $X$'in satırları doğrusal bağımsızdır, dolayısıyla $X$ tersinirdir ve $P = XQX^{-1}$ olur. Benzer matrislerin izleri aynıdır. $P$'nin izi $\alpha(s) = s$ olan $s$'lerin sayısı, yani gerçek değerli $\chi_s$'lerin sayısıdır. $Q$'nun izi gerçek sınıfların sayısıdır.
:::

Bu akıl yürütme *Brauer'in permütasyon lemması*dır. Tersinir bir matrisin satırlarını $\alpha$ ile permüte etmek, sütunlarını $\beta$ ile permüte etmekle aynı matrisi veriyorsa, $\alpha$ ve $\beta$'nın sabit bıraktığı noktaların sayısı aynıdır. @fig:fsi-conjugation iki permütasyonu $A_4$ için gösterir. Önerme, karakterlerin sınıflarla bir eşlemesini vermez.

::: figure fig:fsi-conjugation {fig=a8-fsi-conjugation width=0.85}
$A_4$'ün tablosu üzerinde karmaşık eşlenik alma, $\chi_2$, $\chi_3$ satırlarının yerlerini ve $(1\ 2\ 3)$, $(1\ 3\ 2)$ sütunlarının yerlerini değiştirir. Permütasyonlardan biri iki satırı, öteki iki sütunu sabit bırakır.
:::

## Mertebesi tek sayı olan gruplar

::: corollary cor:fsi-odd-order (Mertebesi tek sayı olan gruplar) {lean="none: the proof rests on the count of the real valued irreducible characters by the real classes, which is left to a later pass"}
$|G|$ tek sayı olsun. O zaman aşikâr karakter, $G$'nin gerçek değerli olan yegâne indirgenemez karakteridir. Öteki her indirgenemez karakter karmaşık tiplidir.
:::

::: proof
$g$ gerçek ve $hgh^{-1} = g^{-1}$ olsun. O zaman $h^2 g h^{-2} = g$ olur, dolayısıyla $h^2$, $g$ ile değişmelidir. $h$'nin $m$ mertebesi tek sayıdır, dolayısıyla $h = (h^2)^{(m + 1)/2}$ de $g$ ile değişmelidir. Demek ki $g = hgh^{-1} = g^{-1}$ ve $g^2 = 1$ olur. $|G|$ tek sayı olduğundan $g = 1$'dir. Demek ki $1$'in sınıfı yegâne gerçek sınıftır ve @prop:fsi-real-count gereğince aşikâr karakter, gerçek değerli olan yegâne indirgenemez karakterdir.
:::

Demek ki öteki indirgenemez karakterler $\chi \ne \overline{\chi}$ çiftleri oluşturur ve sınıfların sayısı tek sayıdır. @exr:fsi-odd-squares göstergeyle ikinci bir ispat verir.

::: check chk:fsi-real-classes
1. $D_4$'ün ve $Q_8$'in her sınıfının gerçek olduğunu gösterin.
2. $C_6$'nın gerçek sınıflarını ve gerçek değerli karakterlerini bulun.
3. Mertebesi $15$ olan bir grubun kaç tane gerçek değerli indirgenemez karakteri vardır?
:::
