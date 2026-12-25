---
title: Kuleler ve bileşik cisimler
source: content/A5-galois-theory/01-field-extensions/06-fext-tower.md
source_hash: "4c245b34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, kule yasasını ispatladı (A2, @thm:fld-tower): $K \subseteq E \subseteq L$ cisimler ise şu eşitlik geçerlidir:
$$ [L : K] = [L : E] \cdot [E : K] , $$
ve $L$'nin $K$ üzerindeki bir tabanı, $L$'nin $E$ üzerindeki bir tabanı ile $E$'nin $K$ üzerindeki bir tabanının elemanlarının çarpımlarından oluşur. Bu bölümde yasa, dereceleri hesaplamak için bir araca dönüşür. Başlıca kullanımı bir bölünebilirliktir.

::: corollary cor:fext-degree-divides (Derecelerin bölünebilirliği)
$L/K$ sonlu bir genişleme olsun.

1. $E$ bir ara cisim ise $[E : K]$, $[L : K]$'yi böler.
2. $\alpha \in L$ ise $\deg m_{\alpha, K}$, $[L : K]$'yi böler.
:::

::: proof
Birinci madde kule yasasının kendisidir. İkinci madde için $E = K(\alpha)$ alın. @thm:fext-degree-minpoly gereğince bu cismin $K$ üzerindeki derecesi $\deg m_{\alpha, K}$'dir.
:::

::: lean cor:fext-degree-divides
:::

Demek ki derecesi 4 olan bir cismin her elemanının $\mathbb{Q}$ üzerindeki derecesi 1, 2 ya da 4'tür, hiçbir zaman 3 olmaz. $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ genişlemesinin bir ara cismi $E$'nin derecesi 1, 2 ya da 4'tür. Derece 1 ise $E = \mathbb{Q}$ olur. Derece 4 ise kule yasası gereğince $E = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olur. Bu yüzden öbür ara cisimlerin hepsinin derecesi 2'dir. @sec:fext-extensions bunu vaat etmişti. Derecesi asal olan bir cismin, iki uç dışında ara cismi yoktur (@exr:fext-prime-degree).

## Q(∛2, ω) cismi

$x^3 - 2$ polinomunun üç karmaşık kökü $\theta$, $\omega\theta$ ve $\omega^2\theta$'dır. Burada $\theta = \sqrt[3]{2}$ gerçek sayıdır ve $\omega = e^{2\pi i/3}$'tür (@fig:fext-cube-roots). Üçünü de içeren en küçük cisim $L = \mathbb{Q}(\theta, \omega)$'dır: bu cisim üçünü de içerir ve $\theta$ ile $\omega\theta$'yı içeren bir cisim bunların oranı olan $\omega$'yı da içerir.

::: example ex:fext-cbrt2-omega (Q(∛2, ω) cisminin derecesi 6'dır)
$\theta$'nın $\mathbb{Q}$ üzerindeki minimal polinomu $x^3 - 2$'dir (@ex:fext-cbrt2-degree), bu yüzden $[\mathbb{Q}(\theta) : \mathbb{Q}] = 3$ olur. $\omega$ sayısı, $\mathbb{Q}(\theta)$ üzerinde $x^2 + x + 1$ polinomunun bir köküdür. $\mathbb{Q}(\theta) \subset \mathbb{R}$ ve $\omega$ gerçek olmadığı için $\omega$, $\mathbb{Q}(\theta)$ içinde değildir. Bu yüzden $x^2 + x + 1$ polinomunun $\mathbb{Q}(\theta)$ içinde kökü yoktur ve derecesi 2 olduğundan $\mathbb{Q}(\theta)$ üzerinde indirgenemezdir. Dolayısıyla $[L : \mathbb{Q}(\theta)] = 2$ olur ve şu eşitlik elde edilir:
$$ [\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 2 \cdot 3 = 6 , $$
ve bir taban $1, \theta, \theta^2, \omega, \omega\theta, \omega\theta^2$'dir. Bu, @fig:fext-cbrt2-tower içindeki soldaki kuledir.
:::

::: figure fig:fext-cbrt2-tower {fig=a5-fext-cbrt2-tower width=0.8}
$\mathbb{Q}$'dan $\mathbb{Q}(\sqrt[3]{2}, \omega)$'ya giden iki kule. Solda: $\mathbb{Q}(\sqrt[3]{2})$ üzerinden, önce 3 sonra 2 derecesiyle. Sağda: $\mathbb{Q}(\omega)$ üzerinden, önce 2 sonra 3 derecesiyle. İki çarpım da 6'dır.
:::

@fig:fext-cbrt2-tower içindeki öbür kule, derecesi 2 olan $\mathbb{Q}(\omega)$ üzerinden geçer. Toplam derecenin 6 olması ve kule yasası $[L : \mathbb{Q}(\omega)] = 3$ verir. Yani $x^3 - 2$ polinomu $\mathbb{Q}(\omega)$ üzerinde indirgenemez kalır. Bunu doğrudan kontrol etmek daha zor olurdu. $\mathbb{Q}(\omega\theta)$ ve $\mathbb{Q}(\omega^2\theta)$ cisimleri, derecesi 3 olan iki ara cisim daha verir. Bölüm 6, bu dördünün ve iki ucun ara cisimlerin tamamı olduğunu gösterir.

## Derecesi 6 olan bir eleman

$\gamma = \sqrt 2 + \sqrt[3]{3}$ olsun. $\gamma$'nın $\mathbb{Q}$ üzerindeki derecesi bir cismin derecesidir ve kule yasası bunu $\gamma$'nın tek bir kuvvetini almadan hesaplar.

::: example ex:fext-sqrt2-cbrt3 (√2 + ∛3 sayısının derecesi)
Önce $\mathbb{Q}(\gamma) = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ olduğunu gösterelim. $\subseteq$ kapsaması açıktır. $\supseteq$ için $\gamma - \sqrt 2 = \sqrt[3]{3}$ eşitliğinin küpünü alın:
$$ \gamma^3 - 3\sqrt 2\,\gamma^2 + 6\gamma - 2\sqrt 2 = 3 , \qquad\text{yani}\qquad \sqrt 2 = \frac{\gamma^3 + 6\gamma - 3}{3\gamma^2 + 2} . $$
Böylece $\sqrt 2 \in \mathbb{Q}(\gamma)$ olur ve sonra $\sqrt[3]{3} = \gamma - \sqrt 2$ de $\mathbb{Q}(\gamma)$ içindedir. Şimdi $L = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ olsun. $L$, derecesi 2 olan $\mathbb{Q}(\sqrt 2)$'yi ve derecesi 3 olan $\mathbb{Q}(\sqrt[3]{3})$'ü içerir. @cor:fext-degree-divides gereğince 2 ve 3, $[L : \mathbb{Q}]$'yu böler, dolayısıyla 6 da böler. Öte yandan $\sqrt[3]{3}$, $\mathbb{Q}(\sqrt 2)$ üzerinde $x^3 - 3$ polinomunun bir köküdür. Bu yüzden $[L : \mathbb{Q}(\sqrt 2)] \le 3$ ve $[L : \mathbb{Q}] \le 6$ olur. Dolayısıyla şu sonuç bulunur:
$$ [\mathbb{Q}(\sqrt 2 + \sqrt[3]{3}) : \mathbb{Q}] = 6 . $$
:::

@fig:fext-tower, bu akıl yürütmenin kullandığı iki kuleyi gösteriyor.

Demek ki $\gamma$'nın minimal polinomunun derecesi 6'dır. @exr:fext-sqrt2-cbrt3-minpoly bu polinomu şöyle hesaplar:
$$ x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 , $$
ve `numfield` testleri de bir sonraki kısmın yöntemiyle aynı polinomu bulur.

::: figure fig:fext-tower {fig=a5-fext-tower width=0.8}
$\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ cisminin iki kulesi. $\mathbb{Q}(\sqrt 2)$ üzerinden adımların dereceleri 2 ve 3'tür. $\mathbb{Q}(\sqrt[3]{3})$ üzerinden 3 ve 2'dir. En üstteki 6 derecesi, 2'nin ve 3'ün katıdır.
:::

## Bileşik cisim

İki örnekte de en üstteki cisim, verilen iki cismi içeren en küçük cisimdir.

::: definition def:fext-compositum (Bileşik cisim)
$E$ ve $F$, bir $L$ cisminin alt cisimleri olsun. $L$'nin $E$ ve $F$'yi içeren en küçük $EF$ alt cismine **bileşik cisim** (compositum) denir. $EF$, bu özelliği taşıyan bütün alt cisimlerin kesişimidir.
:::

::: lean def:fext-compositum
:::

$E = K(\alpha_1, \dots, \alpha_r)$ ve $F = K(\beta_1, \dots, \beta_s)$ ise $EF = K(\alpha_1, \dots, \alpha_r, \beta_1, \dots, \beta_s)$ olur. Dolayısıyla $\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$'tür. Bileşik cisim $L$'ye bağlıdır: $E$ ve $F$'yi birleştirmeden önce ikisinin tek bir cismin içinde olması gerekir. Derecesini sınırlamak için tamlık bölgeleri hakkında bir lemmaya ihtiyacımız var.

::: lemma lem:fext-domain-field (Sonlu boyutlu bir tamlık bölgesi bir cisimdir)
$K$ bir cisim ve $R$, $K$'yi alt halka olarak içeren bir [[integral-domain|tamlık bölgesi]] olsun. $R$, $K$ üzerinde bir uzay olarak sonlu boyutluysa $R$ bir cisimdir.
:::

::: proof
$r \in R$ sıfırdan farklı olsun. $\mu_r \colon R \to R$, $x \mapsto rx$ dönüşümü $K$-doğrusaldır. Bu dönüşüm birebirdir, çünkü bir tamlık bölgesinde $rx = 0$ olması $x = 0$ olmasını gerektirir. Sonlu boyutlu bir uzayın kendisine giden birebir doğrusal dönüşümü örtendir. Bu yüzden bir $x$ için $rx = 1$ olur.
:::

::: lean lem:fext-domain-field
:::

::: proposition prop:fext-compositum-degree (Bileşik cismin derecesi)
$E$ ve $F$, $L/K$ genişlemesinin ara cisimleri olsun ve $E/K$ sonlu olsun. O zaman:

1. $[EF : F] \le [E : K]$ ve dolayısıyla $[EF : K] \le [E : K] \cdot [F : K]$.
2. $[E : K]$ ve $[F : K]$ sonlu ve aralarında asal ise $[EF : K] = [E : K] \cdot [F : K]$.
:::

::: proof
1. $e_1, \dots, e_n$, $E$'nin $K$ üzerindeki bir tabanı olsun. $R$, $f_i \in F$ olmak üzere $\sum_i f_ie_i$ toplamlarının kümesi olsun. Her $e_ie_j$, $E$ içinde olduğu ve $e_k$'lerin $K$ katsayılı bir doğrusal birleşimi olduğu için $R$ çarpma altında kapalıdır. Böylece $R$, $L$'nin $E$ ve $F$'yi içeren bir alt halkasıdır. Bir cismin alt halkası olduğu için tamlık bölgesidir ve $F$ üzerinde boyutu en çok $n$'dir. @lem:fext-domain-field gereğince $R$ bir cisimdir, dolayısıyla $EF \subseteq R$ olur. Diğer kapsama da doğrudur, çünkü $EF$, $f_i$'leri ve $e_i$'leri içeren bir cisimdir. Böylece $EF = R$ ve $[EF : F] \le n$ olur. $F$ üzerindeki kule yasası ikinci sınırı verir.
2. Birinci madde gereğince $[EF : K]$ sonludur. @cor:fext-degree-divides gereğince $[E : K]$ ve $[F : K]$, $[EF : K]$'yi böler. Bunlar aralarında asal olduğundan çarpımları da böler ve birinci madde derecenin bu çarpımdan büyük olmadığını söyler.
:::

::: lean prop:fext-compositum-degree
:::

Önermenin 2. maddesi, $E = \mathbb{Q}(\sqrt 2)$ ve $F = \mathbb{Q}(\sqrt[3]{3})$ ile @ex:fext-sqrt2-cbrt3 içindeki 6 derecesini yeniden verir. Dereceler aralarında asal olmadığında sınıra ulaşılmayabilir.

::: example ex:fext-compositum-strict (Derecesi 9 değil, 6 olan bir bileşik cisim)
$\theta = \sqrt[3]{2}$ olmak üzere $E = \mathbb{Q}(\theta)$ ve $F = \mathbb{Q}(\omega\theta)$ olsun. İkisi de derecesi 3 olan cisimlerdir. Bileşik cisimleri $\omega = \omega\theta/\theta$'yı içerir, dolayısıyla $\mathbb{Q}(\theta, \omega)$'dır ve derecesi $6 < 3 \cdot 3$'tür. Burada $[EF : F] = 2$'dir ve bu, $[E : K] = 3$'ten küçüktür.
:::

::: pitfall pit:fext-compositum-intersection (Kesişimin aşikâr olması derecelerin çarpılmasını sağlamaz)
Vektör alt uzayları için $U \cap W = 0$ iken $\dim(U + W) = \dim U + \dim W$ olur. Cisimlerde bu benzerlik geçerli değildir. @ex:fext-compositum-strict içinde $E \cap F$'nin $\mathbb{Q}$ üzerindeki derecesi 3'ü böler ve $E \neq F$ olduğu için ($E$ gerçek, $F$ gerçek değil) 3 değildir. Yani $E \cap F = \mathbb{Q}$ olur ve yine de $[EF : \mathbb{Q}] = 6$'dır, 9 değil. @prop:fext-compositum-degree içindeki gibi aralarında asal dereceler güvenli bir testtir; aşikâr bir kesişim ise güvenli bir test değildir.
:::

::: check chk:fext-tower
1. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cisminin bir elemanının $\mathbb{Q}$ üzerindeki derecesi 4 olabilir mi?
2. $x^4 - 2$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu bilerek $[\mathbb{Q}(\sqrt[4]{2}, i) : \mathbb{Q}]$ değerini bulun.
3. $\mathbb{R}$ içinde $\mathbb{Q}(\sqrt 2)$ ile $\mathbb{Q}(\sqrt 8)$ cisimlerinin bileşik cismi nedir ve derecesi kaçtır?
:::
