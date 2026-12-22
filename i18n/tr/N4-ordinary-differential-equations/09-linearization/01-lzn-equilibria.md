---
title: Sistemlerin denge noktaları
source: content/N4-ordinary-differential-equations/09-linearization/01-lzn-equilibria.md
source_hash: "e1da7791"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $W \subseteq \mathbb{R}^n$ açık bir kümedir ve $\mathbf{f} : W \to \mathbb{R}^n$ fonksiyonu $C^1$ sınıfındandır. Sistem şudur:
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) , $$ {#eq:lzn-system}
$\varphi_t$ ise bu sistemin akışıdır (@def:exu-flow). $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ olan bir $\mathbf{p} \in W$ noktası, $n = 1$ için @def:foe-equilibrium içindeki gibi bir denge noktasıdır. O zaman $\mathbf{x}(t) = \mathbf{p}$ sabit fonksiyonu her $t$ için bir çözümdür. Dolayısıyla her $t$ için $\varphi_t(\mathbf{p}) = \mathbf{p}$ olur ve $\{\mathbf{p}\}$ kümesi değişmezdir (@def:exu-invariant). Denge noktalarını bulmak, $n$ bilinmeyenli $n$ denklemi çözmek demektir. Bu bir cebir problemidir. Bu bölümün sorusu, çözümlerin bir denge noktasının yakınında ne yaptığıdır. Önce mekanikten, ekolojiden ve epidemiyolojiden dört sisteme bakalım.

## Sarkaç

::: example ex:lzn-pendulum (Sönümlü sarkaç)
En alçak konumdan ölçülen açısı $x_1$, açısal hızı $x_2$ olan ve hızla orantılı sürtünmeye sahip bir sarkaç şu denklemleri sağlar:
$$ x_1' = x_2 , \qquad x_2' = -\sin x_1 - c \, x_2 $$ {#eq:lzn-pendulum}
Burada $c \ge 0$ bir sabittir ve birimler, uzunluk ile yer çekiminin çarpanı $1$ verecek biçimde seçilmiştir. Denge noktaları $x_2 = 0$ ve $\sin x_1 = 0$ olan noktalardır, yani tam sayı $k$ değerleri için $(k\pi, 0)$. Çift $k$ için sarkaç aşağıda asılı durur, tek $k$ için yukarıda dik durur.
:::

Açı yalnızca $2\pi$ modülünde tanımlıdır, bu yüzden $(0, 0)$ ve $(2\pi, 0)$ aynı konumdur. Düzlemde bunlar farklı noktalardır; böylece dönüş sayısı da kaydedilmiş olur. @fig:lzn-opening, $c = \frac12$ için yörüngeleri gösteriyor. Çift $k$ değerli denge noktaları komşularını çeker. Tek $k$ değerli olanlar ise iki yörünge dışında bütün yörüngeleri iter. Sürtünme yokken, yani $c = 0$ için, $E = \frac12 x_2^2 - \cos x_1$ enerjisi bir ilk integraldir (@def:exu-first-integral, @ex:exu-pendulum-energy) ve $(0, 0)$ yakınındaki yörüngeler kapalı eğrilerdir. $c > 0$ için enerji azalır: $E' = x_2 x_2' + \sin x_1 \, x_1' = -c \, x_2^2$.

## İki tür

$x$ ve $y$, uygun birimlerle ölçülen iki nüfusun büyüklükleri olsun. Her biri, öbürü yokken büyüklüğüyle orantılı olarak büyür ve değişim hızı iki büyüklüğe de bağlıdır. Bu türden iki model standarttır.

::: example ex:lzn-predator-prey (Avcı ve av)
Lotka ve Volterra sisteminde
$$ x' = x (1 - y) , \qquad y' = y (x - 1) , $$
av $x$ avcılar olmadan büyür, avcılar $y$ ise av olmadan ölür. $x y$ çarpımıyla sayılan karşılaşmalar avı azaltır ve avcıları besler. Denge noktaları $x (1 - y) = 0$ ve $y (x - 1) = 0$ denklemlerini çözer. Ya $x = 0$ olur, o zaman $y = 0$ olur, ya da $y = 1$ olur, o zaman $x = 1$ olur. Yani iki denge noktası vardır: ikisinin de bulunmadığı $(0, 0)$ ve birlikte yaşadıkları $(1, 1)$. Bölüm 11 bu sistemi bütün kadranda inceler.
:::

::: example ex:lzn-competition (Rekabet eden iki tür)
Tek bir kaynak için rekabet eden iki tür şu sistemi izler:
$$ x' = x (3 - x - 2y) , \qquad y' = y (2 - x - y) . $$ {#eq:lzn-competition}
Öbür tür yokken $x$ lojistik biçimde $3$'e, $y$ ise $2$'ye büyür. Her tür, öbürünün büyüme hızını düşürür. Denge noktaları, $x = 0$ ya da $x + 2y = 3$ ile birlikte $y = 0$ ya da $x + y = 2$ koşullarını çözer. Bu dört nokta verir: $(0, 0)$, $(3, 0)$, $(0, 2)$ ve $x + 2y = 3$, $x + y = 2$ sisteminin çözümü $(1, 1)$.
:::

@fig:lzn-competition, kapalı kadrandaki yörüngeleri gösteriyor. Eksenler değişmez olduğu için bu kadran da değişmezdir. Hemen hemen her yörünge $(3, 0)$ noktasında ya da $(0, 2)$ noktasında biter, yani türlerden biri yok olur. Hangisinin yok olacağı başlangıca bağlıdır. $(1, 1)$ noktasından geçen bir eğri iki sonucu birbirinden ayırır ve bu eğri üzerindeki yörüngeler $(1, 1)$ noktasına yakınsar. @sec:lzn-stable-manifold, bu eğrinin $(1, 1)$ eyer noktasının kararlı manifoldu olduğunu gösterir.

::: figure fig:lzn-competition {fig=n4-lzn-competition width=0.62}
$0 \le x \le 3.6$, $0 \le y \le 2.5$ kadranında rekabet eden türler @eq:lzn-competition. İçi boş daireler kararsız düğüm $(0, 0)$ ile eyer $(1, 1)$, noktalar ise kararlı düğümler $(3, 0)$ ile $(0, 2)$'dir. Eyere yakınsayan yörüngeler (vurgu renginde), $(3, 0)$ noktasında biten yörüngeleri $(0, 2)$ noktasında bitenlerden ayırır. Eyerden ayrılan yörüngeler (kesikli, vurgu renginde) iki düğümde biter.
:::

## Bir salgın

Bir salgında nüfus, $S$, $I$ ve $R$ oranlarıyla duyarlılara, enfekte olanlara ve çıkarılanlara ayrılır ve $S + I + R = 1$ olur. Enfekte bir kişi başkalarıyla sabit bir hızla karşılaşır ve duyarlı birine sabit bir olasılıkla bulaştırır. Bu, $\beta S I$ hızında yeni enfeksiyonlar verir. Enfekte kişiler $\gamma I$ hızında iyileşir ya da ölür. Şu sisteme **SIR modeli** (SIR model) denir:
$$ S' = -\beta S I , \qquad I' = \beta S I - \gamma I , \qquad R' = \gamma I $$ {#eq:lzn-sir}
Burada $\beta, \gamma > 0$ sabitlerdir. W. O. Kermack ve A. G. McKendrick bu modeli 1927'de türetti [@kermack1927]. $S + I + R$ toplamı sabittir, bu yüzden $R = 1 - S - I$ olur ve ilk iki denklem, $S, I \ge 0$, $S + I \le 1$ üçgeninde $(S, I)$ için düzlemsel bir sistem oluşturur.

::: example ex:lzn-sir (Bir salgının eşiği)
Düzlem sisteminin denge noktaları $I = 0$ olan noktalardır: enfekte kişi yoksa hiçbir şey değişmez. Dolayısıyla $\{ (S, 0) : 0 \le S \le 1 \}$ doğru parçasının her noktası bir denge noktasıdır ve bu denge noktaları yalıtılmış değildir. $\rho = \gamma / \beta$ olsun. $I' = \beta I (S - \rho)$ olduğundan enfekte sayısı ancak ve ancak $S > \rho$ iken büyür. Yani bir salgın ancak duyarlı kişilerin oranı $\rho$ eşiğini aşarsa başlayabilir. $I > 0$ olan bir yörüngede şu eşitlik geçerlidir:
$$ \frac{dI}{dS} = \frac{\beta S I - \gamma I}{-\beta S I} = -1 + \frac{\rho}{S} , $$
Dolayısıyla $S > 0$ için $I + S - \rho \ln S$ bir ilk integraldir. $\beta = 0.3$ ve $\gamma = 0.1$ (yani $\rho = \frac13$) ile $S = 0.99$, $I = 0.01$ başlangıcında enfekte oranı en yüksek değerine $S = \rho$ olduğu yerde ulaşır. Bu değer şudur:
$$ I_{\max} = 1 - \rho \ln 0.99 - \rho + \rho \ln \rho = 0.3038 . $$
Salgın, denge noktaları doğrusu üzerinde, $S_\infty - \rho \ln S_\infty = 1 - \rho \ln 0.99$ koşulunu sağlayan $S_\infty$ değerinde, yani $S_\infty = 0.0588$ noktasında biter. Dolayısıyla nüfusun yaklaşık $\%94$'ü salgının bir anında enfekte olur. @fig:lzn-sir bu çözümü ve bazı başka çözümleri gösteriyor.
:::

::: figure fig:lzn-sir {fig=n4-lzn-sir width=1.0}
$\beta = 0.3$ ve $\gamma = 0.1$ için SIR modeli @eq:lzn-sir. Solda: $S = 0.99$, $I = 0.01$ başlangıcından $S$, $I$ ve $R$'nin $t$'ye göre grafiği. Enfekte oranı $t = 26.6$ civarında $0.3038$ ile zirve yapar. Sağda: $S$ ve $I$ düzleminde yörüngeler. Her biri $S > \gamma/\beta = \frac13$ (kesikli) olduğu sürece yükselir, zirvesi bu doğru üzerindedir ve denge noktalarından oluşan $I = 0$ ekseninde biter.
:::

Örnekler soruları gösteriyor. Bir denge noktası yakınındaki çözümleri çekiyor mu ve ne kadar hızlı? Bütün çözümleri çekmiyorsa hangi çözümler ona yakınsar? Sistemdeki küçük bir değişiklik cevapları değiştirir mi? Sonraki kısım alanı denge noktasında doğrusallaştırır ve bu soruları bir matris hakkındaki sorulara dönüştürür.

::: check chk:lzn-equilibria
1. $x' = y$, $y' = x - x^3$ sisteminin denge noktalarını bulun.
2. @eq:lzn-pendulum sarkacı için $c = 0$ iken $E = \frac12 x_2^2 - \cos x_1$ ifadesinin çözümler boyunca sabit olduğunu kontrol edin.
3. $\beta = 0.5$ ve $\gamma = 0.2$ olan SIR modelinde $S$'nin hangi değerleri için $I$ büyür?
:::
