---
title: "Değişmeli gruplar"
source: content/G12-lie-groups/02-exponential-map/02-gexp-abelian.md
source_hash: "ddaad7a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce parantezlerin sıfır olduğunu varsayalım. Bölüm 1'deki iki olgu bütün bölümde kullanılır (@thm:gliea-ad, @eq:gliea-ad-exp). $g \in G$ ve $X \in \mathfrak{g}$ için $g \exp(X) g^{-1} = \exp(\operatorname{Ad}(g) X)$'tir ve
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad \operatorname{ad} X(Y) = [X, Y] . $$ {#eq:gexp-ad}

::: lemma lem:gexp-commuting (Birbiriyle değişmeli elemanlar) {lean="none: Mathlib has the exponential map only for matrices and normed algebras, not for a Lie group"}
$X, Y \in \mathfrak{g}$ ve $[X, Y] = 0$ olsun. O zaman $\exp X \exp Y = \exp(X + Y) = \exp Y \exp X$'tir.
:::

::: proof
@eq:gexp-ad gereğince her $s$ için $\operatorname{Ad}(\exp sX) Y = e^{s \operatorname{ad} X} Y = Y$'dir. Demek ki $\exp(sX) \exp(tY) \exp(-sX) = \exp(tY)$'dir ve bütün $s$ ve $t$ için $\exp(sX)$, $\exp(tY)$ ile değişmelidir. O zaman $\gamma(t) = \exp(tX) \exp(tY)$, $\mathbb{R}$'den $G$'ye bir homomorfizmadır. Pürüzsüzdür ve $0$'daki hızı $X + Y$'dir. @thm:lgp-exponential gereğince $\gamma(t) = \exp(t(X + Y))$'dir. $t = 1$ koyun.
:::

Değişmeli bir grupta lemma bütün $X$ ve $Y$ için geçerlidir, dolayısıyla $\exp$, $\mathfrak{g}$ vektör uzayından $G$'ye bir homomorfizmadır. Çekirdeği $\mathfrak{g}$'nin bir alt grubudur ve $\exp$, $0$'ın yakınında birebirdir, dolayısıyla çekirdek ayrıktır. Bu alt gruplara ihtiyacımız var.

## Bir vektör uzayının ayrık alt grupları

Bir Lie grubunun bir $\Gamma$ alt grubu, $e$'nin bir komşuluğu $\Gamma$'nın $e$ dışında hiçbir elemanını içermiyorsa ayrıktır. $\Gamma$, $\mathbb{R}^n$'nin ayrık bir alt grubu olsun. Her yuvar $\Gamma$'nın yalnızca sonlu sayıda elemanını içerir. Sonsuz sayıda olsaydı, bunların ikisi birbirine istediğimiz kadar yakın olurdu ve farkları $\Gamma$'nın kısa bir elemanı olurdu.

::: lemma lem:gexp-discrete (Bir vektör uzayının ayrık alt grupları)
$\Gamma$, $\mathbb{R}^n$'nin ayrık bir alt grubu olsun. O zaman $\Gamma = \mathbb{Z} v_1 + \dots + \mathbb{Z} v_k$ olan doğrusal bağımsız $v_1, \dots, v_k$ vektörleri vardır.
:::

::: proof
Öklid uzayının $n$ boyutu üzerinde tümevarım kullanırız. $\Gamma = \{0\}$ ise $k = 0$ alın. Değilse $v_1$, $\Gamma$'nın $0$ dışındaki en kısa vektörlerinden biri olsun. Böyle bir vektör vardır, çünkü her yuvar $\Gamma$'nın sonlu sayıda elemanını içerir. $p$, $v_1$'e ortogonal $W$ uzayı üzerine [[orthogonal-projection|ortogonal izdüşüm]] olsun.

*$p(\Gamma)$ grubu $W$ içinde ayrıktır.* $p(\gamma) \ne 0$ olan bir $\gamma \in \Gamma$ alın. $\gamma$'dan, $m \in \mathbb{Z}$ olmak üzere bir $m v_1$ katını, $\gamma$'nın $v_1$ boyunca kısmının uzunluğu en çok $\frac{1}{2} |v_1|$ olacak biçimde çıkarın. Bu, $p(\gamma)$'yı değiştirmez ve $\gamma$ yine $0$ değildir. $v_1$ en kısa bir vektör olduğundan $|v_1|^2 \le |\gamma|^2 \le |p(\gamma)|^2 + \frac{1}{4} |v_1|^2$'dir. Demek ki $|p(\gamma)| \ge \frac{\sqrt{3}}{2} |v_1|$'dir.

*Bir taban.* Tümevarım gereğince, $p(v_2), \dots, p(v_k)$ bağımsız olacak ve $p(\Gamma)$'yı $\mathbb{Z}$ üzerinde gerecek biçimde $v_2, \dots, v_k \in \Gamma$ vardır. O zaman $v_1, \dots, v_k$ bağımsızdır. $\gamma \in \Gamma$ için $p(\gamma) = \sum_{i \ge 2} m_i p(v_i)$ olan $m_i$ tam sayıları vardır, dolayısıyla $\delta = \gamma - \sum_{i \ge 2} m_i v_i$, $\Gamma \cap \mathbb{R} v_1$ içindedir. $v_1$'in bir $m_1 v_1$ katını, uzunluğu en çok $\frac{1}{2} |v_1|$ olan bir vektör kalacak biçimde çıkarın. Bu vektör $\Gamma$ içindedir, dolayısıyla $0$'dır. Demek ki $\gamma = \sum_{i \ge 1} m_i v_i$'dir.
:::

::: lean lem:gexp-discrete
:::

@fig:gexp-discrete içindeki resim $v_1$'den $v_2$'ye geçiş adımını gösterir. Lemma, $\Gamma$'nın ayrık olmasını gerektirir. $\mathbb{R}$'nin $\mathbb{Z} + \mathbb{Z}\sqrt{2}$ alt grubu her $m \ge 1$ için $(\sqrt{2} - 1)^m$'yi içerir ve bu elemanlar $0$'a yakınsar. A4, $\mathbb{Z}^n$'nin her alt grubunun, rankı en çok $n$ olan serbest bir grup olduğunu ispatlar (@thm:snf-submodule-free). Burada $\Gamma$ bir $\mathbb{Z}^n$ grubunun içinde verilmiş değildir.

::: figure fig:gexp-discrete {fig=g12-gexp-discrete width=0.8}
$\mathbb{R}^2$'nin ayrık bir alt grubu. $0$ dışında hiçbir eleman, en kısa bir $v_1$ vektöründen geçen çemberin içinde değildir. Elemanlar paralel doğrular üzerindedir ve doğruların uzaklığı en az $\frac{\sqrt{3}}{2} |v_1|$'dir. Bir sonraki doğru üzerindeki herhangi bir $v_2$ elemanı tabanı tamamlar.
:::

## Bağlantılı değişmeli gruplar

::: theorem thm:gexp-abelian (Bağlantılı değişmeli Lie grupları) {lean="none: Mathlib has no exponential map of a Lie group"}
$G$, boyutu $n$ olan bağlantılı değişmeli bir Lie grubu olsun.

1. $\exp \colon \mathfrak{g} \to G$ dönüşümü $G$ üzerine örten bir homomorfizmadır, her noktada yerel difeomorfizmadır ve $\Gamma$ çekirdeği ayrıktır.
2. $k$, $\Gamma$'nın bir tabanındaki vektörlerin sayısı olmak üzere, $G$, $T^k \times \mathbb{R}^{n - k}$'ye izomorftur.
3. $k$ sayısı, Lie gruplarının birebir bir $T^l \to G$ homomorfizmasının var olduğu en büyük $l$'dir. Demek ki $0 \le k \le n$ olan $T^k \times \mathbb{R}^{n - k}$ gruplarından herhangi ikisi birbirine izomorf değildir.
:::

::: proof
1. Değişmeli bir grubun Lie cebirinin parantezi $0$'dır (@cor:gliea-center), dolayısıyla @lem:gexp-commuting gereğince $\exp$ bir homomorfizmadır. Görüntüsü, $e$'nin bir komşuluğunu içeren bir alt gruptur (@prop:lgp-exp-local). @lem:lgp-generated gereğince görüntü $G$'dir. $0$'ın yakınında $\exp$ dönüşümü bir difeomorfizmadır. $\exp(X_0 + X) = \exp(X_0) \exp(X)$ olduğundan her $X_0$'ın yakınında da öyledir. Özel olarak $0$'ın yakınında birebirdir, dolayısıyla $\Gamma$ ayrıktır.
2. $v_1, \dots, v_k$, @lem:gexp-discrete lemmasının $\Gamma$ için verdiği vektörler olsun ve bunları $\mathfrak{g}$'nin bir $v_1, \dots, v_n$ tabanına tamamlayın.
$$ (e^{2\pi i t_1}, \dots, e^{2\pi i t_k}, t_{k + 1}, \dots, t_n) \longmapsto \exp(t_1 v_1 + \dots + t_n v_n) $$
dönüşümü iyi tanımlıdır, çünkü $i \le k$ için $\exp v_i = e$'dir. Bu, $G$ üzerine örten bir homomorfizmadır. Birebirdir, çünkü $\sum t_i v_i \in \Gamma$, $i \le k$ için $t_i \in \mathbb{Z}$ ve $i > k$ için $t_i = 0$ demektir. Hem $(t_i) \mapsto (e^{2\pi i t_1}, \dots, t_n)$ hem $\exp$ yerel difeomorfizmadır, dolayısıyla dönüşüm de öyledir. Birebir örten bir yerel difeomorfizma bir difeomorfizmadır.
3. $F \colon T^l \to T^k \times \mathbb{R}^{n - k}$, Lie gruplarının birebir bir homomorfizması olsun. Görüntüsünün $\mathbb{R}^{n - k}$'ye izdüşümü kompakt bir alt gruptur. Bu $\{0\}$'dır, çünkü bir $v \ne 0$ vektörünün $mv$ katları sınırlı değildir. Demek ki $F$, $T^k$'nin içine gider. $F \circ \exp = \exp \circ \, dF_e$ (@thm:lgp-homomorphism) olduğundan ve $\exp$, $0$'ın yakınında birebir olduğundan $dF_e$ dönüşümü birebirdir, dolayısıyla $l \le k$'dir. $T^k$'nin içerme dönüşümü $l = k$ verir.
:::

Nokta ve doğruyla birlikte @fig:gexp-abelian, boyut $2$'ye kadar tam listedir. $\mathbb{C}^\times$ grubu silindirdir: üstel dönüşümü, çekirdeği $2\pi i \mathbb{Z}$ olan $e^z$'dir, dolayısıyla $\mathbb{C}^\times \cong S^1 \times \mathbb{R}$'dir.

::: figure fig:gexp-abelian {fig=g12-gexp-abelian width=1.0}
$\mathbb{R}$ doğrusu dışında, boyutu $1$ ve $2$ olan bağlantılı değişmeli Lie grupları: $S^1$ çemberi, $\mathbb{R}^2$ düzlemi, $S^1 \times \mathbb{R}$ silindiri ve $T^2$ simidi. Son üçünün üzerine $\mathfrak{g}$'nin koordinat doğrularının görüntüleri çizilmiştir.
:::

Aynı biçimde, iki bağımsız üreteci olan ayrık bir alt gruba göre her $\mathbb{C}/\Lambda$ bölüm grubu, gerçek bir Lie grubu olarak $T^2$ simididir.

Teorem bağlantılı bir grup gerektirir: $\mathbb{R}^\times \cong \{\pm 1\} \times \mathbb{R}$'nin iki bileşeni vardır.

::: check chk:gexp-abelian
1. $(2, 0)$, $(1, 1)$ ve $(0, 2)$ vektörleri $\mathbb{Z}^2$'nin bir alt grubunu üretir. @lem:gexp-discrete ispatındaki gibi en kısa bir vektör ve bir taban bulun.
2. Elemanları pozitif olan tersinir köşegen $2 \times 2$ matrislerin grubu, @thm:gexp-abelian teoremindeki grupların hangisidir?
3. @lem:gexp-commuting lemmasının karşıtı doğru mudur? Bütün $s, t \in \mathbb{R}$ için $\exp(sX)$ ile $\exp(tY)$'nin değişmeli olduğunu varsayın. $[X, Y]$ nedir?
:::
