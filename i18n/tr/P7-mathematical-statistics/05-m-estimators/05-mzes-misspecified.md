---
title: Model yanlış olduğunda
source: content/P7-mathematical-statistics/05-m-estimators/05-mzes-misspecified.md
source_hash: "d14a1d83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verinin dağılımının modele ait olması gerekmez. O zaman en çok olabilirlik neyi kestirir ve hangi standart hata doğrudur?

## Modelin en yakın dağılımı

Gerçek $P$ dağılımı $P_\theta$'ların hiçbiri değilse $\{P_\theta : \theta \in \Theta\}$ ailesine, veri için bir **yanlış belirlenmiş model** (misspecified model) denir. $P$'nin bir $p$ yoğunluğu olsun ve $P \ln p$ sonlu olsun. O zaman $P \ln p_\theta = P \ln p - D(P \Vert P_\theta)$ olur. Demek ki en çok olabilirliğin hedefi, modelin, gerçek dağılımın kendisine göre [[relative-entropy|göreli entropisini]] en küçük yapan dağılımıdır. $\theta \mapsto P \ln p_\theta$'nın tam olarak bir $\theta_0$ maksimum noktası varsa ona **sözde gerçek parametre** (pseudo-true parameter) deriz. Varlığı ve tekliği varsayımdır.

Yukarıdaki teoremler doğru bir modele ihtiyaç duymaz. Koşulları altında kestirici $\theta_0$'a yakınsar ve $V = - P \dot s_{\theta_0}$ ile $S = P s_{\theta_0} s_{\theta_0}^{\mathsf T}$ olmak üzere $\sqrt n \, (\hat\theta_n - \theta_0) \Rightarrow N(0, V^{-1} S V^{-1})$ olur. İki ortalama da $P$ altındadır ve genel olarak $V \ne S$'dir. Olağan standart hatalar yalnızca $V^{-1}$'i ya da yalnızca $S^{-1}$'i kullanır ve fazla küçük ya da fazla büyük olabilir. Halbert White, sandviçi doğrusal regresyon için inceledi [@white1980].

::: proposition prop:mzes-sandwich-consistent (Sandviçin tutarlı bir kestirimi) {lean="none: Mathlib has no asymptotic theory of estimators"}
$\psi_\theta$, $\theta_0$'da klasik koşulları sağlasın ve bir $\delta > 0$ için $P \sup \{ \lvert \psi_\theta \rvert^2 : \lvert \theta - \theta_0 \rvert \le \delta \} < \infty$ olsun. Olasılıkta $\hat\theta_n \to \theta_0$ olsun ve şunları alalım:
$$ \hat V = - P_n \dot\psi_{\hat\theta_n} , \qquad \hat S = P_n \psi_{\hat\theta_n} \psi_{\hat\theta_n}^{\mathsf T} . $$ {#eq:mzes-hats}
O zaman olasılıkta $\hat V^{-1} \hat S \hat V^{-\mathsf T} \to V^{-1} S V^{-\mathsf T}$ olur.
:::

::: proof
@eq:mzes-local-lln limitini iki kez kullanırız. $f_\theta = \dot\psi_\theta$ için $\hat V \to V$ verir. $f_\theta = \psi_\theta \psi_\theta^{\mathsf T}$'nin normu $\lvert \psi_\theta \rvert^2$'dir, bu yüzden ek varsayım tam da gereken sınırdır ve $\hat S \to S$ olur. $V$ tersinir olduğundan çarpım, $(V, S)$ yakınında $\hat V$ ve $\hat S$'nin sürekli bir fonksiyonudur.
:::

$\hat c_j$, bu kestirimin, limiti pozitif olan, $j$. köşegen elemanı olsun. O zaman $\hat\theta_{n,j} \pm 1.96 \sqrt{\hat c_j / n}$ aralığı, model doğru da olsa yanlış da olsa, $\theta_{0,j}$'yi $0.95$'e giden bir olasılıkla içerir.

::: example ex:mzes-gamma (Gama verisi için üstel bir model)
Model, $X$'in yoğunluğunun $(0, \infty)$ üzerinde $\frac1\theta e^{-x/\theta}$ olduğunu söyler. Gerçekte $X$'in, şekil parametresi $2$ ve ortalaması $\theta_0$ olan bir gama dağılımı vardır, dolayısıyla varyansı $\theta_0^2/2$'dir. Skor $s_\theta(x) = (x - \theta)/\theta^2$, kestirici $\bar X$ ve hedef $\theta_0$'dır. Burada $V = \theta_0^{-2}$ ve $S = \theta_0^{-4} \cdot \theta_0^2/2$'dir, dolayısıyla $V^{-1} S V^{-1} = \theta_0^2/2$ olur. Model, varyansın $V^{-1} = \theta_0^2$, yani doğrusunun iki katı olduğunu ileri sürer. Bu yüzden olağan aralık fazla uzundur. Limitte $\theta_0$'ı $2 \Phi(1.96 \sqrt 2) - 1 = 0.994$ olasılıkla içerir. @fig:mzes-wrong-model $\theta_0 = 1$ için en yakın dağılımı gösterir.
:::

::: figure fig:mzes-wrong-model {fig=p7-mzes-wrong-model width=0.95 panels=2}
En yakın üstel dağılım. (a) Şekil parametresi $2$ ve ortalaması $1$ olan gama dağılımının yoğunluğu (düz çizgi) ve ortalaması $1$ olan üstel dağılımın yoğunluğu (kesikli). (b) Bu gama dağılımının, ortalaması $\theta$ olan üstel dağılıma göre $D(P \Vert P_\theta)$ göreli entropisi. En küçük değeri $\theta = 1$'de $0.116$'dır.
:::

## Yalnızca ortalama doğru olmalıdır

Genelleştirilmiş bir doğrusal modelde, bir $x \in \mathbb{R}^k$ vektörü verildiğinde $y$ yanıtının dağılımı, $\eta = x^{\mathsf T} \beta$ ve $T(y) = y$ olan bir üstel aileye aittir. Ortalaması $A'(\eta)$ ve varyansı $A''(\eta)$'dır (@thm:smod-cumulants). Skor şudur:
$$ \psi_\beta(x, y) = \big( y - A'(x^{\mathsf T} \beta) \big) \, x . $$ {#eq:mzes-glm}
Şimdi aileyi unutun ve denklemi koruyun. $(x_i, y_i)$ çiftleri bağımsız ve aynı dağılımlı olsun ve yalnızca koşullu ortalamanın doğru olduğunu varsayın: $E(y \mid x) = A'(x^{\mathsf T} \beta_0)$. O zaman $P \psi_{\beta_0} = 0$'dır. Klasik koşullar altında, $\beta_0$ yakınındaki sıfırların normal bir limit dağılımı vardır; bunun sandviçi $V = E \, A''(x^{\mathsf T} \beta_0) \, x x^{\mathsf T}$ ve $S = E \operatorname{Var}(y \mid x) \, x x^{\mathsf T}$ ile kurulur. Modelin varyansı da doğruysa bu iki matris eşittir. Poisson regresyonu için $A(\eta) = e^\eta$'dır, bu yüzden model varyansın ortalamaya eşit olduğunu ileri sürer. Sayımların değişkenliği sık sık bundan büyüktür. Kestirim tutarlı kalır, ama olağan standart hata fazla küçüktür.

::: example ex:mzes-breaks (Çözgü ipliğinin kopmaları)
Gerilimi düşük $18$ ve gerilimi yüksek $18$ dokuma tezgâhında çözgü ipliğinin kopmaları sayılmıştır [@tippett1950]. Ortalamalar $36.39$ ve $21.67$'dir; varyanslar, $270.5$ ve $69.8$, bunların çok üstündedir. Düşük gerilim için $z = 0$ ve yüksek gerilim için $z = 1$ olmak üzere $x = (1, z)$ olsun. Poisson regresyonunun ikinci katsayısı $\hat\beta_2 = \ln \frac{21.67}{36.39} = -0.518$'dir. Olağan standart hata $0.064$'tür, sandviç ise $0.136$ verir. Sandviçle, ortalamaların oranı için aralık $e^{-0.518 \pm 1.96 \cdot 0.136}$, yani yaklaşık $(0.456, 0.777)$'dir. Her grupta, iki yün türünün her birinden $9$ tezgâh vardır; bunu burada göz ardı ediyoruz. Gerilim rastgele değildi, seçilmişti, ama sandviç aynıdır.
:::

Veriler gruplar hâlinde geliyorsa, örneğin bir hastanın birkaç ziyareti, bir grup bir gözlemdir. $n$ grupların sayısı olsun ve $\psi_\beta$, @eq:mzes-glm ifadesinin grubun üyeleri üzerinden toplamı olsun. Her üyenin ortalaması doğruysa yine $P \psi_{\beta_0} = 0$'dır. $S$ matrisi bir grubun içindeki bütün kovaryansları içerir ve bunları kimsenin modellemesi gerekmez. Grupların sayısı büyük olmalıdır.

::: check chk:mzes-misspecified
1. $N(\mu, 4)$'ten gelen verilere $N(\theta, 1)$ modeli uyduruluyor. $V$'yi, $S$'yi ve sandviçi bulun.
2. Sayımlar Poisson değişkenleri olsaydı @ex:mzes-breaks içindeki iki standart hatadan hangisi doğru olurdu?
3. Bir çalışmada, her birinde $400$ öğrenci olan $3$ okul vardır. Grupları okullar olan sandviç neden güvenilir değildir?
:::
