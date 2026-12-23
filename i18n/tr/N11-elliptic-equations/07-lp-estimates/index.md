---
title: "Calderón-Zygmund kestirimleri ve Lᵖ teorisi"
source: content/N11-elliptic-equations/07-lp-estimates/index.md
source_hash: "5fe896f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D^2 u$'nun ne kadarı $\Delta u$'da görünür? Laplasyen ikinci türevlerin $n$ tanesini toplar ve karışık olanlar hakkında hiçbir şey söylemez. Yine de test fonksiyonları için $|D^2 u|^2$'nin integrali $(\Delta u)^2$'nin integraline eşittir. Toplam, karesel ortalama anlamında, bütün parçalarını bilir.

Bu bölüm aynı soruyu $p$'inci kuvvet için sorar. Cevap $1 < p < \infty$ için evet, iki uçta hayırdır. Bu, Calderón ve Zygmund'un 1952'den bir teoremidir ve yeni bir alan açmıştır. İspat yeni bir araç gerektirir: bir fonksiyonu sınırlı bir parçaya ve az sayıda küp üzerinde büyük olan bir parçaya kesmenin bir yolu.

::: figure fig:ecz-opening {fig=n11-ecz-opening width=0.95}
$|x|, |y| \le 1$ karesi üzerinde $u = xy \log r$ fonksiyonu. (a) Değerleri $-2$ ile $2$ arasında olan $\Delta u = \frac{4xy}{r^2}$. (b) $0$'da $-\infty$'a giden $\partial_{12} u$. Düzey eğrileri iki resimde de aynı değerlerdedir.
:::

Laplace operatörü için olan eşitsizlikle, Bölüm 6'nın dondurulmuş katsayılar yöntemi sürekli katsayılı operatörler için kestirimler verir. Bunlar $L^p$'deki sağ taraflar için geçerlidir ve sağ tarafların sınırlı olması gerekmez. Ayrıca $L^p$'de iki zayıf türevi olan ve denklemi hemen her yerde sağlanan çözümler de verirler.

Son parça daha aşağıya iner. Katsayılar yalnızca sınırlı ve ölçülebilirse ikinci türevlere ulaşılamaz. Ama bir zayıf çözümün gradyanı, tanımının söylediğinden biraz daha iyidir: bir $p > 2$ için $L^p$'dedir. Kazanç küçüktür ve teorinin en yararlı olgularından biridir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonu bir $t$ yüksekliğinde durma küpleriyle kesmek ve iki parçayı kullanmak;
- $D^2 u$'nun $L^p$'de $\Delta u$ ile sınırlanmasını ispatlamak ve bunun $p = 1$ ve $p = \infty$ için bozulduğunu göstermek;
- sürekli katsayılı operatörler için $W^{2,p}$'deki kestirimleri ifade etmek ve sabitlerin neye bağlı olduğunu söylemek;
- $f \in L^p(U)$ için $W^{2,p}(U)$'da $-\Delta u = f$'yi çözmek;
- bir üssü yükseltmek için bir ters Hölder eşitsizliği kullanmak;
- ikinci türevleri hızlı Fourier dönüşümüyle hesaplamak.

## Ön koşullar

Bölüm 1'den: $W^{k,p}(U)$ uzayları (@def:esb-sobolev-space), yoğunluk (@prop:esb-local-approximation) ve izler (@thm:esb-trace-kernel). Bölüm 2'den: kompaktlık (@thm:esm-rellich-kondrachov), gradyanın interpolasyonu (@lem:esm-interpolation) ve Sobolev-Poincaré eşitsizliği (@cor:esm-sobolev-poincare). Bölüm 4'ten: Caccioppoli eşitsizliği (@prop:edq-caccioppoli) ve pürüzsüz Dirichlet problemi (@cor:edq-classical). Bölüm 6'dan: dondurulmuş katsayılar ve @lem:esc-absorb. N6'dan: maksimal fonksiyon için [[weak-type-inequality|zayıf sınır]] (@thm:ldiff-maximal-inequality), Vitali lemması (@thm:ldiff-vitali-lemma) ve katmanlı pasta formülü (@prop:fub-layer-cake). N7'den: $L^p$'nin duali (@thm:refl-lp-dual). N8'den: Plancherel teoremi (@thm:plch-plancherel). N9'dan: Newton potansiyeli (@thm:pgn-newtonian).

Bu bölümde $n \ge 2$'dir. $n = 1$ için yalnız bir ikinci türev vardır ve ispatlanacak bir şey yoktur. Ama küpler üzerine lemmalar, küplerin aralık olduğu $n = 1$ için de geçerlidir ve bazı örnekler onları doğru üzerinde kullanır. $L^p(\mathbb{R}^n)$'deki norm için $\lVert f \rVert_p$, eşlenik üs için $p' = \frac{p}{p-1}$ ve $|D^2 u| = \big( \sum_{i,j} (\partial_{ij} u)^2 \big)^{1/2}$'nin normu için $\lVert D^2 u \rVert_p$ yazarız. $C$ harfi, satırdan satıra değişebilen sabitleri gösterir.
