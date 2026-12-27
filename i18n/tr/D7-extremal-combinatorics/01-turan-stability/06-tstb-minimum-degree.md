---
title: Büyük en küçük derece
source: content/D7-extremal-combinatorics/01-turan-stability/06-tstb-minimum-degree.md
source_hash: "37858fdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ayrıt sayısı üzerindeki bir koşul birkaç kötü ayrıta izin verir: $T_r(n)$ çizgesine yakın bir çizgenin, komşuluğu tuhaf olan bir köşesi olabilir. Her köşenin derecesi büyükse böyle bir köşe yoktur ve o zaman hiçbir silme gerekmez. $r = 2$ için bu, @thm:tur-andrasfai ile verilen sonuçtur: $\delta(G) > \frac{2n}{5}$ koşulunu sağlayan üçgensiz bir çizge iki parçalıdır. Burada $\delta(G)$, $G$'nin en küçük derecesidir. Bu kısım bütün $r$ değerlerini ele alır.

## Sınırı gösteren çizgeler

Beşgenin şişirilmesinin derecesi $\frac{2n}{5}$'tir ve bu çizge iki parçalı değildir. Daha büyük $r$ için onu bağımsız kümelerle birleştiririz. Köşe kümeleri ayrık olan iki çizgenin birleştirilmesinde, her iki çizgenin ayrıtları ve ikisi arasındaki bütün ayrıtlar bulunur.

::: example ex:tstb-join (Beşgenin ve bağımsız kümelerin birleştirilmesi)
$r \ge 2$ ve $a \ge 1$ olsun. Beşgenin, parçalarının büyüklüğü $a$ olan şişirilmesini ve büyüklüğü $3a$ olan $r - 2$ bağımsız kümeyi alın. Bu $r - 1$ çizgenin herhangi ikisini birleştirin. Elde edilen $G$ çizgesinin $n = 5a + 3a(r - 2) = (3r - 1)a$ köşesi vardır.

Şişirilmiş beşgenin bir köşesinin derecesi $2a + 3a(r - 2) = (3r - 4)a$ olur. Bir bağımsız kümenin bir köşesinin derecesi $5a + 3a(r - 3) = (3r - 4)a$ olur. Dolayısıyla $\delta(G) = \frac{3r - 4}{3r - 1}\, n$.

Bir tam alt çizgenin şişirilmiş beşgende en çok 2 köşesi, her bağımsız kümede de en çok bir köşesi vardır; bu yüzden $K_{r+1}$ yoktur. Bir boyamada bağımsız kümeler ve şişirilmiş beşgen ayrık renk kümeleri kullanır ve şişirilmiş beşgen 3 renk gerektirir. Dolayısıyla $G$ için $r + 1$ renk gerekir ve $G$, $r$-parçalı değildir. $r = 3$ ve $a = 1$ için bu, @fig:tstb-minimum-degree içindeki 8 köşeli ve bütün dereceleri $5 = \frac{5 \cdot 8}{8}$ olan çizgedir.
:::

::: figure fig:tstb-minimum-degree {fig=d7-tstb-minimum-degree width=0.9}
@ex:tstb-join içindeki çizge, $r = 3$ için. (a) $a = 1$ ile: koyu çizilen $c_1, \dots, c_5$ köşeleri üzerindeki beşgen ve bu beş köşenin hepsine komşu olan üç köşe $z_1, z_2, z_3$. Her köşenin derecesi 5'tir. (b) Bütün $a$ değerleri için büyüklükler: bir döngü üzerinde, büyüklüğü $a$ olan beş küme ve büyüklüğü $3a$ olan bir bağımsız küme. Bir çizgi, iki küme arasındaki bütün ayrıtları gösterir.
:::

Bağımsız kümelerin büyüklüğü $3a$'dır, çünkü o zaman her iki türden köşelerin derecesi aynıdır. Başka büyüklükte kümelerle, iki dereceden biri $n$'ye kıyasla küçülür.

::: theorem thm:tstb-aes (Andrásfai-Erdős-Sós teoremi)
$r \ge 2$ olsun ve $G$, $n \ge 1$ köşeli, $K_{r+1}$ içermeyen ve şu koşulu sağlayan bir çizge olsun:
$$ \delta(G) > \frac{3r - 4}{3r - 1}\, n . $$
O zaman $G$, $r$-parçalıdır.
:::

Bütün $r \ge 2$ için bu önermeye **Andrásfai-Erdős-Sós teoremi** (Andrásfai-Erdős-Sós theorem) adı verilir [@andrasfai1974]. @ex:tstb-join gereğince $\frac{3r - 4}{3r - 1}$ sayısı her $r$ için en iyisidir. $r = 2, 3, 4$ için bu sayı $\frac{2}{5}, \frac{5}{8}, \frac{8}{11}$ olur.

## Brandt'ın ispatı

$r = 2$ için D3'teki ispat, tek uzunluklu en kısa bir döngünün köşelerine bağlı ayrıtları sayar. Brandt, aynı işi bütün $r$ değerleri için yapan bir yapı buldu [@brandt2003]: $r - 1$ köşeli iki tam alt çizge, beşgene benzeyen üç köşelik bir kümeyle birbirine bağlanır.

::: proof
Plan: $G$, $K_{r+1}$ içermeyen maksimal bir çizge olana kadar ayrıt ekleriz. $G$ tam çok parçalı değilse, özel bir konumda duran üç köşe $v, w_1, w_2$ ile iki tam çizge $S$ ve $T$ içerir. $S \cap T$ kümesinin olabildiğince büyük olduğu konumu alırız. O zaman $G$'nin her köşesi bu konfigürasyonun birçok köşesine komşu değildir ve bu, en küçük dereceyi sınırlar.

*Adım 1: maksimal bir çizge.* $G$'ye, bir $K_{r+1}$ oluşmadan bir ayrıt ekleyebiliyorsak bunu yaparız. En küçük derece azalmaz ve yeni çizge $r$-parçalıysa $G$ de öyledir. Bu yüzden her yeni ayrıtın bir $K_{r+1}$ oluşturduğunu varsayabiliriz. Bu, komşu olmayan herhangi iki köşenin ortak komşuluğunda $r - 1$ köşeli bir tam alt çizge bulunduğu anlamına gelir.

“Eşit ya da komşu değil” bağıntısı geçişkense bir denklik bağıntısıdır. Sınıfları bağımsız kümelerdir ve farklı sınıflardaki köşeler komşudur. Dolayısıyla $G$ tam çok parçalıdır. $K_{r+1}$ içermediği için en çok $r$ parçası vardır ve ispat biter.

*Adım 2: konfigürasyon.* Şimdi bağıntının geçişken olmadığını varsayalım. O zaman öyle $v, w_1, w_2$ köşeleri vardır ki $w_1 w_2$ bir ayrıttır ve $v$ ne $w_1$'e ne de $w_2$'ye komşudur. Adım 1 gereğince $r - 1$ köşeli öyle $S$ ve $T$ tam alt çizgeleri vardır ki $S$, $N(v) \cap N(w_1)$ içinde ve $T$, $N(v) \cap N(w_2)$ içinde bulunur. Dolayısıyla şu dört küme
$$ S \cup \{v\}, \quad S \cup \{w_1\}, \quad T \cup \{v\}, \quad T \cup \{w_2\} $$ {#eq:tstb-four-cliques}
$r$ köşeli tam alt çizgeler gerer. $r = 2$ için bu, $v, s, w_1, w_2, t$ 5-döngüsüdür. Bu özellikleri taşıyan bütün $(v, w_1, w_2, S, T)$ seçimleri arasından, $k = \lvert S \cap T \rvert$ sayısının olabildiğince büyük olduğu bir seçim alırız. $S = T$ olsaydı $S \cup \{w_1, w_2\}$ bir $K_{r+1}$ gererdi. Dolayısıyla $k \le r - 2$.

$W = \{v, w_1, w_2\} \cup S \cup T$ olsun. $v, w_1, w_2$ köşeleri $S \cup T$ içinde değildir: örneğin $w_1 \notin T$, çünkü $w_1$, $v$'ye komşu değildir. Dolayısıyla $\lvert W \rvert = 3 + 2(r - 1) - k = 2r + 1 - k$.

*Adım 3: $S \cap T$ kümesinin tamamına komşu olan bir köşe.* $x$, $G$'nin $S \cap T$ kümesindeki her köşeye komşu olan herhangi bir köşesi olsun. $W$'nin en az 3 köşesinin $x$'e komşu olmadığını iddia ediyoruz. Burada $x$, $W$ içindeyse, kendisine komşu değil sayılır.

$W$'nin en çok 2 köşesinin $x$'e komşu olmadığını varsayalım. $G$, $K_{r+1}$ içermediği için @eq:tstb-four-cliques ile verilen kümelerin her biri $x$'e komşu olmayan bir köşe içerir ve bu köşe $S \cap T$ içinde değildir. $(S \setminus T) \cup \{w_1\}$ ve $(T \setminus S) \cup \{w_2\}$ kümeleri ayrıktır. Dolayısıyla her biri $x$'e komşu olmayan tek bir köşe içerir; bunlara $y$ ve $z$ diyelim. $x$, $W$'nin diğer bütün köşelerine komşudur. Özel olarak $x$, $v$'ye komşudur. $S \cup \{v\}$ ve $T \cup \{v\}$ kümelerinde de $x$'e komşu olmayan bir köşe bulunmalıdır, bu yüzden $y \in S \setminus T$ ve $z \in T \setminus S$. Dolayısıyla $x$; $v$'ye, $w_1$'e ve $w_2$'ye komşudur.

$S' = (S \setminus \{y\}) \cup \{x\}$ ve $T' = (T \setminus \{z\}) \cup \{x\}$ olsun. Her ikisi de $r - 1$ köşeli tam alt çizgeler gerer; $x = y$ ya da $x = z$ olduğunda da bu doğrudur. $S'$ kümesinin bütün köşeleri $v$ ve $w_1$'e, $T'$ kümesinin bütün köşeleri $v$ ve $w_2$'ye komşudur. Dolayısıyla $(v, w_1, w_2, S', T')$, Adım 2'deki gibi bir seçimdir. Ama $S' \cap T'$ kümesi $S \cap T$ kümesini ve $x$'i içerir; ayrıca $x \notin S \cap T$, çünkü $x$, $S \cap T$ kümesinin her köşesine komşudur. Bu, $k$'nin seçimiyle çelişir ve iddia ispatlanmış olur.

*Adım 4: sayım.* $X$, $S \cap T$ kümesinin tamamına komşu olan köşelerin kümesi olsun. $S \cap T$ kümesinin her köşesi için, o köşeye komşu olmayan en çok $n - \delta(G)$ köşe vardır, bu yüzden en çok $k(n - \delta(G))$ köşe $X$'in dışındadır. $X$ içindeki bir köşenin $W$ içinde en çok $\lvert W \rvert - 3$ komşusu vardır. $X$ dışındaki bir köşenin en çok $\lvert W \rvert - 1$ komşusu vardır. $W$'nin bir köşesi ile onun bir komşusundan oluşan ikilileri sayarız ve $\delta(G)$ yerine $\delta$ yazarız:
$$ \lvert W \rvert\, \delta \le \sum_{y \in W} d(y) \le (\lvert W \rvert - 3)\, n + 2 k (n - \delta) . $$
$\lvert W \rvert = 2r + 1 - k$ ile bu şudur:
$$ (2r + 1 + k)\, \delta \le (2r - 2 + k)\, n , \qquad \text{dolayısıyla} \qquad \delta \le \left( 1 - \frac{3}{2r + 1 + k} \right) n . $$ {#eq:tstb-brandt}
Sağ taraf $k$ ile birlikte büyür ve $k \le r - 2$. Dolayısıyla $\delta \le \left( 1 - \frac{3}{3r - 1} \right) n = \frac{3r - 4}{3r - 1}\, n$. Bu, $\delta(G)$ üzerindeki koşulla çelişir.
:::

@ex:tstb-join içindeki çizgede $r = 3$ ve $a = 1$ için ispattaki konfigürasyon, iki köşe dışında çizgenin tamamıdır: $v = c_1$, $w_1 = c_3$, $w_2 = c_4$, $S = \{c_2, z_1\}$ ve $T = \{c_5, z_1\}$. Burada $k = 1 = r - 2$ ve $\lvert W \rvert = 6$. @eq:tstb-brandt sınırı $\delta \le \frac{5}{8} \cdot 8 = 5$ olur ve eşitlik sağlanır.

::: pitfall pit:tstb-mean-degree (Ortalama derece yetmez)
Koşul ortalama derece üzerine değil, en küçük derece üzerinedir. $n \ge 5$ olsun ve $p = \lfloor \frac{n-1}{2} \rfloor$ ile $q = \lceil \frac{n-1}{2} \rceil$ değerlerini kullanarak $K_{p,q}$ çizgesini alın. @sec:tstb-opening kısmındaki gibi bir $xy$ ayrıtını silin ve yeni bir $w$ köşesini $x$ ve $y$'ye bağlayın. Bu çizgede üçgen yoktur ve $\lfloor \frac{(n-1)^2}{4} \rfloor + 1$ ayrıt vardır, bu yüzden ortalama derecesi büyük $n$ için $\frac{n}{2}$'ye yakındır. Ama bir 5-döngüsü vardır, dolayısıyla iki parçalı değildir. Bunun sorumlusu, derecesi 2 olan $w$ köşesidir.
:::

## Teorem ve kararlılık

Teorem, kararlılığa giden ikinci bir yol verir. $G$, $K_{r+1}$ içermesin ve küçük bir $\delta$ ile $t_r(n) - \delta n^2$ ayrıtı olsun. Derecesi küçük olan köşeleri birbiri ardına sileriz. Az sayıda köşenin silindiği ve geriye kalanın @thm:tstb-aes koşulunu sağladığı gösterilebilir; bu yüzden geriye kalan, kesin olarak $r$-parçalıdır. Bu adımı ayrıntılı yazmıyoruz. Önce bir çizgeyi temizlemek, sonra kesin bir teorem kullanmak ekstremal çizge teorisinde yaygın bir kalıptır.

::: check chk:tstb-minimum-degree
1. 20 köşeli bir çizge $K_5$ içermiyor ve bütün dereceleri en az 15. Bu çizgenin 4-parçalı olduğunu gösterin.
2. Beşgendeki $(v, w_1, w_2, S, T)$ konfigürasyonu nedir ve @eq:tstb-brandt ne söyler?
3. Teorem, ispatta neden $r \ge 2$ koşuluna ihtiyaç duyar? Önerme $r = 1$ için doğru mudur?
:::
