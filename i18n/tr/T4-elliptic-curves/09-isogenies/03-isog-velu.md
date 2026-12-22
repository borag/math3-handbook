---
title: Vélu formülleri
source: content/T4-elliptic-curves/09-isogenies/03-isog-velu.md
source_hash: "b2351129"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her sonlu alt grup, açık formüllerle verilen bir izojeninin çekirdeğidir.

## Sonlu alt gruplara göre bölüm eğrileri

$G$, $E(\overline{K})$ grubunun sonlu bir alt grubu olsun. $P + G$ yan kümeleri üzerinde sabit olan bir fonksiyon elde etmek için yan küme üzerindeki $x$ değerlerini toplayın:
$$ X(P) = x(P) + \sum_{T \in G,\ T \neq O} \bigl(x(P + T) - x(T)\bigr) . $$ {#eq:isog-velu-sum}
$x(T)$ sabitleri, fonksiyonun $O$ yakınındaki açılımının $x$'inkiyle aynı biçimde başlamasını sağlar. Toplama formülleri bu fonksiyonu $x(P)$'nin rasyonel bir fonksiyonuna dönüştürür. Bu, Vélu'nun şu teoremini verir [@velu1971].

::: theorem thm:isog-velu (Vélu formülleri)
$E$, @eq:isog-curve eğrisi ve $G$, $E(\overline{K})$ grubunun sonlu bir alt grubu olsun. $S$ kümesi, $Q \in G$, $Q \neq O$ olmak üzere her $\{Q, -Q\}$ çiftinden tek bir nokta içersin. $Q = (x_Q, y_Q) \in S$ için
$$ g_Q = f'(x_Q) , \qquad v_Q = \begin{cases} g_Q & \text{eğer } 2Q = O , \\ 2g_Q & \text{aksi hâlde} , \end{cases} \qquad u_Q = 4f(x_Q) , $$
alın ve $v = \sum_{Q \in S} v_Q$ ile $w = \sum_{Q \in S}(u_Q + x_Qv_Q)$ olsun. O zaman
$$ E' : \ y^2 = x^3 + a_2x^2 + (a_4 - 5v)x + (a_6 - 4a_2v - 7w) $$ {#eq:isog-velu-curve}
bir eliptik eğridir ve $X'$, şu fonksiyonun türevi olmak üzere $\phi(x, y) = (X, \ y\,X')$,
$$ X = x + \sum_{Q \in S}\Bigl(\frac{v_Q}{x - x_Q} + \frac{u_Q}{(x - x_Q)^2}\Bigr) , $$ {#eq:isog-velu-map}
çekirdeği $G$ ve derecesi $\#G$ olan, ayrılabilir bir $E \to E'$ izojenisidir. $\prod_{Q \in S}(x - x_Q)$ çarpımının katsayıları $K$ içindeyse $E'$ ve $\phi$, $K$ üzerinde tanımlıdır.
:::

Teoremi ispatlamıyoruz; [@velu1971] ya da [@washington2008, Kısım 12.3] kaynağına bakın. Kısaca, @eq:isog-velu-map ile @eq:isog-velu-sum birbirine eşittir, bu yüzden fonksiyon $G$'nin yan kümeleri üzerinde sabittir ve kutupları $G$'nin noktalarındadır. @exr:isog-velu1971 mertebesi 2 olan durumu ele alır. $v$ ve $w$ için verilen formüllerin tamamına **Vélu formülleri** (Vélu's formulas) denir ve $E'$ eğrisi $E/G$ ile yazılır.

Derece, @eq:isog-velu-map eşitliğinden okunabilir. $G$'nin $t$ noktasının mertebesi 2 ise ve $\#G = 1 + t + 2m$ ise $X$'in paydasının derecesi $t + 2m$, payının derecesi bir fazladır. Pay ile payda aralarında asaldır, çünkü $2Q = O$ iken $v_Q = f'(x_Q) \neq 0$ ve aksi hâlde $u_Q = 4y_Q^2 \neq 0$ olur. İkinci koordinat $y\,X'$ olduğundan @lem:isog-differential içinde $s = X'$ ve $c_\phi = 1$ olur. $K$ mükemmel olsun ya da $G$'nin noktalarının koordinatları $K$ üzerinde ayrılabilir olsun. O zaman $K$ üzerindeki koşul, $\overline{K}$'nin $K$ üzerindeki her otomorfizması $G$'yi kendisine götürdüğünde sağlanır.

::: algorithm alg:isog-velu (Vélu formülleri)
Girdi: $a_2, a_4, a_6$; @thm:isog-velu içindeki gibi bir $S$ kümesinin birinci koordinatları $x_Q$; her birinin mertebesinin 2 olup olmadığı işaretlenmiştir.
1. $v \gets 0$; $w \gets 0$
2. her $x_Q$ için:
3. | $g \gets 3x_Q^2 + 2a_2x_Q + a_4$; mertebesi 2 ise $v_Q \gets g$, değilse $2g$; $u_Q \gets 4f(x_Q)$
4. | $v \gets v + v_Q$; $w \gets w + u_Q + x_Qv_Q$
5. $a_2$, $a_4 - 5v$, $a_6 - 4a_2v - 7w$ değerlerini döndürün
:::

`examples/T4/isogeny` paketi $\mathbb{Q}$ ve $\mathbb{F}_p$ üzerinde çalışır. Çekirdek, mertebesi 2 olup olmadığını gösteren bir bayrakla birlikte birinci koordinatların bir listesidir.

```go file=examples/T4/isogeny/velu.go region=velu
// Velu returns the curve E/G: with v = sum v_Q and w = sum (u_Q + x_Q v_Q),
// it is y^2 = x^3 + a2 x^2 + (a4 - 5v) x + (a6 - 4 a2 v - 7w).
func Velu[E any](c *ellcurve.Curve[E], k Kernel[E]) (*ellcurve.Curve[E], error) {
    F := c.F
    if !F.Equal(c.A1, F.Zero()) || !F.Equal(c.A3, F.Zero()) {
        return nil, ErrForm
    }
    vs, us := terms(c, k)
    v, w := F.Zero(), F.Zero()
    for i := range vs {
        v = F.Add(v, vs[i])
        w = F.Add(w, F.Add(us[i], F.Mul(k.X[i], vs[i])))
    }
    A4 := F.Sub(c.A4, F.Mul(F.Int(5), v))
    A6 := F.Sub(F.Sub(c.A6, F.Mul(F.Mul(F.Int(4), c.A2), v)), F.Mul(F.Int(7), w))
    return ellcurve.New(F, F.Zero(), c.A2, F.Zero(), A4, A6), nil
}

```

## Örnekler

$y^2 = x^3 - x$ ve $G = \{O, (0, 0)\}$ için $g = f'(0) = -1$, $v = -1$, $u = 0$ ve $w = 0$ olur. Böylece $E'$ eğrisi $y^2 = x^3 + 4x$ olur ve $X = x - 1/x$, @fig:isog-opening içindeki dönüşümdür. Onun yerine $(1, 0)$ alınırsa $v = f'(1) = 2$ ve $w = 2$ olur ve $y^2 = x^3 - 11x - 14$ elde edilir. $(-1, 0)$ ile $y^2 = x^3 - 11x + 14$ elde ederiz. Bunlar @fig:isog-kernel içindeki eğrilerdir ve `TestTwoIsogenyX3MinusX` üçünü de test eder.

Bölüm 4'teki 2-izojeni, $x$ kaydırıldıktan sonra Vélu formüllerinin bir özel durumudur.

::: proposition prop:isog-two-isogeny (Bölüm 4'teki 2-izojeni)
$E : y^2 = x^3 + ax^2 + bx$ ve $b(a^2 - 4b) \neq 0$ olsun, $T = (0, 0)$ alın. $\{O, T\}$ için Vélu formülleri $y^2 = (x + a)(x^2 - 4b)$ eğrisini verir ve $x \mapsto x - a$ kaydırması onu $\bar{E}$ eğrisine götürür. @prop:mord-two-isogeny içindeki $\phi$ dönüşümü, Vélu izojenisi ve ardından bu kaydırmadır. Çekirdeği $\{O, T\}$ olan, derecesi 2 olan ayrılabilir bir izojenidir.
:::

::: proof
Burada $g = f'(0) = b$ olduğundan $v = b$, $u = 0$ ve $w = 0$ olur. Böylece $a_4 - 5v = -4b$ ve $a_6 - 4a_2v - 7w = -4ab$ olur ve $y^2 = x^3 + ax^2 - 4bx - 4ab = (x + a)(x^2 - 4b)$ elde edilir. $x \mapsto x - a$ kaydırması bu kübik polinomu $x(x^2 - 2ax + a^2 - 4b)$ biçimine, yani $\bar{E}$'nin kübik polinomuna dönüştürür. Vélu dönüşümünde $X = x + b/x$ olur. Bölüm 4'teki dönüşümün birinci koordinatı şudur:
$$ \frac{y^2}{x^2} = \frac{x^2 + ax + b}{x} = X + a , $$
ikinci koordinatı ise $y(x^2 - b)/x^2 = y\,X'$ olur. Dolayısıyla bu dönüşüm, Vélu izojenisi ve ardından kaydırmadır ve @thm:isog-velu onun derecesini ve çekirdeğini verir.
:::

$y^2 = x^3 + 1$ üzerinde $\psi_3 = 3x(x^3 + 4)$ olur ve $x_Q = 0$ için $G = \{O, (0, 1), (0, -1)\}$ elde edilir. Burada $g = 0$, $v = 0$, $u = 4$ ve $w = 4$ olur. Böylece $E'$ eğrisi $y^2 = x^3 - 27$ olur ve izojeni şudur:
$$ \phi(x, y) = \Bigl(x + \frac{4}{x^2}, \ y\Bigl(1 - \frac{8}{x^3}\Bigr)\Bigr) . $$
$E$'nin rasyonel burulması, $P = (2, 3)$ tarafından üretilen, mertebesi 6 olan devirli bir gruptur; $2P = (0, 1)$, $3P = (-1, 0)$ ve $4P = (0, -1)$ olur. $P + G = \{(2, 3), (-1, 0), (2, -3)\}$ yan kümesi, $E'$ üzerinde mertebesi 2 olan $(3, 0)$ noktasına gider (@fig:isog-velu).

::: figure fig:isog-velu {fig=t4-isog-velu width=0.95}
Çekirdeği $G = \{O, (0, 1), (0, -1)\}$ olan, $y^2 = x^3 + 1$ eğrisinden (solda) $y^2 = x^3 - 27$ eğrisine (sağda) 3-izojeni. İçi boş iki yuvarlak, $G$'nin $O$ dışındaki noktalarıdır; bunlar $O'$ noktasına gider. Üç dolu nokta $\{(2, 3), (-1, 0), (2, -3)\}$ yan kümesidir ve üç ok onları tek bir $(3, 0)$ noktasına götürür.
:::

Sonlu bir cisim üzerinde $G$'nin noktalarının rasyonel olması gerekmez. $\mathbb{F}_5$ üzerinde 9 noktalı $y^2 = x^3 + x + 1$ eğrisini alın. 5 modülünde şu eşitlik vardır:
$$ \psi_3 = 3(x - 1)(x - 2)(x^2 + 3x + 4) , $$
ikinci dereceden çarpanın diskriminantı $9 - 16 \equiv 3$ olup bir kare değildir, dolayısıyla kökleri $\mathbb{F}_{25}$ içindedir. Mertebesi 3 olan iki alt grup $\mathbb{F}_5$ üzerinde tanımlıdır.

1. $x_Q = 2$ için $(2, \pm1)$ noktaları rasyoneldir. Burada $v = 1$ ve $w = 1$ olduğundan $E'$ eğrisi $y^2 = x^3 + x + 4$ olur ve 9 noktası vardır. $E(\mathbb{F}_5)$'in görüntüsünde $9/3 = 3$ nokta vardır.
2. $x_Q = 1$ için $y^2 = 3$ gerekir ve bunun $\mathbb{F}_5$ içinde kökü yoktur. Alt grup yine de $\mathbb{F}_5$ üzerinde tanımlıdır. Burada $v = 3$ ve $w = 0$ olduğundan $E'$ eğrisi $E$'nin kendisidir. Vélu izojenisi derecesi 3 olan bir endomorfizmadır ve $E(\mathbb{F}_5)$ üzerinde birebir örtendir.

Kısım 9.5, her iki dönüşümü de $E$'nin endomorfizma halkası içinde bulur.

## 2-izojeni çizgesi

$\mathbb{F}_p$ üzerinde $y^2 = f(x)$ eğrisinin, $f$'nin $\mathbb{F}_p$ içindeki her kökü için $\mathbb{F}_p$ üzerinde bir 2-izojenisi vardır. Bunların her biri için $j(E)$ ile $j(E/G)$ birleştirilirse j-değişmezleri üzerinde bir çizge elde edilir.

::: algorithm alg:isog-graph (Bir eğrinin 2-izojeni çizgesindeki bileşeni)
Girdi: $\mathbb{F}_p$ üzerinde bir $E$ eğrisi, $p$ tek sayı olan bir asal.
1. $j(E)$'yi işaretleyin; $E$'yi bir kuyruğa koyun
2. kuyruk boş değilken:
3. | kuyruktan bir $C$ eğrisi alın
4. | $C$'nin kübik polinomunun $\mathbb{F}_p$ içindeki her $e$ kökü için:
5. | | $C' \gets \{O, (e, 0)\}$ için @alg:isog-velu sonucu; $j(C)$'den $j(C')$'ye giden ayrıtı ekleyin
6. | | $j(C')$ işaretli değilse: onu işaretleyin ve $C'$'yi kuyruğa koyun
7. işaretlenmiş köşeleri ve ayrıtları döndürün
:::

$\mathbb{F}_{101}$ üzerinde 96 noktalı $y^2 = x^3 + 2x + 3$ eğrisi için kübik polinomun tek kökü $100$'dür. `TwoGraph` fonksiyonu 12 köşe bulur (@fig:isog-graph). @sec:isog-dual kısmının öngördüğü gibi her ayrıt iki uçtan da bulunur. Bulunan her eğrinin, @exr:isog-isogenous-count gereğince 96 noktası vardır.

::: figure fig:isog-graph {fig=t4-isog-graph width=0.85}
$\mathbb{F}_{101}$ üzerindeki 2-izojeni çizgesinde $y^2 = x^3 + 2x + 3$ eğrisinin bileşeni; 12 köşe j-değişmezleriyle etiketlenmiştir. En üstteki üç köşe 28, 30 ve 65 bir üçgen oluşturur. Onların altında her birinin altında bir tane olmak üzere 27, 98 ve 60 asılıdır ve bunların altında, her birinin altında iki tane olmak üzere 45, 68, 22, 74, 39 ve 62 yaprakları asılıdır. $y^2 = x^3 + 2x + 3$ eğrisi, 74 yaprağıdır.
:::

Bu biçimdeki bir çizgeye *yanardağ* denir: en üstte krater denen bir döngü ve altında ağaçlar vardır. Derinlik ve kraterin büyüklüğü eğrilerin endomorfizma halkalarından gelir; biz bunları ele almıyoruz. Burada iz $a = 6$ ve $a^2 - 4p = -368 = -16 \cdot 23$ olur.

::: check chk:isog-velu
1. @alg:isog-velu algoritmasını $y^2 = x^3 + x$ ve $G = \{O, (0, 0)\}$ için uygulayın. Hangi eğriyi elde ediyorsunuz?
2. $G = E[2]$ olan @thm:isog-velu içinde $\deg \phi$ nedir ve $\phi$, $[2]$ ile nasıl karşılaştırılır?
3. $\#E(\mathbb{F}_p)$ tek sayı olan, $\mathbb{F}_p$ üzerindeki bir eğrinin neden @alg:isog-graph algoritmasının bulduğu türden, $\mathbb{F}_p$ üzerinde tanımlı bir 2-izojenisi yoktur?
:::
