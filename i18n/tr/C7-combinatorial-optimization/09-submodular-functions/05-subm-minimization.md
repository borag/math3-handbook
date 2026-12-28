---
title: "En küçük değer"
source: content/C7-combinatorial-optimization/09-submodular-functions/05-subm-minimization.md
source_hash: "5534834d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Atölyede $\{1, 2\}$ kümesinin değeri $-3$'tür. Atölye sahibi, daha iyi bir küme olmadığına ortağını bütün tablo olmadan nasıl ikna edebilir? Şu vektörü düşünün:
$$ x = (-2, -1, 1) = \tfrac13 (2, -5, 1) + \tfrac23 (-4, 1, 1) . $$
Bu, $B(f)$'nin iki köşesinin bir ortalamasıdır, dolayısıyla $x \in B(f)$'dir. Her $S$ kümesi için $f(S) \ge x(S)$'dir. $x(S)$ de en az bütün negatif elemanların toplamı, yani $-2 - 1 = -3$ kadardır. Bu, hiçbir değerin $-3$'ün altında olmadığını ispatlar. Ortak, her biri için üç soruyla iki açgözlü vektörü, bir ortalamayı ve bir toplamı kontrol eder.

Bir $x \in \mathbb{R}^E$ vektörü ve bir $S$ kümesi için $x^-(S) = \sum_{e \in S} \min(x_e, 0)$, $S$'deki negatif elemanların toplamı olsun. $f$, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon olsun. Her $x \in B(f)$ ve her $S \subseteq E$ için
$$ x^-(E) \le x^-(S) \le x(S) \le f(S) . $$ {#eq:subm-easy-half}
Demek ki taban politopunun her noktası $f$'nin bütün değerleri için bir alt sınır verir. Değeri en küçük olan bir küme bulma görevine **alt modüler fonksiyon en küçüklemesi** (submodular function minimization) denir. Sonraki teorem, en iyi alt sınırın kesin olduğunu söyler.

::: theorem thm:subm-min-max (En küçük değer ve taban politopu) {lean="none: Mathlib has no base polytopes; checked by the Go tests"}
$f$, sonlu bir $E$ kümesinin alt kümeleri üzerinde, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon olsun. O zaman
$$ \min \{f(S) : S \subseteq E\} = \max \{x^-(E) : x \in B(f)\} . $$ {#eq:subm-min-max}
$f$'nin bütün değerleri tam sayıysa maksimuma bir $x$ tam sayı noktasında ulaşılır.
:::

İspat, $x$'in hiç yer bırakmadığı kümelere bakar. $x \in P(f)$ için $x(S) = f(S)$ ise $S$'ye *sıkı* deriz.

::: lemma lem:subm-tight (Sıkı kümeler) {lean="none: serves the proofs of this chapter"}
$f$, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon ve $x \in B(f)$ olsun.

1. $S$ ve $T$ sıkıysa $S \cup T$ ve $S \cap T$ de sıkıdır.
2. $A \subseteq E$ olsun. Her $e \in A$ ve her $a \in E \setminus A$ için $e$'yi içeren ve $a$'yı içermeyen bir sıkı küme varsa $A$ sıkıdır.
3. $e \neq a$ olsun ve $e$'yi içerip $a$'yı içermeyen hiçbir sıkı küme bulunmasın. O zaman yeterince küçük her $\delta > 0$ için $x + \delta (\chi^{\{e\}} - \chi^{\{a\}})$ vektörü $B(f)$'dedir. $f$ ve $x$ tam sayılıysa $\delta = 1$ yeterince küçüktür.
:::

::: proof
*Madde 1.* $x(S) + x(T) = f(S) + f(T) \ge f(S \cup T) + f(S \cap T) \ge x(S \cup T) + x(S \cap T)$'dir. İlk ve son toplam eşittir, dolayısıyla her yerde eşitlik vardır.

*Madde 2.* $\emptyset$ ve $E$ kümeleri sıkıdır. $e \in A$'yı sabitleyin. Bütün $a \in E \setminus A$ için verilen sıkı kümelerin kesişimini alın; böyle bir $a$ yoksa $E$'yi alın. Madde 1 gereğince $e \in T_e \subseteq A$ olan bir $T_e$ sıkı kümesi elde ederiz. Bütün $e \in A$ üzerinden $T_e$'lerin birleşimi $A$'dır ve sıkıdır.

*Madde 3.* Yeni vektörün $E$ üzerindeki toplamı aynıdır. $S$ üzerindeki toplamı yalnızca $e \in S$ ve $a \notin S$ ise $x(S)$'den büyüktür ve o zaman $\delta$ kadar büyüktür. Bu kümelerin her biri için $f(S) - x(S) > 0$'dır. Demek ki $\delta$, bu farkların en küçüğü olabilir. Tam sayılı durumda her fark en az 1'dir.
:::

::: proof {of="thm:subm-min-max"}
@eq:subm-easy-half gereğince maksimum en çok minimum kadardır. Öbür yarı için $x^-(E)$'si en büyük olan $x \in B(f)$'yi seçin. Böyle bir $x$ vardır, çünkü $x^-(E)$, $x$'e göre süreklidir ve $B(f)$ kapalı, sınırlı ve boş olmayan bir kümedir. $f$ tam sayılıysa $x$'i bunun yerine $B(f)$'nin tam sayı noktaları arasından seçin. Bunlar sonlu sayıdadır ve @thm:subm-greedy gereğince en az bir tane vardır.

$x_e < 0$ ve $x_a > 0$ olsun. $e$'yi içerip $a$'yı içermeyen hiçbir sıkı küme olmasaydı, @lem:subm-tight lemmasının 3. maddesi gereğince, $\delta \le -x_e$ ve $\delta \le x_a$ olmak üzere bir $\delta$ miktarını $a$'dan $e$'ye taşıyabilirdik. Tam sayılı durumda $\delta = 1$ mümkündür. Bu, $x^-(E)$'yi $\delta$ kadar yükseltirdi. Ama $x$ en iyi seçimdi, dolayısıyla $e$'yi içeren ve $a$'yı içermeyen bir sıkı küme vardır.

$x_e < 0$ olan $e$'yi sabitleyin. $x_a > 0$ olan bütün $a$'lar için bu sıkı kümelerin kesişimi (hiçbir eleman pozitif değilse $E$), $e$'yi içeren ve hiçbir pozitif elemanı içermeyen bir $T_e$ sıkı kümesidir. $S$, $T_e$'lerin birleşimi olsun; hiçbir eleman negatif değilse $S = \emptyset$ olsun. O zaman $S$ sıkıdır, bütün negatif elemanları içerir ve hiçbir pozitif elemanı içermez. Demek ki $f(S) = x(S) = x^-(E)$'dir ve minimum en çok maksimum kadardır.
:::

::: example ex:subm-certificate (Bir sertifikayı okumak)
Kısım 9.4'teki yolu alın ve elemanları $1, -3, 1$ olan modüler fonksiyonu ekleyin. $\emptyset$, 1, 2, 3 için değerler $0, 2, -1, 2$'dir; 12, 13, 23, 123 için ise $-1, 4, -1, -1$'dir. $x = (0, -1, 0)$ vektörünün toplamı $-1 = f(E)$'dir ve sekiz kümenin hepsi için $x(S) \le f(S)$ olduğunu kontrol edebilirsiniz. Demek ki $x \in B(f)$'dir ve $x^-(E) = -1$ en küçük değerdir.

@eq:subm-easy-half içinde nerede eşitlik vardır? Bir $S$ kümesinin değeri ancak ve ancak $S$, $x$'in bütün negatif elemanlarını içeriyor, hiçbir pozitif elemanını içermiyor ve sıkı ise en küçüktür. Burada bunlar $\{2\}$, $\{1, 2\}$, $\{2, 3\}$ ve $\{1, 2, 3\}$ dört kümesidir. Birleşim ve kesişim altında kapalıdırlar; her alt modüler fonksiyonun en küçük kümeleri de öyledir (@exr:subm-minimizers).
:::

Bir sertifika ne kadar uzundur? $B(f)$'nin bir noktası köşelerin bir ortalamasıdır. Politop bir hiperdüzlemdedir, dolayısıyla Carathéodory teoremi (@thm:cvxs-caratheodory) gereğince $n$ köşe yeter. Demek ki çarpanlarıyla birlikte $n$ sıra alt sınırı ispatlar ve $n^2$ soru onları kontrol eder.

## Polinom zaman

Bir sertifika bir şeydir, kümeyi bulmanın hızlı bir yolu başka bir şeydir. İlk polinom zamanlı algoritma elipsoit yönteminden geldi [@grotschellovaszschrijver1981]. Onu, Kısım 2.8'in ispatsız ifade ettiği @thm:pldy-gls teoreminden türetiyoruz.

::: proposition prop:subm-polynomial (Polinom zamanda bir en küçük küme) {lean="none: rests on a theorem that is stated with its source"}
$f$, $E$'nin alt kümeleri üzerinde, değerleri tam sayı olan ve $f(\emptyset) = 0$ olan alt modüler bir fonksiyon olsun. $F \ge 1$, bütün $S$'ler için $\lvert f(S) \rvert \le F$ olan bilinen bir tam sayı olsun. Bir soru bir adım sayılırsa, değeri en küçük olan bir küme, $\lvert E \rvert$'ye ve $F$'nin basamak sayısına göre polinom olan bir zamanda bulunabilir.
:::

::: proof
*Bir çokyüzlü ailesi.* $0 \le q \le F$ olan bir $q$ tam sayısı için $f_q(\emptyset) = 0$ ve $S \neq \emptyset$ için $f_q(S) = f(S) + q$ olsun. Bu fonksiyon alt modülerdir. $S$ ve $T$ boş değilse @eq:subm-submodular eşitsizliğinin sağ yanı $2q$, sol yanı en çok $2q$ büyür. İkisinden biri boşsa eşitlik vardır. $P(f_q)$'nun eşitsizliklerinin katsayıları 0 ve 1'dir, sağ yanları ise mutlak değeri en çok $2F$ olan tam sayılardır.

*Optimizasyon.* $c$ rasyonel bir satır olsun. Bir $e$ için $c_e < 0$ ise $cx$'in $P(f_q)$ üzerinde maksimumu yoktur, çünkü $x_e$ sınırsızca düşebilir. Aksi hâlde açgözlü vektör @thm:subm-greedy gereğince optimaldir. Demek ki @thm:pldy-gls teoreminin 2. maddesi bu çokyüzlü sınıfı için geçerlidir. Teorem gereğince 1. madde de geçerlidir: rasyonel bir $y$ noktasının $P(f_q)$'da olup olmadığını polinom zamanda test edebiliriz.

*En küçük değer.* $y = 0$ alın. Bu nokta ancak ve ancak bütün $S \neq \emptyset$ için $f(S) \ge -q$ ise $P(f_q)$'dadır. $f(\emptyset) = 0$ olduğundan böyle $q$'ların en küçüğü $-\min f$'dir. $0, \dots, F$ üzerinde bir ikili arama onu en çok $\log_2 F + 2$ testle bulur. Bu testlerin cevapları kesindir, dolayısıyla değer de kesindir.

*Küme.* $E$'nin $e$ elemanlarının üzerinden geçin. $E - e$'nin alt kümeleri üzerindeki en küçük değer hâlâ aynıysa $e$'yi $E$'den kalıcı olarak silin. Sonunda hiçbir eleman silinemez. Demek ki kalan her en küçük küme, kalan bütün elemanları içerir ve bu elemanların kümesi bir en küçük kümedir.
:::

Demek ki problem teoride kolaydır. Ama elipsoit yöntemi yavaştır ve akış ve matroid algoritmalarından farklı olarak kümelerle ve değiştirmelerle çalışmaz. Schrijver 2000'de bu türden bir algoritma buldu [@schrijver2000], Iwata, Fleischer ve Fujishige de bir başkasını buldu [@iwatafleischerfujishige2001]. Adımlarının ve sorularının sayısı, $n$'nin, $f$'nin değerlerine bağlı olmayan bir polinomuyla sınırlıdır. Bunu ispatsız ifade ediyoruz; bu türden bir algoritma ve ispatı için bkz. [@schrijver2003, Bölüm 45]. Sonraki kısım, programlaması kısa olan başka bir yol gösterir.

::: check chk:subm-minimization
1. Atölyenin $(2, -5, 1)$ köşesi de bütün değerler için bir alt sınır verir. Hangisini? En küçük değerden ne kadar uzaktır?
2. $f$, $f(\emptyset) = 0$ olan monoton bir fonksiyon olsun. @eq:subm-min-max içindeki maksimum nedir ve hangi $x$ noktaları ona ulaşır?
3. $f(\emptyset) = 4$ olsun. Teoremi bu $f$ için nasıl kullanırsınız?
4. @prop:subm-polynomial önermesinin ispatında neden $f_q(\emptyset) = q$ değil de $f_q(\emptyset) = 0$ koyarız?
:::
