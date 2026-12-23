---
title: "Gezintiler"
source: content/P4-stochastic-processes/02-countable-chains/03-cmc-excursions.md
source_hash: "528687f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'ten başlayan kalıcı bir zincir $x$'e tekrar tekrar geri döner. Dönüşler yolu parçalara böler ve her parça $x$'te başlar ve $x$'e bir sonraki ziyaretten bir adım önce biter. Güçlü Markov özelliği gereğince her parça kendinden önceki parçaları unutur. Dolayısıyla parçalar bağımsızdır, dağılımları aynıdır ve bağımsız değişkenlerin toplamları için limit teoremleri onlara uygulanır. Bölümün aracı budur. Bölüm 7 onu yenileme süreçleri için yeniden kullanır.

::: definition def:cmc-excursion (Zincirin gezintisi)
$x$, $S$ üzerindeki bir zincirin kalıcı bir durumu ve $0 = \tau_x^{(0)} < \tau_x^{(1)} < \cdots$, $\mathbb{P}_x$ altında $x$'e ziyaretlerin zamanları olsun (@def:cmc-return-time). $k \ge 1$ için, $x$'ten $k$-inci gezinti, yani bir **zincirin gezintisi** (excursion of a chain), şu sonlu dizidir:
$$ E_k = \big(X_{\tau_x^{(k-1)}}, X_{\tau_x^{(k-1)} + 1}, \ldots, X_{\tau_x^{(k)} - 1}\big) , $$ {#eq:cmc-excursion}
$L_k = \tau_x^{(k)} - \tau_x^{(k-1)}$ ise onun uzunluğudur.
:::

::: lean def:cmc-excursion
:::

Her gezinti $x$'te başlar ve $x$'i yeniden ziyaret etmez. Değerlerini, durumların sonlu dizilerinin $W$ kümesinde alır ve bu küme sayılabilirdir. Dolayısıyla her $E_k$, sayılabilir bir kümenin bir rastgele elemanıdır ve dağılımı bir olasılık listesidir. $x$ kalıcı olduğundan bütün $\tau_x^{(k)}$ zamanları $1$ olasılıkla sonludur (@prop:markov-returns-geometric), dolayısıyla bütün gezintiler tanımlıdır. @fig:cmc-excursions içindeki resim, yansıtılmış yürüyüşün bir yolunu $0$'dan gezintilerine böler.

::: figure fig:cmc-excursions {fig=p4-cmc-excursions width=1.0 panels=2}
$p = 0.4$ olan ve $0$'dan başlayan yansıtılmış yürüyüş, numpy tohumu $3$ ile. (a) İlk $120$ adım; $0$'dan gezintiler sırayla gölgelenmiştir. Uzunluğu $1$ olan bir gezinti, $0$'dan $0$'a bir adımdır. (b) Tek bir yolun ilk $20\,000$ gezintisinin uzunluklarının sıklıkları (çubuklar) ve uzunluğun dağılımı (noktalar). İkisi en çok $0.01$ kadar farklıdır.
:::

::: proposition prop:cmc-excursions-iid (Gezintiler bağımsız ve aynı dağılımlıdır) {lean="none: the proof needs the strong Markov property for chains, which Mathlib does not have"}
$x$ kalıcı bir durum olsun. $\mathbb{P}_x$ altında $x$'ten $E_1, E_2, \ldots$ gezintileri bağımsızdır ve hepsinin dağılımı $E_1$'inkidir. Özel olarak $L_1, L_2, \ldots$ uzunlukları bağımsız ve aynı dağılımlıdır; dağılımları $\tau_x^+$'nınkidir.
:::

::: proof
$T_k = \tau_x^{(k)}$ yazın. Her $T_k$ bir durma zamanıdır, çünkü $\{T_k = n\}$ olayına $X_1, \ldots, X_n$ arasında $x$'e yapılan ziyaretlerin sayısı karar verir. $k \ge 1$'i ve $W$'deki $w_1, \ldots, w_{k+1}$ sonlu dizilerini sabitleyin. $E_1, \ldots, E_k$ gezintileri $X_0, \ldots, X_{T_k}$'nin fonksiyonlarıdır, dolayısıyla $A = \{E_1 = w_1, \ldots, E_k = w_k\}$ olayı $\mathcal{F}_{T_k}$'dedir. $E_{k+1}$ gezintisi, $X \circ \theta_{T_k}$ yolunun ilk gezintisidir, yani $E_{k+1} = E_1 \circ \theta_{T_k}$'dir. $\{T_k < \infty\}$ üzerinde $X_{T_k} = x$'tir. Güçlü Markov özelliği (@thm:mkv-strong-markov), $F = \mathbf{1}_{\{E_1 = w_{k+1}\}}$ ile,
$$ \mathbb{P}_x(A \cap \{E_{k+1} = w_{k+1}\}) = \mathbb{P}_x(A) \, \mathbb{P}_x(E_1 = w_{k+1}) , $$
eşitliğini verir, çünkü hemen hemen kesin olarak $T_k < \infty$'dur. $k$ üzerinden tümevarımla, bütün $k$'ler ve bütün $w_j$'ler için
$$ \mathbb{P}_x(E_1 = w_1, \ldots, E_k = w_k) = \prod_{j=1}^{k} \mathbb{P}_x(E_1 = w_j) $$
elde edilir. Bu, ortak dağılımları $E_1$'inki olan $E_1, \ldots, E_k$'nin bağımsızlığıdır. $L_k$ uzunluğu $E_k$'nin bir fonksiyonudur ve $L_1 = \tau_x^+$'dır.
:::

::: example ex:cmc-rain-excursions (Yağışlı bir günden gezintiler)
@eq:cmc-rain-chain yağmur zincirinde, yağışlı durumdan bir gezintinin uzunluğu, sonraki gün yağışlıysa, $1 - b$ olasılıkla, $1$'dir. Öteki durumda gezinti, bir yağışlı gün ve ardından gelen bir kuru dönemdir; kuru dönemin uzunluğu geometriktir ve ortalaması $1/a$'dır. Dolayısıyla
$$ m_{\text{yağışlı}} = \mathbb{E}_{\text{yağışlı}}[\tau_{\text{yağışlı}}^+] = (1 - b) + b \Big(1 + \frac1a\Big) = 1 + \frac{b}{a} = \frac{1343}{269} \approx 4.993 . $$
Bu, @eq:cmc-rain-wet gereğince $1/\pi(1)$'dir. Kayıtta aynı kıştaki birbirini izleyen yağışlı günlerin $506$ ikilisi vardır. Bunların $265$'inde aralık $1$ gündür; bu $0.524$ oranıdır, zincirdeki değer ise $1 - b = 0.5$'tir. Ortalama aralık $4.42$ gündür. @ex:cmc-rain-spells içindeki kuru dönemlerde olduğu gibi, bir kışın sonunu aşan aralıklar kaybolur ve bunlar uzun olanlardır.
:::

@eq:cmc-reflected-walk yansıtılmış yürüyüşü için, yürüyüş $0$'da kalırsa, $1 - p$ olasılıkla, $0$'dan bir gezintinin uzunluğu $1$'dir. Öteki durumda yürüyüş $1$'e adım atar ve gezintinin uzunluğu, $1$ artı yürüyüşün $1$'den $0$'a inmek için ihtiyaç duyduğu zamandır. $p < \frac12$ için bu zamanın ortalaması, $\mathbb{Z}$ üzerindeki adımları $\pm 1$ olan yürüyüşe uygulanan Wald özdeşliği (@thm:mart-wald) gereğince, $1/(1 - 2p)$'dir. Wald özdeşliği bu zamanın ortalamasının sonlu olmasına ihtiyaç duyar ve @exr:cmc-descent bunu ispatlar. Dolayısıyla
$$ m_0 = (1 - p) + p \Big(1 + \frac{1}{1 - 2p}\Big) = \frac{1 - p}{1 - 2p} , $$ {#eq:cmc-reflected-m0}
bu da $p = 0.4$ için $3$'tür.

::: pitfall pit:cmc-first-excursion (Başka bir durumdan başlayan bir yolun ilk parçası)
Zincir indirgenemez ve kalıcı olsun. $\mu \ne \delta_x$ ile $\mathbb{P}_\mu$ altında, yolun $x$'e ilk ziyaretten önceki parçası $x$'ten bir gezinti değildir ve dağılımı $E_1$'inkinden farklıdır. O ziyaretten sonraki parçalar, $\tau_x$ zamanındaki güçlü Markov özelliği gereğince, $x$'ten bağımsız ve aynı dağılımlı gezintilerdir ve ilk parçadan bağımsızdırlar. Parçalar için limit teoremleri ilk parçayı ayrı ele almalıdır. @thm:cmc-ergodic teoreminin ispatında onun uzunluğu sonludur, dolayısıyla hiçbir ortalamanın limitini değiştirmez.
:::

@prop:cmc-excursions-iid önermesinin ilk kullanımı ziyaretleri sayar. $V_x(n) = \sum_{k=0}^{n-1} \mathbf{1}_{\{X_k = x\}}$, $n$ anından önce $x$'e yapılan ziyaretlerin sayısı olsun. $\mathbb{P}_x$ altında $\tau_x^{(k)} = L_1 + \cdots + L_k$ zamanları, ortalaması $[1, \infty]$'daki $m_x$ olan bağımsız ve aynı dağılımlı uzunlukların toplamlarıdır. Ortalaması sonlu olan bağımsız ve aynı dağılımlı değişkenler için güçlü yasa (@prop:slaw-iid-truncation) gereğince, $m_x = \infty$ olduğunda ise @prop:slaw-infinite-mean gereğince, hemen hemen kesin olarak $\tau_x^{(k)} / k \to m_x$'tir. $n$ anından önceki ziyaretler, $\tau_x^{(k)} < n$ zamanlarındakilerdir, dolayısıyla $\tau_x^{(V_x(n) - 1)} < n \le \tau_x^{(V_x(n))}$'dir. Sonsuza giden $V_x(n)$'ye bölün ve $n \to \infty$ alın. O zaman
$$ \frac{V_x(n)}{n} \to \frac{1}{m_x} \quad \mathbb{P}_x\text{-hemen hemen kesin olarak} , $$ {#eq:cmc-visit-fraction}
burada $1/\infty = 0$'dır. Demek ki kalıcı bir durum, ancak ve ancak ortalama dönüş zamanı sonluysa zamanın pozitif bir oranında ziyaret edilir.

::: check chk:cmc-excursions
1. Yağmur zinciri için, kuru durumdan bir gezintinin uzunluğunun dağılımını bulun ve ortalamasının $1/\pi(0) = 1343/1074$ olduğunu kontrol edin.
2. Yağmur zincirinin kuru dönemlerinin uzunluklarının dizisi bağımsız ve aynı dağılımlı mıdır? Bu dönemler hangi gezintilerin parçalarıdır?
3. @prop:cmc-excursions-iid önermesinin ispatı neden $x$'in kalıcı olmasına ihtiyaç duyar?
:::
