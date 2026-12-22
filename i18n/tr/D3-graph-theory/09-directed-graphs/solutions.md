---
title: Çözümler
source: content/D3-graph-theory/09-directed-graphs/solutions.md
source_hash: "207c9141"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dig-basics
1. 1 köşesi ilk, 4 köşesi son sırada olmalıdır, bu yüzden sıralar $1, 2, 3, 4$ ve $1, 3, 2, 4$'tür.
2. @eq:dig-degree-sum içindeki sol taraf her $X$ kümesi için 0'dır, bu yüzden $a^{+}(X) = a^{-}(X)$ olur.
3. Herhangi bir köşeden başlayın ve ondan çıkan yaylar boyunca olabildiğince ilerleyin. Çizgede yönlü döngü olmadığı için hiçbir köşe tekrarlanmaz, bu yüzden yürüyüş en çok $n$ adım sonra bir kuyuda durur. Topolojik sıranın son köşesi de bir kuyudur.
:::

::: answer chk:dig-strong
1. Bileşenler $\{1, 2, 3\}$, $\{4, 5\}$ ve $\{6\}$'dır. Yoğunlaştırma, $34$ ve $56$ yaylarından gelen $\{1, 2, 3\} \to \{4, 5\} \to \{6\}$ yoludur.
2. $D$ güçlü bağlantılıysa, $X$ içindeki bir köşeden $X$ dışındaki bir köşeye giden yol, $X$'ten çıkan bir yay kullanır. Tersine, $R$ kümesi $v$'nin ulaştığı köşelerin kümesi olsun. $R$'den çıkan yay yoktur, bu yüzden $R = V$. Bu her $v$ için geçerlidir, dolayısıyla $D$ güçlü bağlantılıdır.
3. $K_4$ ve $K_{2,3}$ bağlantılıdır ve köprüleri yoktur, bu yüzden @thm:dig-robbins gereğince güçlü yönlendirmeleri vardır. $P_4$'ün her ayrıtı bir köprüdür, bu yüzden $P_4$'ün güçlü yönlendirmesi yoktur.
:::

::: answer chk:dig-tournaments
1. $2^3 = 8$ turnuva vardır. Bunlardan ikisi yönlü döngüdür, diğer 6'sı geçişlidir; $1, 2, 3$'ün her sırası için bir tane.
2. İkili ekleme önce 3'ü test eder. $v$ köşesi 3'e yenilir, bu yüzden 4'ü test eder ve $v$ 4'ü yener. Böylece $1 \to 2 \to 3 \to v \to 4$ elde edilir. İspat $v \to 1$ olduğunu görür ve $v$'yi öne koyar: $v \to 1 \to 2 \to 3 \to 4$.
3. Hayır. Bir köşe diğerini yener ve kaybeden köşe kazanana ulaşamaz.
:::

::: answer chk:dig-kings-scores
1. $(0, 2, 2, 2)$ dizisinin kısmi toplamları $0, 2, 4, 6 \ge 0, 1, 3, 6$'dır, bu yüzden bir puan dizisidir. $(0, 0, 3, 3)$ için en küçük iki puanın toplamı $0 < 1$'dir, bu yüzden değildir.
2. Yalnızca 1 bir kraldır, çünkü başka hiçbir köşe 1'e hiç ulaşamaz.
3. $\binom{5}{3} - 5 \binom{2}{2} = 10 - 5 = 5$.
:::

::: answer chk:dig-gallai-roy
1. $v_1 \dots v_5$ döngüsünü $1, 2, 1, 2, 3$ ile boyayın ve her ayrıtı küçük renkten büyük renge doğru yönlendirin. Bir yolda renk yükselir, bu yüzden $\ell(D) \le 2$ olur ve $v_3 \to v_4 \to v_5$ yolunun iki yayı vardır. $\ell(D) = 1$ olsaydı @thm:dig-gallai-roy gereğince $\chi(C_5) \le 2$ olurdu, bu ise yanlıştır.
2. $P(C_4, -1) = (-2)^4 + (-2) = 14$, bu yüzden $C_4$'ün 14 döngüsüz yönlendirmesi vardır. Gerçekten de 16 yönlendirmeden yalnızca 2'si yönlü döngüdür.
3. Hiçbir yolun iki yayı yoktur, çünkü orta köşesi ne kaynak ne de kuyu olurdu. Bu yüzden $\ell(D) \le 1$, $\chi(G) \le 2$ ve $G$ iki parçalıdır.
:::

::: answer chk:dig-de-bruijn
1. Her konumdan başlayıp sonu dolanarak okunan sekiz kelime $000$, $001$, $010$, $101$, $011$, $111$, $110$ ve $100$'dür. Bunlar uzunluğu 3 olan bütün ikili kelimelerdir.
2. $3^1 = 3$ köşesi ve $3^2 = 9$ yayı vardır; üçü ilmektir.
3. Evet. 1 köşesinin giriş ve çıkış derecesi 2'dir, diğerlerinin 1 ve 1'dir ve altta yatan çizge bağlantılıdır. Bir Euler devresi $1 \to 2 \to 3 \to 1 \to 4 \to 1$'dir.
:::

::: answer chk:dig-kernels
1. @eq:dig-kernel-rule ile sondan başlayarak karar verin: 5 içeride, 4 dışarıda, 3 içeride, 2 dışarıda, 1 içeride. Çekirdek $\{1, 3, 5\}$'tir.
2. Bir yarı çekirdek bağımsızdır, bu yüzden en çok bir köşesi vardır ve boş küme işe yaramaz. $\{1\}$ kümesi işe yarar: $3 \to 1$ ve $2 \to 3 \to 1$. Simetriden, üç köşenin her biri bir yarı çekirdek verir, bu yüzden tek değildir.
3. @chk:dig-basics içindeki gibi çizgenin bir kuyusu vardır ve her kuyu çekirdeğin içindedir.
:::

## Alıştırmalar

::: solution exr:dig-topological-count
$D$'nin $v_1 \to \dots \to v_n$ Hamilton yolu varsa, her topolojik sıra $v_i$'yi $v_{i+1}$'den önce koyar, bu yüzden sıra $v_1, \dots, v_n$'dir. Tersine, tek topolojik sıra $v_1, \dots, v_n$ olsun. Bir $i$ için $v_i v_{i+1}$ yay değilse, $v_i$ ile $v_{i+1}$'in yerini değiştirin. $v_{i+1}$'den $v_i$'ye yay gitmediği için yeni liste yine bir topolojik sıradır, bu ise yanlıştır. Demek ki bütün $v_i v_{i+1}$ yayları vardır ve bir Hamilton yolu oluştururlar.
:::

::: solution exr:dig-strong-components
Bileşenler $\{1, 2\}$, $\{3, 4, 5\}$ ve $\{6, 7, 8\}$'dir; döngüleri $1 \to 2 \to 1$, $3 \to 4 \to 5 \to 3$ ve $6 \to 7 \to 8 \to 6$'dır. Yoğunlaştırma, $23$ ve $46$ yaylarından gelen $\{1, 2\} \to \{3, 4, 5\} \to \{6, 7, 8\}$ yoludur. Köşeler $0, \dots, 7$ diye yeniden adlandırılınca `Strong`, $\{6, 7, 8\}$ kuyu bileşenine 0 numarasını, kaynak bileşene 2 numarasını verir.
:::

::: solution exr:dig-scores
@eq:dig-landau koşulunu sağlayan dokuz dizi $(0, 1, 2, 3, 4)$, $(0, 1, 3, 3, 3)$, $(0, 2, 2, 2, 4)$, $(0, 2, 2, 3, 3)$, $(1, 1, 1, 3, 4)$, $(1, 1, 2, 2, 4)$, $(1, 1, 2, 3, 3)$, $(1, 2, 2, 2, 3)$ ve $(2, 2, 2, 2, 2)$'dir. @exr:dig-strong-scores gereğince güçlü olanlar, sondan önceki kısmi toplamları $0, 1, 3, 6$'nın üstünde kalanlardır: $(1, 1, 2, 3, 3)$, $(1, 2, 2, 2, 3)$ ve $(2, 2, 2, 2, 2)$.
:::

::: solution exr:dig-transitive-triangle
@prop:dig-transitive gereğince geçişli bir turnuvanın hiç yönlü döngüsü yoktur. Tersine, $T$ geçişli olmasın. O zaman bazı $u, v, w$ için $u \to v$ ve $v \to w$ vardır ama $u \to w$ yoktur. $u$ ile $w$ farklı köşelerdir, çünkü $uv$ ve $vu$ yayları birlikte bulunamaz. Bu yüzden $w \to u$ vardır ve $u \to v \to w \to u$ uzunluğu 3 olan bir yönlü döngüdür.
:::

::: solution exr:dig-count-n4
Geçişli turnuvalar $(0, 1, 2, 3)$ verir; $4! = 24$ sıranın her biri için bir tane. $(1, 1, 1, 3)$ için diğerlerinin hepsini yenen köşeyi ve geri kalanlar üzerindeki 2 yönlü döngüden birini seçin: $4 \cdot 2 = 8$. $(0, 2, 2, 2)$ için diğerlerinin hepsine kaybeden köşeyi aynı biçimde seçin: 8. Kalan $64 - 40 = 24$ turnuvanın puan dizisi $(1, 1, 2, 2)$'dir, çünkü başka puan dizisi yoktur.
:::

::: solution exr:dig-unique-path
@prop:dig-transitive gereğince turnuva, $i < j$ için $v_i \to v_j$ olacak biçimde bir $v_1, \dots, v_n$ sırasından gelir. Her yay bu sıra boyunca ileri gider, bu yüzden bir yönlü yol köşelerini artan sırayla ziyaret eder. Bütün köşelerden geçen yol o zaman $v_1 \to v_2 \to \dots \to v_n$'dir ve bu bir yoldur. Demek ki tek bir tane vardır. @exr:dig-topological-count aynı sonucu verir, çünkü döngüsüz bir çizgenin Hamilton yolu bir topolojik sıradır.
:::

::: solution exr:dig-de-bruijn-3-2
Köşeler $0, 1, 2$ harfleridir ve her $a$ ile $b$ için $a \to b$ bir yaydır; $a = b$ olduğunda ilmektir. 0'dan başlayan bir Euler devresi şudur:
$$ 0 \to 0 \to 1 \to 0 \to 2 \to 1 \to 1 \to 2 \to 2 \to 0 , $$
ve son harfleri $0\,1\,0\,2\,1\,1\,2\,2\,0$ dizisini verir. Sonu dolanarak okunan dokuz kelimesi $01, 10, 02, 21, 11, 12, 22, 20, 00$'dır. `DeBruijn(3, 2)` bu diziyi döndürür.
:::

::: solution exr:dig-three-kings
Önce ipucunu ispatlayalım. $I$, $u$'yu yenen köşelerin kümesi olsun ve $I$ boş olmasın. $w$, @thm:dig-landau-king gereğince $I$ üzerindeki alt turnuvanın bir kralı olsun. O zaman $w$, $I$ içinde en çok iki adımda $I$'nın her köşesine ulaşır. $u$'yu yener ve $u$'nun yendiği her köşeye $w \to u \to x$ yoluyla ulaşır. Bu yüzden $w$, $T$'nin bir kralıdır.

Şimdi $v$, $T$'nin bir kralı olsun. Bir köşe $v$'yi yener, bu yüzden ipucu $v$'yi yenen bir $w$ kralı verir. Bir köşe $w$'yi yener, bu yüzden ipucu $w$'yi yenen bir $x$ kralı verir. O zaman $x \ne w$ ve $w$, $v$'yi yendiği için $x \ne v$. Demek ki $v$, $w$ ve $x$ üç kraldır.
:::

::: solution exr:dig-robbins-dfs
Her ağaç ayrıtı $r$'den uzağa bakar, bu yüzden $r$ her köşeye ulaşır. @prop:conn-dfs-ancestor gereğince ağaçta olmayan her ayrıt bir köşeyi atalarından birine bağlar, bu yüzden ataya doğru yönelir. $v \ne r$ olsun, $p$ onun ebeveyni olsun ve $S$, $v$'nin soyundan gelen köşelerin kümesi olsun; $v$, $S$ içindedir. $vp$ ayrıtı bir köprü değildir, bu yüzden başka bir ayrıt $S$'yi $S$ dışındaki bir köşeye bağlar. $S$'den çıkan tek ağaç ayrıtı $vp$'dir, bu yüzden bu ayrıt, $v$'nin soyundan gelen bir $x$ köşesini $v$'nin bir öz atası olan $y$'ye bağlar. O zaman $v$ ağaç yayları boyunca $x$'e, sonra $y$'ye ulaşır. Böylece her köşe köke daha yakın bir köşeye ulaşır ve derinlik üzerinden tümevarımla her köşe $r$'ye ulaşır. Demek ki yönlendirme güçlüdür.
:::

::: solution exr:dig-camion-direct
Güçlü bağlantılı bir turnuvada diğerlerinin hepsini yenen köşe yoktur, çünkü başka hiçbir köşe ona ulaşamazdı. Bu yüzden $T$ geçişli değildir ve @prop:dig-transitive gereğince yönlü bir döngüsü vardır. $C = v_0 \to v_1 \to \dots \to v_{k-1} \to v_0$ en uzun yönlü döngülerden biri olsun ve $k < n$ olduğunu varsayalım. Bir turnuvada her yönlü döngünün en az 3 köşesi vardır, bu yüzden $k \ge 3$. $C$ dışındaki bir $x$ köşesi $C$'nin bir köşesini yenip bir başkasına kaybediyorsa, bir $i$ için $v_i \to x \to v_{i+1}$ olur ve $x$'i $C$'ye ekleyebiliriz. Aksi hâlde $A$, $C$'nin hepsini yenen dış köşeler, $B$ ise hepsine kaybeden dış köşeler olsun. @thm:dig-moon ispatındaki gibi $A$ ve $B$ boş değildir ve bir $b \in B$, bir $a \in A$'yı yener. O zaman $v_0 \to b \to a \to v_2 \to \dots \to v_{k-1} \to v_0$ uzunluğu $k + 1$ olan bir döngüdür. İki durum da $C$ seçimiyle çelişir, bu yüzden $k = n$.
:::

::: solution exr:dig-strong-scores
$T$ güçlü olmasın. @thm:dig-moon sonrasındaki tartışmada görüldüğü gibi güçlü bileşenler $k \ge 2$ olmak üzere $T_1, \dots, T_k$ biçiminde bir sırada dizilir. $T_k$'nin $m < n$ köşesi olsun. Köşeleri yalnızca $T_k$ içinde kazanır, bu yüzden puanları en çok $m - 1$'dir ve toplamları $\binom{m}{2}$'dir. Diğer her köşe $T_k$'nin hepsini yener, bu yüzden puanı en az $m$'dir. Böylece en küçük $m$ puan $T_k$'ye aittir ve $s_1 + \dots + s_m = \binom{m}{2}$.

Tersine, bir $k < n$ için $s_1 + \dots + s_k = \binom{k}{2}$ olsun ve $X$, puanları bunlar olan $k$ köşe olsun. Bu köşeler kendi aralarında $\binom{k}{2}$ oyun kazanır, bu yüzden diğer köşelere karşı hiç oyun kazanmaz. $X$'ten çıkan yay yoktur, bu yüzden $T$ güçlü değildir.
:::

::: solution exr:dig-richardson-strong
$W_1$ ve $W_2$, $r$'den $v$'ye giden, uzunluklarının pariteleri farklı olan iki yürüyüş olsun ve $P$, $v$'den $r$'ye bir yürüyüş olsun. O zaman $W_1 P$ ve $W_2 P$ kapalı yürüyüşlerdir ve birinin uzunluğu tek sayıdır. Uzunluğu tek sayı olan bir kapalı yürüyüş, uzunluğu tek sayı olan bir yönlü döngü içerir: içinde bir köşe tekrarlanıyorsa, yürüyüş iki daha kısa kapalı yürüyüşe ayrılır ve bunlardan birinin uzunluğu tek sayıdır. Bu, varsayımla çelişir.

Demek ki her $v$ köşesinin $r$'den $v$'ye giden her yürüyüşün paritesi olan bir $p(v)$ paritesi vardır ve her $vw$ yayı için $p(w) \ne p(v)$. $K$, $p(v) = 0$ olan köşelerin kümesi olsun; bunlar $r$'den çift uzaklıktaki köşelerdir. Hiçbir yayın iki ucu da $K$'de değildir, bu yüzden $K$ bağımsızdır. $D$'nin tek bir köşesi varsa $K = \{r\}$ olur. Aksi hâlde $D$ güçlü olduğu için her $v \notin K$ köşesinden çıkan bir $vw$ yayı vardır ve $p(w) = 0$, yani $w \in K$. Demek ki $K$ bir çekirdektir.
:::

::: solution exr:dig-insertion-count
Algoritmayı sabitleyin ve onu $n$ köşe üzerindeki $n!$ geçişli turnuvada çalıştırın. Soruları ve cevapları bir ikili ağaç oluşturur ve her girdi bir yaprağa varır. Geçişli bir turnuvada tek Hamilton yolu, @exr:dig-unique-path gereğince turnuvanın sırasıdır. Farklı sıralar farklı yollar verir, bu yüzden $n!$ girdi $n!$ farklı yaprakta biter. Derinliği $d$ olan bir ikili ağacın en çok $2^d$ yaprağı vardır, bu yüzden $2^d \ge n!$ ve $d \ge \log_2 n!$. $\log_2 n! = n \log_2 n - O(n)$ olduğundan ikili ekleme, düşük mertebeli terimler farkıyla en iyisidir.
:::

::: solution exr:dig-robbins-paper
Robbins, bir kentin bütün sokaklarının, her yerden başka her yere hâlâ gidilebilecek biçimde tek yönlü yapılabilmesinin ne zaman mümkün olduğunu sorar. Cevabı @thm:dig-robbins teoremidir: ancak ve ancak hiçbir sokak köprü değilse. İspatı, buradaki kulaklarla ispat gibi, çizgenin güçlü yönlendirilmiş bir parçasını iki ucu bu parçada olan yollar ekleyerek büyütür.
:::

::: solution exr:dig-landau-paper
Landau, tavukların gagalama sırası gibi bir hayvan topluluğunun üyeleri arasındaki baskınlık bağıntılarını inceledi ve hangi galibiyet sayısı listelerinin ortaya çıkabileceğini sordu. Landau'nun puan teoremi için verdiği ispat buradakinden daha uzundur. Sonradan birçok kısa ispat geldi ve Hall teoremiyle ispat bunlardan biridir. Bu ispat soruyu oyunların galibiyetlerle eşlenmesine dönüştürür.
:::

::: solution exr:dig-semi-kernel-paper
Chvátal ve Lovász, $S$ dışındaki her köşeye $S$'den uzunluğu en çok 2 olan bir yolla ulaşılabilen bir bağımsız $S$ kümesi bulur. Bu, bütün yayları ters çevrilmiş çizgeye uygulanınca @thm:dig-semi-kernel olur. Tümevarımları bir köşeyi ve ondan çıkan yayların başlarını çıkarır; bu, yayları ters çevrilmiş hâliyle bizim ispatımızdır.
:::
