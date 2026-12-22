---
title: Sanal kuadratik cisimlerde düzenler
source: content/T4-elliptic-curves/10-complex-multiplication/02-cmul-orders.md
source_hash: "d4e65d4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir CM eğrisi için @eq:cmul-end-lattice, $\operatorname{End}(E)$ halkasını $\mathbb{Q}(\tau)$ cisminin içine yerleştirir. Ortaya çıkan halkalar, A4, Bölüm 3'teki (@def:idom-quadratic-ring) [[quadratic-integer-ring|kuadratik tam sayılar halkası]] olan $\mathbb{Z}[\sqrt d]$ halkalarını genişletir. @rem:idom-other-rings bu halkaları $d \equiv 1 \pmod 4$ için fazla küçük bulmuştu.

$d > 0$ karesiz bir tam sayı olsun ve $K = \mathbb{Q}(\sqrt{-d}) \subseteq \mathbb{C}$ olsun. Buna *sanal kuadratik cisim* denir. Her $\alpha \in K$, $r, s \in \mathbb{Q}$ olmak üzere $r + s\sqrt{-d}$ biçimindedir. Eşleniği $\bar\alpha = r - s\sqrt{-d}$, karmaşık eşleniğidir. İz ve norm şunlardır:
$$ \operatorname{Tr} \alpha = \alpha + \bar\alpha = 2r , \qquad N(\alpha) = \alpha\bar\alpha = r^2 + ds^2 = |\alpha|^2 , $$
ve $\alpha$, $x^2 - \operatorname{Tr}(\alpha)x + N(\alpha)$ polinomunun bir köküdür. Norm çarpımsaldır.

::: definition def:cmul-order (Düzen)
$K$ bir sanal kuadratik cisim olsun. $K$'nin, 1'i $K$'ninkiyle aynı olan ve rankı 2 olan serbest bir $\mathbb{Z}$-modül olan bir $\mathcal{O}$ alt halkasına, $K$ içinde bir **sanal kuadratik cisimde düzen** (order in an imaginary quadratic field) denir.
:::

Bu, @thm:isog-endomorphism-classification içinde boyutu 2 olan bir cisim için “düzen” sözcüğünün anlamıdır. Örnekler: $\mathbb{Q}(i)$ içinde $\mathbb{Z}[i]$ ve $\mathbb{Z}[2i]$, $\mathbb{Q}(\sqrt{-3})$ içinde $\mathbb{Z}[\omega]$ ve $\mathbb{Z}[\sqrt{-3}]$.

::: lemma lem:cmul-integral (Bir düzenin elemanları)
Bir $\mathcal{O}$ düzeninin her $\alpha$ elemanı için $\operatorname{Tr} \alpha \in \mathbb{Z}$ ve $N(\alpha) \in \mathbb{Z}$ olur. Ayrıca $\mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$ olur ve bir $\beta \in \mathcal{O}$ için $\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$ olur.
:::

::: proof
$e_1, e_2$, $\mathcal{O}$ için bir $\mathbb{Z}$-tabanı olsun. Tam sayı $m_{kl}$ değerleriyle $\alpha e_1 = m_{11}e_1 + m_{21}e_2$ ve $\alpha e_2 = m_{12}e_1 + m_{22}e_2$ yazalım. $M^T - \alpha I$ matrisi sıfırdan farklı $(e_1, e_2)$ vektörünü sıfırlar, dolayısıyla $\det(M - \alpha I) = 0$ olur. Demek ki $\alpha$, tam sayı katsayılı $x^2 - (m_{11} + m_{22})x + \det M$ polinomunun bir köküdür. $\alpha \notin \mathbb{Q}$ ise bu polinom, $\alpha$'nın minimal polinomu olan $x^2 - \operatorname{Tr}(\alpha)x + N(\alpha)$ polinomudur. $\alpha \in \mathbb{Q}$ ise $\alpha$, tam sayı katsayılı monik bir polinomun rasyonel köküdür, dolayısıyla $\alpha \in \mathbb{Z}$ olur ve $2\alpha$ ile $\alpha^2$ tam sayıdır. Bu, $\mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$ olduğunu da verir.

$1 = ae_1 + be_2$ yazalım. $a$ ile $b$'nin bir ortak böleni $g$ için $1/g \in \mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$ olur, dolayısıyla $\gcd(a, b) = 1$ olur. $ae - bc = 1$ olacak şekilde $c, e$ tam sayılarını seçin. Satırları $(a, b)$ ve $(c, e)$ olan matrisin determinantı 1'dir, dolayısıyla $1$ ve $\beta = ce_1 + ee_2$, $\mathcal{O}$ için bir taban oluşturur.
:::

Demek ki $\beta \notin \mathbb{Q}$ elemanı $\beta^2 = t\beta - n$ eşitliğini sağlar ve $t = \operatorname{Tr}\beta$ ile $n = N(\beta)$ tam sayıdır. $\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$ düzeninin *diskriminantı* şudur:
$$ \operatorname{disc}(\mathcal{O}) = (\beta - \bar\beta)^2 = t^2 - 4n . $$ {#eq:cmul-disc}
Başka her üreteç, $m \in \mathbb{Z}$ için $\pm\beta + m$ biçimindedir ve bu, $\beta - \bar\beta$ değerini en fazla işaretçe değiştirir. $\beta - \bar\beta = 2i\operatorname{Im}\beta$ olduğundan diskriminant negatif bir tam sayıdır ve $\equiv t^2 \equiv 0$ ya da $1 \pmod 4$ olur.

Tersine, $D \equiv 0$ ya da $1 \pmod 4$ olan bir $D < 0$ tam sayısı alalım ve şunu yazalım:
$$ \mathcal{O}_D = \mathbb{Z} + \mathbb{Z}\beta_D , \qquad \beta_D = \frac{D + \sqrt{D}}{2} . $$ {#eq:cmul-order-d}
O zaman $\beta_D$'nin izi $D$, normu $(D^2 - D)/4 = D(D - 1)/4$ olur. $D \equiv 0, 1 \pmod 4$ olduğundan bu bir tam sayıdır. Böylece $\beta_D^2 = D\beta_D - D(D - 1)/4$ elemanı $\mathcal{O}_D$ içindedir ve $\mathcal{O}_D$ bir halkadır. Diskriminantı $D^2 - D(D - 1) = D$ olur.

::: theorem thm:cmul-orders (Bir sanal kuadratik cismin düzenleri)
$d > 0$ karesiz olsun ve $K = \mathbb{Q}(\sqrt{-d})$ olsun.

1. $\operatorname{Tr}\alpha \in \mathbb{Z}$ ve $N(\alpha) \in \mathbb{Z}$ olan $\alpha \in K$ elemanlarının kümesi $\mathcal{O}_K$ bir düzendir. Buna $K$'nin *tam sayılar halkası* denir. $-d \equiv 2, 3 \pmod 4$ ise bu halka $\mathbb{Z}[\sqrt{-d}]$'dir ve diskriminantı $d_K = -4d$ olur. $-d \equiv 1 \pmod 4$ ise bu halka $\mathbb{Z}[(1 + \sqrt{-d})/2]$'dir ve diskriminantı $d_K = -d$ olur.
2. $K$ içindeki her düzen, tek bir $f \geq 1$ tam sayısı için $\mathcal{O} = \mathbb{Z} + f\mathcal{O}_K$ biçimindedir ve $\operatorname{disc}(\mathcal{O}) = f^2 d_K$ olur.
3. $D \equiv 0, 1 \pmod 4$ olan her $D < 0$ tam sayısı için $\mathcal{O}_D$ halkası, $\mathbb{C}$ içinde diskriminantı $D$ olan tek düzendir.
:::

$f$ tam sayısına $\mathcal{O}$'nun *kondüktörü* denir. 2. ve 3. maddeleri ispatlıyoruz. 1. madde @exr:cmul-orders-proof alıştırmasıdır.

::: proof
2. $\mathcal{O}$, $K$ içinde bir düzen olsun. @lem:cmul-integral gereğince $\mathcal{O} \subseteq \mathcal{O}_K$ ve $\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$ olur. 1. madde gereğince $\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}w$ olur; burada $w = \sqrt{-d}$ ya da $w = (1 + \sqrt{-d})/2$ ve $(w - \bar w)^2 = d_K$ olur. $m$ ve $f$ tam sayılarıyla $\beta = m + fw$ yazalım. $\beta \notin \mathbb{Q}$ olduğundan $f \neq 0$ olur. $\beta$ yerine $\pm\beta - m$ alarak $\beta = fw$ ve $f \geq 1$ alabiliriz. Böylece $\mathcal{O} = \mathbb{Z} + \mathbb{Z}fw = \mathbb{Z} + f\mathcal{O}_K$ ve $\operatorname{disc}(\mathcal{O}) = f^2(w - \bar w)^2 = f^2 d_K$ olur. Bu, $f$'yi de belirler.

3. $\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$, diskriminantı $D = t^2 - 4n$ olan bir düzen olsun. O zaman $t \equiv D \pmod 2$ olur ve $\beta' = \beta + (D - t)/2$ elemanı da $\mathcal{O}$'yu üretir; izi $D$ ve diskriminantı aynıdır. Minimal polinomu $x^2 - Dx + n'$ için $D^2 - 4n' = D$ olur, dolayısıyla $\beta' = (D \pm \sqrt{D})/2$ olur. $(D - \sqrt{D})/2 = D - \beta_D$ olduğundan iki işaret de $\mathcal{O} = \mathcal{O}_D$ sonucunu verir.
:::

Demek ki düzenler diskriminantlarıyla listelenir ve $D = f^2 d_K$ olduğunda $\mathcal{O}_D$'nin kondüktörü $f$ olur. Bunlardan birkaçı:

| Düzen | $D$ | $f$ | $d_K$ |
| --- | --- | --- | --- |
| $\mathbb{Z}[\omega]$ | $-3$ | 1 | $-3$ |
| $\mathbb{Z}[i]$ | $-4$ | 1 | $-4$ |
| $\mathbb{Z}[(1 + \sqrt{-7})/2]$ | $-7$ | 1 | $-7$ |
| $\mathbb{Z}[\sqrt{-2}]$ | $-8$ | 1 | $-8$ |
| $\mathbb{Z}[\sqrt{-3}]$ | $-12$ | 2 | $-3$ |
| $\mathbb{Z}[2i]$ | $-16$ | 2 | $-4$ |
| $\mathbb{Z}[\sqrt{-7}]$ | $-28$ | 2 | $-7$ |

Örneğin $\beta_{-3} = (-3 + \sqrt{-3})/2 = \omega - 1$ olduğundan $\mathcal{O}_{-3} = \mathbb{Z}[\omega]$ olur. Ayrıca $\beta_{-4} = -2 + i$ olduğundan $\mathcal{O}_{-4} = \mathbb{Z}[i]$ olur. $\mathcal{O}_D$'nin bir temel paralelkenarının alanı $\operatorname{Im}\beta_D = \sqrt{|D|}/2$ olur (@fig:cmul-orders). Dolayısıyla $\mathbb{Z} + f\mathcal{O}_K$ alt grubunun $\mathcal{O}_K$ içindeki indeksi $f$'dir.

::: figure fig:cmul-orders {fig=t4-cmul-orders width=0.95}
$\mathbb{C}$ içinde kafes olarak üç düzen, $|\operatorname{Re} z| \le 2$, $|\operatorname{Im} z| \le 2.7$ penceresinde: $\mathbb{Z}[i]$ (solda, 25 nokta), $\mathbb{Z}[2i]$ (ortada, 15 nokta) ve $\mathbb{Z}[(1 + \sqrt{-7})/2]$ (sağda, 23 nokta). Her panelde boyalı paralelkenar, 1 ile ikinci üretecin gerdiği paralelkenardır. Alanları 1, 2 ve $\sqrt7/2 \approx 1.32$ olur. Bunlar $D = -4$, $-16$ ve $-7$ için $\sqrt{|D|}/2$ değerleridir.
:::

Bir düzenin $\alpha$ elemanı ancak ve ancak $N(\alpha) = 1$ ise tersinirdir, çünkü norm çarpımsaldır ve değerleri $\mathbb{Z}_{\geq 0}$ içindedir. Böylece $\mathbb{Z}[i]$ halkasının tersinir elemanları $\pm1$ ve $\pm i$, $\mathbb{Z}[\omega]$ halkasının tersinir elemanları $\pm1$, $\pm\omega$ ve $\pm\omega^2$ olur.

## İdeal olarak kafesler

::: proposition prop:cmul-lattice-ideal (CM eğrilerinin kafesleri ideallerdir)
$\tau \in \mathbb{H}$ sayısı, $a \geq 1$, $b$ ve $c$ tam sayıları için $a\tau^2 + b\tau + c = 0$ eşitliğini sağlasın. O zaman $\mathcal{O} = R(\Lambda_\tau)$, $K = \mathbb{Q}(\tau)$ cisminde bir düzendir ve $a\Lambda_\tau$, $\mathcal{O}$'nun sıfırdan farklı bir [[ideal|ideali]]dir. Dolayısıyla karmaşık çarpımlı bir eğrinin kafesi, endomorfizma halkasının bir idealine homotetiktir.
:::

::: proof
$R(\Lambda_\tau)$ kümesi $\mathbb{C}$'nin bir alt halkasıdır. $\alpha = \alpha \cdot 1 \in \Lambda_\tau$ olduğundan bu küme $\Lambda_\tau \subseteq K$ içinde yer alır. Yani rankı 2 olan serbest bir grubun alt grubudur. @lem:cmul-quadratic-tau gereğince $1$ ve $a\tau$ elemanlarını içerir, dolayısıyla rankı 2'dir ve bir düzendir. Ayrıca $a\Lambda_\tau = \mathbb{Z}a + \mathbb{Z}a\tau$ kümesi $\mathcal{O}$ içinde yer alır. $R(a\Lambda_\tau) = R(\Lambda_\tau)$ olduğundan $\mathcal{O}$ ile çarpma altında kapalıdır. Demek ki bir idealdir. Son iddia @eq:cmul-end-lattice eşitliğinden çıkar.
:::

Tersine, $\mathcal{O}$'nun sıfırdan farklı bir $I$ ideali, $R(I) \supseteq \mathcal{O}$ olan bir kafestir. İçerme kesin olabilir; $\mathbb{Z}[2i]$ içindeki $I = 2\mathbb{Z}[i]$ bunu gösterir.

::: check chk:cmul-orders
1. $\mathbb{Z}[3i]$ düzeninin diskriminantını ve kondüktörünü bulun.
2. $(1 + \sqrt{-5})/2$ elemanı $\mathbb{Q}(\sqrt{-5})$ cisminin bir düzeninde yer alır mı?
3. $\mathbb{C}$ üzerinde $y^2 = x^3 - x$ için $\operatorname{End}(E) = \mathbb{Z}[i]$ olduğunu gösterin.
:::
