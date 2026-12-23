---
title: "Makineyle sınıf grupları"
source: content/T2-algebraic-number-theory/06-class-group/04-fcls-machine.md
source_hash: "64c5f0a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yedi hesabın deseni aynıdır: asalları listelemek, bağıntılar bulmak, grubu sadeleştirmek. Sadeleştirme $\mathbb{Z}$ üzerinde doğrusal cebirdir ve bir program bunu yapabilir. Bu kısmın sorusu, böyle bir programın neyi ispatladığıdır.

## Bağıntı matrisi

$\mathfrak{p}_1, \dots, \mathfrak{p}_k$, sınıfları $\operatorname{Cl}(K)$'yi üreten asallar, örneğin normu en çok $M_K$ olan asallar olsun. Şu dönüşüm, örten bir homomorfizmadır:
$$ \mathbb{Z}^k \to \operatorname{Cl}(K), \qquad (e_1, \dots, e_k) \mapsto [\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}] $$
$\Lambda$ onun çekirdeği olsun. $\Lambda$'nın elemanları @prop:fcls-generators önermesinin bağıntılarıdır ve $\mathbb{Z}^k/\Lambda \cong \operatorname{Cl}(K)$ olur.

::: definition def:fcls-relation-matrix (Bağıntı matrisi)
$k$ sütunlu, elemanları tam sayı olan ve satırları $[\mathfrak{p}_1], \dots, [\mathfrak{p}_k]$ üreteçleri arasındaki bütün bağıntıların $\Lambda$ grubunu üreten bir matrise $\operatorname{Cl}(K)$ **sınıf grubunun bağıntı matrisi** (relation matrix of a class group) denir.
:::

::: lean def:fcls-relation-matrix
:::

A3 cildi, $\mathbb{Z}^k$'nin bir matrisin satırlarına göre bölüm grubunu hesaplar. $D$, matrisin Smith biçimi ve $d_1 \mid d_2 \mid \dots \mid d_k$ onun köşegen elemanları ise bölüm grubu $\mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_k$'dir (@thm:fab-smith, @alg:fab-structure). $\mathfrak{p}_2$, $\mathfrak{p}_3$, $\mathfrak{p}_5$ asallarıyla $\mathbb{Q}(\sqrt{-30})$ için @ex:fcls-minus-30 örneğinin bağıntıları şunu verir:
$$ A = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \\ 1 & 1 & 1 \end{pmatrix}, \qquad D = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{pmatrix}, $$
ve grup, @fig:fcls-relations içindeki gibi, $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir.

::: figure fig:fcls-relations {fig=t2-fcls-relations width=0.9}
$\mathbb{Q}(\sqrt{-30})$ için elemanlardan gruba. Soldaki her eleman, $\mathfrak{p}_2$, $\mathfrak{p}_3$, $\mathfrak{p}_5$'in üslerinden oluşan bir satır verir. Matrisin Smith biçiminin köşegeni $1, 2, 2$'dir ve $1$ elemanı aşikâr bir çarpan verir.
:::

## Bir arama neyi ispatlar

Bir program bağıntıları bizimle aynı yolla bulur. Koordinatları küçük olan $\alpha$ elemanlarını dolaşır ve $(\alpha)$'nın $\mathfrak{p}_i$'lerin bir çarpımı olduğu elemanları tutar. Ama bu yolla bulunan bağıntılar $\Lambda$'nın bir $\Lambda'$ alt grubunu üretir ve aramadaki hiçbir şey bize $\Lambda' = \Lambda$ olduğunu söylemez.

::: proposition prop:fcls-search (Bir aramadan gelen bağıntılar) {lean="none: the proposition works with the lattice of relations of the class group, which Mathlib does not have"}
$\Lambda' \subseteq \Lambda$, bildiğimiz bağıntıların ürettiği bir alt grup ve $G = \mathbb{Z}^k/\Lambda'$ olsun.

1. $\operatorname{Cl}(K)$ grubu $G$'nin bir bölüm grubudur. $G$ sonlu ise $h_K$, $\lvert G \rvert$'yi böler.
2. $G$ sonlu olsun. O zaman yukarıdaki dönüşümle, ancak ve ancak $G$'de mertebesi asal olan ve $e \in \mathbb{Z}^k$ ile verilen her eleman için $\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}$ ideali esas değil ise $G \cong \operatorname{Cl}(K)$ olur.
:::

::: proof
$\Lambda' \subseteq \Lambda$ olduğundan $G \to \operatorname{Cl}(K)$ dönüşümü iyi tanımlıdır ve örtendir. Bu, birinci maddedir. İkinci madde için $N$ bu dönüşümün çekirdeği olsun. $N$ aşikâr değilse, mertebesi asal olan bir elemanı bulunan sonlu bir gruptur (@thm:act-cauchy) ve bu eleman bir esas ideal verir. $N$ aşikârsa $G$'nin $0$ dışındaki hiçbir elemanı bir esas ideal vermez.
:::

Demek ki arama işin üst yarısını verir ve ikinci madde bize alt yarı için tam olarak neyin kaldığını söyler. $\mathbb{Q}(\sqrt{-14})$ için bilinen bağıntılar mertebesi $4$ olan devirli bir grup verdi ve bu grubun mertebesi asal olan biricik elemanı, toplamsal yazılışla, $2c$'dir. @ex:fcls-minus-14 örneğinde tek bir idealin test edilmesinin yetmesinin nedeni budur. $\mathbb{Z}/2 \times \mathbb{Z}/2$ için mertebesi $2$ olan üç eleman vardır ve biz üç ideali test ettik.

::: algorithm alg:fcls-class-group (Sınıf grubunun üzerine giden bir grup) {lean="none: the algorithm rests on the generators and the lattice of relations of the class group, which Mathlib does not have"}
Girdi: $\mathbb{Z}[x]/(F)$ olarak verilen $\mathcal{O}_K$ halkası, normu en çok bu sınır olan asalların $\operatorname{Cl}(K)$'yi ürettiği bir sınır ve bir $s$ arama büyüklüğü. Çıktı: asallar, koordinatları $\{-s, \dots, s\}$'de olan elemanlardan gelen bağıntılar ve $G$ bölüm grubunun rankı ile değişmez çarpanları.

```go file=examples/T2/classgroup/classgroup.go region=group
// Group returns the primes of norm at most bound, the relations that the
// elements with coordinates at most size give, and the invariant factors
// d_1 | d_2 | ... of Z^k modulo the relations. free is the rank of the free
// part, and it is 0 when enough relations were found. The class group is a
// quotient of this group, so the product of the factors is an upper bound
// for the class number.
func Group(r ideals.Ring, bound float64, size int64) (ps []ideals.Ideal, rel [][]int64, free int, factors []int64) {
    ps = Primes(r, bound)
    if len(ps) == 0 {
        return ps, nil, 0, nil // no generators: the group is trivial
    }
    elements(r.N(), size, func(x ideals.Elem) {
        if e, ok := Factor(r, r.New(x), ps); ok && !slices.ContainsFunc(rel, func(f []int64) bool { return slices.Equal(e, f) }) {
            rel = append(rel, e)
        }
    })
    if len(rel) == 0 {
        return ps, rel, len(ps), nil
    }
    free, big := smith.Structure(smith.FromInts(rel))
    for _, d := range big {
        factors = append(factors, d.Int64())
    }
    return ps, rel, free, factors
}
```
:::

`Primes` ve `Factor` fonksiyonları, normu küçük olan idealler arasından asalları bulur ve onları Bölüm 3'ün ideal aritmetiğiyle bölerek ayırır. $\mathbb{Q}(\sqrt[3]{7})$ cismi ve $2$'ye kadar koordinatlar için program, $5$ asal arasında $29$ bağıntı ve $\mathbb{Z}/3$ grubunu bulur. Biz aynı grubu $3$ elemanla bulduk.

@alg:fcls-class-group algoritmasının cevabı bir üst sınırdır: rank $0$ ise $h_K$, çarpanların çarpımını böler. Sınır $M_K$, rank $0$ ve çarpım $1$ ise $h_K = 1$ ispatlanmıştır. Bütün öteki durumlarda bir ispat @prop:fcls-search önermesinin ikinci maddesini gerektirir, dolayısıyla esas idealler için bir teste ihtiyacımız vardır.

## Bu ideal esas mıdır?

Normu $n$ olan bir $\mathfrak{a}$ idealinin esas olmadığını ispatlamanın iki yolu vardır. Birincisi, $\mathbb{Q}(\sqrt{10})$ ve $\mathbb{Q}(\sqrt[3]{7})$'deki gibi, $\pm n$ normlarını dışlayan bir denkliktir. Kısadır, ama böyle bir denklik bulunmayabilir. İkincisi, büyüklüğü sınırlı olan bütün elemanları test etmektir ve bu her zaman işe yarar. Bir sanal kuadratik cisim için norm pozitif bir formdur, dolayısıyla yalnızca sonlu sayıda elemanın normu $n$'dir. Bir gerçek kuadratik cismin $1$'den büyük bir birimi vardır, çünkü Pell denkleminin bir çözümü vardır (@thm:pell-existence), ve böyle bir birim yardım eder.

::: lemma lem:fcls-real-generator (Büyüklüğü sınırlı bir üreteç) {lean="none: Mathlib has no bound for a generator of a principal ideal in a real quadratic field through the fundamental unit"}
$K \subset \mathbb{R}$ bir gerçek kuadratik cisim, $\varepsilon > 1$, $\mathcal{O}_K$'nin bir birimi ve $\mathfrak{a}$, normu $n$ olan bir esas ideal olsun. O zaman $\mathfrak{a}$'nın, $\gamma'$ eşlenik olmak üzere, $\lvert \gamma \rvert < \sqrt{n\varepsilon}$ ve $\lvert \gamma' \rvert \leq \sqrt{n\varepsilon}$ olan bir $\gamma$ üreteci vardır. Özel olarak $\lvert \gamma - \gamma' \rvert < 2\sqrt{n\varepsilon}$ olur.
:::

::: proof
$\gamma_0$ bir üreteç olsun. $j \in \mathbb{Z}$ olan $\varepsilon^j\gamma_0$ sayıları da üreteçlerdir. $[\varepsilon^j\sqrt{n/\varepsilon}, \varepsilon^{j+1}\sqrt{n/\varepsilon})$ aralıkları pozitif sayıları örter, dolayısıyla bir $\gamma = \varepsilon^j\gamma_0$ için $\sqrt{n/\varepsilon} \leq \lvert \gamma \rvert < \sqrt{n\varepsilon}$ olur. $\lvert \gamma\gamma' \rvert = n$'den $\lvert \gamma' \rvert = n/\lvert \gamma \rvert \leq \sqrt{n\varepsilon}$ elde ederiz. Son iddia üçgen eşitsizliğidir.
:::

$\gamma = x + y\sqrt d$ için bu, $\lvert y \rvert\sqrt d < \sqrt{n\varepsilon}$ verir, dolayısıyla yalnızca sonlu sayıda $y$ kalır ve bunların her biri için $x^2 = dy^2 \pm n$'nin en çok dört çözümü vardır. $\mathbb{Q}(\sqrt{82})$'de hiçbir denklik istediğimizi ispatlayamaz ve @exr:fcls-sqrt-82 alıştırması lemmayı kullanır. Lemma $1$'den büyük herhangi bir birim ister ve T1 böyle bir birimi $\sqrt d$'nin sürekli kesriyle bulur. Derecesi daha yüksek cisimlerde $\varepsilon$'un rolünü Bölüm 7'nin birim teoremi oynar.

Demek ki bir kuadratik cisim için bir program, iki idealin aynı sınıfta olup olmadığına karar verebilir: $\mathfrak{b}'$ eşlenik ideal olmak üzere, ancak ve ancak $\mathfrak{a}\mathfrak{b}'$ esas ise $[\mathfrak{a}] = [\mathfrak{b}]$ olur, çünkü $\mathfrak{b}\mathfrak{b}' = (\operatorname{N}\mathfrak{b})$'dir (@lem:idfn-conjugate). Paketimizin `Classes` fonksiyonu normu en çok $M_K$ olan bütün idealleri dolaşır ve her sınıftan yalnız birini tutar. @thm:fcls-finite gereğince hiçbir sınıf gözden kaçmaz, dolayısıyla listesinin uzunluğu $h_K$'dir. @alg:fcls-class-group algoritmasının $G$ grubunun mertebesi bu ise @prop:fcls-search gereğince $G \cong \operatorname{Cl}(K)$ olur. Bu, cevabı ispatlar. $G$ sonsuz ya da daha büyükse arama büyüklüğü fazla küçüktü ve onu iki katına çıkarırız. Bu bir sona ulaşır. $\Lambda$ grubu sonlu üreteçlidir ve her bağıntı, $\mathcal{O}_K$'nin elemanlarından gelen iki bağıntının farkıdır, çünkü ideali asallarımızın bir çarpımı olan uygun bir $\beta$ ile $\alpha = (\alpha\beta)/\beta$ olur.

$\lvert d \rvert \leq 200$ olan $243$ kuadratik cisim için $2$ büyüklüğü $40$ durumda, $4$ büyüklüğü $110$, $8$ büyüklüğü $202$ ve $16$ büyüklüğü $242$ durumda yeter. Son cisim $32$ büyüklüğünü gerektirir. Aynı sınıf sayıları, idealler hakkında hiçbir şey bilmeyen, Bölüm 8'in indirgenmiş formlarından çıkar.

## Daha büyük diskriminantlar

@fig:fcls-growth, $-1000 < d_K < 0$ olan $305$ sanal kuadratik cismin sınıf sayılarını gösterir. En büyük değer $d_K = -959$'da $h_K = 36$'dır. Sonrakiler $-839$'da $33$, $-791$'de $32$ ve $-719$ ile $-911$'de $31$'dir. Ama $d_K = -163$ için $h_K = 1$'dir. Bölüm 8 aynı cisimleri yeniden çizer ve sınıflarını kuadratik formlarla sayar. Burada, sınıf sayısı $3$'e bölünen cisimleri işaretleriz; bir sonraki kısımdaki @thm:fcls-cubes bunlar için hiçbir şey söylemez.

::: figure fig:fcls-growth {fig=t2-fcls-growth width=0.9}
$-1000 < d_K < 0$ olan sanal kuadratik cisimlerin sınıf sayıları, $\sqrt{\lvert d_K \rvert}$'ye karşı. Koyu noktalar $3 \mid h_K$ olan $84$ cisimdir. Doğru $h = \sqrt{\lvert d_K\rvert}$'dir. Yüksekliği $1$ olan son nokta $d_K = -163$'tür.
:::

Yöntemimiz büyük diskriminantlar için yavaştır, çünkü $M_K$'nin altındaki asalların sayısı, bir logaritma çarpanı farkıyla, $\sqrt{\lvert d_K\rvert}$ gibi büyür. Genelleştirilmiş Riemann hipotezi doğruysa normu en çok $12(\log\lvert d_K\rvert)^2$ olan asallar $\operatorname{Cl}(K)$'yi üretir [@bach1990]. Büyük cisimler için programlar böyle daha küçük bir sınır ve rastgele bağıntılar kullanır ve aynı zamanda birimleri de hesaplar [@cohen1993, Kısım 6.5]. Ayrı bir kontrol hipotezi ortadan kaldırana kadar cevapları ona bağlıdır.

::: check chk:fcls-machine
1. İki üretecin bağıntıları $(2, 1)$ ve $(0, 3)$ olsun ve başka bağıntı bilinmesin. $G$'yi hesaplayın. $G \cong \operatorname{Cl}(K)$'yi ispatlamak için hangi idealler test edilmelidir?
2. Bir arama $2, 6$ çarpanlarını döndürüyor. Hangi sınıf sayıları olasıdır?
3. $G$'yi aşikâr bulan bir arama neden ikinci bir yarı gerektirmez?
:::
