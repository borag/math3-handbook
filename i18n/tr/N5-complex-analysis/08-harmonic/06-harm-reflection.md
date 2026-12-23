---
title: Karşıt teorem ve yansıma
source: content/N5-complex-analysis/08-harmonic/06-harm-reflection.md
source_hash: "5ec70e9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Harmonik fonksiyonlar ortalama değer özelliğine sahiptir. Bu kısım bunun karşıtını ispatlar ve onu harmonik ve holomorf fonksiyonları bir doğrunun ötesine genişletmek için kullanır.

## Ortalama değerler fonksiyonu harmonik yapar

::: theorem thm:harm-mean-value-converse (Ortalama değer teoreminin karşıtı) {lean="none: rests on thm:harm-dirichlet-disc"}
$u$, $U$ açık kümesinde sürekli olsun ve ortalama değer özelliğine sahip olsun. O zaman $u$, $U$ üzerinde harmoniktir.
:::

::: proof
$\bar D(a, r) \subseteq U$ olsun. @thm:harm-dirichlet-disc, $D(a, r)$ diskine taşınmış hâliyle, $\bar D(a, r)$ üzerinde sürekli, $D(a, r)$ üzerinde harmonik ve çember üzerinde $u$'ya eşit olan bir $w$ fonksiyonunun var olduğunu söyler. $h = u - w$ olsun. $h$, $\bar D(a, r)$ üzerinde süreklidir, çember üzerinde $0$'dır ve $u$ ile $w$ ortalama değer özelliğine sahip olduğundan $D(a, r)$ üzerinde ortalama değer özelliğine sahiptir.

$M$, $h$'nin $\bar D(a, r)$ üzerindeki maksimum değeri olsun ve $M > 0$ varsayalım. O zaman $E = \{ z \in D(a, r) : h(z) = M \}$ kümesi boş değildir ve $D(a, r)$ içinde kapalıdır. Aynı zamanda açıktır. $b \in E$ noktasında, $b$ çevresindeki her küçük çember üzerinde $M - h \ge 0$ fonksiyonunun ortalaması $0$'dır, bu yüzden $b$ çevresindeki küçük bir disk üzerinde $h = M$ olur. $D(a, r)$ bağlantılı olduğundan $E = D(a, r)$ olur ve süreklilik gereğince çember üzerinde $h = M$ olur. Bu, orada $h = 0$ olmasıyla çelişir. Demek ki $h \le 0$ ve aynı şekilde $h \ge 0$. Böylece $D(a, r)$ üzerinde $u = w$ olur ve $u$ orada harmoniktir.
:::

Teorem, harmonik fonksiyonların yerel düzgün limitinin harmonik olduğunun ikinci bir ispatını verir: ortalama değer özelliği limite geçer. Teorem ayrıca, bir fonksiyonun türevlerinin önceden bilinmediği bir doğru boyunca harmonikliğin kontrol edilmesini kolaylaştırır.

## Harmonik fonksiyonların yansıması

$U$, gerçek eksene göre simetrik bir bölge olsun: $z \in U$ ancak ve ancak $\bar z \in U$ ise. $U^+ = \{ z \in U : \operatorname{Im} z > 0 \}$, $U^- = \{ z \in U : \operatorname{Im} z < 0 \}$ ve $I = U \cap \mathbb{R}$ olsun. @fig:harm-reflection böyle bir bölgeyi gösteriyor.

::: figure fig:harm-reflection {fig=n5-harm-reflection width=0.5}
Gerçek eksene göre simetrik bir $U$ bölgesi. Üst kısım $U^+$ ve alt kısım $U^-$ birbirinin ayna görüntüsüdür ve gerçek eksenin kalın çizilmiş $I$ parçası boyunca buluşurlar. $z \in U^+$ noktası ve ayna noktası $\bar z \in U^-$ işaretlenmiştir. Yansıtılmış fonksiyon $\bar z$ noktasında, harmonik bir $v$ için $-v(z)$, holomorf bir $f$ için $\overline{f(z)}$ değerini alır.
:::

::: theorem thm:harm-schwarz-reflection (Schwarz yansıma ilkesi) {lean="none: rests on thm:harm-mean-value-converse"}
$U$, $U^+$, $U^-$ ve $I$ yukarıdaki gibi olsun.

1. $v$, $U^+ \cup I$ üzerinde sürekli, $U^+$ üzerinde harmonik ve $I$ üzerinde $0$ olsun. O zaman $U^+ \cup I$ üzerinde $V = v$ ve $U^-$ üzerinde $V(z) = -v(\bar z)$ ile tanımlanan $V$, $U$ üzerinde harmoniktir.
2. $f$, $U^+ \cup I$ üzerinde sürekli, $U^+$ üzerinde holomorf ve $I$ üzerinde gerçek olsun. O zaman $U^+ \cup I$ üzerinde $F = f$ ve $U^-$ üzerinde $F(z) = \overline{f(\bar z)}$ ile tanımlanan $F$, $U$ üzerinde holomorftur.
:::

::: proof
1. $V$'nin iki parçası da $I$ üzerinde $0$'dır, bu yüzden $V$, $U$ üzerinde süreklidir. $(x, y) \mapsto (x, -y)$ yansıması Laplace operatörünü değiştirmediğinden $V$, $U^-$ üzerinde harmoniktir. Böylece $V$, $U^+$ ve $U^-$ noktalarında ortalama değer özelliğine sahiptir. $a \in I$ ve $D(a, \rho) \subseteq U$ olsun. $0 < r < \rho$ için $a + re^{-it}$ noktası $a + re^{it}$ noktasının ayna noktasıdır, dolayısıyla $V(a + re^{-it}) = -V(a + re^{it})$ olur. $V(a + re^{it})$ fonksiyonunun $(\pi, 2\pi)$ üzerindeki integrali, $(0, \pi)$ üzerindeki integrali yok eder ve ortalama $0 = V(a)$ olur. @thm:harm-mean-value-converse gereğince $V$, $U$ üzerinde harmoniktir.

2. $F$ fonksiyonu $U^+$ üzerinde holomorftur, $U^-$ üzerinde de @exr:harm-reflection-proof gereğince holomorftur. $a \in I$ ve $D = D(a, \rho) \subseteq U$ olsun. 1. madde $v = \operatorname{Im} f$ için uygulanır ve $U$ üzerinde $V(\bar z) = -V(z)$ özelliğine sahip harmonik bir $V$ verir. @thm:harm-conjugate-exists gereğince $D$ üzerinde $\operatorname{Re} h = V$ olan holomorf bir $h$ vardır. $G = ih$ olsun, böylece $\operatorname{Im} G = V$ olur.

$D \cap U^+$ üzerinde $G - f$ holomorftur ve sanal kısmı $0$'dır, dolayısıyla gerçek bir sabittir (@prop:hol-modulus-constant). $G$'den bu sabiti çıkarın; o zaman $D \cap U^+$ üzerinde $G = f$ olur. $\tilde G(z) = \overline{G(\bar z)}$ fonksiyonu $D$ üzerinde holomorftur ve $\operatorname{Im} \tilde G(z) = -V(\bar z) = V(z)$ olur. Böylece $G - \tilde G$, $D$ üzerinde gerçek bir sabittir ve $z = a$ noktasında $2i \operatorname{Im} G(a) = 2i V(a) = 0$ olur. Dolayısıyla $D$ üzerinde $G(z) = \overline{G(\bar z)}$ olur. $D \cap U^-$ üzerinde bu, $G(z) = \overline{f(\bar z)} = F(z)$ verir ve $D \cap I$ üzerinde süreklilik gereğince $G = F$ olur. Böylece $F = G$, $D$ üzerinde holomorftur.
:::

Teoremin 2. maddesi, **yansıma ilkesi**nin (reflection principle) olağan biçimidir. Bir doğru parçasının bir yanında holomorf olan ve parça üzerinde gerçek olan bir fonksiyon, parçanın ötesine genişler. Bölüm 9'da Möbius dönüşümleri gerçek ekseni çemberlere gönderir ve ilke o zaman fonksiyonları çember yaylarına göre yansıtır.

::: example ex:harm-reflect-real (Gerçek eksende gerçek olan fonksiyonlar)
$f$ tam fonksiyon olsun ve $\mathbb{R}$ üzerinde gerçek olsun. O zaman $g(z) = \overline{f(\bar z)}$, 2. madde gereğince tam fonksiyondur ve $\mathbb{R}$ üzerinde $f$'ye eşittir. [[identity-theorem]] gereğince her $z$ için $f(\bar z) = \overline{f(z)}$ olur. $f = \sin$ için bu, $\sin \bar z = \overline{\sin z}$ verir. Böyle bir fonksiyonun sıfırları ve değerleri eşlenik çiftler hâlinde gelir.
:::

İkinci bir örnek, “$I$ üzerinde gerçek” varsayımının neden kullanıldığını gösterir. Esas dalıyla $f(z) = \sqrt z$ fonksiyonu kapalı üst yarı düzlemde süreklidir ve açık üst yarı düzlemde holomorftur. $[0, \infty)$ üzerinde gerçektir ama $(-\infty, 0)$ üzerinde gerçek değildir. İlke onu pozitif gerçek eksenin ötesine, yarıklı düzlem üzerindeki esas dala genişletir, ama negatif gerçek eksenin ötesine genişletmez.

::: check chk:harm-reflection
1. Üst yarı düzlemde $v = \operatorname{Im}(z^2) = 2xy$ olsun. Alt yarı düzlemdeki yansıtılmış $V$ fonksiyonu nedir?
2. $f$, $\{ z \in \mathbb{D} : \operatorname{Im} z > 0 \}$ üst yarım diskinde holomorf olsun, $(-1, 1)$ aralığına kadar sürekli olsun ve orada gerçek olsun. $f$'nin $[-1/2, 1/2]$ üzerinde sonsuz sayıda sıfırı varsa $f = 0$ olduğunu gösterin.
3. Ortalama değer özelliği, $I$ üzerindeki noktalarda $V$'nin türevleriyle neden kontrol edilemez?
:::
