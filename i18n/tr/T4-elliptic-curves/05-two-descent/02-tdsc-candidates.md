---
title: Adaylar ve örtüler
source: content/T4-elliptic-curves/05-two-descent/02-tdsc-candidates.md
source_hash: "f1f2ea95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde $(\mathbb{Q}^\times/\mathbb{Q}^{\times 2})^2$ grubu sonsuzdur. Bu kısım, $\delta$'nın görüntüsünün sonlu bir kümede yer aldığını gösterir ve bu kümenin her elemanını bir eğri hakkında bir soruya çevirir.

## Sonlu bir liste

Bundan sonra $K = \mathbb{Q}$ alınır ve $e_1, e_2, e_3$ tam sayılardır. $(e_1 - e_2)(e_1 - e_3)(e_2 - e_3)$ çarpımını bölen asalların kümesine $S$ deyin.

::: theorem thm:tdsc-image-finite (Görüntü sonludur)
$E$, @eq:tdsc-full-two ile verilen eğri olsun ve $e_1$, $e_2$, $e_3$ farklı tam sayılar olsun. Her $P \in E(\mathbb{Q})$ için $\delta(P) = (d_1, d_2)$ yazın; burada $d_1$ ve $d_2$ karesiz tam sayılardır. O zaman $d_1$'in her asal çarpanı $(e_1 - e_2)(e_1 - e_3)$'ü böler ve $d_2$'nin her asal çarpanı $(e_2 - e_1)(e_2 - e_3)$'ü böler. Özel olarak $\delta(E(\mathbb{Q}))$ sonludur.
:::

::: proof
$O$ ve $T_i$ noktaları için iddia, $\delta(T_i)$ değerlerinden okunabilir. $P = (x, y)$ olsun, $y \neq 0$ olsun ve $p$, $v_p(x - e_1)$ değeri tek sayı olan bir asal olsun. $p$'nin $(e_1 - e_2)(e_1 - e_3)$'ü böldüğünü gösterelim.

$v_p(x) < 0$ ise $e_i$ tam sayı olduğundan her $i$ için $v_p(x - e_i) = v_p(x)$ olur. Böylece $2v_p(y) = 3v_p(x)$ ve $v_p(x)$ çifttir; bu, $p$'nin seçimiyle çelişir. Demek ki $v_p(x) \geq 0$ ve $v_p(x - e_1) \geq 1$. $p$, $e_1 - e_2$'yi de $e_1 - e_3$'ü de bölmeseydi, $x - e_2 = (x - e_1) + (e_1 - e_2)$ için $v_p = 0$ olurdu, $x - e_3$ için de öyle. O zaman $2v_p(y) = v_p(x - e_1)$ tek sayı olurdu ve bu imkânsızdır.

$d_1$'in asal çarpanları $v_p(x - e_1)$ değeri tek sayı olan $p$ asallarıdır, dolayısıyla $(e_1 - e_2)(e_1 - e_3)$'ü bölerler. $e_1$ yerine $e_2$ alınan aynı argüman, $d_2$ için iddiayı verir.
:::

Demek ki $d_1$, $(e_1 - e_2)(e_1 - e_3)$'ün karesiz bölenleri üzerinde iki işaretle de dolaşır, $d_2$ ise $(e_2 - e_1)(e_2 - e_3)$'ün karesiz bölenleri üzerinde yine iki işaretle dolaşır. Bu ikililer adaylardır. İki çarpımın sırasıyla $s_1$ ve $s_2$ farklı asal çarpanı varsa $2^{s_1 + 1} \cdot 2^{s_2 + 1}$ aday vardır. $y^2 = x^3 - 36x$ için çarpımlar $-36$ ve $72$'dir, bu yüzden $d_1, d_2 \in \{\pm 1, \pm 2, \pm 3, \pm 6\}$ olur ve 64 aday vardır.

İspat, $v_p$ değerlemesinden başka bir şey kullanmaz. $p$-adik sayılar üzerindeki noktalar için kelimesi kelimesine işler ve @sec:tdsc-selmer bu gerçeğe ihtiyaç duyacaktır.

## Görüntüden rank

Görüntünün büyüklüğü rankı verir. @thm:mord-mordell gereğince $E(\mathbb{Q})$'nun sonlu üreteçli olduğunu ve @def:mord-rank gereğince $r$ rankının $\mathbb{Z}$ çarpanlarının sayısı olduğunu hatırlayın.

::: theorem thm:tdsc-rank-formula (Rank formülü)
$E$, @eq:tdsc-full-two ile verilen eğri olsun, $e_i$ farklı tam sayılar olsun ve $r$, $E(\mathbb{Q})$'nun rankı olsun. O zaman $\delta(E(\mathbb{Q}))$ tam olarak $2^{r + 2}$ elemanlıdır.
:::

::: proof
@thm:fab-structure gereğince $T$ sonlu olmak üzere $E(\mathbb{Q}) \cong \mathbb{Z}^r \times T$ olur. Böylece $E(\mathbb{Q})/2E(\mathbb{Q}) \cong (\mathbb{Z}/2\mathbb{Z})^r \times T/2T$. Sonlu bir değişmeli grupta $t \mapsto 2t$ dönüşümünün çekirdeği $T[2]$, görüntüsü $2T$'dir, bu yüzden $|T/2T| = |T|/|2T| = |T[2]|$. Burada $T[2] = E(\mathbb{Q})[2]$, @prop:tors-order-two gereğince dört elemanlıdır. Böylece $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun $2^r \cdot 4$ elemanı vardır ve @thm:tdsc-descent-hom bu grubu $\delta(E(\mathbb{Q}))$ üzerine birebir örten olarak eşler.
:::

Burulma alt grubunun görüntüsü $\delta(E(\mathbb{Q})_{\mathrm{tors}})$ her zaman tam olarak dört elemanlıdır. $2P \in T$ olan bir $P$ noktası $T$'nin kendisindedir, bu yüzden $T \cap 2E(\mathbb{Q}) = 2T$ olur ve @thm:tdsc-descent-hom, $\delta(T) \cong T/2T$ verir. Yukarıdaki ispattaki sayım yalnızca $T$'nin, $T[2]$ alt grubunun mertebesi 4 olan sonlu bir değişmeli grup olduğunu kullanır ve $|T/2T| = 4$ verir. $E(\mathbb{Q})$'nun mertebesi 4 olan bir noktası yoksa bu dört eleman $\delta(O)$, $\delta(T_1)$, $\delta(T_2)$, $\delta(T_3)$'tür ve bunlar farklıdır. Yani rankın 0 olması, görüntünün $\delta(E(\mathbb{Q})_{\mathrm{tors}})$ kümesinden büyük olmaması demektir ve her fazladan bağımsız nokta görüntüyü iki katına çıkarır.

## 2-örtüler

Hangi adaylar $\delta$'nın değeridir? $(d_1, d_2)$ bir aday olsun ve $y \neq 0$ olan bir $P = (x, y)$ noktası için $\delta(P) = (d_1, d_2)$ olduğunu varsayın. O zaman bazı $u$, $v$ rasyonel sayıları için $x - e_1 = d_1u^2$ ve $x - e_2 = d_2v^2$ olur. $(x - e_1)(x - e_2)(x - e_3) = y^2$ olduğundan, bir $w$ rasyonel sayısı için $x - e_3 = d_1d_2w^2$ de olur. $x$'i yok etmek, $u$, $v$, $w$ cinsinden iki denklem verir.

::: definition def:tdsc-covering (2-örtü)
$d_1, d_2 \in \mathbb{Q}^\times$ olsun. $E$'nin $C_{d_1, d_2}$ **2-örtü**sü (2-covering), $[u : v : w : t]$ koordinatlı $\mathbb{P}^3$ projektif uzayında şu denklemlerle verilen eğridir:
$$ d_1u^2 - d_2v^2 = (e_2 - e_1)t^2 , \qquad d_1u^2 - d_1d_2w^2 = (e_3 - e_1)t^2 . $$ {#eq:tdsc-covering}
Bu eğrinin $E$'ye giden dönüşümü, $t = 1$ olan bir noktayı $(x, y) = (e_1 + d_1u^2, \; d_1d_2uvw)$ noktasına gönderir.
:::

Her denklem $\mathbb{P}^3$'te bir kuadrik yüzeydir ve $C_{d_1, d_2}$ bunların kesişimidir (@fig:tdsc-covering). Doğrudan bir kontrol, dönüşümün $E$'ye gittiğini gösterir: $x - e_1 = d_1u^2$, $x - e_2 = d_2v^2$, $x - e_3 = d_1d_2w^2$ ve $y^2$ bu üçünün çarpımıdır.

::: figure fig:tdsc-covering {fig=t4-tdsc-covering width=0.95}
$y^2 = x^3 - 36x$ eğrisinin $t = 1$ uzayındaki $C_{-3,-1}$ 2-örtüsü. Solda: $v^2 - 3u^2 = 6$ ve $u^2 + w^2 = 2$ kuadrikleri, biri $v > 0$, diğeri $v < 0$ olan iki kapalı eğride kesişir. $(u, v, w) = (1, 3, 1)$ rasyonel noktası işaretlenmiştir. Sağda: $(u, v, w) \mapsto (-3u^2, 3uvw)$ dönüşümü iki eğriyi de $E$'nin ovali üzerine gönderir ve $(1, 3, 1)$ noktasını $P = (-3, 9)$ noktasına gönderir.
:::

::: proposition prop:tdsc-covering-point (Örtülerin noktaları ve iniş dönüşümünün değerleri)
$d_1, d_2$ sıfırdan farklı rasyonel sayılar olsun. O zaman ancak ve ancak $C_{d_1, d_2}$ eğrisinin bir rasyonel noktası varsa $(d_1, d_2) \in \delta(E(\mathbb{Q}))$ olur. $t = 0$ olan noktalar yalnızca $(d_1, d_2) = (1, 1)$ olduğunda vardır ve $O$'ya gider. $u = 0$, $v = 0$ ya da $w = 0$ olan noktalar sırasıyla $T_1$, $T_2$ ya da $T_3$'e gider.
:::

::: proof
$P = (x, y) \in E(\mathbb{Q})$ olsun, $\delta(P) = (d_1, d_2)$ ve $y \neq 0$ olsun. Yukarıdaki gibi $u, v \neq 0$ olmak üzere $x - e_1 = d_1u^2$ ve $x - e_2 = d_2v^2$ olur; sonra $w = y/(d_1d_2uv)$ için $x - e_3 = d_1d_2w^2$ olur. Böylece $[u : v : w : 1] \in C_{d_1, d_2}(\mathbb{Q})$. $P = T_1$ ise sınıflar, $s, s'$ rasyonel sayıları için $d_2 = (e_1 - e_2)s^2$ ve $d_1d_2 = (e_1 - e_3)s'^2$ olduğunu söyler. O zaman $[0 : 1/s : 1/s' : 1]$ bir noktadır. $T_2$, $T_3$ durumları $v = 0$, $w = 0$ ile aynıdır. $P = O$ ise $(d_1, d_2) = (1, 1)$ ve $[1 : 1 : 1 : 0]$ bir noktadır.

Tersine, $[u : v : w : t]$ bir rasyonel nokta olsun. $t = 0$ ise $d_1u^2 = d_2v^2$ ve $u^2 = d_2w^2$ olur. Burada $u \neq 0$ olur, çünkü aksi hâlde bütün koordinatlar sıfırlanır. Bu yüzden $d_2$ bir karedir ve $d_1$ de öyle. $t \neq 0$ ise $t = 1$ olacak şekilde ölçekleyin ve $P = (x, y)$ görüntü olsun. $e_i$ farklı olduğundan $u$, $v$, $w$ sayılarından en çok biri 0'dır. Hiçbiri 0 değilse $y \neq 0$ olur ve $\delta(P) = (d_1u^2, d_2v^2) = (d_1, d_2)$ elde edilir. $u = 0$ ise $P = T_1$ olur ve denklemler $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ içinde $d_2 = e_1 - e_2$ ve $d_1d_2 = e_1 - e_3$ verir, yani $(d_1, d_2) = \delta(T_1)$. $v = 0$ ve $w = 0$ durumları aynıdır.
:::

@thm:tdsc-image-finite ile birlikte bu, bir yöntem verir. $E$'nin **tam 2-iniş**i (complete 2-descent) adayları listeler, her aday için örtüsünün bir rasyonel noktası olup olmadığına karar verir ve olanları sayar. Sayı $2^{r+2}$'dir.

Nokta aramak, programlaması kolay olan yarıdır.

::: algorithm alg:tdsc-search (Bir örtüde nokta arayın)
Girdi: $e_1, e_2, e_3$ kökleri, bir $(d_1, d_2)$ adayı ve bir $B$ sınırı.

1. $0 \leq a \leq B$ ve $1 \leq b \leq B$ olan her aralarında asal $a$, $b$ tam sayı ikilisi için $u = a/b$ ve $x = e_1 + d_1u^2$ olsun.
2. $x - e_2$, $d_2$ çarpı sıfırdan farklı bir kare ise ve $x - e_3$, $d_1d_2$ çarpı sıfırdan farklı bir kare ise, $E$'nin $y = \sqrt{(x - e_1)(x - e_2)(x - e_3)}$ olan $(x, y)$ noktasını döndürün.
3. Bir $i$ için $x = e_i$ ise ve $\delta(T_i)$, $(d_1, d_2)$'ye eşitse $T_i$'yi döndürün.
4. Hiçbir $u$ sonuç vermezse aramanın başarısız olduğunu bildirin.
:::

Başarı, $(d_1, d_2)$'nin görüntüde olduğunu ispatlar. Başarısızlık hiçbir şey ispatlamaz: nokta sınırın ötesinde olabilir ya da hiç nokta olmayabilir. Diğer yarı, yani bir örtünün rasyonel noktası olmadığını ispatlamak, sonraki kısmın yerel testlerini gerektirir.

::: check chk:tdsc-candidates
1. $e_1 = 0$, $e_2 = 1$, $e_3 = -1$ olan $y^2 = x^3 - x$ eğrisi için $d_1$ adaylarını ve $d_2$ adaylarını listeleyin.
2. Bir eğri için $|\delta(E(\mathbb{Q}))| = 16$. Rankı kaçtır?
3. $y^2 = x^3 - x$ eğrisinin $C_{-1,-1}$ örtüsünü yazın ve üzerinde bir rasyonel nokta bulun.
:::
