---
title: "Bölgeler üzerinde gömmeler"
source: content/N11-elliptic-equations/02-sobolev-embeddings/04-esm-domains.md
source_hash: "12ecf106"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $U$ bölgesi üzerinde $\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^p}$ eşitsizliği yanlıştır, çünkü $u = 1$'in gradyanı $0$'dır. Sağ tarafta $W^{1,p}(U)$'nun tam normuyla, her $u \in W^{1,p}(U)$, $\mathbb{R}^n$'ye genişletilebiliyorsa, doğrudur. Bir Lipschitz bölgesi için bu, @thm:esb-extension teoremidir. $W_0^{1,p}(U)$ için sınır üzerinde hiçbir koşul gerekmez: $0$ ile genişletin.

## Gömme teoremi

Her türev, $\frac1q$ ölçeğinde $\frac1n$ değerindedir. Demek ki $L^p$'deki $k$ türev, bu pozitif olduğu sürece, $\frac1q = \frac1p - \frac kn$'ye götürmelidir. Negatif olduğunda süreklilik ve artakalan türevler bekleriz.

::: theorem thm:esm-embedding (Gömme teoremi)
$k \ge 1$ bir tam sayı, $1 \le p < \infty$ ve $U \subset \mathbb{R}^n$ bir Lipschitz bölgesi olsun.

1. $kp < n$ ise $1 \le q \le \frac{np}{n - kp}$ için $W^{k,p}(U) \subset L^q(U)$'dur.
2. $kp = n$ ise $1 \le q < \infty$ için $W^{k,p}(U) \subset L^q(U)$'dur.
3. $kp > n$ ise $m \ge 0$, $m < k - \frac np$ olan en büyük tam sayı olsun. O zaman, $\frac np$ bir tam sayı değilse $\gamma = k - \frac np - m$ ile, $\frac np$ bir tam sayıysa her $\gamma \in (0, 1)$ ile, $W^{k,p}(U) \subset C^{m,\gamma}(\bar U)$'dur.

Her durumda $u$'nun daha büyük uzaydaki normu en çok $C \lVert u \rVert_{W^{k,p}(U)}$'dur; burada $C$ yalnızca $U$, $k$, $p$'ye ve $q$'ya ya da $\gamma$'ya bağlıdır. $W_0^{k,p}(U)$ için aynısı her sınırlı $U$ açık kümesi üzerinde doğrudur.
:::

::: proof
Plan: $k = 1$ için genişletin ve $\mathbb{R}^n$ için olan teoremleri kullanın. $k > 1$ için $k = 1$ durumunu $u$'nun türevleri için kullanın ve her seferinde bir mertebe aşağı inin. Aşağıda “sınırlı” şu anlama gelir: $C \lVert u \rVert_{W^{k,p}(U)}$ ile sınırlı. $|U| < \infty$ olduğundan, $L^q(U)$'daki bir fonksiyon bütün $s < q$ için, normu için bir sınırla birlikte, $L^s(U)$'dadır.

*$k = 1$ durumu.* $p < n$ için @thm:esm-sobolev, $Eu$'yu $L^{p^*}(\mathbb{R}^n)$'de, dolayısıyla $u$'yu $L^{p^*}(U)$'da sınırlar. $p > n$ için @thm:esm-morrey, $\gamma = 1 - \frac np$ ile $Eu$'yu $C^{0,\gamma}$'da sınırlar. Burada $m = 0$'dır. $p = n \ge 2$ ve $q < \infty$ için $s < n$'yi $n$'ye, $s^* = \frac{ns}{n-s} \ge q$ olacak denli yakın seçin. O zaman $u \in W^{1,n}(U) \subset W^{1,s}(U) \subset L^{s^*}(U) \subset L^q(U)$'dur. $p = n = 1$ için, $W^{1,1}(\mathbb{R})$'de limitlere geçen @eq:esm-lines sınırı, $\sup |Eu| \le \frac12 \lVert (Eu)' \rVert_{L^1}$ olduğunu gösterir.

*Bir adım aşağı.* $k \ge 2$, $p < n$ ve $u \in W^{k,p}(U)$ olsun. $|\alpha| \le k - 1$ için $\partial^\alpha u$ fonksiyonu $W^{1,p}(U)$'dadır, dolayısıyla $L^{p^*}(U)$'dadır. Buradan şu çıkar:
$$ W^{k,p}(U) \subset W^{k-1,p^*}(U) , \qquad \frac{1}{p^*} = \frac1p - \frac1n , $$ {#eq:esm-step}
norm için bir sınırla birlikte. $l$ adımdan sonra üs, $\frac{1}{q_l} = \frac1p - \frac ln$ olan $q_l$'dir ve $l \le k - 1$ ve $lp < n$ ise $l$ adıma izin vardır.

*Madde 1.* Burada $k - 1$ adım, $\frac1q = \frac1p - \frac{k-1}{n} > \frac1n$ olan $W^{1,q}(U)$'ya götürür. $k = 1$ durumu, tersi $\frac1p - \frac kn$ olan üssü verir.

*Madde 2.* $kp = n$ ve $k \ge 2$ ise $k - 1$ adım $W^{1,n}(U)$'ya götürür; bu, yukarıdaki $p = n$ durumudur.

*Madde 3, $\frac np$ bir tam sayı değil.* $l$, $\frac np$'nin altındaki en büyük tam sayı olsun. O zaman $l \le k - 1$ ve $lp < n$'dir. $l$ adımdan sonra $\frac1q = \frac1p - \frac ln < \frac1n$ ile $u \in W^{k-l,q}(U)$'dur, dolayısıyla $q > n$'dir. Burada $m = k - 1 - l$'dir. $|\alpha| \le m$ için $\partial^\alpha u$ türevi $W^{1,q}(U)$'dadır. $k = 1$ durumu gereğince, $\gamma = 1 - \frac nq = 1 - \frac np + l = k - \frac np - m$ ile $C^{0,\gamma}(\bar U)$'dadır.

*Madde 3, $\frac np$ bir tam sayı.* Şimdi $l = \frac np - 1$ adım $W^{k-l,n}(U)$'ya götürür ve $k - l \ge 2$'dir. $p = n$ durumu gereğince $|\alpha| \le k - l - 1$ olan bütün $\partial^\alpha u$'lar bütün $s < \infty$ için $L^s(U)$'dadır. Demek ki $u \in W^{k-l-1,s}(U)$'dur. Burada $m = k - 1 - \frac np = k - l - 2$'dir. $|\alpha| \le m$ ve $s > n$ için $\gamma = 1 - \frac ns$ ile $\partial^\alpha u \in C^{0,\gamma}(\bar U)$ elde ederiz ve $s$ istediğimiz kadar büyüktür.

*Sürekli olan zayıf türevler.* 3\. maddede $|\alpha| \le m$ olan $\partial^\alpha u$ zayıf türevleri süreklidir. Her $V \Subset U$ üzerinde $u * \rho_\varepsilon$ yumuşatılmış fonksiyonlarının türevleri $(\partial^\alpha u) * \rho_\varepsilon$'dur (@lem:esb-mollify) ve bunlar $V$ üzerinde düzgün yakınsar. Demek ki $u \in C^m(U)$'dur ve klasik türevleri $\partial^\alpha u$'lardır.

*Sıfır sınır değerleri.* $U$ herhangi bir sınırlı açık küme, $B$, $\bar U$'yu içeren bir yuvar ve $u \in W_0^{k,p}(U)$ olsun. $U$ üzerindeki test fonksiyonları, aynı normla, $B$ üzerinde test fonksiyonlarıdır. Demek ki $u$, $0$ ile genişletildiğinde, aynı normla $W^{k,p}(B)$'dedir. Yuvar bir Lipschitz bölgesidir ve $B$ için iddialar $U$ için olanları verir.
:::

| Durum | $k = 1$ için uzay | $\mathbb{R}^3$'te | Olabilecek en iyisi mi? |
| --- | --- | --- | --- |
| $kp < n$ | $L^{p^*}$ | $H^1 \subset L^6$, $W^{2,1} \subset L^3$ | evet, @ex:esm-power-sharp gereğince |
| $kp = n$ | bütün $q < \infty$ için $L^q$ | $W^{1,3} \subset L^q$, $W^{3,1} \subset L^q$ | hayır, bkz. @sec:esm-limit |
| $kp > n$ | $C^{0, 1 - n/p}$ | $H^2 \subset C^{0,1/2}$, $H^3 \subset C^{1,1/2}$ | evet, @ex:esm-morrey-sharp gereğince |

Orta satırda $p = 1$, $k = n$ durumu özeldir. $\mathbb{R}^n$ üzerindeki bir $u$ test fonksiyonu $x$'te, $\partial_1 \cdots \partial_n u$'nun, bütün $i$'ler için $y_i < x_i$ olan $y$ noktaları üzerinden integralidir. Demek ki $W^{n,1}(\mathbb{R}^n)$'deki fonksiyonlar sınırlıdır.

Teoremin tamamı tek bir resme sığar. Her $W^{k,p}$ uzayı, @fig:esm-map içinde olduğu gibi, koordinatları $\frac1p$ ve $k$ olan bir noktadır. Bir @eq:esm-step adımı noktayı, $k = \frac np$ doğrusuna paralel olarak, $1$ aşağı ve $\frac1n$ sola taşır. $k - \frac np$ sayısı aynı kalır. Bu sayı, $u(rx)$'in $k$ mertebeli türevlerinin normunda $r$'nin üssüdür.

::: figure fig:esm-map {fig=n11-esm-map width=0.75}
$\mathbb{R}^3$ üzerindeki $W^{k,p}$ uzayları, $(\frac1p, k)$ noktaları olarak. $k = \frac3p$ doğrusu üzerinde sınır durumları vardır. Onun altında $L^q$'ya gömmeler, üstünde sürekli fonksiyonların uzaylarına olanlar vardır. Oklar bir türev eksilten adımlardır: $H^1 \to L^6$ ve $H^3 \to W^{2,6}$.
:::

::: example ex:esm-h2-space (Uzayda iki türev)
$n = 3$, $k = 2$ ve $p = 2$ olsun. O zaman $\frac np = \frac32$ bir tam sayı değildir, $m = 0$ ve $\gamma = 2 - \frac32 = \frac12$'dir. Demek ki $H^2(U)$'daki fonksiyonlar $\frac12$ üssüyle Hölder süreklidir. $2^* = 6 > 3$ olduğundan ispat $W^{1,6}$ üzerinden gider. $|x|^b$ fonksiyonu $b > \frac12$ için $H^2(B_1)$'dedir, dolayısıyla $\frac12$ iyileştirilemez. Fourier dönüşümü bunun bir parçasını $\mathbb{R}^n$ üzerinde verir: @thm:tdis-sobolev-embedding gereğince $H^k(\mathbb{R}^n)$'deki fonksiyonlar $k > \frac n2 + m$ için $C^m$ sınıfındandır. Ama bir bölge üzerinde ya da $p \ne 2$ için işlemez.
:::

::: pitfall pit:esm-domain (Sınır önemlidir)
Bir sivri nokta için teorem yanlıştır. $\{0 < x < 1, \ 0 < y < x^5\}$ üzerinde @ex:esb-cusp örneğinin $x^{-3/2}$ fonksiyonu, $p = n = 2$ olduğu hâlde, $H^1$'dedir, ama $L^4$'te değildir. $W_0^{k,p}(U)$ için biçim önemli değildir, ama “sınırlı” sözcüğü önemlidir. Sınırsız bir $U$ üzerinde $q < p$ üsleri yitirilebilir.
:::

::: check chk:esm-domains
$U \subset \mathbb{R}^4$ bir Lipschitz bölgesi olsun. $H^1(U)$ hangi $L^q(U)$'ların, $H^2(U)$ hangilerinin içindedir ve teorem $H^3(U)$ hakkında ne söyler?
:::
