---
title: "Destek vektör makineleri"
source: content/C5-data-analysis/11-kernel-methods/05-krn-svm.md
source_hash: "6fb4e591"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

C4 destek vektör makinesini, $y_i \in \{-1, +1\}$ etiketli $x_i \in \mathbb{R}^p$ noktaları (orada $a_i$) için türetti. Onun @eq:ldual-soft-margin yumuşak marjin problemi, $y_i (\langle w, x_i \rangle + \beta) \ge 1 - \xi_i$ ve $\xi \ge 0$ kısıtlarıyla $\frac12 \lVert w \rVert^2 + C \sum_i \xi_i$ ifadesini minimize eder. Duali, $0 \le \lambda_i \le C$ kutusuyla @eq:ldual-svm-dual problemidir (@prop:ldual-svm-dual) ve @alg:ldual-svm-coordinate duali her seferinde iki çarpanı değiştirerek çözer. Bu kısım yöntemi bir RKHS'ye taşır ve çekirdeğin yalnızca Gram matrisi aracılığıyla girdiğini ispatlar.

## Menteşe kaybı

Bir $g = f + \beta$ sınıflandırıcısı $x$'in etiketini $g(x)$'in işaretiyle öngörür. Etiketli bir $(x, y)$ noktasındaki *marjini* $m = y \, g(x)$'tir: işaret doğru olduğunda pozitiftir, nokta doğru tarafta uzakta olduğunda büyüktür.

::: definition def:krn-hinge (Menteşe kaybı)
Bir $m \in \mathbb{R}$ marjininin **menteşe kaybı** (hinge loss) $\max(0, 1 - m)$'dir.
:::

::: lean def:krn-hinge
:::

Menteşe kaybı, $m \le 0$ için 1 ve $m > 0$ için 0 olan 0-1 kaybının üstündedir, dolayısıyla menteşe kayıplarının toplamı eğitim hatalarının sayısını sınırlar. @fig:krn-hinge içindeki resim onu, 0-1 kaybının yerine geçen iki başka dışbükey kayıpla karşılaştırır.

::: figure fig:krn-hinge {fig=c5-krn-hinge width=0.95}
$m$ marjinine karşı dört kayıp: 0-1 kaybı, $\max(0, 1 - m)$ menteşe kaybı, $m = 0$'da 1 olan $\log_2(1 + e^{-m})$ lojistik kaybı ve $m > 1$ için yeniden büyüyen $(1 - m)^2$ karesel kaybı. Son üçü 0-1 kaybının üstündedir.
:::

Yumuşak marjin, kılık değiştirmiş menteşe kaybıdır. Sabit $w$ ve $\beta$ için amaç fonksiyonu $\xi_i$ ile artar, dolayısıyla en iyi $\xi_i$, alt sınırları olan $1 - y_i (\langle w, x_i \rangle + \beta)$ ve 0'ın büyüğüdür; bu, $x_i$'nin marjininin menteşe kaybıdır. $\xi$ yok edilince @eq:ldual-soft-margin problemi, kısıtsız olarak $\frac12 \lVert w \rVert^2 + C \sum_i \max(0, 1 - y_i (\langle w, x_i \rangle + \beta))$ ifadesinin minimize edilmesine dönüşür.

## Çekirdekli biçim

Doğrusal çekirdeğin RKHS'sinde $\langle w, \cdot \rangle$'nin normu $\lVert w \rVert$'dir (@sec:krn-rkhs); bu, genel biçimi akla getirir.

::: definition def:krn-soft-svm (Yumuşak marjinli destek vektör makinesi)
$k$, $\mathcal{X}$ üzerinde, RKHS'si $\mathcal{H}$ olan pozitif tanımlı bir çekirdek, $(x_i, y_i)$, $i = 1, \dots, n$, $y_i \in \{-1, +1\}$ olan etiketli noktalar ve $C > 0$ olsun. $f \in \mathcal{H}$ ve $\beta \in \mathbb{R}$ üzerinde **yumuşak marjinli destek vektör makinesi** (soft-margin support vector machine) şu ifadeyi minimize eder:
$$ \frac12 \lVert f \rVert_{\mathcal{H}}^2 + C \sum_{i = 1}^n \max\big(0, \, 1 - y_i (f(x_i) + \beta)\big) $$ {#eq:krn-soft-svm}
ve $x$'i $f(x) + \beta$'nın işaretiyle sınıflandırır.
:::

::: lean def:krn-soft-svm
:::

::: theorem thm:krn-svm-dual (Çekirdekli dual) {lean="none: this library has weak duality and the uniqueness of the minimizer, but not strong duality"}
@def:krn-soft-svm tanımında iki etiket de bulunsun ve $K$, noktaların Gram matrisi olsun.

1. @eq:krn-soft-svm probleminin bir $(f^*, \beta^*)$ minimum noktası vardır ve $f^*$ tektir.
2. Dualin, yani
$$ \text{maksimize edin: } \sum_i \lambda_i - \frac12 \sum_{i, l} \lambda_i \lambda_l \, y_i y_l \, K_{il} \quad \text{kısıtlar:} \quad 0 \le \lambda_i \le C , \quad \sum_i \lambda_i y_i = 0 $$ {#eq:krn-svm-dual}
probleminin bir maksimum noktası vardır, değeri @eq:krn-soft-svm probleminin minimumuna eşittir ve her $\lambda^*$ maksimum noktası için şu geçerlidir:
$$ f^*(x) + \beta^* = \sum_{i = 1}^n \lambda^*_i y_i \, k(x, x_i) + \beta^* . $$
:::

::: proof
*Aynı Gram matrisli noktalar.* Spektral teorem gereğince $\mu_j \ge 0$ olmak üzere $K = \sum_j \mu_j u_j u_j^{\mathsf T}$'dir. $a_i \in \mathbb{R}^n$'nin elemanları $\sqrt{\mu_j} \, u_{ji}$ olsun. O zaman $\langle a_i, a_l \rangle = K_{il}$ olur.

*C4'e indirgeme.* Amaç fonksiyonu, sabit terimli ve $\Omega(t) = t^2 / 2$ olan @eq:krn-penalized biçimindedir, dolayısıyla @thm:krn-representer gereğince $f = \sum_l c_l k(\cdot, x_l)$ alabiliriz. $w = \sum_l c_l a_l$ koyun. @eq:krn-finite gereğince $f(x_i) = (K c)_i = \langle w, a_i \rangle$ ve $\lVert f \rVert_{\mathcal{H}}^2 = c^{\mathsf T} K c = \lVert w \rVert^2$ olur. Demek ki bu $f$'ler üzerinde amaç fonksiyonu, $a_i$ noktaları için, $\xi$ yok edilmiş yumuşak marjin probleminin, $a_i$'lerin gerdiği uzaydaki $w$'deki değerine eşittir. Gerilen uzayın dışındaki bir $w$ vektörü, gerilen uzay üzerine izdüşümü ile bütün $a_i$'lere ortogonal bir parçanın toplamıdır. O parça hiçbir $\langle w, a_i \rangle$'yi değiştirmez ve $\lVert w \rVert^2$'ye yalnızca ekleme yapar. Demek ki iki problemin minimumu aynıdır ve $\mathbb{R}^n$ içindeki bir $w^*$ minimum noktası gerilen uzaydadır ve bir $f^*$ minimum noktası verir.

*Varlık.* $w = 0$, $\beta = 0$, $\xi_i = 2$ noktası olurludur ve değeri $2 C n$'dir. Değeri en çok $2 C n$ olan olurlu noktalarda $\lVert w \rVert^2 \le 4 C n$ ve $0 \le \xi_i \le 2 n$'dir. $y_i = 1$ olan bir nokta $\beta \ge 1 - \xi_i - \langle w, a_i \rangle$, $y_l = -1$ olan bir nokta ise $\beta \le \xi_l - 1 - \langle w, a_l \rangle$ verir. Demek ki bu küme kapalı ve sınırlıdır ve sürekli amaç fonksiyonunun onun üzerinde bir minimumu vardır. Amaç fonksiyonu $w$'ye göre kesin dışbükeydir, dolayısıyla $w^*$ tektir; $k(\cdot, x_i)$'lerin gerdiği $S$ uzayındaki minimum noktaları arasında $f^*$ da tektir. $\Omega(t) = t^2 / 2$, $t \ge 0$ için kesin artan olduğundan @thm:krn-representer teoreminin 2. maddesi her minimum noktasını $S$ içine koyar, dolayısıyla $f^*$ tektir.

*Dualite.* Aynı noktada $y_i (\langle w, a_i \rangle + \beta) = 0 > 1 - \xi_i = -1$ ve $\xi_i > 0$ kesin eşitsizlikleri geçerlidir, dolayısıyla nokta Slater koşulunu sağlar. @thm:ldual-strong-duality gereğince dualin bir maksimum noktası vardır ve değeri aynıdır. Yumuşak marjin probleminin duali, kutuyla birlikte @eq:ldual-svm-dual problemidir ve $\lVert \sum_i \lambda_i y_i a_i \rVert^2 = \sum_{i, l} \lambda_i \lambda_l y_i y_l K_{il}$ eşitliği onu @eq:krn-svm-dual problemine dönüştürür. Bir $\lambda^*$ maksimum noktası için $(w^*, \beta^*, \xi^*)$ minimum noktası, $\lambda^*$'daki Lagrange fonksiyonunu minimize eder (@thm:kkt-convex-slater). Lagrange fonksiyonu, $\frac12 \lVert w \rVert^2 - \sum_i \lambda^*_i y_i \langle w, a_i \rangle$ ile $w$ içermeyen terimlerin toplamıdır, dolayısıyla $w^* = \sum_i \lambda^*_i y_i a_i$ olur. O zaman $f^*(x) = \sum_i \lambda^*_i y_i k(x, x_i)$'dir ve iddia budur.
:::

Karar fonksiyonu $k(x, x_i)$'yi, $\lambda^*_i > 0$ olan noktalar, yani [[support-vector|destek vektörleri]] için gerektirir. Bunların hangileri olduğunu C4'ün tamamlayıcı gevşekliği söyler.

::: proposition prop:krn-support-vectors (Destek vektörleri ve KKT koşulları)
$(f^*, \beta^*)$ ve $\lambda^*$, @thm:krn-svm-dual teoremindeki gibi olsun ve $m_i = y_i (f^*(x_i) + \beta^*)$ olsun. O zaman şunlar geçerlidir:
$$ \lambda^*_i = 0 \Rightarrow m_i \ge 1 , \qquad 0 < \lambda^*_i < C \Rightarrow m_i = 1 , \qquad \lambda^*_i = C \Rightarrow m_i \le 1 . $$
Dolayısıyla $m_i > 1$ olan bir nokta için $\lambda^*_i = 0$, $m_i < 1$ olan bir nokta için $\lambda^*_i = C$ ve $0 < \lambda^*_i < C$ olan her $i$ için $\beta^* = y_i - f^*(x_i)$ olur.
:::

::: proof
$\eta_i \ge 0$, $\xi_i \ge 0$'ın çarpanı olsun. C4'teki gibi, $\xi_i$'ye göre durağanlık $\lambda^*_i + \eta^*_i = C$ verir ve @thm:kkt-convex-slater gereğince tamamlayıcı gevşeklik $\lambda^*_i (1 - \xi^*_i - m_i) = 0$ ve $\eta^*_i \xi^*_i = 0$ verir. $\lambda^*_i < C$ ise $\eta^*_i > 0$'dır, dolayısıyla $\xi^*_i = 0$ olur ve olurluluk $m_i \ge 1$ verir. $\lambda^*_i > 0$ ise $m_i = 1 - \xi^*_i \le 1$'dir. $0 < \lambda^*_i < C$ olduğunda ikisi de geçerlidir, dolayısıyla $m_i = 1$'dir ve o zaman $y_i^2 = 1$ olduğundan $f^*(x_i) + \beta^* = y_i$ olur.
:::

::: lean prop:krn-support-vectors
:::

## Ardışık minimal optimizasyon

Dual amaç fonksiyonunun $\lambda_i$'ye göre kısmi türevi olan $G_i = 1 - y_i \sum_l \lambda_l y_l K_{il}$'yi yazın. O zaman $f(x_i) = y_i (1 - G_i)$ olur ve $m_i \ge 1$, $y_i \beta \ge G_i$ biçimini alır. @prop:krn-support-vectors önermesinin koşullarını $y_i$'nin işaretine göre ayırın. Bu koşullar bir $\beta$ için ancak ve ancak
$$ I_{\mathrm{up}} = \{i : y_i = 1, \lambda_i < C\} \cup \{i : y_i = -1, \lambda_i > 0\} , $$
içindeki $i$'ler için $\beta \ge y_i G_i$ ve aynı kümenin $C$ ile $0$'ın yer değiştirdiği hâli olan $I_{\mathrm{low}}$ içindeki $i$'ler için $\beta \le y_i G_i$ ise sağlanır. Bunlar, küçük bir $t > 0$ için $\lambda_i$'nin $+y_i t$ kadar ya da $-y_i t$ kadar hareket edebildiği indislerdir. Demek ki olurlu bir $\lambda$, KKT koşullarını ancak ve ancak $\max_{I_{\mathrm{up}}} y_i G_i \le \min_{I_{\mathrm{low}}} y_i G_i$ ise sağlar.

Platt'ın yöntemi her seferinde iki çarpanı değiştirir [@platt1998]. $\lambda_r$'yi $y_r t$ kadar, $\lambda_s$'yi $-y_s t$ kadar hareket ettirin; bu, $\sum_i \lambda_i y_i$'yi korur. Dual amaç fonksiyonu bu doğru boyunca $t = 0$'da $y_r G_r - y_s G_s$ eğimiyle ve $-(K_{rr} + K_{ss} - 2 K_{rs})$ ikinci türeviyle değişir. C4 bütün çiftleri sırayla almıştı; biz koşulu en çok ihlal eden çifti alırız: $r$, $I_{\mathrm{up}}$ içinde $y_i G_i$'si en büyük olan indis, $s$ ise $I_{\mathrm{low}}$ içinde en küçük olan indistir.

::: algorithm alg:krn-svm-smo (Çekirdekli dual için SMO)
Girdi: $K$ Gram matrisi, $y$ etiketleri, $C$ sınırı, bir $\tau > 0$ toleransı.
1. $\lambda \leftarrow 0$, $G \leftarrow \mathbf{1}$
2. yineleyin:
3. $\quad r \leftarrow \arg\max_{i \in I_{\mathrm{up}}} y_i G_i$, $\; s \leftarrow \arg\min_{i \in I_{\mathrm{low}}} y_i G_i$, $\; \delta \leftarrow y_r G_r - y_s G_s$
4. $\quad$ $\delta \le \tau$ ise: durun
5. $\quad t \leftarrow \delta / (K_{rr} + K_{ss} - 2 K_{rs})$, payda 0 ise $+\infty$; $\lambda_r + y_r t$ ve $\lambda_s - y_s t$ değerleri $[0, C]$ içinde kalacak biçimde kesilmiş
6. $\quad \lambda_r \leftarrow \lambda_r + y_r t$, $\; \lambda_s \leftarrow \lambda_s - y_s t$, her $i$ için $\; G_i \leftarrow G_i - t \, y_i (K_{ir} - K_{is})$
7. $\beta \leftarrow$ $0 < \lambda_i < C$ olan $i$'ler üzerinde $y_i G_i$'nin ortalaması ya da böyle bir $i$ yoksa iki sınırın orta noktası
:::

`kernel` paketinin `SMO` fonksiyonu algoritmayı izler. 6. adımı şöyledir:

```go file=examples/C5/kernel/smo.go region=krn-svm-smo
lam[r] += y[r] * t
lam[s] -= y[s] * t
for i := 0; i < n; i++ {
    G[i] -= t * y[i] * (K[i][r] - K[i][s])
}
```

Her adım $O(n)$ işleme mal olur ve dual amaç fonksiyonunu yükseltir. Program $w$'yi hiç oluşturmaz; onun yerine $G$'yi tutar.

## Üç örnek

@fig:krn-svm içindeki resimde yöntem doğrusal çekirdek ve $C = 1$ ile, örtüşen iki bulutta simüle edilmiş 40 nokta (tohum 20261226) üzerinde çalıştırılır. Yöntem $w = (1.1726, 0.8966)$, $\beta = -2.9080$ ve 8 destek vektörü bulur. Üçü için $0 < \lambda_i < C$'dir ve bunlar şeridin kenarlarındadır; $\lambda_i = C$ olan 5 taneden 4'ü şeridin içinde, 1'i yanlış taraftadır.

::: figure fig:krn-svm {fig=c5-krn-svm width=0.95}
Simüle edilmiş 40 nokta üzerinde doğrusal çekirdekli ve $C = 1$ olan yumuşak marjinli destek vektör makinesi: $(0, 0)$ çevresinde $-1$ etiketli 20 nokta (içi boş) ve $(2.5, 2.5)$ çevresinde $+1$ etiketli 20 nokta (dolu). Sürekli doğru $\langle w, x \rangle + \beta = 0$'dır; kesikli doğrular $\pm 1$ düzeyleridir ve genişliği $2 / \lVert w \rVert = 1.355$ olan bir şerit oluşturur. 8 destek vektörü daire içine alınmıştır. Daire içine alınmamış bir dolu nokta, 1.216 marjiniyle şeridin biraz dışındadır.
:::

@fig:krn-svm-rings içindeki resimde, 1 genişlikli Gauss çekirdeği ve $C = 10$ ile halkalara döneriz. SMO $\delta \le 10^{-9}$ olduğunda durur ve KKT koşulları $K$'den yeniden kontrol edildiğinde $10^{-6}$ hatayla sağlanır. 23 destek vektörü vardır ve hiçbirinde $\lambda_i = C$ değildir, dolayısıyla sınıflandırıcı eğitim halkalarını ayırır. 300 test noktasında hiç hata yapmaz; @sec:krn-opening kısmındaki doğrusal çekirdek 104 hata yapmıştı.

::: figure fig:krn-svm-rings {fig=c5-krn-svm-rings width=0.95}
Simüle edilmiş halkalar üzerinde, 1 genişliği ve $C = 10$ ile Gauss çekirdekli destek vektör makinesi. Sürekli eğri, merkeze uzaklığı 1.75 ile 2 arasında olan $f(x) + \beta = 0$ sınırıdır. Kesikli eğriler $\pm 1$ düzeyleridir: $+1$ düzeyi iç halkanın dış kenarı boyunca, $-1$ düzeyi ise dış halkanın hemen içinde ve bir kez daha onun dışında yaylar hâlinde uzanır. 23 destek vektörü daire içine alınmıştır.
:::

Bölüm 5'in tümörleri, görüntülerden ölçülmüş, 212'si kötü huylu ve 357'si iyi huylu 569 meme tümörüdür [@street1993]. Bölüm 5'in yaptığı gibi, adı `_mean` ile biten 10 ölçümü kullanırız ve kötü huylu tümörlere $+1$ etiketini veririz. Rastgele bir ayırma (tohum 20261111) 400 tümörü eğitim kümesine, 59'u kötü huylu olan 169 tümörü test kümesine koyar. Her ölçüm, eğitim kümesinin ortalaması ve standart sapmasıyla standartlaştırılır (@def:dmx-standardized).

@fig:krn-tumours içindeki resim, genişlik ve cezanın 25 ikilisi için test hatalarını gösterir. En iyi ikili $\sigma = 2$ ve $C = 1$'dir; 5 hata yapar: iyi huylu denen 3 kötü huylu tümör ve kötü huylu denen 2 iyi huylu tümör. 118 destek vektörü vardır, bunların 69'u $C$'dedir. $C = 1$ ile doğrusal çekirdek 11 hata yapar. Test kümesinden okunan bir ikili iyimserdir; @exr:krn-tumour-cv onu çapraz doğrulamayla seçer.

::: figure fig:krn-tumours {fig=c5-krn-tumours width=0.95}
$\sigma = 0.5, 1, 2, 4, 8$ genişlikleri (satırlar) ve $C = 0.1, 1, 10, 100, 1000$ cezaları (sütunlar) için, Gauss çekirdekli destek vektör makinesinin 169 test tümöründeki test hataları. Daha koyu hücrelerde daha az hata vardır. En küçüğü olan 5 hata $\sigma = 2$ ve $C = 1$'dedir. $\sigma = 0.5$ ve $C = 0.1$'deki hücre, 59 kötü huylu tümörün hepsine iyi huylu der.
:::

::: check chk:krn-svm
1. $-1$, $0.5$ ve $2$ marjinlerinin menteşe kaybını bulun.
2. @fig:krn-svm içinde hangi noktalar biraz hareket etseydi çözümü değiştirirdi?
3. @alg:krn-svm-smo her adımda $\sum_i \lambda_i y_i = 0$ denklemini neden korur?
:::
