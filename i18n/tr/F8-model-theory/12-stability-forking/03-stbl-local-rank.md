---
title: "Tek bir formülün tipleri ve rankları"
source: content/F8-model-theory/12-stability-forking/03-stbl-local-rank.md
source_hash: "6f14b05e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tam tip her formül hakkında karar verir. Bu kısımda tek bir $\varphi(x, y)$ formülünü sabit tutar ve bir tipin yalnızca $\varphi$'den söz eden parçasına bakarız. Bu parçanın kendi sayımı, kendi rankı ve kendi tanımı vardır. Üçünün de aynı koşul olduğu ortaya çıkar: $\varphi$ kararlıdır.

::: definition def:stbl-phi-type (Tek bir formülün tipleri)
$\mathfrak{M} \models T$ ve $A \subseteq M$ olsun. $A$ üzerinde bir **φ-tipi** (φ-type), $b$'ler $A$ içindeki sıralılar olmak üzere, $\varphi(x, b)$ ve $\neg \varphi(x, b)$ formüllerinden oluşan ve her sonlu alt kümesinin $\mathfrak{M}$ içinde bir çözümü olan maksimal bir $p(x)$ kümesidir. $A$ üzerindeki φ-tiplerinin kümesi $S_\varphi(A)$'dır.
:::

@prop:mtyp-realize gereğince bir φ-tipini, bir elemanter genişlemedeki bir $a$ sıralısı gerçekler. Demek ki bu tip, $A$ içindeki her $b$ için $\varphi(x, b)$ ve $\neg \varphi(x, b)$ formüllerinden tam olarak birini içerir. $p$'yi bilmek, $\varphi(x, b) \in p$ olan $A$ içindeki $b$ sıralılarının kümesini bilmektir. $A$ üzerindeki her tam tip, $A$ üzerinde tek bir φ-tipi içerir ve her φ-tipi bir tam tipin içindedir.

::: example ex:stbl-phi-types (İki tür φ-tipini saymak)
$\varphi$, $x = y$ formülü olsun ve $A$, sonsuz bir kümenin bir alt kümesi olsun. Her $b \in A$ için $x = b$'yi içeren φ-tipi vardır. Bir φ-tipi daha, bütün $b \in A$ için $x \neq b$'yi içerir. Demek ki $\lvert S_\varphi(A) \rvert = \lvert A \rvert + 1$'dir.

$\varphi$, $x < y$ ve $A = \mathbb{Q}$ olsun. Bir φ-tipi her $b$ rasyonel sayısı için $x < b$ olup olmadığını söyler. Demek ki $\mathbb{Q}$'nun bir kesimidir ve $\lvert S_\varphi(\mathbb{Q}) \rvert = 2^{\aleph_0}$'dır.
:::

## Bir formülün rankı

$\varphi$ için $\varphi^0$ ve $\neg \varphi$ için $\varphi^1$ yazın. @lem:morr-type-definable lemmasının ispatındaki ağaçları kullanırız. $\theta(x)$, parametreleri $\mathfrak{M}$ içinde olan bir formül ve $h \in \mathbb{N}$ olsun. $\theta$ için *yüksekliği* $h$ olan bir *φ-ağacı*, uzunluğu $h$'den küçük $s$ ikili kelimeleri için $\mathfrak{M}$ içindeki öyle $b_s$ sıralılarından oluşur ki her $t = t_0 t_1 \cdots t_{h-1}$ ikili kelimesi için
$$ \theta(x) \wedge \bigwedge_{i < h} \varphi^{t_i}(x, b_{t_0 \cdots t_{i-1}}) $$
formülünün $\mathfrak{M}$ içinde bir çözümü vardır. Demek ki her $b_s$ bir sorudur. $s$ kelimesinde $\varphi(x, b_s)$'nin doğru olup olmadığını sorarız ve “evet” için $s0$'a, “hayır” için $s1$'e gideriz. $2^h$ cevaplama yolunun her biri mümkün olmak zorundadır.

$R_\varphi(\theta)$ rankı, $\theta$'nın yüksekliği $h$ olan bir φ-ağacının bulunduğu en büyük $h$'dir. Her $h$ için böyle bir ağaç varsa $\infty$'dur, $\theta$'nın çözümü yoksa $-\infty$'dur. $\theta$ için yüksekliği $h + 1$ olan bir ağaç, kök için bir $b$ sıralısı ile, biri $\theta \wedge \varphi(x, b)$ için ve biri $\theta \wedge \neg \varphi(x, b)$ için olmak üzere, yüksekliği $h$ olan iki ağaçtır. Sabit bir $h$ için “$\theta(x, c)$'nin yüksekliği $h$ olan bir φ-ağacı vardır” koşulu, sonlu sayıda sıralıdan söz ettiğinden $c$'ye göre birinci mertebeden bir formüldür. Demek ki $R_\varphi(x = x)$, $T$'nin bütün modellerinde aynıdır. @fig:stbl-tree bir ağaç gösterir.

::: figure fig:stbl-tree {fig=f8-stbl-tree width=0.9}
$(\mathbb{Z}, <)$ içinde $x < y$ formülü için yüksekliği $3$ olan bir φ-ağacı. Her sorunun altında sol ayrıt “evet”, sağ ayrıt “hayır” demektir. Son satır her yol için bir çözüm gösterir. İşaretli yol $x = 6$'ya aittir. Resim tek bir ağaç gösterir. Başka soruları olan başka ağaçlar da vardır.
:::

Şekildeki ağaç, $1$ ile $8$ arasında bir sayıyı ikiye bölerek arar. Aynı yöntem her merdiven için işler. $a_1, \dots, a_n$ ve $b_1, \dots, b_n$, uzunluğu $n = 2^h$ olan bir merdiven olsun. Önce $b_{n/2 + 1}$'i sorun. Cevap, $a_i$'lerin ilk yarısı için “evet”, ikinci yarısı için “hayır”dır. Yarılarda sürdürün. Demek ki sıralama özelliği taşıyan bir formülün rankı $\infty$'dur. Öbür yön bir sonraki teoremin bir parçasıdır.

::: example ex:stbl-local-ranks (Küçük ranklar)
$\varphi$, sonsuz bir kümede $x = y$ olsun. Bir sorunun iki cevabı da olabilir, dolayısıyla $R_\varphi(x = x) \geq 1$'dir. $x = b$ cevabından sonra hiçbir sorunun mümkün iki cevabı yoktur. Demek ki rank $1$'dir. Aynı akıl yürütme, en az iki sınıfı olan bir denklik bağıntısı için $1$ rankını verir: $x \mathrel{E} b$'den sonra $x$'in sınıfı bilinir.

$\varphi$, sonsuz bir $K$ cismi üzerindeki $K^2$ düzleminde $x$ noktasının $y$ doğrusu üzerinde olduğunu söylesin. Bir $b$ doğrusunu sorun. Cevap “evet” ise $b$'yi bir noktada kesen bir doğruyu sorun. “Hayır” ise başka herhangi bir doğruyu sorun. Dört yolun hepsi mümkündür, dolayısıyla rank en az $2$'dir. Farklı doğrulara verilen iki “evet” cevabından sonra nokta bilinir. Demek ki yüksekliği $3$ olan bir ağaç yoktur ve rank $2$'dir.
:::

## Çok sayıda tip bir sıralama verir

Bir sonraki lemma yalnızca kümelerle ilgili bir ifadedir. Büyük bir alt küme ailesinde bir sıralama bulur.

::: lemma lem:stbl-erdos-makkai (Erdős ve Makkai)
$B$ sonsuz bir küme olsun ve $\mathcal{S}$, $B$'nin alt kümelerinden oluşan, $\lvert \mathcal{S} \rvert > \lvert B \rvert$ olan bir küme olsun. O zaman $B$ içinde $b_0, b_1, \dots$ ve $\mathcal{S}$ içinde $S_0, S_1, \dots$ vardır, öyle ki aşağıdakilerden biri bütün $i, j$ için geçerlidir:

1. $b_i \in S_j$ ancak ve ancak $j < i$ ise;
2. $b_i \in S_j$ ancak ve ancak $i < j$ ise.
:::

::: proof
*$\mathcal{S}$'nin küçük bir parçası.* $F \subseteq S$ ve $G \cap S = \emptyset$ ise, $S$'nin, $B$'nin ayrık sonlu alt kümelerinden oluşan bir $(F, G)$ ikilisini *ayırdığını* söyleyin. $\mathcal{S}$'nin en az bir üyesinin ayırdığı her ikili için böyle bir üye seçin. $\mathcal{S}'$ seçilen üyelerin kümesi olsun. Sonsuz bir $B$ kümesinin $\lvert B \rvert$ sonlu alt kümesi vardır, dolayısıyla $\lvert \mathcal{S}' \rvert \leq \lvert B \rvert$ olur. $\mathcal{S}'$'nün sonlu sayıda üyesinden birleşim, kesişim ve tümleyenle elde ettiğimiz kümeler, $\emptyset$ ve $B$ ile birlikte, yine en çok $\lvert B \rvert$ tanedir. Demek ki bunlardan biri olmayan bir $S^* \in \mathcal{S}$ kümesini sabit tutabiliriz.

*Kuruluş.* $n = 0, 1, 2, \dots$ için $b'_n \in S^*$, $b''_n \in B \setminus S^*$ ve $S_n \in \mathcal{S}'$'yü şunlar geçerli olacak biçimde seçeriz:

1. her $i < n$ için $S_i$ kümesi $b'_n$ ve $b''_n$'nün ya ikisini de içerir ya da hiçbirini içermez;
2. $b'_0, \dots, b'_n \in S_n$ ve $b''_0, \dots, b''_n \notin S_n$'dir.

$S_0, \dots, S_{n-1}$ verilmiş olsun. $B$'nin iki elemanına, bu kümelerin aynılarının içindeyseler denk deyin. Sonlu sayıda sınıf vardır ve her sınıf $S_0, \dots, S_{n-1}$'in bir Boole birleşimidir. Her sınıf ya $S^*$'ın içinde ya da ondan ayrık olsaydı, $S^*$ sınıfların bir birleşimi olurdu; bu, $S^*$'ın seçimiyle çelişir. Demek ki bir sınıf, bir $b'_n \in S^*$ elemanı ve bir $b''_n \notin S^*$ elemanı içerir. Bu, 1. koşuldur. Şimdi $S^*$, $\{b'_0, \dots, b'_n\}$ ile $\{b''_0, \dots, b''_n\}$ ikilisini ayırır. Demek ki bir $S_n \in \mathcal{S}'$ de onu ayırır. Bu, 2. koşuldur.

*Tek renk.* $i < n$ olan $\{i, n\}$'yi, $b'_n \in S_i$ ise kırmızıya, aksi hâlde maviye boyayın. @thm:cpct-infinite-ramsey gereğince, üzerinde bütün ikililerin rengi aynı olan sonsuz bir indis kümesi vardır. Yalnızca bu indisleri tutar ve onları yeniden numaralarsak iki koşul da doğru kalır.

Renk kırmızıysa bütün $i < n$ için $b'_n \in S_i$'dir, dolayısıyla 1. koşul gereğince bütün $i < n$ için $b''_n \in S_i$'dir. $i \geq n$ için 2. koşul gereğince $b''_n \notin S_i$'dir. Demek ki $b''_n \in S_i$ ancak ve ancak $i < n$ ise geçerlidir ve $b''_n$'ler birinci durumu sağlar.

Renk maviyse bütün $i < n$ için $b'_n \notin S_i$ ve bütün $i \geq n$ için $b'_n \in S_i$'dir. $b_n = b'_{n+1}$ olsun. O zaman $b_n \in S_i$ ancak ve ancak $n + 1 \leq i$ ise, yani ancak ve ancak $n < i$ ise geçerlidir. Bu, ikinci durumdur.
:::

## Denk beş koşul

::: theorem thm:stbl-equivalents (Kararlı formüller)
$T$, sonsuz modelleri olan tam bir teori ve $\varphi(x, y)$ bir formül olsun. Aşağıdakiler denktir.

1. $\varphi$ kararlıdır.
2. $T$'nin her modelinin her sonsuz $A$ alt kümesi için $\lvert S_\varphi(A) \rvert \leq \lvert A \rvert$'dir.
3. $T$'nin hiçbir modelinde sonsuz bir φ-ağacı yoktur; sonsuz bir φ-ağacı, bütün sonlu $s$ ikili kelimeleri için, her sonlu $h$ yüksekliğindeki parçaları $x = x$ için φ-ağaçları olan $b_s$ sıralılarıdır.
4. $R_\varphi(x = x)$ sonludur.
5. $T$'nin her $\mathfrak{M}$ modeli, her $A \subseteq M$ ve her $p \in S_\varphi(A)$ için öyle bir $\delta(y)$ $\mathcal{L}(A)$-formülü vardır ki $A$ içindeki bütün $b$ sıralıları için
$$ \varphi(x, b) \in p \quad \text{ancak ve ancak} \quad \mathfrak{M} \models \delta(b) . $$
:::

$\delta$ formülü $p$'nin bir *tanımı*dır. Teoremi bir çember boyunca dönerek ispatlarız. @fig:stbl-circle yolu gösterir ve her adımın aracını adlandırır.

::: figure fig:stbl-circle {fig=f8-stbl-circle width=0.95}
@thm:stbl-equivalents teoreminin ispatı. Her ok kendi adımının aracını taşır. Resim, sıralama özelliğinden ikiye bölerek bir ağaca giden doğrudan yolu göstermez.
:::

::: proof {of=thm:stbl-equivalents}
*1'den 2'ye.* $A \subseteq M$ sonsuz ve $\lvert S_\varphi(A) \rvert > \lvert A \rvert$ olsun. $B$, $A$ içindeki, uzunluğu $y$'ninki olan sıralıların kümesi olsun. O zaman $\lvert B \rvert = \lvert A \rvert$ olur. @prop:mtyp-realize gereğince bir $\mathfrak{N}$ elemanter genişlemesi her $p \in S_\varphi(A)$'yı bir $e_p$ sıralısıyla gerçekler. $\{b \in B : \mathfrak{N} \models \varphi(e_p, b)\}$ kümeleri farklı $p$'ler için farklıdır. Demek ki @lem:stbl-erdos-makkai bunlara uygulanır. Bu lemma, $i \in \mathbb{N}$ için $B$ içinde $b_i$ ve $\mathfrak{N}$ içinde $e_i$ verir. Birinci durumda $\varphi(e_j, b_i)$ ancak ve ancak $j < i$ ise doğrudur. Bu, $\varphi$ için sonsuz bir merdivendir. İkinci durumda $\varphi(e_j, b_i)$ ancak ve ancak $i < j$ ise doğrudur. Bu, nesneleri $b_i$ ve parametreleri $e_j$ olmak üzere, $\varphi^*$ karşıt formülü için bir merdivendir. @lem:stbl-staircases ve @prop:stbl-boolean önermesinin 1. maddesi gereğince $\varphi$ iki durumda da kararlı değildir.

*2'den 3'e.* $(b_s)$, $\mathfrak{M}$ içinde sonsuz bir φ-ağacı olsun. $A$, $M$'nin, $b_s$'lerin bütün bileşenlerini içeren sayılabilir sonsuz bir alt kümesi olsun. Sonsuz bir $f = f_0 f_1 \cdots$ ikili dizisi için, $i \in \mathbb{N}$ olan $\varphi^{f_i}(x, b_{f_0 \cdots f_{i-1}})$ formüllerinin kümesini ele alın. Her sonlu alt kümenin bir çözümü vardır, dolayısıyla küme $A$ üzerindeki bir $p_f$ φ-tipinin içindedir. $f \neq g$ ise $i$, farklı oldukları ilk yer olsun. O zaman $p_f$ ve $p_g$ aynı soruya farklı cevaplar verir. Demek ki $\lvert S_\varphi(A) \rvert \geq 2^{\aleph_0} > \lvert A \rvert$ olur.

*3'ten 4'e.* $R_\varphi(x = x) = \infty$ ve $\mathfrak{M} \models T$ olsun. Kompaktlığı kullanırız. Bütün sonlu $s$ ikili kelimeleri için $c_s$ sıralılarının bileşenlerine yeni sabitler alın. $\Sigma$, $T$'den ve uzunluğu sonlu bir $h$ olan her $t$ kelimesi için şu cümleden oluşsun:
$$ \exists x \bigwedge_{i < h} \varphi^{t_i}(x, c_{t_0 \cdots t_{i-1}}) . $$
$\Sigma$'nın sonlu bir parçası, bir $h$ için, yalnızca uzunluğu en çok $h$ olan $t$ kelimelerini kullanır. $\mathfrak{M}$ içinde yüksekliği $h$ olan bir φ-ağacı onu sağlar. Demek ki $\Sigma$'nın bir modeli vardır ve bu modelde sonsuz bir φ-ağacı vardır.

*4'ten 5'e.* $p \in S_\varphi(A)$ olsun. $p$'nin sonlu sayıda formülünün $\theta$ tümel evetlemelerini ele alın. $x = x$ formülü boş tümel evetlemedir. Her $\theta$'nın bir çözümü vardır ve $R_\varphi(\theta) \leq R_\varphi(x = x)$ sonludur. $h = R_\varphi(\theta)$ olabildiğince küçük olacak biçimde $\theta$'yı seçin ve $\delta(y)$, “$\theta(x) \wedge \varphi(x, y)$'nin yüksekliği $h$ olan bir φ-ağacı vardır” $\mathcal{L}(A)$-formülü olsun. $b$, $A$ içinde bir sıralı olsun. $\varphi(x, b) \in p$ ise $\theta \wedge \varphi(x, b)$ yine $p$'nin formüllerinin bir tümel evetlemesidir. Demek ki rankı en az $h$'dir ve $\delta(b)$ doğrudur. $\neg \varphi(x, b) \in p$ ise aynı nedenle $\theta \wedge \neg \varphi(x, b)$'nin yüksekliği $h$ olan bir φ-ağacı vardır. $\delta(b)$ doğru olsaydı, $b$ kökünün altındaki iki ağaç $\theta$ için yüksekliği $h + 1$ olan bir ağaç verirdi. Bu bir çelişkidir, dolayısıyla $\delta(b)$ yanlıştır.

*5'ten 1'e.* $\varphi$ sıralama özelliği taşısın. @lem:stbl-staircases gereğince bir $\mathfrak{M}$ modeli ve $q \in \mathbb{Q}$ için $a_q b_q$ sıralılarından oluşan, $\varphi(a_q, b_r)$'nin ancak ve ancak $q < r$ ise doğru olduğu ayırt edilemez bir dizi vardır. $A$, bütün $b_q$'ların bileşenlerinin kümesi olsun. $\sqrt{2}$'deki kesimin φ-tipini alırız.
$$ \{\varphi(x, b_r) : r > \sqrt{2}\} \cup \{\neg \varphi(x, b_r) : r < \sqrt{2}\} $$
kümesi sonlu sağlanabilirdir: sonlu sayıda $r$ için, bunların $\sqrt{2}$'den büyük olanlarından küçük ve $\sqrt{2}$'den küçük olanlarından büyük bir $q$ rasyonel sayısıyla $a_q$'yu alın. Demek ki küme bir $p \in S_\varphi(A)$'nın içindedir. $\delta(y)$'nin $p$'yi tanımladığını varsayalım. Parametreleri, sonlu sayıda $b_{q_1}, \dots, b_{q_m}$ sıralısının bileşenleridir. Hiçbir $q_i$, $r$'den $s$'ye aralıkta olmayacak biçimde $r < \sqrt{2} < s$ rasyonel sayılarını seçin. O zaman $r$ ve $s$'nin $q_1, \dots, q_m$'ye göre konumu aynıdır. Dizi ayırt edilemezdir, dolayısıyla $\delta(b_r)$ ancak ve ancak $\delta(b_s)$ doğruysa doğrudur. Ama $\varphi(x, b_s) \in p$ ve $\varphi(x, b_r) \notin p$'dir. Bu bir çelişkidir.
:::

4'ten 5'e giden adım @lem:morr-type-definable lemmasının ispatıdır. Orada teori ω-kararlıydı ve ağaçlar üzerindeki sınırı, sayılabilir bir küme üzerindeki bütün tiplerin sayımı veriyordu. Burada sınır tek bir $\varphi$ formülünden gelir. Demek ki bir tipin tanımı, rankları olan bir teori gerektirmez.

::: check chk:stbl-local-rank

1. $5$ elemanlı bir $M$ kümesinde $\varphi$, $x = y$ olsun. $M$ üzerinde kaç φ-tipi vardır? (Böyle bir küme bu bölümün bir teorisinin modeli değildir, ama tanım anlamlıdır.)
2. $(\mathbb{Q}, <)$ içinde $\varphi$, $x < y$ ve $A = \{1, 2, 3\}$ olsun. $A$ üzerindeki φ-tiplerini listeleyin.
3. $\varphi$ 2. sorudaki gibi olmak üzere, bütün rasyonel sayılardan büyük bir elemanın, $(\mathbb{Q}, <)$ içinde $\mathbb{Q}$ üzerindeki φ-tipi için $\delta$'yı bulun. Bu neden @thm:stbl-equivalents ile çelişmez?
:::
