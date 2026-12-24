---
title: Yayılmış ailelerden daha iyi bir sınıra
source: content/D7-extremal-combinatorics/07-sunflowers/03-sunf-spread.md
source_hash: "ed371fd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Erdős ve Rado sınırının ispatı, birçok üyede bulunan bir noktayı çıkarır ve bunu tekrarlar. Adımlar $w$, $w - 1$, ... çarpanlarına, yani toplamda $w!$ çarpanına mal olur. Bütün bir nokta kümesini aynı anda çıkarırsak daha iyi bir sonuç elde ederiz. Ardından rastgele bir seçim taç yaprakları bulur.

## Bağlar

::: definition def:sunf-link (Bağ)
$\mathcal{F}$ bir aile ve $S$ sonlu bir küme olsun. $S$'nin $\mathcal{F}$ içindeki *bağ*ı şu ailedir:
$$ \mathcal{F}_S = \{ A \setminus S : S \subseteq A \in \mathcal{F} \} . $$
:::

$A \mapsto A \setminus S$ dönüşümü, $S$'yi içeren üyeler üzerinde birebirdir. Bu yüzden $\lvert \mathcal{F}_S \rvert$, $\mathcal{F}$'nin $S$'yi içeren üyelerinin sayısıdır. $w$-düzgün bir $\mathcal{F}$ ailesi için $\mathcal{F}_S$ bağı $(w - \lvert S \rvert)$-düzgündür. Bağın $r$ taç yapraklı ve $K$ çekirdekli bir ayçiçeği varsa, $\mathcal{F}$'nin de $r$ taç yapraklı ve $K \cup S$ çekirdekli bir ayçiçeği vardır: kümelerinin her birine $S$'yi ekleyin.

@def:kkc-spread tanımından hatırlayın: boş olmayan sonlu bir $\mathcal{H}$ ailesi, her sonlu $T$ kümesi için üyelerin en çok $\tau^{\lvert T \rvert}$ kadarlık bir payı $T$'yi içeriyorsa $\tau$-yayılmıştır. D4'te bu, her üyeye aynı olasılığı veren bir [[spread-measure]] olarak geçer. $\tau < 1$ için bu, büyük $T$ kümelerinin az sayıda üyede bulunduğu anlamına gelir. Örneğin her birinde $m$ nokta olan $w$ ayrık blok ve her blokta tek bir noktası olan bütün $m^w$ kümeyi alın. Her blokta en çok bir noktası olan bir $T$ kümesi, üyelerin $m^{-\lvert T \rvert}$ kadarlık payında bulunur; diğer bütün kümeler ise hiçbir üyede bulunmaz. Demek ki bu aile $\frac 1m$-yayılmıştır.

::: lemma lem:sunf-spread-link (Yayılmış bir bağ)
$\kappa > 0$ ve $w \ge 1$ olsun; $\mathcal{F}$, $\kappa^w$'den fazla üyesi olan sonlu, $w$-düzgün bir aile olsun. O zaman $\lvert S \rvert < w$ olan öyle bir $S$ kümesi vardır ki $\mathcal{F}_S$ bağı boş değildir ve $\frac{1}{\kappa}$-yayılmıştır.
:::

::: proof
$\mathcal{F}$'nin üyelerinin, şu koşulu sağlayan bütün $S$ alt kümelerine bakalım:
$$ \lvert \mathcal{F}_S \rvert \ge \kappa^{-\lvert S \rvert} \, \lvert \mathcal{F} \rvert . $$ {#eq:sunf-heavy}
Boş küme bunlardan biridir. $S$, bunların içinde nokta sayısı en büyük olan bir küme olsun. $\lvert \mathcal{F} \rvert > 0$ olduğundan $\mathcal{F}_S$ bağı boş değildir. $\lvert S \rvert = w$ ise $S$ bir üyedir ve $\mathcal{F}_S = \{\emptyset\}$ olur. Ama @eq:sunf-heavy eşitsizliğinin sağ tarafı $\kappa^{-w} \lvert \mathcal{F} \rvert > 1$ olur, bu bir çelişkidir. Demek ki $\lvert S \rvert < w$.

Şimdi $T$ boş olmayan sonlu bir küme olsun. $T$, $S$ ile kesişiyorsa ya da $\mathcal{F}$'nin hiçbir üyesi $S \cup T$ kümesini içermiyorsa, $\mathcal{F}_S$'nin hiçbir üyesi $T$'yi içermez. Aksi hâlde $\mathcal{F}_S$'nin $T$'yi içeren üyelerinin sayısı $\lvert \mathcal{F}_{S \cup T} \rvert$ olur. $S \cup T$ kümesi $S$'den büyüktür, bu yüzden @eq:sunf-heavy onun için sağlanmaz. Buradan şu çıkar:
$$ \lvert \mathcal{F}_{S \cup T} \rvert < \kappa^{-\lvert S \rvert - \lvert T \rvert} \, \lvert \mathcal{F} \rvert \le \kappa^{-\lvert T \rvert} \, \lvert \mathcal{F}_S \rvert . $$
$T = \emptyset$ için pay 1'dir ve buna izin vardır.
:::

::: example ex:sunf-link (Dokuz üçlü)
$\mathcal{F}$, şu dokuz üyesi olan aile olsun:
$$ 123, \; 124, \; 125, \; 126, \; 127, \; 147, \; 345, \; 367, \; 456 , $$
ve $\kappa = 2$ olsun. $9 > 2^3$ olduğundan lemma uygulanabilir. 2 noktalı bir küme, en az $\frac 94$ üyede, yani en az 3 üyede bulunuyorsa @eq:sunf-heavy eşitsizliğini sağlar. $12$ ikilisi beş üyede bulunur. Diğer her ikili en çok iki üyede bulunur. Bu yüzden ispat $S = \{1, 2\}$ kümesini alır ve bağ, @fig:sunf-link içindeki gibi $\{3\}, \{4\}, \{5\}, \{6\}, \{7\}$ ailesidir. Her nokta bağın üyelerinin $\frac 15 \le \frac 12$ kadarında bulunur, bu yüzden bağ $\frac 12$-yayılmıştır. $\mathcal{F}$'nin $12$ ikilisini içeren beş üyesi bir ayçiçeği oluşturur.
:::

::: figure fig:sunf-link {fig=d7-sunf-link width=1}
@ex:sunf-link örneğindeki aile. Solda: satırlar olarak dokuz üye ve sütunlar olarak $1, \dots, 7$ noktaları. İşaretli beş satır $S = \{1, 2\}$ kümesini içerir. Sağda: $S$'nin bağının beş üyesi vardır: $\{3\}, \dots, \{7\}$.
:::

## Rastgele parçalar

::: theorem thm:sunf-log-bound (Logaritmalı bir sınır)
$w \ge 1$ ve $r \ge 2$ olsun. Her birinin $w$ noktası olan ve sayısı
$$ \Big( 32 \, r \, \big( \lfloor \log_2 w \rfloor + 1 \big) \Big)^w $$ {#eq:sunf-log-bound}
değerinden fazla olan farklı kümelerden oluşan her ailenin $r$ taç yapraklı bir ayçiçeği vardır.
:::

İspat için D4'teki eşik sınırına ihtiyacımız var. $X$ sonlu bir küme ve $\mathcal{U}$, $X$'in alt kümelerinden oluşan aşikâr olmayan bir yukarı küme olsun: bir kümeyle birlikte $X$'in onu içeren daha büyük bütün alt kümelerini de içerir, boş değildir ve $\emptyset$ kümesini içermez. $X_p$, $X$'in her noktasını bağımsız olarak $p$ olasılığıyla içeren rastgele bir alt kümesi olsun. $\mathbb{P}(X_p \in \mathcal{U})$ olasılığı $p$ ile birlikte artar ve $p_c(\mathcal{U})$ kritik olasılığında $\frac 12$ olur. $\mathcal{U}$'nun minimal elemanlarının en çok $\ell$ noktası olsun. Minimal elemanların ailesi $\tau$-yayılmışsa, @cor:kkc-fknp şunu verir:
$$ p_c(\mathcal{U}) \le 16 \, \tau \, \big( \lfloor \log_2 \ell \rfloor + 1 \big) . $$ {#eq:sunf-fknp}

::: proof
Plan: yayılmış bir bağa geçelim. Her noktayı rastgele olarak $2r$ parçadan birine koyalım. Her parça en az $\frac 12$ olasılıkla bağın bir üyesini içerir, bu yüzden ortalama olarak en az $r$ parça böyledir. Parçalar ayrıktır, dolayısıyla bu, bağın $r$ ayrık üyesini verir.

*Adım 1, bağ.* $\mathcal{F}$ söz konusu aile olsun. Aile sonsuzsa, onun yerine hâlâ yeterince büyük olan sonlu bir alt ailesini alalım. $L = \lfloor \log_2 w \rfloor$ ve $\kappa = 32 r (L + 1)$ olsun. @lem:sunf-spread-link gereğince $\lvert S \rvert < w$ olan öyle bir $S$ kümesi vardır ki $\mathcal{H} = \mathcal{F}_S$ boş değildir ve $\frac 1\kappa$-yayılmıştır. $\mathcal{H}$'nin bütün üyelerinin $w' = w - \lvert S \rvert$ noktası vardır ve $1 \le w' \le w$ olur.

*Adım 2, yukarı küme.* $X$, $\mathcal{H}$'nin üyelerinin birleşimi olsun; bu sonlu bir kümedir. $\mathcal{U}$, $X$'in $\mathcal{H}$'nin bir üyesini içeren bütün alt kümelerinin ailesi olsun. Bu bir yukarı kümedir. Boş değildir ve $w' \ge 1$ olduğundan $\emptyset \notin \mathcal{U}$ olur. $\mathcal{H}$'nin bütün üyeleri aynı büyüklüktedir, bu yüzden hiçbiri bir başkasını içermez ve $\mathcal{U}$'nun minimal elemanları tam olarak $\mathcal{H}$'nin üyeleridir. @eq:sunf-fknp eşitsizliğinden, $\tau = \frac 1\kappa$ ve $\ell = w' \le w$ ile şunu buluruz:
$$ p_c(\mathcal{U}) \le \frac{16}{\kappa} \, \big( \lfloor \log_2 w' \rfloor + 1 \big) \le \frac{16 (L + 1)}{32 r (L + 1)} = \frac{1}{2r} . $$

*Adım 3, parçalar.* $X$'in her noktasını $X_1, \dots, X_{2r}$ parçalarından birine, her birine $\frac{1}{2r}$ olasılıkla ve diğer noktalardan bağımsız olarak koyalım. $i$'yi sabit tutalım. $X_i$ kümesi her noktayı bağımsız olarak $\frac{1}{2r}$ olasılıkla içerir. Bu yüzden dağılımı, $p = \frac{1}{2r} \ge p_c(\mathcal{U})$ ile $X_p$'nin dağılımıdır ve en az $\frac 12$ olasılıkla $\mathcal{H}$'nin bir üyesini içerir. $N$, bunun gerçekleştiği $i$'lerin sayısı olsun. Bir toplamın beklenen değeri, beklenen değerlerin toplamıdır; bu yüzden
$$ \mathbb{E}[N] \ge 2r \cdot \frac 12 = r . $$
Bir rastgele değişken, en az beklenen değeri kadar büyük olan bir değer alır. Demek ki $X$'in, en az $r$ parçası $\mathcal{H}$'nin bir üyesini içeren bir bölüntüsü vardır.

*Adım 4, ayçiçeği.* Böyle $r$ parça ve her birinde $\mathcal{H}$'nin bir üyesini seçelim. Bu $r$ üye boş değildir ve ayrık parçalarda bulunur, bu yüzden birbirinden farklı ve ikişer ikişer ayrıktır. $\mathcal{H}$ içinde boş çekirdekli bir ayçiçeği oluştururlar. Her birine $S$'yi eklersek, $\mathcal{F}$ içinde $r$ taç yapraklı ve $S$ çekirdekli bir ayçiçeği elde ederiz.
:::

@fig:sunf-random-parts, Adım 3'ü $r = 3$ için gösteriyor. Zor işi D4'teki teorem yapar. Bu teorem, yoğunluğu $\frac{1}{2r}$ olan rastgele bir parçanın bütün bir üyeyi içerdiğini söyler; oysa sabit tutulan bir üye bu parçada yalnızca çok küçük olan $(2r)^{-w'}$ olasılığıyla bulunur.

::: figure fig:sunf-random-parts {fig=d7-sunf-random-parts width=0.64}
36 noktanın, $r = 3$ alınarak $2r = 6$ parçaya rastgele bir bölüntüsü. Bir noktadaki rakam, o noktanın parçasının numarasıdır. Ailenin üyeleri, ızgaradaki komşu noktaların oluşturduğu 60 ikilidir. Bir parçanın içinde kalan ikililer çizgilerle birleştirilmiştir. Üç farklı parçadan üç kalın çizgi, boş çekirdekli bir ayçiçeği oluşturur.
:::

::: pitfall pit:sunf-independent-parts (Parçalar bağımsız değildir)
Tek başına her $X_i$ parçası, noktaları bağımsız olan rastgele bir kümedir. Ama farklı parçalar birbirine bağlıdır: bir nokta $X_1$ içindeyse $X_2$ içinde değildir. Bu yüzden farklı parçalara ait olayların olasılıklarını çarpamayız. İspat bunu yapmaz. Beklenen değerleri toplar ve bunun için bağımsızlık gerekmez.
:::

Teorem bütün $w \ge 1$ ve $r \ge 2$ için geçerlidir, ama küçük $w$ için Erdős ve Rado sınırından daha azını söyler. Sonraki kısım, bunun değiştiği kesin yeri bulur.

::: check chk:sunf-spread
1. $\mathcal{F}$, $[10]$ içindeki 45 ikilinin hepsinden oluşan aile olsun. Hangi $\tau$ değerleri için $\tau$-yayılmıştır?
2. @ex:sunf-link örneğinde $\kappa = 1$ alın. @lem:sunf-spread-link lemmasının ispatı hangi $S$ kümelerini seçebilir?
3. @thm:sunf-log-bound teoreminin ispatı, bağın en az bir noktası olan üyeleri olduğunu nerede kullanır?
:::
