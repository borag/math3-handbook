---
title: Aynı şeyi söylemenin dört yolu
source: content/P8-high-dimensional-probability/01-sub-gaussian/02-sgv-psi2.md
source_hash: "6e066c6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hafif bir kuyruk; kuyruğun kendisiyle, momentlerin büyümesiyle, $\exp(X^2/s^2)$ ifadesinin ortalamasıyla ve ortalama 0 ise moment üreten fonksiyonla betimlenebilir. Kuyruk bir birleşim sınırında kullanılır, momentler bir toplamın büyüklüğünü ölçer, moment üreten fonksiyon ise bir toplamı bir çarpıma dönüştürür. Bu dördü, açıkça yazacağımız sabitler farkıyla aynı şeyi söyler.

Üçüncüsünü tanım olarak alırız, çünkü o bir norm verir.

::: definition def:sgv-psi2 (Alt Gauss normu) {lean="none: Mathlib has no Orlicz norm"}
$X$ gerçek bir rastgele değişken olsun. $X$'in **alt Gauss normu** (sub-Gaussian norm) şudur:
$$ \lVert X \rVert_{\psi_2} = \inf\Big\{ s > 0 : \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) \le 2 \Big\} , $$
böyle bir $s$ yoksa değeri $\infty$ alınır. $\lVert X \rVert_{\psi_2} < \infty$ ise $X$'e alt Gauss deriz.
:::

İndis $\psi_2(x) = e^{x^2} - 1$ fonksiyonunu gösterir, çünkü koşul $\mathbb{E}\,\psi_2(|X|/s) \le 1$ olduğunu söyler. 2 sayısı bir uzlaşımdır. 1'den büyük başka herhangi bir sayı, en çok sabit bir çarpan kadar farklı olan bir norm verir.

İnfimum pozitif ve sonlu olduğunda ona ulaşılır. $K = \lVert X \rVert_{\psi_2}$ diyelim ve $s$ azalarak $K$'ye gitsin. O zaman $\exp(X^2/s^2)$ artarak $\exp(X^2/K^2)$ değerine gider, dolayısıyla monoton yakınsaklık (@thm:mct-monotone) şunu verir:
$$ \mathbb{E}\exp\Big(\frac{X^2}{K^2}\Big) \le 2 . $$ {#eq:sgv-attained}
$\lVert X \rVert_{\psi_2} = 0$ ise Markov eşitsizliği her $s > 0$ için $\mathbb{P}(|X| \ge t) \le 2e^{-t^2/s^2}$ verir, dolayısıyla hemen hemen kesin olarak $X = 0$ olur.

Sabitler için bir kural kullanırız. Bir sabit kısa bir sayıysa teorem onu belirtir. Değilse büyük bir evrensel sabit için $C$, küçük bir evrensel sabit için $c$ yazarız. Böyle bir sabit satırdan satıra değişebilir ve hiçbir zaman değişkenlerin dağılımına ya da sayısına bağlı değildir. Bir şeye bağlıysa metin neye bağlı olduğunu söyler.

::: theorem thm:sgv-equivalence (Alt Gauss kuyruğun dört betimlemesi) {lean="none: Mathlib has no Orlicz norm"}
$X$ bir rastgele değişken olsun. $K > 0$ için şu önermeleri ele alalım:

1. bütün $t \ge 0$ için $\mathbb{P}(|X| \ge t) \le 2e^{-t^2/K^2}$;
2. bütün gerçek $p \ge 1$ için $\lVert X \rVert_{L^p} \le K\sqrt{p}$;
3. $\mathbb{E}\exp(X^2/K^2) \le 2$, yani $\lVert X \rVert_{\psi_2} \le K$;
4. bütün $\lambda \in \mathbb{R}$ için $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$.

İlk üçünden biri $K$ ile sağlanıyorsa, bir sonraki de $K$'nin bir sabit katıyla sağlanır: (3), $K$ ile (1)'i verir; (1), $\sqrt{2}\,K$ ile (2)'yi verir; (2) de $2\sqrt{e}\,K$ ile (3)'ü verir. Ayrıca (1), $\sqrt{3}\,K$ ile (3)'ü verir. $\mathbb{E}[X] = 0$ ise (3), $K$ ile (4)'ü verir. (4), $K$ ile sağlanıyorsa $\mathbb{E}[X] = 0$ olur, (1) $2K$ ile ve (3) $\frac{4}{\sqrt{3}}K$ ile sağlanır.
:::

İspat (3), (1), (2), (3) çemberini dolaşır, sonra (4)'ü (3)'e bağlar. (3)'ten (4)'e geçiş adımında $e^x \le x + e^{x^2}$ eşitsizliği, ortalamanın neden 0 olması gerektiğini gösterir.

::: proof
(3), (1)'i verir. $\exp(X^2/K^2)$ için Markov eşitsizliği $\mathbb{P}(|X| \ge t) \le e^{-t^2/K^2}\,\mathbb{E}\exp(X^2/K^2) \le 2e^{-t^2/K^2}$ verir.

(1), (2)'yi verir. @exr:sgv-tails-moments alıştırmasında istendiği gibi kuyruğun integralini alın. Sonuç $\mathbb{E}|X|^p \le 2\,\Gamma(\frac{p}{2} + 1)\,K^p$ olur ve bu, $p \ge 2$ için en çok $(K\sqrt{p})^p$ değerindedir. $1 \le p < 2$ için $\lVert X \rVert_{L^p} \le \lVert X \rVert_{L^2} \le K\sqrt{2} \le K\sqrt{2p}$ olur.

(2), (3)'ü verir. $s = 2\sqrt{e}\,K$ olsun. Üstel serinin terimleri negatif değildir, dolayısıyla seri ile ortalamanın sırası değiştirilebilir (@thm:mct-monotone). (2) önermesini $2k$ üsleri için ve $k! \ge (k/e)^k$ eşitsizliğini kullanarak şunu buluruz:
$$ \begin{aligned} \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) &= 1 + \sum_{k \ge 1} \frac{\mathbb{E}[X^{2k}]}{k!\,s^{2k}} \\ &\le 1 + \sum_{k \ge 1} \Big(\frac{e}{k}\Big)^k \Big(\frac{2kK^2}{s^2}\Big)^k = 1 + \sum_{k \ge 1} \Big(\frac{2eK^2}{s^2}\Big)^k = 1 + \sum_{k \ge 1} 2^{-k} = 2 . \end{aligned} $$

(1), (3)'ü verir. $s > K$ olsun. $e^{x^2/s^2} = 1 + \int_0^{|x|} \frac{2u}{s^2}\,e^{u^2/s^2}\,du$ olduğundan Tonelli teoremi (@thm:fub-tonelli) şunu verir:
$$ \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) = 1 + \int_0^\infty \frac{2u}{s^2}\,e^{u^2/s^2}\,\mathbb{P}(|X| \ge u)\,du \le 1 + \int_0^\infty \frac{4u}{s^2}\,e^{-u^2(1/K^2 - 1/s^2)}\,du = 1 + \frac{2K^2}{s^2 - K^2} . $$
$s = \sqrt{3}\,K$ için sağ taraf 2'dir.

$\mathbb{E}[X] = 0$ ise (3), (4)'ü verir. Önce bütün gerçek $x$ için $e^x \le x + e^{x^2}$ olduğunu gösterelim. $|x| \le 1$ için üstel seri $e^x - 1 - x \le x^2 \sum_{k \ge 2} \frac{1}{k!} \le x^2 \le e^{x^2} - 1$ verir. $x > 1$ için $e^x \le e^{x^2}$ olur. $x < -1$ için $x + e^{x^2} \ge x + 1 + x^2 > 1 > e^x$ olur.

$|\lambda| K \le 1$ olsun. $u \mapsto u^{\lambda^2K^2}$ fonksiyonu $(0, \infty)$ üzerinde içbükeydir, dolayısıyla Jensen eşitsizliği (@prop:lsp-jensen) şunu verir:
$$ \mathbb{E}[e^{\lambda X}] \le \lambda\,\mathbb{E}[X] + \mathbb{E}\big[e^{\lambda^2X^2}\big] = \mathbb{E}\Big[\big(e^{X^2/K^2}\big)^{\lambda^2K^2}\Big] \le 2^{\lambda^2K^2} \le e^{K^2\lambda^2} . $$
$|\lambda| K > 1$ olsun. O zaman $\lambda X = (\lambda K)(X/K) \le \frac{1}{2}\lambda^2K^2 + \frac{1}{2}X^2/K^2$ olur. Yine Jensen eşitsizliği gereğince $\mathbb{E}\exp(\frac{1}{2}X^2/K^2) \le \sqrt{2} \le e^{1/2} \le e^{\lambda^2K^2/2}$ olur. İkisi birlikte $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$ verir.

(4), ortalamanın 0 olduğunu verir. $e^{|X|} \le e^X + e^{-X}$ olduğundan $X$ değişkeni integrallenebilirdir. $1 + \lambda X \le e^{\lambda X}$ eşitsizliğinden $1 + \lambda\,\mathbb{E}[X] \le e^{K^2\lambda^2}$ elde ederiz. 1 çıkarın, $\lambda$'ya bölün ve $\lambda$'yı sağdan ve soldan 0'a götürün. Bu, $\mathbb{E}[X] \le 0$ ve $\mathbb{E}[X] \ge 0$ verir.

(4), (1)'i verir. Chernoff sınırı (@thm:chernoff-bound) gereğince $\lambda \ge 0$ için $\mathbb{P}(X \ge t) \le e^{K^2\lambda^2 - \lambda t}$ olur. En iyi seçim olan $\lambda = t/(2K^2)$, $e^{-t^2/(4K^2)}$ verir. Aynısı $-X$ için de geçerlidir ve iki kuyruk birlikte $2K$ ile (1)'i verir.

(4), (3)'ü verir. $g$, gerekirse daha büyük bir olasılık uzayında, $X$'ten bağımsız bir standart Gauss değişkeni olsun. $x$'i sabit tutarsak $\mathbb{E}[e^{axg}] = e^{a^2x^2/2}$ olur. Dolayısıyla $\mathbb{E}[e^{aXg}]$ değerini Tonelli teoremiyle iki farklı sırada hesaplayabiliriz:
$$ \mathbb{E}\big[e^{a^2X^2/2}\big] = \mathbb{E}\big[e^{aXg}\big] \le \mathbb{E}\big[e^{K^2a^2g^2}\big] = (1 - 2K^2a^2)^{-1/2} \qquad (2K^2a^2 < 1) . $$
Burada $b < \frac{1}{2}$ için $\mathbb{E}[e^{bg^2}] = \frac{1}{\sqrt{2\pi}}\int e^{-(1 - 2b)x^2/2}\,dx = (1 - 2b)^{-1/2}$ olur. $a^2 = 3/(8K^2)$ seçin. O zaman sağ taraf $(1/4)^{-1/2} = 2$ olur, sol taraf ise $s^2 = 2/a^2 = \frac{16}{3}K^2$ olmak üzere $\mathbb{E}\exp(X^2/s^2)$ ifadesidir.
:::

Son adım keskindir. Bir standart Gauss değişkeni $g$ için (4), $K^2 = \frac{1}{2}$ ile sağlanır ve @ex:sgv-norms gereğince $\lVert g \rVert_{\psi_2} = \sqrt{8/3}$ olur.

@fig:sgv-tails üç kuyruğu logaritmik ölçekte karşılaştırır. Alt Gauss bir kuyruk, aşağı doğru açılan bir parabolün altında kalır. Üstel kuyruk bir doğrudur, bir Student değişkeninin kuyruğu ise yukarı doğru bükülür.

::: figure fig:sgv-tails {fig=p8-sgv-tails width=0.8}
Üç dağılım için logaritmik ölçekte $\mathbb{P}(|X| \ge t)$ olasılığı. Sağda, aşağıdan yukarıya: bir standart Gauss değişkeni, $|X|$'in ortalaması 1 olan üstel dağılımlı olduğu bir değişken ($e^{-t}$ doğrusu) ve serbestlik derecesi 3 olan bir Student değişkeni. Kesikli eğri $2e^{-3t^2/8}$, yani Gauss değişkeni için $K = \sqrt{8/3}$ ile (1) sınırıdır.
:::

::: pitfall pit:sgv-mgf-finite (Sonlu bir moment üreten fonksiyon yetmez)
$X$, ortalaması 1 olan Poisson dağılımına sahip olsun. O zaman $\mathbb{E}[e^{\lambda X}] = \exp(e^\lambda - 1)$ her $\lambda$ için sonludur. Ama $X$ alt Gauss değildir. $\mathbb{P}(X = k) = e^{-1}/k!$ olasılığı en az $e^{-1 - k\log k}$ değerindedir ve $e^{k^2/s^2 - k\log k}$ her $s$ için sonsuza ıraksar. (4) önermesi $e^{K^2\lambda^2}$ biçiminde bir sınır ister, burada ise $\log\mathbb{E}[e^{\lambda X}]$, $e^\lambda$ gibi büyür.
:::

::: check chk:sgv-psi2
1. Bütün $t \ge 0$ için $\mathbb{P}(|X| \ge t) \le 2e^{-5t^2}$ olsun. $\lVert X \rVert_{\psi_2}$ ve $\mathbb{E}[X^4]$ için birer üst sınır bulun.
2. (4) önermesi $X = 1$ değişkeni için sağlanmaz. “(3), (4)'ü verir” ispatı nerede bozulur?
:::
