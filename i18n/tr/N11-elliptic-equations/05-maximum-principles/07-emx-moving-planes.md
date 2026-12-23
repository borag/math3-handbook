---
title: "Hareketli düzlemler"
source: content/N11-elliptic-equations/05-maximum-principles/07-emx-moving-planes.md
source_hash: "657c9c9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yuvardaki çözüm radyal midir?

Bir yuvarda $-\Delta u = f(u)$ denklemi ve $u = 0$ sınır koşulu döndürmeler altında değişmez. $u$ radyal olmak zorunda mıdır? Genel olarak hayır. İkinci özdeğerin $x_1 g(|x|)$ özfonksiyonu doğrusal bir $f$ için bir çözümdür ve radyal değildir. Ama işaret değiştirir. *Pozitif* çözümler için yanıt, her Lipschitz $f$ fonksiyonu için, evettir.

Fikir, $u$'yu kendi ayna görüntüsüyle karşılaştırmaktır. $B = B_R$ olsun ve $0 < \lambda < R$ için şunları alın:
$$ \Sigma_\lambda = \{ x \in B : x_1 > \lambda \} , \qquad x^\lambda = (2\lambda - x_1, x_2, \dots, x_n) , \qquad w_\lambda(x) = u(x^\lambda) - u(x) . $$ {#eq:emx-reflection}
$\Sigma_\lambda$ kümesi bir *kapak*tır ve $x^\lambda$, $x$'in $x_1 = \lambda$ düzlemindeki ayna görüntüsüdür (@fig:emx-moving-plane). $x \in \Sigma_\lambda$ için $|x|^2 - |x^\lambda|^2 = 4 \lambda (x_1 - \lambda) > 0$'dır. Demek ki $x^\lambda \in B$'dir ve $w_\lambda$, $\bar \Sigma_\lambda$ üzerinde tanımlıdır. Her $\lambda > 0$ için $w_\lambda \ge 0$ olmasını isteriz. Düzlem, kapağın boş olduğu $\lambda = R$'de başlar ve merkeze doğru hareket eder.

::: figure fig:emx-moving-plane {fig=n11-emx-moving-plane width=0.95}
(a) Birim diskte $\lambda = 0.4$ için $x_1 = \lambda$ düzlemi, koyu renkli $\Sigma_\lambda$ kapağı ve açık renkli ayna görüntüsü. (b) $u = 1 - |x|^2$ ve $\lambda = 0.2, 0.4, 0.6$ için $x_2 = 0$ ekseni üzerinde $w_\lambda$ fonksiyonu. $4 \lambda (x_1 - \lambda)$'dır: düzlem üzerinde sıfır ve kapakta pozitif.
:::

::: theorem thm:emx-moving-planes (Bir yuvardaki pozitif çözümler radyaldir)
$f \colon [0, \infty) \to \mathbb{R}$ her sınırlı aralık üzerinde Lipschitz olsun. $u$, $B = B_R \subset \mathbb{R}^n$ olmak üzere, $\bar B$ kapalı yuvarı üzerinde $C^2$ sınıfından olsun, $B$'de $-\Delta u = f(u)$ ve $u > 0$ olsun ve $\partial B$ üzerinde $u = 0$ olsun. O zaman $u(x) = \varphi(|x|)$ olan ve $0 < r < R$ için $\varphi'(r) < 0$ olan bir $\varphi$ fonksiyonu vardır.
:::

::: proof
*Adım 1: denklem.* $\gamma$, $f$'nin $[0, \max u]$ üzerindeki bir Lipschitz sabiti olsun. $\Sigma_\lambda$'da $w_\lambda(x) \ne 0$ olan yerde $c_\lambda(x) = -\frac{f(u(x^\lambda)) - f(u(x))}{w_\lambda(x)}$ ve başka yerlerde $c_\lambda(x) = 0$ koyun. Bu fonksiyon ölçülebilirdir, $|c_\lambda| \le \gamma$'dır ve $\Sigma_\lambda$'da $-\Delta w_\lambda + c_\lambda w_\lambda = 0$'dır. Kapağın sınırında: düzlem üzerinde $x^\lambda = x$ ve $w_\lambda = 0$'dır. Kürenin $x_1 > \lambda$ olan parçası üzerinde $u(x) = 0$ ve $x^\lambda \in B$'dir, dolayısıyla $w_\lambda > 0$'dır. Buradan $\partial \Sigma_\lambda$ üzerinde $w_\lambda \ge 0$'dır ve $w_\lambda \ne 0$'dır.

Şunu iddia ederiz: *$\Sigma_\lambda$'da $w_\lambda \ge 0$ ise $\Sigma_\lambda$'da $w_\lambda > 0$'dır ve $B \cap \{ x_1 = \lambda \}$ üzerinde $\partial_1 u < 0$'dır.* Kapak dışbükeydir, dolayısıyla bağlantılıdır. @cor:emx-positive gereğince, $c_\lambda$'nın işareti ne olursa olsun, $\Sigma_\lambda$'da $w_\lambda > 0$'dır ya da orada $w_\lambda = 0$'dır. Süreklilik gereğince ikinci durum, küre üzerinde $w_\lambda > 0$ olmasıyla çelişir. Düzlemin bir $x_0 \in B$ noktasının kapakta, dışa doğru normali $-e_1$ olan bir iç yuvarı vardır. Demek ki sonuç $-\partial_1 w_\lambda(x_0) < 0$ verir. $w_\lambda(x) = u(2\lambda - x_1, \dots) - u(x)$ olduğundan $\partial_1 w_\lambda(x_0) = -2 \, \partial_1 u(x_0)$'dır ve iddia çıkar.

*Adım 2: başlangıç.* $\delta > 0$, @prop:emx-small-volume önermesindeki gibi $\gamma \, C_n^2 \, \delta^{2/n} < 1$ ile verilsin. $R$'ye yakın $\lambda$ için $|\Sigma_\lambda| < \delta$'dır. $w_\lambda$ fonksiyonu kapalı kapak üzerinde $C^2$ sınıfındandır, dolayısıyla o önermeden sonraki açıklama uygulanır. Buradan $\Sigma_\lambda$'da $w_\lambda \ge 0$'dır.

*Adım 3: merkezden önce durmak yok.* $\lambda^*$, her $\mu \in [\lambda, R)$ için $\Sigma_\mu$'de $w_\mu \ge 0$ olan bütün $\lambda \in (0, R)$ sayılarının infimumu olsun. $\lambda^* > 0$ olduğunu varsayın. Süreklilik gereğince $\Sigma_{\lambda^*}$'da $w_{\lambda^*} \ge 0$'dır: bu kapağın bir $x$ noktası, $\lambda^*$'a yakın $\mu > \lambda^*$ için $\Sigma_\mu$'dedir ve $w_\mu(x) \to w_{\lambda^*}(x)$ olur. İddia gereğince orada $w_{\lambda^*} > 0$'dır.

$|\Sigma_{\lambda^*} \setminus K| < \frac \delta2$ olan bir kompakt $K \subset \Sigma_{\lambda^*}$ kümesi seçin. Sürekli $w_{\lambda^*}$ fonksiyonunun $K$ üzerinde pozitif bir minimumu vardır. $u$ düzgün sürekli olduğundan, $\lambda^* - \varepsilon < \lambda \le \lambda^*$ için $K$ üzerinde $w_\lambda > 0$ ve $|\Sigma_\lambda \setminus K| < \delta$ olacak biçimde bir $\varepsilon \in (0, \lambda^*)$ vardır. $V = \Sigma_\lambda \setminus K$ açık kümesinin sınırı $\partial \Sigma_\lambda \cup K$'dedir. Demek ki $\partial V$ üzerinde $w_\lambda \ge 0$'dır ve $V$ küçüktür. @prop:emx-small-volume $V$'de, dolayısıyla $\Sigma_\lambda$'da, $w_\lambda \ge 0$ verir. Bu, $\lambda^*$'ın seçimiyle çelişir. Demek ki $\lambda^* = 0$'dır.

*Adım 4: bütün yönler.* Şimdi her $\lambda \in (0, R)$ için $w_\lambda \ge 0$'dır. İddia gereğince $B$'nin $x_1 > 0$ olan bütün noktalarında $\partial_1 u < 0$'dır. $\lambda \to 0$ için, $x_1 > 0$ ise $u(-x_1, x_2, \dots) \ge u(x)$ elde ederiz. $u(-x_1, x_2, \dots)$ fonksiyonu aynı problemi çözer, dolayısıyla ters yöndeki eşitsizlik de doğrudur. Buradan $u$, $x_1 = 0$ düzlemine göre simetriktir. $e_1$ yönü keyfîydi, çünkü problem döndürmeler altında değişmez. Demek ki $u$, $0$'dan geçen her düzleme göre simetriktir.

$|x| = |y|$ ve $x \ne y$ ise $0$'dan geçen ve normali $x - y$ olan düzlemdeki yansıma $x$'i $y$'ye götürür. Demek ki $u(x) = u(y)$'dir ve $u$ radyaldir. $\varphi(r) = u(r e_1)$ ile $0 < r < R$ için $\varphi'(r) = \partial_1 u(r e_1) < 0$'dır.
:::

Bu, **hareketli düzlemler yöntemi**dir (method of moving planes). $c_\lambda$'nın işareti bilinmez. Hiçbir rol oynamaz, çünkü ilkeyi yalnızca küçük kümeler üzerinde kullanırız.

## Nelerden vazgeçilemez

::: example ex:emx-holder (Lipschitz olmayan bir f fonksiyonu)
$B = B_{\sqrt 2}$ olsun. $u_0(x) = 1 - (|x|^2 - 1)_+^3$ fonksiyonu $C^2$ sınıfındandır, $B$'de pozitiftir, $\partial B$ üzerinde $0$'dır ve $|x| \le 1$ için $1$'dir. Düz parçaya bir tümsek ekleyin: $|p| = \frac12$ ile $u(x) = u_0(x) + (1 - 4 |x - p|^2)_+^3$. Tümsek $\bar B_{1/2}(p) \subset \bar B_1$ içinde yaşar. Demek ki $u$ pozitiftir, $C^2$ sınıfındandır ve radyal değildir.

Bir hesap, $u < 1$ olan yerde $t = (1 - u)^{1/3}$ ile $-\Delta u = 24 \, t (1 + t) + 6n \, t^2$'yi ve $u > 1$ olan yerde $\sigma = (u - 1)^{1/3}$ ile $-\Delta u = 24 n \, \sigma^2 - 96 \, \sigma (1 - \sigma)$'yı verir. Demek ki sürekli bir $f$ ile $-\Delta u = f(u)$'dur. Ama $s = 1$'in yakınında $f(s)$'nin büyüklüğü $|s - 1|^{1/3}$'tür ve $f$ orada Lipschitz değildir.
:::

Bölge de önemlidir, çünkü kapağın görüntüsü onun içinde kalmalıdır. Bu, $x_1 = 0$ düzlemine göre simetrik ve $x_1$ yönünde dışbükey olan bir küme için doğrudur (@exr:emx-convex-direction). Bir $\{ \rho < |x| < R \}$ dairesel halkasında bir kapağın görüntüsü deliğe düşer ve sonuç yanlıştır. Coffman ince bir düzlemsel dairesel halkada çok sayıda pozitif çözüm buldu. Bunların, döndürmeler dışında birbirinden farklı olanlarının sayısı, iki yarıçapın oranı $1$'e yakınsarken sonsuza ıraksar [@coffman1984]. @fig:emx-annulus, $-\Delta u = u^3$'ün hesapladığımız iki çözümünü gösteriyor.

::: figure fig:emx-annulus {fig=n11-emx-annulus width=0.95}
$1 < |x| < 2$ dairesel halkasında, iki çember üzerinde de $u = 0$ ile $-\Delta u = u^3$'ün pozitif çözümleri; $r$'de $60$ aralık ve $256$ açı içeren kutupsal bir ızgarada hesaplanmıştır. Düzey eğrileri maksimumun $\%20$, $\%40$, $\%60$ ve $\%80$'indedir. (a) Radyal çözüm. (b) Maksimumu yalnızca bir yönde olan bir çözüm.
:::

::: check chk:emx-moving-planes
1. $R = 1$ ve $\lambda = 0.4$ ise eksen üzerinde $w_\lambda$ hangi $x_1$ için tanımlıdır? @fig:emx-moving-plane şeklinin (b) parçasındaki değerleri kontrol edin.
2. İspat, $B$'de $u > 0$ olduğunu nerede kullanır?
3. $n = 1$ ve $R = 1$ olsun. Teoremi bu durumda başlangıç değer problemleri için teklik teoremiyle ispatlayın: $u$'yu $u' = 0$ olan bir noktada yansıtın.
4. $\varphi'(R) = 0$ olabilir mi? $f(0) \ge 0$ ise olabilir mi?
:::
