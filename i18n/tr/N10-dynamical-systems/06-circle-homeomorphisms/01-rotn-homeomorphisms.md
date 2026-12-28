---
title: Çemberin homeomorfizmaları
source: content/N10-dynamical-systems/06-circle-homeomorphisms/01-rotn-homeomorphisms.md
source_hash: "cf7be72b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, çemberin bir dönüşümünün doğruya bir yükseltmesi ve tam sayı olan bir derecesi olduğunu gösterdi. Bu kısım, derecesi $1$ olan homeomorfizmaları inceler. Bunların yükseltmeleri, doğrunun $1$ kadar ötelemeyle değişmeli olan artan dönüşümleridir. Arnold ailesiyle, yani vuruşlarla sürülen bir osilatörün modeliyle tanışırız ve N4'teki Prüfer açısına bir çember dönüşümü olarak bakarız.

## Birinci dereceden yükseltmeler

@sec:orb-circle kısmındaki gösterimi koruyoruz. Çember $\mathbb{S} = \mathbb{R}/\mathbb{Z}$ ve izdüşüm $\pi \colon \mathbb{R} \to \mathbb{S}$ ile verilir. Çemberin sürekli bir $f$ dönüşümünün $\pi \circ F = f \circ \pi$ koşulunu sağlayan bir $F$ yükseltmesi vardır (@prop:orb-lift-exists) ve $F(x + 1) = F(x) + \deg f$ olur (@def:orb-degree). Bir homeomorfizmanın derecesi $1$ ya da $-1$'dir. $x \mapsto -x$ yansımasının derecesi $-1$'dir.

::: definition def:rotn-circle-homeomorphism (Çember homeomorfizması)
Derecesi $1$ olan bir $f \colon \mathbb{S} \to \mathbb{S}$ homeomorfizmasına **çember homeomorfizması** (circle homeomorphism) denir.
:::

Derecenin $1$ olması, $f$'nin yönü koruduğunu söyler: $x$ çemberin etrafında pozitif yönde bir kez dönerken $f(x)$ de bir kez döner. Derecesi $-1$ olan her homeomorfizma, bir çember homeomorfizmasının ardından yapılan bir yansımadır. Bu yüzden bu seçimle az şey kaybederiz. Bu bölümde “çember homeomorfizması” sözleri her zaman $1$ derecesini de içerir. Sonraki lemma yükseltmeleri betimler.

::: lemma lem:rotn-lift (Çember homeomorfizmalarının yükseltmeleri)
1. $F$, bir $f$ çember homeomorfizmasının yükseltmesi olsun. O zaman $F$, $\mathbb{R}$'nin $F(x + 1) = F(x) + 1$ koşulunu sağlayan artan bir homeomorfizmasıdır. Her $n$ ve $m$ tam sayısı için $F^n$ dönüşümü $f^n$'nin bir yükseltmesidir ve $F^n(x + m) = F^n(x) + m$ olur.
2. Tersine, $F \colon \mathbb{R} \to \mathbb{R}$ sürekli ve artan olsun ve $F(x + 1) = F(x) + 1$ koşulunu sağlasın. O zaman $F$ bir çember homeomorfizmasının yükseltmesidir.
:::

::: proof
1. $F(x + 1) = F(x) + 1$ eşitliği, $d = 1$ için @eq:orb-degree eşitliğidir. $F(x) = F(y)$ olsun. O zaman $f(\pi(x)) = f(\pi(y))$ olur, dolayısıyla $\pi(x) = \pi(y)$ ve bir $k$ tam sayısı için $y = x + k$ bulunur. O zaman $F(y) = F(x) + k$ olur, yani $k = 0$. $\mathbb{R}$'nin birebir olan sürekli bir dönüşümü, ara değer teoremine (@thm:intermediate-value) göre kesin monotondur. $F(x + 1) > F(x)$ olduğundan $F$ artandır. $F$, $\pm\infty$'da $\pm\infty$'a ıraksar, bu yüzden örtendir. $F$ monoton ve örten olduğundan tersi süreklidir. $f \circ \pi \circ F^{-1} = \pi \circ F \circ F^{-1} = \pi$ eşitliğinden $\pi \circ F^{-1} = f^{-1} \circ \pi$ elde ederiz, yani $F^{-1}$, $f^{-1}$'in bir yükseltmesidir. Yükseltmelerin bileşkesi, bileşkenin bir yükseltmesidir. Bu da $F^n$ ile ilgili iddiaları tümevarımla verir.
2. $f(\pi(x)) = \pi(F(x))$ olarak tanımlayalım. Her $k$ tam sayısı için $F(x + k) = F(x) + k$ olduğundan bu iyi tanımlıdır. $\pi$ sürekli ve açık olduğundan $f$ süreklidir. $F^{-1}$ dönüşümü $F$ ile aynı özelliklere sahiptir ve aynı biçimde $f$'nin tersini tanımlar. Böylece $f$, yükseltmesi $F$ olan bir homeomorfizmadır ve derecesi $1$'dir.
:::

$f$'nin yükseltmeleri, $k \in \mathbb{Z}$ için $F + k$ biçimindedir. Bir $F$ yükseltmesi ve herhangi bir $n \ge 1$ için $F^n(x) - x$ fonksiyonunun periyodu $1$'dir, çünkü $F^n(x + 1) - (x + 1) = F^n(x) - x$. Bu fonksiyon, $x$ noktasının $n$ adımda doğru üzerinde ne kadar taşındığını ölçer. Bu yüzden ona $F^n$'nin *yer değiştirmesi* (displacement) deriz.

@fig:rotn-lift içindeki resim, $F(x) = x + 0.2 + 0.1 \sin 2\pi x$ yükseltmesini gösteriyor. Grafiği, $x + 0.2$ grafiğinin periyodik bir dalgalanmayla değişmiş hâlidir. $F(x) - x$ yer değiştirmesi değerlerini $[0.1, 0.3]$ aralığında alır. Dönüşüm her noktayı ileri taşır, en az bir turun $0.1$'i, en çok $0.3$'ü kadar.

::: figure fig:rotn-lift {fig=n10-rotn-lift panels=2 width=1.0}
Bir çember homeomorfizması ve yükseltmesi. (a) $[0, 2]$ üzerinde $F(x) = x + 0.2 + 0.1 \sin 2\pi x$ yükseltmesi ve kesik çizgiyle $y = x$ doğrusu. $F'(x) \ge 1 - 0.2\pi = 0.37$ olduğundan artandır ve $F(x + 1) = F(x) + 1$ olur. (b) Çember üzerindeki $f$ dönüşümü, $[0, 1)$ üzerinde $F(x) \bmod 1$ olarak çizilmiştir. $F$'nin $1$'i geçtiği $x = 0.8720$ noktasında tek bir sıçrama vardır.
:::

Yükseltmesi $x + \alpha$ olan her $R_\alpha$ dönmesi bir çember homeomorfizmasıdır. $2\pi |b| \le 1$ olduğunda yükseltmesi $x + a + b \sin 2\pi x$ olan dönüşüm de öyledir. $1 + 2\pi b \cos 2\pi x$ türevi $\ge 0$ olur ve uzunluğu $1$ olan her aralıkta en çok bir noktada sıfırlanır, bu yüzden yükseltme artandır. Türevlenebilir olan ve tersi de türevlenebilir olan bir çember homeomorfizmasına *çember difeomorfizması* (circle diffeomorphism) denir. Yükseltmesi her yerde $F' > 0$ koşulunu sağlar.

## Arnold ailesi

Bir kalp hücresi, bir sarkaçlı saat ya da bir ateş böceği gibi bir osilatör, çevrimini kendi hızıyla dolaşır. $x \in \mathbb{S}$ onun fazı, yani çevrimin tamamladığı kesri olsun. Osilatöre düzenli aralıklarla vurun. İki vuruş arasında faz sabit bir $\omega$ kadar ilerler ve her vuruş, fazı vuruşun geldiği faza bağlı bir miktar kaydırır. Bu durumda vuruş anlarındaki faz bir çember dönüşümünü izler. Kaymanın en basit seçimi $\sin 2\pi x$'in bir katıdır.

::: definition def:rotn-arnold-family (Arnold ailesi)
$\omega \in \mathbb{R}$ ve $0 \le K \le 1$ için $F_{\omega, K}$ şöyle tanımlansın:
$$ F_{\omega, K}(x) = x + \omega + \frac{K}{2\pi} \sin 2\pi x . $$ {#eq:rotn-arnold}
Bu yükseltmelere sahip $f_{\omega, K}$ çember dönüşümleri **Arnold ailesi**ni (Arnold family) oluşturur.
:::

$F_{\omega, K}'(x) = 1 + K \cos 2\pi x$ türevi en az $1 - K \ge 0$'dır. Yalnızca $x \equiv \frac12$ noktalarında ve yalnızca $K = 1$ iken sıfırlanır. Böylece $F_{\omega, K}$ artandır ve @lem:rotn-lift gereğince her $f_{\omega, K}$ bir çember homeomorfizmasıdır. $K < 1$ için türev pozitiftir ve $f_{\omega, K}$ bir difeomorfizmadır. $K = 1$ için ters dönüşüm, $\frac12$'nin görüntüsünde sonsuz eğimli olduğundan türevlenebilir değildir ve $f_{\omega, 1}$ bir homeomorfizmadır, difeomorfizma değildir. $K > 1$ için yükseltme $\frac12$ yakınında azalır ve dönüşüm artık birebir olmaz. $\omega$ sayısı yalnızca $1$ modülünde etkili olur: $f_{\omega + 1, K} = f_{\omega, K}$, yükseltme ise $1$ artar. $K = 0$ için aile, dönmelerin ailesidir.

Osilatör vuruş başına ortalama kaç çevrim tamamlar? Vuruş yokken cevap $\omega$'dır. Vuruş varken cevap, @sec:rotn-rotation-number kısmındaki dönme sayısıdır. @sec:rotn-staircase kısmında bunun, $\omega$'nın bazı aralıklarının tamamında rasyonel bir sayı olduğu gösterilir: osilatör vuruşların ritmine kilitlenir.

## Çember dönüşümü olarak Prüfer açısı

Çember homeomorfizmaları diferansiyel denklemlerden de gelir. $p > 0$ ve $Q$, periyodu $T > 0$ olan sürekli fonksiyonlar olsun. N4'teki @def:strm-pruefer tanımındaki gibi, $(p y')' + Q y = 0$ denkleminin bir çözümünün Prüfer açısını alalım. Bu açı,
$$ \theta' = \frac{\cos^2 \theta}{p(t)} + Q(t) \sin^2 \theta $$
denklemini çözer (@eq:strm-pruefer). Bu denklemin sağ tarafının $\theta$'da periyodu $\pi$, $t$'de periyodu $T$'dir. $\theta(0) = s$ olan çözümün $t = T$ anındaki değerine $\Theta(s)$ diyelim ve $F(x) = \Theta(\pi x)/\pi$ olsun.

Çözümler başlangıç değerlerine sürekli bağlı olduğundan $F$ süreklidir. $F$ artandır: teklik gereğince iki çözüm kesişemez, bu yüzden @lem:strm-angle-comparison içindeki gibi sıralarını korurlar. $\theta$ denklemi çözdüğünde $\theta + \pi$ da çözer, dolayısıyla $\Theta(s + \pi) = \Theta(s) + \pi$ ve $F(x + 1) = F(x) + 1$ olur. @lem:rotn-lift gereğince $F$, bir çember homeomorfizmasının yükseltmesidir. Bu, denklemin *Prüfer dönüşümü*dür (Prüfer map). Katsayıların periyodu $T$ olduğundan $F^n$ yinelemesi $\theta(0)/\pi$ değerini $\theta(nT)/\pi$ değerine götürür. N4'e göre $y$ çözümü ancak ve ancak $\theta$ açısı $\pi$'nin bir katını geçiyorsa sıfırlanır ve açı bu düzeylerin her birini yukarı doğru ve bir kez geçer. Böylece $y$'nin $(0, nT]$ içindeki sıfırlarının sayısı, $(\theta(nT) - \theta(0))/\pi = F^n(x) - x$ değerinden en çok $1$ farklıdır. Prüfer dönüşümü çözümlerin salınımlarını sayar ve @exr:rotn-pruefer-zeros alıştırmasında bu, periyot başına ortalama sıfır sayısına dönüştürülür.

::: check chk:rotn-homeomorphisms
1. $x + \frac12 \sin 2\pi x$, $x + \frac{1}{2\pi} \cos 2\pi x$ ve $2x$ yükseltmelerinden hangileri çember homeomorfizmalarına aittir?
2. $F$, bir çember homeomorfizmasının $F(0) = 0.3$ olan bir yükseltmesi olsun. $F(2)$ ve $F^{-1}(1.3)$ kaçtır?
3. Arnold ailesinin $f_{\omega, 1}$ dönüşümü hangi $\omega$ için $0$'ı $0$'a gönderir?
:::
