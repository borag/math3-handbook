---
title: Yoğun çizgeler yüksek bağlantılı alt çizgeler içerir
source: content/D3-graph-theory/01-graph-connectivity/07-kcon-mader.md
source_hash: "aeaa9e7b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birbirinden ayrık iki $K_{100}$ kopyasında $\delta = 99$ ve $\kappa = 0$ olur, ama her kopya 99-bağlantılıdır. Mader, çok sayıda ayrıtın her zaman yüksek bağlantılı bir alt çizgeyi zorunlu kıldığını ispatladı [@mader1972].

$n$ köşeli ve $m$ ayrıtlı bir çizgenin [ortalama derecesi]{.idx}, el sıkışma lemmasına (@thm:handshake) göre $2m/n$'dir. Bir $H$ alt çizgesi için köşe ve ayrıt sayılarını $n_H$ ve $m_H$ ile yazarız.

::: theorem thm:kcon-mader (Mader teoremi) {lean="none: needs the vertex connectivity of subgraphs; the extremal proof is long"}
$k \ge 1$ olsun. Ortalama derecesi en az $4k$ olan her $G$ çizgesinin, $m_H/n_H > m/n - k$ koşulunu sağlayan $(k + 1)$-bağlantılı bir $H$ alt çizgesi vardır.
:::

Aşağıdaki ispat [@diestel2017, Kısım 1.4] içindeki ispattır. Uygun bir anlamda yoğun olan en küçük alt çizgeyi seçer. En çok $k$ köşeli bir ayırıcı küme onu iki parçaya ayırırdı ve bu parçalardan biri aynı anlamda yoğun olurdu.

::: proof
$\gamma = m/n \ge 2k$ olsun. $G$'nin bir $H$ alt çizgesine, şu koşulu sağladığında [zengin]{.idx} diyelim:
$$ n_H \ge 2k \quad \text{ve} \quad m_H > \gamma\,(n_H - k) . $$ {#eq:kcon-rich}
$G$ zengindir: derecesi en az $4k$ olan bir köşesi vardır, dolayısıyla $n \ge 4k + 1$ ve $m = \gamma n > \gamma(n - k)$ olur. Köşe sayısı olabildiğince az olan zengin bir $H$ alt çizgesi seçin.

Tam $2k$ köşeli hiçbir zengin alt çizge yoktur, çünkü o zaman $\gamma k \ge 2k^2$ değerinden fazla ayrıtı olurdu, oysa $K_{2k}$'nin $k(2k - 1) < 2k^2$ ayrıtı vardır. Demek ki $n_H \ge 2k + 1$ olur. $H$'nin bir $v$ köşesinin $H$ içindeki derecesi en çok $\gamma$ olsaydı, $H - v$ çizgesinin $n_H - 1 \ge 2k$ köşesi ve
$$ m_{H - v} \ge m_H - \gamma > \gamma(n_H - k) - \gamma = \gamma\bigl((n_H - 1) - k\bigr) $$
ayrıtı olurdu. Bu durumda $H - v$ daha az köşeyle zengin olurdu. Bu yüzden $H$'nin her köşesinin $H$ içindeki derecesi $\gamma$'dan büyüktür ve $n_H > \gamma$ olur.

$H$'nin $(k + 1)$-bağlantılı olmadığını varsayın. $n_H \ge 2k + 1 > k + 1$ olduğundan, $H - S$ bağlantılı olmayacak biçimde en çok $k$ köşeli bir $S$ kümesi vardır. $V_1$, $H - S$'nin bir bileşeninin köşe kümesi, $V_2$ de $H - S$'nin geri kalanı olsun. $H_1$, $V_1 \cup S$ ile üretilen alt çizge, $H_2$ ise $V_2 \cup S$ ile üretilen alt çizge olsun. $V_1$'i $V_2$'ye bağlayan ayrıt olmadığından, $H$'nin her ayrıtı $H_1$'de ya da $H_2$'dedir. $v \in V_1$ köşesinin bütün komşuları $H_1$ içindedir, bu yüzden $n_{H_1} \ge \deg_H(v) + 1 > \gamma \ge 2k$ olur ve aynı biçimde $n_{H_2} \ge 2k$ olur. Böylece $H_1$ ve $H_2$, @eq:kcon-rich içindeki ilk koşulu sağlar ve $H$'den daha az köşeleri vardır. $H$'nin seçimine göre bunlar zengin değildir: $m_{H_i} \le \gamma(n_{H_i} - k)$. $n_{H_1} + n_{H_2} = n_H + \lvert S \rvert \le n_H + k$ olduğu için şu elde edilir:
$$ m_H \le m_{H_1} + m_{H_2} \le \gamma\,(n_{H_1} + n_{H_2} - 2k) \le \gamma\,(n_H - k) , $$
Bu, $H$'nin zenginliğiyle çelişir. Demek ki $H$, $(k + 1)$-bağlantılıdır.

Son olarak, $n_H > \gamma$ olduğundan $m_H > \gamma(n_H - k)$ eşitsizliği $m_H/n_H > \gamma - \gamma k/n_H > \gamma - k$ sonucunu verir.
:::

4 sabiti en iyi sabit değildir, ama sınır $k$'ye göre doğrusal artmak zorundadır. $K_{k, N}$ çizgesinin ortalama derecesi $2k$'ye yakındır ve $(k + 1)$-bağlantılı bir alt çizgesi yoktur, çünkü büyük parçasındaki bir köşenin derecesi $k$'dir. @exr:kcon-edge-mader, ayrıt bağlantılılığı için benzer sonucu ispatlar.

::: check chk:kcon-mader
1. İspat, $k = 2$ için $K_9$ içinde hangi alt çizgeyi bulur ve bu alt çizge 3-bağlantılı mıdır?
2. İspat, @eq:kcon-rich içindeki $n_H \ge 2k$ koşulunu nerede kullanır? Bu koşul olmasaydı $K_1$ için ne ters giderdi?
:::
