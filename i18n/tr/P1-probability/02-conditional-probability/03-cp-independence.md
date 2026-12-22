---
title: Bağımsızlık
source: content/P1-probability/02-conditional-probability/03-cp-independence.md
source_hash: "6e8f47ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yine kırmızı bir zar ile mavi bir zar atın. $A$, “kırmızı zar çift” olayı, $S_7$ ise “toplam 7” olayı olsun. $A$'yı bilmek $S_7$'nin şansını değiştirir mi? $S_7$ olayının altı sonucu vardır: $(1, 6), (2, 5), \dots, (6, 1)$. Bu yüzden $\mathbb{P}(S_7) = 1/6$. Bunların üçünde kırmızı zar çifttir: $(2, 5)$, $(4, 3)$ ve $(6, 1)$. Böylece $\mathbb{P}(S_7 \mid A) = (3/36)/(18/36) = 1/6$ olur. $A$'yı bilmek $S_7$'nin olasılığını olduğu gibi bırakır.

Toplam 8 ise farklı davranır. $S_8$ olayının beş sonucu vardır: $(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$. Bu yüzden $\mathbb{P}(S_8) = 5/36$. Bunların üçünde kırmızı zar çifttir, dolayısıyla $\mathbb{P}(S_8 \mid A) = (3/36)/(18/36) = 1/6$ olur ve bu değer $5/36$'dan büyüktür. Kırmızı zarın çift olması, toplamın 8 olmasını daha olası yapar.

$\mathbb{P}(S_7 \mid A) = \mathbb{P}(S_7)$ eşitliği, $\mathbb{P}(S_7 \cap A) = \mathbb{P}(S_7) \, \mathbb{P}(A)$ eşitliğiyle aynı şeydir. İkinci biçim iki olayda simetriktir ve olaylardan birinin olasılığı $0$ olduğunda da anlamlıdır. Tanım olarak bunu alırız.

::: definition def:independent-events-general (Bağımsız olaylar)
Bir olasılık uzayının $A$ ve $B$ olayları şu eşitliği sağladığında bu olaylara **bağımsız** (independent) denir:
$$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B).$$
:::

::: lean def:independent-events-general
:::

$\mathbb{P}(B) > 0$ iken $\mathbb{P}(B)$'ye bölün: $A$ ve $B$ olayları ancak ve ancak $\mathbb{P}(A \mid B) = \mathbb{P}(A)$ ise bağımsızdır. Yani zar örneğinde $A$ ile $S_7$ bağımsızdır, $A$ ile $S_8$ bağımsız değildir.

::: example ex:cp-independence-examples (Bağımsız olanlar ve olmayanlar)
1. Bir desteden bir kart çekin. “Kart papaz” ve “kart kupa” olayları bağımsızdır: $\mathbb{P}(\text{kupa papazı}) = 1/52 = \frac{4}{52} \cdot \frac{13}{52}$.
2. $\mathbb{P}(A) = 0$ ya da $\mathbb{P}(A) = 1$ olan bir $A$ olayı her $B$ olayından bağımsızdır. $\mathbb{P}(A) = 0$ ise $\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$ olur. $\mathbb{P}(A) = 1$ ise $\mathbb{P}(A^c \cap B) = 0$ olur, dolayısıyla $\mathbb{P}(A \cap B) = \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B)$ bulunur.
3. Olasılıkları pozitif olan iki ayrık $A$ ve $B$ olayı asla bağımsız değildir. Burada $\mathbb{P}(A \cap B) = 0$ olur ama $\mathbb{P}(A) \, \mathbb{P}(B) > 0$ olur. $A$'nın gerçekleştiğini biliyorsanız, $B$'nin gerçekleşmediğini de bilirsiniz.
:::

Üçüncü örneğe bir kez daha bakmaya değer, çünkü sözcükler yanıltır. Ayrık olaylar birlikte gerçekleşemez, bu yüzden her biri öbürü hakkında çok şey söyler. Bağımsız olaylar birlikte gerçekleşebilir ve biri öbürü hakkında hiçbir şey söylemez.

$A$ bize $B$ hakkında hiçbir şey söylemiyorsa, “$A$ gerçekleşmedi” bilgisi de $B$ hakkında hiçbir şey söylememelidir. Sonraki önerme bunu, bir olay ailesinin tamamı için birden ispatlar. Önce aileler için tanıma ihtiyacımız var.

## Olay aileleri {#sec:cp-families}

$A$, $B$, $C$ gibi üç olay için her ikilinin bağımsız olmasını isteyebiliriz. Birazdan göreceğimiz gibi bu, çoğu kullanım için yetmez. Bunun yerine her sonlu alt aile için çarpım kuralını isteriz.

::: definition def:mutually-independent (Karşılıklı bağımsız olaylar)
Bir $(A_i)_{i \in I}$ olay ailesi, indislerin her sonlu ve boş olmayan $J \subseteq I$ kümesi için şu eşitliği sağladığında bu aileye **karşılıklı bağımsız** (mutually independent) denir:
$$\mathbb{P}\Big(\bigcap_{j \in J} A_j\Big) = \prod_{j \in J} \mathbb{P}(A_j).$$
$I$ içindeki her $i \ne j$ için $A_i$ ve $A_j$ bağımsız olduğunda aileye **ikişerli bağımsız** (pairwise independent) denir.
:::

::: lean def:mutually-independent
:::

Üç olay için karşılıklı bağımsızlık dört eşitlik ister: üç ikilinin her biri için birer eşitlik ve $\mathbb{P}(A \cap B \cap C) = \mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C)$. Aile sonsuz olabilir, nitekim sonraki kısımdaki bir madenî paranın atışları böyledir. Tanım yine yalnızca sonlu alt ailelere bakar. Başka bir sözcük eklemeden olayların bağımsız olduğunu söylediğimizde, karşılıklı bağımsız olduklarını kastederiz.

::: proposition prop:pairwise-not-mutual (İkişerli bağımsızlık yetmez)
İkişerli bağımsız olan ama karşılıklı bağımsız olmayan üç olay vardır.
:::

::: proof
İki hilesiz madenî para atın; böylece $\mathrm{HH}, \mathrm{HT}, \mathrm{TH}, \mathrm{TT}$ dört sonucunun her birinin olasılığı $1/4$ olur ($\mathrm{H}$ tura, $\mathrm{T}$ yazı). $A$ “ilk para tura gelir”, $B$ “ikinci para tura gelir”, $C$ ise “iki para aynı gelir” olayı olsun. O zaman $A = \{\mathrm{HH}, \mathrm{HT}\}$, $B = \{\mathrm{HH}, \mathrm{TH}\}$ ve $C = \{\mathrm{HH}, \mathrm{TT}\}$ olur ve her birinin olasılığı $1/2$'dir. Bunlardan herhangi ikisi tek bir sonuçta, $\mathrm{HH}$ sonucunda kesişir. Bu yüzden şu eşitlikler geçerlidir:
$$\mathbb{P}(A \cap B) = \mathbb{P}(A \cap C) = \mathbb{P}(B \cap C) = \frac{1}{4} = \frac{1}{2} \cdot \frac{1}{2},$$
yani üç ikili bağımsızdır. Ama $A \cap B \cap C = \{\mathrm{HH}\}$ de olur, dolayısıyla $\mathbb{P}(A \cap B \cap C) = 1/4$ iken $\mathbb{P}(A) \, \mathbb{P}(B) \, \mathbb{P}(C) = 1/8$ olur.
:::

::: lean prop:pairwise-not-mutual
:::

@fig:cp-pairwise-independent dört sonucu ve üç olayı gösteriyor. Olaylardan biri öbürü hakkında bir şey söylemez, ama ikisi birlikte üçüncüyü belirler: iki para da tura ise aynıdırlar. Yani iki olay üçüncü hakkında tam bilgi verir ve aile karşılıklı bağımsız değildir.

::: figure fig:cp-pairwise-independent {fig=p1-pairwise-independent width=1}
İki paranın dört sonucu üzerinde @prop:pairwise-not-mutual içindeki üç olay. (a) $A$: ilk para tura. (b) $B$: ikinci para tura. (c) $C$: paralar aynı. Olaylardan herhangi ikisi tek bir sonucu, $\mathrm{HH}$ sonucunu paylaşır, bu yüzden her ikili bağımsızdır. Üçü de yalnızca $\mathrm{HH}$ sonucunu paylaşır ve $1/4 \ne 1/8$.
:::

Bazı olayları tümleyenleriyle değiştirdiğimizde karşılıklı bağımsızlık korunur. Bunu @sec:cp-borel-cantelli kısmında kullanırız.

::: proposition prop:cp-independent-complements (Bağımsız olayların tümleyenleri)
$(A_i)_{i \in I}$ karşılıklı bağımsız bir aile olsun. Her $i$ için $E_i$, $A_i$ ya da $A_i^c$ olsun. O zaman $(E_i)_{i \in I}$ karşılıklı bağımsızdır.
:::

::: proof
Olayları teker teker değiştirmek yeterlidir. Bir olayı tümleyeniyle değiştirdiğimizde aile bağımsız kalıyorsa, bu tür herhangi sonlu sayıda adımdan sonra da bağımsız kalır. Tanım yalnızca sonlu alt ailelere bakar.

O hâlde $k \in I$ olsun ve $J \subseteq I$ sonlu olsun. $k \notin J$ ise $J$ için eşitlikte hiçbir şey değişmez. $k \in J$ ise $C = \bigcap_{j \in J, j \ne k} A_j$ alın; bu, $J$ içindeki öbür olayların kesişimidir ($J = \{k\}$ iken $C = \Omega$). $C$ kümesi, $C \cap A_k$ ile $C \cap A_k^c$ kümelerinin ayrık birleşimidir, bu yüzden şu eşitlik sağlanır:
$$\mathbb{P}(C \cap A_k^c) = \mathbb{P}(C) - \mathbb{P}(C \cap A_k) = \prod_{j \ne k} \mathbb{P}(A_j) - \mathbb{P}(A_k) \prod_{j \ne k} \mathbb{P}(A_j) = \mathbb{P}(A_k^c) \prod_{j \ne k} \mathbb{P}(A_j),$$
burada çarpımlar $j \in J$ üzerinden alınır ve eski ailenin bağımsızlığını iki kez kullandık. Bu, $A_k$ yerine $A_k^c$ konarak $J$ için yazılan çarpım kuralıdır.
:::

::: lean prop:cp-independent-complements
:::

::: example ex:cp-reliability (Seri ve paralel)
Bir makinenin üç parçası vardır ve her parça, öbürlerinden bağımsız olarak $0.9$ olasılıkla çalışır. Makine üç parçanın hepsine ihtiyaç duyuyorsa (parçalar seridir), $0.9^3 = 0.729$ olasılıkla çalışır. Yalnızca birine ihtiyaç duyuyorsa (parçalar paraleldir), yalnızca üçü de bozulduğunda bozulur. @prop:cp-independent-complements gereğince bozulmalar bağımsızdır, bu yüzden makine $0.1^3 = 0.001$ olasılıkla bozulur ve $0.999$ olasılıkla çalışır.
:::

::: pitfall
Bağımsızlık, yalnızca kümelerin değil, olasılık ölçüsünün bir özelliğidir ve onu kümelerin resminde göremezsiniz. Ayrık olaylar bağımsız olayların örneği değil, tersidir. Çarpım kuralını sayılarla kontrol edin. Üç ya da daha fazla olay için kuralı her alt aile için kontrol edin: ikililer için üç doğru eşitlik dördüncüsünü vermez.
:::

::: check chk:cp-independence
1. $A$ ve $B$ olaylarının $\mathbb{P}(A) = 0.4$, $\mathbb{P}(B) = 0.5$ ve $\mathbb{P}(A \cup B) = 0.7$ olsun. Bağımsız mıdırlar?
2. Bir $A$ olayının ancak ve ancak $\mathbb{P}(A)$ değeri $0$ ya da $1$ ise kendisinden bağımsız olduğunu gösterin.
3. @prop:pairwise-not-mutual içinde $A$, $B \cap C$ ikilisi bağımsız mıdır?
:::
