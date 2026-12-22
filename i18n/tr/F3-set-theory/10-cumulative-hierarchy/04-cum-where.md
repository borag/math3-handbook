---
title: Neyin nerede yaşadığı
source: content/F3-set-theory/10-cumulative-hierarchy/04-cum-where.md
source_hash: "9b009107"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her kümenin bir rankı vardır. Bu yüzden küme olarak kodlanan her matematik nesnesi bir aşamada yaşar. Günlük matematiğin nesneleri düşük aşamalarda yaşar. Onları bulmak için iki olguyu kullanırız. Rankı $n$'den küçük sonlu kümelerden oluşan bir kümenin rankı en çok $n$'dir. Bir sıralı ikilinin rankı, iki koordinatının ranklarından büyüğünün iki fazlasıdır.

*Bir sıralı ikilinin rankı.* $a$ ve $b$ iki küme olsun ve $\rho = \max(\operatorname{rank}(a), \operatorname{rank}(b))$ olsun. @def:zrel-kuratowski-pair ile tanımlanan Kuratowski ikilisi $(a, b) = \{\{a\}, \{a, b\}\}$ kümesinin rankı $\rho + 2$'dir. @prop:cum-rank-properties önermesinin madde 3'ü gereğince $\{a, b\}$ kümesinin rankı $\rho + 1$'dir, $\{a\}$ kümesinin rankı en çok $\rho + 1$'dir ve ikilinin rankı $\rho + 2$'dir.

*Doğal sayılar.* @prop:cum-rank-properties önermesinin madde 4'ü gereğince her $n \in \omega$ elemanının rankı $n$'dir. Bu yüzden $V_\omega$ her doğal sayıyı içerir ve $\omega \subseteq V_\omega$ olur. $\omega$ kümesinin rankı $\omega$'dır ve $\omega \in V_{\omega + 1}$'dir.

*Tam sayılar.* Kısım 2.7'de $\mathbb{Z}$, $\omega \times \omega$ kümesinin bir bölümü olarak kurulmuştu. Doğal sayılardan oluşan bir ikilinin rankı sonludur. Bir tam sayı, $m - n$ farkı sabit olan $(m, n)$ ikililerinin bir sınıfıdır. Bu, her birinin rankı sonlu olan, ama rankları üstten sınırlı olmayan ikililerden oluşan sonsuz bir kümedir. Bu yüzden her tam sayının rankı $\omega$'dır ve $\mathbb{Z}$'nin rankı $\omega + 1$'dir.

*Rasyonel ve gerçek sayılar.* Tam sayılardan oluşan bir ikilinin rankı $\omega + 2$'dir. Bu ikililerin bir sınıfı olan rasyonel sayının rankı $\omega + 3$'tür ve $\mathbb{Q}$'nun rankı $\omega + 4$'tür. Gerçek sayı bir kesimdir, yani rasyonel sayılardan oluşan bir kümedir. Bu yüzden rankı $\omega + 4$'tür ve $\mathbb{R}$'nin rankı $\omega + 5$'tir. O zaman $\mathbb{R} \in V_{\omega + 6}$ olur ve $\mathcal{P}(\mathbb{R})$ kümesinin rankı $\omega + 6$'dır. $\mathbb{R}$'den $\mathbb{R}$'ye bir fonksiyon, gerçek sayı ikililerinden oluşan bir kümedir. Bu yüzden rankı $\omega + 7$'dir.

Kesin sayılar kodlamaya bağlıdır ve başka bir kodlama başka küçük sayılar verir. @fig:cum-where bu kümeleri hiyerarşi içine yerleştiriyor. Analizin ve cebirin çoğu $V_{\omega + \omega}$ aşamasının altında yaşar.

::: figure fig:cum-where {fig=f3-cum-where width=0.75}
Matematiğin bazı kümelerinin yaşadığı yerler. Doğal sayılar $V_\omega$ içindedir. $\omega$ kümesi ilk kez $V_{\omega + 1}$ içinde, $\mathbb{R}$ kümesi $V_{\omega + 6}$ içinde ve $\mathcal{P}(\mathbb{R})$ kümesi $V_{\omega + 7}$ içinde görünür. Hepsi $V_{\omega + \omega}$ aşamasının altındadır.
:::

ZFC'nin ne kadarı bir aşamada geçerlidir? Bir $\varphi$ formülü, her $\exists y$ ve $\forall y$ niceleyicisi sırasıyla $\exists y \in M$ ve $\forall y \in M$ olarak okunduğunda doğruysa, $M$ sınıfında *doğrudur* ve bu $\varphi^M$ ile yazılır. Bir aksiyom listesinin her aksiyomu $M$ içinde doğruysa, $M$ sınıfı bu listenin bir *model*i olur. Zermelo'nun 1908 aksiyomları, değiştirme olmadan ZFC aksiyomlarıdır. Zermelo'nun 1930'da yaptığı gibi, bunlara temel aksiyomunu ekleriz.

::: proposition prop:cum-zermelo-model (Zermelo aksiyomlarının bir modeli)
$\lambda > \omega$ bir limit ordinal olsun. O zaman $V_\lambda$, değiştirme dışındaki bütün ZFC aksiyomlarının bir modelidir. $V_{\omega + \omega}$ aşaması değiştirmenin bir modeli değildir.
:::

::: proof
Aksiyomları tek tek gözden geçiririz. Genişleme ve temel aksiyomları her geçişken kümede doğrudur: $V_\lambda$'nın, $V_\lambda$ içinde aynı elemanlara sahip iki elemanı, $V_\lambda$ geçişken olduğu için aynı elemanlara sahiptir.

Ayırma: $x \in V_\lambda$ ve $y \subseteq x$ ise $\operatorname{rank}(y) \le \operatorname{rank}(x) < \lambda$ olur, yani $y \in V_\lambda$. Çiftleme, birleşim ve kuvvet kümesi: @prop:cum-rank-properties gereğince $\{x, y\}$, $\bigcup x$ ve $\mathcal{P}(x)$ kümelerinin rankı en çok sırasıyla $\max(\operatorname{rank}(x), \operatorname{rank}(y)) + 1$, $\operatorname{rank}(x)$ ve $\operatorname{rank}(x) + 1$'dir. $\lambda$ bir limit olduğu için her biri $\lambda$'nın altındadır. Sonsuzluk: $\omega \in V_{\omega + 1} \subseteq V_\lambda$. Seçim: $x \in V_\lambda$ üzerinde bir seçim fonksiyonu, $x$'in elemanları ile onların elemanlarından oluşan ikililerin bir kümesidir. Bu yüzden rankı en çok $\operatorname{rank}(x) + 2$'dir ve $V_\lambda$ içindedir.

Değiştirme için $\lambda = \omega + \omega$ alalım. @prop:cum-rank-properties önermesinin madde 4'ü gereğince her $\omega + n$ ordinali $V_{\omega + \omega}$ içindedir. $n \mapsto \omega + n$ dönüşümü, niceleyicileri $V_{\omega + \omega}$ üzerinde dolaşan bir formülle tanımlanır. Görüntü kümesi $\{\omega + n : n \in \omega\}$'dir. Bu kümenin rankı $\omega + \omega$'dır, bu yüzden $V_{\omega + \omega}$ içinde değildir.
:::

ZFC'de değiştirme, $\{\omega + n : n \in \omega\}$ topluluğunun bir küme olduğunu ve dolayısıyla $\omega + \omega$'nın var olduğunu ispatlar. Zermelo'nun aksiyomları bunu ispatlamaz. Değiştirme olmadan von Neumann ordinali $\omega + \omega$ yoktur ve dolayısıyla $V_{\omega + \omega}$ aşaması da yoktur.

::: check chk:cum-where
1. $(\omega, 3)$ ikilisinin rankı nedir?
2. $\mathbb{R} \times \mathbb{R}$ kümesi $V_{\omega + 7}$ içinde midir?
3. $V_{\omega + 2}$ kuvvet kümesi aksiyomunun bir modeli midir? @prop:cum-zermelo-model ispatının hangi kısmı işlemez?
:::
