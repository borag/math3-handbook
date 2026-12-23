---
title: Her tümcede üç literal
source: content/D12-algorithms/12-cook-levin/03-ckl-three-sat.md
source_hash: "4c558fe0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## CNF-SAT'tan 3-SAT'a

Sonraki kısımlardaki indirgemeler, bütün tümceleri aynı küçük uzunlukta olan formüllerden başlar. Bir tümce için düzenek de bir çizgenin ya da bir sayının sabit bir parçası olur.

::: definition def:ckl-three-sat (3-SAT)
CNF-SAT'ın, her tümcesinde üç farklı değişken üzerinde tam üç literal bulunan formüllerle sınırlanmış hâline **3-SAT** denir.
:::

::: lean def:ckl-three-sat
:::

::: theorem thm:ckl-three-sat (3-SAT NP-tamdır) {lean="none: the proof needs the theorem of Cook and Levin, which this library has not stated yet"}
3-SAT NP-tamdır.
:::

::: proof
3-SAT, CNF-SAT'ın özel bir durumu olduğu için NP içindedir. CNF-SAT'ı ona tümce tümce indirgeriz. Önce her tümceden tekrar eden literalleri atın. Bir literali ve onun değillemesini birlikte içeren her tümceyi de atın, çünkü her atama onu sağlar. $C = (\ell_1 \vee \dots \vee \ell_k)$ geriye kalan bir tümce olsun ve $y$, $z$, $y_1, y_2, \dots$ her tümce için farklı olan yeni değişkenler olsun.

- $k = 3$ ise $C$'yi tutun.
- $k = 2$ ise $(\ell_1 \vee \ell_2 \vee y) \wedge (\ell_1 \vee \ell_2 \vee \neg y)$ kullanın.
- $k = 1$ ise işaretlerin dört seçiminin tümüyle $(\ell_1 \vee \pm y \vee \pm z)$ biçimindeki dört tümceyi kullanın.
- $k = 0$ ise üç yeni değişken üzerinde işaretlerin bütün seçimleriyle sekiz tümce kullanın. Hiçbir atama bunları sağlamaz, boş tümceyi de hiçbir atama sağlamaz.
- $k \ge 4$ ise şu zinciri kullanın:
$$
(\ell_1 \vee \ell_2 \vee y_1) \wedge (\neg y_1 \vee \ell_3 \vee y_2) \wedge (\neg y_2 \vee \ell_4 \vee y_3) \wedge \dots \wedge (\neg y_{k-3} \vee \ell_{k-1} \vee \ell_k).
$$

$k \le 2$ için, aynı $\ell$ kısmına sahip yeni tümceler yalnızca yeni değişkenlerin işaretlerinde farklıdır. Bu yüzden yeni tümcelerden birinin bütün yeni literalleri yanlıştır ve grup, bir atama için ancak ve ancak o atama $C$'yi sağlıyorsa sağlanır.

$k \ge 4$ için, bir atamanın $\ell_t$'yi doğru yaptığını varsayın. $y_i$'yi $i \le t - 2$ için doğru, $i \ge t - 1$ için yanlış alın. O zaman zincirin her tümcesinde doğru bir literal vardır: $\ell_t$'den önceki tümcelerde $y_i$, $\ell_t$'nin tümcesinde $\ell_t$, sonrakilerde $\neg y_i$. Tersine, bütün $\ell_i$ yanlış olsun. O zaman birinci tümce $y_1$'i doğru olmaya zorlar, ikinci tümce $y_2$'yi doğru olmaya zorlar ve bu böyle $y_{k-3}$'e kadar sürer, son tümce ise yanlış olur. Böylece zincir, $y_i$ için uygun değerlerle, ancak ve ancak $C$ sağlanıyorsa sağlanabilir.

Yeni formülde her kısa tümce için en çok $8$ tümce ve uzunluğu $k \ge 4$ olan bir tümce için $k - 2$ tümce vardır. Bu yüzden büyüklüğü $O(|\varphi|)$'dir ve tek bir geçişle yazılır. Her tümcenin yeni değişkenleri başka hiçbir tümcede görünmediği için, özgün formül ancak ve ancak yenisi sağlanabiliyorsa sağlanabilir.
:::

Paketin `ToThreeSAT` fonksiyonu ispatı durum durum izler. Testler onu, 0 ile 6 literal arasında tümceler içeren rastgele formüllere uygular. Her sonucun her tümcesinde farklı değişkenler üzerinde üç literal bulunduğunu ve sonucun ancak ve ancak girdi sağlanabiliyorsa sağlanabilir olduğunu kontrol ederler.

Üç sınırı güçlü bir anlamda keskindir. C. A. Tovey 1984'te, her değişken en çok dört tümcede geçtiğinde 3-SAT'ın hâlâ NP-tam olduğunu gösterdi [@tovey1984]. Ayrıca, her değişkenin en çok üç tümcede geçtiği bir 3-SAT formülünün her zaman sağlanabilir olduğunu gösterdi. @exr:ckl-four-occurrences ilk yarıyı ister.

## Her tümcede iki literal

Her tümcede iki literal olduğunda problem P içindedir. 2-SAT, CNF-SAT'ın en çok iki literalli tümcelerle sınırlanmış hâlidir.

::: proposition prop:ckl-two-sat (2-SAT P içindedir) {lean="none: the proof needs the implication graph of a formula and its strong components, which this library has not stated yet"}
2-SAT problemine, $n$ değişken ve $m$ tümce için $O(n + m)$ adımda karar verilir.
:::

::: proof
Tek literalli $\ell$ tümcesi $(\ell \vee \ell)$ ile aynıdır. Bölüm 6, her $(a \vee b)$ tümcesi için $\neg a$'dan $b$'ye ve $\neg b$'den $a$'ya bir yay bulunan çıkarım çizgesini kurar. Formülün ancak ve ancak hiçbir değişken değillemesiyle aynı güçlü bileşende değilse sağlanabilir olduğunu gösterir (@exr:gra-two-sat). Güçlü bileşenler $O(n + m)$ adım alır.
:::

Demek ki bir tümcede literal sayısının ikiden üçe çıkması, $\mathrm{P} = \mathrm{NP}$ olmadıkça, doğrusal zamandan NP-tamlığa geçiştir. Nedeni indirgemede görünür: iki literalli bir tümce iki çıkarımdır ve çıkarımlar bir çizgenin yolları boyunca zincirlenir. Üç literalli bir tümce “$a$ ve $b$ yanlışsa $c$ doğrudur” der ve aynı anda iki literal üzerindeki bir koşul, tek literallerden oluşan bir çizgeye sığmaz. Aynı örüntü @sec:ckl-colouring kısmında boyamalarda da görünür: iki renk kolaydır, üç renk zordur.

::: check chk:ckl-three-sat
1. $(x_1 \vee x_2 \vee x_3 \vee x_4 \vee x_5)$ tümcesi için zinciri yazın ve yalnızca $x_4$ doğru olduğunda yeni değişkenlere değer verin.
2. Farklı tümcelerin yeni değişkenleri neden farklı olmalıdır?
3. $(x_1 \vee x_2) \wedge (\neg x_1 \vee x_2) \wedge (\neg x_2 \vee x_1)$ formülünün çıkarım çizgesini yazın. Formül sağlanabilir mi?
:::
