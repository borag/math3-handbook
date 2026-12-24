---
title: Üniter matris grupları
source: content/G17-geometric-group-theory/03-growth/07-grow-unitary.md
source_hash: "ef7df2cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Harmonik fonksiyonlar, üzerinde $G$'nin etki ettiği sonlu boyutlu bir uzay verir. Sonraki kısımda bunu üniter matrislerle bir etki hâline getiririz. Bu yüzden hangi üniter matris gruplarının polinom büyümeli olduğunu sorarız. Cevap güçlüdür: yalnızca sanal değişmeli olanlar. Örneğin Heisenberg grubu, üniter matrislerden oluşan bir gruba izomorf değildir.

Bu kısımda $\|g\|$, $n$ satırlı bir karmaşık matrisin operatör normudur ve $U(n)$ üniter matrislerin grubudur. $u \in U(n)$ için, bütün $g$'ler ve bütün $v \in U(n)$ için $\|ugv\| = \|g\|$ olur. Cevabın nedeni bir sonraki eşitsizliktir. $1$ yakınında komütatör, $1$'e çarpanlarından çok daha yakındır.

::: lemma lem:grow-commutator (1 yakınında komütatörler)
$g, h \in U(n)$ için $\|[g, h] - 1\| \leq 2 \, \|g - 1\| \, \|h - 1\|$ olur.
:::

::: proof
$[g, h] - 1 = (gh - hg) g^{-1}h^{-1}$ ve $gh - hg = (g - 1)(h - 1) - (h - 1)(g - 1)$ eşitlikleri vardır.
:::

::: example ex:grow-rotations (İki dönme)
$\mathbb{R}^3$'ün $\alpha \in [0, \pi]$ açısıyla bir $g$ dönmesi, özdeğerleri $1, e^{\pm i\alpha}$ olan bir üniter matristir. Bu yüzden $\|g - 1\| = 2 \sin \frac{\alpha}{2}$ olur. $h$, $g$'nin eksenine dik bir eksen etrafında $\beta$ açısıyla bir dönme olsun. O zaman $[g, h]$ bir $\gamma$ açısıyla dönmedir ve bu açı şunu sağlar:
$$ \sin \frac{\gamma}{4} = \sin \frac{\alpha}{2} \, \sin \frac{\beta}{2} . $$ {#eq:grow-rotation-angle}
Bu, birim kuaterniyonların çarpımından çıkar ve @fig:grow-commutator için yazılan program bunu matrislerle kontrol eder. $\alpha = \beta = 30°$ için bu $\gamma = 15.4°$ verir, $\alpha = \beta = 3°$ için ise $\gamma = 0.157°$ verir (@fig:grow-commutator).
:::

::: figure fig:grow-commutator {fig=g17-grow-commutator width=1.0}
Dik eksenler etrafında aynı $\alpha$ açısıyla iki dönmenin komütatörü. (a) @eq:grow-rotation-angle ile bulunan, $[g, h]$'nin $\gamma$ açısı. Kesikli çizgi $\gamma = \alpha$ doğrusudur. $62.6°$'nin altında komütatör $1$'e $g$ ve $h$'den daha yakındır. (b) Küre üzerindeki bir nokta $h^{-1}$, $g^{-1}$, $h$ ve $g$ ile, her seferinde bir eksen etrafında $30°$ hareket eder. Bitiş, başlangıcın yakınındadır.
:::

::: theorem thm:grow-unitary (Polinom büyümeli üniter gruplar)
$\Gamma$, $U(n)$'nin polinom büyümeli, sonlu üreteçli bir alt grubu olsun. O zaman $\Gamma$ sanal değişmelidir.
:::

*Plan.* $1$ yakınındaki elemanlar sonlu indeksli bir alt grup üretir. Bu alt grubun skaler olmayan bir merkezî elemanı varsa, bu elemanın özuzayları matrisleri küçültür. Yoksa tekrar tekrar komütatör alırız. Bu, $1$'e hızla giden bir $h_1, h_2, \dots$ dizisi verir ve bu dizinin elemanlarının çarpımları polinom büyüme için fazla sayıdadır.

::: proof
$n$ üzerinde tümevarım kullanırız. $U(1)$ grubu değişmelidir. $n \geq 2$ olsun ve teorem daha küçük matrisler için doğru olsun. $\Gamma$'nın büyümesi, bir $d \geq 1$ tam sayısıyla en çok $Ck^d$ olsun. Şunları alalım:
$$ q = 2^{d+1} - 1 , \qquad 0 < \epsilon \leq \frac{1}{16q} , \qquad \epsilon < 2 \sin \frac{\pi}{n} . $$

*Adım 1: $1$ yakınındaki elemanlar.* $\Gamma_\epsilon$, $\Gamma$'nın $\|g - 1\| \leq \epsilon$ koşulunu sağlayan bütün $g \in \Gamma$ elemanlarıyla üretilen alt grubu olsun. $U(n)$ grubu kompakttır, bu yüzden çapı en çok $\epsilon$ olan sonlu sayıda kümenin birleşimidir. $g$ ve $g'$ aynı kümedeyse $\|g^{-1}g' - 1\| = \|g' - g\| \leq \epsilon$ olur, dolayısıyla $g' \in g\Gamma_\epsilon$ olur. Demek ki $\Gamma_\epsilon$, $\Gamma$ içinde sonlu indekslidir. Bu yüzden sonlu üreteçlidir. Sonlu bir üreteç kümesinin her elemanı, $\Gamma$'nın $1$'e uzaklığı en çok $\epsilon$ olan sonlu sayıda elemanının çarpımıdır. Bu yüzden $\Gamma_\epsilon$'un, bütün $s \in S'$ için $\|s - 1\| \leq \epsilon$ olan sonlu, simetrik bir $S'$ üreteç kümesi vardır. @prop:grow-invariant gereğince $\Gamma_\epsilon$'un $S'$ için büyüme fonksiyonu, bir $C'$ ile en çok $C'k^d$ olur. $\Gamma_\epsilon$'un sanal değişmeli olduğunu gösteririz.

*Adım 2: skaler olmayan bir merkezî eleman.* $\Gamma_\epsilon$'un merkezinin böyle bir $z$ içerdiğini varsayalım. O zaman $\mathbb{C}^n$, $z$'nin $E_1, \dots, E_k$ özuzaylarının ortogonal toplamıdır ve $k \geq 2$ olur. $\Gamma_\epsilon$'un her elemanı $z$ ile değişmelidir, bu yüzden her $E_i$'yi korur. $\Gamma_\epsilon$'un $U(E_i)$ içindeki görüntüsü $\Gamma_\epsilon$'un bir bölümüdür, bu yüzden polinom büyümelidir. Tümevarım gereğince sonlu indeksli değişmeli bir alt grubu vardır. Bu $k$ alt grubun ters görüntülerinin kesişimi $\Gamma_\epsilon$ içinde sonlu indekslidir. Bu kesişimin iki elemanının komütatörü her $E_i$ üzerinde $1$'dir, bu yüzden $1$'dir. Bu alt grup değişmelidir.

*Adım 3: bir komütatör dizisi.* Şimdi $\Gamma_\epsilon$'un her merkezî elemanı bir skaler olsun. Bütün $s \in S'$ elemanları skalerse $\Gamma_\epsilon$ değişmelidir. Değilse $h_1 \in S'$ skaler olmayan bir eleman olsun. $h_k \in \Gamma_\epsilon$ skaler değilse merkezî değildir, bu yüzden $h_{k+1} = [s, h_k] \neq 1$ olacak şekilde bir $s \in S'$ vardır. @lem:grow-commutator gereğince şu elde edilir:
$$ 0 < \|h_{k+1} - 1\| \leq 2\epsilon \, \|h_k - 1\| . $$ {#eq:grow-shrinking}
$h_{k+1}$'in bir $\zeta$ skaleri olduğunu varsayalım. Bu eleman bir komütatördür, bu yüzden determinantı $\zeta^n = 1$ olur. $\zeta \neq 1$ olduğundan $\|h_{k+1} - 1\| = |\zeta - 1| \geq 2 \sin \frac{\pi}{n} > \epsilon$ buluruz. Ama @eq:grow-shrinking bunun $\epsilon$'dan küçük olduğunu söyler. Demek ki $h_{k+1}$ skaler değildir ve dizi sonsuza kadar sürer. Uzunluklar $|h_1| = 1$ ve $|h_{k+1}| \leq 2|h_k| + 2$ koşullarını sağlar, bu yüzden $|h_k| \leq 3 \cdot 2^{k-1}$ olur.

*Adım 4: birçok çarpım.* $m \geq 1$ olsun. Şu $(q + 1)^m$ çarpımın birbirinden farklı olduğunu iddia ediyoruz:
$$ h_1^{i_1} h_2^{i_2} \cdots h_m^{i_m} , \qquad 0 \leq i_1, \dots, i_m \leq q , $$
Bunlardan ikisinin eşit olduğunu varsayalım, $j$ üslerin farklı olduğu ilk indis olsun ve $e > 0$ oradaki üslerin farkı olsun. Soldaki eşit çarpanları sadeleştirelim. O zaman $h_j^e$, $h_{j+1}, \dots, h_m$ elemanlarının ve terslerinin kuvvetlerinin bir çarpımıdır ve her $k > j$ için en çok $2q$ tane $h_k^{\pm 1}$ çarpanı içerir. $\delta = \|h_j - 1\| \leq \epsilon$ olsun. Üniter matrisler için $\|gh - 1\| \leq \|g - 1\| + \|h - 1\|$ olur. Bu yüzden @eq:grow-shrinking gereğince şu elde edilir:
$$ \|h_j^e - 1\| \leq 2q \sum_{k > j} \|h_k - 1\| \leq 2q \delta \cdot \frac{2\epsilon}{1 - 2\epsilon} \leq 2q\delta \cdot \frac{1}{8q} \cdot \frac87 = \frac27 \, \delta . $$
Öte yandan $h_j^e - 1 = (h_j - 1) \big( e + \sum_{i=0}^{e-1} (h_j^i - 1) \big)$ ve $\|h_j^i - 1\| \leq i\delta$ olur. $e \leq q$ ile bu şunu verir:
$$ \|h_j^e - 1\| \geq e\delta - \delta \cdot \frac{e(e-1)}{2} \, \delta \geq e\delta \Big( 1 - \frac{q\epsilon}{2} \Big) \geq \frac{31}{32} \, \delta . $$
$\delta > 0$ olduğundan bu bir çelişkidir.

*Adım 5: sayma.* Çarpımların her birinin uzunluğu en çok $q \sum_{k=1}^{m} 3 \cdot 2^{k-1} \leq 3q \cdot 2^m$ olur. Bu yüzden şu elde edilir:
$$ 2^{(d+1)m} = (q + 1)^m \leq C' (3q \cdot 2^m)^d , $$
ve bütün $m$'ler için $2^m \leq C'(3q)^d$ olur. Bu, büyük $m$ için yanlıştır. Demek ki Adım 3'teki, bir $h_1$ bulunan durum ortaya çıkamaz.
:::

$\epsilon$ sayısı $n$ ve $d$'ye bağlıdır ama $C$'ye bağlı değildir. Bu önemlidir, çünkü $S'$ ve $C'$, $\epsilon$'dan sonra seçilir.

::: check chk:grow-unitary
1. @eq:grow-rotation-angle içindeki $\gamma$ açısını $\alpha = \beta = 90°$ için ve $\alpha = \beta = 180°$ için hesaplayın.
2. $H(\mathbb{Z})$'nin matrisleri üniter değildir. Neden hiçbir $U(n)$'nin hiçbir alt grubu $H(\mathbb{Z})$'ye izomorf değildir?
3. İspat, $n = 2$ ve $d = 1$ için hangi $q$'yu ve hangi $\epsilon$'u seçer?
:::
