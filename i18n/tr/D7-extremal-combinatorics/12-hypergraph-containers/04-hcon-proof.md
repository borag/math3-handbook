---
title: Kapsayıcı lemmasının ispatı
source: content/D7-extremal-combinatorics/12-hypergraph-containers/04-hcon-proof.md
source_hash: "97282cb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üçlülerle bir adım

Bir örnekle başlıyoruz. Örneğin hiperçizgesi $x + y = z$ denklemine aittir.

::: example ex:hcon-link (Üçlülerden ikililere)
$V = [7]$ olsun ve $\mathcal{H}$'nin ayrıtları, $x < y$ ve $x + y \le 7$ olmak üzere dokuz $\{x, y, x + y\}$ üçlüsü olsun:
$$ 123, \ 134, \ 145, \ 156, \ 167, \ 235, \ 246, \ 257, \ 347 . $$
1 sayısı bunların beşinde bulunur ve diğer her sayı en çok dördünde bulunur. $I$ bir bağımsız küme olsun. Şunu soruyoruz: $1 \in I$ midir?

Cevap “hayır” ise 1'i dışlarız ve diğer üçlülere bakarız.

Cevap “evet” ise $I$, 2 ile 3'ün ikisini birden içermez, çünkü $123$ bir ayrıttır. Aynı şekilde $34$, $45$, $56$ ya da $67$ ikililerini de içermez. Demek ki $I$, bu beş ayrıtlı çizgede bir bağımsız kümedir. Bu çizge bir yoldur (@fig:hcon-link). Üçlüler üzerine olan soru, ikililer üzerine bir soruya dönüşmüştür ve bu türden bir adım daha, dışlanan tek tek elemanlara götürür.
:::

::: figure fig:hcon-link {fig=d7-hcon-link width=1}
$[7]$ içindeki $\{x, y, x + y\}$ üçlüleri için üçlülerden ikililere bir adım. Solda: 1'i içeren beş üçlü, üçgen olarak çizilmiş. Sağda: $1 \in I$ ise $I$, $2, 3, \dots, 7$ yolunda komşu olan iki köşe içermez.
:::

Bir “evet” cevabı genel olarak az sayıda ikili verir. Bu yüzden ispatın bir adımı, $b$ tane “evet” cevabı olana kadar birçok soru sorar ve bunlardan gelen bütün ikilileri toplar. Bir tehlike vardır. İkililer yoğunlaşmış olabilir: bir $u$ köşesi bunların birçoğunda bulunabilir. O zaman sonraki adım $u$'yu dışlar ve bunun dışında pek az şey dışlar. Bu yüzden yeni hiperçizgedeki dereceleri gözetmeliyiz. Bir $T$ kümesinin oradaki derecesi büyük olduğunda, $T$'yi içeren başka ayrıt yapmayız.

## Bir tur

$\mathcal{H}$, $V$, $N$, $b$ ve $r$, @lem:hcon-container içindeki gibi olsun. $b > N$ ise $b$'nin yerine $N$ koyarız. O zaman @eq:hcon-condition hâlâ sağlanır, çünkü @eq:hcon-delta-falls gereğince $\Delta_\ell(\mathcal{H}) \le \Delta_1(\mathcal{H}) \le e(\mathcal{H})/r$ olur. Parmak izi için $(k-1)b$ sınırı küçülür. Bu yüzden bundan sonra $b \le N$ olsun. $V$'nin bir sıralamasını sabit tutuyoruz.

İspat sırasında aynı ikili iki farklı üçlüden gelebilir. Onu iki kez saymalıyız, yoksa ayrıtların sayımı yanlış olur. $1 \le i \le k$ için bir *$i$-aile*, $V$'nin $i$ elemanlı alt kümelerinden oluşan ve bir kümenin birkaç kez geçebildiği sonlu bir listedir. Listenin uzunluğu için $e(\mathcal{G})$, listenin $T$'yi içeren üyelerinin sayısı için $d_{\mathcal{G}}(T)$ yazarız. Demek ki üç kez geçen bir üye üç kez sayılır. $\Delta_\ell(\mathcal{G})$'yi önceki gibi tanımlarız. $\mathcal{H}$ hiperçizgesi bir $k$-ailedir. Bir küme, $\mathcal{G}$'nin hiçbir üyesini içermiyorsa $\mathcal{G}$'de bağımsızdır.

İspat, $\mathcal{G}_i$ bir $i$-aile olmak üzere $\mathcal{G}_k = \mathcal{H}, \mathcal{G}_{k-1}, \dots, \mathcal{G}_1$ ailelerini yapar. Bunların dereceleri için sınırlar şunlardır:
$$ D_\ell^{(i)} = 2^{k-i} \Big( \frac bN \Big)^{k - i + \ell - 1} \frac{e(\mathcal{H})}{r} \qquad (1 \le \ell \le i \le k) . $$ {#eq:hcon-degree-bounds}
$i = k$ için bunlar @eq:hcon-condition içindeki sınırlardır. Tanımdan hemen iki bağıntı çıkar:
$$ D_{\ell+1}^{(i)} = \tfrac12 D_\ell^{(i-1)} , \qquad D_\ell^{(i)} = \frac{N}{2b}\, D_\ell^{(i-1)} \qquad (1 \le \ell \le i - 1) . $$ {#eq:hcon-bounds-relations}

::: algorithm alg:hcon-round (Kapsayıcı lemmasının bir turu)
Girdi: $1 \le i \le k$ olan bir $i$ sayısı, bir $\mathcal{G}$ $i$-ailesi ve bir $I \subseteq V$ kümesi.

1. $\mathcal{A} = \mathcal{G}$, boş bir $(i-1)$-aile $\mathcal{G}^*$ ve $S_i = W_i = \emptyset$ ile başlayın.
2. $\mathcal{A}$'nın üyesi yoksa durun. $i \ge 2$ ve $\lvert S_i \rvert = b$ ise durun. Çıktı $S_i$, $W_i$ ve $\mathcal{G}^*$'dır.
3. $v$, $\mathcal{A}$'da derecesi en büyük olan bir köşe olsun. Böyle birkaç köşe varsa $V$'nin sıralamasında ilk olanı alın.
4. $v \in I$ ise $v$'yi $S_i$'ye koyun ve $\mathcal{A}$'nın $v \in E$ olan her $E$ üyesi için $E \setminus \{v\}$ kümesini $\mathcal{G}^*$'a ekleyin. $v \notin I$ ise $v$'yi $W_i$'ye koyun.
5. $\mathcal{A}$'dan $v$'yi içeren bütün üyeleri silin. Sonra $\mathcal{A}$'dan *dolu* bir küme içeren bütün üyeleri silin. $1 \le \lvert T \rvert \le i - 1$ olan bir $T$ kümesi, $d_{\mathcal{G}^*}(T) > \frac12 D_{\lvert T \rvert}^{(i-1)}$ ise doludur. Adım 2'ye gidin.
:::

Adım 3'te $\mathcal{A}$ ailesinin bir üyesi vardır, bu yüzden $v$'nin derecesi pozitiftir. Adım 5'ten sonra $\mathcal{A}$'daki derecesi sıfırdır. Demek ki bir turda hiçbir köşe iki kez sorulmaz ve tur sona erer. $W_i$ kümesi, turun dışladığı köşelerin kümesidir.

::: lemma lem:hcon-round (Bir tur ne yapar)
$1 \le i \le k$ olsun, $\mathcal{G}$, $1 \le \ell \le i$ için $\Delta_\ell(\mathcal{G}) \le D_\ell^{(i)}$ olan bir $i$-aile olsun ve $I$, $\mathcal{G}$'de bağımsız olsun. $S_i$, $W_i$ ve $\mathcal{G}^*$, @alg:hcon-round çıktısı olsun.

1. $I$, $\mathcal{G}^*$'da bağımsızdır. $i = 1$ ise $S_1 = \emptyset$ olur ve $\mathcal{G}^*$'ın üyesi yoktur.
2. $i \ge 2$ ise $1 \le \ell \le i - 1$ için $\Delta_\ell(\mathcal{G}^*) \le D_\ell^{(i-1)}$ olur.
3. $i \ge 2$ ise şu sağlanır:
$$ e(\mathcal{G}) \le 2^i\, \frac Nb\, e(\mathcal{G}^*) + \lvert W_i \rvert \, D_1^{(i)} . $$ {#eq:hcon-edge-count}
$i = 1$ ise $e(\mathcal{G}) \le \lvert W_1 \rvert \, D_1^{(1)}$ olur.
:::

::: proof
*Madde 1.* $\mathcal{G}^*$'ın bir üyesi, $v \in I$ ve $E$, $\mathcal{G}$'de olmak üzere $E \setminus \{v\}$ biçimindedir. Bu üye $I$'nın bir alt kümesi olsaydı $E \subseteq I$ olurdu ve bu mümkün değildir. $i = 1$ ise ve $v$ sorulursa $\{v\}$, $\mathcal{G}$'nin bir üyesidir, dolayısıyla $v \notin I$ olur. Bu nedenle “evet” cevabı yoktur.

*Madde 2.* $1 \le \lvert T \rvert = \ell \le i - 1$ olsun. $d_{\mathcal{G}^*}(T)$ nasıl büyür? Adım 4'ün bir kullanımında $T$'yi içeren yeni üyeler, $T \subseteq E \setminus \{v\}$ olan $E \setminus \{v\}$ kümeleridir. Demek ki $E$, $\ell + 1$ elemanlı $T \cup \{v\}$ kümesini içerir. Böyle en çok $\Delta_{\ell+1}(\mathcal{G}) \le D_{\ell+1}^{(i)} = \frac12 D_\ell^{(i-1)}$ üye vardır. $T$ dolu hâle geldiğinde adım 5, $\mathcal{A}$'nın $T$'yi içeren bütün üyelerini siler. Bundan sonra $\mathcal{G}^*$'ın hiçbir yeni üyesi $T$'yi içermez. Demek ki son büyümeden önce $T$'nin derecesi en çok $\frac12 D_\ell^{(i-1)}$ idi ve sonunda en çok $D_\ell^{(i-1)}$ olur.

*Madde 3.* $i \ge 2$ olsun. $\mathcal{G}$'nin $E$ üyelerini başlarına gelene göre ayırıyoruz.

*(a)* $E$, adım 3'teki $v$ köşesini içerdiği için silinir ve $v \in I$ olur. Böyle her $E$, $\mathcal{G}^*$'ın bir üyesini verir. Demek ki bunlardan $e(\mathcal{G}^*)$ tane vardır.

*(b)* $E$, $v$'yi içerdiği için silinir ve $v \notin I$ olur. Bunlardan en çok $\lvert W_i \rvert \, \Delta_1(\mathcal{G}) \le \lvert W_i \rvert \, D_1^{(i)}$ tane vardır.

*(c)* $E$, dolu bir küme içerdiği için silinir. $M_\ell$, sonunda dolu olan $\ell$ elemanlı kümelerin sayısı olsun. Dolu bir küme dolu kalır, çünkü $\mathcal{G}^*$'daki dereceler azalmaz. $\mathcal{G}^*$'ın her üyesinin $\ell$ elemanlı $\binom{i-1}{\ell}$ alt kümesi vardır, dolayısıyla şu sağlanır:
$$ M_\ell \cdot \tfrac12 D_\ell^{(i-1)} \le \sum_{\lvert T \rvert = \ell} d_{\mathcal{G}^*}(T) = \binom{i-1}{\ell} e(\mathcal{G}^*) . $$
$\ell$ elemanlı dolu bir $T$ kümesi, $\mathcal{G}$'nin en çok $D_\ell^{(i)} = \frac{N}{2b} D_\ell^{(i-1)}$ üyesinde bulunur. Demek ki silinen üyelerin sayısı en çok şudur:
$$ \sum_{\ell=1}^{i-1} M_\ell\, D_\ell^{(i)} \le \sum_{\ell=1}^{i-1} \binom{i-1}{\ell} \frac Nb \, e(\mathcal{G}^*) = (2^{i-1} - 1) \frac Nb \, e(\mathcal{G}^*) . $$

*(d)* $E$ sonunda hâlâ $\mathcal{A}$'dadır. Bu son aile $\mathcal{A}'$ olsun. Boş değilse $b$ tane “evet” cevabı olmuştur. Her seferinde $v$ köşesi, o andaki $\mathcal{A}$ ailesinde en büyük dereceye sahipti ve $\mathcal{A}$ yalnızca küçülür. Demek ki bu $b$ köşenin her biri $\mathcal{G}^*$'ın en az $\Delta_1(\mathcal{A}')$ üyesini vermiştir ve $e(\mathcal{G}^*) \ge b\, \Delta_1(\mathcal{A}')$ olur. $\mathcal{A}'$'daki derecelerin toplamı $i\, e(\mathcal{A}') \le N \Delta_1(\mathcal{A}')$ olur. Buradan şu çıkar:
$$ e(\mathcal{A}') \le \frac{N}{i\, b} \, e(\mathcal{G}^*) . $$

Dört sayıyı toplarız ve (a)'da $1 \le N/b$ eşitsizliğini kullanırız. $\frac Nb e(\mathcal{G}^*)$'ın çarpanı en çok $1 + (2^{i-1} - 1) + \frac1i \le 2^i$ olur. Bu, @eq:hcon-edge-count eşitsizliğidir.

Şimdi $i = 1$ olsun. Adım 5'te $T$ kümeleri yoktur, “evet” cevapları da yoktur ve tur boş bir $\mathcal{A}$ ailesiyle sona erer. Demek ki yalnızca (b) ortaya çıkar.
:::

@eq:hcon-edge-count eşitsizliği ispatın kalbidir. Bir turun iki yoldan biriyle başarılı olduğunu söyler. Ya $\mathcal{G}^*$'ın birçok üyesi vardır, en az $\frac bN e(\mathcal{G})$'nin sabit bir kısmı kadar. Ya da tur birçok köşeyi dışlar.

## Bütün çalışma

$I$ kümesi için bütün algoritma şöyledir. $\mathcal{G}_k = \mathcal{H}$ ile başlayın. $i = k, k-1, \dots, 1$ için $\mathcal{G}_i$ ve $I$ ile bir tur yapın. $\lvert W_i \rvert \ge \delta r$ ise çalışma bu turdan sonra sona erer. Değilse $\mathcal{G}_{i-1}$, turun $\mathcal{G}^*$ ailesi olsun ve devam edin. Çalışmanın bütün turları üzerinden, $S(I)$, $S_i$ kümelerinin birleşimi ve $W(I)$, $W_i$ kümelerinin birleşimi olsun.

::: proof {of=lem:hcon-container}
$I$, $\mathcal{H}$'nin bir bağımsız kümesi olsun. Yukarıda açıklandığı gibi $b \le N$ olur. @lem:hcon-round içindeki madde 1 ve 2 ile tümevarım gereğince $I$ kümesi, çalışmanın her $\mathcal{G}_i$ ailesinde bağımsızdır ve bütün $\ell$ için $\Delta_\ell(\mathcal{G}_i) \le D_\ell^{(i)}$ olur. Demek ki lemma her tur için geçerlidir.

*Çalışma birçok köşeyi dışlar.* Çalışmanın $\lvert W_i \rvert \ge \delta r$ olan bir turdan sonra sona erdiğini iddia ediyoruz. $\alpha_k = 1$ ve $i = k, \dots, 2$ için $\alpha_{i-1} = 2^{-(i+1)} \alpha_i$ koyalım. Şunu gösteriyoruz: $i$ turu gerçekleşirse
$$ e(\mathcal{G}_i) \ge \alpha_i \Big( \frac bN \Big)^{k-i} e(\mathcal{H}) . $$ {#eq:hcon-many-edges}
Bu, $i = k$ için doğrudur. Bir $i$ için doğru olduğunu varsayalım. $i \ge 2$ ise @eq:hcon-edge-count gereğince sağ taraftaki iki terimden en az biri en az $\frac12 e(\mathcal{G}_i)$ olur.

Bu terim birincisiyse yeni ailenin üye sayısı şunu sağlar:
$$ e(\mathcal{G}^*) \ge 2^{-(i+1)}\, \frac bN \, e(\mathcal{G}_i) \ge \alpha_{i-1} \Big( \frac bN \Big)^{k - i + 1} e(\mathcal{H}) $$
Demek ki sonraki bir tur varsa @eq:hcon-many-edges, $i - 1$ için geçerlidir.

Bu terim ikincisiyse ya da $i = 1$ ise $\lvert W_i \rvert \ge \frac12 e(\mathcal{G}_i)/D_1^{(i)}$ olur. @eq:hcon-many-edges eşitsizliğini ve $D_1^{(i)} = 2^{k-i} (b/N)^{k-i} e(\mathcal{H})/r$ eşitliğini yerine koyarız. $b/N$'nin kuvvetleri sadeleşir ve şu çıkar:
$$ \lvert W_i \rvert \ge \alpha_i\, 2^{-(k-i+1)}\, r . $$
Şimdi $c = \sum_{j=i+1}^{k} (j+1)$ olmak üzere $\alpha_i = 2^{-c}$ olur. Demek ki sağ taraf, $c' = c + k - i + 1$ olmak üzere $2^{-c'} r$'dir ve $c'$ en büyük değerini $i = 1$ için alır. Orada
$$ c' = \sum_{j=2}^{k} (j+1) + k = \frac{k^2 + 5k - 4}{2} \le k(k+1) , $$
çünkü $2k(k+1) - (k^2 + 5k - 4) = k^2 - 3k + 4 > 0$ olur. Demek ki $\lvert W_i \rvert \ge \delta r$ olur ve çalışma burada sona erer. $i = 1$ turunda her zaman bu durum ortaya çıkar. Bu, iddiayı ispatlar.

*Özellik 1.* $S_i$ kümelerine yalnızca $I$'nın elemanları konur. $k, \dots, 2$ turlarının her biri bunlardan en çok $b$ tanesini koyar, tur 1 ise hiç koymaz. Demek ki $\lvert S(I) \rvert \le (k-1) b$ olur.

*Parmak izi çalışmayı belirler.* $v$, $I$ için yapılan çalışmanın bir turunda sorulan bir köşe olsun. $v \in I$ ise $v \in S(I)$ olur. $v \notin I$ ise $v \notin S(I)$ olur. Şimdi $J$, $\mathcal{H}$'nin şu özelliğe sahip herhangi bir bağımsız kümesi olsun:
$$ v \in J \iff v \in S(I) \quad \text{çalışmada sorulan her köşe } v \text{ için; çalışmanın kümesi: } I . $$ {#eq:hcon-same-answers}
$I$ ve $J$ için yapılan çalışmaları karşılaştırıyoruz. Aynı aileyle başlarlar. $\mathcal{A}$ ve $\mathcal{G}^*$ aileleri ile $S_i$ ve $W_i$ kümeleri aynı olduğu sürece adım 3 her iki çalışmada aynı köşeyi alır ve @eq:hcon-same-answers gereğince cevaplar aynıdır. Demek ki adımdan sonra da bütün kümeler ve aileler aynıdır. Bir turun sonu ve çalışmanın sonu için olan kurallar yalnızca bu kümeleri kullanır. Bu nedenle iki çalışma eşittir. Özel olarak $S(J) = S(I)$ ve $W(J) = W(I)$ olur.

*$f$ fonksiyonu.* $I$ ve $J$, $S(I) = S(J)$ olan bağımsız kümeler olsun. $I$ için yapılan çalışmada sorulan bir $v$ köşesinin $J$ için yapılan çalışmada sorulması gerekmez, bu yüzden çalışmaları bir kez daha karşılaştırıyoruz. Çalışmalar aynı gittiği sürece sonraki $v$ köşesi aynıdır. Her iki çalışmada da sorulur, dolayısıyla ancak ve ancak $v \in S(I) = S(J)$ ise $v \in I$ olur ve bu da ancak ve ancak $v \in J$ ise geçerlidir. Demek ki çalışmalar eşittir ve $W(I) = W(J)$ olur. Bu nedenle
$$ f(S(I)) = V \setminus W(I) $$
iyi bir tanımdır. Parmak izi olmayan bir $S$ kümesi için $f(S) = V$ koyarız.

*Özellik 2.* $W(I)$ kümesi yalnızca $I$'nın dışındaki köşeleri içerir. Demek ki $S(I) \subseteq I \subseteq f(S(I))$ olur. İddia gereğince $\lvert W(I) \rvert \ge \delta r$ olur.

*Özellik 3.* $S(I) \subseteq I' \subseteq I$ olsun ve $v$, $I$ için yapılan çalışmada sorulsun. $v \in S(I)$ ise $v \in I'$ olur. $v \notin S(I)$ ise $v \notin I$, dolayısıyla $v \notin I'$ olur. Demek ki @eq:hcon-same-answers, $J = I'$ ile geçerlidir ve $S(I') = S(I)$ olur.
:::

Bu bölümün programında da bu algoritma vardır. Program onu $k = 2$ ve $k = 3$ için en çok 8 köşeli rastgele hiperçizgeler üzerinde, her $b$ ve mümkün olan en büyük $r$ için ve her bağımsız küme için çalıştırır. @lem:hcon-round ve @lem:hcon-container içindeki bütün iddialar bu 527 durumda geçerlidir.

::: remark rem:hcon-order
Bir köşe birkaç turda sorulabilir. Bunun zararı yoktur, çünkü cevapları aynıdır. $f(S)$'nin dışındaki bir köşe sorulmuştur ve $I$'da değildir. Ama $f(S)$'deki bir köşe de sorulabilir: bunlar $S$'nin elemanlarıdır. $f(S)$'nin diğer bütün elemanları çalışmada hiç sorulmamıştır.
:::

::: check chk:hcon-proof
1. @ex:hcon-link içinde 1 için cevap “hayır” olsun. Hangi üçlüler kalır ve sonra hangi köşe sorulur?
2. Dolu kümeler kuralı ispatın hangi adımında kullanılır ve bu kural olmadan ne yanlış gider?
3. $k = 2$ için kaç tur vardır ve ikincisi ne yapar?
:::
