---
title: Kruskal ve Katona teoremi
source: content/D7-extremal-combinatorics/06-set-systems/07-sset-kruskal-katona.md
source_hash: "d9a0233a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kolleksikografik sıralamadaki ilk $m$ kümenin gölgesi küçüktür, çünkü bu kümeler az sayıda eleman kullanır. J. B. Kruskal ve G. O. H. Katona, başka hiçbir ailenin daha iyisini yapamadığını birbirlerinden bağımsız olarak buldu.

::: theorem thm:sset-kruskal-katona (Kruskal; Katona)
$k \ge 1$ ve $m \ge 0$ olsun ve $\mathcal{F}$, büyüklüğü $k$ olan $m$ kümeden oluşan bir aile olsun. O hâlde
$$ \lvert \partial \mathcal{F} \rvert \ge \partial_k(m) . $$ {#eq:sset-kk}
Büyüklüğü $k$ olan kümelerin kolleksikografik sıralamadaki ilk $m$ tanesi bu sınıra ulaşır.
:::

Bu teoreme **Kruskal-Katona teoremi** (Kruskal-Katona theorem) denir. P. Frankl'ın kısa bir ispatını izliyoruz. Plan şöyledir: 1 elemanına doğru yapılan kaydırmalar gölgeyi büyütmez. Kaydırmalar durduğunda, 1'i içermeyen üyelerin gölgesi, 1'i içeren üyelerde zaten bulunur. Sonra aileyi 1 elemanına göre ikiye ayırır ve tümevarım kullanırız.

## Kaydırmalar ve gölgeler

::: lemma lem:sset-shift-shadow
$\mathcal{F}$, $k$ elemanlı kümelerden oluşan bir aile olsun; burada $k \ge 1$ ve $i < j$ olsun. O hâlde $\partial(S_{ij}(\mathcal{F})) \subseteq S_{ij}(\partial \mathcal{F})$. Dolayısıyla $\lvert \partial(S_{ij}(\mathcal{F})) \rvert \le \lvert \partial \mathcal{F} \rvert$.
:::

::: proof
@eq:sset-shift-rule kuralında olduğu gibi $A^*$, $A$ kümesinde $i$ ile $j$'nin yer değiştirmesiyle elde edilen kümedir. $A$, $F$'den bir eleman çıkarılmış küme ise $A^*$ da $F^*$'dan bir eleman çıkarılmış kümedir.

$A \in \partial(S_{ij}(\mathcal{F}))$ olsun; yani $A = G \setminus \{x\}$, $G \in S_{ij}(\mathcal{F})$ ve $x \in G$ olsun. @eq:sset-shift-rule gereğince $G$ ve $G^*$ kümelerinin en az biri $\mathcal{F}$ içindedir, bu yüzden $A \in \partial\mathcal{F}$ ya da $A^* \in \partial \mathcal{F}$ olur.

*$i \in A$ ve $j \notin A$ ise* bu, $A \in S_{ij}(\partial \mathcal{F})$ olması için yeterlidir.

*$A$, $i$ ve $j$'nin ikisini de içeriyorsa ya da hiçbirini içermiyorsa* $A = A^*$ olur, bu yüzden $A \in \partial\mathcal{F}$ olur ve bu yeterlidir.

*$j \in A$ ve $i \notin A$ ise* hem $A$'nın hem $A^*$'ın $\partial \mathcal{F}$ içinde olması gerekir. $x \ne i$ ise $j \in G$ ve $i \notin G$ olur. Dolayısıyla $G$ ve $G^*$ kümelerinin her ikisi de $\mathcal{F}$ içindedir ve $A, A^* \in \partial \mathcal{F}$ olur. $x = i$ ise $G = A \cup \{i\}$ kümesi $i$ ve $j$'yi içerir. Dolayısıyla $G = G^* \in \mathcal{F}$ olur ve $A = G \setminus \{i\}$ ile $A^* = G \setminus \{j\}$ kümelerinin her ikisi de $\partial \mathcal{F}$ içindedir.

Son önerme doğrudur, çünkü bir kaydırma kümelerin sayısını korur.
:::

Şimdi $\mathcal{F}$, $k \ge 2$ olmak üzere $k$ elemanlı kümelerden oluşan ve $j \ge 2$ olan bütün $S_{1j}$ kaydırmaları altında kararlı olan bir aile olsun. Onu şu iki parçaya ayırırız:
$$ \mathcal{F}_0 = \{ F \in \mathcal{F} : 1 \notin F \} \quad \text{ve} \quad \mathcal{F}_1 = \{ F \setminus \{1\} : 1 \in F \in \mathcal{F} \} . $$ {#eq:sset-split}

::: lemma lem:sset-stable-split
$\mathcal{F}$ bütün $S_{1j}$ kaydırmaları altında kararlıysa $\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$ ve $\lvert \partial \mathcal{F} \rvert = \lvert \mathcal{F}_1 \rvert + \lvert \partial \mathcal{F}_1 \rvert$ olur.
:::

::: proof
$F \in \mathcal{F}_0$ ve $j \in F$ olsun. $\mathcal{F}$, $S_{1j}$ altında kararlı olduğundan $(F \setminus \{j\}) \cup \{1\}$ kümesi $\mathcal{F}$ içindedir. Dolayısıyla $F \setminus \{j\} \in \mathcal{F}_1$ olur. Bu, birinci önermedir.

$\partial \mathcal{F}$ içindeki, 1'i içermeyen kümeler $\mathcal{F}_1$ ve $\partial \mathcal{F}_0$ ailelerinin kümeleridir, dolayısıyla $\mathcal{F}_1$ ailesinin kümeleridir. $\partial \mathcal{F}$ içindeki, 1'i içeren kümeler ise $H \in \partial \mathcal{F}_1$ olmak üzere $H \cup \{1\}$ kümeleridir.
:::

## İspat

Büyüklüğü $k$ olan kümelerin kolleksikografik sıralamadaki ilk $m$ tanesinin ailesini $\mathcal{I}$ ile gösteririz. @prop:sset-first-sets gereğince bu ailenin gölgesinde $\partial_k(m)$ küme vardır. Bir aileye küme eklersek gölgesi küçülmez. Dolayısıyla $m$ büyürken $\partial_k(m)$ azalmaz. Bu olguyu birkaç kez kullanırız.

$\mathcal{I}$ ailesi bütün $S_{1j}$ kaydırmaları altında kararlıdır: bir kümede daha büyük bir elemanın yerine 1 konulduğunda küme, kolleksikografik sıralamada daha öne geçer. Dolayısıyla @lem:sset-stable-split, $\mathcal{I}$ için geçerlidir ve parçalarını $\mathcal{I}_0$ ve $\mathcal{I}_1$ ile gösteririz. Kolleksikografik sıralamadaki bir listenin 1'i içeren bütün üyelerinden 1 elemanını çıkarırsak sıra aynı kalır. Dolayısıyla $\mathcal{I}_1$ ve $\mathcal{I}_0$ sırasıyla, $\{2, 3, \dots\}$ taban kümesi üzerindeki kolleksikografik sıralamada, büyüklüğü $k - 1$ olan ilk $\lvert \mathcal{I}_1 \rvert$ kümeden ve büyüklüğü $k$ olan ilk $\lvert \mathcal{I}_0 \rvert$ kümeden oluşur. Teoremin sınırı bu taban kümesi için de geçerlidir, çünkü yalnızca elemanların adları değişir.

::: proof {of=thm:sset-kruskal-katona}
$k$ üzerinde, sabit $k$ için de $m$ üzerinde tümevarım kullanırız. $m = 0$ için sınır 0'dır. $k = 1$ ve $m \ge 1$ için gölge $\{\emptyset\}$ olur ve $\partial_1(m) = 1$'dir. $k \ge 2$ ve $m \ge 1$ olsun.

*İndirgeme.* Elemanları yeniden adlandırabiliriz, bu yüzden $\mathcal{F}$ bir $\mathcal{P}([n])$ içinde yer alır. Aileyi değiştiren $S_{1j}$ kaydırmaları bulunduğu sürece bunları uygularız. @prop:sset-shift gereğince bu işlem durur ve kümelerin sayısı $m$ olarak kalır. @lem:sset-shift-shadow gereğince gölge büyümez. Dolayısıyla sınırı, bütün $S_{1j}$ kaydırmaları altında kararlı olan bir $\mathcal{F}$ ailesi için ispatlamak yeterlidir. $m \ge 1$ olduğundan en az bir üye 1'i içerir, bu yüzden $\lvert \mathcal{F}_1 \rvert \ge 1$ olur.

*Durum 1: $\lvert \mathcal{F}_1 \rvert \ge \lvert \mathcal{I}_1 \rvert$.* $k - 1$ için tümevarım hipotezi gereğince $\lvert \partial \mathcal{F}_1 \rvert \ge \partial_{k-1}(\lvert \mathcal{F}_1 \rvert) \ge \partial_{k-1}(\lvert \mathcal{I}_1 \rvert) = \lvert \partial \mathcal{I}_1 \rvert$ olur. @lem:sset-stable-split her iki aileye uygulanınca şu elde edilir:
$$ \lvert \partial \mathcal{F} \rvert = \lvert \mathcal{F}_1 \rvert + \lvert \partial \mathcal{F}_1 \rvert \ge \lvert \mathcal{I}_1 \rvert + \lvert \partial \mathcal{I}_1 \rvert = \lvert \partial \mathcal{I} \rvert = \partial_k(m) . $$

*Durum 2: $\lvert \mathcal{F}_1 \rvert < \lvert \mathcal{I}_1 \rvert$.* Bunun olanaksız olduğunu gösteririz. Her iki ailenin de $m$ üyesi vardır, bu yüzden $\lvert \mathcal{F}_0 \rvert \ge \lvert \mathcal{I}_0 \rvert + 1$ olur. $\mathcal{J}$, $\mathcal{I}_0$ ailesinden ve bir $G$ kümesinden daha oluşsun; burada $G$, $\{2, 3, \dots\}$ içindeki $k$ elemanlı kümelerden kolleksikografik sıralamada bir sonra gelenidir. Şunu iddia ediyoruz:
$$ \mathcal{I}_1 \subseteq \partial \mathcal{J} . $$ {#eq:sset-next-shadow}
$H \in \mathcal{I}_1$ olsun ve $y \ge 2$, $y \notin H$ koşulunu sağlayan en küçük sayı olsun. O hâlde $H \cup \{y\}$, 1'i içermeyen $k$ elemanlı bir kümedir. Onu, $\mathcal{I}$ içinde olmayan $G$ ile karşılaştırırız. $H \cup \{1\}$ kümesi $\mathcal{I}$ içinde olduğundan ve $G$ olmadığından $H \cup \{1\} < G$ olur. $z$, bu iki kümenin farklılaştığı en büyük eleman olsun. $z$, $G$'nin içindedir, bu yüzden $z \notin H$ ve $z \ne 1$ olur. Dolayısıyla $z \ge y$'dir. $z > y$ ise $H \cup \{y\}$ ve $G$ de ilk olarak $z$'de farklılaşır ve $H \cup \{y\} < G$ olur. $z = y$ ise $G$, $y$'yi içerir; $G$'nin $y$'den küçük olarak içerebileceği elemanlar yalnızca $2, \dots, y - 1$'dir ve $G$ ile $H \cup \{y\}$, $y$'nin üstünde aynıdır. Büyüklükleri aynıdır ve $H$, $2, \dots, y - 1$ elemanlarının hepsini içerir, bu yüzden $G = H \cup \{y\}$ olur. Her iki durumda da $H \cup \{y\} \in \mathcal{J}$, dolayısıyla $H \in \partial \mathcal{J}$ olur. Bu, iddiayı ispatlar.

$\mathcal{F}_1$ boş olmadığından $\mathcal{F}_0$ ailesinin üye sayısı $m$'den azdır. Dolayısıyla tümevarım hipotezini $\mathcal{F}_0$ için kullanabiliriz. $\mathcal{J}$ ailesi ilk $\lvert \mathcal{I}_0 \rvert + 1$ kümeden oluşur, bu yüzden şu geçerlidir:
$$ \lvert \partial \mathcal{F}_0 \rvert \ge \lvert \partial \mathcal{J} \rvert \ge \lvert \mathcal{I}_1 \rvert > \lvert \mathcal{F}_1 \rvert . $$
Ama $\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$'dir. Bu bir çelişkidir.
:::

Sınır her $m$ için kesindir, ama $\partial_k(m)$'yi bir formülde kullanmak kolay değildir. L. Lovász, kullanması kolay olan daha zayıf bir sınır verdi. Gerçek $x$ ve $k \ge 0$ tam sayısı için $\binom{x}{k} = \frac{x (x-1) \cdots (x-k+1)}{k!}$ olsun. $k \ge 1$ için bu fonksiyon $x \ge k - 1$ üzerinde 0'dan sonsuza artar. Dolayısıyla her $m \ge 1$ için, $m = \binom{x}{k}$ eşitliğini sağlayan tek bir $x \ge k$ gerçek sayısı vardır.

::: corollary cor:sset-lovasz-form (Lovász biçimi)
$k \ge 1$ olsun, $x \ge k$ bir gerçek sayı olsun ve $\mathcal{F}$, büyüklüğü $k$ olan $\binom{x}{k}$ kümeden oluşan bir aile olsun. O hâlde $\lvert \partial \mathcal{F} \rvert \ge \binom{x}{k-1}$ olur.
:::

::: proof
Aynı tümevarımı, önce $k$ sonra $m = \binom{x}{k}$ üzerinde kullanırız. $k = 1$ için gölgenin $1 = \binom{x}{0}$ üyesi vardır. $k \ge 2$ olsun. Önceki gibi, $\mathcal{F}$'nin bütün $S_{1j}$ kaydırmaları altında kararlı olduğunu varsayabiliriz. Gerçek $x$ için de geçerli olan Pascal kuralı gereğince $\binom{x}{k} = \binom{x-1}{k} + \binom{x-1}{k-1}$ olur.

*Durum 1: $\lvert \mathcal{F}_1 \rvert \ge \binom{x-1}{k-1}$.* $\lvert \mathcal{F}_1 \rvert = \binom{x'}{k-1}$ ve $x' \ge k - 1$ olsun. O hâlde $x' \ge x - 1$ olur ve tümevarım hipotezi gereğince $\lvert \partial \mathcal{F}_1 \rvert \ge \binom{x'}{k-2} \ge \binom{x-1}{k-2}$ olur. Dolayısıyla $\lvert \partial \mathcal{F} \rvert \ge \binom{x-1}{k-1} + \binom{x-1}{k-2} = \binom{x}{k-1}$ olur.

*Durum 2: $\lvert \mathcal{F}_1 \rvert < \binom{x-1}{k-1}$.* O hâlde $\lvert \mathcal{F}_0 \rvert > \binom{x-1}{k}$ olur. $\mathcal{F}_0$'ın en az bir üyesi olduğundan, $x' \ge k$ olmak üzere $\lvert \mathcal{F}_0 \rvert = \binom{x'}{k}$ yazılır. Ayrıca $x' > x - 1$ olur: $x - 1 < k$ için bu, $x' \ge k$ olmasından çıkar; diğer durumda ise fonksiyon artandır. Üye sayısı $m$'den az olan $\mathcal{F}_0$ için tümevarım hipotezi gereğince $\lvert \partial \mathcal{F}_0 \rvert \ge \binom{x'}{k-1} \ge \binom{x-1}{k-1} > \lvert \mathcal{F}_1 \rvert$ olur. Bu, $\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$ ile çelişir.
:::

::: example ex:sset-seven-triples (Yedi üçlü)
$k = 3$ ve $m = 7$ olsun. Kaskat gösterimi $7 = \binom{4}{3} + \binom{3}{2}$'dir, bu yüzden gölgede en az $\binom{4}{2} + \binom{3}{1} = 9$ ikili vardır. Lovász biçiminde $\binom{x}{3} = 7$ denklemini çözer ve $x \approx 4.572$ buluruz. O hâlde $\binom{x}{2} \approx 8.17$ olur ve gölgedeki ikililerin sayısı bir tam sayı olduğundan sınır yine 9'dur. $m = 5$ için kesin sınır 8'dir. Burada $x \approx 4.214$ ve $\binom{x}{2} \approx 6.77$ olur, bu yüzden Lovász biçimi yalnızca 7 verir.
:::

@fig:sset-kruskal-katona bütün $m \le 35$ değerleri için iki sınırı karşılaştırır.

::: figure fig:sset-kruskal-katona {fig=d7-sset-kruskal-katona width=1}
$0 \le m \le 35$ için $m$ üçlünün en küçük gölgesi. Noktalar kesin $\partial_3(m)$ değerleridir. Eğri, Lovász'ın sınırıdır: $m = \binom{x}{3}$ olmak üzere $\binom{x}{2}$. Eğri, noktalarla $x$'in bir tam sayı olduğu $m = 1, 4, 10, 20, 35$ değerlerinde buluşur. $m = 4, 10, 20, 35$ değerlerinde düz bir basamak biter ve bir sonraki üçlü yeni bir eleman gerektirir.
:::

## Kesişen aileler için ikinci bir ispat

@thm:sset-ekr içindeki sınır, Kruskal ve Katona teoreminden çıkar. Bunu D. E. Daykin gördü. $n \ge 2k$ olmak üzere $\mathcal{F}$, $[n]$ içindeki $k$ elemanlı kümelerden oluşan kesişen bir aile olsun. $\lvert \mathcal{F} \rvert \ge \binom{n-1}{k-1} + 1$ olduğunu varsayalım. Üyelerin tümleyenleri, $(n-k)$ elemanlı kümelerden oluşan ve en az $\binom{n-1}{n-k}$ üyesi olan bir $\mathcal{G}$ ailesi oluşturur. $\mathcal{F}$'nin herhangi iki üyesi kesişir, bu yüzden $\mathcal{F}$'nin hiçbir üyesi $\mathcal{G}$'nin bir üyesinin alt kümesi değildir.

Gölgeyi $n - 2k$ kez alır ve $n - k$ büyüklüğünden $k$ büyüklüğüne ineriz. Büyüklüğü $r$ olan en az $\binom{n-1}{r}$ kümeden oluşan bir ailenin gölgesinde en az $\binom{n-1}{r-1}$ küme vardır; bu, ailenin bir parçası için $x = n - 1$ alınarak @cor:sset-lovasz-form ile elde edilir. Sonunda büyüklüğü $k$ olan en az $\binom{n-1}{k}$ küme elde ederiz ve bunların hiçbiri $\mathcal{F}$ içinde değildir. $\mathcal{F}$ ile birlikte, $[n]$ içinde büyüklüğü $k$ olan kümelerin sayısı en az şudur:
$$ \binom{n-1}{k} + \binom{n-1}{k-1} + 1 = \binom{n}{k} + 1 $$
Bu bir çelişkidir.

::: check chk:sset-kruskal-katona
1. 12 üçgeni olan bir çizgenin en az kaç ayrıtı vardır?
2. Kolleksikografik sıralamadaki ilk 6 üçlünün gölgesi 9 ikiliden oluşur. $[5]$ içinde, gölgesi aynı olan ve elemanların adları farkıyla bu üçlüler olmayan başka 6 üçlü bulun.
3. Teoremin ispatı, $\mathcal{F}_1$'in boş olmadığını nerede kullanır?
:::
