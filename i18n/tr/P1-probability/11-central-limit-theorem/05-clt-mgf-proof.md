---
title: Moment üreten fonksiyonlarla bir ispat
source: content/P1-probability/11-central-limit-theorem/05-clt-mgf-proof.md
source_hash: "98348b7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Merkezî limit teoremini artık moment üreten fonksiyonu olan her dağılım için ispatlayabiliriz. İspat kısadır, çünkü asıl iş süreklilik teoreminde ve Taylor teoreminde yapılır. Fikir şudur. 0'ın yakınında, ortalaması 0 ve varyansı 1 olan bir değişkenin moment üreten fonksiyonu $1 + \frac{t^2}{2}$ gibi görünür. $1 + \frac{t^2}{2n}$ ifadesinin $n$'inci kuvveti, standart normal dağılımın moment üreten fonksiyonu olan $e^{t^2/2}$'ye yakınsar. Dağılımın bütün öbür özellikleri limitte kaybolur.

::: theorem thm:clt-mgf (Merkezî limit teoremi, moment üreten fonksiyon biçimi)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun; ortalamaları $\mu$, varyansları $\sigma^2 > 0$ olsun ve bir $t_0 > 0$ için $|t| < t_0$ iken $M_{X_1}(t)$ sonlu olsun. $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$ olsun. O zaman $Z_n \xrightarrow{d} Z$ olur; burada $Z$ standart normaldir. Ayrıca şu yakınsama vardır:
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \to 0 . $$
:::

::: proof
$Y_i = \frac{X_i - \mu}{\sigma}$ olsun. $Y_i$ bağımsız ve aynı dağılımlıdır, $\mathbb{E}[Y_i] = 0$ ve $\mathbb{E}[Y_i^2] = 1$ olur ve $Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$ eşitliği geçerlidir. Bunların moment üreten fonksiyonu $M_Y(s) = e^{-s\mu/\sigma} M_{X_1}(\frac{s}{\sigma})$, $|s| < s_0 = \sigma t_0$ için sonludur.

Adım 1: moment üreten fonksiyonun 0 yakınındaki davranışı. @thm:mgf-moments gereğince $M_Y$ fonksiyonunun $(-s_0, s_0)$ üzerinde her mertebeden türevi vardır ve $M_Y(0) = 1$, $M_Y'(0) = \mathbb{E}[Y] = 0$, $M_Y''(0) = \mathbb{E}[Y^2] = 1$ olur. 2. mertebeden, Peano kalanlı Taylor teoremi (@thm:taylor-peano) şunu verir:
$$ M_Y(s) = 1 + \frac{s^2}{2} + \rho(s) s^2 , \qquad \rho(s) \to 0 \text{ şu durumda: } s \to 0 . $$ {#eq:clt-mgf-taylor}

Adım 2: $Z_n$'nin moment üreten fonksiyonu. $Y_i$ bağımsız olduğu için @thm:mgf-sum-independent gereğince şu eşitlik vardır:
$$ M_{Z_n}(t) = \mathbb{E}\big[e^{(t/\sqrt n)(Y_1 + \cdots + Y_n)}\big] = M_Y\Big(\frac{t}{\sqrt n}\Big)^n \quad \text{şu değerler için: } |t| < s_0 . $$

Adım 3: limit. $|t| < s_0$ olacak biçimde bir $t$ seçin. @eq:clt-mgf-taylor eşitliğinde $s = \frac{t}{\sqrt n}$ alınırsa şu eşitlik bulunur:
$$ M_Y\Big(\frac{t}{\sqrt n}\Big) = 1 + \frac{c_n}{n} , \qquad c_n = \frac{t^2}{2} + t^2 \rho\Big(\frac{t}{\sqrt n}\Big) . $$
$\frac{t}{\sqrt n} \to 0$ olduğundan $c_n \to \frac{t^2}{2}$ olur. @lem:clt-exp-limit gereğince $M_{Z_n}(t) \to e^{t^2/2}$ bulunur.

Adım 4: sonuç. @prop:mgf-normal gereğince $e^{t^2/2}$, standart normal dağılımın moment üreten fonksiyonudur. Süreklilik teoremi (@thm:mgf-continuity) $Z_n \xrightarrow{d} Z$ sonucunu verir. $\Phi$ limiti sürekli olduğundan yakınsama her $x$ noktasında geçerlidir ve Pólya teoremi (@prop:clt-polya) bu yakınsamayı düzgün yapar.
:::

::: lean thm:clt-mgf
:::

İspat yalnızca $M_Y'(0) = 0$ ve $M_Y''(0) = 1$ eşitliklerini kullandı, yani yalnızca ortalamayı ve varyansı kullandı. Limitin bütün dağılımlar için aynı olmasının nedeni budur. Moment üreten fonksiyonun var olması teknik bir koşuldur ve @sec:clt-general kısmı bu koşulu kaldırır.

## Limiti izlemek

@fig:clt-mgf-taylor, 3. adımı iki dağılım için gösteriyor. Eşit olasılıklı bir işaret olan $Y = \pm 1$ için moment üreten fonksiyon $M_Y(s) = \cosh s$ ve $\ln M_{Z_n}(t) = n \ln\cosh\frac{t}{\sqrt n}$ olur. Ortalaması 1 olan üstel bir değişken için $Y = X - 1$ değişkeninin moment üreten fonksiyonu $s < 1$ iken $\frac{e^{-s}}{1 - s}$ olur ve $t < \sqrt n$ iken $\ln M_{Z_n}(t) = -t\sqrt n - n\ln\big(1 - \frac{t}{\sqrt n}\big)$ bulunur.

::: figure fig:clt-mgf-taylor {fig=p1-mgf-taylor width=1}
$Z_n$'nin moment üreten fonksiyonunun logaritması ve $\frac{t^2}{2}$ limiti (kesikli çizgi). (a) Eşit olasılıklı işaretler, $n = 1, 4, 16$; $t = 2$ noktasında değerler $1.325$, $1.735$ ve $1.922$, limit ise 2. (b) Ortalaması 1 olan üstel değişkenler, $n = 4, 16, 64$; $t = 1.5$ noktasında değerler $2.545$, $1.520$ ve $1.289$, limit ise $1.125$. (b) eğrileri, moment üreten fonksiyonun sonsuz olduğu $t = \sqrt n$ noktasında biter.
:::

\(a) eğrileri limitin altındadır, (b) eğrileri ise üstündedir. Açılımın sonraki terimleri ikisini de açıklar. $M_Y$ fonksiyonunun logaritmasını bir mertebe daha açın. $\mathbb{E}[Y^3] = \gamma$ olmak üzere şu açılımlar vardır:
$$ \ln M_Y(s) = \frac{s^2}{2} + \frac{\gamma s^3}{6} + O(s^4) , \qquad \ln M_{Z_n}(t) = n \ln M_Y\Big(\frac{t}{\sqrt n}\Big) = \frac{t^2}{2} + \frac{\gamma t^3}{6\sqrt n} + O\Big(\frac{t^4}{n}\Big) . $$
İşaret için $\gamma = 0$ olur ve ilk düzeltme $-\frac{t^4}{12n}$'dir, yani $\frac1n$ mertebesindedir. Üstel dağılım için $\gamma = 2$ olur ve $\frac{t^3}{3\sqrt n}$ düzeltmesi $\frac{1}{\sqrt n}$ mertebesindedir. $t = 1.5$ ve $n = 64$ için bu düzeltme $0.14$'tür, resimdeki fark ise $0.16$'dır. @sec:clt-statement kısmındaki $\frac{\gamma}{\sqrt n}$ çarpıklığı, bir açılımın ikinci terimi olarak yeniden ortaya çıkar.

::: example ex:clt-mgf-uniform (Düzgün değişkenlerin toplamları)
$U$, $[-1, 1]$ üzerinde düzgün olsun; ortalaması 0, varyansı $\frac13$'tür. O zaman $Y = \sqrt3 \, U$ değişkeninin varyansı 1'dir ve moment üreten fonksiyonu şudur:
$$ M_Y(s) = \frac{\sinh(\sqrt3 s)}{\sqrt3 s} = 1 + \frac{s^2}{2} + \frac{3s^4}{40} + \cdots . $$
Böylece $\ln M_{Z_n}(t) = n\ln M_Y(\frac{t}{\sqrt n}) = \frac{t^2}{2} - \frac{t^4}{20 n} + \cdots$ bulunur, çünkü $\ln(1 + y) = y - \frac{y^2}{2} + \cdots$ ve $\frac{3}{40} - \frac{1}{8} = -\frac{1}{20}$. Dağılım simetriktir, bu yüzden hata $\frac1n$ mertebesindedir. $[0, 1]$ üzerinde düzgün 12 değişkenin toplamından 6 çıkarılırsa ortalaması 0 ve varyansı 1 olan bir değişken elde edilir. Eski bilgisayar programları normal değişken üretmek için bunu kullanırdı. Bölüm 13 daha iyi yöntemler verir.
:::

::: check chk:clt-mgf-proof
1. İspat, $X_i$ değişkenlerinin bağımsız olduğunu nerede kullanıyor? Aynı dağılıma sahip olduklarını nerede kullanıyor?
2. $Y = \pm 1$ olsun ve olasılıklar $\frac12$ olsun. $\cosh(\frac{t}{\sqrt n})^n \to e^{t^2/2}$ sonucunu doğrudan $\cosh$ serisinden gösterin.
3. 3\. adımda neden yalnızca $\rho$'nun sınırlı olması yetmez de $\rho(s) \to 0$ olması gerekir?
:::
