---
title: "Çözümler"
source: content/A9-lie-algebras/07-root-systems/solutions.md
source_hash: "edc40ec9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsys-opening
1. $\varepsilon_1$'in aynası birinci koordinatın işaretini değiştirir, dolayısıyla $\beta$, $-\varepsilon_1 + \varepsilon_2$'ye gider. $\beta$'nın aynası $\varepsilon_1$'i $\varepsilon_1 - (\varepsilon_1 + \varepsilon_2) = -\varepsilon_2$'ye gönderir.
2. $A_2$ için hiçbiri: kökler arasındaki açılar $60^\circ$'nin katlarıdır, dolayısıyla hiçbir kök bir köke ortogonal değildir. $B_2$ için hepsi: her kök, aynı uzunlukta başka bir köke ortogonaldir.
3. $2\cos45^\circ = \sqrt2$ katı kadar. Bu bir tam sayı değildir.
:::

::: answer chk:rsys-axioms
1. Birinci küme (R2) dışında bütün aksiyomları sağlar. İkinci kümede (R1) ve (R2) geçerlidir. (R4) geçerlidir: $\alpha = \tfrac12(\varepsilon_1 + \varepsilon_2)$ ile $\langle\varepsilon_i, \alpha\rangle = 2$ ve $\langle\alpha, \varepsilon_i\rangle = 1$'dir. $s_{\varepsilon_1}(\alpha) = \tfrac12(-\varepsilon_1 + \varepsilon_2)$ kümede olmadığından (R3) geçersizdir.
2. Evet. Altı kökün hepsinin uzunluğu aynıdır ve $f$ kökleri köklere götürür. Demek ki bütün $\alpha, \beta$ kökleri için $(f(\beta), f(\alpha)) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha) = (\beta, \alpha)$'dır. Kökler düzlemi gerer, dolayısıyla $f$ iç çarpımı korur.
3. $\alpha^\vee = 2\alpha/2 = \alpha$'dır, dolayısıyla $\Phi^\vee = \Phi$'dir.
:::

::: answer chk:rsys-pairs
1. $s_\alpha(\beta) = \beta - 3\alpha$ bir köktür ve $\beta$'nın $\alpha$ boyunca dizisinde boşluk yoktur. Demek ki $\beta - \alpha$, $\beta - 2\alpha$ ve $\beta - 3\alpha$ köktür. Dördüncüsü $\alpha - \beta$'dır.
2. Hayır. Açı $90^\circ$ değilse uzunlukların oranının karesi $1$, $2$ ya da $3$'tür, $5$ değildir. Karşıt kökler için $1$'dir.
3. $\beta - \alpha \notin \Phi$ olduğundan $\beta$'nın $\alpha$ boyunca dizisinde $r = 0$ ve $q \geq 1$'dir. ($2\alpha$ ve $0$ kök olmadığından burada $\beta \neq \pm\alpha$'dır.) Demek ki $\langle\beta, \alpha\rangle = -q < 0$'dır ve işaret negatiftir.
:::

::: answer chk:rsys-rank-two
1. $B_2$. Ötekilerdeki açılar $90^\circ$, $60^\circ$ ya da $30^\circ$'nin katlarıdır.
2. $A_1 \times A_1$, $B_2$ ve $G_2$'de. $A_2$'de yoktur.
3. Boyut $2 + \lvert\Phi\rvert$'dir, dolayısıyla $6$, $8$, $10$ ya da $14$'tür.
:::

::: answer chk:rsys-bases
1. Bir tabanın, geniş ya da dik bir açı oluşturan ve karşıt olmayan iki kökü vardır, dolayısıyla açı $120^\circ$'dir. $\alpha$ ile bu açıyı oluşturan kökler $\beta$ ve $-(\alpha + \beta)$'dır. Hem $\{\alpha, \beta\}$ hem $\{\alpha, -\alpha - \beta\}$ tabandır. İkincisi için üçüncü pozitif kök $-\beta = \alpha + (-\alpha - \beta)$'dır.
2. $\varepsilon_1 - \varepsilon_2$'ye ortogonal olduğundan $B_2$ için düzenli değildir. $(\gamma, \pm\varepsilon_i) = \pm1$ olduğundan $A_1 \times A_1$ için düzenlidir.
3. $-\Delta$, $E$ vektör uzayının bir tabanıdır. $-\Delta$'ya göre bir kökün katsayılarının işaretleri değişir, dolayısıyla yine hepsi $\geq 0$ ya da hepsi $\leq 0$'dır. $-\Delta$'nın pozitif kökleri $\Phi^-$'nin elemanlarıdır.
:::

::: answer chk:rsys-chambers
1. $v_1 > v_2 > 0$. Bu, pozitif birinci eksen ile köşegen arasındaki $45^\circ$'lik dilimdir.
2. $-\Delta$: $\gamma \in C(\Delta)$ için karşı oda $-\gamma$'yı içerir ve $\alpha \in \Delta$ için $(-\gamma, -\alpha) > 0$'dır.
3. İki. $\pm\alpha$'nın aynası $E$ doğrusunun $0$ noktasıdır ve geriye iki yarı doğru bırakır.
:::

::: answer chk:rsys-heights
1. $A_2$: yüksekliği $1$ olan $\alpha_1$ ve $\alpha_2$, yüksekliği $2$ olan $\alpha_1 + \alpha_2$. Kısa kökü $\alpha_2$ olan $B_2$: yüksekliği $1$ olan $\alpha_1$ ve $\alpha_2$, yüksekliği $2$ olan $\alpha_1 + \alpha_2$ ve yüksekliği $3$ olan $\alpha_1 + 2\alpha_2$.
2. $\varepsilon_i - \varepsilon_j = \alpha_i + \alpha_{i+1} + \dots + \alpha_{j-1}$'in yüksekliği $j - i$'dir.
3. Katsayıları tam sayı olduğundan $Q$'dadır. $\alpha_1 + \alpha_2$ bir kök olduğundan, (R2) gereğince, bir kök değildir.
:::

::: answer chk:rsys-irreducible
1. Rank $2 + 2 = 4$'tür ve $6 + 8 = 14$ kök vardır. Bir $v = v_1 + v_2$ vektörü ancak ve ancak $v_1$ ve $v_2$ iki parça için düzenli ise düzenlidir ve iki parçanın işaretleri birbirinden bağımsızdır. Demek ki $6 \cdot 8 = 48$ oda vardır.
2. @thm:rsys-rank-two gereğince rank $2$ ile olamaz. Rank $3$ ile $A_1$ ve $B_2$'nin ortogonal birleşiminin $2 + 8 = 10$ kökü vardır.
3. $\Phi$'nin rankı $1$'dir, dolayısıyla $\Phi = \{\alpha, -\alpha\}$'dır. Bu iki kök birbirine ortogonal değildir, dolayısıyla $\Phi$ indirgenemezdir ve @thm:rsys-simple-irreducible gereğince $L$ basittir.
:::

::: answer chk:rsys-classical
1. Bunlar $\varepsilon_1, \varepsilon_2, \varepsilon_3$ ve $i < j$ için $\varepsilon_i \pm \varepsilon_j$ olmak üzere toplam dokuz tanedir. $\varepsilon_1 = \alpha_1 + \alpha_2 + \alpha_3$ ve $\varepsilon_2 = \alpha_2 + \alpha_3$ ile, yüksekliği $5$ olan $\varepsilon_1 + \varepsilon_2 = \alpha_1 + 2\alpha_2 + 2\alpha_3$'ü elde ederiz.
2. $B_4$ ve $C_4$'ün $32$'şer kökü, $D_4$'ün $24$ kökü vardır. $C_4$'ün uzun kökleri $8$ tane $\pm2\varepsilon_i$ vektörüdür.
3. $\varepsilon_1$, $B_n$'dedir ve $B_n^\vee = C_n$'de değildir. İkinci soru için, bir $\beta \neq \pm\alpha$ kökü için $\langle\beta, \alpha\rangle = \pm2$ olan $\alpha$ köklerini sayın. Bir izomorfizma bu sayıyı korur. @prop:rsys-pairs gereğince böyle bir $\alpha$, $\beta$'dan kısadır, dolayısıyla kısa bir köktür ve her kısa kök bu türdendir. $B_3$'ün $6$, $C_3$'ün $12$ kısa kökü vardır.
:::

## Alıştırmalar

::: solution exr:rsys-b2-axioms
Kümenin $8$ elemanı vardır, küme $\varepsilon_1, \varepsilon_2$ vektör uzayı tabanını içerir ve $0$'ı içermez. Bu, (R1)'dir. Bir kökün $c\alpha$ katlarının koordinatlarının yine $\{0, 1, -1\}$'de olması gerekir, dolayısıyla $c = \pm1$'dir. Bu, (R2)'dir. Yansımalar şunlardır:

| $\alpha$ | $s_\alpha(x, y)$ | $\langle(x, y), \alpha\rangle$ |
| --- | --- | --- |
| $\varepsilon_1$ | $(-x, y)$ | $2x$ |
| $\varepsilon_2$ | $(x, -y)$ | $2y$ |
| $\varepsilon_1 + \varepsilon_2$ | $(-y, -x)$ | $x + y$ |
| $\varepsilon_1 - \varepsilon_2$ | $(y, x)$ | $x - y$ |

$\Phi$, koordinatları $\{0, 1, -1\}$'de olan sıfırdan farklı vektörlerden oluşur. Her $s_\alpha$ işaretleri değiştirir ya da koordinatların yerlerini değiştirir, dolayısıyla $\Phi$'yi kendisine götürür. Bu, (R3)'tür. Son sütunun $\Phi$ üzerindeki değerleri tam sayıdır, dolayısıyla (R4) geçerlidir. Değerler, kısa $\alpha$ için $0, \pm2$, uzun $\alpha$ için $0, \pm1, \pm2$'dir.
:::

::: solution exr:rsys-g2-positive
1. Pozitif kökler tablodadır. Kısa olanlar için $(\beta, \beta) = 2$, uzun olanlar için $(\beta, \beta) = 6$'dır.

| Kök | Koordinatlar | Uzunluk | $(\beta, \gamma)$ |
| --- | --- | --- | --- |
| $\alpha_1$ | $(1, -1, 0)$ | kısa | $1$ |
| $\alpha_2$ | $(-2, 1, 1)$ | uzun | $1$ |
| $\alpha_1 + \alpha_2$ | $(-1, 0, 1)$ | kısa | $2$ |
| $2\alpha_1 + \alpha_2$ | $(0, -1, 1)$ | kısa | $3$ |
| $3\alpha_1 + \alpha_2$ | $(1, -2, 1)$ | uzun | $4$ |
| $3\alpha_1 + 2\alpha_2$ | $(-1, -1, 2)$ | uzun | $5$ |

2. $\gamma = (x, y, z)$ olsun. $x + y + z = 0$ ile ikinci koşul $-3x = 1$'dir, dolayısıyla $x = -\tfrac13$'tür. Birincisi $y = -\tfrac43$'ü, dolayısıyla $z = \tfrac53$'ü verir. $(\gamma, \alpha_i) = 1$ olduğundan $(\beta, \gamma)$ sayısı $\beta$'nın katsayılarının toplamı, yani yüksekliğidir.
:::

::: solution exr:rsys-b2-dual
Eş kökler $\pm2\varepsilon_1$, $\pm2\varepsilon_2$ ve $\pm\varepsilon_1 \pm \varepsilon_2$'dir. $f(\varepsilon_1) = \tfrac12(\varepsilon_1 + \varepsilon_2)$ ve $f(\varepsilon_2) = \tfrac12(\varepsilon_1 - \varepsilon_2)$ olsun. O zaman $f$, uzun $2\varepsilon_1$, $2\varepsilon_2$ elemanlarını uzun $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 - \varepsilon_2$ köklerine, kısa $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 - \varepsilon_2$ elemanlarını kısa $\varepsilon_1$, $\varepsilon_2$ köklerine gönderir. Negatiflerle birlikte $f(\Phi^\vee) = \Phi$'dir. $f(\varepsilon_1)$ ve $f(\varepsilon_2)$ vektörleri ortogonaldir ve uzunluklarının karesi $\tfrac12$'dir. Demek ki $(f(v), f(w)) = \tfrac12(v, w)$'dir ve $f$ eşleme sayılarını korur.

$\Phi^\vee$'nin uzun bir elemanı, kısa bir kökün eş köküdür. Demek ki $\alpha \mapsto f(\alpha^\vee)$, $\Phi$'yi kendisine götürür ve uzun kökler ile kısa köklerin yerlerini değiştirir.
:::

::: solution exr:rsys-regular
1. $\varepsilon_1, \varepsilon_2, \varepsilon_3$'teki değerler $1, 3, 2$'dir. Bu sayılardan ikisinin toplamları ve farkları $0$ değildir, dolayısıyla $\gamma$ düzenlidir. Pozitif kökler değerleriyle birlikte şunlardır:

| Değer | Kökler |
| --- | --- |
| $1$ | $\varepsilon_1$, $\varepsilon_3 - \varepsilon_1$, $\varepsilon_2 - \varepsilon_3$ |
| $2$ | $\varepsilon_3$, $\varepsilon_2 - \varepsilon_1$ |
| $3$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_3$ |
| $4$ | $\varepsilon_1 + \varepsilon_2$ |
| $5$ | $\varepsilon_2 + \varepsilon_3$ |

Bütün değerler tam sayıdır, dolayısıyla değeri $1$ olan kökler iki pozitif kökün toplamı değildir. $B_3$'ün bir tabanının üç elemanı vardır. Demek ki $\Delta(\gamma) = \{\varepsilon_2 - \varepsilon_3, \varepsilon_3 - \varepsilon_1, \varepsilon_1\}$'dir.

2. Oda $C(\Delta(\gamma))$'dır, dolayısıyla onu $v_2 > v_3$, $v_3 > v_1$ ve $v_1 > 0$ verir. Bir vektör ancak ve ancak koordinatları $0$ değilse ve mutlak değerleri birbirinden farklıysa $B_3$ için düzenlidir. $v_i$ ve $v_i \pm v_j$'nin işaretleri yalnızca koordinatların işaretlerine ve $\lvert v_1\rvert, \lvert v_2\rvert, \lvert v_3\rvert$'ün sırasına bağlıdır ve ikisini de belirler. Demek ki $2^3 \cdot 3! = 48$ oda vardır.
:::

::: solution exr:rsys-a3-d3
$i = 1, 2, 3$ için $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$, $A_3$'ün tabanı olsun. $f$'yi şöyle tanımlayın:
$$ f(\alpha_1) = \varepsilon_2 - \varepsilon_3, \qquad f(\alpha_2) = \varepsilon_1 - \varepsilon_2, \qquad f(\alpha_3) = \varepsilon_2 + \varepsilon_3 . $$
İki tarafta da üç vektör için $(\alpha, \alpha) = 2$'dir, birinci ile üçüncü ortogonaldir ve öteki iki iç çarpım $-1$'dir. Demek ki $f$, bir vektör uzayı tabanının iç çarpımlarını korur ve iç çarpımı koruyan bir doğrusal izomorfizmadır. $A_3$'ün öteki pozitif kökleri şunlara gider:
$$ f(\alpha_1 + \alpha_2) = \varepsilon_1 - \varepsilon_3, \qquad f(\alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_3, \qquad f(\alpha_1 + \alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_2 . $$
Altı görüntü, $i < j$ olan $\varepsilon_i \pm \varepsilon_j$ vektörleridir. Negatifleriyle birlikte $D_3$'ün bütün kökleridir. Demek ki $f(A_3) = D_3$'tür ve $f$ bir izomorfizmadır.
:::

::: solution exr:rsys-pairs
1. $s_\beta(\alpha) = \alpha - a\beta$ ve $s_\alpha(\beta) = \beta - b\alpha$'dır. Demek ki $s_\alpha s_\beta(\alpha) = -\alpha - a(\beta - b\alpha) = (ab - 1)\alpha - a\beta$ ve $s_\alpha s_\beta(\beta) = -s_\alpha(\beta) = b\alpha - \beta$'dır. Matris,
$$ \begin{bmatrix} ab - 1 & b \\ -a & -1 \end{bmatrix} , $$
izi de $ab - 2$'dir.
2. Her iki yansıma düzlemi kendisine götürür ve düzlem üzerinde determinantları $-1$'dir. Demek ki çarpım, determinantı $1$ olan ortogonal bir dönüşümdür ve @prop:orth-two-by-two gereğince, izi $2\cos\varphi$ olan, $\varphi$ açılı bir dönmedir. Birim dönüşüm değildir: yoksa düzlem üzerinde $s_\alpha = s_\beta$, dolayısıyla $s_\beta(\alpha) = -\alpha$ olurdu ve (R2)'ye aykırı olarak $\alpha$, $\beta$'nın bir katı olurdu. Demek ki $-2 \leq 2\cos\varphi < 2$ ve $0 \leq ab < 4$'tür. (R4) gereğince $ab$ bir tam sayıdır.
3. $\cos\varphi = \tfrac12(ab - 2)$, $ab = 0, 1, 2, 3$ için $-1, -\tfrac12, 0, \tfrac12$'dir. Demek ki $\varphi$, işaret farkıyla $180^\circ$, $120^\circ$, $90^\circ$ ya da $60^\circ$'dir ve mertebeler $2, 3, 4, 6$'dır.
:::

::: solution exr:rsys-difference
$(\alpha, \beta) > 0$ olsun. $\alpha - \beta$ bir kök ise $\beta - \alpha$ da öyledir. Demek ki iki kökün yerlerini değiştirebilir ve $(\alpha, \alpha) \leq (\beta, \beta)$ olduğunu varsayabiliriz. (R2) gereğince kökler orantılı değildir, dolayısıyla Cauchy-Schwarz eşitsizliği kesindir:
$$ (\alpha, \beta)^2 < (\alpha, \alpha)(\beta, \beta) \leq (\beta, \beta)^2 . $$
Demek ki $0 < (\alpha, \beta) < (\beta, \beta)$ ve $0 < \langle\alpha, \beta\rangle < 2$'dir. (R4) gereğince bu sayı $1$'dir. Demek ki (R3) gereğince $s_\beta(\alpha) = \alpha - \beta$ bir köktür.
:::

::: solution exr:rsys-obtuse
1. $\alpha \neq \beta$ tabanda olsun. (R3) gereğince $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ bir köktür. Tabandaki katsayıları $\beta$'da $1$, $\alpha$'da $-\langle\beta, \alpha\rangle$ ve başka yerlerde $0$'dır. Biri $1$ olduğundan (B2) gereğince hepsi $\geq 0$'dır. Demek ki $\langle\beta, \alpha\rangle \leq 0$ ve $(\alpha, \beta) \leq 0$'dır.
2. @prop:rsys-pairs gereğince açılar $90^\circ$, $120^\circ$, $135^\circ$ ve $150^\circ$'dir. Bunlar $A_1 \times A_1$, $A_2$, $B_2$ ve $G_2$'nin tabanlarında ortaya çıkar.
:::

::: solution exr:rsys-dual
@thm:rsys-base-exists gereğince $\Delta = \Delta(\gamma)$ olan düzenli bir $\gamma$ vardır. $\alpha^\vee$, $\alpha$'nın pozitif bir katı olduğundan $(\alpha^\vee, \gamma)$ ve $(\alpha, \gamma)$ sayılarının işareti aynıdır. Demek ki $\gamma$, $\Phi^\vee$ için düzenlidir ve $(\Phi^\vee)^+(\gamma)$, $\beta \in \Phi^+$ olan $\beta^\vee$'lerin kümesidir. $\Delta'$, $\Phi^\vee$'nin $\gamma$'ya ait tabanı olsun.

$\alpha \in \Delta$ olsun. O zaman $m_\delta \geq 0$ tam sayılarıyla $\alpha^\vee = \sum_{\delta \in \Delta'} m_\delta\delta$'dır. Her $\delta$, $\Phi$'nin bir $\beta$ pozitif kökü için $\beta^\vee$'dir. Demek ki $\delta$, $\Delta$'nın $\geq 0$ katsayılı bir bileşimidir. $\alpha' \neq \alpha$ olan $\alpha' \in \Delta$ için $\alpha'$'nün $\alpha^\vee$'deki katsayısı $0$'dır. Demek ki $m_\delta > 0$ olan her $\delta$'da da $0$'dır ve bu $\delta$'lar $\alpha$'nın katlarıdır. Böyle en az bir $\delta$ vardır. $\Phi^\vee$'nin pozitif bir köküdür ve $\alpha^\vee$'nin bir katıdır, dolayısıyla (R2) gereğince $\delta = \alpha^\vee$'dir. Demek ki $\alpha^\vee \in \Delta'$'dür.

Bu, $\Delta^\vee \subseteq \Delta'$ verir. Her iki kümenin eleman sayısı ranka eşittir, dolayısıyla $\Delta^\vee = \Delta'$ bir tabandır.
:::

::: solution exr:rsys-rank-two-chambers
1. Bir taban, düzenli bir $\gamma$ için $\Delta(\gamma)$'dır. Köklerin yönleri $j \cdot 180^\circ/m$'dir ve hiçbiri $\gamma$'ya ortogonal değildir. Demek ki $(v, \gamma) > 0$ açık yarı düzlemi, yan yana duran $m$ kök, $\beta_k, \dots, \beta_{k + m - 1}$'i içerir. Tabanın iki elemanı vardır ve öteki pozitif kökler bunların $\geq 0$ katsayılı bileşimleridir. Demek ki iki basit kök arasındaki dilimin içindedirler. Demek ki basit kökler en dıştakiler, yani $\beta_k$ ve $\beta_{k + m - 1}$'dir. Tersine, $\gamma$, $\beta_k$ ve $\beta_{k + m - 1}$'in yönlerinin tam ortasındaki vektör olsun. Bu köklerle açıları $\tfrac12(m - 1) \cdot 180^\circ/m < 90^\circ$'dir ve negatifler olan geri kalan $m$ kökle açıları $90^\circ$'den büyüktür. Demek ki $\gamma$ düzenlidir ve tabanı $\{\beta_k, \beta_{k + m - 1}\}$'dir. Açı $(m - 1) \cdot 180^\circ/m = 180^\circ - 180^\circ/m$'dir.

2. $2m$ küme birbirinden farklıdır: $\{\beta_k, \beta_{k+m-1}\}$'in yarı düzlemi $\beta_k, \dots, \beta_{k+m-1}$ köklerini içerir ve bu kümeler farklı $k$'ler için farklıdır. Demek ki $2m$ taban, @prop:rsys-chambers-bases gereğince de $2m$ oda vardır: $m = 3, 4, 6$ için $6$, $8$ ve $12$. $\beta_j$ kökü $k = j$ ve $k = j - m + 1$ için olan tabanlardadır. $1 \leq m - 1 < 2m$ olduğundan bunlar farklıdır. Demek ki her kök iki tabandadır.
:::

::: solution exr:rsys-compute
`SimpleA(3)`, `SimpleB(3)`, `SimpleC(3)` ve `SimpleD(4)`'e uygulanan `Closure` kökleri verir. `HeightVector`'ün vektörüyle `Positive` pozitif kökleri verir ve bu vektörle iç çarpımlar yüksekliklerdir. `TestPrint` testi sayıları yazdırır. Onu `examples` klasöründe `go test ./A9/rootsys -run TestPrint -v` ile çalıştırın.

| Tip | Kök sayısı | Yüksekliği $1, 2, 3, \dots$ olan pozitif köklerin sayıları |
| --- | --- | --- |
| $A_3$ | $12$ | $3, 2, 1$ |
| $B_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $C_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $D_4$ | $24$ | $4, 3, 3, 1, 1$ |

Kök sayıları @prop:rsys-classical ile uyuşur.
:::

::: solution exr:rsys-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 :=
  P.reflection_sq i
```

Bir `RootPairing`'in, değişmeli bir halka üzerinde bir $M$ modülünde kökleri, bir $N$ modülünde eş kökleri ve modüller arasında mükemmel bir eşlemesi vardır. Yansımaları $M$'nin doğrusal otomorfizmalarıdır ve $1$ birim dönüşümdür.
:::

::: solution exr:rsys-rank-two
1. @lem:rsys-obtuse gereğince $(\alpha, \beta) \leq 0$'dır. @prop:rsys-pairs önermesinin, sayıları $\leq 0$ olan satırları bu dört ikilidir.

2. $f \colon E \to E'$, $f(\alpha) = \alpha'$ ve $f(\beta) = \beta'$ olan doğrusal dönüşüm olsun. $s_\alpha$ ve $s_\beta$'nın $\alpha$ ve $\beta$ üzerindeki formülleri yalnızca iki tam sayıyı içerir. Demek ki $f \circ s_\alpha = s_{\alpha'} \circ f$ ve $f \circ s_\beta = s_{\beta'} \circ f$'dir. @prop:rsys-add-simple önermesinin 3. maddesine göre $\Phi$, $\alpha$ ve $\beta$'nın $s_\alpha$ ile $s_\beta$'nın çarpımları altındaki bütün görüntülerinden oluşur ve aynısı $\Phi'$ için de geçerlidir. Demek ki $f(\Phi) = \Phi'$'dür.

Geriye eşleme sayılarını karşılaştırmak kalır. Tam sayıların $0$ olmadığını varsayın. O zaman $(\beta, \beta)/(\alpha, \alpha) = \langle\beta, \alpha\rangle/\langle\alpha, \beta\rangle$ ve $(\alpha, \beta) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$'dır. Demek ki $c = (\alpha', \alpha')/(\alpha, \alpha)$ ile $v, w \in \{\alpha, \beta\}$ için, sonra da bütün $v, w \in E$ için $(f(v), f(w)) = c(v, w)$ elde ederiz. Demek ki $f$ bütün eşleme sayılarını korur. Her iki tam sayı $0$ ise $\Phi = \{\pm\alpha, \pm\beta\}$ ve $\Phi' = \{\pm\alpha', \pm\beta'\}$'dür ve iki tarafta da bütün eşleme sayıları $0$ ya da $\pm2$'dir.

3. Her kök sisteminin bir tabanı vardır, dolayısıyla 1. ve 2. maddelere göre izomorfizma farkıyla en çok dört tane vardır. @ex:rsys-four örneğinin dört kök sisteminin $4$, $6$, $8$ ve $12$ kökü vardır, dolayısıyla bunlardan hiçbir ikisi izomorf değildir ve tam olarak dört tane vardır.
:::

::: solution exr:rsys-base-exists
1. Pozitif vektörlerin bir $v + w$ toplamı için $v$'nin ya da $w$'nin $0$ olmadığı ilk yere bakın. Oradaki her iki sayı $\geq 0$'dır ve biri $> 0$'dır, dolayısıyla $v + w > 0$'dır. Katlar için iddia tanımdan açıktır. $v \neq w$ için $v - w$ ile $w - v$'den tam olarak birinin, sıfırdan farklı ilk yerinde pozitif bir sayısı vardır.

2. $0 \notin \Phi$ olduğundan $w = 0$ ile 1. madde, $\Phi$'nin $\Phi^+$ ile $-\Phi^+$'nın ayrık birleşimi olduğunu gösterir.

*Toplamlar.* Her $\beta \in \Phi^+$'nın, yinelemelere izin verilmek üzere, $\Delta$'nın elemanlarının bir toplamı olduğunu gösteririz. Aksi hâlde $\beta$, sonlu $\Phi^+$ kümesinin, bunun yanlış olduğu en küçük elemanı olsun. O zaman $\beta \notin \Delta$'dır, dolayısıyla $\beta_i \in \Phi^+$ olmak üzere $\beta = \beta_1 + \beta_2$'dir. $\beta - \beta_1 = \beta_2 > 0$ ve $\beta - \beta_2 = \beta_1 > 0$ olduğundan ikisi de $\beta$'dan küçüktür. Demek ki $\Delta$'nın elemanlarının toplamıdırlar, $\beta$ da öyledir; bu bir çelişkidir.

*Açılar.* $\alpha \neq \beta$, $\Delta$'da olsun ve $(\alpha, \beta) > 0$ olsun. O zaman $\alpha \neq -\beta$'dır ve @cor:rsys-difference gereğince $\alpha - \beta$ bir köktür. $\alpha - \beta$ ve $\beta - \alpha$'dan biri $\Phi^+$'dadır. Demek ki $\alpha = (\alpha - \beta) + \beta$ ya da $\beta = (\beta - \alpha) + \alpha$, $\Phi^+$'nın iki elemanının bir toplamıdır; bu bir çelişkidir. Demek ki $(\alpha, \beta) \leq 0$'dır.

*Bağımsızlık.* $\sum_{\alpha \in \Delta} c_\alpha\alpha = 0$ olsun. $v$, $c_\alpha > 0$ olan $c_\alpha\alpha$'ların toplamı olsun. O zaman $v$ aynı zamanda $c_\beta < 0$ olan $-c_\beta\beta$'ların toplamıdır. Demek ki $(v, v)$, $c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$ sayılarının bir toplamıdır ve $v = 0$'dır. Bir $c_\alpha$ pozitif olsaydı 1. maddeye göre $v$ pozitif olurdu. Demek ki böylesi yoktur ve aynı biçimde hiçbir $c_\beta$ negatif değildir.

Demek ki $\Delta$ bağımsızdır. Kökler $E$'yi gerdiğinden ve $\Delta$'nın bileşimleri olduğundan $\Delta$, $E$'yi gerer. Bu, (B1)'i verir; birinci adım, pozitif kökler $\Phi^+$ olmak üzere, (B2)'yi verir.

3. Pozitif kökler $\varepsilon_i$ ve $i < j$ için $\varepsilon_i \pm \varepsilon_j$'dir. @prop:rsys-classical gereğince bunlar $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$ tabanının pozitif kökleridir. Pozitif köklerin kümesi tabanı belirler (Kısım 7.5), dolayısıyla $\Delta$ budur.
:::

::: solution exr:rsys-add-simple
1. @thm:rsys-base-exists gereğince öyle bir $\gamma$ vardır ki her $\beta' \in \Phi^+$ için $(\gamma, \beta') > 0$ olur. $\beta \in \Phi^+$, her $\alpha \in \Delta$ için $(\beta, \alpha) \leq 0$ olacak biçimde olsun. O zaman $(\beta, \beta) > 0$ olduğundan $\beta \notin \Delta$'dır. @lem:rsys-obtuse gereğince $S = \Delta \cup \{\beta\}$ kümesi @lem:rsys-independent lemmasının koşullarını sağlar. Demek ki $S$ doğrusal bağımsızdır. Ama $\Delta$, $E$ vektör uzayının bir tabanıdır; bu bir çelişkidir. Demek ki $(\beta, \alpha) > 0$ olan bir $\alpha \in \Delta$ vardır.

2. $\beta \in \Phi^+$ ve $\beta \neq \alpha$ olsun. (R2) gereğince $\beta$, $\alpha$'nın bir katı değildir, dolayısıyla $\alpha' \neq \alpha$ olan bir $\alpha' \in \Delta$'da pozitif bir katsayısı vardır. $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ kökünün $\alpha'$'deki katsayısı aynıdır, dolayısıyla bu kök pozitiftir. $s_\alpha(-\alpha) = \alpha$ ve $\beta \neq -\alpha$ olduğundan $\alpha$ değildir. Demek ki $s_\alpha$ kümeyi kendi içine götürür. $s_\alpha^2 = 1$ olduğundan kümeyi kendi üzerine götürür.

3. 2\. maddeye göre $s_\alpha$, $\sigma - \alpha$'nın terimlerini permüte eder, dolayısıyla $s_\alpha(\sigma - \alpha) = \sigma - \alpha$'dır. Demek ki $s_\alpha(\sigma) = \sigma - \alpha + s_\alpha(\alpha) = \sigma - 2\alpha$'dır. @eq:rsys-reflection eşitliğinden $\langle\sigma, \alpha\rangle = 2$'dir. $G_2$ için toplam $\sigma = 10\alpha_1 + 6\alpha_2$'dir. Demek ki $\langle\sigma, \alpha_1\rangle = 20 - 18 = 2$ ve $\langle\sigma, \alpha_2\rangle = -10 + 12 = 2$'dir.
:::

::: solution exr:rsys-simple-irreducible
1. $m = 1$ ise, $t_\alpha$'lar $H$'yi gerdiğinden, $I_1 = L$'dir. $m \geq 2$ olsun. O zaman $\Phi$, $\Phi_i$ ile öteki parçaların ortogonal birleşimidir ve $I_i$, @eq:rsys-ideal ile verilen idealdir. $H_i$, $\alpha \in \Phi_i$ olan $t_\alpha$'ların germesi olsun. $H_i$'ler birlikte $H$'yi gerer. $\Phi_i$ kümesi, boyutu $\Phi_i$'nin rankı olan $\ell_i$ olan gerçek bir uzayın içindedir, dolayısıyla $\dim_{\mathbb{C}} H_i \leq \ell_i$'dir. $\ell_i$'lerin toplamı $\Phi$'nin rankıdır, o da $\dim_{\mathbb{C}} H$'dir. Demek ki $H = H_1 \oplus \dots \oplus H_m$'dir. Her kök uzayı tam olarak bir $I_i$'nin içindedir. Demek ki $L = I_1 \oplus \dots \oplus I_m$'dir.

2. $I$, $L$'nin basit bir ideali olsun. $I = L$ ise @thm:rsys-simple-irreducible gereğince $\Phi$ indirgenemezdir ve $I = I_1$'dir. $I \neq L$ olsun. Bu teoremin ispatının ikinci yarısına göre $\Phi$, boş olmayan iki $\Phi_I$ ve $\Phi_J$ kümesinin ortogonal birleşimidir. Burada $\Phi_I$, $L_\alpha \subseteq I$ olan köklerin kümesidir. Her $\Phi_i$ indirgenemezdir ve birbirine ortogonal $\Phi_i \cap \Phi_I$ ile $\Phi_i \cap \Phi_J$ kümelerinin birleşimidir. Demek ki $\Phi_I$ ile $\Phi_J$'den birinin içindedir. $\Phi_i \subseteq \Phi_I$ olan bir $i$ seçin. $\alpha \in \Phi_i$ için $t_\alpha$ elemanı $h_\alpha \in [L_\alpha, L_{-\alpha}] \subseteq I$'nın bir katıdır. Demek ki $I_i \subseteq I$'dır. $I$ basit ve $I_i$ sıfırdan farklı bir ideal olduğundan $I_i = I$'dır.

Demek ki $L$'nin her basit ideali $I_i$'lerden biridir. @thm:kill-simple-ideals gereğince $L$, basit ideallerinin direkt toplamıdır. Bir $I_i$ basit olmasaydı basit idealler ötekilerin arasında olurdu ve 1. maddeye göre toplamları $L$ olmazdı. Demek ki bütün $I_i$'ler basittir.

3. $11 - 3 = 8$ kök vardır ve rank $3$'tür. $A_2$ parçasının $6$ kökü vardır ve rankı $2$'dir, dolayısıyla geriye iki kök ve rank $1$ kalır. Bu bir $A_1$ parçasıdır. İdeallerin boyutları $2 + 6 = 8$ ve $1 + 2 = 3$'tür. Kök sistemleri $A_2$ ve $A_1$'dir. $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$ cebiri bir örnektir. Boyutu $3$ olan ideal $h_\alpha$, $e_\alpha$, $f_\alpha$'nın germesidir, dolayısıyla $\mathfrak{sl}_2$'ye izomorftur. Ötekinin $\mathfrak{sl}_3$'e izomorf olduğu, Kısım 7.4'te Bölüm 9'dan alıntıladığımız teoremden çıkar.
:::

::: solution exr:rsys-killing-g2
1. $\alpha_1, \alpha_2$ tabanında her $S_i$, köşegen elemanları $1, -1$ olan bir üçgen matristir. Demek ki $\det S_i = -1$ ve $\det T = 1$'dir. @exr:rsys-pairs alıştırmasındaki gibi $T(\alpha_1) = S_1(\alpha_1 - a_{12}\alpha_2) = (a_{12}a_{21} - 1)\alpha_1 - a_{12}\alpha_2$ ve $T(\alpha_2) = -S_1(\alpha_2) = a_{21}\alpha_1 - \alpha_2$'dir. Demek ki iz $a_{12}a_{21} - 2$'dir.

2. $T$, sonlu $\Psi$ kümesini kendi içine götürür ve birebirdir, dolayısıyla $\Psi$'yi permüte eder. Demek ki $k \geq 1$ olan bir $T^k$ kuvveti $\Psi$'nin bütün elemanlarını sabit bırakır. $\Psi$, $V$'yi gerdiğinden $T^k = 1$'dir. Demek ki $T$, $\mathbb{C}$ üzerinde köşegenleştirilebilirdir ve $\lambda, \lambda^{-1}$ özdeğerlerinin mutlak değeri $1$'dir. Demek ki $\lvert\operatorname{tr} T\rvert \leq 2$ ve $a_{12}a_{21} \leq 4$'tür. Çarpım $4$ ise $\lambda + \lambda^{-1} = 2$, dolayısıyla $\lambda = 1$ ve $T = 1$'dir. Ama o zaman $S_2^2 = 1$ olduğundan $S_1 = S_2$'dir. Bu yanlıştır, çünkü $S_1(\alpha_1) = -\alpha_1$ ve $S_2(\alpha_1) = \alpha_1 - a_{12}\alpha_2$'dir. Demek ki çarpım en çok $3$'tür.

3. $p = a_{12}a_{21}$ olsun. Cayley-Hamilton teoremine göre (@thm:minp-cayley-hamilton) $T^2 - (p - 2)T + 1 = 0$'dır.

- $p = 0$: her iki tam sayı $0$'dır ve $T = -1$'in mertebesi $2$'dir.
- $p = 1$: $T^2 + T + 1 = 0$. Demek ki $T^3 - 1 = (T - 1)(T^2 + T + 1) = 0$'dır. Ayrıca $3 \neq 0$ olduğundan $T \neq 1$'dir. Mertebe $3$'tür.
- $p = 2$: $T^2 = -1$'dir ve mertebe $4$'tür.
- $p = 3$: $T^2 - T + 1 = 0$. Demek ki $T^3 + 1 = (T + 1)(T^2 - T + 1) = 0$ ve $T^3 = -1$'dir. Mertebe $6$'yı böler ve $3$'ü bölmez. $T^2 = 1$ olsaydı $T^3 = T = -1$ ve $T^2 - T + 1 = 3$ olurdu, dolayısıyla mertebe $2$ değildir. Demek ki mertebe $6$'dır.

$S_i^2 = 1$ olduğundan $S_1$ ve $S_2$ dönüşümlerinin her çarpımı, çarpanları dönüşümlü olarak yazılabilir. $S_1S_2 = T$ ve $S_2S_1 = T^{-1}$'dir. Ayrıca $S_2 = T^{-1}S_1$'dir. Demek ki her çarpım $T^k$ ya da $T^kS_1$'dir. $T$'nin mertebesi sonlu ise sonlu sayıda çarpım vardır ve $\Psi$ sonludur.

4. $S_1(\alpha_2) = \alpha_2 + 3\alpha_1$ ve $S_2(\alpha_1) = \alpha_1 + \alpha_2$'dir. İki vektörü izleriz:
$$ \begin{gathered} \alpha_1 \xrightarrow{S_2} \alpha_1 + \alpha_2 \xrightarrow{S_1} 2\alpha_1 + \alpha_2, \\ \alpha_2 \xrightarrow{S_1} 3\alpha_1 + \alpha_2 \xrightarrow{S_2} 3\alpha_1 + 2\alpha_2 . \end{gathered} $$
Burada $S_2$, $2\alpha_1 + \alpha_2$'yi, $S_1$ ise $3\alpha_1 + 2\alpha_2$'yi sabit bırakır. Ayrıca $S_i(\alpha_i) = -\alpha_i$'dir. Demek ki bu altı vektör ve negatifleri, her iki dönüşümün koruduğu bir küme oluşturur ve bu küme $\Psi$'dir. Bunlar, @ex:rsys-g2-positive örneğindeki $G_2$ kökleridir.
:::

::: solution exr:rsys-coxeter
1. @prop:orth-two-by-two gereğince $G$'nin her elemanı bir dönme ya da bir yansımadır. Farklı doğrulara göre iki yansımanın çarpımı $1$'den farklı bir dönmedir, dolayısıyla $G$ böyle bir dönme içerir. $C$, $G$'deki dönmelerin grubu olsun. $\theta$, $C$'nin bir elemanının $0^\circ < \theta < 360^\circ$ olan en küçük açısı olsun. $C$, $\varphi$ açılı dönmeyi içeriyorsa, $q$ bir tam sayı ve $0 \leq \theta' < \theta$ olmak üzere $\varphi = q\theta + \theta'$ yazın. $\theta'$ açılı dönme $C$'dedir, dolayısıyla $\theta' = 0$'dır. $\varphi = 360^\circ$ için $m \geq 2$ olmak üzere $\theta = 360^\circ/m$ elde ederiz. Demek ki $C$, $360^\circ/m$'nin katları kadar $m$ dönmeden oluşur. $s \in G$ bir yansıma olsun. İkinci bir $s' \in G$ yansıması için $s's$ çarpımı $C$'dedir, dolayısıyla $s' \in Cs$'dir. $Cs$'nin elemanlarının determinantı $-1$'dir, dolayısıyla bunlar yansımadır. Demek ki $G = C \cup Cs$'nin $m$ yansıması ve $2m$ elemanı vardır.

$m \geq 3$ olsun ve $p$, $s$'nin doğrusu üzerinde $p \neq 0$ olan bir nokta olsun. $p$'nin $C$ altındaki görüntüleri, merkezi $0$ olan düzgün bir $m$-genin köşeleridir. $C$'deki dönmeler bu çokgeni kendisine götürür; $s$ de öyle yapar, çünkü $s$, $p$'nin $\varphi$ kadar döndürülmüşünü $-\varphi$ kadar döndürülmüşüne gönderir. Demek ki $G$, çokgenin simetri grubunun, yani $D_m$'nin içindedir. Bunun $2m$ elemanı vardır (@thm:grp-dihedral-elements), dolayısıyla $G$ ona eşittir.

2. $r$, $360^\circ/m$ açılı dönme olsun. $r$, $\mathbb{Z}u + \mathbb{Z}v$'yi kendisine götürdüğünden $u, v$ tabanındaki matrisinin elemanları tam sayıdır. Demek ki izi olan $2\cos(360^\circ/m)$ bir tam sayıdır. Açı $0$ olmadığından bu sayı $\{-2, -1, 0, 1\}$'dedir. Demek ki $360^\circ/m$; $180^\circ$, $120^\circ$, $90^\circ$ ya da $60^\circ$'dir ve $m \in \{2, 3, 4, 6\}$'dır. $G$'nin mertebesi $2m$'dir.

3. $G$, $R_m$'nin yansımalarının ürettiği grup olsun. Elemanları, düzlemi geren sonlu $R_m$ kümesini permüte eder. Demek ki $G$ sonludur. $\beta_j$ ve $\beta_k$'nin aynaları $(j - k) \cdot 180^\circ/m$ açısını oluşturur, dolayısıyla $s_{\beta_j}s_{\beta_k}$ bu açının iki katı, yani $360^\circ/m$'nin bir katı kadar dönmedir. $G$'deki bir dönme, çift sayıda yansımanın çarpımıdır, dolayısıyla onun açısı da $360^\circ/m$'nin bir katıdır. $j = 1$ ve $k = 0$ için $360^\circ/m$ açılı dönme ortaya çıkar. Demek ki 1. madde bu $m$ ile geçerlidir ve mertebe $2m$'dir: $4$, $6$, $8$, $12$. Her yansıma $\mu \in Q$'yu $\mu - \langle\mu, \alpha\rangle\alpha \in Q$'ya gönderir (Kısım 7.7), dolayısıyla $G$ kök kafesini kendisine götürür. Demek ki dört kök sistemi, 2. maddenin dört mertebesinin hepsini verir.
:::
