---
title: Filtreli kolimitler
source: content/F6-category-theory/05-limits/07-lim-filtered.md
source_hash: "e99950cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küme zincirinin kolimiti onun birleşimidir ve birleşimin her elemanı zincirdeki bir kümede bulunur. İki eleman, daha sonraki bir aşamada eşit olduklarında eşittir. Bu kısım, kümelerin her kolimitinin bu basit biçimi aldığı diyagram biçimlerini bulur. Bu biçimler için kolimitler sonlu limitlerle yer değiştirir. Bu yüzden böyle bir biçim üzerindeki grupların kolimiti, altta yatan kümelerin kolimitidir.

## Filtreli kategoriler

Bir [[directed-set|yönlendirilmiş küme]]de herhangi iki elemanın bir üst sınırı vardır. Filtreli bir kategori aynı şeyi nesneler için ister. Ayrıca iki paralel morfizmanın daha sonra eşit olmasını da ister.

::: definition def:lim-filtered (Filtreli kategori ve filtreli kolimit)
Aşağıdaki üç koşul sağlandığında $J$ kategorisine **filtreli kategori** (filtered category) denir.

1. $J$ kategorisinin en az bir nesnesi vardır.
2. $i$ ve $j$ nesneleri için bir $k$ nesnesi ve $i \to k$ ile $j \to k$ morfizmaları vardır.
3. $u, v \colon i \to j$ paralel morfizmaları için $w \circ u = w \circ v$ olacak şekilde bir $w \colon j \to k$ morfizması vardır.

$J$ küçük ve filtreli olmak üzere bir $D \colon J \to \mathcal{C}$ diyagramının kolimitine **filtreli kolimit** (filtered colimit) denir.
:::

::: lean def:lim-filtered
:::

Üç tür kategori filtrelidir.

1. Ön sıralama olarak bir yönlendirilmiş küme. Bir ön sıralamada en çok bir $i \to j$ morfizması olduğundan koşul 3 $w = 1_j$ ile sağlanır. $\mathbb{N}$ zinciri bir örnektir.
2. $1$ son nesnesi olan bir kategori. Paralel $u, v \colon i \to j$ için, $u$ ve $v$'nin $j \to 1$ morfizmasıyla bileşkeleri eşittir, çünkü tek bir $i \to 1$ morfizması vardır.
3. Bir uzayda $a$ noktasının açık komşuluklarından oluşan kısmi sıralı kümenin karşıtı. $U$ ve $V$ komşulukları $U \cap V$ komşuluğunu içerir ve bu, karşıt sıralamada bir üst sınırdır.

İki nesneli ayrık kategori filtreli değildir, çünkü koşul 2 sağlanmaz. Paralel çift de filtreli değildir: $u, v \colon 0 \to 1$ morfizmaları farklıdır ve $1$'den çıkan tek morfizma $1_1$'dir. $G \ne \{e\}$ olan bir $G$ grubunun $\mathsf{B}G$ kategorisi de filtreli değildir, çünkü $g \ne e$ için $w g = w$ sağlanmaz. Yani bir koçarpımın ve bir koeşitleyicinin biçimleri filtreli değildir.

Üç koşul, $J$'nin sonlu parçaları üzerinde kokoniler verir. Sonlu bir kategorinin nesneleri ve morfizmaları sonlu sayıdadır.

::: lemma lem:lim-finite-cocone (Filtreli bir kategoride sonlu diyagramlar)
$J$ filtreli olsun ve $F \colon K \to J$, $K$ sonlu olan bir diyagram olsun. O zaman $F$'nin bir kokonisi vardır.
:::

::: proof
Koşul 1, koşul 2 ve $K$'nin nesne sayısı üzerinden tümevarım gereğince, bir $j_0$ nesnesi ve $K$'nin her $k$ nesnesi için $a_k \colon F(k) \to j_0$ morfizmaları vardır. Kokoni koşulu sağlanmayabilir. $K$'nin her $e \colon k \to k'$ morfizması için, $F(k)$'dan $j_0$'a giden $a_{k'} \circ F(e)$ ve $a_k$ morfizmaları paraleldir. Koşul 3, $w_e \circ a_{k'} \circ F(e) = w_e \circ a_k$ olacak şekilde bir $w_e \colon j_0 \to j_e$ verir.

Yine koşul 2 gereğince, bütün $j_e$ nesnelerinden bir $j_1$ nesnesine $b_e \colon j_e \to j_1$ morfizmaları vardır. $b_e \circ w_e \colon j_0 \to j_1$ bileşkeleri paraleldir. Koşul 3'ün sonlu sayıda kullanımı, bütün $c \circ b_e \circ w_e$ morfizmalarının tek bir $w$ morfizmasına eşit olduğu bir $c \colon j_1 \to j_2$ verir. O zaman $w \circ a_k$ morfizmaları tepe nesnesi $j_2$ olan bir kokoni oluşturur: her $e \colon k \to k'$ için
$$ w \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_k = w \circ a_k . $$
:::

::: lean lem:lim-finite-cocone
:::

## Kümelerin filtreli kolimitleri

@prop:lim-set önermesindeki kolimitte $\sim$ bağıntısı üretilen bir bağıntıdır ve iki eleman uzun bir adım zinciriyle eşit olabilir. Filtreli bir biçim için tek adım yeter.

::: proposition prop:lim-filtered-set (Kümelerin filtreli kolimitleri)
$J$ küçük ve filtreli olsun ve $D \colon J \to \mathsf{Set}$ bir diyagram olsun. $\coprod_i D(i)$ ayrık birleşimi üzerinde, $D(u)(x) = D(v)(y)$ olacak şekilde $u \colon i \to k$ ve $v \colon j \to k$ morfizmaları varsa $(i, x) \approx (j, y)$ olsun. O zaman $\approx$, @prop:lim-set önermesindeki $\sim$ denklik bağıntısıdır. Yani $D$'nin kolimiti $\coprod_i D(i) / {\approx}$ kümesidir. Kolimitin her elemanı bazı $i$ ve $x$ için $s_i(x)$ biçimindedir ve $s_i(x) = s_i(x')$ olması ancak ve ancak bir $w \colon i \to k$ için $D(w)(x) = D(w)(x')$ ise gerçekleşir.
:::

::: proof
$\approx$ bağıntısı $u = v = 1_i$ ile yansıyandır ve simetriktir. Geçişlilik için, $(i, x) \approx (j, y)$ olsun ($u \colon i \to k$ ve $v \colon j \to k$ ile) ve $(j, y) \approx (l, z)$ olsun ($v' \colon j \to k'$ ve $w' \colon l \to k'$ ile). Koşul 2, $a \colon k \to m$ ve $b \colon k' \to m$ verir. $j$'den $m$'ye giden $a \circ v$ ve $b \circ v'$ morfizmaları paraleldir. Bu yüzden koşul 3, $c \circ a \circ v = c \circ b \circ v'$ olacak şekilde bir $c \colon m \to n$ verir. O zaman
$$ D(c a u)(x) = D(c a v)(y) = D(c b v')(y) = D(c b w')(z) , $$
yani $(i, x) \approx (l, z)$.

$\approx$ bağıntısı $\sim$'nın üreteç çiftlerini içerir: $u \colon i \to j$ için $u$ ve $1_j$ alınır. $(i, x) \approx (j, y)$ ise ($u$ ve $v$ ile) $(i, x) \sim (k, D(u)(x)) = (k, D(v)(y)) \sim (j, y)$ olur. Yani $\approx$, üreteç çiftlerini içeren en küçük denklik bağıntısıdır ve bu $\sim$'dır.

Son iddia için, $s_i(x) = s_i(x')$ olsun; $D(u)(x) = D(v)(x')$ olacak şekilde $u, v \colon i \to k$ vardır. Koşul 3, $c \circ u = c \circ v$ olan bir $c$ verir ve $w = c \circ u$ işe yarar. Karşıt yön $\approx$ tanımından açıktır.
:::

::: lean prop:lim-filtered-set
:::

@fig:lim-filtered içindeki resim, birleşimi $\mathbb{Q}$ olan bir grup zincirinin ilk satırlarını çizer.

::: figure fig:lim-filtered {fig=f6-lim-filtered width=0.8}
$\frac{1}{n!} \mathbb{Z}$ grup zinciri ve birleşimi $\mathbb{Q}$. Dört satır, $n = 1, 2, 3, 4$ için $\frac{1}{n!} \mathbb{Z}$ grubunun $[0, 1]$ aralığındaki $0, 1/n!, \dots, 1$ noktalarını gösterir. Her satır bir sonrakinin içindedir ve zincirin birleşimi $\mathbb{Q}$'dur. Program, $n \le 6$ için $\frac{1}{n!} \mathbb{Z} \subseteq \frac{1}{(n+1)!} \mathbb{Z}$ olduğunu ve $1 \le q \le 30$ olan her $p/q$ kesrinin $\frac{1}{q!} \mathbb{Z}$ içinde bulunduğunu kontrol eder. Satırların sonlu kümelerinden oluşan zincirin kolimitini birleştir-bul ile hesaplar ve son satırın $25$ noktasını bulur.
:::

1. *Rasyonel sayılar.* $\frac{1}{n!} \mathbb{Z}$ grupları bir zincir oluşturur, çünkü $\frac{1}{n!} = \frac{n+1}{(n+1)!}$. $q \ge 1$ olan her $p/q$ kesri $\frac{1}{q!} \mathbb{Z}$ içindedir, çünkü $q$, $q!$'i böler. Böylece zincirin $\mathsf{Set}$ içindeki kolimiti $\mathbb{Q}$'dur. Bu, aynı zamanda $\mathsf{Ab}$ içindeki kolimittir. Birleşimin herhangi iki elemanı zincirin tek bir grubunda bulunur, bu yüzden toplamları orada tanımlıdır ve homomorfizmalardan oluşan bir kokoni birleşim üzerinde bir homomorfizma verir.
2. *Prüfer grubu.* Bir $p$ asalını sabitleyin ve $D(n) = \mathbb{Z}/p^n$ olsun; homomorfizmalar $\mathbb{Z}/p^n \to \mathbb{Z}/p^{n+1}$, $x \mapsto p x$ olsun. $x \mapsto x / p^n$ homomorfizmaları $\mathbb{Z}/p^n$ grubunu $\mathbb{Q}/\mathbb{Z}$ grubunun $\frac{1}{p^n} \mathbb{Z} / \mathbb{Z}$ alt grubuyla özdeşleştirir. Bu homomorfizmalarla $x \mapsto p x$ homomorfizması içerme olur, çünkü $x / p^n = p x / p^{n+1}$. Yani kolimit, Prüfer grubu olan $\mathbb{Z}[1/p] / \mathbb{Z}$ birleşimidir. Bu grup sonsuzdur ve her elemanının mertebesi $p$'nin bir kuvvetidir.
3. *Filizler.* $a$, bir $X$ uzayının bir noktası olsun. Kısıtlamalarla birlikte $U \mapsto C(U, \mathbb{R})$ kuralı, $a$'nın açık komşuluklarından oluşan kısmi sıralı kümenin karşıtı üzerinde bir diyagramdır. @prop:lim-filtered-set gereğince kolimiti, $a$ noktasındaki filizlerin kümesidir: iki fonksiyon, $a$'nın daha küçük bir komşuluğunda çakışıyorsa aynı filize sahiptir. Burada kısıtlama fonksiyonları birebir değildir, bu yüzden kolimit bir birleşim değildir. Bölüm 12 bu kolimite sap der.

## Filtreli kolimitler sonlu limitlerle yer değiştirir

$D \colon J \times K \to \mathsf{Set}$ bir funktör olsun. $D(u, 1_k)$ yerine $D(u, k)$, $D(1_j, e)$ yerine $D(j, e)$ yazın. Her $k$ için $C(k) = \operatorname{colim}_j D(j, k)$ olsun ve $y \in D(j, k)$ elemanının sınıfını $[j, y]$ ile yazın. $\lim_k D(j, k)$'dan $\lim_k C(k)$'ya giden $(x_k)_k \mapsto ([j, x_k])_k$ fonksiyonları $j$ bakımından bir kokoni oluşturur. Bu yüzden şu fonksiyonu verirler:
$$ \varphi \colon \operatorname{colim}_j \lim_k D(j, k) \to \lim_k \operatorname{colim}_j D(j, k) . $$

::: theorem thm:lim-filtered-commute (Filtreli kolimitler sonlu limitlerle yer değiştirir)
$J$ küçük ve filtreli, $K$ sonlu olsun ve $D \colon J \times K \to \mathsf{Set}$ bir funktör olsun. O zaman $\varphi$ fonksiyonu birebir örtendir.
:::

::: proof
@prop:lim-filtered-set gereğince, $\varphi$'nin kaynağının bir elemanı, $D(j, -)$'nin uyumlu bir $x = (x_k)$ ailesinin $[j, x]$ sınıfıdır ve $\varphi([j, x]) = ([j, x_k])_k$ olur. $C(k)$ içinde $[j, y] = [j, y']$ olan iki $u$ ve $v$ morfizması, @prop:lim-filtered-set önermesinin son iddiası gereğince, $D(w, k)(y) = D(w, k)(y')$ olan tek bir $w \colon j \to m$ morfizmasıyla değiştirilebilir.

*Örten.* $(c_k) \in \lim_k C(k)$ olsun ve $c_k = [j_k, y_k]$ olsun. $K$'nin nesneleri sonlu sayıda olduğundan koşul 1 ve koşul 2, $a_k \colon j_k \to j$ morfizmalarıyla birlikte bir $j$ nesnesi verir. $y_k$ yerine, aynı sınıfa sahip $D(a_k, k)(y_k)$ yazın. Böylece bütün $k$ için tek bir $j$ ile $c_k = [j, y_k]$ olur. $K$'nin her $e \colon k \to k'$ morfizması için uyumluluk, $C(k')$ içinde $[j, D(j, e)(y_k)] = [j, y_{k'}]$ olduğunu söyler. Dolayısıyla şu eşitliği sağlayan bir $w_e \colon j \to j_e$ vardır:
$$ D(w_e, k')(D(j, e)(y_k)) = D(w_e, k')(y_{k'}) . $$
$w_e$ morfizmaları $J$ içinde sonlu bir diyagram oluşturur. @lem:lim-finite-cocone gereğince bu diyagramın, tepe nesnesi $j^\ast$ olan bir kokonisi, bir $b \colon j \to j^\ast$ morfizması ve $b_e \circ w_e = b$ olan $b_e \colon j_e \to j^\ast$ morfizmaları vardır. O zaman her $e$ için $D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'})$ olur. $z_k = D(b, k)(y_k)$ olsun. $D$, $J \times K$ üzerinde bir funktör olduğundan $D(j^\ast, e) \circ D(b, k) = D(b, k') \circ D(j, e)$ olur. Böylece
$$ D(j^\ast, e)(z_k) = D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'}) = z_{k'} , $$
olur ve $z = (z_k)$, $D(j^\ast, -)$'nin uyumlu bir ailesidir. Görüntüsü $\varphi([j^\ast, z]) = ([j^\ast, z_k])_k = (c_k)$'dir.

*Birebir.* $[j, x]$ ve $[j', x']$ aynı görüntüye sahip olsun. Koşul 2 gereğince ikisini de tek bir nesneye taşıyabiliriz, yani $j = j'$ olsun. Her $k$ nesnesi için $C(k)$ içinde $[j, x_k] = [j, x'_k]$ olur, dolayısıyla $D(w_k, k)(x_k) = D(w_k, k)(x'_k)$ olan bir $w_k \colon j \to m_k$ vardır. @lem:lim-finite-cocone gereğince $w_k$'lerin sonlu diyagramının bir kokonisi ve her $w_k$'den geçen bir $b \colon j \to m$ morfizması vardır. O zaman bütün $k$ için $D(b, k)(x_k) = D(b, k)(x'_k)$ olur. Yani $x$'in ve $x'$'nin $\lim_k D(m, k)$ içindeki görüntüleri eşittir ve $[j, x] = [j, x']$ olur.
:::

::: lean thm:lim-filtered-commute
:::

İki varsayım da gereklidir. İki örnek bunu gösterir, üçüncüsü teoremin iş başında olduğunu gösterir.

1. *Sonsuz bir limit.* $J = \mathbb{N}$ olsun, $K$, $\mathbb{N}$ üzerindeki ayrık kategori olsun ve $k < n$ için $D(n, k) = \{\ast\}$, $k \ge n$ için $D(n, k) = \varnothing$ olsun; fonksiyonlar mümkün olan tek fonksiyonlardır. Her $\operatorname{colim}_n D(n, k)$ bir noktadır, bu yüzden $\varphi$'nin sağ tarafı bir noktadır. Her $\prod_k D(n, k)$ çarpımı boştur, çünkü $D(n, n)$ çarpanı boştur. Yani sol taraf boştur.
2. *Bir koçarpım.* $J$, iki nesneli ayrık kategori olsun (bu filtreli değildir) ve $K$ iki nesneli ayrık kategori olsun. Bir $D$ funktörü dört kümedir: $A(j) = D(j, 0)$ ve $B(j) = D(j, 1)$. $A = (1, 3)$ ve $B = (2, 4)$ için çarpımların kolimiti $1 \cdot 2 + 3 \cdot 4 = 14$ elemanlıdır. Kolimitlerin çarpımı $4 \cdot 6 = 24$ elemanlıdır.
3. *Bir zincir.* Filtreli bir kategori olan $0 \to 1 \to 2$ zinciri için $A$, $\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$ içermeleri olsun ve $B$, büyüklükleri $2, 3, 4$ olan kümelerin içermeleri olsun. $A \times B$'nin kolimiti, teoremin söylediği gibi $12 = 3 \cdot 4$ elemanlıdır.

`finlim` paketinin `TestFilteredCommutes` testi son iki örneği `Colimit` ile hesaplar ve $14$, $24$ ile $12$ değerlerini bulur.

Teorem, rasyonel sayılar örneğini açıklar. Bir $G$ grubunun grup işlemi bir $G \times G \to G$ fonksiyonudur. $K$, iki nesneli ayrık kategori olduğunda teorem, $\operatorname{colim}_j (G_j \times G_j)$ kümesinin $(\operatorname{colim}_j G_j) \times (\operatorname{colim}_j G_j)$ olduğunu söyler. Yani gruplardan oluşan filtreli bir diyagramın grup işlemleri, kümelerin kolimiti üzerinde bir grup işlemi verir. Bu yolla $\mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü filtreli kolimitleri korur, ama koçarpımları korumaz (@sec:lim-preservation). Aynısı halkalar ve modüller için de geçerlidir.

::: check chk:lim-filtered
1. $a \le c$ ve $b \le c$ olan $\{a, b, c\}$ kısmi sıralı kümesi filtreli bir kategori midir? $a$ ile $b$ arasında hiçbir bağıntı olmayan $\{a, b\}$ kısmi sıralı kümesi filtreli midir?
2. $D \colon \mathbb{N} \to \mathsf{Ab}$, her $n$'yi $\mathbb{Z}$'ye, her $n \to n + 1$ morfizmasını da $2$ ile çarpmaya göndersin. Kolimitte $(n, x)$ sınıfının $(n + 1, 2x)$ sınıfına eşit olduğunu ve $[(n, x)] \mapsto x / 2^n$ fonksiyonunun kolimitten $\mathbb{Z}[1/2]$'ye birebir örten bir fonksiyon olduğunu gösterin.
3. $\operatorname{colim}_n \mathbb{Z}/2^n$ Prüfer grubunda, $\mathbb{Z}/8$ içindeki $3$'ün sınıfının mertebesini bulun.
:::
