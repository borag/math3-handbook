---
title: Aralıklarla bir oyun
source: content/T8-diophantine-approximation/11-metric-approximation/06-dmet-schmidt-game.md
source_hash: "3ddd9cf2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kötü yaklaşılabilir sayıların kümesinin ölçüsü $0$'dır (@exr:dmet-bad-null). Boyutunun $1$ olduğunu bir Cantor kümesi gösterebilir. Schmidt daha iyi bir ispat buldu: iki oyunculu bir oyun. Bu oyun boyutu verir ve böyle kümelerin, sonsuz tane olduklarında bile, ortak noktaları olduğunu gösterir.

::: definition def:dmet-schmidt-game (Schmidt oyunu ve kazandıran kümeler) {lean="none: Mathlib has no topological games of this kind"}
$\alpha, \beta \in (0, 1)$ ve $S \subseteq \mathbb{R}$ olsun. **Schmidt oyunu**nda (Schmidt's game) Bob önce yarıçapı herhangi bir $\rho > 0$ olan kapalı bir $B_0$ aralığı seçer. Sonra Alice yarıçapı $\alpha\rho$ olan kapalı bir $A_1 \subseteq B_0$ aralığı seçer, Bob yarıçapı $\alpha\beta\rho$ olan bir $B_1 \subseteq A_1$ seçer ve oyun böyle sürer. Yarıçap, Alice'in her hamlesinde $\alpha$ ile, Bob'un her hamlesinde $\beta$ ile çarpılır. Bütün aralıklarda bulunan tek bir $\xi$ noktası vardır. $\xi \in S$ ise Alice kazanır.

Alice'in, Bob'un bütün hamlelerine karşı kazanan bir stratejisi varsa $S$ kümesine $(\alpha, \beta)$-kazandıran denir. Her $\beta \in (0, 1)$ için $(\alpha, \beta)$-kazandıran ise kümeye $\alpha$-kazandıran denir. En az bir $\alpha$ için $\alpha$-kazandıran olan kümeye **kazandıran küme** (winning set) denir.
:::

Alice çoğu zaman, @fig:dmet-game içindeki gibi, bir $z$ noktasından uzak durmak ister.

::: figure fig:dmet-game {fig=t8-dmet-game width=0.95}
$\alpha = \beta = \frac12$ ile iki tur. Her hamleye bir satır karşılık gelir ve zaman aşağı doğru ilerler. $z$'nin çevresindeki koyu aralık yasaktır. Alice iki kez ondan uzaklaşır ve bundan sonra Bob'un hiçbir hamlesi ona ulaşamaz.
:::

::: theorem thm:dmet-winning-dimension (Schmidt) {lean="none: Mathlib has dimH but no winning sets"}
$S \subseteq \mathbb{R}$ bir kazandıran küme ise, her açık $I \neq \emptyset$ aralığı için $S \cap I$ kümesinin Hausdorff boyutu $1$'dir.
:::

::: proof
$S$ kümesi $\alpha$-kazandıran olsun, $N \geq 3$ bir tam sayı olsun ve $\beta = \frac1N$ alalım. Alice bir kazanma stratejisiyle oynar. Bob, uzunluğu $\ell_0$ olan bir $B_0 \subseteq I$ aralığıyla başlar.

*Aynı anda birçok oyun.* Alice uzunluğu $\ell$ olan bir aralık seçtiğinde, bu aralığı uzunluğu $\frac\ell N$ olan yan yana $N$ kapalı aralığa bölelim. Bob birinciyi, üçüncüyü, beşinciyi ve böyle devam edenleri göz önüne alır. Bunlar $M \geq \frac N2$ hamledir ve aralarındaki boşluklar en az $\frac\ell N$ olur. $M$ hamlenin hepsini, her birine Alice'in verdiği cevapla birlikte izleriz. $k$ tur sonra, uzunluğu $\ell_k = \ell_0(\frac\alpha N)^k$ olan $M^k$ aralık vardır. Bunlardan ikisi arasındaki uzaklık en az $\ell_k$'dir. $E_k$ bunların birleşimi ve $E = \bigcap E_k$ olsun. $E$'nin her noktası, Alice'in kendi stratejisiyle oynadığı bir oyunun sonucudur. Demek ki $E \subseteq S \cap I$.

*Kütle.* @sec:dmet-jarnik kısmındaki gibi, $E_k$'nin her aralığına $M^{-k}$ kütlesini veren ve $\mu(E) = 1$ koşulunu sağlayan bir $\mu$ ölçüsü vardır. $U$, çapı $d$ olan kapalı bir küme olsun ve $\ell_{k+1} \leq d < \ell_k$ sağlansın. $U$, $E_k$'nin en çok bir aralığıyla kesişir, dolayısıyla $\mu(U) \leq M^{-k}$. $s = \frac{\log M}{\log(N/\alpha)}$ olsun. O zaman $(\ell_{k+1}/\ell_0)^s = M^{-k-1}$ ve buradan $\mu(U) \leq M(d/\ell_0)^s$ elde edilir. Kütle dağılımı ilkesi (N6, @thm:haus-mass-distribution) gereğince şu geçerlidir:
$$ \dim_H(S \cap I) \geq \frac{\log M}{\log(N/\alpha)} \geq \frac{\log N - \log2}{\log N + \log(1/\alpha)} . $$ {#eq:dmet-winning-dimension}
Burada $\alpha$ sabittir ve $S$ kümesi her $N \geq 3$ için $(\alpha, \frac1N)$-kazandırandır. $N \to \infty$ için sağ taraf $1$'e yakınsar.
:::

::: proposition prop:dmet-winning-intersection (Sonsuz tane kazandıran küme) {lean="none: Mathlib has no winning sets"}
$0 < \alpha < 1$ olsun. $S_1, S_2, \dots$ kümeleri $\alpha$-kazandıran ise $\bigcap_jS_j$ de $\alpha$-kazandırandır. $S$ kümesi $\alpha$-kazandıran ise her $S + t$ ötelemesi de öyledir.
:::

::: proof
Bob $\beta$ ile oynasın ve Alice'in hamlelerini $1, 2, 3, \dots$ ile numaralayalım. Alice $1, 3, 5, \dots$ hamlelerini $S_1$ için, $2, 6, 10, \dots$ hamlelerini $S_2$ için ve genel olarak $k \equiv 2^{j-1} \pmod{2^j}$ hamlelerini $S_j$ için kullanır. $S_j$ için yapılan iki hamle arasında Alice'in $2^j - 1$ başka hamlesi ve Bob'un $2^j$ hamlesi vardır. Bunlar birlikte yarıçapı $\beta_j = \beta(\alpha\beta)^{2^j-1}$ ile çarpar. Demek ki $S_j$ için yapılan hamleler, $S_j$ için $\alpha$ ve $\beta_j$ sayılarıyla oynanan bir oyuna aittir ve bu oyunda aradaki her şey Bob'un bir hamlesi sayılır. Alice bu oyunun bir kazanma stratejisini izler. Bütün $j$'ler için oyunların sonucu aynı $\xi$'dir ve bu nokta her $S_j$'nin içindedir.

$S + t$ için Alice bütün aralıkları $-t$ kadar kaydırır ve $S$ için oynar.
:::

## Kötü yaklaşılabilir sayılar kazanır

$\mathrm{Bad}$ kötü yaklaşılabilir sayıların kümesi olsun: yani öyle gerçek $\xi$ sayıları ki, bir $c > 0$ sayısı vardır ve bütün kesirler için $\lvert\xi - \frac pq\rvert \geq \frac c{q^2}$ sağlanır.

::: theorem thm:dmet-bad-winning (Schmidt) {lean="none: Mathlib has neither winning sets nor badly approximable numbers"}
$\mathrm{Bad}$ kümesi $0 < \alpha \leq \frac12$ için $\alpha$-kazandırandır.
:::

Fikir şudur: Alice her kesrin çevresindeki $\frac c{q^2}$ yarıçaplı aralıktan kaçınmak zorundadır. Kesirleri $q$'ya göre sıralar. Yuvarın yarıçapı $\frac1{q^2}$'den biraz küçük olduğunda, yuvarın yakınında böyle yalnızca bir kesir vardır ve Alice ondan kaçar.

::: proof
$\beta \in (0, 1)$ ve $\gamma = 1 - 2\alpha + \alpha\beta$ olsun. O zaman $0 < \gamma < 1$.

*Kaçmak.* Bob'un aralığının merkezi $b$, yarıçapı $\rho$ olsun ve $z$ bir nokta olsun. Alice aralığını $z$'den olabildiğince uzağa koyar, dolayısıyla merkezi $b + (1 - \alpha)\rho$ ya da $b - (1 - \alpha)\rho$ olur. Bob'un sonraki aralığının merkezi bundan en çok $\alpha(1 - \beta)\rho$ kadar farklıdır. Demek ki merkezin $z$'ye uzaklığı bu turda en az şu kadar büyür:
$$ (1 - \alpha)\rho - \alpha(1 - \beta)\rho = \gamma\rho $$ {#eq:dmet-run}
$(\alpha\beta)^t \leq \frac\gamma2$ olacak şekilde bir $t$ seçelim. Bu türden $t$ tur sonra merkezin $z$'ye uzaklığı en az $\gamma\rho$, yarıçap ise en çok $\frac{\gamma\rho}2$ olur. Demek ki aralığın her noktasının $z$'ye uzaklığı en az $\frac{\gamma\rho}2$'dir.

*Alice'in planı.* $R = (\alpha\beta)^{-t}$ olsun. Alice, Bob'un yarıçapı $r \leq \frac1{4R}$ olan bir aralığı oluncaya kadar istediği hamleleri yapar. $c = \frac{\gamma r}2$ olsun. Buradan sonra oyun, her biri $t$ turluk aşamalardan oluşur. Aşama $j$, $rR^{1-j}$ yarıçapıyla başlar ve $R^{j-1} \leq q^2 < R^j$ koşulunu sağlayan sadeleşmiş $\frac pq$ kesirlerine aittir. Böyle bir kesrin çevresindeki $\frac c{q^2}$ yarıçaplı açık aralık, aşamanın başında Bob'un aralığıyla kesişiyorsa bu kesre tehlikeli diyelim.

*En çok biri tehlikelidir.* Aşama $j$'nin farklı iki kesri arasındaki uzaklık en az $\frac1{qq'} > R^{-j}$ olur. Tehlikeli iki kesir arasındaki uzaklık ise en çok şudur:
$$ 2rR^{1-j} + 2cR^{1-j} \leq \bigl(\tfrac12 + \tfrac\gamma4\bigr)R^{-j} < R^{-j} . $$ {#eq:dmet-one-danger}
Demek ki en çok bir tane vardır: $z = \frac pq$. Varsa Alice $t$ tur boyunca ondan kaçar. Bu turlardan sonra aralığın her noktasının $z$'ye uzaklığı en az $\frac\gamma2rR^{1-j} = cR^{1-j} \geq \frac c{q^2}$ olur. Böyle bir kesir yoksa Alice istediği hamleleri yapar.

Her $q$ bir aşamaya ait olduğu için, oyunun sonucu olan $\xi$'nin her $\frac pq$ kesrine uzaklığı en az $\frac c{q^2}$'dir. Demek ki $\xi \in \mathrm{Bad}$.
:::

Demek ki $\mathrm{Bad}$ kümesinin ölçüsü $0$, boyutu $1$'dir. @prop:dmet-winning-intersection gereğince bu küme kendi ötelemelerinin her biriyle kesişir ve $t_1, t_2, \dots$ gerçek sayıları için bütün $\mathrm{Bad} + t_i$ kümelerinin kesişiminin boyutu yine $1$'dir. Demek ki ölçü anlamında küçük olan bir küme, bir oyun için büyük olabilir. @exr:dmet-sum-of-two bunu, her gerçek sayıyı kötü yaklaşılabilir iki sayının toplamı olarak yazmak için kullanır.

::: example ex:dmet-game (Altın oranın yakınında bir aşama)
$\alpha = \beta = \frac12$ ve $r = \frac1{64}$ olsun. O zaman $\gamma = \frac14$, $t = 2$, $R = 16$ ve $c = \frac1{512}$ olur. Aşama $j$, $4^{j-1} \leq q < 4^j$ paydalarına aittir.

$\theta = \frac{\sqrt5-1}2$ olsun. Bu sayı bütün kesirler için $q^2\lvert\theta - \frac pq\rvert \geq 1 - \theta = 0.38\ldots$ eşitsizliğini sağlar. Bob'un aralığının merkezi, aşama $j$'nin başında $\theta$ ise hiçbir kesir tehlikeli değildir, çünkü $q^2(rR^{1-j} + \frac c{q^2}) < \frac14 + \frac1{512}$. Alice seçiminde serbesttir.

Şimdi Bob, $\theta$'nın bir yakınsayanı olan $\frac35$ kesri için oynasın. Aşama 2'nin $\frac35$ merkezi ve $\frac1{1024}$ yarıçapıyla başladığını varsayalım. Şimdi $z = \frac35$ tehlikelidir. Alice, $\frac35$'te biten sol yarıyı alır. Bob gidebildiği kadar geri gider: merkez $\frac35 - \frac1{4096}$, yarıçap $\frac1{4096}$ olur. Alice yine sol yarıyı alır ve şimdi aralık $\frac35 - \frac1{4096}$ noktasında biter. Sonraki her noktanın $\frac35$'e uzaklığı en az bu kadardır ve $\frac1{4096} > \frac c{25} = \frac1{12800}$.
:::

Programımızın `Play` fonksiyonu bu durumda kesin kesirlerle Alice için oynar. `Danger` tehlikeli kesirleri bulur, `Away` ise $z$'den uzaklaşma hamlesidir.

```go file=examples/T8/metric/dmet_game.go region=game
// Play lets Alice play for alpha = beta = 1/2 with c = 1/512. The first ball
// has the radius 1/64. A stage has two rounds and divides the radius by 16. In
// stage j the denominators are those with 4^(j-1) <= q < 4^j. It returns the
// last ball and the number of stages with a dangerous fraction.
func Play(b Ball, stages int, bob func(Ball) Ball) (last Ball, danger int) {
    half, c := big.NewRat(1, 2), big.NewRat(1, 512)
    for q := int64(1); stages > 0; stages, q = stages-1, 4*q {
        z := b.C
        if d := Danger(b, q, 4*q, c); len(d) > 0 {
            z, danger = d[0], danger+1
        }
        for range 2 {
            b = bob(Away(b, z, half))
        }
    }
    return b, danger
}
```

Bob beş aşamada $\frac12$ için oynarsa, son aralığın bütün noktalarının açılımları $[0; 2, 47, 1, 1, 5]$ ile başlar. Bir yakınsayanın hatası gereğince (T1, @thm:cfr-error) hiçbir kısmi bölüm $\frac1c = 512$'den büyük olamaz.

::: check chk:dmet-schmidt-game
1. İrrasyonel sayıların kümesi kazandıran bir küme midir?
2. $\frac12 \notin S$ olan bir $S$ kümesi, $\alpha > \frac12$ için $\alpha$-kazandıran olabilir mi?
3. @thm:dmet-bad-winning ile verilen teoremin ispatı $\alpha \leq \frac12$ koşulunu nerede kullanır?
:::
