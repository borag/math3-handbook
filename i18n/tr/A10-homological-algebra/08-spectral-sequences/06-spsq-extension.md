---
title: "Genişleme problemi"
source: content/A10-homological-algebra/08-spectral-sequences/06-spsq-extension.md
source_hash: "425cb24a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sayfa ve iki grup

Bir limit sayfası $H^n$'nin katmanlarını verir. Katmanların nasıl bir araya getirildiğini söylemez. $H^n$'yi katmanlarından bulmaya **genişleme problemi** (extension problem) denir.

::: example ex:spsq-extension (Bir sayfa ve iki grup)
$A$, $F^1A$ alt grubu olan değişmeli bir grup olsun ve $C$, $1$ derecesinde $A$, öteki bütün derecelerde $0$ olan kompleks olsun. $F^0C = C$ koyun, $F^1C$, $1$ derecesinde $F^1A$ olan kompleks olsun ve $F^2C = 0$ olsun. O zaman $E_1^{0,1} = A/F^1A$ ve $E_1^{1,0} = F^1A$'dır ve bütün diferansiyeller $0$'dır. Limit $H^1 = A$'dır.

$F^1A = \{0, 2\}$ ile $A = \mathbb{Z}/4$ için ve $F^1A = 0 \oplus \mathbb{Z}/2$ ile $A = \mathbb{Z}/2 \oplus \mathbb{Z}/2$ için sayfalar aynıdır. Hepsinde $(0, 1)$'de ve $(1, 0)$'da $\mathbb{Z}/2$ vardır ve diferansiyeller $0$'dır. @fig:spsq-extension içinde görüldüğü gibi limitler farklıdır.
:::

::: figure fig:spsq-extension {fig=a10-spsq-extension width=0.95}
Bir limit sayfası ve iki grup. İki grupta da içi dolu noktalar $F^1$ alt grubunu oluşturur. Renkli oklar, $0$'a ulaşmak için $F^1$'in dışındaki bir elemanın kaç kez toplanması gerektiğini gösterir: $\mathbb{Z}/4$'te dört kez, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'de iki kez.
:::

Bazen katmanlar yeter.

::: proposition prop:spsq-no-extension (Katmanlar ne zaman yeter) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E_2^{p,q} \Rightarrow H^{p+q}$, bir $R$ halkası üzerindeki modüllerin bir spektral dizisi olsun ve $n$'yi sabitleyin.

1. Bir $E_\infty^{p,n-p}$ katmanı sıfırdan farklı ve ötekilerin hepsi $0$ ise $H^n$ ona izomorftur.
2. Katmanlar sonlu ise $\lvert H^n \rvert$ onların mertebelerinin çarpımıdır.
3. Bütün katmanlar projektif modüllerse ya da sonlu olup mertebeleri ikişer ikişer aralarında asalsa $H^n$ onların direkt toplamına izomorftur.
:::

::: proof
1\. maddede filtrasyonun, $0$'dan $H^n$'ye tek bir adımı vardır. 2\. madde, her adıma uygulanan $\lvert F^pH^n \rvert = \lvert F^{p+1}H^n \rvert \cdot \lvert E_\infty^{p,n-p} \rvert$ eşitliğidir. 3\. madde için $0 \to F^{p+1}H^n \to F^pH^n \to E_\infty^{p,n-p} \to 0$'a bakın. Bölüm nesnesi projektif ise dizi parçalanır. Şimdi alt grubun $u$ ve bölüm grubunun $v$ mertebesi, $1 = au + bv$ olmak üzere aralarında asal olsun. $F^pH^n$ üzerinde $bv$ ile çarpma $R$-doğrusaldır. $v$, bölüm grubunu sıfırladığından bu çarpma $F^{p+1}H^n$'nin içine götürür. $bv = 1 - au$ olduğundan $F^{p+1}H^n$ üzerinde birim dönüşümdür. Demek ki dizi parçalanır. Büyük $p$'den aşağıya doğru tümevarımla $F^pH^n$, katmanlarının direkt toplamıdır.
:::

Demek ki bir cisim üzerinde limit sayfasının boyutları $H^n$'yi izomorfizma farkıyla belirler. Bu yolla, daha fazla yapı bir durumu sonuca bağlayabilir. @ex:spsq-extension örneğindeki gruplar $\mathbb{Z}/2$ üzerinde modüllerse $\mathbb{Z}/4$ olanaklı değildir.

## Çarpımlar

Birçok limit, kup çarpımıyla bir grubun kohomolojisi gibi, bir halkadır. Dereceli bir $H$ halkasında $F^pH^m \cdot F^{p'}H^n \subseteq F^{p+p'}H^{m+n}$ ise $H$'nin bir *çarpımsal filtrasyon*u vardır. O zaman $H$'nin çarpımı, katmanlarının bir çarpımını indükler.

::: definition def:spsq-multiplicative (Çarpımları olan spektral dizi) {lean="none: Mathlib has no spectral sequences with products"}
Bir **çarpımsal spektral dizi** (multiplicative spectral sequence), değişmeli bir halka üzerindeki modüllerin, her sayfada birleşmeli çift doğrusal
$$ E_r^{p,q} \times E_r^{p',q'} \to E_r^{p+p',\,q+q'} $$
çarpımları olan bir spektral dizisidir; burada
$$ d_r(xy) = d_r(x)\,y + (-1)^{p+q}\,x\,d_r(y) \quad \text{şunun için: } x \in E_r^{p,q} , $$ {#eq:spsq-leibniz}
sağlanır ve $E_{r+1}$ üzerindeki çarpım, $E_r$ üzerindeki çarpımın indüklediğidir. @eq:spsq-convergence izomorfizmaları katmanların çarpımlarını koruyorsa dizi, çarpımsal bir filtrasyonu olan dereceli bir $H$ halkasına *yakınsar*.
:::

@eq:spsq-leibniz gereğince iki koçevrimin çarpımı bir koçevrimdir ve bir koçevrim ile bir kosınırın çarpımı bir kosınırdır. Demek ki $E_{r+1}$'e bir çarpım miras kalır. $E_r$ halkasının üreteçlerinden bir küme için kural, $d_r$'yi bütün $E_r$ üzerinde verir.

::: example ex:spsq-leibniz (Bir değer ve bütün diferansiyeller)
$K$, karakteristiği $0$ olan bir cisim olsun. Bir birinci bölge çarpımsal spektral dizisinde
$$ E_2 = K[u] \otimes_K (K \oplus Kz) , \qquad z^2 = 0 , \quad uz = zu , $$
vardır; $u$, $(0, 2)$ konumunda, $z$ ise $(3, 0)$'dadır. Limiti $0$ derecesinde $K$'dir. Sayfanın tabanı $(0, 2m)$'deki $u^m$ ve $(3, 2m)$'deki $u^mz$'dir. Yalnızca iki sütun sıfırdan farklıdır ve aralarındaki uzaklık $3$'tür. Demek ki yalnızca $d_3$ sıfırdan farklı olabilir ve bir $c \in K$ için $d_3u = cz$'dir.

$(3, 0)$ konumu $0$ olmak zorundadır, dolayısıyla $c \neq 0$'dır. $z$'nin yerine $cz$ koyarız ve $d_3u = z$ elde ederiz. $u$'nun toplam derecesi çift sayıdır, dolayısıyla @eq:spsq-leibniz tümevarımla şunu verir:
$$ d_3(u^m) = m\,u^{m-1}z , \qquad d_3(u^mz) = m\,u^{m-1}z^2 = 0 . $$ {#eq:spsq-power-rule}
Karakteristik $0$'da bu, her $m \geq 1$ için $Ku^m$'den $Ku^{m-1}z$'ye bir izomorfizmadır. Demek ki $E_4$, limitle uyumlu olarak, $(0, 0)$'da $K$'dir. Diferansiyelin tek bir değeri ötekilerin hepsini belirler.

$\ell > 0$ karakteristiğinde, $d_3u = z$ olan aynı sayfada $d_3(u^\ell) = 0$'dır ve $m \geq 1$ için $u^{\ell m}$ ve $u^{\ell m - 1}z$ sınıfları hayatta kalır. Demek ki limiti daha büyüktür.
:::

@eq:spsq-power-rule kuralı, Bölüm 1'in ilk kompleksindeki gibi, bir kuvvetin türevidir. Bu sayfa filtrelenmiş bir komplekstir. $du = z$ olan $K[u] \oplus K[u]z$ halkasını alın ve $F^p$, $p$ ve daha yüksek sütunların elemanlarından oluşsun.

Limit sayfasının çarpımı, limitin çarpımının tamamı değildir. $H$'deki bir $xy$ çarpımı filtrasyonun beklenenden daha küçük bir adımındaysa katmandaki görüntüsü $0$'dır.

::: example ex:spsq-two-rings (Bir sayfa ve iki halka)
$t$, $2$ derecesinde olmak üzere $H = K[t]/(t^4)$ olsun ve $F^0H = H$, $F^1H = F^2H = (t^2)$ ve $F^3H = 0$ koyun. $t^4 = 0$ olduğundan bu filtrasyon çarpımsaldır. Katmanların tabanı $(0, 0)$, $(0, 2)$, $(2, 2)$, $(2, 4)$ konumlarındaki $1$, $t$, $t^2$, $t^3$'tür. $t$'nin sınıfının karesi $(0, 4)$'teki katmandadır ve bu $0$'dır.

$x$, $2$ derecesinde ve $y$, $4$ derecesinde olmak üzere $H' = K[x, y]/(x^2, y^2)$ olsun. $F^1H' = F^2H' = (y)$ ve $F^3H' = 0$ koyun. Katmanların tabanı aynı konumlardaki $1$, $x$, $y$, $xy$'dir. İki durumda da limit sayfası $K[x, y]/(x^2, y^2)$ halkasıdır. Ama $H'$'nün $2$ dereceli her elemanının karesi $0$'dır, $H$'de ise $t^2 \neq 0$'dır.
:::

Demek ki limit sayfasındaki bir $x^2 = 0$ bağıntısı yalnızca $x^2$'nin filtrasyonun sonraki bir adımında olduğunu söyler. Sayfanın gizlediği çarpımlar başka bir yolla bulunmalıdır.

::: check chk:spsq-extension
1. Bir limit sayfasında $H^2$'nin köşegeninde $(0, 2)$'de $\mathbb{Z}/2$, $(1, 1)$'de $\mathbb{Z}/3$ ve $(2, 0)$'da $\mathbb{Z}$ vardır. Hangi $H^2$ grupları olanaklıdır?
2. Aynısını $(0, 2)$'de $\mathbb{Z}$, $(2, 0)$'da $\mathbb{Z}/2$ ve $(1, 1)$'de $0$ ile yapın.
3. Çarpımsal bir spektral dizide $x$'in toplam derecesi tek sayı olsun. $x$, $d_rx$ ile değişmeli ise $d_r(x^2)$'yi bulun.
:::
