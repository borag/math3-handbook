---
title: "Büyük dereceli bölenlerle gömmeler"
source: content/G6-riemann-surfaces/08-algebraic-curves/03-acrv-embedding.md
source_hash: "f31aca42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:divl-linear-system-map gereğince $l(D) = n + 1 \geq 1$ olan bir $D$ böleni bir $\varphi_D \colon X \to \mathbb{P}^n$ holomorf dönüşümü verir ve 3. madde gereğince, sistemin taban noktası yoksa, bir hiperdüzlem $|D|$'deki bir bölene geri çekilir. Demek ki $\varphi_D$'nin geometrisi boyutlardan okunabilir.

::: definition def:acrv-very-ample (Çok bol bölen) {lean="none: a holomorphic embedding into projective space needs a complex manifold structure on projective space, which Mathlib does not have"}
Kompakt bir Riemann yüzeyi üzerindeki bir $D$ böleni için $l(D) \geq 1$ ise, $|D|$ taban noktasızsa ve $\varphi_D$ bir gömmeyse $D$'ye **çok bol bölen** (very ample divisor) denir.
:::

Taban noktaları üzerindeki koşul dışarıda bırakılamaz. $p$, $|D|$'nin bir taban noktasıysa $\varphi_D = \varphi_{D - p}$'dir, dolayısıyla hiperdüzlemler $|D|$'deki bölenleri kesmezken $\varphi_D$ bir gömme olabilir.

::: proposition prop:acrv-separate (Noktaları ve teğetleri ayırmak) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
$D$, kompakt bir $X$ Riemann yüzeyi üzerinde $l(D) \geq 1$ olan bir bölen olsun. O zaman $D$ ancak ve ancak şu koşul sağlanırsa çok boldur:
$$ l(D - p - q) = l(D) - 2 \quad \text{şu noktaların hepsi için: } p, q \in X, \text{ burada } p = q \text{ olabilir} . $$ {#eq:acrv-separate}
:::

::: proof
$f_0, \dots, f_n$, $L(D)$'nin bir tabanı olsun. Bir nokta çıkarmak $l$'yi $0$ ya da $1$ düşürür (@thm:divl-dimension-bound).

*@eq:acrv-separate koşulunu varsayın.* O zaman $D$'den $D - p$'ye ve oradan $D - p - q$'ya giden iki adımın ikisi de boyutu $1$ düşürür. Birinci adım $|D|$'nin taban noktasız olduğunu gösterir (@eq:divl-base-point-free). $p \neq q$ olsun. $L(D - q)$'da olan, ama $L(D - p - q)$'da olmayan bir $f = \sum_j a_j f_j$ vardır. @thm:divl-linear-system-map teoreminin 3. maddesi gereğince $\sum_j a_j X_j = 0$ hiperdüzlemi $\varphi_D(q)$'yu içerir, $\varphi_D(p)$'yi içermez. Demek ki $\varphi_D$ birebirdir. $p = q$ olsun, $z$, $p$ merkezli bir harita olsun ve $F_j = z^{D(p)} f_j$ olsun. Bu fonksiyonlar $p$ yakınında holomorftur ve $p$ taban noktası olmadığından bir $F_k(p) \neq 0$'dır. $L(D - p)$'de olan, ama $L(D - 2p)$'de olmayan bir $f = \sum_j a_j f_j$ vardır. Demek ki $\sum_j a_j F_j$'nin $p$'de basit bir sıfırı vardır, $\sum_j a_j F_j/F_k$'nin de öyle. Demek ki bir $F_j/F_k$'nin $p$'deki türevi sıfırdan farklıdır ve $\varphi_D$, $p$'de bir daldırmadır.

*$D$'nin çok bol olduğunu varsayın.* O zaman her $p$ için $l(D - p) = l(D) - 1$'dir. $p \neq q$ olsun. $\varphi_D(q)$'yu içeren ve $\varphi_D(p)$'yi içermeyen bir hiperdüzlem vardır. Bu, $L(D - q)$'da olan ve $L(D - p - q)$'da olmayan bir fonksiyon verir, dolayısıyla $l(D - p - q) = l(D) - 2$'dir. $p = q$ olsun ve $F_k(p) \neq 0$ olmak üzere $F_j/F_k$'nin $p$'deki türevi sıfırdan farklı olsun. $c = F_j(p)/F_k(p)$ için $F_j - c F_k = F_k (F_j/F_k - c)$ fonksiyonunun $p$'de basit bir sıfırı vardır. Demek ki $f_j - c f_k$, $L(D - p)$'dedir ve $L(D - 2p)$'de değildir ve $l(D - 2p) = l(D) - 2$'dir.
:::

@fig:acrv-separate iki durumu gösterir. $p \neq q$ için koşul iki noktayı ayırır, $p = q$ için ise $\varphi_D(p)$'den geçen ve eğriye teğet olmayan bir hiperdüzlem bulur.

::: figure fig:acrv-separate {fig=g6-acrv-separate width=0.95}
Düzlemdeki bir eğri için, hiperdüzlem olarak kesikli bir doğruyla, @prop:acrv-separate önermesinin iki koşulu. (a) $\varphi(q)$'dan geçen ve $\varphi(p)$'den geçmeyen bir doğru, $L(D - q)$'da olup $L(D - p - q)$'nun dışında olan bir fonksiyondan gelir. (b) Eğriyi $\varphi(p)$'de kesip geçen bir doğru, $L(D - p)$'de olup $L(D - 2p)$'nin dışında olan bir fonksiyondan gelir. Noktalı doğru teğettir.
:::

::: theorem thm:acrv-very-ample (Derecesi en az 2g + 1 olan bölenler) {lean="none: the proof uses the Riemann-Roch theorem and embeddings into projective space, which Mathlib does not have"}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $D$, $\deg D \geq 2g + 1$ olan bir bölen olsun. O zaman $D$ çok boldur ve $\varphi_D$, $n = \deg D - g$ ile, $X$'i $\mathbb{P}^n$'ye gömer. Özel olarak $X$'in $\mathbb{P}^{g + 1}$'e bir gömmesi vardır.
:::

::: proof
@prop:rroc-large-degree gereğince $l(D) = \deg D + 1 - g \geq g + 2$'dir ve @eq:acrv-separate geçerlidir. Demek ki @prop:acrv-separate gereğince $D$ çok boldur ve $n = l(D) - 1 = \deg D - g$'dir. $D = (2g + 1) p$ böleni $n = g + 1$ verir.
:::

$\varphi_D$ dönüşümü sürekli ve birebirdir ve $X$ kompakttır. Demek ki $\varphi_D$, $\mathbb{P}^n$'de kapalı olan görüntüsü üzerine bir homeomorfizmadır. $g = 0$ ve $\deg D = 1$ için dönüşüm $\mathbb{P}^1$ üzerine biholomorf bir dönüşümdür. $g = 1$ ve $\deg D = 3$ için Kısım 8.1'in düzlem kübiğidir.

$2g + 1$ sınırı, yalnızca dereceye bağlı olan en iyi sınırdır. $g \geq 1$ ve $D = K + p + q$ olsun; derecesi $2g$'dir. O zaman @prop:rroc-canonical gereğince $l(D) = g + 1$ ve $l(D - p - q) = l(K) = g$'dir, dolayısıyla $D$ çok bol değildir. $\varphi_D$ dönüşümü $p$ ve $q$'yu aynı noktaya götürür ya da $p = q$ ise $p$'deki türevi $0$'dır.

::: proposition prop:acrv-genus-two-space (Uzayda cins 2) {lean="none: the proof uses the theorem that a divisor of degree at least 2g + 1 is very ample, which rests on the Riemann-Roch theorem that Mathlib does not have"}
$X$, cinsi $2$ olan kompakt bir Riemann yüzeyi ve $\deg D = 5$ olsun. O zaman $\varphi_D$, $X$'i $\mathbb{P}^3$'e gömer. Görüntü hiçbir düzlemde değildir ve her düzlem onunla, @eq:divl-hyperplane-divisor böleninin katlılıklarıyla sayıldığında, $5$ noktada karşılaşır.
:::

::: proof
Burada $2g + 1 = 5$ ve $\deg D - g = 3$'tür, dolayısıyla birinci iddia @thm:acrv-very-ample teoremidir. Ötekiler, $|D|$'deki bölenlerin derecesi $5$ olduğundan, @thm:divl-linear-system-map teoreminin 3. maddesidir.
:::

$y^2 = x^5 - 1$ ve $D = 5 \infty$ için bu, @ex:acrv-genus-two örneğindeki $(1 : x : x^2 : y)$ dönüşümüdür. $\delta \neq 0$ olan $\alpha + \beta x + \gamma x^2 + \delta y = 0$ düzlemi görüntüyle $\delta^2 (x^5 - 1) = (\alpha + \beta x + \gamma x^2)^2$ olduğu yerde karşılaşır; bu, $x$'e göre derecesi $5$ olan bir polinom denklemidir.

::: check chk:acrv-embedding
1. $\mathbb{P}^1$ üzerinde $D$ hangi $D$'ler için çok boldur?
2. Bir simit üzerinde $\deg D = 2$ olsun. $D \sim p + q$ olduğunda $l(D - p - q)$'yu bulun ve $D$'nin çok bol olmadığı sonucuna varın.
3. Cinsi $3$ olan bir yüzey için @thm:acrv-very-ample teoreminin verdiği en küçük $n$'yi ve $\mathbb{P}^n$'deki eğrinin derecesini bulun.
:::
