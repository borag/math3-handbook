---
title: Kullandığımız biçimde dualite
source: content/C7-combinatorial-optimization/02-polyhedra-duality/03-pldy-duality.md
source_hash: "162f57be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

C4 dualite teoremini standart biçimdeki, denklemleri ve negatif olmayan bilinmeyenleri olan bir program için ifade eder. Bizim programlarımızda aynı sistemde eşitsizlikler, denklemler ve serbest bilinmeyenler vardır. Bu kısım bunların hepsi için duali yazar.

## Ana biçim

İki bilinmeyenli ve üç kısıtlı bir program şudur: $x_1 + 2x_2$'yi $x_1 \le 3$, $x_2 \le 2$ ve $x_1 + x_2 \le 4$ kısıtlarıyla maksimize edin. Bilinmeyenlerin işareti serbesttir. Bir üst sınır istiyoruz. Kısıtları $y_1, y_2, y_3 \ge 0$ sayılarıyla çarpın ve toplayın:
$$ (y_1 + y_3)\, x_1 + (y_2 + y_3)\, x_2 \le 3y_1 + 2y_2 + 4y_3 . $$
Sol taraf, $y_1 + y_3 = 1$ ve $y_2 + y_3 = 2$ ise bizim fonksiyonumuzdur. Fonksiyonumuza *eşit* olmalıdır, çünkü $x_1$ ve $x_2$ negatif olabilir. En iyi seçim, 6 sınırını veren $y = (0, 1, 1)$'dir ve $(2, 2)$ noktasının değeri budur.

Genel olarak $A$, $m$ satırlı ve $n$ sütunlu bir matris olsun. $i$. satır için $a_i$, $j$. sütun için $A_j$ yazarız. Dualitenin ana biçimi şudur:
$$ \max \{ cx : Ax \le b \} = \min \{ yb : y \ge 0, \ yA = c \} , $$ {#eq:pldy-main-form}
burada $x$ bir sütun, $y$ ise bir satırdır. İki taraftan biri sonlu olduğunda geçerlidir. Bu, C4'ün teoremidir: sağdaki programın $A^{\mathsf{T}} y^{\mathsf{T}} = c^{\mathsf{T}}$ denklemleri ve negatif olmayan bilinmeyenleri vardır, dolayısıyla standart biçimdedir ve duali (@def:lpsx-dual) soldaki programdır. @prop:lpsx-four-cases gereğince hangi tarafın sonlu olduğunun bilindiği önemli değildir.

## Bütün biçimler

::: proposition prop:pldy-duality (Bütün biçimler için dualite) {lean="none: C4 has the duality theorem for the standard form"}
*Primal* program $cx$'i maksimize etmek olsun; burada her $i$ satırı $a_i x \le b_i$, $a_i x = b_i$, $a_i x \ge b_i$ biçimlerinden biridir ve her $x_j$ bilinmeyeni negatif olmayan, serbest ya da pozitif olmayan bir bilinmeyendir. *Dual* program, şu kurallarla $yb$'yi minimize etmek olsun:

1. $y_i$ bilinmeyeni, $i$ satırında $\le$ varsa negatif değildir, $=$ varsa serbesttir, $\ge$ varsa pozitif değildir;
2. dualde $x_j \ge 0$ ise $yA_j \ge c_j$ kısıtı, $x_j$ serbestse $yA_j = c_j$ kısıtı, $x_j \le 0$ ise $yA_j \le c_j$ kısıtı vardır.

O zaman bütün olurlu $x$ ve $y$'ler için $cx \le yb$'dir. İki programdan birinin sonlu bir optimumu varsa öbürünün de vardır, iki optimuma da ulaşılır ve bunlar eşittir. Biri sınırsızsa öbürünün olurlu noktası yoktur.
:::

::: proof
Primalin bütün koşullarını $\le$ işaretli $A'x \le b'$ eşitsizlikleri olarak yazın. Bir $a_i x \le b_i$ satırı kalır. Bir $a_i x \ge b_i$ satırı $-a_i x \le -b_i$ olur, bir denklem ise iki satırı birden verir. $x_j \ge 0$ koşulu $-x_j \le 0$ olur, $x_j \le 0$ ise bir satır olarak kalır.

Ana biçim duali verir: $y'b'$'yü $y' \ge 0$ ve $y'A' = c$ kısıtlarıyla minimize edin. Satırda $\le$ varsa $y_i$, $i$ satırının çarpanı olsun. Satırda $\ge$ varsa $y_i$ çarpanın ters işaretlisi, satır bir denklemse iki çarpanın farkı olsun. Bu, kural 1'in işaretlerini verir ve böyle bir işareti olan her $y_i$, $y' \ge 0$ çarpanlarından gelir. $x$'in işaretleri için olan satırların sağ tarafı 0'dır. Demek ki $y'b' = yb$'dir. $v_j \ge 0$, $x_j$'nin işareti için olan satırın çarpanı olsun. $y'A' = c$'nin $j$. sütunu şudur:
$$ yA_j - v_j = c_j \ \text{ eğer } x_j \ge 0, \qquad yA_j = c_j \ \text{ eğer } x_j \text{ serbestse}, \qquad yA_j + v_j = c_j \ \text{ eğer } x_j \le 0 . $$
Bu özelliği olan bir $v_j \ge 0$ sayısı ancak ve ancak kural 2 sağlanıyorsa vardır. Demek ki iki dual programın olurlu değerleri aynıdır. İddialar artık ana biçim için @prop:lpsx-weak-duality, @thm:lpsx-duality ve @prop:lpsx-four-cases sonuçlarından çıkar. Bir program sınırsızsa, öbürünün olurlu bir noktası bir sınır verirdi.
:::

İki programın da olurlu noktası olmayabilir. Örneğin $x$'i $0 \cdot x \le -1$ kısıtıyla maksimize edin. $0 \cdot y = 1$ dual kısıtı da olanaksızdır.

@fig:pldy-table kuralları yan yana gösterir. Minimize eden bir program için tabloları sağdan sola okuyun. Bir işareti kontrol etmek için çarpanların ne işe yaradığını hatırlayın: bir maksimum için geçerli bir *üst* sınır vermelidirler. $\ge$ işaretli bir satır, yardım edebilmesi için önce ters çevrilmelidir, dolayısıyla çarpanı hiçbir zaman pozitif değildir.

::: figure fig:pldy-table {fig=c7-pldy-table width=0.95}
Maksimize eden bir primal program için kurallar. Sol tablonun bir satırını soldan sağa okuyun: primalin bir kısıtı, bir dual bilinmeyenin işaretini belirler. Sağ tablo aynısını primalin bilinmeyenleri için yapar. Her tablonun orta satırı “denklem, serbest” durumudur.
:::

::: example ex:pldy-mixed (Her tür satırı olan bir program)
$3x_1 + x_2 + x_3$'ü şu kısıtlarla maksimize edin:
$$ x_1 + x_2 + x_3 \le 4, \qquad x_1 - x_3 = 1, \qquad x_2 \ge 1, \qquad x_1 \ge 0, \ x_2 \ge 0, \ x_3 \text{ serbest} . $$
Dualde $y_1 \ge 0$, $y_2$ serbest ve $y_3 \le 0$'dır. $4y_1 + y_2 + y_3$ şu kısıtlarla minimize edilir:
$$ y_1 + y_2 \ge 3, \qquad y_1 + y_3 \ge 1, \qquad y_1 - y_2 = 1 . $$
$x = (2, 1, 1)$ noktası olurludur ve değeri 8'dir. $y = (2, 1, -1)$ noktası dual için olurludur ve değeri $8 + 1 - 1 = 8$'dir. Demek ki ikisi de optimaldir ve başka bir ispata gerek yoktur.
:::

::: example ex:pldy-triangle-dual (Üçgenin duali)
Kısım 2.1'in gevşetmesinde $\le$ işaretli satırlar ve $x \ge 0$ bilinmeyenleri vardır. Demek ki dualinde $y \ge 0$ ve her köşe için bir tane olmak üzere $\ge$ işaretli kısıtlar vardır: bir köşedeki iki ayrıtın çarpanlarının toplamı en az 1'dir. $(1/2, 1/2, 1/2)$ çözümü $3/2$ sınırını ispatlar. Onarımdan sonra yeni bir $x_1 + x_2 + x_3 \le 1$ satırı vardır, dolayısıyla dualde üç kısıtın hepsinde bulunan yeni bir $z$ bilinmeyeni vardır. Artık $z = 1$ ve $y = 0$ olurludur ve değeri 1'dir. *Primalin yeni bir kısıtı, dualin yeni bir bilinmeyenidir.* Tam sayılı bir dual çözüm bu yolla ortaya çıkabilir.
:::

## Üç biçimiyle Farkas lemması

Bir sistemin ne zaman çözümü yoktur? Satırlarının bir toplamı, $0 \le -1$ gibi bir çelişki verebilir. Farkas lemması, çözümsüz olmanın tek yolunun bu olduğunu söyler. Bir sistemin her biçiminin kendi lemma biçimi vardır.

::: theorem thm:pldy-farkas (Farkas lemması, üç biçim) {lean="none: Mathlib has the version for cones, ProperCone.hyperplane_separation"}
$A$ gerçek bir matris ve $b$ gerçek bir sütun olsun.

1. $Ax = b$'nin ancak ve ancak $yA \ge 0$ olan her $y$ için $yb \ge 0$ ise bir $x \ge 0$ çözümü vardır.
2. $Ax \le b$'nin ancak ve ancak $yA = 0$ olan her $y \ge 0$ için $yb \ge 0$ ise bir $x$ çözümü vardır.
3. $Ax \le b$'nin ancak ve ancak $yA \ge 0$ olan her $y \ge 0$ için $yb \ge 0$ ise bir $x \ge 0$ çözümü vardır.

$A$ ve $b$ rasyonelse ve sistemin bir çözümü varsa, rasyonel bir çözümü de vardır. Çözümü yoksa, kendi biçiminin koşullarını sağlayan ve $yb < 0$ olan bir tam sayı vektörü $y$ vardır.
:::

::: proof
Madde 1 @thm:cvxs-farkas teoremi, madde 2 ise @cor:cvxs-farkas-inequalities sonucudur. Madde 3 için sistemi $Ax \le b$, $-x \le 0$ olarak yazın ve madde 2'yi kullanın. Çarpanlar ilk satırlar için $y \ge 0$, öbürleri için $z \ge 0$'dır. Koşul $yA - z = 0$'dır ve sayı $yb + z \cdot 0 = yb$'dir. $z = yA$ olan bir $z \ge 0$ vektörü ancak ve ancak $yA \ge 0$ ise vardır. Bu, madde 3'tür.

Şimdi $A$ ve $b$ rasyonel olsun. Bir $Ax = b$, $x \ge 0$ sisteminin bir çözümü olsun. Öbürlerinin bileşimi olan denklemleri silin. Bu, çözümleri değiştirmez ve kalan satırlar bağımsızdır. Demek ki @thm:lpsx-fundamental gereğince bir temel olurlu çözüm vardır. Bunun sıfırdan farklı koordinatları, rasyonel denklemlerin tek çözümüdür, dolayısıyla rasyoneldir. Öbür iki biçim, başka harflerle birinci biçimdir: $x$'in serbest olduğu yerde $u, v \ge 0$ ile $x = u - v$ yazın ve aylak değişkenler ekleyin. Demek ki üç maddede de gerçek çözümler varsa rasyonel çözümler vardır. Şimdi sistemin çözümü olmasın ve $y$, kendi maddesindeki gibi, $yb < 0$ olan bir vektör olsun. $yb \le -1$ olması için $y$'yi pozitif bir sayıyla çarpın. $y$ üzerindeki koşullar ve $yb \le -1$, katsayıları rasyonel olan doğrusal eşitsizliklerdir ve bir çözümleri vardır. Demek ki rasyonel bir çözümleri vardır. Onu ortak bir paydayla çarpın.
:::

Demek ki rasyonel verilerde, olurlu nokta olmadığının bir ispatı tam sayılarla yazılabilir. @prop:gopt-lp-certificate gereğince, büyüklüğü verilerin büyüklüğüne göre polinom olan bir ispat vardır.

::: example ex:pldy-farkas (Çözümü olmayan bir sistem)
$x_1 + x_2 \le 1$, $-x_1 \le -1$, $-x_2 \le -1$ alın. Üç satırı toplayın: $0 \le -1$. Demek ki $y = (1, 1, 1)$, madde 2 anlamında, sistemin çözümü olmadığını ispatlar.
:::

## Tamamlayıcı gevşeklik

::: proposition prop:pldy-slackness (Tamamlayıcı gevşeklik, bütün biçimler) {lean="none: C4 has the statement for the standard form"}
$x$ ve $y$, @prop:pldy-duality önermesinin primal ve dual programları için olurlu olsun. İkisi birden ancak ve ancak şu koşullar sağlanıyorsa optimaldir:

1. her $i$ satırı için $y_i = 0$ ya da $a_i x = b_i$;
2. her $j$ bilinmeyeni için $x_j = 0$ ya da $yA_j = c_j$.
:::

::: proof
$yAx$'i araya koyun ve satırlara ve sütunlara göre sıralayın:
$$ yb - cx = (yb - yAx) + (yAx - cx) = \sum_{i} y_i (b_i - a_i x) + \sum_{j} (yA_j - c_j)\, x_j . $$
Kurallar gereğince her terimin iki çarpanının işareti aynıdır ya da biri 0'dır. Demek ki hiçbir terim negatif değildir. Toplam ancak ve ancak her terim 0 ise 0'dır; bu da iki koşuldur. @prop:pldy-duality gereğince iki olurlu noktanın ikisi de ancak ve ancak $yb = cx$ ise optimaldir.
:::

Bir denklem için ve serbest bir bilinmeyen için koşul, test gerektirmeden sağlanır. Demek ki yalnızca eşitsizlikleri test ederiz. Satırları karışık olan örnekte $y_1 = 2$ ve $y_3 = -1$ 0'dan farklıdır ve 1 ve 3 numaralı satırlar $x = (2, 1, 1)$'de eşitlikle sağlanır. Ayrıca $x_1 = 2$ ve $x_2 = 1$ 0'dan farklıdır ve bunların dual kısıtları $y$'de eşitliktir.

Önerme, kombinatoryal algoritmalar için bir plan verir. Üç özellik vardır: $x$ olurludur, $y$ olurludur ve iki koşul da sağlanır. Bunların ikisini koruyun ve üçüncüsü sağlanana kadar çalışın. Bölüm 3, 4, 5 ve 8'in birçok algoritması bu biçimdedir.

::: check chk:pldy-duality
1. Şu programın dualini yazın: $x_1 - x_2$'yi $x_1 + 2x_2 \ge 3$, $x_1 = 4$, $x_1 \ge 0$, $x_2 \le 0$ kısıtlarıyla maksimize edin. Primalin olurlu noktası var mıdır?
2. Bir $y$ vektörüyle, $x_1 + 3x_2 = 2$, $2x_1 + 5x_2 = 5$ sisteminin $x \ge 0$ çözümü olmadığını gösterin.
3. Üçgende $x = (1/2, 1/2, 1/2)$ olsun. Tamamlayıcı gevşeklik neden tek bir optimal dual çözüm bırakır?
:::
