---
title: Hesaplanabilir sayılabilir kümeler
source: content/F5-computability/08-computably-enumerable/01-cenum-sets.md
source_hash: "9028f954"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kümenin elemanlarında duran, diğer sayılarda ise sonsuza kadar çalışan bir program, her elemanı sonlu zamanda doğrular. Dönüşümlü yürütme böyle bir programı bir listeye çevirir (@prop:halt-dovetail). Bu kısımda tanım olarak programların tanım kümeleri alınır ve başka doğal tanımların aynı kümeleri verdiği gösterilir.

::: definition def:cenum-ce (Hesaplanabilir sayılabilir küme)
Bir $A \subseteq \mathbb{N}$ kümesi, bir $e$ için $A = W_e$ ise, yani $A$ tek argümanlı bir kısmi hesaplanabilir fonksiyonun tanım kümesi ise **hesaplanabilir sayılabilir küme** (computably enumerable set) ya da h.s. küme denir. Bir $A \subseteq \mathbb{N}^k$ kümesi, $k$ argümanlı bir kısmi hesaplanabilir fonksiyonun tanım kümesi ise h.s. kümedir.
:::

::: lean def:cenum-ce
:::

Eski kitaplar bunlara özyinelemeli sayılabilir ya da r.e. der. F2, bir programın listeleyebildiği küme için *listelenebilir küme* sözcüğünü kullandı ve @thm:cenum-equivalent-forms bunun aynı kavram olduğunu gösterir. Tanıma göre $W_0, W_1, W_2, \dots$ bütün h.s. kümelerin bir listesidir ve her küme bu listede birçok kez yer alır. $W_e = A$ olan bir $P_e$ programı, $A$'nın elemanlarında “evet” cevabı verir, diğerlerinde cevap vermez.

Karar verilebilir her küme h.s. kümedir. Bir program $\chi_A$ gösterge fonksiyonunu hesaplıyorsa, cevap $0$ olduğunda döngüye girecek biçimde değiştirin. Yeni program tam da $A$'nın elemanlarında durur. Mathlib h.s. bir yükleme `REPred` der.

::: theorem thm:cenum-equivalent-forms (Tanımın dört biçimi)
Bir $A \subseteq \mathbb{N}$ kümesi için aşağıdakiler denktir.

1. $A$, bir kısmi hesaplanabilir fonksiyonun tanım kümesidir.
2. $A$, bir kısmi hesaplanabilir fonksiyonun görüntü kümesidir.
3. $A = \emptyset$ ya da $A$, bir tam hesaplanabilir fonksiyonun görüntü kümesidir.
4. Karar verilebilir bir $R \subseteq \mathbb{N}^2$ bağıntısı için $A = \{ x : \exists y \, R(x, y) \}$.
:::

::: lean thm:cenum-equivalent-forms
:::

Biçim 3 bir yazıcı makinedir: $f(0), f(1), f(2), \dots$ değerlerini sırayla yazan bir program tam da $A$'nın elemanlarını yazar. Elemanları herhangi bir sırayla ve birçok kez yazabilir. Biçim 4, her elemanın bir programın kontrol edebileceği bir $y$ tanığı olduğunu söyler.

::: proof
@fig:cenum-forms içindeki kare boyunca $1 \Rightarrow 4 \Rightarrow 3 \Rightarrow 2 \Rightarrow 1$ gösteririz.

($1 \Rightarrow 4$) $A = W_e$ olsun. @exr:murec-graph gereğince ancak ve ancak $\exists s \, T(e, x, s)$ ise $x \in W_e$ olur ve Kleene $T$ yüklemi ilkel özyinelemelidir (@thm:murec-normal-form). $R(x, s) = T(e, x, s)$ alın.

($4 \Rightarrow 3$) $A \ne \emptyset$ olsun ve $a \in A$ seçin. Şunu tanımlayın:
$$ f(z) = \begin{cases} \pi_1(z) & \text{eğer } R(\pi_1(z), \pi_2(z)), \\ a & \text{aksi hâlde.} \end{cases} $$
O zaman $f$ tam ve hesaplanabilirdir ve bütün değerleri $A$'dadır. $x \in A$ ve tanık $y$ ise $f(\pi(x, y)) = x$ olur. Demek ki $A$, $f$'nin görüntü kümesidir.

($3 \Rightarrow 2$) Tam bir fonksiyon kısmi bir fonksiyondur ve $\emptyset$, hiçbir yerde tanımlı olmayan fonksiyonun görüntü kümesidir.

($2 \Rightarrow 1$) $A$, $\varphi_e$'nin görüntü kümesi olsun. Bir program $x$ girdisinde $z = 0, 1, 2, \dots$ değerlerini sırayla dener ve $z = \pi(u, t)$ yazar. $P_e$'yi $u$ üzerinde $t$ adım çalıştırır ve çalışma $x$ çıktısıyla duruyorsa durur. Program ancak ve ancak bir $u$ için $\varphi_e(u) = x$ ise durur, yani tanım kümesi $A$'dır.
:::

::: figure fig:cenum-forms {fig=f5-cenum-forms width=0.9}
Bir h.s. kümenin dört biçimi ve aralarındaki @thm:cenum-equivalent-forms ispatları. Her ok, bir biçimin tanımını sonraki biçimin tanımına çeviren yapıyı adlandırır.
:::

$2 \Rightarrow 1$ ispatı, Bölüm 6'da yapıldığı gibi $(u, t)$ ikilileri üzerinde dönüşümlü yürütme yapar. Listenin sırası bu yolda kaybolur. @fig:cenum-opening içinde $P_{10}$ programı $10$ girdisinde hemen durur, bu yüzden $10$, $9$'dan önce gelir. Sonsuz bir kümeyi artan sırayla yazan bir program o kümeye karar verirdi (@exr:cenum-squares), bu yüzden $K$ için böyle bir liste yoktur.

H.s. kümeler “ve”, “veya”, $\exists$ ve sınırlı $\forall$ altında kapalıdır, ama değilleme ya da sınırsız $\forall$ altında kapalı değildir.

::: proposition prop:cenum-union (Birleşim, kesişim ve ters görüntüler altında kapalılık)
$A$ ve $B$ h.s. ise $A \cup B$ ve $A \cap B$ de h.s.'dir. $f$ tam ve hesaplanabilir, $B$ h.s. ise $f^{-1}(B)$ h.s.'dir. Özellikle $A \le_m B$ ve $B$ h.s. ise $A$ h.s.'dir.
:::

::: proof
$A = W_a$ ve $B = W_b$ olsun. $A \cap B$ için $x$ üzerinde önce $P_a$'yı, sonra $P_b$'yi çalıştırın. $A \cup B$ için $P_a$ ve $P_b$'yi $x$ üzerinde birer adımla sırayla çalıştırın ve çalışmalardan biri durur durmaz durun. $f^{-1}(B)$ için $f(x)$'i hesaplayın ve $P_b$'yi onun üzerinde çalıştırın. Bir indirgeme böyle bir $f$'dir (@def:rice-many-one).
:::

::: lean prop:cenum-union
:::

::: proposition prop:cenum-projection (İzdüşüm)
$R \subseteq \mathbb{N}^2$ h.s. ise $\{ x : \exists y \, R(x, y) \}$ h.s.'dir.
:::

::: proof
$1 \Rightarrow 4$ ispatı ikililerden oluşan kümeler için de işler, bu yüzden karar verilebilir bir $Q$ için $R(x, y) \iff \exists s \, Q(x, y, s)$ olur. O zaman $\exists y \, R(x, y) \iff \exists z \, Q(x, \pi_1(z), \pi_2(z))$ ve $x$ ile $z$ için $Q(x, \pi_1(z), \pi_2(z))$ bağıntısı karar verilebilirdir. Biçim 4 uygulanır.
:::

::: lean prop:cenum-projection
:::

Bir tanık üzerindeki arama kümeyi h.s. tutar, ama bir karşı örnek için bütün $y$ değerleri üzerindeki arama tutmaz; bunu @sec:cenum-rice-shapiro kısmında görürüz. @exr:murec-graph gereğince, bir kısmi hesaplanabilir fonksiyonun tanım kümesi ve grafiği h.s.'dir. Tersine, grafiği h.s. olan bir fonksiyon hesaplanabilirdir (@exr:cenum-graph).

::: check chk:cenum-sets
1. $P_e$ programının bir $\mathrm{halt}$ komutu içermesini sağlayan $e$ değerlerinin kümesi h.s. midir?
2. Görüntü kümesi $K$ olan bir tam hesaplanabilir fonksiyon verin.
3. $4 \Rightarrow 3$ ispatı neden bir $a \in A$ elemanına ihtiyaç duyar?
:::
