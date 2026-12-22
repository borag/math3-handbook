---
title: σ-cebirler ve Kolmogorov aksiyomları
source: content/P1-probability/01-probability-spaces/03-ps-axioms.md
source_hash: "05539d4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ olayının, yani “dart sol yarıya düşer” olayının olasılığını bildiğimizi varsayalım. O zaman “sol yarıya düşmez” olayının, yani tümleyeni $A^c$'nin olasılığını da isteriz. “İlk tura $n$'inci atışta gelir” olaylarının olasılıklarını her $n$ için biliyorsak, bunların birleşiminin, yani “bir atışta tura gelir” olayının olasılığını da isteriz. Bu yüzden olaylar ailesi her olayın tümleyenini ve her olay dizisinin birleşimini içermelidir. Tanım şudur.

::: definition def:sigma-algebra (σ-cebir)
$\Omega$ bir küme olsun. $\Omega$'nın alt kümelerinden oluşan bir $\mathcal{F}$ ailesi, aşağıdaki koşulları sağlıyorsa $\Omega$ üzerinde bir **σ-cebir** (σ-algebra) olur:

1. $\Omega \in \mathcal{F}$;
2. $A \in \mathcal{F}$ ise $A^c \in \mathcal{F}$;
3. $A_1, A_2, A_3, \ldots \in \mathcal{F}$ ise $\bigcup_{n=1}^{\infty} A_n \in \mathcal{F}$.

O zaman $(\Omega, \mathcal{F})$ ikilisine **ölçülebilir uzay** (measurable space) denir.
:::

::: lean def:sigma-algebra
:::

σ (sigma) harfi, birleşim için eski bir sözcük olan “toplam” (sum) sözcüğünü simgeler ve 3. kuralın sayılabilir çoklukta küme hakkında olduğunu hatırlatır. Bir σ-cebir, ihtiyaç duyduğumuz diğer işlemler altında da kapalıdır. Sonraki önerme bunu gösterir.

::: proposition prop:ps-sigma-closed (Bir σ-cebir neleri içerir)
$\mathcal{F}$, $\Omega$ üzerinde bir σ-cebir olsun ve $A, B, A_1, A_2, \ldots \in \mathcal{F}$ olsun. O zaman

1. $\varnothing \in \mathcal{F}$;
2. $A \cup B \in \mathcal{F}$ ve her $n$ için $A_1 \cup \cdots \cup A_n \in \mathcal{F}$;
3. $\bigcap_{n=1}^{\infty} A_n \in \mathcal{F}$ ve $A \cap B \in \mathcal{F}$;
4. $A \setminus B \in \mathcal{F}$.
:::

::: proof
1. $\varnothing = \Omega^c$ ve 1. kurala göre $\Omega \in \mathcal{F}$ olduğundan, 2. kurala göre $\varnothing \in \mathcal{F}$ olur.
2. $A_1 = A$, $A_2 = B$ ve $k \ge 3$ için $A_k = \varnothing$ alın. Bu kümelerin hepsi $\mathcal{F}$ içindedir ve birleşimleri $A \cup B$ olduğundan 3. kurala göre $A \cup B \in \mathcal{F}$ olur. $n$ küme için aynı biçimde $k > n$ iken $A_k = \varnothing$ alın.
3. Ailelere ilişkin De Morgan kurallarına göre (@prop:sets-de-morgan-families), $\bigcap_n A_n = \left(\bigcup_n A_n^c\right)^c$ olur. Her $A_n^c$ 2. kurala göre $\mathcal{F}$ içindedir, bunların birleşimi 3. kurala göre, birleşimin tümleyeni de 2. kurala göre $\mathcal{F}$ içindedir. İki küme için $A, B, \Omega, \Omega, \ldots$ dizisini kullanın.
4. $A \setminus B = A \cap B^c$ ve bu küme, 2. kurala ve 3. maddeye göre $\mathcal{F}$ içindedir.
:::

::: lean prop:ps-sigma-closed
:::

Demek ki bir σ-cebirin içinde tümleyenleri, sonlu ve sayılabilir birleşimleri, sonlu ve sayılabilir kesişimleri ve farkları istediğimiz kadar alabiliriz ve aileden hiçbir zaman çıkmayız.

::: example ex:ps-sigma-examples (σ-cebirler)
1. $\{\varnothing, \Omega\}$ ailesi bir σ-cebirdir ve $\Omega$ üzerindeki en küçük σ-cebirdir. Yalnızca “bir şey olur” bilgisini taşır.
2. Bütün alt kümelerin ailesi olan [[power-set]] $\mathcal{P}(\Omega)$ bir σ-cebirdir ve $\Omega$ üzerindeki en büyük σ-cebirdir.
3. Her $A \subseteq \Omega$ için $\{\varnothing, A, A^c, \Omega\}$ ailesi bir σ-cebirdir. Bir üyenin tümleyeni bir üyedir ve üyelerin her birleşimi bu dört kümeden biridir.
4. $\Omega = \mathbb{N}$ üzerinde, $A$ ya da $A^c$ sonlu olan $A$ kümelerinin ailesi tümleyen ve sonlu birleşim altında kapalıdır. Bu bir σ-cebir değildir: her $\{2n\}$ kümesini içerir ama bu kümelerin birleşimi olan $\{0, 2, 4, \ldots\}$ kümesini içermez, çünkü bu küme de tümleyeni de sonsuzdur.
:::

Küçük bir kümede σ-cebir olmayan bir aile: $\Omega = \{1, 2, 3\}$ üzerinde $\{\varnothing, \{1\}, \{2\}, \Omega\}$ ailesi bir σ-cebir değildir. $\{1\}$'in tümleyeni olan $\{2, 3\}$ eksiktir. Eksik tümleyenleri ve birleşimleri eklersek $\{\varnothing, \{1\}, \{2\}, \{3\}, \{1, 2\}, \{1, 3\}, \{2, 3\}, \Omega\}$ elde ederiz. Bu, $\mathcal{P}(\Omega)$'nın tamamıdır.

## Bir ailenin ürettiği σ-cebir

Son örnek bir yöntem gösterir. Olay olmasını istediğimiz bazı kümelerle başlarız ve kuralların zorunlu kıldığı bütün kümeleri ekleriz. Sonuç, verilen kümeleri içeren en küçük σ-cebirdir.

::: proposition prop:ps-generated (Üretilen σ-cebir)
$\mathcal{C}$, $\Omega$'nın alt kümelerinden oluşan bir aile olsun. $\mathcal{C}$'yi içeren, $\Omega$ üzerindeki bütün σ-cebirlerin kesişimi bir σ-cebirdir. Bunu $\sigma(\mathcal{C})$ ile gösteririz ve buna $\mathcal{C}$'nin ürettiği σ-cebir deriz. $\sigma(\mathcal{C})$, $\mathcal{C}$'yi içerir ve $\mathcal{C}$'yi içeren her σ-cebirin içinde yer alır.
:::

::: proof
$\mathcal{C}$'yi içeren en az bir σ-cebir vardır, yani $\mathcal{P}(\Omega)$. Dolayısıyla kesişim, boş olmayan bir ailenin üzerinden alınır. Kesişime $\mathcal{G}$ diyelim: bir küme, $\mathcal{C} \subseteq \mathcal{F}$ olan her $\sigma$-cebir $\mathcal{F}$ içindeyse $\mathcal{G}$ içindedir. Böyle her $\mathcal{F}$, $\Omega$'yı içerir, bu yüzden $\Omega \in \mathcal{G}$ olur. $A \in \mathcal{G}$ ise $A$, böyle her $\mathcal{F}$ içindedir, dolayısıyla $A^c$ de hepsinin içindedir ve $A^c \in \mathcal{G}$ olur. Sayılabilir birleşimler de aynı biçimde çalışır. Yani $\mathcal{G}$ bir σ-cebirdir. Böyle her $\mathcal{F}$, $\mathcal{C}$'yi içerir, bu yüzden $\mathcal{G}$ de $\mathcal{C}$'yi içerir. Kesişimin tanımına göre, böyle her $\mathcal{F}$ için $\mathcal{G} \subseteq \mathcal{F}$ olur.
:::

::: lean prop:ps-generated
:::

::: example ex:ps-generated-two (İki olayın σ-cebiri)
$A$ ve $B$, $\Omega$'nın genel konumda iki alt kümesi olsun. Bunlar $\Omega$'yı dört parçaya, yani $A \cap B$, $A \cap B^c$, $A^c \cap B$ ve $A^c \cap B^c$ atomlarına ayırır; bunu @fig:ps-sigma-algebra (a) gösterir. @prop:ps-sigma-closed gereğince her atom $\sigma(\{A, B\})$ içindedir. Atomların her birleşimi de onun içindedir. Atomların her seçimi için bir tane olmak üzere böyle $2^4 = 16$ birleşim vardır ve (b) paneli hepsini gösterir. Bu 16 küme tümleyen ve birleşim altında kapalıdır: atomların bir birleşiminin tümleyeni, öteki atomların birleşimidir. Yani $\sigma(\{A, B\})$'nin tam 16 üyesi vardır. @exr:ps-generated-partition, $k$ atomu aynı biçimde ele alır.
:::

::: figure fig:ps-sigma-algebra {fig=p1-sigma-algebra width=1.0}
İki olayın ürettiği σ-cebir. (a) $A$ (sol) ve $B$ (sağ) olayları $\Omega$'yı dört atoma ayırır. (b) $\sigma(\{A, B\})$'nin 16 üyesi: her biri, boyalı gösterilen atomların bir birleşimidir. İlki $\varnothing$, sonuncusu $\Omega$'dır.
:::

$\mathbb{R}$ üzerinde en çok kullanılan σ-cebir aralıklar tarafından üretilir. Bu, Borel kümelerinin σ-cebiridir, $\mathcal{B}(\mathbb{R})$. $[a, b]$ aralığında ise $[a, b]$'nin alt aralıkları tarafından üretilir. Her aralığı, her açık kümeyi, her kapalı kümeyi ve her sayılabilir kümeyi ve bu kitapta karşılaşacağınız bütün kümeleri içerir. @sec:ps-vitali, bunun bütün alt kümeleri içermediğini gösterir.

## Olaylar ve olasılık

::: definition def:event-general (Olay)
$(\Omega, \mathcal{F})$ bir ölçülebilir uzay olsun. $\mathcal{F}$'nin her üyesine bir **olay** (event) denir.
:::

::: lean def:event-general
:::

Yani olay, $\Omega$'nın keyfî bir alt kümesi değildir. Modelin ölçebildiği bir alt kümedir. Sonlu bir modelde $\mathcal{F} = \mathcal{P}(\Omega)$ alırız ve ayrık matematik dersindeki gibi her alt küme bir olaydır.

::: definition def:probability-space (Olasılık uzayı)
$(\Omega, \mathcal{F})$ bir ölçülebilir uzay olsun. $(\Omega, \mathcal{F})$ üzerinde bir **olasılık ölçüsü** (probability measure), aşağıdaki koşulları sağlayan bir $\mathbb{P} : \mathcal{F} \to [0, 1]$ fonksiyonudur:

1. $\mathbb{P}(\Omega) = 1$;
2. (sayılabilir toplamsallık) $A_1, A_2, A_3, \ldots \in \mathcal{F}$ ikişerli ayrıksa
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) = \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$

O zaman $(\Omega, \mathcal{F}, \mathbb{P})$ üçlüsüne **olasılık uzayı** (probability space) denir.
:::

::: lean def:probability-space
:::

İkişerli ayrık, her $i \ne j$ için $A_i \cap A_j = \varnothing$ demektir. $\mathbb{P}$'nin değerleri $[0, 1]$ içinde olduğundan sağdaki [[series]] negatif olmayan terimlerden oluşur. Aşağıda göreceğimiz gibi kısmi toplamları 1 ile sınırlıdır, bu yüzden @prop:ser-nonneg-bounded gereğince yakınsar. Toplamı kümelerin sırasına bağlı değildir (@prop:ser-rearrange-absolute). Bu, birleşimin sıraya bağlı olmamasıyla uyumludur.

Bunlar 1933 tarihli Kolmogorov aksiyomlarıdır [@kolmogorov1933]. Olasılığın ne “olduğu” hakkında hiçbir şey söylemezler: çok sayıda denemedeki bir sıklık, bir inanç derecesi ya da deneyin bir simetrisi olabilir. Yalnızca kuralları belirlerler. Her yorum bunlara uymalıdır ve bu kitabın bütün teoremleri onlardan çıkar.

::: proposition prop:ps-finite-additivity (Boş küme ve sonlu toplamsallık)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı olsun. O zaman $\mathbb{P}(\varnothing) = 0$ olur. $A_1, \ldots, A_n \in \mathcal{F}$ ikişerli ayrıksa $\mathbb{P}(A_1 \cup \cdots \cup A_n) = \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$ olur.
:::

::: proof
$c = \mathbb{P}(\varnothing)$ olsun. $\varnothing, \varnothing, \varnothing, \ldots$ kümeleri ikişerli ayrıktır, çünkü $\varnothing \cap \varnothing = \varnothing$, ve birleşimleri $\varnothing$'dir. Sayılabilir toplamsallık $c = c + c + c + \cdots$ verir. Sağ tarafın $nc$ kısmi toplamları $c$'ye yakınsar. Bunlar yalnızca $c = 0$ iken yakınsar, bu yüzden $\mathbb{P}(\varnothing) = 0$ olur.

Sonlu sayıda küme için $k > n$ iken $A_k = \varnothing$ alın. $A_1, A_2, \ldots$ dizisi ikişerli ayrıktır ve birleşimi $A_1 \cup \cdots \cup A_n$'dir. Sayılabilir toplamsallık $\mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n) + 0 + 0 + \cdots$ toplamını verir. Bu da sonlu toplamdır.
:::

::: lean prop:ps-finite-additivity
:::

Şimdi ayrık matematik dersindeki sonlu modelin yeni çerçeveye uyduğunu kontrol edebiliriz.

::: proposition prop:finite-space-is-probability-space (Sonlu uzaylar olasılık uzaylarıdır)
$\Omega$ sonlu bir küme olsun ve $p : \Omega \to [0, \infty)$, $\sum_{\omega \in \Omega} p(\omega) = 1$ olan ağırlıklar olsun. $A \subseteq \Omega$ için $\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$ alın. O zaman $(\Omega, \mathcal{P}(\Omega), \mathbb{P})$ bir olasılık uzayıdır.
:::

::: proof
@ex:ps-sigma-examples gereğince $\mathcal{P}(\Omega)$ bir σ-cebirdir. Ağırlıklar negatif olmadığından her $A$ için $0 \le \mathbb{P}(A) \le \sum_{\omega \in \Omega} p(\omega) = 1$ olur. Ayrıca $\mathbb{P}(\Omega) = 1$'dir.

Sayılabilir toplamsallık için $A_1, A_2, \ldots$, birleşimi $A$ olan ikişerli ayrık alt kümeler olsun. $\Omega$ sonlu ve kümeler ayrık olduğundan, bunlardan yalnızca sonlu sayıda tanesi boş değildir. Bunlar $A_1, \ldots, A_m$ arasında olsun. O zaman $A = A_1 \cup \cdots \cup A_m$ olur ve $A$'nın her sonucu tek bir $A_k$ içindedir. Böylece $A$ üzerindeki toplam parçalanır:
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) = \sum_{k=1}^{m} \sum_{\omega \in A_k} p(\omega) = \sum_{k=1}^{m} \mathbb{P}(A_k) . $$
$k > m$ olan terimler $\mathbb{P}(\varnothing) = 0$'dır, bu yüzden sayılabilir toplam aynı sonlu toplamdır.
:::

::: lean prop:finite-space-is-probability-space
:::

::: example ex:ps-two-dice-space (Olasılık uzayı olarak iki zar)
İki zar için $\Omega = \{1, \ldots, 6\}^2$, $\mathcal{F} = \mathcal{P}(\Omega)$ ($2^{36}$ üyesi vardır) ve her $\omega$ için $p(\omega) = \frac{1}{36}$'dır. @prop:finite-space-is-probability-space gereğince bu bir olasılık uzayıdır. Yalnızca toplamın 7 olup olmadığıyla ilgileniyorsak $\mathbb{P}(A) = \frac16$ ve $\mathbb{P}(A^c) = \frac56$ olan $\{\varnothing, A, A^c, \Omega\}$ σ-cebirini de kullanabiliriz. Bu, aynı $\Omega$ üzerinde daha küçük bir olasılık uzayıdır: “kırmızı zar 6 mı?” sorusunu yanıtlayamaz, çünkü $B$ onun olaylarından biri değildir.
:::

::: pitfall pit:ps-finite-additivity-not-enough (İki küme yetmez)
$\mathbb{P}(\Omega) = 1$ olan ve ayrık $A$ ile $B$ için $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$ sağlayan bir fonksiyon her zaman bir olasılık ölçüsü değildir. $\mathbb{N}$ üzerinde @ex:ps-sigma-examples (4) ailesiyle, $A$ sonluyken $\mathbb{P}(A) = 0$, $A^c$ sonluyken $\mathbb{P}(A) = 1$ alın. Bu fonksiyon sonlu toplamsaldır. Ama $\mathbb{N}$, ayrık $\{n\}$ kümelerinin birleşimidir, bu yüzden sayılabilir toplamsallık $1 = 0 + 0 + \cdots = 0$ verirdi. Sayılabilir çoklukta küme için kural, gerçek bir ek koşuldur.
:::

::: check chk:ps-axioms
1. $\Omega = \{1, 2, 3, 4\}$ üzerinde $\{1\}$ ve $\{2\}$'yi içeren en küçük σ-cebiri bulun. Kaç üyesi vardır?
2. $\mathbb{N}$'nin sonlu alt kümelerinin ailesi, $\mathbb{N}$ üzerinde bir σ-cebir midir? Gerekçesini yazın.
3. $\Omega = \{a, b, c\}$ üzerinde, $\mathbb{P}(\{a\}) = 0.5$, $\mathbb{P}(\{b\}) = 0.3$ ve $\mathbb{P}(\{c\}) = 0.3$ olan ve toplamlarla genişletilen fonksiyon bir olasılık ölçüsü müdür?
:::
