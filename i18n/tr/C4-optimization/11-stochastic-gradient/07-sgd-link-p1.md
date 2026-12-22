---
title: "Bağlantı: SGD ve P1'deki beklenen değerler"
source: content/C4-optimization/11-stochastic-gradient/07-sgd-link-p1.md
source_hash: "1c4caedb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölüm ortalamalarını, indis dizileri üzerinden sonlu toplamlar olarak hesaplar. Bu kısım bölümün akıl yürütmelerini P1'in dilinde yeniden ifade eder. Sonraki bölümler bu kısma dayanmaz.

## Koşullu ortalamalar ve büyük sayılar yasaları {#sec:sgd-link-expectation link=P1}

*Son indis.* $x_k$ yinelemesi $i_0, \dots, i_{k-1}$ indislerinin bir fonksiyonudur ve $i_k$ indisi onlardan bağımsızdır. Dolayısıyla stokastik gradyanın $x_k$ verildiğindeki [[conditional-expectation|koşullu beklenen değeri]] (@def:conditional-expectation) tam gradyandır:
$$ \mathbb{E} \big[ \nabla f_{i_k}(x_k) \,\big|\, i_0, \dots, i_{k-1} \big] = \nabla f(x_k) . $$ {#eq:sgd-conditional}
@eq:sgd-last-index içinde son indis üzerinden alınan toplam bu koşullu ortalamadır ve ardından öteki indisler üzerinden alınan ortalama kule kuralıdır (@thm:tower-rule): koşullu bir ortalamanın ortalaması, ortalamadır. Bir hızın her ispatı bu iki adımı kullanır.

*Ortalama örneği ve büyük sayılar yasaları.* $1/(k + 1)$ adımlarıyla ortalama örneğindeki $x_k$ yinelemesi, $k$ tane [[independent-random-variables|bağımsız rastgele değişkenin]], $a_{i_0}, \dots, a_{i_{k-1}}$, [[sample-mean|örneklem ortalamasıdır]]. Her birinin ortalaması $\bar a$, [[variance|varyansı]] $\sigma^2$'dir (@def:variance). @prop:sgd-mean-example önermesindeki $\sigma^2/k$ formülü, kovaryansların $0$ olduğu bağımsız terimler için bir toplamın varyansıdır (@thm:variance-of-sum). Chebyshev eşitsizliği (@thm:chebyshev-inequality) o zaman şunu verir:
$$ \mathbb{P} \big( \lvert x_k - \bar a \rvert \ge t \big) \le \frac{\sigma^2}{k t^2} \qquad \text{şu değerlerin her biri için: } t > 0 , $$
bu, zayıf büyük sayılar yasasının (@thm:weak-law) bu durumdaki ispatıdır. Güçlü yasa (@thm:strong-law) daha fazlasını söyler: $1$ olasılıkla $x_k \to \bar a$ olur. Dolayısıyla $1/(k + 1)$ adımlarıyla SGD, ortalama örneğinde yalnızca ortalamada değil, hemen hemen her çalıştırmada yakınsar. Sabit bir adım bu anlamda yakınsamaz: @eq:sgd-mean-floor gereğince ortalama hata $F > 0$'a yakınsar ve yineleme hareket etmeyi sürdürür.

*Mini yığınlar ve örnekleme.* @eq:sgd-minibatch mini yığın gradyanı, $b$ stokastik gradyanın örneklem ortalamasıdır. İadeli seçimde bunlar bağımsızdır ve @eq:sgd-minibatch-variance içindeki $\sigma^2/b$ varyansı yine bir toplamın varyansıdır. İadesiz seçimde bağımlıdırlar ve her ikilinin kovaryansı negatiftir: $-\sigma^2/(n - 1)$. @eq:sgd-minibatch-without içindeki $(n - b)/(n - 1)$ çarpanı, örnekleme teorisinin sonlu evren düzeltmesidir. P2'nin sözcükleriyle bu gradyanlar, $\nabla f(x)$'in farklı varyanslı yansız kestiricileridir.

*Hemen hemen kesin yakınsama.* Genel bir dışbükey $f$ için @sec:sgd-rates kısmının sınırları ortalamada geçerlidir. Hemen hemen kesin biçim, P3'ün ele aldığı martingalleri gerektirir. $E_k = \lVert x_k - x^* \rVert^2$ olsun. @eq:sgd-bounded koşulunun $\mathbb{E} [ \lVert g_k \rVert^2 \mid i_0, \dots, i_{k-1} ] \le G^2$ koşullu biçimini varsayın. O zaman @eq:sgd-one-step ispatı, ortalamanın yerinde koşullu ortalamayla, şunu verir:
$$ \mathbb{E} \big[ E_{k+1} \,\big|\, i_0, \dots, i_{k-1} \big] \le E_k - 2\alpha_k \big( f(x_k) - f^* \big) + \alpha_k^2 G^2 . $$
Bu türden bir diziye hemen hemen üst martingal (almost supermartingale) denir. H. Robbins ve D. Siegmund'un bir teoremi (1971) şunu söyler: $\sum \alpha_k^2 < \infty$ ise $1$ olasılıkla $E_k$ sayısının bir limiti vardır ve $\sum_k \alpha_k (f(x_k) - f^*) < \infty$ olur. $\sum \alpha_k = \infty$ ile bu, $f(x_k) - f^*$ farkının alt limitinin $0$ olmasını zorunlu kılar. Bunlar @def:sgd-robbins-monro tanımındaki iki Robbins-Monro koşuludur ve daha fazla çalışmayla $x_k$'nin $1$ olasılıkla bir minimum noktasına yakınsadığı gösterilir.
