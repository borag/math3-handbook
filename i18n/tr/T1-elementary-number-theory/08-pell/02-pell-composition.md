---
title: Çözümlerin bileşimi
source: content/T1-elementary-number-theory/08-pell/02-pell-composition.md
source_hash: "fc7af9dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Brahmagupta'nın buluşu bir özdeşliktir. İki tarafı çarparak açmak onu doğrular.

::: proposition prop:pell-composition (Brahmagupta'nın bileşimi)
Her $x, y, u, v$ ve $d$ için,
$$
(x^2 - d y^2)(u^2 - d v^2) = (xu + dyv)^2 - d(xv + yu)^2 .
$$
Yani $(x, y)$ ikilisi $x^2 - d y^2 = k$ denklemini, $(u, v)$ ikilisi de $u^2 - d v^2 = k'$ denklemini sağlıyorsa, $(xu + dyv, xv + yu)$ ikilisi sağ tarafı $kk'$ olan denklemi sağlar.
:::

::: lean prop:pell-composition
:::

$d = -1$ için bu, @prop:sqs-brahmagupta ile verilen iki kare toplamı özdeşliğidir. $x^2 - 2y^2 = 1$ denkleminin $(3, 2)$ çözümünü kendisiyle bileştirmek $(9 + 8, 6 + 6) = (17, 12)$ verir, bir daha bileştirmek $(99, 70)$ verir. Böylece bir çözümden sonsuz sayıda çözüm elde edilir.

## $x + y\sqrt d$ biçimindeki sayılar

Özdeşlik, $x$ ve $y$ tam sayı olmak üzere $x + y\sqrt d$ sayılarından oluşan $\mathbb{Z}[\sqrt d]$ halkasında daha açıktır. $\sqrt d$ irrasyonel olduğu için $x$ ve $y$ sayı tarafından belirlenir. $\alpha = x + y\sqrt d$ sayısının eşleniği $\alpha' = x - y\sqrt d$ sayısıdır ve normu şudur:
$$
N(\alpha) = \alpha \alpha' = x^2 - d y^2 .
$$
Eşlenik alma toplamları ve çarpımları korur, yani $(\alpha\beta)' = \alpha'\beta'$ olur. O zaman $N(\alpha\beta) = \alpha\beta\alpha'\beta' = N(\alpha) N(\beta)$ bulunur. Bu, yine @prop:pell-composition ile verilen özdeşliktir: $(x + y\sqrt d)(u + v\sqrt d) = (xu + dyv) + (xv + yu)\sqrt d$.

Demek ki Pell denkleminin bir çözümü, $N(\alpha) = 1$ olan bir $\alpha \in \mathbb{Z}[\sqrt d]$ sayısıdır. Tersi $\alpha^{-1} = \alpha'$ olur ve bu da yine $\mathbb{Z}[\sqrt d]$ içindedir. İki çözümün çarpımı bir çözümdür ve $1 = 1 + 0\sqrt d$ bir çözümdür. Böylece çözümler çarpma altında bir grup oluşturur: $\mathbb{Z}[\sqrt d]$ içindeki normu 1 olan sayıların grubu.

$d = 2$ için $3 + 2\sqrt 2$ çözümü düzlem üzerinde şu dönüşümle etki eder:
$$
(x, y) \mapsto (3x + 4y, 2x + 3y),
$$
bu, $3 + 2\sqrt 2$ ile çarpmanın matrisidir. $x^2 - 2y^2$ değerini sabit tutar, bu yüzden $x^2 - 2y^2 = 1$ hiperbolünün kafes noktalarını hiperbol boyunca kaydırır. @fig:pell-composition içindeki resim, $(1, 0)$ noktasının yörüngesini gösterir. Ters dönüşüm $(x, y) \mapsto (3x - 4y, -2x + 3y)$ onu geriye doğru götürür.

::: figure fig:pell-composition {fig=t1-pell-composition width=0.7}
$3 + 2\sqrt 2$ ile çarpma, $x^2 - 2y^2 = 1$ hiperbolünün her kafes noktasını sağ kol boyunca yukarıdaki sonraki noktaya taşır: $(17, -12) \to (3, -2) \to (1, 0) \to (3, 2) \to (17, 12)$.
:::

## İşaretler ve büyüklükler

$\pm x \pm y\sqrt d$ biçimindeki dört sayı $\alpha$, $\alpha'$, $-\alpha$ ve $-\alpha'$ sayılarıdır ve hepsinin normu aynıdır. $N(\alpha) = 1$ için $\alpha' = 1/\alpha$ olur. Bu yüzden $\alpha \ne \pm 1$ ise dört sayıdan tek biri en az 1'dir. $(x, y)$ ikilisinin işaret örüntüsü $\alpha$ sayısının büyüklüğünden çıkar.

::: lemma lem:pell-sizes (Büyüklük ve işaret)
$\alpha = x + y\sqrt d$ ve $N(\alpha) = 1$ olsun. O zaman ancak ve ancak $x > 0$ ve $y > 0$ ise $\alpha > 1$ olur.
:::

::: proof
$x, y > 0$ ise $\alpha > x \geq 1$ olur. Tersine, $\alpha > 1$ olsun. O zaman $0 < \alpha' = 1/\alpha < 1$ olur. Böylece $x = (\alpha + \alpha')/2 > 0$ ve $y = (\alpha - \alpha')/(2\sqrt d) > 0$ bulunur.
:::

Pozitif çözümler arasında $x = \sqrt{1 + d y^2}$ değeri $y$ ile birlikte büyür. Bu yüzden $\alpha = x + y\sqrt d$ de $y$ ile birlikte büyür ve $\alpha$ sayısının büyüklüğüne göre sıralama, $y$ değerine göre sıralamadır.

::: check chk:pell-composition
1. $d = 3$ için $(2, 1)$ çözümünü kendisiyle bileştirin ve sonucu kontrol edin.
2. $(3 + 2\sqrt 2)^{-1}$ ve $(3 + 2\sqrt 2)^3$ değerlerini bulun.
3. $x^2 - 2y^2 = -1$ denkleminin $(1, 1)$ çözümünü kendisiyle bileştirin. Hangi denklemi sağlar?
:::
