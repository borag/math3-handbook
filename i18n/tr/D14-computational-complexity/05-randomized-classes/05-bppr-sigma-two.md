---
title: Polinom hiyerarşisinde BPP
source: content/D14-computational-complexity/05-randomized-classes/05-bppr-sigma-two.md
source_hash: "52fbd8fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{RP} \subseteq \mathrm{NP}$ olduğunu biliyoruz: kabul eden bir rastgele seçim kelimesi bir sertifikadır. $\mathrm{BPP}$ için kabul eden bir kelime hiçbir şey ispatlamaz, çünkü eleman olmayan bir girdinin de böyle kelimeleri olabilir. $\mathrm{BPP} \subseteq \mathrm{NP}$ olup olmadığı 25 Aralık 2026'da bilinmiyordu. Ama iki niceleyici yeter.

::: theorem thm:bppr-sigma-two (Sipser, Gács, Lautemann) {lean="none: Mathlib has no classes defined by coins and no polynomial hierarchy"}
$\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$.
:::

M. Sipser $\mathrm{BPP}$'nin hiyerarşi içinde olduğunu ispatladı, P. Gács da düzeyini buldu [@sipser1983]. Buradaki kısa ispat C. Lautemann'ındır [@lautemann1983]. Hiyerarşinin sınıfları için bkz. @def:phie-hierarchy.

Fikir: $S_x \subseteq \{0, 1\}^m$, $x$'i kabul eden rastgele seçim kelimelerinin kümesi olsun. $x \in A$ ise $S_x$ neredeyse her şeydir. $x \notin A$ ise çok küçük bir parçadır. $u \in \{0, 1\}^m$ için
$$ S_x \oplus u = \{ s \oplus u : s \in S_x \} $$
kümesine $S_x$'in $u$ ile *kaydırılmış* hâli diyelim; burada $\oplus$, her yerdeki harfleri $2$ modülüne göre toplar. Büyük bir kümenin birkaç kaydırması bütün uzayı örter (@fig:bppr-shifts). Küçük bir kümenin aynı sayıda kaydırması onu örtemez. “Her noktayı örten kaydırmalar vardır” cümlesinin biçimi $\exists \forall$ biçimidir.

::: figure fig:bppr-shifts {fig=d14-bppr-shifts width=0.95}
Hücreler olarak, uzunluğu $4$ olan $16$ kelime. Solda $14$ kelimelik bir küme ve bir $u$ kelimesiyle kaydırılmışı: birlikte bütün hücreleri örterler. Sağda $2$ kelimelik bir küme ve onun dört kaydırması: en çok $8$ hücre örterler.
:::

::: example ex:bppr-shifts (On altı kelimenin on dördü)
$m = 4$ olsun ve $S$'nin $14$ kelimesi olsun, $a$ ve $b$ dışındaki bütün kelimeler (@fig:bppr-shifts). $S \oplus u_1$ kümesinde yalnızca $a \oplus u_1$ ve $b \oplus u_1$, $S \oplus u_2$ kümesinde yalnızca $a \oplus u_2$ ve $b \oplus u_2$ eksiktir. Ortak bir eksik kelime ancak ve ancak $u_1 \oplus u_2$, $0$ ya da $a \oplus b$ ise vardır. Demek ki her $u_1$ için, $16$ tane $u_2$ kelimesinin $14$'ü her şeyi örten iki kaydırma verir.

Yalnızca $2$ kelimesi olan bir küme, dört kaydırmayla en çok $4 \cdot 2 = 8$ kelime örter.
:::

$m$ kaydırma olacak, dolayısıyla hata $\frac1m$'den küçük olmalıdır. @sec:bppr-amplify kısmındaki oylama $m$'yi $k$ katına çıkarır, ama hata $k$'ye göre üstel olarak azalır.

::: proof
*Hatası küçük bir makine.* $M$, $A \in \mathrm{BPP}$ için, uzunluğu $n$ olan girdilerde $p = p(n) \geq 1$ para kullanan bir makine olsun. $M$'yi $k = 90p$ kez çalıştırın ve çoğunluğu alın. Bunun için $m = 90 p^2$ para gerekir. @thm:bppr-amplification içindeki gibi, $\frac16$ avantajıyla, hata en çok şudur:
$$ e^{-2k/36} = e^{-5p} < \frac{1}{90 p^2} = \frac1m . $$
Eşitsizlik için: $90 p^2 e^{-5p}$, $p = 1$ için $0.606\ldots$'dır. $p$'den $p + 1$'e geçerken $\bigl( 1 + \frac1p \bigr)^2 e^{-5} \leq 4 e^{-5} < 1$ çarpanıyla değişir.

$S_x \subseteq \{0, 1\}^m$, yeni makinenin $x$'i kabul ettiği rastgele seçim kelimelerinin kümesi olsun. Şunu iddia ediyoruz:
$$ x \in A \iff \exists u_1, \dots, u_m \; \forall r \; \; r \oplus u_i \in S_x \text{, en az bir değer için: } i , $$ {#eq:bppr-shifts}
burada bütün kelimelerin uzunluğu $m$'dir. $r \oplus u_i \in S_x$ ile $r \in S_x \oplus u_i$ aynı şeyi söyler.

*Elemanlar.* $x \in A$ olsun. $u_1, \dots, u_m$ kelimelerini bağımsız ve düzgün dağılımla seçin. $r$'yi sabitleyin. O zaman her $r \oplus u_i$ kelimesi düzgün dağılımlıdır, dolayısıyla $\frac1m$'den küçük olasılıkla $S_x$'in dışındadır. $m$ kelime bağımsızdır, dolayısıyla hepsi birden $m^{-m}$'den küçük olasılıkla $S_x$'in dışındadır. Birleşim sınırı gereğince en az bir $r$'nin örtülmeme olasılığı şundan küçüktür:
$$ 2^m \cdot m^{-m} = \Bigl( \frac2m \Bigr)^m < 1 . $$
Demek ki $u_1, \dots, u_m$ için en az bir seçim bütün $r$'leri örter.

*Eleman olmayanlar.* $x \notin A$ olsun. O zaman $|S_x| < \frac{2^m}{m}$ olur. $m$ tane $S_x \oplus u_i$ kümesinin birlikte $2^m$'den az elemanı vardır. Demek ki kaydırmaların her seçimi için en az bir $r$ örtülmez.

*Düzey.* $x$, $u_1, \dots, u_m$ ve $r$ verildiğinde, deterministik bir makine $m$ tane $r \oplus u_i$ kelimesini hesaplar ve yeni makineyi, rastgele seçimler olarak bunların her biriyle çalıştırır. Bu polinom zaman alır. Birinci bloğun $m^2$ harfi vardır. $r$'ye de $m^2$ harf verir ve ilk $m$ tanesi dışındakileri göz ardı ederiz. Böylece @eq:bppr-shifts, $k = 2$ ile @def:phie-hierarchy tanımındaki biçimdedir ve $A \in \Sigma_2^p$ olur.

*Öbür sınıf.* $\overline{A}$ tümleyeni de $\mathrm{BPP}$ içindedir: $M$'nin cevaplarının yerlerini değiştirin. Böylece $\overline{A} \in \Sigma_2^p$, yani $A \in \Pi_2^p$ olur.
:::

Niceleyiciler üzerine bir teorem şimdi paralar üzerine bir teorem verir.

::: corollary cor:bppr-p-np (P = NP ise paralar yardımcı olmaz) {lean="none: Mathlib has no such classes"}
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{BPP} = \mathrm{P}$ olur.
:::

::: proof
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{NP}$ tümleyen altında kapalıdır, dolayısıyla $\Sigma_1^p \subseteq \Pi_1^p$ olur. $k = 1$ ile @thm:phie-collapse gereğince hiyerarşinin bütünü $\mathrm{NP}$'dir, bu da $\mathrm{P}$'dir. Teorem gereğince $\mathrm{BPP} \subseteq \mathrm{P}$ olur.
:::

@fig:bppr-classes, sınıflar hakkında ispatladıklarımızı bir araya getirir. Çoğu ikili için kapsamanın kesin kapsama olup olmadığını bilmiyoruz. Örneğin $\mathrm{BPP} = \mathrm{NEXP}$ olup olmadığı 25 Aralık 2026'da açıktı.

::: figure fig:bppr-classes {fig=d14-bppr-classes width=0.8}
Rastgele sınıflar ve komşuları. Bir çizgi, bir sınıftan yukarıdaki daha büyük bir sınıfa gider. Boyalı sınıflar paralarla tanımlanır.
:::

::: check chk:bppr-sigma-two
1. $S$, uzunluğu $4$ olan $16$ kelimenin $15$'ini içersin. Kaç $(u_1, u_2)$ ikilisi bütün kelimeleri örtmez?
2. İspatta, hatanın $\frac1m$'den küçük olduğunu elemanlar için nerede kullanıyoruz? Eleman olmayanlar için nerede?
3. Teoremi kullanarak $\mathrm{NP} \subseteq \mathrm{BPP}$ ise $\mathrm{NP} \subseteq \Pi_2^p$ olduğunu gösterin. Bu neden yeni bir şey değildir?
:::
