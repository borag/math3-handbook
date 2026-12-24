---
title: Az sayıda silme
source: content/D7-extremal-combinatorics/01-turan-stability/04-tstb-furedi.md
source_hash: "8f5a9a33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, $K_{r+1}$ içermeyen ve $t_r(n) - t$ ayrıtı olan bir çizge olsun. @sec:tstb-majorization kısmındaki inşayı uygularız. $G$'nin $V_i$ parçalarının içinde kalan ayrıtlarını silersek geriye kalan çizge $r$-parçalıdır. Bu ayrıtların sayısı kaçtır? @fig:tstb-furedi bunları 10 köşeli bir çizge ve iki parça için gösteriyor. Füredi 2015'te, @eq:tstb-greedy eşitsizliğine ikinci bir bakışın bu soruyu yanıtladığını fark etti [@furedi2015].

::: figure fig:tstb-furedi {fig=d7-tstb-furedi width=0.8}
Beşgenin, parçalarının büyüklüğü 2 olan şişirilmesi ve inşanın bulduğu iki parça. Burada $x_1$'in derecesi 4'tür, bu yüzden $\lvert V_1 \rvert = 6$ ve $\lvert V_2 \rvert = 4$ olur. Dört kalın ayrıt $V_1$'in içindedir ve $V_2$'nin içinde hiçbir ayrıt yoktur. Parçalar arasındaki 16 ince ayrıt iki parçalı bir çizge oluşturur.
:::

::: theorem thm:tstb-furedi (Silmeler üzerine Füredi teoremi)
$r \ge 1$ ve $t \ge 0$ doğal sayılar olsun. $G$ de $n$ köşeli, $K_{r+1}$ içermeyen ve $t_r(n) - t$ ayrıtı olan bir çizge olsun. O zaman en çok $t$ ayrıt silindikten sonra $G$ $r$-parçalı olur.
:::

::: proof
Plan: @eq:tstb-greedy eşitsizliğini önce bir parçanın bütün köşeleri üzerinden, sonra bütün parçalar üzerinden toplarız. Sol tarafta parçaların içindeki ayrıtlar iki kez, diğer bütün ayrıtlar bir kez sayılır.

@eq:tstb-parts ile verilen $V_1, \dots, V_k$ parçalarını ve $U_0 \supseteq U_1 \supseteq \dots \supseteq U_k = \emptyset$ kümelerini alalım; burada $k \le r$'dir. $e(V_i)$, $G$'nin $V_i$ içindeki ayrıtlarının sayısı, $e(V_i, U_i)$ de $V_i$ ile $U_i$ arasındaki ayrıtların sayısı olsun. $U_{i-1} = V_i \cup U_i$ olduğundan, $\lvert N(v) \cap U_{i-1} \rvert$ sayılarının $v \in V_i$ üzerinden toplamı $2 e(V_i) + e(V_i, U_i)$ olur. Böylece @eq:tstb-greedy şunu verir:
$$ 2 e(V_i) + e(V_i, U_i) \le \lvert V_i \rvert \, \lvert U_i \rvert . $$ {#eq:tstb-part-sum}
Şimdi bunu $i = 1, \dots, k$ için toplayalım. $G$'nin bir ayrıtı ya bir $V_i$ parçasının içindedir ya da $V_i$'yi daha sonraki bir parçaya bağlar; bu sonraki parça $U_i$'nin bir alt kümesidir. Bu yüzden $\sum_i (e(V_i) + e(V_i, U_i)) = e(G)$ olur. Sağ tarafta $\sum_i \lvert V_i \rvert \, \lvert U_i \rvert = e(H)$ vardır; bu, parçaları $V_i$ olan tam çok parçalı $H$ çizgesinin ayrıt sayısıdır. Şunu elde ederiz:
$$ e(G) + \sum_i e(V_i) \le e(H) \le t_r(n) , $$ {#eq:tstb-inner}
burada son adım @prop:tur-edge-count önermesidir. Demek ki parçaların içinde en çok $t_r(n) - e(G) = t$ ayrıt vardır. Bunları sileriz.
:::

$t = 0$ için teorem, $G$'nin $t_r(n)$ ayrıtlı ve $r$-parçalı olduğunu, dolayısıyla $G = T_r(n)$ olduğunu söyler. $t < 0$ için, Turán teoremi gereğince böyle bir çizge yoktur.

::: example ex:tstb-furedi-pentagon (Beşgenin şişirilmesi)
$G$, beşgenin parçalarının büyüklüğü 2 olan şişirilmesi olsun; yani $n = 10$, $r = 2$ ve $e(G) = 20 = t_2(10) - 5$. Teorem 5 silmenin yeterli olduğunu söyler. İnşa $\lvert V_1 \rvert = 6$ ve $\lvert V_2 \rvert = 4$ verir ve @eq:tstb-inner burada $20 + 4 \le 24 \le 25$ olur. İnşa, parçaların içinde 4 ayrıt bulur. @ex:tstb-pentagon gereğince bu, gerekli silmelerin kesin sayısıdır.
:::

Teorem her $n$ için geçerlidir ve içinde bilinmeyen bir sabit yoktur. Peki $t$ sınırı doğru büyüklükte midir? @sec:tstb-opening kısmındaki örneklerle karşılaştıralım. $\frac{n^2}{5}$ ayrıtı olan ve $5 \mid n$ koşulunu sağlayan üçgensiz bir çizge, çift $n$ için $t = \frac{n^2}{4} - \frac{n^2}{5} = \frac{n^2}{20}$ sınırını verir. Beşgenin şişirilmesi $\frac{n^2}{25}$ silme gerektirir. Demek ki bu ayrıt sayısı için sınır, gerçek değerin en çok $\frac{5}{4}$ katıdır. Maksimumun yakınında sınır daha zayıftır: küçük $t$ için $t$'den çok daha az silme yeterlidir. $0 \le t \le \lfloor n/2 \rfloor - 2$ aralığında ve $r = 2$ için, sonraki kısmın gösterdiği gibi, hiçbir silme gerekmez.

::: check chk:tstb-furedi
1. 12 köşeli bir çizge $K_4$ içermiyor ve 45 ayrıtı var. Kaç silme onu kesinlikle 3-parçalı yapar?
2. İspat, $G$'nin $K_{r+1}$ içermediğini nerede kullanır?
3. $G$, $n$ köşeli, üçgen içermeyen ve en büyük derecesi $\Delta$ olan bir çizge olsun. Onu iki parçalı yapmak için $\Delta(n - \Delta) - e(G)$ silmenin yeterli olduğunu gösterin.
:::
