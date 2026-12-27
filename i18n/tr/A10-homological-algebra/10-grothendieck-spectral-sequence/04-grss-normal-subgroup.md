---
title: "Bir normal alt grup"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/04-grss-normal-subgroup.md
source_hash: "43354d74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lyndon, Hochschild ve Serre'in spektral dizisi

$N$, $G$'nin bir normal alt grubu ve $Q = G/N$ olsun. @eq:grss-opening gereğince $A \mapsto A^G$ funktörü, $G$-modüllerinden $Q$-modüllerine giden $A \mapsto A^N$ ile $B \mapsto B^Q$'nun bileşkesidir.

::: theorem thm:grss-lhs (Lyndon, Hochschild, Serre) {lean="none: Mathlib has no the Lyndon Hochschild Serre spectral sequence"}
$A$ bir $G$-modülü olsun. $H^q(N, A)$ ve $H_q(N, A)$ grupları doğal biçimde $Q$-modülüdür ve şu doğal birinci bölge spektral dizileri vardır:
$$ E_2^{p,q} = H^p(Q, H^q(N, A)) \Rightarrow H^{p+q}(G, A) , \qquad E^2_{p,q} = H_p(Q, H_q(N, A)) \Rightarrow H_{p+q}(G, A) . $$ {#eq:grss-lhs}
:::

::: proof
Bir $B$ $Q$-modülü $G \to Q$ yoluyla bir $G$-modülüdür ve bu funktör iki yandan tamdır. Bir $B \to A$ $G$-modül homomorfizmasının görüntüsü $A^N$'dedir. Demek ki bu funktör $A \mapsto A^N$'nin sol adjointidir ve $A \mapsto A^N$, injektif modülleri injektif modüllere gönderir (@prop:resl-adjoint). Demek ki @thm:grss-grothendieck uygulanır. Limit $H^{p+q}(G, A)$, ikinci sayfa ise $H^p(Q, R^q(-)^N(A))$'dır.

Geriye $R^q(-)^N(A)$'yı bir grup olarak hesaplamak kalır. $N$'ye kısıtlamanın iki yandan tam $\mathbb{Z}[G] \otimes_{\mathbb{Z}[N]} -$ sol adjointi olduğundan, injektif bir $G$-modülü bir $N$-modülü olarak injektiftir. Demek ki $A$ $G$-modülünün bir $I$ injektif çözülümü, $A$ $N$-modülünün de bir injektif çözülümüdür ve $H^q(I^N) = H^q(N, A)$'dır. $Q$ grubu $I^N$ üzerinde, dolayısıyla $H^q(N, A)$ üzerinde etki eder.

Homoloji için $A \mapsto A_N$, $Q$-modüllerinden $G$-modüllerine giden aynı iki yandan tam funktörün sol adjointidir, dolayısıyla projektif modülleri projektif modüllere gönderir. Ayrıca $A_G = (A_N)_Q$'dur ve projektif bir $G$-modülü $N$ üzerinde projektiftir. Şimdi @eq:grss-left kullanın.
:::

Buna **Lyndon-Hochschild-Serre spektral dizisi** (Lyndon-Hochschild-Serre spectral sequence) denir (@fig:grss-lhs). Hesaplar için $Q$'nun kozincirler üzerindeki etkisi gerekir.

::: figure fig:grss-lhs {fig=a10-grss-lhs width=0.95}
Bölüm grubu $Q$ olan bir $N$ normal alt grubu için ikinci sayfa. Alt kenarda $Q$'nun $A^N$'de değerli kohomolojisi, sol kenarda $N$'nin kohomolojisi üzerinde $Q$'nun değişmezleri vardır.
:::

::: proposition prop:grss-action-rows (Satırlar üzerindeki etki) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
$x \in Q$, $g \in G$'nin sınıfı olsun. $f\colon N^q \to A$ kozincirleri üzerinde $x$'in $H^q(N, A)$ üzerindeki etkisi şudur:
$$ (g \cdot f)(n_1, \dots, n_q) = g\, f(g^{-1}n_1g, \dots, g^{-1}n_qg) . $$ {#eq:grss-action}
:::

::: proof
$P \to \mathbb{Z}$, $\mathbb{Z}[G]$ üzerindeki bar çözülümü olsun. $\mathbb{Z}[N]$ üzerinde de bir projektif çözülümdür. $G$ grubu $\operatorname{Hom}_N(P, A)$ üzerinde $(gh)(y) = g\,h(g^{-1}y)$ ile etki eder ve $N$ birim dönüşüm olarak etki eder. Demek ki $H^q(\operatorname{Hom}_N(P, A))$ grupları $Q$-modülüdür ve $G$-modüllerinden $Q$-modüllerine bir delta funktörü oluştururlar. $q > 0$ için injektif modüller üzerinde $0$'dırlar ve $q = 0$ için, etkisiyle birlikte, $A^N$'dirler. @thm:drvf-universal gereğince bu delta funktörü evrenseldir, dolayısıyla $Q$'nun aynı etkisiyle @thm:grss-lhs içindekine izomorftur.

Geriye etkiyi $N$-kozincirleri üzerinde yazmak kalır. Homojen biçimde $\operatorname{Hom}_N(P_q, A)$'nın bir elemanı, $G^{q+1}$ üzerinde $h(nx_0, \dots, nx_q) = n\,h(x_0, \dots, x_q)$ olan bir $h$ fonksiyonudur. $N^{q+1}$'e kısıtlama $N$'nin kozincirlerini verir. $\rho(x_0, \dots, x_q) = (x_0g, \dots, x_qg)$ sağdan çarpması $G$ ile değişmelidir ve $\mathbb{Z}$'nin birim dönüşümünü kaldırır. Demek ki @thm:resl-comparison gereğince $h\rho$ ve $h$ kohomologdur. Ama $(gh\rho)(x_0, \dots, x_q) = g\,h(g^{-1}x_0g, \dots, g^{-1}x_qg)$'dir. Bu, @eq:grss-action formülünün homojen biçimidir.
:::

Örneğin $N$, $A$ üzerinde birim dönüşüm olarak etki etsin. O zaman $Q$, $H^1(N, A) = \operatorname{Hom}(N, A)$ üzerinde $(g\varphi)(n) = g\varphi(g^{-1}ng)$ ile etki eder. $N$ ayrıca $G$'de merkezîyse $(g\varphi)(n) = g\varphi(n)$'dir.

## Şişirme ve kısıtlama

$f$, $Q$'nun $A^N$'de değerli bir kozinciri olsun. Onu $G \to Q$ ile bileştirir ve $G$'nin $A$'da değerli bir kozincirini elde ederiz. Bu, $\operatorname{inf}\colon H^n(Q, A^N) \to H^n(G, A)$ *şişirme*sini tanımlar.

::: corollary cor:grss-inflation-restriction (Şişirme-kısıtlama dizisi) {lean="none: Mathlib has only the first three terms, in degree one"}
$n \geq 1$ olsun ve $0 < q < n$ için $H^q(N, A) = 0$ olsun. O zaman şu dizi tamdır:
$$ 0 \to H^n(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^n(G, A) \xrightarrow{\ \operatorname{res}\ } H^n(N, A)^Q \xrightarrow{\ d_{n+1}\ } H^{n+1}(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^{n+1}(G, A) $$ {#eq:grss-inflation-restriction}
Özel olarak bu, $n = 1$ için $A$ üzerinde bir koşul olmadan geçerlidir.
:::

::: proof
$0$ ve $n$ satırları arasında bütün konumlar $0$'dır. Demek ki $(0, n)$ konumuna değen ilk diferansiyel $d_{n+1}\colon E_2^{0,n} \to E_2^{n+1,0}$'dır. $n$ toplam derecesinde yalnızca $(n, 0)$ ve $(0, n)$ konumları kalır. $(n, 0)$'a sıfırdan farklı hiçbir diferansiyel varmaz ve $(n + 1, 0)$'a yalnızca $d_{n+1}$ varır. Demek ki kenar morfizmalarıyla kurulan dizi, @thm:spsq-five-term teoreminin ispatındaki gibi, tamdır.

*Kenarlar.* @prop:grss-edges gereğince ikinci dönüşüm, $I^G$'nin bir koçevriminin sınıfını onun $H^n(I^N)$'deki sınıfına gönderir ve bu, kısıtlamadır. Birinci dönüşüm için $B$, bir $G$-modülü olarak görülen bir $Q$-modülü olsun. $Q$-modüllerinin bir $B \to J$ injektif çözülümü ile $G$-modüllerinin bir $B \to I$ injektif çözülümü için, $B$ üzerinde bir $\varphi\colon J \to I$ $G$-modül kompleksleri morfizması vardır. @prop:grss-edges gereğince kenar morfizması $H^n(Q, B) = H^n(J^Q) \to H^n(I^G) = H^n(G, B)$'dir. Bağlantı morfizmalarıyla değişmelidir ve $0$ derecesinde birim dönüşümdür. Aynısı şişirme için doğrudur. $H^\ast(Q, -)$ delta funktörü evrenseldir, dolayısıyla ikisi eşittir. $B = A^N$ için $H^n(G, A^N) \to H^n(G, A)$ ile bileştirir ve doğallığı kullanırız.
:::

Buna **şişirme-kısıtlama dizisi** (inflation-restriction sequence) denir (@fig:grss-inflation). $1$ derecesinde teorem gerektirmez: $G$ üzerinde, $N$ üzerinde $0$ olan çaprazlanmış bir homomorfizma $Q$ üzerinde bir fonksiyondur. Sol kenardan alt kenara giden $d_{n+1}$ dönüşümünün her birinci bölge spektral dizisinde bir adı vardır. $d_{n+1}\colon E_{n+1}^{0,n} \to E_{n+1}^{n+1,0}$ diferansiyeline **transgresyon** (transgression) denir. Kaynağı $E_2^{0,n}$'nin bir alt nesnesi, hedefi $E_2^{n+1,0}$'ın bir bölüm nesnesidir.

::: figure fig:grss-inflation {fig=a10-grss-inflation width=0.95}
$n = 2$ ve $H^1(N, A) = 0$ için kenarlar olarak şişirme ve kısıtlama. $q = 1$ satırı boştur, dolayısıyla $(0, 2)$'den çıkan ilk diferansiyel $d_3$'tür. Bu, transgresyondur.
:::

::: check chk:grss-lhs
1. Her $q > 0$ için $H^q(N, A) = 0$ olsun. $H^n(G, A)$ nedir?
2. $N$ bir serbest grup olsun. Hangi satırlar sıfırdan farklı olabilir?
3. $G = N \times Q$ olsun ve $A$ aşikâr bir $G$-modülü olsun. $\operatorname{res}\colon H^n(G, A) \to H^n(N, A)$'nın örten olduğunu gösterin. Transgresyonlar için ne sonuç çıkar?
:::
