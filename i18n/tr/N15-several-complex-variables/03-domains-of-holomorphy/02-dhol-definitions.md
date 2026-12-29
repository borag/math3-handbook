---
title: "Holomorfluk bölgeleri"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/02-dhol-definitions.md
source_hash: "8e281698"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega$ üzerindeki bir fonksiyon, daha büyük bir küme üzerinde bir $g$ fonksiyonu varsa daha ileri gidebilir. $\Omega$'yı içeren bir açık küme üzerinde bir fonksiyon istemek çekici görünür. Ama bu, fazla bir istektir. Bir sınır noktasının yakınında $\Omega$'nın iki yanı olabilir ve $g$, $f$ ile yalnızca bir yanda uyuşabilir. @fig:dhol-definition içinde $V$ diski $\Omega$ ile iki parçada kesişir. Bu yüzden tanımda iki küme vardır: $g$'nin tanımlı olduğu $V$ ile $g$ ve $f$'nin uyuştuğu $W$.

::: figure fig:dhol-definition {fig=n15-dhol-definition width=0.95 panels=2}
Solda: bir $\Omega$ bölgesi ve $\Omega$ ile iki parçada kesişen bir $V$ diski. $V$ üzerindeki $g$ fonksiyonunun $f$ ile yalnızca küçük $W$ kümesi üzerinde uyuşması gerekir; o zaman $f$ ile $C$ parçası üzerinde uyuşur. Sağda: yarıklı disk. $\sqrt z$ fonksiyonu yarığın üst yanından $V$'ye genişler, alt yanından da genişler, ama iki yandan aynı anda genişlemez.
:::

::: definition def:dhol-domain (Holomorfluk bölgesi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. Şu iki özelliği olan $V, W \subseteq \mathbb{C}^n$ açık kümelerini ele alın:

1. $V$ bağlantılıdır ve $V \not\subseteq \Omega$'dır;
2. $\emptyset \ne W \subseteq V \cap \Omega$'dır.

Her $f \in \mathcal{O}(\Omega)$ için $W$ üzerinde $g = f$ olan bir $g \in \mathcal{O}(V)$ bulunacak biçimde, bu türden $V$ ve $W$ yoksa $\Omega$ kümesine **holomorfluk bölgesi** (domain of holomorphy) denir.

$f \in \mathcal{O}(\Omega)$ olsun. Bu $f$ fonksiyonunun kendisi için, $W$ üzerinde $g = f$ olan bir $g \in \mathcal{O}(V)$ bulunacak biçimde, bu türden $V$ ve $W$ yoksa $\Omega$ kümesine $f$'nin **varlık bölgesi** (domain of existence) denir.
:::

“Bölge” sözcüğüne karşın burada $\Omega$'nın bağlantılı olması gerekmez. Boş küme ve $\mathbb{C}^n$ holomorfluk bölgeleridir, çünkü onlar için hiçbir $V$ ve $W$ yoktur. $\Omega$ bir fonksiyonun varlık bölgesiyse bir holomorfluk bölgesidir. Karşıtı hiç de açık değildir: ilk tanımda, genişlemesi olmayan fonksiyon her $V, W$ çifti için başka olabilir. Kısım 3.5 karşıtını ispatlar.

$H$ Hartogs şekli, $V = \Delta^2$ ve $W = H$ ile @thm:hart-figure gereğince bir holomorfluk bölgesi değildir. $\mathbb{C}^2 \setminus \{0\}$ kümesi de @cor:hart-isolated sonucunun 2. maddesi gereğince değildir.

## Hesaba katılan parça

Sıradaki lemma, $V$ ve $W$ içeren her ispatta kullanılır. Genişlemenin sınırı geçtiği bir nokta verir.

::: lemma lem:dhol-boundary (Sınır noktası) {lean="none: not in Mathlib"}
$\Omega$, $V$ ve $W$, @def:dhol-domain tanımının 1. ve 2. özelliğini taşıyan açık kümeler olsun. $C$, $V \cap \Omega$'nın $W$ ile kesişen bir bileşeni olsun.

1. $f \in \mathcal{O}(\Omega)$, $g \in \mathcal{O}(V)$ ve $W$ üzerinde $g = f$ ise $C$ üzerinde $g = f$'dir.
2. Bir $p \in V \cap \partial C$ noktası vardır ve böyle her nokta $p \notin \Omega$'yı sağlar.
3. $P \subseteq V$, merkezi böyle bir $p$ noktası olan bir polidisk olsun. O zaman $P$ ve $P \cap C$ de 1. ve 2. özelliği taşır. $f$ ve $g$, 1. maddedeki gibiyse $g$'nin $P$'ye kısıtlaması $P \cap C$ üzerinde $f$ ile uyuşur.
:::

::: proof
*Madde 1.* $C$ kümesi bir bölgedir ve boş olmayan $C \cap W$ açık kümesi üzerinde $f = g$'dir. @thm:hsev-identity teoremini kullanın.

*Madde 2.* $C$ kümesi açıktır, boş değildir ve $V$'den farklıdır, çünkü $V \not\subseteq \Omega$'dır. $V$ bağlantılı olduğundan $C$, $V$ içinde kapalı değildir. Demek ki $C$'nin kapanışında $p \notin C$ olan bir $p \in V$ vardır. Şimdi $p$, $V \cap \partial C$'nin herhangi bir noktası olsun ve $p \in \Omega$ olduğunu varsayın. O zaman $p$, $V \cap \Omega$'nın bir $C'$ bileşenindedir. $C'$, $p$'nin bir komşuluğudur, dolayısıyla $C$ ile kesişir. Kesişen iki bileşen eşittir. Bu, $p \in C' = C$ verir, ama $C$ açık kümesi sınır noktalarının hiçbirini içermez.

*Madde 3.* $P$ polidiski bağlantılıdır ve $p \notin \Omega$'yı içerir. $p$, $C$'nin bir sınır noktası olduğundan $P$, $C$ ile kesişir. Gerisi 1. maddedir.
:::

3\. madde gereğince @def:dhol-domain içinde yalnızca $V$ polidisklerini isteyebilirdik. Tanımın anlamı aynı kalırdı.

::: example ex:dhol-slit (Yarıklı disk)
$\Omega = \Delta \setminus [0, 1)$ ve $f(z) = \sqrt z$, $0 < \arg z < 2\pi$ olan dal olsun. $V = D(\frac12, \frac14)$ diskini alın. O zaman $V \cap \Omega$'nın iki bileşeni vardır: $V$'nin üst ve alt yarısı. $V$ üzerinde $g$, kökün $g(\frac12) > 0$ olan dalı olsun. Üst yarıda $g = f$, alt yarıda $g = -f$'dir. Demek ki $V$ üzerindeki hiçbir holomorf fonksiyon $V \cap \Omega$'nın tamamında $f$ ile uyuşmaz: lemmanın 1. maddesi gereğince hem $g$'ye hem de $-g$'ye eşit olurdu. Tanımda $W = V \cap \Omega$ isteseydik $f$ yarıkta duruyor gibi görünürdü. Bizim tanımımızla $\Omega$, $\sqrt z$'nin varlık bölgesi değildir: $W$'yi üst yarıda alın.

Yine de $\Omega$, şimdi göstereceğimiz gibi, bir holomorfluk bölgesidir.
:::

## Düzlem kümeleri ve çarpımlar

::: proposition prop:dhol-first (İlk holomorfluk bölgeleri) {lean="none: not in Mathlib"}
1. $\mathbb{C}$'nin her açık altkümesi bir holomorfluk bölgesidir.
2. $\Omega_1 \subseteq \mathbb{C}^m$ ve $\Omega_2 \subseteq \mathbb{C}^n$ holomorfluk bölgeleriyse $\Omega_1 \times \Omega_2 \subseteq \mathbb{C}^{m+n}$ de öyledir.
:::

::: proof
*Madde 1.* $\Omega \subseteq \mathbb{C}$ açık olsun ve @def:dhol-domain tanımındaki gibi, bütün fonksiyonların kendilerine genişlediği $V$ ve $W$ bulunduğunu varsayın. $C$ ve $p$'yi @lem:dhol-boundary lemmasından alın. $p \notin \Omega$ olduğundan $f(z) = \frac{1}{z - p}$ fonksiyonu $\Omega$ üzerinde holomorftur. Demek ki $C$ üzerinde $g = f$ olan bir $g \in \mathcal{O}(V)$ vardır. $g$ fonksiyonu $p$'de süreklidir, dolayısıyla $p$ yakınında sınırlıdır. Ama $f$, $C$ üzerinde $p$ yakınında sınırlı değildir, çünkü $p$, $C$'nin bir sınır noktasıdır. Bu bir çelişkidir.

*Madde 2.* $\Omega = \Omega_1 \times \Omega_2$ olsun ve $\Omega$ üzerindeki bütün fonksiyonların kendilerine genişlediği $V$ ve $W$ bulunduğunu varsayın. Lemmanın 3. maddesi gereğince $V$'nin yerine bir $P$ polidiski alabiliriz. Merkezi olan $p = (p_1, p_2)$, $\Omega$'da değildir. Demek ki $p_1 \notin \Omega_1$ ya da $p_2 \notin \Omega_2$'dir. İki durum birbirine benzer ve birincisini ele alırız. $P_1 \subseteq \mathbb{C}^m$ ve $P_2 \subseteq \mathbb{C}^n$ polidiskleriyle $P = P_1 \times P_2$ yazın ve bir $(a, b) \in P \cap C$ noktası seçin. $W_1 = \{ z \in P_1 : (z, b) \in C \}$ koyun. Bu küme açıktır, $a$'yı içerir ve $P_1 \cap \Omega_1$'in içindedir. $P_1$ polidiski bağlantılıdır ve $p_1 \notin \Omega_1$'i içerir. Şimdi $f \in \mathcal{O}(\Omega_1)$ olsun. O zaman $F(z, w) = f(z)$, $\Omega$ üzerinde holomorftur, dolayısıyla $P \cap C$ üzerinde $G = F$ olan bir $G \in \mathcal{O}(P)$ vardır. $g(z) = G(z, b)$ fonksiyonu $P_1$ üzerinde holomorftur ve $W_1$ üzerinde $f$'ye eşittir. Demek ki $\Omega_1$ bir holomorfluk bölgesi değildir; bu bir çelişkidir.
:::

Tümevarımla her polidisk bir holomorfluk bölgesidir; düzlemdeki açık kümelerin her çarpımı da öyledir. Bidisk için bir fonksiyon bile biliyoruz.

::: example ex:dhol-bidisc (Bidisk için bir fonksiyon)
$h$, @eq:dhol-gap fonksiyonu olsun. O zaman $\Delta^2$, $f(z, w) = h(z) + h(w)$'nin varlık bölgesidir. $V$, $W$ ve $g$'nin bununla çeliştiğini varsayın. @lem:dhol-boundary gereğince $V = P_1 \times P_2$'nin, merkezi $(p_1, p_2) \notin \Delta^2$ olan bir bidisk ve bu merkezin $\Delta^2$'nin bir sınır noktası olduğunu varsayabiliriz. $\lvert p_1 \rvert = 1$ durumunu ele alırız. Öteki durum buna benzer. Son ispattaki gibi, $z \mapsto g(z, b) - h(b)$'nin $P_1$ diski üzerinde holomorf ve boş olmayan bir açık altküme üzerinde $h$'ye eşit olduğu bir $b \in P_2 \cap \Delta$ vardır. $P_1 \cap \Delta$ kümesi dışbükeydir, dolayısıyla iki fonksiyon onun üzerinde uyuşur. Ama $h$, birim çemberin, $h$'nin $\infty$'a yaklaştığı noktalarının yakınında $P_1 \cap \Delta$ üzerinde sınırlı değildir ve bu noktalar yoğundur. Bu bir çelişkidir.
:::

Demek ki bidiskin, sınırın tamamında duran bir fonksiyonu vardır ve yuvarın her sınır noktası için en azından bir fonksiyonu vardır. Kabuk ve Hartogs şekli için böyle bir fonksiyon yoktur. Bir sonraki kısım farkı $\Omega$'nın içinde bulur.

::: check chk:dhol-definitions
1. $\Omega = \Delta \setminus [0, 1)$ ve $f = \sqrt z$ için $V = D(\frac12, \frac14)$ ve $W$ olarak $V$'nin alt yarısını seçin. Hangi $g$, $\Omega$'nın $f$'nin varlık bölgesi olmadığını gösterir?
2. $\Delta \cup D(3, 1)$ bir holomorfluk bölgesi midir? Bağlantılı mıdır?
3. $\Omega = \Delta \times (\mathbb{C} \setminus \{0\})$ kümesi @prop:dhol-first gereğince bir holomorfluk bölgesidir. $\Omega$ üzerinde, $(0, 0)$'a genişlemeyen bir fonksiyon verin.
:::
