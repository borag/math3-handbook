---
title: Genişleme ZFC'yi sağlar
source: content/F9-forcing/05-forcing-theorem/06-fnam-zfc.md
source_hash: "dc2f93d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\dot{c}$, yeni $c \subseteq \omega$ kümesinin adı olsun ve $\varphi(n)$ şunu söylesin: “$n$ çifttir ve $n \in \dot{c}$”. $\{n : \varphi(n) \text{ şurada doğrudur: } M[G]\}$ kümesi $M[G]$'de midir? $M$'de bu küme için bir ad varsa öyledir. $\{(\check{n}, p) : p \Vdash \varphi(\check{n})\}$ kümesini alırız. Zorlama teoremi, bunun $M$'nin bir elemanı olduğunu ve değerinin doğru olduğunu söyler. Bu kısım aynı şeyi ZFC'nin her aksiyomu için yapar.

## Her aksiyom için bir ad

::: theorem thm:fnam-zfc (Jenerik genişlemede ZFC)
1. $M$, ZFC'nin sayılabilir geçişken bir modeli, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun. O zaman $M[G]$, ZFC'nin sayılabilir geçişken bir modelidir.
2. ZFC aksiyomlarının her sonlu $\Delta$ listesi için ZFC aksiyomlarının öyle bir sonlu $\Lambda$ listesi vardır ki ZFC şunu ispatlar. $M$, $\Lambda$'nın sayılabilir geçişken bir modeli, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun. O zaman $\Delta$'nın bütün cümleleri $M[G]$'de doğrudur.
:::

*İspatın planı.* @thm:fnam-extension gereğince $M[G]$ sayılabilir ve geçişkendir. Bu yüzden @prop:absm-axiom-tests bize her aksiyom için hangi kümenin $M[G]$'de olması gerektiğini söyler. Bir küme için $M$'de bir ad verdiğimiz anda o küme $M[G]$'dedir. Aksiyomların çoğunda ad, koşulu $\mathbb{1}$ olan girişlerden oluşur ve değeri fazla büyük olabilir. Erkenden ispatladığımız ayırma aksiyomu sonra bu değeri küçültür. @fig:fnam-comprehension, ayırma aksiyomu için kullanılan adı gösterir. Bu adın girişlerindeki koşullar zorlama bağıntısıyla bulunur.

::: figure fig:fnam-comprehension {fig=f9-fnam-comprehension width=0.8}
Bir $\varphi$ formülünün $\{\sigma_G, \rho_G, \pi_G\}$ kümesinden seçtiği $B$ alt kümesinin adı. Her satır, tanım kümesinden bir addır. Bir satırın renkli parçası, “bu adın değeri $\tau_G$'dedir ve $\varphi$ özelliğini taşır” önermesini zorlayan koşulların kümesidir. Yeni adın girişleri, bir satır ile onun renkli parçasındaki bir koşuldan oluşan ikililerdir. Jenerik filtre birinci ve üçüncü satırın renkli parçalarıyla kesişir, bu yüzden $B$'nin elemanları $\sigma_G$ ve $\pi_G$'dir.
:::

::: proof
*Genişleme ve temel aksiyomları.* Boş olmayan her geçişken kümede doğrudurlar.

*Çiftleme.* $\sigma, \tau \in M^{\mathbb{P}}$ adları için $\operatorname{up}(\sigma, \tau) = \{(\sigma, \mathbb{1}), (\tau, \mathbb{1})\}$ adı $M$'dedir ve değeri $\{\sigma_G, \tau_G\}$ kümesidir.

*Ayırma.* $\varphi(x, \bar{y})$ bir formül, $\tau, \bar{\rho}$ da $M^{\mathbb{P}}$'de adlar olsun ve $B = \{x \in \tau_G : \varphi(x, \bar{\rho}_G) \text{ şurada doğrudur: } M[G]\}$ olsun. $B \in M[G]$ olduğunu göstermemiz gerekir. Şu kümeyi alalım:
$$ \nu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash \sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})\} . $$ {#eq:fnam-separation}
@thm:fnam-definability ve $M$'deki ayırma aksiyomu gereğince $\nu \in M$ olur ve $\nu$ bir addır. $\nu_G = B$ olduğunu gösterelim. $\nu_G$'nin bir elemanı, $(\sigma, p) \in \nu$ ve $p \in G$ olmak üzere $\sigma_G$'dir. Zorlamanın tanımı gereğince $\sigma_G \in \tau_G$ ve $\varphi(\sigma_G, \bar{\rho}_G)$, $M[G]$'de doğrudur. Bu yüzden $\sigma_G \in B$ olur. Tersine, $B$'nin bir elemanı, en az bir $\sigma \in \operatorname{dom}(\tau)$ için $\sigma_G$'dir. @thm:fnam-truth gereğince bir $p \in G$ koşulu $\sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})$ formülünü zorlar. Bu yüzden $(\sigma, p) \in \nu$ ve $\sigma_G \in \nu_G$ olur.

*Birleşim.* $\tau \in M^{\mathbb{P}}$ için $\nu = \{(\rho, \mathbb{1}) : \rho \in \operatorname{dom}(\sigma) \text{, en az bir şu ad için: } \sigma \in \operatorname{dom}(\tau)\}$ olsun. $y \in x \in \tau_G$ ise $\sigma \in \operatorname{dom}(\tau)$ olmak üzere $x = \sigma_G$ ve $\rho \in \operatorname{dom}(\sigma)$ olmak üzere $y = \rho_G$ olur. Bu yüzden $\bigcup \tau_G \subseteq \nu_G$ olur.

*Kuvvet kümesi.* $\tau \in M^{\mathbb{P}}$ olsun ve $S$, $\operatorname{dom}(\tau) \times \mathbb{P}$ kümesinin $M$'de olan bütün alt kümelerinin kümesi olsun. $M$'deki kuvvet kümesi aksiyomu gereğince $S$, $M$'dedir ve elemanları adlardır. $\nu = S \times \{\mathbb{1}\}$ olsun. İddiamız, $\nu_G$'nin $x \subseteq \tau_G$ olan her $x \in M[G]$ kümesini içerdiğidir. $\rho \in M^{\mathbb{P}}$ olmak üzere $x = \rho_G$ olsun ve şu kümeyi alalım:
$$ \mu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash \sigma \in \rho\} . $$ {#eq:fnam-power}
O zaman $\mu \in S$ ve $\mu_G \subseteq \rho_G$ olur. $y \in x$ ise $y \in \tau_G$ olur, bu yüzden $\sigma \in \operatorname{dom}(\tau)$ olmak üzere $y = \sigma_G$'dir. @thm:fnam-truth gereğince bir $p \in G$ koşulu $\sigma \in \rho$ formülünü zorlar, bu yüzden $y \in \mu_G$ olur. Dolayısıyla $x = \mu_G \in \nu_G$ olur. $\rho$ adı $M$'nin herhangi bir yerinde olabilir. Aynı kümenin yeni adı olan $\mu$ ise sabit $S$ kümesindedir.

*Yerine koyma.* $\varphi(x, y, \bar{z})$ bir formül, $\tau, \bar{\rho}$ da $M^{\mathbb{P}}$'de adlar olsun. Her $x \in \tau_G$ için, $\varphi(x, y, \bar{\rho}_G)$ formülünü $M[G]$'de doğru yapan tek bir $y \in M[G]$ bulunduğunu varsayalım. $M$'de çalışırız. $\sigma \in \operatorname{dom}(\tau)$ ve $p \in \mathbb{P}$ için $\alpha(\sigma, p)$, en az bir $\pi \in V_\alpha$ adı $p \Vdash \varphi(\sigma, \pi, \bar{\rho})$ koşulunu sağlayacak şekildeki en küçük $\alpha$ ordinali olsun; böyle bir ad yoksa $\alpha(\sigma, p) = 0$ olsun. $M$'deki yerine koyma aksiyomu gereğince bu ordinallerin bir $\gamma$ üst sınırı vardır. $S$, $V_\gamma$'daki bütün adların kümesi olsun; burada $V_\gamma$, $M$'de okunur. $\nu = S \times \{\mathbb{1}\}$ olsun.

Şimdi $x \in \tau_G$ olsun, $\sigma \in \operatorname{dom}(\tau)$ olmak üzere $x = \sigma_G$ olsun ve $y = \pi_G$ ona karşılık gelen küme olsun. Bir $p \in G$ koşulu $\varphi(\sigma, \pi, \bar{\rho})$ formülünü zorlar. Bu yüzden $p \Vdash \varphi(\sigma, \pi', \bar{\rho})$ olacak şekilde bir $\pi' \in S$ adı vardır. O zaman $\varphi(x, \pi'_G, \bar{\rho}_G)$, $M[G]$'de doğrudur ve böyle olan yalnız bir küme, yani $y$, bulunduğu için $\pi'_G = y$ olur. Bu yüzden $y \in \nu_G$ olur.

*Sonsuzluk.* $\omega \in M \subseteq M[G]$ olur.

*Seçim.* $\tau \in M^{\mathbb{P}}$ olsun. Önce $M[G]$'nin, bir $\alpha$ ordinali üzerinde tanımlı ve $\tau_G$'nin bütün elemanlarını değer olarak alan bir $f$ fonksiyonu içerdiğini gösterelim. $M$'deki seçim aksiyomu gereğince $M$'de bir $\operatorname{dom}(\tau) = \{\sigma_\xi : \xi < \alpha\}$ listesi vardır. Şu adı alalım:
$$ \dot{f} = \{(\operatorname{op}(\check{\xi}, \sigma_\xi), \mathbb{1}) : \xi < \alpha\} . $$ {#eq:fnam-choice}
Değeri $f = \{(\xi, (\sigma_\xi)_G) : \xi < \alpha\}$ fonksiyonudur ve $\tau_G$'nin her elemanı bir $(\sigma_\xi)_G$'dir. Şimdi $A \in M[G]$, boş olmayan kümelerden oluşan bir küme olsun ve $\bigcup A$ için böyle bir $f$ alalım. $x \in A$ için, $f(\xi) \in x$ olan en küçük $\xi$ ile $h(x) = f(\xi)$ olsun. O zaman $h$ bir seçim fonksiyonudur ve ispatlamış olduğumuz aksiyomlar gereğince $h \in M[G]$ olur.

*Madde 2.* $\Delta$'nın bir $\delta$ aksiyomu için verilen ispata bakalım. Bu ispat sonlu bir metindir. $M$'de sonlu sayıda aksiyom kullanır. Bunların bazıları adları, değerleri ve atomik formüller için $\Vdash^*$ bağıntısını tanımlayan özyinelemelere yarar. Başkaları, geçen sonlu sayıdaki formül için zorlama teoremindeki yoğun kümeleri verir. Geri kalanlar yukarıda kurulan kümeleri verir. Bütün $\delta \in \Delta$ aksiyomları için bütün bu aksiyomları $\Lambda$'ya koyalım. O zaman adlar, değerler ve $M[G]$, $\Lambda$'nın her geçişken $M$ modeli için anlamlıdır, çünkü $\Lambda$ bunların özyinelemeleri için gereken aksiyomları içerir.
:::

$M[G]$'deki ayırma aksiyomunun ispatı, $M$'deki ayırma aksiyomunu ve zorlama teoremini kullanır. Yerine koyma aksiyomunun ispatı $M$'deki yerine koyma aksiyomunu kullanır ve $M$'deki seçim aksiyomunu yalnızca seçim aksiyomunun ispatı kullanır. Bu yüzden $M$, ZF'nin bir modeliyse $M[G]$ de ZF'nin bir modelidir.

::: pitfall
Madde 2'de $\Lambda$ listesi $\Delta$'dan daha uzundur. $M[G]$'de ayırma aksiyomunun bir durumunu elde etmek için $M$'de, $\varphi$ yerine “$p \Vdash^* \varphi(\bar{\tau})$” formülüyle, başka durumlarını kullanırız. Bu yüzden ispatladığımız şey “$\Delta$'nın bir modelinin, $\Delta$'nın modeli olan bir genişlemesi vardır” değildir.
:::

Artık ZFC'nin bütün teoremlerini $M[G]$'de kullanabiliriz. Örneğin @ex:fnam-cohen-name içindeki $c$ kümesinin $M[G]$'de bir tümleyeni, bir karakteristik fonksiyonu ve $\mathcal{P}(\omega)$ içinde bir yeri vardır ve bunların adlarını aramayız.

## Farklı kısmi sıralı kümeler, aynı genişleme

Bir yoğun gömme, jenerik filtreleri bir kısmi sıralı kümeden öbürüne taşır (@lem:fpos-dense-embedding). O zaman genişlemeler aynı kümedir.

::: proposition prop:fnam-dense-embedding (Yoğun gömmeler ve genişlemeler)
$\mathbb{P}, \mathbb{Q} \in M$ zorlama kısmi sıralı kümeleri olsun ve $i: \mathbb{P} \to \mathbb{Q}$, $i \in M$ olan bir yoğun gömme olsun.

1. $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerikse ve $H = \{q \in \mathbb{Q} : i(p) \le q \text{, en az bir şu koşul için: } p \in G\}$ ise $M[G] = M[H]$ olur.
2. $H$, $\mathbb{Q}$ üzerinde $M$'ye göre jenerikse ve $G = i^{-1}[H]$ ise $M[G] = M[H]$ olur.

Bu yüzden $\mathbb{P}$ ve $\mathbb{Q}$, $M$'nin aynı jenerik genişlemelerini verir.
:::

::: proof
*Madde 1.* @lem:fpos-dense-embedding gereğince $H$, $\mathbb{Q}$ üzerinde $M$'ye göre jeneriktir ve ZF'nin $M$'yi içeren geçişken bir modeli, $G$'yi ancak ve ancak $H$'yi içeriyorsa içerir. $M[G]$ kümesi, $M \subseteq M[G]$ ve $G \in M[G]$ olan, ZF'nin geçişken bir modelidir. Bu yüzden $H \in M[G]$ olur ve @thm:fnam-extension teoreminin 4 numaralı maddesi $M[H] \subseteq M[G]$ verir. Aynı biçimde $M[G] \subseteq M[H]$ olur.

*Madde 2.* @lem:fpos-dense-embedding lemmasının 3 numaralı maddesi gereğince $G$ jeneriktir ve $H$, madde 1'in $G$'den elde ettiği filtredir.
:::

Örneğin bir $\mathbb{P}$ kısmi sıralı kümesi ile onun $M$'de hesaplanan Boole tamlamasının sıfırdan farklı elemanları aynı jenerik genişlemeleri verir. $2^{<\omega}$'daki diziler ile $\operatorname{Fn}(\omega, 2)$'deki koşullar da aynı genişlemeleri verir. Bu yüzden, çalışması en kolay olan kısmi sıralı kümeyi seçeriz.

::: check chk:fnam-zfc
1. $\mathbb{P} = \{\mathbb{1}, a, b\}$, $\tau = \{(\emptyset, \mathbb{1}), (\check{1}, a)\}$ ve “$x \ne \emptyset$” formülü için, @eq:fnam-separation ile verilen $\nu$ adının girişlerini yazın.
2. Kuvvet kümesi için verilen ispatta neden $\mathbb{1} \Vdash \rho \subseteq \tau$ olan bütün $\rho$ adlarının kümesini almıyoruz?
3. Yerine koyma için verilen ispat, bu özelliği taşıyan yalnız bir küme, yani $y$, bulunduğunu nerede kullanır?
4. $M$, seçim aksiyomu olmadan ZF'nin geçişken bir modelidir. İspatın hangi adımları yine geçerlidir ve sonuç nedir?
:::
