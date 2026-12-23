---
title: "Gömmeler"
source: content/T2-algebraic-number-theory/01-number-fields/04-nfld-embeddings.md
source_hash: "3377101f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $K$ sayı cisminin bir *gömme*si, bir $\sigma \colon K \to \mathbb{C}$ cisim homomorfizmasıdır. Birebirdir (A5, @prop:fext-hom-injective) ve $\sigma(1) = 1$ olduğundan her rasyonel sayıyı sabit bırakır. Demek ki bir gömme $K$'yi $\mathbb{C}$'nin bir alt cismi olarak gösterir. Şimdi bu resimleri sayıyoruz ve hepsine birlikte bakıyoruz.

::: proposition prop:nfld-embeddings (Bir sayı cisminin gömmeleri)
$K = \mathbb{Q}(\theta)$ derecesi $n$ olan bir sayı cismi, $f$ de $\theta$'nın minimal polinomu olsun.

1. $f$'nin $\mathbb{C}$ içinde $n$ farklı $\theta_1, \dots, \theta_n$ kökü vardır. Her $i$ için $K$'nin $\sigma_i(\theta) = \theta_i$ olan tek bir $\sigma_i$ gömmesi vardır ve $\sigma_1, \dots, \sigma_n$, $K$'nin bütün gömmeleridir.
2. $\alpha \in K$'nin $m_\alpha$ minimal polinomunun derecesi $d$ olsun. O zaman şu geçerlidir:
$$ \prod_{i=1}^{n} (x - \sigma_i(\alpha)) = m_\alpha(x)^{n/d} . $$ {#eq:nfld-char-poly}
:::

::: proof
1. $f$ polinomu, karakteristiği $0$ olan bir cisim üzerinde indirgenemezdir, dolayısıyla katlı kökü yoktur (A5, @thm:sepn-char-zero) ve $\mathbb{C}$ içinde $n$ farklı kökü vardır. Her $i$ için $\mathbb{Q}[x]$ üzerindeki $u(x) \mapsto u(\theta_i)$ dönüşümü $f$'yi $0$'a gönderir. @eq:nfld-presentation gereğince bu, $\sigma_i(\theta) = \theta_i$ olan bir $\sigma_i \colon K \to \mathbb{C}$ homomorfizması verir. $\sigma(\theta)$ bilindiğinde bir $\sigma$ gömmesi de bilinir, çünkü $u \in \mathbb{Q}[x]$ için $\sigma(u(\theta)) = u(\sigma(\theta))$ olur. $f(\sigma(\theta)) = \sigma(f(\theta)) = 0$ olduğundan $\sigma(\theta)$ değeri $\theta_i$'lerden biridir.
2. $P(x)$ soldaki çarpım olsun. $u \in \mathbb{Q}[x]$ olmak üzere $\alpha = u(\theta)$ yazın. O zaman $P(x) = \prod_i (x - u(\theta_i))$, $f$'nin köklerine göre simetriktir, dolayısıyla katsayıları $\mathbb{Q}$'nun içindedir (A5, @cor:splf-symmetric-roots). $P$'nin her $\sigma_i(\alpha)$ kökü $m_\alpha$'nın bir köküdür, çünkü $m_\alpha(\sigma_i(\alpha)) = \sigma_i(m_\alpha(\alpha)) = 0$ olur. $g$, $P$'nin $\mathbb{Q}[x]$ içindeki monik indirgenemez bir çarpanı olsun. $m_\alpha$ ile ortak bir kökü vardır ve ikisi de indirgenemezdir, dolayısıyla $g = m_\alpha$ olur. O zaman $P$, $m_\alpha$'nın bir kuvvetidir ve dereceler $n/d$ üssünü verir.
:::

::: lean prop:nfld-embeddings
:::

$m_\alpha$'nın $\mathbb{C}$ içindeki kökleri $\alpha$'nın *eşlenik*leridir. 2. madde gereğince $\sigma_1(\alpha), \dots, \sigma_n(\alpha)$ sayıları, her biri $n/d$ kez olmak üzere, $\alpha$'nın eşlenikleridir. Özel olarak ancak ve ancak $\sigma_i(\alpha)$ sayılarının hepsi birbirinden farklı ise $K = \mathbb{Q}(\alpha)$ olur. @eq:nfld-char-poly eşitliğindeki polinom aynı zamanda $K$ üzerinde $\alpha$ ile çarpmanın karakteristik polinomudur. Bunu görmek için $K$'nin $\mathbb{Q}(\alpha)$ üzerinde bir tabanını seçin. O zaman $K$, $\mathbb{Q}(\alpha)$'nın $n/d$ kopyasının doğrudan toplamıdır ve her kopya üzerinde karakteristik polinom $m_\alpha$'dır (A5, @prop:fext-operator-minpoly). Demek ki $\alpha$'nın izi ve normu şunlardır:
$$ \operatorname{Tr}(\alpha) = \sum_{i=1}^{n} \sigma_i(\alpha), \qquad \operatorname{N}(\alpha) = \prod_{i=1}^{n} \sigma_i(\alpha) . $$ {#eq:nfld-trace-norm}
Bölüm 2 bu iki sayıyı işe koşar.

@fig:nfld-conjugates, sayı cisimleri üreten üç sayının eşleniklerini gösterir.

::: figure fig:nfld-conjugates {fig=t2-nfld-conjugates width=1}
Üç sayının karmaşık düzlemdeki eşlenikleri. Solda: yalnız bir gerçek eşleniği ve aynı çember üzerinde bir karmaşık çifti olan $\sqrt[3]{2}$. Ortada: birim çember üzerinde dört eşleniği olan $\zeta_5$. Sağda: dört gerçek eşleniği $\pm\sqrt 2 \pm \sqrt 3$ olan $\sqrt 2 + \sqrt 3$.
:::

$K = \mathbb{Q}(\sqrt[3]{2})$ için birinci gömmenin görüntüsü gerçek sayı doğrusu üzerindeki $K$'dir. Öteki ikisinin görüntüleri $\mathbb{Q}(\zeta_3\sqrt[3]{2})$ ve $\mathbb{Q}(\zeta_3^2\sqrt[3]{2})$ cisimleridir; bunlar gerçek olmayan sayılar içerir.

## Gerçek ve karmaşık gömmeler

$\sigma$, $K$'nin bir gömmesi ise $\overline{\sigma}(\alpha) = \overline{\sigma(\alpha)}$ olan $\overline{\sigma}$ da öyledir. Ancak ve ancak $\sigma(K) \subset \mathbb{R}$ ise $\overline{\sigma} = \sigma$ olur. Bu durumda $\sigma$ bir *gerçek gömme*dir. Karmaşık denen öteki gömmeler $\sigma, \overline{\sigma}$ çiftleri hâlinde gelir.

::: definition def:nfld-signature (İmza)
$r_1$, $K$'nin gerçek gömmelerinin sayısı, $r_2$ de karmaşık gömme çiftlerinin sayısı olsun. $(r_1, r_2)$ ikilisine $K$ **sayı cisminin imzası** (signature of a number field) denir ve şu geçerlidir:
$$ r_1 + 2r_2 = n . $$ {#eq:nfld-signature}
$r_2 = 0$ olan bir sayı cismine **tümüyle gerçek cisim** (totally real field), $r_1 = 0$ olana ise *tümüyle karmaşık cisim* denir.
:::

::: lean def:nfld-signature
:::

Tanım hiçbir ilkel eleman kullanmaz. Ama imza bir ilkel elemandan okunabilir: $\sigma_i(K) = \mathbb{Q}(\theta_i)$ olduğundan $\sigma_i$ ancak ve ancak $\theta_i$ gerçek ise gerçektir. Demek ki $r_1$, $\theta$ nasıl seçilirse seçilsin, $f$'nin gerçek köklerinin sayısıdır. @fig:nfld-signature onun bir grafikten nasıl okunacağını gösterir.

::: figure fig:nfld-signature {fig=t2-nfld-signature width=0.95}
Yalnız bir gerçek kökü olan $x^3 - 2$'nin ve üç gerçek kökü olan $x^3 - 3x + 1$'in grafikleri. Bu polinomların tanımladığı cisimlerin imzaları $(1, 1)$ ve $(3, 0)$'dır.
:::

::: example ex:nfld-signature (İmzalar)
1. $\mathbb{Q}(\sqrt d)$ kuadratik cisminin imzası $d > 0$ için $(2, 0)$, $d < 0$ için $(0, 1)$'dir. Bunlar *gerçek* ve *sanal kuadratik cisimler*dir.
2. $x^3 - 2$ polinomu artandır ve yalnız bir gerçek kökü vardır, dolayısıyla $\mathbb{Q}(\sqrt[3]{2})$'nin imzası $(1, 1)$'dir.
3. $f(x) = x^3 - 3x + 1$ olsun. $f(-2) = -1$, $f(-1) = 3$, $f(1) = -1$ ve $f(2) = 3$ değerleri $(-2, -1)$, $(-1, 1)$ ve $(1, 2)$ aralıklarının her birinde bir kök olduğunu gösterir. $\pm 1$ sayıları kök değildir, dolayısıyla $f$, $\mathbb{Q}$ üzerinde indirgenemezdir ve cismi, imzası $(3, 0)$ olan tümüyle gerçek bir cisimdir.
4. $m \geq 3$ için hiçbir ilkel $m$-inci birim kök gerçek değildir. Demek ki $\mathbb{Q}(\zeta_m)$ tümüyle karmaşıktır ve imzası $(0, \varphi(m)/2)$'dir.
:::

$\mathbb{Q}(\sqrt[3]{2})$'nin gösterdiği gibi, ne tümüyle gerçek ne de tümüyle karmaşık olan cisimler vardır. Tek sayı olan bir $n$ derecesi için @eq:nfld-signature $r_1 \geq 1$ verir: derecesi tek sayı olan bir cismin gerçek bir gömmesi vardır.

## Doğru üzerinde yoğun, düzlemde ayrık

Yalnız bir gerçek gömme, $\mathbb{Q}(\sqrt 2)$'nin tam sayılarının kötü bir resmidir. $\varepsilon = \sqrt 2 - 1$ sayısı $\mathbb{Z}[\sqrt 2]$'nin içindedir ve $0$ ile $1$ arasındadır, dolayısıyla kuvvetleri $\mathbb{Z}[\sqrt 2]$'nin $0$'a yakınsayan elemanlarıdır. $\varepsilon^k$'den uzun her aralık, $\varepsilon^k$'nin bir rasyonel tam sayıyla çarpımı olan bir katını içerir. Demek ki $a, b \in \mathbb{Z}$ olmak üzere $a + b\sqrt 2$ sayıları doğru üzerinde yoğundur.

Şimdi iki gömmeyi aynı anda kullanın ve $\alpha = a + b\sqrt 2$ sayısını düzlemin şu noktası olarak çizin:
$$ (s, t) = (\sigma_1(\alpha), \sigma_2(\alpha)) = (a + b\sqrt 2,\; a - b\sqrt 2) $$ {#eq:nfld-two-embeddings}
$a = (s + t)/2$ ve $b = (s - t)/(2\sqrt 2)$ eşitliklerinden, düzlemin sınırlı bir parçasının bu noktalardan sonlu sayıda içerdiğini görürüz. Bunlar, tabanı $(1, 1)$, $(\sqrt 2, -\sqrt 2)$ olan bir kafes oluşturur. $\alpha$ birinci eksende $0$'a yakınsa ikinci eksende ondan uzaktır. Örneğin $\varepsilon^3 = 5\sqrt 2 - 7 \approx 0.071$'dir ve eşleniği $-7 - 5\sqrt 2 \approx -14.071$'dir.

@fig:nfld-real-dense iki resmi birlikte gösterir.

::: figure fig:nfld-real-dense {fig=t2-nfld-real-dense width=0.8}
$a, b \in \mathbb{Z}$ olmak üzere $a + b\sqrt 2$ sayıları, @eq:nfld-two-embeddings ile çizilmiş. Düzlemin noktaları bir kafes oluşturur. Alttaki doğrunun üzerindeki işaretler, yukarıda çizilen noktaların birinci koordinatlarıdır ve kafesin daha fazla noktası doğruyu yoğun biçimde doldururdu.
:::

Bu fikir her sayı cismi için işler: bütün gömmeleri birlikte kullandığımızda tam sayılar bir kafes oluşturur. Bu, Bölüm 5'teki sayılar geometrisinin başlangıcıdır. Sonraki kısımlar daha azına ihtiyaç duyar: $\mathcal{O}_K$'nin bir tabanına ve bütün eşlenikleri verilen bir diskin içinde olan tam sayıların sonlu sayıda olmasına.

::: check chk:nfld-embeddings
1. $\mathbb{Q}(\sqrt 2)$ içinde $1 + \sqrt 2$'nin eşlenikleri nelerdir ve $K = \mathbb{Q}(\sqrt 2, \sqrt 3)$ için $\sigma_i(1 + \sqrt 2)$ sayıları nelerdir?
2. $\mathbb{Q}(\sqrt 2, i)$'nin imzasını bulun.
3. Bir cismin derecesi $5$'tir. @eq:nfld-signature gereğince hangi imzalar olanaklıdır?
:::
