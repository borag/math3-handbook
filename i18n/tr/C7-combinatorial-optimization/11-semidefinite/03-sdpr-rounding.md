---
title: Rastgele bir düzlem
source: content/C7-combinatorial-optimization/11-semidefinite/03-sdpr-rounding.md
source_hash: "c6859e6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki iki birim vektörün arasındaki açı 60 derecedir. Merkezden rastgele bir yönde bir doğru geçiririz. Doğru iki ucu ne zaman ayırır? Ancak ve ancak aralarındaki açının içinden geçerse. Doğruyu 180 derece döndürürsek bu, bunun 60 derecesi boyunca olur, dolayısıyla olasılık $\frac{60}{180} = \frac13$'tür.

Daha çok boyutta doğrunun rolünü merkezden geçen bir düzlem, yani bir $g \neq 0$ vektörü için $\{ z : g \cdot z = 0 \}$ kümesi üstlenir. Ona hiperdüzlem denir. $g$'yi rastgele seçin ve $i$'ye $g \cdot v_i$'nin işaretini verin; burada 0 artı sayılır. Buna **rastgele hiperdüzlemle yuvarlama** (random hyperplane rounding) denir. Bize hiçbir yönü yeğlemeyen $g$ vektörleri gerekir.

## Yeğlediği bir yön olmayan bir vektör

$g = (g_1, \dots, g_r)$'yi bağımsız standart normal sayılarla doldurun. Bunların ikisi için ortak yoğunluk şudur:
$$ \frac{1}{\sqrt{2\pi}} e^{-a^2/2} \cdot \frac{1}{\sqrt{2\pi}} e^{-b^2/2} = \frac{1}{2\pi} e^{-(a^2 + b^2)/2} . $$ {#eq:sdpr-density}
Yoğunluk yalnızca orijine uzaklığa bağlıdır. Bu yüzden düzlemin bir dönmesi onu değiştirmez. $[-1, 1]$ üzerinde düzgün dağılımlı sayılar bir karenin köşelerini yeğlerdi. @fig:sdpr-plane iki vektörü ve aralarındaki rastgele bir düzlemi gösterir.

::: figure fig:sdpr-plane {fig=c7-sdpr-plane width=0.9}
(a) Rastgele bir düzlem ve $g$ normal vektörü $u$'yu $v$'den ayırır. (b) $u$ ile $v$'nin düzlemindeki görünüş. $g$'nin izdüşümünün, çember üzerinde düzgün dağılımlı bir $\varphi$ yönü vardır. Bu yön, uzunluğu $\theta$ olan iki koyu yaydan birindeyse $g \cdot u$ ile $g \cdot v$'nin işaretleri farklıdır.
:::

::: lemma lem:sdpr-angle (Belirleyen açıdır) {lean="none: Mathlib has InnerProductGeometry.angle, but no statement about the signs of a normal random vector"}
$u, v \in \mathbb{R}^r$, aralarındaki açı $\theta \in [0, \pi]$, yani $\cos \theta = u \cdot v$ olan birim vektörler olsun. $g \in \mathbb{R}^r$'nin elemanları bağımsız standart normal sayılar olsun. O zaman $g \cdot u$ ve $g \cdot v$, 1 olasılıkla 0'dan farklıdır ve işaretleri $\frac{\theta}{\pi}$ olasılıkla farklıdır.
:::

::: proof
*Döndürme.* Uzayı, $u$ ve $v$ basit bir konuma gelene kadar döndürürüz. $i, j$ koordinatlarının düzlemindeki bir dönme $(g_i, g_j)$'nin yerine, @thm:jd-change-of-variables gereğince, ortak yoğunluğu aynı @eq:sdpr-density yoğunluğu olan bir ikili koyar. Demek ki yeni ikili yine bağımsız ve standart normaldir (@thm:independence-product-density). Yalnızca $g_i$ ve $g_j$'den hesaplanır, dolayısıyla öbür koordinatlardan bağımsızdır. $g$, $u$ ve $v$'yi birlikte döndürürsek $g \cdot u$ ve $g \cdot v$ iç çarpımları aynı kalır.

$r \ge 2$ olsun. Bir dönme, bir $(a, b)$ ikilisini $(\sqrt{a^2 + b^2}, 0)$'a çevirebilir. Demek ki $k = 2, \dots, r$ için $1, k$ koordinatlarının dönmeleri $u = (1, 0, \dots, 0)$ yapar. Sonra $k = 3, \dots, r$ için $2, k$ koordinatlarının dönmeleri $u$'yu yerinden oynatmaz ve $v = (\cos\theta, \pm\sin\theta, 0, \dots, 0)$ yapar. İşaret eksiyse $g_2$'nin yerine $-g_2$'yi ve $v$'nin ikinci elemanının yerine onun ters işaretlisini koyun. Bu hiçbir iç çarpımı değiştirmez ve $-g_2$ de standart normaldir.

*İki boyut.* Şimdi $g \cdot u = g_1$ ve $g \cdot v = g_1 \cos\theta + g_2 \sin\theta$'dır. Kutupsal koordinatlarda $R > 0$ olmak üzere $(g_1, g_2) = R \, (\cos\varphi, \sin\varphi)$'dir ve $\varphi$ açısı $(0, 2\pi)$ üzerinde düzgün dağılımlıdır (@ex:jd-polar-normal). Buna göre $g \cdot u = R \cos \varphi$ ve $g \cdot v = R \cos(\varphi - \theta)$'dır. Her biri yalnızca iki $\varphi$ açısı için 0'dır ve bunların olasılığı 0'dır. Birinci sayı, 0 yönünün çevresindeki yarım çemberde, ikincisi $\theta$ yönünün çevresindeki yarım çemberde pozitiftir. İki yarım çember, uzunluğu $\theta$ olan iki yayda farklıdır, bkz. @fig:sdpr-plane. Demek ki işaretler $\frac{2\theta}{2\pi} = \frac\theta\pi$ olasılıkla farklıdır. Bu, $\theta = 0$ ve $\theta = \pi$ için de geçerlidir. $r = 1$ ise $u$ ve $v$, $1$ ya da $-1$'dir. $g = 0$ olmadıkça iki işaret $\theta = 0$ için her zaman eşit, $\theta = \pi$ için her zaman farklıdır.
:::

## Algoritma

::: algorithm alg:sdpr-goemans-williamson (Goemans ve Williamson)
**Girdi.** Ağırlıkları $w \ge 0$ olan bir çizge.

**Çıktı.** Bir $\delta(U)$ kesimi.

1. @eq:sdpr-cut-program programını çözün. Bir $v_1, \dots, v_n \in \mathbb{R}^r$ çözümü alın.
2. Elemanları bağımsız standart normal olan bir $g \in \mathbb{R}^r$ seçin.
3. $U = \{ i : g \cdot v_i \ge 0 \}$ için $\delta(U)$'yu döndürün.
:::

Program 2 ve 3 numaralı adımları birkaç kez yapar ve en iyi kesimi saklar. `Side` fonksiyonu $U$'yu hesaplar.

```go file=examples/C7/maxcut/rounding.go region=random-plane
for range planes {
    g := RandomVector(len(v[0]), rng)
    side := Side(v, g)
    cuts = append(cuts, Cut(edges, side))
    if best == nil || Cut(edges, side) > Cut(edges, best) {
        best = side
    }
}
```

Artık her ayrıt için iki sayımız var. Program, açısı $\theta$ olan bir ayrıt için $\frac12 (1 - \cos\theta)$ sayar, rastgele düzlem ise onu $\frac\theta\pi$ olasılıkla ayırır. Bir ayrıtta ne kadar kaybedebiliriz? En kötü oranın bir adı vardır:
$$ \alpha_{\mathrm{GW}} = \min_{0 < \theta \le \pi} \frac{\theta / \pi}{(1 - \cos\theta)/2} > 0.87856 . $$ {#eq:sdpr-alpha}
Minimum vardır, çünkü oran süreklidir ve $\theta \to 0$ için sonsuza gider. @prop:sdpr-constant onu hesaplar.

::: theorem thm:sdpr-goemans-williamson (Goemans ve Williamson) {lean="none: Mathlib has no approximation algorithms; the parts are @lem:sdpr-angle and @prop:sdpr-constant"}
$w \ge 0$, bir çizgenin ayrıtlarındaki ağırlıklar olsun ve $v_1, \dots, v_n$, @eq:sdpr-cut-program programındaki değeri $Z = \sum_{ij} w_{ij} \frac12 (1 - v_i \cdot v_j)$ olan birim vektörler olsun. O zaman rastgele hiperdüzlemle yuvarlama, beklenen ağırlığı şu olan bir kesim verir:
$$ \mathbb{E}[w(\delta(U))] = \sum_{ij} w_{ij} \frac{\theta_{ij}}{\pi} \ge \alpha_{\mathrm{GW}} \, Z , \qquad \theta_{ij} = \arccos(v_i \cdot v_j) . $$
Programın optimal bir çözümü için bu en az $\alpha_{\mathrm{GW}} \operatorname{sdp}(G, w) \ge \alpha_{\mathrm{GW}} \operatorname{opt}$'tur.
:::

::: proof
Kesimin ağırlığı, $w_{ij}$'lerin ayrılan ayrıtlar üzerinden toplamıdır. @lem:sdpr-angle gereğince $ij$ ayrıtı $\frac{\theta_{ij}}{\pi}$ olasılıkla ayrılır. Bir toplamın beklenen değeri, beklenen değerlerin toplamıdır (@thm:linearity-expectation) ve bu, eşitliği verir. Farklı ayrıtların olaylarının bağımsız olması gerekmez.

@eq:sdpr-alpha gereğince $0 < \theta \le \pi$ için $\frac{\theta}{\pi} \ge \alpha_{\mathrm{GW}} \frac{1 - \cos\theta}{2}$'dir. $\theta = 0$ için iki yan da 0'dır. $w_{ij} \ge 0$ ile çarpın ve bütün ayrıtlar üzerinden toplayın. Son cümle $\operatorname{opt} \le \operatorname{sdp}(G, w)$'den çıkar.
:::

Teorem kesimi yalnızca optimumla değil, programın değeriyle karşılaştırır. Demek ki sınır da iyidir: $\operatorname{opt} \ge \mathbb{E}[w(\delta(U))]$ eşitsizliğinden şunu elde ederiz:
$$ \alpha_{\mathrm{GW}} \operatorname{sdp}(G, w) \le \operatorname{opt} \le \operatorname{sdp}(G, w) . $$ {#eq:sdpr-sandwich}

::: example ex:sdpr-pentagon (Beş köşeli döngü)
@fig:sdpr-opening içindeki vektörleri alın. Beş açının hepsi $\frac{4\pi}{5}$'tir. Beklenen kesim $5 \cdot \frac45 = 4$, programın değeri ise $5 \cdot \frac12 (1 - \cos \frac{4\pi}{5}) = 4.5225\ldots$'tir. Oran $0.88445\ldots$'tir ve $\alpha_{\mathrm{GW}}$'nin biraz üstündedir.
:::

::: pitfall pit:sdpr-negative (Negatif ağırlıklar)
İspat bir eşitsizliği $w_{ij}$ ile çarpar, dolayısıyla $w_{ij} \ge 0$ gerekir. $w_{12} = 1$ ve $w_{13} = w_{23} = -1$ olan bir üçgen alın. 1 ile 2 ayrılırsa 3 bunların birinden ayrılır ve kesimin ağırlığı 0 olur. Öbür bütün kesimlerin ağırlığı en çok 0'dır. Şimdi $v_3$ düzlemde bir birim vektör olsun ve $v_1$ ile $v_2$ için onu 60 derece sola ve sağa döndürün. Değer $\frac34 - \frac14 - \frac14 = \frac14$'tür. Demek ki $\operatorname{opt} = 0$ ve $\operatorname{sdp}(G, w) \ge \frac14$'tür ve $\alpha_{\mathrm{GW}}$'nin yerinde hiçbir pozitif sabit duramaz.
:::

## Bir çalıştırma ve çok sayıda çalıştırma

Teorem bir ortalamadan söz eder. Tek bir çalıştırma ne vaat eder? $W = \sum_{ij} w_{ij}$ toplam ağırlık olsun, $W > 0$ olsun ve $m$, kesimin beklenen ağırlığı olsun. @eq:sdpr-coin gereğince $\operatorname{opt} \ge \frac12 W$'dir, dolayısıyla $m \ge \frac12 \alpha_{\mathrm{GW}} W > 0.43 \, W$'dir. Eksik kalan $W - w(\delta(U))$ ağırlığı en az 0'dır. Markov eşitsizliği (@thm:markov-inequality) gereğince, $0 < \varepsilon \le 1$ için bir çalıştırmanın $(1 - \varepsilon) m$'nin altında kalma olasılığı en çok şudur:
$$ \frac{W - m}{W - (1 - \varepsilon) m} = 1 - \frac{\varepsilon m}{W - (1 - \varepsilon) m} \le 1 - 0.43 \, \varepsilon . $$ {#eq:sdpr-runs}
Demek ki $\varepsilon = 0.01$ ile 1000 bağımsız çalıştırmanın hepsi en çok $0.9957^{1000} < 0.014$ olasılıkla başarısız olur. Uygulamada birkaç çalıştırma yeter. @exr:sdpr-derandomize, rastgele düzlemin yerine nasıl bir hesap konacağını gösterir.

Gerçek koordinatlı rastgele bir düzlem bir idealdir. Bir makinede sonlu sayıda basamağı olan sözde rastgele sayılar vardır. Bir yuvarlama hatası $i$'yi yalnızca $g \cdot v_i$ 0'a yakınsa yanlış tarafa koyabilir ve $\lvert g \cdot v_i \rvert \le 10^{-10}$ olmasının olasılığı $10^{-10}$'un altındadır. Bu hatayı bu bölümün teoremlerinde hesaba katmıyoruz.

::: check chk:sdpr-rounding
1. İki vektörün iç çarpımı 0'dır. Program aralarındaki bir ayrıt için ne kadar sayar ve rastgele bir düzlemin onları ayırma olasılığı nedir?
2. İki parçalı bir çizgede programın, bir $e$ birim vektörü için $v_i = \pm e$ olan bir optimal çözümü vardır. @alg:sdpr-goemans-williamson bu çözüm için ne döndürür?
3. Bir çözümün bütün vektörleri eşittir. Hangi kesim çıkar ve bu neden teoremle çelişmez?
4. Hangi $\theta \in (0, \pi]$ açısı için program ve düzlem aynı sayıyı sayar?
:::
