---
title: Adlar ve değerleri
source: content/F9-forcing/05-forcing-theorem/02-fnam-names.md
source_hash: "d8821c0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$ içindeki bir kişi $\{0, 1\}$ kümesini ya da $G$ filtresinin kendisini bir ikililer listesiyle betimlemek istiyor. Bu kısım bunun nasıl yapıldığını gösterir ve bütün adların değerlerini bir $M[G]$ kümesinde toplar.

## Adlar

::: definition def:fnam-name (Adlar)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. $\mathbb{P}$-adları rank üzerinde özyinelemeyle tanımlanır. Bir $\tau$ kümesinin her elemanı, $\sigma$ bir $\mathbb{P}$-adı ve $p \in \mathbb{P}$ olmak üzere bir $(\sigma, p)$ sıralı ikilisi ise, $\tau$ kümesine $\mathbb{P}$-*adı* ya da **zorlama adı** (name in forcing) denir. Bir adın *tanım kümesi* $\operatorname{dom}(\tau) = \{\sigma : (\sigma, p) \in \tau \text{, en az bir koşul için: } p \in \mathbb{P}\}$ kümesidir.

$M$, $\mathbb{P} \in M$ olan geçişken bir ZFC modeli ise, $M^{\mathbb{P}}$, $M$'nin elemanı olan bütün $\mathbb{P}$-adlarının kümesidir.
:::

Bu özyinelemeye izin vardır: $(\sigma, p) \in \tau$ ise $\sigma$'nın rankı $\tau$'nunkinden küçüktür. Bir ad, aynı $\sigma$ için $(\sigma, p)$ ikilisini birkaç $p$ koşuluyla içerebilir. Tanım $\mathbb{P}$'nin sıralamasını kullanmaz. Özel olarak, $(\sigma, p)$ ile birlikte daha güçlü $q \le p$ koşulları için $(\sigma, q)$'nun da $\tau$ içinde olmasını şart koşmuyoruz.

*Neyin ad olduğuna kim karar verir?* Adlar için $1$, bütün öteki kümeler için $0$ olan fonksiyon, “$\sigma$, $\tau$ içindeki bir ikilinin ilk parçasıdır” bağıntısı boyunca özyinelemeyle tanımlanır. Rank bu bağıntı boyunca azalır ve tanımdaki bütün kavramlar mutlaktır. Bu yüzden @thm:absm-recursion gereğince “$\tau$ bir $\mathbb{P}$-adıdır” önermesi $M$ için mutlaktır. $M$ içindeki kişi ile biz aynı görüşteyiz ve $M^{\mathbb{P}} = \{\tau \in M : \tau \text{ bir } \mathbb{P}\text{-adıdır}\}$. $M$ için bu bir küme değil, bir sınıftır.

Bir adın *düzeyi*, özyinelemenin kaç adım sürdüğünü söyler. Boş adın düzeyi $0$'dır ve $\operatorname{level}(\tau)$, her $\sigma \in \operatorname{dom}(\tau)$ için $\operatorname{level}(\sigma)$'dan büyük olan en küçük ordinaldir. Kısım 5.1'deki 8 ad, $\{\mathbb{1}, a, b\}$ üzerinde düzeyi en çok $1$ olan adlardır. Düzey en çok $\tau$ kümesinin rankı kadardır. Çoğu zaman daha küçüktür, çünkü rank ikilileri ve koşulları da sayar.

@fig:fnam-name-tree düzeyi $2$ olan bir adı gösterir.

::: figure fig:fnam-name-tree {fig=f9-fnam-name-tree width=0.8}
$\rho = \{(\sigma, \mathbb{1}), (\emptyset, a), (\nu, b)\}$ adı, $\sigma = \{(\emptyset, a)\}$ ve $\nu = \{(\emptyset, \mathbb{1})\}$ olmak üzere, bir ağaç olarak. Her ayrıt bir addan, onun tanım kümesindeki bir ada gider ve koşul ayrıtın yanında durur.
:::

## Değerler

::: definition def:fnam-value (Değerler ve jenerik genişleme)
$M$, $\mathbb{P} \in M$ olan geçişken bir ZFC modeli ve $G \subseteq \mathbb{P}$ olsun. Bir $\mathbb{P}$-adı $\tau$'nun *değeri* özyinelemeyle şöyle tanımlanır:
$$ \tau_G = \{\sigma_G : (\sigma, p) \in \tau \text{, en az bir koşul için: } p \in G\} . $$ {#eq:fnam-value}
$G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik bir filtre ise, $M[G] = \{\tau_G : \tau \in M^{\mathbb{P}}\}$ kümesine $M$'nin $G$ ile **jenerik genişleme**si (generic extension) denir.
:::

::: example ex:fnam-level-two (Kimsenin ayırt edemediği iki ad)
@fig:fnam-name-tree içindeki $\rho$ adını alın. $G_a = \{\mathbb{1}, a\}$ filtresi için koşulu $\mathbb{1}$ ya da $a$ olan girişler sayılır ve $\sigma_{G_a} = \{\emptyset\} = 1$ olur. Böylece $\rho_{G_a} = \{1, 0\} = 2$. $G_b = \{\mathbb{1}, b\}$ için koşulu $\mathbb{1}$ ya da $b$ olan girişler sayılır. Şimdi $\sigma_{G_b} = \emptyset = 0$ ve $\nu_{G_b} = 1$, dolayısıyla $\rho_{G_b} = \{0, 1\} = 2$. @fig:fnam-evaluation içindeki sol ve sağ parça bu iki hesabı gösterir.

$\{(\emptyset, \mathbb{1}), (\nu, \mathbb{1})\}$ adının değeri de her iki filtre için $\{0, 1\} = 2$'dir. Yani bu, her jenerik filtre için aynı değeri alan farklı bir addır.
:::

::: figure fig:fnam-evaluation {fig=f9-fnam-evaluation width=0.95}
@fig:fnam-name-tree içindeki ad, iki filtre için. Koşulu filtrede olmayan ayrıtlar kesilmiştir. Bir düğümün değeri, kalan ayrıtların uçlarındaki değerlerin kümesidir.
:::

## Modelin kümeleri için adlar

Hangi adın değeri her filtre için $2$'dir? Yalnızca en büyük koşul $\mathbb{1}$'i içeren ikilileri alın, çünkü $\mathbb{1}$ her filtrededir. Bir $x$ kümesi için şunu tanımlayalım:
$$ \check{x} = \{(\check{y}, \mathbb{1}) : y \in x\} . $$
Bu da $\in$ boyunca bir özyinelemedir. $\check{x}$ adına $x$'in **kanonik ad**ı (canonical name) denir. Gösterim “$x$ çek” diye okunur. Örneğin $\check{0} = \emptyset$ ve $\check{1} = \{(\emptyset, \mathbb{1})\}$.

Filtre için de bir ad vardır. $\dot{G} = \{(\check{p}, p) : p \in \mathbb{P}\}$ olsun. $p$ için olan giriş şunu söyler: “$p$ filtredeyse $p$ bir elemandır”.

::: lemma lem:fnam-check (Eski kümeler ve filtre için adlar)
$\mathbb{P} \in M$ olsun ve $G \subseteq \mathbb{P}$ için $\mathbb{1} \in G$ olsun.

1. Her $x \in M$ için $\check{x} \in M^{\mathbb{P}}$ ve $\check{x}_G = x$ olur.
2. $\dot{G} \in M^{\mathbb{P}}$ ve $\dot{G}_G = G$.
:::

::: proof
*Madde 1.* $x \mapsto \check{x}$ fonksiyonu, mutlak kavramlardan $\mathbb{1}$ parametresiyle özyineleme yoluyla tanımlanır. Bu yüzden @thm:absm-recursion gereğince mutlaktır ve her $x \in M$ için $\check{x} \in M$ olur. Değer, $\in$ boyunca tümevarımla bulunur. $\check{y}_G = y$ eşitliğinin bütün $y \in x$ için sağlandığını varsayalım. $\mathbb{1} \in G$ olduğundan $\check{x}$'in bütün girişleri sayılır ve $\check{x}_G = \{\check{y}_G : y \in x\} = x$ olur.

*Madde 2.* $\dot{G}$, $p \mapsto (\check{p}, p)$ fonksiyonu için $M$ içinde yerine koyma aksiyomu gereğince $M$'dedir. Değeri $\{\check{p}_G : p \in G\} = \{p : p \in G\} = G$'dir.
:::

En büyük koşul burada işini yapar. Her filtrede bulunan bir koşul olmasaydı, her zaman sayılan basit bir giriş olmazdı.

Yeni kümelerin ikilileri için de adlar gerekir. $\sigma$ ve $\tau$ adları için şunları tanımlayalım:
$$ \operatorname{up}(\sigma, \tau) = \{(\sigma, \mathbb{1}), (\tau, \mathbb{1})\} , \qquad \operatorname{op}(\sigma, \tau) = \operatorname{up}(\operatorname{up}(\sigma, \sigma), \operatorname{up}(\sigma, \tau)) . $$ {#eq:fnam-pairs}
$\mathbb{1} \in G$ ise $\operatorname{up}(\sigma, \tau)_G = \{\sigma_G, \tau_G\}$ olur. Böylece $\operatorname{op}(\sigma, \tau)_G = \{\{\sigma_G\}, \{\sigma_G, \tau_G\}\}$ elde edilir ve bu, $(\sigma_G, \tau_G)$ sıralı ikilisidir.

::: example ex:fnam-cohen-name (Yeni gerçek sayı için bir ad)
$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun. Jenerik bir $G$ filtresi, $\omega$'dan $2$'ye giden $g = \bigcup G$ fonksiyonunu verir ve $c = \{n \in \omega : g(n) = 1\}$ kümesi $M$'de değildir (@prop:fpos-generic-function). Hangi adın değeri $c$'dir? $n$ sayısı, ancak ve ancak $\{(n, 1)\}$ koşulu $G$'de ise $c$'dedir. Demek ki ad şudur:
$$ \dot{c} = \{(\check{n}, \{(n, 1)\}) : n \in \omega\} . $$
Fonksiyonun adı $\dot{g} = \{(\operatorname{op}(\check{n}, \check{i}), \{(n, i)\}) : n \in \omega,\ i < 2\}$ olur.

Her iki ad da $M$'dedir, değerleri ise $M$'de değildir. $M$ içindeki kişi $\dot{c}$'nin bütün girişlerini görür, her $n$ için bir tane. Eksik olan, hangi girişlerin sayıldığı bilgisidir.
:::

Değeri metinde $c$ adını taşıyan bir ad için, $\dot{c}$ örneğindeki gibi, harfin üzerine bir nokta koyarız. Bu bir alışkanlıktır, bir işlem değildir.

## Jenerik genişleme

::: theorem thm:fnam-extension (Jenerik genişleme)
$M$ sayılabilir geçişken bir ZFC modeli, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun.

1. $M \subseteq M[G]$ ve $G \in M[G]$.
2. $M[G]$ sayılabilir ve geçişkendir.
3. $M[G]$ ile $M$'nin ordinalleri aynıdır.
4. $N$, $M \subseteq N$ ve $G \in N$ olan geçişken bir ZF modeli ise $M[G] \subseteq N$ olur.
:::

@fig:fnam-extension sonucu gösterir. Genişleme $M$'den daha geniştir ama daha yüksek değildir.

::: figure fig:fnam-extension {fig=f9-fnam-extension width=0.62}
Jenerik genişlemesi $M[G]$'nin içinde $M$ modeli. Yeni kümeler renkli parçadadır. Her iki modelin ordinalleri aynıdır, bu yüzden yükseklikleri de aynıdır. Her koşulun bağdaşmayan iki genişletmesi varsa $G$ filtresi yenidir.
:::

::: proof
*Madde 1.* Bu, @lem:fnam-check ile verilen sonuçtur.

*Madde 2.* $\tau \mapsto \tau_G$ dönüşümü sayılabilir $M^{\mathbb{P}}$ kümesini $M[G]$ üzerine örten olarak gönderir, bu yüzden $M[G]$ sayılabilirdir. $y \in x \in M[G]$ ve $x = \tau_G$ olsun, burada $\tau \in M^{\mathbb{P}}$. @eq:fnam-value eşitliğinden, en az bir $\sigma \in \operatorname{dom}(\tau)$ için $y = \sigma_G$ olur. $M$ geçişken ve $\tau \in M$ olduğundan $\sigma \in M$ de sağlanır. Demek ki $y \in M[G]$.

*Madde 3.* Önce, her ad için $\operatorname{rank}(\tau_G) \le \operatorname{rank}(\tau)$ olur. Bu bir tümevarımdır: $\tau_G$'nin her elemanı, $\sigma \in \operatorname{dom}(\tau)$ olmak üzere $\sigma_G$ biçimindedir ve $\operatorname{rank}(\sigma_G) \le \operatorname{rank}(\sigma) < \operatorname{rank}(\tau)$. Şimdi $\alpha \in M[G]$ bir ordinal olsun ve $\tau \in M^{\mathbb{P}}$ için $\alpha = \tau_G$ olsun. O zaman $\alpha = \operatorname{rank}(\alpha) \le \operatorname{rank}(\tau)$. Rank, @prop:absm-recursive-notions gereğince mutlaktır, bu yüzden $\operatorname{rank}(\tau) \in M$. $M$ geçişken olduğundan $\alpha \in M$. Öteki yön madde 1'dir.

*Madde 4.* $\tau \mapsto \tau_G$ fonksiyonu, mutlak kavramlardan $G$ parametresiyle özyineleme yoluyla tanımlanır. $N$ kümesi, $G \in N$ olan geçişken bir ZF modelidir. Bu yüzden @thm:absm-recursion gereğince $N$ adların değerlerini doğru hesaplar. $\tau \in M^{\mathbb{P}}$ için $\tau \in M \subseteq N$ olur, dolayısıyla $\tau_G \in N$.
:::

Demek ki $M[G]$, $M$'yi ve $G$'yi içeren bir model için en küçük adaydır. İspat, $G$'nin yoğun kümelerle kesiştiğini kullanmaz. Yalnızca $\mathbb{1} \in G$ gerekir ve teorem, $M[G]$ içindeki aksiyomlar hakkında henüz hiçbir şey söylemez. Jeneriklik Kısım 5.5'te devreye girer.

::: pitfall
$\tau$ adı $M$'dedir, $\tau_G$ değeri ise $M[G]$'dedir. $M$ içindeki kişi $\tau$'yu bilir, $\tau_G$'yi bilmez. Bu yüzden “$\dot{c}$ kümesi sonsuzdur” cümlesi ad hakkında doğru bir cümledir, çünkü adın sonsuz sayıda girişi vardır. Cümle, değer hakkında hiçbir şey söylemez: $\{(\check{n}, a) : n \in \omega\}$ adı sonsuzdur ve $G_b$ için değeri boştur.
:::

::: check chk:fnam-names
1. $\check{3}$ adını $\check{0}$, $\check{1}$ ve $\check{2}$ yardımıyla yazın. Düzeyi kaçtır?
2. $\mathbb{P} = \{\mathbb{1}, a, b\}$ olsun. $\dot{G}$'nin girişlerini listeleyin ve $\dot{G}$'nin $G_a$ için değerini tanımdan bulun.
3. $\dot{c}$'yi, $\omega \setminus c$ tümleyeni için bir ad olacak şekilde değiştirin.
4. @thm:fnam-extension için verilen ispat, $M$'nin geçişken olduğunu nerede kullanır?
:::
