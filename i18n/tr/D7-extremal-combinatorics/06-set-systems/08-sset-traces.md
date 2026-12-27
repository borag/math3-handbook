---
title: İzler ve küpün ayrıtları
source: content/D7-extremal-combinatorics/06-set-systems/08-sset-traces.md
source_hash: "d8b7c5c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_{ij}$ kaydırmaları her üyenin büyüklüğünü korur. Bu kısımda eleman çıkaran, daha basit bir sıkıştırma kullanıyoruz. Bu sıkıştırma, izler üzerine bir teorem ve küpün ayrıtları üzerine bir teorem verir.

## Parçalanan kümeler

Bir $\mathcal{F}$ ailesinin bir $T$ kümesi üzerindeki *izi*, $\{ F \cap T : F \in \mathcal{F} \}$ ailesidir. İz, $T$ penceresinden bakınca $\mathcal{F}$'nin ne kadarını görebildiğinizi gösterir.

::: definition def:sset-shattered (Parçalanan küme)
Bir $\mathcal{F}$ ailesinin sonlu bir $T$ kümesi üzerindeki izi $T$'nin $2^{\lvert T \rvert}$ alt kümesinin hepsinden oluşuyorsa, $\mathcal{F}$ ailesi $T$'yi *parçalar*. Bu durumda $T$, $\mathcal{F}$'nin bir *parçalanan kümesidir*.
:::

Boş olmayan her aile $\emptyset$ kümesini parçalar. $\mathcal{F}$, $T$'yi parçalıyorsa $T$'nin her alt kümesini de parçalar. Üye sayısı $2^d$'den az olan bir aile, $d$ elemanlı hiçbir kümeyi parçalamaz. Kaç üye, bu büyüklükte bir parçalanan kümeyi zorunlu kılar?

::: definition def:sset-down-shift (Aşağı kaydırma)
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile ve $x \in [n]$ olsun. *Aşağı kaydırma* $D_x(\mathcal{F})$, $x \in A$ ve $A \setminus \{x\} \notin \mathcal{F}$ olan her $A \in \mathcal{F}$ yerine $A \setminus \{x\}$ konduğunda elde ettiğimiz ailedir.
:::

::: lemma lem:sset-down-shift
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile ve $x \in [n]$ olsun.

1. $\lvert D_x(\mathcal{F}) \rvert = \lvert \mathcal{F} \rvert$.
2. $D_x(\mathcal{F})$ bir $T$ kümesini parçalıyorsa $\mathcal{F}$ de $T$'yi parçalar.
3. $y \notin A$ olan ve her iki kümesi de ailede bulunan $\{A, A \cup \{y\}\}$ ikililerinin sayısı, $D_x(\mathcal{F})$ için $\mathcal{F}$ için olduğundan daha küçük değildir.
:::

::: proof
$x$'i içermeyen bir $B$ kümesi için $B$ ile $B \cup \{x\}$ kümelerine bir çift diyelim. Aşağı kaydırma her çiftteki üye sayısını korur. Bir üye varsa bu üye $B$ olur. Bu, Madde 1'i ispatlar.

*Madde 2.* $x \notin T$ ise bir çiftin her iki kümesinin $T$ üzerindeki izi aynıdır, bu yüzden iki ailenin izi aynıdır. $x \in T$ olsun ve $U \subseteq T$ kümesi $x \in U$ koşulunu sağlasın. $A \cap T = U$ olan bir $A \in D_x(\mathcal{F})$ kümesi vardır. Bu küme $x$'i içerir, bu yüzden çiftinin her iki kümesi de $\mathcal{F}$'dedir. Bunların izleri $U$ ve $U \setminus \{x\}$ kümeleridir. $T$'nin her alt kümesi bu biçimlerden birindedir, dolayısıyla $\mathcal{F}$, $T$'yi parçalar.

*Madde 3.* $y = x$ olan ikililer, iki üyesi olan çiftlerdir ve sayıları değişmez. Şimdi bir $y \ne x$ elemanını ve $x$ ile $y$'yi içermeyen bir $B$ kümesini sabit tutalım. $B$'nin çiftindeki üye sayısı $c$, $B \cup \{y\}$ kümesinin çiftindeki üye sayısı $c'$ olsun. Bu çiftler arasında $y$ elemanıyla kurulabilecek iki ikili vardır. $\mathcal{F}$ ailesinde bunlardan en çok $\min(c, c')$ tane bulunur. $D_x(\mathcal{F})$ ailesinde ise tam $\min(c, c')$ tane bulunur, çünkü her çiftte $x$'i içermeyen küme önce gelir.
:::

$D_1, \dots, D_n$ aşağı kaydırmalarını, aile değiştiği sürece tekrar tekrar uygularız. Her değişiklik üyelerin büyüklüklerinin toplamını düşürür, bu yüzden süreç durur. Sonunda bütün $x \in A \in \mathcal{F}$ için $A \setminus \{x\} \in \mathcal{F}$ olur. Demek ki son aile, $\mathcal{P}([n])$ içinde bir [[down-set|aşağı küme]]dir: bir kümeyle birlikte onun bütün alt kümelerini de içerir. Bir aşağı küme, üyelerinin her birini parçalar.

::: theorem thm:sset-sauer-shelah (Sauer; Shelah; Vapnik ve Chervonenkis)
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile olsun. O zaman $\mathcal{F}$ en az $\lvert \mathcal{F} \rvert$ küme parçalar. Dolayısıyla $0 \le d \le n$ ve
$$ \lvert \mathcal{F} \rvert > \sum_{i=0}^{d-1} \binom{n}{i} , $$ {#eq:sset-sauer}
ise $\mathcal{F}$, $d$ elemanlı bir küme parçalar. @eq:sset-sauer içindeki sınır olabilecek en iyi sınırdır.
:::

::: proof
$\mathcal{D}$, aşağı kaydırmaların son ailesi olsun. Bu ailenin $\lvert \mathcal{F} \rvert$ üyesi vardır ve aile bunların hepsini parçalar. @lem:sset-down-shift, Madde 2 gereğince $\mathcal{F}$ de onları parçalar. Bu, ilk iddiadır.

@eq:sset-sauer içindeki toplam, $[n]$'nin $d$'den az elemanlı alt kümelerinin sayısıdır. Demek ki parçalanan kümelerden birinin en az $d$ elemanı vardır ve bu kümenin $d$ elemanlı alt kümeleri parçalanır. $d$'den az elemanlı bütün kümelerin ailesi, $d$ elemanlı hiçbir $T$ kümesini parçalamaz, çünkü $T$, $T$ üzerindeki izde değildir. Dolayısıyla sınır daha küçük olamaz.
:::

Bu, Sauer ve Shelah lemmasıdır. Parçalanan bir kümenin en büyük büyüklüğüne ailenin *Vapnik-Chervonenkis boyutu* denir.

::: example ex:sset-twelve (Dört elemanlı bir kümenin on iki alt kümesi)
$[4]$'ün herhangi 12 alt kümesini alın. $1 + 4 = 5 < 12$ olduğundan en az bir ikili parçalanır. $1 + 4 + 6 = 11 < 12$ olduğundan en az bir üçlü parçalanır: 8 alt kümesinin hepsi iz olarak ortaya çıkan üç eleman vardır. 11 alt kümeyle bu geçerli olmayabilir; en çok iki elemanlı bütün kümelerin ailesi buna örnektir. 16'dan az kümeden oluşan hiçbir aile $[4]$'ü parçalamaz.
:::

## Bir köşe kümesinin içindeki ayrıtlar

$n$-küp, köşeleri $[n]$'nin alt kümeleri olan ve iki kümenin, bir elemanda farklı olduklarında birleştirildiği çizgedir. Derecesi $n$'dir. Bir $\mathcal{A}$ köşe kümesi için, her iki ucu da $\mathcal{A}$'da olan ayrıtların sayısı $e(\mathcal{A})$ olsun. Verilen bir köşe sayısı için $e(\mathcal{A})$ ne kadar büyük olabilir? @lem:sset-down-shift, Madde 3 gereğince yalnızca aşağı kümelere bakmamız gerekir. @fig:sset-cube bir adımı gösteriyor.

::: figure fig:sset-cube {fig=d7-sset-cube width=1}
3-küpte bir aşağı kaydırma. Köşeler $\{1, 2, 3\}$ kümesinin alt kümeleridir ve 3 elemanı yukarıyı gösterir. (a) $\emptyset, 3, 12, 13, 23$ kümesinin içinde, kalın çizilmiş 3 ayrıt vardır. (b) $D_3$ uygulandıktan sonra küme $\emptyset, 1, 2, 3, 12$ olur ve içinde 5 ayrıt vardır. $13$ ve $23$ köşeleri aşağı indi. $3$ köşesi yerinde kalır, çünkü $\emptyset$ kümededir.
:::

::: theorem thm:sset-edge-isoperimetry (Bir kümenin içindeki ayrıtlar)
$n \ge 1$ olsun ve $\mathcal{A}$, $n$-küpün köşelerinden oluşan, boş olmayan bir küme olsun. O zaman şu eşitsizlik geçerlidir:
$$ e(\mathcal{A}) \le \tfrac{1}{2} \lvert \mathcal{A} \rvert \log_2 \lvert \mathcal{A} \rvert . $$ {#eq:sset-edges}
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 1$ için 1 ve 2 büyüklükleri $0 \le 0$ ve $1 \le 1$ verir. $n \ge 2$ olsun. $\mathcal{A}_0$, $\mathcal{A}$'daki $n$'yi içermeyen kümelerden, $\mathcal{A}_1$ ise $\mathcal{A}$'daki $n$'yi içeren kümelerden oluşsun. Her ikisi de $n - 1$ boyutlu küplerde bulunur. Büyüklükleri $a$ ve $b$ olsun ve $a \ge b$ olsun. Öbür durum, adlar kendi aralarında yer değiştirdiğinde aynıdır. $\mathcal{A}_1$'in her köşesinin $\mathcal{A}_0$'da en çok bir komşusu vardır, bu yüzden şunu elde ederiz:
$$ e(\mathcal{A}) \le e(\mathcal{A}_0) + e(\mathcal{A}_1) + b \le \tfrac{1}{2} a \log_2 a + \tfrac{1}{2} b \log_2 b + b . $$
Burada $b \log_2 b$, $b = 0$ için 0 demektir. Şunu göstermek yeterlidir:
$$ g(b) = (a + b) \log_2 (a + b) - a \log_2 a - b \log_2 b - 2b \ge 0 \quad \text{şu değerler için: } 0 \le b \le a . $$ {#eq:sset-entropy}
$g(0) = 0$ ve $g(a) = 2a (1 + \log_2 a) - 2a \log_2 a - 2a = 0$ olur. $g$ fonksiyonu süreklidir ve $0 < b < a$ için ikinci türevi $\frac{1}{\ln 2} \left( \frac{1}{a+b} - \frac{1}{b} \right) < 0$ olur. Demek ki $g$ içbükeydir ve iki sıfırı arasında negatif değildir.
:::

$\lvert \mathcal{A} \rvert = 2^r$ ise sınır $r 2^{r-1}$ olur. Bu, bir $r$-küpün ayrıt sayısıdır, dolayısıyla $r$ boyutlu bir alt küp bu sınıra ulaşır. @fig:sset-cube içindeki beş köşe için sınır $\frac{5}{2} \log_2 5 \approx 5.8$'dir, bu yüzden 5 ayrıt en büyük sayıdır.

Dereceler, $\mathcal{A}$'dan çıkan ayrıtlar için bir sınır verir. Derecelerin toplamı $n \lvert \mathcal{A} \rvert$'dır ve içerideki her ayrıt iki kez sayılır. Dolayısıyla $\mathcal{A}$'yı tümleyenine bağlayan ayrıtların sayısı şudur:
$$ n \lvert \mathcal{A} \rvert - 2 e(\mathcal{A}) \ge \lvert \mathcal{A} \rvert \, (n - \log_2 \lvert \mathcal{A} \rvert) . $$ {#eq:sset-edge-boundary}
Bütün köşelerin yarısı için sınır $2^{n-1}$'dir; bu, bir yöndeki ayrıtların sayısıdır.

Köşeler için de bir sınır vardır. $N(\mathcal{A})$, $\mathcal{A}$'dan ve üyelerinin bütün komşularından oluşsun.

::: theorem thm:sset-harper (Harper, ispatsız ifade edilmiştir)
$0 \le r < n$ olsun ve $\mathcal{A}$, $n$-küpün köşelerinden oluşan, en az $\sum_{i=0}^{r} \binom{n}{i}$ üyeli bir küme olsun. O zaman $N(\mathcal{A})$ kümesinin en az $\sum_{i=0}^{r+1} \binom{n}{i}$ üyesi vardır.
:::

En çok $r$ elemanlı bütün kümelerin ailesi, bunun olabilecek en iyi sonuç olduğunu gösterir. L. H. Harper bütün büyüklükler için daha güçlü bir biçimi ispatladı [@harper1966].

::: check chk:sset-traces
1. $\{\emptyset, 1, 12, 123\}$ ailesi hangi kümeleri parçalar? Bunların sayısını üye sayısıyla karşılaştırın.
2. $[10]$'un kaç alt kümesi, 3 elemanlı bir parçalanan kümeyi zorunlu kılar?
3. @eq:sset-edges, 6 köşeli bir küme için ne söyler? 3-küpün, içinde 7 ayrıt olan 6 köşesini bulun.
:::
