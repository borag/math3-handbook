---
title: Köklü yönlü ağaçlar ve Euler devreleri
source: content/D3-graph-theory/10-graphs-and-matrices/03-gmx-best.md
source_hash: "19e0bb09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9, de Bruijn dizilerini Euler devrelerinden kurdu ve bir sayım sözü verdi. Bu sayım, yönlü çizgeler için bir matris-ağaç teoreminden ve Euler devreleriyle bir köke yönlendirilmiş ağaçlar arasındaki bir eşlemeden gelir.

Bu kısımda bir $D$ yönlü çizgesinin ilmekleri ve başlangıcı ile bitişi aynı olan birden çok yayı olabilir. Yaylar, aynı iki köşeyi birleştirseler bile ayrı nesnelerdir.

## Köklü yönlü ağaçlar

::: definition def:gmx-arborescence (Köklü yönlü ağaç)
$r$, bir $D$ yönlü çizgesinin bir köşesi olsun. $D$'nin $r$'ye yönelen bir **köklü yönlü ağaç**ı (arborescence), $D$'nin yaylarından oluşan ve yönlü döngü içermeyen bir $T$ kümesidir. $r \ne v$ olan her $v$ köşesi, $T$'nin tek bir yayının başlangıcıdır ve $r$ hiçbirinin başlangıcı değildir. Bu kümelerin sayısını $\tau_r(D)$ ile yazarız.
:::

::: lean def:gmx-arborescence
:::

$r$'den farklı her $v$ köşesinden başlayarak, $T$'nin yayları köşe tekrarı olmayan bir yönlü yol verir, bu yüzden yol $r$'de biter. Demek ki $T$, altta yatan çizgenin bir kapsayan ağacıdır ve her yay $r$'ye doğru yönlendirilmiştir. Bir ilmek yönlü bir döngüdür, bu yüzden hiçbir zaman $T$'de yer almaz.

$D$'nin çıkış derecesi Laplace matrisi $L^{+} = D^{+} - A$'dır. Burada $A$, $i \ne j$ için $i$'den $j$'ye giden yayları sayar ve $D^{+}$ çıkış derecelerinin köşegen matrisidir. İkisi de ilmekler olmadan alınır. $L^{+}$'nın her satırının toplamı 0'dır ama $L^{+}$ simetrik olmak zorunda değildir. $L^{+}_r$, $L^{+}$'dan $r$'nin satırı ve sütunu silinerek elde edilen matris olsun.

::: theorem thm:gmx-directed-matrix-tree (Yönlü çizgeler için matris-ağaç teoremi) {lean="none: the matrix-tree theorem for directed graphs is not in Mathlib; the proof is long"}
Bir $D$ yönlü çizgesinin her $r$ köşesi için $\tau_r(D) = \det L^{+}_r$.
:::

::: proof
İlmekleri atın; iki tarafı da değiştirmezler. Yaylar $e_1, \dots, e_m$ olsun. İki tane $m \times n$ matris tanımlayalım. $S$ matrisinin elemanı her yayın başlangıcında 1, başka yerlerde 0'dır. $B$ matrisi başlangıçta 1, bitişte $-1$ değerini alır. $S^{\mathsf T}B$ matrisinin $(u, v)$ elemanı, $u$'dan çıkan $e$ yayları üzerinden $B_{ev}$ toplamıdır. $v = u$ için bu $u$'nun çıkış derecesidir, $v \ne u$ için $u$'dan $v$'ye giden yayların sayısının eksilisidir. Demek ki $L^{+} = S^{\mathsf T}B$.

$S_r$ ve $B_r$, $S$ ve $B$'nin $r$ sütunu olmadan alınmış hâlleri olsun. O zaman $L^{+}_r = S_r^{\mathsf T}B_r$ olur ve @thm:gmx-cauchy-binet şunu verir:
$$ \det L^{+}_r = \sum_{F} \det S_r[F] \det B_r[F] , $$
burada toplam $n - 1$ yaylık $F$ kümeleri üzerindendir ve $F$'nin satırları iki matriste aynı sıradadır. Satırların yeni bir sırası iki işareti birlikte değiştirir, bu yüzden sırayı seçebiliriz. $S_r[F]$'nin her satırında en fazla bir tane 1 vardır ve $r$'den çıkan bir yay için satır sıfır satırıdır. Bu yüzden $\det S_r[F] \ne 0$ olması için, $r$ dışındaki her $v$ köşesinin $F$'nin tek bir $h_v$ yayının başlangıcı olması ve $r$'nin hiçbirinin başlangıcı olmaması gerekir. $h_v$'nin satırını $v$'nin satırı olarak sıralayın. O zaman $S_r[F] = I$ olur.

Şimdi $B_r[F]$, $(v, v)$ yerinde 1 elemanına sahiptir ve $h_v$, $v$'den $r$'den farklı bir $w$ köşesine gidiyorsa $(v, w)$ yerinde $-1$ elemanına sahiptir. $h_v$ yayları yönlü bir döngü içeriyorsa, döngünün köşelerinin satırları toplamda sıfır vektörünü verir, yani $\det B_r[F] = 0$ olur. Döngü içermiyorlarsa $F$ bir köklü yönlü ağaçtır. Köşeleri, her $v$ köşesi $h_v$'nin bitişinden sonra gelecek biçimde sıralayın; örneğin $r$'ye giden yolun uzunluğuna göre. O zaman $B_r[F]$ köşegeninde 1 olan bir üçgensel matristir ve determinantı 1'dir.
:::

Yönsüz bir çizge için her ayrıtı iki zıt yayla değiştirin. O zaman $L^{+} = L$ olur ve $r$'ye yönelen bir köklü yönlü ağaç, ayrıtları $r$'ye doğru yönlendirilmiş bir kapsayan ağaçtır. Böylece @thm:gmx-matrix-tree özel bir durumdur. @fig:gmx-arborescence bir örnek veriyor.

::: figure fig:gmx-arborescence {fig=d3-gmx-arborescence width=0.8}
Solda: $r, 1, 2, 3$ üzerinde bir yönlü çizge ve satırları ile sütunları $1, 2, 3$ olan $L^{+}_r$ matrisi. Determinant $2 \cdot 3 = 6$'dır. Sağda: $r$'ye yönelen altı köklü yönlü ağaç. $r$ dışındaki her $v$ köşesinden iki yay çıkar, bu da sekiz seçim verir; hem $1 \to 2$ hem $2 \to 1$ yayını kullanan iki seçim bir döngü içerir.
:::

## BEST teoremi

$D$, altta yatan çizgesi bağlantılı olan ve her köşede $\deg^{+}(v) = \deg^{-}(v)$ sağlayan bir yönlü çizge olsun, tıpkı @thm:dig-euler-directed içindeki gibi. Burada bir ilmek iki dereceye de sayılır. $D$'nin Euler devrelerini yaylardan oluşan devirli diziler olarak sayarız. Yani biri diğerinin kaydırılmışı ise iki devre aynıdır. Bunların sayısı $\operatorname{ec}(D)$ olsun. Adını N. G. de Bruijn, T. van Aardenne-Ehrenfest, C. A. B. Smith ve W. T. Tutte'den alan teoreme **BEST teoremi** (BEST theorem) denir [@vanaardenne1951; @smith1941].

::: theorem thm:gmx-best (BEST teoremi) {lean="none: the BEST theorem is not in Mathlib, and it needs Euler circuits of directed graphs"}
$D$ yukarıdaki gibi bir yönlü çizge olsun. O zaman her $r$ köşesi için
$$ \operatorname{ec}(D) = \tau_r(D) \prod_{v} \big(\deg^{+}(v) - 1\big)! . $$ {#eq:gmx-best}
:::

::: proof
$r$'den çıkan bir $e_0$ yayını sabitleyin. Her Euler devresinin $e_0$ ile başlayan tek bir kaydırılmışı vardır, bu yüzden $e_0$ ile başlayan ve $r$'de biten Euler devrelerini, yani $W$'leri sayarız. $r$'den farklı her $v$ için $\ell_v$, $W$ içinde $v$'den çıkan son yay olsun.

$\ell_v$ yayları, $r$'ye yönelen bir $T$ köklü yönlü ağacı oluşturur. $\ell_v$'nin $v$'den $w$'ye gittiğini ve $w \ne r$ olduğunu varsayın. $\ell_v$'den sonra devre $w$'dedir ve $r$'de bittiği için $w$'den daha sonra yine çıkar. Demek ki $w$'den son çıkış, $v$'den son çıkıştan sonra gelir. Aynı gerekçe $\ell_v$'nin bir ilmek olmadığını gösterir. $T$'nin yayları boyunca son çıkışların zamanları artar, bu yüzden $T$ yönlü döngü içermez.

Şimdi her köşe için, $W$'nin ondan çıkan diğer yayları hangi sırayla kullandığını kaydedin. $r$'de bunlar $e_0$ dışındaki $\deg^{+}(r) - 1$ yaydır, $r$ dışındaki bir $v$'de ise $\ell_v$ dışındaki yaylardır. Bu, $\prod_v (\deg^{+}(v) - 1)!$ seçim verir. $T$ ve sıraların $W$'yi belirlediğini, ayrıca her $T$ ve her sıra seçiminin bir $W$'den geldiğini göstereceğiz.

$T$ ve sıralar verildiğinde $e_0$ ile başlayın ve her köşeden, sırasındaki kullanılmamış bir sonraki yayla çıkın; $\ell_v$ ise diğerlerinin hepsinden sonra gelsin. Bu verilerle tek yürüyüş budur, yani $W$ belirlidir. Yürüyüş $r$'den farklı bir $v$ köşesine girdiğinde, kullandığı yaylardan $v$'ye girenlerin sayısı $v$'den çıkanların sayısından fazladır, bu yüzden $v$'den çıkan bir yay kullanılmamıştır. Böylece yürüyüş $r$'de durur ve $r$'den çıkan bütün yaylar kullanılmıştır. Bir $u$ köşesinden çıkan bir yayın kullanılmadığını varsayın. O zaman $u \ne r$'dir ve en son gelen $\ell_u$ yayı kullanılmamıştır. Onun bitişi $w$'nin kullanılmamış bir giriş yayı vardır. $w \ne r$ ise yürüyüş $w$'ye eşit sayıda girmiş ve çıkmıştır, bu yüzden $w$'den çıkan kullanılmamış bir yay da vardır ve $\ell_w$ kullanılmamıştır. $T$'yi bu biçimde $r$'ye kadar izleyin. O zaman $r$'nin kullanılmamış bir giriş yayı vardır; oysa yürüyüş $r$'ye çıkış sayısı kadar, yani $\deg^{+}(r) = \deg^{-}(r)$ kez girmiştir. Bu bir çelişkidir. Demek ki yürüyüş bir Euler devresidir, son çıkışları $T$'nin yayları, sıraları da verilen sıralardır.
:::

@fig:gmx-best ispatı küçük bir çizge üzerinde tersten çalıştırıyor.

::: figure fig:gmx-best {fig=d3-gmx-best width=0.75}
$1, 2, 3$ üzerinde, herhangi iki köşe arasında iki yönde de yay bulunan tam yönlü çizge. Solda: renkli gösterilen $T = \{2 \to 1, 3 \to 1\}$ köklü yönlü ağacı ve ilk yay $e_0 = 1 \to 2$. Sağda: bunun verdiği $1, 2, 3, 2, 1, 3, 1$ Euler devresi; yaylar sırayla numaralanmıştır. Burada $\tau_1 = 3$ ve her çıkış derecesi 2'dir, yani $\operatorname{ec} = 3$.
:::

## De Bruijn dizilerini saymak

@def:dig-de-bruijn-graph içindeki $B(k, n)$ de Bruijn çizgesinin bir Euler devresi bir de Bruijn dizisi verir ve her dizi tek bir devreden gelir. Bu yüzden de Bruijn dizilerinin sayısı, kaydırmalar farkıyla, $\operatorname{ec}(B(k, n))$'dir.

::: proposition prop:gmx-de-bruijn-count (De Bruijn dizilerinin sayısı) {lean="none: rests on the BEST theorem"}
$k \ge 2$ ve $n \ge 2$ için, $k$ ve $n$ değerlerine ait de Bruijn dizileri kaydırmalar farkıyla tam olarak $(k!)^{k^{n-1}}/k^n$ tanedir.
:::

::: proof
$N = k^{n-1}$ köşe sayısı ve $A$, ilmekler köşegende sayılarak $B(k, n)$'nin komşuluk matrisi olsun. Her kelimeden her kelimeye uzunluğu $n - 1$ olan tek bir yürüyüş vardır: ikinci kelimenin harflerini birer birer ekler. Demek ki $A^{n-1} = J$. $A$'nın her satırının toplamı $k$'dır, bu yüzden $AJ = kJ$. O zaman $A^{n-1}(A - kI) = AJ - kJ = 0$ olur ve $A$'nın her özdeğeri 0 ya da $k$'dır. $A$'nın izi ilmeklerin sayısıdır, bu da $k$'dır. Demek ki $k$ bir kez, 0 ise $N - 1$ kez özdeğerdir ve $\det(xI - A) = x^{N-1}(x - k)$.

Her çıkış derecesi $k$'dır, bu yüzden $L^{+} = kI - A$ ve $\det(xI - L^{+}) = x(x - k)^{N-1}$ olur. @prop:eig-charpoly-coefficients gereğince $x$'in katsayısı, $N - 1$ boyutlu esas minörlerin toplamının $(-1)^{N-1}$ katıdır; bu minörler $\det L^{+}_r = \tau_r$ sayılarıdır. Demek ki $\sum_r \tau_r = k^{N-1}$. @thm:gmx-best gereğince $\tau_r$, $\operatorname{ec}$'nin $r$'ye bağlı olmayan bir çarpıma bölünmüş hâlidir, bu yüzden bütün $\tau_r$ eşittir ve $\tau_r = k^{N-1}/N = k^{N-n}$. O zaman
$$ \operatorname{ec}(B(k, n)) = k^{N-n} \big((k-1)!\big)^{N} = \frac{(k!)^{N}}{k^n} . $$
:::

$k = 2$ için bu $2^{2^{n-1} - n}$'dir; Bölüm 9'daki de Bruijn sayımıdır. $k = 2$ ve $n = 3$ için 2, $k = 3$ ve $n = 2$ için 24 verir. `examples/D3/spectral` içindeki `EulerCircuits` fonksiyonu @eq:gmx-best denkleminin sağ tarafını hesaplar. Testler onu tüm devreler üzerinde yapılan bir aramayla ve yedi $(k, n)$ ikilisi için formülle karşılaştırır.

::: check chk:gmx-best
1. $n$ köşeli yönlü döngü için $\tau_r$ değerini bulun ve onun için @eq:gmx-best denklemini kontrol edin.
2. Tek bir köşedeki iki ilmek bir yönlü çizge oluşturur. Euler devrelerini @eq:gmx-best ile sayın.
3. Bir yönlü çizgede 1'den 2'ye iki yay ve 2'den 1'e iki yay var. $\tau_1$ ve $\operatorname{ec}$ değerlerini bulun ve devreleri listeleyin.
:::
