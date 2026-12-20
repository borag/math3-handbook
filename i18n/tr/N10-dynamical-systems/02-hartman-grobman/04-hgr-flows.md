---
title: Hiperbolik denge noktası yakınındaki akışlar
source: content/N10-dynamical-systems/02-hartman-grobman/04-hgr-flows.md
source_hash: "81cfd333"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Akışlar için Hartman-Grobman teoremi, @thm:lzn-hartman-grobman olarak ispatsız verilmişti. Dönüşümler için olan teorem onu birim zaman dönüşümü üzerinden ispatlar. Fikir şudur: birim zaman dönüşümü için bir eşleniklik tektir ve bir akış bir eşlenikliği bir başkasına taşır, bu yüzden akış onu sabit bırakmak zorundadır.

::: theorem thm:hgr-flows (Akışlar için Hartman-Grobman teoremi)
$\mathbf{p}$, $\mathbf{f}$ fonksiyonu $C^1$ sınıfından olmak üzere $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin hiperbolik bir denge noktası olsun, $B = D\mathbf{f}(\mathbf{p})$ olsun ve $\varphi_t$ akış olsun. $\mathbf{p}$'nin açık bir $U$ komşuluğu, $\mathbf{0}$'ın açık bir $V$ komşuluğu ve $h(\mathbf{p}) = \mathbf{0}$ olan, ayrıca $0$ ile $t$ arasındaki her $s$ için $\varphi_s(\mathbf{x}) \in U$ olduğunda $h(\varphi_t(\mathbf{x})) = e^{tB} h(\mathbf{x})$ koşulunu sağlayan bir $h \colon U \to V$ homeomorfizması vardır.
:::

::: proof
$\mathbf{p}$'yi $\mathbf{0}$'a taşıyın ve $\mathbf{f}(\mathbf{x}) = B\mathbf{x} + F(\mathbf{x})$ yazın. $\tilde F$, aşağıda sabitleyeceğimiz $\delta$ Lipschitz sabitiyle @prop:hgr-cutoff içindeki kesilmiş fonksiyon olsun ve $\varphi_t$ artık $\mathbf{x}' = B\mathbf{x} + \tilde F(\mathbf{x})$ sisteminin akışı olsun. Sağ taraf doğrusal büyüdüğü için akış her $t$ için tanımlıdır.

*Birim zaman dönüşümü, $e^B$'nin küçük bir pertürbasyonudur.* Sabitlerin değişimi çözümü şöyle yazar:
$$ \varphi_t(\mathbf{x}) = e^{tB} \mathbf{x} + \int_0^t e^{(t - \sigma) B} \tilde F(\varphi_\sigma(\mathbf{x})) \, d\sigma . $$ {#eq:hgr-voc}
Böylece $\varphi_1 = e^B + R$ olur; burada $R$, $t = 1$ için integraldir. $\beta = \lVert B \rVert$ olsun. $\tilde F$ üzerindeki sınır $\lVert R \rVert_\infty \le e^{\beta} \lVert \tilde F \rVert_\infty$ verir. Grönwall eşitsizliği (@thm:dep-gronwall), $\varphi_\sigma$'nın Lipschitz sabitinin $e^{\sigma(\beta + \delta)}$ olduğunu gösterir, bu yüzden $R$'nin Lipschitz sabiti $\delta e^{2\beta + \delta}$ olur. $\delta$ küçük olduğunda bu sabit istediğimiz kadar küçüktür.

*$e^B$ hiperboliktir.* @prop:hgr-time-one gereğince $e^{\mu}$ özdeğerleri için $|e^\mu| = e^{\operatorname{Re} \mu} \ne 1$ olur.

*Eşleniklik.* $\delta$'yı, @lem:hgr-unique $e^B$'ye ve $(R, 0)$ ikilisine uygulanabilecek kadar küçük seçin. Bu lemma, $u$ sınırlı ve sürekli olmak üzere $h \circ \varphi_1 = e^B \circ h$ koşulunu sağlayan tek bir $h = I + u$ verir. @thm:hgr-hartman-grobman ispatı, $h$'nin $h(\mathbf{0}) = \mathbf{0}$ olan bir homeomorfizma olduğunu gösterir.

*Akış eşlenikliği sabit bırakır.* Sabit bir gerçek $s$ için $h_s = e^{-sB} \circ h \circ \varphi_s$ olsun. Bir akışın dönüşümleri birbiriyle değişmelidir ve $e^{-sB}$ ile $e^B$ değişmelidir, bu yüzden şu eşitlik geçerlidir:
$$ h_s \circ \varphi_1 = e^{-sB} \circ h \circ \varphi_1 \circ \varphi_s = e^{-sB} e^{B} \circ h \circ \varphi_s = e^B \circ h_s . $$
Ayrıca $h_s - I$ sınırlı ve süreklidir, çünkü @eq:hgr-voc gereğince
$$ h_s(\mathbf{x}) - \mathbf{x} = e^{-sB} \big( \varphi_s(\mathbf{x}) - e^{sB} \mathbf{x} \big) + e^{-sB} u(\varphi_s(\mathbf{x})) $$
sınırlı ve sürekli iki terimin toplamıdır. Teklik gereğince $h_s = h$ olur, yani her $s$ için $h \circ \varphi_s = e^{sB} \circ h$ eşitliği geçerlidir.

*$\mathbf{f}$'ye dönüş.* $U$, $\tilde F = F$ olan yuvar olsun ve $V = h(U)$ alın. Özgün sistemin, $0$ ve $t$ zamanları arasında $U$'da kalan bir çözümü, kesilmiş sistemin de bir çözümüdür, bu yüzden eşitlik onun için de geçerlidir.
:::

İspatın her adımı daha önceki bir sonucu kullanır. Sabitlerin değişimi ve Grönwall eşitsizliği birim zaman dönüşümünü sınırlar, @lem:hgr-unique eşlenikliği verir ve teklik, tek bir dönüşümün eşlenikliğini bütün akışın eşlenikliğine çevirir. Başka bir yol ortalama almaktır: birim zaman dönüşümünün herhangi bir $k$ eşlenikliği için $\int_0^1 e^{-sB} \circ k \circ \varphi_s \, ds$ akışın bir eşlenikliğidir. Teklik bunu gereksiz kılar.

## Çözülmüş bir örnek

@fig:hgr-time-one içindeki $x' = -x$, $y' = y + x^2$ sistemi için eşleniklik açıkça yazılabilir. $\varphi_0 = (x_0, y_0)$ olan çözüm şudur:
$$ x(t) = x_0 e^{-t}, \qquad y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
Çözüm boyunca hesaplanan $y + x^2/3$ niceliği $(y_0 + x_0^2/3) e^t$ değerine eşittir. Dolayısıyla $h(x, y) = (x, y + x^2/3)$ dönüşümü, bütün düzlemde $B = \operatorname{diag}(-1, 1)$ ile $h(\varphi_t(x, y)) = e^{tB} h(x, y)$ koşulunu sağlar. Bu bir difeomorfizmadır, yani teoremin vaat ettiğinden daha pürüzsüzdür. Çözümlerin orijine yakınsadığı $y = -x^2/3$ eğrisini, $B$'nin kararlı alt uzayı olan $x$ eksenine gönderir.

Bu sistemin birim zaman dönüşümü $\varphi_1(x, y) = (x/e, \, e y + \frac{e - e^{-2}}{3} x^2)$ ifadesidir. Aynı $h$, ispatın söylediği gibi onu $\operatorname{diag}(1/e, e)$ matrisine eşlenik yapar.

::: check chk:hgr-flows
1. $h_s(\mathbf{0}) = \mathbf{0}$ eşitliği neden $h(\mathbf{0}) = \mathbf{0}$ ile tutarlıdır?
2. $x' = -x$, $y' = 2y + x^2$ sisteminin akışı ile doğrusal kısmı arasında $h(x, y) = (x, y + c x^2)$ biçiminde bir eşleniklik bulun.
3. @thm:hgr-flows ispatı, $\varphi_1$'in bir birim zaman dönüşümü olduğunu, değişmelilik adımı dışında başka bir yerde kullanıyor mu?
:::
