---
title: "Ornstein-Uhlenbeck süreci"
source: content/P4-stochastic-processes/09-gaussian-processes/04-gpr-ou.md
source_hash: "cfa8d2c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir akışkandaki küçük bir parçacığa her yandan moleküller çarpar. Hızı sürtünmeyle $0$'a geri çekilir, çarpmalarla itilir. Basit bir modelin sabit bir $0$ ortalaması, sabit bir varyansı ve üstel olarak azalan bir kovaryansı vardır.

::: definition def:gpr-ou (Ornstein-Uhlenbeck süreci)
$\sigma > 0$ ve $\lambda > 0$ olsun ve $T$, $[0, \infty)$ ya da $\mathbb{R}$ olsun. Varyansı $\sigma^2$ ve hızı $\lambda$ olan bir **Ornstein-Uhlenbeck süreci** (Ornstein-Uhlenbeck process), şu koşulu sağlayan merkezlenmiş bir $(X_t)_{t \in T}$ Gauss sürecidir:
$$ \operatorname{Cov}(X_s, X_t) = \sigma^2 e^{-\lambda |s - t|} . $$ {#eq:gpr-ou}
:::

::: lean def:gpr-ou
:::

Bu süreç @prop:gpr-stationary gereğince durağandır. Birçok kitap sürecin sabit tutulan bir $x_0$ noktasından başlamasına da izin verir; o zaman süreç durağan değildir. Bu kısımda $\mathcal{F}_s = \sigma(X_u : u \in T, u \le s)$, $X$'in $s$ anındaki geçmişidir. $T$'deki bütün $s < t$'ler için, $\mathcal{F}_s$ verildiğinde $X_t$'nin koşullu dağılımı, $X_s$ verildiğindeki koşullu dağılımı olduğunda sürecin Markov özelliği vardır.

::: proposition prop:gpr-ou-time-change (İki betimleme) {lean="none: this library has only the covariance, not the continuous paths and part 2"}
1. $B$ bir Brown hareketi, $\sigma > 0$ ve $\lambda > 0$ olsun. O zaman
$$ X_t = \sigma e^{-\lambda t} B(e^{2 \lambda t}) \qquad (t \in \mathbb{R}) $$
bir Ornstein-Uhlenbeck sürecidir ve yolları hemen hemen kesin olarak süreklidir.
2. $X$, $T$ üzerinde bir Ornstein-Uhlenbeck süreci, $s \in T$ ve $h > 0$ olsun. O zaman
$$ X_{s+h} = e^{-\lambda h} X_s + W , \qquad W \sim \mathcal{N}\big( 0, \sigma^2 (1 - e^{-2 \lambda h}) \big) , $$ {#eq:gpr-ou-step}
Burada $W$, $\mathcal{F}_s$'den bağımsızdır. Dolayısıyla $\mathcal{F}_s$ verildiğinde $X_{s+h}$'nin koşullu dağılımı yalnızca $X_s$'ye bağlıdır ve $X$'in [[markov-property]] vardır.
:::

::: proof
1. $X$'in sonlu sayıda andaki değerleri bir Gauss vektörünün doğrusal bir görüntüsüdür, dolayısıyla $X$ merkezlenmiş bir Gauss sürecidir (@prop:lind-gaussian-linear). $s \le t$ için kovaryansı $\sigma^2 e^{-\lambda(s + t)} \min(e^{2 \lambda s}, e^{2 \lambda t}) = \sigma^2 e^{-\lambda (t - s)}$'dir. $B$'nin yollarının sürekli olduğu yerde $X$'in yolları da süreklidir.

2. $W = X_{s+h} - e^{-\lambda h} X_s$ olsun. $u \le s$ için
$$ \operatorname{Cov}(W, X_u) = \sigma^2 \big( e^{-\lambda (s + h - u)} - e^{-\lambda h} e^{-\lambda (s - u)} \big) = 0 . $$
$u_1, \ldots, u_n \le s$ için $(W, X_{u_1}, \ldots, X_{u_n})$ vektörü bir Gauss vektörüdür, dolayısıyla $W$, $(X_{u_1}, \ldots, X_{u_n})$'den bağımsızdır (@prop:lind-uncorrelated-independent). $u \le s$ olan sonlu sayıda $X_u$ ile verilen olaylar, $\mathcal{F}_s$'yi üreten bir π-sistemi oluşturur. @thm:indep-pi-system gereğince $W$, $\mathcal{F}_s$'den bağımsızdır. Varyansı $\sigma^2 (1 - 2 e^{-2 \lambda h} + e^{-2 \lambda h})$'dir.

$X_s$, $\mathcal{F}_s$-ölçülebilir ve $W$, $\mathcal{F}_s$'den bağımsız olduğundan, $\mathcal{F}_s$ verildiğinde $X_{s+h}$'nin koşullu dağılımı $\mathcal{N}(e^{-\lambda h} X_s, \sigma^2(1 - e^{-2 \lambda h}))$'dir.
:::

Madde 2'nin ispatı, ilişkisiz değişkenlerin bağımsız olmasını kullanır. Bu geçerlidir, çünkü bütün değişkenler aynı Gauss vektörünün koordinatlarıdır. Birlikte bir Gauss vektörü oluşturmayan normal değişkenler için bu yanlıştır.

@eq:gpr-ou-step indirgeme bağıntısı, bir ızgara üzerinde, adımın $h$ büyüklüğünden gelen hiçbir hata olmadan kesin bir simülasyon verir. Süreci sabit tutulan bir başlangıçtan da betimler. $X_0 = x_0$ ise ve $W$ değişkenleri yukarıdaki gibiyse $X_t \sim \mathcal{N}(e^{-\lambda t} x_0, \sigma^2 (1 - e^{-2 \lambda t}))$'dir. Bu dağılım $\mathcal{N}(0, \sigma^2)$'ye yakınsar (@fig:gpr-ou). Dağılımı $\mathcal{N}(0, \sigma^2)$ olan ve sonraki $W$'lerden bağımsız olan bir başlangıç, @def:gpr-ou tanımındaki durağan süreci verir.

::: figure fig:gpr-ou {fig=p4-gpr-ou width=1.0}
@eq:gpr-ou-step bağıntısının $\sigma = \lambda = 1$ ile simüle edilmiş, $4$, $0$ ve $-4$'ten başlatılmış üç yolu, numpy tohumu $4$ ile. Kesikli eğriler $\pm 4 e^{-t}$ ortalamalarıdır. Bant, durağan dağılımın $\pm 1.96$ aralığıdır.
:::

## Bütün durağan Gauss-Markov süreçleri

$0$ dışında, $\rho(a + b) = \rho(a) \rho(b)$ koşulunu sağlayan sürekli fonksiyonlar yalnızca üstel fonksiyonlardır ve Markov özelliği bu denklemi zorunlu kılar. Her $t$ ve her $\varepsilon > 0$ için $h \to 0$ iken $\mathbb{P}(|X_{t+h} - X_t| > \varepsilon) \to 0$ olduğunda bir $X$ sürecine olasılıkta sürekli denir.

::: proposition prop:gpr-doob (Durağan Gauss-Markov süreçleri) {lean="none: the functional equation for the correlation needs an argument on measurable solutions, which is not in Lean yet"}
$(X_t)_{t \ge 0}$, Markov özelliği olan ve olasılıkta sürekli olan durağan bir Gauss süreci olsun. O zaman, bütün $s, t \ge 0$ için $\operatorname{Cov}(X_s, X_t) = \sigma^2 e^{-\lambda |s - t|}$ olacak biçimde $\sigma \ge 0$ ve $\lambda \ge 0$ vardır.
:::

::: proof
Plan: kovaryansın sürekli olduğunu göstermek, Markov özelliğini onun için bir denkleme çevirmek ve denklemi çözmek.

Sabit ortalamayı çıkarırız; bu ne varsayımları ne de $r$ kovaryansını değiştirir. $r(0) = 0$ ise $\sigma = 0$ alın. $r(0) > 0$ ve $\rho = r / r(0)$ olsun.

*Süreklilik.* $X_h - X_0$ değişkeni normaldir, ortalaması $0$ ve varyansı $v_h = 2(r(0) - r(h))$'dir. Standart normal bir $Z$ için $\mathbb{P}(|X_h - X_0| > \varepsilon) = \mathbb{P}(\sqrt{v_h} |Z| > \varepsilon)$'dur ve bu, yalnızca $v_h \to 0$ ise $0$'a yakınsar. Dolayısıyla $h \to 0$ iken $r(h) \to r(0)$'dır. Durağanlık ve @lem:gpr-mean-square gereğince $r$, $[0, \infty)$ üzerinde süreklidir.

*Denklem.* $a, b > 0$ olsun. Markov özelliği $\mathbb{E}[X_{a+b} \mid \mathcal{F}_a] = \mathbb{E}[X_{a+b} \mid X_a]$ eşitliğini verir. $\operatorname{Var} X_a = r(0) > 0$ olduğundan sağ taraf @prop:cexp-gaussian gereğince $\rho(b) X_a$'dır. $\mathcal{F}_a$-ölçülebilir $X_0$ değişkeniyle çarpar ve ortalama alırız. Bu, $r(a + b) = \rho(b) r(a)$'yı, yani şunu verir:
$$ \rho(a + b) = \rho(a) \rho(b) . $$

*Çözüm.* Önce $\rho(a) = \rho(a/2)^2 \ge 0$'dır. Bir $a > 0$ için $\rho(a) = 0$ ise bütün $n$'ler için $\rho(a / 2^n) = 0$'dır; bu, $\rho(h) \to 1$ ile çelişir. Dolayısıyla $\rho > 0$'dır ve $q = -\ln \rho$ süreklidir ve $q(a + b) = q(a) + q(b)$'dir. Demek ki $\lambda = q(1)$ olmak üzere, önce rasyonel $a$'lar, sonra bütün $a$'lar için $q(a) = \lambda a$'dır. $|\rho| \le 1$ olduğundan $\lambda \ge 0$'dır. $\sigma^2 = r(0)$ alın.
:::

$\sigma > 0$ ve $\lambda > 0$ için bu, Ornstein-Uhlenbeck sürecidir. $\sigma > 0$ ve $\lambda = 0$ için $\mathbb{E}[(X_t - X_0)^2] = 0$'dır, dolayısıyla her bir $t$ için hemen hemen kesin olarak $X_t = X_0$'dır. Olasılıkta süreklilik atılamaz. @pit:gpr-white-noise içindeki bağımsız değişkenler durağan bir Gauss-Markov süreci oluşturur, ama kovaryansları bu biçimde değildir.

$\sigma^2 = 1$ olan kareli üstel durağandır, Gauss sürecidir ve olasılıkta süreklidir, ama üstel değildir. Dolayısıyla Markov değildir: $t$ anındaki değer, geçmişin gelecek hakkında söylediği her şeyi taşımaz. Geçmişi eğimi de gösterir.

::: check chk:gpr-ou
1. $\sigma = 1$ olan bir Ornstein-Uhlenbeck süreci için $\operatorname{Cov}(X_0, X_1) = \frac12$'dir. $\lambda$'yı ve $X_1 = 1$ ile $X_0 = 5$ verildiğinde $X_2$'nin dağılımını bulun.
2. $r(h) = \frac12 (e^{-|h|} + e^{-2|h|})$, durağan bir Gauss-Markov sürecinin kovaryansı mıdır? Bir kovaryans mıdır?
:::
