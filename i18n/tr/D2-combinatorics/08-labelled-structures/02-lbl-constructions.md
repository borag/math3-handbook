---
title: Etiketli yapılar
source: content/D2-combinatorics/08-labelled-structures/02-lbl-constructions.md
source_hash: "f6fcfd82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'deki çarpım iki nesneyi yan yana koyar. Etiketli nesnelerde bu, iki tane 1 etiketi, iki tane 2 etiketi vb. taşıyan bir nesne verir ve bu, $[n]$ üzerinde bir nesne değildir. Etiketli çarpım ise etiketleri paylaştırır ve D1, bu çarpımın serilerdeki karşılığını zaten bulmuştu. Bu kısım etiketli çarpımı tanımlar ve dizileri, kümeleri ve devirleri ondan kurar.

## Etiketli çarpım

::: definition def:lbl-labelled-product (Etiketli çarpım) {lean="none: this library has only the counting sequence of the labelled product, not the class of the pairs"}
$\mathcal{A}$ ve $\mathcal{B}$ etiketli sınıflar olsun ve $\alpha \in \mathcal{A}_k$, $\beta \in \mathcal{B}_m$ olsun. $\alpha$ ile $\beta$'nın bir etiketli çarpımı, $(\iota_S(\alpha), \iota_T(\beta))$ ikilisidir; burada $S$ ve $T$, $[k + m]$ kümesini $\lvert S \rvert = k$ ve $\lvert T \rvert = m$ olan iki kümeye ayırır. $\mathcal{A}$ ve $\mathcal{B}$ nesnelerinin bütün etiketli çarpımlarından oluşan ve büyüklüğü $k + m$ alınan $\mathcal{A} \star \mathcal{B}$ sınıfına **etiketli çarpım** (labelled product) denir.
:::

$\alpha$ ile $\beta$'nın bir etiketli çarpımı $[k + m]$ üzerinde bir nesnedir, bu yüzden $\mathcal{A} \star \mathcal{B}$ bir etiketli sınıftır. @fig:lbl-relabel, büyüklüğü 3 olan bir devirli permütasyon ile büyüklüğü 2 olan bir ayrıtın çarpımlarından birini gösteriyor.

::: figure fig:lbl-relabel {fig=d2-lbl-relabel width=0.9}
Bir etiketli çarpım. Solda, her biri kendi renginde, $[3]$ üzerinde bir devir ve $[2]$ üzerinde bir ayrıt var. $\{2, 4, 5\}$ etiketleri devre, $\{1, 3\}$ etiketleri ayrıta gider ve her parçada sıra korunur. Sağda çarpım, yani $[5]$ üzerinde bir nesne var. Devrin kümesini seçmenin öteki 9 yolu öteki 9 çarpımı verir.
:::

::: theorem thm:lbl-product (Etiketli çarpım)
$\mathcal{A}$ ve $\mathcal{B}$ etiketli sınıflar olsun. O zaman $\mathcal{A} \star \mathcal{B}$ sınıfının üstel üreteç fonksiyonu $A(x) B(x)$'tir. Sayma dizisi şudur:
$$ c_n = \sum_{k=0}^{n} \binom{n}{k} a_k b_{n-k} . $$ {#eq:lbl-product}
:::

::: proof
Bir etiketli çarpım, ilk parçasının etiket kümesi olarak $S$'yi, iki parçasının indirgemeleri olarak da $\alpha$ ile $\beta$'yı belirler. Bu yüzden farklı $(\alpha, \beta, S)$ üçlüleri farklı çarpımlar verir. $\lvert \alpha \rvert = k$ ve $\lvert \beta \rvert = n - k$ için $S$'nin $\binom{n}{k}$ seçimi vardır ve bu, @eq:lbl-product eşitliğini verir. @prop:gf-binomial-convolution gereğince $c_n$ dizisinin üstel üreteç fonksiyonu $A(x) B(x)$'tir.
:::

::: lean thm:lbl-product
:::

Çarpım izomorfizma farkıyla birleşmeli olmalıdır. $k$ nesnenin çarpımı etiketleri sabit bir sırayla $k$ kümeye paylaştırır ve $k$ sınıfın çarpımının serisi $A_1(x) \cdots A_k(x)$'tir. Kavanozların sınıfı $\mathcal{U}$ ile çarpım, üzerinde hiçbir yapı olmayan bir etiket kümesi ekler. Örneğin bir permütasyon, bir etiket kümesi üzerindeki bir düzensiz sıralama ile sabit noktalardan oluşan bir kavanozdur, yani $\mathcal{P} \cong \mathcal{D} \star \mathcal{U}$. Bu, D1'in düzensiz sıralamalar için kullandığı $1/(1 - x) = D(x) \exp x$ denklemidir.

## Diziler

$\mathcal{A}$, $a_0 = 0$ olan bir etiketli sınıf olsun. $\operatorname{SEQ}_k(\mathcal{A})$ sınıfı, $k$ çarpanlı $\mathcal{A} \star \dots \star \mathcal{A}$ çarpımıdır ve $\operatorname{SEQ}(\mathcal{A})$, bu sınıfların bütün $k \ge 0$ üzerinden toplamıdır. @thm:lbl-product gereğince serisi, etiketsiz dizilerde olduğu gibi $\sum_k A(x)^k = 1/(1 - A(x))$'tir. @thm:smb-sequence içindeki gibi $a_0 = 0$ koşulu, toplamı her büyüklükte sonlu yapar.

Tek satırlı gösterimdeki permütasyonlar atomların dizileridir. Gerçekten, $\operatorname{SEQ}_n(\mathcal{Z})$ sınıfının, $1, \dots, n$ etiketlerini bir sıradaki $n$ atoma koymanın her yolu için bir nesnesi vardır ve $1/(1 - x)$, $\mathcal{P}$'nin serisidir. Boş olmayan kavanozların $\mathcal{U}_{\ge 1}$ sınıfının serisi $\exp x - 1$'dir ve $\operatorname{SEQ}(\mathcal{U}_{\ge 1})$, sıralı küme bölüntülerinin, yani $[n]$ kümesinin verilmiş bir sırayla dizilen bloklara bölüntülerinin sınıfıdır. Bunların serisi şudur:
$$ \frac{1}{1 - (\exp x - 1)} = \frac{1}{2 - \exp x} , $$ {#eq:lbl-fubini}
ve $n \le 5$ için sayıları $1, 1, 3, 13, 75, 541$'dir. Bunlar [Fubini sayıları]{.idx}dır, yani D1'deki $\operatorname{Sur}(n, k)$ örten fonksiyon sayılarının $k$ üzerinden toplamlarıdır.

## Kümeler ve devirler

$\operatorname{SEQ}_k(\mathcal{A})$ sınıfının nesnelerinin bir birinci parçası, bir ikinci parçası vb. vardır. Birçok yapının parçaları ise sırasızdır; örneğin bir permütasyonun devirleri ya da bir küme bölüntüsünün blokları.

::: definition def:lbl-set-construction (Etiketli kümeler ve devirler) {lean="none: this library has only the counting sequences of the set and cycle constructions, not the classes of objects"}
$\mathcal{A}$, $a_0 = 0$ olan bir etiketli sınıf olsun ve $k \ge 0$ olsun. $\operatorname{SEQ}_k(\mathcal{A})$ sınıfının bir $(\gamma_1, \dots, \gamma_k)$ nesnesinin parçaları $\gamma_1, \dots, \gamma_k$'dır.

1. $\operatorname{SET}_k(\mathcal{A})$ sınıfı, bu nesnelerin parçalarının $\{\gamma_1, \dots, \gamma_k\}$ kümelerinden oluşur. Bu sınıfların $k \ge 0$ üzerinden toplamı olan $\operatorname{SET}(\mathcal{A})$ sınıfına **küme yapısı** (set construction) denir.
2. $k \ge 1$ için $\operatorname{CYC}_k(\mathcal{A})$ sınıfı, döndürme farkıyla alınan $\operatorname{SEQ}_k(\mathcal{A})$ nesnelerinden oluşur; yani $(\gamma_1, \dots, \gamma_k)$ ile $(\gamma_{j+1}, \dots, \gamma_k, \gamma_1, \dots, \gamma_j)$ aynı devri verir. Bu sınıfların $k \ge 1$ üzerinden toplamı olan $\operatorname{CYC}(\mathcal{A})$ sınıfına **etiketli devir yapısı** (labelled cycle construction) denir.
:::

Bir etiketli nesnenin parçalarının etiket kümeleri kesişmez ve $a_0 = 0$ olduğu için her biri boş değildir. Bu yüzden parçalar $k$ farklı nesnedir. Sonraki teoremin dayandığı olgu budur ve bu olgu, iki parçanın eşit olabildiği etiketsiz nesnelerde geçersizdir.

::: theorem thm:lbl-set-cycle (Kümeler ve devirler) {lean="none: needs `exp` and `log` of power series under `subst` (no `log` in Mathlib)"}
$\mathcal{A}$, $a_0 = 0$ olan bir etiketli sınıf olsun. O zaman
$$ \operatorname{SET}_k(\mathcal{A})(x) = \frac{A(x)^k}{k!} , \qquad \operatorname{CYC}_k(\mathcal{A})(x) = \frac{A(x)^k}{k} , $$
ve dolayısıyla
$$ \operatorname{SET}(\mathcal{A})(x) = \exp A(x) , \qquad \operatorname{CYC}(\mathcal{A})(x) = \log \frac{1}{1 - A(x)} . $$ {#eq:lbl-set-cycle}
:::

::: proof
$\{\gamma_1, \dots, \gamma_k\}$, $\operatorname{SET}_k(\mathcal{A})$ sınıfının bir nesnesi olsun. Parçaları $k$ farklı nesnedir, bu yüzden $\operatorname{SEQ}_k(\mathcal{A})$ sınıfının tam $k!$ dizisi, parçaların her sıralaması için bir tane olmak üzere, bu nesneyi verir. Bu dizilerin hepsinin büyüklüğü aynıdır. Böylece $\operatorname{SET}_k(\mathcal{A})$ sınıfının her büyüklükteki nesne sayısı, $\operatorname{SEQ}_k(\mathcal{A})$ sınıfınınkinin $1/k!$ katıdır ve serisi $A(x)^k/k!$'dir.

Bir devir için, $0 < j < k$ olmak üzere $j$ adımlık bir döndürme $\gamma_1$ parçasını başka bir yere taşır. Yeni dizinin birinci yerinde farklı bir parça vardır, bu yüzden yeni dizi farklı bir dizidir. Böylece her devri tam $k$ dizi verir ve $\operatorname{CYC}_k(\mathcal{A})$ sınıfının serisi $A(x)^k/k$'dır. $k$ üzerinden toplamlar, $A$ yerine $A(x)$ konmuş @eq:smb-exp-log serileridir.
:::

@fig:lbl-dictionary, etiketli yapıları Bölüm 7'nin etiketsiz yapılarının yanına koyar. Toplam ve dizinin işlemleri iki sütunda da aynıdır. Bölüm 7'deki çoklu küme ve devir, tekrar eden nesneler için $B(x^k)$ serilerine gerek duyar. Etiketli sütunda hiçbir nesne tekrar etmez ve yalnızca $k = 1$ terimi kalır.

::: figure fig:lbl-dictionary {fig=d2-lbl-dictionary width=1.0}
İki sözlük yan yana. Her satır bir yapının adını verir; etiketsiz sütunda sıradan üreteç fonksiyonlar üzerindeki işlem, etiketli sütunda üstel üreteç fonksiyonlar üzerindeki işlem yer alır. Etiketli işlemler, etiketsiz işlemlerin $k = 1$ terimleridir ve iki sütunda da renklidir.
:::

## İlk örnekler

Sözlük, @sec:lbl-classes içindeki sınıfların serilerini atomdan elde eder.

1. $n$ büyüklüğünde bir kavanoz $n$ atomdan oluşan bir kümedir, yani $\mathcal{U} = \operatorname{SET}(\mathcal{Z})$ ve $U(x) = \exp x$.
2. Bir devirli permütasyon, atomlardan oluşan bir devirdir, yani $\mathcal{K} = \operatorname{CYC}(\mathcal{Z})$ ve $K(x) = \log \frac{1}{1 - x}$.
3. [[cycle-decomposition|Devir ayrışımı]] ve onun tekliği (@thm:cycle-decomposition-unique) gereğince bir permütasyon, devirlerinin kümesidir. Yani $\mathcal{P} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{Z}))$ ve @lem:smb-exp-log gereğince $\exp \log \frac{1}{1 - x} = \frac{1}{1 - x}$.
4. Bir küme bölüntüsü, boş olmayan kavanozlardan, yani bloklarından oluşan bir kümedir. Yani $\mathcal{S} = \operatorname{SET}(\mathcal{U}_{\ge 1})$ ve şu eşitlik vardır:
$$ \sum_{n \ge 0} B_n \frac{x^n}{n!} = \exp \bigl( \exp x - 1 \bigr) . $$ {#eq:lbl-bell-egf}

@eq:lbl-bell-egf serisi, D1'deki @exr:gf-bell-egf alıştırmasının terim terim bulduğu toplamdır; burada tek satırda elde edildi. @lem:smb-exp-log lemmasının 2. maddesi gereğince türevi $\exp x \exp(\exp x - 1)$'dir ve katsayılar, D1'deki $B_{n+1} = \sum_k \binom{n}{k} B_k$ indirgeme bağıntısını verir.

::: check chk:lbl-constructions
1. $\mathcal{Z} \star \mathcal{K}$ sınıfının büyüklüğü 5 olan kaç nesnesi vardır ve bunlar nelerdir?
2. @eq:lbl-fubini ile $[4]$ kümesinin sıralı küme bölüntülerinin sayısını hesaplayın ve bunu $\sum_k \operatorname{Sur}(4, k)$ olarak kontrol edin.
3. Tam 2 devri olan permütasyonları bir yapıyla betimleyin ve $n = 4$ için sayılarını bulun.
:::
