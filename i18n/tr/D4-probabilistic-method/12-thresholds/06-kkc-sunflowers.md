---
title: "Ayçiçekleri"
source: content/D4-probabilistic-method/12-thresholds/06-kkc-sunflowers.md
source_hash: "b95c59ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:kkc-park-pham kısmındaki ispatın fikri ilk kez başka bir problemde, Erdős ve Rado'nun ayçiçeği probleminde ortaya çıktı. 2019'da Alweiss, Lovett, Wu ve Zhang bu problemde altmış yıldaki ilk büyük ilerlemeyi sağladı [@alweiss2021]. Araçları, yayılmış aileler üzerine bir lemmaydı; Frankston, Kahn, Narayanan ve Park'ın ispatı ile Park ve Pham'ın ispatı bundan doğdu.

::: definition def:kkc-sunflower (Ayçiçeği)
$r \ge 1$ olsun. $r$ farklı kümeden oluşan bir $S_1, \dots, S_r$ ailesinde, $i \ne j$ olan bütün $S_i \cap S_j$ ikili kesişimleri aynı $K$ kümesiyse aileye $r$ taç yapraklı bir **ayçiçeği** (sunflower) denir. $K$ kümesi *çekirdek*, $S_i \setminus K$ kümeleri *taç yapraklardır*.
:::

::: lean def:kkc-sunflower
:::

Bir ayçiçeğinin taç yaprakları ikişer ikişer ayrıktır, çünkü iki taç yapraktaki bir nokta bir kesişimde, dolayısıyla $K$'de olurdu. Tersine, hepsi $K$'yi içeren ve $K$'nin dışındaki kısımları ikişer ikişer ayrık olan farklı kümeler bir ayçiçeği oluşturur. İkişer ikişer ayrık kümeler, çekirdeği boş olan bir ayçiçeği oluşturur. Bir küme, bir taç yapraklı bir ayçiçeğidir ve herhangi iki farklı küme, iki taç yapraklı bir ayçiçeği oluşturur. @fig:kkc-sunflower bir örnek gösteriyor.

::: figure fig:kkc-sunflower {fig=d4-kkc-sunflower width=0.5}
$3$ taç yapraklı bir ayçiçeği. $S_1$, $S_2$ ve $S_3$ kümelerinin her birinin $4$ noktası vardır. Ortadaki daha büyük iki nokta, üç kümenin de içerdiği $K$ çekirdeğini oluşturur. Her kümenin öteki iki noktası onun taç yaprağını oluşturur ve taç yapraklar ayrıktır.
:::

## Erdős ve Rado sınırı

::: theorem thm:kkc-erdos-rado (Erdős ve Rado)
$w \ge 0$ ve $r \ge 1$ olsun. Her birinin büyüklüğü $w$ olan, birbirinden farklı, sayıları $w! \, (r - 1)^w$'den çok kümelerden oluşan bir aile, $r$ taç yapraklı bir ayçiçeği içerir.
:::

::: proof
$r = 1$ için herhangi bir üye tek başına bir ayçiçeğidir. $r \ge 2$ olsun ve $w$ üzerinde tümevarım yapın. $w = 0$ için büyüklüğü $0$ olan tek küme $\emptyset$'dir, dolayısıyla büyüklüğü $0$ olan farklı kümelerden oluşan bir ailenin en çok $1 = 0! \, (r - 1)^0$ üyesi vardır ve ispatlanacak bir şey yoktur.

$w \ge 1$ olsun ve $\mathcal{A}$, her birinin büyüklüğü $w$ olan, birbirinden farklı, sayıları $w! \, (r - 1)^w$'den çok kümelerden oluşan bir aile olsun. İkişer ikişer ayrık üyelerden oluşan en büyük bir $D_1, \dots, D_k$ alt ailesi seçin. $k \ge r$ ise $D_1, \dots, D_r$, çekirdeği boş olan bir ayçiçeğidir. Öteki durumda $k \le r - 1$'dir ve $U = D_1 \cup \dots \cup D_k$ birleşiminin en çok $w (r - 1)$ noktası vardır. $\mathcal{A}$'nın her üyesi $U$ ile kesişir, çünkü öteki durumda ayrık alt aileye katılabilirdi. Demek ki bir $x \in U$ noktası, $\mathcal{A}$'nın
$$ \frac{w! \, (r - 1)^w}{w (r - 1)} = (w - 1)! \, (r - 1)^{w-1} $$
sayısından çok üyesinin içindedir. Bu üyelerden $x$'i çıkarın. Sonuçlar, büyüklüğü $w - 1$ olan farklı kümelerdir ve sayıları $(w - 1)! (r - 1)^{w-1}$'den çoktur. Tümevarımla, bunların $r$ tanesi, bir $K$ çekirdeği olan bir ayçiçeği oluşturur. $x$'i geri eklemek, $\mathcal{A}$'nın, bütün ikili kesişimleri $K \cup \{x\}$ olan $r$ farklı üyesini verir.
:::

::: lean thm:kkc-erdos-rado
:::

Sınır $(r - 1)^w$'nin altına düşemez. Her birinde $r - 1$ nokta olan $w$ ayrık blok ve her blokta bir noktası olan $(r - 1)^w$ kümeyi alın. Bunların $r$ tanesinin bir ayçiçeği oluşturduğunu varsayın. Bunlar farklıdır, dolayısıyla en az ikisinin farklı noktalar seçtiği bir $B$ bloğu vardır. İkisi $B$'nin aynı noktasını seçseydi o nokta çekirdekte olurdu ve o zaman hepsi onu seçerdi. Demek ki $r$ küme, yalnızca $r - 1$ noktası olan $B$'nin $r$ farklı noktasını seçer. Dolayısıyla ailede $r$ taç yapraklı bir ayçiçeği yoktur. Erdős ve Rado, yalnızca $r$'ye bağlı bir $C_r$ sabiti için $C_r^w$ kümenin yeterli olduğu sanısını ortaya attı [@erdosrado1960]. Bu, *ayçiçeği sanısıdır*. OpenAI'ın 24 Kasım 2026 tarihli bir ön baskısı, burada verilen ifade için Lean'de biçimsel bir ispatla birlikte, bir ispat verdiğini öne sürüyor [@openai2026b]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Ön baskı, $C_r$'nin $r$ mertebesinde olup olamayacağını açık bırakır.

## Bir ayçiçeği arama

Bir program, küçük bir ailede bir ayçiçeğini aramayla bulabilir. Bir ayçiçeğinin, çekirdeğini belirleyen ilk iki üyesini sabitler ve üyeleri sırayla ekler.

::: algorithm alg:kkc-sunflower ($r \ge 2$ taç yapraklı bir ayçiçeği arama)
1. aileyi sıralayın ve tekrarlanan kümeleri çıkarın
2. üyelerin her $a < b$ ikilisi için: $K = a \cap b$ ve seçilenlerin listesi $(a, b)$ olsun
3. listeyi, son seçilenden sonra gelen ve $K \subseteq c$ olan, $c \setminus K$ farkı o ana kadar seçilen taç yapraklarla kesişmeyen $c$ üyeleriyle uzatın; böyle bir $c$ kalmadığında geri dönün
4. listenin $r$ üyesi olduğunda listeyle durun; bütün ikililer başarısız olursa böyle bir ayçiçeği olmadığını bildirin
:::

```go file=examples/D4/thresholds/thresholds.go region=sunflower
var pick []uint32
var grow func(start int, kernel, petals uint32) bool
grow = func(start int, kernel, petals uint32) bool {
    if len(pick) == r {
        return true
    }
    for k := start; k < len(fam); k++ {
        c := fam[k]
        if c&kernel == kernel && c&petals == 0 { // c meets each chosen set in the kernel
            pick = append(pick, c)
            if grow(k+1, kernel, petals|c&^kernel) {
                return true
            }
            pick = pick[:len(pick)-1]
        }
    }
    return false
}
for i, a := range fam {
    for j := i + 1; j < len(fam); j++ {
        b := fam[j]
        kernel := a & b
        pick = []uint32{a, b}
        if grow(j+1, kernel, (a|b)&^kernel) {
            return pick
        }
    }
}
```

Arama eksiksizdir. $S_1 < \dots < S_r$, sıralanmış düzende bir ayçiçeğiyse $(S_1, S_2)$ ikilisi onun çekirdeğini verir ve 3. adım $S_3, \dots, S_r$'yi sırayla seçebilir. Süresi $|\mathcal{A}|^r$ gibi büyür, dolayısıyla küçük aileler için uygundur. Testler aramayı verilen bir aile üzerinde ve bir üçgenin üç ayrıtının $3$ taç yapraklı bir ayçiçeği içermediğini kontrol eder. Ayrıca @thm:kkc-erdos-rado teoremini $w = 2$ ve $r = 3$ için, $9 > 2! \cdot 2^2$ ikiliden oluşan $100$ rastgele aile üzerinde kontrol eder.

## Yayılmış aileler ve daha iyi sınırlar

@thm:kkc-erdos-rado teoreminin ispatı $w!$ çarpanını kaybeder, çünkü her adımda yalnızca bir noktanın çok sayıda üyenin içinde olduğunu söyleyebilir. Alweiss, Lovett, Wu ve Zhang bu adımın yerine iki durumlu bir ayrım koydu. Ya boş olmayan bir $T$ kümesi üyelerin büyük bir kesrinin içindedir ve ispat, yukarıdaki gibi, daha küçük kümelerden oluşan $\{ S \setminus T : T \subseteq S \in \mathcal{A} \}$ ailesine geçer. Ya da böyle bir $T$ yoktur ve $\mathcal{A}$, @def:kkc-spread anlamında yayılmıştır. İkinci durumda taban kümesini, dağılımları aynı olan $r$ rastgele parçaya ayırın. Bir yayılma lemması, aile yeterince yayılmış olduğunda her parçanın $1 - 1/r$'den büyük olasılıkla $\mathcal{A}$'nın bir üyesini içerdiğini gösterir. Demek ki pozitif olasılıkla $r$ parçanın hepsi bir üye içerir ve bu $r$ üye ayrıktır: çekirdeği boş olan bir ayçiçeği.

En keskin biçiminde yayılma lemması şunu söyler. Büyüklüğü $w$ olan kümelerden oluşan bir aile $\tau$-yayılmışsa, büyük bir $C$ sabiti için yoğunluğu $C \tau \ln w$ olan rastgele bir küme, $1$'e yakın olasılıkla bir üye içerir. $1$'e yakın bir olasılığın yerine $1/2$ olasılığıyla bu, @cor:kkc-fknp sonucudur ve @lem:kkc-fragment lemmasının ispatı aynı saymanın daha keskin bir biçimidir.

::: theorem thm:kkc-alwz (Alweiss, Lovett, Wu ve Zhang, ispatsız) {lean="none: a cited result, stated without proof in the book"}
Şöyle bir $C$ sabiti vardır: bütün $r \ge 2$ ve $w \ge 3$ için, her birinin büyüklüğü $w$ olan, birbirinden farklı, sayıları $(C r^3 \ln w \ln \ln w)^w$'den çok kümelerden oluşan bir aile, $r$ taç yapraklı bir ayçiçeği içerir [@alweiss2021].
:::

A. Rao, $(C r \ln (r w))^w$ sınırıyla kısa bir ispat verdi [@rao2020]; T. Bell, S. Chueluecha ve L. Warnke bunu $(C r \ln w)^w$'ye iyileştirdi [@bellchueluecha2021]. Ayçiçeği sanısı, $\ln w$ çarpanının kaldırılmasını ister. @fig:kkc-sunflower-bounds bu sınırların büyümesini karşılaştırıyor.

::: figure fig:kkc-sunflower-bounds {fig=d4-kkc-sunflower-bounds width=1}
$r = 3$ taç yapraklı ayçiçekleri için sınırlar; küme sayısının $w$'inci kökü olarak, logaritmik eksenler üzerinde. Dik eğri, @thm:kkc-erdos-rado teoreminden gelen $(w!)^{1/w} (r - 1)$'dir ve $w$ gibi büyür. Yatay $r - 1$ doğrusu alt sınırı veren örnektir. Kesikli $r^3 \ln w \ln \ln w$ eğrisi ve noktalı $r \ln w$ eğrisi, @thm:kkc-alwz teoreminin ve Bell, Chueluecha ve Warnke sınırının $C = 1$ ile biçimleridir. Sabitleri açıkça verilmemiştir, dolayısıyla bu iki eğri yalnızca $w$'ye göre büyümeyi gösterir. $C = 1$ ile kesikli eğri $4 \le w \le 386$ için dik eğrinin üstünde, $w = 387$'den itibaren altındadır.
:::

::: check chk:kkc-sunflowers
1. $\{1, 2, 3\}$, $\{1, 4, 5\}$, $\{1, 6, 7\}$, $\{2, 4, 6\}$ ailesi $3$ taç yapraklı bir ayçiçeği içerir mi?
2. @thm:kkc-erdos-rado teoreminin tümevarım adımındaki kümeler $x$ çıkarıldıktan sonra neden birbirinden farklıdır?
3. $w = 1$ için @thm:kkc-erdos-rado ne söyler ve sınır olabilecek en iyi sınır mıdır?
:::
