---
title: Seçimsiz bir model
source: content/F9-forcing/06-independence-of-ch/08-cnch-symmetric.md
source_hash: "60ca40f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Satırları $a_0, a_1, a_2, \dots$ olan, her doğal sayı için bir satır içeren tabloyu alın. Satır $0$'ın $1$ ile, satır $1$'in $0$ ile başladığını ve başka hiçbir şey bilmediğimizi varsayalım. Şimdi iki satırın $0$ ve $1$ numaralarının yerlerini değiştirin. Yeni tablo $M$ için eskisi kadar iyidir. Satırların *kümesi* hiç değişmemiştir. Ama $0 \mapsto a_0,\ 1 \mapsto a_1, \dots$ *listesi* değişmiştir. Demek ki yalnızca böyle yer değiştirmelerin göremediği şeyleri kabul eden biri satırların kümesini bilir, ama bu kümenin bir listesini bilmez. Bu kısım bu fikri ZF'nin bir $N$ modeline dönüştürür. $N$'de seçim aksiyomu yanlıştır.

Bu kısım öncekilerden daha zordur. İlk okumada @thm:cnch-symmetric-zf teoremini ispatsız kabul edin ve @thm:cnch-no-choice teoreminin ispatını okuyun.

## Otomorfizmalar adları hareket ettirir

Kısım 4.8'den hatırlayın: bir kısmi sıralı kümenin otomorfizması, sıralamayı ve $\mathbb{1}$'i koruyan birebir örten bir fonksiyondur. $\pi \in M$, $\mathbb{P} \in M$ kısmi sıralı kümesinin bir otomorfizması olsun. Onu bütün düzeylerde bütün koşullara uygularsak bir adı hareket ettirir:
$$ \pi \tau = \{(\pi \sigma, \pi(p)) : (\sigma, p) \in \tau\} . $$ {#eq:cnch-action}
Bu, özyinelemeyle bir tanımdır ve $M^{\mathbb{P}}$'den kendisi üzerine örten bir dönüşüm verir; tersi $\tau \mapsto \pi^{-1} \tau$ dönüşümüdür. $\pi(\mathbb{1}) = \mathbb{1}$ olduğundan, $\pi \check{x} = \check{x}$ eşitliği her $x \in M$ için sağlanır.

::: lemma lem:cnch-symmetry (Simetri lemması)
$\pi \in M$, $\mathbb{P}$'nin bir otomorfizması olsun ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun.

1. $\pi[G]$, $M$'ye göre jeneriktir ve $(\pi \tau)_{\pi[G]} = \tau_G$ eşitliği her $\tau \in M^{\mathbb{P}}$ adı için sağlanır. Dolayısıyla $M[\pi[G]] = M[G]$.
2. $\varphi(\bar{x})$ bir formül ve $\bar{\tau}$, $M^{\mathbb{P}}$'de adlar olsun. O zaman $p \Vdash \varphi(\bar{\tau})$ ancak ve ancak $\pi(p) \Vdash \varphi(\pi \bar{\tau})$ ise sağlanır.
:::

::: proof
*Madde 1.* $M$'deki bir otomorfizma, $M$'deki yoğun kümeleri $M$'deki yoğun kümelere gönderir, bu yüzden $\pi[G]$ jeneriktir (Kısım 4.8). $\tau$'nun düzeyi üzerinde tümevarımla şunu buluruz:
$$ (\pi \tau)_{\pi[G]} = \{(\pi \sigma)_{\pi[G]} : (\sigma, p) \in \tau,\ \pi(p) \in \pi[G]\} = \{\sigma_G : (\sigma, p) \in \tau,\ p \in G\} = \tau_G . $$

*Madde 2.* $p \Vdash \varphi(\bar{\tau})$ olsun ve $H$, $\pi(p) \in H$ olacak şekilde jenerik olsun. O zaman $G = \pi^{-1}[H]$ jeneriktir ve $p \in G$ olur. Dolayısıyla $\varphi(\bar{\tau}_G)$, $M[G]$'de doğrudur. Madde 1 gereğince $M[H] = M[G]$ ve $(\pi \bar{\tau})_H = \bar{\tau}_G$ olur. Dolayısıyla $\varphi((\pi \bar{\tau})_H)$, $M[H]$'de doğrudur. Karşıtı için $\pi^{-1}$'i kullanın.
:::

Kısım 4.8'deki madenî paraların yer değiştirmesi artık doğruluk hakkında bir önermedir: $p$, $\bar{\tau}$ adları hakkında bir şey söylüyorsa, $\pi(p)$ hareket ettirilmiş adlar hakkında aynı şeyi söyler.

## Numarasız satırlar

Buradan itibaren $\mathbb{P} = \operatorname{Fn}(\omega \times \omega, 2)$ ve $g = \bigcup G$ tablodur. Satır $n$ artık $a_n = \{k : g(n, k) = 1\}$ kümesidir. $A = \{a_n : n \in \omega\}$ olsun. Adlar şunlardır:
$$ \dot{a}_n = \{(\check{k}, \{((n, k), 1)\}) : k \in \omega\} , \qquad \dot{A} = \{(\dot{a}_n, \mathbb{1}) : n \in \omega\} . $$
$\mathcal{G}$, $\omega$'nın yalnızca sonlu sayıda sayıyı hareket ettiren bütün permütasyonlarının kümesi olsun. Bu küme $M$'dedir. Her $\pi \in \mathcal{G}$ bir koşulun satırlarını hareket ettirir: $\pi(p)$, $(\pi(n), k)$ yerinde $p(n, k)$ değerini alır. Bu, $\mathbb{P}$'nin bir otomorfizmasıdır. $p$'nin $n$ numaralı satırı, $\pi(p)$'nin $\pi(n)$ numaralı satırıdır. Dolayısıyla şunlar sağlanır:
$$ \pi \dot{a}_n = \dot{a}_{\pi(n)} , \qquad \pi \dot{A} = \dot{A} . $$

::: example ex:cnch-list-name (Küme yerinde kalır, liste hareket eder)
$\pi$, $0$ ile $1$'in yerlerini değiştirsin. $\dot{A}$ adının öğeleri önce ve sonra aynıdır. Şimdi $\dot{\ell} = \{(\operatorname{op}(\check{n}, \dot{a}_n), \mathbb{1}) : n \in \omega\}$ adına bakın. Değeri $n \mapsto a_n$ listesidir. $\pi \dot{\ell}$ adı $(\operatorname{op}(\check{0}, \dot{a}_1), \mathbb{1})$ öğesini içerir ve değeri $a_1, a_0, a_2, a_3$ ile başlayan bir listedir. $\pi$ başka iki sayının, $n$ ile $n'$ sayılarının yerlerini değiştirirse, ad yine hareket eder. Demek ki sabit tuttuğumuz hiçbir sonlu satır kümesi listeyi yerinde tutamaz.
:::

Sonlu bir $E \subseteq \omega$ kümesi için $\operatorname{fix}(E)$, $\pi \in \mathcal{G}$ elemanlarından, $\pi(n) = n$ eşitliğini her $n \in E$ için sağlayanların grubu olsun.

::: definition def:cnch-symmetric (Kalıtsal simetrik adlar)
Sonlu bir $E \subseteq \omega$ kümesi verilsin ve $\tau \in M^{\mathbb{P}}$ bir ad olsun. $\pi \tau = \tau$ eşitliği her $\pi \in \operatorname{fix}(E)$ için sağlanıyorsa, $E$'ye bu adın bir *desteği* denir. Bir $\tau$ adının bir desteği varsa ve her $\sigma \in \operatorname{dom}(\tau)$ kalıtsal simetrik bir ad ise, $\tau$'ya **kalıtsal simetrik ad** (hereditarily symmetric name) denir. $\mathrm{HS}$, $M$'deki bu adların sınıfı olsun. $M[G]$'nin **simetrik alt model**i (symmetric submodel) şudur:
$$ N = \{\tau_G : \tau \in \mathrm{HS}\} . $$
:::

@fig:cnch-symmetry iki satırlı bir desteği gösterir. Bu desteğe sahip bir ad, $0$ ve $1$ satırlarından tek tek söz edebilir. Öteki satırlar hakkında ise yalnızca hepsi için aynı biçimde doğru olanı söyleyebilir.

::: figure fig:cnch-symmetry {fig=f9-cnch-symmetry width=0.9}
Yeni gerçek sayıların satırları. $E = \{0, 1\}$ desteği boyalıdır. $\pi \in \operatorname{fix}(E)$ permütasyonu $3$ ve $5$ satırlarının yerlerini değiştirir. Desteği $E$ olan bir ad, yer değiştirmeden sonra aynıdır.
:::

::: lemma lem:cnch-hs (HS'deki adlar)
1. $E$, $\tau$'nun bir desteği ve $\pi \in \mathcal{G}$ ise, $\pi[E]$, $\pi \tau$'nun bir desteğidir. $\tau \in \mathrm{HS}$ ise $\pi \tau \in \mathrm{HS}$ olur.
2. $x \in M$ ve $n \in \omega$ için $\check{x}$, $\dot{a}_n$ ve $\dot{A}$ adları $\mathrm{HS}$'dedir; destekleri sırasıyla $\emptyset$, $\{n\}$ ve $\emptyset$ kümeleridir.
3. $\sigma, \tau \in \mathrm{HS}$ adlarının destekleri $E$ ve $F$ ise, $E \cup F$ hem $\operatorname{up}(\sigma, \tau)$'nun hem de $\operatorname{op}(\sigma, \tau)$'nun bir desteğidir ve bu adlar $\mathrm{HS}$'dedir.

Dolayısıyla $M \subseteq N \subseteq M[G]$ ve $A \in N$ olur. $N$ kümesi geçişkendir.
:::

::: proof
*Madde 1.* $\rho \in \operatorname{fix}(\pi[E])$ olsun. O zaman $\pi^{-1} \rho \pi \in \operatorname{fix}(E)$ olur, dolayısıyla $\pi^{-1} \rho \pi \tau = \tau$ ve $\rho (\pi \tau) = \pi \tau$ elde ederiz. İkinci iddia düzey üzerinde tümevarımla çıkar, çünkü $\operatorname{dom}(\pi \tau) = \{\pi \sigma : \sigma \in \operatorname{dom}(\tau)\}$.

*Madde 2.* Bu, $\pi \check{x}$, $\pi \dot{a}_n$ ve $\pi \dot{A}$ için verilen formüllerden, yine düzey üzerinde tümevarımla çıkar.

*Madde 3.* $\pi \operatorname{up}(\sigma, \tau) = \operatorname{up}(\pi \sigma, \pi \tau)$ olur ve aynısı $\operatorname{op}$ için de geçerlidir. $\pi$, $E \cup F$'nin elemanlarını sabit bırakıyorsa, $E$'nin ve $F$'nin elemanlarını da sabit bırakır.

$\tau_G$'nin, $\tau \in \mathrm{HS}$ iken, bir elemanı $\sigma_G$ biçimindedir; burada $\sigma \in \operatorname{dom}(\tau) \subseteq \mathrm{HS}$. Dolayısıyla $N$ geçişkendir.
:::

## ZF simetrik modelde doğrudur

$N$'deki doğruluk için zorlama teoremine ihtiyacımız var. $\mathrm{HS}$'deki $\bar{\tau}$ adları için $p \Vdash_N \varphi(\bar{\tau})$ şu anlama gelsin: $p \in G$ olan her jenerik $G$ için, $\varphi(\bar{\tau}_G)$ önermesi bu $G$'nin $N$ modelinde doğrudur.

::: lemma lem:cnch-truth-n (Simetrik model için zorlama)
$\varphi(\bar{x})$ bir formül ve $\bar{\tau}$, $\mathrm{HS}$'de adlar olsun.

1. $\varphi(\bar{\tau}_G)$, $N$'de ancak ve ancak en az bir $p \in G$ için $p \Vdash_N \varphi(\bar{\tau})$ ise doğrudur.
2. $\varphi$ için $\Vdash_N$ bağıntısı $M$'de tanımlanabilirdir.
3. $\pi \in \mathcal{G}$ ise, $p \Vdash_N \varphi(\bar{\tau})$ ancak ve ancak $\pi(p) \Vdash_N \varphi(\pi \bar{\tau})$ ise sağlanır.
:::

::: proof
*Madde 1 ve 2.* $\mathrm{HS}$ sınıfı, bir adın düzeyi üzerinde özyinelemeyle, $M$'de tanımlanabilirdir. @def:fnam-star tanımında yalnızca madde 5'i değiştirin: $\forall x\, \varphi(x)$ için $p \Vdash^* \varphi(\tau)$ koşulunu her $\tau \in \mathrm{HS}$ için isteyin. $=$ ve $\in$ için olan maddeler yalnızca verilen adların tanım kümelerindeki adları kullanır ve bunlar $\mathrm{HS}$'dedir. Bu yüzden oldukları gibi kalırlar. @lem:fnam-star-truth için verilen ispat kelimesi kelimesine geçerlidir. Niceleyici adımı, modelin elemanlarının, madde 5'in üzerinde dolaştığı adların değerleri olduğunu kullanır ve bu, $N$ ile $\mathrm{HS}$ için doğrudur. O zaman @thm:fnam-truth ve @thm:fnam-definability için verilen ispatlar madde 1 ve 2'yi verir.

*Madde 3.* @lem:cnch-symmetry içindeki madde 2'nin ispatını tekrarlayın. @lem:cnch-hs içindeki madde 1 gereğince $\pi$, $\mathrm{HS}$'yi $\mathrm{HS}$ üzerine örten olarak gönderir. Dolayısıyla $\{\tau_G : \tau \in \mathrm{HS}\} = \{(\pi \tau)_{\pi[G]} : \tau \in \mathrm{HS}\}$ olur ve $G$ ile $\pi[G]$ filtreleri aynı $N$ modelini verir.
:::

::: theorem thm:cnch-symmetric-zf (Simetrik model ZF'yi sağlar)
$N$, ZF'nin sayılabilir geçişken bir modelidir.
:::

::: proof
@thm:fnam-zfc için verilen ispatı izler ve oradaki her adın $\mathrm{HS}$'de alınabileceğini kontrol ederiz. Genişleme ve temel aksiyomları, $N$ geçişken olduğu için doğrudur; sonsuzluk aksiyomu da $\omega \in M \subseteq N$ olduğu için doğrudur. Çiftleme için $\operatorname{up}(\sigma, \tau)$ vardır. Geri kalanı için $\tau, \bar{\rho} \in \mathrm{HS}$ olsun ve $E$ bunların hepsi için ortak bir destek, yani desteklerinin birleşimi olsun. $\pi \in \operatorname{fix}(E)$ koşulunun $\pi \tau = \tau$ verdiğine dikkat edin; dolayısıyla $\sigma \in \operatorname{dom}(\tau)$ ise $\pi \sigma \in \operatorname{dom}(\tau)$ olur.

*Birleşim.* $\nu = \{(\rho, \mathbb{1}) : \rho \in \operatorname{dom}(\sigma) \text{, en az bir şu ad için: } \sigma \in \operatorname{dom}(\tau)\}$ olsun. $\pi \in \operatorname{fix}(E)$ ise, $\pi \rho \in \operatorname{dom}(\pi \sigma)$ ve $\pi \sigma \in \operatorname{dom}(\tau)$ olur. Dolayısıyla $E$, $\nu$'nün bir desteğidir ve $\nu \in \mathrm{HS}$ olur. Önceki gibi, $\bigcup \tau_G \subseteq \nu_G$.

*Ayırma.* Şu adı alalım:
$$ \nu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash_N \sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})\} . $$
$\pi \in \operatorname{fix}(E)$ ve $(\sigma, p) \in \nu$ olsun. @lem:cnch-truth-n içindeki madde 3 gereğince $\pi(p) \Vdash_N \pi \sigma \in \tau \wedge \varphi(\pi \sigma, \bar{\rho})$ olur, çünkü $\pi$, $\tau$'yu ve $\bar{\rho}$'yu sabit bırakır. Dolayısıyla $(\pi \sigma, \pi(p)) \in \nu$. Aynısı $\pi^{-1}$ için de geçerlidir, bu yüzden $\pi \nu = \nu$ olur. Demek ki $\nu \in \mathrm{HS}$. Lemmanın 1. maddesi, $M[G]$ için verilen ispattaki gibi, $\nu_G = \{x \in \tau_G : \varphi(x, \bar{\rho}_G) \text{ şu modelde doğrudur: } N\}$ eşitliğini verir.

*Kuvvet kümesi.* $S \in M$, $\mu \in \mathrm{HS}$ adlarından $\mu \subseteq \operatorname{dom}(\tau) \times \mathbb{P}$ olanların hepsinin kümesi olsun ve $\nu = S \times \{\mathbb{1}\}$ olsun. $\pi \in \operatorname{fix}(E)$ ve $\mu \in S$ için $\pi \mu \in S$ olur. Dolayısıyla $E$, $\nu$'nün bir desteğidir ve $\nu \in \mathrm{HS}$ olur. $x \in N$, $x \subseteq \tau_G$ olacak şekilde verilsin ve $x = \rho_G$ olsun; burada $\rho \in \mathrm{HS}$. Şu adı alalım:
$$ \mu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash_N \sigma \in \rho\} $$
Ayırma için verilen akıl yürütme gereğince, $E$ ile $\rho$'nun bir desteğinin birleşimi bu adın bir desteğidir. Dolayısıyla $\mu \in S$ ve önceki gibi $\mu_G = x$ olur. Demek ki $x \in \nu_G$.

*Yerine koyma.* Her $x \in \tau_G$ için, $\varphi(x, y, \bar{\rho}_G)$, $N$'de doğru olacak şekilde yalnız bir $y \in N$ bulunduğunu varsayalım. $M$'de şu özelliği taşıyan bir $S_0 \subseteq \mathrm{HS}$ kümesi vardır: $\sigma \in \operatorname{dom}(\tau)$, $p \in \mathbb{P}$ ise ve en az bir $\mu \in \mathrm{HS}$ için $p \Vdash_N \varphi(\sigma, \mu, \bar{\rho})$ ise, bu, en az bir $\mu \in S_0$ için doğrudur. Bu, önceki gibi $M$'deki yerine koymadan çıkar. $S = \{\pi \mu : \pi \in \mathcal{G},\ \mu \in S_0\}$ ve $\nu = S \times \{\mathbb{1}\}$ olsun. O zaman $\emptyset$, $\nu$'nün bir desteğidir ve $\nu \in \mathrm{HS}$ olur. $M[G]$ için verilen ispattaki gibi, $y$ kümelerinin her biri $\nu_G$'dedir.
:::

Seçim nerede takılır? $M[G]$ için verilen ispatta $\operatorname{dom}(\tau)$'yu $M$'de listeledik ve değerlerin bir listesi için bir ad yazdık. Bu adda $\operatorname{dom}(\tau)$'nun her $\sigma$ elemanının kendi numarası vardır. Bir permütasyon $\sigma$'yı hareket ettirir ama numarasını hareket ettirmez. Bu yüzden adın genellikle bir desteği yoktur.

## Yeni gerçek sayıların listesi yok

Bu akıl yürütme bir adın kötü olduğunu gösterir. $N$'de hiçbir liste olmadığını henüz göstermez. Bunun için simetri lemmasına ihtiyacımız var.

::: theorem thm:cnch-no-choice (Cohen: seçim simetrik modelde geçerli değildir)
$N$'de $A$ kümesi sonsuzdur ve $\omega$'dan $A$'ya birebir hiçbir fonksiyon yoktur. Dolayısıyla seçim aksiyomu $N$'de yanlıştır. $N$'nin bütün gerçek sayılarının kümesi $N$'de iyi sıralanamaz.
:::

::: proof
$a_n$ kümeleri @lem:cnch-rows gereğince ikişer ikişer farklıdır. Dolayısıyla $A$ sonsuzdur.

$f \in N$'nin, $\omega$'dan $A$'ya birebir bir fonksiyon olduğunu varsayalım. $f = \dot{f}_G$ olsun; burada $\dot{f} \in \mathrm{HS}$. $E$ de $\dot{f}$'nin bir desteği olsun. $E$ sonlu olduğundan ve $f$ sonsuz sayıda değer aldığından, $f(m) = a_n$ olacak şekilde $m \in \omega$ ve $n \notin E$ vardır. @lem:cnch-truth-n içindeki madde 1 gereğince şunu sağlayan bir $q \in G$ koşulu vardır:
$$ q \Vdash_N \text{“} \dot{f} \text{ bir fonksiyondur ve } \dot{f}(\check{m}) = \dot{a}_n \text{”} . $$
$q$ koşulu sonludur. Dolayısıyla $n' \ne n$ olan öyle bir $n' \notin E$ vardır ki $n'$ satırı $q$'da boştur. $\pi \in \mathcal{G}$, $n$ ile $n'$ sayılarının yerlerini değiştirsin. O zaman $\pi \in \operatorname{fix}(E)$, dolayısıyla $\pi \dot{f} = \dot{f}$ olur. Lemmanın 3. maddesi şunu verir:
$$ \pi(q) \Vdash_N \text{“} \dot{f} \text{ bir fonksiyondur ve } \dot{f}(\check{m}) = \dot{a}_{n'} \text{”} . $$

*$q$ ve $\pi(q)$ koşulları bağdaşır.* $n$ ve $n'$ dışındaki bütün satırlarda eşittirler. $n$ satırı $\pi(q)$'da boştur, çünkü $n'$ satırı $q$'da boştu. $n'$ satırı $q$'da boştur. Dolayısıyla $r = q \cup \pi(q)$ bir fonksiyondur ve her ikisini de genişletir.

$H$, $r \in H$ olacak şekilde jenerik olsun. $H$'nin simetrik modelinde $\dot{f}$'nin $m$'deki değeri, $H$'nin tablosunun hem $n$ satırına hem de $n'$ satırına eşittir. Ama iki satır farklıdır. Bu çelişki, $f$'nin var olmadığını gösterir.

Seçim aksiyomu $N$'de doğru olsaydı, $N$'de $A$'nın bir iyi sıralaması olurdu ve sonsuz iyi sıralı bir kümenin içine $\omega$'dan birebir bir dönüşüm vardır. $N$'nin bütün gerçek sayılarının bir iyi sıralaması $A$'nın da bir iyi sıralamasını verirdi, çünkü $A \subseteq \mathcal{P}(\omega)$.
:::

$\omega$'dan $X$'e birebir hiçbir fonksiyon yoksa, $X$ kümesine **Dedekind sonlu küme** (Dedekind-finite set) denir. Her sonlu küme Dedekind sonludur. ZFC'de karşıtı da doğrudur. ZF'de karşıtı geçerli olmayabilir ve $A$ buna bir örnektir. Boş olmayan kümelerin her *sayılabilir* ailesinin $N$'de bir seçim fonksiyonu olduğunu varsayalım. Her $n$ için $n$'den $A$'ya birebir bir fonksiyon seçebilir ve bu sonlu listeleri art arda yazabilirdik. Tekrarlar çıkarılınca bu, $\omega$'dan $A$'ya birebir bir fonksiyon olurdu. Demek ki $N$'de sayılabilir seçim bile yanlıştır.

::: corollary cor:cnch-ac (Seçim ZF'den bağımsızdır)
ZF tutarlıysa, ZF ne seçim aksiyomunu ne de onun değillemesini ispatlar.
:::

::: proof
@thm:gchl-consistency gereğince ZFC tutarlıdır. Dolayısıyla ZF, seçimin değillemesini ispatlamaz. ZF'nin seçim aksiyomunu ispatladığını varsayalım. İspat, ZF'nin aksiyomlarının sonlu bir $\Delta$ listesini kullanır. @thm:cnch-symmetric-zf için $\Delta$'daki aksiyomlara ilişkin ispat ve @thm:cnch-no-choice için verilen ispat, $M$'de ZFC'nin sonlu sayıda aksiyomunu kullanır. @thm:absm-ctm gereğince bu aksiyomların sayılabilir geçişken bir $M$ modeli vardır. Onun $N$ simetrik modelinde $\Delta$'nın bütün aksiyomları doğru, seçim ise yanlıştır. Bu saçmadır. Dolayısıyla ZFC bir çelişki ispatlar; bu da ilk cümleye aykırıdır.
:::

::: pitfall
$M[G]$'de $A$ kümesi sayılabilirdir: $n \mapsto a_n$ listesi oradadır. $N$'de ise sayılamazdır, çünkü böyle bir liste yoktur. Ama $N$'de “büyük” değildir. Sonsuz sayılabilir hiçbir küme onun içine sığmaz. Seçimsiz bir modelde herhangi iki kümenin büyüklükleri her zaman karşılaştırılabilir değildir.
:::

::: check chk:cnch-symmetric
1. $\pi$, $0$ ile $1$'in yerlerini değiştirsin ve $q = \{((0, 0), 1), ((1, 0), 0), ((2, 5), 1)\}$ olsun. $\pi(q)$'yu bulun. $q$ ile $\pi(q)$ bağdaşır mı? Bu, @thm:cnch-no-choice için verilen ispatta neden sorun değildir?
2. $\operatorname{up}(\dot{a}_2, \dot{a}_7)$ ve $\{(\dot{a}_n, \mathbb{1}) : n \ge 3\}$ adlarının en küçük desteklerini verin.
3. $\{a_n : n \text{ çifttir}\}$ kümesi, $\tau_G$'ye $\tau = \{(\dot{a}_n, \mathbb{1}) : n \text{ çifttir}\}$ adı için eşit midir? Bu adın bir desteği var mıdır?
4. @def:cnch-symmetric tanımında yalnızca $E = \emptyset$ desteğine izin verdiğimizi varsayalım. $\dot{A}$ adı yine kalıtsal simetrik midir?
:::
