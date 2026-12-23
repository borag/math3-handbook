---
title: "Cisimlerin diferansiyelleri"
source: content/G13-schemes/10-smooth-morphisms/04-smo-fields.md
source_hash: "932303a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir noktanın kalan sınıfı cismi, taban cismin sonlu üreteçli bir genişlemesidir ve daha sonra onun diferansiyellerini şemanınkilerle karşılaştırırız. $\Omega_{K/k}$, $K$'nin bağımsız parametrelerinin sayısını ne zaman ölçer? $p$ karakteristiğinde bu dikkat ister: $x^p - t$'nin türevi $0$'dır.

::: proposition prop:smo-fields (Bir cisim genişlemesinin diferansiyelleri) {lean="none: the proof is long and is left to a later pass"}
$K/k$ cisimlerin sonlu üreteçli bir genişlemesi olsun.

1. $K/L$ sonlu ve ayrılabilir olmak üzere $k \subseteq L \subseteq K$ olsun. O zaman $K \otimes_L \Omega_{L/k} \to \Omega_{K/k}$ bir izomorfizmadır. Özel olarak $\Omega_{K/L} = 0$'dır.
2. $k$ mükemmel ise $\dim_K \Omega_{K/k} = \operatorname{trdeg}_k K$'dir.
3. $\Omega_{K/k} = 0$ ise $K/k$ sonlu ve ayrılabilirdir.
:::

::: proof
1. A5, @thm:sepn-primitive-element gereğince, $g$ indirgenemez ve ayrılabilir olmak üzere $K = L[x]/(g)$'dir. $\theta$, $x$'in sınıfı olsun, dolayısıyla $g'(\theta) \neq 0$'dır. $D : L \to M$, bir $K$-vektör uzayına giden bir $k$-türetmesi olsun ve $g^D \in M[x]$'in katsayıları $D(g_i)$ olsun. $D$'nin $K$'ye bir genişlemesini $D(\theta)$ belirler ve tek koşul $g^D(\theta) + g'(\theta)D(\theta) = 0$'dır. Bunun yalnız bir çözümü vardır. Demek ki her türetme yalnız bir biçimde genişler. @thm:smo-sequences gereğince $\alpha$ birebirdir ve görüntüsü bir direkt toplam terimidir. $\Omega_{K/L}$ koçekirdeği üzerindeki her doğrusal dönüşüm $0$ türetmesinin bir genişlemesidir, dolayısıyla $0$'dır. Bu yüzden $\Omega_{K/L} = 0$'dır.
2. G7, @lem:vdim-separating gereğince $K/k$'nin öyle bir $x_1, \dots, x_d$ aşkınlık tabanı vardır ki $K$, $L = k(x_1, \dots, x_d)$ üzerinde sonlu ve ayrılabilirdir. $L$ cismi bir polinom halkasının bir yerelleştirmesidir. Demek ki @prop:smo-jacobian ve @prop:smo-base-change gereğince $dx_1, \dots, dx_d$, $\Omega_{L/k}$'nin bir tabanıdır. 1\. madde gereğince $\Omega_{K/k}$'nin de bir tabanıdır.
3. Karakteristik $0$'da $k$ cismi mükemmeldir. 2\. madde gereğince genişleme cebirseldir, dolayısıyla sonludur ve ayrılabilirdir. Şimdi karakteristik $p$ olsun.

    *İddia:* $K = k(K^p)$. Aksi hâlde $K$'yi $k(K^p)$'den, sonlu sayıda elemanı birbiri ardına ekleyerek elde ederiz ve gerekmeyen her elemanı dışarıda bırakırız. $\theta$, $L$ cismine eklenen sonuncu eleman olsun. O zaman $\theta \notin L$ ve $\theta^p \in L$, dolayısıyla $K = L[x]/(x^p - \theta^p)$'dir. $x^p - \theta^p$'nin türevi $0$'dır, dolayısıyla $\Omega_{K/L} \cong K$'dir. Ama $\Omega_{K/L}$, $\Omega_{K/k} = 0$'ın bir bölüm modülüdür. Bu, iddiayı ispatlar.

    İddiayı yineleyerek bütün $m$'ler için $K = k(K^{p^m})$ elde ederiz. $x_1, \dots, x_d$, $K/k$'nin bir aşkınlık tabanı ve $L = k(x_1, \dots, x_d)$ olsun. Bir $\theta \in K$ elemanının $L$ üzerindeki minimal polinomu, A5, @prop:sepn-inseparable-form birkaç kez uygulanarak, $h$ ayrılabilir olmak üzere $h(x^{p^m})$'dir. Demek ki $\theta^{p^m}$, $L$ üzerinde ayrılabilirdir. $K/L$ sonlu olduğundan tek bir $m$, sonlu bir üreteçler kümesi için ve o zaman $K$'nin bütün elemanları için yeter. Bu yüzden $K = k(K^{p^m})$, $L$ üzerinde ayrılabilirdir. 1\. madde gereğince $\Omega_{K/k}$'nin boyutu $d$'dir. Demek ki $d = 0$'dır ve $K$, $k$ üzerinde sonlu ve ayrılabilirdir.
:::

::: example ex:smo-inseparable-field (Diferansiyeli olan bir cisim genişlemesi)
$k = \mathbb{F}_p(t^p) \subset K = \mathbb{F}_p(t)$ olsun. O zaman $K = k[x]/(x^p - t^p)$'dir ve $x^p - t^p$'nin türevi $0$'dır. Demek ki $\Omega_{K/k} = K\,dt$'nin boyutu $1$'dir, ama aşkınlık derecesi $0$'dır. $k$ cismi mükemmel değildir, dolayısıyla 2. madde uygulanamaz. $t^p \in k$ olduğu hâlde $t$ fonksiyonu türetmeler anlamında sabit değildir.

Geometrik olarak bu, doğrunun $t \mapsto t^p$ Frobenius dönüşümünün jenerik noktadaki durumudur. Noktalar üzerinde birebir örtendir, ama türevi her noktada $0$'dır.
:::

::: check chk:smo-fields
1. $k = \mathbb{Q}$ ve $K = \mathbb{Q}(x, \sqrt{x^3 - x})$ için $\Omega_{K/k}$'nin bir tabanını bulun. $y = \sqrt{x^3 - x}$ için $dy$'yi ifade edin.
2. $K = \mathbb{F}_p(s, t)$ olsun. $k = \mathbb{F}_p$, $\mathbb{F}_p(s)$, $\mathbb{F}_p(s^p, t^p)$ için $\Omega_{K/k}$'nin boyutunu bulun.
3. 1\. maddenin ispatı, $K/L$'nin ayrılabilir olduğunu nerede kullanır?
:::
