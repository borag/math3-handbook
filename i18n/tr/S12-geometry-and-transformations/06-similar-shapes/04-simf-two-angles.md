---
title: İki eşit açı
source: content/S12-geometry-and-transformations/06-similar-shapes/04-simf-two-angles.md
source_hash: "c2e7bf53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki üçgenin benzer olduğunu göstermek için büyütmeyi ve hareketleri bulmamız gerekmez. Bölüm 5'teki eşlik gibi, kısa bir kural yeterlidir. Benzer üçgenler için bu kural yalnızca iki açıya ihtiyaç duyar.

## AA benzerlik kuralı

::: theorem thm:simf-aa (AA benzerlik kuralı)
$ABC$ ve $DEF$ üçgenleri için şunlar doğru olsun:
$$
\angle A = \angle D, \qquad \angle B = \angle E.
$$
O zaman $ABC \sim DEF$ olur. Yani $\angle C = \angle F$ ve
$$
\frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA}.
$$
:::

AA adı “açı, açı” demektir. @thm:simf-aa ile verilen önerme **AA benzerlik kuralı**dır. @fig:simf-aa-proof ispatın iki adımını gösteriyor: önce doğru büyüklüğe büyütme, sonra Bölüm 5'teki AKA eşlik kuralı.

::: figure fig:simf-aa-proof {fig=s12-simf-aa-proof width=0.85}
AA kuralının ispatı. $A$ merkezli, $k = DE \div AB$ ölçek çarpanlı büyütme $ABC$'yi $AB_1C_1$'e götürür ve $AB_1 = DE$ olur. Sonra $AB_1C_1$ ile $DEF$'nin bir kenarı ve bu kenarın uçlarındaki iki açı eşittir, bu yüzden eştirler.
:::

::: proof
$k = DE \div AB$ olsun. $A$ merkezli, $k$ ölçek çarpanlı büyütme $B$'yi $B_1$'e, $C$'yi $C_1$'e götürür. O zaman $AB_1 = k \times AB = DE$ olur.

$AB_1C_1$'in $A$'daki açısının kolları, $ABC$'nin $A$'daki açısının kollarıyla aynıdır, çünkü $B_1$, $AB$ ışını üzerinde ve $C_1$, $AC$ ışını üzerindedir. Bu yüzden bu açı $\angle A$'ya, dolayısıyla $\angle D$'ye eşittir. $B_1$'deki açı, @prop:simf-basic gereğince $\angle B$'ye, dolayısıyla $\angle E$'ye eşittir.

Böylece $AB_1C_1$ ile $DEF$ için $AB_1 = DE$ olur ve bu kenarların uçlarındaki açılar eşittir. @thm:cng-asa gereğince $AB_1C_1 \cong DEF$ olur. Bir öteleme, yansıma ve dönme zinciri $AB_1C_1$'i $DEF$'nin üzerine götürür. Büyütme ve ardından bu zincir $ABC$'yi $DEF$'nin üzerine götürür, yani $ABC \sim DEF$ olur. Gerisi @prop:simf-parts ile çıkar.
:::

Bölüm 2'deki üçgenin iç açıları toplamı neden iki açının yeterli olduğunu açıklar. Bir üçgenin iki açısı başka bir üçgenin iki açısına eşitse, @cor:asum-third-angle gereğince üçüncü açılar da eşittir. Bu yüzden AA kuralı şunu söyler: üç açısı aynı olan üçgenler benzerdir. İki dik üçgen için bir çift daha eşit açı yeterlidir.

Bunu @sec:simf-similar ile karşılaştırın. Dörtgenlerde eşit açılar benzer şekiller vermiyordu. Üçgenlerde veriyor. Bir kare, açıları değişmeden dikdörtgene dönüşebilir. Bir üçgen ise açıları değişmeden biçimini değiştiremez.

## Gölgelerden yükseklikler

Güneş çok uzaktadır, bu yüzden ışınları paraleldir. Aynı anda düz zeminde her yerde zeminle aynı açıyı yaparlar. @fig:simf-shadow güneşteki bir ağacı ve bir sopayı gösteriyor.

::: figure fig:simf-shadow {fig=s12-simf-shadow width=0.85}
Aynı anda düz zeminde bir ağaç ve bir sopa. Sopa 1.5 m yüksekliğinde ve gölgesi 2 m uzunluğunda. Ağacın gölgesi 12 m uzunluğunda. Güneş ışınları paraleldir, bu yüzden iki dik üçgenin açıları aynıdır.
:::

::: example ex:simf-shadow (Bir ağacın yüksekliği)
1.5 m'lik bir sopa dik duruyor ve 2 m'lik bir gölge düşürüyor. Aynı anda bir ağacın gölgesi 12 m uzunluğunda. Ağaç kaç metre yüksekliğinde?

Adım 1. Sopa ve ağaç diktir, bu yüzden her biri zeminle bir dik açı yapar.

Adım 2. Güneş ışınları paraleldir ve zemin bir kesendir. Bu yüzden ışınlarla zemin arasındaki açılar yöndeş açılardır ve @prop:apl-corresponding gereğince eşittir.

Adım 3. @thm:simf-aa gereğince ağacın üçgeni ile sopanın üçgeni benzerdir. Gölgeler karşılıklı kenarlardır, bu yüzden ölçek çarpanı $k = 12 \div 2 = 6$'dır.

Adım 4. Ağacın yüksekliği $6 \times 1.5 = 9$ m'dir.
:::

Cevabı tek bir oran denklemi olarak da yazabilirsiniz. Ağacın yüksekliği $h$ ise
$$
\frac{h}{1.5} = \frac{12}{2}, \qquad h = 1.5 \times 6 = 9.
$$

## Nehrin genişliği

Şimdi girişteki Mai'ye ve nehre dönelim. @fig:simf-river onun dört çubuğunu gösteriyor.

::: figure fig:simf-river {fig=s12-simf-river width=0.55}
Mai'nin çubukları, yukarıdan görünüş. $A$ ve $C$'deki açılar dik açıdır ve $B$'deki iki açı ters açılardır. Bu yüzden $ABT$ ve $CBD$ üçgenleri benzerdir ve $AT \div CD = AB \div CB$ olur.
:::

::: example ex:simf-river (Nehrin karşısı)
$A$ çubuğu $T$ ağacının tam karşısındadır. Mai $AB = 12$ m, $BC = 4$ m ve $CD = 5$ m ölçüyor. $A$ ve $C$'deki açılar dik açıdır ve $T$, $B$, $D$ aynı doğru üzerindedir. Nehir kaç metre genişliğinde?

Adım 1. $ABT$ ve $CBD$ açıları ters açılardır, bu yüzden @thm:apl-vertically-opposite gereğince eşittir.

Adım 2. $A$ ve $C$'deki açılar dik açıdır. @thm:simf-aa gereğince $ABT \sim CBD$ olur.

Adım 3. $AB$ kenarı $CB$ kenarının karşılığıdır, bu yüzden $CBD$'den $ABT$'ye ölçek çarpanı $12 \div 4 = 3$'tür.

Adım 4. $AT$ kenarı $CD$ kenarının karşılığıdır, bu yüzden $AT = 3 \times 5 = 15$ m'dir. Nehir 15 m genişliğindedir.
:::

Bölüm 5'te bir haritacı bir nehrin genişliğini iki eş üçgenle bulmuştu. O yöntem, nehrin genişliği kadar nehirden uzağa yürümeyi gerektiriyordu. Mai nehirden yalnızca 5 m uzaklaşır, çünkü $BC$'yi kısa tutabilir ve ölçek çarpanıyla çarpabilir.

::: check chk:simf-two-angles
1. Bir üçgenin açıları $50^\circ$ ve $60^\circ$. Başka bir üçgenin açıları $60^\circ$ ve $70^\circ$. Bu üçgenler benzer mi?
2. 2 m'lik bir direk 3 m'lik bir gölge düşürüyor. Aynı anda bir binanın gölgesi 18 m. Bina kaç metre yüksekliğinde?
3. İki dik üçgenin her birinin bir açısı $30^\circ$. Bu üçgenler benzer mi? Neden?
:::
