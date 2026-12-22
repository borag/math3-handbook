---
title: Alıştırmalar
source: content/F3-set-theory/10-cumulative-hierarchy/exercises.md
source_hash: "64d9bbbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cum-list-stages {level=1}
$V_2$ ve $V_3$ kümelerinin elemanlarını listeleyin ve her birinin Ackermann kodunu yazın. $V_3$ kümesinin elemanlarını ağaç olarak çizin.
:::

::: exercise exr:cum-small-ranks {level=1}
Her kümenin rankını bulun.

1. $\{\{\{\emptyset\}\}\}$.
2. $\{\emptyset, \{\emptyset, \{\emptyset\}\}\}$.
3. $\{5, \{3\}\}$; burada $3$ ve $5$ von Neumann sayılarıdır.
4. $\{\omega\}$ ve $\omega + 1$.
5. $\omega \times \omega$.
:::

::: exercise exr:cum-v4-size {level=1}
$V_4$ kümesinin kaç elemanı vardır? Bunlardan kaçının rankı tam olarak $3$'tür? $V_5$ kümesinin kaç elemanının tam olarak iki elemanı vardır?
:::

::: exercise exr:cum-stage-transitive {level=2}
Bir $x$ kümesinin ancak ve ancak $\mathcal{P}(x)$ geçişkense geçişken olduğunu ispatlayın. Bunu kullanarak @prop:cum-stage-transitive önermesinin madde 1'i için ikinci bir ispat verin.
:::

::: exercise exr:cum-rank-powerset {level=2}
$\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$, $\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$ ve $\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$ olduğunu ispatlayın. $\operatorname{rank}(\bigcup x) = \operatorname{rank}(x)$ olan bir $x$ kümesi verin.
:::

::: exercise exr:cum-subset-rank {level=2}
Ancak ve ancak $\operatorname{rank}(x) \le \alpha$ ise $x \subseteq V_\alpha$ olduğunu ispatlayın. Buradan, $x \subseteq y$ ise $\operatorname{rank}(x) \le \operatorname{rank}(y)$ olduğunu ve $\operatorname{rank}(V_\alpha) = \alpha$ olduğunu çıkarın.
:::

::: exercise exr:cum-v-omega-countable {level=2}
$V_\omega$ kümesinin seçim aksiyomunu hiç kullanmadan sayılabilir olduğunu ispatlayın. Sonra her $\alpha$ ordinali için $|V_{\omega + \alpha}| = \beth_\alpha$ olduğunu ispatlayın. Seçim aksiyomuna hangi adımda ihtiyacınız olur?
:::

::: exercise exr:cum-compute-sizes {level=2 compute=true}
$n \le 5$ için $|V_n|$ değerini hesaplamak üzere @alg:cum-stage algoritmasını kullanın. Her $n \le 5$ için $V_n$ kümesinin elemanlarını rankına göre sayın ve sonucu $|V_{r+1}| - |V_r|$ ile karşılaştırın.
:::

::: exercise exr:cum-compute-rank {level=2 compute=true}
$0$'dan $20$'ye kadar olan kodlara sahip kümelerin ve $1000$, $65535$ ile $2^{40}$ kodlarının ranklarını hesaplamak için @alg:cum-rank algoritmasını kullanın. Hangi $c$ kodları için $\operatorname{rank}(c)$ değeri $c$'nin bit uzunluğuna eşittir?
:::

::: exercise exr:cum-compute-closure {level=2 compute=true}
$x = 4, 16, 100, 1000$ kodları için $\operatorname{TC}(x)$ değerini hesaplamak üzere @alg:cum-transitive-closure algoritmasını kullanın. $64$'ün altındaki hangi kodlar geçişkendir? Bunları $0, 1, 2, 3, 4$ von Neumann doğal sayılarının kodlarıyla karşılaştırın.
:::

::: exercise exr:cum-foundation-converse {level=3}
Temel aksiyomu olmadan ZF içinde çalışın ve $\mathrm{WF} = \bigcup_\alpha V_\alpha$ olsun. Temel aksiyomunun ancak ve ancak her küme $\mathrm{WF}$ içindeyse geçerli olduğunu ispatlayın. Bir yön @thm:cum-foundation-hierarchy teoremidir; öbür yön için, $\mathrm{WF}$ elemanlarından oluşan her boş olmayan kümenin en küçük ranklı bir elemanı olduğunu gösterin.
:::

::: exercise exr:cum-omega-one {level=3}
$V_{\omega_1}$ kümesinin değiştirme aksiyomunun bir modeli olmadığını ispatlayın. $\omega$ üzerinde onu iyi sıralayan bağıntıları kullanın: her biri $V_{\omega + 2}$ kümesinin bir elemanıdır ve sıra tipi sayılabilir bir ordinaldir.
:::

::: exercise exr:cum-inaccessible-model {level=3}
$\kappa$ bir erişilemez kardinal olsun.

1. $V_\kappa$ içinde kuvvet kümesi aksiyomunun ve değiştirme şemasının ispatlarını yazın ve $\kappa$'nın her özelliğinin nerede kullanıldığını söyleyin.
2. $\kappa$, $V_\kappa$ kümesinin ZFC modeli olduğu bir sayılamaz kardinal olsun. $\kappa$'nın güçlü limit kardinal olduğunu ispatlayın.
:::

::: exercise exr:cum-reflection-one {level=3}
$\psi(x, y)$ bütün niceleyicileri sınırlı olan bir formül olsun ve $\varphi(x) = \exists y\, \psi(x, y)$ olsun. @thm:cum-reflection teoremini yalnızca $\varphi$ için, kapanma argümanıyla ama formüller üzerinde tümevarım kullanmadan ispatlayın. Sonra $\varphi$ için kapanma özelliğine sahip $\alpha$ limit ordinallerinin kapalı bir sınıf oluşturduğunu gösterin: bu tür ordinallerin bir limiti de bu özelliğe sahiptir.
:::

::: exercise exr:cum-zermelo-paper {level=4 source=zermelo1930}
Zermelo'nun 1930 tarihli makalesi kümülatif hiyerarşiyi bir ur-eleman kümesi, yani küme olmayan nesneler üzerinde kurar ve başlığında “sınır sayıları” (Grenzzahlen) anılır. Makaleyi okuyun ve sınır sayılarının @def:cum-inaccessible tanımındaki erişilemez kardinallerle ve @thm:cum-inaccessible-model teoremiyle nasıl ilişkili olduğunu açıklayın.
:::

::: exercise exr:cum-levy-paper {level=4 source=levy1960}
Lévy'nin 1960 tarihli makalesi yansıma ilkelerini ve güçlü sonsuzluk aksiyom şemalarını inceler. Makaledeki ilkelerden birini yazın ve onu @thm:cum-reflection teoremiyle karşılaştırın: ikisinden hangisi ZF'nin bir teoremidir, hangisi yeni bir aksiyomdur?
:::
