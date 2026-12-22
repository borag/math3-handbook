---
title: 2-bağlantılı çizgeler ve kulaklar
source: content/D3-graph-theory/01-graph-connectivity/03-kcon-ears.md
source_hash: "8d31e691"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Whitney 2-bağlantılı çizgeleri iki biçimde betimledi: köşe çiftlerinden geçen döngülerle ve tek tek yollar eklenen bir döngüyle.

## Kulak ayrışımları

::: definition def:kcon-ear-decomposition (Kulak ayrışımı)
Uçları $H$'nin birbirinden farklı iki köşesi olan ve öteki köşeleri ile ayrıtları $H$'de bulunmayan bir $G$ yoluna, $G$'nin $H$ alt çizgesi için bir [kulak]{.idx} denir. $G$'nin **kulak ayrışımı** (ear decomposition), $P_0$'ın bir döngü olduğu, $i \ge 1$ için her $P_i$'nin $P_0 \cup \dots \cup P_{i-1}$ alt çizgesinin bir kulağı olduğu ve $P_0 \cup \dots \cup P_k = G$ olan bir $P_0, P_1, \dots, P_k$ dizisidir.
:::

::: lean def:kcon-ear-decomposition
:::

Bir kulak, $H$'nin iki köşesi arasındaki tek bir ayrıt da olabilir. $H$'de tek bir köşesi olan ve $H$'de hiç ayrıtı bulunmayan bir $G$ döngüsüne $H$ için bir [kapalı kulak]{.idx} denir. Bir [kapalı kulak ayrışımı]{.idx}, $P_0$'dan sonra kulaklara ve kapalı kulaklara izin verir.

Her kulak, ayrıt sayısından bir eksik yeni köşe ekler ve $P_0$ döngüsünün köşe sayısı ayrıt sayısına eşittir. Bu yüzden $n$ köşeli ve $m$ ayrıtlı bir çizgenin kulak ayrışımında, $P_0$ da sayılırsa, $m - n + 1$ yol vardır. Aynı sayı kapalı kulak ayrışımı için de geçerlidir. @fig:kcon-ears, Petersen çizgesinin bir kulak ayrışımındaki $15 - 10 + 1 = 6$ yolu gösteriyor.

::: figure fig:kcon-ears {fig=d3-kcon-ears width=0.6}
Petersen çizgesinin bir kulak ayrışımı: dış döngü $P_0 = 0\,1\,2\,3\,4\,0$, sonra kulaklar $P_1 = 0\,5\,7\,2$, $P_2 = 1\,6\,8\,3$, $P_3 = 4\,9\,7$, $P_4 = 9\,6$ ve $P_5 = 8\,5$. Her biri kendi renginde çizilmiştir.
:::

## Whitney teoremi

::: theorem thm:kcon-whitney-two-connected (2-bağlantılı çizgeler üzerine Whitney teoremi) {lean="none: Mathlib has no vertex connectivity and no ear decompositions; the proof is long"}
En az üç köşesi olan bir $G$ çizgesi için aşağıdakiler denktir:

1. $G$ 2-bağlantılıdır;
2. $G$'nin herhangi iki köşesi ortak bir döngü üzerindedir;
3. $G$'nin bir kulak ayrışımı vardır.
:::

::: proof
(2)'den (1) çıkar. $G - v$ bağlantısız olsun ve $x$ ile $y$ farklı bileşenlerde bulunsun. $x$ ve $y$'den geçen bir döngü, $x$'ten $y$'ye giden ve yalnızca uçlarını paylaşan iki yoldur ve bunlardan biri $v$'den geçmez. Bu, $x$ ve $y$'nin seçimiyle çelişir. Ayrıca $G$ bağlantılıdır, dolayısıyla $G$ 2-bağlantılıdır.

(1)'den (2) çıkar. $x \ne y$ olsun ve $d(x, y)$ uzaklığı üzerinden tümevarım kullanın. $d(x, y) = 1$ ise $\kappa'(G) \ge \kappa(G) \ge 2$ olduğundan @thm:kcon-whitney-inequality gereğince $G - xy$ bağlantılıdır. $G - xy$ içindeki $x$'ten $y$'ye bir yol ve $xy$ ayrıtı bir döngü oluşturur. $d(x, y) \ge 2$ ise $w$, $x$'ten $y$'ye en kısa bir yolda $y$'den önceki köşe olsun. O zaman $d(x, w) = d(x, y) - 1$ olur. Bu yüzden tümevarımla $x$ ve $w$'den geçen bir $C$ döngüsü vardır; bu döngü, $x$'ten $w$'ye giden iki yolun, $P$ ve $Q$'nun birleşimidir. $y \in C$ ise iş bitmiştir. Değilse $G - w$ bağlantılı olduğundan $G - w$ içinde $x$'ten $y$'ye giden bir $R$ yolu vardır. $z$, $R$'nin $C$ üzerindeki son köşesi olsun. $z$, $w$ değildir, bu yüzden onu $P$ üzerinde alabiliriz. O zaman şu iki yol $x$'ten $y$'ye gider ve yalnızca uçlarını paylaşır: birincisi $P$ boyunca $z$'ye, sonra $R$ boyunca $y$'ye gider; ikincisi $Q$ boyunca $w$'ye, sonra $wy$ ayrıtıyla $y$'ye gider. Birlikte $x$ ve $y$'den geçen bir döngü oluştururlar.

(3)'ten (1) çıkar. Bir döngü 2-bağlantılıdır. $H$ 2-bağlantılı olsun, $P$ de uçları $a \ne b$ olan bir $H$ kulağı olsun. $H \cup P$'nin 2-bağlantılı olduğunu gösterelim. $v$, $P$'nin bir iç köşesiyse $(H \cup P) - v$, $a$ ve $b$ köşelerinde iki yolun sarktığı $H$'dir. $v \in H$ ise $H - v$ bağlantılıdır ve $P$'nin iç köşeleri $a$'da ya da $b$'de sarkar; bunlardan biri $v$ değildir. Dolayısıyla hiçbir köşe $H \cup P$'yi bağlantısız yapmaz ve kulaklar üzerinden tümevarım (1)'i verir.

(1)'den (3) çıkar. 2-bağlantılı bir çizgenin (2) gereğince bir döngüsü vardır. $G$'nin kulak ayrışımı olan alt çizgeleri arasından en büyüklerinden birini, $H$'yi alın. $G$'nin $H$'nin iki köşesi arasındaki her ayrıtı $H$ içindedir, çünkü aksi hâlde bu ayrıt uzunluğu 1 olan bir kulaktır. $V(H) \ne V(G)$ olsun. $G$ bağlantılı olduğundan $u \in H$ ve $v \notin H$ olan bir $uv$ ayrıtı vardır. $G - u$ bağlantılıdır, bu yüzden $v$'den $H - u$'ya giden bir yolu vardır. Bu yolun $H$ içindeki ilk $w$ köşesine kadar olan kısmını alın. Önüne $uv$ ayrıtı konunca bu, $H$'nin $u$'dan $w$'ye giden bir kulağı olur. Bu, $H$'nin seçimiyle çelişir. Demek ki $V(H) = V(G)$ ve o zaman $H = G$.
:::

(1)'den (3)'ün çıktığını gösteren ispat, ayrışımın herhangi bir döngüyle başlayabileceğini de gösterir. @exr:kcon-closed-ears alıştırmasında görüleceği gibi, kapalı kulaklar ayrıtlar için aynı işi görür.

::: theorem thm:kcon-closed-ears (Kapalı kulaklar) {lean="none: Mathlib has no ear decompositions; the proof is long"}
En az iki köşesi olan bir çizge, ancak ve ancak kapalı kulak ayrışımı varsa 2-ayrıt-bağlantılıdır.
:::

## Derinlik öncelikli ağaçtan kulaklar

Derinlik öncelikli arama, doğrusal zamanda bir kulak ayrışımı verir. Her geri ayrıt, üst ucu $v$'den alt ucu $w$'ye iner. Algoritma, $v$'deki aramanın sırasına göre her geri ayrıt için $w$'ye iner ve işaretli bir köşeye varana kadar ağaçta yukarı tırmanır. İzlenen yola bir [zincir]{.idx} denir.

::: algorithm alg:kcon-ears (Zincirlerle kulaklar)
1. derinlik öncelikli aramayı çalıştırın; $v_1, \dots, v_n$ köşeleri aramadaki sırayla olsun
2. $v = v_1, \dots, v_n$ için ve $v$'den bir $w$'ye inen her geri ayrıt için:
3. $\quad$ $v$'yi işaretleyin ve $v, w$ zincirini başlatın
4. $\quad$ zincirin son köşesi $x$ işaretli değilken: $x$'i işaretleyin ve $\mathrm{parent}(x)$'i zincire ekleyin
5. $\quad$ zinciri çıktı olarak verin
:::

```go file=examples/D3/connectivity/connectivity.go region=ears
visited := make([]bool, n)
for _, v := range order {
    for _, w := range g.Neighbors(v) {
        if pre[w] < pre[v] || parent[w] == v {
            continue // only the back edges from v down to a descendant w
        }
        visited[v] = true
        ear := []int{v, w}
        for x := w; !visited[x]; x = parent[x] { // climb the tree to a visited vertex
            visited[x] = true
            ear = append(ear, parent[x])
        }
        ears = append(ears, ear)
    }
}
```

::: proposition prop:kcon-chains (Zincirler bir kulak ayrışımıdır) {lean="none: a statement about the output of the chain algorithm, and Mathlib has no model of it"}
$G$ 2-bağlantılıysa @alg:kcon-ears algoritmasının zincirleri, çıktı sırasına göre, $G$'nin bir kulak ayrışımıdır. İlk zincir kökten geçen bir döngüdür ve sonraki her zincir bir kulaktır.
:::

::: proof
$r$ kök olsun. $G - r$ bağlantılı olduğundan $r$'nin tek bir çocuğu vardır ve $r$'nin derecesi en az 2 olduğundan $r$'den bir $w$'ye inen bir geri ayrıt vardır. İlk zincir $w$'den işaretsiz köşeler üzerinden $r$'ye tırmanır, bu yüzden bir döngüdür. Sonraki her zincir işaretli bir köşede başlar ve tırmanışının ilk işaretli köşesinde biter, iç köşeleri de yenidir. İki ucunun farklı olduğunu ve zincirlerin her ayrıtı kullandığını göstermek kalıyor.

$x \ne r$ bir köşe olsun. $u$'da başlayan bir zincir, $u$'nun soyundan gelen bir köşeden tırmanır ve $u$'da ya da altında durur. Bu yüzden $x$'in soyundan gelen köşelerle yalnızca $x$'in bir öz atasında, $x$'te ya da $x$'in altında başlayan zincirler karşılaşır. $x$'ten ebeveynine giden ağaç ayrıtı köprü değildir, bu yüzden $x$'in bir öz atasından $x$'in soyundan gelen köşelere inen bir geri ayrıt vardır (Kısım 2). Arama önce atalara ulaştığından bu ayrıtın zinciri, $x$'te ya da altında başlayan zincirlerden önce gelir. Dolayısıyla $x$'in soyundan gelen köşelerle karşılaşan ilk zincir $x$'in bir öz atasında başlar, soyundan gelen köşeler işaretsiz bulur ve $x$ üzerinden ebeveynine tırmanır. Böylece her köşe kendi zincirleri başlamadan önce işaretlenir, her ağaç ayrıtı bir zincirdedir ve her geri ayrıt da öyledir, çünkü her geri ayrıt bir zincir başlatır.

Şimdi sonraki bir $C'$ zinciri $v$'de başlayıp $w$'ye insin ve $c$, soyundan gelen köşeler arasında $w$'nin bulunduğu $v$ çocuğu olsun. $v = r$ ise ilk zincir $c$'yi işaretlemiştir. $v \ne r$ ise $v$ bir kesim köşesi olmadığından @prop:kcon-lowpoint gereğince $\mathrm{low}(c) < \mathrm{pre}(v)$ olur. Dolayısıyla $v$'nin bir öz atasından $c$'nin soyundan gelen köşelere bir geri ayrıt iner ve yukarıdaki gibi $v$'nin üstünde başlayan bir zincir, $v$'deki zincirlerden önce $c$'yi işaretler. Her iki durumda da $C'$ tırmanışı $c$'de ya da altında durur, bu yüzden $C'$'nin iki ucu farklıdır.
:::

Petersen çizgesi için `Ears` fonksiyonu altı yollu başka bir ayrışım döndürür ve testi çıktıyı rastgele seçilmiş 500 adet 2-bağlantılı çizge üzerinde kontrol eder. $G$ 2-bağlantılı değilse ilk zincirden sonraki bir zincir bir döngüdür ya da bir ayrıt zincirlerin dışında kalır. J. M. Schmidt bunu doğrusal zamanda 2-bağlantılılık testi hâline getirdi.

::: check chk:kcon-ears
1. $K_4$'ün kulak ayrışımında kaç kulak vardır? Bir ayrışım yazın.
2. İki üçgenin bir köşeyi paylaşmasıyla oluşan çizge neden 2-bağlantılı değildir? Bu çizgenin hangi kapalı kulak ayrışımı vardır?
3. @fig:kcon-ears içindeki kulakların hangi iç köşelerinin $P_0 \cup \dots \cup P_3$ içinde derecesi 2'dir?
:::
