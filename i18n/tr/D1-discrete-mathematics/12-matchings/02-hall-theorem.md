---
title: Hall teoremi
source: content/D1-discrete-mathematics/12-matchings/02-hall-theorem.md
source_hash: "b9df5255"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Koşul

$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. $S \subseteq X$ kümesi için $N(S)$, $S$'nin en az bir köşesine komşu olan köşelerin kümesi olsun. Bir eşleme $X$'i örtüyorsa, $S$'nin her köşesine $N(S)$ içinde kendine ait bir eş verir. Bu yüzden
$$ \lvert N(S) \rvert \ge \lvert S \rvert \quad \text{şu kümelerin her biri için: } S \subseteq X . $$ {#eq:match-hall-condition}
Buna [Hall koşulu]{.idx} denir. @fig:hall-violator içindeki resimde koşul sağlanmaz: $X$'in üç köşesinin birlikte yalnızca iki komşusu vardır.

::: figure fig:hall-violator {fig=d1-hall-violator width=0.45}
@fig:matching içindeki çizge. $S = \{x_2, x_4, x_5\}$ kümesinin komşuluğu $N(S) = \{y_1, y_3\}$ olup yalnızca iki elemanlıdır. Her eşleme $S$'nin bir köşesini serbest bırakır.
:::

Hall, 1935'te koşulun yeterli de olduğunu ispatladı [@hall1935]. Aşağıdaki tümevarım ispatı, Halmos ve Vaughan'ın 1950'de yayımladığı ispattır [@halmos1950].

::: theorem thm:hall (Hall teoremi)
Tarafları $X$ ve $Y$ olan iki parçalı bir çizgede, ancak ve ancak her $S \subseteq X$ için $\lvert N(S) \rvert \ge \lvert S \rvert$ ise $X$'i örten bir eşleme vardır.
:::

::: proof
Koşulun gerekli olduğunu yukarıda gösterdik. Karşıtı için $\lvert X \rvert$ üzerinde güçlü tümevarım kullanırız. $\lvert X \rvert = 1$ ise $X$'in köşesinin bir komşusu vardır ve bu ayrıt eşlemedir. $\lvert X \rvert \ge 2$ olsun ve @eq:match-hall-condition sağlansın. İki durum vardır.

Durum 1: $\emptyset \ne S \subsetneq X$ olan her $S$ kümesi için $\lvert N(S) \rvert \ge \lvert S \rvert + 1$. Bir $x \in X$ ve $x$'in bir $y$ komşusunu seçin, ikisini de $G$'den silin. Küçük çizgede boş olmayan bir $S \subseteq X \setminus \{x\}$ kümesi en çok $y$ komşusunu yitirmiştir, bu yüzden en az $\lvert S \rvert + 1 - 1 = \lvert S \rvert$ komşusu kalır. Tümevarımla, küçük çizgede $X \setminus \{x\}$'i örten bir eşleme vardır. $xy$ ayrıtıyla birlikte bu eşleme $X$'i örter.

Durum 2: $\emptyset \ne S_0 \subsetneq X$ olan bir $S_0$ kümesi için $\lvert N(S_0) \rvert = \lvert S_0 \rvert$. $G_1$, köşe kümesi $S_0 \cup N(S_0)$ olan ve $G$'nin bu kümeler arasındaki ayrıtlarını taşıyan çizge olsun. Bir $S \subseteq S_0$ kümesinin bütün komşuları $N(S_0)$ içinde yer alır, bu yüzden $G_1$ Hall koşulunu sağlar ve tümevarımla $S_0$'ı örten bir $M_1$ eşlemesi vardır. $G_2$, köşe kümesi $(X \setminus S_0) \cup (Y \setminus N(S_0))$ olan ve $G$'nin bu kümeler arasındaki ayrıtlarını taşıyan çizge olsun. Bir $T \subseteq X \setminus S_0$ için $T$'nin $G_2$ içindeki komşuluğu $N(T) \setminus N(S_0)$'dır ve
$$ \lvert N(T) \setminus N(S_0) \rvert = \lvert N(T \cup S_0) \rvert - \lvert N(S_0) \rvert \ge \lvert T \rvert + \lvert S_0 \rvert - \lvert S_0 \rvert = \lvert T \rvert . $$
Bu yüzden $G_2$ Hall koşulunu sağlar ve tümevarımla $X \setminus S_0$'ı örten bir $M_2$ eşlemesi vardır. $G_1$ ile $G_2$'nin ortak köşesi yoktur, bu yüzden $M_1 \cup M_2$ bir eşlemedir. Bu eşleme $X$'i örter.
:::

::: lean thm:hall
:::

Teorem çoğu kez bir evlilik hikâyesi olarak anlatılır. Bir grup kadının her biri bazı erkekleri tanır ve bütün kadınlar, ancak ve ancak herhangi $k$ kadın birlikte en az $k$ erkek tanıyorsa tanıdıkları erkeklerle evlenebilir. Hall teoremi küme aileleri için ifade etti. $i \ne j$ için $a_i \ne a_j$ olacak biçimde $a_i \in A_i$ elemanları varsa, $A_1, \dots, A_n$ kümelerinin [farklı temsilciler]{.idx}i vardır. Bu, ancak ve ancak herhangi $k$ kümenin birleşiminde en az $k$ eleman varsa olur. Bu, $i$'yi $A_i$'nin elemanlarına bağlayan çizge için @thm:hall teoremidir.

::: pitfall pit:match-hall-all-sets (Bütün kümeler denetlenmelidir)
Hall koşulu, $X$'in $2^{\lvert X \rvert}$ alt kümesinin hepsiyle ilgilidir; yalnızca tek köşelerle ya da yalnızca $X$'in kendisiyle ilgili değildir. @fig:hall-violator içindeki resimde $X$'in her köşesinin bir komşusu vardır ve $\lvert N(X) \rvert = 5 = \lvert X \rvert$ olur, ama ortadaki $S$ kümesi koşulu sağlamaz. Bütün alt kümeleri denetlemek büyük bir çizge için çok uzun sürer; @sec:augmenting-paths polinom zamanda ya $X$'i örten bir eşleme ya da koşulu sağlamayan bir küme bulur.
:::

## Düzenli çizgeler

::: corollary cor:match-regular (Düzenli iki parçalı çizgeler)
$k \ge 1$ olsun. Her $k$-düzenli iki parçalı çizgenin bir mükemmel eşlemesi vardır.
:::

::: proof
Tarafları $X$ ve $Y$ olsun. Her ayrıtın bir ucu $X$ içindedir, bu yüzden çizgenin $k \lvert X \rvert$ ayrıtı vardır. Aynı biçimde $k \lvert Y \rvert$ ayrıtı da vardır. Böylece $\lvert X \rvert = \lvert Y \rvert$ olur. $S \subseteq X$ olsun. $S$'nin köşelerindeki $k \lvert S \rvert$ ayrıtın hepsi $N(S)$ içinde biter ve $N(S)$'nin köşelerinin birlikte yalnızca $k \lvert N(S) \rvert$ ayrıtı vardır. Bu yüzden $k \lvert S \rvert \le k \lvert N(S) \rvert$ olur ve Hall koşulu sağlanır. $X$'i örten eşleme, $\lvert X \rvert = \lvert Y \rvert$ olduğu için $Y$'yi de örter.
:::

::: lean cor:match-regular
:::

Bir mükemmel eşleme çıkarıldığında $(k-1)$-düzenli bir iki parçalı çizge kalır. Böylece $k$-düzenli bir iki parçalı çizgenin ayrıtları $k$ mükemmel eşlemeye ayrılır. Bunu Kőnig 1916'da ispatlamıştır.

## Latin dikdörtgenler

$n$ mertebeli bir [Latin kare]{.idx}, $1, \dots, n$ simgelerinden oluşan ve her simgenin her satırda bir kez, her sütunda bir kez geçtiği $n \times n$ bir tablodur. [Latin dikdörtgen]{.idx}, böyle $r \le n$ satırdan oluşan ve hiçbir simgenin bir sütunda iki kez geçmediği bir tablodur. Bir Latin dikdörtgen büyütülerek her zaman bir Latin kare elde edilebilir mi?

@fig:latin-rectangle içindeki gibi, her $j$ sütununu, $j$ sütununda henüz geçmeyen simgelere bağlayın. Bir sütunda $r$ simge vardır, yani $n - r$ simge eksiktir. Bir simge her satırda bir kez geçer, bu yüzden $r$ sütunda bulunur ve $n - r$ sütunda eksiktir. Böylece çizge $(n - r)$-düzenli ve iki parçalıdır. $r < n$ için @cor:match-regular bir mükemmel eşleme verir ve $j$ sütununun eşi, yeni bir satırın $j$ sütununa yazılabilir. Yeni satır her simgeyi bir kez kullanır ve hiçbir simgeyi bir sütunda yinelemez. Dikdörtgen adım adım bir kareye dönüşür (@exr:match-latin-square).

::: figure fig:latin-rectangle {fig=d1-latin-rectangle width=0.8}
Solda: satırları $1\,2\,3\,4\,5$ ve $3\,1\,4\,5\,2$ olan bir Latin dikdörtgen ve yeni üçüncü satır $2\,3\,5\,1\,4$. Sağda: $c_j$ sütunu, $j$ sütununda eksik olan üç simgeye bağlıdır. Çizge 3-düzenlidir ve renkli mükemmel eşleme yeni satırı verir.
:::

::: check chk:match-hall
1. @fig:hall-violator içindeki resimde $\lvert N(S) \rvert < \lvert S \rvert$ olan ve dört elemanı bulunan bir $S \subseteq X$ kümesi bulun.
2. $X = \{a, b, c\}$ ve $Y = \{1, 2, 3\}$ olsun; $N(a) = \{1, 2\}$, $N(b) = \{2, 3\}$ ve $N(c) = \{1, 3\}$. Çizgenin bir mükemmel eşlemesi olduğunu @cor:match-regular ile gösterin ve iki tane bulun.
3. $\lvert X \rvert = \lvert Y \rvert = 3$ olan, her köşesinin derecesi en az 1 olan ama mükemmel eşlemesi olmayan iki parçalı bir çizge verin.
:::
